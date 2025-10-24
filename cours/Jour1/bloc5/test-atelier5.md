Excellent 👌
Voici **l’Atelier 2 bis – Test HTTP et ACL TCP/80**, qui complète ton lab OVN en ajoutant un mini‐serveur web dans `vm-db` et un test `curl` depuis `vm-app`.
Il te permettra de **vérifier le bon fonctionnement des ACL HTTP et du routage logique OVN**.

---

# 🧩 **Atelier 2 bis – Test HTTP dans le lab OVN**

## 🎯 Objectifs

* Démarrer un **serveur HTTP** dans `vm-db` (namespace hébergé sur `ovn-host2`).
* Accéder à ce serveur depuis `vm-app` (namespace sur `ovn-host1`) via OVN.
* Vérifier que l’accès TCP/80 est **autorisé** par les ACL, et que le reste reste bloqué.
* Visualiser le flux HTTP dans `ovn-trace`.

---

## 📄 Script : `scripts/atelier2-bis-http.sh`

Crée ce fichier dans ton dossier `ovn-colima-lab/scripts/` :

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "==> Lancement d’un serveur HTTP dans vm-db (host2)"
docker exec -it ovn-host2 bash -lc '
set -e
# Démarre un mini serveur Python dans le namespace vm-db
ip netns exec vm-db bash -c "
  mkdir -p /tmp/www
  echo '<h1>Bienvenue sur vm-db (OVN)</h1>' > /tmp/www/index.html
  nohup python3 -m http.server 80 --directory /tmp/www >/tmp/http.log 2>&1 &
  sleep 1
  ss -ltnp | grep :80 || true
"
'

echo "==> Test HTTP depuis vm-app (host1)"
docker exec -it ovn-host1 bash -lc '
set -e
echo "--- Accès autorisé TCP/80 ---"
ip netns exec vm-app curl -s -o - 10.0.20.20 | head -n 3
echo
echo "--- Accès refusé sur TCP/8080 (doit être bloqué) ---"
ip netns exec vm-app timeout 3 bash -c "curl -s -o /dev/null -w \"%{http_code}\n\" 10.0.20.20:8080" || echo "Timeout (OK)"
'

echo "==> Analyse du flux HTTP avec ovn-trace"
docker exec -it ovn-control bash -lc '
ovn-trace ls-app "inport==\"vm-app\" && eth.src==fa:16:3e:10:10:10 && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20 && tcp && tcp.dst==80"
'
```

---

## ⚙️ Exécution

Une fois l’Atelier 2 chargé :

```bash
./scripts/atelier2-bis-http.sh
```

---

## 🧠 Résultats attendus

1. **Dans la console du host2** :
   Le serveur HTTP Python tourne dans le namespace `vm-db`.

   ```
   python3 -m http.server 80 --directory /tmp/www
   ```

   Tu peux vérifier :

   ```bash
   docker exec -it ovn-host2 bash -lc "ip netns exec vm-db ss -ltnp"
   ```

2. **Depuis vm-app** :

   * Accès HTTP autorisé ✅

     ```
     <h1>Bienvenue sur vm-db (OVN)</h1>
     ```
   * Accès sur un autre port (8080) refusé 🚫 (timeout ou code 000).

3. **`ovn-trace` (sur ovn-control)** :
   Tu verras la trace logique du flux TCP/80 traversant :

   ```
   ingress(dp="ls-app", inport="vm-app"): output to "lrp-demo-app"
   egress(dp="lr-demo", outport="lrp-demo-db"): output to "ls-db"
   ingress(dp="ls-db", inport="lrp-demo-db"): output to "vm-db"
   ```

---

## 🧹 Pour tout nettoyer

Quand tu as fini :

```bash
docker exec -it ovn-host2 bash -lc "ip netns exec vm-db pkill python3"
./scripts/cleanup-atelier2.sh
```

---

Souhaites-tu que je t’ajoute un **Atelier 3** ensuite, dédié au **diagnostic et debugging avancé** (avec `ovn-trace`, `ovn-appctl`, inspection des tables OpenFlow et analyse des erreurs typiques) ?
