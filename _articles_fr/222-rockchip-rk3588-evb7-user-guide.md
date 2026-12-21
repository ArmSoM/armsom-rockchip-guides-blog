---
title: Guide de l'utilisateur Rockchip RK3588 EVB7
description: Guide de l'utilisateur pour la puce de roche RK3588 EVB7 — V1.0
excerpt: Guide de l'utilisateur Rockchip RK3588 EVB7
translation_key: 222-rockchip-rk3588-evb7-user-guide
slug: 222-rockchip-rk3588-evb7-user-guide
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- EVB7
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de l'utilisateur Rockchip RK3588 EVB7

Texte technique complet de la source chinoise V1.0 (2023-06-20, 44 pages) et de la source anglaise (2023-06-29, 43 pages), en conservant la version du produit, le glossaire et les quatre chapitres. Les pages juridiques, de l'audience, des révisions et du contenu sont omises. Ceci décrit la Rockchip EVB7 spécifiée, et non les spécifications du produit ArmSoM ou un engagement actuel de soutien. Aucun essai de flash, de câblage ou de matériel n'a été effectué. Les mises à jour du firmware peuvent écraser les données : sauvegarder et vérifier d'abord les versions du firmware et du board. Ne jamais brancher à chaud l'écran ou le panneau d'expansion; observer le dernier chapitre , ESD et les précautions de puissance.

Différences et problèmes de source: résumé des fonctions chinoises et 3.8 spécifient un port SATA; résumé anglais et les deux tableaux de fonctions disent deux. Les valeurs de source sont conservées pour vérifier la valeur réelle du tableau. La spécification d'affichage chinois est 1920×1080, anglais 1080×1920. Le chinois a une sous-position supplémentaire 4.1. Figure 3-10/3-11/3-14 Les légendes UART/VGA/RS484 sont corrigées à SATA/DP/RS485 en utilisant le chinois et les photographies; le boîtier Aggreko est lus comme acrylique de chinois. Un résumé de la double DPHY à 4 voies / 3-Trio CPHY et les modèles de connecteur en 2.4 sont ajoutés. Le tableau 3-1 indique le CDPHY en chinois, le DPHY en anglais; les valeurs du signal correspondent et sont conservées. La DCT désigne une valeur de source non précisée, et non un détenteur de place éditoriale. Les diagrammes et interfaces originaux contiennent des étiquettes anglaises/chinoises, pas entièrement localisées.

<!-- source:en p3 unit:0 -->

Ce guide présente principalement les fonctions de base et les fonctionnalités matérielles, la configuration matérielle multifonctionnelle et les méthodes d'opération de débogage logiciel de RK3588 EVB7. Il vise à aider les débogueurs à utiliser RK3588 EVB7 être plus rapide et plus précis, et être familier avec le développement de puces RK3588 et les solutions d'application.

<!-- source:en p3 unit:1 -->

Version du produit Les versions du produit correspondant à ce document sont les suivantes :

<!-- source:en p3 unit:2 -->

| Nom du produit | Produit version |
| --- | --- |
| <code>RK3588 EVB7</code> | <code>RK_EVB7_RK3588_LP4XD200P232SD8_V11_20230428</code> |

<!-- source:en p5 unit:3 -->

Acronymes utilisés dans le présent document:

<!-- source:en p5 unit:4 -->

| Abréviation | Signification anglaise | Signification chinoise |
| --- | --- | --- |
| <code>CPU</code> | Groupe central de traitement | Unité centrale de traitement |
| <code>NPU</code> | Groupe du traitement des réseaux neuraux | Processeur de réseaux neuronaux |
| <code>VPU</code> | Groupe du traitement vidéo | Processeur vidéo |
| <code>DDR</code> | Double taux de données | Mémoire vive dynamique synchrone à double débit |
| <code>eMMC</code> | Carte multimédia intégrée | Carte multimédia embarquée (eMMC) |
| <code>eDP</code> | Port d'affichage intégré | Interface embarquée de transmission audio et vidéo numérique |
| <code>HDMI</code> | Interface multimédia haute définition | Interface multimédia haute définition (HDMI) |
| <code>I2C</code> | Circuit inter-intégré | I²C (bus de communication série à deux fils) |
| <code>I2S</code> | Son entre les IC | Bus audio numérique inter-circuits (I²S) |
| <code>PMIC</code> | Gestion de l'énergie IC | Circuit intégré de gestion de l’alimentation |
| <code>LDO</code> | Régulateur linéaire à faible décrochage | Régulateur linéaire à faible chute de tension |
| <code>DCDC</code> | Courant direct à Courant direct | Conversion continu-continu |
| <code>CAN</code> | Réseau de zone de contrôleur | Réseau de contrôleurs (CAN) |
| <code>SARADC</code> | Succession d'approximation Registre Analog to Digital Converter | Convertisseur analogique-numérique à approximations successives (SAR ADC) |
| <code>UART</code> | Récepteur/émetteur universel asynchrone | Émetteur-récepteur asynchrone universel (UART) |
| <code>JTAG</code> | Groupe d ' action conjoint pour les essais | Joint Test Action Group (JTAG) |
| <code>PWM</code> | Modulation de la largeur du pouls | Modulation de largeur d’impulsion (PWM) |
| <code>MIPI</code> | Interface de processeur pour l'industrie mobile | Interface processeur pour l’industrie mobile (MIPI) |
| <code>LVDS</code> | Signalisation différentielle basse tension | Signalisation différentielle à basse tension (LVDS) |
| <code>PMIC</code> | Gestion de l'énergie IC | Circuit intégré de gestion de l’alimentation |
| <code>PMU</code> | Groupe de la gestion de l ' énergie | Unité de gestion de l’alimentation |
| <code>RK/Rockchip</code> | La société Rockchip Electronics Co., Ltd. | Rockchip Electronics Co., Ltd. |
| <code>USB</code> | Bus série universelle | Bus série universel (USB) |
| <code>SATA</code> | Série de pièces jointes de technologie avancée | Serial ATA (SATA) |
| <code>PCIe</code> | Interconnecter Express des composants périphériques | PCI Express (PCIe) |
| <code>RGB</code> | Le mode couleur rouge, vert, bleu; RGB est un standard de couleur dans l'industrie | Rouge, vert et bleu : le modèle colorimétrique RGB est une convention utilisée dans l’industrie. |
| <code>VGA</code> | Vidéographies | Interface vidéo standard pour l’affichage informatique |
| <code>ADB</code> | Pont de débogage Android | Android Debug Bridge (ADB) |
| <code>IR</code> | Radiation infrarouge | Infrarouge |
| <code>SPDIF</code> | Interface numérique Sony/Philips | Interface audio numérique Sony/Philips |
| <code>RTC</code> | Horloge en temps réel | Horloge temps réel (RTC) |
| <code>RGMII</code> | Interface indépendante des médias Gigabit réduite | Reduced Gigabit Media Independent Interface (RGMII) |
| <code>WIFI</code> | Fidélité sans fil | Wi-Fi |
| <code>CIF</code> | Interface caméra | Interface caméra |

<!-- source:en p11 unit:6 -->

## 1 Présentation du système {#1-system-introduction}

<!-- source:en p11 unit:7 -->

### 1.1 RK3588 Introduction {#11-rk3588-introduction}

<!-- source:en p11 unit:8 -->

RK3588 est une puce de processeur d'application de faible puissance et performante. Il intègre 4 Cortex-A76, 4 Cortex-A55 et un coprocesseur NEON indépendant. Convient pour PC ARM, calcul de bord, appareils Internet mobiles personnels et autres produits multimédias. RK3588 a intégré une variété de moteurs matériels intégrés puissants, offrant d'excellentes performances pour les applications haut de gamme. Il prend en charge 8K@60fps H.265 et VP9 décodeur, 8k@30fps H.264 décodeur et 4K@60fps AV1 décodeur; il prend également en charge 8K@30fps H.264 et H.265 encodeur, codeur/décodeur JPEG de haute qualité, préprocesseur d'image dédié et post-processeur. RK3588 possède un GPU 3D intégré entièrement compatible avec OpenGL ES1.1/2.0/3.2, OpenCL 2.2 et Vulkan 1.2. Le moteur matériel 2D spécial avec MMU maximisera les performances d'affichage et offrira une expérience de fonctionnement fluide. RK3588 introduit une nouvelle génération de ISP avec les plus grands pixels 48M entièrement basés sur le matériel. Il met en œuvre de nombreux accélérateurs d'algorithmes, tels que HDR, 3A, LSC, 3DNR, 2DNR, aiguiser, débogage, correction des yeux de poisson, correction gamma, etc. Le NPU intégré dans RK3588 prend en charge le fonctionnement mixte INT4/INT8/INT16/FP16, et la puissance de calcul est jusqu'à 6TOP. De plus, avec sa forte compatibilité, les modèles réseau basés sur une série de cadres tels que TensorFlow/MXNet/PyTorch/Caffe peuvent être facilement convertis. RK3588 possède des interfaces mémoire externes 4 canaux hautes performances (LPDDR4/LPDDR4X/LPDDR5), qui peuvent supporter des systèmes à bande passante haute mémoire, et fournit également un ensemble complet d'interfaces périphériques pour soutenir avec souplesse diverses applications de classe.

<!-- source:en p12 unit:10 -->

### 1.2 Diagramme de bloc de puce RK3588 {#12-rk3588-chip-block-diagram}

<!-- source:en p12 unit:11 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p012-figure-01.webp)

<!-- source:en p12 unit:12 -->

Figure 1-1 Diagramme de blocs de puces RK3588

<!-- source:en p12 unit:13 -->

### 1.3 Cadre du système {#13-system-framework}

<!-- source:en p12 unit:14 -->

#### 1.3.1 Schéma du bloc système {#131-system-block-diagram}

<!-- source:en p12 unit:15 -->

Le système RK3588 EVB7 utilise la puce RK3588 avec le système d'alimentation unique PMIC RK806-1. Le stockage utilise une combinaison de LPDDR4X et eMMC. Il prend en charge diverses interfaces externes telles que 2xHDMI TX, 1xDP OUT, 1xHDMI RX, 2xMIPI TX, SATA, PCIe30x4, TYPEC, 2xRJ45, etc. Le système supporte une solution stable et réalisable pour la production en masse.Le diagramme détaillé de bloc du système est le suivant:

<!-- source:en p13 unit:17 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p013-system-block.webp)

<!-- source:en p13 unit:18 -->

Figure 1-2 Schéma du bloc système RK3588 EVB7

<!-- source:en p13 unit:19 -->

#### 1.3.2 Résumé de la fonction {#132-function-summary}

<!-- source:en p13 unit:20 -->

RK3588 EVB7 comprend les fonctions suivantes:

<!-- source:en p13 unit:21 -->

- Alimentation en courant continu: interface d'alimentation d'adaptateurs DC 12V

<!-- source:en p13 unit:22 -->

- TYPEC: Une interface TYPEC complète, compatible avec le canal de mise à niveau du micrologiciel système et l'interface de sortie DP1.4

<!-- source:en p13 unit:23 -->

- USB2.0 HOST1: interface standard-A de USB2.0, peut se connecter à la souris, disque U, USB HUB et autres équipements

<!-- source:en p13 unit:24 -->

- USB2.0 OTG: une interface standard USB2.0 prend en charge OTG, peut se connecter à PC, souris, disque U, USB HUB et autres équipements

<!-- source:en p13 unit:25 -->

- USB3.0 HOST: interface standard-A de USB3.0 à sens unique, peut se connecter à la souris, au disque U, au HUB USB et à d'autres équipements

- MIPI DCPHY RX (ajout de la source chinoise) : deux entrées MIPI DPHY à 4 voies ou deux entrées MIPI CPHY à 3 tours via un connecteur 80 broches.

<!-- source:en p13 unit:26 -->

- MIPI DPHY RX: Prise en charge de deux entrées de signal MIPI 4 voies ou 4 voies, connectées via un connecteur 80pin. Il prend en charge la fonction de caméra par le biais de RK_EVB_RK3588_EXTBOARD1_IMX415_V11_20211027 ext-board

<!-- source:en p13 unit:27 -->

- HDMI2.1 OUT: Deux interfaces standard-A HDMI2.1 OUT, un seul canal peut supporter jusqu'à 8K@60Hz sortie

<!-- source:en p13 unit:28 -->

- DP OUT: une interface standard DP OUT, un seul canal peut supporter jusqu'à 4K@60Hz sortie

<!-- source:en p13 unit:29 -->

- HDMI2.0 IN: une interface standard HMI IN, prise en charge jusqu'à 4K@60Hz entrée vidéo

<!-- source:en p14 unit:31 -->

- MIPI DPHY0/1 TX: Prise en charge de deux sorties de signal MIPI 4lane, accès via la ligne FPC

<!-- source:en p14 unit:32 -->

- Wi-Fi (2T2R MIMO): modèle Wi-Fi est AP6398, antenne SMA externe, prise en charge de la fonction Internet sans fil

<!-- source:en p14 unit:33 -->

- Ethernet: Supporter deux canaux ports RJ45 10/100/1000M Ethernet;

<!-- source:en p14 unit:34 -->

- Interface audio: Haut-parleur de soutien, son de sortie d'écouteur, enregistrement MIC unique

<!-- source:en p14 unit:35 -->

- Interface SATA3.0: Deux interface SATA 7pins

<!-- source:en p14 unit:36 -->

- Interface PCIe3.0: Une interface PCIex4 standard, utilisée pour étendre les périphériques PCIe

<!-- source:en p14 unit:37 -->

- Carte TF: prend en charge l'extension de la carte TF, support SD3.0, MMC ver4.51

<!-- source:en p14 unit:38 -->

- Débogue UART: Débogage utilisateur pour afficher les informations LOG; prise en charge de l'interface USB TYPEC et MINI;

<!-- source:en p14 unit:39 -->

- JTAG: interface de débogage du système JTAG;

<!-- source:en p14 unit:40 -->

- Clé système: Inclure la réinitialisation, MASKROM, PWRON, V+/Recover, V-, MENU, bouton ESC;

<!-- source:en p14 unit:41 -->

- SPDIF: Supporter l'interface audio numérique;

<!-- source:en p14 unit:42 -->

- RTC: Utilisation de la puce HYM8563TS, peut être alimenté par carte de développement ou batterie bouton (CR1220-3V)

<!-- source:en p14 unit:43 -->

#### 1.3.3 Interface fonctionnelle {#133-functional-interface}

<!-- source:en p14 unit:44 -->

Tableau 1-1 Interface fonctionnelle PCB Introduction Tableau

<!-- source:en p14 unit:45 -->

| Fonction | utilisables ou non |
| --- | --- |
| LPDDR4x (capacité totale 8GB) | <code>YES</code> |
| eMMC (capacité totale 32GB) | <code>YES</code> |
| Entrée DC 12V | <code>YES</code> |
| TYPEC | <code>YES</code> |
| USB3.0 OTG (port x1) | <code>YES</code> |
| USB2.0 Hôte (port x1) | <code>YES</code> |
| USB2.0 OTG (port x1) | <code>YES</code> |
| MIP D/CPHY RX | <code>YES</code> |
| MIP DPHY RX | <code>YES</code> |
| HDMI2.0 RX | <code>YES</code> |
| HDMI2.1 OUTRE (2 ports) | <code>YES</code> |
| DPHY MIPI DSI TX1 (2x4lane) | <code>YES</code> |
| PDD OUTRE | <code>YES</code> |
| NT1 &amp; Wi-Fi (2x2 Wifi) &amp;BT5.0) | <code>YES</code> |
| Port Ethernet 1000 Mbps 10M/100M/1000M (2 Port) | <code>YES</code> |
| Audio (SPK-MIC-) | <code>YES</code> |
| Interface SATA3.0 (2 ports) | <code>YES</code> |
| Interface PCIe3.0 (4Lane) | <code>YES</code> |
| Débogue UART (TPYEC/MINI USB) | <code>YES</code> |
| Interface JTAG | <code>YES</code> |
| Clé système | <code>YES</code> |
| Clé Maskrom | <code>YES</code> |

<!-- source:en p15 unit:48 -->

#### 1.3.4 Mise en page du module de fonction {#134-function-module-layout}

<!-- source:en p15 unit:49 -->

Schéma de distribution de l'interface fonctionnelle EVB7:

<!-- source:en p15 unit:50 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p015-figure-01.webp)

<!-- source:en p15 unit:51 -->

Figure 1-3 Diagramme de distribution de l'interface fonctionnelle EVB7 (avant)

<!-- source:en p16 unit:53 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p016-figure-01.webp)

<!-- source:en p16 unit:54 -->

Figure 1-4 Diagramme de distribution de l'interface fonctionnelle EVB7 (retour)

<!-- source:en p16 unit:55 -->

### 1.4 Module {#14-module}

<!-- source:en p16 unit:56 -->

Le kit RK3588 EVB7 comprend les éléments suivants :

<!-- source:en p16 unit:57 -->

- RK3588 EVB7

<!-- source:en p16 unit:58 -->

- Adaptateur d'alimentation, spécification par défaut: entrée 100V AC~240V AC, 50Hz; sortie 12V DC, 3A

<!-- source:en p16 unit:59 -->

- Affichage, spécification: MIPI; taille: 5,5 pouces/écran vertical; résolution: 1080*1920

<!-- source:en p16 unit:60 -->

- Une antenne de connecteur mâle SMA à double bande 2,4G/5G

<!-- source:en p16 unit:61 -->

- Module de caméra monoculaire IMX415 (EVB_RK3588_EXTBOARD1_IMX415_V11_20211027)

<!-- source:en p16 unit:62 -->

### 1.5 Puissance en marche et hors tension et veille {#15-power-on-and-off-and-standby}

<!-- source:en p16 unit:63 -->

Les méthodes EVB7 d'alimentation, de coupure et de veille sont introduites comme suit:

<!-- source:en p16 unit:64 -->

- Puissance allumée: Utilisez l'alimentation DC 12V, allumez le commutateur d'alimentation principal; attendez pour entrer dans l'interface Android, cela signifie que le firmware par défaut a été démarré avec succès.

<!-- source:en p16 unit:65 -->

- Éteignez : appuyez et maintenez le bouton d'alimentation pendant 6 secondes pour arrêter le système.

<!-- source:en p16 unit:66 -->

- Standby : Appuyez sur le bouton d'alimentation, le système entrera dans l'état de standby de premier niveau. Lorsqu'il n'y a pas de connexion USB OTG, et qu'il n'y a pas d'autre opération (comme l'opération clé), et que le logiciel n'a pas de source Wake_Lock. Après environ 3s, il passera de la réserve de premier niveau à l'état de réserve de deuxième niveau. Le mode veille peut être éliminé par le bouton d'alimentation.

<!-- source:en p17 unit:68 -->

### 1.6 Mise à niveau du logiciel {#16-firmware-upgrade}

<!-- source:en p17 unit:69 -->

#### 1.6.1 Installation du pilote USB {#161-usb-driver-installation}

<!-- source:en p17 unit:70 -->

Le pilote doit être installé avant que le pilote EVB ne soit mis à niveau. Ce qui suit décrit le processus d'installation du pilote sous Windows. Trouvez DriverAssitant_v5.1.1 dans le dossier d'outils fourni, et cliquez sur DriverInstall.exe pour afficher l'interface suivante. Cliquez sur «Installer le pilote» et attendez que l'invite à installer le pilote avec succès. Si l'ancien pilote a été installé, veuillez cliquer sur "Désinstaller le pilote" et réinstaller le pilote.

<!-- source:en p17 unit:71 -->

![RK3588 EVB7](/assets/localized/figures/en/4517bf2bb55ded10b633.webp)

<!-- source:en p17 unit:72 -->

Figure 1-5 Schéma de l'installation réussie du pilote

<!-- source:en p17 unit:73 -->

#### 1.6.2 Méthode de mise à niveau du firmware {#162-firmware-upgrade-method}

<!-- source:en p17 unit:74 -->

Il existe deux façons de mettre à niveau le firmware RK3588 EVB7 :

<!-- source:en p17 unit:75 -->

- Mode de mise à jour de Loader : Avant que le système ne soit activé, SARADC_IN1 doit être maintenu à un niveau bas et le système entrera dans l'état Loader. Les étapes spécifiques sont les suivantes:

<!-- source:en p17 unit:76 -->

1) Connectez le port TYPEC au PC, appuyez et maintenez le bouton V+/REC sur la carte principale.

<!-- source:en p17 unit:77 -->

2) EVB est propulsé par 12V. Si elle a été activée, appuyez sur le bouton de réinitialisation.

<!-- source:en p17 unit:78 -->

3) Après que l'outil de programmation montre que -a Le chargeur est trouvé , relâchez le bouton V+/REC. Dans la zone rectangulaire rouge de l'outil, faites un clic droit et choisissez "Configuration Import", puis trouvez le chemin du firmware, et sélectionnez le fichier de configuration

<!-- source:en p17 unit:79 -->

4) L'outil de programmation correspond à la sélection des fichiers Loader, Paramètre, Uboot et autres.

<!-- source:en p17 unit:80 -->

5) Cliquez sur Exécuter pour entrer dans l'état de mise à niveau. Le côté droit de l'outil est la barre d'affichage de progression, qui affiche l'état de progression et de vérification du téléchargement.

<!-- source:en p18 unit:82 -->

![RK3588 EVB7](/assets/localized/figures/en/5299183841e28e860a94.webp)

<!-- source:en p18 unit:83 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p018-figure-02.webp)

<!-- source:en p18 unit:84 -->

Figure 1-6 Schéma de la mise en oeuvre du mode de programmation du chargeur

<!-- source:en p18 unit:85 -->

- Entrez le mode de mise à niveau MASKROM : Avant que le système ne soit activé, SARADC_IN0 est faible et entre dans l'état MASKROM. Les étapes spécifiques sont les suivantes:

<!-- source:en p18 unit:86 -->

1) Connectez le port TYPEC au PC, appuyez et maintenez le bouton MASKROM sur la carte.

<!-- source:en p18 unit:87 -->

2) EVB est propulsé par 12V. Si elle a été activée, appuyez sur le bouton de réinitialisation.

<!-- source:en p18 unit:88 -->

3) Après que l'outil de programmation montre que -a MASKROM périphérique est trouvé , relâchez le bouton MASKROM. Dans la zone rectangulaire rouge de l'outil, faites un clic droit et choisissez "Configuration d'Import", puis trouvez le chemin du firmware, et sélectionnez le fichier config.cfg

<!-- source:en p18 unit:89 -->

4) L'outil de programmation sélectionne en conséquence Loader, Parameter, Uboot et d'autres fichiers.

<!-- source:en p18 unit:90 -->

5) Cliquez sur Exécuter pour entrer dans l'état de mise à niveau. Le côté droit de l'outil est la barre d'affichage de progression, qui affiche l'état de progression et de vérification du téléchargement.

<!-- source:en p19 unit:92 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p019-figure-01.webp)

<!-- source:en p19 unit:93 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p019-figure-02.webp)

<!-- source:en p19 unit:94 -->

Figure 1-7 Schéma de la mise en oeuvre du mode de programmation MaskROM

<!-- source:en p19 unit:95 -->

### 1.7 Déboguement en série {#17-serial-debugging}

<!-- source:en p19 unit:96 -->

#### 1.7.1 Outil de port série {#171-serial-port-tool}

<!-- source:en p19 unit:97 -->

Connectez l'interface de débogage USB MINI de la carte de développement à l'ordinateur, et obtenez le numéro COM du port actuel dans le gestionnaire de périphérique de la fin du PC.

<!-- source:en p20 unit:99 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p020-figure-01.webp)

<!-- source:en p20 unit:100 -->

Figure 1-8 Obtenez le numéro de CEM actuel du port

<!-- source:en p20 unit:101 -->

Ouvrez l'outil de port série, sous l'interface « Quick Connect », sélectionnez d'abord le port série, puis sélectionnez le numéro de port série correspondant, changez le taux de baud à 1,5M (RK3588 prend en charge 1,5M par défaut) et fermez le contrôle de flux à Serial, enfin cliquez sur le bouton « Ouvrir » pour entrer dans l'interface de débogage du port série.

<!-- source:en p21 unit:103 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p021-figure-01.webp)

<!-- source:en p21 unit:104 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p021-figure-02.webp)

<!-- source:en p21 unit:105 -->

Figure 1-9 Interface de configuration de l'outil de port série

<!-- source:en p22 unit:107 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p022-figure-01.webp)

<!-- source:en p22 unit:108 -->

Figure 1-10 Interface de déboguement de l'outil de port série

<!-- source:en p22 unit:109 -->

#### 1.7.2 Débogue de la BAD {#172-adb-debug}

<!-- source:en p22 unit:110 -->

1) S'assurer que le pilote est installé avec succès, et que le PC est connecté au port TYPE_C du même côté que l'alimentation de la carte de développement;

<!-- source:en p22 unit:111 -->

2) Puissance sur la carte de développement et démarrage dans le système;

<!-- source:en p22 unit:112 -->

3) Ouvrez l'outil adb côté PC;

<!-- source:en p22 unit:113 -->

4) Tapez "shell adb" pour entrer le débogage adb.

<!-- source:en p22 unit:114 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p022-figure-02.webp)

<!-- source:en p22 unit:115 -->

Figure 1-11 La connexion ADB est normale

<!-- source:en p23 unit:116 -->

## 2 Introduction matérielle {#2-hardware-introduction}

<!-- source:en p23 unit:117 -->

### 2.1 Les images {#21-the-pictures}

<!-- source:en p23 unit:118 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p023-figure-01.webp)

<!-- source:en p23 unit:119 -->

Figure 2-1 Image RK3588 EVB7

<!-- source:en p24 unit:120 -->

### 2.2 Schéma du bloc d'alimentation {#22-power-block-diagram}

<!-- source:en p24 unit:121 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p024-figure-01.webp)

<!-- source:en p24 unit:122 -->

Figure 2-2 Schéma de bloc RK3588 EVB7

<!-- source:en p24 unit:123 -->

### 2.3 Adresse I2C {#23-i2c-address}

<!-- source:en p24 unit:124 -->

Le conseil de développement réserve une multitude d'interfaces périphériques. L'utilisateur débogage des périphériques I2C implique le multiplexage de canaux I2C. Le tableau 2-1 montre les valeurs d'adresse et de niveau I2C correspondant aux dispositifs existants des cartes de développement. Tableau 2-1 Tableau de correspondance de l'adresse périphérique et de la valeur de niveau IO montés sur le canal I2C

<!-- source:en p24 unit:125 -->

| Chaîne I2C | Appareil | Adresse I2C | Domaine de puissance |
| --- | --- | --- | --- |
| <code>I2C0_M2</code> | <code>RK860-2/RK860-3</code> | <code>0x42/0x43</code> | <code>3.3V</code> |
| <code>I2C1_M2</code> | <code>RK860-2</code> | <code>0x42</code> | <code>3.3V</code> |
| <code>I2C2_M4</code> | <code>MIPI DCPHY0/DCPHY1</code> | <code>TBD</code> | <code>1.8V</code> |
| <code>I2C3_M0</code> | <code>MIPI CSI0/MIPI CSI1</code> | <code>TBD</code> | <code>1.8V</code> |
| <code>I2C4_M1</code> | <code>STK3311-A/ICM-42607</code> | <code>TBD</code> | <code>1.8V</code> |
| <code>I2C5_M0</code> | <code>Touch Panel</code> | <code>TBD</code> | <code>3.3V</code> |
| <code>I2C6_M0</code> | <code>HYM8563TS</code> | <code>0xA3</code> | <code>3.3V</code> |
| <code>I2C7_M0</code> | <code>ES8388</code> | <code>0x10</code> | <code>1.8V</code> |
| <code>HDMITX0_I2C</code> | <code>HDMI_TX0</code> | <code>TBD</code> | <code>3.3V</code> |
| <code>HDMITX1_I2C</code> | <code>HDMI_TX1</code> | <code>TBD</code> | <code>3.3V</code> |
| <code>HDMIRX_I2C</code> | <code>HDMI_RX</code> | <code>TBD</code> | <code>3.3V</code> |

<!-- source:en p24 unit:126 -->

Remarque : Lorsque vous utilisez le tableau d'expansion, assurez-vous que l'adresse I2C du tableau ne soit pas en conflit avec l'adresse I2C du tableau de développement.

<!-- source:en p25 unit:127 -->

### 2.4 Information sur le connecteur d'extension {#24-extension-connector-information}

<!-- source:en p25 unit:128 -->

Dans l'utilisation réelle, l'utilisateur peut faire une carte d'extension. Le modèle du connecteur de carte de développement est le suivant: U4600 et U4700 sont des prises de cartes 80PIN verticales à double rangée avec des broches 0.3mm et un espacement 0.8mm. Les dimensions sont les suivantes:

Modèles de connecteurs source chinoise: carte 61082-081402LF; connecteur d'extension de carte d'accouplement 61083-081402LF.

<!-- source:en p25 unit:129 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p025-figure-01.webp)

<!-- source:en p25 unit:130 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p025-figure-02.webp)

<!-- source:en p26 unit:131 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p026-figure-01.webp)

<!-- source:en p26 unit:132 -->

Figure 2-3 Emplacement 0.8mm Vertical Double rangée 80 PIN PCB

<!-- source:en p26 unit:133 -->

### 2.5 Diagramme de référence {#25-reference-diagram}

<!-- source:en p26 unit:134 -->

Le diagramme de référence et les informations de conception des PCB correspondant au EVB7 sont les suivants:

<!-- source:en p26 unit:135 -->

- Diagramme de référence: RK_EVB7_RK3588_LP4XD200P232SD8_V11_20230428RZF.DSN

<!-- source:en p26 unit:136 -->

- Conception des PCB: RK_EVB7_RK3588_LP4XD200P232SD8_V11_20230428YWQ_final.brd

<!-- source:en p27 unit:137 -->

## 3 Mémoire de module {#3-module-brief}

<!-- source:en p27 unit:138 -->

### 3.1 Puissance {#31-power-input}

<!-- source:en p27 unit:139 -->

L'adaptateur d'alimentation entre la puissance 12V/3A, après avoir passé l'alimentation du convertisseur avant-bouteille, la puissance du système VCC4V0_SYS est obtenue, puis la tension du système est fournie à la puce de gestion de l'alimentation du PCIC, et différentes tensions sont sorties pour l'utilisation du système. Port d'entrée de l'adaptateur d'alimentation, convertisseur Buck front-end et puce PMIC:

<!-- source:en p27 unit:140 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p027-figure-01.webp)

<!-- source:en p27 unit:141 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p027-figure-02.webp)

<!-- source:en p27 unit:142 -->

Figure 3-1 Entrée DC12V, convertisseur de boucle avant et puce PMIC

<!-- source:en p28 unit:143 -->

### 3.2 Mémoire {#32-memory}

<!-- source:en p28 unit:144 -->

- eMMC: Le type de stockage sur la carte de développement est eMMC FLASH, et la capacité par défaut est 32GB;

<!-- source:en p28 unit:145 -->

- DDR: Le panneau de développement DDR adopte deux pièces de 4GB LPDDR4x, avec une capacité totale de 8GB.

<!-- source:en p28 unit:146 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p028-figure-01.webp)

<!-- source:en p28 unit:147 -->

Figure 3-2 Emplacement de LPDDR4x

<!-- source:en p28 unit:148 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p028-figure-02.webp)

<!-- source:en p28 unit:149 -->

Figure 3-3 Emplacement de eMMC Position clé de l'EVB dans la programmation de MASKROM :

<!-- source:en p28 unit:150 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p028-figure-03.webp)

<!-- source:en p28 unit:151 -->

Figure 3-4 Position clé de la BVE dans la programmation du MaskROM

<!-- source:en p29 unit:152 -->

### 3.3 Circuit du CCF {#33-rtc-circuit}

<!-- source:en p29 unit:153 -->

Le circuit RTC adopte la puce HYM8563TS, qui peut être alimentée par la carte de développement ou sa propre batterie bouton (non incluse par défaut, besoin d'acheter une pile bouton CR1220-3V par l'utilisateur), pour s'assurer qu'elle peut continuer à fournir un temps précis même lorsque la carte est éteinte, et communiquer avec le maître via le signal I2C.

<!-- source:en p29 unit:154 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p029-figure-01.webp)

<!-- source:en p29 unit:155 -->

Figure 3-5 Circuit du CCF

<!-- source:en p29 unit:156 -->

### 3.4 Entrée clé {#34-key-input}

<!-- source:en p29 unit:157 -->

La carte de développement utilise SARADC_IN1 comme port de détection RECOVER, prend en charge la résolution 12 bits et peut entrer dans le mode de programmation LOADER par le bouton V+/REC. En outre, la carte dispose également d'un bouton RESET, qui est pratique pour remettre à zéro et redémarrer la machine par le matériel; et d'autres boutons couramment utilisés: V+, V-, ESC, MENU, PWRON. Les postes clés sont les suivants :

<!-- source:en p29 unit:158 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p029-figure-02.webp)

<!-- source:en p29 unit:159 -->

Figure 3-6 Position clé

<!-- source:en p30 unit:160 -->

### 3.5 Socket de puissance SATA {#35-sata-power-socket}

<!-- source:en p30 unit:161 -->

Les ports d'alimentation du périphérique SATA utilisés par la sortie de carte de développement 12V/5V respectivement.

<!-- source:en p30 unit:162 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p030-figure-01.webp)

<!-- source:en p30 unit:163 -->

Figure 3-7 Puissance SATA 12V/5V Sortie

<!-- source:en p30 unit:164 -->

### 3.6 Socket PCIe {#36-pcie-socket}

<!-- source:en p30 unit:165 -->

La carte de développement utilise un connecteur PCIe3.0 standard, qui peut être connecté à une carte PCIe externe pour la communication.

<!-- source:en p30 unit:166 -->

- Mode de travail: Point d'extrémité (EP) et Complexe de roulis (RC).

<!-- source:en p30 unit:167 -->

- Le lien prend en charge les interfaces de données 4 voies.

<!-- source:en p30 unit:168 -->

- L'horloge 100MHz est fournie par la puce d'horloge externe AU5426.

<!-- source:en p30 unit:169 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p030-figure-02.webp)

<!-- source:en p30 unit:170 -->

Figure 3-8 Prise PCIex4

<!-- source:en p30 unit:171 -->

### 3.7 Port Ethernet {#37-ethernet-port}

<!-- source:en p30 unit:172 -->

La carte de développement prend en charge deux ports RJ45, qui peuvent fournir une double fonction de connexion Ethernet Gigabit.

<!-- source:en p31 unit:173 -->

Les MAC Ethernet Gigabit et PCIe2.0 intégrés internes sont utilisés respectivement pour se connecter à la puce PHY externe. Le modèle PHY est RTL8211F-CG/RTL8111HS. Les caractéristiques sont les suivantes:

<!-- source:en p31 unit:174 -->

- Compatible avec la norme IEEE802.3, supporte le fonctionnement duplex et demi-duplex, le support de détection croisée et l'auto-adaptation.

<!-- source:en p31 unit:175 -->

- Prise en charge du taux de données 10/100/1000M.

<!-- source:en p31 unit:176 -->

- L'interface adopte la combinaison de RJ45 interface avec transformateur d'isolement et lumière indicateur.

<!-- source:en p31 unit:177 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p031-figure-01.webp)

<!-- source:en p31 unit:178 -->

Figure 3-9 Interface réseau Gigabit

<!-- source:en p31 unit:179 -->

### 3.8 Interface SATA {#38-sata-interface}

<!-- source:en p31 unit:180 -->

Le conseil de développement fournit un 7P SATA ports.

<!-- source:en p31 unit:181 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p031-figure-02.webp)

<!-- source:en p31 unit:182 -->

Figure 3-10 Interface SATA

<!-- source:en p31 unit:183 -->

### 3.9 Produit PDD {#39-dp-output}

<!-- source:en p31 unit:184 -->

La carte de développement prend en charge la sortie vidéo de l'interface DP, jusqu'à 4K@60 sortie vidéo.

<!-- source:en p32 unit:185 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p032-figure-01.webp)

<!-- source:en p32 unit:186 -->

Figure 3-11 Interface de sortie vidéo DP

<!-- source:en p32 unit:187 -->

### 3.10 Interface BT/WIFI {#310-btwifi-interface}

<!-- source:en p32 unit:188 -->

Le module WIFI+BT du tableau adopte AMPAK AP6398S, et les caractéristiques sont les suivantes:

<!-- source:en p32 unit:189 -->

- Supporter 2x2WIFI (2.4G et 5G, 802.11 a/b/g/n/ac), la fonction BT5.0 et 2 antennes d'interface SMA externes.

<!-- source:en p32 unit:190 -->

- BT données adopte le mode de communication UART.

<!-- source:en p32 unit:191 -->

- La voix BT est connectée à l'interface master I2S.

<!-- source:en p32 unit:192 -->

- Les données WIFI adoptent l'interface SDIO. RK3588 EVB7 est équipé d'une antenne double mode 2.4GHz/5GHz.

<!-- source:en p32 unit:193 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p032-figure-02.webp)

<!-- source:en p32 unit:194 -->

Figure 3-12 Interface antenne BT/WIFI

<!-- source:en p33 unit:195 -->

### 3.11 Interface de débogage {#311-debug-interface}

<!-- source:en p33 unit:196 -->

La carte de développement dispose d'une puce USB-à-UART intégrée, qui prend en charge une interface de débogage USB MINI.

<!-- source:en p33 unit:197 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p033-figure-01.webp)

<!-- source:en p33 unit:198 -->

Figure 3-13 Interface de débogage

<!-- source:en p33 unit:199 -->

### 3.12 RS485&RS232 {#312-rs485rs232}

<!-- source:en p33 unit:200 -->

Le panneau EVB a réservé une interface RS485 et une interface RS232.

<!-- source:en p33 unit:201 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p033-figure-02.webp)

<!-- source:en p33 unit:202 -->

Figure 3-14 Prise RS485

<!-- source:en p34 unit:203 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p034-figure-01.webp)

<!-- source:en p34 unit:204 -->

Figure 3-15 Prise RS232

<!-- source:en p34 unit:205 -->

### 3.13 Interface d'entrée D/CPHY MIPI {#313-mipi-dcphy-input-interface}

<!-- source:en p34 unit:206 -->

L'interface d'entrée MIPI D/CPHY adopte une prise verticale de 80pins (61082-081402LF, voir la section 2.4 pour les spécifications) avec un pas de 0.8mm, et prend en charge la double entrée d'interface MIPI D/CPHY. Il peut prendre en charge l'entrée du module 4Lane DPHY ou l'entrée du module 3trio CPHY. MIPI DPHY/CPHY prend en charge jusqu'à 4.5Gbps/Lane et 5.7Gbps/Trio respectivement. Le modèle de prise pour cette prise de 80pins est 61083-081402LF. Veuillez vous référer au chapitre 2.4 pour connaître la taille de l'emballage. Les panneaux d'extension peuvent être faits selon les besoins.

<!-- source:en p34 unit:208 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p034-figure-02.webp)

<!-- source:en p34 unit:209 -->

Figure 3-16 Interface d'entrée D/CPHY RX MIPI

<!-- source:en p35 unit:210 -->

La séquence de signaux d'interface MIPI D/CPHY_RX est la suivante : Tableau 3-1 MIPID/CPHY_RX

<!-- source:en p35 unit:211 -->

| Épingle | DPHY (unique) | DPHY (dual) | Épingle |
| --- | --- | --- | --- |
| <code>1</code> | <code>GND</code> | <code>GND</code> | <code>2</code> |
| <code>3</code> | <code>MIPI_DPHY1_RX_D0N/MIPI_CPHY1_RX_TRIO0_A</code> | <code>MIPI_DPHY0_RX_D0N/MIPI_CPHY0_RX_TRIO0_A</code> | <code>4</code> |
| <code>5</code> | <code>MIPI_DPHY1_RX_D0P/MIPI_CPHY1_RX_TRIO0_B</code> | <code>MIPI_DPHY0_RX_D0P/MIPI_CPHY0_RX_TRIO0_B</code> | <code>6</code> |
| <code>7</code> | <code>GND</code> | <code>GND</code> | <code>8</code> |
| <code>9</code> | <code>MIPI_DPHY1_RX_D1N/MIPI_CPHY1_RX_TRIO0_C</code> | <code>MIPI_DPHY0_RX_D1N/MIPI_CPHY0_RX_TRIO0_C</code> | <code>10</code> |
| <code>11</code> | <code>MIPI_DPHY1_RX_D1P/MIPI_CPHY1_RX_TRIO1_A</code> | <code>MIPI_DPHY0_RX_D1P/MIPI_CPHY0_RX_TRIO1_A</code> | <code>12</code> |
| <code>13</code> | <code>GND</code> | <code>GND</code> | <code>14</code> |
| <code>15</code> | <code>MIPI_DPHY1_RX_CLKN/MIPI_CPHY1_RX_TRIO1_B</code> | <code>MIPI_DPHY0_RX_CLKN/MIPI_CPHY0_RX_TRIO1_B</code> | <code>16</code> |
| <code>17</code> | <code>MIPI_DPHY1_RX_CLKP/MIPI_CPHY1_RX_TRIO1_C</code> | <code>MIPI_DPHY0_RX_CLKP/MIPI_CPHY0_RX_TRIO1_C</code> | <code>18</code> |
| <code>19</code> | <code>GND</code> | <code>GND</code> | <code>20</code> |
| <code>21</code> | <code>MIPI_DPHY1_RX_D2N/MIPI_CPHY1_RX_TRIO2_A</code> | <code>MIPI_DPHY0_RX_D2N/MIPI_CPHY0_RX_TRIO2_A</code> | <code>22</code> |
| <code>23</code> | <code>MIPI_DPHY1_RX_D2P/MIPI_CPHY1_RX_TRIO2_B</code> | <code>MIPI_DPHY0_RX_D2P/MIPI_CPHY0_RX_TRIO2_B</code> | <code>24</code> |
| <code>25</code> | <code>GND</code> | <code>GND</code> | <code>26</code> |
| <code>27</code> | <code>MIPI_DPHY1_RX_D3N/MIPI_CPHY1_RX_TRIO2_C</code> | <code>MIPI_DPHY0_RX_D3N/MIPI_CPHY0_RX_TRIO2_C</code> | <code>28</code> |
| <code>29</code> | <code>MIPI_DPHY1_RX_D3P/NO_USE</code> | <code>MIPI_DPHY0_RX_D3P/NO_USE</code> | <code>30</code> |
| <code>31</code> | <code>GND</code> | <code>GND</code> | <code>32</code> |
| <code>33</code> | <code>NC</code> | <code>NC</code> | <code>34</code> |
| <code>35</code> | <code>NC</code> | <code>NC</code> | <code>36</code> |
| <code>37</code> | <code>GND</code> | <code>GND</code> | <code>38</code> |
| <code>39</code> | <code>MIPI_CAM1_CLKOUT</code> | <code>MIPI_CAM2_CLKOUT</code> | <code>40</code> |
| <code>41</code> | <code>NC</code> | <code>NC</code> | <code>42</code> |
| <code>43</code> | <code>GND</code> | <code>GND</code> | <code>44</code> |
| <code>45</code> | <code>I2C2_SDA_M4_MIPI</code> | <code>I2C2_SDA_M4_MIPI</code> | <code>46</code> |
| <code>47</code> | <code>I2C2_SCL_M4_MIPI</code> | <code>I2C2_SCL_M4_MIPI</code> | <code>48</code> |
| <code>49</code> | <code>NC</code> | <code>NC</code> | <code>50</code> |
| <code>51</code> | <code>MIPI_CAM1_PDN_L</code> | <code>MIPI_CAM2_PDN_L</code> | <code>52</code> |
| <code>53</code> | <code>NC</code> | <code>NC</code> | <code>54</code> |
| <code>55</code> | <code>NC</code> | <code>NC</code> | <code>56</code> |
| <code>57</code> | <code>MIPI_DPHY_FSYNC</code> | <code>MIPI_DPHY_FSYNC</code> | <code>58</code> |
| <code>59</code> | <code>MIPI_DPHY_HSYNC/PWM15_M2</code> | <code>MIPI_DPHY_HSYNC</code> | <code>60</code> |
| <code>61</code> | <code>VCC_1V8_S3</code> | <code>VCC_3V3_S3</code> | <code>62</code> |
| <code>63</code> | <code>NC</code> | <code>NC</code> | <code>64</code> |
| <code>65</code> | <code>MIPI_CAM1_PWREN_H</code> | <code>MIPI_CAM2_PWREN_H</code> | <code>66</code> |
| <code>67</code> | <code>IRC_AIN</code> | <code>NC</code> | <code>68</code> |
| <code>69</code> | <code>IRC_BIN</code> | <code>NC</code> | <code>70</code> |
| <code>71</code> | <code>NC</code> | <code>NC</code> | <code>72</code> |
| <code>73</code> | <code>NC</code> | <code>NC</code> | <code>74</code> |
| <code>75</code> | <code>GND</code> | <code>GND</code> | <code>76</code> |
| <code>77</code> | <code>VCC_5V0</code> | <code>GND</code> | <code>78</code> |
| <code>79</code> | <code>VCC_5V0</code> | <code>VCC12V_DCIN</code> | <code>80</code> |

<!-- source:en p36 unit:212 -->

### 3.14 Interface d'entrée MIPI DPHY {#314-mipi-dphy-input-interface}

<!-- source:en p36 unit:213 -->

L'interface d'entrée MIPI DPHY adopte une prise verticale 80pin avec un pas de 0.8mm (61082-081402LF, voir la section 2.4 pour les spécifications). Il peut prendre en charge deux entrées de module 4Lane MIPI DPHY ou quatre entrées de signal 2Lane MIPI DPHY. MIPI DPHY supporte jusqu'à 2.5Gbps/Lane respectivement. Avec MIPI D/CPHY, il peut former un maximum de 6 entrées de module. Le modèle de prise pour cette prise de 80pins est 61083-081402LF. Veuillez vous référer au chapitre 2.4 pour connaître la taille de l'emballage.

<!-- source:en p36 unit:214 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p036-figure-01.webp)

<!-- source:en p36 unit:215 -->

Figure 3-17 Interface d'entrée vidéo MIPI DPHY Tableau 3-2 Tableau de définition du signal MIPI DPHY_RX

<!-- source:en p36 unit:216 -->

| Épingle | DPHY (unique) | DPHY (dual) | Épingle |
| --- | --- | --- | --- |
| <code>1</code> | <code>GND</code> | <code>GND</code> | <code>2</code> |
| <code>3</code> | <code>MIPI_CSI0_RX_D0N</code> | <code>MIPI_CSI1_RX_D0N</code> | <code>4</code> |
| <code>5</code> | <code>MIPI_CSI0_RX_D0P</code> | <code>MIPI_CSI1_RX_D0P</code> | <code>6</code> |
| <code>7</code> | <code>GND</code> | <code>GND</code> | <code>8</code> |
| <code>9</code> | <code>MIPI_CSI0_RX_D1N</code> | <code>MIPI_CSI1_RX_D1N</code> | <code>10</code> |
| <code>11</code> | <code>MIPI_CSI0_RX_D1P</code> | <code>MIPI_CSI1_RX_D1P</code> | <code>12</code> |
| <code>13</code> | <code>GND</code> | <code>GND</code> | <code>14</code> |
| <code>15</code> | <code>MIPI_CSI0_RX_CLK0N</code> | <code>MIPI_CSI1_RX_CLK0N</code> | <code>16</code> |
| <code>17</code> | <code>MIPI_CSI0_RX_CLK0P</code> | <code>MIPI_CSI1_RX_CLK0P</code> | <code>18</code> |
| <code>19</code> | <code>GND</code> | <code>GND</code> | <code>20</code> |
| <code>21</code> | <code>MIPI_CSI0_RX_D2N</code> | <code>MIPI_CSI1_RX_D2N</code> | <code>22</code> |
| <code>23</code> | <code>MIPI_CSI0_RX_D2P</code> | <code>MIPI_CSI1_RX_D2P</code> | <code>24</code> |
| <code>25</code> | <code>GND</code> | <code>GND</code> | <code>26</code> |
| <code>27</code> | <code>MIPI_CSI0_RX_D3N</code> | <code>MIPI_CSI1_RX_D3N</code> | <code>28</code> |
| <code>29</code> | <code>MIPI_CSI0_RX_D3P</code> | <code>MIPI_CSI1_RX_D3P</code> | <code>30</code> |
| <code>31</code> | <code>GND</code> | <code>GND</code> | <code>32</code> |
| <code>33</code> | <code>MIPI_CSI0_RX_CLK1N</code> | <code>MIPI_CSI1_RX_CLK1N</code> | <code>34</code> |
| <code>35</code> | <code>MIPI_CSI0_RX_CLK1P</code> | <code>MIPI_CSI1_RX_CLK1P</code> | <code>36</code> |
| <code>37</code> | <code>GND</code> | <code>GND</code> | <code>38</code> |
| <code>39</code> | <code>MIPI_CAM3_CLKOUT</code> | <code>MIPI_CAM4_CLKOUT</code> | <code>40</code> |
| <code>41</code> | <code>NC</code> | <code>NC</code> | <code>42</code> |
| <code>43</code> | <code>GND</code> | <code>GND</code> | <code>44</code> |
| <code>45</code> | <code>I2C3_SDA_M0_MIPI</code> | <code>I2C3_SDA_M0_MIPI</code> | <code>46</code> |
| <code>47</code> | <code>I2C3_SCL_M0_MIPI</code> | <code>I2C3_SCL_M0_MIPI</code> | <code>48</code> |
| <code>49</code> | <code>NC</code> | <code>NC</code> | <code>50</code> |
| <code>51</code> | <code>MIPI_CAM3_PDN_L</code> | <code>MIPI_CAM5_PDN_L</code> | <code>52</code> |
| <code>53</code> | <code>NC</code> | <code>NC</code> | <code>54</code> |
| <code>55</code> | <code>MIPI_CAM4_PDN_L</code> | <code>MIPI_CAM6_PDN_L</code> | <code>56</code> |
| <code>57</code> | <code>MIPI_DPHY_FSYNC</code> | <code>MIPI_DPHY_FSYNC</code> | <code>58</code> |
| <code>59</code> | <code>MIPI_DPHY_HSYNC/PWM15_M2</code> | <code>MIPI_DPHY_HSYNC</code> | <code>60</code> |
| <code>61</code> | <code>VCC_1V8_S3</code> | <code>VCC_3V3_S3</code> | <code>62</code> |
| <code>63</code> | <code>NC</code> | <code>NC</code> | <code>64</code> |
| <code>65</code> | <code>MIPI_CAM3/4_PWREN_H</code> | <code>MIPI_CAM5/6_PWREN_H</code> | <code>66</code> |
| <code>67</code> | <code>IRC_AIN</code> | <code>NC</code> | <code>68</code> |
| <code>69</code> | <code>IRC_BIN</code> | <code>NC</code> | <code>70</code> |
| <code>71</code> | <code>NC</code> | <code>NC</code> | <code>72</code> |
| <code>73</code> | <code>NC</code> | <code>NC</code> | <code>74</code> |
| <code>75</code> | <code>GND</code> | <code>GND</code> | <code>76</code> |
| <code>77</code> | <code>VCC_5V0</code> | <code>GND</code> | <code>78</code> |
| <code>79</code> | <code>VCC_5V0</code> | <code>VCC12V_DCIN</code> | <code>80</code> |

<!-- source:en p37 unit:217 -->

### 3.15 Interface TYPEC {#315-typec-interface}

<!-- source:en p37 unit:218 -->

Le tableau de développement prend en charge une interface TYPEC complète et prend en charge les fonctions suivantes:

<!-- source:en p37 unit:219 -->

- TYPEC0_USB20_OTG dans cette interface peut être utilisé pour télécharger le firmware

<!-- source:en p37 unit:220 -->

- Fonction de support TYPEC

<!-- source:en p37 unit:221 -->

- Prise en charge de la sortie DP1.4

<!-- source:en p38 unit:222 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p038-figure-01.webp)

<!-- source:en p38 unit:223 -->

Figure 3-18 Interface TYPEC

<!-- source:en p38 unit:224 -->

### 3.16 Interface USB3.0 {#316-usb30-interface}

<!-- source:en p38 unit:225 -->

La carte de développement prend en charge une interface USB3.0 OTG; l'interface est un port A standard, qui est pratique pour les développeurs d'accéder au disque U USB3.0 et aux autres périphériques USB3.0.

<!-- source:en p38 unit:226 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p038-figure-02.webp)

<!-- source:en p38 unit:227 -->

Figure 3-19 Interface OTG USB3.0

<!-- source:en p38 unit:228 -->

### 3.17 Interface OTG/Host USB2.0 {#317-usb20-otghost-interface}

<!-- source:en p38 unit:229 -->

La carte de développement prend en charge un USB2.0 HOST et un USB2.0 OTG, prennent en charge la connexion des périphériques USB, tels que la souris, le disque U et Bluetooth.

<!-- source:en p39 unit:230 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p039-figure-01.webp)

<!-- source:en p39 unit:231 -->

Figure 3-20 Interface USB2.0

<!-- source:en p39 unit:232 -->

### 3.18 Interface de sortie HDMI {#318-hdmi-output-interface}

<!-- source:en p39 unit:233 -->

La carte de développement prend en charge deux interfaces de sortie HDMI standard A, jusqu'à HDMI2.1, et jusqu'à 8K@60fps sortie vidéo.

<!-- source:en p39 unit:234 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p039-figure-02.webp)

<!-- source:en p39 unit:235 -->

Figure 3-21 Interface HDMI TX

<!-- source:en p39 unit:236 -->

### 3.19 Interface d'entrée HDMI {#319-hdmi-input-interface}

<!-- source:en p39 unit:237 -->

La carte de développement prend en charge une interface d'entrée HDMI, prend en charge l'entrée vidéo HDMI2.0, jusqu'à 4K60fps entrée vidéo.

<!-- source:en p40 unit:238 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p040-figure-01.webp)

<!-- source:en p40 unit:239 -->

Figure 3-22 Interface HDMI RX

<!-- source:en p40 unit:240 -->

### 3.20 Connecteur d'alimentation du ventilateur {#320-fan-power-connector}

<!-- source:en p40 unit:241 -->

Le panneau de développement réserve une interface de ventilateur, prend en charge les ventilateurs 12V/5V et prend en charge la vitesse réglable. La carte de développement est équipée d'un ventilateur 12V. La séquence de ligne d'interface de gauche à droite est GND, 12V, SENSOR, CONTROL.

<!-- source:en p40 unit:242 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p040-figure-02.webp)

<!-- source:en p40 unit:243 -->

Figure 3-23 Interface de puissance du ventilateur

<!-- source:en p40 unit:244 -->

### 3.21 Extension du module de capteur {#321-sensor-module-expansion}

<!-- source:en p40 unit:245 -->

La carte de développement est équipée d'un module IMX415, qui peut supporter jusqu'à 800W pixels.

<!-- source:en p40 unit:246 -->

- Prise en charge de la balance blanche automatique, réduction du bruit 3D, HDR;

<!-- source:en p40 unit:247 -->

- Prise en charge de la sortie des données RAW10/RAW12;

<!-- source:en p40 unit:248 -->

- Circuit de commutation IRCUT intégré, qui peut contrôler le module capteur en mode jour et nuit;

<!-- source:en p40 unit:249 -->

- Un ensemble de 24pins d'interface MIPI est réservé sur le module, qui peut être étendu à l'application de vision stéréo au besoin.

<!-- source:en p41 unit:250 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p041-figure-01.webp)

<!-- source:en p41 unit:251 -->

Figure 3-24 Tableau de configuration du module IMX415 La séquence de signaux d'extension du module IMX415 est la suivante : Tableau 3-3 Tableau de définition de signaux d'extension du module IMX415

<!-- source:en p41 unit:252 -->

| Épingle | DPHY |
| --- | --- |
| <code>1</code> | <code>GND</code> |
| <code>2</code> | <code>GND</code> |
| <code>3</code> | <code>NC</code> |
| <code>4</code> | <code>MIPI_DCPHY1_RX_RST_L</code> |
| <code>5</code> | <code>I2C5_SDA_M0_MIPI</code> |
| <code>6</code> | <code>I2C5_SCL_M0_MIPI</code> |
| <code>7</code> | <code>GND</code> |
| <code>8</code> | <code>GND</code> |
| <code>9</code> | <code>MIPI_DPHY1_RX_D0N</code> |
| <code>10</code> | <code>MIPI_DPHY1_RX_D0P</code> |
| <code>11</code> | <code>MIPI_DPHY1_RX_D1N</code> |
| <code>12</code> | <code>MIPI_DPHY1_RX_D1P</code> |
| <code>13</code> | <code>MIPI_DPHY1_RX_D2N</code> |
| <code>14</code> | <code>MIPI_DPHY1_RX_D2P</code> |
| <code>15</code> | <code>MIPI_DPHY1_RX_D3N</code> |
| <code>16</code> | <code>MIPI_DPHY1_RX_D3P</code> |
| <code>17</code> | <code>GND</code> |
| <code>18</code> | <code>MIPI_DPHY1_RX_CLKN</code> |
| <code>19</code> | <code>MIPI_DPHY1_RX_CLKP</code> |
| <code>20</code> | <code>GND</code> |
| <code>21</code> | <code>MIPI_CAM2_CLKOUT</code> |
| <code>22</code> | <code>VCC_3V3_O</code> |
| <code>23</code> | <code>VCC_3V3_D</code> |
| <code>24</code> | <code>VCC_3V3_A</code> |

<!-- source:en p42 unit:253 -->

### 3.22 Interface haut-parleur {#322-speaker-interface}

<!-- source:en p42 unit:254 -->

Le tableau de développement réserve 2 ports haut-parleurs, et deux haut-parleurs généraux sont préinstallés dans le boîtier acrylique.

<!-- source:en p42 unit:255 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p042-figure-01.webp)

<!-- source:en p42 unit:256 -->

Figure 3-25 Prise en charge SPK

<!-- source:en p43 unit:257 -->

## 4 Précautions {#4-precautions}

<!-- source:en p43 unit:258 -->

RK3588 EVB7 est adapté pour l'environnement de laboratoire ou d'ingénierie, veuillez lire les précautions suivantes avant le fonctionnement:

<!-- source:en p43 unit:259 -->

- En aucun cas l'interface d'écran et le panneau d'expansion ne peuvent être remblayés.

<!-- source:en p43 unit:260 -->

- Avant de déballer et d'installer la carte de développement, prendre les mesures antistatiques nécessaires pour éviter les dommages à la décharge électrostatique (EDS) du matériel de la carte de développement.

<!-- source:en p43 unit:261 -->

- Lorsque vous tenez la carte de développement, veuillez tenir le bord de la carte de développement et ne pas toucher les parties métalliques exposées de la carte de développement, afin d'éviter les dommages aux composants de la carte de développement causés par l'électricité statique.

<!-- source:en p43 unit:262 -->

- Veuillez placer le panneau de développement sur une surface sèche pour les tenir à l'écart des sources de chaleur, des sources d'interférence électromagnétique et des sources de rayonnement, des équipements sensibles aux rayonnements électromagnétiques (tels que les équipements médicaux), etc.

{% endraw %}
