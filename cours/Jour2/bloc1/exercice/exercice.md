super 👍 voici un **lab clé-en-main sur Colima + Docker** pour :

1. **Analyser** les règles OpenFlow de `br-int` et les **corréler** aux objets logiques OVN (LS/LR/ACL).
2. **Supprimer une règle** et **observer la perte de connectivité**, puis **restaurer**.

Tu peux soit lancer les commandes à la main, soit créer les petits scripts ci-dessous (copier/coller).
Le lab s’appuie sur ce que tu as déjà (Atelier 1 + Atelier 2). Si besoin, je peux re-donner l’intégral, mais on part du principe que tes 3 conteneurs tournent :

* `ovn-control` (NB/SB + northd)
* `ovn-host1` (vm-app namespace)
* `ovn-host2` (vm-db namespace)

---

# 🧩 Partie A — Corrélation Logical Flows ↔ OpenFlow

## 1) Préparer un trafic de référence (HTTP + ping)

Démarre un mini serveur HTTP dans `vm-db` et teste depuis `vm-app` (si tu as déjà fait “Atelier 2 bis”, tu peux sauter).

```bash
# Lancer serveur HTTP dans vm-db (host2)
docker exec -it ovn-host2 bash -lc '
ip netns exec vm-db bash -lc "
  mkdir -p /tmp/www
  echo \"<h1>vm-db OK</h1>\" > /tmp/www/index.html
  nohup python3 -m http.server 80 --directory /tmp/www >/tmp/http.log 2>&1 &
  sleep 1
"
'
# Tester depuis vm-app (host1)
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s 10.0.20.20 | head -n 1'
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

Attendu : le HTML s’affiche et le ping passe.

## 2) Observer la topologie logique & logical flows

Sur le **control** :

```bash
# Objets logiques (LS/LR/Ports/ACL/NAT)
docker exec -it ovn-control bash -lc 'ovn-nbctl show'
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-db'
docker exec -it ovn-control bash -lc 'ovn-nbctl list NAT'

# Logical flows (Southbound) – on filtre HTTP/80 pour l’exemple
docker exec -it ovn-control bash -lc 'ovn-sbctl lflow-list | grep -i "tcp.*80" -n'
```

👉 Ici tu vois la **politique logique** (ex. ACL “allow tcp/80”) compilée en **logical flows**.

## 3) Voir les règles OpenFlow (physiques) sur les hosts

Sur **host1** (source) et **host2** (destination), inspecte `br-int` :

```bash
# Vue OpenFlow "brute"
docker exec -it ovn-host1 bash -lc 'ovs-ofctl dump-flows br-int | head -40'
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | head -40'

# Cibler TCP/80 pour corrélation
docker exec -it ovn-host1 bash -lc 'ovs-ofctl dump-flows br-int | grep -i "tcp.*tp_dst=80\|tcp_dst=80"'
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | grep -i "tcp.*tp_dst=80\|tcp_dst=80"'

# Vue enrichie corrélée OVN (recommandé)
docker exec -it ovn-host1 bash -lc 'ovn-appctl -t ovn-controller ofctrl/dump-flows br-int | grep -i "tcp.*80" -n | head -20'
docker exec -it ovn-host2 bash -lc 'ovn-appctl -t ovn-controller ofctrl/dump-flows br-int | grep -i "tcp.*80" -n | head -20'
```

Tu vas repérer une (ou plusieurs) règle(s) avec :

* une **priority** haute (souvent ≥1000) liée à l’ACL,
* un **match** sur `tcp,tcp_dst=80`,
* des **actions** du type `resubmit(...)` / `ct(...,nat(...))` / `output:` selon l’étape du pipeline.

---

# 🧨 Partie B — Supprimer une règle et observer la panne

Tu as **deux façons** (choisis l’une ou fais les deux) :

* **B1. Méthode logique (recommandée)** : on retire l’**ACL allow** au niveau OVN → OVN recompile → OpenFlow s’aligne → panne propre.
* **B2. Méthode OpenFlow (avancée)** : on **stoppe ovn-controller** (pour éviter la repousse), on supprime la **règle OpenFlow** ciblée à la main, on observe la panne, puis on restaure.

---

## 🔹 B1 — Supprimer la règle côté logique (ACL)

### 1) Retirer l’ACL HTTP sur ls-db

Sur le **control** :

```bash
# Liste les ACL pour trouver l’allow HTTP
docker exec -it ovn-control bash -lc 'ovn-nbctl acl-list ls-db'

# Supprime l’ACL HTTP (exemple générique : drop tout + ré-allow ping uniquement)
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-del ls-db; \
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && icmp4" allow-related; \
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop
'
```

### 2) Constater la panne HTTP

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 -o /dev/null -w "%{http_code}\n" 10.0.20.20 || echo "KO"'
```

Attendu : **échec** (timeout / code 000), tandis que le **ping** reste OK :

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
```

### 3) Vérifier la nouvelle traduction OpenFlow

```bash
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | grep -i "tcp.*tp_dst=80\|tcp_dst=80" || echo "Plus de règle HTTP (normal)"'
```

### 4) **Restaurer** l’ACL HTTP

```bash
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-del ls-db; \
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && icmp4" allow-related; \
ovn-nbctl acl-add ls-db to-lport 1002 "ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20" allow-related; \
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop
'
# Test
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s 10.0.20.20 | head -n 1'
```

---

## 🔹 B2 — Supprimer directement une règle OpenFlow (avancé)

> ⚠️ Par nature, **ovn-controller régénère** les règles à chaque instant.
> Pour que la suppression **tienne**, on **stoppe temporairement** le contrôleur sur l’hôte ciblé, on supprime la règle, on teste, puis on **redémarre**.

### 1) Stopper ovn-controller sur **ovn-host2** (où réside vm-db)

```bash
docker exec -it ovn-host2 bash -lc 'ovn-ctl stop_controller && echo "controller stopped"'
```

### 2) Identifier la règle à supprimer

```bash
# Cherche la règle HTTP dans br-int (host2)
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | grep -i "tcp.*tp_dst=80\|tcp_dst=80" -n'
```

Repère une ligne contenant `table=X, priority=Y, ... tcp_dst=80 ...`.

### 3) Supprimer la règle (strict)

**Exemple** (adapte `table` et `priority` si nécessaires) :

```bash
# Variante stricte avec filtre par table/proto/port
docker exec -it ovn-host2 bash -lc 'ovs-ofctl --strict del-flows br-int "table=16,tcp,tcp_dst=80"'
```

> Si besoin : ajoute `priority=1001` dans le filtre strict, selon ta ligne exacte.

### 4) Tester la panne (depuis vm-app)

```bash
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 -o /dev/null -w "%{http_code}\n" 10.0.20.20 || echo "KO"'
```

Attendu : **échec**.

### 5) Redémarrer le contrôleur pour restaurer automatiquement

```bash
docker exec -it ovn-host2 bash -lc 'ovn-ctl start_controller && echo "controller started"'
# La règle reviendra d'elle-même
docker exec -it ovn-host2 bash -lc 'sleep 2; ovs-ofctl dump-flows br-int | grep -i "tcp.*tp_dst=80\|tcp_dst=80" -n'
# Test OK
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s 10.0.20.20 | head -n 1'
```

---

# 🧰 (Optionnel) Scripts prêts à coller

Crée ces fichiers **dans ton Mac** (dans `ovn-colima-lab/scripts/`), rends-les exécutables `chmod +x` et lance-les.

### `of-exo-setup.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
echo "==> Start HTTP on vm-db & quick tests"
docker exec -it ovn-host2 bash -lc 'ip netns exec vm-db pkill -f "http.server" 2>/dev/null || true'
docker exec -it ovn-host2 bash -lc 'ip netns exec vm-db bash -lc "mkdir -p /tmp/www; echo \"<h1>vm-db OK</h1>\" > /tmp/www/index.html; nohup python3 -m http.server 80 --directory /tmp/www >/tmp/http.log 2>&1 & sleep 1"'
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s 10.0.20.20 | head -n 1'
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app ping -c 2 10.0.20.20'
echo "==> Correlation views"
docker exec -it ovn-control bash -lc 'echo "[NB]"; ovn-nbctl acl-list ls-db'
docker exec -it ovn-control bash -lc 'echo "[SB logical flows]"; ovn-sbctl lflow-list | grep -i "tcp.*80" -n || true'
docker exec -it ovn-host2 bash -lc 'echo "[OF low-level]"; ovs-ofctl dump-flows br-int | grep -i "tcp.*tp_dst=80\\|tcp_dst=80" -n || true'
docker exec -it ovn-host2 bash -lc 'echo "[OF enriched]"; ovn-appctl -t ovn-controller ofctrl/dump-flows br-int | grep -i "tcp.*80" -n | head -20 || true'
```

### `of-exo-break-logical.sh` (retire l’ACL HTTP)

```bash
#!/usr/bin/env bash
set -euo pipefail
echo "==> Remove HTTP allow ACL on ls-db"
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-del ls-db;
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && icmp4" allow-related;
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop
'
echo "==> Test should fail (curl)"
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 -o /dev/null -w "%{http_code}\n" 10.0.20.20 || echo "KO"'
```

### `of-exo-restore-logical.sh` (remet l’ACL HTTP)

```bash
#!/usr/bin/env bash
set -euo pipefail
echo "==> Restore HTTP allow ACL on ls-db"
docker exec -it ovn-control bash -lc '
ovn-nbctl acl-del ls-db;
ovn-nbctl acl-add ls-db to-lport 1001 "ip4 && icmp4" allow-related;
ovn-nbctl acl-add ls-db to-lport 1002 "ip4 && tcp && tcp.dst==80 && ip4.dst==10.0.20.20" allow-related;
ovn-nbctl acl-add ls-db to-lport 0 "ip4" drop
'
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s 10.0.20.20 | head -n 1'
```

### `of-exo-break-openflow.sh` (avancé : supprime la règle OF locale)

```bash
#!/usr/bin/env bash
set -euo pipefail
echo "==> Stop ovn-controller on host2"
docker exec -it ovn-host2 bash -lc 'ovn-ctl stop_controller'
echo "==> Delete OF rule matching tcp/80 (adjust table/priority if needed)"
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | grep -i "tcp.*tp_dst=80\\|tcp_dst=80" -n'
docker exec -it ovn-host2 bash -lc 'ovs-ofctl --strict del-flows br-int "table=16,tcp,tcp_dst=80" || true'
echo "==> Test should fail"
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s -m 3 -o /dev/null -w "%{http_code}\n" 10.0.20.20 || echo "KO"'
```

### `of-exo-restore-openflow.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
echo "==> Start ovn-controller on host2 (rules will reappear)"
docker exec -it ovn-host2 bash -lc 'ovn-ctl start_controller'
sleep 2
docker exec -it ovn-host2 bash -lc 'ovs-ofctl dump-flows br-int | grep -i "tcp.*tp_dst=80\\|tcp_dst=80" -n || true'
docker exec -it ovn-host1 bash -lc 'ip netns exec vm-app curl -s 10.0.20.20 | head -n 1'
```

---

# ✅ Ce que l’exo démontre

* La **chaîne de compilation** : **ACL (NB)** → **Logical Flows (SB)** → **OpenFlow (br-int)**.
* La **corrélation** entre une **politique logique** (allow TCP/80) et **les règles physiques** (match `tcp_dst=80`, actions `resubmit/output/ct`).
* La **panne contrôlée** :

  * soit en **retirant la règle logique** (OVN régénère un pipeline sans l’allow → drop),
  * soit en **retirant la règle OpenFlow** localement (avec le contrôleur stoppé) → échec immédiat.

Si tu veux, je peux te regrouper tout ça en **un seul script “exo-openflow.sh”** avec menu interactif (setup / break-logical / break-openflow / restore).
