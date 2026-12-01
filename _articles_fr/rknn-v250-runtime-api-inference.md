---
layout: article
title: RKNN Runtime C API V2.5.0 — Entrée, exécution, sortie et formes dynamiques
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-inference
slug: rknn-v250-runtime-api-inference
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Entrée, exécution, sortie et formes dynamiques Exclusivité complète des paramètres, exemples et contraintes de la plate-forme
excerpt: RKNN Runtime C API V2.5.0 — Entrée, exécution, sortie et formes dynamiques Exclusivité complète des paramètres, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-runtime-api-inference/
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

<!-- source EN p23 unit 245 -->

### 5.3. Exécution par inférence {#53-inference-execution}

<!-- source EN p23 unit 246 -->

Définir l'entrée, exécuter l'inférence, obtenir la sortie et le réglage dynamique de la forme.

<!-- source EN p23 unit 247 -->

### rknn_inputs_set {#rknn_inputs_set}

<!-- source EN p23 unit 248 -->

Les données d'entrée du modèle peuvent être définies par la fonction rknn_inputs_set. Cette fonction peut prendre en charge plusieurs entrées, chacune d'elles étant un objet de structure rknn_input. L'utilisateur doit définir ce champ d'objet avant de passer dans la fonction rknn_inputs_set (Note : non disponible sur RV1106/RV1103/RV1103B/RV1106B/RK2118).

<!-- source EN p23 unit 249 -->

| API | rknn_inputs_set |
| --- | --- |
| Descriptif | Définir les données d'entrée du modèle. |
| Paramètre | Contexte rknn_context : L'objet de rknn_contex. |
| Paramètre | uint32_t n_inputs: Nombre d'entrées. |
| Paramètre | Entrées rknn_input[]: Array de rknn_input. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p23 unit 250 -->

Code de l'échantillon:

<!-- source EN p23 unit 251 -->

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

<!-- source EN p23 unit 252 -->

### rknn_run {#rknn_run}

<!-- source EN p23 unit 253 -->

La fonction rknn_run effectuera une inférence de modèle. Les données d'entrée doivent être configurées par la fonction rknn_inputs_set ou l'interface à copie zéro avant que rknn_run ne soit appelée.

<!-- source EN p23 unit 254 -->

| API | rknn_run |
| --- | --- |
| Descriptif | Effectuez une inférence de modèle. |
| Paramètre | Contexte rknn_context : L'objet de rknn_contex. |
| Paramètre | rknn_run_extend* extension: Réservé pour extension. Il n'est pas utilisé actuellement et accepté NULL seulement. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p23 unit 255 -->

Code de l'échantillon:

<!-- source EN p23 unit 256 -->

```c
ret = rknn_run(ctx, NULL);
```

<!-- source EN p23 unit 257 -->

### rknn_outputs_get {#rknn_outputs_get}

<!-- source EN p23 unit 258 -->

La fonction rknn_outputs_get peut obtenir les données de sortie du modèle. Cette fonction peut obtenir plusieurs données de sortie, dont chacune est un objet de structure rknn_output qui doit être créé et initialisé à son tour avant que la fonction ne soit appelée (Note : RV1106/RV1103/RV1106B/RV1103B/RK2118 non pris en charge) .

<!-- source EN p24 unit 260 -->

Il existe deux façons de stocker les tampons pour les données de sortie :

<!-- source EN p24 unit 261 -->

1. L'utilisateur se répartit et libère les tampons. Dans ce cas, le rknn_output.is_prealloc doit être réglé sur 1, et le rknn_output.buf pointe vers le tampon alloué aux utilisateurs.

<!-- source EN p24 unit 262 -->

2. L'autre est alloué par rknn. Pour l'instant, le rknn_output .is_prealloc doit être réglé à 0. Après l'exécution de la fonction, rknn_output.buf sera créé et stockera les données de sortie.

<!-- source EN p24 unit 263 -->

| API | rknn_outputs_get |
| --- | --- |
| Descriptif | Obtenez des données de sortie d'inférence de modèle. |
| Paramètre | Contexte rknn_context : L'objet de rknn_context. |
| Paramètre | uint32_t n_outputs: Nombre de sortie. |
| Paramètre | Sorties rknn_output[]: Array de rknn_output. |
| Paramètre | rknn_run_extend* extension: Réservé pour l'extension, actuellement non utilisé. Accepter NULL seulement. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p24 unit 264 -->

Code de l'échantillon:

<!-- source EN p24 unit 265 -->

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

<!-- source EN p24 unit 266 -->

### rknn_outputs_release {#rknn_outputs_release}

<!-- source EN p24 unit 267 -->

La fonction rknn_outputs_release va libérer les ressources pertinentes de l'objet rknn_output.

<!-- source EN p24 unit 268 -->

| API | rknn_outputs_release |
| --- | --- |
| Descriptif | Relâchez l'objet rknn_output. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | uint32_t n_outputs: Nombre de sortie. |
| Paramètre | Sorties rknn_output[]: Le tableau de rknn_output à publier. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p24 unit 269 -->

Code de l'échantillon:

<!-- source EN p24 unit 270 -->

```c
ret = rknn_outputs_release(ctx, io_num.n_output, outputs);
```

<!-- source EN p24 unit 271 -->

### rknn_set_input_shape (déprécié) {#rknn_set_input_shape-deprecated}

<!-- source EN p24 unit 272 -->

Cette interface a été dépréciée. Veuillez utiliser l'interface rknn_set_input_shapes pour lier les formes d'entrée. La version actuelle n'est pas disponible. Si vous souhaitez continuer à utiliser cette interface, veuillez utiliser la version 1.5.0 SDK et consulter le document de guide d'utilisation de la version 1.5.0.

<!-- source EN p24 unit 273 -->

### rknn_set_input_shapes {#rknn_set_input_shapes}

<!-- source EN p24 unit 274 -->

Pour les modèles RKNN à forme dynamique, la forme d'entrée utilisée doit être spécifiée avant inférence. L'interface passe dans le nombre d'entrées et le tableau rknn_tensor_attr, qui contient chaque forme d'entrée et les informations de mise en page correspondantes. L'index, le nom, la forme (dims) et les informations de mise en page de mémoire (fmt) de chaque objet de structure rknn_tensor_attr doivent être remplis. Il n'est pas nécessaire de définir d'autres membres de la structure rknn_tensor_attr. Avant d'utiliser cette interface, vous pouvez utiliser la fonction rknn_query pour interroger le nombre de formes d'entrée et la liste des formes dynamiques supportées par le modèle RKNN, et la forme des données d'entrée est requise pour être dans la liste des formes d'entrée supportées par le modèle. Lorsque vous lancez pour la première fois ou changez de forme d'entrée à chaque fois, vous devez appeler cette interface pour définir une nouvelle forme, sinon, vous n'avez pas besoin d'appeler cette interface à plusieurs reprises.

<!-- source EN p25 unit 276 -->

| API | rknn_set_input_shapes |
| --- | --- |
| Descriptif | Réglez la forme d'entrée utilisée actuellement par le modèle. |
| Paramètre | Contexte rknn_context : objet rknn_context. |
| Paramètre | uint32_t n_inputs: Le nombre de tenseurs d'entrée |
| Paramètre | rknn_tensor_attr *: Le pointeur de tableau d'attributs de tensor pour passer toutes les informations de forme d'entrée. L'utilisateur doit définir l'index, le nom, les dims, fmt et les membres n_dims de chaque structure d'attribut d'entrée, et les autres membres n'ont pas besoin d'être définis. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p25 unit 277 -->

Code de l'échantillon:

<!-- source EN p25 unit 278 -->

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

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
