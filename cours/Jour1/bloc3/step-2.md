Excellent 👌
Nous continuons logiquement avec la sous-section **Ports logiques et bindings**, cœur du modèle d’interconnexion dans OVN.
C’est une partie technique mais fondamentale pour comprendre comment OVN relie ses objets logiques (switch, routeur) à la réalité des hôtes physiques.

---

## 🧩 **Ports logiques et bindings**

### 🎯 **Objectif pédagogique**

Comprendre le rôle des **ports logiques (Logical Ports)** dans OVN, leurs différents **types et états**, et la manière dont ils sont **associés (“bindés”)** à des hôtes physiques via le **chassis binding**.

---

## 1️⃣ **Qu’est-ce qu’un port logique (LSP)**

Un **Logical Switch Port (LSP)** est un **point de connexion logique** dans un **Logical Switch (LS)**.
Il représente une interface virtuelle, comme une carte réseau d’une VM, d’un conteneur, ou d’un service OVN (routeur, DHCP, etc.).

Chaque LSP contient :

* Une **adresse MAC** (et éventuellement IP)
* Un **type** (VM, routeur, localnet, etc.)
* Un **binding** vers un hôte (le « chassis ») si la VM y réside
* Des **règles de sécurité**, de QoS et des options spécifiques

---

## 2️⃣ **Types de ports logiques**

| Type                          | Description                                                | Exemple d’usage                      |
| ----------------------------- | ---------------------------------------------------------- | ------------------------------------ |
| **`vif` (Virtual Interface)** | Interface d’une VM ou d’un conteneur                       | Port attaché à une instance Nova     |
| **`router`**                  | Interface connectant un Logical Switch à un Logical Router | Liaison LS ↔ LR                      |
| **`localnet`**                | Interface vers le réseau physique (provider)               | Accès Internet / VLAN                |
| **`patch`**                   | Connexion entre deux objets logiques internes              | Liaison interne LS↔LS                |
| **`external`**                | Sortie vers l’extérieur du cloud (NAT, floating IP)        | Interface publique d’un routeur      |
| **`localport`**               | Port logique local, non distribué                          | Port utilisé pour monitoring ou test |

#### 🧠 Exemple de visualisation :

```
Logical Switch "ls-demo"
 ├── Port vm1 (type=vif, MAC=fa:16:3e:00:00:01)
 ├── Port vm2 (type=vif, MAC=fa:16:3e:00:00:02)
 └── Port lr-link (type=router)
```

---

## 3️⃣ **Création et configuration de ports**

### 🧪 Exemple : créer deux ports VM et un port de routeur

```bash
# Création du switch logique
ovn-nbctl ls-add ls-demo

# Ajout des ports de VM
ovn-nbctl lsp-add ls-demo vm1
ovn-nbctl lsp-set-addresses vm1 "fa:16:3e:00:00:01 10.0.0.2"
ovn-nbctl lsp-add ls-demo vm2
ovn-nbctl lsp-set-addresses vm2 "fa:16:3e:00:00:02 10.0.0.3"

# Ajout d’un port de type “router” vers un Logical Router
ovn-nbctl lsp-add ls-demo ls-demo-lr
ovn-nbctl lsp-set-type ls-demo-lr router
ovn-nbctl lsp-set-options ls-demo-lr router-port=lr-demo-private
ovn-nbctl lsp-set-addresses ls-demo-lr "router"
```

---

## 4️⃣ **Binding : lien entre port logique et hôte physique**

Un **binding** associe un port logique à un **châssis** (l’hôte sur lequel tourne la VM ou le container).

#### 🔧 Processus :

1. L’hyperviseur démarre une VM.
2. L’interface virtuelle (tap ou vnet) est connectée à `br-int`.
3. L’**ovn-controller** local détecte cette interface.
4. Il lit la **Southbound DB** et envoie un message d’attachement :
   `port X est désormais sur chassis Y`.
5. OVN met à jour la table **Port_Binding** dans la **SB DB**.

#### Exemple :

```bash
ovn-sbctl list Port_Binding
```

Sortie typique :

```
_uuid               : 1234-5678
logical_port        : "vm1"
chassis             : "compute-01"
datapath            : "ls-demo"
mac                 : ["fa:16:3e:00:00:01"]
```

---

### 🧩 **La table Port_Binding (Southbound DB)**

| Champ            | Description                                      |
| ---------------- | ------------------------------------------------ |
| **logical_port** | Nom du port logique (ex : vm1)                   |
| **datapath**     | Référence au Logical Switch                      |
| **mac**          | Adresse MAC associée                             |
| **chassis**      | Nom du nœud hôte (binding)                       |
| **tunnel_key**   | Identifiant utilisé pour les tunnels Geneve      |
| **encap**        | Type de tunnel (vxlan, geneve…)                  |
| **options**      | Paramètres spécifiques (router-port, DHCP, etc.) |

---

## 5️⃣ **Ports up/down et état de binding**

* Lorsqu’un port logique est créé, il est en **état “down”** tant qu’aucun binding n’existe.
* Dès qu’une VM est démarrée et détectée par `ovn-controller`, le port passe à **“up”**.

#### Vérification :

```bash
ovn-nbctl get Logical_Switch_Port vm1 up
```

→ `true` si le port est opérationnel (binding effectif).

#### Simulation :

```bash
ovn-nbctl set Logical_Switch_Port vm1 up=true
```

(utilisé pour test sans VM réelle)

---

## 6️⃣ **Visualisation complète**

```
+------------------------------+
|  Logical Switch : ls-demo    |
+------------------------------+
| vm1   (vif) → bound to compute-01 |
| vm2   (vif) → bound to compute-02 |
| ls-demo-lr (router) → connect to lr-demo |
+------------------------------+

Southbound DB :
Port_Binding(vm1) → chassis=compute-01
Port_Binding(vm2) → chassis=compute-02
```

Chaque nœud `ovn-controller` ne programme que les ports logiques **bindés localement**, garantissant la **scalabilité horizontale**.

---

## 🧠 **En résumé**

| Élément                       | Rôle                                     | Niveau                  |
| ----------------------------- | ---------------------------------------- | ----------------------- |
| **Logical Switch Port (LSP)** | Interface logique L2                     | Northbound DB           |
| **Port_Binding**              | Lien entre port logique et hôte physique | Southbound DB           |
| **ovn-controller**            | Détecte et maintient le binding          | Hôte local              |
| **State up/down**             | Indique l’état de connectivité           | Synchronisation NB ↔ SB |

---

Souhaites-tu que je développe la **suite directe** :
👉 **4. ACLs, DHCP, et NAT logiques** — c’est la dernière partie des objets logiques avant de passer au **lab pratique “Création complète d’un réseau logique OVN”** (Jour 1 après-midi) ?

