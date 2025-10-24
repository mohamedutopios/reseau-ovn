Parfait 👍 tu veux donc **le détail complet du dossier `ovn-colima-lab`**, puisque le téléchargement du zip n’a pas fonctionné.
Voici **tous les fichiers et leur contenu exact**, pour que tu puisses les recréer **manuellement sur ton Mac** (dans un dossier, par ex. `~/labs/ovn-colima-lab`).

---

# 📁 Structure du projet

```
ovn-colima-lab/
├── docker-compose.yml
└── scripts/
    ├── bootstrap-common.sh
    ├── bootstrap-control.sh
    └── bootstrap-host.sh
```

---

## 🧩 1. `docker-compose.yml`

```yaml
version: "3.9"

networks:
  ovn-net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.18.0.0/16

services:
  ovn-control:
    image: ubuntu:24.04
    container_name: ovn-control
    hostname: ovn-control
    privileged: true
    networks:
      ovn-net:
        ipv4_address: 172.18.0.10
    volumes:
      - ./scripts:/opt/scripts
    command: ["/bin/bash", "-lc", "/opt/scripts/bootstrap-control.sh && sleep infinity"]
    environment:
      - DEBIAN_FRONTEND=noninteractive

  ovn-host1:
    image: ubuntu:24.04
    container_name: ovn-host1
    hostname: ovn-host1
    privileged: true
    networks:
      ovn-net:
        ipv4_address: 172.18.0.11
    volumes:
      - ./scripts:/opt/scripts
    command: ["/bin/bash", "-lc", "/opt/scripts/bootstrap-host.sh && sleep infinity"]
    environment:
      - DEBIAN_FRONTEND=noninteractive

  ovn-host2:
    image: ubuntu:24.04
    container_name: ovn-host2
    hostname: ovn-host2
    privileged: true
    networks:
      ovn-net:
        ipv4_address: 172.18.0.12
    volumes:
      - ./scripts:/opt/scripts
    command: ["/bin/bash", "-lc", "/opt/scripts/bootstrap-host.sh && sleep infinity"]
    environment:
      - DEBIAN_FRONTEND=noninteractive
```

🧠 **Ce que fait ce fichier :**

* Crée un **réseau Docker privé** `ovn-net` (`172.18.0.0/16`)
* Démarre 3 conteneurs :

  * `ovn-control` : DBs + northd
  * `ovn-host1`, `ovn-host2` : contrôleurs + OVS
* Monte le dossier `scripts` dans `/opt/scripts`
* Exécute les scripts d’amorçage

---

## 🧩 2. `scripts/bootstrap-common.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

export DEBIAN_FRONTEND=noninteractive

apt-get update -y
apt-get install -y --no-install-recommends \
  ca-certificates iproute2 iputils-ping net-tools \
  openvswitch-switch ovn-host ovn-central \
  jq curl nano less

# Démarrage d’Open vSwitch sans systemd
/usr/share/openvswitch/scripts/ovs-ctl start --system-id="$(hostname)"

# Création des bridges standards
ovs-vsctl --may-exist add-br br-int
ovs-vsctl --may-exist add-br br-ex
ovs-vsctl --may-exist add-br br-local

# Vérification rapide
ovs-vsctl show
```

🧠 Ce script prépare tous les conteneurs :

* installe OVS + OVN,
* crée les bridges `br-int`, `br-ex`, `br-local`,
* démarre le datapath.

---

## 🧩 3. `scripts/bootstrap-control.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

/opt/scripts/bootstrap-common.sh

# Lancer ovn-northd + DBs NB/SB (sans systemd)
ovn-ctl --db-nb-ssl=no --db-sb-ssl=no start_northd

# Expose NB/SB sur TCP pour les autres nœuds
sleep 2
ovn-nbctl set-connection ptcp:6641:0.0.0.0
ovn-sbctl set-connection ptcp:6642:0.0.0.0

echo "[control] OVN central ready:"
echo "  NB DB: tcp:172.18.0.10:6641"
echo "  SB DB: tcp:172.18.0.10:6642"

# Quelques alias pratiques
cat >/root/.bashrc <<'EOF'
alias onb='ovn-nbctl'
alias osb='ovn-sbctl'
alias ovs='ovs-vsctl'
EOF
```

🧠 **Ce qu’il fait :**

* Lance `ovn-northd` (le cœur de la logique OVN)
* Active les connexions TCP :

  * NB DB : port **6641**
  * SB DB : port **6642**
* Affiche une confirmation à l’écran

---

## 🧩 4. `scripts/bootstrap-host.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

/opt/scripts/bootstrap-common.sh

# Récupère l’adresse IP du conteneur
HOST_IP=$(ip -4 addr show eth0 | awk '/inet /{print $2}' | cut -d/ -f1)

# Configuration du contrôleur OVN
ovs-vsctl set open_vswitch . external_ids:system-id="$(hostname)"
ovs-vsctl set open_vswitch . external_ids:ovn-remote="tcp:172.18.0.10:6642"
ovs-vsctl set open_vswitch . external_ids:ovn-encap-type="geneve"
ovs-vsctl set open_vswitch . external_ids:ovn-encap-ip="$HOST_IP"

# Lancer ovn-controller sans systemd
ovn-ctl start_controller

echo "[host $(hostname)] Registered with SB at tcp:172.18.0.10:6642 (encap-ip=$HOST_IP)"
```

🧠 **Ce qu’il fait :**

* Configure chaque host avec :

  * `system-id` unique = nom du conteneur
  * `encap-type=geneve`
  * `encap-ip` = IP du conteneur
  * `ovn-remote` = `tcp:172.18.0.10:6642`
* Lance `ovn-controller`
* Vérifie l’enregistrement dans la SB DB

---

## ✅ Lancement du lab

Dans le dossier `ovn-colima-lab/` :

```bash
docker compose up -d
```

Puis vérifie :

```bash
docker exec -it ovn-control ovn-sbctl list Chassis
```

Tu devrais voir :

```
_uuid               : ...
name                : "ovn-host1"
encaps              : [geneve]
hostname            : "172.18.0.11"

_uuid               : ...
name                : "ovn-host2"
encaps              : [geneve]
hostname            : "172.18.0.12"
```

---

## 🧭 Étape suivante (Atelier 2)

Tu peux maintenant :

* créer un Logical Switch / Router avec `ovn-nbctl`,
* ajouter des ports logiques,
* simuler VM1 ↔ Router ↔ VM2 (dans `ovn-host1` et `ovn-host2`).

---

Souhaites-tu que je te donne **le script Atelier 2 (VM1 ↔ Router ↔ VM2 complet)** pour ce lab Colima, avec création auto des namespaces, veth, ports logiques et tests `ping` ?
