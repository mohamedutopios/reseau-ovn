Excellent 👌
Voici le **Cas 3 : NAT SNAT non fonctionnel (erreur de mapping)** — un scénario typique où les VMs internes peuvent communiquer entre elles, mais **pas sortir vers l’extérieur** à cause d’un **NAT mal configuré** (souvent une erreur sur les adresses IP logiques ou externes).

---

# 🧩 **Cas 3 : NAT SNAT non fonctionnel (erreur de mapping)**

## 🎯 Objectif

Diagnostiquer et corriger un **problème de NAT sortant (SNAT)** empêchant les VMs internes d’accéder à l’extérieur du réseau OVN (ex : Internet simulé via `br-ex`).

---

## 🧱 1️⃣ **Contexte du lab**

| Élément          | Nom                                  | Description                                           |
| ---------------- | ------------------------------------ | ----------------------------------------------------- |
| Logical Switch   | `ls-app`                             | Contient `vm-app` (10.0.10.10/24)                     |
| Logical Router   | `lr-demo`                            | Connecte le switch interne et la sortie externe       |
| Bridge externe   | `br-ex`                              | Connecté à un réseau “public” (ex : 192.168.100.0/24) |
| NAT configuré    | ❌ Mal configuré                      | Mauvais mapping `logical_ip` / `external_ip`          |
| Objectif du flux | VM (10.0.10.10) → Internet (8.8.8.8) |                                                       |

💡 En OVN, le NAT **SNAT** se configure **sur le Logical Router** et permet la **translation des IPs internes (privées)** vers une **adresse publique (externe)** rattachée à `br-ex`.

---

## 🚨 2️⃣ **Symptômes observés**

Depuis `vm-app` :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 8.8.8.8'
```

Résultat :

```
connect: Network is unreachable
```

Ou, parfois :

```
ping: sendmsg: Operation not permitted
```

Mais le ping interne fonctionne :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

✅ OK → la connectivité L3 interne fonctionne.

➡️ **Problème spécifique au trafic sortant NAT.**

---

## 🔍 3️⃣ **Diagnostic pas à pas**

### **Étape 1 – Vérifier la configuration NAT**

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl list NAT'
```

Sortie fautive :

```
_uuid : aabbccdd
type : snat
logical_ip : "10.0.10.10/24"
external_ip : "10.0.10.1"
```

➡️ ❌ Mauvais mapping :
L’adresse externe (`external_ip`) pointe sur **une IP interne** → le NAT ne peut pas s’appliquer.

---

### **Étape 2 – Vérifier le port de sortie du routeur**

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl show lr-demo'
```

Sortie :

```
router lr-demo
    port lr-external
        mac: "00:aa:00:aa:00:01"
        networks: ["192.168.100.1/24"]
```

➡️ Le port externe (`lr-external`) est bien en **192.168.100.1/24**, c’est cette IP qui doit servir de `external_ip` pour le NAT.

---

### **Étape 3 – Vérifier la passerelle par défaut**

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl lr-route-list lr-demo'
```

Tu dois voir :

```
0.0.0.0/0 via 192.168.100.254
```

➡️ Si la route par défaut manque ou est incorrecte, le trafic ne sortira jamais du réseau OVN.

---

### **Étape 4 – Tracer le flux**

```bash
docker exec -it ovn-control bash -lc \
'ovn-trace ls-app "inport==\"vm-app\" && ip4.src==10.0.10.10 && ip4.dst==8.8.8.8 && icmp4"'
```

Sortie :

```
ingress(dp="ls-app", inport="vm-app")
  -> lr-demo
  lr_in_ip_routing: no match for 8.8.8.8
  lr_in_nat: no NAT rule for logical_ip 10.0.10.10
  action: drop
```

➡️ L’absence de correspondance NAT confirme l’erreur de configuration du mapping.

---

## 🧩 4️⃣ **Correction**

### **Étape 1 – Supprimer la règle erronée**

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl destroy NAT aabbccdd'
```

### **Étape 2 – Créer la bonne règle SNAT**

```bash
docker exec -it ovn-control bash -lc \
'ovn-nbctl lr-nat-add lr-demo snat 192.168.100.1 10.0.10.0/24'
```

➡️ `192.168.100.1` = IP publique du routeur (sortie `br-ex`)
➡️ `10.0.10.0/24` = réseau interne à traduire.

---

## 🧪 5️⃣ **Vérification**

### **Revoir la table NAT**

```bash
docker exec -it ovn-control bash -lc 'ovn-nbctl list NAT'
```

Sortie corrigée :

```
_uuid : eedd1122
type : snat
logical_ip : "10.0.10.0/24"
external_ip : "192.168.100.1"
```

### **Tracer de nouveau le flux**

```bash
docker exec -it ovn-control bash -lc \
'ovn-trace ls-app "inport==\"vm-app\" && ip4.src==10.0.10.10 && ip4.dst==8.8.8.8 && icmp4"'
```

Sortie :

```
lr_in_nat:
  match (ip4.src==10.0.10.10)
  action (ip4.src=192.168.100.1)
  output: NAT applied successfully
```

✅ Le NAT fonctionne maintenant correctement.

---

### **Test de connectivité**

> (simulateur externe via br-ex)

Tu peux tester une connectivité de type “Internet” en créant un namespace externe sur `br-ex` :

```bash
ip netns add ext
ip link add veth-ext type veth peer name veth-br
ip link set veth-br master br-ex
ip netns exec ext ip addr add 192.168.100.254/24 dev veth-ext
ip netns exec ext ip link set veth-ext up
ip netns exec ext ping -c 2 192.168.100.1
```

Puis depuis `vm-app` :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 8.8.8.8'
```

✅ Le trafic sortant passe (SNAT actif).

---

## 🔍 6️⃣ **Analyse complémentaire**

### a. Vérifie la traduction dans la SBDB

```bash
ovn-sbctl list Datapath_Binding | grep 192.168.100.1
```

### b. Vérifie les flux OpenFlow générés

```bash
docker exec -it ovn-host1 bash -lc 'ovn-appctl -t ovn-controller ofctrl/dump-flows | grep 192.168.100.1'
```

### c. Logs OVN pour NAT

```bash
docker exec -it ovn-host1 bash -lc 'journalctl -u ovn-controller | grep NAT'
```

---

## 🧭 **Récapitulatif du cas**

| Étape            | Diagnostic            | Action         | Commande clé                                                   |
| ---------------- | --------------------- | -------------- | -------------------------------------------------------------- |
| 1️⃣ Vérif NAT    | Mauvais `external_ip` | Supprimer      | `ovn-nbctl destroy NAT`                                        |
| 2️⃣ Corriger NAT | SNAT avec IP publique | Créer règle    | `ovn-nbctl lr-nat-add lr-demo snat 192.168.100.1 10.0.10.0/24` |
| 3️⃣ Vérifier     | Table NAT et trace    | `ovn-trace`    |                                                                |
| 4️⃣ Confirmer    | Test ping externe     | `ping 8.8.8.8` |                                                                |

---

Souhaites-tu que je te donne **le Cas 4** dans la continuité — par exemple :
➡️ **DNAT mal configuré (service HTTP inaccessible depuis l’extérieur)** avec le même niveau de détails et les commandes concrètes pour ton lab Colima ?
