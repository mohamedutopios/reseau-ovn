Parfait 👌
Voici le développement complet du chapitre **2. Présentation d’OVN (Open Virtual Network)** — l’un des plus importants de la formation, car il établit la vision et les mécanismes fondamentaux d’OVN.
Cette partie se situe juste après les rappels sur Neutron et OVS, et marque la transition vers le SDN “intégré” moderne.

---

## 🌐 **2. Présentation d’OVN (Open Virtual Network)**

### 🎯 **Objectif pédagogique**

Découvrir les **fondements, la philosophie et les composants clés d’OVN**, comprendre comment il transforme le fonctionnement réseau d’OpenStack et des environnements Linux autonomes en supprimant les agents et en adoptant un **plan de contrôle SDN distribué**.

---

## 1️⃣ **Objectifs et philosophie d’OVN**

**OVN** (*Open Virtual Network*) est une **extension native d’Open vSwitch** (OVS) destinée à fournir une **virtualisation réseau complète, cohérente et distribuée**, sans dépendre des agents de Neutron.

#### 🔍 Origine :

* Projet initié en **2015** par la **fondation Open vSwitch (Nicira/VMware)**.
* Inclus officiellement dans les releases OVS à partir de **OVS 2.4**.
* Son code source est intégré au dépôt `openvswitch.git` sous le répertoire `ovn/`.

#### 💡 **Philosophie d’OVN :**

> “Fournir un réseau virtuel cohérent, programmable, et distribué, basé sur OVS — sans agents et sans complexité inutile.”

---

### ⚙️ **Objectifs concrets**

| Objectif                    | Description                                                                                                             |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Simplification**          | Supprimer les multiples agents Python de Neutron (L2, L3, DHCP) et les remplacer par un seul plan de contrôle cohérent. |
| **Automatisation**          | Toutes les configurations sont dérivées automatiquement des intentions réseau stockées dans une base (Northbound DB).   |
| **Scalabilité**             | Contrôleur distribué, capable de gérer des milliers de nœuds compute sans surcharge.                                    |
| **Résilience**              | Pas de point de défaillance unique : chaque hôte applique sa propre configuration à partir de la DB partagée.           |
| **Interopérabilité**        | Fonctionne avec OpenStack, Kubernetes, ou en mode autonome (Linux pur).                                                 |
| **Visibilité et debugging** | Outils puissants (`ovn-trace`, `ovn-sbctl`, `ovn-appctl`) pour comprendre et diagnostiquer les flux.                    |

---

## 2️⃣ **Les composants principaux d’OVN**

OVN repose sur **quatre composants fondamentaux**, organisés en couches (du global au local) :

---

### 🧱 **a. Northbound Database (NB DB)**

* Représente **l’intention de l’utilisateur ou de l’orchestrateur** (ex : OpenStack Neutron, Kubernetes, ou CLI).
* C’est une **base de données OVSDB** (format JSON-RPC) contenant la description logique du réseau :

  * Logical Switches
  * Logical Routers
  * Logical Ports
  * ACLs, Load Balancers, NAT, etc.

#### Exemple :

```bash
ovn-nbctl ls-add ls-demo
ovn-nbctl lr-add lr-demo
ovn-nbctl lsp-add ls-demo vm1
ovn-nbctl lsp-set-addresses vm1 "fa:16:3e:00:00:01 10.0.0.2"
```

Ces commandes alimentent la **Northbound DB** avec des objets logiques — rien n’est encore appliqué au réseau physique.

---

### ⚙️ **b. ovn-northd : le moteur de traduction**

* Processus central de synchronisation entre la NB DB et la SB DB.
* Fonction : **traduire les intentions logiques** en **règles opérationnelles**.
* Exécute des transformations :

  * Création de flux logiques (`Logical Flows`)
  * Mapping des objets (ports ↔ chassis)
  * Génération des règles OpenFlow à appliquer dans OVS.

#### En résumé :

```
Northbound DB (intention)
     ↓
ovn-northd (moteur de traduction)
     ↓
Southbound DB (actions physiques)
```

---

### 🧩 **c. Southbound Database (SB DB)**

* Contient la **configuration effective** du réseau à appliquer.
* C’est également une **base OVSDB**, synchronisée sur tous les hôtes.
* Décrit :

  * Les **logical flows**
  * Les **bindings de ports logiques vers des hôtes physiques (chassis)**
  * Les **règles OpenFlow dérivées**
  * Les **tunnels** (VXLAN/Geneve)
  * Les **statuts d’état (up/down)**

#### Exemple :

```bash
ovn-sbctl list Logical_Flow
ovn-sbctl list Chassis
```

Chaque `ovn-controller` lit cette base pour appliquer localement la configuration dans son OVS.

---

### ⚙️ **d. ovn-controller**

* S’exécute **sur chaque nœud compute** (ou chaque hyperviseur).
* Fonctionne comme un **agent local distribué** (remplaçant les agents Neutron L2/L3/DHCP).
* Lit la Southbound DB pour appliquer :

  * Les tunnels vers d’autres hôtes.
  * Les ports logiques locaux.
  * Les règles OpenFlow correspondantes dans `br-int`.

#### Schéma local :

```
+---------------------------------------+
|        ovn-controller (nœud)          |
|   ↳ lit SB DB et configure br-int     |
+-------------------+-------------------+
| ovs-vswitchd (OVS)| kernel datapath   |
+-------------------+-------------------+
```

---

## 3️⃣ **Comparaison : OVS simple vs OVN**

| Critère               | OVS seul                              | OVN                                            |
| --------------------- | ------------------------------------- | ---------------------------------------------- |
| **Fonction**          | Switch virtuel programmable           | Plan de contrôle complet pour réseaux virtuels |
| **Plan de contrôle**  | Aucun (config manuelle ou via agents) | Distribué (DBs, northd, controller)            |
| **Plan de données**   | Kernel datapath (local)               | Kernel datapath + flux OpenFlow gérés par OVN  |
| **Routage**           | Nécessite L3 agent                    | Routage distribué via Logical Routers          |
| **DHCP / NAT / ACLs** | Externes (dnsmasq, iptables)          | Intégrés nativement                            |
| **Orchestration**     | Nécessite Neutron ML2/OVS             | Peut fonctionner avec ou sans Neutron          |
| **Debug**             | `ovs-ofctl`, `ovs-vsctl`              | + `ovn-nbctl`, `ovn-sbctl`, `ovn-trace`        |
| **Scalabilité**       | Limitée (centralisée)                 | Haute (contrôleurs distribués)                 |

---

## 4️⃣ **Cycle de fonctionnement simplifié**

```
1. L'utilisateur crée un Logical Switch et des Ports
       ↓
2. Ces objets sont stockés dans la Northbound DB
       ↓
3. ovn-northd les traduit en Logical Flows dans la Southbound DB
       ↓
4. Chaque ovn-controller récupère ces instructions
       ↓
5. Le contrôleur programme OVS via OpenFlow
       ↓
6. Les paquets circulent réellement via br-int et le datapath kernel
```

---

## 5️⃣ **Synthèse visuelle**

```
+----------------------------+
|   OpenStack / K8s / CLI    |
|   (intention utilisateur)  |
+-------------+--------------+
              |
              v
+----------------------------+
|   OVN Northbound Database  |
|   (logique réseau)         |
+-------------+--------------+
              |
              v
+----------------------------+
|       ovn-northd           |
|  (traduction logique → physique) |
+-------------+--------------+
              |
              v
+----------------------------+
|   OVN Southbound Database  |
|   (état physique réseau)   |
+-------------+--------------+
              |
              v
+----------------------------+
|   ovn-controller (local)   |
|   ovs-vswitchd + kernel DP |
+----------------------------+
```

---

## 6️⃣ **En résumé**

| Élément            | Rôle dans OVN                   |
| ------------------ | ------------------------------- |
| **Northbound DB**  | Ce que l’utilisateur *veut*     |
| **ovn-northd**     | Traduction “intention → action” |
| **Southbound DB**  | Ce qui doit être fait           |
| **ovn-controller** | Ce qui *est fait localement*    |
| **OVS**            | Exécution réelle du trafic      |

---

Souhaites-tu que je poursuive avec la **section suivante du programme : “3. Architecture OVN détaillée”** (Northbound DB, Southbound DB, ovn-northd, ovn-controller, interactions et topologie réseau complète avec schéma fonctionnel) ?
👉 Ce sera la suite directe de cette présentation, idéale pour basculer ensuite vers le **premier atelier de déploiement (jour 1 après-midi)**.
