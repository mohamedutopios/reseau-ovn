parfait 👌
Voici l’**Atelier 3 – Analyse des flux**, conçu pour ton lab Colima (containers `ovn-control`, `ovn-host1`, `ovn-host2`). On y pratique **`ovn-trace`** pour simuler/diagnostiquer des flux et **`ovn-appctl`** pour inspecter l’état local de `ovn-controller`.

---

# 🧩 Atelier 3 — Analyse des flux

## 🎯 Objectifs

* Simuler des flux ICMP/TCP avec **`ovn-trace`** et lire la décision logique (**allow/deny**).
* Reproduire 3 pannes typiques : **ACL trop restrictive**, **SNAT manquant**, **DNAT manquant**.
* Utiliser **`ovn-appctl`** côté nœud pour comprendre ce qu’applique réellement `ovn-controller`.

> Prérequis : Atelier 2 opérationnel (réseau `ls-app ↔ lr-demo ↔ ls-db`, VMs simulées `vm-app` & `vm-db`, ACL ping & TCP/80, SNAT & FIP existants).

---

## 1) Rappels rapides — positions et noms utiles

* **Control** : `docker exec -it ovn-control bash` (NB/SB DBs, ovn-northd)
* **Host1** : `docker exec -it ovn-host1 bash` (namespace `vm-app`)
* **Host2** : `docker exec -it ovn-host2 bash` (namespace `vm-db`)
* LS/LR/Ports (par défaut Atelier 2) :

  * `ls-app` (10.0.10.0/24) — port VM : `vm-app`
  * `ls-db`  (10.0.20.0/24) — port VM : `vm-db`
  * Routeur : `lr-demo` — ports `lrp-demo-app`, `lrp-demo-db`

---

## 2) ovn-trace : fondamentaux

> À exécuter **sur `ovn-control`** (où sont présents `ovn-nbctl` et `ovn-trace`).

### A. Ping **autorisé** (ICMP) : `vm-app → vm-db`

```bash
ovn-trace ls-app \
  'inport=="vm-app" && ip4 && icmp4 && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20'
```

**Attendu (extrait)** :

```
ingress(dp="ls-app", inport="vm-app"): output to "lrp-demo-app"
egress(dp="lr-demo", outport="lrp-demo-db"): output to "ls-db"
ingress(dp="ls-db", inport="lrp-demo-db"): output to "vm-db"
```

→ Le paquet traverse **LS → LR → LS** ; la décision est **allow**.

### B. HTTP **autorisé** (TCP/80) : `vm-app → vm-db`

```bash
ovn-trace ls-app \
  'inport=="vm-app" && ip4 && tcp && ip4.dst==10.0.20.20 && tcp.dst==80'
```

**Attendu** : même chemin, **allow-related** grâce à l’ACL TCP/80 sur `ls-db`.

### C. HTTP **refusé** (TCP/8080) : `vm-app → vm-db`

```bash
ovn-trace ls-app \
  'inport=="vm-app" && ip4 && tcp && ip4.dst==10.0.20.20 && tcp.dst==8080'
```

**Attendu** : **drop** sur `ls-db` (règle `priority=0 drop`).

---

## 3) Scénarios d’échec guidés (créer → observer → corriger)

### 🔴 Cas 1 — ACL trop restrictive (deny all)

**Symptôme :** même le ping est bloqué vers `vm-db`.

1. **Provoquer la panne** (sur `ovn-control`) :

```bash
# On efface l'allow ICMP et on garde le deny 0
ovn-nbctl acl-del ls-db
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop
```

2. **Observer avec `ovn-trace`** :

```bash
ovn-trace ls-app \
  'inport=="vm-app" && ip4 && icmp4 && ip4.dst==10.0.20.20'
```

**Attendu** : une étape **drop** sur `ls-db`.

3. **Valider côté dataplane (optionnel)** :

```bash
docker exec -it ovn-host1 bash -lc "ip netns exec vm-app ping -c 2 10.0.20.20 || echo 'ping KO (attendu)'"
```

4. **Corriger** (restaurer l’allow ICMP + HTTP) :

```bash
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && icmp4" allow-related
ovn-nbctl acl-add ls-db to-lport 1002 "ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20" allow-related
```

→ Refaire le `ovn-trace` : le flux repasse à **allow**.

---

### 🔴 Cas 2 — Trafic **sortant** sans SNAT

**But :** montrer qu’un flux vers Internet ne sort pas sans règle SNAT.

1. **Retirer SNAT** :

```bash
for id in $(ovn-nbctl --bare --columns=_uuid list NAT | xargs -n1); do
  on=$(ovn-nbctl get NAT $id type)
  [ "$on" = "snat" ] && ovn-nbctl destroy NAT $id || true
done
```

2. **Tracer un ICMP sortant** (vers 1.1.1.1) :

```bash
ovn-trace ls-app \
  'inport=="vm-app" && ip4 && icmp4 && ip4.dst==1.1.1.1'
```

**Attendu** : pas d’étape SNAT dans la trace → flux ne sera pas NATé.

3. **(Optionnel) tester réellement** :

```bash
docker exec -it ovn-host1 bash -lc "ip netns exec vm-app ping -c 2 1.1.1.1 || echo 'echec (attendu sans SNAT)'"
```

4. **Corriger (remettre SNAT)** :

```bash
ovn-nbctl lr-nat-add lr-demo snat 203.0.113.10 10.0.10.0/24
ovn-nbctl lr-nat-add lr-demo snat 203.0.113.10 10.0.20.0/24
```

→ Refaire `ovn-trace` : une étape **SNAT** apparaît côté `lr-demo`.

---

### 🔴 Cas 3 — **DNAT/Floating IP** manquant

**But :** démontrer qu’une FIP doit exister pour joindre `vm-db` via IP publique.

1. **Supprimer la FIP** :

```bash
for id in $(ovn-nbctl --bare --columns=_uuid list NAT | xargs -n1); do
  t=$(ovn-nbctl get NAT $id type | tr -d '\"')
  if [ "$t" = "dnat_and_snat" ]; then ovn-nbctl destroy NAT $id; fi
done
```

2. **Tracer un flux vers FIP (203.0.113.50 → vm-db)** :

```bash
ovn-trace ls-app \
  'inport=="vm-app" && ip4 && tcp && ip4.dst==203.0.113.50 && tcp.dst==80'
```

**Attendu** : pas de DNAT → flux non redirigé sur `10.0.20.20`.

3. **Corriger (remettre la FIP)** :

```bash
ovn-nbctl lr-nat-add lr-demo dnat_and_snat 203.0.113.50 10.0.20.20
```

→ `ovn-trace` montre la **traduction DNAT** puis l’aboutissement vers `vm-db`.

---

## 4) Introduction à `ovn-appctl` (inspection locale sur un host)

> Exécuter sur **`ovn-host1`** (ou `ovn-host2`) : `docker exec -it ovn-host1 bash`

### A. État de connexion du contrôleur

```bash
ovn-appctl -t ovn-controller version
ovn-appctl -t ovn-controller connection-status
```

**Attendu** : `connected` et version d’`ovn-controller`.

### B. Flots OpenFlow vus par le contrôleur (br-int)

```bash
ovn-appctl -t ovn-controller ofctrl/dump-flows br-int | head -50
```

→ Règles générées (priorités, matches, actions). Utile pour corréler OVN logique → OpenFlow physique.

### C. Cache de flux logiques / infos de debug

```bash
ovn-appctl -t ovn-controller lflow-cache/show | head -50
ovn-appctl -t ovn-controller list-dp-flows | head -50
```

### D. (Complément OVS) Vérifier les ports et le datapath

```bash
ovs-vsctl show
ovs-ofctl dump-ports br-int | head
```

> **Astuce de corrélation** :
>
> * **`ovn-sbctl lflow-list`** (sur `ovn-control`) montre les **Logical Flows** (SB DB).
> * **`ovn-appctl ofctrl/dump-flows br-int`** (sur host) montre l’OpenFlow **effectivement poussé**.
> * **`ovn-trace`** explique le **chemin logique** qu’un paquet empruntera.

---

## 5) Check-list d’analyse rapide

* [ ] `connection-status` = `connected` sur chaque host.
* [ ] `ovn-trace` reflète bien les **ACL** (allow/deny) et **NAT** (SNAT/DNAT).
* [ ] Les **Logical Flows** (SB) existent : `ovn-sbctl lflow-list | head`.
* [ ] Les **OpenFlow** (br-int) correspondent : `ofctrl/dump-flows`.
* [ ] En cas d’échec : vérifier **priorités ACL**, **présence NAT** et **bindings** (`ovn-sbctl list Port_Binding`).

---

## 6) (Optionnel) Mini‐script “atelier3.sh”

Si tu veux tout enchaîner automatiquement, crée `scripts/atelier3.sh` :

```bash
#!/usr/bin/env bash
set -euo pipefail

# A) Traces OK
docker exec -it ovn-control bash -lc "ovn-trace ls-app 'inport==\"vm-app\" && ip4 && icmp4 && ip4.dst==10.0.20.20'"
docker exec -it ovn-control bash -lc "ovn-trace ls-app 'inport==\"vm-app\" && ip4 && tcp && ip4.dst==10.0.20.20 && tcp.dst==80'"

# B) Panne ACL + trace
docker exec -it ovn-control bash -lc "ovn-nbctl acl-del ls-db; ovn-nbctl acl-add ls-db to-lport 0 \"ip4\" drop"
docker exec -it ovn-control bash -lc "ovn-trace ls-app 'inport==\"vm-app\" && ip4 && icmp4 && ip4.dst==10.0.20.20'"
# Fix ACL
docker exec -it ovn-control bash -lc "ovn-nbctl acl-add ls-db to-lport 1001 \"ip4 && icmp4\" allow-related; ovn-nbctl acl-add ls-db to-lport 1002 \"ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20\" allow-related"

# C) Panne SNAT + trace
docker exec -it ovn-control bash -lc "for id in \$(ovn-nbctl --bare --columns=_uuid list NAT | xargs -n1); do t=\$(ovn-nbctl get NAT \$id type | tr -d '\"'); [ \"\$t\" = snat ] && ovn-nbctl destroy NAT \$id || true; done"
docker exec -it ovn-control bash -lc "ovn-trace ls-app 'inport==\"vm-app\" && ip4 && icmp4 && ip4.dst==1.1.1.1'"
# Fix SNAT
docker exec -it ovn-control bash -lc "ovn-nbctl lr-nat-add lr-demo snat 203.0.113.10 10.0.10.0/24; ovn-nbctl lr-nat-add lr-demo snat 203.0.113.10 10.0.20.0/24"

# D) Panne DNAT + trace
docker exec -it ovn-control bash -lc "for id in \$(ovn-nbctl --bare --columns=_uuid list NAT | xargs -n1); do t=\$(ovn-nbctl get NAT \$id type | tr -d '\"'); [ \"\$t\" = dnat_and_snat ] && ovn-nbctl destroy NAT \$id || true; done"
docker exec -it ovn-control bash -lc "ovn-trace ls-app 'inport==\"vm-app\" && ip4 && tcp && ip4.dst==203.0.113.50 && tcp.dst==80'"
# Fix DNAT
docker exec -it ovn-control bash -lc "ovn-nbctl lr-nat-add lr-demo dnat_and_snat 203.0.113.50 10.0.20.20"
echo "Atelier 3 terminé."
```

---

Besoin que je te prépare aussi un **“cheat-sheet” A4** des commandes d’analyse (ovn-trace, ovn-appctl, sbctl/nbctl) à donner aux stagiaires ?
