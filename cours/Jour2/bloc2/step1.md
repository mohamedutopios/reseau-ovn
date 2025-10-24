Excellent 👌
Voici la section **“2️⃣ QoS et gestion de bande passante”** avec les concepts fondamentaux utilisés dans OVN (et plus généralement dans les réseaux SDN / OpenFlow).

---

# **2️⃣ QoS et gestion de bande passante**

La **Quality of Service (QoS)** est un mécanisme qui permet de **prioriser, limiter ou garantir** la bande passante pour certains types de trafic.
Dans OVN, elle s’applique directement sur les **ports logiques** (Logical Switch Ports) pour contrôler les flux sortants et entrants.

---

## 🧠 1️⃣ Concepts de base

### 🔹 **Shaping**

> Le *shaping* (mise en forme du trafic) contrôle la **vitesse moyenne de sortie** sur une interface.

* Il **diffère le trafic excédentaire** pour le lisser dans le temps.
* Le trafic au-delà de la limite est **mis en file d’attente** (bufferisé).
* Objectif : **réguler le débit** sans perte, en maintenant une courbe stable.

📈 Exemple :

* Port configuré pour 5 Mbit/s.
* Si une application tente d’envoyer 10 Mbit/s, OVS/OVN garde 5 Mbit/s et retarde le reste.

---

### 🔹 **Policing**

> Le *policing* est une forme plus stricte de limitation : les paquets dépassant la limite sont **supprimés**.

* Il ne met pas en file d’attente.
* Il agit **au moment du dépassement**.
* Objectif : **imposer une limite stricte** sans attendre.

📉 Exemple :

* Si une interface est limitée à 2 Mbit/s, tout trafic excédentaire est **droppé** immédiatement.

🧩 Différence avec le shaping :

| Mécanisme | Trafic excédentaire | Résultat |
| --------- | ------------------- | -------- |
| Shaping   | Mis en attente      | Retard   |
| Policing  | Supprimé            | Perte    |

---

### 🔹 **Burst**

> Le *burst* définit une **tolérance temporaire** de dépassement du débit autorisé.

* Permet d’envoyer un petit volume de données **au-dessus du plafond** pendant un court instant.
* Utile pour absorber des pics transitoires.
* Une fois le *burst* consommé, le shaping/policing reprend.

📘 Exemple :

* Débit max = 10 Mbit/s
* Burst = 2 Mbit/s
  → L’interface peut monter à 12 Mbit/s pendant quelques millisecondes.

---

### 🔹 **Priority Queue**

> Les *queues* (files de priorité) déterminent **l’ordre de passage** des paquets quand plusieurs flux partagent la même interface.

Chaque file a une **priorité** :

* priorité haute → faible latence (ex. VoIP, SSH)
* priorité basse → flux en arrière-plan (ex. backup, mise à jour)

💡 Dans OVS/OVN, les queues sont gérées au niveau du **QoS port** :

```bash
ovs-vsctl list qos
ovs-vsctl list queue
```

---

## ⚙️ 2️⃣ Application dans OVN

Dans OVN, la QoS est configurée sur un **Logical Switch Port (LSP)**.
Chaque port peut avoir :

* une **bande passante minimale (min-rate)** garantie,
* et une **bande passante maximale (max-rate)** imposée.

### Exemple :

```bash
ovn-nbctl qos-add ls-app from-lport 1001 ip4.src==10.0.10.10 rate=5000 burst=1000
```

➡️ Cette commande crée une **règle QoS** :

* appliquée au trafic sortant depuis `vm-app`,
* limite à **5 Mbit/s**, avec un *burst* de 1 Mbit/s.

---

## 🔍 3️⃣ Observation et contrôle

### Vérifier les règles QoS :

```bash
ovn-nbctl list QoS
```

### Vérifier les queues créées dans OVS :

```bash
docker exec -it ovn-host1 bash -lc 'ovs-vsctl list qos'
docker exec -it ovn-host1 bash -lc 'ovs-vsctl list queue'
```

### Supprimer une règle :

```bash
ovn-nbctl qos-del ls-app
```

---

## 🧪 4️⃣ Cas pratique — QoS dans le lab Colima

### A. Limiter le débit de `vm-app`

Depuis `ovn-control` :

```bash
ovn-nbctl qos-add ls-app from-lport 1001 "ip4.src==10.0.10.10" rate=2000 burst=500
```

→ Limite à **2 Mbit/s** sur les sorties de `vm-app`.

### B. Tester depuis `vm-app`

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app iperf3 -c 10.0.20.20 -t 10'
```

Résultat :

* débit plafonné ≈ **2 Mbit/s**
* trafic stable sans perte (shaping actif)

### C. Observer le débit sur `vm-db`

```bash
docker exec -it ovn-host2 bash -lc 'ip netns exec vm-db iperf3 -s'
```

---

## 🧭 5️⃣ Synthèse visuelle

| Mécanisme          | But                  | Comportement                            | OVN/OVS               |
| ------------------ | -------------------- | --------------------------------------- | --------------------- |
| **Shaping**        | Lisser               | Retarde le trafic excédentaire          | QoS port (rate)       |
| **Policing**       | Bloquer              | Supprime le trafic excédentaire         | QoS + police-action   |
| **Burst**          | Tolérance temporaire | Dépassement ponctuel autorisé           | QoS paramètre `burst` |
| **Priority Queue** | Priorisation         | Envoie en premier les paquets critiques | `queue-id` sur port   |

---

Souhaites-tu que je te montre maintenant la **mise en œuvre complète d’une QoS sur les ports logiques OVN dans ton lab Colima** (avec `ovn-nbctl`, `ovs-vsctl`, et test iperf3 entre `vm-app` et `vm-db`) ?
