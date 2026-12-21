---
title: 'Liste des fournisseurs approuvés par Rockchip DDR : matrice de compatibilité complète'
description: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
translation_key: 025-rockchip-ddr-avl
slug: 025-rockchip-ddr-avl
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: production
products:
- Sige7
- CM5
tags:
- Rockchip
- AVL
- approuvé par le DDR
- matériel
keywords: 'Liste des fournisseurs approuvés Rockchip DDR : matrice de compatibilité complète, ArmSoM, BSP'
excerpt: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Liste des fournisseurs approuvés par Rockchip DDR : matrice de compatibilité complète

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

Il s'agit d'une référence de sélection de composants au niveau de la plateforme pour les projets ArmSoM, et non d'une liste de pièces interchangeables vérifiées sur chaque tableau ArmSoM. Pour Sige7 (RK3588) et CM5 (RK3576), consultez la colonne SoC exacte, schématique, BOM peuplé, paquet, rails électriques et révision de carte. L'intégrité des signaux au niveau de la carte et la validation de la production demeurent nécessaires. La source ne spécifie pas une version universelle SDK/BSP ou noyau; correspond à votre BSP, firmware de démarrage et pilotes libérés, et obéit aux notes spécifiques à la partie. Aucun essai matériel n'a été effectué pour cet article; les états sources et les exemples ne sont pas des mesures ArmSoM.

Source : `Rockchip_DDR_Approved_Vendor_List_ver3.01.pdf`, V3.01.

Les fichiers fournis dans les dossiers chinois et anglais sont identiques en octets et principalement en anglais. Les trois éditions utilisent les mêmes figures originales ; il n'y a pas de chiffres distincts en langue chinoise. Le texte de couverture/juridique et l’historique des révisions sont omis. Les notes techniques de bas de page sont conservées.

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7) · [ArmSoM CM5](https://docs.armsom.org/armsom-cm5) · [Notes de rédaction](/docs/rockchip-avl-ddr-approved/EDITORIAL-NOTES.md)

## 1. Comment lire cette liste {#1-how-to-read-this-list}

Les symboles d'état décrivent la portée de la validation de la source, et non l'approbation automatique de votre tableau. Les cellules vides restent vides ; ne les interprétez pas comme un support. Les numéros de pièces, suffixes, quantités et statuts de plate-forme sont conservés. EOL signifie fin de vie ; AUTO et IT sont conservés comme labels de source, et non comme qualifications nouvellement certifiées.

| Symbole | Signification dans ce document |
| --- | --- |
| √ | Entièrement testé et en production de masse. |
| T/A | Échantillons testés et applicables ; une vérification de la production est requise. |
| S/A | Échantillons testés et applicables, mais de petites marges ou d'autres risques nécessitent une validation de la production. |
| N/A | Sans objet. |
| Vide | Non évalué. |

- Rockchip valide un nombre limité d'échantillons de fournisseurs. Effectuer une validation au niveau du produit, y compris les exigences de sûreté et de sécurité applicables, avant la production.

- Suivez la disposition de référence et les règles de disposition du PCB de la zone DRAM Rockchip sans modifier le modèle de référence.

- Les numéros de référence des DRAM contiennent généralement deux sections séparées par un trait d'union : la première décrit le type de mémoire, la densité, l'organisation et le package ; le second désigne généralement le débit de données. Pour les fournisseurs tels que ESMT, RAYSON, CXMT, BIWIN, Kingston, Foresee et Goldkey, la deuxième section contient également d'autres informations importantes.

- La source traite les pièces avec la même première section de numéro de pièce que celle prise en charge lorsqu'elles sont marquées √, T/A ou S/A, en ignorant un suffixe qui représente uniquement le débit de données. Vérifiez le débit de données réel dans la fiche technique DRAM et configurez le menuconfig du noyau selon vos besoins ; n'ignorez pas les suffixes contenant d'autres informations.

- Le PDF original met en évidence les mises à jour en jaune. Cette édition conserve la surbrillance jaune sur les cellules de tableau remplies, le cas échéant.

- La source indique que les produits DDR répertoriés ne nécessitent aucune modification logicielle, sauf indication contraire dans une note d'application. Appliquez toujours les notes attachées à la pièce et à la plate-forme exactes.

- Les tests sont spécifiques à la plateforme. Les résultats d’une plateforme ne doivent pas être utilisés comme validation pour une autre.

## 2. Notes de demande {#2-application-notes}

### [1] {#1}

Parce que le paquet manque de broche d'adresse A15, RK2906-6, RK2906-8 et RK3066 ne prennent pas en charge 512M*8 DDR3.

### [2] {#2}

Seul RK3128 est pris en charge.

### [3] {#3}

Pour ces SoC, les DRAM VDD et VDDQ doivent être fournis avec 1.5V.

### [4] {#4}

Sur RK3399, utilisez rk3399_ddr_XXXMHz_v1.22.bin et rk3399_bl31_v1.28.elf ou versions ultérieures. Sur RK3399pro, utilisez rk3399pro_ddr_XXXMHz_v1.22.bin et rk3399pro_bl31_v1.28.elf ou versions ultérieures pour un fonctionnement stable.

### [5] {#5}

Seules les pièces produites après le code de semaine 1937 (2019, semaine 37) peuvent être utilisées. Les pièces antérieures peuvent provoquer des plantages ou une instabilité.

![Photographie de marquage partiel de source \[5\]](/docs/rockchip-avl-ddr-approved/assets/en-p04-figure01.webp)

*Photographie de marquage de la pièce source [5]*

### [6] {#6}

Le DDR doit démarrer à 400MHz. Utilisez XXXX_ddr_400MHz_vX.XX.bin lors de la fusion du chargeur.

### [7] {#7}

Sur RK3568/RK3566, mettez à jour le chargeur en rk3568_ddr_xxxMHz_v1.09.bin / rk3566_ddr_xxxMHz_v1.09.bin ou plus tard.

### [8] {#8}

Seules les pièces après le code de semaine 2101 (2021, semaine 01) peuvent être utilisées ; les pièces antérieures peuvent provoquer des plantages ou une instabilité.

![Photographie de marquage partiel de source \[8\]](/docs/rockchip-avl-ddr-approved/assets/en-p04-figure02.webp)

*Photographie de marquage de la pièce source [8]*

### [9] {#9}

Seules les pièces après le code semaine 2118 peuvent être utilisées. Les quatre premiers chiffres de la troisième ligne de marquage signifient 2021, semaine 18. Les pièces antérieures peuvent provoquer des crashs ou une instabilité.

![Photographie de marquage partiel de source \[9\]](/docs/rockchip-avl-ddr-approved/assets/en-p04-figure03.webp)

*Photographie de marquage de la pièce source [9]*

### [10] {#10}

Seules les pièces après le code semaine 022 peuvent être utilisées. Les trois premiers chiffres de la quatrième ligne de marquage signifient 2020, semaine 22. Les pièces antérieures peuvent provoquer des crashs ou une instabilité.

![Photographie de marquage partiel de source \[10\]](/docs/rockchip-avl-ddr-approved/assets/en-p04-figure04.webp)

*Photographie de marquage de la pièce source [10]*

### [11] {#11}

Pour les produits LPDDR4/LPDDR4X combinés, seul le mode LPDDR4 est approuvé; le fonctionnement stable de LPDDR4X n'est pas garanti. VDDQ doit être 1.1V, et non 0.6V.

### [12] {#12}

Pour le mode LPDDR4X sur RK3568/RK3566, mettez à jour la bin DDR en V1.13 ou plus tard.

### [13] {#13}

Seules les pièces après le code semaine 201 peuvent être utilisées. La source décrit les trois premiers chiffres de la quatrième ligne comme étant 2022, semaine 2 ; les pièces antérieures peuvent tomber en panne. L'interprétation du code/date nécessite une confirmation.

![Photographie de marquage partiel de source \[13\]](/docs/rockchip-avl-ddr-approved/assets/en-p04-figure05.webp)

*Photographie de marquage de la pièce source [13]*

### [14] {#14}

Des problèmes non réparables existent à 4266Mbps. La source limite la fréquence maximale à 3733, sans préciser son unité.

### [15] {#15}

Les performances de LPDDR4/LPDDR4X sur RV1126/RV1109 sont insuffisantes; évaluer avant utilisation.

### [16] {#16}

Le fonctionnement n'est pas normal entre 400MHz et 625MHz. N'utilisez pas cette bande de fréquence en DTS.

### [17] {#17}

Sur RK3588, mettre à jour les versions rk3588_ddr_lp4_2112MHz_lp5_2736MHz_v1.10.bin et rk3588_bl31_v1.37.elf ou suivantes.

### [18] {#18}

Dans la comparaison de l'échantillon source, l'échantillon de gauche peut ne pas démarrer ; le bon échantillon a réussi le test de source.

![Photo de marquage partiel source \[18\] — FAIL](/docs/rockchip-avl-ddr-approved/assets/en-p04-figure06.webp)

*Photographie de marquage de la pièce source [18] — ÉCHEC*

![Photo de marquage partiel source \[18\] — PASS](/docs/rockchip-avl-ddr-approved/assets/en-p04-figure07.webp)

*Photographie de marquage de la pièce source [18] — PASS*

### [19] {#19}

Le RK3576, mettez à jour le bac DDR vers la version 1.04 ou ultérieure.

### [20] {#20}

Seuls les produits après le code de semaine 2328 sont marqués S/A ; les produits antérieurs à 2328 sont N/A et peuvent ne pas fonctionner dans les applications client. La source décrit également les quatre derniers chiffres de la troisième ligne comme 2024, semaine 11, tandis qu'une autre phrase indique 2023, semaine 28. Cette contradiction est retenue pour confirmation.

![Photo de marquage de la partie source \[20\]](/docs/rockchip-avl-ddr-approved/assets/en-p05-figure01.webp)

*Photographie de marquage de la pièce source [20]*

### [21] {#21}

Utilisez le modèle dans lequel DDR3_A15 est connecté à la puce DDR.

### [22] {#22}

Désactivez l'auto-rafraîchissement automatique, la commutation de fréquence et le réveil en veille avant utilisation. Voir https://redmine.rock-chips.com/boards/6/topics/274 .

### [23] {#23}

Les produits portant les codes hebdomadaires 2333, 2409, 2417, 2419, 2427 et 2431 ne répondent pas aux exigences. L'exemple utilise les quatre premiers chiffres de la troisième ligne ; 2333 signifie 2023, semaine 33.

![Photographie de marquage partiel de la source \[23\]](/docs/rockchip-avl-ddr-approved/assets/en-p05-figure02.webp)

*Photographie de marquage de la pièce source [23]*

### [24] {#24}

Mettre à jour ddr.bin en v1.23 ou plus tard. Tirez la broche DDR CA_ODT jusqu'à VDD2; cela nécessite un changement de configuration des PCB.

### [25] {#25}

Sur RK3588, utilisez rk3588_ddr_lp4_2112MHz_lp5_2736MHz_v1.18.bin ou une version ultérieure; sur RK3576, utilisez rk3576_ddr_lp4_2112MHz_lp5_2736MHz_v1.06.bin ou une version ultérieure.

### [26] {#26}

Si un produit DDR supporte une fréquence inférieure à la plate-forme maximale, définissez vous-même une fréquence correspondante. Voir "修改DDR bin文件" dans Rockchip_Developer_Guide_DDR_CN ou "Modifier le fichier de bin DDR" dans Rockchip_Developer_Guide_DDR_EN.

### [27] {#27}

Pour K3PE0E000A-XGC2, changez RZQ en NC.

### [28] {#28}

Pour K3PE0E000M-XGC2, changez RZQ à 150 ohm.

### [29] {#29}

Pour la DRAM 256M16 sur RK3066 et RK31xx, appliquez les correctifs à fréquence fixe. Suivez strictement la disposition du PCB de référence car les exigences d'intégrité du plan de référence sont élevées.

### [30] {#30}

NT5AD512M16C4-JR (Version spécifique) a passé les tests de qualification source, mais les lots de production plus anciens ont des problèmes connus. Contactez Nanya Technology pour distinguer les lots validés.

### [31] {#31}

Sur RK3576, utilisez rk3576_ddr_lp4_2112MHz_lp5_2736MHz_v1.10.bin ou une version ultérieure.

### [32] {#32}

BWMYAX32P8A-64G après la semaine code 2514 est S/A; la production antérieure est S/A et ne peut pas fonctionner correctement dans l'application client citée. La source appelle 2514 -2025, semaine 4-, mais dit également -semaine 14- ; confirmer la limite de lot. BWMYAX32P8A-32G après la semaine code 2502 est S/A; la production antérieure est S/A et a la défaillance de l'application client déclarée avant la semaine 2 de 2025.

![Source photographie de marquage partiel \[32\]](/docs/rockchip-avl-ddr-approved/assets/en-p05-figure03.webp)

*Photographie de marquage de la pièce source [32]*

## Tableaux de compatibilité complets {#complete-compatibility-tables}

Les tableaux sont séparés par page source pour la traçabilité, non raccourcis. Faites défiler horizontalement pour voir chaque colonne SoC. Les entrées source répétées sont conservées, y compris les doublons conflictuels.

### Consommateur — Source page 7 {#consumer--source-page-7}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Micron | MT47H64M16HR-25 | EOL | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT41J128M8JP-15E:G (D9MNL) |  | 1 Go de bits | 128M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT41K128M8DA-107:J (D9RDJ) |  | 1 Go de bits | 128M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |
| Micron | MT41K64M16TW-107:J (D9SFT) |  | 1 Go de bits | 64M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT41J128M16HA-15E:D (D9LGQ) |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT41J256M8HX-15E:D (D9LGK) |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Micron | MT41K256M8DA-125:K (D9PSH) |  | Bit 2G | 256M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Micron | MT41K256M8DA-125:M (D9PFJ) |  | Bit 2G | 256M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Micron | MT41K128M16HA-15E:D (D9LJM) |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT41K128M16JT-125:K (D9PTK) |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  | T/A |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A |
| Micron | MT41K128M16JT-107:K (D9PSZ) |  | Bit 2G | 128M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  | T/A |  | T/A |  |  |  |  |  |
| Micron | MT41K512M8RH-125:E (D9QBJ) |  | Bit 4G | 512M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A [1] |
| Micron | MT41K512M8RG-107:N (D9RVX) |  | Bit 4G | 512M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |
| Micron | MT41K512M8DA-107:P (D9SGQ) |  | Bit 4G | 512M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |
| Micron | MT41K256M16RE-15E:D (D9PBF) |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT41K256M16HA-125:E (D9PXV) |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Micron | MT41K256M16LY-107:N (D9SDD) |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A | T/A | T/A | T/A |
| Micron | MT41K256M16TW-107:P (D9SHD) |  | Bit 4G | 256M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  |  | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  |  | T/A |
| Micron | MT41K256M16TW-107 IT:P (D9SHG) |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Micron | MT41K512M16HA-125:A (D9STQ) | EOL | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | √ |  |  |  |  | T/A |  |  |  |  |  |  |
| Micron | MT41K512M16HA-107:A (D9SDQ) | EOL | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Micron | MT41K512M16VRP-107IT:P (D9ZWN) |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Micron | MT40A256M16GE-083E:B (D9TGQ) | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  |  | T/A |  | T/A |  |  |  |  |  |
| Micron | MT40A256M16GE-075E:B (D9TGS) | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A | T/A | T/A |  | T/A |  |  |  |  |  |
| Micron | MT40A512M16TB-062E:J (D9WWP) | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  | T/A |  | T/A |  |  |  |  |  |
| Micron | MT40A512M16JY-083E:B (D9TBK) |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  | T/A |  | T/A |  |  |  |  |  |  |  |  |  |  |
| Micron | MT40A512M16TB-062E:R (D8BPK) |  | 8G bits | 512M×16 | DDR4 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Micron | MT40A512M16LY-062E:E (D9WFJ) | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT40A1G16WBU-083E:B (D9TPH) | EOL | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  |  | T/A |  | T/A |  |  |  |  |  |
| Micron | MT40A1G16KD-062E:E (D9ZFW) | EOL | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| Micron | MT40A1G16TB-062E:F (D8CJX) |  | 16 Go | 1024M×16 | DDR4 | 96balle | T/A | T/A |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Micron | MT40A2G16SKL-062E:B (D9XQF) |  | 32 Go | 2048M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT42L128M32D1GU-25 WT:A (Z9QHG) |  | Bit 4G | 128M×32 | LPDDR2 | 134balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Micron | MT42L256M16D1GU-18 WT:A (D9RLT) |  | Bit 4G | 256M×16 | LPDDR2 | 134balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT42L128M64D2LL-25 WT:A (D9QQG) |  | 8G bits | 128M×32×2Ch | LPDDR2 | 216balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | N/A |
| Micron | MT52L256M32D1PF-107 WT:B (D9SRZ) |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |
| Micron | MT52L512M32D2PF-107 WT:B (D9SSF) |  | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A |  |  |  |
| Micron | MT52L256M32D1PF-093 WT:B (D9SVR) |  | 8G bits | 256M×32 | LPDDR3 | 178balle | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT52L512M32D2PF-093 WT:B (D9SVT) |  | 16 Go | 512M×32 | LPDDR3 | 178balle | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E128M16D1DS-046 WT:A (D9WXT) |  | Bit 2G | 128M×16 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  |  |  |  | S/A [11][15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E128M32D2DS-046 WT:A (D9WXR) |  | Bit 4G | 128M×32 | LPDDR4/LPDDR4X | 200balles | T/A |  |  |  | T/A |  |  |  |  | S/A [11][15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53B256M32D1NP-062 WT:C (D9TFT) | EOL | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Micron | MT53E256M32D2DS-053 WT:B (D9WRB) | EOL | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  |  |  | T/A [11] | S/A [11][15] |  |  | T/A [4][11] |  |  |  |  | T/A [4][11] |  |  |  |  |  |  |
| Micron | MT53E256M32D2FW-046 WT:B (D9ZKT) |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A [7][11] | T/A | T/A [7][11] | T/A [7][11] | S/A [11][15] |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Micron | MT53E256M32D1KS-046 WT:L (D8FCW) |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles | T/A |  |  |  | T/A | T/A |  | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Micron | MT53E384M32D2DS-053 WT:E (D9WRN) |  | 12G bits | 384M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E384M32D2FW-046 WT:E (D8BBR) |  | 12G bits | 384M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A [7][11] | T/A | T/A [7][11] | T/A [7][11] |  |  |  |  |  | T/A [11] |  |  |  |  |  |  |  |  |  |
| Micron | MT53B512M32D2NP-062 WT:C (D9TFW) | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Micron | MT53D512M32D2DS-053 WT:D (D9WHZ) |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  | T/A [11] | T/A |  | T/A | T/A | S/A [15] |  |  | T/A [11] |  |  |  |  | T/A |  |  |  |  |  |  |
| Micron | MT53E512M32D2NP-046 WT:E (D9WGB) | EOL | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A [7][11] | T/A [11] | T/A [7][11] | T/A [7][11] | S/A [11][15] |  |  | T/A [11] |  |  |  |  | T/A [11] |  |  |  |  |  |  |
| Micron | MT53E512M32D2NP-046 WT:F (D9XRR) | EOL | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  | T/A [11] |  |  |  |  |  |  |  |  |  |
| Micron | MT53E512M32D2FW-046 WT:D (D9ZZL) |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A [7] | T/A | T/A [7] | T/A [7] |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Micron | MT53E512M32D1NP-046 WT:B (D8BQM) |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A [11] | T/A | T/A [11] | T/A [11] |  |  |  | T/A |  | T/A [11] |  |  | T/A |  |  |  |  |  |  |
| Micron | MT53E512M32D4NQ-053 RS WT:F (D9ZBD) |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  |  |  | T/A [11] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E512M32D1ZW-046 WT:B (D8CSC) |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles | T/A |  |  |  | T/A | T/A |  | T/A | T/A |  |  |  | T/A |  | T/A |  |  | T/A |  |  |  |  |  |  |
| Micron | MT53E512M32D1ZW-046 B WT:B (D8FLP) |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Micron | MT53E768M32D4DT-046 WT:E (D9WRP) |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Micron | MT53E768M32D2ZW-046 WT:C (D8DTV) |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles | T/A |  |  | T/A | T/A | T/A | T/A | T/A | T/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| Micron | MT53D1024M32D4DT-053 WT:D (D9WHV) |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  | T/A | T/A [11] |  | T/A [7][11] | T/A [11] | S/A [11][15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53D1024M32D4DT-046 WT:D (D9WQG) |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  | T/A [11] |  |  |  |  |  |  |  | T/A [11] |  |  |  |  |  |  |  |  |  |
| Micron | MT53E1G32D2FW-046 WT:B (D8CJG) |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles | T/A |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  | T/A [11] |  |  |  |  |  |  |  |  |  |
| Micron | MT53E1G32D2FW-046 WT:C (D8DVT) |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | <mark>T/A</mark> | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E1536M32D4DE-046 WT:B (D8BDQ) | EOL | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E1536M32DDNQ-046 WT:A(D8BWF) |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E1536M32D4DE-046 WT:C(D8DDB) |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E2G32D4DE-046 WT:A (D9ZRD) |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A [7][11] | T/A | T/A [7][11] | T/A [7][11] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E2G32D4DE-046 WT:C (D8CJN) |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E2G32D4NQ-046 WT:C (D8BQX) |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E4G32D8CY-046 WT:C (D8CBG) |  | 128G bits | 4G×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A [17] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E4G32D8GS-046 WT:C (D8DPM) |  | 128G bits | 4G×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53B512M64D4NK-053 WT:C (D9TGF) | EOL | 32 Go | 512M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Micron | MT53E512M64D4NK-046 WT:D (D9XPK) | EOL | 32 Go | 512M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Micron | MT62F512M32D2DS-031 WT:B (D8BCN) |  | 16 Go | 512M×32 | LPDDR5 | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F512M32D1DS-020 WT:E (D8GSM) |  | 16 Go | 512M×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F768M32D2DS-020B WT:D (D8HHC) |  | 24G bits | 768M×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | <mark>T/A</mark> |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F1G32D4DS-031 WT:B (D8BFH) | EOL | 32 Go | 1024M×32 | LPDDR5 | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F1G32D2DS-026 WT:B (D8CTX) |  | 32 Go | 1G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F1G32D2DS-026 WT:C (D8DHC) |  | 32 Go | 1G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F1G32D2DS-020 WT:F(D8FQT) |  | 32 Go | 1G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F1536M32D4DS-026 WT:B(D8CNS) |  | 48 Go | 1536M×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F1536M32D4DS-020B WT:D(D8HPL) |  | 48 Go | 1536M×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | <mark>T/A</mark> |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F2G32D4DS-026 WT:B (D8CTP) | EOL | 64 Go | 2G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F2G32D4DS-026 WT:C (D8DNF) |  | 64 Go | 2G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F2G32D4DS-020 WT:F(D8GBN) |  | 64 Go | 2G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F3G32D8DV-026 WT:B (D8CPV) |  | 96G bits | 3G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A [17] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F3G32D8DV-023 WT:C (D8FMF) |  | 96G bits | 3G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F4G32D8DV-026 WT:B (D8CWL) | EOL | 128G bits | 4G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  |  |  |  | T/A [17] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F4G32D8DV-026 WT:C (D8DVL) |  | 128G bits | 4G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A [19] |  |  | T/A [25] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F4G32D8DV-020 WT:F(D8GJ) |  | 128G bits | 4G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F768M64D4ZU-026 WT:B (D8CCJ) |  | 48 Go | 768M×64 | LPDDR5/LPDDR5X | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F1G64D4ZX-023 WT:C (D8DRK) |  | 64 Go | 1024M×64 | LPDDR5/LPDDR5X | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F1536M64D8CL-026 WT:B (D8CCN) |  | 96G bits | 1536M×64 | LPDDR5/LPDDR5X | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT62F2G64D8ZA-023 WT:C (D8DQK) |  | 128G bits | 2048M×64 | LPDDR5/LPDDR5X | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 8 {#consumer--source-page-8}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Samsung | K4T1G164QE |  | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4B1G0846G |  | 1 Go de bits | 128M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Samsung | K4B1G1646I-&#42;C&#42;&#42; |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4B1G1646I-&#42;Y&#42;&#42; |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4B2G0846C |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4B2G0846F-&#42;Y&#42;&#42; |  | Bit 2G | 256M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Samsung | K4B2G1646C |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4B2G1646E |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Samsung | K4B2G1646Q |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  | T/A | T/A | T/A | T/A | T/A |
| Samsung | K4B2G1646F-&#42;Y&#42;&#42; |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A |  | T/A | T/A | T/A | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A |
| Samsung | K4B4G0846E-&#42;C&#42;&#42; |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |
| Samsung | K4B4G1646B-&#42;C&#42;&#42; |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Samsung | K4B4G1646Q-&#42;Y&#42;&#42; | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | √ | T/A | T/A |  |  |  | T/A | T/A | T/A | T/A | T/A |
| Samsung | K4B4G1646D-&#42;Y&#42;&#42; | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | √ | T/A | T/A |  |  |  | T/A | T/A | T/A | T/A | T/A |
| Samsung | K4B4G1646D-&#42;C&#42;&#42; | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Samsung | K4W4G1646Q-&#42;C&#42;&#42; |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Samsung | K4B4G1646E-&#42;Y&#42;&#42; |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A | T/A | T/A | T/A |
| Samsung | K4B4G1646E-&#42;C&#42;&#42; |  | Bit 4G | 256M×16 | DDR3 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  | T/A | T/A |  | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |
| Samsung | K4B8G1646D-&#42;Y&#42;&#42; | EOL | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A | √ | T/A | T/A | T/A |  | √ |  | T/A |  |  |  |  |
| Samsung | K4A4G165WE-BC&#42;&#42; | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A |  |  | T/A |  | T/A | T/A | T/A | T/A |  | T/A |  |  |  |  |  |
| Samsung | K4A4G165WF-BC&#42;&#42; | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  | T/A |  | √ | T/A | T/A |  |  |  |  |  |  |  |  |
| Samsung | K4A4G165WG-BC&#42;&#42; |  | Bit 4G | 256M×16 | DDR4 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | <mark>T/A</mark> |  |  |  |  |  |  |  |  |
| Samsung | K4A8G085WC-BC&#42;&#42; |  | 8G bits | 1024M×8 | DDR4 | 78balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4A8G165WB-BC&#42;&#42; | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  | T/A |  | T/A |  |  | T/A |  | T/A |  |  |  |  |  |
| Samsung | K4A8G165WC-BC&#42;&#42; | EOL | 8G bits | 512M×16 | DDR4 | 96balle | T/A | T/A |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | S/A [16] | S/A [16] | T/A |  | T/A |  |  |  |  |  |
| Samsung | K4A8G165WG-BC&#42;&#42; |  | 8G bits | 512M×16 | DDR4 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| Samsung | K4AAG165WA-BC&#42;&#42; | EOL | 16 Go | 1024Mx16 | DDR4 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  | T/A |  | T/A |  |  |  |  |  |
| Samsung | K4AAG165WB-MC&#42;&#42; | EOL | 16 Go | 1024Mx16 | DDR4 | 96balle |  |  |  |  | T/A |  |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4AAG165WB-BC&#42;&#42; | EOL | 16 Go | 1024Mx16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4AAG165WC-BC&#42;&#42; |  | 16 Go | 1024Mx16 | DDR4 | 96balle | T/A | T/A |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Samsung | K4ABG165WA-MC&#42;&#42; |  | 32 Go | 2048M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K3PE0E000A-XGC2 | EOL | 16Gb/2 canaux | 256M×32×2Ch | LPDDR2 | 220balles |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A [27] |  |  |  | N/A |
| Samsung | K3PE0E000M-XGC2 | EOL | 16Gb/2 canaux | 256M×32×2Ch | LPDDR2 | 216balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A [28] |  |  |  | N/A |
| Samsung | K4E8E304ED-EGCC | EOL | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |
| Samsung | K4E8E304EE-EGCE | EOL | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  | T/A |  |  |  |  |
| Samsung | K4E8E324EB-AGCF | EOL | 8G bits | 256M×32 | LPDDR3 | 168balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |
| Samsung | K4E8E324EB-EGCF | EOL | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A |  |  |  |
| Samsung | K4E8E324ED-EGCG | EOL | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A | T/A | T/A |  |  |  |  |  |
| Samsung | K3QF1F10DM-AGCE | EOL | 8Gb/2 canaux | 128M×32×2Ch | LPDDR3 | 253balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Samsung | K3QF1F10EM-BGCF | EOL | 8G bits | 128M×32×2Ch | LPDDR3 | 216balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Samsung | K4E6E304EE-EGCE | EOL | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  | T/A | T/A |  |  |  |
| Samsung | K4E6E304EB-EGCF | EOL | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |
| Samsung | K4E6E304EC-EG&#42;&#42; | EOL | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A |  |  |  |  |
| Samsung | K4E6E304ED-EG&#42;&#42; | EOL | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  | T/A |  |  | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |
| Samsung | K4EBE304EC-EG&#42;&#42; | EOL | 32 Go | 1024M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |
| Samsung | K3QF3F30BM-QGCF | EOL | 16 Go | 256M×32×2Ch | LPDDR3 | 216balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Samsung | K3QF3F30BM-BGCF | EOL | 16 Go | 256M×32×2Ch | LPDDR3 | 216balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Samsung | K4F4E3S4HF-MG&#42;&#42; |  | Bit 4G | 128M×32 | LPDDR4 | 200balles |  |  |  |  | T/A |  |  |  |  | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4F8E304HB-MG&#42;&#42; | EOL | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  | T/A |  | T/A | T/A | S/A [15] |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Samsung | K4F8E3S4HD-MG&#42;&#42; |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  | T/A | T/A | T/A [7] | T/A | T/A [7] | T/A [7] | S/A [15] |  |  | T/A |  | T/A |  |  | T/A |  |  |  |  |  |  |
| Samsung | K4F2E3S4HM-MG&#42;&#42; |  | 12G bits | 384M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  | T/A [7] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4F6E3S4HM-MG&#42;&#42; |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  | T/A |  | T/A | T/A | S/A [15] |  |  | T/A |  | T/A |  |  | T/A |  |  |  |  |  |  |
| Samsung | K4F6E3S4HM-SG&#42;&#42; |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4F6E3S4HB-MG&#42;&#42; |  | 16 Go | 512M×32 | LPDDR4 | 200balles | T/A | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  | T/A |  | T/A |  |  | T/A |  |  |  |  |  |  |
| Samsung | K4FHE3D4HM-MG&#42;&#42; | EOL | 24G bits | 768M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  | T/A [7] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4FBE3D4HM-MG&#42;&#42; |  | 32 Go | 1024M×32 | LPDDR4 | 200balles |  |  |  |  |  | N/A | N/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4FBE3D4HB-MG&#42;&#42; |  | 32 Go | 1024M×32 | LPDDR4 | 200balles | T/A | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Samsung | K4U8E3S4AD-MG&#42;&#42; |  | 8G bits | 256M×32 | LPDDR4X | 200balles | T/A |  |  | T/A |  | T/A [7] | T/A | T/A [7] | T/A [7] | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4U6E3S4AM-MG&#42;&#42; |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4U6E3S4AA-MG&#42;&#42; | EOL | 16 Go | 512M×32 | LPDDR4X | 200balles | T/A |  |  |  |  | T/A | S/A | T/A | T/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4U6E3S4AB-MG&#42;&#42; |  | 16 Go | 512M×32 | LPDDR4X | 200balles | T/A |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4UHE3S4AA-MG&#42;&#42; |  | 24G bits | 768M×32 | LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| Samsung | K4UHE3D4AB-MG&#42;&#42; | EOL | 24G bits | 768M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A | S/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4UBE3S4AM-MG&#42;&#42; |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4UBE3D4AA-MG&#42;&#42; | EOL | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  |  | T/A | T/A [7] | S/A | T/A [7] | T/A [7] | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4UBE3D4AB-MG&#42;&#42; |  | 32 Go | 1024M×32 | LPDDR4X | 200balles | T/A |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4UJE3D4AA-MG&#42;&#42; |  | 48 Go | 1536M×32 | LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4UCE3Q4AA-MG&#42;&#42; | EOL | 64 Go | 2048M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A | S/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4UCE3Q4AB-MGCL |  | 64 Go | 2048M×32 | LPDDR4X | 200balles |  |  |  | S/A [14] |  | S/A | S/A [14] | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4UKE3Q4AA-MG&#42;&#42; |  | 96G bits | 3072M×32 | LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K3RG2G20CM-MGCJ | EOL | 32 Go | 512M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A [4] |  |  |  |  | T/A [4] |  |  |  |  |  |  |
| Samsung | K3LKBKB0BM-MG&#42;&#42; |  | 32 Go | 1024M×32 | LPDDR5 | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K3LKCKC0BM-MG&#42;&#42; |  | 64 Go | 2048M×32 | LPDDR5 | 315balle |  |  |  | S/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K3KL8L80QM-MG&#42;&#42; |  | 32 Go | 1024M×32 | LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K3KL9L90QM-MG&#42;&#42; |  | 64 Go | 2048M×32 | LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | <mark>K3KL8L80EM-MG&#42;&#42;</mark> |  | <mark>64 Go</mark> | <mark>2048M×32</mark> | <mark>LPDDR5X</mark> | <mark>315balle</mark> |  |  |  | <mark>T/A</mark> |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K3KL3L30CM-BG&#42;&#42; |  | 64 Go | 1024M×64 | LPDDR5 | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K3LK7K70BM-BG&#42;&#42; |  | 64 Go | 1024M×64 | LPDDR5 | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K3LK4K40CM-BG&#42;&#42; |  | 96G bits | 1536M×64 | LPDDR5 | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K3LK6K60BM-BG&#42;&#42; |  | 128G bits | 2048M×64 | LPDDR5 | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 9 {#consumer--source-page-9}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hynix | H5PS1G63CFP | EOL | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H5PS1G63EFR | EOL | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H5TQ1G83DFR | EOL | 1 Go de bits | 128M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Hynix | H5TQ1G83TFR | EOL | 1 Go de bits | 128M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H5TQ2G83CFR | EOL | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | √ |  | √ | √ | √ |
| Hynix | H5TQ2G83BFR | EOL | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | √ |  | T/A | T/A | √ |
| Hynix | H5TQ2G83EFR | EOL | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Hynix | H5TQ2G83FFR | EOL | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  |
| Hynix | H5TQ2G83GFR | EOL | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Hynix | H5TQ2G63BFR | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H5TQ2G63FFR | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  |
| Hynix | H5TQ2G63GFR | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  | T/A | T/A | T/A | T/A | T/A |
| Hynix | H5TC2G63GFR | EOL | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  | T/A |  | T/A |  | T/A |  |  |  |
| Hynix | H5TQ2G63DFR | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Hynix | H5TQ4G83AFR | EOL | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A [1] |
| Hynix | H5TC4G83AFR | EOL | Bit 4G | 512M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A [1] |
| Hynix | H5TQ4G83MFR | EOL | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A [1] |
| Hynix | H5TC4G83BFR | EOL | Bit 4G | 512M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  |
| Hynix | H5TQ4G63MFR | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Hynix | H5TQ4G63AFR | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A | T/A | T/A | T/A |
| Hynix | H5TC4G63AFR | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Hynix | H5TC4G63CFR | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  | T/A | T/A |  |  | T/A |
| Hynix | H5TC4G63EFR |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A |  |  | T/A |
| Hynix | H5TQ4G63EFR |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |
| Hynix | H5TQ4G63CFR | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A | T/A | T/A | T/A |
| Hynix | H5TC8G63AMR | EOL | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Hynix | H5TC8G63CMR | EOL | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Hynix | H5AN4G6NAFR | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  |  | T/A |  | T/A |  |  |  |  |  |
| Hynix | H5AN4G6NBJR |  | Bit 4G | 256M×16 | DDR4 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  | T/A |  |  |  | T/A | T/A |  | T/A |  | T/A | T/A |  | T/A |  | T/A |  |  |  |  |  |
| Hynix | H5AN8G6NAFR | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  | T/A |  |  |  |  |  |
| Hynix | H5AN8G6NCJR | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | T/A | T/A |  | T/A |  |  |  |  |  |
| Hynix | H5AN8G6NDJR |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |
| Hynix | H5AG36EXNJX017N |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H5ANAG6NAMR | EOL | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | T/A | T/A |  | T/A |  |  |  |  |  |
| Hynix | H5ANAG6NCMR | EOL | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H5ANAG6NCJR |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  | T/A |  | T/A |  |  |  |  |  |  |  |  |  |  |
| Hynix | H5AG36EXNDX017N |  | 8G bits | 512M×16 | DDR4 | 96balle | T/A | T/A |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| Hynix | H5AG46DXNDX117N |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| Hynix | H9TCNNN8JDMMPR |  | 8Gb/2CS | 256M×32 | LPDDR2 | 134balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Hynix | H8TJR00X0MLR |  | 8Gb/2CS | 256M×32 | LPDDR2 | 168balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Hynix | H9TKNNN8KDMPQR |  | 8Gb/2 canaux | 128M×32×2Ch | LPDDR2 | 216balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A [2] |  |  |
| Hynix | H9TKNNNBPDMRAR |  | 16Gb/2 canaux | 256M×32×2Ch | LPDDR2 | 220balles |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | N/A |
| Hynix | H9CCNNN8JTALAR | EOL | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Hynix | H9CCNNN8GTMLAR | EOL | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A |  |  |  |  |
| Hynix | H9CCNNN8JTMLAR | EOL | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Hynix | H9CCNNNBJTALAR | EOL | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A |  | T/A |  |  |  |  |  |  |
| Hynix | H9CCNNNBLTALAR | EOL | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  | T/A |  |  |  |  |
| Hynix | H9CCNNNBJTMLAR | EOL | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A | N/A |  |  |  | N/A |  | T/A | N/A | N/A | N/A | N/A |
| Hynix | H9CKNNNBPTMRLR | EOL | 16 Go | 512M×32 | LPDDR3 | 216balle |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Hynix | H9CKNNNDATMUPR |  | 24G bits | 786M×32 | LPDDR3 | 256balle |  |  |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H9CKNNNCPTMRPR | EOL | 32 Go | 1024M×32 | LPDDR3 | 256balle |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Hynix | H9HCNNN8KUMLHR | EOL | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| Hynix | H9HCNNNBPUMLHR | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| Hynix | H9HCNNNBKUMLHR | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  | N/A | N/A |  | N/A | N/A | S/A [15] |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| Hynix | H9HCNNNBKUMLXR | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  | T/A | N/A | N/A | T/A | N/A | S/A | N/A |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| Hynix | H9HCNNNCPUMLXR |  | 32 Go | 1024M×32 | LPDDR4 | 200balles | T/A | T/A |  | T/A |  |  | T/A |  |  | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H9HCNNNBKMMLHR | EOL | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  | N/A | N/A |  | N/A | S/A | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H9HCNNNBKMMLXR |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H9HCNNNCPMMLXR |  | 32G bits/2cs | 1024M×32 | LPDDR4X | 200balles | T/A |  |  | T/A |  |  | T/A | S/A [7] | S/A [7] | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H54GE6CYRBX262N |  | 48 Go | 1536M×32 | LPDDR4X | 200balles |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| Hynix | H9HKNNNECMMUJR |  | 48 Go | 1536M×32 | LPDDR4X | 200balles |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| Hynix | H9HCNNNFAMMLXR |  | 64 Go | 2048M×32 | LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H54G38AYRBX259N |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | N/A | N/A | T/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| Hynix | H54G38AYRBX259 |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | N/A | N/A | T/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| Hynix | H54G46CYRBX267N |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A | S/A | S/A |  |  |  | S/A |  | S/A |  |  | S/A |  |  |  |  |  |  |
| Hynix | H54G56CYRBX247N |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| Hynix | H54G38AYRBX247 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| Hynix | H9HKNNNDBUMUBR | EOL | 24G bits | 384M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| Hynix | H9HKNNNCUUMUBR | EOL | 32 Go | 512M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| Hynix | H9HKNNNCTUMUBR | EOL | 32 Go | 512M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| Hynix | H9JCNNNBK3MLYR |  | 16 Go | 512M×32 | LPDDR5 | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H9JCNNNCP3MLYR |  | 32 Go | 1024M×32 | LPDDR5 | 315balle |  |  |  | S/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H9JCNNNFA5MLYR |  | 64 Go | 2048M×32 | LPDDR5 | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H58G56CK8BX146N |  | 32 Go | 1024M×32 | LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hynix | H58G66CK8BX147N |  | 64 Go | 2048M×32 | LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 10 {#consumer--source-page-10}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nanya | NT5TU32M16CG-3C |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5TU32M16FG |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5TU64M16HG |  | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5CB64M16GP |  | 1 Go de bits | 64M×16 | DDR3 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  |
| Nanya | NT5CC64M16GP |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5CB128M8DN |  | 1 Go de bits | 128M×8 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5CC128M8DN |  | 1 Go de bits | 128M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Nanya | NT5CB128M8FN |  | 1 Go de bits | 128M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Nanya | NT5CC128M8GN |  | 1 Go de bits | 128M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |
| Nanya | NT5CB256M8GN |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Nanya | NT5CB256M8BN |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Nanya | NT5CB256M8FN |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Nanya | NT5CB256M8IN |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |
| Nanya | NT5CC256M8IN |  | Bit 2G | 256M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  | T/A |
| Nanya | NT5CB128M16BP |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Nanya | NT5CB128M16HP |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Nanya | NT5CC128M16BP |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5CB128M16FP |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Nanya | NT5CC128M16IP | EOL | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A |
| Nanya | NT5CB128M16IP | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A | T/A |  |  |  | T/A | T/A | T/A | T/A | T/A |
| Nanya | NT5CB128M16JR |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5CC128M16JR |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  | T/A |  |  |  |  |  |  | T/A | T/A | T/A |  | T/A | T/A | T/A | T/A |  | T/A | T/A | T/A |  |  |  |
| Nanya | NT5CB512M8DN |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |
| Nanya | NT5CB512M8BN |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A [1] |
| Nanya | NT5CC512M8CN |  | Bit 4G | 512M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A [1] |
| Nanya | NT5CC512M8DN |  | Bit 4G | 512M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  | T/A |
| Nanya | NT5CC512M8EN |  | Bit 4G | 512M×8 | DDR3L | 78balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  | T/A |  |  |  |
| Nanya | NT5CB256M16BP |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Nanya | NT5CB256M16CP | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Nanya | NT5CB256M16DP | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Nanya | NT5CB256M16EP |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  |  | T/A |  |  |  |
| Nanya | NT5CC256M16CP | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Nanya | NT5CC256M16DP | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A | T/A | T/A | T/A |
| Nanya | NT5CC256M16EP |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A | T/A |  | T/A |
| Nanya | NT5CC256M16ER |  | Bit 4G | 256M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A |  |  |  |
| Nanya | NT5CB256M16ER |  | Bit 4G | 256M×16 | DDR3 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  | T/A | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5AD256M16B2 | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  |  | T/A |  | T/A |  |  |  |  |  |
| Nanya | NT5AD256M16D4 | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A |  | T/A | T/A | T/A | T/A |  | T/A |  |  |  |  |  |
| Nanya | NT5AD256M16E4 |  | Bit 4G | 256M×16 | DDR4 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | <mark>T/A</mark> |  |  |  |  |  |  |  |  |
| Nanya | NT5AD512M16A4 | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  |  |  |  |  |
| Nanya | NT5AD512M16C4 |  | 8G bits | 512M×16 | DDR4 | 96balle | N/A | N/A |  |  | N/A | N/A [30] |  | N/A [30] | N/A [30] | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| Nanya | NT5AD512M16G4 | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| Nanya | <mark>NT5AD512M16H4</mark> |  | <mark>8G bits</mark> | <mark>512M×16</mark> | <mark>DDR4</mark> | <mark>96balle</mark> |  |  |  |  |  | <mark>T/A</mark> |  | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT6TL128M32AQ |  | Bit 4G | 128M×32 | LPDDR2 | 168balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Nanya | NT6TL256F32AI |  | 8G bits | 256M×32 | LPDDR2 | 134balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Nanya | NT6TL256T32AI |  | 8G bits | 256M×32 | LPDDR2 | 134balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Nanya | NT6TL256T32AQ |  | 8G bits | 256M×32 | LPDDR2 | 168balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| Nanya | NT6CL128M32BM |  | Bit 4G | 128M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Nanya | NT6CL128M32CM |  | Bit 4G | 128M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A | T/A | T/A |  |  |  |  |  |
| Nanya | NT6CL128M32DM |  | Bit 4G | 128M×32 | LPDDR3 | 178balle | T/A | T/A |  |  |  |  |  |  |  | T/A |  |  | T/A |  |  |  | T/A | T/A | T/A |  |  |  |  |  |
| Nanya | NT6CL256T32CM |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |  |
| Nanya | NT6CL256T32BM |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A |  |  |  |
| Nanya | NT6CL256M32AM |  | 8G bits | 256M×32 | LPDDR3 | 178balle | T/A | T/A |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |
| Nanya | NT6CL512T32AM |  | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  | T/A |  | T/A [5] | T/A | T/A [5] | T/A | T/A |  | T/A |  | T/A [5] | T/A |  |  |  |
| Nanya | NT6CL1024F32AP |  | 32 Go | 1024M×32 | LPDDR3 | 178balle | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT6CL256T32AQ |  | 8G bits | 256M×32 | LPDDR3 | 168balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |
| Nanya | NT6AN256T32AV |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| Nanya | NT6AN512T32AV |  | 16 Go | 512M×32 | LPDDR4 | 200balles | T/A | T/A |  |  | N/A | N/A |  | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| Nanya | NT6AN1024F32AV |  | 32 Go | 1024M×32 | LPDDR4 | 200balles |  |  |  |  |  |  | N/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT6AP256T32AV |  | 8G bits | 256M×32 | LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT6AP256T32BV |  | 8G bits | 256M×32 | LPDDR4X | 200balles | T/A |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT6AP512T32BV |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT6AP512T32AV |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  |  | T/A |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT6AP512T32BL |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  | N/A | N/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT6AP1024F32BV |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 11 {#consumer--source-page-11}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229 /PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CXMT | CXDQ2BFAMCG | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A [6] |  | T/A [6] |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDQ2BFAM-CE-B |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| CXMT | CXDQ3BFAMCG | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A [6] |  | T/A [6] |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDQ3BFAM-CQ-A | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  | S/A [22] | N/A |  | N/A | S/A [22] | N/A |  | N/A |  | N/A | S/A [22] | N/A | N/A |  | N/A |  |  |  |  |  |
| CXMT | CXDQ3BFAM-CJ-A | EOL | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  | N/A | S/A [22] |  | S/A [22] | S/A [22] | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| CXMT | CXDQ4BFAM-CJ-M |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | S/A [16] |  | S/A [16] | S/A [16] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB3ABAM-MK |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A [7][12] |  | T/A [7][12] | T/A [7][12] | S/A [15] |  |  | T/A |  | T/A |  |  | T/A |  |  |  |  |  |  |
| CXMT | CXDB3ABAM-MK-A |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> | T/A | T/A | T/A [26] | T/A | T/A | S/A [11][15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB3CBAM-MA-A |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB4ABAM-MK |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | T/A [7][12] | T/A [26] | T/A [7][12] | T/A [7][12] | S/A [15] |  |  | T/A |  | T/A |  |  | T/A |  |  |  |  |  |  |
| CXMT | CXDB4CBAM-MK-A |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> | T/A | T/A | T/A [17][26] | T/A | T/A |  |  |  | T/A |  | T/A |  |  | T/A |  |  |  |  |  |  |
| CXMT | CXDB4CBAM-ML-A |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A [17] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB4CCAM-MJ |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | <mark>CXDB4CBAM-MA-B</mark> |  | <mark>16 Go</mark> | <mark>512M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200balles</mark> |  |  |  | <mark>T/A</mark> |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDBBCCBM-MK-B |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> | T/A | T/A | T/A [26] | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB5CCAM-MK |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | T/A [12] | T/A | T/A [12] | T/A [12] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB5CCAM-ML |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB5CCBM-M&#42;-A |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles | T/A |  |  | T/A | T/A | S/A | T/A [17] | S/A | S/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB5CBAM-MA-B |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles | T/A |  |  | T/A | T/A | T/A | T/A | T/A | T/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| CXMT | CXDBCCCDM-MA-M |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB6CCDM-MA-M |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A [31] |  | T/A | T/A [17] | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB6CCBM-MA-A |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDBDCCCM-MA-M |  | 96G bits | 3G×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A [25] |  |  | T/A [25] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDB7CCDM-MA-M |  | 128G bits | 4G×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDCCDCBM-MT-M |  | 48 Go | 1536M×32 | <mark>LPDDR5</mark> | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| CXMT | CXDCDJEDM-MT-M |  | 96G bits | 1536M×64 | LPDDR5 | 496balle |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDP1BFLM-CB |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| GigaDevice/XCMémoire | GDP1BFLM-CA |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDP1BFLA-C&#42; |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  | T/A |  | N/A | T/A |  | T/A | T/A |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDP2BFLM-C&#42; |  | Bit 4G | 256M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  | T/A | T/A |  | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A |  |  |  | T/A |  |  |  |  |
| GigaDevice/XCMémoire | GDP2BFLM-WA |  | Bit 4G | 256M×16 | DDR3L | 96balle | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDP3BELM-CB |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  | T/A |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| GigaDevice/XCMémoire | GDQ2BFAA-CE |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | N/A |  |  |  | T/A | T/A |  |  |  |  | T/A | T/A | N/A |  | N/A |  |  |  |  |  |
| GigaDevice/XCMémoire | GDQ2BFAA-CQ |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | N/A | S/A [20] |  | S/A [20] | S/A [20] | S/A [20] |  | N/A |  | N/A | S/A [20] | S/A [20] | N/A |  | N/A |  |  |  |  |  |
| GigaDevice/XCMémoire | GDQ2BFAA-CJ |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| GigaDevice/XCMémoire | GDQ2BFAC-CJ |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDQ3BFAM-CJ |  | 8G bits | 512M×16 | DDR4 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | <mark>T/A</mark> |  |  |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDB4CBQM-MK |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  | T/A | T/A |  | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDB4CBQN-M&#42; |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDB4CBQM-ML |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDB5CCQN-ML |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| GigaDevice/XCMémoire | GDB5CBQN-ML |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| JHICC | CA4S4G16V-F9&#42;&#42;C |  | Bit 4G | 256M×16 | DDR4 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  | T/A [8] |  | T/A [8] | T/A [8] | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| JHICC | CA4S8G16V-F9&#42;&#42;C |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| ESMT | M14D1G1664A-1.8BG2S |  | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ESMT | M15T1G1664A-DEBG2C |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | N/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ESMT | M15T1G1664A-DEBG2CS |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |
| ESMT | M15T1G1664A-EFBG2S |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ESMT | M15T1G1664A-DEBG2S |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  | T/A |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ESMT | M15T2G16128A-DEBG2L | EOL | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | N/A | N/A |  |  |  |  | T/A |  |  |  |
| ESMT | M15T2G16128A-DEBG2LS | EOL | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  | T/A | T/A | T/A |  | T/A | T/A | T/A |  |  |  |
| ESMT | M15T2G16128A–DEBG2R |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| ESMT | M15T2G16128A-DEBG2D |  | Bit 2G | 128M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ESMT | M15T4G16256A-DEBG2L | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |
| ESMT | M15F4G16256A-DEBG2L | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  |  |  |  | N/A |  |  |  |
| ESMT | M15T4G16256A–DEBG2R | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| ESMT | M15T4G16256A–DEBG2G | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| ESMT | M15T4G16256A–DEBG2S |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ESMT | M15T4G16256A-DEBG2P |  | Bit 4G | 256M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  |  |  |  |  |  |  | T/A |  |  |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |
| ESMT | M16U4G16256A-KJBG |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| ESMT | M16U4G16256A-QLBG |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| ESMT | M16U4G16256A-QLBG2Z |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| ESMT | M16U8G16512A-NLBG2W |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ESMT | M16U8G16512A-NLBG2C |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| ESMT | M56Z8G32256A-SMBIG |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  | S/A [15] |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| ESMT | M56Z8G32256A-SMBYIG |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  | N/A | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ESMT | M56Z16G32512A-TNBYG2D |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| UniIC | SCB15H1G160CF-13K |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| UniIC | SCB15H1G160AF-13K |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| UniIC | SCB13H1G160EF-11M |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| UniIC | SCN13H2G160AF-13K |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |
| UniIC | SCB13H2G160AF-11M |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  | T/A |  |  |  |
| UniIC | SCB15H2G160AF-13K | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| UniIC | SCB13H2G160AF-13K |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  | N/A |  | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| UniIC | SCB13H2G160EF-09N |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  | <mark>T/A</mark> |  | T/A |  |  |  |  | T/A | T/A |  |  |  | T/A | T/A | T/A |  | T/A | T/A |  |  |  |  |
| UniIC | SCB13H4G160AF-11M |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A | T/A |  |  |  |
| UniIC | SCB13H4G160BF-11M |  | Bit 4G | 256M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| UniIC | HXB15H4G800AF-13K |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  | T/A |  |  |  |
| UniIC | HXB13H4G160AF-13KT |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A |  |
| UniIC | HXI15H4G160AF-13K |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| UniIC | SCB13H8G162BF-11M |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A | T/A | T/A |  | T/A |  | T/A |  |  |  |  |
| UniIC | SCB12Q4G160AF-07Q |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | N/A | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| UniIC | SCB12Q4G160BF-07Q |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| UniIC | SCB12Q4G160BF-06S |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | T/A | T/A |  | T/A | T/A |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| UniIC | SCB12Q8G160BF-06S |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| UniIC | SCE11N4G320AF-06YA3 |  | Bit 4G | 128M×32 | LPDDR4 | 200balles |  |  |  |  |  | N/A |  | N/A | N/A |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| UniIC | SCE11N8G322AF-062YA2 |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| UniIC | SCE11R8G322AF-062YA2 |  | 8G bits | 256M×32 | LPDDR4X | 200balles |  |  |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 12 {#consumer--source-page-12}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SCSemicon | HXB18T1G160AF-25D |  | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCSemicon | HXB18T2G160AF-25D |  | Bit 2G | 128M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCSemicon | HXB15H2G800BF-15H |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | N/A | T/A |
| SCSemicon | HXB15H2G160CF-13K |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |
| SCSemicon | HXB15H4G800BF-15H |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | N/A | T/A [1] |
| SCSemicon | HXB15H4G160BF-15H |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A [29] |
| Winbond | W9751G6KB-25 |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W9751G6NB-25 |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W971GG6SB-18 |  | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W631GG6KB-12 |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  | T/A |  |  |  |
| Winbond | W631GG6MB-12 | EOL | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W631GU6NB-12 |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A [10] |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W631GU6RB-11 |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W632GG6KB-15 |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| Winbond | W632GG6NB-12 |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Winbond | W632GU6NB-09 |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W632GU6QB-09 |  | Bit 2G | 128M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W632GU6RB-&#42;&#42; |  | Bit 2G | 128M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  | <mark>T/A</mark> |  |
| Winbond | W634GU6QB-11 |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A [13] |  |  |  |  | T/A [13] |  |  |  |  |  |  |
| Winbond | W634GU6QB-09 |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| Winbond | W634GU6RB-&#42;&#42; |  | Bit 4G | 256M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> | T/A |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |
| Winbond | W638GU6QB-11I |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Winbond | W638GU6QB-09 |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  | T/A |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W664GG6RB-06 |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |
| Winbond | W66BL6NBUAFI |  | Bit 2G | 128M×16 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Winbond | W66DP2RQQA&#42;J |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| EtronTech | EM68B16CWPA-25H |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM68B16CWQK-18H |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM68B16CWQH-18H |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6GC16EWKG-12H |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |  | T/A |  |  |  |
| EtronTech | EM6HC16EWBJ-10H |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6GC16EWKE-12H | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6GC16EWXD-12H | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6GD16EWKG-12H | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A | T/A |  |  |  |  | T/A |  |  |  |
| EtronTech | EM6GD16EWXF-12H | EOL | EOL | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A | T/A |  |  |  |  | T/A |  |  |  |
| EtronTech | EM6GD16EWBH-12H |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  |  | T/A |  |  |
| EtronTech | EM6HC16EWBH-09H |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  | N/A | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| EtronTech | EM6GE16EW5B-15H |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| EtronTech | EM6GE08EW8C-12H |  | Bit 4G | 512M×8 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  |
| EtronTech | EM6GE16EWXC-12H |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| EtronTech | EM6HE16EWXD-12H | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A | T/A |  | T/A |  | T/A |  |  |  |
| EtronTech | EM6GE16EWXD-10H | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |
| EtronTech | EM6GE16EW5F-12H | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |
| EtronTech | EM6HE16EW5F-12H | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |
| EtronTech | EM6HE16EWAKG-10H |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  | <mark>T/A</mark> |  |  | T/A |  | T/A | T/A | T/A |  | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |
| EtronTech | EM6HE16EWAKG-09H |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6GE16EWAKG-10H |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  | <mark>T/A</mark> |  |  | T/A |  | T/A | T/A | T/A |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| EtronTech | EM6HF16EBXB-10SH |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6HF16EBXB-10ESH |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |
| EtronTech | EM6HF16EBXB-09SH |  | 8G bits | 512M×16 | DDR3L | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  | T/A [21] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6OE16NWAKA-08H |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6OE16NWBB-62H |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6OE16NWBB-07H |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | T/A |  |  |  | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6OF16NWBD-62H |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| EtronTech | EM6OF16NWBE-62H |  | 8G bits | 512M×16 | DDR4 | 96balle | <mark>T/A</mark> | <mark>T/A</mark> |  |  | T/A | T/A |  | T/A | T/A |  |  |  |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6OG16NWBB-62H |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| EtronTech | EM6PH32MVAJA-46SH |  | 32 Go | 1024M×32 | LPDDR4 | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Zentel | A3R12E40DBF-AH |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Zentel | A3T1GF40CBF-HP |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Zentel | A3T1GF40CBF-GM |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Zentel | A3T2GF40BBF-GM |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  | T/A |  |  |
| Zentel | A3T2GF40CBF-HP |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Zentel | A3T4GF40BBF-HP |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Zentel | A3T4GF40ABF-GM |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |
| Zentel | A3T8GF33BBF-GM&#42;&#42; |  | 8G bits | 1G×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A |  |  |  |  |  |  |  |  |
| Zentel | A3T8GF33BBF-HP&#42;&#42; |  | 8G bits | 1G×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A |  |  |  |  |  |  |  |  |
| Zentel | A3F4GH40CBF-WD |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Zentel | A3F8GH40BBF-KD |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Zentel | A3F4GH40ABF-WD |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |
| Zentel | A3F8GH40BBF-MC |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| Zentel | A8XAGH50BBA-PM |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Zentel | A8XAGH50ABA-PM |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  |  | T/A [26] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Zentel | A8XBGH52ABA-PM |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  |  | T/A [26] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Zentel | A8XBGH52BBA-PM |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Zentel | A8XBGH50BBA-CM |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 13 {#consumer--source-page-13}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| πPM | PME810816CBR-G8DN |  | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| πPM | PMF510816ABR-G8DN |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| πPM | PMF410816EBR-MBDN |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| πPM | PMF511816ABR-G8DN |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| πPM | PMF511816DBR-KADN |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| πPM | PMF411816HBR-NCDN |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| πPM | PMF412816HBR-KADN |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| πPM | PMF512816BBR-KADN |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| πPM | PMF512816DBR-KADN |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| πPM | PMF512816HBR-KADN |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A [9] |  |  |  |  |
| πPM | PMF512816HBR-NCDN |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| πPM | PMF412816FBR-KADN |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| τ Mémoire | TMF41G6EBR-MBDN |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  | T/A |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| τ Mémoire | TMF42G6HBR-MBDN |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| τ Mémoire | TMF42G6HBR-NCDN |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| τ Mémoire | TMF54G6HBR-KADN |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A [9] |  |  |  |  |
| τ Mémoire | TMF54G6HBR-NCDN |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| τ Mémoire | TDG64G6DB-KCNN |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| τ Mémoire | TDG68G6CB-KCNN |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ISSI | IS43TR16640B-125KBL |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ISSI | IS43TR16128C-125KBL |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A | T/A | T/A |  | T/A |  | T/A |  |  |  |
| ISSI | IS43TR16512BL-125KBLI |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  | T/A |  |  |  |  |
| Essencore | I5TQ4G63EFR |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |
| Essencore | EL38NMAAA1-PBER |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Essencore | EL4BPMBBB1-S4ER |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| SPECTEK | PE918-15E (PRN256M8V79DG8GQF-15E) |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| SPECTEK | PE936-15E (PRN256M8V89CG8GQF-15E) |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  | T/A | T/A | N/A |
| SPECTEK | PEB08-15E (PRN512M8V80AG8RHF-15E) |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  | T/A | T/A [1] |
| SPECTEK | PEB15-15E (PRN256M16V80AG8GPF-15E) |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A |
| SPECTEK | PEB16-15E (PRM256M16V80AG8GPF-15E) |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  | T/A | T/A |
| SPECTEK | PE017 (SUU256M16V90BG8LY-125TP) |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |
| SPECTEK | PE039 (SUU256M16V90BG8LY-125TP) |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  | T/A |  |  |  |
| SPECTEK | PE029 (PRN256M16V00HG8GNF-125) |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| SPECTEK | Z9QHG (SM128MX32U80MD1LGU-25FT) |  | Bit 4G | 128M×32 | LPDDR2 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |
| SPECTEK | PB047 (SS256M32V01MD1LPF-107BT) |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A |  |  |  |  |  |  |  |  |
| SPECTEK | PB008 (SM512M322E0FD4LHL) |  | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| SPECTEK | PS006 (SU256M32Z01MD1BNP) |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| SPECTEK | PS007 (SU512M32Z01MD2BNP) |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| SPECTEK | (PS086) SU256M64Z00MD4DKN) |  | 16 Go | 256M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| SPECTEK | PS004 (SM512M64Z91MD4BNK) |  | 32 Go | 512M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| SPECTEK | PS035 (SU512M64Z01MD4BNK) |  | 32 Go | 512M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| SPECTEK | PS013 (SM512M64Z01MD4BNK) |  | 32 Go | 512M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| SPECTEK | PU031 (SM768M64Y4BMD4FZU-UT) |  | 48 Go | 768M×64 | LPDDR5/LPDDR5X | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SPECTEK | PU055 (SM1G64Y42MD4FZV-UT) |  | 64 Go | 1G×64 | LPDDR5/LPDDR5X | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SPECTEK | PU032 (SM1536M64Y4BMD8FCL-UT) |  | 96G bits | 1536M×64 | LPDDR5/LPDDR5X | 496balle |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SPECTEK | PU054 (SM2G64Y42MD8FCL-UT ) |  | 128G bits | 2G×64 | LPDDR5/LPDDR5X | 496balle |  |  |  |  |  |  | T/A [18] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 14 {#consumer--source-page-14}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK290x RK2918 | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| élixir | N2CB2G16JR-FL |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| élixir | N2CB4G16ER-FL |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| élixir | N2AD4G16E4-JR |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | S/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| élixir | N2AD8G16C4-JR |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| MIRA | P3R1GE4CFF-G8E |  | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | √ |  |  |
| MIRA | P3R1GE3FGF-G8E |  | 1 Go de bits | 128M×8 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | √ |  |  |
| MIRA | P2P2GF4ALF-GGN |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  | T/A |  |  |  |
| MIRA | P2P2GF4ALF-GJS |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |
| MIRA | P3P4GF3BLF-GGN |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  | N/A | N/A |
| MIRA | P3P4GF4BLF-GGN |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| MIRA | P3P4GF4BLF-GJS |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| MIRA | P3P4GF4DMF-GJS |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |
| MIRA | P5M4GK4CMF-GMX |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  |  |  |  |  |
| Kingston | D1216ECMDXGJD |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| Kingston | D5128EETBPGGBU |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  | T/A | T/A [29] |
| Kingston | D2516EC4BXGGB | EOL | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A [3] |  |  |  |  |  |  |  |  | T/A [3] | T/A [3] |  | T/A [3] | T/A [3][29] |
| Kingston | D2516ECMDXGJD |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A | T/A |  | T/A | T/A | T/A | T/A |  | T/A | T/A | T/A |  |  |  |
| Kingston | D2516JC4BXGJD |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Kingston | B5116ECMDXGJD |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  | T/A |  |  |  |  |
| Kingston | D2516ACPCXGRK | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| Kingston | D2516AN9EXGXN |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | S/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| Kingston | D5116AH8CXGUM |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  | T/A |  | T/A |  |  |  |  |  |  |  |  |  |  |
| Kingston | D5116AN9CXGXN |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| Kingston | D2532LA3WLGJA |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  | T/A |  |  |  |
| Kingston | D2532LA6MLGJA |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  | T/A |  |  |  |  |  |
| Kingston | D0811LN2ALGJA |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Kingston | KB23AADL3E08G |  | 8G bits | 512M×16 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Kingston | C1612LN2ALGJA |  | 8G bits | 512M×16 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Kingston | D2516PC1CDGPLR | EOL | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Kingston | B1621PC6FDGUKR | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  | T/A [7] | N/A | T/A [7] | T/A [7] | S/A [15] |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| Kingston | Q5116PH1MDGPAR | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Kingston | B5116PH3MDGPAR | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  | S/A [15] |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Kingston | B1621XH5ADGTKR | EOL | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  |  |  | S/A [7] | T/A [7] | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Kingston | B1621XH6BDGTAR | EOL | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Kingston | B1621XH7CDGUAR |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  |  | T/A [26] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Kingston | B2421XC4FDGTKR | EOL | 24G bits | 768M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| Kingston | B3221XC5GDGTKR | EOL | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A [7] |  | T/A [7] | T/A [7] | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| Kingston | Q3222XH6BDGUAR | EOL | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  |  | T/A [26] | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 15 {#consumer--source-page-15}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK290x RK2918 | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FORESEE | F60C1A0002-M6 |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  | <mark>T/A</mark> |  |  |  |  |  |  | T/A | T/A |  |  |  | T/A | T/A | T/A |  | T/A | T/A | T/A |  | <mark>T/A</mark> |  |
| FORESEE | F60C1A0004-M7 |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A | T/A |  | T/A |  | T/A | T/A |  | T/A |  | T/A | T/A |  |  |  |
| FORESEE | F62C1A0004-M5 |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FD4V10004-22 |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| FORESEE | FD45116ZSA062C |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| FORESEE | MD4C10004-N93R |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| FORESEE | MD4C1001G-N43R |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| FORESEE | MD4C1002G-W43R |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  | T/A | T/A |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| FORESEE | NCLD3B1128M32 |  | Bit 4G | 128M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| FORESEE | NCLD3B2256M32 |  | 8G bits/2cs | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  | T/A |  |  |  |  |
| FORESEE | NCLD4C1MA256M32 | EOL | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| FORESEE | NCLDXC1MG256M32 |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| FORESEE | FL4C2001G-D9 |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC2002G-N2 |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A [11] |  | T/A [11] | T/A [11] | S/A [11][15] |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| FORESEE | FLXC2002G-26 |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A [11] |  | T/A [11] | T/A [11] | S/A [11][15] |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC2002G-C4 |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | NCLD4C2MA512M32 | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| FORESEE | NCLDXC1MC512M32 | EOL | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | T/A [11] |  |  |  |  | T/A [11] |  |  |  |  |  |  |
| FORESEE | NCLDXC1MJ512M32 |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| FORESEE | FLXC1002G-N1 |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | T/A [11] |  |  |  |  | T/A [11] |  |  |  |  |  |  |
| FORESEE | FLXC2002G-W6 |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC2003G-49 |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC4003G-W7 |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | N/A | T/A [26] | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC4004G-26 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC2004G-N1 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXW2004G-P1 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC4004G-W6 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | N/A | T/A [26] | N/A | N/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC4004G-61 |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC2004G-30 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>S/A [26]</mark> |  |  | S/A [26] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC4006G-20 |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | N/A | T/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC4006G-63 |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXCE006G-61 |  | 48 Go | 1536M×32 | LPDDR4X | 200balles |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  |  | N/A |  |  |  |  |  |
| FORESEE | FLXC4006G-49 |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC8008G-61 |  | 64 Go | 2048M×32 | LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXC4008G-30 |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FLXW4008G-P1 |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FL5P4004G-N5 |  | 32 Go | 1024M×32 | LPDDR5 | 315balle |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FL5P2004G-60 |  | 32 Go | 1024M×32 | LPDDR5 | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | <mark>FX5P2004G-60</mark> |  | <mark>32 Go</mark> | <mark>1024M×32</mark> | <mark>LPDDR5X</mark> | <mark>315balle</mark> |  |  |  | <mark>T/A</mark> |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FL5P4006G-62 |  | 48 Go | 1536M×32 | LPDDR5 | 315balle |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | FL5P4008G-60 |  | 64 Go | 2048M×32 | LPDDR5 | 315balle |  |  |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 16 {#consumer--source-page-16}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK290x RK2918 | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BIWIN | BWPDD3X16A9B-04Gb |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  | T/A | N/A |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |
| BIWIN | BWSD3X16N8B-04Gb |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWND3X16J8B-04Gb |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |
| BIWIN | BWSDD4X16A9B-04Gb |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  | T/A | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| BIWIN | BW52L256M32D1PF |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| BIWIN | BW52L512M32D2PF |  | 16 Go | 512M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  | T/A |  | T/A |  |  |  |
| BIWIN | BWMD4X32H2A-08Gb | EOL | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| BIWIN | BWMECX32H2A-08Gb | EOL | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  | S/A [15] |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| BIWIN | BWMD4X32H2A-16Gb | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| BIWIN | BWME9X32H2A-16Gb |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  | T/A |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| BIWIN | BWMEYX32H2A-16Gb |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| BIWIN | BWME9X32H2A-16Gb-X |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZAX32H2A-16G-X |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | S/A | T/A [26] | S/A | S/A |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| BIWIN | BWMZEX32H2A-16G-X |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | T/A | T/A [26] | T/A | T/A |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| BIWIN | BWSR8X32H2A-16G-X |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  | <mark>S/A [26]</mark> |  | T/A | S/A [26] | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWSRSX32H2A-16G-X |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWCC2X32N2A-16G-X |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> | T/A | T/A | T/A [26] | T/A | T/A |  |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| BIWIN | BWCC1X32N2A-16G-X |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  | T/A | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWME4X32H2A-24Gb-X |  | 24G bits | 768M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMEXX32H2A-24Gb-X |  | 24G bits | 768M×32 | LPDDR4X | 200balles |  |  |  | <mark>S/A [26]</mark> |  | N/A | S/A [26] | N/A | N/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMEIX32H2A-24G-X |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| BIWIN | BWCC4X32N2A-24G-X |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | <mark>BWSRGX32H2A-24G-X</mark> |  | <mark>24G bits</mark> | <mark>768M×32</mark> | <mark>LPDDR4X</mark> | <mark>200balles</mark> |  |  |  | <mark>T/A</mark> |  | <mark>T/A</mark> | <mark>T/A</mark> | <mark>T/A</mark> | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMEDX32H2A-32Gb-X |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  | T/A |  | T/A [7] | T/A | T/A [7] | T/A [7] | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| BIWIN | BWSR8X32H2A-32G-X | EOL | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  |  | N/A | N/A | T/A [26] | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| BIWIN | BWSRSX32H2A-32G-X |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZAX32H2A-32Gb-X |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | T/A | T/A [26] | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZCX32H2A-32G-X |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | T/A | T/A [26] | T/A | T/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| BIWIN | BWCC2X32N2A-32G-X |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | T/A | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWCGBX32N2A-32G-X |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A | S/A | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMEIX32H2A-48G-X |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMEXX32H2A-48Gb-X |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZCX32H2A-64G-X |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | S/A | T/A [26] | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMEDX32H2A-64Gb-X |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | N/A | T/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWCGBX32N2A-64G-X |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZGX32P8A-24G |  | 24G bits | 768M×32 | LPDDR5 | 315balle |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWSR9X98P8A-24Gb |  | 24G bits | 768M×32 | LPDDR5 | 315balle |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZJX32P8A-32G |  | 32 Go | 1024M×32 | LPDDR5 | 315balle |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMYAX32P8A-32G |  | 32 Go | 1024M×32 | LPDDR5 | 315balle |  |  |  | <mark>S/A [32]</mark> |  |  | <mark>S/A [32]</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZGX32P8A-48G |  | 48 Go | 1536M×32 | <mark>LPDDR5</mark> | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | <mark>BWMEJX32P8A-48G</mark> |  | <mark>48 Go</mark> | <mark>1536M×32</mark> | <mark>LPDDR5/LPDDR5X</mark> | <mark>315balle</mark> |  |  |  | <mark>T/A</mark> |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMYAX32P8A-64G |  | 64 Go | 2048M×32 | <mark>LPDDR5/LPDDR5X</mark> | 315balle |  |  |  | <mark>S/A [32]</mark> |  |  | <mark>S/A [32]</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZJX32P8A-64G |  | 64 Go | 2048M×32 | LPDDR5 | 315balle |  |  |  | T/A |  |  | S/A [25] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 17 {#consumer--source-page-17}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B | RV1126B-P | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK290x RK2918 | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RAYSON | RS128M16VRDK-93BT | EOL | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| RAYSON | RS128M16V8DB-107AT |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  | T/A |  |  | T/A |  | T/A | T/A |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS256M16V0DB-107AT |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  | T/A |  |  | T/A |  | T/A | T/A |  | T/A |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| RAYSON | RS256M16VRDK-93BT | EOL | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS256M16VNDG-107AT |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| RAYSON | RS256M16ZADD-75DT |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS256M16Z0DC-75DT | EOL | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| RAYSON | RS512M16Z2DD-62DT |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  | T/A | T/A |  | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1G16Z3DK-75DT |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  | N/A | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1G16Z3DK-62DT |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1G16Z4DD-62DT |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS128M32LD3D1LMZ-125BT | EOL | Bit 4G | 128M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A | T/A |  |  |  |  |  |  |  |  |
| RAYSON | RS256M32LD3D1LMZ-125BT |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | <mark>RS512M32LD3D2LMZ-125BT</mark> |  | <mark>16 Go</mark> | <mark>512M×32</mark> | <mark>LPDDR3</mark> | <mark>178balle</mark> |  |  |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS128M32LZ4D1ANP-75BT |  | Bit 4G | 128M×32 | LPDDR4/LPDDR4X | 200balles | <mark>T/A</mark> |  |  |  | T/A |  |  |  |  | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS256M32LZ4D1ANP-75BT | EOL | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  | N/A |  | N/A | N/A | S/A [15] |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| RAYSON | RS256M32LZ4D2BNP-62BT |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| RAYSON | RS256M32LS4D1BNR-46BT |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| RAYSON | RS512M32LZ4D2ANP-75BT | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  | S/A [15] |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| RAYSON | RS512M32LM4D2BDS-53BT |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| RAYSON | RS512M32LO4D1BDS-53BT |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> | T/A | T/A | T/A [26] | T/A | T/A | S/A [11][15] |  |  | N/A |  | T/A |  |  | N/A |  |  |  |  |  |  |
| RAYSON | RS512M32LO4D1BDS-46BT |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS512M32LX4D2BNR-53BT |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> | T/A | T/A | T/A [26] | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS768M32LB4D2BDS-53BT |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A |  | T/A | T/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| RAYSON | RS768M32LP4D2BDS-53BT |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | N/A | T/A [26] | N/A | N/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1G32LF4D2BDS-53BT | EOL | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A [11] | N/A | T/A [11] | T/A [11] | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1G32LO4D2BDS-53BT |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | T/A | T/A [26] | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1G32LO4D2BDS-46BT |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1G32LX4D4BNR-53BT |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | T/A | T/A [26] | T/A | T/A |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1G32LR4D2BNR-46BT |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | <mark>RS1G32LV4D2BDS-46BT</mark> |  | <mark>32 Go</mark> | <mark>1024M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200balles</mark> |  |  |  | <mark>T/A</mark> |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1536M32LB4D4BDT-53BT |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | N/A | T/A [26] | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS2G32LV4D4BDT-53BT |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | T/A | T/A [26] | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS2G32LV4D4BDT-46BT |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS2G32LF4D4BDT-53BT | EOL | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | T/A | N/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS2G32LX4D8BNR-53BT |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  | T/A | T/A [26] | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS2G32LR4D4BNR-46BT |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS4G32LV4D8BDT-53BT |  | 128G bits | 4G×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>T/A [26]</mark> |  |  | T/A [26] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1G32LO5D2FDB-31BT |  | 32 Go | 1024M×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS1536M32LG5D4FDB-31BT |  | 48 Go | 1536M×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | N/A |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS2G32LO5D4FDB-31BT |  | 64 Go | 2G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | S/A [23] |  |  | S/A [23] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS3G32LG5D8FDB-31BT |  | 96G bits | 3G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | T/A |  |  | S/A [25] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| RAYSON | RS4G32LO5D8FDB-31BT |  | 128G bits | 4G×32 | LPDDR5/LPDDR5X | 315balle |  |  |  | S/A |  |  | S/A [25] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DP3B04G16BBB |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A | N/A |  |  |  | N/A |  |  |  |  |
| SCY | SD4D8G6-FC |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DP4D04G16FJB |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |
| SCY | DP4D08G16FJB |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | D4A16G32D2V-DC | EOL | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  |  |  |  | S/A [11][15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DL4A16G32K1V-DC | EOL | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | S/A |  | S/A | S/A |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| SCY | DL4A16G32T2V-EC |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>S/A [26]</mark> | S/A | S/A | S/A [26] | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DL4A24G32A2V-EC |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DL4A24G32P4V-EC |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DL4A32G32N2V-EC |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | S/A |  | S/A | S/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| SCY | DL4A32G32T4V-EC |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  | <mark>S/A [26]</mark> |  | S/A | S/A [26] | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DL4A32G32S2V-EC |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | <mark>DL4A32G32H4V-EC</mark> |  | <mark>32 Go</mark> | <mark>1024M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200balles</mark> |  |  |  | <mark>S/A</mark> |  |  | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DL4A48G32E4V-DC |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | N/A | S/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DL4A48G32A4V-EC |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DL4A64G32N4V-EC |  | 64 Go | 2G×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | DL4A64G32S4V-EC |  | 64 Go | 2G×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | SL5D32G32A2A-GC0 |  | 32 Go | 1024M×32 | <mark>LPDDR5</mark> | 315balle |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | <mark>SL5D48G32B4A-GC0</mark> |  | <mark>48 Go</mark> | <mark>1536M×32</mark> | <mark>LPDDR5X</mark> | <mark>315balle</mark> |  |  |  | <mark>S/A</mark> |  |  | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| SCY | SL5D64G32C4A-GC0 |  | 64 Go | 2G×32 | <mark>LPDDR5X</mark> | 315balle |  |  |  | <mark>S/A</mark> |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hosin | HG-DR30232-62001 |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A |  | S/A |  |  |  |  |
| Hosin | HG512M32D2PDA1-H2 |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hosin | HG4XB02G-C2JA |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | <mark>S/A [26]</mark> |  | S/A | S/A [26] | S/A | S/A |  |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| Hosin | HG768M32D4LQM1-H1 |  | 24G bits | 768M×32 | LPDDR4 | 200balles |  |  |  |  |  | N/A |  | N/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hosin | HG4XD03G-C4JA |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hosin | HG4XD04G-C2JA |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hosin | HG4XD08G-C8JA |  | 64 Go | 2G×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Dosilicium | FM38E16SAB-9MGD |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |
| Dosilicium | FM38F16SBB-9MGD |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |  |  | S/A |  |  |  |  |

### Industriel et grande température — Source page 18 {#industrial-and-wide-temperature--source-page-18}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RV1126B J | RV1126B-P | RK3506J | RK3576J | RK3528 | RK3562J | RK3588J | RK3568J | RK3566 | RV1126K | RV1108K1 RK3308J | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3358J | RK1808K | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229 /PX5 | RK290x RK2918 | RK2926/RK3026/RK3036/RK3036G/RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Micron | MT41K128M16JT-107 IT:K(D9RQN) |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |
| Micron | MT41K256M16TW-107 IT:P(D9SHG) |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Micron | MT41K512M16VRP-107IT:P(D9ZWN) |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |
| Micron | MT40A512M16TB-062E IL:R(D8BVB) |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT40A1G16TD-062E AIT:F (D8CHH) |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT40A1G16TB-062E IT:F (D8CJZ) |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E256M32D1KS-046 IT:L (D8FCZ) |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E384M32D2FW-046 IT:E (D8BXT) |  | 12G bits | 384M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E512M32D1ZW-046 BIT:B (D8FLQ) |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Micron | MT53E1G32D2FW-046 IT:C (D8DVP) |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4B4G1646E-BMMA |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  | T/A |  | T/A |  |  |  |  |  |  |
| Samsung | <mark>K4A4G165WG-BIWE</mark> |  | <mark>Bit 4G</mark> | <mark>256M×16</mark> | <mark>DDR4</mark> | <mark>96balle</mark> | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Samsung | K4F6E3S4HM-TF&#42;&#42; |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  | S/A [15] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5CC256M16ER-EKI |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| Nanya | NT5AD256M16E4-JRI |  | Bit 4G | 256M×16 | DDR4 | 96balle | <mark>T/A</mark> |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Nanya | NT5AD512M16C4-JRI |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| Nanya | NT6AN512T32AV-J1I |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| CXMT | CXDQ3BFAM-IJ-A |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  | N/A | S/A [22] |  | S/A [22] | S/A [22] | N/A |  | N/A |  | N/A | N/A | S/A [22] | N/A |  | N/A |  |  |  |  |  |
| GigaAppareil | GDP1BFLA-WB |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GigaAppareil | GDP2BFLM-WB |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GigaAppareil | GDQ2BFAA-WJ |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  | S/A [20] |  | S/A [20] | S/A [20] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| UniIC | SCB13H8G162BF-13KI |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  | T/A |  |  |  |  |  |  |
| UniIC | SCB12Q8G160BF-06SI |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| lien gagnant | W632GU6NB-11K |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |
| lien gagnant | W634GU6NB-11K |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |
| ISSI | IS46DR16320E-25DBLA2 |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ISSI | IS43TR16128DL-125KBLI |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ISSI | IS43TR16512BL-107MBLI |  | 8G bits | 512M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ISSI | IS43QR16256B-083RBLI |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| ISSI | IS46QR16512A-075VBLA2 |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ISSI | IS43QR16512A-083TBLI |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |
| ISSI | IS43LD16128C-18BLI |  | 2Gb bits | 128M×16 | LPDDR2 | 134balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ISSI | IS43LQ32256A-062BLI |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  |  | S/A [24] | S/A [24] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ISSI | IS43LQ32256B-0&#42;&#42;BL&#42;&#42; |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| Zentel | A3R12E40DBF-8EA |  | 512 Mbits | 32M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Zentel | A3T2GF40CBF-HPI |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZAX32H2A-16GI-X |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | BWMZCX32H2A-32GI-X |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | N/A | T/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIWIN | <mark>BWMZCX32H2A-64GI-X</mark> |  | <mark>64 Go</mark> | <mark>2048M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200balles</mark> |  |  |  | <mark>T/A</mark> |  |  | <mark>T/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| FORESEE | F60C1A0004-M79W |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |  | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Artmem | ATL4X2G32M1D-46 IT |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Artmem | ATL4X4G32M1D-46 IT |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  | T/A | T/A | T/A | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Artmem | ATL4X8G32M2D-46 IT |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | T/A |  |  | T/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Automobile — Source page 19 {#automotive--source-page-19}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RK2118 | RK3576M | RK3588M | RK3568M | RK3308M | RK3358M |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Micron | MT53E256M32D1KS-046 AAT:L (D8FDP) |  | 8G bits | 256M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Micron | MT53E512M32D1ZW-046 AAT:B (D8CSG) |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A | T/A |  |  |
| Micron | MT53E768M32D2ZW-046 ACI:C(D8DTX) |  | 24G bits | 768M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Micron | MT53E1G32D2FW-046 AAT:B (D8CJB) |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A | T/A |  |  |
| Micron | MT53E1536M32D4DE-046 AIT:C (D8DCZ) |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A | T/A |  |  |
| Micron | MT53E2G32D4DE-046 AAT:C (D8CJK) |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A | T/A |  |  |
| Micron | MT53E2G32D4DE-046 AAT:A (D9ZRB) |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Micron | MT53E4G32D8GS-046 AIT:C (D8DHH) |  | 128G bits | 4G×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Micron | MT53E1G32D2FW-046 AIT:C (D8DWK) |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Samsung | K4F8E3S4HD-GF&#42;&#42; |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  | T/A | T/A | T/A |  |  |
| Samsung | K4F6E3S4HB-KH&#42;&#42; |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  | T/A | T/A |  |  |  |
| Samsung | K4FHE3S4HA-KH&#42;&#42; |  | 24G bits | 768M×32 | LPDDR4 | 200balles |  |  |  | N/A |  |  |
| Samsung | K4FBE3D4HB-KH&#42;&#42; |  | 32 Go | 1024M×32 | LPDDR4 | 200balles |  | T/A | T/A | T/A |  |  |
| Samsung | K4U6E3S4AB-KH&#42;&#42; |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Samsung | K4UJE3Q4AA-T&#42;&#42;&#42; |  | 48 Go | 1536M×32 | LPDDR4X | 200balles |  |  | N/A | N/A |  |  |
| Samsung | K4UCE3Q4AB-KH&#42;&#42; |  | 64 Go | 2048M×32 | LPDDR4X | 200balles |  |  | N/A | T/A |  |  |
| Hynix | H54G66BYYVX104 |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Hynix | H54G46BYYQX085N |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Hynix | H54G56BYYQX089N |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Hynix | H54G56BYYQX089 |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Nanya | NT5CC64M16GP-EKH |  | 1 Go de bits | 64M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |
| Nanya | NT5CC256M16ER-EKA |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  | T/A |
| Nanya | NT6AN512T32AC-J2J |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  | N/A |  |  |
| Nanya | NT6AN512T32AC-J1H |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  | N/A | N/A |  |  |
| CXMT | CXDB4CBAM-EA-M |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A | T/A |  |  |
| CXMT | CXDB4CBAM-EA-A |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| CXMT | CXDB5CCBM-EA-M |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | N/A |  |  |
| CXMT | CXDB5CCBM-EA-A |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| CXMT | CXDBCCCDM-EA-M |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| CXMT | CXDB6CCDM-EA-M |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| ISSI | IS46LQ32256B-053BLA1 |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  | N/A |  |  |  |
| Prévoir | FLXCE004G-61 |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| BIWIN | BWLGYB008GN6ZC |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Artmem | ATL4X4G32M1D-46 AIT |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Artmem | ATL4X6G32M2D-46 AAT |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |
| Artmem | ATL4X8G32M2D-46 AAT |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  | T/A | T/A |  |  |  |

### Validation du fabricant uniquement — Source page 20 {#manufacturer-only-validation--source-page-20}

La source fournit l'en-tête de section mais aucune ligne de composant.

<table><thead><tr><th>Fabricant</th><th>Numéro de pièce</th><th>Statut du produit</th><th>Densité</th><th>Organisation</th><th>Tapez</th><th>Forfait</th><th>RV1126B</th><th>RV1126B-P</th><th>RK3506/RK2118</th><th>RK3576</th><th>RK3528</th><th>RK3562</th><th>RK3588/RK3588S</th><th>RK3568</th><th>RK3566</th><th>RV1126/RV1109</th><th>RV1108/RK3308/RK3308B-S</th><th>RK3228H</th><th>RK3399</th><th>RK3328</th><th>RK3326S/PX30S</th><th>RK3326/PX30</th><th>RK1808/RK1806</th><th>RK3399PRO Processeur&#95;RAM</th><th>RK3399PRO NPU&#95;RAM</th><th>RK3288</th><th>RK3368/RK3228A/RK3228B/RK3229/PX5</th><th>RK2928/RK3028A/RK3128/PX3-SE</th><th>RK2926/RK3026/RK3036/RK3036G/RK3126</th><th>RK3066/RK3066A/PX2/RK3168/RK3188/PX3</th></tr></thead><tbody></tbody></table>

Cette section est validée uniquement par les fabricants de DRAM, pas par Rockchip. Contactez le fabricant de DRAM pour tout problème lié à l'appareil et effectuez des tests complets de vérification de la production (PVT) avant la production en série.

## Références officielles {#official-references}

[Rockchip Redmine](https://redmine.rock-chips.com/documents/49)

Certaines ressources Redmine nécessitent un compte autorisé. Cette édition est basée sur la version fournie et ne prétend pas qu'il s'agit de la dernière version.

{% endraw %}
