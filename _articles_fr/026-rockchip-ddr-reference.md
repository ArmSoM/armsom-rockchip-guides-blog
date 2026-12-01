---
title: 'Liste des fournisseurs de référence Rockchip DDR : matrice complète et notes d''application'
description: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
translation_key: 026-rockchip-ddr-reference
slug: 026-rockchip-ddr-reference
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
- référence ddr
- matériel
keywords: 'Liste des fournisseurs de référence Rockchip DDR : matrice complète et notes d''application, ArmSoM, BSP'
excerpt: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Liste des fournisseurs de référence Rockchip DDR : matrice complète et notes d'application

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

Il s'agit d'une référence de sélection de composants au niveau de la plateforme pour les projets ArmSoM, et non d'une liste de pièces interchangeables vérifiées sur chaque tableau ArmSoM. Pour Sige7 (RK3588) et CM5 (RK3576), consultez la colonne SoC exacte, schématique, BOM peuplé, paquet, rails électriques et révision de carte. L'intégrité des signaux au niveau de la carte et la validation de la production demeurent nécessaires. La source ne spécifie pas une version universelle SDK/BSP ou noyau; correspond à votre BSP, firmware de démarrage et pilotes libérés, et obéit aux notes spécifiques à la partie. Aucun essai matériel n'a été effectué pour cet article; les états sources et les exemples ne sont pas des mesures ArmSoM.

Source : `Rockchip_DDR_Reference_Vendor_List_ver3.01.pdf`, V3.01.

Les fichiers fournis dans les dossiers chinois et anglais sont identiques en octets et principalement en anglais. Les trois éditions utilisent les mêmes figures originales ; il n'y a pas de chiffres distincts en langue chinoise. Le texte de couverture/juridique et l’historique des révisions sont omis. Les notes techniques de bas de page sont conservées.

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7) · [ArmSoM CM5](https://docs.armsom.org/armsom-cm5) · [Notes de rédaction](/docs/rockchip-avl-ddr-reference/EDITORIAL-NOTES.md)

## 1. Comment lire cette liste {#1-how-to-read-this-list}

Les symboles d'état décrivent la portée de la validation de la source, et non l'approbation automatique de votre tableau. Les cellules vides restent vides ; ne les interprétez pas comme un support. Les numéros de pièces, suffixes, quantités et statuts de plate-forme sont conservés. EOL signifie fin de vie ; AUTO et IT sont conservés comme labels de source, et non comme qualifications nouvellement certifiées.

| Symbole | Signification dans ce document |
| --- | --- |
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

Les directives de la liste de référence indiquent que Rockchip n'a aucune expérience en matière de production de masse avec les produits DDR répertoriés ; les résultats des échantillons ne constituent pas une qualification de production.

## 2. Notes de demande {#2-application-notes}

### [1] {#1}

Sur RK3568/RK3566, mettez à jour le chargeur en rk3568_ddr_xxxMHz_v1.09.bin / rk3566_ddr_xxxMHz_v1.09.bin ou plus tard.

### [2] {#2}

Pour les produits LPDDR4/LPDDR4X combinés, seul le mode LPDDR4 est approuvé; le fonctionnement stable de LPDDR4X n'est pas garanti. VDDQ doit être 1.1V, et non 0.6V.

### [3] {#3}

Les performances de LPDDR4/LPDDR4X sur RV1126/RV1109 sont insuffisantes; évaluer avant utilisation.

### [4] {#4}

Si un produit DDR supporte une fréquence inférieure à la plate-forme maximale, définissez vous-même une fréquence correspondante. Voir "修改DDR bin文件" dans Rockchip_Developer_Guide_DDR_CN ou "Modifier le fichier de bin DDR" dans Rockchip_Developer_Guide_DDR_EN.

## Tableaux de compatibilité complets {#complete-compatibility-tables}

Les tableaux sont séparés par page source pour la traçabilité, non raccourcis. Faites défiler horizontalement pour voir chaque colonne SoC. Les entrées source répétées sont conservées, y compris les doublons conflictuels.

### Consommateur — Source page 6 {#consumer--source-page-6}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G /RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GCAI | GDF08G16LP0-M12 |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GCAI | GDT42A32BF0-T3E |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A |  |  |  |  |  |  |  |  |
| GCAI | GD81B32MJ0-41M2 | EOL | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  | S/A [3] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GCAI | GD82B32MJ0-41M2 | EOL | 16 Go | 512M×32 | LPDDR4 | 200balles |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| GCAI | GD82D32MJ0-42C2 |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| GCAI | GD82D32MJ0-42M3 |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GCAI | GDA2D32MJ0-42M6 |  | 24G bits | 768M×32 | LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| GCAI | GDB2D32MJ0-42M7 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A [1][2] |  | S/A [1][2] | S/A [1][2] | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| GCAI | GD84D32MJ0-42C2 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DLI | DD4N08GBCDSO2-C2 |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| DLI | DN4H16GCCPDI4-D2 |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  | S/A | <mark>N/A</mark> | <mark>N/A</mark> | S/A | <mark>N/A</mark> | <mark>N/A</mark> | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  |  |  |  |  |  |
| DLI | DN4H16GCBPDI4-C7 |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  | <mark>N/A</mark> | <mark>N/A</mark> | S/A [4] | <mark>N/A</mark> | <mark>N/A</mark> | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  |  |  |  |  |  |
| DLI | DN4H32GCCPQI4-D2 |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  | S/A | <mark>N/A</mark> | <mark>N/A</mark> | S/A | <mark>N/A</mark> | <mark>N/A</mark> | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  |  |  |  |  |  |
| DLI | <mark>DN4H32GVBPQI4-C7</mark> |  | <mark>32 Go</mark> | <mark>1024M×32</mark> | <mark>LPDDR4X</mark> | <mark>200balles</mark> |  |  | <mark>N/A</mark> | <mark>N/A</mark> |  | <mark>N/A</mark> | <mark>N/A</mark> | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  |  |  |  |  |  |
| YEESTOR | SGA128M16A8HC-G03 |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ICMAX | IMD128M16R322J8LY |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |
| ICMAX | IMD256M16R30HG8GNF-107 |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  | S/A |  |  | S/A |  | N/A | N/A |  | S/A |  |  |  |  |  |  |
| ICMAX | IMD256M16R324J8LY |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  | S/A |  |  | S/A |  | S/A | S/A |  | S/A |  | S/A |  |  |  |  |
| ICMAX | IMD512M16R31AG8GPF |  | 8G bits | 512M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| ICMAX | IMD256M16R4ABD8LY |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  |  |
| ICMAX | IMD256M16R4ZAD8TB |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ICMAX | IMD512M16R4DBD8LY |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ICMAX | IMD512M16R4AZD8JY |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  |  |
| ICMAX | IMD512M16R4FCD8TB |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |
| ICMAX | IMH256M32Z1D1DNP |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  | S/A [3] |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| ICMAX | IMH512M32H2D2ENA |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  | S/A [4] | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ICMAX | IMH512M32Z2D2ENP |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| TMTC | TN4G16D3CSEP-EK |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| TMTC | TN8G16D4DSA4-GZ |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| TMTC | TM8G32MD4LSA1-I4 |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| TMTC | TH16G32MD4LQM1-I4 |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |

### Consommateur — Source page 7 {#consumer--source-page-7}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G /RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Clé d'or | GH4061600HRL-1833 |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  | S/A |  | S/A | S/A | S/A |  |  |  |  |  |  |  |  |
| Clé d'or | GE4062666HD |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Clé d'or | GE8062666ND |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| Clé d'or | GE8062400HD-1833 |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  | S/A |  |  |  |  |  |
| Clé d'or | L4D32H71-06242 |  | 32 Go | 1024M×32 | LPDDR4 | 200balles |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Éorex | EM47DM1688SBA |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Éorex | EM47EM0888SBA-150 |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  | N/A | N/A | S/A |
| Éorex | EM47EM1688SBA-150 |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Éorex | EM47EM1688SBB-150A |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  | S/A | S/A | S/A |
| Éorex | EM47FM0888SBA-150 |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |
| Éorex | EM47FM0888SBA-150A |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |
| Éorex | EM47EM3288MBA-125 |  | 8G bits | 256M×32 | DDR3 | 136balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | S/A |
| Éorex | EM49FM1688PBA-075 |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  | S/A |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |
| Éorex | EM45FM3288LBA-187F |  | 16Gb/2 canaux | 256M×32×2Ch | LPDDR2 | 220balles |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | N/A |
| axeme | H2A301G1656BC6C |  | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  | S/A | N/A | N/A | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A | N/A |
| axeme | H2A401G1666BFBC |  | 1 Go de bits | 64M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| axeme | H2A402G1666BFBC |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |
| axeme | H2A404G1666CFMC |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  | S/A |  | S/A | S/A | S/A |  |  |  |  |  |  |  |  |
| axeme | H2A404G0866CD8C |  | Bit 4G | 512M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | S/A |
| Plomb | SNB2816S21PS13 |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Plomb | SNB5616S21PS13 |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |
| PROMOS | V59C1G01168QBASXJ25 |  | 1 Go de bits | 64M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A | N/A |
| PROMOS | V73CAG01808RA JI9 |  | 1 Go de bits | 128M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| PROMOS | V59C1G02168QB |  | Bit 2G | 128M×16 | DDR2 | 84balle |  |  |  |  |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A | N/A |
| QCHP | QN3B128M16H-13A |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN3R256M16M-16G |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| QCHP | QN4A256M16M-26G |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4A512M16M-26E |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  |  |  |  | S/A |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |
| QCHP | <mark>QN4A1GM16S-32J</mark> |  | <mark>16 Go</mark> | <mark>1024M×16</mark> | <mark>DDR4</mark> | <mark>96balle</mark> |  |  |  |  |  | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4LPD512M32M-32H |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| QCHP | QNLP4D512M32S-32I |  | 16 Go | 512M×32 | LPDDR4 | 200balles |  |  | <mark>S/A</mark> | <mark>N/A</mark> |  | <mark>N/A</mark> | <mark>N/A</mark> |  |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| QCHP | QNLP4D512M32T-37I |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  | S/A [4] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QNLP4D1GM32T-42I |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4LPXD1GM32SP-32H |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4XLPE32GM16H-42I |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4LPXD1536M32SP-32H |  | 48 Go | 1536M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4XLPE64GM16H-42J |  | 64 Go | 2048M×32 | LPDDR4X | 200balles |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 8 {#consumer--source-page-8}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229 /PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G /RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| XINCUN | XCCB128M16FP-EKNAH |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |
| XINCUN | XCCC128M16FP-EKNAB |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| XINCUN | XCCC256M16FP-EKNAY |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| XINCUN | XCCB256M16DP-EKNAH |  | Bit 4G | 256M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |
| XINCUN | XCCC256M16EP-EKNAY |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| HIKSEMI | HSED4HB04G-JD3 |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | HSED4HB08G-JD4 |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | HSEL4XSA2G-HD8 |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  | S/A [4] | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | HSEL4XFA4G-CA9M |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | HSEL4XFA4G-HD9 |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  | S/A |  |  | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | <mark>HSEL4XFA4G-CA8M</mark> |  | <mark>32 Go</mark> | <mark>1024M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200balles</mark> |  |  |  | <mark>S/A</mark> |  | <mark>S/A</mark> | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DS4D82FBFCENY |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| DBTC | DS4D162FBFCENY |  | 16 Go | 1024M×16 | DDR4 | 96balle |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DL4008E2FSCE2GHY |  | 8G bits | 256M×32 | LPDDR4 | 200balles |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DL4X16E3FDEE2GHY |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DL4X16E3FSEE2GMR |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  | S/A | N/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DL4X32E3CQEE2GCX |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KEYMOS | KL4X162BD-C2B |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  | N/A | N/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KEYMOS | KL4X164CD-C7A |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  | S/A | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KEYMOS | KL4X322BQ-C7B |  | 32 Go | 1024M×32 | LPDDR4X | 200balles |  |  |  | N/A | N/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KEYMOS | KL4X321CD-D2B |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  |  | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Netsol | S5RG2G20CMS-MGCJ |  | 32 Go | 512M×64 | LPDDR4 | 366balle |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| MT.MOSET | ED3E25608CE-P9 |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  | S/A | N/A | S/A |
| sMART | S4B2G0846C-HYH9 |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | S/A |
| sMART | S4B2G0846D-HYK0 |  | Bit 2G | 256M×8 | DDR3 | 78balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | S/A |
| WINS | VP5TQ2G1635FFP-F9 |  | Bit 2G | 128M×16 | DDR3 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A |  |
| ISDT | IL2BR20E8H |  | 16Gb/2 canaux | 256M×32×2Ch | LPDDR2 | 220balles |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| YXSC | YX3H2816AB-M9LC |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| YXSC | YX3H4816AB-M9LC |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| YXSC | YX4H8A16AB-NCMC |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| YXSC | YX4LA816BC-MGPE |  | 16 Go | 512M×32 | LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Consommateur — Source page 9 {#consumer--source-page-9}

| Fabricant | Numéro de pièce | Statut du produit | Densité | Organisation | Tapez | Forfait | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO Processeur&#95;RAM | RK3399PRO NPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229 /PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G /RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KOWIN | KAD3N2M33BNT |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| KOWIN | KAD4N3M46GUT |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| KOWIN | KAL3S3C55FN2 |  | 8G bits | 256M×32 | LPDDR3 | 178balle |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |
| KOWIN | KALXX4S43AY2 |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  | S/A | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KOWIN | KALXX5S43AY2 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DW MICRO | DWCT536HLC0-OB |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  | S/A |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DW MICRO | DWCT536HLC0-OD |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DW MICRO | DWCTA36HLC0-OB |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | S/A | S/A |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| DW MICRO | DWCTA36HLC0-OD |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DW MICRO | DWCTB36HLC0-OD |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GSTO | GSD02GHFB3-E3N3C |  | Bit 2G | 128M×16 | DDR3L | 96balle |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  | N/A | N/A |  |  |  |  |  |  |  |  |
| GSTO | GSD04GHFB4-E3N3C |  | Bit 4G | 256M×16 | DDR3L | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |
| GSTO | GSD04GHGB5-S3L3C |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GSTO | GSD08GHGB6-S3L3C |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| Artmem | ATL4X12324M102 |  | 12G bits | 384M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| BIIE | BI4D4G16M00-DL1 |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |
| BIIE | BI4D4G16M00-DL2 |  | Bit 4G | 256M×16 | DDR4 | 96balle |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIIE | BI4D8G1666-DL1 |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| BIIE | BI4D8G1666-DL2 |  | 8G bits | 512M×16 | DDR4 | 96balle |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| BIIE | BI16G32MD4PDC1-J1 |  | 16 Go | 512M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIIE | BI32G32MD4PQC1-J1 |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Rocfour | MC4X1GM32BQ200A-32T |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Rocfour | MC4X1GM32BQ200A-42T |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Rocfour | MC4X2GM32CQ200A-42T |  | 64 Go | 2048M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Rocfour | MC5D1GM32DQ315B-64T |  | 32 Go | 1024M×32 | LPDDR5 | 315balle |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Maçon du Yangtsé | MSP4C0D5I-032G |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Barycn | SPMNBBQMCM-MJXU |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| JSC | JSL5HCG329TKA-03 |  | 32 Go | 1024M×32 | LPDDR5 | 315balle |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| JSC | JSL5HDG32ATKA-03 |  | 64 Go | 2048M×32 | LPDDR5 | 315balle |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| <mark>TWSC</mark> | TEL4XCC32ACY-32G |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| <mark>TWSC</mark> | <mark>TEL4XMA32ACX-32G</mark> |  | <mark>32 Go</mark> | <mark>1024M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200balles</mark> |  |  |  | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| XUNSHAN | XSRGBQCA1MG-L |  | 32 Go | 1024M×32 | LPDDR4/LPDDR4X | 200balles |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| TSEM | T5LC32BQBM-CP |  | 64 Go | 2048M×32 | LPDDR5 | 315balle |  | N/A |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| <mark>PLUSE</mark> | <mark>PSX4S0D4S-32G</mark> |  | <mark>32 Go</mark> | <mark>1024M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200balles</mark> |  | <mark>S/A</mark> |  |  | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### Industriel et grande température — Source page 10 {#industrial-and-wide-temperature--source-page-10}

La source fournit l'en-tête de section mais aucune ligne de composant.

<table><thead><tr><th>Fabricant</th><th>Numéro de pièce</th><th>Statut du produit</th><th>Densité</th><th>Organisation</th><th>Tapez</th><th>Forfait</th><th>RK3506J</th><th>RK3576J</th><th>RK3528</th><th>RK3562J</th><th>RK3588J</th><th>RK3568J</th><th>RK3566</th><th>RV1126K</th><th>RV1108K1 RK3308J</th><th>RK3228H</th><th>RK3399</th><th>RK3328</th><th>RK3326S/PX30S</th><th>RK3358J</th><th>RK1808K</th><th>RK3399PRO Processeur&#95;RAM</th><th>RK3399PRO NPU&#95;RAM</th><th>RK3288</th></tr></thead><tbody></tbody></table>

## Références officielles {#official-references}

[Rockchip Redmine](https://redmine.rock-chips.com/documents/49)

Certaines ressources Redmine nécessitent un compte autorisé. Cette édition est basée sur la version fournie et ne prétend pas qu'il s'agit de la dernière version.

{% endraw %}
