# RUTM50 + Bbox Ultym / B&YOU — secours 5G et couplage

Guide de couplage d'un routeur 5G **Teltonika RUTM50** avec une **Bbox Ultym** (Bouygues Telecom) ou une box **B&YOU Pure fibre** : secours automatique en 5G, architectures possibles, configuration RutOS, tests, dépannage et limites connues.

> **Statut : guide documentaire, non validé sur banc de test.**
> Les informations proviennent de la documentation constructeur (Teltonika), de pages commerciales Bouygues Telecom et de retours d'utilisateurs (forums). Chaque affirmation est marquée par un niveau de confiance (voir ci-dessous). Dernière vérification documentaire : **20 décembre 2026**.

---

## Table des matières

1. [Légende des niveaux de confiance](#1-légende-des-niveaux-de-confiance)
2. [Objectif et périmètre](#2-objectif-et-périmètre)
3. [Clarifications préalables : Ultym, B&YOU, Bbox](#3-clarifications-préalables--ultym-byou-bbox)
4. [Matériel concerné](#4-matériel-concerné)
5. [Contraintes qui structurent le projet](#5-contraintes-qui-structurent-le-projet)
6. [Choisir une architecture](#6-choisir-une-architecture)
7. [Architecture A — RUTM50 derrière la Bbox (recommandée)](#7-architecture-a--rutm50-derrière-la-bbox-recommandée)
8. [Architecture B — RUTM50 à la place de la Bbox (avancée)](#8-architecture-b--rutm50-à-la-place-de-la-bbox-avancée)
9. [Configuration du secours 5G (failover)](#9-configuration-du-secours-5g-failover)
10. [Carte SIM et réglages mobiles](#10-carte-sim-et-réglages-mobiles)
11. [Wi-Fi, TV et téléphonie](#11-wi-fi-tv-et-téléphonie)
12. [IPv6](#12-ipv6)
13. [Sécurité](#13-sécurité)
14. [Plan de test et recette](#14-plan-de-test-et-recette)
15. [Dépannage](#15-dépannage)
16. [Sauvegarde et restauration](#16-sauvegarde-et-restauration)
17. [Points non vérifiés et limites connues](#17-points-non-vérifiés-et-limites-connues)
18. [Sources](#18-sources)
19. [Contribuer](#19-contribuer)
20. [Licence et avertissement](#20-licence-et-avertissement)

---

## 1. Légende des niveaux de confiance

| Marqueur | Signification |
|---|---|
| ✅ **Documenté** | Source constructeur ou opérateur (fiche technique, wiki Teltonika, page Bouygues Telecom). |
| 🟡 **Rapporté** | Retour d'utilisateurs sur des forums (lafibre.info, bbox-mag.fr, etc.). Plausible, non garanti, peut dépendre du firmware ou de la ligne. |
| ⚠️ **À valider** | Déduction, procédure générique OpenWrt/RutOS ou point sur lequel les sources divergent. À tester sur votre installation avant de s'y fier. |

---

## 2. Objectif et périmètre

**Objectif :** conserver une connexion Internet quand la fibre ou la Bbox tombe, en basculant automatiquement sur un lien 5G fourni par le RUTM50, puis revenir sur la fibre quand elle est rétablie.

**Ce que couvre ce guide :**

- deux architectures de raccordement et leurs compromis ;
- la configuration RutOS du RUTM50 (WAN, mobile, failover) ;
- les points d'attention propres aux Bbox Wi-Fi 7 (pas de mode bridge, IPv6, TV) ;
- une procédure de test et un tableau de dépannage.

**Ce qu'il ne couvre pas :**

- le choix d'un forfait mobile précis ;
- l'optimisation radio (antennes externes, orientation) au-delà des principes de base ;
- le remplacement complet de la Bbox avec conservation de la TV et de la téléphonie (voir §8, non résolu de façon fiable dans les sources consultées).

---

## 3. Clarifications préalables : Ultym, B&YOU, Bbox

La demande initiale associe « Bbox Ultym » et « B&You ». Ce sont deux familles distinctes de l'offre Bouygues Telecom :

| Famille | Offres | Engagement | Remarques |
|---|---|---|---|
| **Bbox** (engagée) | Fit, Must, **Ultym** | 12 mois ✅ | Ultym : jusqu'à 8 Gb/s, Wi-Fi 7, décodeur TV 4K inclus. Prix indicatif constaté en décembre 2026 : à partir de 45,99 €/mois. |
| **B&YOU** (sans engagement) | **Pure fibre**, **Pure fibre Plus** | Aucun ✅ | Internet seul, sans TV ni téléphonie fixe. Pure fibre : jusqu'à 2 Gb/s descendant, 900 Mb/s montant, ~24,99 €/mois. Pure fibre Plus : jusqu'à 8 Gb/s (XGS-PON si la ligne est éligible), ~27 €/mois (26,99 € en mai 2026, 27,99 € selon un comparateur de décembre 2026). |

Les prix sont **indicatifs** et changent fréquemment : vérifiez sur bouyguestelecom.fr avant toute décision.

Conséquence pour ce guide : une « Bbox Ultym chez B&You » n'existe pas en tant que telle. Les deux familles s'appuient sur une Bbox Wi-Fi 7 et sur le même réseau fibre Bouygues ; la procédure ci-dessous s'applique donc *a priori* aux deux 🟡, mais les menus de l'interface d'administration peuvent différer d'un modèle à l'autre. Les différences qui comptent vraiment sont : la présence ou non d'un décodeur TV et d'une ligne téléphonique (Ultym) et le débit maximal.

---

## 4. Matériel concerné

### 4.1 Teltonika RUTM50

| Caractéristique | Valeur | Niveau |
|---|---|---|
| Cellulaire | 5G sub-6 GHz, SA et NSA, jusqu'à ~3,4 Gb/s descendant | ✅ |
| SIM | 2 emplacements Mini-SIM (2FF), bascule automatique entre SIM | ✅ |
| eSIM | Non indiquée sur la fiche d'un revendeur consulté (le RUTC50, autre modèle, en propose selon la référence) | ⚠️ |
| Ethernet | 5 ports RJ45 10/100/1000 : 1 WAN (configurable en LAN) + 4 LAN | ✅ |
| Port SFP | **Aucun** | ✅ |
| Wi-Fi | 802.11 b/g/n/ac Wave 2 (**Wi-Fi 5**), double bande, jusqu'à 867 Mb/s | ✅ |
| Antennes | 4 × SMA (mobile), 2 × RP-SMA (Wi-Fi), 1 × SMA (GNSS) | ✅ |
| Alimentation | Connecteur industriel 4 broches, 9–50 V DC | ✅ |
| Logiciel | RutOS (base OpenWrt) : failover, load balancing, VLAN, VPN, SQM, quota mobile | ✅ |

Points à retenir : le débit filaire est **limité à 1 Gb/s** par port, et le routage/NAT à plein débit n'est pas chiffré dans les documents consultés. Mesurez-le (§14) avant de lui confier un lien fibre rapide.

### 4.2 Bbox Ultym / B&YOU

- Bbox Wi-Fi 7 ; la page d'administration est accessible à `https://mabbox.bytel.fr` ou `192.168.1.254` 🟡.
- Pas de mode bridge (voir §5.1).
- Les offres B&YOU Pure fibre n'incluent pas de décodeur TV ni de téléphonie ✅.

---

## 5. Contraintes qui structurent le projet

### 5.1 Pas de mode bridge sur la Bbox

Un modérateur du forum bbox-mag.fr indique que le mode bridge est exclu d'office des évolutions envisagées pour la Bbox distribuée avec l'offre Ultym 🟡. Il n'est donc pas possible de « neutraliser » la Bbox pour que le RUTM50 reçoive directement l'adresse IP publique tout en gardant la Bbox en place.

Le palliatif habituel est la **DMZ** : la Bbox transfère tout le trafic entrant non sollicité vers le RUTM50.

**Important :** la DMZ **ne supprime pas le double NAT**. La Bbox continue de traduire les adresses ; la DMZ évite seulement de redéclarer chaque redirection de port sur la Bbox. Des utilisateurs relèvent d'ailleurs que DMZ et double NAT sont « très proches » 🟡. Pour du simple secours Internet, c'est sans conséquence ; pour de l'hébergement ou du jeu avec ports ouverts, cela compte.

### 5.2 Plafond de débit : 1 Gb/s

Le RUTM50 n'a que des ports Gigabit. Avec une offre à 2 ou 8 Gb/s, le RUTM50 placé en routeur principal plafonne à 1 Gb/s au mieux, et probablement moins en NAT + pare-feu (CPU modeste, non documenté). Si vous exploitez réellement plus d'1 Gb/s, ce matériel n'est pas adapté au rôle de routeur principal.

### 5.3 Pas de port SFP

Remplacer la Bbox par le RUTM50 suppose un **ONT externe** à sortie RJ45 (voir §8).

### 5.4 Un lien « actif » n'est pas un lien « qui fonctionne »

Dans l'architecture A, le port WAN du RUTM50 reste « up » même quand la fibre ou la Bbox n'a plus d'accès Internet. Un failover basé sur l'état du lien ne basculerait jamais : il faut une **vérification par ping vers des hôtes extérieurs** (§9).

### 5.5 5G et adressage

Un accès mobile est fréquemment derrière un CGNAT (adresse partagée), ce qui empêche les connexions entrantes ⚠️. Vérifiez en comparant l'adresse WAN affichée par RutOS et l'adresse publique vue d'un site tiers (§10).

---

## 6. Choisir une architecture

| Critère | **A — derrière la Bbox (DMZ)** | **B — remplace la Bbox (ONT externe)** |
|---|---|---|
| Difficulté | Faible | Élevée |
| Bbox conservée | Oui | Non (ONT Bouygues à la place) |
| TV / téléphonie Ultym | Conservées (décodeur sur la Bbox) | Perdues ou très difficiles à conserver 🟡 |
| Double NAT | Oui | Non |
| Prérequis opérateur | Aucun | Demande d'ONT externe à Bouygues |
| Débit max | 1 Gb/s (port RUTM50) | 1 Gb/s (port RUTM50) |
| IPv6 | Limité par la Bbox 🟡 | Possible (DHCPv6-PD) 🟡 |
| Risque de panne de ligne | Faible | Moyen (réglages VLAN/DHCP fins) |

**Recommandation : architecture A**, sauf besoin précis d'éliminer la Bbox. Pour une Ultym, l'architecture B fait perdre le bénéfice de la TV incluse.

---

## 7. Architecture A — RUTM50 derrière la Bbox (recommandée)

### 7.1 Schéma

```
                  Fibre (réseau Bouygues)
                          |
                  +-------+--------+
                  |   Bbox Ultym   |-----[Ethernet]----- Décodeur TV
                  | 192.168.1.254  |
                  +-------+--------+
                          | Ethernet (port LAN de la Bbox)
                          | (RUTM50 en DMZ de la Bbox)
                  +-------+--------+
   Antennes 5G ---|     RUTM50     |--- Wi-Fi 5 (ou point d'accès externe)
   SIM 1 / SIM 2  | WAN1: Ethernet |
                  | WAN2: 5G       |
                  +-------+--------+
                          | LAN 192.168.50.0/24
                  Postes, NAS, Wi-Fi, etc.
```

Sens du failover : **WAN1 Ethernet (fibre via Bbox)** prioritaire ; **WAN2 mobile (5G)** en secours.

### 7.2 Plan d'adressage

| Réseau | Plage | Remarque |
|---|---|---|
| LAN de la Bbox | `192.168.1.0/24` (Bbox en `192.168.1.254`) | Valeur par défaut constatée 🟡 |
| LAN du RUTM50 | `192.168.50.0/24` (exemple) | **Doit être différent** de celui de la Bbox |
| WAN Ethernet du RUTM50 | DHCP de la Bbox, bail réservé | Cette adresse sert de cible à la DMZ |

L'adresse LAN par défaut du RUTM50 est indiquée sur l'étiquette de l'appareil et dans le guide de démarrage rapide ; elle peut valoir `192.168.1.1`, qui **entre en conflit** avec le réseau de la Bbox. Changez-la dès la première configuration, en étant connecté en direct (voir ci-dessous).

### 7.3 Étapes

**Étape 1 — Préparer le RUTM50 (hors Bbox).**

1. Brancher les antennes mobiles (4 × SMA) et Wi-Fi (2 × RP-SMA), insérer la SIM dans l'emplacement SIM1, puis alimenter l'appareil.
2. Se connecter à son interface web depuis un poste branché sur un port LAN (adresse et mot de passe : étiquette de l'appareil ou guide de démarrage).
3. Définir un mot de passe d'administration robuste et mettre à jour le firmware (page *System*).
4. Dérouler l'assistant de configuration (*Setup Wizard*) pour le LAN, le mobile et le Wi-Fi ✅, ou utiliser les pages *Network → LAN* et *Network → Mobile*.
5. Passer le LAN du RUTM50 en `192.168.50.1/24` (exemple) et vérifier que le DHCP LAN est actif.

**Étape 2 — Raccorder à la Bbox.**

1. Relier le **port WAN** du RUTM50 à un port **LAN** de la Bbox. Préférer un port 1 Gb/s ou plus ; le RUTM50 ne dépassera pas 1 Gb/s.
2. Dans *Network → WAN* (RutOS), vérifier que l'interface Ethernet WAN est en **DHCP** et obtient une adresse du réseau de la Bbox.

**Étape 3 — Réglages côté Bbox.**

1. Ouvrir `https://mabbox.bytel.fr` (ou `192.168.1.254`). Si le nom ne résout pas quand un autre routeur fait le DNS, ajouter une entrée `192.168.1.254 mabbox.bytel.fr` dans le fichier hosts 🟡.
2. Réserver une adresse DHCP fixe pour l'adresse MAC du port WAN du RUTM50 (bail statique).
3. Configurer la **DMZ** vers cette adresse. Le libellé et l'emplacement du menu (pare-feu, NAT/PAT) varient selon la version de firmware : ⚠️ à repérer dans votre interface.
4. Facultatif : désactiver le Wi-Fi de la Bbox si les clients Wi-Fi passent par le RUTM50 (voir §11).

**Étape 4 — Configurer le failover.** Voir §9.

**Étape 5 — Recette.** Voir §14.

---

## 8. Architecture B — RUTM50 à la place de la Bbox (avancée)

> ⚠️ Cette architecture n'est **pas recommandée** pour une Bbox Ultym (perte de la TV incluse). Elle est décrite pour être complet. Elle repose presque entièrement sur des retours d'utilisateurs 🟡.

### 8.1 Prérequis

- **Un ONT externe** fourni par Bouygues Telecom. D'après un modérateur du forum bbox-mag.fr, la demande se fait via le chat de l'application ou le 1064, en précisant qu'on veut raccorder son propre routeur 🟡. Des utilisateurs mentionnent un Nokia XS-010X-Q (XGS-PON) appartenant à Bouygues 🟡. La disponibilité et les conditions dépendent de Bouygues : à confirmer avec l'opérateur.
- Le RUTM50 ne possède **pas de port SFP** : l'ONT doit avoir une sortie RJ45. ⚠️ La vitesse négociée entre l'ONT et un port Gigabit n'est pas documentée dans les sources consultées.
- Accepter de perdre la TV et la téléphonie fixe de l'Ultym, ou de maintenir la Bbox en parallèle. Les retours disent que personne n'aurait récemment fait fonctionner le décodeur TV via un ONT externe sans conserver le routeur Bouygues dans la chaîne 🟡.

### 8.2 Paramètres de connexion rapportés par les utilisateurs 🟡

| Paramètre | Valeur rapportée |
|---|---|
| VLAN | **100** (étiqueté 802.1Q sur le port relié à l'ONT) |
| IPv4 | DHCP sur le VLAN 100 |
| DHCP option 60 (vendor class) | `BYGTELIAD` (hexadécimal : `42594754454c494144`) |
| Priorité / CoS | **6** pour la plupart des retours ; un utilisateur indique que la priorité 0 a posé problème sur un autre routeur, un autre qu'un changement de priorité a résolu son cas : à tester ⚠️ |
| Adresse MAC | Clonage de l'adresse MAC de la Bbox, mentionné dans plusieurs configurations ; pas systématiquement indispensable ⚠️ |
| IPv6 | DHCPv6 avec demande de préfixe (voir §12) |

### 8.3 Correspondance avec RutOS

RutOS (base OpenWrt) expose, dans les réglages avancés d'une interface en DHCP, les champs suivants ✅ (constatés sur la documentation Teltonika et sur une interface RUTX50 ; à confirmer sur votre RUTM50) :

- *Client ID to send when requesting DHCP*
- *Vendor class to send when requesting DHCP* → c'est ici qu'on saisit `BYGTELIAD`
- *Override MAC address* → clonage de la MAC de la Bbox

Le VLAN 100 étiqueté sur le port WAN se règle dans *Network → VLAN*, ou en SSH via UCI. Le wiki Teltonika propose un exemple « VLAN: Tag-Based configuration » ✅, mais **aucune procédure spécifique à Bouygues**.

Exemple UCI de référence, tiré d'une configuration OpenWrt rapportée sur lafibre.info 🟡, **à adapter** (nom du port physique, adresse MAC) et à ne pas appliquer à l'aveugle sur RutOS ⚠️ :

```sh
# Identifier d'abord le port WAN physique et la configuration en place
uci show network | grep -E "wan|device"
ip link

# Exemple d'après OpenWrt (à adapter) :
# config device
#     option type '8021q'
#     option ifname '<PORT_WAN_PHYSIQUE>'
#     option vid '100'
#     option name 'wan_100'
#     option macaddr '<MAC_DE_LA_BBOX>'      # si clonage nécessaire
#     list egress_qos_mapping '6:6'          # priorité 6 (à tester)
#
# config interface 'wan'
#     option device 'wan_100'
#     option proto 'dhcp'
#     option vendorid 'BYGTELIAD'
#
# config interface 'wan6'
#     option device 'wan_100'
#     option proto 'dhcpv6'
#     option reqaddress 'try'
#     option reqprefix 'auto'
```

Avant toute modification en SSH : **sauvegardez la configuration** (§16) et gardez un accès local de secours (réinitialisation matérielle possible).

### 8.4 Pièges signalés

- Plusieurs utilisateurs obtiennent la synchronisation mais pas d'adresse IPv4 : vérifier VLAN, option 60, clonage MAC et priorité 🟡.
- Un utilisateur ne parvient plus à réutiliser son ONT après un premier essai raté 🟡. Comptez avec un délai de reprise et prévoyez une solution de repli (remettre la Bbox).
- Le plafond de 1 Gb/s s'applique (§5.2).

---

## 9. Configuration du secours 5G (failover)

> Les noms de menus de RutOS évoluent entre versions. La documentation Teltonika range *Failover* sous *Network* pour le RUTM50 ✅ ; sur certaines versions, la fonction est intégrée à la page *WAN* ou fournie par un paquet à installer depuis *System → Package Manager* (cas indiqué pour le RUTC50) ⚠️.

### 9.1 Principe

- Le RUTM50 gère plusieurs WAN : Ethernet, mobile, Wi-Fi WAN. Les priorités se règlent par la **métrique** de chaque interface (plus petite = prioritaire) ✅.
- Le **failover** et le **load balancing** ne peuvent pas être utilisés en même temps ✅. Pour un secours, choisir *Failover*.

### 9.2 Réglages recommandés

| Élément | Réglage | Niveau |
|---|---|---|
| WAN Ethernet | Métrique basse (ex. 1), failover activé | ✅ |
| WAN mobile | Métrique plus haute (ex. 5), failover activé | ✅ |
| Méthode de vérification | **Ping** vers des hôtes extérieurs, et non simple état du lien | ⚠️ |
| Hôtes de test | Au moins deux hôtes indépendants, ex. `1.1.1.1` et `9.9.9.9` | ⚠️ |
| Intervalle / délai / nombre d'échecs | Compromis entre réactivité et faux positifs (ex. 10 s, délai 3 s, 3 échecs) | ⚠️ |
| Retour sur la fibre | Activer la récupération automatique après quelques succès consécutifs | ⚠️ |
| SIM | Utiliser SIM1 en principal ; la SIM2 reste en secours de la SIM1 | ✅ |

Les noms et valeurs exacts des champs (intervalle, délai, seuils) dépendent du firmware ; relevez-les sur votre interface.

### 9.3 Limiter la consommation de données mobiles

Quand le lien 5G est actif, tout le réseau bascule dessus : mises à jour, sauvegardes cloud, flux vidéo. Le RUTM50 offre un **contrôle de quota mobile** (limite de données, période, alerte) ✅ et des règles de pare-feu / mise en forme du trafic ✅. Définissez un plafond cohérent avec votre forfait et envisagez de bloquer les gros consommateurs quand le WAN mobile est actif.

---

## 10. Carte SIM et réglages mobiles

### 10.1 Choix de la SIM

- Format **Mini-SIM (2FF)** : un adaptateur est souvent nécessaire ✅.
- Vérifiez dans les conditions de votre forfait les règles sur l'usage en routeur ou en partage de connexion, ainsi que les éventuelles limites de débit ⚠️.
- Une SIM d'un autre opérateur que Bouygues peut offrir une couverture différente de celle de la fibre ; pour un secours, la **diversité d'opérateur** est un avantage, mais cela dépend de votre couverture locale.

### 10.2 APN

Une SIM Bouygues charge normalement ses paramètres automatiquement 🟡. Si la saisie manuelle est nécessaire sur un routeur tiers, des sources tierces citent l'APN `mmsbouygtel.com` (type `default,mms,supl`, authentification aucune, MCC 208 / MNC 20) 🟡 : à vérifier auprès de l'opérateur, ces valeurs étant publiées pour des téléphones.

Dans RutOS : *Network → Mobile* (ou *WAN → interface mobile*), saisir APN, PIN éventuel, puis vérifier l'état de l'enregistrement réseau (*Status → Mobile* selon version).

### 10.3 Qualité du signal

Repères généraux (indicatifs, valables pour la LTE/5G NR) ⚠️ :

| RSRP | Qualité |
|---|---|
| > −90 dBm | bonne |
| −90 à −105 dBm | moyenne |
| < −105 dBm | faible, envisager des antennes externes |

Placez le routeur près d'une fenêtre, éloigné des masses métalliques, avec les 4 antennes mobiles dégagées.

### 10.4 Vérifier le CGNAT

1. Relever l'adresse IP WAN du lien mobile dans RutOS.
2. Depuis un client forcé sur la 5G (fibre débranchée), consulter une adresse publique (ex. `https://api.ipify.org`).
3. Si les deux adresses diffèrent, ou si l'adresse WAN est dans `100.64.0.0/10` ou une plage privée, vous êtes en CGNAT : pas de connexion entrante directe. Pour l'accès à distance, passer par un VPN sortant (RutOS propose OpenVPN, WireGuard, IPsec : voir la section VPN du manuel).

---

## 11. Wi-Fi, TV et téléphonie

**Wi-Fi.** Le RUTM50 est en Wi-Fi 5, la Bbox en Wi-Fi 7 ✅. Les clients connectés au Wi-Fi de la Bbox sont **derrière la Bbox** et ne bénéficient donc pas du secours 5G : seuls les appareils sur le LAN du RUTM50 basculent. Trois options :

1. Utiliser le Wi-Fi 5 du RUTM50 : simple, avec un débit moindre.
2. Désactiver le Wi-Fi de la Bbox et relier un **point d'accès Wi-Fi 7 externe** en mode AP au LAN du RUTM50 : meilleur débit, matériel supplémentaire.
3. Garder le Wi-Fi de la Bbox pour les appareils non critiques : ces appareils n'ont pas de secours.

**TV (Ultym).** Le décodeur reste branché sur la Bbox et fonctionne comme avant. Il **ne bénéficie pas du secours 5G** : en cas de panne de la fibre, la TV Bbox est indisponible. La TV via application (b.tv multi-écrans) passe, elle, par Internet et peut basculer si l'appareil est sur le LAN du RUTM50 ⚠️.

**Téléphonie fixe (Ultym).** La ligne reste sur la Bbox ; pas de secours 5G.

---

## 12. IPv6

Plusieurs fils de discussion indiquent que la **délégation de préfixe IPv6 est problématique derrière la Bbox Wi-Fi 7 / Ultym** 🟡 : préfixe attribué mais trafic retour absent, nombre de préfixes délégables limité (« 3 /64 » selon un message), comportement qui régresse après certaines coupures de courant.

Recommandation pratique pour l'architecture A :

1. Par défaut, **utiliser IPv4 uniquement** côté LAN du RUTM50 pour éviter des pannes difficiles à diagnostiquer.
2. Si vous voulez tester l'IPv6, le faire de façon isolée, avec un test de bout en bout (ping et connexion TCP/443 vers l'extérieur depuis un client du LAN), et être prêt à revenir en IPv4 seul.
3. En architecture B, l'IPv6 passe par une demande DHCPv6 de préfixe côté RUTM50 🟡 ; aucune procédure RutOS validée n'est fournie ici.

Le comportement de l'IPv6 sur le lien 5G dépend de l'opérateur de la SIM : à tester ⚠️.

---

## 13. Sécurité

- **DMZ = exposition totale du RUTM50 à Internet** (architecture A). Vérifier que le pare-feu du RUTM50 refuse le trafic entrant par défaut sur le WAN ✅ (comportement standard à confirmer) et **désactiver l'accès à l'administration depuis le WAN** (HTTP, HTTPS, SSH).
- Changer tous les mots de passe par défaut, activer HTTPS pour l'interface, préférer l'authentification SSH par clé.
- Maintenir le firmware à jour et lire les notes de version avant mise à jour.
- Ne pas exposer de services directement sur la 5G ; privilégier un VPN.
- Ne jamais publier dans ce dépôt de sauvegarde de configuration, de clé, de mot de passe, de numéro de série ou d'adresse MAC réelle (voir §16 et `.gitignore`).

---

## 14. Plan de test et recette

### 14.1 Avant de brancher

| Test | Attendu |
|---|---|
| Accès à l'interface RutOS depuis le LAN | OK |
| Enregistrement 5G (SIM1) | Réseau détecté, signal affiché, IP mobile obtenue |
| Mot de passe et firmware | Modifiés / à jour |

### 14.2 Après raccordement à la Bbox

| Test | Attendu |
|---|---|
| Le WAN Ethernet reçoit une IP de la Bbox | OK |
| Un client du LAN RUTM50 sort sur Internet | OK, via la fibre |
| Mesure de débit (voir ci-dessous) | Noter le résultat comme référence |

### 14.3 Simulation de panne

1. **Panne de la Bbox :** couper l'alimentation de la Bbox. Attendu : bascule sur la 5G après le délai configuré, l'IP publique change.
2. **Panne en amont avec lien Ethernet actif :** bloquer temporairement par règle de pare-feu les pings vers les hôtes de test, ou débrancher la fibre côté Bbox. Attendu : bascule malgré un port WAN « up » (c'est le test qui valide le ping de vérification).
3. **Retour :** rétablir la fibre. Attendu : retour automatique sur le WAN Ethernet.

Surveillance de l'adresse publique pendant les tests, depuis un client du LAN :

```bash
# Linux, macOS, Termux
while true; do date +%T; curl -s --max-time 3 https://api.ipify.org || echo "pas de reponse"; echo; sleep 2; done
```

```powershell
# Windows 11, PowerShell 7
while ($true) {
  Get-Date -Format T
  try { Invoke-RestMethod -Uri https://api.ipify.org -TimeoutSec 3 } catch { "pas de reponse" }
  Start-Sleep -Seconds 2
}
```

### 14.4 Mesure du débit et du plafond du routeur

Avec un serveur `iperf3` sur le LAN du RUTM50 (autre poste) et un client derrière la Bbox, ou avec un test de débit public, comparez :

- débit Bbox seule (sans RUTM50) ;
- débit via le RUTM50 ;
- charge CPU du RUTM50 pendant le test (page d'état RutOS).

Si la charge CPU sature en dessous de 1 Gb/s, le RUTM50 est le goulet d'étranglement : c'est à documenter dans vos résultats.

### 14.5 Fiche de résultats (à copier dans `docs/results.md`)

| Date | Architecture | Firmware RutOS | Débit fibre (↓/↑) | Débit 5G (↓/↑) | Délai de bascule | Délai de retour | Remarques |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

---

## 15. Dépannage

| Symptôme | Causes probables | Vérifications |
|---|---|---|
| Pas d'accès à l'interface RutOS | Conflit d'adresse (LAN du RUTM50 = LAN de la Bbox) | Se connecter en direct sans la Bbox ; changer le LAN du RUTM50 |
| Le WAN Ethernet n'a pas d'IP | Câble sur le mauvais port de la Bbox, DHCP désactivé, mauvaise interface | Vérifier le port WAN du RUTM50, le mode DHCP, les LED |
| Pas de bascule sur la 5G | Vérification par ping absente ou mal réglée, métriques inversées, mobile non activé | Contrôler le mode de vérification, les hôtes de test, les métriques |
| Bascule permanente / « flapping » | Délais trop courts, hôte de test unique ou filtré | Allonger les délais, ajouter un second hôte |
| Pas de retour sur la fibre | Récupération automatique désactivée, ping de test échoue | Vérifier les paramètres de récupération |
| 5G enregistrée mais sans Internet | APN, PIN, forfait sans data, restriction d'usage | Vérifier APN, forfait, essayer la SIM dans un téléphone |
| Débit 5G faible | Signal faible, saturation de cellule, antennes mal placées | Relever RSRP / SINR, déplacer ou ajouter des antennes |
| Redirections de ports inopérantes | Double NAT, CGNAT en 5G | Ajouter la redirection sur la Bbox ET sur le RUTM50 ; en 5G, utiliser un VPN |
| IPv6 : préfixe reçu mais pas de trafic | Défaut connu de la délégation de préfixe de la Bbox | Revenir en IPv4 seul (§12) |
| Architecture B : pas d'IPv4 | VLAN 100, option 60, MAC, priorité | Tester une variable à la fois, avec sauvegarde (§8) |
| TV Bbox coupée en cas de panne | Normal : le décodeur dépend de la Bbox | Voir §11 |

---

## 16. Sauvegarde et restauration

- **RutOS :** exporter la configuration avant chaque modification importante (page *System → Backup*, libellé selon version ✅). Un wiki Teltonika décrit aussi la sauvegarde de configuration ✅.
- **Bbox :** noter les réglages modifiés (bail DHCP, DMZ) ; la Bbox n'offre pas nécessairement d'export complet ⚠️.
- **Réinitialisation matérielle :** le RUTM50 dispose d'un bouton de remise à zéro ✅ ; connaître la procédure avant de travailler en SSH.
- **Dépôt Git :** les sauvegardes contiennent des secrets (mots de passe, clés, parfois identifiants VPN). Ne **jamais** les committer. Le `.gitignore` fourni exclut les motifs courants, mais la discipline reste nécessaire.

---

## 17. Points non vérifiés et limites connues

| Sujet | État |
|---|---|
| Procédure complète sur matériel réel RUTM50 + Bbox Ultym | **Non testée** |
| Menu exact de la DMZ selon modèle de Bbox | À relever sur votre interface |
| Champs exacts de failover dans votre version de RutOS | À relever ; peuvent varier |
| Débit de routage maximal du RUTM50 (NAT + pare-feu) | Non publié dans les sources consultées |
| ONT externe : disponibilité, port de sortie, vitesse négociée avec un port Gigabit | À confirmer auprès de Bouygues |
| Décodeur TV avec ONT externe | Retours négatifs récents 🟡 |
| IPv6 derrière la Bbox Wi-Fi 7 | Problèmes rapportés 🟡 |
| APN et usage routeur de la SIM | À confirmer auprès de l'opérateur de la SIM |
| Différences entre Ultym, Pure fibre et Pure fibre Plus pour l'interface d'administration | Non vérifiées |
| Prix des offres | Variables, à vérifier sur bouyguestelecom.fr |

---

## 18. Sources

Consultées le 20 décembre 2026. Les forums sont des retours d'utilisateurs, pas des sources officielles.

**Teltonika (constructeur)**

- Fiche technique RUTM50 : <https://www.farnell.com/datasheets/4785166.pdf>
- Wiki — configuration examples RUTM50 : <https://wiki.teltonika-networks.com/view/RUTM50_Configuration_Examples>
- Wiki — WAN RUTM50 : <https://wiki.teltonika-networks.com/view/RUTM50_WAN>
- Wiki — DHCP RUTM50 : <https://wiki.teltonika-networks.com/view/RUTM50_DHCP>
- Wiki — Network section RUTM50 : <https://wiki.teltonika-networks.com/view/RUTM50_Network_section>
- Wiki — Failover (RUTC50, fonctionnement générique) : <https://wiki.teltonika-networks.com/view/RUTC50_Failover>
- Wiki — champs DHCP avancés des interfaces (historique de modification) : <https://wiki.teltonika-networks.com/view/Special:MobileDiff/61976>
- Forum Teltonika — interface WAN RUTX50 (champs *Vendor class*, *Client ID*) : <https://community.teltonika.lt/t/rutx50-rutos-7-11-ui-getting-confused/10735>

**Bouygues Telecom et presse spécialisée**

- Bbox ultym : <https://www.bouyguestelecom.fr/offres-internet/bbox-ultym>
- Offres internet : <https://bouyguestelecom.fr/offres-internet>
- Comparatif des offres B&YOU : <https://www.monpetitforfait.com/comparateur-box-internet/offres-internet-byou>
- Hausse de prix B&You Pure Fibre Plus (mai 2026) : <https://www.universfreebox.com/article/594116/la-byou-pure-fibre-plus-a-8-gbit-s-de-bouygues-telecom-voit-son-prix-encore-gonfler>
- Tarifs décembre 2026 (Bbox Ultym, B&YOU) : <https://www.lafibreoptique.fr/modem-bbox-bouygues/>
- XGS-PON sur tout le réseau Bouygues : <https://www.clubic.com/actualite-619321-bouygues-telecom-boucle-le-deploiement-du-xgs-pon-la-super-fibre-optique-sur-toute-la-france.html>
- Paramètres APN : <https://www.bbox-mag.fr/mobiles/parametres-apn-bouygues-telecom/47766931/amp>

**Retours d'utilisateurs (forums)**

- Pas de mode bridge sur la Bbox Ultym : <https://www.bbox-mag.fr/forum/viewtopic.php?p=21871>
- Demande d'ONT externe : <https://www.bbox-mag.fr/forum/viewtopic.php?p=32484>
- Configuration OpenWrt derrière ONT Bouygues (VLAN 100, option 60) : <https://lafibre.info/remplacer-bbox/config-openwrt-derriere-ont-bouygues/msg1162954/>
- VLAN 100 et option 60 `BYGTELIAD` sur un routeur MikroTik : <https://forum.mikrotik.com/t/help-or-documentation-about-bridge-vlan-filtering/166966>
- Remplacement B&You Pure Fibre par un routeur via ONT externe (TV, ONT Nokia) : <https://lafibre.info/remplacer-bbox/remplacement-byou-pure-fibre-par-cloud-gateway-via-ont-externe-en-gpon/msg1156830/>
- Remplacement d'une Bbox par un routeur TP-Link (priorité VLAN, clonage MAC) : <https://lafibre.info/tp-link/remplacement-de-la-bbox-7-par-routeur-er8411/>
- Délégation de préfixe IPv6 sur Bbox Ultym : <https://www.bbox-mag.fr/forum/viewtopic.php?p=32470>
- Délégation de préfixe IPv6 limitée sur Bbox Wi-Fi 7 : <https://www.bbox-mag.fr/forum/viewtopic.php?p=31249>
- Accès à `mabbox.bytel.fr` depuis un LAN tiers : <https://forum.netgate.com/post/826607>
- DMZ et double NAT (discussion générale) : <https://www.nas-forum.com/forum/topic/67018-tuto-rt2600ac-en-dmz-derri%C3%A8re-livebox4/page/2>

---

## 19. Contribuer

Les retours terrain sont l'apport le plus utile : modèle exact de Bbox, version de firmware, version de RutOS, architecture, débits mesurés, délais de bascule, captures des menus (sans identifiants ni adresses MAC). Ouvrez une *issue* ou une *pull request*.

Convention proposée : messages de commit en anglais, documentation en français.

---

## 20. Licence et avertissement

Licence : MIT (voir `LICENSE`).

Ce document est fourni sans garantie. Les modifications de configuration réseau peuvent interrompre votre accès à Internet. Sauvegardez avant d'agir, conservez un accès de secours, et vérifiez les conditions de votre contrat et de votre forfait mobile. Teltonika, RutOS, Bouygues Telecom, Bbox et B&YOU sont des marques de leurs détenteurs respectifs ; ce dépôt n'est affilié à aucun d'eux.
