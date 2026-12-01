---
title: 'Rockchip UFS Liste de fournisseurs approuvée : RK3576 Référence de sélection d''appareils'
description: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
translation_key: 030-rockchip-ufs-avl
slug: 030-rockchip-ufs-avl
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- Rockchip
- AVL
- ufs
- matériel
keywords: 'Rockchip UFS Liste de fournisseurs approuvée : RK3576 Référence de sélection d''appareils, ArmSoM, BSP'
excerpt: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip UFS Liste de fournisseurs approuvée : RK3576 Référence de sélection d'appareils

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

Il s'agit d'une référence de sélection de composants au niveau de la plateforme pour les projets ArmSoM, et non d'une liste de pièces interchangeables vérifiées sur chaque tableau ArmSoM. Pour Sige7 (RK3588) et CM5 (RK3576), consultez la colonne SoC exacte, schématique, BOM peuplé, paquet, rails électriques et révision de carte. L'intégrité des signaux au niveau de la carte et la validation de la production demeurent nécessaires. La source ne spécifie pas une version universelle SDK/BSP ou noyau; correspond à votre BSP, firmware de démarrage et pilotes libérés, et obéit aux notes spécifiques à la partie. Aucun essai matériel n'a été effectué pour cet article; les états sources et les exemples ne sont pas des mesures ArmSoM.

Cette liste UFS contient une colonne RK3576 seulement. CM5 utilise RK3576, mais son stockage embarqué documenté est eMMC; la liste ne crée pas une interface UFS utilisable sur le support CM5 ou UFS sur les cartes RK3588. Traitez-la comme une référence pour le matériel RK3576 personnalisé jusqu'à ce que le support schématique et BSP soient vérifiés.

Source : `Rockchip_UFS_Approved_Vendor_List_Ver1.04.pdf`, V1.04.

Les fichiers fournis dans les dossiers chinois et anglais sont identiques en octets et principalement en anglais. Les trois éditions utilisent les mêmes figures originales ; il n'y a pas de chiffres distincts en langue chinoise. Le texte de couverture/juridique et l’historique des révisions sont omis. Les notes techniques de bas de page sont conservées.

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7) · [ArmSoM CM5](https://docs.armsom.org/armsom-cm5) · [Notes de rédaction](/docs/rockchip-avl-ufs/EDITORIAL-NOTES.md)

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

### Source page 4 {#source-page-4}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KIOXIA | THGJFGT2T85BAB5 | 512Gb CCM x 8 | 512GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -40/105 | T/A | AUTO |
| KIOXIA | THGJFGT1T45BAB8 | 512Gb CCM x 4 | 256GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -40/105 | T/A | AUTO |
| KIOXIA | THGJFGT0T25BAB8 | 512Gb CCM x 2 | 128GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -40/105 | T/A | AUTO |
| KIOXIA | THGJFGG9T15BAB8 | 512Gb CCM x 1 | 64GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -40/105 | T/A | AUTO |
| KIOXIA | THGJFGT1E45BAIL | 512Gb CCM x 4 | 256GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -25/85 | T/A |  |
| KIOXIA | THGJFGT2T85BAIR | 512Gb CCM x 8 | 512GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -25/85 | T/A |  |

### Source page 5 {#source-page-5}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MICRON | MTFC64GAZAOTD-AIT | 256Gb CCM x 2 | 64GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| MICRON | MTFC128GAZAOTD-AIT | 256Gb CCM x 4 | 128GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| MICRON | MTFC256GAZAOTD-AIT | 256Gb CCM x 8 | 256GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| MICRON | MTFC128GBCAVHF-WT | 512Gb CCM x 2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| MICRON | MTFC128GBCAVTC-AAT | 512Gb CCM x 2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| MICRON | MTFC256GBCAVTC-AAT | 512Gb CCM x 4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| MICRON | MTFC256GBEAXHF-WT | 512Gb CCM x 4 | 256GB | 3D | 4.0 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| MICRON | MTFC128GBCAYAL-AAT | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| MICRON | MTFC256GBCAYAL-AAT | 512Gb CCM x 4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |

### Source page 6 {#source-page-6}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SAMSUNG | KLUDG4UHGC-B0E1 | 512Gb CCM x 2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| SAMSUNG | KLUCG2U1DC-B0F1 | 512Gb CCM x 1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| SAMSUNG | KLUDG2R1DE-B0F1 | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| SAMSUNG | KLUEG4R1DE-B0F1 | 512Gb CCM x 4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| SAMSUNG | KLUCG4J1ZD-C0CQ | 128Gb MLC x 4 | 64GB | 2D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| SAMSUNG | KLUDG8J1ZD-C0CQ | 128Gb MLCx8 | 128GB | 2D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| SAMSUNG | KLUDG4UHYB-B0EQ | 256Gb CCM x 4 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| SAMSUNG | KLUEG8UHYB-B0EQ | 256Gb CCM 8 4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| SAMSUNG | KLUCG1R1JF-C0F1 | 512Gb CCM x 1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| SAMSUNG | KLUDG2R1JF-C0F1 | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| SAMSUNG | KLUEG2N1JB-C0F1 | 1 To CCM x 2 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| SAMSUNG | KLUFG4N1JB-C0F1 | 1 To CCM x 4 | 512GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| SAMSUNG | KLUDG2R1VF-B0FQ | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A | AUTO |
| SAMSUNG | KLUCG1R1VF-B0FQ | 512Gb CCM x 1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A | AUTO |
| SAMSUNG | KLUBG1R1VF-B0FQ | 512Gb CCM x 1 | 32GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A | AUTO |

### Source page 7 {#source-page-7}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WD | SDINFDQ6-256G-ZA | 512Gb CCM x 4 | 256GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -45/85 | T/A | AUTO |

### Source page 8 {#source-page-8}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| YMTC | YMUS8B4TF1D1C1 | 512Gb CCM x 2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | D/A |  |
| YMTC | YMUS9B4TF2D1C1 | 512Gb CCM x 4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| YMTC | YMUSAB4TF3D1C1 | 512Gb CCM x 8 | 512GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| YMTC | YMUS7B2TE1A2C1 | 512Gb CCM x 1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| YMTC | YMUS8B2TE2A2C1 | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| YMTC | YMUS9B2TE3A2C1 | 512Gb CCM x 4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| YMTC | YMUS8B5TH1A1C1 | 1 To de CCM x 1 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| YMTC | YMUS9B5TH2A1C1 | 1 To CCM x 2 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| YMTC | YMUSAB5TH3A1C1 | 1 To CCM x 4 | 512GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### Source page 9 {#source-page-9}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BIWIN | BWU3AKC26C128G | 512Gb CCM x 2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| BIWIN | BWU3AKC46C256G | 512Gb CCM x 4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| BIWIN | BWU2A0526B128G | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| BIWIN | BWU2A0516B064G | 512Gb CCM x 1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### Source page 10 {#source-page-10}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FORESEE | FEUDME064G-B8A19 | 512Gb CCM x 1 | 64GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| FORESEE | FEUDME128G-B8A19 | 512Gb CCM x 2 | 128GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| FORESEE | FEUDME256G-C8H09 | 512Gb CCM x 4 | 256GB | 3D | 3.1 | 2.5 | 1.2 |  | -40/105 | T/A | AUTO |
| FORESEE | FEUDNN064G-C2G07 | 512Gb CCM x 1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| FORESEE | FEUDNN128G-C2G07 | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| FORESEE | FEUDNN256G-C2G07 | 512Gb CCM x 4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| FORESEE | FEUDNN512G-C2G07 | 512Gb CCM x 8 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### Source page 11 {#source-page-11}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HOSIN | HBE3-1280CHAA | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### Source page 12 {#source-page-12}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kingston | UFS256-CY14 | 512Gb CCM x 4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| Kingston | UFS128-CY14 | 512Gb CCM x 2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| Kingston | UFS256-TY7B | 512Gb CCM x 4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| Kingston | UFS128-TY7B | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### Source page 13 {#source-page-13}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PHISON | PSUF22H17-B064SS | 512Gb CCM x 1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| PHISON | PSUF22H17-B128SS | 512Gb CCM x 2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| PHISON | PSUF22H17-B256SS | 512Gb CCM x 4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### Source page 14 {#source-page-14}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SMI | SM671PBD-C8V | 1 To de CCM x 1 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| SMI | SM671PBE-C8V | 1 To CCM x 2 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| SMI | SM671PBF-C8V | 1 To CCM x 4 | 512GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |

### Source page 15 {#source-page-15}

| Fabricant | Numéro de pièce | Taille de l'appareil (bits) | Taille en octets | Processus | Version | VCC（V） | VCCQ（V） | VCCQ2 （V） | Température (°C) | RK3576 | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rayson | RS80A64G4M05B | 512Gb CCM x 1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

## Références officielles {#official-references}

[Rockchip Redmine](https://redmine.rock-chips.com/documents/50)

Certaines ressources Redmine nécessitent un compte autorisé. Cette édition est basée sur la version fournie et ne prétend pas qu'il s'agit de la dernière version.

{% endraw %}
