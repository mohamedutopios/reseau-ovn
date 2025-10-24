Parfait 👌
Voici le **contenu complet et détaillé de l’Atelier 2 – Manipulation avec les outils OVN**, adapté à ton **lab Colima** (avec les 3 conteneurs : control, host1, host2).
C’est un atelier **entièrement pratique**, qui illustre toutes les commandes clés : création d’un réseau logique, liaisons, IP, ACL, NAT.

---

# 🧩 **Atelier 2 – Manipulation avec les outils OVN**

## 🎯 Objectifs pédagogiques

* Savoir utiliser les outils d’administration OVN :

  * `ovn-nbctl`, `ovn-sbctl`, `ovn-trace`, `ovs-vsctl`.
* Créer un **réseau logique complet** :

  * Deux *Logical Switches* (LS1, LS2) et un *Logical Router* (LR1).
* Simuler deux VMs reliées à ces switches.
* Configurer IP/DHCP, ACL (ping, HTTP) et NAT (SNAT/DNAT).
* Vérifier le flux avec `ovn-trace`.

---

## 1️⃣ **Commandes principales à retenir**

| Outil               | Fonction                                                          |
| ------------------- | ----------------------------------------------------------------- |
| `ovn-nbctl`         | Manipule la base de données *Northbound* (configuration logique). |
| `ovn-sbctl`         | Interroge la base *Southbound* (configuration effective).         |
| `ovn-nbctl ls-add`  | Ajoute un *Logical Switch*.                                       |
| `ovn-nbctl lr-add`  | Ajoute un *Logical Router*.                                       |
| `ovn-nbctl lsp-add` | Ajoute un *Logical Switch Port* (VM ou lien vers routeur).        |
| `ovn-nbctl lrp-add` | Ajoute un *Logical Router Port* (interface du routeur).           |

---

## 2️⃣ **Création d’un réseau logique**

### ➤ Étape 1 — Créer les objets de base

Sur le **nœud `ovn-control`** :

```bash
# Logical Router
ovn-nbctl lr-add lr-demo

# Logical Switches
ovn-nbctl ls-add ls-app
ovn-nbctl ls-add ls-db
```

---

### ➤ Étape 2 — Connecter le routeur aux switches

```bash
# Ajouter les interfaces du routeur
ovn-nbctl lrp-add lr-demo lrp-demo-app fa:16:3e:00:00:aa 10.0.10.1/24
ovn-nbctl lrp-add lr-demo lrp-demo-db  fa:16:3e:00:00:bb 10.0.20.1/24

# Connecter les ports routeur ↔ switch
ovn-nbctl lsp-add ls-app lsp-app-lr
ovn-nbctl lsp-set-type lsp-app-lr router
ovn-nbctl lsp-set-addresses lsp-app-lr "router"
ovn-nbctl lsp-set-options lsp-app-lr router-port=lrp-demo-app

ovn-nbctl lsp-add ls-db lsp-db-lr
ovn-nbctl lsp-set-type lsp-db-lr router
ovn-nbctl lsp-set-addresses lsp-db-lr "router"
ovn-nbctl lsp-set-options lsp-db-lr router-port=lrp-demo-db
```

🧠 Résultat attendu :

```
[vm-app] 10.0.10.10/24 → ls-app → lr-demo → ls-db → [vm-db] 10.0.20.20/24
```

---

### ➤ Étape 3 — Simuler les VMs (via namespaces sur host1 & host2)

Sur `ovn-host1` (pour VM1) :

```bash
ip netns add vm-app
ip link add veth-app type veth peer name vif-app
ip link set veth-app netns vm-app
ip netns exec vm-app ip addr add 10.0.10.10/24 dev veth-app
ip netns exec vm-app ip link set veth-app up
ip netns exec vm-app ip route add default via 10.0.10.1
ovs-vsctl add-port br-int vif-app -- set Interface vif-app external_ids:iface-id=vm-app
```

Sur `ovn-host2` (pour VM2) :

```bash
ip netns add vm-db
ip link add veth-db type veth peer name vif-db
ip link set veth-db netns vm-db
ip netns exec vm-db ip addr add 10.0.20.20/24 dev veth-db
ip netns exec vm-db ip link set veth-db up
ip netns exec vm-db ip route add default via 10.0.20.1
ovs-vsctl add-port br-int vif-db -- set Interface vif-db external_ids:iface-id=vm-db
```

---

### ➤ Étape 4 — Ajouter les ports logiques pour les VMs

Sur le **control** :

```bash
ovn-nbctl lsp-add ls-app vm-app
ovn-nbctl lsp-set-addresses vm-app "fa:16:3e:10:10:10 10.0.10.10"

ovn-nbctl lsp-add ls-db vm-db
ovn-nbctl lsp-set-addresses vm-db "fa:16:3e:20:20:20 10.0.20.20"
```

---

## 3️⃣ **Configuration DHCP**

Facultatif (pour IP auto-attribuées), mais utile pour la suite :

```bash
ovn-nbctl dhcp-options-create 10.0.10.0/24 \
  router=10.0.10.1 server_id=10.0.10.1 server_mac=fa:16:3e:00:00:aa \
  lease_time=3600 dns_server=8.8.8.8
DHCP_APP=$(ovn-nbctl --bare --columns=_uuid list DHCP_Options)

ovn-nbctl lsp-set-dhcpv4-options vm-app $DHCP_APP
```

Idem pour `ls-db` si tu veux que VM2 reçoive son IP automatiquement.

---

## 4️⃣ **Ajout de règles ACL**

Exemples : autoriser ping et HTTP, bloquer le reste.

```bash
# Autoriser ICMP (ping)
ovn-nbctl acl-add ls-app to-lport 1001 "ip4 && icmp4" allow-related
ovn-nbctl acl-add ls-db  to-lport 1001 "ip4 && icmp4" allow-related

# Autoriser TCP/80
ovn-nbctl acl-add ls-db to-lport 1002 "ip4 && tcp && tcp.dst==80" allow-related

# Bloquer tout le reste
ovn-nbctl acl-add ls-app to-lport 0 "ip4" drop
ovn-nbctl acl-add ls-db  to-lport 0 "ip4" drop
```

Vérifie :

```bash
ovn-nbctl acl-list ls-app
ovn-nbctl acl-list ls-db
```

---

## 5️⃣ **Mise en place du NAT**

### ➤ SNAT : trafic sortant vers Internet

```bash
ovn-nbctl lr-nat-add lr-demo snat 203.0.113.10 10.0.0.0/8
```

### ➤ DNAT : floating IP publique pour VM2

```bash
ovn-nbctl lr-nat-add lr-demo dnat_and_snat 203.0.113.50 10.0.20.20
```

---

## 6️⃣ **Vérifications**

### a) Tables OVN

```bash
ovn-nbctl show
ovn-sbctl show
```

### b) Vérifier les bindings

```bash
ovn-sbctl list Port_Binding | grep logical_port
```

### c) Tester la connectivité

Sur `ovn-host1` :

```bash
ip netns exec vm-app ping -c 3 10.0.20.20
```

Sur `ovn-control` :

```bash
ovn-trace "ls-app" 'inport=="vm-app" && ip4.dst==10.0.20.20 && icmp4'
```

Résultat attendu :

```
ingress(dp="ls-app", inport="vm-app"): output to "lrp-demo-app"
egress(dp="lr-demo", outport="lrp-demo-db"): output to "ls-db"
ingress(dp="ls-db", inport="lrp-demo-db"): output to "vm-db"
```

---

## 🧠 **Synthèse**

| Élément        | Objectif                     | Commande clé               |
| -------------- | ---------------------------- | -------------------------- |
| Logical Switch | Segmentation réseau L2       | `ovn-nbctl ls-add`         |
| Logical Router | Routage distribué            | `ovn-nbctl lr-add`         |
| Logical Port   | Interface logique (VM ou LR) | `ovn-nbctl lsp-add`        |
| DHCP           | Attribution d’adresses       | `ovn-nbctl dhcp-options-*` |
| ACL            | Sécurité logique L3/L4       | `ovn-nbctl acl-*`          |
| NAT            | Accès public / IP flottante  | `ovn-nbctl lr-nat-*`       |

---

## ✅ **Résultat final**

Schéma logique attendu :

```
             Internet
                 |
          (SNAT 203.0.113.10)
                 |
             [lr-demo]
           /             \
   10.0.10.0/24       10.0.20.0/24
   [ls-app]            [ls-db]
      |                   |
   vm-app              vm-db
 (10.0.10.10)        (10.0.20.20)
```

---

Souhaites-tu que je t’ajoute maintenant la **version automatisée (script `setup-atelier2.sh`)** qui crée automatiquement toutes ces étapes (Logical Switches, Router, VMs, ACL, NAT) dans ton lab Colima ?
👉 Tu pourrais l’exécuter directement dans `ovn-control` et avoir tout le réseau logique prêt en une commande.
