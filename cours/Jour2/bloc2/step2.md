Parfait 👌
Voici la **procédure complète de configuration QoS dans OVN** — telle qu’on la ferait dans ton lab Colima (`ovn-control`, `ovn-host1`, `ovn-host2`), avec vérification dans OVS (`ovs-vsctl list queue`).
Cet atelier complète directement la section précédente sur **la QoS et la gestion de bande passante**.

---

# 🧩 **Atelier : Configuration QoS dans OVN**

## 🎯 Objectif

* Ajouter une **règle QoS sur un Logical Switch Port (LSP)**.
* Limiter la **bande passante sortante** du port logique relié à `vm-app`.
* Vérifier la création des **queues OVS** correspondantes avec `ovs-vsctl`.

---

## ⚙️ 1️⃣ Préparation

Assure-toi que ton lab est actif :

```bash
docker ps
```

Tu dois voir :

```
ovn-control
ovn-host1
ovn-host2
```

Et que les namespaces existent :

```bash
docker exec -it ovn-host1 ip netns list
```

→ doit afficher `vm-app`.

---

## 🧩 2️⃣ Ajouter une règle QoS sur le Logical Switch Port

Depuis le **contrôleur central** (`ovn-control`) :

### A. Identifier le Logical Switch et le port

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl show'
```

Tu verras quelque chose comme :

```
switch ls-app
    port vm-app
    type=""
    addresses="fa:16:3e:10:10:10 10.0.10.10"
```

👉 Le Logical Switch est **ls-app**, et le port est **vm-app**.

---

### B. Créer la règle QoS (limite 2 Mbit/s)

Ajoute une règle QoS sur ce port logique :

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl qos-add ls-app from-lport 1001 "ip4.src==10.0.10.10" rate=2000 burst=500
'
```

💡 Signification :

* `from-lport` → applique la QoS **en sortie** depuis le port logique (trafic émis).
* `rate=2000` → limite à **2 Mbit/s**.
* `burst=500` → autorise une brève montée à **2,5 Mbit/s**.
* `priority=1001` → priorité de la règle dans la table QoS.

---

## 🔍 3️⃣ Vérification dans OVN

### A. Vérifie la présence de la règle dans la Northbound DB

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl list QoS'
```

Sortie attendue :

```
_uuid               : 1234abcd-...
action              : rate=2000,burst=500
direction           : from-lport
external_ids        : {}
match               : "ip4.src==10.0.10.10"
priority            : 1001
```

---

## 🧠 4️⃣ Vérification dans OVS (niveau physique)

Quand la règle QoS est propagée, OVN crée automatiquement :

* un objet `QoS` dans OVS,
* une ou plusieurs `queue` associée(s) au port logique concerné.

Sur **ovn-host1** :

```bash
docker exec -it ovn-host1 bash -lc 'ovs-vsctl list qos'
```

Tu verras :

```
_uuid               : aabbccdd-...
type                : linux-htb
other_config        : {max-rate="2000000", burst="500000"}
queues              : {0=1234abcd-...}
```

Puis :

```bash
docker exec -it ovn-host1 bash -lc 'ovs-vsctl list queue'
```

Résultat :

```
_uuid               : 1234abcd-...
other_config        : {max-rate="2000000"}
```

➡️ Cela confirme que le **QoS logical port** s’est matérialisé en **queue physique** dans OVS.

---

## 🚀 5️⃣ Test de bande passante (optionnel)

### Lancer `iperf3` sur `vm-db`

```bash
docker exec -it ovn-host2 bash -lc 'ip netns exec vm-db iperf3 -s'
```

### Lancer le client depuis `vm-app`

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app iperf3 -c 10.0.20.20 -t 10'
```

Résultat attendu :

```
[ ID] Interval           Transfer     Bandwidth
[  4]   0.00-10.00 sec   2.38 MBytes  2.00 Mbits/sec
```

---

## 🧹 6️⃣ Suppression ou modification de la QoS

Supprimer la règle :

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl qos-del ls-app'
```

Modifier la limite :

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl set QoS <UUID> other_config:rate=5000 other_config:burst=1000
'
```

> 🔍 Pour retrouver l’UUID :
> `ovn-nbctl list QoS | grep _uuid`

---

## 🧭 7️⃣ Récapitulatif

| Étape            | Commande clé                        | Description                            |
| ---------------- | ----------------------------------- | -------------------------------------- |
| Création QoS     | `ovn-nbctl qos-add ...`             | Ajoute une règle sur un port logique   |
| Vérification OVN | `ovn-nbctl list QoS`                | Vérifie la QoS dans la NB DB           |
| Vérification OVS | `ovs-vsctl list qos` / `list queue` | Vérifie les files et limites physiques |
| Test débit       | `iperf3`                            | Vérifie l’application effective        |

---

Souhaites-tu que je te donne la **version automatisée de cet atelier** (script `qos-lab.sh` à exécuter dans ton répertoire `ovn-colima-lab`) qui crée la règle, teste le débit, et montre les queues ?
