Parfait 👌
Voici la **procédure complète d’installation du lab OVN sous Colima + Docker** pour exécuter l’exercice sur les flux logiques et les règles OpenFlow.
Tout est reproductible sur macOS ou Linux (et même WSL2 sous Windows).

---

# 🧩 **Installation du lab OVN avec Colima**

## 🧠 1️⃣ Prérequis sur ton système

Assure-toi d’avoir :

```bash
brew install colima docker docker-compose
```

Puis lance Colima avec le support réseau :

```bash
colima start --cpu 4 --memory 4 --network-address
```

> Vérifie :

```bash
docker ps
```

Tu dois voir que le démon Docker répond bien.

---

## ⚙️ 2️⃣ Structure du lab

Le lab comporte trois conteneurs :

| Nom           | Rôle                   | Contenu principal                              |
| ------------- | ---------------------- | ---------------------------------------------- |
| `ovn-control` | Contrôleur central OVN | NB/SB DB, `ovn-northd`                         |
| `ovn-host1`   | Hôte de calcul 1       | `ovn-controller`, `ovs`, VM simulée : `vm-app` |
| `ovn-host2`   | Hôte de calcul 2       | `ovn-controller`, `ovs`, VM simulée : `vm-db`  |

---

## 🧰 3️⃣ Création du dossier

Crée un dossier de travail :

```bash
mkdir -p ~/ovn-colima-lab && cd ~/ovn-colima-lab
```

---

## 📦 4️⃣ Contenu du `docker-compose.yml`

Crée le fichier suivant :

```yaml
version: '3.8'

services:
  ovn-control:
    image: ovn-org/ovn:22.03
    container_name: ovn-control
    privileged: true
    networks:
      ovn-net:
        ipv4_address: 172.20.0.10
    command: >
      bash -c "
        /usr/share/openvswitch/scripts/ovs-ctl start --system-id=random;
        /usr/share/ovn/scripts/ovn-ctl start_northd;
        tail -f /dev/null
      "

  ovn-host1:
    image: ovn-org/ovn:22.03
    container_name: ovn-host1
    privileged: true
    depends_on:
      - ovn-control
    networks:
      ovn-net:
        ipv4_address: 172.20.0.11
    command: >
      bash -c "
        /usr/share/openvswitch/scripts/ovs-ctl start --system-id=random;
        /usr/share/ovn/scripts/ovn-ctl start_controller;
        tail -f /dev/null
      "

  ovn-host2:
    image: ovn-org/ovn:22.03
    container_name: ovn-host2
    privileged: true
    depends_on:
      - ovn-control
    networks:
      ovn-net:
        ipv4_address: 172.20.0.12
    command: >
      bash -c "
        /usr/share/openvswitch/scripts/ovs-ctl start --system-id=random;
        /usr/share/ovn/scripts/ovn-ctl start_controller;
        tail -f /dev/null
      "

networks:
  ovn-net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/24
```

---

## 🌐 5️⃣ Lancer le lab

```bash
docker-compose up -d
docker ps
```

Tu dois voir :

```
ovn-control
ovn-host1
ovn-host2
```

---

## 🔗 6️⃣ Configurer OVN (Atelier 1 résumé)

### A. Initialiser la base centrale

```bash
docker exec -it ovn-control bash -lc "
ovs-vsctl set open . external_ids:ovn-remote=tcp:172.20.0.10:6642,tcp:172.20.0.10:6641
ovs-vsctl set open . external_ids:ovn-encap-ip=172.20.0.10
ovs-vsctl set open . external_ids:ovn-encap-type=geneve
"
```

### B. Enregistrer les hôtes (1 et 2)

```bash
for i in 1 2; do
  docker exec -it ovn-host$i bash -lc "
  ovs-vsctl set open . external_ids:system-id=host$i
  ovs-vsctl set open . external_ids:ovn-remote=tcp:172.20.0.10:6642,tcp:172.20.0.10:6641
  ovs-vsctl set open . external_ids:ovn-encap-ip=172.20.0.1$i
  ovs-vsctl set open . external_ids:ovn-encap-type=geneve
  "
done
```

### C. Vérifier la synchronisation

```bash
docker exec -it ovn-control bash -lc "ovn-sbctl list Chassis"
```

Tu devrais voir `host1` et `host2` enregistrés.

---

## 🧩 7️⃣ Créer un réseau logique minimal

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl ls-add ls-app
ovn-nbctl ls-add ls-db
ovn-nbctl lr-add lr-demo

# Ports et liaisons
ovn-nbctl lrp-add lr-demo lrp-demo-app fa:16:3e:10:10:10 10.0.10.1/24
ovn-nbctl lrp-add lr-demo lrp-demo-db fa:16:3e:20:20:20 10.0.20.1/24
ovn-nbctl lsp-add ls-app lsp-app-lr
ovn-nbctl lsp-set-type lsp-app-lr router
ovn-nbctl lsp-set-addresses lsp-app-lr router
ovn-nbctl lsp-set-options lsp-app-lr router-port=lrp-demo-app
ovn-nbctl lsp-add ls-db lsp-db-lr
ovn-nbctl lsp-set-type lsp-db-lr router
ovn-nbctl lsp-set-addresses lsp-db-lr router
ovn-nbctl lsp-set-options lsp-db-lr router-port=lrp-demo-db
'

echo "Logical topology ready"
```

---

## 🧪 8️⃣ Simuler les VMs

### A. Créer namespaces sur host1 et host2

```bash
docker exec -it ovn-host1 bash -lc '
ip netns add vm-app
ip link add vm-app-veth type veth peer name br-int-veth
ip link set vm-app-veth netns vm-app
ip netns exec vm-app ip addr add 10.0.10.10/24 dev vm-app-veth
ip netns exec vm-app ip link set vm-app-veth up
ovs-vsctl add-port br-int br-int-veth -- set interface br-int-veth external_ids:iface-id=vm-app
ip netns exec vm-app ip route add default via 10.0.10.1
'
```

```bash
docker exec -it ovn-host2 bash -lc '
ip netns add vm-db
ip link add vm-db-veth type veth peer name br-int-veth
ip link set vm-db-veth netns vm-db
ip netns exec vm-db ip addr add 10.0.20.20/24 dev vm-db-veth
ip netns exec vm-db ip link set vm-db-veth up
ovs-vsctl add-port br-int br-int-veth -- set interface br-int-veth external_ids:iface-id=vm-db
ip netns exec vm-db ip route add default via 10.0.20.1
'
```

---

## ✅ 9️⃣ Vérification finale

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

Tu dois obtenir :

```
64 bytes from 10.0.20.20: icmp_seq=1 ttl=63 time=0.5 ms
```

---

## 🚀 10️⃣ Exécuter ensuite les exercices pratiques

Tu peux maintenant passer à l’étape :

* **Atelier OpenFlow / Correlation**
* **Suppression d’une règle / perte de connectivité**

en suivant les scripts précédents (`of-exo-setup.sh`, `of-exo-break-logical.sh`, etc.).

---

Souhaites-tu que je te crée un **script `setup-lab.sh` complet** (copier-coller unique) qui fait tout automatiquement : démarrage de Colima, `docker-compose up`, config OVN, création LS/LR et VMs ?
👉 Ça te donnerait un lab prêt en 2 minutes.
