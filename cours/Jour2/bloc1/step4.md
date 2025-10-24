Excellent 👌
Voici une explication claire et complète de **l’interprétation des champs essentiels** dans une règle OpenFlow :
`priority`, `match`, et `actions` — tels qu’on les observe avec `ovs-ofctl dump-flows br-int`.

---

# 🧩 Interprétation des champs OpenFlow : `priority`, `match`, `actions`

Prenons une ligne typique issue d’un `ovs-ofctl dump-flows br-int` :

```
cookie=0x0, duration=420.32s, table=16, n_packets=45, n_bytes=3780, 
priority=1001,ip,nw_dst=10.0.20.20,actions=output:2
```

---

## ⚙️ 1️⃣ `priority` — ordre d’application des règles

Le champ **`priority`** détermine **quelle règle sera appliquée en premier** lorsqu’un paquet correspond à plusieurs conditions possibles.

| Valeur               | Signification                                    |
| -------------------- | ------------------------------------------------ |
| Haute (ex : `1001`)  | Règle spécifique : ACL, NAT, match précis.       |
| Moyenne (ex : `100`) | Règle de routage ou d’acheminement.              |
| Basse (ex : `0`)     | Règle par défaut : *catch-all* (souvent “drop”). |

🔹 **Exemple concret :**

```bash
priority=1001,ip,tcp,tcp.dst=80,actions=allow
priority=0,ip,actions=drop
```

➡ Le flux TCP/80 est autorisé (priority=1001).
➡ Tous les autres paquets IP tombent sur la règle de priorité 0 → **drop**.

> 💡 **OVN** traduit automatiquement les ACLs et politiques réseau en priorités OpenFlow :
>
> * ACL “allow” → priorité haute (`>=1000`)
> * ACL “drop” par défaut → priorité 0
> * DHCP / ARP / DNS → priorités intermédiaires (`100–500`)

---

## 🔍 2️⃣ `match` — condition de correspondance du flux

Le champ **`match`** décrit **le type de trafic que la règle doit capturer**.

### 🔸 Champs les plus courants

| Champ                   | Description                                  | Exemple                 |
| ----------------------- | -------------------------------------------- | ----------------------- |
| `in_port`               | Numéro de port d’entrée                      | `in_port=1`             |
| `dl_type`               | Type de trame Ethernet                       | `dl_type=0x0800` → IPv4 |
| `nw_src` / `nw_dst`     | IP source / destination                      | `nw_dst=10.0.20.20`     |
| `tcp_dst` / `udp_dst`   | Port destination                             | `tcp_dst=80`            |
| `icmp` / `icmp6`        | Type de paquet ICMP                          | `icmp`                  |
| `eth_type` / `vlan_tci` | Ethernet / VLAN                              | `vlan_tci=0x0000`       |
| `metadata`              | Marque logique OVN (identifiant de datapath) | `metadata=0x1a`         |

🔹 **Exemple :**

```
match: ip, nw_src=10.0.10.10, nw_dst=10.0.20.20, tcp, tcp_dst=80
```

➡ Cette règle ne s’appliquera **que** aux paquets TCP/80 envoyés de `10.0.10.10` à `10.0.20.20`.

---

## ⚡ 3️⃣ `actions` — traitement du paquet

Le champ **`actions`** décrit ce que le commutateur doit **faire du paquet lorsqu’il correspond à la règle**.

| Action                       | Description                                     | Exemple                          |
| ---------------------------- | ----------------------------------------------- | -------------------------------- |
| `output:<port>`              | Envoie le paquet sur un port spécifique         | `output:2`                       |
| `drop`                       | Supprime le paquet (aucune action)              | `drop`                           |
| `resubmit(,<table>)`         | Envoie le paquet vers une autre table           | `resubmit(,16)`                  |
| `mod_dl_dst:<mac>`           | Modifie la MAC de destination                   | `mod_dl_dst:fa:16:3e:00:00:aa`   |
| `set_field:<val>->nw_src`    | Modifie l’adresse source                        | `set_field:203.0.113.10->nw_src` |
| `ct(commit)` / `ct(zone=NX)` | Actions liées au suivi de connexion (conntrack) | `ct(commit,zone=1)`              |
| `dec_ttl`                    | Décrémente le TTL (utilisé dans le routage)     | `dec_ttl`                        |

---

## 🧠 4️⃣ Exemple d’interprétation complète

### Règle :

```
table=32, priority=1001, ip, nw_src=10.0.10.10, nw_dst=203.0.113.50, tcp, tcp_dst=80,
actions=ct(commit,zone=1,nat(dst=10.0.20.20)),resubmit(,48)
```

### Interprétation :

| Élément           | Explication                                                                                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **table=32**      | Pipeline logique de routage / NAT (OVN Router).                                                                                                                                          |
| **priority=1001** | Règle haute priorité (trafic spécifique TCP/80).                                                                                                                                         |
| **match**         | Paquets TCP/80 provenant de 10.0.10.10 vers 203.0.113.50.                                                                                                                                |
| **actions**       | - Applique un DNAT (`nat(dst=10.0.20.20)`) → redirige vers VM réelle.<br> - Commit la session dans le suivi de connexion (conntrack).<br> - Resubmit vers la table 48 (sortie physique). |

Résultat :
➡ Le trafic HTTP vers la FIP publique `203.0.113.50` est traduit vers la VM interne `10.0.20.20` et acheminé localement.

---

## 🧩 5️⃣ Lecture rapide en pratique

| Objectif                                     | Commande                                 |                    |
| -------------------------------------------- | ---------------------------------------- | ------------------ |
| Voir toutes les règles                       | `ovs-ofctl dump-flows br-int`            |                    |
| Filtrer sur IP ou port                       | `ovs-ofctl dump-flows br-int             | grep 10.0.20.20`   |
| Afficher uniquement les ACLs (priority≥1000) | `ovs-ofctl dump-flows br-int             | grep priority=100` |
| Suivre les paquets (live)                    | `watch -n 1 'ovs-ofctl dump-flows br-int | grep n_packets'`   |

---

## 🧭 6️⃣ Résumé visuel

```
     ┌──────────────────────────────┐
     │  priority=1001               │
     │  match=ip,tcp,tcp.dst=80     │
     │  actions=output:2            │
     └──────────────────────────────┘
         │      │           │
         │      │           └→ Que faire (Action)
         │      └→ À quoi s’applique la règle (Match)
         └→ Importance (Priority)
```

---

Souhaites-tu que je te montre ensuite **comment combiner ces trois champs dans une logique de pipeline complète** (par exemple : une requête passe successivement par plusieurs tables avec `resubmit`) pour comprendre le trajet complet d’un paquet ?
