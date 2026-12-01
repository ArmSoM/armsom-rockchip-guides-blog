---
title: 'Rockchip eMMC Liste de fournisseurs approuvée : Appareil complet et matrice SoC'
description: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
translation_key: 027-rockchip-emmc-avl
slug: 027-rockchip-emmc-avl
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products:
- Sige7
- CM5
tags:
- Rockchip
- AVL
- emmc
- matériel
keywords: 'Rockchip eMMC Liste de fournisseurs approuvée : Matrice de l''appareil complet et de la SoC, ArmSoM, BSP'
excerpt: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip eMMC Liste de fournisseurs approuvée : Appareil complet et matrice SoC

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

Il s'agit d'une référence de sélection de composants au niveau de la plateforme pour les projets ArmSoM, et non d'une liste de pièces interchangeables vérifiées sur chaque tableau ArmSoM. Pour Sige7 (RK3588) et CM5 (RK3576), consultez la colonne SoC exacte, schématique, BOM peuplé, paquet, rails électriques et révision de carte. L'intégrité des signaux au niveau de la carte et la validation de la production demeurent nécessaires. La source ne spécifie pas une version universelle SDK/BSP ou noyau; correspond à votre BSP, firmware de démarrage et pilotes libérés, et obéit aux notes spécifiques à la partie. Aucun essai matériel n'a été effectué pour cet article; les états sources et les exemples ne sont pas des mesures ArmSoM.

Source : `Rockchip_EMMC_Approved_Vendor_List_Ver1.93.pdf`, V1.93.

Les fichiers fournis dans les dossiers chinois et anglais sont identiques en octets et principalement en anglais. Les trois éditions utilisent les mêmes figures originales ; il n'y a pas de chiffres distincts en langue chinoise. Le texte de couverture/juridique et l’historique des révisions sont omis. Les notes techniques de bas de page sont conservées.

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7) · [ArmSoM CM5](https://docs.armsom.org/armsom-cm5) · [Notes de rédaction](/docs/rockchip-avl-emmc/EDITORIAL-NOTES.md)

## 1. Comment lire cette liste {#1-how-to-read-this-list}

Les symboles d'état décrivent la portée de la validation de la source, et non l'approbation automatique de votre tableau. Les cellules vides restent vides ; ne les interprétez pas comme un support. Les numéros de pièces, suffixes, quantités et statuts de plate-forme sont conservés. EOL signifie fin de vie ; AUTO et IT sont conservés comme labels de source, et non comme qualifications nouvellement certifiées.

| Symbole | Signification dans ce document |
| --- | --- |
| √ | Entièrement testé, applicable et en production de masse. |
| T/A | Entièrement testé, applicable et prêt pour la production de masse. |
| S/A | Les échantillons ont réussi les tests de fiabilité ; des tests de compatibilité des plates-formes sont toujours nécessaires avant la production en série. |
| D/A | Applicable selon la fiche technique ; les échantillons doivent encore être testés. |
| N/A | Sans objet. |

## Tableaux de compatibilité complets {#complete-compatibility-tables}

Les tableaux sont séparés par page source pour la traçabilité, non raccourcis. Faites défiler horizontalement pour voir chaque colonne SoC. Les entrées source répétées sont conservées, y compris les doublons conflictuels.

### Source page 8 {#source-page-8}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Micron | MTFC16GAPALBH-IT | 128GbMLC x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| Micron | MTFC32GAPALBH-IT | 128Gb MLCx2 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Micron | MTFC64GAPALBH-IT | 128Gb MLC x 4 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Micron | MTFC128GAPALNS-IT | 128Gb MLCx8 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Micron | MTFC64GAZAQHD-AAT | 128Gb MLC x 4 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| Micron | MTFC64GBCAQTC-AAT | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| Micron | MTFC128GBCAQTC-AAT | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| Micron | MTFC128GBCAQTC-WT | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | WT |
| Micron | MTFC256GBCAQTC-WT | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | WT |
| Micron | MTFC64GBCAQTC-WT | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | WT |

### Source page 9 {#source-page-9}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques | Remarques supplémentaires |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KIOXIA | THGBMHG6C1LBAIL | 64Gb MLC x1 | 8GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG7C1LBAIL | 128Gb MLC x1 | 16GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG7C2LBAIL | 64Gb MLCx2 | 16GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG8C4LBAIR | 64GbMLC x4 | 32GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG9C4LBAIR | 128GbMLC x4 | 64GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG8C2LBAIL | 128Gb MLCx2 | 32GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMNG5D1LBAIL | 32GbMLC x 1 | 4GB | 15 nm | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMJG6C1LBAIL | 64Gb MLC x1 | 8GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMJG7C1LBAIL | 128Gb MLC x1 | 16GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMJG8C2LBAIL | 128Gb MLCx2 | 32GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGAMRG7T13BAIL | 128Gb CCM x1 | 16GB | BICS3 | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMRG8T13BAIL | 256Gb CCM x1 | 32GB | BICS3 | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMRG9T23BAIL | 256Gb CCM x2 | 64GB | BICS3 | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMRT0T43BAIR | 256Gb TLCx4 | 128GB | BICS3 | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGBMJG8C4LBAU8 | 64GbMLC x4 | 32GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGAMVG7T13BAIL | 128Gb CCM x1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMVG8T13BAIL | 256Gb CCM x1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMVG9T23BAIL | 256Gb CCM x2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMVT0T43BAIR | 256Gb TLCx4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGBMUG6C1LBAIL | 64Gb MLC x1 | 8GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGAMSG9T24BAIL | 256Gb CCM x2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMST0T24BAIL | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGBMTG5D1LBAIL | 32Gb MLC x1 | 4GB | 15 nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMJG7C2LBAU8 | 64Gb MLCx2 | 16GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |  |
| KIOXIA | THGBMJG6C1LBAU7 | 64Gb MLC x1 | 8GB | 15 nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| KIOXIA | THGAMST0T25BAIL | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMSG9T15BAIL | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMVT1T83BAB5 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V | AUTO |
| KIOXIA | THGAMVT0T43BAB8 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V | AUTO |
| KIOXIA | THGAMVG9T23BAB8 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V | AUTO |

### Source page 10 {#source-page-10}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SanDisk/WD | SDINBDG4-8GB(-B) | 64GbMLC x 1 | 8GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDG4-16GB(-B) | 64Gb MLCx2 | 16GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDG4-32GB(-B) | 64Gb MLC x 4 | 32GB | 15 nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA4-32GB | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDA4-64GB | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDG4-16GB-XI1 | 64Gb MLCx2 | 16GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDG4-32GB-XI1 | 64Gb MLC x 4 | 32GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-16G(-I / XI) | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-32G(-I / XI) | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-64G(-I / XI) | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-128G(-I / XI) | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-256G(-I / XI) | 256Gb CCM x 8 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA2-16G | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-16G-H | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-32G-H | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-64G-H | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA4-64GB | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDA4-128G | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDA4-256G | 256Gb CCM x 8 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDV4-128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDV4-256G | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDV4-64G(-P) | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDV4-32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDA6-64G-ZA1 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-128G-ZA1 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-256G-ZA1 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDJ4-8G | 64GbMLC x 1 | 8GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDJ4-16G | 64Gb MLCx2 | 16GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SanDisk/WD | SDINBDA6-32G-ZA | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  | S/A | S/A |  |
| SanDisk/WD | SDINBDI4-64G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| SanDisk/WD | SDINBDI4-128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |

### Source page 11 {#source-page-11}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SKHynix | H26M51002KPR | 128Gb MLC x1 | 16GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SKHynix | H26M62002JPR | 128Gb MLCx2 | 32GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SKHynix | H26M74002HMR | 128GbMLC x4 | 64GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |

### Source page 12 {#source-page-12}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Samsung | KLM4G1FETE-B041 | 32GbMLC x 1 | 4GB | 14 nm | 5.1 | 11 x 10 | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Samsung | KLM8G1GETF-B041 | 64GbMLC x 1 | 8GB | 14 nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | T/A | T/A | S/A | S/A | S/A |  |
| Samsung | KLMAG1JETD-B041 | 128GbMLC x 1 | 16GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | S/A | S/A |  |
| Samsung | KLMBG2JETD-B041 | 128Gb MLCx2 | 32GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | T/A | T/A | S/A | S/A | S/A |  |
| Samsung | KLMCG4JETD-B041 | 128Gb MLC x 4 | 64GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | T/A | T/A | S/A | S/A | S/A |  |
| Samsung | KLMCG2UCTB-B041 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| Samsung | KLMDG4UCTB-B041 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Samsung | KLMCG4JEUD-B04(Q/P) | 128Gb MLC x 4 | 64GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| Samsung | KLMDG8JEUD-B04(Q/P) | 128Gb MLCx8 | 128GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| Samsung | KLMDG2RCTE-B041 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Samsung | KLMCG1RCTE-B041 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Samsung | KLMDG2RCTE-B041 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| Samsung | KLMEG4RCTE-B041 | 512Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Samsung | KLMBG1UCTC-B041 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |

### Source page 13 {#source-page-13}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| YMTC | YMEC6A2TB1A2C3 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC7A2TB2A2C3 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC8A2TB3A2C3 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC7B0TE1A2C3 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC8B0TE2A2C3 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC9B0TE3A2C3 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC7C0TG1A2C3 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC8C0TG2A2C3 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| YMTC | YMEC9C0TG3A2C3 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |

### Source page 14 {#source-page-14}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BIWIN | BWCMMQ511G08G | 64GbMLC x 1 | 8GB | 2D | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTASC11P32G | 256Gb CCM x 1 | 32GB | 3D | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTAK611G16G | 128GbMLC x 1 | 16GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTAK411G32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTASC21P64G | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | N/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTA1311X32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARV11X64G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTA1321X64G | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARJ11X32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARI11X32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARV21X128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTAKJ11X64G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCTAKJ21X128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCTA1511X64G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTAKJ41X256G | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCMMQ511G08G(5.1) | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCMAQB11T08GI | 128GbMLC x 1 | 8GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |
| BIWIN | BWCMARD11G04G | 32GbMLC x 1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARJ21X64G | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTA0211X64G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCTAKC11X64G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMI032GN2RJ | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| BIWIN | BWCTAKL21X256G | 1 To CCM x 2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMA128GN1KC | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | AUTO |
| BIWIN | BWCTAKL11X128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCTAKL41X512G | 1 To CCM x 4 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMA064GN1KC | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| BIWIN | BWEFMI128GN223 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMA008GN9RE | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| BIWIN | BWCTAQK11X32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMI064GN223 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| BIWIN | BWCMAB811G04G | 32GbMLC x 1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |

### Source page 15 {#source-page-15}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mémoire Dahua | EY3ST264GY3EA | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EY2SM28GY3EA | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EY3ST3128GY3EA | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EY1ST132GY3EA | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EY2SM316GY3EA | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EY2SM14GY3EA | 32GbMLC x 1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EH1SM28GS4EA | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EH2ST116GS4EA | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EH2ST232GS4EA | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EH2YT264GS4EA | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Mémoire Dahua | EH2YT2128GS4EA | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |

### Source page 16 {#source-page-16}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques | Remarques supplémentaires |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FORESEE | NCEMASLD-32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | NCEMASLD-64G | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FSEIASLD-32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRW032G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN004G-58A42 | 32GbMLC x 1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN008G-08A39 | 64GbMLC x 1 | 8GB | 14 nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRW064G-88A19 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRW032G-88A19 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN016G-58A43 | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN032G-58k73 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-58k72 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-58k72 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FSEIASLD-64G | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | - |  | EOL |
| FORESEE | FSEIASLD-128G | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRM016G-58A43 | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRW008G-88A37 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN032G-A3A55 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-A3A56 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDNN008G-58A39 | 64GbMLC x 1 | 8GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | NCEMASLD-128 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN256G-A3A44 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-A3A44 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRW016G-88A43 | 128GbMLC x 1 | 16GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRM008G-58A39 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRW008G-88A39 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRM016G-88A43 | 128GbMLC x 1 | 16GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN032G-58A46 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | N/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-58A44 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-A3A44 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-A3A56 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDRM032G-A3A55 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRW128G-88A19 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN016G-58A46 | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN008G-A3A55 | 256Gb CCM x 1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN016G-A3A55 | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRM016G-A3A55 | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRM008G-A3A55 | 256Gb CCM x 1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | - | IT | EOL |
| FORESEE | FEMDRM064G-A3A56 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | - | IT | EOL |
| FORESEE | FEMDNN256G-A3A56 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |  |

### Source page 17 {#source-page-17}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques | Remarques supplémentaires |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FORESEE | FEMDME016G-A8A43 | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | AUTO |  |
| FORESEE | FEMDRM128G-A3A56 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | - | IT | EOL |
| FORESEE | FEMDME008G-A8A43 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | AUTO |  |
| FORESEE | FEMDNN032G-C9A55 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-A3A55 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDNN512G-A3A56 | 512Gb CCM x 8 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-A3V01 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-A3V01 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN256G-A3V01 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-C9C76 | 1024Gb QLC x1 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  | Notez &#42;1 |
| FORESEE | FEMDNN008G-C9A39 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN016G-C9A43 | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN256G-C9C76 | 1024Gb QLC x2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  | Notez &#42;1 |
| FORESEE | FEMDNN512G-C9C76 | 1024Gb QLC x4 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  | Notez &#42;1 |
| FORESEE | FEMJNM032G-58C29 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRE032G-D8A43 | 128Gb MLCx2 | 32GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT | Noter &#42;2 |
| FORESEE | FEMDNN064G-C9A61 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  | Noter &#42;2 |
| FORESEE | FEMDNN128G-C9A61 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  | Noter &#42;2 |
| FORESEE | FEMDNN256G-C9A61 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  | Noter &#42;2 |
| FORESEE | FEMDNN128G-C9A92 | 1 To CCM x1 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDNN256G-C9A92 | 1 To CCM x2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDME064G-D8H09 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |  |
| ISOCOM | MEMA016G-M0T00 | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ISOCOM | MEMA032G-M0D01 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ISOCOM | MEMDNN032G-M1S07 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ISOCOM | MEMDNN064G-M1D03 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |

### Source page 18 {#source-page-18}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HIKSEMI | HSEMSBS2S2B32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSBS2D2B64G | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSBS3S2B08G | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDS6S2B32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDS7S2B64G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSES2S2B16G | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDS7D2B128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDS7F2B256G | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDW5D2B128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| HIKSEMI | HSEMTCY2S2B8GG | pSLC | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |
| HIKSEMI | HSEMSCS2F2B128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMTEY2S2B16GG | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| HIKSEMI | HSEMTCY2S2B32GG | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| HIKSEMI | HSEMTCY2D2B64GG | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| HIKSEMI | HSEMSBS4S2B04G | 32GbMLC x 1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC032-N1110 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC064-N1110 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC032-N1510 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC064-N1510 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC128-N1510 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC008-N1110 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HAH11-1280BRAA | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| HOSIN | HAC21-2560BSAC | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| HOSIN | HAC21-64G0BSAC | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HAC10-32G0BRAC | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |

### Source page 19 {#source-page-19}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kingston | EMMC32G-T527 | 64Gb CCM x 4 | 32GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A |  |
| Kingston | EMMC16G-TB28 | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC32G-TA28 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC64G-TA28 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC08G-MB29 | 64GbMLC x 1 | 8GB | 15 nm | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC04G-MK27 | 32GbMLC x 1 | 4GB | 15 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A |  |
| Kingston | EMMC32G-TX29 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A |  |
| Kingston | EMMC64G-TX29 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC128G-TX29 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC16G-TB29 | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC08G-ML36 | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC32G-TJ30 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC128-TA29 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC64G-TJ30 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC64G-TY29 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| Kingston | EMMC128-TY29 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| Kingston | EMMC256-TY29 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| Kingston | EMMC32G-PJ30 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC16G-PJ30 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC128-TM30 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC64G-TM30 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC64G-IY29 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | WT |
| Kingston | EMMC08G-MV36 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC16G-WW28 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | WT |
| Kingston | EMMC08G-WV28 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | WT |
| Kingston | EMMC16G-MW28 | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC04G-MT32 | 32GbMLC x 1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| Kingston | EMMC32G-TS0A | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |

### Source page 20 {#source-page-20}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KOWIN | KAS03111 | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KAS04111 | 32GbMLC x 1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASA6211 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASA7211 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASG5111 | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASC6311 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASD7311 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASH6311 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASJ7311 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASJ8311 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASG511D | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KAS0311D | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASK62T1 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASW7311 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| KOWIN | KASW8311 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| KONSEMI | KS81AAB0 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| KONSEMI | KS81AAC0 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| KONSEMI | KS81AAD0 | 1 To de CCM x 1 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| KONSEMI | KS81AA80 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |

### Source page 21 {#source-page-21}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PHISON | PTE4A0YJ-32GE | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0YJ-64GE | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0YJ-X28E | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PNE5A0YG-08GE | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PSE6A0SL-08GE | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| PHISON | PTE7A0YJ-32GE | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE7A0YJ-64GE | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0TN-64GE | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0TN-X28E | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0TN-X56E | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE7A0YJ-16GE | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4ABTE-X28X | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| PHISON | PSE2A0SL-08GI | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| PHISON | PTE8A0HR-64GE | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| PHISON | PTE8A0HR-X28E | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE8A0HR-X56E | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE7AAMI-32GI | 256Gb CCM x 2 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| PHISON | PTE7ABTO-X56X | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| PHISON | PTE4A0SP-32GE | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0SP-16GE | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE8A0HR-X12E | 512Gb CCM x 8 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| PHISON | PSE2A0SL-08GI | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| PHISON | PTE7ABTO-64GX | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| PHISON | PTE7ABTO-X28X | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | AUTO |
| PHISON | PTE7ABTO-X28A | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | AUTO |
| PHISON | PTE4A0TE-32GE | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0YU-64GE | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| PHISON | PTE4A0TE-16GE | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0YU-32GE | 512Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4ABTE-32GX | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| STOCKAGE DE BASE | CAD04-32G0BRAC | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| STOCKAGE DE BASE | CAD04-64G0BRAC | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |

### Source page 22 {#source-page-22}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SCY | E32GDSAA1ABE00 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E08GDSGF1ABE00 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E16GDH8D1ABE00 | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E32GCYNB1ABE00 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E128BSAA4ABE00 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E128BIB64ABE00 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GDSAA2ABE00 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GCSAF2ABE00 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E32GCSAF1ABE00 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E32GCSAB1ABE00 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GCSAH1ABE00 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E128CYNT2ABE00 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GCYNT1ABE00 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E04GDML31ABE00 | 32GbMLC x 1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GCSAG1ABE00 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E128CSAG2ABE00 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| SCY | E16GCSAB1ABE00 | 128GbMLC x 1 | 16GB | 14 nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E256CSAG4ABE00 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E16GCYNB1ABE00 | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E128GCM7T2ABE00 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| SCY | E64GCM7T1ABE00 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E256CDK52ABE00 | 1 To CCM x 2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| SCY | E64GCH9T1ABE00 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E128CSV81ABE00 | 1 To de CCM x 1 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| SCY | E256CSV82ABE00 | 1 To CCM x 2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A |  |
| SCY | E128CYNE2ABE00 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| SCY | E512CSV84ABE00 | 1 To CCM x 4 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| SCY | E64GCYNE1ABE00 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| SMI | SM662PACBE | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SMI | SM662PBEBFSTV303 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SMI | SM662PBDBFSTV303 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SMI | SM662PBB-C6V | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SMI | SM662PE8-C4V | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |
| SMI | SM662PEA-C4V | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |

### Source page 23 {#source-page-23}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SiliciumGo | SGM8000C-S27B8G | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8000C-S21BAG | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8000C-S03BBG | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | N/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8100C-Y02BBG | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8100C-Y02BCG | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8000C-S03BCG | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8100C-Y02DDG | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8100C-S36BCG | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| SiliciumGo | SGM8100C-S36BDG | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8000C-S30B4G | 32GbMLC x 1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | N/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8005I-S21B8G | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8100C-S32BBG | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8103I-S36BBG | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8000I-S27B8G | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| SiliciumGo | SGM8103J-S36DDG | pMLC | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SiliciumGo | SGM8103I-S36BCG | pMLC | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SiliciumGo | SGM8000I-S27B8G | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| SiliciumGo | SGM8200C-Y18BDG | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| SiliciumGo | SGM8200C-Y18BCG | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8200C-S32BBG | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SiliciumGo | SGM8000J-S21BAG | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | AUTO |
| SiliciumGo | SGM8000J-S21BBG | 128Gb MLCx2 | 32GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | AUTO |
| SiliciumGo | SGM8105I-Y02B8G | pSLC | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| SiliciumGo | SGM8105I-Y02BAG | pSLC | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| SiliciumGo | SGM8002I-S21BAG | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |
| SiliciumGo | SGM8002J-S21BAG | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | AUTO |
| SiliciumGo | SGM8000I-S21DCG | 128Gb MLC x 4 | 64GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| SiliciumGo | SGM8205I-Y18BAG | pSLC | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| SiliciumGo | SGM8200I-Y18BCG | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |

### Source page 24 {#source-page-24}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GOKE | XPA72EA0E-008 | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| GOKE | XPB73EA0E-032 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| GOKE | XPB73EA0E-064 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| GOKE | XPB73EA0E-128 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| GOKE | XSE75EA0E-064 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| GOKE | XSE75EA0E-128 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| GOKE | XPE72EA0I-008 | 64GbMLC x 1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |
| GOKE | XPE76EA0I-008 | 32Gb SLCx2 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |
| GOKE | XPE72EA0I-016 | 64Gb MLCx2 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XSC75EA0E-064 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XSC75EA0E-128 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XPA72EA0I-008 | 64GbMLC x 1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPA72EA0I-016 | 64Gb MLCx2 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF73EA0I-032 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF73EA0I-064 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A | IT |
| XITC | XPF73EA0E-032 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XPF73EA0I-128 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A | IT |
| XITC | XPF73EA0E-064 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XPF73EA0E-128 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XPA76EA0I-008 | 64GbMLC x 1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF79EA0I-032 | 256Gb CCM x 4 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF79EA0I-016 | 256Gb CCM x 2 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF79EA0I-008 | 256Gb CCM x 1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |

### Source page 25 {#source-page-25}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rayson | RS70B32G4Y01F | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Rayson | RS70B08G3S03F | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Artmem | AT70B16G3Y02F | 64Gb MLCx2 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | WT |
| Artmem | AT70B08G3Y02F | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | WT |
| Rayson | RS70B16G4S10F | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Artmem | AT70B32G3S10F | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | WT |
| Rayson | RS70B32G4S10F | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Rayson | RS70B64G4S09F | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Rayson | RS70BT7G4S09F | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Rayson | RS70B32G4S15G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| Rayson | RS70B64G4S16G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| Rayson | RS70BT7G4S16G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| Artmem | AT70B08G3Y02F2 | 64Gb MLCx2 | 8GB | pSLC | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | WT |
| Rayson | RS70B16G4S15G | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Rayson | RS70B64G4M08G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Rayson | RS70BT7G4M08G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| Rayson | RS70BT8G4M08G | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Artmem | AT70B16G3Y06G | pSLC | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |
| Rayson | RS70B64G4M05G | RS70B64G4M0581G | 2Gb CCM | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |

### Source page 26 {#source-page-26}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DBTC | D064G1YTCD-E00 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D032G1YTCD-E00 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D032S0S6CD-E00 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D016S0S2CD-E00 | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D016S0S5CD-E00 | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D016C1YJCD-E00 | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D032A2YJCD-E00 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D016A2YJCD-E00 | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D032C1YJCD-E00 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D064S0S6CD-E00 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D128S0S6CD-E00 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D008A2SACD-E00 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D064P2S5CD-E00 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D128P2S5CD-E00 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| ESMT | FC51L08SFY3A | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| ESMT | FC51J16SJTS1SA | pSLC | 16GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| ESMT | FC51J32SJTS1A | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ESMT | FC51J08SJTS1SA | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| ESMT | FC51J32SJTS2A | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| ESSENCORE | ENEAGQ8BE1MR-H9 | 128GbMLC x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| ESSENCORE | ENECGQ8BE1MR-HL | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ESSENCORE | ENEDGQ8BE7MR-HL | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Exascender | ESEMSA032GYBG | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |

### Source page 27 {#source-page-27}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques | Remarques supplémentaires |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EOREX | EMMF5BB-008GC | 3D TLCx1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | - | HS200 | EOL |
| EOREX | EMMF5BB-016GC | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | - | HS200 | EOL |
| EOREX | EMMF5BA-032GC | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | - | HS200 | EOL |
| Étron | EM74M08LVAGA-H | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| Étron | EM74K08LVAGA-H | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| Vertliant | 85VM1016T-T-W-B1YE | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| Vertliant | 85VM1032C-M-I-BZYE | 128Gb MLCx2 | 32GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| Vertliant | 85VM1032T-T-W-B1YE | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| GStar | GSE51BMS8GL | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| GStar | GSE5ABTS16GX | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| GStar | GSE5ABTS32GX | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| ISSI | IS21ES16G-JCLI | 128GbMLC x 1 | 16GB | 2D | 5.0 | 11.5 x 13 | S/A | T/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| ISSI | IS21ES08GA-JCLI | 64GbMLC x 1 | 8GB | 2D | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  | EOL |
| ISSI | IS22TF128G-JCLA(1 / 2) | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |  |
| ISSI | IS21TF32G-JCLI | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| ISSI | IS22EF16G-JCLA2 | 64Gb MLCx2 | 16GB | 2D | 5.1 | 11.5 x 13 | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | AUTO |  |
| ISSI | IS21EF04GP-JCLI | 64GbMLC x 1 | 4GB | pSLC | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| ISSI | IS21EF16G-JCLI | 64Gb MLCx2 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| ISSI | IS21EF08G-JCLI | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| JSC | MC08AUA2ASAEA | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| JSC | MC04AUM1ASAEA | 32GbMLC x 1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| JSC | MC08AUM1ASAEA | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |

### Source page 28 {#source-page-28}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kimtigo | KM310MY1032GxA | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| Kimtigo | KM3MA5032G-A00W | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Kimtigo | KM3MA6064G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Kimtigo | KM3MA6128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| MasonSemi | NPE1A051-032G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| MasonSemi | NPE1A021-064G | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| MasonSemi | NPE1A021-128G | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| MasonSemi | NPE1A091-128G | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| MasonSemi | NPE1A091-256G | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| MasonSemi | NPE1A051-064G | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| MasonSemi | NPE1A051-128G | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| MasonSemi | NPE1A0A1-032G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| MasonSemi | NPE1A111-064G | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| Métorage | MIE3032CH7CC | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Métorage | MIE3064CH7CC | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Métorage | MPE3008EH7CC | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| Métorage | MIE3128CH7CC | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Métorage | MWE3032CH7CC | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Métorage | MWE3064CH7CC | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| Métorage | MPE3016EH7CC | 64Gb MLCx2 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| Métorage | MWE3016CH7 | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Métorage | MWE3128CH7 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| Métorage | MA33256CWG | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| MMY | MME2720G1IA37UB | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| MMY | MME2720H1IA37UB | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| MMY | MME5001G1DH07DA | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| MMY | MME5001G1SH07DA | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |

### Source page 29 {#source-page-29}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques | Remarques supplémentaires |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MXIC | MX52LM08A11XV | 32Gb MLCx2 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| MXIC | MX52LM04A11XV | 32GbMLC x 1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| MXIC | MX52LM08A11XV | 32Gb MLCx2 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| NanoPuits | NW-EM064G-S06M0 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| NanoPuits | NW-EM008G-S09D1 | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| NanoPuits | NW-EM128G-S06M0 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| NanoPuits | NW-EM032G-S05M0 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| Netac | NE8GSFY1SBAC-MN00 | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| Netac | NEBGS6S2SBAC-MN00 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| Netac | NECGS6S2SBAC-MN00 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| Cielhaut | S40FC004C1B1C00000 | 32GbMLC x 1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| Cielhaut | S40FC004C1B1I00000 | 32GbMLC x 1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| Cielhaut | S40FC008C3B1I00000 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| Cielhaut | S40FC016C3B1I00000 | 128GbMLC x 1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V | IT |
| SINKER | EMC032TYD-X1PWA | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| SWISSBIT | EM256GB1ED118H111 | 256Gb CCM x 8 | 256GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| TOPDISK | A121-16G | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| TOPDISK | A132-32G | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |

### Source page 30 {#source-page-30}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UDSTORE | UEMDGS23T0 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMCGS23T0 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMBG104T10-A0S5 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEM8G124M10-A0S5 | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMAGS23S0 | 128Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMBGS23T0 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMEG101T10-A0S5 | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMCG101T10-A0S5 | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMFGS03S0A | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMDGS03S0A | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMCGS03S0A | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMBG101T10-A0S5 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMEG105T10-A8S5 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEM8G124M10-A0W5DT | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| TWSC | TEMBG104T10-A0W5DT | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| TWSC | TEMCG102T10-A0S5 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMEG102T10-A0S5 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMAGB09T11-A0W5DP | pSLC | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| TWSC | TEMFG105T10-A0S5 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMBG101T30-A0S5 | 512Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMAG104T10-A0S5 | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMCG101T30-A0S5 | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMEG101T30-A0S5 | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMFG101T30-A0S5 | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| UNIC | UNMEN05GC1C31AS | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| UNIC | UNMEN06GC2C31AS | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| UNIC | UNMEN07GC4C31BS | 256Gb CCM x 4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |

### Source page 31 {#source-page-31}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mémoire syndicale | RETMHSK64GSBB | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| XINCUN | XC08MAAJ-NT | 64GbMLC x 1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| XINCUN | XC32MAAJ-NTS | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG16GA4YJECGA | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG16GA3MIEIGA | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| XTX | XT28EG08GA1SLECGA | 64GbMLC x 1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG32GA4YJECGA | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG64GA2TNECGA | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG32GA3MIEIGA | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| XTX | XT28EG64GA2YUECGA | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG32GA2YUECGA | 512Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |

### Source page 32 {#source-page-32}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | Taille du paquet (mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| YOTTAWIN | DYE032GFTC1 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| YOTTAWIN | DYE064GFTI | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| YOTTAWIN | DYE128GFTI | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSAG2PX-BC | 128GbMLC x 1 | 16GB | 3D | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSBG6PX-AE | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSAG6PX-AE | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSCG6PX-AE | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSDG6PX-AE | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSCG6PX-AJ | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSAG6PE-AE | 256Gb CCM x 1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| YXSC | YXSBG6PE-AE | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| YXSC | YXSCG6PE-AJ | 256Gb CCM x 2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSEG6PX-AK | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSDG6PX-AK | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSCG6PX-AK | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSCG6PE-AK | 512Gb CCM x 1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| YXSC | YXSDG6PE-AK | 512Gb CCM x 2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| YXSC | YXSEG6PE-AK | 512Gb CCM x 4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| ZBIT | ZBEM32G03RIF1 | 256Gb CCM x 1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |

## Références officielles {#official-references}

[Rockchip Redmine](https://redmine.rock-chips.com/documents/50)

Certaines ressources Redmine nécessitent un compte autorisé. Cette édition est basée sur la version fournie et ne prétend pas qu'il s'agit de la dernière version.

{% endraw %}
