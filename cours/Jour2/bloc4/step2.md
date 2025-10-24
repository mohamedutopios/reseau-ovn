Excellent 👌
Nous arrivons à la partie cruciale du **diagnostic réseau dans OVN**, indispensable pour comprendre et dépanner les problèmes de connectivité, d’ACL ou de routage logique.
Voici une présentation **structurée et pratique** des outils que tu vas utiliser — chacun avec ses usages, exemples et intégrations dans ton lab Colima.

---

# **1️⃣ Diagnostic réseau OVN**

## 🎯 Objectif

Apprendre à :

* tracer le parcours d’un paquet dans l’infrastructure OVN,
* observer les *logical flows* générés,
* inspecter les *OpenFlow rules* effectives,
* surveiller les ports et les statistiques,
* et interpréter les logs système OVN/OVS.

---

## 🧠 2️⃣ Outils principaux

### 🧩 **a. `ovn-trace` — simulateur de flux logique**

#### 📘 Description

`ovn-trace` est un outil de **simulation de paquets**.
Il te montre **comment un paquet traverse le pipeline OVN** logique et quelles règles (ACL, NAT, QoS, LR/LS) s’appliquent.

#### 🧪 Exemple : tracer un ping

Depuis `ovn-control` :

```bash
ovn-trace ls-app \
'inport=="vm-app" && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20 && icmp4'
```

➡️ Sortie simplifiée :

```
ingress(dp="ls-app", inport="vm-app")
    match (ip4 && icmp4), priority=1001, action=allow-related
    --> ACL permit
egress(dp="ls-db", outport="vm-db")
    match (ip4.dst==10.0.20.20), action=output
```

💡 Permet d’identifier :

* l’ACL appliquée (allow/drop),
* le Logical Router traversé,
* la translation NAT éventuelle.

---

### 🧩 **b. `ovn-sbctl lflow-list` — règles logiques dans la Southbound DB**

#### 📘 Description

Ce que `ovn-trace` simule, `ovn-sbctl lflow-list` le montre :
les **règles logiques** générées par OVN pour un *logical switch* ou *router*.

#### 🧪 Exemple :

```bash
ovn-sbctl lflow-list | grep ls-app
```

Extrait typique :

```
Logical_Flow table=ACL, priority=1001, match=(ip4 && tcp && tcp.dst==22), actions=allow
Logical_Flow table=L2_Lookup, priority=50, match=(eth.dst==fa:16:3e:10:10:10), actions=output
```

🧩 Interprétation :

* `table=ACL` : couche de sécurité (Access Control List)
* `table=L2_Lookup` : correspondance d’adresse MAC
* `actions` : actions logiques à appliquer sur le paquet

---

### 🧩 **c. `ovn-appctl ofctrl/dump-flows` — traduction OpenFlow réelle**

#### 📘 Description

Chaque nœud OVN convertit ses règles logiques en **règles OpenFlow physiques** injectées dans OVS.
`ovn-appctl ofctrl/dump-flows` permet de les visualiser depuis l’agent OVN.

#### 🧪 Exemple :

Sur `ovn-host1` :

```bash
docker exec -it ovn-host1 bash -lc 'ovn-appctl -t ovn-controller ofctrl/dump-flows'
```

Sortie :

```
table=0, priority=1001, match=(ip4 && tcp && tcp.dst==22), actions=allow
table=0, priority=0, match=(ip4), actions=drop
```

➡️ Vérifie la **cohérence entre les ACL logiques et les règles physiques OpenFlow**.

---

### 🧩 **d. `ovs-ofctl dump-ports br-int` — statistiques des ports**

#### 📘 Description

Affiche les **statistiques détaillées** des ports virtuels sur `br-int` :

* nombre de paquets envoyés/reçus,
* erreurs,
* drops,
* débit.

#### 🧪 Exemple :

```bash
docker exec -it ovn-host1 bash -lc 'ovs-ofctl dump-ports br-int'
```

Extrait :

```
port 3: vm-app (internal)
  RX packets:540 errors:0 dropped:0
  TX packets:520 errors:0 dropped:10
```

💡 Si les drops augmentent : problème QoS, ACL ou MTU.

---

### 🧩 **e. `journalctl -u ovn-*` — logs système OVN**

#### 📘 Description

Utilisé pour **tracer les erreurs de synchronisation ou de connectivité**.

#### 🧪 Exemple :

Sur `ovn-host2` :

```bash
docker exec -it ovn-host2 bash -lc 'journalctl -u ovn-controller -n 20'
```

Ou globalement :

```bash
journalctl -u ovn-* --since "10 min ago"
```

Messages typiques :

```
ovn-controller[123]: connection to southbound db lost, retrying...
ovn-controller[123]: flow install failed: port not found
```

---

## 🔬 3️⃣ Scénario complet de diagnostic

### 🧩 Cas : la VM `vm-app` ne ping plus `vm-db`

#### Étape 1 — Tester la connectivité brute

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

#### Étape 2 — Tracer le flux logique

```bash
ovn-trace ls-app 'inport=="vm-app" && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20 && icmp4'
```

➡️ Montre si une **ACL “drop”** est en cause.

#### Étape 3 — Vérifier les règles logiques

```bash
ovn-sbctl lflow-list | grep 10.0.20.20
```

#### Étape 4 — Vérifier la traduction physique

```bash
docker exec -it ovn-host1 bash -lc 'ovn-appctl -t ovn-controller ofctrl/dump-flows | grep icmp'
```

#### Étape 5 — Observer les ports

```bash
docker exec -it ovn-host1 bash -lc 'ovs-ofctl dump-ports br-int | grep -A2 vm-app'
```

➡️ Si `TX drops` > 0 → problème ACL / QoS.

#### Étape 6 — Lire les logs

```bash
docker exec -it ovn-host1 bash -lc 'journalctl -u ovn-controller -n 10'
```

---

## 🧭 4️⃣ Résumé des commandes

| Objectif                 | Commande                       | Outil              |
| ------------------------ | ------------------------------ | ------------------ |
| Simuler un flux logique  | `ovn-trace <ls> "<match>"`     | OVN                |
| Voir les règles logiques | `ovn-sbctl lflow-list`         | OVN SBDB           |
| Voir les règles OpenFlow | `ovn-appctl ofctrl/dump-flows` | OVN Controller     |
| Voir les stats ports     | `ovs-ofctl dump-ports br-int`  | Open vSwitch       |
| Voir les logs système    | `journalctl -u ovn-*`          | Systemd / Journald |

---

Souhaites-tu que je te crée un **atelier pratique “Diagnostic complet OVN”**, où tu simules une panne de ping entre deux VMs, puis la résous à l’aide de tous ces outils (`ovn-trace`, `ovn-sbctl`, `ovn-appctl`, `ovs-ofctl`, `journalctl`) étape par étape dans ton lab Colima ?
