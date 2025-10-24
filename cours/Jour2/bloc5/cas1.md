Parfait 👌
On entre ici dans la **section “Études de cas concrets”**, où chaque cas illustre un scénario réel de panne dans un environnement OVN.
Voici le premier cas : **perte de connectivité inter-VM due à un Logical Router (LR) manquant** — un grand classique du troubleshooting réseau SDN.

---

# 🧩 **Cas 1 : Perte de connectivité inter-VM (Logical Router manquant)**

## 🎯 Objectif

Diagnostiquer et corriger une **perte de connectivité entre deux VMs situées sur deux Logical Switch distincts**, causée par l’absence (ou la suppression) du **Logical Router**.

---

## 🧱 1️⃣ **Contexte du lab**

| Élément           | Nom                                                | Description                             |
| ----------------- | -------------------------------------------------- | --------------------------------------- |
| Logical Switch #1 | `ls-app`                                           | Contient la VM `vm-app` (10.0.10.10/24) |
| Logical Switch #2 | `ls-db`                                            | Contient la VM `vm-db` (10.0.20.20/24)  |
| Logical Router    | ❌ **Absent**                                       | Devrait relier les deux LS              |
| Outil principal   | `ovn-trace`, `ovn-sbctl`, `ovn-nbctl`, `ovs-ofctl` |                                         |

💡 Dans OVN, **chaque Logical Switch est un domaine de broadcast L2**.
Sans un **Logical Router**, il **n’existe aucune communication L3** (routage) entre ces domaines.

---

## 🚨 2️⃣ **Symptômes**

### Test depuis `vm-app` :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

➡️ Résultat :

```
connect: Network is unreachable
```

### Vérification IP :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ip a'
```

La VM est bien configurée, mais **ne voit pas l’autre sous-réseau (10.0.20.0/24)**.

---

## 🔍 3️⃣ **Diagnostic étape par étape**

### **Étape 1 – Vérifier la topologie logique**

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl show'
```

Résultat :

```
switch ls-app
    port vm-app
switch ls-db
    port vm-db
# Pas de router défini
```

➡️ Il **manque le Logical Router** (habituellement `lr-demo`)
→ **Aucune liaison inter-switch**.

---

### **Étape 2 – Vérifier les règles logiques dans la SBDB**

```bash
docker exec -it ovn-control bash -lc 'ovn-sbctl lflow-list | grep router'
```

➡️ Aucune règle liée au routage (`lr_in_*` ou `lr_out_*`).

---

### **Étape 3 – Simulation de flux**

```bash
docker exec -it ovn-control bash -lc \
'ovn-trace ls-app "inport==\"vm-app\" && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20 && icmp4"'
```

Sortie :

```
ingress(dp="ls-app", inport="vm-app")
    no matching logical flow, drop
```

➡️ OVN **n’a aucune règle de routage** → le paquet est **drop** dès l’entrée.

---

## 🧩 4️⃣ **Résolution**

### **Étape 1 – Créer le Logical Router**

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl lr-add lr-demo'
```

### **Étape 2 – Connecter les deux Logical Switch**

#### Ajouter des ports routeur/switch :

```bash
# Vers ls-app
docker exec -it ovn-control bash -lc \
'ovn-nbctl lrp-add lr-demo lr-app 00:aa:00:10:10:01 10.0.10.1/24;
 ovn-nbctl lsp-add ls-app ls-app-router;
 ovn-nbctl lsp-set-type ls-app-router router;
 ovn-nbctl lsp-set-addresses ls-app-router router;
 ovn-nbctl lsp-set-options ls-app-router router-port=lr-app;'

# Vers ls-db
docker exec -it ovn-control bash -lc \
'ovn-nbctl lrp-add lr-demo lr-db 00:aa:00:20:20:01 10.0.20.1/24;
 ovn-nbctl lsp-add ls-db ls-db-router;
 ovn-nbctl lsp-set-type ls-db-router router;
 ovn-nbctl lsp-set-addresses ls-db-router router;
 ovn-nbctl lsp-set-options ls-db-router router-port=lr-db;'
```

### **Étape 3 – Ajouter la route par défaut**

```bash
docker exec -it ovn-control bash -lc \
'ovn-nbctl lr-route-add lr-demo 0.0.0.0/0 10.0.10.1'
```

---

## 🧪 5️⃣ **Vérification post-correction**

### **Test de connectivité**

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

✅ Résultat attendu :

```
64 bytes from 10.0.20.20: icmp_seq=1 ttl=64 time=0.3 ms
```

### **Traceroute logique**

```bash
docker exec -it ovn-control bash -lc \
'ovn-trace ls-app "inport==\"vm-app\" && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20 && icmp4"'
```

Sortie (résumée) :

```
ingress(dp="ls-app") -> lr-demo -> egress(dp="ls-db")
    action: allow (routed via lr-demo)
```

---

## 🧾 6️⃣ **Logs et vérifications complémentaires**

* Vérifie la mise à jour de la SBDB :

  ```bash
  docker exec -it ovn-control bash -lc 'ovn-sbctl show'
  ```

  → tu dois voir les ports `lr-app` et `lr-db`.

* Contrôle des logs :

  ```bash
  docker exec -it ovn-control bash -lc 'journalctl -u ovn-northd -n 10'
  ```

---

## 🧭 **Récapitulatif du cas**

| Étape              | Commande clé                        | Diagnostic                   |
| ------------------ | ----------------------------------- | ---------------------------- |
| Vérification NB/SB | `ovn-nbctl show` / `ovn-sbctl show` | LR manquant                  |
| Simulation         | `ovn-trace`                         | Paquet drop faute de routage |
| Correction         | `lr-add`, `lrp-add`, `lsp-add`      | Ajout du Logical Router      |
| Vérification       | `ping`, `ovn-trace`                 | Connexion rétablie           |

---

Souhaites-tu que je te donne **le Cas 2** dans la même logique (ex. : “ACL trop restrictive — deny all sur un switch logique”) avec toutes les étapes et commandes de correction ?
