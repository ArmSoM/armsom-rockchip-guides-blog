---
title: 'Rockchip ISP30 Optimisation de la couleur : guide complet AWB, CCM et 3DLUT'
description: 'Référence couleur complète ISP30 V3.0.2 : détection des points blancs et stratégie AWB, calibrage et logs, matrices CCM et différences de couleurs, et outils et exemples 3DLUT.'
translation_key: 076-rockchip-isp30-color-optimization
slug: 076-rockchip-isp30-color-optimization
lang: fr
date: '2026-10-19'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- Rockchip
- ISP30
- AWB
- CCM
- 3DLUT
keywords: ArmSoM Rockchip ISP30 AWB CCM 3DLUT
excerpt: 'Référence couleur complète ISP30 V3.0.2 : détection des points blancs et stratégie AWB, calibrage et logs, matrices CCM et différences de couleurs, et outils et exemples 3DLUT.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip ISP30 Optimisation de la couleur : guide complet AWB, CCM et 3DLUT

Cet article conserve l'ensemble de l'organisme technique (PDF pp.9–84) de la source anglaise V3.0.2 de 84 pages. Aucune source chinoise n'a été fournie. Le chinois et le russe sont des traductions complètes de cet organisme; toutes les langues utilisent les mêmes chiffres originaux indépendants du PDF anglais, y compris les étiquettes de l'interface utilisateur chinoise déjà présentes. Les équations vectorielles omises sur p.64 sont également restaurées; les équations, les tableaux et le code peuvent être modifiés. Les préfixes de log/fin des lignes déjà recadrées dans la source et les références d'image source non rendues ne sont pas inventées.

Il s'agit d'une référence de plate-forme ArmSoM sans validation matérielle. Vérifier le tableau réel, SoC, ISP, Sensor, SDK/BSP, AIQ, IQ Tool et noyau. La table de produits p.2 liste RK3566/RK3568 avec un champ de noyau vide; p.9 identifie ISP30/RK3588, tandis que p.77 mentionne RK1109. Ces champs contradictoires sont enregistrés plutôt que généralisés à tous les tableaux ArmSoM. Les résultats des exemples sources ne sont pas des mesures ArmSoM. Aucun code, aucune configuration de caméra ou mise à jour IQ n'a été exécuté.

Informations de version technique conservées : V2.0.0 modifie IQ XML en JSON et prend en charge l'outil AIQ V2.0x60.0/IQ V2.0.2; V2.0.1 adapte ISP21/RK356X; V3.0.0 adapte ISP30/RK3588; V3.0.1 supprime la configuration manuelle CCM/3DLUT JSON, avec mode automatique en ligne seulement; V3.0.2 AWB cible l'outil IQ V2.1.0. Les exemples XML, les instructions non supportées par les astres et les différentes références ISP dans le corps restent traçables à la source.

| SoC | Amandes (source p.2) |
|---|---|
| RK3566 / RK3568 | Source non précisée |

[NOTES ÉDITORIALES](/docs/rockchip-isp30-color-optimization/EDITORIAL-NOTES.md). [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.9, block 0 -->

## 1 Aperçu général {#1-overview}

<!-- Source EN PDF p.9, block 1 -->

Les modules de réglage de couleur liés à ISP30 incluent la balance automatique blanche (AWB), la correction de couleur (CC) et la table de recherche de trois dimensions (3dlut)

<!-- Source EN PDF p.9, block 2 -->

ISP21 (RK3566/RK3568) et ISP20 (RV1126/RV1109) Les modules CCM et 3DLUT ne sont pas différents, et les différences à prendre en compte pour le débogage AWB sont les suivantes :

<!-- Source EN PDF p.9, block 3 -->

(1) Les configurations multifenêtres de fenêtres pour enfants ne sont pas prises en charge sur ISP21

<!-- Source EN PDF p.9, block 4 -->

(2) Mise à jour de l'algorithme 3dyuv

<!-- Source EN PDF p.9, block 5 -->

(3) La case supplémentaire ne supporte que la déduction de points blancs et ne supporte pas l'utilisation comme source lumineuse ponctuelle supplémentaire

<!-- Source EN PDF p.9, block 6 -->

(4) Ajout de la fonction de luminosité et de poids différents du point blanc

<!-- Source EN PDF p.9, block 7 -->

(5) Ajout de la fonction de poids de bloc

<!-- Source EN PDF p.9, block 8 -->

(6) Le domaine xy est configuré avec deux tailles de boîtes par source lumineuse, une de moins que ISP20

<!-- Source EN PDF p.9, block 9 -->

ISP30 (RK3588) et ISP21 (RK3566/RK3568) Les modules CCM et 3DLUT ne sont pas différents, mais les modules 3DLUT ajoutent des outils (voir description du module 3DLUT), le débogage AWB doit prêter attention aux différences suivantes:

<!-- Source EN PDF p.9, block 10 -->

(1) La boîte supplémentaire supporte la déduction des points blancs et peut également être utilisée comme source lumineuse ponctuelle supplémentaire

<!-- Source EN PDF p.9, block 11 -->

(2) L'outil a amélioré le débogage du seuil YUV (voir l'exemple 2)

<!-- Source EN PDF p.9, block 12 -->

## 2 AWB {#2-awb}

<!-- Source EN PDF p.9, block 13 -->

### 2.1 Description des caractéristiques {#21-feature-description}

<!-- Source EN PDF p.9, block 14 -->

L'algorithme automatique de balance blanche peut calculer automatiquement le gain de WB (le gain de balance blanche du canal R G B) et le multiplier avec le canal RGB pour restaurer le blanc affecté par la lumière ambiante au blanc pur, en veillant à ce que la couleur d'imagerie de l'appareil soit compatible avec la couleur réelle de l'objet dans différentes conditions de lumière. Lorsqu'il y a un point blanc dans la scène, le gain WB est calculé en fonction du point blanc détecté automatiquement, et lorsqu'il n'y a pas de point blanc dans la scène, le gain WB est obtenu par la méthode de couleur simple. Le module d'adaptation de couleur ajuste la cible de correction de l'équilibre blanc de sorte que l'image après correction de l'équilibre blanc soit aussi cohérente que possible avec l'apparence perçue par l'œil humain. Module de réglage des tons, ajuster le ton général selon votre préférence. L'équilibre blanc automatique est constitué de statistiques matérielles et de politiques logicielles, comme le montre le diagramme de flux AWB

<!-- Source EN PDF p.10, block 15 -->

![Figure source en anglais, PDF p.10, #15](/docs/rockchip-isp30-color-optimization/assets/en-p10-figure1.webp)

* Chiffre source anglais, PDF p.10, #15.*

<!-- Source EN PDF p.10, block 16 -->

Figure AWB Débit

<!-- Source EN PDF p.10, block 17 -->

### 2.2 Paramètres clés {#22-key-parameters}

<!-- Source EN PDF p.10, block 18 -->

Les paramètres ISP21 sont affichés dans le nœud wb_v21 du fichier Json IQ;

<!-- Source EN PDF p.10, block 19 -->

#### 2.2.1 Correction de la balance blanche activée et sélection du mode de balance blanche {#221-white-balance-correction-enabled-and-white-balance-mode-selection}

<!-- Source EN PDF p.10, block 20 -->

Sous le nœud de contrôle

<!-- Source EN PDF p.11, block 21 -->

| Nom | Descriptif |
|---|---|
| contour | La valeur est 0 ou 1 0 signifie que la correction de la balance blanche est effectuée, et le gain de la balance blanche utilisée est contrôlé par le mode 1 signifie qu'aucune correction de la balance blanche n'est effectuée. |
| mode | La valeur CALIB_WB_MODE_AUTO ou CALIB_WB_MODE_MANUAL CALIB_WB_MODE_MANUAL indique que le gain manuel de balance blanche est utilisé CALIB_WB_MODE_AUTO ce qui signifie que le gain de niveau blanc est calculé à l'aide de l'algorithme automatique de balance blanche |

<!-- Source EN PDF p.11, block 22 -->

#### 2.2.2 Paramètres manuels de balance blanche {#222-manual-white-balance-parameters}

<!-- Source EN PDF p.11, block 23 -->

Sous le nœud manualPara

<!-- Source EN PDF p.11, block 24 -->

| nom | descriptif |
|---|---|
| mode | La valeur CALIB_MWB_MODE_CCT ou CALIB_MWB_MODE_WBGAIN ou CALIB_MWB_MODE_SCENE |
| Cfg.wbgain | Lorsque la plage de valeurs [0,5-3.9] mode == CALIB_MWB_MODE_WBGAIN, ce paramètre est appliqué à la balance blanche manuelle |
| cfg.scène | La valeur est CALIB_WB_SCENE_INCANDESCENT (indiquant une source lumineuse) ou CALIB_WB_SCENE_FLUORESCENT (pour la source lumineuse CWF) ou CALIB_WB_SCENE_WARM_FLUORESCENT (pour la source lumineuse U30) ou CALIB_WB_SCENE_DAYLIGHT (pour la source lumineuse D65) ou CALIB_WB_SCENE_CLOUDY_DAYLIGHT (pour la source lumineuse D50) ou CALIB_WB_SCENE_TWILIGHT (indiquant la source lumineuse HZ) ou CALIB_WB_SCENE_SHADE (pour la source lumineuse D75) Mode == Lorsque CALIB_MWB_MODE_SCENE est appliqué à la balance blanche manuelle |
| Cfg.cct | La valeur de CCT est [0-10000] La valeur CCRI est [-2,2], et la valeur CCRI est 0, qui est approximativement la source lumineuse sur le locus Planck dans le diagramme de chromaticité Mode == Lorsque CALIB_MWB_MODE_CCT, ce paramètre est appliqué à la balance blanche manuelle |

<!-- Source EN PDF p.11, block 25 -->

Plusieurs configurations sont:

<!-- Source EN PDF p.12, block 26 -->

```text
Auto White Balance + White Balance Correction Enabled (recommended)
control.bypass = 0;
control.mode = CALIB_WB_MODE_AUTO;
White balance correction is not enabled
control.wbBypass = 1;
Manual white balance + white balance correction enabled
control.wbBypass = 0;
control.mode = CALIB_WB_MODE_MANUAL;
manualPara.mode = CALIB_MWB_MODE_WBGAIN;
manualPara.cfg.wbgain = [1,1,1,1];
```

<!-- Source EN PDF p.12, block 27 -->

#### 2.2.3 Paramètres de balance automatique blanche {#223-auto-white-balance-parameters}

<!-- Source EN PDF p.12, block 28 -->

Les paramètres suivants sont tous en mode auto blanc balance. Dans les nœuds autoPara (les membres ISP20 et ISP21 sont différents) et autoExtPara (les membres ISP20 et ISP21 sont les mêmes). Les paramètres suivants sont des membres des deux structures.

<!-- Source EN PDF p.12, block 29 -->

#### 2.2.4 hdrPara {#224-hdrpara}

<!-- Source EN PDF p.12, block 30 -->

Correspondant à la structure autoPara.hdrPara, pour le capteur hdr, vous pouvez spécifier l'un des cadres longs, moyens et courts pour effectuer des statistiques de balance blanche, et il est recommandé d'utiliser le mode automatique.

<!-- Source EN PDF p.12, block 31 -->

| Nom | descriptif |
|---|---|
| frameChooseMode | Valeurs CALIB_AWB_INPUT_RAW_FIXED, CALIB_AWB_INPUT_RAW_AUTO, CALIB_AWB_INPUT_BAYERNR et CALIB_AWB_INPUT_DRC. CALIB_AWB_INPUT_RAW_FIXED Sélection fixe d'un cadre long ou court brut, spécifiée par frameChoose; CALIB_AWB_INPUT_RAW_AUTO sélectionner automatiquement des cadres longs ou courts de RAW pour les statistiques de balance blanche; CALIB_AWB_INPUT_BAYERNR Sélectionner la sortie du module bayer2dnr; CALIB_AWB_INPUT_DRC Sélectionnez la sortie du module DRC; |
| frameChoose | mode hdr et frameChooseMode est valide CALIB_AWB_INPUT_RAW_FIXED; Sous deux cadres HDR: la valeur est 0 ou 1; 0 Sélectionner des cadres courts (raw_in_short) pour les statistiques de balance blanche; 1 Sélectionner des cadres longs (raw_in_long-) pour les statistiques de balance blanche; |

<!-- Source EN PDF p.12, block 32 -->

#### 2.2.5 limitRange {#225-limitrange}

<!-- Source EN PDF p.12, block 33 -->

(1) Correspondant à la structure autoPara.limitRange en JSON, la gamme de pixel des statistiques de points blancs est entrée, et les points au-delà de la plage ne sont pas comptés. Voulez augmenter le nombre de points blancs pour augmenter la plage de valeur; Pour améliorer la précision du point blanc, ajustez la plage de façon que les points participant au comptage ne soient pas trop sombres ou trop lumineux. Différentes plages de configurations de luminosité ambiante sont prises en charge, et la plage réelle est obtenue par interpolation linéaire de ces configurations.

<!-- Source EN PDF p.13, block 34 -->

| Nom | Descriptif |
|---|---|
| lumaValue | La plage de luminosité ambiante est de 0-255000 |
| maxR | La limite droite de la gamme de valeurs R-canal, la valeur recommandée est 255-Noir niveau- 3, et la valeur maximale est 255 |
| minR | La limite gauche de la plage de valeurs du canal R, la valeur recommandée est 3, et la valeur minimale est 0 |
| maxG | La limite droite de la gamme de valeurs du canal G, la valeur recommandée est 255-Noir niveau- 3, et la valeur maximale est 255 |
| minG | La limite gauche de la plage de valeurs du canal G, la valeur recommandée est 3, et la valeur minimale est 0 |
| maxB | La limite droite de la plage de valeurs du canal B, la valeur recommandée est 255 - niveau noir -3, et la valeur maximale est 255 |
| minB | La limite gauche de la plage de valeurs du canal B, la valeur recommandée est 3, et la valeur minimale est 0 |
| maxY | La limite droite de la gamme de valeurs du canal Y, la valeur recommandée est 255-Noir niveau- 3, et la valeur maximale est 255 |
| minY | La limite gauche de la plage de valeurs du canal Y, la valeur recommandée est 3, et la valeur minimale est 0 |

<!-- Source EN PDF p.13, block 35 -->

#### 2.2.6 mainWindow {#226-mainwindow}

<!-- Source EN PDF p.13, block 36 -->

La configuration principale de la fenêtre des statistiques awb correspond à la structure autoPara.mainWindow dans JSON. Mode de configuration automatique est recommandé; Pour des applications spéciales, comme lorsque les couleurs se trouvant autour de la lentille grand angle sont lourdes, la taille principale de la fenêtre peut être personnalisée pour réduire l'impact sur les statistiques AWB

<!-- Source EN PDF p.13, block 37 -->

| Nom | Descriptif |
|---|---|
| mode | Définissez la valeur CALIB_AWB_WINDOW_CFG_FIXED ou CALIB_AWB_WINDOW_CFG_AUTO CALIB_AWB_WINDOW_CFG_AUTO pour configurer automatiquement la fenêtre principale de statistiques à la taille RAW, la valeur recommandée est CALIB_AWB_WINDOW_CFG_FIXED Taille de fenêtre de statistiques personnalisées |
| fenêtre | Lorsque le mode est 1, active window=[h_offset,v_offset,h_size,v_size], h représente la direction horizontale, v représente la direction verticale de h_offset, v_offset, h_size, v_size valeur est 0-1 La valeur est [0, 0, 1, 1] indique l'utilisation de la fenêtre complète, c'est-à-dire la taille de RAW |

<!-- Source EN PDF p.14, block 38 -->

#### 2.2.7 downScaleMode {#227-downscalemode}

<!-- Source EN PDF p.14, block 39 -->

Correspond au membre autoPara.downScaleMode dans JSON

<!-- Source EN PDF p.14, block 40 -->

| Nom | Descriptif |
|---|---|
| downScaleMode | La valeur CALIB_AWB_DS_4X4 ou CALIB_AWB_DS_8X8 CALIB_AWB_DS_4X4 indique que l'échantillonnage de descente 4x4 brut est utilisé comme entrée du module statistique AWB, et les multiples d'échantillonnage de descente des directions horizontale et verticale sont ds_w, et le ds_h sont 4 CALIB_AWB_DS_8X8 indique que l'échantillonnage de descente 8x8 brut est utilisé comme entrée du module statistique AWB, et les multiples d'échantillonnage de descente dans les directions horizontale et verticale ds_ w, ds_h sont tous 8, par défaut |

<!-- Source EN PDF p.14, block 41 -->

#### 2.2.8 lscBypassEnable {#228-lscbypassenable}

<!-- Source EN PDF p.14, block 42 -->

Correspond au membre autoPara.lscBypassEnable dans JSON

<!-- Source EN PDF p.14, block 43 -->

| Nom | Descriptif |
|---|---|
| lscBypassEnable | La valeur est 0 ou 1; 0 Correction de l'ombrage des lentilles (LSC) de la voie statistique de l'équilibre blanc n'est pas activée; 1 LSC permet la voie statistique de l'équilibre blanc; module LSC qui n'affecte pas le chemin principal de l'ISP |

<!-- Source EN PDF p.14, block 44 -->

#### 2.2.9 blkStatisticsEnable {#229-blkstatisticsenable}

<!-- Source EN PDF p.14, block 45 -->

Correspond au membre autoPara.blkStatisticsEnable dans JSON

<!-- Source EN PDF p.14, block 46 -->

| Nom | Descriptif |
|---|---|
| blkStatisticsEnable | La valeur est 0 ou 1; 0 La fonction de statistiques par blocs de 15 x 15 n'est pas activée; 1 La fonction de statistiques par blocs de 15 x 15 est activée; |

<!-- Source EN PDF p.14, block 47 -->

#### 2.2.10 blkMeasureMode {#2210-blkmeasuremode}

<!-- Source EN PDF p.14, block 48 -->

Correspond au membre autoPara.blkMeasureMode dans JSON

<!-- Source EN PDF p.15, block 49 -->

| Nom | Descriptif |
|---|---|
| blkMeasureMode | Valeur CALIB_AWB_BLK_STAT_MODE_ALL_V201 ou CALIB_AWB_BLK_STAT_MODE_REALWP_V201; CALIB_AWB_BLK_STAT_MODE_ALL_V201 désigne la valeur cumulative de tous les points du bloc statistique de blocs 15x15, la valeur par défaut; CALIB_AWB_BLK_STAT_MODE_REALWP_V201 désigne la valeur cumulative du point blanc dans le bloc statistique de blocs 15x15; |

<!-- Source EN PDF p.15, block 50 -->

#### 2.2.11 Le processus de détection des points blancs pour le matériel {#2211-the-white-point-detection-process-for-hardware}

<!-- Source EN PDF p.15, block 51 -->

![Chiffre source en anglais, PDF p.15, #51](/docs/rockchip-isp30-color-optimization/assets/en-p15-figure1.webp)

* Chiffre source en anglais, PDF p.15, #51.*

<!-- Source EN PDF p.15, block 52 -->

Processus de détection des points blancs de la figure AWB

<!-- Source EN PDF p.15, block 53 -->

Comme le montre le diagramme du programme de détection du flux de points blancs, déterminer s'il s'agit d'un point blanc des trois domaines

<!-- Source EN PDF p.16, block 54 -->

| Nom | Descriptif |
|---|---|
| uvDetectionEnable | La valeur est 0 ou 1; 0 domaine UV non-blanc point filtrage n'est pas activé; 1 domaine UV non-blanc point filtrage est activé, sélectionnez le domaine UV point blanc selon l'état du point blanc; |
| xyDetectionEnable | La valeur est 0 ou 1; 0 XY domaine non-blanc point filtrage n'est pas activé; 1 domaine XY domaine non-blanc point filtrage est activé, sélectionnez le domaine XY domaine point blanc selon l'état du point blanc; |
| yuvDetectionEnable | La valeur est 0 ou 1; 0 le filtrage de points non blancs du domaine YUV n'est pas activé; 1 le filtrage de points non blancs du domaine YUV est activé, sélectionnez le point blanc du domaine YUV selon l'état du point blanc; |

<!-- Source EN PDF p.16, block 55 -->

Les trois paramètres ci-dessus sont des membres de la jonction autoPara, lorsque ces trois paramètres sont configurés à 0, ils tombent dans la fenêtre statistique, et les points avec la luminosité requise seront traités comme des points blancs. Cela peut être utilisé lorsque vous n'avez pas le temps de calibrer et que vous voulez regarder l'effet avec un regard spoty après l'équilibre automatique blanc.

<!-- Source EN PDF p.16, block 56 -->

##### 2.2.11.1 RGB2XY {#22111-rgb2xy}

<!-- Source EN PDF p.16, block 57 -->

Les paramètres de transformation de domaine RGB à XY sont générés automatiquement par l'outil d'étalonnage et correspondent à la structure autoPara.rgb2TcsPara dans JSON

<!-- Source EN PDF p.16, block 58 -->

| Nom | Descriptif |
|---|---|
| pseudoLumWeight | Faire le point blanc de différentes sources lumineuses autant que possible sur une ligne droite, les paramètres sont générés par l'outil d'étalonnage, la plage de valeur est 0~1, il n'est pas recommandé de régler |
| rotationMat | Rotation de la matrice pour faire l'axe des x caractériser le changement de température de couleur du rayonnement du corps noir, et l'axe des y pour représenter la source lumineuse avec la même variation de température, les paramètres sont générés par l'outil d'étalonnage, la plage de valeur est [-3.99, 3.99], il n'est pas recommandé de régler |

<!-- Source EN PDF p.16, block 59 -->

##### 2.2.11.2 Détecteur de points blancs du domaine XY {#22112-xy-domain-white-points-detector}

<!-- Source EN PDF p.16, block 60 -->

![Figure source en anglais, PDF p.16, #60](/docs/rockchip-isp30-color-optimization/assets/en-p16-figure1.webp)

* Chiffre source en anglais, PDF p.16, #60.*

<!-- Source EN PDF p.16, block 61 -->

Figure XY domaine blanc point intervalle

<!-- Source EN PDF p.17, block 62 -->

L'intervalle de points blancs du champ XY est indiqué ci-dessus, et le point blanc à l'intérieur de la boîte rectangulaire est le point blanc. Il y a deux tailles d'intervalles de points blancs, et l'intervalle de points blancs est indiqué dans la figure [x0,x1,y0,y1]. Régler manuellement la génération d'intervalle de points blancs sur l'outil d'étalonnage, correspondant à la structure autoPara.lightSources.xyRegion de SON

<!-- Source EN PDF p.17, block 64 -->

| Nom | Descriptif |
|---|---|
| normale | L'intervalle de points blancs dans la case médiane, la plage de valeurs est [-8.7.99] |
| gros | Intervalle de point blanc grand boîte, plage de valeurs [-8.7.99] |

<!-- Source EN PDF p.17, block 65 -->

##### 2.2.11.3 Détecteur de points blancs du domaine UV {#22113-uv-domain-white-points-detector}

<!-- Source EN PDF p.17, block 66 -->

![Figure source en anglais, PDF p.17, #66](/docs/rockchip-isp30-color-optimization/assets/en-p17-figure1.webp)

* Chiffre source en anglais, PDF p.17, #66.*

<!-- Source EN PDF p.17, block 67 -->

Figure Domaine UV intervalle point blanc

<!-- Source EN PDF p.17, block 68 -->

L'intervalle de points blancs du domaine UV est montré ci-dessus, et le point blanc dans la case quad correspond à la structure autoPara.lightSources.uvRegion de JSON

<!-- Source EN PDF p.17, block 69 -->

| Nom | Descriptif |
|---|---|
| u | La coordonnée U de l'état du point blanc du domaine UV constitue une boucle fermée, comme [u0,1u u2,u3,u0], la plage de valeurs [0,255], et la valeur décimale de place ne peut être que 0 ou 0,5 Régler manuellement la génération d'intervalles de points blancs |
| v | La coordonnée V de l'état du point blanc du domaine UV constitue une boucle fermée, telle que [v0, v1 v2, v3, v0], la plage de valeurs [0,255], la valeur décimale de la place ne peut être que 0 ou 0,5 Réglée manuellement sur l'outil d'étalonnage pour générer |

<!-- Source EN PDF p.17, block 70 -->

##### 2.2.11.4 RGB2RYUV {#22114-rgb2ryuv}

<!-- Source EN PDF p.17, block 71 -->

Le paramètre de changement de RGB à rotation espace YUV correspond à la matrice autoPara.rgb2RotationYuvMat de JSON

<!-- Source EN PDF p.17, block 72 -->

```text
rgb2RotationYuvMat=[u0,u1,u2,uoffset
v0,v1,v2,voffset
y0,y1,y2,yoffset]
```

<!-- Source EN PDF p.18, block 75 -->

| Nom | Descriptif |
|---|---|
| u0,u1,u2,v0,v1,v2,y0,y1,y2 | La plage de valeurs [-1,1] génère automatiquement une précision de 1/2^9 sur l'outil d'étalonnage |
| Le nombre de jours de travail est égal à la durée de travail. | La plage de valeurs [255,254] génère automatiquement une précision de 1/2^4 sur l'outil d'étalonnage |

<!-- Source EN PDF p.18, block 76 -->

##### 2.2.11.5 Détecteur de points blancs du domaine RYUV {#22115-ryuv-domain-white-points-detector}

<!-- Source EN PDF p.18, block 77 -->

Déterminer si c'est un point blanc en calculant la différence de luminosité entre le point (y0,u0,v0) et le point blanc théorique (y',u0,v0) diff = \=y0-y'\= dans la scène. Si diff <th, le point est considéré comme un point blanc, sinon ce n'est pas un point blanc. Différents seuils de points blancs peuvent être fixés pour différentes positions (par la composante u), comme le montre la ligne segmentée

<!-- Source EN PDF p.18, block 78 -->

![Figure source anglaise, PDF p.18, #78](/docs/rockchip-isp30-color-optimization/assets/en-p18-figure1.webp)

* Chiffre source en anglais, PDF p.18, #78.*

<!-- Source EN PDF p.18, block 79 -->

Sur l'outil d'étalonnage, se référer à la diff et u des points (y0, u0, v0) dans la scène pour ajuster la ligne droite segmentée u-th de la source lumineuse correspondante pour atteindre l'objectif d'une estimation correcte des points blancs et de l'exclusion des points non blancs (cette fonction n'a pas été réalisée actuellement), la source lumineuse est obtenue par les méthodes XY et UV précédentes, la méthode YUV solide ne peut pas être activée séparément, et il est nécessaire de l'utiliser en conjonction avec la méthode XY ou UV de détection des points blancs.

<!-- Source EN PDF p.18, block 81 -->

Correspond à la structure de autoPara.lightSources.rtYuvRegion dans JSON

<!-- Source EN PDF p.19, block 82 -->

| Nom | Descriptif |
|---|---|
| lineVector | Le point blanc théorique (y',u0,v0) est obtenu à partir de (y0,u0,v0) pour calculer la plage de valeur de chaque composant du paramètre requis [0,255], et la précision est 1/(2^4) Il n'est pas recommandé de l'ajuster par l'outil d'étalonnage |
| disP1P2 | Le point blanc théorique (y',u0,v0) est obtenu à partir de (y0,u0,v0) et la plage de valeur de chaque composant du paramètre requis est calculée [0,5] obtenue par l'outil d'étalonnage et n'est pas recommandée pour ajuster |
| thcurve_u | La plage de valeur de chaque composant de la ligne u-th de la ligne u-th est [0,255], entier Note: La différence entre deux composants u adjacents est de la puissance de 2 |
| thcure_th | La plage de valeur de chaque composant de la ligne u-th à la pièce est [0,255] avec une précision de 1/(2^4) Note: La ligne u-th segmentée doit être en augmentation monotonique |

<!-- Source EN PDF p.19, block 83 -->

##### 2.2.11.6 Augmente l'intervalle des points non blancs {#22116-increases-the-interval-of-non-white-dots}

<!-- Source EN PDF p.19, block 84 -->

Généralement, le point qui tombe dans l'intervalle de points blancs de XY, UV et YUV en même temps sera un point blanc, et certains points non blancs peuvent également répondre à cette situation, et sont situés au centre de la gamme, ce qui est difficile à exclure. Dans ce cas, vous pouvez ajouter un intervalle de points non blancs à l'espace UV ou XY, et tout point qui tombe dans cet intervalle sera traité comme un point non blanc.

<!-- Source EN PDF p.19, block 85 -->

Le nombre maximal de points non blancs est de 7.

<!-- Source EN PDF p.19, block 86 -->

Correspond au paramètre autoPara.extraWpRange dans JSON,

<!-- Source EN PDF p.19, block 87 -->

![Chiffre source en anglais, PDF p.19, #87](/docs/rockchip-isp30-color-optimization/assets/en-p19-figure1.webp)

* Chiffre source en anglais, PDF p.19, #87.*

<!-- Source EN PDF p.20, block 88 -->

| Nom | Descriptif |
|---|---|
| domaine | La valeur CALIB_AWB_EXTRA_RANGE_DOMAIN_UV ou CALIB_AWB_EXTRA_RANGE_DOMAIN_XY CALIB_AWB_EXTRA_RANGE_DOMAIN_UV indique l'intervalle de points blancs dans l'UV domainCALIB_AWB_EXTRA_RANGE_DOMAIN_XY représente l'intervalle de points blancs du domaine XY |
| mode | La valeur CALIB_AWB_EXCLUDE_WP_MODE ou CALIB_AWB_EXTTRA_LIGHT_SOURCES_MODE CALIB_AWB_EXCLUDE_WP_MODE indique que la plage est un intervalle de points non blancs CALIB_AWB_EXTTRA_LIGHT_SOURCES_MODE indique que la plage est l'intervalle de points blancs de la source lumineuse supplémentaire (ce mode n'est pas pris en charge par ISP21) |
| fenêtre | La plage de configuration est affichée dans la figure ci-dessus [x0,001,y0,001] Lorsque le domaine=0, la plage de valeur est [0,511], où 1bit est décimale Lorsque le domaine=1, la plage de valeur est [-8192,8191], où 10 bits est décimale |

<!-- Source EN PDF p.20, block 89 -->

##### 2.2.11.7 Le point blanc a des poids différents pour différentes luminosités {#22117-the-white-point-has-different-weights-for-different-brightness}

<!-- Source EN PDF p.20, block 90 -->

Le module lumalimit mentionne que si vous voulez améliorer la précision des points blancs, vous devez ajuster la plage de valeurs de sorte que les points participant aux statistiques ne soient pas trop sombres ou trop lumineux. Ce module peut être considéré comme une version améliorée du module lumalimit, qui donne un poids inférieur aux points blancs trop lumineux ou trop sombres, et un poids supérieur aux points blancs qui conviennent aux gammes de luminosité. Vous pouvez régler dynamiquement les poids de points blancs de luminosité différente en fonction du nombre approprié de points blancs de luminosité et de luminosité ambiante de la scène, comme suit:

<!-- Source EN PDF p.20, block 91 -->

![Figure source en anglais, PDF p.20, #91](/docs/rockchip-isp30-color-optimization/assets/en-p20-figure1.webp)

* Chiffre source en anglais, PDF p.20, #91.*

<!-- Source EN PDF p.20, block 92 -->

On peut voir à partir de la figure que lorsque la proportion de points blancs de luminance appropriés est grande, le poids attribué à l'intervalle de luminance approprié (comme la plage y 80-224) est plus grand, tandis que le poids des autres zones sombres ou lumineuses est plus petit.

<!-- Source EN PDF p.20, block 93 -->

Correspond au paramètre autoPara.wpDiffLumaWeight dans JSON

<!-- Source EN PDF p.21, block 94 -->

| Nom | Descriptif |
|---|---|
| activer | La valeur de commutation activée par cette fonction est 0 ou 1 0 n'est pas activée 1 Activer |
| wpDiffWeiEnableTh | La fonction d'activation exige également que la condition de seuil soit remplie |
| wpDiffWeiEnableTh.wpDiffWeiNoTh | Le nombre de points blancs est supérieur à ce seuil avant la plage de valeurs [0,1] |
| wpDiffWeiEnableTh.wpDiffWeiLvValueTh | La luminosité ambiante est supérieure à ce seuil pour permettre la plage de valeurs [0-2555000] |
| wpDiffwei_y | La segmentation de la luminosité de l'histogramme de luminosité du point blanc, neuf points divisés en 8 bacs plage de valeur [0,255] Note : Il n'est pas recommandé d'ajuster la différence entre les deux composants adjacents à la puissance de 2 |
| perfectBinConf | Spécifier quel point blanc de la bin sur l'histogramme de luminosité de point blanc est un point blanc avec une grande confiance, c'est-à-dire, spécifier la luminosité appropriée, chaque composant correspond à une plage de valeur de bin de 0 ou 1 0 0 point blanc avec une faible confiance 1 point blanc avec une haute confiance |
| wpDiffWeiLvTh | Les deux composants correspondent à la luminosité ambiante de wpDiffWeiLvTh0 et à la plage de valeurs de wpDiffWeiLvTh1 [0-2555000] |
| wpDiffWeightLvSet | Différents rapports de points blancs avec différents niveaux de confiance sous différentes luminosités ambiantes peuvent être configurés avec différentes courbes, et la situation réelle est linéairement interpolée par ces courbes |
| wpDiffWeightLvSet_len | Nombre de luminosité ambiante |
| wpDiffWeightLvSet.LvValue | Valeur de luminosité ambiante |
| wpDiffWeightLvSet.ratioSet | Lorsque la luminosité ambiante est wpDiffWeightLvSet.LvValue, différents rapports de points blancs avec une grande confiance peuvent être configurés avec différentes courbes |
| wpDiffWeightLvSet.ratioSet_len | Nombre de points blancs avec une grande crédibilité |
| wpDiffWeightLvSet.ratioSet.ratioValue | Pourcentage de points blancs avec une grande confiance |
| wpDiffWeightLvSet.ratioSet.poids | Lorsque la luminosité ambiante est wpDiffWeightLvSet.LvValue, et que la proportion de points blancs avec une haute confiance est wpDiffWeightLvSet.ratioSet.ratioValue, le poids de luminosité correspond à une plage de valeurs de bin pour chaque composant [0,1] |

<!-- Source EN PDF p.22, block 96 -->

##### 2.2.11.8 Poids de chute {#22118-chunking-weights}

<!-- Source EN PDF p.22, block 97 -->

Le point blanc de différents blocs peut être configuré avec des poids différents, qui peuvent être configurés et utilisés selon les applications réelles, et il n'est pas recommandé de les utiliser sans exigences particulières

<!-- Source EN PDF p.22, block 98 -->

| Nom | Descriptif |
|---|---|
| wpDiffBlkWeiEnable | La valeur de commutation activée par cette fonction est 0 ou 1 0 n'est pas activée 1 Activer |
| wpDiffBlkWeight | 15*15 blocs, le poids de chaque bloc prend la gamme [0-63], entier |

<!-- Source EN PDF p.22, block 99 -->

#### 2.2.12 Politique de la Banque mondiale {#2212-awb-policy}

<!-- Source EN PDF p.22, block 100 -->

##### 2.2.12.1 La politique de partition calcule WBGain {#22121-the-partition-policy-computes-wbgain}

<!-- Source EN PDF p.22, block 101 -->

![Figure source anglaise, PDF p.22, 101](/docs/rockchip-isp30-color-optimization/assets/en-p22-figure1.webp)

* Chiffre source en anglais, PDF p.22, 101.*

<!-- Source EN PDF p.22, block 102 -->

Figure AWB Calcul de la politique de partition WBGain Illustration

<!-- Source EN PDF p.23, block 103 -->

L'espace de nombre de points blancs de luminance ambiante est partitionné de sorte que différents intervalles utilisent différentes méthodes pour calculer le gain de balance blanche. Signification de luminosité ambiante supplémentaire: si la luminosité moyenne de la scène est de 255 (maximum) sous 1x gain d'exposition et 1ms temps d'intégration d'exposition, la luminosité ambiante est de 255000; Une valeur plus élevée indique un environnement plus lumineux.

<!-- Source EN PDF p.23, block 104 -->

###### 2.2.12.1.1 (1) Paramètres d'interposition {#221211-1-interpartition-parameters}

<!-- Source EN PDF p.23, block 105 -->

Le paramètre interpartition correspond à la structure autoExtPara.division dans JSON

<!-- Source EN PDF p.23, block 106 -->

| Nom | Descriptif |
|---|---|
| lumaValThLow | Le seuil de luminosité ambiante sur le graphique LV_THL1 s'étend de 0 à 255000 |
| lumaValThLow2 | Le seuil de luminosité ambiante sur le graphique LV_THL2 plage de valeurs 0-255000 |
| lumaValThHigh | Le seuil de luminosité ambiante sur le graphique LV_THH1 s'étend de 0 à 255000 |
| lumaValThHigh2 | Le seuil de luminosité ambiante sur le graphique LV_THH2 s'étend de 0 à 255000 |
| wpNumTh | Différentes luminosités ambiantes peuvent être configurées avec différents seuils WP_THL et WP_THH sur le graphique, et le seuil réel peut être obtenu par interpolation linéaire de ces configurations |
| wpNumTh.lumaValue | La plage de luminosité ambiante est de 0-255000 |
| wpNumTh.low | Le seuil du nombre de taches blanches sur la figure WP_THL la plage de valeurs 0-100000, et le nombre réel de taches blanches est comparé à WP_THL/100000 *totalPixe, où totalPixel = wight * hauteur /ds_w/ds_h, la largeur et la hauteur d'image sont wight, hauteur, et les multiples d'échantillonnage descendant des directions horizontales et verticales sont ds_w, ds_h |
| wpNumTh.high | Le seuil pour le nombre de taches blanches sur la figure WP_THH la plage de valeurs 0-100000, et le nombre réel de taches blanches et WP_THH /100000 *Comparaison totalPixel |

<!-- Source EN PDF p.23, block 107 -->

###### 2.2.12.1.2 (2) Paramètres liés à la politique {#221212-2policy-wbgain-related-parameters}

<!-- Source EN PDF p.23, block 108 -->

Selon le seuil ci-dessus, l'espace de nombre de points blancs de luminance ambiante est divisé et la méthode de calcul du gain de balance blanche à différents intervalles est la suivante:

<!-- Source EN PDF p.23, block 109 -->

1 La gaine de wbgain dans WPType3 est liée au gain statistique de points blancs (StaGain_i) de différentes sources lumineuses, la gaine de wbgain (DayGain_i) de l'environnement lumineux, et la gaine de wbgain (NightGain) de l'environnement sombre, le poids de StaGain_i est staWeigthSet, et le poids de DayGain_i est 100-staWeigthSet. NightGain est pondéré tempWeigth, qui sera décrit plus en détail plus loin.

<!-- Source EN PDF p.23, block 110 -->

2 WPType2 est la zone de transition, obtenue en mélangeant la marge de manœuvre de WPType3 et WPType1;

<!-- Source EN PDF p.24, block 111 -->

③ wbgain dans WPType1 :

<!-- Source EN PDF p.24, block 112 -->

Si c'est le premier cadre, il peut s'agir d'un NightGain fixe ou DayGain, ou d'un WBGain calculé par un algorithme de couleur simple, qui est déterminé par l'intervalle de luminosité ambiante; Sinon, c'est la marge de poids des cadres précédents.

<!-- Source EN PDF p.24, block 113 -->

correspondant aux paramètres de JSON,

<!-- Source EN PDF p.24, block 114 -->

1 jourGain

<!-- Source EN PDF p.24, block 115 -->

| Nom | Descriptif |
|---|---|
| defaultDayGainLow | La gamme recommandée de WBGAIN en soleil particulièrement lumineux est [0,5-7.9] |
| defaultDayGainHigh | La valeur recommandée pour la WBGAIN est la plage de valeurs de la lumière ordinaire [0,5-7.9] |
| dayGainLvThSet | Représente dayGainLvThSet_THL et dayGainLvThSet_THH, respectivement defaultDayGainLow et defaultDayGainHigh. Différentes sources lumineuses peuvent avoir des valeurs de configuration différentes [0-2550] |
| staWeight | Le poids de la gaine dans WPType3 lors du calcul de StaGain_i. Différents poids correspondent à différents poids StaGain_ à différentes luminosités, correspondant à LvMatrix dans JSON. Le poids de la DayGain_i est 100- staWeigthSet. Différentes sources lumineuses peuvent avoir des configurations différentes. En général, le poids de StaGain est 100 est le meilleur, pour les scènes en bleu ciel rougeâtre extérieur, vous pouvez configurer defaultDayGainLow à d65 comme wbgain standard, defaultDayGainHigh à d50 comme wbgain standard, et réduire et modifier la valeur staWeigth sous la luminosité de la scène pour améliorer la valeur [0-100] |

<!-- Source EN PDF p.24, block 116 -->

Selon la luminosité ambiante, dayGainLvThSet, defaultDayGainLow et defaultDayGainHigh, le DayGain_i de différentes sources lumineuses peut être obtenu par interpolation linéaire. Les poids des sources lumineuses décrites plus tard sont donnés DayGain dans l'intervalle WPType1.

<!-- Source EN PDF p.24, block 117 -->

2 Gain de nuit

<!-- Source EN PDF p.24, block 118 -->

| Nom | Descriptif |
|---|---|
| defaultNightGain | C'est-à-dire le NightGain décrit ci-dessus, la plage de valeurs recommandée pour les valeurs wbgain lorsque la luminosité ambiante est faible [0,5-7.9] |
| defaultNightGainWeight | Le poids de NightGain lors du calcul de wbgain dans WPType3 correspond à différents poids à différentes luminosités, correspondant à lumaValueMatrix dans JSON. La plage de valeurs est 0-100 |

<!-- Source EN PDF p.24, block 119 -->

3 Gain à une seule couleur(singleColorProcess)

<!-- Source EN PDF p.25, block 120 -->

La fonction de réalisation de la balance de couleur blanche simple grande zone sélectionne les couleurs et WBGain de la collection de couleurs configurée et de source de lumière basée sur les informations de scène. Actuellement, les couleurs qui peuvent être reconnues par les paramètres de calibration par défaut sont le rouge, le vert, le bleu, le jaune et le violet. Vous pouvez ajouter ou supprimer le jeu de couleurs à sélectionner (colorBlock) en fonction de l'application réelle, et ajuster le jeu de source lumineuse à sélectionner (lsUsedForEstimation), l'outil ne supporte pas cette fonction, correspondant à autoExtPara.singleColorGain dans JSON

<!-- Source EN PDF p.25, block 121 -->

| Nom | Descriptif |
|---|---|
| activer | La valeur de commutation activée par cette fonction est 0 ou 1 0 n'est pas activée 1 Activer |
| colorBlock | Une collection de couleurs à sélectionner, générée par l'outil |
| colorBlock_len | Le nombre total de couleurs dans la collection colorBlock |
| colorBlock.index | Indice de couleur, marquer le bloc de couleur utilisé pour l'étalonnage, modification n'a aucun effet sur l'effet, la plage de valeur 1-24 L'outil d'étalonnage sélectionne 13, 14, 15, 16, 5, 10 |
| colorBlock.meanC | La valeur moyenne de chromaticité de la couleur dans l'espace LCH |
| colorBlock.meanH | La valeur moyenne tonale de la couleur dans l'espace LCH |
| lsUsedForEstimation | Une collection de lumières à sélectionner, générée par l'outil |
| lsUsedForEstimation_len | Le nombre total de lumières dans la collection lsUsedForEstimation |
| Nom de lsUsedForEstimation. | Nom de la source lumineuse |
| lsUsedForEstimation.RGain | La valeur du gain de balance blanc du canal rouge de cette source lumineuse est supérieure à 0, décimale |
| lsUsedForEstimation.BGain | La valeur du gain de balance blanc du canal bleu de cette source lumineuse est supérieure à 0, décimale |
| alpha | Le poids H de l'espace LCH peut être utilisé avec la valeur par défaut, et la plage de valeurs [0,0-1,0] peut être ajustée sans ajuster la plage de valeurs |

<!-- Source EN PDF p.25, block 122 -->

4 Si les cadres précédents ont un gain de balance blanche, la marge de wbwein pondérée par les cadres précédents est utilisée comme gain de balance blanche de WpType3

<!-- Source EN PDF p.26, block 123 -->

| Nom | Descriptif |
|---|---|
| weightForNightGainCalc_len | Spécifie que les premiers cadres weightForNightGainCalc_len sont utilisés pour pondérer n'importe quelle valeur, entier |
| weightForNightGainCalc | Préciser le poids utilisé pour pondérer les premières montures, la 0ème position correspond au poids de la monture la plus éloignée et la dernière position correspond au poids de la monture la plus récente [0-100] |

<!-- Source EN PDF p.26, block 124 -->

###### 2.2.12.1.3 (3) Calculer les paramètres pertinents du poids de la source lumineuse {#221213-3-calculate-the-relevant-parameters-of-the-light-source-weight}

<!-- Source EN PDF p.26, block 125 -->

Paramètres probabilistes de calcul pour différentes sources lumineuses en WpType3

<!-- Source EN PDF p.26, block 126 -->

![Figure source anglaise, PDF p.26, #126](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure1.webp)

* Chiffre source en anglais, PDF p.26, n° 126.*

```text
Prob_i = probLV_i * probDis_i * probWP_i
```

<!-- Source EN PDF p.26, block 127 -->

![Figure source en anglais, PDF p.26, #127.](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure2.webp)

* Chiffre source en anglais, PDF p.26, #127.*

```text
probDis_i
```

<!-- Source EN PDF p.26, block 128 -->

1 Paramètre de probabilité de distance

<!-- Source EN PDF p.26, block 129 -->

La distance euclidienne (gain_dis) entre la ligne droite segmentée du cadre précédent et la ligne normale de chaque source lumineuse est calculée selon la ligne droite segmentée de la figure ci-dessous.

<!-- Source EN PDF p.26, block 130 -->

![Figure source en anglais, PDF p.26, n° 130](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure3.webp)

* Chiffre source en anglais, PDF p.26, n° 130.*

<!-- Source EN PDF p.26, block 131 -->

Correspond à la structure de autoExtPara.probCalcDis dans JSON

<!-- Source EN PDF p.26, block 132 -->

| Nom | Descriptif |
|---|---|
| proDis_THL | Le seuil de distance disTHL sur le graphique prend la plage de valeurs [0-4] |
| proDis_THH | Le seuil de distance disTHH sur le graphique prend la plage [0-4] |

<!-- Source EN PDF p.26, block 133 -->

![Figure source en anglais, PDF p.26, #33](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure4.webp)

* Chiffre source en anglais, PDF p.26, n° 133.*

```text
probLV_i
```

<!-- Source EN PDF p.26, block 134 -->

2 Paramètres de probabilité de luminosité de la scène

<!-- Source EN PDF p.26, block 135 -->

La probabilité du type extérieur de source lumineuse est la poupe, calculée à partir de la courbe de luminance-pouce de la figure 4-14

<!-- Source EN PDF p.26, block 136 -->

Les sources lumineuses de type intérieur ont une probabilité de pin = 1-pouce

<!-- Source EN PDF p.26, block 137 -->

Sources lumineuses qui ne peuvent pas être strictement distinguées, telles que PD50 = max(pouce, broche)

<!-- Source EN PDF p.27, block 138 -->

![Figure source en anglais, PDF p.27, #138](/docs/rockchip-isp30-color-optimization/assets/en-p27-figure1.webp)

* Chiffre source en anglais, PDF p.27, n° 138.*

<!-- Source EN PDF p.27, block 139 -->

Les paramètres de la JSON correspondante sont les suivants:

<!-- Source EN PDF p.27, block 140 -->

| Nom | Descriptif |
|---|---|
| autoExtPara.probCalcLv.outdoorLumaValThLow | Le seuil de luminosité ambiante sur la figure outdoorTHL prend la plage de valeurs 0-255000 |
| autoExtPara.probCalcLv.outdoorLumaValThHigh | Le seuil de luminosité ambiante sur la figure outdoorTHH prend la plage de valeurs 0-255000 |
| autoPara.lightSources.doorType | Que la source lumineuse soit intérieure ou extérieure, différentes sources lumineuses ont des configurations différentes1 signifie intérieure2 signifie entre intérieur et extérieur3 signifie extérieure |

<!-- Source EN PDF p.27, block 141 -->

![Figure source en anglais, PDF p.27, #141](/docs/rockchip-isp30-color-optimization/assets/en-p27-figure2.webp)

* Chiffre source en anglais, PDF p.27, #141.*

```text
probWP_i
```

<!-- Source EN PDF p.27, block 142 -->

3 Scène Numéro de point blanc paramètre de probabilité

<!-- Source EN PDF p.27, block 143 -->

Correspond à la structure de autoExtPara.probCalcWp dans JSON

<!-- Source EN PDF p.27, block 144 -->

| Nom | Descriptif |
|---|---|
| wpNumPercTh | Lorsque le nombre de points blancs d'une source lumineuse est inférieur à wpNumPercThtotalPixel, et que la proportion du nombre de points blancs par rapport au nombre de points blancs de toutes les sources lumineuses est inférieure à wpNumPercTh2, la probabilité de voir le nombre de points blancs de la source lumineuse est de 0, où totalPixel = hauteur maximale /ds_w/ds_h, la largeur et la hauteur de l'image sont wight, hauteur, et les multiples d'échantillonnage descendant des directions horizontale et verticale sont ds_w, ds_h , respectivelyThe plage de valeurs est de 0-1 |
| wpNumPercTh2 | Ditto |

<!-- Source EN PDF p.28, block 145 -->

#### 2.2.13 WBGain réglage de couleur d'adaptation {#2213-wbgain-color-adaptation-adjustment}

<!-- Source EN PDF p.28, block 146 -->

Il n'est pas recommandé pour le moment, correspondant à la structure de autoExtPara.chrAdpttAdj dans JSON

<!-- Source EN PDF p.28, block 147 -->

| Nom | Descriptif |
|---|---|
| activer | L'image corrigée de la balance blanche est aussi cohérente que possible avec l'apparence de couleur perçue par l'œil humain, avec une valeur permise de 0 ou 1, ce qui signifie qu'elle n'est pas activée et activée |
| laCalcFactor | Un facteur qui contrôle l'adaptation des couleurs à différentes luminosités, avec une valeur par défaut de 40. |
| targetGain | En utilisant wbgain pour caractériser la source lumineuse, ajuster l'apparence de la couleur sera ajusté à la plage de valeur 0-4 sous la source lumineuse, et la valeur par défaut est d50 gain de balance blanche |

<!-- Source EN PDF p.28, block 148 -->

#### 2.2.14 Limite de la plage de gaz WB {#2214-wbgain-range-limit}

<!-- Source EN PDF p.28, block 149 -->

![Figure source anglaise, PDF p.28, #149.](/docs/rockchip-isp30-color-optimization/assets/en-p28-figure1.webp)

* Chiffre source en anglais, PDF p.28, #149.*

<!-- Source EN PDF p.28, block 150 -->

Limiter le gain d'équilibre blanc à la zone délimitée par la ligne rouge indiquée dans la figure ci-dessus, où l'abscisse est la température relative de la couleur et l'ordonnée est l'indice de rendu des couleurs, qui sont les propriétés de la source lumineuse. Correspond à la structure de autoExtPara.wbGainClip dans JSON

<!-- Source EN PDF p.29, block 151 -->

| Nom | Descriptif |
|---|---|
| activer | La limite de température de couleur est 0 ou 1, ce qui signifie que la valeur n'est pas activée et activée |
| cct | Les limites supérieures et inférieures des coordonnées du CCT du point correspondant à la zone de fermeture sur la figure utilisent la même valeur de coordonnées d'échantillonnage du CCT [1000-10000] |
| cri_bound_up | La limite inférieure de la courbe correspondante est un point de la courbe correspondante, c'est-à-dire cri0>=-cri_bound_up, sinon la valeur est -1 à 1 |
| cri_bound_low | La composante de la zone correspondante du point cri de la limite supérieure du graphique est de -1 à 1 pour une valeur de cri0<=cri_bound_low |
| cct_len/cri_bound_up_len/cri_bound_low_len | cct_len, cri_bound_up_len, cri_bound_low_len correspondent aux longueurs de cct, cri_bound_up, cri_bound_low, respectivement, et ces trois valeurs doivent être égales |

<!-- Source EN PDF p.29, block 152 -->

En outre, la température de couleur minimale de la source lumineuse extérieure peut être limitée, ce qui correspond à la structure de autoExtPara.wbGainDaylightClip dans JSON

<!-- Source EN PDF p.29, block 153 -->

| Nom | Descriptif |
|---|---|
| activer | La limite de température minimale de couleur extérieure permet une valeur de 0 ou 1, ce qui signifie qu'elle n'est pas activée et activée |
| outdoor_cct_min | La température minimale de couleur extérieure n'est pas limitée |

<!-- Source EN PDF p.29, block 154 -->

Si wbGainClip.eanble = 1, la scène est (cct0, cri0), si cct0 dépasse la limite de gauche (droite), la sortie cct0 sera forcée de définir la valeur de la limite de gauche (droite); Si cri0`<-cri_bound_up, the output is cri0=-cri_bound_up; If cri0 >`cri_bound_low, la sortie est cri0=cri_bound_low;

<!-- Source EN PDF p.29, block 155 -->

Si wbGainDaylightClip.enable= 1 et que la scène est une scène extérieure, si cct0 >outdoor_cct_min, sortie cct0=outdoor_cct_min.

<!-- Source EN PDF p.29, block 156 -->

#### 2.2.15 Réglage de la teinte de la toile WBGain {#2215-wbgain-hue-adjustment}

<!-- Source EN PDF p.29, block 157 -->

Correspond à la structure de autoExtPara.wbGainAdjust dans JSON

<!-- Source EN PDF p.30, block 158 -->

| Nom | Descriptif |
|---|---|
| activer | La valeur de réglage de ton est 0 ou 1, ce qui signifie qu'elle n'est pas activée et activée |
| lutAll | Différentes luminosité ambiantes peuvent être configurées avec différents compteurs de température de couleur de sortie |
| lutAll_len | Spécifiez le nombre de tableaux de température de couleur |
| lutAll.lumaValue | La luminosité ambiante varie de 0 à 255000 |
| lutAll.ct_grid_num | Il n'y a pas de limite au nombre de points d'échantillonnage pour la température de couleur du tableau de température de couleur d'entrée |
| lutAll.ct_in_range | La plage de température de couleur dans la table de température de couleur d'entrée n'est pas limitée à: |
| lutAll.cri_grid_num | Il n'y a pas de limite au nombre de points d'échantillonnage pour l'indice de rendu des couleurs du tableau de température de la couleur d'entrée |
| lutAll.cri_in_range | La gamme de l'indice de rendu des couleurs de la table de température de couleur d'entrée n'est pas limitée à: |
| lutAll.ct_out | Comme le montre la figure de l'interface d'outil ci-dessous, la valeur ct de chaque point est de gauche à droite (la tonalité est de froid à chaud), c'est-à-dire que la plage de valeurs de CT de petite à grande est de 0-255000 |
| lutAll.cri_out | Comme le montre le diagramme d'interface de l'outil ci-dessous, le CRI de chaque point est de bas en haut (la teinte est de violet à vert), c'est-à-dire que le CRI de négatif à positif n'est pas limité à |
| lutAll.ct_in_range_len/ lutAll.cri_in_range_len/lutAll.cri_out_len/lutAll.cri_out | Représente le nombre de points dans le maillage 2D dans le diagramme d'interface d'outil suivant, qui est égal et lutAll.ct_grid_num*lutAll.cri_grid_num |

<!-- Source EN PDF p.30, block 159 -->

La version JSON actuelle de l'outil ne supporte pas la fonction de réglage.

<!-- Source EN PDF p.30, block 160 -->

Lorsque la température de couleur n'est pas réglée ct_out, la grille 2D correspondant à la cri_out est indiquée ci-dessous, et les zones rectangulaires spécifiées par les ct_in_range et cri_in_range sont échantillonnées aux intervalles ct_grid_num et cri_grid_num dans les directions horizontale et verticale, respectivement, et les points d'échantillonnage correspondent aux points de la figure suivante. ct_out stocke les coordonnées ct de tous les points, cri_out stocke les coordonnées de tous les points.

<!-- Source EN PDF p.31, block 161 -->

![Figure source anglaise, PDF p.31, #161](/docs/rockchip-isp30-color-optimization/assets/en-p31-figure1.webp)

* Chiffre source en anglais, PDF p.31, #161.*

<!-- Source EN PDF p.31, block 162 -->

Pour les ajustements au style de couleur global:

<!-- Source EN PDF p.31, block 163 -->

(1) Si vous voulez réchauffer le ton de couleur avec une température de couleur de 2000k, sélectionnez le tableau de réglage du mode CT Line Only comme indiqué ci-dessous, déplacez la souris près de n'importe quel point de cct=2000, cliquez et faites glisser vers la droite. Après application, l'entrée est de 2000k-2391k, et tous seront ajustés à 2391k.

<!-- Source EN PDF p.31, block 164 -->

![Figure source anglaise, PDF p.31, #164](/docs/rockchip-isp30-color-optimization/assets/en-p31-figure2.webp)

* Chiffre source en anglais, PDF p.31, n° 164.*

<!-- Source EN PDF p.31, block 165 -->

(2) Si vous voulez refroidir toutes les tonalités de couleur, sélectionnez le tableau de réglage du mode ligne CT comme indiqué ci-dessous, déplacez la souris sur l'un des points de différents CCT, cliquez et faites glisser à gauche jusqu'à ce que toutes les tonalités de couleur soient déplacées à gauche.

<!-- Source EN PDF p.32, block 166 -->

![Figure source en anglais, PDF p.32, #166](/docs/rockchip-isp30-color-optimization/assets/en-p32-figure1.webp)

* Chiffre source en anglais, PDF p.32, n°166.*

<!-- Source EN PDF p.32, block 167 -->

(3) Si vous voulez faire tourner toutes les tons CRI de 0.5 à violet, sélectionnez le mode CRILine UNIQUEMENT pour ajuster la table comme indiqué ci-dessous, déplacez la souris près de n'importe quel point de CRI=0.5, cliquez et faites glisser vers le bas. Si vous la faites glisser vers le haut, vous obtenez une teinte verdâtre.

<!-- Source EN PDF p.32, block 168 -->

![Figure source en anglais, PDF p.32, #168.](/docs/rockchip-isp30-color-optimization/assets/en-p32-figure2.webp)

* Chiffre source en anglais, PDF p.32, n°168.*

<!-- Source EN PDF p.32, block 169 -->

L'effet de réglage tonal est le suivant (le milieu est l'image originale, avec des tons vert, violet, bleu et rouge sur le haut, le bas, gauche et droite respectivement)

<!-- Source EN PDF p.33, block 170 -->

![Figure source anglaise, PDF p.33, #170](/docs/rockchip-isp30-color-optimization/assets/en-p33-figure1.webp)

* Chiffre source en anglais, PDF p.33, n° 170.*

<!-- Source EN PDF p.33, block 171 -->

En outre, la table 2D peut facilement ajuster la wbgain local sans affecter d'autres scènes, à ce moment-là, vous pouvez choisir le mode libre pour ajuster dans n'importe quelle direction, et déplacer les coordonnées des quatre sommets du rectangle où il est situé pour ajuster la wbgain de sortie.

<!-- Source EN PDF p.33, block 172 -->

#### 2.2.16 Dépassement de wbGain {#2216-wbgain-offset}

<!-- Source EN PDF p.33, block 173 -->

Correspond à la structure de autoExtPara.wbGainOffset dans JSON

<!-- Source EN PDF p.33, block 174 -->

| Nom | Descriptif |
|---|---|
| activer | Le commutateur d'activation prend une valeur de 0 ou 1, ce qui signifie qu'aucune activation et aucune activation |
| décaissé | La plage de décalage du canal R GR GB B correspondant est déterminée par l'ajout de wbgain et de offset, c'est-à-dire que la plage de wbgain et offset est [0,4] ( ISP21) après l'ajout, et la plage de wbgain et offset est dans la plage de [0,8] (autre) |

<!-- Source EN PDF p.33, block 175 -->

#### 2.2.17 Configuration du capteur rémosaïque {#2217-remosaic-sensor-configuration}

<!-- Source EN PDF p.33, block 176 -->

Lorsque d'autres formes de capteur brut sont converties en bayer brut par interpolation, il est nécessaire de multiplier l'effet wbgain d'abord, et puis il n'y a pas de calcul inverse wbgain, afin de s'adapter à la configuration utilisée par l'algorithme awb courant, correspondant à la structure de autoExtPara.remosaicCfg dans JSON

<!-- Source EN PDF p.34, block 177 -->

| Nom | Descriptif |
|---|---|
| activer | Le commutateur d'activation prend une valeur de 0 ou 1, ce qui signifie que le capteur qui n'est pas activé et la disposition de la baie est activée n'a pas besoin d'être activé |
| sensorWbGain | La valeur de wbgain multipliée par interpolation, correspondant à la plage de valeurs du canal R GR GB B, voir la documentation du capteur |
| applyInvWbGainEnable | Indique si changer de wbgain inverse avant les statistiques brutes de awb, c'est-à-dire diviser par sensorWbGain valeur 0 ou 1, respectivement, signifie non activé, activer |

<!-- Source EN PDF p.34, block 178 -->

#### 2.2.18 Lissage des gaz d'échappement {#2218-wbgain-smoothing}

<!-- Source EN PDF p.34, block 179 -->

Il est utilisé pour calculer le poids du gain de balance blanche du cadre précédent (wbGainDampFactor), et réaliser le lissage du changement de la marge de wbgain en pondérant le cadre précédent et le cadre actuel wbgain. Si vous voulez ajuster la stabilité de la marge de wbgain, augmentez dFMin, dFMax, mais la vitesse de convergence sera plus lente; Si vous voulez accélérer la vitesse de convergence réduire dFMin, dFMax, mais alors wbgain peut sauter.

<!-- Source EN PDF p.34, block 180 -->

La logique de calcul wbGainDampFactor est la suivante : wbGainDampFactor est stable en dFMax lorsque la luminosité ambiante change de petite taille, et wbGainDampFactor approche de la direction dFMin lorsque la luminosité ambiante change brusquement, c'est-à-dire que le poids du cadre actuel augmente, de sorte que wbgain se tient au courant des changements dans l'environnement autant que possible et accélère le processus de convergence. Le code spécifique est le suivant:

<!-- Source EN PDF p.34, block 181 -->

```text
if (varianceLuma > LvVarTh) {
*wbGainDampFactor -= dFStep;
}
else {
*wbGainDampFactor += dFStep;
}
if (*wbGainDampFactor < dFMin) {
*wbGainDampFactor = dFMin;
}
else if (*wbGainDampFactor > dFMax) {
*wbGainDampFactor = dFMax;
}
```

<!-- Source EN PDF p.34, block 193 -->

Correspond à la structure de autoExtPara.dampFactor dans JSON

<!-- Source EN PDF p.35, block 194 -->

| Nom | Descriptif |
|---|---|
| dFStep | La taille de l'étape du changement wbGainDampFactor varie de 0-1 |
| dFMin | La valeur minimale de wbGainDampFactor est de la gamme 0-1 |
| dFMax | La valeur maximale de wbGainDampFactor varie de 0-1 |
| Taille de l'IRV | Enregistrer plusieurs cadres de luminosité ambiante dans la gamme 0-255 |
| LvVarTh | Il est utilisé pour déterminer si wbGainDampFactor veut modifier le seuil de variance de luminance ambiante dans la plage de 0-255000 |

<!-- Source EN PDF p.35, block 195 -->

#### 2.2.19 Autres {#2219-other}

<!-- Source EN PDF p.35, block 196 -->

##### 2.2.19.1 Tolérances {#22191-tolerance}

<!-- Source EN PDF p.35, block 197 -->

Utilisé pour contrôler la mise à jour de wbgain, différents seuils (toleranceValue) peuvent être configurés sous une luminosité ambiante différente (lumaValue). Lorsque la moyenne de la différence de gain de solde blanc (tous les canaux) calculée par la politique AWB sur plusieurs cadres est inférieure à ce seuil, wbgain utilise la valeur de l'image précédente, où le nombre de cadres est configuré par le weightForNightGainCalc_len. Correspond à la structure de autoExtPara.tolerance dans JSON

<!-- Source EN PDF p.35, block 198 -->

| Nom | Descriptif |
|---|---|
| lumaValue | luminosité ambiante, plage de valeurs [0-2550], se référer à la lumaValueMatrix plus tard pour configurer |
| toleranceValue | Seuil, plage de valeurs [0-1] |
| lumaValue_len/toleranceValue_len | Egal, le nombre de configurations correspondantes a une plage de valeurs illimitée |

<!-- Source EN PDF p.35, block 199 -->

##### 2.2.19.2 runInterval {#22192-runinterval}

<!-- Source EN PDF p.35, block 200 -->

Il est utilisé pour contrôler l'équilibre blanc automatique à chaque petit nombre de cadres, et différentes durées d'encadrement (intervalValue) peuvent être configurées sous une luminosité ambiante différente (lumaValue). Correspond à la structure de autoExtPara.runInterval dans JSON

<!-- Source EN PDF p.36, block 201 -->

| Nom | Descriptif |
|---|---|
| lumaValue | luminosité ambiante, plage de valeurs [0-2550], se référer à la lumaValueMatrix plus tard pour configurer |
| intervalValue | Nombre de cadres, plage de valeurs [0-255] |
| lumaValue_len/intervalValue_len | Egal, le nombre de configurations correspondantes a une plage de valeurs illimitée |

<!-- Source EN PDF p.36, block 202 -->

##### 2.2.19.3 lumaValueMatrix {#22193-lumavaluematrix}

<!-- Source EN PDF p.36, block 203 -->

Correspond au tableau de autoExtPara.lumaValueMatrix dans JSON

<!-- Source EN PDF p.36, block 204 -->

| Nom | Descriptif |
|---|---|
| lumaValueMatrix | La luminosité ambiante est divisée en 15 niveaux, et la valeur de luminosité ambiante initiale de chaque niveau varie de 0 à 300000 |

<!-- Source EN PDF p.36, block 205 -->

##### 2.2.19.4 Arrêt de convergence sur l'équilibre des blancs {#22194-white-balance-convergence-judgment}

<!-- Source EN PDF p.36, block 206 -->

Correspond à la structure de autoExtPara.convergé dans JSON

<!-- Source EN PDF p.36, block 207 -->

| Nom | Descriptif |
|---|---|
| varThforUnDamp | Seuil de convergence de la balance blanche; La convergence de la balance blanche est considérée lorsque la moyenne de la différence de gain de solde blanc (tous les canaux) calculée par la politique AWB à l'intérieur de quelques cadres est inférieure au seuil varThforUnDamp, et la différence moyenne de gain de solde blanc lissé (tous les canaux) à l'intérieur de plusieurs cadres est inférieure à varThforDamp. Le numéro de cadre est spécifié par la configuration weightForNightGainCalc_len dans la plage de 0,0-1; la valeur recommandée est 0,06 |
| varThforDamp | La signification et la portée des paramètres sont les mêmes que la valeur recommandée 0.03 |

<!-- Source EN PDF p.36, block 208 -->

##### 2.2.19.5 Paramètres de sélection des points blancs dans la boîte, la grande boîte et la boîte de fixation {#22195-selection-parameters-for-white-dots-in-the-box-large-box-and-attachment-box}

<!-- Source EN PDF p.36, block 209 -->

Correspond au nœud autoExtPara.xyRegionStableSelection de JSON

<!-- Source EN PDF p.37, block 210 -->

| Nom | Descriptif |
|---|---|
| activer | Boîte moyenne, grand cadre, boîte à points blanc supplémentaire sélectionner l'interrupteur de fonction avec un résultat stable |
| xyTypeListSize | xyRegionSize et LvVarTh sont utilisés pour stabiliser les résultats des cadres marquis, xyTypeListSize avec plus de votes comme résultat final, et LvIIRsize (voir WBGain Lissage) La variance de la luminosité ambiante dans le cadre est inférieure à varianceLumaTh, le résultat de la marque n'est pas mis à jour, c'est-à-dire quelle boîte est utilisée dans le cadre précédent, et cette boîte est toujours utilisée dans le cadre suivant. La plage de valeurs est de 0 à 1000; |
| varianceLumaTh | Voir la description dans la ligne ci-dessus; La plage de valeurs est de 0 à 1000; |
| wpNumTh | Configurer les configurations qui varient avec la luminosité ambiante, à partir de laquelle les seuils sont interpolés linéairement |
| wpNumTh.lumaValue | luminosité ambiante; La plage de valeurs est de 0-255000 |
| wpNumTh.forBigType | Le nombre de points blancs et de forBigType/100000*totalPixel sont comparés à la plage de valeurs 0-100000 |
| wpNumTh.forExtraType | Le nombre réel de points blancs et de forExtraType/100000*totalPixel sont comparés à la plage de valeurs 0-100000 |

<!-- Source EN PDF p.37, block 211 -->

xyRegionSize = 0 ou varianceLumaTh= 0 applique le résultat de marque correspondant aux informations actuelles du cadre à chaque cadre.

<!-- Source EN PDF p.37, block 212 -->

```text
if(number of white dots in the middle frame> forBigType/100000*totalPixel){
Then the white point for calculating wbgain comes from the middle box
}else{
The white point for calculating wbgain comes from the large box
if(The number of white dots in the large box<=forExtraType/100000*totalPixel && The total number of white dots in the accessory white dot box > 0){
The white point for calculating wbgain comes from the additional white point box}
}
```

<!-- Source EN PDF p.37, block 219 -->

Concentré:

<!-- Source EN PDF p.37, block 220 -->

(1) Lorsque le point blanc du calcul de wbgain provient de la case de point blanc supplémentaire, le paramètre de la section « Calcul de stratégie de partition WBGain » est invalide

<!-- Source EN PDF p.38, block 221 -->

### 2.3 Étalonnage {#23-calibration}

<!-- Source EN PDF p.38, block 222 -->

#### 2.3.1 Fondements de l ' étalonnage AWB {#231-awb-calibration-fundamentals}

<!-- Source EN PDF p.38, block 223 -->

Il étalonne principalement les conditions de point blanc de Raw en XY, UV, YUV, paramètres simples d'algorithme de couleur et gain d'équilibre blanc sous sources lumineuses standard

<!-- Source EN PDF p.38, block 224 -->

#### 2.3.2 Prescriptions relatives au diagramme brut d ' étalonnage AWB {#232-awb-calibration-raw-diagram-requirements}

<!-- Source EN PDF p.38, block 225 -->

Lors de la collecte d'images RAW, vous devez préparer l'environnement suivant:

<!-- Source EN PDF p.38, block 226 -->

1 Équipement: carte couleur 24 rite X, boîte à lumière

<!-- Source EN PDF p.38, block 227 -->

2 Réglez les paramètres d'exposition de sorte que la valeur maximale du bloc blanc le plus lumineux de la carte de couleur soit [150-240], le meilleur dans cette gamme

<!-- Source EN PDF p.38, block 229 -->

3 La carte couleur occupe plus de 1/9 de l'image

<!-- Source EN PDF p.38, block 230 -->

Tirez sur la carte couleur x-rite 24 sous la source de lumière A, FCF, D50, D65, D75, HZ, TL84 à tour de rôle, et le schéma de la démosaïque est le suivant:

<!-- Source EN PDF p.38, block 231 -->

![Figure source anglaise, PDF p.38, #231](/docs/rockchip-isp30-color-optimization/assets/en-p38-figure1.webp)

* Chiffre source en anglais, PDF p.38, 231.*

<!-- Source EN PDF p.38, block 232 -->

#### 2.3.3 Description de l'interface de l'outil d'étalonnage AWB {#233-description-of-the-interface-of-the-awb-calibration-tool}

<!-- Source EN PDF p.38, block 233 -->

(1) Schéma principal de l'interface de la BAW

<!-- Source EN PDF p.39, block 234 -->

![Figure source anglaise, PDF p.39, #234](/docs/rockchip-isp30-color-optimization/assets/en-p39-figure1.webp)

* Chiffre source en anglais, PDF p.39, #234.*

<!-- Source EN PDF p.39, block 235 -->

(2) Lors de l'étalonnage, la limite des points blancs des domaines UV et XY et la valeur TH du domaine YUV sont principalement ajustées

<!-- Source EN PDF p.39, block 236 -->

![Figure source en anglais, PDF p.39, #236](/assets/localized/figures/en/014c46032e77018a6696.webp)

* Chiffre source en anglais, PDF p.39, #236.*

<!-- Source EN PDF p.40, block 237 -->

![Figure source en anglais, PDF p.40, #237](/docs/rockchip-isp30-color-optimization/assets/en-p40-figure1.webp)

* Chiffre source anglais, PDF p.40, #237.*

<!-- Source EN PDF p.40, block 238 -->

Instructions de fonctionnement pour régler l'intervalle de points blancs dans les domaines UV et XY a) Faites glisser les coins de l'état de point blanc avec la souris dans le système de coordonnées pour ajuster la position et l'intervalle de points blancs b) Dans le système de coordonnées, vous pouvez faire glisser l'intervalle de points blancs entiers en faisant glisser la souris sur une zone vide c) Utilisez la roue de défilement pour zoomer et déverrouiller

<!-- Source EN PDF p.40, block 239 -->

(3) Le panneau de la gamme Exclude WPC peut être utilisé pour ajouter des intervalles de points blancs non blancs et des intervalles supplémentaires de points blancs légers.

<!-- Source EN PDF p.40, block 240 -->

(4) Cliquer sur le bouton "AWB Simulaton" sur "AWB Main Interface" va apparaître l'interface suivante. AWB Simulaton est utilisé pour détecter des taches blanches sur les parcelles brutes et compter le gain et le nombre de points blancs

<!-- Source EN PDF p.40, block 241 -->

![Figure source anglaise, PDF p.40, #241](/docs/rockchip-isp30-color-optimization/assets/en-p40-figure2.webp)

* Chiffre source en anglais, PDF p.40, n° 241.*

<!-- Source EN PDF p.41, block 242 -->

1 ChargeImage Après l'importation de l'image brute, comme indiqué ci-dessous, les informations point blanc seront imprimées. Le point blanc de différentes sources lumineuses est affiché en différentes couleurs. Le nombre de points blancs dans les grandes et moyennes boîtes RGain et BGain sont affichés dans le nombre WP détecté, RGain, BGain trois boîtes de texte

<!-- Source EN PDF p.41, block 243 -->

![Figure source en anglais, PDF p.41, #243](/docs/rockchip-isp30-color-optimization/assets/en-p41-figure1.webp)

* Chiffre source en anglais, PDF p.41, n° 243.*

<!-- Source EN PDF p.41, block 244 -->

2 Cliquez n'importe où dans l'image (voir ci-dessous à la flèche noire), qui sera cartographiée à l'interface conditionnelle du point blanc du domaine UV et à l'interface de l'état du domaine XY (petits carrés noirs), ce qui est pratique pour voir si le point se situe dans l'intervalle du point blanc; En même temps, le R G B U V X Y RGain BGain (zone de cadre rouge) du point est affiché, et vous et th après chaque source de lumière sont cartographiés dans le domaine yuv et la distance de déviation du point blanc standard (correspondant aux trois colonnes de la zone de boîte verte)

<!-- Source EN PDF p.41, block 245 -->

![Figure source en anglais, PDF p.41, #245](/docs/rockchip-isp30-color-optimization/assets/en-p41-figure2.webp)

* Chiffre source en anglais, PDF p.41, #245.*

<!-- Source EN PDF p.42, block 246 -->

![Figure source en anglais, PDF p.42, #246](/docs/rockchip-isp30-color-optimization/assets/en-p42-figure1.webp)

* Chiffre source en anglais, PDF p.42, 246.*

<!-- Source EN PDF p.42, block 247 -->

#### 2.3.4 Étapes d ' étalonnage de l ' AWB {#234-awb-calibration-steps}

<!-- Source EN PDF p.42, block 248 -->

(1) L'étalonnage des BLC et des LSC doit être terminé pendant l'étalonnage AWB

<!-- Source EN PDF p.42, block 249 -->

(2) Cliquez sur Charger des fichiers bruts pour importer la carte brute sous A, FCF, D50, D65, D75, HZ, TL84 (il est recommandé de calibrer l'image brute de ces sept sources lumineuses)

<!-- Source EN PDF p.42, block 250 -->

(3) Cliquez sur Trouver un graphique pour identifier la carte couleur

<!-- Source EN PDF p.42, block 251 -->

![Figure source anglaise, PDF p.42, #251](/docs/rockchip-isp30-color-optimization/assets/en-p42-figure2.webp)

* Chiffre source en anglais, PDF p.42, n°251.*

<!-- Source EN PDF p.42, block 252 -->

1 Cliquez sur le bloc 1, le bloc 6, le bloc 19, puis le bloc 20

<!-- Source EN PDF p.42, block 253 -->

2 Cliquez sur FindChart pour identifier les patchs de cartes couleur pour toutes les lumières, comme indiqué ci-dessous (montrant le résultat de la détection de points blancs de la dernière source lumineuse)

<!-- Source EN PDF p.43, block 254 -->

![Figure source en anglais, PDF p.43, #254](/docs/rockchip-isp30-color-optimization/assets/en-p43-figure1.webp)

* Chiffre source en anglais, PDF p.43, n°254.*

<!-- Source EN PDF p.43, block 255 -->

3 Sélectionnez d'autres sources lumineuses dans le menu déroulant pour confirmer la justesse de la reconnaissance des blocs de couleurs, et trouvez que seul le dernier morceau de TL84 est un peu à droite, à ce moment-là, vous n'avez qu'à le détecter séparément, et sélectionnez Trouver un graphique par un en mode solide Répétez l'étape 12 jusqu'à ce que le patch de carte couleur de TL84 soit correctement identifié, comme indiqué ci-dessous

<!-- Source EN PDF p.43, block 256 -->

![Figure source anglaise, PDF p.43, n°256](/docs/rockchip-isp30-color-optimization/assets/en-p43-figure2.webp)

* Chiffre source en anglais, PDF p.43, n° 256.*

<!-- Source EN PDF p.43, block 257 -->

4 Cliquez sur Enregistrer pour compléter l'identification

<!-- Source EN PDF p.43, block 258 -->

(4) Cliquez sur Étalonnage pour obtenir l'état initial du point blanc et d'autres paramètres suivants

<!-- Source EN PDF p.44, block 259 -->

![Figure source en anglais, PDF p.44, #259](/docs/rockchip-isp30-color-optimization/assets/en-p44-figure1.webp)

* Chiffre source en anglais, PDF p.44, n°259.*

<!-- Source EN PDF p.44, block 260 -->

![Figure source anglaise, PDF p.44, #260](/docs/rockchip-isp30-color-optimization/assets/en-p44-figure2.webp)

* Chiffre source en anglais, PDF p.44, n°260.*

| Lumière | U0 | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|---|
| A | 50 | 54 | 70 | 78 | 110 | 142 |
| CWF | 50 | 54 | 70 | 78 | 110 | 142 |
| D50 | 50 | 54 | 70 | 78 | 110 | 142 |
| D65 | 50 | 54 | 70 | 78 | 110 | 142 |
| D75 | 50 | 54 | 70 | 78 | 110 | 142 |
| HZ | 50 | 54 | 70 | 78 | 110 | 142 |
| TL84 | 50 | 54 | 70 | 78 | 110 | 142 |

| Lumière | C'est vrai | 1ère année | Thème 2 | Th3 | Quatrième | Th5 |
|---|---|---|---|---|---|---|
| A | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| CWF | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| D50 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| D65 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| D75 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| HZ | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| TL84 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |

<!-- Source EN PDF p.44, block 261 -->

(5) Cliquez sur AWB Simulaton pour importer les parcelles brutes sous A, FCF, D50, D65, D75, HZ, TL84 pour voir la précision de la détection des points blancs

<!-- Source EN PDF p.44, block 262 -->

(6) Modifier la boîte du domaine UV ou XY ou le TH de YUV pour rendre la détection de point blanc de la carte couleur sous chaque source lumineuse plus précise

<!-- Source EN PDF p.45, block 263 -->

(7) Cliquez sur Enregistrer

<!-- Source EN PDF p.45, block 264 -->

(8) Répéter (5) ~ (7) jusqu'à ce que la détection du point blanc de chaque source lumineuse soit raisonnable.

<!-- Source EN PDF p.45, block 265 -->

(9) Précautions:

<!-- Source EN PDF p.45, block 266 -->

1 Régler la limite de façon que le point blanc soit à l'intérieur de la boîte et que le point non blanc soit à l'extérieur de la boîte (généralement, il ne peut pas être fait)

<!-- Source EN PDF p.45, block 267 -->

2 L'intervalle entre les deux cadres de la source lumineuse sur toutes les trajectoires du corps noir est continu dans la direction x (trois types de lignes représentent des boîtes de trois tailles, et il n'y a pas de petites boîtes dans la version actuelle).

<!-- Source EN PDF p.45, block 268 -->

Démonstration d'erreur (les intervalles des grandes boîtes sont contigus, mais il y a un espace entre les boîtes centrales, comme le montrent les flèches ci-dessous):

<!-- Source EN PDF p.45, block 269 -->

![Figure source anglaise, PDF p.45, #269](/docs/rockchip-isp30-color-optimization/assets/en-p45-figure1.webp)

* Chiffre source en anglais, PDF p.45, n°269.*

<!-- Source EN PDF p.45, block 270 -->

Démonstration correcte :

<!-- Source EN PDF p.45, block 271 -->

![Figure source en anglais, PDF p.45, #271](/docs/rockchip-isp30-color-optimization/assets/en-p45-figure2.webp)

* Chiffre source en anglais, PDF p.45, #271.*

<!-- Source EN PDF p.45, block 272 -->

3 sources lumineuses A et hz peuvent être plus compactes dans la direction Y du domaine XY, et le domaine d50 d65XY peut être détendu dans la direction Y

<!-- Source EN PDF p.45, block 273 -->

4 Les intervalles de cadre moyen et grand, entourés par des sources lumineuses ayant des températures de couleur similaires, sont continus dans la direction y (CFF et TL84)

<!-- Source EN PDF p.45, block 274 -->

5 Toutes les sources lumineuses ne sont pas déconnectées dans l'intervalle fermé par le domaine UV

<!-- Source EN PDF p.45, block 275 -->

6 Différentes limites de source lumineuse peuvent se chevaucher, mais ne se chevauchent pas dans l'espace XY et UV en même temps

<!-- Source EN PDF p.45, block 276 -->

7 Diviser l'espace UV en fonction de l'espace XY pour exclure les taches non blanches

<!-- Source EN PDF p.45, block 277 -->

Si le 7ème bloc de la source lumineuse D75 circulaire tombe dans la gamme hz, il sera reconnu comme un point blanc

<!-- Source EN PDF p.46, block 278 -->

![Figure source anglaise, PDF p.46, #278](/docs/rockchip-isp30-color-optimization/assets/en-p46-figure1.webp)

* Chiffre source en anglais, PDF p.46, #278.*

<!-- Source EN PDF p.46, block 279 -->

Après réajustement, le 7ème bloc B de la source lumineuse D75 n'est pas dans la même source lumineuse sur l'espace xy et uv et ne sera pas reconnu comme un point blanc

<!-- Source EN PDF p.46, block 280 -->

![Figure source anglaise, PDF p.46, #280](/docs/rockchip-isp30-color-optimization/assets/en-p46-figure2.webp)

* Chiffre source en anglais, PDF p.46, #280.*

<!-- Source EN PDF p.46, block 281 -->

8 Lorsque le point non blanc tombe dans l'intervalle de points blancs de XY et UV, vous pouvez également exclure en réduisant la TH du domaine YUV, ou en augmentant l'intervalle de points non blancs.

<!-- Source EN PDF p.46, block 282 -->

9 Lorsque le point blanc tombe dans l'intervalle de points blancs de XY et UV, mais n'est pas encore un point blanc, il peut être parce qu'il est exclu au-delà de la plage de luminosité, ou tombe dans la plage de points non blancs, ou parce qu'il est inférieur à TH et ne tombe pas dans l'intervalle de points blancs du domaine YUV

<!-- Source EN PDF p.46, block 283 -->

#### 2.3.5 Vérification des paramètres d ' étalonnage de l ' AWB {#235-verification-of-awb-calibration-parameters}

<!-- Source EN PDF p.46, block 284 -->

Le diagramme étalonné est introduit à son tour et la détection des points blancs est effectuée, en donnant la priorité à un faible taux de détection manqué et en réduisant de façon appropriée le taux d'interprétation erronée.

<!-- Source EN PDF p.46, block 285 -->

État final du point blanc:

<!-- Source EN PDF p.47, block 286 -->

![Figure source anglaise, PDF p.47, #286](/docs/rockchip-isp30-color-optimization/assets/en-p47-figure1.webp)

* Chiffre source en anglais, PDF p.47, #286.*

<!-- Source EN PDF p.47, block 287 -->

Les résultats des essais sur les points blancs sont les suivants:

<!-- Source EN PDF p.47, block 288 -->

Une lumière

<!-- Source EN PDF p.47, block 289 -->

![Figure source en anglais, PDF p.47, #289](/docs/rockchip-isp30-color-optimization/assets/en-p47-figure2.webp)

* Chiffre source anglais, PDF p.47, #289.*

<!-- Source EN PDF p.47, block 290 -->

CWF:

<!-- Source EN PDF p.48, block 291 -->

![Figure source anglaise, PDF p.48, #291](/docs/rockchip-isp30-color-optimization/assets/en-p48-figure1.webp)

* Chiffre source en anglais, PDF p.48, 291.*

<!-- Source EN PDF p.48, block 292 -->

D50

<!-- Source EN PDF p.48, block 293 -->

![Figure source en anglais, PDF p.48, #293](/docs/rockchip-isp30-color-optimization/assets/en-p48-figure2.webp)

* Chiffre source en anglais, PDF p.48, #293.*

<!-- Source EN PDF p.48, block 294 -->

D65

<!-- Source EN PDF p.49, block 295 -->

![Figure source anglaise, PDF p.49, #295](/docs/rockchip-isp30-color-optimization/assets/en-p49-figure1.webp)

* Chiffre source en anglais, PDF p.49, #295.*

<!-- Source EN PDF p.49, block 296 -->

D75

<!-- Source EN PDF p.49, block 297 -->

![Figure source en anglais, PDF p.49, #297](/docs/rockchip-isp30-color-optimization/assets/en-p49-figure2.webp)

* Chiffre source en anglais, PDF p.49, #297.*

<!-- Source EN PDF p.49, block 298 -->

HZ

<!-- Source EN PDF p.50, block 299 -->

![Figure source en anglais, PDF p.50, #299](/docs/rockchip-isp30-color-optimization/assets/en-p50-figure1.webp)

* Chiffre source en anglais, PDF p.50, #299.*

<!-- Source EN PDF p.50, block 300 -->

TL84

<!-- Source EN PDF p.50, block 301 -->

![Figure source anglaise, PDF p.50, #301](/docs/rockchip-isp30-color-optimization/assets/en-p50-figure2.webp)

* Chiffre source en anglais, PDF p.50, #301.*

<!-- Source EN PDF p.50, block 302 -->

### 2.4 Ciblage de la FAQ {#24-faq-targeting}

<!-- Source EN PDF p.50, block 303 -->

Pour résoudre le problème de l'anomalie de l'équilibre blanc, il est généralement nécessaire de capturer le log et de capturer le brut pour analyser la cause, et de le résoudre en modifiant l'état du point blanc ou en modifiant les paramètres de politique.

<!-- Source EN PDF p.50, block 304 -->

##### 2.4.0.1 Capturer les journaux et analyser {#2401-capture-logs-and-analyze}

<!-- Source EN PDF p.50, block 305 -->

Le log awb utilisé pour debug est export persist_camera_engine_log=0x2ff4

<!-- Source EN PDF p.51, block 306 -->

###### 2.4.0.1.1 Interprétation de la formule A {#24011-interpretation-of-a}

<!-- Source EN PDF p.51, block 307 -->

##### 2.4.0.2 Interprétation du journal AWB (prendre le port série ou le journal adb imprimé comme exemple) {#2402-awb-log-interpretation-take-serial-port-or-adb-printed-log-as-an-example}

<!-- Source EN PDF p.51, block 308 -->

###### 2.4.0.2.1 (1) Journal des commandes et des modes {#24021-1-control-and-mode-log}

<!-- Source EN PDF p.51, block 309 -->

![Figure source en anglais, PDF p.51, #309](/docs/rockchip-isp30-color-optimization/assets/en-p51-figure1.webp)

* Chiffre source en anglais, PDF p.51, #309.*

Transcription du texte lisible de la capture d'écran; le recadrage source n'est pas reconstruit:

```text
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:1979: AwbInitV201: (enter)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2040: AwbInitV201: (exit)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2070: AwbPrepareV201: (enter)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2148: hdr_working_mode(0), remosaic_cfg.enable (0)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2149: AwbPrepareV201: (exit)
[AWB]:XCAM INFO (1782) rk_aiq_awb_itf.cpp:102: ---------------------------------------------frame_id (-1)---------------------------------------------
[AWB]:XCAM DEBUG rk_aiq_awb_algo_v201.cpp:2469: AwbReconfigV201: byPass: 0  mode( 0-manual 1-auto):1
[AWB]:XCAM INFO (1782) rk_aiq_awb_itf.cpp:250: processing awb_gain_algo (1.905082,1.000000,1.000000,1.978512)
[AWB]:XCAM INFO (1782) rk_aiq_awb_itf.cpp:102: ---------------------------------------------frame_id (0)---------------------------------------------
```

<!-- Source EN PDF p.51, block 310 -->

Un hdr_working_mode de 0 indique qu'il est actuellement en mode normal, sinon il est en mode HDR

<!-- Source EN PDF p.51, block 311 -->

Un byPass de 0 indique que la correction de la balance blanche est activée, et une valeur de 1 indique que la correction de la balance blanche n'est pas activée.

<!-- Source EN PDF p.51, block 312 -->

Un mode 0 indique que le mode de balance blanche manuelle est actif, et une valeur de 1 indique que le mode de balance blanche automatique actuel est le mode de balance blanche actuel

<!-- Source EN PDF p.51, block 313 -->

frame_id est l'identifiant du cadre

<!-- Source EN PDF p.51, block 314 -->

traitement awb_gain_algo La gigogne pour la sortie finale de ce module

<!-- Source EN PDF p.51, block 315 -->

###### 2.4.0.2.2 (2)Le niveau de log awb de l'exportation persist_camera_engine_log=0x2ff2 peut être utilisé pour la localisation générale des problèmes {#24022-2the-awb-log-level-of-export-persist_camera_engine_log0x2ff2-can-be-used-for-general-problem-localization}

<!-- Source EN PDF p.51, block 317 -->

![Figure source anglaise, PDF p.51, #317](/docs/rockchip-isp30-color-optimization/assets/en-p51-figure2.webp)

* Chiffre source en anglais, PDF p.51, #317.*

Transcription du texte lisible de la capture d'écran; le recadrage source n'est pas reconstruit:

```text
2: ---------------------------------------------frame_id (1)---------------------------------------------
68: ***1th calculate wbgain***
52: AwbGainClip, Input CCT : 5800.018555, CRI : -0.124677
09: AwbGainClip, Output CCT : 5800.018555, CRI : -0.124677
09: AwbGainAdjust2, Input CCT : 5800.018555, CRI : -0.124677
50: AwbGainAdjust2, Output CCT : 5800.018066, CRI : -0.124677
3:
7: wbgain_s5(after damping)(rggb):(2.146030,1.000000,1.000000,2.072558), awbConverged(0) ,LVValue(6054), WPType(3),df(0.75), frameChoose(0)
0: WPNo(normal,big):(203,208),valid wp number in standard light(187), valid wp number in extra light(0),
2: select white point range type (0-normal xy range,1-big xy range, 3-extra light) : 0, runInterval(0),tolerance(0.000000)
41:
0: processing awb_gain_algo (2.146030,1.000000,1.000000,2.072558)
```

<!-- Source EN PDF p.51, block 318 -->

AwbGainClip L'entrée et la sortie sont des entrées et sorties limitées de gamme wbgain, respectivement, CCT et CRI;

<!-- Source EN PDF p.51, block 319 -->

AwbGainAdjust2Input et sortie CCT et CRI pour les entrées et sorties ajustées en fonction du ton, respectivement.

<!-- Source EN PDF p.51, block 320 -->

wbgain_s5 est égal à la gaine lissée, qui est généralement égale à la transformation awb_gain_algo; awbConverged de 0 ou 1 est AWB non convergent et convergé, respectivement;

<!-- Source EN PDF p.51, block 321 -->

LVValue est la luminosité ambiante;

<!-- Source EN PDF p.51, block 322 -->

WPType correspond à l'intervalle dans la partition de politique;

<!-- Source EN PDF p.51, block 323 -->

df est le coefficient de lissage actuel wbGainDampFactor

<!-- Source EN PDF p.51, block 324 -->

frameChoose est 0 1 2 respectivement indique que les cadres courts, moyens et longs sont utilisés comme entrées pour les statistiques matérielles AWB;

<!-- Source EN PDF p.51, block 325 -->

WPNo est le nombre de points blancs dans les boîtes moyennes et grandes

<!-- Source EN PDF p.51, block 326 -->

VAILD WP Number in Standard Light est le nombre de points blancs effectifs pour toutes les sources lumineuses.

<!-- Source EN PDF p.51, block 327 -->

Sélectionner White Point Range Type 0 1 indique que les statistiques actuelles des points blancs sont basées sur des cases moyennes et grandes, respectivement

<!-- Source EN PDF p.51, block 328 -->

runInterval est le nombre d'images à exécuter

<!-- Source EN PDF p.51, block 329 -->

Lorsque la variation de la variance avec la tolérance à wbgain est inférieure à cette valeur, wbgain ne sera pas mis à jour

<!-- Source EN PDF p.52, block 330 -->

###### 2.4.0.2.3 (3)Le niveau de log AWB est l'exportation persist_camera_engine_log=0x2ff3, qui peut être utilisé pour les conditions de taches blanches et le positionnement des problèmes de stratégie {#24023-3the-awb-log-level-is-export-persist_camera_engine_log0x2ff3-which-can-be-used-for-white-spot-conditions-and-strategy-problem-positioning}

<!-- Source EN PDF p.52, block 332 -->

![Figure source anglaise, PDF p.52, #332](/docs/rockchip-isp30-color-optimization/assets/en-p52-figure1.webp)

* Chiffre source en anglais, PDF p.52, #332.*

Transcription du texte lisible de la capture d'écran; le recadrage source n'est pas reconstruit:

```text
tf.cpp:102: ---------------------------------------------frame_id (91)---------------------------------------------
om1.cpp:868: ***91th calculate wbgain***
om2.cpp:352: AwbGainClip, Input CCT : 6534.665527, CRI : -0.122040
p:389: AwbGainClip wb gain clip, because current cri(-0.122040)< upper bound cri(-0.120000)
p:407: AwbGainClip, wbgain_s3 (rggb) (2.319863,1.000000,1.000000,1.746177)
om2.cpp:409: AwbGainClip, Output CCT : 6534.665527, CRI : -0.120000
om2.cpp:609: AwbGainAdjust2, Input CCT : 6534.665527, CRI : -0.120000
p:649: AwbGainAdjust2, wbgain_s4(2.319863,1.000000,1.000000,1.746177)
om2.cpp:650: AwbGainAdjust2, Output CCT : 6534.664551, CRI : -0.120000
p:847: Global CCT:6524.882812,CCRI:-0.119850,valid:1
p:860: ill:D65 prob: 0.923094, CCT:6514.593750, CCRI:-0.121243, valid:1
p:860: ill:D75 prob: 0.076906, CCT:6775.584961, CCRI:-0.131615, valid:1
p:860: ill:A prob: 0.000000, CCT:0.000000, CCRI:0.000000, valid:0
p:860: ill:CWF prob: 0.000000, CCT:4577.164551, CCRI:-0.118429, valid:1
201.cpp:43:
201.cpp:47: wbgain_s5(after damping)(rggb):(2.317371,1.000000,1.000000,1.750428), awbConverged(1) ,LVValue(1498), WPType(3),df(0.90), frameChoose(0)
201.cpp:50: WPNo(normal,big):(12374,12429),valid wp number in standard light(12282), valid wp number in extra light(0),
201.cpp:52: select white point range type (0-normal xy range,1-big xy range, 3-extra light) : 0, runInterval(0),tolerance(0.000000)
p:63: temporalDefaultGain for wbGainType3 (rggb):(1.327034,1.000000,1.000000,3.314321), weight (0.000000)
p:65: wbGainType1 (rggb):(0.000000,0.000000,0.000000,0.000000)
p:67: wbGainType3(rggb):(2.321654,1.000000,1.000000,1.747155)
p:70: wbgain_s1 (mix wbGainType1 and wbGainType3 ) :(2.321654,1.000000,1.000000,1.747155) is updated (1), weight of wbGainType3
p:108: A:
p:112:      stategy_result.gain (rggb):(0.000000,0.000000,0.000000,0.000000)
p:114:      prob_total(0.000000),prob_dis(0.056154),prob_LV(0.142857),prob_WPNO(0.000000)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(0.000000,0.000000) WPNo(0)
p:132:      type1: gain (rg,bg):(0.000000,0.000000) WPNo(0)
p:108: CWF:
p:112:      stategy_result.gain (rggb):(1.846224,1.000000,1.000000,2.610467)
p:114:      prob_total(0.000000),prob_dis(0.148655),prob_LV(0.142857),prob_WPNO(0.000000)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(1.846224,2.610467) WPNo(18)
p:132:      type1: gain (rg,bg):(1.860870,2.614064) WPNo(20)
p:108: D50:
p:112:      stategy_result.gain (rggb):(2.087728,1.000000,1.000000,2.081820)
p:114:      prob_total(0.000000),prob_dis(0.207562),prob_LV(0.142857),prob_WPNO(0.000000)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(2.087728,2.081820) WPNo(74)
p:132:      type1: gain (rg,bg):(2.092266,2.077117) WPNo(78)
p:108: D65:
p:112:      stategy_result.gain (rggb):(2.316112,1.000000,1.000000,1.755642)
p:114:      prob_total(0.923094),prob_dis(0.216764),prob_LV(0.142857),prob_WPNO(0.923058)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(2.316112,1.755642) WPNo(11337)
p:132:      type1: gain (rg,bg):(2.316112,1.755642) WPNo(11337)
p:108: D75:
p:112:      stategy_result.gain (rggb):(2.388181,1.000000,1.000000,1.645277)
p:114:      prob_total(0.076906),prob_dis(0.216654),prob_LV(0.142857),prob_WPNO(0.076942)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(2.388181,1.645277) WPNo(945)
p:132:      type1: gain (rg,bg):(2.389237,1.646780) WPNo(994)
p:108: Hz:
```

<!-- Source EN PDF p.52, block 333 -->

De type stat0: gain au traitement final awb_gain_algo les étapes suivantes:

<!-- Source EN PDF p.52, block 334 -->

type0: gain ==> stategy_result.gain ==> wbGainType1+wbGainType3 ==> wbgain_s1 ==> wbgain_s3 (après AwbGainClip) ==> wbgain_s4 (AwbGainAdjust, après ajustement de la tonalité) ==> wbgain_s5 (damp, après lissage) ==> traitement awb_gain_algo

<!-- Source EN PDF p.52, block 335 -->

①

<!-- Source EN PDF p.52, block 336 -->

![Figure source en anglais, PDF p.52, #336](/docs/rockchip-isp30-color-optimization/assets/en-p52-figure2.webp)

* Chiffre source en anglais, PDF p.52, #336.*

Transcription du texte lisible de la capture d'écran; le recadrage source n'est pas reconstruit:

```text
: Global
: CCT:4342.158203,CCRI:0.072367

: ill:A prob: 0.372926
: CCT:3058.074463,CCRI:0.034103

: ill:D50 prob: 0.369272
: CCT:5710.621582,CCRI:0.096392

: ill:TL84 prob: 0.233994
: CCT:4246.391602,CCRI:0.107421

: ill:CWF prob: 0.014538
: CCT:4403.761719,CCRI:-0.060823
```

<!-- Source EN PDF p.52, block 337 -->

Cette information est utilisée pour caractériser la température de couleur de la scène, seulement des informations auxiliaires, Global est la température de couleur complète, mal liste la probabilité et la température de couleur des premières sources de lumière impliquées dans le calcul WBGain

<!-- Source EN PDF p.52, block 338 -->

2 temporalDefaultGain pour wbGainType3 et leur poids, respectivement, temporalDefaultGain et leur poids dans wbGainType3

<!-- Source EN PDF p.52, block 339 -->

3 wbGainTepType1 est la WBGain calculée par WpType1

<!-- Source EN PDF p.53, block 340 -->

4 wbGainType3 est la WBGain calculée par WpType3, et wbWeightType3 est le poids (le poids de WpType1 est de 1-wbWeightType3)

<!-- Source EN PDF p.53, block 341 -->

5 wbgain_s1 et le poids sont respectivement wbGainTepType1 et wbGainType3 et wbGainType3

<!-- Source EN PDF p.53, block 342 -->

6 stategy_result.gain est WBGain sous chaque source lumineuse

<!-- Source EN PDF p.53, block 343 -->

7 prob_total (0.372926), prob_dis (0.151197), prob_LV (0.142857), prob_WPNO (0.383987) marquent respectivement la probabilité totale, la probabilité de distance, la probabilité de luminosité et la probabilité de nombre de points blancs de chaque source lumineuse

<!-- Source EN PDF p.53, block 344 -->

8 gain spatial (rggb) :(1.745900, 1.000000, 1.000000, 1.824126, respectivement), gain statistique (1.000000) représente la dayGain (politique WBGain) de chaque source lumineuse, chaque source lumineuse basée sur la probabilité de sortie WBGain de points blancs statistiques, alors la probabilité de stratégie WBGain est 1 - gain statistique Weigth

<!-- Source EN PDF p.53, block 345 -->

9 type0: gain (rg,bg):(1.287584,2.843158) WPNo(7707) est le gain de solde blanc et le nombre de points blancs comptés dans la case centrale

<!-- Source EN PDF p.53, block 346 -->

10 type1: gain (rg,bg):(1.291619.2.862351) WPNo(8557) est le gain de solde blanc et le nombre de points blancs comptés par la grande boîte

<!-- Source EN PDF p.53, block 347 -->

#### 2.4.1 Localiser le problème dans le journal {#241-locate-the-problem-from-the-log}

<!-- Source EN PDF p.53, block 348 -->

1 Si la valeur WPNo est petite et qu'il y a des points blancs dans la scène, vous devez réajuster l'état du point blanc

<!-- Source EN PDF p.53, block 349 -->

2 Voir si les statistiques gagnent en poids de chaque source lumineuse est 1 et si elle est affectée par le gain de politique

<!-- Source EN PDF p.53, block 350 -->

3 Vérifiez si le poids de wbWeightType3 est de 1:

<!-- Source EN PDF p.53, block 351 -->

Si la scène a moins de points blancs, mais que wbGainType3 peut être plus cohérent avec la température de couleur réelle, vous devez ajuster les WP_THL et WP_THH diviser la scène actuelle en WpType3

<!-- Source EN PDF p.53, block 352 -->

Dans d'autres cas, veuillez vous référer aux deux points précédents pour expliquer l'ajustement.

<!-- Source EN PDF p.53, block 353 -->

#### 2.4.2 Capturer la MAT et simuler {#242-grab-raw-and-simulate}

<!-- Source EN PDF p.53, block 354 -->

Lorsque vous devez réajuster l'état du point blanc, ou si le Log ne pose aucun problème, vous devez saisir la carte brute pour la simulation de détection de point blanc, et voir les statistiques du point blanc sous chaque source de lumière.

<!-- Source EN PDF p.53, block 355 -->

##### 2.4.2.1 (1) Exemple 1 {#2421-1-example-1}

<!-- Source EN PDF p.53, block 356 -->

Sur la droite se trouve la scène en question, et sur la gauche est l'effet du graphique de correction de la condition de point blanc

<!-- Source EN PDF p.54, block 357 -->

![Figure source en anglais, PDF p.54, #357](/docs/rockchip-isp30-color-optimization/assets/en-p54-figure1.webp)

* Chiffre source en anglais, PDF p.54, #357.*

<!-- Source EN PDF p.54, block 358 -->

Procédure:

<!-- Source EN PDF p.54, block 359 -->

1 Capture Figure 1

<!-- Source EN PDF p.54, block 360 -->

2 Ouvrez l'outil RKISPCalibration et importez le fichier json

<!-- Source EN PDF p.54, block 361 -->

3 Pour se référer à la distribution des blocs blancs et des blocs non blancs de la carte couleur sous la source lumineuse standard précédente, vous devez recharger les fichiers bruts pour importer toutes les figures utilisées dans le calibrage, cliquez sur FindChart pour compléter la reconnaissance de la carte couleur, ne cliquez pas sur Calibrer, cliquez sur Dessiner WPC à partir de IQ Param pour importer des conditions de points blancs, et afficher la distribution de patch couleur de la carte couleur.

<!-- Source EN PDF p.54, block 362 -->

![Figure source anglaise, PDF p.54, #362](/docs/rockchip-isp30-color-optimization/assets/en-p54-figure2.webp)

* Chiffre source en anglais, PDF p.54, #362.*

<!-- Source EN PDF p.54, block 363 -->

4 Cliquez sur Charger l'image sur l'interface de simulation AWB pour importer la figure 1 brute et les résultats de détection d'image et de point blanc seront mis à jour sur l'interface en même temps, comme indiqué ci-dessous

<!-- Source EN PDF p.55, block 364 -->

![Figure source anglaise, PDF p.55, #364](/docs/rockchip-isp30-color-optimization/assets/en-p55-figure1.webp)

* Chiffre source en anglais, PDF p.55, #364.*

<!-- Source EN PDF p.55, block 365 -->

On peut voir qu'il y a très peu de taches blanches identifiées, et le graphique est en effet sombre. Comme indiqué ci-dessous, des zones grises circulaires semblables devraient être détectées en tant que taches blanches

<!-- Source EN PDF p.55, block 366 -->

![Figure source anglaise, PDF p.55, #366](/docs/rockchip-isp30-color-optimization/assets/en-p55-figure2.webp)

* Chiffre source en anglais, PDF p.55, #366.*

<!-- Source EN PDF p.55, block 367 -->

5 Cliquez sur la zone grise de l'image,

<!-- Source EN PDF p.55, block 368 -->

Vérifier si les points mapisés sont dans l'intervalle de points blancs de XY et UV, sinon, vous devez ajuster l'état de point blanc afin qu'il tombe dans l'intervalle;

<!-- Source EN PDF p.55, block 369 -->

L'interface AWB Simulaton affichera également les valeurs de R G B et Y du point, qui doivent être comparées avec la limitRange définie dans JSON pour voir si elle est hors de portée, si c'est le cas, vous pouvez détendre correctement la plage limite. Comme les points particulièrement sombres et particulièrement lumineux sont affectés par le bruit ou la saturation d'un canal, leur Rgain Bgain s'écartera de celui réel, donc cette plage doit être échangée;

<!-- Source EN PDF p.55, block 370 -->

Si elle est dans la gamme limitRange et qu'elle est dans la plage de points blancs de XY et UV, mais qu'elle n'est pas reconnue comme un point blanc, vous devez confirmer la TH de YUV, et le ème du point sera également affiché sur l'interface AWB Simulaton plus tard, se référer à cette valeur sur l'interface pour ajuster la TH de YUV;

<!-- Source EN PDF p.56, block 371 -->

6Après ajustement, cliquez sur Enregistrer sur l'interface AWB, puis sur Exécuter la Simlation sur l'interface AWB Simulation pour re-simuler.

<!-- Source EN PDF p.56, block 372 -->

Après avoir modifié la gamme de points blancs de XY et UV, la détection de points blancs est la suivante, ce qui résout le problème de l'équilibre blanc anormal

<!-- Source EN PDF p.56, block 373 -->

![Figure source anglaise, PDF p.56, #373](/docs/rockchip-isp30-color-optimization/assets/en-p56-figure1.webp)

* Chiffre source en anglais, PDF p.56, #373.*

<!-- Source EN PDF p.56, block 374 -->

##### 2.4.2.2 (2) Exemple 2 (Mise à niveau de l'interface de l'outil de simulation) {#2422-2-example-2-simulation-tool-interface-upgrade}

<!-- Source EN PDF p.56, block 375 -->

###### 2.4.2.2.1 a. Obtenir RAW en ligne (pas encore pris en charge) {#24221-a-get-raw-online-not-supported-yet}

<!-- Source EN PDF p.56, block 376 -->

Une fois l'outil et le tableau connectés, vous pouvez cliquer sur « Get online Image » pour obtenir des images en ligne et mettre automatiquement à jour les résultats de simulation à l'interface, en simplifiant le processus de débogage par rapport à l'exemple 1, et se référer à 456 de l'exemple 1 pour d'autres étapes de débogage

<!-- Source EN PDF p.57, block 377 -->

![Figure source anglaise, PDF p.57, #377](/docs/rockchip-isp30-color-optimization/assets/en-p57-figure1.webp)

* Chiffre source en anglais, PDF p.57, #377.*

<!-- Source EN PDF p.57, block 378 -->

Note : La carte en ligne obtenue sera stockée dans le répertoire racine de l'outil avec le suffixe .dat2 (par exemple awbinput_rgb_w2880_h1616_ds1_fr1453492.dat2). Chargez l'image sur cette interface prend également en charge l'importation de fichiers dans ce format.

<!-- Source EN PDF p.57, block 379 -->

###### 2.4.2.2.2 b. Supporter la visualisation des points blancs dans le cadre médian, des points blancs dans la grande boîte, des points dans la boîte supplémentaire et des points dans la boîte exclue {#24222-b-support-viewing-white-points-in-the-middle-frame-white-points-in-the-large-box-points-in-the-additional-box-and-points-in-the-excluded-box}

<!-- Source EN PDF p.57, block 381 -->

Correspondant à ces boutons sur l'interface, vous pouvez voir le point blanc dans le cadre central, le point blanc dans la grande boîte, le point dans la boîte supplémentaire, et le point dans la boîte exclue! [image-2020201154517001] (Rockchip_color_optimization_guide_isp2x_pngimage-20230201154517001.png)

<!-- Source EN PDF p.57, block 382 -->

###### 2.4.2.2.3 c. Calculer le total de WBGAIN {#24223-c-calculate-the-total-wbgain}

<!-- Source EN PDF p.57, block 383 -->

[image-2020201155238824] (Rockchip_color_optimization_guide_isp2x_pngimage-20230201155238824.png)

<!-- Source EN PDF p.57, block 384 -->

La valeur finale de WBGAIN est calculée en fonction de la pondération du point blanc de chaque source lumineuse, qui est différente de l'algorithme actuel parce qu'il y a d'autres parties stratégiques de l'algorithme réel. Comme le montre la figure ci-dessus, le nombre de points blancs dans le cadre moyen est 38125, et la valeur de wbgain est (1.549, 1.665), et les points blancs dans le grand cadre est 38742, et la valeur de wbgain est (1.548, 1.666).

<!-- Source EN PDF p.57, block 385 -->

Vous pouvez modifier la partie rouge pour modifier le poids, le numéro WP est modifié, le problème de droite sera automatiquement mis à jour et les données correspondantes dans la ligne Statistiques seront également mises à jour.

<!-- Source EN PDF p.57, block 386 -->

###### 2.4.2.2.4 d. Simulation hors ligne de l'effet BLC-LSC-WB-CCM-GAMMA {#24224-d-offline-simulation-of-blc-lsc-wb-ccm-gamma-effect}

<!-- Source EN PDF p.57, block 387 -->

Cette fonction peut être utilisée pour aider à visualiser les effets des différentes rencontres de travail pour guider le débogage AWB, et peut être utilisée pour voir les effets de l'application de différentes sources lumineuses de LSC pour guider le débogage LSC, et peut être utilisée pour vérifier s'il y a des anomalies dans l'image RAW, etc.

<!-- Source EN PDF p.58, block 388 -->

![Figure source en anglais, PDF p.58, #388](/docs/rockchip-isp30-color-optimization/assets/en-p58-figure1.webp)

* Chiffre source en anglais, PDF p.58, #388.*

<!-- Source EN PDF p.58, block 389 -->

Cliquez sur le bouton Exécuter Simulator2 pour obtenir l'effet de blc-lsc-wb-ccm-gamma. Les données de BLC LSC CCM Gamma pour l'application proviennent de JSON et sont imprimées dans la fenêtre de journal de l'interface d'étalonnage.

<!-- Source EN PDF p.59, block 390 -->

![Figure source anglaise, PDF p.59, #390](/docs/rockchip-isp30-color-optimization/assets/en-p59-figure1.webp)

* Chiffre source en anglais, PDF p.59, #390.*

Transcription du texte lisible de la capture d'écran; le recadrage source n'est pas reconstruit:

```text
Width: 2560
Height: 1440
Bits: 10 bit
Bayer: BGGR
->Info: Load JsonIQ normal: day
->INFO: load
sc4336_OT01_40IRC_F16.json
successfully.
->INFO(AWB): init uv/xy wpc ok.
->INFO(AWB): use D65 CCM parameter.
->INFO(AWB): ccmMatrix:1.3683,-0.3732
,0.0049
->INFO(LSC): Raw Image loaded
successfully.
->Info: Load JsonIQ normal: day
->INFO: load
sc4336_OT01_40IRC_F16.json
successfully.
->INFO(AWB): init uv/xy wpc ok.
->INFO(AWB): use TL84 CCM parameter.
->INFO(AWB): ccmMatrix:1.2447,-0.2877
,0.0429
->INFO(AWB): Raw Image loaded
successfully.
->INFO(AWB): Load
rkisp_sc4336_D75_2560_1440_10bpp_1.80x
_0.0400s_normal_normL_single_104803899
.raw successfully
->INFO(AWB): BlcValue(12bit)= 254 ,254
,254 ,254
->INFO(AWB): D75 use D50 LSC
parameter.
->INFO(AWB): R:2246 ,1970 ,1760 ,1607
->INFO(AWB): Gr:2211 ,1901 ,1702 ,1578
->INFO(AWB): Gb:2264 ,1942 ,1757 ,1626
->INFO(AWB): B:2197 ,1979 ,1747 ,1625
->INFO(AWB): D75 use A CCM parameter.
->INFO(AWB): ccmMatrix:1.2380,-0.7220
,0.4840
```

<!-- Source EN PDF p.59, block 391 -->

La wbgain appliquée vient de la wbgain dans la boîte du milieu, vous pouvez directement modifier la wbgain, puis cliquez sur Exécuter Simulator2 pour mettre à jour les résultats de simulation.

<!-- Source EN PDF p.59, block 392 -->

##### 2.4.2.3 (3) Exemple 3 (plan d'accord YUV TH) {#2423-3-example-3-yuv-th-tuning-schematic}

<!-- Source EN PDF p.59, block 393 -->

Dans cet exemple, pour vérifier si la détection de taches blanches est causée par une configuration inadéquate de yuv , effectuez les étapes suivantes:

<!-- Source EN PDF p.59, block 394 -->

a. Déterminer quelle est la source lumineuse actuelle, déterminée par l'intervalle entre le domaine XY et le domaine UV au point

<!-- Source EN PDF p.59, block 395 -->

b. À partir de l'interface du simulateur AWB, vérifiez si la distance de la ligne correspondante de la source lumineuse est supérieure à TH et, dans l'affirmative:

<!-- Source EN PDF p.60, block 396 -->

Vérifier quelles colonnes de la ligne de la source lumineuse correspondent à l'U de l'état YUV, et augmenter la valeur de la colonne correspondante

<!-- Source EN PDF p.60, block 397 -->

L'opération spécifique est la suivante:

<!-- Source EN PDF p.60, block 398 -->

Comme le montre la figure ci-dessous, les 22 blocs de la carte couleur ne sont pas entièrement reconnus comme des points blancs, et l'analyse est causée par la distance > ème (0,3125>0,1875) sous la source lumineuse D65 à ce moment.

<!-- Source EN PDF p.60, block 399 -->

![Figure source anglaise, PDF p.60, #399](/docs/rockchip-isp30-color-optimization/assets/en-p60-figure1.webp)

* Chiffre source anglais, PDF p.60, #399.*

<!-- Source EN PDF p.60, block 400 -->

Et comme le point est tracé à u 60 sous la source lumineuse D65, située entre u1(54) et u2(70), les seuils correspondants des points blancs peuvent être ajustés comme suit, et la direction de modification peut être vue à partir des résultats de détection des points blancs.

<!-- Source EN PDF p.60, block 401 -->

![Figure source en anglais, PDF p.60, #401](/docs/rockchip-isp30-color-optimization/assets/en-p60-figure2.webp)

* Chiffre source en anglais, PDF p.60, #401.*

<!-- Source EN PDF p.60, block 402 -->

Concentré:

<!-- Source EN PDF p.60, block 403 -->

Lorsque l'on utilise le yuv th pour enlever les points non blancs, les étapes de fonctionnement sont semblables à celles ci-dessus, sauf que le seuil est réduit à ce moment, mais s'assurer que la reconnaissance du point blanc n'est pas affectée.

<!-- Source EN PDF p.60, block 404 -->

#### 2.4.3 Exemples de questions particulières {#243-examples-of-special-issues}

<!-- Source EN PDF p.60, block 405 -->

(1) Réglez l'équilibre blanc en mode lumière naturelle dans l'application webcam, ce qui entraîne un défaut d'allumage automatique de l'équilibre blanc.

<!-- Source EN PDF p.60, block 406 -->

En visualisant le journal, on trouve que le mode courant=1 est le mode manuel

<!-- Source EN PDF p.60, block 407 -->

![Figure source anglaise, PDF p.60, #407](/docs/rockchip-isp30-color-optimization/assets/en-p60-figure3.webp)

* Chiffre source anglais, PDF p.60, #407.*

Transcription du texte lisible de la capture d'écran; le recadrage source n'est pas reconstruit:

```text
[09:51:39.57935][AWB]:XCAM DEBUG rk_aiq_awb_algo_v200.cpp:2795: AwbReConfigV200: byPass: 0  mode:1
```

<!-- Source EN PDF p.60, block 408 -->

Changer le mode de balance blanche résout ce problème

<!-- Source EN PDF p.61, block 409 -->

(2) Au cours de l'étalonnage, il a été constaté que la distribution des taches blanches sous la lumière HZ A n'était pas concentrée.

<!-- Source EN PDF p.61, block 410 -->

![Figure source anglaise, PDF p.61, #410](/docs/rockchip-isp30-color-optimization/assets/en-p61-figure1.webp)

* Chiffre source en anglais, PDF p.61, #410.*

<!-- Source EN PDF p.61, block 411 -->

L'effet réel est le suivant, la balance blanche n'est pas faite correctement

<!-- Source EN PDF p.61, block 412 -->

![Figure source en anglais, PDF p.61, #412](/docs/rockchip-isp30-color-optimization/assets/en-p61-figure2.webp)

* Chiffre source en anglais, PDF p.61, #412.*

<!-- Source EN PDF p.61, block 413 -->

Le test ultérieur a révélé que la bande proche infrarouge n'était pas coupée parce que le filtre infrarouge n'était pas qualifié et qu'il a été résolu en remplaçant le filtre infrarouge.

<!-- Source EN PDF p.61, block 414 -->

(3) On estime que la source lumineuse du module CC oscille en allers et retours, ce qui fait osciller la couleur.

<!-- Source EN PDF p.61, block 415 -->

![Figure source en anglais, PDF p.61, #415](/docs/rockchip-isp30-color-optimization/assets/en-p61-figure3.webp)

* Chiffre source en anglais, PDF p.61, #415.*

Transcription du texte lisible de la capture d'écran; le recadrage source n'est pas reconstruit:

```text
Find result - 143 hits
Line 5698: [00:02:57.712232][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5699: [00:02:57.712232][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5809: [00:02:57.811349][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5810: [00:02:57.811349][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5920: [00:02:58.561261][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 5921: [00:02:58.561261][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 6031: [00:02:58.155059][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 6032: [00:02:58.155059][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 6142: [00:02:58.366345][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6143: [00:02:58.366345][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6253: [00:02:58.465620][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6254: [00:02:58.465620][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6364: [00:02:58.577856][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6365: [00:02:58.577856][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6475: [00:02:58.776105][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.275650,0.975244, estimation illuminant is D65(3)
Line 6476: [00:02:58.776105][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.275650,0.975244, estimation illuminant is D65(3)
Line 6586: [00:02:58.987769][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6587: [00:02:58.987769][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6697: [00:02:59.85831][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6698: [00:02:59.85831][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6808: [00:02:59.296966][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 6809: [00:02:59.296966][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 6919: [00:02:59.409406][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 6920: [00:02:59.409406][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 7030: [00:02:59.522048][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 7031: [00:02:59.522048][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 7141: [00:02:59.719781][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.285019,0.966382, estimation illuminant is D65(3)
Line 7142: [00:02:59.719781][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.285019,0.966382, estimation illuminant is D65(3)
Line 7252: [00:02:59.945211][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.287606,0.963857, estimation illuminant is D65(3)
Line 7253: [00:02:59.945211][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.287606,0.963857, estimation illuminant is D65(3)
```

<!-- Source EN PDF p.61, block 416 -->

En augmentant la valeur du nœud de tolérance dans JSON, lorsque le changement de wbgain est inférieur à cette valeur, il ne sera pas mis à jour, de manière à atteindre l'objectif de stabilité. Dans cet exemple, changez le paramètre en XML pour

<!-- Source EN PDF p.62, block 417 -->

```text
<tolerance index="1" type="struct" size="[1 1]">
    <LV index="1" type="double" size="[1 4]">
        [0 64 128 256.0000 ]
    </LV>
    <value index="1" type="double" size="[1 4]">
        [0.05 0.05 0.05 0.05 ]
    </value>
</tolerance>
```

<!-- Source EN PDF p.62, block 418 -->

## 3 Réglage de la couleur de base CCM {#3-base-color-adjustment-ccm}

<!-- Source EN PDF p.62, block 419 -->

### 3.1 Description de la caractéristique {#31-description-of-the-feature}

<!-- Source EN PDF p.62, block 420 -->

Comme la fonction de distribution spectrale du capteur est difficile à correspondre exactement à la fonction de réponse visuelle, l'effet croisé et l'intensité de réponse de la réponse spectrale peuvent être corrigés par une matrice de correction de couleur (CMC), de sorte que l'image capturée par l'extrémité avant est compatible avec la couleur de la vision humaine.

<!-- Source EN PDF p.62, block 421 -->

L'outil de calibrage CCM prend en charge le pré-étalonnage 3x3 CCM (aij) des cartes 24 couleurs.

<!-- Source EN PDF p.62, block 422 -->

![Figure source en anglais, PDF p.62, #422](/docs/rockchip-isp30-color-optimization/assets/en-p62-figure1.webp)

* Chiffre source anglais, PDF p.62, #422.*

```text
[R_CC, G_CC, B_CC]^T = [[a11,a12,a13],[a21,a22,a23],[a31,a32,a33]] * [R_camera,G_camera,B_camera]^T
```

<!-- Source EN PDF p.62, block 423 -->

Il prend en charge plusieurs groupes de CCM avec des températures de couleur différentes, et lorsque le ISP est en marche, la saturation globale ou locale peut être ajustée en fonction du nœud de gain configuré par les paramètres IQ pour réaliser l'ajustement dynamique du coefficient de matrice CCM.

<!-- Source EN PDF p.62, block 424 -->

![Figure source anglaise, PDF p.62, #424](/docs/rockchip-isp30-color-optimization/assets/en-p62-figure2.webp)

* Chiffre source en anglais, PDF p.62, #424.*

```text
[R_CC,G_CC,B_CC]^T = alpha * scale * [[a11-1,a12,a13],[a21,a22-1,a23],[a31,a32,a33-1]] * [R_camera,G_camera,B_camera]^T + [R_camera,G_camera,B_camera]^T
```

<!-- Source EN PDF p.62, block 425 -->

### 3.2 Paramètres clés {#32-key-parameters}

<!-- Source EN PDF p.62, block 426 -->

Les paramètres du FSI sont listés dans le nœud ccm_calib du fichier Json IQ, et les paramètres de Json ne prennent effet qu'en mode automatique.

<!-- Source EN PDF p.62, block 427 -->

#### 3.2.1 Activer la sélection des commandes et des modes {#321-enable-control-and-mode-selection}

<!-- Source EN PDF p.62, block 428 -->

Sous le nœud de contrôle

<!-- Source EN PDF p.63, block 429 -->

| Paramètre | Descriptif |
|---|---|
| activer | Correction de couleur active le commutateur, 1 signifie activé; La valeur est 0 ou 1 |
| wbgain_tolerance | Correspondance des couleurs blanc gain de variation tolérance: Lorsque la différence de gain de balance des blancs est inférieure à ce seuil, on peut considérer que le gain de balance des blancs satisfait aux conditions de stabilité de la correction des couleurs; La plage de valeurs est 0,0-1, et la valeur recommandée est 0,3 |
| gain_tolerance | Tolérance de gain de variation de l'exposition à la correction de couleur: Lorsque la différence de gain d'exposition est inférieure à ce seuil, on peut considérer que le gain d'exposition satisfait aux conditions de stabilité de la correction de couleur; La plage de valeurs est de 0,0-1 et la valeur recommandée est de 0,5. |

<!-- Source EN PDF p.63, block 430 -->

#### 3.2.2 Réglage de la luminosité et de la saturation {#322-brightness-saturation-adjustment}

<!-- Source EN PDF p.63, block 431 -->

Sous le nœud lumaCCM

<!-- Source EN PDF p.63, block 432 -->

##### 3.2.2.1 Réglage de la saturation en fonction de la luminosité du pixel {#3221-pixel-brightness-related-saturation-adjustment}

<!-- Source EN PDF p.63, block 433 -->

Pour les pixels dans l'intervalle Y spécifié, l'intensité de correction de couleur peut être ajustée.

<!-- Source EN PDF p.63, block 434 -->

| Paramètre | Descriptif |
|---|---|
| RGB2Y_para | Coefficients calculés de RGB à Y, valeurs en points fixes 7 bits; entier, plage de valeurs [0,128], réglage |
| low_bound_pos_bit | Brillance du pixel (Y) - seuil de luminosité de l'intensité de correction de couleur (CC), entier dans la gamme de [0,10] |
| y_alpha_curve | Intensité de la luminosité du pixel (Y) - intensité de correction de couleur (CC) (alpha), 1024 signifie 1 fois l'intensité, 0 signifie aucune correction, entier, plage de valeurs [0, 1024] |

<!-- Source EN PDF p.63, block 435 -->

![Figure source anglaise, PDF p.63, #435](/docs/rockchip-isp30-color-optimization/assets/en-p63-figure1.webp)

* Chiffre source en anglais, PDF p.63, #435.*

<!-- Source EN PDF p.64, block 436 -->

Figure Y-CcAlpha

<!-- Source EN PDF p.64, block 437 -->

##### 3.2.2.2 Réglage de la saturation mondiale {#3222-global-saturation-adjustment}

<!-- Source EN PDF p.64, block 438 -->

Sous le nœud gain_alphaScale_curve

<!-- Source EN PDF p.64, block 439 -->

Différents gains d'exposition correspondent à différentes échelles d'intensité de correction, correspondant aux paramètres sous le nœud gain_alphaScale_curve

<!-- Source EN PDF p.64, block 440 -->

| Paramètre | Descriptif |
|---|---|
| gain | La composante de gain d'exposition de l'échelle de gain, décimale, valeur supérieure à 0 |
| Échelle | La composante d'intensité corrigée de l'échelle de gain, décimale, plage de valeurs [0,1] |

<!-- Source EN PDF p.64, block 441 -->

#### 3.2.3 Paramètres automatiques du CCM {#323-automatic-ccm-parameters}

<!-- Source EN PDF p.64, block 442 -->

Sous le nœud TuningPara

<!-- Source EN PDF p.64, block 443 -->

| Paramètre | Descriptif |
|---|---|
| damp_enable | La fonction de lissage de la matrice de correction de couleur, 1 signifie utiliser cette fonction; La valeur est 0 ou 1 |

<!-- Source EN PDF p.64, block 444 -->

##### 3.2.3.1 Choix de la méthode de calcul de la matrice CCM {#3231-ccm-matrix-calculation-method-selection}

<!-- Source EN PDF p.64, block 445 -->

Le module CCM a les deux méthodes de calcul suivantes : (1) Sélectionner les statistiques standard de gain de balance blanche et de gain de solde blanc Paramètres CCM de la source lumineuse avec la plus petite distance euclidienne; (2) La matrice CCM est pondérée pour calculer la matrice CCM en utilisant la probabilité de distance entre le gain de solde blanc standard et la valeur statistique de gain de solde blanc de chaque source lumineuse comme poids. Le problème de probabilité de distance pour chaque source lumineuse est calculé comme suit:

![équations de distance-probabilité du vecteur source](/docs/rockchip-isp30-color-optimization/assets/en-p64-vector-formulas.webp)

```text
dist = sqrt((Rgain-awbGain[0])^2 * wr + (Bgain-awbGain[1])^2 * wb)
prob = exp(-dist^2 / sigma^2)
```

<!-- Source EN PDF p.64, block 446 -->

où $$Rgain, Bgain$$ est la valeur statistique du gain de solde blanc, $$awbGain$$ est le gain de solde blanc standard de chaque source de lumière, $$wr, wb$$ est $R, B$ poids du canal, $$sigma$$ est l'écart-type de $$dist$$ de toutes les sources de lumière.

<!-- Source EN PDF p.64, block 447 -->

Sous le nœud illu_estim

<!-- Source EN PDF p.64, block 448 -->

| Paramètre | Descriptif |
|---|---|
| interp_enable | Calcul pondéré CCM activé, 1 moyen activé; La valeur est 0 ou 1 |

<!-- Source EN PDF p.65, block 449 -->

##### 3.2.3.2 Calcul de la pondération de la matrice CCM {#3232-ccm-matrix-weighting-calculation}

<!-- Source EN PDF p.65, block 450 -->

Sous le nœud illu_estim

<!-- Source EN PDF p.65, block 451 -->

| Paramètre | Descriptif |
|---|---|
| default_illu | Nom par défaut de la source lumineuse, lorsque la probabilité de distance de chaque source lumineuse est égale, le paramètre CCM de la source lumineuse par défaut |
| weightRB | Le poids du canal de R(G)gain utilisera |
| prob_limit | La valeur limite inférieure de la probabilité de distance que des sources lumineuses dont la probabilité de distance est inférieure à cette valeur ne participent pas au calcul de la matrice CCM |
| frame_no | Le nombre de cadres lissés, tiré de la moyenne de probabilité de distance des cadres frame_no pour le calcul de la pondération de matrice CCM |

<!-- Source EN PDF p.65, block 452 -->

##### 3.2.3.3 Le CCM sélectionne les paramètres de contrôle {#3233-ccm-selects-control-parameters}

<!-- Source EN PDF p.65, block 453 -->

Selon le gain de balance blanche, les paramètres de la source lumineuse correspondante sont automatiquement sélectionnés, et différents gains d'exposition (gain) correspondant à différentes saturations (sat) CCM peuvent être configurés sous une source lumineuse

<!-- Source EN PDF p.65, block 454 -->

Sous le nœud aCcmCof

<!-- Source EN PDF p.65, block 455 -->

| Paramètre | Descriptif |
|---|---|
| nom | Nom de la source lumineuse |
| awbGain | Le gain de balance blanc standard correspondant à la source lumineuse est généré par l'outil d'étalonnage et la valeur est supérieure à 0 |
| minDist | Le seuil de distance de gain de la balance blanche correspondant à la source lumineuse, généré par l'outil d'étalonnage, sera utilisé pour calculer la probabilité de distance de la source lumineuse et, lorsque le dist est inférieur à cette valeur, fixer le prob de la source lumineuse à 1 |
| matrixUsed | La CCM |
| gains | La composante gain d'exposition des gains-sat, décimal, valeur supérieure à 0 |
| assis | La composante de saturation des gains-sat, décimal, avec une valeur supérieure à 0 |

<!-- Source EN PDF p.66, block 456 -->

##### 3.2.3.4 Paramètres de la CCM {#3234-ccm-parameters}

<!-- Source EN PDF p.66, block 457 -->

| Paramètre | Descriptif |
|---|---|
| Nom | Nom du CCM |
| éclairage | Nom de la source lumineuse |
| saturation | La saturation correspondante est générée par l'outil d'étalonnage, et la valeur est supérieure ou égale à 0 |
| ccMatrix | Matrice de correction de couleur, générée par l'outil d'étalonnage, décimale, plage de valeurs [-8, 7.992] |
| ccOffsets | Décompression des composants RGB, générée par l'outil d'étalonnage, plage de valeurs [4096, 4095] |

<!-- Source EN PDF p.66, block 458 -->

### 3.3 Étalonnage CCM {#33-ccm-calibration}

<!-- Source EN PDF p.66, block 459 -->

Achever le travail d'étalonnage CCM conformément au «Rockchip_IQ_Tools_Guide_ISP2x_CN».

<!-- Source EN PDF p.66, block 460 -->

#### 3.3.1 Acquisition de données RAW {#331-raw-data-acquisition}

<!-- Source EN PDF p.66, block 461 -->

##### 3.3.1.1 Sélection de la source lumineuse d ' étalonnage {#3311-calibration-light-source-selection}

<!-- Source EN PDF p.66, block 462 -->

Sept sources de lumière de température de couleur différentes: D50, D65, D75, A, FCF, HZ, TL84

<!-- Source EN PDF p.66, block 463 -->

##### 3.3.1.2 Étapes d'acquisition {#3312-acquisition-steps}

<!-- Source EN PDF p.66, block 464 -->

Étape 1. La carte couleur est placée au centre du mur de fond de la boîte à lumière pour assurer des sources lumineuses uniformes sur les côtés gauche et droit; Si le projet a des exigences de couleur élevées, vous pouvez également mettre la couleur correspondante à côté de lui, comme une carte de tonalité de peau, pour confirmer l'effet.

<!-- Source EN PDF p.66, block 465 -->

Étape 2. Régler l'exposition de façon à ce que chaque bloc de couleur de la carte de couleur après application gamma ne puisse pas être surexposé, et l'exposition automatique est recommandée

<!-- Source EN PDF p.66, block 466 -->

Étape 3. Lors de la prise de vue, ajustez la distance objet de façon à ce que la proportion de cartes de couleur dans le cadre soit 1/9.

<!-- Source EN PDF p.66, block 467 -->

#### 3.3.2 Étalonnage {#332-calibration}

<!-- Source EN PDF p.66, block 468 -->

##### 3.3.2.1 étapes {#3321-steps}

<!-- Source EN PDF p.66, block 469 -->

Étape 1. Pour l'importation de données RAW et la sélection des zones 24 couleurs, veuillez consulter la section 4.5 « Calibration CCM » de Rockchip_IQ_Tools_Guide_ISP2x_CN.

<!-- Source EN PDF p.66, block 470 -->

Étape 2. Configurer les paramètres d'étalonnage

<!-- Source EN PDF p.66, block 471 -->

(1) Set gamma : Sélectionnez la courbe gamma que l'appareil photo utilisera. Supportez le mode normal, HDR, Night et aussi la personnalisation.

<!-- Source EN PDF p.67, block 472 -->

(2) Régler le poids du patch : Configurer le poids du patch dans la table 6x4, et la position du patch correspond à la position du tableau.

<!-- Source EN PDF p.67, block 473 -->

(3) Cliquez sur le bouton «Calibrer» pour l'étalonnage et obtenir CCM. Vous pouvez ajuster manuellement la saturation sur la page d'étalonnage jusqu'à ce que l'effet corrigé ou la carte de différence chromatique dans le résultat réponde aux exigences.

<!-- Source EN PDF p.67, block 474 -->

##### 3.3.2.2 Introduction aux cartes d'aberration chromatique {#3322-introduction-to-chromatic-aberration-charts}

<!-- Source EN PDF p.67, block 475 -->

Selon la direction de déviation et l'intervalle du patch couleur standard dans le diagramme de différence chromatique, quel composant est anormal est analysé comme suit:

<!-- Source EN PDF p.67, block 476 -->

(1) Si le bloc de couleur de l'appareil photo est plus éloigné de l'origine que le bloc de couleur de l'idée, la saturation de l'appareil photo est plus élevée que celle de l'idée

<!-- Source EN PDF p.67, block 477 -->

(2) La distance entre le bloc de couleur de l'appareil photo et l'origine est plus petite que celle du bloc de couleur de l'idée, et la saturation de l'appareil photo est plus faible que celle de l'idée

<!-- Source EN PDF p.67, block 478 -->

Image de cas:

<!-- Source EN PDF p.67, block 479 -->

![Figure source en anglais, PDF p.67, #479](/docs/rockchip-isp30-color-optimization/assets/en-p67-figure1.webp)

* Chiffre source en anglais, PDF p.67, #479.*

<!-- Source EN PDF p.67, block 480 -->

Patch couleur 15 (bloc rouge) et le bloc couleur 14 (vert) la saturation de l'appareil photo est inférieure à IDEA, mais elle appartient à la catégorie des écarts relativement faibles

<!-- Source EN PDF p.67, block 481 -->

Le bloc de couleur 13 (bleu) est violet dans la direction du pourpre, et l'œil humain peut également percevoir le bloc de couleur 13 comme violet, donc cette déviation est acceptable.

<!-- Source EN PDF p.67, block 482 -->

Généralement, il est nécessaire de s'assurer que l'écart du bloc de couleur 13-15 n'est pas trop grand, qui représente presque les trois couleurs primaires, et d'autres couleurs peuvent être superposées à ces trois couleurs.

<!-- Source EN PDF p.67, block 483 -->

Si la couleur moulée de 13-15 blocs de couleurs, ou d'autres blocs de couleurs plus préoccupants, vous pouvez augmenter le poids des blocs de couleurs, mais attention à l'influence sur la couleur moulée d'autres blocs de couleurs.

<!-- Source EN PDF p.68, block 484 -->

##### 3.3.2.3 Considérations {#3323-considerations}

<!-- Source EN PDF p.68, block 485 -->

(1) Lors de l'identification de la zone 24 couleurs, assurez-vous que la bordure noire de chaque bloc de couleur n'est pas sélectionnée

<!-- Source EN PDF p.68, block 486 -->

(2) Après ajustement de la courbe gamma, il peut être nécessaire de recalibrer le CCM, il est donc préférable d'ajuster le gamma en premier

<!-- Source EN PDF p.68, block 487 -->

(3) La luminosité inappropriée de la carte d'étalonnage affectera les caractéristiques de saturation du CCM étalonné, la saturation du CCM déterminée par l'icône RAW trop brillante est faible et la saturation du CCM déterminée par l'icône RAW trop sombre est élevée

<!-- Source EN PDF p.68, block 488 -->

(4) Il est recommandé que les indicateurs objectifs soient les suivants, mais ils peuvent varier d'un projet à l'autre et ne se concentrent pas sur ces indicateurs objectifs.

<!-- Source EN PDF p.68, block 489 -->

![Figure source anglaise, PDF p.68, #489](/docs/rockchip-isp30-color-optimization/assets/en-p68-figure1.webp)

* Chiffre source en anglais, PDF p.68, #489.*

| Source/utilisation | métrique | Recommandation de la source |
|---|---|---|
| D65 (externe) | Saturation de la couleur | 110-120% |
| D65 (externe) | moyenne(ΔC) | &lt;10 |
| D65 (externe) | Nombre maximal (ΔC) | &lt;20 |
| D65 (externe) | moyenne(ΔE) | &lt;15 |
| TL84 (interne seulement) | Saturation de la couleur | 110-120% |
| TL84 (interne seulement) | moyenne(ΔC) | &lt;10 |
| TL84 (interne seulement) | Nombre maximal (ΔC) | &lt;20 |
| TL84 (interne seulement) | moyenne(ΔE) | &lt;12 |
| Blanc frais (interne seulement) | Saturation de la couleur | 110-125% |
| Blanc frais (interne seulement) | moyenne(ΔC) | &lt;10 |
| Blanc frais (interne seulement) | Nombre maximal (ΔC) | &lt;20 |
| Blanc frais (interne seulement) | moyenne(ΔE) | &lt;12 |
| A (interne seulement) | Saturation de la couleur | 110-120% |
| A (interne seulement) | moyenne(ΔC) | &lt;10 |
| A (interne seulement) | Nombre maximal (ΔC) | &lt;22 |
| A (interne seulement) | moyenne(ΔE) | &lt;12 |

<!-- Source EN PDF p.68, block 490 -->

### 3.4 Réglage de la couleur {#34-color-adjustment}

<!-- Source EN PDF p.68, block 491 -->

#### 3.4.1 Réglage général de la saturation de la couleur {#341-overall-color-saturation-adjustment}

<!-- Source EN PDF p.68, block 492 -->

##### 3.4.1.1 Régler les paramètres de la gain_alphaScale_curve {#3411-adjust-the-parameters-of-the-gain_alphascale_curve}

<!-- Source EN PDF p.68, block 493 -->

La valeur de l'échelle peut être ajustée de façon appropriée dans la plage de [0, 1.0], ce qui affecte l'intensité de correction de couleur finale, plus l'échelle est petite, plus la saturation de couleur est faible et vice versa, plus la saturation de couleur augmente.

<!-- Source EN PDF p.68, block 494 -->

##### 3.4.1.2 Rajuster les gains-sat {#3412-adjust-gains-sat}

<!-- Source EN PDF p.68, block 495 -->

Plus la SAT est petite, plus la saturation en couleur est faible et inversement, la saturation en couleur augmente. Différentes sources lumineuses peuvent ajuster différents paramètres.

<!-- Source EN PDF p.68, block 496 -->

##### 3.4.1.3 Augmenter le CCM fortement saturé {#3413-increase-highly-saturated-ccm}

<!-- Source EN PDF p.68, block 497 -->

Lorsque les deux premiers points sont ajustés à la valeur maximale, la saturation n'est toujours pas suffisante, et le CCM avec une saturation plus élevée doit être recalé, et la valeur sate maximale en gains-sat doit être ajustée à la saturation accrue.

<!-- Source EN PDF p.69, block 498 -->

##### 3.4.1.4 Réduire la saturation en couleur des pixels foncés {#3414-reduce-the-color-saturation-of-dark-pixels}

<!-- Source EN PDF p.69, block 499 -->

Réduire la valeur de y_alpha_curve pour réduire la saturation des pixels foncés, en notant que la dernière valeur doit être 1024, sinon elle affectera la saturation des autres luminosités de l'image.

<!-- Source EN PDF p.69, block 500 -->

#### 3.4.2 Quelques réglages de couleur {#342-some-color-adjustments}

<!-- Source EN PDF p.69, block 501 -->

Lorsque le réglage global de la saturation de la couleur est terminé avant, la couleur n'a toujours pas l'effet attendu, vous pouvez essayer comme suit:

<!-- Source EN PDF p.69, block 502 -->

(1) Lorsqu'il est nécessaire de régler la couleur en fonction de la vision de l'œil humain, confirmer si l'équilibre blanc est correct;

<!-- Source EN PDF p.69, block 503 -->

(2) Lorsqu'il est nécessaire de régler la couleur en fonction de la machine de contraste, confirmer si la balance blanche est cohérente;

<!-- Source EN PDF p.69, block 504 -->

(3) Lorsqu'il est nécessaire de régler la couleur en accord avec la machine de comparaison, confirmer si la luminosité est proche

<!-- Source EN PDF p.69, block 505 -->

(4) Si l'équilibre blanc est confirmé comme étant cohérent ou correct et que la luminosité est proche, la couleur ne répond toujours pas aux attentes, puis ajuster les paramètres liés au CCM pour atteindre le but.

<!-- Source EN PDF p.69, block 506 -->

##### 3.4.2.1 Vérifier que la balance blanche est correcte {#3421-confirm-that-the-white-balance-is-correct}

<!-- Source EN PDF p.69, block 507 -->

Important : si l'objet blanc est coloré.

<!-- Source EN PDF p.69, block 508 -->

Méthode:

<!-- Source EN PDF p.69, block 509 -->

Les yeux, si l'objet blanc dans la vidéo est blanc;

<!-- Source EN PDF p.69, block 510 -->

Prenez l'image pour voir si les composants R/G/B du bloc blanc sont très différents.

<!-- Source EN PDF p.69, block 511 -->

##### 3.4.2.2 Confirmer que le solde blanc est conforme au comparateur et ajusté {#3422-confirm-that-the-white-balance-is-consistent-with-the-comparator-and-adjusted}

<!-- Source EN PDF p.69, block 512 -->

(1) Si la balance blanche du comparateur est correcte et que la couleur fondue de l'objet blanc de RK est évidente, il faut d'abord corriger la balance blanche à travers le module de balance blanche;

<!-- Source EN PDF p.69, block 513 -->

(2) Si la couleur fondue de l'objet blanc du comparateur est plus évidente et que la balance des blancs de RK est relativement correcte, il faut distinguer si elle est causée par le défaut de l'algorithme de balance blanche du comparateur ou causée par les différentes préférences de tonalité du comparateur; Si la préférence de ton est différente, vous pouvez d'abord ajuster la teinte à travers le module de balance blanche pour rendre les deux cohérents, ou utiliser des outils tels que la pierre rapide pour ajuster la tonalité de la machine de contraste est la même que celle de RK; Si elle est causée par un défaut dans l'algorithme de balance blanche du comparateur, vous pouvez augmenter le nombre de points blancs dans la scène, récupérer l'image, ou utiliser des outils tels que la pierre rapide pour ajuster la tonalité du comparateur pour être la même que celle de RK.

<!-- Source EN PDF p.69, block 514 -->

(3) Comment distinguer si la fonte de couleur de l'objet blanc de la machine de comparaison est plus évidente en raison du défaut de l'algorithme de balance blanche de la machine de comparaison, ou si elle est causée par les différentes préférences de couleur de la machine de comparaison

<!-- Source EN PDF p.69, block 515 -->

a. Si la scène n'a que des objets blancs et que la luminosité est appropriée, la couleur blanche ou partielle de la machine de contraste est plus probable parce que la machine de contraste a fait un réglage de ton;

<!-- Source EN PDF p.69, block 516 -->

b. Sinon, elle est causée par le défaut de l'algorithme de la machine de comparaison;

<!-- Source EN PDF p.70, block 517 -->

##### 3.4.2.3 Régler la luminosité pour correspondre au comparateur {#3423-adjust-the-brightness-to-match-the-comparator}

<!-- Source EN PDF p.70, block 518 -->

(1) En ajustant les modules liés à la luminosité (AE, Gamma, Dehaze, HDR) pour faire la luminosité proche, un certain écart est permis

<!-- Source EN PDF p.70, block 519 -->

(2) Ou ajuster la luminosité de la machine de contraste avec des outils tels que la pierre rapide pour être la même que celle de RK

<!-- Source EN PDF p.70, block 520 -->

#### 3.4.3 Régler le CCM {#343-adjust-ccm}

<!-- Source EN PDF p.70, block 521 -->

##### 3.4.3.1 Recalibrer le CCM avec l'outil {#3431-recalibrate-the-ccm-with-the-tool}

<!-- Source EN PDF p.70, block 522 -->

Trouvez le patch couleur le plus proche de la couleur dans la carte 24 couleurs, augmentez le poids du bloc de couleur et recalibrez le CCM.

<!-- Source EN PDF p.70, block 523 -->

Décision :

<!-- Source EN PDF p.70, block 524 -->

Dans le diagramme de différence chromatique sur la gauche ci-dessous, le déplacement de couleur du bloc 6/18 est relativement grand, pour cela, vous pouvez régler le poids du bloc neutre (blocs 19-24) à 0, régler le sixième bloc à 16 et régler le 18e bloc à 8. En outre, afin de réduire l'impact du réglage ci-dessus sur d'autres blocs de couleur, le poids des trois blocs de couleur primaires (13ème-15 blocs de couleur) est réglé à 8, et le poids du bloc de couleur de peau (2ème bloc de couleur) est également fixé à 8, de sorte que la différence de couleur résultante est affichée sur la droite ci-dessous, et la couleur moulée du bloc de couleur 6/18 est réduite.

<!-- Source EN PDF p.70, block 526 -->

![Figure source anglaise, PDF p.70, #526](/docs/rockchip-isp30-color-optimization/assets/en-p70-figure1.webp)

* Chiffre source en anglais, PDF p.70, #526.*

<!-- Source EN PDF p.70, block 527 -->

![Figure source anglaise, PDF p.70, #527](/docs/rockchip-isp30-color-optimization/assets/en-p70-figure2.webp)

* Chiffre source en anglais, PDF p.70, #527.*

<!-- Source EN PDF p.70, block 528 -->

##### 3.4.3.2 Régler manuellement le CCM {#3432-manually-adjust-the-ccm}

<!-- Source EN PDF p.70, block 529 -->

###### 3.4.3.2.1 Obtenez la valeur RK RGB {#34321-get-the-rk-rgb-value}

<!-- Source EN PDF p.70, block 530 -->

Utilisez la machine RK pour saisir l'image et obtenir la valeur RK RGB

<!-- Source EN PDF p.70, block 531 -->

###### 3.4.3.2.2 Obtenez la valeur RGB cible {#34322-get-the-target-rgb-value}

<!-- Source EN PDF p.70, block 532 -->

(1) Lorsqu'il y a une machine de contraste

<!-- Source EN PDF p.70, block 533 -->

Utilisez une machine de contraste pour saisir l'image et obtenir la valeur cible, mais vous devez la garder près de la balance de lumière blanche de RK

<!-- Source EN PDF p.71, block 534 -->

(2) En l'absence de machine de contraste

<!-- Source EN PDF p.71, block 535 -->

Utilisez des outils comme Faststone pour ajuster une couleur d'intérêt sur la carte d'acquisition RK jusqu'à ce que la couleur soit conforme.

<!-- Source EN PDF p.71, block 536 -->

![Figure source anglaise, PDF p.71, #536](/docs/rockchip-isp30-color-optimization/assets/en-p71-figure1.webp)

* Chiffre source en anglais, PDF p.71, #536.*

<!-- Source EN PDF p.71, block 537 -->

![Figure source en anglais, PDF p.71, #537](/assets/localized/figures/en/74d049e6f97d86f85725.webp)

* Chiffre source en anglais, PDF p.71, #537.*

<!-- Source EN PDF p.71, block 538 -->

Par exemple : ajuster le composant B comme valeur cible, utiliser Fastone pour soustraire le canal B de 17, le vert affiché dans la partie inférieure droite est la couleur attendue,

<!-- Source EN PDF p.71, block 539 -->

![Figure source en anglais, PDF p.71, #539](/docs/rockchip-isp30-color-optimization/assets/en-p71-figure3.webp)

* Chiffre source en anglais, PDF p.71, #539.*

<!-- Source EN PDF p.71, block 540 -->

Comparez le RVB vert de RK à 64 85 90, l'objectif est 65 86 69, et puis vous savez que pour ajuster le CCM pour réduire le composant B, les deux verts seront proches

<!-- Source EN PDF p.71, block 541 -->

(3)La valeur cible de la vision oculaire humaine de 24 couleurs est:

<!-- Source EN PDF p.72, block 542 -->

![Figure source anglaise, PDF p.72, #542](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure1.webp)

* Chiffre source anglais, PDF p.72, #542.*

| Non. | Lot | sRGB R | G | B | CIE L* | a* | b* | Munsell Hue | Valeur / Chroma |
|---|---|---|---|---|---|---|---|---|---|
| 1 | peau foncée | 115 | 82 | 68 | 37.986 | 13.555 | 14.059 | 3 ans | 3.7 / 3.2 |
| 2 | peau légère | 194 | 150 | 130 | 65.711 | 18.13 | 17.81 | 2,2 ans | 6.47 / 4.1 |
| 3 | ciel bleu | 98 | 122 | 157 | 49.927 | -4.88 | -21.925 | 4.3 PB | 4.95 / 5.5 |
| 4 | feuillage | 87 | 108 | 67 | 43.139 | -13.095 | 21.905 | 6,7 GY | 4.2 / 4.1 |
| 5 | fleur bleue | 133 | 128 | 177 | 55.112 | 8.844 | -25.399 | 9.7 PB | 5.47 / 6.7 |
| 6 | vert bleuté | 103 | 189 | 170 | 70.719 | -33.397 | -0.199 | 2,5 BG | 7 / 6 |
| 7 | orange | 214 | 126 | 44 | 62.661 | 36.067 | 57.096 | 5 ans | 6 / 11 |
| 8 | bleu pourpre | 80 | 91 | 166 | 40.02 | 10.41 | -45.964 | 7,5 PB | 4 / 10.7 |
| 9 | rouge modéré | 193 | 90 | 99 | 51.124 | 48.239 | 16.248 | 2.5 R | 5 / 10 |
| 10 | pourpre | 94 | 60 | 108 | 30.325 | 22.976 | -21.587 | 5 P | 3 / 7 |
| 11 | vert jaune | 157 | 188 | 64 | 72.532 | -23.709 | 57.255 | 5 ans | 7.1 / 9.1 |
| 12 | jaune orange | 224 | 163 | 46 | 71.941 | 19.363 | 67.857 | 10 ans | 7 / 10.5 |
| 13 | bleu | 56 | 61 | 150 | 28.778 | 14.179 | -50.297 | 7,5 PB | 2.9 / 12.7 |
| 14 | vert | 70 | 148 | 73 | 55.261 | -38.342 | 31.37 | 0.25 G | 5.4 / 8.65 |
| 15 | rouge | 175 | 54 | 60 | 42.101 | 53.378 | 28.19 | 5 R | 4 / 12 |
| 16 | jaune | 231 | 199 | 31 | 81.733 | 4.039 | 79.819 | 5 Y | 8 / 11.1 |
| 17 | magenta | 187 | 86 | 149 | 51.935 | 49.986 | -14.574 | 2,5 RP | 5 / 12 |
| 18 | cyan | 8 | 133 | 161 | 51.038 | -28.631 | -28.638 | 5 B | 5 / 8 |
| 19 | blanc (.05*) | 243 | 243 | 242 | 96.539 | -0.425 | 1.186 | N | 9.5 / |
| 20 | neutre 8 (.23*) | 200 | 200 | 200 | 81.257 | -0.638 | -0.335 | N | 8 / |
| 21 | neutre 6,5 (.44*) | 160 | 160 | 160 | 66.766 | -0.734 | -0.504 | N | 6.5 / |
| 22 | neutre 5 (.70*) | 122 | 122 | 121 | 50.867 | -0.153 | -0.27 | N | 5 / |
| 23 | neutre 3,5 (1,05*) | 85 | 85 | 85 | 35.656 | -0.421 | -1.231 | N | 3.5 / |
| 24 | noir (1,50*) | 52 | 52 | 52 | 20.461 | -0.079 | -0.973 | N | 2 / |

<!-- Source EN PDF p.72, block 543 -->

###### 3.4.3.2.3 Régler la description du CCM {#34323-adjust-the-ccm-description}

<!-- Source EN PDF p.72, block 544 -->

Comparez les valeurs RGB actuelles et ciblez RGB, et ajustez manuellement le CCM pour faire le RGB des deux proches.

<!-- Source EN PDF p.72, block 545 -->

(1) Contraintes imposées par la réglementation de la CCM

<!-- Source EN PDF p.72, block 546 -->

La formule de la matrice de correction des couleurs est la suivante:

<!-- Source EN PDF p.72, block 547 -->

![Figure source anglaise, PDF p.72, #547](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure2.webp)

* Chiffre source en anglais, PDF p.72, #547.*

```text
[R',G',B']^T = [[a11,a12,a13],[a21,a22,a23],[a31,a32,a33]] * [R,G,B]^T
```

<!-- Source EN PDF p.72, block 548 -->

Pour éviter la destruction de l'équilibre blanc, les paramètres doivent satisfaire aux conditions suivantes:

<!-- Source EN PDF p.72, block 549 -->

![Figure source en anglais, PDF p.72, #549](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure3.webp)

* Chiffre source en anglais, PDF p.72, #549.*

```text
a_i1 + a_i2 + a_i3 = 1
```

<!-- Source EN PDF p.72, block 550 -->

Chaque canal est principalement dérivé de la composante couleur du canal d'origine, de sorte que les conditions doivent être remplies:

<!-- Source EN PDF p.72, block 551 -->

![Figure source en anglais, PDF p.72, #551](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure4.webp)

* Chiffre source en anglais, PDF p.72, #551.*

```text
a_ii >= 1
```

<!-- Source EN PDF p.72, block 552 -->

En même temps, essayez de faire la différence de valeur de l'élément diagonal principal petite, et essayez de faire les éléments autres que la diagonale principale négative.

<!-- Source EN PDF p.72, block 553 -->

![Figure source anglaise, PDF p.72, #553](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure5.webp)

* Chiffre source en anglais, PDF p.72, #553.*

```text
a13
```

<!-- Source EN PDF p.72, block 554 -->

![Figure source en anglais, PDF p.72, #554](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure6.webp)

* Chiffre source en anglais, PDF p.72, #554.*

```text
a31
```

<!-- Source EN PDF p.72, block 555 -->

Si a13 est positif, le rouge fortement saturé devient purplish; si a31 est positif, le bleu fortement saturé devient purplish.

<!-- Source EN PDF p.73, block 556 -->

![Figure source en anglais, PDF p.73, #556](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure1.webp)

* Chiffre source en anglais, PDF p.73, #556.*

```text
a21
```

<!-- Source EN PDF p.73, block 557 -->

Lorsque a21 est négatif, plus sa valeur absolue est grande, plus la composante G corrigée est petite et plus la saturation rouge est élevée. Lorsqu'a23 est négative, plus la valeur absolue est grande, plus la composante G bleue corrigée est petite et plus la saturation bleue est élevée.

<!-- Source EN PDF p.73, block 558 -->

![Figure source anglaise, PDF p.73, #558](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure2.webp)

* Chiffre source en anglais, PDF p.73, #558.*

```text
a23
```

<!-- Source EN PDF p.73, block 560 -->

(2)Résumé des castes de couleur commune:

<!-- Source EN PDF p.73, block 561 -->

![Figure source anglaise, PDF p.73, #561](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure3.webp)

* Chiffre source en anglais, PDF p.73, #561.*

```text
a13
```

<!-- Source EN PDF p.73, block 562 -->

![Figure source en anglais, PDF p.73, #562](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure4.webp)

* Chiffre source en anglais, PDF p.73, #562.*

```text
a31
```

<!-- Source EN PDF p.73, block 563 -->

![Figure source en anglais, PDF p.73, #563](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure5.webp)

* Chiffre source en anglais, PDF p.73, #563.*

```text
a13
```

<!-- Source EN PDF p.73, block 564 -->

![Figure source en anglais, PDF p.73, #564](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure6.webp)

* Chiffre source en anglais, PDF p.73, #564.*

```text
a31
```

<!-- Source EN PDF p.73, block 565 -->

Lorsque le bleu (rouge) est purplié et a13 (a31) positif, réduire la composante R (B) en changeant a13 (a31) d'une petite valeur positive près de zéro à une valeur négative plus faible.

<!-- Source EN PDF p.73, block 566 -->

![Figure source anglaise, PDF p.73, #566.](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure7.webp)

* Chiffre source en anglais, PDF p.73, #566.*

```text
a23
```

<!-- Source EN PDF p.73, block 567 -->

![Figure source anglaise, PDF p.73, #567](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure8.webp)

* Chiffre source en anglais, PDF p.73, #567.*

```text
a21
```

<!-- Source EN PDF p.73, block 568 -->

Lorsque le bleu (rouge) est sursaturé et a23 (a21) est négatif, augmenter G en réduisant la valeur absolue de a23 (a21).

<!-- Source EN PDF p.73, block 569 -->

![Figure source anglaise, PDF p.73, #569](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure9.webp)

* Chiffre source en anglais, PDF p.73, #569.*

```text
a23
```

<!-- Source EN PDF p.73, block 570 -->

![Figure source en anglais, PDF p.73, #570](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure10.webp)

* Chiffre source en anglais, PDF p.73, #570.*

```text
a21
```

<!-- Source EN PDF p.73, block 572 -->

![Figure source en anglais, PDF p.73, #572](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure11.webp)

* Chiffre source en anglais, PDF p.73, #572.*

```text
a13
```

<!-- Source EN PDF p.73, block 573 -->

![Figure source en anglais, PDF p.73, #573](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure12.webp)

* Chiffre source en anglais, PDF p.73, #573.*

```text
a11
```

<!-- Source EN PDF p.73, block 574 -->

![Figure source en anglais, PDF p.73, #574](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure13.webp)

* Chiffre source en anglais, PDF p.73, #574.*

```text
a12
```

<!-- Source EN PDF p.73, block 575 -->

Lorsque le pourpre est bleuâtre, augmenter R en augmentant a13 et en diminuant a11 et a12; ou réduire B en diminuant a33 et en augmentant a31 et a32.

<!-- Source EN PDF p.73, block 576 -->

![Figure source en anglais, PDF p.73, #576](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure14.webp)

* Chiffre source en anglais, PDF p.73, #576.*

```text
a33
```

<!-- Source EN PDF p.73, block 577 -->

![Chiffre source en anglais, PDF p.73, #577](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure15.webp)

* Chiffre source en anglais, PDF p.73, #577.*

```text
a31
```

<!-- Source EN PDF p.73, block 578 -->

![Figure source anglaise, PDF p.73, #578](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure16.webp)

* Chiffre source anglais, PDF p.73, #578.*

```text
a32
```

<!-- Source EN PDF p.73, block 580 -->

![Figure source en anglais, PDF p.73, #580](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure17.webp)

* Chiffre source en anglais, PDF p.73, #580.*

```text
a21
```

<!-- Source EN PDF p.73, block 581 -->

![Figure source anglaise, PDF p.73, #581](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure18.webp)

* Chiffre source en anglais, PDF p.73, #581.*

```text
a22
```

<!-- Source EN PDF p.73, block 582 -->

Lorsque le rouge est orange, réduire G en diminuant a21 et en augmentant a22.

<!-- Source EN PDF p.73, block 583 -->

Lorsque la peau est vert jaunâtre, réduire G et augmenter B : diminuer considérablement a22 et augmenter a23, peau fine a21 ; augmenter considérablement a31 et diminuer a32, peau fine a33.

<!-- Source EN PDF p.73, block 584 -->

![Figure source en anglais, PDF p.73, #584](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure19.webp)

* Chiffre source en anglais, PDF p.73, #584.*

```text
a22
```

<!-- Source EN PDF p.73, block 585 -->

![Figure source anglaise, PDF p.73, #585](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure20.webp)

* Chiffre source en anglais, PDF p.73, #585.*

```text
a23
```

<!-- Source EN PDF p.73, block 586 -->

![Figure source en anglais, PDF p.73, #586](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure21.webp)

* Chiffre source en anglais, PDF p.73, #586.*

```text
a21
```

<!-- Source EN PDF p.73, block 587 -->

![Figure source anglaise, PDF p.73, #587](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure22.webp)

* Chiffre source en anglais, PDF p.73, #587.*

```text
a31
```

<!-- Source EN PDF p.73, block 588 -->

![Figure source en anglais, PDF p.73, #588](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure23.webp)

* Chiffre source en anglais, PDF p.73, #588.*

```text
a32
```

<!-- Source EN PDF p.73, block 589 -->

![Figure source en anglais, PDF p.73, #589](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure24.webp)

* Chiffre source en anglais, PDF p.73, #589.*

```text
a33
```

<!-- Source EN PDF p.73, block 591 -->

###### 3.4.3.2.4 Exemple de CCC {#34324-adjust-ccm-example}

<!-- Source EN PDF p.73, block 592 -->

1) Cas 1 Orange rouge:

<!-- Source EN PDF p.73, block 593 -->

![Figure source en anglais, PDF p.73, #593](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure25.webp)

* Chiffre source en anglais, PDF p.73, #593.*

<!-- Source EN PDF p.73, block 594 -->

En utilisant la pierre rapide pour ajuster le RGB, on a constaté que la réduction du composant G pouvait améliorer le problème de la coulée orange et que la valeur cible du RGB pour la feuille de plastique rouge était [212 63 79].

<!-- Source EN PDF p.74, block 595 -->

![Chiffre source en anglais, PDF p.74, #595](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure1.webp)

* Chiffre source en anglais, PDF p.74, #595.*

<!-- Source EN PDF p.74, block 596 -->

La feuille de plastique rouge dans la boîte rouge est orange, RGB = [212, 78, 80], et le composant G est grand par rapport à la valeur cible de [212 63 79]. Si vous avez plus d'expérience, vous pouvez sauter l'étape de l'obtention de la pierre rapide et ajuster directement le CCM pour réduire le composant G.

<!-- Source EN PDF p.74, block 597 -->

![Figure source anglaise, PDF p.74, #597](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure2.webp)

* Chiffre source en anglais, PDF p.74, #597.*

```text
G' = a21*R + a22*G + a23*B
```

<!-- Source EN PDF p.74, block 598 -->

,

<!-- Source EN PDF p.74, block 599 -->

![Figure source en anglais, PDF p.74, #599](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure3.webp)

* Chiffre source en anglais, PDF p.74, #599.*

```text
[a21,a22,a23] = [-0.2854,1.1496,0.1358]
```

<!-- Source EN PDF p.74, block 600 -->

Facteur de correction initial:

<!-- Source EN PDF p.74, block 601 -->

![Figure source en anglais, PDF p.74, #601](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure4.webp)

* Chiffre source en anglais, PDF p.74, #601.*

```text
a21
```

<!-- Source EN PDF p.74, block 602 -->

Puisque la feuille de plastique rouge a le plus grand composant R, réduire a21 et augmenter la valeur absolue de a22 pour garder la somme de rangée égale à 1.

<!-- Source EN PDF p.74, block 603 -->

![Figure source en anglais, PDF p.74, #603](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure5.webp)

* Chiffre source en anglais, PDF p.74, #603.*

```text
a22
```

<!-- Source EN PDF p.74, block 605 -->

![Figure source anglaise, PDF p.74, #605](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure6.webp)

* Chiffre source en anglais, PDF p.74, #605.*

```text
[a21,a22,a23] = [-0.385,1.2497,0.1358]
```

<!-- Source EN PDF p.74, block 606 -->

Facteur de correction ajusté:

<!-- Source EN PDF p.74, block 607 -->

![Figure source anglaise, PDF p.74, #607](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure7.webp)

* Chiffre source en anglais, PDF p.74, #607.*

<!-- Source EN PDF p.74, block 608 -->

Feuille en plastique rouge: RGB = [208, 56, 76].

<!-- Source EN PDF p.74, block 609 -->

2) Cas 2 Couleur de la peau vert jaunâtre:

<!-- Source EN PDF p.75, block 610 -->

![Figure source en anglais, PDF p.75, #610](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure1.webp)

* Chiffre source en anglais, PDF p.75, #610.*

<!-- Source EN PDF p.75, block 611 -->

La couleur de la peau dans la boîte rouge est vert jaunâtre, RGB = [216, 174, 124], où le composant G est plus grand et le composant B petit;

<!-- Source EN PDF p.75, block 612 -->

![Figure source anglaise, PDF p.75, #612](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure2.webp)

* Chiffre source en anglais, PDF p.75, #612.*

```text
[[a21,a22,a23],[a31,a32,a33]] = [[-0.3192,1.6927,-0.3735],[0.0239,-0.5738,1.5499]]
```

<!-- Source EN PDF p.75, block 613 -->

Facteur de correction initial:

<!-- Source EN PDF p.75, block 614 -->

![Figure source anglaise, PDF p.75, #614](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure4.webp)

* Chiffre source en anglais, PDF p.75, #614.*

```text
a23
```

<!-- Source EN PDF p.75, block 615 -->

![Figure source anglaise, PDF p.75, #615](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure3.webp)

* Chiffre source en anglais, PDF p.75, #615.*

```text
a22
```

<!-- Source EN PDF p.75, block 616 -->

![Figure source en anglais, PDF p.75, #616](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure5.webp)

* Chiffre source en anglais, PDF p.75, #616.*

```text
a21
```

<!-- Source EN PDF p.75, block 617 -->

Comme dans le cas 1, réduire G: diminuer considérablement a22 et augmenter a23, fine-tune a21.

<!-- Source EN PDF p.75, block 618 -->

![Figure source en anglais, PDF p.75, #618](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure6.webp)

* Chiffre source en anglais, PDF p.75, #618.*

<!-- Source EN PDF p.75, block 619 -->

Couleur de la peau à ce moment: RGB = [212, 169, 124];

<!-- Source EN PDF p.75, block 620 -->

![Figure source anglaise, PDF p.75, #620](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure7.webp)

* Chiffre source en anglais, PDF p.75, #620.*

```text
a31
```

<!-- Source EN PDF p.75, block 621 -->

Augmenter B, puisque R est grand, augmenter considérablement a31; préserver la somme de rangée de 1, diminuer a32 et a33.

<!-- Source EN PDF p.75, block 622 -->

![Figure source anglaise, PDF p.75, #622](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure8.webp)

* Chiffre source en anglais, PDF p.75, #622.*

```text
a32
```

<!-- Source EN PDF p.75, block 623 -->

![Figure source en anglais, PDF p.75, #623](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure9.webp)

* Chiffre source en anglais, PDF p.75, #623.*

```text
a33
```

<!-- Source EN PDF p.75, block 625 -->

![Figure source en anglais, PDF p.75, #625](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure10.webp)

* Chiffre source en anglais, PDF p.75, #625.*

<!-- Source EN PDF p.76, block 626 -->

![Figure source en anglais, PDF p.76, #626](/docs/rockchip-isp30-color-optimization/assets/en-p76-figure1.webp)

* Chiffre source en anglais, PDF p.76, #626.*

```text
[[a21,a22,a23],[a31,a32,a33]] = [[-0.3004,1.6375,-0.3371],[0.2127,-0.7294,1.5166]]
```

<!-- Source EN PDF p.76, block 627 -->

Les coefficients de correction ajustés sont indiqués ci-dessous.

<!-- Source EN PDF p.76, block 628 -->

Couleur de la peau à cet endroit : RGB = [214, 169, 146].

<!-- Source EN PDF p.76, block 629 -->

## 4 Réglage de couleur avancé 3DLut {#4-advanced-color-adjustment-3dlut}

<!-- Source EN PDF p.76, block 630 -->

### 4.1 CCM VS 3DLut {#41-ccm-vs-3dlut}

<!-- Source EN PDF p.76, block 631 -->

La tâche de CCM est de rendre les couleurs sous différentes sources de lumière semblables à l'œil humain, et la tâche de 3DLut est d'ajuster les couleurs individuelles selon les préférences. Les avantages et les inconvénients des deux pour le réglage de la couleur sont les suivants:

<!-- Source EN PDF p.76, block 632 -->

|  | CCM | 3e partie |
|---|---|---|
| Pour | La transition de couleur est naturelle et pas facile à causer du bruit | Il est plus facile d'ajuster la teinte et la saturation d'une certaine couleur; Il ne peut y avoir aucun effet sur les couleurs sans rapport |
| Consommables | Modifier le CCM pour une préférence peut avoir d'autres couleurs différentes à être affectée; Réglage de la couleur est plus difficile | Comme le nombre actuel de points d'échantillonnage de 9x9x9 est trop petit, la transition de couleur est facile à contre-naturel, et l'ajustement de la valeur affectera l'intensité de dénigrement du pixel et introduit le bruit |

<!-- Source EN PDF p.76, block 633 -->

Quant à l'option choisie, le projet réel pèse directement la préférence de couleur et les transitions et le bruit.

<!-- Source EN PDF p.76, block 634 -->

### 4.2 Description de la fonction {#42-function-description}

<!-- Source EN PDF p.76, block 635 -->

Tableau de recherche 3D Tables de recherche 3 dimensions(3DLUT)

<!-- Source EN PDF p.77, block 636 -->

![Figure source anglaise, PDF p.77, #636](/docs/rockchip-isp30-color-optimization/assets/en-p77-figure1.webp)

* Chiffre source en anglais, PDF p.77, #636.*

<!-- Source EN PDF p.77, block 637 -->

Figure 9x9x9 contournage 3DLUT illustration

<!-- Source EN PDF p.77, block 638 -->

Toute couleur peut être cartographiée indépendamment d'une autre valeur

<!-- Source EN PDF p.77, block 639 -->

![Figure source en anglais, PDF p.77, #639](/docs/rockchip-isp30-color-optimization/assets/en-p77-figure2.webp)

* Chiffre source en anglais, PDF p.77, #639.*

<!-- Source EN PDF p.77, block 640 -->

Figure 9x9x9 vert amélioré 3lutte illustration

<!-- Source EN PDF p.77, block 641 -->

La LUT 3D sur RK1109 est de 9x9x9, et les valeurs non enregistrées dans le tableau peuvent être obtenues par interpolation trilinéaire

<!-- Source EN PDF p.78, block 642 -->

### 4.3 Paramètres clés {#43-key-parameters}

<!-- Source EN PDF p.78, block 643 -->

Les paramètres sont listés dans le nœud lut3d_calib du fichier Json IQ, et les paramètres Json ne prennent effet qu'en mode automatique.

<!-- Source EN PDF p.78, block 644 -->

#### 4.3.1 Activer la sélection de la commande et du mode {#431-enable-control-and-mode-selection}

<!-- Source EN PDF p.78, block 645 -->

Sous le nœud commun

<!-- Source EN PDF p.78, block 646 -->

| Paramètre | Descriptif |
|---|---|
| activer | 3DLUT activer interrupteur, 1 signifie activer; La valeur est 0 ou 1 |
| wbgain_tolerance | Tolérance de la variation du gain de solde blanc 3DLUT : Lorsque la différence de la valeur statistique du gain de solde blanc est inférieure à ce seuil, le gain de solde blanc peut être considéré comme satisfaisant à l'état de stabilité de 3DLUT et la plage de valeurs est de 0,0-1 |
| gain_tolerance | Tolérance du gain d'exposition 3DLUT : lorsque la différence de la valeur statistique du gain d'exposition est inférieure à ce seuil, le gain d'exposition peut être considéré comme satisfaisant à l'état de stabilité de 3DLUT et la fourchette de valeurs est de 0,0-1 |

<!-- Source EN PDF p.78, block 647 -->

#### 4.3.2 Paramètres 3DLUT automatiques {#432-automatic-3dlut-parameters}

<!-- Source EN PDF p.78, block 648 -->

Sous le nœud ALut3D

<!-- Source EN PDF p.78, block 649 -->

| Paramètre | Descriptif |
|---|---|
| damp_en | 3DLUT switch lisse fonction, 1 signifie pour utiliser cette fonction; La valeur est 0 ou 1 |

<!-- Source EN PDF p.78, block 650 -->

##### 4.3.2.1 Paramètres 3DLUT {#4321-3dlut-parameters}

<!-- Source EN PDF p.78, block 651 -->

| Paramètre | Descriptif |
|---|---|
| Nom | 3DLUT Dénomination |
| awbGain | Le gain de balance blanche standard correspondant, généré par l'outil d'étalonnage, est supérieur à 0 |
| gain | La composante gain d'exposition de gain-alpha, décimale, valeur supérieure à 0 |
| alpha | gain-alpha de composant d'intensité 3DLUT, décimal, valeur supérieure à 0 |
| look_up_table_r | Tableau de recherche de canal R, plage de valeurs : [0,023] |
| look_up_table_g | Tableau de recherche de canal G, plage de valeurs : [0,0095] |
| look_up_table_b | Tableau de recherche de canal B, plage de valeurs : [0,023] |

<!-- Source EN PDF p.79, block 652 -->

### 4.4 Étalonnage et réglage 3DLUT {#44-3dlut-calibration-and-adjustment}

<!-- Source EN PDF p.79, block 653 -->

RKISP 3D-LutTool convertit le système de coordonnées cartésiennes A-B (canal couleur) en système de coordonnées polaires C (saturation)-H (hue) basé sur le modèle de couleur LAB, et l'entrée prend en charge le format jpg/bmp/png/yuv/nv12. Comme le montre la figure 4.4-2, la saturation O d'origine est 0, la saturation radiale vers l'extérieur augmente, et la flèche rouge tourne dans le sens contraire des aiguilles d'une montre pour changer la teinte. Le chapitre 2.6 de Rockchip_IQ_Tools_Guide_ISP2x_CN, « Outils 3D-LUT », introduit son interface et comment l'utiliser.

<!-- Source EN PDF p.79, block 654 -->

![Figure source en anglais, PDF p.79, #654](/docs/rockchip-isp30-color-optimization/assets/en-p79-figure1.webp)

* Chiffre source en anglais, PDF p.79, #654.*

<!-- Source EN PDF p.80, block 655 -->

![Figure source en anglais, PDF p.80, #655](/docs/rockchip-isp30-color-optimization/assets/en-p80-figure1.webp)

* Chiffre source en anglais, PDF p.80, #655.*

<!-- Source EN PDF p.80, block 656 -->

Figure 4.4-1 Saturation verte améliorée

<!-- Source EN PDF p.81, block 657 -->

![Figure source en anglais, PDF p.81, #657](/docs/rockchip-isp30-color-optimization/assets/en-p81-figure1.webp)

* Chiffre source en anglais, PDF p.81, #657.*

<!-- Source EN PDF p.82, block 658 -->

![Figure source en anglais, PDF p.82, #658](/docs/rockchip-isp30-color-optimization/assets/en-p82-figure1.webp)

* Chiffre source en anglais, PDF p.82, #658.*

<!-- Source EN PDF p.82, block 659 -->

Figure 4.4-2 Modifier la teinte rouge

<!-- Source EN PDF p.82, block 660 -->

#### 4.4.1 Étapes de réglage {#441-adjustment-steps}

<!-- Source EN PDF p.82, block 661 -->

1\. Recueillir des images, fermer le 3DLUT et ses postmodules (YNR/SHARP/CNR, etc.), afin de faciliter l'observation de l'apparition d'autres effets du 3DLUT, il est préférable de collecter des images yuv;

<!-- Source EN PDF p.82, block 662 -->

2\. Importer des images, veuillez vous référer à la description des « Outils 3D-LUT » dans la section 2.6 de Rockchip_IQ_Tools_Guide_ISP2x_CN;

<!-- Source EN PDF p.82, block 663 -->

3\. Maintenir l'équilibre blanc, cliquer avec le bouton droit sur l'origine centrale, et le point devient un carré à fixer avec succès;

<!-- Source EN PDF p.83, block 664 -->

4\. Cliquez sur le pixel pour le régler sur l'interface d'affichage de l'image de droite, qui sera affichée dans le système de coordonnées de gauche;

<!-- Source EN PDF p.83, block 665 -->

5\. Faites glisser la souris vers le point cible et notez que le point situé près du point du système de coordonnées doit être lissé;

<!-- Source EN PDF p.83, block 666 -->

6\. Après avoir généré les paramètres 3DLUT, appliquer les paramètres dans la scène colorée pour observer si les couleurs sont comme prévu.

<!-- Source EN PDF p.83, block 667 -->

##### 4.4.1.1 Remarque {#4411-note}

<!-- Source EN PDF p.83, block 668 -->

Une fois le prémodule 3DLUT effectué des ajustements, en particulier en ce qui concerne la couleur, le 3DLUT doit être réajusté.

<!-- Source EN PDF p.83, block 669 -->

##### 4.4.1.2 Cas {#4412-case}

<!-- Source EN PDF p.83, block 670 -->

Ajustez le tonus de votre visage :

<!-- Source EN PDF p.83, block 671 -->

(1) Sélectionnez la division Grille (8,12,16), plus la valeur est grande, plus la précision est élevée; Cliquez sur la zone de face sur l'interface d'affichage de l'image de droite pour localiser le système de coordonnées de gauche;

<!-- Source EN PDF p.83, block 672 -->

![Figure source anglaise, PDF p.83, #672](/docs/rockchip-isp30-color-optimization/assets/en-p83-figure1.webp)

* Chiffre source en anglais, PDF p.83, #672.*

<!-- Source EN PDF p.83, block 673 -->

(2) La couleur de la peau est vert jaunâtre, et il est nécessaire de déplacer l'ancre de la couleur de la peau vers la direction de la teinte rouge et de réduire la saturation, comme le montre le logo (1) (2) dans la figure; (3) Le logo a été légèrement ajusté pour lisser le traitement

<!-- Source EN PDF p.84, block 674 -->

![Figure source en anglais, PDF p.84, #674](/docs/rockchip-isp30-color-optimization/assets/en-p84-figure1.webp)

* Chiffre source en anglais, PDF p.84, #674.*

<!-- Source EN PDF p.84, block 675 -->

(3) Comparaison des effets:

<!-- Source EN PDF p.84, block 676 -->

![Figure source en anglais, PDF p.84, #676](/docs/rockchip-isp30-color-optimization/assets/en-p84-figure2.webp)

* Chiffre source en anglais, PDF p.84, #676.*

{% endraw %}
