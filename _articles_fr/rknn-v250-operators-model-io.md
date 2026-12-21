---
title: RKNN2 V2.5.0 · Modèle I/O, limites d'alignement et de convolution
description: RKNN2 V2.5.0 · Modèle I/O, limites d'alignement et de convolution · Paramètres et contraintes complets de l'opérateur à partir de la source V2.5.0.
excerpt: RKNN2 V2.5.0 · Modèle I/O, limites d'alignement et de convolution · Paramètres et contraintes complets de l'opérateur à partir de la source V2.5.0.
translation_key: rknn-v250-operators-model-io
slug: rknn-v250-operators-model-io
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- NPU
- V2.5.0
- RKNN2
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Cette référence de plate-forme RKNN2 V2.5.0 aide les développeurs ArmSoM à sélectionner et adapter les modèles. Il n'établit pas de support sur chaque carte ArmSoM: vérifier la carte SoC, Toolkit2, Runtime, pilote NPU et versions BSP. La source ne spécifie aucune version universelle du noyau Linux. Aucune validation matérielle ArmSoM n'a été effectuée.

Source: RKNN2 chinois et anglais, respectivement, pour les opérateurs et les contraintes. Le chinois suit l'édition chinoise; l'anglais, le russe et l'allemand suivent l'édition anglaise. Les contraintes liées à la plate-forme demeurent distinctes. Le PDF anglais contient des chiffres d'entrées-sorties et des tableaux de sortie chinois; leur provenance est conservée avec des tableaux localisés modifiables. Les orthographes sources comme ConvTranpose et les équations LSTM/GRU originales sont conservées; ces équations ne sont pas des corrections aux implémentations SDK.

Pages sources: CN 368-374; EN 378-384.

[Rockchip RKNN2](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

<details markdown="1">
<summary>Série de référence de l'opérateur</summary>

[RKNN2 V2.5.0 · RK3566/RK3568: Bases et convolution](/fr/articles/rknn-v250-operators-rk3566-rk3568-convolution/)

[RKNN2 V2.5.0 · RK3566/RK3568:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk3566-rk3568-recurrent-pooling/)

[RKNN2 V2.5.0 · RK3566/RK3568: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk3566-rk3568-shape-indexing/)

[RKNN2 V2.5.0 · RK3566/RK3568:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk3566-rk3568-activations-extensions/)

[RKNN2 V2.5.0 · RK3588: Bases et convolution](/fr/articles/rknn-v250-operators-rk3588-convolution/)

[RKNN2 V2.5.0 · RK3588:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk3588-recurrent-pooling/)

[RKNN2 V2.5.0 · RK3588: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk3588-shape-indexing/)

[RKNN2 V2.5.0 · RK3588:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk3588-activations-extensions/)

[RKNN2 V2.5.0 · RK3562: Bases et convolution](/fr/articles/rknn-v250-operators-rk3562-convolution/)

[RKNN2 V2.5.0 · RK3562:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk3562-recurrent-pooling/)

[RKNN2 V2.5.0 · RK3562: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk3562-shape-indexing/)

[RKNN2 V2.5.0 · RK3562:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk3562-activations-extensions/)

[RKNN2 V2.5.0 · RV1103/RV1106: Bases et convolution](/fr/articles/rknn-v250-operators-rv1103-rv1106-convolution/)

[RKNN2 V2.5.0 · RV1103/RV1106:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rv1103-rv1106-recurrent-pooling/)

[RKNN2 V2.5.0 · RV1103/RV1106: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rv1103-rv1106-shape-indexing/)

[RKNN2 V2.5.0 · RV1103/RV1106:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rv1103-rv1106-activations-extensions/)

[RKNN2 V2.5.0 · RK3576/RV1126B: Bases et convolution](/fr/articles/rknn-v250-operators-rk3576-rv1126b-convolution/)

[RKNN2 V2.5.0 · RK3576/RV1126B:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk3576-rv1126b-recurrent-pooling/)

[RKNN2 V2.5.0 · RK3576/RV1126B: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk3576-rv1126b-shape-indexing/)

[RKNN2 V2.5.0 · RK3576/RV1126B:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk3576-rv1126b-activations-extensions/)

[RKNN2 V2.5.0 · RK2118: Bases et convolution](/fr/articles/rknn-v250-operators-rk2118-convolution/)

[RKNN2 V2.5.0 · RK2118:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rk2118-recurrent-pooling/)

[RKNN2 V2.5.0 · RK2118: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rk2118-shape-indexing/)

[RKNN2 V2.5.0 · RK2118:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rk2118-activations-extensions/)

[RKNN2 V2.5.0 · RV1103B/RV1106B: Bases et convolution](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-convolution/)

[RKNN2 V2.5.0 · RV1103B/RV1106B:Réseaux renouvelables, arithmétiques et mise en commun](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-recurrent-pooling/)

[RKNN2 V2.5.0 · RV1103B/RV1106B: Formes, slices et transposes](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-shape-indexing/)

[RKNN2 V2.5.0 · RV1103B/RV1106B:Activités, normalisation et extensions](/fr/articles/rknn-v250-operators-rv1103b-rv1106b-activations-extensions/)

[RKNN2 V2.5.0 · Prise en charge et contraintes de l'opérateur CPU](/fr/articles/rknn-v250-operators-cpu/)

[RKNN2 V2.5.0 · Support et contraintes de l'opérateur GPU](/fr/articles/rknn-v250-operators-gpu/)

**RKNN2 V2.5.0 · Modèle I/O, limites d'alignement et de convolution**

</details>

{% raw %}

## Modèle I/S Limitations {#model-io-limitations}

## Limites d'entrée du modèle {#model-input-limitations}

1. Les contraintes d'alignement ne s'appliquent qu'à l'API à copie zéro; l'API normale n'a pas de telles contraintes.

2. L'exigence d'alignement de largeur d'entrée peut être interrogée à partir de l'attribut w\_stride de l'API à copie zéro. Note : w\_stride ne peut pas être modifié.

3. Seule la largeur d'entrée a des exigences d'alignement dans différentes conditions de canal; il n'y a pas d'autres contraintes.

4. Si la moyenne et l'échelle ne sont pas nécessaires pour l'entrée, définissez la moyenne à 0 et l'échelle à 1.

5. Si le canal &gt; 4, la moyenne/échelle utilise uniformément la première valeur, c'est-à-dire la moyenne\[↓] et l'échelle\[0\].

6. Si la première couche est de type flottant, il n'y a pas de fonctionnement quant.

7. RV1106/RV1103/RV1103B ne supporte pas les opérations moyennes/échelles/quantes du CPU.

8. Pour une utilisation détaillée, veuillez consulter "Rockchip\_RKNPU\_User\_Guide\_RKNN\_SDK".

## RK3566/RK3568 {#rk3566rk3568}

![Contraintes d'entrée de modèle à partir du PDF source](/assets/localized/figures/en/9e7fce8fd887d17b6d1e.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
|---|---|---|---|---|---|---|---|---|
| RK3566/RK3568 | Int8 | 4 | uint8 | NPU | 8 | 1 | A | Sans restriction |
| RK3566/RK3568 | Int8 | 4 | Int8 | NPU | 8 | 1 | A | Sans restriction |
| RK3566/RK3568 | Int8 | 4 | flotteur16 | CPU | 8 | 1 | A | Sans restriction |
| RK3566/RK3568 | Int8 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 8 | 1 | A | Sans restriction |
| RK3566/RK3568 | flotteur16 | 4 | uint8 | CPU | 4 | 1 | B | Sans restriction |
| RK3566/RK3568 | flotteur16 | 4 | Int8 | CPU | 4 | 1 | B | Sans restriction |
| RK3566/RK3568 | flotteur16 | 4 | flotteur16 | CPU | 4 | 1 | B | Sans restriction |
| RK3566/RK3568 | flotteur16 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 4 | 1 | B | Sans restriction |
| RK3566/RK3568 | Sans restriction | Pas 4 dimensions | Sans restriction | CPU | 1 | 1 | Sans restriction | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
|---|---|
| A (1) | largeur \* dilatation\_kernel\_h &lt; 1024 \* N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128) |
| A / Convolution de profondeur | N = 8 - CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128) |

| État | Formule |
|---|---|
| B (1) | largeur \* dilatation\_kernel\_h &lt; 1024 \* N |
| B (2) | largeur &lt;= 4096 |
| B/ Convolution | N = 8 - CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128) |
| B / Convolution de profondeur | N = 8 - CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 4096) |
| B / Convulsions/Déconvolution | N = 8 - CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128) |

## RK3588 {#rk3588}

![Contraintes d'entrée de modèle à partir du PDF source](/assets/localized/figures/en/b50420eb03e306bceffd.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
|---|---|---|---|---|---|---|---|---|
| RK3588 | Int8 | 4 | uint8 | NPU | 16 | 1 | A | Sans restriction |
| RK3588 | Int8 | 4 | Int8 | NPU | 16 | 1 | A | Sans restriction |
| RK3588 | Int8 | 4 | flotteur16 | CPU | 16 | 1 | A | Sans restriction |
| RK3588 | Int8 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 16 | 1 | A | Sans restriction |
| RK3588 | flotteur16 | 4 | uint8 | CPU | 8 | 1 | B | Sans restriction |
| RK3588 | flotteur16 | 4 | Int8 | CPU | 8 | 1 | B | Sans restriction |
| RK3588 | flotteur16 | 4 | flotteur16 | CPU | 8 | 1 | B | Sans restriction |
| RK3588 | flotteur16 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 8 | 1 | B | Sans restriction |
| RK3588 | Sans restriction | Pas 4 dimensions | Sans restriction | CPU | 1 | 1 | Sans restriction | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
|---|---|
| A (1) | largeur \* dilatation\_kernel\_h &lt;= 2048 \* N |
| A (2) | largeur &lt;= 8192 |
| A/ Convolution | N = 12 - MAX(CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 128), 3) |
| A / Convolution de profondeur | N = 12 - MAX(CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 2048), 3) |
| A/ConvTransposer/Déconvolution | N = 12 - MAX(CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 128), 3) |

| État | Formule |
|---|---|
| B (1) | largeur \* dilatation\_kernel\_h &lt;= 1024 \* N |
| B (2) | largeur &lt;= 8192 |
| B/ Convolution | N = 12 - MAX(CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 128), 3) |
| B / Convolution de profondeur | N = 12 - MAX(CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 2048), 3) |
| B / Convulsions/Déconvolution | N = 12 - MAX(CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 128), 3) |

## RV1103/RV1106 {#rv1103rv1106}

![Contraintes d'entrée de modèle à partir du PDF source](/assets/localized/figures/en/55dcc5a81691f0338d42.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
|---|---|---|---|---|---|---|---|---|
| RV1103/RV1106 | Int8 | 4 | uint8 | NPU | 16 | 1 | A | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
|---|---|
| A (1) | largeur \* dilatation\_kernel\_h &lt;= 2048 \* N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |

> L'en-tête original fait référence à la note 9, mais les notes d'entrée fournies ne sont que de 1 à 8. La note 9 n'a pas été trouvée et n'est pas inventée.

## RK3562 {#rk3562}

![Contraintes d'entrée de modèle à partir du PDF source](/assets/localized/figures/en/4e260903742a1124939b.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
|---|---|---|---|---|---|---|---|---|
| RK3562 | Int8 | 4 | uint8 | NPU | 16 | 1 | A | Sans restriction |
| RK3562 | Int8 | 4 | Int8 | NPU | 16 | 1 | A | Sans restriction |
| RK3562 | Int8 | 4 | flotteur16 | CPU | 16 | 1 | A | Sans restriction |
| RK3562 | Int8 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 16 | 1 | A | Sans restriction |
| RK3562 | flotteur16 | 4 | uint8 | CPU | 8 | 1 | B | Sans restriction |
| RK3562 | flotteur16 | 4 | Int8 | CPU | 8 | 1 | B | Sans restriction |
| RK3562 | flotteur16 | 4 | flotteur16 | CPU | 8 | 1 | B | Sans restriction |
| RK3562 | flotteur16 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 8 | 1 | B | Sans restriction |
| RK3562 | Sans restriction | Pas 4 dimensions | Sans restriction | CPU | 1 | 1 | Sans restriction | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
|---|---|
| A (1) | largeur \* dilatation\_kernel\_h &lt;= 2048 \* N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |

| État | Formule |
|---|---|
| B (1) | largeur \* dilatation\_kernel\_h &lt;= 2048 \* N |
| B (2) | largeur &lt;= 4096 |
| B/ Convolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |
| B / Convolution de profondeur | N = 8 - CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 4096) |
| B / Convulsions/Déconvolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |

## RK3576/RV1126B {#rk3576rv1126b}

![Contraintes d'entrée de modèle à partir du PDF source](/assets/localized/figures/en/d4f97bf9b07277ebace1.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
|---|---|---|---|---|---|---|---|---|
| RK3576/RV1126B | Int8 | 4 | uint8 | NPU | 16 | 1 | A | Sans restriction |
| RK3576/RV1126B | Int8 | 4 | Int8 | NPU | 16 | 1 | A | Sans restriction |
| RK3576/RV1126B | Int8 | 4 | flotteur16 | CPU | 16 | 1 | A | Sans restriction |
| RK3576/RV1126B | Int8 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 16 | 1 | A | Sans restriction |
| RK3576/RV1126B | flotteur16 | 4 | uint8 | CPU | 8 | 1 | B | Sans restriction |
| RK3576/RV1126B | flotteur16 | 4 | Int8 | CPU | 8 | 1 | B | Sans restriction |
| RK3576/RV1126B | flotteur16 | 4 | flotteur16 | CPU | 8 | 1 | B | Sans restriction |
| RK3576/RV1126B | flotteur16 | 4 | Autres types (l'alignement des entrées peut changer) | CPU | 8 | 1 | B | Sans restriction |
| RK3576/RV1126B | Sans restriction | Pas 4 dimensions | Sans restriction | CPU | 1 | 1 | Sans restriction | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
|---|---|
| A (1) | largeur \* dilatation\_kernel\_h &lt;= 2048 \* N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 2048) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |

| État | Formule |
|---|---|
| B (1) | largeur \* dilatation\_kernel\_h &lt;= 2048 \* N |
| B (2) | largeur &lt;= 4096 |
| B/ Convolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |
| B / Convolution de profondeur | N = 8 - MAX(CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 2048), 3) |
| B / Convulsions/Déconvolution | N = 12 - MAX(CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |

## RK2118 {#rk2118}

![Contraintes d'entrée de modèle à partir du PDF source](/assets/localized/figures/en/dde47a6f2a3dcfc0da65.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
|---|---|---|---|---|---|---|---|---|
| RK2118 | flotteur16 | 4 | flotteur16 | CPU | 4 | 1 | A | Sans restriction |
| RK2118 | flotteur16 | Pas 4 dimensions | flotteur16 | CPU | 1 | 1 | A | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
|---|---|
| A (1) | largeur \* dilatation\_kernel\_h &lt;= 2048 \* N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |

## RV1103B {#rv1103b}

![Contraintes d'entrée de modèle à partir du PDF source](/assets/localized/figures/en/8b6d874991154778cbf0.webp)

Transcription modifiable de l'original (cellules fusionnées élargies):

| Plateforme | Précision de la première couche | Dimensions d'entrée | Type d'entrée de première couche configuré | moyenne/échelle/quante moteur | alignement de largeur (éléments), canal=1,4 | alignement de largeur (éléments), canal | Limites de largeur, canal=1,4 | Limites de largeur, canal -1,4 |
|---|---|---|---|---|---|---|---|---|
| RV1103B/RV1106B | Int8 | 4 | uint8 | NPU | 8 | 1 | A | Sans restriction |
| RV1103B/RV1106B | Int8 | 4 | Int8 | NPU | 8 | 1 | A | Sans restriction |

Pour chaque type de convolution, la largeur/kernel_h/kernel_w doit satisfaire aux deux conditions ci-dessous. N doit être un entier de 1 à 7; les convolutions extérieures à cette plage ne sont pas supportées. N est calculé ci-dessous. L'image épeler dilation_kernel_h/w différemment de dilated_kernel_h/w dans le dernier chapitre; l'orthographe de l'image est conservée.

| État | Formule |
|---|---|
| A (1) | largeur \* dilatation\_kernel\_h &lt;= 2048 \* N |
| A (2) | largeur &lt;= 4096 |
| A/ Convolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |
| A / Convolution de profondeur | N = 8 - CEIL((dilatation\_kernel\_h \* dilatation\_kernel\_w) / 4096) |
| A/ConvTransposer/Déconvolution | N = 8 - MAX(CEIL((dilation\_kernel\_h \* dilatation\_kernel\_w) / 128), 2) |

> L'en-tête original fait référence à la note 9, mais les notes d'entrée fournies ne sont que de 1 à 8. La note 9 n'a pas été trouvée et n'est pas inventée.

## Limites de sortie du modèle {#model-output-limitations}

1. Si le type de tenseur de sortie est NHWC et que la conversion de sortie est mise en œuvre par le NPU, il y a des exigences d'alignement; les implémentations du CPU n'ont pas de exigences d'alignement.

2. Le type de précision de sortie int8/float16 indique le type de données de la sortie brute de la dernière couche du modèle.

3. Pour la sortie NCHW, si elle est mise en œuvre par le NPU avec l'interface à copie zéro, la taille de la mémoire de sortie doit être basée sur la taille demandée.

4. Pour la sortie NC1HWC2, la taille de mémoire de sortie doit être basée sur la taille demandée.

## RK3566/RK3568 {#rk3566rk3568-1}

| Plateforme | Précision de sortie du modèle | Dimensions des produits | Schéma de sortie | Alignement des canaux | Alignement H\*W |
|---|---|---|---|---|---|
| RK3566/RK3568 | Int8 | 4 | NCHW | Aucun | Aucun |
| RK3566/RK3568 | Int8 | 4 | NHWC | Pays alignés à 8 | Aucun |
| RK3566/RK3568 | Int8 | 4 | NC1HWC2 | Dernière convolution de couche: alignée à 16; non-convolution: alignée à 8 | Pays alignés à 4 |
| RK3566/RK3568 | Int8 | 4 | UNDEFINE | Aucun | Aucun |
| RK3566/RK3568 | flotteur16 | 4 | NCHW | Aucun | Aucun |
| RK3566/RK3568 | flotteur16 | 4 | NHWC | Pays alignés à 4 | Aucun |
| RK3566/RK3568 | flotteur16 | 4 | NC1HWC2 | Dernière convolution de la couche: alignée sur 8; non-convolution: alignée sur 4 | Pays alignés à 4 |
| RK3566/RK3568 | flotteur16 | 4 | UNDEFINE | Aucun | Aucun |
| RK3566/RK3568 | Sans restriction | Pas 4D | UNDEFINE | Aucun | Aucun |

## RK3588 {#rk3588-1}

| Plateforme | Précision de sortie du modèle | Dimensions des produits | Schéma de sortie | Alignement des canaux | Alignement H\*W |
|---|---|---|---|---|---|
| RK3588 | Int8 | 4 | NCHW | Aucun | Aucun |
| RK3588 | Int8 | 4 | NHWC | Alignement sur 16 | Aucun |
| RK3588 | Int8 | 4 | NC1HWC2 | Dernière convolution de couche: alignée à 32; non-convolution: alignée à 16 | Pays alignés à 4 |
| RK3588 | Int8 | 4 | UNDEFINE | Aucun | Aucun |
| RK3588 | flotteur16 | 4 | NCHW | Aucun | Aucun |
| RK3588 | flotteur16 | 4 | NHWC | Pays alignés à 8 | Aucun |
| RK3588 | flotteur16 | 4 | NC1HWC2 | Dernière convolution de couche: alignée à 16; non-convolution: alignée à 8 | Pays alignés à 4 |
| RK3588 | flotteur16 | 4 | UNDEFINE | Aucun | Aucun |
| RK3588 | Sans restriction | Pas 4D | UNDEFINE | Aucun | Aucun |

## RV1103/RV1106 {#rv1103rv1106-1}

| Plateforme | Précision de sortie du modèle | Dimensions des produits | Schéma de sortie | Alignement des canaux | Alignement H\*W |
|---|---|---|---|---|---|
| RV1103/RV1106 | Int8 | 4 | NC1HWC2 | Dernière convolution de couche: alignée à 32; non-convolution: alignée à 16 | Pays alignés à 4 |
| RV1103/RV1106 | Int8 | 4 | NHWC | Aucun | Aucun |

## RK3562 {#rk3562-1}

| Plateforme | Précision de sortie du modèle | Dimensions des produits | Schéma de sortie | Alignement des canaux | Alignement H\*W |
|---|---|---|---|---|---|
| RK3562 | Int8 | 4 | NCHW | Aucun | Aucun |
| RK3562 | Int8 | 4 | NHWC | Aucun | Aucun |
| RK3562 | Int8 | 4 | NC1HWC2 | Dernière convolution de couche: alignée à 32; non-convolution: alignée à 16 | Pays alignés à 4 |
| RK3562 | Int8 | 4 | UNDEFINE | Aucun | Aucun |
| RK3562 | flotteur16 | 4 | NCHW | Aucun | Aucun |
| RK3562 | flotteur16 | 4 | NHWC | Aucun | Aucun |
| RK3562 | flotteur16 | 4 | NC1HWC2 | Dernière convolution de couche: alignée à 16; non-convolution: alignée à 8 | Pays alignés à 4 |
| RK3562 | flotteur16 | 4 | UNDEFINE | Aucun | Aucun |
| RK3562 | Sans restriction | Pas 4D | UNDEFINE | Aucun | Aucun |

## RK3576/RV1126B {#rk3576rv1126b-1}

| Plateforme | Précision de sortie du modèle | Dimensions des produits | Schéma de sortie | Alignement des canaux | Alignement H\*W |
|---|---|---|---|---|---|
| RK3576/RV1126B | Int8 | 4 | NCHW | Aucun | Aucun |
| RK3576/RV1126B | Int8 | 4 | NHWC | Aucun | Aucun |
| RK3576/RV1126B | Int8 | 4 | NC1HWC2 | Dernière convolution de couche: alignée à 32; non-convolution: alignée à 16 | Pays alignés à 4 |
| RK3576/RV1126B | Int8 | 4 | UNDEFINE | Aucun | Aucun |
| RK3576/RV1126B | flotteur16 | 4 | NCHW | Aucun | Aucun |
| RK3576/RV1126B | flotteur16 | 4 | NHWC | Aucun | Aucun |
| RK3576/RV1126B | flotteur16 | 4 | NC1HWC2 | Dernière convolution de couche: alignée à 16; non-convolution: alignée à 8 | Pays alignés à 4 |
| RK3576/RV1126B | flotteur16 | 4 | UNDEFINE | Aucun | Aucun |
| RK3576/RV1126B | Sans restriction | Pas 4D | UNDEFINE | Aucun | Aucun |

## RK2118 {#rk2118-1}

| Plateforme | Précision de sortie du modèle | Dimensions des produits | Schéma de sortie | Alignement des canaux | Alignement H\*W |
|---|---|---|---|---|---|
| RK2118 | flotteur16 | 4 | NC1HWC2 | Dernière convolution de la couche: alignée sur 8; non-convolution: alignée sur 4 | Pays alignés à 4 |
| RK2118 | flotteur16 | 4 | NHWC | Aucun | Aucun |
| RK2118 | flotteur16 | Pas 4D | UNDEFINE | Aucun | Aucun |

## RV1103B/RV1106B {#rv1103brv1106b}

| Plateforme | Précision de sortie du modèle | Dimensions des produits | Schéma de sortie | Alignement des canaux | Alignement H\*W |
|---|---|---|---|---|---|
| RV1103B/RV1106B | Int8 | 4 | NC1HWC2 | Dernière convolution de couche: alignée sur 8; non-convolution: alignée sur 8 | Pays alignés à 4 |
| RV1103B/RV1106B | Int8 | 4 | NHWC | Aucun | Aucun |

## Notes spéciales {#special-notes}

## dilaté\_kernel\_h {#dilated_kernel_h}

dilaté\_kernel\_h = noyau\_h \* dilatations\_h - dilatations\_h + 1

## dilaté\_kernel\_w {#dilated_kernel_w}

dilaté\_kernel\_w = noyau\_w \* dilatations\_w - dilatations\_w + 1

{% endraw %}
