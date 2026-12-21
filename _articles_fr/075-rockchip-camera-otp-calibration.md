---
title: 'Module de caméra Rockchip Étalonnage OTP: AWB, LSC, PDAF, API et formats de données'
description: Référence complète V1.0.34 pour AWB/LSC, Calibration et vérification de la carte Gain Map/DCC, toutes les API, sensor.ini, le code d'échantillon et les mises en page OTP.
translation_key: 075-rockchip-camera-otp-calibration
slug: 075-rockchip-camera-otp-calibration
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- Rockchip
- Appareil photo
- OTP
- PDAF
- AWB
- LSC
keywords: ArmSoM Caméra de puce à rockchip OTP AWB LSC PDAF
excerpt: Référence complète V1.0.34 pour AWB/LSC, Calibration et vérification de la carte Gain Map/DCC, toutes les API, sensor.ini, le code d'échantillon et les mises en page OTP.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Module de caméra Rockchip Étalonnage OTP: AWB, LSC, PDAF, API et formats de données

Cet article conserve entièrement l'organisme technique (PDF pp.9–47) de la source anglaise V1.0.34 de 47 pages. Aucun PDF chinois correspondant n'a été fourni. Le chinois et le russe traduisent pleinement la source anglaise; les trois articles utilisent des chiffres anglais-PDF originaux, y compris des étiquettes chinoises déjà présentes dans ces originaux. Codes, paramètres, identifiants, valeurs d'exemples et commentaires de code conservent le texte source; prose et légendes sont localisés.

La portée du chipset source est reproduite ci-dessous. Il ne spécifie ni une version unique du noyau ni des tableaux ArmSoM particuliers. Il s'agit d'une référence de plate-forme ArmSoM: vérifier le SoC réel, module, capteur, VCM/OIS, ISP, SDK/BSP, version d'étalonnage DLL/API, pilotes et la disposition OTP/EEPROM. Les exemples de modules sources ne sont pas des résultats de test ArmSoM. Aucune validation matérielle, calibrage, programmation ou opération de caméra n'a été effectuée.

** Risque opérationnel et mise en garde des sources :** La programmation OTP/EEPROM peut être irréversible ou écraser l'étalonnage du module. Vérifier d'abord le déroulement du travail du fabricant et la disposition de stockage cible. Plusieurs déclarations de source, déclarations de fonction et appels d'appendices diffèrent. L'annexe est un exemple de source, et non une garantie de compilabilité ou d'aptitude à la production. Les formules, adresses, largeurs de bits et ID conservent les valeurs de source; les constantes techniques n'ont pas été corrigées en silence.

| Portée du chipset source |
|---|
| RV1109 / RV1126 / RK356X / RK3588 |

Mises en garde et dossier de vérification :
[NOTES ÉDITORIALES](/docs/rockchip-camera-otp-calibration/EDITORIAL-NOTES.md). [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.9, block 0 -->

## 1 Processus d'étalonnage LSC et AB {#1-lscawb-calibration-process}

<!-- Source EN PDF p.9, block 1 -->

### 1.1 Système d ' étalonnage {#11-calibration-scheme}

<!-- Source EN PDF p.9, block 2 -->

1\. Environnement et équipement des sources lumineuses

<!-- Source EN PDF p.9, block 3 -->

D50 (5000K±100K) pour éviter les interférences de la lumière d'autres environnements.

<!-- Source EN PDF p.9, block 4 -->

Homogénéisateur ou boîte à lumière DNP qui satisfait à la source lumineuse ci-dessus, l'homogéniseur est représenté sur la figure suivante:

<!-- Source EN PDF p.9, block 5 -->

![Figure technique de la source anglaise, p.9](/docs/rockchip-camera-otp-calibration/assets/en-p09-figure1.webp)

* Chiffre technique de la source anglaise, PDF p.9.*

<!-- Source EN PDF p.9, block 6 -->

2\. Comment tirer

<!-- Source EN PDF p.9, block 7 -->

1\. Selon la situation actuelle, vous pouvez choisir l'une des deux méthodes suivantes
   1. Utiliser un homogéniseur : Placer le côté revêtu de l'homogéniseur face à la lentille près de l'horizontale, en maintenant la face finale du module, l'homogéniseur et le panneau source de lumière parallèle.
   2. Utiliser la boîte à lumière DNP : Placez le module 1-2cm devant le panneau d'éclairage DNP, en maintenant la face finale du module parallèle au panneau d'éclairage.
 2. Désactiver les fonctions telles que miroir/flip
 3. Sélectionnez la valeur d'exposition de sorte que la luminosité maximale (8bit) du canal G de l'image atteigne entre 160~180
 4. Utilisez cette exposition pour prendre une image brute et l'enregistrer

<!-- Source EN PDF p.9, block 8 -->

3\. étalonnage AWB

<!-- Source EN PDF p.9, block 9 -->

1\. Sélectionnez la zone centrale de l'image brute (20% de la longueur et de la largeur de chaque canal) et calculez les valeurs moyennes des canaux R, Gr, Gb et B

<!-- Source EN PDF p.9, block 10 -->

Gr_ave=Moyenne de GR du ROI - Niveau noir

<!-- Source EN PDF p.9, block 11 -->

Gb_ave=Gb moyenne du ROI - Niveau noir

<!-- Source EN PDF p.9, block 12 -->

R_ave = Moyenne rouge du ROI - Niveau noir

<!-- Source EN PDF p.9, block 13 -->

B_ave = Moyenne bleue du ROI - Niveau noir

<!-- Source EN PDF p.9, block 14 -->

2\. Calculer R/Gb et B/Gb et Gr/Gb

<!-- Source EN PDF p.9, block 15 -->

`R/Gb=R_ave/Gb_ave`

<!-- Source EN PDF p.9, block 16 -->

`B/Gb=B_ave/Gb_ave`

<!-- Source EN PDF p.10, block 17 -->

`Gr/Gb=Gr_ave/Gb_ave`

<!-- Source EN PDF p.10, block 18 -->

3\. Point fixe R/Gb, B/Gb et Gr/Gb à 10 bitsR/Gb_hex=R/Gb \* 1024

<!-- Source EN PDF p.10, block 19 -->

`B/Gb_hex=B/Gb * 1024`

<!-- Source EN PDF p.10, block 20 -->

`Gr/Gb_hex=Gr/Gb * 1024`

<!-- Source EN PDF p.10, block 21 -->

4\. étalonnage LSC

<!-- Source EN PDF p.10, block 22 -->

1\. Fixer la valeur cible pour le calcul de l'étalonnage à 70 %

<!-- Source EN PDF p.10, block 23 -->

2\. Calculer le gain de chacun des quatre canaux à 10 bits

<!-- Source EN PDF p.10, block 24 -->

### 1.2 Systèmes de contrôle {#12-control-schemes}

<!-- Source EN PDF p.10, block 25 -->

1\. Avant l'étalonnage LSC

<!-- Source EN PDF p.10, block 26 -->

1\. Norme d'ombrage Y :

<!-- Source EN PDF p.10, block 27 -->

`ROI = 1/5 Width * 1/5Height`

<!-- Source EN PDF p.10, block 28 -->

`YShading_Corner = Y_Corner/Y_Center`

<!-- Source EN PDF p.10, block 29 -->

`30% < YShading_Corner < 55%`

<!-- Source EN PDF p.10, block 30 -->

`Ydiffer = YShading_Corner_Max - YShading_Corner_Min < 7%`

<!-- Source EN PDF p.10, block 31 -->

2\. Norme de coloration :

<!-- Source EN PDF p.10, block 32 -->

Uniformité de l'ombrage des couleurs d'un module unique (contrôler la différence entre chaque bloc et le bloc central d'un seul module)

<!-- Source EN PDF p.10, block 33 -->

Cadre ROI: 1/5\*1/5 Calculer la différence entre les 24 blocs et le bloc central

<!-- Source EN PDF p.10, block 34 -->

`ROI = 1/5Width * 1/5Height`

<!-- Source EN PDF p.10, block 35 -->

`|(R/G_Corner)/(R/G_Center)-1| < 15%`

<!-- Source EN PDF p.10, block 36 -->

`|(B/G_Corner)/(B/G_Center)-1| < 15%`

<!-- Source EN PDF p.10, block 37 -->

2\. étalonnage LSC

<!-- Source EN PDF p.10, block 38 -->

Pour le problème d'asymétrie du vignetting autour des données RAW capturées en raison de problèmes de placement du module, le résultat de calibrage du paramètre de contrôle de carte est ajouté à l'interface lsc_otp_Calibrate (rapport par défaut=1,5);

<!-- Source EN PDF p.10, block 39 -->

Si le centre optique se déplace en raison de l'assemblage du module lui-même, le rapport peut être augmenté pour augmenter le taux de passage.

<!-- Source EN PDF p.10, block 40 -->

3\. Après étalonnage LSC

<!-- Source EN PDF p.10, block 41 -->

1\. Norme d'ombrage Y :

<!-- Source EN PDF p.10, block 42 -->

`ROI = 1/5 Width * 1/5Height`

<!-- Source EN PDF p.10, block 43 -->

`YShading_Corner = Y_Corner/Y_Center`

<!-- Source EN PDF p.10, block 44 -->

`Ydiffer = YShading_Corner_Max - YShading_Corner_Min < 5%`

<!-- Source EN PDF p.10, block 45 -->

2\. Norme de coloration :

<!-- Source EN PDF p.10, block 46 -->

Uniformité de l'ombrage des couleurs d'un module unique (contrôler la différence entre chaque bloc et le bloc central d'un seul module)

<!-- Source EN PDF p.10, block 47 -->

Cadre ROI: 1/5\*1/5 Calculer la différence entre les 24 blocs et le bloc central

<!-- Source EN PDF p.10, block 48 -->

`ROI = 1/5Width * 1/5Height`

<!-- Source EN PDF p.10, block 49 -->

`|(R/G_Corner)/(R/G_Center)-1| < 5%`

<!-- Source EN PDF p.11, block 50 -->

`|(B/G_Corner)/(B/G_Center)-1| < 5%`

<!-- Source EN PDF p.12, block 51 -->

## 2 Processus d'étalonnage PDAF {#2-pdaf-calibration-process}

<!-- Source EN PDF p.12, block 52 -->

L'étalonnage PDAF est divisé en deux parties : l'étalonnage de la carte de gain et l'étalonnage de la carte DCC, et le processus d'étalonnage est le suivant :

<!-- Source EN PDF p.12, block 53 -->

![Figure technique de la source anglaise, p.12](/docs/rockchip-camera-otp-calibration/assets/en-p12-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.12.*

<!-- Source EN PDF p.12, block 54 -->

### 2.1 Préparation avant étalonnage {#21-preparation-before-calibration}

<!-- Source EN PDF p.12, block 55 -->

1\. Préparation du module

<!-- Source EN PDF p.12, block 56 -->

(1) Détection de la saleté des lentilles

<!-- Source EN PDF p.12, block 57 -->

2) Détection VCM: linéarité d'essai, précision et stabilité de la position de la lentille

<!-- Source EN PDF p.12, block 58 -->

3) Correction de base de l ' AF:

<!-- Source EN PDF p.12, block 59 -->

Pour déterminer la relation entre DAC et la distance de mise au point----- étalonner la position du moteur de l'objectif module au focus Inf et Marco, enregistrer les valeurs correspondantes DAC_inf et Dac_marco, déterminer les DCC_LENS_BEGIN et DCC_LENS_END, et la distance d'objet correspondante lorsque le focus est le plus clair dans la position centrale du moteur est la distance de calibration DCC Map a.

<!-- Source EN PDF p.12, block 60 -->

La position centrale du moteur DAC = (DAC_INF + DAC_MACRO)/2 et la distance d'étalonnage correspondante a peuvent être déterminées en interrogeant la profondeur de la table de champ des lentilles. Premièrement, déterminer le déplacement de la lentille d'INF et de MACRO dans la profondeur de la table de champ des lentilles, calculer la distance médiane entre les deux, et trouver le déplacement de la lentille le plus proche de la distance moyenne de la table de champ, c'est-à-dire la position centrale du moteur et la distance A correspondant à l'objet. Par exemple, lorsque la distance de l'objet est infinie, le déplacement de la lentille correspondante est 0, et la distance de l'objet la plus proche est 10cm, et le déplacement de la lentille correspondante est -0.183, puis le déplacement de la lentille dans la position centrale du moteur est -0.0915, ce qui est le plus proche de -0.091, et la distance de calibrée de l'objet DCC Map correspondante a est 0,20 mètres.

<!-- Source EN PDF p.13, block 61 -->

| Distance objet (m) | Maj d'objectif (mm) | Champ lointain (m) | Près du terrain m) |
|---|---|---|---|
| INF | 0.000 | - | - |
| 10.0 | -0.002 | INF | 4.33 |
| 7.6 | -0.002 | 14417.449 | 3.81 |
| 5.0 | -0.004 | 14.511 | 3.02 |
| 4.0 | -0.004 | 8.406 | 2.63 |
| 3.0 | -0.006 | 4.941 | 2.15 |
| 2.0 | -0.009 | 2.71 | 1.59 |
| 1.9 | -0.009 | 2.53 | 1.52 |
| 1.8 | -0.010 | 2.35 | 1.46 |
| 1.7 | -0.010 | 2.19 | 1.39 |
| 1.6 | -0.011 | 2.02 | 1.32 |
| 1.5 | -0.012 | 1.87 | 1.25 |
| 1.4 | -0.013 | 1.71 | 1.18 |
| 1.3 | -0.014 | 1.57 | 1.11 |
| 1.2 | -0.015 | 1.42 | 1.04 |
| 1.1 | -0.016 | 1.28 | 0.96 |
| 1.0 | -0.018 | 1.15 | 0.88 |
| 0.9 | -0.020 | 1.02 | 0.81 |
| 0.8 | -0.022 | 0.89 | 0.72 |
| 0.7 | -0.025 | 0.77 | 0.64 |
| 0.6 | -0.029 | 0.65 | 0.56 |
| 0.5 | -0.035 | 0.53 | 0.47 |
| 0.45 | -0.039 | 0.478 | 0.425 |
| 0.40 | -0.044 | 0.422 | 0.380 |
| 0.35 | -0.051 | 0.366 | 0.335 |
| 0.30 | -0.059 | 0.312 | 0.289 |
| 0.25 | -0.071 | 0.258 | 0.242 |
| 0.20 | -0.091 | 0.202 | 0.192 |
| 0.15 | -0.120 | 0.153 | 0.147 |
| 0.14 | -0.129 | 0.142 | 0.138 |
| 0.13 | -0.140 | 0.132 | 0.128 |
| 0.12 | -0.152 | 0.122 | 0.118 |
| 0.11 | -0.166 | 0.111 | 0.109 |
| 0.10 | -0.183 | 0.101 | 0.099 |
| 0.09 | -0.205 | 0.091 | 0.089 |
| 0.08 | -0.232 | 0.081 | 0.079 |
| 0.07 | -0.267 | 0.071 | 0.069 |
| 0.06 | -0.315 | 0.060 | 0.060 |
| 0.05 | -0.383 | 0.050 | 0.050 |

<!-- Source EN PDF p.15, block 63 -->

| Article | Détail | Remarque |
|---|---|---|
| Tableau d'essai | Définition du fournisseur | Il est recommandé que les tableaux de vérification, les cartes diamantées, etc. aient des cartes d'essai avec un contraste élevé et une fréquence modérée |
| Essai de luminosité de l'éclairage de surface | Plus de 400Lux | L'imagerie ne devrait pas s'allumer |
| La distance entre le module et la carte d'essai | INF:2~5m Marco:10-20cm (voir la profondeur du tableau de champ pour plus de détails) | La distance INF simule la position téléphoto à l'aide d'un téléconvertisseur |
| Le module corrige la direction | Lorsque INF/MACRO est corrigé, l'axe optique du module est horizontal | Dans le cas de la VCM à boucle ouverte, seule la direction horizontale est corrigée et dans le cas de la VCM à boucle fermée, l'axe optique peut être corrigé vers le haut, noter que la direction de correction Inf/Macro est la même |
| Paramètres de gain | Même que AWB | Le gain numérique est fixé à 1, et le gain analogique (pD traditionnel ou 2x1OCL, encore une fois réglé à 1x; PD de Dual-photodiode, encore une fois réglé à 2x) |
| Paramètres du capteur | Désactiver les réglages tels que l'enlèvement du miroir/flip/OB/dead pixel dans le capteur |  |
| Exigences relatives à la luminosité de l'image | Même que AWB | Lorsqu'elle est affichée en taille réelle, la valeur de luminosité moyenne du canal TOP 10% G dans la zone ROI de 1/32W*1/32H au centre de l'écran est 800LSB (raw10), et la valeur moyenne du canal double pd G est 700LSB (raw10) |
| Nombre d'échantillons pour les essais d'erreur | Inspection de la portée : chaque module doit être inspecté avec précision : plus de 10pcs | Si le test échoue, la méthode de correction doit être modifiée pour rendre les résultats de correction de l'AF bien plus précis et presque précis. |

<!-- Source EN PDF p.15, block 64 -->

(4) Si le module est compatible avec OIS, la correction de l'appareil doit être effectuée avant l'étalonnage du lsc et du pdaf. Déplacez le moteur vers la position XY de référence pour vérifier que l'OIS est configuré. Cette étape générera des images de champ plat pour l'indexation LSC et PDAF;

<!-- Source EN PDF p.15, block 65 -->

(5) Complétez le niveau noir et la correction LSC, et si nécessaire, la courbure du champ peut être corrigée

<!-- Source EN PDF p.15, block 66 -->

2 , Réglages de l'AE de la modulation

<!-- Source EN PDF p.15, block 67 -->

(1) Réglage du module AE : le gain numérique est fixé à 1 ; Gain analogique (pD traditionnel ou 2x1OCL, encore une fois réglé à 1x ; PD de Dual-photodiode et encore une fois sont réglés à 2x pour empêcher la floraison des pixels)

<!-- Source EN PDF p.15, block 68 -->

<!-- Source EN PDF p.15, block 69 -->

(2) Temps d'exposition: Afin d'éviter le phénomène de floraison de charge dual-pd et la surexposition des pixels normaux (regular_pixel=dual_pd_l+dual_pd_r), ajuster le temps d'exposition pour faire la luminosité du canal G dans la zone centrale 700 (raw10) lors de l'affichage de la pleine dimension; Pour les types OCL et pare-salissure métallique, une luminosité du canal G de 800 (raw10) est garantie dans la zone centrale. Le capteur recommande que le temps d'exposition soit réglé sur un multiple entier de 10ms pour éviter toute interférence de fréquence.

<!-- Source EN PDF p.16, block 70 -->

### 2.2 Calibration de la carte des gains {#22-gain-map-calibration}

<!-- Source EN PDF p.16, block 71 -->

1 , Environnement et équipement de source lumineuse

<!-- Source EN PDF p.16, block 72 -->

D50 (5000K±100K) pour éviter les interférences de lumière dans d'autres environnements;

<!-- Source EN PDF p.16, block 73 -->

Boîte à lumière homogénéisante ou DNP qui répond à la source lumineuse ci-dessus, intégrant la sphère;

<!-- Source EN PDF p.16, block 74 -->

2 , Méthode de marquage

<!-- Source EN PDF p.16, block 75 -->

![Figure technique de la source anglaise, p.16](/docs/rockchip-camera-otp-calibration/assets/en-p16-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.16.*

<!-- Source EN PDF p.16, block 76 -->

  1. Placer le module devant la source lumineuse uniforme de surface, maintenir la face d'extrémité du module parallèle à la surface de la source lumineuse (par exemple la sphère d'intégration utilisée dans l'expérience, la valeur de luminosité du panneau est réglée à 6.6), et placer l'homogéniseur à l'extrémité avant de la lentille pour que la source lumineuse de surface remplisse l'image;
  2. Gain du capteur - pour les capteurs de type pare-salissure métallique et 2x1OCL, réglé à nouveau et dgain à 1x, à double pd, à nouveau réglé à 2x, dgain réglé à 1x, et temps d'exposition fixé à plusieurs de 10;
  3. Éteignez les paramètres tels que mirro/flip/OB dans le capteur
  4. La valeur de luminosité moyenne du canal TOP 10% G dans la zone ROI de 1/32W\*1/32H au centre de l'écran est 800LSB (raw10) ou 200LSB (raw8) lorsqu'elle est affichée en pleine taille. La valeur moyenne du canal double pd G est 700LSB (raw10) ou 175LSB (raw8);
  5. Allumez l'appareil photo pour s'échauffer pendant 3 minutes, déplacez le moteur vers la position centrale pour tirer 3 images RAW en rangée, d'abord vérifiez si le nombre de pixels morts dépasse la plage autorisée, si le nombre de pixels morts dépasse la plage autorisée, vous devez réduire la luminosité de l'image et de tirer à nouveau; Si la détection de pixels morts passe, les données d'image moyennes sont obtenues;

<!-- Source EN PDF p.16, block 77 -->

3 ,Calibré

<!-- Source EN PDF p.16, block 78 -->

Appeler pdaf_gainmap_calibration (...) La fonction génère les données de gainmap et obtient la taille de gainmap, qui est gainmap_width\*gainmap_height \*2 octets (y compris la gainmap gauche et la gainmap droite).

<!-- Source EN PDF p.16, block 79 -->

4 ,Vérification

<!-- Source EN PDF p.16, block 80 -->

1\. Assurez-vous que l'environnement de l'étape 2 est le même, prenez une image de test et entrez l'image de gainmap étalonnée et testez la fonction pdaf_gainmap_vertification (...), si le retour est 1, la vérification est réussie, et le gainmap étalonné est disponible; Si la valeur de retour est -1, il indique si le nombre de pixels morts dépasse la plage admissible, et vous devez réduire la luminosité de l'image et le rediffusion.

<!-- Source EN PDF p.16, block 81 -->

2\. Critères de validation

<!-- Source EN PDF p.16, block 82 -->

Si la différence entre le pixel gauche de la PD et le pixel droit de la PD corrigé par gainmap est inférieure à 5%, la vérification est réussie.

<!-- Source EN PDF p.17, block 83 -->

### 2.3 Calibration de la carte CDC {#23-dcc-map-calibration}

<!-- Source EN PDF p.17, block 84 -->

DCC (coefficient de conversion décapotable) représente la relation entre la position du moteur et les différences d'image gauche et droite, divise l'image en différentes régions, déplace le moteur en étapes égales, calcule la valeur pd à différentes positions et utilise la régression linéaire pour obtenir la valeur DCC de différentes régions ---DCCMAP

![Formule source, PDF p.17](/docs/rockchip-camera-otp-calibration/assets/en-p17-formula1.webp)

`DCC = Δlensposition[dac]/Δphasedisparity[pixel]`

<!-- Source EN PDF p.17, block 85 -->

![Figure technique de la source anglaise, p.17](/docs/rockchip-camera-otp-calibration/assets/en-p17-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.17.*

<!-- Source EN PDF p.17, block 86 -->

[facultatif]

<!-- Source EN PDF p.17, block 87 -->

Pour certains modules, le PD_OFFSET doit être étalonné. Par exemple, lorsque le moteur est DAC_0, on obtient un tracé flou de mise au point et on obtient le DAC de mise au point clair calculé = DAC_0 + PD \* DCC + PD_OFFSET \* DCC

<!-- Source EN PDF p.17, block 88 -->

1 , Environnement et équipement de source lumineuse

<!-- Source EN PDF p.17, block 89 -->

D50 (5000K±100K) pour éviter les interférences de la lumière d'autres environnements.

<!-- Source EN PDF p.17, block 90 -->

b) Boîte à lumière homogène en feuilles ou en DNP qui répond à la source lumineuse ci-dessus, intégrant la sphère, plaque standard en noir et blanc;

<!-- Source EN PDF p.17, block 91 -->

Plaque standard : La plaque standard est faite de feuille de film translucide personnalisée, et le motif est uniformément espacé bandes noires et blanches ou grilles en forme de diamant.

<!-- Source EN PDF p.17, block 92 -->

![Figure technique de la source anglaise, p.17](/docs/rockchip-camera-otp-calibration/assets/en-p17-figure2.webp)

* Chiffre technique tiré de la source anglaise, PDF p.17.*

<!-- Source EN PDF p.18, block 93 -->

![Chiffre technique tiré de la source anglaise, p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-figure2.webp)

* Chiffre technique tiré de la source anglaise, PDF p.18.*

<!-- Source EN PDF p.18, block 94 -->

![Chiffre technique tiré de la source anglaise, p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.18.*

<!-- Source EN PDF p.18, block 95 -->

La distance d ' étalonnage a est déterminée à l ' étape de correction de la base 2.1.1 AF

<!-- Source EN PDF p.18, block 96 -->

La largeur de la norme dépend de la valeur de l ' orifice de fonctionnement horizontal de la lentille et de la distance d ' étalonnage a, qui est recommandée

![Formule source, PDF p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-formula1.webp)

`S >= a * tan(FOV * pi/360) * 2/0.9`

<!-- Source EN PDF p.18, block 97 -->

La distance d'étalonnage est déterminée à l'étape de correction de la base 2.1.1 AF

<!-- Source EN PDF p.18, block 98 -->

La largeur de la norme dépend de la valeur de l ' orifice de fonctionnement horizontal de la lentille et de la distance d ' étalonnage a, qui est recommandée

![Formule source, PDF p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-formula2.webp)

`λ[mm] = (u[um]/1000) * raw_width/(6 * dccmap_width)`

![Formule source, PDF p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-formula3.webp)

`W[mm] = (a[mm] - f[mm])/f[mm] * λ[mm]`

<!-- Source EN PDF p.18, block 99 -->

Pour IMX258, le coefficient λ est recommandé à 0,11 et pour S5KJN1, le coefficient λ est recommandé à 0,088 ~ 0,099.

<!-- Source EN PDF p.18, block 100 -->

L'étalonnage de la DCC nécessite une personnalisation et un placement corrects du panneau standard, et la taille inappropriée des bandes, rotation ou déformation pendant le placement, et le sur-dimmage ou la surexposition de la luminosité entraînera la défaillance de l'étalonnage de la DCC, comme le montre la figure ci-dessous pour certains cas d'erreur.

<!-- Source EN PDF p.18, block 101 -->

![Chiffre technique tiré de la source anglaise, p.18](/assets/localized/figures/en/e5902edf7a3856f4578e.webp)

* Chiffre technique tiré de la source anglaise, PDF p.18.*

<!-- Source EN PDF p.18, block 102 -->

2 , Comment tirer

<!-- Source EN PDF p.19, block 103 -->

  1. Placer le film rayé devant la sphère d'intégration et placer le module devant la plaque standard vers le milieu de la mise au point, et la valeur de distance est déterminée par la correction de base à l'étape 2.1.1AF. La face de l'extrémité est maintenue parallèle à la plaque standard pour éviter la rotation, l'inclinaison et le torsion de la plaque standard, et pour s'assurer que la plaque standard est pleine d'images lors de la prise de vue;
  2. gain de capteur: pour les capteurs pare-salissures métalliques et 2x1OCL, réglé à nouveau et dgain à 1x, double capteur pd, encore à 2x, et dgain à 1x;
  3. Éteignez les réglages de l'enlèvement du pixel mirrô/flip/OB/mort dans le capteur;
  4. Exposition : S'assurer que la valeur moyenne du canal g du bloc blanc dans la zone ROI de 1/32w\*1/32h au centre de l'écran standard est de 800LSB (raw10) et 200LSB (raw8), et que la valeur moyenne du canal G dual pd est de 700LSB (raw10) ou 175LSB (raw8), de manière à éviter une luminosité insuffisante ou une surexposition affectant la précision d'étalonnage de la CDC; Pour les capteurs de pare-soleil métalliques, s'assurer que les pixels non blindés ne sont pas surexposés.
  5. Déplacer le moteur de DCC_LENS_BEGIN vers DCC_LENS_END à des intervalles d'échantillonnage de DCC_LENS_INTERVAL et prendre trois images RAW après que le moteur se stabilise à chaque fois pour obtenir les données d'image moyennes de chaque position (p. ex. pendant l'expérience, le code a été déplacé de 0 à 64 à 8 intervalles, et un total de 9 positions ont été prises, et 27 images ont été prises

<!-- Source EN PDF p.19, block 104 -->

3 , Démarquer

<!-- Source EN PDF p.19, block 105 -->

Entrez les paramètres de gainmap, de position du moteur et de l'image moyenne pour chaque position étalonnée dans la section 2.1 dans la fonction pdaf_dccmap_calibration (...) pour obtenir les données dccmap et obtenir la taille de la dccmap,

<!-- Source EN PDF p.19, block 106 -->

<!-- Source EN PDF p.19, block 107 -->

la taille est dccmap _width\*dccmap _height \*2 octets (si l'étalonnage PD_OFFSET est sélectionné, la taille de la valeur est de 2octets en même temps DCC_RSQ_THRESHOLD); Si le nombre de blocs qui ne satisfont pas au seuil de linéarité est supérieur à un certain nombre, l'étalonnage échoue, et vous devez vérifier si les données d'entrée sont incorrectes, ajuster l'environnement d'étalonnage et tirer à nouveau.

<!-- Source EN PDF p.19, block 108 -->

4 ,Vérifier

<!-- Source EN PDF p.19, block 109 -->

Cette étape a pour but de vérifier que la carte dccmap étalonnée est correcte. Le processus de vérification est représenté dans la figure suivante :

<!-- Source EN PDF p.19, block 110 -->

![Figure technique de la source anglaise, p.19](/assets/localized/figures/en/9741ec641a6f47018c06.webp)

* Chiffre technique tiré de la source anglaise, PDF p.19.*

<!-- Source EN PDF p.19, block 111 -->

1\. L'environnement d'éclairage de la prise de vue des données de vérification est le même que celui de l'environnement d'étalonnage DCCmap, et la surface de la lentille est parallèle à la plaque standard pour s'assurer que l'image est remplie avec le motif de la plaque standard pendant la prise de vue.

<!-- Source EN PDF p.19, block 112 -->

2\. Allumez la caméra pour s'échauffer pendant 3 minutes, et ajustez le moteur à une position floue d'image DAC0,

![Formule source, PDF p.19](/docs/rockchip-camera-otp-calibration/assets/en-p19-formula1.webp)

`DAC0 ∈ (DACinf + 0.2 * abs(DACinf - DACmacro), DACinf + 0.8 * abs(DACinf - DACmacro)]`

<!-- Source EN PDF p.20, block 113 -->

Après stabilisation du moteur, trois images brutes sont capturées, les données d'image moyennes sont obtenues, et les informations de position actuelles du moteur DAC0, les données d'image moyennes, et la gainemap étalonnée et dccmap sont entrées dans la fonction pdaf_dccmap_vertification() et la position de mise au point idéale DAC1 de l'image au flou de mise au point est calculée;

<!-- Source EN PDF p.20, block 114 -->

3\. Ensuite, déplacer le moteur vers DAC1 et capturer cinq images dans tolerance_factor\*abs(DACinf-DACmacro)+Δ (ex. Δ=2) avant et après DAC1, tolerance_factor la plage de tolérance pendant la vérification, et la plage d'erreur est différente pour différents types de capteurs (ex.: 5 %, 10 %, 20 %).

<!-- Source EN PDF p.20, block 115 -->

Déplacer le moteur de la position 1 à la position 5 pendant la vérification, et les cinq positions sont (par exemple tolerance_factor=10%, Δ=2)

<!-- Source EN PDF p.20, block 116 -->

4.

| Sommaire | Fonction |
|---|---|
| 1 | DAC1-10% *abs(DACinf-DACmacro)-Δ |
| 2 | DAC1-10% *abs(DACinf-DACmacro) |
| 3 | DAC1 |
| 4 | DAC1+10% *abs(DACinf-DACmacro) |
| 5 | DAC1+10% *abs(DACinf-DACmacro)+Δ |

<!-- Source EN PDF p.20, block 118 -->

5\. Passez cinq graphiques dans la fonction pdaf_calc_sharpness (...) Calculez la netteté de la zone du centre d'image DCC_PERCENT_ROI_W\* DCC_PERCENT_ROI_H (par exemple 30%\* 30%), et jugez s'il y a un pic, et si oui, la vérification est réussie; Si la vérification échoue, zoomez sur la plage de tolerance_factor et Δ (par exemple Δ de 2 à 5), réacquirez 5 images et répétez l'étape 4. Il est préférable de choisir un canal avec moins de pixels PD pour calculer la définition.

<!-- Source EN PDF p.20, block 119 -->

![Figure technique de la source anglaise, p.20](/assets/localized/figures/en/41f726579bebc14d6b65.webp)

* Chiffre technique tiré de la source anglaise, PDF p.20.*

<!-- Source EN PDF p.21, block 120 -->

## 3 Système d ' étalonnage {#3-calibration-scheme}

<!-- Source EN PDF p.21, block 121 -->

Les modules calibrés comprennent AWB (Auto White Balance), LSC (Lens Shading Correction) et PDAF (Phase Detection Autofocus).

<!-- Source EN PDF p.21, block 122 -->

### 3.1 Étalonnage AWB {#31-awb-calibration}

<!-- Source EN PDF p.21, block 123 -->

Description des fonctions

<!-- Source EN PDF p.21, block 124 -->

Cette fonction est utilisée pour calculer le R/G,B/G Gr/Gb du ROI dans une image brute.

<!-- Source EN PDF p.21, block 125 -->

-Prototype de fonction

<!-- Source EN PDF p.21, block 126 -->

```text
bool awb_otp_Calibrate(uint16_t* RawAddr, int width, int height, int roiw,
                       int roih, int bits, int bayer, int blc_r, int blc_gr,
                       int blc_gb, int blc_b, uint16_t* R, uint16_t* Gr,
                       uint16_t*Gb, uint16_t* B, uint16_t* R_G, uint16_t* B_G,
                       uint16_t* Gr_Gb)
```

<!-- Source EN PDF p.21, block 127 -->

-Entrer des informations

<!-- Source EN PDF p.21, block 128 -->

| Nom du paramètre | Descriptif |
|---|---|
| Additif brut | Les données d'image brutes capturées par le module actuel dans la ligne de production |
| largeur | La largeur de l'image brute est |
| hauteur | La hauteur de l'image brute |
| bits | Le nombre de bits par pixel. 10 bits = 10 |
| ROUW | La réciproque du rapport de la largeur de la région du ROI à la largeur de l'image |
| ROUH | La réciproque du rapport entre la hauteur de la zone de ROI et la hauteur de l'image |
| baissier | Mode Bayer pour images brutes. BGGR=0, GBRG=1,GRBG=2, RGGB=3 |
| blc_r | Chaîne R BLC |
| blc_gr | Chaîne G BLC |
| blc_gb | Chaîne Gb BLC |
| blc_b | B-canal BLC |

<!-- Source EN PDF p.21, block 129 -->

- Information sur les sorties

<!-- Source EN PDF p.22, block 130 -->

| Nom du paramètre | Descriptif |
|---|---|
| R | Moyenne de la chaîne R |
| Gr | ROI région Gr canal moyen |
| Gb | Région du ROI Moyenne du canal Gb |
| B | Moyenne de la région du ROI |
| R_G | Rapport entre la valeur moyenne du canal R et la valeur moyenne du canal Gb dans la région ROI *1024 |
| B_G | Le rapport entre la valeur moyenne du canal B et la valeur moyenne du canal Gb dans la région ROI *1024 |
| Gr_Gb | Le rapport entre la valeur moyenne du canal Gr et la valeur moyenne du canal Gb dans la région ROI *1024 |

<!-- Source EN PDF p.22, block 131 -->

Valeur de retour

<!-- Source EN PDF p.22, block 132 -->

=0:Le paramètre est incorrect

<!-- Source EN PDF p.22, block 133 -->

=1:Le calibrage a été réussi

<!-- Source EN PDF p.22, block 134 -->

### 3.2 Étalonnage LSC {#32-lsc-calibration}

<!-- Source EN PDF p.22, block 135 -->

#### 3.2.1 Étalonnage LSC {#321-lsc-calibration}

<!-- Source EN PDF p.22, block 136 -->

Description de la caractéristique

<!-- Source EN PDF p.22, block 137 -->

Cette fonction est utilisée pour calculer le gain de chaque canal de l'image brute.

<!-- Source EN PDF p.22, block 138 -->

-Prototypes de fonctionnement

<!-- Source EN PDF p.22, block 139 -->

```text
bool lsc_otp_Calibrate(int vig,uint16_t* RawAddr, int width, int height,
                       int bits, int bayer, int blc_r, int blc_gr,
                       int blc_gb, int blc_b, float ratio, uint16_t* lsc_otp)
```

<!-- Source EN PDF p.22, block 140 -->

-Entrez vos informations

<!-- Source EN PDF p.23, block 141 -->

| Nom du paramètre | Descriptif |
|---|---|
| vig | Force de correction LSC, par défaut vig=70 (%) |
| Additif brut | Données d'image brutes capturées par le module actuel sur la ligne de production |
| largeur | La largeur de l'image brute |
| hauteur | La hauteur de l'image brute |
| bits | Le nombre de bits par pixel. 10 bits = 10 |
| baissier | Mode Bayer pour images brutes. BGGR=0, GBRG=1,GRBG=2, RGGB=3 |
| blc_r | Chaîne R BLC |
| blc_gr | Chaîne G BLC |
| blc_gb | Chaîne Gb BLC |
| blc_b | B canal BLC |
| Taux | Seuil pour mesurer si l'angle de vignette environnante est symétrique, rapport de valeur recommandé = 1,5 |

<!-- Source EN PDF p.23, block 142 -->

- Information sur les sorties

<!-- Source EN PDF p.23, block 143 -->

| Nom du paramètre | Descriptif |
|---|---|
| lsc_otp | Gain de la chaîne LSC : ● gain de canal R(17 * 17) ● gain de canal Gr(17 * 17) ● gain de canal Gb(17 * 17) ● gain de canal B(17 * 17) |

<!-- Source EN PDF p.23, block 144 -->

Valeur de retour

<!-- Source EN PDF p.23, block 145 -->

=0:Les données d'étalonnage de la CSL sont anormales et le vignetage est anormal

<!-- Source EN PDF p.23, block 146 -->

=1: l'étalonnage a été réussi

<!-- Source EN PDF p.23, block 147 -->

#### 3.2.2 Validation du CSL {#322-lsc-validation}

<!-- Source EN PDF p.23, block 148 -->

Description de la caractéristique

<!-- Source EN PDF p.23, block 149 -->

Cette fonction est utilisée pour vérifier les résultats de l'étalonnage LSC.

<!-- Source EN PDF p.23, block 150 -->

-Prototypes de fonctionnement

<!-- Source EN PDF p.24, block 151 -->

```text
bool lsc_otp_verify(uint16_t *RawAddr, int width, int height, int bits,
                    int bayer, int blc_r, int blc_gr, int blc_gb,
                    int blc_b, uint16_t *lsc_otp, int Ydiffer_down,
                    int Ydiffer_up, int ColorShading_down,
                    int ColorShading_up, float *fYdiffer,
                    float *fRGCorner,float *fBGCorner)
```

<!-- Source EN PDF p.24, block 152 -->

-Entrez vos informations

<!-- Source EN PDF p.24, block 153 -->

| Le nom du paramètre | Descriptif |
|---|---|
| Additif brut | Données d'image brutes capturées par le module actuel sur la ligne de production |
| largeur | La largeur de l'image brute |
| hauteur | La hauteur de l'image brute |
| bits | Le nombre de bits par pixel. 10 bits = 10 |
| baissier | Mode Bayer pour images brutes. BGGR=0, GBRG=1,GRBG=2, RGGB=3 |
| blc_r | Chaîne R BLC |
| blc_gr | Chaîne G BLC |
| blc_gb | Chaîne Gb BLC |
| blc_b | B canal BLC |
| lsc_otp | La sortie lsc_otp est calculée par la lsc_otp_Calibrate |
| Ydiffer_down | Indicateur de contrôle étalonné YShading_Corner_Max - la limite inférieure de la YShading_Corner_Min, sous forme de pourcentage |
| Ydiffer_up | Indicateur de contrôle étalonné YShading_Corner_Max - La limite supérieure de la YShading_Corner_Min, sous forme de pourcentage |
| ColorShading_down | La limite inférieure de l'indicateur de contrôle étalonné &#124; (R/G_Corner)/(R/G_Center)-1&#124;=&#124;(B/G_Corner)/(B/G_Center)-1&#124;, sous forme de pourcentage |
| ColorShading_up | La limite supérieure de l'indicateur de contrôle étalonné &#124; (R/G_Corner)/(R/G_Center)-1&#124;=&#124;(B/G_Corner)/(B/G_Center)-1&#124;, sous forme de pourcentage |

<!-- Source EN PDF p.24, block 154 -->

Informations sur les résultats

<!-- Source EN PDF p.25, block 155 -->

| Le nom du paramètre | Descriptif |
|---|---|
| fYdiffer | La valeur de YShading_Corner_Max - YShading_Corner_Min |
| fRGCorner | La valeur de chaque bloc &#124;(R/G_Corner)/(R/G_Center)-1&#124;, soit un total de 5 x 5 blocs |
| fBGCorner | La valeur de chaque bloc&#124;(B/G_Corner)/(B/G_Center)-1&#124;, soit un total de 5 x 5 blocs |

<!-- Source EN PDF p.25, block 156 -->

Valeur de retour

<!-- Source EN PDF p.25, block 157 -->

=0:Si les indicateurs de contrôle étalonnés ne sont pas satisfaits, la vérification échoue

<!-- Source EN PDF p.25, block 158 -->

=1:Vérification réussie

<!-- Source EN PDF p.26, block 159 -->

### 3.3 Étalonnage PDAF {#33-pdaf-calibration}

<!-- Source EN PDF p.26, block 160 -->

#### 3.3.1 Obtenir la configuration du capteur {#331-get-sensor-config}

<!-- Source EN PDF p.26, block 161 -->

Description de la caractéristique

<!-- Source EN PDF p.26, block 162 -->

Configurez le fichier sensor.ini et obtenez des informations sur le capteur PD à partir du fichier sensor.ini.

<!-- Source EN PDF p.26, block 163 -->

-Configurer le contenu

<!-- Source EN PDF p.26, block 164 -->

[configuration du capteur]

<!-- Source EN PDF p.27, block 165 -->

| Mots clés | Descriptif |
|---|---|
| RAW_WIDTH | largeur d'image brute |
| RAW_HEIGHT | Hauteur de l'image brute |
| RAW_BITS | largeur du bit de la valeur du pixel |
| RAW_BLACK_LEVEL | valeur de niveau noir |
| RAW_BAYER_PATTERN | image brute bayer modèle. Les données de la base de données sont disponibles sur le site internet de l'Agence. |
| SENSOR_TYPE | 0:shieldPD ou 1x2OCL 1: horizon et vertical (LR&TB) 2: réservé3:réservé |
| PD_DUAL_MODE | 0:non-dual 1:dual PD |
| PD_BINNING_TYPE | calibrage avec le bac PD 0:OFF 1:ON |
| MIPI_MIX_MODE | 0:données ne contient que des données brutes ou des données pd 1:données contiennent à la fois des données brutes et des données pd, utiles seulement lorsque PD_DUAL_MODE=1 |
| PD_OFFSET_X | x décalage du bloc PD |
| PD_OFFSET_Y | y offset du bloc PD |
| PD_PITCH_X | x hauteur du bloc PD |
| PD_PITCH_Y | y pas de bloc PD |
| PD_DENSITY_X | x intervalle de 1 paire de pixel L/R PD |
| PD_DENSITY_Y | y intervalle de 1 paire de pixel L/R PD |
| PD_BLOCK_NUM_X | Nombre total de blocs PD dans la direction x |
| PD_BLOCK_NUM_Y | Nombre total de blocs PD dans la direction y |
| CALB_S_LEVEL | Niveau de saturation , par défaut est 100 |
| CALB_S_CNT | Nombre de saturation , par défaut est 10 |
| PD_POS_L | la position du pixel L PD dans un bloc PD |
| PD_POS_R | la position du pixel R PD dans un bloc PD |

<!-- Source EN PDF p.27, block 166 -->

Double type

<!-- Source EN PDF p.27, block 167 -->

[configuration du capteur]

<!-- Source EN PDF p.28, block 168 -->

| Mots clés | Descriptif |
|---|---|
| RAW_WIDTH | largeur d'image brute |
| RAW_HEIGHT | Hauteur de l'image brute |
| LR_WIDTH | Largeur de l'image pd |
| LR_HEIGHT | Hauteur de l'image pd |
| RAW_BITS | largeur du bit de la valeur du pixel |
| RAW_BLACK_LEVEL | valeur de niveau noir |
| RAW_BAYER_PATTERN | image brute bayer modèle. Les données de la base de données sont disponibles sur le site internet de l'Agence. |
| SENSOR_TYPE | 0:shieldPD ou 1x2OCL 1: horizon et vertical (LR&TB) 2:reseved 3:réservé |
| PD_DUAL_MODE | 0:non-dual 1:dual PD |
| PD_BINNING_TYPE | calibrage avec le bac PD 0:OFF 1:ON |
| MIPI_MIX_MODE | 0:données ne contient que des données brutes ou des données pd 1:données contiennent à la fois des données brutes et des données pd, utiles seulement lorsque PD_DUAL_MODE=1 |
| PD_OFFSET_X | x décalage du bloc PD |
| PD_OFFSET_Y | y offset du bloc PD |
| PD_PITCH_X | x hauteur du bloc PD |
| PD_PITCH_Y | y pas de bloc PD |
| PD_DENSITY_X | x intervalle de 1 paire de pixel L/R PD |
| PD_DENSITY_Y | y intervalle de 1 paire de pixel L/R PD |
| PD_BLOCK_NUM_X | Nombre total de blocs PD dans la direction x |
| PD_BLOCK_NUM_Y | Nombre total de blocs PD dans la direction y |
| CALB_S_LEVEL | Niveau de saturation , par défaut est 100 |
| CALB_S_CNT | Nombre de saturation , par défaut est 10 |
| PD_POS_L | la position du pixel L PD dans un bloc PD |
| PD_POS_R | la position du pixel R PD dans un bloc PD |

<!-- Source EN PDF p.28, block 169 -->

[Gainmap_Calib]

<!-- Source EN PDF p.29, block 170 -->

| Mots clés | Descriptif |
|---|---|
| GAINMAP_BLKSZ_W | la largeur d'un bloc de gainmap |
| GAINMAP_BLKSZ_H | la hauteur d'un bloc de gainmap |
| GAIN_CALIB_INPUT_MAX | Niveau d'image brut d'entrée-max :920(raw10) |
| GAIN_CALIB_INPUT_MIN | Niveau d'image brut-min :800(raw10) |
| GAIN_VERIFY_DIFF_MAX | L/R après le niveau de différence de gain(5%*1024) |
| CROSS_VER | d'autres imgs vérifier gainmap |

<!-- Source EN PDF p.29, block 171 -->

[DCCmap_Calib]

<!-- Source EN PDF p.29, block 172 -->

| Mots clés | Descriptif |
|---|---|
| DCCMAP_BLKSZ_W | la largeur d'un bloc de dccmap |
| DCCMAP_BLKSZ_H | la hauteur d'un bloc de dccmap |
| DCC_CALIBRATE_MODE | le mode de calibrage de dcc, par défaut est 1 |
| DCC_LENS_BEGIN | la position de départ du code pour le prélèvement |
| DCC_LENS_END | la position finale du code pour le prélèvement |
| DCC_LENS_INTERVAL | l'intervalle de prélèvement du code |
| DCC_RSQ_THRESHOLD | le seuil de la matrice rsq |
| DCC_BORDER_RSQ_THRESHOLD | le seuil de la matrice de bordure rsq |
| DCC_BAD_RSQ_NUM_RATIO | le rapport du nombre de mauvais rsq matrice |
| DCC_CALIB_INPUT_MAX | Niveau d'image brut d'entrée-max :640(raw10)ou160(raw8) |
| DCC_CALIB_INPUT_MIN | Niveau d'image brut-min :340(raw10)ou85(raw8) |
| DCC_CALIB_PD_RANGE | Rayon de recherche de disparité de pixels |
| DCC_VERIFY_CAF_DIFF_MAX | Seuil (%)fo plage de DAC |
| DCC_VERIFY_CAF_DIFF_DET | delta(DAC) pour la gamme DAC |
| CALIB_TARGET_PEAK_OFFSET_LOG | Enregistrer les informations de pic fv sur PDAFFVLog.txt.1:ON,0:OFF |
| CALIB_TARGET_PEAK_OFFSET | Décompense de la cible PD dans la valeur par défaut des critères de pic fv :0 |
| DCC_PERCENT_ROI_W | la largeur du chemin de l'image d'essai; |
| DCC_PERCENT_ROI_H | Hauteur du roi de l ' image d ' essai |
| DCC_SHARPNESS_MODE | le mode de netteté calcique, par défaut est 1 |
| DCC_SHARPNESS_CHL | le canal de netteté calcique,0:origine brute;1:rouge,2:vert(par défaut),3:bleu,4:démosaïque |

<!-- Source EN PDF p.30, block 173 -->

[params facultatifs]

<!-- Source EN PDF p.30, block 174 -->

| Mots clés | Descriptif |
|---|---|
| QUALITY_VERIFY_ENABLE | permettre un essai de qualité sur l'étalonnage gainmap |
| QUALTI_LRDiff_L_MIN | L/R Critères de différence(bloc1,2,3) |
| QUALTI_LRDiff_L_MAX | L/R Critères de différence(bloc1,2,3) |
| QUALTI_LRDiff_C_MIN | L/R Critères de différence(bloc4,5.6) |
| QUALTI_LRDiff_C_MAX | L/R Critères de différence(bloc4,5.6) |
| QUALTI_LRDiff_R_MIN | L/R Critères de différence(bloc7,8,9) |
| QUALTI_LRDiff_R_MAX | L/R Critères de différence(bloc7,8,9) |
| QUALITY_SENSITIVITY_MIN | critieria de sensibilité |

<!-- Source EN PDF p.30, block 175 -->

-Exemple

<!-- Source EN PDF p.30, block 176 -->

Prenez la distribution de pd pixel IMX258 comme exemple, comme indiqué dans la figure suivante:

<!-- Source EN PDF p.30, block 177 -->

![Figure technique de la source anglaise, p.30](/docs/rockchip-camera-otp-calibration/assets/en-p30-figure1.webp)

* Chiffre technique de la source anglaise, PDF p.30.*

<!-- Source EN PDF p.30, block 178 -->

Selon les informations sur la figure, le contenu du fichier sensor.ini est le suivant:

<!-- Source EN PDF p.30, block 179 -->

```text
[sensor config]
RAW_WIDTH =4208
RAW_HEIGHT =3120
RAW_BITS =12
RAW_BLACK_LEVEL =64
RAW_BAYER_PATTERN =0
SENSOR_TYPE=0
PD_DUAL_MODE=0
PD_BINNING_TYPE=0
PD_OFFSET_X =24
PD_OFFSET_Y =24
PD_PITCH_X =32
PD_PITCH_Y =32
PD_DENSITY_X =16
PD_DENSITY_Y =16
PD_BLOCK_NUM_X =130
PD_BLOCK_NUM_Y =96
CALB_S_LEVEL=1000
CALB_S_CNT=10
PD_POS_L=
[26 29]
[42 29]
[33 48]
[49 48]; #end with a ";"
PD_POS_R=
[25 32]
[41 32]
[34 45]
[50 45]; #end with a ";"
[Gainmap_Calib]
GAINMAP_BLKSZ_W=16
GAINMAP_BLKSZ_H=16
GAIN_CALIB_INPUT_MAX=920
GAIN_CALIB_INPUT_MIN=800
GAIN_VERIFY_DIFF_MAX=5
CROSS_VER=1
[DCCmap_Calib]
DCCMAP_BLKSZ_W=32
DCCMAP_BLKSZ_H=32
DCC_CALIBRATE_MODE=1
DCC_LENS_BEGIN=0
DCC_LENS_END=64
DCC_LENS_INTERVAL=8
DCC_RSQ_THRESHOLD=0.985
DCC_BORDER_RSQ_THRESHOLD=0.97
DCC_BAD_RSQ_NUM_RATIO=0.05
DCC_CALIB_INPUT_MAX=640
DCC_CALIB_INPUT_MIN=340
DCC_VERIFY_CAF_DIFF_MAX=10
DCC_VERIFY_CAF_DIFF_DET=2
CALIB_TARGET_PEAK_OFFSET_LOG=0
CALIB_TARGET_PEAK_OFFSET=0
DCC_PERCENT_ROI_W=0.4
DCC_PERCENT_ROI_H=0.4
DCC_SHARPNESS_MODE=1
DCC_SHARPNESS_CHL=1
[optional params]
QUALITY_VERIFY_ENABLE=1
QUALTI_LRDiff_L_MIN=0.4
QUALTI_LRDiff_L_MAX=2.5
QUALTI_LRDiff_C_MIN=0.55
QUALTI_LRDiff_C_MAX=1.8
QUALTI_LRDiff_R_MIN=0.4
QUALTI_LRDiff_R_MAX=2.5
QUALITY_SENSITIVITY_MIN=0.45
```

<!-- Source EN PDF p.32, block 183 -->

-Prototypes de fonctionnement

<!-- Source EN PDF p.32, block 184 -->

```text
bool pdaf_initial(char* filename, sensor_cfg* psensor_cfg)
```

<!-- Source EN PDF p.32, block 185 -->

Informations sur les rejets

<!-- Source EN PDF p.32, block 186 -->

| Nom du paramètre | Descriptif |
|---|---|
| nom du fichier | Le chemin complet du fichier sensor.ini |

<!-- Source EN PDF p.32, block 187 -->

Informations sur les résultats

<!-- Source EN PDF p.32, block 188 -->

| Nom du paramètre | Descriptif |
|---|---|
| psensor_cfg | Un pointeur de structure qui stocke le contenu du fichier sensor.ini |

<!-- Source EN PDF p.32, block 189 -->

Valeur de retour

<!-- Source EN PDF p.32, block 190 -->

=0: Impossible d'obtenir sensor.ini

<!-- Source EN PDF p.32, block 191 -->

=1:Get sensor.ini avec succès

<!-- Source EN PDF p.32, block 192 -->

#### 3.3.2 Calibrage de la carte des gains {#332-gain-map-calibration}

<!-- Source EN PDF p.32, block 193 -->

Description de la caractéristique

<!-- Source EN PDF p.32, block 194 -->

Cette fonction est utilisée pour l'indexation des cartes de gains PDAF.

<!-- Source EN PDF p.32, block 195 -->

-Prototypes de fonctionnement

<!-- Source EN PDF p.32, block 196 -->

```text
bool pdaf_gainmap_calibration(uint16_t *RawAddr, sensor_cfg* psensor_cfg,
                              uint16_t *gainmap_lut,int* gainmap_width,
                              int* gainmap_height)
```

<!-- Source EN PDF p.32, block 197 -->

Informations sur les rejets

<!-- Source EN PDF p.32, block 198 -->

| Nom du paramètre | Descriptif |
|---|---|
| Additif brut | Données d'image brutes capturées par le module actuel sur la ligne de production |
| psensor_cfg | Un pointeur de structure qui stocke le contenu du fichier sensor.ini |

<!-- Source EN PDF p.32, block 199 -->

Informations sur les résultats

<!-- Source EN PDF p.33, block 200 -->

| Nom du paramètre | Descriptif |
|---|---|
| gainmap_lut | Carte des gains calibrés |
| gainmap_width | La largeur de la carte des gains indexés |
| gainmap_height | Le haut de la carte de gain obtenue par calibrage |

<!-- Source EN PDF p.33, block 201 -->

Valeur de retour

<!-- Source EN PDF p.33, block 202 -->

=0:Le paramètre est incorrect

<!-- Source EN PDF p.33, block 203 -->

=1:Calibration réussie

<!-- Source EN PDF p.33, block 204 -->

#### 3.3.3 Validation de la carte des gains {#333-gain-map-validation}

<!-- Source EN PDF p.33, block 205 -->

Description de la caractéristique

<!-- Source EN PDF p.33, block 206 -->

Cette fonction sert à vérifier si la carte de gain étalonnée répond aux exigences.

<!-- Source EN PDF p.33, block 207 -->

-Prototypes de fonctionnement

<!-- Source EN PDF p.33, block 208 -->

```text
bool pdaf_gainmap_vertification(uint16_t *RawAddr, sensor_cfg* psensor_cfg,
                                uint16_t *gainmap_lut)
```

<!-- Source EN PDF p.33, block 209 -->

Informations sur les rejets

<!-- Source EN PDF p.33, block 210 -->

| Nom du paramètre | Descriptif |
|---|---|
| Additif brut | Données d'image brutes capturées par le module actuel sur la ligne de production |
| psensor_cfg | Un pointeur de structure qui stocke le contenu du fichier sensor.ini |
| gainmap_lut | La carte de gain obtenue par l'indice pdaf_gainmap_calibration |

<!-- Source EN PDF p.33, block 211 -->

Valeur de retour

<!-- Source EN PDF p.33, block 212 -->

=0:La validation a échoué, et la carte de gain utilisée pour la validation ne répondait pas aux exigences.

<!-- Source EN PDF p.33, block 213 -->

=1:Vérification réussie

<!-- Source EN PDF p.33, block 214 -->

#### 3.3.4 Étalonnage de la carte CDC {#334-dcc-map-calibration}

<!-- Source EN PDF p.33, block 215 -->

Description de la caractéristique

<!-- Source EN PDF p.33, block 216 -->

Cette fonction est utilisée pour l'étalonnage du PDAF DCC MAP.

<!-- Source EN PDF p.33, block 217 -->

-Prototypes de fonctionnement

<!-- Source EN PDF p.33, block 218 -->

```text
bool pdaf_dccmap_calibration(uint16_t *RawAddrAll , sensor_cfg* psensor_cfg,
                             uint16_t *gainmap_lut, uint16_t *dccmap_lut,
                             int* dccmap_width,int* dccmap_height,
                             uint8_t* dccSign,wchar_t*pd_offset)
```

<!-- Source EN PDF p.34, block 219 -->

Informations sur les rejets

<!-- Source EN PDF p.34, block 220 -->

| Nom du paramètre | Descriptif |
|---|---|
| Tout ajouter | La séquence moyenne des données d'image capturées à chaque position du moteur |
| psensor_cfg | Un pointeur de structure qui stocke le contenu du fichier sensor.ini |
| gainmap_lut | La carte de gain obtenue par l'indice pdaf_gainmap_calibration |

<!-- Source EN PDF p.34, block 221 -->

Informations sur les résultats

<!-- Source EN PDF p.34, block 222 -->

| Nom du paramètre | Descriptif |
|---|---|
| dccmap_lut | Le MAP de CDC qui en résulte |
| dccmap_width | La largeur de la carte CDC indexée |
| dccmap_height | La hauteur de la MAP CDC indexée |
| dccSign | Étalonner l'orientation du MAP CDC résultant |
| pd_offset | Le pd_offset obtenu à partir de l'étalonnage |

<!-- Source EN PDF p.34, block 223 -->

Valeur de retour

<!-- Source EN PDF p.34, block 224 -->

=0:La calibration a échoué

<!-- Source EN PDF p.34, block 225 -->

=1:Calibration réussie

<!-- Source EN PDF p.34, block 226 -->

#### 3.3.5 Vérification de la carte de CDC {#335-dcc-map-verification}

<!-- Source EN PDF p.34, block 227 -->

Utilisé pour vérifier si la carte dcc étalonnée répond aux exigences, y compris deux interfaces de fonction pdaf_dccmap_vertification() et pdaf_calc_sharpness().

<!-- Source EN PDF p.34, block 228 -->

Description des fonctions

<!-- Source EN PDF p.34, block 229 -->

Utilisez la carte dcc étalonnée pour obtenir la position idéale de mise au point claire DAC1 de l'image floue;

<!-- Source EN PDF p.34, block 230 -->

-Prototype de fonction

<!-- Source EN PDF p.34, block 231 -->

```text
uint16_t pdaf_dccmap_vertification(uint16_t *RawAddr, sensor_cfg* psensor_cfg,
                                   int cur_pos_id, uint16_t *gainmap_lut,
                                   uint16_t *dccmap_lut, uint8_t dccSign, wchar_t
*pd_offset)
```

<!-- Source EN PDF p.34, block 232 -->

Informations sur les rejets

<!-- Source EN PDF p.35, block 233 -->

| Nom du paramètre | Descriptif |
|---|---|
| Additif brut | Données moyennes d'images floues capturées |
| psensor_cfg | Pointeur de structure qui stocke le contenu du fichier sensor.ini |
| cur_pos_id | Image floue prise de position actuelle du moteur |
| gainmap_lut | carte de gain étalonnée par pdaf_gainmap_calibration |
| dccmap_lut | dcc carte étalonnée par pdaf_dccmap_calibration |
| dccSign | dccSign étalonné par pdaf_dccmap_calibration |
| pd_offset | Le pd_offset obtenu par l'étalonnage pdaf_dccmap_calibration |

<!-- Source EN PDF p.35, block 234 -->

Valeur de retour

<!-- Source EN PDF p.35, block 235 -->

Position moteur DAC1 lorsque l'image floue est idéalement en focus.

<!-- Source EN PDF p.35, block 236 -->

Description des fonctions

<!-- Source EN PDF p.35, block 237 -->

Calculez la netteté de la zone du centre d'image dans le DCC_VERIFY_CAF_DIFF_MAX\*abs (DACinf- DACmacro)+DCC_VERIFY_CAF_DIFF_DET avant et après DAC1 pour déterminer s'il y a un pic.

<!-- Source EN PDF p.35, block 238 -->

-Prototype de fonction

<!-- Source EN PDF p.35, block 239 -->

```text
bool pdaf_calc_sharpness(uint16_t *RawAddrAll, int img_num, sensor_cfg*
psensor_cfg)
```

<!-- Source EN PDF p.35, block 240 -->

Informations sur les rejets

<!-- Source EN PDF p.35, block 241 -->

| Nom du paramètre | Descriptif |
|---|---|
| Tout ajouter | La séquence moyenne de données d'image dans valid_toerance*abs (DACinf-DACmacro)+2 avant et après DAC1 |
| img_num | Nombre d'images contenues dans RawAddrAll |
| psensor_cfg | Pointeur de structure qui stocke le contenu du fichier sensor.ini |

<!-- Source EN PDF p.35, block 242 -->

Valeur de retour

<!-- Source EN PDF p.35, block 243 -->

=0:Pas de pic de netteté trouvé, la vérification a échoué

<!-- Source EN PDF p.35, block 244 -->

=1:Vérification réussie

<!-- Source EN PDF p.36, block 245 -->

## 4 Annexe {#4-appendix}

<!-- Source EN PDF p.36, block 246 -->

### 4.1 Code de l'échantillon de la demande du BTP {#41-otp-application-sample-code}

<!-- Source EN PDF p.36, block 247 -->

```text
#include <iostream>
#include "RKOTPDLL.h"
#include <stdlib.h>
int main()
{
    int ret = 0;
    #LSC AWB Otp Calibration
    ret =lsc_awbtest();
    #Pdaf Otp Calibration
    uint16_t gainmap[30*30 * 2];
    uint16_t dccmap[20 * 20 * 2];
    uint16_t code = 0;
    int gainmap_width = 0;
    int gainmap_height = 0;
    int dccmap_width = 0;
    int dccmap_height = 0;
    uint8_t dcc_Sign = 0;
    wchar_t pd_offset=0xffff;
    int curpos = 864;
    sensor_cfg sensor_param;
    if (pdaf_initial("D:\\testdll\\testdll\\sensor_ov16A10.ini", &sensor_param))
    {
        if (gainmaptest(&sensor_param, gainmap,&gainmap_width,&gainmap_height))
        {
        if (dccmaptest(&sensor_param, gainmap, dccmap, curpos, &code,
&dccmap_width, &dccmap_height, &dcc_Sign,&pd_offset))
            {
                ret = dcc_calc_sharpness(&sensor_param);
            }
        }
    }
}
bool lsc_awbtest()
{
    int vig=70;
    int height = 1944;
    int width = 2592;
    int bits =10;#10bit
    int bayer =0;#BGGR
    int roiw =5;#1/5 width
    int roih =5;#1/5 height
    int blc[4]={ 64, 64, 64, 64};
    uint16_t lsctable[17*17*4];
    uint16_t awb[3];
    uint16_t Rave =0;
    uint16_t Grave =0;
    uint16_t Gbave =0;
    uint16_t Bave =0;
    int Ydiffer_down =0;#%
    int Ydiffer_up =5;#%
    int ColorShading_down =0;#%
    int ColorShading_up =5;#%
    float Ydiffer = 0;
    float RGconer[25];
    float BGconer[25];
    bool ret =0;
    uint16_t *Rawdata = NULL;
    Rawdata = (uint16_t*)malloc(width * height * 2);
    memset(Rawdata, 0, sizeof(uint16_t)* width * height);
    FILE *fp = NULL;
    fp = fopen("input.raw", "rb");
    if (fp == NULL)
    {
        return false;
    }
    fread(Rawdata, 1, height * width * 2, fp);
    fclose(fp);
    ret =lsc_otp_Calibrate(vig,Rawdata, width, height, bits, bayer, blc[0],
blc[1],blc[2], blc[3],lsctable);
    ret = awb_otp_Calibrate(Rawdata, width, height,roiw,roih, bits, bayer,
blc[0], blc[1],blc[2], blc[3],&Rave,&Grave,&Gbave,&Bave, &awb[0], &awb[1],
&awb[2]);
    ret = lsc_otp_verify(Rawdata, width, height, bits, bayer, blc[0], blc[1],
blc[2], blc[3], lsctable, Ydiffer_down, Ydiffer_up, ColorShading_down,
ColorShading_up, &Ydiffer, RGconer, BGconer);
    if(!ret)
    {
        return false; #The calibrated data does not meet the control standards and the verification fails.
    }
    if(Rawdata!=NULL)
    {
        free (Rawdata);
        Rawdata =NULL;
    }
    return ret;
}
int gainmaptest(sensor_cfg* psensor_cfg, uint16_t *gainmap_lut,int *
gainmap_width, int *gainmap_height)
{
    int ret = 0;
    int height = psensor_cfg->height;
    int width = psensor_cfg->width;
    uint16_t maxval = (1 << psensor_cfg->bits) - 1;
    int gainmapfilenum = 3;
    int over_exp_cnt = 0;
    if (psensor_cfg->pd_dual_mode && psensor_cfg->mipi_mix_mode)
    {
        height = psensor_cfg->height + (psensor_cfg->sensor_type+1)*psensor_cfg->pd_height;
    }
    uint16_t *ave_pixelbuf = NULL;
    ave_pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(ave_pixelbuf, 0, sizeof(uint16_t)* width * height);
    uint16_t *sum_pixelbuf = NULL;
    sum_pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(sum_pixelbuf, 0, sizeof(uint16_t)* width * height);
    uint16_t *pixelbuf = NULL;
    pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(pixelbuf, 0, sizeof(uint16_t)* width * height);
    FILE *fp = NULL;
    char prename[20] = "gainRAW";
    char endname[5] = ".raw";
    for (int i = 0; i < gainmapfilenum; i++)
    {
        char temp[20];
        char id[5];
        int idint = i + 1;
        strcpy(temp, prename);
        _itoa_s(idint, id, 10);
        strcat(temp, id);
        strcat(temp, endname);
        fp = fopen(temp, "rb");
        if (fp == NULL)
        {
            return false;
        }
        fread(pixelbuf, 1, height * width * 2, fp);
        fclose(fp);
        for (int j = 0; j < height; j++)
        {
            for (int i = 0; i < width; i++)
            {
                uint32_t tempbuf = *(pixelbuf + j*width + i);
                *(sum_pixelbuf + j*width + i) = tempbuf + *(sum_pixelbuf +
j*width + i);
                if (tempbuf >= maxval)
                    over_exp_cnt++;
            }
        }
    }
    for (int j = 0; j < height; j++)
    {
        for (int i = 0; i < width; i++)
        {
            *(ave_pixelbuf + j*width + i) = *(sum_pixelbuf + j*width + i) /
gainmapfilenum;
        }
    }
    ret = pdaf_gainmap_calibration(ave_pixelbuf, psensor_cfg, gainmap_lut,
gainmap_width,gainmap_height);
    ret = pdaf_gainmap_vertification(ave_pixelbuf, psensor_cfg, gainmap_lut);
    if(ret == -1)
        printf("gainmap image OVER exposure!!!");
    if (ave_pixelbuf!=NULL)
    {
        free(ave_pixelbuf);
        ave_pixelbuf = NULL;
    }
    if (pixelbuf != NULL)
    {
        free(pixelbuf);
        pixelbuf = NULL;
    }
    if (sum_pixelbuf != NULL)
    {
        free(sum_pixelbuf);
        sum_pixelbuf = NULL;
    }
    return ret;
}
bool dccmaptest(sensor_cfg* psensor_cfg, uint16_t *gainmap_lut, uint16_t
*dccmap_lut, int curpos , uint16_t *code, int *dccmap_width, int *dccmap_height,
uint8_t *dcc_Sign,wchar_t *pdaf_offset)
{
    int ret = 0;
    int lens_begin = 0;
    int lens_end = 64;
    int lens_interval = 8;
    int height = psensor_cfg->height;
    int width = psensor_cfg->width;
    int lensnum = (lens_end - lens_begin) / lens_interval + 1;
    if (psensor_cfg->pd_dual_mode && psensor_cfg->mipi_mix_mode)
    {
        height = psensor_cfg->height + (psensor_cfg->sensor_type +
1)*psensor_cfg->pd_height;
    }
    uint16_t *ave_pixelbuf = NULL;
    ave_pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(ave_pixelbuf, 0, sizeof(uint16_t)* width * height);
    uint16_t *Rawdata = NULL;
    Rawdata = (uint16_t*)malloc(width * height * 2 * lensnum);
    memset(Rawdata, 0, sizeof(uint16_t)* width * height* lensnum);
    uint16_t *pixelbuf= NULL;
    pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(pixelbuf, 0, sizeof(uint16_t)* width * height);
    FILE *fp = NULL;
    char prename[20] = "dccRAW";
    char endname[5] = ".raw";
    for (int a = 0;a <lensnum;a++)
    {
        char temp[20];
        char id[5] ;
        int id1 = a + 1;
        strcpy(temp,prename);
        _itoa_s(id1, id, 10);
        strcat(temp, id);
        for (int b = 0; b < 3;b++)
        {
            char name[20];
            strcpy(name, temp);
            int id2 = b + 1;
            _itoa_s(id2, id, 10);
            strcat(name, id);
            strcat(name, endname);
            fp = fopen(name, "rb");
            if (fp == NULL)
            {
                return false;
            }
            fread(pixelbuf, 1, height * width * 2, fp);
            fclose(fp);
            for (int j = 0; j < height; j++)
            {
                for (int i = 0; i < width; i++)
                {
                    uint16_t tempbuf = *(ave_pixelbuf + j*width + i);
                    *(ave_pixelbuf + j*width + i) = tempbuf + *(pixelbuf +
j*width + i) / 3;
                }
            }
        }
        memcpy(Rawdata + a*height * width, ave_pixelbuf, sizeof(uint16_t)*height
* width);
        memset(ave_pixelbuf, 0, sizeof(uint16_t)* width * height);
    }
    ret = pdaf_dccmap_calibration(Rawdata, psensor_cfg, gainmap_lut, dccmap_lut,
dccmap_width, dccmap_height, dcc_Sign,pd_offset);
    memset(pixelbuf, 0, sizeof(uint16_t)* width * height);
    memset(ave_pixelbuf, 0, sizeof(uint16_t)* width * height);
    char prename1[20] = "image";
    for (int i = 0; i < 3; i++)
    {
        char temp[20];
        char id[5];
        int idint = i + 1;
        strcpy(temp, prename1);
        _itoa_s(idint, id, 10);
        strcat(temp, id);
        strcat(temp, endname);
        fp = fopen(temp, "rb");
        if (fp == NULL)
        {
            return false;
        }
        fread(pixelbuf, 1, height * width * 2, fp);
        fclose(fp);
        for (int j = 0; j < height; j++)
        {
            for (int i = 0; i < width; i++)
            {
                uint16_t tempbuf = *(ave_pixelbuf + j*width + i);
                *(ave_pixelbuf + j*width + i) = tempbuf + *(pixelbuf + j*width +
i) / 3;
            }
        }
    }
        *code = pdaf_dccmap_vertification(ave_pixelbuf, psensor_cfg, curpos,
gainmap_lut, dccmap_lut, *dcc_Sign,pd_offset);
    if (ave_pixelbuf != NULL)
    {
        free(ave_pixelbuf);
        ave_pixelbuf = NULL;
    }
    if (pixelbuf != NULL)
    {
        free(pixelbuf);
        pixelbuf = NULL;
    }
    if (Rawdata != NULL)
    {
        free(Rawdata);
        Rawdata = NULL;
    }
    return ret;
}
bool dcc_calc_sharpness(sensor_cfg* psensor_cfg)
{
    int height = psensor_cfg->height;
    int width = psensor_cfg->width;
    int imgnum = 5;
    if (psensor_cfg->pd_dual_mode && psensor_cfg->mipi_mix_mode)
    {
        height = psensor_cfg->height + (psensor_cfg->sensor_type +
1)*psensor_cfg->pd_height;
    }
    uint16_t *Rawdata = NULL;
    Rawdata = (uint16_t*)malloc(width * height * 2 * imgnum);
    memset(Rawdata, 0, sizeof(uint16_t)* width * height* imgnum);
    uint16_t *pixelbuf = NULL;
    pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(pixelbuf, 0, sizeof(uint16_t)* width * height);
    FILE *fp = NULL;
    char prename[20] = "calimage";
    char endname[5] = ".raw";
    for (int i = 0; i < imgnum; i++)
    {
        char temp[20];
        char id[5];
        int idint = i + 1;
        strcpy(temp, prename);
        _itoa_s(idint, id, 10);
        strcat(temp, id);
        strcat(temp, endname);
        fp = fopen(temp, "rb");
        if (fp == NULL)
        {
            return false;
        }
        fread(pixelbuf, 1, height * width * 2, fp);
        fclose(fp);
        memcpy(Rawdata + i*height * width, pixelbuf, sizeof(uint16_t)*height *
width);
    }
    bool ret=pdaf_calc_sharpness(Rawdata, imgnum, psensor_cfg);
    if (pixelbuf != NULL)
    {
        free(pixelbuf);
        pixelbuf = NULL;
    }
    if (Rawdata != NULL)
    {
        free(Rawdata);
        Rawdata = NULL;
    }
    return ret;
}
```

<!-- Source EN PDF p.43, block 259 -->

### 4.2 Format de données emballée {#42-burning-packaged-data-format}

<!-- Source EN PDF p.43, block 260 -->

Comme le montre le tableau suivant, les utilisateurs peuvent graver certains blocs spécifiés en fonction de leurs besoins (à noter que l'ID du bloc n'est pas autorisé à être modifié), et le 0xff qui doit être brûlé après que les blocs requis sont brûlés est terminé:

<!-- Source EN PDF p.43, block 261 -->

| Longueur (octet) | élément de données | Remarque |
|---|---|---|
| 8 | Marquer | ROCKCHIP |
| 1 | ID | ID=0,Informations sur le capteur |
| 4 | Taille | Taille des données par blocs |
|  | données de bloc |  |
| 1 | ID | ID=1, étalonnage de la BAW |
| 4 | Taille | Taille des données par blocs |
|  | données de bloc |  |
| 1 | ID | ID=2, étalonnage LSC |
| 4 | Taille | Taille des données par blocs |
|  | données de bloc |  |
| 1 | ID | ID=3, étalonnage du DPAF |
| 4 | Taille | Taille des données par blocs |
|  | données de bloc |  |
| 1 | ID | Code ID=4,AF |
| 4 | Taille | La taille des données de bloc |
|  | bloc Données |  |
| 1 | ID | ID=5,QSC |
| 4 | Taille | Taille des données par blocs |
|  | données de bloc |  |
| ... | ... | ... |
| 1 | 0xFF | signe de fin |

<!-- Source EN PDF p.43, block 262 -->

Le contenu spécifique du bloc est le suivant. Les données multioctets sont unifiées en mode big-endian. Le haut octet est stocké dans la basse adresse et le bas octet est stocké dans la haute adresse:

<!-- Source EN PDF p.44, block 263 -->

| Adresse offset | Longueur (octet) | élément de données | Remarque |
|---|---|---|---|
| 0x0000 | 8 | Marquer | ROCKCHIP |
| 0x0008 | 1 | ID | ID=0,Informations sur le capteur |
| 0x0009 | 4 | Taille | Taille = 35 |
| 0x000D | 2 | Version | Version d'information du capteur : v1.0.8=0x0108 |
| 0x000F | 1 | Numéro de fournisseur | Utilisateur spécifié |
| 0x0010 | 1 | Date: Année | Par exemple, en 2021, écrire 21 |
| 0x0011 | 1 | Date:Mois | Par exemple, en juillet, écrire 7 |
| 0x0012 | 1 | Date:Jour | Par exemple, le 12, écrivez 12 |
| 0x0013 | 1 | Numéro du capteur | Utilisateur spécifié |
| 0x0014 | 1 | Numéro d'identification de l'objectif | Utilisateur spécifié |
| 0x0015 | 1 | ID VCM | Utilisateur spécifié |
| 0x0016 | 1 | Numéro de pilote | Utilisateur spécifié |
| 0x0017 | 4 | Numéro de module | Utilisateur spécifié |
| 0x001B | 1 | miroir/dépliant | Bit[7:4]:Miror Bit[3:0]:Flip ON: 1, OFF: 0 |
| 0x001C | 1 | Largeur totale H | Pleine largeur Haut octet |
| 0x001D | 1 | Largeur complète L | Pleine largeur Bas octet |
| 0x001E | 1 | Hauteur totale H | Totale hauteur octet |
| 0x001F | 1 | Hauteur totale L | Totale hauteur octet bas |
| 0x0020 | 15 | Réservé | Réservé = 0xff |
| 0x002F | 1 | Contrôle | Informations sur le capteur Sommes de contrôle Sum(0x0009~0x002E) % 255+1 |

<!-- Source EN PDF p.45, block 264 -->

| Adresse offset | Longueur (octet) | Élément de données | Remarque |
|---|---|---|---|
| 0x0000 | 1 | ID | ID=1, étalonnage de la BAW |
| 0x0001 | 4 | Taille | Taille = 43 |
| 0x0005 | 2 | Version | Version AWB: v1.0.9=0x0109 |
| 0x0007 | 1 | R/G_H | Valeur R/G actuelle |
| 0x0008 | 1 | R/G_L | Valeur R/G actuelle |
| 0x0009 | 1 | B/G_H | Valeur actuelle B/G |
| 0x000A | 1 | B/G_L | Valeur actuelle B/G |
| 0x000B | 1 | Gr/Gb_H | Valeur actuelle de Gr/Gb |
| 0x000C | 1 | Gr/Gb_L | Valeur actuelle de Gr/Gb |
| 0x000D | 1 | R/G_H | Valeur R/G d'or |
| 0x000E | 1 | R/G_L | Valeur R/G d'or Faible octet |
| 0x000F | 1 | B/G_H | Valeur de B/G d'or |
| 0x0010 | 1 | B/G_L | Valeur de B/G d'or Faible octet |
| 0x0011 | 1 | Gr/Gb_H | Valeur de Gb/Gb d'or |
| 0x0012 | 1 | Gr/Gb_L | Valeur de Gb/Gr dorée |
| 0x0013 | 28 | Réservé | Réservé = 0xff |
| 0x002F | 1 | Contrôle | AWB Calibration Sommes de contrôle Somme(0x0001~0x002E) % 255+1 |

<!-- Source EN PDF p.45, block 265 -->

| Adresse offset | Longueur (octet) | Élément de données | Remarque |
|---|---|---|---|
| 0x0000 | 1 | ID | ID=2, étalonnage LSC |
| 0x0001 | 4 | Taille | Taille = 2347 |
| 0x0005 | 2 | Version | Version LSC : v1.0.b=0x010b |
| 0x0007 | 2312 | Données d'étalonnage LSC | 17x17x4matrix fixé à 1024, non emballé, grand endian, l'ordre de canal stocké est R, Gr, Gb, B |
| 0x090F | 32 | Réservé | Réservé = 0xff |
| 0x092F | 1 | Contrôle | Étalonnage LSCChecksum Sum(0x0001~0x092E) % 255+1 |

<!-- Source EN PDF p.46, block 266 -->

| Adresse offset | Longueur (octet) | Élément de données | Remarque |
|---|---|---|---|
| 0x0000 | 1 | ID | ID=3, étalonnage du DPAF |
| 0x0001 | 4 | Taille | Taille = 2603 |
| 0x0005 | 2 | Version | Version PDAF: v1.1.12=0x011c |
| 0x0007 | 1 | Gainmap_width | Taille de la carte de gain, obtenir de pdaf_gainmap_calibration() |
| 0x0008 | 1 | Gainmap_height | Taille de la carte de gain, obtenir de pdaf_gainmap_calibration() |
| 0x0009 | 2048 | Tableau des gains | Taille réelle=Gainmap_width* Gainmap_height*2, grand endian, valeur par défaut: 0xff |
| 0x0809 | 1 | Contrôle | Tableau des gains Sommes de contrôle Somme(0x0007~0x00808) % 255+1 |
| 0x080A | 1 | valeur du mode | Mode DCC Map Fit (cette version est par défaut 1), compatible avec DCC_CALIBRATE_MODE dans la configuration pd ini |
| 0x080B | 1 | direction | dccSign, obtenir de pdaf_dccmap_calibration() 0: négatif 1: positif |
| 0x080C | 1 | DCCmap_width | Taille de la carte numérique, obtenir à partir de pdaf_dccmap_calibration() |
| 0x080D | 1 | DCCmap_height | Taille de la carte numérique, obtenir à partir de pdaf_dccmap_calibration() |
| 0x080E | 512 | Carte numérique | Taille réelle=DCCmap_width* DCCmap_height*2, grand endian, valeur par défaut: 0xff |
| 0x0A0E | 1 | Contrôle | Sommes de contrôle de la carte DCC Sum(0x080A~0x0A0D) % 255+1 |
| 0x0A0F | 2 | pd_offset | flag(1)sign(1)reserve(2)integer(4)8fix_decimals(8) ,flag=0:panneau de calibrage=1:positif |
| 0x0A11 | 30 | Réservé | Réservé = 0xff |
| 0x0A2F | 1 | Contrôle | Contrôle de l'étalonnage PDAF Sum(0x0001~0x0A2E) % 255+1 |

<!-- Source EN PDF p.47, block 267 -->

| Adresse offset | Longueur (octet) | Élément de données | Remarque |
|---|---|---|---|
| 0x0000 | 1 | ID | Code ID=4,AF |
| 0x0001 | 4 | Taille | Taille = 27 |
| 0x0005 | 2 | Version | Version AF: v1.0.9=0x0109 |
| 0x0007 | 1 | AF Infinite H | AF far focus Valeur du code bit élevé |
| 0x0008 | 1 | AF Infinite L | AF far focus Valeur du code faible |
| 0x0009 | 1 | FA Macro H | AF close focus Valeur du code élevée |
| 0x000A | 1 | AF Macro L | AF close focus Valeur du code faible |
| 0x000B | 1 | AF_Medium H | AF moyenne focalisation Valeur du code élevée |
| 0x000C | 1 | AF_Medium L | AF moyenne concentration Valeur du code faible |
| 0x000D | 18 | Réservé | Réservé = 0xff |
| 0x001F | 1 | Contrôle | Contrôle du code AF Sum(0x0001~0x001E) % 255+1 |

<!-- Source EN PDF p.47, block 268 -->

| Adresse offset | Longueur (octet) | Éléments de données | Remarque |
|---|---|---|---|
| 0x0000 | 1 | ID | ID=5,QSC |
| 0x0001 | 4 | Taille | Taille = 4107 |
| 0x0005 | 2 | Version | Version QSC : v1.0.0=0x0100 |
| 0x0007 | 2 | Taille du CQS | Taille QSC, grand endian |
| 0x0009 | 4096 | Données | Pour les données QSC, la taille d'écriture réelle est basée sur la taille QSC, et la valeur par défaut est 0xff |
| 0x1009 | 6 | Réservé | Réservé = 0xff |
| 0x100F | 1 | Contrôle | QSC Sommes de contrôle Somme(0x0001~0x100E) % 255+1 |

{% endraw %}
