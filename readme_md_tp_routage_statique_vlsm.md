# 🌐 Déploiement complet du routage statique et découpage VLSM sous GNS3

![GNS3](https://img.shields.io/badge/Simulateur-GNS3-blue?style=flat-square)
![Cisco IOS](https://img.shields.io/badge/OS-Cisco%20IOS-1BA0D7?style=flat-square)
![Wireshark](https://img.shields.io/badge/Analyse-Wireshark-1679A7?style=flat-square)

Compte-rendu de Travaux Pratiques réalisé dans le cadre de la formation en Réseaux et Télécommunications.

* **Étudiante :** Fatou Ndoye
* **Classe :** L2SRTB
* **Établissement :** École Supérieure Polytechnique (ESP) de Dakar
* **Année académique :** 2026 – 2027

---

## 📋 Table des matières

1. [Architecture réseau et plan d'adressage VLSM](#1-architecture-réseau-et-plan-dadressage-vlsm)
2. [Configuration des équipements et routage statique](#2-configuration-des-équipements-et-routage-statique)
3. [Tests de connectivité et vérifications](#3-tests-de-connectivité-et-vérifications)
4. [Synthèse théorique sur le routage statique](#4-synthèse-théorique-sur-le-routage-statique)

---

## 1. Architecture réseau et plan d'adressage VLSM

La topologie interconnecte trois réseaux locaux (**LAN DSTI**, **LAN DGAE** et **LAN DGO**) via trois routeurs (**R-DSTI**, **R-DGAE**, **R-DGO**) reliés en triangle par des liaisons série point-à-point (`/30`).

### Topologie GNS3

![Topologie GNS3](images/images_01-topologie-gns3.png)

### Plan d'adressage IP (VLSM)

| Sous-réseau / Lien | Adresse réseau / Masque | Passerelle (Routeur) | Équipements / Hôtes |
| :--- | :--- | :--- | :--- |
| **LAN DSTI** | `196.1.95.0/25` | `R-DSTI` : `.1` | `PC1` (`.2`), `PC2` (`.126`) |
| **LAN DGAE** | `196.1.95.128/26` | `R-DGAE` : `.129` | `PC3` (`.130`), `PC4` (`.190`) |
| **LAN DGO** | `196.1.95.192/27` | `R-DGO` : `.193` | `PC5` (`.194`), `PC6` (`.222`) |
| **WAN DSTI – DGAE** | `196.1.95.224/30` | — | `R-DSTI` (`.225`) ↔ `R-DGAE` (`.226`) |
| **WAN DGO – DGAE** | `196.1.95.228/30` | — | `R-DGAE` (`.229`) ↔ `R-DGO` (`.230`) |
| **WAN DSTI – DGO** | `196.1.95.232/30` | — | `R-DSTI` (`.233`) ↔ `R-DGO` (`.234`) |

---

## 2. Configuration des équipements et routage statique

### 2.1. Adressage des postes clients (VPCS)

Chaque poste client est configuré avec son adresse IP, son masque VLSM et l'adresse de sa passerelle par défaut :

```bash
# Réseau LAN DSTI (196.1.95.0/25)
PC1> ip 196.1.95.2/25 196.1.95.1
PC2> ip 196.1.95.126/25 196.1.95.1

# Réseau LAN DGAE (196.1.95.128/26)
PC3> ip 196.1.95.130/26 196.1.95.129
PC4> ip 196.1.95.190/26 196.1.95.129

# Réseau LAN DGO (196.1.95.192/27)
PC5> ip 196.1.95.194/27 196.1.95.193
PC6> ip 196.1.95.222/27 196.1.95.193
```

### 2.2. Déploiement des routes statiques sur les routeurs

Sur chaque routeur, les routes vers les sous-réseaux distants sont déclarées via l'adresse IP du prochain saut (*next-hop*) :

```cisco
! ==========================================
! Configuration des routes statiques - R-DSTI
! ==========================================
R-DSTI(config)# ip route 196.1.95.128 255.255.255.192 196.1.95.226
R-DSTI(config)# ip route 196.1.95.228 255.255.255.252 196.1.95.226
R-DSTI(config)# ip route 196.1.95.192 255.255.255.224 196.1.95.234

! ==========================================
! Configuration des routes statiques - R-DGAE
! ==========================================
R-DGAE(config)# ip route 196.1.95.0 255.255.255.128 196.1.95.225
R-DGAE(config)# ip route 196.1.95.232 255.255.255.252 196.1.95.225
R-DGAE(config)# ip route 196.1.95.192 255.255.255.224 196.1.95.230

! ==========================================
! Configuration des routes statiques - R-DGO
! ==========================================
R-DGO(config)# ip route 196.1.95.0 255.255.255.128 196.1.95.233
R-DGO(config)# ip route 196.1.95.224 255.255.255.252 196.1.95.233
R-DGO(config)# ip route 196.1.95.128 255.255.255.192 196.1.95.229
```

---

## 3. Tests de connectivité et vérifications

### 3.1. Test de connectivité inter-réseaux (Ping)

Des requêtes ICMP (`ping`) sont lancées entre des postes appartenant à des sous-réseaux distincts afin de vérifier le routage aller-retour :

```bash
PC2> ping 196.1.95.130
84 bytes from 196.1.95.130 icmp_seq=1 ttl=61 time=61.994 ms
84 bytes from 196.1.95.130 icmp_seq=2 ttl=61 time=52.402 ms
84 bytes from 196.1.95.130 icmp_seq=3 ttl=61 time=51.461 ms
84 bytes from 196.1.95.130 icmp_seq=4 ttl=61 time=51.919 ms
84 bytes from 196.1.95.130 icmp_seq=5 ttl=61 time=52.569 ms

PC3> ping 196.1.95.2
84 bytes from 196.1.95.2 icmp_seq=1 ttl=62 time=62.139 ms
84 bytes from 196.1.95.2 icmp_seq=2 ttl=62 time=51.459 ms
84 bytes from 196.1.95.2 icmp_seq=3 ttl=62 time=51.574 ms
84 bytes from 196.1.95.2 icmp_seq=4 ttl=62 time=51.797 ms
84 bytes from 196.1.95.2 icmp_seq=5 ttl=62 time=51.650 ms
```

![Tests de connectivité Ping](images/images_02-tests-ping.png)

### 3.2. Tables de routage des routeurs (`show ip route`)

La commande `show ip route` permet de vérifier que les réseaux locaux sont marqués **`C`** (*Connected*) et que toutes les routes distantes sont installées avec le code **`S`** (*Static*) et une distance administrative de **`1`**.

#### Table de routage de R-DGAE
![Table de routage R-DGAE](images/images_04-table-routage-rdgae.png)

#### Table de routage de R-DSTI
![Table de routage R-DSTI](images/images_05-table-routage-rdsti.png)

#### Table de routage de R-DGO
![Table de routage R-DGO](images/images_03-table-routage-rdgo.png)

### 3.3. Analyse des trames avec Wireshark sur deux liaisons

Pour observer le comportement du routage statique à différents points du chemin, des captures Wireshark (filtres `arp` et `icmp`) sont réalisées sur deux liaisons distinctes :

* **Liaison 1 — Liaison d'accès / LAN (`R-DSTI` ↔ `Switch1`) :** Relie le routeur d'accès au réseau local. Elle permet d'observer la résolution ARP ainsi que les trames Ethernet II (adresses MAC source/destination sur le LAN) et le paquet IP avec les adresses IP d'origine et de destination.

![Capture Wireshark ARP LAN](images/images_06-capture-wireshark-arp.jpg)
![Capture Wireshark ICMP LAN](images/images_06-capture-wireshark-icmp.jpg)

* **Liaison 2 — Liaison inter-routeurs / WAN (`R-DSTI` ↔ `R-DGAE`) :** Relie deux routeurs. Elle permet de vérifier que les adresses IP source et destination restent identiques de bout en bout tandis que l'encapsulation de couche 2 (**Cisco HDLC**) correspond au lien série entre les deux routeurs et que le **TTL** diminue à chaque saut (`ttl=63`).

![Capture Wireshark ICMP WAN](images/images_07-capture-wireshark-wan.jpg)

#### Récapitulatif des liaisons capturées

| Capture | Liaison concernée | Ce que la capture démontre |
| :--- | :--- | :--- |
| **Figure 4A** | Liaison 1 (LAN / Accès routeur-switch) | Échange ARP/ICMP sur le segment local et en-têtes IP/MAC. |
| **Figure 4B** | Liaison 2 (WAN / Routeur-routeur) | Transit inter-réseau, TTL décrémenté et changement de trame de niveau 2 (Cisco HDLC). |

---

## 4. Synthèse théorique sur le routage statique

### 4.1. Les différents types de routes statiques

* **Route statique standard :** Dirige le trafic vers un réseau de destination précis (ex. `196.1.95.0/25`).
* **Route statique par défaut :** Route de dernier recours (`0.0.0.0 0.0.0.0`) utilisée lorsqu'aucune route spécifique ne correspond dans la table.
* **Route statique récapitulative (résumée) :** Agrège plusieurs sous-réseaux contigus en une seule entrée pour alléger la table de routage.
* **Route statique flottante :** Route de secours configurée avec une distance administrative supérieure à `1`, activée uniquement en cas de panne de la route principale.

### 4.2. Cas d'utilisation, avantages et inconvénients

> **Cas d'utilisation :** Réseaux de petite taille comportant peu de routeurs, réseaux d'extrémité (*stub networks*) à sortie unique, ou définition d'une route par défaut vers un fournisseur d'accès.

| Avantages | Inconvénients |
| :--- | :--- |
| **Sécurité :** aucune annonce de routage diffusée sur le réseau. | **Aucune tolérance aux pannes :** pas de recalcul automatique en cas de coupure d'un lien. |
| **Ressources :** consommation CPU/RAM quasi nulle et aucune bande passante utilisée. | **Maintenance lourde :** configuration manuelle fastidieuse et risquée sur de grands réseaux. |
| **Prévisibilité :** chemin des paquets fixe et entièrement maîtrisé. | |
