Parfait — voici un **lab OVN “mini-cloud”** qui tourne **entièrement en local** sur ton Mac M3 via **Colima + Docker**.
Il met en place :

* **ovn-central** (NB/SB DB + northd)
* **2 nœuds** avec **OVS + ovn-controller** (`node1`, `node2`)
* **2 hôtes “VM”** (conteneurs `h1`, `h2`) branchés chacun sur un nœud via **br-int**
* Un **Logical Switch** `lsw0` avec 2 **Logical Ports** (`sw0-p1`, `sw0-p2`)
* Test de connectivité **h1 ↔ h2** orchestrée par **OVN** (aucune règle OpenFlow manuelle)

---

# 0) Démarrer Colima (une fois)

```bash
brew install colima docker
colima start --arch x86_64 --vm-type qemu --cpu 4 --memory 6 --disk 40
```

> On force `x86_64` pour éviter les frictions d’images. (Tu pourras passer en ARM plus tard avec des images arm64.)

---

# 1) Arborescence

```
ovn-lab/
├─ docker-compose.yml
├─ central/
│  ├─ Dockerfile
│  └─ entrypoint.sh
├─ host/
│  ├─ Dockerfile
│  └─ entrypoint.sh
└─ scripts/
   ├─ bootstrap_ovn.sh
   ├─ wire_hosts.sh
   └─ teardown.sh
```

Crée les fichiers suivants.

---

## `docker-compose.yml`

```yaml
version: "3.9"

services:
  ovn-central:
    build: ./central
    container_name: ovn-central
    privileged: true
    cap_add: [NET_ADMIN, SYS_MODULE]
    networks: [mgmt]
    ports:
      - "6641:6641"   # OVN NB DB
      - "6642:6642"   # OVN SB DB

  node1:
    build: ./host
    container_name: node1
    privileged: true
    cap_add: [NET_ADMIN, SYS_MODULE]
    networks: [mgmt]
    environment:
      - OVN_REMOTE=ovn-central
      - OVN_ENCAP=geneve

  node2:
    build: ./host
    container_name: node2
    privileged: true
    cap_add: [NET_ADMIN, SYS_MODULE]
    networks: [mgmt]
    environment:
      - OVN_REMOTE=ovn-central
      - OVN_ENCAP=geneve

  h1:
    image: ubuntu:24.04
    container_name: h1
    command: sleep infinity
    privileged: true
    network_mode: "none"
    cap_add: [NET_ADMIN]

  h2:
    image: ubuntu:24.04
    container_name: h2
    command: sleep infinity
    privileged: true
    network_mode: "none"
    cap_add: [NET_ADMIN]

networks:
  mgmt:
    driver: bridge
```

---

## `central/Dockerfile`

```dockerfile
FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y openvswitch-switch ovn-central iproute2 net-tools && \
    rm -rf /var/lib/apt/lists/*
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

## `central/entrypoint.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

service openvswitch-switch start || true

# Démarre les DB OVN + northd (helpers officiels)
ovn-ctl start_nb_ovsdb
ovn-ctl start_sb_ovsdb
ovn-ctl start_northd

echo "[central] OVN NB/SB/northd démarrés."
# Garde le conteneur en vie
tail -f /var/log/openvswitch/ovsdb-server-nb.log /var/log/openvswitch/ovsdb-server-sb.log 2>/dev/null || \
  bash -c "while true; do sleep 3600; done"
```

---

## `host/Dockerfile`

```dockerfile
FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y openvswitch-switch ovn-host iproute2 net-tools tcpdump && \
    rm -rf /var/lib/apt/lists/*
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

## `host/entrypoint.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

service openvswitch-switch start || true

# Bridge d'intégration géré par OVN
ovs-vsctl --may-exist add-br br-int
ovs-vsctl set open . external-ids:ovn-bridge=br-int

# Cible NB/SB ovn-central (Docker DNS résout 'ovn-central')
: "${OVN_REMOTE:=ovn-central}"
: "${OVN_ENCAP:=geneve}"

# Adresse d'encapsulation = IP mgmt de ce conteneur
ENCAP_IP=$(hostname -I | awk '{print $1}')

ovs-vsctl set open . external-ids:ovn-remote="tcp:${OVN_REMOTE}:6642" \
                       external-ids:ovn-nb="tcp:${OVN_REMOTE}:6641" \
                       external-ids:ovn-encap-type="${OVN_ENCAP}" \
                       external-ids:ovn-encap-ip="${ENCAP_IP}" \
                       external-ids:system-id="$(hostname)"

# Démarre ovn-controller (lié à br-int)
service ovn-host start || true
ovn-controller --pidfile --detach

echo "[host $(hostname)] ovn-controller en route. ENCAP_IP=${ENCAP_IP}"
tail -f /var/log/openvswitch/ovs-vswitchd.log 2>/dev/null || \
  bash -c "while true; do sleep 3600; done"
```

---

## `scripts/bootstrap_ovn.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[bootstrap] Création du logical switch et des ports…"

# Logical Switch
docker exec -it ovn-central ovn-nbctl --timeout=5 --if-exists ls-del lsw0
docker exec -it ovn-central ovn-nbctl ls-add lsw0

# Deux logical ports avec MAC/IP fixes (simple)
docker exec -it ovn-central ovn-nbctl --may-exist lsp-add lsw0 sw0-p1
docker exec -it ovn-central ovn-nbctl lsp-set-addresses sw0-p1 "50:54:00:00:00:01 10.10.0.11/24"

docker exec -it ovn-central ovn-nbctl --may-exist lsp-add lsw0 sw0-p2
docker exec -it ovn-central ovn-nbctl lsp-set-addresses sw0-p2 "50:54:00:00:00:02 10.10.0.12/24"

# Optionnel: autoriser l'ARP (par défaut oui) / No ls security here for simplicity

echo "[bootstrap] OVN NB configuré:"
docker exec -it ovn-central ovn-nbctl show
```

---

## `scripts/wire_hosts.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[wire] Récupération des PIDs…"
H1_PID=$(docker inspect -f '{{.State.Pid}}' h1)
H2_PID=$(docker inspect -f '{{.State.Pid}}' h2)
N1_PID=$(docker inspect -f '{{.State.Pid}}' node1)
N2_PID=$(docker inspect -f '{{.State.Pid}}' node2)

# Crée les paires veth (h1<->node1, h2<->node2)
echo "[wire] Création des veth…"
sudo ip link add veth-h1 type veth peer name veth-h1-int
sudo ip link add veth-h2 type veth peer name veth-h2-int

# Côté "hôtes" dans leurs namespaces
sudo ip link set veth-h1 netns ${H1_PID}
sudo ip link set veth-h2 netns ${H2_PID}

# Côtés "integration" dans les namespaces des nœuds
sudo ip link set veth-h1-int netns ${N1_PID}
sudo ip link set veth-h2-int netns ${N2_PID}

# UP + renommage côté hôtes
sudo nsenter -t ${H1_PID} -n ip link set veth-h1 name eth0 up
sudo nsenter -t ${H2_PID} -n ip link set veth-h2 name eth0 up

# Attribue IPs aux hôtes (en cohérence avec OVN NB)
sudo nsenter -t ${H1_PID} -n ip addr add 10.10.0.11/24 dev eth0
sudo nsenter -t ${H2_PID} -n ip addr add 10.10.0.12/24 dev eth0

# Monte les côtés "int"
sudo nsenter -t ${N1_PID} -n ip link set veth-h1-int up
sudo nsenter -t ${N2_PID} -n ip link set veth-h2-int up

# Attache les interfaces au br-int et lie les iface-id aux LSP OVN
docker exec -it node1 ovs-vsctl --may-exist add-port br-int veth-h1-int \
  -- set interface veth-h1-int external-ids:iface-id=sw0-p1 external-ids:attached-mac="50:54:00:00:00:01"

docker exec -it node2 ovs-vsctl --may-exist add-port br-int veth-h2-int \
  -- set interface veth-h2-int external-ids:iface-id=sw0-p2 external-ids:attached-mac="50:54:00:00:00:02"

echo "[wire] Branchement terminé."
echo "Test ping: docker exec -it h1 bash -lc 'apt update && apt -y install iputils-ping && ping -c 4 10.10.0.12'"
```

---

## `scripts/teardown.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[teardown] Nettoyage des veth…"
for IF in veth-h1 veth-h2 veth-h1-int veth-h2-int; do
  sudo ip link del $IF 2>/dev/null || true
done

echo "[teardown] Stop/Down docker-compose…"
docker compose down -v

echo "[teardown] OK."
```

---

# 2) Lancer le lab

Dans `ovn-lab/` :

```bash
docker compose up -d --build
bash scripts/bootstrap_ovn.sh
bash scripts/wire_hosts.sh
```

**Tester la connectivité via OVN :**

```bash
docker exec -it h1 bash -lc "apt update && apt -y install iputils-ping && ping -c 4 10.10.0.12"
```

**Observer l’état OVN/OVS :**

```bash
# Sur central (NB/SB)
docker exec -it ovn-central ovn-nbctl show
docker exec -it ovn-central ovn-sbctl show

# Sur les nœuds
docker exec -it node1 ovs-vsctl show
docker exec -it node2 ovs-vsctl show
```

Tu verras que **OVN revendique automatiquement** `sw0-p1` sur `node1` et `sw0-p2` sur `node2` (via `ovn-controller`), programme **OVS/br-int** en conséquence, et **le trafic h1↔h2 passe** sans arrosage L2 sauvage.

---

# 3) Détruire

```bash
bash scripts/teardown.sh
```

---

## ✅ Réalisme

* **Plan de contrôle OVN (NB/SB/northd)** : identique prod.
* **Plan de données (OVS/br-int)** : identique OpenStack ML2/OVN.
* **Binding lport ↔ iface-id** : conforme.
* **Limites** : mono-hôte (tout tourne dans la VM Colima), pas de DPDK/SR-IOV, perfs moindres que bare-metal.
  👉 **Idéal pour la compréhension, le débogage logique et des TP avancés.**

Si tu veux, je peux t’ajouter un **Logical Router** (LR), un **switch L2 supplémentaire**, **NAT**, et **DHCP OVN** pour que les IPs des hôtes soient **attribuées dynamiquement**.
