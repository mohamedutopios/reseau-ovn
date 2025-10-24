Excellent 👌
Voici la section complète **« 3️⃣ Sécurité et isolation – ACLs dans OVN »**, essentielle pour comprendre la gestion du filtrage réseau, l’isolation entre tenants, et le contrôle d’accès dans un environnement SDN basé sur OVN.

---

# **3️⃣ Sécurité et isolation dans OVN**

## 🧠 1️⃣ Introduction aux ACLs

Les **ACLs (Access Control Lists)** dans OVN sont les **règles de filtrage logiques** qui définissent **quel trafic est autorisé ou bloqué** entre ports logiques.
Elles remplacent les pare-feu traditionnels en agissant **directement dans le pipeline SDN** (tables OpenFlow générées).

Les ACLs dans OVN sont **stateful**, c’est-à-dire qu’une connexion autorisée (par exemple TCP SYN) ouvre automatiquement le flux retour (TCP ACK).

---

## ⚙️ 2️⃣ Structure d’une ACL

### Format général :

```bash
ovn-nbctl acl-add <logical-switch> <direction> <priority> <match> <action>
```

| Élément            | Description                                                                |
| ------------------ | -------------------------------------------------------------------------- |
| **logical-switch** | Commutateur logique cible (ex : `ls-app`)                                  |
| **direction**      | `to-lport` (vers le port logique) ou `from-lport` (depuis le port logique) |
| **priority**       | Valeur numérique (0–32767) définissant la priorité de la règle             |
| **match**          | Expression logique (OVS expression syntax) qui décrit le trafic            |
| **action**         | Action à appliquer (`allow`, `allow-related`, `drop`, `reject`)            |

---

## 🧩 3️⃣ Direction des ACLs

| Direction      | Flux concerné                                | Exemple               |
| -------------- | -------------------------------------------- | --------------------- |
| **from-lport** | Sortant depuis le port logique (VM → réseau) | `ip4.src==10.0.10.10` |
| **to-lport**   | Entrant vers le port logique (réseau → VM)   | `ip4.dst==10.0.10.10` |

🔹 **OVN applique les ACLs en entrée et en sortie** pour chaque Logical Switch Port.
Tu peux choisir d’en appliquer seulement dans une direction pour simplifier le modèle de sécurité.

---

## 🧮 4️⃣ Priorités

| Priorité | Type de règle                  | Usage typique                           |
| -------- | ------------------------------ | --------------------------------------- |
| `>=1000` | Règle explicite                | Autoriser ou refuser un flux spécifique |
| `100`    | Règle standard (intermédiaire) | Services DHCP, DNS, etc.                |
| `0`      | Catch-all (par défaut)         | Drop ou deny global                     |

🔹 **OVN évalue les ACLs par priorité décroissante** :
la première qui correspond au paquet est appliquée.

---

## 🧱 5️⃣ Actions disponibles

| Action            | Effet                                          | Description             |
| ----------------- | ---------------------------------------------- | ----------------------- |
| **allow**         | Autorise le trafic                             | Sans suivi de connexion |
| **allow-related** | Autorise + connexions associées (TCP stateful) | Recommandé              |
| **drop**          | Supprime silencieusement le trafic             | Par défaut de sécurité  |
| **reject**        | Rejette et notifie la source (ICMP reject)     | Utile en debug / test   |

---

## 🔍 6️⃣ Exemples de règles courantes

### ✅ Autoriser ICMP (ping)

```bash
ovn-nbctl acl-add ls-app to-lport 1001 "ip4 && icmp4" allow-related
```

### ✅ Autoriser HTTP entrant vers vm-db

```bash
ovn-nbctl acl-add ls-db to-lport 1002 "ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20" allow-related
```

### 🚫 Bloquer tout le reste

```bash
ovn-nbctl acl-add ls-app to-lport 0 "ip4" drop
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop
```

---

## 🔒 7️⃣ Isolation entre tenants

Chaque **Logical Switch** peut servir de **segment réseau isolé** :

* Les VMs d’un même switch peuvent communiquer selon les ACLs.
* Les VMs de switches différents nécessitent un **Logical Router**.
* Les ACLs appliquées sur les ports du Logical Router peuvent restreindre le trafic **inter-segment**.

🧠 Exemple :

* `ls-app` (app front-end)
* `ls-db` (base de données)
* ACLs interdisant tout sauf TCP/3306 du front vers la DB :

```bash
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && tcp && tcp.dst==3306 && ip4.src==10.0.10.10" allow-related
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop
```

---

## 🔬 8️⃣ Vérification et debug

### Lister les ACLs :

```bash
ovn-nbctl acl-list ls-db
```

### Supprimer toutes les ACLs d’un Logical Switch :

```bash
ovn-nbctl acl-del ls-db
```

### Vérifier la correspondance dans OpenFlow :

```bash
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | grep acl'
```

### Tracer un flux (via ovn-trace) :

```bash
docker exec -it ovn-control bash -lc \
'ovn-trace ls-app "inport==\"vm-app\" && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20 && tcp && tcp.dst==80"'
```

---

## 🧪 9️⃣ Cas pratique – isolation entre deux VMs

### A. Supprimer les ACLs existantes :

```bash
ovn-nbctl acl-del ls-app
ovn-nbctl acl-del ls-db
```

### B. Appliquer un modèle “deny all” :

```bash
ovn-nbctl acl-add ls-app to-lport 0 "ip4" drop
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop
```

### C. Autoriser uniquement le ping :

```bash
ovn-nbctl acl-add ls-app to-lport 1001 "ip4 && icmp4" allow-related
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && icmp4" allow-related
```

### D. Vérifier :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 10.0.20.20 || echo "HTTP bloqué (OK)"'
```

➡️ Résultat : le ping passe, HTTP est bloqué.

---

## 🧭 10️⃣ Résumé

| Élément       | Description                                               |
| ------------- | --------------------------------------------------------- |
| **Format**    | `ovn-nbctl acl-add <LS> <dir> <prio> <match> <action>`    |
| **Direction** | `to-lport` (entrant) / `from-lport` (sortant)             |
| **Priorité**  | 0–32767, plus élevé = plus spécifique                     |
| **Actions**   | `allow`, `allow-related`, `drop`, `reject`                |
| **Stateful**  | Oui (`allow-related` suit les connexions TCP)             |
| **Debug**     | `ovn-nbctl acl-list`, `ovn-trace`, `ovs-ofctl dump-flows` |

---

Souhaites-tu que je te fasse un **atelier pratique Colima “ACL dynamique”**, où tu ajoutes, modifies et supprimes des ACLs en temps réel (avec tests `ping` et `curl` entre VMs) pour illustrer le concept d’isolation réseau ?
