---
title: 'Outils IQ Rockchip: Capture complète, calibrage et guide de réglage en ligne des FSI'
description: 'Tous les chapitres techniques V1.0.1: RKISP Tuner, Raw/YUV, BLC/LSC/AWB/CCM/NR/FEC calibration, Gamma et simulation hors ligne.'
translation_key: 081-rockchip-iq-tools
slug: 081-rockchip-iq-tools
lang: fr
date: '2026-10-20'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- ArmSoM
- Rockchip
- Outils IQ
- RKISP
- Appareil photo
keywords: ArmSoM Rockchip RK356x RK3588 RV1106 Outils IQ de la ISP
excerpt: 'Tous les chapitres techniques V1.0.1: RKISP Tuner, Raw/YUV, BLC/LSC/AWB/CCM/NR/FEC calibration, Gamma et simulation hors ligne.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Outils IQ Rockchip: Capture complète, calibrage et guide de réglage en ligne des FSI

## applicabilité et source de ArmSoM {#armsom-applicability-and-source}

Référence plate-forme pour l'adaptation de ArmSoM, entièrement basée sur la semelle Rockchip_IQ_Tools_Guide_EN_v1.0.1.pdf fournie (RK-SM-YF-609, 81 pages). Aucun PDF chinois n'a été fourni; le chinois, le russe et l'allemand traduisent entièrement la source anglaise. Toutes les éditions conservent des chiffres originaux en anglais; l'allemand utilise exactement les URLs d'image en anglais. La portée du produit source en 1.2 est RK356x/RKISP21, RK3588/RKISP30 et RV1106/RKISP32 sur Linux/Android; aucune version du noyau n'est spécifiée. Vérifiez les versions exactes de la carte ArmSoM, SoC, SDK/BSP, noyau, capteurs/lents, ToolServer, Tuner et IQ. Aucune adaptation de la carte ou qualité d'image n'a été validée matériellement. Les temps, les gains, les comparaisons et les paramètres sont des exemples sources, et non des résultats de tests ArmSoM.

Les exemples de sources incluent les reboots, les modifications d'autorisation et `setenforce 0` (réduction de la protection SELinux). Ils sont conservés pour être complets, n'ont pas été exécutés pendant l'édition et ne devraient pas être appliqués aveuglément aux systèmes de production.

[Notes de rédaction](/docs/rockchip-iq-tools/EDITORIAL-NOTES.md) · [ArmSoM Docs](https://docs.armsom.org/) · [Rockchip AIQ](https://github.com/rockchip-toybrick/camera_engine_rkaiq)

<!-- Source EN PDF p.1, unit 0 -->

Cet article vise à introduire la façon d'utiliser RKISP2 Tuner et le processus de réglage ISP. Aidez les ingénieurs qui utilisent RKISP Tuner à démarrer rapidement et fournir une référence pour le travail de réglage IQ.

<!-- Source EN PDF p.4, unit 1 -->

## 1 Présentation {#1-introduction}

<!-- Source EN PDF p.4, unit 2 -->

### 1.1 Aperçu {#11-overview}

<!-- Source EN PDF p.4, unit 3 -->

RKISP Tuner (ci-après appelé Tuner) fournit un ensemble d'outils pour les utilisateurs pour l'alignement des paramètres ISP. Les utilisateurs peuvent effectuer l'étalonnage, l'accordage, etc. sur tous les modules ISP dans Tuner. Les utilisateurs peuvent utiliser l'outil Capture fourni par Tuner pour capturer des images brutes. terminer l'étalonnage des modules de base dans l'outil d'étalonnage. connecter le périphérique dans Tuner et effectuer l'accordage des paramètres ISP en ligne.

<!-- Source EN PDF p.4, unit 4 -->

### 1.2 Versions connexes {#12-related-versions}

<!-- Source EN PDF p.4, unit 5 -->

| Chips | Systèmes | Version du FSI |
| --- | --- | --- |
| RK356x | Linux/Android | RKISP21 |
| RK3588 | Linux/Android | RKISP30 |
| RV1106 | Linux/Android | RKISP32 |

<!-- Source EN PDF p.4, unit 6 -->

Les versions ISP21, ISP30 et ISP32 ont grandement amélioré la compatibilité. Les utilisateurs doivent s'assurer que les versions ToolServer et RKISP Tuner peuvent correspondre. Si les paramètres de la page d'outil sont différents des fichiers de paramètres du côté périphérique, veuillez contacter les ingénieurs RockChip pour mettre à jour le fichier de modèles de paramètres.

<!-- Source EN PDF p.4, unit 7 -->

### 1.3 Préparations environnementales {#13-environment-preparations}

<!-- Source EN PDF p.4, unit 8 -->

##### Exigences en matière d'environnement informatique {#computer-environment-requirements}

<!-- Source EN PDF p.4, unit 9 -->

1. L'ordinateur qui exécute Tuner doit avoir une version x64 de Windows 7, ou un système d'exploitation Windows 64 bits plus tard.

<!-- Source EN PDF p.4, unit 10 -->

2. Avant de lancer Tuner, la version 64 bits de MCR_R2016a (9.0.1) doit être préinstallée (seulement cette version est prise en charge), adresse de téléchargement: https://ww2.mathworks.cn/products/compiler/matlab-runtime

<!-- Source EN PDF p.4, unit 11 -->

##### Prescriptions environnementales du côté de l'appareil {#environmental-requirements-on-the-device-side}

<!-- Source EN PDF p.4, unit 12 -->

1. Avoir une carte Ethernet et soutenir l'utilisation de fil, sans fil, etc. pour se connecter au réseau local.

<!-- Source EN PDF p.4, unit 13 -->

2. Pour les appareils sans carte réseau, il faut prendre en charge la fonction RNDIS. Dans ce cas, le périphérique sera reconnu comme une carte réseau USB et le PC peut être connecté par USB.

<!-- Source EN PDF p.5, unit 14 -->

### 1.4 Installation et configuration {#14-installation-and-configuration}

<!-- Source EN PDF p.5, unit 15 -->

Le Tuner RKISP2.x n'a pas besoin d'être installé. Il peut être utilisé directement en le dézippant dans n'importe quel répertoire avec l'outil de décompression, mais évitez de dézipper sur un chemin avec des caractères chinois.

<!-- Source EN PDF p.5, unit 16 -->

Il est mentionné dans la section 3 que MCR_R2016a doit être préinstallé avant d'exécuter Tuner. Les étapes d'installation sont les suivantes:

<!-- Source EN PDF p.5, unit 17 -->

1. Ouvrir MCR_R2016a_x64.exe et attendre le décomptage terminé

<!-- Source EN PDF p.5, unit 18 -->

![Figure technique du PDF anglais, page 5](/docs/rockchip-iq-tools/assets/en-p005-figure-01.webp)

<!-- Source EN PDF p.5, unit 19 -->

Graphique 1-4-1

<!-- Source EN PDF p.5, unit 20 -->

2. Cliquez sur Suivant, choisissez d'accepter les termes, Suivant, cliquez sur Installer

<!-- Source EN PDF p.5, unit 21 -->

![Figure technique du PDF anglais, page 5](/docs/rockchip-iq-tools/assets/en-p005-figure-02.webp)

<!-- Source EN PDF p.5, unit 22 -->

Graphique 1-4-2

<!-- Source EN PDF p.6, unit 23 -->

3. Attendez que l'installation soit terminée

<!-- Source EN PDF p.6, unit 24 -->

![Figure technique du PDF anglais, page 6](/assets/localized/figures/en/1586249be68d35cd742a.webp)

<!-- Source EN PDF p.6, unit 25 -->

Graphique 1-4-3

<!-- Source EN PDF p.6, unit 26 -->

4. Installation terminée

<!-- Source EN PDF p.6, unit 27 -->

![Figure technique du PDF anglais, page 6](/assets/localized/figures/en/d23379ededc7d5cb20f6.webp)

<!-- Source EN PDF p.6, unit 28 -->

Graphique 1-4-4

<!-- Source EN PDF p.7, unit 29 -->

## 2 Présentation de la fonction {#2-function-introduction}

<!-- Source EN PDF p.7, unit 30 -->

### 2.1 Aperçu {#21-overview}

<!-- Source EN PDF p.7, unit 31 -->

Les utilisateurs doivent suivre le processus ci-dessous lors de la mise au point:

<!-- Source EN PDF p.7, unit 32 -->

![Figure technique du PDF anglais, page 7](/docs/rockchip-iq-tools/assets/en-p007-figure-01.webp)

<!-- Source EN PDF p.7, unit 33 -->

Graphique 2-1-1

<!-- Source EN PDF p.7, unit 34 -->

Au stade de la préparation, l'utilisateur doit générer un fichier IQ de base (format.json) dans l'outil, qui enregistre tous les paramètres réglables dans le ISP. Après avoir terminé le réglage, l'utilisateur doit remplacer le fichier à l'emplacement correspondant dans le firmware ou le périphérique, puis redémarrer l'application de caméra pour confirmer l'effet d'image final.

<!-- Source EN PDF p.7, unit 35 -->

Puisque les fonctions de l'outil comme la capture brute, le réglage en ligne et l'interaction des paramètres sont transmises par le protocole réseau, par conséquent, lorsque vous vous préparez à l'environnement de réglage, les utilisateurs doivent connecter le PC et le périphérique au même réseau local.

<!-- Source EN PDF p.7, unit 36 -->

Le travail d'étalonnage devrait suivre les flux de travail suivants :

<!-- Source EN PDF p.7, unit 37 -->

![Figure technique du PDF anglais, page 7](/docs/rockchip-iq-tools/assets/en-p007-figure-02.webp)

<!-- Source EN PDF p.7, unit 38 -->

Graphique 2-1-2

<!-- Source EN PDF p.7, unit 39 -->

Comme l'étalonnage de certaines pièces dépendra des résultats de l'une précédente, les utilisateurs devraient terminer les travaux d'étalonnage dans l'ordre du processus. Après avoir terminé l'étalonnage d'un module, assurez-vous que les résultats sont corrects.

<!-- Source EN PDF p.8, unit 40 -->

### 2.2 Configuration du capteur {#22-sensor-configuration}

<!-- Source EN PDF p.8, unit 41 -->

![Figure technique du PDF anglais, page 8](/docs/rockchip-iq-tools/assets/en-p008-figure-01.webp)

<!-- Source EN PDF p.8, unit 42 -->

Graphique 2-2-1

<!-- Source EN PDF p.8, unit 43 -->

La configuration du capteur est indiquée à la figure 2-2-1. Il comporte deux parties:

<!-- Source EN PDF p.8, unit 44 -->

1. Zone de réglage des paramètres : Pour la description des paramètres, veuillez vous référer aux "paramètres Sensorinfo" de la section 4.1.2.5 de Rockchip_Tuning_Guide_ISP21/30/32. Les utilisateurs doivent se référer à la feuille de données du capteur à saisir (cette partie peut nécessiter l'aide d'un ingénieur pilote).

<!-- Source EN PDF p.8, unit 45 -->

2. Barre de menu : Comprend l'importation et l'exportation vers SensorList.ini

<!-- Source EN PDF p.9, unit 46 -->

### 2.3 Outil de capture RKISP {#23-rkisp-capture-tool}

<!-- Source EN PDF p.9, unit 47 -->

![Figure technique du PDF anglais, page 9](/docs/rockchip-iq-tools/assets/en-p009-figure-01.webp)

<!-- Source EN PDF p.9, unit 48 -->

Graphique 2-3-1

<!-- Source EN PDF p.9, unit 49 -->

La figure 2-3-1 montre l'interface utilisateur principale de l'outil de capture RKISP. Il comporte 3 parties:

<!-- Source EN PDF p.9, unit 50 -->

1. Configuration de connexion côté périphérique Fournit la configuration des paramètres réseau du périphérique, la fonction de commutation de mode et la fonction de connexion d'essai.

<!-- Source EN PDF p.9, unit 51 -->

2. Paramètres de capture Il comporte deux parties : Capture brute et Capture en ligne : Capture brute : Capture brute hors ligne, y compris la configuration de la caméra et le contrôle de l'exposition : Configuration de la caméra : Fournit les paramètres d'exposition du capteur, le nom de la source du module/de la lumière, la résolution et les plages de paramètres Gain/Exposure nécessaires à la capture. Contrôle de l'exposition : supporte à la fois l'exposition manuelle et l'exposition automatique, ainsi qu'une fonction de prise d'image spécialement utilisée pour l'étalonnage NR. L'exposition manuelle permet de configurer la taille des étapes pour traverser et capturer plusieurs combinaisons d'exposition. Exposition automatique : Cette fonction est utilisée pour rechercher automatiquement un paramètre d'exposition jusqu'à atteindre la luminosité de la cible définie par l'utilisateur. Capture YNR: Cette fonction est utilisée pour capturer une image brute pour l'étalonnage YNR, le détail se réfère au chapitre 4.6.1. Capture en ligne : Cette fonction est utilisée pour capturer en flux en ligne, prend en charge les formats cru et yuv.

<!-- Source EN PDF p.9, unit 52 -->

3. Aperçu et statistiques des images brutes L'image brute capturée (exhibée en grayscale), l'histogramme et la luminosité du ROI sont affichés ici.

<!-- Source EN PDF p.10, unit 53 -->

### 2.4 Outil d ' étalonnage RKISP {#24-rkisp-calibration-tool}

<!-- Source EN PDF p.10, unit 54 -->

L'outil d'étalonnage chargera l'outil d'étalonnage RKISP (figure 2-4-2) pour la puce et la version sélectionnées (figure 2-4-1), et le fichier IQ importé devrait également correspondre à la puce et à la version.

<!-- Source EN PDF p.10, unit 55 -->

![Figure technique du PDF anglais, page 10](/docs/rockchip-iq-tools/assets/en-p010-figure-01.webp)

<!-- Source EN PDF p.10, unit 56 -->

Graphique 2-4-1

<!-- Source EN PDF p.10, unit 57 -->

![Figure technique du PDF anglais, page 10](/docs/rockchip-iq-tools/assets/en-p010-figure-02.webp)

<!-- Source EN PDF p.10, unit 58 -->

Graphique 2-4-2

<!-- Source EN PDF p.10, unit 59 -->

La figure 2-4-2 montre l'interface utilisateur principale de l'outil d'étalonnage RKISP, qui comprend les fonctions d'étalonnage des modules suivants : BLC : Noir Niveau Correction LSC : Verres Correction de l'ombrage CCM : Couleur Correction Matrix AWB : Blanc automatique Correction de balance

<!-- Source EN PDF p.11, unit 60 -->

GIC: correction de l'équilibre des canaux verts (l'étalonnage est intégré au module NR de Bayer) Bayer NR: réduction du bruit dans le domaine brut, y compris Bayer 2DNR, Bayer 3DNR YNR: réduction du bruit dans le canal Y FEC: calibration Fisheye

<!-- Source EN PDF p.11, unit 61 -->

### 2.5 Outil RKRAW {#25-rkraw-tool}

<!-- Source EN PDF p.11, unit 62 -->

![Figure technique du PDF anglais, page 11](/docs/rockchip-iq-tools/assets/en-p011-figure-01.webp)

<!-- Source EN PDF p.11, unit 63 -->

Graphique 2-5-1

<!-- Source EN PDF p.11, unit 64 -->

La figure 2-5-1 montre le principal indice d'interface utilisateur de l'outil RKRAW. Il prend en charge l'affichage dans ces formats : jpg/bmp/png, rough, RKRawV1 et RKRawV2. Cet outil comporte quatre parties:

<!-- Source EN PDF p.11, unit 65 -->

1. Système de fichiers, pour sélectionner le chemin d'image à afficher.

<!-- Source EN PDF p.11, unit 66 -->

2. Fenêtre d'affichage : Cliquez-droit sur la zone d'affichage pour basculer entre GRAY/RGB, Normal/Hdr Court/Mod/Long (supportez seulement le format RKRawV2), comme le montre la figure 2-5-2. Maintenez le Ctrl et roulez dans ou dehors pour zoomer.

<!-- Source EN PDF p.11, unit 67 -->

3. Affichage de l'histogramme: Statistiques de l'histogramme en canal gris

<!-- Source EN PDF p.11, unit 68 -->

4. Informations de RKRawV2: Format brut, paramètres d'exposition, etc.

<!-- Source EN PDF p.11, unit 69 -->

5. Comparer : Maintenez le Ctrl enfoncé et sélectionnez plus de 2 images en même temps et cliquez sur le bouton comparer comme indiqué à la figure 2-5-3.

<!-- Source EN PDF p.12, unit 70 -->

![Figure technique du PDF anglais, page 12](/docs/rockchip-iq-tools/assets/en-p012-figure-01.webp)

<!-- Source EN PDF p.12, unit 71 -->

Graphique 2-5-2

<!-- Source EN PDF p.12, unit 72 -->

![Figure technique du PDF anglais, page 12](/docs/rockchip-iq-tools/assets/en-p012-figure-02.webp)

<!-- Source EN PDF p.12, unit 73 -->

Graphique 2-5-3

<!-- Source EN PDF p.13, unit 74 -->

### 2.6 Outils RKISP 3D-LUT {#26-rkisp-3d-lut-tools}

<!-- Source EN PDF p.13, unit 75 -->

![Figure technique du PDF anglais, page 13](/docs/rockchip-iq-tools/assets/en-p013-figure-01.webp)

<!-- Source EN PDF p.13, unit 76 -->

Graphique 2-6-1

<!-- Source EN PDF p.13, unit 77 -->

La principale interface utilisateur de RKISP 3D-LutTool est montrée à la figure 2-6-1, y compris deux parties : Gauche est la zone LUT, droite est la zone d'aperçu.

<!-- Source EN PDF p.13, unit 78 -->

1. Fichier: Inclut l'importation d'image, le paramètre IQ importation et sauvegarde, LUT Info importation et sauvegarde. Charger Image: Cliquez sur Charger Image pour importer (supporte jpg/bmp/png/nv12), l'image sera affichée dans la zone Aperçu à droite comme indiqué dans la figure 2-6-2. Charger Fichier IQ: Cliquez Charger Fichier IQ pour importer les paramètres IQ, sélectionnez la scène et la table Lut3D à importer. Comme indiqué dans la figure 2-6-3.

<!-- Source EN PDF p.13, unit 79 -->

![Figure technique du PDF anglais, page 13](/docs/rockchip-iq-tools/assets/en-p013-figure-02.webp)

<!-- Source EN PDF p.13, unit 80 -->

Graphique 2-6-2

<!-- Source EN PDF p.14, unit 81 -->

![Figure technique du PDF anglais, page 14](/docs/rockchip-iq-tools/assets/en-p014-figure-01.webp)

<!-- Source EN PDF p.14, unit 82 -->

![Figure technique du PDF anglais, page 14](/docs/rockchip-iq-tools/assets/en-p014-figure-02.webp)

<!-- Source EN PDF p.14, unit 83 -->

Graphique 2-6-3

<!-- Source EN PDF p.14, unit 84 -->

Enregistrer le fichier IQ : Cliquez sur Enregistrer le fichier IQ, l'utilisateur peut choisir d'écraser une table existante dans le fichier IQ ou de créer une nouvelle table, comme le montre la figure 2-6-4.

<!-- Source EN PDF p.14, unit 85 -->

![Figure technique du PDF anglais, page 14](/docs/rockchip-iq-tools/assets/en-p014-figure-03.webp)

<!-- Source EN PDF p.14, unit 86 -->

Graphique 2-6-4

<!-- Source EN PDF p.14, unit 87 -->

2. Recherche de couleur: Déplacez la souris sur l'image, la couleur correspondant au point de la souris sera marquée dans le LUT gauche, comme indiqué dans la figure 2-6-5. Cliquez-gauche sur la position actuelle pour verrouiller la couleur marquée dans le LUT. Ajustez la couleur par -Adjust Sat et -Adjust Hue , ou faites glisser directement le point marqué. Nous pouvons voir les valeurs avant et après de AB, Sat, Hue, RGB des points marqués et les changements de couleur dans LUT/Préview.

<!-- Source EN PDF p.15, unit 88 -->

![Figure technique du PDF anglais, page 15](/docs/rockchip-iq-tools/assets/en-p015-figure-01.webp)

<!-- Source EN PDF p.15, unit 89 -->

Graphique 2-6-5

<!-- Source EN PDF p.15, unit 90 -->

3. Réglez sa sat : Faites glisser le curseur, les couleurs marquées dans le LUT changeront avec les couleurs les plus proches, comme le montre la figure 2-6-6 (a). Si vous voulez seulement changer la couleur marquée, et garder les positions des autres couleurs, vous pouvez faire un clic droit sur la couleur que vous ne voulez pas déplacer, et après avoir transformé le point en carré, sa position est verrouillée. Faites glisser Ajuster Sat, puis seulement la couleur marquée dans le LUT change. Comme le montre la figure 2-6-6 b).

<!-- Source EN PDF p.15, unit 91 -->

![Figure technique du PDF anglais, page 15](/docs/rockchip-iq-tools/assets/en-p015-figure-02.webp)

<!-- Source EN PDF p.15, unit 92 -->

(a)

<!-- Source EN PDF p.16, unit 93 -->

![Figure technique du PDF anglais, page 16](/docs/rockchip-iq-tools/assets/en-p016-figure-01.webp)

<!-- Source EN PDF p.16, unit 94 -->

(b)

<!-- Source EN PDF p.16, unit 95 -->

Graphique 2-6-6

<!-- Source EN PDF p.16, unit 96 -->

4. Après & Avant: Visualisez l'image avant et après le réglage

<!-- Source EN PDF p.16, unit 97 -->

5. Réinitialiser LUT: Restaurer les valeurs par défaut de LUT

<!-- Source EN PDF p.16, unit 98 -->

6. Image: Supporter l'image rotation gauche et droite, transformation verticale/horizontale de la bascule et enregistrer l'image ajustée, comme le montre la figure 2-6-7

<!-- Source EN PDF p.16, unit 99 -->

![Figure technique du PDF anglais, page 16](/docs/rockchip-iq-tools/assets/en-p016-figure-02.webp)

<!-- Source EN PDF p.16, unit 100 -->

Graphique 2-6-7

<!-- Source EN PDF p.16, unit 101 -->

7. Options : Supportez les paramètres d'affichage LUT, vous pouvez ajuster la taille et la largeur de ligne des points de repère, comme le montre la figure 2-6-8.

<!-- Source EN PDF p.16, unit 102 -->

![Figure technique du PDF anglais, page 16](/docs/rockchip-iq-tools/assets/en-p016-figure-03.webp)

<!-- Source EN PDF p.16, unit 103 -->

Graphique 2-6-8

<!-- Source EN PDF p.17, unit 104 -->

### 2.7 Outil d'analyse RKISP 3A {#27-rkisp-3a-analyzer-tool}

<!-- Source EN PDF p.17, unit 105 -->

![Figure technique du PDF anglais, page 17](/docs/rockchip-iq-tools/assets/en-p017-figure-01.webp)

<!-- Source EN PDF p.17, unit 106 -->

Graphique 2-7-1

<!-- Source EN PDF p.17, unit 107 -->

Cliquez sur Connecter à rkaiq_tool_server, ouvrir RKISP 3AAnalyzerTool, l'interface utilisateur principale est montrée comme Figure 2-7-1, modifier l'adresse URL, vérifier Ouvrir pour démarrer l'aperçu, la version actuelle supporte l'obtention de données statistiques des modules AE et AWB.

<!-- Source EN PDF p.17, unit 108 -->

TimerSet : Ajustez l'intervalle pour obtenir des données

<!-- Source EN PDF p.17, unit 109 -->

Couleur inverse : Changez la couleur des données dans le panneau d'aperçu.

<!-- Source EN PDF p.17, unit 110 -->

Cliquez sur le bouton AE pour ouvrir le module AE et afficher l'histogramme dynamique dans la fenêtre Statistiques AE. Ensuite, l'image dans le panneau de prévisualisation de l'interface utilisateur principale sera divisée en 15 * 15 petites grilles, chaque grille affichera la valeur statistique (12bit) du bloc correspondant, le canal d'affichage peut être commuté par la liste des canaux, le mode HDR supporte l'affichage des statistiques des cadres L/M/S, comme le montre la figure 2-7-2.

<!-- Source EN PDF p.18, unit 111 -->

![Figure technique du PDF anglais, page 18](/docs/rockchip-iq-tools/assets/en-p018-figure-01.webp)

<!-- Source EN PDF p.18, unit 112 -->

Graphique 2-7-2

<!-- Source EN PDF p.18, unit 113 -->

Cliquez sur le bouton AWB. Dans la fenêtre Statistiques AWB, les informations d'état de l'AWB actuel seront imprimées dynamiquement. Ensuite, l'image dans le panneau de prévisualisation de l'interface utilisateur principale sera divisée en 15 * 15 petites grilles, et chaque grille affichera le nombre de points blancs et les WBGains du bloc correspondant, comme le montre la figure 2-7-3.

<!-- Source EN PDF p.18, unit 114 -->

![Figure technique du PDF anglais, page 18](/docs/rockchip-iq-tools/assets/en-p018-figure-02.webp)

<!-- Source EN PDF p.18, unit 115 -->

Graphique 2-7-3

<!-- Source EN PDF p.19, unit 116 -->

## 3 Démarrage rapide {#3-quick-start}

<!-- Source EN PDF p.19, unit 117 -->

### 3.1 Préparations {#31-preparations}

<!-- Source EN PDF p.19, unit 118 -->

Le réglage du ISP a beaucoup de travail à faire du côté de l'appareil. Ici, nous devons lancer une application de service du côté de l'appareil pour transférer des données entre Tuner et AIQ, et nous pouvons également l'utiliser pour capturer l'image brute et d'autres œuvres. Pour ce faire, avant de commencer la tâche Tuning, l'application de service et d'autres fichiers pertinents doivent être poussés vers l'appareil et exécuter. Les deux parties suivantes décrivent les préparatifs nécessaires pour l'accordage sur Android et Linux:

<!-- Source EN PDF p.19, unit 119 -->

1. Connexion réseau local

<!-- Source EN PDF p.19, unit 120 -->

2. Exécutez rkaiq_tool_server et d'autres tâches de configuration d'environnement (où l'exécution de commande et le transfert de fichier peuvent être effectués via: TFTP, port série, ADB et d'autres protocoles ou outils. La BAD est utilisée dans l'exemple)

<!-- Source EN PDF p.19, unit 121 -->

#### 3.1.1 Android {#311-android}

<!-- Source EN PDF p.19, unit 122 -->

##### 3.1.1.1 RK356X & RK3588 {#3111-rk356x--rk3588}

<!-- Source EN PDF p.19, unit 123 -->

Pour les appareils qui peuvent être connectés à l'aide d'un réseau filaire:

<!-- Source EN PDF p.19, unit 124 -->

1. Connectez l'appareil au routeur avec un câble réseau

<!-- Source EN PDF p.19, unit 125 -->

2. Utilisez la commande ifconfig pour afficher l'adresse IP du périphérique

<!-- Source EN PDF p.19, unit 126 -->

3. Le PC est également connecté au même routeur (câblé ou sans fil)

<!-- Source EN PDF p.19, unit 127 -->

4. Vérifiez l'adresse IP du PC et utilisez ping sur la ligne de commande du PC ou du périphérique pour confirmer que le chemin réseau est normal

<!-- Source EN PDF p.19, unit 128 -->

Pour les appareils qui ne peuvent pas être connectés par un réseau filaire (tablettes, etc.):

<!-- Source EN PDF p.19, unit 129 -->

1. Connectez le PC et l'EVB avec un câble USB (le même port que la BAD)

<!-- Source EN PDF p.19, unit 130 -->

2. Allumez la puissance et entrez dans le système

<!-- Source EN PDF p.19, unit 131 -->

3. Ouvrir les paramètres

<!-- Source EN PDF p.19, unit 132 -->

4. Entrez Réseau et Internet

<!-- Source EN PDF p.19, unit 133 -->

5. Entrez dans Hotspot &tethering

<!-- Source EN PDF p.19, unit 134 -->

6. Allumez la fixation USB

<!-- Source EN PDF p.19, unit 135 -->

7. coque adb dans le côté du dispositif

<!-- Source EN PDF p.19, unit 136 -->

8. Exécuter ifconfig usb0 pour afficher l'adresse IP

<!-- Source EN PDF p.19, unit 137 -->

9. Utilisez ping sur la ligne de commande du côté PC ou périphérique pour confirmer que le chemin réseau est normal

<!-- Source EN PDF p.20, unit 138 -->

Opérations nécessaires pour exécuter rkaiq_tool_server (si l'application de service requise et d'autres fichiers dépendants existent déjà dans le chemin correspondant du côté de l'appareil, il suffit d'exécuter directement rkaiq_tool_server):

<!-- Source EN PDF p.20, unit 139 -->

1. Compiler et obtenir rkaiq_tool_server et rkaiq_3A_server dans le SDK

<!-- Source EN PDF p.20, unit 140 -->

2. Chemin dans SDK: externe/rkaiq_tool_server, le firmware doit être la version utilisateur-debug

<!-- Source EN PDF p.20, unit 141 -->

3. Poussez le fichier android.hardware.camera.provider@2.4-service.rc dans /vendor/etc/init/ sur le tableau sous le chemin

<!-- Source EN PDF p.20, unit 142 -->

4. Saisissez le chemin /vendor/etc/init/ et exécutez la commande pour modifier les permissions: chmod 644 android.hardware.camera.provider@2.4-service.rc

<!-- Source EN PDF p.20, unit 143 -->

5. Poussez rkaiq_tool_server et rkaiq_3A_server dans le chemin /vendor/bin/ de la carte

<!-- Source EN PDF p.20, unit 144 -->

6. Saisissez le chemin /vendor/bin/ et exécutez la commande pour modifier les permissions : chmod 755 rkaiq_tool_server (et rkaiq_3A_server)

<!-- Source EN PDF p.20, unit 145 -->

7. Exécuter la commande rinçage cache : synchron

<!-- Source EN PDF p.20, unit 146 -->

8. Redémarrer le périphérique

<!-- Source EN PDF p.20, unit 147 -->

9. Exécuter la commande : setenforce 0

<!-- Source EN PDF p.20, unit 148 -->

10. Ouvrez l'appareil photo apk

<!-- Source EN PDF p.20, unit 149 -->

11. Exécuter rkaiq_tool_server

<!-- Source EN PDF p.20, unit 150 -->

Exemple d'opération de la BAD:

<!-- Source EN PDF p.20, unit 151 -->

```sh
#The following commands are run in cmd on the PC side
adb root
adb remount
adb push android.hardware.camera.provider@2.4-service.rc /vendor/etc/init/
adb push rkaiq_tool_server /vendor/bin/
adb shell

# The following commands are executed in adb shell terminal
chmod 644 /vendor/etc/init/android.hardware.camera.provider@2.4-service.rc
chmod 755 /vendor/bin/rkaiq_tool_server
sync
reboot

# After restart, enter adb shell again
# disable SELinux
setenforce 0
# Manually run the camera apk first
# Then run tool server
/vendor/bin/rkaiq_tool_server &
```

<!-- Source EN PDF p.20, unit 152 -->

Pour plusieurs caméras, par exemple:

<!-- Source EN PDF p.20, unit 153 -->

```sh
#If there are 2 sensors in the device and you need to switch to another sensor for tuning, run tool server as follows:
/vendor/bin/rkaiq_tool_server -d 1 &
```

<!-- Source EN PDF p.21, unit 154 -->

Remarque : Après avoir poussé la version initiale des paramètres IQ générés par la fonction -New, utilisez les opérations suivantes pour réinitialiser l'application de la caméra et lancer ToolServer à nouveau. Si il y a des problèmes anormaux tels que le crash, bloqué, l'échec de l'accordage en ligne, incapable de prévisualiser, etc., s'il vous plaît également essayer de reconnecter l'outil selon les étapes suivantes

<!-- Source EN PDF p.21, unit 155 -->

```sh
source /vendor/etc/camera/reset_camera.sh
# run camera apk
/vendor/bin/rkaiq_tool_server &
```

<!-- Source EN PDF p.21, unit 156 -->

#### 3.1.2 Linux {#312-linux}

<!-- Source EN PDF p.21, unit 157 -->

##### 3.1.2.1 RK356X & RK3588 & RV1106 {#3121-rk356x--rk3588--rv1106}

<!-- Source EN PDF p.21, unit 158 -->

Pour les appareils qui peuvent être connectés à l'aide d'un réseau filaire:

<!-- Source EN PDF p.21, unit 159 -->

1. Connectez l'appareil au routeur avec un câble réseau

<!-- Source EN PDF p.21, unit 160 -->

2. Utilisez la commande ifconfig pour afficher l'adresse IP du périphérique

<!-- Source EN PDF p.21, unit 161 -->

3. Le PC est également connecté au même routeur (câblé ou sans fil)

<!-- Source EN PDF p.21, unit 162 -->

4. Vérifiez l'adresse IP du PC et utilisez ping sur la ligne de commande du PC ou du périphérique pour confirmer que le chemin réseau est normal

<!-- Source EN PDF p.21, unit 163 -->

Pour les appareils qui ne peuvent pas être connectés par un réseau filaire:

<!-- Source EN PDF p.21, unit 164 -->

1. Essayez de démarrer le service RNDIS

<!-- Source EN PDF p.21, unit 165 -->

2. Utilisez la commande ifconfig pour afficher l'adresse IP du périphérique

<!-- Source EN PDF p.21, unit 166 -->

3. Utilisez ping sur la ligne de commande du côté PC ou périphérique pour confirmer que le chemin réseau est normal

<!-- Source EN PDF p.21, unit 167 -->

Opérations nécessaires pour exécuter rkaiq_tool_server (si l'application de service requise et d'autres fichiers dépendants existent déjà dans le chemin correspondant du côté de l'appareil, il suffit d'exécuter directement rkaiq_tool_server):

<!-- Source EN PDF p.21, unit 168 -->

1. Compiler et obtenir rkaiq_tool_server et librkmedia.so dans le SDK

<!-- Source EN PDF p.21, unit 169 -->

2. Poussez le fichier librkmedia.so dans le chemin /data/ du panneau

<!-- Source EN PDF p.21, unit 170 -->

3. Saisissez le chemin /data/ et exécutez la commande d'autorisation de modification: chmod 777 librkmedia.so

<!-- Source EN PDF p.21, unit 171 -->

4. Poussez le fichier rkaiq_tool_server dans le chemin /data/ du panneau

<!-- Source EN PDF p.21, unit 172 -->

5. Saisissez le chemin /data/ et exécutez la commande d'autorisation de modification: chmod 777 rkaiq_tool_server

<!-- Source EN PDF p.21, unit 173 -->

6. Exécuter la commande rinçage cache : synchron

<!-- Source EN PDF p.21, unit 174 -->

7. Redémarrer le périphérique

<!-- Source EN PDF p.21, unit 175 -->

8. Lancez l'application de la caméra

<!-- Source EN PDF p.21, unit 176 -->

9. Exécuter rkaiq_tool_server

<!-- Source EN PDF p.22, unit 177 -->

Exemple d'opération de la BAD:

<!-- Source EN PDF p.22, unit 178 -->

```sh
#The following commands are run in cmd on the PC side
adb root
adb remount
adb push librkmedia.so /data/
adb push rkaiq_tool_server /data/
adb shell

# The following commands are executed in adb shell
chmod 777 /data/rkaiq_tool_server
sync
reboot

# After restart, enter adb shell again
# Run the camera app first
/data/rkaiq_tool_server &
```

<!-- Source EN PDF p.22, unit 179 -->

### 3.2 Instructions pour les paramètres du serveur d'outils {#32-toolserver-parameter-instructions}

<!-- Source EN PDF p.22, unit 180 -->

Voici une brève description des paramètres et configurations de rkaiq_tool_server:

<!-- Source EN PDF p.22, unit 181 -->

-d: sélection du capteur, quand il y a plusieurs capteurs dans l'appareil qui doivent être réglés, vous pouvez utiliser le numéro de périphérique tel que 0/1/2 pour sélectionner quel capteur à utiliser. La valeur par défaut est 0. Pour la méthode de requête du numéro de périphérique spécifique, reportez-vous à la description suivante : media-ctl -p -d /dev/mediaX (X=0/1/2/3...) La sortie aura une structure topologique, et les nœuds qui y sont contenus contiennent le nom du capteur, par exemple : "m01_b_ov8858 2-0036", m01 correspond à mNN , NN est un index de capteur à 2 chiffres, puis la configuration du paramètre est -d 1, 1 correspond au NN ci-dessus, moins de 2 chiffres n'ont pas besoin d'ajouter 0 à l'avant

<!-- Source EN PDF p.22, unit 182 -->

-s: Sélectionnez le nœud vidéo pour la capture YUV. La valeur par défaut recherche automatiquement le noeud iqtool, ou elle peut être spécifiée manuellement à mainPath ou selfPath

<!-- Source EN PDF p.22, unit 183 -->

-r: Interrupteur RTSP, 0 est désactivé, 1 est activé, la valeur par défaut est 0, vous pouvez utiliser la fonction Démarrer RTSP dans CaptureTool après qu'il soit activé

<!-- Source EN PDF p.22, unit 184 -->

-i : chemin de fichier IQ, si le chemin est modifié, ce paramètre doit être modifié synchronement, il peut être ignoré lorsque le paramètre -r est 0

<!-- Source EN PDF p.22, unit 185 -->

-w/-h: Configurer la résolution de sortie d'aperçu du flux vidéo RTSP, la résolution sera mise à l'échelle en fonction de la taille de sortie ISP pour répondre aux exigences, la valeur par défaut est 1920/1080

<!-- Source EN PDF p.22, unit 186 -->

-n: Le nombre de tampons utilisés pour la capture en ligne de la Raw continue, la valeur par défaut est 4, il est recommandé d'augmenter ce paramètre lorsque vous devez capturer un grand nombre d'images continues Raw

<!-- Source EN PDF p.22, unit 187 -->

-f: Le taux d'envoi de la fonction hors ligne, la valeur par défaut est 10 images

<!-- Source EN PDF p.23, unit 188 -->

### 3.3 Configuration de la plate-forme et adresse IP {#33-platform-setting--ip-address}

<!-- Source EN PDF p.23, unit 189 -->

1. Ouvrez le RKISP Tuner, la fenêtre de configuration initiale comme indiqué à la figure 3-3-1.

<!-- Source EN PDF p.23, unit 190 -->

![Figure technique du PDF anglais, page 23](/docs/rockchip-iq-tools/assets/en-p023-figure-01.webp)

<!-- Source EN PDF p.23, unit 191 -->

Graphique 3-3-1

<!-- Source EN PDF p.23, unit 192 -->

2. Sélectionnez la puce, entrez l'adresse IP obtenue dans la section précédente, le numéro de port est 5543 par défaut (ne pas la modifier à moins qu'il y ait des exigences spéciales), veuillez vous assurer que rkaiq_tool_server fonctionne correctement, cliquez sur Connecter à rkaiq_tool_server, après la connexion, si besoin d'utiliser des outils tiers pour prévisualiser, veuillez consulter le point 3 du chapitre 3.7 pour des opérations spécifiques.

<!-- Source EN PDF p.23, unit 193 -->

3. Cliquez sur OK, l'interface utilisateur de réglage de la puce sélectionnée et de la version comme indiqué à la figure 3-3-2.

<!-- Source EN PDF p.23, unit 194 -->

![Figure technique du PDF anglais, page 23](/docs/rockchip-iq-tools/assets/en-p023-figure-02.webp)

<!-- Source EN PDF p.23, unit 195 -->

Graphique 3-3-2

<!-- Source EN PDF p.24, unit 196 -->

### 3.4 Générer de nouveaux capteurs et fichiers IQ {#34-generate-new-sensor-configuration-and-iq-file}

<!-- Source EN PDF p.24, unit 197 -->

1. Cliquez sur les boutons "Fichier" - "Nouveau".

<!-- Source EN PDF p.24, unit 198 -->

![Figure technique du PDF anglais, page 24](/docs/rockchip-iq-tools/assets/en-p024-figure-01.webp)

<!-- Source EN PDF p.24, unit 199 -->

Graphique 3-4-1

<!-- Source EN PDF p.24, unit 200 -->

![Figure technique du PDF anglais, page 24](/docs/rockchip-iq-tools/assets/en-p024-figure-02.webp)

<!-- Source EN PDF p.24, unit 201 -->

Graphique 3-4-2

<!-- Source EN PDF p.24, unit 202 -->

2. Cliquez sur le bouton « Nouveau » situé à droite de la liste des capteurs pour ouvrir la page d'information des capteurs.

<!-- Source EN PDF p.24, unit 203 -->

![Figure technique du PDF anglais, page 24](/docs/rockchip-iq-tools/assets/en-p024-figure-03.webp)

<!-- Source EN PDF p.24, unit 204 -->

Graphique 3-4-3

<!-- Source EN PDF p.25, unit 205 -->

3. Après avoir rempli l'information du capteur, cliquez sur le bouton "Fichier" - "Exporter vers la liste des capteurs".

<!-- Source EN PDF p.25, unit 206 -->

![Figure technique du PDF anglais, page 25](/docs/rockchip-iq-tools/assets/en-p025-figure-01.webp)

<!-- Source EN PDF p.25, unit 207 -->

Graphique 3-4-4

<!-- Source EN PDF p.25, unit 208 -->

4. Saisissez le nom du capteur enregistré et cliquez sur "OK" pour enregistrer la configuration.

<!-- Source EN PDF p.25, unit 209 -->

![Figure technique du PDF anglais, page 25](/docs/rockchip-iq-tools/assets/en-p025-figure-02.webp)

<!-- Source EN PDF p.25, unit 210 -->

Graphique 3-4-5

<!-- Source EN PDF p.25, unit 211 -->

5. Fermez la page de configuration, nous pouvons voir le nouveau nom de capteur dans la liste des capteurs dans la fenêtre Nouveau fichier IQ généré.

<!-- Source EN PDF p.25, unit 212 -->

![Figure technique du PDF anglais, page 25](/docs/rockchip-iq-tools/assets/en-p025-figure-03.webp)

<!-- Source EN PDF p.25, unit 213 -->

Graphique 3-4-6

<!-- Source EN PDF p.25, unit 214 -->

6. Sélectionnez le capteur et cliquez sur le « Générer le fichier IQ », un fichier IQ est généré.

<!-- Source EN PDF p.25, unit 215 -->

### 3.5 Charger et enregistrer les paramètres et la sélection des scènes {#35-load-and-save-parameters--scene-selection}

<!-- Source EN PDF p.25, unit 216 -->

1. Cliquez sur le "Fichier" - "Ouvrir..." et sélectionnez le fichier IQ que vous voulez charger.

<!-- Source EN PDF p.25, unit 217 -->

![Figure technique du PDF anglais, page 25](/docs/rockchip-iq-tools/assets/en-p025-figure-04.webp)

<!-- Source EN PDF p.25, unit 218 -->

Graphique 3-5-1

<!-- Source EN PDF p.26, unit 219 -->

2. Dans la fenêtre Sélection des scènes, le nom de chaque groupe de scènes du fichier IQ sera affiché, sélectionnera la scène que vous souhaitez mettre en ligne, et cliquera sur OK.

<!-- Source EN PDF p.26, unit 220 -->

![Figure technique du PDF anglais, page 26](/docs/rockchip-iq-tools/assets/en-p026-figure-01.webp)

<!-- Source EN PDF p.26, unit 221 -->

Graphique 3-5-2

<!-- Source EN PDF p.26, unit 222 -->

3. À ce stade, le fichier IQ sera comparé aux paramètres du modèle d'assurance-chômage, leurs différences seront dans la liste des différents membres. La liste de gauche montre les paramètres manquants dans le fichier IQ, et la liste de droite montre les paramètres existants dans le fichier IQ, mais ont été supprimés ou renommés dans le modèle d'interface utilisateur;

<!-- Source EN PDF p.26, unit 223 -->

![Figure technique du PDF anglais, page 26](/docs/rockchip-iq-tools/assets/en-p026-figure-02.webp)

<!-- Source EN PDF p.26, unit 224 -->

Graphique 3-5-3

<!-- Source EN PDF p.27, unit 225 -->

4. Cliquez sur "Fichier" - "Enregistrer sous...", comme le montre la figure 3-5-4 et 3-5-5, nous pouvons enregistrer les paramètres aux paramètres de scène sélectionnés à l'étape 2, ou enregistrer comme un nouveau paramètre de scène, ne prendre en charge que les paramètres de modules sélectionnés, et afficher les paramètres modifiés dans la liste à droite pour référence.

<!-- Source EN PDF p.27, unit 226 -->

![Figure technique du PDF anglais, page 27](/docs/rockchip-iq-tools/assets/en-p027-figure-01.webp)

<!-- Source EN PDF p.27, unit 227 -->

Graphique 3-5-4

<!-- Source EN PDF p.27, unit 228 -->

![Figure technique du PDF anglais, page 27](/docs/rockchip-iq-tools/assets/en-p027-figure-02.webp)

<!-- Source EN PDF p.27, unit 229 -->

Graphique 3-5-5

<!-- Source EN PDF p.27, unit 230 -->

### 3.6 Modifier l'information du capteur {#36-edit-sensor-information}

<!-- Source EN PDF p.27, unit 231 -->

1. Reportez-vous aux étapes de la section précédente pour charger un fichier de paramètres IQ.

<!-- Source EN PDF p.27, unit 232 -->

2. Cliquez sur "Tuning" - "Modifier l'information du capteur" pour ouvrir l'interface de configuration de Sensor Info.

<!-- Source EN PDF p.27, unit 233 -->

![Figure technique du PDF anglais, page 27](/docs/rockchip-iq-tools/assets/en-p027-figure-03.webp)

<!-- Source EN PDF p.27, unit 234 -->

Graphique 3-6-1

<!-- Source EN PDF p.28, unit 235 -->

![Figure technique du PDF anglais, page 28](/docs/rockchip-iq-tools/assets/en-p028-figure-01.webp)

<!-- Source EN PDF p.28, unit 236 -->

Graphique 3-6-2

<!-- Source EN PDF p.28, unit 237 -->

3. Cliquez sur "Fichier" - "Importer à partir de la liste des capteurs".

<!-- Source EN PDF p.28, unit 238 -->

![Figure technique du PDF anglais, page 28](/docs/rockchip-iq-tools/assets/en-p028-figure-02.webp)

<!-- Source EN PDF p.28, unit 239 -->

Graphique 3-6-3

<!-- Source EN PDF p.28, unit 240 -->

4. Sélectionnez le capteur comme indiqué ci-dessous :

<!-- Source EN PDF p.28, unit 241 -->

![Figure technique du PDF anglais, page 28](/docs/rockchip-iq-tools/assets/en-p028-figure-03.webp)

<!-- Source EN PDF p.28, unit 242 -->

Graphique 3-6-4

<!-- Source EN PDF p.29, unit 243 -->

5. Cliquez sur "OK" pour importer les paramètres de configuration.

<!-- Source EN PDF p.29, unit 244 -->

6. Fermez la fenêtre "Information sur le capteur".

<!-- Source EN PDF p.29, unit 245 -->

7. Lorsque le nom du capteur ne peut être trouvé dans la liste des capteurs, l'utilisateur peut se référer à la fiche de données du capteur pour créer une nouvelle configuration dans la fenêtre Information du capteur.

<!-- Source EN PDF p.29, unit 246 -->

### 3.7 Capturer des images brutes et des images YUV {#37-capture-raw-and-yuv-images}

<!-- Source EN PDF p.29, unit 247 -->

#### 3.7.1 Capturer l'image brute hors ligne {#371-capture-raw-image-offline}

<!-- Source EN PDF p.29, unit 248 -->

1. Cliquez sur "Outils" - "outil de capture RK".

<!-- Source EN PDF p.29, unit 249 -->

![Figure technique du PDF anglais, page 29](/docs/rockchip-iq-tools/assets/en-p029-figure-01.webp)

<!-- Source EN PDF p.29, unit 250 -->

Graphique 3-7-1-1

<!-- Source EN PDF p.29, unit 251 -->

2. Assurez-vous que l'adresse IP du périphérique est saisie correctement, cliquez sur le bouton "État du périphérique", si le Tuner est connecté avec rkaiq_tool_server correctement, il imprimera "Le périphérique est prêt"

<!-- Source EN PDF p.29, unit 252 -->

![Figure technique du PDF anglais, page 29](/docs/rockchip-iq-tools/assets/en-p029-figure-02.webp)

<!-- Source EN PDF p.29, unit 253 -->

Graphique 3-7-1-2

<!-- Source EN PDF p.29, unit 254 -->

3. Cliquez sur Démarrer RTSP Streaming pour activer la caméra et démarrer RTSP streaming vidéo (facultatif)

<!-- Source EN PDF p.30, unit 255 -->

1) Android: Après avoir cliqué sur Démarrer le streaming RTSP, vous pouvez utiliser un outil de lecture tiers pour ouvrir rtsp://192.168.10.104:1234/v pour prévisualiser. A ce moment, l'appareil photo apk sur l'appareil sera déconnecté, si vous voulez utiliser l'appareil photo, veuillez cliquer sur Arrêter le streaming RTSP d'abord, puis cliquez sur Changer de mode d'écoute pour ouvrir l'appareil photo.

<!-- Source EN PDF p.30, unit 256 -->

2) Linux: Si d'autres appareils photo sont en cours d'exécution sur le tableau, quittez-le et lancez ToolServer. Après avoir cliqué sur Démarrer RTSP Streaming, vous pouvez utiliser directement un outil de lecture tiers pour ouvrir rtsp://192.168.10.104/live/0 pour l'aperçuner.

<!-- Source EN PDF p.30, unit 257 -->

4. Sélectionnez le nom du capteur pour l'accordage.

<!-- Source EN PDF p.30, unit 258 -->

![Figure technique du PDF anglais, page 30](/docs/rockchip-iq-tools/assets/en-p030-figure-01.webp)

<!-- Source EN PDF p.30, unit 259 -->

Graphique 3-7-1-3

<!-- Source EN PDF p.30, unit 260 -->

5. Choisissez la résolution correcte, la source lumineuse et le nom du module à distinguer en cours d'utilisation.

<!-- Source EN PDF p.30, unit 261 -->

6. Configurez des paramètres tels que Gain, Temps d'exposition et nombre.

<!-- Source EN PDF p.30, unit 262 -->

7. Cliquez sur le bouton Démarrer la capture manuelle.

<!-- Source EN PDF p.30, unit 263 -->

8. L'image brute capturée sera dans le Raw Preview & Statistics sur le côté droit.

<!-- Source EN PDF p.30, unit 264 -->

9. L'information histographique, la luminosité maximale/minimum/moyenne, le gain global de wb, etc. peuvent également être trouvés ici.

<!-- Source EN PDF p.30, unit 265 -->

10. Les images brutes sont stockées dans ./raw_capture/nom du module/ par défaut.

<!-- Source EN PDF p.31, unit 266 -->

![Figure technique du PDF anglais, page 31](/docs/rockchip-iq-tools/assets/en-p031-figure-01.webp)

<!-- Source EN PDF p.31, unit 267 -->

Figure 3-7-1-4 Capture une image brute à cadre unique avec gain=5x ExpTime=0.01s

<!-- Source EN PDF p.31, unit 268 -->

#### 3.7.2 Capturer l'image YUV en ligne {#372-capture-yuv-image-online}

<!-- Source EN PDF p.31, unit 269 -->

1. Ouvrez l'application de la caméra et assurez-vous que l'aperçu de l'appareil fonctionne correctement.

<!-- Source EN PDF p.31, unit 270 -->

2. Lancez ToolServer, entrez l'adresse IP de l'outil et connectez-vous à l'appareil.

<!-- Source EN PDF p.31, unit 271 -->

3. Passez à la capture en ligne, entrez le nom dans le nom du capteur, il deviendra le préfixe du nom de fichier YUV.

<!-- Source EN PDF p.31, unit 272 -->

4. Lorsque nous avons besoin de capturer des images continues, configurez le nombre dans Frame Num.

<!-- Source EN PDF p.31, unit 273 -->

5. Cliquez sur Capture YUV, l'image peut être prévisualisée, le fichier sera stocké dans raw_capture/yuv/, comme le montre la figure 3-7-2-1:

<!-- Source EN PDF p.31, unit 274 -->

![Figure technique du PDF anglais, page 31](/docs/rockchip-iq-tools/assets/en-p031-figure-02.webp)

<!-- Source EN PDF p.31, unit 275 -->

Graphique 3-7-2-1

<!-- Source EN PDF p.32, unit 276 -->

#### 3.7.3 Capturer l'image brute en ligne {#373-capture-raw-image-online}

<!-- Source EN PDF p.32, unit 277 -->

1. Ouvrez l'application de la caméra et assurez-vous que l'aperçu sur l'appareil fonctionne

<!-- Source EN PDF p.32, unit 278 -->

2. Lancer ToolServer, entrer l'adresse IP dans le côté de l'outil et se connecter à l'appareil

<!-- Source EN PDF p.32, unit 279 -->

3. Passez à la capture en ligne, entrez le nom dans le nom du capteur, il deviendra le préfixe du nom du fichier Raw

<!-- Source EN PDF p.32, unit 280 -->

4. Lorsque nous avons besoin de capturer des images continues , configurer le nombre dans Frame Num

<!-- Source EN PDF p.32, unit 281 -->

5. Cliquez sur Capture Raw, l'image peut être vue sur l'aperçu, le fichier sera stocké dans raw_capture/, comme le montre la figure 3-7-3-1:

<!-- Source EN PDF p.32, unit 282 -->

![Figure technique du PDF anglais, page 32](/docs/rockchip-iq-tools/assets/en-p032-figure-01.webp)

<!-- Source EN PDF p.32, unit 283 -->

Graphique 3-7-3-1

<!-- Source EN PDF p.32, unit 284 -->

A propos du nombre maximum de cadres consécutifs pour capturer Raw en ligne

<!-- Source EN PDF p.32, unit 285 -->

Le nombre maximal de cadres consécutifs dépend du nombre de tampons de cache appliqués. Ce paramètre peut être configuré par le paramètre -n de ToolServer. Plus le nombre de tampons est grand, plus les cadres consécutifs peuvent être capturés en une seule performance. Lorsque le nombre de tampons est inférieur au nombre de cadres capturés, les cadres peuvent être supprimés. Le nombre de tampons qui peuvent être configurés dépend également du nombre de caches et de la taille de la mémoire attribuée par le noyau. Pour la partie noyau, veuillez vous référer à l'exemple suivant:

<!-- Source EN PDF p.33, unit 286 -->

![Figure technique du PDF anglais, page 33](/docs/rockchip-iq-tools/assets/en-p033-figure-01.webp)

L'image du patch est entièrement transcrite ci-dessous; l'original reste à comparer. Il s'agit d'un fragment source, et non d'un patch garanti pour un noyau arbitraire.

```diff
diff --git a/include/media/videobuf2-core.h b/include/media/videobuf2-core.h
index 3f4f171..ee359c5 100644
--- a/include/media/videobuf2-core.h
+++ b/include/media/videobuf2-core.h
@@ -19,7 +19,7 @@
 #include <linux/bitops.h>
 #include <media/media-request.h>

-#define VB2_MAX_FRAME (64)
+#define VB2_MAX_FRAME (128)
 #define VB2_MAX_PLANES (8)

 /**
diff --git a/include/uapi/linux/videodev2.h b/include/uapi/linux/videodev2.h
index d900af7..592fccc 100644
--- a/include/uapi/linux/videodev2.h
+++ b/include/uapi/linux/videodev2.h
@@ -70,7 +70,7 @@
 /*
  * Common stuff for both V4L1 and V4L2
  * Moved from videodev.h
  */
-#define VIDEO_MAX_FRAME        64
+#define VIDEO_MAX_FRAME        128
 #define VIDEO_MAX_PLANES       8
```

<!-- Source EN PDF p.34, unit 287 -->

## 4 Descriptions de l'étalonnage {#4-descriptions-of-calibration}

<!-- Source EN PDF p.34, unit 288 -->

Le travail d'étalonnage de chaque module comporte trois parties:

<!-- Source EN PDF p.34, unit 289 -->

1. Capturer les images : Selon les besoins de chaque module, utiliser l'exposition appropriée pour capturer l'image brute du tableau ou de la scène d'étalonnage.

<!-- Source EN PDF p.34, unit 290 -->

2. Calculer les paramètres d'étalonnage : importer des images brutes, calculer les paramètres d'étalonnage et les modules individuels peuvent affiner certains paramètres au besoin.

<!-- Source EN PDF p.34, unit 291 -->

3. Confirmez et enregistrez les paramètres : selon les normes de chaque module, vérifiez si les paramètres d'étalonnage sont corrects.

<!-- Source EN PDF p.34, unit 292 -->

### 4.1 Capturer des images brutes {#41-capture-raw-images}

<!-- Source EN PDF p.34, unit 293 -->

Se reporter aux étapes d'exploitation de la section 3.6.

<!-- Source EN PDF p.34, unit 294 -->

### 4.2 Étalonnage BLC {#42-blc-calibration}

<!-- Source EN PDF p.34, unit 295 -->

#### 4.2.1 Principes fondamentaux {#421-basic-principles}

<!-- Source EN PDF p.34, unit 296 -->

Comme le capteur a un niveau noir, il a aussi une certaine tension de sortie lorsqu'il n'y a pas de lumière externe, et la sortie finale du capteur doit être soustraite de cette valeur. Pour mesurer cette valeur, certains pixels qui ne sont pas exposés du tout sont réservés. En lisant la taille de ces valeurs de pixels, le niveau optique noir peut être obtenu en temps réel. Pour l'instant, la sortie du capteur est : Raw = Entrée du capteur - Optique Niveau Noir

<!-- Source EN PDF p.34, unit 297 -->

En outre, compte tenu du rapport signal-bruit de la sortie du capteur, un socle est généralement placé sur la sortie du capteur, et la sortie à ce moment est : Raw = Entrée du capteur - Niveau optique noir - Pédestal

<!-- Source EN PDF p.34, unit 298 -->

En raison des différentes configurations du capteur, pour le module BLC, la valeur de correction finale BLC peut être obtenue en saisissant les données RAW dans la scène noire complète.

<!-- Source EN PDF p.34, unit 299 -->

La valeur de correction ici est principalement affectée par Gain et Température, donc il faut l'étalonnage séparément à différentes ISO. Puisque BLC est un offset, d'autres modules doivent déduire le offset lors de l'étalonnage, sinon les paramètres d'étalonnage corrects ne peuvent pas être obtenus.

<!-- Source EN PDF p.34, unit 300 -->

Plateforme RV1106 : Afin de conserver plus d'informations sombres pendant la réduction du bruit Bayer2D et Bayer3D, le module BLC ajoute la configuration de capteur OB, qui est le socle mentionné ci-dessus. Certains fabricants prennent en charge la configuration dans la séquence du pilote, Certains sont des valeurs fixes, qui peuvent

<!-- Source EN PDF p.35, unit 301 -->

être confirmé en interrogeant la fiche technique ou le code du pilote. Si la valeur est difficile à confirmer, vous pouvez utiliser la valeur de référence de la section 4.2.4 ou la valeur moyenne BLC de chaque canal calculée en utilisant Gain=1x.

<!-- Source EN PDF p.35, unit 302 -->

#### 4.2.2 Exigences relatives aux images brutes {#422-raw-image-requirements}

<!-- Source EN PDF p.35, unit 303 -->

1. Couvrez la lentille lors de la capture, assurez-vous qu'aucune lumière n'entre.

<!-- Source EN PDF p.35, unit 304 -->

2. Capturer doit traverser Gain=1x, 2x, 4x, 8x, 16x...Max (si le pilote supporte le gain maximum à 40x, puis Max=32).

<!-- Source EN PDF p.35, unit 305 -->

3. Le temps d'exposition n'affecte pas l'étalonnage BLC et peut être unifié à 10ms.

<!-- Source EN PDF p.35, unit 306 -->

#### 4.2.3 Capturer l'image brute {#423-capture-raw-image}

<!-- Source EN PDF p.35, unit 307 -->

1. Ouvrez l'outil de capture RK, consultez les instructions des sections 3.1 et 3.2, connectez-vous à l'appareil, sélectionnez « & #160; non connu & #160; » (sans lumière) pour le nom de la source lumineuse et BLC pour le nom du module.

<!-- Source EN PDF p.35, unit 308 -->

2. Placer le dispositif ou le module dans un environnement sans lumière, et utiliser un chiffon noir, un couvercle de lentille, etc. pour couvrir la lentille étroitement.

<!-- Source EN PDF p.35, unit 309 -->

3. Cochez Étape et 2^n sur la page d'exposition manuelle, selon Gagner Gagner Gagner Gagner = 1.0 et Gagner End =Max et ExpTime = 0.010.

<!-- Source EN PDF p.35, unit 310 -->

4. Cliquez sur Démarrer Capture manuelle pour capturer l'image brute en étapes de 2 à la puissance Nth.

<!-- Source EN PDF p.35, unit 311 -->

5. L'image brute capturée s'affiche sur le côté droit, sélectionnez l'image que vous voulez voir en changeant la boîte déroulante.

<!-- Source EN PDF p.35, unit 312 -->

![Figure technique du PDF anglais, page 35](/docs/rockchip-iq-tools/assets/en-p035-figure-01.webp)

<!-- Source EN PDF p.35, unit 313 -->

Graphique 4-2-3-1

<!-- Source EN PDF p.36, unit 314 -->

#### 4.2.4 Procédure d ' étalonnage {#424-calibration-procedure}

<!-- Source EN PDF p.36, unit 315 -->

![Figure technique du PDF anglais, page 36](/docs/rockchip-iq-tools/assets/en-p036-figure-01.webp)

<!-- Source EN PDF p.36, unit 316 -->

Figure 4-2-4-1 Résultats de l'étalonnage BLC

<!-- Source EN PDF p.36, unit 317 -->

1. Ouvrez l'outil d'étalonnage, cliquez sur Modifier les options dans la partie supérieure gauche de l'interface, ouvrez l'interface de configuration et entrez la taille, la largeur du bit et l'ordre de la baissière de l'image brute.

<!-- Source EN PDF p.36, unit 318 -->

2. Sélectionnez la page BLC, cliquez sur Charger des fichiers bruts, et sélectionnez un dossier pour stocker les images brutes.

<!-- Source EN PDF p.36, unit 319 -->

3. L'image brute importée sera affichée dans la liste à droite.

<!-- Source EN PDF p.36, unit 320 -->

4. Cliquez sur Calibrer pour démarrer. Plateforme RV1106 : Le calibrage en mode linéaire doit d'abord entrer la valeur du capteur OB. Nous énumérons quelques valeurs OB couramment utilisées pour référence :

<!-- Source EN PDF p.36, unit 321 -->

| Fabricants | Valeur OB pour référence |
| --- | --- |
| Le Conseil de l'Europe | 256 |
| omniVision(ov/os) | 256 |
| Samsung(s5k) | 256 |
| SmartSens(sc) | 256 |
| Sony(imx) | La séquence du pilote peut être configurée, il est recommandé de se référer au code DataSheet et au code du pilote, selon le cas. |

<!-- Source EN PDF p.36, unit 322 -->

5. La courbe de niveau noir obtenue à partir de l'étalonnage est affichée sur l'axe supérieur.

<!-- Source EN PDF p.36, unit 323 -->

6. La valeur BLC obtenue à partir de l'étalonnage sera dans le tableau, cliquez sur Enregistrer. Remarques:

<!-- Source EN PDF p.36, unit 324 -->

1. Si le dispositif lui-même a des indicateurs de lumière de puissance et d'état, etc., attention à l'existence de fuites de lumière.

<!-- Source EN PDF p.36, unit 325 -->

2. Une valeur BLC incorrecte affectera les résultats de l'étalonnage de tous les modules suivants. Veuillez vous assurer que les résultats BLC sont corrects avant d'effectuer l'étalonnage ultérieur.

<!-- Source EN PDF p.37, unit 326 -->

### 4.3 Étalonnage LSC {#43-lsc-calibration}

<!-- Source EN PDF p.37, unit 327 -->

#### 4.3.1 Principes fondamentaux {#431-basic-principles}

<!-- Source EN PDF p.37, unit 328 -->

L'ombrage de luma est causé par les propriétés optiques de l'objectif. Pour l'objectif entier, pensez-y comme une lentille convexe. Puisque la capacité de collecte de lumière du centre de la lentille convexe est beaucoup plus grande que celle de son coin, l'intensité lumineuse au centre du capteur est plus grande que celle dans les zones d'angle. Pour une caméra non perturbée, l'atténuation de l'éclairage autour de l'image suit la formule suivante:

<!-- Source EN PDF p.37, unit 329 -->

![Figure technique du PDF anglais, page 37](/docs/rockchip-iq-tools/assets/en-p037-figure-01.webp)

<!-- Source EN PDF p.37, unit 330 -->

`cos^4(theta)`

<!-- Source EN PDF p.37, unit 331 -->

#### 4.3.2 Exigences relatives aux images brutes {#432-raw-image-requirements}

<!-- Source EN PDF p.37, unit 332 -->

1. Lors de la capture, couvrir la lentille avec un diffuseur (ou utiliser une boîte à lumière DNP, une sphère d'intégration et d'autres équipements).

<!-- Source EN PDF p.37, unit 333 -->

2. Capturer dans une boîte à lumière avec éclairage standard, nous vous recommandons de calibrer 7 sources lumineuses: HZ, A, FCF, TL84, D50, D65, D75.

<!-- Source EN PDF p.37, unit 334 -->

3. Pour empêcher la source de lumière AC de générer Flicker, il est recommandé d'utiliser un multiple entier de 10ms pour configurer le temps d'exposition.

<!-- Source EN PDF p.37, unit 335 -->

4. La luminosité maximale de l'image brute est d'environ 200 (8bit), et la luminosité minimale devrait être significativement plus grande que la valeur de niveau noir étalonnée dans la section précédente.

<!-- Source EN PDF p.37, unit 336 -->

5. Nous vous recommandons d'utiliser le diffuseur comme indiqué ci-dessous:

<!-- Source EN PDF p.37, unit 337 -->

![Figure technique du PDF anglais, page 37](/docs/rockchip-iq-tools/assets/en-p037-figure-02.webp)

<!-- Source EN PDF p.37, unit 338 -->

Figure 4-3-2-1 Diffuseur Opal

<!-- Source EN PDF p.37, unit 339 -->

#### 4.3.3 Capturer l'image brute {#433-capture-raw-image}

<!-- Source EN PDF p.37, unit 340 -->

1. Ouvrez l'outil de capture RK, consultez les instructions des sections 3.1 et 3.2, connectez-vous à l'appareil et sélectionnez LSC comme nom de module.

<!-- Source EN PDF p.37, unit 341 -->

2. Placez le module dans la boîte à lumière, passez à la lumière HZ et placez le diffuseur près de l'objectif.

<!-- Source EN PDF p.38, unit 342 -->

3. Sélectionnez la source lumineuse HZ, vérifiez l'exposition à la recherche par Max Luma (8bit) sur la page Exposition automatique, vérifiez Anti Flicker (50hz), et configurez la luminosité maximale de la cible sur la droite jusqu'à 200±10%, Numéro de cadre = 1.

<!-- Source EN PDF p.38, unit 343 -->

4. Cliquez sur Démarrer Capture automatique pour capturer une image brute, pendant laquelle l'outil sélectionnera automatiquement l'exposition appropriée jusqu'à ce qu'elle réponde à la luminosité maximale prédéfinie.

<!-- Source EN PDF p.38, unit 344 -->

5. Passez la source lumineuse à A, changez le nom de la source lumineuse à A et répétez l'étape 4 jusqu'à ce que toutes les sources lumineuses soient terminées.

<!-- Source EN PDF p.38, unit 345 -->

![Figure technique du PDF anglais, page 38](/docs/rockchip-iq-tools/assets/en-p038-figure-01.webp)

<!-- Source EN PDF p.38, unit 346 -->

Graphique 4-3-3-1

<!-- Source EN PDF p.38, unit 347 -->

#### 4.3.4 Procédure d ' étalonnage {#434-calibration-procedure}

<!-- Source EN PDF p.38, unit 348 -->

1. Ouvrez l'outil d'étalonnage, cliquez sur les Options d'édition dans le coin supérieur gauche, ouvrez l'interface de configuration et entrez la taille, la largeur du bit et l'ordre de la baieuse de l'image brute.

<!-- Source EN PDF p.38, unit 349 -->

2. Sélectionnez le LSC et cliquez sur le Charger les fichiers bruts pour importer toutes les images brutes.

<!-- Source EN PDF p.38, unit 350 -->

3. L'image brute importée sera affichée dans la fenêtre ci-dessus.

<!-- Source EN PDF p.38, unit 351 -->

4. Modifier la chute de lumière à 100%.

<!-- Source EN PDF p.38, unit 352 -->

5. Cliquez sur Calibrer pour démarrer.

<!-- Source EN PDF p.38, unit 353 -->

6. Après l'étalonnage, nous pouvons voir l'image brute de chaque source de lumière sur la page de résultat.

<!-- Source EN PDF p.38, unit 354 -->

7. Cliquez sur Enregistrer.

<!-- Source EN PDF p.38, unit 355 -->

8. Modifier la chute de lumière à 70%, répéter les étapes 5 ~7.

<!-- Source EN PDF p.39, unit 356 -->

![Figure technique du PDF anglais, page 39](/docs/rockchip-iq-tools/assets/en-p039-figure-01.webp)

<!-- Source EN PDF p.39, unit 357 -->

Graphique 4-3-4-1

<!-- Source EN PDF p.39, unit 358 -->

![Figure technique du PDF anglais, page 39](/docs/rockchip-iq-tools/assets/en-p039-figure-02.webp)

<!-- Source EN PDF p.39, unit 359 -->

Graphique 4-3-4-2

<!-- Source EN PDF p.39, unit 360 -->

Notes: L'outil peut ne pas être en mesure de trouver des paramètres d'exposition appropriés parce que la lumière est trop lumineuse ou trop sombre. Dans ce cas, nous pouvons nous référer aux solutions suivantes:

<!-- Source EN PDF p.39, unit 361 -->

1. Régler la luminosité de la source lumineuse.

<!-- Source EN PDF p.39, unit 362 -->

2. Utiliser le filtre ND.

<!-- Source EN PDF p.40, unit 363 -->

3. Régler l'orientation de la lentille.

<!-- Source EN PDF p.40, unit 364 -->

4. Modifier la plage de gains ou la plage d'exp.

<!-- Source EN PDF p.40, unit 365 -->

5. Régler la luminosité maximale ou la valeur seuil pour l'exposition automatique.

<!-- Source EN PDF p.40, unit 366 -->

6. Utiliser plutôt l'exposition manuelle (la norme minimale pour la sélection est que la luminosité minimale est significativement plus grande que la valeur de niveau noir étalonnée dans la section précédente).

<!-- Source EN PDF p.40, unit 367 -->

### 4.4 Étalonnage AWB {#44-awb-calibration}

<!-- Source EN PDF p.40, unit 368 -->

#### 4.4.1 Introduction {#441-introduction}

<!-- Source EN PDF p.40, unit 369 -->

Étalonner les conditions de point blanc de brut dans XY, UV, YUV, le paramètre simple algorithme de couleur et le gain de balance blanche sous source lumineuse standard.

<!-- Source EN PDF p.40, unit 370 -->

#### 4.4.2 Exigences relatives aux images brutes {#442-raw-image-requirements}

<!-- Source EN PDF p.40, unit 371 -->

Préparations pour la capture d'images brutes:

<!-- Source EN PDF p.40, unit 372 -->

1. Équipement: X-Rite 24 ColorChecker, boîte à lumière (y compris D75, D65, D50, TL84, FCF, A, HZ)

<!-- Source EN PDF p.40, unit 373 -->

2. Réglez les paramètres d'exposition, de sorte que la valeur maximale du bloc blanc le plus lumineux de la couleur soit [150-240], le plus lumineux dans cette plage (si vous voulez utiliser la même image brute avec le CCM suivant, il devrait être plus foncé)

<!-- Source EN PDF p.40, unit 374 -->

3. Le ColorChecker occupe plus de 1/9 de l'écran Méthode de capture d'images brutes:

<!-- Source EN PDF p.40, unit 375 -->

1. Ouvrez l'outil de capture RK, reportez-vous aux chapitres 3.1 et 3.2, connectez-vous à l'appareil, le module sélectionne à CCM_AWB.

<!-- Source EN PDF p.40, unit 376 -->

2. Mettez l'appareil et le ColorChecker dans la boîte à lumière, ajustez leur position, faites le ColorChecker au centre de l'écran, capturez le plus grand possible, et ne déplacez pas l'appareil

<!-- Source EN PDF p.40, unit 377 -->

3. Ouvrez la boîte à lumière et basculez la source lumineuse vers la lumière HZ.

<!-- Source EN PDF p.40, unit 378 -->

4. Sélectionnez HZ, cochez Exposition à la recherche par Max Luma (8bit) sur la page Exposition automatique, cochez Anti Flicker (50hz), et configurer la luminosité maximale de la cible sur la droite à 200±10%, Nombre de cadres = 1. (Si à 1x Gain, 10ms multiples entiers ne peuvent pas capturer les images brutes, éteignez Anti-Flicker (50hz) et essayez à nouveau)

<!-- Source EN PDF p.41, unit 379 -->

![Figure technique du PDF anglais, page 41](/docs/rockchip-iq-tools/assets/en-p041-figure-01.webp)

<!-- Source EN PDF p.41, unit 380 -->

Graphique 4-4-2-1

<!-- Source EN PDF p.41, unit 381 -->

5. Cliquez sur Démarrer Capture automatique, l'outil sélectionnera automatiquement l'exposition appropriée jusqu'à ce que la luminosité maximale prédéfinie soit atteinte.

<!-- Source EN PDF p.41, unit 382 -->

6. Passez la source lumineuse à A, nommez la source lumineuse à A et répétez les étapes précédentes jusqu'à ce que toutes les sources lumineuses soient terminées.

<!-- Source EN PDF p.41, unit 383 -->

Par exemple, l'image brute de calibrage après la démosaiging est la suivante :

<!-- Source EN PDF p.41, unit 384 -->

![Figure technique du PDF anglais, page 41](/docs/rockchip-iq-tools/assets/en-p041-figure-02.webp)

<!-- Source EN PDF p.41, unit 385 -->

Graphique 4-4-2-2

<!-- Source EN PDF p.42, unit 386 -->

#### 4.4.3 Introduction de l'outil d'étalonnage {#443-calibration-tool-introduction}

<!-- Source EN PDF p.42, unit 387 -->

1. Ajuster l'état des points blancs des domaines UV et XY, et la valeur TH du domaine YUV.

<!-- Source EN PDF p.42, unit 388 -->

![Figure technique du PDF anglais, page 42](/docs/rockchip-iq-tools/assets/en-p042-figure-01.webp)

<!-- Source EN PDF p.42, unit 389 -->

Graphique 4-4-3-1

<!-- Source EN PDF p.42, unit 390 -->

![Figure technique du PDF anglais, page 42](/docs/rockchip-iq-tools/assets/en-p042-figure-02.webp)

<!-- Source EN PDF p.42, unit 391 -->

Graphique 4-4-3-2

<!-- Source EN PDF p.42, unit 392 -->

2. Instructions pour le réglage des conditions de points blancs dans les domaines UV et XY

<!-- Source EN PDF p.42, unit 393 -->

a) Utiliser la souris pour faire glisser les quatre coins de la zone de point blanc de toute source lumineuse dans le système de coordonnées pour régler la position et la taille

<!-- Source EN PDF p.42, unit 394 -->

b) Faites glisser la souris dans la zone vide du système de coordonnées pour régler la plage d'affichage.

<!-- Source EN PDF p.42, unit 395 -->

c) Utilisez la roue de défilement pour zoomer et régler l'échelle.

<!-- Source EN PDF p.42, unit 396 -->

d) Le paramètre Exclure la plage de valeurs du WPC peut définir la zone de point non blanc et la zone de point blanc supplémentaire de source lumineuse.

<!-- Source EN PDF p.42, unit 397 -->

3. Cliquez sur le bouton " Simulation de l'AWB", cette fonction peut être utilisée pour détecter le point blanc de l'image originale, calculer le gain WB et le nombre de points blancs, et mapper les pixels spécifiés aux domaines UV et XY pour confirmer les conditions de points blancs correctes.

<!-- Source EN PDF p.43, unit 398 -->

![Figure technique du PDF anglais, page 43](/docs/rockchip-iq-tools/assets/en-p043-figure-01.webp)

<!-- Source EN PDF p.43, unit 399 -->

Graphique 4-4-3-3

<!-- Source EN PDF p.44, unit 400 -->

a) Après avoir cliqué sur LoadImage pour importer l'image brute, comme indiqué ci-dessous, les informations point blanc seront imprimées. Les points blancs de différentes sources de lumière sont affichés en différentes couleurs. Le nombre de points blancs dans le cadre moyen et le cadre grand, l'accumulation de RGain et l'accumulation de BGain seront affichés dans les trois boîtes de texte de WP Number, RGain et BGain

<!-- Source EN PDF p.44, unit 401 -->

![Figure technique du PDF anglais, page 44](/docs/rockchip-iq-tools/assets/en-p044-figure-01.webp)

<!-- Source EN PDF p.44, unit 402 -->

Graphique 4-4-3-4

<!-- Source EN PDF p.45, unit 403 -->

b) Cliquez sur n'importe quelle position de l'image (la flèche noire comme indiqué ci-dessous), elle sera cartographiée vers les axes du domaine UV et le domaine XY (petit carré noir), ce qui est pratique pour vérifier si le point tombe dans la plage des points blancs. En même temps, le R G B U V X Y RGain BGain (zone de cadre rouge) du point est affiché, et l'u et th après le point est cartographié à chaque source lumineuse dans le domaine yuv et la distance de déviation par rapport au point blanc standard (correspondant aux trois colonnes dans la zone de cadre vert)

<!-- Source EN PDF p.45, unit 404 -->

![Figure technique du PDF anglais, page 45](/docs/rockchip-iq-tools/assets/en-p045-figure-01.webp)

<!-- Source EN PDF p.45, unit 405 -->

Graphique 4-4-3-5

<!-- Source EN PDF p.45, unit 406 -->

![Figure technique du PDF anglais, page 45](/docs/rockchip-iq-tools/assets/en-p045-figure-02.webp)

<!-- Source EN PDF p.45, unit 407 -->

Graphique 4-4-3-6

<!-- Source EN PDF p.46, unit 408 -->

#### 4.4.4 Procédure d ' étalonnage {#444-calibration-procedure}

<!-- Source EN PDF p.46, unit 409 -->

1. Ouvrez l'outil d'étalonnage, cliquez sur Modifier les options pour ouvrir la fenêtre de configuration et entrez la taille, le capteur bpp et l'ordre de baier de l'image brute.

<!-- Source EN PDF p.46, unit 410 -->

2. Avant l'étalonnage AWB, nous devons terminer l'étalonnage BLC et LSC.

<!-- Source EN PDF p.46, unit 411 -->

3. Cliquez sur Charger des fichiers bruts pour importer les images brutes de A, FCF, D50, D65, D75, HZ, TL84 (nous recommandons ces sept sources lumineuses).

<!-- Source EN PDF p.46, unit 412 -->

4. Cliquez sur Trouver un graphique pour ouvrir le module de recherche de blocs de couleurs. Si l'image importée est en miroir, elle peut être retournée dans la zone de fonction Flip à droite. La version actuelle supporte les retournements horizontaux et verticaux.

<!-- Source EN PDF p.46, unit 413 -->

![Figure technique du PDF anglais, page 46](/docs/rockchip-iq-tools/assets/en-p046-figure-01.webp)

<!-- Source EN PDF p.46, unit 414 -->

Graphique 4-4-4-1

<!-- Source EN PDF p.46, unit 415 -->

a) Ajustez la zone statistique en faisant glisser les points du centre du cadre rouge sur le haut gauche, le haut droit, le bas gauche et le bas droit, et essayez de s'assurer que la zone statistique est au centre de chaque bloc de couleur, comme le montre la figure 4-4-4-1

<!-- Source EN PDF p.46, unit 416 -->

b) Cliquez sur FindChart pour identifier les blocs de couleurs de toutes les sources lumineuses, comme le montre la figure 4-4-4-2

<!-- Source EN PDF p.47, unit 417 -->

![Figure technique du PDF anglais, page 47](/docs/rockchip-iq-tools/assets/en-p047-figure-01.webp)

<!-- Source EN PDF p.47, unit 418 -->

Graphique 4-4-4-2

<!-- Source EN PDF p.47, unit 419 -->

c) Sélectionnez une autre source lumineuse dans le menu pour confirmer que les résultats de détection des patchs de couleur sont corrects. Si la détection est correcte, comme indiqué à la figure 4-4-4-4-4. S'il est constaté que la position du résultat de détection est erronée, comme indiqué à la figure 4-4-4-3, il suffit de la détecter séparément. Sélectionnez --Trouver le graphique courant en mode et répéter les étapes a) et b) jusqu'à ce que le résultat de détection soit correct.

<!-- Source EN PDF p.47, unit 420 -->

![Figure technique du PDF anglais, page 47](/docs/rockchip-iq-tools/assets/en-p047-figure-02.webp)

<!-- Source EN PDF p.47, unit 421 -->

Graphique 4-4-4-3

<!-- Source EN PDF p.48, unit 422 -->

![Figure technique du PDF anglais, page 48](/docs/rockchip-iq-tools/assets/en-p048-figure-01.webp)

<!-- Source EN PDF p.48, unit 423 -->

Graphique 4-4-4-4

<!-- Source EN PDF p.48, unit 424 -->

d) Cliquez sur le bouton de sauvegarde pour terminer la détection

<!-- Source EN PDF p.48, unit 425 -->

5. Cliquez sur Calibrer pour commencer. Il faudra environ 30s. les conditions initiales de point blanc et d'autres paramètres suivants sont obtenus. Ces points dans différentes couleurs dans les systèmes de coordonnées des domaines UV et XY représentent les positions des valeurs de bloc de couleur dans le ColorChecker capturé par chaque source de lumière dans les espaces de couleur UV et XY, la boîte rectangle représente les conditions de point blanc de différentes sources de lumière.

<!-- Source EN PDF p.48, unit 426 -->

![Figure technique du PDF anglais, page 48](/docs/rockchip-iq-tools/assets/en-p048-figure-02.webp)

<!-- Source EN PDF p.48, unit 427 -->

Graphique 4-4-4-5

<!-- Source EN PDF p.49, unit 428 -->

![Figure technique du PDF anglais, page 49](/docs/rockchip-iq-tools/assets/en-p049-figure-01.webp)

<!-- Source EN PDF p.49, unit 429 -->

Graphique 4-4-4-6

<!-- Source EN PDF p.49, unit 430 -->

6. Cliquez sur Simulation AWB et importez les images brutes de A, FCF, D50, D65, D75, HZ, TL84 à tour de rôle pour vérifier la précision de la détection des points blancs.

<!-- Source EN PDF p.49, unit 431 -->

7. Modifier le cadre du domaine UV ou du domaine XY ou du domaine TH du YUV pour rendre la détection de points blancs du ColorChecker plus précise sous chaque source de lumière.

<!-- Source EN PDF p.49, unit 432 -->

8. Cliquez sur Enregistrer, puis sur Exécuter Simulator sur l'interface de simulation AWB pour voir les résultats de détection de points blancs de l'image de source lumineuse importée.

<!-- Source EN PDF p.49, unit 433 -->

9. Répéter les étapes 6 à 8 jusqu'à ce que la détection du point blanc de chaque source lumineuse soit raisonnable.

<!-- Source EN PDF p.50, unit 434 -->

Remarques :

<!-- Source EN PDF p.50, unit 435 -->

1. Réglez l'état, essayez de faire des points blancs (points marqués 19, 20, 21 et 22 blocs) à l'intérieur de la boîte, et les points non blancs sont à l'extérieur de la boîte.

<!-- Source EN PDF p.50, unit 436 -->

2. La boîte centrale de toutes les sources lumineuses sur le locus du corps noir est continue dans la direction x. Exemple d'erreur comme le montre le tableau ci-dessous : Petit espacement entre les grandes boîtes, mais grand espacement entre les boîtes centrales

<!-- Source EN PDF p.50, unit 437 -->

![Figure technique du PDF anglais, page 50](/docs/rockchip-iq-tools/assets/en-p050-figure-01.webp)

<!-- Source EN PDF p.50, unit 438 -->

L'exemple exact est le suivant:

<!-- Source EN PDF p.50, unit 439 -->

![Figure technique du PDF anglais, page 50](/docs/rockchip-iq-tools/assets/en-p050-figure-02.webp)

<!-- Source EN PDF p.50, unit 440 -->

3. Les sources lumineuses A et HZ peuvent être légèrement plus petites dans la direction Y du domaine XY, et les sources D50 et D65 peuvent être légèrement plus grandes dans la direction Y du domaine XY.

<!-- Source EN PDF p.50, unit 441 -->

4. Deux sources lumineuses à température de couleur très proche (CCF et TL84) peuvent être modifiées pour être adjacentes dans la direction Y.

<!-- Source EN PDF p.50, unit 442 -->

5. Dans le domaine des UV, il ne peut y avoir d'écart entre deux sources lumineuses.

<!-- Source EN PDF p.50, unit 443 -->

6. Les zones des différentes sources lumineuses peuvent se chevaucher, mais ne se chevauchent pas simultanément dans les domaines XY et UV.

<!-- Source EN PDF p.50, unit 444 -->

7. En excluant les points non blancs, ajustez le domaine UV avec la distribution du domaine XY comme référence.

<!-- Source EN PDF p.51, unit 445 -->

Par exemple, le 7ème bloc de D75 encerclé dans l'image ci-dessous se situe dans la plage HZ et sera mal détecté comme un point blanc.

<!-- Source EN PDF p.51, unit 446 -->

![Figure technique du PDF anglais, page 51](/docs/rockchip-iq-tools/assets/en-p051-figure-01.webp)

<!-- Source EN PDF p.51, unit 447 -->

Après réajustement, le 7ème bloc de la source lumineuse D75 n'est pas dans la même source lumineuse dans l'espace xy et uv et ne sera pas reconnu comme un point blanc.

<!-- Source EN PDF p.51, unit 448 -->

![Figure technique du PDF anglais, page 51](/docs/rockchip-iq-tools/assets/en-p051-figure-02.webp)

<!-- Source EN PDF p.51, unit 449 -->

8. Lorsque le point non blanc tombe dans la plage de points blancs de XY et UV, il peut également être exclu en réduisant la TH, ou en augmentant la plage de points non blancs.

<!-- Source EN PDF p.51, unit 450 -->

9. Lorsque le point blanc se situe dans la plage de points blancs de XY et UV, mais qu'il n'est pas encore un point blanc, il peut être exclu parce qu'il dépasse la plage de luminosité, ou qu'il se situe dans la plage de points non blancs, ou qu'il est inférieur à TH et ne se situe pas dans la plage de points blancs. Dans l'intervalle de points blancs du domaine YUV.

<!-- Source EN PDF p.52, unit 451 -->

#### 4.4.5 Exemple de résultats d'étalonnage AWB {#445-example-of-awb-calibration-results}

<!-- Source EN PDF p.52, unit 452 -->

Conditions finales du point blanc :

<!-- Source EN PDF p.52, unit 453 -->

![Figure technique du PDF anglais, page 52](/docs/rockchip-iq-tools/assets/en-p052-figure-01.webp)

<!-- Source EN PDF p.52, unit 454 -->

Graphique 4-4-5-1

<!-- Source EN PDF p.52, unit 455 -->

Les résultats de la détection des points blancs de chaque source lumineuse sont les suivants:

<!-- Source EN PDF p.52, unit 456 -->

![Figure technique du PDF anglais, page 52](/docs/rockchip-iq-tools/assets/en-p052-figure-02.webp)

<!-- Source EN PDF p.53, unit 457 -->

Graphique 4-4-5-1 A

<!-- Source EN PDF p.53, unit 458 -->

![Figure technique du PDF anglais, page 53](/docs/rockchip-iq-tools/assets/en-p053-figure-01.webp)

<!-- Source EN PDF p.53, unit 459 -->

Figure 4-4-5-2 FCF

<!-- Source EN PDF p.53, unit 460 -->

![Figure technique du PDF anglais, page 53](/docs/rockchip-iq-tools/assets/en-p053-figure-02.webp)

<!-- Source EN PDF p.54, unit 461 -->

Figure 4-4-5-3 D50

<!-- Source EN PDF p.54, unit 462 -->

![Figure technique du PDF anglais, page 54](/docs/rockchip-iq-tools/assets/en-p054-figure-01.webp)

<!-- Source EN PDF p.54, unit 463 -->

Figure 4-4-5-4 D65

<!-- Source EN PDF p.54, unit 464 -->

![Figure technique du PDF anglais, page 54](/docs/rockchip-iq-tools/assets/en-p054-figure-02.webp)

<!-- Source EN PDF p.55, unit 465 -->

Figure 4-4-5-5 D75

<!-- Source EN PDF p.55, unit 466 -->

![Figure technique du PDF anglais, page 55](/docs/rockchip-iq-tools/assets/en-p055-figure-01.webp)

<!-- Source EN PDF p.55, unit 467 -->

Figure 4-4-5-6 HZ

<!-- Source EN PDF p.55, unit 468 -->

![Figure technique du PDF anglais, page 55](/docs/rockchip-iq-tools/assets/en-p055-figure-02.webp)

<!-- Source EN PDF p.55, unit 469 -->

Figure 4-4-5-7 TL84

<!-- Source EN PDF p.56, unit 470 -->

### 4.5 Étalonnage CCM {#45-ccm-calibration}

<!-- Source EN PDF p.56, unit 471 -->

#### 4.5.1 Exigences relatives aux images brutes {#451-raw-image-requirements}

<!-- Source EN PDF p.56, unit 472 -->

Les exigences relatives à l'image brute se rapportent au chapitre 4.4, CCM peut utiliser l'image brute d'AWB pour l'étalonnage. De plus, puisque la courbe Gamma affectera les résultats du CCM, il peut être nécessaire de rajuster les paramètres du CCM à nouveau lorsque la courbe Gamma est modifiée. Dans ce cas, veuillez vous référer au chapitre

<!-- Source EN PDF p.56, unit 473 -->

4.5.2, point 12.

<!-- Source EN PDF p.56, unit 474 -->

#### 4.5.2 Procédure d ' étalonnage du CCM {#452-ccm-calibration-procedure}

<!-- Source EN PDF p.56, unit 475 -->

1. Ouvrez l'outil d'étalonnage, sélectionnez le CCM et cliquez sur le fichier Charger les fichiers bruts pour importer toutes les images brutes. L'image brute importée sera affichée dans la liste :

<!-- Source EN PDF p.56, unit 476 -->

![Figure technique du PDF anglais, page 56](/docs/rockchip-iq-tools/assets/en-p056-figure-01.webp)

<!-- Source EN PDF p.56, unit 477 -->

Graphique 4-5-2-1

<!-- Source EN PDF p.57, unit 478 -->

2. Cliquez sur Trouver un graphique pour ouvrir l'interface de recherche de blocs de couleurs.

<!-- Source EN PDF p.57, unit 479 -->

![Figure technique du PDF anglais, page 57](/docs/rockchip-iq-tools/assets/en-p057-figure-01.webp)

<!-- Source EN PDF p.57, unit 480 -->

Graphique 4-5-2-2

<!-- Source EN PDF p.57, unit 481 -->

3. Faites glisser les points du centre du cadre rouge sur le haut gauche, le haut droit, le bas gauche et le bas droit pour régler la zone d'échantillonnage, et assurez-vous que la zone d'échantillonnage est au centre de chaque bloc de couleur.

<!-- Source EN PDF p.57, unit 482 -->

4. Cliquez sur Trouver un graphique pour commencer à compter les valeurs des blocs de couleurs, et la zone statistique sera marquée en vert.

<!-- Source EN PDF p.57, unit 483 -->

5. Vérifier chaque source lumineuse de la liste et confirmer si la zone statistique est correcte.

<!-- Source EN PDF p.57, unit 484 -->

![Figure technique du PDF anglais, page 57](/docs/rockchip-iq-tools/assets/en-p057-figure-02.webp)

<!-- Source EN PDF p.57, unit 485 -->

Graphique 4-5-2-3

<!-- Source EN PDF p.57, unit 486 -->

6. Une fois la recherche terminée, cliquez sur Enregistrer puis quittez.

<!-- Source EN PDF p.57, unit 487 -->

7. Réglez la saturation à 100 %, comme le montre la figure 4-5-2-4.

<!-- Source EN PDF p.58, unit 488 -->

![Figure technique du PDF anglais, page 58](/docs/rockchip-iq-tools/assets/en-p058-figure-01.webp)

<!-- Source EN PDF p.58, unit 489 -->

Graphique 4-5-2-4

<!-- Source EN PDF p.58, unit 490 -->

8. Cliquez sur le calibrage pour commencer l'étalonnage. Il faut environ 20s.

<!-- Source EN PDF p.58, unit 491 -->

9. Une fois l'étalonnage terminé, le résultat du calcul sera sur la page de résultat.

<!-- Source EN PDF p.58, unit 492 -->

10. Cliquez sur le bouton Enregistrer.

<!-- Source EN PDF p.58, unit 493 -->

11. Modifier la saturation à 74% et répéter les étapes 8 ~10.

<!-- Source EN PDF p.58, unit 494 -->

![Figure technique du PDF anglais, page 58](/docs/rockchip-iq-tools/assets/en-p058-figure-02.webp)

<!-- Source EN PDF p.58, unit 495 -->

Graphique 4-5-2-5

<!-- Source EN PDF p.58, unit 496 -->

12. Si ΔE est trop grand, l'image brute peut être trop lumineuse. Vous pouvez cliquer droit sur l'image ColorChecker sur le côté droit de la figure 4-5-2-5, cliquez sur Enregistrer courant, enregistrer l'image, et vérifier si chaque patch de couleur est surexposé ou un canal est saturé (l'étalonnage CCM après application de la courbe Gamma peut causer la saturation des patchs d'étalonnage).

<!-- Source EN PDF p.58, unit 497 -->

a) S'il y a un problème de surbrillance ou de sursaturation, vous devriez recapturer le tableau des couleurs de la source lumineuse, réduire l'exposition et recalibrer.

<!-- Source EN PDF p.58, unit 498 -->

b) Si la luminosité des blocs de couleurs est normale, les causes possibles du problème sont: paramètres BLC anormaux, paramètres LSC anormaux, fuite de lumière de lentille (éclairage infrarouge), etc.

<!-- Source EN PDF p.58, unit 499 -->

13. Pour des méthodes de réglage spécifiques, veuillez consulter Rockchip_Color_Optimization_Guide

<!-- Source EN PDF p.59, unit 500 -->

### 4.6 Étalonnage NR {#46-nr-calibration}

<!-- Source EN PDF p.59, unit 501 -->

#### 4.6.1 Exigences relatives aux images brutes {#461-raw-image-requirements}

<!-- Source EN PDF p.59, unit 502 -->

Instructions de capture d'images brutes du module NR:

<!-- Source EN PDF p.59, unit 503 -->

1. Capture dans une boîte à lumière avec une source lumineuse standard, il est recommandé d'utiliser une source lumineuse DC avec luminosité réglable.

<!-- Source EN PDF p.59, unit 504 -->

2. Une carte dégradée à échelle grise doit être utilisée, comme le montre la figure 4-6-1-1.

<!-- Source EN PDF p.59, unit 505 -->

![Figure technique du PDF anglais, page 59](/docs/rockchip-iq-tools/assets/en-p059-figure-01.webp)

<!-- Source EN PDF p.59, unit 506 -->

Graphique 4-6-1-1

<!-- Source EN PDF p.59, unit 507 -->

3. L'exposition doit traverser Gain=1x, 2x, 4x, 8x, 16x...Max (par exemple, si le gain maximum est supporté à 40x, puis Max=32).

<!-- Source EN PDF p.59, unit 508 -->

4. Quatre images brutes doivent être capturées sous chaque gain, à savoir un cadre à surbrillance, un cadre à surbrillance, un cadre à faible éclairage et un cadre à faible luminosité.

<!-- Source EN PDF p.59, unit 509 -->

5. La lumière élevée et la faible luminosité peuvent être distinguées en ajustant le temps d'exposition ou la luminosité lumineuse, et plusieurs cadres et cadres uniques sont générés par le traitement des outils.

<!-- Source EN PDF p.59, unit 510 -->

6. Les valeurs de luminosité suivantes sont toutes des 8 bits.

<!-- Source EN PDF p.59, unit 511 -->

7. Exigences relatives à l'image basse lumière : la valeur du pixel du bloc le plus lumineux de la figure 4-6-1-1 atteint 30 (pour s'assurer que la limite de chaque bloc de couleur peut être clairement vue, si elle n'est pas satisfaite, elle peut être augmentée de façon appropriée) et la valeur du pixel du bloc le plus sombre atteint le niveau noir (Il peut être satisfait lorsque la valeur du pixel du bloc le plus lumineux atteint 30).

<!-- Source EN PDF p.59, unit 512 -->

8. Mettre en évidence les exigences en matière d'image : la valeur du pixel du bloc le plus lumineux de la figure 4-6-1-1 atteint 255, et la valeur du pixel du bloc le plus sombre est généralement de 60 à 70.

<!-- Source EN PDF p.59, unit 513 -->

9. L'outil de capture RK fournit la fonction de capture YNR, qui peut automatiquement rechercher des combinaisons d'exposition qualifiées en fonction de la luminosité des paramètres les plus sombres et les plus brillants.

<!-- Source EN PDF p.59, unit 514 -->

#### 4.6.2 Capturer l'image brute {#462-capture-raw-image}

<!-- Source EN PDF p.59, unit 515 -->

1. Ouvrez l'outil de capture RK, consultez les instructions des sections 3.1 et 3.2 pour connecter l'appareil.

<!-- Source EN PDF p.59, unit 516 -->

2. Placez le dispositif ou le module dans la boîte à lumière et collez le diagramme de dégradé sur la boîte à lumière.

<!-- Source EN PDF p.59, unit 517 -->

3. Réglez la position de l'appareil de façon à ce que le graphique de gradient soit déplacé au centre de l'écran, et il est aussi proche que possible de l'image.

<!-- Source EN PDF p.60, unit 518 -->

4. Allumez la boîte à lumière et basculez la source lumineuse vers TL84 ou FCF.

<!-- Source EN PDF p.60, unit 519 -->

5. Modifier le nom de la source lumineuse en TL84 ou FCF, et le nom du module en NR_Normal.

<!-- Source EN PDF p.60, unit 520 -->

6. En supposant que le capteur supporte Gain=1-24, nous devons capturer 1x 2x 4x 8x 16x.

<!-- Source EN PDF p.60, unit 521 -->

7. Sélectionnez la capture YNR, prenez d'abord une image brute, faites un clic droit sur l'aperçu à droite et sélectionnez Dessiner le ROI, puis sélectionnez le bloc le plus lumineux et le bloc le plus sombre de l'image d'aperçu à tour de rôle (représenté par les blocs noirs et blancs plus tard), double-cliquez sur le rectangle, nous pouvons le redessiner, fixer la position de l'image et le rectangle, et effectuer la capture NR, comme indiqué dans

<!-- Source EN PDF p.60, unit 522 -->

Figure 4-6-2-1.

<!-- Source EN PDF p.60, unit 523 -->

![Figure technique du PDF anglais, page 60](/docs/rockchip-iq-tools/assets/en-p060-figure-01.webp)

<!-- Source EN PDF p.60, unit 524 -->

Graphique 4-6-2-1

<!-- Source EN PDF p.60, unit 525 -->

8. Capturer l'image brute à faible luminosité : La luminosité de la boîte lumineuse est ajustée à environ 800lux. Modifier la valeur de Gagner la portée dans l'outil à 1.0 - 1.0, et Exp Range ne sera pas modifiée. Cochez Multi-Frame et Low-Light. Sélectionnez la page de capture YNR et remplissez les seuils des rectangles noir et blanc. set FrameNumber=32. Black Block Mean Luma: La valeur cible à atteindre par le bloc noir, qui est initialement rempli en BLC(8bit)+1. White Block Mean Luma: La valeur cible à atteindre par le bloc blanc, le remplissage initial est

<!-- Source EN PDF p.60, unit 526 -->

30.

<!-- Source EN PDF p.60, unit 527 -->

![Figure technique du PDF anglais, page 60](/docs/rockchip-iq-tools/assets/en-p060-figure-02.webp)

<!-- Source EN PDF p.60, unit 528 -->

Figure 4-6-2-2

<!-- Source EN PDF p.61, unit 529 -->

a) Cliquez sur le bouton Démarrer la capture YNR pour commencer à capturer, et la valeur moyenne actuelle des pixel des deux boîtes rectangulaires et les paramètres d'exposition correspondants seront imprimés dans la boîte de journal; meanValue[0]: la valeur moyenne actuelle du pixel du bloc noir; meanValue[1]: la valeur moyenne actuelle du pixel du bloc blanc; blackTarget: le seuil moyen de luma du bloc noir rempli; whiteTarget: le seuil moyen de luma du bloc blanc rempli.

<!-- Source EN PDF p.61, unit 530 -->

b) Lorsque la valeur seuil ne peut pas capturer l'image, comme le montre la figure 4-6-2-3, vérifiez le journal, constatez que meanValue[1] est juste plus grand que la meanValue[0] de whiteTarget et définissez cette valeur à Black Block Mean Luma (Pour éviter le seuil d'interférence sonore, meanValue[0] peut être légèrement augmenté), comme le montre la figure 4-6-2-4.

<!-- Source EN PDF p.61, unit 531 -->

![Figure technique du PDF anglais, page 61](/docs/rockchip-iq-tools/assets/en-p061-figure-01.webp)

<!-- Source EN PDF p.61, unit 532 -->

Graphique 4-6-2-3

<!-- Source EN PDF p.61, unit 533 -->

![Figure technique du PDF anglais, page 61](/docs/rockchip-iq-tools/assets/en-p061-figure-02.webp)

<!-- Source EN PDF p.61, unit 534 -->

Graphique 4-6-2-4

<!-- Source EN PDF p.62, unit 535 -->

c) Après avoir trouvé le seuil qui satisfait aux conditions, cliquez à nouveau sur le bouton Démarrer la capture YNR pour démarrer la capture. Une fois la capture terminée, on obtient une image brute avec les suffixes multiples et uniques, comme le montre la figure 4-6-2-5.

<!-- Source EN PDF p.62, unit 536 -->

![Figure technique du PDF anglais, page 62](/docs/rockchip-iq-tools/assets/en-p062-figure-01.webp)

<!-- Source EN PDF p.62, unit 537 -->

Graphique 4-6-2-5

<!-- Source EN PDF p.62, unit 538 -->

9. Capturer l'image brute haute lumière : La luminosité de la boîte lumineuse est réglée à environ 800lux. Modifier la valeur de Gagner la portée dans l'interface à 1.0 - 1.0, et Exp Range ne sera pas modifiée. Cochez Multi-Frame et Haute Lumière. Sélectionnez la page de capture YNR et remplissez les deux cases suivantes pour les seuils. Black Block Luma moyen : Indique la valeur cible à atteindre par le bloc le plus sombre, le remplissage initial est 60. White Block Luma moyen : Indique la valeur cible à atteindre par le bloc le plus lumineux, fixé à 255. set FrameNumber=32

<!-- Source EN PDF p.63, unit 539 -->

![Figure technique du PDF anglais, page 63](/docs/rockchip-iq-tools/assets/en-p063-figure-01.webp)

<!-- Source EN PDF p.63, unit 540 -->

Figure 4-6-2-6

<!-- Source EN PDF p.63, unit 541 -->

a) Cliquez sur le bouton Démarrer la capture YNR pour commencer à capturer, et le journal de l'outil affichera la valeur moyenne de la zone ROI, l'exposition et le gain après chaque ajustement d'exposition. meanValue[0] : la valeur moyenne actuelle du pixel du bloc le plus sombre. meanValue[1] : la valeur moyenne actuelle du pixel du bloc le plus lumineux. blackTarget : le seuil moyen de Luma du bloc noir rempli. whiteTarget : le seuil moyen de Luma du bloc blanc rempli.

<!-- Source EN PDF p.63, unit 542 -->

b) Lorsque l'exposition et le gain atteignent le maximum, mais que la luminosité du bloc le plus lumineux ne peut toujours pas atteindre 255, comme le montre la figure 4-6-2-7, vous devez ajuster manuellement la luminosité de la boîte à lumière, puis cliquez sur Démarrer la capture YNR pour la recapture, après que les conditions soient remplies.

<!-- Source EN PDF p.63, unit 543 -->

![Figure technique du PDF anglais, page 63](/docs/rockchip-iq-tools/assets/en-p063-figure-02.webp)

<!-- Source EN PDF p.63, unit 544 -->

Graphique 4-6-2-7

<!-- Source EN PDF p.64, unit 545 -->

![Figure technique du PDF anglais, page 64](/docs/rockchip-iq-tools/assets/en-p064-figure-01.webp)

<!-- Source EN PDF p.64, unit 546 -->

Graphique 4-6-2-8

<!-- Source EN PDF p.64, unit 547 -->

10. Modifier la valeur de la plage de gains en 2x et répéter les étapes 8 et 9 jusqu'à ce que tout Gain capture soit terminé.

<!-- Source EN PDF p.64, unit 548 -->

11. Comme le gain continuera d'augmenter, le seuil du bloc noir sera grandement affecté par le bruit, et le seuil du bloc noir peut être légèrement ajusté en fonction du journal imprimé.

<!-- Source EN PDF p.65, unit 549 -->

#### 4.6.3 Procédure d ' étalonnage {#463-calibration-procedure}

<!-- Source EN PDF p.65, unit 550 -->

Les modules GIC & BayerNR et YNR & MFNR partagent le même ensemble d'images brutes :

<!-- Source EN PDF p.65, unit 551 -->

1. Ouvrez l'outil d'étalonnage, cliquez sur le bouton Modifier les options dans le coin supérieur gauche, entrez la taille, la largeur du bit et l'ordre de la baissière de l'image Raw.

<!-- Source EN PDF p.65, unit 552 -->

2. Sélectionnez la page GIC & Bayer NR, cliquez sur le bouton Charger les fichiers bruts pour importer toutes les images brutes, et les images brutes importées seront dans la liste ci-dessous.

<!-- Source EN PDF p.65, unit 553 -->

3. Cliquez sur Trouver le ROI pour encadrer la position du graphique de dégradé, comme le montre la figure 4-6-3-1, assurez-vous que le cadre rectangulaire est dans le bloc de couleur.

<!-- Source EN PDF p.65, unit 554 -->

![Figure technique du PDF anglais, page 65](/docs/rockchip-iq-tools/assets/en-p065-figure-01.webp)

<!-- Source EN PDF p.65, unit 555 -->

Graphique 4-6-3-1

<!-- Source EN PDF p.65, unit 556 -->

4. Cliquez sur le bouton Calibrer pour démarrer.

<!-- Source EN PDF p.65, unit 557 -->

5. La courbe de bruit BayerNR obtenue après l'étalonnage sera affichée dans la fenêtre de droite, comme le montre la figure 4-6-3-2.

<!-- Source EN PDF p.65, unit 558 -->

![Figure technique du PDF anglais, page 65](/docs/rockchip-iq-tools/assets/en-p065-figure-02.webp)

<!-- Source EN PDF p.65, unit 559 -->

Figure 4-6-3-2

<!-- Source EN PDF p.66, unit 560 -->

6. Cliquez sur Enregistrer.

<!-- Source EN PDF p.66, unit 561 -->

7. Sélectionnez la page YNR&MFNR, cliquez sur le bouton Charger les fichiers bruts pour importer toutes les images brutes, et le brut importé peut être trouvé dans la liste ci-dessous.

<!-- Source EN PDF p.66, unit 562 -->

8. Cliquez sur le bouton Calculer YUV, l'image Raw sera traitée par le simulateur dans une image YUV.

<!-- Source EN PDF p.66, unit 563 -->

9. Cliquez sur le bouton Étalonnage et vérifiez YNRCurve Print avant d'effectuer le calibrage pour enregistrer les paramètres d'étalonnage et les points d'échantillonnage de chaque iso.

<!-- Source EN PDF p.66, unit 564 -->

10. La courbe de bruit YNR obtenue à partir de l'étalonnage sera dans la fenêtre de droite, comme le montre la figure 4-6-3-3.

<!-- Source EN PDF p.66, unit 565 -->

11. Cliquez sur Enregistrer.

<!-- Source EN PDF p.66, unit 566 -->

![Figure technique du PDF anglais, page 66](/docs/rockchip-iq-tools/assets/en-p066-figure-01.webp)

<!-- Source EN PDF p.66, unit 567 -->

Graphique 4-6-3-3

<!-- Source EN PDF p.66, unit 568 -->

Remarques : Si la courbe de bruit générée est très différente de la courbe de la figure 4-6-3-3, il se peut que la luminosité lumineuse élevée ou faible soit fausse. Vous pouvez juger en fonction de la position anormale de la courbe : La mauvaise courbe à gauche signifie que la luminosité lumineuse basse n'est pas appropriée. La mauvaise courbe à droite signifie que la luminosité de surbrillance n'est pas appropriée. La température de couleur de la source lumineuse utilisée ne devrait pas être trop élevée ou trop basse, sinon le résultat de Calculer YUV peut être incorrect. Si la luminosité minimale de la boîte lumineuse ne peut pas répondre aux exigences de capture, vous pouvez utiliser un film de réduction de lumière pour aider la capture.

<!-- Source EN PDF p.67, unit 569 -->

### 4.7 FEC/LDCH {#47-fecldch}

<!-- Source EN PDF p.67, unit 570 -->

Pour utiliser le module FEC/LDCH, il faut une table de carte. La table de carte n'a que les coordonnées de la direction horizontale x/y de l'image, et est une table de cartographie après l'échantillonnage en bas. Pour obtenir la table de la carte, nous devons connaître les paramètres pertinents de l'objectif de la caméra. Nous devons capturer un ensemble d'images de tableau de vérification, puis utiliser l'outil d'étalonnage pour étalonner.

<!-- Source EN PDF p.67, unit 571 -->

#### 4.7.1 Prescriptions relatives à l ' image d ' étalonnage {#471-calibration-image-requirements}

<!-- Source EN PDF p.67, unit 572 -->

Capturer le tableau de bord, la taille du tableau de bord est modifiable et l'image d'étalonnage ne prend en charge que le format jpg, bmp, png. La capture du tableau de bord a deux modes : Méthode 1 : Une image ne contient qu'un seul tableau de bord (précision supérieure, recommandée). Méthode 2 : Une image contient n tableaux de bord (pour la commodité de l'étalonnage, n=4).

<!-- Source EN PDF p.67, unit 573 -->

1. Préparations (1) Le tableau de vérification doit être un tableau d'étalonnage standard. Si vous imprimez le tableau de vérification par vous-même, veuillez prendre en considération la taille réelle. Le tableau de vérification auto-imprimé doit avoir une surface plane, de préférence fixée sur un tableau plat. Le nombre de grilles de tableau de vérification doit être différent autant que possible des grilles horizontales et verticales, ce qui est pratique pour l'outil d'étalonnage pour identifier la direction. (2) Conditions d'éclairage appropriées et environnement de capture : L'éclairage est modéré pour s'assurer que les images de tous les angles pendant le processus de capture sont claires, et il ne devrait pas y avoir de réflexion ou de flou sur le tableau de vérification.

<!-- Source EN PDF p.67, unit 574 -->

2. Règles de fonctionnement (1) Rapport approprié : essayez de faire occuper l'image du tableau de vérification entre 1/4 et 1/8 de l'ensemble du champ de vision de la caméra. (2) Nombre approprié : assurez-vous que les tableaux de vérification de toutes les images peuvent couvrir l'ensemble du champ de vision de la caméra, le nombre est généralement d'environ 15, trop peu de quantités causera des paramètres d'étalonnage inexacts. Il est recommandé de prendre 3-4 images à la même position, afin de faciliter le dépistage et le remplacement ultérieur des images non qualifiées. (3) Distribution appropriée : Comme le montre la figure 2-1, assurez-vous que les images capturées du tableau de calibration sont uniformément distribuées dans tous les secteurs et coins du champ de vue de la caméra, et quand il est près du bord du champ de vue, le tableau de vérification doit être aussi proche que possible des bords, mais prenez soin de ne pas faire sortir le tableau de contrôle du champ de vue. (4) Angles d'inclinaison différents : Nous ne devons pas capturer uniquement des images parallèles au plan de l'objectif, mais assurez-vous qu'il présente des angles d'inclinaison différents.

<!-- Source EN PDF p.68, unit 575 -->

3. Capturer la démonstration

<!-- Source EN PDF p.68, unit 576 -->

Il y a deux façons de saisir : (1) Méthode 1 (recommandé) Quatre images d'étalonnage, le tableau de vérification occupe quatre positions de la partie supérieure gauche, supérieure droite, inférieure gauche et inférieure droite dans l'image d'étalonnage, et il n'y a pas d'ordre spécifique.

<!-- Source EN PDF p.68, unit 577 -->

![Figure technique du PDF anglais, page 68](/docs/rockchip-iq-tools/assets/en-p068-figure-01.webp)

<!-- Source EN PDF p.68, unit 578 -->

![Figure technique du PDF anglais, page 68](/docs/rockchip-iq-tools/assets/en-p068-figure-02.webp)

<!-- Source EN PDF p.68, unit 579 -->

![Figure technique du PDF anglais, page 68](/docs/rockchip-iq-tools/assets/en-p068-figure-03.webp)

<!-- Source EN PDF p.69, unit 580 -->

![Figure technique du PDF anglais, page 69](/docs/rockchip-iq-tools/assets/en-p069-figure-01.webp)

<!-- Source EN PDF p.69, unit 581 -->

Graphique 4-7-1-1

<!-- Source EN PDF p.69, unit 582 -->

(2) Méthode 2 Une image de calibrage, en haut à gauche, en haut à droite, en bas à gauche et en bas à droite, est recouverte de tableaux de bord.

<!-- Source EN PDF p.69, unit 583 -->

![Figure technique du PDF anglais, page 69](/docs/rockchip-iq-tools/assets/en-p069-figure-02.webp)

<!-- Source EN PDF p.69, unit 584 -->

Graphique 4-7-1-2

<!-- Source EN PDF p.70, unit 585 -->

#### 4.7.2 Procédure d ' étalonnage {#472-calibration-procedure}

<!-- Source EN PDF p.70, unit 586 -->

![Figure technique du PDF anglais, page 70](/docs/rockchip-iq-tools/assets/en-p070-figure-01.webp)

<!-- Source EN PDF p.70, unit 587 -->

Graphique 4-7-2-1

<!-- Source EN PDF p.70, unit 588 -->

1. Configurez la résolution dans les Options brutes. Bit et Bayer Pattern peuvent être ignorés.

<!-- Source EN PDF p.70, unit 589 -->

2. Importer le dossier des images d'étalonnage. Supporter les formats jpg, bmp, png.

<!-- Source EN PDF p.70, unit 590 -->

3. Régler les paramètres de configuration de l'étalonnage.

<!-- Source EN PDF p.70, unit 591 -->

a) Taille carrée: La taille réelle de chaque grille dans le tableau de bord, généralement 30mm ou 25mm.

<!-- Source EN PDF p.70, unit 592 -->

b) Horizontale/verticale: Nombre de points d'angle intérieurs de l'horizontale (horizontale) et vertical (vertical) du tableau de bord:

<!-- Source EN PDF p.70, unit 593 -->

c) Numéro de la chambre de contrôle : le nombre de tableaux de vérification dans chaque image peut être 1 ou 4.

<!-- Source EN PDF p.70, unit 594 -->

d) Niveau : Définir le niveau de correction de distorsion, qui est divisé en 256 niveaux. Le niveau = 0 signifie que la table de cartographie obtenue à ce moment n'a pas d'effet de correction (c'est-à-dire que l'image de sortie est la même que l'image d'entrée), et le niveau = 255 signifie que la table de cartographie est le degré maximal de correction que peut obtenir le LDPH.

<!-- Source EN PDF p.70, unit 595 -->

e) Direction correcte : Si la table de correspondance est générée pour le module FEC, nous pouvons également définir différentes corrections : i. Cocher uniquement la correction X : Corriger seulement la direction horizontale, l'effet est similaire à la LDCH. ii. Cocher uniquement la correction Y : seule la direction verticale est corrigée. iii. Corriger X et Corriger Y : les deux directions horizontales et verticales sont corrigées.

<!-- Source EN PDF p.70, unit 596 -->

4. Cliquez sur Calibrate.

<!-- Source EN PDF p.70, unit 597 -->

5. Enregistrez les résultats.

<!-- Source EN PDF p.71, unit 598 -->

Comment distinguer les coins et les coins intérieurs du tableau de bord (voir figure 4-7-2-2). La photo ci-dessous montre un tableau de bord avec 12 grilles horizontales et 9 grilles verticales. Le nombre de coins horizontaux est 13, le nombre de coins intérieurs horizontaux est 11, et ainsi de suite. Donc Horizontal = 11, Vertical = 8.

<!-- Source EN PDF p.71, unit 599 -->

![Figure technique du PDF anglais, page 71](/docs/rockchip-iq-tools/assets/en-p071-figure-01.webp)

<!-- Source EN PDF p.71, unit 600 -->

Figure 4-7-2-2 Les angles et les coins intérieurs du tableau de bord

<!-- Source EN PDF p.71, unit 601 -->

(Les cornières comprennent des parties rouges et vertes, tandis que les coins intérieurs ne comprennent que des parties rouges)

<!-- Source EN PDF p.71, unit 602 -->

Remarques :

<!-- Source EN PDF p.71, unit 603 -->

1. Vérifiez que le dossier « result » existe dans le chemin d'outils, sinon, nous devons créer un nouveau dossier appelé « result » et le placer dans le même répertoire que l'outil d'étalonnage.

<!-- Source EN PDF p.71, unit 604 -->

2. Le cercle extérieur de l'échiquier est en effet calculé. Cependant, lors de la capture de l'image, les blocs noirs et blancs du cercle extérieur ne peuvent pas être complètement bloqués par l'aperçu.

<!-- Source EN PDF p.71, unit 605 -->

3. Le nombre de points d'angle dans la direction horizontale est égal au nombre de blocs noirs et blancs dans la direction horizontale moins 1.

<!-- Source EN PDF p.71, unit 606 -->

4. Le nombre de points d'angle dans la direction verticale est égal à : le nombre de blocs noirs et blancs dans la direction verticale moins 1.

<!-- Source EN PDF p.71, unit 607 -->

5. La FEC est corrigée par défaut dans les deux directions. Lors de l'étalonnage, la direction peut être sélectionnée.

<!-- Source EN PDF p.71, unit 608 -->

6. Dossier de stockage de l'image, de préférence nommé d'après le nom du capteur + nom de lentille/longueur focale + résolution, l'outil générera un dossier pour stocker les fichiers d'étalonnage selon ce nom

<!-- Source EN PDF p.72, unit 609 -->

#### 4.7.3 Exemple de résultats d ' étalonnage {#473-example-of-calibration-results}

<!-- Source EN PDF p.72, unit 610 -->

1. Si le résultat d'étalonnage est infructueux, la détection des angles est généralement inexacte ou incomplète en raison de la capture imprécise du tableau de vérification. Par conséquent, nous devons d'abord vérifier si les coins de chaque tableau de vérification d'images sont complètement et exactement détectés, et le nombre de détections complètes ne peut pas être inférieur à 3.

<!-- Source EN PDF p.72, unit 611 -->

2. Si l'étalonnage est réussi, le résultat montré à la figure 4-7-3-1 apparaîtra. On peut voir les paramètres de distorsion étalonnés dans le --log-de gauche. Les significations des six paramètres de haut en bas sont: les coordonnées centrales de la caméra (cx, cy), les paramètres de distorsion de la caméra (a0, a2, a3, a4).

<!-- Source EN PDF p.72, unit 612 -->

3. Sur le -résultats, nous pouvons voir les résultats de détection des coins de la table de vérification pour chaque image. Si le résultat de détection est inexact, supprimez l'image et re-calibrez-la pour obtenir un résultat plus précis. La table de mappage FEC et LDH générée est stockée dans le dossier correspondant sous le -résultats.

<!-- Source EN PDF p.72, unit 613 -->

![Figure technique du PDF anglais, page 72](/docs/rockchip-iq-tools/assets/en-p072-figure-01.webp)

<!-- Source EN PDF p.72, unit 614 -->

Graphique 4-7-3-1

<!-- Source EN PDF p.73, unit 615 -->

## 5 Tuning en ligne {#5-online-tuning}

<!-- Source EN PDF p.73, unit 616 -->

### 5.1 Introduction de l'interface utilisateur {#51-introduction-of-tuning-gui}

<!-- Source EN PDF p.73, unit 617 -->

![Figure technique du PDF anglais, page 73](/docs/rockchip-iq-tools/assets/en-p073-figure-01.webp)

<!-- Source EN PDF p.73, unit 618 -->

Figure 5-1-1 UI principale du compte RKISP v2

<!-- Source EN PDF p.73, unit 619 -->

Comme le montre la figure 5-1-1, cette interface est un état d'utilisation typique : l'interface après la fin du chargement et de l'accordage de l'interface utilisateur et les paramètres IQ sont importés. Voici brièvement la signification et les fonctions de l'assurance-chômage des chiffres indiqués dans la figure :

<!-- Source EN PDF p.73, unit 620 -->

1. Diagramme de structure de l'arborescence du module : "normal: day" affiché en haut est le nom de la scène sélectionnée pour charger les paramètres IQ, où "normal" est le nom de la scène principale, et le jour est le nom du sous-scène.

<!-- Source EN PDF p.73, unit 621 -->

2. Module ISP : une scène peut contenir plusieurs modules, et un module peut contenir quelques pages.

<!-- Source EN PDF p.73, unit 622 -->

3. Page de tuning : Un noeud module peut contenir plusieurs pages de tuning, et une page de tuning peut contenir quelques unités de tuning.

<!-- Source EN PDF p.73, unit 623 -->

4. Unité de tuning : Par exemple, le nom de l'unité est InitExp, qui contient 5 paramètres numériques de membre.

<!-- Source EN PDF p.73, unit 624 -->

5. Boutons de lecture et d'écriture de l'unité de tuning : fournir des fonctions de lecture et d'écriture en ligne pour tous les paramètres de l'unité entière.

<!-- Source EN PDF p.74, unit 625 -->

6. Fonction d'écriture automatique : une fois cochée, si l'outil a été connecté à rkaiq_tool_server, chaque modification de paramètre sera automatiquement envoyée à l'appareil et les paramètres prendront effet.

<!-- Source EN PDF p.74, unit 626 -->

7. Bouton lecture/écriture de page/module : fournir des fonctions de lecture et d'écriture en ligne pour toute la page ou module.

<!-- Source EN PDF p.74, unit 627 -->

8. Fonction Annuler/Redo : peut annuler la dernière opération de modification, si AutoWrite est cochée, l'appareil synchronise également l'opération.

<!-- Source EN PDF p.74, unit 628 -->

9. Fonction de recherche : trouvez la page où le paramètre est situé en fonction du mot-clé.

<!-- Source EN PDF p.74, unit 629 -->

### 5.2 Fonction de configuration de la plate-forme et du réseau {#52-platform--network-configuration-function}

<!-- Source EN PDF p.74, unit 630 -->

Ouvrez la fenêtre de configuration de plate-forme et réseau lorsque vous démarrez l'outil pour la première fois ou cliquez sur le bouton "Projet" - "Réseau et paramètres de la plate-forme" dans la barre de menu, comme indiqué dans la figure suivante

<!-- Source EN PDF p.74, unit 631 -->

![Figure technique du PDF anglais, page 74](/docs/rockchip-iq-tools/assets/en-p074-figure-01.webp)

<!-- Source EN PDF p.74, unit 632 -->

Graphique 5-2-1

<!-- Source EN PDF p.74, unit 633 -->

1.Paramétrage de la plateforme: Sélectionner la puce chargera différents fichiers de configuration de l'interface utilisateur de réglage. La correspondance entre les différentes plateformes et les fichiers de configuration est enregistrée dans config/config.ini

<!-- Source EN PDF p.74, unit 634 -->

2. Config réseau : Configurez l'adresse réseau de l'appareil, le numéro de port est 5543 par défaut, ne le modifiez pas sauf s'il y a des exigences spéciales

<!-- Source EN PDF p.74, unit 635 -->

Cliquez sur le bouton "Connect", l'outil va essayer d'établir une connexion au rkaiq_tool_server dans l'appareil, s'il vous plaît assurez-vous que rkaiq_tool_server fonctionne correctement

<!-- Source EN PDF p.75, unit 636 -->

### 5.3 Registres et paramètres de l'algorithme {#53-registers-and-algorithm-parameters}

<!-- Source EN PDF p.75, unit 637 -->

Chaque unité de réglage contient des registres ou des paramètres d'algorithme. Selon les différentes formes de paramètres et les gammes de valeurs, on utilise différents contrôles, qui ont généralement les quatre catégories suivantes:

<!-- Source EN PDF p.75, unit 638 -->

1. Valeur numérique : une valeur entière ou flottante avec une certaine plage de valeurs. Modifier la valeur directement Utilisez les flèches haut et bas pour ajuster la valeur Utilisez le curseur sur la droite pour ajuster la valeur

<!-- Source EN PDF p.75, unit 639 -->

![Figure technique du PDF anglais, page 75](/docs/rockchip-iq-tools/assets/en-p075-figure-01.webp)

<!-- Source EN PDF p.75, unit 640 -->

Graphique 5-3-1

<!-- Source EN PDF p.75, unit 641 -->

2. Booléen : un paramètre dont la valeur est 0 ou 1, principalement pour les différents commutateurs de fonction, etc. Prendre 1 quand Activer et prendre 0 quand Désactiver.

<!-- Source EN PDF p.75, unit 642 -->

![Figure technique du PDF anglais, page 75](/docs/rockchip-iq-tools/assets/en-p075-figure-02.webp)

<!-- Source EN PDF p.75, unit 643 -->

Graphique 5-3-2

<!-- Source EN PDF p.75, unit 644 -->

3. Liste : choisissez une des options prédéfinies, principalement pour les différents modes de fonctionnement, ISO, Day/Night et LCG/HCG.

<!-- Source EN PDF p.75, unit 645 -->

![Figure technique du PDF anglais, page 75](/docs/rockchip-iq-tools/assets/en-p075-figure-03.webp)

<!-- Source EN PDF p.75, unit 646 -->

Graphique 5-3-3

<!-- Source EN PDF p.75, unit 647 -->

4. Tableau : Paramètres de matrice NxM, les éléments de matrice peuvent être entiers ou flottants, étendre en cliquant sur le -Show data , ou -Senter Array Tableau , sur l'unité de réglage.

<!-- Source EN PDF p.75, unit 648 -->

![Figure technique du PDF anglais, page 75](/docs/rockchip-iq-tools/assets/en-p075-figure-04.webp)

<!-- Source EN PDF p.75, unit 649 -->

Graphique 5-3-4

<!-- Source EN PDF p.76, unit 650 -->

### 5.4 Tuning en ligne des paramètres de Gamma {#54-online-tuning-of-gamma-parameters}

<!-- Source EN PDF p.76, unit 651 -->

#### 5.4.1 Tuning visuel Gamma {#541-gamma-visual-tuning}

<!-- Source EN PDF p.76, unit 652 -->

1. Comme indiqué dans la figure 5-4-1-1, entrez la page GammaTuningPara, et cliquez sur le --Edit Curve du paramètre Gamma_Curve pour ouvrir l'interface d'écoute visuelle Gamma

<!-- Source EN PDF p.76, unit 653 -->

![Figure technique du PDF anglais, page 76](/docs/rockchip-iq-tools/assets/en-p076-figure-01.webp)

<!-- Source EN PDF p.76, unit 654 -->

Figure 5-4-1-1 A.C. Gamma

<!-- Source EN PDF p.76, unit 655 -->

2. Comme le montre la figure 5-4-1-2, l'interface d'accordage visuel Gamma comprend les fonctions suivantes :

<!-- Source EN PDF p.76, unit 656 -->

1) Zone de réglage de la courbe : Faites glisser le point rouge avec la souris pour régler la courbe. Lorsque AutoWrite est cochée, chaque réglage sera réglé à la fin du tableau en temps réel.

<!-- Source EN PDF p.76, unit 657 -->

2) Curve Coeff: supporte la génération de courbes Gamma basées sur des coefficients. Notez que les courbes correspondant aux coefficients seront automatiquement générées après modification ici, et les courbes initialement ajustées manuellement peuvent être écrasées.

<!-- Source EN PDF p.76, unit 658 -->

3. Contrôle de position : déplacez la souris sur le point, les coordonnées seront mises à jour dans les cases X et Y, nous pouvons définir manuellement la valeur Y du point.

<!-- Source EN PDF p.76, unit 659 -->

4. Numéro de point de contrôle : Ajustez le nombre de points de contrôle, supportez quatre types (49, 45, 24, 13).

<!-- Source EN PDF p.76, unit 660 -->

5. Gamme d'axes : Régler l'échelle de l'axe des coordonnées, à la fois le réglage de l'axe X et celui de l'axe Y, principalement utilisé pour régler les zones plus denses dans les noeuds sombres.

<!-- Source EN PDF p.76, unit 661 -->

6. Export/Importation: supporte l'exportation des courbes Gamma comme fichiers pour enregistrer ou lire les courbes Gamma à partir de fichiers.

<!-- Source EN PDF p.77, unit 662 -->

![Figure technique du PDF anglais, page 77](/docs/rockchip-iq-tools/assets/en-p077-figure-01.webp)

<!-- Source EN PDF p.77, unit 663 -->

Figure 5-4-1-2 Fenêtre de réglage visuel Gamma

<!-- Source EN PDF p.77, unit 664 -->

#### 5.4.2 Méthode d'accord de la courbe de gamma {#542-tuning-method-of-gamma-curve}

<!-- Source EN PDF p.77, unit 665 -->

Il y a deux courbes sur les axes, la bleue est la courbe d'origine, la rouge est la courbe de réglage du courant, lorsque le pointeur se déplace vers le point sur la courbe rouge, il sera affiché comme flèches de haut et de bas, vous pouvez faire glisser le point pour se déplacer vers le haut et vers le bas, La courbe rouge va changer avec la position du point, comme le montre la figure 5-4-2-1.

<!-- Source EN PDF p.77, unit 666 -->

![Figure technique du PDF anglais, page 77](/docs/rockchip-iq-tools/assets/en-p077-figure-02.webp)

<!-- Source EN PDF p.77, unit 667 -->

Figure 5-4-2-1 La courbe après avoir traîné le point

<!-- Source EN PDF p.78, unit 668 -->

Modifier le --Gamma Coeff. dans Curve Coeff à 1.5 et appuyez sur -Entrée, une nouvelle courbe sera générée selon le coefficient, comme indiqué dans la figure 5-4-2-2

<!-- Source EN PDF p.78, unit 669 -->

![Figure technique du PDF anglais, page 78](/docs/rockchip-iq-tools/assets/en-p078-figure-01.webp)

<!-- Source EN PDF p.78, unit 670 -->

Figure 5-4-2-2 Produire des courbes en utilisant des coefficients

<!-- Source EN PDF p.79, unit 671 -->

## 6 Autres fonctions {#6-other-functions}

<!-- Source EN PDF p.79, unit 672 -->

### 6.1 Fonction d'importation de fichiers IQ {#61-iq-file-import-function}

<!-- Source EN PDF p.79, unit 673 -->

Cliquez sur "Transfert de fichiers" - "Envoyer un fichier vers un périphérique" dans la barre de menus, sélectionnez le fichier IQ à transférer, et entrez le chemin pour enregistrer le fichier IQ sur l'appareil, comme indiqué dans la figure 6-1-1, cliquez sur -Send, après le transfert compliqué, le fichier peut être trouvé dans le chemin cible.

<!-- Source EN PDF p.79, unit 674 -->

![Figure technique du PDF anglais, page 79](/docs/rockchip-iq-tools/assets/en-p079-figure-01.webp)

<!-- Source EN PDF p.79, unit 675 -->

Figure 6-1-1 Définissez le chemin de transfert

<!-- Source EN PDF p.79, unit 676 -->

![Figure technique du PDF anglais, page 79](/docs/rockchip-iq-tools/assets/en-p079-figure-02.webp)

<!-- Source EN PDF p.79, unit 677 -->

Figure 6-1-2 Réussite du transfert de dossiers

<!-- Source EN PDF p.79, unit 678 -->

### 6.2 Simulation brute hors ligne {#62-offline-raw-simulation}

<!-- Source EN PDF p.79, unit 679 -->

Cette fonction est utilisée pour importer l'image brute de retour dans le panneau, et exécutez le ISP pour la traiter.

<!-- Source EN PDF p.79, unit 680 -->

1. Cliquez sur -Fichier - Envoyer l'image RAW à Device - pour ouvrir la fenêtre de configuration

<!-- Source EN PDF p.80, unit 681 -->

![Figure technique du PDF anglais, page 80](/docs/rockchip-iq-tools/assets/en-p080-figure-01.webp)

<!-- Source EN PDF p.80, unit 682 -->

Figure 6-2-1 Ouvrir la page de configuration Raw

<!-- Source EN PDF p.80, unit 683 -->

2. Cliquez sur -Add- pour charger les fichiers bruts

<!-- Source EN PDF p.80, unit 684 -->

![Figure technique du PDF anglais, page 80](/docs/rockchip-iq-tools/assets/en-p080-figure-02.webp)

<!-- Source EN PDF p.80, unit 685 -->

Figure 6-2-2 Charge Image brute

<!-- Source EN PDF p.80, unit 686 -->

Note: Cette fonction ne prend en charge que le format -kraw, et les données internes sont -compact+align256. D'autres formats peuvent être convertis en lots à l'aide de l'outil RKRAW. Veuillez également configurer -RKRawV2-- dans -config.ini--1 lors de la capture de Raw. (Pour la méthode de capture en ligne de Raw, veuillez consulter la description de la section 3.7.2)

<!-- Source EN PDF p.81, unit 687 -->

3. Cliquez sur -Envoyer - l'image Raw sur le périphérique, et cela générera un fichier de configuration sous -

<!-- Source EN PDF p.81, unit 688 -->

![Figure technique du PDF anglais, page 81](/docs/rockchip-iq-tools/assets/en-p081-figure-01.webp)

<!-- Source EN PDF p.81, unit 689 -->

Figure 6-2-3 Envoyer l'image brute à l'appareil

<!-- Source EN PDF p.81, unit 690 -->

5. Ne fermez pas cette fenêtre et redémarrez l'application de la caméra. Après que l'appareil détecte le fichier de configuration, il passera au mode de simulation hors ligne.

<!-- Source EN PDF p.81, unit 691 -->

6. Cliquez sur -Run-- pour démarrer le processus de simulation.

<!-- Source EN PDF p.81, unit 692 -->

7. Les images brutes sont envoyées à l'ISP une par une et les images traitées peuvent être vues dans l'aperçu de l'application de la caméra. Dans cet état, il prend en charge: lecture et écriture de paramètres de réglage en ligne, et capture des images YUV.

<!-- Source EN PDF p.81, unit 693 -->

8. Si vous devez remplacer le fichier brut, reportez-vous au processus suivant :

<!-- Source EN PDF p.81, unit 694 -->

1) Cliquez sur Arrêter pour arrêter la simulation hors ligne.

<!-- Source EN PDF p.81, unit 695 -->

2) Cliquez sur Ajouter pour charger les fichiers bruts.

<!-- Source EN PDF p.81, unit 696 -->

3) Cliquez sur Envoyer pour envoyer les fichiers bruts.

<!-- Source EN PDF p.81, unit 697 -->

4) Cliquez sur Exécuter pour démarrer la simulation hors ligne.

{% endraw %}
