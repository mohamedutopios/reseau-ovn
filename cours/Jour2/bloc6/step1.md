Parfait 👌
Passons à la **surveillance d’OVN** — une étape essentielle pour tout environnement de virtualisation réseau en production.
L’objectif ici est de **collecter les métriques OVN/OVS avec Prometheus** à l’aide de **l’OVN Exporter**, et de définir les **KPIs réseau** à suivre (latence, drops, tunnels, etc.).

---

# 🧩 **Surveiller OVN avec Prometheus et OVN Exporter**

## 🎯 Objectif

* Mettre en place la **collecte métrique d’OVN/OVS** avec Prometheus.
* Identifier et surveiller les **indicateurs clés de performance (KPIs)** : latence, paquets perdus, tunnels GENEVE, ACLs appliquées, etc.

---

## ⚙️ 1️⃣ **Présentation de l’OVN Exporter**

### 📘 Description

`ovn-exporter` est un service open source (souvent déployé en conteneur) qui **expose les métriques internes d’OVN et d’Open vSwitch** au format Prometheus.

Ces métriques proviennent principalement :

* des outils `ovn-appctl`, `ovn-sbctl`, `ovs-vsctl`, `ovs-ofctl`,
* et des bases de données OVN (`NBDB`/`SBDB`).

### 📦 Déploiement typique (docker-compose)

```yaml
version: '3'
services:
  ovn-exporter:
    image: registry.gitlab.com/ovn/ovn-exporter:latest
    container_name: ovn-exporter
    network_mode: host
    environment:
      - OVN_SB_DB=tcp:127.0.0.1:6642
      - OVN_NB_DB=tcp:127.0.0.1:6641
      - OVS_RUNDIR=/var/run/openvswitch
      - SCRAPE_INTERVAL=15
    ports:
      - "9476:9476"
```

➡️ L’exporter écoute par défaut sur le port **`9476`** et expose `/metrics`.

---

## 📊 2️⃣ **Configuration Prometheus**

### Fichier `prometheus.yml`

```yaml
scrape_configs:
  - job_name: 'ovn'
    static_configs:
      - targets: ['192.168.122.10:9476']  # IP du node OVN
  - job_name: 'ovs'
    static_configs:
      - targets: ['192.168.122.11:9476']
```

Redémarre Prometheus :

```bash
docker restart prometheus
```

---

## 🔍 3️⃣ **Métriques exposées par OVN Exporter**

### 🧩 Catégories principales :

| Type                          | Description                                           | Exemple                                                     |
| ----------------------------- | ----------------------------------------------------- | ----------------------------------------------------------- |
| **Datapath / Ports**          | Statistiques sur les interfaces logiques et physiques | `ovn_port_tx_bytes_total`, `ovn_port_rx_dropped_total`      |
| **Tunnels (Geneve)**          | Statistiques des tunnels inter-hôtes                  | `ovn_tunnel_packets_dropped_total`, `ovn_tunnel_latency_ms` |
| **Flows (OpenFlow)**          | Nombre de règles installées                           | `ovn_flow_count`                                            |
| **ACLs / NAT**                | Nombre d’ACL actives et NAT configurées               | `ovn_acl_count`, `ovn_nat_count`                            |
| **DB sync**                   | Latence et état de synchronisation des DB             | `ovn_db_sync_seconds`, `ovn_sb_chassis_count`               |
| **CPU / mémoire OVN daemons** | Ressources consommées                                 | `ovn_process_cpu_usage`, `ovn_process_memory_bytes`         |

---

## 🧮 4️⃣ **KPIs réseau à surveiller**

### 🔹 **1. Latence intra-OVN**

> Mesure la latence moyenne entre deux hôtes OVN à travers un tunnel Geneve.

* **Métrique** : `ovn_tunnel_latency_ms`
* **Seuil** : < 2 ms intra-datacenter
* **Alerte Prometheus** :

  ```yaml
  - alert: OVNHighLatency
    expr: ovn_tunnel_latency_ms > 10
    for: 2m
    labels:
      severity: warning
    annotations:
      description: "Latence OVN > 10 ms détectée sur un tunnel Geneve"
  ```

---

### 🔹 **2. Paquets dropped**

> Indique une saturation, une ACL mal configurée ou un problème QoS.

* **Métriques** :

  * `ovn_port_rx_dropped_total`
  * `ovn_port_tx_dropped_total`
* **Commandes d’investigation** :

  ```bash
  ovs-ofctl dump-ports br-int
  ovn-trace ...
  ```

---

### 🔹 **3. Nombre d’ACLs actives**

> Permet de détecter une surcharge du pipeline logique.

* **Métrique** : `ovn_acl_count`
* **Normalement** : < 5000 par cluster
* **Alerte** :

  ```yaml
  - alert: OVNACLExcess
    expr: ovn_acl_count > 5000
    for: 5m
    labels:
      severity: warning
    annotations:
      description: "Trop de règles ACL dans OVN (risque de latence accrue)"
  ```

---

### 🔹 **4. NAT / SNAT / DNAT**

> Mesure la performance et le nombre de règles NAT actives.

* **Métriques** :

  * `ovn_nat_count`
  * `ovn_nat_translation_errors_total`
* **Alerte** :

  ```yaml
  - alert: OVNNATError
    expr: ovn_nat_translation_errors_total > 0
    for: 2m
    labels:
      severity: critical
    annotations:
      description: "Erreur de traduction NAT détectée dans OVN"
  ```

---

### 🔹 **5. Synchronisation des contrôleurs**

> Suivre la cohérence NB ↔ SB ↔ ovn-controller.

* **Métriques** :

  * `ovn_sb_chassis_count`
  * `ovn_controller_connection_state`
* **Alerte** :

  ```yaml
  - alert: OVNControllerDisconnected
    expr: ovn_controller_connection_state == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      description: "ovn-controller déconnecté de la Southbound DB"
  ```

---

## 📈 5️⃣ **Tableau de bord Grafana (exemple)**

### Panels recommandés :

| Catégorie           | Exemple de graphique         | Description                        |
| ------------------- | ---------------------------- | ---------------------------------- |
| **Tunnel Health**   | Latence Geneve (heatmap)     | Visualise la latence entre hôtes   |
| **Port Stats**      | RX/TX drops par port logique | Identifier les saturations         |
| **ACL/NAT Count**   | Histogramme                  | Charge logique du pipeline         |
| **DB Sync Time**    | Gauge                        | Latence de réplication NB→SB       |
| **Flow Table Size** | Time Series                  | Taille des tables OpenFlow locales |

---

## 🧩 6️⃣ **Validation rapide (dans ton lab Colima)**

### A. Démarrer OVN Exporter

```bash
docker run -d --name ovn-exporter \
  -e OVN_SB_DB=tcp:172.18.0.2:6642 \
  -e OVN_NB_DB=tcp:172.18.0.2:6641 \
  -p 9476:9476 \
  registry.gitlab.com/ovn/ovn-exporter:latest
```

### B. Tester le endpoint

```bash
curl http://localhost:9476/metrics | grep ovn_
```

Sortie exemple :

```
# HELP ovn_port_tx_bytes_total Total bytes transmitted
ovn_port_tx_bytes_total{port="vm-app"} 1.28e+06
ovn_port_tx_dropped_total{port="vm-db"} 12
ovn_acl_count 24
```

---

## 🧭 **Récapitulatif**

| Élément               | Description                                            |
| --------------------- | ------------------------------------------------------ |
| **Exporter**          | `ovn-exporter` (format Prometheus)                     |
| **Port d’écoute**     | 9476                                                   |
| **Sources métriques** | `ovn-appctl`, `ovs-vsctl`, `ovn-sbctl`                 |
| **KPIs clés**         | Latence, drops, ACLs, NAT, DB sync                     |
| **Visualisation**     | Grafana (tunnels, ACLs, DB sync, drops)                |
| **Alerting**          | Prometheus Alertmanager (latence, désync, erreurs NAT) |

---

Souhaites-tu que je te crée maintenant un **lab complet Colima + Prometheus + Grafana + OVN Exporter**, avec un fichier `docker-compose.yml` clé-en-main pour observer ces métriques en temps réel ?
