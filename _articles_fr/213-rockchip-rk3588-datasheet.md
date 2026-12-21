---
title: 'Fiche technique Rockchip RK3588: spécifications, broches et limites électriques'
description: 'Fiche technique Rockchip RK3588: spécifications, broches et limites électriques — Rev 2.0 / Rev 1.7'
excerpt: 'Fiche technique Rockchip RK3588: spécifications, broches et limites électriques'
translation_key: 213-rockchip-rk3588-datasheet
slug: 213-rockchip-rk3588-datasheet
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- fiche technique
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Fiche technique Rockchip RK3588: spécifications, broches et limites électriques

Cette référence de plateforme ArmSoM décrit la puce RK3588, et non une revendication de compatibilité de la carte. Vérifier l'appareil exact, le schéma, les rails électriques et les BSP. Les chiffres et les données de performance sont des matériaux de référence Rockchip; aucun test matériel ArmSoM n'a été effectué. Aucune version SDK ou noyau n'est spécifiée.

Sources : RK3588 Fiche technique Rev 2.0 (2025-04-25, dossier du répertoire CN, 35 pages) et Rev 1.7 (2023-11-17, dossier du répertoire EN, 34 pages). Les deux sont des originaux anglais. Rev 2.0 est primaire; les différences plus anciennes sont conservées ci-dessous. Tous les chiffres sont tirés de l'original anglais Rev 2.0.

## 1.1 {#11}

RK3588 est un processeur de faible puissance et haute performance pour PC à base d'ARM, appareils de calcul de bord, appareils Internet mobiles personnels et autres applications multimédias numériques. Il intègre quatre cœurs Cortex-A76 et quatre cœurs Cortex-A55, chacun avec un coprocesseur NEON. Les moteurs matériels accélèrent les applications exigeantes. Le décodage vidéo prend en charge les données H.265 et VP9 à 8K@60fps, H.264 à 8K@30fps et AV1 à 4K@60fps. H.264 et H.265 support de codage 8K@30fps; un codage/décodage JPEG de haute qualité et un prétraitement et posttraitement d'images dédiés sont également intégrés. Le GPU 3D prend en charge OpenGLES 1.1, 2.0 et 3.2, OpenCL jusqu'à 2.2 et Vulkan 1.2. Un moteur 2D dédié avec un MMU accélère les opérations d'affichage. Le FSI entièrement basé sur le matériel supporte jusqu'à 48 mégapixels et accélère HDR, 3A, LSC, 3DNR, 2DNR, aiguiser, dehaze, la correction des yeux de poisson et la correction gamma. Le NPU prend en charge les opérations INT4/INT8/INT16/FP16 mixtes et jusqu'à 6 TOPS; les modèles de TensorFlow, MXNet, PyTorch et Caffe peuvent être convertis. L'interface mémoire externe à quatre canaux prend en charge les besoins en bande passante de LPDDR4/LPDDR4X/LPDDR5/LPDDR5X et les exigences exigeantes en matière de bande passante. Un ensemble complet d'interface périphérique prend en charge des applications flexibles.

## 1.2.1 {#121}

Microprocesseur. Quatre processeurs d'application ARM Cortex-A76 MPCore et quatre processeurs ARM Cortex-A55 MPCore combinent des performances élevées, une faible puissance et des caches. DSU (DynamIQ Shared Unit) contient le système mémoire L3, la logique de contrôle et les interfaces externes pour le cluster DynamIQ. L'ensemble d'instructions ARMv8-A est entièrement mis en œuvre, y compris ARM NEON Advanced SIMD pour le traitement des médias/signal et les extensions de cryptographie ARMv8 ; TrustZone est pris en charge. Chaque A76 a une instruction 64KB L1, des données 64KB L1 et un cache 512KB L2; chaque A55 a une instruction 32KB L1, des données 32KB L1 et un cache 128KB L2. Les huit cœurs partagent 3MB L3. Huit domaines d'alimentation indépendants prennent en charge les commutateurs d'alimentation interne et le fonctionnement en marche/arrêt commandé externement pour différentes applications: PD_CPU_0/2/3 correspond respectivement aux cœurs A55 1/2/3/4, et PD_CPU_4/5/6/7 à A76 1/2/3/4, chacun comprenant NEON, FPU et L1/L2 instruction/data caches. Trois domaines de tension distincts prennent en charge DVFS : A76_0+A76_1, A76_2+A76_3 et DSU+Cortex-A55.

## 1.2.2 {#122}

Organisation de mémoire. BootROM sur puces boots via SPI, eMMC ou SD/MMC et le code système de téléchargement via USB OTG. La mémoire partagée est en VD_LOGIC; PMU SRAM en VD_PMU sert des applications de faible puissance. La mémoire dynamique externe est conforme à JEDEC LPDDR4/LPDDR4X/LPDDR5/LPDDR5X, avec quatre canaux 16 bits, jusqu'à deux rangs/puces sélectionnent par canal et jusqu'à 32GB espace d'adresse total. SDRAM prend en charge le débranchement et l'auto-rénovation. L'interface eMMC est entièrement conforme à JEDEC eMMC 5.1/5.0 et est compatible avec l'arrière-plan avec 4.51 et plus tôt; HS400, HS200, DDR50 et les modes anciens utilisent des bus 1-, 4 ou 8 bits. SD/MMC prend en charge SD3.0 et MMC 4.51 avec un bus 4 bits. FSPI transfère les données vers/depuis le flash série en utilisant des bus 1-, 2 ou 4 bits et deux puces sélectionnées.

## 1.2.3 {#123}

Composants du système. Trois MCU Cortex-M0 sont intégrés : VD_PMU possède 16KB cache+16KB TCM, VD_NPU possède 16KB cache+64KB TCM et PD_CENTER possède 32KB TCM. Leur contrôleur d'interruption programmable connecte toutes les lignes CPU GIC IRQ également à PMU_M0 et DDR_M0; un contrôleur de débogue JTAG est intégré. CRU génère des horloges avec 18 PLL et une entrée d'oscillateur 24MHz, permet de gérer les composants individuels et prend en charge la remise en état du logiciel global et individuel. PMU propose des modes de fonctionnement configurables utilisant le réglage de fréquence, le ging automatique d'horloge et le changement de secteur d'alimentation, plusieurs sources de sillage, 10 domaines de tension séparés et 45 domaines de puissance software-switchable. Il y a 12 minuteries sécurisées et 18 non sécurisées, chacune avec un compteur 64 bits, une opération d'interruption, un comptage libre/défini par l'utilisateur et un état de travail lisible. Seize PWM (PWM0–PWM15) prennent en charge les interruptions, le pré-calage programmable des heures de bus, suivi d'autres divisions, de chronomètres/compteurs 32 bits, de la capture, des modes de capture continue/un seul coup et de référence et des formes d'onde variables. PWM3/7/11/15 sont optimisés pour l'infrarouge. Cinq chiens de garde servent CPU/MCU; chaque compteur 32 bits compte une valeur prédéfinie jusqu'à zéro. Timeout réinitialise immédiatement ou d'abord interrompt, puis réinitialise sur une seconde timeout si le logiciel ne l'a pas effacé. Le contrôleur d'interruption accepte 12 sources PPI et 480 SPI et 16 interruptions déclenchées par logiciel; la polarité fixe est de haut niveau pour SPI et de bas niveau pour PPI, avec priorité programmable par logiciel par source. Trois DMAC programmés en microcodes supportent les transferts de la liste liée scatter/colter et de la mémoire à la mémoire, de la mémoire à la périphérie et de la périphérique à la mémoire. Chacun a 8 canaux, 32 demandes de matériel périphérique, 2 sorties d'interruption et TrustZone avec une sécurité programmable par canal. Deux moteurs de chiffrement supportent LLI DMA; matériel rembourré SHA-1, SHA-256/224, SHA-512/384, MD5 et SM3; matériel rembourré HMAC utilisant SHA-1/SHA-256/SHA-512/MD5/SM3; AES-128/192/256 chiffrement/décryptage; Modes AES et SM4 BCE/CBC/OFB/CFB/CTR/CTS/XTS/CCM/GCM/CBC-MAC/CMAC; DES/TDES dans la BCE/CBC/OFB/CFB; opérations RSA/ECC/SM2 PKA jusqu'à 4096 bits; génération aléatoire de nombres. La sécurité comprend les échelles de clés, le brouillage pour tous les types de DDR, les modes sécurisés OTP/debug/DFT/OS et les modes sécurisés/non sécurisés sélectables pour les logiciels pour les maîtres non processeurs. Certains esclaves n'acceptent que les maîtres sûrs, d'autres acceptent l'une ou l'autre classe comme programmée. Une partie de SRAM partagée est sécurisée. Le DDR externe se divise en 16 régions avec un accès programmable par chaque maître. Trois boîtes aux lettres relient le CPU et le MCU; chacune contient quatre éléments comprenant un mot de données, un registre de mots de commande et un drapeau d'interruption. Il y a 32 registres de verrouillage logiciel indiquant l'occupation. Le matériel décompresse GZIP, LZ4 (formats de cadre général et legs), DEFLATE et ZLIB, vérifie LZ4 Hash32 et limite la taille de sortie décompressée pour empêcher la destruction de mémoire malveillante.

## 1.2.4 {#124}

Codec vidéo. Le décodage en temps réel prend en charge MPEG-1/2/4, H.263, H.264, H.265, VC-1, VP9, VP8, MVC et AV1, avec un MMU intégré et un décodage parallèle multicanal à des résolutions inférieures. Les tuples de capacité suivants conservent le profil, le niveau, la résolution et le taux de la source, y compris le marqueur de source 2. H.265/H.264 encodage en temps réel prend en charge jusqu'à 8K@30fps et fonctionnement multicanal parallèle à des résolutions inférieures.

| Codec | Formater | Résolution |  |
| --- | --- | --- | --- |
| H.264 AVC/MVC Main10 L6.0 | 8K@30fps | 7680x4320 | ② |
| Profil VP90/2 L6.1 | 8K@60fps | 7680x4320 |  |
| H.265 HEVC/MVC Main10 L6.1 | 8K@60fps | 7680x4320 |  |
| Profil AVS20/2 L10.2.6 | 8K@60fps | 7680x4320 |  |
| Profil principal de AV1 8/10bit L5.3 | 4K@60fps | 3840x2160 |  |
| MPEG-2 MP | 1080p@60fps | 1920x1088 |  |
| MPEG-1 MP | 1080p@60fps | 1920x1088 |  |
| VC-1 AP niveau 3 | 1080p@60fps | 1920x1088 |  |
| VP8 version2 | 1080p@60fps | 1920x1088 |  |

## 1.2.5 {#125}

Codec JPEG. Le codage utilise des DCT séquentielle de base, des tailles 96x96–8192x8192 (67Mpixels), jusqu'à 90 millions de pixels/s et quatre unités d'encodeur. Le décodage accepte 48x48–655336x65536, YUV400/YUV411/YUV420/YUV422/YUV440/YUV444 et MJPEG, jusqu'à 1080P@280fps et 560 millions de pixels/s. La source dit aussi « quatre unités d'encodeur » sous le titre du décodeur; cette formulation est conservée comme une incohérence de source, et non comme une correction silencieuse.

## 1.2.6 {#126}

Unité de traitement des nerfs. L'accélérateur atteint 6 TOPS. Trois noyaux NPU fonctionnent ensemble en trois, deux ou indépendamment. L'arithmétique supporté est entier 4/8/16, float16, Bfloat16 et tf32. Le tampon interne est de 384KBx3. Plusieurs tâches et scénarios sont exécutés en parallèle. Les cadres pris en charge comprennent TensorFlow, Caffe, Tflite, Pytorch, Onnx NN et Android NN. Un domaine de tension séparé prend en charge DVFS.

## 1.2.7 {#127}

Moteur graphique. Le moteur 3D ARM Mali-G610 MP4 prend en charge OpenGLES 1.1/2.0/3.2, OpenCL 2.2 et Vulkan 1.2. Quatre cœurs de shader partagent un carreleur hiérarchique; le cache MMU et 4x256KB L2 sont inclus. Il utilise Valhall, AFBC 1.3, Serial Wire debugging pour son MCU intégré et un domaine de tension DVFS séparé. Le moteur 2D accepte ARGB/RGB888/RGB565/YUV420/YUV422/BPP et les sorties ARGB/RGB888/RGB565/YUV420/YUV422; les tailles maximales de source/destination sont de 892x8192/4096x4096. Il prend en charge le transfert de blocs, la transparence, les remplissages gradient/pattern, l'alpha global et per-pixel (canaux couleur et alpha séparément), la décoloration, l'échelle arbitraire non-entier de 1/8 à 8, les rotations 0/90/180/270 degrés, le miroir X/Y avec rotation, ROP2/ROP3/ROP4 et 4k/64k-page MMU. Le processeur d'amélioration de l'image accepte les plans/semi-planaires YUV420/YUV422 avec échange UV; les sorties semi-planaires YUV420/YUV422 avec échange UV et mode carrelage; les déclins YUV422 à YUV420; les poignées d'images mobiles jusqu'à 1920x1080 et les déentrelacements.

## 1.2.8 {#128}

Entrées vidéo. Deux PHYs combinés DPHY/CPHY utilisent chacun soit DPHY 1.2 (4 voies, 2.5Gbps/lane) ou CPHY 1.1 (3 voies, 2,5 Gps/lane). Quatre unités supplémentaires de CSI DPHY 1.2 offrent chacune deux voies à 2.5Gbps/lane; les paires se combinent en 4 voies. Les combinaisons de caméras sont 2 caméras DCPHY+4 à deux voies CSI DPHY=6; 2 caméras DCPHY+1 à quatre voies +2 à deux voies CSI DPHY=5; ou 2 caméras DCPHY+2 à quatre voies CSI DPHY=4. Une norme 8/10/12/16-bit DVP accepte jusqu'à 150MHz, BT.601/BT.656/BT.1120, avec une polarité configurable pixel_clk/hsync/vsync. Le HDMI 2.0 RX PHY à port unique dispose de 4 voies sans canaux de bande latérale. Les taux de HDMI 2.0 s'étendent de 3,4 à 6Gbps; HDMI 1.4 s'étend de 250Mbps à 3.4Gbps. HDMI 2.0 utilise le TMDS pour 2160p@60Hz RGB/YCbCr4:4:4/YCbCr4:2:2 et supporte YCbCr4:2:0 pour 2160p@60Hz à des vitesses de liaison inférieures. HDMI 1.4b prend en charge tous les formats CEA-861-E par 1080p@120Hz, 3840x2160p@24/25/30Hz, 4096x2160p@24Hz et les modes 3D jusqu'à l'horloge TMDS 340MHz. HDCP2.3/1.4 est pris en charge.

## 1.2.9 {#129}

Processeur de signal d'image. VICAP prend en charge BT601/BT656/BT1120 et six interfaces MIPI CSI/DSI avec jusqu'à quatre ID chacun; formats CSI RAW8/10/12/14 et YUV422; modes de canaux virtuels, de codes d'identification et de compteurs de lignes HDR; et passe-passage RAW à ISP0/1. La valeur maximale est 48M 8064x6048@15 avec un ISP double, 32M 6528x4898@30 avec un ISP double, ou 16M 4672x3504@30 avec un ISP. Le traitement comprend des statistiques 3A (AE/histogramme, AF, AWB), l'élimination du bruit de la pattern fixe du FPN, la correction au niveau noir du BLC, la correction statique/dynamique du groupe de pixel défectueux du DPCC, l'autofocus de détection de phase du PDAF, l'ombrage de la lentille LSC, la dénusion brute temporelle Bayer-2DNR spatial/Bayer-3DNR, la correction chromatique-aberration du CAC, la fusion HDR à trois images, CRD compression dynamique-range / cartographie de tons, correction de l'iméquilibre vert GIC, amélioration adaptative avancée Debayer avec correction chromatique-aberration, matrices de couleur CCM/CSM et RGB2YUV, correction gamma de sortie, amélioration automatique des effets, palette client 3DLUT, correction horizontale de la distorsion de la lentille LDPH, dénigrement spatial YUV-2DNR, affûtage et filtrage des limites, masque de confidentialité CMSK, Réemploi local GAIN et ISP par plusieurs capteurs. La correction Fisheye accepte RASTER YUV422SP/YUV422I/YUV420SP et produit les mêmes formats RASTER ou FBCE YUV422SP/YUV420SP. Les densités de grille sont de 16x8 ou 32x16, facteur de réduction jusqu'à 4, résolution 128x128–4095x4095, bitubique Y et interpolation C bilinéaire.

## 1.2.10 {#1210}

Affichez les interfaces. Deux interfaces HDMI/eDP TX combo prennent en charge x1/x2/x4, mais HDMI et eDP ne peuvent pas fonctionner simultanément sur la même interface. Taux de HDMI FRL: 3/6/8/10/12Gbps; eDP: 1.62/2.7/5.4Gbps. L'IMHD atteint 7680x4320@60Hz, eDP 4K@60Hz. HDMI prend en charge RGB/YUV jusqu'à 10 bits, DSC1.2a et HDCP2.3; eDP prend en charge RGB/YCbCr4:4:4/YCbCr4:2:2, 8/10 bits par composant et HDCP1.3. Le timing HDMI devrait suivre CTA-861; pour les chronométrages non standard, HSYNC/HBP/HFP devrait s'aligner sur 4 pixels. Deux interfaces DP TX1.4a combinent avec USB3.1 Gen1 et prennent en charge les voies 1/2/4, 1.62/2.7/5.4/8.1Gbps sérialisateurs, jusqu'à 7680x4320@30Hz, RGB/YUV jusqu'à 10 bits, SST, Mode Alt DP Type-C et HDCP2.3/1.3. Suivez le timing CTA-861; les minima HSYNC/HBP/HFP non standard sont de 16 pixels. Deux interfaces MIPI supportent DPHY2.0 avec 4 voies jusqu'à 4.5Gbps/lane ou CPHY1.1 avec 3 trios jusqu'à 2.0Gsps/trio, jusqu'à 4K@60Hz, mode double affichage gauche/droite, RGB jusqu'à 10 bits et DSC1.1/1.2a. Les minima HSYNC/HBP/HFP sont de 4 pixels; HTOTAL/HACTIF doit s'aligner sur 4 pixels; HSYNC/HBP/HFP doit également s'aligner sur 4 pixels (symboles de source HYSNC dans cette dernière recommandation). BT.1120 prise en charge 1920x1080@60Hz et jusqu'à 150MHz.

## 1.2.11 {#1211}

Processeur de sortie vidéo. Sorties maximales : Vidéo Port0 7680x4320@60Hz; Port1 et Port2 chacune 4096x4320@60Hz; Port3 2048x1080@60Hz. Cluster0/1/2/3 chacun supporte 4096x4320 entrée/sortie, AFBCD, RGB/YUV/YUYV, échelle 4-1/4 et rotation. ESMART0/1/2/3 chacun supporte 4096x4320 entrée/sortie, RGB/YUV/YUYV, échelle 8-1/8 et quatre régions. Overlay combine jusqu'à huit couches (quatre clusters+quatre ESMART) en RGB ou YUV. Supports post-traitement HDR10/HLG, HDR2SDR/SDR2HDR et 3D-LUT/P2I/CSC/BCSH/DITHER/CABC/GAMMA/COLORBAR. Le writeback utilise ARGB8888/RGB888/RGB565/YUV420 jusqu'à 1920x1080. Le réglage du VOP nécessite une alignement HACTIVE sur 4 pixels. En mode fractionné, le mode MIPI bicanal ou YUV420, POST HSYNC/HBP/HFP doit s'aligner sur 2 pixels. Le mode vidéo MIPI DSC nécessite au moins 16 pixels de POST HSYNC/HBP/HFP et au moins 8 pixels de DSC_SYS_CTRL HSYNC/HBP/HFP.

## 1.2.12 {#1212}

Interfaces audio. Huit canaux I2S0 supporte jusqu'à 8 canaux TX ou 8 canaux RX; I2S1 supporte jusqu'à 8 canaux TX et 8 canaux RX. Les deux utilisent une résolution 16-32 bits, jusqu'à 192kHz, maître/esclave sélectionnable, I2S normal/gauche/droite-justifiée, PCM hâtive/lat1/lat2/lat3 et TDM normal, demi-cycle/un cycle/deux cycles gauche ou quart droit. I2S/PCM/TDM ne peut pas fonctionner simultanément. I2S2/I2S3 prend en charge 2 canaux TX et 2 RX, 16 à 32 bits, jusqu'à 192kHz, maître/esclave programmable, les mêmes trois formats I2S et quatre PCM; I2S et PCM ne peuvent pas fonctionner simultanément. SPDIF0/1 emballe deux échantillons 16 bits dans un emplacement 32 bits, produit des données stéréo biphase, aligne les données 16 à 31 bits gauche/droite dans des tampons 32 bits, transfère le PCM linéaire à 16/20/24 bits et supporte le PCM non linéaire. PDM0/1 offre jusqu'à 8 canaux, résolution 16-24 bits, jusqu'à 192kHz et mode maître réception. Le codec audio numérique comprend deux canaux DAC numériques, I2S/PCM master/slave, un échantillonnage 16 bits, trois modes de mélange par canal DAC et contrôle du volume. VAD lit les données vocales I2S/PDM, détecte l'amplitude, stocke les données de microphone-array et prend en charge une interruption de niveau combinée.

## 1.2.13 {#1213}

Connectivité. SDIO prend en charge SDIO3.0 avec un bus 4 bits. Deux GMAC supportent RGMII à 10/100/1000Mbps et RMII à 10/100Mbps, en duplex ou demi-duplex. USB3.1 Gen1 (équivalent à USB3.2 Gen1 et USB3.0) atteint 5Gbps. Deux interfaces OTG, USB3OTG_0/1, se combinent avec DP TX; une interface hôte, USB3OTG_2, se combine avec PIPE PHY2. Conformité: USB3.0 révision1.0, USB2.0 sauf USB3OTG_2 et xHCI1.1. Les transferts comprennent le contrôle, le gros avec des flux, l'interruption et l'isochrone; l'IN/OUT simultané est pris en charge. Le cache de descripteur et la pré-formation des données améliorent les performances du système à haute latence. La gestion de l'alimentation prend en charge USB2.0 LPM sauf sur USB3OTG_2 et USB3.1 U0/U1/U2/U3. Les fonctions de l'appareil permettent d'obtenir jusqu'à 10 ET et 6 TU, chacun comprenant le paramètre de contrôle0; jusqu'à 16 ressources de transfert, une par paramètre; configuration flexible des paramètres pour les applications/modes de configuration USB; traitement du matériel ERDY et des ruptures; paramètres en vrac basés sur un flux avec mouvement automatique des données du contrôleur; paramètres isochrones utilisant des tampons de données; descripteurs flexibles supportant la modération entre tampons, les transferts multiples, les transferts isochrones/control et le tampon dispersé. L'hôte xHCI supporte jusqu'à 64 périphériques, un interrupteur, un port USB2.0 sauf USB3OTG_2, un port SuperSpeed et des pilotes standard/open-source xHCI/classe. Les fonctions DRD comprennent l'exploitation d'un appareil/hôte statique et l'utilisation de USB3.1/USB2.0 OTG A/B; USB3OTG_2 supporte uniquement USB3.1 Gen1. Les PSR, la PNH et le RSP ne sont pas pris en charge. USB2.0 PHY prend en charge la détection de la charge de la batterie; USB3OTG_0/1 prend en charge le mode Alt Type-C/DP; USB3OTG_2 PHY partage PCIe/SATA. Deux hôtes USB2.0 sont conformes à USB2.0, supportant des vitesses élevées/pleine/faible 480/12/1.5Mbps et EHCI1.0/OHCI1.0a. Trois PIPE PHY Combo prennent en charge PCIe2.1/SATA3.0/USB3.1 contrôleurs: PHY0 et PHY1 chacun sélectionner SATA ou PCIe2.1; PHY2 sélectionne SATA, PCIe2.1 ou USB3.1 Gen1. Chaque interface PCIe2.1 a une voie à 5Gbps, suit PCI Express Base2.1 et prend en charge le complexe racine seulement. Chaque interface SATA possède un port 6Gbps, prend en charge eSATA et est conforme à la série ATA3.1/AHCI1.3.1. PCIe3.0 suit Base3.0, prend en charge RC/EP, les taux 2.5Gbps (1.1), 5Gbps (2.1) et 8Gbps (3.0; impressions de source 8Gps), et l'agrégation/bifurcation en 1x4, 2x2, 4x1 ou 1x2+2x1 voies. SPI est indiqué comme « 6 contrôleurs (SPI0–SPI4) » dans la source, une incohérence de nombre/d'intervalle non résolue; deux sorties de sélection de puces et un maître/esclave série sélectable sont pris en charge. Neuf maîtres I2C I2C0–I2C8 prennent en charge l'adressage 7/10 bits et les horloges programmables jusqu'à 100kbit/s en mode standard ou 400kbit/s en mode rapide. Dix UART UART0–UART9 ont chacun des FIFO TX/RX 64 octets séparés, transmet/réception 5/6/7/8 bits, démarrage/arrêt/parité standard, horloges d'entrée sélectionnables pour jusqu'à 4Mbps et contrôle automatique du débit sur tous les UART.

## 1.2.14 {#1214}

Autres caractéristiques. Plusieurs groupes GPIO supportent les interruptions sur chaque GPIO, le déclenchement de niveau/de la bordure, la polarité de niveau configurable, le relèvement/décrochage/les deux bords, la faible traction/dump-down sélectionnable et la force de l'entraînement. TS-ADC prend en charge les modes définis par l'utilisateur et automatiques. En mode utilisateur défini start_of_conversion est entièrement contrôlé par un logiciel ou généré par le matériel. Le mode automatique fournit des seuils d'interruption d'alarme élevés/faibles programmables et une température de remise en fonction du système. Sept canaux TS-ADC ont des critères de température configurables indépendants; la plage est de −40–125°C, résolution 1°C. SARADC a une résolution de 12 bits, jusqu'à 1MS/s et huit entrées à un seul. OTP offre 32Kbit, avec l'espace d'adresse 4k plus élevé non sécurisé (la terminologie de la source est conservée). Le mode sécurisé prend en charge les masques de lecture et de programmation; la programmation est au plus 32 bits, lit au plus 16 mots; l'état de lecture/programme est lisible et les adresses de programme échouées sont enregistrées. Paquet: FCBGA1088L, corps 23mm x 23mm, diamètre de la boule 0.36mm, hauteur 0.65mm.

## 1.3 Diagramme de bloc {#13-block-diagram}

![1-1. Diagramme de bloc (original anglais).](/docs/rockchip-rk3588-datasheet/images/figure-1-1.webp)

1-1. Diagramme de bloc (original anglais).

Étiquettes de diagramme supplémentaires : mémoire partagée 1MB; six blocs PVTM; deux blocs SPDIF étiquetés -8ch; registres système; SRAM, ROM et OTP intégrés. Le diagramme indique l'interface mémoire SD3.0/MMC4.5, tandis que le §1.2.2 spécifie MMC4.51. Ces étiquettes restent distinctes.

## 2. Informations sur l'emballage {#2-package-information}

### 2.1 Commande {#21-ordering}

RK3588 et RK3588-D sont des appareils conformes à la norme RoHS FCBGA1088L, fournis sous forme de 600PCS par plateau. RK3588 est un processeur d'application; RK3588-D ajoute la fonctionnalité Dolby.

### 2.2 Marquage supérieur {#22-top-marking}

Rockchip = marque; RKXXXX = nom de la puce; ABC = code du sous-traitant; XXXXXX = numéro de lot; DEFG = code de date; NXXXXXX FXX = renseignements sur le sous-lot OSAT. Le marqueur d'angle identifie la première broche.

![2-1. Marques de colis (original anglais).](/docs/rockchip-rk3588-datasheet/images/figure-2-1.webp)

2-1. Marques de colis (original anglais).

### 2.3 Dimensions {#23-dimensions}

![2-2. Vue en haut du paquet (original anglais).](/docs/rockchip-rk3588-datasheet/images/figure-2-2.webp)

2-2. Vue en haut du paquet (original anglais).

![2-3. Vue en bas du paquet (original anglais).](/docs/rockchip-rk3588-datasheet/images/figure-2-3.webp)

2-3. Vue en bas du paquet (original anglais).

![2-4. Vue de côté du paquet (original anglais).](/docs/rockchip-rk3588-datasheet/images/figure-2-4.webp)

2-4. Vue de côté du paquet (original anglais).

![2-5. Dimensions de l'emballage (original anglais).](/docs/rockchip-rk3588-datasheet/images/figure-2-5.webp)

2-5. Dimensions de l'emballage (original anglais).

| Symbole | Min mm | Typ mm | Nombre maximal de mm | Min pouce | Typ pouce | Max pouce |
| --- | --- | --- | --- | --- | --- | --- |
| A | 1.727 | 1.885 | 2.043 | 0.068 | 0.074 | 0.080 |
| A1 | 0.20 | 0.25 | 0.30 | 0.008 | 0.010 | 0.012 |
| A2 | 1.485 | 1.635 | 1.785 | 0.058 | 0.064 | 0.070 |
| c | 0.56 | 0.66 | 0.76 | 0.022 | 0.026 | 0.030 |
| D | 22.90 | 23.00 | 23.15 | 0.902 | 0.906 | 0.911 |
| E | 22.90 | 23.00 | 23.15 | 0.902 | 0.906 | 0.911 |
| D1 | — | 21.45 | — | — | 0.844 | — |
| E1 | — | 21.45 | — | — | 0.844 | — |
| e | — | 0.65 | — | — | 0.026 | — |
| b | 0.31 | 0.36 | 0.41 | 0.012 | 0.014 | 0.016 |

Le dessin donne ces tolérances non fractionnées (mm / pouce): aaa 0,20/0,008; ccc 0,35/0,014; ddd 0,15/0,006; eee 0,20/0,008; fff 0,08/0,003; MD/ME=34/34. La colonne de dimension nominale ci-dessus correspond à NOM dans l'original.

### 2.4-2.5 Sensibilité à l'humidité et matériau de la balle {#2425-moisture-sensitivity-and-ball-material}

MSL3; finition plomb/matériel de boule SnAgCu.

### 2.6 Liste complète des broches {#26-complete-pin-list}

Tableau 2-1, pages sources 20 à 28. Les noms de signaux et les solutions de multiplexage sont des identifiants littéraux.

| Nom de la broche | Épingle | Nom de la broche | Épingle |
| --- | --- | --- | --- |
| VSS_1 | A1 | VSS_12 | C5 |
| DDR_CH1_DQ10_C | A2 | VSS_13 | C6 |
| DDR_CH1_DQ8_C | A3 | VSS_14 | C7 |
| DDR_CH1_DQ14_C | A4 | VSS_15 | C8 |
| DDR_CH1_DQ12_C | A5 | VSS_16 | C9 |
| DDR_CH1_DQ4_C | A6 | DDR_CH0_DQ15_B | D1 |
| DDR_CH1_DQ6_C | A7 | DDR_CH0_DQ8_B | D2 |
| DDR_CH1_DQ0_C | A8 | VSS_34 | D3 |
| DDR_CH1_DQ2_C | A9 | DDR_CH1_DM1_C | D4 |
| DDR_CH1_A4_C | A10 | DDR_CH1_DQS1N_C | D5 |
| VSS_2 | A11 | DDR_CH1_WCK1P_C | D7 |
| DDR_CH1_CKB_C | A12 | DDR_CH1_DQS0N_C | D9 |
| DDR_CH1_CKB_D | A13 | DDR_CH1_A6_C | D10 |
| VSS_3 | A14 | DDR_CH1_LP4/4X_CKE0/LP5_CS0_C | D11 |
| DDR_CH1_A4_D | A15 | DDR_CH1_A3_C | D13 |
| DDR_CH1_DQ2_D | A16 | DDR_CH1_A6_D | D14 |
| DDR_CH1_DQ0_D | A17 | DDR_CH1_LP4/4X_CKE0/LP5_CS0_D | D16 |
| DDR_CH1_DQ6_D | A18 | DDR_CH1_WCK0N_D | D17 |
| DDR_CH1_DQ4_D | A19 | DDR_CH1_LP4/4X_CS1_D | D19 |
| DDR_CH1_DQ12_D | A20 | DDR_CH1_DM0_D | D20 |
| DDR_CH1_DQ14_D | A21 | DDR_CH1_DQS1P_D | D21 |
| DDR_CH1_DQ8_D | A22 | DDR_CH1_DM1_D | D22 |
| DDR_CH1_DQ10_D | A23 | VSS_35 | D23 |
| PCIE30X1_1_CLKREQN_M2/DP0_HPDIN_M2/I2C2_SDA_M4/UART6_RX_M1/SPI4_MISO_M2/GPIO1_A0_d | A24 | VSS_36 | D24 |
| PCIE30X1_1_WAKEN_M2/DP1_HPDIN_M2/SATA1_ACT_LED_M1/I2C2_SCL_M4/UART6_TX_M1/SPI4_MOSI_M2/GPIO1_A1_d | A25 | PDM1_SDI2_M1/PCIE30X4_WAKEN_M3/SPI0_MISO_M2/GPIO1_B1_d | D25 |
| VOP_POST_EMPTY/I2C4_SDA_M3/UART6_RTSN_M1/PWM0_M2/SPI4_CLK_M2/GPIO1_A2_d | A26 | PDM1_SDI3_M1/PCIE30X4_PERSTN_M3/UART4_RX_M2/SPI0_MOSI_M2/GPIO1_B2_d | D26 |
| HDMI_TX1_SDA_M2/I2C4_SCL_M3/UART6_CTSN_M1/PWM1_M2/SPI4_CS0_M2/GPIO1_A3_d | A27 | PDM1_CLK1_M1/PCIE30X1_0_WAKEN_M2/SATA0_ACT_LED_M1/UART4_TX_M2/SPI0_CLK_M2/GPIO1_B3_d | D27 |
| PCIE30_PORT1_REF_CLKP | A28 | I2S0_SDI0/GPIO1_D4_d | D28 |
| PCIE30_PORT1_TX0N | A30 | PDM0_CLK0_M0/I2C4_SDA_M4/PWM15_IR_M2/GPIO1_C6_d | D29 |
| PCIE30_PORT1_RX0N | A32 | I2S0_LRCK/I2C2_SCL_M3/UART4_RTSN/GPIO1_C5_d | D30 |
| PCIE30_PORT1_RESREF | A33 | VSS_37 | D31 |
| VSS_4 | A34 | PCIE30_PORT0_TX0P | D32 |
| DDR_CH0_DQ14_A | AA1 | PCIE30_PORT0_TX0N | D33 |
| DDR_CH0_DQ15_A | AA2 | DDR_CH0_DQ13_B | E1 |
| VSS_248 | AA3 | DDR_CH0_DQ14_B | E2 |
| DDR_CH0_DQS1N_A | AA4 | VSS_38 | E3 |
| DDR_CH0_DQS1P_A | AA5 | DDR_CH0_DM1_B | E4 |
| VSS_249 | AA6 | DDR_CH1_DQS1P_C | E5 |
| VCCIO2_1V8 | AA7 | VSS_39 | E6 |
| AVSS_15 | AA8 | DDR_CH1_WCK1N_C | E7 |
| HDMI/eDP_TX0_VDD_0V75 | AA9 | VSS_40 | E8 |
| AVSS_16 | AA10 | DDR_CH1_DQS0P_C | E9 |
| VSS_250 | AA11 | DDR_CH1_RESET_C | E10 |
| VDD_GPU_MEM_0 | AA12 | DDR_CH1_LP4/4X_CKE1/LP5_CS1_C | E11 |
| VDD_GPU_0 | AA13 | VSS_41 | E12 |
| VDD_GPU_7 | AA14 | DDR_CH1_A2_C | E13 |
| VDD_GPU_11 | AA15 | DDR_CH1_A3_D | E14 |
| VSS_251 | AA16 | DDR_CH1_LP4/4X_CKE1/LP5_CS1_D | E16 |
| VSS_252 | AA17 | DDR_CH1_WCK0P_D | E17 |
| VSS_253 | AA18 | VSS_42 | E18 |
| VSS_254 | AA19 | DDR_CH1_LP4/4X_CS0_D | E19 |
| VSS_255 | AA20 | VSS_43 | E20 |
| VSS_256 | AA21 | DDR_CH1_DQS1N_D | E21 |
| VSS_257 | AA22 | VSS_44 | E22 |
| VSS_258 | AA23 | VSS_45 | E23 |
| VSS_259 | AA24 | PDM1_CLK0_M1/PCIE30X1_0_PERSTN_M2/UART7_RX_M2/SPI0_CS0_M2/GPIO1_B4_u | E24 |
| MIPI_CSI1_AVCC0V75 | AA25 | PCIE30X1_0_CLKREQN_M2/UART7_TX_M2/SPI0_CS1_M2/GPIO1_B5_u | E25 |
| MIPI_CSI1_AVCC1V8 | AA26 | MIPI_CAMERA1_CLK_M0/SPDIF0_TX_M0/PCIE30X2_WAKEN_M3/HDMI_RX_HPDIN_M2/I2C5_SCL_M3/UART1_TX_M1/GPIO1_B6_u | E26 |
| HDMI_TX0_HPD_M1/PCIE30X2_PERSTN_M2/HDMI_RX_HPDIN_M1/MCU_JTAG_TCK_M1/UART9_RX_M2/SPI0_CS0_M3/GPIO3_D4_d | AA27 | MIPI_CAMERA2_CLK_M0/SPDIF1_TX_M0/PCIE30X2_PERSTN_M3/HDMI_RX_CEC_M2/SATA2_ACT_LED_M1/I2C5_SDA_M3/UART1_RX_M1/PWM13_M2/GPIO1_B7_u | E27 |
| GMAC1_PTP_REF_CLK/HDMI_TX1_HPD_M1/I2C3_SCL_M1/SPI1_MOSI_M1/GPIO3_B7_d | AA28 | I2S0_SDI1/PDM0_SDI3_M0/I2C1_SDA_M4/UART4_RX_M0/PWM1_M1/SPI1_CS0_M2/GPIO1_D3_d | E28 |
| GMAC1_TXD2/SDIO_D0_M1/I2S3_MCLK/FSPI_D0_M2/I2C6_SDA_M4/PWM10_M0/SPI4_MISO_M1/GPIO3_A0_u | AA29 | I2S0_SDO0/I2C4_SCL_M4/UART4_CTSN/GPIO1_C7_d | E29 |
| GMAC1_TXD3/SDIO_D1_M1/I2S3_SCLK/AUDDSM_LN/FSPI_D1_M2/I2C6_SCL_M4/PWM11_IR_M0/SPI4_MOSI_M1/GPIO3_A1_u | AA30 | PDM0_CLK1_M0/I2C2_SDA_M3/PWM11_IR_M2/SPI4_CS1_M0/GPIO1_C4_d | E30 |
| VSS_260 | AA31 | I2S0_SCLK/I2C6_SCL_M1/UART3_CTSN/PWM7_IR_M2/SPI4_CS0_M0/GPIO1_C3_d | E31 |
| EMMC_D5/I2C1_SDA_M3/UART5_TX_M2/GPIO2_D5_u | AA32 | VSS_46 | E32 |
| EMMC_D3/FSPI_D3_M0/GPIO2_D3_u | AA33 | PCIE30_PORT0_REF_CLKP | E33 |
| EMMC_RSTN/I2C2_SCL_M2/UART5_RTSN_M1/GPIO2_A3_d | AA34 | PCIE30_PORT0_REF_CLKN | E34 |
| DDR_CH0_DQ9_A | AB1 | DDR_CH0_DQ4_B | F1 |
| DDR_CH0_DQ8_A | AB2 | DDR_CH0_DQ12_B | F2 |
| VSS_261 | AB3 | VSS_47 | F3 |
| DDR_CH0_DM1_A | AB4 | DDR_CH0_DQS1N_B | F4 |
| VSS_262 | AB5 | DDR_CH0_DQS1P_B | F5 |
| AVSS_17 | AB6 | VSS_48 | F7 |
| AVSS_18 | AB7 | DDR_CH1_DM0_C | F8 |
| AVSS_19 | AB8 | VSS_49 | F9 |
| HDMI/eDP_TX0_AVDD_0V75 | AB9 | VSS_50 | F10 |
| AVSS_20 | AB10 | VSS_51 | F11 |
| VSS_263 | AB11 | DDR_CH1_A1_C | F12 |
| VDD_GPU_MEM_1 | AB12 | VSS_52 | F13 |
| VDD_GPU_1 | AB13 | VSS_53 | F14 |
| VDD_GPU_6 | AB14 | VSS_54 | F15 |
| VDD_GPU_10 | AB15 | VSS_55 | F16 |
| VSS_264 | AB16 | DDR_CH1_ZQ_D | F18 |
| VSS_265 | AB17 | VSS_56 | F19 |
| VSS_266 | AB18 | VSS_57 | F20 |
| VSS_267 | AB19 | VSS_58 | F21 |
| VSS_268 | AB20 | VSS_59 | F22 |
| VDD_NPU_6 | AB21 | VSS_60 | F23 |
| VDD_NPU_5 | AB22 | MIPI_CAMERA3_CLK_M0/HDMI_RX_SCL_M2/I2C8_SCL_M2/UART1_RTSN_M1/PWM14_M2/GPIO1_D6_u | F24 |
| VDD_NPU_2 | AB23 | MIPI_CAMERA4_CLK_M0/PCIE30X2_CLKREQN_M3/HDMI_RX_SDA_M2/I2C8_SDA_M2/UART1_CTSN_M1/PWM15_IR_M3/GPIO1_D7_u | F25 |
| VSS_269 | AB24 | I2S0_SDO1/I2C7_SCL_M0/UART6_TX_M2/SPI1_MISO_M2/GPIO1_D0_d | F26 |
| MIPI_CSI0_AVCC0V75 | AB25 | I2S0_SDO2/I2S0_SDI3/PDM0_SDI1_M0/I2C7_SDA_M0/UART6_RX_M2/SPI1_MOSI_M2/GPIO1_D1_d | F27 |
| MIPI_CSI0_AVCC1V8 | AB26 | I2S0_SDO3/I2S0_SDI2/PDM0_SDI2_M0/I2C1_SCL_M4/UART4_TX_M0/PWM0_M1/SPI1_CLK_M2/GPIO1_D2_d | F28 |
| VSS_270 | AB27 | I2S0_MCLK/I2C6_SDA_M1/UART3_RTSN/PWM3_IR_M2/SPI4_CLK_M0/GPIO1_C2__d | F30 |
| PCIE30X4_BUTTON_RSTN/DP1_HPDIN_M0/MCU_JTAG_TMS_M1/UART9_TX_M2/PWM11_IR_M3/SPI0_CS1_M3/GPIO3_D5_d | AB28 | VSS_61 | F31 |
| VSS_271 | AB29 | PCIE30_PORT0_RX1P | F32 |
| GMAC0_PPSTRING/FSPI_CS1N_M1/HDMI_TX1_SCL_M0/I2C4_SCL_M1/UART7_TX_M0/GPIO2_B5_u | AB30 | PCIE30_PORT0_RX1N | F33 |
| GMAC0_PTP_REFCLK/FSPI_CS0N_M1/HDMI_TX1_SDA_M0/I2C4_SDA_M1/UART7_RX_M0/GPIO2_B4_u | AB31 | DDR_CH0_DQ6_B | G1 |
| VSS_272 | AB32 | DDR_CH0_DQ5_B | G2 |
| GMAC0_MDIO/I2C0_SCL_M1/UART9_CTSN_M0/PWM6_M2/SPI3_MOSI_M0/GPIO4_C5_d | AB33 | VSS_62 | G3 |
| GMAC0_MDC/I2C7_SDA_M1/UART9_RTSN_M0/PWM5_M2/SPI3_MISO_M0/GPIO4_C4_d | AB34 | DDR_CH0_DM0_B | G4 |
| DDR_CH0_DQ10_A | AC1 | VSS_63 | G6 |
| DDR_CH0_DQ11_A | AC2 | DDR_CH1_ZQ_C | G8 |
| VSS_273 | AC3 | DDR_CH1_WCK0P_C | G9 |
| VSS_274 | AC4 | VSS_64 | G10 |
| AVSS_21 | AC5 | DDR_CH1_LP4/4X_CS0_C | G11 |
| HDMI/eDP_TX0_VDD_CMN_1V8 | AC6 | DDR_CH1_A0_C | G12 |
| HDMI/eDP_TX0_VDD_IO_1V8 | AC7 | DDR_CH1_A2_D | G13 |
| AVSS_22 | AC8 | DDR_CH1_A1_D | G14 |
| HDMI/eDP_TX1_AVDD_0V75 | AC9 | VSS_65 | G15 |
| AVSS_23 | AC10 | DDR_CH1_DQS0N_D | G16 |
| VSS_275 | AC11 | DDR_CH1_WCK1N_D | G18 |
| VSS_276 | AC12 | VSS_66 | G19 |
| VDD_GPU_2 | AC13 | VCCIO1_1V8 | G20 |
| VDD_GPU_5 | AC14 | VSS_67 | G21 |
| VDD_GPU_9 | AC15 | VSS_68 | G22 |
| VSS_277 | AC16 | PCIE30_PORT0_AVDD1V8 | G23 |
| VDD_LOGIC_5 | AC17 | PCIE30_PORT0_AVDD0V75 | G24 |
| VDD_LOGIC_4 | AC18 | VSS_69 | G25 |
| VDD_LOGIC_3 | AC19 | PDM0_SDI0_M0/SPI1_CS1_M2/GPIO1_D5_d | G26 |
| VSS_278 | AC20 | I2C3_SCL_M0/UART3_TX_M0/SPI4_MOSI_M0/GPIO1_C1_z | G27 |
| VSS_279 | AC21 | I2C3_SDA_M0/UART3_RX_M0/SPI4_MISO_M0/GPIO1_C0_z | G29 |
| VDD_NPU_4 | AC22 | PCIE20_2_REFCLKN | G30 |
| VDD_NPU_1 | AC23 | PCIE20_2_REFCLKP | G31 |
| VSS_280 | AC24 | VSS_70 | G32 |
| VCCIO6_1V8 | AC25 | PCIE30_PORT0_RX0P | G33 |
| VCCIO6 | AC26 | PCIE30_PORT0_RX0N | G34 |
| VSS_281 | AC27 | DDR_CH0_DQ0_B | H1 |
| GMAC1_TXD0/I2S2_SDO_M1/UART2_RTSN/GPIO3_B3_u | AC28 | DDR_CH0_DQ7_B | H2 |
| GMAC1_TXD1/I2S2_MCLK_M1/UART2_CTSN/GPIO3_B4_u | AC29 | VSS_71 | H3 |
| GMAC0_PPSCLK/TEST_CLKOUT_M1/HDMI_TX1_CEC_M0/UART9_RX_M0/SPI1_CS1_M0/GPIO2_C4_d | AC30 | DDR_CH0_WCK1P_B | H4 |
| GMAC0_RXD3/SDIO_D1_M0/FSPI_D1_M1/UART6_TX_M0/GPIO2_A7_u | AC31 | DDR_CH0_WCK1N_B | H5 |
| GMAC0_RXD2/SDIO_D0_M0/FSPI_D0_M1/UART6_RX_M0/GPIO2_A6_u | AC32 | VSS_72 | H6 |
| GMAC0_TXD2/SDIO_D3_M0/FSPI_D3_M1/I2C8_SDA_M1/UART6_CTSN_M0/GPIO2_B1_u | AC33 | DDR_CH0_ZQ_B | H7 |
| GMAC0_TXD3/SDIO_CMD_M0/I2C3_SCL_M3/GPIO2_B2_u | AC34 | DDR_CH1_WCK0N_C | H9 |
| SDMMC_D1/PDM1_SDI2_M0/JTAG_TMS_M1/I2C3_SDA_M4/UART2_RX_M1/PWM9_M1/GPIO4_D1_u | AD1 | VSS_73 | H10 |
| SDMMC_D0/PDM1_SDI3_M0/JTAG_TCK_M1/I2C3_SCL_M4/UART2_TX_M1/PWM8_M1/GPIO4_D0_u | AD2 | DDR_CH1_LP4/4X_CS1_C | H11 |
| OTP_VDDOTP_0V75 | AD3 | VSS_74 | H12 |
| NC | AD4 | DDR_CH1_VDDQ_CKE | H13 |
| AVSS_24 | AD5 | VSS_75 | H14 |
| HDMI/eDP_TX1_VDD_CMN_1V8 | AD6 | DDR_CH1_A0_D | H15 |
| HDMI/eDP_TX1_VDD_IO_1V8 | AD7 | DDR_CH1_DQS0P_D | H16 |
| AVSS_25 | AD8 | DDR_CH1_WCK1P_D | H18 |
| HDMI/eDP_TX1_VDD_0V75 | AD9 | VSS_76 | H19 |
| AVSS_26 | AD10 | VCCIO4_1V8 | H20 |
| VSS_282 | AD11 | VCCIO4 | H21 |
| VSS_283 | AD12 | VSS_77 | H22 |
| VDD_GPU_3 | AD13 | PCIE30_PORT1_AVDD1V8 | H23 |
| VDD_GPU_4 | AD14 | PCIE30_PORT1_AVDD0V75 | H24 |
| VDD_GPU_8 | AD15 | VSS_78 | H25 |
| VSS_284 | AD16 | VSS_79 | H26 |
| VDD_LOGIC_0 | AD17 | AVSS_1 | H28 |
| VDD_LOGIC_1 | AD18 | PCIE20_2_TXN/SATA30_2_TXN/USB30_SSTXN | H29 |
| VDD_LOGIC_2 | AD19 | PCIE20_2_TXP/SATA30_2_TXP/USB30_SSTXP | H30 |
| VSS_285 | AD20 | AVSS_2 | H31 |
| VSS_286 | AD21 | PCIE20_1_REFCLKP | H32 |
| VDD_NPU_3 | AD22 | PCIE20_1_REFCLKN | H33 |
| VDD_NPU_0 | AD23 | DDR_CH0_DQ2_B | J1 |
| VSS_287 | AD24 | DDR_CH0_DQ1_B | J2 |
| VSS_288 | AD25 | VSS_80 | J3 |
| VSS_289 | AD26 | VSS_81 | J4 |
| GMAC1_RXD2/SDIO_D2_M1/I2S3_LRCK/AUDDSM_LP/FSPI_D2_M2/UART8_TX_M1/SPI4_CLK_M1/GPIO3_A2_u | AD27 | VSS_82 | J5 |
| GMAC1_TXCLK/SDIO_CMD_M1/I2S3_SDI/AUDDSM_RP/UART8_RTSN_M1/SPI4_CS1_M1/GPIO3_A4_d | AD28 | VSS_83 | J6 |
| GMAC1_TXEN/I2S2_SCLK_M1/UART3_TX_M1/PWM12_M0/GPIO3_B5_u | AD29 | DDR_CH0_DQS0N_B | J7 |
| ETH0_REFCLKO_25M/I2S2_SDI_M0/I2C6_SCL_M2/SPI1_CS0_M0/GPIO2_C3_d | AD30 | DDR_CH0_DQS0P_B | J8 |
| GMAC0_RXD1/I2C6_SDA_M2/UART9_TX_M0/SPI1_MOSI_M0/GPIO2_C2_d | AD31 | VSS_84 | J10 |
| GMAC0_RXD0/I2C2_SCL_M1/UART1_CTSN_M0/SPI1_MISO_M0/GPIO2_C1_d | AD32 | VSS_85 | J11 |
| GMAC0_TXD0/I2S2_MCLK_M0/I2C5_SCL_M4/UART1_RX_M0/GPIO2_B6_d | AD33 | VSS_86 | J12 |
| GMAC0_TXD1/I2S2_SCLK_M0/I2C5_SDA_M4/UART1_TX_M0/GPIO2_B7_d | AD34 | VSS_87 | J13 |
| SDMMC_CLK/PDM1_CLK0_M0/TEST_CLKOUT_M0/MCU_JTAG_TMS_M0/UART5_TX_M0/GPIO4_D5_d | AE1 | VSS_88 | J14 |
| SDMMC_CMD/PDM1_CLK1_M0/MCU_JTAG_TCK_M0/UART5_RX_M0/PWM7_IR_M1/GPIO4_D4_u | AE2 | VSS_89 | J15 |
| VSS_290 | AE3 | VSS_90 | J16 |
| HDMI_RX_VPH3V3 | AE4 | VSS_91 | J18 |
| HDMI_RX_DVDD3V3 | AE5 | VSS_92 | J19 |
| AVSS_27 | AE6 | VSS_93 | J20 |
| AVSS_28 | AE7 | VSS_94 | J21 |
| HDMI_RX_AVDD0V75 | AE8 | VSS_95 | J22 |
| AVSS_29 | AE9 | VSS_96 | J23 |
| VSS_291 | AE11 | VSS_97 | J24 |
| VSS_292 | AE12 | VSS_98 | J25 |
| VSS_293 | AE13 | AVSS_3 | J27 |
| VSS_294 | AE14 | AVSS_4 | J28 |
| VSS_295 | AE15 | AVSS_5 | J29 |
| VSS_296 | AE16 | PCIE20_2_RXN/SATA30_2_RXN/USB30_SSRXN | J30 |
| VSS_297 | AE18 | PCIE20_2_RXP/SATA30_2_RXP/USB30_SSRXP | J31 |
| VSS_298 | AE19 | AVSS_6 | J32 |
| VSS_299 | AE20 | PCIE20_1_RXP/SATA30_1_RXP | J33 |
| VSS_300 | AE21 | PCIE20_1_RXN/SATA30_1_RXN | J34 |
| VDD_NPU_MEM_0 | AE22 | DDR_CH0_A4_B | K1 |
| VDD_NPU_MEM_1 | AE23 | DDR_CH0_DQ3_B | K2 |
| VSS_301 | AE24 | VSS_99 | K3 |
| VSS_302 | AE26 | DDR_CH0_WCK0N_B | K4 |
| GMAC1_RXD3/SDIO_D3_M1/I2S3_SDO/AUDDSM_RN/FSPI_D3_M2/UART8_RX_M1/SPI4_CS0_M1/GPIO3_A3_u | AE27 | DDR_CH0_WCK0P_B | K5 |
| GMAC1_TXER/I2S2_SDI_M1/UART2_RX_M2/PWM3_IR_M1/GPIO3_B2_d | AE28 | VSS_100 | K6 |
| GMAC1_MCLKINOUT/I2S2_LRCK_M1/UART3_RX_M1/PWM13_M0/GPIO3_B6_d | AE29 | DDR_CH0_RESET_B | K7 |
| CLK32K_OUT1/GPIO2_C5_d | AE30 | VSS_101 | K8 |
| GMAC0_RXDV_CRS/UART7_RTSN_M0/PWM2_M2/SPI3_CS0_M0/GPIO4_C2_d | AE31 | VSS_102 | K9 |
| GMAC0_RXCLK/SDIO_D2_M0/FSPI_D2_M1/I2C8_SCL_M1/UART6_RTSN_M0/GPIO2_B0_u | AE32 | DDR_CH1_VDDQ_0 | K11 |
| GMAC0_TXCLK/SDIO_CLK_M0/FSPI_CLK_M1/I2C3_SDA_M3/GPIO2_B3_d | AE33 | DDR_CH1_VDDQ_1 | K12 |
| GMAC0_TXEN/I2S2_LRCK_M0/I2C2_SDA_M1/UART1_RTSN_M0/SPI1_CLK_M0/GPIO2_C0_d | AE34 | DDR_CH1_VDDQ_2 | K13 |
| SDMMC_D3/PDM1_SDI0_M0/JTAG_TMS_M0/I2C8_SDA_M0/UART5_RTSN_M0/PWM10_M1/GPIO4_D3_u | AF1 | DDR_CH1_VDDQ_3 | K14 |
| SDMMC_D2/PDM1_SDI1_M0/JTAG_TCK_M0/I2C8_SCL_M0/UART5_CTSN_M0/GPIO4_D2_u | AF2 | DDR_CH1_VDDQ_4 | K15 |
| HDMI_RX_REXT | AF3 | DDR_CH1_PLL_AVDD1V8 | K16 |
| AVSS_30 | AF4 | VSS_103 | K18 |
| HDMI_RX_CLKN | AF5 | VDD_LOGIC_8 | K19 |
| HDMI_RX_CLKP | AF6 | VDD_LOGIC_9 | K20 |
| AVSS_31 | AF7 | VSS_104 | K21 |
| AVSS_32 | AF8 | VSS_105 | K22 |
| AVSS_33 | AF11 | VDD_CPU_BIG1_9 | K23 |
| AVSS_34 | AF12 | VDD_CPU_BIG1_0 | K24 |
| AVSS_35 | AF13 | AVSS_7 | K26 |
| AVSS_36 | AF14 | PCIE20_SATA30_USB30_2_AVDD_1V8 | K27 |
| AVSS_37 | AF15 | PCIE20_SATA30_USB30_2_AVDD_0V85 | K28 |
| AVSS_38 | AF16 | CLK32K_IN/CLK32K_OUT0/GPIO0_B2_u | K29 |
| TSADC_TEST_OUT_TS | AF18 | SPI2_CS0_M2/I2C1_SDA_M1/PWM5_M0/UART0_TX_M1/GPIO0_B1_z | K30 |
| MIPI_D/C_PHY1_VREG | AF19 | AVSS_8 | K31 |
| MIPI_D/C_PHY0_VREG | AF20 | AVSS_9 | K32 |
| AVSS_39 | AF21 | PCIE20_1_TXP/SATA30_1_TXP | K33 |
| VSS_303 | AF22 | PCIE20_1_TXN/SATA30_1_TXN | K34 |
| VSS_304 | AF24 | VSS_106 | L1 |
| VSS_305 | AF25 | DDR_CH0_A5_B | L2 |
| VSS_306 | AF27 | VSS_107 | L3 |
| VSS_307 | AF28 | DDR_CH0_LP4/4X_CKE1/LP5_CS1_B | L4 |
| VSS_308 | AF29 | DDR_CH0_LP4/4X_CKE0/LP5_CS0_B | L5 |
| VSS_309 | AF30 | VSS_108 | L6 |
| VSS_310 | AF31 | DDR_CH0_LP4/4X_CS0_B | L7 |
| VSS_311 | AF32 | DDR_CH0_LP4/4X_CS1_B | L8 |
| GMAC0_TXER/I2C0_SDA_M1/UART7_CTSN_M0/PWM7_IR_M3/SPI3_CLK_M0/GPIO4_C6_d | AF33 | VSS_109 | L9 |
| GMAC0_MCLKINOUT/I2S2_SDO_M0/I2C7_SCL_M1/PWM4_M1/SPI3_CS1_M0/GPIO4_C3_d | AF34 | DDR_CH0_VDDQ_CK | L10 |
| HDMI_TX0_SBDN/eDP_TX0_AUXN | AG1 | DDR_CH1_VDD_0 | L11 |
| HDMI_TX0_SBDP/eDP_TX0_AUXP | AG2 | DDR_CH1_VDD_1 | L12 |
| AVSS_40 | AG3 | DDR_CH1_VDD_2 | L13 |
| HDMI_RX_D0N | AG4 | DDR_CH1_VDD_3 | L14 |
| HDMI_RX_D0P | AG5 | DDR_CH1_PLL_DVDD | L15 |
| AVSS_41 | AG6 | DDR_CH1_PLL_AVSS | L16 |
| AVSS_42 | AG7 | DDR_CH1_VDD_MIF_0 | L17 |
| USB20_HOST0_REXT | AG9 | DDR_CH1_VDD_MIF_1 | L18 |
| AVSS_43 | AG10 | VSS_110 | L19 |
| USB20_AVDD_1V8 | AG11 | VSS_111 | L20 |
| AVSS_44 | AG12 | VSS_112 | L21 |
| TYPEC1_DP1_VDDH_1V8 | AG13 | VSS_113 | L22 |
| TYPEC0_DP0_VDDH_1V8 | AG14 | VDD_CPU_BIG1_8 | L23 |
| AVSS_45 | AG15 | VDD_CPU_BIG1_1 | L24 |
| TYPEC1_DP1_REXT | AG16 | VSS_114 | L25 |
| AVSS_46 | AG18 | AVSS_10 | L26 |
| MIPI_D/C_PHY1_VDD | AG19 | PCIE20_SATA30_1_AVDD_1V8 | L27 |
| MIPI_D/C_PHY0_VDD | AG20 | PCIE20_SATA30_1_AVDD_0V85 | L28 |
| AVSS_47 | AG21 | SPI2_MISO_M2/I2C0_SCL_M0/GPIO0_B3_z | L29 |
| AVSS_48 | AG22 | SPI2_CS1_M2/I2C1_SCL_M1/UART0_RX_M1/GPIO0_B0_z | L30 |
| CIF_D13/PCIE20X1_2_PERSTN_M0/HDMI_RX_CEC_M1/UART4_TX_M1/PWM9_M2/SPI0_MISO_M3/GPIO3_D1_d | AG23 | AVSS_11 | L31 |
| CIF_D15/PCIE30X2_WAKEN_M2/HDMI_RX_SDA_M1/I2C7_SDA_M2/UART9_CTSN_M2/PWM10_M2/SPI0_CLK_M3/GPIO3_D3_d | AG24 | PCIE20_0_REFCLKP | L32 |
| CIF_D14/PCIE30X2_CLKREQN_M2/HDMI_RX_SCL_M1/I2C7_SCL_M2/UART9_RTSN_M2/SPI0_MOSI_M3/GPIO3_D2_d | AG25 | PCIE20_0_REFCLKN | L33 |
| CIF_D10/PCIE30X4_PERSTN_M2/HDMI_TX1_SCL_M1/SPI3_MISO_M3/GPIO3_C6_u | AG26 | DDR_CH0_CKB_B | M1 |
| GMAC1_RXD1/MIPI_CAMERA3_CLK_M1/PWM9_M0/GPIO3_B0_u | AG28 | DDR_CH0_CK_B | M2 |
| GMAC1_RXD0/MIPI_CAMERA2_CLK_M1/PWM8_M0/GPIO3_A7_u | AG29 | VSS_115 | M3 |
| VSS_312 | AG30 | DDR_CH0_A1_B | M5 |
| MIPI_CSI1_D0P | AG31 | VSS_116 | M6 |
| MIPI_CSI1_D0N | AG32 | DDR_CH0_A6_B | M7 |
| MIPI_CSI0_D0P | AG33 | DDR_CH0_A0_B | M8 |
| MIPI_CSI0_D0N | AG34 | VSS_117 | M9 |
| HDMI_TX0_D3N/eDP_TX0_D3N | AH2 | DDR_CH0_VDDQ_0 | M10 |
| HDMI_TX0_D3P/eDP_TX0_D3P | AH3 | DDR_CH0_PLL_AVSS | M11 |
| AVSS_49 | AH4 | DDR_CH0_PLL_AVDD1V8 | M12 |
| HDMI_RX_D1N | AH5 | DDR_CH1_VDDQ_CK | M13 |
| HDMI_RX_D1P | AH6 | VSS_118 | M14 |
| AVSS_50 | AH8 | VSS_119 | M15 |
| USB20_HOST1_REXT | AH9 | VDD_CPU_BIG0_0 | M16 |
| USB20_DVDD_0V75 | AH10 | VDD_CPU_BIG0_9 | M17 |
| AVSS_51 | AH11 | VSS_120 | M18 |
| AVSS_52 | AH12 | VDD_CPU_BIG0_MEM_0 | M19 |
| TYPEC1_DP1_VDD_0V85 | AH13 | VSS_121 | M20 |
| TYPEC0_DP0_VDDA_0V85 | AH14 | VDD_CPU_BIG1_MEM_0 | M21 |
| AVSS_53 | AH15 | VSS_122 | M22 |
| TYPEC0_DP0_REXT | AH16 | VDD_CPU_BIG1_7 | M23 |
| SARADC_AVDD_1V8 | AH18 | VDD_CPU_BIG1_2 | M24 |
| MIPI_D/C_PHY1_VDD_1V2 | AH19 | VSS_123 | M25 |
| MIPI_D/C_PHY0_VDD_1V2 | AH20 | AVSS_12 | M26 |
| AVSS_54 | AH21 | PCIE20_SATA30_0_AVDD_1V8 | M27 |
| AVSS_55 | AH22 | PCIE20_SATA30_0_AVDD_0V85 | M28 |
| AVSS_56 | AH23 | TVSS | M29 |
| CIF_D12/PCIE20X1_2_WAKEN_M0/HDMI_TX0_SDA_M2/I2C5_SDA_M0/UART4_RX_M1/PWM8_M2/SPI3_CLK_M3/GPIO3_D0_u | AH24 | PMIC_INT_L/GPIO0_A7_u | M30 |
| CIF_D9/FSPI_CS1N_M2/PCIE30X4_WAKEN_M2/HDMI_TX1_SDA_M1/UART5_RX_M1/SPI3_CS1_M3/GPIO3_C5_u | AH25 | NPOR_u | M31 |
| CIF_D8/FSPI_CS0N_M2/PCIE30X4_CLKREQN_M2/HDMI_TX1_CEC_M2/UART5_TX_M1/SPI3_CS0_M3/GPIO3_C4_u | AH26 | AVSS_13 | M32 |
| ETH1_REFCLKO_25M/MIPI_CAMERA1_CLK_M1/I2C4_SCL_M0/GPIO3_A6_d | AH27 | PCIE20_0_TXN/SATA30_0_TXN | M33 |
| GMAC1_RXDV_CRS/MIPI_CAMERA4_CLK_M1/UART2_TX_M2/PWM2_M1/GPIO3_B1_d | AH29 | PCIE20_0_TXP/SATA30_0_TXP | M34 |
| GMAC1_RXCLK/SDIO_CLK_M1/MIPI_CAMERA0_CLK_M1/FSPI_CLK_M2/I2C4_SDA_M0/UART8_CTSN_M1/GPIO3_A5_d | AH30 | DDR_CH0_CKB_A | N1 |
| MIPI_CSI1_D1P | AH31 | DDR_CH0_CK_A | N2 |
| MIPI_CSI1_D1N | AH32 | VSS_124 | N3 |
| MIPI_CSI0_D1P | AH33 | DDR_CH0_A3_B | N4 |
| MIPI_CSI0_D1N | AH34 | DDR_CH0_A2_B | N5 |
| HDMI_TX0_D0N/eDP_TX0_D0N | AJ1 | VSS_125 | N6 |
| HDMI_TX0_D0P/eDP_TX0_D0P | AJ2 | DDR_CH0_LP4/4X_CKE1/LP5_CS1_A | N7 |
| AVSS_57 | AJ3 | DDR_CH0_VDDQ_CKE | N8 |
| HDMI_RX_D2N | AJ4 | VSS_126 | N9 |
| HDMI_RX_D2P | AJ5 | DDR_CH0_VDDQ_1 | N10 |
| AVSS_58 | AJ7 | VSS_127 | N11 |
| AVSS_59 | AJ8 | DDR_CH0_PLL_DVDD | N12 |
| AVSS_60 | AJ9 | DDR_CH0_VDD_MIF_0 | N13 |
| USB20_AVDD_3V3 | AJ10 | VSS_128 | N14 |
| AVSS_61 | AJ11 | VSS_129 | N15 |
| AVSS_62 | AJ12 | VDD_CPU_BIG0_1 | N16 |
| TYPEC1_DP1_VDDA_0V85 | AJ13 | VDD_CPU_BIG0_8 | N17 |
| TYPEC0_DP0_VDD_0V85 | AJ14 | VSS_130 | N18 |
| AVSS_63 | AJ15 | VDD_CPU_BIG0_MEM_1 | N19 |
| AVSS_64 | AJ16 | VSS_131 | N20 |
| AVSS_65 | AJ18 | VDD_CPU_BIG1_MEM_1 | N21 |
| MIPI_D/C_PHY1_VDD_1V8 | AJ19 | VSS_132 | N22 |
| MIPI_D/C_PHY0_VDD_1V8 | AJ20 | VDD_CPU_BIG1_6 | N23 |
| AVSS_66 | AJ21 | VDD_CPU_BIG1_3 | N24 |
| AVSS_67 | AJ22 | VSS_133 | N25 |
| AVSS_68 | AJ23 | VSS_134 | N26 |
| CIF_D11/PCIE20X1_2_CLKREQN_M0/HDMI_TX0_SCL_M2/I2C5_SCL_M0/SPI3_MOSI_M3/GPIO3_C7_u | AJ24 | OSC_1V8 | N27 |
| BT1120_D14/PCIE20X1_2_WAKEN_M1/HDMI_TX0_SDA_M0/I2C8_SCL_M3/SPI3_CS0_M1/GPIO4_C0_u | AJ25 | PMUIO1_1V8 | N28 |
| BT1120_D11/PCIE30X4_WAKEN_M1/HDMI_RX_CEC_M0/SATA1_ACT_LED_M0/UART9_RX_M1/PWM12_M1/SPI3_MISO_M1/GPIO4_B5_d | AJ26 | VSS_135 | N29 |
| BT1120_D12/PCIE30X4_PERSTN_M1/HDMI_RX_HPDIN_M0/SATA0_ACT_LED_M0/I2C5_SCL_M1/PWM13_M1/SPI3_MOSI_M1/GPIO4_B6_d | AJ27 | SPI2_MOSI_M2/I2C0_SDA_M0/GPIO0_A6_z | N30 |
| BT1120_D13/PCIE20X1_2_CLKREQN_M1/HDMI_TX0_SCL_M0/I2C5_SDA_M1/SPI3_CLK_M1/GPIO4_B7_u | AJ28 | SPI2_CLK_M2/SDMMC_PWREN/PMU_DEBUG/GPIO0_A5_d | N31 |
| VSS_313 | AJ30 | AVSS_14 | N32 |
| MIPI_CSI1_CLK0P | AJ31 | PCIE20_0_RXP/SATA30_0_RXP | N33 |
| MIPI_CSI1_CLK0N | AJ32 | PCIE20_0_RXN/SATA30_0_RXN | N34 |
| MIPI_CSI0_CLK0P | AJ33 | VSS_136 | P1 |
| MIPI_CSI0_CLK0N | AJ34 | DDR_CH0_A5_A | P2 |
| HDMI_TX0_D1N/eDP_TX0_D1N | AK2 | VSS_137 | P3 |
| HDMI_TX0_D1P/eDP_TX0_D1P | AK3 | DDR_CH0_A2_A | P4 |
| AVSS_69 | AK4 | DDR_CH0_A3_A | P5 |
| AVSS_70 | AK5 | VSS_138 | P6 |
| USB20_HOST0_DP | AK6 | DDR_CH0_LP4/4X_CKE0/LP5_CS0_A | P7 |
| AVSS_71 | AK7 | VSS_139 | P8 |
| TYPEC1_USB20_OTG_ID | AK8 | VSS_140 | P9 |
| TYPEC1_USB20_OTG_DP | AK9 | DDR_CH0_VDDQ_2 | P10 |
| AVSS_72 | AK10 | VSS_141 | P11 |
| AVSS_73 | AK11 | DDR_CH0_VDD_3 | P12 |
| AVSS_74 | AK12 | DDR_CH0_VDD_MIF_1 | P13 |
| AVSS_75 | AK13 | VSS_142 | P14 |
| AVSS_76 | AK14 | VSS_143 | P15 |
| SARADC_IN5 | AK15 | VDD_CPU_BIG0_2 | P16 |
| SARADC_IN2 | AK16 | VDD_CPU_BIG0_7 | P17 |
| SARADC_IN7 | AK17 | VSS_144 | P18 |
| MIPI_DPHY1_RX_D0P/MIPI_CPHY1_RX_TRIO0_B | AK18 | VSS_145 | P19 |
| MIPI_DPHY1_RX_D1P/MIPI_CPHY1_RX_TRIO1_A | AK19 | VSS_146 | P20 |
| MIPI_DPHY1_RX_CLKP/MIPI_CPHY1_RX_TRIO1_C | AK20 | VSS_147 | P21 |
| MIPI_DPHY1_RX_D2P/MIPI_CPHY1_RX_TRIO2_B | AK21 | VSS_148 | P22 |
| MIPI_DPHY1_RX_D3P/NO_USE | AK22 | VDD_CPU_BIG1_5 | P23 |
| AVSS_77 | AK23 | VDD_CPU_BIG1_4 | P24 |
| BT1120_D15/SPDIF1_TX_M2/PCIE20X1_2_PERSTN_M1/HDMI_TX0_CEC_M0/I2C8_SDA_M3/PWM6_M1/SPI3_CS1_M1/GPIO4_C1_d | AK24 | VSS_149 | P25 |
| CIF_HREF/BT1120_D8/I2S1_SDO1_M0/PCIE30X1_1_BUTTON_RSTN/I2C7_SCL_M3/UART8_RTSN_M0/PWM14_M1/SPI0_CS0_M1/GPIO4_B2_u | AK25 | VSS_150 | P26 |
| CIF_CLKIN/BT1120_CLKOUT/I2S1_SDI3_M0/PCIE30X2_PERSTN_M1/I2C6_SDA_M3/UART8_TX_M0/SPI2_CS1_M1/GPIO4_B0_d | AK26 | PMU_0V75 | P27 |
| CIF_D5/BT1120_D5/I2S1_SDI0_M0/PCIE30X1_0_PERSTN_M1/I2C3_SDA_M2/UART3_TX_M2/SPI2_MOSI_M1/GPIO4_A5_d | AK27 | PMUIO2 | P28 |
| VSS_314 | AK28 | I2S1_MCLK_M1/JTAG_TCK_M2/I2C1_SCL_M0/UART2_TX_M0/PCIE30X1_1_CLKREQN_M0/GPIO0_B5_d | P29 |
| VSS_315 | AK29 | I2S1_SDI0_M1/GPU_AVS/UART0_TX_M0/I2C4_SCL_M2/DP1_HPDIN_M1/PWM4_M0/PCIE30X1_0_PERSTN_M0/GPIO0_C5_u | P30 |
| CIF_D0/BT1120_D0/I2S1_MCLK_M0/PCIE30X1_1_CLKREQN_M1/UART9_RTSN_M1/SPI0_MISO_M1/GPIO4_A0_d | AK30 | SDMMC_DET/GPIO0_A4_u | P31 |
| MIPI_CSI1_D2P | AK31 | TSADC_SHUT_ORG/TSADC_SHUT/GPIO0_A1_z | P32 |
| MIPI_CSI1_D2N | AK32 | REFCLK_OUT/GPIO0_A0_d | P33 |
| MIPI_CSI0_D2P | AK33 | VSS_151 | P34 |
| MIPI_CSI0_D2N | AK34 | DDR_CH0_A4_A | R1 |
| HDMI_TX0_D2N/eDP_TX0_D2N | AL1 | DDR_CH0_DQ3_A | R2 |
| HDMI_TX0_D2P/eDP_TX0_D2P | AL2 | VSS_152 | R3 |
| AVSS_78 | AL3 | VSS_153 | R5 |
| AVSS_79 | AL4 | DDR_CH0_LP4/4X_CS0_A | R6 |
| AVSS_80 | AL5 | DDR_CH0_LP4/4X_CS1_A | R7 |
| USB20_HOST0_DM | AL6 | VSS_154 | R8 |
| USB20_HOST1_DP | AL7 | VSS_155 | R9 |
| TYPEC1_USB20_VBUSDET | AL8 | DDR_CH0_VDDQ_3 | R10 |
| TYPEC1_USB20_OTG_DM | AL9 | VSS_156 | R11 |
| TYPEC1_SBU1/DP1_AUXP | AL10 | DDR_CH0_VDD_2 | R12 |
| AVSS_81 | AL11 | VSS_157 | R13 |
| TYPEC0_USB20_OTG_DP | AL12 | VDD_VDENC_0 | R14 |
| AVSS_82 | AL13 | VSS_158 | R15 |
| TYPEC0_USB20_OTG_ID | AL14 | VDD_CPU_BIG0_3 | R16 |
| TYPEC0_SBU1/DP0_AUXP | AL15 | VDD_CPU_BIG0_6 | R17 |
| SARADC_IN1 | AL16 | VSS_159 | R18 |
| SARADC_IN6 | AL17 | VSS_160 | R19 |
| MIPI_DPHY1_RX_D0N/MIPI_CPHY1_RX_TRIO0_A | AL18 | VSS_161 | R20 |
| MIPI_DPHY1_RX_D1N/MIPI_CPHY1_RX_TRIO0_C | AL19 | VSS_162 | R21 |
| MIPI_DPHY1_RX_CLKN/MIPI_CPHY1_RX_TRIO1_B | AL20 | VSS_163 | R22 |
| MIPI_DPHY1_RX_D2N/MIPI_CPHY1_RX_TRIO2_A | AL21 | VSS_164 | R23 |
| MIPI_DPHY1_RX_D3N/MIPI_CPHY1_RX_TRIO2_C | AL22 | VSS_165 | R24 |
| AVSS_83 | AL23 | VSS_166 | R25 |
| MIPI_CAMERA0_CLK_M0/SPDIF1_TX_M1/I2S1_SDO0_M0/PCIE30X1_0_BUTTON_RSTN/SATA2_ACT_LED_M0/I2C6_SCL_M3/UART8_RX_M0/SPI0_CS1_M1/GPIO4_B1_u | AL24 | VSS_167 | R26 |
| VSS_316 | AL25 | PMUIO2_1V8 | R27 |
| CIF_CLKOUT/BT1120_D10/I2S1_SDO3_M0/PCIE30X4_CLKREQN_M1/DP0_HPDIN_M0/SPDIF0_TX_M1/UART9_TX_M1/PWM11_IR_M1/GPIO4_B4_u | AL26 | VSS_168 | R28 |
| CIF_D6/BT1120_D6/I2S1_SDI1_M0/PCIE30X2_CLKREQN_M1/I2C5_SCL_M2/UART3_RX_M2/SPI2_CLK_M1/GPIO4_A6_d | AL27 | I2S1_SCLK_M1/JTAG_TMS_M2/I2C1_SDA_M0/UART2_RX_M0/PCIE30X1_1_WAKEN_M0/GPIO0_B6_d | R29 |
| CIF_D4/BT1120_D4/PCIE30X1_0_WAKEN_M1/I2C3_SCL_M2/UART0_RX_M2/SPI2_MISO_M1/GPIO4_A4_d | AL28 | PDM0_CLK1_M1/PWM2_M0/UART0_RX_M0/I2C4_SDA_M2/DP0_HPDIN_M1/PCIE30X1_0_WAKEN_M0/GPIO0_C4_d | R30 |
| CIF_D3/BT1120_D3/PCIE30X1_0_CLKREQN_M1/UART0_TX_M2/GPIO4_A3_d | AL29 | PMIC_SLEEP2/GPIO0_A3_d | R31 |
| CIF_D1/BT1120_D1/I2S1_SCLK_M0/PCIE30X1_1_WAKEN_M1/UART9_CTSN_M1/SPI0_MOSI_M1/GPIO4_A1_d | AL30 | PMIC_SLEEP1/GPIO0_A2_d | R32 |
| MIPI_CSI1_D3P | AL31 | VSS_169 | R33 |
| MIPI_CSI1_D3N | AL32 | XIN_24M | R34 |
| MIPI_CSI0_D3P | AL33 | DDR_CH0_DQ2_A | T1 |
| MIPI_CSI0_D3N | AL34 | DDR_CH0_DQ1_A | T2 |
| HDMI/eDP_TX0_REXT | AM2 | VSS_170 | T3 |
| HDMI_TX1_D3P/eDP_TX1_D3P | AM3 | DDR_CH0_RESET_A | T4 |
| AVSS_84 | AM4 | DDR_CH0_A6_A | T5 |
| HDMI_TX1_D1P/eDP_TX1_D1P | AM5 | VSS_171 | T6 |
| USB20_HOST1_DM | AM7 | DDR_CH0_A0_A | T7 |
| AVSS_85 | AM8 | DDR_CH0_A1_A | T8 |
| AVSS_86 | AM9 | VSS_172 | T9 |
| TYPEC1_SBU2/DP1_AUXN | AM10 | DDR_CH0_VDDQ_4 | T10 |
| TYPEC0_USB20_OTG_DM | AM12 | VSS_173 | T11 |
| TYPEC0_USB20_VBUSDET | AM14 | DDR_CH0_VDD_1 | T12 |
| TYPEC0_SBU2/DP0_AUXN | AM15 | VSS_174 | T13 |
| SARADC_IN0_BOOT | AM16 | VDD_VDENC_1 | T14 |
| SARADC_IN4 | AM17 | VSS_175 | T15 |
| AVSS_87 | AM18 | VDD_CPU_BIG0_4 | T16 |
| AVSS_88 | AM20 | VDD_CPU_BIG0_5 | T17 |
| AVSS_89 | AM22 | VSS_176 | T18 |
| AVSS_90 | AM23 | VSS_177 | T19 |
| AVSS_91 | AM24 | VSS_178 | T20 |
| CIF_VSYNC/BT1120_D9/I2S1_SDO2_M0/PCIE20X1_2_BUTTON_RSTN/I2C7_SDA_M3/UART8_CTSN_M0/PWM15_IR_M1/GPIO4_B3_u | AM25 | VDD_CPU_LIT_MEM_1 | T21 |
| AVSS_92 | AM26 | VDD_CPU_LIT_MEM_0 | T22 |
| CIF_D7/BT1120_D7/I2S1_SDI2_M0/PCIE30X2_WAKEN_M1/I2C5_SDA_M2/SPI2_CS0_M1/GPIO4_A7_d | AM27 | VSS_179 | T23 |
| AVSS_93 | AM28 | VSS_180 | T24 |
| CIF_D2/BT1120_D2/I2S1_LRCK_M0/PCIE30X1_1_PERSTN_M1/SPI0_CLK_M1/GPIO4_A2_d | AM29 | VSS_181 | T25 |
| VSS_317 | AM30 | VSS_182 | T26 |
| MIPI_CSI1_CLK1P | AM31 | VSS_183 | T27 |
| MIPI_CSI1_CLK1N | AM32 | I2S1_LRCK_M1/PWM0_M0/I2C2_SCL_M0/SPI0_CS1_M0/PCIE30X1_1_PERSTN_M0/GPIO0_B7_d | T28 |
| MIPI_CSI0_CLK1P | AM33 | I2S1_SDI1_M1/NPU_AVS/UART0_RTSN/PWM5_M1/SPI0_CLK_M0/PCIE30X4_CLKREQN_M0/SATA_CP_POD/GPIO0_C6_u | T29 |
| MIPI_CSI0_CLK1N | AM34 | PMIC_SLEEP5/GPIO0_C3_d | T30 |
| HDMI/eDP_TX1_REXT | AN1 | PDM0_CLK0_M1/PWM1_M0/I2C2_SDA_M0/SPI0_MOSI_M0/PCIE30X1_0_CLKREQN_M0/GPIO0_C0_d | T31 |
| HDMI_TX1_SBDP/eDP_TX1_AUXP | AN2 | PMIC_SLEEP4/GPIO0_C2_d | T32 |
| HDMI_TX1_D0P/eDP_TX1_D0P | AN4 | VSS_184 | T33 |
| HDMI_TX1_D1N/eDP_TX1_D1N | AN5 | XOUT_24M | T34 |
| HDMI_TX1_D2P/eDP_TX1_D2P | AN6 | DDR_CH0_DQ0_A | U1 |
| AVSS_94 | AN7 | DDR_CH0_DQ7_A | U2 |
| TYPEC1_SSRX1P/DP1_TX0P | AN8 | VSS_185 | U3 |
| TYPEC1_SSTX1N/DP1_TX1N | AN9 | DDR_CH0_DQS0N_A | U4 |
| TYPEC1_SSRX2P/DP1_TX2P | AN10 | DDR_CH0_DQS0P_A | U5 |
| TYPEC1_SSTX2N/DP1_TX3N | AN11 | DDR_CH0_VDD_0 | U11 |
| AVSS_95 | AN12 | VSS_186 | U12 |
| TYPEC0_SSRX1P/DP0_TX0P | AN13 | VSS_187 | U13 |
| TYPEC0_SSTX1N/DP0_TX1N | AN14 | VDD_VDENC_2 | U14 |
| TYPEC0_SSRX2P/DP0_TX2P | AN15 | VSS_188 | U15 |
| TYPEC0_SSTX2N/DP0_TX3N | AN16 | VSS_189 | U16 |
| SARADC_IN3 | AN17 | VSS_190 | U17 |
| MIPI_DPHY1_TX_D0P/MIPI_CPHY1_TX_TRIO0_B | AN18 | PLL_AVDD1V8 | U18 |
| MIPI_DPHY1_TX_D1P/MIPI_CPHY1_TX_TRIO1_A | AN19 | PLL_AVSS | U19 |
| MIPI_DPHY1_TX_CLKP/MIPI_CPHY1_TX_TRIO1_C | AN20 | VSS_191 | U20 |
| MIPI_DPHY1_TX_D2P/MIPI_CPHY1_TX_TRIO2_B | AN21 | VDD_CPU_LIT_7 | U21 |
| MIPI_DPHY1_TX_D3P/NO_USE | AN22 | VDD_CPU_LIT_0 | U22 |
| AVSS_96 | AN23 | VSS_192 | U23 |
| MIPI_DPHY0_TX_D0P/MIPI_CPHY0_TX_TRIO0_B | AN24 | VSS_193 | U24 |
| MIPI_DPHY0_TX_D1P/MIPI_CPHY0_TX_TRIO1_A | AN25 | VSS_194 | U30 |
| MIPI_DPHY0_TX_CLKP/MIPI_CPHY0_TX_TRIO1_C | AN26 | VSS_195 | U31 |
| MIPI_DPHY0_TX_D2P/MIPI_CPHY0_TX_TRIO2_B | AN27 | PMIC_SLEEP3/GPIO0_C1_d | U32 |
| MIPI_DPHY0_TX_D3P/NO_USE | AN28 | LITCPU_AVS/SPI3_CLK_M2/GPIO0_D3_u | U33 |
| MIPI_DPHY0_RX_D0P/MIPI_CPHY0_RX_TRIO0_B | AN29 | VSS_196 | U34 |
| HDMI_TX1_D3N/eDP_TX1_D3N | AN3 | DDR_CH0_DQ6_A | V1 |
| MIPI_DPHY0_RX_D1P/MIPI_CPHY0_RX_TRIO1_A | AN30 | DDR_CH0_DQ5_A | V2 |
| AVSS_97 | AN31 | VSS_197 | V3 |
| MIPI_DPHY0_RX_CLKP/MIPI_CPHY0_RX_TRIO1_C | AN32 | VSS_198 | V4 |
| MIPI_DPHY0_RX_D2P/MIPI_CPHY0_RX_TRIO2_B | AN33 | VSS_199 | V5 |
| MIPI_DPHY0_RX_D3P/NO_USE | AN34 | DDR_CH0_WCK0N_A | V6 |
| AVSS_98 | AP1 | DDR_CH0_WCK0P_A | V7 |
| HDMI_TX1_D0N/eDP_TX1_D0N | AP4 | VSS_200 | V8 |
| HDMI_TX1_D2N/eDP_TX1_D2N | AP6 | VSS_201 | V9 |
| TYPEC1_USB20_OTG1_REXT | AP7 | VSS_202 | V10 |
| TYPEC1_SSRX1N/DP1_TX0N | AP8 | VSS_203 | V11 |
| TYPEC1_SSTX1P/DP1_TX1P | AP9 | VDD_VDENC_MEM_0 | V12 |
| TYPEC1_SSRX2N/DP1_TX2N | AP10 | VDD_VDENC_MEM_1 | V13 |
| TYPEC1_SSTX2P/DP1_TX3P | AP11 | VDD_VDENC_3 | V14 |
| TYPEC0_USB20_OTG0_REXT | AP12 | VSS_204 | V15 |
| TYPEC0_SSRX1N/DP0_TX0N | AP13 | VDD_LOGIC_6 | V16 |
| TYPEC0_SSTX1P/DP0_TX1P | AP14 | VDD_LOGIC_7 | V17 |
| TYPEC0_SSRX2N/DP0_TX2N | AP15 | VSS_205 | V18 |
| TYPEC0_SSTX2P/DP0_TX3P | AP16 | VSS_206 | V19 |
| AVSS_99 | AP17 | PLL_DVDD0V75 | V20 |
| MIPI_DPHY1_TX_D0N/MIPI_CPHY1_TX_TRIO0_A | AP18 | VDD_CPU_LIT_6 | V21 |
| MIPI_DPHY1_TX_D1N/MIPI_CPHY1_TX_TRIO0_C | AP19 | VDD_CPU_LIT_1 | V22 |
| HDMI_TX1_SBDN/eDP_TX1_AUXN | AP2 | VSS_207 | V23 |
| MIPI_DPHY1_TX_CLKN/MIPI_CPHY1_TX_TRIO1_B | AP20 | VSS_208 | V24 |
| MIPI_DPHY1_TX_D2N/MIPI_CPHY1_TX_TRIO2_A | AP21 | VSS_209 | V25 |
| MIPI_DPHY1_TX_D3N/MIPI_CPHY1_TX_TRIO2_C | AP22 | EMMCIO_1V8 | V26 |
| AVSS_100 | AP23 | VSS_210 | V27 |
| MIPI_DPHY0_TX_D0N/MIPI_CPHY0_TX_TRIO0_A | AP24 | I2S1_SDO3_M1/CPU_BIG1_AVS/I2C1_SDA_M2/HDMI_TX0_SCL_M1/SPI3_CS1_M2/SATA_MP_SWITCH/GPIO0_D5_u | V28 |
| MIPI_DPHY0_TX_D1N/MIPI_CPHY0_TX_TRIO0_C | AP25 | I2S1_SDO2_M1/PDM0_SDI2_M1/PWM3_IR_M0/I2C1_SCL_M2/HDMI_TX0_SDA_M1/SPI3_CS0_M2/PCIE30X2_PERSTN_M0/SATA_CPDET/GPIO0_D4_u | V29 |
| MIPI_DPHY0_TX_CLKN/MIPI_CPHY0_TX_TRIO1_B | AP26 | VSS_211 | V30 |
| MIPI_DPHY0_TX_D2N/MIPI_CPHY0_TX_TRIO2_A | AP27 | I2S1_SDI2_M1/PDM0_SDI0_M1/I2C6_SDA_M0/UART1_RTSN_M2/PWM6_M0/SPI0_MISO_M0/PCIE30X4_WAKEN_M0/GPIO0_C7_d | V31 |
| MIPI_DPHY0_TX_D3N/MIPI_CPHY0_TX_TRIO2_C | AP28 | EMMC_D2/FSPI_D2_M0/GPIO2_D2_u | V32 |
| MIPI_DPHY0_RX_D0N/MIPI_CPHY0_RX_TRIO0_A | AP29 | EMMC_D7/FSPI_CS1N_M0/GPIO2_D7_u | V33 |
| MIPI_DPHY0_RX_D1N/MIPI_CPHY0_RX_TRIO0_C | AP30 | EMMC_CLKOUT/GPIO2_A1_d | V34 |
| MIPI_DPHY0_RX_CLKN/MIPI_CPHY0_RX_TRIO1_B | AP31 | DDR_CH0_DQ4_A | W1 |
| MIPI_DPHY0_RX_D2N/MIPI_CPHY0_RX_TRIO2_A | AP32 | VSS_212 | W2 |
| MIPI_DPHY0_RX_D3N/MIPI_CPHY0_RX_TRIO2_C | AP33 | VSS_213 | W3 |
| AVSS_101 | AP34 | DDR_CH0_WCK1P_A | W4 |
| DDR_CH0_DQ11_B | B1 | DDR_CH0_WCK1N_A | W5 |
| DDR_CH1_DQ11_C | B2 | VSS_214 | W6 |
| DDR_CH1_DQ9_C | B3 | VSS_215 | W7 |
| DDR_CH1_DQ15_C | B4 | DDR_CH0_ZQ_A | W8 |
| DDR_CH1_DQ13_C | B5 | VSS_216 | W9 |
| VSS_5 | B6 | VSS_217 | W10 |
| DDR_CH1_DQ5_C | B7 | VSS_218 | W11 |
| DDR_CH1_DQ7_C | B8 | VSS_219 | W12 |
| DDR_CH1_DQ1_C | B9 | VDD_VDENC_5 | W13 |
| DDR_CH1_DQ3_C | B10 | VDD_VDENC_4 | W14 |
| DDR_CH1_A5_C | B11 | VSS_220 | W15 |
| DDR_CH1_CK_C | B12 | VSS_221 | W16 |
| DDR_CH1_CK_D | B13 | VSS_222 | W17 |
| DDR_CH1_A5_D | B14 | VSS_223 | W18 |
| DDR_CH1_DQ3_D | B15 | VSS_224 | W19 |
| DDR_CH1_DQ1_D | B16 | VSS_225 | W20 |
| DDR_CH1_DQ7_D | B17 | VDD_CPU_LIT_5 | W21 |
| DDR_CH1_DQ5_D | B18 | VDD_CPU_LIT_2 | W22 |
| VSS_6 | B19 | VSS_226 | W23 |
| DDR_CH1_DQ13_D | B20 | VSS_227 | W24 |
| DDR_CH1_DQ15_D | B21 | VCCIO5_1V8 | W25 |
| DDR_CH1_DQ9_D | B22 | VCCIO5 | W26 |
| DDR_CH1_DQ11_D | B23 | VSS_228 | W27 |
| VSS_7 | B24 | PMIC_SLEEP6/PDM0_SDI3_M1/GPIO0_D6_d | W28 |
| HDMI_TX1_SCL_M2/SPI2_MISO_M0/GPIO1_A4_d | B25 | I2S1_SDO1_M1/I2C0_SDA_M2/UART1_RX_M2/HDMI_RX_SCL_M0/SPI3_MOSI_M2/PCIE30X2_WAKEN_M0/HDMI_TX1_CEC_M1/GPIO0_D2_u | W29 |
| HDMI_TX0_HPD_M0/SPI2_MOSI_M0/GPIO1_A5_d | B26 | I2S1_SDO0_M1/CPU_BIG0_AVS/I2C0_SCL_M2/UART0_CTSN/UART1_TX_M2/HDMI_RX_SDA_M0/SPI0_CS0_M0/PCIE30X2_CLKREQN_M0/HDMI_TX0_CEC_M1/GPIO0_D1_u | W30 |
| VSS_8 | B27 | I2S1_SDI3_M1/PDM0_SDI1_M1/I2C6_SCL_M0/UART1_CTSN_M2/PWM7_IR_M0/SPI3_MISO_M2/PCIE30X4_PERSTN_M0/GPIO0_D0_d | W31 |
| PCIE30_PORT1_REF_CLKN | B28 | EMMC_D6/FSPI_CS0N_M0/GPIO2_D6_u | W32 |
| PCIE30_PORT1_TX1N | B29 | EMMC_D1/FSPI_D1_M0/GPIO2_D1_u | W33 |
| PCIE30_PORT1_TX0P | B30 | EMMC_CMD/FSPI_CLK_M0/GPIO2_A0_u | W34 |
| PCIE30_PORT1_RX1N | B31 | DDR_CH0_DQ12_A | Y1 |
| PCIE30_PORT1_RX0P | B32 | DDR_CH0_DQ13_A | Y2 |
| VSS_9 | B33 | VSS_229 | Y3 |
| PCIE30_PORT0_RESREF | B34 | DDR_CH0_DM0_A | Y4 |
| DDR_CH0_DQ9_B | C1 | VSS_230 | Y5 |
| DDR_CH0_DQ10_B | C2 | VSS_231 | Y6 |
| VSS_10 | C3 | VCCIO2 | Y7 |
| VSS_11 | C4 | VSS_232 | Y8 |
| VSS_17 | C10 | VSS_233 | Y9 |
| VSS_18 | C11 | VSS_234 | Y10 |
| VSS_19 | C12 | VSS_235 | Y11 |
| VSS_20 | C13 | VSS_236 | Y12 |
| VSS_21 | C14 | VSS_237 | Y13 |
| VSS_22 | C15 | VSS_238 | Y14 |
| VSS_23 | C16 | VSS_239 | Y15 |
| VSS_24 | C17 | VSS_240 | Y16 |
| VSS_25 | C18 | VSS_241 | Y17 |
| DDR_CH1_RESET_D | C19 | VSS_242 | Y18 |
| VSS_26 | C20 | VSS_243 | Y19 |
| VSS_27 | C21 | VSS_244 | Y20 |
| VSS_28 | C22 | VDD_CPU_LIT_4 | Y21 |
| VSS_29 | C23 | VDD_CPU_LIT_3 | Y22 |
| HDMI_TX1_HPD_M0/SPI2_CLK_M0/GPIO1_A6_d | C24 | VSS_245 | Y23 |
| PDM1_SDI0_M1/PCIE30X1_1_PERSTN_M2/PWM3_IR_M3/SPI2_CS0_M0/GPIO1_A7_u | C25 | VSS_246 | Y24 |
| VSS_30 | C26 | VCCIO3_1V8 | Y26 |
| PDM1_SDI1_M1/PCIE30X4_CLKREQN_M3/SPI2_CS1_M0/GPIO1_B0_u | C27 | GMAC1_PPSCLK/PCIE30X2_BUTTON_RSTN/UART7_RX_M1/SPI1_CLK_M1/GPIO3_C1_d | Y27 |
| VSS_31 | C28 | VSS_247 | Y28 |
| PCIE30_PORT1_TX1P | C29 | GMAC1_PPSTRIG/I2C3_SDA_M1/UART7_TX_M1/SPI1_MISO_M1/GPIO3_C0_d | Y29 |
| VSS_32 | C30 | GMAC1_MDIO/MIPI_TE1/I2C8_SDA_M4/UART7_CTSN_M1/PWM15_IR_M0/SPI1_CS1_M1/GPIO3_C3_d | Y30 |
| PCIE30_PORT1_RX1P | C31 | GMAC1_MDC/MIPI_TE0/I2C8_SCL_M4/UART7_RTSN_M1/PWM14_M0/SPI1_CS0_M1/GPIO3_C2_d | Y31 |
| VSS_33 | C32 | EMMC_D4/I2C1_SCL_M3/UART5_RX_M2/GPIO2_D4_u | Y32 |
| PCIE30_PORT0_TX1P | C33 | EMMC_D0/FSPI_D0_M0/GPIO2_D0_u | Y33 |
| PCIE30_PORT0_TX1N | C34 | EMMC_DATA_STROBE/I2C2_SDA_M2/UART5_CTSN_M1/GPIO2_A2_d | Y34 |

## 3. Caractéristiques électriques {#3-electrical-specifications}

### 3.1 Évaluations absolues {#31-absolute-ratings}

| Paramètres | Groupe d'énergie connexe | Min. | Max. | Unité |
| --- | --- | --- | --- | --- |
| Tension d'alimentation pour processeur | VDD_CPU_BIG0 VDD_CPU_BIG1 VDD_CPU_LIT | -0.3 | 1.1 | V |
| Tension d'alimentation pour mémoire CPU | VDD_CPU_BIG0_MEM VDD_CPU_BIG1_MEM VDD_CPU_LIT_MEM | -0.3 | 1.1 | V |
| Tension d'alimentation pour GPU | VDD_GPU | -0.3 | 1.1 | V |
| Tension d'alimentation pour mémoire GPU | VDD_GPU_MEM | -0.3 | 1.1 | V |
| Tension d'alimentation pour NPU | VDD_NPU | -0.3 | 1.1 | V |
| Tension d'alimentation pour mémoire NPU | VDD_NPU_MEM | -0.3 | 1.1 | V |
| Tension d'alimentation pour VCODEC | VDD_VDENC | -0.3 | 0.95 | V |
| Tension d'alimentation pour mémoire VCODEC | VDD_VDENC_MEM | -0.3 | 0.95 | V |
| Tension d'alimentation pour la logique de base | VDD_LOGIC | -0.3 | 0.95 | V |
| Tension d'alimentation 0.75V | PMU_0V75 PLL_DVDD0V75 USB20_DVDD_0V75 HDMI/eDP_TX0_VDD_0V75 HDMI/eDP_TX0_AVDD_0V75 HDMI/eDP_TX1_VDD_0V75 HDMI/eDP_TX1_AVDD_0V75 HDMI_RX_AVDD0V75 MIPI_CSI0_AVCC0V75 MIPI_CSI1_AVCC0V75 PCIE30_PORT0_AVDD0V75 PCIE30_PORT1_AVDD0V75 OTP_VDDOTP_0V75 | -0.3 | 0.95 | V |
| Tension d'alimentation 0.85V | DDR_CH0_VDD DDR_CH0_VDD_MIF DDR_CH0_PLL_DVDD DDR_CH1_VDD DDR_CH1_VDD_MIF DDR_CH1_PLL_DVDD TYPEC0_DP0_VDD_0V85 TYPEC0_DP0_VDDA_0V85 TYPEC1_DP1_VDD_0V85 TYPEC1_DP1_VDDA_0V85 MIPI_D/C_PHY0_VDD MIPI_D/C_PHY1_VDD PCIE20_SATA30_0_AVDD_0V85 PCIE20_SATA30_1_AVDD_0V85 PCIE20_SATA30_USB30_2_AVDD_0V85 | -0.3 | 1.00 | V |
| Tension d'alimentation 1.2V | MIPI_D/C_PHY0_VDD_1V2 MIPI_D/C_PHY1_VDD_1V2 | -0.3 | 1.35 | V |
| Tension d'alimentation 1.8V | DDR_CH0_PLL_AVDD1V8 DDR_CH1_PLL_AVDD1V8 PLL_AVDD1V8 USB20_AVDD_1V8 TYPEC0_DP0_VDDH_1V8 TYPEC1_DP1_VDDH_1V8 HDMI/eDP_TX0_VDD_CMN_1V8 HDMI/eDP_TX0_VDD_IO_1V8 HDMI/eDP_TX1_VDD_CMN_1V8 HDMI/eDP_TX1_VDD_IO_1V8 MIPI_CSI0_AVCC1V8 MIPI_CSI1_AVCC1V8 MIPI_D/C_PHY0_VDD_1V8 MIPI_D/C_PHY1_VDD_1V8 PCIE20_SATA30_0_AVDD_1V8 PCIE20_SATA30_1_AVDD_1V8 PCIE20_SATA30_USB30_2_AVDD_1V8 PCIE30_PORT0_AVDD1V8 PCIE30_PORT1_AVDD1V8 SARADC_AVDD_1V8 OSC_1V8 | -0.5 | 1.98 | V |
| Tension d'alimentation 3.3V | USB20_AVDD_3V3 HDMI_RX_DVDD3V3 HDMI_RX_VPH3V3 | -0.5 | 3.63 | V |
| 1.8V seulement tension d'alimentation GPIO | PMUIO1_1V8 EMMCIO_1V8 VCCIO1_1V8 VCCIO3_1V8 | -0.5 | 1.98 | V |
| Tension d'alimentation 1.8V/3.3V GPIO | PMUIO2 VCCIO2 VCCIO4 VCCIO5 VCCIO6 | -0.5 | 3.63 | V |
| Tension d'alimentation pour DDR IO (LPDDR4/4X 0.6V; LPDDR5/5X 0.5V) | DDR_CH0_VDDQ DDR_CH0_VDDQ_CK DDR_CH1_VDDQ DDR_CH1_VDDQ_CK | -0.3 | 0.7 | V |
| Tension d'alimentation pour DDR IO (LPDDR4/4X 1.1V; LPDDR5/5X 1.05V) | DDR_CH0_VDDQ_CKE DDR_CH1_VDDQ_CKE | -0.3 | 1.25 | V |
| Température de stockage | Tstg | -40 | 125 | ℃ |
| Température de conjonction maximale | Tj | NA | 125 | ℃ |

Au-delà d'un maximum absolu ou minimum peut endommager définitivement l'appareil. Une exposition prolongée à des conditions maximales absolues peut nuire à la fiabilité.

### 3.2 Conditions d ' exploitation recommandées {#32-recommended-operating-conditions}

| Paramètres | Symbole | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- |
| Tension pour CPU BigCore 0 | VDD_CPU_BIG0 | 0.55 | 0.75 | 1.05 | V |
| Tension pour CPU BigCore 0 Mémoire | VDD_CPU_BIG0_MEM | 0.675 | 0.75 | 1.05 | V |
| Tension pour CPU BigCore 1 | VDD_CPU_BIG1 | 0.55 | 0.75 | 1.05 | V |
| Tension pour mémoire CPU BigCore 1 | VDD_CPU_BIG1_MEM | 0.675 | 0.75 | 1.05 | V |
| Tension pour CPU LitCore et DSU | VDD_CPU_LIT | 0.55 | 0.75 | 0.95 | V |
| Tension pour mémoire CPU LitCore et DSU | VDD_CPU_LIT_MEM | 0.675 | 0.75 | 0.95 | V |
| Tension pour GPU | VDD_GPU | 0.55 | 0.75 | 0.95 | V |
| Tension pour mémoire GPU | VDD_GPU_MEM | 0.675 | 0.75 | 0.95 | V |
| Tension pour NPU | VDD_NPU | 0.55 | 0.75 | 0.95 | V |
| Tension pour mémoire NPU | VDD_NPU_MEM | 0.675 | 0.75 | 0.95 | V |
| Tension pour VCODEC | VDD_VDENC | 0.675 | 0.75 | 0.825 | V |
| Tension pour mémoire VCODEC | VDD_VDENC_MEM | 0.675 | 0.75 | 0.825 | V |
| Tension pour la logique | VDD_LOGIC | 0.675 | 0.75 | 0.825 | V |
| Tension pour PMU | PMU_0V75 | 0.675 | 0.75 | 0.825 | V |
| Puissance numérique GPIO (1.8V seulement) | PMUIO1_1V8, VCCIO1_1V8, VCCIO3_1V8 | 1.65 | 1.8 | 1.95 | V |
| Puissance numérique GPIO (3.3V/1.8V) | PMUIO2, VCCIO2, VCCIO4, VCCIO5, VCCIO6 | 2.7 1.65 | 3.3 1.8 | 3.6 1.95 | V |
| Puissance de l'IO eMMC (1.8V) | EMMCIO_1V8 | 1.65 | 1.8 | 1.95 | V |
| DDR CH0 Puissance logique (0.85V) | DDR_CH0_VDD, DDR_CH0_VDD_MIF, DDR_CH1_VDD, DDR_CH1_VDD_MIF, | 0.675 | 0.85 | 0.935 | V |
| Puissance de DDR CH0_PLL(0.85V) | DDR_CH0_PLL_DVDD, DDR_CH1_PLL_DVDD | 0.675 | 0.85 | 0.8925 | V |
| Puissance de DDR CH0_PLL(1.8V) | DDR_CH0_PLL_AVDD1V8, DDR_CH1_PLL_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| Puissance de la VDDQ LPDDR4 IO | DDR_CH0_VDDQ, DDR_CH0_VDDQ_CK, DDR_CH1_VDDQ, DDR_CH1_VDDQ_CK | 0.57 | 0.6 | 0.63 | V |
| LPDDR4 Retenue IO VDDQ Puissance | DDR_CH0_VDDQ_CKE, DDR_CH1_VDDQ_CKE | 1.045 | 1.1 | 1.155 | V |
| Puissance de la VDDQ LPDDR5 IO | DDR_CH0_VDDQ, DDR_CH0_VDDQ_CK, DDR_CH1_VDDQ, DDR_CH1_VDDQ_CK | 0.475 | 0.5 | 0.525 | V |
| LPDDR5 Retenue IO VDDQ Puissance | DDR_CH0_VDDQ_CKE, DDR_CH1_VDDQ_CKE | 1.0 | 1.05 | 1.1 | V |
| PLL Puissance analogique (0.75V) | PLL_DVDD0V75 | 0.675 | 0.75 | 0.8925 | V |
| PLL Puissance analogique (1.8V) | PLL_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| Puissance analogique USB 2.0 (0.75V) | USB20_DVDD_0V75 | 0.6975 | 0.75 | 0.825 | V |
| Puissance analogique USB 2.0 (1.8V) | USB20_AVDD_1V8 | 1.674 | 1.8 | 1.98 | V |
| Puissance analogique USB 2.0 (3.3V) | USB20_AVDD_3V3 | 3.069 | 3.3 | 3.63 | V |
| Puissance analogique USB & DP (0.85V) | TYPEC0_DP0_VDD_0V85, TYPEC0_DP0_VDDA_0V85, TYPEC1_DP1_VDD_0V85, TYPEC1_DP1_VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| Puissance analogique USB & DP (1.8V) | TYPEC0_DP0_VDDH_1V8, TYPEC1_DP1_VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |
| Puissance analogique de PHY PIPE Combo(0.85V) | PCIE20_SATA30_0_AVDD_0V85, PCIE20_SATA30_1_AVDD_0V85, PCIE20_SATA30_USB30_2_AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| Puissance analogique de PHY PIPE Combo(1.8V) | PCIE20_SATA30_0_AVDD_1V8, PCIE20_SATA30_1_AVDD_1V8, PCIE20_SATA30_USB30_2_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| PCIe30 Puissance analogique (0.75V) | PCIE30_PORT0_AVDD0V75, PCIE30_PORT1_AVDD0V75 | 0.7125 | 0.75 | 0.8925 | V |
| PCIe30 Puissance analogique (1.8V) | PCIE30_PORT0_AVDD1V8, PCIE30_PORT1_AVDD1V8 | 1.71 | 1.8 | 1.89 | V |
| MIPI CSI DPHY Puissance analogique (0.75V) | MIPI_CSI0_AVCC0V75, MIPI_CSI1_AVCC0V75 | 0.675 | 0.75 | 0.825 | V |
| MIPI CSI DPHY Puissance analogique (1.8V) | MIPI_CSI0_AVCC1V8, MIPI_CSI1_AVCC1V8 | 1.62 | 1.8 | 1.98 | V |
| Puissance analogique MIPI DCPHY (0.85V) | MIPI_D/C_PHY0_VDD, MIPI_D/C_PHY1_VDD | 0.7125 | 0.85 | 0.8925 | V |
| Puissance analogique MIPI DCPHY (1.2V) | MIPI_D/C_PHY0_VDD_1V2, MIPI_D/C_PHY1_VDD_1V2 | 1.14 | 1.2 | 1.26 | V |
| Puissance analogique MIPI DCPHY (1.8V) | MIPI_D/C_PHY0_VDD_1V8, MIPI_D/C_PHY1_VDD_1V8 | 1.71 | 1.8 | 1.89 | V |
| Puissance analogique HDMI RX (0.75V) | HDMI_RX_AVDD0V75 | 0.675 | 0.75 | 0.825 | V |
| Puissance analogique HDMI RX (3.3V) | HDMI_RX_DVDD3V3 | 3.135 | 3.3 | 3.465 | V |
| Puissance analogique HDMI RX (3.3V) | HDMI_RX_VPH3V3 | 3.135 | 3.3 | 3.465 | V |
| Alimentation numérique HDMI/eDP TX (0.75V) | HDMI/eDP_TX0_VDD_0V75, HDMI/eDP_TX1_VDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP Puissance analogique TX (0.75V) | HDMI/eDP_TX0_AVDD_0V75, HDMI/eDP_TX1_AVDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP Puissance analogique TX (1.8V) | HDMI/eDP_TX0_VDD_CMN_1V8, HDMI/eDP_TX1_VDD_CMN_1V8 | 1.62 | 1.8 | 1.98 | V |
| HDMI/eDP Puissance analogique TX (1.8V) | HDMI/eDP_TX0_VDD_IO_1V8, HDMI/eDP_TX1_VDD_IO_1V8 | 1.62 | 1.8 | 1.98 | V |
| SARADC Puissance analogique (1.8V) | SARADC_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| Puissance analogique OTP (0.75V) | OTP_VDDOTP_0V75 | 0.675 | 0.75 | 0.825 | V |
| Puissance analogique OSC(1.8V) | OSC_1V8 | 1.65 | 1.8 | 1.95 | V |
| Fréquence d'entrée de l'horloge OSC |  | NA | 24 | NA | MHz |
| Fréquence max du processeur |  | NA | NA | 2.2-2.4 | GHz |
| Fréquence maximale du GPU |  | NA | NA | 1000 | MHz |
| Fréquence NPU max |  | NA | NA | 1000 | MHz |
| Température de fonctionnement ambiante | TA | 0 | NA | 80 | ℃ |

La ligne GPIO à double tension énumère les valeurs en mode 3.3V d'abord et en mode 1.8V ensuite. Les cotes absolues ne sont pas la plage de fonctionnement recommandée. Les cellules NA et les cellules vierges conservent la signification de la source; aucune limite non précisée n'a été déduite.

### 3.3 Caractéristiques en courant continu {#33-dc-characteristics}

|  | Paramètres | Symbole | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Numérique 3.3V/1.8V GPIO @3.3V | Entrée basse tension | VIL | VSS | NA | 0.3*VDDO | V |
| Numérique 3.3V/1.8V GPIO @3.3V | Puissance élevée d'entrée | VIH | 0.7*VDDO | NA | VDDO | V |
| Numérique 3.3V/1.8V GPIO @3.3V | Sortie basse tension | VOL | VSS | NA | * DDJ | V |
| Numérique 3.3V/1.8V GPIO @3.3V | Puissance de sortie haute tension | VOH | 0,75*DJV | NA | DVDD | V |
| Numérique 3.3V/1.8V GPIO @3.3V | Résistant au tirage | RRPU | 10 | NA | 100 | Kohm |
| Numérique 3.3V/1.8V GPIO @3.3V | Résistant à la traction | RRPD | 10 | NA | 100 | Kohm |
| Numérique 3.3V/1.8V GPIO @1.8V | Entrée basse tension | VIL | VSS | NA | 0.3*VDDO | V |
| Numérique 3.3V/1.8V GPIO @1.8V | Puissance élevée d'entrée | VIH | 0.7*VDDO | NA | VDDO | V |
| Numérique 3.3V/1.8V GPIO @1.8V | Sortie basse tension | VOL | VSS | NA | * DDJ | V |
| Numérique 3.3V/1.8V GPIO @1.8V | Puissance de sortie haute tension | VOH | 0,75*DJV | NA | DVDD | V |
| Numérique 3.3V/1.8V GPIO @1.8V | Résistant au tirage | RRPU | 10 | NA | 50 | Kohm |
| Numérique 3.3V/1.8V GPIO @1.8V | Résistant à la traction | RRPD | 10 | NA | 50 | Kohm |
| 1.8V numérique seulement GPIO @1.8V | Entrée basse tension | VIL | VSS | NA | 0.3*VDDO | V |
| 1.8V numérique seulement GPIO @1.8V | Puissance élevée d'entrée | VIH | 0.7*VDDO | NA | VDDO | V |
| 1.8V numérique seulement GPIO @1.8V | Sortie basse tension | VOL | VSS | NA | * DDJ | V |
| 1.8V numérique seulement GPIO @1.8V | Puissance de sortie haute tension | VOH | 0,75*DJV | NA | DVDD | V |
| 1.8V numérique seulement GPIO @1.8V | Résistant au tirage | RRPU | 10 | NA | 50 | Kohm |
| 1.8V numérique seulement GPIO @1.8V | Résistant à la traction | RRPD | 10 | NA | 50 | Kohm |
| eMMC IO @ 1.8V | Entrée basse tension | VIL | VSS | NA | 0.35*DVDD | V |
| eMMC IO @ 1.8V | Puissance élevée d'entrée | VIH | 0.65*DVDD | NA | DVDD | V |
| eMMC IO @ 1.8V | Sortie basse tension | VOL | VSS | NA | 0.45 | V |
| eMMC IO @ 1.8V | Puissance de sortie haute tension | VOH | DVDD-0.45 | NA | DVDD | V |
| eMMC IO @ 1.8V | Résistant au tirage | RRPU | 10 | NA | 50 | Kohm |
| eMMC IO @ 1.8V | Résistant à la traction | RRPD | 10 | NA | 50 | Kohm |
| DDR IO | Entrée basse tension | VIL | NA | NA | Vref-0,14 | V |
| DDR IO | Puissance élevée d'entrée | VIH | Vref+0,14 | NA | NA | V |
| DDR IO | Tension du journal de sortie | VOL | NA | NA | 0.2 | V |
| DDR IO | Puissance de sortie haute tension | VOH | 0.25 | NA | NA | V |
| DDR IO | Entrée Faible Courant | IIL | -100/-500 | NA | 100/500 | Salle/Hot uA |
| DDR IO | Entrées Haute Courant | IIH | -100/-500 | NA | 100/500 | Salle/Hot uA |

### 3.4 Caractéristiques électriques générales des OI {#34-general-io-electrical-characteristics}

|  | Paramètres | Symbole | État d'essai | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Numérique 3.3V/1.8V GPIO @3.3V | Courant de fuite d'entrée | IPAD | DVDD=Max, VPAD=0V ou DVDD | -10 | NA | 10 | uA |
| Numérique 3.3V/1.8V GPIO @3.3V | Entrée Hystéries pour l'opération de trigger Schmitt | VH |  | 0,08* VDDO | NA | NA | V |
| Numérique 3.3V/1.8V GPIO @3.3V | Courant de résistance à l'entrée | IRPU | VPAD = 0V | -20 | NA | -180 | uA |
| Numérique 3.3V/1.8V GPIO @3.3V | Courant de résistance à la traction d'entrée | IRPD | VPAD = VDDO | 20 | NA | 180 | uA |
| Numérique 3.3V/1.8V GPIO @1.8V | Courant de fuite d'entrée | IPAD | DVDD=Max, VPAD=0V ou DVDD | -10 | NA | 10 | uA |
| Numérique 3.3V/1.8V GPIO @1.8V | Entrée Hystéries pour l'opération de trigger Schmitt | VH |  | 0,1* VDDO | NA | NA | V |
| Numérique 3.3V/1.8V GPIO @1.8V | Courant de résistance à l'entrée | IRPU | VPAD = 0V | -20 | NA | -180 | uA |
| Numérique 3.3V/1.8V GPIO @1.8V | Courant de résistance à la traction d'entrée | IRPD | VPAD = VDDO | 20 | NA | 180 | uA |
| 1.8V numérique seulement GPIO @1.8V | Courant de fuite d'entrée | IPAD | DVDD=Max, VPAD=0V ou DVDD | -10 | NA | 10 | uA |
| 1.8V numérique seulement GPIO @1.8V | Entrée Hystéries pour l'opération de trigger Schmitt | VH |  | 0,1* VDDO | NA | NA | V |
| 1.8V numérique seulement GPIO @1.8V | Courant de résistance à l'entrée | IRPU | VPAD = 0V | -20 | NA | -170 | uA |
| 1.8V numérique seulement GPIO @1.8V | Courant de résistance à la traction d'entrée | IRPD | VPAD = VDDO | 20 | NA | 170 | uA |
| eMMC IO @ 1.8V | Courant de fuite d'entrée | IPAD | DVDD=Max, VPAD=0V ou DVDD | -10 | NA | 10 | uA |
| eMMC IO @ 1.8V | Entrée Hystéries pour l'opération de trigger Schmitt | VH |  | 0.1* DVDD | NA | NA | V |
| eMMC IO @ 1.8V | Courant de résistance à l'entrée | IRPU | VPAD = 0V | -20 | NA | -170 | uA |
| eMMC IO @ 1.8V | Courant de résistance à la traction d'entrée | IRPD | VPAD = VDDO | 20 | NA | 170 | uA |

Notes aux points 3.3 et 3.4: VDDO et DVDD indiquent tous deux les alimentations en IO. Les courants de traction négatifs conservent leur placement MIN/MAX d'origine; ne pas échanger les colonnes.

### 3.5.1 INT PLL {#351-int-pll}

| Paramètres | Symbole | État d'essai | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Fréquence de l'horloge d'entrée | FFIN |  | 4.5 | - | 300 | MHz |
| Fréquence de référence (FFIN/p) | FFREE |  | 4.5 | 7 | 12 | MHz |
| Fréquence de sortie de PLL , | FFOUT |  | 35.2 | - | 4500 | MHz |
| Fréquence de sortie de VCO , | FFVCO |  | 2250 | - | 4500 | MHz |
| Heure de verrouillage | TLT | Mesuré à toutes les gammes FFIN et FFOUT. RESETB=Haute | - | - | 150 | Cycles |

### 3.5.2 CRF PLL {#352-frac-pll}

| Paramètres | Symbole | État d'essai | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Fréquence de l'horloge d'entrée | FFIN |  | 6 | - | 300 | MHz |
| Fréquence de référence (FFIN/p) | FFREE |  | 6 | 20 | 30 | MHz |
| Fréquence de sortie de PLL , | FFOUT |  | 35.2 | - | 4500 | MHz |
| Fréquence de sortie de VCO , | FFVCO |  | 2250 | - | 4500 | MHz |
| Heure de verrouillage | TLT | Mesuré à toutes les gammes FFIN et FFOUT. RESETB=Haute | - | - | 500 | Cycles |

### 3.5.3 DDR PLL {#353-ddr-pll}

| Paramètres | Symbole | État d'essai | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Fréquence de l'horloge d'entrée | FFIN |  | 6 | - | 300 | MHz |
| Fréquence de référence (FFIN/p) | FFREE |  | 6 | 20 | 30 | MHz |
| Fréquence de sortie de PLL , | FFOUT |  | 51.6 | - | 6600 | MHz |
| Fréquence de sortie de VCO , | FFVCO |  | 3300 | - | 6600 | MHz |
| Heure de verrouillage | TLT | Mesuré à toutes les gammes FFIN et FFOUT. RESETB=Haute | - | - | 500 | Cycles |

Note 1 de PLL : p est la valeur du diviseur d'entrées.

### 3.6 PCIe2/SATA {#36-pcie2sata}

| Paramètres | Symbole | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- |
| Émetteur |  |  |  |  |  |
| Échangage différentiel de tension de sortie TX de pic-peak | VTX_DIFF_PP | 800 | 1000 | 1200 | mV |
| Échangage différentiel de tension de sortie TX de faible puissance de pointe | VTX_DIFF_PP_LOW | 400 | NA | 1200 | mV |
| L'impédance de sortie | RTX_DIFF_DC | 80 | 100 | 120 | ohm |
| Correspondance de résistance à la sortie unique | RTX_DC_OFFSET | NA | NA | 5 | % |
| Tension de sortie du mode commun de l'émetteur | VTX_DC_CM | 400 | NA | 800 | mV |
| Interchange maximal entre TXP et TXM pour le temps et l'ampli | VTX_CM_AC_PP_ACTIVE | NA | NA | 50 | mV |
| La quantité de changement de tension autorisée pendant la détection du récepteur | VTX_RCV_DETECT | NA | NA | 600 | mV |
| TX de-accentuation | VTX_DE_RATIO | 3.0 | 3.5 | 4.0 | dB |
| Capacitateur de couplage AC(USB3.1/PCIe) | CAC_COUPLING | 75 | NA | 200 | nF |
| Capacitateur de couplage AC(SATA) |  | 6 | NA | 12 | nF |
| Temps de montée de la production pour 20 à 80 % | Tr | 25 | NA | NA | ps |
| Temps de chute de la production de 20 à 80 % | Tf | 25 | NA | NA | ps |
| Limite du court-circuit de l'émetteur | ITX_SHORT | NA | NA | 20 | mA |
| Ecart différentiel de sortie | TSKEW_DIFF | -15 | NA | 15 | ps |
| Récepteur |  |  |  |  |  |
| Échangage de tension d'entrée | VRXDPP_C | 250 | NA | 1200 | mVpp |
| L'impédance différentielle d'entrée | RRXD_C | 80 | 100 | 120 | Ohm |
| Correspondance de résistance à une entrée unique | RRXD_C_MS | NA | NA | 5 | % |

### 3.7 CANDIDAT MIPI {#37-mipi-cdphy}

| Paramètres | Symbole | Descriptif | État d'essai | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LP-RX | VIH | Tension d'entrée Logic1 | Toutes les conditions | 880 | NA | NA | mV |
| LP-RX | VIL | Tension d'entrée Logic0, non en état ULPS | Toutes les conditions | NA | NA | 550 | mV |
| Étalonnage du squelette | Tskewcal (initiale) | Durée pour laquelle l'émetteur conduit le modèle d'étalonnage de la broche dans le mode d'étalonnage initial de la broche | >1.5Gbps | NA | NA | 100 | nous |
| Étalonnage du squelette | Tskewcal (initiale) | Durée pour laquelle l'émetteur conduit le modèle d'étalonnage de la broche dans le mode d'étalonnage initial de la broche | >1.5Gbps | 2^15 | NA | NA | UI |
| Étalonnage du squelette | Tskewcal (périodique) | Durée pour laquelle l'émetteur conduit le modèle d'étalonnage de la broche en mode d'étalonnage périodique de la broche | >1.5Gbps (facultatif) | NA | NA | 10 | nous |
| Étalonnage du squelette | Tskewcal (périodique) | Durée pour laquelle l'émetteur conduit le modèle d'étalonnage de la broche en mode d'étalonnage périodique de la broche | >1.5Gbps (facultatif) | 2^13 | NA | NA | UI |

### 3.8 DIPI CSI DPHY {#38-mipi-csi-dphy}

| Paramètres | Symbole | Min. | Tapez | Max. | Unités |
| --- | --- | --- | --- | --- | --- |
| Interactions en mode courant au-delà de 450 MHz | ΔVCMRX(HF) | NA | NA | 100 | mV |
| Interactions en mode courant au-delà de 450 MHz | ΔVCMRX(HF) | NA | NA | 50 | mV |
| Interactions de modes communs 50MHz-450MHz | ΔVCMRX(LF) | -50 | NA | 50 | mV |
| Interactions de modes communs 50MHz-450MHz | ΔVCMRX(LF) | -25 | NA | 25 | mV |
| Fin de mode courant | CCM | NA | NA | 60 | pF |
| Rejet d'impulsions d'entrée | eSPIKE | NA | NA | 300 | V.ps |
| Réponse minimale à la largeur de l'impulsion | TMIN-RX | 20 | NA | NA | ns |
| Amplitude maximale d'interférence | VINT | NA | NA | 200 | mV |
| Fréquence d'interférence | fINT | 450 | NA | NA | MHz |

### 3.9 DDAR {#39-saradc}

| Paramètres | Symbole | État d'essai | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Résolution |  |  | NA | 12 | NA | Peu |
| Plage d'entrée Anglog | AIN |  | AVSS18 | NA | AVDD18 | V |
| Non-Linéarité différentielle | DNL | PD = Fs faibles = 1MS/s FCLK = 20MHz FSOC = 1MHz FAIN = 10kHz vague de rampe | NA | ±1.0 | ±3.0 | LSB |
| Non-Linéarité intégrale | INL | PD = Fs faibles = 1MS/s FCLK = 20MHz FSOC = 1MHz FAIN = 10kHz vague de rampe | NA | ±2.0 | ±6.0 | LSB |
| Erreur de tension de la partie supérieure de la commande offset | EOT | PD = Fs faibles = 1MS/s FCLK = 20MHz FSOC = 1MHz FAIN = 10kHz vague de rampe | NA | ±10 | ±20 | LSB |
| Erreur de tension de la partie inférieure de la tension de rupture | EOB | PD = Fs faibles = 1MS/s FCLK = 20MHz FSOC = 1MHz FAIN = 10kHz vague de rampe | NA | ±10 | ±20 | LSB |

### 3.10 TSADC {#310-tsadc}

| Paramètres | Symbole | État d'essai | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Précision de -40°C à 125°C | TJACC | Temps: -40 ~ 125°C Alimentation: 1.62V ~ 1.98V | NA | ±3 | ±5 | ℃ |
| Plage de température de détection | TRANGE |  | -40 | NA | 125 | ℃ |
| Résolution | TLSB |  | NA | 1 | NA | ℃ |

## 4. Gestion thermique {#4-thermal-management}

Pour la fiabilité et le fonctionnement, la température maximale absolue de jonction doit rester inférieure à 125°C. Les valeurs thermiques du colis sont des références de simulation et doivent être vérifiées par rapport aux essais physiques. Le PCB de référence a 10 couches, dimensions 114mm x 101mm, à 25°C ambiante.

| Paramètre | Symbole | Typique | Unité |
| --- | --- | --- | --- |
| Résistance thermique de la jonction à l'ambient | 𝜽 𝑱𝑨 | 8.7 | (℃/𝑾) |
| Résistance thermique de la jonction à la rupture | 𝜽 𝑱𝑩 | 3.5 | (℃/𝑾) |
| Résistance thermique de la jonction au cas par cas | 𝜽 𝑱𝑪 | 0.12 | (℃/𝑾) |

## Rapprochement des versions et ambiguïtés de source {#version-reconciliation-and-source-ambiguities}

- Rev 1.7 énumère le fonctionnement ambiant −20–85°C; Rev 2.0 spécifie 0–80°C. La table actuelle utilise 2.0; la gamme plus ancienne n'est pas une garantie courante.
- Chez la balle E26, GPIO1_B6_d en 1.7 change pour GPIO1_B6_u en 2.0. D'autres fonctions multiplexées restent attachées à cette balle.
- PMUIO2_1V8/VCCIO2_1V8/VCCIO4_1V8/VCCIO5_1V8/VCCIO6_1V8 dans les anciennes tables de tension sont renommés PMUIO2/VCCIO2/VCCIO4/VCCIO5/VCCIO6.
- Les exigences relatives au calendrier LPDDR5X et à l'affichage/VOP sont ajoutées. La formulation de la caméra CPHY passe de 2.5Gbps à 2,5 Gsps par voie. L'ancien diagramme de blocs indique Mali-G610 MC4; le nouveau diagramme et le texte de caractéristiques disent MP4.
- Le paragraphe 1.2.10 du Rev 1.7 indique que le RGB peut atteindre 8bits sous BT.1120; le paragraphe 2.0 supprime cette déclaration. Il est conservé ici uniquement comme information de version ancienne, et non comme une capacité de courant supplémentaire.
- La source répète le tableau 3-10 pour le DPHY du MIPI CSI et le SARADC. Il donne deux maxima d'interférence HF à mode commun (100/50mV) et deux gammes de LF (−50-50/−25-25mV) sans autres conditions; les deux lignes restent.
- La source place DDR IO VOH=0.25V dans MIN et VOL=0.2V dans MAX; la mise en page est conservée. Les conditions d'essai TSADC ne s'appliquent qu'à sa ligne de précision.
- La section 4 exige une température de jonction inférieure à 125°C, tandis que la table de cotation absolue indique la valeur maximale de 125°C. Les deux libellés sont conservés. Cette fiche technique ne contient pas de chapitre sur la carte de registre.

## Références officielles {#official-references}

- [Documentation ArmSoM](https://docs.armsom.org/)
- [Rockchip](https://www.rock-chips.com/)

{% endraw %}
