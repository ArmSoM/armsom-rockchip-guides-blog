---
title: RKNN2 SDK V2.5.0 · Modèles en forme dynamique et déploiement
description: RKNN2 SDK V2.5.0 · Modèles en forme dynamique et déploiement · Série complète de guides de développement
excerpt: Modèles de forme dynamique et déploiement
translation_key: rknn-v250-sdk-guide-dynamic-shape
slug: rknn-v250-sdk-guide-dynamic-shape
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- V2.5.0
- NPU
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence plate-forme : cet article suit le guide de développement de Rockchip RKNN2 SDK V2.5.0, incluant seulement les combinaisons SoCs, Linux/Android Runtime et Toolkit indiquées par la source. Les fonctionnalités s'appliquent dans les conditions de puce, SDK, pilote et noyau dans chaque section, pas automatiquement à chaque carte ArmSoM. Vérifiez les versions BSP, NPU, Runtime et modèle avant le déploiement. Aucune validation matérielle ArmSoM n'a été effectuée; les journaux, les figures de performance et les exemples appartiennent à la source.

Sources et correction: le chinois suit le chinois V2.5.0 (182 pages); l'anglais, le russe et l'allemand suivent le français V2.5.0 (208 pages). Les informations techniques propres à une source sont conservées; le contenu de la version antérieure n'est pas présenté comme un fait nouveau. Les chiffres chinois proviennent du PDF chinois; les chiffres EN/RU/DE proviennent du PDF anglais, y compris les diagrammes de flux vectoriels extraits séparément. Les numéros de section et d'équation originaux demeurent. Certaines références croisées de sources utilisent encore des numéros de chapitres anciens; les exemples de capacité en forme dynamique contiennent -1224+140=264, TP_NORM les états de support conflit, et des noms tels que init()/rknn.val_perf() diffèrent des descriptions ultérieures de l'API. Ces problèmes de source sont conservés et doivent être vérifiés par rapport aux en-têtes/références API réels de V2.5.0 SDK avant l'exécution. Le code et les paramètres restent; les emballages PDF et les continuations de table sont réparés.

[Rockchip RKNN2 SDK V2.5.0](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

**RKNN2 SDK V2.5.0 · 13/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

[5. Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)

[6. Évaluation de l’inférence, de la précision, des performances et de la mémoire](/fr/articles/rknn-v250-sdk-guide-evaluation/)

[7. Cycle de vie du runtime, dispositions des données et mémoire](/fr/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. Interfaces zéro copie et contraintes d’entrée-sortie](/fr/articles/rknn-v250-sdk-guide-zero-copy/)

[9. Déploiement avec l’API C et génération de code](/fr/articles/rknn-v250-sdk-guide-c-deployment/)

[10. Déploiement Python avec Toolkit Lite2](/fr/articles/rknn-v250-sdk-guide-lite-deployment/)

[11. API Matmul et dispositions des matrices](/fr/articles/rknn-v250-sdk-guide-matmul/)

[12. Configuration multicœur du NPU et performances](/fr/articles/rknn-v250-sdk-guide-multicore/)

**Modèles et déploiement en forme de dynamique**

[14. Inférence multibatch](/fr/articles/rknn-v250-sdk-guide-multi-batch/)

[15. SRAM du NPU RK3588/RK3576](/fr/articles/rknn-v250-sdk-guide-sram/)

[16. Cohérence du cache et inférence creuse](/fr/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. Opérateurs personnalisés : Python et API C](/fr/articles/rknn-v250-sdk-guide-custom-operators/)

[18. Déploiement des modèles chiffrés](/fr/articles/rknn-v250-sdk-guide-encryption/)

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 4.1.3 Forme dynamique {#413-dynamic-shape}

#### 4.1.3.1 SHAPE DYNAMIQUE INTRODUCTION {#4131-dynamic-shape-introduction}

La forme dynamique signifie que la forme des données d'entrée du modèle peut changer au moment de l'exécution. Il peut aider à gérer des situations où la taille des données d'entrée n'est pas fixe et augmenter la flexibilité du modèle. Dans le cas du modèle RKNN qui n'a pris en charge que la forme statique avant, si l'utilisateur doit utiliser plusieurs formes d'entrée, l'approche traditionnelle est de générer plusieurs modèles RKNN et initialiser plusieurs contextes pour effectuer l'inférence séparément lors du déploiement du modèle. Cependant, après l'introduction de la forme dynamique, ne peut conserver qu'une copie du modèle RKNN de forme dynamique qui est similaire en taille au modèle RKNN de forme statique, et utiliser un contexte pour inférence, permettant ainsi d'enregistrer l'occupation Flash et DDR. La forme dynamique joue un rôle important dans le traitement d'images et le raisonnement des modèles de séquence. Les scénarios d'application typiques comprennent :

Modèles avec des longueurs de séquence changeantes, communs aux modèles NLP, tels que BERT, GPT

Modèles qui varient en dimensions spatiales, tels que la segmentation et le transfert de style

Le modèle avec lot, la dimension du lot change

Modèle de détection d'objets avec numéro de sortie variable

#### 4.1.3.2 Prescriptions relatives à la VERSION ET AU PLATFORME RKNN {#4132-rknn-sdk-version-and-platform-requirements}

RKNN-Toolkit2 version&gt;=1.5.0

RKNPU Library Runtime (librknnrt.so) version &gt;=1.5.0

Le NPU des plateformes RK3562/RK3566/RK3568/RK3576/RK3588/RK3588S/RV1126B prend en charge cette fonction

#### 4.1.3.3 MODÈLE DE GÉNÉRATION DU MODÈLE DE RKNN DU SHAPE DYNAMIQUE {#4133-generate-rknn-model-of-dynamic-shape}

Cette section présente les étapes pour générer un modèle RKNN à forme dynamique en utilisant l'interface Python de RKNN-Toolkit2:

1. Confirmer que le modèle supporte la forme dynamique

Si le fichier modèle lui-même n'est pas de forme dynamique, RKNN-Toolkit2 prend en charge son extension dans un modèle RKNN avec forme dynamique. Premièrement, l'utilisateur doit confirmer que le modèle lui-même ne contient pas d'opérateurs ou de structures de sous-graphes qui limitent la forme dynamique. Par exemple, la forme d'une constante ne peut pas être modifiée, et l'outil RKNN-Toolkit2 signalera une erreur pendant le processus de conversion. Si l'expansion de la forme dynamique n'est pas prise en charge, l'utilisateur doit modifier la structure du modèle en fonction du message d'erreur et reformer le modèle pour le supporter. Il est recommandé d'utiliser un modèle à l'origine de forme dynamique.

1. Définir les formes d'entrée à utiliser

En raison des caractéristiques matérielles du NPU, un modèle RKNN de forme dynamique ne supporte pas les changements arbitraires de formes d'entrée, et les utilisateurs sont tenus de définir un nombre limité de formes d'entrée. Pour les modèles à entrées multiples, le nombre de formes pour chaque entrée doit être le même. Par exemple, lorsque vous utilisez RKNN-Toolkit2 pour convertir un modèle Caffe, l'exemple de code Python est le suivant :

```text
# Python
dynamic_input = [
    [[1,3,224,224]], # set the first shape for all inputs
    [[1,3,192,192]], # set the second shape for all inputs
    [[1,3,160,160]], # set the third shape for all inputs
]

# Pre-process config
rknn.config(mean_values=[103.94, 116.78, 123.68], std_values=[58.82, 58.82, 58.82],
quant_img_RGB2BGR=True, dynamic_input=dynamic_shapes)
```

La configuration d'interface ci-dessus générera un modèle RKNN de forme dynamique qui supporte trois formes : [1,3 224,224], [1,3 192,192] et [1,3 160,160].

La forme en dynamic_input est conforme à la disposition du cadre original du modèle. Par exemple, pour classer les images RGB de la même taille 224x224, l'entrée du modèle TensorFlow/TFLite est [1,224,224,3], tandis que l'entrée du modèle ONNX est [1,3224,224].

1. Quantification

Après avoir défini les formes d'entrée, si une quantification est nécessaire, l'ensemble de données d'étalonnage de la quantification doit être défini. L'outil lira la résolution maximale définie par l'utilisateur pour la quantification (le groupe de formes avec la plus grande somme de toutes les tailles d'entrée). Par exemple, un modèle a deux entrées, une entrée a des formes [1,224] et [1,112], et l'autre entrée a des formes [1,40] et [1,80]. La somme de toutes les tailles d'entrée pour le premier groupe de formes est 1224+140=264, et la somme de toutes les tailles d'entrée pour le deuxième groupe de formes est 1112+180=192. La somme de toutes les tailles d'entrée pour le premier groupe de formes est plus grande, de sorte que les deux entrées sont quantifiées avec les formes [1,224] et [1,40] respectivement.

Si le jeu de données d'étalonnage de quantification est au format d'image jpg/png, l'utilisateur peut utiliser des images de différentes résolutions pour la quantisation, car l'outil redimensionnera les images à la résolution maximale en utilisant la méthode de redimensionnement de opencv avant la quantisation.

Si l'ensemble de données d'étalonnage de quantification est en format npy, l'utilisateur doit utiliser la forme de l'entrée de résolution maximale. Après la quantification, toutes les formes du modèle utilisent le même ensemble de paramètres de quantification pour l'inférence à l'exécution.

De plus, la forme d'entrée de résolution maximale sera également imprimée lors de l'appel à rknn.config, comme suit:

```text
W config: The 'dynamic_input' function has been enabled, the MaxShape is dynamic_input[0] = [[1,224],[1,40]]!
The following functions are subject to the MaxShape:
1. The quantified dataset needs to be configured according to MaxShape
2. The eval_perf or eval_memory return the results of MaxShape
```

4. Évaluation de l'inférence ou analyse de la précision

Lors de l'analyse d'inférence ou de précision avec un modèle RKNN de forme dynamique, l'utilisateur doit fournir des entrées avec un des groupes de formes définis à l'étape 2. L'utilisation de l'interface est compatible avec le scénario de modèle RKNN de forme statique, et ne sera pas décrite en détail ici.

Pour un exemple complet de création d'un modèle RKNN de forme dynamique, veuillez vous référer à (https://github.com/airockchip/rknn-toolkit2/tree/master/rknn-toolkit2/examples/functions/dynamic_shape))

#### 4.1.3.4 C DÉPLOIEMENT DE L'API {#4134-c-api-deployment}

Après avoir obtenu le modèle RKNN de forme dynamique, utilisez l'API RKNPU2 C pour le déployer. Selon le formulaire d'interface, il est divisé en processus généraux de déploiement API et API à copie zéro.

##### 4.1.3.4.1 API générale {#41341-general-api}

Le processus de déploiement d'un modèle RKNN de forme dynamique à l'aide de l'API générale est illustré dans la figure ci-dessous:

![Figure 4-5 Processus d'appel général de l'API de l'interface d'entrée de forme dynamique](/assets/images/rknn-v250/sdk-guide/en/p110-figure-01.webp)

Figure 4-5 Processus d'appel général de l'API de l'interface d'entrée de forme dynamique

Après avoir chargé un modèle RKNN de forme dynamique, la forme d'entrée peut être modifiée dynamiquement au moment de l'exécution. Tout d'abord, la liste des formes d'entrée supportées par le modèle RKNN peut être consultée via rknn_query() . Les informations de la liste de formes prises en charge par chaque entrée sont retournées sous la forme de la structure rknn_input_range, qui contient le nom, les informations de mise en page des données, le nombre de formes et les formes spécifiques de chaque entrée. Ensuite, en appelant l'interface rknn_set_input_shapes() et en passant dans le pointeur du tableau rknn_tensor_attr contenant les informations de forme de chaque entrée, la forme utilisée pour l'inférence courante peut être définie. Après avoir défini la forme d'entrée, rknn_query() peut être appelé à nouveau pour interroger les formes d'entrée et de sortie après que le réglage courant ait été réussi.

Enfin, compléter l'inférence selon le processus général de l'API. Chaque fois que la forme d'entrée est commutée, une nouvelle forme doit être re-déterminée, les données de la nouvelle taille de forme préparées et l'interface rknn_inputs_set() appelée à nouveau. S'il n'est pas nécessaire de changer la forme d'entrée avant l'inférence, il n'est pas nécessaire d'appeler l'interface rknn_set_input_shapes() à plusieurs reprises.

**1. Initialisation**

Appelez l'interface rknn_init() pour initialiser le modèle RKNN de forme dynamique.

Pour les modèles RKNN de forme dynamique, il existe les restrictions suivantes lors de l'initialisation du contexte:

La fonction de partage du poids n'est pas prise en charge (initialisation avec le drapeau RKNN_FLAG_SHARE_WEIGHT_MEM).

La fonction de réutilisation du contexte n'est pas prise en charge (voir l'interface rknn_dup_context pour plus de détails).

**2. Interroger les combinaisons de formes d'entrée supportées par le modèle RKNN**

Après une initialisation réussie, la liste des formes d'entrée supportées par le modèle RKNN peut être consultée via rknn_query() . Les informations de la liste de formes prises en charge par chaque entrée sont retournées sous la forme de la structure rknn_input_range, qui contient le nom, l'information de mise en page, le nombre de formes prises en charge et les formes spécifiques de chaque entrée. L'exemple de code C est le suivant :

```text
// Query the input shapes supported by the model
rknn_input_range dyn_range[io_num.n_input];
memset(dyn_range, 0, io_num.n_input * sizeof(rknn_input_range));
for (uint32_t i = 0; i < io_num.n_input; i++)
{
    dyn_range[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_INPUT_DYNAMIC_RANGE, &dyn_range[i], sizeof(rknn_input_range));
    if (ret != RKNN_SUCC)
    {
        fprintf(stderr, "rknn_query error! ret=%d\n", ret);
        return -1;
    }
    dump_input_dynamic_range(&dyn_range[i]);
}
```

Note: Pour les modèles multi-entrées, les formes de toutes les entrées correspondent à une seule et même dans l'ordre. Par exemple, pour un modèle RKNN à deux entrées et à plusieurs formes, la première forme de la première entrée combinée à la première forme de la deuxième entrée est valide, et il n'y a pas de combinaisons de formes entre les deux. Par exemple, un modèle a deux entrées A et B, où les formes de A sont [1,224] et [1,112], et les formes de B sont [1,40] et [1,80]. Dans ce cas, seuls les deux groupes de formes d'entrée suivants sont pris en charge:

Une forme = [1,224], une forme B = [1,40]

Une forme = [1,112], une forme B = [1,80]

**3. Définir la forme de l'entrée**

Lorsque les données d'entrée sont définies pour la première fois ou que la forme des données d'entrée change, l'interface rknn_set_input_shapes() doit être appelée pour modifier dynamiquement la forme d'entrée. Après avoir chargé un modèle RKNN de forme dynamique, la forme d'entrée peut être modifiée dynamiquement au moment de l'exécution. En appelant l'interface rknn_set_input_shapes() et en passant dans le tableau rknn_tensor_attr de toutes les entrées, les trois membres dims , n_dims et fmt dans chaque rknn_tensor_attr représentent la forme utilisée pour l'inférence courante. L'exemple de code C est le suivant :

```text
/**
 dynamic inputs shape range:
 index=0, name=data, shape_number=2, range=[[1, 224, 224, 3],[1, 112, 224, 3]], fmt = NHWC
**/
input_attrs[0].dims[0] = 1;
input_attrs[0].dims[1] = 224;
input_attrs[0].dims[2] = 224;
input_attrs[0].dims[3] = 3;
input_attrs[0].fmt=RKNN_TENSOR_NHWC;
ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
if (ret < 0) {
  fprintf(stderr, "rknn_set_input_shapes error! ret=%d\n", ret);
  return -1;
}
```

Parmi eux, io_num.n_input est le nombre d'entrées, et input_attrs est le tableau de structure rknn_tensor_attr des entrées du modèle.

Remarque : La forme définie ici doit être incluse dans la liste de formes demandée à l'étape 2.

Après avoir défini la forme d'entrée, rknn_query peut être appelé à nouveau pour interroger les formes d'entrée et de sortie après que le réglage actuel ait été réussi. L'exemple de code C est le suivant :

```text
// Get the input and output shapes of the current inference
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++)
{
    cur_input_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]), sizeof(rknn_tensor_attr));
    if (ret < 0)
    {
        printf("rknn_init error! ret=%d\n", ret);
        return -1;
    }
    dump_tensor_attr(&cur_input_attrs[i]);
}
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++)
{
    cur_output_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]), sizeof(rknn_tensor_attr));
    if (ret != RKNN_SUCC)
    {
        printf("rknn_query fail! ret=%d\n", ret);
        return -1;
    }
    dump_tensor_attr(&cur_output_attrs[i]);
}
```

Remarques :

L'interface rknn_set_input_shape nécessite que fmt utilise NHWC lorsque la forme du tenseur d'entrée est 4 dimensions et UNDEFINED lorsqu'il n'est pas 4 dimensions.

Avant que rknn_set_input_shapes ne soit appelé, les informations de forme posées à l'aide de commandes avec le préfixe RKNN_QUERY_CURRENT sont invalides.

**4. Inférence**

Après avoir défini la forme d'entrée actuelle, supposons que les informations de forme de l'entrée Tensor sont stockées dans le tableau cur_input_attrs. En prenant l'interface générale de l'API comme exemple, l'exemple de code C est le suivant:

```text
// Set input information
rknn_input inputs[io_num.n_input];
memset(inputs, 0, io_num.n_input * sizeof(rknn_input));
for (int i = 0; i < io_num.n_input; i++)
{
    int height = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[1] : cur_input_attrs[i].dims[2];
    int width = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[2] : cur_input_attrs[i].dims[3];
    cv::resize(imgs[i], imgs[i], cv::Size(width, height));
    inputs[i].index = i;
    inputs[i].pass_through = 0;
    inputs[i].type = RKNN_TENSOR_UINT8;
    inputs[i].fmt = RKNN_TENSOR_NHWC;
    inputs[i].buf = imgs[i].data;
    inputs[i].size = imgs[i].total() * imgs[i].channels();
}

// Convert the input data into the correct format and put it into the input buffer
ret = rknn_inputs_set(ctx, io_num.n_input, inputs);
if (ret < 0)
{
    printf("rknn_input_set fail! ret=%d\n", ret);
    return -1;
}

// Run inference
printf("Begin perf ...\n");
double total_time = 0;
for (int i = 0; i < loop_count; ++i)
{
    int64_t start_us = getCurrentTimeUs();
    ret = rknn_run(ctx, NULL);
    int64_t elapse_us = getCurrentTimeUs() - start_us;
    if (ret < 0)
    {
        printf("rknn run error %d\n", ret);
        return -1;
    }
    total_time += elapse_us / 1000.f;
    printf("%4d: Elapse Time = %.2fms, FPS = %.2f\n", i, elapse_us / 1000.f, 1000.f
* 1000.f / elapse_us);
}
printf("Avg FPS = %.3f\n", loop_count * 1000.f / total_time);

// Get output results
rknn_output outputs[io_num.n_output];
memset(outputs, 0, io_num.n_output * sizeof(rknn_output));
for (uint32_t i = 0; i < io_num.n_output; ++i)
{
    outputs[i].want_float = 1;
    outputs[i].index = i;
    outputs[i].is_prealloc = 0;
}

ret = rknn_outputs_get(ctx, io_num.n_output, outputs, NULL);
if (ret < 0)
{
    printf("rknn_outputs_get fail! ret=%d\n", ret);
    return ret;
}

// Release the output buffer
ret = rknn_outputs_release(ctx, io_num.n_output, outputs);
```

##### 4.1.3.4.2 API à copie zéro {#41342-zero-copy-api}

Pour l'API à copie zéro, après une initialisation réussie, la liste des formes d'entrée supportées par le modèle RKNN peut être interrogée par rknn_query() et la mémoire d'entrée et de sortie est attribuée en appelant l'interface rknn_create_mem(). Ensuite, en appelant l'interface rknn_set_input_shapes() et en passant dans le pointeur du tableau rknn_tensor_attr contenant les informations de forme de chaque entrée, la forme utilisée pour l'inférence courante peut être définie. Après avoir défini la forme d'entrée, rknn_query() peut être appelé à nouveau pour interroger les formes d'entrée et de sortie après le réglage réussi. Enfin, appelez l'interface rknn_set_io_mem() pour définir la mémoire d'entrée et de sortie requise. Chaque fois que la forme d'entrée est commutée, une nouvelle forme doit être re-déterminée, les données de la nouvelle taille de forme préparées et l'interface rknn_set_io_mem() appelée à nouveau. S'il n'est pas nécessaire de changer la forme d'entrée avant l'inférence, il n'est pas nécessaire d'appeler l'interface rknn_set_input_shapes() à plusieurs reprises. Le processus d'utilisation typique est illustré dans la figure ci-dessous:

![Chiffre technique de la source](/assets/images/rknn-v250/sdk-guide/en/p116-vector-1172.webp)

Figure 4-6 Processus d'appel d'API à copie zéro de l'interface d'entrée de forme dynamique

Initialisation, requête des combinaisons de formes d'entrée supportées par le modèle RKNN, et réglage de la forme d'entrée sont les mêmes que l'API générale ci-dessus, et ne seront pas décrits en détail ici.

La différence est que les interfaces utilisées après avoir défini la forme d'entrée sont différentes. L'exemple de code C de l'inférence zéro est le suivant:

```text
// Create the largest input tensor memory
rknn_tensor_mem *input_mems[io_num.n_input];
for (int i = 0; i < io_num.n_input; i++) {
    // default input type is int8 (normalize and quantize need compute in outside)
    // if set uint8, will fuse normalize and quantize to npu
    input_attrs[i].type = RKNN_TENSOR_UINT8;
    // default fmt is NHWC, npu only support NHWC in zero copy mode
    input_attrs[i].fmt = RKNN_TENSOR_NHWC;
    input_mems[i] = rknn_create_mem(ctx, input_attrs[i].size_with_stride);
...
// Create the largest output tensor memory
rknn_tensor_mem *output_mems[io_num.n_output];
for (uint32_t i = 0; i < io_num.n_output; ++i) {
    // default output type is depend on model, this require float32 to compute top5
    // allocate float32 output tensor
    int output_size = output_attrs[i].size * sizeof(float);
    output_mems[i] = rknn_create_mem(ctx, output_size);
...
// Load the input and set the model input shape, which is called once each time the input shape is switched
for (int s = 0; s < shape_num; ++s) {
    for (int i = 0; i < io_num.n_input; i++) {
        for (int j = 0; j < input_attrs[i].n_dims; ++j) {
           input_attrs[i].dims[j] = shape_range[i].dyn_range[s][j];
    .....
    ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
    if (ret < 0) {
        fprintf(stderr, "rknn_set_input_shape error! ret=%d\n", ret);
        return -1;
    ....
    // Get the input and output shapes of the current inference
    printf("current input tensors:\n");
    rknn_tensor_attr cur_input_attrs[io_num.n_input];
    memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
    for (uint32_t i = 0; i < io_num.n_input; i++) {
        cur_input_attrs[i].index = i;
        // query info
        ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]), sizeof(rknn_tensor_attr));
        if (ret < 0) {
           printf("rknn_init error! ret=%d\n", ret);
           return -1;
        dump_tensor_attr(&cur_input_attrs[i]);
        ...
        printf("current output tensors:\n");
    rknn_tensor_attr cur_output_attrs[io_num.n_output];
    memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
    for (uint32_t i = 0; i < io_num.n_output; i++) {
        cur_output_attrs[i].index = i;
        // query info
        ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &
(cur_output_attrs[i]), sizeof(rknn_tensor_attr));
        if (ret != RKNN_SUCC) {
           printf("rknn_query fail! ret=%d\n", ret);
           return -1;
        ...
        dump_tensor_attr(&cur_output_attrs[i]);
    // Specify the number of NPU cores, only 3588/3576 is supported
    rknn_set_core_mask(ctx, (rknn_core_mask)core_mask);
    // Set input information
    rknn_input inputs[io_num.n_input];
    memset(inputs, 0, io_num.n_input * sizeof(rknn_input));
    std::vector<cv::Mat> resize_imgs;
    resize_imgs.resize(io_num.n_input);
    for (int i = 0; i < io_num.n_input; i++) {
        int height = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[1] : cur_input_attrs[i].dims[2];
        int width = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[2] : cur_input_attrs[i].dims[3];
        int stride = cur_input_attrs[i].w_stride;
        cv::resize(imgs[i], resize_imgs[i], cv::Size(width, height));
        int input_size = resize_imgs[i].total() * resize_imgs[i].channels();
        // Copy external data to the zero-copy input buffer
        if (width == stride)
           memcpy(input_mems[i]->virt_addr, resize_imgs[i].data, input_size);
        else {
           int height = cur_input_attrs[i].dims[1];
           int channel = cur_input_attrs[i].dims[3];
           // copy from src to dst with stride
           uint8_t *src_ptr = resize_imgs[i].data;
           uint8_t *dst_ptr = (uint8_t *)input_mems[i]->virt_addr;
           // width-channel elements
           int src_wc_elems = width * channel;
           int dst_wc_elems = stride * channel;
           for (int b = 0; b < cur_input_attrs[i].dims[0]; b++) {
               for (int h = 0; h < height; ++h) {
                   memcpy(dst_ptr, src_ptr, src_wc_elems);
                   src_ptr += src_wc_elems;
                   dst_ptr += dst_wc_elems;
           ....
    // Update the input zero-copy buffer memory
    for (int i = 0; i < io_num.n_input; i++) {
        cur_input_attrs[i].type = RKNN_TENSOR_UINT8;
        ret = rknn_set_io_mem(ctx, input_mems[i], &cur_input_attrs[i]);
        if (ret < 0) {
           printf("rknn_set_io_mem fail! ret=%d\n", ret);
           return -1;
     ....
    // Update the output zero-copy buffer memory
    for (uint32_t i = 0; i < io_num.n_output; ++i) {
        // default output type is depend on model, this require float32 to compute top5
        cur_output_attrs[i].type = RKNN_TENSOR_FLOAT32;
        cur_output_attrs[i].fmt = RKNN_TENSOR_NCHW;
        // set output memory and attribute
        ret = rknn_set_io_mem(ctx, output_mems[i], &cur_output_attrs[i]);
        if (ret < 0) {
           printf("rknn_set_io_mem fail! ret=%d\n", ret);
           return -1;
      ....
    // Inference
    printf("Begin perf ...\n");
    double total_time = 0;
    for (int i = 0; i < loop_count; ++i) {
        int64_t start_us = getCurrentTimeUs();
        ret = rknn_run(ctx, NULL);
        int64_t elapse_us = getCurrentTimeUs() - start_us;
        if (ret < 0) {
           printf("rknn run error %d\n", ret);
           return -1;
        ...
        total_time += elapse_us / 1000.f;
        printf("%4d: Elapse Time = %.2fms, FPS = %.2f\n", i, elapse_us / 1000.f, 1000.f * 1000.f / elapse_us);
    printf("Avg FPS = %.3f\n", loop_count * 1000.f / total_time);
```

Remarques :

1. Pour l'interface rknn_set_io_mem() dans le boîtier de forme dynamique, la description de la forme et de la taille du tampon d'entrée:

2. Après l'initialisation et avant d'appeler l'interface rknn_set_input_shapes(), les formes des entrées et sorties Les tensions que demande l'interface rknn_query() en utilisant RKNN_QUERY_INPUT_ATTR et RKNN_QUERY_OUTPUT_ATTR sont généralement les plus importantes. Les utilisateurs peuvent utiliser les tailles obtenues à partir de ces deux commandes pour attribuer la mémoire d'entrée et de sortie. Pour les modèles multi-entrées, les formes de certaines entrées peuvent ne pas être les plus grandes; dans ce cas, vous devez rechercher la plus grande spécification parmi les formes supportées et allouer la plus grande mémoire d'entrée et de sortie.

3. Si l'entrée n'est pas en 4 dimensions, utilisez fmt=UNDEFINED et passez dans le tampon de la forme d'entrée du modèle original, dont la taille est calculée à partir de la forme et du type d'entrée.

4. Si l'entrée est 4 dimensions, en utilisant fmt=NHWC ou NC1HWC2 est supportée, en passant dans le tampon de la forme NHWC ou NC1HWC2 et la taille correspondante (obtenez la forme et la taille en interrogeant les champs correspondants via rknn_query ).

5. Dans l'interface rknn_query(), lorsque les drapeaux sont RKNN_QUERY_CURRENT_INPUT_ATTR et RKNN_QUERY_CURRENT_OUTPUT_ATTR , la forme de l'entrée/sortie du modèle original est obtenue, dont le format est NHWC ou UNDEFINED ; lorsque les drapeaux sont RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR et RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR , la forme de l'entrée/sortie du modèle lorsque le NPU lit des données avec une performance optimale est obtenue, dont le format est NHWC ou NC1HWC2 .

6. Lorsque le format de configuration du tampon utilisé dans l'interface rknn_set_io_mem() est NHWC , la forme et fmt dans rknn_tensor_attr doivent être définis en fonction des informations demandées par RKNN_QUERY_CURRENT_INPUT_ATTR ; si le format de configuration du tampon utilisé est NC1HWC2 , ils doivent être définis en fonction des informations demandées par RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR .

Pour la démo complète de l'API C de forme dynamique, veuillez vous référer à (https://github.com/airockchip/rknn-toolkit2/tree/master/rknpu2/examples/rknn_dynamic_shape_input_demo)

{% endraw %}
