Excellent 👌
Voici le développement complet du chapitre **Tunnels Geneve / VXLAN**, une composante essentielle du fonctionnement d’OVN (et d’OpenStack Neutron en général).
Cette section explique **comment OVN interconnecte les hôtes** dans un réseau SDN distribué grâce aux tunnels overlay, et pourquoi **Geneve est préféré à VXLAN** dans OVN.

---

## 🌐 **Tunnels Geneve / VXLAN dans OVN**

### 🎯 **Objectif pédagogique**

Comprendre le rôle des **tunnels overlay** (VXLAN et Geneve) dans OVN, leur configuration automatique, leurs différences techniques et leurs implications en matière de performances et de flexibilité.

---

## 1️⃣ **Problème : interconnecter des hôtes distants**

Dans un cloud, les VMs peuvent résider sur des hôtes physiques différents.
Il faut donc permettre leur communication **comme si elles étaient sur le même switch**, tout en maintenant l’isolation réseau.

### ⚙️ Exemple :

```
[ VM1 (host A) ] ---- (réseau logique LS1) ---- [ VM2 (host B) ]
```

➡️ Les deux VMs partagent un Logical Switch (L2 virtuel), mais **physiquement**, elles sont sur deux hôtes distincts.

**Solution :**
OVN utilise des **tunnels overlay** (VXLAN ou Geneve) entre les hôtes pour transporter le trafic logique au-dessus du réseau physique (souvent un réseau IP underlay).

---

## 2️⃣ **Principe du réseau overlay**

### 🧠 Définition :

Un **overlay network** encapsule les paquets d’un réseau virtuel dans des paquets IP/UDP du réseau physique.

#### Schéma simplifié :

```
[ VM1 ] → [ OVS host A ] ==(tunnel UDP)==> [ OVS host B ] → [ VM2 ]
```

* Le trafic logique (MAC, VLAN, IP virtuels) est encapsulé dans un **paquet UDP**.
* L’IP source/destination correspond aux IPs des hôtes physiques.
* Le **tunnel key** identifie le réseau virtuel (Logical Switch).

---

## 3️⃣ **VXLAN : le standard classique**

**VXLAN (Virtual eXtensible LAN)** est défini par la RFC 7348.
C’est le protocole historique de Neutron ML2/OVS avant l’arrivée d’OVN.

### 🧩 Caractéristiques :

* Encapsulation UDP (port 4789)
* Champ d’identifiant de 24 bits (**VNI** : VXLAN Network Identifier)
* Max 16 millions de réseaux virtuels
* Simplicité d’implémentation

#### Structure du paquet VXLAN :

```
+-------------------------------+
| Ethernet Header (VM1 -> VM2)  |
+-------------------------------+
| VXLAN Header (VNI)            |
+-------------------------------+
| UDP Header (port 4789)        |
+-------------------------------+
| IP Header (hôte A -> hôte B)  |
```

### ⚠️ Limites VXLAN :

* Pas d’extension standardisée pour **métadonnées** ou **QoS**.
* Ne supporte pas nativement la **programmabilité SDN** (champs statiques).
* Gestion complexe des flux dans les très grands environnements multi-tenant.

---

## 4️⃣ **Geneve : le successeur moderne**

**Geneve (Generic Network Virtualization Encapsulation)** est un protocole développé par VMware, Red Hat et Intel pour succéder à VXLAN et GRE.

### 🧩 Caractéristiques principales :

| Champ                               | Description                                    |
| ----------------------------------- | ---------------------------------------------- |
| **Port UDP 6081**                   | Port standard de Geneve                        |
| **VNI (24 bits)**                   | Identifiant de réseau virtuel                  |
| **TLV extensibles**                 | Options flexibles pour ajouter des métadonnées |
| **Checksum, ECN, DF**               | Support complet IPv4/IPv6                      |
| **Standardisé par IETF (RFC 8926)** |                                                |

#### Structure Geneve :

```
+-----------------------------------+
| Ethernet Header (VM1 -> VM2)      |
+-----------------------------------+
| Geneve Header (VNI + TLVs)        |
+-----------------------------------+
| UDP Header (port 6081)            |
+-----------------------------------+
| IP Header (hôte A -> hôte B)      |
```

### 💡 Avantage clé :

> Geneve ajoute un champ **TLV (Type-Length-Value)** extensible qui permet à OVN d’insérer des métadonnées pour identifier les flux logiques, ACLs, QoS, etc.

---

## 5️⃣ **Pourquoi OVN utilise Geneve par défaut**

| Critère                      | VXLAN          | Geneve (OVN par défaut)       |
| ---------------------------- | -------------- | ----------------------------- |
| **Encapsulation**            | UDP 4789, fixe | UDP 6081, extensible          |
| **Identification de réseau** | VNI (24 bits)  | VNI (24 bits) + TLV           |
| **Extensibilité**            | Non            | Oui (métadonnées, QoS, ACL)   |
| **Support SDN avancé**       | Limité         | Complet                       |
| **Intégration OVN**          | Partielle      | Native                        |
| **Performance**              | Bonne          | Similaire, mais plus flexible |

#### TLVs utilisés par OVN :

* **Tunnel key** : identifie le Logical Switch / Router.
* **Metadata TLV** : transporte des informations sur la VM source, le port logique, la politique ACL, etc.

🧠 Cela permet à OVN d’appliquer des règles SDN **au niveau logique** et non plus au niveau IP physique.

---

## 6️⃣ **Création automatique des tunnels**

Dans OVN, les tunnels **ne sont pas créés manuellement**.

* Lorsqu’un nouvel hôte rejoint le cluster :

  1. Son `ovn-controller` s’enregistre dans la **Southbound DB** (table `Chassis`).
  2. Chaque autre contrôleur lit cette information et établit automatiquement un tunnel Geneve vers ce nouveau chassis.
  3. Ces tunnels sont visibles dans OVS sur `br-int` ou `br-tun`.

#### Exemple :

```bash
ovs-vsctl show
```

Sortie :

```
Bridge br-int
    Port geneve-0a0a0a01
        Interface geneve-0a0a0a01
            type: geneve
            options: {remote_ip="10.10.10.1", key=flow}
    Port geneve-0a0a0a02
        Interface geneve-0a0a0a02
            type: geneve
            options: {remote_ip="10.10.10.2", key=flow}
```

✅ Les tunnels sont donc **auto-gérés** par OVN via la Southbound DB (pas besoin d’écrire de scripts manuels).

---

## 7️⃣ **Diagnostic et visualisation**

### 🔍 Lister les chassis et leurs tunnels :

```bash
ovn-sbctl list Chassis
```

Exemple :

```
_uuid : aabb-ccdd
name  : "compute-01"
encaps: [geneve]
hostname : "10.10.10.1"
```

### 🔍 Vérifier les interfaces tunnel dans OVS :

```bash
ovs-vsctl list Interface | grep geneve
```

### 🔍 Tracer un flux entre hôtes :

```bash
ovn-trace "ls-demo" 'inport=="vm1" && eth.dst==fa:16:3e:00:00:02 && ip4.dst==10.0.0.3'
```

→ Montre le chemin logique à travers les tunnels Geneve.

---

## 8️⃣ **Synthèse visuelle**

```
       Host A                               Host B
+--------------------+            +--------------------+
| ovn-controller     |            | ovn-controller     |
| ovs-vswitchd       |            | ovs-vswitchd       |
| br-int (Geneve)    |            | br-int (Geneve)    |
|    geneve->10.0.0.2|============|geneve->10.0.0.1    |
| VM1 10.0.0.2       |            | VM2 10.0.0.3       |
+--------------------+            +--------------------+
        ⇵                                 ⇵
   Logical Switch : ls-demo (VNI 1001)
```

---

## 🧠 **En résumé**

| Élément         | VXLAN     | Geneve              |
| --------------- | --------- | ------------------- |
| Port UDP        | 4789      | 6081                |
| Champ principal | VNI       | VNI + TLV           |
| Métadonnées     | Non       | Oui                 |
| Extensibilité   | Faible    | Très forte          |
| Support OVN     | Optionnel | Natif et recommandé |

**👉 OVN utilise Geneve par défaut**, car il permet :

* d’ajouter des métadonnées SDN (ACL, QoS, Logical Flow ID),
* de créer dynamiquement les tunnels,
* et de conserver une compatibilité totale avec Open vSwitch.

---

Souhaites-tu que je te fasse la **suite naturelle** :
➡️ **ACLs, DHCP et NAT logiques** (qui exploitent justement ces tunnels Geneve pour appliquer les politiques SDN entre hôtes) ?
