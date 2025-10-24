Excellent 👌
Voici le **Cas 4 : désynchronisation `ovn-controller` ↔ `Southbound DB`**, un incident typique des environnements OVN distribués où les nœuds compute (ou hyperviseurs) cessent d’appliquer les configurations réseau, bien que la Northbound DB soit correcte.

---

# 🧩 **Cas 4 : Désynchronisation ovn-controller ↔ Southbound DB**

## 🎯 Objectif

Diagnostiquer et résoudre une **perte de synchronisation entre les agents `ovn-controller` (sur les nœuds hôtes)** et la **Southbound Database (SBDB)** centrale.
Ce problème empêche les règles logiques d’être converties en règles OpenFlow locales, causant des pertes de connectivité sur certaines VMs.

---

## 🧱 1️⃣ **Contexte**

| Élément            | Rôle                                               | Comportement attendu                                |
| ------------------ | -------------------------------------------------- | --------------------------------------------------- |
| **ovn-northd**     | Traduit NB → SB                                    | Met à jour la SBDB                                  |
| **ovn-controller** | Lit la SBDB et applique les flows sur `br-int`     | Maintient les tunnels et règles locales             |
| **Southbound DB**  | Contient les Logical_Flows, Binding, Port_Bindings | Sert de point de vérité pour tous les compute nodes |

💡 En cas de désynchronisation, les **nœuds continuent d’exécuter d’anciennes configurations** :

* certaines VMs perdent la connectivité,
* les ACLs / NAT ne s’appliquent plus,
* et les tunnels GENEVE restent inactifs ou obsolètes.

---

## 🚨 2️⃣ **Symptômes typiques**

1. Les VMs restent accessibles localement, mais **pas entre hôtes différents** :

   ```bash
   vm-app (host1) ❌→ vm-db (host2)
   ```

2. `ovn-nbctl show` indique une topologie cohérente,
   mais `ovn-sbctl show` ne reflète pas les bons bindings :

   ```bash
   Chassis: ovn-host1 (OK)
   Chassis: ovn-host2 (absent ou outdated)
   ```

3. Les logs du contrôleur affichent :

   ```
   ovn-controller[501]: connection to southbound db lost, reconnecting...
   ovn-controller[501]: unable to update flow table: database out of sync
   ```

---

## 🔍 3️⃣ **Diagnostic pas à pas**

### **Étape 1 – Vérifier la santé du service `ovn-controller`**

Sur chaque hôte :

```bash
docker exec -it ovn-host1 bash -lc 'systemctl status ovn-controller || pgrep ovn-controller'
docker exec -it ovn-host2 bash -lc 'systemctl status ovn-controller || pgrep ovn-controller'
```

Si le service n’est pas actif :

```
ovn-controller dead (DB disconnected)
```

➡️ Le nœud ne reçoit plus les updates de la SBDB.

---

### **Étape 2 – Vérifier la connectivité vers la Southbound DB**

```bash
docker exec -it ovn-host1 bash -lc 'ovs-vsctl get Open_vSwitch . external_ids:ovn-remote'
```

Exemple attendu :

```
"tcp:172.18.0.2:6642"
```

➡️ L’adresse doit correspondre à celle du conteneur `ovn-control` (où tourne `ovsdb-server-sb`).

Teste la connexion :

```bash
docker exec -it ovn-host1 bash -lc 'nc -zv 172.18.0.2 6642'
```

✅ Résultat attendu : `Connected`
🚫 Si `Connection refused` → la SBDB n’est pas joignable.

---

### **Étape 3 – Vérifier les logs côté contrôleur**

```bash
docker exec -it ovn-host1 bash -lc 'journalctl -u ovn-controller -n 20'
```

Erreurs typiques :

```
failed to connect to tcp:172.18.0.2:6642 (Connection refused)
database contents out of sync with southbound db
```

---

### **Étape 4 – Vérifier la Southbound DB elle-même**

Sur `ovn-control` :

```bash
docker exec -it ovn-control bash -lc 'ovn-sbctl show'
```

* Si certains **chassis** sont manquants :

  ```
  Chassis "ovn-host2" not found
  ```

  → le contrôleur de cet hôte ne s’enregistre plus dans la DB.

* Si les **Port_Bindings** sont vides ou incohérents :

  ```bash
  docker exec -it ovn-control bash -lc 'ovn-sbctl list Port_Binding'
  ```

  → cela signifie que la traduction NB→SB n’est plus à jour (vérifier `ovn-northd`).

---

### **Étape 5 – Vérifier la cohérence globale OVN**

Sur chaque hôte :

```bash
docker exec -it ovn-host1 bash -lc 'ovn-appctl -t ovn-controller connection-status'
```

Sortie attendue :

```
connected
```

Sinon :

```
disconnected
```

---

## 🧩 4️⃣ **Résolution**

### ✅ Cas A – Reconnexion manuelle à la Southbound DB

Sur le nœud concerné :

```bash
docker exec -it ovn-host2 bash -lc \
'ovs-vsctl set Open_vSwitch . external_ids:ovn-remote="tcp:172.18.0.2:6642"'
```

Puis relance du contrôleur :

```bash
docker exec -it ovn-host2 bash -lc 'systemctl restart ovn-controller || pkill ovn-controller && ovn-controller &'
```

---

### ✅ Cas B – Redémarrer la Southbound DB (si corrompue)

Sur `ovn-control` :

```bash
docker exec -it ovn-control bash -lc 'systemctl restart ovn-central || pkill ovsdb-server && ovn-ctl restart_sb'
```

---

### ✅ Cas C – Forcer la resynchronisation

Sur tous les hôtes :

```bash
docker exec -it ovn-host1 bash -lc 'ovn-appctl -t ovn-controller recompute'
docker exec -it ovn-host2 bash -lc 'ovn-appctl -t ovn-controller recompute'
```

➡️ Force `ovn-controller` à relire toute la SBDB et à reprogrammer les flows.

---

## 🧪 5️⃣ **Vérification post-rétablissement**

### a. Vérifie les chassis enregistrés :

```bash
docker exec -it ovn-control bash -lc 'ovn-sbctl list Chassis | grep name'
```

Tu dois voir :

```
name : "ovn-host1"
name : "ovn-host2"
```

### b. Vérifie les flows locaux :

```bash
docker exec -it ovn-host1 bash -lc 'ovn-appctl -t ovn-controller ofctrl/dump-flows | head -n 5'
```

➡️ Les règles OpenFlow sont de nouveau présentes.

### c. Vérifie la connectivité VM ↔ VM :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

✅ Le flux est restauré.

---

## 📋 6️⃣ **Logs et audit**

### Sur le contrôleur :

```bash
journalctl -u ovn-controller --since "10 min ago"
```

Entrées attendues après correction :

```
Connected to southbound database
Successfully updated flow tables
```

### Sur le serveur central :

```bash
journalctl -u ovn-northd -n 20
```

Tu dois voir :

```
Processed 2 updates from northbound to southbound
```

---

## 🧭 **Récapitulatif du Cas**

| Étape               | Diagnostic                     | Commande clé              | Action                     |
| ------------------- | ------------------------------ | ------------------------- | -------------------------- |
| Vérif SBDB          | `ovn-sbctl show`               | Chassis manquant          | Vérifier connectivité      |
| Vérif contrôleur    | `journalctl -u ovn-controller` | Logs d’erreur             | Reconnecter ovn-controller |
| Reconnexion         | `ovs-vsctl set ovn-remote=...` | Lier à la SBDB            | Relancer service           |
| Synchronisation     | `ovn-appctl recompute`         | Forcer recalcul des flows | Confirmer via ping         |
| Vérification finale | `ovn-sbctl list Chassis`       | Chassis réinscrits        | OK                         |

---

Souhaites-tu que je t’ajoute **le Cas 5 : corruption des tables Logical_Flow (règles doublées ou manquantes)**, qui arrive souvent après une désynchronisation prolongée, avec procédure de réparation complète (reset partiel de la Southbound DB) ?
