Parfait 👌
Voici le développement détaillé de cette sous-partie du module :
👉 **“Rappels sur Neutron et OVS”** — section essentielle pour comprendre **pourquoi OVN a été créé** et **comment il remplace la logique agent-based de Neutron + OVS**.

---

## 🧩 **Rappels sur Neutron et OVS**

### 🎯 **Objectif pédagogique**

Revoir comment fonctionne le réseau dans OpenStack avec **Neutron + OVS**, comprendre le rôle des **agents (L2, DHCP, L3)** et leurs **limites** avant l’introduction d’OVN.

---

## 1️⃣ **Rôle de Neutron dans OpenStack**

**Neutron** est le composant d’OpenStack qui fournit le **Network-as-a-Service (NaaS)**.

Il permet via API REST de :

* Créer des **réseaux** (`POST /v2.0/networks`)
* Gérer des **sous-réseaux** (`/subnets`)
* Gérer des **ports** (liaison entre VM et réseau)
* Appliquer des **politiques de sécurité** (Security Groups)
* Gérer **le routage**, **le DHCP**, **le NAT**, etc.

Neutron **ne configure pas directement les switches** : il délègue cela à des **agents réseau**, exécutés sur les nœuds OpenStack.

---

## 2️⃣ **Architecture Neutron + OVS (classique)**

```
                    +-----------------------------+
                    |       Neutron Server        |
                    |   (API + plugin ML2 + DB)   |
                    +-------------+---------------+
                                  |
                                  v
                    +-----------------------------+
                    |       Agents Neutron        |
                    |  L2, DHCP, L3 (sur chaque   |
                    |   nœud compute/network)     |
                    +-------------+---------------+
                                  |
                                  v
                    +-----------------------------+
                    |       Open vSwitch (OVS)    |
                    |   br-int, br-tun, br-ex     |
                    +-----------------------------+
```

---

## 3️⃣ **Les agents Neutron**

Neutron repose sur plusieurs **agents décentralisés**, chacun assurant une fonction réseau spécifique :

| Agent                              | Fonction principale                                                     | Emplacement             |
| ---------------------------------- | ----------------------------------------------------------------------- | ----------------------- |
| **neutron-openvswitch-agent** (L2) | Configure les ponts OVS, gère les VLAN/VXLAN, connecte les ports de VM. | Sur chaque hôte Compute |
| **neutron-dhcp-agent**             | Fournit les adresses IP aux VMs (dnsmasq).                              | Sur les nœuds Network   |
| **neutron-l3-agent**               | Fournit le routage, NAT, floating IP, etc.                              | Sur les nœuds Network   |
| **neutron-metadata-agent**         | Fournit les métadonnées de configuration aux VMs.                       | Sur les nœuds Network   |

### 🧠 Exemple de workflow :

1. L’utilisateur crée un réseau via Horizon ou CLI :

   ```bash
   openstack network create net1
   openstack subnet create --subnet-range 10.0.0.0/24 --network net1 subnet1
   ```
2. Le **Neutron Server** enregistre ces objets dans sa **base de données**.
3. Les **agents OVS** sur les hôtes écoutent la base et **configurent OVS localement** :

   * Création de bridges (`br-int`, `br-tun`, `br-ex`)
   * Ajout de ports pour les VMs
   * Configuration des tunnels VXLAN entre hôtes.

---

## 4️⃣ **ML2 (Modular Layer 2) : le plugin cœur de Neutron**

Le plugin **ML2 (Modular Layer 2)** permet à Neutron d’être modulaire et compatible avec plusieurs technologies.

### 🔧 Structure :

* **Type drivers** : décrivent le type de réseau utilisé (flat, VLAN, VXLAN, Geneve).
* **Mechanism drivers** : définissent comment les opérations sont appliquées sur le plan de données (ex. via OVS, LinuxBridge, SR-IOV).

#### Exemple de configuration :

```ini
[ml2]
type_drivers = flat,vlan,vxlan
tenant_network_types = vxlan
mechanism_drivers = openvswitch

[ml2_type_vxlan]
vni_ranges = 100:1000

[securitygroup]
enable_security_group = True
firewall_driver = openvswitch
```

### 🔍 En pratique :

* ML2 appelle les **agents** pour effectuer la configuration réelle.
* Les agents utilisent **OVSDB** et **OpenFlow** pour programmer les switches OVS locaux.

---

## 5️⃣ **Comportement réseau typique**

Sur un nœud **compute**, on retrouve :

```
+-------------------------+
|         VM (tapX)       |
+-----------+-------------+
            |
            v
+-------------------------+
| br-int (intégration)    | ← connecté aux VMs
+-----------+-------------+
            |
            v
+-------------------------+
| br-tun (tunnels VXLAN)  | ← communication inter-nœuds
+-----------+-------------+
            |
            v
+-------------------------+
| br-ex (externe)         | ← accès réseau public / Internet
+-------------------------+
```

Les agents gèrent :

* **br-int** : réseau interne pour les VMs locales.
* **br-tun** : réseau overlay VXLAN pour communication inter-hôtes.
* **br-ex** : passerelle vers l’extérieur (public / provider).

---

## 6️⃣ **Limitations de cette architecture**

### ⚙️ **a. Multiplicité des agents**

Chaque nœud doit exécuter plusieurs agents (L2, L3, DHCP, metadata).
→ Coordination difficile, risque de désynchronisation entre DB Neutron et OVS local.

### 🧩 **b. Latence et surcoût**

* Chaque modification passe par plusieurs couches :
  Neutron Server → plugin ML2 → agent → OVS.
* Les agents Python consomment beaucoup de ressources.
* Les changements ne sont pas instantanés (polling régulier).

### 🧱 **c. Complexité de débogage**

* Les flux sont répartis entre Neutron, OVS, iptables, namespaces, tunnels VXLAN…
* Les outils classiques (`ip netns`, `ovs-vsctl show`, `iptables -t nat -L`) ne donnent qu’une vue partielle.
* En cas de panne, difficile de savoir si le problème est :

  * au niveau Neutron (DB/API),
  * au niveau agent,
  * ou dans OVS.

### ⚠️ **d. Scalabilité limitée**

* Le **L3 agent** et le **DHCP agent** sont des *bottlenecks* centralisés.
* Pour 1000+ nœuds compute, la charge devient lourde :

  * Synchronisation lente.
  * Risque de “split-brain” entre agents.
  * Reconfiguration longue lors d’un redémarrage.

### 🔒 **e. Dépendance forte aux agents**

* Sans agent fonctionnel, plus de provisioning réseau.
* Nécessité d’un *message bus* (RabbitMQ) stable → sinon, perte de synchro.

---

## 7️⃣ **Ce que vise OVN à corriger**

| Problème Neutron+OVS            | Solution OVN                           |
| ------------------------------- | -------------------------------------- |
| Agents multiples et lourds      | Contrôleur distribué `ovn-controller`  |
| DB Neutron ↔ OVS désynchronisée | DB centralisée Northbound/Southbound   |
| Routage centralisé (L3 agent)   | Routage distribué (Logical Router)     |
| DHCP/NAT séparés                | Intégrés nativement                    |
| Débogage complexe               | `ovn-trace`, `ovn-appctl`, `ovn-sbctl` |
| Latence de configuration        | Application instantanée via DBs OVN    |

---

### 🧠 En résumé

| Élément             | Neutron + OVS         | OVN                     |
| ------------------- | --------------------- | ----------------------- |
| Gestion des réseaux | Agents multiples      | Contrôleur SDN intégré  |
| Routage             | Centralisé (L3 agent) | Distribué               |
| DHCP / NAT          | dnsmasq / iptables    | Intégré à OVN           |
| Communication       | RPC, RabbitMQ         | OVN DB (OVSDB protocol) |
| Debug               | Difficile             | Simplifié               |
| Scalabilité         | Moyenne               | Haute                   |

---

Souhaites-tu que je t’enchaîne avec la **partie suivante du programme : “Introduction à OVN – Objectifs, philosophie et différences avec OVS simple”**, pour continuer le fil logique ?
(Elle explique précisément comment OVN élimine ces limites et remplace tout le système agent-based.)
