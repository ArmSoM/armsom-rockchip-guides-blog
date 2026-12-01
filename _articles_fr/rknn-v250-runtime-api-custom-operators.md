---
layout: article
title: RKNN Runtime C API V2.5.0 — Enregistrement et attributs personnalisés de l'opérateur
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-custom-operators
slug: rknn-v250-runtime-api-custom-operators
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Enregistrement et attributs personnalisés de l'opérateur Obtenir des paramètres complets, des exemples et des contraintes de plate-forme
excerpt: RKNN Runtime C API V2.5.0 — Enregistrement et attributs personnalisés de l'opérateur Obtenir des paramètres complets, des exemples et des contraintes de plate-forme
permalink: /fr/articles/rknn-v250-runtime-api-custom-operators/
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

<!-- source EN p34 unit 386 -->

### 5.6. Opérateurs personnalisés {#56-custom-operators}

<!-- source EN p34 unit 387 -->

Enregistrement personnalisé de l'opérateur et récupération des attributs de l'opérateur.

<!-- source EN p34 unit 388 -->

### rknn_register_custom_ops {#rknn_register_custom_ops}

<!-- source EN p34 unit 389 -->

Une fois le contexte initialisé, cette fonction est utilisée pour enregistrer plusieurs informations d'opérateur personnalisées dans le contexte, y compris les types d'opérateurs personnalisés, les types de backends en cours d'exécution, les informations du noyau OpenCL et les pointeurs de fonctions callback. Après un enregistrement réussi, pendant la phase d'inférence, l'interface rknn_run appellera la fonction de callback implémentée par le développeur.

<!-- source EN p34 unit 390 -->

| API | rknn_register_custom_ops |
| --- | --- |
| Descriptif | Enregistrez plusieurs opérateurs personnalisés dans le contexte. |
| Paramètres | rknn_context *contexte : le pointeur rknn_context. Avant que la fonction ne soit appelée, le contexte doit avoir été initialisé avec succès. |
| Paramètres | rknn_custom_op* op: le tableau d'information de l'opérateur personnalisé, chaque élément du tableau est un objet de structure rknn_custom_op. |
| Paramètres | uint32_t custom_op_num: longueur de tableau d'information de l'opérateur personnalisé. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p35 unit 392 -->

Code de l'échantillon:

<!-- source EN p35 unit 393 -->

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

<!-- source EN p35 unit 394 -->

### rknn_custom_op_get_op_attr {#rknn_custom_op_get_op_attr}

<!-- source EN p35 unit 395 -->

Cette fonction est utilisée pour obtenir les informations de paramètre de l'opérateur personnalisé dans la fonction callback de l'opérateur personnalisé, comme le paramètre axe de l'opérateur Softmax. Elle passe dans le nom de champ du paramètre opérateur personnalisé et un pointeur de structure rknn_custom_op_attr. Après avoir appelé cette interface, la valeur du paramètre sera stockée dans le membre de données dans la structure rknn_custom_op_attr. Le développeur force le pointeur selon le membre dtype dans la structure retournée. Convertit-le en première adresse du tableau d'un type de données spécifique en langage C, puis lit la valeur du paramètre complet selon le nombre d'éléments.

<!-- source EN p35 unit 396 -->

| API | rknn_custom_op_get_op_attr |
| --- | --- |
| Descriptif | Obtenez les paramètres ou les propriétés d'un opérateur personnalisé. |
| Paramètres | rknn_custom_op_context* op_ctx : pointeur de contexte opérateur personnalisé. |
| Paramètres | const char* attr_name : nom de champ du paramètre opérateur personnalisé. |
| Paramètres | rknn_custom_op_attr* op_attr : une structure représentant la valeur de paramètre de l'opérateur personnalisé. |
| Retour | Aucune valeur. |

<!-- source EN p35 unit 397 -->

Code de l'échantillon:

<!-- source EN p35 unit 398 -->

```c
rknn_custom_op_attr op_attr;
rknn_custom_op_get_op_attr(op_ctx, "axis", &op_attr);
if (op_attr.n_elems == 1 && op_attr.dtype == RKNN_TENSOR_INT64) {
   axis = ((int64_t*)op_attr.data)[0];
}
...
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
