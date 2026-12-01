---
layout: article
title: RKNN Runtime C API V2.5.0 — Types d'opérateurs personnalisés et migration d'API obsolète
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-types-custom-migration
slug: rknn-v250-runtime-api-types-custom-migration
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Types d'opérateurs personnalisés et migration d'API obsolète Obtenir des paramètres complets, des exemples et des contraintes de plate-forme
excerpt: RKNN Runtime C API V2.5.0 — Types d'opérateurs personnalisés et migration d'API obsolète Obtenir des paramètres complets, des exemples et des contraintes de plate-forme
permalink: /fr/articles/rknn-v250-runtime-api-types-custom-migration/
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

<!-- source EN p43 unit 467 -->

### 6.4. Structures d'opérateurs personnalisés {#64-custom-operator-structures}

<!-- source EN p43 unit 468 -->

### rknn_gpu_op_context {#rknn_gpu_op_context}

<!-- source EN p43 unit 469 -->

rknn_gpu_op_context représente les informations contextuelles de l'opérateur personnalisé exécuté par le GPU spécifié. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p43 unit 470 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| cl_context | vide* | Objet cl_context d'OpenCL, veuillez forcer la conversion de type en cl_context lors de son utilisation. |
| cl_command_queue | vide* | Objet cl_command_queue d'OpenCL, veuillez forcer la conversion de type en cl_command_queue lors de son utilisation. |
| cl_kernel | vide* | Objet cl_kernel d'OpenCL, veuillez forcer la conversion de type en cl_kernel lors de son utilisation. |

<!-- source EN p43 unit 471 -->

### rknn_custom_op_context {#rknn_custom_op_context}

<!-- source EN p43 unit 472 -->

rknn_custom_op_context représente les informations contextuelles de l'opérateur personnalisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p43 unit 473 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| cible | rknn_target_type | Dispositif de sauvegarde qui exécute les opérateurs personnalisés: RKNN_TARGET_TYPE_CPU: CPU RKNN_TARGET_TYPE_CPU: GPU |
| internal_ctx | rknn_custom_op_interal_context | Contexte privé à l'intérieur de l'opérateur. |
| gpu_ctx | rknn_gpu_op_context | Contient les informations de contexte OpenCL de l'opérateur personnalisé. Lorsque le périphérique de moteur d'exécution est un GPU, les objets OpenCL tels que cl_context sont obtenus à partir de cette structure dans la fonction callback. |
| priv_data | vide* | Les pointeurs de données sont laissés aux développeurs pour gérer. |

<!-- source EN p43 unit 474 -->

### rknn_custom_op_tensor {#rknn_custom_op_tensor}

<!-- source EN p43 unit 475 -->

rknn_custom_op_tensor représente les informations de tenseur entrées/sorties de l'opérateur personnalisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p43 unit 476 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| et de | rknn_tensor_attr | Contient le nom, la forme, la taille et d'autres informations du tenseur. |
| MEM | rknn_tensor_mem | Contient l'adresse mémoire de tensor, fd, offset de données valides et d'autres informations. |

<!-- source EN p43 unit 477 -->

### rknn_custom_op_attr {#rknn_custom_op_attr}

<!-- source EN p43 unit 478 -->

rknn_custom_op_attr représente les paramètres ou les informations d'attribut de l'opérateur personnalisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p43 unit 479 -->

| Champ | Tapez | Signification |
| --- | --- | --- |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom du paramètre de l'opérateur personnalisé. |
| dtype | rknn_tensor_type | Le type de données de chaque élément. |
| n_elems | uint32_t | Nombre d'éléments. |
| données | vide* | L'adresse virtuelle du segment de mémoire de données de paramètre. |

<!-- source EN p43 unit 480 -->

### rknn_custom_op {#rknn_custom_op}

<!-- source EN p43 unit 481 -->

rknn_custom_op représente les informations d'enregistrement de l'opérateur personnalisé. La définition de la structure est présentée dans le tableau suivant:

<!-- source EN p43 unit 482 -->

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

<!-- source EN p45 unit 484 -->

## 7. Changements, amortissement et migration des API {#7-api-changes-deprecation-and-migration}

<!-- source EN p45 unit 485 -->

Les ajouts, modifications et déprécations d'interface de chaque version de l'API RKNN C sont décrits dans la table "Histoire de la révision" de la préface de ce manuel.

<!-- source EN p45 unit 486 -->

La version actuelle (V2.5.0) contient les interfaces dépréciées suivantes. Veuillez utiliser leurs interfaces de remplacement :

<!-- source EN p45 unit 487 -->

| Interface obsolète | Interface de remplacement |
| --- | --- |
| rknn_set_input_shape | rknn_set_input_shapes |
| rknn_matmul_create_dyn_shape | rknn_matmul_create_dynamic_shape |

<!-- source EN p45 unit 488 -->

Pour les détails des interfaces dépréciées ci-dessus, voir rknn_set_input_shape (déprécié) en 5.3 Exécution par inférence et rknn_matmul_create_dyn_shape (déprécié) en 5.5 Multiplication de matrice.

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
