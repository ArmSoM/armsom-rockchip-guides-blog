---
title: 'Guide d''application RK3668 : diapositives techniques, NPU 44 TOPS et téléchargement PDF'
description: 'Lire le jeu d''applications RK3668 REL02 avec diapositives techniques originales : CPU, GPU, NPU, LPDDR6, multimédia, interfaces et planification de produits ArmSoM.'
excerpt: 'Lire le jeu d''applications RK3668 REL02 avec diapositives techniques originales : CPU, GPU, NPU, LPDDR6, multimédia, interfaces et planification de produits ArmSoM.'
translation_key: rk3668-application-guide-rel02
slug: rk3668-application-guide-rel02
lang: fr
date: '2026-11-06'
author: ArmSoM
category: ai
products: []
tags:
- RK3668
- Rockchip
- ArmSoM
- NPU
- LPDDR6
- PDF
image: /assets/rk3668-rel02/en/page-8.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK3668 combine traitement général, sur le dispositif AI, vidéo, affichage et extension à grande vitesse dans une plate-forme proposée. Le jeu d'application RK3668 montre la direction de Rockchip , pour un nouveau SoC phare et fournit une entrée utile pour la planification future du matériel ArmSoM.

Cet article suit le document PDF de la série **REL02, daté du 2026-10-09 dans son nom de fichier, avec 9 pages**. Les pages de couverture et les pages techniques sont incluses comme images claires; cliquez dessus pour les agrandir. Le fichier PDF inchangé est téléchargeable ci-dessous. Les chiffres conservent la mise en page source, le texte étant localisé en anglais. Les données de la carte, les noms de modèles et les marques de source sont conservés. Il s'agit de traductions rédactionnelles, et non d'une édition officielle en anglais de Rockchip; le PDF original reste disponible pour comparaison. **Les graphiques sont des figures sources, et non des mesures ArmSoM. Les horloges prévues, les plans de chronométrage et d'interfaces d'ingénierie-échantillon ne sont pas des spécifications de production finales.**

[![Figure localisée en anglais · Source PDF page 1: Couverture: RK3668 Application](/assets/rk3668-rel02/en/page-1.webp)](/assets/rk3668-rel02/en/page-1.webp)

* Figure localisée en anglais · Source PDF page 1: Couverture: RK3668 Application.*


## 1. Feuille de route: garder RK3668 et RK3688 séparés {#1-roadmap-keep-rk3668-and-rk3688-separate}

Page 2 identifie RK3668 comme une plate-forme de 6nm avec 6× Cortex-A725 + 2× Cortex-A520, Mali G2 GPU et un 44 TOPS NPU clairsemé. RK3688 apparaît séparément comme un plan phare ultérieur. **Les spécifications RK3668 ne doivent pas être re-étiquetées comme les spécifications RK3688.**

La page 3 donne **Q1 2027** pour les échantillons d'ingénierie (ES). Il s'agit d'un jalon de planification, pas d'une date de production en série ou d'un lancement de produit ArmSoM. Les détails de l'emballage restent à déterminer, avec une hauteur de 0,65 et aucune dimension finale de l'emballage. Le raccourci historique de la plate-forme dans la feuille de route devrait être vérifié par rapport à chaque documentation propre modèle lors de la sélection du matériel.

[![Figure localisée en anglais · Source PDF page 2: Feuille de route phare du SoC](/assets/rk3668-rel02/en/page-2.webp)](/assets/rk3668-rel02/en/page-2.webp)

* Figure localisée en anglais · Source PDF page 2 : Feuille de route du SoC.*


## 2. CPU et GPU: la migration des logiciels est aussi importante que le calcul {#2-cpu-and-gpu-software-migration-matters-as-much-as-compute}

Le processeur Armv9.2 combine six carottes Cortex-A725 à un maximum de 2.5GHz** ** attendu et deux carottes Cortex-A520 à un nombre de carottes 2.2GHz** prévu. Le jeu de cartes contient les fonctions de sécurité SVE2 et RME, MTE, PAC et BTI, ainsi que 4MB L3, 4MB SLC et 4MB SRAM.

**Exécution 64 bits** est une contrainte de migration clé : la source dit que les APK 32 bits et les programmes ELF ne peuvent pas fonctionner directement. Inventaire des applications Android, bibliothèques propriétaires, services périphériques et dépendances algorithme avant la migration. Une fonction de sécurité matérielle n'établit pas non plus qu'un SDK particulier l'autorise par défaut.

Le GPU est Mali G2 Pro MC4 à un **maximum attendu 1.1GHz**. La virtualisation assistée par le matériel est listée pour jusqu'à 16 VM. Cette limite n'est pas une promesse de performance par instance; les pilotes, l'horaire et les charges de travail simultanées doivent être validés. Le débit FP32 et le débit GFXBench MH30 sont des métriques différentes.

|métrique dans la source|RK3668|RK3588|
|---|---|---|
|CPU kDMIPS|213.8|105.0|
|Geekbench 6 monocore|1340|900|
|GPU FP32 (GFLOPS)|1228|512|
|GFXBench MH30 (fps)|287.0|144.4|

Le graphique CPU est marqué **kDMIPS**, pas un DMIPS simple. La source décrit le nombre multicore comme une somme linéaire et GB6 comme un seul cœur. MH30 est OpenGL ES 3.0 à 1080P hors écran. Les plates-formes d'essai complètes et les conditions d'exploitation sont absentes, de sorte que ces nombres ne sont pas des garanties de performance du produit.

[![Figure localisée en anglais · Source PDF page 4: Comparaisons de l'architecture et des performances du CPU](/assets/rk3668-rel02/en/page-4.webp)](/assets/rk3668-rel02/en/page-4.webp)

* Figure localisée en anglais · Page PDF source 4: Comparaisons de l'architecture et des performances du CPU.*


[![Figure localisée en anglais · Page PDF source 5 : Configuration, performance et virtualisation du GPU](/assets/rk3668-rel02/en/page-5.webp)](/assets/rk3668-rel02/en/page-5.webp)

* Figure localisée en anglais · Source PDF page 5 : Configuration, performance et virtualisation du GPU.*


## 3. NPU: conserver la qualification INT8 Sparse {#3-npu-retain-the-int8-sparse-qualification}

Le graphique de la page 6 indique explicitement **TOPS (INT8 Sparse)** et montre 44.0 pour RK3668. Le texte énumère séparément les charges de travail 8.8 TOPS par cœur et par transformateur. La division ne constitue pas à elle seule l'organisation centrale interne, et le faible débit ne doit pas être comparé directement avec des conventions de mesure différentes.

Les formats entiers incluent INT2/INT3/INT4/INT6/INT8/INT16; les formats à point flottant comprennent FP4/FP6/FP8/FP16. Les combinaisons énumérées sont W1.58A8, W2A8, W2A16, W4A8 et W4A16. Les caractéristiques comprennent l'échantillon GRID 3D, le soutien amélioré du MoE et l'échantillonnage spéculatif. Les noms logiciels comprennent Caffe, TFLite, PyTorch, ONNX NN et Android NN.

Ce sont des directions utiles pour les pipelines de vision/langue, la perception robotique et l'inférence de bord. Le pont ne permet pas d'établir le support d'un modèle particulier, la précision quantifiée, la longueur du contexte, les jetons/s ou la puissance soutenue. Tester la conversion, la couverture de l'opérateur, l'utilisation de la mémoire et la latence de bout en bout avec le SDK et les échantillons pertinents.

[![Figure localisée en anglais · Source PDF page 6 : Formats NPU, caractéristiques et débit éparpillé](/assets/rk3668-rel02/en/page-6.webp)](/assets/rk3668-rel02/en/page-6.webp)

* Figure localisée en anglais · Source PDF page 6 : formats NPU, caractéristiques et débits clairs.*


## 4. Mémoire et stockage: 128 GB/s est une spécification spécifiée {#4-memory-and-storage-128-gbs-is-a-stated-specification}

Page 7 liste les LPDDR5/5X-8533, 4×16-bit et 68 GB/s; LPDDR6-10667, 4×24-bit et 128 GB/s; et jusqu'à l'adresse 64GB. **L'adresse n'est pas une promesse que chaque carte porte 64GB RAM.**

La page 3 énumère séparément les LPDDR5x-8533 et LPDDR6-10667 64 bits, suivis de `128GB*0.88=112GB*0.8=90GB`. Ceci diffère de la présentation nominale de bande passante de la page 7. Les coefficients ne sont pas entièrement expliqués; aucun des coefficients 90, 112 ou 128 n'est traité ici comme une bande passante d'application mesurée.

Le stockage comprend l'UFS 4.0, deux voies, Gear5B (11.7 GB/s), eMMC 5.1, SDMMC et SPI. L'aperçu donne également les noms NVMe, SFC, eMMC HS400 et --SDIO 3.0 avec HS200. Ce dernier libellé est conservé dans l'image source; son association de mode nécessite une documentation d'interface formelle plutôt qu'une correction éditoriale. La bande passante de l'UFS n'est pas un débit de système de fichiers soutenu.

[![Figure localisée en anglais · Source PDF page 7: Bande passante de mémoire et de stockage](/assets/rk3668-rel02/en/page-7.webp)](/assets/rk3668-rel02/en/page-7.webp)

* Figure localisée en anglais · Source PDF page 7 : Mémoire et bande passante de stockage.*


## 5. Multimedia, expansion et domaine de la sécurité {#5-multimedia-expansion-and-the-safety-domain}

La vue d'ensemble dense est résumée par la zone de conception ci-dessous. La formulation complète reste visible dans l'image de la page 3.

|Bloc|Capacités de la source|
|---|---|
|Décoder|H.265/H.264/VP9/AV1/AVS2, etc.; jusqu'à 8K@120|
|Encodage|H.264/H.265; jusqu'à 8K@60; 10 bits/YUV444|
|Affichage|Jusqu'à 2×8K60 ou 6×4K60; deux combinaisons HDMI2.1/eDP1.4/DP avec DSC; un TX MIPI-DSI à 4 voies avec DSC; Type-C + DP|
|Entrée vidéo|Double 24MP + un ISP de 16MP; HDR, 3DNR, 140dB HDR, LFM, 4 cellules, FEC; 4×MIPI CSI-2, C/D-PHY et DVP|
|Blocs d'images|Pitching AVSP, correction FEC fisheye, qualité d'image VDPP, sous-système vidéo VPSS, profondeur stéréo DFS|
|Expansion|PCIe 5.0/3.0; 4×SATA3.1, double USB3.0 DRD, double XGMII, combo 3×10G PHY, double RGMII|
|USB|1×USB3.2-10G DRD avec type C/DP; 1×USB2.0 OTG; 2×USB2.0 hôte|
|Audio|SAI (20 voies de source), 20-ch ASRC, 2×8-ch PDM|
|Domaine de sécurité|Double M52 avec DCLS, détection d'erreurs, BIST, démarrage sécurisé et rapide|
|Sécurité et autres E/S|Arm TrustZone, coffre/jTAG sécurisé, échelle de clé, moteur de chiffrement, HDCP; I2C/I3C/SPI/UART/GPIO, 6×CAN, DSMC|

PCIe 5.0 dit - -4 contrôleurs , mais aussi liste `1*4-lane+2*2-lane, 2*1-lane`, laissant le total et la panne ambigu. PCIe 3.0 dit cinq contrôleurs avec 1×4, 2×2 et 2×1. **N'ajoutez pas toutes les voies, les contrôleurs et les PHYs combo pour revendiquer simultanément les interfaces de carte disponibles.** Il est toujours nécessaire de faire des multiplexages d'épingles, des combinaisons de voies et des tables de concordance.

De même, le décodage, l'encodage et les affichages multiples 8K sont des limites indiquées séparément, et non la preuve que tous les formats, sorties et tâches d'IA peuvent fonctionner simultanément à leur maximum. Les caractéristiques du domaine de la sécurité n'établissent pas de niveau de certification de sécurité fonctionnelle.

[![Figure localisée en anglais · Page PDF source 3: Aperçu des spécifications RK3668](/assets/rk3668-rel02/en/page-3.webp)](/assets/rk3668-rel02/en/page-3.webp)

* Figure localisée en anglais · Source PDF page 3: RK3668 aperçu des spécifications.*


## 6. Transformer dix directives d'application en projets d'ingénierie {#6-turning-ten-application-directions-into-engineering-projects}

Page 8 liste les serveurs Android, les écrans interactifs, NVR, CVR, le contrôle d'affichage, les robots, NAS, PLC, les cockpits et les PC BOX. Voici une analyse technique, et non une liste de produits livrés :

| Scénario | Capacités à évaluer | Vérifications avant la production |
| --- | --- | --- |
| Serveurs Android, PC en BOX | CPU multicore, virtualisation GPU, instances multiples | Dépendances 64 bits, ressources par exemple, images et charge soutenue |
| Robotique | ISP, profondeur stéréo, NPU, CAN | Synchronisation des capteurs, précision du modèle et latence de contrôle-chemin |
| NVR, CVR | Entrée vidéo, codecs et AI | Chaînes, débits, bande passante de stockage et thermiques |
| Affichages interactifs, contrôle d'affichage | Nombreuses sorties et traitement image/vidéo | Combinaisons de résolution, multiplexage, latence d'affichage et pilotes |
| NAS | PCIe, SATA, réseau et mémoire | PHYs disponibles, combinaisons de stockage, débit réseau et puissance |
| PLC, cockpit intelligent | Domaine de sécurité, CAN et périphériques généraux | Comportement en temps réel, traitement des défauts, exigences de logiciel et de certification |

Commencez par le goulot d'étranglement de l'application. Un NAS a besoin de plus d'un numéro de génération PCIe : le réseautage et SATA peuvent partager des ressources. Un robot a besoin de plus que TOPS : la latence de capture à contrôle est importante.

[![Figure localisée en anglais · Source PDF page 8 : Dix directives pour la demande](/assets/rk3668-rel02/en/page-8.webp)](/assets/rk3668-rel02/en/page-8.webp)

* Figure localisée en anglais · Source PDF page 8 : Dix directives de demande.*


## 7. Planification des produits ArmSoM {#7-armsom-product-planning}

ArmSoM prévoit suivre de près RK3668 et faire avancer les produits connexes dès que des échantillons, le support SDK et la validation matérielle rendent la production possible. Ce jeu de cartes n'établit pas les noms de modèles, les facteurs de forme, les configurations de mémoire, les interfaces exposées, les dates de prix ou de lancement.

La préparation utile aujourd'hui comprend un inventaire de dépendance 64 bits, des listes de modèles/opérateurs, des exigences en matière de caméra/d'affichage/entreposage et des cibles de puissance/thermique. Pour plus d'informations sur le produit, veuillez suivre le site [ArmSoM](https://www.armsom.org/) et [documentation](https://docs.armsom.org/). Le précédent [RK3668 Outlook](/fr/articles/rockchip-rk3668-outlook/) fournit un contexte en langue chinoise; cet article ajoute des pages originales et la source téléchargeable pour une inspection directe.

## 8. Télécharger le PDF original {#8-download-the-original-pdf}

<a href="/downloads/rk3668/RK3668-SoC-Application-REL02-20261009.pdf" download>Télécharger l'application originale RK3668 REL02 PDF (9 pages, environ 1.41 MB)</a>

Le fichier est inchangé, conservant sa mise en page, ses graphiques et ses marques originales. Les chiffres utilisent un texte localisé; la source PDF reste inchangée. Cet article fournit une interprétation et une analyse de l'application. Les conceptions réelles nécessitent toujours une fiche technique officielle, un guide matériel et un support SDK.
