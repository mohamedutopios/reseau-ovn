Super 👌
Voici donc le **cheat-sheet A4 des commandes d’analyse OVN** que tu pourras remettre aux stagiaires à la fin de l’Atelier 3.
Il tient sur une page et résume tous les outils utilisés : `ovn-trace`, `ovn-appctl`, `ovn-nbctl`, `ovn-sbctl`, et `ovs-ofctl`.

---

# 🧭 Cheat-Sheet — Diagnostic et Analyse des Flux OVN

## 1️⃣ Outils principaux

| Commande                 | Contexte        | Fonction                                                  |
| ------------------------ | --------------- | --------------------------------------------------------- |
| `ovn-nbctl`              | Control Node    | Gère la base **Northbound** (config logique)              |
| `ovn-sbctl`              | Control Node    | Gère la base **Southbound** (config effective)            |
| `ovn-trace`              | Control Node    | Simule un flux logique (analyse SDN)                      |
| `ovn-appctl`             | Sur chaque host | Interroge les **processus OVN locaux** (`ovn-controller`) |
| `ovs-vsctl`, `ovs-ofctl` | Sur chaque host | Administration Open vSwitch et inspection OpenFlow        |

---

## 2️⃣ Vérifications rapides

```bash
# Lister la topologie logique
ovn-nbctl show

# Vérifier les nœuds enregistrés dans la DB Southbound
ovn-sbctl list Chassis

# Lister les liaisons logiques et ports
ovn-sbctl list Port_Binding | grep logical_port
```

---

## 3️⃣ ovn-trace : simulation d’un flux

### Ping (ICMP)

```bash
ovn-trace ls-app \
  'inport=="vm-app" && ip4 && icmp4 && ip4.dst==10.0.20.20'
```

### HTTP (TCP / 80)

```bash
ovn-trace ls-app \
  'inport=="vm-app" && ip4 && tcp && ip4.dst==10.0.20.20 && tcp.dst==80'
```

### Résultat attendu

```
ingress(dp="ls-app", inport="vm-app"): output to "lrp-demo-app"
egress(dp="lr-demo", outport="lrp-demo-db"): output to "ls-db"
ingress(dp="ls-db", inport="lrp-demo-db"): output to "vm-db"
```

> 💡 **Astuce** : un `drop` dans le flux indique une ACL bloquante ou une absence de route.

---

## 4️⃣ ovn-appctl : inspection locale sur un host

### État général

```bash
ovn-appctl -t ovn-controller version
ovn-appctl -t ovn-controller connection-status
```

### Dump des flux OpenFlow actifs (br-int)

```bash
ovn-appctl -t ovn-controller ofctrl/dump-flows br-int | head -30
```

### Cache logique et dataplane

```bash
ovn-appctl -t ovn-controller lflow-cache/show | head -30
ovn-appctl -t ovn-controller list-dp-flows | head -30
```

### Ports et datapath

```bash
ovs-vsctl show
ovs-ofctl dump-ports br-int
```

---

## 5️⃣ Troubleshooting typique

| Problème             | Symptôme                        | Commande utile                                   | Correction                             |
| -------------------- | ------------------------------- | ------------------------------------------------ | -------------------------------------- |
| ACL trop restrictive | Ping ou HTTP bloqué             | `ovn-trace` montre un `drop`                     | `ovn-nbctl acl-add ... allow-related`  |
| SNAT manquant        | Ping externe échoue             | `ovn-trace` sans étape SNAT                      | `lr-nat-add lr-demo snat ...`          |
| DNAT manquant        | FIP injoignable                 | `ovn-trace` sans DNAT                            | `lr-nat-add lr-demo dnat_and_snat ...` |
| Host non connecté    | `connection-status` ≠ connected | `ovn-appctl -t ovn-controller connection-status` | Vérifier SB DB (port 6642)             |
| Port logique non lié | Ping impossible, `lflow` absent | `ovn-sbctl list Port_Binding`                    | Vérifier `external_ids:iface-id`       |

---

## 6️⃣ Corrélation logique → physique

| Niveau                  | Commande                              | Description                      |
| ----------------------- | ------------------------------------- | -------------------------------- |
| Logique (intentions)    | `ovn-nbctl show`                      | Définition des LS, LR, ACL       |
| Traduction logique (SB) | `ovn-sbctl lflow-list`                | Règles logiques compilées        |
| Application physique    | `ovn-appctl ofctrl/dump-flows br-int` | OpenFlow actif sur le bridge     |
| Simulation              | `ovn-trace ...`                       | Chemin logique complet du paquet |

---

## 7️⃣ Quick-Refs : ACLs / NAT

### ACLs

```bash
ovn-nbctl acl-list ls-app
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && icmp4" allow-related
ovn-nbctl acl-del ls-db
```

### NAT

```bash
ovn-nbctl list NAT
ovn-nbctl lr-nat-add lr-demo snat 203.0.113.10 10.0.10.0/24
ovn-nbctl lr-nat-add lr-demo dnat_and_snat 203.0.113.50 10.0.20.20
```

---

## 8️⃣ Check-list fin d’analyse

✅ `ovn-trace` montre un flux **allow**
✅ `ovn-appctl connection-status` = connected
✅ `ovn-sbctl list Chassis` affiche tous les hôtes
✅ `ovs-vsctl show` contient `br-int` et interfaces logiques
✅ `ovn-nbctl list NAT` et `acl-list` cohérents

---

Souhaites-tu que je te le **formate en PDF A4** (prêt à imprimer pour la formation, avec titres stylés et encadrés )?
