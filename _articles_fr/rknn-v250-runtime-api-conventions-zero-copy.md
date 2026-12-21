---
layout: article
title: RKNN Runtime C API V2.5.0 — Propriété de la mémoire et flux de copie générale/zéro
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-conventions-zero-copy
slug: rknn-v250-runtime-api-conventions-zero-copy
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Propriété de la mémoire et flux de copie générale/zéro.
excerpt: RKNN Runtime C API V2.5.0 — Propriété de la mémoire et flux de copie générale/zéro.
permalink: /fr/articles/rknn-v250-runtime-api-conventions-zero-copy/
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

<!-- source EN p8 unit 38 -->

## 3. C Conventions communes de l'API {#3-c-api-common-conventions}

<!-- source EN p8 unit 39 -->

### 3.1 Différences entre les plates-formes {#31-platform-differences}

<!-- source EN p8 unit 40 -->

En raison des différentes caractéristiques matérielles des différentes plateformes de puces, l'interface de l'API RKNN C et le support des paramètres d'interface sont également différents. Le support de l'interface API RKNN C de chaque plateforme matérielle est présenté au tableau 3-1:

<!-- source EN p8 unit 41 -->

Tableau 3-1 Prise en charge de l'interface API RKNN C pour chaque plate-forme matérielle

<!-- source EN p8 unit 42 -->

|  | API RKNN C | RV1126B/RK3562/ RK3566/RK3568 | RK3576/RK3588 | RV1106/RV1103/ RV1103B/RV1106B | RK2118 |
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

<!-- source EN p9 unit 43 -->

Les paramètres de requête pris en charge par chaque plate-forme matérielle utilisant la fonction rknn_query sont présentés dans le tableau 3-2:

<!-- source EN p9 unit 44 -->

Tableau 3-2 Paramètres de requête pris en charge par la fonction rknn_query sur chaque plateforme matérielle

<!-- source EN p9 unit 45 -->

|  | Params rknn_query | RV1126B/RK3562/ RK3566/RK3568 | RK3576/ RK3588 | RV1106/RV1103/ RV1103B/RV1106B/RK2118 |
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

<!-- source EN p9 unit 46 -->

### 3.2 Propriété de la mémoire {#32-memory-ownership}

<!-- source EN p9 unit 47 -->

Mémoire attribuée par l'API : La mémoire tensor attribuée via rknn_create_mem appartient à l'appelant et doit être libérée en appelant rknn_destroy_mem lorsqu'elle n'est plus utilisée. Évitez la double libération.

<!-- source EN p9 unit 48 -->

Mémoire attribuée par l'utilisateur : La mémoire attribuée par l'utilisateur acceptée par rknn_set_weight_mem, rknn_set_internal_mem et rknn_set_io_mem reste la propriété de l'appelant et doit être libérée par l'appelant après utilisation.

<!-- source EN p9 unit 49 -->

Enveloppeurs de mémoire externe : rknn_create_mem_from_fd, rknn_create_mem_from_phys et rknn_create_mem_from_mb_blk associent des mémoires déjà attribuées (représentées par un descripteur de fichier, une adresse physique ou mb_blk) avec le cadre RKNN pour la copie zéro. L'objet rknn_tensor_mem enveloppé doit toujours être libéré via rknn_destroy_mem.

<!-- source EN p9 unit 50 -->

### 3.3 Validité des données d'entrée et de sortie {#33-input-and-output-data-validity}

<!-- source EN p9 unit 51 -->

Le tableau d'entrées et les données d'entrées indiquées par buf de rknn_inputs_set doivent rester valides pendant l'appel.

<!-- source EN p9 unit 52 -->

Le tableau de sorties de rknn_outputs_get doit être créé par l'utilisateur à l'avance avec l'index défini; lorsque is_prealloc est 1, buf est pré-allotté par l'utilisateur et doit rester valide pendant l'appel; lorsque is_prealloc est 0, buf est attribué par l'interface et doit rester valide jusqu'à ce que rknn_outputs_release le libère. Après la libération, le pointeur de buf devient invalide et ne doit plus être utilisé.

<!-- source EN p9 unit 53 -->

La mémoire tensor entrée/sortie via rknn_set_io_mem doit rester valide pendant l'appel et doit être réglée avant d'appeler rknn_run.

<!-- source EN p9 unit 54 -->

### 3.4 Retour des valeurs et gestion des erreurs {#34-return-values-and-error-handling}

<!-- source EN p10 unit 55 -->

La plupart des interfaces renvoient un code d'état int : 0 indique le succès et une valeur négative indique une erreur. Quelques interfaces renvoient des pointeurs (comme rknn_create_mem, rknn_create_mem_from_fd, rknn_create_mem_from_phys, rknn_create_mem_from_mb_blk) et retournent NULL en cas d'échec.

<!-- source EN p10 unit 56 -->

Pour les définitions complètes des codes de statut, voir 6.1 Codes de statut.

<!-- source EN p10 unit 57 -->

L'appelant doit vérifier la valeur de retour de chaque appel et, lors de la gestion des erreurs, localiser le problème en fonction du code d'état (par exemple, RKNN_ERR_DEVICE_UNMATCH indique un défaut de correction de version, et RKNN_ERR_CTX_INVALID indique un contexte non valide).

<!-- source EN p10 unit 58 -->

### 3.5 API générale et API à copie zéro {#35-general-api-and-zero-copy-api}

<!-- source EN p10 unit 59 -->

Lorsqu'on inferre un modèle RKNN, les données brutes passent par trois flux principaux : le traitement d'entrée, le NPU exécutant le modèle et le traitement de sortie. Selon le format d'entrée et la méthode de quantification du modèle, il y a deux flux de traitement à l'intérieur de l'interface : l'API générale et l'API à copie zéro. Les principales différences entre les deux types d'utilisation sont les suivantes:

<!-- source EN p10 unit 60 -->

API générale : Fournit un ensemble simple et facile d'utilisation d'interfaces d'inférence (rknn_inputs_set/rknn_outputs_get/rknn_outputs_release). Chaque fois que les données de la période sont mises à jour, les données attribuées par le module externe doivent être copiées dans la mémoire d'entrée du NPU. La normalisation, la quantification, la conversion de la disposition des données et la déquantisation sont principalement effectuées sur le processeur, tandis que l'inférence du modèle tourne sur le NPU.

<!-- source EN p10 unit 61 -->

API de copie zéro : crée ou enveloppe la mémoire par des interfaces telles que rknn_create_mem/rknn_create_mem_from_fd/rknn_create_mem_from_phys, puis définit la mémoire entrée/sortie via rknn_set_io_mem. Il utilise directement la mémoire pré-allotée (créée par l'exécution NPU ou par un autre cadre externe tel que DRM), réduisant les copies de mémoire, offrant de meilleures performances et une bande passante plus faible. Normalisation, quantification et inférence de modèle sont toutes exécutées sur le NPU.

<!-- source EN p10 unit 62 -->

Sélection de l'interface : Lorsque les données d'entrée de l'utilisateur ont uniquement une adresse virtuelle, seule l'API générale peut être utilisée; lorsque les données d'entrée ont une adresse physique ou fd, l'API à copie zéro est utilisée. L'API générale et l'API à copie zéro ne peuvent être mélangés.

<!-- source EN p10 unit 63 -->

Débit d'appel général de l'API (comme indiqué à la figure 3-1) :

<!-- source EN p10 unit 64 -->

1. Appeler rknn_init() pour initialiser le modèle;

<!-- source EN p10 unit 65 -->

2. Appeler rknn_query() pour interroger les attributs entrée/sortie du modèle;

<!-- source EN p10 unit 66 -->

3. Préprocéder l'entrée;

<!-- source EN p10 unit 67 -->

4. Appeler rknn_inputs_set() pour définir les données d'entrée;

<!-- source EN p10 unit 68 -->

5. Appeler rknn_run() pour effectuer l'inférence du modèle;

<!-- source EN p10 unit 69 -->

6. Appelez rknn_outputs_get() pour obtenir les données de résultat de l'inférence;

<!-- source EN p10 unit 70 -->

7. Après traitement de la sortie;

<!-- source EN p10 unit 71 -->

8. Appeler rknn_outputs_release() pour libérer la mémoire de données de sortie;

<!-- source EN p10 unit 72 -->

9. Appelez rknn_destroy() pour détruire RKNN.

<!-- source EN p11 unit 73 -->

![Figure tirée de la source PDF — 11](/assets/images/rknn-v250/apis/runtime/en/p011-figure-01.webp)

<!-- source EN p11 unit 74 -->

Figure 3-1 Débit d'appel général de l'API

<!-- source EN p11 unit 75 -->

Flux d'appel API à copie zéro (en prenant comme exemple la mémoire d'entrée/sortie attribuée par l'exécution, comme le montre la figure 3-2):

<!-- source EN p11 unit 76 -->

1. Appeler rknn_init() pour initialiser le modèle;

<!-- source EN p11 unit 77 -->

2. Appeler rknn_query() pour interroger les attributs natifs d'entrée/sortie du modèle (RKNN_QUERY_NATIVE_INPUT_ATTR/RKNN_QUERY_NATIVE_OUTPUT_ATTR);

<!-- source EN p11 unit 78 -->

3. Préprocéder l'entrée (facultatif);

<!-- source EN p11 unit 79 -->

4. Appeler rknn_create_mem() pour créer les structures d'entrée/sortie rknn_tensor_mem (utiliser rknn_create_mem_from_fd()/rknn_create_mem_from_phys() pour la mémoire attribuée de l'extérieur);

<!-- source EN p11 unit 80 -->

5. Appeler rknn_set_io_mem() pour définir la mémoire entrée/sortie;

<!-- source EN p11 unit 81 -->

6. Appeler rknn_run() pour effectuer l'inférence du modèle;

<!-- source EN p11 unit 82 -->

7. Lire les informations de mémoire de sortie à partir de la structure et du postprocessus rknn_tensor_mem;

<!-- source EN p11 unit 83 -->

8. Appeler rknn_destroy_mem() pour libérer la mémoire entrée/sortie;

<!-- source EN p11 unit 84 -->

9. Appelez rknn_destroy() pour détruire RKNN.

<!-- source EN p12 unit 85 -->

![Figure tirée de la source PDF — 12](/assets/images/rknn-v250/apis/runtime/en/p012-figure-01.webp)

<!-- source EN p12 unit 86 -->

Figure 3-2 Flux d'appel API à copie zéro (entrée/sortie attribuée en interne)

<!-- source EN p12 unit 87 -->

Pour l'utilisation détaillée de rknn_set_io_mem(), voir rknn_set_io_mem en 5.4 Tenseur et mémoire.

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
