Excellent 👌
Voici le **TP final sur les ACLs** — où tu vas **bloquer ICMP**, **autoriser SSH uniquement**, et **refuser tout le reste** dans ton lab OVN avec `ovn-nbctl`.

---

# 🧩 **Atelier : Tests d’ACL – ICMP bloqué, SSH autorisé, tout le reste refusé**

## 🎯 Objectif

* Bloquer les **pings (ICMP)**.
* N’autoriser que le **trafic SSH (TCP/22)**.
* Bloquer tout le reste.
* Vérifier le comportement depuis `vm-app` vers `vm-db`.

---

## ⚙️ 1️⃣ Préparation

Supprime toutes les ACLs existantes :

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-del ls-app;
ovn-nbctl acl-del ls-db;
'
```

Vérifie qu’il n’y en a plus :

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-db'
```

---

## 🧱 2️⃣ Définir les nouvelles ACLs

### A. **Bloquer ICMP**

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-add ls-db to-lport 2000 "ip4 && icmp4 && ip4.dst==10.0.20.20" drop
'
```

### B. **Autoriser SSH uniquement**

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && tcp && tcp.dst==22 && ip4.dst==10.0.20.20" allow-related
'
```

### C. **Refuser tout le reste**

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop
'
```

Vérifie :

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-db'
```

Tu dois voir :

```
to-lport priority=2000, match=(ip4 && icmp4 && ip4.dst==10.0.20.20), action=drop
to-lport priority=1001, match=(ip4 && tcp && tcp.dst==22 && ip4.dst==10.0.20.20), action=allow-related
to-lport priority=0, match=(ip4), action=drop
```

---

## 🧪 3️⃣ Tests

### 🔹 Test 1 – Ping (ICMP)

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20 || echo "Ping bloqué (OK)"'
```

✅ Résultat attendu : **Ping bloqué (OK)**

---

### 🔹 Test 2 – SSH (autorisé)

Démarre un faux serveur SSH dans `vm-db` :

```bash
docker exec -it ovn-host2 bash -lc 'ip netns exec vm-db python3 -m http.server 22 >/tmp/ssh-sim.log 2>&1 &'
```

Teste depuis `vm-app` :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app nc -zv 10.0.20.20 22'
```

✅ Résultat attendu :

```
Connection to 10.0.20.20 22 port [tcp/ssh] succeeded!
```

---

### 🔹 Test 3 – HTTP (bloqué)

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app nc -zv 10.0.20.20 80 || echo "HTTP bloqué (OK)"'
```

🚫 Résultat attendu :

```
nc: connect to 10.0.20.20 port 80 (tcp) failed: Connection refused
HTTP bloqué (OK)
```

---

## 🔬 4️⃣ Vérification OpenFlow

Sur `ovn-host2` :

```bash
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | grep tcp_dst=22'
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | grep icmp'
```

Tu verras :

* une règle **allow** sur TCP/22,
* et une règle **drop** sur ICMP.

---

## 🧹 5️⃣ Nettoyage

Quand tu as fini :

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-del ls-db;
ovn-nbctl acl-del ls-app;
'
```

---

## 🧭 **Récapitulatif**

| Objectif              | Commande                                                                          | Résultat               |
| --------------------- | --------------------------------------------------------------------------------- | ---------------------- |
| Bloquer ICMP          | `ovn-nbctl acl-add ls-db to-lport 2000 "ip4 && icmp4" drop`                       | Ping bloqué            |
| Autoriser SSH         | `ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && tcp && tcp.dst==22" allow-related` | SSH OK                 |
| Refuser tout le reste | `ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop`                                   | HTTP et autres refusés |

---

Souhaites-tu que je te fasse un **script `acl-ssh-only.sh`** (automatique : création, tests, suppression) que tu peux lancer dans ton lab Colima ?
