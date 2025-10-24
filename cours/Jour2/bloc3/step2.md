Parfait 👌
Passons à la **mise en pratique directe** de la commande **`ovn-nbctl acl-add`**, qui est la base de la gestion de la sécurité réseau dans OVN.
On va le faire pas à pas avec ton lab Colima (avec `ovn-control`, `ovn-host1`, `ovn-host2`, `vm-app`, `vm-db`).

---

# 🧩 **Atelier : Application d’ACLs avec `ovn-nbctl acl-add`**

## 🎯 Objectif

* Ajouter des ACLs pour **autoriser ICMP** et **HTTP**,
* **bloquer tout le reste**,
* et **observer l’effet sur le trafic** entre `vm-app` et `vm-db`.

---

## ⚙️ 1️⃣ Vérifier la topologie actuelle

Sur le conteneur **`ovn-control`** :

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl show'
```

Tu devrais voir tes deux Logical Switch :

```
switch ls-app
switch ls-db
router lr-demo
```

Et les ports :

```
port vm-app
port vm-db
```

---

## 🔒 2️⃣ Supprimer les ACLs existantes

Toujours sur `ovn-control` :

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-del ls-app;
ovn-nbctl acl-del ls-db;
'
```

Cela remet les deux Logical Switch à un état neutre (tout autorisé).

---

## 🚀 3️⃣ Tester la connectivité de base

Sur `ovn-host1` :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 10.0.20.20 | head -n 1'
```

✅ Le ping et le curl doivent **répondre** → pas encore d’ACLs appliquées.

---

## 🧱 4️⃣ Ajouter des ACLs avec `ovn-nbctl acl-add`

### A. **Autoriser ICMP (ping)**

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-add ls-app to-lport 1001 "ip4 && icmp4" allow-related;
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && icmp4" allow-related;
'
```

### B. **Autoriser HTTP (port 80)**

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-add ls-db to-lport 1002 "ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20" allow-related;
'
```

### C. **Bloquer tout le reste**

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-add ls-app to-lport 0 "ip4" drop;
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop;
'
```

---

## 🧠 5️⃣ Vérifier les ACLs appliquées

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-app'
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-db'
```

Tu devrais voir :

```
ls-app: to-lport priority=1001, match=(ip4 && icmp4), action=allow-related
ls-app: to-lport priority=0, match=(ip4), action=drop
ls-db: to-lport priority=1002, match=(ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20), action=allow-related
ls-db: to-lport priority=1001, match=(ip4 && icmp4), action=allow-related
ls-db: to-lport priority=0, match=(ip4), action=drop
```

---

## 🧪 6️⃣ Test du comportement réseau

### A. **Ping (autorisés)**

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

✅ Réponses ICMP OK (action `allow-related` appliquée).

---

### B. **HTTP (autorisé)**

Lance le serveur HTTP dans `vm-db` :

```bash
docker exec -it ovn-host2 bash -lc 'ip netns exec vm-db python3 -m http.server 80 --directory /tmp/www >/tmp/http.log 2>&1 &'
```

Teste depuis `vm-app` :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 10.0.20.20 | head -n 1'
```

✅ Réponse HTTP :

```
<h1>Bienvenue sur vm-db (OVN)</h1>
```

---

### C. **Autres ports (bloqués)**

Teste un port non autorisé (ex. 8080) :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 10.0.20.20:8080 || echo "HTTP 8080 bloqué (OK)"'
```

🚫 Résultat attendu :

```
HTTP 8080 bloqué (OK)
```

---

## 🔬 7️⃣ Vérification côté OpenFlow

Sur `ovn-host2` :

```bash
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | grep tcp_dst=80'
```

Tu verras une règle OpenFlow générée automatiquement :

```
priority=1002,tcp,tp_dst=80 actions=resubmit(,32)
```

➡️ Cela correspond à ton ACL “allow HTTP”.

---

## 🧹 8️⃣ Nettoyage

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-del ls-app;
ovn-nbctl acl-del ls-db;
'
```

---

## 🧭 9️⃣ Résumé de ce que tu viens d’appliquer

| Étape                                                                                                    | Commande                       | Effet |
| -------------------------------------------------------------------------------------------------------- | ------------------------------ | ----- |
| `ovn-nbctl acl-add ls-app to-lport 1001 "ip4 && icmp4" allow-related`                                    | Autorise ICMP vers ls-app      |       |
| `ovn-nbctl acl-add ls-db to-lport 1002 "ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20" allow-related` | Autorise HTTP vers ls-db       |       |
| `ovn-nbctl acl-add ls-app to-lport 0 "ip4" drop`                                                         | Bloque tout autre trafic       |       |
| `ovn-nbctl acl-list <LS>`                                                                                | Vérifie les ACLs installées    |       |
| `ovs-ofctl dump-flows br-int`                                                                            | Vérifie la traduction OpenFlow |       |

---

Souhaites-tu que je te fasse maintenant un **atelier automatisé `acl-demo.sh`** (qui crée toutes ces ACLs, teste ping/curl, puis nettoie) pour ton lab Colima ?
