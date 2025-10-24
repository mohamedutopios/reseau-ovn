Excellent 👌
Voici le **Cas 2 : ACL erronée (deny all)** — un scénario très fréquent dans les environnements OVN où une règle trop générale (priorité haute, match large) bloque tout le trafic inter-VM.
Tu vas voir comment identifier l’erreur, tracer le flux, et corriger la configuration.

---

# 🧩 **Cas 2 : ACL erronée (deny all)**

## 🎯 Objectif

Diagnostiquer une perte de connectivité causée par une **ACL trop restrictive**, puis appliquer la **méthode de correction** en ajustant la priorité et les conditions de correspondance.

---

## 🧱 1️⃣ **Contexte**

| Élément           | Nom                                              | Description                       |
| ----------------- | ------------------------------------------------ | --------------------------------- |
| Logical Switch #1 | `ls-app`                                         | Contient `vm-app` (10.0.10.10/24) |
| Logical Switch #2 | `ls-db`                                          | Contient `vm-db` (10.0.20.20/24)  |
| Logical Router    | `lr-demo`                                        | Connecte les deux LS              |
| ACL fautive       | `to-lport priority=1001 match=(ip4) action=drop` | Interdit tout trafic IPv4         |

💡 Cette ACL a probablement été ajoutée pour sécuriser le réseau, mais elle **bloque même le trafic légitime**, faute de règle “allow” prioritaire.

---

## 🚨 2️⃣ **Symptômes observés**

Depuis `vm-app` :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

Résultat :

```
From 10.0.10.10 icmp_seq=1 Destination Host Unreachable
```

Même comportement pour le HTTP :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 10.0.20.20 || echo "HTTP bloqué"'
```

➡️ Tous les flux sont bloqués. Pas d’erreur réseau physique : **problème logique (ACL)**.

---

## 🔍 3️⃣ **Diagnostic pas à pas**

### **Étape 1 – Vérifier les ACL configurées**

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-db'
```

Résultat :

```
to-lport priority=1001, match=(ip4), action=drop
```

➡️ Une seule règle — elle **droppe tout le trafic IPv4 entrant vers `ls-db`**, sans exception.

---

### **Étape 2 – Vérifier la Southbound DB**

```bash
docker exec -it ovn-control bash -lc 'ovn-sbctl lflow-list | grep ACL'
```

Résultat :

```
Logical_Flow table=ACL, priority=1001, match=(ip4), actions=drop
```

➡️ La règle est bien propagée dans la SBDB — elle agit globalement sur `br-int`.

---

### **Étape 3 – Simulation de flux avec ovn-trace**

```bash
docker exec -it ovn-control bash -lc \
'ovn-trace ls-app "inport==\"vm-app\" && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20 && tcp && tcp.dst==80"'
```

Sortie :

```
ingress(dp="ls-app", inport="vm-app")
    ...
    match (ip4), priority=1001, action=drop
    --> ACL: drop
```

➡️ Le paquet est clairement rejeté par la règle `drop` d’ACL.

---

### **Étape 4 – Vérifier les logs OVN**

```bash
docker exec -it ovn-host2 bash -lc 'journalctl -u ovn-controller -n 10'
```

Tu peux y voir :

```
ovn-controller[372]: Dropped logical flow for ip4 packet due to ACL drop rule
```

---

## 🧩 4️⃣ **Correction**

### **Étape 1 – Supprimer la règle fautive**

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-del ls-db to-lport 1001 "ip4"'
```

### **Étape 2 – Ajouter des règles correctes**

Autoriser ICMP et HTTP, puis refuser tout le reste (modèle “deny par défaut” maîtrisé) :

```bash
# ICMP autorisé
docker exec -it ovn-control bash -lc \
'ovn-nbctl acl-add ls-db to-lport 2001 "ip4 && icmp4" allow-related'

# HTTP autorisé
docker exec -it ovn-control bash -lc \
'ovn-nbctl acl-add ls-db to-lport 2000 "ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20" allow-related'

# Drop par défaut
docker exec -it ovn-control bash -lc \
'ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop'
```

---

## 🧪 5️⃣ **Vérification**

### **Ping (autorisé)**

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

✅ Doit passer.

### **HTTP (autorisé)**

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 10.0.20.20 | head -n 1'
```

✅ Réponse HTTP visible.

### **SSH ou autres ports (bloqués)**

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app nc -zv 10.0.20.20 22 || echo "SSH bloqué (OK)"'
```

🚫 Connexion refusée → comportement normal.

---

## 🔬 6️⃣ **Vérification technique**

### Vérifie la nouvelle ACL :

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-db'
```

Extrait attendu :

```
to-lport priority=2001, match=(ip4 && icmp4), action=allow-related
to-lport priority=2000, match=(ip4 && tcp && tcp.dst==80), action=allow-related
to-lport priority=0, match=(ip4), action=drop
```

### Vérifie la traduction OpenFlow :

```bash
docker exec -it ovn-host2 bash -lc 'ovn-appctl -t ovn-controller ofctrl/dump-flows | grep tcp_dst=80'
```

Tu verras les actions correspondantes à `allow`.

---

## 🧭 **Récapitulatif du cas**

| Étape        | Commande clé                                    | Résultat                                   |
| ------------ | ----------------------------------------------- | ------------------------------------------ |
| Diagnostic   | `ovn-nbctl acl-list`, `ovn-trace`               | Règle `drop` globale détectée              |
| Correction   | `acl-del` + `acl-add` spécifiques               | Autorisation fine du trafic                |
| Vérification | `ping`, `curl`, `nc`                            | Connectivité rétablie, isolation respectée |
| Contrôle     | `ovn-sbctl lflow-list`, `ovn-appctl dump-flows` | Cohérence logique / physique               |

---

Souhaites-tu que je te donne **le Cas 3** maintenant (ex. : *NAT mal configuré — trafic sortant non traduit, perte d’accès externe*) avec la même structure détaillée ?
