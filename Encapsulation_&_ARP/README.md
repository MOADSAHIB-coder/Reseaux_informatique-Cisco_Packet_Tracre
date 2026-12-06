# 🌐 Analyse Approfondie de l'Encapsulation OSI, Commutation L2, ARP & Routage Inter-Réseaux

> **Auteur :** **SAHIB MOAD**
>
> **Profil :** Ingénieur en Génie Informatique — Spécialisation Réseaux & Sécurité
>
> **Environnement :** Cisco Packet Tracer (Simulation Réseau & Analyse PDU)
>
> **Fichier de topologie :** `Encapsulation_&_ARP/topologie.pkt`

---

## 📋 Table des Matières

1. [Présentation du Projet & Objectifs](#-présentation-du-projet--objectifs)
2. [Environnement Technique & Technologies Utilisées](#-environnement-technique--technologies-utilisées)
3. [Architecture des Topologies & Plan d'Adressage](#-architecture-des-topologies--plan-dadressage)
   * [Scénario A : Réseau Local (LAN) Simple](#scénario-a--réseau-local-lan-simple--commutation-pure)
   * [Scénario B : Architecture Multi-Réseaux](#scénario-b--architecture-multi-réseaux--routage--arp)
4. [Partie 1 : Commutation Locale (Layer 2) & Analyse PDU OSI](#-partie-1--commutation-locale-layer-2--analyse-pdu-osi)
   * [1.1 Fonctionnement de la Table MAC (`Switch0`)](#11-fonctionnement-de-la-table-mac-switch0)
   * [1.2 Traitement Couche par Couche au niveau du Switch](#12-traitement-couche-par-couche-au-niveau-du-switch)
   * [1.3 Désencapsulation et Réponse ICMP au niveau de l'Hôte](#13-désencapsulation-et-réponse-icmp-au-niveau-de-lhôte)
5. [Partie 2 : Routage Inter-Réseaux & Résolution ARP](#-partie-2--routage-inter-réseaux--résolution-arp)
   * [2.1 Analyse de la Table de Routage (`Router0`)](#21-analyse-de-la-table-de-routage-router0)
   * [2.2 Analyse du Cache ARP du Routeur](#22-analyse-du-cache-arp-du-routeur)
   * [2.3 Cheminement d'un Paquet Inter-Réseaux (`PC2` $\rightarrow$ `PC4`)](#23-cheminement-dun-paquet-inter-réseaux-pc2-rightarrow-pc4)
6. [Perspective Sécurité Réseau (Focus Ingénierie)](#-perspective-sécurité-réseau-focus-ingénierie)
7. [Structure du Dépôt GitHub](#-structure-du-dépôt-github)

---

## 🎯 Présentation du Projet & Objectifs

Ce laboratoire technique a pour objectif de disséquer le comportement réel des trames et paquets à travers les couches du **modèle OSI** lors d'échanges locaux (intra-réseau) et distants (inter-réseaux) sous **Cisco Packet Tracer**.

Les compétences et mécanismes validés dans ce travail comprennent :

* L'observation en temps réel de l'**encapsulation** et de la **désencapsulation** des unités de données de protocole (**PDU**).
* Le rôle exact d'un **commutateur de niveau 2 (Switch)** dans l'apprentissage dynamique des adresses MAC (*CAM Table*).
* Le fonctionnement du protocole **ICMP** (*Echo Request* / *Echo Reply*) sur les couches 1 à 3.
* L'interconnexion de sous-réseaux distincts via un **routeur Cisco IOS**, l'analyse de sa table de routage et la résolution d'adresses via **ARP** (*Address Resolution Protocol*).

---

## 🛠️ Environnement Technique & Technologies Utilisées

| Catégorie | Détails / Spécifications |
| :--- | :--- |
| **Simulateur** | Cisco Packet Tracer (Mode *Realtime* & Mode *Simulation* avec inspection PDU) |
| **Système d'exploitation réseau** | Cisco IOS (Command Line Interface — CLI) |
| **Équipements** | Routeur Cisco (`Router0`), Commutateurs Layer 2 (`Switch0`, `Switch1`, `Switch2`), Postes de travail (`PC0` à `PC5`) |
| **Protocoles L2 / L3** | Ethernet II (IEEE 802.3), ARP (ARPA), IPv4, ICMP (Type 8 & Type 0) |
| **Câblage & Interfaces** | Câbles droits cuivre (*Copper Straight-Through*) sur interfaces `FastEthernet` et `GigabitEthernet` |

---

## 🗺️ Architecture des Topologies & Plan d'Adressage

Le laboratoire s'articule autour de deux scénarios complémentaires.

### Scénario A : Réseau Local (LAN) Simple — Commutation Pure

* **Sous-réseau :** `192.168.1.0 /24` (Masque : `255.255.255.0`)
* **Passerelle par défaut configurée :** `192.168.1.1`

| Équipement | Interface | Adresse IPv4 | Adresse MAC (Ethernet II) | Port Switch Connecté |
| :--- | :--- | :--- | :--- | :--- |
| **PC0** | `FastEthernet0` | `192.168.1.10` | `0003.E476.5B08` | `Switch0` — `Fa0/1` |
| **PC1** | `FastEthernet0` | `192.168.1.20` | `0004.9AE1.6AB4` | `Switch0` — `Fa0/2` |

#### Configuration IPv4 des Hôtes (`PC0` et `PC1`)

| Configuration IPv4 — PC0 (`192.168.1.10`) | Configuration IPv4 — PC1 (`192.168.1.20`) |
| :---: | :---: |
| ![Configuration IPv4 PC0](captures/topologie1_pc0(switch-pc).jpeg) | ![Configuration IPv4 PC1](captures/topologie1_pc1(switch-pc).jpeg) |

---

### Scénario B : Architecture Multi-Réseaux — Routage & ARP

* **Réseau Gauche (LAN 1) :** `192.168.11.0 /24`
* **Réseau Droit (LAN 2) :** `192.168.12.0 /24`

![Topologie Multi-Réseaux](captures/Topologie_activation_interfaces.jpeg)

| Équipement | Interface | Adresse IPv4 | Masque | Adresse MAC | Rôle / Connexion |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Router0** | `GigabitEthernet0/0/0` | `192.168.11.1` | `/24` | `0001.C7EE.6D01` | Passerelle LAN 1 (`Switch1`) |
| **Router0** | `GigabitEthernet0/0/1` | `192.168.12.1` | `/24` | `0001.C7EE.6D02` | Passerelle LAN 2 (`Switch2`) |
| **PC2** | `FastEthernet0` | `192.168.11.10` | `/24` | `00D0.58E0.58CC` | Hôte LAN 1 (via `Switch1`) |
| **PC3** | `FastEthernet0` | `192.168.11.20` | `/24` | `0030.A37A.D4CC` | Hôte LAN 1 (via `Switch1`) |
| **PC4** | `FastEthernet0` | `192.168.12.10` | `/24` | `000A.F3B2.AB16` | Hôte LAN 2 (via `Switch2`) |
| **PC5** | `FastEthernet0` | `192.168.12.20` | `/24` | `000A.413B.23AD` | Hôte LAN 2 (via `Switch2`) |

#### Exemple de Configuration IPv4 (`PC2`)

![Configuration IPv4 PC2](captures/topologie2_pc2(switch-pc).jpeg)

---

## 🔍 Partie 1 : Commutation Locale (Layer 2) & Analyse PDU OSI

### 1.1 Fonctionnement de la Table MAC (`Switch0`)

Lors de l'activation des ports (`%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to up`), `Switch0` écoute le trafic entrant et construit dynamiquement sa table de commutation. La commande `show mac address-table` révèle les associations suivantes :

![Table MAC Switch0](captures/Table_MAC@.jpeg)

```text
Switch#show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0003.e476.5b08    DYNAMIC     Fa0/1
   1    0004.9ae1.6ab4    DYNAMIC     Fa0/2
```

* **Apprentissage (*Learning*) :** Dès qu'une trame entre sur `Fa0/1`, le switch enregistre l'adresse MAC source (`0003.e476.5b08`) dans le VLAN 1.
* **Transfert sélectif (*Forwarding*) :** Connaissant le port de destination (`Fa0/2` pour `0004.9ae1.6ab4`), le switch évite toute diffusion inutile (*flooding*) et commute la trame directement en unicast.

---

### 1.2 Traitement Couche par Couche au niveau du Switch

Lorsqu'un `ping` est initié de **PC0** vers **PC1**, l'inspection PDU sur `Switch0` illustre le périmètre strict d'un équipement de niveau 2 :

![Inspection PDU Switch0](captures/OSI-etapes.jpeg)

* **In Layers (Entrée) :**
  * **Layer 1 (`Port FastEthernet0/1`) :** Réception des signaux physiques sur le câble et reconstitution des bits de la trame.
  * **Layer 2 (`Ethernet II Header`) :** Lecture de l'en-tête MAC : `0003.E476.5B08 >> 0004.9AE1.6AB4`.
* **Couches 3 à 7 (Grisées) :** Un switch L2 n'inspecte **ni** l'adresse IP, **ni** les segments/données applicatives. Il ne modifie aucun champ de l'en-tête Ethernet.
* **Out Layers (Sortie) :**
  * **Layer 2 :** Conservation à l'identique des adresses MAC source et destination.
  * **Layer 1 (`Port(s): FastEthernet0/2`) :** Réémission électrique de la trame vers **PC1**.

---

### 1.3 Désencapsulation et Réponse ICMP au niveau de l'Hôte

À l'arrivée sur **PC1**, l'équipement est le destinataire final. Il remonte donc jusqu'à la **Couche 3 (Réseau)** :

![Inspection PDU PC1](captures/OSI-etapes-2.jpeg)

1. **Phase de Réception (`In Layers`) :**
   * **Layer 1 (`FastEthernet0`) :** Réception physique de la trame.
   * **Layer 2 (`Ethernet II`) :** Vérification que la MAC destination (`0004.9AE1.6AB4`) correspond à sa carte réseau, puis retrait de l'en-tête L2.
   * **Layer 3 (`IP Header` + `ICMP`) :**
     * `Src. IP: 192.168.1.10` | `Dest. IP: 192.168.1.20`
     * `ICMP Message Type: 8` (**Echo Request** — requête de ping).
2. **Phase de Réponse (`Out Layers`) :**
   * **Layer 3 (`IP Header` + `ICMP`) :** PC1 inverse les adresses IP (`Src: 192.168.1.20`, `Dest: 192.168.1.10`) et génère un message **ICMP Type 0** (**Echo Reply**).
   * **Layer 2 (`Ethernet II`) :** Encapsulation dans une nouvelle trame Ethernet avec inversion des adresses MAC (`0004.9AE1.6AB4 >> 0003.E476.5B08`).
   * **Layer 1 (`FastEthernet0`) :** Transmission sur le support physique vers `Switch0`, puis `PC0`.

> **Note technique :** Les couches 4 à 7 restent inactives car **ICMP** est un protocole de contrôle directement encapsulé dans IPv4 (Protocole IP n°1), sans recours aux ports TCP/UDP.

---

## 🔀 Partie 2 : Routage Inter-Réseaux & Résolution ARP

Dans la seconde topologie, **PC2** (`192.168.11.10`) communique avec **PC4** (`192.168.12.10`) en mode Simulation. Comme les masques sont en `/24`, PC2 détecte que PC4 appartient à un réseau distant et sollicite sa passerelle par défaut (`192.168.11.1`).

![Simulation Inter-Réseaux](captures/OSI_couches_internet.jpeg)

### 2.1 Analyse de la Table de Routage (`Router0`)

Sur `Router0`, la sauvegarde de la configuration (`do wr`) et l'exécution de `show ip route` confirment que les deux sous-réseaux sont directement connectés :

![Table de Routage Router0](captures/route_defaut.jpeg)

```text
Router#show ip route
Gateway of last resort is not set

      192.168.11.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.11.0/24 is directly connected, GigabitEthernet0/0/0
L        192.168.11.1/32 is directly connected, GigabitEthernet0/0/0
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.12.0/24 is directly connected, GigabitEthernet0/0/1
L        192.168.12.1/32 is directly connected, GigabitEthernet0/0/1
```

* **`C` (*Connected*) :** Indique les réseaux directement attachés aux interfaces physiques du routeur.
* **`L` (*Local*) :** Indique l'adresse IP exacte (`/32`) configurée sur chaque interface locale du routeur.

---

### 2.2 Analyse du Cache ARP du Routeur

Pour acheminer les paquets IP vers les trames Ethernet appropriées, `Router0` maintient une table de correspondance **IPv4** $\leftrightarrow$ **Adresse MAC** consultable via `show arp` :

![Table ARP Router0](captures/table_arp.jpeg)

```text
Router#show arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.11.1             -   0001.C7EE.6D01  ARPA   GigabitEthernet0/0/0
Internet  192.168.11.10            3   00D0.58E0.58CC  ARPA   GigabitEthernet0/0/0
Internet  192.168.11.20            3   0030.A37A.D4CC  ARPA   GigabitEthernet0/0/0
Internet  192.168.12.1             -   0001.C7EE.6D02  ARPA   GigabitEthernet0/0/1
Internet  192.168.12.10            3   000A.F3B2.AB16  ARPA   GigabitEthernet0/0/1
Internet  192.168.12.20            3   000A.413B.23AD  ARPA   GigabitEthernet0/0/1
```

* Les entrées avec `Age = -` correspondent aux interfaces propres du routeur (`Gig0/0/0` et `Gig0/0/1`).
* Les entrées avec `Age = 3` (minutes) représentent les hôtes dynamiquement résolus par requêtes/réponses **ARP** lors des échanges ICMP.

---

### 2.3 Cheminement d'un Paquet Inter-Réseaux (`PC2` $\rightarrow$ `PC4`)

Contrairement à la commutation L2, **le routage réécrit l'en-tête de couche 2 à chaque saut (*hop-by-hop*) tout en préservant les adresses IP source et destination de bout en bout** :

1. **Tronçon 1 (`PC2` $\rightarrow$ `Switch1` $\rightarrow$ `Router0`) :**
   * **IP :** `192.168.11.10` $\rightarrow$ `192.168.12.10`
   * **MAC :** `00D0.58E0.58CC` (`PC2`) $\rightarrow$ `0001.C7EE.6D01` (`Router0 Gig0/0/0`)
2. **Traitement par `Router0` :**
   * Désencapsulation Ethernet II, décrémentation du **TTL** (*Time To Live*), consultation de la table de routage (sortie par `Gig0/0/1`), et consultation du cache ARP pour obtenir la MAC de `192.168.12.10`.
3. **Tronçon 2 (`Router0` $\rightarrow$ `Switch2` $\rightarrow$ `PC4`) :**
   * **IP :** `192.168.11.10` $\rightarrow$ `192.168.12.10` *(inchangées)*
   * **MAC :** `0001.C7EE.6D02` (`Router0 Gig0/0/1`) $\rightarrow$ `000A.F3B2.AB16` (`PC4`)

---

## 🛡️ Perspective Sécurité Réseau (Focus Ingénierie)

L'étude fine des couches 2 et 3 met en évidence plusieurs vecteurs d'attaque classiques sur les réseaux locaux et les contre-mesures associées :

| Protocole / Couche | Vulnérabilité Associée | Contre-Mesure Cisco IOS Recommandée |
| :--- | :--- | :--- |
| **Table MAC (Layer 2)** | **MAC Flooding** (saturation de la table CAM forçant le switch en mode *fail-open* / hub) | Activation de **Port Security** (`switchport port-security`) avec limitation du nombre d'adresses MAC par port. |
| **ARP (Layer 2/3)** | **ARP Spoofing / Poisoning** (usurpation de la passerelle `192.168.11.1` pour attaque *Man-in-the-Middle*) | Déploiement de **DAI** (*Dynamic ARP Inspection*) couplé au **DHCP Snooping**. |
| **ICMP (Layer 3)** | **Reconnaissance réseau / Ping Sweep / ICMP Flood** | Filtrage sélectif via **ACLs** (*Access Control Lists*) étendues en périphérie ou sur les interfaces du routeur. |

---

## 📂 Structure du Dépôt GitHub

Pour que toutes les images s'affichent correctement sur GitHub, organise ton dépôt selon l'arborescence suivante :

```text
Encapsulation_&_ARP/
├── README.md                                  # Documentation technique complète du laboratoire
├── topologie.pkt                              # Fichier projet Cisco Packet Tracer
└── captures/
    ├── Topologie_activation_interfaces.jpeg   # Vue logique multi-réseaux et ports actifs
    ├── Table_MAC@.jpeg                        # Sortie CLI : show mac address-table sur Switch0
    ├── topologie1_pc0(switch-pc).jpeg         # Configuration IPv4 statique de PC0
    ├── topologie1_pc1(switch-pc).jpeg         # Configuration IPv4 statique de PC1
    ├── OSI-etapes.jpeg                        # Inspection PDU OSI sur Switch0 (Couches 1 & 2)
    ├── OSI-etapes-2.jpeg                      # Inspection PDU OSI sur PC1 (ICMP Type 8 -> Type 0)
    ├── OSI_couches_internet.jpeg              # Topologie complète multi-réseaux en mode Simulation
    ├── topologie2_pc2(switch-pc).jpeg         # Configuration IPv4 statique de PC2
    ├── route_defaut.jpeg                      # Sortie CLI : show ip route sur Router0
    └── table_arp.jpeg                         # Sortie CLI : show arp sur Router0
```

---

*Document rédigé et structuré par **SAHIB MOAD** — Ingénieur en Génie Informatique (Réseaux & Sécurité)*