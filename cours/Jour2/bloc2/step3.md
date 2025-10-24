Excellent 👌
Voici le **TP “Simulation d’un goulot d’étranglement contrôlé entre deux VMs”** dans ton lab OVN/Colima.
L’objectif est de **créer une congestion maîtrisée** via une règle **QoS (limitation de débit)**, pour observer comment OVN et OVS gèrent la bande passante en situation de contrainte.

---

# 🧩 **Atelier – Goulot d’étranglement contrôlé (QoS dynamique)**

## 🎯 Objectifs

* Créer un **réseau logique OVN** entre deux VMs (`vm-app` ↔ `vm-db`).
* Appliquer une **limite de bande passante sortante** sur `vm-app`.
* Observer l’impact sur les performances réseau avec `iperf3`.
* Relâcher la contrainte pour mesurer le retour à la normale.

---

## ⚙️ **1. Préparation**

Assure-toi que ton lab OVN fonctionne :

```bash
docker ps
```

Tu dois voir :

```
ovn-control
ovn-host1
ovn-host2
```

Et que les namespaces sont présents :

```bash
docker exec -it ovn-host1 ip netns list
```

→ doit afficher `vm-app`.

---

## 🚀 **2. Lancer les serveurs de test**

### Sur `ovn-host2` (vm-db)

Démarre le serveur `iperf3` :

```bash
docker exec -it ovn-host2 bash -lc 'ip netns exec vm-db iperf3 -s'
```

### Sur `ovn-host1` (vm-app)

Teste la connectivité :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

---

## 🧩 **3. Test de débit de référence (sans limitation)**

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app iperf3 -c 10.0.20.20 -t 10'
```

Résultat attendu :

```
[ ID] Interval           Transfer     Bandwidth
[  4]   0.00-10.00 sec  120 MBytes  100 Mbits/sec
```

➡️ Cela représente le débit **brut maximal** sur ton lien OVN.

---

## ⚙️ **4. Application d’un goulot d’étranglement contrôlé**

Depuis le **contrôleur OVN** (`ovn-control`) :

### A. Crée une règle QoS sur le port logique de `vm-app`

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl qos-add ls-app from-lport 1001 "ip4.src==10.0.10.10" rate=5000 burst=500
'
```

➡️ Limite à **5 Mbit/s** avec un petit *burst* pour lisser.

### B. Vérifie la présence de la règle

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl list QoS'
```

---

## 🔍 **5. Vérification dans OVS**

Sur `ovn-host1` (où est connectée `vm-app`) :

```bash
docker exec -it ovn-host1 bash -lc 'ovs-vsctl list qos'
docker exec -it ovn-host1 bash -lc 'ovs-vsctl list queue'
```

Tu verras :

```
other_config        : {max-rate="5000000", burst="500000"}
type                : linux-htb
```

---

## 🧪 **6. Test de performance sous limitation**

Depuis `vm-app` :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app iperf3 -c 10.0.20.20 -t 10'
```

Résultat attendu :

```
[ ID] Interval           Transfer     Bandwidth
[  4]   0.00-10.00 sec   5.80 MBytes  4.86 Mbits/sec
```

💡 Le débit est plafonné à ~5 Mbit/s :
tu viens de **créer un goulot d’étranglement contrôlé** entre `vm-app` et `vm-db`.

---

## 🔁 **7. Modifier dynamiquement la limite**

Tu peux changer la limite **à chaud** :

### Exemple : remonter à 20 Mbit/s

```bash
docker exec -it ovn-control bash -lc '
UUID=$(ovn-nbctl list QoS | grep _uuid | awk "{print \$3}");
ovn-nbctl set QoS $UUID other_config:rate=20000 other_config:burst=1000
'
```

### Retester :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app iperf3 -c 10.0.20.20 -t 10'
```

➡️ Le débit devrait remonter vers ~20 Mbit/s.

---

## 🧹 **8. Nettoyage**

Supprimer la règle QoS :

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl qos-del ls-app'
```

---

## 🧠 **9. Ce que tu observes**

| Étape         | Débit observé | Interprétation               |
| ------------- | ------------- | ---------------------------- |
| Sans QoS      | ~100 Mbit/s   | Débit brut maximum           |
| QoS 5 Mbit/s  | ~5 Mbit/s     | Goulot d’étranglement simulé |
| QoS 20 Mbit/s | ~20 Mbit/s    | Limite relevée dynamiquement |
| QoS supprimée | ~100 Mbit/s   | Retour à la normale          |

---

## 🧭 **10. Résumé des commandes clés**

| Objectif            | Commande                                                                             |
| ------------------- | ------------------------------------------------------------------------------------ |
| Ajouter QoS         | `ovn-nbctl qos-add ls-app from-lport 1001 "ip4.src==10.0.10.10" rate=5000 burst=500` |
| Lister QoS OVN      | `ovn-nbctl list QoS`                                                                 |
| Vérifier queues OVS | `ovs-vsctl list qos` / `ovs-vsctl list queue`                                        |
| Modifier la limite  | `ovn-nbctl set QoS <UUID> other_config:rate=20000`                                   |
| Supprimer QoS       | `ovn-nbctl qos-del ls-app`                                                           |

---

Souhaites-tu que je t’ajoute un **script automatisé `simulate-bottleneck.sh`** pour exécuter toutes ces étapes (création QoS → test → ajustement → suppression) en une seule commande ?
