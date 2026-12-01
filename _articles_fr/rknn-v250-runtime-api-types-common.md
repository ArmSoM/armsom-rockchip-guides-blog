---
layout: article
title: RKNN Runtime C API V2.5.0 — Codes d'état, tenseurs, types de mémoire et d'extension
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-types-common
slug: rknn-v250-runtime-api-types-common
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Codes d'état, tenseurs, types de mémoire et d'extension Exclusivement Paramètres complets, exemples et contraintes de la plate-forme
excerpt: RKNN Runtime C API V2.5.0 — Codes d'état, tenseurs, types de mémoire et d'extension Exclusivement Paramètres complets, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-runtime-api-types-common/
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

<!-- source EN p36 unit 399 -->

## 6. Référence du type {#6-type-reference}

<!-- source EN p36 unit 400 -->

### 6.1. Codes de statut {#61-status-codes}

<!-- source EN p36 unit 401 -->

Le code de retour de la fonction API RKNN est défini comme indiqué dans le tableau suivant.

<!-- source EN p36 unit 402 -->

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
| RKNN_ERR_INCOMPATILE_PRE_COMPILE_MODEL (-11) | Ce modèle RKNN utilise le mode pre_compile, mais n'est pas compatible avec le pilote actuel. |
| RKNN_ERR_INCOMPATILE_OPTIMIZATION_LEVEL_VERSION (-12) | Ce modèle RKNN utilise le mode d'optimisation de niveau, mais pas compatible avec le pilote actuel. |
| RKNN_ERR_TARGET_PLATFORM_UNMATCH (-13) | Ce modèle RKNN n'est pas compatible avec la plate-forme actuelle. |
| RKNN_ERR_KEY_INVALID (-14) | L'enveloppe de la clé de déchiffrement est invalide ou ne peut pas être analysée. |
| RKNN_ERR_DECRYPT_FAILED (-15) | Le décryptage du modèle ou de l'enveloppe des clés a échoué. |
| RKNN_ERR_SOC_BIND_FAILED (-16) | La plate-forme actuelle de SoC ne correspond à aucune plate-forme liée (défaut de liaison SoC). |

<!-- source EN p36 unit 403 -->

### 6.2. Structures communes {#62-common-structures}

<!-- source EN p36 unit 404 -->

### rknn_sdk_version {#rknn_sdk_version}

<!-- source EN p36 unit 405 -->

La structure rknn_sdk_version est utilisée pour indiquer les informations de version du SDK RKNN. Le tableau suivant présente la définition:

<!-- source EN p36 unit 406 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| api_version | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Informations sur la version de l'API SDK. |
| drv_version | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Informations sur la version du pilote SDK. |

<!-- source EN p36 unit 407 -->

### rknn_input_output_num {#rknn_input_output_num}

<!-- source EN p36 unit 408 -->

La structure rknn_input_output_num représente le nombre d'entrées et de sorties Tensor,Le tableau suivant montre la définition:

<!-- source EN p36 unit 409 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| n_input | uint32_t | Le nombre de tenseurs d'entrée. |
| n_output | uint32_t | Le nombre de tenseurs de sortie. |

<!-- source EN p36 unit 410 -->

### rknn_input_range {#rknn_input_range}

<!-- source EN p37 unit 411 -->

La structure rknn_input_range représente une information de la liste de formes de support d'entrée. Il contient l'index d'entrée, le nombre de formes supportées, le format de mise en page des données, le nom et la liste de formes. La définition de la structure spécifique est présentée dans le tableau suivant:

<!-- source EN p37 unit 412 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| indice | uint32_t | La position de l'index de l'entrée. |
| shape_number | uint32_t | Le nombre de formes d'entrée supportées par le modèle RKNN. |
| FMt | rknn_tensor_format | Le format de mise en page des données correspondant à la forme. |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom de l'entrée. |
| dyn_range | uint32_t[][] | La liste de formes d'entrée, qui est un tableau bidimensionnel contenant plusieurs tableaux de formes, et la forme est stockée en premier. |
| n_dims | uint32_t | Le nombre de dimensions valables pour chaque tableau de forme. |

<!-- source EN p37 unit 413 -->

### rknn_tensor_attr {#rknn_tensor_attr}

<!-- source EN p37 unit 414 -->

La structure rknn_tensor_attr représente l'attribut du Tensor du modèle. Le tableau suivant présente la définition:

<!-- source EN p37 unit 415 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| indice | uint32_t | Indique la position de l'index de l'entrée et de la sortie Tensor. |
| n_dims | uint32_t | Le nombre de dimensions de Tensor. |
| DIMNÉS | uint32_t[] | Valeurs pour chaque dimension. |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Nom de la tente. |
| n_elems | uint32_t | Le nombre d'éléments de données Tensor. |
| taille | uint32_t | La taille de mémoire des données Tensor. |
| FMt | rknn_tensor_format | Le format de la dimension Tensor, a le format suivant: RKNN_TENSOR_NCHW, RKNN_TENSOR_NHWC, RKNN_TENSOR_NC1HWC2 |
| type | rknn_tensor_type | Type de données Tensor, a les types de données suivants: RKNN_TENSOR_FLOAT32, RKNN_TENSOR_FLOAT16, RKNN_TENSOR_INT8, RKNN_TENSOR_UINT8, RKNN_TENSOR_INT16, RKNN_TENSOR_UINT16, RKNN_TENSOR_INT32, RKNN_TENSOR_UINT32, RKNN_TENSOR_INT64, RKNN_TENSOR_BOOL, RKNN_TENSOR_INT4, RKNN_TENSOR_BFLOAT16 |
| qnt_type | rknn_tensor_qnt_type | Type de quantification de tension, a les types suivants de quantification: RKNN_TENSOR_QNT_NONE: Non quantifié; RKNN_TENSOR_QNT_DFP: Quantification dynamique de points fixes; RKNN_TENSOR_QNT_AFFINE_ASYMMETRIC: Quantification asymétrique. |
| La | int8_t | RKNN_TENSOR_QNT_DFP : paramètre de quantification. |
| zp | int32_t | Le point zéro pour la quantification RKNN_TENSOR_QNT_AFFINE_ASYMMETRIC. |
| Échelle | flotteur | RKNN_TENSOR_QNT_AFFINE_ASYMMETRIC : paramètre de quantification. |
| w_stride | uint32_t | Le nombre de pixels qui stockent en fait une ligne de données d'image, qui est égale au nombre de pixels de données valides dans une ligne + le nombre de pixels invalides qui sont remplis pour le matériel de sauter rapidement à la ligne suivante (unité: par pixel) . |
| size_with_stride | uint32_t | La taille réelle des octets des données d'image (y compris la taille des octets des pixels non valides remplis). |
| pass_through | uint8_t | 0: signifie données non converties. 1 : signifie les données converties, Note : La conversion comprend la normalisation et la quantification. |
| h_stride | uint32_t | Ceci est utilisé uniquement dans le contexte de l'entrée multi-lots et peut être défini par les utilisateurs. L'objectif de cette option est de permettre au NPU de lire correctement le début de l'adresse mémoire pour chaque lot. Il est équivalent à la hauteur d'entrée du modèle original + le nombre de pixels invalides qui sont remplis pour le matériel de sauter rapidement à la ligne suivante. Si sa valeur est 0, elle est la même que la hauteur d'entrée du modèle (unité: par pixel). |

<!-- source EN p37 unit 416 -->

### rknn_perf_detail {#rknn_perf_detail}

<!-- source EN p38 unit 417 -->

La structure rknn_perf_detail représente les détails de performance du modèle. La définition de la structure est présentée dans le tableau suivant : (Note : RV1106/RV1103/RV1106B/RV1103B/RK2118 non pris en charge)

<!-- source EN p38 unit 418 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| perf_data | ombilical | Les détails de performance contiennent le temps d'exécution de chaque couche du réseau stocké dans le type de chaîne. |
| data_len | uint64_t | La longueur des données du type de chaîne de caractères perf_data. |

<!-- source EN p38 unit 419 -->

### rknn_perf_run {#rknn_perf_run}

<!-- source EN p38 unit 420 -->

La structure rknn_perf_run représente le temps d'inférence total du modèle. La définition de la structure est présentée dans le tableau suivant : (Note : RV1106/RV1103/RV1106B/RV1103B/RK2118 non pris en charge)

<!-- source EN p38 unit 421 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| run_duration | int64_t | La durée totale d'inférence du réseau (sans tenir compte de la mise en valeur des entrées/sorties) en microsecondes. |

<!-- source EN p38 unit 422 -->

### rknn_mem_size {#rknn_mem_size}

<!-- source EN p38 unit 423 -->

La structure rknn_mem_size représente l'allocation de mémoire lorsque le modèle est initialisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p38 unit 424 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| total_weight_size | uint32_t | La taille de mémoire allouée pour les poids du réseau. |
| total_internal_size | uint32_t | La taille de mémoire allouée pour la tenseur interne du réseau. |
| total_dma_allocated_size | uint64_t | Toute la taille de mémoire dma allouée au réseau. |
| total_sram_size | uint32_t | Seulement pour RK3588, taille de mémoire SRAM réservée au NPU (voir \&lt;\<br&gt;&lt;RK3588_NPU_SRAM_usage.md&gt;> pour plus de détails) . |
| free_sram_size | uint32_t | Seulement pour RK3588, le SRAM actuel disponible (voir \&lt;\<br&gt;&lt;RK3588_NPU_SRAM_usage.md&gt;> pour plus de détails) . |
| réservé[10] | uint32_t | Réserve. |

<!-- source EN p38 unit 425 -->

### rknn_tensor_mem {#rknn_tensor_mem}

<!-- source EN p38 unit 426 -->

La structure rknn_tensor_mem représente les informations de mémoire tensor. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p38 unit 427 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| virt_addr | vide* | L'adresse virtuelle du tenseur. |
| phys_addr | uint64_t | L'adresse physique du tenseur. |
| fd | int32_t | Le descripteur du fichier de tenseur. |
| décaissé | int32_t | Le décalage de fd et adresse virtuelle. |
| taille | uint32_t | La taille réelle du tenseur. |
| drapeaux | uint32_t | rknn_tensor_mem a le type de drapeaux suivant : RKNN_TENSOR_MEMORY_FLAGS_ALLOC_INSIDE : indique que la structure rknn_tensor_mem est créée pendant l'exécution ; RKNN_TENSOR_MEMORY_FLAGS_FROM_FD : Il représente la rknn_tensor_mem créée par fd ; RKNN_TENSOR_MEMORY_FLAGS_FROM_PHYS : Il représente la rknn_tensor_mem créée par adresse physique ; L'utilisateur n'a pas besoin de prêter attention aux drapeaux. |
| priv_data | vide* | données privées. |

### rknn_input {#rknn_input}

<!-- source EN p38 unit 428 -->

La structure rknn_input représente une entrée de données dans le modèle, utilisée comme paramètre pour la fonction rknn_inputs_set. Le tableau suivant présente la définition:

<!-- source EN p38 unit 429 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| indice | uint32_t | La position de l'index de cette entrée. |
| buf | vide* | Le pointeur du tampon de données d'entrée. |
| taille | uint32_t | La taille de mémoire du tampon de données d'entrée. |
| pass_through | uint8_t | Lorsque le paramètre est 1, buf sera directement réglé sur le nœud d'entrée du modèle sans aucun pré-traitement. |
| type | rknn_tensor_type | Le type de données d'entrée. |
| FMt | rknn_tensor_format | Format des données d'entrée. |

<!-- source EN p39 unit 431 -->

### rknn_output {#rknn_output}

<!-- source EN p39 unit 432 -->

La structure rknn_output représente une sortie de données du modèle, utilisée comme paramètre pour la fonction rknn_outputs_get. Cette structure sera assignée avec les données après avoir appelé rknn_outputs_get. Le tableau suivant présente la définition de chaque membre de rknn_output:

<!-- source EN p39 unit 433 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| want_float | uint8_t | Indique si les données de sortie doivent être converties en type flotteur, ce champ est défini par l'utilisateur. |
| is_prealloc | uint8_t | Indique si le tampon qui stocke les données de sortie est pré-attribué, ce champ est défini par l'utilisateur. |
| indice | uint32_t | La position de l'index de cette sortie, ce champ est défini par l'utilisateur, ce champ est retourné par l'interface. |
| buf | vide* | Le pointeur pointant vers le tampon de données de sortie, ce champ est retourné par l'interface. |
| taille | uint32_t | Taille du tampon de données de sortie en octet, ce champ est retourné par l'interface. |

<!-- source EN p39 unit 434 -->

### rknn_decrypt_key_mem {#rknn_decrypt_key_mem}

<!-- source EN p39 unit 435 -->

La structure rknn_decrypt_key_mem est une structure d'aide pour le passage de l'enveloppe clé de modèle chiffré à rknn_init via le membre user_key de rknn_init_extend. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p39 unit 436 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| key_data | vide* | Pointeur vers la mémoire de l'enveloppe de touches RKKE. |
| key_size | uint32_t | Longueur de l'enveloppe de la clé en octets. |

<!-- source EN p39 unit 437 -->

### rknn_init_extend {#rknn_init_extend}

<!-- source EN p39 unit 438 -->

La structure rknn_init_extend représente l'information étendue lorsque le modèle est initialisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p39 unit 439 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| Ctx | rknn_context | L'objet initialisé rknn_context. |
| real_model_offset | int32_t | Le vrai décalage qui est dans le fichier modèle .rknn. Valable uniquement lorsque l'on utilise le chemin de fichier comme paramètre initialisé ou tampon modèle à copie zéro. |
| real_model_size | uint32_t | La taille réelle du fichier modèle rknn. Valable uniquement lorsque l'on utilise le chemin de fichier comme paramètre initialisé ou tampon modèle à copie zéro. |
| model_buffer_fd | int32_t | Le fd représenté par la mémoire de modèle attribuée par le NPU après initialisation avec le drapeau RKNN_FLAG_MODEL_BUFFER_ZERO_COPY. |
| model_buffer_flags | uint32_t | Le drapeau de mémoire représenté par la mémoire du modèle attribuée par le NPU après initialisation avec le drapeau RKNN_FLAG_MODEL_BUFFER_ZERO_COPY. |
| user_key | rknn_decrypt_key_mem* | Pointeur vers la clé de chiffrement fournie par l'utilisateur (rknn_decrypt_key_mem*). Utilisé pour charger des modèles cryptés RKCE. Set to NULL pour les modèles en texte simple. |
| réservé | uint8_t[] | Les données réservées. |

<!-- source EN p39 unit 440 -->

### rknn_run_extend {#rknn_run_extend}

<!-- source EN p39 unit 441 -->

La structure rknn_run_extend représente l'information étendue lors de l'inférence du modèle. Il n'est pas disponible actuellement. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p40 unit 442 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| frame_id | uint64_t | L'indice de cadre de l'inférence actuelle. |
| non_block | int32_t | 0 signifie le mode de blocage, 1 signifie le mode non-bloquant, le mode non-bloquant signifie que l'appel rknn_run retourne immédiatement. |
| timeout_ms | int32_t | Le délai de l'inférence en millisecondes. |
| fence_fd | int32_t | Pour l'inférence non-blocage (Non disponible) . |

<!-- source EN p40 unit 443 -->

### rknn_output_extend {#rknn_output_extend}

<!-- source EN p40 unit 444 -->

La structure rknn_output_extend signifie obtenir l'information étendue de la sortie. Il n'est pas disponible actuellement. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p40 unit 445 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| frame_id | uint64_t | L'indice de trame du résultat de sortie. |

<!-- source EN p40 unit 446 -->

### rknn_custom_string {#rknn_custom_string}

<!-- source EN p40 unit 447 -->

La structure rknn_custom_string représente la chaîne personnalisée définie par l'utilisateur lors de la conversion du modèle RKNN. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p40 unit 448 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| chaîne | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Chaîne définie par l'utilisateur. |

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
