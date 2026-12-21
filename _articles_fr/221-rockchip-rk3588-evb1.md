---
title: Rockchip RK3588 EVB1 Guide de l'utilisateur complet
description: Rockchip RK3588 EVB1 Guide d'utilisation complet — V1.2, PMIC, MIPI, PCIe, SATA, USB, HDMI, JTAG
excerpt: Rockchip RK3588 EVB1 Guide de l'utilisateur complet
translation_key: 221-rockchip-rk3588-evb1
slug: 221-rockchip-rk3588-evb1
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- EVB1
- matériel
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RK3588 EVB1 Guide de l'utilisateur complet

Référence de la plateforme ArmSoM : c'est le guide du fabricant pour Rockchip RK3588 EVB1, pas un manuel d'utilisation pour une carte ArmSoM. Puissance, connecteurs, boutons, PMIC et assignations de broches se réfèrent à la source EVB1. Vérifier la révision SoC, schématique et de la carte avant d'appliquer quoi que ce soit au matériel ArmSoM. Les exemples utilisent Android, mais aucune version unifiée SDK/BSP ou noyau n'est spécifiée; utilisez le firmware et les outils correspondant au tableau cible réel. Aucune validation matérielle n'a été effectuée. Les caractéristiques du fabricant et les captures d'écran ne sont pas des mesures ArmSoM. Flashing peut écraser les données stockées : sauvegarder et vérifier le firmware d'abord.

Sources: chinois et anglais RK3588 EVB1 Guide de l'utilisateur V1.2. La préface technique, les acronymes et les chapitres 1 à 4 sont conservés intégralement. Les différences de source et les vérifications non résolues sont énumérées à la fin.

Ce guide présente principalement les fonctions de base et les fonctionnalités matérielles, la configuration matérielle multifonctionnelle et les méthodes d'opération de débogage logiciel de RK3588 EVB1. Il vise à aider les débogueurs à utiliser RK3588 EVB1 être plus rapide et plus précis, et être familier avec le développement de puces RK3588 et les solutions d'application.

Version du produit Les versions du produit correspondant à ce document sont les suivantes :

| Nom du produit | Produit version |
| --- | --- |
| RK3588 EVB1 | RK_EVB1_RK3588_LP4XD200P232SD10H1_V10_20210818 |

Acronymes utilisés dans le présent document:

| Abréviation | Signification anglaise | Signification chinoise |
| --- | --- | --- |
| CPU | Groupe central de traitement | Unité centrale de traitement |
| NPU | Groupe du traitement des réseaux neuraux | Processeur de réseaux neuronaux |
| VPU | Groupe du traitement vidéo | Processeur vidéo |
| DDR | Double taux de données | Mémoire vive dynamique synchrone à double débit |
| eMMC | Carte multimédia intégrée | Carte multimédia embarquée (eMMC) |
| eDP | Port d'affichage intégré | Interface embarquée de transmission audio et vidéo numérique |
| HDMI | Interface multimédia haute définition | Interface multimédia haute définition (HDMI) |
| I2C | Circuit inter-intégré | I²C (bus de communication série à deux fils) |
| I2S | Son entre les IC | Bus audio numérique inter-circuits (I²S) |
| PMIC | Gestion de l'énergie IC | Circuit intégré de gestion de l’alimentation |
| LDO | Régulateur linéaire à faible décrochage | Régulateur linéaire à faible chute de tension |
| DCDC | Courant direct à Courant direct | Conversion continu-continu |
| CAN | Réseau de zone de contrôleur | Réseau de contrôleurs (CAN) |
| SARADC | Succession d'approximation Registre Analog to Digital Converter | Convertisseur analogique-numérique à approximations successives (SAR ADC) |
| UART | Récepteur/émetteur universel asynchrone | Émetteur-récepteur asynchrone universel (UART) |
| JTAG | Groupe d ' action conjoint pour les essais | Joint Test Action Group (JTAG) |
| PWM | Modulation de la largeur du pouls | Modulation de largeur d’impulsion (PWM) |
| MIPI | Interface de processeur pour l'industrie mobile | Interface processeur pour l’industrie mobile (MIPI) |
| LVDS | Signalisation différentielle basse tension | Signalisation différentielle à basse tension (LVDS) |
| PMIC | Gestion de l'énergie IC | Circuit intégré de gestion de l’alimentation |
| PMU | Groupe de la gestion de l ' énergie | Unité de gestion de l’alimentation |
| RK/Rockchip | La société Rockchip Electronics Co., Ltd. | Rockchip Electronics Co., Ltd. |
| USB | Bus série universelle | Bus série universel (USB) |
| SATA | Série de pièces jointes de technologie avancée | Serial ATA (SATA) |
| PCIe | Interconnecter Express des composants périphériques | PCI Express (PCIe) |
| RGB | Le mode couleur rouge, vert, bleu; RGB est un standard de couleur dans l'industrie | Rouge, vert et bleu : le modèle colorimétrique RGB est une convention utilisée dans l’industrie. |
| VGA | Vidéographies | Interface vidéo standard pour l’affichage informatique |
| ADB | Pont de débogage Android | Android Debug Bridge (ADB) |
| IR | Radiation infrarouge | Infrarouge |
| SPDIF | Interface numérique Sony/Philips | Interface audio numérique Sony/Philips |
| RTC | Horloge en temps réel | Horloge temps réel (RTC) |
| RGMII | Interface indépendante des médias Gigabit réduite | Reduced Gigabit Media Independent Interface (RGMII) |
| WIFI | Fidélité sans fil | Wi-Fi |
| CIF | Interface caméra | Interface caméra |

## 1 Présentation du système {#1-system-introduction}

### 1.1 RK3588 Introduction {#11-rk3588-introduction}

RK3588 est une puce de processeur d'application de faible puissance et performante. Il intègre 4 Cortex-A76, 4 Cortex-A55 et un coprocesseur NEON indépendant. Convient pour PC ARM, calcul de bord, appareils Internet mobiles personnels et autres produits multimédias. RK3588 a intégré une variété de moteurs matériels intégrés puissants, offrant d'excellentes performances pour les applications haut de gamme. Il prend en charge 8K@60fps H.265 et VP9 décodeur, 8k@30fps H.264 décodeur et 4K@60fps AV1 décodeur; il prend également en charge 8K@30fps H.264 et H.265 encodeur, codeur/décodeur JPEG de haute qualité, préprocesseur d'image dédié et post-processeur. RK3588 possède un GPU 3D intégré entièrement compatible avec OpenGL ES1.1/2.0/3.2, OpenCL 2.2 et Vulkan 1.2. Le moteur matériel 2D spécial avec MMU maximisera les performances d'affichage et offrira une expérience de fonctionnement fluide. RK3588 introduit une nouvelle génération de ISP avec les plus grands pixels 48M entièrement basés sur le matériel. Il met en œuvre de nombreux accélérateurs d'algorithmes, tels que HDR, 3A, LSC, 3DNR, 2DNR, aiguiser, débogage, correction des yeux de poisson, correction gamma, etc. Le NPU intégré dans RK3588 prend en charge le fonctionnement mixte INT4/INT8/INT16/FP16, et la puissance de calcul est jusqu'à 6TOP. De plus, avec sa forte compatibilité, les modèles réseau basés sur une série de cadres tels que TensorFlow/MXNet/PyTorch/Caffe peuvent être facilement convertis. RK3588 possède des interfaces mémoire externes 4 canaux hautes performances (LPDDR4/LPDDR4X/LPDDR5), qui peuvent supporter des systèmes à bande passante haute mémoire, et fournit également un ensemble complet d'interfaces périphériques pour soutenir avec souplesse diverses applications de classe.

### 1.2 Diagramme de bloc de puce RK3588 {#12-rk3588-chip-block-diagram}

![RK3588 EVB1 figure originale — 1](/docs/rockchip-rk3588-evb1/assets/en-p012-figure-01.webp)

Figure 1-1 Diagramme de blocs de puces RK3588

### 1.3 Cadre du système {#13-system-framework}

#### 1.3.1 Schéma du bloc système {#131-system-block-diagram}

RK3588 Le système EVB1 utilise RK3588 comme puce centrale du système, et deux systèmes d'alimentation, RK806-2 double PMIC ou RK806-1 seul PMIC peuvent être sélectionnés. Utilisez LPDDR4X, eMMC, MIPI TX et SATA/PCIe et d'autres interfaces de périphériques externes fonctionnelles pour intégrer une solution stable et produite en masse. Le diagramme détaillé des blocs de système est le suivant:

![RK3588 EVB1 figure originale — 2](/docs/rockchip-rk3588-evb1/assets/en-p013-system-block.webp)

Figure 1-2 Schéma du bloc système RK3588 EVB1

#### 1.3.2 Résumé de la fonction {#132-function-summary}

RK3588 EVB1 comprend les fonctions suivantes:

- Alimentation en courant continu: interface d'alimentation d'adaptateurs DC 12V;

- TYPEC: Une interface TYPEC complète, compatible avec le canal de mise à niveau du micrologiciel système et l'interface de sortie DP1.4;

- USB2.0 HOST0/1: Interface standard USB2.0 bidirectionnelle, peut se connecter à la souris, au disque U, au HUB USB et à d'autres équipements;

- DCPHY MIPI: Supporter deux canaux de 4lanes DPHY MIPI ou deux canaux de 3trio MIPICHHY entrée de signal, accès via une prise 80pin;

- MIPI DPHY: Supporter deux canaux de 4lane ou deux canaux de 2lane entrée de signal MIPI, accès via 80pin socket;

- HDMI2.1 OUT: Deux interfaces standard-A HDMI2.1 OUT, un seul canal peut supporter jusqu'à 8K@60Hz;

- MIPI DPHY0/1 TX: Prise en charge de deux canaux de sortie de signal MIPI 4lane, accès via la ligne FPC;

- VGA OUT: le signal DP converti en sortie VAG

- PCIe Wi-Fi(2T2RWifi6&BT5.0): Le modèle Wi-Fi est AP6275P/AP6275PR3, antenne SMA externe, prise en charge de la fonction Internet sans fil

- Ethernet: Supporter deux canaux ports RJ45 10/100/1000M Ethernet;

- Interface audio: Haut-parleur de soutien, son de sortie d'écouteur, enregistrement MIC unique

- Interface SATA3.0: Deux interface SATA 7pins

- Interface PCIe3.0: Une interface standard PCIex4, utilisée pour étendre les périphériques PCIe;

- Débogue UART: Débogage utilisateur pour afficher les informations LOG; prise en charge de l'interface USB TYPEC et MINI;

- JTAG: interface de débogage du système JTAG;

- Clé système: Inclure la réinitialisation, MASKROM, PWRON, V+/Recover, V-, MENU, bouton ESC;

- SPDIF: Supporter l'interface audio numérique;

- RTC: Utilisation de la puce HYM8563TS, peut être alimenté par carte de développement ou batterie bouton (CR1220-3V)

#### 1.3.3 Interface fonctionnelle {#133-functional-interface}

Tableau 1-1 Interface fonctionnelle PCB Introduction Tableau

| Fonction | utilisables ou non |
| --- | --- |
| LPDDR4x (capacité totale 8GB) | YES |
| eMMC (capacité totale 32GB) | YES |
| Flash SPI | Pas de patch par défaut |
| Entrée DC 12V | YES |
| USB3.0 OTG (1 port) | YES |
| USB2.0 Hôte (2 ports) | YES |
| MIP D/CPHY RX | YES |
| MIP DPHY RX | YES |
| HDMI2.0 RX | YES |
| HDMI2.1 OUTRE (2 ports) | YES |
| DPHY MIPI DSI TX1 (2x4lane) | YES |
| VGA OUTRE | YES |
| BT&PCIe Wifi (2x2 Wifi&BT5.0) | YES |
| Port Ethernet 1000 Mbps 10M/100M/1000M (2 Port) | YES |
| Audio (SPK-MIC-) | YES |
| Interface SATA3.0 (2 ports) | YES |
| Interface PCIe3.0 (4Lane) | YES |
| Débogue UART (TPYEC/MINI USB) | YES |
| Interface JTAG | YES |
| Clé système | YES |
| Clé Maskrom | YES |

#### 1.3.4 Mise en page du module de fonction {#134-function-module-layout}

Schéma de distribution de l'interface fonctionnelle EVB1:

![RK3588 EVB1 figure originale — 3](/docs/rockchip-rk3588-evb1/assets/en-p015-figure-01.webp)

Figure 1-3 Diagramme de distribution de l'interface fonctionnelle EVB1 (avant)

![RK3588 EVB1 figure originale — 4](/docs/rockchip-rk3588-evb1/assets/en-p015-figure-02.webp)

Figure 1-4 Diagramme de distribution de l'interface fonctionnelle EVB1 (retour)

### 1.4 Module {#14-module}

Le kit RK3588 EVB1 comprend les éléments suivants :

- RK3588 EVB1

- Adaptateur d'alimentation, spécification par défaut: entrée 100V AC~240V AC, 50Hz; sortie 12V DC, 3A

- Affichage, spécification: MIPI; taille: 5,5 pouces/écran vertical; résolution: 1080*1920

- Une antenne de connecteur mâle SMA à double bande 2,4G/5G

- Module de caméra monoculaire IMX415

### 1.5 Puissance en marche et hors tension et veille {#15-power-on-and-off-and-standby}

Les méthodes EVB1 d'alimentation, de coupure et de veille sont introduites comme suit:

- Puissance allumée: Utilisez l'alimentation DC 12V, allumez le commutateur d'alimentation principal; attendez pour entrer dans l'interface Android, cela signifie que le firmware par défaut a été démarré avec succès.

- Éteignez : appuyez et maintenez le bouton d'alimentation pendant 6 secondes pour arrêter le système.

- Standby : Appuyez sur le bouton d'alimentation, le système entrera dans l'état de standby de premier niveau. Lorsqu'il n'y a pas de connexion USB OTG, et qu'il n'y a pas d'autre opération (comme l'opération clé), et que le logiciel n'a pas de source Wake_Lock. Après environ 3s, il passera de la réserve de premier niveau à l'état de réserve de deuxième niveau. Le mode veille peut être lancé par le bouton Power.

### 1.6 Mise à niveau du logiciel {#16-firmware-upgrade}

#### 1.6.1 Installation du pilote USB {#161-usb-driver-installation}

Le pilote doit être installé avant que le pilote EVB1 ne soit mis à niveau. Ce qui suit décrit le processus d'installation du pilote sous Windows. Trouvez DriverAssitant_v5.1.1 dans le dossier d'outils fourni, et cliquez sur DriverInstall.exe pour afficher l'interface suivante. Cliquez sur «Installer le pilote» et attendez que l'invite à installer le pilote avec succès. Si l'ancien pilote a été installé, veuillez cliquer sur "Désinstaller le pilote" et réinstaller le pilote.

![RK3588 EVB1 figure originale — 5](/assets/localized/figures/en/4517bf2bb55ded10b633.webp)

Graphique 1-5. Installation réussie du pilote

#### 1.6.2 Méthode de mise à niveau du firmware {#162-firmware-upgrade-method}

Il existe deux façons de mettre à niveau le firmware RK3588 EVB1 :

- Mode de mise à jour de Loader : Avant que le système ne soit activé, SARADC_IN1 doit être maintenu à un niveau bas et le système entrera dans l'état Loader. Les étapes spécifiques sont les suivantes:

1. Connectez le port TYPE_C à l'ordinateur, appuyez et maintenez le bouton V+/REC sur la carte principale.

2. EVB1 est propulsé par 12V. Si elle a été activée, appuyez sur le bouton de réinitialisation.

3. Après que l'outil de programmation montre que -a Le chargeur est trouvé , relâchez le bouton V+/REC. Dans la zone rectangulaire rouge de l'outil, faites un clic droit et choisissez "Configuration Import", puis trouvez le chemin du firmware, et sélectionnez le fichier de configuration

4. L'outil de programmation correspond à la sélection des fichiers Loader, Paramètre, Uboot et autres.

5. Cliquez sur Exécuter pour entrer dans l'état de mise à niveau. Le côté droit de l'outil est la barre d'affichage de progression, qui affiche l'état de progression et de vérification du téléchargement.

![RK3588 EVB1 figure originale — 6](/assets/localized/figures/en/5299183841e28e860a94.webp)

![RK3588 EVB1 figure originale — 7](/docs/rockchip-rk3588-evb1/assets/en-p017-figure-02.webp)

Figure 1-6 Schéma de la mise en oeuvre du mode de programmation du chargeur

- Entrez le mode de mise à jour de MASKROM :

Avant que le système ne soit activé, SARADC_IN0 est faible et entre dans l'état MASKROM. Les étapes spécifiques sont les suivantes:

1. Connectez le port TYPE_C à l'ordinateur, appuyez et maintenez le bouton MASKROM sur la carte.

2. EVB1 est propulsé par 12V. Si elle a été activée, appuyez sur le bouton de réinitialisation.

3. Après que l'outil de programmation montre que -a MASKROM périphérique est trouvé , relâchez le bouton MASKROM. Dans la zone rectangulaire rouge de l'outil, faites un clic droit et choisissez "Configuration d'Import", puis trouvez le chemin du firmware, et sélectionnez le fichier config.cfg

4. L'outil de programmation sélectionne en conséquence Loader, Parameter, Uboot et d'autres fichiers.

5. Cliquez sur Exécuter pour entrer dans l'état de mise à niveau. Le côté droit de l'outil est la barre d'affichage de progression, qui affiche l'état de progression et de vérification du téléchargement.

![RK3588 EVB1 figure originale — 8](/docs/rockchip-rk3588-evb1/assets/en-p018-figure-01.webp)

![RK3588 EVB1 figure originale — 9](/docs/rockchip-rk3588-evb1/assets/en-p018-figure-02.webp)

Figure 1-7 Schéma de la mise en oeuvre du mode de programmation MaskROM

### 1.7 Déboguement en série {#17-serial-debugging}

#### 1.7.1 Outil de port série {#171-serial-port-tool}

Connectez l'interface de débogage USB MINI de la carte de développement à l'ordinateur, et obtenez le numéro COM du port actuel dans le gestionnaire de périphérique de la fin du PC.

![RK3588 EVB1 figure originale — 10](/docs/rockchip-rk3588-evb1/assets/en-p019-figure-01.webp)

Figure 1-8 Obtenez le numéro de CEM actuel du port

Ouvrez l'outil de port série, sous l'interface « Quick Connect », sélectionnez d'abord le port série, puis sélectionnez le numéro de port série correspondant, changez le taux de baud à 1,5M (RK3588 prend en charge 1,5M par défaut) et fermez le contrôle de flux à Serial, enfin cliquez sur le bouton « Ouvrir » pour entrer dans l'interface de débogage du port série.

![RK3588 EVB1 chiffre d'origine — 11](/docs/rockchip-rk3588-evb1/assets/en-p020-figure-01.webp)

![RK3588 EVB1 figure originale — 12](/docs/rockchip-rk3588-evb1/assets/en-p020-figure-02.webp)

Figure 1-9 Interface de configuration de l'outil de port série

![RK3588 EVB1 figure originale — 13](/docs/rockchip-rk3588-evb1/assets/en-p021-figure-01.webp)

Figure 1-10 Interface de déboguement de l'outil de port série

#### 1.7.2 Débogue de la BAD {#172-adb-debug}

1. S'assurer que le pilote est installé avec succès, et que le PC est connecté au port TYPE_C du même côté que l'alimentation de la carte de développement;

2. Puissance sur la carte de développement et démarrage dans le système;

3. Ouvrez l'outil adb côté PC;

4. Saisissez "`adb shell`" pour saisir le débogage adb.

![RK3588 EVB1 figure originale — 14](/docs/rockchip-rk3588-evb1/assets/en-p021-figure-02.webp)

Figure 1-11 La connexion ADB est normale

## 2 Introduction matérielle {#2-hardware-introduction}

### 2.1 Les images {#21-the-pictures}

![RK3588 EVB1 figure originale — 15](/docs/rockchip-rk3588-evb1/assets/en-p022-figure-01.webp)

Figure 2-1 RK3588 EVB 1Photo

### 2.2 Schéma du bloc d'alimentation {#22-power-block-diagram}

![RK3588 EVB1 figure originale — 16](/docs/rockchip-rk3588-evb1/assets/en-p023-figure-01.webp)

Figure 2-2 Schéma de bloc RK3588 EVB1

### 2.3 Adresse I2C {#23-i2c-address}

Le conseil de développement réserve une multitude d'interfaces périphériques. L'utilisateur débogage des périphériques I2C implique le multiplexage de canaux I2C. Le tableau 2-1 montre les valeurs d'adresse et de niveau I2C correspondant aux dispositifs existants des cartes de développement. Tableau 2-1 Tableau de correspondance de l'adresse périphérique et de la valeur de niveau IO montés sur le canal I2C

| Chaîne I2C | Appareil | Adresse I2C | Domaine de puissance |
| --- | --- | --- | --- |
| I2C0 | N/A | N/A | N/A |
| I2C1 | N/A | N/A | N/A |
| I2C2 | HYM8563TS (RTC) | 0xA3 | 1.8V |
| I2C2 | FUSB302B (TYPEC) | 0xD6 | 1.8V |
| I2C2 | RTD2166(VGA) | TBD | 1.8V |
| I2C3 | MIP CSI0 | TBD | 1.8V |
| I2C4 | MIP CSI1 | TBD | 1.8V |
| I2C5 | MIPI DCPHY0/1 | TBD | 1.8V |
| I2C6 | Toucher le panneau | TBD | 3.3V |
| I2C7 | ES8388 (CODEC) | TBD | 1.8V |
| HDMITX0_I2C | HDMI TX0 | TBD | 3.3V |
| HDMITX1_I2C | HDMI TX1 | TBD | 1.8V |
| HDMIRX_I2C | HDMIRX | TBD | 1.8V |

Remarque : Lorsque vous utilisez le tableau d'expansion, assurez-vous que l'adresse I2C du tableau ne soit pas en conflit avec l'adresse I2C du tableau de développement.

### 2.4 Information sur le connecteur d'extension {#24-extension-connector-information}

Dans l'utilisation réelle, l'utilisateur peut faire une carte d'extension. Le modèle du connecteur de carte de développement est le suivant: U4600 et U4700 sont des prises de cartes 80PIN verticales à double rangée avec des broches 0.3mm et un espacement 0.8mm. Les dimensions sont les suivantes:

![RK3588 EVB1 figure originale — 17](/docs/rockchip-rk3588-evb1/assets/en-p024-figure-01.webp)

![RK3588 EVB1 figure originale — 18](/docs/rockchip-rk3588-evb1/assets/en-p024-figure-02.webp)

![RK3588 EVB1 figure originale — 19](/docs/rockchip-rk3588-evb1/assets/en-p025-figure-01.webp)

Figure 2-3 Emplacement 0.8mm Vertical Double rangée 80 PIN PCB

### 2.5 Diagramme de référence {#25-reference-diagram}

Le diagramme de référence et les informations de conception des PCB correspondant au EVB1 sont les suivants:

- Diagramme de référence: RK_EVB1_RK3588_LP4XD200P232SD10H1_V11_20211213RZF.DSN;

- Conception des PCB: RK_EVB1_RK3588_LP4XD200P232SD10H1_V11_20211213_final_lint.brd.

## 3 Mémoire de module {#3-module-brief}

### 3.1 Puissance {#31-power-input}

L'adaptateur d'alimentation entre la puissance 12V/3A, après avoir passé l'alimentation du convertisseur avant-bouteille, la puissance du système VCC5V0_SYS est obtenue, puis la tension du système est fournie à la puce de gestion de l'alimentation du PCIC, et différentes tensions sont sorties pour l'utilisation du système. Port d'entrée de l'adaptateur d'alimentation, convertisseur Buck front-end et puce PMIC:

![RK3588 EVB1 figure originale — 20](/docs/rockchip-rk3588-evb1/assets/en-p026-figure-01.webp)

![RK3588 EVB1 figure originale — 21](/docs/rockchip-rk3588-evb1/assets/en-p026-figure-02.webp)

Figure 3-1 Entrée DC12V, convertisseur de boucle avant et puce PMIC

### 3.2 Mémoire {#32-memory}

- eMMC: Le type de stockage sur la carte de développement est eMMC FLASH, et la capacité par défaut est 32GB;

- Flash SPI : Le panneau de développement réserve l'emplacement du dispositif SPI;

- DDR: Le panneau de développement DDR adopte deux pièces de 4GB LPDDR4x, avec une capacité totale de 8GB.

![RK3588 EVB1 figure originale — 22](/docs/rockchip-rk3588-evb1/assets/en-p027-figure-01.webp)

Figure 3-2 Emplacement de LPDDR4x et eMMC

![RK3588 EVB1 chiffre d'origine — 23](/docs/rockchip-rk3588-evb1/assets/en-p027-figure-02.webp)

Figure 3-3 Emplacement de la réserve du flash SPI Position clé de EVB1 dans la programmation MASKROM :

![RK3588 EVB1 figure originale — 24](/docs/rockchip-rk3588-evb1/assets/en-p027-figure-03.webp)

Figure 3-4 Position clé de EVB1 dans la programmation de MaskROM

### 3.3 Circuit du CCF {#33-rtc-circuit}

Le circuit RTC adopte la puce HYM8563TS, qui peut être alimentée par la carte de développement ou sa propre batterie bouton (non incluse par défaut, vous devez acheter une pile bouton CR1220-3V par vous-même), pour s'assurer qu'elle peut continuer à fournir un temps précis même lorsque la carte est éteinte, et communiquer avec le maître via le signal I2C.

![RK3588 EVB1 chiffre d'origine — 25](/docs/rockchip-rk3588-evb1/assets/en-p028-figure-01.webp)

Figure 3-5 Circuit du CCF

### 3.4 Entrée clé {#34-key-input}

La carte de développement utilise SARADC_IN1 comme port de détection RECOVER, prend en charge la résolution 12 bits et peut entrer dans le mode de programmation LOADER par le bouton V+/REC. En outre, la carte dispose également d'un bouton RESET, qui est pratique pour remettre à zéro et redémarrer la machine par le matériel; et d'autres boutons couramment utilisés: V+, V-, ESC, MENU, PWRON. Les postes clés sont les suivants :

![RK3588 EVB1 figure originale — 26](/docs/rockchip-rk3588-evb1/assets/en-p028-figure-02.webp)

Figure 3-6 Position clé

### 3.5 Socket de puissance SATA {#35-sata-power-socket}

Les ports d'alimentation du périphérique SATA utilisés par la sortie de carte de développement 12V/5V respectivement.

![RK3588 EVB1 figure originale — 27](/docs/rockchip-rk3588-evb1/assets/en-p029-figure-01.webp)

Figure 3-7 Puissance SATA 12V/5V Sortie

### 3.6 Socket PCIe {#36-pcie-socket}

La carte de développement utilise un connecteur PCIe3.0 standard, qui peut être connecté à une carte PCIe externe pour la communication.

- Mode de travail: Point d'extrémité (EP) et Complexe de roulis (RC).

- Le lien prend en charge les interfaces de données 4 voies.

- L'horloge 100MHz est fournie par la puce d'horloge externe PI6C557-05BLE.

![RK3588 EVB1 figure originale — 28](/docs/rockchip-rk3588-evb1/assets/en-p029-figure-02.webp)

Figure 3-8 Prise PCIex4

### 3.7 Port Ethernet {#37-ethernet-port}

La carte de développement prend en charge deux ports RJ45, qui peuvent fournir une double fonction de connexion Ethernet Gigabit. Les MAC Ethernet Gigabit et PCIe2.0 intégrés internes sont utilisés respectivement pour se connecter à la puce PHY externe. Le modèle PHY est RTL8211F-CG/RTL8111HS. Les caractéristiques sont les suivantes:

- Compatible avec la norme IEEE802.3, supporte le fonctionnement duplex et demi-duplex, le support de détection croisée et l'auto-adaptation.

- Prise en charge du taux de données 10/100/1000M.

- L'interface adopte la combinaison de RJ45 interface avec transformateur d'isolement et lumière indicateur.

![RK3588 EVB1 figure originale — 29](/docs/rockchip-rk3588-evb1/assets/en-p030-figure-01.webp)

Figure 3-9 Interface réseau Gigabit

### 3.8 Interface SATA {#38-sata-interface}

Le conseil de développement fournit deux ports SATA 7P.

![RK3588 EVB1 chiffre d'origine — 30](/docs/rockchip-rk3588-evb1/assets/en-p030-figure-02.webp)

Figure 3-10 Interface de débogage UART

### 3.9 Sortie VGA {#39-vga-output}

La carte de développement prend en charge la sortie vidéo standard de l'interface VGA, et est collée avec la puce RTD2166 par défaut.

![RK3588 EVB1 chiffre d'origine — 31](/docs/rockchip-rk3588-evb1/assets/en-p031-figure-01.webp)

Figure 3-11 Interface de sortie vidéo VGA

### 3.10 Interface BT/WIFI {#310-btwifi-interface}

Le module WIFI+BT du tableau adopte AMPAK AP6275P, et les caractéristiques sont les suivantes:

- Supporter 2x2WIFI (2.4G et 5G, 802.11 a/b/g/n/ac), la fonction BT5.0 et 2 antennes d'interface SMA externes.

- BT données adopte le mode de communication UART.

- La voix BT est connectée à l'interface master I2S.

- Les données WIFI adopte le bus de données PCIe. RK3588 EVB1 est équipé de deux antennes bimode 2.4GHz/5GHz par défaut.

![RK3588 EVB1 figure originale — 32](/docs/rockchip-rk3588-evb1/assets/en-p031-figure-02.webp)

Figure 3-12 Interface antenne BT/WIFI

### 3.11 Interface de débogage {#311-debug-interface}

La carte de développement prend en charge les interfaces de débogage USB TYPEC et MINI.

![RK3588 EVB1 chiffre d'origine — 33](/docs/rockchip-rk3588-evb1/assets/en-p032-figure-01.webp)

Figure 3-13 Interface de débogage

### 3.12 Interface JTAG {#312-jtag-interface}

Le tableau de développement réserve 2 interfaces JTAGx, et l'interface réservée dans la figure ci-dessous est ARM JTAG. La prise JTAG standard prend en charge ARM/MCU JTAG, qui peut être activé par l'interrupteur DIP; lorsque l'interrupteur 1/2 est allumé et que le 3/4 est éteint, il prend en charge ARM JTAG, et lorsque l'interrupteur 1/2 est éteint et le 3/4 est activé, il prend en charge MCU JTAG.

![RK3588 EVB1 chiffre d'origine — 34](/docs/rockchip-rk3588-evb1/assets/en-p033-figure-01.webp)

Figure 3-14 Prise JTAG

![RK3588 EVB1 figure originale — 35](/docs/rockchip-rk3588-evb1/assets/en-p033-figure-02.webp)

Figure 3-15 Interrupteur DIP

### 3.13 Interface d'entrée D/CPHY MIPI {#313-mipi-dcphy-input-interface}

L'interface d'entrée MIPI D/CPHY adopte une prise verticale de 80pins (61082-081402LF, voir la section 2.4 pour les spécifications) avec un pas de 0.8mm, et prend en charge la double entrée d'interface MIPI D/CPHY. Il peut prendre en charge l'entrée du module 4Lane DPHY ou l'entrée du module 3trio CPHY. MIPI DPHY/CPHY prend en charge jusqu'à 4.5Gbps/Lane et 5.7Gbps/Trio respectivement. Le modèle de prise pour cette prise de 80pins est 61083-081402LF. Veuillez vous référer au chapitre 2.4 pour connaître la taille de l'emballage. Les panneaux d'extension peuvent être faits selon les besoins.

![RK3588 EVB1 figure originale — 36](/docs/rockchip-rk3588-evb1/assets/en-p034-figure-01.webp)

Figure 3-16 Interface d'entrée D/CPHY RX MIPI La séquence de signaux d'interface D/CPHY_RX MIPI est la suivante : Tableau 3-1 MIPID/CPHY_RX

| Épingle | DPHY (unique) | DPHY (dual) | CPHY (unique) | CPHY (dual) | Épingle |
| --- | --- | --- | --- | --- | --- |
| 1 | GND | GND | GND | GND | 2 |
| 3 | MIPI_DPHY0_RX_D0N | MIPI_DPHY1_RX_D0N | MIPI_CPHY0_RX_TRIO0_A | MIPI_CPHY1_RX_TRIO0_A | 4 |
| 5 | MIPI_DPHY0_RX_D0P | MIPI_DPHY1_RX_D0P | MIPI_CPHY0_RX_TRIO0_B | MIPI_CPHY1_RX_TRIO0_B | 6 |
| 7 | GND | GND | GND | GND | 8 |
| 9 | MIPI_DPHY0_RX_D1N | MIPI_DPHY1_RX_D1N | MIPI_CPHY0_RX_TRIO0_C | MIPI_CPHY1_RX_TRIO0_C | 10 |
| 11 | MIPI_DPHY0_RX_D1P | MIPI_DPHY1_RX_D1P | MIPI_CPHY0_RX_TRIO1_A | MIPI_CPHY1_RX_TRIO1_A | 12 |
| 13 | GND | GND | GND | GND | 14 |
| 15 | MIPI_DPHY0_RX_CLKN | MIPI_DPHY1_RX_CLKN | MIPI_CPHY0_RX_TRIO1_B | MIPI_CPHY1_RX_TRIO1_B | 16 |
| 17 | MIPI_DPHY0_RX_CLKP | MIPI_DPHY1_RX_CLKP | MIPI_CPHY0_RX_TRIO1_C | MIPI_CPHY1_RX_TRIO1_C | 18 |
| 19 | GND | GND | GND | GND | 20 |
| 21 | MIPI_DPHY0_RX_D2N | MIPI_DPHY1_RX_D2N | MIPI_CPHY0_RX_TRIO2_A | MIPI_CPHY1_RX_TRIO2_A | 22 |
| 23 | MIPI_DPHY0_RX_D2P | MIPI_DPHY1_RX_D2P | MIPI_CPHY0_RX_TRIO2_B | MIPI_CPHY1_RX_TRIO2_B | 24 |
| 25 | GND | GND | GND | GND | 26 |
| 27 | MIPI_DPHY0_RX_D3N | MIPI_DPHY1_RX_D3N | MIPI_CPHY0_RX_TRIO2_C | MIPI_CPHY1_RX_TRIO2_C | 28 |
| 29 | MIPI_DPHY0_RX_D3P | MIPI_DPHY1_RX_D3P | NO_USE | NO_USE | 30 |
| 31 | GND | GND | GND | GND | 32 |
| 33 | NC | NC | NC | NC | 34 |
| 35 | NC | NC | NC | NC | 36 |
| 37 | GND | GND | GND | GND | 38 |
| 39 | MIPI_CAM1_CLKOUT | MIPI_CAM2_CLKOUT | MIPI_CAM1_CLKOUT | MIPI_CAM2_CLKOUT | 40 |
| 41 | NC | NC | NC | NC | 42 |
| 43 | GND | GND | GND | GND | 44 |
| 45 | I2C5_SDA_M0_MIPI | I2C5_SDA_M0_MIPI | I2C5_SDA_M0_MIPI | I2C5_SDA_M0_MIPI | 46 |
| 47 | I2C5_SCL_M0_MIPI | I2C5_SCL_M0_MIPI | I2C5_SCL_M0_MIPI | I2C5_SCL_M0_MIPI | 48 |
| 49 | NC | NC | NC | NC | 50 |
| 51 | MIPI_DCPHY0_RX_PDN_H | MIPI_DCPHY1_RX_PDN_H | MIPI_DCPHY0_RX_PDN_H | MIPI_DCPHY1_RX_PDN_H | 52 |
| 53 | NC | NC | NC | NC | 54 |
| 55 | NC | NC | NC | NC | 56 |
| 57 | MIPI_DPHY_FSYNC | MIPI_DPHY_FSYNC | MIPI_DPHY_FSYNC | MIPI_DPHY_FSYNC | 58 |
| 59 | MIPI_DPHY_HSYNC | MIPI_DPHY_HSYNC | MIPI_DPHY_HSYNC | MIPI_DPHY_HSYNC | 60 |
| 61 | VCC_1V8_S3 | VCC_3V3_S3 | VCC_1V8_S3 | VCC_3V3_S3 | 62 |
| 63 | NC | NC | NC | NC | 64 |
| 65 | MIPI_DCPHY0_PWREN0_H | MIPI_DCPHY0_PWREN1_H | MIPI_DCPHY0_PWREN0_H | MIPI_DCPHY0_PWREN1_H | 66 |
| 67 | IRC_AIN | NC | IRC_AIN | NC | 68 |
| 69 | IRC_BIN | NC | IRC_BIN | NC | 70 |
| 71 | NC | NC | NC | NC | 72 |
| 73 | NC | NC | NC | NC | 74 |
| 75 | GND | GND | GND | GND | 76 |
| 77 | VCC5V0_SYS | GND | VCC5V0_SYS | GND | 78 |
| 79 | VCC5V0_SYS | VCC12V_DCIN | VCC5V0_SYS | VCC12V_DCIN | 80 |

### 3.14 Interface d'entrée MIPI DPHY {#314-mipi-dphy-input-interface}

L'interface d'entrée MIPI DPHY adopte une prise verticale 80pin avec un pas de 0.8mm (61082-081402LF, voir la section 2.4 pour les spécifications). Il peut prendre en charge les entrées de module 4Lane MIPI DPHY ou quatre entrées de signal 2Lane MIPI DPHY. MIPI DPHY supporte jusqu'à 2.5Gbps/Lane respectivement. Avec MIPI D/CPHY, il peut former un maximum de 6 entrées de module. Le modèle de prise pour cette prise de 80pins est 61083-081402LF. Veuillez vous référer au chapitre 2.4 pour connaître la taille de l'emballage.

![RK3588 EVB1 figure originale — 37](/docs/rockchip-rk3588-evb1/assets/en-p036-figure-01.webp)

Figure 3-17 Interface d'entrée vidéo MIPI DPHY

Tableau 3-2 Tableau de définition des signaux MIPI DPHY_RX

| Épingle | DPHY (unique) | DPHY (dual) | Épingle |
| --- | --- | --- | --- |
| 1 | GND | GND | 2 |
| 3 | MIPI_CSI0_RX_D0N | MIPI_CSI1_RX_D0N | 4 |
| 5 | MIPI_CSI0_RX_D0P | MIPI_CSI1_RX_D0P | 6 |
| 7 | GND | GND | 8 |
| 9 | MIPI_CSI0_RX_D1N | MIPI_CSI1_RX_D1N | 10 |
| 11 | MIPI_CSI0_RX_D1P | MIPI_CSI1_RX_D1P | 12 |
| 13 | GND | GND | 14 |
| 15 | MIPI_CSI0_RX_CLK0N | MIPI_CSI1_RX_CLK0N | 16 |
| 17 | MIPI_CSI0_RX_CLK0P | MIPI_CSI1_RX_CLK0P | 18 |
| 19 | GND | GND | 20 |
| 21 | MIPI_CSI0_RX_D2N | MIPI_CSI1_RX_D2N | 22 |
| 23 | MIPI_CSI0_RX_D2P | MIPI_CSI1_RX_D2P | 24 |
| 25 | GND | GND | 26 |
| 27 | MIPI_CSI0_RX_D3N | MIPI_CSI1_RX_D3N | 28 |
| 29 | MIPI_CSI0_RX_D3P | MIPI_CSI1_RX_D3P | 30 |
| 31 | GND | GND | 32 |
| 33 | MIPI_CSI0_RX_CLK1N | MIPI_CSI1_RX_CLK1N | 34 |
| 35 | MIPI_CSI0_RX_CLK1P | MIPI_CSI1_RX_CLK1P | 36 |
| 37 | GND | GND | 38 |
| 39 | MIPI_CAM3_CLKOUT | MIPI_CAM4_CLKOUT | 40 |
| 41 | NC | NC | 42 |
| 43 | GND | GND | 44 |
| 45 | I2C3_SDA_M0_MIPI | I2C4_SDA_M3_MIPI | 46 |
| 47 | I2C3_SCL_M0_MIPI | I2C4_SCL_M3_MIPI | 48 |
| 49 | NC | NC | 50 |
| 51 | MIPI_CSI0_PDN0_H | MIPI_CSI1_PDN0_H | 52 |
| 53 | NC | NC | 54 |
| 55 | MIPI_CSI0_PDN1_H | MIPI_CSI1_PDN1_H | 56 |
| 57 | MIPI_DPHY_FSYNC | MIPI_DPHY_FSYNC | 58 |
| 59 | MIPI_DPHY_HSYNC | MIPI_DPHY_HSYNC | 60 |
| 61 | VCC_1V8_S3 | VCC_3V3_S3 | 62 |
| 63 | NC | NC | 64 |
| 65 | MIPICSI0_PWREN_H | MIPICSI1_PWREN_H | 66 |
| 67 | IRC_AIN | NC | 68 |
| 69 | IRC_BIN | NC | 70 |
| 71 | NC | NC | 72 |
| 73 | NC | NC | 74 |
| 75 | GND | GND | 76 |
| 77 | VCC5V0_SYS | GND | 78 |
| 79 | VCC5V0_SYS | VCC12V_DCIN | 80 |

### 3.15 Interface TYPEC {#315-typec-interface}

Le tableau de développement prend en charge une interface TYPEC complète et prend en charge les fonctions suivantes:

- TYPEC0_USB20_OTG dans cette interface peut être utilisé pour télécharger le firmware

- Fonction de support TYPEC

- Prise en charge de la sortie DP1.4

![RK3588 EVB1 chiffre original — 38](/docs/rockchip-rk3588-evb1/assets/en-p038-figure-01.webp)

Figure 3-18 Interface TYPEC

### 3.16 Interface USB3.0 {#316-usb30-interface}

La carte de développement prend en charge une interface USB3.0 OTG; l'interface est un port A standard, qui est pratique pour les développeurs d'accéder au disque U USB3.0 et aux autres périphériques USB3.0.

![RK3588 EVB1 figure originale — 39](/docs/rockchip-rk3588-evb1/assets/en-p038-figure-02.webp)

Figure 3-19 Interface OTG USB3.0

### 3.17 Interface hôte USB2.0 {#317-usb20-host-interface}

La carte de développement prend en charge deux canaux de USB2.0; elle est intégrée sur un périphérique USB double couche et peut prendre en charge la connexion des périphériques USB, tels que la souris, le disque U et Bluetooth.

![RK3588 EVB1 figure originale — 40](/docs/rockchip-rk3588-evb1/assets/en-p039-figure-01.webp)

Figure 3-20 Interface hôte USB2.0

### 3.18 Interface de sortie HDMI {#318-hdmi-output-interface}

La carte de développement prend en charge deux interfaces de sortie HDMI standard A, jusqu'à HDMI2.1, et jusqu'à 8K@60fps sortie vidéo.

![RK3588 EVB1 figure originale — 41](/docs/rockchip-rk3588-evb1/assets/en-p039-figure-02.webp)

Figure 3-21 Interface HDMI TX

### 3.19 Interface d'entrée HDMI {#319-hdmi-input-interface}

La carte de développement prend en charge une interface d'entrée HDMI, jusqu'à HDMI2.0 entrée vidéo.

![RK3588 EVB1 figure originale — 42](/docs/rockchip-rk3588-evb1/assets/en-p040-figure-01.webp)

Figure 3-22 Interface HDMI RX

### 3.20 Connecteur d'alimentation du ventilateur {#320-fan-power-connector}

Le panneau de développement réserve une interface de ventilateur, prend en charge les ventilateurs 12V/5V et prend en charge la vitesse réglable. La carte de développement est équipée d'un ventilateur 12V par défaut. La séquence de ligne d'interface de gauche à droite est GND, 12V, SENSOR, CONTROL.

![RK3588 EVB1 figure originale — 43](/docs/rockchip-rk3588-evb1/assets/en-p040-figure-02.webp)

Figure 3-23 Interface de puissance du ventilateur

### 3.21 Extension du module de capteur {#321-sensor-module-expansion}

La carte de développement est équipée d'un module IMX415, qui peut supporter jusqu'à 800W pixels.

- Prise en charge de la balance blanche automatique, réduction du bruit 3D, HDR;

- Prise en charge de la sortie des données RAW10/RAW12;

- Circuit de commutation IRCUT intégré, qui peut contrôler le module capteur en mode jour et nuit;

- Un ensemble de 24pins d'interface MIPI est réservé sur le module, qui peut être étendu à l'application de vision stéréo au besoin.

![RK3588 EVB1 figure originale — 44](/docs/rockchip-rk3588-evb1/assets/en-p041-figure-01.webp)

Figure 3-24 Tableau de configuration du module IMX415 La séquence de signaux d'extension du module IMX415 est la suivante : Tableau 3-3 Tableau de définition de signaux d'extension du module IMX415

| Épingle | DPHY |
| --- | --- |
| 1 | GND |
| 2 | GND |
| 3 | NC |
| 4 | MIPI_DCPHY1_RX_RST_L |
| 5 | I2C5_SDA_M0_MIPI |
| 6 | I2C5_SCL_M0_MIPI |
| 7 | GND |
| 8 | GND |
| 9 | MIPI_DPHY1_RX_D0N |
| 10 | MIPI_DPHY1_RX_D0P |
| 11 | MIPI_DPHY1_RX_D1N |
| 12 | MIPI_DPHY1_RX_D1P |
| 13 | MIPI_DPHY1_RX_D2N |
| 14 | MIPI_DPHY1_RX_D2P |
| 15 | MIPI_DPHY1_RX_D3N |
| 16 | MIPI_DPHY1_RX_D3P |
| 17 | GND |
| 18 | MIPI_DPHY1_RX_CLKN |
| 19 | MIPI_DPHY1_RX_CLKP |
| 20 | GND |
| 21 | MIPI_CAM2_CLKOUT |
| 22 | VCC_3V3_O |
| 23 | VCC_3V3_D |
| 24 | VCC_3V3_A |

### 3.22 Interface haut-parleur {#322-speaker-interface}

Le conseil de développement réserve 2 ports haut-parleurs.

![RK3588 EVB1 chiffre d'origine — 45](/docs/rockchip-rk3588-evb1/assets/en-p042-figure-01.webp)

Figure 3-25 Prise en charge SPK

## 4 Précautions {#4-precautions}

RK3588 EVB1 est adapté pour l'environnement de laboratoire ou d'ingénierie, veuillez lire les précautions suivantes avant le fonctionnement:

- En aucun cas l'interface d'écran et le panneau d'expansion ne peuvent être remblayés.

- Avant de déballer et d'installer la carte de développement, prendre les mesures antistatiques nécessaires pour éviter les dommages à la décharge électrostatique (EDS) du matériel de la carte de développement.

- Lorsque vous tenez la carte de développement, veuillez tenir le bord de la carte de développement et ne pas toucher les parties métalliques exposées de la carte de développement, afin d'éviter les dommages aux composants de la carte de développement causés par l'électricité statique.

- Veuillez placer le panneau de développement sur une surface sèche pour les tenir à l'écart des sources de chaleur, des sources d'interférence électromagnétique et des sources de rayonnement, des équipements sensibles aux rayonnements électromagnétiques (tels que les équipements médicaux), etc.

## Différences de source et contrôles ouverts {#source-differences-and-open-checks}

Les deux éditions indiquent V1.2: chinois 45 pages et anglais 43. Le chinois utilise des chiffres de source chinoise; l'anglais, le russe et l'allemand utilisent des chiffres de format PDF. Certaines captures d'écran dans le PDF anglais contiennent toujours du texte chinois de l'interface utilisateur. Les PDF sont inchangés. Les tableaux sont modifiables; toutes les cellules de signal des deux tables à 80 broches et du tableau à 24 broches ont été comparées et acceptées entre les sources.

- La section 1.3.1 spécifie les PMI dual RK806-2 en chinois; l'anglais offre en outre une option unique RK806-1. Les Chinois énumèrent explicitement 2xHDMI TX, 1xHDMI RX, MIPI TX, VGA, SATA, PCIe30x4, TYPEC et 2xRJ45. Ne présumez pas qu'une topologie de puissance peut être échangée sur chaque EVB1 physique.
- Chinois 1.3.2 décrit en outre la photographie/vidéo à l'aide du tableau de fille monoculaire IMX415 fourni. Il spécifie deux entrées 4lane ou quatre entrées 2lane DPHY; l'aperçu anglais indique deux 2lane, tandis que les deux sections 3.14 disent quatre 2Lane. Les appels chinois CPHY 3lane/3Lane, anglais 3trio; les deux sections 3.13 indiquent 5.7Gbps/Trio. Ces différences sont explicites, et non pas réconciliées silencieusement.
- La résolution de l'affichage du portrait est 1920*1080 en chinois et 1080*1920 en anglais. Les deux listes de kits spécifient une antenne; chinois 3.10 se termine avec un et anglais avec deux, tandis que les deux décrivent deux connecteurs SMA. Confirmez le BOM et le kit.
- Références chinoises 2.5 `RK_EVB1_RK3588_LP4XD200P232SD10H1_V10_20210818RZF.DSN` et `RK_EVB1_RK3588_LP4XD200P232SD10H1_V10_20210817_final_lint.brd`; références anglaises `RK_EVB1_RK3588_LP4XD200P232SD10H1_V11_20211213RZF.DSN` et `RK_EVB1_RK3588_LP4XD200P232SD10H1_V11_20211213_final_lint.brd`. La révision du produit de préface reste V10. Les différentes révisions du conseil ne doivent pas être fusionnées silencieusement.
- Les instructions de montage en 3.8 sont uniquement chinoises : J8302 est inhabité par défaut ; pour l'utiliser, il faut adapter C8310-C8313 et laisser C1820/C1821/C6800/C6801 déconnecté/inhabité. Ceci ne s'applique qu'au schéma/BOM EVB1 correspondant, et non à une modification ArmSoM non vérifiée. Anglais Figure 3-10 est mal étiquetée interface de débogage UART; chinois l'étiquette SATA.
- Les valeurs I2C 0xA3 et 0xD6 sont conservées. La source ne déclare pas l'encodage 7-bit/8-bit; vérifiez avant de les utiliser dans un pilote. Les adresses à déterminer ne sont pas inventées. La ligne de l'acronyme du CMI en double est conservée. Les orthographes de source TPYEC et VAG n'établissent pas d'interfaces différentes.
- Les deux sources utilisent -800W - pixels dans 3.21. Il est conservé comme notation source, non converti silencieusement en une spécification de pixel validée matériellement. Vérifiez la documentation du module IMX415. Les allégations de caractéristiques sont des déclarations du fabricant, et non des essais effectués ici.


Références officielles: [Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/).

{% endraw %}
