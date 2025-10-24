Parfait 👌
Voici la section complète sur la **lecture et l’interprétation des tables OpenFlow dans OVN**, à l’aide de la commande :

```bash
ovs-ofctl dump-flows br-int
```

---

# **3️⃣ Lecture des tables OpenFlow avec `ovs-ofctl dump-flows br-int`**

## 🧠 1. Objectif

`ovs-ofctl` est l’outil principal pour interroger ou manipuler directement les **règles OpenFlow** appliquées sur un bridge OVS, comme `br-int`.

> Dans OVN, `br-int` (integration bridge) contient **toutes les règles OpenFlow générées automatiquement** par `ovn-controller` à partir des *logical flows*.

---

## ⚙️ 2. Syntaxe de base

```bash
ovs-ofctl dump-flows br-int
```

Cette commande affiche l’ensemble des **règles OpenFlow** du bridge `br-int`, classées par table, priorité et critères de correspondance (*matches*).

---

## 📘 3. Structure d’une entrée OpenFlow

Exemple de sortie typique :

```
cookie=0x0, duration=358.34s, table=0, n_packets=25, n_bytes=2100,
priority=100,in_port=2,dl_vlan=0x0000,dl_type=0x0800,nw_dst=10.0.20.20,
actions=resubmit(,16)
```

Décomposons :

| Champ                   | Signification                                                               |
| ----------------------- | --------------------------------------------------------------------------- |
| **cookie=0x0**          | Identifiant unique du flux (pour debug ou statistiques).                    |
| **duration**            | Durée de vie de la règle depuis son installation.                           |
| **table=0**             | Numéro de la table OpenFlow.                                                |
| **n_packets / n_bytes** | Compteurs de paquets et octets ayant matché cette règle.                    |
| **priority**            | Priorité (plus haute → s’applique en premier).                              |
| **match**               | Condition logique (ici, IP destination = 10.0.20.20).                       |
| **actions**             | Ce que fait OVS quand le match est vérifié (ici, *resubmit* vers table 16). |

---

## 🧩 4. Focus : tables importantes dans `br-int`

| Table     | Rôle dans le pipeline OVN                                    | Exemple d’action          |
| --------- | ------------------------------------------------------------ | ------------------------- |
| **0**     | Entrée initiale : classification du flux, mapping des ports. | `resubmit(,16)`           |
| **16**    | Début du pipeline “Logical Switch ingress” (L2).             | `output:LOCAL`            |
| **17–23** | Application des ACLs et sécurité (L3/L4).                    | `drop` ou `allow-related` |
| **24–31** | Traitement DHCP, DNS, ARP/NDP.                               | `actions=resubmit(,48)`   |
| **32–47** | Pipeline “Logical Router ingress/egress”.                    | `actions=mod_dl_dst`      |
| **48+**   | Sortie (transmission vers port physique).                    | `output:2`                |

> 💡 Le découpage exact dépend de la version d’OVN, mais le principe reste :
> **entrée → ACL → routage → NAT → sortie.**

---

## 🔍 5. Lecture ciblée par table ou filtre

### Afficher uniquement une table

```bash
ovs-ofctl dump-flows br-int table=16
```

### Filtrer sur un protocole

```bash
ovs-ofctl dump-flows br-int | grep tcp
```

### Filtrer sur une IP

```bash
ovs-ofctl dump-flows br-int | grep 10.0.20.20
```

---

## 🧮 6. Corrélation logique → OpenFlow

Pour comprendre d’où vient chaque règle :

1. **Objet logique :**

   ```bash
   ovn-nbctl acl-list ls-app
   ```

   → Affiche les règles ACL configurées côté OVN.

2. **Règle logique traduite (SB) :**

   ```bash
   ovn-sbctl lflow-list | grep "icmp4"
   ```

3. **Règle physique appliquée :**

   ```bash
   ovs-ofctl dump-flows br-int | grep icmp
   ```

Tu verras que la règle `ACL allow icmp4` correspond à une entrée `priority=1001,ip,icmp` avec `actions=resubmit(...)`.

---

## 🧰 7. Diagnostic des flux en temps réel

### A. Voir le trafic correspondant à une règle

Chaque entrée OpenFlow possède un compteur :

```bash
ovs-ofctl dump-flows br-int | grep n_packets
```

→ Tu peux suivre l’activité avec :

```bash
watch -n 1 'ovs-ofctl dump-flows br-int | grep 10.0.20.20'
```

### B. Réinitialiser les compteurs

```bash
ovs-ofctl del-flows br-int
```

⚠️ À ne jamais faire en environnement OVN productif : cela efface toutes les règles du pipeline.

---

## 🧪 8. Exemple d’interprétation complète

```
cookie=0x0, table=16, priority=1001,ip,nw_dst=10.0.20.20,actions=output:2
```

➡ Lecture :

* Table **16** → flux logique (L2/L3).
* Condition : paquet IP vers 10.0.20.20.
* Action : envoyer vers le port physique 2 (lié à `vm-db`).
* Cette règle a été **générée** à partir de :

  * un port logique (`vm-db`),
  * une route logique (`lrp-demo-db`),
  * et les ACLs autorisant ce flux.

---

## 🧠 9. Outils complémentaires

| Commande                                                | Fonction                                                                   |
| ------------------------------------------------------- | -------------------------------------------------------------------------- |
| `ovs-ofctl dump-tables br-int`                          | Liste des tables présentes dans `br-int`.                                  |
| `ovs-ofctl dump-flows br-ex`                            | Si NAT ou sorties externes passent par `br-ex`.                            |
| `ovn-appctl -t ovn-controller ofctrl/dump-flows br-int` | Vue enrichie des règles + métadonnées OVN.                                 |
| `ovn-trace`                                             | Simulation de parcours logique (équivalent théorique à la table OpenFlow). |

---

## 🧭 10. À retenir

✅ `ovs-ofctl dump-flows br-int` = vue **physique OpenFlow**
✅ `ovn-sbctl lflow-list` = vue **logique Southbound**
✅ `ovn-trace` = vue **théorique du chemin du paquet**
✅ Les règles OpenFlow sont **automatiquement régénérées** à chaque changement OVN.
✅ Le **nombre de paquets (n_packets)** est ton indicateur clé pour vérifier l’activité réelle.

---

Souhaites-tu que je t’ajoute la **suite de cette section : “4️⃣ Analyse détaillée d’un flux OpenFlow étape par étape (du port d’entrée à la sortie)”**, avec un schéma pipeline + explication de chaque table (0, 16, 17, 32, 48) ?
