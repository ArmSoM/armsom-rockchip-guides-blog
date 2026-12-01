---
layout: article
title: RKNN Runtime C API V2.5.0 — APIs de multiplication de matrice et formes dynamiques
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-matmul
slug: rknn-v250-runtime-api-matmul
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Multiplication de matrice API et formes dynamiques Exclusivité complète, exemples et contraintes de la plate-forme
excerpt: RKNN Runtime C API V2.5.0 — Multiplication de matrice API et formes dynamiques Exclusivité complète, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-runtime-api-matmul/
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

<!-- source EN p30 unit 332 -->

### 5.5. Multiplication de matrice {#55-matrix-multiplication}

<!-- source EN p30 unit 333 -->

Création de contexte de multiplication de matrice, réglage de mémoire, paramètres de quantification et exécution.

<!-- source EN p30 unit 334 -->

### rknn_matmul_create {#rknn_matmul_create}

<!-- source EN p30 unit 335 -->

La fonction de cette fonction est de compléter l'initialisation du contexte de multiplication matricielle en se basant sur la spécification de multiplication matricielle entrante et d'autres informations, et de retourner la forme, la taille, le type de données et d'autres informations de la tenseur d'entrée et de sortie. Ici, le pointeur rknn_matmul_ctx et rknn_context sont la même structure de données.

<!-- source EN p30 unit 336 -->

| API | rknn_matmul_create |
| --- | --- |
| Descriptif | Initialise le contexte de multiplication de matrices. |
| Paramètres | rknn_matmul_ctx* ctx: pointeur de contexte de multiplication de matrice. |
| Paramètres | rknn_matmul_info* info: Pointeur vers la structure d'information de spécification de multiplication de matrice. |
| Paramètres | rknn_matmul_io_attr* io_attr : Pointeur de la structure d'attribut de tenseur d'entrée et de sortie de multiplication de matrice. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p30 unit 337 -->

Code de l'échantillon:

<!-- source EN p30 unit 338 -->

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

<!-- source EN p30 unit 339 -->

### rknn_matmul_set_io_mem {#rknn_matmul_set_io_mem}

<!-- source EN p30 unit 340 -->

Cette fonction est utilisée pour définir la mémoire d'entrée/sortie pour l'opération de multiplication matricielle. Avant d'appeler cette fonction, utilisez d'abord le pointeur de structure rknn_tensor_mem créé par l'interface rknn_create_mem, puis passez-la dans la fonction avec le pointeur de structure rknn_matmul_tensor_attr de la matrice A, B ou C renvoyée par la fonction rknn_matmul_create, et définissez la mémoire d'entrée et de sortie à la multiplication matricielle en contexte. Avant d'appeler cette fonction, les données de la matrice A et de la matrice B doivent être préparées selon l'arrangement de mémoire configuré dans rknn_matmul_info.

<!-- source EN p30 unit 341 -->

| API | rknn_matmul_set_io_mem |
| --- | --- |
| Descriptif | Définit la mémoire entrée/sortie pour la multiplication de matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
| Paramètres | rknn_tensor_mem* mem: Pointeur vers la structure d'information mémoire tensor. |
| Paramètres | rknn_matmul_tensor_attr* attr: Pointeur vers la structure d'attribut de tensor de la multiplication de matrice et de sortie. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p30 unit 342 -->

Code de l'échantillon:

<!-- source EN p31 unit 343 -->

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

<!-- source EN p31 unit 344 -->

### rknn_matmul_set_core_mask {#rknn_matmul_set_core_mask}

<!-- source EN p31 unit 345 -->

Cette fonction est utilisée pour définir les cœurs NPU disponibles pour la multiplication matricielle (seulement RK3588 et RK3576 plate-forme est supportée). Avant d'appeler cette fonction, vous devez initialiser le contexte de multiplication matricielle à travers la fonction rknn_matmul_create. La valeur de masque qui peut être définie par cette fonction spécifie les cœurs qui doivent être utilisés pour améliorer les performances et l'efficacité des opérations de multiplication matricielle.

<!-- source EN p31 unit 346 -->

| API | rknn_matmul_set_core_mask |
| --- | --- |
| Descriptif | Définit le masque de noyau NPU pour les opérations de multiplication de matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
| Paramètres | rknn_core_mask core_mask : La valeur du masque de base NPU de l'opération de multiplication de matrice, qui est utilisée pour spécifier les carottes NPU disponibles. Chaque morceau du masque représente un noyau. Si le bit correspondant est 1, cela signifie que le noyau est disponible; sinon, cela signifie que le noyau n'est pas disponible (voir les paramètres de l'API rknn_set_core_mask pour une description détaillée du masque). |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p31 unit 347 -->

Code de l'échantillon:

<!-- source EN p31 unit 348 -->

```c
rknn_matmul_set_core_mask(ctx, RKNN_NPU_CORE_AUTO);
```

<!-- source EN p31 unit 349 -->

### rknn_matmul_set_quant_params {#rknn_matmul_set_quant_params}

<!-- source EN p31 unit 350 -->

rknn_matmul_set_quant_params est utilisé pour définir les paramètres de quantification de chaque matrice, et prend en charge deux méthodes de paramétrage des paramètres de quantification : Quantification par canal et Quantisation par réseau. Lors de la quantification par canal, la longueur des tableaux d'échelle et zp dans rknn_quant_params est égale à N. Lorsque vous utilisez la quantification par couche, les tableaux d'échelle et zp de rknn_quant_params ont une longueur 1. Appelez cette interface avant rknn_matmul_run pour définir les paramètres de quantification de toutes les matrices. Si cette interface n'est pas appelée, la méthode de quantification par défaut est la quantisation par layer, scale=1.0, zero_point=0.

<!-- source EN p31 unit 351 -->

| API | rknn_matmul_set_quant_params |
| --- | --- |
| Descriptif | Définir les paramètres de quantification de la matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
| Paramètres | Params rknn_quant_params* : information du paramètre de quantification de la matrice. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p31 unit 352 -->

Code de l'échantillon:

<!-- source EN p32 unit 353 -->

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

<!-- source EN p32 unit 354 -->

### rknn_matmul_get_quant_params {#rknn_matmul_get_quant_params}

<!-- source EN p32 unit 355 -->

rknn_matmul_get_quant_params est utilisé lorsque le type rknn_matmul_type est égal à RKNN_INT8_MM_INT8_TO_INT32 et que le mode de quantification par canal est utilisé pour obtenir les valeurs d'échelle de tous les canaux de la matrice B après normalisation de l'échelle. La valeur d'échelle obtenue est multipliée par la valeur d'échelle originale de A pour obtenir la valeur d'échelle de C. Il peut être utilisé pour calculer approximativement l'échelle de C lorsque la matrice C n'a pas d'échelle réelle.

<!-- source EN p32 unit 356 -->

| API | rknn_matmul_get_quant_params |
| --- | --- |
| Descriptif | Obtenez les paramètres de quantification de la matrice B. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
| Paramètres | rknn_quant_params* params: information du paramètre de quantification de la matrice B. |
| Paramètres | float* échelle: pointeur d'échelle de la matrice B. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p32 unit 357 -->

Code de l'échantillon:

<!-- source EN p32 unit 358 -->

```c
float b_scale;
rknn_matmul_get_quant_params(ctx, &params_b, &b_scale);
```

<!-- source EN p32 unit 359 -->

### rknn_matmul_create_dyn_shape (déprécié) {#rknn_matmul_create_dyn_shape-deprecated}

<!-- source EN p32 unit 360 -->

Cette interface a été dépréciée et l'interface rknn_matmul_create_dynamic_shape a été utilisée à la place.

<!-- source EN p32 unit 361 -->

### rknn_matmul_create_dynamic_shape {#rknn_matmul_create_dynamic_shape}

<!-- source EN p32 unit 362 -->

rknn_matmul_create_dynamic_shape est utilisé pour créer un contexte de multiplication dynamique de la matrice de forme. Cette interface doit passer dans la structure rknn_matmul_info, le nombre de formes et le tableau de forme correspondant. Le tableau de forme enregistrera plusieurs valeurs M, K et N. Après une initialisation réussie, vous obtiendrez le tableau de rknn_matmul_io_attr, qui contient la forme, la taille et le type de données de toutes les matrices d'entrée et de sortie. Actuellement, il ne prend en charge que la configuration de plusieurs différentes M, K et N.

<!-- source EN p32 unit 363 -->

| API | rknn_matmul_create_dynamic_shape |
| --- | --- |
| Descriptif | Initialiser le contexte pour la multiplication dynamique de la matrice de forme. |
| Paramètres | rknn_matmul_ctx *ctx: pointeur de contexte de multiplication de matrice. |
| Paramètres | rknn_matmul_info* info: pointeur de structure d'information de la spécification de multiplication de matrice. Parmi eux, M, K et N n'ont pas besoin d'être fixés. |
| Paramètres | int shape_num: Le nombre de formes supportées par le contexte de la matrice. |
| Paramètres | rknn_matmul_shape dynamic_shapes[]: tableau de forme pris en charge par le contexte de la matrice. |
| Paramètres | rknn_matmul_io_attr io_attrs[]: tableau de structure d'attribut tenseur d'entrée et de sortie de multiplication de matrice. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p32 unit 364 -->

Code de l'échantillon:

<!-- source EN p33 unit 365 -->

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

<!-- source EN p33 unit 366 -->

### rknn_matmul_set_dynamic_shape {#rknn_matmul_set_dynamic_shape}

<!-- source EN p33 unit 367 -->

rknn_matmul_set_dynamic_shape est utilisé pour spécifier une certaine forme utilisée dans la multiplication de matrice. Après avoir créé le contexte de multiplication de matrice de la forme dynamique, sélectionnez l'une des structures rknn_matmul_shape comme paramètre d'entrée, et appelez cette interface pour définir la forme utilisée pour l'opération.

<!-- source EN p33 unit 368 -->

| API | rknn_matmul_set_dynamic_shape |
| --- | --- |
| Descriptif | Définir la forme de multiplication de matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
| Paramètres | Forme rknn_matmul_shape* : Spécifie la forme utilisée pour la multiplication de matrices. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p33 unit 369 -->

Code de l'échantillon:

<!-- source EN p33 unit 370 -->

```c
ret = rknn_matmul_set_dynamic_shape(ctx, &shapes[0]);
if (ret != 0) {
  fprintf(stderr, "rknn_matmul_set_dynamic_shapes fail!\n");
  return -1;
}
```

<!-- source EN p33 unit 371 -->

rknn_B_normal_layout_to_native_layout

<!-- source EN p33 unit 372 -->

rknn_B_normal_layout_to_native_layout est utilisé pour convertir les données disposées sous la forme originale de la matrice B (KxN) en données disposées dans un arrangement de données haute performance.

<!-- source EN p33 unit 373 -->

| API | rknn_B_normal_layout_to_native_layout |
| --- | --- |
| Descriptif | Convertir l'arrangement des données de la matrice B de la forme originale en une forme haute performance. |
| Paramètres | vide* B_input: pointeur de données Matrix B de forme originale. |
| Paramètres | vide* B_output: Pointeur de données de la matrice de forme B à haute performance. |
| Paramètres | int K: Le nombre de lignes de la matrice B. |
| Paramètres | int N: Le nombre de colonnes de la matrice B. |
| Paramètres | int subN: égale à B.dims[2] dans la structure rknn_matmul_io_attr. |
| Paramètres | int subK: égale à B.dims[3] dans la structure rknn_matmul_io_attr. |
| Paramètres | rknn_matmul_info* info: Le pointeur de structure d'information pour la multiplication de matrices. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p33 unit 374 -->

Code de l'échantillon:

<!-- source EN p34 unit 375 -->

```c
int32_t subN = io_attr.B.dims[2];
int32_t subK = io_attr.B.dims[3];
rknn_B_normal_layout_to_native_layout(B_Matrix, B->virt_addr, K, N, subN, subK, &info);
```

<!-- source EN p34 unit 376 -->

### rknn_matmul_run {#rknn_matmul_run}

<!-- source EN p34 unit 377 -->

Cette fonction est utilisée pour exécuter une opération de multiplication de matrice et enregistrer le résultat dans la matrice de sortie C. Avant d'appeler cette fonction, les matrices d'entrée A et B doivent d'abord préparer les données, et les mettre dans le tampon d'entrée via la fonction rknn_matmul_set_io_mem. La matrice de sortie C doit être réglée dans le tampon de sortie via la fonction rknn_matmul_set_io_mem, et l'attribut tenseur de la matrice de sortie est obtenu par la fonction rknn_matmul_create.

<!-- source EN p34 unit 378 -->

| API | rknn_matmul_run |
| --- | --- |
| Descriptif | Effectuez une opération de multiplication de matrice. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p34 unit 379 -->

Code de l'échantillon:

<!-- source EN p34 unit 380 -->

```c
int ret = rknn_matmul_run(ctx);
```

<!-- source EN p34 unit 381 -->

### rknn_matmul_destroy {#rknn_matmul_destroy}

<!-- source EN p34 unit 382 -->

Cette fonction est utilisée pour détruire le contexte d'opération de multiplication de matrice et libérer les ressources connexes. Après avoir utilisé le pointeur de multiplication de matrice créé par la fonction rknn_matmul_create, vous devez appeler cette fonction pour la détruire.

<!-- source EN p34 unit 383 -->

| API | rknn_matmul_destroy |
| --- | --- |
| Descriptif | Détruis la matrice multiplie le contexte d'opération. |
| Paramètres | rknn_matmul_ctx ctx: contexte de multiplication de matrice. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p34 unit 384 -->

Code de l'échantillon:

<!-- source EN p34 unit 385 -->

```c
int ret = rknn_matmul_destroy(ctx);
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
