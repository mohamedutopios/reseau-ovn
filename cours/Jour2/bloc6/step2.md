Parfait 👌
Les **logs d’OVN et d’Open vSwitch** sont essentiels pour le **diagnostic, la corrélation d’incidents** et la **surveillance continue**. Voici comment les exploiter efficacement.

---

# 🧩 **Surveillance des logs OVN / OVS**

## 📁 1️⃣ **Emplacement des fichiers**

| Composant                                 | Fichier de log principal                                                   | Rôle                                                                                                        |
| ----------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Open vSwitch Daemon (ovs-vswitchd)**    | `/var/log/openvswitch/ovs-vswitchd.log`                                    | Gestion du datapath, des bridges (`br-int`, `br-ex`), des ports, et des flows OpenFlow.                     |
| **OVN Controller**                        | `/var/log/openvswitch/ovn-controller.log`                                  | Synchronisation avec la Southbound DB, mise à jour des flows logiques, gestion des tunnels et des bindings. |
| **OVSDB Server**                          | `/var/log/openvswitch/ovsdb-server.log`                                    | Base de données locale d’OVS (stocke bridges, ports, etc.).                                                 |
| **OVN Northd** *(si sur le node central)* | `/var/log/openvswitch/ovn-northd.log`                                      | Traduction Northbound → Southbound.                                                                         |
| **OVN Central DBs**                       | `/var/log/openvswitch/ovn-nbdb.log` et `/var/log/openvswitch/ovn-sbdb.log` | Traçabilité des transactions de DB.                                                                         |

---

## 🔍 2️⃣ **Analyse du log `ovs-vswitchd.log`**

Ce log est critique pour comprendre les **problèmes physiques ou datapath**.

### 🧩 Exemple :

```bash
grep -i error /var/log/openvswitch/ovs-vswitchd.log | tail -10
```

### 🔎 Types d’erreurs fréquentes :

| Type                    | Exemple de log                          | Interprétation                                        |
| ----------------------- | --------------------------------------- | ----------------------------------------------------- |
| **Port non reconnu**    | `device veth0 not found`                | Interface détachée du bridge.                         |
| **Tunnels**             | `geneve port 6081 unreachable`          | Problème de tunnel Geneve entre nœuds.                |
| **Flow install error**  | `Failed to add flow (Invalid argument)` | Mauvais format OpenFlow généré.                       |
| **Datapath congestion** | `Flow limit reached`                    | Trop de flows actifs → saturation du datapath kernel. |

### 💡 Conseil :

Pour un diagnostic en live :

```bash
tail -f /var/log/openvswitch/ovs-vswitchd.log | grep -E "WARN|ERR"
```

---

## 🧮 3️⃣ **Analyse du log `ovn-controller.log`**

Ce fichier est le meilleur indicateur de **santé du lien entre ovn-controller et la Southbound DB**.

### 🧩 Exemple :

```bash
tail -n 20 /var/log/openvswitch/ovn-controller.log
```

### 🔎 Erreurs courantes :

| Erreur                                    | Signification                   | Action                                                          |
| ----------------------------------------- | ------------------------------- | --------------------------------------------------------------- |
| `connection to southbound db lost`        | Perte de lien SBDB              | Vérifier `ovs-vsctl get Open_vSwitch . external_ids:ovn-remote` |
| `database contents out of sync`           | Désynchronisation               | Relancer `ovn-controller` ou `ovn-appctl recompute`             |
| `ovn-controller: no local datapath found` | Port logique non mappé          | Vérifier les bindings avec `ovn-sbctl show`                     |
| `installing flows failed`                 | Échec de programmation OpenFlow | Vérifier `br-int` et la table `flows`.                          |

---

## 🧩 4️⃣ **Commandes d’analyse avancée**

### A. Filtrer les dernières erreurs critiques

```bash
grep -i "error\|warn" /var/log/openvswitch/ovn-controller.log | tail -20
```

### B. Observer les changements de connectivité

```bash
grep "southbound" /var/log/openvswitch/ovn-controller.log
```

### C. Corréler avec la table de flows locale

```bash
ovs-ofctl dump-flows br-int | wc -l
```

Si le nombre de flows est faible malgré une topologie riche, c’est souvent un **symptôme de désynchronisation**.

---

## 🧠 5️⃣ **Intégration des logs à Prometheus / Loki**

### 🔹 Avec **Loki** :

Tu peux collecter automatiquement ces fichiers pour :

* Requêter dans Grafana (`{job="ovn-controller"} |= "error"`)
* Suivre la volumétrie des erreurs par jour.

Exemple de configuration Promtail :

```yaml
scrape_configs:
  - job_name: ovn
    static_configs:
      - targets: [localhost]
        labels:
          job: ovn-controller
          __path__: /var/log/openvswitch/ovn-controller.log
  - job_name: ovs
    static_configs:
      - targets: [localhost]
        labels:
          job: ovs-vswitchd
          __path__: /var/log/openvswitch/ovs-vswitchd.log
```

---

## 📊 6️⃣ **KPIs logiques à suivre dans les logs**

| KPI                              | Fichier source       | Méthode de détection                         |
| -------------------------------- | -------------------- | -------------------------------------------- |
| Nombre de reconnexions à la SBDB | `ovn-controller.log` | `grep -c "connection to southbound db lost"` |
| Échecs de flow install           | `ovs-vswitchd.log`   | `grep -c "Failed to add flow"`               |
| Erreurs de tunnel Geneve         | `ovs-vswitchd.log`   | `grep -c "geneve"`                           |
| Temps moyen de sync DB           | `ovn-controller.log` | `grep "Database sync completed"`             |

---

## 🧩 7️⃣ **Bonnes pratiques de maintenance**

1. **Rotation des logs :**

   ```bash
   logrotate /etc/logrotate.d/openvswitch
   ```

   → Évite la saturation du disque.

2. **Niveaux de verbosité :**

   * `INFO` : par défaut
   * `DBG` : utile pour debug précis
     Exemple :

     ```bash
     ovs-appctl vlog/set dbg
     ```

3. **Audit périodique :**

   * Exporter les logs vers un SIEM (Splunk, ELK)
   * Corréler avec `ovn-exporter` pour obtenir un monitoring complet (métriques + logs).

---

Souhaites-tu que je te crée un **fichier `promtail-config.yml` complet** pour envoyer automatiquement ces logs (`ovn-controller.log` + `ovs-vswitchd.log`) vers **Loki/Grafana**, afin de compléter ton observabilité OVN ?
