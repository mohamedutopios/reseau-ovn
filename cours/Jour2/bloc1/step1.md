Parfait 👌
Voici la partie **“1. OpenFlow dans OVN”**, qui introduit la logique OpenFlow dans le contexte du SDN et son intégration au sein d’OVN (Open Virtual Network).

---

# **1️⃣ OpenFlow dans OVN**

## 🧠 **Rappel : OpenFlow et rôle dans le SDN**

**OpenFlow** est un protocole de communication normalisé entre :

* un **plan de contrôle** (contrôleur SDN),
* et le **plan de données** (commutateurs/routeurs physiques ou virtuels).

### 🔹 Principe fondamental

OpenFlow permet à un contrôleur central (ex. *OpenDaylight*, *ONOS*, *OVN northd*) de :

* **installer des règles** dans les commutateurs (match / action),
* **modifier dynamiquement** le comportement réseau sans reconfiguration manuelle,
* **observer et tracer** les flux pour une meilleure orchestration.

Chaque commutateur compatible OpenFlow (ici **Open vSwitch**) maintient :

* une **table de flux** (Flow Table),
* contenant des entrées de la forme :

| Champ        | Exemple               | Description                    |
| ------------ | --------------------- | ------------------------------ |
| **match**    | `ip, tcp, tcp.dst=80` | Condition sur les paquets      |
| **actions**  | `output:2`            | Action à exécuter              |
| **priority** | `100`                 | Priorité d’application         |
| **cookie**   | Identifiant unique    | Utilisé pour le suivi et debug |

Ces tables remplacent la logique statique des ACLs / routes traditionnelles.

---

## ⚙️ **OpenFlow et Open vSwitch (OVS)**

Open vSwitch (OVS) agit comme un **commutateur OpenFlow** :

* Il expose une interface **OpenFlow 1.3+** sur `br-int`, `br-ex`, etc.
* Les règles sont gérées via :

  * `ovs-ofctl dump-flows br-int`
  * `ovs-ofctl add-flow ...`
* Dans un environnement OVN, l’administrateur **ne configure pas directement** ces règles :

  * elles sont **générées automatiquement** par OVN.

---

## 🧩 **Rôle d’OpenFlow dans OVN**

Dans OVN :

* Les utilisateurs configurent le réseau via les **bases de données OVN (Northbound/Southbound)**.
* Le composant **`ovn-controller`** traduit ces objets logiques (switches, routers, ACLs, NAT) en **règles OpenFlow** appliquées dans OVS.

### 🔸 Processus de traduction

1. **`ovn-northd`** lit les intentions (NB DB).
2. Il génère des **logical flows** (règles abstraites) dans la SB DB.
3. Chaque **`ovn-controller`** lit la SB DB, traduit ces *logical flows* en **règles OpenFlow réelles** sur le bridge `br-int`.

> 💡 En résumé :
>
> ```
> OVN Northbound → OVN Southbound → ovn-controller → Open vSwitch → Tables OpenFlow
> ```

---

## 🔍 **Observation des règles OpenFlow dans OVN**

Sur un hôte OVN (ex. `ovn-host1`) :

```bash
ovs-ofctl dump-flows br-int | head -20
```

Exemple de sortie typique :

```
cookie=0x0, duration=354.98s, table=0, n_packets=20, n_bytes=1680, priority=100,ip,in_port=1,actions=resubmit(,16)
cookie=0x0, duration=354.98s, table=16, priority=50,ip,nw_dst=10.0.20.20,actions=output:2
```

Chaque table OpenFlow correspond à une **étape logique** (ACL, NAT, L2, L3, DHCP, etc.).
Tu peux lister ces tables avec :

```bash
ovn-appctl -t ovn-controller ofctrl/dump-flows br-int | less
```

---

## 🧭 **Correspondance logique → OpenFlow**

| Concept OVN    | Élément OpenFlow          | Exemple                              |
| -------------- | ------------------------- | ------------------------------------ |
| Logical Switch | Table de flux L2          | MAC learning, output port            |
| Logical Router | Table L3                  | Match IP, ARP, routing               |
| ACL            | Match + action drop/allow | `priority=1001, ip4, action=drop`    |
| NAT            | Match + rewriting         | `nw_src=10.0.10.0/24 → 203.0.113.10` |
| DHCP           | Table DHCP logical flow   | `udp, src_port=67, dst_port=68`      |

---

## 🧰 **Outils de diagnostic associés**

| Outil                          | Description                                      | Exemple                                                 |              |
| ------------------------------ | ------------------------------------------------ | ------------------------------------------------------- | ------------ |
| `ovn-sbctl lflow-list`         | Affiche les **logical flows** avant traduction   | `ovn-sbctl lflow-list                                   | grep ls-app` |
| `ovn-appctl ofctrl/dump-flows` | Montre les règles OpenFlow réellement installées | `ovn-appctl -t ovn-controller ofctrl/dump-flows br-int` |              |
| `ovs-ofctl dump-flows br-int`  | Lecture directe dans le dataplane                | `ovs-ofctl dump-flows br-int table=16`                  |              |
| `ovn-trace`                    | Simule un flux logique (sans paquet réel)        | `ovn-trace ls-app 'ip4 && tcp && tcp.dst==80'`          |              |

---

## 🔬 **Exercice pratique**

1. Sur `ovn-control` :

   ```bash
   ovn-sbctl lflow-list | grep vm-db
   ```

   → Observe les logical flows (avant traduction).

2. Sur `ovn-host2` :

   ```bash
   ovn-appctl -t ovn-controller ofctrl/dump-flows br-int | grep 10.0.20.20
   ```

   → Observe les règles OpenFlow effectives.

3. Compare le résultat à :

   ```bash
   ovs-ofctl dump-flows br-int | grep tcp
   ```

> 🧠 Conclusion :
> OpenFlow est la **langue de bas niveau** qu’OVN utilise pour programmer le dataplane OVS à partir de ses abstractions logiques (switches, routers, ACLs, NAT).
> Tu n’as plus à écrire les règles toi-même — **OVN les compile pour toi.**

---

Souhaites-tu que je poursuive avec la **partie suivante : “2. Tables OpenFlow générées par OVN dans br-int”**, avec le détail des tables (0→47) et leur rôle (ingress pipeline, ACL, routing, etc.) ?
