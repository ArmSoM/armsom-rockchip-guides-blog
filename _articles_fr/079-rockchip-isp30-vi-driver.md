---
title: 'Rockchip ISP30 VI Driver V1.1.5: Capteurs, VICAP et débogage de caméra'
description: Référence complète V1.1.5 couvrant les pipelines multicaméra RK3588, les pilotes CIS et les lentilles, le stockage RAW, la remise à zéro VICAP, les diagnostics d'exposition et les cinq appendices.
translation_key: 079-rockchip-isp30-vi-driver
slug: 079-rockchip-isp30-vi-driver
lang: fr
date: '2026-10-19'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- Rockchip
- ISP30
- VI
- VICAP
- Appareil photo
- Linux
keywords: ArmSoM Rockchip ISP30 VI RK3588 VICAP pilote de caméra
excerpt: Référence complète V1.1.5 couvrant les pipelines multicaméra RK3588, les pilotes CIS et les lentilles, le stockage RAW, la remise à zéro VICAP, les diagnostics d'exposition et les cinq appendices.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip ISP30 VI Driver V1.1.5: Capteurs, VICAP et débogage de caméra

## Applicabilité d’ArmSoM et portée de la source {#armsom-applicability-and-source-scope}

Il s'agit d'une référence de plateforme Rockchip, pas d'un rapport de test matériel ArmSoM. La source est **Rockchip_Driver_Guide_VI_EN_v1.1.5.pdf**, V1.1.5, 230 pages PDF (la dernière page est vide). Aucun PDF chinois n'a été fourni. Chinois et russe traduisent cette source anglaise en entier et utilisent ses chiffres anglais originaux. Toutes les mesures, commandes et journaux sont des exemples sources; aucune validation matérielle spécifique à la carte n'a été effectuée.

Le tableau des produits sources et la matrice d'applicabilité ci-dessous diffèrent en termes de portée. Le corps discute également de RK3588/RK3588S et RV1106. ArmSoM Sige7 est officiellement documenté comme une carte RK3588 avec l'utilisation de la caméra, mais cela ne vérifie pas la compatibilité avec le SDK, les pilotes du noyau ou les API de cette source. Avant l'adaptation, vérifiez le tableau exact et SoC, le fournisseur SDK/BSP et le noyau (4.19 ou 5.10 selon les spécifications), capteur, routage de voie, puissance, horloge, DTS, topologie ISP/VICAP et versions IQ/AIQ.

Cette édition V1.1.5 est distincte de l'article V1.0.7 existant. Le chapitre 8 de la CEI et le chapitre 10 de la CEI sont conservés, y compris leurs différences. Les incohérences de source telles que les limites différentes de RK356x, les orthographes des noeuds, les descriptions de réinitialisation et les formules d'exposition sont enregistrées plutôt que corrigées silencieusement. Les exemples d'optimisation de la mémoire/IOMMU/horloge nécessitent une validation spécifique à la cible.

[Notes de rédaction](/docs/rockchip-isp30-vi-driver/EDITORIAL-NOTES.md) · [Précédente V1.0.7 référence](/fr/articles/074-rockchip-vi-driver/) · [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7) · [Configuration officielle de la famille Sige](https://docs.armsom.org/sige-family-started)

### Portée technique originale (PDF page 2) {#original-technical-scope-pdf-page-2}

| Puce | Noyau |
| --- | --- |
| RV1126/RV1109 | Linux 4.19 |

| Puce | Système logiciel | Assistance |
| --- | --- | --- |
| RV1126 | Kernel Linux-4.19 / Kernel-5.10 | Y |
| RV1109 | Kernel Linux-4.19 / Kernel-5.10 | Y |
| RK3566 | Kernel Linux-5.10 | Y |
| RK3568 | Kernel Linux-5.10 | Y |
| RK3562 | Kernel Linux-5.10 | Y |

## 1. VI différence de la puce {#1-vi-difference-of-the-chip}

<!-- Source: English PDF p8, table unit 1 -->

| SOC | VI. La propriété intellectuelle | VI Interface | Bayer CIS résolution max | Caractéristique |
| --- | --- | --- | --- | --- |
| RV1109 | ISP20 (FSI + ISPP): 1 VICAP Complète: 1 VICAP Lite: 1 | DPHIE MIPI: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 3072x2048 | Jusqu'à 3 cadres HDR |
| RK3566 | ISP21 Lite: 1 VICAP Complet: 1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4096x2304 | Pas de RPD |
| RK3568 | ISP21:1 VICAP Complète: 1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4096x2304 | Jusqu'à 2 cadres HDR |
| RV1126 | ISP20 (FSI + ISPP): 1 VICAP Complète: 1 VICAP Lite: 1 | DPHIE MIPI: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4416x3312 | Jusqu'à 3 cadres HDR |
| RK3588 | VICAP:1 ISP30:2 FEC:2 | DPHIE MIPI: 4 x 2Lanes ou 2 x 4Lanes 2.5Gbps/Lane DCPHY MIPI: 2 x 4Lanes dphy ou 2 x 3Lanes cphy 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4672x3504 PSI unique 8192x6144 synthèse due PSI | Jusqu'à 3 cadres HDR |

<!-- Source: English PDF p9, table unit 2 -->

| SOC | VI. La propriété intellectuelle | VI Interface | Bayer CIS résolution max | Caractéristique |
| --- | --- | --- | --- | --- |
| RK3588S | VICAP:1 ISP30:2 FEC:2 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DCPHY MIPI: 2 x 4Lanes dphy ou 2 x 3Lanes cphy 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4672x3504 PSI unique 8192x6144 synthèse due PSI | Jusqu'à 3 cadres HDR |
| RV1106 | VICAP:1 ISP32:1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 3072x1728 | Jusqu'à 2 cadres HDR |
| RK3562 | VICAP:1 ISP32_LITE:1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4224x3136 | Jusqu'à 2 cadres HDR |

## 2. Description du catalogue du pilote de logiciel de caméra {#2-camera-software-driver-catalog-description}

Noyau Linux-4.19

<p style="white-space:pre-wrap">archi / bras / démarrage / dts fichier de configuration DTS</p>

<p style="white-space:pre-wrap">- les pilotes/les techniciens/les puces de roche</p>

<p style="white-space:pre-wrap">-- phy-rockchip-mipi-rx.c pilote mipi dphy</p>

<p style="white-space:pre-wrap">|-- phy-rockchip-csi2-dphy-common.h</p>

<p style="white-space:pre-wrap">|-- phy-rockchip-csi2-dphy-hw.c</p>

<p style="white-space:pre-wrap">|-- phy-rockchip-csi2-dphy.c</p>

<p style="white-space:pre-wrap">-- pilotes/médias</p>

<p style="white-space:pre-wrap">Plateforme/puce/cif</p>

<p style="white-space:pre-wrap">Plateforme/puce/puce/insp</p>

<p style="white-space:pre-wrap">, y compris sonde, enregistrement asynchrone, horloge, pipeline, iommu et support/v4l2</p>

<p style="white-space:pre-wrap">-- capture Y compris la configuration mp/sp/rawwr et vb2, le traitement d'interruption de cadre</p>

<p style="white-space:pre-wrap">-- dmarx Y compris la configuration du rawrd et vb2, le traitement des interruptions de cadre</p>

<p style="white-space:pre-wrap">Paramètres liés à isp_params 3A</p>

<p style="white-space:pre-wrap">-- isp_stats 3A statistiques connexes</p>

<p style="white-space:pre-wrap">Statistiques de luminosité des données de Mipi isp_mipi_luma</p>

<p style="white-space:pre-wrap">, les opérations de lecture et d'écriture liées au registre</p>

<p style="white-space:pre-wrap">, rkisp isp subdev et enregistrement des entités</p>

<p style="white-space:pre-wrap">Configuration de csi csi subdev et mipi</p>

<p style="white-space:pre-wrap">-- pont pont subdev, ISP et ISP pont interactif</p>

<p style="white-space:pre-wrap">Plateforme/puce/dispositif</p>

<p style="white-space:pre-wrap">, y compris sonde, enregistrement asynchrone, horloge, pipeline, iommu et support/v4l2</p>

<p style="white-space:pre-wrap">►-- flux Y compris 4 configuration de sortie vidéo et vb2, traitement d'interruption de cadre</p>

<p style="white-space:pre-wrap">, rkispp ispp subdev et enregistrement des entités</p>

<p style="white-space:pre-wrap">-- paramètres TNR/NR/SHP/FEC/ORB paramètre</p>

<p style="white-space:pre-wrap">Statistiques de l'ORB</p>

<p style="white-space:pre-wrap">|-- i2c</p>

<p style="white-space:pre-wrap">-- Pilote de CIS os04a10.c (capteur d'image cmos)</p>

## 3. Lien entre le FSI et le VICAP {#3-link-relationship-between-isp-and-vicap}

Pour les plateformes RV1126/RV1109 et RK356X, VICAP et ISP sont deux IP de traitement d'image indépendantes. Si les images collectées par VICAP sont traitées par ISP, le sous-appareil v412 de l'interface correspondante de VICAP doit être généré au niveau du pilote pour relier au nœud correspondant au ISP. , Pour fournir les paramètres à utiliser pour le pilote ISP. Veuillez consulter le pilote RKISP pour la description du pilote ISP et le pilote RKVICAP pour la description du pilote VICAP. Le diagramme global des blocs des interfaces VICAP spécifiques et le lien ISP est le suivant:

![Topologie de connexion ISP et VICAP — figure originale en anglais, PDF page 10](/docs/rockchip-isp30-vi-driver/assets/en-p10-X243.webp)

* Topologie de connexion ISP et VICAP — figure originale en anglais, PDF page 10*

## 4. Pilote RKISP {#4-rkisp-driver}

### 4.1 Brève description du cadre {#41-brief-description-of-the-framework}

Le pilote RKISP est principalement basé sur le cadre v4l2/media pour mettre en œuvre la configuration matérielle, interrompre le traitement, contrôler la rotation du tampon et contrôler l'alimentation en marche et en arrêt des sous-dispositifs (comme MIPI DPHY et capteur).

Le diagramme de bloc suivant décrit la topologie du pilote RKISP:

![Topologie du pilote RKISP — figure originale en anglais, page PDF 11](/docs/rockchip-isp30-vi-driver/assets/en-p11-X249.jpg)

*RKISP topologie du pilote — figure originale en anglais, page 11*

<!-- Source: English PDF p12, table unit 40 -->

| Nom | Tapez | Descriptif |
| --- | --- | --- |
| rkisp_mainpath | v4l2_vdevcapture | Format: YUV, RAW Bayer; Support: Culture, échelle (non pour brut) |
| rkisp_selfpath | v4l2_vdevcapture | Format: YUV, RGB; Support: Culture, échelle (non pour brut) |
| Les données sont disponibles sur le site Web de l'OMPI. | v4l2_subdev | Blocs d'îlots internes; Support: source/pad de puits. Le format sur le pad d'évier est égal au format d'entrée du capteur, la taille égale à la taille d'entrée du capteur. Le format sur le pad de source doit être égal au format de sortie vdev si le format de sortie est brut, sinon il devrait être YUYV2X8. La taille doit être égale/moins que la taille du pad d'évier. |
| L'annexe I du règlement (CE) no 796/2008 est modifiée comme suit: | v42_vdevcapture | Image brute de provice luma |
| Statistiques | v4l2_vdevcapture | Fournir des informations statistiques couleur d'image. |
| rkisp-input-params | v4l2_vdevoutput | Accepter les paramètres pour AWB, BLC...... Blocs d'amélioration d'image. |
| rkisp_rawrd0_m | v4l2_vdevoutput | Image brute lue de DDR à ISP, généralement pour le cadre intermédiaire HDR |
| rkisp_rawrd1_l | v4l2_vdevoutput | Image brute lue de DDR à ISP, généralement utilisée pour le cadre long HDR |
| rkisp_rawrd2_s | v4l2_vdevoutput | Image brute lue de DDR à ISP, généralement pour le cadre court HDR |
| Le présent règlement entre en vigueur le jour suivant celui de sa publication au Journal officiel de l'Union européenne. | v4l2_subdev | Configuration de MIPI CSI |
| rkisp_rawwr0 | v4l2_vdevcapture | Image brute écrire au DDR à partir du capteur, en utilisant habituellement pour le cadre intermédiaire HDR |
| rkisp_rawwr1 | v4l2_vdevcapture | Image brute écrire sur le capteur DDR, généralement pour le cadre long HDR |
| rkisp_rawwr2 | v4l2_vdevcapture | Image brute écrire au DDR du capteur, généralement pour le cadre court HDR |
| rkisp_rawwr3 | v4l2_vdevcapture | Image brute écrire au DDR à partir du capteur |
| rocaille-mipi-dphy-rx | v4l2_subdev | Configurez MIPI-DPHY. |
| rkisp-bridge-ispp | v4l2_subdev | Le ISP produit une image Yuv vers ISPP |
| rkispp_input_image | v4l2_vdevoutput | Image Yuv lue de DDR vers ISPP |
| Les données sont disponibles sur le site Web de l'OMPI. | v4l2_subdev | Le format et la taille sur le évier sont égaux à la sortie ISP. La taille maximale du support est de 4416x3312, la taille min est de 66x258 |
| rkispp_m_bypass | Capture v4l2_vdev | Résolution complète et format yuv |

<!-- Source: English PDF p13, table unit 41 -->

| Nom | Tapez | Descriptif |
| --- | --- | --- |
| rkispp_scale0 | Capture v4l2_vdev | Résolution complète ou à échelle et format yuv Portée :[1 8] rapport 3264 largeur max pour yuv422 2080 largeur max pour yuv420 seulement pour rv1126 |
| rkispp_scale1 | Capture v4l2_vdev | Résolution complète ou à échelle et format yuv Portée :[2 8] rapport 1280 largeur max seulement pour rv1126 |
| rkispp_scale2 | Capture v4l2_vdev | Résolution complète ou à échelle et format yuv Portée :[2 8] rapport 1280 largeur max seulement pour rv1126 |

### 4.2 Description du mode HDR de la FSI {#42-isp-hdr-mode-description}

RKISP2 prend en charge la réception du capteur MIPI pour produire le mode HDR 3 images ou 2 images, le matériel collecte les données vers DDR via 3 ou 2 dmatx, puis lit le ISP via 3 ou 2 dmarx, et le ISP effectue une synthèse de 3 ou 2 images, la chaîne d'entraînement. La route est la suivante :

![Chemin HDR à trois images — figure originale en anglais, PDF page 13](/docs/rockchip-isp30-vi-driver/assets/en-p13-X256.webp)

*Trois images HDR path — figure originale en anglais, PDF page 13*

![Chemin HDR à deux images — figure originale en anglais, PDF page 13](/docs/rockchip-isp30-vi-driver/assets/en-p13-X257.webp)

* chemin HDR à deux images — figure originale en anglais, page 13*

Le sous-développeur CSI obtient les informations de sortie du pilote de capteur dans plusieurs formats de pad via get_fmt, qui correspond au pad source du CSI.

Veuillez vous référer à la configuration spécifique du pilote du capteur MIPI Étapes de migration du pilote

<!-- Source: English PDF p14, table unit 48 -->

| Nom | Nom | Descriptif |
| --- | --- | --- |
| Les données sont disponibles sur le site web de l'Agence. | Pad de capteur0 | Capteur de capture ISP vc0 (par défaut) sortie large et haut format, le mode linéaire couramment utilisé |
| rkisp_rawwr0 | Pad1 du capteur | Capteur de capture Rawwr0 vcX sortie large et haut format |
| rkisp_rawwr1 | Pad de capteur2 | Capteur de capture Rawwr1 vcX sortie large et haut format |
| rkisp_rawwr2 | Pad de capteur3 | Capteur de capture Rawwr2 vcX sortie large et haut format |
| rkisp_rawwr3 | Pad capteur4 | Capteur de capture Rawwr3 vcX sortie large et haut format |

## 5. Pilote RKVICAP {#5-rkvicap-driver}

### 5.1 Description du cadre {#51-frame-description}

Le pilote RKVICAP est principalement basé sur le framework v4l2/media pour implémenter la configuration matérielle, le traitement des interruptions, contrôler la rotation du tampon et contrôler la mise sous tension et hors tension des sous-périphériques (tels que le mipi dphy et le capteur).

Pour RV1126/RV1109, VICAP dispose de deux cœurs IP, dont l'un s'appelle VICAP FULL et l'autre VICAP LITE. VICAP FULL a trois interfaces : dvp/mipi/lvds, dvp peut fonctionner avec l'interface mipi ou lvds en même temps, mais mipi et lvds ne peuvent pas fonctionner en même temps, VICAP LITE n'a qu'une interface lvds, qui peut fonctionner avec l'interface VICAP FULL en même temps ; VICAP FULL dvp L'interface correspond à un nœud rkvicap_dvp, l'interface VICAP FULL mipi/lvds correspond à un nœud rkvicap_mipi_lvds, et le VICAP LITE correspond à un nœud rkvicap_lite_mipi_lvds. Chaque nœud peut être collecté indépendamment.

Pour la puce RK356X, VICAP n'a qu'un seul cœur et dispose de deux interfaces, dvp et mipi. L'interface dvp correspond à un nœud rkvicap_dvp, et l'interface mipi correspond à un nœud rkvicap_mipi_lvds (le même nom que le VICAP FULL du RV1126/RV1109), et chaque nœud peut être collecté indépendamment.

Afin de synchroniser les données collectées par VICAP avec le pilote du FAI, il est nécessaire de lier le nœud logique sditf généré par le pilote VICAP au périphérique de nœud virtuel généré par le FAI. L'interface DVP correspond au nœud rkvicap_dvp_sditf, l'interface mipi/lvds de VICAP FULL correspond au nœud rkvicap_mipi_lvds_sditf, et le VICAP LITE correspond à rkvicap_lite_sditf.

Veuillez vous référer à la méthode de lien dts spécifique de chaque interface d'enregistrement de périphérique CIS (DTS)

La figure suivante décrit la topologie du périphérique piloté par RKVICAP :

![Topologie de l'interface VICAP — figure originale en anglais, PDF page 15](/docs/rockchip-isp30-vi-driver/assets/en-p15-X267.webp)

*Topologie de l'interface VICAP — figure originale en anglais, PDF page 15*

## 6. Structure RK3588 VI {#6-rk3588-vi-structure}

## 7. Bloc matériel {#7-hardware-block}

![Blocs matériels RK3588 VI — figure originale en anglais, PDF page 16](/docs/rockchip-isp30-vi-driver/assets/en-p16-X270.webp)

* RK3588 VI blocs matériels — figure originale en anglais, PDF page 16*

### 7.1 Soutien multicapteurs {#71-multi-sensor-support}

Un seul ISP matériel supporte jusqu'à quatre multiplexes, et les résolutions prises en charge pour le multiplexage ISP sont les suivantes:

Multiplexage à 2 voies : La résolution maximale est de 3840x2160, et DTS correspond à la configuration des périphériques 2 voies rkisp_vir.

Multiplexage à 3 ou 4 voies : La résolution maximale est de 2560x1536, et DTS correspond à la configuration des périphériques 3 ou 4 voies rkisp_vir.

Le matériel supporte l'acquisition de 7 capteurs : 6MIPI + 1DVP, et le chemin logiciel multi-capteurs est le suivant :

![Chemins multicapteurs RK3588 — figure originale en anglais, PDF page 16](/docs/rockchip-isp30-vi-driver/assets/en-p16-X271.webp)

*Sillons multicapteurs RK3588 — figure originale en anglais, page 16*

Description du diagramme de blocs:

1\. Le RK3588 prend en charge deux DCPHYs avec des noms de nœuds de csi2_dcphy0/csi2_dcphy1. Chaque matériel dcphy supporte RX/TX en même temps, et RX est utilisé pour les entrées de caméra. Supportez le multiplexage de protocole DPHY/CPHY; Il convient de noter que TX/RX du même matériel dcphy ne peut utiliser DPHY qu'en même temps ou CPHY en même temps. D'autres paramètres DCPHY peuvent être trouvés dans la feuille de données RK3588. 2. RK3588 prend en charge 2 matériel DPY, ici nous l'appelons dphy0_hw/dphy1_hw, les deux matériels DPHY peuvent fonctionner en mode Full Mode et Split Mode 1. dphy0_hw 1. Mode complet: Le nom de noeud est csi2_dphy0, et jusqu'à 4 voies sont prises en charge. 2. Mode Split : 2 PHYs, qui sont csi2_dphy1 (en utilisant la voie 0/1) et csi2_dphy2 (en utilisant la LANDE 2/3), chaque PHY supporte jusqu'à 2 voies. 3. Lorsque dphy0_hw utilise le mode complet, le lien doit être configuré selon le lien csi2_dphy1, mais le nom du noeud csi2_dphy1 doit être modifié en csi2_dphy0, et le logiciel se distingue par le numéro de séquence de PHY pour distinguer le mode utilisé par PHY. 2. dphy1_hw 1. Mode complet : Le nom du nœud utilise csi2_dphy3 et supporte jusqu'à 4 voies. 2. Mode Split : 2 PHYs, qui sont csi2_dphy4 (en utilisant la voie 0/1) et csi2_dphy5 (en utilisant la LANDE 2/3), chaque PHY supporte jusqu'à 2 voies. 3. Lorsque dphy1_hw utilise le mode complet, le lien doit être configuré en fonction du lien csi2_dphy4, mais le nom de noeud csi2_dphy4 doit être modifié en csi2_dphy3, et le logiciel doit distinguer le mode utilisé par le numéro de séquence PHY. 3. Pour utiliser le nœud MIPI PHY ci-dessus, vous devez configurer le noeud physique correspondant. (csi2_dcphy0_hw/csi2_dcphy1_hw/csi2_dphy0_hw/csi2_dphy1_hw) 4. Chaque module MIPI PHY nécessite un module CSI2 pour analyser le protocole MIPI, et les noms de nœuds sont mipi0_csi2~mipi5_csi2. 5. Toutes les données de la caméra dans RK3588 doivent être liés à l'ISP via ViCap. RK3588 ne prend en charge qu'un seul matériel VICAP, ce VICAP prend en charge l'entrée simultanée de 6 PHY MIPI et d'une donnée DVP, de sorte que nous divisons VICAP en 7 nœuds tels que rkcif_mipi_lvds~rkcif_mipi_lvds5, rkcif_dvp, etc., et la relation de liaison de chaque noeud doit être configurée en stricte conformité avec le numéro de série du diagramme de blocs. 6. La relation de lien entre chaque nœud VICAP et l'ISP indique la relation de lien en correspondant à la XXX_sditf virtuelle. 7. Le RK3588 prend en charge 2 matériels ISP, chaque périphérique ISP peut virtualiser plusieurs nœuds virtuels, et le logiciel lit chaque image donnée par le DDR à son tour dans le ISP pour le traitement. Pour les scénarios multicaméra, il est recommandé de distribuer le flux de données uniformément entre les deux ISP. 8. Modes de passage et de ré-retour : 1. Pass-through : signifie que les données sont collectées par VICAP, envoyées directement au ISP pour le traitement, et ne sont pas stockées dans le DDR. Il convient de noter que lorsque HDR passe, seuls les cadres courts sont des cadres vrais passants, de longs cadres doivent exister DDR, et le ISP lit à partir du DDR. 2. Relire : Cela signifie que les données sont recueillies au DDR par VICAP, et après que l'application obtient les données, elle pousse l'adresse tampon vers le ISP, et le ISP obtient les données d'image du DDR. 3. Lorsque vous configurez à nouveau DTS, si un seul nœud virtuel est configuré, le mode passthrough est utilisé par défaut pour un matériel ISP, et le mode readback est utilisé par défaut si plusieurs nœuds virtuels sont configurés.

### 7.2 La synthèse du double ISP prend en charge la résolution 8K {#72-dual-isp-synthesis-supports-8k-resolution}

VICAP recueille les données du capteur 8K, envoie ensuite les images de gauche et de droite à deux FSI pour traitement, puis les produit au DDR, le processus est le suivant:

![Synthèse du double ISP 8K — figure originale en anglais, page 18](/docs/rockchip-isp30-vi-driver/assets/en-p18-X281.webp)

* Synthèse du PSI 8K — figure originale en anglais, page 18*

Lorsque la résolution est supérieure à 16M (4672x3504), deux FSI doivent être utilisés en même temps pour traiter une image, et seule une caméra unique est prise en charge.

1\. A partir du fichier rk3588s.dtsi, vous pouvez trouver les trois définitions de rkisp0, rkisp1 et rkisp_unite, lorsque la résolution à traiter est supérieure à 16M, vous devez fermer les nœuds rkisp0 et rkisp1, et activer le rkisp_unite, tout en modifiant le noeud iommu correspondant.

2\. L'utilisation de nœuds rkisp_unite peut également virtualiser plusieurs nœuds, à ce moment-là, quelle que soit la résolution, la même image est recadrée en deux images, gauche et droite, envoyé 2 FAI pour traitement, puis synthétisé en sortie.

3\. Référence de configuration DTS 待链接

### 7.3 Support de capteur MIPI à 8 mailles {#73-8-mesh-mipi-sensor-support}

Le matériel RK3588 supporte jusqu'à 6 capteurs mipi, qui peuvent être développés par l'épissage RK1608, le RK1608 prend en charge 4 entrées MIPI (1, 2, 4lane), deux sorties MIPI (1, 2, 4lane), via l'épissage RK1608 3 + 5 MIPI original peut atteindre 8 entrées MIPI, la connexion matérielle est la suivante:

![Connexion à huit capteurs MIPI RK1608 — figure originale en anglais, PDF page 18](/docs/rockchip-isp30-vi-driver/assets/en-p18-X282.png)

* Connexion à huit capteurs MIPI RK1608 — figure originale en anglais, PDF page 18*

Logiciel, vous devez activer le pilote RK1608 dans le fichier defconfig du noyau:

```text
  CONFIG_VIDEO_ROCKCHIP_PREISP=y
  CONFIG_VIDEO_PREISP_DUMMY_SENSOR=y
```

Sur le lien dts, RK1608 absorbe le nœud dphy RK1608 et l'entre en tant que capteur virtuel preisp_dmy. RK1608 dphy, comme des capteurs ordinaires, est connecté à RK3588 dcphy pour former un RK1608-&gt;dcphy-&gt;csi-&gt;cif lvds link. Le capteur est physiquement accroché dans le RK1608 est directement accroché dans les rkcif_mipi_lvdsx_sditf, rkcif_mipi_lvdsx_sditf_vir1, rkcif_mipi_lvdsx_sditf_vir2 et rkcif_mipi_lvdsx_sditf_vir3 port0 dans les dts comme l'entrée du périphérique SDITF.

La sortie de SDITF est compatible avec le chemin d'origine et est le nœud correspondant du ISP. Le lien DTS est indiqué comme suit:

![Topologie du lien DTS RK1608 — figure originale en anglais, PDF page 19](/docs/rockchip-isp30-vi-driver/assets/en-p19-X288.png)

*Toologie du lien DTS RK1608 — figure originale en anglais, PDF page 19*

La configuration dts de RK1608 est principalement sur le nœud périphérique rk1608-dpy, qui comprend principalement les canaux d'entrée et de sortie et la résolution, comme suit:

```text
  #define LINK_FREQ               700000000
      mipidphy0: mipidphy0 {
      compatible =  "rockchip,rk1608-dphy";
          status = "okay";
          //rockchip,grf = <&grf>;
          id = <0>;  //RK1608 internal ID (0-2, spliced sequentially by ID)
          cam_nums = <1>;
          in_mipi = <1>;         //Input MIPI channel of the first sensor (0-3)
          out_mipi = <0>;        //Output MIPI channel (0-1)
          link-freqs = /bits/ 64 <LINK_FREQ>; //MIPI rate
          sensor_i2c_bus = <5>;     //The 8-mesh pattern is invalid
          sensor_i2c_addr = <0x1a>; //The 8-mesh pattern is invalid
          sensor-name = "IMX464";
          rockchip,camera-module-index = <9>; //Same as ordinary sensor
          rockchip,camera-module-facing = "back";
          rockchip,camera-module-name = "TongJu";
          rockchip,camera-module-lens-name = "CHT842-MD";
          /* virtual-sensor mode */
          virtual-sub-sensor-config-0 {  //Configuration information for the second
  sensor
              id = <1>;  //RK1608 internal ID (0-2, spliced by ID)
              in_mipi = <2>;
              out_mipi = <1>;
          };
          virtual-sub-sensor-config-1 { //Configuration information for the third
  sensor
              id = <2>;  //RK1608 internal ID (0-2, spliced by ID)
              in_mipi = <3>;
              out_mipi = <1>;
          };
          /* multi-sensor mode end */
          format-config-0 {
              data_type = <0x2b>;
              mipi_lane = <2>;     //The number of lanes connected to the sensor
              mipi_lane_out = <4>; //The number of lanes output by RK1608
              field = <1>;      //The following is the same as the normal sensor
  configuration
              colorspace = <8>;
              code = <MEDIA_BUS_FMT_SRGGB10_1X10>;
              width = <2712>;  //Sensor output resolution
              height= <1538>;
              hactive = <2712>; //RK1608 output resolution, the same width, height
  is n*sensor
              vactive = <4614>;
              htotal = <3616>; //After increasing the width and height of blank,
  30% of the blank is generally required
              vtotal = <4710>;
              inch0-info = <2712 1538 0x2b 0x2b 1>; //Sensor output resolution
              outch0-info = <2712 4614 0x2b 0x2b 1>; //RK1608 output resolution
              hcrop = <2560>; //Single resolution after cropping
              vcrop = <1520>;
          };
          ...
```

La référence de configuration DTS du capteur est la suivante:

```text
  &rkcif_mipi_lvds_sditf {
      #address-cells = <1>;
      #size-cells = <0>;
      status = "okay";
      rockchip,combine-index = <0>; //Order in RK1608 stitching diagram
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_lvds_sditf_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&imx464_out7>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_lvds_sditf: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&isp0_vir0>;
              };
          };
      };
  };
```

## 8. pilote de la SIC (capteur d'image CMOS) {#8-cis-cmos-image-sensor-driver}

### 8.1 Enregistrement des dispositifs du SIC (STM) {#81-cis-device-registration-dts}

#### 8.1.1 Interface MIPI {#811-mipi-interface}

Pour les plateformes RV1126 et RV1106, il existe deux systèmes de données physiques MIPI CSI2, distincts et complets, correspondant aux csi_dphy0 et csi_dphy1 sur le DTS (voir RV1126.DTSI), avec les caractéristiques suivantes:

Les voies de données peuvent être de 4 voies;

Vitesse maximale 2.5Gbps/lane;

Pour la plateforme RK356X, il n'y a qu'un seul dphy physique standard mipi csi2 qui peut fonctionner en deux modes : mode complet et mode fractionné, divisé en trois dphys logiques csi2_dphy0/csi2_dphy1/csi2_dphy2 (voir rk3568.dtsi), avec les caractéristiques suivantes:

** Mode complet**

Utiliser uniquement csi2_dphy0, csi2_dphy0 et csi2_dphy1/csi2_dphy2 mutuellement exclusifs, non en même temps;

Voies de données jusqu'à 4 voies;

Vitesse maximale 2.5Gbps/lane;

** Mode de répartition**

Utiliser uniquement csi2_dphy1 et csi2_dphy2, mutuellement exclusifs avec csi2_dphy0, pas en même temps;

csi2_dphy1 et csi2_dphy2 peuvent être utilisés en même temps ;

Les voies de données maximales de csi2_dphy1 et csi2_dphy2 sont de 2 voies;

csi2_dphy1 lane0/lane1 correspondant à la DPY physique;

csi2_dphy2 Lane2/LANE3 correspondant à la DPY physique;

Tarif maximum 2.5Gbps/voie

Pour les cas d'utilisation spécifiques des SRD, voir les exemples suivants.

##### 8.1.1.1 Lien du FSI {#8111-link-isp}

###### 8.1.1.1.1 RV1126/RV1106 {#81111-rv1126rv1106}

Voici un exemple de RV1126 ISP et OS04A10.

**Relation de liens: capteur-&gt;csi_dphy-&gt;isp-&gt;ispp**

arch/arm/boot/dts/rv1126-evb-v10.dtsi

** Essentiels de configuration**

Les voies de données doivent indiquer le nombre précis de voies utilisées, sinon elles ne peuvent être reconnues comme des types de mipis;

```text
  cam_ircut0: cam_ircut {
      status = "okay";
      compatible = "rockchip,ircut";
      ircut-open-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;
      ircut-close-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
      rockchip,camera-module-index = <1>;
      rockchip,camera-module-facing = "front";
  };
  os04a10: os04a10@36 {
      compatible = "ovti,os04a10";// It needs to match the matching string in the
  driver
      reg = <0x36>;// sensor I2C device address, 7 bits
      clocks = <&cru CLK_MIPICSI_OUT>;// Sensor clickin configuration
      clock-names = "xvclk";
      power-domains = <&power RV1126_PD_VI>;
      pinctrl-names = "rockchip,camera_default";
      pinctrl-0 = <&mipi_csi_clk0>;// PINCTL settings
      //power supply
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // Power pin assignment and active level
      pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
      // Module number, which should not be repeated
      rockchip,camera-module-index = <1>;
      // Module orientation, with "back" and "front"
      rockchip,camera-module-facing = "front";
      // Module name
      rockchip,camera-module-name = "CMK-OT1607-FV1";
      // Lens name
      rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
      //IR CUT equipment
      ir-cut = <&cam_ircut0>;
      port {
          ucam_out0: endpoint {
              // The port name on the mipi dphy side
              remote-endpoint = <&mipi_in_ucam0>;
              // MIPI lanes number, 1 lane is <1>,
              4lane is <1 2 3 4 >
              data-lanes = <1 2 3 4>;
          };
      };
   };
  &csi_dphy0 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name on the sensor side
                  remote-endpoint = <&ucam_out0>;
                  // MIPI lanes number, 1 lane is <1>, 4lane is
  <1 2 3 4 >,data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // The port name on the ISP side
                  remote-endpoint = <&isp_in>;
              };
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  // The port name on the mipi dphy side
                  remote-endpoint = <&csidphy0_out>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_out: endpoint@1 {
                  reg = <1>;
                  // ISP port name, ISP output to ISP
                  remote-endpoint = <&ispp0_in>;
              };
          };
      };
  };
  &rkispp {
      status = "okay";
  };
  &rkispp_vir0 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          Ispp0_in: endpoint@0 {
              reg = <0>;
              // ISP port name, ISPP input
              remote-endpoint = <&isp0_out>;
          };
      };
  };
```

###### 8.1.1.1.2 RK356X {#81112-rk356x}

Voici un exemple de RK3566 ISP et GC8034 4LANE:

**Relation de liaison: éléments essentiels de la configuration du capteur-&gt;csi2_dphy0-&gt;isp**

Les données-lanes doivent être configurées

Nécessite que le nœud csi2_dphy_hw soit activé

```text
   /* full mode: lane0-3 */
      gc8034: gc8034@37 {
          // It needs to match the matching string in the driver
          compatible = "galaxycore,gc8034";
          status = "okay";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // Sensor mclk source configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //The sensor dependent power domain is enabled
          power-domains = <&power RK3568_PD_VI>;
          //Sensor McLk pinctl settings
          pinctrl-names = "default";
          pinctrl-0 = <&cif_clk>;
          // Reset pin assignment and active level
          reset-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio4 RK_PB2 GPIO_ACTIVE_LOW>;
          // Module number, which should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "back";
          // Module name
          rockchip,camera-module-name = "RK-CMK-8M-2-v1";
          // Lens name
          rockchip,camera-module-lens-name = "CK8401";
          port {
              gc8034_out: endpoint {
                  // The port name of the CSI2 dphy end
                  remote-endpoint = <&dphy0_in>;
                  // CSI2 dphy lane number, 1lane is <1>,
                  4lane is <1 2 3 4>, data-lanes = <1 2 3 4>;
              };
          };
      };
      &csi2_dphy_hw {
         status = "okay";
      };
      &csi2_dphy0 {
          //csi2_dphy0 is not used at the same time as
          csi2_dphy1/csi2_dphy2, mutually exclusive
          status = "okay";
          /*
           * dphy0 only used for full mode,
           * full mode and split mode are mutually exclusive
           */
          ports {
              #address-cells = <1>;
              #size-cells = <0>;
              port@0 {
                  reg = <0>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  dphy0_in: endpoint@1 {
                      reg = <1>;
                      // The port name on the sensor side
                      remote-endpoint = <&gc8034_out>;
                      // CSI2 dphy lanes, 1 lane is <1 >, 4 lanes is <1 2 3 4 >,
  which needs to be consistent with the sensor side
                          data-lanes = <1 2 3 4>;
                  };
              };
              port@1 {
                  reg = <1>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  dphy0_out: endpoint@1 {
                      reg = <1>;
                      // The port name on the ISP side
                      remote-endpoint = <&isp0_in>;
                  };
              };
          };
      };
  &rkisp {
      status = "okay";
  };
  &rkisp_mmu {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp0_in: endpoint@0 {
              reg = <0>;
              // The port name of the CSI2 dphy side
              remote-endpoint = <&dphy0_out>;
          };
      };
  };
```

##### 8.1.1.2 Lien VICAP {#8112-link-vicap}

###### 8.1.1.2.1 RV1126/RV1109 {#81121-rv1126rv1109}

Prenez le MIPI OS04A10 4 voies Lien VICAP comme exemple :

**Relation de lien: sensor-&gt;csi dphy-&gt;mipi csi host-&gt;vicap Points de configuration:**

Les voies de données doivent indiquer le nombre précis de voies utilisées, sinon elles ne peuvent être reconnues comme des types MIPI;

dphy doit être lié au nœud de l'hôte CSI.

```text
  os04a10: os04a10@36 {
          // It needs to match the matching string in the driver
          compatible = "ovti,os04a10";
          // sensor I2C device address, 7 bits
          reg = <0x36>;
          // Sensor mclk source configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //The sensor dependent power domain is enabled
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //Sensor McLk pinctl settings
          pinctrl-names = "rockchip,camera_default";
          pinctrl-0 = <&mipicsi_clk0>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
          // Module number, which should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "front";
          // Module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // Lens name
          rockchip,camera-module-lens-name = "M12-40IRC-4MP-F16";
          // Ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // The port name of the CSI2 dphy end
                  remote-endpoint = <&mipi_in_ucam0>;
                  // CSI2 dphy lanes number, 1lane is <1>, 4lane is <1 2 3 4 >
                  data-lanes = <1 2 3 4>;
              };
          };
      };
  &csi_dphy0 {
      //csi2_dphy0 is not used at the same time as csi2_dphy1/csi2_dphy2, mutually exclusive
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name on the sensor side
                  remote-endpoint = <&ucam_out0>;
                  // CSI2 dphy lanes, 1 lane is <1 >, 4 lanes is <1 2 3 4 >, which
  needs to be consistent with the sensor side
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // The port name of the CSI2 host
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  // The port name of the CSI2 host
                  remote-endpoint = <&csidphy0_out>;
                  // CSI2 host lanes, 1 lane is <1>,
                  4lane is <1 2 3 4 >, which needs to be
                  consistent with the sensor side
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // The port name on the vicap side
                  remote-endpoint = <&cif_mipi_in>;
                  // CSI2 host lanes, 1 lane is <1>,
                  4lane is <1 2 3 4 >, which needs to be
                  consistent with the sensor side
                  data-lanes = <1 2 3 4>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          /* MIPI CSI-2 endpoint */
          cif_mipi_in: endpoint {
              // The port name of the CSI2 host
              remote-endpoint = <&mipi_csi2_output>;
              // The number of lanes on the vicap side,
              1 lane is <1 >, 4lane is < 1 2 3 4 >,
              which needs to be consistent with the sensor side
              data-lanes = <1 2 3 4>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* sditf endpoint */
          mipi_lvds_sditf: endpoint {
              //ISP virtual device port name
              remote-endpoint = <&isp_in>;
              //The number of lanes of MIPI CSI2 dphy,
              consistent with the sensor
              data-lanes = <1 2 3 4>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //The endpoint name of the Vicap SDITF
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

###### 8.1.1.2.2 RK356X {#81122-rk356x}

Prenons l'exemple de lane2/lane3 de GC5025 2lane link rk3566 EVB2 mipi CSI2 dphy:

**Relation de lien: sensor-&gt;csi2 dphy-&gt;mipi CSI host-&gt;vicap Configuration Essentielle**

Les voies de données doivent indiquer le nombre précis de voies utilisées, sinon elles ne peuvent être reconnues comme des types MIPI;

dphy doit être lié au nœud hôte de l'ISC;

Le nœud CSI2 dphy HW doit être activé.

```text
  /* split mode: lane:2/3 */
  gc5025: gc5025@37 {
          status = "okay";
          // It needs to match the matching string in the driver
          compatible = "galaxycore,gc5025";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // Sensor mclk source configuration
          clocks = <&pmucru CLK_WIFI>;
          clock-names = "xvclk";
          //Sensor McLk pinctl settings
          pinctrl-names = "default";
          pinctrl-0 = <&refclk_pins>;
          // Reset pin assignment and active level
          reset-gpios = <&gpio3 RK_PA5 GPIO_ACTIVE_LOW>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_LOW>;
          // The sensor dependent power domain is enabled
          power-domains = <&power RK3568_PD_VI>;
          /*power-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;*/
          // Module number, which should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "front";
          // Module name
          rockchip,camera-module-name = "TongJu";
          // Lens name
          rockchip,camera-module-lens-name = "CHT842-MD";
          port {
              gc5025_out: endpoint {
                  // The port name of the CSI2 dphy end
                  remote-endpoint = <&dphy2_in>;
                  // CSI2 dphy lanes number, 2lanes are <1 2>, 4lanes are <1 2 3 4
  >
                  data-lanes = <1 2>;
              };
          };
  };
   &csi2_dphy_hw {
           status = "okay";
   };
  &csi2_dphy2 {
      //csi2_dphy2 is not used at the same time as csi2_dphy0, mutually exclusive;
  Can be used in parallel with csi2_dphy1
      status = "okay";
      /*
       * dphy2 only used for split mode,
       * can be used  concurrently  with dphy1
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  // The port name on the sensor side
                  remote-endpoint = <&gc5025_out>;
                  // CSI2 dphy lanes, 2lane is <1 2>, 4lane is <1 2 3 4 >, which
  needs to be consistent with the sensor side
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  // The port name of the CSI2 host
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  // The port name on the CSI2 dphy side
                  remote-endpoint = <&dphy2_out>;
                  // CSI2 host lanes, 2 lanes are <1 2>, 4lanes are <1 2 3 4 >,
  which need to be consistent with the sensor side
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // The port name on the vicap side
                  remote-endpoint = <&cif_mipi_in>;
                  // CSI2 host lanes, 1 lane is <1>, 4lane is <1 2 3 4 >, which
  needs to be consistent with the sensor side
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              // The port name of the CSI2 host
              remote-endpoint = <&mipi_csi2_output>;
              // The number of lanes on the vicap side, 2lane is <1 2>, 4lane is <1
  2 3 4 >, which needs to be consistent with the sensor side
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* MIPI CSI-2 endpoint */
          mipi_lvds_sditf: endpoint {
              //ISP virtual device port name
              remote-endpoint = <&isp_in>;
              //The number of lanes of MIPI CSI2 dphy, consistent with the sensor
              data-lanes = <1 2>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //The endpoint name of Vicap Mipi SDITF
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

###### 8.1.1.2.3 RK3588 {#81123-rk3588}

Prenez IMX464 connecté à DPY1 comme exemple

Les voies de données doivent indiquer le nombre précis de voies utilisées, sinon elles ne peuvent être reconnues comme des types de mipis;

dphy doit être lié au nœud CSI Host, csi2_dphy3 correspond au mipi4_csi2 utilisé;

csi2_dphy3 sont des nœuds logiques et doivent compter sur des nœuds physiques csi2_dphy1_hw.

rkcif_mipi_lvds4 est l'un des nœuds logiques du vicap, et le noeud physique rkcif et l'iommu correspondant doivent être configurés.

rkcif_mipi_lvds4_sditf est un nœud virtuel enfant, qui est un noeud virtuel rkcif_mipi_lvds4 qui est utilisé pour lier les FSI.

Le pilote du capteur réalise généralement l'exploitation de trois alimentations d'alimentation AVDD/DVDD/DOVDD, si l'alimentation similaire au RAK809 alloué peut être configurée directement sur le nœud du capteur, si le LDO et d'autres alimentations externes, la broche d'activation est contrôlée par GPIO, vous pouvez faire référence au vcc_mipicsi1 configuré comme un nœud d'alimentation, peut être alimenté en haut et en bas par référence, adapté pour plusieurs appareils utilisant la même alimentation. Il est recommandé que l'alimentation DVD soit fournie séparément lorsque multicaméra, AVDD/DOVDD peut être partagé, et lorsque le DVD est partagé, si l'alimentation est relativement grande, il peut y avoir une pénurie instantanée d'alimentation, et l'alimentation s'effondrera, affectant la qualité de l'image, ou même ne dessine pas.

```text
      / {
          vcc_mipicsi1: vcc-mipicsi1-regulator {
              compatible = "regulator-fixed";
              gpio = <&gpio4 RK_PA6 GPIO_ACTIVE_HIGH>;
              pinctrl-names = "default";
              pinctrl-0 = <&mipicsi1_pwr>;
              regulator-name = "vcc_mipicsi1";
              enable-active-high;
          };
      };
      &csi2_dphy1_hw {
          status = "okay";
      };
      &csi2_dphy3 {
          status = "okay";
          ports {
              #address-cells = <1>;
              #size-cells = <0>;
              port@0 {
                  reg = <0>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  mipi_in_ucam: endpoint@1 {
                      reg = <1>;
                      remote-endpoint = <&imx464_out>;
                      data-lanes = <1 2 3 4>;
                  };
              };
              port@1 {
                  reg = <1>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  csidphy3_out: endpoint@0 {
                      reg = <0>;
                      remote-endpoint = <&mipi4_csi2_input>;
                  };
              };
          };
      };
      &i2c4 {
          status = "okay";
          pinctrl-0 = <&i2c4m3_xfer>;
          imx464: imx464@36 {
              compatible = "sony,imx464";
              status = "okay";
              reg = <0x36>;
              clocks = <&cru CLK_MIPI_CAMARAOUT_M4>;
              clock-names = "xvclk";
              pinctrl-names = "default";
              pinctrl-0 = <&mipim0_camera4_clk>;
              avdd-supply = <&vcc_mipicsi1>;
              reset-gpios = <&gpio1 RK_PD6 GPIO_ACTIVE_HIGH>;
              pwdn-gpios = <&gpio3 RK_PC1 GPIO_ACTIVE_HIGH>;
              rockchip,camera-module-index = <0>;
              rockchip,camera-module-facing = "back";
              rockchip,camera-module-name = "CMK-OT1980-PX1";
              rockchip,camera-module-lens-name = "SHG102";
              port {
                  imx464_out: endpoint {
                      remote-endpoint = <&mipi_in_ucam>;
                      data-lanes = <1 2 3 4>;
                  };
              };
          };
      };
      &mipi4_csi2 {
          status = "okay";
          ports {
              #address-cells = <1>;
              #size-cells = <0>;
              port@0 {
                  reg = <0>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  mipi4_csi2_input: endpoint@1 {
                      reg = <1>;
                      remote-endpoint = <&csidphy3_out>;
                  };
              };
              port@1 {
                  reg = <1>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  mipi4_csi2_output: endpoint@0 {
                      reg = <0>;
                      remote-endpoint = <&cif_mipi_in4>;
                  };
              };
          };
      };
      &pinctrl {
          cam {
              mipicsi1_pwr: mipicsi1-pwr {
                  rockchip,pins =
                      /* camera power en */
                      <4 RK_PA6 RK_FUNC_GPIO &pcfg_pull_none>;
              };
          };
      };
      &rkcif {
          status = "okay";
      };
      &rkcif_mipi_lvds4 {
          status = "okay";
          port {
              cif_mipi_in4: endpoint {
                  remote-endpoint = <&mipi4_csi2_output>;
              };
          };
      };
      &rkcif_mipi_lvds4_sditf {
          status = "okay";
          port {
              mipi4_lvds_sditf: endpoint {
                  remote-endpoint = <&isp0_vir0>;
              };
          };
      };
      &rkcif_mmu {
          status = "okay";
      };
      #if 1
      &rkisp0 {
          status = "okay";
          /* the max input w h and fps of mulit sensor */
          //max-input = <2688 1520 30>;多摄sensor分辨率不一样，需要配置
      };
      &isp0_mmu {
          status = "okay";
      };
      #else //sensor分辨率大于16M(4672x3504)需要2个isp合成处理
      /* dual isp case need width 32 align， height 8 align */
      &rkisp_unite_mmu {
          status = "okay";
      };
      &rkisp_unite {
             status = "okay";
      };
      &rkisp0_vir0 {
             status = "okay";
             rockchip,hw = <&rkisp_unite>;
      };
      #endif
      &rkisp0_vir0 {
          status = "okay";
          port {
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_vir0: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&mipi4_lvds_sditf>;
              };
          };
      };
```

###### 8.1.1.2.4 RV1106 {#81124-rv1106}

La configuration DTS se réfère à arch/arm/boot/dts/rv1106-evb-cam.dtsi

###### 8.1.1.2.5 ***RK3562 {#81125-rk3562}

La configuration DTS se réfère à arch/arm64/boot/dts/rockchip/rk3562-evb1-cam.dtsi

#### 8.1.2 Interface LVDS {#812-lvds-interface}

##### 8.1.2.1 Lien VICAP {#8121-link-vicap}

###### 8.1.2.1.1 RV1126/RV1109 {#81211-rv1126rv1109}

En prenant IMX327 4lane comme exemple, la relation de lien est la suivante :

**Relation de lien: essentiel de la configuration du capteur-&gt;csi dphy-&gt;vicap

dphy n'a pas besoin de relier le nœud Host de l'ISC, sinon il ne recevra pas de données;

Les voies de données doivent indiquer le nombre précis de voies utilisées, sinon les données ne seront pas reçues;

le type de bus doit être configuré comme 3, sinon il ne peut pas être reconnu comme une interface LVDS, ce qui entraîne une défaillance de l'établissement de liaison;

```text
  imx327: imx327@1a {
          // It needs to match the matching string in the driver
          compatible = "sony,imx327";
          // sensor I2C device address, 7 bits
          reg = <0x1a>;
          // Sensor mclk source configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //The sensor dependent power domain is enabled
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //Sensor McLk pinctl settings
          pinctrl-names = "default";
          pinctrl-0 = <&mipicsi_clk0>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
          // Reset pin assignment and active level
          reset-gpios = <&gpio1 RK_PD5 GPIO_ACTIVE_HIGH>;
          // Module number, which should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "front";
          // Module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // Lens name
          rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
          // Ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // The port name of the CSI2 dphy end
                  remote-endpoint = <&mipi_in_ucam0>;
                  //CSI2 dphy lvds number of lanes, 1 lane is <1>, 4lane is <4 >,
  must be specified
                  data-lanes = <4>;
                  //The type of LVDS interface, which must be specified
                  bus-type = <3>;
              };
          };
  };
  &csi_dphy0 {
      //csi2_dphy0 is not used at the same time as csi2_dphy1/csi2_dphy2, mutually exclusive
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name on the sensor side
                  remote-endpoint = <&ucam_out0>;
                  //CSI2 dphy lvds number of lanes, 1 lane is <1>, 4lane is <4 >,
  must be specified
                  data-lanes = <4>;
                  //The type of LVDS interface, which must be specified
                  bus-type = <3>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // The port name of the vicap lite side
                  remote-endpoint = <&cif_lite_lvds_in>;
                  // CSI2 dphy lvds number of lanes, 1 lane is <1>, 4lane is <4 >,
  must be specified
                  data-lanes = <4>;
                  // The type of LVDS interface, which must be specified
                  bus-type = <3>;
              };
          };
      };
  };
  &rkcif_lite_mipi_lvds {
      status = "okay";
      port {
          /* lvds endpoint */
          cif_lite_lvds_in: endpoint {
              // The port name of the CSI2 dphy end
              remote-endpoint = <&csidphy0_out>;
              // CSI2 dphy lvds number of lanes, 1 lane is <1>, 4lane is <4 >, must
  be specified
              data-lanes = <4>;
              //The type of LVDS interface, which must be specified
              bus-type = <3>;
          };
      };
  };
  &rkcif_lite_sditf {
      status = "okay";
      port {
          /* lvds endpoint */
          lite_sditf: endpoint {
              //ISP virtual device port name
              remote-endpoint = <&isp_in>;
              //CSI2 dphy has the number of lanes, which is the same as the sensor
              data-lanes = <4>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &isp0_mmu {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //The endpoint name of the lite vicap lvds sditf
                  remote-endpoint = <&lite_sditf>;
              };
          };
      };
  };
```

Si vous devez utiliser le traitement du double ISP, vous pouvez le modifier comme suit:

```text
  &rkisp {
      status = "disabled";
  };
  &isp0_mmu {
      status = "disabled";
  };
  &rkisp_unite {
      status = "okay";
  };
  &rkisp_unite_mmu {
      status = "okay";
  };
  &rkisp0_vir0 {
      status = "okay";
      /* hw is referenced as a unite node*/
      rockchip,hw = <&rkisp_unite>;
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp0_vir0: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&mipi4_lvds_sditf>;
          };
      };
  };
```

#### 8.1.3 Interface DVP {#813-dvp-interface}

##### 8.1.3.1 Lien VICAP {#8131-link-vicap}

Sur les plateformes RV1126/RV1109/RK356X/RK3588, la configuration dts de chaque interface liée de DVP est la même.

###### 8.1.3.1.1 BT601 {#81311-bt601}

En prenant AR0230 BT601 comme exemple, la relation de lien est la suivante :

**Relation de lien: essentiel de la configuration du capteur-&gt;vicap**

hsync-active/vsync-active doit être configuré pour que le cadre v4l2 puisse enregistrer et identifier l'interface BT601 de manière asynchrone, si elle n'est pas configurée, elle sera reconnue comme interface BT656;

pclk-échantillon/largeur de bus en option;

La polarité valide de l'acitve hsync/vsync-active/pclk-ative du capteur doit être indiquée par un drapeau dans l'interface g_mbus_config pilotée par le capteur, faute de quoi les données ne seront pas reçues;

Pinctrl doit faire des paires de références pour faire les IOMUX correspondants pour les GPIO liés à BT601, sinon cela ne fera pas que les données soient reçues;

Le code d'exemple pour l'interface g_mbus_config est le suivant:

```text
  static int ar0230_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
  {
      config->type = V4L2_MBUS_PARALLEL;
      config->flags = V4L2_MBUS_HSYNC_ACTIVE_HIGH |
              V4L2_MBUS_VSYNC_ACTIVE_HIGH |
              V4L2_MBUS_PCLK_SAMPLE_FALLING;
      return 0;
  }
```

Un exemple de configuration DTS est le suivant:

```text
  ar0230: ar0230@10 {
          // It needs to match the matching string in the driver
          compatible = "aptina,ar0230";
          // sensor I2C device address, 7 bits
          reg = <0x10>;
          // Sensor mclk source configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //The sensor dependent power domain is enabled
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          power-domains = <&power RV1126_PD_VI>;
          // Powerdown pin assignment and active level
          pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
          /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
          //Configure the DVP-related data pins and clock pins
          pinctrl-names = "default";
          pinctrl-0 = <&cifm0_dvp_ctl>;
          // Module number, which should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, with "back" and "front"
          rockchip,camera-module-facing = "back";
          // Module name
          rockchip,camera-module-name = "CMK-OT0836-PT2";
          // Lens name
          rockchip,camera-module-lens-name = "YT-2929";
          port {
              cam_para_out1: endpoint {
                  remote-endpoint = <&cif_para_in>;
              };
          };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          /* Parallel bus endpoint */
          cif_para_in: endpoint {
              //The name of the sensor endpoint
              remote-endpoint = <&cam_para_out1>;
              //Relevant configuration parameters on the sensor side
              bus-width = <12>;
              hsync-active = <1>;
              vsync-active = <1>;
              pclk-sample = <0>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      port {
          /* parallel endpoint */
          dvp_sditf: endpoint {
              //ISP virtual device port name
              remote-endpoint = <&isp_in>;
              //Relevant configuration parameters on the sensor side
              bus-width = <12>;
              hsync-active = <1>;
              vsync-active = <1>;
              pclk-sample = <0>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //The endpoint name of the DVD SDITF
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

###### 8.1.3.1.2 BT656/BT1120 {#81312-bt656bt1120}

L'utilisation de BT656/BT1120 DTS est cohérente.

En prenant l'exemple de la Ava FPGA BT1120, la relation de liaison est la suivante :

链接关系: capteur-&gt;vicap

Points de configuration

hsync-active/vsync-active ne configure pas, sinon le framework v4l2 le reconnaîtra comme BT601 lors de l'enregistrement asynchrone;

pclk-échantillon/largeur de bus en option;

La polarité effective du capteur pclk-ative doit être indiquée par la variable de drapeau de l'interface g_mbus_config pilotée par le capteur, faute de quoi les données ne seront pas reçues;

L'interface de requêtestd dans le v4l2_subdev_video_ops doit être mise en œuvre, indiquant que l'interface actuelle est une interface ATSC, sinon les données ne seront pas reçues;

Doit implémenter RKMODULE_GET_BT656_MBUS_INFO, BT656/BT1120 sont appelés ce ioctl, compatible avec l'interface, référence d'implémentation drivers/media/i2c/nvp6158_drv/nvp6158_v4l2.c

Pinctrl doit faire des paires de références pour faire IOMUX pour les GPIO liés à BT656/BT1120, sinon les données ne peuvent pas être reçues.

Le code d'exemple pour l'interface g_mbus_config est le suivant:

```text
  static int avafpga_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
  {
      config->type = V4L2_MBUS_BT656;
      config->flags = V4L2_MBUS_PCLK_SAMPLE_RISING;
      return 0;
  }
```

Un exemple de l'interface querystd est le suivant :

```text
  static int avafpga_querystd(struct v4l2_subdev *sd, v4l2_std_id *std)
  {
      *std = V4L2_STD_ATSC;
      return 0;
  }
```

Un exemple de configuration DTS est le suivant:

```text
  avafpga: avafpga@70 {
      // It needs to match the matching string in the driver
      compatible = "ava,fpga";
      // sensor I2C device address, 7 bits
      reg = <0x10>;
      // Sensor mclk source configuration
      clocks = <&cru CLK_CIF_OUT>;
      clock-names = "xvclk";
      //The sensor dependent power domain is enabled
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // Powerdown pin assignment and active level
      power-domains = <&power RV1126_PD_VI>;
      pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
      /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
      //Configure the DVP-related data pins and clock pins
      pinctrl-names = "default";
      pinctrl-0 = <&cifm0_dvp_ctl>;
      // Module number, which should not be repeated
      rockchip,camera-module-index = <0>;
      // Module orientation, with "back" and "front"
      rockchip,camera-module-facing = "back";
      // Module name
      rockchip,camera-module-name = "CMK-OT0836-PT2";
      // Lens name
      rockchip,camera-module-lens-name = "YT-2929";
      port {
          cam_para_out2: endpoint {
              remote-endpoint = <&cif_para_in>;
          };
      };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          /* Parallel bus endpoint */
          cif_para_in: endpoint {
              //The name of the sensor endpoint
              remote-endpoint = <&cam_para_out2>;
              //Sensor-side related configuration parameters, optional
              bus-width = <16>;
              pclk-sample = <1>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      port {
          /* parallel endpoint */
          dvp_sditf: endpoint {
              //ISP virtual device port name
              remote-endpoint = <&isp_in>;
              bus-width = <16>;
              pclk-sample = <1>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //The endpoint name of the DVD SDITF
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

###### 8.1.3.1.3 RV1106 DVP DTS Remarques {#81313-rv1106-dvp-dts-notes}

Se référer à la description de configuration précédente, fondamentalement inchangée, prêter attention à MCLK et autres ressources matérielles en fonction de la configuration réelle du lien matériel.

Le RV1106 prend en charge les PINCTRL pour les deux DVP, et le PINCTRL correct doit être référencé dans le DTS en fonction de l'utilisation du matériel. C'est pas vrai.

Support BT1120, données 16bit Support BT656, données 8bit Support BT601, données 8/10/12bit Cet ensemble de broches existe et le multiplexage de broches dphy mipi, l'état de travail de mipi dphy à configurer en mode TTL, de sorte que le noeud rkcif_dvp doit référencer le nœud dphy mipi, se référer à ce qui suit:

```text
  &rkcif_dvp {
      status = "okay";
      rockchip,dphy_hw = <&csi2_dphy_hw>;
          ......
```

}；

M1: Support BT656, données 8bit Support BT601, données 8/10 Peut être utilisé en même temps que MIPI.

Remarque : À l'heure actuelle, les données DVD de la plate-forme RK sont fortement alignées et vous devez lire le guide de référence de conception matérielle RK en détail lors de la conception du matériel pour empêcher que le matériel ne soit pas conçu comme nécessaire et ne peut être collecté.

#### 8.1.4 Enregistrement multicapteurs {#814-multi-sensor-registration}

Un seul ISP matériel traite plusieurs données brutes de capteurs multiplexées en virtualisant plusieurs appareils.

Pour RV1109/RV1126/RK356X VICAP pour collecter des données DVP RAW ne peut être stocké que comme non-compact, le traitement ISP RAW est basé sur le stockage compact par défaut, pour les précautions de données DVP RAW dans le traitement ISP, veuillez vous référer à Comment configurer ISP/VICAP RAW Format de stockage.待链接

##### 8.1.4.1 RV1126/RV1109 {#8141-rv1126rv1109}

**La relation de liaison, isp0-&gt;ispp0 et isp1-&gt;ispp1 est la configuration fixe rv1126.dtsi**

RV1109/RV1126 ISP/ISPP, jusqu'à 4 voies de multiplexage lorsque la bande passante le permet, peut être ajouté par rkisp_vir0~rkisp_vir4/rkispp_vir0~rkispp_vir4 dans RV1126.DTSI

**Le MIPI dans le FSI ou le FSI dans le FSI est facultatif.**

RV1109/RV1126 prend en charge 2 interfaces PHY, chaque PHY peut être multiplexé sous la forme de MIPI/LVDS et supporte jusqu'à 4LANE.

RV1109/RV1126 prend en charge une interface DVP et prend en charge BT601/BT656/BT1120.

Le FSI prend en charge l'entrée MIPI ou DVP : MIPI/DVP ne peut choisir que 1 de 2 et ne peut pas fonctionner en même temps.

VICAP prend en charge MIPI/LVDS/DVP: MIPI/LVDS est une relation de multiplexage et ne peut pas être utilisé en même temps, et DVP peut être utilisé en même temps que le premier.

Vicap Lite ne prend en charge que les SDVL.

Grâce à la compréhension de la configuration matérielle ci-dessus, RV1109/RV1126 prend actuellement en charge jusqu'à 3 RAW SENSOR entrée ISP traitement.

###### 8.1.4.1.1 Capteur de traitement ISP à double entrée0(mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 capteur1(mipi)-&gt;csi_dphy1-&gt;isp1-&gt;ispp1 {#81411-dual-entry-isp-processing-sensor0mipi-csi_dphy0-csi2-vicap-isp0-ispp0-sensor1mipi-csi_dphy1-isp1-ispp1}

Exemple de référence : arch/arm/boot/dts/rv1109-evb-ddr3-v12-facial-gate.dts gc2053-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp1-&gt;ispp1 ov2718-&gt;csi_dphy1Z-&gt;isp0-&gt;ispp0 Pour différentes résolutions, il est important de configurer les paramètres suivants :

```dts
&rkispp {
         status = "okay";
         /* the max input w h and fps of mulit sensor */
         max-input = <2688 1520 30>;// Maximum width and height and frame rate for different sensors
};
```

###### 8.1.4.1.2 Capteur de traitement ISP à trois entrées0(mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 capteur1(mipi)-&gt;csi_dphy1Z-&gt;isp1-&gt;ispp1 capteur2(DVP)-&gt;vicap-&gt;isp2-&gt;ispp2 {#81412-three-entry-isp-processing-sensor0mipi-csi_dphy0-csi2-vicap-isp0-ispp0-sensor1mipi-csi_dphy1-isp1-ispp1-sensor2dvp-vicap-isp2-ispp2}

ou

capteur0(mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 capteur1(lvds)-&gt;csi_dphy1-&gt;vicap lite-&gt;isp1-&gt;ispp1 capteur2(DVP)-&gt;vicap-&gt;isp2-&gt;ispp2

Exemple de référence:

bf2253-0(mipi)-&gt;dphy0-&gt;csi2-&gt;vicap(mipi)-&gt;isp0-&gt;ispp0 bf2253-1(mipi)-&gt;dphy1-&gt;isp1-&gt;ispp1 gc1054(dvp)-&gt;vicap(dvp)-&gt;isp2-&gt;ispp2

```text
  &i2c1 {
      status = "okay";
       clock-frequency = <400000>;
      gc1054: gc1054@21 {
                 compatible = "galaxycore,gc1054";
              reg = <0x21>;
                 clocks = <&cru CLK_CIF_OUT>;
              clock-names = "xvclk";
              power-domains = <&power RV1126_PD_VI>;
              pwdn-gpios  = <&gpio3 RK_PA5 GPIO_ACTIVE_HIGH>;
              reset-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
              rockchip,grf = <&grf>;
              pinctrl-names = "default";
              pinctrl-0 = <&cifm0_dvp_ctl>;
              rockchip,camera-module-index = <0>;
              rockchip,camera-module-facing = "back";
              rockchip,camera-module-name = "GC1054_B";
              rockchip,camera-module-lens-name = "GC1054_LEN";
                 port {
                      cam_para_out1: endpoint {
                      remote-endpoint = <&cif_para_in>;
                          bus-width = <10>;
                          hsync-active = <1>;
                          vsync-active = <1>;
              };
          };
      };
      bf2253_isp0: bf2253_isp0@6d {
            compatible = "ovti,bf2253_isp0";
            reg = <0x6d>;
            clocks = <&cru CLK_MIPICSI_OUT>;
            clock-names = "xvclk";
            power-domains = <&power RV1126_PD_VI>;
            pinctrl-names = "rockchip,camera_default";
            pinctrl-0   = <&mipicsi_clk0>;
            power-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
            pwdn-gpios  = <&gpio1 RK_PD4 GPIO_ACTIVE_LOW>;
            reset-gpios = <&gpio1 RK_PD5 GPIO_ACTIVE_HIGH>;
            avdd-supply  = <&vcc_3v3>;
            dovdd-supply = <&vcc_1v8>;
            dvdd-supply  = <&vcc_1v8>;
            rockchip,camera-module-index = <1>;
            rockchip,camera-module-facing = "front";
            rockchip,camera-module-name = "LA6110PA";
            rockchip,camera-module-lens-name = "YM6011P";
            port {
                cam_out1: endpoint {
                      remote-endpoint = <&mipi_in_ucam>;
                      data-lanes = <1>;
                  };
            };
       };
  };
  &i2c3 {
      status = "okay";
      clock-frequency = <400000>;
      pinctrl-names = "default";
      pinctrl-0 = <&i2c3m2_xfer>;
      bf2253_isp1: bf2253_isp1@6d {
            compatible = "ovti,bf2253_isp1";
            reg = <0x6d>;
            clocks = <&cru CLK_MIPICSI_OUT>;
            clock-names = "xvclk";
            power-domains = <&power RV1126_PD_VI>;
            pinctrl-names = "rockchip,camera_default";
            //pinctrl-names = "rockchip,camera_sleep";
            pinctrl-0 = <&mipicsi_clk1>;
            power-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
            pwdn-gpios  = <&gpio3 RK_PA4 GPIO_ACTIVE_LOW>;
            reset-gpios = <&gpio2 RK_PA0 GPIO_ACTIVE_HIGH>;
            avdd-supply  = <&vcc_3v3>;
            dovdd-supply = <&vcc_1v8>;
            dvdd-supply  = <&vcc_1v8>;
            rockchip,camera-module-index = <2>;
            rockchip,camera-module-facing = "front";
            rockchip,camera-module-name = "LA6110PA";
            rockchip,camera-module-lens-name = "YM6011P";
            port {
                 cam_out0: endpoint {
                     remote-endpoint = <&csi_dphy1_input>;
                     data-lanes = <1>;
                 };
            };
       };
  };
  &csi_dphy0 {
      status = "okay";
      ports {
          port@0 {
              mipi_in_ucam: endpoint@1 {
                  remote-endpoint = <&cam_out1>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              csi_dphy0_out: endpoint@0 {
                  remote-endpoint = <&mipi_csi2_input>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &csi_dphy1 {
      status = "okay";
      ports {
          port@0 {
              csi_dphy1_input: endpoint@1 {
                  remote-endpoint = <&cam_out0>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              csi_dphy1_output: endpoint@0 {
                  remote-endpoint = <&isp_in1>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          port@0 {
              mipi_csi2_input: endpoint@1 {
                  remote-endpoint = <&csi_dphy0_out>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              mipi_csi2_output: endpoint@0 {
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          lvds_sditf: endpoint {
              remote-endpoint = <&isp_in0>;
              data-lanes = <1>;
          };
      };
  };
  &rkcif_dvp {
          status = "okay";
          //iommus = <&rkcif_mmu>;
          ///delete-property/ memory-region;
          port {
                  /* Parallel bus endpoint */
                  cif_para_in: endpoint {
                          remote-endpoint = <&cam_para_out1>;
                          bus-width = <8>;
                          hsync-active = <1>;
                          vsync-active = <1>;
                  };
          };
  };
  &rkcif_dvp_sditf {
          status = "okay";
          port {
                  /* Parallel bus endpoint */
          dvp_sditf: endpoint {
                          remote-endpoint = <&isp_in2>;
                  };
          };
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in0: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&lvds_sditf>;
              };
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in1: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&csi_dphy1_output>;
              };
          };
      };
  };
  &rkisp_vir2 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in2: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
  &rkispp_vir0 {
      status = "okay";
  };
  &rkispp_vir1 {
      status = "okay";
  };
  &rkispp_vir2 {
          status = "okay";
  };
  &rkcif {
          status = "okay";
  };
  rkisp: rkisp@ffb50000 {
      status = "okay";
  };
  &rkispp {
      status = "okay";
      max-input = <1600 1200 30>;
      memory-region = <&isp_reserved>;
      /* the max input w h and fps of mulit sensor */
  };
   rkcif_mmu: iommu@ffae0800{
      status = "disabled";
  };
   rkisp_mmu: iommu@ffb51a00 {
      status = "disabled";
  };
  &rkispp_mmu {
      status = "disabled";
  };
```

##### 8.1.4.2 RK3566/RK3568 {#8142-rk3566rk3568}

RK356X ISP, jusqu'à 4 multiplexés lorsque la bande passante le permet, peut être ajouté par rkisp_vir0~rkisp_vir4 dans RK3568.DTSI

**Le MIPI dans le FSI ou le FSI dans le FSI est facultatif.**

Le RK356X prend en charge 1 interface PHY à 4 voies, qui peut être divisée en 2 PHY à 2 voies. Le rk356x prend en charge une interface DVD et prend en charge BT601/BT656/BT1120 ISP prend en charge l'entrée MIPI ou DVP : MIPI/DVP ne peut choisir que 1 de 2 et ne peut pas fonctionner en même temps. VICAP prend en charge MIPI/DVP : MIPI et DVP peuvent être utilisés en même temps. Grâce à la compréhension de la configuration matérielle ci-dessus, le RK356X prend actuellement en charge jusqu'à 3 SENSEURS RAW dans le traitement ISP.

###### 8.1.4.2.1 Traitement des FSI à double prise : {#81421-dual-intake-isp-processing}

Exemples de référence:

ov5695-&gt;dphy1-&gt;isp_vir0 gc5025-&gt;dphy2-&gt;csi2-&gt;vicap-&gt;isp_vir1

```text
  ov5695: ov5695@36 {
          status = "okay";
          ...
          port {
              ov5695_out: endpoint {
                  remote-endpoint = <&dphy1_in>;
                  data-lanes = <1 2>;
              };
          };
  };
  gc5025: gc5025@37 {
          status = "okay";
          ...
          port {
              gc5025_out: endpoint {
                  remote-endpoint = <&dphy2_in>;
                  data-lanes = <1 2>;
              };
          };
  };
   &csi2_dphy_hw {
           status = "okay";
   };
  &csi2_dphy1 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&ov5695_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&isp0_in>;
              };
          };
      };
  };
  &csi2_dphy2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&gc5025_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&dphy2_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          mipi_lvds_sditf: endpoint {
              remote-endpoint = <&isp1_in>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkisp {
      status = "okay";
      /* the max input w h and fps of mulit sensor */
      max-input = <2592 1944 30>;
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_in: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&dphy1_out>;
              };
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp1_in: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

###### 8.1.4.2.2 Traitement des FSI à trois niveaux : {#81422-three-shot-isp-processing}

Exemples de référence:

gc2053(mipi)-&gt;dphy1-&gt;isp0 sc1330(dvp)-&gt;vicap(dvp)-&gt;isp1 ov5695(mipi)-&gt;dphy2-&gt;csi2-&gt;vicap(mipi)-&gt;isp2

```text
  &i2c2 {
      status = "okay";
      pinctrl-0 = <&i2c2m1_xfer>;
      /* split mode: lane0/1 */
      gc2053: gc2053@37 {
          status = "okay";
          compatible = "galaxycore,gc2053";
          reg = <0x37>;
          clocks = <&cru CLK_CAM0_OUT>;
          clock-names = "xvclk";
          /* Set pinctl of xvclk in &pinctl */
          power-domains = <&power RK3568_PD_VI>;
          reset-gpios = <&gpio4 RK_PB1 GPIO_ACTIVE_LOW>;
          pwdn-gpios = <&gpio3 RK_PD0 GPIO_ACTIVE_LOW>;
          /*power-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;*/
          rockchip,camera-module-index = <0>;
          rockchip,camera-module-facing = "front";
          rockchip,camera-module-name = "rgbd";
          rockchip,camera-module-lens-name = "Optics";
          port {
              gc2053_out: endpoint {
                  remote-endpoint = <&dphy1_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &i2c3 {
      status = "okay";
      pinctrl-0 = <&i2c3m0_xfer>;
      sc1330: sc1330@32 {
          status = "okay";
          compatible = "smartsens,sc1330";
          reg = <0x32>;
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          power-domains = <&power RK3568_PD_VI>;
          pinctrl-names = "default";
          /* conflict with gmac1m1_rgmii_pins & cif_clk*/
          pinctrl-0 = <&cif_clk &cif_dvp_clk &cif_dvp_bus10>;
          /*avdd-supply = <&vcc2v8_dvp>;*/
          /*dovdd-supply = <&vcc1v8_dvp>;*/
          /*dvdd-supply = <&vcc1v8_dvp>;*/
          reset-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_LOW>;
          pwdn-gpios = <&gpio3 RK_PC7 GPIO_ACTIVE_LOW>;
          rockchip,camera-module-index = <2>;
          rockchip,camera-module-facing = "back";
          rockchip,camera-module-name = "default";
          rockchip,camera-module-lens-name = "default";
          port {
              sc1330_out: endpoint {
                  remote-endpoint = <&dvp_in_bcam>;
              };
          };
      };
  };
  &i2c4 {
      status = "okay";
      pinctrl-0 = <&i2c4m0_xfer>;
      clock-frequency = <1000000>;
      /* split mode: lane:2/3 */
      ov5695: ov5695@36 {
                  status = "okay";
                  compatible = "ovti,ov5695";
                  reg = <0x36>;
                  clocks = <&cru CLK_CAM0_OUT>;
                  clock-names = "xvclk";
                  power-domains = <&power RK3568_PD_VI>;
                  pinctrl-names = "default";
                  pinctrl-0 = <&cif_clk>;
                  reset-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_HIGH>;
                  pwdn-gpios = <&gpio4 RK_PC6 GPIO_ACTIVE_HIGH>;
                  rockchip,camera-module-index = <1>;
                  rockchip,camera-module-facing = "front";
                  rockchip,camera-module-name = "TongJu";
                  rockchip,camera-module-lens-name = "CHT842-MD";
                  port {
                          ov5695_out: endpoint {
                                  remote-endpoint = <&dphy2_in>;
                                  data-lanes = <1 2>;
                          };
                  };
      };
  };
  &csi2_dphy_hw {
      status = "okay";
  };
  &csi2_dphy1 {
      status = "okay";
      /*
       * dphy1 only used for split mode,
       * can be used  concurrently  with dphy2
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&gc2053_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&isp0_in>;
              };
          };
      };
  };
  &csi2_dphy2 {
      status = "okay";
      /*
       * dphy2 only used for split mode,
       * can be used  concurrently  with dphy1
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&ov5695_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&dphy2_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif {
      status = "okay";
  };
  &rkcif_mmu {
      status = "okay";
  };
  &rkcif_mipi_lvds {
      status = "okay";
      /* csi2 link to rkcif, using rkcif to capture stream */
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          mipi_lvds_sditf: endpoint {
              remote-endpoint = <&isp2_in>;
          };
      };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          dvp_in_bcam: endpoint {
              remote-endpoint = <&sc1330_out>;
              bus-width = <10>;
              vsync-active = <0>;
              hsync-active = <1>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      /* parallel endpoint */
      port {
          dvp_sditf: endpoint {
              remote-endpoint = <&isp1_in>;
              bus-width = <10>;
              pclk-sample = <1>;
          };
      };
  };
  &rkisp {
      status = "okay";
      /* the max input w h and fps of mulit sensor */
      max-input = <1920 1080 30>;
  };
  &rkisp_mmu {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp0_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&dphy1_out>;
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp1_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&dvp_sditf>;
          };
      };
  };
  &rkisp_vir2 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp2_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&mipi_lvds_sditf>;
          };
      };
  };
```

##### 8.1.4.3 RK3588 {#8143-rk3588}

1\. Voir RK3588 Instructions de support multicapteurs 待链接

2\. Voir arch/arm64/boot/dts/rockchip/rk3588-evb1-cam-6x.dtsi

3\. Pour le mode d'unification ISP double

1)Support double caméra, résolution maximale 7424x2160

2)Appui caméra 3/4, résolution maximale 4864x1536

La configuration DTS est décrite dans la description de configuration monocaméra du mode d'unification ci-dessus, puis configurée comme suit :

```text
&rkisp0_vir1 {
     status = "okay";
     rockchip,hw = <&rkisp_unite>;
   //Other omissions
};
&rkisp0_vir2 {
     status = "okay";
     rockchip,hw = <&rkisp_unite>;
   //Other omissions
};
```

##### 8.1.4.4 RV1106 {#8144-rv1106}

dts référence arch/arm/boot/dts/rv1106-evb-dual-cam.dtsi

Matériel ISP prise en charge double caméra, la résolution maximale est 1080p, si elle est plus grande que cette résolution, il doit être traité par un seul cadre 2 ré-rétrospection, les inconvénients consomment plus de débit ISP, la bande passante augmente, et le taux de sortie frame est faible.

##### 8.1.4.5 RK3562 {#8145-rk3562}

dts référence arch/arm64/boot/dts/rockchip/rk3562-evb2-ddr4-v10-dual-camera.dts

double caméra, la résolution maximale est 3840x2160

trois caméras, la résolution maximale est 3840x2160 2688x1536 et 2688x1536

quatre caméras, la résolution maximale est 2688x1536

### 8.2 Description du pilote du SIC {#82-cis-driver-description}

Le capteur de caméra utilise I2C pour interagir avec la commande principale, et le pilote du capteur est actuellement mis en œuvre conformément au mode pilote du périphérique I2C, et le pilote du capteur utilise également la méthode V4l2 subdev pour réaliser l'interaction avec le pilote hôte.

#### 8.2.1 Une brève description du type de données {#821-a-brief-description-of-the-data-type}

##### 8.2.1.1 Structure i2c_driver {#8211-struct-i2c_driver}

[Description]

Définir les informations du pilote de périphérique I2C

[Définition]

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p63, table unit 302 -->

| Nom du membre | descriptif |
| --- | --- |
| @driver | Le pilote de modèle de pilote de périphérique contient principalement le nom du pilote et le of_match_table qui correspond au dispositif enregistré par DTS. La fonction .probe est appelée lorsque le champ compatible dans le of_match_table correspond au champ compatible du fichier DTS |
| @id_table | Liste des périphériques I2C pris en charge par ce pilote Si le noyau n'utilise pas les périphériques enregistrés of_match_table et dts pour la correspondance, le noyau utilise cette table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  #if IS_ENABLED(CONFIG_OF)
  static const struct of_device_id os04a10_of_match[] = {
      { .compatible = "ovti,os04a10" },
      {},
  };
  MODULE_DEVICE_TABLE(of, os04a10_of_match);
  #endif
  static const struct i2c_device_id os04a10_match_id[] = {
      { "ovti,os04a10", 0 },
      { },
  };
  static struct i2c_driver os04a10_i2c_driver = {
      .driver = {
          .name = OS04A10_NAME,
          .pm = &os04a10_pm_ops,
          .of_match_table = of_match_ptr(os04a10_of_match),
      },
      .probe        = &os04a10_probe,
      .remove        = &os04a10_remove,
      .id_table    = os04a10_match_id,
  };
  static int __init sensor_mod_init(void)
  {
      return i2c_add_driver(&os04a10_i2c_driver);
  }
  static void __exit sensor_mod_exit(void)
  {
      i2c_del_driver(&os04a10_i2c_driver);
  }
  device_initcall_sync(sensor_mod_init);
  module_exit(sensor_mod_exit);
```

##### 8.2.1.2 Structure v4l2_subdev_ops {#8212-struct-v4l2_subdev_ops}

[Description]

Définissez les rappels opérationnels pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_ops {
      const struct v4l2_subdev_core_ops    *core;
      ……
      const struct v4l2_subdev_video_ops    *video;
      ……
      const struct v4l2_subdev_pad_ops    *pad;
  };
```

[Membre clé]

<!-- Source: English PDF p64, table unit 312 -->

| Nom du membre | descriptif |
| --- | --- |
| .core | Définir les rappels des opérations principales pour les sous-développeurs |
| .vidéo | Rappels utilisés lorsque le périphérique v4l a été ouvert en mode vidéo. |
| .pad | opérations au niveau du pad v4l2-subdev |

[Exemple]

```text
  static const struct v4l2_subdev_ops os04a10_subdev_ops = {
      .core    = &os04a10_core_ops,
      .video    = &os04a10_video_ops,
      .pad    = &os04a10_pad_ops,
  };
```

##### 8.2.1.3 structure v4l2_subdev_core_ops {#8213-struct-v4l2_subdev_core_ops}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      int (*s_power)(struct v4l2_subdev *sd, int on);
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
          unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p65, table unit 321 -->

| Nom du membre | descriptif |
| --- | --- |
| .s_power | met le sous-appareil en mode économie d'énergie (en == 0) ou en mode fonctionnement normal (en == 1). |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops os04a10_core_ops = {
      .s_power = os04a10_s_power,
      .ioctl = os04a10_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = os04a10_compat_ioctl32,
  #endif
  };
```

Actuellement, le système privé IOCTL suivant est utilisé pour interroger les informations du module et configurer les informations du BTP.

<!-- Source: English PDF p66, table unit 325 -->

| Ioctl privé | descriptif |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | Pour les informations sur le module, voir la structure rkmodule_inf; |
| RKMODULE_AWB_CFG | La fonction de compensation du capteur de commutation vers AWB; Si le module ne clignote pas la valeur d'or de l'awb, vous pouvez définir ce paramètre; Se référer à la structure rkmodule_awb_cfg; |
| RKMODULE_LSC_CFG | Fonction de compensation du capteur de commutation pour LSC; référence détaillée à la structure rkmodule_lsc_cfg; |
| PREISP_CMD_SET_HDRAE_EXP | Les paramètres d'exposition HDR sont détaillés se référer à la structure preisp_hdrae_exp_s |
| RKMODULE_SET_HDR_CFG | Le mode de réglage HDR peut basculer entre le mode normal et le mode HDR, et vous devez vous référer aux informations de configuration des groupes normal et 2 d'adaptation du pilote pour une référence détaillée à la structure rkmodule_hdr_cfg |
| RKMODULE_GET_HDR_CFG | Obtenez une référence détaillée à la structure en mode HDR actuelle rkmodule_hdr_cfg |
| RKMODULE_SET_CONVERSION_GAIN | Définir le gain de conversion en mode linéaire, comme IMX347, capteur OS04A10 avec fonction de gain de conversion, comme le capteur ne supporte pas le gain de conversion, ne peut pas être implémenté |

##### 8.2.1.4 Structure v4l2_subdev_video_ops {#8214-struct-v4l2_subdev_video_ops}

[Description]

Rappels utilisés lorsque le périphérique v4l a été ouvert en mode vidéo.

[Définition]

```text
  struct v4l2_subdev_video_ops {
      ……
      int (*s_stream)(struct v4l2_subdev *sd, int enable);
      ……
      int (*g_frame_interval)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_frame_interval *interval);
      int (*g_mbus_config)(struct v4l2_subdev *sd,
                 struct v4l2_mbus_config *cfg);
   ……
  };
```

[Membre clé]

<!-- Source: English PDF p67, table unit 332 -->

| Nom du membre | descriptif |
| --- | --- |
| .g_frame_interval | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_G_FRAME_INTERVAL |
| .s_stream | utilisé pour informer le pilote qu'un flux vidéo va démarrer ou s'est arrêté |
| .g_mbus_config | obtenir les configurations Mediabus prises en charge |

[Exemple]

```text
  static const struct v4l2_subdev_video_ops os04a10_video_ops = {
      .s_stream = os04a10_s_stream,
      .g_frame_interval = os04a10_g_frame_interval,
      .g_mbus_config = os04a10_g_mbus_config,
  };
```

##### 8.2.1.5 Structure v4l2_subdev_pad_ops {#8215-struct-v4l2_subdev_pad_ops}

[Description]

opérations au niveau du pad v4l2-subdev

[Définition]

```text
  struct v4l2_subdev_pad_ops {
      ……
      int (*enum_mbus_code)(struct v4l2_subdev *sd,
                 struct v4l2_subdev_pad_config *cfg,
                 struct v4l2_subdev_mbus_code_enum *code);
      int (*enum_frame_size)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_frame_size_enum *fse);
      int (*get_fmt)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_format *format);
      int (*set_fmt)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_format *format);
      int (*enum_frame_interval)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_frame_interval_enum *fie);
      int (*get_selection)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_selection *sel);
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p68, table unit 341 -->

| Nom du membre | descriptif |
| --- | --- |
| . enum_mbus_code | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_ENUM_MBUS_CODE. |
| . enum_frame_size | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_ENUM_FRAME_SIZE. |
| .s_fmt | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_S_FMT. |
| .g_fmt | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_G_FMT |
| .enum_frame_interval | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_ENUM_FRAME_INTERVAL(). |
| .get_selection | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_G_SELECTION(). |

[Exemple]

```text
  static const struct v4l2_subdev_pad_ops os04a10_pad_ops = {
      .enum_mbus_code = os04a10_enum_mbus_code,
      .enum_frame_size = os04a10_enum_frame_sizes,
      .enum_frame_interval = os04a10_enum_frame_interval,
      .get_fmt = os04a10_get_fmt,
      .set_fmt = os04a10_set_fmt,
  };
```

##### 8.2.1.6 Structure v4l2_ctrl_ops {#8216-struct-v4l2_ctrl_ops}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p68, table unit 350 -->

| Nom du membre | descriptif |
| --- | --- |
| .s_ctrl | définit réellement la nouvelle valeur de contrôle. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops os04a10_ctrl_ops = {
      .s_ctrl = os04a10_set_ctrl,
  };
```

Le pilote RKISP nécessite l'utilisation de la fonction de contrôle utilisateur fournie par le cadre, et le pilote de capteur de caméras doit mettre en œuvre les fonctions de contrôle suivantes, se référer à:CIS驱动V4L2-controls列表1待链接

##### 8.2.1.7 Structure xxxx_mode {#8217-struct-xxxx_mode}

[Description]

Le capteur peut prendre en charge les informations dans chaque mode.

Cette structure est souvent vue dans les pilotes de capteurs, bien qu'elle ne soit pas requise par la norme V4L2. Avec l'augmentation de la fonctionnalité, la structure peut ajouter des variables en fonction de la demande.

[Définition]

```text
  struct xxxx_mode {
      u32 bus_fmt;
      u32 width;
      u32 height;
      struct v4l2_fract max_fps;
      u32 hts_def;
      u32 vts_def;
      u32 exp_def;
      const struct regval *reg_list;
      u32 hdr_mode;
      u32 vc[PAD_MAX];
  };
```

[Membre clé]

<!-- Source: English PDF p69, table unit 361 -->

| Nom du membre | descriptif |
| --- | --- |
| .bus_fmt | Format de sortie du capteur, réf. toMEDIA_BUS_FMT 表 待链接 |
| .largeur | La largeur d'image effective doit être compatible avec la sortie de largeur actuellement configurée par le capteur |
| .hauteur | La hauteur d'image effective doit être compatible avec la sortie HEIGHT actuellement configurée par le capteur |
| .max_fps | Image FPS, le dénominateur/numérateur est fps |
| hts_def | Le HTS par défaut est la largeur d'image effective + HBLANK |
| vts_def | Le VTS par défaut est valide hauteur d'image + VBLANK |
| exp_def | Temps d'exposition par défaut |
| *reg_list | Liste des registres |
| .hdr_mode | Mode de travail du capteur, mode linéaire de support, HDR composite à deux images, HDR synthétique à trois images |
| .vc[PAD_MAX] | Configurer le canal MIPI VC |

[Exemple]

```text
   enum os04a10_max_pad {
      PAD0, /* link to isp */
      PAD1, /* link to csi rawwr0 | hdr x2:L x3:M */
      PAD2, /* link to csi rawwr1 | hdr    x3:L */
      PAD3, /* link to csi rawwr2 | hdr x2:M x3:S */
      PAD_MAX,
  };
  static const struct os04a10_mode supported_modes[] = {
      {
          .bus_fmt = MEDIA_BUS_FMT_SBGGR12_1X12,
          .width = 2688,
          .height = 1520,
          .max_fps = {
              .numerator = 10000,
              .denominator = 300372,
          },
          .exp_def = 0x0240,
          .hts_def = 0x05c4 * 2,
          .vts_def = 0x0984,
          .reg_list = os04a10_linear12bit_2688x1520_regs,
          .hdr_mode = NO_HDR,
          .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0,
      }, {
          .bus_fmt = MEDIA_BUS_FMT_SBGGR12_1X12,
          .width = 2688,
          .height = 1520,
          .max_fps = {
              .numerator = 10000,
              .denominator = 225000,
          },
          .exp_def = 0x0240,
          .hts_def = 0x05c4 * 2,
          .vts_def = 0x0658,
          .reg_list = os04a10_hdr12bit_2688x1520_regs,
          .hdr_mode = HDR_X2,
          .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_1,
          .vc[PAD1] = V4L2_MBUS_CSI2_CHANNEL_0,//L->csi wr0
          .vc[PAD2] = V4L2_MBUS_CSI2_CHANNEL_1,
          .vc[PAD3] = V4L2_MBUS_CSI2_CHANNEL_1,//M->csi wr2
      },
  };
```

##### 8.2.1.8 Structure v4l2_mbus_framefmt {#8218-struct-v4l2_mbus_framefmt}

[Description]

format de trame sur le bus multimédia

[Définition]

```text
  struct v4l2_mbus_framefmt {
      __u32            width;
      __u32            height;
      __u32            code;
      __u32            field;
      __u32            colorspace;
      __u16            ycbcr_enc;
      __u16            quantization;
      __u16            xfer_func;
      __u16            reserved[11];
  };
```

[Membre clé]

<!-- Source: English PDF p71, table unit 371 -->

| Nom du membre | descriptif |
| --- | --- |
| largeur | Largeur du cadre |
| hauteur | Hauteur du cadre |
| coder | Voir toMEDIA_BUS_FMT 表 |
| champ | V4L2_FIELD_NONE: Mode de sortie du cadre V4L2_FIELD_INTERLACED: Mode de sortie du champ |

[Exemple]

##### 8.2.1.9 Structure rkmodule_base_inf {#8219-struct-rkmodule_base_inf}

[Description]

L'information de base du module, la couche supérieure utilise cette information pour correspondre à IQ

[Définition]

```text
  struct rkmodule_base_inf {
      char sensor[RKMODULE_NAME_LEN];
      char module[RKMODULE_NAME_LEN];
      char lens[RKMODULE_NAME_LEN];
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p71, table unit 379 -->

| Nom du membre | descriptif |
| --- | --- |
| capteur | Le nom du capteur, obtenu du pilote du capteur |
| modules | Le nom du module est obtenu à partir de la configuration DTS, et les informations du module doivent prévaloir |
| lentille | Le nom de la lentille, obtenu à partir de la configuration DTS, est soumis aux données du module |

[Exemple]

##### 8.2.1.10 struct rkmodule_fac_inf {#82110-struct-rkmodule_fac_inf}

[Description]

Informations d'usine du module OTP

[Définition]

```text
  struct rkmodule_fac_inf {
      __u32 flag;
      char module[RKMODULE_NAME_LEN];
      char lens[RKMODULE_NAME_LEN];
      __u32 year;
      __u32 month;
      __u32 day;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p72, table unit 387 -->

| Nom du membre | descriptif |
| --- | --- |
| drapeau | L'identité de la validité des informations du groupe |
| modules | Nom du module, obtenir le numéro de l'OTP, et obtenir le nom du module du numéro |
| lentille | Nom de l'objectif, obtenir le numéro du bureau de vente et obtenir le nom de l'objectif du numéro |
| année | Année de production, comme 12 pour 2012 |
| mois | Mois de production |
| jour | Date de fabrication |

[Exemple]

##### 8.2.1.11 struct rkmodule_awb_inf {#82111-struct-rkmodule_awb_inf}

[Description]

Informations de mesure du module OTP awb

[Définition]

```text
  struct rkmodule_awb_inf {
      __u32 flag;
      __u32 r_value;
      __u32 b_value;
      __u32 gr_value;
      __u32 gb_value;
      __u32 golden_r_value;
      __u32 golden_b_value;
      __u32 golden_gr_value;
      __u32 golden_gb_value;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p73, table unit 395 -->

| Nom du membre | descriptif |
| --- | --- |
| drapeau | L'identité de la validité des informations du groupe |
| r_value | Informations de mesure AWB R pour le module actuel |
| b_value | Informations de mesure AWB B pour le module actuel |
| gr_value | Informations de mesure du GR AWB pour le module actuel |
| gb_value | Informations de mesure AWB GB pour le module actuel |
| golden_r_value | Les informations de mesure AWB R d'un module type, s'ils ne sont pas brûlés, sont définies à 0 |
| golden_b_value | L'information de mesure AWB B d'un module typique, s'il n'est pas brûlé, est réglée à 0 |
| golden_gr_value | Les informations de mesure AWB GR d'un module typique, s'il n'est pas brûlé, sont définies à 0 |
| golden_gb_value | Les informations de mesure AWB GB d'un module type, s'ils ne sont pas brûlés, sont définies à 0 |

[Exemple]

##### 8.2.1.12 struct rkmodule_lsc_inf {#82112-struct-rkmodule_lsc_inf}

[Description]

Informations de mesure du module OTP lsc

[Définition]

```text
  struct rkmodule_lsc_inf {
      __u32 flag;
      __u16 lsc_w;
      __u16 lsc_h;
      __u16 decimal_bits;
      __u16 lsc_r[RKMODULE_LSCDATA_LEN];
      __u16 lsc_b[RKMODULE_LSCDATA_LEN];
      __u16 lsc_gr[RKMODULE_LSCDATA_LEN];
      __u16 lsc_gb[RKMODULE_LSCDATA_LEN];
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p74, table unit 403 -->

| Nom du membre | descriptif |
| --- | --- |
| drapeau | L'identité de la validité des informations du groupe |
| lsc_w | La largeur réelle du tableau LSC |
| lsc_h | Hauteur réelle du tableau LSC |
| decimal_bits | Le nombre de décimales dans les informations de mesure LSC est fixé à 0 si elle ne peut pas être obtenue. |
| lsc_r | Informations sur les essais LSC R |
| lsc_b | Informations sur les essais de la LSC B |
| lsc_gr | Informations sur les essais de GR LSC |
| lsc_gb | Informations sur les essais de LSC GB |

[Exemple]

##### 8.2.1.13 struct rkmodule_af_inf {#82113-struct-rkmodule_af_inf}

[Description]

Module OTP af informations de mesure

[Définition]

```text
  struct rkmodule_af_inf {
      __u32 flag; // The identity of whether the group information is valid
      __u32 vcm_start; // VCM start-up current
      __u32 vcm_end; // VCM terminates the current
      __u32 vcm_dir; // VCM determination direction
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p74, table unit 411 -->

| Nom du membre | descriptif |
| --- | --- |
| drapeau | L'identité de la validité des informations du groupe |
| vcm_start | VCM courant de démarrage |
| vcm_end | VCM met fin au courant |
| vcm_dir | Direction de détermination du VCM |

[Exemple]

##### 8.2.1.14 struct rkmodule_inf {#82114-struct-rkmodule_inf}

[Description]

Informations sur les modules

[Définition]

```text
  struct rkmodule_inf {
      struct rkmodule_base_inf base;
      struct rkmodule_fac_inf fac;
      struct rkmodule_awb_inf awb;
      struct rkmodule_lsc_inf lsc;
      struct rkmodule_af_inf af;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p75, table unit 419 -->

| Nom du membre | descriptif |
| --- | --- |
| base | Informations de base sur le module |
| fac | Informations d'usine du module OTP |
| awb | Informations de mesure du module OTP awb |
| lsc | Informations de mesure du module OTP lsc |
| un | Module OTP af informations de mesure |

[Exemple]

##### 8.2.1.15 struct rkmodule_awb_cfg {#82115-struct-rkmodule_awb_cfg}

[Description]

Informations de configuration du module OTP awb

[Définition]

```text
  struct rkmodule_awb_cfg {
      __u32 enable;
      __u32 golden_r_value;
      __u32 golden_b_value;
      __u32 golden_gr_value;
      __u32 golden_gb_value;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p76, table unit 427 -->

| Nom du membre | descriptif |
| --- | --- |
| activer | Indique si la correction AWB est activée |
| golden_r_value | Informations de mesure AWB R pour un module type |
| golden_b_value | Informations sur la détermination AWB B pour un module type |
| golden_gr_value | Informations sur la détermination d'un module type de GR AWB |
| golden_gb_value | Informations de mesure AWB GB pour les modules typiques |

[Exemple]

##### 8.2.1.16 struct rkmodule_lsc_cfg {#82116-struct-rkmodule_lsc_cfg}

[Description]

[Définition]

[Membre clé]

[Exemple]

[Description]

[Définition]

[Membre clé]

[Exemple]

## 9. Chip version différente {#9-chip-version-different}

<!-- Source: English PDF p77, table unit 439 -->

| SOC | VI. La propriété intellectuelle | VI Interface | Bayer CIS résolution max | Caractéristique |
| --- | --- | --- | --- | --- |
| RV1109 | ISP20 (FSI + ISPP): 1 VICAP Complète: 1 VICAP Lite: 1 | DPHIE MIPI: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 3072x2048 | Jusqu'à 3 cadres HDR |
| RK3566 | ISP21 Lite: 1 VICAP Complet: 1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4096x3072 | Pas de RPD |
| RK3568 | ISP21:1 VICAP Complète: 1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4096x3072 | Jusqu'à 2 cadres HDR |
| RV1126 | ISP20 (FSI + ISPP): 1 VICAP Complète: 1 VICAP Lite: 1 | DPHIE MIPI: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4416x3312 | Jusqu'à 3 cadres HDR |

## 10. pilote de la CIS (capteur d'image cmos) {#10-cis-cmos-image-sensor-driver}

### 10.1 Enregistrement des dispositifs du SIC (STM) {#101-cis-device-registration-dts}

#### 10.1.1 Enregistrement unique {#1011-single-registration}

##### 10.1.1.1.1 Interface MIPI {#10111-mipi-interface}

Pour les plateformes RV1126 et RV1106, il existe deux dphys physiques mipi csi2 standards indépendants et complets, correspondant à csi_dphy0 et csi_dphy1 sur dts (voir RV1126.dtsi), les caractéristiques sont les suivantes :

La voie de données maximale est de 4 voies ;

Le tarif maximum est de 2.5Gbps/voie ;

Pour la plateforme RK356X, il n'y a qu'un seul dphy physique standard mipi csi2 qui peut fonctionner en deux modes : mode complet et mode fractionné, qui peut être divisé en trois dphys logiques (voir rk3568.dtsi) : csi2_dphy0/csi2_dphy1/csi2_dphy2 (voir rk3568.dtsi). Les caractéristiques sont les suivantes:

** Mode complet**

Utiliser uniquement csi2_dphy0, csi2_dphy0 et csi2_dphy1/csi2_dphy2 s'excluent mutuellement et ne peuvent pas être utilisés en même temps ;

La voie de données maximale est de 4 voies ;

Le tarif maximum est de 2.5Gbps/voie ;

** Mode de répartition**

Utilisez uniquement csi2_dphy1 et csi2_dphy2, mutuellement exclusifs avec csi2_dphy0, et ne peuvent pas être utilisés en même temps ;

csi2_dphy1 et csi2_dphy2 peuvent être utilisés en même temps ;

La voie de données maximale de csi2_dphy1 et csi2_dphy2 est de 2 voies ;

csi2_dphy1 correspond à lane0/lane1 du dphy physique ;

csi2_dphy2 correspond à la voie2/voie3 du dphy physique ;

Tarif maximum 2.5Gbps/voie

Pour des cas d'utilisation spécifiques de DTS, consultez les exemples suivants.

###### 10.1.1.1.1 Lien vers le FSI {#101111-link-to-isp}

**RV1126/RV1106 plate-forme**

Prenons RV1126 isp et os04a10 comme exemples ci-dessous.

**Relation de liens: capteur-&gt;csi_dphy-&gt;isp-&gt;ispp**

arch/arm/boot/dts/RV1126-evb-v10.dtsi

**Points de configuration**

les data-lanes doivent spécifier le nombre de voies utilisées, sinon elles ne seront pas reconnues comme de type mipi ;

```text
  cam_ircut0: cam_ircut {
      status = "okay";
      compatible = "rockchip,ircut";
      ircut-open-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;
      ircut-close-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
      rockchip,camera-module-index = <1>;
      rockchip,camera-module-facing = "front";
  };
  os04a10: os04a10@36 {
      // Need to be consistent with the matching string in the driver
      compatible = "ovti,os04a10";
      reg = <0x36>;// sensor I2CDevice address, 7 bits
      clocks = <&cru CLK_MIPICSI_OUT>;// sensor clickinConfiguration
      clock-names = "xvclk";
      power-domains = <&power RV1126_PD_VI>;
      pinctrl-names = "rockchip,camera_default";
      pinctrl-0 = <&mipi_csi_clk0>;// pinctl Set up
      //power supply
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // power Pin assignment and effective level
      pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
      // Module number, this number should not be repeated
      rockchip,camera-module-index = <1>;
      // Module orientation which are "back" and "front"
      rockchip,camera-module-facing = "front";
      // name of moudle
      rockchip,camera-module-name = "CMK-OT1607-FV1";
      // lens name
      rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
      //ir cut device
      ir-cut = <&cam_ircut0>;
      port {
          ucam_out0: endpoint {
              // mipi dphy port
              remote-endpoint = <&mipi_in_ucam0>;
              // number of mipi lane，1lane is <1>, 4lanei s <1 2 3 4>
              data-lanes = <1 2 3 4>;
          };
      };
   };
  &csi_dphy0 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&ucam_out0>;
                  // mipi lane number，1lane is <1>, 4lane is <1 2 3 4>
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // name of isp port
                  remote-endpoint = <&isp_in>;
              };
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  // name of mipi dphy port
                  remote-endpoint = <&csidphy0_out>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_out: endpoint@1 {
                  reg = <1>;
                  // ispp port name, isp output to ispp
                  remote-endpoint = <&ispp0_in>;
              };
          };
      };
  };
  &rkispp {
      status = "okay";
  };
  &rkispp_vir0 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          Ispp0_in: endpoint@0 {
              reg = <0>;
              // isp port name, ispp input
              remote-endpoint = <&isp0_out>;
          };
      };
  };
```

**RK356X plate-forme**

Prenons rk3566 isp et gc8034 4lane comme exemples pour la description :

**Relation de liaison: points de configuration du capteur-&gt;csi2_dphy0-&gt;isp**

Nécessité de configurer les voies de données

Nécessité d'activer le nœud csi2_dphy_hw

```text
      /* full mode: lane0-3 */
      gc8034: gc8034@37 {
          //Need to be consistent with the matching string in the driver
          compatible = "galaxycore,gc8034";
          status = "okay";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // sensor mclk Source configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          power-domains = <&power RK3568_PD_VI>;
          //sensor mclk pinctl set up
          pinctrl-names = "default";
          pinctrl-0 = <&cif_clk>;
          // resetPin assignment and effective level
          reset-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio4 RK_PB2 GPIO_ACTIVE_LOW>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "back";
          // moudle name
          rockchip,camera-module-name = "RK-CMK-8M-2-v1";
          // lens name
          rockchip,camera-module-lens-name = "CK8401";
          port {
              gc8034_out: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&dphy0_in>;
                  // csi2 dphy lane number，1lane is <1>, 4lane is <1 2 3 4>
                  data-lanes = <1 2 3 4>;
              };
          };
      };
      &csi2_dphy_hw {
         status = "okay";
      };
      &csi2_dphy0 {
          //csi2_dphy0 is not used simultaneously with csi2_dphy1/csi2_dphy2, mutually exclusive
          status = "okay";
          /*
           * dphy0 only used for full mode,
           * full mode and split mode are mutually exclusive
           */
          ports {
              #address-cells = <1>;
              #size-cells = <0>;
              port@0 {
                  reg = <0>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  dphy0_in: endpoint@1 {
                      reg = <1>;
                      // The port name of the sensor
                      remote-endpoint = <&gc8034_out>;
                      // csi2 dphy lane number
                      data-lanes = <1 2 3 4>;
                  };
              };
              port@1 {
                  reg = <1>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  dphy0_out: endpoint@1 {
                      reg = <1>;
                      // The port name of the isp
                      remote-endpoint = <&isp0_in>;
                  };
              };
          };
      };
  &rkisp {
      status = "okay";
  };
  &rkisp_mmu {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp0_in: endpoint@0 {
              reg = <0>;
              // The port name of csi2 dphy
              remote-endpoint = <&dphy0_out>;
          };
      };
  };
```

###### 10.1.1.1.2 Lien avec le VICAP {#101112-link-to-vicap}

**RV1126/RV1109 plate-forme**

Prenons l'exemple de mipi os04a10 4lane link vicap :

**Relation de lien: sensor-&gt;csi dphy-&gt;mipi csi host-&gt;vicap Points de configuration:**

les data-lanes doivent spécifier le nombre de voies utilisées, sinon elles ne seront pas reconnues comme de type mipi ;

dphy doit être lié au nœud hôte csi.

```text
  os04a10: os04a10@36 {
          // Need to be consistent with the matching string in the driver
          compatible = "ovti,os04a10";
          // sensor I2C device address, 7 bits
          reg = <0x36>;
          // sensor mclkSource configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //sensor mclk pinctlset up
          pinctrl-names = "rockchip,camera_default";
          pinctrl-0 = <&mipicsi_clk0>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "front";
          // module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // lens name
          rockchip,camera-module-lens-name = "M12-40IRC-4MP-F16";
          // ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&mipi_in_ucam0>;
                  // csi2 dphy lane number，1lane is <1>, 4lane is  <1 2 3 4>
                  data-lanes = <1 2 3 4>;
              };
          };
      };
  &csi_dphy0 {
      //csi2_dphy0 is not simultaneous use with csi2_dphy1/csi2_dphy2 , mutually exclusive
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&ucam_out0>;
                  // csi2 dphy lane number
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // csi2 host port name
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  // csi2 dphy port name
                  remote-endpoint = <&csidphy0_out>;
                  // csi2 host lane number
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // Port name on the vicap side
                  remote-endpoint = <&cif_mipi_in>;
                  // csi2 host lane number
                  data-lanes = <1 2 3 4>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          /* MIPI CSI-2 endpoint */
          cif_mipi_in: endpoint {
              // csi2 hostport name
              remote-endpoint = <&mipi_csi2_output>;
              // vicap lane number
              data-lanes = <1 2 3 4>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* sditf endpoint */
          mipi_lvds_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //mipi csi2 dphy lane number, consistent with sensor
              data-lanes = <1 2 3 4>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //Endpoint name of vicap sditf
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

**RK356X plate-forme**

Prenons l'exemple de gc5025 2lane reliant la voie2/la voie3 de rk3566 evb2 mipi csi2 dphy :

**Relation de lien: sensor-&gt;csi2 dphy-&gt;mipi csi host-&gt;vicap Points de configuration**

les data-lanes doivent spécifier le nombre de voies utilisées, sinon elles ne seront pas reconnues comme de type mipi ;

dphy doit être lié au nœud hôte csi;

Nécessité d'activer le noeud csi2 dphy hw.

```text
  /* split mode: lane:2/3 */
  gc5025: gc5025@37 {
          status = "okay";
          // Need to be consistent with the matching string in the driver
          compatible = "galaxycore,gc5025";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // sensor mclkSource configuration
          clocks = <&pmucru CLK_WIFI>;
          clock-names = "xvclk";
          //sensor mclk pinctlset up
          pinctrl-names = "default";
          pinctrl-0 = <&refclk_pins>;
          // resetPin assignment and effective level
          reset-gpios = <&gpio3 RK_PA5 GPIO_ACTIVE_LOW>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_LOW>;
          //sensor Related power domain enable
          power-domains = <&power RK3568_PD_VI>;
          /*power-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;*/
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "front";
          // module name
          rockchip,camera-module-name = "TongJu";
          // lens name
          rockchip,camera-module-lens-name = "CHT842-MD";
          port {
              gc5025_out: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&dphy2_in>;
                  // csi2 dphy lane name，2lane is <1 2>, 4lane is <1 2 3 4>
                  data-lanes = <1 2>;
              };
          };
  };
   &csi2_dphy_hw {
          status = "okay";
   };
  &csi2_dphy2 {
      //csi2_dphy0 is not used simultaneously with csi2_dphy1/csi2_dphy2, mutually
  exclusivee;can be used in parallel with csi2_dphy1
      status = "okay";
      /*
       * dphy2 only used for split mode,
       * can be used  concurrently  with dphy1
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&gc5025_out>;
                  // csi2 dphy lane name
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  // csi2 host port name
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  // csi2 dphy port name
                  remote-endpoint = <&dphy2_out>;
                  // csi2 host lane number
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // vicapport name
                  remote-endpoint = <&cif_mipi_in>;
                  // csi2 host lane number
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              // csi2 hostport name
              remote-endpoint = <&mipi_csi2_output>;
              // vicap lane number
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* MIPI CSI-2 endpoint */
          mipi_lvds_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //mipi csi2 dphy lane number，consistent with sensor
              data-lanes = <1 2>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //vicap mipi sditf port name
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

##### 10.1.1.2 Interface LVDS {#10112-lvds-interface}

###### 10.1.1.2.1 Lien avec le VICAP {#101121-link-to-vicap}

**RV1126/RV1109 plate-forme**

Prenons l'exemple de imx327 4lane, la relation de lien est la suivante :

**Relation de lien: points de configuration du capteur-&gt;csi dphy-&gt;vicap**

dphy n'a pas besoin de se connecter au nœud hôte du CSI, sinon il ne fera pas de données à recevoir;

les voies de données doivent préciser le nombre de voies utilisées, sinon elles ne permettront pas de recevoir de données;

Le type de bus doit être configuré à 3, sinon il ne sera pas reconnu comme une interface LVDS, ce qui entraîne une défaillance de l'établissement de liaison;

```text
  imx327: imx327@1a {
          // Need to be consistent with the matching string in the driver
          compatible = "sony,imx327";
          // sensor I2C device address, 7 bits
          reg = <0x1a>;
          // sensor mclkSource configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //sensor mclk pinctlset up
          pinctrl-names = "default";
          pinctrl-0 = <&mipicsi_clk0>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
          // resetPin assignment and effective level
          reset-gpios = <&gpio1 RK_PD5 GPIO_ACTIVE_HIGH>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "front";
          // module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // lens name
          rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
          // ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&mipi_in_ucam0>;
                  // lvds lane number，1lane is <1>, 4lane is <4>，must be specified
                  data-lanes = <4>;
                  // Type of lvds interface, must be specified
                  bus-type = <3>;
              };
          };
  };
  &csi_dphy0 {
      //csi2_dphy0 is not simultaneous use with csi2_dphy1/csi2_dphy2, mutually exclusive
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&ucam_out0>;
                  // lvds lane number，1lane is <1>, 4lane is <4>，must be specified
                  data-lanes = <4>;
                  // Type of lvds interface, must be specified
                  bus-type = <3>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // vicap liteport name
                  remote-endpoint = <&cif_lite_lvds_in>;
                  // lvds lane number，1lane is <1>, 4lane is <4>，must be specified
                  data-lanes = <4>;
                  // Type of lvds interface, must be specified
                  bus-type = <3>;
              };
          };
      };
  };
  &rkcif_lite_mipi_lvds {
      status = "okay";
      port {
          /* lvds endpoint */
          cif_lite_lvds_in: endpoint {
              // csi2 dphy port name
              remote-endpoint = <&csidphy0_out>;
              //csi2 dphy lvds lane name，1lane is <1>, 4lane is <4>，must be specified
              data-lanes = <4>;
              //Type of lvds interface, must be specified
              bus-type = <3>;
          };
      };
  };
  &rkcif_lite_sditf {
      status = "okay";
      port {
          /* lvds endpoint */
          lite_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //csi2 dphy lane number， consistent with sensor
              data-lanes = <4>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //lite vicap lvds sditf port name
                  remote-endpoint = <&lite_sditf>;
              };
          };
      };
  };
```

##### 10.1.1.3 Interface DVP {#10113-dvp-interface}

###### 10.1.1.3.1 Lien avec le VICAP {#101131-link-to-vicap}

Sur la plate-forme RV1126/RV1106/RK356X, la configuration dts de chaque interface associée de DVP est la même.

**BT601**

Prenons l'exemple de ar0230 BT601, la relation de lien est la suivante :

**Relation de lien: points de configuration du capteur-&gt;vicap**

hsync-active/vsync-active doit être configuré pour l'enregistrement asynchrone du cadre v412 afin d'identifier l'interface BT601, si elle n'est pas configurée, elle sera identifiée comme l'interface BT656;

pclk-sample/bus-width est facultatif ;

Dans l'interface g_mbus_config du pilote du capteur, la polarité valide du hsync-acitve/vsync-active/pclk- arive du capteur courant doit être indiquée par le drapeau, sinon les données ne seront pas reçues;

pinctrl doit être cité pour faire des iomux correspondants pour le gpio associé à BT601, sinon cela conduira à l'échec de recevoir des données;

L'exemple de code de l'interface g_mbus_config est le suivant :

```text
  static int ar0230_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
  {
      config->type = V4L2_MBUS_PARALLEL;
      config->flags = V4L2_MBUS_HSYNC_ACTIVE_HIGH |
              V4L2_MBUS_VSYNC_ACTIVE_HIGH |
              V4L2_MBUS_PCLK_SAMPLE_FALLING;
      return 0;
  }
```

L'exemple de configuration DTS est le suivant :

```text
  ar0230: ar0230@10 {
          // Need to be consistent with the matching string in the driver
          compatible = "aptina,ar0230";
          // sensor I2C device address, 7 bits
          reg = <0x10>;
          // sensor mclkSource configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          power-domains = <&power RV1126_PD_VI>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
          /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
          //Configure dvp related data pins and clock pins
          pinctrl-names = "default";
          pinctrl-0 = <&cifm0_dvp_ctl>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "back";
          // module name
          rockchip,camera-module-name = "CMK-OT0836-PT2";
          // lens name
          rockchip,camera-module-lens-name = "YT-2929";
          port {
              cam_para_out1: endpoint {
                  remote-endpoint = <&cif_para_in>;
              };
          };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          /* Parallel bus endpoint */
          cif_para_in: endpoint {
              //sensor port endpoint name
              remote-endpoint = <&cam_para_out1>;
              //Sensor configuration parameters
              bus-width = <12>;
              hsync-active = <1>;
              vsync-active = <1>;
              pclk-sample = <0>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      port {
          /* parallel endpoint */
          dvp_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //Sensor configuration parameters
              bus-width = <12>;
              hsync-active = <1>;
              vsync-active = <1>;
              pclk-sample = <0>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //dvp sditf port name
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

**BT656/BT1120**

L'utilisation DTS du BT656/BT1120 est la même.

Prenons ava fpga bt1120 comme exemple, la relation de lien est la suivante :

**Relation de lien: points de configuration du capteur-&gt;vicap**

Ne configurez pas hsync-active/vsync-active, sinon le framework v4l2 le reconnaîtra comme BT601 lors de l'enregistrement asynchrone ;

pclk-sample/bus-width est facultatif ;

Dans l'interface g_mbus_config du driver du capteur, la polarité valide du pclk-ative du capteur de courant doit être indiquée par le drapeau, sinon les données ne seront pas reçues ;

L'interface querystd dans v4l2_subdev_video_ops doit être implémentée, indiquant que l'interface actuelle est une interface ATSC, sinon les données ne seront pas reçues ;

pinctrl doit être cité afin d'effectuer l'iomux correspondant pour le gpio lié à bt656/bt1120, sinon cela entraînera un échec de réception des données.

L'exemple de code de l'interface g_mbus_config est le suivant :

```text
  static int avafpga_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
  {
      config->type = V4L2_MBUS_BT656;
      config->flags = V4L2_MBUS_PCLK_SAMPLE_RISING;
      return 0;
  }
```

Un exemple de l'interface querystd est le suivant :

```text
  static int avafpga_querystd(struct v4l2_subdev *sd, v4l2_std_id *std)
  {
      *std = V4L2_STD_ATSC;
      return 0;
  }
```

L'exemple de configuration dts est le suivant :

```text
  avafpga: avafpga@70 {
      // Need to be consistent with the matching string in the driver
      compatible = "ava,fpga";
      // sensor I2C device address, 7 bits
      reg = <0x10>;
      // sensor mclkSource configuration
      clocks = <&cru CLK_CIF_OUT>;
      clock-names = "xvclk";
      //sensor Related power domain enable
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // powerdownPin assignment and effective level
      power-domains = <&power RV1126_PD_VI>;
      pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
      /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
      //Configure dvp related data pins and clock pins
      pinctrl-names = "default";
      pinctrl-0 = <&cifm0_dvp_ctl>;
      // Module number, this number should not be repeated
      rockchip,camera-module-index = <0>;
      // Module orientation, there are "back" and "front"
      rockchip,camera-module-facing = "back";
      // module name
      rockchip,camera-module-name = "CMK-OT0836-PT2";
      // lens name
      rockchip,camera-module-lens-name = "YT-2929";
      port {
          cam_para_out2: endpoint {
              remote-endpoint = <&cif_para_in>;
          };
      };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          /* Parallel bus endpoint */
          cif_para_in: endpoint {
              //sensor port endpoint name
              remote-endpoint = <&cam_para_out2>;
              //Sensor configuration parameters，Optional
              bus-width = <16>;
              pclk-sample = <1>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      port {
          /* parallel endpoint */
          dvp_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              bus-width = <16>;
              pclk-sample = <1>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //dvp sditf port name
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

#### 10.1.2 Enregistrement multicapteurs {#1012-multi-sensor-registration}

Un seul FAI matériel virtualise plusieurs appareils et traite plusieurs données brutes de capteurs en multiplexage temporel.

Pour que rv1109/rv1126/rk356x vicap collecte des données brutes dvp ne puisse être stocké que dans un stockage non compact, le traitement ISP brut par défaut est stocké dans un stockage compact, pour les précautions du traitement dvp brut de données dans isp, veuillez vous référer à Comment configurer le format de stockage ISP/VICAP RAW.

#### 10.1.3 RV1126/RV1109 {#1013-rv1126rv1109}

**La relation de lien, isp0-&gt;ispp0 et isp1-&gt;ispp1 sont des configurations fixes RV1126.dtsi**

rv1109/rv1126 isp/ispp, jusqu'à 4 canaux peuvent être multiplexés si la bande passante le permet, vous pouvez ajouter rkisp_vir0~rkisp_vir4/rkispp_vir0~rkispp_vir4 à rv1126.dtsi par vous-même.

**Mipi dans isp ou cif dans isp est facultatif.**

rv1109/rv1126 prend en charge 2 interfaces physiques, chaque phy peut être réutilisé comme mipi/lvds, et supporte jusqu'à 4 voies rv1109/rv1126 prend en charge 1 interface dvp, prend en charge BT601/BT656/BT1120 ISP: prend en charge l'entrée mipi ou dvp, mipi/dvp ne peut pas fonctionner en même temps Vicap: prend en charge mipi/lvds/dvp, mipi/lvds est multiplexé, ne peut pas être utilisé en même temps, dvp peut être utilisé en même temps que l'ancien. vicap lite: prend en charge uniquement lvds Grâce à la compréhension de la configuration matérielle ci-dessus, rv1109/rv1126 prend actuellement en charge jusqu'à 3 capteurs bruts dans le traitement de l'isp.

##### 10.1.3.1 Double caméra dans le traitement des ISP {#10131-double-camera-into-isp-processing}

**sensor0(mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 sensor1(mipi)-&gt;csi_dphy1Z-&gt;isp1-&gt;ispp1**

Exemple de référence arch/arm/boot/dts/RV1109-evb-ddr3-v12-facial-gate.dts gc2053-&gt;csi_dphy0-&gt;csi2-&gt;cif-&gt;isp1-&gt;ispp1 ov2718-&gt;csi_dphy1-&gt;isp0-&gt;ispp0 La configuration suivante est très importante pour différentes résolutions

```dts
&rkispp {
     status = "okay";
     /* the max input w h and fps of mulit sensor */
     max-input = <2688 1520 30>;//Take the maximum width and height and frame rate of different sensors
};
```

##### 10.1.3.2 Trois caméras en traitement d'ips {#10132-three-camera-into-isp-processing}

capteur0(mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 capteur1(mipi)-&gt;csi_dphy1Z-&gt;isp1-&gt;ispp1 capteur2(DVP)-&gt;vicap-&gt;isp2-&gt;ispp2

ou

capteur0(mipi)-&gt;csi_dphy0-&gt;csi2-&gt;vicap-&gt;isp0-&gt;ispp0 capteur1(lvds)-&gt;csi_dphy1-&gt;vicap lite-&gt;isp1-&gt;ispp1 capteur2(DVP)-&gt;vicap-&gt;isp2-&gt;ispp2

Par exemple: bf2253-0(mipi)-&gt;dphy0-&gt;csi2-&gt;vicap(mipi)-&gt;isp0-&gt;ispp0 bf2253-1(mipi)-&gt;dphy1-&gt;isp1-&gt;ispp1 gc1054(dvp)-&gt;vicap(dvp)-&gt;isp2-&gt;ispp2

```text
  &i2c1 {
      status = "okay";
      clock-frequency = <400000>;
      gc1054: gc1054@21 {
              compatible = "galaxycore,gc1054";
              reg = <0x21>;
              clocks = <&cru CLK_CIF_OUT>;
              clock-names = "xvclk";
              power-domains = <&power RV1126_PD_VI>;
              pwdn-gpios  = <&gpio3 RK_PA5 GPIO_ACTIVE_HIGH>;
              reset-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
              rockchip,grf = <&grf>;
              pinctrl-names = "default";
              pinctrl-0 = <&cifm0_dvp_ctl>;
              rockchip,camera-module-index = <0>;
              rockchip,camera-module-facing = "back";
              rockchip,camera-module-name = "GC1054_B";
              rockchip,camera-module-lens-name = "GC1054_LEN";
              port {
                      cam_para_out1: endpoint {
                      remote-endpoint = <&cif_para_in>;
                          bus-width = <10>;
                          hsync-active = <1>;
                          vsync-active = <1>;
              };
          };
      };
      bf2253_isp0: bf2253_isp0@6d {
            compatible = "ovti,bf2253_isp0";
            reg = <0x6d>;
            clocks = <&cru CLK_MIPICSI_OUT>;
            clock-names = "xvclk";
            power-domains = <&power RV1126_PD_VI>;
            pinctrl-names = "rockchip,camera_default";
            pinctrl-0   = <&mipicsi_clk0>;
            power-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
            pwdn-gpios  = <&gpio1 RK_PD4 GPIO_ACTIVE_LOW>;
            reset-gpios = <&gpio1 RK_PD5 GPIO_ACTIVE_HIGH>;
            avdd-supply  = <&vcc_3v3>;
            dovdd-supply = <&vcc_1v8>;
            dvdd-supply  = <&vcc_1v8>;
            rockchip,camera-module-index = <1>;
            rockchip,camera-module-facing = "front";
            rockchip,camera-module-name = "LA6110PA";
            rockchip,camera-module-lens-name = "YM6011P";
            port {
                cam_out1: endpoint {
                      remote-endpoint = <&mipi_in_ucam>;
                      data-lanes = <1>;
                  };
            };
       };
  };
  &i2c3 {
      status = "okay";
      clock-frequency = <400000>;
      pinctrl-names = "default";
      pinctrl-0 = <&i2c3m2_xfer>;
      bf2253_isp1: bf2253_isp1@6d {
            compatible = "ovti,bf2253_isp1";
            reg = <0x6d>;
            clocks = <&cru CLK_MIPICSI_OUT>;
            clock-names = "xvclk";
            power-domains = <&power RV1126_PD_VI>;
            pinctrl-names = "rockchip,camera_default";
            //pinctrl-names = "rockchip,camera_sleep";
            pinctrl-0 = <&mipicsi_clk1>;
            power-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
            pwdn-gpios  = <&gpio3 RK_PA4 GPIO_ACTIVE_LOW>;
            reset-gpios = <&gpio2 RK_PA0 GPIO_ACTIVE_HIGH>;
            avdd-supply  = <&vcc_3v3>;
            dovdd-supply = <&vcc_1v8>;
            dvdd-supply  = <&vcc_1v8>;
            rockchip,camera-module-index = <2>;
            rockchip,camera-module-facing = "front";
            rockchip,camera-module-name = "LA6110PA";
            rockchip,camera-module-lens-name = "YM6011P";
            port {
                 cam_out0: endpoint {
                     remote-endpoint = <&csi_dphy1_input>;
                     data-lanes = <1>;
                 };
            };
       };
  };
  &csi_dphy0 {
      status = "okay";
      ports {
          port@0 {
              mipi_in_ucam: endpoint@1 {
                  remote-endpoint = <&cam_out1>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              csi_dphy0_out: endpoint@0 {
                  remote-endpoint = <&mipi_csi2_input>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &csi_dphy1 {
      status = "okay";
      ports {
          port@0 {
              csi_dphy1_input: endpoint@1 {
                  remote-endpoint = <&cam_out0>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              csi_dphy1_output: endpoint@0 {
                  remote-endpoint = <&isp_in1>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          port@0 {
              mipi_csi2_input: endpoint@1 {
                  remote-endpoint = <&csi_dphy0_out>;
                  data-lanes = <1>;
              };
          };
          port@1 {
              mipi_csi2_output: endpoint@0 {
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          lvds_sditf: endpoint {
              remote-endpoint = <&isp_in0>;
              data-lanes = <1>;
          };
      };
  };
  &rkcif_dvp {
          status = "okay";
          //iommus = <&rkcif_mmu>;
          ///delete-property/ memory-region;
          port {
                  /* Parallel bus endpoint */
                  cif_para_in: endpoint {
                          remote-endpoint = <&cam_para_out1>;
                          bus-width = <8>;
                          hsync-active = <1>;
                          vsync-active = <1>;
                  };
          };
  };
  &rkcif_dvp_sditf {
          status = "okay";
          port {
                  /* Parallel bus endpoint */
          dvp_sditf: endpoint {
                          remote-endpoint = <&isp_in2>;
                  };
          };
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in0: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&lvds_sditf>;
              };
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in1: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&csi_dphy1_output>;
              };
          };
      };
  };
  &rkisp_vir2 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in2: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
  &rkispp_vir0 {
      status = "okay";
  };
  &rkispp_vir1 {
      status = "okay";
  };
  &rkispp_vir2 {
          status = "okay";
  };
  &rkcif {
          status = "okay";
  };
  rkisp: rkisp@ffb50000 {
      status = "okay";
  };
  &rkispp {
      status = "okay";
      max-input = <1600 1200 30>;
      memory-region = <&isp_reserved>;
      /* the max input w h and fps of mulit sensor */
  };
   rkcif_mmu: iommu@ffae0800{
      status = "disabled";
  };
   rkisp_mmu: iommu@ffb51a00 {
      status = "disabled";
  };
  &rkispp_mmu {
      status = "disabled";
  };
```

#### 10.1.4 RK3566/RK3568 {#1014-rk3566rk3568}

rk356x isp, jusqu'à 4 canaux peuvent être multiplexés si la bande passante le permet, vous pouvez ajouter rkisp_vir0~rkisp_vir4 dans rk3568.dtsi par vous-même.

**Mipi dans isp ou cif dans isp est facultatif.**

rk356x prend en charge 1 interface physique 4lane, cette phy peut être divisée en 2 prises de contact rk356x 2lane phy rk356x prend en charge 1 interface dvp, prend en charge BT601/BT656/BT1120 ISP prend en charge mipi ou dvp entrée: mipi/dvp ne peut choisir que 1 de 2 et ne peut pas fonctionner en même temps vicap prend en charge mipi/dvp: mipi et dvp peuvent être utilisés en même temps Grâce à la compréhension de la configuration matérielle ci-dessus, rk356x prend actuellement en charge jusqu'à 3 capteurs bruts pour entrer dans le traitement isp

##### 10.1.4.1 Double caméra dans le traitement des ISP: {#10141-double-camera-into-isp-processing}

E.g:

ov5695-&gt;dphy1-&gt;isp_vir0

gc5025-&gt;dphy2-&gt;csi2-&gt;vicap-&gt;isp_vir1

```text
  ov5695: ov5695@36 {
          status = "okay";
          ...
          port {
              ov5695_out: endpoint {
                  remote-endpoint = <&dphy1_in>;
                  data-lanes = <1 2>;
              };
          };
  };
  gc5025: gc5025@37 {
          status = "okay";
          ...
          port {
              gc5025_out: endpoint {
                  remote-endpoint = <&dphy2_in>;
                  data-lanes = <1 2>;
              };
          };
  };
   &csi2_dphy_hw {
          status = "okay";
   };
  &csi2_dphy1 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&ov5695_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&isp0_in>;
              };
          };
      };
  };
  &csi2_dphy2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&gc5025_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&dphy2_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          mipi_lvds_sditf: endpoint {
              remote-endpoint = <&isp1_in>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkisp {
      status = "okay";
      /* the max input w h and fps of mulit sensor */
      max-input = <2592 1944 30>;
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_in: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&dphy1_out>;
              };
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp1_in: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

##### 10.1.4.2 Trois caméras dans le traitement des ISP {#10142-three-camera-into-isp-processing}

Par exemple: gc2053(mipi)-&gt;dphy1-&gt;isp0 sc1330(dvp)-&gt;vicap(dvp)-&gt;isp1 ov5695(mipi)-&gt;dphy2-&gt;csi2-&gt;vicap(mipi)-&gt;isp2

```text
  &i2c2 {
      status = "okay";
      pinctrl-0 = <&i2c2m1_xfer>;
      /* split mode: lane0/1 */
      gc2053: gc2053@37 {
          status = "okay";
          compatible = "galaxycore,gc2053";
          reg = <0x37>;
          clocks = <&cru CLK_CAM0_OUT>;
          clock-names = "xvclk";
          /* Set pinctl of xvclk in &pinctl */
          power-domains = <&power RK3568_PD_VI>;
          reset-gpios = <&gpio4 RK_PB1 GPIO_ACTIVE_LOW>;
          pwdn-gpios = <&gpio3 RK_PD0 GPIO_ACTIVE_LOW>;
          /*power-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;*/
          rockchip,camera-module-index = <0>;
          rockchip,camera-module-facing = "front";
          rockchip,camera-module-name = "rgbd";
          rockchip,camera-module-lens-name = "Optics";
          port {
              gc2053_out: endpoint {
                  remote-endpoint = <&dphy1_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &i2c3 {
      status = "okay";
      pinctrl-0 = <&i2c3m0_xfer>;
      sc1330: sc1330@32 {
          status = "okay";
          compatible = "smartsens,sc1330";
          reg = <0x32>;
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          power-domains = <&power RK3568_PD_VI>;
          pinctrl-names = "default";
          /* conflict with gmac1m1_rgmii_pins & cif_clk*/
          pinctrl-0 = <&cif_clk &cif_dvp_clk &cif_dvp_bus10>;
          /*avdd-supply = <&vcc2v8_dvp>;*/
          /*dovdd-supply = <&vcc1v8_dvp>;*/
          /*dvdd-supply = <&vcc1v8_dvp>;*/
          reset-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_LOW>;
          pwdn-gpios = <&gpio3 RK_PC7 GPIO_ACTIVE_LOW>;
          rockchip,camera-module-index = <2>;
          rockchip,camera-module-facing = "back";
          rockchip,camera-module-name = "default";
          rockchip,camera-module-lens-name = "default";
          port {
              sc1330_out: endpoint {
                  remote-endpoint = <&dvp_in_bcam>;
              };
          };
      };
  };
  &i2c4 {
      status = "okay";
      pinctrl-0 = <&i2c4m0_xfer>;
      clock-frequency = <1000000>;
      /* split mode: lane:2/3 */
      ov5695: ov5695@36 {
                  status = "okay";
                  compatible = "ovti,ov5695";
                  reg = <0x36>;
                  clocks = <&cru CLK_CAM0_OUT>;
                  clock-names = "xvclk";
                  power-domains = <&power RK3568_PD_VI>;
                  pinctrl-names = "default";
                  pinctrl-0 = <&cif_clk>;
                  reset-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_HIGH>;
                  pwdn-gpios = <&gpio4 RK_PC6 GPIO_ACTIVE_HIGH>;
                  rockchip,camera-module-index = <1>;
                  rockchip,camera-module-facing = "front";
                  rockchip,camera-module-name = "TongJu";
                  rockchip,camera-module-lens-name = "CHT842-MD";
                  port {
                          ov5695_out: endpoint {
                                  remote-endpoint = <&dphy2_in>;
                                  data-lanes = <1 2>;
                          };
                  };
      };
  };
  &csi2_dphy_hw {
      status = "okay";
  };
  &csi2_dphy1 {
      status = "okay";
      /*
       * dphy1 only used for split mode,
       * can be used  concurrently  with dphy2
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&gc2053_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&isp0_in>;
              };
          };
      };
  };
  &csi2_dphy2 {
      status = "okay";
      /*
       * dphy2 only used for split mode,
       * can be used  concurrently  with dphy1
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&ov5695_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&dphy2_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif {
      status = "okay";
  };
  &rkcif_mmu {
      status = "okay";
  };
  &rkcif_mipi_lvds {
      status = "okay";
      /* csi2 link to rkcif, using rkcif to capture stream */
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          mipi_lvds_sditf: endpoint {
              remote-endpoint = <&isp2_in>;
          };
      };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          dvp_in_bcam: endpoint {
              remote-endpoint = <&sc1330_out>;
              bus-width = <10>;
              vsync-active = <0>;
              hsync-active = <1>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      /* parallel endpoint */
      port {
          dvp_sditf: endpoint {
              remote-endpoint = <&isp1_in>;
              bus-width = <10>;
              pclk-sample = <1>;
          };
      };
  };
  &rkisp {
      status = "okay";
      /* the max input w h and fps of mulit sensor */
      max-input = <1920 1080 30>;
  };
  &rkisp_mmu {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp0_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&dphy1_out>;
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp1_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&dvp_sditf>;
          };
      };
  };
  &rkisp_vir2 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp2_in: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&mipi_lvds_sditf>;
          };
      };
  };
```

### 10.2 Description du pilote du SIC {#102-cis-driver-description}

Le capteur de caméra utilise I2C pour interagir avec l'hôte. Le pilote du capteur est actuellement implémenté conformément au pilote de périphérique I2C. Le pilote du capteur utilise également la méthode subdev v4l2 pour interagir avec le pilote hôte.

#### 10.2.1 Brève description du type de données {#1021-brief-description-of-data-type}

##### 10.2.1.1 structure i2c_driver {#10211-struct-i2c_driver}

[Description]

Définir les informations du pilote de périphérique i2c

[Définition]

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p113, table unit 594 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote de modèle de périphérique contient principalement le nom du pilote et le of_match_table qui correspond au dispositif enregistré par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Liste des périphériques I2C pris en charge par ce pilote Si le noyau n'utilise pas les périphériques enregistrés of_match_table et dts pour la correspondance, le noyau utilise cette table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  #if IS_ENABLED(CONFIG_OF)
  static const struct of_device_id os04a10_of_match[] = {
      { .compatible = "ovti,os04a10" },
      {},
  };
  MODULE_DEVICE_TABLE(of, os04a10_of_match);
  #endif
  static const struct i2c_device_id os04a10_match_id[] = {
      { "ovti,os04a10", 0 },
      { },
  };
  static struct i2c_driver os04a10_i2c_driver = {
      .driver = {
          .name = OS04A10_NAME,
          .pm = &os04a10_pm_ops,
          .of_match_table = of_match_ptr(os04a10_of_match),
      },
      .probe      = &os04a10_probe,
      .remove     = &os04a10_remove,
      .id_table   = os04a10_match_id,
  };
  static int __init sensor_mod_init(void)
  {
      return i2c_add_driver(&os04a10_i2c_driver);
  }
  static void __exit sensor_mod_exit(void)
  {
      i2c_del_driver(&os04a10_i2c_driver);
  }
  device_initcall_sync(sensor_mod_init);
  module_exit(sensor_mod_exit);
```

##### 10.2.1.2 Structure v4l2_subdev_ops {#10212-struct-v4l2_subdev_ops}

[Description]

Définissez les rappels opérationnels pour les sous-développeurs.

[définition]

```text
  struct v4l2_subdev_ops {
      const struct v4l2_subdev_core_ops   *core;
      ……
      const struct v4l2_subdev_video_ops  *video;
      ……
      const struct v4l2_subdev_pad_ops    *pad;
  };
```

[Membre clé]

<!-- Source: English PDF p114, table unit 604 -->

| Nom du membre | Descriptif |
| --- | --- |
| .core | Définir les rappels des opérations principales pour les sous-développeurs |
| .vidéo | Rappels utilisés lorsque le périphérique v4l a été ouvert en mode vidéo. |
| .pad | opérations au niveau du pad v4l2-subdev |

[Exemple]

```text
  static const struct v4l2_subdev_ops os04a10_subdev_ops = {
      .core   = &os04a10_core_ops,
      .video  = &os04a10_video_ops,
      .pad    = &os04a10_pad_ops,
  };
```

##### 10.2.1.3 struct v4l2_subdev_core_ops {#10213-struct-v4l2_subdev_core_ops}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      int (*s_power)(struct v4l2_subdev *sd, int on);
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
          unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p115, table unit 613 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_power | met le sous-appareil en mode économie d'énergie (en == 0) ou en mode fonctionnement normal (en == 1). |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops os04a10_core_ops = {
      .s_power = os04a10_s_power,
      .ioctl = os04a10_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = os04a10_compat_ioctl32,
  #endif
  };
```

À l'heure actuelle, l'ioctl privé suivant est utilisé pour réaliser la requête d'informations sur le module et le paramètre de requête d'informations OTP

<!-- Source: English PDF p116, table unit 617 -->

| Ioctl privé | descriptif |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | Obtenez des informations sur le module, consultez la structure rkmodule_inf; |
| RKMODULE_AWB_CFG | Fonction de compensation du capteur de commutation pour AWB; si le module ne brûle pas la valeur AWB dorée, vous pouvez le définir ici; pour plus de détails, veuillez consulter rkmodule struct awb_cfg; |
| RKMODULE_LSC_CFG | Fonction de compensation du capteur de commutation pour LSC; référence à la structure rkmodule_lsc_cfg; |
| PREISP_CMD_SET_HDRAE_EXP | Contient l'exposition au HDR, la structure de référence détaillée preisp_hdrae_exp_s |
| RKMODULE_SET_HDR_CFG | Réglez le mode HDR pour basculer entre les modes normal et HDR. Nécessité de conduire pour s'adapter aux groupes d'informations de configuration normaux et HDR 2, veuillez consulter la structure rkmodule_hdr_cfg pour plus de détails |
| RKMODULE_GET_HDR_CFG | Pour obtenir le mode HDR actuel, veuillez consulter la structure rkmodule_hdr_cfg pour plus de détails. |
| RKMODULE_SET_CONVERSION_GAIN | Régler le gain de conversion du mode linéaire, comme le capteur imx347, os04a10 avec fonction gain de conversion, si le capteur ne supporte pas le gain de conversion, il peut ne pas être implémenté |

##### 10.2.1.4 Structure v4l2_subdev_video_ops {#10214-struct-v4l2_subdev_video_ops}

[Description]

Rappels utilisés lorsque le périphérique v4l a été ouvert en mode vidéo.

[Définition]

```text
  struct v4l2_subdev_video_ops {
      ……
      int (*s_stream)(struct v4l2_subdev *sd, int enable);
      ……
      int (*g_frame_interval)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_frame_interval *interval);
      int (*g_mbus_config)(struct v4l2_subdev *sd,
                 struct v4l2_mbus_config *cfg);
   ……
  };
```

[Membre clé]

<!-- Source: English PDF p117, table unit 624 -->

| Nom du membre | Descriptif |
| --- | --- |
| .g_frame_interval | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_G_FRAME_INTERVAL |
| .s_stream | utilisé pour informer le pilote qu'un flux vidéo va démarrer ou s'est arrêté |
| .g_mbus_config | obtenir les configurations Mediabus prises en charge |

[Exemple]

```text
  static const struct v4l2_subdev_video_ops os04a10_video_ops = {
      .s_stream = os04a10_s_stream,
      .g_frame_interval = os04a10_g_frame_interval,
      .g_mbus_config = os04a10_g_mbus_config,
  };
```

##### 10.2.1.5 struct v4l2_subdev_pad_ops {#10215-struct-v4l2_subdev_pad_ops}

[Description]

opérations au niveau du pad v4l2-subdev

[Définition]

```text
  struct v4l2_subdev_pad_ops {
      ……
      int (*enum_mbus_code)(struct v4l2_subdev *sd,
                 struct v4l2_subdev_pad_config *cfg,
                 struct v4l2_subdev_mbus_code_enum *code);
      int (*enum_frame_size)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_frame_size_enum *fse);
      int (*get_fmt)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_format *format);
      int (*set_fmt)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_format *format);
      int (*enum_frame_interval)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_frame_interval_enum *fie);
      int (*get_selection)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_selection *sel);
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p118, table unit 633 -->

| Nom du membre | Descriptif |
| --- | --- |
| . enum_mbus_code | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_ENUM_MBUS_CODE. |
| . enum_frame_size | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_ENUM_FRAME_SIZE. |
| .s_fmt | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_S_FMT. |
| .g_fmt | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_G_FMT |
| .enum_frame_interval | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_ENUM_FRAME_INTERVAL(). |
| .get_selection | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_G_SELECTION(). |

[Exemple]

```text
  static const struct v4l2_subdev_pad_ops os04a10_pad_ops = {
      .enum_mbus_code = os04a10_enum_mbus_code,
      .enum_frame_size = os04a10_enum_frame_sizes,
      .enum_frame_interval = os04a10_enum_frame_interval,
      .get_fmt = os04a10_get_fmt,
      .set_fmt = os04a10_set_fmt,
  };
```

##### 10.2.1.6 struct v4l2_ctrl_ops {#10216-struct-v4l2_ctrl_ops}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p118, table unit 642 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_ctrl | définit réellement la nouvelle valeur de contrôle. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops os04a10_ctrl_ops = {
      .s_ctrl = os04a10_set_ctrl,
  };
```

Le pilote RKISP nécessite l'utilisation de contrôles utilisateur fournis par le framework. Le pilote du capteur de caméra doit implémenter les fonctions de contrôle suivantes, reportez-vous à la liste de contrôles 1 du pilote CIS V4L2.

##### 10.2.1.7 struct xxxx_mode {#10217-struct-xxxx_mode}

[Description]

Le capteur peut prendre en charge les informations de chaque mode.

Cette structure est souvent visible dans le pilote du capteur, bien qu'elle ne soit pas requise par la norme v4l2.

[Définition]

```text
  struct xxxx_mode {
      u32 bus_fmt;
      u32 width;
      u32 height;
      struct v4l2_fract max_fps;
      u32 hts_def;
      u32 vts_def;
      u32 exp_def;
      const struct regval *reg_list;
      u32 hdr_mode;
      u32 vc[PAD_MAX];
  };
```

[Membre clé]

<!-- Source: English PDF p119, table unit 653 -->

| Nom du membre | Descriptif |
| --- | --- |
| .bus_fmt | Format de sortie du capteur, référence table MEDIA_BUS_FMT |
| .largeur | La largeur d'image effective, qui doit être compatible avec la sortie de largeur du capteur actuellement configuré |
| .hauteur | La hauteur d'image effective, qui doit être compatible avec la sortie en hauteur du capteur actuellement configuré |
| .max_fps | Image FPS, le dénominateur/numérateur est fps |
| hts_def | HTS par défaut, qui correspond à la largeur effective de l'image + HBLANK |
| vts_def | VTS par défaut, qui est la hauteur effective de l'image + VBLANK |
| exp_def | Temps d'exposition par défaut |
| *reg_list | Liste d'inscription |
| .hdr_mode | Mode de travail du capteur, mode linéaire de support, synthèse à deux images HDR, synthèse à trois images HDR |
| .vc[PAD_MAX] | Configurer le canal MIPI VC |

[Exemple]

```text
   enum os04a10_max_pad {
      PAD0, /* link to isp */
      PAD1, /* link to csi rawwr0 | hdr x2:L x3:M */
      PAD2, /* link to csi rawwr1 | hdr    x3:L */
      PAD3, /* link to csi rawwr2 | hdr x2:M x3:S */
      PAD_MAX,
  };
  static const struct os04a10_mode supported_modes[] = {
      {
          .bus_fmt = MEDIA_BUS_FMT_SBGGR12_1X12,
          .width = 2688,
          .height = 1520,
          .max_fps = {
              .numerator = 10000,
              .denominator = 300372,
          },
          .exp_def = 0x0240,
          .hts_def = 0x05c4 * 2,
          .vts_def = 0x0984,
          .reg_list = os04a10_linear12bit_2688x1520_regs,
          .hdr_mode = NO_HDR,
          .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0,
      }, {
          .bus_fmt = MEDIA_BUS_FMT_SBGGR12_1X12,
          .width = 2688,
          .height = 1520,
          .max_fps = {
              .numerator = 10000,
              .denominator = 225000,
          },
          .exp_def = 0x0240,
          .hts_def = 0x05c4 * 2,
          .vts_def = 0x0658,
          .reg_list = os04a10_hdr12bit_2688x1520_regs,
          .hdr_mode = HDR_X2,
          .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_1,
          .vc[PAD1] = V4L2_MBUS_CSI2_CHANNEL_0,//L->csi wr0
          .vc[PAD2] = V4L2_MBUS_CSI2_CHANNEL_1,
          .vc[PAD3] = V4L2_MBUS_CSI2_CHANNEL_1,//M->csi wr2
      },
  };
```

##### 10.2.1.8 Structure v4l2_mbus_framefmt {#10218-struct-v4l2_mbus_framefmt}

[Description]

format de trame sur le bus multimédia

[Définition]

```text
  struct v4l2_mbus_framefmt {
      __u32           width;
      __u32           height;
      __u32           code;
      __u32           field;
      __u32           colorspace;
      __u16           ycbcr_enc;
      __u16           quantization;
      __u16           xfer_func;
      __u16           reserved[11];
  };
```

[Membre clé]

<!-- Source: English PDF p121, table unit 663 -->

| Nom du membre | Descriptif |
| --- | --- |
| largeur | Largeur du cadre |
| hauteur | Hauteur du cadre |
| coder | Référence à la table MEDIA_BUS_FMT |
| champ | V4L2_FIELD_NONE: Mode de sortie du cadre V4L2_FIELD_INTERLACED: Mode de sortie du champ |

[Exemple]

##### 10.2.1.9 Structure rkmodule_base_inf {#10219-struct-rkmodule_base_inf}

[Description]

Informations de base sur le module, la couche supérieure utilise ces informations pour correspondre au QI

[Définition]

```text
  struct rkmodule_base_inf {
      char sensor[RKMODULE_NAME_LEN];
      char module[RKMODULE_NAME_LEN];
      char lens[RKMODULE_NAME_LEN];
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p121, table unit 671 -->

| Nom du membre | Descriptif |
| --- | --- |
| capteur | nom du capteur, obtenu à partir du pilote du capteur |
| modules | nom du module, obtenu à partir de la configuration DTS, soumis aux données du module |
| lentille | Nom de l'objectif, obtenu à partir de la configuration DTS, soumis aux données du module |

[Exemple]

##### 10.2.1.10 struct rkmodule_fac_inf {#102110-struct-rkmodule_fac_inf}

[Description]

Informations d'usine du module OTP

[Définition]

```text
  struct rkmodule_fac_inf {
      __u32 flag;
      char module[RKMODULE_NAME_LEN];
      char lens[RKMODULE_NAME_LEN];
      __u32 year;
      __u32 month;
      __u32 day;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p122, table unit 679 -->

| Nom du membre | Descriptif |
| --- | --- |
| drapeau | Si les informations du groupe sont valides ou non |
| modules | nom du module, obtenir le numéro de l'OTP, obtenir le nom du module à partir du numéro |
| lentille | Nom de l'objectif, obtenez le numéro d'OTP, obtenez le nom de l'objectif à partir du numéro |
| année | Année de production, comme 12 pour 2012 |
| mois | Mois de production |
| jour | Date de fabrication |

[Exemple]

##### 10.2.1.11 Structure rkmodule_awb_inf {#102111-struct-rkmodule_awb_inf}

[Description]

Informations de mesure du module OTP awb

[Définition]

```text
  struct rkmodule_awb_inf {
      __u32 flag;
      __u32 r_value;
      __u32 b_value;
      __u32 gr_value;
      __u32 gb_value;
      __u32 golden_r_value;
      __u32 golden_b_value;
      __u32 golden_gr_value;
      __u32 golden_gb_value;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p123, table unit 687 -->

| Nom du membre | Descriptif |
| --- | --- |
| drapeau | Si les informations du groupe sont valides ou non |
| r_value | Informations de mesure AWB R du module actuel |
| b_value | Informations de mesure AWB B du module actuel |
| gr_value | Informations de mesure AWB GR du module actuel |
| gb_value | Informations de mesure AWB GB du module actuel |
| golden_r_value | Informations de mesure AWB R d'un module type, si ce n'est pas programmé, réglé à 0 |
| golden_b_value | Informations de mesure AWB B d'un module type, si ce n'est pas programmé, réglé à 0 |
| golden_gr_value | Informations de mesure AWB GR d'un module type, si elle n'est pas programmée, réglé à 0 |
| golden_gb_value | Informations de mesure AWB GB d'un module type, si elle n'est pas programmée, réglé à 0 |

[Exemple]

##### 10.2.1.12 struct rkmodule_lsc_inf {#102112-struct-rkmodule_lsc_inf}

[Description]

Informations de mesure du module OTP lsc

[Définition]

```text
  struct rkmodule_lsc_inf {
      __u32 flag;
      __u16 lsc_w;
      __u16 lsc_h;
      __u16 decimal_bits;
      __u16 lsc_r[RKMODULE_LSCDATA_LEN];
      __u16 lsc_b[RKMODULE_LSCDATA_LEN];
      __u16 lsc_gr[RKMODULE_LSCDATA_LEN];
      __u16 lsc_gb[RKMODULE_LSCDATA_LEN];
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p124, table unit 695 -->

| Nom du membre | Descriptif |
| --- | --- |
| drapeau | Si les informations du groupe sont valides ou non |
| lsc_w | La largeur réelle de la table lsc |
| lsc_h | hauteur réelle de la table lsc |
| decimal_bits | Le nombre de décimales des informations de mesure lsc, si elles ne sont pas disponibles, le fixe à 0 |
| lsc_r | informations de mesure lsc r |
| lsc_b | informations de mesure lsc b |
| lsc_gr | informations sur la mesure lsc gr |
| lsc_gb | informations de mesure lsc gb |

[Exemple]

##### 10.2.1.13 struct rkmodule_af_inf {#102113-struct-rkmodule_af_inf}

[Description]

Module OTP af informations de mesure

[Définition]

```text
  struct rkmodule_af_inf {
      __u32 flag; // Whether this group of information is a valid flag
      __u32 vcm_start; // vcm start current
      __u32 vcm_end; // vcm termination current
      __u32 vcm_dir; // vcm measurement direction
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p124, table unit 703 -->

| Nom du membre | Descriptif |
| --- | --- |
| drapeau | Si les informations du groupe sont valides ou non |
| vcm_start | vcm démarrer le courant |
| vcm_end | courant de fin vcm |
| vcm_dir | direction de détermination du vcm |

[Exemple]

##### 10.2.1.14 struct rkmodule_inf {#102114-struct-rkmodule_inf}

[Description]

Informations sur les modules

[Définition]

```text
  struct rkmodule_inf {
      struct rkmodule_base_inf base;
      struct rkmodule_fac_inf fac;
      struct rkmodule_awb_inf awb;
      struct rkmodule_lsc_inf lsc;
      struct rkmodule_af_inf af;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p125, table unit 711 -->

| Nom du membre | Descriptif |
| --- | --- |
| base | Informations de base sur les modules |
| fac | Informations sur l'usine du module OTP |
| awb | Informations de mesure du module OTP awb |
| lsc | Informations de mesure du module OTP lsc |
| un | Module OTP af informations de mesure |

[Exemple]

##### 10.2.1.15 struct rkmodule_awb_cfg {#102115-struct-rkmodule_awb_cfg}

[Description]

Informations de configuration du module OTP awb

[Définition]

```text
  struct rkmodule_awb_cfg {
      __u32 enable;
      __u32 golden_r_value;
      __u32 golden_b_value;
      __u32 golden_gr_value;
      __u32 golden_gb_value;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p126, table unit 719 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | Identifie si la correction awb est activée |
| golden_r_value | Informations de mesure AWB R d'un module typique |
| golden_b_value | Informations de mesure AWB B d'un module typique |
| golden_gr_value | Informations de mesure AWB GR d'un module typique |
| golden_gb_value | Informations de mesure AWB GB d'un module typique |

[Exemple]

##### 10.2.1.16 struct rkmodule_lsc_cfg {#102116-struct-rkmodule_lsc_cfg}

[Description]

Informations de configuration du module OTP lsc

[Définition]

```text
  struct rkmodule_lsc_cfg {
      __u32 enable;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p126, table unit 727 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | Identifie si la correction lsc est activée |

[Exemple]

##### 10.2.1.17 struct rkmodule_hdr_cfg {#102117-struct-rkmodule_hdr_cfg}

[Description]

informations de configuration hdr

[Définition]

```text
  struct rkmodule_hdr_cfg {
      __u32 hdr_mode;
      struct rkmodule_hdr_esp esp;
  } __attribute__ ((packed));
  struct rkmodule_hdr_esp {
      enum hdr_esp_mode mode;
      union {
          struct {
              __u32 padnum;
              __u32 padpix;
          } lcnt;
          struct {
              __u32 efpix;
              __u32 obpix;
          } idcd;
      } val;
  };
```

[Membre clé]

<!-- Source: English PDF p127, table unit 736 -->

| Nom du membre | Descriptif |
| --- | --- |
| hdr_mode | NO_HDR=0 //mode normal HDR_X2=5 //hdr 2 mode image HDR_X3=6 //hdr 3 mode image |
| structure rkmodule_hdr_esp | mode spécial hdr |
| enum hdr_esp_mode | HDR_NORMAL_VC=0 //Normal mode de canal virtuel HDR_LINE_CNT=1 //mode de compteur de ligne (AR0239) HDR_ID_CODE=2 //mode de code d'identification(IMX327) |

[Exemple]

##### 10.2.1.18 struct preisp_hdrae_exp_s {#102118-struct-preisp_hdrae_exp_s}

[Description]

Paramètres d'exposition au HDR

[Définition]

```text
  struct preisp_hdrae_exp_s {
      unsigned int long_exp_reg;
      unsigned int long_gain_reg;
      unsigned int middle_exp_reg;
      unsigned int middle_gain_reg;
      unsigned int short_exp_reg;
      unsigned int short_gain_reg;
      unsigned int long_exp_val;
      unsigned int long_gain_val;
      unsigned int middle_exp_val;
      unsigned int middle_gain_val;
      unsigned int short_exp_val;
      unsigned int short_gain_val;
      unsigned char long_cg_mode;
      unsigned char middle_cg_mode;
      unsigned char short_cg_mode;
  };
```

[Membre clé]

<!-- Source: English PDF p128, table unit 744 -->

| Nom du membre | Descriptif |
| --- | --- |
| long_exp_reg | Valeur du registre de l'exposition à long terme |
| long_gain_reg | Valeur du registre de gain de cadre long |
| middle_exp_reg | Valeur du registre d'exposition à l'image moyenne |
| middle_gain_reg; | Valeur du registre de gain de cadre intermédiaire |
| short_exp_reg | Valeur du registre de l'exposition à la base de données |
| short_gain_reg | Valeur du registre des gains de cadre court |
| long_cg_mode | Gain de conversion à long cadre, 0 LCG, 1 HCG |
| middle_cg_mode | gain de conversion du cadre intermédiaire, 0 LCG, 1 HCG |
| short_cg_mode | Gain de conversion de cadre court, 0 LCG, 1 HCG |

[Description]

Dans la structure preisp_hdrae_exp_s, vous devez seulement prêter attention à plusieurs paramètres décrits par [claviers clés]. La formule pour convertir des valeurs d'exposition et de gain en registres est en iq xml. Veuillez vous référer à la description du format iq xml pour une conversion spécifique. Le gain de conversion nécessite que le capteur lui-même supporte cette fonction. Si ne pas prendre en charge le gain de conversion, vous n'avez pas besoin de prêter attention au paramètre de conversion, Pour HDR2X, vous devez définir les paramètres d'image moyenne et d'image courte passés dans le registre des paramètres d'exposition correspondant aux deux cadres de sortie du capteur.

[Exemple]

#### 10.2.2 Description sommaire de l'API {#1022-api-brief-description}

##### 10.2.2.1 xxxx_set_fmt {#10221-xxxx_set_fmt}

[description]

Réglez le format de sortie du capteur.

[grammaire]

```text
  static int xxxx_set_fmt(struct v4l2_subdev *sd,
                          struct v4l2_subdev_pad_config *cfg,
                          struct v4l2_subdev_format *fmt)
```

[paramètre]

<!-- Source: English PDF p128, table unit 756 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *cfg | pointeur de structure d'information de la table subdev | entrée |
| *fmt | Pointeur de structure format bus multimédia niveau Pad | Entrée |

[valeur de retour]

<!-- Source: English PDF p129, table unit 758 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 10.2.2.2 xxxx_get_fmt {#10222-xxxx_get_fmt}

[description]

Obtenez le format de sortie du capteur.

[grammaire]

```text
  static int xxxx_get_fmt(struct v4l2_subdev *sd,
                          struct v4l2_subdev_pad_config *cfg,
                          struct v4l2_subdev_format *fmt)
```

[paramètre]

<!-- Source: English PDF p129, table unit 765 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *cfg | pointeur de structure d'information de la table subdev | entrée |
| *fmt | Pointeur de structure format bus multimédia niveau Pad | Sortie |

[valeur de retour]

<!-- Source: English PDF p129, table unit 767 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

référence au tableau MEDIA_BUS_FMT

##### 10.2.2.3 xxxx_enum_mbus_code {#10223-xxxx_enum_mbus_code}

[description]

Énumérer le format de sortie du bus.

[grammaire]

```text
  static int xxxx_enum_mbus_code(struct v4l2_subdev *sd,
                                 struct v4l2_subdev_pad_config *cfg,
                                 struct v4l2_subdev_mbus_code_enum *code)
```

[paramètre]

<!-- Source: English PDF p130, table unit 775 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *cfg | pointeur de structure d'information de la table subdev | entrée |
| *code | format de bus média pointeur de structure de dénombrement | sortie |

[valeur de retour]

<!-- Source: English PDF p130, table unit 777 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

Le tableau suivant résume le format correspondant de différents types d'images, se référer à MEDIA_BUS_FMT 表

##### 10.2.2.4 xxxx_enum_frame_sizes {#10224-xxxx_enum_frame_sizes}

[description]

Énumérer la taille de sortie du capteur.

[grammaire]

```text
  static int xxxx_enum_frame_sizes(struct v4l2_subdev *sd,
                              struct v4l2_subdev_pad_config *cfg,
                              struct v4l2_subdev_frame_size_enum *fse)
```

[paramètre]

<!-- Source: English PDF p130, table unit 785 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *cfg | pointeur de structure d'information de la table subdev | entrée |
| *fs | média bus structure structure pointeur | sortie |

[valeur de retour]

<!-- Source: English PDF p130, table unit 787 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 10.2.2.5 xxxx_g_frame_interval {#10225-xxxx_g_frame_interval}

[description]

Obtenez la sortie du capteur fps.

[grammaire]

```text
  static int xxxx_g_frame_interval(struct v4l2_subdev *sd,
                                   struct v4l2_subdev_frame_interval *fi)
```

[paramètre]

<!-- Source: English PDF p131, table unit 794 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *fi | pointeur de structure de fréquence d'images au niveau du pad | sortie |

[valeur de retour]

<!-- Source: English PDF p131, table unit 796 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 10.2.2.6 xxxx_s_stream {#10226-xxxx_s_stream}

[description]

Définissez l’entrée et la sortie du flux.

[grammaire]

```text
  static int xxxx_s_stream(struct v4l2_subdev *sd, int on)
```

[paramètre]

<!-- Source: English PDF p131, table unit 803 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| sur | 1 : Démarrer la sortie du flux ; 0 : Arrêter la sortie du flux | Entrée |

[valeur de retour]

<!-- Source: English PDF p131, table unit 805 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 10.2.2.7 xxxx_runtime_resume {#10227-xxxx_runtime_resume}

[description]

La fonction de rappel lorsque le capteur est allumé.

[grammaire]

```text
  static int xxxx_runtime_resume(struct device *dev)
```

[paramètre]

<!-- Source: English PDF p132, table unit 812 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *développeur | pointeur de structure de périphérique | entrée |

[valeur de retour]

<!-- Source: English PDF p132, table unit 814 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 10.2.2.8 xxxx_runtime_suspend {#10228-xxxx_runtime_suspend}

[description]

La fonction de rappel lorsque le capteur est éteint.

[grammaire]

```text
  static int xxxx_runtime_suspend(struct device *dev)
```

[paramètre]

<!-- Source: English PDF p132, table unit 821 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *développeur | pointeur de structure de périphérique | entrée |

[valeur de retour]

<!-- Source: English PDF p132, table unit 823 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 10.2.2.9 xxxx_set_ctrl {#10229-xxxx_set_ctrl}

[description]

Définissez la valeur de chaque contrôle.

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p133, table unit 830 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure v4l2_ctrl | entrée |

[valeur de retour]

<!-- Source: English PDF p133, table unit 832 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 10.2.2.10 xxx_enum_frame_interval {#102210-xxx_enum_frame_interval}

[description]

Énumérez les paramètres d’intervalle de trame pris en charge par le capteur.

[grammaire]

```text
  static int xxxx_enum_frame_interval(struct v4l2_subdev *sd,
                      struct v4l2_subdev_pad_config *cfg,
                      struct v4l2_subdev_frame_interval_enum *fie)
```

[paramètre]

<!-- Source: English PDF p133, table unit 839 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | Instance de sous-appareil | Entrée |
| *cfg | paramètres de configuration des pads | entrée |
| *fie | Paramètre d'intervalle de trame | Sortie |

[valeur de retour]

<!-- Source: English PDF p133, table unit 841 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 10.2.2.11 xxxx_g_mbus_config {#102211-xxxx_g_mbus_config}

[description]

Obtenez la configuration de bus prise en charge. Par exemple, lorsque MIPI est utilisé, lorsque le capteur prend en charge plusieurs modes de transmission MIPI, les paramètres peuvent être téléchargés en fonction du mode MIPI actuellement utilisé par le capteur.

[grammaire]

```text
  static int xxxx_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
```

[paramètre]

<!-- Source: English PDF p134, table unit 848 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *configuration | Paramètres de configuration du bus | Sortie |

[valeur de retour]

<!-- Source: English PDF p134, table unit 850 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 10.2.2.12 xxxx_get_selection {#102212-xxxx_get_selection}

[description]

Configurez les paramètres de recadrage. La largeur de l'entrée ISP nécessite un alignement de 16 et la hauteur un alignement de 8. Pour la résolution de sortie du capteur qui ne correspond pas à l'alignement ou si la résolution de sortie du capteur n'est pas une résolution standard, cette fonction peut être implémentée pour recadrer la résolution isp d'entrée.

[grammaire]

```text
  static int xxxx_get_selection(struct v4l2_subdev *sd,
  struct v4l2_subdev_pad_config *cfg,
  struct v4l2_subdev_selection *sel)
```

[paramètre]

<!-- Source: English PDF p134, table unit 857 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | Instance de sous-appareil | Entrée |
| *cfg | paramètres de configuration des pads | entrée |
| *sél. | Paramètres de coupe | Sortie |

[valeur de retour]

<!-- Source: English PDF p135, table unit 859 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### 10.2.3 Étapes de migration {#1023-drive-migration-steps}

**1. Mettre en œuvre la partie standard du sous-dispositif I2C.**

1.1 Implémentez les membres suivants selon les instructions de la struct i2c_driver :

struct pilote.nom

struct pilote.pm

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en oeuvre de la fonction de sonde : 1). L'acquisition des ressources du matériel du SIC consiste principalement à analyser les ressources définies dans le fichier DTS, se référer à l'enregistrement des instruments du SIC (STM).

1.1) La définition de ressource privée RK, la méthode de nommage est la suivante : rockchip, camera-module-xxx, cette partie de la ressource sera téléchargée sur le camera_engine en mode utilisateur par le pilote pour déterminer l'appariement des paramètres de l'effet IQ;

1.2) Définition des ressources en matériel du SIC, les pilotes de référence liés au RK comprennent généralement les éléments suivants :

<!-- Source: English PDF p135, table unit 871 -->

| Nom du membre | Descriptif |
| --- | --- |
| Horloge de référence du dispositif SIC | La solution d'oscillateur de cristal externe indépendant n'a pas besoin d'être obtenue. La conception de référence RK utilise généralement l'horloge de sortie AP. Cette solution doit être obtenue, et le nom général est xvclk |
| Contrôle de l'appareil CIS GPIO | Par exemple : Pin de resst, Pin de Powerdown |
| Alimentation électrique de contrôle de l'équipement du SIC | Selon la conception matérielle réelle, obtenir des ressources de contrôle de l'énergie logicielles correspondantes, comme gpio, régulateur |

1.3) Vérification du numéro d'identification du dispositif de SIC. Après avoir obtenu les ressources nécessaires par les étapes ci-dessus, il est recommandé que le pilote lise le numéro d'identification du périphérique pour vérifier l'exactitude du matériel. Bien sûr, cette étape n'est pas nécessaire.

1.4) Initialisation du matériel de la CEI v412 et des entités médiatiques;

v4l2 sous-appareil: v4l2_i2c_subdev_init, RK CIS driver exige que subdev ait son propre nœud de périphérique pour le mode utilisateur rk_aiq pour accéder, et réaliser le contrôle d'exposition à travers ce noeud de périphérique;

entité média: media_entity_init

2\. Se référer aux instructions de structure v4l2_subdev_ops pour mettre en œuvre le pilote de sous-dispositif v412, qui implémente principalement les 3 membres suivants:

```text
  struct v4l2_subdev_core_ops
  struct v4l2_subdev_video_ops
  struct v4l2_subdev_pad_ops
```

2.1 Voir la structure v4l2_subdev_core_ops pour expliquer l'implémentation de sa fonction callback, qui implémente principalement les callbacks suivants :

```text
.s_power.ioctl
.compat_ioctl32
```

Les commandes de contrôle privé RK mises en œuvre principalement par ioctl impliquent:

<!-- Source: English PDF p136, table unit 883 -->

| Nom du membre | Description |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | Les informations du module définies par le fichier DTS (nom du module, etc.), télécharger camera_engine via cette commande |
| RKMODULE_AWB_CFG | Lorsque les informations du module OTP sont activées, le camera_engine transmet la valeur d'étalonnage AWB typique du module par cette commande, et le pilote CIS est responsable de la comparaison avec la valeur d'étalonnage AWB du module actuel, puis génère la valeur R/B Gain et la met au module CIS MWB; |
| RKMODULE_LSC_CFG | Lorsque les informations du module OTP sont activées, camera_engine contrôle la valeur d'étalonnage LSC à activer par cette commande; |
| PREISP_CMD_SET_HDRAE_EXP | Consultez ce document pour plus de détails sur les paramètres d'exposition HDR struct preisp_hdrae_exp_s |
| RKMODULE_SET_HDR_CFG | Réglez le mode HDR, peut réaliser normal et commutateur HDR, besoin de conduire pour adapter HDR et 2 ensembles normaux d'informations de configuration, s'il vous plaît se référer à ce document pour les détails struct rkmodule_hdr_cfg |
| RKMODULE_GET_HDR_CFG | Obtenez le mode HDR actuel et référez-vous à ce document struct rkmodule_hdr_cfg |
| RKMODULE_SET_CONVERSION_GAIN | Régler le gain de conversion du mode linéaire, comme le capteur imx347, os04a10 avec fonction de gain de conversion, gain de conversion élevé peut obtenir un meilleur rapport signal-bruit sous faible illumination, si le capteur ne supporte pas gain de conversion, il peut ne pas être réalisé |

2.2 Se référer à la structure v4l2_subdev_video_ops pour expliquer la réalisation de sa fonction callback, qui réalise principalement les fonctions callback suivantes :

<!-- Source: English PDF p137, table unit 885 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_stream | La fonction pour changer le flux de données. Pour mipi clk est un mode continu, le flux de données doit être ouvert dans cette fonction de callback. Si le flux de données est ouvert à l'avance, le statut de LP MIPI ne sera pas reconnu |
| .g_frame_interval | Obtenez les paramètres de l'intervalle d'images (taux d'images) |
| .g_mbus_config | Obtenez la configuration du bus. Pour l'interface MIPI, si le pilote du capteur prend en charge différentes configurations de voies ou prend en charge HDR, cette interface retourne la configuration MIPI en mode de travail du capteur actuel |

2.3 Se référer à la structure v4l2_subdev_pad_ops pour expliquer la réalisation de sa fonction callback, principalement pour réaliser les fonctions callback suivantes :

<!-- Source: English PDF p137, table unit 887 -->

| Nom du membre | Descriptif |
| --- | --- |
| .enum_mbus_code | Énumérer les formats de données pris en charge par le pilote actuel du SIC |
| .enum_frame_size | Énumérer les résolutions appuyées par le pilote actuel de la CEI |
| .get_fmt | Le pilote RKISP obtient la sortie de format de données par CIS par ce callback, qui doit être réalisé; pour la définition de type de données sortie par capteur Bayer brut, capteur SOC yuv et capteur BW brut, veuillez consulter le tableau MEDIA_BUS_FMT pour le mode de sortie sur le terrain Support, consultez la définition de struct v4l2_mbus_framefmt; |
| .set_fmt | Définir le format de données de sortie et la résolution du pilote CIS, qui doit être réalisé |
| .enum_frame_interval | Énumérer l'intervalle de trame supporté par le capteur, y compris la résolution |
| .get_selection | Configurer les paramètres de recadrage, la largeur de l'entrée ISP nécessite 16 alignements et la hauteur 8 alignements |

2.4 Se référer à la description de la structure v4l2_ctrl_ops à mettre en œuvre, principalement mettre en œuvre les callbacks suivants

<!-- Source: English PDF p137, table unit 889 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_ctrl | Le pilote RKISP et camera_engine réalisent le contrôle d'exposition CIS en définissant différentes commandes; |

Consultez la liste des commandes V4L2 du pilote CIS pour mettre en œuvre chaque ID de contrôle. Les ID suivants appartiennent à la catégorie d'acquisition d'informations, et cette partie de l'implémentation est mise en œuvre conformément aux contrôles standard de menu entier;

<!-- Source: English PDF p138, table unit 891 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_LINK_FREQ | Voir la définition standard de la liste de commandes du pilote V4L2 de inCIS, actuellement le pilote RKISP obtient la fréquence de bus MIPI selon cette commande; |
| V4L2_CID_PIXEL_RATE | Pour le bus MIPI: pixel_rate = link_freq * 2 * nr_of_lanes / bits_per_sample |
| V4L2_CID_HBLANK | Voir la définition standard inCIS pilote V4L2-commandes liste |
| V4L2_CID_VBLANK | Reportez-vous à la définition standard dans la liste des commandes du pilote CIS V4L2. |

RK camera_engine obtiendra les informations nécessaires pour calculer l'exposition via la commande ci-dessus, et la formule impliquée est la suivante :

| Formule |
| --- |
| `line_time = HTS / PIXEL_RATE;` |
| `PIXEL_RATE = HTS * VTS * FPS` |
| `HTS = sensor_width_out + HBLANK;` |
| `VTS = sensor_height_out + VBLANK;` |

Parmi eux, les identifiants suivants appartiennent à la catégorie de contrôle, et RK camera_engine contrôle CIS via ce type de commande

<!-- Source: English PDF p138, table unit 899 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_VBLANK | Régler VBLANK, puis ajuster le taux d'image et le temps d'exposition max; |
| V4L2_CID_EXPOSURE | Régler le temps d'exposition, unité : nombre de lignes d'exposition |
| V4L2_CID_ANALOGUE_GAIN | Définir le gain d'exposition, en fait le gain total = gain analogique* gain numérique; Unité: gain valeur du registre |

3\. Le pilote de la CEI ne définit pas les informations relatives à l'interface des données matérielles. La relation de connexion entre le périphérique CIS et AP est reflétée par le port du nœud de périphérique DTS. Voir l'enregistrement des instruments du SIC Description des renseignements sur le port. 4. Liste des pilotes de référence du SIC

## 11. VCM Drive {#11-vcm-drive}

### 11.1 Enregistrement des appareils VCM (DTS) {#111-vcm-device-registration-dts}

** Description du paramètre privé du pilote VCM RK:**

<!-- Source: English PDF p139, table unit 904 -->

| Nom | Descriptif |
| --- | --- |
| Début du courant | VCM peut simplement conduire l'objectif du module pour se déplacer de l'extrémité la plus proche de la course mobile de l'objectif du module (module lointain focus). Pour l'instant, la valeur de courant de sortie du pilote VCM ic est définie comme étant le courant de démarrage |
| Courant nominal | VCM pousse la lentille du module à l'extrémité de la course mobile de la lentille du module (le module est presque focalisé), à ce moment la valeur du courant de sortie du pilote VCM est définie comme le courant nominal |
| Mode de sortie courant VCM | L'oscillation se produit pendant le mouvement de la MCV. Les changements de sortie du courant du pilote VCM doivent tenir compte de la période d'oscillation de vcm pour minimiser l'oscillation. Le mode de sortie détermine le temps nécessaire pour que le courant de sortie change en valeur cible; |

```text
  vm149c: vm149c@0c { // vcm driver configuration, this set up is required when supporting AF
      compatible = "silicon touch,vm149c";
      status = "okay";
      reg = <0x0c>;
      rockchip,vcm-start-current = <0>;// Starting current of the motor
      rockchip,vcm-rated-current = <100>; // Motor rated current
      rockchip,vcm-step-mode = <4>; // Current output mode of motor drive IC
      rockchip,camera-module-index = <0>; // Module number
      rockchip,camera-module-facing = "back"; // Module orientation, there are "back" and "front"
  };
  ov13850: ov13850@10 {
      ......
      lens-focus = <&vm149c>; // vcm driver set up, need to have this set up when supporting AF
      ......
  };
```

### 11.2 Description du pilote VCM {#112-vcm-driver-description}

#### 11.2.1 Brève description du type de données {#1121-brief-description-of-data-type}

##### 11.2.1.1 structure i2c_driver {#11211-struct-i2c_driver}

[Description]

Définir les informations du pilote de périphérique i2c

[Définition]

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p140, table unit 914 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote de modèle de périphérique contient principalement le nom du pilote et le of_match_table qui correspond au dispositif enregistré par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Liste des périphériques I2C pris en charge par ce pilote Si le noyau n'utilise pas les périphériques enregistrés of_match_table et dts pour la correspondance, le noyau utilise cette table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  static const struct i2c_device_id vm149c_id_table[] = {
      { VM149C_NAME, 0 },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(i2c, vm149c_id_table);
  static const struct of_device_id vm149c_of_table[] = {
      { .compatible = "silicon touch,vm149c" },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(of, vm149c_of_table);
  static const struct dev_pm_ops vm149c_pm_ops = {
      SET_SYSTEM_SLEEP_PM_OPS(vm149c_vcm_suspend, vm149c_vcm_resume)
      SET_RUNTIME_PM_OPS(vm149c_vcm_suspend, vm149c_vcm_resume, NULL)
  };
  static struct i2c_driver vm149c_i2c_driver = {
      .driver = {
          .name = VM149C_NAME,
          .pm = &vm149c_pm_ops,
          .of_match_table = vm149c_of_table,
      },
      .probe = &vm149c_probe,
      .remove = &vm149c_remove,
      .id_table = vm149c_id_table,
  };
  module_i2c_driver(vm149c_i2c_driver);
```

##### 11.2.1.2 Structure v4l2_subdev_core_ops {#11212-struct-v4l2_subdev_core_ops}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
                             unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p141, table unit 923 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops vm149c_core_ops = {
      .ioctl = vm149c_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = vm149c_compat_ioctl32
  #endif
  };
```

À l'heure actuelle, l'ioctl privé suivant est utilisé pour interroger les informations temporelles du mouvement du moteur.

```text
RK_VIDIOC_VCM_TIMEINFO
```

##### 11.2.1.3 struct v4l2_ctrl_ops {#11213-struct-v4l2_ctrl_ops}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
     int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
     int (*try_ctrl)(struct v4l2_ctrl *ctrl);
     int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p142, table unit 934 -->

| Nom du membre | Descriptif |
| --- | --- |
| .g_volatile_ctrl | Obtenez une nouvelle valeur pour ce contrôle. Généralement seulement pertinent pour les commandes volatiles (et habituellement lue-seulement) comme un contrôle qui retourne la force du signal courant qui change continuellement. |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler-&gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops vm149c_vcm_ctrl_ops = {
      .g_volatile_ctrl = vm149c_get_ctrl,
      .s_ctrl = vm149c_set_ctrl,
  };
```

vm149c_get_ctrl et vm149c_set_ctrl prennent en charge les contrôles suivants

```text
V4L2_CID_FOCUS_ABSOLUTE
```

#### 11.2.2 Description sommaire de l'API {#1122-api-brief-description}

##### 11.2.2.1 xxxx_get_ctrl {#11221-xxxx_get_ctrl}

[description]

Obtenez la position de déplacement du moteur.

[grammaire]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p142, table unit 946 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | sortie |

[valeur de retour]

<!-- Source: English PDF p143, table unit 948 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 11.2.2.2 xxxx_set_ctrl {#11222-xxxx_set_ctrl}

[description]

Réglez la position de déplacement du moteur.

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p143, table unit 955 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p143, table unit 957 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
11.2.2.3   xxxx_ioctl xxxx_compat_ioctl
```

[description]

La fonction de réalisation de l'ioctl personnalisé comprend principalement l'obtention des informations temporelles sur le mouvement du moteur,

Implémentation d'un RK_VIDIOC_COMPAT_VCM_TIMEINFO personnalisé.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p144, table unit 965 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p144, table unit 967 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### 11.2.3 Étapes de migration {#1123-drive-migration-steps}

**1. Mettre en œuvre la partie standard du sous-dispositif i2c.**

1.1 D'après la description de la struct i2c_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

struct pilote.pm

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. L'acquisition de ressources en matériel de MV, principalement pour obtenir des ressources de SRD, fait référence à l'enregistrement d'appareils de MV (STM)

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

1.2) Définition des paramètres VCM, méthodes de dénomination telles que rockchip, vcm-xxx, principalement liées aux paramètres matériels, courant de démarrage, courant nominal, mode de mouvement, les paramètres sont liés à la plage et à la vitesse de mouvement du moteur.

2\. Initialisation du périphérique VCM v4l2 et de l'entité multimédia.

v4l2 sous-appareil: v4l2_i2c_subdev_init, le pilote VCM RK exige que subdev ait son propre nœud de périphérique pour que le mode utilisateur camera_engine puisse accéder, et réalise le contrôle de la mise au point à travers ce noeud de périphérique;

entité média : media_entity_init ;

3\. L'algorithme RK AF définit le paramètre de position de la course mobile totale de la lentille du module comme [0,64. La plage de variation correspondante de la course mobile totale de la lentille du module sur le courant d'entraînement VCM est [de démarrage, courant nominal]. Il est recommandé de mettre en place la relation de conversion entre ces deux fonctions;

**2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants**:

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.ioctl.compat_ioctl32
```

Ce rappel implémente principalement les commandes de contrôle privé RK, impliquant :

<!-- Source: English PDF p145, table unit 991 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | camera_engine utilise cette commande pour obtenir le temps nécessaire au mouvement de l'objectif, et juge quand l'objectif s'arrête et si la période d'exposition à l'image CIS chevauche la période de mouvement de l'objectif en fonction de cette commande; temps de mouvement de l'objectif et distance de mouvement de l'objectif, pilote VCM ic Le mode de sortie actuel est lié. |

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl et .s_ctrl implémentent les commandes suivantes avec le contrôle standard v412 :

<!-- Source: English PDF p145, table unit 995 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | camera_engine utilise cette commande pour définir et obtenir la position absolue de l'objectif. Dans l'algorithme RK AF, le paramètre de position de toute la course mobile de l'objectif est défini comme [0,64. |

## 12. Le Conseil de sécurité Pilote FlashLight {#12-flashlight-driver}

### 12.1 Enregistrement des dispositifs légers (DTS) {#121-flashlight-device-registration-dts}

**SGM378 Référence DTS:**

```text
  &i2c1 {
      ...
      sgm3784: sgm3784@30 {//Flash equipment
          #address-cells = <1>;
          #size-cells = <0>;
          compatible = "sgmicro,gsm3784";
          reg = <0x30>;
          rockchip,camera-module-index = <0>;//The flash corresponds to the camera module number
          rockchip,camera-module-facing = "back";//The flash corresponds to the orientation of the camera module
          enable-gpio = <&gpio2 RK_PB4 GPIO_ACTIVE_HIGH>;//enable gpio
          strobe-gpio = <&gpio1 RK_PA3 GPIO_ACTIVE_HIGH>;//flash trigger gpio
          status = "okay";
          sgm3784_led0: led@0 {//led0 device information
              reg = <0x0>;//index
              led-max-microamp = <299200>;//Torch mode maximum current
              flash-max-microamp = <1122000>;//flash mode maximum current
              flash-max-timeout-us = <1600000>;//maximum flash time
          };
          sgm3784_led1: led@1 {//led1 device information
              reg = <0x1>;//index
              led-max-microamp = <299200>;//Torch mode maximum current
              flash-max-microamp = <1122000>;//flash mode maximum current
              flash-max-timeout-us = <1600000>;//maximum flash time
          };
      };
      ...
      ov13850: ov13850@10 {
          ...
          flash-leds = <&sgm3784_led0 &sgm3784_led1>;//The flash device is hooked to the camera
          ...
      };
      ...
  }
```

**GPIO, référence des dts de contrôle du MFP:**

```text
  flash_ir: flash-ir {
          status = "okay";
          compatible = "led,rgb13h";
          label = "pwm-flash-ir";
          led-max-microamp = <20000>;
          flash-max-microamp = <20000>;
          flash-max-timeout-us = <1000000>;
          pwms=<&pwm3 0 25000 0>;
          //enable-gpio = <&gpio0 RK_PA1 GPIO_ACTIVE_HIGH>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
  };
  &i2c1 {
      imx415: imx415@1a {
          ...
          flash-leds = <&flash_ir>;
          ...
      }
  }
```

**Note :**

1\. Le logiciel doit distinguer le flux de traitement selon le type de lumière de remplissage. Si c'est une lumière de remplissage infrarouge, les dts remplir l'étiquette de nœud de lumière doit avoir le mot ir pour identifier le type de matériel, et le champ ir de la lumière de remplissage led peut être supprimé.

2\. Pour ce circuit matériel à une seule broche, il y a deux situations, l'une est de fixer la luminosité, utiliser directement le contrôle gpio. L'autre est la luminosité contrôlable, en utilisant pwm, régler la luminosité en ajustant le cycle de service, dts pwms ou activ-gpio, choisir l'une des deux configurations.

### 12.2 Description du pilote de FLASHLight {#122-flashlight-driver-description}

#### 12.2.1 Brève description du type de données {#1221-brief-description-of-data-type}

##### 12.2.1.1 Structure i2c_driver {#12211-struct-i2c_driver}

[Description]

Définir les informations du pilote de périphérique i2c

[Définition]

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p147, table unit 1016 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote de modèle de périphérique contient principalement le nom du pilote et le of_match_table qui correspond au dispositif enregistré par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Liste des périphériques I2C pris en charge par ce pilote Si le noyau n'utilise pas les périphériques enregistrés of_match_table et dts pour la correspondance, le noyau utilise cette table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  static const struct i2c_device_id sgm3784_id_table[] = {
      { SGM3784_NAME, 0 },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(i2c, sgm3784_id_table);
  static const struct of_device_id sgm3784_of_table[] = {
      { .compatible = "sgmicro,sgm3784" },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(of, sgm3784_of_table);
  static const struct dev_pm_ops sgm3784_pm_ops = {
      SET_RUNTIME_PM_OPS(sgm3784_runtime_suspend, sgm3784_runtime_resume, NULL)
  };
  static struct i2c_driver sgm3784_i2c_driver = {
      .driver = {
          .name = sgm3784_NAME,
          .pm = &sgm3784_pm_ops,
          .of_match_table = sgm3784_of_table,
      },
      .probe = &sgm3784_probe,
      .remove = &sgm3784_remove,
      .id_table = sgm3784_id_table,
  };
  module_i2c_driver(vm149c_i2c_driver);
```

##### 12.2.1.2 struct v4l2_subdev_core_ops {#12212-struct-v4l2_subdev_core_ops}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p148, table unit 1026 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops sgm3784_core_ops = {
      .ioctl = sgm3784_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = sgm3784_compat_ioctl32
  #endif
  };
```

Actuellement, l'ioctl privé suivant est utilisé pour interroger les informations de temps d'éclairage flash.

```text
RK_VIDIOC_FLASH_TIMEINFO
```

##### 12.2.1.3 struct v4l2_ctrl_ops {#12213-struct-v4l2_ctrl_ops}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p149, table unit 1037 -->

| Nom du membre | Descriptif |
| --- | --- |
| .g_volatile_ctrl | Obtenez une nouvelle valeur pour ce contrôle. Généralement seulement pertinent pour les commandes volatiles (et habituellement lue-seulement) comme un contrôle qui retourne la force du signal courant qui change continuellement. |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler-&gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops sgm3784_ctrl_ops[LED_MAX] = {
      [LED0] = {
          .g_volatile_ctrl = sgm3784_led0_get_ctrl,
          .s_ctrl = sgm3784_led0_set_ctrl,
      },
      [LED1] = {
          .g_volatile_ctrl = sgm3784_led1_get_ctrl,
          .s_ctrl = sgm3784_led1_set_ctrl,
      }
  };
```

#### 12.2.2 Description sommaire de l'API {#1222-api-brief-description}

##### 12.2.2.1 xxxx_set_ctrl {#12221-xxxx_set_ctrl}

[description]

Réglez le mode flash, l'heure d'arrêt du temps courant et flash.

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p150, table unit 1047 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p150, table unit 1049 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 12.2.2.2 xxxx_get_ctrl {#12222-xxxx_get_ctrl}

[description]

Obtenez l'état de défaut flash.

[grammaire]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p150, table unit 1056 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | sortie |

[valeur de retour]

<!-- Source: English PDF p150, table unit 1058 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
12.2.2.3   xxxx_ioctl xxxx_compat_ioctl
```

[description]

La fonction de mise en œuvre de l'ioctl personnalisé comprend principalement l'obtention des informations de temps de la lumière flash,

Implémentation d'un RK_VIDIOC_COMPAT_FLASH_TIMEINFO personnalisé.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p151, table unit 1066 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p151, table unit 1068 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### 12.2.3 Étapes de migration {#1223-drive-migration-steps}

Pour les gpio ordinaires pour contrôler directement les leds, veuillez consulter kernel/drivers/leds/leds-rgb13h.c et kernel/Documentation/devicetree/bindings/leds/leds-rgb13h.txt

Le pilote de lampe de poche IC peut être transplanté comme suit

**1. Mettre en œuvre la partie standard du sous-dispositif i2c.**

1.1 D'après la description de la struct i2c_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

struct pilote.pm

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. L'acquisition de ressources pour les appareils de poche, principalement pour obtenir des ressources DTS, se réfère à l'enregistrement des appareils FLASHLIGHT (DTS);

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

2\. Nom du périphérique Flash :

Pour le flash à double led, utilisez led0 et led1 pour distinguer les noms de périphérique.

```text
  /* NOTE: to distinguish between two led
   * name: led0 meet the main led
   * name: led1 meet the secondary led
   */
  snprintf(sd->name, sizeof(sd->name),
           "m%02d_%s_%s_led%d %s",
           flash->module_index, facing,
           SGM3784_NAME, i, dev_name(sd->dev));
```

3\. Initialisation de l'appareil FLASH v4l2 et de l'entité multimédia.

v4l2 sous-appareil: v4l2_i2c_subdev_init, le pilote de lampe de poche RK exige que subdev ait son propre nœud de périphérique pour que le mode utilisateur camera_engine puisse accéder, et réalise le contrôle led à travers ce noeud de périphérique;

entité média : media_entity_init ;

**2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants**:

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.ioctl.compat_ioctl32
```

Ce rappel implémente principalement les commandes de contrôle privé RK, impliquant :

<!-- Source: English PDF p152, table unit 1095 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK_VIDIOC_FLASH_TIMEINFO | camera_engine utilise cette commande pour obtenir le moment où la LED est allumée, puis juge si le temps d'exposition de cadre CIS est après le flash. |

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl et .s_ctrl implémentent les commandes suivantes avec le contrôle standard v412 :

<!-- Source: English PDF p153, table unit 1099 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_FLASH_FAULT | Obtenez des informations sur les défauts flash |
| V4L2_CID_FLASH_LED_MODE | Régler le mode LED V4L2_FLASH_LED_MODE_NONE V4L2_FLASH_LED_MODE_TORCH V4L2_FLASH_LED_MODE_FLASH |
| V4L2_CID_FLASH_STROBE | Contrôlez la lampe de poche allumée |
| V4L2_CID_FLASH_STROBE_STOP | Clignotant de contrôle |
| V4L2_CID_FLASH_TIMEOUT | Régler le temps de lumière continu maximum du mode flash |
| V4L2_CID_FLASH_INTENSITY | Définir le courant du mode flash |
| V4L2_CID_FLASH_TORCH_INTENSITY | Définir le courant du mode de torche |

## 13. pilote P-IRIS FOCUS ZOOM {#13-focus-zoom-p-iris-driver}

Le lecteur ici se réfère à la focalisation automatique (FOCUS), au zoom (ZOOM) et à l'iris automatique (P-IRIS) commandé par un moteur à pas. En raison de la même méthode de commande de moteur à pas et des facteurs de conception matérielle, les trois lecteurs de fonction sont intégrés dans un seul lecteur. Selon la puce du pilote utilisée, comme une puce contrôlée par SPI, le pilote peut être emballé dans un sous-appareil de cadre SPI. Ce chapitre décrit la structure des données, le cadre et les précautions que le pilote doit mettre en œuvre autour des puces de pilote MP6507 et MS41908.

### 13.1 Enregistrement des dispositifs MP6507 {#131-mp6507-device-registrationdts}

```text
  mp6507: mp6507 {
      status = "okay";
      compatible = "monolithicpower,mp6507";
      #pwm-cells = <3>;
      pwms = <&pwm6 0 25000 0>,
             <&pwm10 0 25000 0>,
             <&pwm9 0 25000 0>,
             <&pwm8 0 25000 0>;
      pwm-names = "ain1","ain2","bin1","bin2";
      rockchip,camera-module-index = <1>;
      rockchip,camera-module-facing = "front";
      iris_en-gpios  = <&gpio0 RK_PC2 GPIO_ACTIVE_HIGH>;
      focus_en-gpios  = <&gpio0 RK_PC3 GPIO_ACTIVE_HIGH>;
      zoom_en-gpios  = <&gpio0 RK_PC0 GPIO_ACTIVE_HIGH>;
      iris-step-max = <80>;
      focus-step-max = <7500>;
      zoom-step-max = <7500>;
      iris-start-up-speed = <1200>;
      focus-start-up-speed = <1200>;
      focus-max-speed = <2500>;
      zoom-start-up-speed = <1200>;
      zoom-max-speed = <2500>;
      focus-first-speed-step = <8>;
      zoom-first-speed-step = <8>;
      focus-speed-up-table = < 1176 1181 1188 1196
                               1206 1217 1231 1246
                               1265 1286 1309 1336
                               1365 1396 1429 1464
                               1500 1535 1570 1603
                               1634 1663 1690 1713
                               1734 1753 1768 1782
                               1793 1803 1811 1818>;
      focus-speed-down-table = < 1796 1788 1779 1768
                                 1756 1743 1728 1712
                                 1694 1674 1653 1630
                                 1605 1580 1554 1527
                                 1500 1472 1445 1419
                                 1394 1369 1346 1325
                                 1305 1287 1271 1256
                                 1243 1231 1220 1211
                                 1203 1195 1189 1184
                                 1179 1175>;
      zoom-speed-up-table = < 1198 1205 1212 1220
                              1228 1238 1249 1260
                              1272 1285 1299 1313
                              1328 1343 1359 1375
                              1390 1406 1421 1436
                              1450 1464 1477 1489
                              1500 1511 1521 1529
                              1537 1544 1551>;
      zoom-speed-down-table = < 1547 1540 1531 1522
                                1511 1499 1487 1473
                                1458 1443 1426 1409
                                1392 1375 1357 1340
                                1323 1306 1291 1276
                                1262 1250 1238 1227
                                1218 1209 1202 1195
                                1189 1184 1179 1175
                                1171 1168>;
  };
  &i2c1 {
      imx334: imx334@1a {
          ...
          lens-focus = <&mp6507>;
          ...
      }
  }
  &pwm6 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm6m1_pins_pull_up>;
  };
  &pwm8 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm8m1_pins_pull_down>;
      center-aligned;
  };
  &pwm9 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm9m1_pins_pull_down>;
      center-aligned;
  };
  &pwm10 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm10m1_pins_pull_down>;
  };
```

**RK définition privée:**

<!-- Source: English PDF p156, table unit 1107 -->

| Nom du membre | Descriptif |
| --- | --- |
| puce de roche, caméra-module-index | appareil photo numéro de série, caméra de champ |
| puce à roche, caméra-module-visage | caméra d'orientation, caméra de réglage du champ |
| iris_en-gpios | IRIS permet GPIO |
| focus_en-gpios | mise au point active GPIO |
| zoom_en-gpios | zoomer en activant GPIO |
| puce de roche,iris- pas-max | Le moteur à pas P-IRIS déplace le nombre maximal de pas |
| puce de roche, focus- pas-max | Le nombre maximum d'étapes que le moteur stepper focalise peut déplacer |
| zoom-étape-max | Le nombre maximal d'étapes que le moteur de zoom stepper peut déplacer |
| vitesse de démarrage de l'iris | Vitesse de démarrage du moteur pas à pas utilisé par IRIS |
| mise au point-démarrage-vitesse | Vitesse de démarrage du moteur pas à pas utilisé par focus |
| vitesse maximale focale | La vitesse maximale de fonctionnement du moteur pas à pas utilisé par focus |
| zoom-démarrage-vitesse | Vitesse de démarrage du moteur à pas utilisé par le zoom |
| vitesse de zoom-max | La vitesse maximale de fonctionnement du moteur à pas utilisé par zoom |
| focus-premier pas- | Le nombre d'étapes à laquelle la vitesse de mise au point commence et le nombre d'étapes est augmenté proportionnellement dans l'intervalle d'accélération suivant, de sorte que le temps de fonctionnement de chaque étape de vitesse soit le plus proche possible du même |
| zoom-première vitesse-étape | Le nombre d'étapes à la vitesse de démarrage du zoom et le nombre d'étapes sont augmentés proportionnellement dans l'intervalle d'accélération suivant, de sorte que le temps de fonctionnement de chaque étape de vitesse soit aussi proche que possible de la même |
| table de mise au point rapide | La courbe d'accélération de focus utilise la méthode de recherche de table, ajuste les paramètres pour générer la courbe d'accélération et configure la courbe d'accélération trapézoïdale générée ou la table de données de courbe d'accélération en forme de S. Si vous ne configurez pas ou ne configurez pas une seule donnée, appuyez simplement sur La vitesse de départ tourne à une vitesse constante; la valeur minimale de la courbe d'accélération ne dépasse pas la vitesse de départ maximale du moteur, et la valeur maximale ne dépasse pas la vitesse de fonctionnement maximale du moteur passeur. |

<!-- Source: English PDF p157, table unit 1108 -->

| Nom du membre | Descriptif |
| --- | --- |
| taraud-vitesse-descente | La courbe de décélération au point focal, la valeur maximale de la courbe de décélération doit être inférieure à la valeur maximale de la courbe d'accélération; si la courbe d'accélération est invalide, la courbe de décélération est également invalide et l'ensemble du processus court à une vitesse constante à la vitesse de départ; s'il n'y a pas de courbe de décélération configurée, la courbe de décélération est décélérée. |
| zoom-vitesse- table | zoom accélération courbe adopte la méthode de recherche de table, ajuste les paramètres pour générer la courbe d'accélération, et configure la courbe d'accélération trapèze générée ou la table de données de courbe d'accélération en forme de S. Si vous ne configurez pas ou ne configurez pas une donnée unique, appuyez directement sur La vitesse de départ tourne à une vitesse constante; la valeur minimale de la courbe d'accélération ne dépasse pas la vitesse de départ maximale du moteur, et la valeur maximale ne dépasse pas la vitesse de fonctionnement maximale du moteur pas à pas. |
| zoom-vitesse-descente | La courbe de décélération est obtenue symétriquement à partir de la courbe d'accélération. |

#### 13.1.1 Brève description du type de données {#1311-brief-description-of-data-type}

##### 13.1.1.1 struct platform_driver {#13111-struct-platform_driver}

[Description]

Définir les informations du pilote de périphérique de la plate-forme

[Définition]

```text
  struct platform_driver {
          int (*probe)(struct platform_device *);
          int (*remove)(struct platform_device *);
          void (*shutdown)(struct platform_device *);
          int (*suspend)(struct platform_device *, pm_message_t state);
          int (*resume)(struct platform_device *);
          struct device_driver driver;
          const struct platform_device_id *id_table;
          bool prevent_deferred_probe;
  };
```

[Membre clé]

<!-- Source: English PDF p158, table unit 1116 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote struct device_driver contient principalement le nom du pilote et of_match_table pour la correspondance avec les périphériques enregistrés par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Si le noyau n'utilise pas of_match_table et dts les équipements enregistrés pour la correspondance, le noyau utilise la table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  #if defined(CONFIG_OF)
  static const struct of_device_id motor_dev_of_match[] = {
      { .compatible = "monolithicpower,mp6507", },
      {},
  };
  #endif
  static struct platform_driver motor_dev_driver = {
      .driver = {
          .name = DRIVER_NAME,
          .owner = THIS_MODULE,
          .of_match_table = of_match_ptr(motor_dev_of_match),
      },
      .probe = motor_dev_probe,
      .remove = motor_dev_remove,
  };
  module_platform_driver(motor_dev_driver);
```

##### 13.1.1.2 struct v4l2_subdev_core_ops {#13112-struct-v4l2_subdev_core_ops}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p159, table unit 1125 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops motor_core_ops = {
      .ioctl = motor_ioctl,
  };
  static const struct v4l2_subdev_ops motor_subdev_ops = {
      .core   = &motor_core_ops,
  };
```

##### 13.1.1.3 struct v4l2_ctrl_ops {#13113-struct-v4l2_ctrl_ops}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p159, table unit 1134 -->

| Nom du membre | Descriptif |
| --- | --- |
| .g_volatile_ctrl | Obtenez une nouvelle valeur pour ce contrôle. Généralement seulement pertinent pour les commandes volatiles (et habituellement lue-seulement) comme un contrôle qui retourne la force du signal courant qui change continuellement. |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler-&gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### 13.1.2 Description sommaire de l'API {#1312-api-brief-description}

##### 13.1.2.1 xxxx_set_ctrl {#13121-xxxx_set_ctrl}

[description]

Appelez la norme v4l2_control pour définir la position de mise au point, de zoom et d'ouverture P.

Les commandes standard v412 suivantes sont mises en œuvre :

<!-- Source: English PDF p160, table unit 1142 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | Contrôlez le focus, 0 signifie la plus petite longueur focale, limpide et rapprochée |
| V4L2_CID_ZOOM_ABSOLUTE | Contrôler le facteur de zoom, 0 signifie que le facteur de zoom est le plus petit et le champ de vision le plus grand |
| V4L2_CID_IRIS_ABSOLUTE | Contrôler la taille de l'ouverture P, 0 signifie que l'ouverture est fermée |

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p160, table unit 1146 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p160, table unit 1148 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### 13.1.2.2 xxxx_get_ctrl {#13122-xxxx_get_ctrl}

[description]

Appelez v4l2_control standard pour obtenir la position actuelle de mise au point, zoom et ouverture P.

Les commandes standard v412 suivantes sont mises en œuvre :

<!-- Source: English PDF p161, table unit 1153 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | Contrôlez le focus, 0 signifie la plus petite longueur focale, limpide et rapprochée |
| V4L2_CID_ZOOM_ABSOLUTE | Contrôler le facteur de zoom, 0 signifie que le facteur de zoom est le plus petit et le champ de vision le plus grand |
| V4L2_CID_IRIS_ABSOLUTE | Contrôler la taille de l'ouverture P, 0 signifie que l'ouverture est fermée |

[grammaire]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p161, table unit 1157 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | sortie |

[valeur de retour]

<!-- Source: English PDF p161, table unit 1159 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
13.1.2.3   xxxx_ioctl xxxx_compat_ioctl
```

[description]

La fonction de réalisation de l'ioctl personnalisé comprend principalement les informations sur le temps d'obtention de focus, zoom et ouverture P (temps tampon de début et de fin de mouvement). Comme la lentille utilisée n'a pas de dispositif de positionnement, il est nécessaire de remettre à zéro la position du moteur de la lentille si nécessaire.

** Personnalisation mise en œuvre :**

<!-- Source: English PDF p162, table unit 1164 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | Information sur le temps de focalisation, utilisée pour confirmer si le cadre actuel est le cadre efficace après focalisation |
| RK_VIDIOC_ZOOM_TIMEINFO | Informations sur le temps de zoom, utilisées pour confirmer si le cadre actuel est le cadre efficace après zoom |
| RK_VIDIOC_IRIS_TIMEINFO | Informations sur le temps de l'ouverture, utilisées pour confirmer si le cadre actuel est le cadre effectif après réglage de l'ouverture |
| RK_VIDIOC_FOCUS_CORRECTION | Correction de la position de focalisation (remise) |
| RK_VIDIOC_ZOOM_CORRECTION | Correction de la position du zoom (remise) |
| RK_VIDIOC_IRIS_CORRECTION | Correction de la position de l'iris (remise en fonction) |

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p162, table unit 1168 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p162, table unit 1170 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### 13.1.3 Étapes de migration {#1313-drive-migration-steps}

Pour les puces de pilote contrôlées par SPI, vous pouvez utiliser le cadre SPI pour la transplantation de pilote de périphérique. Le pilote de référence RK utilise MP6507 , utilise directement pwm pour la sortie de la forme d'onde de contrôle, et utilise MP6507 pour l'amplification de puissance, donc le cadre de la plate-forme est directement transplanté. Référence du pilote: / kernel/drivers/media/i2c/mp6507.c

Les étapes de migration sont les suivantes:

**1. Mettre en œuvre la partie standard du pilote de sous-dispositif de plate-forme.**

1.1 D'après la description de la struct platform_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. L'acquisition de ressources en matériel, principalement pour obtenir des ressources DTS, fait référence à l'enregistrement d'appareils MP6507 (DTS);

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

1.2) Obtenir la configuration pwm. Selon la méthode de contrôle du moteur, la différence de phase de phase AB est de 90 degrés. Cela peut être réalisé en alignant le centre du réglage PWM de la phase B. Configurer le centre-aligné au noeud dts pwm. Pour plus de détails, enregistrement seeMP6507 de périphérique(DTS);

![Séquence d'excitation moteur et connexions d'enroulement — figure originale en anglais, PDF page 163](/docs/rockchip-isp30-vi-driver/assets/en-p163-X756.webp)

*Séquençage d'excitation et connexions d'enroulement de motor — figure originale en anglais, PDF page 163*

Séquence d'excitation; rotation de l'arbre de sortie CW.

| Phase/étape | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| A | + | + | − | − |
| A̅ | − | − | + | + |
| B | − | + | + | − |
| B̅ | + | − | − | + |

1.3) Pour obtenir la broche d'activation, MP6507 doit utiliser 4 PWMs pour générer des formes d'onde de commande de moteur pas à pas. En raison du matériel limité PWM, les moteurs stepper focus, zoom et P iris utilisent chacun un pilote MP6507 pour conduire, donc utilisez gpio pour activer Il peut correspondre au pilote MP6507, de manière à réaliser le multiplexage de temps PWM. Bien sûr, cela présente également un inconvénient. Un seul moteur pas à pas peut être actionné en même temps, et les deux autres moteurs pas à pas doivent attendre la fin de l'opération précédente pour continuer à fonctionner; 1.4) Obtenir des contraintes et des ressources liées au matériel, telles que la marche maximale, la vitesse maximale de démarrage, la vitesse maximale de fonctionnement, les données de courbe d'accélération de chaque moteur;

2\. hrtimer_init, initialisation du minuteur, pwm utilise le mode continu, chronomètre est nécessaire, après avoir atteint le nombre spécifié de formes d'onde pwm de sortie, le minuteur interrompre ferme pwm, et le processus d'accélération doit également entrer le timing après le nombre spécifié de formes d'onde L'appareil interrompt pour modifier la fréquence pwm, afin de réaliser l'accélération du moteur pas à pas;

3\. init_completion, le mécanisme de synchronisation est réalisé par achèvement, et le prochain fonctionnement moteur ne peut être effectué qu'après la fin du précédent fonctionnement du mouvement moteur;

4\. Initialisation de l'appareil v4l2 et de l'entité multimédia.

v412 sous-appareil: v4l2_i2c_subdev_init, le pilote exige que subdev ait son propre nœud de périphérique pour que rkaiq puisse accéder au mode utilisateur et réalise le contrôle du moteur à travers ce noeud de périphérique;

entité média : media_entity_init ;

5\. Nom du périphérique Flash :

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           motor->module_index, facing,
           DRIVER_NAME);
```

**2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants**:

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
  .ioctl
  .compat_ioctl32
```

Ce rappel implémente principalement les commandes de contrôle privé RK, impliquant :

<!-- Source: English PDF p164, table unit 1201 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | Information sur le temps de focalisation, utilisée pour confirmer si le cadre actuel est le cadre efficace après focalisation |
| RK_VIDIOC_ZOOM_TIMEINFO | Informations sur le temps de zoom, utilisées pour confirmer si le cadre actuel est le cadre efficace après zoom |
| RK_VIDIOC_IRIS_TIMEINFO | Informations sur le temps de l'ouverture, utilisées pour confirmer si le cadre actuel est le cadre effectif après réglage de l'ouverture |
| RK_VIDIOC_FOCUS_CORRECTION | Correction de la position de focalisation (remise) |
| RK_VIDIOC_ZOOM_CORRECTION | Correction de la position du zoom (remise) |
| RK_VIDIOC_IRIS_CORRECTION | Correction de la position de l'iris (remise en fonction) |

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.g_volatile_ctrl
.s_ctrl
```

.g_volatile_ctrl et .s_ctrl implémentent les commandes suivantes avec le contrôle standard v412 :

<!-- Source: English PDF p164, table unit 1206 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | Contrôlez le focus, 0 signifie la plus petite longueur focale, limpide et rapprochée |
| V4L2_CID_ZOOM_ABSOLUTE | Contrôler le facteur de zoom, 0 signifie que le facteur de zoom est le plus petit et le champ de vision le plus grand |
| V4L2_CID_IRIS_ABSOLUTE | Contrôler la taille de l'ouverture P, 0 signifie que l'ouverture est fermée** |

**3. Référence pour la courbe d'accélération du moteur à pas:**

3.1 Courbe trapézoïdale Vous pouvez simplement accélérer et ralentir à intervalles et vitesses égaux, comme le montre la figure.

![Accélération du moteur trapézoïdal — figure originale en anglais, page PDF 165](/docs/rockchip-isp30-vi-driver/assets/en-p165-X763.webp)

* Accélération du moteur trapézoïdal — figure originale en anglais, page 165*

3.2 Courbe en S Si l'accélération trapèze n'est pas idéale, vous pouvez considérer l'accélération en S, vous pouvez vous référer à la formule suivante : Vitesse = Vmin + ((Vmax-Vmin) / (1 + exp(-fac * (i-Num) / Num));

parmi eux,

Vmin désigne la vitesse de démarrage du moteur Vmax désigne la vitesse cible du moteur fac est le coefficient de courbe, généralement dans la plage de 4~6, plus la valeur est grande, plus le milieu de la courbe i est raide, le nombre de segments de vitesse, s'il est divisé en 32 segments pour accélérer, la valeur est 0~31 Num est la moitié du nombre de segments de vitesse. Si elle est divisée en 32 segments, num est 16

![Accélération de la courbe en S du moteur — figure originale en anglais, page 165](/docs/rockchip-isp30-vi-driver/assets/en-p165-X764.webp)

* Accélération de la courbe S du moteur — figure originale en anglais, page 165*

### 13.2 Enregistrement de périphérique MS41908 {#132-ms41908-device-registrationdts}

Parce que certains objectifs support PIRIS, FOCUS, ZOOM, ZOOM1 ou une combinaison de fonctions DC-IRIS, FOCUS, ZOOM, MS41908 est faite en PIRIS, FOCUS, ZOOM, ZOOM1, DC-IRIS configurable, et peut être chargé et conduit plusieurs fois pour obtenir multiple La combinaison de puces de pilote va causer des dts plus compliqués. Veuillez lire attentivement la description de chaque paramètre.

```text
  &spi0 {
      status = "okay";
      pinctrl-names = "default";
      pinctrl-0 = <&spi0m0_clk &spi0m0_cs0n &spi0m0_miso &spi0m0_mosi>;
      //If pinctrl is not configured, confirm whether the default pinctrl is the actual pin group
      assigned-clocks = <&pmucru CLK_SPI0>;
      assigned-clock-rates = <100000000>;
      ms41908: ms41908@00 {
          status = "okay";
          compatible = "relmon,ms41908";
          reg = <0>;
          pinctrl-names = "default";
          focus-start-up-speed = <800>;
          zoom-start-up-speed = <800>;
          focus-step-max = <3160>;
          zoom-step-max = <1520>;
          focus-backlash = <18>;
          vd_fz-period-us = <10000>;
          vd_fz-gpios = <&gpio3 RK_PC6 GPIO_ACTIVE_HIGH>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
          use-focus;
          use-zoom;
          focus-used-pin = "cd";
          zoom-used-pin = "ab";
      };
  };
  &i2c1 {
      imx335: imx335@1a{
          ...
          lens-focus = <&ms41908>;
          //Multiple device registration，lens-focus = <&ms41908_0 &ms41908_1>;
          ...
      };
  };
```

#### 13.2.1 Description de base: {#1321-basic-description}

<!-- Source: English PDF p167, table unit 1219 -->

| Nom du membre | descriptif |
| --- | --- |
| pinctrl-0 | Définition de la broche SPI, selon la configuration réelle de la broche, la broche peut être cartographiée à la fonction spi ag. pinctrl-0 = &lt;&amp;spi0m0_clk &amp;spi0m0_cs0n &amp;spi0m0_miso &amp;spi0m0_mosi&gt;; |
| nombre d'heures assignées | Configuration de l'horloge SPI, il est recommandé de configurer à 100MHz |
| reg | reg = &lt;0&gt;; pour utiliser cs0 reg = &lt;1&gt;; pour utiliser cs1 |
| puce de roche, caméra- module-index | Numéro de série de la caméra, le champ correspondant à la caméra |
| puce de roche, caméra- face au module | Orientation de la caméra, caméra de réglage du champ |
| réinitialiser-gpios | La broche de réinitialisation de ms41908 ne peut pas être configurée lorsque le matériel est réparé et retiré |
| vd_fz-période-us | La période de signal d'impulsion requise pour la mise à jour du registre de l'entraînement à marche. Le signal d'impulsion des deux moteurs à pas est le même. Le temps de fonctionnement du moteur dépasse la période vd causera un décalage, et le moteur s'assurera que le temps de cycle de mouvement unique du moteur est dans la période vd |

#### 13.2.2 Description du système FOCUS: {#1322-focus-description}

<!-- Source: English PDF p168, table unit 1221 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation-focus | Indique s'il faut utiliser la fonction de focus |
| axe de focalisation utilisé-pin | Chaque puce ms41908 peut conduire deux moteurs à pas, les groupes de broches correspondants sont appelés "ab" et "cd", selon la configuration réelle de connexion matérielle |
| focus-backlash | L'erreur causée par l'écart de vitesse, le nombre d'étapes à compenser lorsque la direction du moteur change et les données obtenues selon l'essai réel de la lentille |
| mise au point-démarrage-vitesse | La vitesse de départ du moteur à pas, en PPS |
| Étape de mise au point-max | La plage de mouvement efficace du moteur, l'unité est le nombre d'étapes |
| focus-ppw | Régler ms41908 sortie pwm de série, 0-255, plus la valeur, plus la capacité d'entraînement est forte, ajuster en fonction de la charge moteur |
| mode focale-phmode | Définir ms41908 sortie PWM waveform correction phase, généralement pas configuré, il dépend de la situation |
| focalisation micro | Définissez le nombre de microétapes, divisé en 64, 128, 256 subdivisions, la valeur par défaut est 256 subdivisions |
| distance de focale-reretour | La courbe de mise au point doit aller dans la même direction pour que la position soit précise. Par exemple, la position actuelle est 100. Si vous voulez remonter à 90, vous devez retourner à 80 et puis à 90. La position est exacte. Le paramètre configuré ici est le nombre d'étapes pour plusieurs rappels. |
| focus-1-2phase- excitation | Le mode moteur par défaut est excitation de phase 2-2, ce paramètre peut être configuré en utilisant une excitation de phase 1-2, par exemple focus-1-2phase-excitation; |
| focus-dir- verso | Si la direction du mouvement moteur actuel est opposée à la courbe de mise au point réelle, ce paramètre peut être configuré pour inverser la direction du mouvement moteur, par exemple focus-dir-opposite; |

**Description de l'optocoupleur:**

<!-- Source: English PDF p169, table unit 1223 -->

| Nom du membre | descriptif |
| --- | --- |
| centre d'intérêt | La broche C de l'optocoupler est utilisée pour détecter la transition de niveau. Le point de jonction de la transition de niveau est le point d'origine de l'optocoupleur |
| focus-pia | La broche A de l'optocoupleur conduit la photodiode. Lorsque l'optocoupleur est étalonné, il faut la tirer et la retirer pendant le fonctionnement normal, sinon la photodiode affectera l'imagerie. |
| Le point de focalisation | Lorsque le matériel est conçu, il peut être directement mis à la terre. S'il est conçu pour être contrôlé par gpio, il doit configurer la broche pour être de bas niveau. |
| focus-min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |
| focus-min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |

Remarque : L'objectif sans positionnement de l'optocoupleur n'a pas besoin de configurer les paramètres de l'optocoupleur.

#### 13.2.3 Description de ZOOM: {#1323-zoom-description}

<!-- Source: English PDF p170, table unit 1226 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation-zoom | Indique s'il faut utiliser la fonction de zoom |
| zoom-utilisé-pin | Chaque puce ms41908 peut conduire deux moteurs à pas, les groupes de broches correspondants sont appelés "ab" et "cd", selon la configuration réelle de connexion matérielle |
| zoom-backlash | L'erreur causée par l'écart de vitesse, le nombre d'étapes à compenser lorsque la direction du moteur change et les données obtenues selon l'essai |
| zoom-démarrage-vitesse | La vitesse de départ du moteur à pas, en PPS |
| zoom-étape-max | La plage de mouvement efficace du moteur, l'unité est le nombre d'étapes |
| zoom-ppw | Régler ms41908 sortie pwm de série, 0-255, plus la valeur, plus la capacité d'entraînement est forte, ajuster en fonction de la charge moteur |
| zoom-phmode | Définir ms41908 sortie PWM waveform correction phase, généralement pas configuré, il dépend de la situation |
| zoom-micro | Définissez le nombre de microétapes, divisé en 64, 128, 256 subdivisions, la valeur par défaut est 256 subdivisions |
| zoom-1-2phase- excitation | Le mode moteur par défaut est excitation de phase 2-2, ce paramètre peut être configuré en utilisant une excitation de phase 1-2, par exemple zoom-1-2phase-excitation; |
| zoom-dir- en face | Si la direction actuelle du mouvement moteur est opposée à la courbe de mise au point réelle, ce paramètre peut être configuré pour inverser la direction du mouvement moteur, par exemple zoom-dir-opposite; |

**Description de l'optocoupleur:**

<!-- Source: English PDF p170, table unit 1228 -->

| Nom du membre | descriptif |
| --- | --- |
| zoom-pic | La broche C de l'optocoupler est utilisée pour détecter la transition de niveau. Le point de jonction de la transition de niveau est le point d'origine de l'optocoupleur |
| zoom-min- pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |
| zoom-min- pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |

Remarque : L'objectif sans positionnement de l'optocoupleur n'a pas besoin de configurer les paramètres de l'optocoupleur.

#### 13.2.4 Description de ZOOM1: {#1324-zoom1-description}

<!-- Source: English PDF p171, table unit 1231 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation-zoom1 | Indique s'il faut utiliser la fonction de zoom1, certains objectifs supportent le contrôle de 2 zooms |
| zoom1-bouton utilisé | Chaque puce ms41908 peut conduire deux moteurs à pas, les groupes de broches correspondants sont appelés "ab" et "cd", selon la configuration réelle de connexion matérielle |
| zoom1-backlash | L'erreur causée par l'écart de vitesse, le nombre d'étapes à compenser lorsque la direction du moteur change et les données obtenues selon l'essai |
| zoom1-démarrage-vitesse | La vitesse de départ du moteur à pas, en PPS |
| zoom1-étape-max | La plage de mouvement efficace du moteur, l'unité est le nombre d'étapes |
| zoom1-ppw | Régler ms41908 sortie pwm de série, 0-255, plus la valeur, plus la capacité d'entraînement est forte, ajuster en fonction de la charge moteur |
| zoom1-phmode | Définir ms41908 sortie PWM waveform correction phase, généralement pas configuré, il dépend de la situation |
| zoom1-micro | Définissez le nombre de microétapes, divisé en 64, 128, 256 subdivisions, la valeur par défaut est 256 subdivisions |
| zoom1-1-2phase- excitation | Le mode d'excitation moteur par défaut est excitation de phase 2-2, ce paramètre peut être configuré en utilisant une excitation de phase 1-2, par exemple zoom1-1-2phase-excitation; |
| zoom1-dir- en face | Si la direction du mouvement moteur actuel est opposée à la courbe de mise au point réelle, ce paramètre peut être configuré pour inverser la direction du mouvement moteur ag. zoom1-dir-opposite; |

**Description de l'optocoupleur:**

<!-- Source: English PDF p171, table unit 1233 -->

| Nom du membre | descriptif |
| --- | --- |
| zoom1-pic | La broche C de l'optocoupler est utilisée pour détecter la transition de niveau. Le point de jonction de la transition de niveau est le point d'origine de l'optocoupleur |
| zoom1-pia | La broche A de l'optocoupleur conduit la photodiode. Lorsque l'optocoupleur est étalonné, il faut la tirer et la retirer pendant le fonctionnement normal, sinon la photodiode affectera l'imagerie. |
| zoom1-pie | Lorsque le matériel est conçu, il peut être directement mis à la terre. S'il est conçu pour être contrôlé par gpio, il doit configurer la broche pour être de bas niveau. |
| zoom1- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |
| zoom1- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |

Remarque : L'objectif sans positionnement de l'optocoupleur n'a pas besoin de configurer les paramètres de l'optocoupleur.

#### 13.2.5 Description du PIRIS: {#1325-piris-description}

<!-- Source: English PDF p172, table unit 1236 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation-p-iris | Indique s'il faut utiliser la fonction de P-IRIS |
| broche utilisée par le piris | Chaque puce ms41908 peut conduire deux moteurs à pas, les groupes de broches correspondants sont appelés "ab" et "cd", selon la configuration réelle de connexion matérielle |
| Piris-backlash | L'erreur causée par l'écart de vitesse, le nombre d'étapes à compenser lorsque la direction du moteur change et les données obtenues selon l'essai réel de la lentille |
| vitesse de démarrage du piris | La vitesse de départ du moteur à pas, en PPS |
| Piris-step-max | La plage de mouvement efficace du moteur, l'unité est le nombre d'étapes |
| Piris-ppw | Régler ms41908 sortie pwm de série, 0-255, plus la valeur, plus la capacité d'entraînement est forte, ajuster en fonction de la charge moteur |
| mode piris-ph | Définir ms41908 sortie PWM waveform correction phase, généralement pas configuré, il dépend de la situation |
| Piris-micro | Définissez le nombre de microétapes, divisé en 64, 128, 256 subdivisions, la valeur par défaut est 256 subdivisions |
| piris-1-2phase- excitation | Le mode d'excitation moteur par défaut est excitation de phase 2-2, ce paramètre peut être configuré en utilisant une excitation de phase 1-2, par exemple piris-1-2phase-excitation; |
| piris-dir... en face | Si la direction du mouvement moteur actuel est opposée à la courbe de mise au point réelle, ce paramètre peut être configuré pour inverser la direction du mouvement moteur, ag. piris-dir-opposite; |

**Description de l'optocoupleur:**

<!-- Source: English PDF p173, table unit 1238 -->

| Nom du membre | descriptif |
| --- | --- |
| Piris-pic | La broche C de l'optocoupler est utilisée pour détecter la transition de niveau. Le point de jonction de la transition de niveau est le point d'origine de l'optocoupleur |
| Piris-pia | La broche A de l'optocoupleur conduit la photodiode. Lorsque l'optocoupleur est étalonné, il faut la tirer et la retirer pendant le fonctionnement normal, sinon la photodiode affectera l'imagerie. |
| piris-pie | Lorsque le matériel est conçu, il peut être directement mis à la terre. S'il est conçu pour être contrôlé par gpio, il doit configurer la broche pour être de bas niveau. |
| - Piris-min- pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |
| - Piris-min- pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |

Remarque : L'objectif sans positionnement de l'optocoupleur n'a pas besoin de configurer les paramètres de l'optocoupleur.

#### 13.2.6 Description du DCIRIS: {#1326-dciris-description}

<!-- Source: English PDF p173, table unit 1241 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation-dc-iris | Indique s'il faut utiliser la fonction de DC-IRIS |
| vd_iris-gpios | Pin d'impulsion synchrone pour les registres liés à l'ouverture DC pour prendre effet |
| dc-iris-réservé-polarité | Réglage de la polarité d'ouverture DC, si 0 signifie que l'ouverture est entièrement ouverte, vous pouvez définir cette propriété pour inverser |
| dc-iris-max-log | La plage de valeurs cible de l'iris DC est 0~1023, la plage effective réelle peut être relativement petite, ce paramètre peut être configuré pour limiter la plage effective |

#### 13.2.7 Brève description du type de données {#1327-brief-description-of-data-type}

##### 13.2.7.1 structure spi_driver {#13271-struct-spi_driver}

[Description]

Définir les informations du pilote de périphérique de la plate-forme

[Définition]

```text
  struct spi_driver {
          int (*probe)(struct spi_device *spi);
          int (*remove)(struct spi_device *spi);
          struct device_driver driver;
          const struct spi_device_id *id_table;
  };
```

[Membre clé]

<!-- Source: English PDF p174, table unit 1249 -->

| Nom du membre | descriptif |
| --- | --- |
| @driver | Le pilote struct device_driver contient principalement le nom du pilote et of_match_table pour la correspondance avec les périphériques enregistrés par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Si le noyau n'utilise pas of_match_table et dts les équipements enregistrés pour la correspondance, le noyau utilise la table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  static const struct spi_device_id motor_match_id[] = {
      {"relmon,ms41908", 0 },
      { }
  };
  static struct spi_driver motor_dev_driver = {
      .driver = {
          .name = DRIVER_NAME,
          .of_match_table = of_match_ptr(motor_dev_of_match),
      },
      .probe      = &motor_dev_probe,
      .remove     = &motor_dev_remove,
      .id_table   = motor_match_id,
  };
```

##### 13.2.7.2 struct v4l2_subdev_core_ops {#13272-struct-v4l2_subdev_core_ops}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p175, table unit 1258 -->

| Nom du membre | descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops motor_core_ops = {
      .ioctl = motor_ioctl,
  };
  static const struct v4l2_subdev_ops motor_subdev_ops = {
      .core   = &motor_core_ops,
  };
```

##### 13.2.7.3 struct v4l2_ctrl_ops {#13273-struct-v4l2_ctrl_ops}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p176, table unit 1267 -->

| Nom du membre | descriptif |
| --- | --- |
| .g_volatile_ctrl | Obtenez une nouvelle valeur pour ce contrôle. Généralement seulement pertinentpour les commandes volatiles (et habituellement lues-seulement) comme un contrôle qui retourne la force du signal courant qui change en continu. |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler-&gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### 13.2.8 Description sommaire de l'API {#1328-api-brief-description}

##### 13.2.8.1 xxxx_set_ctrl {#13281-xxxx_set_ctrl}

[description]

Appeler v4l2_control standard pour définir la mise au point, le zoom, la position d'ouverture P

Le pilote implémente les commandes standard v4l2 suivantes :

<!-- Source: English PDF p176, table unit 1275 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | Contrôler la focale, 0 signifie la longueur focale minimale, claire près |
| V4L2_CID_ZOOM_ABSOLUTE | Contrôler le facteur de zoom, 0 signifie que le facteur de zoom est le plus petit et l'angle de vue le plus grand |
| V4L2_CID_IRIS_ABSOLUTE | Contrôler la taille de l'ouverture, 0 signifie que l'ouverture est fermée |
| V4L2_CID_ZOOM_CONTINUOUS | Contrôler le zoom du facteur de zoom1, utilisé lorsque plusieurs groupes de zoom sont contrôlés |

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p176, table unit 1279 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

```text
13.2.8.2   xxxx_ioctl xxxx_compat_ioctl
```

[description]

La fonction de réalisation de l'ioctl personnalisé comprend principalement les informations sur le temps d'obtention de focus, zoom et ouverture P (temps tampon de début et de fin de mouvement). Comme la lentille utilisée n'a pas de dispositif de positionnement, il est nécessaire de remettre à zéro la position du moteur de la lentille si nécessaire.

**Le pilote implémente des commandes personnalisées::**

<!-- Source: English PDF p177, table unit 1284 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | Information sur le temps de focalisation, utilisée pour confirmer si le cadre actuel est le cadre efficace après focalisation |
| RK_VIDIOC_ZOOM_TIMEINFO | Informations sur le temps de zoom, utilisées pour confirmer si le cadre actuel est le cadre efficace après le zoom est terminé |
| RK_VIDIOC_IRIS_TIMEINFO | Les informations temporelles de l'ouverture, utilisées pour confirmer si le cadre actuel est le cadre effectif après le réglage de l'ouverture P |
| RK_VIDIOC_ZOOM1_TIMEINFO | Lorsqu'il y a plusieurs groupes de zoom, l'information sur le temps de zoom1 sert à confirmer si le cadre actuel est le cadre efficace après le zoom. |
| RK_VIDIOC_IRIS_CORRECTION | Réinitialisation de la position d'ouverture, ne fonctionne que sur P-IRIS |
| RK_VIDIOC_FOCUS_CORRECTION | Réinitialisation de la position focale |
| RK_VIDIOC_ZOOM_CORRECTION | Redéfinir la position de zoom |
| RK_VIDIOC_ZOOM1_CORRECTION | Double zoom, deuxième groupe de zoom position réinitialise |
| RK_VIDIOC_FOCUS_SET_POSITION | Régler la position de mise au point |
| RK_VIDIOC_ZOOM_SET_POSITION | Définir les paramètres de focus suivants et réaliser le zoom multi-étapes et le lien de focus selon la courbe de zoom |

Remarque :

1\. Afin de résoudre le problème de l'inexactitude de la position absolue du moteur causée par l'écart de vitesse, en fixant une direction comme direction positive et l'autre comme direction négative, la position initiale du rapport est coincée dans la direction positive. Lorsque le moteur va dans la direction négative, il doit aller plus que le rapport. Le nombre d'étapes de dégagement est n, puis le nombre d'étapes dans la direction positive est n, de sorte que le train peut rester coincé dans la direction positive, qui est appelée callback. Le callback assure l'exactitude de la position absolue. Cependant, le nombre d'étapes de rappel est plus grand que l'écart de vitesse. Lors de la mise au point manuelle ou automatique, si vous déplacez dans la direction négative pour plusieurs fois, le callback continu donnera aux gens la sensation de jitters, de sorte que vous ne pouvez pas callback chaque fois que vous bougez dans la direction négative. Les nouvelles interfaces RK_VIDIOC_FOCUS_SET_POSITION et RK_VIDIOC_ZOOM_SET_POSITION sont déterminées par l'algorithme af s'il faut rappeler. Les commandes standard v4l2 V4L2_CID_FOCUS_ABSOLUTE et V4L2_CID_ZOOM_ABSOLUTE ne rappellent pas et ne sont utilisées qu'en mode manuel. RK_VIDIOC_ZOOM_SET_POSITION contient des paramètres de focus et zoom. Le focus est réglé synchronement pendant le processus de zoom pour rendre l'image excessivement naturelle.

2\. Afin de résoudre l'écart de vitesse au début, en configurant le focus-backlash, en marchant dans la direction négative, prendre plus de mesures de l'écart de vitesse pour compenser l'écart de vitesse. Cependant, en raison de la différence individuelle de l'écart de vitesse de la lentille, il y a une erreur dans l'étalonnage et la charge de travail de calibrage est grande, donc ce paramètre est rejeté. Le lecteur conserve sa conception, et il peut encore être utilisé si la précision de position du moteur n'est pas élevée.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p178, table unit 1294 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | sortie |

[valeur de retour]

<!-- Source: English PDF p178, table unit 1296 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### 13.2.9 Étapes de migration {#1329-drive-migration-steps}

Pour les puces de pilote contrôlées par SPI, vous pouvez utiliser le cadre SPI pour la migration des pilotes de périphérique, MS41908 comme référence. Référence du pilote: / kernel/drivers/media/spi/ms41908.c

Les étapes de migration sont les suivantes:

**1.Mise en œuvre de la partie standard du pilote sous-appareil spi.**

1.1 Selon la description de la structure spi_driver, les parties suivantes sont principalement réalisées:

struct pilote.nom

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction de sonde:

1) Acquisition de ressources d'équipement, principalement pour obtenir des ressources DTS, référence MS41908 enregistrement de périphérique(DTS);

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

1.2) Obtenir les paramètres de configuration liés au moteur, qui sont définis en fonction des exigences de la puce et essayer de rendre les paramètres liés au mouvement du moteur configurable.

2\. hrtimer_init, initialisation Timer, ms41908 utilise le signal vd comme signal de déclenchement. Le minuteur est utilisé pour fixer la période de chaque vd, ce qui est pratique pour le fonctionnement. Le registre de ms41908 prend effet après le signal vd. Chaque fois que la valeur du registre doit être modifiée, il peut être avancé avant le signal vd. Registre de configuration. Il convient de noter que la vitesse de mouvement et le nombre d'étapes de mouvement configurées par le registre doivent être dans la plage de la période vd, et le nombre d'étapes qui dépassent la période vd sera perdu.

3)init_completion,Le mécanisme de synchronisation est réalisé par achèvement. Pour le même moteur, la prochaine opération ne peut être effectuée qu'après la dernière opération.

4\. Initialisation de l'appareil v4l2 et de l'entité média

v412 sous-appareil: v4l2_i2c_subdev_init, le pilote exige que subdev ait son propre nœud de périphérique pour que rkaiq puisse accéder au mode utilisateur et réalise le contrôle du moteur à travers ce noeud de périphérique;

entité média : media_entity_init ;

5\. Nom du périphérique & #160;:

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           motor->module_index, facing,
           DRIVER_NAME);
```

**2.L'application v412 sous-pilote de dispositif, principalement mettre en œuvre les 2 membres suivants**:

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Se référer aux instructions v4l2_subdev_core_ops pour implémenter la fonction callback, principalement implémenter les fonctions callback suivantes :

```text
  .ioctl
  .compat_ioctl32
```

2.2 Consultez les instructions v4l2_ctrl_ops pour implémenter la fonction callback, principalement pour implémenter les fonctions callback suivantes :

```text
.g_volatile_ctrl
.s_ctrl
```

## 14. Lecteur DC-IRIS {#14-dc-iris-drive}

Par rapport à P-IRIS, DC-IRIS ne peut pas connaître avec précision la taille de l'ouverture d'ouverture. En général, la scène est entièrement ouverte par défaut. Lorsque l'exposition est ajustée au minimum, l'image est encore surexposée, puis entre dans le réglage de l'ouverture. Lorsque l'exposition est réglée au maximum, l'image est toujours sous exposition, entrez le réglage de l'ouverture. Le moteur DC-IRIS est un moteur DC, qui tamponne la vitesse de réglage du moteur par la rétroaction négative du dispositif Hall. Pour le moteur, tant que le moteur est commandé par un PWM, lorsque le cycle de travail du PWM est inférieur à 20%, l'iris se ferme lentement jusqu'à ce qu'il soit complètement fermé. Plus le cycle de service est petit, plus l'iris se ferme rapidement; lorsque le cycle de service est supérieur à L'ouverture de 40% s'ouvre lentement, plus le cycle de service est grand, plus la vitesse d'ouverture est rapide; l'ouverture dans la plage de 20% ~ 40% est en état de cale. Les 20 % et 40 % ne sont pas des valeurs fixes, qui sont liées à la fréquence de pwm et à la précision des appareils matériels réels. Pilote de référence: /kernel/drivers/media/i2c/hall-dc-motor.c

### 14.1 Enregistrement des dispositifs DC-IRIS (DTS) {#141-dc-iris-device-registration-dts}

```text
  hal_dc_motor: hal_dc_motor{
          status = "okay";
          compatible = "rockchip,hall-dc";
          pwms = <&pwm6 0 2500 0>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
  };
  &pwm6 {
          status = "okay";
          pinctrl-names = "active";
          pinctrl-0 = <&pwm6m0_pins_pull_down>;
  };
  &i2c1 {
      imx334: imx334@1a {
          ...
          lens-focus = <&hal_dc_motor>;
          ...
      }
  }
```

#### 14.1.1 Brève description du type de données {#1411-brief-description-of-data-type}

##### 14.1.1.1 Structure platform_driver {#14111-struct-platform_driver}

[Description]

Définir les informations du pilote de périphérique de la plate-forme

[Définition]

```text
  struct platform_driver {
          int (*probe)(struct platform_device *);
          int (*remove)(struct platform_device *);
          void (*shutdown)(struct platform_device *);
          int (*suspend)(struct platform_device *, pm_message_t state);
          int (*resume)(struct platform_device *);
          struct device_driver driver;
          const struct platform_device_id *id_table;
          bool prevent_deferred_probe;
  };
```

[Membre clé]

<!-- Source: English PDF p181, table unit 1336 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote struct device_driver contient principalement le nom du pilote et of_match_table pour la correspondance avec les périphériques enregistrés par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Si le noyau n'utilise pas of_match_table et dts les équipements enregistrés pour la correspondance, le noyau utilise la table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  #if defined(CONFIG_OF)
  static const struct of_device_id motor_dev_of_match[] = {
      { .compatible = "rockchip,hall-dc", },
      {},
  };
  #endif
  static struct platform_driver motor_dev_driver = {
      .driver = {
          .name = DRIVER_NAME,
          .owner = THIS_MODULE,
          .of_match_table = of_match_ptr(motor_dev_of_match),
      },
      .probe = motor_dev_probe,
      .remove = motor_dev_remove,
  };
  module_platform_driver(motor_dev_driver);
```

##### 14.1.1.2 struct v4l2_subdev_core_ops {#14112-struct-v4l2_subdev_core_ops}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p182, table unit 1345 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops motor_core_ops = {
      .ioctl = motor_ioctl,
  };
  static const struct v4l2_subdev_ops motor_subdev_ops = {
      .core   = &motor_core_ops,
  };
```

##### 14.1.1.3 structure v4l2_ctrl_ops {#14113-struct-v4l2_ctrl_ops}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p182, table unit 1354 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler-&gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### 14.1.2 Brève description de l'API {#1412-api-brief-description}

##### 14.1.2.1 xxxx_set_ctrl {#14121-xxxx_set_ctrl}

[description]

Appelez la position standard v4l2_control iris, l'iris DC ne peut pas connaître la position spécifique de l'iris, la valeur définie ici est le rapport de droits de pwm.

Les commandes standard v412 suivantes sont mises en œuvre :

<!-- Source: English PDF p183, table unit 1362 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| V4L2_CID_IRIS_ABSOLUTE | Réglez le cycle de fonctionnement du pwm qui commande l'iris, plage (0 ~ 100) |

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p183, table unit 1366 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p183, table unit 1368 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
14.1.2.2   xxxx_ioctl xxxx_compat_ioctl
```

[description]

Actuellement, il n'y a pas de définition privée à mettre en œuvre et l'enregistrement du cadre v412 est nécessaire pour mettre en oeuvre des fonctions vides.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p184, table unit 1375 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p184, table unit 1377 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### 14.1.3 Étapes de migration {#1413-drive-migration-steps}

Référence du pilote: /kernel/drivers/media/i2c/hall-dc-motor.c

Les étapes de migration sont les suivantes:

**1. Mettre en œuvre la partie standard du pilote de sous-dispositif de plate-forme.**

1.1 D'après la description de la struct platform_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. l'acquisition de ressources d'appareils, principalement pour obtenir des ressources DTS, se réfère à l'enregistrement DC-IRIS des appareils (DTS);

1.1) Définition de ressources privées RK, méthodes de nommage telles que la puce à roche, caméra-module-xxx, principalement pour fournir des paramètres d'équipement et de l'équipement de caméra à correspondre. À 1.2) Pour obtenir des ressources pwm, veillez à savoir si le noeud pwm est activé.

2\. Initialisation de l'appareil v4l2 et de l'entité multimédia.

v412 sous-appareil: v4l2_i2c_subdev_init, le pilote exige que subdev ait son propre nœud de périphérique pour que rkaiq puisse accéder au mode utilisateur et réalise le contrôle du moteur à travers ce noeud de périphérique;

entité média : media_entity_init ;

3\. Nom du périphérique Flash :

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           motor->module_index, facing,
           DRIVER_NAME);
```

**2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants**:

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
  ioctl
  .compat_ioctl32
```

Le callback n'a pas besoin actuellement d'implémenter des commandes spécifiques, mais en tant que sous-dispositif de v412, la fonction opération doit être implémentée, donc une fonction vide est implémentée ici.

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl et .s_ctrl implémentent les commandes suivantes avec le contrôle standard v412 :

<!-- Source: English PDF p185, table unit 1403 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_IRIS_ABSOLUTE | Réglez le cycle de fonctionnement du pwm qui commande l'iris, plage (0 ~ 100) |

## 15. pilote RK-IRCUT {#15-rk-ircut-driver}

L'IRCUT est commandé par deux fils. Une alimentation de 3,5v ~6v est appliquée aux deux fils. L'IRCUT peut être commuté en inversant les pôles positifs et négatifs de l'alimentation IRCUT et en respectant le temps de puissance de 100ms±10%. Le pilote contrôle la direction de sortie du courant du pilote moteur à travers deux gpio. Les commandes gpio sont ouvertes (ligne rouge) et proches (ligne noire). Le courant se déplace d'ouvert à fermé, qui est le filtre coupe infrarouge, fonctionnant pendant la journée; le courant se déplace de près à ouvert, qui est une feuille de verre blanc et fonctionne la nuit.

### 15.1 Enregistrement des dispositifs RK-IRCUT (DTS) {#151-rk-ircut-device-registration-dts}

```text
  cam_ircut0: cam_ircut {
          status = "okay";
          compatible = "rockchip,ircut";
          ircut-open-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;
          ircut-close-gpios  = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
  };
  &i2c1 {
      imx334: imx334@1a {
          ...
          ir-cut = <&cam_ircut0>;
          ...
      }
  }
```

#### 15.1.1 Brève description du type de données {#1511-brief-description-of-data-type}

##### 15.1.1.1 struct platform_driver {#15111-struct-platform_driver}

[Description]

Définir les informations du pilote de périphérique de la plate-forme

[Définition]

```text
  struct platform_driver {
          int (*probe)(struct platform_device *);
          int (*remove)(struct platform_device *);
          void (*shutdown)(struct platform_device *);
          int (*suspend)(struct platform_device *, pm_message_t state);
          int (*resume)(struct platform_device *);
          struct device_driver driver;
          const struct platform_device_id *id_table;
          bool prevent_deferred_probe;
  };
```

[Membre clé]

<!-- Source: English PDF p187, table unit 1415 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote struct device_driver contient principalement le nom du pilote et of_match_table pour la correspondance avec les périphériques enregistrés par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Si le noyau n'utilise pas of_match_table et dts les équipements enregistrés pour la correspondance, le noyau utilise la table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  #if defined(CONFIG_OF)
  static const struct of_device_id ircut_of_match[] = {
      { .compatible = "rockchip,ircut", },
      {},
  };
  #endif
  static struct platform_driver ircut_driver = {
      .driver = {
          .name = RK_IRCUT_NAME,
          .of_match_table = of_match_ptr(ircut_of_match),
      },
      .probe = ircut_probe,
      .remove = ircut_drv_remove,
  };
  module_platform_driver(ircut_driver);
```

##### 15.1.1.2 Structure v4l2_subdev_core_ops {#15112-struct-v4l2_subdev_core_ops}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p188, table unit 1424 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops ircut_core_ops = {
      .ioctl = ircut_ioctl,
  };
  static const struct v4l2_subdev_ops ircut_subdev_ops = {
      .core   = &ircut_core_ops,
  };
```

##### 15.1.1.3 struct v4l2_ctrl_ops {#15113-struct-v4l2_ctrl_ops}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p188, table unit 1433 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler-&gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops ircut_ctrl_ops = {
      .s_ctrl = ircut_s_ctrl,
  };
```

#### 15.1.2 Description sommaire de l'API {#1512-api-brief-description}

##### 15.1.2.1 xxxx_set_ctrl {#15121-xxxx_set_ctrl}

[description]

Appelez la norme v4l2_control pour changer IRCUT.

Les commandes standard v412 suivantes sont mises en œuvre :

<!-- Source: English PDF p189, table unit 1441 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| V4L2_CID_BAND_STOP_FILTER | 0 est l'état CLOSE, la lumière infrarouge peut entrer; 3 est l'état OUVERT, la lumière infrarouge ne peut pas entrer; |

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p189, table unit 1445 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p189, table unit 1447 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
15.1.2.2   xxxx_ioctl xxxx_compat_ioctl
```

[description]

Actuellement, il n'y a pas de définition privée à mettre en œuvre et l'enregistrement du cadre v412 est nécessaire pour mettre en oeuvre des fonctions vides.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p190, table unit 1454 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p190, table unit 1456 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### 15.1.3 Étapes de migration {#1513-drive-migration-steps}

Référence du pilote: /kernel/drivers/media/i2c/rk_ircut.c

Les étapes de migration sont les suivantes:

**1. Mettre en œuvre la partie standard du pilote de sous-dispositif de plate-forme.**

1.1 D'après la description de la struct platform_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. L'acquisition de ressources en matériel, principalement pour obtenir des ressources du SRD, fait référence à l'enregistrement du matériel RK-IRCUT (SRD);

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

1.2) Obtenir des ressources gpio ouvertes et étroites;

2\. init_completion, le mécanisme de synchronisation est réalisé par achèvement. Puisqu'il faut environ 100ms pour changer l'IRCUT, le mécanisme de synchronisation de l'achèvement est nécessaire pour s'assurer que le dernier commutateur IRCUT a été terminé avant que l'opération puisse être effectuée à nouveau;

3\. Créer une file d'attente de travail et placer l'opération de commutation sur la file d'attente de travail pour éviter le blocage à long terme;

4\. Initialisation de l'appareil v4l2 et de l'entité multimédia.

v412 sous-appareil: v4l2_i2c_subdev_init, le pilote exige que subdev ait son propre nœud de périphérique pour que rkaiq puisse accéder, et contrôle IRCUT à travers ce noeud de périphérique;

entité média : media_entity_init ;

```text
  sd->entity.function = MEDIA_ENT_F_LENS;
  sd->entity.flags = 1;//flag is fixed to 1, used to distinguish other sub-devices of MEDIA_ENT_F_LENS type
```

5\. Nom du périphérique & #160;:

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           ircut->module_index, facing,
           RK_IRCUT_NAME);
```

**2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants**:

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
  .ioctl
  .compat_ioctl32
```

Ce callback n'a pas besoin actuellement d'implémenter des commandes privées, mais l'enregistrement du cadre v412 l'exige, donc une fonction vide est implémentée et le contenu de la fonction peut être complété en fonction des besoins à l'avenir.

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.s_ctrl
```

.s_ctrl implémente les commandes suivantes avec le contrôle standard v4l2 :

<!-- Source: English PDF p191, table unit 1488 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_BAND_STOP_FILTER | 0 est l'état CLOSE, la lumière infrarouge peut entrer; 3 est l'état OUVERT, la lumière infrarouge ne peut pas entrer; |

## 16. outil media-ctl v4l2-ctl {#16-media-ctl-v4l2-ctl-tool}

L'outil media-ctl fonctionne à travers des dispositifs multimédias tels que /dev/medio0. Il gère le format, la taille et le lien de chaque noeud dans la topologie des médias.

L'outil v4l2-ctl est pour les appareils vidéo tels que /dev/video0 et /dev/video1. Il effectue une série d'opérations telles que set_fmt, reqbuf, qbuf, dqbuf, stream_on, stream_off, etc. sur l'appareil vidéo.

Pour une utilisation spécifique, veuillez consulter les informations d'aide de la commande. Voici quelques utilisations courantes.

1\. Topologie d'impression

```text
  media-ctl -p -d /dev/media0
```

Remarque : Il y a beaucoup de nœuds périphériques dans isp2, et les nœuds media0/media1/media2 peuvent exister. Vous devez énumérer et afficher les informations de périphérique un par un.

2\. Lien

```text
  media-ctl -l'"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[0]'
  media-ctl -l'"rkisp-isp-subdev":2->"rkisp_mainpath":0[1]'
```

Remarque : Déconnectez le chemin d'ispp, link to main_path, saisissez l'image brute de main_path, media-ctl n'ajoute pas -d pour spécifier le périphérique, la valeur par défaut est /dev/media0 périphérique, vous devez confirmer quel périphérique rkisp-isp-subdev est accroché sur le noeud, c'est habituellement /dev/media1.

3\. Modifier fmt/size

```text
  media-ctl -d /dev/media0 \
  --set-v4l2'"ov5695 7-0036":0[fmt:SBGGR10_1X10/640x480]'
```

Remarque : Vous devez confirmer quel périphérique multimédia le nœud de l'appareil photo (ov5695 7-0036) est monté.

4\. Réglez fmt et saisissez le cadre

```text
  v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=720,height=480,pixelformat=NV12 \
  --stream-mmap=3 \
  --stream-skip=3 \
  --stream-to=/tmp/cif.out \
  --stream-count=1 \
  --stream-poll
```

5\. Régler l'exposition, le gain et les autres contrôles

```text
  v4l2-ctl -d /dev/video3 --set-ctrl'exposure=1216,analogue_gain=10'
```

Note : Le pilote isp appellera la commande de contrôle du sous-appareil de l'appareil photo, de sorte que le périphérique spécifié comme vidéo3 (main_path ou self_path) peut être réglé à l'exposition, vicap n'appellera pas la commande de contrôle du sous-appareil de l'appareil photo, et le réglage de la commande directement sur le nœud d'acquisition échouera. La bonne façon est de trouver le noeud de périphérique de l'appareil photo est /dev/v4l-subdevX et de configurer directement le nœud terminal.

## 17. Guide d'optimisation de la mémoire RV1109/RV1126 {#17-rv1109rv1126-memory-optimization-guide}

```text
MIPI -> DDR_1 -> ISP -> DDR_2 -> ISPP(TNR) -> DDR_3 -> ISPP(NR&Sharp) -> DDR_4 -> ISPP(FEC) -> DDR_5
```

1\. DDR_1: Vicap données brutes est écrit à ddr, ou isp mipi données brutes est écrit à ddr, et isp lit les données brutes de ddr pour le traitement

Mémoire occupée: buf_cnt * buf_size * N, (N = 1: mode linéaire, 2: hdr2 mode frame 3: hdr3 mode frame).

buf_size: ALIGN(largeur * bpp / 8, 256) * hauteur; //bpp est la largeur du bit, brut8 brut10 ou brut12

buf_cnt : 4 par défaut, définir le code de bibliothèque aiq hwi/isp20/CamHwIsp20.h, 3 au moins.

```text
#define ISP_TX_BUF_NUM 4
#define VIPCAP_TX_BUF_NUM 4
```

config vicap périphérique ROCKCHIP_CIF_USE_NONE_DUMMY_BUF pour réduire un buf interne

2\. DDR_2: isp fbc yuv420 et les données de gain sont écrites à ddr, et ispp lit à partir de ddr pour le traitement

Mémoire occupée: buf_size * buf_cnt

```text
buf_size: ALIGN(width, 64) * ALIGN(height, 128) / 16 + ALIGN(width, 16) * ALIGN(hieght, 16) * 1.5625
```

buf_cnt: 4 bufs en mode tnr 3to1, 3 bufs en mode 2to1, le mode est configuré en iq xml

Si la fonction motion est activée, une sortie à l'échelle, l'échantillonnage mxn supporte les options de configuration XML 4x8 et 8x8 IQ.

buf_size:ALIGN(largeur / m, 16) * (hauteur / n) * 1.5

buf_cnt: par défaut 6, dépend de la requête vidéo de la demande vidéo de la société AIQ self_path.

3\. DDR_3: ispp tnr fbc yuv420 et obtenir des données écrites sur ddr, ispp NR&amp;Sharp lit et traite à nouveau depuis ddr

Mémoire occupée: buf_size * buf_cnt

```text
buf_size: ALIGN(width, 64) * ALIGN(height, 128) / 16 + ALIGN(width, 16) * ALIGN(hieght, 16) * 1.5625
```

buf_cnt: 2, qui est le plus petit

4\. DDR_4: ispp NR&amp;Sharp yuyv données est écrit à ddr, et ispp fec est lu à partir de ddr pour le traitement

Mémoire occupée : buf_size * buf_cnt (la fonction féc n'est pas ouverte et n'occupe pas de mémoire)

```text
buf_size: width * height * 2
```

buf_cnt: 2, qui est le plus petit

5\. DDR_5: tampon image de sortie 4 canaux ispp, la taille du tampon est calculée en fonction de la résolution, du format et de la valeur de buf_cnt définie par l'utilisateur

La buf_cnt ci-dessus est l'endroit où la mémoire peut être configurée de manière optimale

isp cma mémoire de taille réservée, peut configurer plus de mémoire et obtenir la taille réelle après l'application de caméra en cours d'exécution.

```text
  isp_reserved: isp {
      compatible = "shared-dma-pool";
      inactive;
      reusable;
      size = <0x10000000>;//256M and need 4M align
  };
  enable cma debug
  +++ b/arch/arm/configs/rv1126_defconfig
  @@ -62,6 +62,8 @@ CONFIG_IOSCHED_BFQ=y
   CONFIG_KSM=y
   CONFIG_DEFAULT_MMAP_MIN_ADDR=32768
   CONFIG_CMA=y
  +CONFIG_CMA_DEBUG=y
  +CONFIG_CMA_DEBUGFS=y
  one page is 4K, 26091 page is 104364K and need 4M align, so config 104M to
  isp_reserved
  [root@RV1126_RV1109:/sys/kernel/debug/cma/cma-isp@0]# ls
  alloc  base_pfn  bitmap  count free  maxchunk order_per_bit  used
  [root@RV1126_RV1109:/sys/kernel/debug/cma/cma-isp@0]# cat used
  26091
```

## 18. Guide d'optimisation des délais RV1109/RV1126 {#18-rv1109rv1126-delay-optimization-guide}

**1 ,config vicap ligne d'attente**

config wait-line to vicap node on dts, tel que la hauteur est 1520, et wait-line est 760, le tampon est sortie à l'avance sur l'isp après la moitié de l'image est recueillie. Ajustez la ligne d'attente en fonction de la vitesse à laquelle l'isp lit le tampon.

```text
&rkcif_mipi_lvds {
wait-line = <760>;
};
```

Il peut également être configuré par la commande suivante, qui prend en charge la configuration dynamique

```text
  echo 1000 > /sys/devices/platform/rkcif_mipi_lvds/wait_line
```

Note : La configuration de la ligne d'attente est trop petite, l'isp accède trop tôt à la mémoire tampon, et certaines données n'ont pas encore été collectées. La partie du tampon qui n'a pas recueilli les données est tamponnée par l'image précédente. Lorsque l'écran change radicalement, la fin de l'image sera anormale, montrant un état fractionné. Vous devez sélectionner la ligne d'attente appropriée en fonction du test réel.

**2 ,config isp wait-line**

config wait-line to isp node on dts, tel que height is 1520, and wait-line is 760, that the image is processed to line 760 output to ispp. Ajustez la ligne d'attente en fonction du temps de traitement des FSI et du temps de traitement ISPP.

```text
&rkisp_vir0 {
wait-line = <760>;
};
```

Configurer également /sys/module/video_rkisp/parameters/wait_line pour debug,configurer avant ISP vidéo open.

NOTE : La configuration de la ligne d'attente est trop petite et la vitesse de traitement ISPP est plus rapide que ISP, en raison de l'utilisation du format de compression FBC, situation de maintien. Fonction de mouvement et multi-capteurs ne supportent pas cela.

**3 .config ispp wait-line pour quatre flux de sortie**

config wait-line to ispp node on dts, tel que height is 1520, and wait-line is 896, that the image is processed to line 896 output to the backend. Ajustez la ligne d'attente en fonction du temps de traitement ISPP (nr ou fec) et du temps de traitement du backend.

```text
&rkispp_vir0 {
     status = "okay";
     wait-line = <896>;
};
```

Config /sys/module/video_rkispp/parameters/wait_line pour debug,config avant ischp video open.

Remarque : La configuration de la ligne d'attente est trop petite et la vitesse de traitement du back-end est plus rapide que ISPP, le traitement de l'image back-end sera anormale. Le multi-sensor n'est pas pris en charge.

**4=Améliorer la vitesse de traitement du matériel**

1) Améliorer l'information

drivers/media/platform/rockchip/isp/hw.c

```text
static const struct isp_clk_info rv1126_isp_clk_rate[] = {
{
.clk_rate = 20,
.refer_data = 0,
}, {
.clk_rate = 600,
.refer_data = 1920, //width
}, {
.clk_rate = 600,
.refer_data = 2688,
}, {
.clk_rate = 600,
.refer_data = 3072,
}, {
.clk_rate = 600,
.refer_data = 3840,
}
};
```

drivers/media/platform/rockchip/ispp/hw.c

```text
static const struct ispp_clk_info rv1126_ispp_clk_rate[] = {
{
.clk_rate = 150,
.refer_data = 0,
}, {
.clk_rate = 500,
.refer_data = 1920 //width
}, {
.clk_rate = 500,
.refer_data = 2688,
}, {
.clk_rate = 500,
.refer_data = 3072,
}, {
.clk_rate = 500,
.refer_data = 3840,
}
};
```

2) Désactiver l'iommu et utiliser la mémoire réservée

```text
&rkisp_mmu {
status = "disabled";
};
  &rkisp {
        memory-region = <&isp_reserved>;
  };
&rkispp_mmu {
status = "disabled";   };
  &rkispp {
        memory-region = <&isp_reserved>;
  };
```

## 19. FAQ {#19-faq}

### 19.1 Comment mettre à jour séparément la version du pilote {#191-how-to-update-the-driver-version-separately}

1.format nouveau patch du noyau sdk

```text
git format-patch A..B drivers/media/common drivers/media/v4l2-core drivers/media/platform/rockchip drivers/media/i2c include/uapi/linux/rkisp2-config.h include/uapi/linux/rkisp21-config.h include/uapi/linux/rkispp-config.h include/uapi/linux/rkcif-config.h include/uapi/linux/rk-camera-module.h include/uapi/linux/rk_vcm_head.h include/uapi/linux/videodev2.h include/uapi/linux/media-bus-format.h -o tmp_patch
```

2. ajouter le patch à l'ancien noyau sdk

```text
git am tmp_patch/*
```

NOTE:A est l'ancien id de commit du noyau,B est le nouveau id de commit du noyau,tmp_patch est les patchs de sortie.

### 19.2 Comment obtenir le numéro de version du pilote {#192-how-to-get-the-driver-version-number}

Obtenu du journal de démarrage du noyau

```text
  rkisp ffb50000.rkisp: rkisp driver version: v00.01.00
  rkispp ffb60000.rkispp: rkispp driver version: v00.01.00
```

Obtenu par

```text
  cat /sys/module/video_rkisp/parameters/version
  cat /sys/module/video_rkispp/parameters/version
```

### 19.3 Comment juger l'état de chargement du pilote RKISP {#193-how-to-judge-the-rkisp-driver-loading-status}

Si le pilote RKISP est chargé avec succès, les périphériques vidéo et multimédia seront présents dans le répertoire /dev/. Il peut y avoir plusieurs périphériques /dev/video dans le système, et le nœud vidéo enregistré par RKISP peut être interrogé par /sys.

```text
  localhost ~ # grep'' /sys/class/video4linux/video*/name
```

Vous pouvez également utiliser la commande media-ctl pour imprimer la topologie pour vérifier si le pipeline est normal.

Déterminer si le pilote de caméra est chargé avec succès. Lorsque toutes les caméras sont enregistrées, le noyau va imprimer le journal suivant.

```text
  localhost ~ # dmesg | grep Async
  [0.682982] RKISP: Async subdev notifier completed
```

Si vous constatez que le noyau n'a pas la ligne de log du sous-devant d'Async, veuillez d'abord vérifier si le capteur a des erreurs liées et si la communication I2C est réussie.

### 19.4 Comment configurer le format de stockage ISP/VICAP RAW {#194-how-to-configure-ispvicap-raw-storage-format}

ISP :

**rv1109/rv1126:**

Trois modes :

0: mémoire compacte de 8 bits brute12/raw10/raw8

1: brut12/raw10 16bit mémoire un pixel grand endian

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
| 3| 2| 1| 0| -| -| -| -|11|10| 9| 8| 7| 6| 5| 4|
```



2: cru12/raw10 Mémoire 16bit un pixel grand aligner

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0| -| -| -| -|
```



**rk356x:**

Trois modes :

0: mémoire compacte de 8 bits brute12/raw10/raw8

1: brut12/raw10 Mémoire 16bit un pixel peu aligné

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
| -| -| -| -|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
```



2: cru12/raw10 Mémoire 16bit un pixel grand aligner

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0| -| -| -| -|
```



Instructions de contrôle:

aiq augmente le contrôle du mode de stockage, le démarrage du programme aiq configurera le mode de stockage pris en charge selon le modèle du capteur.

rv1109/rv1126: Support pour la version aiq v0x1.0x71.1 et au-dessus rk356x:Support pour la version aiq v2.60.01 et au-dessus

Les utilisateurs peuvent également contrôler le format de stockage en exécutant ioctl sur le périphérique de streaming. Il existe des définitions connexes dans include/uapi/linux/rkisp2-config.h :

```text
  #define RKISP_CMD_GET_CSI_MEMORY_MODE \
      _IOR('V', BASE_VIDIOC_PRIVATE + 100, int)
  #define RKISP_CMD_SET_CSI_MEMORY_MODE \
      _IOW('V', BASE_VIDIOC_PRIVATE + 101, int)
  enum isp_csi_memory {
      CSI_MEM_COMPACT = 0,
      CSI_MEM_WORD_BIG_END = 1,
      CSI_MEM_WORD_LITTLE_ALIGN = 1,
      CSI_MEM_WORD_BIG_ALIGN = 2,
  };
```

- Oui.

**rv1109/rv1126/rk356x:**

Trois modes :

0: mémoire compacte de 8 bits brute12/raw10/raw8

1: brut12/raw10 mémoire 16bit un pixel bas aligné pour rv1126/rv1109/rk356x

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
| -| -| -| -|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
```



2: cru12/raw10 Mémoire 16bit un pixel haut aligné pour rv1126/rv1109/rk356x

```text
|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0| -| -| -| -|
```



note: rv1109/rv1126/rk356x dvp prend en charge uniquement le mode non compact, et peut être réglé en bas ou en haut aligné

Instructions de contrôle:

aiq augmente le contrôle du mode de stockage, le démarrage du programme aiq configurera le mode de stockage pris en charge selon le modèle du capteur.

rv1109/rv1126: Support pour la version aiq v0x1.0x71.1 et au-dessus rk356x:Support pour la version aiq v2.60.01 et au-dessus

Les utilisateurs peuvent également contrôler le format de stockage en exécutant ioctl sur le périphérique de streaming. Il existe des définitions connexes dans include/uapi/linux/rkcif-config.h :

```text
  #define RKCIF_CMD_GET_CSI_MEMORY_MODE \
      _IOR('V', BASE_VIDIOC_PRIVATE + 0, int)
  #define RKCIF_CMD_SET_CSI_MEMORY_MODE \
      _IOW('V', BASE_VIDIOC_PRIVATE + 1, int)
  enum cif_csi_lvds_memory {
      CSI_LVDS_MEM_COMPACT = 0,
      CSI_LVDS_MEM_WORD_LOW_ALIGN = 1,
      CSI_LVDS_MEM_WORD_HIGH_ALIGN = 2,
  };
```

Pour vicap, il peut être configuré par la commande suivante, mais il est utilisé uniquement pour le débogage

Configuré comme non compact, chaque numéro correspond à un canal

```text
  echo 0 0 0 0 > /sys/devices/platform/rkcif_mipi_lvds/compact_test
```

Configuration pour un alignement bas

```text
  echo 0 0 0 0 > /sys/devices/platform/rkcif_mipi_lvds/is_high_align
```

Configuration pour un alignement élevé

```text
  echo 0 0 0 0 > /sys/devices/platform/rkcif_mipi_lvds/is_high_align
```

### 19.5 Comment configurer la réinitialisation anormale de VICAP {#195-how-to-configure-vicap-abnormal-reset}

Le pilote vicap dispose d'un mécanisme de réinitialisation, qui est utilisé pour effectuer une opération de réinitialisation cru sur vicap lorsqu'une situation anormale se produit en vicap. L'utilisation spécifique est la suivante:

**La méthode de configuration pour le noyau-4.19 est la suivante:**

Pour démarrer le mécanisme de réinitialisation, vous devez ajouter des paramètres rockchip et cif-monitor au nœud de périphérique d'interface cif sur les dts. Si les dts ne définissent pas ce paramètre, le mécanisme de réinitialisation n'est pas activé par défaut.

```text
  &rkcif_mipi_lvds {
      status = "okay";
      /* rockchip,cif-monitor = <index0 index1 index2 index3 index4>; */
      rockchip,cif-monitor = <2 2 5 1000 5>;
      port {
          /* MIPI CSI-2 endpoint */
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1 2 3 4>;
          };
      };
  };
```

index0: utilisé pour décrire le mode de réinitialisation, il existe actuellement quatre modes principaux, l'état est le suivant:

<!-- Source: English PDF p201, table unit 1632 -->

| mode | directions |
| --- | --- |
| Idle | ne pas utiliser le moniteur |
| Continuer | Il est utilisé pour la surveillance continue en temps réel de vicap si erreur de mipi et interruption actuelle. Lorsqu'une erreur ou une interruption survient, la réinitialisation vicap est effectuée; le chronomètre de surveillance est initialisé à la fin de l'image lorsque le nombre d'images défini par index1 arrive, puis commence la surveillance. Lorsque le numéro de cadre correspondant est atteint, la surveillance ne peut pas être déclenchée; le minuteur effectue l'échantillonnage et la détection à la période définie par index2; |
| Déclencheur | La réinitialisation n'est déclenchée que lorsqu'une erreur de mipi au niveau du protocole csi2 se produit en vicap. Définissez le nombre de rapports d'erreurs mipi par index4. Lorsque le nombre d'index4 est atteint, l'initialisation du chronomètre de surveillance sera interrompue à la fin de la trame. Une fois la période définie par le paramètre index2 atteinte, une réinitialisation vicap sera réalisée; |
| Bougie | Le mode plug chaud est principalement mis en œuvre pour les puces d'adaptateur auto-machine comme n4/tp6188, qui est utilisé pour résoudre le problème de fragmentation ou de coupure d'image lors du branchement et du débranchement; ce mode a la fonction de mode continu, c'est-à-dire la surveillance continue en temps réel de l'erreur vicap Mipi et de la coupure, vicap réinitialise quand une erreur ou une coupure se produit; le minuteur de surveillance est initialisé à la fin de l'image lorsque le nombre d'images défini par index1 arrive, puis commence la surveillance. Si le numéro d'image correspondant n'est pas atteint, il ne peut pas Trigger monitoring; le chronomètre effectue la détection d'échantillonnage à la période définie par index2; la différence avec continue est que si mipi ne signale pas une erreur et continue à circuler, si le capteur collecté par vicap est réinitialisé et activé par la commande RKMODULE_SET_VICAP_RST_INFO, alors vicap est dans Après avoir obtenu ces informations par RKMODULE_GET_VICAP_RST_INFO, l'opération de réinitialisation sera déclenchée. |

index1: Pour continuer ou hotplug, après avoir collecté le cadre index1, lancez le minuteur de surveillance;

Indice2: La période de la minuterie de surveillance, avec un cadre comme unité, et la période de surveillance est un cadre d'indice2;

Index3: paramètre temps pour la remise en état retardée. Une fois l'erreur vicap csi2 trouvée, la surveillance se poursuit dans le temps défini. Lorsque l'erreur est détectée et qu'elle n'augmente plus, la réinitialisation est effectuée. Après le temps défini, que l'erreur augmente ou non, l'opération de réinitialisation est exécutée immédiatement. L'unité de temps est ms;

Index4: utilisé pour définir le nombre d'occurrences de mipi csi err, après avoir atteint ce nombre, la réinitialisation du déclencheur;

Afin de soutenir la détection d'anomalies à la fois dans le mipi et dans le dvp, le mécanisme de détection d'anomalies a été modifié et doit être mis à jour pour inclure les présentations suivantes:

```text
  media: rockchip: rkcif reset all dev when trigger reset event
      move monitor param to rkcif node
      ag &rkcif {
          status = "okay";
          rockchip,cif-monitor = <3 200 1000 5 0>;
          /*
           * index 0: monitor mode
           *     val: 0 idle
           *          1 Continue mode, detect cut of stream or csi2 err
           *          2 trigger mode, detect csi2 err
           *          3 Hotplug, detect hot plug or cut off stream or csi2 err
           * index 1: monitor cycle
           *     val: timer of monitor cycle, unit ms
           * index 2: error interval
           *     val: time of error keeping, such as 1000,
           *          mean atfer one second error still occur,force reset dev,
           *          the max timer to wait error stop
           * index 3: err_ref_cnt:
           *     val: timer error ref val for reset
           * index 4: reset_by_user
           *     val: set val 1 to control reset by user
           */
      };
      Signed-off-by: Zefa Chen <zefa.chen@rock-chips.com>
      Change-Id: If4da872c7ee3c5140f94e5cf331cab84005361d2
```

détails : 1) configuration "rockchip, moniteur cif" de rkcif_ mipi_lvds déplacée vers le nœud rkcif 2) Supprimer l'index1, Au lieu de cela, commencer la détection après le démarrage du flux 3) Ajouter le paramètre de reset_by_user , réglé à 1, indique que le pilote ne réinitialise pas activement et attend que l'application se réinitialise. L'application forme régulièrement l'ioctl vidéo "RKCIF_CMD_ET_RESET_INFO" pour obtenir l'état de réinitialisation. Lorsque l'état est 1, il indique qu'une réinitialisation est nécessaire. L'application peut appeler l'ioctl "RKCIF_CMD_SET_RESET" au moment approprié pour exécuter l'action de réinitialisation.

**La méthode de configuration pour le noyau-5.10 est la suivante:**

drivers/media/rockchip/cif/Kconfig ajoute une configuration pour la détection d'anomalies, qui peut être directement modifiée aux valeurs par défaut ou ajoutée à la fonction de débfig pour remplacer les valeurs par défaut. Les paramètres spécifiques sont les suivants:

<!-- Source: English PDF p203, table unit 1643 -->

| ROCKCHIP_CIF_USE_MONITOR | Indique s'il faut activer le mécanisme de surveillance des anomalies, il doit être activé par le client et est désactivé par défaut |
| --- | --- |
| ROCKCHIP_CIF_MONITOR_MODE | Mode de surveillance des anomalies, défini conformément au noyau 4.19 |
| ROCKCHIP_CIF_MONITOR_START_FRAME | A partir de quel cadre pour commencer la détection, il est recommandé de le configurer à 0 |
| ROCKCHIP_CIF_MONITOR_CYCLE | Cycle de détection, mesuré à intervalles de trame. Lorsque le taux d'image est de 25fps et configuré comme 4, le cycle de détection est 40ms * 4. Sur la base de l'évaluation du projet, il est recommandé d'avoir un cycle de détection autour de 400ms |
| ROCKCHIP_CIF_MONITOR_KEEP_TIME | Le paramètre temps pour la réinitialisation retardée. Après avoir découvert une erreur dans vicap csi2, une surveillance continue est effectuée dans le temps défini. Lorsque l'erreur est détectée et ne augmente plus, une remise à zéro est effectuée. Après le temps défini, que l'erreur augmente ou non, une opération de réinitialisation est immédiatement effectuée. L'unité de paramètre est ms |
| ROCKCHIP_CIF_MONITOR_ERR_CNT | En général, il s'agit du nombre de statistiques d'erreurs MIPI, avec une configuration par défaut de 5, indiquant qu'une réinitialisation est déclenchée après le comptage de 5 * 2 erreurs |
| ROCKCHIP_CIF_RESET_BY_USER | Lorsque configuré à 1, cela signifie seulement détecter les anomalies et ne pas réinitialiser activement, en informant l'application de réinitialiser au moment approprié. |

Si c'est un réinitialisateur contrôlé par l'utilisateur, il faut noter les deux points suivants : 1) L'événement de réinitialisation passe par le nœud mipi csi2, et le noeud correspondant est trouvé par le média ctl - p - d/dev/mediaX (X se réfère à 0,12,3, etc.) pour écouter l'événement de réinitialisation ; 2)Ouvrir le noeud vidéo,stream_cif_mipi_id0~3 peut être sélectionné comme n'importe quel, et ces nœuds appartiennent tous au même matériel, généralement stream_cif_mipi_id0, régler l'ioctl de réinitialisation pour effectuer l'opération de réinitialisation ;

démo:

```text
  #include <stdio.h>
  #include <stdlib.h>
  #include <getopt.h>
  #include <fcntl.h>
  #include <unistd.h>
  #include <sys/ioctl.h>
  #include <linux/videodev2.h>
  #include "rkcif-config.h"
  int subscribe_event(int fd, int event)
  {
      int ret = 0;
      struct v4l2_event_subscription sub;
      if (fd < 0) {
          printf("fd is err\n");
          return -1;
      }
      sub.type = event;
      sub.id = 0;
      ret = ioctl(fd, VIDIOC_SUBSCRIBE_EVENT, &sub);
      if (ret < 0) {
          printf("VIDIOC_SUBSCRIBE_EVENT fail\n");
          return -1;
      }
      return 0;
  }
  int unsubscribe_event(int fd, int event)
  {
      int ret = 0;
      struct v4l2_event_subscription sub;
      if (fd < 0) {
          printf("fd is err\n");
          return -1;
      }
      sub.type = event;
      sub.id = 0;
      ret = ioctl(fd, VIDIOC_UNSUBSCRIBE_EVENT, &sub);
      if (ret < 0) {
          printf("VIDIOC_SUBSCRIBE_EVENT fail\n");
          return -1;
      }
      return 0;
  }
  int main(int argc, char **argv)
  {
      char *dev;
      int ret;
      int fd = -1;
      int fd_cif = -1;
      int i = 0;
      struct v4l2_event event;
      char *dev_cif;
      if (argc != 3) {
          printf("invalid input\n");
          for (i = 0; i < argc; i++)
              printf("argv[%d]:%s\n", i, argv[i]);
          return -1;
      }
      dev = argv[1];
      fd = open(dev, O_RDWR, 0);
      if (fd < 0) {
          printf("open dev:%s fail\n", dev);
          return -1;
      }
      dev_cif = argv[2];
      fd_cif = open(dev_cif, O_RDWR, 0);
      if (fd_cif < 0) {
          printf("open dev:%s fail\n", dev_cif);
          return -1;
      }
      ret = subscribe_event(fd, V4L2_EVENT_RESET_DEV);
      if (ret < 0)
          goto end;
      while (1) {
              printf("VIDIOC_DQEVENT ready %d\n", ret);
          ret = ioctl(fd, VIDIOC_DQEVENT, &event);
              if (ret) {
                      printf("VIDIOC_DQEVENT err %d\n", ret);
                      goto end;
                 }
          printf("VIDIOC_DQEVENT event %x, %d\n", event.type, event.reserved[0]);
          if (event.type == V4L2_EVENT_RESET_DEV) {
              ret = ioctl(fd_cif, RKCIF_CMD_SET_RESET, &event.reserved[0]);
              if (ret) {
                          printf("RKCIF_CMD_SET_RESET err %d\n", ret);
                          goto end;
              }
                 }
      }
  end:
      ret = unsubscribe_event(fd, V4L2_EVENT_RESET_DEV);
      close(fd);
      close(fd_cif);
      return 0;
  }
```

### 19.6 Comment saisir les données RAW et YUV produites par le SIC {#196-how-to-capture-raw-and-yuv-data-output-by-cis}

Une fois le développement du pilote terminé, vous pouvez directement le pilote à travers la commande standard v4l2-ctl pour obtenir les données de sortie du CIS. Vous pouvez vous référer à l'aide d'utilisation v4l2-ctl:https://www.mankier.co m/1/v4l2-ctl

**Exemple:**

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

-d: Spécifier le nom de l'appareil

--set-fmt-video:Fixez la résolution, qui doit être compatible avec la résolution de sortie du capteur. La résolution actuelle du capteur peut être visualisée par media-ctl -p -d /dev/mediaX.

pixelformat:Format de données d'output, tel que BG12=NV12.

--stream-mmap:mmap numéro de tampon.

--stream-count:Le nombre de cadres capturés, plusieurs cadres existent également dans le même fichier.

--stream-to: Spécifiez le chemin de stockage.

--stream-skip:Le nombre de cadres a sauté.

#### 19.6.1 Liste des équipements d ' appui {#1961-list-of-equipment-support}

##### 19.6.1.1 RV1109/RV1126 {#19611-rv1109rv1126}

<!-- Source: English PDF p206, table unit 1662 -->

| dispositif | interface | format | Nom du noeud du périphérique | Produit brut | Produit YUV |
| --- | --- | --- | --- | --- | --- |
| VICAP | DVP | RAW | vidéo0~video3 | non compacts bruts | Non, je ne sais pas. |
| VICAP | MIPI/LVDS | RAW | vidéo0~video3 | Produit brut compact non compact | Non, je ne sais pas. |
| VICAP | DVP / MIPI / LVDS | YUV | vidéo0~video3 | Non, je ne sais pas. | nv12 nv16 |
| ISP | DVP / MIPI / LVDS | RAW | rkisp_rawwr0 rkisp_rawwr1 rkisp_rawwr2 rkisp_rawwr3 | Produit brut compact non compact | Non, je ne sais pas. |
| ISP | MIPI / LVDS | YUV | rkisp_mainpath | non compacts bruts | nv12 nv16 |
| ISPP | Lire seulement ddr | YUV | rkispp_m_bypass rkispp_scale0 rkispp_scale1 rkispp_scale2 | Non, je ne sais pas. | nv12 nv16 |

##### 19.6.1.2 RK356X {#19612-rk356x}

<!-- Source: English PDF p207, table unit 1664 -->

| dispositif | interface | format | Nom du noeud du périphérique | Produit brut | Produit YUV |
| --- | --- | --- | --- | --- | --- |
| VICAP | DVP | RAW | vidéo0~video3 | non compacts bruts | Non, je ne sais pas. |
| VICAP | MIPI/LVDS | RAW | vidéo0~video3 | Produit brut compact non compact | Non, je ne sais pas. |
| VICAP | DVP / MIPI / LVDS | YUV | vidéo0~video3 | Non, je ne sais pas. | nv12 nv16 |
| ISP | DVP / MIPI / LVDS | RAW | rkisp_rawwr0 rkisp_rawwr1 rkisp_rawwr2 rkisp_rawwr3 | Produit brut compact non compact | Non, je ne sais pas. |
| ISP | MIPI / LVDS | YUV | rkisp_mainpath | non compacts bruts | nv12 nv16 |

Remarque :

1\. Commande de requête de nom de périphérique: media-ctl -p -d /dev/mediaX (X se réfère à 0, 1, 2, 3...)

#### 19.6.2 Format de stockage des données brutes {#1962-raw-data-storage-format}

##### 19.6.2.1 Format de stockage non compact RAW {#19621-non-compact-storage-format-raw}

Le type non compact désigne le stockage de données brutes10 et brutes12 par le capteur en 16 bits, alignés sur des bits élevés. En ce qui concerne l'arrangement de stockage des données brutes12 dans la mémoire, en prenant comme exemple un segment de mémoire à 4 octets, la méthode de stockage des données est la suivante:

![Mise en page de la mémoire RAW non compacte — figure originale en anglais, page PDF 207](/docs/rockchip-isp30-vi-driver/assets/en-p207-X900.webp)

* Mise en page de la mémoire RAW non compacte — figure originale en anglais, PDF page 207*

##### 19.6.2.2 Format de stockage compact RAW {#19622-compact-storage-format-raw}

En ce qui concerne l'arrangement de stockage des données brutes12 dans la mémoire, en prenant comme exemple un segment de mémoire à 4 octets, la méthode de stockage des données est la suivante:

![La disposition de mémoire compacte RAW — figure originale en anglais, page PDF 207](/docs/rockchip-isp30-vi-driver/assets/en-p207-X901.webp)

*La disposition de mémoire RAW — figure originale en anglais, page 207*

** Rappel important :**

Périphérique ISP mainpath, lorsque les données d'entrée sont Raw10, Raw12, la sortie unifiée est le format de stockage non compact RAW de Raw12

#### 19.6.3 Cas d'utilisation de référence: {#1963-reference-use-case}

##### 19.6.3.1 Production de VICAP {#19631-vicap-output-raw}

1=La valeur par défaut est compacte. Vous pouvez passer entre des formats compacts et non compacts en utilisant les commandes suivantes :

```text
      echo 0 > /sys/devices/platform/rkcif_mipi_lvds/compact_test
```

Parmi eux, 0 signifie type non compact, 1 signifie type compact; pour les appareils qui utilisent plusieurs canaux en même temps, la commande peut être modifiée pour:

```text
      echo 0 0 0 0 > /sys/devices/platform/rkcif_mipi_lvds/compact_test
```

les nombres après écho correspondent aux types de stockage des données des canaux vc0, vc1, vc2 et vc3 à leur tour.

2 , vidéo0~3 correspondent à vc0~vc3.

Commande 3-

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### 19.6.3.2 Sortie de maipath ISP non compact {#19632-isp-maipath-output-non-compact-raw}

1=Vous devez capturer l'image du sentier principal. La liaison de sortie par défaut de l'isp est rkisp-bridge-ispp. Vous devez passer au chemin principal selon la commande suivante:

```text
      media-ctl -l '"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[0]'
      media-ctl -l '"rkisp-isp-subdev":2->"rkisp_mainpath":0[1]'
```

Remarque : Si -d n'est pas utilisé, le noeud media0 est utilisé par défaut. Si rkisp-isp-subdev n'est pas dans media0, vous devez spécifier -d au nœud multimédia où il est situé.

Le 0 derrière « rkisp-bridge-ispp » signifie pad0, évier et instructions détaillées pour consulter les documents connexes v412.

Format de sortie 2'isp默认是YUYV8_2X8,使用如下命令切换到bayer raw格式:

```text
      media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[fmt:SBGGR12_1X12/2688x1520]'
```

Note : Le noeud rkisp-isp-subdev n'est pas nécessairement dans media0, -d spécifie le périphérique, vous devez confirmer quel noeud rkisp-isp-subdev est dans.

Le 2 derrière "rkisp-isp-subdev" signifie pad2, source, pour des instructions détaillées, veuillez consulter les documents liés à v412.

Après la modification, vous devez utiliser media-ctl -p -d /dev/mediaX (X=0,1,2,...) pour vérifier si la modification prend effet, et les données brutes saisies après qu'elle prenne effet sont les données brutes originales.

Commande 3-

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### 19.6.3.3 Sortie VICAP YUV: {#19633-vicap-output-yuv}

Seules les données d'entrée sont en format YUV. Si l'entrée est en format RAW, vicap ne peut pas afficher le format YUV.

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### 19.6.3.4 Sortie du FSI YUV: {#19634-isp-output-yuv}

```text
  v4l2-ctl -d /dev/video5  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

Remarque :

1\. Pour isp, vous pouvez saisir mainpath ou autopathe, video5 n'est qu'un exemple, veuillez définir en fonction des paramètres réels. 2. Lorsque les données d'entrée ISP sont brutes, le ISP peut convertir les données brutes en données YUV, qui comprend également diverses opérations de traitement d'image. De telles opérations de traitement d'image nécessitent RK AIQ pour contrôler les différents modules de traitement d'image du ISP. Les commandes actuelles ne sont que Dans la partie flux de données, les paramètres du module de traitement d'image adoptent les valeurs par défaut du pilote et l'effet image est généralement dans un état anormal.

##### 19.6.3.5 Sortie de la PPI YUV: {#19635-ispp-output-yuv}

La source de données d'entrée ispp rkisp-bridge-ispp;

Les liaisons rkisp_mainpath, rkisp_selfpath et rkispp_input_image doivent être fermées.

rkisp-isp-subdev pad2: format source doit être fmt:YUYV8_2X8,

isp est lié à ispp par défaut, la commande de référence est la suivante,

```text
  media-ctl -l '"rkisp-isp-subdev":2->"rkisp_mainpath":0[0]'
  media-ctl -l '"rkisp-isp-subdev":2->"rkisp_selfpath":0[0]'
  media-ctl -l '"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[1]'
  media-ctl -d /dev/media1 -l '"rkispp_input_image":0->"rkispp-subdev":0[1]'
  v4l2-ctl -d /dev/video13 \
  --set-fmt-video=width=2688,height=1520,pixelformat=NV12 \
  --stream-mmap=3 --stream-to=/tmp/nv12.out --stream-count=20 --stram-poll
```

Note : Le nom du périphérique -d peut sélectionner les nœuds suivants selon les exigences de la capture d'écran, et les noms de noeuds correspondants peuvent être consultés via media-ctl -p -d /dev/mediaX.

<!-- Source: English PDF p210, table unit 1718 -->

| rkispp_m_bypass | Résolution complète et format yuv |
| --- | --- |
| rkispp_scale0 | Résolution complète ou à échelle et gamme yuv formatScale:[1 8] rapport, largeur maximale 3264 |
| rkispp_scale1 | Résolution complète ou à l'échelle et gamme Yuv formatScale:[2 8] rapport, largeur max 1280 |
| rkispp_scale2 | Résolution complète ou à l'échelle et gamme Yuv formatScale:[2 8] rapport, largeur max 1280 |

### 19.7 Comment changer la résolution de sortie du pilote CIS {#197-how-to-switch-cis-driver-output-resolution}

1=Pour le pilote du capteur qui prend en charge plusieurs résolutions, lorsque vous devez capturer les données brutes d'une autre résolution, vous pouvez changer la résolution actuellement utilisée par le capteur avec la commande suivante:

```text
  media-ctl -d /dev/media0 --set-v4l2 '"m01_f_os04a10 1-0036-1":0[fmt:SBGGR12_1X12/2688x1520]'
```

Note : m01_f_os04a10 1-0036-1 est le nom du nœud du capteur, suivi du format requis, à condition que la configuration du format soit prise en charge dans le pilote du capteur

2 . Pour vicap, vous devez seulement définir le nœud du capteur, et pour l'isp, vous devez aussi définir le format d'entrée et de sortie de l'isp. La commande de référence est la suivante :

```text
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":0[fmt:SBGGR12_1X12/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":0[crop:(0,0)/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[fmt:SBGGR12_1X12/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[crop:(0,0)/2688x1520]'
```

### 19.8 Comment définir les paramètres d ' exposition du SIC {#198-how-to-set-the-exposure-parameters-of-cis}

1 .Trouver le nom du noeud du capteur à travers media-ctl -p -d /dev/mediaX, le format du nom du noeud est /dev/v4l- subdevX, la commande de référence est la suivante:

```text
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl 'exposure=1216,analogue_gain=10'
```

Peut également être défini séparément:

```text
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl exposure=1216
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl analogue_gain=10
```

2 .L'exposition maximale est limitée par le capteur vts. La limite maximale peut être vts-4 ou vts-10. Différents capteurs sont limités selon le manuel du capteur. En supposant que le taux d'image actuel soit de 30fps et que le temps d'exposition maximal soit 33.3ms, si vous voulez définir l'exposition de 40ms, vous devez augmenter les vts pour définir l'exposition de 40ms. Il peut être converti proportionnellement, vts_30fps * 30fps = vts_25fps * 25fps, de façon à convertir les vts correspondants 25fps (vts-hauteur) est vblank, définissez le vblank converti au pilote du capteur pour définir une exposition plus grande, la référence de commande est la suivante:

vts est la longueur du cadre, y compris les lignes valides et les lignes de videment

```text
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl vertical_blanking=200
```

### 19.9 Comment soutenir les caméras en noir et blanc {#199-how-to-support-black-and-white-cameras}

Le pilote CIS doit changer le format de sortie du capteur noir et blanc pour l'un des trois formats suivants.

```text
  MEDIA_BUS_FMT_Y8_1X8 (sensor 8bit output)
  MEDIA_BUS_FMT_Y10_1X10 (sensor 10bit output)
  MEDIA_BUS_FMT_Y12_1X12 (sensor 12bit output)
```

Le format ci-dessus est retourné dans les fonctions xxxx_get_fmt et xxxx_enum_mbus_code.

Le pilote RKISP fera des réglages spéciaux pour ces trois formats pour soutenir l'acquisition d'images en noir et blanc.

De plus, si le calque d'application doit obtenir des images au format Y8, SP Path ne peut être utilisé que parce que seul SP Path peut supporter la sortie de format Y8.

### 19.10 Comment soutenir la synthèse de champ impair et pair {#1910-how-to-support-odd-and-even-field-synthesis}

Le pilote RKISP prend en charge la fonction de synthèse impair et même sur le terrain, les exigences de restriction:

1\. Interface MIPI: Prise en charge du nombre de nombres de trames de sortie (à partir des paquets courts de début et de fin de cadre), le pilote RKISP utilise ceci pour juger de la parité du champ courant;

2\. Interface BT656 : prend en charge la sortie standard SAV/EAV, c'est-à-dire bit6 est l'information de drapeau de champ impair et même, et le pilote RKISP utilise cette option pour déterminer la parité du champ courant;

3\. Le nœud de périphérique vidéo RKISP1_selfpath du pilote RKISP a cette fonction, mais d'autres nœuds de périphérique vidéo n'ont pas cette fonction. Si le calque app appelle par erreur d'autres nœuds de périphérique, le pilote lance le message d'erreur suivant:

```text
"Only selfpath support interlaced"
```

Les informations RKISP_selfpath peuvent être consultées avec media-ctl -p:

```text
  entity 3: rkisp_selfpath (1 pad, 1 link)
       type Node subtype V4L flags 0
        device node name /dev/video1
      pad0: Sink
         <- "rkisp-isp-subdev":2 [ENABLED]
```

**Le pilote de périphérique est mis en œuvre comme suit**:

Le format du pilote de périphérique.field doit être configuré sur V4L2_FIELD_INTERLACED, ce qui signifie que le format de sortie du périphérique actuel est un champ impair et même, c'est-à-dire que le format format format.field est retourné dans la fonction xxxx_get_fmt. Peut se référer au pilote driver/media/i2c/tc35874x.c;

### 19.11 Comment consulter les informations sur le débogage {#1911-how-to-view-debug-information}

1\. Vérifiez les informations du pipeline multimédia, ceci correspond à la configuration de la caméra dts

```text
  media-ctl -p -d /dev/mediaX (X = 0, 1, 2 ..)
```

2\. Visualisez les informations proc, c'est le pré-isp/ispp état unique et l'information d'entrée et de sortie du cadre, vous pouvez cat plusieurs fois

```text
  cat /proc/rkisp*
```

3\. Visualisez les informations de débogage du pilote, définissez le niveau de débogage pour les nœuds isp et ispp, plus la valeur de niveau est grande, plus les informations sont nombreuses.

```text
  echo n> /sys/module/video_rkisp/parameters/debug (n = 0, 1, 2, 3; 0 is off)
  echo n> /sys/module/video_rkispp/parameters/debug
  echo 8 > /proc/sys/kernel/printk
```

4\. Vérifiez les informations du registre et retirez le fichier reg

Pour RV1109/RV1126

```text
      io -4 -l 0x10000 0xffb50000> /tmp/isp.reg
      io -4 -l 0x1000 0xffb60000> /tmp/ispp.reg
```

Pour RK3566/RK3568

```text
      io -4 -l 0x10000 0xfdff0000> /tmp/isp.reg
```

5\. Étapes à suivre pour fournir des renseignements sur le débogage

1\. Site problématique 1-&gt;2-&gt;4-&gt;3

2\. Reproduire le problème 3-&gt;Start-&gt;Reproducte-&gt;1-&gt;2-&gt;4

6, description des informations relatives au projet

```text
  [root@RV1126_RV1109:/]# cat /proc/rkisp*
  rkisp-vir0 Version:v01.06.00
  clk_isp    400000000
  aclk_isp   500000000
  hclk_isp   250000000
  Interrupt  Cnt:7521 ErrCnt:0
  Input      rkcif_mipi_lvds Format:SBGGR10_1X10 Size:2688x1520@30fps Offset(0,0)
  Isp Read   mode:frame2 (frame:1522 rate:33ms idle time:10ms) cnt(total:1522
  X1:1503 X2:18 X3:-1)
  Output     rkispp0 Format:FBC420 Size:2688x1520 (frame:1522 rate:32ms)
  DPCC0      ON(0x5)
  DPCC1      ON(0x5)
  DPCC2      ON(0x5)
  BLS        ON(0x1)
  SDG        OFF(0x80446197)
  LSC        ON(0x1)
  AWBGAIN    ON(0x80446197) (gain: 0x01110111, 0x028a0202)
  DEBAYER    ON(0x7000111)
  CCM        ON(0x80000001)
  GAMMA_OUT  ON(0x80000001)
  CPROC      ON(0xf)
  IE         OFF(0x0) (effect: BLACKWHITE)
  WDR        OFF(0x30cf0)
  HDRTMO     ON(0xa4f05a27)
  HDRMGE     ON(0x80000005)
  RAWNR      ON(0x80100001)
  GIC        OFF(0x0)
  DHAZ       ON(0x80101119)
  3DLUT      OFF(0x2)
  GAIN       ON(0x80010111)
  LDCH       OFF(0x0)
  CSM        FULL(0x80446197)
  SIAF       OFF(0x0)
  SIAWB      OFF(0x0)
  YUVAE      ON(0x400100f3)
  SIHST      ON(0x38000107)
  RAWAF      ON(0x7)
  RAWAWB     ON(0x776887)
  RAWAE0     ON(0x40000003)
  RAWAE1     ON(0x400000f5)
  RAWAE2     ON(0x400000f5)
  RAWAE3     ON(0x400000f5)
  RAWHIST0   ON(0x40000501)
  RAWHIST1   ON(0x60000501)
  RAWHIST2   ON(0x60000501)
  RAWHIST3   ON(0x60000501)
  Monitor    OFF Cnt:0
```

clk_isp: fréquence d'horloge isp

Interrupt: Comprend l'interruption mipi, l'interruption de chaque module dans l'isp, les données sont incrémentées, indiquant qu'il y a des données dans l'isp, ErrCnt erreur interrompre les informations statistiques

Entrée : source d'entrée, format d'entrée, résolution et information sur les cultures

Isp read: mode: un ou hdr2/3, frame: numéro de séquence, taux: intervalle d'image, inactif/travail: état de travail isp, temps: temps de travail matériel isp, cnt: nombre de lecture du total, d'une fois, de deux fois, de trois fois

Sortie: Objet de sortie, format de sortie, résolution, frame: numéro de séquence, taux: intervalle d'images

Autre: État de commutation de chaque module d'isp

Surveillance : détection et remise à zéro des anomalies

```text
  [root@RV1126_RV1109:/]# cat /proc/rkisp*
  rkispp-vir0 Version:v01.06.00
  clk_ispp   350000000
  aclk_ispp  500000000
  hclk_ispp  250000000
  Interrupt  Cnt:79532 ErrCnt:0
  Input      rkisp0 Format:FBC420 Size:2688x1520 (frame:26510 rate:32ms delay:13ms)
  Output     rkispp_m_bypass Format:NV12 Size:2688x1520 (frame:26509 rate:32ms
  delay:30ms)
  TNR        ON(0xf00000f) (mode: 3to1) (global gain: disable) (frame:26510
  time:8ms idle) CNT:0x0 STATE:0x1e000000
  NR         ON(0x57) (external gain: enable) (frame:26510 time:6ms working)
  0x5f0:0x19 0x5f4:0x780f
  SHARP      ON(0x19) (YNR input filter: ON) (local ratio: OFF) 0x630:0x19
  FEC        OFF(0x2) (frame:0 time:0ms idle) 0xc90:0x0
  ORB        OFF(0x0)
  Monitor    ON Cnt:0
```

clk_ispp: fréquence d'horloge ispp

Interruption : interruption du traitement dans ispp, augmentation des données indique qu'il y a des données entrantes dans ispp, ErrCnt statistiques d'interruption d'erreur

Entrée : Source d'entrée, format d'entrée, résolution, frame : numéro de séquence, taux : intervalle d'image, délai : temps d'exécution - temps d'exécution mipi

Sortie: Objet de sortie, format de sortie, résolution, frame: numéro de séquence, taux: intervalle d'image, délai: temps d'image de sortie - temps d'image de mipi, se rapportent également au tampon d'image de sortie

Autre: Etat de commutation de chaque module d'ispp, frame: numéro de séquence, heure: temps de travail matériel du module, inactif/travail: état de travail du module

Surveillance : détection et remise à zéro des anomalies

```text
  [root@RV1126_RV1109:/]# cat /proc/rkcif_mipi_lvds
  Driver Version:v00.01.0a
  Work Mode:ping pong
  Monitor Mode:idle
  aclk_cif:500000000
  hclk_cif:250000000
  dclk_cif:297000000
  Input Info:
          src subdev:m01_f_os04a10 1-0036-1
          interface:mipi csi2
          lanes:4
          vc channel: 0 1
          hdr mode: hdr_x2
          format:SBGGR10_1X10/2688x1520@30
          crop.bounds:(0, 0)/2688x1520
  Output Info:
          format:BG10/2688x1520(0,0)
          compact:enable
          frame amount:264
          early:10 ms
          single readout:30 ms
          total readout:30 ms
          rate:33 ms
          fps:30
          irq statistics:
                          total:515
                          csi over flow:0
                          csi bandwidth lack:0
                          all err count:0
                          frame dma end:515
```

Mode de travail: Après rv1109, ping pong est utilisé par défaut, et ping pong mode est recommandé.

Mode moniteur : mode moniteur. Après l'activation du mode moniteur, si Mipi détecte une anomalie, réinitialisez le vicap.

Info-entrées: Résumé des données d'entrées

src subdev: Dispositif d'entrée, désigne généralement le capteur, y compris l'orientation de la caméra, le numéro d'index, le nom du périphérique, bus i2c, adresse d'esclave 7bit et autres informations

interface: Interface physique de données, mipi, lvds, dvp, etc.

canal vc : Le canal vc utilisé se réfère au canal virtuel de transmission multicanaux sur le protocole mipi.

mode hdr: Le mode de fonctionnement du capteur est divisé en normal, hdr_x2, hdr_x3.

format: type de données d'entrée

crop.bounds:Les paramètres de rognement peuvent être configurés dans le pilote du capteur .get_selection, de manière à riduler correctement les données de la source d'entrée.

Informations sur les produits: résumé des informations sur les produits

format: Type de données de sortie

compact : La sortie compacte par défaut, veuillez consulter les chapitres suivants pour les définitions connexes : Comment saisir la sortie de données RAW et YUV par CIS

**montant de l'image:**

tôt: dans le mode réveil, après le wait_line les données de ligne sont collectées, le tampon est envoyé à l'isp pour traitement à l'avance. Le mode par défaut est d'envoyer l'isp pour traitement après la collecte complète du cadre. Le temps de l'installation est déjà très tôt le temps optimal pour que l'on envoie l'isp au tampon avant que le cadre complet ne soit recueilli. Les instructions de configuration du mode de réveil sont dans: RV1109/RV1126 Guide d'optimisation des délais

lecture unique: en mode hdr, le temps de transmission d'un seul cadre est le temps de transmission d'un cadre long.

lecture totale: en mode hdr, la différence de temps entre le début de la transmission à long cadre et la fin de la transmission à court cadre est la durée de transmission originale d'un cadre composite.

taux: temps d'intervalle de la trame

fps: Taux de trame

Statistiques de l'Irlande: information interrompue

total: Le nombre total d'interruptions, y compris la fin de cadre et l'erreur

csi sur le débit: Nombre d'interruptions pour le débordement

manque de bande passante csi: Nombre d'interruptions de bande passante manquante

frame dma end: Le nombre d'interruptions de fin de cadre, ce nombre d'interruptions est égal au nombre de trames sorties par le capteur à partir du début du flux.

### 19.12 Comment résoudre les problèmes de flicker {#1912-how-to-troubleshoot-flicker-issues}

Pour étudier la cause du scintillement, confirmez d'abord la source du scintillement, qui peut être analysée à partir du log AE.

L'impression de log AE est activée comme suit:

1=Exécution terminal (port série ou shell adb) : export persist_camera_engine_log=0x1ff3

2 Exclure librkaiq.so dans le même terminal à l'étape 1, via rkisp_demo, RkLunch.sh et d'autres programmes.

3 - Sur la base des étapes 1 et 2, toujours incapable d'imprimer le journal AE, peut-être que la méthode de compilation par défaut ne compile pas le journal, veuillez vous référer à la modification suivante:

```text
  czf@ISP:~/rk356x_sdk/external/camera_engine_rkaiq$ git diff
  diff --git a/CMakeLists.txt b/CMakeLists.txt
  index 46fba20..f5ea67f 100755
  --- a/CMakeLists.txt
  +++ b/CMakeLists.txt
  @ -6,9 +6,9 @ if(NOT CMAKE_BUILD_TYPE)
  FORCE)
  endif()
  -if(NOT CMAKE_BUILD_TYPE STREQUAL "Release")
  #if(NOT CMAKE_BUILD_TYPE STREQUAL "Release")
  add_definitions(-DBUILD_TYPE_DEBUG)
  -endif()
  #endif()
```

Le journal AE contient des informations telles que MeanLuma (statistiques de la luminosité), TmoMeanLuma (statistiques de la luminosité après TMO), paramètres d'exposition, etc. Grâce à ces informations de paramètre, la cause du scintillement peut être analysée de façon préliminaire.

![Exemple de journal d'exposition AE — figure originale en anglais, page 217](/docs/rockchip-isp30-vi-driver/assets/en-p217-X940.webp)

* Exemple de journal d'exposition EA — figure originale en anglais, page 217*

transcription modifiable de la capture d'écran (les points moyens représentent les espaces affichés).

```text
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7028:==================================HDR-AE·(enter)===============================
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7049:·AecRun:·SMeanLuma=0.280734,·MMeanLuma=4.009174,LMeanLuma=0.000000,TmoMeanLuma=6.188991,Isconverged=0,Longfrm=0
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7058:·>>>·Framenum=5·Cur·Piris=128,·sgain=1.000000,Stime=0.000505,mgain=1.000000,mtime=0.003005,lgain=1.000000,ltime=0.003000
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:3887:·S-HighLightLuma=16.500000,S-Target=110.000000,S-GlobalLuma=0.280734,S-Target=15.662778
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:4264:·T-LowLightLuma=3.848156,T-Target=50.000000,L-GlobalLuma=4.009174,L-Target=75.000000
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:5725:·AecHdrClmExecute:·sgain=1.000000,stime=0.002510,mgain=2.148907,mtime=0.020000,lgain=0.000000,ltime=0.000000
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7162:·calc·result:·piris=128,sgain=1.000000,stime=0.002514,mgain=2.137962,mtime=0.020000,lgain=0.000000,ltime=0.000000
[AEC]:XCAM·DEBUG·rk_aiq_ae_algo.cpp:7166:==================================(exit)===============================
```

Analyse du flux:

1\. Le film de synthèse du TMO est représenté dans la figure ci-dessous. Une fois le journal filtré, on peut clairement voir les valeurs statistiques du cadre court et du cadre moyen (la valeur statistique du cadre moyen en mode à deux images est la valeur statistique du cadre long) est stable, mais la valeur statistique après TMO Mais il y a un saut, indiquant que les paramètres pertinents de TMO ne sont pas applicables dans certains scénarios. À cette étape, vous pouvez consulter le guide de réglage pour ajuster les paramètres. Si elle ne peut toujours pas être résolue, veuillez contacter l'ingénieur IQ de RK pour obtenir de l'aide.

![Exemple de log de saut de luminosité TMO — figure originale en anglais, page PDF 217](/docs/rockchip-isp30-vi-driver/assets/en-p217-X941.webp)

* Exemple de journal de saut de luminosité TMO — figure originale en anglais, PDF page 217*

transcription modifiable de la capture d'écran (les points moyens représentent les espaces affichés).

```text
AecRun: SMeanLuma=3.642202, MMeanLuma=59.557796,LMeanLuma=0.000000,TmoMeanLuma=46.662384,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.638532, MMeanLuma=59.590824,LMeanLuma=0.000000,TmoMeanLuma=46.708256,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.644037, MMeanLuma=59.631191,LMeanLuma=0.000000,TmoMeanLuma=46.691742,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.642202, MMeanLuma=59.647705,LMeanLuma=0.000000,TmoMeanLuma=46.713760,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.638532, MMeanLuma=59.598164,LMeanLuma=0.000000,TmoMeanLuma=64.000000,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.640367, MMeanLuma=59.543118,LMeanLuma=0.000000,TmoMeanLuma=46.702751,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.644037, MMeanLuma=59.620182,LMeanLuma=0.000000,TmoMeanLuma=46.719265,Isconverged=1,Longfrm=0
AecRun: SMeanLuma=3.631193, MMeanLuma=59.620182,LMeanLuma=0.000000,TmoMeanLuma=46.746788,Isconverged=1,Longfrm=0
```

2\. La valeur statistique sur brut est très stable, et la valeur statistique après TMO est également très stable, mais le fléchissement peut encore être vu à l'écran, indiquant qu'il y a un problème qui a causé le fléchissement dans les modules suivants de l'isp. Veuillez contacter l'ingénieur RK pour plus d'analyse après le dépannage. .

3\. Lorsque le flickering se produit lorsque le temps et le gain de changement en même temps, il indique qu'il peut y avoir un problème avec la configuration du temps effectif de gain de temps. Généralement, le temps du capteur est n+2 pour prendre effet, et le gain n+2, n+1 sont plus fréquents. Si vous connaissez le temps, Pour le cadre efficace de gain, vous pouvez remplir les paramètres dans le fichier iq pour le test. Ce qui suit est la version xml de la description de fichier iq. La valeur 2 signifie que n+2 est efficace, et n signifie que l'en-tête du cadre nth va définir les paramètres d'exposition. Les paramètres de la version json sont similaires, veuillez vous référer à la configuration du document par vous-même.

```text
  <EXP_DELAY index="1" type="struct" size="[1 1]">
         <Normal index="1" type="struct" size="[1 1]">
              <time_delay index="1" type="double" size="[1 1]">
              [2 ]
          </time_delay>
              <gain_delay index="1" type="double" size="[1 1]">
              [2 ]
          </gain_delay>
              <dcg_delay index="1" type="double" size="[1 1]">
              [1 ]
          </dcg_delay>
        </Normal>
        <Hdr index="1" type="struct" size="[1 1]">
           <time_delay index="1" type="double" size="[1 1]">
              [2]
           </time_delay>
           <gain_delay index="1" type="double" size="[1 1]">
              [2]
           </gain_delay>
           <dcg_delay index="1" type="double" size="[1 1]">
              [1]
           </dcg_delay>
        </Hdr>
  </EXP_DELAY>
```

Si le cadre effectif ne peut être déterminé, il y a un nœud AecSyncTest dans le module AE du fichier iq pour les tests. Le principe de ce module est deux ensembles de paramètres d'exposition, qui sont commutés en allers et retours à un certain nombre de cadres. Vous pouvez définir le temps des deux ensembles de paramètres à la même valeur, et définir le gain à différentes valeurs, puis analyser la valeur statistique MeanLuma du log AE et la valeur correspondante du gain de temps.

4\. Si le temps est stable lors du clignotement, et que la valeur de gain est appelée en arrière, il peut y avoir un problème avec la formule de conversion du gain, ou la linéarité du capteur lui-même est relativement faible.

4.1 La formule de conversion est liée aux instructions de conversion des capteurs et à l'écriture du pilote. Pour des instructions détaillées, veuillez consulter le Guide de remplissage d'information sur les capteurs. Vous pouvez calculer la valeur convertie à partir du gain de temps sur le journal AE pour le registre, et la comparer avec la valeur de l'enregistrement de gain de temps imprimée par le pilote pour voir si la valeur de l'enregistrement calculée par vous-même est conforme à la valeur calculée par le programme. Si elle est incohérente, vous devez confirmer la formule de conversion et le pilote. Pour voir s'il y a un problème.

4.2 Problème de linéarité, vous pouvez confirmer la linéarité en saisissant l'image brute et en utilisant l'outil de visualisation d'image pour obtenir des statistiques d'image.

4.2.1 Essai de linéarité temporelle:

a. Couverture avec verre givré (il peut être remplacé par des serviettes en papier mince, la fonction est de faire la lumière de l'image entière uniformément dans la région linéaire), fixer la valeur de gain à 1, respectivement saisir 10ms, 20ms, et 30ms cartes brutes pour obtenir des valeurs statistiques (la valeur statistique du logiciel général est 8bit, plage 0~255), document

b. L'objectif est complètement noir, saisissez une image brute, la valeur statistique de cette image est la valeur de niveau noir. (Parce que les exigences de précision ne sont pas élevées, la valeur de gain de temps ici n'est pas nécessaire. Ne soyez pas trop exagéré. Par exemple, le gain de l'essai est réglé à 1x, et la carte brute du niveau noir est réglée à 1000x. Cela affectera la valeur statistique, non conseillé)

c. Dans le tableau, soustraire le niveau noir de l'étape b de la valeur statistique enregistrée à l'étape a, et faire un graphique linéaire brisé de la valeur statistique du niveau noir soustrait et du temps d'exposition. Si c'est une ligne droite ou proche d'une ligne droite, la linéarité peut être considérée comme bonne.

Remarque:

1\. Il y a supported_modes dans le pilote. Il y a vts_def (longueur de l'image dans la configuration par défaut, y compris le nettoyage du champ) et le taux de l'image dans la table de configuration. Le temps d'exposition peut être facilement converti par deux paramètres. Si la vitesse de l'image est de 30fps, vts_def est de 1200 et l'intervalle de l'image est de 1s/30fps=33.333ms, le comportement d'exposition correspondant à 10ms est de 10/33.333*1200=360 lignes, et les paramètres d'exposition se réfèrent à Comment définir les paramètres d'exposition de CIS

2\. La valeur statistique de l'image brute capturée à l'étape a doit être supérieure au niveau noir et inférieure à 180

4.2.2 Linéarité des gains

a. Couvrez le verre givré et fixez la valeur de temps à 10ms. Prenez les graphiques bruts de valeurs de gain tels que 1x 2x 4x 8x pour obtenir les valeurs statistiques (la valeur statistique du logiciel général est de 8bit, la plage est de 0~255), et enregistrez le tableau. Si certaines valeurs de gain sont sous Lorsque la valeur statistique de n'est pas inférieure à 180, la valeur de temps peut être ajustée et le test peut être effectué en sections.

b. L'objectif est complètement noir, saisissez une image brute, la valeur statistique de cette image est la valeur de niveau noir. (Parce que les exigences de précision ne sont pas élevées, la valeur de gain de temps ici n'est pas nécessaire. Ne soyez pas trop exagéré. Par exemple, le gain de l'essai est réglé à 1x, et la carte brute du niveau noir est réglée à 1000x. Cela affectera la valeur statistique, non conseillé)

valeur.

c. Dans le tableau, soustraire le niveau noir de l'étape b de la valeur statistique enregistrée à l'étape a, et faire un graphique linéaire brisé de la valeur statistique du niveau noir soustrait et du temps d'exposition. Si c'est une ligne droite ou proche d'une ligne droite, la linéarité peut être considérée comme bonne.

graphe linéaire avec la valeur statistique du niveau noir soustrait et le gain. Si c'est une ligne droite ou proche d'une ligne droite, la linéarité peut être considérée comme bonne.

Remarque:

1\. La valeur statistique de l'image brute capturée à l'étape a doit être supérieure au niveau noir et inférieure à 180

2\. Si vous soupçonnez qu'il y a un problème avec la linéarité d'une certaine valeur de gain, vous pouvez tester la linéarité de cette section séparément, et vous n'avez pas besoin de tester la linéarité de l'intervalle de gain complet.

5\. Dans un environnement à forte luminosité, comme lorsque le soleil extérieur est fort, il peut y avoir un clignotement. Il peut y avoir un problème avec la valeur d'exposition et la conversion du registre. Par exemple, la couche d'application pense que 5 lignes, par la conversion du registre, l'effet réel peut être 4 lignes. Il y a une rangée de déviation de luminosité, et l'écart de luminosité d'une rangée peut facilement conduire à un clignotement dans un environnement de lumière intense extérieur. Il est nécessaire de comparer la description du calcul d'exposition dans le manuel du capteur pour vérifier soigneusement si le pilote est correctement mis en œuvre.

### 19.13 Comment résoudre le problème du débordement de violet à la source lumineuse {#1913-how-to-troubleshoot-the-problem-of-purple-overflow-at-the-light-source}

1\. Mode linéaire

En mode linéaire, la source lumineuse est violette. Il est possible que la valeur de gain du capteur soit réglée à une valeur illégale, ce qui entraîne une image anormale. Il est nécessaire de vérifier si le registre de gain de la conversion du lecteur répond aux conditions de restriction décrites dans le manuel du capteur.

2\. Mode HDR

En mode HDR, il y a principalement les deux raisons suivantes:

2.1 L'offset image-cadre court provoque une mauvaise harmonisation de la synthèse HDR. Dans ce cas, vous pouvez voir s'il y a des erreurs liées à mipi dans le log du noyau. S'il n'y a pas d'erreur mipi, confirmez si les paramètres d'exposition fixés au capteur posent un problème. Les capteurs HDR ont généralement plus de restrictions sur l'exposition longue et courte. Pour ces restrictions, veuillez consulter le guide de remplissage de capteur Info. Imprimez la valeur de registre écrite par le pilote au capteur et comparez-la avec les conditions de restriction décrites dans le manuel du capteur pour voir s'il y a une valeur de registre qui ne répond pas aux exigences.

2.2 Le rapport de paramètre d'exposition des cadres longs et courts ne correspond pas au rapport effectif de l'image réelle. Dans ce cas, référez-vous à la section 2.1 pour confirmer s'il y a un problème avec la conversion du paramètre d'exposition. Un problème plus courant est que la plupart des capteurs ont une limite sur l'exposition maximale des cadres courts. Supposons que l'exposition maximale d'un capteur est 2ms, et les informations du capteur et les paramètres AEC dans le fichier iq ne configurent pas le cadre court ou le cadre court maximum. La condition limite maximale est définie plus grande que la limite de lecteur. Par exemple, AEC peut décomposer une exposition de cadre court de 3ms. Lorsqu'elle est réglée sur le lecteur, le maximum réel ne peut être réglé que sur 2ms, mais le lecteur ne renvoie pas directement une erreur à AEC, de sorte qu'AEC pense que 3ms Le réglage est réussi, et les paramètres d'exposition sont passés au module TMO, ce qui entraîne un rapport incorrect et une luminosité incorrecte de l'image synthétisée. Le lieu où le cadre court est fusionné est généralement la zone surexposée, qui se manifeste habituellement dans la source lumineuse, c'est-à-dire la source lumineuse commune est violet.

Par conséquent, la source lumineuse d'image est violet et le point clé est de vérifier si les paramètres d'exposition décomposés par l'AEC sont différents des paramètres d'exposition réels définis dans le capteur.

### 19.14 Guide de remplissage des renseignements sur les capteurs {#1914-sensor-info-filling-guide}

Prenons imx290 comme exemple:

```text
[imx290]
CISAgainRange=1 31.6
CISDgainRange=1 125.89
```

Lorsque vous utilisez le gain analogique (encore une fois) seul, lorsque la luminosité est insuffisante, le gain numérique (encore) est habituellement utilisé pour compenser. L'approche générale de rk consiste à mélanger dgain avec de nouveau pour émettre, puis à séparer et dgain par le pilote, et à les mettre aux registres de capteurs correspondants;

Le manuel Imx290 décrit la distribution des valeurs de gain comme suit:

0dB à 30 dB: Gain en analogique 30 dB (pitch en échelon 0,3dB)

30.3 dB à 72 dB: Gain analogique 30dB + Gain numérique 0,3 à 42dB (pitch en échelon 0,3dB)

C'est encore 30 dB, 42 dB

Par formule:

```text
db = 20 * log10(gain multiple format)
reg_gain = 20 * log10(gain multiple forma) * 10 / 3
```

Calculer plusieurs unités de plus = 10^(30db/20)=31.6 x

```text
        Dgain = 10^(42db/20) = 125.89 x
CISExtraAgainRange=2 63.2
```

CISExtraAgainRange est la valeur de la plage de nouveau * rapport dcg. Certains capteurs supportent HCG/LCG. HCG peut obtenir un meilleur rapport signal-bruit dans un environnement sombre. Si le pilote implémente des fonctions connexes, vous devez remplir ici la valeur de gain de conversion correspondante. Le manuel Imx290 décrit le rapport d'efficacité de conversion avec une valeur typique de 2, c'est-à-dire lorsque le 2x est à nouveau réglé, et que le mode HCG est défini, la valeur réelle de gain est 4x, donc CISExtraAgainRange=2*[1 31.6], si le pilote n'implémente pas HCG/LCG, Remplissez par défaut [1 1]

```text
CISIspDgainRange=1 1
```

Isp dgain,Pas actuellement utilisé, appuyez simplement sur la valeur par défaut

```text
CISMinFps=10
```

Le taux minimum de cadre admissible, en supposant que le cadre doit être rétrogradé à 5fps, et le capteur supporte le cadre jusqu'à 5fps, ici doit également être modifié synchrone à 5 avant que le cadre puisse être rétrogradé par configuration iq ou api.

```text
CISTimeRegMin=1
```

En mode linéaire, la plus petite unité de ligne d'exposition, veuillez consulter le manuel du capteur pour la description

```text
CISLinTimeRegMaxFac=1.00 2.00
```

Ligne d'exposition maximale en mode linéaire, veuillez consulter le manuel du capteur pour la description

```text
CISTimeRegOdevity=1 0
```

La parité de la ligne d'exposition en mode linéaire, telle que décrite dans le manuel du capteur, peut être incrémentée par une seule, et la ligne d'exposition peut également être incrémentée par une seule.

Le manuel Imx290 a les caractéristiques suivantes : descriptionIntegration temps = 1 période de 1 image - (SHS1 + 1) X(1H période)

Le cadre Rk envoie actuellement l'unité d'exposition d'aiq au pilote dans le temps de ligne. Si une partie du capteur est à demi-ligne, il faut le convertir en unité de ligne. À partir de la formule d'exposition d'imx290, on peut voir qu'il s'agit d'une unité de ligne. La formule ci-dessus est réénumérée ci-dessous pour les lignes d'exposition: time_lines = vts -shs1 - 1

La description de shs1 dans le manuel du capteur limite 1~(Nombre de lignes par cadre - 2), la même que 1~ (vts-2)

CISTimeRegMin = vts -shs1 - 1 = vts -(vts-2)- 1 = 1

```text
CISLinTimeRegMaxFac = vts - shs1 - 1 = vts - 1 - 1 = vts - 2
```

Vts est le nombre total de lignes dans un cadre, y compris le brouillage vertical. Les descriptions des différents manuels sont légèrement différentes. 1 période de cadre et Nombre de lignes par cadre décrivent tous les deux vts.

```text
CISHdrTimeRegMin=1
```

Ligne d'exposition minimale Hdr, veuillez consulter le manuel du capteur pour la description

```text
CISHdrTimeRegMax=8 0 0
```

Ligne d'exposition maximale Hdr. Cette variable est augmentée parce que certains capteurs ont une limite sur la ligne d'exposition maximale des cadres courts, et elle ne peut pas augmenter avec la diminution de l'exposition à un cadre long, ni elle ne peut pas augmenter avec la diminution du taux d'exposition au cadre. Imx290 est un tel capteur. Selon la configuration standard de Sony, le nombre maximum de lignes d'exposition à un cadre court est de 8 lignes. Le document de la DOL imx307 décrit le mode de rapport d'exposition décroissant. Selon la configuration intérieure, le nombre maximal de lignes d'exposition à un cadre court est de 222 lignes. Le document de la DOL imx290 ne voit pas la description. Veuillez consulter Sony pour plus de détails. support.

```text
CISHdrTimeRegOdevity=1.00 0.00
CISHdrTimeRegSumFac=1.00 6.00
```

Le document Sony DOL a la description suivante:

![DOL à deux images et formules d'exposition — figure originale en anglais, page 222](/docs/rockchip-isp30-vi-driver/assets/en-p222-X957.webp)

* Paramètres à deux images et formules d'exposition DOL — figure originale en anglais, page 222*

| Article | Symbole | Configuration du registre | Valeur de réglage / condition |
| --- | --- | --- | --- |
| Nombre de jeux de cadres | FSC | VMAX | VMAX × 2 |
| Réglage du bouton d'arrêt de SEF1 | SHS1 | SHS1 | 2 ou plus et RHS1 - 2 ou moins |
| Calendrier de lecture de SEF1 | RHS1 | RHS1 | 2n+5 (n = 0, 1, 2 ...) et RHS1 ≤ FSC - BRL × 2 - 21 |
| Calendrier des volets de la FLE | SHS2 | SHS2 | RHS1 + 2 ou plus et FSC - 2 ou moins |

| Article | Symbole | Formule | Unité | Remarques |
| --- | --- | --- | --- | --- |
| Temps d'exposition au FEL | t_LEF | FSC - (SHS2 + 1) | H | - |
| SEF1 durée d'exposition | t_SEF1 | RHS1 - (SHS1 + 1) | H | - |
| Taux d'exposition | - | t_LEF / t_SEF1 | - | Combiner 2 cadres |

CISHdrTimeRegMin:

La valeur minimale d'exposition des cadres longs peut être calculée à l'aide du tableau:

Exposition à un long cadre = FSC-SHS2-1=FSC-(FSC-2)-1=1

exposition à un cadre court = RHS1-SHS1-1=RHS1-(SHS1-2)-1=1

Donc le comportement d'exposition minimum en HDR est 1

CISHdrTimeRegOdevity: Dans le tableau, shs1 et shs2 n'ont pas de restrictions comme 2n ou 2n+1, de sorte que la ligne d'exposition correspondante peut être incrémentée par 1

CISHdrTimeRegSumFac:

La somme des expositions à long et à court terme =(FSC-SHS2-1)+ (RHS1-SHS1-1)

SHS2 et SHS1 prennent la valeur minimale en même temps pour maximiser l'exposition des cadres longs et courts

La somme des expositions à long et à court terme =(FSC-(RHS1+2)-1)+ (RHS1-2-1)=FSC-6

Pour 2 cadres de DOL hdr, FSC=2vts, la somme maximale d'exposition des cadres longs et courts est donc =2vts-6

C'est-à-dire, CISHdrTimeRegSumFac=[2 6], mais pour la commodité du calcul, Sony , le pilote DOL hdr utilisera FSC comme l'aec téléchargé par vts, c'est-à-dire, les vts téléchargés ont en fait été doublés, donc CISHdrTimeRegSumFac= [1 6]

```text
CISTimeRegUnEqualEn=1
```

Si le temps des cadres longs et courts peut être égal, en raison de la limitation imx290 de cadre court, il ne peut être égal en aucune circonstance

```text
CISHdrGainIndSetEn=1
```

Si le gain des cadres longs et courts doit être réglé de la même façon, 1 signifie qu'il peut être réglé à des valeurs différentes, 0 signifie que le gain des cadres longs et courts doit être le même, voir la description du capteur pour les détails, certains capteurs partagent un ensemble de registres pour les cadres longs et courts, et certains capteurs ont des gains différents dans les cadres longs et courts. Cependant, pour des raisons de conception, les deux ensembles de registres doivent être réglés à la même valeur. Pour exposer la justesse de la décomposition, ce paramètre doit être rempli avec précision.

Remarque :

imx290 doit prêter attention au réglage de la valeur FPGC PFGC_1, le document DOL a une description spécifique.

```text
FullResolution=1920x1080
GainRange=1 2 20 20 1 0 20 2 4 10 0 1 20 40 4 8 5 -20 1 40 60 8 16 2.5 -40 1 60 80 16 32 1.25 -60 1 80 100 32 64 0.625 -80 1 100 120 64 128 0.3125 -100 1 120 140 128 256 0.15625 -120 1 140 160 256 512 0.078125 -140 1 160 180 512 1024 0.0390625 -160 1 180 200
IsLinear=0
```

La plate-forme Rk prend en charge le réglage de la valeur de gain dans plusieurs et le réglage de la valeur de gain dans le mode sony db. 0 signifie que db est utilisé. La méthode db peut être utilisée directement pour imx290, ou la formule de décomposition GainRange ci-dessus peut être utilisée. La formule de décomposition GainRange aura une légère erreur, après tout La courbe non linéaire est divisée en plusieurs courbes linéaires.

```text
NonLinear=DB_MODE
PatternMode=RGGB
TimeFactor=0 0 1 0.5
```

Formule de décomposition du temps, il est recommandé de conserver cette formule, si le calcul ne répond pas à la formule, le pilote du capteur fera la conversion.

```text
hdr_dcg_ratio=2
normal_dcg_ratio=2
```

Le rapport Dcg a été décrit ci-dessus.

```text
SensorFlip=0
```

L'état de retournement miroir par défaut, miroir bit0, flip bit1

## 20. Appendice A Liste des commandes du pilote V4L2 du SIC {#20-appendix-a-cis-driver-v4l2-controls-list}

<!-- Source: English PDF p224, table unit 1960 -->

| CID | descriptif |
| --- | --- |
| V4L2_CID_VBLANK | Blanchiment vertical. La période de repos après chaque image pendant laquelle aucune donnée d'image n'est produite. L'unité de brouillage vertical est une ligne. Chaque ligne a une longueur de largeur d'image plus un blancage horizontal au taux de pixel défini par le contrôle V4L2_CID_PIXEL_RATE dans le même sous-appareil. |
| V4L2_CID_HBLANK | Blanchiment horizontal. La période de repos après chaque ligne de données d'image pendant laquelle aucune donnée d'image n'est produite. L'unité de brouillage horizontal est pixels. |
| V4L2_CID_EXPOSURE | Détermine le temps d'exposition du capteur de la caméra. Le temps d'exposition est limité par l'intervalle de trame. |
| V4L2_CID_ANALOGUE_GAIN | Le gain analogique est un gain qui affecte tous les composants de couleur de la matrice pixel. L'opération gain est effectuée dans le domaine analogique avant conversion A/D. |
| V4L2_CID_PIXEL_RATE | Taux de pixel dans les tampons source du sous-dev. Ce contrôle est en lecture seule et son unité est pixels / seconde. Ex bus mipi:pixel_rate = link_freq * 2 * nr_of_lanes / bits_per_sample |
| V4L2_CID_LINK_FREQ | Fréquence des bus de données. Avec le code pixel du bus média, type de bus (cycles d'horloge par échantillon), la fréquence de bus de données définit la vitesse de pixel (V4L2_CID_PIXEL_RATE) dans le tableau pixel (ou peut-être ailleurs, si l'appareil n'est pas un capteur d'image). Le taux de trame peut être calculé à partir de l'horloge pixel, de la largeur et de la hauteur de l'image et du blancage horizontal et vertical. Bien que le contrôle de la vitesse des pixels puisse être défini ailleurs que dans le sous-dev contenant le tableau des pixels, la vitesse de l'image ne peut pas être obtenue à partir de ces informations. Ceci est dû au fait que seulement sur le tableau pixel, on peut supposer que l'information de suppression verticale et horizontale est exacte : aucun autre effacement n'est autorisé dans le tableau pixel. La sélection du taux de trame est effectuée en sélectionnant le blancage horizontal et vertical souhaité. L'unité de ce contrôle est Hz. |

## 21. Les États-Unis d'Amérique Annexe B Tableau MEDIA_BUS_FMT {#21-appendix-b-media_bus_fmt-table}

<!-- Source: English PDF p225, table unit 1962 -->

| Type de capteur CIS | Format de sortie du capteur |
| --- | --- |
| La MAU de Bayer | MEDIA_BUS_FMT_SBGGR10_1X10 MEDIA_BUS_FMT_SRGGB10_1X10 MEDIA_BUS_FMT_SGBRG10_1X10 MEDIA_BUS_FMT_SGRBG10_1X10 MEDIA_BUS_FMT_SRGGB12_1X12 MEDIA_BUS_FMT_SBGGR12_1X12 MEDIA_BUS_FMT_SGBRG12_1X12 MEDIA_BUS_FMT_SGRBG12_1X12 MEDIA_BUS_FMT_SRGGB8_1X8 MEDIA_BUS_FMT_SBGGR8_1X8 MEDIA_BUS_FMT_SGBRG8_1X8 MEDIA_BUS_FMT_SGRBG8_1X8 |
| YUV | MEDIA_BUS_FMT_YUYV8_2X8 MEDIA_BUS_FMT_YVYU8_2X8 MEDIA_BUS_FMT_UYVY8_2X8 MEDIA_BUS_FMT_VYUY8_2X8 MEDIA_BUS_FMT_YUYV10_2X10 MEDIA_BUS_FMT_YVYU10_2X10 MEDIA_BUS_FMT_UYVY10_2X10 MEDIA_BUS_FMT_VYUY10_2X10 MEDIA_BUS_FMT_YUYV12_2X12 MEDIA_BUS_FMT_YVYU12_2X12 MEDIA_BUS_FMT_UYVY12_2X12 MEDIA_BUS_FMT_VYUY12_2X12 |
| Seul Y (noir et blanc) est un capteur brut de poids corporel | MEDIA_BUS_FMT_Y8_1X8 MEDIA_BUS_FMT_Y10_1X10 MEDIA_BUS_FMT_Y12_1X12 |

## 22. La Commission a adopté une résolution sur la question. Annexe C Liste de références du SIC {#22-appendix-c-cis-reference-driver-list}

<!-- English PDF p226; continuation p227 follows. -->

| Interface SIC | Type de sortie | Cadre / champ | pilote de référence |
| --- | --- | --- | --- |
| MIPI | La MAU de Bayer | cadre | 0.3M: ov7750.c, gc0403.c 0.9M jx_h62.c 1.2M ov9750.c jx-h65.c 2M ov2685.c ov2680.c ov2735.c ov02g10.c ov02b10.c gc2385.c gc2355.c gc2053.c sc2232.c sc2239.c sc223a sc210iot.c sp250a.c 4M gc4c33.c jx_k04.c os04c10.c sc401ai.c 5M ov5695.c ov5648.c ov5670.c gc5024.c gc5025.c gc5035.c hm5040.c sc5239.c hynix_hi556.c 8M ov8858.c |

<!-- Source: English PDF p227, table unit 1973 -->

| Interface de données du SIC | Type de données de sortie du SIC | Cadre/champ | Moteur de référence |
| --- | --- | --- | --- |
|  |  |  | os08a10.c os08a20.c sc8220 imx378.c imx317.c imx219.c gc8034.c hynix_hi846.c s5kgm1sp.c s5k4h7yx.c 13M ov13850.c ov13b10.c imx258.c ov12d2q.c |
| MIPI | Bayer brut | cadre | 2M imx307.c imx327.c imx462.c gc2093.c ov02k10 ov2718.c sc200ai.c sc2310.c jx-f37.c 4M ov4689.c os04a10.c imx347.c imx464.c sc4238.c 5M imx335.c os05a20.c sc500ai.c 8M imx334.c imx415.c |
| MIPI | YUV | cadre | 2M gc2145.c |

<!-- Source: English PDF p228, table unit 1974 -->

| Interface de données du SIC | Type de données de sortie du SIC | Cadre/champ | Moteur de référence |
| --- | --- | --- | --- |
| MIPI | RAW BW | cadre | 0.3M ov7251.c 1M ov9281.c 1.3M sc132gs.c |
| MIPI | YUV | champ | tc35874x.c |
| ITU.BT601 | La MAU de Bayer |  | 2M imx323.c ar0230.c |
| ITU.BT601 | YUV |  | 0.3M gc0329.c gc0312.c gc032a.c 2M gc2145.c gc2155.c gc2035.c bf3925.c |
| ITU.BT601 | RAW BW |  | 0.3M sc031gs.c 1.3M sc032gs.c |
| ITU.BT656 | La MAU de Bayer |  | 2M imx323(Peut être pris en charge) |

## 23. Annexe D Liste des pilotes de référence VCM {#23-appendix-d-vcm-driver-ic-reference-driver-list}

| pilote de référence |
| --- |
| vm149c.c |
| dw9714.c |
| dw9718.c |
| fp5510.c |
| gt9760s.c |
| fp5501.c (moteur à pas) |
| mp6507.c (moteur à pas) |
| ms41908.c (moteur à pas) |

## 24. Les droits de l'homme sont garantis par le Pacte international relatif aux droits civils et politiques. Annexe E Liste des pilotes de référence du témoin de lumière éclair {#24-appendix-e-flash-light-driver-ic-reference-driver-list}

| pilote de référence |
| --- |
| sgm3784.c |
| leds-rgb13h.c (contrôle GPIO) |

{% endraw %}
