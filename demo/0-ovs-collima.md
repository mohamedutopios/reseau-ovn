Excellent choix 🔥
L’**option 3 (Docker + Colima sur Mac M3)** est **très pertinente** : elle permet de créer **un vrai mini-lab réseau fonctionnel** sans cloud, **100 % local**, et **relativement proche d’un lab réel** — à quelques exceptions près (je t’explique lesquelles juste après).

---

# 🧪 LAB : Open vSwitch avec Docker + Colima sur Mac M3

## 🎯 Objectif

Créer un **lab réseau OVS** local sur ton MacBook Pro M3, avec :

* **1 bridge OVS (`br0`)**
* **2 conteneurs Ubuntu (`vm1` et `vm2`)**
* Chaque conteneur connecté à un port virtuel du bridge
* Test de **connectivité (ping)** et observation du **plan de données**

---

## 🧱 1. Pré-requis

### 🧰 Installe Homebrew (si tu ne l’as pas)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 🧰 Installe Colima et Docker CLI

```bash
brew install colima docker
```

### 🧰 Démarre Colima avec architecture x86_64

⚠️ important pour compatibilité OVS :

```bash
colima start --arch x86_64 --vm-type qemu --memory 4
```

Cela démarre une VM Linux légère sous QEMU où Docker tournera.

---

## 🐳 2. Crée un réseau et des conteneurs Ubuntu

### 🧱 Lance deux conteneurs Ubuntu

```bash
docker run -d --name vm1 --privileged --network none ubuntu sleep infinity
docker run -d --name vm2 --privileged --network none ubuntu sleep infinity
```

> `--privileged` est nécessaire pour manipuler les interfaces réseau dans les conteneurs.

---

## 🔧 3. Installe Open vSwitch sur l’hôte Docker (Colima)

Entre dans le shell de la VM Colima :

```bash
colima ssh
```

Installe OVS :

```bash
sudo apt update && sudo apt install -y openvswitch-switch iproute2 net-tools
```

Vérifie :

```bash
sudo ovs-vsctl show
```

---

## 🌉 4. Crée un bridge OVS et connecte les conteneurs

Toujours dans la VM Colima :

### Crée le bridge

```bash
sudo ovs-vsctl add-br br0
```

### Identifie les interfaces réseau des conteneurs

Liste les interfaces “veth” liées à Docker :

```bash
sudo ip link show
```

Tu vas en créer deux paires veth manuellement :

```bash
sudo ip link add veth-vm1 type veth peer name eth0-vm1
sudo ip link add veth-vm2 type veth peer name eth0-vm2
```

### Connecte les paires au bridge

```bash
sudo ovs-vsctl add-port br0 veth-vm1
sudo ovs-vsctl add-port br0 veth-vm2
```

### Connecte les interfaces opposées aux conteneurs

Obtiens les PIDs des conteneurs :

```bash
docker inspect -f '{{.State.Pid}}' vm1
docker inspect -f '{{.State.Pid}}' vm2
```

Puis déplace les interfaces dans les namespaces réseau :

```bash
sudo ip link set eth0-vm1 netns <PID_VM1>
sudo ip link set eth0-vm2 netns <PID_VM2>
```

---

## 🧩 5. Configure le réseau dans les conteneurs

Entre dans `vm1` :

```bash
docker exec -it vm1 bash
```

À l’intérieur :

```bash
apt update && apt install -y iproute2 iputils-ping net-tools
ip link set eth0-vm1 up
ip addr add 10.10.0.1/24 dev eth0-vm1
```

Fais pareil dans `vm2` :

```bash
docker exec -it vm2 bash
```

```bash
apt update && apt install -y iproute2 iputils-ping net-tools
ip link set eth0-vm2 up
ip addr add 10.10.0.2/24 dev eth0-vm2
```

---

## 🌐 6. Teste la connectivité

Depuis `vm1` :

```bash
ping -c 4 10.10.0.2
```

✅ Tu devrais voir les paquets passer à travers ton **bridge OVS (`br0`)**.

---

## 🔍 7. Observe les flux dans OVS

Sur l’hôte Colima :

```bash
sudo ovs-ofctl show br0
sudo ovs-ofctl dump-flows br0
```

Tu verras les règles automatiques installées pour le trafic entre les deux ports.
Tu peux ensuite t’amuser à :

* Ajouter des règles OpenFlow manuelles
* Bloquer ou rediriger des paquets
* Compter les flux

Exemple :

```bash
sudo ovs-ofctl add-flow br0 "in_port=1,actions=drop"
```

---

# 🧠 Réalisme du Lab

| Composant                               | Fidélité par rapport à un vrai lab               | Commentaire                                         |
| --------------------------------------- | ------------------------------------------------ | --------------------------------------------------- |
| **Bridge OVS**                          | ✅ 100 % réel                                     | OVS tourne réellement dans un vrai Linux            |
| **Ports / Veth pairs**                  | ✅ Identiques à un vrai réseau virtuel            | Même structure que sur KVM ou OpenStack             |
| **Conteneurs Ubuntu**                   | ✅ Similaire à des VMs légères                    | Équivalents à des machines dans un même hyperviseur |
| **Routage, IP, ping**                   | ✅ Exactement comme sur un réseau physique        | Protocole IP réel                                   |
| **Performances**                        | ⚠️ Légèrement réduites (émulation x86 sur ARM)   | Suffisant pour des labs éducatifs                   |
| **Accès au hardware (NIC, KVM)**        | ❌ Limité                                         | Pas de vrai kernel module sur macOS                 |
| **OVN / OpenFlow distribué multi-node** | ⚠️ Faisable avec Docker Compose multi-conteneurs | Moins fluide qu’un vrai cluster Linux               |

🟢 En résumé :

> ✅ C’est **très proche de la réalité** pour un lab pédagogique et pour comprendre les mécanismes internes d’OVS et SDN.
> ⚠️ Pour du multi-hôte ou de la performance réseau avancée (VXLAN, Geneve, DPDK), il vaut mieux utiliser des VMs Linux x86 (sur serveur ou cloud).

---

Souhaites-tu que je t’étende ce lab vers **OVN (Open Virtual Network)** pour simuler un mini-contrôleur et deux nœuds compute — toujours via Docker + Colima sur ton Mac M3 ?
👉 Ce serait la suite logique, très formatrice (avec Northbound DB, Southbound DB et logique distribuée).
