---
layout: article
title: RKNN Runtime C API V2.5.0 — Attribution et synchronisation de la mémoire de Tensor
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-tensor-memory
slug: rknn-v250-runtime-api-tensor-memory
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Attribution et synchronisation de la mémoire de Tensor
excerpt: RKNN Runtime C API V2.5.0 — Attribution et synchronisation de la mémoire de Tensor
permalink: /fr/articles/rknn-v250-runtime-api-tensor-memory/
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

<!-- source EN p25 unit 279 -->

### 5.4. Ténèbre et mémoire {#54-tensor-and-memory}

<!-- source EN p25 unit 280 -->

Attribution de mémoire de tension, libération, synchronisation et réglage de mémoire défini par l'utilisateur.

<!-- source EN p25 unit 281 -->

### rknn_create_mem_from_phys {#rknn_create_mem_from_phys}

<!-- source EN p25 unit 282 -->

Lorsque l'utilisateur veut attribuer la mémoire pour NPU, la fonction rknn_create_mem_from_phys peut créer une structure rknn_tensor_mem et renvoyer son pointeur. Cette fonction passe l'adresse physique, l'adresse virtuelle et la taille, ainsi que les informations relatives à la mémoire externe à la structure rknn_tensor_mem.

<!-- source EN p25 unit 283 -->

| API | rknn_create_mem_from_phys |
| --- | --- |
| Descriptif | Créer une structure rknn_tensor_mem et attribuer la mémoire par adresse physique. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | uint64_t phys_addr : L'adresse physique du tampon. |
| Paramètre | vide *virt_addr : L'adresse virtuelle du tampon, c'est l'adresse de départ de la mémoire correspondant à fd. |
| Paramètre | Taille uint32_t : La taille du tampon. |
| Retour | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |

<!-- source EN p25 unit 284 -->

Code de l'échantillon:

<!-- source EN p25 unit 285 -->

```c
//suppose we have got buffer information as input_phys, input_virt and size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem_from_phys(ctx, input_phys, input_virt, size);
```

<!-- source EN p25 unit 286 -->

### rknn_create_mem_from_fd {#rknn_create_mem_from_fd}

<!-- source EN p25 unit 287 -->

Lorsque l'utilisateur veut attribuer la mémoire au NPU, le rknn_create_mem_from_fd crée une structure rknn_tensor_mem et retourne son pointeur. Cette fonction remplie avec le descripteur de fichier, l'adresse logique et la taille, et les informations relatives à la mémoire externe seront assignées à la structure rknn_tensor_mem.

<!-- source EN p26 unit 288 -->

| API | rknn_create_mem_from_fd |
| --- | --- |
| Descriptif | Créer une structure rknn_tensor_mem et attribuer la mémoire par descripteur de fichier. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | int32_t fd : Le descripteur de fichier du tampon. |
| Paramètre | vide *virt_addr : L'adresse virtuelle du tampon, qui indique le début de fd. |
| Paramètre | Taille uint32_t : La taille du tampon. |
| Paramètre | Offset int32_t : L'offset correspondant au descripteur de fichier et à l'adresse virtuelle. |
| Retour | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |

<!-- tensor-memory-source-difference:start -->

**Différence de source :** Le PDF chinois, page 25, écrit ce paramètre comme `void virt_addr` et place `*` à la fin de sa description ; le PDF anglais, page 26, écrit `void *virt_addr`. Le tableau conserve le libellé de la source correspondante. Il s'agit d'une anomalie de type source, et non d'une déclaration API validée; vérifiez l'en-tête V2.5.0 SDK avant utilisation.

<!-- tensor-memory-source-difference:end -->

<!-- source EN p26 unit 289 -->

Code de l'échantillon:

<!-- source EN p26 unit 290 -->

```c
//suppose we have got buffer information as input_fd, input_virt and size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem_from_fd(ctx, input_fd, input_virt, size, 0);
```

<!-- source EN p26 unit 291 -->

### rknn_create_mem {#rknn_create_mem}

<!-- source EN p26 unit 292 -->

Lorsque l'utilisateur veut attribuer la mémoire qui peut être utilisée directement dans le NPU, la fonction rknn_create_mem peut attribuer la taille de mémoire spécifiée par l'utilisateur et retourner une structure rknn_tensor_mem.

<!-- source EN p26 unit 293 -->

| API | rknn_create_mem |
| --- | --- |
| Descriptif | Créez la structure rknn_tensor_mem en interne et attribuez la mémoire pendant l'exécution. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | Taille uint32_t : La taille du tampon. |
| Retour | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |

<!-- source EN p26 unit 294 -->

Code de l'échantillon:

<!-- source EN p26 unit 295 -->

```c
//suppose we have got buffer size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem(ctx, size);
```

<!-- source EN p26 unit 296 -->

rknn_create_mem2

<!-- source EN p26 unit 297 -->

Lorsque l'utilisateur veut attribuer la mémoire qui peut être utilisée directement dans le NPU, la fonction rknn_create_mem2 peut attribuer la taille et le type de mémoire spécifiés par l'utilisateur et retourner une structure rknn_tensor_mem.

<!-- source EN p26 unit 298 -->

| API | rknn_create_mem2 |
| --- | --- |
| Descriptif | Créez la structure rknn_tensor_mem en interne et attribuez la mémoire pendant l'exécution. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | Taille uint64_t : La taille du tampon. |
| Paramètre | uint64_t alloc_flags : Contrôle si la mémoire attribuée est cacheable. RKNN_FLAG_MEMORY_CACHEABLE : Créez une mémoire cacheable. RKNN_FLAG_MEMORY_NON_CACHEABLE : Créer une mémoire non-cacheable. RKNN_FLAG_MEMORY_FLAGS_DEFAULT:same avec RKNN_FLAG_MEMORY_CACHEABLE RKNN_FLAG_MEMORY_TRY_ALLOC_SRAM:Essayez d'attribuer la mémoire dans SRAM si possible; si SRAM n'est pas suffisant, assignez le reste de la mémoire dans DRAM. |
| Retour | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |

<!-- source EN p26 unit 299 -->

La principale différence entre rknn_create_mem2 et rknn_create_mem est que rknn_create_mem2 apporte un alloc_flags, qui peut spécifier si la mémoire attribuée est cacheable, alors que rknn_create_mem ne peut pas être spécifié, et la valeur par défaut cache.

<!-- source EN p26 unit 300 -->

Code de l'échantillon:

<!-- source EN p27 unit 301 -->

```c
//suppose we have got buffer size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem2(ctx, size, RKNN_FLAG_MEMORY_NON_CACHEABLE);
```

<!-- source EN p27 unit 302 -->

### rknn_destroy_mem {#rknn_destroy_mem}

<!-- source EN p27 unit 303 -->

La fonction rknn_destroy_mem détruit la structure rknn_tensor_mem. Cependant, la mémoire attribuée par l'utilisateur doit être libérée manuellement.

<!-- source EN p27 unit 304 -->

| API | rknn_destroy_mem |
| --- | --- |
| Descriptif | Détruire la structure rknn_tensor_mem. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p27 unit 305 -->

Code de l'échantillon:

<!-- source EN p27 unit 306 -->

```c
rknn_tensor_mem* input_mems [1];
int ret = rknn_destroy_mem(ctx, input_mems[0]);
```

<!-- source EN p27 unit 307 -->

### rknn_set_weight_mem {#rknn_set_weight_mem}

<!-- source EN p27 unit 308 -->

Si l'utilisateur a attribué la mémoire pour les poids réseau, après initialisation de la structure rknn_tensor_mem correspondante, le NPU peut utiliser la mémoire via la fonction rknn_set_weight_mem. Cette fonction doit être appelée avant d'appeler rknn_run.

<!-- source EN p27 unit 309 -->

| API | rknn_set_weight_mem |
| --- | --- |
| Descriptif | Configurez la structure rknn_tensor_mem contenant des informations de mémoire de poids. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | rknn_tensor_mem*: Le pointeur de structure d'information mémoire tensor. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p27 unit 310 -->

Code de l'échantillon:

<!-- source EN p27 unit 311 -->

```c
rknn_tensor_mem* weight_mems [1];
int ret = rknn_set_weight_mem(ctx, weight_mems[0]);
```

<!-- source EN p27 unit 312 -->

### rknn_set_internal_mem {#rknn_set_internal_mem}

<!-- source EN p27 unit 313 -->

Si l'utilisateur a attribué la mémoire pour le tenseur interne dans le réseau, après initialisation de la structure rknn_tensor_mem correspondante, le NPU peut utiliser la mémoire via la fonction rknn_set_internal_mem. Cette fonction doit être appelée avant d'appeler rknn_run.

<!-- source EN p27 unit 314 -->

| API | rknn_set_internal_mem |
| --- | --- |
| Descriptif | Configurez la structure rknn_tensor_mem contenant des informations internes de mémoire de tenseur dans le réseau. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | rknn_tensor_mem*: Le pointeur vers la structure d'information mémoire tensor. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p27 unit 315 -->

Code de l'échantillon:

<!-- source EN p27 unit 316 -->

```c
rknn_tensor_mem* internal_tensor_mems [1];
int ret = rknn_set_internal_mem(ctx, internal_tensor_mems[0]);
```

<!-- source EN p28 unit 317 -->

### rknn_set_io_mem {#rknn_set_io_mem}

<!-- source EN p28 unit 318 -->

Si l'utilisateur a attribué la mémoire pour le tenseur entrée/sortie dans le réseau, après initialisation de la structure rknn_tensor_mem correspondante, le NPU peut utiliser la mémoire via la fonction rknn_set_io_mem. Cette fonction doit être appelée avant d'appeler rknn_run. Cette interface appartient à l'API de copie zéro. La mémoire tensor entrée/sortie peut être attribuée par l'exécution (via rknn_create_mem) ou externe (via rknn_create_mem_from_fd/rknn_create_mem_from_phys). Comme pour rknn_init, rknn_set_io_mem doit être appelé une seule fois au début, après quoi rknn_run peut être appelé plusieurs fois.

<!-- source EN p28 unit 319 -->

| API | rknn_set_io_mem |
| --- | --- |
| Descriptif | Configurez la structure rknn_tensor_mem contenant des informations de mémoire tensor entrées/sorties dans le réseau. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | rknn_tensor_mem* : Le pointeur vers la structure d'information mémoire tensor . |
| Paramètre | rknn_tensor_attr *: L'attribut du tampon de tenseur d'entrée ou de sortie. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p28 unit 320 -->

Remarques d'utilisation :

<!-- source EN p28 unit 321 -->

1. La rknn_tensor_attr passée doit être obtenue par l'interface rknn_query. Pour l'API à copie zéro, les attributs entrée/sortie doivent être interrogés avec RKNN_QUERY_NATIVE_INPUT_ATTR/RKNN_QUERY_NATIVE_OUTPUT_ATTR (et non RKNN_QUERY_INPUT_ATTR/RKNN_QUERY_OUTPUT_ATTR) pour obtenir la mise en page et le type de matériel NPU qui sont les plus efficaces.

<!-- source EN p28 unit 322 -->

2. Lors de la création de la mémoire entrée/sortie, si la mise en page et le type interrogés n'ont pas besoin d'être modifiés, attribuer la taille de la mémoire directement par size_with_stride; si la mise en page et le type sont modifiés, attribuer par la taille modifiée (par exemple, lorsque le type de données de sortie est changé de int8 à lat32, la taille doit être changée à quatre fois la taille originale, c'est-à-dire. n_elems * taille de (flott)).

<!-- source EN p28 unit 323 -->

3. Les données d'entrée doivent être disposées selon la disposition demandée ou modifiée. Par exemple, lorsque la disposition d'entrée est NHWC, arrangez-la en tant que NHWC; lorsque pass_through=1, la largeur peut devoir être alignée par w_stride.

<!-- source EN p28 unit 324 -->

4. Après inférence, lisez les informations de mémoire de sortie de la structure rknn_tensor_mem; pour la mémoire attribuée de l'extérieur, le cache doit également être rincée via l'interface associée au type de mémoire attribué.

<!-- source EN p28 unit 325 -->

Code de l'échantillon:

<!-- source EN p29 unit 326 -->

```c
// Zero-copy API: query native attributes -> modify type/layout -> allocate memory -> set input/output memory
rknn_tensor_attr input_attrs[1], output_attrs[1];
rknn_tensor_mem* input_mems[1];
rknn_tensor_mem* output_mems[1];

memset(input_attrs, 0, sizeof(input_attrs));
input_attrs[0].index = 0;
rknn_query(ctx, RKNN_QUERY_NATIVE_INPUT_ATTR, &(input_attrs[0]), sizeof(rknn_tensor_attr));
// The default input type is int8 (normalize and quantize need to be computed outside);
// if uint8 is set, normalize and quantize will be fused into the NPU
input_attrs[0].type = RKNN_TENSOR_UINT8;
// The default fmt is NHWC, and the NPU only supports NHWC input in zero-copy mode
input_attrs[0].fmt = RKNN_TENSOR_NHWC;
input_mems[0] = rknn_create_mem(ctx, input_attrs[0].size_with_stride);
// Copy input data to input_mems[0]->virt_addr ...

memset(output_attrs, 0, sizeof(output_attrs));
output_attrs[0].index = 0;
rknn_query(ctx, RKNN_QUERY_NATIVE_OUTPUT_ATTR, &(output_attrs[0]), sizeof(rknn_tensor_attr));
// The default output type depends on the model; float32 is required here to compute top5
output_attrs[0].type = RKNN_TENSOR_FLOAT32;
output_mems[0] = rknn_create_mem(ctx, output_attrs[0].n_elems * sizeof(float));

// Set input/output memory
ret = rknn_set_io_mem(ctx, input_mems[0], &input_attrs[0]);
ret = rknn_set_io_mem(ctx, output_mems[0], &output_attrs[0]);

// Run inference
ret = rknn_run(ctx, NULL);
// Read the output result from output_mems[0]->virt_addr ...
```

<!-- source EN p29 unit 327 -->

### rknn_mem_sync {#rknn_mem_sync}

<!-- source EN p29 unit 328 -->

La mémoire créée par la fonction rknn_create_mem a le drapeau cache par défaut. Pour la mémoire créée avec le drapeau cache, quand elle est utilisée en même temps par le CPU et NPU, le comportement cache causera des problèmes de cohérence des données. Cette interface est utilisée pour synchroniser une mémoire créée avec le drapeau cache pour s'assurer que les données auxquelles le CPU et NPU accèdent dans cette mémoire sont cohérentes.

<!-- source EN p29 unit 329 -->

| API | rknn_mem_sync |
| --- | --- |
| Descriptif | Synchronisez les données de cache et de DDR du CPU. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | rknn_tensor_mem* mem: pointeur de structure d'information mémoire tensor. |
| Paramètre | Mode rknn_mem_sync_mode : Indique le mode pour rafraîchir les données de cache et DDR du processeur. RKNN_MEMORY_SYNC_TO_DEVICE : Indique que les données du cache du processeur sont synchronisées avec le DDR. Ce mode est habituellement utilisé pour écrire les données dans le cache de retour au DDR avant que le NPU accède à la même mémoire après que le CPU a écrit à la mémoire. RKNN_MEMORY_SYNC_FROM_DEVICE : Indique que les données DDR sont synchronisées avec le cache CPU. Il est habituellement utilisé après que le NPU écrit à la mémoire. Utilisez ce mode pour rendre les données cache invalides la prochaine fois que le CPU accède à la même mémoire, et le CPU relise les données du DDR. RKNN_MEMORY_SYNC_BIDIRECTIONAL : Indique que les données du cache du CPU sont synchronisées avec le DDR et que le CPU relise les données du DDR. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p29 unit 330 -->

Code de l'échantillon:

<!-- source EN p29 unit 331 -->

```c
ret =rknn_mem_sync(ctx, &outputs[0].mem,
RKNN_MEMORY_SYNC_FROM_DEVICE);
if (ret < 0) {
   fprintf(stderr, " rknn_mem_sync error! ret=%d\n", ret);
   return -1;
}
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
