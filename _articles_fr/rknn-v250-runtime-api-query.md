---
layout: article
title: RKNN Runtime C API V2.5.0 — requêtes de modèles, de tenseurs et de formes dynamiques
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-query
slug: rknn-v250-runtime-api-query
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — requêtes de modèles, de tenseurs et de formes dynamiques
excerpt: RKNN Runtime C API V2.5.0 — requêtes de modèles, de tenseurs et de formes dynamiques
permalink: /fr/articles/rknn-v250-runtime-api-query/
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

<!-- source EN p17 unit 151 -->

### 5.2. Demande {#52-query}

<!-- source EN p17 unit 152 -->

Demander des attributs de modèle, version SDK, utilisation de la mémoire et autres informations.

<!-- source EN p17 unit 153 -->

### rknn_query {#rknn_query}

<!-- source EN p17 unit 154 -->

La fonction rknn_query peut interroger les informations des modèles et SDK, y compris les informations d'entrée et de sortie du modèle, le temps de fonctionnement couche par couche, le temps total d'inférence du modèle, la version SDK, les informations d'utilisation de la mémoire, les chaînes définies par l'utilisateur et d'autres informations.

<!-- source EN p17 unit 155 -->

| API | rknn_query |
| --- | --- |
| Descriptif | Interrogez les informations sur le modèle et le SDK. |
| Paramètres | Contexte rknn_context : L'objet de rknn_contex. |
| Paramètres | rknn_query_cmd : La commande de requête. |
| Paramètres | l'information de vide* : l'objet de structure qui stocke le résultat de la requête. |
| Paramètres | Taille uint32_t : La taille de l'objet info structure. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p17 unit 156 -->

Actuellement, le SDK prend en charge les commandes de requête suivantes :

<!-- source EN p17 unit 157 -->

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

<!-- source EN p18 unit 158 -->

<!-- source EN p18 unit 159 -->

| Commande de requête | Structure des résultats de retour | Fonction |
| --- | --- | --- |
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

<!-- source EN p18 unit 171 -->

Ensuite, nous expliquerons chaque commande de requête en détail.

<!-- source EN p18 unit 172 -->

#### 1. Interroger la version SDK {#1-query-the-sdk-version}

<!-- source EN p18 unit 173 -->

La commande RKNN_QUERY_SDK_VERSION peut être utilisée pour interroger les informations de version du SDK RKNN. Vous devez créer l'objet de structure rknn_sdk_version en premier.

<!-- source EN p18 unit 174 -->

Code de l'échantillon:

<!-- source EN p18 unit 175 -->

```c
rknn_sdk_version version;
ret = rknn_query(ctx, RKNN_QUERY_SDK_VERSION, &version,
             sizeof(rknn_sdk_version));
printf("sdk api version: %s\n", version.api_version);
printf("driver version: %s\n", version.drv_version);
```

<!-- source EN p18 unit 176 -->

#### 2. Interroger le nombre d'entrées et de sorties Tensor {#2-query-the-number-of-input-and-output-tensor}

<!-- source EN p19 unit 177 -->

La commande RKNN_QUERY_IN_OUT_NUM peut être utilisée pour interroger le nombre d'entrées et de sorties du modèle Tensor. Vous devez créer l'objet de structure rknn_input_output_num en premier.

<!-- source EN p19 unit 178 -->

Code de l'échantillon:

<!-- source EN p19 unit 179 -->

```c
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));
printf("model input num: %d, output num: %d\n", io_num.n_input, io_num.n_output);
```

<!-- source EN p19 unit 180 -->

#### 3. Interroger l'attribut Tensor (pour l'interface générale de l'API) {#3-query-input-tensor-attribute-for-general-api-interface}

<!-- source EN p19 unit 181 -->

La commande RKNN_QUERY_INPUT_ATTR peut être utilisée pour interroger l'attribut de la saisie du modèle Tensor. Vous devez créer l'objet de structure rknn_tensor_attr d'abord (Note : le tensor interrogé par RV1106/RV1103/RV1106B/RV1103B/RK2118 est le tensor initialement entré comme natif).

<!-- source EN p19 unit 182 -->

Code de l'échantillon:

<!-- source EN p19 unit 183 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
   input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p19 unit 184 -->

#### 4. attribut Tensor (pour l'interface générale de l'API) {#4-query-output-tensor-attribute-for-general-api-interface}

<!-- source EN p19 unit 185 -->

La commande RKNN_QUERY_OUTPUT_ATTR peut être utilisée pour interroger l'attribut de la sortie du modèle Tensor. Vous devez créer l'objet de structure rknn_tensor_attr en premier.

<!-- source EN p19 unit 186 -->

Code de l'échantillon:

<!-- source EN p19 unit 187 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
   output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_OUTPUT_ATTR, &(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p19 unit 188 -->

#### 5. Temps de référence de la méthode de requête couche par couche {#5-query-layer-by-layer-inference-time-of-model}

<!-- source EN p19 unit 189 -->

Après l'appel de l'interface rknn_run, la commande RKNN_QUERY_PERF_DETAIL peut être utilisée pour interroger le temps d'inférence couche par couche en microsecondes. Le principe de l'utilisation de cette commande est que le paramètre drapeau de l'interface rknn_init doit inclure le drapeau RKNN_FLAG_COLLECT_PERF_MASK.

<!-- source EN p19 unit 190 -->

Code de l'échantillon:

<!-- source EN p19 unit 191 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, RKNN_FLAG_COLLECT_PERF_MASK, NULL);
...
ret = rknn_run(ctx,NULL);
...
rknn_perf_detail perf_detail;
ret = rknn_query(ctx, RKNN_QUERY_PERF_DETAIL, &perf_detail, sizeof(perf_detail));
```

<!-- source EN p19 unit 192 -->

#### 6. Temps total d'inférence de la demande du modèle {#6-query-total-inference-time-of-model}

<!-- source EN p19 unit 193 -->

Après l'appel de l'interface rknn_run, la commande RKNN_QUERY_PERF_RUN peut être utilisée pour interroger l'heure d'inférence du modèle (sans inclure la configuration entrée/sortie) en microsecondes.

<!-- source EN p19 unit 194 -->

Code de l'échantillon:

<!-- source EN p20 unit 195 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
...
ret = rknn_run(ctx,NULL);
...
rknn_perf_run perf_run;
ret = rknn_query(ctx, RKNN_QUERY_PERF_RUN, &perf_run, sizeof(perf_run));
```

<!-- source EN p20 unit 196 -->

#### 7. Interroger l'attribution de la mémoire du modèle {#7-query-the-memory-allocation-of-the-model}

<!-- source EN p20 unit 197 -->

Après l'appel de l'interface rknn_init, lorsque l'utilisateur doit lui-même attribuer la mémoire pour le réseau, la commande RKNN_QUERY_MEM_SIZE peut être utilisée pour interroger les poids du modèle et la mémoire interne (hors entrée et sortie) dans le réseau. L'exigence d'utiliser cette commande est que le paramètre drapeau de l'interface rknn_init doit activer le drapeau RKNN_FLAG_MEM_ALLOC_OUTSIDE.

<!-- source EN p20 unit 198 -->

Code de l'échantillon:

<!-- source EN p20 unit 199 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, RKNN_FLAG_MEM_ALLOC_OUTSIDE , NULL);
rknn_mem_size mem_size;
ret = rknn_query(ctx, RKNN_QUERY_MEM_SIZE, &mem_size, sizeof(mem_size));
```

<!-- source EN p20 unit 200 -->

#### 8. Demander la chaîne définie par l'utilisateur dans le modèle {#8-query-user-defined-string-in-the-model}

<!-- source EN p20 unit 201 -->

Après l'appel de l'interface rknn_init, si l'utilisateur a ajouté des chaînes personnalisées lors de la génération du modèle RKNN, la commande RKNN_QUERY_CUSTOM_STRING peut être utilisée pour récupérer des chaînes définies par l'utilisateur. Par exemple, lors de la conversion du modèle RKNN, l'utilisateur remplit les caractères personnalisés de « RGB » pour identifier que l'entrée du modèle RKNN est une image à trois canaux au format RGB au lieu d'une image à trois canaux au format BGR. Au moment de l'exécution, les données sont converties en une image RGB basée sur les informations "RGB" posées.

<!-- source EN p20 unit 202 -->

Code de l'échantillon:

<!-- source EN p20 unit 203 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
rknn_custom_string custom_string;
ret = rknn_query(ctx, RKNN_QUERY_CUSTOM_STRING, &custom_string, sizeof(custom_string));
```

<!-- source EN p20 unit 204 -->

#### 9. attribut de tenseur d'entrée natif de requête (pour l'interface API à copie zéro) {#9-query-native-input-tensor-attribute-for-zero-copy-api-interface}

<!-- source EN p20 unit 205 -->

La commande RKNN_QUERY_NATIVE_INPUT_ATTR(même à RKNN_QUERY_NATIVE_NC1HWC2_INPUT_ATTR) peut être utilisée pour interroger l'attribut natif de la saisie du modèle Tensor. L'utilisateur doit créer l'objet de structure rknn_tensor_attr d'abord.

<!-- source EN p20 unit 206 -->

Code de l'échantillon:

<!-- source EN p20 unit 207 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
   input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_NATIVE_INPUT_ATTR, &(input_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source EN p20 unit 208 -->

#### 9. attribut de tenseur de sortie natif de requête (pour l'interface API à copie zéro) {#9-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source EN p20 unit 209 -->

La commande RKNN_QUERY_NATIVE_OUTPUT_ATTR(la même que RKNN_QUERY_NATIVE_NC1HWC2_OUTPUT_ATTR) peut être utilisée pour interroger l'attribut natif de la sortie du modèle Tensor. L'utilisateur doit d'abord créer l'objet de structure rknn_tensor_attr.

<!-- source EN p20 unit 210 -->

Code de l'échantillon:

<!-- source EN p21 unit 211 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
   output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_NATIVE_OUTPUT_ATTR,
&(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p21 unit 212 -->

#### 10. attribut de tenseur d'entrée natif de requête (pour l'interface API à copie zéro) {#10-query-native-input-tensor-attribute-for-zero-copy-api-interface}

<!-- source EN p21 unit 213 -->

La commande RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR peut être utilisée pour interroger l'attribut NHWC du modèle d'entrée Tensor. L'utilisateur doit créer l'objet de structure rknn_tensor_attr en premier.

<!-- source EN p21 unit 214 -->

Code de l'échantillon:

<!-- source EN p21 unit 215 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
   input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR,
&(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p21 unit 216 -->

#### 11. attribut de tenseur de sortie natif de requête (pour l'interface API à copie zéro) {#11-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source EN p21 unit 217 -->

La commande RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR peut être utilisée pour interroger l'attribut NHWC de la sortie du modèle Tensor. L'utilisateur doit d'abord créer l'objet de structure rknn_tensor_attr.

<!-- source EN p21 unit 218 -->

Code de l'échantillon:

<!-- source EN p21 unit 219 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
   output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR,
&(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p21 unit 220 -->

#### 12. Le Conseil de sécurité Interroger les informations de mémoire du tampon modèle(Note: RV1106/RV1103/RV1106B/RV1103B/RK2118 prend en charge cette interface) {#12-query-the-memory-information-of-model-buffernote-rv1106rv1103rv1106brv1103brk2118-supports-this-interface}

<!-- source EN p21 unit 222 -->

Après l'appel de l'interface rknn_init, la commande RKNN_QUERY_DEVICE_MEM_INFO peut interroger les attributs du tampon modèle créé à l'intérieur de l'exécution, y compris l'adresse physique et fd.

<!-- source EN p21 unit 223 -->

```c
rknn_tensor_mem mem_info;
memset(&mem_info, 0, sizeof(mem_info));
ret = rknn_query(ctx, RKNN_QUERY_DEVICE_MEM_INFO, &mem_info, sizeof(mem_info));
```

<!-- source EN p21 unit 224 -->

#### 13. Interroger les informations dynamiques sur la forme d'entrée prises en charge par le modèle RKNN (Note : {#13-query-the-dynamic-input-shape-information-supported-by-the-rknn-model-note}

<!-- source EN p21 unit 225 -->

RV1106/RV1103/RV1106B/RV1103B/RK2118 ne supporte pas cette interface)

<!-- source EN p21 unit 226 -->

Après l'appel de l'interface rknn_init, passez dans la commande RKNN_QUERY_INPUT_DYNAMIC_RANGE pour interroger les informations de forme d'entrée prises en charge par le modèle, y compris le nombre de formes d'entrée, la liste des formes d'entrée, la mise en page et le nom des formes d'entrée, et d'autres informations. L'objet de structure rknn_input_range doit être créé en premier.

<!-- source EN p21 unit 227 -->

Le code de l'échantillon est le suivant:

<!-- source EN p22 unit 228 -->

```c
rknn_input_range dyn_range[io_num.n_input];
memset(dyn_range, 0, io_num.n_input * sizeof(rknn_input_range));
for (uint32_t i = 0; i < io_num.n_input; i++) {
   dyn_range[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_INPUT_DYNAMIC_RANGE, &dyn_range[i],
sizeof(rknn_input_range));
}
```

<!-- source EN p22 unit 229 -->

#### 14. Interroger la forme dynamique d'entrée actuellement utilisée par le modèle RKNN {#14-query-the-input-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source EN p22 unit 230 -->

Après l'appel de l'interface rknn_set_input_shapes, passez dans la commande RKNN_QUERY_CURRENT_INPUT_ATTR pour interroger les informations d'attributs d'entrée actuellement utilisées par le modèle. La structure rknn_tensor_attr doit être créée en premier (Note : RV1106/RV1103/RV1103B/RV1106B/RK2118 ne supporte pas cette commande).

<!-- source EN p22 unit 231 -->

Le code de l'échantillon est le suivant:

<!-- source EN p22 unit 232 -->

```c
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++) {
   cur_input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source EN p22 unit 233 -->

#### 15. Interroger la forme dynamique de sortie actuellement utilisée par le modèle RKNN {#15-query-the-output-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source EN p22 unit 234 -->

Après l'appel de l'interface rknn_set_input_shapes, passez dans la commande RKNN_QUERY_CURRENT_OUTPUT_ATTR pour interroger les informations d'attribut de sortie actuellement utilisées par le modèle. La structure rknn_tensor_attr doit être créée en premier (Note : RV1106/RV1103/RV1103B/RV1106B/RK2118 ne supporte pas cette commande).

<!-- source EN p22 unit 235 -->

Le code de l'échantillon est le suivant:

<!-- source EN p22 unit 236 -->

```c
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++) {
   cur_output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source EN p22 unit 237 -->

#### 16. Interroger la forme dynamique d'entrée native actuellement utilisée par le modèle RKNN {#16-query-the-native-input-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source EN p22 unit 238 -->

Après l'appel de l'interface rknn_set_input_shapes, passez dans la commande RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR pour interroger les informations d'attributs natifs utilisées par le modèle. La structure rknn_tensor_attr doit être créée en premier (Note : RV1106/RV1103/RV1103B/RV1106B/RK2118 ne supporte pas cette commande).

<!-- source EN p22 unit 239 -->

Le code de l'échantillon est le suivant:

<!-- source EN p22 unit 240 -->

```c
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++) {
   cur_input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR,
&(cur_input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p22 unit 241 -->

#### 17. Interroger la forme dynamique de sortie native actuellement utilisée par le modèle RKNN {#17-query-the-native-output-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source EN p22 unit 242 -->

Après l'appel de l'interface rknn_set_input_shapes, passez dans la commande RKNN_QUERY_CURRENT_OUTPUT_ATTR pour interroger les informations d'attribut natives de sortie actuellement utilisées par le modèle. La structure rknn_tensor_attr doit être créée en premier (Note : RV1106/RV1103/RV1103B/RV1106B/RK2118 ne supporte pas cette commande).

<!-- source EN p22 unit 243 -->

Le code de l'échantillon est le suivant:

<!-- source EN p23 unit 244 -->

```c
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++) {
   cur_output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
