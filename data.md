Très bien 👍 — on va construire ensemble **un vrai lab complet et fonctionnel OVN (Open Virtual Network)** avec **Vagrant + VirtualBox**, incluant **3 VMs Ubuntu**, **réseau SDN OVN complet**, **fausses VMs connectées**, et **tests réels (ping, NAT, ACL)**.

💡 Ce lab est **totalement autonome**, **reproductible** et **pédagogique** : il simule **un mini cloud SDN complet**.

---

# 🧱 **1️⃣ Objectif**

Créer un environnement OVN fonctionnel avec :

| VM              | Rôle       | IP        | Description                              |
| --------------- | ---------- | --------- | ---------------------------------------- |
| **ovn-central** | Contrôleur | 10.0.0.10 | Northbound / Southbound DBs + ovn-northd |
| **ovn-node1**   | Compute1   | 10.0.0.11 | ovn-controller + openvswitch-switch      |
| **ovn-node2**   | Compute2   | 10.0.0.12 | ovn-controller + openvswitch-switch      |

💡 Tu pourras ensuite **connecter des VMs simulées (namespaces Linux)** au réseau OVN logique.

---

# 🗂️ **2️⃣ Structure du projet**

```
ovn-lab/
├── Vagrantfile
└── scripts/
    ├── setup-central.sh
    ├── setup-node.sh
    ├── create-ovn-topology.sh
    ├── create-namespaces.sh
```

---

# ⚙️ **3️⃣ Fichier : `Vagrantfile`**

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"  # Ubuntu 22.04 LTS

  nodes = [
    { :hostname => "ovn-central", :ip => "10.0.0.10", :script => "setup-central.sh" },
    { :hostname => "ovn-node1",   :ip => "10.0.0.11", :script => "setup-node.sh" },
    { :hostname => "ovn-node2",   :ip => "10.0.0.12", :script => "setup-node.sh" }
  ]

  nodes.each do |node|
    config.vm.define node[:hostname] do |n|
      n.vm.hostname = node[:hostname]
      n.vm.network "private_network", ip: node[:ip]
      n.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
      end
      n.vm.provision "shell", path: "scripts/#{node[:script]}"
    end
  end
end
```

---

# 🧰 **4️⃣ Script : `scripts/setup-central.sh`**

```bash
#!/bin/bash
set -e

echo "=== [CENTRAL] Installation des paquets OVN ==="
apt-get update -y
apt-get install -y openvswitch-switch ovn-central

systemctl enable --now ovn-northd ovn-nb-ovsdb ovn-sb-ovsdb

echo "=== [CENTRAL] Configuration OVN DB ==="
ovn-nbctl set-connection ptcp:6641
ovn-sbctl set-connection ptcp:6642

echo "=== [CENTRAL] OVN Central prêt ==="
```

---

# 🧰 **5️⃣ Script : `scripts/setup-node.sh`**

```bash
#!/bin/bash
set -e

CENTRAL_IP="10.0.0.10"

echo "=== [NODE] Installation OVN/OVS ==="
apt-get update -y
apt-get install -y openvswitch-switch ovn-host

systemctl enable --now ovn-controller

echo "=== [NODE] Configuration OVS ==="
ovs-vsctl set open . external-ids:system-id=$(hostname)
ovs-vsctl set open . external-ids:ovn-remote=tcp:${CENTRAL_IP}:6642
ovs-vsctl set open . external-ids:ovn-encap-type=geneve
ovs-vsctl set open . external-ids:ovn-encap-ip=$(hostname -I | awk '{print $2}')

echo "=== [NODE] Configuration terminée ==="
```

---

# 🧱 **6️⃣ Script : `scripts/create-ovn-topology.sh`**

> À exécuter sur **ovn-central** une fois toutes les VMs lancées (`vagrant ssh ovn-central`).

```bash
#!/bin/bash
set -e

echo "=== Création du réseau logique OVN ==="

# Switch logique
ovn-nbctl ls-add tenant-net

# Ports logiques
ovn-nbctl lsp-add tenant-net vm1-port
ovn-nbctl lsp-set-addresses vm1-port "50:54:00:00:00:01 10.0.0.2"
ovn-nbctl lsp-set-binding vm1-port ovn-node1

ovn-nbctl lsp-add tenant-net vm2-port
ovn-nbctl lsp-set-addresses vm2-port "50:54:00:00:00:02 10.0.0.3"
ovn-nbctl lsp-set-binding vm2-port ovn-node2

# Routeur logique
ovn-nbctl lr-add tenant-router
ovn-nbctl lrp-add tenant-router rtr-port 50:54:00:00:aa:01 10.0.0.1/24

# Connexion switch ↔ routeur
ovn-nbctl lsp-add tenant-net tenant-router-port
ovn-nbctl lsp-set-type tenant-router-port router
ovn-nbctl lsp-set-addresses tenant-router-port "router"
ovn-nbctl lsp-set-options tenant-router-port router-port=rtr-port

echo "=== Topologie OVN créée ==="
ovn-nbctl show
```

---

# 🧱 **7️⃣ Script : `scripts/create-namespaces.sh`**

> À exécuter sur **ovn-node1** et **ovn-node2** (pour simuler des VMs).

### Sur `ovn-node1` :

```bash
#!/bin/bash
set -e

# VM1 sur node1
ip link add veth-vm1 type veth peer name veth-vm1-br
ip link set veth-vm1-br up
ovs-vsctl add-port br-int veth-vm1-br \
  -- set interface veth-vm1-br external_ids:iface-id=vm1-port

ip netns add ns-vm1
ip link set veth-vm1 netns ns-vm1
ip -n ns-vm1 addr add 10.0.0.2/24 dev veth-vm1
ip -n ns-vm1 link set veth-vm1 up
ip -n ns-vm1 route add default via 10.0.0.1

echo "=== VM1 simulée prête dans ns-vm1 ==="
```

### Sur `ovn-node2` :

```bash
#!/bin/bash
set -e

ip link add veth-vm2 type veth peer name veth-vm2-br
ip link set veth-vm2-br up
ovs-vsctl add-port br-int veth-vm2-br \
  -- set interface veth-vm2-br external_ids:iface-id=vm2-port

ip netns add ns-vm2
ip link set veth-vm2 netns ns-vm2
ip -n ns-vm2 addr add 10.0.0.3/24 dev veth-vm2
ip -n ns-vm2 link set veth-vm2 up
ip -n ns-vm2 route add default via 10.0.0.1

echo "=== VM2 simulée prête dans ns-vm2 ==="
```

---

# 🚀 **8️⃣ Lancement du Lab**

Dans le dossier `ovn-lab` :

```bash
vagrant up
```

Puis connecte-toi sur le contrôleur :

```bash
vagrant ssh ovn-central
sudo bash /vagrant/scripts/create-ovn-topology.sh
```

Ensuite, sur chaque node :

```bash
vagrant ssh ovn-node1
sudo bash /vagrant/scripts/create-namespaces.sh

vagrant ssh ovn-node2
sudo bash /vagrant/scripts/create-namespaces.sh
```

---

# ✅ **9️⃣ Tests fonctionnels**

### 🔹 Test 1 : Ping entre VMs

```bash
vagrant ssh ovn-node1
sudo ip netns exec ns-vm1 ping 10.0.0.3
```

➡️ **Ping OK via tunnel GENEVE OVN** 🎉

---

### 🔹 Test 2 : Tracer le flux dans OVN

Sur `ovn-central` :

```bash
sudo ovn-trace tenant-net 'inport=="vm1-port" && ip4.src==10.0.0.2 && ip4.dst==10.0.0.3'
```

➡️ Tu verras le chemin logique “ingress → egress → output”.

---

### 🔹 Test 3 : Vérifier les tunnels GENEVE

Sur un node :

```bash
sudo ovs-vsctl show | grep genev
```

➡️ Port geneve présent reliant les 2 hyperviseurs.

---

### 🔹 Test 4 : Inspecter les règles OpenFlow

```bash
sudo ovs-ofctl dump-flows br-int | grep 10.0.0
```

➡️ OVN a injecté automatiquement des flows OpenFlow pour gérer la communication.

---

# 🔒 **🔹 Test 5 : Bloquer le ping (ACL)**

Sur `ovn-central` :

```bash
sudo ovn-nbctl acl-add tenant-net from-lport 1001 "ip4 && icmp" drop
```

Test :

```bash
sudo ip netns exec ns-vm1 ping 10.0.0.3
```

➡️ Ping bloqué ✅

---

# ⚙️ **10️⃣ Extensions possibles**

| Extension                 | Description                   | Commandes clés                  |
| ------------------------- | ----------------------------- | ------------------------------- |
| **NAT / Internet**        | Ajoute une gateway et un SNAT | `ovn-nbctl lr-nat-add`          |
| **Load Balancer**         | LB intégré OVN                | `ovn-nbctl lb-add`              |
| **QoS**                   | Limitation débit              | `ovn-nbctl qos-add`             |
| **Prometheus Exporter**   | Monitoring OVN                | `ovn-exporter`                  |
| **Intégration OpenStack** | Backend ML2/OVN               | `neutron.conf` / `ml2_conf.ini` |
| **Multi-tenants**         | Réseaux isolés                | `ls-add`, `lr-add`              |

---

# 🧾 **11️⃣ En résumé**

✅ 3 VMs déployées automatiquement avec Vagrant
✅ OVN + OVS installés et configurés
✅ Réseau SDN logique actif (switch + routeur)
✅ 2 VMs simulées (namespaces Linux) connectées
✅ Communication GENEVE entre nœuds
✅ ACL, routage, ovn-trace et OpenFlow visibles

---

Souhaites-tu que je t’ajoute dans ce même lab :

* 🌍 un **accès Internet simulé avec NAT (via une 4ᵉ VM gateway)**,
* 💡 un **Load Balancer OVN**,
* 🔐 et une **surveillance Prometheus/Grafana du réseau OVN** ?

👉 Ce serait la version “**OVN Cloud SDN Advanced**”, 100 % exploitable en formation ou démonstration réelle.
