---
title: 'Rockchip RKNN API Runtime C: Référence complète pour les API de base, les opérateurs matmul et personnalisés'
description: RKNN C API V2.3.2 référence complète couvrant le support de la plate-forme, compilation, structures, paramètres, exemples et tous les codes d'erreur, avec des incohérences de source documentées.
translation_key: 094-rockchip-rknn-runtime-c-api
slug: 094-rockchip-rknn-runtime-c-api
lang: fr
date: '2026-10-22'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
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
- RKNN
- Durée
- NPU
- C API
keywords: ArmSoM Rockchip RKNN Durée d'exécution C API RK3588 RK3576
excerpt: RKNN C API V2.3.2 référence complète couvrant le support de la plate-forme, compilation, structures, paramètres, exemples et tous les codes d'erreur, avec des incohérences de source documentées.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RKNN API Runtime C: Référence complète pour les API de base, les opérateurs matmul et personnalisés

## applicabilité et source de ArmSoM {#armsom-applicability-and-source}

Les sources sont RK-YH-YF-413, V2.3.2 : 52 pages chinoises et 57 pages anglaises. Le chinois suit l'original chinois; l'anglais suit l'original anglais, entièrement traduit en russe et en allemand. Aucune des sources ne contient d'illustrations techniques ou de captures d'écran de code : toutes les tables techniques sont modifiables et tous les codes sont copiables; aucun chiffre n'est inventé. La portée source comprend RV1103/RV1103B/RV1106/RV1106B/RV1126B, RK2118, RK3562 et la série RK3566/RK3568/RK3576/RK3588, mais les API, requêtes et paramètres individuels ne sont pas pris en charge sur chaque plateforme; consulter chaque matrice de support. Il s'agit d'une référence d'adaptation de plate-forme ArmSoM seulement. Aucune carte spécifique, SDK/BSP, noyau / pilote combinaison a été vérifiée; correspond RKNPU Runtime, format de modèle et matériel NPU cible. Aucun code, matériel ou tests de performance n'ont été exécutés; les exemples sources ne sont pas des mesures ArmSoM.

Avertissement éditorial : DEVICE_MEM_INFO supporte les conflits de prose avec sa matrice. Certains noms INPUT/OUTPUT, les enums CPU/GPU et l'ordre de destruction à copie zéro sont également discutables. Les valeurs de source sont conservées ; ce n'est pas une correction exécutable vérifiée. Vérifiez les notes rédactionnelles et les en-têtes SDK réels avant d'utiliser des exemples.

[NOTES EDITORIELS](/docs/rockchip-rknn-runtime-c-api/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/)

<!-- source: EN PDF p6; unit 0 -->

## 1. Aperçu général {#1-overview}

<!-- source: EN PDF p6; unit 1 -->

L'API RKNN C est l'interface de langage C pour RKNPU Runtime (runtime library). En utilisant l'API RKNN C, les développeurs peuvent utiliser la puissance de calcul du NPU pour effectuer des tâches efficaces de calcul d'inférence ou de multiplication de matrices de modèles RKNN. Cet article explique chaque fonction, structure de données et définition de code de retour de l'API RKNN C.

<!-- source: EN PDF p6; unit 2 -->

## 2. Plateformes matérielles supportées {#2-supported-hardware-platforms}

<!-- source: EN PDF p6; unit 3 -->

Ce document s'applique aux plateformes matérielles suivantes:

<!-- source: EN PDF p6; unit 4 -->

RV1103

<!-- source: EN PDF p6; unit 5 -->

RV1103B

<!-- source: EN PDF p6; unit 6 -->

RV1106

<!-- source: EN PDF p6; unit 7 -->

RV1106B

<!-- source: EN PDF p6; unit 8 -->

RV1126B

<!-- source: EN PDF p6; unit 9 -->

RK2118

<!-- source: EN PDF p6; unit 10 -->

RK3562

<!-- source: EN PDF p6; unit 11 -->

Série RK3566

<!-- source: EN PDF p6; unit 12 -->

Série RK3568

<!-- source: EN PDF p6; unit 13 -->

Série RK3576

<!-- source: EN PDF p6; unit 14 -->

Série RK3588

<!-- source: EN PDF p7; unit 15 -->

## 3. Instructions de compilation RKNPU {#3-rknpu-compilation-instructions}

<!-- source: EN PDF p7; unit 16 -->

Lorsque les développeurs compilent des applications, ils doivent inclure le fichier d'en-tête où se trouve la fonction d'interface, et un lien vers la bibliothèque d'exécution RKNPU correspondante selon la plate-forme matérielle et le type de système utilisé. Ce qui suit décrit les fichiers d'en-tête de l'API RKNN C et les fichiers de bibliothèque d'exécution.

<!-- source: EN PDF p7; unit 17 -->

### 3.1 Fichiers d'en-tête de l'API RKNN C {#31-rknn-c-api-header-files}

<!-- source: EN PDF p7; unit 18 -->

Selon différentes caractéristiques fonctionnelles, l'interface de l'API RKNN C peut être divisée en trois parties. Les relations correspondantes entre les fonctions, les définitions de la structure des données et les fichiers d'en-tête de chaque partie sont les suivantes:

<!-- source: EN PDF p7; unit 19 -->

1\. -rknn_api.h , définit l'interface de base et la structure des données pour le déploiement du modèle RKNN.

<!-- source: EN PDF p7; unit 20 -->

2\. -rknn_matmul_api.h , définit l'interface de multiplication de matrice et la structure des données.

<!-- source: EN PDF p7; unit 21 -->

3\. -rknn_custom_op.h , définit l'interface d'opérateur et la structure des données.

<!-- source: EN PDF p7; unit 22 -->

### 3.2 Bibliothèque RKNPU pour Linux {#32-rknpu-runtime-library-for-linux}

<!-- source: EN PDF p7; unit 23 -->

1\. Pour les RK3562 , RK3566 série, RK3568 série, RK3576 série, RK3588 série et RV1126B plate-formes matérielles, le fichier de bibliothèque d'exécution RKNPU est librknnrt.so dans le &lt;sdk_path&gt;/rknpu2/runtime répertoire, où &lt;sdk_path&gt; est le chemin vers le kit de développement logiciel NPU Rockchip.

<!-- source: EN PDF p7; unit 24 -->

2\. Pour RV1106/RV1103/RV1106B/RV1103B plates-formes matérielles, le fichier de bibliothèque d'exécution RKNPU est librknnmrt.so dans le &lt;sdk_path&gt; /rknpu2/runtime répertoire.

<!-- source: EN PDF p7; unit 25 -->

### 3.3 Bibliothèque RKNPU pour Android {#33-rknpu-runtime-library-for-android}

<!-- source: EN PDF p7; unit 26 -->

Il y a deux façons d'appeler l'API RKNN sur la plate-forme Android:

<!-- source: EN PDF p7; unit 27 -->

1\. L'application peut lier directement librknnrt.so.

<!-- source: EN PDF p7; unit 28 -->

2\. Lien d'application vers librknn_api_android.so implémenté par HIDL sur la plate-forme Android.

<!-- source: EN PDF p7; unit 29 -->

Les appareils Android qui doivent passer le test CTS/VTS doivent utiliser l'API RKNN implémentée sur la base de la plate-forme Android HIDL (librknn_api_android.so n'inclut pas la multiplication de matrice et les fonctions d'opérateur personnalisées). Si le dispositif n'a pas besoin de passer le test CTS/VTS, il est recommandé d'utiliser directement librknnrt.so (y compris la multiplication matricielle et les fonctions d'opérateur personnalisées). Le lien vers chaque processus d'appel d'interface est plus court et peut fournir de meilleures performances.

<!-- source: EN PDF p7; unit 30 -->

Le code de l'API RKNN implémentée en utilisant Android HIDL est situé dans le répertoire fournisseur/rockchip/hardware/interfaces/réseaux neuronaux du

<!-- source: EN PDF p7; unit 31 -->

RK3562/RK3566/RK3568/RK3576/RK3588 Système Android SDK. Une fois le système Android compilé, une série de fichiers de bibliothèque liés à RKNPU sera générée (pour le développement d'applications, vous devez seulement lier et utiliser librknn_api_android.so), comme indiqué ci-dessous:

<!-- source: EN PDF p7; unit 32 -->

```c
/vendor/lib/librknn_api_android.so
/vendor/lib/librknnhal_bridge.rockchip.so
/vendor/lib64/librknn_api_android.so
/vendor/lib64/librknnhal_bridge.rockchip.so
/vendor/lib64/rockchip.hardware.neuralnetworks@1.0.so
/vendor/lib64/rockchip.hardware.neuralnetworks@1.0-adapter-helper.so
/vendor/lib64/hw/rockchip.hardware.neuralnetworks@1.0-impl.so
/vendor/bin/hw/rockchip.hardware.neuralnetworks@1.0-service
```

<!-- source: EN PDF p8; unit 33 -->

L'utilisateur peut aussi utiliser la commande suivante pour recompiler et générer la bibliothèque ci-dessus séparément.

<!-- source: EN PDF p8; unit 34 -->

```c
mmm vendor/rockchip/hardware/interfaces/neuralnetworks/ -j8
```

<!-- source: EN PDF p8; unit 35 -->

### 3.4 Bibliothèque RKNPU pour RK2118 {#34-rknpu-runtime-library-for-rk2118}

<!-- source: EN PDF p8; unit 36 -->

Pour la plate-forme matérielle RK2118, le fichier de bibliothèque d'exécution RKNPU est situé dans le SDK système du RK2118, veuillez consulter la section "Préparer RK2118 SDK" dans "Rockchip_RK2118_Quick_Start_RKNN_SDK_EN.pdf".

<!-- source: EN PDF p9; unit 37 -->

## 4. Description de l'API RKNN C {#4-rknn-c-api-description}

<!-- source: EN PDF p9; unit 38 -->

### 4.1 C Prise en charge de l'API de chaque plateforme matérielle {#41-c-api-support-of-each-hardware-platform}

<!-- source: EN PDF p9; unit 39 -->

En raison des différentes caractéristiques matérielles des différentes plateformes de puces, l'interface de l'API RKNN C et le support des paramètres d'interface sont également différents. L'interface API RKNN C de chaque plateforme matérielle est montrée dans

<!-- source: EN PDF p9; unit 40 -->

Tableau 4-1:

<!-- source: EN PDF p9; unit 41 -->

Tableau 4-1 Support de l'interface API RKNN C pour chaque plateforme matérielle

<!-- source: EN PDF p9,10; unit 42,43 -->

|  | API RKNN C | RV1126B/RK3562/RK3566/ RK3568 | RK3576/RK3588 | RV1106/RV1103/ RV1103B/RV1106B | RK2118 |
| --- | --- | --- | --- | --- | --- |
| 1 | rknn_init | √ | √ | √ | √ |
| 2 | rknn_set_core_mask | × | √ | × | × |
| 3 | rknn_dup_context | √ | √ | × | × |
| 4 | rknn_destroy | √ | √ | √ | √ |
| 5 | rknn_query | √ | √ | √ | √ |
| 6 | rknn_inputs_set | √ | √ | × | × |
| 7 | rknn_run | √ | √ | √ | √ |
| 8 | rknn_wait | × | × | × | × |
| 9 | rknn_outputs_get | √ | √ | × | × |
| 10 | rknn_outputs_release | √ | √ | × | × |
| 11 | rknn_create_mem_from_mb_blk | × | × | × | × |
| 12 | rknn_create_mem_from_phys | √ | √ | √ | √ |
| 13 | rknn_create_mem_from_fd | √ | √ | √ | × |
| 14 | rknn_create_mem | √ | √ | √ | √ |
| 15 | rknn_destroy_mem | √ | √ | √ | √ |
| 16 | rknn_set_weight_mem | √ | √ | √ | √ |
| 17 | rknn_set_internal_mem | √ | √ | √ | √ |
| 18 | rknn_set_io_mem | √ | √ | √ | √ |
| 19 | rknn_set_input_shapes | √ | √ | × | × |
| 20 | rknn_mem_sync | √ | √ | √ | √ |
| 21 | rknn_matmul_create | √ | √ | × | × |
| 22 | rknn_matmul_set_io_mem | √ | √ | × | × |
| 23 | rknn_matmul_set_core_mask | × | √ | × | × |
| 24 | rknn_matmul_run | √ | √ | × | × |
| 25 | rknn_matmul_destroy | √ | √ | × | × |
| 26 | rknn_register_custom_ops | √ | √ | × | × |
| 27 | rknn_custom_op_get_op_attr | √ | √ | × | × |
| 28 | rknn_set_batch_core_num | × | √ | × | × |
| 29 | rknn_matmul_set_quant_params | √ | √ | × | × |
| 30 | rknn_matmul_get_quant_params | √ | √ | × | × |
| 31 | rknn_matmul_create_dynamic_shape | √ | √ | × | × |
| 32 | rknn_matmul_set_dynamic_shape | √ | √ | × | × |
| 33 | rknn_B_normal_layout_to_native_layout | √ | √ | × | × |
| 34 | rknn_create_mem2 | √ | √ | √ | √ |

<!-- source: EN PDF p10; unit 44 -->

Les paramètres de requête pris en charge par chaque plateforme matérielle utilisant la fonction rknn_query sont présentés dans le tableau 4- 2:

<!-- source: EN PDF p10; unit 45 -->

Tableau 4-2 Paramètres de requête supportés par la fonction rknn_query sur chaque plateforme matérielle

<!-- source: EN PDF p10; unit 46 -->

|  | Params rknn_query | RV1126B/RK3562/RK3566/ RK3568 | RK3576/ RK3588 | RV1106/RV1103/ RV1103B/RV1106B/RK2118 |
| --- | --- | --- | --- | --- |
| 1 | RKNN_QUERY_IN_OUT_NUM | √ | √ | √ |
| 2 | RKNN_QUERY_INPUT_ATTR | √ | √ | √ |
| 3 | RKNN_QUERY_OUTPUT_ATTR | √ | √ | √ |
| 4 | RKNN_QUERY_PERF_DETAIL | √ | √ | × |
| 5 | RKNN_QUERY_PERF_RUN | √ | √ | × |
| 6 | RKNN_QUERY_SDK_VERSION | √ | √ | √ |
| 7 | RKNN_QUERY_MEM_SIZE | √ | √ | √ |
| 8 | RKNN_QUERY_CUSTOM_STRING | √ | √ | √ |
| 9 | RKNN_QUERY_NATIVE_INPUT_ATTR | √ | √ | √ |
| 10 | RKNN_QUERY_NATIVE_OUTPUT_ATTR | √ | √ | √ |
| 11 | RKNN_QUERY_NATIVE_NC1HWC2_INPUT_ATTR | √ | √ | √ |
| 12 | RKNN_QUERY_NATIVE_NC1HWC2_OUTPUT_ATTR | √ | √ | √ |
| 13 | RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR | √ | √ | √ |
| 14 | RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR | √ | √ | √ |
| 15 | RKNN_QUERY_INPUT_DYNAMIC_RANGE | √ | √ | × |
| 16 | RKNN_QUERY_DEVICE_MEM_INFO | × | × | √ |
| 17 | RKNN_QUERY_CURRENT_INPUT_ATTR | √ | √ | × |
| 18 | RKNN_QUERY_CURRENT_OUTPUT_ATTR | √ | √ | × |
| 19 | RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR | √ | √ | × |
| 20 | RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR | √ | √ | × |

<!-- source: EN PDF p10; unit 47 -->

### 4.2 Définition de la structure des données de base {#42-definition-of-basic-data-structcture}

<!-- source: EN PDF p10; unit 48 -->

#### rknn_sdk_version {#rknn_sdk_version}

<!-- source: EN PDF p10; unit 49 -->

La structure rknn_sdk_version est utilisée pour indiquer les informations de version du SDK RKNN. Le tableau suivant présente la définition:

<!-- source: EN PDF p10; unit 50 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| api_version | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Informations sur la version de l'API SDK. |
| drv_version | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Informations sur la version du pilote SDK. |

<!-- source: EN PDF p11; unit 51 -->

#### rknn_input_output_num {#rknn_input_output_num}

<!-- source: EN PDF p11; unit 52 -->

La structure rknn_input_output_num représente le nombre d'entrées et de sorties Tensor,Le tableau suivant montre la définition:

<!-- source: EN PDF p11; unit 53 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| n_input | uint32_t | Le nombre de tenseurs d'entrée. |
| n_output | uint32_t | Le nombre de tenseurs de sortie. |

<!-- source: EN PDF p11; unit 54 -->

#### rknn_input_range {#rknn_input_range}

<!-- source: EN PDF p11; unit 55 -->

La structure rknn_input_range représente une information de la liste de formes de support d'entrée. Il contient l'index d'entrée, le nombre de formes supportées, le format de mise en page des données, le nom et la liste de formes. La définition de la structure spécifique est présentée dans le tableau suivant:

<!-- source: EN PDF p11; unit 56 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| indice | uint32_t | La position de l'index de l'entrée. |
| shape_number | uint32_t | Le nombre de formes d'entrée supportées par le modèle RKNN. |
| FMt | rknn_tensor_format | Le format de mise en page des données correspondant à la forme. |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom de l'entrée. |
| dyn_range | uint32_t[][] | La liste de formes d'entrée, qui est un tableau bidimensionnel contenant plusieurs tableaux de formes, et la forme est stockée en premier. |
| n_dims | uint32_t | Le nombre de dimensions valables pour chaque tableau de forme. |

<!-- source: EN PDF p12; unit 57 -->

#### rknn_tensor_attr {#rknn_tensor_attr}

<!-- source: EN PDF p12; unit 58 -->

La structure rknn_tensor_attr représente l'attribut du Tensor du modèle. Le tableau suivant présente la définition:

<!-- source: EN PDF p12,13; unit 59,60 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| indice | uint32_t | Indique la position de l'index de l'entrée et de la sortie Tensor. |
| n_dims | uint32_t | Le nombre de dimensions de Tensor. |
| DIMNÉS | uint32_t[] | Valeurs pour chaque dimension. |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Nom de la tente. |
| n_elems | uint32_t | Le nombre d'éléments de données Tensor. |
| taille | uint32_t | La taille de mémoire des données Tensor. |
| FMt | rknn_tensor_format | Le format de la dimension Tensor, a le format suivant: RKNN_TENSOR_NCHW, RKNN_TENSOR_NHWC, RKNN_TENSOR_NC1HWC2 |
| type | rknn_tensor_type | Type de données de tension, a les types de données suivants: RKNN_TENSOR_FLOAT32, RKNN_TENSOR_FLOAT16, RKNN_TENSOR_INT8, RKNN_TENSOR_UINT8, RKNN_TENSOR_INT16, RKNN_TENSOR_UINT16, RKNN_TENSOR_INT32, RKNN_TENSOR_INT64, RKNN_TENSOR_BOOL |
| qnt_type | rknn_tensor_qnt_type | Type de quantification de tension, a les types suivants de quantification: RKNN_TENSOR_QNT_NONE: Non quantifié; RKNN_TENSOR_QNT_DFP: Quantification dynamique de points fixes; RKNN_TENSOR_QNT_AFFINE_ASYMMETRIC: Quantification asymétrique. |
| La | int8_t | RKNN_TENSOR_QNT_DFP : paramètre de quantification. |
| Échelle | flotteur | RKNN_TENSOR_QNT_AFFINE_ASYMMETRIC : paramètre de quantification. |
| w_stride | uint32_t | Le nombre de pixels qui stockent en fait une ligne de données d'image, qui est égale au nombre de pixels de données valides dans une ligne + le nombre de pixels invalides qui sont remplis pour le matériel de sauter rapidement à la ligne suivante (unité: par pixel) . |
| size_with_stride | uint32_t | La taille réelle des octets des données d'image (y compris la taille des octets des pixels non valides remplis). |
| pass_through | uint8_t | 0: signifie données non converties. 1 : signifie les données converties, Note : La conversion comprend la normalisation et la quantification. |
| h_stride | uint32_t | Ceci est utilisé uniquement dans le contexte de l'entrée multi-lots et peut être défini par les utilisateurs. L'objectif de cette option est de permettre au NPU de lire correctement le début de l'adresse mémoire pour chaque lot. Il est équivalent à la hauteur d'entrée du modèle original + le nombre de pixels invalides qui sont remplis pour le matériel de sauter rapidement à la ligne suivante. Si sa valeur est 0, elle est la même que la hauteur d'entrée du modèle (unité: par pixel). |

<!-- source: EN PDF p13; unit 61 -->

#### rknn_perf_detail {#rknn_perf_detail}

<!-- source: EN PDF p13; unit 62 -->

La structure rknn_perf_detail représente les détails de performance du modèle. La définition de la structure est présentée dans le tableau suivant : (Note : RV1106/RV1103/RV1106B/RV1103B/RK2118 non pris en charge)

<!-- source: EN PDF p13; unit 63 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| perf_data | ombilical | Les détails de performance contiennent le temps d'exécution de chaque couche du réseau stocké dans le type de chaîne. |
| data_len | uint64_t | La longueur des données du type de chaîne de caractères perf_data. |

<!-- source: EN PDF p13; unit 64 -->

#### rknn_perf_run {#rknn_perf_run}

<!-- source: EN PDF p13; unit 65 -->

La structure rknn_perf_run représente le temps d'inférence total du modèle. La définition de la structure est présentée dans le tableau suivant : (Note : RV1106/RV1103/RV1106B/RV1103B/RK2118 non pris en charge)

<!-- source: EN PDF p13; unit 66 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| run_duration | int64_t | La durée totale d'inférence du réseau (sans tenir compte de la mise en valeur des entrées/sorties) en microsecondes. |

<!-- source: EN PDF p14; unit 67 -->

#### rknn_mem_size {#rknn_mem_size}

<!-- source: EN PDF p14; unit 68 -->

La structure rknn_mem_size représente l'allocation de mémoire lorsque le modèle est initialisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p14; unit 69 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| total_weight_size | uint32_t | La taille de mémoire allouée pour les poids du réseau. |
| total_internal_size | uint32_t | La taille de mémoire allouée pour la tenseur interne du réseau. |
| total_dma_allocated_size | uint64_t | Toute la taille de mémoire dma allouée au réseau. |
| total_sram_size | uint32_t | Seulement pour RK3588, taille de mémoire de SRAM réservée au NPU (Voir le &lt;&lt;RK3588_NPU_SRAM_usage.md&gt;&gt; pour plus de détails) . |
| free_sram_size | uint32_t | Seulement pour RK3588, le SRAM actuel disponible (voir le &lt;&lt;RK3588_NPU_SRAM_usage.md&gt;&gt; pour plus de détails) . |
| réservé[12] | uint32_t | Réserve. |

<!-- source: EN PDF p14; unit 70 -->

#### rknn_tensor_mem {#rknn_tensor_mem}

<!-- source: EN PDF p14; unit 71 -->

La structure rknn_tensor_mem représente les informations de mémoire tensor. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p14; unit 72 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| virt_addr | vide* | L'adresse virtuelle du tenseur. |
| phys_addr | uint64_t | L'adresse physique du tenseur. |
| fd | int32_t | Le descripteur du fichier de tenseur. |
| décaissé | int32_t | Le décalage de fd et adresse virtuelle. |
| taille | uint32_t | La taille réelle du tenseur. |
| drapeaux | uint32_t | rknn_tensor_mem a le type de drapeaux suivant : RKNN_TENSOR_MEMORY_FALGS_ALLOC_INSIDE : indique que la structure rknn_tensor_mem est créée pendant l'exécution ; RKNN_TENSOR_MEMORY_FLAGS_FROM_FD : Il représente la rknn_tensor_mem créée par fd ; RKNN_TENSOR_MEMORY_FLAGS_FROM_PHYS : Il représente la rknn_tensor_mem créée par adresse physique ; L'utilisateur n'a pas besoin de prêter attention aux drapeaux. |
| priv_data | vide* | données privées. |

<!-- source: EN PDF p15; unit 73 -->

#### rknn_input {#rknn_input}

<!-- source: EN PDF p15; unit 74 -->

La structure rknn_input représente une entrée de données dans le modèle, utilisée comme paramètre pour la fonction rknn_inputs_set. Le tableau suivant présente la définition:

<!-- source: EN PDF p15; unit 75 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| indice | uint32_t | La position de l'index de cette entrée. |
| buf | vide* | Le pointeur du tampon de données d'entrée. |
| taille | uint32_t | La taille de mémoire du tampon de données d'entrée. |
| pass_through | uint8_t | Lorsque le paramètre est 1, buf sera directement réglé sur le nœud d'entrée du modèle sans pré-traitement. |
| type | rknn_tensor_type | Le type de données d'entrée. |
| FMt | rknn_tensor_format | Format des données d'entrée. |

<!-- source: EN PDF p15; unit 76 -->

#### rknn_output {#rknn_output}

<!-- source: EN PDF p15; unit 77 -->

La structure rknn_output représente une sortie de données du modèle, utilisée comme paramètre pour la fonction rknn_outputs_get. Cette structure sera assignée avec les données après avoir appelé rknn_outputs_get. Le tableau suivant présente la définition de chaque membre de rknn_output:

<!-- source: EN PDF p15; unit 78 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| want_float | uint8_t | Indique si les données de sortie doivent être converties en type flotteur, ce champ est défini par l'utilisateur. |
| is_prealloc | uint8_t | Indique si le tampon qui stocke les données de sortie est pré-attribué, ce champ est défini par l'utilisateur. |
| indice | uint32_t | La position de l'index de cette sortie, ce champ est défini par l'utilisateur, ce champ est retourné par l'interface. |
| buf | vide* | Le pointeur pointant vers le tampon de données de sortie, ce champ est retourné par l'interface. |
| taille | uint32_t | Taille du tampon de données de sortie en octet, ce champ est retourné par l'interface. |

<!-- source: EN PDF p16; unit 79 -->

#### rknn_init_extend {#rknn_init_extend}

<!-- source: EN PDF p16; unit 80 -->

La structure rknn_init_extend représente l'information étendue lorsque le modèle est initialisé. Il n'est pas disponible actuellement sur RV1106/RV1103/RV1106B/RV1103B/RK2118. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p16; unit 81 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| Ctx | rknn_context | L'objet initialisé rknn_context. |
| real_model_offset | int32_t | Le vrai décalage qui est dans le fichier modèle .rknn. Valable uniquement lorsque l'on utilise le chemin de fichier comme paramètre initialisé ou tampon modèle à copie zéro. |
| real_model_size | uint32_t | La taille réelle du fichier modèle rknn. Valable uniquement lorsque l'on utilise le chemin de fichier comme paramètre initialisé ou tampon modèle à copie zéro. |
| model_buffer_fd | int32_t | Le fd représenté par la mémoire de modèle attribuée par le NPU après initialisation avec le drapeau RKNN_FLAG_MODEL_BUFFER_ZERO_COPY. |
| model_buffer_flags | uint32_t | Le drapeau de mémoire représenté par la mémoire du modèle attribuée par le NPU après initialisation avec le drapeau RKNN_FLAG_MODEL_BUFFER_ZERO_COPY. |
| réservé | uint8_t[] | Les données réservées. |

<!-- source: EN PDF p16; unit 82 -->

#### rknn_run_extend {#rknn_run_extend}

<!-- source: EN PDF p16; unit 83 -->

La structure rknn_run_extend représente l'information étendue lors de l'inférence du modèle. Il n'est pas disponible actuellement. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p16; unit 84 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| frame_id | uint64_t | L'indice de cadre de l'inférence actuelle. |
| non_block | int32_t | 0 signifie le mode de blocage, 1 signifie le mode non-bloquant, le mode non-bloquant signifie que l'appel rknn_run retourne immédiatement. |
| timeout_ms | int32_t | Le délai de l'inférence en millisecondes. |
| fence_fd | int32_t | Pour l'inférence non-blocage (Non disponible) . |

<!-- source: EN PDF p16; unit 85 -->

#### rknn_output_extend {#rknn_output_extend}

<!-- source: EN PDF p16; unit 86 -->

La structure rknn_output_extend signifie obtenir l'information étendue de la sortie. Il n'est pas disponible actuellement. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p16; unit 87 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| frame_id | int32_t | L'indice de trame du résultat de sortie. |

<!-- source: EN PDF p17; unit 88 -->

#### rknn_custom_string {#rknn_custom_string}

<!-- source: EN PDF p17; unit 89 -->

La structure rknn_custom_string représente la chaîne personnalisée définie par l'utilisateur lors de la conversion du modèle RKNN. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p17; unit 90 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| chaîne | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Chaîne définie par l'utilisateur. |

<!-- source: EN PDF p18; unit 91 -->

### 4.3 Description de l'API de base {#43-description-of-basic-api}

<!-- source: EN PDF p18; unit 92 -->

#### rknn_init {#rknn_init}

<!-- source: EN PDF p18; unit 93 -->

La fonction d'initialisation rknn_init est de créer un objet rknn_context, de charger le modèle RKNN et d'effectuer des comportements d'initialisation spécifiques basés sur les structures de drapeau et rknn_init_extend.

<!-- source: EN PDF p18; unit 94 -->

| API | rknn_init |
| --- | --- |
| Descriptif | Initialiser le contexte de rknn. |
| Paramètres | rknn_context *contexte : Le pointeur de l'objet rknn_context. |
|  | vide *modèle: Données binaires pour le modèle RKNN ou le chemin du modèle RKNN. Lorsque la taille du paramètre est supérieure à 0, le modèle représente les données binaires; lorsque la taille du paramètre est égale à 0, le modèle représente le chemin du modèle RKNN. |
|  | Taille uint32_t : Lorsque le modèle est stocké dans des données binaires, il indique la taille du modèle. La taille est 0 lorsque le modèle est donné comme chemin. |
|  | Flag uint32_t : Flag d'initialisation, le comportement d'initialisation par défaut doit être réglé à 0. |
|  | rknn_init_extend: L'information étendue pendant l'initialisation spécifique. Il est actuellement désactivé, ce qui indique que cela doit être passé par la NULL. Si vous utilisez le poids de partage, il doit passer le pointeur d'un autre rknn_context pointant vers un autre modèle. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p18; unit 95 -->

Code de l'échantillon:

<!-- source: EN PDF p18; unit 96 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
```

<!-- source: EN PDF p18; unit 97 -->

Chaque drapeau d'initialisation est expliqué comme suit:

<!-- source: EN PDF p18; unit 98 -->

RKNN_FLAG_COLLECT_PERF_MASK: utilisé pour interroger l'heure de chaque couche du réseau au moment de l'exécution;

<!-- source: EN PDF p18; unit 99 -->

RKNN_FLAG_MEM_ALLOC_OUTSIDE : utilisé pour indiquer que la mémoire tenseur entrée, sortie, poids et intermédiaire du modèle sont tous attribués par l'utilisateur. Elle a principalement deux fonctions :

<!-- source: EN PDF p18; unit 100 -->

1\. Toute la mémoire est attribuée par l'utilisateur, ce qui facilite l'arrangement global de la mémoire du système entier.

<!-- source: EN PDF p18; unit 101 -->

2\. Utilisé pour la réutilisation de mémoire, en particulier pour des situations comme RV1106/RV1103/RV1106B/RV1103B/RK2118 où la mémoire est extrêmement serrée.

<!-- source: EN PDF p18; unit 102 -->

Supposons qu'il y a deux modèles, le modèle A et le modèle B. Ces deux modèles sont conçus pour fonctionner en série, de sorte que la mémoire des tenseurs intermédiaires des deux modèles peut être réutilisée. Le code de l'échantillon est le suivant:

<!-- source: EN PDF p18,19; unit 103,104 -->

```c
rknn_context ctx_a, ctx_b;

rknn_init(&ctx_a, model_path_a, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_a, RKNN_QUERY_MEM_SIZE, &mem_size_a, sizeof(mem_size_a));

rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_b, RKNN_QUERY_MEM_SIZE, &mem_size_b, sizeof(mem_size_b));
max_internal_size = MAX(mem_size_a.total_internal_size, mem_size_b.total_internal_size);
internal_mem_max = rknn_create_mem(ctx_a, max_internal_size);

internal_mem_a = rknn_create_mem_from_fd(ctx_a, internal_mem_max->fd,
    internal_mem_max->virt_addr, mem_size_a.total_internal_size, 0);
rknn_set_internal_mem(ctx_a, internal_mem_a);

internal_mem_b = rknn_create_mem_from_fd(ctx_b, internal_mem_max->fd,
    internal_mem_max->virt_addr, mem_size_b.total_internal_size, 0);
rknn_set_internal_mem(ctx_b, internal_mem_b);
```

<!-- source: EN PDF p19; unit 105 -->

RKNN_FLAG_SHARE_WEIGHT_MEM: Poids utilisé pour partager le poids d'un autre modèle. Principalement utilisée pour simuler l'entrée de modèle de longueur variable (cette fonction est remplacée par la fonction de forme dynamique après que la version RKNPU soit supérieure ou égale à 1.5.0). Par exemple, pour certains modèles de parole, la longueur d'entrée est variable, mais comme le NPU ne peut pas supporter l'entrée de longueur variable, il est nécessaire de générer plusieurs modèles RKNN avec des résolutions différentes. Parmi eux, un seul modèle RKNN conserve des poids complets, et les autres modèles RKNN n'ont pas de poids. Lors de l'initialisation d'un modèle RKNN non pondéré, l'utilisation de ce drapeau permet au contexte actuel de partager les poids du modèle RKNN complet. En supposant que deux modèles avec les résolutions A et B sont nécessaires, le processus d'utilisation est le suivant :

<!-- source: EN PDF p19; unit 106 -->

1\. Utilisez RKNN-Toolkit2 pour générer un modèle avec la résolution A.

<!-- source: EN PDF p19; unit 107 -->

2\. Utilisez RKNN-Toolkit2 pour générer un modèle avec résolution B sans poids. Dans rknn.config(), remove_weight doit être réglé à True. L'objectif principal est de réduire la taille du modèle B.

<!-- source: EN PDF p19; unit 108 -->

3\. Sur le tableau, initialiser le modèle A normalement.

<!-- source: EN PDF p19; unit 109 -->

4\. Initialiser le modèle B à travers les drapeaux de RKNN_FLAG_SHARE_WEIGHT_MEM.

<!-- source: EN PDF p19; unit 110 -->

5\. D'autres devraient être utilisés de la manière originale. Le code de référence de la carte est le suivant:

<!-- source: EN PDF p19; unit 111 -->

```c
rknn_context ctx_a, ctx_b;
rknn_init(&ctx_a, model_path_a, 0, 0, NULL);

rknn_init_extend extend;
extend.ctx = ctx_a;
rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_SHARE_WEIGHT_MEM, &extend);
```

<!-- source: EN PDF p19; unit 112 -->

RKNN_FLAG_COLLECT_MODEL_INFO_ONLY: utilisé pour initialiser un contexte vide. Il ne peut appeler l'interface rknn_query que pour interroger la taille totale de la mémoire de poids du modèle et la taille totale du tenseur intermédiaire, mais ne peut pas effectuer d'inférence;

<!-- source: EN PDF p19; unit 113 -->

RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE : Indique que l'utilisateur attribue le tenseur intermédiaire du modèle. Il est souvent utilisé par l'utilisateur pour gérer et réutiliser la mémoire de tenseur intermédiaire entre plusieurs modèles;

<!-- source: EN PDF p19; unit 114 -->

RKNN_FLAG_EXECUTE_FALLBACK_PRIOR_DEVICE_GPU : Indique que tous les calques non supportés par le NPU sont préférés pour fonctionner sur le GPU, mais il n'est pas garanti pour fonctionner sur le GPU. Le dispositif de secours réel dépend du support d'exécution pour l'opérateur;

<!-- source: EN PDF p19; unit 115 -->

RKNN_FLAG_ENABLE_SRAM: Indique que la mémoire de tenseur intermédiaire est attribuée sur SRAM autant que possible;

<!-- source: EN PDF p19; unit 116 -->

RKNN_FLAG_SHARE_SRAM: utilisé pour le contexte actuel pour essayer de partager l'espace d'adresse mémoire SRAM d'un autre contexte. Il est nécessaire que l'indicateur RKNN_FLAG_ENABLE_SRAM soit activé lorsque le contexte actuel est initialisé;

<!-- source: EN PDF p20; unit 117 -->

RKNN_FLAG_DISABLE_PROC_HIGH_PRIORITY : Indique que le contexte actuel utilise la priorité par défaut du processus. Si ce drapeau n'est pas défini, la valeur du processus est -19;

<!-- source: EN PDF p20; unit 118 -->

RKNN_FLAG_DISABLE_FLUSH_INPUT_MEM_CACHE : L'exécution ne fait pas rincer le cache de tenseur d'entrée, l'utilisateur doit s'assurer que le tenseur d'entrée a rincé le cache avant d'appeler rknn_run.

<!-- source: EN PDF p20; unit 119 -->

RKNN_FLAG_DISABLE_FLUSH_OUTPUT_MEM_CACHE: L'exécution n'efface pas activement le cache de tenseur de sortie. Dans ce cas, l'accès direct à output_mem-&gt;virt_addr par l'utilisateur peut entraîner des problèmes de cohérence du cache. Si l'utilisateur a l'intention d'utiliser output_mem-&gt;virt_addr, il est nécessaire d'utiliser rknn_mem_sync(ctx, mem, RKNN_MEMORY_SYNC_FROM_DEVICE) pour rafraîchir le cache. Ce drapeau est généralement utilisé lorsque les données de sortie du NPU ne sont pas accessibles par le CPU, comme lorsque les données de sortie sont accessibles par le GPU ou RGA.

<!-- source: EN PDF p20; unit 120 -->

RKNN_FLAG_MODEL_BUFFER_ZERO_COPY : Cela signifie que le tampon du modèle entrant de l'interface rknn_init est la mémoire attribuée par l'interface rknn_create_mem ou rknn_create_mem2, et que le tampon du modèle n'a pas besoin d'être copié une fois à l'intérieur de l'exécution pour réduire l'occupation de la mémoire de l'exécution, mais l'utilisateur doit s'assurer que la mémoire du modèle est valide avant la destruction du contexte. Et libérer cette mémoire après avoir détruit le contexte. Lorsque vous initialisez un contexte, rknn_init les paramètres rknn_init_extend de l'interface, dont les membres real_model_offset, real_model_size, model_buffer_fd et model_buffer_flags rknn_tensor_mem retournés sur la base de l'interface rknn_create_mem2.

<!-- source: EN PDF p20; unit 121 -->

RKNN_MEM_FLAG_ALLOC_NO_CONTEXT : Lorsque vous répartissez la mémoire à l'aide d'interfaces rknn_create_mem2, après avoir défini ce drapeau, le paramètre ctx est autorisé à être 0 ou NULL. Ainsi, l'utilisateur peut obtenir la mémoire attribuée par le pilote NPU avant d'initialiser n'importe quel contexte, et la structure de mémoire retournée doit être libérée en utilisant l'interface rknn_destroy_mem, et l'interface libérée peut utiliser n'importe quel contexte comme paramètre. Exemple de code tel que:

<!-- source: EN PDF p20; unit 122 -->

```c
 rknn_tensor_mem* model_mem = rknn_create_mem2(ctx, model_size,
RKNN_MEM_FLAG_ALLOC_NO_CONTEXT);
 memcpy(model_mem->virt_addr, model_data, model_size);
 rknn_init_extend init_ext;
 memset(&init_ext, 0, sizeof(rknn_init_extend));
 init_ext.real_model_offset = 0;
 init_ext.real_model_size = model_size;
 init_ext.model_buffer_fd = model_mem->fd;
 init_ext.model_buffer_flags = model_mem->flags;
 int ret = rknn_init(&ctx, model_mem->virt_addr, model_size, RKNN_FLAG_MODEL_BUFFER_ZERO_COPY,
&init_ext);

 // do rknn inference...

 rknn_destroy_mem(ctx, model_mem);
 rknn_destroy(ctx);
```

<!-- source: EN PDF p20; unit 123 -->

#### rknn_set_core_mask {#rknn_set_core_mask}

<!-- source: EN PDF p20; unit 124 -->

Cette fonction définit les noyaux spécifiques qui s'exécutent à l'intérieur du NPU. Pour l'instant, elle ne fonctionne qu'à RK3588 et RK3576. Elle retournera le code d'erreur s'il est réglé sur une plate-forme avec une architecture NPU monocore.

<!-- source: EN PDF p20,21; unit 125,126 -->

| API | rknn_set_core_mask |
| --- | --- |
| Descriptif | Réglez les cœurs pour le NPU. |
| Paramètres | Contexte rknn_context : L'objet du contexte rknn. |
|  | rknn_core_mask core_mask: La spécification du réglage du noyau NPU. Il a les choix suivants : RKNN_NPU_CORE_AUTO : Se référant au mode automatique, ce qui signifie qu'il sélectionnera le noyau de ralenti à l'intérieur du NPU; RKNN_NPU_CORE_0 : Courant sur le noyau NPU0; RKNN_NPU_CORE_1 : Courant sur le noyau NPU1; RKNN_NPU_CORE_2 : Courant sur le noyau NPU2; RKNN_NPU_CORE_0_1: Exécutant simultanément sur le noyau NPU0 et NPU1; RKNN_NPU_CORE_0_1_2: Exécutant simultanément sur NPU0, NPU1 et NPU2. RKNN_NPU_CORE_ALL: Courir sur tous les cœurs NPU selon la plate-forme; |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p21; unit 127 -->

```c
rknn_context ctx;
rknn_core_mask core_mask = RKNN_NPU_CORE_0;
int ret = rknn_set_core_mask(ctx, core_mask);
```

<!-- source: EN PDF p21; unit 128 -->

Pour le mode multi-cœurs (lorsqu'il permet RKNN_NPU_CORE_0_1 et RKNN_NPU_CORE_0_1_2), les opérations suivantes ont une meilleure accélération : Conv, ProfondeurConvolution, Ajouter, Concat, Relu, Clip, Relu6, StresholdedRelu. Prelu, LeakyRelu. Un autre type d'op va revenir à Core0 pour continuer à fonctionner. Dans la mise à jour future, certaines opérations comme Pool ou ConvTranpose seront supportées.

<!-- source: EN PDF p21; unit 129 -->

#### rknn_set_batch_core_num {#rknn_set_batch_core_num}

<!-- source: EN PDF p21; unit 130 -->

La fonction rknn_set_batch_core_num spécifie le nombre de cœurs NPU du modèle RKNN multi-blocs (le modèle exporté en réglant rknn_batch_size plus de 1 lors de la conversion RKNN-Toolkit2). Cette fonction ne prend en charge que la plate-forme RK3588 et RK3576.

<!-- source: EN PDF p21; unit 131 -->

| API | rknn_set_batch_core_num |
| --- | --- |
| Descriptif | Définissez le nombre de cœurs NPU pour le modèle RKNN multi-blocs. |
| Paramètres | Contexte rknn_context : L'objet du contexte rknn. |
|  | int core_num: Spécifie le nombre de cœurs à exécuter. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p21; unit 132 -->

Code de l'échantillon:

<!-- source: EN PDF p21; unit 133 -->

```c
rknn_context ctx;
int ret = rknn_set_batch_core_num(ctx, 2);
```

<!-- source: EN PDF p21; unit 134 -->

#### rknn_dup_context {#rknn_dup_context}

<!-- source: EN PDF p21; unit 135 -->

Le rknn_dup_context crée un nouvel objet contextuel se référant au même modèle. Le nouveau contexte est utile dans la condition où le poids du modèle doit être réutilisé lors de l'exécution du même modèle sur le multifil (Indisponible pour RV1106/RV1103/RV1106B/RV1103B/RK2118) .

<!-- source: EN PDF p22; unit 136 -->

| API | rknn_dup_context |
| --- | --- |
| Descriptif | Crée un nouveau contexte pour le même modèle, pour réutiliser le poids du modèle. |
| Paramètres | rknn_context *context_in : Le pointeur de l'objet rknn_context. Après l'appel de la fonction, l'obejct du contexte d'entrée sera initialisé. |
|  | rknn_context *context_out : Le pointeur d'un objet de sortie rknn_context où les informations sur ce nouvel objet créé sont retournées. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p22; unit 137 -->

Code de l'échantillon:

<!-- source: EN PDF p22; unit 138 -->

```c
rknn_context ctx_in;
rknn_context ctx_out;
int ret = rknn_dup_context(&ctx_in, &ctx_out);
```

<!-- source: EN PDF p22; unit 139 -->

#### rknn_destroy {#rknn_destroy}

<!-- source: EN PDF p22; unit 140 -->

Cette fonction est utilisée pour libérer le rknn_context et ses ressources connexes.

<!-- source: EN PDF p22; unit 141 -->

| API | rknn_destroy |
| --- | --- |
| Descriptif | Détruisez l'objet rknn_context et ses ressources connexes. |
| Paramètres | Contexte rknn_context : L'objet rknn_context qui va être détruit. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p22; unit 142 -->

Code de l'échantillon:

<!-- source: EN PDF p22; unit 143 -->

```c
rknn_context ctx;
int ret = rknn_destroy(ctx);
```

<!-- source: EN PDF p23; unit 144 -->

#### rknn_query {#rknn_query}

<!-- source: EN PDF p23; unit 145 -->

La fonction rknn_query peut interroger les informations des modèles et SDK, y compris les informations d'entrée et de sortie du modèle, le temps de fonctionnement couche par couche, le temps total d'inférence du modèle, la version SDK, les informations d'utilisation de la mémoire, les chaînes définies par l'utilisateur et d'autres informations.

<!-- source: EN PDF p23; unit 146 -->

| API | rknn_query |
| --- | --- |
| Descriptif | Interrogez les informations sur le modèle et le SDK. |
| Paramètres | Contexte rknn_context : L'objet de rknn_contex. |
|  | rknn_query_cmd : La commande de requête. |
|  | l'information de vide* : l'objet de structure qui stocke le résultat de la requête. |
|  | Taille uint32_t : La taille de l'objet info structure. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p23; unit 147 -->

Actuellement, le SDK prend en charge les commandes de requête suivantes :

<!-- source: EN PDF p23,24; unit 148,149 -->

| Commande de requête | Structure des résultats de retour | Fonction |
| --- | --- | --- |
| RKNN_QUERY_IN_OUT_NUM | rknn_input_output_num | Interrogez le nombre d'entrées et de sorties Tensors. |
| RKNN_QUERY_INPUT_ATTR | rknn_tensor_attr | Interrogez l'attribut Tensor d'entrée. |
| RKNN_QUERY_OUTPUT_ATTR | rknn_tensor_attr | Interrogez l'attribut Tensor de sortie. |
| RKNN_QUERY_PERF_DETAIL | rknn_perf_detail | Interrogez le temps de fonctionnement de chaque couche du réseau. Il ne fonctionne que lorsque le drapeau de RKNN_FLAG_COLLECT_PERF_MASK est défini via le rknn_init. |
| RKNN_QUERY_PERF_RUN | rknn_perf_run | Interroger le temps total d'inférence (hors temps de réglage des entrées/sorties) en microsecondes. |
| RKNN_QUERY_SDK_VERSION | rknn_sdk_version | Interrogez la version SDK. |
| RKNN_QUERY_MEM_SIZE | rknn_mem_size | Interrogez la taille de mémoire allouée pour les poids et les tenseurs internes dans le réseau. |
| RKNN_QUERY_CUSTOM_STRING | rknn_custom_string | Interrogez les chaînes définies par l'utilisateur dans le modèle RKNN. |
| RKNN_QUERY_NATIVE_INPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez l'interface API à copie zéro, il interroge l'attribut de Tensor natif, qui est l'attribut d'entrée du modèle directement lu par le NPU. |
| RKNN_QUERY_NATIVE_OUTPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez l'interface API à copie zéro, demandez l'attribut de sortie Tensor natif, qui est l'attribut de sortie du modèle directement depuis le NPU. |
| RKNN_QUERY_NATIVE_NC1HWC2_INPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez l'interface API à copie zéro, il interroge l'attribut natif Tensor, qui est l'attribut d'entrée du modèle directement lu par le NPU.it est le même avec RKNN_QUERY_NATIVE_INPUT_ATTR. |
| RKNN_QUERY_NATIVE_NC1HWC2_OUTPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez l'interface API à copie zéro, il interroge l'attribut de sortie native Tensor, qui est l'attribut d'entrée du modèle directement lu par le NPU.it est le même avec RKNN_QUERY_NATIVE_OUTPUT_ATTR. |
| RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez l'interface API à copie zéro, il interroge l'attribut natif Tensor, qui est l'attribut d'entrée du modèle directement lu par le NPU.it est le même avec RKNN_QUERY_NATIVE_INPUT_ATTR. |
| RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez l'interface API à copie zéro, il interroge l'attribut NHWC Tensor de sortie native, qui est l'attribut d'entrée du modèle directement lu par le NPU. |
| RKNN_QUERY_DEVICE_MEM_INFO | rknn_tensor_mem | Interrogez les propriétés de mémoire du tampon modèle. |
| RKNN_QUERY_INPUT_DYNAMIC_RANGE | rknn_input_range | Lorsque vous utilisez le modèle RKNN qui prend en charge les formes dynamiques, demandez au modèle de prendre en charge les informations d'entrée telles que le nombre de formes, la liste, la mise en page des données et le nom correspondant à la forme. |
| RKNN_QUERY_CURRENT_INPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez le modèle RKNN qui prend en charge les formes dynamiques, demandez les attributs d'entrée utilisés par le modèle pour l'inférence actuelle. |
| RKNN_QUERY_CURRENT_OUTPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez le modèle RKNN qui prend en charge les formes dynamiques, demandez les attributs de sortie utilisés par le modèle pour l'inférence actuelle. |
| RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez le modèle RKNN qui prend en charge les formes dynamiques, interrogez les attributs d'entrée natifs NPU utilisés par l'inférence courante du modèle. |
| RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR | rknn_tensor_attr | Lorsque vous utilisez le modèle RKNN qui prend en charge les formes dynamiques, interrogez les attributs de sortie native NPU utilisés par l'inférence courante du modèle. |

<!-- source: EN PDF p24; unit 150 -->

Ensuite, nous expliquerons chaque commande de requête en détail.

<!-- source: EN PDF p24; unit 151 -->

##### 1. Interroger la version SDK {#1-query-the-sdk-version}

<!-- source: EN PDF p24; unit 152 -->

La commande RKNN_QUERY_SDK_VERSION peut être utilisée pour interroger les informations de version du SDK RKNN. Vous devez créer l'objet de structure rknn_sdk_version en premier.

<!-- source: EN PDF p24; unit 153 -->

Code de l'échantillon:

<!-- source: EN PDF p24; unit 154 -->

```c
rknn_sdk_version version;
ret = rknn_query(ctx, RKNN_QUERY_SDK_VERSION, &version,
         sizeof(rknn_sdk_version));
printf("sdk api version: %s\n", version.api_version);
printf("driver version: %s\n", version.drv_version);
```

<!-- source: EN PDF p24; unit 155 -->

##### 2. Interroger le nombre d'entrées et de sorties Tensor {#2-query-the-number-of-input-and-output-tensor}

<!-- source: EN PDF p24; unit 156 -->

La commande RKNN_QUERY_IN_OUT_NUM peut être utilisée pour interroger le nombre d'entrées et de sorties du modèle Tensor. Vous devez créer l'objet de structure rknn_input_output_num en premier.

<!-- source: EN PDF p24; unit 157 -->

Code de l'échantillon:

<!-- source: EN PDF p24; unit 158 -->

```c
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));
printf("model input num: %d, output num: %d\n", io_num.n_input, io_num.n_output);
```

<!-- source: EN PDF p24; unit 159 -->

##### 3. Interroger l'attribut Tensor (pour l'interface générale de l'API) {#3-query-input-tensor-attribute-for-general-api-interface}

<!-- source: EN PDF p25; unit 160 -->

La commande RKNN_QUERY_INPUT_ATTR peut être utilisée pour interroger l'attribut de la saisie du modèle Tensor. Vous devez créer l'objet de structure rknn_tensor_attr d'abord (Note: le tensor interrogé par

<!-- source: EN PDF p25; unit 161 -->

RV1106/RV1103/RV1106B/RV1103B/RK2118 est le tenseur initialement entré comme natif).

<!-- source: EN PDF p25; unit 162 -->

Code de l'échantillon:

<!-- source: EN PDF p25; unit 163 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
  input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p25; unit 164 -->

##### 4. attribut Tensor (pour l'interface générale de l'API) {#4-query-output-tensor-attribute-for-general-api-interface}

<!-- source: EN PDF p25; unit 165 -->

La commande RKNN_QUERY_OUTPUT_ATTR peut être utilisée pour interroger l'attribut de la sortie du modèle Tensor. Vous devez créer l'objet de structure rknn_tensor_attr en premier.

<!-- source: EN PDF p25; unit 166 -->

Code de l'échantillon:

<!-- source: EN PDF p25; unit 167 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
  output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_OUTPUT_ATTR, &(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p25; unit 168 -->

##### 5. Temps de référence de la méthode de requête couche par couche {#5-query-layer-by-layer-inference-time-of-model}

<!-- source: EN PDF p25; unit 169 -->

Après l'appel de l'interface rknn_run, la commande RKNN_QUERY_PERF_DETAIL peut être utilisée pour interroger le temps d'inférence couche par couche en microsecondes. Le prémisse de l'utilisation de cette commande est que le paramètre drapeau de l'interface rknn_init doit inclure le drapeau RKNN_FLAG_COLLECT_PERF_MASK.

<!-- source: EN PDF p25; unit 170 -->

Code de l'échantillon:

<!-- source: EN PDF p25; unit 171 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, RKNN_FLAG_COLLECT_PERF_MASK, NULL);
...
ret = rknn_run(ctx,NULL);
...
rknn_perf_detail perf_detail;
ret = rknn_query(ctx, RKNN_QUERY_PERF_DETAIL, &perf_detail, sizeof(perf_detail));
```

<!-- source: EN PDF p25; unit 172 -->

##### 6. Temps total d'inférence de la demande du modèle {#6-query-total-inference-time-of-model}

<!-- source: EN PDF p25; unit 173 -->

Après l'appel de l'interface rknn_run, la commande RKNN_QUERY_PERF_RUN peut être utilisée pour interroger l'heure d'inférence du modèle (sans inclure la configuration entrée/sortie) en microsecondes.

<!-- source: EN PDF p25; unit 174 -->

Code de l'échantillon:

<!-- source: EN PDF p25; unit 175 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
...
ret = rknn_run(ctx,NULL);
...
rknn_perf_run perf_run;
ret = rknn_query(ctx, RKNN_QUERY_PERF_RUN, &perf_run, sizeof(perf_run));
```

<!-- source: EN PDF p26; unit 176 -->

##### 7. Interroger l'attribution de la mémoire du modèle {#7-query-the-memory-allocation-of-the-model}

<!-- source: EN PDF p26; unit 177 -->

Après l'appel de l'interface rknn_init, lorsque l'utilisateur doit lui-même attribuer la mémoire pour le réseau, la commande RKNN_QUERY_MEM_SIZE peut être utilisée pour interroger les poids du modèle et la mémoire interne (hors entrée et sortie) dans le réseau. L'exigence d'utiliser cette commande est que le paramètre drapeau de l'interface rknn_init doit activer le drapeau RKNN_FLAG_MEM_ALLOC_OUTSIDE.

<!-- source: EN PDF p26; unit 178 -->

Code de l'échantillon:

<!-- source: EN PDF p26; unit 179 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, RKNN_FLAG_MEM_ALLOC_OUTSIDE , NULL);
rknn_mem_size mem_size;
ret = rknn_query(ctx, RKNN_QUERY_MEM_SIZE, &mem_size, sizeof(mem_size));
```

<!-- source: EN PDF p26; unit 180 -->

##### 8. Demander la chaîne définie par l'utilisateur dans le modèle {#8-query-user-defined-string-in-the-model}

<!-- source: EN PDF p26; unit 181 -->

Après l'appel de l'interface rknn_init, si l'utilisateur a ajouté des chaînes personnalisées lors de la génération du modèle RKNN, la commande RKNN_QUERY_CUSTOM_STRING peut être utilisée pour récupérer des chaînes définies par l'utilisateur. Par exemple, lors de la conversion du modèle RKNN, l'utilisateur remplit les caractères personnalisés de « RGB » pour identifier que l'entrée du modèle RKNN est une image à trois canaux au format RGB au lieu d'une image à trois canaux au format BGR. Au moment de l'exécution, les données sont converties en une image RGB basée sur les informations "RGB" posées.

<!-- source: EN PDF p26; unit 182 -->

Code de l'échantillon:

<!-- source: EN PDF p26; unit 183 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
rknn_custom_string custom_string;
ret = rknn_query(ctx, RKNN_QUERY_CUSTOM_STRING, &custom_string, sizeof(custom_string));
```

<!-- source: EN PDF p26; unit 184 -->

##### 9. attribut de tenseur d'entrée natif de requête (pour l'interface API à copie zéro) {#9-query-native-input-tensor-attribute-for-zero-copy-api-interface}

<!-- source: EN PDF p26; unit 185 -->

La commande RKNN_QUERY_NATIVE_INPUT_ATTR(même à RKNN_QUERY_NATIVE_NC1HWC2_INPUT_ATTR) peut être utilisée pour interroger l'attribut natif de la saisie du modèle Tensor. L'utilisateur doit créer l'objet de structure rknn_tensor_attr d'abord.

<!-- source: EN PDF p26; unit 186 -->

Code de l'échantillon:

<!-- source: EN PDF p26; unit 187 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
  input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_NATIVE_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p26; unit 188 -->

##### 10. attribut de tenseur de sortie natif de requête (pour l'interface API à copie zéro) {#10-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source: EN PDF p26; unit 189 -->

La commande RKNN_QUERY_NATIVE_OUTPUT_ATTR(la même que RKNN_QUERY_NATIVE_NC1HWC2_OUTPUT_ATTR) peut être utilisée pour interroger l'attribut natif de la sortie du modèle Tensor. L'utilisateur doit d'abord créer l'objet de structure rknn_tensor_attr.

<!-- source: EN PDF p26; unit 190 -->

Code de l'échantillon:

<!-- source: EN PDF p27; unit 191 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
  output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_NATIVE_OUTPUT_ATTR,
&(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p27; unit 192 -->

##### 11. attribut de tenseur de sortie natif de requête (pour l'interface API à copie zéro) {#11-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source: EN PDF p27; unit 193 -->

La commande RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR peut être utilisée pour interroger l'attribut NHWC du modèle d'entrée Tensor. L'utilisateur doit créer l'objet de structure rknn_tensor_attr en premier.

<!-- source: EN PDF p27; unit 194 -->

Code de l'échantillon:

<!-- source: EN PDF p27; unit 195 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
  input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR,
&(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p27; unit 196 -->

##### 12. Le Conseil de sécurité attribut de tenseur de sortie natif de requête (pour l'interface API à copie zéro) {#12-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source: EN PDF p27; unit 197 -->

La commande RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR peut être utilisée pour interroger l'attribut NHWC de la sortie du modèle Tensor. L'utilisateur doit d'abord créer l'objet de structure rknn_tensor_attr.

<!-- source: EN PDF p27; unit 198 -->

Code de l'échantillon:

<!-- source: EN PDF p27; unit 199 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
  output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR,
&(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p27,27; unit 200,201 -->

##### 13. Interrogez les informations dynamiques de forme d'entrée prises en charge par le modèle RKNN (Note : RV1106/RV1103/RV1106B/RV1103B/RK2118 ne supporte pas cette interface) {#13-query-the-dynamic-input-shape-information-supported-by-the-rknn-model-note-rv1106rv1103rv1106brv1103brk2118-does-not-support-this-interface}

<!-- source: EN PDF p27; unit 202 -->

Après l'appel de l'interface rknn_init, passez dans la commande RKNN_QUERY_INPUT_DYNAMIC_RANGE pour interroger les informations de forme d'entrée prises en charge par le modèle, y compris le nombre de formes d'entrée, la liste des formes d'entrée, la mise en page et le nom des formes d'entrée, et d'autres informations. L'objet de structure rknn_input_range doit être créé en premier.

<!-- source: EN PDF p27; unit 203 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p27; unit 204 -->

```c
rknn_input_range dyn_range[io_num.n_input];
memset(dyn_range, 0, io_num.n_input * sizeof(rknn_input_range));
for (uint32_t i = 0; i < io_num.n_input; i++) {
  dyn_range[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_INPUT_DYNAMIC_RANGE, &dyn_range[i],
sizeof(rknn_input_range));
}
```

<!-- source: EN PDF p28,28; unit 205,206 -->

##### 14. Interroger les informations de mémoire du tampon modèle(Note: RV1106/RV1103/RV1106B/RV1103B/RK2118 ne supporte pas cette interface) {#14-query-the-memory-information-of-model-buffernote-rv1106rv1103rv1106brv1103brk2118-does-not-support-this-interface}

<!-- source: EN PDF p28; unit 207 -->

Après l'appel de l'interface rknn_init, la commande RKNN_QUERY_DEVICE_MEM_INFO peut interroger les attributs du tampon modèle créé à l'intérieur de l'exécution, y compris l'adresse physique et fd.

<!-- source: EN PDF p28; unit 208 -->

```c
rknn_tensor_mem mem_info;
memset(&mem_info, 0, sizeof(mem_info));
ret = rknn_query(ctx, RKNN_QUERY_DEVICE_MEM_INFO, &mem_info, sizeof(mem_info));
```

<!-- source: EN PDF p28; unit 209 -->

##### 15. Interroger la forme dynamique d'entrée actuellement utilisée par le modèle RKNN {#15-query-the-input-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source: EN PDF p28; unit 210 -->

Après l'appel de l'interface rknn_set_input_shapes, passez dans la commande RKNN_QUERY_CURRENT_INPUT_ATTR pour interroger les informations d'attributs d'entrée actuellement utilisées par le modèle. La structure rknn_tensor_attr doit d'abord être créée (Note :

<!-- source: EN PDF p28; unit 211 -->

RV1106/RV1103/RV1103B/RV1106B/RK2118 ne supporte pas cette commande).

<!-- source: EN PDF p28; unit 212 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p28; unit 213 -->

```c
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++) {
  cur_input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p28; unit 214 -->

##### 16. Interroger la forme dynamique de sortie actuellement utilisée par le modèle RKNN {#16-query-the-output-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source: EN PDF p28; unit 215 -->

Après l'appel de l'interface rknn_set_input_shapes, passez dans la commande RKNN_QUERY_CURRENT_OUTPUT_ATTR pour interroger les informations d'attribut de sortie actuellement utilisées par le modèle. La structure rknn_tensor_attr doit d'abord être créée (Note :

<!-- source: EN PDF p28; unit 216 -->

RV1106/RV1103/RV1103B/RV1106B/RK2118 ne supporte pas cette commande).

<!-- source: EN PDF p28; unit 217 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p28; unit 218 -->

```c
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++) {
  cur_output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p28; unit 219 -->

##### 17. Interroger la forme dynamique d'entrée native actuellement utilisée par le modèle RKNN {#17-query-the-native-input-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source: EN PDF p28; unit 220 -->

Après l'appel de l'interface rknn_set_input_shapes, passez dans la commande RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR pour interroger les informations d'attributs natifs utilisées par le modèle. La structure rknn_tensor_attr doit d'abord être créée (Note :

<!-- source: EN PDF p28; unit 221 -->

RV1106/RV1103/RV1103B/RV1106B/RK2118 ne supporte pas cette commande).

<!-- source: EN PDF p28; unit 222 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p29; unit 223 -->

```c
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++) {
  cur_input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR,
&(cur_input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p29; unit 224 -->

##### 18. Interroger la forme dynamique de sortie native actuellement utilisée par le modèle RKNN {#18-query-the-native-output-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source: EN PDF p29; unit 225 -->

Après l'appel de l'interface rknn_set_input_shapes, passez dans la commande RKNN_QUERY_CURRENT_OUTPUT_ATTR pour interroger les informations d'attribut natives de sortie actuellement utilisées par le modèle. La structure rknn_tensor_attr doit d'abord être créée (Note :

<!-- source: EN PDF p29; unit 226 -->

RV1106/RV1103/RV1103B/RV1106B/RK2118 ne supporte pas cette commande).

<!-- source: EN PDF p29; unit 227 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p29; unit 228 -->

```c
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++) {
  cur_output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p30; unit 229 -->

#### rknn_inputs_set {#rknn_inputs_set}

<!-- source: EN PDF p30; unit 230 -->

Les données d'entrée du modèle peuvent être définies par la fonction rknn_inputs_set. Cette fonction peut prendre en charge plusieurs entrées, chacune d'elles étant un objet de structure rknn_input. L'utilisateur doit définir ce champ d'objet avant de passer dans la fonction rknn_inputs_set (Note : non disponible sur RV1106/RV1103/RV1103B/RV1106B/RK2118).

<!-- source: EN PDF p30; unit 231 -->

| API | rknn_inputs_set |
| --- | --- |
| Descriptif | Définir les données d'entrée du modèle. |
| Paramètre | Contexte rknn_context : L'objet de rknn_contex. |
|  | uint32_t n_inputs: Nombre d'entrées. |
|  | Entrées rknn_input[]: Array de rknn_input. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p30; unit 232 -->

Code de l'échantillon:

<!-- source: EN PDF p30; unit 233 -->

```c
rknn_input inputs[1];
memset(inputs, 0, sizeof(inputs));
inputs[0].index = 0;
inputs[0].type = RKNN_TENSOR_UINT8;
inputs[0].size = img_width*img_height*img_channels;
inputs[0].fmt = RKNN_TENSOR_NHWC;
inputs[0].buf = in_data;
inputs[0].pass_through = 0;

ret = rknn_inputs_set(ctx, 1, inputs);
```

<!-- source: EN PDF p30; unit 234 -->

#### rknn_run {#rknn_run}

<!-- source: EN PDF p30; unit 235 -->

La fonction rknn_run effectuera une inférence de modèle. Les données d'entrée doivent être configurées par la fonction rknn_inputs_set ou l'interface à copie zéro avant que rknn_run ne soit appelée.

<!-- source: EN PDF p30; unit 236 -->

| API | rknn_run |
| --- | --- |
| Descriptif | Effectuez une inférence de modèle. |
| Paramètre | Contexte rknn_context : L'objet de rknn_contex. |
|  | rknn_run_extend* extension: Réservé pour extension. Il n'est pas utilisé actuellement et accepté NULL seulement. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p30; unit 237 -->

Code de l'échantillon:

<!-- source: EN PDF p30; unit 238 -->

```c
ret = rknn_run(ctx, NULL);
```

<!-- source: EN PDF p31; unit 239 -->

#### rknn_outputs_get {#rknn_outputs_get}

<!-- source: EN PDF p31; unit 240 -->

La fonction rknn_outputs_get peut obtenir les données de sortie du modèle. Cette fonction peut obtenir plusieurs données de sortie, dont chacune est un objet de structure rknn_output qui doit être créé et initialisé à son tour avant que la fonction ne soit appelée (Note : RV1106/RV1103/RV1106B/RV1103B/RK2118 non pris en charge) .

<!-- source: EN PDF p31; unit 241 -->

Il existe deux façons de stocker les tampons pour les données de sortie :

<!-- source: EN PDF p31; unit 242 -->

1\. L'utilisateur se répartit et libère les tampons. Dans ce cas, le rknn_output.is_prealloc doit être réglé sur 1, et le rknn_output.buf pointe vers le tampon attribué aux utilisateurs.

<!-- source: EN PDF p31; unit 243 -->

2\. L'autre est alloué par rknn. Pour l'instant, le rknn_output .is_prealloc doit être réglé à 0. Après l'exécution de la fonction, rknn_output.buf sera créé et stockera les données de sortie.

<!-- source: EN PDF p31; unit 244 -->

| API | rknn_outputs_get |
| --- | --- |
| Descriptif | Obtenez des données de sortie d'inférence de modèle. |
| Paramètre | Contexte rknn_context : L'objet de rknn_context. |
|  | uint32_t n_outputs: Nombre de sortie. |
|  | Sorties rknn_output[]: Array de rknn_output. |
|  | rknn_run_extend* extension: Réservé pour l'extension, actuellement non utilisé. Accepter NULL seulement. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p31; unit 245 -->

Code de l'échantillon:

<!-- source: EN PDF p31; unit 246 -->

```c
rknn_output outputs[io_num.n_output];
memset(outputs, 0, sizeof(outputs));
for (int i = 0; i < io_num.n_output; i++) {
  outputs[i].index = i;
  outputs[i].is_prealloc = 0;
  outputs[i].want_float = 1;
}
ret = rknn_outputs_get(ctx, io_num.n_output, outputs, NULL);
```

<!-- source: EN PDF p31; unit 247 -->

#### rknn_outputs_release {#rknn_outputs_release}

<!-- source: EN PDF p31; unit 248 -->

La fonction rknn_outputs_release va libérer les ressources pertinentes de l'objet rknn_output.

<!-- source: EN PDF p31; unit 249 -->

| API | rknn_outputs_release |
| --- | --- |
| Descriptif | Relâchez l'objet rknn_output. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | uint32_t n_outputs: Nombre de sortie. |
|  | Sorties rknn_output[]: Le tableau de rknn_output à publier. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p31; unit 250 -->

Code de l'échantillon:

<!-- source: EN PDF p32; unit 251 -->

```c
ret = rknn_outputs_release(ctx, io_num.n_output, outputs);
```

<!-- source: EN PDF p32; unit 252 -->

#### rknn_create_mem_from_phys {#rknn_create_mem_from_phys}

<!-- source: EN PDF p32; unit 253 -->

Lorsque l'utilisateur veut attribuer la mémoire pour NPU, la fonction rknn_create_mem_from_phys peut créer une structure rknn_tensor_mem et renvoyer son pointeur. Cette fonction passe l'adresse physique, l'adresse virtuelle et la taille, ainsi que les informations relatives à la mémoire externe à la structure rknn_tensor_mem.

<!-- source: EN PDF p32; unit 254 -->

| API | rknn_create_mem_from_phys |
| --- | --- |
| Descriptif | Créer une structure rknn_tensor_mem et attribuer la mémoire par adresse physique. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | uint64_t phys_addr : L'adresse physique du tampon. |
|  | vide *virt_addr : L'adresse virtuelle du tampon, c'est l'adresse de départ de la mémoire correspondant à fd. |
|  | Taille uint32_t : La taille du tampon. |
| Retour | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |

<!-- source: EN PDF p32; unit 255 -->

Code de l'échantillon:

<!-- source: EN PDF p32; unit 256 -->

```c
//suppose we have got buffer information as input_phys, input_virt and size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem_from_phys(ctx, input_phys, input_virt, size);
```

<!-- source: EN PDF p33; unit 257 -->

#### rknn_create_mem_from_fd {#rknn_create_mem_from_fd}

<!-- source: EN PDF p33; unit 258 -->

Lorsque l'utilisateur veut attribuer la mémoire au NPU, le rknn_create_mem_from_fd crée une structure rknn_tensor_mem et retourne son pointeur. Cette fonction remplie avec le descripteur de fichier, l'adresse logique et la taille, et les informations relatives à la mémoire externe seront assignées à la structure rknn_tensor_mem.

<!-- source: EN PDF p33; unit 259 -->

| API | rknn_create_mem_from_fd |
| --- | --- |
| Description Paramètre | Créer une structure rknn_tensor_mem et attribuer la mémoire par descripteur de fichier. |
|  | Contexte rknn_context : objet rknn_context. |
|  | int32_t fd : Le descripteur de fichier du tampon. |
|  | vide *virt_addr : L'adresse virtuelle du tampon, qui indique le début de fd. |
|  | Taille uint32_t : La taille du tampon. |
|  | Offset int32_t : L'offset correspondant au descripteur de fichier et à l'adresse virtuelle. |
| Retour | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |

<!-- source: EN PDF p33; unit 260 -->

Code de l'échantillon:

<!-- source: EN PDF p33; unit 261 -->

```c
//suppose we have got buffer information as input_fd, input_virt and size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem_from_fd(ctx, input_fd, input_virt, size, 0);
```

<!-- source: EN PDF p33; unit 262 -->

#### rknn_create_mem {#rknn_create_mem}

<!-- source: EN PDF p33; unit 263 -->

Lorsque l'utilisateur veut attribuer la mémoire qui peut être utilisée directement dans le NPU, la fonction rknn_create_mem peut attribuer la taille de mémoire spécifiée par l'utilisateur et retourner une structure rknn_tensor_mem.

<!-- source: EN PDF p33; unit 264 -->

| API | rknn_create_mem |
| --- | --- |
| Descriptif | Créez la structure rknn_tensor_mem en interne et attribuez la mémoire pendant l'exécution. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | Taille uint32_t : La taille du tampon. |
| Retour | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |

<!-- source: EN PDF p33; unit 265 -->

Code de l'échantillon:

<!-- source: EN PDF p33; unit 266 -->

```c
//suppose we have got buffer size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem(ctx, size);
```

<!-- source: EN PDF p34; unit 267 -->

#### rknn_create_mem2 {#rknn_create_mem2}

<!-- source: EN PDF p34; unit 268 -->

Lorsque l'utilisateur veut attribuer la mémoire qui peut être utilisée directement dans le NPU, la fonction rknn_create_mem2 peut attribuer la taille et le type de mémoire spécifiés par l'utilisateur et retourner une structure rknn_tensor_mem.

<!-- source: EN PDF p34; unit 269 -->

| API | rknn_create_mem2 |
| --- | --- |
| Descriptif | Créez la structure rknn_tensor_mem en interne et attribuez la mémoire pendant l'exécution. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | Taille uint64_t : La taille du tampon. |
|  | uint64_t alloc_flags : Contrôle si la mémoire attribuée est cacheable. RKNN_FLAG_MEMORY_CACHEABLE:Créer une mémoire cacheable. RKNN_FLAG_MEMORY_NON_CACHEABLE : Créer une mémoire non-cacheable. RKNN_FLAG_MEMORY_FLAGS_DEFAULT:même avec RKNN_FLAG_MEMORY_CACHEABLE |
| Retour | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |

<!-- source: EN PDF p34; unit 270 -->

La principale différence entre rknn_create_mem2 et rknn_create_mem est que rknn_create_mem2 apporte un alloc_flags, qui peut spécifier si la mémoire attribuée est cacheable, alors que rknn_create_mem ne peut pas être spécifié, et la valeur par défaut cache.

<!-- source: EN PDF p34; unit 271 -->

Code de l'échantillon:

<!-- source: EN PDF p34; unit 272 -->

```c
//suppose we have got buffer size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem2(ctx, size, RKNN_FLAG_MEMORY_NON_CACHEABLE);
```

<!-- source: EN PDF p34; unit 273 -->

#### rknn_destroy_mem {#rknn_destroy_mem}

<!-- source: EN PDF p34; unit 274 -->

La fonction rknn_destroy_mem détruit la structure rknn_tensor_mem. Cependant, la mémoire attribuée par l'utilisateur doit être libérée manuellement.

<!-- source: EN PDF p34; unit 275 -->

| API | rknn_destroy_mem |
| --- | --- |
| Descriptif | Détruire la structure rknn_tensor_mem. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p34; unit 276 -->

Code de l'échantillon:

<!-- source: EN PDF p34; unit 277 -->

```c
rknn_tensor_mem* input_mems [1];
int ret = rknn_destroy_mem(ctx, input_mems[0]);
```

<!-- source: EN PDF p35; unit 278 -->

#### rknn_set_weight_mem {#rknn_set_weight_mem}

<!-- source: EN PDF p35; unit 279 -->

Si l'utilisateur a attribué la mémoire pour les poids réseau, après initialisation de la structure rknn_tensor_mem correspondante, le NPU peut utiliser la mémoire via la fonction rknn_set_weight_mem. Cette fonction doit être appelée avant d'appeler rknn_run.

<!-- source: EN PDF p35; unit 280 -->

| API | rknn_set_weight_mem |
| --- | --- |
| Descriptif | Configurez la structure rknn_tensor_mem contenant des informations de mémoire de poids. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p35; unit 281 -->

Code de l'échantillon:

<!-- source: EN PDF p35; unit 282 -->

```c
rknn_tensor_mem* weight_mems [1];
int ret = rknn_set_weight_mem(ctx, weight_mems[0]);
```

<!-- source: EN PDF p35; unit 283 -->

#### rknn_set_internal_mem {#rknn_set_internal_mem}

<!-- source: EN PDF p35; unit 284 -->

Si l'utilisateur a attribué la mémoire pour le tenseur interne dans le réseau, après initialisation de la structure rknn_tensor_mem correspondante, le NPU peut utiliser la mémoire via la fonction rknn_set_internal_mem. Cette fonction doit être appelée avant d'appeler rknn_run.

<!-- source: EN PDF p35; unit 285 -->

| API | rknn_set_internal_mem |
| --- | --- |
| Descriptif | Configurez la structure rknn_tensor_mem contenant des informations internes de mémoire de tenseur dans le réseau. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | rknn_tensor_mem*: Le pointeur vers la structure d'information mémoire tensor. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p35; unit 286 -->

Code de l'échantillon:

<!-- source: EN PDF p35; unit 287 -->

```c
rknn_tensor_mem* internal_tensor_mems [1];
int ret = rknn_set_internal_mem(ctx, internal_tensor_mems[0]);
```

<!-- source: EN PDF p35; unit 288 -->

#### rknn_set_io_mem {#rknn_set_io_mem}

<!-- source: EN PDF p35; unit 289 -->

Si l'utilisateur a attribué la mémoire pour le tenseur entrée/sortie dans le réseau, après initialisation de la structure rknn_tensor_mem correspondante, le NPU peut utiliser la mémoire via la fonction rknn_set_io_mem. Cette fonction doit être appelée avant d'appeler rknn_run.

<!-- source: EN PDF p35,36; unit 290,291 -->

| API | rknn_set_io_mem |
| --- | --- |
| Descriptif | Configurez la structure rknn_tensor_mem contenant des informations de mémoire tensor entrées/sorties dans le réseau. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | rknn_tensor_mem* : Le pointeur vers la structure d'information mémoire tensor . |
|  | rknn_tensor_attr *: L'attribut du tampon de tenseur d'entrée ou de sortie. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p36; unit 292 -->

Code de l'échantillon:

<!-- source: EN PDF p36; unit 293 -->

```c
rknn_tensor_attr output_attrs[1];
rknn_tensor_mem* output_mems[1];
ret = rknn_query(ctx, RKNN_QUERY_NATIVE_OUTPUT_ATTR, &(output_attrs[0]), sizeof(rknn_tensor_attr));
output_mems[0] = rknn_create_mem(ctx, output_attrs[0].size_with_stride);
rknn_set_io_mem(ctx, output_mems[0], &output_attrs[0]);
```

<!-- source: EN PDF p36; unit 294 -->

#### rknn_set_input_shape(déprécié) {#rknn_set_input_shapedeprecated}

<!-- source: EN PDF p36; unit 295 -->

Cette interface a été dépréciée. Veuillez utiliser l'interface rknn_set_input_shapes pour lier les formes d'entrée. La version actuelle n'est pas disponible. Si vous souhaitez continuer à utiliser cette interface, veuillez utiliser la version 1.5.0 SDK et consulter le document de guide d'utilisation de la version 1.5.0.

<!-- source: EN PDF p37; unit 296 -->

#### rknn_set_input_shapes {#rknn_set_input_shapes}

<!-- source: EN PDF p37; unit 297 -->

Pour les modèles RKNN à forme dynamique, la forme d'entrée utilisée doit être spécifiée avant inférence. L'interface passe dans le nombre d'entrées et le tableau rknn_tensor_attr, qui contient chaque forme d'entrée et les informations de mise en page correspondantes. L'index, le nom, la forme (dims) et les informations de mise en page de mémoire (fmt) de chaque objet de structure rknn_tensor_attr doivent être remplis. Il n'est pas nécessaire de définir d'autres membres de la structure rknn_tensor_attr. Avant d'utiliser cette interface, vous pouvez utiliser la fonction rknn_query pour interroger le nombre de formes d'entrée et la liste des formes dynamiques supportées par le modèle RKNN, et la forme des données d'entrée est requise pour être dans la liste des formes d'entrée supportées par le modèle. Lorsque vous lancez pour la première fois ou changez de forme d'entrée à chaque fois, vous devez appeler cette interface pour définir une nouvelle forme, sinon, vous n'avez pas besoin d'appeler cette interface à plusieurs reprises.

<!-- source: EN PDF p37; unit 298 -->

| API | rknn_set_input_shapes |
| --- | --- |
| Descriptif | Réglez la forme d'entrée utilisée actuellement par le modèle. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | uint32_t n_inputs: Le nombre de tenseurs d'entrée |
|  | rknn_tensor_attr *: Le pointeur de tableau d'attributs de tensor pour passer toutes les informations de forme d'entrée. L'utilisateur doit définir l'index, le nom, les dims, fmt et les membres n_dims de chaque structure d'attribut d'entrée, et les autres membres n'ont pas besoin d'être définis. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p37; unit 299 -->

Code de l'échantillon:

<!-- source: EN PDF p37; unit 300 -->

```c
for (int i = 0; i < io_num.n_input; i++) {
  for (int j = 0; j < input_attrs[i].n_dims; ++j) {
    input_attrs[i].dims[j] = dyn_range[i].dyn_range[0][j];
  }
}
ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
if (ret < 0) {
  fprintf(stderr, "rknn_set_input_shapes error! ret=%d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p38; unit 301 -->

#### rknn_mem_sync {#rknn_mem_sync}

<!-- source: EN PDF p38; unit 302 -->

La mémoire créée par la fonction rknn_create_mem a le drapeau cache par défaut. Pour la mémoire créée avec le drapeau cache, quand elle est utilisée en même temps par le CPU et NPU, le comportement cache causera des problèmes de cohérence des données. Cette interface est utilisée pour synchroniser une mémoire créée avec le drapeau cache pour s'assurer que les données auxquelles le CPU et NPU accèdent dans cette mémoire sont cohérentes.

<!-- source: EN PDF p38; unit 303 -->

| API | rknn_mem_sync |
| --- | --- |
| Descriptif | Synchronisez les données de cache et de DDR du CPU. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
|  | rknn_tensor_mem* mem: pointeur de structure d'information mémoire tensor. |
|  | Mode rknn_mem_sync_mode : Indique le mode pour rafraîchir les données de cache et DDR du processeur. RKNN_MEMORY_SYNC_TO_DEVICE : Indique que les données du cache du processeur sont synchronisées avec le DDR. Ce mode est habituellement utilisé pour écrire les données dans le cache de retour au DDR avant que le NPU accède à la même mémoire après que le CPU a écrit à la mémoire. RKNN_MEMORY_SYNC_FROM_DEVICE : Indique que les données DDR sont synchronisées avec le cache CPU. Il est habituellement utilisé après que le NPU écrit à la mémoire. Utilisez ce mode pour rendre les données cache invalides la prochaine fois que le CPU accède à la même mémoire, et le CPU relise les données du DDR. RKNN_MEMORY_SYNC_BIDIRECTIONAL : Indique que les données du cache du CPU sont synchronisées avec le DDR et que le CPU relise les données du DDR. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p38; unit 304 -->

Code de l'échantillon:

<!-- source: EN PDF p38; unit 305 -->

```c
ret =rknn_mem_sync(ctx, &outputs[0].mem,
RKNN_MEMORY_SYNC_FROM_DEVICE);
if (ret < 0) {
  fprintf(stderr, " rknn_mem_sync error! ret=%d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p39; unit 306 -->

### 4.4 Définition de la structure des données de multiplication des matrices {#44-definition-of-matrix-multiplication-data-structure}

<!-- source: EN PDF p39; unit 307 -->

#### rknn_matmul_info {#rknn_matmul_info}

<!-- source: EN PDF p39; unit 308 -->

rknn_matmul_info indique les informations de spécification pour effectuer la multiplication matricielle, qui comprend la taille de la multiplication matricielle, le type de données et l'arrangement mémoire des matrices d'entrée et de sortie. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p39,40; unit 309,310 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| M | int32_t | Le nombre de lignes de la matrice A. |
| K | int32_t | Le nombre de colonnes de la matrice A. |
| N | int32_t | Le nombre de colonnes de la matrice B. |
| type | rknn_matmul_type | Type de données des matrices d'entrée et de sortie : RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32 : Indique que les matrices A et B sont de type float16 et que la matrice C est de type float; RKNN_INT8_MM_INT8_TO_INT32 : Indique que les matrices A et B sont de type int8, et la matrice C est de type int32; RKNN_INT8_MM_INT8_TO_INT8 : Indique que les matrices A et B sont de type int8, et la matrice C est de type int8; RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16 : indique que les matrices A et B sont de type float16 et que la matrice C est de type float16; RKNN_FLOAT16_MM_INT8_TO_FLOAT32 : indique que la matrice A est de type float16, la matrice B est de type int8, et la matrice C est de type float; RKNN_FLOAT16_MM_INT8_TO_FLOAT16 : indique que la matrice A est de type float16, la matrice B est de type float8, et la matrice C est de type float16; RKNN_FLOAT16_MM_INT4_TO_FLOAT32 : indique que la matrice A est de type float16, la matrice B est de type int4, et la matrice C est de type float; RKNN_FLOAT16_MM_INT4_TO_FLOAT16 : indique que la matrice A est de type float16, la matrice B est de type int4, et la matrice C est de type float16; RKNN_INT8_MM_INT8_TO_FLOAT32 : indique que les matrices A et B sont de type float8, et la matrice C est de type float; RKNN_INT4_MM_INT4_TO_INT16 : indique que les matrices A et B sont de type int4, et la matrice C est de type int16; RKNN_INT8_MM_INT4_TO_INT32 : indique que la matrice A est de type int8, la matrice B est de type int4, et la matrice C est de type int32; |
| B_layout | int16_t | La disposition de la mémoire de la matrice B. 0: Indique la forme [K,N]. RKNN_MM_LAYOUT_NORM: Indique que la matrice B est disposée selon la forme originale, c'est-à-dire la forme de KxN; RKNN_MM_LAYOUT_NATIVE: Indique que la matrice B est disposée selon une forme haute performance RKNN_MM_LAYOUT_TP_NORM: Matrix B est disposée selon la forme après Transpose, c'est-à-dire la ligne de forme de NxK |
| B_quant_type | int16_t | Spécifie le type de méthode de quantification pour la matrice B. RKNN_QUANT_TYPE_PER_LAYER_SYM: La matrice B est quantifiée symétriquement selon la méthode Per-Layer; RKNN_QUANT_TYPE_PER_LAYER_ASYM: La matrice B est quantifiée asymétriquement selon la méthode Per-Layer; RKNN_QUANT_TYPE_PER_CHANNEL_SYM: La matrice B est quantifiée symétriquement selon la méthode Per-Channel; RKNN_QUANT_TYPE_PER_CHANNEL_ASYM: indique que la matrice B est quantifiée asymétriquement dans le mode Per-Channel; RKNN_QUANT_TYPE_PER_GROUP_SYM: indique que la matrice B est quantifiée symétriquement en mode par groupe; RKNN_QUANT_TYPE_PER_GROUP_ASYM: La matrice B est quantifiée asymétriquement selon la méthode par groupe |
| AC_layout | int16_t | Spécifie comment les données sont disposées pour les matrices A et C. RKNN_MM_LAYOUT_NORM : Indique que les matrices A et C sont disposées dans leurs formes originales ; RKNN_MM_LAYOUT_NATIVE : Représente les matrices A et C disposées dans des formes haute performance |
| AC_quant_type | int16_t | Spécifie le type de quantification des matrices A et C. RKNN_QUANT_TYPE_PER_LAYER_SYM : représente la quantification symétrique des matrices A et C dans une méthode par layer ; RKNN_QUANT_TYPE_PER_LAYER_ASYM : représente la quantisation asymétrique des matrices A et C dans la méthode par layer |
| iommu_domain_id | int32_t | L'index de l'IOMU porte sur le domaine spatial où réside le contexte matriciel. L'espace d'adresse IOMMU correspond au contexte un à un, et la taille de chaque espace d'adresse IOMMU est 4 GB. Ce paramètre est principalement utilisé lorsque les paramètres des matrices A, B et C sont grands et doivent être commutés vers un autre domaine après que le NPU ait alloué plus de 4 GB de mémoire dans un domaine. |
| group_size | int16_t | Le nombre d'éléments d'un groupe ne prend effet que lorsque la quantification du groupe est activée. |
| réservé | int8_t[] | Champ de réservation. |

<!-- source: EN PDF p41; unit 311 -->

#### rknn_matmul_tensor_attr {#rknn_matmul_tensor_attr}

<!-- source: EN PDF p41; unit 312 -->

rknn_matmul_tensor_attr représente l'attribut de chaque tenseur de matrice, qui comprend le nom, la forme, la taille et le type de données de la matrice. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p41; unit 313 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom de la matrice. |
| n_dims | uint32_t | Nombre de dimensions de la matrice. |
| DIMNÉS | uint32_t[] | La forme de la matrice. |
| taille | uint32_t | la taille de la matrice. |
| type | rknn_tensor_type | Type de données de la matrice |

<!-- source: EN PDF p41; unit 314 -->

#### rknn_matmul_io_attr {#rknn_matmul_io_attr}

<!-- source: EN PDF p41; unit 315 -->

rknn_matmul_io_attr représente les attributs de tous les tenseurs d'entrée et de sortie de la matrice, qui comprend les attributs des matrices A, B et C. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p41; unit 316 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| A | rknn_matmul_tensor_attr | L'attribut tenseur de la matrice A. |
| B | rknn_matmul_tensor_attr | L'attribut tenseur de la matrice B. |
| C | rknn_matmul_tensor_attr | L'attribut tenseur de la matrice C. |

<!-- source: EN PDF p41; unit 317 -->

#### rknn_quant_params {#rknn_quant_params}

<!-- source: EN PDF p41; unit 318 -->

rknn_quant_params représente les paramètres de quantification de la matrice, y compris le nom et les pointeurs et longueurs des tableaux d'échelle et zero_point. name est utilisé pour identifier le nom de la matrice, qui peut être obtenu à partir de la structure rknn_matmul_io_attr obtenue lors de l'initialisation du contexte de la matrice. La définition de la structure est affichée dans le tableau suivant:

<!-- source: EN PDF p41; unit 319 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom de la matrice. |
| Échelle | flotteur* | Le pointeur de matrice de tableau d'échelle. |
| scale_len | int32_t | La longueur du tableau d'échelle de la matrice |
| zp | int32_t* | Le pointeur de tableau zero_point de la matrice |
| zp_len | int32_t | La longueur du tableau zero_point de la matrice |

<!-- source: EN PDF p41; unit 320 -->

#### rknn_matmul_shape {#rknn_matmul_shape}

<!-- source: EN PDF p41; unit 321 -->

rknn_matmul_shape représente les M, K et N de multiplication matricielle d'une forme spécifique. Lors de l'initialisation du contexte de multiplication matricielle d'une forme dynamique, vous devez fournir le nombre de formes et utiliser le tableau de structure rknn_matmul_shape pour représenter toutes les formes d'entrée. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p42; unit 322 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| M | int32_t | Le nombre de lignes de la matrice A. |
| K | int32_t | Le nombre de colonnes de la matrice A. |
| N | int32_t | Le nombre de colonnes de la matrice C. |

<!-- source: EN PDF p43; unit 323 -->

### 4.5 Description de l'API de multiplication des matrices {#45-description-of-matrix-multiplication-api}

<!-- source: EN PDF p43; unit 324 -->

#### rknn_matmul_create {#rknn_matmul_create}

<!-- source: EN PDF p43; unit 325 -->

La fonction de cette fonction est de compléter l'initialisation du contexte de multiplication matricielle en se basant sur la spécification de multiplication matricielle entrante et d'autres informations, et de retourner la forme, la taille, le type de données et d'autres informations de la tenseur d'entrée et de sortie. Ici, le pointeur rknn_matmul_ctx et rknn_context sont la même structure de données.

<!-- source: EN PDF p43; unit 326 -->

| API | rknn_matmul_create |
| --- | --- |
| Descriptif | Initialise le contexte de multiplication de matrices. |
| Paramètres | rknn_matmul_ctx* ctx: pointeur de contexte de multiplication de matrice. |
|  | rknn_matmul_info* info: Pointeur vers la structure d'information de spécification de multiplication de matrice. |
|  | rknn_matmul_io_attr* io_attr : Pointeur de la structure d'attribut de tenseur d'entrée et de sortie de multiplication de matrice. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p43; unit 327 -->

Code de l'échantillon:

<!-- source: EN PDF p43; unit 328 -->

```c
rknn_matmul_info info;
memset(&info, 0, sizeof(rknn_matmul_info));
info.M = 4;
info.K = 64;
info.N = 32;
info.type = RKNN_INT8_MM_INT8_TO_INT32;
info.B_layout = RKNN_MM_LAYOUT_NORM;
info.AC_layout = RKNN_MM_LAYOUT_NORM;

rknn_matmul_io_attr io_attr;
memset(&io_attr, 0, sizeof(rknn_matmul_io_attr));

int ret = rknn_matmul_create(&ctx, &info, &io_attr);
if (ret < 0) {
  printf("rknn_matmul_create fail! ret=%d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p43; unit 329 -->

#### rknn_matmul_set_io_mem {#rknn_matmul_set_io_mem}

<!-- source: EN PDF p43; unit 330 -->

Cette fonction est utilisée pour définir la mémoire d'entrée/sortie pour l'opération de multiplication matricielle. Avant d'appeler cette fonction, utilisez d'abord le pointeur de structure rknn_tensor_mem créé par l'interface rknn_create_mem, puis passez-la dans la fonction avec le pointeur de structure rknn_matmul_tensor_attr de la matrice A, B ou C renvoyée par la fonction rknn_matmul_create, et définissez la mémoire d'entrée et de sortie à la multiplication matricielle en contexte. Avant d'appeler cette fonction, les données de la matrice A et de la matrice B doivent être préparées selon l'arrangement de mémoire configuré dans rknn_matmul_info.

<!-- source: EN PDF p44; unit 331 -->

| API | rknn_matmul_set_io_mem |
| --- | --- |
| Descriptif | Définit la mémoire entrée/sortie pour la multiplication de matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
|  | rknn_tensor_mem* mem: Pointeur vers la structure d'information mémoire tensor. |
|  | rknn_matmul_tensor_attr* attr: Pointeur vers la structure d'attribut de tensor de la multiplication de matrice et de sortie. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p44; unit 332 -->

Code de l'échantillon:

<!-- source: EN PDF p44; unit 333 -->

```c
// Create A
rknn_tensor_mem* A = rknn_create_mem(ctx, io_attr.A.size);
if (A == NULL) {
 printf("rknn_create_mem fail!\n");
 return -1;
}
memset(A->virt_addr, 1, A->size);
rknn_matmul_io_attr io_attr;
memset(&io_attr, 0, sizeof(rknn_matmul_io_attr));

int ret = rknn_matmul_create(&ctx, &info, &io_attr);
if (ret < 0) {
 printf("rknn_matmul_create fail! ret=%d\n", ret);
 return -1;
}
// Set A
ret = rknn_matmul_set_io_mem(ctx, A, &io_attr.A);
if (ret < 0) {
 printf("rknn_matmul_set_io_mem fail! ret=%d\n", ret);
 return -1;
}
```

<!-- source: EN PDF p45; unit 334 -->

#### rknn_matmul_set_core_mask {#rknn_matmul_set_core_mask}

<!-- source: EN PDF p45; unit 335 -->

Cette fonction est utilisée pour définir les cœurs NPU disponibles pour la multiplication matricielle (seulement RK3588 et RK3576 plate-forme est supportée). Avant d'appeler cette fonction, vous devez initialiser le contexte de multiplication matricielle à travers la fonction rknn_matmul_create. La valeur de masque qui peut être définie par cette fonction spécifie les cœurs qui doivent être utilisés pour améliorer les performances et l'efficacité des opérations de multiplication matricielle.

<!-- source: EN PDF p45; unit 336 -->

| API | rknn_matmul_set_core_mask |
| --- | --- |
| Descriptif | Définit le masque de noyau NPU pour les opérations de multiplication de matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
|  | rknn_core_mask core_mask : La valeur du masque de base NPU de l'opération de multiplication de matrice, qui est utilisée pour spécifier les carottes NPU disponibles. Chaque morceau du masque représente un noyau. Si le bit correspondant est 1, cela signifie que le noyau est disponible; sinon, cela signifie que le noyau n'est pas disponible (voir les paramètres de l'API rknn_set_core_mask pour une description détaillée du masque). |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p45; unit 337 -->

Code de l'échantillon:

<!-- source: EN PDF p45; unit 338 -->

```c
rknn_matmul_set_core_mask(ctx, RKNN_NPU_CORE_AUTO);
```

<!-- source: EN PDF p45; unit 339 -->

#### rknn_matmul_set_quant_params {#rknn_matmul_set_quant_params}

<!-- source: EN PDF p45; unit 340 -->

rknn_matmul_set_quant_params est utilisé pour définir les paramètres de quantification de chaque matrice, et prend en charge deux méthodes de paramétrage des paramètres de quantification : Quantification par canal et Quantisation par canal. Lorsque vous utilisez la quantisation par canal, la longueur des tableaux d'échelle et zp dans rknn_quant_params est égale à N. Lorsque vous utilisez la quantisation par canal, les tableaux d'échelle et zp dans rknn_quant_params ont une longueur 1. Appelez cette interface avant rknn_matmul_run pour définir les paramètres de quantisation de toutes les matrices. Si cette interface n'est pas appelée, la méthode de quantisation par défaut est la quantification par canal, échelle=1.0, zero_point=0.

<!-- source: EN PDF p45; unit 341 -->

| API | rknn_matmul_set_quant_params |
| --- | --- |
| Descriptif | Définir les paramètres de quantification de la matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
|  | Params rknn_quant_params* : information du paramètre de quantification de la matrice. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p45; unit 342 -->

Code de l'échantillon:

<!-- source: EN PDF p46; unit 343 -->

```c
rknn_quant_params params_a;
memcpy(params_a.name, io_attr.A.name, RKNN_MAX_NAME_LEN);
params_a.scale_len = 1;
params_a.scale = (float *)malloc(params_a.scale_len * sizeof(float));
params_a.scale[0] = 0.2;
params_a.zp_len = 1;
params_a.zp = (int32_t *)malloc(params_a.zp_len * sizeof(int32_t));
params_a.zp[0] = 0;
rknn_matmul_set_quant_params(ctx, &params_a);
```

<!-- source: EN PDF p46; unit 344 -->

#### rknn_matmul_get_quant_params {#rknn_matmul_get_quant_params}

<!-- source: EN PDF p46; unit 345 -->

rknn_matmul_get_quant_params est utilisé lorsque le type rknn_matmul_type est égal à RKNN_INT8_MM_INT8_TO_INT32 et que le mode de quantification par canal est utilisé pour obtenir les valeurs d'échelle de tous les canaux de la matrice B après normalisation de l'échelle. La valeur d'échelle obtenue est multipliée par la valeur d'échelle originale de A pour obtenir la valeur d'échelle de C. Il peut être utilisé pour calculer approximativement l'échelle de C lorsque la matrice C n'a pas d'échelle réelle.

<!-- source: EN PDF p46; unit 346 -->

| API | rknn_matmul_get_quant_params |
| --- | --- |
| Descriptif | Obtenez les paramètres de quantification de la matrice B. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
|  | rknn_quant_params* params: information du paramètre de quantification de la matrice B. |
|  | float* échelle: pointeur d'échelle de la matrice B. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p46; unit 347 -->

Code de l'échantillon:

<!-- source: EN PDF p46; unit 348 -->

```c
float b_scale;
rknn_matmul_get_quant_params(ctx, &params_b, &b_scale);
```

<!-- source: EN PDF p47; unit 349 -->

#### rknn_matmul_create_dynamic_shape {#rknn_matmul_create_dynamic_shape}

<!-- source: EN PDF p47; unit 350 -->

rknn_matmul_create_dynamic_shape est utilisé pour créer un contexte de multiplication dynamique de la matrice de forme. Cette interface doit passer dans la structure rknn_matmul_info, le nombre de formes et le tableau de forme correspondant. Le tableau de forme enregistrera plusieurs valeurs M, K et N. Après une initialisation réussie, vous obtiendrez le tableau de rknn_matmul_io_attr, qui contient la forme, la taille et le type de données de toutes les matrices d'entrée et de sortie. Actuellement, il ne prend en charge que la configuration de plusieurs différentes M, K et N.

<!-- source: EN PDF p47; unit 351 -->

| API | rknn_matmul_create_dynamic_shape |
| --- | --- |
| Descriptif | Initialiser le contexte pour la multiplication dynamique de la matrice de forme. |
| Paramètres | rknn_matmul_ctx *ctx: pointeur de contexte de multiplication de matrice. |
|  | rknn_matmul_info* info: pointeur de structure d'information de la spécification de multiplication de matrice. Parmi eux, M, K et N n'ont pas besoin d'être fixés. |
|  | int shape_num: Le nombre de formes supportées par le contexte de la matrice. |
|  | rknn_matmul_shape dynamic_shapes[]: tableau de forme pris en charge par le contexte de la matrice. |
|  | rknn_matmul_io_attr io_attrs[]: tableau de structure d'attribut tenseur d'entrée et de sortie de multiplication de matrice. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p47; unit 352 -->

Code de l'échantillon:

<!-- source: EN PDF p47; unit 353 -->

```c
const int shape_num = 2;
rknn_matmul_shape shapes[shape_num];
for (int i = 0; i < shape_num; ++i) {
 shapes[i].M = i+1;
 shapes[i].K = 64;
 shapes[i].N = 32;
}
rknn_matmul_io_attr io_attr[shape_num];
memset(io_attr, 0, sizeof(rknn_matmul_io_attr) * shape_num);

int ret = rknn_matmul_create_dynamic_shape(&ctx, &info, shape_num, shapes, io_attr);
if (ret < 0) {
 fprintf(stderr, " rknn_matmul_create_dynamic_shape fail! ret=%d\n", ret);
 return -1;
}
```

<!-- source: EN PDF p47; unit 354 -->

#### rknn_matmul_create_dyn_shape(déprécié) {#rknn_matmul_create_dyn_shapedeprecated}

<!-- source: EN PDF p47; unit 355 -->

Cette interface a été dépréciée et l'interface rknn_matmul_create_dynamic_shape a été utilisée à la place.

<!-- source: EN PDF p48; unit 356 -->

#### rknn_matmul_set_dynamic_shape {#rknn_matmul_set_dynamic_shape}

<!-- source: EN PDF p48; unit 357 -->

rknn_matmul_set_dynamic_shape est utilisé pour spécifier une certaine forme utilisée dans la multiplication de matrice. Après avoir créé le contexte de multiplication de matrice de la forme dynamique, sélectionnez l'une des structures rknn_matmul_shape comme paramètre d'entrée, et appelez cette interface pour définir la forme utilisée pour l'opération.

<!-- source: EN PDF p48; unit 358 -->

| API | rknn_matmul_set_dynamic_shape |
| --- | --- |
| Descriptif | Définir la forme de multiplication de matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
|  | Forme rknn_matmul_shape* : Spécifie la forme utilisée pour la multiplication de matrices. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p48; unit 359 -->

Code de l'échantillon:

<!-- source: EN PDF p48; unit 360 -->

```c
ret = rknn_matmul_set_dynamic_shape(ctx, &shapes[0]);
if (ret != 0) {
 fprintf(stderr, "rknn_matmul_set_dynamic_shapes fail!\n");
 return -1;
}
```

<!-- source: EN PDF p49; unit 361 -->

#### rknn_B_normal_layout_to_native_layout {#rknn_b_normal_layout_to_native_layout}

<!-- source: EN PDF p49; unit 362 -->

rknn_B_normal_layout_to_native_layout est utilisé pour convertir les données disposées sous la forme originale de la matrice B (KxN) en données disposées dans un arrangement de données haute performance.

<!-- source: EN PDF p49; unit 363 -->

| API | rknn_B_normal_layout_to_native_layout |
| --- | --- |
| Descriptif | Convertir l'arrangement des données de la matrice B de la forme originale en une forme haute performance. |
| Paramètres | vide* B_input: pointeur de données Matrix B de forme originale. |
|  | vide* B_output: Pointeur de données de la matrice de forme B à haute performance. |
|  | int K: Le nombre de lignes de la matrice B. |
|  | int N: Le nombre de colonnes de la matrice B. |
|  | int subN: égale à B.dims[2] dans la structure rknn_matmul_io_attr. |
|  | int subK: égale à B.dims[3] dans la structure rknn_matmul_io_attr. |
|  | rknn_matmul_info* info: Le pointeur de structure d'information pour la multiplication de matrices. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p49; unit 364 -->

Code de l'échantillon:

<!-- source: EN PDF p49; unit 365 -->

```c
int32_t subN = io_attr.B.dims[2];
int32_t subK = io_attr.B.dims[3];
rknn_B_normal_layout_to_native_layout(B_Matrix, B->virt_addr, K, N, subN, subK, &info);
```

<!-- source: EN PDF p49; unit 366 -->

#### rknn_matmul_run {#rknn_matmul_run}

<!-- source: EN PDF p49; unit 367 -->

Cette fonction est utilisée pour exécuter une opération de multiplication de matrice et enregistrer le résultat dans la matrice de sortie C. Avant d'appeler cette fonction, les matrices d'entrée A et B doivent d'abord préparer les données, et les mettre dans le tampon d'entrée via la fonction rknn_matmul_set_io_mem. La matrice de sortie C doit être réglée dans le tampon de sortie via la fonction rknn_matmul_set_io_mem, et l'attribut tenseur de la matrice de sortie est obtenu par la fonction rknn_matmul_create.

<!-- source: EN PDF p49; unit 368 -->

| API | rknn_matmul_run |
| --- | --- |
| Descriptif | Effectuez une opération de multiplication de matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p49; unit 369 -->

Code de l'échantillon:

<!-- source: EN PDF p49; unit 370 -->

```c
int ret = rknn_matmul_run(ctx);
```

<!-- source: EN PDF p50; unit 371 -->

#### rknn_matmul_destroy {#rknn_matmul_destroy}

<!-- source: EN PDF p50; unit 372 -->

Cette fonction est utilisée pour détruire le contexte d'opération de multiplication de matrice et libérer les ressources connexes. Après avoir utilisé le pointeur de multiplication de matrice créé par la fonction rknn_matmul_create, vous devez appeler cette fonction pour la détruire.

<!-- source: EN PDF p50; unit 373 -->

| API | rknn_matmul_destroy |
| --- | --- |
| Descriptif | Détruis la matrice multiplie le contexte d'opération. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p50; unit 374 -->

Code de l'échantillon:

<!-- source: EN PDF p50; unit 375 -->

```c
int ret = rknn_matmul_destroy(ctx);
```

<!-- source: EN PDF p51; unit 376 -->

### 4.6 Définition de la structure de données de l'opérateur personnalisé {#46-definition-of-custom-operator-data-structure}

<!-- source: EN PDF p51; unit 377 -->

#### rknn_gpu_op_context {#rknn_gpu_op_context}

<!-- source: EN PDF p51; unit 378 -->

rknn_gpu_op_context représente les informations contextuelles de l'opérateur personnalisé exécuté par le GPU spécifié. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p51; unit 379 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| cl_context | vide* | Objet cl_context d'OpenCL, veuillez forcer la conversion de type en cl_context lors de son utilisation. |
| cl_command_queue | vide* | Objet cl_command_queue d'OpenCL, veuillez forcer la conversion de type en cl_command_queue lors de son utilisation. |
| cl_kernel | vide* | Objet cl_kernel d'OpenCL, veuillez forcer la conversion de type en cl_kernel lors de son utilisation. |

<!-- source: EN PDF p51; unit 380 -->

#### rknn_custom_op_context {#rknn_custom_op_context}

<!-- source: EN PDF p51; unit 381 -->

rknn_custom_op_context représente les informations contextuelles de l'opérateur personnalisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p51; unit 382 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| cible | rknn_target_type | Dispositif de sauvegarde qui exécute les opérateurs personnalisés: RKNN_TARGET_TYPE_CPU: CPU RKNN_TARGET_TYPE_CPU: GPU |
| internal_ctx | rknn_custom_op_interal_context | Contexte privé à l'intérieur de l'opérateur. |
| gpu_ctx | rknn_gpu_op_context | Contient les informations de contexte OpenCL de l'opérateur personnalisé. Lorsque le périphérique de moteur d'exécution est un GPU, les objets OpenCL tels que cl_context sont obtenus à partir de cette structure dans la fonction callback. |
| priv_data | vide* | Les pointeurs de données sont laissés aux développeurs pour gérer. |

<!-- source: EN PDF p52; unit 383 -->

#### rknn_custom_op_tensor {#rknn_custom_op_tensor}

<!-- source: EN PDF p52; unit 384 -->

rknn_custom_op_tensor représente les informations de tenseur entrées/sorties de l'opérateur personnalisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p52; unit 385 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| et de | rknn_tensor_attr | Contient le nom, la forme, la taille et d'autres informations du tenseur. |
| MEM | rknn_tensor_mem | Contient l'adresse mémoire de tensor, fd, offset de données valides et d'autres informations. |

<!-- source: EN PDF p52; unit 386 -->

#### rknn_custom_op_attr {#rknn_custom_op_attr}

<!-- source: EN PDF p52; unit 387 -->

rknn_custom_op_attr représente les paramètres ou les informations d'attribut de l'opérateur personnalisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p52; unit 388 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom du paramètre de l'opérateur personnalisé. |
| dtype | rknn_tensor_type | Le type de données de chaque élément. |
| n_elems | uint32_t | Nombre d'éléments. |
| données | vide* | L'adresse virtuelle du segment de mémoire de données de paramètre. |

<!-- source: EN PDF p53; unit 389 -->

#### rknn_custom_op {#rknn_custom_op}

<!-- source: EN PDF p53; unit 390 -->

rknn_custom_op représente les informations d'enregistrement de l'opérateur personnalisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source: EN PDF p53,54; unit 391,392 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| version | uint32_t | Numéro de version de l'opérateur personnalisé. |
| cible | rknn_target_type | Type de moteur d'exécution d'opérateur personnalisé. |
| op_type | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Type d'opérateur personnalisé. |
| cl_kernel_name | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Nom de la fonction du noyau OpenCL. |
| cl_kernel_source | ombilical | Nom de la ressource OpenCL. Lorsque cl_source_size est égal à 0, il représente le chemin absolu du fichier; lorsque cl_source_size est supérieur à 0, il représente la chaîne de code de fonction du noyau. |
| cl_source_size | uint64_t | Lorsque cl_kernel_source est une chaîne, elle indique la longueur de la chaîne; lorsque cl_kernel_source est un chemin de fichier, elle est réglée à 0. |
| cl_build_options | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Options de compilation pour le noyau OpenCL. |
| init | (rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* entrées, uint32_t n_inputs, rknn_custom_op_tensor* sorties, uint32_t n_outputs); | Pointeur de fonction callback d'initialisation personnalisé de l'opérateur. Appelé une fois pendant l'inscription. Il peut être réglé à NULL lorsque ce n'est pas nécessaire. |
| préparer | (rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* entrées, uint32_t n_inputs, rknn_custom_op_tensor* sorties, uint32_t n_outputs); | Pointeur de fonction de prétraitement du callback. Appelé une fois pendant rknn_run. Il peut être réglé à NULL lorsque ce n'est pas nécessaire. |
| Calcul | (rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* entrées, uint32_t n_inputs, rknn_custom_op_tensor* sorties, uint32_t n_outputs); | Le pointeur de la fonction callback de la fonction opérateur personnalisée. Appelé une fois pendant rknn_run. Impossible de régler NULL. |
| compute_native | (rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* entrées, uint32_t n_inputs, rknn_custom_op_tensor* sorties, uint32_t n_outputs); | Pointeur de fonction de callback informatique haute performance. La différence entre elle et la fonction de callback de calcul est le format de l'entrée et de sortie tensor. Pas encore pris en charge, actuellement réglé sur NULL. |
| détruire | (rknn_custom_op_context* op_ctx) | Le pointeur de la fonction callback pour détruire les ressources. Appelé une fois pendant rknn_destroy. |

<!-- source: EN PDF p55; unit 393 -->

### 4.7 Description de l'API d'opérateur personnalisé {#47-description-of-custom-operator-api}

<!-- source: EN PDF p55; unit 394 -->

#### rknn_register_custom_ops {#rknn_register_custom_ops}

<!-- source: EN PDF p55; unit 395 -->

Une fois le contexte initialisé, cette fonction est utilisée pour enregistrer plusieurs informations d'opérateur personnalisées dans le contexte, y compris les types d'opérateurs personnalisés, les types de backends en cours d'exécution, les informations du noyau OpenCL et les pointeurs de fonctions callback. Après un enregistrement réussi, pendant la phase d'inférence, l'interface rknn_run appellera la fonction de callback implémentée par le développeur.

<!-- source: EN PDF p55; unit 396 -->

| API | rknn_register_custom_ops |
| --- | --- |
| Descriptif | Enregistrez plusieurs opérateurs personnalisés dans le contexte. |
| Paramètres | rknn_context *contexte : le pointeur rknn_context. Avant que la fonction ne soit appelée, le contexte doit avoir été initialisé avec succès. |
|  | rknn_custom_op* op: le tableau d'information de l'opérateur personnalisé, chaque élément du tableau est un objet de structure rknn_custom_op. |
|  | uint32_t custom_op_num: longueur de tableau d'information de l'opérateur personnalisé. |
| Retour | int: Code d'erreur (voir Code d'erreur RKNN). |

<!-- source: EN PDF p55; unit 397 -->

Code de l'échantillon:

<!-- source: EN PDF p55; unit 398 -->

```c
// CPU operators
rknn_custom_op user_op[2];
memset(user_op, 0, 2 * sizeof(rknn_custom_op));
strncpy(user_op[0].op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op[0].version = 1;
user_op[0].target = RKNN_TARGET_TYPE_CPU;
user_op[0].init = custom_op_init_callback;
user_op[0].compute = compute_custom_softmax_float32;
user_op[0].destroy = custom_op_destroy_callback;

strncpy(user_op[1].op_type, "ArgMax", RKNN_MAX_NAME_LEN - 1);
user_op[1].version = 1;
user_op[1].target = RKNN_TARGET_TYPE_CPU;
user_op[1].init = custom_op_init_callback;
user_op[1].compute = compute_custom_argmax_float32;
user_op[1].destroy = custom_op_destroy_callback;

ret = rknn_register_custom_ops(ctx, user_op, 2);
if (ret < 0) {
 printf("rknn_register_custom_ops fail! ret = %d\n", ret);
 return -1;
}
```

<!-- source: EN PDF p56; unit 399 -->

#### rknn_custom_op_get_op_attr {#rknn_custom_op_get_op_attr}

<!-- source: EN PDF p56; unit 400 -->

Cette fonction est utilisée pour obtenir les informations de paramètre de l'opérateur personnalisé dans la fonction callback de l'opérateur personnalisé, comme le paramètre axe de l'opérateur Softmax. Elle passe dans le nom de champ du paramètre opérateur personnalisé et un pointeur de structure rknn_custom_op_attr. Après avoir appelé cette interface, la valeur du paramètre sera stockée dans le membre de données dans la structure rknn_custom_op_attr. Le développeur force le pointeur selon le membre dtype dans la structure retournée. Convertit-le en première adresse du tableau d'un type de données spécifique en langage C, puis lit la valeur du paramètre complet selon le nombre d'éléments.

<!-- source: EN PDF p56; unit 401 -->

| API | rknn_custom_op_get_op_attr |
| --- | --- |
| Descriptif | Obtenez les paramètres ou les propriétés d'un opérateur personnalisé. |
| Paramètres | rknn_custom_op_context* op_ctx : pointeur de contexte opérateur personnalisé. |
|  | const char* attr_name : nom de champ du paramètre opérateur personnalisé. |
|  | rknn_custom_op_attr* op_attr : une structure représentant la valeur de paramètre de l'opérateur personnalisé. |
| Retour | Aucune valeur. |

<!-- source: EN PDF p56; unit 402 -->

Code de l'échantillon:

<!-- source: EN PDF p56; unit 403 -->

```c
rknn_custom_op_attr op_attr;
rknn_custom_op_get_op_attr(op_ctx, "axis", &op_attr);
if (op_attr.n_elems == 1 && op_attr.dtype == RKNN_TENSOR_INT64) {
  axis = ((int64_t*)op_attr.data)[0];
}
…
```

<!-- source: EN PDF p57; unit 404 -->

## 5. Code d'erreur RKNN {#5-rknn-error-code}

<!-- source: EN PDF p57; unit 405 -->

Le code de retour de la fonction API RKNN est défini comme indiqué dans le tableau suivant.

<!-- source: EN PDF p57; unit 406 -->

| Code d'erreur | Message |
| --- | --- |
| RKNN_SUCC(0) | L'exécution est réussie. |
| RKNN_ERR_FAIL (-1) | Erreur d'exécution. |
| RKNN_ERR_TIMEOUT (-2) | Délai d'exécution. |
| RKNN_ERR_DEVICE_UNAVAILABLE (-3) | Le périphérique NPU n'est pas disponible. |
| RKNN_ERR_MALLOC_FAIL (-4) | L'allocation de la mémoire est ratée. |
| RKNN_ERR_PARAM_INVALID (-5) | Erreur de paramètre. |
| RKNN_ERR_MODEL_INVALID (-6) | Le modèle RKNN est invalide. |
| RKNN_ERR_CTX_INVALID (-7) | rknn_context est invalide. |
| RKNN_ERR_INPUT_INVALID (-8) | L'objet rknn_input est invalide. |
| RKNN_ERR_OUTPUT_INVALID (-9) | L'objet rknn_output est invalide. |
| RKNN_ERR_DEVICE_UNMATCH (-10) | La version ne correspond pas. |
| RKNN_ERR_INCOMPATILE_OPTIMIZATION_LEVEL_VERSION (-12) | Ce modèle RKNN utilise le mode d'optimisation de niveau, mais pas compatible avec le pilote actuel. |
| RKNN_ERR_TARGET_PLATFORM_UNMATCH (-13) | Ce modèle RKNN n'est pas compatible avec la plate-forme actuelle. |

{% endraw %}
