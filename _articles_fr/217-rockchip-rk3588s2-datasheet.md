---
title: 'Fiche technique Rockchip RK3588S2: spécifications, broches et limites électriques'
description: 'Fiche technique Rockchip RK3588S2: spécifications, broches et limites électriques — Rev1.2'
excerpt: 'Fiche technique Rockchip RK3588S2: spécifications, broches et limites électriques'
translation_key: 217-rockchip-rk3588s2-datasheet
slug: 217-rockchip-rk3588s2-datasheet
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588S2
- fiche technique
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Fiche technique Rockchip RK3588S2: spécifications, broches et limites électriques

Cette référence de plateforme ArmSoM décrit la puce RK3588S2, et non une revendication de compatibilité de la carte. Vérifier l'appareil exact, le schéma, les rails électriques et les BSP. Les chiffres et les données de performance sont des matériaux de référence Rockchip; aucun test matériel ArmSoM n'a été effectué. Aucune version SDK ou noyau n'est spécifiée.

Sources : Anglais RK3588S2 Rev1.2, 2024-12-12 et Rev1.0, 2023-11-01, chacune de 35 pages, respectivement dans les répertoires CN/EN. Le Rev1.2 est primaire; tous les chiffres sont ses originaux anglais.

## 1.1 {#11}

RK3588S2 est un processeur de faible puissance et haute performance pour PC à base d'ARM, appareils de calcul de bord, appareils Internet mobiles personnels et autres applications multimédias numériques. Il intègre quatre cœurs Cortex-A76 et quatre cœurs Cortex-A55, chacun avec un coprocesseur NEON. Les moteurs matériels accélèrent les applications exigeantes. Le décodage vidéo prend en charge les données H.265 et VP9 à 8K@60fps, H.264 à 8K@30fps et AV1 à 4K@60fps. H.264 et H.265 support de codage 8K@30fps; un codage/décodage JPEG de haute qualité et un prétraitement et posttraitement d'images dédiés sont également intégrés. Le GPU 3D prend en charge OpenGLES 1.1, 2.0 et 3.2, OpenCL jusqu'à 2.2 et Vulkan 1.2. Un moteur 2D dédié avec un MMU accélère les opérations d'affichage. Le FSI entièrement basé sur le matériel supporte jusqu'à 48 mégapixels et accélère HDR, 3A, LSC, 3DNR, 2DNR, aiguiser, dehaze, la correction des yeux de poisson et la correction gamma. Le NPU prend en charge les opérations INT4/INT8/INT16/FP16 mixtes et jusqu'à 6 TOPS; les modèles de TensorFlow, MXNet, PyTorch et Caffe peuvent être convertis. L'interface mémoire externe à quatre canaux prend en charge les besoins en bande passante de LPDDR4/LPDDR4X/LPDDR5/LPDDR5X et les exigences exigeantes en matière de bande passante. Un ensemble complet d'interface périphérique prend en charge des applications flexibles.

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

Entrées vidéo. Un combo MIPI DPHY/CPHY PHY prend en charge DPHY1.2 avec quatre voies à 2.5Gbps/lane ou CPHY1.1 avec trois trios at2,5Gsps/trio. Quatre interfaces CSI DPHY1.2 offrent deux voies chacune à 2.5Gbps/lane; les paires se combinent en quatre voies. Combinés de caméras : un DCPHY plus quatre CSI DPHY à deux voies prend en charge cinq caméras; un DCPHY plus deux CSI DPHY à quatre voies prend en charge trois. Une norme8/10/12/16-bit DVP accepte jusqu'à 150MHz, BT.601/BT.656/BT.1120, avec polarité configurable pixel_clk/hsync/vsync.

## 1.2.9 {#129}

Processeur de signal d'image. VICAP prend en charge BT601/BT656/BT1120 et six interfaces MIPI CSI/DSI avec jusqu'à quatre ID chacun; formats CSI RAW8/10/12/14 et YUV422; modes de canaux virtuels, de codes d'identification et de compteurs de lignes HDR; et passe-passage RAW à ISP0/1. La valeur maximale est 48M 8064x6048@15 avec un ISP double, 32M 6528x4898@30 avec un ISP double, ou 16M 4672x3504@30 avec un ISP. Le traitement comprend des statistiques 3A (AE/histogramme, AF, AWB), l'élimination du bruit de la pattern fixe du FPN, la correction au niveau noir du BLC, la correction statique/dynamique du groupe de pixel défectueux du DPCC, l'autofocus de détection de phase du PDAF, l'ombrage de la lentille LSC, la dénusion brute temporelle Bayer-2DNR spatial/Bayer-3DNR, la correction chromatique-aberration du CAC, la fusion HDR à trois images, CRD compression dynamique-range / cartographie de tons, correction de l'iméquilibre vert GIC, amélioration adaptative avancée Debayer avec correction chromatique-aberration, matrices de couleur CCM/CSM et RGB2YUV, correction gamma de sortie, amélioration automatique des effets, palette client 3DLUT, correction horizontale de la distorsion de la lentille LDPH, dénigrement spatial YUV-2DNR, affûtage et filtrage des limites, masque de confidentialité CMSK, Réemploi local GAIN et ISP par plusieurs capteurs. La correction Fisheye accepte RASTER YUV422SP/YUV422I/YUV420SP et produit les mêmes formats RASTER ou FBCE YUV422SP/YUV420SP. Les densités de grille sont de 16x8 ou 32x16, facteur de réduction jusqu'à 4, résolution 128x128–4095x4095, bitubique Y et interpolation C bilinéaire.

## 1.2.10 {#1210}

Affichez les interfaces. Une interface HDMI/eDP TX prise en charge x1/x2/x4, mais HDMI et eDP ne peuvent pas fonctionner simultanément sur la même interface. Taux de HDMI FRL: 3/6/8/10/12Gbps; eDP: 1.62/2.7/5.4Gbps. L'IMHD atteint 7680x4320@60Hz, eDP 4K@60Hz. HDMI prend en charge RGB/YUV jusqu'à 10 bits, DSC1.2a et HDCP2.3; eDP prend en charge RGB/YCbCr4:4:4/YCbCr4:2:2, 8/10 bits par composant et HDCP1.3. Le timing HDMI devrait suivre CTA-861; pour les chronométrages non standard, HSYNC/HBP/HFP devrait s'aligner sur 4 pixels. Une interface DP TX1.4a combine avec USB3.1 Gen1 et prend en charge les voies 1/2/4, 1.62/2.7/5.4/8.1Gbps sérialisateurs, jusqu'à 7680x4320@30Hz, RGB/YUV jusqu'à 10 bits, SST, Mode Alt DP Type-C et HDCP2.3/1.3. Suivez le timing CTA-861; les minima HSYNC/HBP/HFP non standard sont de 16 pixels. Deux interfaces MIPI supportent DPHY2.0 avec 4 voies jusqu'à 4.5Gbps/lane ou CPHY1.1 avec 3 trios jusqu'à 2.0Gsps/trio, jusqu'à 4K@60Hz, mode double affichage gauche/droite, RGB jusqu'à 10 bits et DSC1.1/1.2a. Les minima HSYNC/HBP/HFP sont de 4 pixels; HTOTAL/HACTIF doit s'aligner sur 4 pixels; HSYNC/HBP/HFP doit également s'aligner sur 4 pixels (symboles de source HYSNC dans cette dernière recommandation). BT.1120 prise en charge 1920x1080@60Hz et jusqu'à 150MHz. BT.1120 prend également en charge RGB jusqu'à 8bit.

## 1.2.11 {#1211}

Processeur de sortie vidéo. Sorties maximales : Vidéo Port0 7680x4320@60Hz; Port1 et Port2 chacune 4096x4320@60Hz; Port3 2048x1080@60Hz. Cluster0/1/2/3 chacun supporte 4096x4320 entrée/sortie, AFBCD, RGB/YUV/YUYV, échelle 4-1/4 et rotation. ESMART0/1/2/3 chacun supporte 4096x4320 entrée/sortie, RGB/YUV/YUYV, échelle 8-1/8 et quatre régions. Overlay combine jusqu'à huit couches (quatre clusters+quatre ESMART) en RGB ou YUV. Supports post-traitement HDR10/HLG, HDR2SDR/SDR2HDR et 3D-LUT/P2I/CSC/BCSH/DITHER/CABC/GAMMA/COLORBAR. Le writeback utilise ARGB8888/RGB888/RGB565/YUV420 jusqu'à 1920x1080. Le réglage du VOP nécessite une alignement HACTIVE sur 4 pixels. En mode fractionné, le mode MIPI bicanal ou YUV420, POST HSYNC/HBP/HFP doit s'aligner sur 2 pixels. Le mode vidéo MIPI DSC nécessite au moins 16 pixels de POST HSYNC/HBP/HFP et au moins 8 pixels de DSC_SYS_CTRL HSYNC/HBP/HFP.

## 1.2.12 {#1212}

Interfaces audio. Prise en charge de I2S0/I2S1 jusqu'à 8 canaux TX et 8 canaux RX. Les deux utilisent une résolution 16-32 bits, jusqu'à 192kHz, maître/esclave sélectionnable, I2S normal/gauche/droite-justifiée, PCM hâtive/lat1/lat2/lat3 et TDM normal, demi-cycle/un cycle/deux cycles gauche ou quart droit. I2S/PCM/TDM ne peut pas fonctionner simultanément. I2S2/I2S3 prend en charge 2 canaux TX et 2 RX, 16 à 32 bits, jusqu'à 192kHz, maître/esclave programmable, les mêmes trois formats I2S et quatre PCM; I2S et PCM ne peuvent pas fonctionner simultanément. SPDIF0/1 emballe deux échantillons 16 bits dans un emplacement 32 bits, produit des données stéréo biphase, aligne les données 16 à 31 bits gauche/droite dans des tampons 32 bits, transfère le PCM linéaire à 16/20/24 bits et supporte le PCM non linéaire. PDM0/1 offre jusqu'à 8 canaux, résolution 16-24 bits, jusqu'à 192kHz et mode maître réception. Le codec audio numérique comprend deux canaux DAC numériques, I2S/PCM master/slave, un échantillonnage 16 bits, trois modes de mélange par canal DAC et contrôle du volume. VAD lit les données vocales I2S/PDM, détecte l'amplitude, stocke les données de microphone-array et prend en charge une interruption de niveau combinée.

## 1.2.13 {#1213}

Connectivité. SDIO prend en charge SDIO3.0 avec un bus 4 bits. Un GMAC supporte RGMII à 10/100/1000Mbps et RMII à 10/100Mbps, plein ou demi-duplex. USB3.1 Gen1 (équivalent à USB3.2 Gen1 et USB3.0) atteint 5Gbps. Une interface OTG, USB3OTG_0, combine avec DP TX; une interface Host, USB3OTG_2, combine avec PIPE PHY2. Conformité: USB3.0 révision1.0, USB2.0 sauf USB3OTG_2 et xHCI1.1. Les transferts comprennent le contrôle, le gros avec des flux, l'interruption et l'isochrone; l'IN/OUT simultané est pris en charge. Le cache de descripteur et la pré-formation des données améliorent les performances du système à haute latence. La gestion de l'alimentation prend en charge USB2.0 LPM sauf sur USB3OTG_2 et USB3.1 U0/U1/U2/U3. Les fonctions de l'appareil permettent d'obtenir jusqu'à 10 ET et 6 TU, chacun comprenant le paramètre de contrôle0; jusqu'à 16 ressources de transfert, une par paramètre; configuration flexible des paramètres pour les applications/modes de configuration USB; traitement du matériel ERDY et des ruptures; paramètres en vrac basés sur un flux avec mouvement automatique des données du contrôleur; paramètres isochrones utilisant des tampons de données; descripteurs flexibles supportant la modération entre tampons, les transferts multiples, les transferts isochrones/control et le tampon dispersé. L'hôte xHCI supporte jusqu'à 64 périphériques, un interrupteur, un port USB2.0 sauf USB3OTG_2, un port SuperSpeed et des pilotes standard/open-source xHCI/classe. Les fonctions DRD comprennent l'exploitation d'un appareil/hôte statique et l'utilisation de USB3.1/USB2.0 OTG A/B; USB3OTG_2 supporte uniquement USB3.1 Gen1. Les PSR, la PNH et le RSP ne sont pas pris en charge. USB2.0 PHY prend en charge la détection de la charge de la batterie; USB3OTG_0 prend en charge le mode Alt Type-C/DP; USB3OTG_2 PHY partage PCIe/SATA. Deux hôtes USB2.0 sont conformes à USB2.0, supportant des vitesses élevées/pleine/faible 480/12/1.5Mbps et EHCI1.0/OHCI1.0a. Deux PIPE PHY Combo prennent en charge PCIe2.1/SATA3.0/USB3.1 contrôleurs: PHY0 sélectionne SATA ou PCIe2.1; PHY2 sélectionne SATA, PCIe2.1 ou USB3.1 Gen1. Chaque interface PCIe2.1 a une voie à 5Gbps, suit PCI Express Base2.1 et prend en charge le complexe Root uniquement. Chaque interface SATA possède un port 6Gbps, prend en charge eSATA et est conforme à la série ATA3.1/AHCI1.3.1. Cinq contrôleurs SPI (SPI0–SPI4) sont fournis; deux sorties de sélection de puces et un maître/esclave série sélectable sont pris en charge. Neuf maîtres I2C I2C0–I2C8 prennent en charge l'adressage 7/10 bits et les horloges programmables jusqu'à 100kbit/s en mode standard ou 400kbit/s en mode rapide. Dix UART UART0–UART9 ont chacun des FIFO TX/RX 64 octets séparés, transmet/réception 5/6/7/8 bits, démarrage/arrêt/parité standard, horloges d'entrée sélectionnables pour jusqu'à 4Mbps et contrôle automatique du débit sur tous les UART.

## 1.2.14 {#1214}

Autres caractéristiques. Plusieurs groupes GPIO supportent les interruptions sur chaque GPIO, le déclenchement de niveau/de la bordure, la polarité de niveau configurable, le relèvement/décrochage/les deux bords, la faible traction/dump-down sélectionnable et la force de l'entraînement. TS-ADC prend en charge les modes définis par l'utilisateur et automatiques. En mode utilisateur défini start_of_conversion est entièrement contrôlé par un logiciel ou généré par le matériel. Le mode automatique fournit des seuils d'interruption d'alarme élevés/faibles programmables et une température de remise en fonction du système. Sept canaux TS-ADC ont des critères de température configurables indépendants; la plage est de −40–125°C, résolution 1°C. SARADC a une résolution de 12 bits, jusqu'à 1MS/s et six entrées à un seul. OTP offre 32Kbit, avec l'espace d'adresse 4k plus élevé non sécurisé (la terminologie de la source est conservée). Le mode sécurisé prend en charge les masques de lecture et de programmation; la programmation est au plus 32 bits, lit au plus 16 mots; l'état de lecture/programme est lisible et les adresses de programme échouées sont enregistrées. Paquet: FCCSP1253L, corps 17mm x 17mm, diamètre de la boule 0.26mm, hauteur 0.4mm.

## 1.3 Diagramme de bloc {#13-block-diagram}

![1-1. Diagramme de bloc (original anglais).](/docs/rockchip-rk3588s2-datasheet/images/figure-1-1.webp)

1-1. Diagramme de bloc (original anglais).

Étiquettes de diagramme supplémentaires : mémoire partagée 1MB; six blocs PVTM; deux blocs SPDIF étiquetés -8ch; registres système; SRAM, ROM et OTP intégrés. Le diagramme indique l'interface mémoire SD3.0/MMC4.5, tandis que le §1.2.2 spécifie MMC4.51. Ces étiquettes restent distinctes.

## 2. Informations sur l'emballage {#2-package-information}

### 2.1 Commande {#21-ordering}

RK3588S2 et RK3588S2-DV sont des processeurs d'applications FCCSP1253L conformes à RoHS, 900pcs par plateau. La partie DV prend en charge Dolby Vision et Dolby Audio ; cette distinction n'est pas une garantie de compatibilité pour d'autres variantes.

### 2.2 Marquage supérieur {#22-top-marking}

Rockchip identifie la marque; RKXXXX la puce; ABC le sous-traitant; XXXXXX le lot de die; DEFG le code de date; NXXXXXX FXX le sous-lot OSAT. Le point identifie pin1. Les photographies montrent YYWW dans la position de date, tandis que la légende l'appelle DEFG.

![2-1. Marques de colis (original anglais).](/docs/rockchip-rk3588s2-datasheet/images/figure-2-1.webp)

2-1. Marques de colis (original anglais).

![2-2. Marques de colis (original anglais).](/docs/rockchip-rk3588s2-datasheet/images/figure-2-2.webp)

2-2. Marques de colis (original anglais).

### 2.3 Dimensions {#23-dimensions}

La figure source2-4 est utilisée deux fois, pour les vues de fond et latérales; les noms de fichiers les distinguent. Les valeurs sont conservées en mm et en pouces.

![2-3. Vue en haut du paquet (original anglais).](/docs/rockchip-rk3588s2-datasheet/images/figure-2-3.webp)

2-3. Vue en haut du paquet (original anglais).

![2-4-bas. Vue en bas du paquet (original anglais).](/docs/rockchip-rk3588s2-datasheet/images/figure-2-4-bottom.webp)

2-4-bas. Vue en bas du paquet (original anglais).

![2-4 côté. Vue de côté du paquet (original anglais).](/docs/rockchip-rk3588s2-datasheet/images/figure-2-4-side.webp)

2-4 côté. Vue de côté du paquet (original anglais).

![2-5. Dimensions de l'emballage (original anglais).](/docs/rockchip-rk3588s2-datasheet/images/figure-2-5.webp)

2-5. Dimensions de l'emballage (original anglais).

| Symbole | mm Min | mm Nom | mm max. | de 10 cm | de 1'année | Max de pouce |
| --- | --- | --- | --- | --- | --- | --- |
| A | 1.163 | 1.240 | 1.317 | 0.046 | 0.049 | 0.052 |
| A1 | 0.120 | 0.170 | 0.220 | 0.005 | 0.007 | 0.009 |
| A2 | 1.012 | 1.070 | 1.128 | 0.040 | 0.042 | 0.044 |
| A3 | 0.570 | 0.600 | 0.630 | 0.022 | 0.024 | 0.025 |
| c | 0.420 | 0.470 | 0.520 | 0.017 | 0.019 | 0.020 |
| D | 16.900 | 17.000 | 17.100 | 0.665 | 0.669 | 0.673 |
| E | 16.900 | 17.000 | 17.100 | 0.665 | 0.669 | 0.673 |
| D1 | — | 16.400 | — | — | 0.646 | — |
| E1 | — | 16.400 | — | — | 0.646 | — |
| e | — | 0.400 | — | — | 0.016 | — |
| b | 0.210 | 0.260 | 0.310 | 0.008 | 0.010 | 0.012 |
| AAaa |  | 0.100 |  |  | 0.004 |  |
| Ccc |  | 0.150 |  |  | 0.006 |  |
| Dj |  | 0.130 |  |  | 0.005 |  |
| Eee |  | 0.150 |  |  | 0.006 |  |
| - Oui. |  | 0.050 |  |  | 0.002 |  |
| MD/ME |  | 42/42 |  |  |  |  |

### 2.4-2.5 Hydratation et finition {#2425-moisture-and-finish}

Sensibilité à l'humidité: MSL3. Finition plomb/matériel de balle: SnAgCu.

### 2.6 Liste des épingles {#26-pin-list}

Toutes les broches de paquet 1253 suivent. Les noms de signaux enroulés sont rejoins; les suffixes et les noms de fonctions alternatives sont inchangés.

| Nom de la broche | Épingle | Nom de la broche | Épingle |
| --- | --- | --- | --- |
| VSS_1 | A1 | AVSS_98 | AY9 |
| VSS_2 | A2 | DDR_CH0_DQS0N_B | B1 |
| DDR_CH1_DQS1P_C | A3 | DDR_CH0_DQS0P_B | B2 |
| DDR_CH1_DQS1N_C | A4 | VSS_4 | B3 |
| DDR_CH1_ZQ_C | A5 | VSS_5 | B5 |
| DDR_CH1_WCK1N_C | A6 | DDR_CH1_WCK1P_C | B6 |
| DDR_CH1_A3_C | A7 | DDR_CH1_A6_C | B7 |
| DDR_CH1_DQS0P_C | A9 | VSS_6 | B8 |
| DDR_CH1_A4_C | A10 | DDR_CH1_DQS0N_C | B9 |
| DDR_CH1_DQ10_C | A12 | VSS_7 | B10 |
| DDR_CH1_LP4/4X_CKE1/LP5_CS1_C | A13 | VSS_8 | B11 |
| DDR_CH1_A5_C | A15 | DDR_CH1_DQ9_C | B12 |
| DDR_CH1_DQ14_C | A16 | DDR_CH1_RESET_C | B13 |
| DDR_CH1_LP4/4X_CKE0/LP5_CS0_C | A18 | VSS_9 | B14 |
| DDR_CH1_LP4/4X_CS1_C | A19 | DDR_CH1_LP4/4X_CS0_C | B15 |
| DDR_CH1_DQ2_C | A20 | DDR_CH1_DQ15_C | B16 |
| DDR_CH1_A1_C | A21 | VSS_10 | B17 |
| DDR_CH1_LP4/4X_CS1_D | A23 | DDR_CH1_A0_C | B18 |
| DDR_CH1_DQ0_D | A24 | VSS_11 | B19 |
| DDR_CH1_A0_D | A26 | DDR_CH1_DQ0_C | B20 |
| DDR_CH1_A1_D | A27 | VSS_12 | B21 |
| DDR_CH1_DQ3_D | A28 | DDR_CH1_A2_C | B22 |
| DDR_CH1_A2_D | A30 | VSS_13 | B23 |
| DDR_CH1_LP4/4X_CKE1/LP5_CS1_D | A31 | DDR_CH1_DQ2_D | B24 |
| DDR_CH1_DQ15_D | A32 | DDR_CH1_RESET_D | B25 |
| DDR_CH1_A6_D | A33 | VSS_14 | B26 |
| DDR_CH1_LP4/4X_CKE0/LP5_CS0_D | A35 | VSS_15 | B27 |
| DDR_CH1_A3_D | A36 | DDR_CH1_DQ5_D | B28 |
| DDR_CH1_WCK1P_D | A37 | VSS_16 | B29 |
| DDR_CH1_A5_D | A38 | DDR_CH1_LP4/4X_CS0_D | B30 |
| DDR_CH1_WCK0N_D | A39 | VSS_17 | B31 |
| DDR_CH1_ZQ_D | A40 | DDR_CH1_DQ12_D | B32 |
| DDR_CH1_DQS0N_D | A41 | DDR_CH1_A4_D | B33 |
| VSS_3 | A42 | VSS_18 | B34 |
| DDR_CH0_CKB_A | AA1 | VSS_19 | B35 |
| DDR_CH0_CK_A | AA2 | VSS_20 | B36 |
| VSS_296 | AA3 | DDR_CH1_WCK1N_D | B37 |
| DDR_CH0_DQ1_B | AA5 | VSS_21 | B38 |
| VSS_297 | AA6 | DDR_CH1_WCK0P_D | B39 |
| VSS_298 | AA7 | VSS_22 | B40 |
| VSS_299 | AA8 | DDR_CH1_DQS0P_D | B41 |
| VSS_300 | AA9 | VSS_23 | B42 |
| VSS_301 | AA10 | HDMI_TX0_SBDP/EDP_TX0_AUXP | BA1 |
| VSS_302 | AA11 | HDMI_TX0_D3P/EDP_TX0_D3P | BA2 |
| VSS_303 | AA12 | AVSS_116 | BA3 |
| DDR_CH0_PLL_AVSS | AA14 | HDMI_TX0_D0N/EDP_TX0_D0N | BA4 |
| VSS_304 | AA19 | HDMI_TX0_D1P/EDP_TX0_D1P | BA5 |
| VSS_305 | AA22 | AVSS_117 | BA6 |
| VSS_306 | AA23 | HDMI_TX0_D2N/EDP_TX0_D2N | BA7 |
| PLL_AVSS | AA26 | TYPEC0_SBU1/DP0_AUXP | BA8 |
| VDD_CPU_LIT_MEM_1 | AA28 | AVSS_118 | BA9 |
| VDD_CPU_LIT_MEM_2 | AA29 | TYPEC0_SSRX1N/DP0_TX0N | BA10 |
| VDD_CPU_LIT_MEM_3 | AA30 | TYPEC0_SSTX1N/DP0_TX1N | BA11 |
| VSS_307 | AA31 | AVSS_119 | BA12 |
| VSS_308 | AA37 | TYPEC0_SSRX2N/DP0_TX2N | BA13 |
| VSS_309 | AA38 | TYPEC0_SSTX2N/DP0_TX3N | BA14 |
| VSS_310 | AA39 | AVSS_120 | BA15 |
| VSS_311 | AA40 | MIPI_DPHY1_TX_D0N/MIPI_CPHY1_TX_TRIO0_A | BA16 |
| EMMC_D2/FSPI_D2_M0/GPIO2_D2_u | AA41 | MIPI_DPHY1_TX_D1P/MIPI_CPHY1_TX_TRIO1_A | BA17 |
| EMMC_D3/FSPI_D3_M0/GPIO2_D3_u | AA42 | AVSS_121 | BA18 |
| VSS_312 | AB2 | MIPI_DPHY1_TX_CLKN/MIPI_CPHY1_TX_TRIO1_B | BA19 |
| DDR_CH0_DQ3_A | AB3 | MIPI_DPHY1_TX_D2P/MIPI_CPHY1_TX_TRIO2_B | BA20 |
| DDR_CH0_DQ1_A | AB4 | AVSS_122 | BA21 |
| DDR_CH0_DQ4_A | AB5 | MIPI_DPHY1_TX_D3N/MIPI_CPHY1_TX_TRIO2_C | BA22 |
| VSS_313 | AB6 | MIPI_DPHY1_RX_D0P/MIPI_CPHY1_RX_TRIO0_B | BA23 |
| VSS_314 | AB9 | AVSS_123 | BA24 |
| VSS_315 | AB10 | MIPI_DPHY1_RX_D1N/MIPI_CPHY1_RX_TRIO0_C | BA25 |
| VSS_316 | AB11 | MIPI_DPHY1_RX_CLKP/MIPI_CPHY1_RX_TRIO1_C | BA26 |
| VSS_317 | AB12 | AVSS_124 | BA27 |
| DDR_CH0_PLL_DVDD | AB14 | MIPI_DPHY1_RX_D2N/MIPI_CPHY1_RX_TRIO2_A | BA28 |
| VSS_318 | AB19 | MIPI_DPHY1_RX_D3P/NO_USE | BA29 |
| VSS_319 | AB20 | AVSS_125 | BA30 |
| VSS_320 | AB21 | MIPI_DPHY0_TX_D0N/MIPI_CPHY0_TX_TRIO0_A | BA31 |
| VSS_321 | AB22 | MIPI_DPHY0_TX_D1P/MIPI_CPHY0_TX_TRIO1_A | BA32 |
| VSS_322 | AB23 | AVSS_126 | BA33 |
| VSS_323 | AB24 | MIPI_DPHY0_TX_CLKN/MIPI_CPHY0_TX_TRIO1_B | BA34 |
| PLL_AVDD1V8 | AB25 | MIPI_DPHY0_TX_D2P/MIPI_CPHY0_TX_TRIO2_B | BA35 |
| VDD_CPU_LIT_1 | AB31 | AVSS_127 | BA36 |
| VSS_324 | AB32 | MIPI_DPHY0_TX_D3N/MIPI_CPHY0_TX_TRIO2_C | BA37 |
| VSS_325 | AB33 | MIPI_CSI0_D0P | BA38 |
| VSS_326 | AB34 | MIPI_CSI0_D1P | BA40 |
| EMMCIO_1V8_1 | AB35 | MIPI_CSI0_CLK0N | BA41 |
| VSS_327 | AB36 | MIPI_CSI0_D2N | BA42 |
| VSS_328 | AB37 | AVSS_128 | BB1 |
| VSS_329 | AB38 | HDMI_TX0_D3N/EDP_TX0_D3N | BB2 |
| VSS_330 | AB39 | HDMI_TX0_D0P/EDP_TX0_D0P | BB4 |
| VSS_331 | AB40 | HDMI_TX0_D1N/EDP_TX0_D1N | BB5 |
| EMMC_CLKOUT/GPIO2_A1_d | AB41 | HDMI_TX0_D2P/EDP_TX0_D2P | BB7 |
| EMMC_D4/I2C1_SCL_M3/UART5_RX_M2/GPIO2_D4_u | AB42 | TYPEC0_SBU2/DP0_AUXN | BB8 |
| DDR_CH0_LP4/4X_CS1_A | AC1 | TYPEC0_SSRX1P/DP0_TX0P | BB10 |
| DDR_CH0_A1_A | AC2 | TYPEC0_SSTX1P/DP0_TX1P | BB11 |
| VSS_332 | AC3 | TYPEC0_SSRX2P/DP0_TX2P | BB13 |
| VSS_333 | AC4 | TYPEC0_SSTX2P/DP0_TX3P | BB14 |
| VSS_334 | AC5 | MIPI_DPHY1_TX_D0P/MIPI_CPHY1_TX_TRIO0_B | BB16 |
| VSS_335 | AC6 | MIPI_DPHY1_TX_D1N/MIPI_CPHY1_TX_TRIO0_C | BB17 |
| VDD_VDENC_6 | AC16 | MIPI_DPHY1_TX_CLKP/MIPI_CPHY1_TX_TRIO1_C | BB19 |
| VSS_336 | AC17 | MIPI_DPHY1_TX_D2N/MIPI_CPHY1_TX_TRIO2_A | BB20 |
| VSS_337 | AC18 | MIPI_DPHY1_TX_D3P/NO_USE | BB22 |
| VSS_338 | AC22 | MIPI_DPHY1_RX_D0N/MIPI_CPHY1_RX_TRIO0_A | BB23 |
| VSS_339 | AC23 | MIPI_DPHY1_RX_D1P/MIPI_CPHY1_RX_TRIO1_A | BB25 |
| VSS_340 | AC24 | MIPI_DPHY1_RX_CLKN/MIPI_CPHY1_RX_TRIO1_B | BB26 |
| VSS_341 | AC25 | MIPI_DPHY1_RX_D2P/MIPI_CPHY1_RX_TRIO2_B | BB28 |
| VSS_342 | AC26 | MIPI_DPHY1_RX_D3N/MIPI_CPHY1_RX_TRIO2_C | BB29 |
| VDD_CPU_LIT_2 | AC27 | MIPI_DPHY0_TX_D0P/MIPI_CPHY0_TX_TRIO0_B | BB31 |
| VDD_CPU_LIT_3 | AC28 | MIPI_DPHY0_TX_D1N/MIPI_CPHY0_TX_TRIO0_C | BB32 |
| VDD_CPU_LIT_4 | AC29 | MIPI_DPHY0_TX_CLKP/MIPI_CPHY0_TX_TRIO1_C | BB34 |
| VDD_CPU_LIT_5 | AC30 | MIPI_DPHY0_TX_D2N/MIPI_CPHY0_TX_TRIO2_A | BB35 |
| VDD_CPU_LIT_6 | AC31 | MIPI_DPHY0_TX_D3P/NO_USE | BB37 |
| VCCIO5_1 | AC33 | MIPI_CSI0_D0N | BB38 |
| VCCIO5_2 | AC34 | MIPI_CSI0_CLK0P | BB41 |
| EMMCIO_1V8_2 | AC35 | AVSS_129 | BB42 |
| SPI2_CS1_M2/I2C1_SCL_M1/UART0_RX_M1/GPIO0_B0_z | AC37 | DDR_CH0_ZQ_B | C1 |
| SDMMC_DET/GPIO0_A4_u | AC38 | VSS_24 | C2 |
| TSADC_SHUT_ORG/TSADC_SHUT/GPIO0_A1_z | AC39 | DDR_CH0_WCK0N_B | C3 |
| EMMC_DATA_STROBE/I2C2_SDA_M2/UART5_CTSN_M1/GPIO2_A2_d | AC40 | DDR_CH0_WCK0P_B | C4 |
| VSS_343 | AC41 | VSS_25 | C6 |
| DDR_CH0_LP4/4X_CKE1/LP5_CS1_A | AD1 | VSS_26 | C7 |
| VSS_344 | AD2 | DDR_CH1_WCK0P_C | C8 |
| VSS_345 | AD3 | VSS_27 | C9 |
| VSS_346 | AD5 | DDR_CH1_DQ11_C | C10 |
| VSS_347 | AD6 | VSS_28 | C11 |
| VSS_348 | AD8 | VSS_29 | C12 |
| VSS_349 | AD9 | DDR_CH1_DQ12_C | C13 |
| VSS_350 | AD10 | VSS_30 | C14 |
| VSS_351 | AD11 | VSS_31 | C15 |
| VSS_352 | AD12 | DDR_CH1_DQ5_C | C16 |
| VSS_353 | AD13 | DDR_CH1_DQ4_C | C17 |
| VSS_354 | AD14 | VSS_32 | C18 |
| VDD_VDENC_7 | AD15 | VSS_33 | C19 |
| VSS_355 | AD19 | VSS_34 | C20 |
| VSS_356 | AD20 | DDR_CH1_CK_C | C21 |
| VSS_357 | AD22 | VSS_35 | C22 |
| VSS_358 | AD23 | DDR_CH1_CK_D | C23 |
| VSS_359 | AD24 | VSS_36 | C24 |
| VSS_360 | AD25 | DDR_CH1_DQ1_D | C25 |
| VDD_CPU_LIT_7 | AD26 | VSS_37 | C26 |
| VDD_CPU_LIT_8 | AD27 | DDR_CH1_DQ6_D | C27 |
| CLK32K_IN/CLK32K_OUT0/GPIO0_B2_u | AD38 | VSS_38 | C28 |
| PMIC_SLEEP2/GPIO0_A3_d | AD39 | DDR_CH1_DQ7_D | C29 |
| EMMC_RSTN/I2C2_SCL_M2/UART5_RTSN_M1/GPIO2_A3_d | AD40 | VSS_39 | C30 |
| EMMC_D6/FSPI_CS0N_M0/GPIO2_D6_u | AD41 | DDR_CH1_DQ14_D | C32 |
| EMMC_D5/I2C1_SDA_M3/UART5_TX_M2/GPIO2_D5_u | AD42 | DDR_CH1_DM1_D | C33 |
| DDR_CH0_DM0_A | AE1 | DDR_CH1_DQ13_D | C34 |
| DDR_CH0_DQ6_A | AE2 | VSS_40 | C35 |
| DDR_CH0_DQ5_A | AE5 | DDR_CH1_DQS1N_D | C36 |
| VSS_361 | AE6 | VSS_41 | C37 |
| VSS_362 | AE7 | VSS_42 | C39 |
| VSS_363 | AE8 | AVSS_1 | C41 |
| VSS_364 | AE9 | PCIE20_2_RXN/SATA30_2_RXN/USB30_SSRXN | C42 |
| VSS_365 | AE10 | DDR_CH0_A3_B | D2 |
| VSS_366 | AE11 | VSS_43 | D3 |
| VSS_367 | AE12 | VSS_44 | D4 |
| VSS_368 | AE13 | VSS_45 | D7 |
| VSS_369 | AE14 | DDR_CH1_WCK0N_C | D8 |
| VSS_370 | AE15 | DDR_CH1_DQ8_C | D10 |
| VSS_371 | AE16 | VSS_46 | D11 |
| VSS_372 | AE19 | DDR_CH1_DM1_C | D13 |
| VSS_373 | AE20 | VSS_47 | D14 |
| VSS_374 | AE22 | VSS_48 | D15 |
| VSS_375 | AE23 | DDR_CH1_DQ7_C | D16 |
| VSS_376 | AE24 | DDR_CH1_DQ6_C | D17 |
| VSS_377 | AE25 | VSS_49 | D18 |
| VSS_378 | AE26 | VSS_50 | D19 |
| VDD_CPU_LIT_9 | AE27 | DDR_CH1_CKB_C | D21 |
| VSS_379 | AE38 | VSS_51 | D22 |
| VSS_380 | AE39 | DDR_CH1_CKB_D | D23 |
| VSS_381 | AE40 | DDR_CH1_DQ4_D | D25 |
| EMMC_D7/FSPI_CS1N_M0/GPIO2_D7_u | AE41 | VSS_52 | D26 |
| EMMC_CMD/FSPI_CLK_M0/GPIO2_A0_u | AE42 | DDR_CH1_DM0_D | D27 |
| DDR_CH0_A2_A | AF1 | DDR_CH1_DQ9_D | D29 |
| VSS_382 | AF2 | VSS_53 | D30 |
| DDR_CH0_DQ7_A | AF3 | VSS_54 | D31 |
| DDR_CH0_DQ14_A | AF4 | VSS_55 | D32 |
| DDR_CH0_DQ15_A | AF5 | DDR_CH1_DQ8_D | D34 |
| VSS_383 | AF6 | DDR_CH1_DQS1P_D | D36 |
| VSS_384 | AF7 | VOP_POST_EMPTY/I2C4_SDA_M3/UART6_RTSN_M1/PWM0_M2/SPI4_CLK_M2/GPIO1_A2_d | D38 |
| VSS_385 | AF8 | SPI2_CLK_M0/GPIO1_A6_d | D39 |
| VSS_386 | AF9 | UART7_TX_M2/SPI0_CS1_M2/GPIO1_B5_u | D40 |
| VSS_387 | AF10 | PCIE20_2_TXN/SATA30_2_TXN/USB30_SSTXN | D41 |
| VDD_LOGIC_5 | AF12 | PCIE20_2_RXP/SATA30_2_RXP/USB30_SSRXP | D42 |
| VDD_LOGIC_6 | AF13 | DDR_CH0_A4_B | E1 |
| VSS_388 | AF16 | VSS_56 | E2 |
| VSS_389 | AF17 | DDR_CH0_WCK1P_B | E3 |
| VSS_390 | AF19 | DDR_CH0_WCK1N_B | E4 |
| VSS_391 | AF20 | VSS_57 | E5 |
| VSS_392 | AF21 | VSS_58 | E6 |
| VSS_393 | AF26 | VSS_59 | E8 |
| VSS_394 | AF27 | VSS_60 | E9 |
| VSS_395 | AF28 | VSS_61 | E10 |
| VSS_396 | AF29 | VSS_62 | E12 |
| VSS_397 | AF30 | DDR_CH1_DQ13_C | E13 |
| VSS_398 | AF31 | VSS_63 | E16 |
| VSS_399 | AF32 | DDR_CH1_DM0_C | E17 |
| VSS_400 | AF33 | VSS_64 | E18 |
| VSS_401 | AF34 | VSS_65 | E19 |
| RESERVED | AF35 | DDR_CH1_DQ1_C | E20 |
| VCCIO5_1V8 | AF36 | VSS_66 | E21 |
| VSS_402 | AF37 | VSS_67 | E23 |
| VSS_403 | AF38 | VSS_68 | E25 |
| VSS_404 | AF39 | VSS_69 | E27 |
| VSS_405 | AF40 | DDR_CH1_DQ10_D | E29 |
| VSS_406 | AF41 | VSS_70 | E30 |
| DDR_CH0_RESET_A | AG1 | VSS_71 | E31 |
| DDR_CH0_A5_A | AG2 | DDR_CH1_DQ11_D | E32 |
| VSS_407 | AG3 | VSS_72 | E33 |
| VSS_408 | AG4 | VSS_73 | E34 |
| VSS_409 | AG5 | VSS_74 | E37 |
| VSS_410 | AG6 | VSS_75 | E38 |
| VSS_411 | AG7 | VSS_76 | E39 |
| VSS_412 | AG8 | AVSS_2 | E40 |
| VSS_413 | AG15 | PCIE20_2_TXP/SATA30_2_TXP/USB30_SSTXP | E41 |
| VSS_414 | AG16 | DDR_CH0_LP4/4X_CKE1/LP5_CS1_B | F1 |
| VSS_415 | AG17 | VSS_77 | F2 |
| VSS_416 | AG18 | VSS_78 | F3 |
| VSS_417 | AG19 | VSS_79 | F4 |
| VSS_418 | AG20 | VSS_80 | F8 |
| VSS_419 | AG21 | VSS_81 | F9 |
| VSS_420 | AG22 | VSS_82 | F10 |
| VSS_421 | AG23 | VSS_83 | F13 |
| VSS_422 | AG24 | VSS_84 | F14 |
| VSS_423 | AG25 | VSS_85 | F15 |
| VSS_424 | AG28 | VSS_86 | F16 |
| VSS_425 | AG29 | VSS_87 | F19 |
| VSS_426 | AG31 | DDR_CH1_DQ3_C | F20 |
| VSS_427 | AG32 | VSS_88 | F21 |
| VSS_428 | AG33 | VSS_89 | F23 |
| VSS_429 | AG34 | VSS_90 | F29 |
| VSS_430 | AG35 | VSS_91 | F31 |
| PMIC_SLEEP4/GPIO0_C2_d | AG36 | VSS_92 | F33 |
| LITCPU_AVS/SPI3_CLK_M2/GPIO0_D3_u | AG37 | VSS_93 | F34 |
| I2S1_SDI0_M1/GPU_AVS/UART0_TX_M0/I2C4_SCL_M2/PWM4_M0/GPIO0_C5_u | AG38 | VSS_94 | F35 |
| I2S1_SDI3_M1/PDM0_SDI1_M1/I2C6_SCL_M0/UART1_CTSN_M2/PWM7_IR_M0/SPI3_MISO_M2/GPIO0_D0_d | AG39 | VSS_95 | F36 |
| VSS_431 | AG40 | MIPI_CAMERA2_CLK_M0/SPDIF1_TX_M0/SATA2_ACT_LED_M1/I2C5_SDA_M3/UART1_RX_M1/PWM13_M2/GPIO1_B7_u | F37 |
| I2S1_SDO1_M1/I2C0_SDA_M2/UART1_RX_M2/SPI3_MOSI_M2/GPIO0_D2_u | AG41 | VSS_96 | F38 |
| PMIC_SLEEP6/PDM0_SDI3_M1/GPIO0_D6_d | AG42 | VSS_97 | F39 |
| VSS_432 | AH2 | AVSS_3 | F40 |
| VSS_433 | AH3 | PCIE20_2_REFCLKP | F41 |
| VSS_435 | AH5 | PCIE20_2_REFCLKN | F42 |
| VSS_436 | AH7 | DDR_CH0_DM1_B | G2 |
| VSS_437 | AH8 | VSS_98 | G3 |
| VSS_438 | AH9 | DDR_CH0_DQ10_B | G4 |
| VSS_439 | AH10 | DDR_CH0_DQ8_B | G5 |
| VDD_LOGIC_7 | AH11 | VSS_99 | G6 |
| VDD_LOGIC_8 | AH12 | VSS_100 | G8 |
| VDD_LOGIC_9 | AH13 | VSS_101 | G9 |
| VDD_LOGIC_10 | AH14 | VSS_102 | G10 |
| VDD_LOGIC_11 | AH15 | VSS_103 | G12 |
| VSS_440 | AH16 | VSS_104 | G20 |
| VSS_441 | AH17 | VSS_105 | G21 |
| VDD_GPU_1 | AH18 | VSS_106 | G22 |
| VDD_GPU_2 | AH19 | DDR_CH1_VDDQ_CKE | G24 |
| VDD_GPU_3 | AH20 | VSS_107 | G25 |
| VDD_GPU_4 | AH21 | VSS_108 | G26 |
| VDD_LOGIC_12 | AH23 | VCCIO4_1V8_1 | G27 |
| VDD_LOGIC_13 | AH24 | VCCIO4_1V8_2 | G28 |
| VDD_NPU_MEM_1 | AH25 | VSS_109 | G29 |
| VDD_NPU_MEM_2 | AH26 | VCCIO4 | G31 |
| VSS_442 | AH28 | PCIE20_SATA30_0_AVDD_1V8 | G34 |
| VSS_443 | AH29 | AVSS_4 | G36 |
| VSS_444 | AH36 | SPI2_MISO_M0/GPIO1_A4_d | G37 |
| TSADC_TEST_OUT_TS | AH37 | MIPI_CAMERA4_CLK_M0/I2C8_SDA_M2/UART1_CTSN_M1/PWM15_IR_M3/GPIO1_D7_u | G38 |
| PMIC_SLEEP5/GPIO0_C3_d | AH38 | PDM1_SDI2_M1/SPI0_MISO_M2/GPIO1_B1_d | G39 |
| I2S1_MCLK_M1/JTAG_TCK_M2/I2C1_SCL_M0/UART2_TX_M0/PCIE20X1_1_CLKREQN_M0/GPIO0_B5_d | AH39 | PCIE20X1_1_CLKREQN_M2/DP0_HPDIN_M2/I2C2_SDA_M4/UART6_RX_M1/SPI4_MISO_M2/GPIO1_A0_d | G40 |
| VSS_434 | AH4 | AVSS_5 | G41 |
| I2S1_SCLK_TX_M1/JTAG_TMS_M2/I2C1_SDA_M0/UART2_RX_M0/PCIE20X1_1_WAKEN_M0/GPIO0_B6_d | AH40 | DDR_CH0_A6_B | H1 |
| I2S1_SDO0_M1/CPU_BIG0_AVS/I2C0_SCL_M2/UART0_CTSN/UART1_TX_M2/SPI0_CS0_M0/HDMI_TX0_CEC_M1/GPIO0_D1_u | AH41 | DDR_CH0_LP4/4X_CKE0/LP5_CS0_B | H2 |
| I2S1_SDI1_M1/NPU_AVS/UART0_RTSN/PWM5_M1/SPI0_CLK_M0/SATA_CP_POD/GPIO0_C6_u | AH42 | VSS_110 | H3 |
| DDR_CH0_DQ2_A | AJ1 | VSS_111 | H4 |
| DDR_CH0_DQ0_A | AJ2 | VSS_112 | H5 |
| DDR_CH0_DQ12_A | AJ3 | VSS_113 | H6 |
| VSS_445 | AJ5 | VSS_114 | H11 |
| DDR_CH0_DQ11_A | AJ6 | VSS_115 | H12 |
| VSS_446 | AJ7 | DDR_CH1_VDDQ_1 | H14 |
| VSS_447 | AJ8 | DDR_CH1_VDDQ_2 | H15 |
| VSS_448 | AJ9 | DDR_CH1_VDDQ_3 | H16 |
| VSS_449 | AJ10 | DDR_CH1_VDDQ_4 | H18 |
| VSS_450 | AJ11 | DDR_CH1_VDDQ_5 | H20 |
| VSS_451 | AJ12 | VSS_116 | H22 |
| VDD_LOGIC_14 | AJ15 | DDR_CH1_VDDQ_CK | H24 |
| VSS_452 | AJ16 | VSS_117 | H25 |
| VDD_GPU_MEM_1 | AJ18 | VDD_LOGIC_1 | H27 |
| VDD_GPU_5 | AJ19 | VSS_118 | H29 |
| VDD_GPU_6 | AJ20 | VCCIO1_1V8 | H31 |
| VDD_GPU_7 | AJ21 | PCIE20_SATA30_USB30_2_AVDD_1V8 | H34 |
| VDD_NPU_MEM_3 | AJ25 | PCIE20_SATA30_0_AVDD_0V85 | H36 |
| VSS_453 | AJ26 | AVSS_6 | H37 |
| VSS_454 | AJ27 | PDM1_SDI0_M1/PCIE20X1_1_PERSTN_M2/PWM3_IR_M3/SPI2_CS0_M0/GPIO1_A7_u | H38 |
| VSS_455 | AJ28 | PDM1_SDI1_M1/SPI2_CS1_M0/GPIO1_B0_u | H39 |
| VSS_456 | AJ29 | AVSS_7 | H40 |
| VSS_457 | AJ30 | PCIE20_0_TXP/SATA30_0_TXP | H41 |
| VDD_LOGIC_15 | AJ31 | PCIE20_0_TXN/SATA30_0_TXN | H42 |
| VDD_LOGIC_16 | AJ32 | DDR_CH0_LP4/4X_CS0_B | J1 |
| VCCIO6_1V8 | AJ34 | VSS_119 | J2 |
| VSS_458 | AJ35 | DDR_CH0_DQ9_B | J3 |
| PMU_0V75_1 | AJ36 | DDR_CH0_DQ11_B | J4 |
| PMU_0V75_2 | AJ37 | DDR_CH0_DQ14_B | J5 |
| VSS_459 | AJ38 | VSS_120 | J6 |
| VSS_460 | AJ39 | VSS_121 | J7 |
| VSS_461 | AJ40 | VSS_122 | J8 |
| VSS_462 | AJ41 | VSS_123 | J9 |
| DDR_CH0_LP4/4X_CKE0/LP5_CS0_A | AK1 | VSS_124 | J10 |
| VSS_463 | AK2 | VSS_125 | J12 |
| DDR_CH0_DQ13_A | AK3 | VSS_126 | J14 |
| DDR_CH0_DM1_A | AK4 | VSS_127 | J15 |
| DDR_CH0_DQ8_A | AK5 | VSS_128 | J16 |
| VSS_464 | AK6 | DDR_CH1_VDD_1 | J18 |
| VSS_465 | AK7 | DDR_CH1_VDD_MIF_1 | J20 |
| NC | AK9 | VSS_129 | J22 |
| VCCIO2 | AK10 | VSS_130 | J24 |
| VCCIO2_1V8 | AK11 | VSS_131 | J26 |
| HDMI/eDP_TX0_VDD_IO_1V8 | AK12 | VDD_LOGIC_2 | J27 |
| VDD_LOGIC_17 | AK15 | VSS_132 | J29 |
| VSS_466 | AK16 | VSS_133 | J30 |
| VDD_GPU_MEM_2 | AK18 | VSS_134 | J31 |
| VDD_GPU_8 | AK21 | PCIE20_SATA30_USB30_2_AVDD_0V85 | J36 |
| VSS_467 | AK22 | AVSS_8 | J38 |
| VDD_NPU_MEM_4 | AK25 | AVSS_9 | J39 |
| VSS_468 | AK26 | AVSS_10 | J40 |
| VDD_NPU_1 | AK27 | PCIE20_0_RXN/SATA30_0_RXN | J41 |
| VDD_NPU_2 | AK28 | PCIE20_0_RXP/SATA30_0_RXP | J42 |
| VDD_NPU_3 | AK29 | DDR_CH0_DQS1P_B | K1 |
| VSS_469 | AK30 | DDR_CH0_DQS1N_B | K2 |
| I2S1_LRCK_TX_M1/PWM0_M0/I2C2_SCL_M0/SPI0_CS1_M0/PCIE20X1_1_PERSTN_M0/GPIO0_B7_d | AK39 | VSS_135 | K3 |
| VSS_470 | AK40 | VSS_136 | K6 |
| MIPI_CSI1_D1P | AK41 | VSS_137 | K7 |
| MIPI_CSI1_D1N | AK42 | DDR_CH0_VDDQ_CK_1 | K9 |
| DDR_CH0_A3_A | AL2 | VSS_138 | K10 |
| VSS_471 | AL3 | VSS_139 | K11 |
| VSS_472 | AL4 | VSS_140 | K12 |
| VSS_473 | AL5 | VSS_141 | K14 |
| HDMI/eDP_TX0_VDD_CMN_1V8 | AL14 | VSS_142 | K17 |
| AVSS_24 | AL15 | DDR_CH1_VDD_2 | K18 |
| VSS_474 | AL16 | DDR_CH1_VDD_MIF_2 | K20 |
| VDD_GPU_MEM_3 | AL18 | VSS_143 | K22 |
| VDD_GPU_9 | AL21 | VSS_144 | K23 |
| VSS_475 | AL22 | VSS_145 | K25 |
| VDD_NPU_4 | AL28 | VSS_146 | K26 |
| VDD_NPU_5 | AL29 | VDD_CPU_BIG0_MEM_1 | K27 |
| VDD_NPU_6 | AL30 | VDD_CPU_BIG0_MEM_2 | K28 |
| VDD_LOGIC_18 | AL31 | VDD_CPU_BIG0_MEM_3 | K29 |
| VCCIO6_1 | AL33 | VDD_CPU_BIG0_MEM_4 | K30 |
| VSS_476 | AL35 | VSS_147 | K31 |
| I2S1_LRCK_RX_M1/PDM0_CLK1_M1/PWM2_M0/UART0_RX_M0/I2C4_SDA_M2/DP0_HPDIN_M1/GPIO0_C4_d | AL38 | VSS_148 | K32 |
| I2S1_SDO2_M1/PDM0_SDI2_M1/PWM3_IR_M0/I2C1_SCL_M2/HDMI_TX0_SDA_M1/SPI3_CS0_M2/SATA_CPDET/GPIO0_D4_u | AL39 | VSS_149 | K33 |
| I2S1_SDI2_M1/PDM0_SDI0_M1/I2C6_SDA_M0/UART1_RTSN_M2/PWM6_M0/SPI0_MISO_M0/GPIO0_C7_d | AL40 | AVSS_11 | K34 |
| MIPI_CSI1_D0N | AL41 | AVSS_12 | K35 |
| MIPI_CSI1_D0P | AL42 | AVSS_13 | K36 |
| DDR_CH0_ZQ_A | AM1 | AVSS_14 | K37 |
| DDR_CH0_A6_A | AM2 | AVSS_15 | K38 |
| VSS_477 | AM4 | AVSS_16 | K39 |
| VSS_478 | AM5 | AVSS_17 | K40 |
| HDMI/eDP_TX0_VDD_0V75_1 | AM13 | PCIE20_0_REFCLKN | K41 |
| AVSS_25 | AM14 | DDR_CH0_A5_B | L1 |
| AVSS_26 | AM15 | VSS_150 | L2 |
| VSS_479 | AM16 | VSS_151 | L3 |
| VSS_480 | AM17 | VSS_152 | L5 |
| VDD_GPU_10 | AM21 | VSS_153 | L6 |
| VDD_GPU_11 | AM22 | DDR_CH0_VDDQ_CK_2 | L9 |
| VSS_481 | AM23 | VSS_154 | L10 |
| VSS_482 | AM25 | VSS_155 | L11 |
| VSS_483 | AM27 | VSS_156 | L12 |
| VDD_NPU_7 | AM30 | VSS_157 | L14 |
| VSS_484 | AM31 | DDR_CH1_PLL_AVDD1V8 | L15 |
| VSS_485 | AM32 | DDR_CH1_VDD_3 | L18 |
| VCCIO6_2 | AM33 | DDR_CH1_VDD_MIF_3 | L20 |
| MIPI_CSI0_AVCC1V8 | AM35 | VSS_158 | L22 |
| MIPI_CSI0_AVCC0V75 | AM37 | VSS_159 | L23 |
| PMIC_SLEEP3/GPIO0_C1_d | AM38 | VSS_160 | L24 |
| I2S1_SDO3_M1/CPU_BIG1_AVS/I2C1_SDA_M2/HDMI_TX0_SCL_M1/SPI3_CS1_M2/SATA_MP_SWITCH/GPIO0_D5_u | AM39 | VSS_161 | L32 |
| I2S1_SCLK_RX_M1/PDM0_CLK0_M1/PWM1_M0/I2C2_SDA_M0/SPI0_MOSI_M0/GPIO0_C0_d | AM40 | VSS_162 | L33 |
| VSS_486 | AM41 | AVSS_18 | L34 |
| DDR_CH0_DQS0P_A | AN1 | AVSS_19 | L35 |
| DDR_CH0_DQS0N_A | AN2 | VSS_163 | L36 |
| VSS_487 | AN3 | MIPI_CAMERA3_CLK_M0/I2C8_SCL_M2/UART1_RTSN_M1/PWM14_M2/GPIO1_D6_u | L37 |
| DDR_CH0_DQ10_A | AN4 | MIPI_CAMERA1_CLK_M0/SPDIF0_TX_M0/I2C5_SCL_M3/UART1_TX_M1/GPIO1_B6_u | L38 |
| DDR_CH0_DQ9_A | AN5 | I2C4_SCL_M3/UART6_CTSN_M1/PWM1_M2/SPI4_CS0_M2/GPIO1_A3_d | L39 |
| VSS_488 | AN6 | PCIE20X1_1_WAKEN_M2/I2C2_SCL_M4/UART6_TX_M1/SPI4_MOSI_M2/GPIO1_A1_d | L40 |
| VSS_489 | AN7 | AVSS_20 | L41 |
| OTP_VDDOTP_0V75 | AN8 | PCIE20_0_REFCLKP | L42 |
| HDMI/eDP_TX0_AVDD_0V75 | AN10 | DDR_CH0_LP4/4X_CS1_B | M1 |
| AVSS_27 | AN11 | VSS_164 | M2 |
| HDMI/eDP_TX0_VDD_0V75_2 | AN12 | VSS_165 | M5 |
| AVSS_28 | AN13 | DDR_CH0_VDDQ_CKE_1 | M6 |
| AVSS_29 | AN14 | DDR_CH0_VDDQ_CKE_2 | M7 |
| AVSS_30 | AN15 | VSS_166 | M8 |
| VSS_490 | AN17 | VSS_167 | M9 |
| AVSS_31 | AN18 | VSS_168 | M10 |
| VDD_GPU_12 | AN21 | VSS_169 | M12 |
| VDD_GPU_13 | AN22 | VSS_170 | M14 |
| VSS_491 | AN23 | DDR_CH1_PLL_DVDD | M16 |
| VSS_492 | AN25 | VSS_171 | M17 |
| VDD_NPU_8 | AN30 | VSS_172 | M19 |
| VSS_493 | AN31 | VSS_173 | M21 |
| VSS_494 | AN32 | VSS_174 | M22 |
| VSS_495 | AN33 | VSS_175 | M23 |
| VSS_496 | AN34 | VDD_CPU_BIG0_1 | M24 |
| VSS_497 | AN35 | VDD_CPU_BIG0_2 | M25 |
| MIPI_CSI0_CLK1P | AN37 | VDD_CPU_BIG0_3 | M28 |
| MIPI_CSI0_CLK1N | AN38 | VDD_CPU_BIG0_4 | M29 |
| VSS_500 | AN39 | VDD_CPU_BIG0_5 | M30 |
| VSS_501 | AN40 | AVSS_21 | M33 |
| MIPI_CSI1_CLK0N | AN41 | AVSS_22 | M34 |
| MIPI_CSI1_CLK0P | AN42 | VSS_176 | M35 |
| VSS_502 | AP2 | VSS_177 | M36 |
| VSS_503 | AP5 | PDM1_CLK1_M1/SATA0_ACT_LED_M1/UART4_TX_M2/SPI0_CLK_M2/GPIO1_B3_d | M37 |
| VSS_504 | AP6 | PDM1_SDI3_M1/UART4_RX_M2/SPI0_MOSI_M2/GPIO1_B2_d | M38 |
| AVSS_32 | AP7 | PDM1_CLK0_M1/UART7_RX_M2/SPI0_CS0_M2/GPIO1_B4_u | M39 |
| AVSS_33 | AP8 | HDMI_TX0_HPD_M0/SPI2_MOSI_M0/GPIO1_A5_d | M40 |
| AVSS_34 | AP9 | I2S0_LRCK_RX/PDM0_CLK0_M0/I2C4_SDA_M4/PWM15_IR_M2/GPIO1_C6_d | M41 |
| AVSS_35 | AP10 | I2S0_SCLK_TX/I2C6_SCL_M1/UART3_CTSN/PWM7_IR_M2/SPI4_CS0_M0/GPIO1_C3_d | M42 |
| AVSS_36 | AP11 | DDR_CH0_DQ2_B | N1 |
| AVSS_37 | AP16 | DDR_CH0_DQ13_B | N2 |
| TYPEC0_DP0_VDDA_0V85_1 | AP18 | VSS_178 | N3 |
| AVSS_38 | AP22 | DDR_CH0_DQ12_B | N5 |
| SARADC_AVDD_1V8 | AP23 | DDR_CH0_DQ15_B | N6 |
| VSS_505 | AP25 | VSS_179 | N7 |
| VSS_506 | AP27 | VSS_180 | N9 |
| VDD_NPU_9 | AP30 | VSS_181 | N11 |
| AVSS_39 | AP31 | VSS_182 | N12 |
| AVSS_40 | AP32 | DDR_CH1_PLL_AVSS | N15 |
| VSS_507 | AP33 | VSS_183 | N16 |
| VSS_508 | AP34 | VSS_184 | N17 |
| VSS_509 | AP35 | VSS_185 | N18 |
| VSS_510 | AP37 | VSS_186 | N21 |
| VSS_511 | AP38 | VSS_187 | N22 |
| VSS_512 | AP39 | VDD_CPU_BIG0_6 | N24 |
| VSS_513 | AP40 | VDD_CPU_BIG0_7 | N25 |
| MIPI_CSI1_D3N | AP41 | AVSS_23 | N33 |
| MIPI_CSI1_D3P | AP42 | VSS_188 | N34 |
| SDMMC_CLK/PDM1_CLK0_M0/TEST_CLKOUT_M0/MCU_JTAG_TMS_M0/UART5_TX_M0/GPIO4_D5_d | AR1 | OSC_1V8_1 | N35 |
| SDMMC_D1/PDM1_SDI2_M0/JTAG_TMS_M1/I2C3_SDA_M4/UART2_RX_M1/PWM9_M1/GPIO4_D1_u | AR2 | OSC_1V8_2 | N36 |
| VSS_514 | AR3 | PMUIO1_1V8_1 | N37 |
| VSS_515 | AR4 | VSS_189 | N38 |
| DDR_CH0_WCK0N_A | AR5 | VSS_190 | N39 |
| DDR_CH0_WCK0P_A | AR6 | VSS_191 | N40 |
| AVSS_41 | AR9 | I2C3_SCL_M0/UART3_TX_M0/SPI4_MOSI_M0/GPIO1_C1_z | N41 |
| AVSS_42 | AR16 | I2S0_SDI0/GPIO1_D4_d | N42 |
| AVSS_43 | AR18 | DDR_CH0_RESET_B | P1 |
| TYPEC0_DP0_VDDA_0V85_2 | AR19 | VSS_192 | P2 |
| AVSS_44 | AR20 | DDR_CH0_DQ5_B | P3 |
| AVSS_45 | AR21 | DDR_CH0_DQ4_B | P4 |
| AVSS_46 | AR22 | DDR_CH0_DQ7_B | P5 |
| TYPEC0_DP0_VDDH_1V8 | AR23 | VSS_193 | P6 |
| AVSS_47 | AR25 | VSS_194 | P7 |
| MIPI_D/C_PHY1_VDD | AR27 | VSS_195 | P8 |
| MIPI_D/C_PHY1_VDD_1V8_1 | AR30 | VSS_196 | P9 |
| MIPI_D/C_PHY0_VDD | AR33 | DDR_CH0_VDDQ_1 | P10 |
| MIPI_D/C_PHY1_VDD_1V2_1 | AR34 | VSS_197 | P12 |
| MIPI_D/C_PHY0_VDD_1V2_2 | AR35 | VDD_VDENC_1 | P15 |
| GMAC1_PPSTRIG/I2C3_SDA_M1/UART7_TX_M1/SPI1_MISO_M1/GPIO3_C0_d | AR36 | VSS_198 | P16 |
| GMAC1_TXD3/SDIO_D1_M1/I2S3_SCLK/AUDDSM_LN/FSPI_D2_M2/I2C6_SCL_M4/PWM11_IR_M0/SPI4_MOSI_M1/GPIO3_A1_u | AR37 | VSS_199 | P17 |
| GMAC1_TXD2/SDIO_D0_M1/I2S3_MCLK/FSPI_D0_M2/I2C6_SDA_M4/PWM10_M0/SPI4_MISO_M1/GPIO3_A0_u | AR38 | VSS_200 | P18 |
| GMAC1_RXD1/I2S2_SCLK_RX_M1/MIPI_CAMERA3_CLK_M1/PWM9_M0/GPIO3_B0_u | AR39 | VSS_201 | P19 |
| VSS_516 | AR40 | VDD_CPU_BIG0_8 | P23 |
| VSS_517 | AR41 | VSS_202 | P25 |
| SDMMC_D3/PDM1_SDI0_M0/JTAG_TMS_M0/I2C8_SDA_M0/UART5_RTSN_M0/PWM10_M1/GPIO4_D3_u | AT1 | VSS_203 | P26 |
| VSS_518 | AT2 | VSS_204 | P27 |
| DDR_CH0_WCK1N_A | AT3 | VSS_205 | P28 |
| DDR_CH0_WCK1P_A | AT4 | VSS_206 | P29 |
| VSS_519 | AT5 | VSS_207 | P30 |
| VSS_520 | AT6 | VSS_208 | P31 |
| AVSS_48 | AT7 | VSS_209 | P32 |
| AVSS_49 | AT8 | VSS_210 | P33 |
| USB20_AVDD_3V3 | AT10 | VSS_211 | P34 |
| USB20_DVDD_0V75_1 | AT11 | PDM0_SDI0_M0/SPI1_CS1_M2/GPIO1_D5_d | P38 |
| USB20_DVDD_0V75_2 | AT12 | I2S0_LRCK_TX/I2C2_SCL_M3/UART4_RTSN/GPIO1_C5_d | P39 |
| USB20_AVDD_1V8_1 | AT13 | I2S0_SDO3/I2S0_SDI2/PDM0_SDI2_M0/I2C1_SCL_M4/UART4_TX_M0/PWM0_M1/SPI1_CLK_M2/GPIO1_D2_d | P40 |
| USB20_AVDD_1V8_2 | AT14 | I2S0_SDO0/I2C4_SCL_M4/UART4_CTSN/GPIO1_C7_d | P41 |
| CIF_HREF/BT1120_D8/I2S1_SDO1_M0/PCIE20X1_1_BUTTON_RSTN/I2C7_SCL_M3/UART8_RTSN_M0/PWM14_M1/SPI0_CS0_M1/GPIO4_B2_u | AT15 | DDR_CH0_A2_B | R1 |
| AVSS_50 | AT16 | DDR_CH0_A1_B | R2 |
| TYPEC0_DP0_VDD_0V85 | AT18 | VSS_212 | R3 |
| AVSS_51 | AT19 | VSS_213 | R4 |
| AVSS_52 | AT20 | VSS_214 | R8 |
| AVSS_53 | AT21 | DDR_CH0_VDDQ_2 | R10 |
| AVSS_54 | AT22 | VDD_VDENC_2 | R15 |
| AVSS_55 | AT23 | VSS_215 | R16 |
| MIPI_D/C_PHY1_VREG | AT27 | VSS_216 | R20 |
| AVSS_56 | AT29 | VSS_217 | R21 |
| MIPI_D/C_PHY0_VDD_1V8_2 | AT30 | VDD_CPU_BIG0_9 | R23 |
| MIPI_D/C_PHY0_VREG | AT33 | VDD_CPU_BIG0_10 | R24 |
| VSS_521 | AT36 | VSS_218 | R25 |
| GMAC1_RXD0/MIPI_CAMERA2_CLK_M1/PWM8_M0/GPIO3_A7_u | AT37 | VDD_CPU_BIG1_1 | R26 |
| GMAC1_RXD2/SDIO_D2_M1/I2S3_LRCK/AUDDSM_LP/FSPI_D2_M2/UART8_TX_M1/SPI4_CLK_M1/GPIO3_A2_u | AT38 | VDD_CPU_BIG1_2 | R27 |
| GMAC1_TXCLK/SDIO_CMD_M1/I2S3_SDI/AUDDSM_RP/UART8_RTSN_M1/SPI4_CS1_M1/GPIO3_A4_d | AT39 | VDD_CPU_BIG1_3 | R28 |
| GMAC1_RXD3/SDIO_D3_M1/I2S3_SDO/AUDDSM_RN/FSPI_D3_M2/UART8_RX_M1/SPI4_CS0_M1/GPIO3_A3_u | AT40 | VDD_CPU_BIG1_4 | R29 |
| MIPI_CSI1_D2P | AT41 | VDD_CPU_BIG1_5 | R30 |
| MIPI_CSI1_D2N | AT42 | VDD_CPU_BIG1_6 | R31 |
| SDMMC_CMD/PDM1_CLK1_M0/MCU_JTAG_TCK_M0/UART5_RX_M0/PWM7_IR_M1/GPIO4_D4_u | AU1 | VDD_CPU_BIG1_7 | R32 |
| VSS_522 | AU2 | VDD_CPU_BIG1_8 | R33 |
| VSS_523 | AU3 | VSS_219 | R35 |
| VSS_524 | AU4 | PMUIO1_1V8_2 | R36 |
| USB20_HOST1_REXT | AU6 | I2C3_SDA_M0/UART3_RX_M0/SPI4_MISO_M0/GPIO1_C0_z | R38 |
| TYPEC0_USB20_OTG0_REXT | AU7 | I2S0_SDI1/PDM0_SDI3_M0/I2C1_SDA_M4/UART4_RX_M0/PWM1_M1/SPI1_CS0_M2/GPIO1_D3_d | R39 |
| AVSS_57 | AU8 | VSS_220 | T2 |
| CIF_D5/BT1120_D5/I2S1_SDI0_M0/I2C3_SDA_M2/UART3_TX_M2/SPI2_MOSI_M1/GPIO4_A5_d | AU15 | VSS_221 | T3 |
| AVSS_58 | AU16 | VSS_222 | T4 |
| AVSS_59 | AU18 | DDR_CH0_VDDQ_3 | T10 |
| AVSS_60 | AU19 | DDR_CH0_VDD_1 | T12 |
| AVSS_61 | AU21 | DDR_CH0_VDD_2 | T13 |
| MIPI_CAMERA0_CLK_M0/SPDIF1_TX_M1/I2S1_SDO0_M0/SATA2_ACT_LED_M0/I2C6_SCL_M3/UART8_RX_M0/SPI0_CS1_M1/GPIO4_B1_u | AU22 | VDD_VDENC_3 | T15 |
| BT1120_D11/UART9_RX_M1/PWM12_M1/SPI3_MISO_M1/GPIO4_B5_d | AU23 | VSS_224 | T16 |
| AVSS_62 | AU24 | VSS_225 | T17 |
| AVSS_63 | AU25 | VSS_226 | T18 |
| AVSS_64 | AU27 | VSS_227 | T20 |
| AVSS_65 | AU28 | VSS_228 | T21 |
| AVSS_66 | AU29 | VSS_229 | T24 |
| CIF_D11/PCIE20X1_2_CLKREQN_M0/HDMI_TX0_SCL_M2/I2C5_SCL_M0/SPI3_MOSI_M3/GPIO3_C7_u | AU30 | VSS_230 | T25 |
| AVSS_67 | AU31 | VDD_CPU_BIG1_9 | T26 |
| CIF_D8/FSPI_CS0N_M2/UART5_TX_M1/SPI3_CS0_M3/GPIO3_C4_u | AU34 | VSS_231 | T35 |
| VSS_525 | AU35 | VSS_232 | T36 |
| VSS_526 | AU38 | VSS_233 | T37 |
| VSS_527 | AU39 | VSS_234 | T38 |
| VSS_528 | AU40 | VSS_235 | T39 |
| MIPI_CSI1_CLK1P | AU41 | VSS_236 | T40 |
| MIPI_CSI1_CLK1N | AU42 | XIN_24M | T41 |
| SDMMC_D2/PDM1_SDI1_M0/JTAG_TCK_M0/I2C8_SCL_M0/UART5_CTSN_M0/GPIO4_D2_u | AV1 | XOUT_24M | T42 |
| SDMMC_D0/PDM1_SDI3_M0/JTAG_TCK_M1/I2C3_SCL_M4/UART2_TX_M1/PWM8_M1/GPIO4_D0_u | AV2 | VSS_223 | T7 |
| DDR_CH0_DQS1N_A | AV3 | DDR_CH0_A0_A | U1 |
| DDR_CH0_DQS1P_A | AV4 | DDR_CH0_A0_B | U2 |
| VSS_529 | AV5 | DDR_CH0_DQ0_B | U3 |
| USB20_HOST0_DM | AV6 | DDR_CH0_DQ6_B | U4 |
| USB20_HOST1_DP | AV7 | DDR_CH0_DQ3_B | U5 |
| AVSS_68 | AV8 | VSS_237 | U6 |
| AVSS_69 | AV9 | VSS_238 | U7 |
| TYPEC0_USB20_VBUSDET | AV10 | VSS_239 | U8 |
| SARADC_IN2 | AV11 | DDR_CH0_VDD_3 | U12 |
| AVSS_70 | AV12 | DDR_CH0_VDD_4 | U13 |
| SARADC_IN3 | AV13 | VDD_VDENC_4 | U15 |
| AVSS_71 | AV14 | VSS_240 | U16 |
| AVSS_72 | AV15 | VSS_241 | U17 |
| AVSS_73 | AV16 | VSS_242 | U18 |
| CIF_D6/BT1120_D6/I2S1_SDI1_M0/I2C5_SCL_M2/UART3_RX_M2/SPI2_CLK_M1/GPIO4_A6_d | AV18 | VSS_243 | U20 |
| CIF_D0/BT1120_D0/I2S1_MCLK_M0/PCIE20X1_1_CLKREQN_M1/UART9_RTSN_M1/SPI0_MISO_M1/GPIO4_A0_d | AV19 | VSS_244 | U21 |
| AVSS_74 | AV21 | VSS_245 | U22 |
| BT1120_D13/PCIE20X1_2_CLKREQN_M1/HDMI_TX0_SCL_M0/I2C5_SDA_M1/SPI3_CLK_M1/GPIO4_B7_u | AV22 | VSS_246 | U23 |
| CIF_VSYNC/BT1120_D9/I2S1_SDO2_M0/PCIE20X1_2_BUTTON_RSTN/I2C7_SDA_M3/UART8_CTSN_M0/PWM15_IR_M1/GPIO4_B3_u | AV23 | VSS_247 | U24 |
| AVSS_75 | AV25 | VSS_248 | U25 |
| CIF_D2/BT1120_D2/I2S1_LRCK_TX_M0/PCIE20X1_1_PERSTN_M1/SPI0_CLK_M1/GPIO4_A2_d | AV26 | VDD_CPU_BIG1_10 | U26 |
| CIF_CLKOUT/BT1120_D10/I2S1_SDO3_M0/DP0_HPDIN_M0/SPDIF0_TX_M1/UART9_TX_M1/PWM11_IR_M1/GPIO4_B4_u | AV27 | I2S0_SCLK_RX/PDM0_CLK1_M0/I2C2_SDA_M3/PWM11_IR_M2/SPI4_CS1_M0/GPIO1_C4_d | U35 |
| AVSS_76 | AV29 | I2S0_MCLK/I2C6_SDA_M1/UART3_RTSN/PWM3_IR_M2/SPI4_CLK_M0/GPIO1_C2_d | U36 |
| CIF_D10/SPI3_MISO_M3/GPIO3_C6_u | AV30 | I2S0_SDO1/I2C7_SCL_M0/UART6_TX_M2/SPI1_MISO_M2/GPIO1_D0_d | U37 |
| HDMI_TX0_HPD_M1/MCU_JTAG_TCK_M1/UART9_RX_M2/SPI0_CS0_M3/GPIO3_D4_d | AV31 | I2S0_SDO2/I2S0_SDI3/PDM0_SDI1_M0/I2C7_SDA_M0/UART6_RX_M2/SPI1_MOSI_M2/GPIO1_D1_d | U38 |
| AVSS_77 | AV32 | VSS_249 | U39 |
| AVSS_78 | AV33 | VSS_250 | U40 |
| CIF_D9/FSPI_CS1N_M2/UART5_RX_M1/SPI3_CS1_M3/GPIO3_C5_u | AV34 | VSS_251 | U41 |
| GMAC1_TXD1/I2S2_MCLK_M1/UART2_CTSN/GPIO3_B4_u | AV35 | DDR_CH0_CKB_B | V1 |
| VSS_530 | AV36 | DDR_CH0_CK_B | V2 |
| ETH1_REFCLKO_25M/MIPI_CAMERA1_CLK_M1/I2C4_SCL_M0/GPIO3_A6_d | AV37 | VSS_252 | V3 |
| GMAC1_RXCLK/SDIO_CLK_M1/MIPI_CAMERA0_CLK_M1/FSPI_CLK_M2/I2C4_SDA_M0/UART8_CTSN_M1/GPIO3_A5_d | AV38 | DDR_CH0_DM0_B | V5 |
| GMAC1_RXDV_CRS/I2S2_LRCK_RX_M1/MIPI_CAMERA4_CLK_M1/UART2_TX_M2/PWM2_M1/GPIO3_B1_d | AV39 | VSS_253 | V6 |
| GMAC1_MDC/MIPI_TE0/I2C8_SCL_M4/UART7_RTSN_M1/PWM14_M0/SPI1_CS0_M1/GPIO3_C2_d | AV40 | VSS_254 | V7 |
| VSS_531 | AV41 | VSS_255 | V8 |
| VSS_532 | AW3 | DDR_CH0_VDDQ_4 | V10 |
| VSS_533 | AW4 | DDR_CH0_VDD_MIF_1 | V12 |
| USB20_HOST0_REXT | AW5 | DDR_CH0_VDD_MIF_2 | V13 |
| USB20_HOST0_DP | AW6 | DDR_CH0_VDD_MIF_3 | V14 |
| USB20_HOST1_DM | AW7 | VSS_256 | V16 |
| AVSS_79 | AW8 | VSS_257 | V17 |
| AVSS_80 | AW9 | VSS_258 | V19 |
| TYPEC0_USB20_OTG_ID | AW10 | VSS_259 | V23 |
| TYPEC0_DP0_REXT | AW11 | VSS_260 | V24 |
| AVSS_81 | AW12 | VSS_261 | V25 |
| SARADC_IN5 | AW13 | VDD_CPU_BIG1_MEM_1 | V26 |
| AVSS_82 | AW14 | VDD_CPU_BIG1_MEM_2 | V27 |
| SARADC_IN0_BOOT | AW15 | VDD_CPU_BIG1_MEM_3 | V28 |
| AVSS_83 | AW16 | VDD_CPU_BIG1_MEM_4 | V29 |
| AVSS_84 | AW17 | VSS_262 | V30 |
| CIF_D1/BT1120_D1/I2S1_SCLK_TX_M0/PCIE20X1_1_WAKEN_M1/UART9_CTSN_M1/SPI0_MOSI_M1/GPIO4_A1_d | AW18 | VSS_263 | V31 |
| CIF_D4/BT1120_D4/I2S1_LRCK_RX_M0/I2C3_SCL_M2/UART0_RX_M2/SPI2_MISO_M1/GPIO4_A4_d | AW19 | VSS_264 | V32 |
| AVSS_85 | AW21 | VSS_265 | V33 |
| BT1120_D12/SATA0_ACT_LED_M0/I2C5_SCL_M1/PWM13_M1/SPI3_MOSI_M1/GPIO4_B6_d | AW22 | VSS_266 | V34 |
| BT1120_D14/PCIE20X1_2_WAKEN_M1/HDMI_TX0_SDA_M0/I2C8_SCL_M3/SPI3_CS0_M1/GPIO4_C0_u | AW23 | PMUIO2_1 | V35 |
| AVSS_86 | AW25 | PMUIO2_2 | V36 |
| CIF_D7/BT1120_D7/I2S1_SDI2_M0/I2C5_SDA_M2/SPI2_CS0_M1/GPIO4_A7_d | AW26 | PMUIO2_1V8_1 | V37 |
| CIF_CLKIN/BT1120_CLKOUT/I2S1_SDI3_M0/I2C6_SDA_M3/UART8_TX_M0/SPI2_CS1_M1/GPIO4_B0_d | AW27 | VSS_267 | V38 |
| AVSS_87 | AW28 | VSS_268 | V39 |
| AVSS_88 | AW29 | VSS_269 | V40 |
| MCU_JTAG_TMS_M1/UART9_TX_M2/PWM11_IR_M3/SPI0_CS1_M3/GPIO3_D5_d | AW30 | TVSS | V41 |
| CIF_D12/PCIE20X1_2_WAKEN_M0/HDMI_TX0_SDA_M2/I2C5_SDA_M0/UART4_RX_M1/PWM8_M2/SPI3_CLK_M3/GPIO3_D0_u | AW31 | NPOR | V42 |
| AVSS_89 | AW32 | VSS_270 | W2 |
| AVSS_90 | AW33 | VSS_271 | W5 |
| GMAC1_TXER/I2S2_SDI_M1/UART2_RX_M2/PWM3_IR_M1/GPIO3_B2_d | AW34 | VSS_272 | W7 |
| GMAC1_TXD0/I2S2_SDO_M1/UART2_RTSN/GPIO3_B3_u | AW35 | VSS_273 | W8 |
| AVSS_91 | AW36 | VSS_274 | W9 |
| GMAC1_MCLKINOUT/I2S2_LRCK_TX_M1/UART3_RX_M1/PWM13_M0/GPIO3_B6_d | AW37 | DDR_CH0_VDDQ_5 | W10 |
| GMAC1_PPSCLK/UART7_RX_M1/SPI1_CLK_M1/GPIO3_C1_d | AW38 | VDD_VDENC_5 | W16 |
| GMAC1_MDIO/MIPI_TE1/I2C8_SDA_M4/UART7_CTSN_M1/PWM15_IR_M0/SPI1_CS1_M1/GPIO3_C3_d | AW39 | VDD_VDENC_MEM_1 | W17 |
| AVSS_92 | AW40 | VSS_275 | W18 |
| MIPI_CSI0_D3P | AW41 | VSS_276 | W19 |
| MIPI_CSI0_D3N | AW42 | VSS_277 | W22 |
| HDMI_TX0_SBDN/EDP_TX0_AUXN | AY1 | VSS_278 | W23 |
| AVSS_93 | AY2 | VSS_279 | W24 |
| HDMI/eDP_TX0_REXT | AY3 | VSS_280 | W26 |
| AVSS_94 | AY4 | VDD_LOGIC_3 | W33 |
| AVSS_95 | AY5 | REFCLK_OUT/GPIO0_A0_d | W38 |
| AVSS_96 | AY7 | SPI2_MOSI_M2/I2C0_SDA_M0/GPIO0_A6_z | W39 |
| AVSS_97 | AY8 | SPI2_CS0_M2/I2C1_SDA_M1/PWM5_M0/UART0_TX_M1/GPIO0_B1_z | W40 |
| TYPEC0_USB20_OTG_DM | AY10 | PMIC_SLEEP1/GPIO0_A2_d | W41 |
| TYPEC0_USB20_OTG_DP | AY11 | PMIC_INT_L/GPIO0_A7_u | W42 |
| AVSS_99 | AY12 | DDR_CH0_A4_A | Y1 |
| SARADC_IN1 | AY13 | DDR_CH0_LP4/4X_CS0_A | Y2 |
| AVSS_100 | AY14 | VSS_281 | Y3 |
| SARADC_IN4 | AY15 | VSS_282 | Y4 |
| AVSS_101 | AY16 | VSS_283 | Y5 |
| AVSS_102 | AY17 | VSS_284 | Y6 |
| AVSS_103 | AY18 | DDR_CH0_VDDQ_6 | Y10 |
| CIF_D3/BT1120_D3/I2S1_SCLK_RX_M0/UART0_TX_M2/GPIO4_A3_d | AY19 | VSS_285 | Y11 |
| AVSS_104 | AY21 | DDR_CH0_PLL_AVDD1V8 | Y14 |
| AVSS_105 | AY22 | VDD_VDENC_MEM_2 | Y17 |
| AVSS_106 | AY23 | VSS_286 | Y18 |
| AVSS_107 | AY25 | VSS_287 | Y19 |
| BT1120_D15/SPDIF1_TX_M2/PCIE20X1_2_PERSTN_M1/HDMI_TX0_CEC_M0/I2C8_SDA_M3/PWM6_M1/SPI3_CS1_M1/GPIO4_C1_d | AY26 | VSS_288 | Y22 |
| CIF_D13/PCIE20X1_2_PERSTN_M0/UART4_TX_M1/PWM9_M2/SPI0_MISO_M3/GPIO3_D1_d | AY27 | VSS_289 | Y23 |
| AVSS_108 | AY28 | VSS_290 | Y24 |
| AVSS_109 | AY29 | PLL_DVDD0V75 | Y26 |
| CIF_D14/I2C7_SCL_M2/UART9_RTSN_M2/SPI0_MOSI_M3/GPIO3_D2_d | AY30 | VSS_291 | Y28 |
| CIF_D15/I2C7_SDA_M2/UART9_CTSN_M2/PWM10_M2/SPI0_CLK_M3/GPIO3_D3_d | AY31 | VSS_292 | Y29 |
| AVSS_110 | AY32 | VSS_293 | Y30 |
| AVSS_111 | AY33 | VSS_294 | Y31 |
| GMAC1_PTP_REF_CLK/I2C3_SCL_M1/SPI1_MOSI_M1/GPIO3_B7_d | AY34 | VSS_295 | Y32 |
| GMAC1_TXEN/I2S2_SCLK_TX_M1/UART3_TX_M1/PWM12_M0/GPIO3_B5_u | AY35 | VDD_LOGIC_4 | Y33 |
| AVSS_112 | AY36 | PMUIO2_1V8_2 | Y37 |
| AVSS_113 | AY37 | SPI2_MISO_M2/I2C0_SCL_M0/GPIO0_B3_z | Y38 |
| AVSS_114 | AY39 | SPI2_CLK_M2/SDMMC_PWREN/PMU_DEBUG/GPIO0_A5_d | Y39 |
| MIPI_CSI0_D1N | AY40 | EMMC_D1/FSPI_D1_M0/GPIO2_D1_u | Y40 |
| AVSS_115 | AY41 | EMMC_D0/FSPI_D0_M0/GPIO2_D0_u | Y41 |
| MIPI_CSI0_D2P | AY42 |  |  |

## 3. Caractéristiques électriques {#3-electrical-specifications}

### 3.1 Évaluations absolues {#31-absolute-ratings}

Le dépassement de ces limites peut endommager de façon permanente l'appareil; une exposition prolongée à des maxima absolus nuit à la fiabilité.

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
| Tension d'alimentation 0.75V | PMU_0V75 PLL_DVDD0V75 USB20_DVDD_0V75 HDMI/eDP_TX0_VDD_0V75 HDMI/eDP_TX0_AVDD_0V75 MIPI_CSI0_AVCC0V75 OTP_VDDOTP_0V75 | -0.3 | 0.95 | V |
| Tension d'alimentation 0.85V | DDR_CH0_VDD DDR_CH0_VDD_MIF DDR_CH0_PLL_DVDD DDR_CH1_VDD DDR_CH1_VDD_MIF DDR_CH1_PLL_DVDD TYPEC0_DP0_VDD_0V85 TYPEC0_DP0_VDDA_0V85 MIPI_D/C_PHY0_VDD MIPI_D/C_PHY1_VDD PCIE20_SATA30_0_AVDD_0V85 PCIE20_SATA30_USB30_2_AVDD_0V85 | -0.3 | 1.00 | V |
| Tension d'alimentation 1.2V | MIPI_D/C_PHY_VDD_1V2 | -0.3 | 1.35 | V |
| Tension d'alimentation 1.8V | DDR_CH0_PLL_AVDD1V8 DDR_CH1_PLL_AVDD1V8 PLL_AVDD1V8 USB20_AVDD_1V8 TYPEC0_DP0_VDDH_1V8 HDMI/eDP_TX0_VDD_CMN_1V8 HDMI/eDP_TX0_VDD_IO_1V8 MIPI_CSI0_AVCC1V8 MIPI_D/C_PHY_VDD_1V8 PCIE20_SATA30_0_AVDD_1V8 PCIE20_SATA30_USB30_2_AVDD_1V8 SARADC_AVDD_1V8 OSC_1V8 | -0.5 | 1.98 | V |
| Tension d'alimentation 3.3V | USB20_AVDD_3V3 | -0.5 | 3.63 | V |
| 1.8V seulement tension d'alimentation GPIO | PMUIO1_1V8 EMMCIO_1V8 VCCIO1_1V8 | -0.5 | 1.98 | V |
| Tension d'alimentation 1.8V/3.3V GPIO | PMUIO2 VCCIO2 VCCIO4 VCCIO5 VCCIO6 | -0.5 | 3.63 | V |
| Tension d'alimentation pour DDR IO (LPDDR4/4X 0.6V; LPDDR5/5X 0.5V) | DDR_CH0_VDDQ DDR_CH0_VDDQ_CK DDR_CH1_VDDQ DDR_CH1_VDDQ_CK | -0.3 | 0.7 | V |
| Tension d'alimentation pour DDR IO (LPDDR4/4X 1.1V; LPDDR5/5X 1.05V) | DDR_CH0_VDDQ_CKE DDR_CH1_VDDQ_CKE | -0.3 | 1.25 | V |
| Température de stockage | Tstg | -40 | 125 | ℃ |
| Température de conjonction maximale | Tj | NA | 125 | ℃ |

### 3.2 Fonctionnement recommandé {#32-recommended-operation}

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
| Puissance numérique GPIO (1.8V seulement) | PMUIO1_1V8, VCCIO1_1V8 | 1.65 | 1.8 | 1.95 | V |
| Puissance numérique GPIO (3.3V/1.8V) | PMUIO2, VCCIO2, VCCIO4, VCCIO5, VCCIO6 | 2.7 1.65 | 3.3 1.8 | 3.6 1.95 | V |
| Puissance de l'IO eMMC (1.8V) | EMMCIO_1V8 | 1.65 | 1.8 | 1.95 | V |
| DDR CH0 Puissance logique (0.85V) | DDR_CH0_VDD, DDR_CH0_VDD_MIF, DDR_CH1_VDD, DDR_CH1_VDD_MIF | 0.675 | 0.85 | 0.935 | V |
| Puissance de DDR CH0_PLL(0.85V) | DDR_CH0_PLL_DVDD, DDR_CH1_PLL_DVDD | 0.675 | 0.75 | 0.8925 | V |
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
| Puissance analogique USB & DP (0.85V) | TYPEC0_DP0_VDD_0V85, TYPEC0_DP0_VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| Puissance analogique USB & DP (1.8V) | TYPEC0_DP0_VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |
| Puissance analogique de PHY PIPE Combo(0.9V) | PCIE20_SATA30_0_AVDD_0V85, PCIE20_SATA30_USB30_2_AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| Puissance analogique de PHY PIPE Combo(1.8V) | PCIE20_SATA30_0_AVDD_1V8, PCIE20_SATA30_USB30_2_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI CSI DPHY Puissance analogique (0.75V) | MIPI_CSI0_AVCC0V75 | 0.675 | 0.75 | 0.825 | V |
| MIPI CSI DPHY Puissance analogique (1.8V) | MIPI_CSI0_AVCC1V8 | 1.62 | 1.8 | 1.98 | V |
| Puissance analogique MIPI DCPHY (0.85V) | MIPI_D/C_PHY_VDD, MIPI_D/C_PHY1_VDD | 0.7125 | 0.85 | 0.8925 | V |
| Puissance analogique MIPI DCPHY (1.2V) | MIPI_D/C_PHY_VDD_1V2 | 1.14 | 1.2 | 1.26 | V |
| Puissance analogique MIPI DCPHY (1.8V) | MIPI_D/C_PHY_VDD_1V8 | 1.71 | 1.8 | 1.89 | V |
| Alimentation numérique HDMI/eDP TX (0.75V) | HDMI/eDP_TX0_VDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP Puissance analogique TX (0.75V) | HDMI/eDP_TX0_AVDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP Puissance analogique TX (1.8V) | HDMI/eDP_TX0_VDD_CMN_1V8 | 1.62 | 1.8 | 1.98 | V |
| HDMI/eDP Puissance analogique TX (1.8V) | HDMI/eDP_TX0_VDD_IO_1V8 | 1.62 | 1.8 | 1.98 | V |
| SARADC Puissance analogique (1.8V) | SARADC_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| Puissance analogique OTP (0.75V) | OTP_VDDOTP_0V75 | 0.675 | 0.75 | 0.825 | V |
| Puissance analogique OSC(1.8V) | OSC_1V8 | 1.65 | 1.8 | 1.95 | V |
| Fréquence d'entrée de l'horloge OSC |  | NA | 24 | NA | MHz |
| Fréquence max du processeur |  | NA | NA | 2.2-2.4 | GHz |
| Fréquence maximale du GPU |  | NA | NA | 1000 | MHz |
| Fréquence NPU max |  | NA | NA | 1000 | MHz |
| Température de fonctionnement ambiante | TA | 0 | NA | 80 | ℃ |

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

### 3.4 Généralités {#34-general-io}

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

VDDO et DVDD indiquent tous deux l'approvisionnement en OI. Les entrées de courant de traction MIN/MAX ne sont pas négatives et conservent les positions source.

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

Note1: p est la valeur de diviseur d'entrée.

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
| Capacitateur de couplage AC(SATA) | CAC_COUPLING | 6 | NA | 12 | nF |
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
| Interactions de modes communs 50MHz- 450MHz | ΔVCMRX(LF) | -50 | NA | 50 | mV |
| Interactions de modes communs 50MHz- 450MHz | ΔVCMRX(LF) | -25 | NA | 25 | mV |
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
| Plage de température de détection | TRANGE |  | -40 | 25 | 125 | ℃ |
| Résolution | TLSB |  | NA | 1 | NA | ℃ |

## 4. Gestion thermique {#4-thermal-management}

Pour la fiabilité et le fonctionnement, la température maximale absolue de jonction doit rester inférieure à 125°C. Les valeurs thermiques du colis sont des références de simulation et doivent être vérifiées par rapport aux essais physiques. Le PCB de référence a 10 couches, dimensions 200mm x 130mm, à 25°C ambiante.

| Paramètre | Symbole | Typique | Unité |
| --- | --- | --- | --- |
| Résistance thermique de la jonction à l'ambient | 𝜽 𝑱𝑨 | 8.2 | (℃/𝑾) |
| Résistance thermique de la jonction à la rupture | 𝜽 𝑱𝑩 | 3.7 | (℃/𝑾) |
| Résistance thermique de la jonction au cas par cas | 𝜽 𝑱𝑪 | 0.01 | (℃/𝑾) |

## Rapprochement des versions {#version-reconciliation}

La plage de fonctionnement ambiante de Rev1.0 était de −20 à 85°C; le Rev1.2 spécifie entre 0 et 80°C. Il s'agit de limites différentes de version, et non de cotes interchangeables. Rev1.2 ajoute LPDDR5X, les exigences de synchronisation affichage/VOP et RK3588S2-DV. Anciennes étiquettes GPIO absolues/recommandées PMUIO2_1V8/VCCIO2_1V8/VCCIO4_1V8/VCCIO5_1V8/VCCIO6_1V8 deviennent PMUIO2/VCCIO2/VCCIO4/VCCIO5/VCCIO6 avec les mêmes limites numériques. L'ancienne source a énuméré LPDDR4/LPDDR4X/LPDDR5 uniquement.

## Titres de base {#source-qualifications}

Le diagramme de bloc indique six blocs SPI; §11.23 spécifie cinq contrôleurs SPI SPI0–SPI4. La source donne deux maxima d'interférence en mode commun HF et deux plages de LF sans conditions; toutes les lignes restent. La température maximale absolue de jonction est 125°C dans le tableau, tandis que la prose thermique nécessite moins de 125°C. Cette fiche technique ne contient pas de chapitre sur la carte de registre.

## Références officielles {#official-references}

- [ArmSoM](https://docs.armsom.org/)
- [Rockchip](https://www.rock-chips.com/)

{% endraw %}
