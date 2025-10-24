Parfait 👌
Voici donc **le contenu intégral des 3 fichiers de scripts de l’Atelier 2** que tu peux créer **manuellement** dans ton dossier `ovn-colima-lab/scripts/`.

---

# 🧩 `setup-atelier2.sh`

> ⚙️ Ce script déploie tout le réseau logique : switches, routeur, VMs simulées, ACLs et NAT.

```bash
#!/usr/bin/env bash
set -euo pipefail

# --- helpers ---
C_CONTROL=ovn-control
C_HOST1=ovn-host1
C_HOST2=ovn-host2

docker ps --format '{{.Names}}' | grep -q "^${C_CONTROL}$" || { echo "Container ${C_CONTROL} not found"; exit 1; }
docker ps --format '{{.Names}}' | grep -q "^${C_HOST1}$"   || { echo "Container ${C_HOST1} not found"; exit 1; }
docker ps --format '{{.Names}}' | grep -q "^${C_HOST2}$"   || { echo "Container ${C_HOST2} not found"; exit 1; }

echo "==> [control] Creating LS/LR topology"
docker exec -i ${C_CONTROL} bash -lc '
set -e
ovn-nbctl --wait=sb lr-add lr-demo
ovn-nbctl --wait=sb ls-add ls-app
ovn-nbctl --wait=sb ls-add ls-db

ovn-nbctl --wait=sb lrp-add lr-demo lrp-demo-app fa:16:3e:00:00:aa 10.0.10.1/24
ovn-nbctl --wait=sb lrp-add lr-demo lrp-demo-db  fa:16:3e:00:00:bb 10.0.20.1/24

ovn-nbctl --wait=sb lsp-add ls-app lsp-app-lr
ovn-nbctl lsp-set-type lsp-app-lr router
ovn-nbctl lsp-set-addresses lsp-app-lr "router"
ovn-nbctl lsp-set-options lsp-app-lr router-port=lrp-demo-app

ovn-nbctl --wait=sb lsp-add ls-db lsp-db-lr
ovn-nbctl lsp-set-type lsp-db-lr router
ovn-nbctl lsp-set-addresses lsp-db-lr "router"
ovn-nbctl lsp-set-options lsp-db-lr router-port=lrp-demo-db
'

echo "==> [hosts] Creating VM namespaces and veth, binding to br-int"
docker exec -i ${C_HOST1} bash -lc '
set -e
ip netns add vm-app || true
ip link add veth-app type veth peer name vif-app || true
ip link set veth-app netns vm-app
ip -n vm-app addr add 10.0.10.10/24 dev veth-app || true
ip -n vm-app link set veth-app up
ip -n vm-app route replace default via 10.0.10.1
ovs-vsctl --may-exist add-port br-int vif-app -- set Interface vif-app external_ids:iface-id=vm-app
ip link set vif-app up
'

docker exec -i ${C_HOST2} bash -lc '
set -e
ip netns add vm-db || true
ip link add veth-db type veth peer name vif-db || true
ip link set veth-db netns vm-db
ip -n vm-db addr add 10.0.20.20/24 dev veth-db || true
ip -n vm-db link set veth-db up
ip -n vm-db route replace default via 10.0.20.1
ovs-vsctl --may-exist add-port br-int vif-db -- set Interface vif-db external_ids:iface-id=vm-db
ip link set vif-db up
'

echo "==> [control] Creating logical ports for VMs and assigning addresses"
docker exec -i ${C_CONTROL} bash -lc '
set -e
ovn-nbctl --wait=sb lsp-add ls-app vm-app
ovn-nbctl lsp-set-addresses vm-app "fa:16:3e:10:10:10 10.0.10.10"
ovn-nbctl --wait=sb lsp-add ls-db vm-db
ovn-nbctl lsp-set-addresses vm-db  "fa:16:3e:20:20:20 10.0.20.20"
ovn-nbctl set Logical_Switch_Port vm-app up=true
ovn-nbctl set Logical_Switch_Port vm-db  up=true
'

echo "==> [control] (Optional) DHCP options for ls-app and ls-db"
docker exec -i ${C_CONTROL} bash -lc '
set -e
APP=$(ovn-nbctl dhcp-options-create 10.0.10.0/24 router=10.0.10.1 server_id=10.0.10.1 server_mac=fa:16:3e:00:00:aa lease_time=3600 dns_server=8.8.8.8 | tail -n1)
DB=$(ovn-nbctl  dhcp-options-create 10.0.20.0/24 router=10.0.20.1 server_id=10.0.20.1 server_mac=fa:16:3e:00:00:bb lease_time=3600 dns_server=8.8.4.4 | tail -n1) || true
ovn-nbctl lsp-set-dhcpv4-options vm-app "$APP"
ovn-nbctl lsp-set-dhcpv4-options vm-db  "$DB" || true
'

echo "==> [control] ACLs: allow ping/http, deny default"
docker exec -i ${C_CONTROL} bash -lc '
set -e
ovn-nbctl acl-del ls-app || true
ovn-nbctl acl-del ls-db  || true
ovn-nbctl acl-add ls-app to-lport 1001 "ip4 && icmp4" allow-related
ovn-nbctl acl-add ls-db  to-lport 1001 "ip4 && icmp4" allow-related
ovn-nbctl acl-add ls-db to-lport 1002 "ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20" allow-related
ovn-nbctl acl-add ls-app to-lport 0 "ip4" drop
ovn-nbctl acl-add ls-db  to-lport 0 "ip4" drop
'

echo "==> [control] NAT: SNAT out + DNAT/FIP to vm-db"
docker exec -i ${C_CONTROL} bash -lc '
set -e
for id in $(ovn-nbctl --bare --columns=_uuid list NAT); do ovn-nbctl destroy NAT "$id"; done
ovn-nbctl lr-nat-add lr-demo snat 203.0.113.10 10.0.10.0/24
ovn-nbctl lr-nat-add lr-demo snat 203.0.113.10 10.0.20.0/24
ovn-nbctl lr-nat-add lr-demo dnat_and_snat 203.0.113.50 10.0.20.20
'

echo "==> Topology ready."
```

---

# 🧩 `verify-atelier2.sh`

> 🧠 Ce script affiche la topologie, les ACL, NAT et teste un `ping` + un `ovn-trace`.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "==> OVN Northbound / Southbound"
docker exec -it ovn-control bash -lc "ovn-nbctl show"
docker exec -it ovn-control bash -lc "echo && ovn-sbctl list Chassis"

echo "==> ACLs and NAT"
docker exec -it ovn-control bash -lc "echo && ovn-nbctl acl-list ls-app && echo && ovn-nbctl acl-list ls-db"
docker exec -it ovn-control bash -lc "echo && ovn-nbctl list NAT"

echo "==> Logical trace vm-app -> vm-db (ICMP)"
docker exec -it ovn-control bash -lc "ovn-trace ls-app 'inport==\"vm-app\" && ip4 && icmp4 && ip4.dst==10.0.20.20'"

echo "==> Ping test from vm-app (host1) to vm-db (10.0.20.20)"
docker exec -it ovn-host1 bash -lc "ip netns exec vm-app ping -c 3 10.0.20.20"
```

---

# 🧩 `cleanup-atelier2.sh`

> 🧹 Nettoie les namespaces, ports, ACL, NAT et objets OVN.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "==> Removing namespaces on hosts"
docker exec -it ovn-host1 bash -lc 'ip -n vm-app link del veth-app 2>/dev/null || true; ip netns del vm-app 2>/dev/null || true; ovs-vsctl --if-exists del-port br-int vif-app'
docker exec -it ovn-host2 bash -lc 'ip -n vm-db  link del veth-db  2>/dev/null || true; ip netns del vm-db  2>/dev/null || true; ovs-vsctl --if-exists del-port br-int vif-db'

echo "==> Cleaning OVN objects"
docker exec -it ovn-control bash -lc '
set -e
for id in $(ovn-nbctl --bare --columns=_uuid list NAT); do ovn-nbctl destroy NAT "$id"; done
ovn-nbctl acl-del ls-app || true
ovn-nbctl acl-del ls-db  || true
ovn-nbctl --if-exists lsp-del vm-app
ovn-nbctl --if-exists lsp-del vm-db
ovn-nbctl --if-exists lsp-del lsp-app-lr
ovn-nbctl --if-exists lsp-del lsp-db-lr
ovn-nbctl --if-exists lrp-del lrp-demo-app
ovn-nbctl --if-exists lrp-del lrp-demo-db
ovn-nbctl --if-exists ls-del ls-app
ovn-nbctl --if-exists ls-del ls-db
ovn-nbctl --if-exists lr-del lr-demo
for id in $(ovn-nbctl --bare --columns=_uuid list DHCP_Options); do ovn-nbctl destroy DHCP_Options "$id"; done
'
echo "==> Cleanup done."
```

---

Souhaites-tu maintenant que je t’ajoute un **Atelier 2 bis**, avec :

* lancement d’un petit serveur HTTP dans `vm-db`,
* un `curl` depuis `vm-app` pour vérifier les ACL TCP/80,
* et une visualisation du flux via `ovn-trace` ?
