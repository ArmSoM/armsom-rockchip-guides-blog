---
title: 'Fiche technique Rockchip RK3588C: spécifications, broches et limites électriques'
description: 'Fiche technique Rockchip RK3588C: spécifications, broches et limites électriques — Rev1.3'
excerpt: 'Fiche technique Rockchip RK3588C: spécifications, broches et limites électriques'
translation_key: 214-rockchip-rk3588c-datasheet
slug: 214-rockchip-rk3588c-datasheet
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588C
- fiche technique
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Fiche technique Rockchip RK3588C: spécifications, broches et limites électriques

Référence de la plateforme ArmSoM pour RK3588C. Les capacités de puces n'établissent pas la compatibilité des cartes : vérifier le dispositif, le schéma, les rails et le BSP. Aucun test matériel n'a été effectué. Les chiffres de source et les valeurs thermiques simulées sont des matériaux Rockchip. Aucune version SDK/kernel n'est spécifiée. La seule source fournie est la fiche technique anglaise RK3588C Rev1.3, datée de 2024-12-12, 33 pages, stockée dans le répertoire CN; tous les chiffres sont des originaux anglais.

## 1.1 {#11}

RK3588C est un processeur de faible puissance et haute performance pour les appareils NVR et les périphériques de calcul de bord. Il intègre quatre cœurs Cortex-A76 et quatre cœurs Cortex-A55, chacun avec un coprocesseur NEON. Les moteurs matériels accélèrent les applications exigeantes. Le décodage vidéo prend en charge les données H.265 et VP9 à 8K@60fps, H.264 à 8K@30fps et AV1 à 4K@60fps. H.264 et H.265 support de codage 8K@30fps; un codage/décodage JPEG de haute qualité et un prétraitement et posttraitement d'images dédiés sont également intégrés. Le GPU 3D prend en charge OpenGLES 1.1, 2.0 et 3.2, OpenCL jusqu'à 2.2 et Vulkan 1.2. Un moteur 2D dédié avec un MMU accélère les opérations d'affichage. Le NPU prend en charge les opérations INT4/INT8/INT16/FP16 mixtes et jusqu'à 6 TOPS; les modèles de TensorFlow, MXNet, PyTorch et Caffe peuvent être convertis. L'interface mémoire externe à quatre canaux prend en charge les besoins en bande passante de LPDDR4/LPDDR4X et les exigences exigeantes. Un ensemble complet d'interface périphérique prend en charge des applications flexibles.

## 1.2.1 {#121}

Microprocesseur. Quatre processeurs d'application ARM Cortex-A76 MPCore et quatre processeurs ARM Cortex-A55 MPCore combinent des performances élevées, une faible puissance et des caches. DSU (DynamIQ Shared Unit) contient le système mémoire L3, la logique de contrôle et les interfaces externes pour le cluster DynamIQ. L'ensemble d'instructions ARMv8-A est entièrement mis en œuvre, y compris ARM NEON Advanced SIMD pour le traitement des médias/signal et les extensions de cryptographie ARMv8 ; TrustZone est pris en charge. Chaque A76 a une instruction 64KB L1, des données 64KB L1 et un cache 512KB L2; chaque A55 a une instruction 32KB L1, des données 32KB L1 et un cache 128KB L2. Les huit cœurs partagent 3MB L3. Huit domaines d'alimentation indépendants prennent en charge les commutateurs d'alimentation interne et le fonctionnement en marche/arrêt commandé externement pour différentes applications: PD_CPU_0/2/3 correspond respectivement aux cœurs A55 1/2/3/4, et PD_CPU_4/5/6/7 à A76 1/2/3/4, chacun comprenant NEON, FPU et L1/L2 instruction/data caches. Trois domaines de tension distincts prennent en charge DVFS : A76_0+A76_1, A76_2+A76_3 et DSU+Cortex-A55.

## 1.2.2 {#122}

Organisation de mémoire. BootROM sur puces boots via SPI, eMMC ou SD/MMC et le code système de téléchargement via USB OTG. La mémoire partagée est en VD_LOGIC; PMU SRAM en VD_PMU sert des applications de faible puissance. La mémoire dynamique externe est conforme à JEDEC LPDDR4/LPDDR4X, avec quatre canaux 16 bits, jusqu'à deux rangs/puces choisis par canal et jusqu'à 32GB espace d'adresse total. SDRAM prend en charge le débranchement et l'auto-rénovation. L'interface eMMC est entièrement conforme à JEDEC eMMC 5.1/5.0 et est compatible avec l'arrière avec 4.51 et plus tôt; HS400, HS200, DDR50 et les modes anciens utilisent des bus 1-, 4 ou 8 bits. SD/MMC prend en charge SD3.0 et MMC 4.51 avec un bus 4 bits. FSPI transfère les données vers/depuis le flash série en utilisant des bus 1-, 2 ou 4 bits et deux puces sélectionnées.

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

Entrée vidéo. Une interface DVP standard 8/10/12/16 bits accepte jusqu'à 150MHz, supporte BT.601/BT.656/BT.1120 et possède une polarité configurable pixel_clk/hsync/vsync.

## 1.2.9 {#129}

Affichez les interfaces. Un HDMI2.1 TX prend en charge x3/x4 FRL, compatibilité avec HDMI2.1 TMDS et spécifications antérieures, taux FRL 3/6/8/10/12Gbps, jusqu'à 7680x4320@60Hz, RGB/YUV jusqu'à 10bits, DSC1.2a et HDCP2.3. Un combo HDMI2.0/eDP1.4 permet à la fois le HDMI ou le eDP. eDP prend en charge x1/x2/x4 et 1.62/2,7/5.4Gbps. HDMI atteint 4096x2160@60Hz avec RGB/YUV jusqu'à 10bits, DSC1.2a et HDCP2.3; eDP atteint 4K@60Hz avec RGB/YCbCr4:4:4/YCbCr4:2:2, 8/10 bits par composant et HDCP1.3. Le timing HDMI devrait suivre CTA-861; HSYNC/HBP/HFP non standard devrait s'aligner sur 4 pixels. Un seul DP TX1.4a combine avec USB3.1 Gen1, supporte les voies 1/2/4, 1.62/2.7/5.4/8.1Gbps, jusqu'à 7680x4320@30Hz, RGB/YUV jusqu'à 10bits, SST, mode Alt DP Type-C et HDCP2.3.1.3. Le délai de PDD devrait suivre le CTA-861; le minimum HSYNC/HBP/HFP non standard est de 16 pixels. BT.1120 la sortie atteint 1920x1080@60Hz et 150MHz.

## 1.2.10 {#1210}

Processeur de sortie vidéo. Sorties maximales : Vidéo Port0 7680x4320@60Hz; Port1 et Port2 chacune 4096x4320@60Hz; Port3 2048x1080@60Hz. Cluster0/1/2/3 chacun supporte 4096x4320 entrée/sortie, AFBCD, RGB/YUV/YUYV, échelle 4-1/4 et rotation. ESMART0/1/2/3 chacun supporte 4096x4320 entrée/sortie, RGB/YUV/YUYV, échelle 8-1/8 et quatre régions. Overlay combine jusqu'à huit couches (quatre clusters+quatre ESMART) en RGB ou YUV. Supports post-traitement HDR10/HLG, HDR2SDR/SDR2HDR et 3D-LUT/P2I/CSC/BCSH/DITHER/CABC/GAMMA/COLORBAR. Le writeback utilise ARGB8888/RGB888/RGB565/YUV420 jusqu'à 1920x1080. Le réglage du VOP nécessite une alignement HACTIVE sur 4 pixels. En mode fractionné, le mode MIPI bicanal ou YUV420, POST HSYNC/HBP/HFP doit s'aligner sur 2 pixels. Le mode vidéo MIPI DSC nécessite au moins 16 pixels de POST HSYNC/HBP/HFP et au moins 8 pixels de DSC_SYS_CTRL HSYNC/HBP/HFP.

## 1.2.11 {#1211}

Interfaces audio. Quatre canaux I2S0 supporte jusqu'à 4 canaux TX ou 4 RX ; I2S1 supporte jusqu'à 8 canaux TX et 8 RX. Les deux utilisent une résolution 16-32 bits, jusqu'à 192kHz, maître/esclave sélectionnable, I2S normal/gauche/droite-justifiée, PCM hâtive/lat1/lat2/lat3 et TDM normal, demi-cycle/un cycle/deux cycles gauche ou quart droit. I2S/PCM/TDM ne peut pas fonctionner simultanément. I2S2/I2S3 prend en charge 2 canaux TX et 2 RX, 16 à 32 bits, jusqu'à 192kHz, maître/esclave programmable, les mêmes trois formats I2S et quatre PCM; I2S et PCM ne peuvent pas fonctionner simultanément. SPDIF0/1 emballe deux échantillons 16 bits dans un emplacement 32 bits, produit des données stéréo biphase, aligne les données 16 à 31 bits gauche/droite dans des tampons 32 bits, transfère le PCM linéaire à 16/20/24 bits et supporte le PCM non linéaire. PDM0/1 offre jusqu'à 8 canaux, résolution 16-24 bits, jusqu'à 192kHz et mode maître réception. Le codec audio numérique comprend deux canaux DAC numériques, I2S/PCM master/slave, un échantillonnage 16 bits, trois modes de mélange par canal DAC et contrôle du volume. VAD lit les données vocales I2S/PDM, détecte l'amplitude, stocke les données de microphone-array et prend en charge une interruption de niveau combinée.

## 1.2.12 {#1212}

Connectivité. SDIO prend en charge SDIO3.0 avec un bus 4 bits. Deux GMAC supportent RGMII à 10/100/1000Mbps et RMII à 10/100Mbps, en duplex entier ou demi-duplex. USB3.1 Gen1 (équivalent à USB3.2 Gen1 et USB3.0) atteint 5Gbps. Une interface OTG, USB3OTG_0, se combine avec DP TX; une interface Host, USB3OTG_2, se combine avec PIPE PHY2. Conformité: USB3.0 révision1.0, USB2.0 sauf USB3OTG_2 et xHCI1.1. Les transferts comprennent le contrôle, le gros avec des flux, l'interruption et l'isochrone; l'IN/OUT simultané est pris en charge. Le cache de descripteur et la pré-formation des données améliorent les performances du système à haute latence. La gestion de l'alimentation prend en charge USB2.0 LPM sauf sur USB3OTG_2 et USB3.1 U0/U1/U2/U3. Les fonctions de l'appareil permettent d'obtenir jusqu'à 10 ET et 6 TU, chacun comprenant le paramètre de contrôle0; jusqu'à 16 ressources de transfert, une par paramètre; configuration flexible des paramètres pour les applications/modes de configuration USB; traitement du matériel ERDY et des ruptures; paramètres en vrac basés sur un flux avec mouvement automatique des données du contrôleur; paramètres isochrones utilisant des tampons de données; descripteurs flexibles supportant la modération entre tampons, les transferts multiples, les transferts isochrones/control et le tampon dispersé. L'hôte xHCI supporte jusqu'à 64 périphériques, un interrupteur, un port USB2.0 sauf USB3OTG_2, un port SuperSpeed et des pilotes standard/open-source xHCI/classe. Les fonctions DRD comprennent l'exploitation d'un appareil/hôte statique et l'utilisation de USB3.1/USB2.0 OTG A/B; USB3OTG_2 supporte uniquement USB3.1 Gen1. Les PSR, la PNH et le RSP ne sont pas pris en charge. USB2.0 PHY prend en charge la détection de la charge de la batterie; USB3OTG_0 prend en charge le mode Alt Type-C/DP; USB3OTG_2 PHY partage PCIe/SATA. Deux hôtes USB2.0 sont conformes à USB2.0, supportant des vitesses élevées/pleine/faible 480/12/1.5Mbps et EHCI1.0/OHCI1.0a. Trois PIPE PHY Combo prennent en charge PCIe2.1/SATA3.0/USB3.1 contrôleurs: PHY0 et PHY1 chacun sélectionner SATA ou PCIe2.1; PHY2 sélectionne SATA, PCIe2.1 ou USB3.1 Gen1. Chaque interface PCIe2.1 a une voie à 5Gbps, suit PCI Express Base2.1 et prend en charge le complexe racine seulement. Chaque interface SATA possède un port 6Gbps, prend en charge eSATA et est conforme à la série ATA3.1/AHCI1.3.1. PCIe3.0 suit Base3.0, prend en charge RC/EP, les taux 2.5Gbps (1.1), 5Gbps (2.1) et 8Gbps (3.0; impressions de source 8Gps), et l'agrégation/bifurcation en voies 1x2 ou 2x1. Cinq contrôleurs SPI (SPI0–SPI4) fournissent deux sorties de sélection de puces et une opération de commande/d'esclave sélecteur de logiciels. Neuf maîtres I2C I2C0–I2C8 prennent en charge l'adressage 7/10 bits et les horloges programmables jusqu'à 100kbit/s en mode standard ou 400kbit/s en mode rapide. Dix UART UART0–UART9 ont chacun des FIFO TX/RX de 64 octets séparés, des transmissions/réceptions 5/6/7/8 bits, des horloges d'entrée sélectionnables pour une durée allant jusqu'à 4Mbps et un contrôle automatique du débit sur tous les UART. USB2.0 OTG prend en charge USB2.0 (source exclue USB3OTG_2), xHCI1.1, contrôle/boucle, y compris les transferts de flux/interruption/isotopes, la mise en cache des descripteurs, la détection des données pré-détection et la détection de charge de batterie. Il offre des rôles OTG A/B statiques/hôte et ID, sans SRP/HNP/RSP; jusqu'à 10 points d'arrêt IN et 6 OUT incluant le damd0, 16 ressources de transfert, une configuration flexible, et un hôte xHCI avec 64 appareils, un interrupteur et un port USB2.0.

## 1.2.13 {#1213}

Autres caractéristiques. Plusieurs groupes GPIO supportent les interruptions sur chaque GPIO, le déclenchement de niveau/de la bordure, la polarité de niveau configurable, le relèvement/décrochage/les deux bords, la faible traction/dump-down sélectionnable et la force de l'entraînement. TS-ADC prend en charge les modes définis par l'utilisateur et automatiques. En mode utilisateur défini start_of_conversion est entièrement contrôlé par un logiciel ou généré par le matériel. Le mode automatique fournit des seuils d'interruption d'alarme élevés/faibles programmables et une température de remise en fonction du système. Sept canaux TS-ADC ont des critères de température configurables indépendants; la plage est de −40–125°C, résolution 1°C. SARADC a une résolution de 12 bits, jusqu'à 1MS/s et quatre entrées à un seul. OTP offre 32Kbit, avec l'espace d'adresse 4k plus élevé non sécurisé (la terminologie de la source est conservée). Le mode sécurisé prend en charge les masques de lecture et de programmation; la programmation est au plus 32 bits, lit au plus 16 mots; l'état de lecture/programme est lisible et les adresses de programme échouées sont enregistrées. Paquet: FCCSP766L, corps 17mm x 19mm, diamètre de la boule 0.3mm, pas 0.6mm & 0.65mm.

## 1.3 Diagramme de bloc {#13-block-diagram}

![1-1. Diagramme de bloc (original anglais).](/docs/rockchip-rk3588c-datasheet/images/figure-1-1.webp)

1-1. Diagramme de bloc (original anglais).

Le diagramme indique également la mémoire partagée 1MB, six unités PVTM, deux unités SPDIF marquées 8ch, des registres système et SRAM/ROM/OTP intégré. Il est dit six unités SPI et eDP1.3, tandis que le texte indique cinq contrôleurs SPI et eDP1.4; ces contradictions sources restent explicites. SD3.0/MMC4.5 dans le diagramme diffère de MMC4.51 dans le texte.

## 2. Paquet {#2-package}

### 2.1 Commande {#21-ordering}

RK3588C: RoHS, ED-FCCSP 17x19 766L, 840PCS par plateau, processeur d'application.

### 2.2 Marquages {#22-markings}

Rockchip est la marque; RKXXXX le nom de la puce; ABC le code sous-traitant; XXXXXX le lot de die; YYWW le code date; NXXXXXX FXX le sous-lot OSAT. La marque d'angle identifie la première broche.

![2-1. Marques de colis (original anglais).](/docs/rockchip-rk3588c-datasheet/images/figure-2-1.webp)

2-1. Marques de colis (original anglais).

![2-2. Vue en haut du paquet (original anglais).](/docs/rockchip-rk3588c-datasheet/images/figure-2-2.webp)

2-2. Vue en haut du paquet (original anglais).

### 2.3 Dimensions {#23-dimensions}

![2-3. Vue en bas du paquet (original anglais).](/docs/rockchip-rk3588c-datasheet/images/figure-2-3.webp)

2-3. Vue en bas du paquet (original anglais).

![2-4. Vue de côté du paquet (original anglais).](/docs/rockchip-rk3588c-datasheet/images/figure-2-4.webp)

2-4. Vue de côté du paquet (original anglais).

![2-5. Dimensions de l'emballage (original anglais).](/docs/rockchip-rk3588c-datasheet/images/figure-2-5.webp)

2-5. Dimensions de l'emballage (original anglais).

| Symbole | Min mm | Typ mm | Nombre maximal de mm | Min pouce | Typ pouce | Max pouce |
| --- | --- | --- | --- | --- | --- | --- |
| A | 1.04 | 1.150 | 1.221 | 0.041 | 0.045 | 0.048 |
| A1 | 0.160 | 0.210 | 0.260 | 0.006 | 0.008 | 0.010 |
| A2 | 0.860 | 0.940 | 0.990 | 0.034 | 0.037 | 0.039 |
| A3 | 0.570 | 0.600 | 0.630 | 0.022 | 0.024 | 0.025 |
| c | 0.300 | 0.340 | 0.380 | 0.012 | 0.013 | 0.015 |
| D | 16.900 | 17.000 | 17.100 | 0.665 | 0.669 | 0.673 |
| E | 18.900 | 19.000 | 19.100 | 0.744 | 0.748 | 0.752 |
| D1 | — | 16.200 | — | — | 0.638 | — |
| E1 | — | 18.000 | — | — | 0.709 | — |
| e1 | — | 0.600 | — | — | 0.024 | — |
| e2 | — | 0.650 | — | — | 0.026 | — |
| b | 0.260 | 0.310 | 0.360 | 0.010 | 0.012 | 0.014 |

Tolérances non fractionnées (mm/inch): aaa 0,150/0,006; ccc 0,200/0,008; ddd 0,150/0,006; ee 0,150/0,006; fff 0,080/0,003. Typ correspond à la source NOM.

### 2.4–2.5 {#2425}

Sensibilité à l'humidité MSL3; finition plomb/matériel de boule SnAgCu.

### 2.6 Table de broche complète {#26-complete-pin-table}

| Nom de la broche | Épingle | Nom de la broche | Épingle |
| --- | --- | --- | --- |
| VSS_1 | A1 | RFU3 | F22 |
| DDR_CH1_DQ10_C | A2 | I2S0_SDO2/I2S0_SDI3/PDM0_SDI1_M0/GPIO1_D1 | F23 |
| DDR_CH1_DQ8_C | A3 | PDM1_CLK1_M1/PCIE30X1_0_WAKEN_M2/SATA0_ACT_LED_M1/UART4_TX_M2/SPI0_CLK_M2/GPIO1_B3 | F24 |
| DDR_CH1_DQ14_C | A4 | VOP_POST_EMPTY/I2C4_SDA_M3/UART6_RTSN_M1/PWM0_M2/SPI4_CLK_M2/GPIO1_A2 | F25 |
| DDR_CH1_DQ12_C | A5 | VSS_40 | F26 |
| DDR_CH1_DM0_C | A6 | PCIE30_PORT0_TX0N | F27 |
| DDR_CH1_DQ5_C | A7 | PCIE30_PORT0_TX0P | F28 |
| DDR_CH1_DQ0_C | A8 | VSS_39 | F21 |
| DDR_CH1_DQ2_C | A9 | DDR_CH0_DQ13_B | G1 |
| VSS_2 | A10 | DDR_CH0_DQ14_B | G2 |
| DDR_CH1_A2_D | A13 | VSS_41 | G3 |
| DDR_CH1_DQ2_D | A15 | DDR_CH0_DQS1N_B | G5 |
| DDR_CH1_DQ0_D | A16 | VSS_42 | G6 |
| DDR_CH1_DQ12_D | A17 | VSS_43 | G7 |
| DDR_CH1_DQ14_D | A18 | DDR_CH1_A2_C | G8 |
| DDR_CH1_DQ8_D | A19 | VSS_44 | G9 |
| DDR_CH1_DQ10_D | A20 | VSS_45 | G10 |
| DDR_CH1_DM0_D | A21 | DDR_CH1_A5_C | G11 |
| PDM1_SDI0_M1/PCIE30X1_1_PERSTN_M2/PWM3_IR_M3/SPI2_CS0_M0/GPIO1_A7 | A23 | VSS_46 | G12 |
| I2C8_SDA_M2/UART1_CTSN_M1/PWM15_IR_M3/GPIO1_D7 | A25 | VSS_47 | G13 |
| I2C8_SCL_M2/UART1_RTSN_M1/PWM14_M2/GPIO1_D6 | A26 | DDR_CH1_A1_D | G14 |
| SPDIF0_TX_M0/I2C5_SCL_M3/UART1_TX_M1/GPIO1_B6 | A27 | VSS_48 | G15 |
| VSS_3 | A28 | VSS_49 | G16 |
| DDR_CH0_DQ9_A | AA1 | DDR_CH1_LP4/4X_CS0_D | G17 |
| DDR_CH0_DQ8_A | AA2 | VSS_50 | G18 |
| VSS_117 | AA3 | VSS_51 | G19 |
| VSS_118 | AA4 | DDR_CH1_DQ6_D | G20 |
| DDR_CH0_DQ13_A | AA5 | RFU1 | G21 |
| DDR_CH0_DQ12_A | AA6 | RFU4 | G22 |
| VSS_119 | AA7 | VSS_52 | G23 |
| VSS_120 | AA8 | VSS_53 | G24 |
| VSS_121 | AA21 | VSS_54 | G25 |
| VCCIO5_1V8 | AA22 | VSS_55 | G26 |
| GMAC1_MDC/I2C8_SCL_M4/UART7_RTSN_M1/PWM14_M0/SPI1_CS0_M1/GPIO3_C2 | AA23 | PCIE30_PORT0_RX1N | G27 |
| EMMC_RSTN/I2C2_SCL_M2/UART5_RTSN_M1/GPIO2_A3 | AA24 | PCIE30_PORT0_RX1P | G28 |
| EMMC_CLKOUT/GPIO2_A1 | AA25 | DDR_CH0_DQ7_B | H1 |
| GMAC1_RXD3/SDIO_D3_M1/I2S3_SDO/AUDDSM_RN/FSPI_D3_M2/UART8_RX_M1/SPI4_CS0_M1/GPIO3_A3 | AA26 | DDR_CH0_DQ12_B | H2 |
| EMMC_D7/FSPI_CS1N_M0/GPIO2_D7 | AA27 | VSS_56 | H3 |
| I2S1_MCLK_M1/JTAG_TCK_M2/I2C1_SCL_M0/UART2_TX_M0/PCIE30X1_1_CLKREQN_M0/GPIO0_B5 | AA28 | DDR_CH0_DQS0P_B | H4 |
| DDR_CH0_DM1_A | AB1 | DDR_CH0_DQS0N_B | H5 |
| DDR_CH0_DQ11_A | AB2 | VSS_57 | H6 |
| VSS_122 | AB3 | VSS_58 | H7 |
| VSS_123 | AB5 | DDR_CH1_ZQ_C | H8 |
| AVSS_2 | AB8 | VSS_59 | H9 |
| VCCIO3_1V8 | AB21 | VSS_60 | H10 |
| EMMC_D6/FSPI_CS0N_M0/GPIO2_D6 | AB26 | VSS_61 | H11 |
| EMMC_D2/FSPI_D2_M0/GPIO2_D2 | AB27 | VSS_62 | H12 |
| DDR_CH0_DQ10_A | AC1 | VSS_63 | H13 |
| VSS_124 | AC2 | VSS_64 | H14 |
| VSS_125 | AC3 | VSS_65 | H15 |
| DDR_CH0_DQS1N_A | AC4 | VSS_66 | H16 |
| DDR_CH0_DQS1P_A | AC5 | VSS_67 | H17 |
| VSS_126 | AC6 | VSS_68 | H18 |
| AVSS_3 | AC7 | DDR_CH1_ZQ_D | H19 |
| HDMI_TX0_VDD_0V75 | AC8 | VSS_69 | H20 |
| VCCIO6_1V8 | AC21 | VSS_70 | H21 |
| ETH0_REFCLKO_25M/I2S2_SDI_M0/I2C6_SCL_M2/SPI1_CS0_M0/GPIO2_C3 | AC22 | VSS_71 | H22 |
| EMMC_CMD/FSPI_CLK_M0/GPIO2_A0 | AC23 | VSS_72 | H23 |
| VSS_127 | AC24 | PCIE30_PORT0_REF_CLKP | H24 |
| EMMC_DATA_STROBE/I2C2_SDA_M2/UART5_CTSN_M1/GPIO2_A2 | AC25 | PCIE30_PORT0_REF_CLKN | H25 |
| EMMC_D1/FSPI_D1_M0/GPIO2_D1 | AC26 | VSS_73 | H26 |
| EMMC_D4/I2C1_SCL_M3/UART5_RX_M2/GPIO2_D4 | AC27 | PCIE30_PORT0_RX0N | H27 |
| EMMC_D0/FSPI_D0_M0/GPIO2_D0 | AC28 | PCIE30_PORT0_RX0P | H28 |
| SDMMC_D0/PDM1_SDI3_M0/JTAG_TCK_M1/I2C3_SCL_M4/UART2_TX_M1/PWM8_M1/GPIO4_D0 | AD2 | DDR_CH0_DQ1_B | J1 |
| SDMMC_D1/PDM1_SDI2_M0/JTAG_TMS_M1/I2C3_SDA_M4/UART2_RX_M1/PWM9_M1/GPIO4_D1 | AD3 | DDR_CH0_DQ0_B | J2 |
| SDMMC_CMD/PDM1_CLK1_M0/MCU_JTAG_TCK_M0/UART5_RX_M0/PWM7_IR_M1/GPIO4_D4 | AD4 | DDR_CH0_DQ2_B | J3 |
| VSS_128 | AD5 | VSS_74 | J4 |
| VSS_129 | AD6 | DDR_CH0_LP4/4X_CS0_B | J5 |
| AVSS_4 | AD7 | VSS_75 | J6 |
| HDMI_TX0_VDD_IO_1V8 | AD8 | DDR_CH0_ZQ_B | J7 |
| HDMI/eDP_TX1_VDD_0V75 | AD9 | VSS_76 | J8 |
| HDMI/eDP_TX1_AVDD_0V75 | AD10 | VSS_77 | J21 |
| VSS_130 | AD11 | PCIE30_PORT0_RESREF | J22 |
| VSS_131 | AD12 | AVSS1_1 | J23 |
| VDD_GPU_9 | AD13 | PCIE20_2_REFCLKP | J24 |
| VDD_GPU_10 | AD14 | PCIE20_2_REFCLKN | J25 |
| VSS_132 | AD15 | AVSS1_2 | J26 |
| VSS_133 | AD16 | PCIE20_2_TXP/SATA30_2_TXP/USB30_SSTXP | J27 |
| VSS_134 | AD17 | PCIE20_2_TXN/SATA30_2_TXN/USB30_SSTXN | J28 |
| VSS_135 | AD18 | DDR_CH0_DQ3_B | K2 |
| VSS_136 | AD19 | VSS_78 | K3 |
| VSS_137 | AD20 | VSS_79 | K5 |
| VSS_138 | AD21 | VSS_80 | K7 |
| VSS_139 | AD22 | DDR_CH01_VDDQ_CKE | K8 |
| VSS_140 | AD23 | VSS_81 | K21 |
| RFU8 | AD24 | PCIE30_PORT0_AVDD0V75 | K22 |
| GMAC0_TXD2/SDIO_D3_M0/I2C8_SDA_M1/UART6_CTSN_M0/GPIO2_B1 | AD25 | AVSS1_3 | K23 |
| EMMC_D3/FSPI_D3_M0/GPIO2_D3 | AD26 | AVSS1_4 | K24 |
| EMMC_D5/I2C1_SDA_M3/UART5_TX_M2/GPIO2_D5 | AD27 | AVSS1_5 | K25 |
| HDMI_TX0_D3N | AE1 | AVSS1_6 | K26 |
| AVSS_5 | AE2 | PCIE20_2_RXN/SATA30_2_RXN/USB30_SSRXN | K27 |
| SDMMC_CLK/PDM1_CLK0_M0/TEST_CLKOUT_M0/MCU_JTAG_TMS_M0/UART5_TX_M0/GPIO4_D5 | AE3 | PCIE20_2_RXP/SATA30_2_RXP/USB30_SSRXP | K28 |
| SDMMC_D3/PDM1_SDI0_M0/JTAG_TMS_M0/I2C8_SDA_M0/UART5_RTSN_M0/PWM10_M1/GPIO4_D3 | AE4 | DDR_CH0_CKB_B | L1 |
| SDMMC_D2/PDM1_SDI1_M0/JTAG_TCK_M0/I2C8_SCL_M0/UART5_CTSN_M0/GPIO4_D2 | AE5 | DDR_CH0_CK_B | L2 |
| AVSS_6 | AE6 | VSS_82 | L3 |
| AVSS_7 | AE7 | DDR_CH0_A3_B | L4 |
| HDMI/eDP_TX1_VDD_IO_1V8 | AE8 | DDR_CH0_A2_B | L5 |
| HDMI_TX0_VDD_CMN_1V8 | AE10 | VSS_83 | L6 |
| VSS_141 | AE11 | DDR_CH0_LP4/4X_CS1_B | L7 |
| VSS_142 | AE12 | VSS_84 | L8 |
| VSS_143 | AE13 | PCIE30_PORT0_AVDD1V8 | L21 |
| VSS_144 | AE14 | PCIE20_SATA30_USB30_2_AVDD_0V85 | L22 |
| VSS_145 | AE15 | AVSS1_7 | L23 |
| VSS_146 | AE16 | PCIE20_1_REFCLKP | L24 |
| VDD_LOGIC_10 | AE17 | PCIE20_1_REFCLKN | L25 |
| VDD_LOGIC_11 | AE18 | AVSS1_8 | L26 |
| VDD_LOGIC_12 | AE19 | PCIE20_1_RXP/SATA30_1_RXP | L27 |
| VDD_LOGIC_13 | AE20 | PCIE20_1_RXN/SATA30_1_RXN | L28 |
| VSS_147 | AE21 | DDR_CH0_CKB_A | M1 |
| VSS_148 | AE22 | DDR_CH0_CK_A | M2 |
| RFU7 | AE23 | VSS_85 | M3 |
| GMAC0_RXD2/SDIO_D0_M0/UART6_RX_M0/GPIO2_A6 | AE24 | VSS_86 | M4 |
| GMAC0_TXD3/SDIO_CMD_M0/I2C3_SCL_M3/GPIO2_B2 | AE25 | DDR_CH0_A1_B | M5 |
| LITCPU_AVS/SPI3_CLK_M2/GPIO0_D3 | AE26 | DDR_CH0_A0_B | M6 |
| I2S1_SDO2_M1/PDM0_SDI2_M1/PWM3_IR_M0/I2C1_SCL_M2/HDMI_TX0_SDA_M1/SPI3_CS0_M2/SATA_CPDET/GPIO0_D4 | AE27 | VSS_87 | M7 |
| I2S1_LRCK0_M1/PWM0_M0/I2C2_SCL_M0/SPI0_CS1_M0/PCIE30X1_1_PERSTN_M0/GPIO0_B7 | AE28 | VSS_88 | M8 |
| AVSS_8 | AF1 | PCIE20_SATA30_1_AVDD_1V8 | M21 |
| HDMI_TX0_D3P | AF2 | PCIE20_SATA30_1_AVDD_0V85 | M22 |
| AVSS_9 | AF3 | AVSS1_9 | M23 |
| AVSS_10 | AF4 | PCIE20_0_REFCLKP | M24 |
| AVSS_11 | AF5 | PCIE20_0_REFCLKN | M25 |
| AVSS_12 | AF6 | AVSS1_10 | M26 |
| AVSS_13 | AF7 | PCIE20_1_TXN/SATA30_1_TXN | M27 |
| AVSS_14 | AF8 | PCIE20_1_TXP/SATA30_1_TXP | M28 |
| AVSS_15 | AF9 | DDR_CH0_A4_A | N2 |
| HDMI/eDP_TX1_VDD_CMN_1V8 | AF10 | DDR_CH0_A5_A | N3 |
| USB20_AVDD_3V3 | AF11 | VSS_89 | N5 |
| AVSS_16 | AF12 | VSS_90 | N7 |
| AVSS_17 | AF13 | VSS_91 | N8 |
| AVSS_18 | AF14 | PCIE20_SATA30_0_AVDD_1V8 | N21 |
| TYPEC0_DP0_VDDH_1V8 | AF15 | PCIE20_SATA30_0_AVDD_0V85 | N22 |
| SARADC_AVDD_1V8 | AF17 | TVSS | N23 |
| VSS_149 | AF18 | AVSS1_11 | N24 |
| CIF_VSYNC/BT1120_D9/I2S1_SDO2_M0/PCIE20X1_2_BUTTON_RSTN/I2C7_SDA_M3/UART8_CTSN_M0/PWM15_IR_M1/GPIO4_B3 | AF20 | AVSS1_12 | N25 |
| VCCIO6 | AF21 | AVSS1_13 | N26 |
| GMAC0_PPSCLK/TEST_CLKOUT_M1/HDMI_TX1_CEC_M0/UART9_RX_M0/SPI1_CS1_M0/GPIO2_C4 | AF22 | PCIE20_0_TXP/SATA30_0_TXP | N27 |
| SPDIF1_TX_M1/I2S1_SDO0_M0/PCIE30X1_0_BUTTON_RSTN/SATA2_ACT_LED_M0/I2C6_SCL_M3/UART8_RX_M0/SPI0_CS1_M1/GPIO4_B1 | AF23 | PCIE20_0_TXN/SATA30_0_TXN | N28 |
| GMAC0_RXCLK/SDIO_D2_M0/I2C8_SCL_M1/UART6_RTSN_M0/GPIO2_B0 | AF24 | VSS_92 | P2 |
| CIF_D15/I2C7_SDA_M2/UART9_CTSN_M2/PWM10_M2/SPI0_CLK_M3/GPIO3_D3 | AF25 | DDR_CH0_DQ3_A | P3 |
| I2S1_SDI2_M1/PDM0_SDI0_M1/I2C6_SDA_M0/UART1_RTSN_M2/PWM6_M0/SPI0_MISO_M0/PCIE30X4_WAKEN_M0/GPIO0_C7 | AF26 | DDR_CH0_A4_B | P4 |
| I2S1_LRCK1_M1/PDM0_CLK1_M1/PWM2_M0/UART0_RX_M0/I2C4_SDA_M2/DP0_HPDIN_M1/PCIE30X1_0_WAKEN_M0/GPIO0_C4 | AF27 | DDR_CH0_A5_B | P5 |
| HDMI_TX0_D0P | AG1 | VSS_93 | P6 |
| HDMI_TX0_D0N | AG2 | DDR_CH0_LP4/4X_CKE0_B | P7 |
| AVSS_19 | AG3 | VSS_94 | P8 |
| HDMI_TX0_REXT | AG4 | OSC_1V8 | P21 |
| HDMI_TX1_SBDN/EDP_TX1_AUXN | AG5 | VSS_95 | P22 |
| USB20_HOST0_REXT | AG6 | TSADC_SHUT_ORG/TSADC_SHUT/GPIO0_A1 | P23 |
| AVSS_20 | AG7 | PMIC_SLEEP1/GPIO0_A2 | P24 |
| USB20_HOST0_DP | AG8 | SPI2_MOSI_M2/I2C0_SDA_M0/GPIO0_A6 | P25 |
| USB20_AVDD_1V8 | AG9 | AVSS1_14 | P26 |
| USB20_DVDD_0V75 | AG10 | PCIE20_0_RXN/SATA30_0_RXN | P27 |
| TYPEC0_USB20_VBUSDET | AG11 | PCIE20_0_RXP/SATA30_0_RXP | P28 |
| TYPEC0_USB20_OTG_ID | AG12 | DDR_CH0_DQ2_A | R1 |
| TYPEC0_DP0_VDD_0V85 | AG14 | DDR_CH0_DQ1_A | R2 |
| TYPEC0_DP0_VDDA_0V85 | AG15 | DDR_CH0_DQ5_A | R3 |
| AVSS_21 | AG17 | VSS_96 | R4 |
| BT1120_D11/PCIE30X4_WAKEN_M1/SATA1_ACT_LED_M0/UART9_RX_M1/PWM12_M1/SPI3_MISO_M1/GPIO4_B5 | AG18 | DDR_CH0_LP4/4X_CKE1_A | R5 |
| CIF_CLKIN/BT1120_CLKOUT/I2S1_SDI3_M0/I2C6_SDA_M3/UART8_TX_M0/SPI2_CS1_M1/GPIO4_B0 | AG20 | DDR_CH0_LP4/4X_CKE1_B | R6 |
| BT1120_D12/PCIE30X4_PERSTN_M1/SATA0_ACT_LED_M0/I2C5_SCL_M1/PWM13_M1/SPI3_MOSI_M1/GPIO4_B6 | AG21 | VSS_97 | R7 |
| RFU6 | AG22 | VSS_98 | R8 |
| CIF_HREF/BT1120_D8/I2S1_SDO1_M0/PCIE30X1_1_BUTTON_RSTN/I2C7_SCL_M3/UART8_RTSN_M0/PWM14_M1/SPI0_CS0_M1/GPIO4_B2 | AG23 | PMU_0V75 | R21 |
| GMAC0_TXCLK/SDIO_CLK_M0/I2C3_SDA_M3/GPIO2_B3 | AG24 | PMUIO2 | R22 |
| RFU5 | AG25 | PMIC_INT_L/GPIO0_A7 | R23 |
| CIF_D12/PCIE20X1_2_WAKEN_M0/HDMI_TX0_SDA_M2/I2C5_SDA_M0/UART4_RX_M1/PWM8_M2/SPI3_CLK_M3/GPIO3_D0 | AG26 | SPI2_MISO_M2/I2C0_SCL_M0/GPIO0_B3 | R24 |
| I2S1_SCLK0_M1/JTAG_TMS_M2/I2C1_SDA_M0/UART2_RX_M0/PCIE30X1_1_WAKEN_M0/GPIO0_B6 | AG27 | SDMMC_DET/GPIO0_A4 | R25 |
| I2S1_SCLK1_M1/PDM0_CLK0_M1/PWM1_M0/I2C2_SDA_M0/SPI0_MOSI_M0/PCIE30X1_0_CLKREQN_M0/GPIO0_C0 | AG28 | VSS_99 | R26 |
| HDMI_TX0_D1P | AH1 | XOUT_24M | R27 |
| HDMI_TX0_D1N | AH2 | XIN_24M | R28 |
| AVSS_22 | AH3 | DDR_CH0_DQ4_A | T2 |
| HDMI/eDP_TX1_REXT | AH4 | VSS_100 | T3 |
| HDMI_TX1_SBDP/EDP_TX1_AUXP | AH5 | VSS_101 | T5 |
| USB20_HOST1_REXT | AH6 | VSS_102 | T7 |
| USB20_HOST0_DM | AH8 | VSS_103 | T8 |
| USB20_OTG1_REXT | AH9 | PMUIO1_1V8 | T21 |
| TYPEC0_USB20_OTG0_REXT | AH11 | REFCLK_OUT/GPIO0_A0 | T27 |
| TYPEC0_DP0_REXT | AH12 | DDR_CH0_DQS0N_A | U1 |
| SARADC_IN1 | AH14 | DDR_CH0_DQS0P_A | U2 |
| SARADC_IN3 | AH15 | VSS_104 | U3 |
| SARADC_IN2 | AH17 | DDR_CH0_LP4/4X_CKE0_A | U4 |
| CIF_CLKOUT/BT1120_D10/I2S1_SDO3_M0/PCIE30X4_CLKREQN_M1/DP0_HPDIN_M0/SPDIF0_TX_M1/UART9_TX_M1/PWM11_IR_M1/GPIO4_B4 | AH18 | DDR_CH0_A3_A | U5 |
| BT1120_D14/PCIE20X1_2_WAKEN_M1/HDMI_TX0_SDA_M0/I2C8_SCL_M3/SPI3_CS0_M1/GPIO4_C0 | AH20 | VSS_105 | U6 |
| BT1120_D15/SPDIF1_TX_M2/PCIE20X1_2_PERSTN_M1/HDMI_TX0_CEC_M0/I2C8_SDA_M3/PWM6_M1/SPI3_CS1_M1/GPIO4_C1 | AH21 | DDR_CH0_A1_A | U7 |
| VSS_150 | AH22 | VSS_106 | U8 |
| GMAC0_TXEN/I2S2_LRCK_M0/I2C2_SDA_M1/UART1_RTSN_M0/SPI1_CLK_M0/GPIO2_C0 | AH23 | PMUIO2_1V8 | U21 |
| GMAC0_RXD0/I2C2_SCL_M1/UART1_CTSN_M0/SPI1_MISO_M0/GPIO2_C1 | AH24 | VSS_107 | U22 |
| CIF_D14/I2C7_SCL_M2/UART9_RTSN_M2/SPI0_MOSI_M3/GPIO3_D2 | AH25 | I2S1_SDO1_M1/I2C0_SDA_M2/UART1_RX_M2/SPI3_MOSI_M2/HDMI_TX1_CEC_M1/GPIO0_D2 | U23 |
| GMAC1_TXD1/I2S2_MCLK_M1/UART2_CTSN/GPIO3_B4 | AH26 | I2S1_SDI3_M1/PDM0_SDI1_M1/I2C6_SCL_M0/UART1_CTSN_M2/PWM7_IR_M0/SPI3_MISO_M2/PCIE30X4_PERSTN_M0/GPIO0_D0 | U24 |
| PMIC_SLEEP_3/GPIO0_C1 | AH27 | PMIC_SLEEP_5/GPIO0_C3 | U25 |
| HDMI_TX0_D2P | AJ1 | SPI2_CS0_M2/I2C1_SDA_M1/PWM5_M0/UART0_TX_M1/GPIO0_B1 | U26 |
| HDMI_TX0_D2N | AJ2 | SPI2_CS1_M2/I2C1_SCL_M1/UART0_RX_M1/GPIO0_B0 | U27 |
| AVSS_23 | AJ3 | SPI2_CLK_M2/SDMMC_PWREN/PMU_DEBUG/GPIO0_A5 | U28 |
| AVSS_24 | AJ4 | DDR_CH0_DQ0_A | V2 |
| AVSS_25 | AJ5 | DDR_CH0_DM0_A | V3 |
| AVSS_26 | AJ6 | VSS_108 | V4 |
| AVSS_27 | AJ7 | DDR_CH0_LP4/4X_CS1_A | V5 |
| AVSS_28 | AJ8 | DDR_CH0_LP4/4X_CS0_A | V6 |
| AVSS_29 | AJ9 | DDR_CH0_RESET_A | V7 |
| AVSS_30 | AJ10 | VSS_109 | V8 |
| AVSS_31 | AJ11 | VSS_110 | V21 |
| AVSS_32 | AJ12 | EMMCIO_1V8 | V22 |
| AVSS_33 | AJ14 | GMAC1_TXD2/SDIO_D0_M1/I2S3_MCLK/FSPI_D0_M2/I2C6_SDA_M4/PWM10_M0/SPI4_MISO_M1/GPIO3_A0 | V23 |
| SARADC_IN0_BOOT | AJ15 | I2S1_SDI1_M1/NPU_AVS/UART0_RTSN/PWM5_M1/SPI0_CLK_M0/PCIE30X4_CLKREQN_M0/SATA_CP_POD/GPIO0_C6 | V24 |
| VSS_151 | AJ17 | PMIC_SLEEP6/PDM0_SDI3_M1/GPIO0_D6 | V25 |
| BT1120_D13/PCIE20X1_2_CLKREQN_M1/HDMI_TX0_SCL_M0/I2C5_SDA_M1/SPI3_CLK_M1/GPIO4_B7 | AJ18 | I2S1_SDI0_M1/GPU_AVS/UART0_TX_M0/I2C4_SCL_M2/DP1_HPDIN_M1/PWM4_M0/PCIE30X1_0_PERSTN_M0/GPIO0_C5 | V26 |
| CIF_D6/BT1120_D6/I2S1_SDI1_M0/I2C5_SCL_M2/UART3_RX_M2/SPI2_CLK_M1/GPIO4_A6 | AJ19 | CLK32K_IN/CLK32K_OUT0/GPIO0_B2 | V27 |
| CIF_D2/BT1120_D2/I2S1_LRCK_M0/PCIE30X1_1_PERSTN_M1/SPI0_CLK_M1/GPIO4_A2 | AJ20 | DDR_CH0_DQ7_A | W1 |
| CIF_D1/BT1120_D1/I2S1_SCLK_M0/PCIE30X1_1_WAKEN_M1/UART9_CTSN_M1/SPI0_MOSI_M1/GPIO4_A1 | AJ21 | DDR_CH0_DQ6_A | W2 |
| GMAC0_RXD3/SDIO_D1_M0/UART6_TX_M0/GPIO2_A7 | AJ22 | VSS_111 | W3 |
| GMAC0_RXD1/I2C6_SDA_M2/UART9_TX_M0/SPI1_MOSI_M0/GPIO2_C2 | AJ23 | VSS_112 | W5 |
| CIF_D11/PCIE20X1_2_CLKREQN_M0/HDMI_TX0_SCL_M2/I2C5_SCL_M0/SPI3_MOSI_M3/GPIO3_C7 | AJ24 | DDR_CH0_ZQ_A | W8 |
| GMAC1_PPSCLK/UART7_RX_M1/SPI1_CLK_M1/GPIO3_C1 | AJ25 | VSS_113 | W21 |
| GMAC1_PTP_REF_CLK/HDMI_TX1_HPD_M1/I2C3_SCL_M1/SPI1_MOSI_M1/GPIO3_B7 | AJ26 | I2S1_SDO3_M1/CPU_BIG1_AVS/I2C1_SDA_M2/HDMI_TX0_SCL_M1/SPI3_CS1_M2/SATA_MP_SWITCH/GPIO0_D5 | W26 |
| GMAC1_RXD2/SDIO_D2_M1/I2S3_LRCK/AUDDSM_LP/FSPI_D2_M2/UART8_TX_M1/SPI4_CLK_M1/GPIO3_A2 | AJ27 | PMIC_SLEEP2/GPIO0_A3 | W27 |
| GMAC1_TXD3/SDIO_D1_M1/I2S3_SCLK/AUDDSM_LN/FSPI_D1_M2/I2C6_SCL_M4/PWM11_IR_M0/SPI4_MOSI_M1/GPIO3_A1 | AJ28 | NPOR | W28 |
| HDMI_TX1_D3N/EDP_TX1_D3N | AK1 | DDR_CH0_DQ14_A | Y1 |
| HDMI_TX1_D3P/EDP_TX1_D3P | AK2 | DDR_CH0_DQ15_A | Y2 |
| HDMI_TX1_D0P/EDP_TX1_D0P | AK3 | VSS_114 | Y3 |
| HDMI_TX1_D1P/EDP_TX1_D1P | AK4 | DDR_CH0_A2_A | Y4 |
| HDMI_TX1_D2P/EDP_TX1_D2P | AK5 | DDR_CH0_A0_A | Y5 |
| USB20_HOST1_DM | AK6 | VSS_115 | Y6 |
| USB20_OTG1_DM | AK7 | VSS_116 | Y7 |
| TYPEC0_USB20_OTG_DM | AK8 | VCCIO2_1V8 | Y8 |
| TYPEC0_SSRX1N/DP0_TX0N | AK9 | VCCIO5 | Y21 |
| TYPEC0_SSTX1P/DP0_TX1P | AK10 | CIF_D8/FSPI_CS0N_M2/PCIE30X4_CLKREQN_M2/HDMI_TX1_CEC_M2/UART5_TX_M1/SPI3_CS0_M3/GPIO3_C4 | Y22 |
| TYPEC0_SBU1/DP0_AUXP | AK11 | GMAC1_MCLKINOUT/I2S2_LRCK_M1/UART3_RX_M1/PWM13_M0/GPIO3_B6 | Y23 |
| TYPEC0_SSRX2N/DP0_TX2N | AK12 | GMAC1_TXD0/I2S2_SDO_M1/UART2_RTSN/GPIO3_B3 | Y24 |
| TYPEC0_SSTX2P/DP0_TX3P | AK13 | ETH1_REFCLKO_25M/I2C4_SCL_M0/GPIO3_A6 | Y25 |
| CIF_D5/BT1120_D5/I2S1_SDI0_M0/PCIE30X1_0_PERSTN_M1/I2C3_SDA_M2/UART3_TX_M2/SPI2_MOSI_M1/GPIO4_A5 | AK14 | PMIC_SLEEP_4/GPIO0_C2 | Y26 |
| CIF_D4/BT1120_D4/PCIE30X1_0_WAKEN_M1/I2C3_SCL_M2/UART0_RX_M2/SPI2_MISO_M1/GPIO4_A4 | AK15 | I2S1_SDO0_M1/CPU_BIG0_AVS/I2C0_SCL_M2/UART0_CTSN/UART1_TX_M2/SPI0_CS0_M0/HDMI_TX0_CEC_M1/GPIO0_D1 | Y27 |
| CIF_D3/BT1120_D3/PCIE30X1_0_CLKREQN_M1/UART0_TX_M2/GPIO4_A3 | AK16 | DDR_CH0_VDDQ_0 | 1E1 |
| CIF_D7/BT1120_D7/I2S1_SDI2_M0/I2C5_SDA_M2/SPI2_CS0_M1/GPIO4_A7 | AK17 | DDR_CH01_PLL_AVDD1V8 | 1E2 |
| GMAC0_RXDV_CRS/PWM2_M2/GPIO4_C2 | AK18 | VSS_175 | 1E3 |
| GMAC0_MCLKINOUT/I2S2_SDO_M0/I2C7_SCL_M1/PWM4_M1/GPIO4_C3 | AK19 | DDR_CH1_VDD_5 | 1E4 |
| GMAC0_TXD1/I2S2_SCLK_M0/I2C5_SDA_M4/UART1_TX_M0/GPIO2_B7 | AK20 | VDD_LOGIC_0 | 1E5 |
| PCIE30X4_BUTTON_RSTN/DP1_HPDIN_M0/MCU_JTAG_TMS_M1/UART9_TX_M2/PWM11_IR_M3/SPI0_CS1_M3/GPIO3_D5 | AK21 | VSS_176 | 1E6 |
| CIF_D13/PCIE20X1_2_PERSTN_M0/UART4_TX_M1/PWM9_M2/SPI0_MISO_M3/GPIO3_D1 | AK22 | VDD_CPU_BIG_3 | 1E7 |
| CIF_D9/FSPI_CS1N_M2/PCIE30X4_WAKEN_M2/HDMI_TX1_SDA_M1/UART5_RX_M1/SPI3_CS1_M3/GPIO3_C5 | AK23 | VDD_CPU_BIG_4 | 1E8 |
| CIF_D10/PCIE30X4_PERSTN_M2/HDMI_TX1_SCL_M1/SPI3_MISO_M3/GPIO3_C6 | AK24 | VDD_CPU_BIG_5 | 1E9 |
| GMAC1_PPSTRIG/I2C3_SDA_M1/UART7_TX_M1/SPI1_MISO_M1/GPIO3_C0 | AK25 | VDD_CPU_BIG_6 | 1E10 |
| GMAC1_RXD1/PWM9_M0/GPIO3_B0 | AK26 | PLL_AVDD1V8 | 1E11 |
| GMAC1_RXCLK/SDIO_CLK_M1/FSPI_CLK_M2/I2C4_SDA_M0/UART8_CTSN_M1/GPIO3_A5 | AK27 | VSS_153 | 1A1 |
| GMAC1_TXCLK/SDIO_CMD_M1/I2S3_SDI/AUDDSM_RP/UART8_RTSN_M1/SPI4_CS1_M1/GPIO3_A4 | AK28 | VSS_154 | 1A2 |
| AVSS_34 | AL1 | VSS_155 | 1A3 |
| HDMI_TX1_D0N/EDP_TX1_D0N | AL2 | VSS_156 | 1A4 |
| HDMI_TX1_D1N/EDP_TX1_D1N | AL3 | VSS_157 | 1A5 |
| HDMI_TX1_D2N/EDP_TX1_D2N | AL4 | VSS_158 | 1A6 |
| AVSS_35 | AL5 | VSS_159 | 1A7 |
| USB20_HOST1_DP | AL6 | VSS_160 | 1A8 |
| USB20_OTG1_DP | AL7 | VSS_161 | 1A9 |
| TYPEC0_USB20_OTG_DP | AL8 | VSS_162 | 1A10 |
| TYPEC0_SSRX1P/DP0_TX0P | AL9 | VSS_163 | 1A11 |
| TYPEC0_SSTX1N/DP0_TX1N | AL10 | VSS_164 | 1B1 |
| TYPEC0_SBU2/DP0_AUXN | AL11 | DDR_CH1_VDDQ_0 | 1B2 |
| TYPEC0_SSRX2P/DP0_TX2P | AL12 | DDR_CH1_VDDQ_1 | 1B3 |
| TYPEC0_SSTX2N/DP0_TX3N | AL13 | DDR_CH1_VDDQ_2 | 1B4 |
| CIF_D0/BT1120_D0/I2S1_MCLK_M0/PCIE30X1_1_CLKREQN_M1/UART9_RTSN_M1/SPI0_MISO_M1/GPIO4_A0 | AL14 | DDR_CH1_VDDQ_3 | 1B5 |
| GMAC0_TXD0/I2S2_MCLK_M0/I2C5_SCL_M4/UART1_RX_M0/GPIO2_B6 | AL15 | DDR_CH1_VDDQ_4 | 1B6 |
| GMAC0_MDIO/UART9_CTSN_M0/PWM6_M2/GPIO4_C5 | AL16 | DDR_CH01_PLL_AVSS_2 | 1B7 |
| GMAC0_MDC/I2C7_SDA_M1/UART9_RTSN_M0/PWM5_M2/GPIO4_C4 | AL18 | VSS_165 | 1B8 |
| HDMI_TX0_HPD_M1/MCU_JTAG_TCK_M1/UART9_RX_M2/SPI0_CS0_M3/GPIO3_D4 | AL20 | VCCIO4 | 1B9 |
| GMAC1_MDIO/I2C8_SDA_M4/UART7_CTSN_M1/PWM15_IR_M0/SPI1_CS1_M1/GPIO3_C3 | AL21 | VCCIO4_1V8 | 1B10 |
| GMAC1_TXEN/I2S2_SCLK_M1/UART3_TX_M1/PWM12_M0/GPIO3_B5 | AL23 | VCCIO1_1V8 | 1B11 |
| GMAC1_RXDV_CRS/UART2_TX_M2/PWM2_M1/GPIO3_B1 | AL25 | VSS_166 | 1C1 |
| GMAC1_RXD0/PWM8_M0/GPIO3_A7 | AL26 | DDR_CH01_PLL_DVDD | 1C2 |
| GMAC1_TXER/I2S2_SDI_M1/UART2_RX_M2/PWM3_IR_M1/GPIO3_B2 | AL27 | DDR_CH1_VDD_0 | 1C3 |
| VSS_152 | AL28 | DDR_CH1_VDD_1 | 1C4 |
| DDR_CH0_DM0_B | B1 | DDR_CH1_VDD_2 | 1C5 |
| DDR_CH1_DQ11_C | B2 | DDR_CH1_VDD_3 | 1C6 |
| DDR_CH1_DQ9_C | B3 | DDR_CH1_VDDQ_CK | 1C7 |
| DDR_CH1_DQ15_C | B4 | VSS_167 | 1C8 |
| DDR_CH1_DQ13_C | B5 | VSS_168 | 1C9 |
| DDR_CH1_DQ7_C | B6 | VSS_169 | 1C10 |
| DDR_CH1_DQ6_C | B7 | VSS_170 | 1C11 |
| DDR_CH1_DQ4_C | B8 | DDR_CH0_VDDQ_CK | 1D1 |
| DDR_CH1_DQ3_C | B9 | DDR_CH01_PLL_AVSS_1 | 1D2 |
| DDR_CH1_CK_C | B10 | VSS_171 | 1D3 |
| VSS_4 | B11 | DDR_CH1_VDD_4 | 1D4 |
| DDR_CH1_CK_D | B12 | VSS_172 | 1D5 |
| DDR_CH1_A3_D | B13 | VSS_173 | 1D6 |
| DDR_CH1_A4_D | B14 | VSS_174 | 1D7 |
| DDR_CH1_DQ3_D | B15 | VDD_CPU_BIG_0 | 1D8 |
| DDR_CH1_DQ1_D | B16 | VDD_CPU_BIG_1 | 1D9 |
| DDR_CH1_DQ7_D | B17 | VDD_CPU_BIG_2 | 1D10 |
| DDR_CH1_DQ13_D | B18 | PCIE20_SATA30_USB30_2_AVDD_1V8 | 1D11 |
| DDR_CH1_DQ15_D | B19 | DDR_CH0_VDDQ_1 | 1F1 |
| DDR_CH1_DQ9_D | B20 | DDR_CH0_VDD_0 | 1F2 |
| DDR_CH1_DQ11_D | B21 | DDR_CH0_VDD_1 | 1F3 |
| VSS_5 | B22 | VSS_177 | 1F4 |
| HDMI_TX1_SCL_M2/SPI2_MISO_M0/GPIO1_A4 | B23 | VDD_LOGIC_1 | 1F5 |
| PDM1_CLK0_M1/PCIE30X1_0_PERSTN_M2/UART7_RX_M2/SPI0_CS0_M2/GPIO1_B4 | B24 | VSS_178 | 1F6 |
| SPDIF1_TX_M0/SATA2_ACT_LED_M1/I2C5_SDA_M3/UART1_RX_M1/PWM13_M2/GPIO1_B7 | B25 | VDD_CPU_BIG_7 | 1F7 |
| HDMI_TX1_HPD_M0/SPI2_CLK_M0/GPIO1_A6 | B26 | VDD_CPU_BIG_8 | 1F8 |
| PDM1_SDI3_M1/PCIE30X4_PERSTN_M3/UART4_RX_M2/SPI0_MOSI_M2/GPIO1_B2 | B27 | VDD_CPU_BIG_9 | 1F9 |
| PDM1_SDI2_M1/PCIE30X4_WAKEN_M3/SPI0_MISO_M2/GPIO1_B1 | B28 | VDD_CPU_BIG_10 | 1F10 |
| DDR_CH0_DQ5_B | C1 | PLL_AVSS | 1F11 |
| DDR_CH0_DQ6_B | C2 | DDR_CH0_VDDQ_2 | 1G1 |
| VSS_6 | C3 | DDR_CH0_VDD_2 | 1G2 |
| VSS_7 | C4 | DDR_CH0_VDD_3 | 1G3 |
| VSS_8 | C5 | VSS_179 | 1G4 |
| VSS_9 | C6 | VDD_LOGIC_2 | 1G5 |
| VSS_10 | C7 | VSS_180 | 1G6 |
| VSS_11 | C8 | VSS_181 | 1G7 |
| DDR_CH1_DQ1_C | C9 | VSS_182 | 1G8 |
| DDR_CH1_CKB_C | C10 | VSS_183 | 1G9 |
| VSS_12 | C11 | VSS_184 | 1G10 |
| DDR_CH1_CKB_D | C12 | PLL_DVDD0V75 | 1G11 |
| DDR_CH1_A5_D | C13 | DDR_CH0_VDDQ_3 | 1H1 |
| VSS_13 | C14 | DDR_CH0_VDD_4 | 1H2 |
| VSS_14 | C15 | VSS_185 | 1H3 |
| VSS_15 | C17 | VSS_186 | 1H4 |
| VSS_16 | C18 | VDD_LOGIC_3 | 1H5 |
| VSS_17 | C20 | VSS_187 | 1H6 |
| DDR_CH1_DM1_D | C21 | VSS_188 | 1H7 |
| PCIE30X1_0_CLKREQN_M2/UART7_TX_M2/SPI0_CS1_M2/GPIO1_B5 | C22 | VDD_CPU_LIT_0 | 1H8 |
| PDM1_SDI1_M1/PCIE30X4_CLKREQN_M3/SPI2_CS1_M0/GPIO1_B0 | C23 | VDD_CPU_LIT_1 | 1H9 |
| PCIE30X1_1_CLKREQN_M2/DP0_HPDIN_M2/I2C2_SDA_M4/UART6_RX_M1/SPI4_MISO_M2/GPIO1_A0 | C24 | VSS_189 | 1H10 |
| HDMI_TX0_HPD_M0/SPI2_MOSI_M0/GPIO1_A5 | C25 | VSS_190 | 1H11 |
| HDMI_TX1_SDA_M2/I2C4_SCL_M3/UART6_CTSN_M1/PWM1_M2/SPI4_CS0_M2/GPIO1_A3 | C26 | DDR_CH0_VDDQ_4 | 1J1 |
| I2S0_SDO0/I2C4_SCL_M4/UART4_CTSN/GPIO1_C7 | C27 | DDR_CH0_VDD_5 | 1J2 |
| PDM0_CLK0_M0/I2C4_SDA_M4/PWM15_IR_M2/GPIO1_C6 | C28 | VSS_191 | 1J3 |
| DDR_CH0_DQ11_B | D1 | VDD_LOGIC_4 | 1J4 |
| DDR_CH0_DQ4_B | D2 | VDD_LOGIC_5 | 1J5 |
| VSS_18 | D3 | VSS_192 | 1J6 |
| DDR_CH1_DM1_C | D5 | VDD_CPU_LIT_2 | 1J7 |
| DDR_CH1_DQS1N_C | D6 | VDD_CPU_LIT_3 | 1J8 |
| DDR_CH1_DQS0N_C | D8 | VDD_CPU_LIT_4 | 1J9 |
| VSS_19 | D9 | VDD_CPU_LIT_5 | 1J10 |
| DDR_CH1_LP4/4X_CS1_C | D11 | VSS_193 | 1J11 |
| VSS_20 | D12 | VSS_194 | 1K1 |
| DDR_CH1_LP4/4X_CKE0_C | D14 | VSS_195 | 1K2 |
| VSS_21 | D15 | VSS_196 | 1K3 |
| DDR_CH1_A0_D | D17 | VDD_LOGIC_6 | 1K4 |
| VSS_22 | D18 | VDD_LOGIC_7 | 1K5 |
| DDR_CH1_DQS0N_D | D20 | VDD_LOGIC_8 | 1K6 |
| DDR_CH1_DQS1N_D | D21 | VSS_197 | 1K7 |
| RFU0 | D22 | VSS_198 | 1K8 |
| PCIE30X1_1_WAKEN_M2/DP1_HPDIN_M2/SATA1_ACT_LED_M1/I2C2_SCL_M4/UART6_TX_M1/SPI4_MOSI_M2/GPIO1_A1 | D23 | VSS_199 | 1K9 |
| I2S0_LRCK/UART4_RTSN/GPIO1_C5 | D24 | VSS_200 | 1K10 |
| I2C3_SDA_M0/UART3_RX_M0/SPI4_MISO_M0/GPIO1_C0 | D25 | VSS_201 | 1K11 |
| I2S0_SCLK/I2C6_SCL_M1/UART3_CTSN/PWM7_IR_M2/SPI4_CS0_M0/GPIO1_C3 | D26 | VCCIO2 | 1L1 |
| VSS_23 | D27 | VSS_202 | 1L2 |
| DDR_CH0_DQ9_B | E1 | VSS_203 | 1L3 |
| DDR_CH0_DQ10_B | E2 | VSS_204 | 1L4 |
| VSS_24 | E3 | VSS_205 | 1L5 |
| DDR_CH0_DM1_B | E4 | VDD_LOGIC_9 | 1L6 |
| DDR_CH1_DQS1P_C | E6 | VSS_206 | 1L7 |
| VSS_25 | E7 | VSS_207 | 1L8 |
| DDR_CH1_DQS0P_C | E8 | VDD_NPU_0 | 1L9 |
| DDR_CH1_A3_C | E9 | VDD_NPU_1 | 1L10 |
| VSS_26 | E10 | VSS_208 | 1L11 |
| DDR_CH1_LP4/4X_CS0_C | E11 | OTP_VDDOTP_0V75 | 1M1 |
| DDR_CH1_A1_C | E12 | VSS_209 | 1M2 |
| VSS_27 | E13 | VDD_GPU_0 | 1M3 |
| DDR_CH1_LP4/4X_CKE1_C | E14 | VDD_GPU_1 | 1M4 |
| DDR_CH1_LP4/4X_CKE0_D | E15 | VDD_GPU_2 | 1M5 |
| VSS_28 | E16 | VSS_210 | 1M6 |
| DDR_CH1_LP4/4X_CS1_D | E17 | VSS_211 | 1M7 |
| DDR_CH1_DQ5_D | E18 | VSS_212 | 1M8 |
| VSS_29 | E19 | VDD_NPU_2 | 1M9 |
| DDR_CH1_DQS0P_D | E20 | VDD_NPU_3 | 1M10 |
| DDR_CH1_DQS1P_D | E21 | VSS_213 | 1M11 |
| RFU2 | E22 | VSS_214 | 1N1 |
| I2S0_SDI0/GPIO1_D4 | E23 | VSS_215 | 1N2 |
| I2C3_SCL_M0/UART3_TX_M0/SPI4_MOSI_M0/GPIO1_C1 | E24 | VSS_216 | 1N3 |
| I2S0_MCLK/I2C6_SDA_M1/UART3_RTSN/PWM3_IR_M2/SPI4_CLK_M0/GPIO1_C2 | E25 | VDD_GPU_3 | 1N4 |
| VSS_30 | E26 | VDD_GPU_4 | 1N5 |
| PCIE30_PORT0_TX1N | E27 | VDD_GPU_5 | 1N6 |
| PCIE30_PORT0_TX1P | E28 | VSS_217 | 1N7 |
| DDR_CH0_DQ15_B | F1 | VSS_218 | 1N8 |
| DDR_CH0_DQ8_B | F2 | VDD_NPU_4 | 1N9 |
| VSS_31 | F3 | VDD_NPU_5 | 1N10 |
| VSS_32 | F4 | VSS_219 | 1N11 |
| DDR_CH0_DQS1P_B | F5 | HDMI_TX0_AVDD_0V75 | 1P1 |
| VSS_33 | F7 | AVSS_1 | 1P2 |
| VSS_34 | F8 | VSS_220 | 1P3 |
| DDR_CH1_A4_C | F9 | VDD_GPU_6 | 1P4 |
| VSS_35 | F11 | VDD_GPU_7 | 1P5 |
| DDR_CH1_A0_C | F12 | VDD_GPU_8 | 1P6 |
| VSS_36 | F14 | VSS_221 | 1P7 |
| DDR_CH1_LP4/4X_CKE1_D | F15 | VSS_222 | 1P8 |
| VSS_37 | F17 | VSS_223 | 1P9 |
| DDR_CH1_DQ4_D | F18 | VSS_224 | 1P10 |
| VSS_38 | F20 | VSS_225 | 1P11 |

## 3. Caractéristiques électriques {#3-electrical-specifications}

### 3.1 Évaluations absolues {#31-absolute-ratings}

Le dépassement des cotes maximales/minimales absolues peut endommager définitivement la puce; une exposition prolongée à des conditions maximales absolues peut réduire la fiabilité. Ces limites ne sont pas recommandées.

| Paramètres | Groupe d'énergie connexe | Min. | Max. | Unité |
| --- | --- | --- | --- | --- |
| Tension d'alimentation pour processeur | VDD_CPU_BIG VDD_CPU_LIT | -0.3 | 1.1 | V |
| Tension d'alimentation pour mémoire CPU | VDD_CPU_BIG VDD_CPU_LIT | -0.3 | 1.1 | V |
| Tension d'alimentation pour GPU | VDD_GPU | -0.3 | 1.1 | V |
| Tension d'alimentation pour mémoire GPU | VDD_GPU | -0.3 | 1.1 | V |
| Tension d'alimentation pour NPU | VDD_NPU | -0.3 | 1.1 | V |
| Tension d'alimentation pour mémoire NPU | VDD_NPU | -0.3 | 1.1 | V |
| Tension d'alimentation pour la logique de cœur, VCODEC et VCODEC Mémoire | VDD_LOGIC | -0.3 | 0.95 | V |
| Tension d'alimentation 0.75V | PMU_0V75 PLL_DVDD0V75 USB20_DVDD_0V75 HDMI_TX0_VDD_0V75 HDMI_TX0_AVDD_0V75 HDMI/eDP_TX1_VDD_0V75 HDMI/eDP_TX1_AVDD_0V75 PCIE30_PORT0_AVDD0V75 OTP_VDDOTP_0V75 | -0.3 | 0.95 | V |
| Tension d'alimentation 0.85V | DDR_CH0_VDD DDR_CH1_VDD DDR_CH01_PLL_DVDD TYPEC0_DP0_VDD_0V85 TYPEC0_DP0_VDDA_0V85 PCIE20_SATA30_0_AVDD_0V85 PCIE20_SATA30_1_AVDD_0V85 PCIE20_SATA30_USB30_2_AVDD_0V85 | -0.3 | 1.00 | V |
| Tension d'alimentation 1.8V | DDR_CH01_PLL_AVDD1V8 PLL_AVDD1V8 USB20_AVDD_1V8 TYPEC0_DP0_VDDH_1V8 HDMI_TX0_VDD_CMN_1V8 HDMI_TX0_VDD_IO_1V8 HDMI/eDP_TX1_VDD_CMN_1V8 HDMI/eDP_TX1_VDD_IO_1V8 PCIE20_SATA30_0_AVDD_1V8 PCIE20_SATA30_1_AVDD_1V8 PCIE20_SATA30_USB30_2_AVDD_1V8 PCIE30_PORT0_AVDD1V8 SARADC_AVDD_1V8 OSC_1V8 | -0.5 | 1.98 | V |
| Tension d'alimentation 3.3V | USB20_AVDD_3V3 | -0.5 | 3.63 | V |
| 1.8V seulement tension d'alimentation GPIO | PMUIO1_1V8 EMMCIO_1V8 VCCIO1_1V8 VCCIO3_1V8 | -0.5 | 1.98 | V |
| Tension d'alimentation 1.8V/3.3V GPIO | PMUIO2 VCCIO2 VCCIO4 VCCIO5 VCCIO6 | -0.5 | 3.63 | V |
| Tension d'alimentation pour DDR IO (LPDDR4/4X 0.6V) | DDR_CH0_VDDQ DDR_CH0_VDDQ_CK DDR_CH1_VDDQ DDR_CH1_VDDQ_CK | -0.3 | 0.7 | V |
| Tension d'alimentation pour DDR IO (LPDDR4/4X 1.1V) | DDR_CH01_VDDQ_CKE | -0.3 | 1.25 | V |
| Température de stockage | Tstg | -40 | 125 | ℃ |
| Température de conjonction maximale | Tj | NA | 125 | ℃ |

### 3.2 Conditions d ' exploitation recommandées {#32-recommended-operating-conditions}

| Paramètres | Symbole | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- |
| Tension pour CPU BigCore 0/1 et Mémoire | VDD_CPU_BIG | 0.75 | 0.75 | 0.95 | V |
| Tension pour CPU LitCore, DSU et leur Mémoire | VDD_CPU_LIT | 0.75 | 0.75 | 0.95 | V |
| Tension pour GPU et mémoire | VDD_GPU | 0.75 | 0.75 | 0.85 | V |
| Tension pour NPU et mémoire | VDD_NPU | 0.75 | 0.75 | 0.85 | V |
| Tension pour la mémoire logique, VCODEC et VCODEC | VDD_LOGIC | 0.675 | 0.75 | 0.825 | V |
| Tension pour PMU | PMU_0V75 | 0.675 | 0.75 | 0.825 | V |
| Puissance numérique GPIO (1.8V seulement) | PMUIO1_1V8, VCCIO1_1V8, VCCIO3_1V8 | 1.65 | 1.8 | 1.95 | V |
| Puissance numérique GPIO (3.3V/1.8V) | PMUIO2, VCCIO2, VCCIO4, VCCIO5, VCCIO6 | 2.7 1.65 | 3.3 1.8 | 3.6 1.95 | V |
| Puissance de l'IO eMMC (1.8V) | EMMCIO_1V8 | 1.65 | 1.8 | 1.95 | V |
| DDR CH0 Puissance logique (0.85V) | DDR_CH0_VDD, DDR_CH1_VDD, | 0.675 | 0.85 | 0.935 | V |
| Puissance de DDR CH01_PLL(0.85V) | DDR_CH01_PLL_DVDD | 0.675 | 0.85 | 0.8925 | V |
| Puissance de DDR CH01_PLL(1.8V) | DDR_CH01_PLL_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| Puissance de la VDDQ LPDDR4 IO | DDR_CH0_VDDQ, DDR_CH0_VDDQ_CK, DDR_CH1_VDDQ, DDR_CH1_VDDQ_CK | 0.57 | 0.6 | 0.63 | V |
| LPDDR4 Retenue IO VDDQ Puissance | DDR_CH01_VDDQ_CKE | 1.045 | 1.1 | 1.155 | V |
| PLL Puissance analogique (0.75V) | PLL_DVDD0V75 | 0.675 | 0.75 | 0.8925 | V |
| PLL Puissance analogique (1.8V) | PLL_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| Puissance analogique USB 2.0 (0.75V) | USB20_DVDD_0V75 | 0.6975 | 0.75 | 0.825 | V |
| Puissance analogique USB 2.0 (1.8V) | USB20_AVDD_1V8 | 1.674 | 1.8 | 1.98 | V |
| Puissance analogique USB 2.0 (3.3V) | USB20_AVDD_3V3 | 3.069 | 3.3 | 3.63 | V |
| Puissance analogique USB & DP (0.85V) | TYPEC0_DP0_VDD_0V85, TYPEC0_DP0_VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| Puissance analogique USB & DP (1.8V) | TYPEC0_DP0_VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |
| Puissance analogique de PHY PIPE Combo(0.85V) | PCIE20_SATA30_0_AVDD_0V85, PCIE20_SATA30_1_AVDD_0V85, PCIE20_SATA30_USB30_2_AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| Puissance analogique de PHY PIPE Combo(1.8V) | PCIE20_SATA30_0_AVDD_1V8, PCIE20_SATA30_1_AVDD_1V8, PCIE20_SATA30_USB30_2_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| PCIe30 Puissance analogique (0.75V) | PCIE30_PORT0_AVDD0V75 | 0.7125 | 0.75 | 0.8925 | V |
| PCIe30 Puissance analogique (1.8V) | PCIE30_PORT0_AVDD1V8 | 1.71 | 1.8 | 1.89 | V |
| Alimentation numérique HDMI/eDP TX (0.75V) | HDMI_TX0_VDD_0V75, HDMI/eDP_TX1_VDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP Puissance analogique TX (0.75V) | HDMI_TX0_AVDD_0V75, HDMI/eDP_TX1_AVDD_0V75 | 0.675 | 0.75 | 0.85 | V |
| HDMI/eDP Puissance analogique TX (1.8V) | HDMI_TX0_VDD_CMN_1V8, HDMI/eDP_TX1_VDD_CMN_1V8 | 1.62 | 1.8 | 1.98 | V |
| HDMI/eDP Puissance analogique TX (1.8V) | HDMI_TX0_VDD_IO_1V8, HDMI/eDP_TX1_VDD_IO_1V8 | 1.62 | 1.8 | 1.98 | V |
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

VDDO et DVDD indiquent tous deux les fournitures d'OI. Les positions actuelles de retrait sont maintenues. Les valeurs GPIO à double tension énumèrent d'abord le mode 3.3V, puis 1.8V.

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
| Capacitateur de couplage AC(SATA) | CAC_COUPLING | 6 | NA | 12 | nF |
| Temps de montée de la production pour 20 à 80 % | Tr | 25 | NA | NA | ps |
| Temps de chute de la production de 20 à 80 % | Tf | 25 | NA | NA | ps |
| Limite du court-circuit de l'émetteur | ITX_SHORT | NA | NA | 20 | mA |
| Ecart différentiel de sortie | TSKEW_DIFF | -15 | NA | 15 | ps |
| Récepteur |  |  |  |  |  |
| Échangage de tension d'entrée | VRXDPP_C | 250 | NA | 1200 | mVpp |
| L'impédance différentielle d'entrée | RRXD_C | 80 | 100 | 120 | Ohm |
| Correspondance de résistance à une entrée unique | RRXD_C_MS | NA | NA | 5 | % |

### 3.7 DDAR {#37-saradc}

| Paramètres | Symbole | État d'essai | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Résolution |  |  | NA | 12 | NA | Peu |
| Plage d'entrée Anglog | AIN |  | AVSS18 | NA | AVDD18 | V |
| Non-Linéarité différentielle | DNL | PD = Fs faibles = 1MS/s FCLK = 20MHz FSOC = 1MHz FAIN = 10kHz vague de rampe | NA | ±1.0 | ±3.0 | LSB |
| Non-Linéarité intégrale | INL | PD = Fs faibles = 1MS/s FCLK = 20MHz FSOC = 1MHz FAIN = 10kHz vague de rampe | NA | ±2.0 | ±6.0 | LSB |
| Erreur de tension de la partie supérieure de la commande offset | EOT | PD = Fs faibles = 1MS/s FCLK = 20MHz FSOC = 1MHz FAIN = 10kHz vague de rampe | NA | ±10 | ±20 | LSB |
| Erreur de tension de la partie inférieure de la tension de rupture | EOB | PD = Fs faibles = 1MS/s FCLK = 20MHz FSOC = 1MHz FAIN = 10kHz vague de rampe | NA | ±10 | ±20 | LSB |

### 3.8 TSADC {#38-tsadc}

| Paramètres | Symbole | État d'essai | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Précision de -40°C à 125°C | TJACC | Temps: -40 ~ 125°C Alimentation: 1.62V ~ 1.98V | NA | ±3 | ±5 | ℃ |
| Plage de température de détection | TRANGE |  | -40 | NA | 125 | ℃ |
| Résolution | TLSB |  | NA | 1 | NA | ℃ |

## 4. Gestion thermique {#4-thermal-management}

Pour la fiabilité et l'opérabilité, la température maximale absolue de jonction doit rester inférieure à 125°C. Les valeurs ci-dessous sont des références de simulation; les essais physiques ont priorité. PCB de référence: JEDEC 2S2P, 114.3mm x 76.2mm x 1.6mm, 25°C ambiante.

| Paramètre | Symbole | Typique | Unité |
| --- | --- | --- | --- |
| Résistance thermique de la jonction à l'ambient | 𝜽 𝑱𝑨 | 15.6 | (℃/𝑾) |
| Résistance thermique de la jonction à la rupture | 𝜽 𝑱𝑩 | 4.6 | (℃/𝑾) |
| Résistance thermique de la jonction au cas par cas | 𝜽 𝑱𝑪 | 0.03 | (℃/𝑾) |

## Titres de base {#source-qualifications}

Le texte VOP conserve les conditions de synchronisation MIPI bicanal/DSC bien que cette variante ne contienne aucune interface d'affichage MIPI; il s'agit d'une incohérence de source, et non de la preuve d'un port MIPI accessible. La liste des caractéristiques indique la taille de la bille 0.3mm, tandis que le dessin donne 0.310mm nominal. La source utilise FCCSP766L dans les fonctionnalités et ED-FCCSP 17x19 766L pour commander. Le tableau absolu énumère la température maximale de jonction 125°C; le texte thermique indique sous 125°C. Aucun chapitre de la carte de registre n'est fourni.

## Références officielles {#official-references}

- [ArmSoM](https://docs.armsom.org/)
- [Rockchip](https://www.rock-chips.com/)

{% endraw %}
