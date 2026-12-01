---
layout: article
title: RKNN Runtime C API V2.5.0 — Structures de multiplication des matrices
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-types-matmul
slug: rknn-v250-runtime-api-types-matmul
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Structures de multiplication des matrices Exclusivement paramètres, exemples et contraintes de la plate-forme
excerpt: RKNN Runtime C API V2.5.0 — Structures de multiplication des matrices Exclusivement paramètres, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-runtime-api-types-matmul/
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Portée et source de la plate-forme {#platform-scope-and-source}

Cet article suit le PDF du fournisseur RKNN V2.5.0. Seuls les puces et les interfaces listées dans la source sont en champ d'application. Pour une carte ArmSoM, vérifiez d'abord les versions SoC, NPU, Toolkit/Runtime, SDK/BSP et noyau. Aucune validation matérielle ArmSoM n'a été effectuée; les exemples de sources et les mesures ne sont pas des résultats de test ArmSoM.

## Navigation des séries {#series-navigation}

- [Platforms, en-têtes et liens](/fr/articles/rknn-v250-runtime-api-overview-linking/)
- [Propriété de mémoire et flux de copie générale/zéro](/fr/articles/rknn-v250-runtime-api-conventions-zero-copy/)
- [Drapeaux d'installation, de contexte et d'initialisation](/fr/articles/rknn-v250-runtime-api-device-context/)
- [Requêtes de modèle, de tenseur et de forme dynamique](/fr/articles/rknn-v250-runtime-api-query/)
- [Input, exécution, sortie et formes dynamiques](/fr/articles/rknn-v250-runtime-api-inference/)
- [Affichage et synchronisation de la mémoire du capteur](/fr/articles/rknn-v250-runtime-api-tensor-memory/)
- [APIs de multiplication de matrice et formes dynamiques](/fr/articles/rknn-v250-runtime-api-matmul/)
- [Inscription et attributs de l'opérateur personnalisé](/fr/articles/rknn-v250-runtime-api-custom-operators/)
- [Codes d'état, tenseurs, types de mémoire et d'extension](/fr/articles/rknn-v250-runtime-api-types-common/)
- [Structures de multiplication de matrice](/fr/articles/rknn-v250-runtime-api-types-matmul/)
- [Types d'opérateurs personnalisés et migration de l'API obsolète](/fr/articles/rknn-v250-runtime-api-types-custom-migration/)

{% raw %}

<!-- source EN p40 unit 449 -->

### 6.3. Structures de multiplication des matrices {#63-matrix-multiplication-structures}

<!-- source EN p40 unit 450 -->

### rknn_matmul_info {#rknn_matmul_info}

<!-- source EN p40 unit 451 -->

rknn_matmul_info indique les informations de spécification pour effectuer la multiplication matricielle, qui comprend la taille de la multiplication matricielle, le type de données et l'arrangement mémoire des matrices d'entrée et de sortie. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p40 unit 452 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| M | int32_t | Le nombre de lignes de la matrice A. |
| K | int32_t | Le nombre de colonnes de la matrice A. |
| N | int32_t | Le nombre de colonnes de la matrice B. |
| type | rknn_matmul_type | Type de données des matrices d'entrée et de sortie : RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32 : Indique que les matrices A et B sont de type float16 et que la matrice C est de type float; RKNN_INT8_MM_INT8_TO_INT32 : Indique que les matrices A et B sont de type int8, et la matrice C est de type int32; RKNN_INT8_MM_INT8_TO_INT8 : Indique que les matrices A et B sont de type int8, et la matrice C est de type int8; RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16 : indique que les matrices A et B sont de type float16 et que la matrice C est de type float16; RKNN_FLOAT16_MM_INT8_TO_FLOAT32 : indique que la matrice A est de type float16, la matrice B est de type int8, et la matrice C est de type float; RKNN_FLOAT16_MM_INT8_TO_FLOAT16 : indique que la matrice A est de type float16, la matrice B est de type float8, et la matrice C est de type float16; RKNN_FLOAT16_MM_INT4_TO_FLOAT32 : indique que la matrice A est de type float16, la matrice B est de type int4, et la matrice C est de type float; RKNN_FLOAT16_MM_INT4_TO_FLOAT16 : indique que la matrice A est de type float16, la matrice B est de type int4, et la matrice C est de type float16; RKNN_INT8_MM_INT8_TO_FLOAT32 : indique que les matrices A et B sont de type float8, et la matrice C est de type float; RKNN_INT4_MM_INT4_TO_INT16 : indique que les matrices A et B sont de type int4, et la matrice C est de type int16; RKNN_INT8_MM_INT4_TO_INT32 : indique que la matrice A est de type int8, la matrice B est de type int4, et la matrice C est de type int32; |
| B_layout | int16_t | La disposition de la mémoire de la matrice B. 0: Indique la forme [K,N]. RKNN_MM_LAYOUT_NORM : Indique que la matrice B est disposée selon la forme originale, c'est-à-dire la forme de KxN; RKNN_MM_LAYOUT_NATIVE : Indique que la matrice B est disposée selon une forme haute performance RKNN_MM_LAYOUT_TP_NORM : Matrix B est disposée selon la forme après Transpose, c'est-à-dire la ligne de forme de NxK |
| B_quant_type | int16_t | Spécifie le type de méthode de quantification pour la matrice B. RKNN_QUANT_TYPE_PER_LAYER_SYM: La matrice B est quantifiée symétriquement selon la méthode Per-Layer; RKNN_QUANT_TYPE_PER_LAYER_ASYM: La matrice B est quantifiée asymétriquement selon la méthode Per-Layer; RKNN_QUANT_TYPE_PER_CHANNEL_SYM: La matrice B est quantifiée symétriquement selon la méthode Per-Channel; RKNN_QUANT_TYPE_PER_CHANNEL_ASYM: indique que la matrice B est quantifiée asymétriquement dans le mode Per-Channel; RKNN_QUANT_TYPE_PER_GROUP_SYM: indique que la matrice B est quantifiée symétriquement en mode par groupe; RKNN_QUANT_TYPE_PER_GROUP_ASYM: La matrice B est quantifiée asymétriquement selon la méthode par groupe |
| AC_layout | int16_t | Spécifie comment les données sont disposées pour les matrices A et C. RKNN_MM_LAYOUT_NORM : Indique que les matrices A et C sont disposées dans leurs formes originales ; RKNN_MM_LAYOUT_NATIVE : Représente les matrices A et C disposées dans des formes à haute performance |
| AC_quant_type | int16_t | Spécifie le type de quantification des matrices A et C. RKNN_QUANT_TYPE_PER_LAYER_SYM : représente la quantification symétrique des matrices A et C dans une méthode par layer ; RKNN_QUANT_TYPE_PER_LAYER_ASYM : représente la quantisation asymétrique des matrices A et C dans la méthode par layer |
| iommu_domain_id | int32_t | L'index de l'IOMU porte sur le domaine spatial où réside le contexte matriciel. L'espace d'adresse IOMMU correspond au contexte un à un, et la taille de chaque espace d'adresse IOMMU est 4 GB. Ce paramètre est principalement utilisé lorsque les paramètres des matrices A, B et C sont grands et doivent être commutés vers un autre domaine après que le NPU ait alloué plus de 4 GB de mémoire dans un domaine. |
| group_size | int16_t | Le nombre d'éléments d'un groupe ne prend effet que lorsque la quantification du groupe est activée. |
| réservé | int8_t[] | Champ de réservation. |

<!-- source EN p42 unit 455 -->

### rknn_matmul_tensor_attr {#rknn_matmul_tensor_attr}

<!-- source EN p42 unit 456 -->

rknn_matmul_tensor_attr représente l'attribut de chaque tenseur de matrice, qui comprend le nom, la forme, la taille et le type de données de la matrice. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p42 unit 457 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom de la matrice. |
| n_dims | uint32_t | Nombre de dimensions de la matrice. |
| DIMNÉS | uint32_t[] | La forme de la matrice. |
| taille | uint32_t | la taille de la matrice. |
| type | rknn_tensor_type | Type de données de la matrice |

<!-- source EN p42 unit 458 -->

### rknn_matmul_io_attr {#rknn_matmul_io_attr}

<!-- source EN p42 unit 459 -->

rknn_matmul_io_attr représente les attributs de tous les tenseurs d'entrée et de sortie de la matrice, qui comprend les attributs des matrices A, B et C. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p42 unit 460 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| A | rknn_matmul_tensor_attr | L'attribut tenseur de la matrice A. |
| B | rknn_matmul_tensor_attr | L'attribut tenseur de la matrice B. |
| C | rknn_matmul_tensor_attr | L'attribut tenseur de la matrice C. |

<!-- source EN p42 unit 461 -->

### rknn_quant_params {#rknn_quant_params}

<!-- source EN p42 unit 462 -->

rknn_quant_params représente les paramètres de quantification de la matrice, y compris le nom et les pointeurs et longueurs des tableaux d'échelle et zero_point. name est utilisé pour identifier le nom de la matrice, qui peut être obtenu à partir de la structure rknn_matmul_io_attr obtenue lors de l'initialisation du contexte de la matrice. La définition de la structure est affichée dans le tableau suivant:

<!-- source EN p42 unit 463 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom de la matrice. |
| Échelle | flotteur* | Le pointeur de matrice de tableau d'échelle. |
| scale_len | int32_t | La longueur du tableau d'échelle de la matrice |
| zp | int32_t* | Le pointeur de tableau zero_point de la matrice |
| zp_len | int32_t | La longueur du tableau zero_point de la matrice |

<!-- source EN p42 unit 464 -->

### rknn_matmul_shape {#rknn_matmul_shape}

<!-- source EN p42 unit 465 -->

rknn_matmul_shape représente les M, K et N de multiplication matricielle d'une forme spécifique. Lors de l'initialisation du contexte de multiplication matricielle d'une forme dynamique, vous devez fournir le nombre de formes et utiliser le tableau de structure rknn_matmul_shape pour représenter toutes les formes d'entrée. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p42 unit 466 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| M | int32_t | Le nombre de lignes de la matrice A. |
| K | int32_t | Le nombre de colonnes de la matrice A. |
| N | int32_t | Le nombre de colonnes de la matrice C. |

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
