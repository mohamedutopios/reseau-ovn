Excellent 👌
Tu arrives ici à la **checklist complète de résolution d’incident réseau dans OVN**, étape par étape, en suivant la logique d’un **pipeline SDN** (du plan de contrôle vers le plan de données).
C’est la méthode systématique utilisée par les ingénieurs OpenStack/OVN pour diagnostiquer une perte de connectivité entre deux VMs.

---

# 🧩 **Étapes de résolution d’un incident réseau OVN**

## ⚙️ 1️⃣ Vérifier la cohérence des bases de données NB / SB

### Objectif :

S’assurer que les objets logiques (switches, routers, ACLs, NAT) sont bien présents dans les **deux bases de données** :

* **NBDB (Northbound DB)** → intention (ce que l’utilisateur veut),
* **SBDB (Southbound DB)** → application (ce que les nœuds appliquent).

### Commandes :

```bash
# Sur le contrôleur OVN (northd)
docker exec -it ovn-control bash -lc 'ovn-nbctl show'
docker exec -it ovn-control bash -lc 'ovn-sbctl show'
```

### Points à vérifier :

* Les **Logical Switches** et **Routers** sont présents dans les deux DBs.
* Les **ports logiques (LSP / LRP)** ont des bindings corrects (`chassis=<nom_du_noeud>`).
* Le démon `ovn-northd` tourne bien :

  ```bash
  systemctl status ovn-northd
  ```

  ou dans ton lab Colima :

  ```bash
  docker exec -it ovn-control bash -lc 'pgrep ovn-northd && echo "ovn-northd OK"'
  ```

💡 Si un objet est présent dans la NBDB mais absent dans la SBDB → problème de synchronisation `ovn-northd`.

---

## 🌐 2️⃣ Vérifier les bridges `br-int` et `br-ex`

### Objectif :

Valider que le **pipeline OVS/OVN** est fonctionnel et que les interfaces virtuelles (VMs, tunnels, ext) sont bien connectées.

### Commandes :

```bash
# Voir les bridges
docker exec -it ovn-host1 bash -lc 'ovs-vsctl show'
```

Exemple attendu :

```
Bridge br-int
    Port "vm-app"
    Interface "vm-app"
    Port "ovn-9e8a"
Bridge br-ex
    Port "eth0"
    Interface "eth0"
```

### À vérifier :

* `br-int` → utilisé pour le trafic **interne OVN** (VMs, tunnels GENEVE, ACLs, etc.)
* `br-ex` → utilisé pour le trafic **extérieur (north-south)** (NAT, accès Internet)
* Les **interfaces internes (patch ports)** existent et ne sont pas en état `DOWN`.

### Statistiques réseau :

```bash
ovs-ofctl dump-ports br-int
ovs-ofctl dump-ports br-ex
```

➡️ Vérifie s’il y a des **paquets drop / error**.

---

## 🧮 3️⃣ Vérifier les tunnels GENEVE (VXLAN dans certains cas)

### Objectif :

S’assurer que les **liaisons inter-hôtes OVN** (tunnels GENEVE) sont bien établies.
C’est la base du réseau overlay entre les compute nodes.

### Commandes :

Sur un hôte (ex. `ovn-host1`) :

```bash
ovs-vsctl list interface | grep geneve
```

Exemple :

```
name                : "ovn-9e8a"
type                : geneve
options             : {key=flow, remote_ip="172.18.0.3"}
```

### Vérifications :

* Chaque hôte doit avoir un **tunnel vers les autres hôtes OVN**.
* L’adresse `remote_ip` doit correspondre à celle du conteneur distant (`ovn-host2` ici).
* Le type est bien `geneve` (et non “unknown”).
* Pas d’erreur :

  ```bash
  ovs-vsctl get interface ovn-9e8a error
  ```

  (Doit retourner `[]`)

💡 Si un tunnel est manquant ou “inactive”, vérifie :

* la variable d’environnement `OVN_REMOTE` dans le conteneur,
* la connectivité IP entre les hôtes (`ping 172.18.0.x`),
* et que `ovn-controller` tourne :

  ```bash
  docker exec -it ovn-host1 bash -lc 'pgrep ovn-controller && echo "controller actif"'
  ```

---

## 🔐 4️⃣ Vérifier les règles ACL / NAT

### Objectif :

S’assurer que le blocage ou la translation de flux ne vient pas d’une ACL ou d’un NAT mal configuré.

### Commandes :

#### a. Lister les ACLs

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-app'
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-db'
```

➡️ Vérifie qu’il n’y a pas de règle `drop` non souhaitée.

#### b. Vérifier la table NAT

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl list NAT'
```

Exemple :

```
_uuid               : 9f2f...
external_ip         : "192.168.122.50"
logical_ip          : "10.0.10.10"
type                : snat
```

#### c. Simuler un paquet avec `ovn-trace`

```bash
docker exec -it ovn-control bash -lc \
'ovn-trace ls-app "inport==\"vm-app\" && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20 && tcp && tcp.dst==22"'
```

➡️ Permet de voir :

* si l’ACL bloque (`action=drop`),
* ou si la NAT est mal configurée.

---

## 🔍 5️⃣ Compléter avec les logs

### Sur les hôtes :

```bash
docker exec -it ovn-host1 bash -lc 'journalctl -u ovn-controller -n 20'
docker exec -it ovn-control bash -lc 'journalctl -u ovn-northd -n 20'
```

Messages typiques :

* `lost connection to southbound db` → problème de lien avec le contrôleur central.
* `flow install failed` → port ou tunnel inexistant.
* `ACL drop` → correspond à un blocage attendu.

---

## 🧭 6️⃣ Résumé de la démarche

| Étape         | Outil / Commande                                        | Objectif                                        |                                      |
| ------------- | ------------------------------------------------------- | ----------------------------------------------- | ------------------------------------ |
| 1️⃣ NB/SB DBs | `ovn-nbctl show`, `ovn-sbctl show`                      | Vérifier la cohérence logique / physique        |                                      |
| 2️⃣ Bridges   | `ovs-vsctl show`, `ovs-ofctl dump-ports`                | Vérifier l’intégrité réseau local               |                                      |
| 3️⃣ Tunnels   | `ovs-vsctl list interface                               | grep geneve`                                    | Vérifier la connectivité inter-hôtes |
| 4️⃣ ACL/NAT   | `ovn-nbctl acl-list`, `ovn-nbctl list NAT`, `ovn-trace` | Identifier les filtres ou traductions bloquants |                                      |
| 5️⃣ Logs      | `journalctl -u ovn-*`                                   | Diagnostiquer les erreurs système               |                                      |

---

Souhaites-tu que je te crée maintenant un **TP complet “Troubleshooting OVN end-to-end”** (avec scénario de panne simulée + diagnostic avec ces 5 étapes dans ton lab Colima) ?
👉 Cela te permettrait de tester concrètement chaque commande sur un vrai flux bloqué.
