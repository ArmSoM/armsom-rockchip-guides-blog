---
title: 'Rockchip RGA IM2D API: capacités matérielles, interfaces et exemples'
description: 'API Rockchip RGA IM2D : capacités matérielles, interfaces et exemples — V2.2.7.'
translation_key: 129-rockchip-rga-im2d-api
slug: 129-rockchip-rga-im2d-api
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- RGA
- IM2D
- librga
excerpt: 'API Rockchip RGA IM2D : capacités matérielles, interfaces et exemples — V2.2.7.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Compléter les chapitres techniques de l'API RGA IM2D V2.2.7 (82 pages en chinois et 79 en anglais). Cette référence de plate-forme ArmSoM nécessite de vérifier la version SoC RGA, SDK/BSP, les contraintes de pilote librga/kernel et de mémoire/format correspondantes. Le soutien universel sur les panneaux ArmSoM n'est pas implicite. Aucune version du noyau n'est spécifiée; le chapitre 2 donne la compatibilité du pilote. Aucune validation matérielle ArmSoM n'a été effectuée. Les valeurs de performance sont des références théoriques du fournisseur; les exemples et les journaux ne sont pas des mesures ArmSoM.

> Les numéros de source retenus : impyramind/impyramid et les différences d'orthographe d'imfilp/imflip; imcvtcolorTask prose dit traduction; §5.3.12 indique par défaut IM_ALPHA_BLEND_DST alors que §3.15 par défaut à SRC_OVER; la table OSD map interne/externe guidance to EXTERNAL/INTERNAL, apparemment opposé aux noms. Les orthographes originales, RK_FORMA_A8, RK1103B et RK1108 nécessitent une vérification SDK. La table matérielle est coupée à droite : le texte visible RGA3 3 (par... est conservé sans deviner son suffixe.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip librga](https://github.com/airockchip/librga)

## 1. Aperçu général {#1-overview}

RGA (Raster Graphic Acceleration Unit) est un accélérateur de matériel 2D indépendant pour des opérations communes telles que le dessin point/ligne, l'échelle d'image, la rotation, le mélange bitBlt et l'alpha.

### 1.1 Spécifications de conception {#11-design-specifications}

| Version | Nom de code | Puce | Source min | Source max | Destination min | Destination max | Fonction | Pixels/Cycle |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RGA1 | Pagani | RK3066 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/2 ~ 8 échelle Alpha mélange Couleur clé ROP IMMU(32bit) | 1 |
| RGA1 | Jaguar Plus | RK3188 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/2 ~ 8 échelle Alpha mélange Couleur clé ROP IMMU(32bit) | 1 |
| RGA1 | Oignons | RK2926/2928 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/2 ~ 8 échelle Alpha mélange Couleur clé ROP IMMU(32bit) | 1 |
| RGA1 | Coccinelles Plus | RK3026/3028 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/2 ~ 8 échelle Alpha mélange Couleur clé ROP IMMU(32bit) | 1 |
| RGA1_plus | Audi | RK3128 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 Rotation X/Y Mirror Crop 1/2 ~ 8 échelle Alpha mélange Couleur clé Couleur remplissage palette de couleurs IOMMU(32bit) | 1 |
| RGA1_plus | Granit | Sofia 3gr | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 Rotation X/Y Mirror Crop 1/2 ~ 8 échelle Alpha mélange Couleur clé Couleur remplissage palette de couleurs IOMMU(32bit) | 1 |
| RGA2 | Lincoln | RK3288/3288w | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à l'échelle (bi-linéaire/bi-cubis) échelle de réduction(moyenne) Alpha mélange Couleur clé Remplissage de couleur palette de couleurs ROP IOMMU(32bit) | 2 |
| RGA2 | Capricorne | RK3190 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à l'échelle (bi-linéaire/bi-cubis) échelle de réduction(moyenne) Alpha mélange Couleur clé Remplissage de couleur palette de couleurs ROP IOMMU(32bit) | 2 |
| RGA2- Lite0 | Maybach | RK3368 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/8~8 échelle échelle de mise à l'échelle (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé Remplissage de couleur palette de couleurs ROP IOMMU(32bit) | 2 |
| RGA2- Lite0 | BMW | RK3366 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/8~8 échelle échelle de mise à l'échelle (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé Remplissage de couleur palette de couleurs ROP IOMMU(32bit) | 2 |

| Version | Nom de code | Puce | Source min | Source max | Destination min | Destination max | Fonction | Pixels/Cycle |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RGA2- Lite1 | Benz | RK3228 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/8 ~ 8 échelle échelle de mise à niveau (bi-linéaire/bi-cubique) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage Couleur palette IMMU(32bit) | 2 |
| RGA2- Lite1 | Infiniti | RK3228H | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/8 ~ 8 échelle échelle de mise à niveau (bi-linéaire/bi-cubique) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage Couleur palette IMMU(32bit) | 2 |
| RGA2- Lite1 | Gémeaux | RK3326 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/8 ~ 8 échelle échelle de mise à niveau (bi-linéaire/bi-cubique) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage Couleur palette IMMU(32bit) | 2 |
| RGA2- Lite1 | Lion | RK1808 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/8 ~ 8 échelle échelle de mise à niveau (bi-linéaire/bi-cubique) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage Couleur palette IMMU(32bit) | 2 |
| RGA2-Lite2 | Balance | RK3506 | 2x2 | 1280x8192 | 2x2 | 1280x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à niveau (bi-linéaire/bi-cubique) échelle de réduction(moyenne) Alpha mélange Couleur clé Remplissage de couleur Palette de couleur | 2 |
| RGA2- Lite3 | Pather | RK1103B | 2x2 | 2880x8192 | 2x2 | 2880x8192 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/16~16 échelle échelle (bi-linéaire) échelle-baisse (bi-linéaire/moyenne) Remplissage de couleur | 2 |
| RGA2- Améliorer | Mclaren | RK3399 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à niveau (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage palette de couleurs ROP(NA pour RV1108/RV1109/RK3566) NN quantize(NA pour RK3399/RV1108) osd (seulement RV1106/RV1103/RK3562/RK3528) mosaïque(seulement RV1106/RV1103/RK3562/RK3528) IOMMU(32bit, RK3528/RK3562is 40bit,NA pour RV1106/1103) | 2 |
| RGA2- Améliorer | Mercure | RK1108 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à niveau (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage palette de couleurs ROP(NA pour RV1108/RV1109/RK3566) NN quantize(NA pour RK3399/RV1108) osd (seulement RV1106/RV1103/RK3562/RK3528) mosaïque(seulement RV1106/RV1103/RK3562/RK3528) IOMMU(32bit, RK3528/RK3562is 40bit,NA pour RV1106/1103) | 2 |
| RGA2- Améliorer | Puma | RV1126/RV1109 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à niveau (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage palette de couleurs ROP(NA pour RV1108/RV1109/RK3566) NN quantize(NA pour RK3399/RV1108) osd (seulement RV1106/RV1103/RK3562/RK3528) mosaïque(seulement RV1106/RV1103/RK3562/RK3528) IOMMU(32bit, RK3528/RK3562is 40bit,NA pour RV1106/1103) | 2 |
| RGA2- Améliorer | skylarkV2 | RK3566/RK3568 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à niveau (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage palette de couleurs ROP(NA pour RV1108/RV1109/RK3566) NN quantize(NA pour RK3399/RV1108) osd (seulement RV1106/RV1103/RK3562/RK3528) mosaïque(seulement RV1106/RV1103/RK3562/RK3528) IOMMU(32bit, RK3528/RK3562is 40bit,NA pour RV1106/1103) | 2 |
| RGA2- Améliorer | Orion | RK3588 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à niveau (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage palette de couleurs ROP(NA pour RV1108/RV1109/RK3566) NN quantize(NA pour RK3399/RV1108) osd (seulement RV1106/RV1103/RK3562/RK3528) mosaïque(seulement RV1106/RV1103/RK3562/RK3528) IOMMU(32bit, RK3528/RK3562is 40bit,NA pour RV1106/1103) | 2 |
| RGA2- Améliorer | La loutre | RV1106/1103 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à niveau (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage palette de couleurs ROP(NA pour RV1108/RV1109/RK3566) NN quantize(NA pour RK3399/RV1108) osd (seulement RV1106/RV1103/RK3562/RK3528) mosaïque(seulement RV1106/RV1103/RK3562/RK3528) IOMMU(32bit, RK3528/RK3562is 40bit,NA pour RV1106/1103) | 2 |
| RGA2- Améliorer | Bull | RK3528 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à niveau (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage palette de couleurs ROP(NA pour RV1108/RV1109/RK3566) NN quantize(NA pour RK3399/RV1108) osd (seulement RV1106/RV1103/RK3562/RK3528) mosaïque(seulement RV1106/RV1103/RK3562/RK3528) IOMMU(32bit, RK3528/RK3562is 40bit,NA pour RV1106/1103) | 2 |
| RGA2- Améliorer | Buse | RK3562 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à niveau (bi-linéaire/bi-cubis) échelle de réduction (moyenne) Alpha mélange Couleur clé remplissage palette de couleurs ROP(NA pour RV1108/RV1109/RK3566) NN quantize(NA pour RK3399/RV1108) osd (seulement RV1106/RV1103/RK3562/RK3528) mosaïque(seulement RV1106/RV1103/RK3562/RK3528) IOMMU(32bit, RK3528/RK3562is 40bit,NA pour RV1106/1103) | 2 |

| Version | Nom de code | Puce | Source min | Source max | Destination min | Destination max | Fonction | Pixels/Cycle |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RGA2-Pro | Héron | RK3576 | 2x2 | 8192x8192 | 2x2 | 8192x8192 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à l'échelle (bi-linéaire/bi-cubique) échelle de réduction (bi-linéaire/moyenne) Alpha mélange Couleur clé remplissage Couleur palette ROP osd mosaïque(seulement RK3576) ARGB5551 alpha bit carte rkfbc64x4 entrée(seulement RK3576) afbc32x8 entrée(mode fractionné, Seulement RK3576) carrelage4x4(RV1126B seulement entrée) IMMU(40bit) | 2 |
| RGA2-Pro | Cygne | RV1126B | 2x2 | 8192x8192 | 2x2 | 8192x8192 | 90/180/270 Rotation X/Y Mirror Crop 1/16~16 échelle échelle de mise à l'échelle (bi-linéaire/bi-cubique) échelle de réduction (bi-linéaire/moyenne) Alpha mélange Couleur clé remplissage Couleur palette ROP osd mosaïque(seulement RK3576) ARGB5551 alpha bit carte rkfbc64x4 entrée(seulement RK3576) afbc32x8 entrée(mode fractionné, Seulement RK3576) carrelage4x4(RV1126B seulement entrée) IMMU(40bit) | 2 |
| RGA3 | Orion | RK3588 | 68x2 | 8176x8176 | 68x2 | 8128x8128 | 90/180/270 Rotation X/Y Rétroviseur Crop 1/8 ~ 8 échelle échelle (bi-cubique) échelle à bas (moyenne) Alpha mélange Clé de couleur afbc16x16 IOMMU(40bit) | 3 (par papa...; 2 (échelle) |

Remarque :

1) Les pixels traités par cycle d'horloge sont des valeurs théoriques. La performance réelle dépend de la bande passante, de la fréquence matérielle et d'autres facteurs; le tableau est uniquement pour référence.

2) Outre les limites minimales de résolution d'entrée, x, y, la largeur et la hauteur du rectangle d'opération réel sur chaque canal doivent être au moins 2.

3) L'adresse RGA est liée à la largeur de l'adresse IOMMU. Par exemple, RGA avec une OIMMU 32 bits peut traiter la mémoire physique uniquement dans la plage 0–4G.

### 1.2 Formats d'image pris en charge {#12-supported-image-formats}

Conversion au format pixel: BT.601/BT.709/BT.2020 (BT.2020 seulement sur RGA3). Opération de la Dither.

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA1 | Pagani | RK3066 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_BPP1 RK_FORMAT_BPP2 RK_FORMAT_BPP4 RK_FORMAT_BPP8 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP (seulement pour Blur/sharpness) RK_FORMAT_YCrCb_420_SP (seulement pour Blur/sharpness) RK_FORMAT_YCbCr_422_SP (seulement pour Blur/sharpness) RK_FORMAT_YCrCb_422_SP (seulement pour Blur/sharpness) RK_FORMAT_YCbCr_420_P (seulement pour Blur/sharpness) RK_FORMAT_YCrCb_420_P (seulement pour Flou/sharpness) RK_FORMAT_YCbCr_422_P (uniquement pour le Blur/sharpness) RK_FORMAT_YCrCb_422_P (uniquement pour le Blur/sharpness) |
|  | Jaguar Plus | RK3188 |  |  |
|  | Oignons | RK2926/2928 |  |  |
|  | Coccinelles Plus | RK3026/3028 |  |  |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA1_plus | Audi | RK3128 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_BPP1 RK_FORMAT_BPP2 RK_FORMAT_BPP4 RK_FORMAT_BPP8 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP (uniquement pour Bitblt normal sans alpha) RK_FORMAT_YCrCb_420_SP (uniquement pour Bitblt normal sans alpha) RK_FORMAT_YCbCr_422_SP (uniquement pour Bitblt normal sans alpha) RK_FORMAT_YCrCb_422_SP (uniquement pour Bitblt normal sans alpha) RK_FORMAT_YCbCr_420_P (uniquement pour Bitblt normal sans alpha) RK_FORMAT_YCrCb_420_P (seulement pour Bitblt normal sans alpha) RK_FORMAT_YCbCr_422_P (seulement pour Bitblt normal sans alpha) RK_FORMAT_YCrCb_422_P (seulement pour Bitblt normal sans alpha) |
|  | Granit | Sofia 3gr |  |  |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA2 | Lincoln | RK3288/3288w | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_BPP1 (seulement pour la palette de couleurs) RK_FORMAT_BPP2 (seulement pour la palette de couleurs) RK_FORMAT_BPP4 (seulement pour la palette de couleurs) palette de couleurs) RK_FORMAT_BPP8 (seulement pour la palette de couleurs) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P |
|  | Capricorne | RK3190 |  |  |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA2-Lite0 | Maybach | RK3368 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_BPP1 (seulement pour la palette de couleurs) RK_FORMAT_BPP2 (seulement pour la palette de couleurs) RK_FORMAT_BPP4 (seulement pour la palette de couleurs) palette de couleurs) RK_FORMAT_BPP8 (seulement pour la palette de couleurs) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P |
|  | BMW | RK3366 |  |  |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA2-Lite1 | Benz | RK3228 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_RGBA_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMAT_BPP1 (seulement pour la palette de couleurs) RK_FORMAT_BPP2 (seulement pour la palette de couleurs) RK_FORMAT_BPP4 (seulement pour la palette de couleurs) RK_FORMAT_BPP8 (seulement pour la palette de couleurs) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P |
|  | Infiniti | RK3228H |  |  |
|  | Gémeaux | RK3326 |  |  |
|  | Lion | RK1808 |  |  |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA2-Lite2 | Balance | RK3506 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMAT_A8 RK_FORMAT_BPP1 (seulement pour la palette de couleurs) RK_FORMAT_BPP2 (seulement pour la palette de couleurs) RK_FORMAT_BPP4 (seulement pour la palette de couleurs) RK_FORMAT_BPP8 (seulement pour la palette de couleurs) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_Y4 |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA2-Lite2 | Pather | RV1103B | RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 | RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA2- Améliorer | Mclaren | RK3399 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMAT_BPP1 (seulement pour la palette de couleurs) RK_FORMAT_BPP2 (seulement pour la palette de couleurs) RK_FORMAT_BPP4 (seulement pour la palette de couleurs) RK_FORMAT_BPP8 (seulement pour la palette de couleurs) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 |
|  | Mercure | RK1108 |  |  |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
|  | Puma | RV1126/ RV1109 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMAT_BPP1 (seulement pour la palette de couleurs) RK_FORMAT_BPP2 (seulement pour la palette de couleurs) RK_FORMAT_BPP4 (seulement pour la palette de couleurs) RK_FORMAT_BPP8 (seulement pour la palette de couleurs) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_Y4 |
|  | skylarkV2 | RK3566/RK3568 |  |  |
|  | Orion | RK3588 |  |  |
|  |  |  |  |  |
|  | La loutre | RV1106/1103 |  |  |
|  | Bull | RK3528 |  |  |
|  | Buse | RK3562 |  |  |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA2-Pro | Héron | RK3576 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_444_SP RK_FORMAT_YCrCb_444_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMA_A8 (uniquement src pour le mélange alpha) RK_FORMAT_BPP1 (uniquement pour la palette de couleurs) RK_FORMAT_BPP2 (uniquement pour la palette de couleurs) RK_FORMAT_BPP4 (uniquement pour la palette de couleurs) palette de couleurs) RK_FORMAT_BPP8 (seulement pour la palette de couleurs) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_444_SP RK_FORMAT_YCrCb_444_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_Y4 (seulement RK3576) RK_FORMAT_Y8 (seulement RK3576) |
|  | Cygne | RV1126B |  |  |

| Version | Nom de code | Puce | Format des données d'entrée | Format des données de sortie |
| --- | --- | --- | --- | --- |
| RGA3 | Orion | RK3588 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B |

Remarque :

1) RK_FORMAT_YCbCr_400 utilise uniquement le canal Y de YUV, généralement pour 256 niveaux de gris (2^8). Comme il s'agit d'un format YUV, vérifiez le réglage de l'espace de couleur lors de la conversion RGB/YUV. Pour une image à échelle de gris de 256 niveaux complète, configurez toute la gamme pendant la conversion.

2) RK_FORMAT_Y4 utilise seulement le canal Y de YUV et le dithère à 4 bits, généralement pour 16 (2^4) niveaux de gris. Les mêmes précautions d'espace de couleur que RK_FORMAT_YCbCr_400 s'appliquent. RK_FORMAT_Y8 est similaire à RK_FORMAT_Y4 et possède également seulement 4 bits valides : les quatre bits supérieurs portent des données valides, tandis que les quatre bits inférieurs sont invalides.

### 1.3 Alignement du format image {#13-image-format-alignment}

| Version | Byte_stride | Formater | Alignement |
| --- | --- | --- | --- |
| RGA1 RGA1-Plus | 4 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 | Pas de condition d'alignement pour la largeur de la voie. |
|  |  | RK_FORMAT_RGBA_4444 RK_FORMAT_BGRA_4444 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_RGBA_5551 RK_FORMAT_BGRA_5551 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 | La largeur de la marche doit être alignée sur 2. |
|  |  | RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 | La largeur de la voie doit être alignée sur 4. |
|  |  | RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P | largeur de la marche doit être alignée sur 4; x_offset, y_offset, largeur, hauteur, hauteur de la marche doit être alignée sur 2. |

| RGA2 RGA2-Lite0 RGA2-Lite1 RGA2-Lite2 RGA2-Lite3 RGA2- Améliorer RGA2-Pro | 4 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 | Pas de condition d'alignement pour la largeur de la voie. |
| --- | --- | --- | --- |
|  |  | RK_FORMAT_RGBA_4444 RK_FORMAT_BGRA_4444 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_RGBA_5551 RK_FORMAT_BGRA_5551 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 | La largeur de la marche doit être alignée sur 2. |
|  |  | RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YUYV_420 RK_FORMAT_YVYU_420 RK_FORMAT_UYVY_420 RK_FORMAT_VYUY_420 | largeur de la marche doit être alignée sur 2; x_offset, y_offset, largeur, hauteur, hauteur de la marche doit être alignée sur 2. |
|  |  | RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_A8 | La largeur de la voie doit être alignée sur 4. |
|  |  | RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_444_SP RK_FORMAT_YCrCb_444_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YCbCr_400 RK_FORMAT_Y4 RK_FORMAT_Y8 | largeur de la marche doit être alignée sur 4; x_offset, y_offset, largeur, hauteur, hauteur de la marche doit être alignée sur 2. |
|  |  | RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B | La largeur du pas doit être alignée sur 16; x_offset, y_offset doit être alignée sur 64; la largeur, la hauteur et la hauteur du pas doivent être alignées sur 2. |

| RGA3 | 16 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 | La largeur de la voie doit être alignée sur 4. |
| --- | --- | --- | --- |
|  |  | RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 | La largeur de la marche doit être alignée sur 8. |
|  |  | RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 | La largeur de la voie doit être alignée sur 8; x_offset, y_offset, largeur, hauteur, hauteur doit être alignée sur 2. |
|  |  | RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 | la largeur de la marche doit être alignée à 16. |
|  |  | RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP | largeur de la marche doit être alignée sur 16; x_offset, y_offset, largeur, hauteur, hauteur de la marche doit être alignée sur 2. |
|  |  | RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B | La largeur de la voie doit être alignée sur 64; x_offset, y_offset doit être alignée sur 4; la largeur, la hauteur, la voie de hauteur doivent être alignées sur 2. |
|  |  | Mode FBC | En plus de l'alignement du format au-dessus : la largeur de la marche, la hauteur de la marche doit être alignée à 16. |
|  |  | Mode TILE8*8 | Outre l'alignement du format au-dessus : largeur, hauteur doit être alignée sur 8 ; largeur du canal d'entrée, hauteur doit être alignée sur 16. |

Remarque :

1) Formule d'alignement: lcm(bpp, byte_stride * 8) / pixel_stride.

2) Lorsqu'une plate-forme contient plusieurs versions matérielles, librga impose les exigences d'alignement les plus strictes pour assurer l'utilisation du matériel.

## 2. Versions {#2-versions}

La bibliothèque de support RGA librga.so met à jour sa version selon des règles qui distinguent les nouvelles fonctionnalités, les modifications de compatibilité et les corrections. Plusieurs méthodes de requête en version aident les développeurs à déterminer si la bibliothèque actuelle convient à leur environnement. Des changements et des différences détaillés sont observés dans CHANGLOG.md à la racine de l'arbre source.

### 2.1 version de l'API librga {#21-librga-api-version}

#### 2.1.1 Règles de format et d'échelonnement de version {#211-version-format-and-increment-rules}

##### 2.1.1.1 Format de la version {#2111-version-format}

```text
major.minor.revision_[build]
```

Exemple :

1.0.0_[0]

##### 2.1.1.2 Règles d'augmentation {#2112-increment-rules}

| Nom | Règle |
| --- | --- |
| majeur | Version majeure : versions incompatibles avec le passé. |
| mineure | Version mineure : ajouts d'API fonctionnelle compatible avec le rétro-réglage. |
| révision | Révision : ajouts fonctionnels compatibles avec le rétro-débit ou corrections de bogues critiques. |
| construire | Version de construction : corrections de bogues compatibles avec l'arrière. |

#### 2.1.2 Interroger la version {#212-querying-the-version}

##### 2.1.2.1 Requête à l'aide de chaînes {#2121-query-using-strings}

Exemple pour 64 bits Android R:

```text
:/# strings vendor/lib64/librga.so |grep rga_api |grep version
rga_api version 1.0.0_[0]
```

##### 2.1.2.2 Sortie du journal {#2122-log-output}

La version est enregistrée la première fois que chaque processus appelle une API RGA.

```text
rockchiprga: rga_api version 1.0.0_[0]
```

##### 2.1.2.3 requête API {#2123-api-query}

L'API suivante interroge la version de code, la version de compilation et la version matérielle RGA. Consultez la section interface application pour plus de détails d'utilisation.

```text
querystring(RGA_VERSION);
```

Format de chaîne :

```text
RGA_api version : v1.0.0_[0]
RGA version : RGA_2_Enhance
```

##### 2.1.2.4 Demande de propriété {#2124-property-query}

Les requêtes de propriété sont prises en charge uniquement sur Android et ne prennent effet qu'après un processus appelé RGA, paramétrant la propriété.

```text
:/# getprop |grep rga
[vendor.rga_api.version]: [1.0.0_[0]]
```

### 2.2 Version du pilote {#22-driver-version}

librga accède au matériel RGA par le pilote. Assurez-vous que la version du pilote est prise en charge par la version librga en cours d'utilisation.

#### 2.2.1 Règles de format de version et d'augmentation {#221-version-format-and-increment-rules}

##### 2.2.1.1 Format de la version {#2211-version-format}

```text
<driver_name>: v major.minor.revision
```

Exemples:

```text
RGA2 Device Driver: v2.1.0
RGA multicore Device Driver: v1.2.23
```

##### 2.2.1.2 Règles d'augmentation {#2212-increment-rules}

| Nom | Règle |
| --- | --- |
| majeur | Version majeure : versions incompatibles avec le passé. |
| mineure | Version mineure : ajouts d'API fonctionnelle compatible avec le rétro-réglage. |
| révision | Révision : ajouts fonctionnels compatibles avec le rétro-débit ou corrections de bogues critiques. |

#### 2.2.2 Interroger la version {#222-querying-the-version}

##### 2.2.2.1 Demande de journal de démarrage {#2221-boot-log-query}

Après le démarrage, l'initialisation du pilote RGA se connecte avec la commande suivante. Certains pilotes précoces n'impriment pas de version, donc cette méthode ne fonctionne que avec certaines versions du pilote.

```text
dmesg |grep rga
```

Exemple :

```text
[ 2.382393] rga3_core0 fdb60000.rga: Adding to iommu group 2
[ 2.382651] rga: rga3_core0, irq = 33, match scheduler
[ 2.383058] rga: rga3_core0 hardware loaded successfully, hw_version:3.0.76831.
[ 2.383121] rga: rga3_core0 probe successfully
[ 2.383687] rga3_core1 fdb70000.rga: Adding to iommu group 3
[ 2.383917] rga: rga3_core1, irq = 34, match scheduler
[ 2.384313] rga: rga3_core1 hardware loaded successfully, hw_version:3.0.76831.
[ 2.384412] rga: rga3_core1 probe successfully
[ 2.384893] rga: rga2, irq = 35, match scheduler
[ 2.385238] rga: rga2 hardware loaded successfully, hw_version:3.2.63318.
[ 2.385257] rga: rga2 probe successfully
[ 2.385455] rga_iommu: IOMMU binding successfully, default mapping core[0x1]
[ 2.385586] rga: Module initialized. v1.2.23
```

Ici v1.2.23 est la version du pilote.

##### 2.2.2.2 Demande de référence {#2222-debug-node-query}

La version peut être interrogée par l'intermédiaire des nœuds de débogueurs du pilote. Si les nœuds ci-dessous sont absents, le pilote en cours d'exécution ne supporte pas cette requête. Pour un noyau construit avec l'option CONFIG_ROCKCHIP_RGA_DEBUG_FS normalement activée :

```text
cat /sys/kernel/debug/rkrga/driver_version
```

Pour un noyau avec ROCKCHIP_RGA_PROC_FS activé :

```text
cat /proc/rkrga/driver_version
```

```text
cat /sys/kernel/debug/rkrga/driver_version
RGA multicore Device Driver: v1.2.23
```

Le pilote de périphérique multicore RGA identifie le nom du pilote et v1.2.23 identifie la version 1.2.23 : le pilote de périphérique multicore RGA actuellement en cours d'exécution (généralement appelé pilote multi_rga).

```text
cat /sys/kernel/debug/rkrga/driver_version
RGA2 Device Driver: v2.1.0
```

RGA2 Device Driver identifie le nom du pilote et v2.1.0 identifie la version 2.1.0 : le pilote de périphérique RGA2 actuellement en cours d'exécution (généralement appelé pilote rga2).

### 2.3 Relations de version {#23-version-relationships}

Avant d'utiliser RGA, vérifiez que l'environnement d'exécution est compatible. Le tableau ci-dessous énumère les relations de version librga/driver communes.

| version librga | pilote correspondant | Support matériel |
| --- | --- | --- |
| Pas de numéro de version | Pilote dans le SDK correspondant | RGA1、RGA2 |
| 1.0.0 ~ 1.3.2 | Pilote de périphérique RGA(kernel - 4.4 ou plus) Pilote de périphérique RGA2 (non-versionné ou v2.1.0) | RGA1、RGA2 |
| &gt; 1.4.0 | Pilote de périphérique multicore RGA(v1.2.0 ou ultérieure) | RGA2、RGA3 |
| &gt; 1.9.0 | Pilote de périphérique RGA(kernel-4.4 ou ultérieur) RGA2 Driver de périphérique (non-versionné et v2.1.0) Pilote de périphérique multicore RGA(v1.2.0 ou ultérieur) | RGA1、RGA2、RGA3 |

## 3. Interfaces d'application {#3-application-interfaces}

La bibliothèque de support RGA est librga.so. Elle configure la structure du tampon d'image rga_info pour effectuer des opérations 2D. Les opérations courantes sont enveloppées dans une API plus conviviale. Caractéristiques : les définitions d'interface suivent les API 2D communes OpenCV/MATLAB pour réduire l'effort d'apprentissage ; la requête RGA rend compte de la version matérielle, des résolutions d'entrée/sortie maximales et des formats pris en charge pour traiter les différences de compatibilité ; avant le traitement, wrapbuffer_T remplit la structure rga_buffer_t avec des informations tampons d'entrée/sortie telles que la résolution et le format ; improcess effectue des opérations composées sélectionnées par des drapeaux d'utilisation prédéfinis ; les opérations qui ne peuvent être terminées en un seul passage peuvent être regroupées en une tâche d'image RGA et soumises ensemble pour exécution séquentielle du pilote.

### 3.1 Aperçu général {#31-overview}

Cette bibliothèque fournit les API suivantes. Le mode asynchrone n'est pris en charge que par l'implémentation C++.

- `querystring`: Query version matérielle et les fonctionnalités prises en charge de la SoC RGA actuelle et de retourner une chaîne.
- `imcheckHeader`: Vérifiez les différences entre l'en-tête actuel et les versions librga.
- `importbuffer_T`: Importer la mémoire externe (dma_fd, adresse virtuelle ou physique) dans le pilote RGA pour un accès rapide au matériel à la mémoire physiquement contiguë ou non.
- `releasebuffer_handle`: Supprimer les références et les mappages des pilotes pour les tampons externes.
- `wrapbuffer_handle`: Enveloppez rapidement un tampon d'image dans rga_buffer_t.
- `imbeginJob` : Créez une tâche de traitement d'image RGA.
- `imendJob`: Soumettre et exécuter une tâche RGA.
- `imcancelJob`: Annuler et supprimer une tâche RGA.
- `imcopy`: Invoke RGA pour une copie rapide de l'image.
- `imcopyTask`: Ajoutez une copie rapide d'image à une tâche d'image RGA.
- `imresize`: Invoke RGA pour une mise à l'échelle rapide de l'image.
- `imresizeTask`: Ajoutez une mise à l'échelle rapide d'image à une tâche d'image RGA.
- `impyramind`: Invoke RGA pour un traitement rapide de l'image-pyramide (orthographe source).
- `imcrop`: Invoke RGA pour le recadrage rapide de l'image.
- `imcropTask`: Ajoutez une recadrage rapide de l'image à une tâche d'image RGA.
- `imtranslate`: Invoke RGA pour une traduction rapide de l'image.
- `imtranslateTask`: Ajoutez une traduction rapide d'image à un travail d'image RGA.
- `imcvtcolor`: Invoke RGA pour une conversion rapide du format image.
- `imcvtcolorTask`: Ajoutez une conversion rapide au format image à un travail d'image RGA.
- `imrotate`: Invoke RGA pour une rotation rapide de l'image.
- `imrotateTask`: Ajoutez une rotation rapide de l'image à un travail d'image RGA.
- `imflip`: Invoke RGA pour un miroir rapide d'image.
- `imflipTask`: Ajoutez une image rapide en miroir à une tâche d'image RGA.
- `imblend`: Invoke RGA pour une composition rapide à deux canaux.
- `imblendTask`: Ajoutez une composition à deux canaux rapide à une tâche d'image RGA.
- `imcomposite`: Invoke RGA pour une composition rapide à trois canaux.
- `imcompositeTask`: Ajoutez une composition à trois canaux rapide à une tâche d'image RGA.

- `imcolorkey`: Invoke RGA pour un traitement rapide des clés de couleur.
- `imcolorkeyTask`: Ajoutez un traitement de touches couleur rapide à une tâche d'image RGA.
- `imosd`: Invoke RGA pour superposition rapide de texte OSD.
- `imosdTask`: Ajouter un superposition de texte OSD rapide à une tâche d'image RGA.
- `imquantize`: Invoke RGA pour le prétraitement rapide NN (quantisation).
- `imquantizeTask`: Ajoutez le prétraitement NN (quantisation) à une tâche d'image RGA.
- `imrop`: Invoke RGA pour des opérations rapides de raster.
- `imropTask`: Ajoutez des opérations de raster rapides à une tâche d'image RGA.
- `imfill`: Invoke RGA pour un remplissage rapide de l'image.
- `imfillTask`: Ajoutez le remplissage rapide d'image à une tâche d'image RGA.
- `imfillArray`: Invoke RGA pour remplir rapidement plusieurs images.
- `imfillTaskArray`: Ajoutez plusieurs images rapides à une tâche d'image RGA.
- `imrectangle`: Invoke RGA pour des bordures rectangulaires uniformes et rapides.
- `imrectangleTask`: Ajoutez des bordures rectangulaires uniformes à une tâche d'image RGA.
- `imrectangleArray`: Invoke RGA pour des bordures rectangulaires uniformes et rapides.
- `imrectangleTaskArray`: Ajoutez rapidement plusieurs bordures rectangulaires uniformes à une tâche d'image RGA.
- `immakeBorder`: Invoke RGA pour les bordures rectangulaires rapides.
- `immosaic`: Invoke RGA pour masquer rapidement la mosaïque.
- `immosaicTask`: Ajoutez un masque en mosaïque rapide à une tâche d'image RGA.
- `immosaicArray`: Invoke RGA pour masquer rapidement la mosaïque.
- `immosaicTaskArray`: Ajoutez un masque en mosaïque rapide à une tâche d'image RGA.
- `improcess`: Invoke RGA pour un traitement rapide combiné d'images.
- `improcessTask`: Ajoutez un traitement rapide combiné d'image à une tâche d'image RGA.
- `imcheck`: Vérifiez la validité des paramètres et le support matériel.
- `imsync`: Synchronisez l'achèvement en mode asynchrone.
- `imconfig` : Ajouter les paramètres par défaut au contexte courant du thread.

Le support API dans différents environnements suit :

| Article | API | Langues prises en charge | Systèmes supportés | librga | Pilote RGA2 | Pilote Multi_RGA |
| --- | --- | --- | --- | --- | --- | --- |
| API commune | requête | C++/C | Android / Linux / QNX / RT- thread | √ | / | / |
|  | imcheckHeader | C++ | Android / Linux / QNX / RT- thread | ≥1.9.0 | / | / |
|  | Imcheck | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | imStrError | C++/C | Android / Linux / QNX / RT- thread | √ | / | / |
|  | implant | C++/C | Android / Linux | ≥1.6.0 | × | √ |
|  | iconfig | C++/C | Android / Linux | ≥1.6.0 | × | √ |
| API tampon | importbuffer_virtualaddr | C++/C | Android / Linux | ≥1.7.2 | × | √ |
|  | importbuffer_physicaladdr | C++/C | Android / Linux | ≥1.7.2 | × | √ |
|  | importbuffer_fd | C++/C | Android / Linux | ≥1.7.2 | × | √ |
|  | releasebuffer_handle | C++/C | Android / Linux | ≥1.7.2 | × | √ |
|  | wrapbuffer_handle | C++/C | Android / Linux | ≥1.7.2 | / | / |
|  | wrapbuffer_virtualaddr | C++/C | Android / Linux / QNX / RT- thread | √ | / | / |
|  | wrapbuffer_physicaladdr | C++/C | Android / Linux / QNX / RT- thread | √ | / | / |
|  | wrapbuffer_fd | C++/C | Android / Linux / QNX / RT- thread | √ | / | / |

| Article | API | Langues prises en charge | Systèmes supportés | librga | Pilote RGA2 | Pilote Multi_RGA |
| --- | --- | --- | --- | --- | --- | --- |
|  | Imcopie | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | irrésize | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | Impyramind | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | implant | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | de la | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | couleur | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | imrotate | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | ,flip | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | En général, les | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | Imcomposite | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | clé couleur | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | irost | C++/C | Android / Linux / QNX / RT- thread | ≥1.8.0 | × | √ |
|  | et quantifier | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | Imrop | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | d'une charge | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
|  | imfillArray | C++/C | Android / Linux | ≥1.9.0 | × | √ |
|  | imrectangle | C++/C | Android / Linux | ≥1.9.0 | × | √ |

| Article | API | Langues prises en charge | Systèmes supportés | librga | Pilote RGA2 | Pilote Multi_RGA |
| --- | --- | --- | --- | --- | --- | --- |
|  | imrectangleArray | C++/C | Android / Linux | ≥1.9.0 | × | √ |
|  | immakeBorder | C++/C | Android / Linux | ≥1.9.0 | × | √ |
|  | Immosaïque | C++/C | Android / Linux / QNX / RT- thread | ≥1.8.0 | × | √ |
|  | immosaicArray | C++/C | Android / Linux | ≥1.9.0 | × | √ |
|  | improcess | C++/C | Android / Linux / QNX / RT- thread | √ | √ | √ |
| API du processus de tâche | imbeginJob | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imendJob | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcancelJob | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcopyTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imresizeTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcropTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imtranslateTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcvtcolorTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imrotateTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imflipTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imblendTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcompositeTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcolorkeyTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imosdTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imquantizeTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imropTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imfillTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imfillTaskArray | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imrectangleTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imrectangleTaskArray | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | immosaicTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | immosaicTaskArray | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | immosaicTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | improcessTask | C++ | Android / Linux | ≥1.9.0 | × | ≥1.2.25 |

| Article | API | Langues prises en charge | Systèmes supportés | librga | Pilote RGA2 | Pilote Multi_RGA |
| --- | --- | --- | --- | --- | --- | --- |
| agrandir l'API | importbuffer_GraphicBuffer | C++ | Android | √ | / | / |
|  | importbuffer_GraphicBuffer_handle | C++ | Android | √ | / | / |
|  | importbuffer_AHardwareBuffer | C++ | Android | √ | / | / |
|  | wrapbuffer_GraphicBuffer | C++ | Android | √ | / | / |
|  | wrapbuffer_handle(Poignée de tampons de graphic) | C++ | Android | √ | / | / |
|  | wrapbuffer_AHardwareBuffer | C++ | Android | √ | / | / |

Légende : √ supporté; × non supporté; / sans objet.

### 3.2 Requête de la version RGA et support {#32-query-rga-version-and-support}

#### 3.2.1 interrogation {#321-querystring}

```text
const char* querystring(int name);
```

Interroger les informations de base de la RGA et les supports pour les résolutions et les formats.

| Paramètres | Descriptif |
| --- | --- |
| nom | RGA_VENDOR - informations du fournisseur RGA_VERSION - informations de la version RGA_MAX_INPUT - résolution d'entrée maximale supportée RGA_MAX_OUTPUT - résolution de sortie maximale supportée RGA_BYTE_STRIDE - alignement de la marche pris en charge RGA_SCALE_LIMIT - facteurs de graduation pris en charge RGA_INPUT_FORMAT - formats d'entrée pris en charge RGA_OUTPUT_FORMAT - formats de sortie pris en charge RGA_EXPECTED - performances attendues RGA_ALL - tous les résultats Informations |

Retourne une chaîne décrivant les propriétés RGA.

### 3.3 Validation de la version en-tête {#33-header-version-validation}

#### 3.3.1 imcheckHeader {#331-imcheckheader}

```text
IM_API IM_STATUS imcheckHeader(im_api_version_t header_version = RGA_CURRENT_API_HEADER_VERSION);
```

Vérifiez les différences entre la version d'en-tête utilisée et la version librga.

| Paramètres | Descriptif |
| --- | --- |
| header_version | Version en-tête; normalement utiliser RGA_CURRENT_API_HEADER_VERSION. |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.4 Prétraitement des tampons d'images {#34-image-buffer-preprocessing}

#### 3.4.1 importbuffer_T {#341-importbuffer_t}

Pour la mémoire externe traitée par RGA, importbuffer_T massique les informations d'adresse physique du tampon dans le pilote RGA et obtient les informations d'adresse correspondantes, permettant des appels RGA stables et rapides.

| Paramètres(T) | Type de données | Descriptif |
| --- | --- | --- |
| adresse virtuelle | vide * | Adresse virtuelle de tampon d'image |
| adresse physique | uint64_t | Adresse physique de tampon d'image |
| fd | int | Descripteur de fichier image-buffer DMA |
| Poignée graphique | buffer_handle_t | Poignée de tampon contenant l'adresse, le descripteur de fichier, la résolution et le format |
| ImageBuffer | ImageBuffer | tampon graphique androïde |
| Un tampon pour les objets à usage humain | Un tampon pour les objets à usage humain | des morceaux de mémoire accessibles par différents composants matériels du système. https://developer.android.com/ndk/reference/group/a-hardware-buffer |

Les performances de RGA varient selon le type de tampon : adresse physique &gt; fd Adresse virtuelle &gt;. L'utilisation de fd est généralement recommandée.

```text
IM_API rga_buffer_handle_t importbuffer_fd(int fd, int size);
IM_API rga_buffer_handle_t importbuffer_virtualaddr(void *va, int size);
IM_API rga_buffer_handle_t importbuffer_physicaladdr(uint64_t pa, int size);
```

| Paramètre | Descriptif |
| --- | --- |
| Fd/va/pa | [requis] tampon externe |
| taille | Taille de la mémoire [obligatoire] |

```text
IM_API rga_buffer_handle_t importbuffer_fd(int fd, int width, int height, int format);
IM_API rga_buffer_handle_t importbuffer_virtualaddr(void *va, int width, int height, int format);
IM_API rga_buffer_handle_t importbuffer_physicaladdr(uint64_t pa, int width, int height, int format);
```

| Paramètre | Descriptif |
| --- | --- |
| Fd/va/pa | [requis] tampon externe |
| largeur | [requis] pixel de largeur de la couche tampon d'image |
| hauteur | [requis] pixel de hauteur du tampon d'image |
| format | [requis] format pixel du tampon image |

```text
IM_API rga_buffer_handle_t importbuffer_fd(int fd, im_handle_param_t *param);
IM_API rga_buffer_handle_t importbuffer_virtualaddr(void *va, im_handle_param_t *param);
IM_API rga_buffer_handle_t importbuffer_physicaladdr(uint64_t pa, im_handle_param_t *param);
```

| Paramètre | Descriptif |
| --- | --- |
| Fd/va/pa | [requis] tampon externe |
| param | [requis] configurer les paramètres du tampon |

```text
IM_API rga_buffer_handle_t importbuffer_GraphicBuffer_handle(buffer_handle_t hnd);
IM_API rga_buffer_handle_t importbuffer_GraphicBuffer(sp<GraphicBuffer> buf);
IM_API rga_buffer_handle_t importbuffer_AHardwareBuffer(AHardwareBuffer *buf);
```

| Paramètre | Descriptif |
| --- | --- |
| Hnd/buf | [requis] tampon externe |

Retourne une poignée mémoire rga_buffer_handle_t.

#### 3.4.2 releasebuffer_handle {#342-releasebuffer_handle}

Après que RGA ait terminé d'utiliser la mémoire externe, appelez releasebuffer_handle avec sa poignée pour supprimer la cartographie/liaison entre le tampon et le pilote RGA et relâchez les ressources de pilote correspondantes.

```text
IM_API IM_STATUS releasebuffer_handle(rga_buffer_handle_t handle);
```

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.4.3 wrapbuffer_handle {#343-wrapbuffer_handle}

Les paramètres d'image IM2D source d'entrée et de destination de sortie prennent en charge plusieurs types et décrivent la mémoire, le format, la largeur et la hauteur. Avant une opération d'image, appelez wrapbuffer_handle pour convertir ces paramètres en la structure commune rga_buffer_t passée à l'API utilisateur.

```text
rga_buffer_t wrapbuffer_handle(rga_buffer_handle_t handle,
                               int width,
                               int height,
                               int format,
                               int wstride = width,
                               int hstride = height);
```

| Paramètre | Descriptif |
| --- | --- |
| poignée | [requis] Poignée tampon RGA |
| largeur | [requis] largeur du pixel de l'image à traiter |
| hauteur | [requis] hauteur du pixel de l'image à traiter |
| format | [requis] format pixel |
| wtride | [facultatif] pixel de largeur de l'image |
| Hstride | [facultatif] pixel de largeur de l'image |

Retourne rga_buffer_t décrivant l'image.

### 3.5 Créer une tâche image {#35-create-an-image-job}

#### 3.5.1 imbeginJob {#351-imbeginjob}

```text
IM_API im_job_handle_t imbeginJob(uint64_t flags = 0);
```

Créez un travail de traitement d'image RGA et retournez sa poignée. job_handle peut ajouter/supprimer les opérations d'image RGA et soumettre/exécuter le travail.

| Paramètre | Descriptif |
| --- | --- |
| drapeaux | [facultatif] drapeaux de travail |

Retourne une poignée de travail im_job_handle_t.

### 3.6 Soumettre une tâche image {#36-submit-an-image-job}

#### 3.6.1 imendJob {#361-imendjob}

```text
IM_API IM_STATUS imendJob(im_job_handle_t job_handle,
                          int sync_mode = IM_SYNC,
                          int acquire_fence_fd = 0,
                          int *release_fence_fd = NULL);
```

Soumettre et exécuter un travail de traitement d'image RGA créé. Les ressources de l'emploi complété sont automatiquement supprimées quand il se termine.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| sync_mode | [facultatif] attendre que l'opération soit terminée |
| acquire_fence_fd | [facultatif] Utilisé en mode async, exécuter le travail après avoir attendu le signal foracquire_fence |
| release_fence_fd | [facultatif] Utilisé en mode asynchrone, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.7 Annuler une tâche image {#37-cancel-an-image-job}

#### 3.7.1 imcancelJob {#371-imcanceljob}

```text
IM_API IM_STATUS imcancelJob(im_job_handle_t job_handle);
```

Annuler et supprimer une tâche de traitement d'image RGA créée.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.8 Copie d'images {#38-image-copying}

#### 3.8.1 Imcopie {#381-imcopy}

```text
IM_STATUS imcopy(const rga_buffer_t src,
                 rga_buffer_t dst,
                 int sync = 1,
                 int *release_fence_fd = NULL);
```

Effectuez une copie d'image simple et rapide du tampon src-channel vers le tampon dst-channel.

| Paramètre | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.8.2 imcopyTask {#382-imcopytask}

```text
IM_API IM_STATUS imcopyTask(im_job_handle_t job_handle,
                            const rga_buffer_t src,
                            rga_buffer_t dst);
```

Utilisez job_handle pour ajouter une opération de copie d'image à la tâche spécifiée. L'utilisation est la même que l'imcopy.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.9 Pyramides de calibrage et d'image {#39-scaling-and-image-pyramids}

#### 3.9.1 taille réduite {#391-imresize}

```text
IM_STATUS imresize(const rga_buffer_t src,
                   rga_buffer_t dst,
                   double fx = 0,
                   double fy = 0,
                   int interpolation = INTER_LINEAR,
                   int sync = 1,
                   int *release_fence_fd = NULL);
```

Sélectionnez dst pour décrire les dimensions de l'image cible, ou définissez des facteurs de graduation fx/fy pour le rapport désiré. Si dst et fx/fy sont configurés, les dimensions calculées à partir de fx/fy ont priorité.

Seulement RGA1/RGA1 plus la configuration de l'interpolation de support; pour d'autres matériels, consultez le TRM correspondant pour l'algorithme de calibrage. Lors de l'utilisation de fx/fy, les formats avec des contraintes d'alignement de dimension, comme YUV, sont arrondis de force jusqu'à l'alignement requis, ce qui peut modifier le résultat de calibrage prévu.

| Paramètres | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | [requis] image de sortie; elle a la taille dsize (lorsqu'elle n'est pas nulle) ou la taille calculée à partir de src.size(), fx et fy; le type de dst est le même que de src. |
| Fx | [facultatif] facteur d'échelle le long de l'axe horizontal; lorsqu'il est égal à 0, il est calculé comme suit: fx = (double) dst.width / src.width |
| FY | Facteur d'échelle [facultatif] le long de l'axe vertical; lorsqu'il est égal à 0, il est calculé comme suit: fy = (double) dst.height / src.height |
| interpolation | [facultatif] méthode d'interpolation: INTER_NEAREST - une interpolation voisinage la plus proche INTER_LINEAR - une interpolation bilinéaire (utilisée par défaut) INTER_CUBIC - une interpolation bicuubique sur 4x4 pixel |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.9.2 Impyramide {#392-impyramid}

```text
IM_STATUS impyramid (const rga_buffer_t src,
                     rga_buffer_t dst，
                     IM_SCALE direction)
```

Écaillage pyramide: selon la direction, échelle à la fois largeur et hauteur de 1/2 ou de 2.

| Paramètres | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | image de sortie [requise]; |
| direction | [requis] échelle de mode IM_UP_SCALE —— à l'échelle IM_DOWN_SCALE —— échelle inférieure |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.9.3 imresizeTask {#393-imresizetask}

```text
IM_API IM_STATUS imresizeTask(im_job_handle_t job_handle,
                              const rga_buffer_t src,
                              rga_buffer_t dst,
                              double fx = 0,
                              double fy = 0,
                              int interpolation = 0);
```

Utilisez job_handle pour ajouter une opération de mise à l'échelle d'image à la tâche spécifiée. L'utilisation est la même que l'imresize.

| Paramètres | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | Image d'entrée [obligatoire] |
| dst | [requis] image de sortie; elle a la taille dsize (lorsqu'elle n'est pas nulle) ou la taille calculée à partir de src.size(), fx et fy; le type de dst est le même que de src. |
| Fx | [facultatif] facteur d'échelle le long de l'axe horizontal; lorsqu'il est égal à 0, il est calculé comme suit: fx = (double) dst.width / src.width |
| FY | Facteur d'échelle [facultatif] le long de l'axe vertical; lorsqu'il est égal à 0, il est calculé comme suit: fy = (double) dst.height / src.height |
| interpolation | [facultatif] méthode d'interpolation: INTER_NEAREST - une interpolation voisinage la plus proche INTER_LINEAR - une interpolation bilinéaire (utilisée par défaut) INTER_CUBIC - une interpolation bicuubique sur 4x4 pixel |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.10 Croppage d'images {#310-image-cropping}

#### 3.10.1 Improptère {#3101-imcrop}

```text
IM_STATUS imcrop(const rga_buffer_t src,
                 rga_buffer_t dst,
                 im_rect rect,
                 int sync = 1,
                 int *release_fence_fd = NULL);
```

Recadrez l'image dans la région et la taille de Rect spécifiée.

| Paramètre | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| rect | [requis] région de culture x - haut-gauche x coordonnées y - haut-gauche y coordonnées largeur - largeur de la région hauteur - hauteur de la région |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.10.2 imcropTask {#3102-imcroptask}

```text
IM_API IM_STATUS imcropTask(im_job_handle_t job_handle,
                            const rga_buffer_t src,
                            rga_buffer_t dst,
                            im_rect rect);
```

Utilisez job_handle pour ajouter une opération de recadrage d'image à la tâche spécifiée. L'utilisation est la même que l'imcrop.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| rect | [requis] région de culture x - haut-gauche x coordonnées y - haut-gauche y coordonnées largeur - largeur de la région hauteur - hauteur de la région |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.11 Traduction d'images {#311-image-translation}

#### 3.11.1 imtranslate {#3111-imtranslate}

```text
IM_STATUS imtranslate(const rga_buffer_t src,
                      rga_buffer_t dst,
                      int x,
                      int y,
                      int sync = 1,
                      int *release_fence_fd = NULL);
```

Traduire l'image en coordonnées (x, y). src et dst doivent avoir la même largeur et la même hauteur; les parties en dehors des limites sont coupées.

| Paramètre | Descriptif |
| --- | --- |
| Src | [obligatoire]image de mise en œuvre |
| dst | Image de sortie [obligatoire] |
| x | [requis] traduction horizontale |
| y | [requis] traduction verticale |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.11.2 imtranslateTask {#3112-imtranslatetask}

```text
IM_API IM_STATUS imtranslateTask(im_job_handle_t job_handle,
                                 const rga_buffer_t src,
                                 rga_buffer_t dst,
                                 int x,
                                 int y);
```

Utilisez job_handle pour ajouter une opération de traduction d'image à la tâche spécifiée. L'utilisation est la même que l'imtranslate.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | [obligatoire]image de mise en œuvre |
| dst | Image de sortie [obligatoire] |
| x | [requis] traduction horizontale |
| y | [requis] traduction verticale |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.12 Conversion des formats d'images {#312-image-format-conversion}

#### 3.12.1 Couleur absolue {#3121-imcvtcolor}

```text
IM_STATUS imcvtcolor(rga_buffer_t src,
                     rga_buffer_t dst,
                     int sfmt,
                     int dfmt,
                     int mode = IM_COLOR_SPACE_DEFAULT,
                     int sync = 1,
                     int *release_fence_fd = NULL);
```

Convertir le format d'image. Les formats pris en charge varient selon SoC; voir la section support format. Définissez les formats par rga_buffer_t ou configurez la source/destination séparément avec sfmt/dfmt. Pour la conversion de l'espace couleur YUV/RGB, le mode sélectionne l'espace couleur; la plage par défaut est BT.601 limitée.

| paramètre | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| Sfmt | Format d'image source [facultatif] |
| Dfmt | Format d'image de destination [facultatif] |
| Mode | [facultatif] mode espace de couleur: IM_YUV_TO_RGB_BT601_LIMIT IM_YUV_TO_RGB_BT601_FULL IM_YUV_TO_RGB_BT709_LIMIT IM_RGB_TO_YUV_BT601_LIMIT IM_RGB_TO_YUV_BT601_FULL IM_RGB_TO_YUV_BT709_LIMIT |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.12.2 imcvtcolorTask {#3122-imcvtcolortask}

```text
IM_API IM_STATUS imcvtcolorTask(im_job_handle_t job_handle,
                                rga_buffer_t src,
                                rga_buffer_t dst,
                                int sfmt,
                                int dfmt,
                                int mode = IM_COLOR_SPACE_DEFAULT);
```

Utilisez job_handle pour ajouter une opération de traduction d'image (formulation source) à la tâche spécifiée. L'utilisation est la même que l'imcvtcolor.

| paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| Sfmt | Format d'image source [facultatif] |
| Dfmt | Format d'image de destination [facultatif] |
| Mode | [facultatif] mode espace de couleur: IM_YUV_TO_RGB_BT601_LIMIT IM_YUV_TO_RGB_BT601_FULL IM_YUV_TO_RGB_BT709_LIMIT IM_RGB_TO_YUV_BT601_LIMIT IM_RGB_TO_YUV_BT601_FULL IM_RGB_TO_YUV_BT709_LIMIT |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.13 Rotation de l'image {#313-image-rotation}

#### 3.13.1 imrotate {#3131-imrotate}

```text
IM_STATUS imrotate(const rga_buffer_t src,
                   rga_buffer_t dst,
                   int rotation,
                   int sync = 1,
                   int *release_fence_fd = NULL);
```

Rotation des images de 90, 180 ou 270 degrés.

| Paramètre | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| rotation | [obligatoire] angle de rotation: IM_HAL_TRANSFORM_ROT_90 IM_HAL_TRANSFORM_ROT_180 IM_HAL_TRANSFORM_ROT_270 |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.13.2 imrotateTask {#3132-imrotatetask}

```text
IM_API IM_STATUS imrotateTask(im_job_handle_t job_handle,
                              const rga_buffer_t src,
                              rga_buffer_t dst,
                              int rotation);
```

Utilisez job_handle pour ajouter une opération de rotation d'image à la tâche spécifiée. L'utilisation est la même que l'imrostat.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| rotation | [obligatoire] angle de rotation: IM_HAL_TRANSFORM_ROT_90 IM_HAL_TRANSFORM_ROT_180 IM_HAL_TRANSFORM_ROT_270 |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.14 Rétroviseur d'image {#314-image-mirroring}

#### 3.14.1 Imfilp {#3141-imfilp}

```text
IM_STATUS imflip (const rga_buffer_t src,
                  rga_buffer_t dst,
                  int mode,
                  int sync = 1,
                  int *release_fence_fd = NULL);
```

Images miroir horizontalement ou verticalement.

| Paramètre | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| mode | [obligatoire] mode flip: IM_HAL_TRANSFORM_FLIP_H_V IM_HAL_TRANSFORM_FLIP_H IM_HAL_TRANSFORM_FLIP_V |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.14.2 imflipTask {#3142-imfliptask}

```text
IM_API IM_STATUS imflipTask(im_job_handle_t job_handle,
                            const rga_buffer_t src,
                            rga_buffer_t dst,
                            int mode);
```

Utilisez job_handle pour ajouter une opération de miroir d'image à la tâche spécifiée. L'utilisation est la même que l'imflip.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| mode | [obligatoire] mode flip: IM_HAL_TRANSFORM_FLIP_H_V IM_HAL_TRANSFORM_FLIP_H IM_HAL_TRANSFORM_FLIP_V |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.15 Composition de l'image {#315-image-composition}

#### 3.15.1 imblend/imcomposite {#3151-imblendimcomposite}

```text
IM_STATUS imblend(const rga_buffer_t fg_image,
                  rga_buffer_t bg_image,
                  int mode = IM_ALPHA_BLEND_SRC_OVER,
                  int sync = 1,
                  int *release_fence_fd = NULL);
```

La composition à deux canaux RGA utilise A+B -&gt; B. Mélanger le premier plan (srcA) et le second (dst) avec le modèle alpha configuré et écrire le résultat à dst. Le modèle par défaut est src-over lorsqu'aucun modèle n'est configuré.

```text
IM_STATUS imcomposite(const rga_buffer_t fg_image,
                      const rga_buffer_t bg_image,
                      rga_buffer_t output_image,
                      int mode = IM_ALPHA_BLEND_SRC_OVER,
                      int sync = 1,
                      int *release_fence_fd = NULL);
```

La composition à trois canaux RGA utilise A+B -&gt; C. Alpha-blend avant plan srcA avec fond srcB selon le modèle configuré et écrire le résultat à dst. Le modèle par défaut est src-over. Dans les deux modes de composition, le mode sélectionne le modèle Porter-Duff. Définitions:

- S: image source/avant-plan.
- D: image de destination/arrière-plan.
- R: résultat.
- c: RGB composants de couleur de RGBA. Porter-Duff couleurs sont prémultipliés: couleur originale multiplié par alpha. Si pas déjà prémultiplié, effectuer Xc = Xc * Xa.
- a: composante alpha/transparence de la RGBA.
- f: facteur appliqué à la couleur ou à l'alpha.

Les formules de base calculent la couleur du résultat comme couleur source × facteur source + couleur destination × facteur destination, et le résultat alpha est analogue. RGA prend en charge les modèles suivants:

```text
Rc = Sc * Sf + Dc * Df;
Ra = Sa * Sf + Da * Df;

SRC:
Sf = 1, Df = 0;
[Rc,Ra] = [Sc,Sa];
DST:
Sf = 0, Df = 1;
[Rc,Ra] = [Dc,Da];
SRC_OVER:
Sf = 1, Df = (1 - Sa);
[Rc,Ra] = [ Sc + (1 - Sa) * Dc, Sa + (1 - Sa) * Da ];
DST_OVER:
Sf = (1 - Da), Df = 1;
```

```text
[Rc,Ra] = [ Sc * (1 - Da) + Dc, Sa * (1 - Da) + Da ] ;
```

La composition entre les images YUV n'est pas prise en charge. L'image dst de imblend et srcB de l'image imcomposite ne peut pas utiliser YUV.

| Paramètre | Descriptif |
| --- | --- |
| fg_image | [requis] image de premier plan |
| bg_image | [requis] image de fond, lorsque A+B-&gt;B est aussi l'image de destination de sortie. |
| output_image | [requis] image de destination de sortie. |
| mode | [facultatif] mode mélange: IM_ALPHA_BLEND_SRC —— mode SRC IM_ALPHA_BLEND_DST —— mode DST IM_ALPHA_BLEND_SRC_OVER —— mode SRC Over IM_ALPHA_BLEND_DST_OVER —— mode DST Over IM_ALPHA_BLEND_PRE_MUL —— Activer la prémultiplication: OU ce drapeau avec les autres drapeaux de mode avant d'attribuer le mode. |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.15.2 imblendTask/imcompositeTask {#3152-imblendtaskimcompositetask}

```text
IM_API IM_STATUS imblendTask(im_job_handle_t job_handle,
                             const rga_buffer_t fg_image,
                             rga_buffer_t bg_image,
                             int mode = IM_ALPHA_BLEND_SRC_OVER);
```

Utilisez job_handle pour ajouter la composition A+B -&gt; B à l'emploi spécifié. L'utilisation est la même que le mode de mélange par défaut src-over.

```text
IM_API IM_STATUS imcompositeTask(im_job_handle_t job_handle,
                                 const rga_buffer_t fg_image,
                                 const rga_buffer_t bg_image,
                                 rga_buffer_t output_image,
                                 int mode = IM_ALPHA_BLEND_SRC_OVER);
```

Utilisez job_handle pour ajouter la composition A+B -&gt; C à l'emploi spécifié. L'utilisation est la même que l'imcomposite; le mode de mélange par défaut est src-over. Remarque: la composition entre les images YUV n'est pas prise en charge. L'image dst d'imblend et l'image srcB d'imcomposite ne peuvent pas utiliser YUV.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| fg_image | [requis] image de premier plan |
| bg_image | [requis] image de fond, lorsque A+B-&gt;B est aussi l'image de destination de sortie. |
| output_image | [requis] image de destination de sortie. |
| mode | [facultatif] mode mélange: IM_ALPHA_BLEND_SRC —— mode SRC IM_ALPHA_BLEND_DST —— mode DST IM_ALPHA_BLEND_SRC_OVER —— mode SRC Over IM_ALPHA_BLEND_DST_OVER —— mode DST Over IM_ALPHA_BLEND_PRE_MUL —— Activer la prémultiplication: OU ce drapeau avec les autres drapeaux de mode avant d'attribuer le mode. |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.16 Clé de couleur {#316-color-key}

#### 3.16.1 clé imcolore {#3161-imcolorkey}

```text
IM_STATUS imcolorkey(const rga_buffer_t src,
                     rga_buffer_t dst,
                     im_colorkey_range range,
                     int mode = IM_ALPHA_COLORKEY_NORMAL,
                     int sync = 1,
                     int *release_fence_fd = NULL);
```

La touche Couleur préprocéde l'image source en éliminant le composant alpha des pixels satisfaisant à la condition de la clé couleur, qui spécifie des valeurs de couleur non transparentes, puis alpha-blend la source préprocédée avec la destination. Le filtrage de la touche Couleur est appliqué uniquement à la gamme de couleurs configurée dans src et le résultat est recouvert sur dst. IM_ALPHA_COLORKEY_NORMAL efface alpha pour les pixels à l'intérieur de la plage; IM_ALPHA_COLORKEY_INVERTED fait l'inverse. La valeur par défaut est IM_ALPHA_COLORKEY_NORMAL.

| Paramètres | Gamme | Descriptif |
| --- | --- | --- |
| max | 0x0 ~ 0xFFFFFFFF | Valeur maximale de couleur à supprimer/clé, dans l'ordre ABGR |
| min | 0x0 ~ 0xFFFFFFFF | Valeur minimale de couleur à supprimer/clé, dans l'ordre ABGR |

| paramètre | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| gamme | [requis] Plage de couleurs cible typedef struct im_colorkey_range { int max; int min; } im_colorkey_value; |
| Mode | [obligatoire] Mode Couleur clé: IM_ALPHA_COLORKEY_NORMAL IM_ALPHA_COLORKEY_INVERTED |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.16.2 imcolorkeyTask {#3162-imcolorkeytask}

```text
IM_API IM_STATUS imcolorkeyTask(im_job_handle_t job_handle,
                                const rga_buffer_t fg_image,
                                rga_buffer_t bg_image,
                                im_colorkey_range range,
                                int mode = IM_ALPHA_COLORKEY_NORMAL);
```

Utilisez job_handle pour ajouter le traitement de la clé de couleur à la tâche. L'utilisation correspond à l'imcolorkey; le mode par défaut est IM_ALPHA_COLORKEY_NORMAL.

| Paramètres | Gamme | Descriptif |
| --- | --- | --- |
| max | 0x0 ~ 0xFFFFFFFF | Valeur maximale de couleur à supprimer/clé, dans l'ordre ABGR |
| min | 0x0 ~ 0xFFFFFFFF | Valeur minimale de couleur à supprimer/clé, dans l'ordre ABGR |

| paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| gamme | [requis] Plage de couleurs cible typedef struct im_colorkey_range { int max; int min; } im_colorkey_value; |
| Mode | [obligatoire] Mode Couleur clé: IM_ALPHA_COLORKEY_NORMAL IM_ALPHA_COLORKEY_INVERTED |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.17 text superposition OSD {#317-osd-text-overlay}

#### 3.17.1 Imosd {#3171-imosd}

```text
IM_API IM_STATUS imosd(const rga_buffer_t osd,
                       const rga_buffer_t bg_image,
                       const im_rect osd_rect,
                       im_osd_t *osd_config,
                       int sync = 1,
                       int *release_fence_fd = NULL);
```

OSD (On-Screen Display) superpose le texte sur les images vidéo et prend en charge les statistiques de luminance du texte et l'inversion automatique des couleurs.

| paramètre | Descriptif |
| --- | --- |
| OSD | [requis] image de bloc osd |
| bg_image | Image de sortie [obligatoire] |
| osd_rect | [requis] région image vers OSD |
| osd_config | [requis] Config de fonction OSD |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.17.2 imosdTask {#3172-imosdtask}

```text
IM_API IM_STATUS imosdTask(im_job_handle_t job_handle,
                           const rga_buffer_t osd,
                           const rga_buffer_t bg_image,
                           const im_rect osd_rect,
                           im_osd_t *osd_config);
```

Utilisez job_handle pour ajouter le traitement OSD à la tâche spécifiée. L'utilisation est la même que l'imosd.

| paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| OSD | [requis] image de bloc osd |
| dst | Image de sortie [obligatoire] |
| osd_rect | [requis] région image vers OSD |
| osd_config | [requis] Config de fonction OSD |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.18 Prétraitement des NN (quantisation) {#318-nn-preprocessing-quantization}

#### 3.18.1 Imquantiser {#3181-imquantize}

```text
IM_STATUS imquantize(const rga_buffer_t src,
                     rga_buffer_t dst,
                     rga_nn_t nn_info,
                     int sync = 1,
                     int *release_fence_fd = NULL);
```

Actuellement pris en charge uniquement sur RV1126 / RV1109. Le prétraitement NN permet de configurer indépendamment les trois canaux RGB en offset et en échelle. Formule:

```text
dst = 【(src + offset) * scale 】
```

Gammes de paramètres:

| Paramètres | Gamme | Descriptif |
| --- | --- | --- |
| Échelle | 0 ~ 3.99 | 10 bits : les 2 bits élevés sont la partie entière ; les 8 bits inférieurs sont fractionnels. |
| décaissé | -255 ~ 255 | 9 bits : le bit élevé est le signe ; les bits bas encodent un décalage de 0–255. |

| paramètre | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| nn_info | [requis] rga_nn_t configure l'offset et l'échelle séparément pour chaque struct RGB typedef de canal rga_nn { int nn_flag; int scale_r; int scale_g; int scale_b; int offset_r; int offset_g; int offset_b; } rga_nn_t; |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.18.2 imquantizeTask {#3182-imquantizetask}

```text
IM_API IM_STATUS imquantizeTask(im_job_handle_t job_handle,
                                const rga_buffer_t src,
                                rga_buffer_t dst,
                                im_nn_t nn_info);
```

Utilisez job_handle pour ajouter la quantification d'image à l'emploi spécifié. L'utilisation est la même que l'imquantize.

| paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| nn_info | [requis] rga_nn_t configure l'offset et l'échelle séparément pour chaque struct RGB typedef de canal rga_nn { int nn_flag; int scale_r; int scale_g; int scale_b; int offset_r; int offset_g; int offset_b; } rga_nn_t; |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.19 Opérations de raster d'images (ROP) {#319-image-raster-operations-rop}

#### 3.19.1 Improp {#3191-imrop}

```text
IM_STATUS imrop(const rga_buffer_t src,
                rga_buffer_t dst,
                int rop_code,
                int sync = 1,
                int *release_fence_fd = NULL);
```

Effectuer une opération ROP sur deux images.

| paramètre | Descriptif |
| --- | --- |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| rop_code | [requis] mode code-rop IM_ROP_AND : dst = dst AND src; IM_ROP_OR : dst = dst OR src IM_ROP_NOT_DST : dst = NOT dst IM_ROP_NOT_SRC : dst = NOT src IM_ROP_XOR : dst = dst XOR src IM_ROP_NOT_XOR : dst = NOT (dst XOR src) |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.19.2 imropTask {#3192-imroptask}

```text
IM_API IM_STATUS imropTask(im_job_handle_t job_handle,
                           const rga_buffer_t src,
                           rga_buffer_t dst,
                           int rop_code);
```

Utilisez job_handle pour ajouter le traitement ROP d'image à la tâche spécifiée. L'utilisation est la même que l'imrop.

| paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | Image d'entrée [obligatoire] |
| dst | Image de sortie [obligatoire] |
| rop_code | [requis] mode code-rop IM_ROP_AND : dst = dst AND src; IM_ROP_OR : dst = dst OR src IM_ROP_NOT_DST : dst = NOT dst IM_ROP_NOT_SRC : dst = NOT src IM_ROP_XOR : dst = dst XOR src IM_ROP_NOT_XOR : dst = NOT (dst XOR src) |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.20 Remplissage de couleur et dessin des bordures {#320-color-filling-and-border-drawing}

#### 3.20.1 Implification {#3201-imfill}

```text
IM_STATUS imfill(rga_buffer_t dst,
                 im_rect rect,
                 int color,
                 int sync = 1,
                 int *release_fence_fd = NULL);
```

Remplissez la région de rect spécifiée d'une couleur. Le paramètre de couleur spécifie RGBA, avec A, B, G, R de hauts à bas bits; par exemple, rouge: couleur = 0x000000ff. La largeur et la hauteur de rect doivent être au moins 2.

| Paramètre | Descriptif |
| --- | --- |
| dst | Image cible [obligatoire] |
| rect | La région d'image [obligatoire] pour remplir la largeur et la hauteur de couleur spécifiées du rect doit être supérieure ou égale à 2 |
| couleur | [requis] remplir de couleur |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.20.2 imfillArray {#3202-imfillarray}

```text
IM_API IM_STATUS imfillArray(rga_buffer_t dst,
                             im_rect *rect_array,
                             int array_size,
                             uint32_t color,
                             int sync = 1,
                             int *release_fence_fd = NULL);
```

Remplissez plusieurs régions d'images avec une couleur par une. Le paramètre de couleur spécifie RGBA, avec A, B, G, R de hauts à bas bits; par exemple, rouge: couleur = 0x000000ff. La largeur rect et la hauteur doivent être au moins 2.

| Paramètre | Descriptif |
| --- | --- |
| dst | Image cible [obligatoire] |
| rect_array | [requis] région d'image array_ptr pour remplir la largeur et la hauteur de couleur spécifiées du rect doit être supérieure ou égale à 2 |
| array_size | [requis] taille des réseaux régionaux. |
| couleur | [requis] remplir de couleur |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.20.3 imfillTask {#3203-imfilltask}

```text
IM_API IM_STATUS imfillTask(im_job_handle_t job_handle,
                            rga_buffer_t dst,
                            im_rect rect,
                            uint32_t color);
```

Utilisez job_handle pour ajouter le remplissage d'image à la tâche. L'utilisation correspond à l'imfill. La largeur et la hauteur de rect doivent être au moins 2.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| dst | Image cible [obligatoire] |
| rect | La région d'image [obligatoire] pour remplir la largeur et la hauteur de couleur spécifiées du rect doit être supérieure ou égale à 2 |
| couleur | [requis] remplir de couleur |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.20.4 imfillTaskArray {#3204-imfilltaskarray}

```text
IM_API IM_STATUS imfillTaskArray(im_job_handle_t job_handle,
                                 rga_buffer_t dst,
                                 im_rect *rect_array,
                                 int array_size,
                                 uint32_t color);
```

Utilisez job_handle pour ajouter le remplissage de couleurs de plusieurs régions à la tâche. L'utilisation correspond à imfillArray. La largeur et la hauteur rect doivent être au moins 2.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| dst | Image cible [obligatoire] |
| rect_array | [requis] région d'image array_ptr pour remplir la largeur et la hauteur de couleur spécifiées du rect doit être supérieure ou égale à 2 |
| array_size | [requis] taille des réseaux régionaux. |
| couleur | [requis] remplir de couleur |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.20.5 imrectangle {#3205-imrectangle}

```text
IM_API IM_STATUS imrectangle(rga_buffer_t dst,
                             im_rect rect,
                             uint32_t color,
                             int thickness,
                             int sync = 1,
                             int *release_fence_fd = NULL);
```

Dessiner une bordure d'épaisseur autour du rect, qui spécifie la limite extérieure, en utilisant la couleur. Une épaisseur négative remplit un rectangle solide. Le paramètre de couleur spécifie RGBA, avec A, B, G, R de hauts à bas bits; par exemple, rouge: couleur = 0x000000ff. La largeur et la hauteur du rect doivent être au moins 2.

| Paramètre | Descriptif |
| --- | --- |
| dst | Image cible [obligatoire] |
| rect | La région d'image [obligatoire] pour remplir la largeur et la hauteur de couleur spécifiées du rect doit être supérieure ou égale à 2 |
| couleur | [requis] remplir de couleur |
| épaisseur | [requis] Épaisseur des lignes qui composent le rectangle. Des valeurs négatives, comme -1, signifient que la fonction doit dessiner un rectangle rempli. |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.20.6 imrectangleArray {#3206-imrectanglearray}

```text
IM_API IM_STATUS imrectangleArray(rga_buffer_t dst,
                                  im_rect *rect_array,
                                  int array_size,
                                  uint32_t color,
                                  int thickness,
                                  int sync = 1,
                                  int *release_fence_fd = NULL);
```

Dessiner les bordures d'épaisseur autour de plusieurs régions rect, qui spécifient les limites extérieures, en utilisant la couleur, une par une. Une épaisseur négative remplit des rectangles solides. Le paramètre de couleur spécifie RGBA, avec A, B, G, R de hauts à bas bits; par exemple, rouge: couleur = 0x000000ff. La largeur et la hauteur rect doivent être au moins 2.

| Paramètre | Descriptif |
| --- | --- |
| dst | Image cible [obligatoire] |
| rect_array | [requis] région d'image array_ptr pour remplir la largeur et la hauteur de couleur spécifiées du rect doit être supérieure ou égale à 2 |
| array_size | [requis] taille des réseaux régionaux. |
| couleur | [requis] remplir de couleur |
| épaisseur | [requis] Épaisseur des lignes qui composent le rectangle. Des valeurs négatives, comme -1, signifient que la fonction doit dessiner un rectangle rempli. |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.20.7 imrectangleTask {#3207-imrectangletask}

```text
IM_API IM_STATUS imrectangleTask(im_job_handle_t job_handle,
                                 rga_buffer_t dst,
                                 im_rect rect,
                                 uint32_t color,
                                 int thickness);
```

Utilisez job_handle pour ajouter des bordures d'image rectangulaires à la tâche. L'utilisation correspond à un imrectangle. La largeur et la hauteur rect doivent être au moins 2.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| dst | Image cible [obligatoire] |
| rect | La région d'image [obligatoire] pour remplir la largeur et la hauteur de couleur spécifiées du rect doit être supérieure ou égale à 2 |
| couleur | [requis] remplir de couleur |
| épaisseur | [requis] Épaisseur des lignes qui composent le rectangle. Des valeurs négatives, comme -1, signifient que la fonction doit dessiner un rectangle rempli. |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.20.8 imrectangleTaskArray {#3208-imrectangletaskarray}

```text
IM_API IM_STATUS imrectangleTaskArray(im_job_handle_t job_handle,
                                      rga_buffer_t dst,
                                      im_rect *rect_array,
                                      int array_size,
                                      uint32_t color,
                                      int thickness);
```

Utilisez job_handle pour ajouter plusieurs bordures d'image rectangulaires à la tâche. L'utilisation correspond à imrectangleArray. La largeur et la hauteur rect doivent être au moins 2.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| dst | Image cible [obligatoire] |
| rect_array | [requis] région d'image array_ptr pour remplir la largeur et la hauteur de couleur spécifiées du rect doit être supérieure ou égale à 2 |
| array_size | [requis] taille des réseaux régionaux. |
| couleur | [requis] remplir de couleur |
| épaisseur | [requis] Épaisseur des lignes qui composent le rectangle. Des valeurs négatives, comme -1, signifient que la fonction doit dessiner un rectangle rempli. |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.20.9 immakeBorder {#3209-immakeborder}

```text
IM_API IM_STATUS immakeBorder(rga_buffer_t src,
                              rga_buffer_t dst,
                              int top,
                              int bottom,
                              int left,
                              int right,
                              int border_type,
                              int value = 0,
                              int sync = 1,
                              int acquir_fence_fd = -1,
                              int *release_fence_fd = NULL);
```

Ajouter les bordures des pixels de haut/de bas/de gauche/de droite à l'image d'entrée et écrire le résultat dans le tampon de destination. Chacun des pixels de haut/de bas/de gauche/de droite doit être au moins 2.

| Paramètre | Descriptif |
| --- | --- |
| Src | Image source d'entrée [obligatoire] |
| dst | [requis] image cible de sortie |
| haut | Nombre de pixels supérieurs [obligatoire] |
| inférieur | Nombre de pixels inférieurs [obligatoire] |
| à gauche | [requis] nombre de pixels gauches |
| à droite | Nombre de pixels de droite [requis] |
| border_type | [requis] Type de frontière IM_BORDER_CONSTANT // iiiiii abcdefgh iiiiiii avec une certaine valeur spécifiée 'i' IM_BORDER_REFLECT //fedcba abcdefgh hgfedcb IM_BORDER_WRAP //cdefgh abcdefgh abcdefg |
| valeur | [facultatif] la valeur du pixel à laquelle la bordure est remplie |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| acquire_fence_fd | [requis] utilisé en mode async, exécutez le travail après avoir attendu le signal foracquire_fence |
| release_fence_fd | [requis] utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.21 Mosaïque d'image {#321-image-mosaic}

#### 3.21.1 Immosaïque {#3211-immosaic}

```text
IM_API IM_STATUS immosaic(const rga_buffer_t image,
                          im_rect rect,
                          int mosaic_mode,
                          int sync = 1,
                          int *release_fence_fd = NULL);
```

Appliquer le masque de mosaïque dans la région d'image spécifiée.

| Paramètre | Descriptif |
| --- | --- |
| image | Image cible [obligatoire] |
| rect | [requis] région d'image à mosaïque |
| mosaic_mode | [obligatoire] ensemble de mode mosaïque IM_MOSAIC_8 IM_MOSAIC_16 IM_MOSAIC_32 IM_MOSAIC_64 IM_MOSAIC_128 |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.21.2 immosaicArray {#3212-immosaicarray}

```text
IM_API IM_STATUS immosaicArray(const rga_buffer_t image,
                               im_rect *rect_array,
                               int array_size,
                               int mosaic_mode,
                               int sync = 1,
                               int *release_fence_fd = NULL);
```

Appliquer le masque de mosaïque sur plusieurs régions d'images une par une.

| Paramètre | Descriptif |
| --- | --- |
| image | Image cible [obligatoire] |
| rect_array | [requis] région d'image array_ptr à mosaïque |
| array_size | [requis] taille des réseaux régionaux. |
| mosaic_mode | [obligatoire] ensemble de mode mosaïque IM_MOSAIC_8 IM_MOSAIC_16 IM_MOSAIC_32 IM_MOSAIC_64 IM_MOSAIC_128 |
| synchronisation | [facultatif] attendre que l'opération soit terminée |
| release_fence_fd | [facultatif]Utilisé en mode async, comme paramètre d'imsync() |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.21.3 immosaicTask {#3213-immosaictask}

```text
IM_API IM_STATUS immosaicTask(im_job_handle_t job_handle,
                              const rga_buffer_t image,
                              im_rect rect,
                              int mosaic_mode);
```

Utilisez job_handle pour ajouter le masque de mosaïque à la tâche spécifiée. L'utilisation est la même que l'immosaïque.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| image | Image cible [obligatoire] |
| rect | [requis] région d'image à mosaïque |
| mosaic_mode | [obligatoire] ensemble de mode mosaïque IM_MOSAIC_8 IM_MOSAIC_16 IM_MOSAIC_32 IM_MOSAIC_64 IM_MOSAIC_128 |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.21.4 immosaicTaskArray {#3214-immosaictaskarray}

```text
IM_API IM_STATUS immosaicTaskArray(im_job_handle_t job_handle,
                                   const rga_buffer_t image,
                                   im_rect *rect_array,
                                   int array_size,
                                   int mosaic_mode);
```

Utilisez job_handle pour ajouter le masque mosaïque de plusieurs régions d'images à la tâche spécifiée. L'utilisation est la même que immosaicArray.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| image | Image cible [obligatoire] |
| rect_array | [requis] région d'image array_ptr à mosaïque |
| array_size | [requis] taille des réseaux régionaux. |
| mosaic_mode | [obligatoire] ensemble de mode mosaïque IM_MOSAIC_8 IM_MOSAIC_16 IM_MOSAIC_32 IM_MOSAIC_64 IM_MOSAIC_128 |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.22 Traitement des images {#322-image-processing}

#### 3.22.1 en cours de fabrication {#3221-improcess}

```text
IM_STATUS improcess(rga_buffer_t src,
                    rga_buffer_t dst,
                    rga_buffer_t pat,
                    im_rect srect,
                    im_rect drect,
                    im_rect prect,
                    int acquire_fence_fd,
                    int *release_fence_fd,
                    im_opt_t *opt,
                    int usage);
```

Fonction d'exploitation combinée image-fonction RGA. D'autres API sont implémentées en plus de cette API ; improcess prend en charge des combinaisons plus complexes. Configurer les opérations d'image par l'utilisation, définie comme suit:

```text
typedef enum {
    /* Rotation */
    IM_HAL_TRANSFORM_ROT_90     = 1 << 0,
    IM_HAL_TRANSFORM_ROT_180    = 1 << 1,
    IM_HAL_TRANSFORM_ROT_270    = 1 << 2,
    IM_HAL_TRANSFORM_FLIP_H     = 1 << 3,
    IM_HAL_TRANSFORM_FLIP_V     = 1 << 4,
    IM_HAL_TRANSFORM_FLIP_H_V   = 1 << 5,
    IM_HAL_TRANSFORM_MASK       = 0x3f,
    /*
     * Blend
     * Additional blend usage, can be used with both source and target configs.
     * If none of the below is set, the default "SRC over DST" is applied.
     */
    IM_ALPHA_BLEND_SRC_OVER     = 1 << 6,     /* Default, Porter-Duff "SRC over DST" */
    IM_ALPHA_BLEND_SRC          = 1 << 7,     /* Porter-Duff "SRC" */
    IM_ALPHA_BLEND_DST          = 1 << 8,     /* Porter-Duff "DST" */
    IM_ALPHA_BLEND_SRC_IN       = 1 << 9,     /* Porter-Duff "SRC in DST" */
    IM_ALPHA_BLEND_DST_IN       = 1 << 10,    /* Porter-Duff "DST in SRC" */
    IM_ALPHA_BLEND_SRC_OUT      = 1 << 11,    /* Porter-Duff "SRC out DST" */
    IM_ALPHA_BLEND_DST_OUT      = 1 << 12,    /* Porter-Duff "DST out SRC" */
    IM_ALPHA_BLEND_DST_OVER     = 1 << 13,    /* Porter-Duff "DST over SRC" */
    IM_ALPHA_BLEND_SRC_ATOP     = 1 << 14,    /* Porter-Duff "SRC ATOP" */
    IM_ALPHA_BLEND_DST_ATOP     = 1 << 15,    /* Porter-Duff "DST ATOP" */
    IM_ALPHA_BLEND_XOR          = 1 << 16,    /* Xor */
    IM_ALPHA_BLEND_MASK         = 0x1ffc0,

    IM_ALPHA_COLORKEY_NORMAL    = 1 << 17,
    IM_ALPHA_COLORKEY_INVERTED  = 1 << 18,
    IM_ALPHA_COLORKEY_MASK      = 0x60000,

    IM_SYNC                     = 1 << 19,
    IM_ASYNC                    = 1 << 26,
    IM_CROP                     = 1 << 20,    /* Unused */
    IM_COLOR_FILL               = 1 << 21,
    IM_COLOR_PALETTE            = 1 << 22,
    IM_NN_QUANTIZE              = 1 << 23,
    IM_ROP                      = 1 << 24,
    IM_ALPHA_BLEND_PRE_MUL      = 1 << 25,
} IM_USAGE;
```

| Paramètre | Descriptif |
| --- | --- |
| Src | [obligatoire] entrée imageA |
| dst | Image de sortie [obligatoire] |
| Pat | [obligatoire] entrée imageB |
| SRRECT | Région de culture [obligatoire] |
| Drect | [obligatoire] dst région de culture |
| date | Région de culture commerciale [obligatoire] |
| acquire_fence_fd | [requis] Utilisé en mode async, exécutez le travail après avoir attendu le signal foracquire_fence |
| release_fence_fd | [requis] Utilisé en mode async, comme paramètre de imsync() |
| optez | [requis] options d'exploitation typedef struct im_opt { couleur int; im_colorkey_range colorkey_range; im_nn_t nn; int rop_code; int priority; int core; } im_opt_t; |
| Utilisation | Utilisation de l'utilisation de l'image [requise] |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

#### 3.22.2 improcessTask {#3222-improcesstask}

```text
IM_API IM_STATUS improcessTask(im_job_handle_t job_handle,
                               rga_buffer_t src,
                               rga_buffer_t dst,
                               rga_buffer_t pat,
                               im_rect srect,
                               im_rect drect,
                               im_rect prect,
                               im_opt_t *opt_ptr,
                               int usage);
```

Utilisez job_handle pour ajouter le traitement d'image combiné à la tâche spécifiée. L'utilisation est la même que l'improcess.

| Paramètre | Descriptif |
| --- | --- |
| job_handle | (requis) |
| Src | [obligatoire] entrée imageA |
| dst | Image de sortie [obligatoire] |
| Pat | [obligatoire] entrée imageB |
| SRRECT | Région de culture [obligatoire] |
| Drect | [obligatoire] dst région de culture |
| date | Région de culture commerciale [obligatoire] |
| acquire_fence_fd | [requis] Utilisé en mode async, exécutez le travail après avoir attendu le signal foracquire_fence |
| release_fence_fd | [requis] Utilisé en mode async, comme paramètre de imsync() |
| optez | [requis] options d'exploitation typedef struct im_opt { couleur int; im_colorkey_range colorkey_range; im_nn_t nn; int rop_code; int priority; int core; } im_opt_t; |
| Utilisation | Utilisation de l'utilisation de l'image [requise] |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.23 Validation des paramètres {#323-parameter-validation}

#### 3.23.1 Contrôler {#3231-imcheck}

```text
IM_API IM_STATUS imcheck(const rga_buffer_t src, const rga_buffer_t dst,
                         const im_rect src_rect, const im_rect dst_rect,
                         const int mode_usage);
IM_API IM_STATUS imcheck_composite(const rga_buffer_t src, const rga_buffer_t dst, const rga_buffer_t pat,
                                   const im_rect src_rect, const im_rect dst_rect, const im_rect pat_rect,
                                   const int mode_usage);
```

Après avoir configuré les paramètres de travail RGA, utilisez cette interface pour vérifier la validité des paramètres et le support du matériel actuel.

Utilisez cette interface uniquement pendant le développement et le débogage pour éviter la perte de performance de contrôles répétés.

| Paramètre | Descriptif |
| --- | --- |
| Src | [obligatoire] entrée imageA |
| dst | Image de sortie [obligatoire] |
| Pat | [facultatif] entrée imageB |
| SRRECT | Région de culture [obligatoire] |
| Drect | [obligatoire] dst région de culture |
| date | [facultatif] région de culture |
| Utilisation | Utilisation de l'image [facultative] |

Retourne IM_STATUS_NOERROR en cas de succès, sinon un code d'erreur négatif.

### 3.24 Synchronisation {#324-synchronization}

#### 3.24.1 Imsync {#3241-imsync}

```text
IM_STATUS imsync(int fence_fd);
```

En mode asynchrone, appelez cette interface avec le release_fence_fd retourné pour attendre la fin. La synchronisation à 0 dans d'autres API permet des appels asynchrones, analogues à OpenGL glFlush. Appeler imsync après fournit l'effet de glFinish.

| Paramètre | Descriptif |
| --- | --- |
| fence_fd | [requis] fence_fd pour attendre |

Retourne IM_STATUS_SUCCESS en cas de succès, sinon un code d'erreur négatif.

### 3.25 Configuration du filetage-contexte {#325-thread-context-configuration}

#### 3.25.1 non-config {#3251-imconfig}

```text
IM_STATUS  imconfig(IM_CONFIG_NAME name, uint64_t value);
```

Configurez le contexte courant du thread en utilisant différents noms de configuration. Ce contexte fournit les paramètres par défaut du thread et a une priorité inférieure aux arguments d'interface. Si l'appel ne configure pas un paramètre, son paramètre par défaut est utilisé; sinon, l'argument interface a priorité pour cet appel.

| paramètre | Descriptif |
| --- | --- |
| nom | Nom de configuration du contexte [requis] : IM_CONFIG_SCHEDULER_CORE —— sélectionnez le noyau de traitement des tâches IM_CONFIG_PRIORITY —— priorité des tâches IM_CHECK_CONFIG —— activez la validation |
| valeur | [requis] valeur de config IM_CONFIG_SCHEDULER_CORE : IM_SCHEDULER_RGA3_CORE0 IM_SCHEDULER_RGA3_CORE1 IM_SCHEDULER_RGA2_CORE0 IM_SCHEDULER_RGA3_DEFAULT IM_SCHEDULER_RGA2_DEFAULT IM_CONFIG_PRIORITY: 0 ~ 6 IM_CHECK_CONFIG: TRUE FALSE |

Les paramètres de base et de priorité sont hautement privilégiés. Une utilisation incorrecte peut planter ou bloquer le système. Utilisez-les uniquement pour le développement/débogage; la configuration en production est fortement découragée. Retourne IM_STATUS_SUCCESS sur le succès; sinon un code d'erreur négatif.

## 4. Structures de données {#4-data-structures}

Ce chapitre détaille les structures de données utilisées par les interfaces d'application.

### 4.1 Aperçu général {#41-overview}

| Structure des données | Descriptif |
| --- | --- |
| rga_buffer_t | Informations sur les tampons d'images |
| im_rect | Région d'exploitation réelle de l'image |
| im_opt_t | Options d'exploitation de l'image |
| im_job_handle_t | Poignée de travail RGA |
| rga_buffer_handle_t | Poignée de tampon d'image RGA-driver |
| im_handle_param_t | Propriétés du tampon d'image à importer |
| im_context_t | Contexte actuel par défaut du thread |
| im_nn_t | Paramètres de prétraitement NN |
| im_colorkey_range | Gamme de touches de couleur |

### 4.2 Description détaillée {#42-detailed-descriptions}

#### 4.2.1 rga_buffer_t {#421-rga_buffer_t}

Information de tampon d'image pour un canal.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct {
    void* vir_addr;                     /* virtual address */
    void* phy_addr;                     /* physical address */
    int fd;                             /* shared fd */
    rga_buffer_handle_t handle;         /* buffer handle */

    int width;                          /* width */
    int height;                         /* height */
    int wstride;                        /* wstride */
    int hstride;                        /* hstride */
    int format;                         /* format */

    int color_space_mode;               /* color_space_mode */
    int global_alpha;                   /* global_alpha */
    int rd_mode;
} rga_buffer_t;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| vir_addr | Adresse virtuelle de tampon d'image. |
| phy_addr | Adresse physique contiguë de tampon d'image. |
| fd | Descripteur de fichier image-buffer DMA. |
| poignée | Poignée mémoire du tampon d'image importé dans RGA. |
| largeur | Largeur réelle de la région d'opération, en pixels. |
| hauteur | Hauteur réelle de la région d'opération, en pixels. |
| C'est la mèche | Largeur de l'image en pixels. |
| Hstride | Hauteur de l'image en pixels. |
| format | Format d'image. |
| color_space_mode | Espace de couleur d'image. |
| global_alpha | Alpha. |
| rd_mode | Mode de lecture du canal actuel. |

Remarques : choisissez seulement un des tampons vir_addr, phy_addr, fd ou poignée pour décrire le tampon image. Si plusieurs sont assignés, un seul est sélectionné par la priorité par défaut : manipulez &gt; phy_addr &gt; fd &gt; vir_addr.

#### 4.2.2 im_rect {#422-im_rect}

Région d'exploitation réelle pour un canal.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct {
    int x;        /* upper-left x */
    int y;        /* upper-left y */
    int width;    /* width */
    int height;   /* height */
} im_rect;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| x | Opération réelle-région de départ x coordonnées, en pixels. |
| y | Opération réelle-région commençant par la coordination y, en pixels. |
| largeur | Largeur réelle de la région d'opération, en pixels. |
| hauteur | Hauteur réelle de la région d'opération, en pixels. |

La région d'opération ne doit pas dépasser la taille de l'image: (x + largeur) &lt;= wstride et (y + hauteur) &lt;= hstride.

#### 4.2.3 im_opt_t {#423-im_opt_t}

Options d'exploitation d'images pour la tâche actuelle.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct im_opt {
    im_api_version_t version DEFAULT_INITIALIZER(RGA_CURRENT_API_HEADER_VERSION);
    int color;                          /* color, used by color fill */
    im_colorkey_range colorkey_range;   /* range value of color key */
    im_nn_t nn;
    int rop_code;
    int priority;
    int core;
    int mosaic_mode;
    im_osd_t osd_config;
    im_intr_config_t intr_config;
    char reserve[128];
} im_opt_t;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| version | Version actuelle de l'en-tête |
| couleur | Couleur de remplissage d'image. |
| colorkey_range | Configuration de la plage de couleurs-clés. |
| N° | NN prétraitement (quantisation). |
| rop_code | Configuration de l'opcode ROP. |
| Priorité | Priorité actuelle de la tâche. |
| noyau | Couleur matériel pour la tâche actuelle. |
| mosaic_mode | Mode mosaïque. |
| osd_config | Configuration d'inversion/statistique de report texte OSD. |
| intr_config | Mode d'interruption précoce. |
| réserve | Réservé. |

Les paramètres de base et de priorité sont hautement privilégiés. Une utilisation incorrecte peut planter ou bloquer le système. Utilisez-les uniquement pour le développement/débogue; la configuration dans la production est fortement découragée.

#### 4.2.4 im_job_handle_t {#424-im_job_handle_t}

Gestion de tâches RGA identifiant le travail actuellement configuré.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef uint32_t im_job_handle_t;
```

Si la configuration échoue, relâchez la poignée de travail actuelle avec imcancelJob pour éviter les fuites de mémoire.

#### 4.2.5 rga_buffer_handle_t {#425-rga_buffer_handle_t}

Poignée de tampon d'image RGA-driver.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef int rga_buffer_handle_t;
```

Après avoir utilisé la mémoire, relâchez-la avec releasebuffer_handle pour éviter les fuites de mémoire.

#### 4.2.6 im_handle_param_t {#426-im_handle_param_t}

Paramètres de description du tampon image à importer.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct im_handle_param {
    uint32_t width;
    uint32_t height;
    uint32_t format;
} im_handle_param_t;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| width_stride | Étape horizontale du tampon importé, en pixels. |
| height_stride | Strate verticale du tampon importé, en pixels. |
| format | Format du tampon d'image à importer. |

Cette structure décrit la taille du tampon alloué. Si l'allocation réelle est plus petite que la taille configurée, importbuffer_T échoue.

#### 4.2.7 im_nn_t {#427-im_nn_t}

Paramètres du prétraitement NN (quantisation).

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct im_nn {
    int scale_r;                /* scaling factor on R channal */
    int scale_g;                /* scaling factor on G channal */
    int scale_b;                /* scaling factor on B channal */
    int offset_r;               /* offset on R channal */
    int offset_g;               /* offset on G channal */
    int offset_b;               /* offset on B channal */
} im_nn_t;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| scale_r | facteur d'échelle du canal rouge. |
| scale_g | facteur d'échelle de canal vert. |
| scale_b | facteur d'échelle du canal bleu. |
| offset_r | canal rouge offset. |
| offset_g | Dépassement du canal vert. |
| offset_b | Dépassement du canal bleu. |

Notes: aucune.

#### 4.2.8 im_colorkey_range {#428-im_colorkey_range}

Gamme de clés de couleur.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct {
    int max;                    /* The Maximum value of the color key */
    int min;                    /* The minimum value of the color key */
} im_colorkey_range;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| max | Valeur maximale de la clé de couleur. |
| min | Valeur minimale de la clé de couleur. |

Notes: aucune.

#### 4.2.9 im_osd_block_t {#429-im_osd_block_t}

Configuration de la description des blocs texte OSD.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct im_osd_block {
    int width_mode;                 // normal or different
                                    //   IM_OSD_BLOCK_MODE_NORMAL
                                    //   IM_OSD_BLOCK_MODE_DIFFERENT
    union {
        int width;                  // normal_mode block width
        int width_index;            // different_mode block width index in RAM
    };

    int block_count;                // block count

    int background_config;          // background config is bright or dark
                                    //   IM_OSD_BACKGROUND_DEFAULT_BRIGHT
                                    //   IM_OSD_BACKGROUND_DEFAULT_DARK

    int direction;                  // osd block direction
                                    //   IM_OSD_MODE_HORIZONTAL
                                    //   IM_OSD_MODE_VERTICAL

    int color_mode;                 // using src1 color or config color
                                    //   IM_OSD_COLOR_PIXEL
                                    //   IM_OSD_COLOR_EXTERNAL
    im_color_t normal_color;        // config color: normal
    im_color_t invert_color;        // config color: invert
} im_osd_block_t;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| width_mode | Mode de largeur de bloc: largeurs égales: IM_OSD_BLOCK_MODE_NORMAL. Largeurs inégales: IM_OSD_BLOCK_MODE_DIFFERENT. |
| largeur/width_index | largeur: utilisé en mode bloc de largeur égale; donne la largeur actuelle du bloc OSD tâche. width_index: utilisé en mode bloc de largeur inégale; indexe la table de configuration de largeur actuellement utilisée dans la RAM interne. |
| block_count | Nombre de blocs de texte |
| background_config | Brillante du fond de texte: Texte noir sur blanc: IM_OSD_BACKGROUND_DEFAULT_BRIGHT. Texte blanc sur noir: IM_OSD_BACKGROUND_DEFAULT_DARK. |
| direction | Direction OSD: Vertical: IM_OSD_MODE_VERTICAL. Horizontale: IM_OSD_MODE_HORIZONTAL. |
| color_mode | Mode bloc-couleur OSD: Couleur du pixel: IM_OSD_COLOR_PIXEL. Couleur externe: IM_OSD_COLOR_EXTERNAL. |
| normal_color | Couleur de bloc de texte spécifiée à l'extérieur dans l'état normal (non inversé). |
| invert_color | Couleur de bloc de texte spécifiée externement lors de l'inversement. |

Notes: aucune.

#### 4.2.10 im_osd_invert_factor_t {#4210-im_osd_invert_factor_t}

Configuration de la formule d'inversion de couleur OSD.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct im_osd_invert_factor {
    uint8_t alpha_max;
    uint8_t alpha_min;
    uint8_t yg_max;
    uint8_t yg_min;
    uint8_t crb_max;
    uint8_t crb_min;
} im_osd_invert_factor_t;
```

Formule: `MAX(channel_min_factor, channel_max_factor - channel_value)`. Notes: aucune.

#### 4.2.11 im_osd_invert_t {#4211-im_osd_invert_t}

Configuration d'inversion de couleur OSD.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct im_osd_invert {
    int invert_channel;         // invert channel config:
                                //   IM_OSD_INVERT_CHANNEL_NONE
                                //   IM_OSD_INVERT_CHANNEL_Y_G
                                //   IM_OSD_INVERT_CHANNEL_C_RB
                                //   IM_OSD_INVERT_CHANNEL_ALPHA
                                //   IM_OSD_INVERT_CHANNEL_COLOR
                                //   IM_OSD_INVERT_CHANNEL_BOTH
    int flags_mode;             // use external or inertnal RAM invert flags
                                //   IM_OSD_FLAGS_EXTERNAL
                                //   IM_OSD_FLAGS_INTERNAL
    int flags_index;            // flags index when using internal RAM invert flags

    uint64_t invert_flags;      // external invert flags
    uint64_t current_flags;     // current flags

    int invert_mode;            // invert use swap or factor
                                //   IM_OSD_INVERT_USE_FACTOR
                                //   IM_OSD_INVERT_USE_SWAP
    im_osd_invert_factor_t factor;

    int threash;
} im_osd_invert_t;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| invert_channel | Chaînes inversées : Aucune par défaut : IM_OSD_INVERT_CHANNEL_NONE. Y/G: IM_OSD_INVERT_CHANNEL_Y_G. C(UV)/RB: IM_OSD_INVERT_CHANNEL_C_RB. Alpha: IM_OSD_INVERT_CHANNEL_ALPHA. Couleur: IM_OSD_INVERT_CHANNEL_COLOR, c'est-à-dire (IM_OSD_INVERT_CHANNEL_Y_G &#124; IM_OSD_INVERT_CHANNEL_C_RB). Tous : IM_OSD_INVERT_CHANNEL_BOTH, c'est-à-dire (IM_OSD_INVERT_CHANNEL_COLOR &#124; IM_OSD_INVERT_CHANNEL_ALPHA). |
| flags_mode | Mode de guidage d'inversion (affectations de sources): Guidance interne: IM_OSD_FLAGS_EXTERNAL, en utilisant les drapeaux d'inversion collectés dans la RAM interne. Orientation externe: IM_OSD_FLAGS_INTERNAL, en utilisant des orientations externes. |
| flags_index | Index du tableau de flag inversion-guidance actuellement utilisé dans la RAM interne. |
| invert_flags | Tableau de configuration d'inversion 64 bits fournis à l'extérieur. |
| current_flags | Table de configuration d'inversion 64 bits collectée par la tâche actuelle; lue après la fin de la tâche. |
| invert_mode | Mode d'inversion: Formule personnalisée: IM_OSD_INVERT_USE_FACTOR. Formule par défaut : IM_OSD_INVERT_USE_SWAP; échangez U et V pour YUV, ou R et B pour RGB. |
| Facteur | Formule d'inversion de couleur. |
| Thréas | Seuil d'inversion. |

Notes: aucune.

#### 4.2.12 im_osd_bpp2_t {#4212-im_osd_bpp2_t}

Configuration de cartographie au format OSD BPP2-to-RGB.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct im_osd_bpp2 {
    uint8_t  ac_swap;       // ac swap flag
                            // 0: CA
                            // 1: AC
    uint8_t  endian_swap;   // rgba2bpp endian swap
                            // 0: Big endian
                            // 1: Little endian
    im_color_t color0;
    im_color_t color1;
} im_osd_bpp2_t;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| ac_swap | Mode de mise en page AC. |
| endian_swap | Configuration de l'endianité. |
| couleur0 | Couleur cartographiée pour la couleur = 0. |
| couleur1 | Couleur mapifiée pour la couleur = 1. |

Notes: aucune.

#### 4.2.13 im_osd_t {#4213-im_osd_t}

Configuration de la fonction OSD.

Chemin: `im2d_api/im2d_type.h`. Définition:

```text
typedef struct im_osd {

  int osd_mode;                 // osd mode: statistics or auto_invert
  im_osd_block_t block_parm;    // osd block info config
  im_osd_invert_t invert_config;
  im_osd_bpp2_t bpp2_info;
} im_osd_t;
```

| Paramètres de l' Membre | Descriptif |
| --- | --- |
| osd_mode | Mode OSD: Statistiques: IM_OSD_MODE_STATISTICS. Inversion: IM_OSD_MODE_AUTO_INVERT. |
| block_parm | Paramètres de bloc OSD. |
| invert_config | Configuration d'inversion de couleur. |
| bpp2_info | Configuration du format bpp2-rgb. |

Notes: aucune.

## 5. Cas d'essai et débogage {#5-test-cases-and-debugging}

L'exécution de la démo et l'examen de son code source aident les développeurs à comprendre et utiliser rapidement les interfaces décrites ci-dessus.

### 5.1 Fichiers d'essai {#51-test-files}

Préparer les fichiers binaires d'entrée/sortie de test à l'avance. Les images source RGBA8888 par défaut dans /sample/sample_file peuvent être utilisées directement. Stocker les images sources sous /data/ sur les appareils Android ou /usr/data sur les appareils Linux. Règles de nommage de fichiers & #160;:

```text
in%dw%d-h%d-%s.bin
out%dw%d-h%d-%s.bin

⽰例：
1280×720 RGBA8888的输⼊图像： in0w1280-h720-rgba8888.bin
1280×720 RGBA8888的输出图像： out0w1280-h720-rgba8888.bin
```

Significations du paramètre : les fichiers d'entrée et de sortie sont utilisés. Le premier %d est l'index de fichier, normalement 0, distinguant les fichiers avec un format et des dimensions identiques. Le second %d est largeur, normalement la largeur virtuelle; le troisième est hauteur, normalement la hauteur virtuelle. Le quatrième %s est le nom du format. Les formats de test prédéfinis communs suivent; d'autres chaînes de format sont listées dans rgaUtils.cpp.

| format (Android) | format(Linux) | nom |
| --- | --- | --- |
| HAL_PIXEL_FORMAT_RGB_565 | RK_FORMAT_RGB_565 | "rgb565" |
| HAL_PIXEL_FORMAT_RGB_888 | RK_FORMAT_RGB_888 | "rgb888" |
| HAL_PIXEL_FORMAT_RGBA_8888 | RK_FORMAT_RGBA_8888 | "rgba8888" |
| HAL_PIXEL_FORMAT_RGBX_8888 | RK_FORMAT_RGBX_8888 | "rgbx8888" |
| HAL_PIXEL_FORMAT_BGRA_8888 | RK_FORMAT_BGRA_8888 | "bgra8888" |
| HAL_PIXEL_FORMAT_YCrCb_420_SP | RK_FORMAT_YCrCb_420_SP | "crcb420sp" |
| HAL_PIXEL_FORMAT_YCrCb_NV12 | RK_FORMAT_YCbCr_420_SP | "nv12" |
| HAL_PIXEL_FORMAT_YCrCb_NV12_VIDEO | / | "nv12" |
| HAL_PIXEL_FORMAT_YCrCb_NV12_10 | RK_FORMAT_YCbCr_420_SP_10B | "nv12_10" |

La valeur par défaut est 1280x720 RGBA8888. Préparez in0w1280-h720-rgba8888.bin sous /data ou /usr/data. La composition nécessite également in1w1280-h720-rgba8888.bin dans le même répertoire.

### 5.2 Déboguement {#52-debugging}

La démo imprime les journaux suivants (exemple de copie d'image). Journal Android :

```text
# rgaImDemo --copy

librga:RGA_GET_VERSION:3.02,3.020000                    //RGA版本
ctx=0x7ba35c1520,ctx->rgaFd=3                           //RGA上下⽂
Start selecting mode
im2d copy ..                                            //RGA运⾏模式
GraphicBuffer check ok
GraphicBuffer check ok
lock buffer ok
open file ok                                            //src⽂件的状态，如果/data/⽬录下没有对应⽂件这⾥会报错
unlock buffer ok
lock buffer ok
unlock buffer ok
copying .... successfully                               //标志运⾏成功
open /data/out0w1280-h720-rgba8888.bin and write ok     //输出⽂件名以及⽬录
```

Journal Linux & #160;:

```text
# rgaImDemo --copy

librga:RGA_GET_VERSION:3.02,3.020000                    //RGA版本
ctx=0x2b070,ctx->rgaFd=3                                //RGA上下⽂
Rga built version:version:1.00
Start selecting mode
im2d copy ..                                            //RGA运⾏模式
open file                                               //src⽂件的状态，如果/usr/data/⽬录下没有对应⽂件这⾥会报错
copying .... Run successfully                           //标志运⾏成功
open /usr/data/out0w1280-h720-rgba8888.bin and write ok //输出⽂件名以及⽬录
```

Pour des journaux RGA plus détaillés sur Android, activez la session de configuration RGA en utilisant vendor.rga.log (sys.rga.log sur Android 8 et plus tôt):

```text
setprop vendor.rga.log 1        打开RGA log打印
logcat -s librga                开启并过滤log打印
setprop vendor.rga.log 0        关闭RGA log打印
```

Sous Linux, définissez __DEBUG à 1 dans core/NormalRgaContext.h et rebâtissez.

```text
#ifdef LINUX

-#define __DEBUG 0
+#define __DEBUG 1
```

Les journaux typiques suivent. Ils peuvent être téléchargés sur RedMine pour analyse par les ingénieurs RK concernés. Journal Android :

```text
D librga  : <<<<-------- print rgaLog -------->>>>
D librga  : src->hnd = 0x0 , dst->hnd = 0x0
D librga  : srcFd = 11 , phyAddr = 0x0 , virAddr = 0x0
D librga  : dstFd = 15 , phyAddr = 0x0 , virAddr = 0x0
D librga  : srcBuf = 0x0 , dstBuf = 0x0
D librga  : blend = 0 , perpixelAlpha = 1
D librga  : scaleMode = 0 , stretch = 0;
D librga  : rgaVersion = 3.020000  , ditherEn =0
D librga  : srcMmuFlag = 1 , dstMmuFlag = 1 , rotateMode = 0
D librga  : <<<<-------- rgaReg -------->>>>
D librga  : render_mode=0 rotate_mode=0
D librga  : src:[b,0,e1000],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0
D librga  : dst:[f,0,e1000],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0
D librga  : pat:[0,0,0],x-y[0,0],w-h[0,0],vw-vh[0,0],f=0
D librga  : ROP:[0,0,0],LUT[0]
D librga  : color:[0,0,0,0,0]
D librga  : MMU:[1,0,80000521]
D librga  : mode[0,0,0,0]
```

Journal Linux & #160;:

```text
render_mode=0 rotate_mode=0
src:[0,a681a008,a68fb008],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0
dst:[0,a6495008,a6576008],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0
pat:[0,0,0],x-y[0,0],w-h[0,0],vw-vh[0,0],f=0
ROP:[0,0,0],LUT[0]
color:[0,0,0,0,0]
MMU:[1,0,80000521]
mode[0,0,0,0,0]
gr_color_x [0, 0, 0]
gr_color_x [0, 0, 0]
```

### 5.3 Cas d ' essai {#53-test-cases}

Les tests sont sous échantillon/im2d_api_demo dans l'arborescence source de librga. Les développeurs peuvent modifier la configuration de démonstration au besoin; utiliser des paramètres par défaut pour le premier essai. Les procédures de construction diffèrent selon la plateforme : Android prend en charge la commande mm, tandis que Linux génère l'exécutable de test dans le même répertoire lorsque vous construisez librga.so avec CMake. Transférez l'exécutable compilé sur le périphérique avec adb, subventionnez l'exécution, exécutez-le et inspectez les journaux. Vérifiez que le fichier de sortie correspond aux attentes.

#### 5.3.1 Allocate les tampons d'image {#531-allocate-image-buffers}

La démo fournit des tampons Graphicbuffer et AHardwareBuffer pour la composition RGA, sélectionnés par la macro USE_AHARDWAREBUFFER.

```text
⽬录：librga/samples/im2d_api_demo/Android.mk
（line +15）

ifeq (1,$(strip $(shell expr $(PLATFORM_SDK_VERSION) \> 25)))
/*USE_AHARDWAREBUFFER为1则使⽤AHardwareBuffer，为0使⽤Graphicbuffer*/
LOCAL_CFLAGS += -DUSE_AHARDWAREBUFFER=1
endif
```

##### 5.3.1.1 Dosage graphique {#5311-graphicbuffer}

Trois fonctions initialisent principalement Graphicbuffer, le remplissent/le nettoient et peuplent rga_buffer_t.

```text
/*传⼊src/dst的宽、⾼、图像格式，初始化Graphicbuffer*/
src_buf = GraphicBuffer_Init(SRC_WIDTH, SRC_HEIGHT, SRC_FORMAT);
dst_buf = GraphicBuffer_Init(DST_WIDTH, DST_HEIGHT, DST_FORMAT);

/*通过枚举值FILL_BUFF/EMPTY_BUFF，执⾏填充/清空Graphicbuffer*/
GraphicBuffer_Fill(src_buf, FILL_BUFF, 0);
if(MODE == MODE_BLEND)
    GraphicBuffer_Fill(dst_buf, FILL_BUFF, 1);
else
    GraphicBuffer_Fill(dst_buf, EMPTY_BUFF, 1);

/*填充rga_buffer_t结构体:src、dst*/
src = wrapbuffer_GraphicBuffer(src_buf);
dst = wrapbuffer_GraphicBuffer(dst_buf);
```

##### 5.3.1.2 Poubelle à eau {#5312-ahardwarebuffer}

Trois fonctions initialisent principalement AHardwareBuffer, le remplissent/le nettoient et peuplent rga_buffer_t.

```text
/*传⼊src/dst的宽、⾼、图像格式，初始化AHardwareBuffer*/
AHardwareBuffer_Init(SRC_WIDTH, SRC_HEIGHT, SRC_FORMAT, &src_buf);
AHardwareBuffer_Init(DST_WIDTH, DST_HEIGHT, DST_FORMAT, &dst_buf);

/*通过枚举值FILL_BUFF/EMPTY_BUFF，执⾏填充/清空AHardwareBuffer*/
AHardwareBuffer_Fill(&src_buf, FILL_BUFF, 0);
if(MODE == MODE_BLEND)
    AHardwareBuffer_Fill(&dst_buf, FILL_BUFF, 1);
else
    AHardwareBuffer_Fill(&dst_buf, EMPTY_BUFF, 1);

/*填充rga_buffer_t结构体:src、dst*/
src = wrapbuffer_AHardwareBuffer(src_buf);
dst = wrapbuffer_AHardwareBuffer(dst_buf);
```

#### 5.3.2 Affichage de l'aide {#532-display-help}

Utilisez la commande suivante pour obtenir de l'aide pour les tests.

```text
rgaImDemo -h
rgaImDemo --help
rgaImDemo
```

Après exécution réussie, utilisez la démo selon l'aide affichée:

```text
rk3399_Android10:/ # rgaImDemo
librga:RGA_GET_VERSION:3.02,3.020000
ctx=0x7864d7c520,ctx->rgaFd=3

=============================================================================================
   usage: rgaImDemo [--help/-h] [--while/-w=(time)] [--querystring/--querystring=<options>]
                    [--copy] [--resize=<up/down>] [--crop] [--rotate=90/180/270]
                    [--flip=H/V] [--translate] [--blend] [--cvtcolor]
                    [--fill=blue/green/red]
         --help/-h     Call help
         --while/w     Set the loop mode. Users can set the number of cycles by themselves.
         --querystring You can print the version or support information corresponding to the current version
of RGA according to the options.
                       If there is no input options, all versions and support information of the current
version of RGA will be printed.
                       <options>:
                       vendor           Print vendor information.
                       version          Print RGA version, and librga/im2d_api version.
                       maxinput         Print max input resolution.
                       maxoutput        Print max output resolution.
                       scalelimit       Print scale limit.
                       inputformat      Print supported input formats.
                       outputformat     Print supported output formats.
                       expected         Print expected performance.
                       all              Print all information.
         --copy        Copy the image by RGA.The default is 720p to 720p.
         --resize      resize the image by RGA.You can choose to up(720p->1080p) or down(720p->480p).
         --crop        Crop the image by RGA.By default, a picture of 300*300 size is cropped from (100,100).
         --rotate      Rotate the image by RGA.You can choose to rotate 90/180/270 degrees.

         --flip        Flip the image by RGA.You can choice of horizontal flip or vertical flip.
         --translate   Translate the image by RGA.Default translation (300,300).
         --blend       Blend the image by RGA.Default, Porter-Duff 'SRC over DST'.
         --cvtcolor    Modify the image format and color space by RGA.The default is RGBA8888 to NV12.
         --fill        Fill the image by RGA to blue, green, red, when you set the option to the corresponding
color.
=============================================================================================
```

Tout l'analyse d'argument est dans /librga/demo/im2d_api_demo/args.cpp.

#### 5.3.3 Exécuter la démo à plusieurs reprises {#533-run-the-demo-repeatedly}

Utilisez la commande suivante pour exécuter la démo à plusieurs reprises. La commande loop doit précéder tous les arguments. Le nombre d'itération est un int; l'intervalle par défaut est 200ms.

```text
rgaImDemo -w6 --copy
rgaImDemo --while=6 --copy
```

#### 5.3.4 Requête de la version RGA et support {#534-query-rga-version-and-support}

Utilisez la commande suivante pour demander des informations de version et de support :

```text
rgaImDemo --querystring
rgaImDemo --querystring=<options>
```

Cette commande accepte les options ; l'omission est par défaut =all. Options disponibles:

```text
options：
    =vendor             打印⼚商信息
    =version            打印版本信息
    =maxinput           打印⽀持的最⼤输⼊分辨率
    =maxoutput          打印⽀持的最⼤输出分辨率
    =scalelimit         打印⽀持的缩放倍数
    =inputformat        打印⽀持的输⼊格式
    =outputformat       打印⽀持的输出格式
    =expected           打印预期性能
    =all                打印所有信息
```

##### 5.3.4.1 Analyse du code {#5341-code-analysis}

Les arguments passés à main() sélectionnent l'information imprimée.

```text
/*将main()传参转化为QUERYSTRING_INFO枚举值*/
IM_INFO = (QUERYSTRING_INFO)parm_data[MODE_QUERYSTRING];
/*打印querystring()返回的字符串，即所需要的信息*/
printf("\n%s\n", querystring(IM_INFO));
```

#### 5.3.5 Échelle d'image {#535-image-scaling}

Utilisez la commande suivante pour tester l'échelle d'image.

```text
rgaImDemo --resize=up
rgaImDemo --resize=down
```

Cette fonction nécessite une option. Options disponibles:

```text
options：
    =up                 图像分辨率放⼤⾄1920x1080
    =down               图像分辨率缩⼩⾄720x480
```

##### 5.3.5.1 Analyse du code {#5351-code-analysis}

L'argument up/down vers main() sélectionne l'agrandissement ou la réduction. Réinitialisez et effacez le tampon pour le cas sélectionné, populez rga_buffer_t, puis passez les descripteurs dst et src finals à imresize().

```text
switch(parm_data[MODE_RESIZE])
{
    /*放⼤图像*/
    case IM_UP_SCALE :
        /*重新初始化Graphicbuffer为分辨率1920x1080对应⼤⼩*/
        dst_buf = GraphicBuffer_Init(1920, 1080, DST_FORMAT);
        /*清空buffer*/
        GraphicBuffer_Fill(dst_buf, EMPTY_BUFF, 1);
        /*重新填充存储dst数据的rga_buffer_t结构体*/
        dst = wrapbuffer_GraphicBuffer(dst_buf);
        break;

    case IM_DOWN_SCALE :
        /*重新初始化Graphicbuffer为分辨率1920x1080对应⼤⼩*/
        dst_buf = GraphicBuffer_Init(720, 480, DST_FORMAT);
        /*清空buffer*/
        GraphicBuffer_Fill(dst_buf, EMPTY_BUFF, 1);
        /*重新填充存储dst数据的rga_buffer_t结构体*/
        dst = wrapbuffer_GraphicBuffer(dst_buf);
        break;
}
/*将rga_buffer_t格式的结构体src、dst传⼊imresize()*/
STATUS = imresize(src, dst);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("resizing .... %s\n", imStrError(STATUS));
```

#### 5.3.6 Recadrage d'images {#536-image-cropping}

Utilisez la commande suivante pour tester le recadrage de l'image.

```text
rgaImDemo --crop
```

Aucune option n'est disponible. Par défaut, cultivez la région LT(100,100), RT(400,100), LB(100,400), RB(400,400).

##### 5.3.6.1 Analyse du code {#5361-code-analysis}

Attribuer les dimensions de la culture dans le im_rect décrivant le rectangle src, puis passer les structures rga_buffer_t tenant src et dst à imcrop().

```text
/*这⾥通过x、y确定裁剪顶点的坐标，width、height确定裁剪区域⼤⼩*/
src_rect.x      = 100;
src_rect.y      = 100;
src_rect.width  = 300;
src_rect.height = 300;

/*将im_rect格式的结构体src_rect与rga_buffer_t格式的结构体src、dst传⼊imcrop()*/
STATUS = imcrop(src, dst, src_rect);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("cropping .... %s\n", imStrError(STATUS));
```

#### 5.3.7 Rotation de l'image {#537-image-rotation}

Utilisez la commande suivante pour tester la rotation de l'image.

```text
rgaImDemo --rotate=90
rgaImDemo --rotate=180
rgaImDemo --rotate=270
```

Cette fonction nécessite une option. Options disponibles:

```text
options：
    =90                 图像旋转90° ，输出图像分辨率宽⾼交换
    =180                图像旋转180°，输出图像分辨率不变
    =270                图像旋转270°，输出图像分辨率宽⾼交换
```

##### 5.3.7.1 Analyse du code {#5371-code-analysis}

L'argument main() 90/180/270 sélectionne l'angle de rotation. Convertit-le en une valeur de dénombrement IM_USAGE et passe-la avec les structures src et dst rga_buffer_t à imrotate().

```text
/*将main()传参转化为IM_USAGE枚举值*/
ROTATE = (IM_USAGE)parm_data[MODE_ROTATE];

/*将标识旋转⻆度的IM_USAGE枚举值与rga_buffer_t格式的结构体src、dst⼀同传⼊imrotate()*/
STATUS = imrotate(src, dst, ROTATE);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("rotating .... %s\n", imStrError(STATUS));
```

#### 5.3.8 Rétroviseur d ' images {#538-image-mirroring}

Utilisez la commande suivante pour tester le miroir d'image.

```text
rgaImDemo --flip=H
rgaImDemo --flip=V
```

Cette fonction nécessite une option. Options disponibles:

```text
options：
    =H                  图像⽔平镜像翻转
    =V                  图像垂直镜像翻转
```

##### 5.3.8.1 Analyse du code {#5381-code-analysis}

L'argument main() H/V sélectionne la direction du miroir. Convertit-le en une valeur de dénombrement IM_USAGE et le passe avec les structures src et dst rga_buffer_t à imflip().

```text
/*将main()传参转化为IM_USAGE枚举值*/
FLIP = (IM_USAGE)parm_data[MODE_FLIP];

/*将标识镜像反转⽅向的IM_USAGE枚举值与rga_buffer_t格式的结构体src、dst⼀同传⼊imflip()*/
STATUS = imflip(src, dst, FLIP);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("flipping .... %s\n", imStrError(STATUS));
```

#### 5.3.9 Remplissage des couleurs {#539-color-filling}

Utilisez la commande suivante pour tester le remplissage de couleur.

```text
rgaImDemo --fill=blue
rgaImDemo --fill=green
rgaImDemo --fill=red
```

Une option est requise. La région par défaut remplie est LT(100,100), RT(400,100), LB(100,400), RB(400,400). Options disponibles:

```text
options：
    =blue               图像颜⾊填充为蓝⾊
    =green              图像颜⾊填充为绿⾊
    =red                图像颜⾊填充为红⾊
```

##### 5.3.9.1 Analyse du code {#5391-code-analysis}

L'argument main() (bule/vert/rouge, orthographe source) sélectionne la couleur de remplissage. Définissez les dimensions de remplissage dans le im_rect décrivant dst, convertissez l'argument en valeur de couleur hexadécimale, et passez-le avec la structure de rga_buffer_t dst à imfill().

```text
/*将main()传参转化为对应颜⾊的16进制数*/
COLOR = parm_data[MODE_FILL];

/*这⾥通过x、y确定裁剪顶点的坐标，width、height确定填充颜⾊区域⼤⼩*/
dst_rect.x      = 100;
dst_rect.y      = 100;
dst_rect.width  = 300;
dst_rect.height = 300;

/*将im_rect格式的结构体dst_rect、对应颜⾊的16进制数与rga_buffer_t格式的结构体src、dst⼀同传⼊imfill()*/
STATUS = imfill(dst, dst_rect, COLOR);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("filling .... %s\n", imStrError(STATUS));
```

#### 5.3.10 Traduction d'images {#5310-image-translation}

Utilisez la commande suivante pour tester la traduction d'image.

```text
rgaImDemo --translate
```

Aucune option n'est disponible. Le vertex de haut gauche par défaut est traduit en (300 300) : 300 pixels à droite et 300 pixels à terre.

##### 5.3.10.1 Analyse du code {#53101-code-analysis}

Réglez les décalages de traduction dans le im_rect décrivant le rectangle src et passez les structures src et dst rga_buffer_t à imtranslate().

```text
/*这⾥通过x、y确定平移后图像的顶点的坐标*/
src_rect.x = 300;
src_rect.y = 300;

/*将im_rect格式的结构体src_rect与rga_buffer_t格式的结构体src、dst⼀同传⼊imtranslate()*/
STATUS = imtranslate(src, dst, src_rect.x, src_rect.y);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("translating .... %s\n", imStrError(STATUS));
```

#### 5.3.11 Copie d'images {#5311-image-copying}

Utilisez la commande suivante pour tester la copie d'image.

```text
rgaImDemo --copy
```

Aucune option n'est disponible. Par défaut, copiez une image 1280x720 RGBA8888.

##### 5.3.11.1 Analyse du code {#53111-code-analysis}

Passez les structures rga_buffer_t contenant des données dst et src à imcopy().

```text
/*rga_buffer_t格式的结构体src、dst传⼊imcopy()*/
STATUS = imcopy(src, dst);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("copying .... %s\n", imStrError(STATUS));
```

#### 5.3.12 Composition de l'image {#5312-image-composition}

Utilisez la commande suivante pour tester la composition de l'image.

```text
rgaImDemo --blend
```

Aucune option n'est disponible. La source indique que le mode de composition par défaut est IM_ALPHA_BLEND_DST.

##### 5.3.12.1 Analyse du code {#53121-code-analysis}

Passer les structures rga_buffer_t qui détiennent des données dst et src à imblend().

```text
/*rga_buffer_t格式的结构体src、dst传⼊imblend()*/
STATUS = imblend(src, dst);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("blending .... %s\n", imStrError(STATUS));
```

#### 5.3.13 Conversion des formats d'images {#5313-image-format-conversion}

Utilisez la commande suivante pour tester la conversion du format image.

```text
rgaImDemo --cvtcolor
```

Aucune option n'est disponible. Par défaut, convertissez une image de 1280x720 de RGBA8888 en NV12.

##### 5.3.13.1 Analyse du code {#53131-code-analysis}

Définir les formats requis dans les membres de format de rga_buffer_t, puis passer les structures dst et src à imcvtcolor().

```text
/*将转换前后的格式赋值给对应的rga_buffer_t结构体的成员变量format*/
src.format = HAL_PIXEL_FORMAT_RGBA_8888;
dst.format = HAL_PIXEL_FORMAT_YCrCb_NV12;

/*将需要转换的格式与rga_buffer_t格式的结构体src、dst⼀同传⼊imcvtcolor()*/
STATUS = imcvtcolor(src, dst, src.format, dst.format);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("cvtcolor .... %s\n", imStrError(STATUS));
```

## Comparaison des sources: original anglais également étiqueté V2.2.7 {#source-comparison-english-original-also-labeled-v227}

Les définitions de source anglaise suivantes diffèrent de la source chinoise et sont conservées pour traçabilité, non pour mélange avec le code antérieur. Vérifier par rapport aux en-têtes SDK réels, aux versions librga et driver. La source anglaise omet les cinq structures OSD en chinois §§4.2.9-4.2.13 et les champs im_opt_t étendus; ces derniers sont entièrement inclus ci-dessus.

§3.20.1 implill: Anglais utilise buf, couleur par défaut 0x00000000 et pas de release_fence_fd; Chinois utilise dst, nécessite la couleur et ajoute release_fence_fd.

```text
IM_STATUS imfill(rga_buffer_t buf,
                 im_rect rect,
                 int color = 0x00000000,
                 int sync = 1);
```

§4.2.3 im_opt_t: la structure anglaise plus courte omet les champs chinois version, mosaic_mode, osd_config, intr_config et réserve.

```text
typedef struct im_opt {
    int color;                          /* color, used by color fill */
    im_colorkey_range colorkey_range;   /* range value of color key */
    im_nn_t nn;
    int rop_code;

    int priority;
    int core;
} im_opt_t;
```

§4.2.6 im_handle_param_t: Anglais utilise rga_memory_parm et width_stride/height_stride; Chinois utilise im_handle_param et largeur/hauteur. Les descriptions des paramètres anglais utilisent également width_stride/height_stride. Ne pas supposer l'équivalence ABI.

```text
typedef struct rga_memory_parm im_handle_param_t;

struct rga_memory_parm {
    uint32_t width_stride;
    uint32_t height_stride;
    uint32_t format;
};
```

§3.8.1 Imcopie: l'original anglais a une parenthèse de fermeture supplémentaire après la synchronisation = 1. L'original est conservé ci-dessous comme un problème; le texte précédent utilise la signature chinoise.

```text
IM_STATUS imcopy(const rga_buffer_t src,
                 rga_buffer_t dst,
                 int sync = 1),
                 int *release_fence_fd = NULL);
```

§ 3.15.1 imblend: Anglais srcA/dst correspond à chinois fg_image/bg_image; les noms de paramètres diffèrent.

```text
IM_STATUS imblend(const rga_buffer_t srcA,
                  rga_buffer_t dst,
                  int mode = IM_ALPHA_BLEND_SRC_OVER,
                  int sync = 1,
                  int *release_fence_fd = NULL);
```

§3.15.1 Imcomposite: srcA/srcB/dst correspondent à fg_image/bg_image/output_image chinois.

```text
IM_STATUS imcomposite(const rga_buffer_t srcA,
                      const rga_buffer_t srcB,
                      rga_buffer_t dst,
                      int mode = IM_ALPHA_BLEND_SRC_OVER,
                      int sync = 1,
                      int *release_fence_fd = NULL);
```

{% endraw %}
