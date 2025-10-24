Excellente question 👌
👉 Oui, **tu peux parfaitement réaliser l’Atelier 1 (Installation + configuration du lab OVN)** **sur Colima**, sans VirtualBox ni Vagrant.
Colima te sert ici de **mini-cluster Linux local**, dans lequel tu vas exécuter trois conteneurs Ubuntu simulant :

* 1 nœud **control** (avec `ovn-northd`, NB et SB DBs),
* 2 nœuds **compute** (avec `ovn-controller` et `openvswitch-switch`).

---

## 🧱 Topologie Colima

```
+-------------------------------------------------------+
| Colima VM (Docker / Podman sur macOS)                 |
|-------------------------------------------------------|
| Container ovn-control   : ovn-northd + NB/SB DBs      |
| Container ovn-host1     : ovn-controller + OVS        |
| Container ovn-host2     : ovn-controller + OVS        |
| Réseau Docker bridge "ovn-net" (simulateur d’underlay)|
+-------------------------------------------------------+
```

Les communications inter-nœuds se feront via **Geneve (UDP/6081)** sur ce réseau.

---

## ⚙️ 1️⃣ Préparation

### a) Démarrer Colima

```bash
brew install colima docker
colima start --cpu 4 --memory 8 --vm-type vz --arch aarch64
```

### b) Créer le réseau Docker

```bash
docker network create ovn-net --subnet 172.18.0.0/16
```

---

## ⚙️ 2️⃣ Création des conteneurs

```bash
docker run -d --privileged --name ovn-control --hostname ovn-control \
  --network ovn-net --ip 172.18.0.10 ubuntu:24.04 sleep infinity

docker run -d --privileged --name ovn-host1 --hostname ovn-host1 \
  --network ovn-net --ip 172.18.0.11 ubuntu:24.04 sleep infinity

docker run -d --privileged --name ovn-host2 --hostname ovn-host2 \
  --network ovn-net --ip 172.18.0.12 ubuntu:24.04 sleep infinity
```

---

## ⚙️ 3️⃣ Installation des paquets

Dans chaque conteneur :

```bash
apt update
apt install -y openvswitch-switch ovn-central ovn-host iproute2 iputils-ping
```

---

## ⚙️ 4️⃣ Configuration des rôles

### Sur **ovn-control**

```bash
systemctl enable --now openvswitch-switch
ovn-nbctl set-connection ptcp:6641:0.0.0.0
ovn-sbctl set-connection ptcp:6642:0.0.0.0
systemctl enable --now ovn-northd
```

### Sur **ovn-host1** et **ovn-host2**

```bash
systemctl enable --now openvswitch-switch
ovs-vsctl set open_vswitch . external_ids:system-id=$(hostname)
ovs-vsctl set open_vswitch . external_ids:ovn-remote="tcp:172.18.0.10:6642"
ovs-vsctl set open_vswitch . external_ids:ovn-encap-type=geneve
ovs-vsctl set open_vswitch . external_ids:ovn-encap-ip=$(hostname -I | awk '{print $1}')
systemctl enable --now ovn-controller
```

---

## ⚙️ 5️⃣ Création des bridges

Dans **chaque conteneur** :

```bash
ovs-vsctl add-br br-int
ovs-vsctl add-br br-ex
ovs-vsctl add-br br-local
```

Optionnel : connecter une interface virtuelle à `br-ex` pour les tests externes.

---

## ⚙️ 6️⃣ Vérifications

Sur le control :

```bash
ovn-sbctl list Chassis
```

> Doit afficher `ovn-host1` et `ovn-host2` avec leur IP Geneve.

Sur chaque host :

```bash
ovs-vsctl show
ovn-appctl -t ovn-controller connection-status
```

✅ Attendu : `connected`.

---

## 🧠 7️⃣ Étape suivante

Ce lab Colima correspond exactement au **socle de l’Atelier 1** :
tu as désormais les trois VMs (conteneurs) prêtes pour l’**Atelier 2 – Réseau logique VM1 ↔ Router ↔ VM2**, où tu pourras :

* créer tes Logical Switches / Router ;
* ajouter les ACLs / NAT ;
* et tracer les flux de bout en bout.

---

Souhaites-tu que je te prépare le **docker-compose.yml + scripts d’initialisation** pour automatiser cet atelier 1 (installation + bridges + services lancés) ?
→ Tu pourrais alors tout démarrer sur Colima en une commande :
`docker compose up -d`.
