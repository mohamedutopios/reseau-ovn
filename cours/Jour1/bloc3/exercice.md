super ! voici un **exercice guidé clé en main** pour cartographier un flux logique complet OVN (LS, LR, ACLs, NAT). Tu peux l’utiliser tel quel en formation : énoncé, étapes, livrables, check-list de validation… et un **corrigé** (à la fin).

---

# 🧩 Exercice guidé — Cartographier un flux logique OVN (LS, LR, ACLs, NAT)

## 🎯 Objectif

Modéliser puis vérifier le **chemin d’un paquet** entre deux VMs sur des réseaux différents, routé par un **Logical Router**, sécurisé par **ACLs**, et sortant vers l’Internet via **SNAT**. Produire un **diagramme logique** et la **liste des objets OVN** impliqués.

## ⏱ Durée

45–60 min (travail) + 15 min (debrief).

## ⚙️ Prérequis rapides

* `ovn-nbctl`, `ovn-sbctl`, `ovn-trace`, `ovs-vsctl`
* Lab minimal : 1x ovn-central + 2x ovn-host (ou namespaces simulant les VMs)

---

## 1) Topologie à construire (attendue)

* 2 Logical Switches : `ls-app` (10.10.10.0/24) et `ls-db` (10.10.20.0/24)
* 1 Logical Router : `lr-core`
* 2 VMs : `vm-app` (10.10.10.10) et `vm-db` (10.10.20.20)
* ACLs :

  * Autoriser TCP 5432 **de** `vm-app` **vers** `vm-db`
  * Refuser tout le reste entre `ls-app` et `ls-db`
* NAT :

  * **SNAT** pour `10.10.10.0/24` et `10.10.20.0/24` via `203.0.113.10` (sortie Internet)

---

## 2) Consignes — ce que vous devez livrer

1. **Diagramme logique** (ASCII ou dessiné) montrant LS, LR, ports, ACLs, SNAT.
2. **Inventaire des objets OVN** utilisés (LS, LR, LSP, LRP, ACL, NAT).
3. **Trajet du paquet** (étapes) pour :
   a) `vm-app → vm-db` (TCP/5432, autorisé)
   b) `vm-app → 1.1.1.1` (ICMP, sortant via SNAT)
4. **Preuve de validation** (sorties de commandes `ovn-*` et `ovn-trace`).

---

## 3) Gabarit de diagramme (à compléter)

```
                   Internet
                      ^
                      |  (SNAT: 203.0.113.10)
                +-----+------+
                |  lr-core   |  NAT, routes
  (ACL: allow   +--+-----+---+  deny default)
    tcp/5432)      |     |
                   |     |
         +---------+     +---------+
         |                         |
   +-----+------+            +-----+------+
   |  ls-app    |            |  ls-db     |
   | 10.10.10/24|            |10.10.20/24 |
   +-----+------+            +-----+------+
         |                         |
     [vm-app]                  [vm-db]
    10.10.10.10               10.10.20.20
```

> Ajoute sur le schéma : noms des **LRP/LSP**, priorités d’**ACL**, et l’IP SNAT.

---

## 4) Étapes guidées (commandes indicatives)

### a) Créer LS & LR

```bash
ovn-nbctl lr-add lr-core

ovn-nbctl ls-add ls-app
ovn-nbctl ls-add ls-db
```

### b) Relier LS↔LR (ports routeur & ports switch)

```bash
# Ports du routeur
ovn-nbctl lrp-add lr-core lrp-core-app fa:16:3e:aa:aa:01 10.10.10.1/24
ovn-nbctl lrp-add lr-core lrp-core-db  fa:16:3e:aa:aa:02 10.10.20.1/24

# Ports de switch côté routeur
ovn-nbctl lsp-add ls-app lsp-app-lr
ovn-nbctl lsp-set-type lsp-app-lr router
ovn-nbctl lsp-set-addresses lsp-app-lr "router"
ovn-nbctl lsp-set-options lsp-app-lr router-port=lrp-core-app

ovn-nbctl lsp-add ls-db lsp-db-lr
ovn-nbctl lsp-set-type lsp-db-lr router
ovn-nbctl lsp-set-addresses lsp-db-lr "router"
ovn-nbctl lsp-set-options lsp-db-lr router-port=lrp-core-db
```

### c) Créer les ports VMs (adresses MAC/IP au besoin)

```bash
ovn-nbctl lsp-add ls-app vm-app
ovn-nbctl lsp-set-addresses vm-app "fa:16:3e:10:10:10 10.10.10.10"

ovn-nbctl lsp-add ls-db vm-db
ovn-nbctl lsp-set-addresses vm-db  "fa:16:3e:10:20:20 10.10.20.20"
```

> Si tu simules les VMs avec **namespaces**, n’oublie pas d’attacher `vif-vm-app`/`vif-vm-db` à `br-int` avec `external_ids:iface-id=...`.

### d) ACLs (autoriser 5432 de app→db, refuser le reste)

```bash
# Par défaut: deny (priority 0)
ovn-nbctl acl-add ls-app to-lport   0 "ip4" drop
ovn-nbctl acl-add ls-db  to-lport   0 "ip4" drop
# Autoriser le flux app -> db (côté destination db)
ovn-nbctl acl-add ls-db  to-lport 1002 \
  'ip4 && tcp && tcp.dst==5432 && ip4.src==10.10.10.10 && ip4.dst==10.10.20.20' allow-related
```

> Variante stricte : ajouter aussi une ACL **from-lport** sur `ls-app` si tu veux limiter côté source.

### e) SNAT (sortie Internet)

```bash
# SNAT des deux prefixes privés via 203.0.113.10
ovn-nbctl lr-nat-add lr-core snat 203.0.113.10 10.10.10.0/24
ovn-nbctl lr-nat-add lr-core snat 203.0.113.10 10.10.20.0/24
```

---

## 5) Vérifications & cartographie du flux

### a) Inventaire des objets (copiez-collez dans votre rendu)

```bash
ovn-nbctl show
ovn-nbctl ls-list
ovn-nbctl lr-list
ovn-nbctl lsp-list ls-app
ovn-nbctl lsp-list ls-db
ovn-nbctl acl-list ls-app
ovn-nbctl acl-list ls-db
ovn-nbctl list nat
```

### b) Traces logiques (à inclure dans votre rendu)

* **Flux autorisé** `vm-app → vm-db` (TCP/5432) :

```bash
ovn-trace ls-app \
 'inport=="vm-app" && eth.src==fa:16:3e:10:10:10 && eth.dst==fa:16:3e:10:20:20 && ip4 && tcp && ip4.dst==10.10.20.20 && tcp.dst==5432'
```

* **Flux refusé** `vm-app → vm-db` (TCP/80) :

```bash
ovn-trace ls-app \
 'inport=="vm-app" && ip4 && tcp && ip4.dst==10.10.20.20 && tcp.dst==80'
```

* **Sortie Internet** `vm-app → 1.1.1.1` (ICMP → SNAT) :

```bash
ovn-trace ls-app \
 'inport=="vm-app" && ip4 && icmp4 && ip4.dst==1.1.1.1'
```

> Attendu : chemin vm-app → lr-core → (NAT) → sortie ; et **drop** pour TCP/80.

---

## 6) Grille d’auto-validation (check-list)

* [ ] Les deux LS existent (`ls-app`, `ls-db`) avec les bons subnets.
* [ ] Le LR (`lr-core`) a deux LRP (`10.10.10.1/24`, `10.10.20.1/24`).
* [ ] `vm-app` et `vm-db` sont créés et **up** (binding OK si VM simulée).
* [ ] Les ACLs montrent **allow 5432** et **deny par défaut**.
* [ ] Le NAT **SNAT** est présent pour les deux prefixes.
* [ ] `ovn-trace` montre **allow** pour 5432 et **drop** pour 80.
* [ ] `ovn-trace` vers `1.1.1.1` indique l’étape de **SNAT**.

---

## 7) Corrigé (référentiel rapide)

* **Objets** : 2×LS, 1×LR, 2×LRP, 4×LSP (2 VM + 2 router), ≥2 ACL, 2 NAT SNAT.
* **Diagramme** : conforme au gabarit, avec LSP/LRP nommés et SNAT annoté.
* **Traces** :

  * TCP/5432 = **allow-related** (to-lport sur ls-db, prio 1002).
  * TCP/80 = **drop** (prio 0).
  * ICMP vers Internet = chemin via `lr-core` + **SNAT 203.0.113.10**.

---

## 8) Pièges fréquents (à surveiller)

* Oublier `lsp-set-type ... router` et `router-port=...` → pas de liaison LS↔LR.
* Priorités d’ACL inversées (une règle allow moins prioritaire que le deny 0).
* Pas de **binding** (ports “down”) si les VIF ne sont pas attachés à `br-int`.
* Oublier la **gateway** dans la VM simulée (route par défaut via 10.10.10.1 / 10.10.20.1).

---

Si tu veux, je te fournis la **version “auto-corrigée”** (script qui crée tout + commandes `ovn-trace` prêtes) ainsi qu’un **template de fiche de rendu** pour tes stagiaires.
