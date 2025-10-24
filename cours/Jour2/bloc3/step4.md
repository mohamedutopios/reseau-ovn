Excellent 👌
Nous allons maintenant voir la partie **logs et audit des ACLs dans OVN**, qui permet d’assurer la **traçabilité**, le **debugging** et la **sécurité opérationnelle** dans un environnement SDN.

---

# **🧩 Logs et audit des ACLs dans OVN**

Les ACLs dans OVN ne se contentent pas de filtrer le trafic — elles peuvent aussi être **auditées et tracées** via différents mécanismes : journaux OVN/OVS, outils CLI (`ovn-appctl`, `ovn-trace`), et supervision Prometheus/ELK.

---

## 🧠 1️⃣ Types de journaux dans OVN

### 🔹 a. Journaux d’OVN (Northbound & Southbound)

Les bases de données OVN conservent des traces sur :

* La **création/suppression** des ACLs.
* Les **modifications** de règles (UUID, priorité, action, match).
* Les **événements de synchronisation** entre OVN Northd et les contrôleurs.

📂 Emplacements typiques :

```
/var/log/openvswitch/ovn-northd.log
/var/log/openvswitch/ovn-controller.log
/var/log/openvswitch/ovsdb-server-nb.log
/var/log/openvswitch/ovsdb-server-sb.log
```

💡 Dans Colima (containers Docker) :

```bash
docker exec -it ovn-control cat /var/log/openvswitch/ovn-northd.log | tail -n 10
docker exec -it ovn-host1 cat /var/log/openvswitch/ovn-controller.log | tail -n 10
```

---

### 🔹 b. Journaux d’Open vSwitch (niveau OpenFlow)

Les ACLs sont traduites en **flows OpenFlow** appliqués sur `br-int`.
Leur exécution peut générer des événements (ex. drop, match).

Vérifie les logs :

```bash
docker exec -it ovn-host2 bash -lc 'journalctl -u openvswitch-switch | tail -n 10'
```

---

## 🧩 2️⃣ Observation en temps réel des ACLs actives

### 🔸 a. Liste des ACLs logiques

```bash
ovn-nbctl acl-list ls-db
```

> Donne la vue “intentionnelle” : les règles logiques configurées.

### 🔸 b. Observation côté OpenFlow

```bash
ovs-ofctl dump-flows br-int | grep acl
```

> Donne la vue “physique” : les règles réellement déployées sur les datapaths.

---

## 🔍 3️⃣ Audit des modifications d’ACLs

Chaque création ou suppression d’ACL est inscrite dans la base Northbound (`NBDB`) avec un identifiant unique (UUID).

### Lister les ACLs avec leur UUID :

```bash
ovn-nbctl list ACL
```

### Auditer les changements récents :

```bash
docker exec -it ovn-control bash -lc \
'ovsdb-client monitor tcp:127.0.0.1:6641 ACL action,priority,match'
```

💡 Cela affiche **en direct** toute modification de règle ACL :

```
insert: action="drop", priority=2000, match="ip4 && icmp4"
update: action="allow-related", priority=1001, match="tcp && tcp.dst==22"
delete: ACL <uuid>
```

---

## 🧮 4️⃣ Diagnostic en situation d’incident

### a. Simulation d’un paquet via `ovn-trace`

Permet de savoir **quelle ACL** a bloqué ou autorisé un paquet :

```bash
ovn-trace ls-db 'inport=="vm-app" && ip4.src==10.0.10.10 && ip4.dst==10.0.20.20 && icmp4'
```

Exemple de sortie :

```
ingress(dp="ls-db", inport="vm-app")
    match (ip4 && icmp4 && ip4.dst==10.0.20.20), priority=2000, action=drop
    --> ACL drop
```

➡️ Diagnostic instantané d’un blocage ACL.

---

### b. Inspection locale du contrôleur OVN

```bash
docker exec -it ovn-host2 bash -lc 'ovn-appctl -t ovn-controller connection-status'
```

Autres commandes utiles :

```bash
ovn-appctl -t ovn-controller list
ovn-appctl -t ovn-controller show
```

---

## 📊 5️⃣ Intégration avec la supervision

Pour un **audit continu** :

* Utilise un agent **Prometheus Node Exporter + OVN Exporter**.
* Ou envoie les logs `/var/log/openvswitch/*.log` vers un **ELK (Elastic / Logstash / Kibana)** ou **Splunk**.

Exemple d’extraction avec Filebeat :

```yaml
filebeat.inputs:
- type: log
  paths:
    - /var/log/openvswitch/ovn-controller.log
    - /var/log/openvswitch/ovn-northd.log
  fields:
    component: ovn
```

---

## 🧾 6️⃣ Exemple de rapport d’audit ACL

| Date             | Action | Logical Switch | Match                     | Action        | Utilisateur |
| ---------------- | ------ | -------------- | ------------------------- | ------------- | ----------- |
| 22/10/2025 15:30 | Add    | ls-db          | ip4 && tcp && tcp.dst==22 | allow-related | admin       |
| 22/10/2025 15:32 | Add    | ls-db          | ip4 && icmp4              | drop          | admin       |
| 22/10/2025 15:33 | Delete | ls-db          | ip4 && tcp && tcp.dst==80 | drop          | system      |

Tu peux générer ce type de tableau automatiquement en exportant :

```bash
ovn-nbctl --columns=priority,match,action list ACL
```

Et en l’envoyant dans un fichier CSV :

```bash
ovn-nbctl --format=csv --data=bare list ACL > acl-audit.csv
```

---

## 🧭 7️⃣ Résumé

| Objectif             | Commande / Outil                  | Description                  |
| -------------------- | --------------------------------- | ---------------------------- |
| Voir ACLs actives    | `ovn-nbctl acl-list`              | Vue logique                  |
| Voir ACLs physiques  | `ovs-ofctl dump-flows br-int`     | Vue OpenFlow                 |
| Suivre en temps réel | `ovsdb-client monitor ACL`        | Audit live                   |
| Tracer un paquet     | `ovn-trace`                       | Identifier l’ACL déclenchée  |
| Logs OVN             | `/var/log/openvswitch/ovn-*.log`  | Historique des modifications |
| Export CSV           | `ovn-nbctl --format=csv list ACL` | Rapport d’audit              |

---

Souhaites-tu que je t’ajoute un **atelier complet “Audit ACL”** dans ton lab Colima, avec :

* génération de logs OVN,
* capture en temps réel avec `ovsdb-client monitor`,
* et test d’un flux bloqué via `ovn-trace` ?
