---
title: RKNN2 SDK V2.5.0 · Analyse, partage et réutilisation de la mémoire
description: RKNN2 SDK V2.5.0 · Analyse, partage et réutilisation de la mémoire · Série complète de guides de développement
excerpt: Analyse, partage et réutilisation de la mémoire
translation_key: rknn-v250-sdk-guide-memory
slug: rknn-v250-sdk-guide-memory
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

**RKNN2 SDK V2.5.0 · 21/22**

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

[13. Modèles à formes dynamiques et déploiement](/fr/articles/rknn-v250-sdk-guide-dynamic-shape/)

[14. Inférence multibatch](/fr/articles/rknn-v250-sdk-guide-multi-batch/)

[15. SRAM du NPU RK3588/RK3576](/fr/articles/rknn-v250-sdk-guide-sram/)

[16. Cohérence du cache et inférence creuse](/fr/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. Opérateurs personnalisés : Python et API C](/fr/articles/rknn-v250-sdk-guide-custom-operators/)

[18. Déploiement des modèles chiffrés](/fr/articles/rknn-v250-sdk-guide-encryption/)

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

** Analyse, partage et réutilisation des données**

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 5.3 Analyse et optimisation de la mémoire {#53-memory-analysis-and-optimization}

### 5.3.1 Introduction aux méthodes de composition et d'analyse de la mémoire {#531-introduction-to-memory-composition-and-analysis-methods}

#### 5.3.1.1 COMPOSITION MÉMOIRE DANS LE CADRE DU RONTIME MODÈLE RKNN {#5311-memory-composition-during-rknn-model-runtime}

La mémoire d'exécution du modèle RKNN se compose principalement de quatre parties : poids et tenseurs internes, configurations de registre, tenseurs d'entrée et tenseurs de sortie. La mémoire d'exécution est généralement créée pendant rknn_init.

#### 5.3.1.2 MÉTHODE D'ANALYSE DE MÉMOIRE {#5312-model-memory-analysis-method}

Après l'appel de l'interface rknn_init(), lorsque l'utilisateur doit visualiser la mémoire attribuée par le modèle ou attribuer des poids au modèle à l'extérieur, appelez l'interface rknn_query et passez dans RKNN_QUERY_MEM_SIZE pour interroger les poids et la mémoire interne du modèle (hors entrée et sortie) , l'occupation de toutes les mémoires DMA et SRAM utilisées pour l'inférence du modèle (0 si SRAM n'est pas activé ou n'a pas cette fonction).

Le code d'échantillonnage est le suivant:

```text
 rknn_context ctx = 0;

 // Load RKNN Model
 int ret = rknn_init(&ctx, model_path, 0, NULL, NULL);
 if (ret < 0) {
    printf("rknn_init fail! ret=%d\n", ret);
    return -1;
 }

 // Get weight and internal mem size
 rknn_mem_size mem_size;
 ret = rknn_query(ctx, RKNN_QUERY_MEM_SIZE, &mem_size, sizeof(mem_size));
 if (ret != RKNN_SUCC) {
    printf("rknn_query fail! ret=%d\n", ret);
    return -1;
 }
 printf("total weight size: %d, total internal size: %d\n", mem_size.total_weight_size, mem_size.total_internal_size);
```

### 5.3.2 Comment utiliser la mémoire attribuée de l'extérieur {#532-how-to-use-externally-allocated-memory}

#### 5.3.2.1 ALLOCATION EXTERNE ET MÉMOIRE DE L'INCUT ET DE LA RÉPARTITION {#5321-externally-allocate-input-and-output-memory}

Selon ce qui est mentionné dans la section C API Zero-Copy Process, si l'utilisateur utilise l'API de copie zéro, il peut attribuer la mémoire externe pour les tenseurs d'entrée et de sortie, puis la configurer pour utilisation par le NPU. Pour le processus spécifique, veuillez consulter le diagramme de flux dans C API Zero-Copy Process. Notez que pour utiliser la méthode d'allocation de mémoire externe, vous ne pouvez utiliser que l'API à copie zéro. Cette méthode est principalement applicable aux scénarios où les utilisateurs doivent attribuer manuellement la mémoire pour le NPU à utiliser, au lieu de laisser le NPU allouer la mémoire elle-même via l'interface rknn_create_mem().

La mémoire externe peut être enregistrée avec des adresses physiques et des fds, et est principalement créée par les deux interfaces suivantes:

rknn_create_mem_from_phys(): Créez la structure rknn_tensor_mem à travers une adresse physique

rknn_create_mem_from_fd(): Créez la structure rknn_tensor_mem par l'intermédiaire d'un fd

Voici un exemple de création de mémoire avec mpi mmz. Cet exemple utilise l'interface rknn_create_mem_from_phys() pour importer l'adresse physique de la mémoire externe et créer une structure tensor rknn contenant les informations de la mémoire physique. Le code d'échantillonnage est le suivant:

```text
// Create input tensor memory
rknn_tensor_mem* input_mems[1];
// default input type is int8 (normalize and quantize need compute in outside)
// if set uint8, will fuse normalize and quantize to npu
input_attrs[0].type = input_type;
// default fmt is NHWC, npu only support NHWC in zero copy mode
input_attrs[0].fmt = input_layout;

input_mems[0] = rknn_create_mem_from_phys(ctx, input_phys, input_virt, input_attrs[0].size_with_stride);

...

// Create output tensor memory
rknn_tensor_mem* output_mems[io_num.n_output];
for (uint32_t i = 0; i < io_num.n_output; ++i) {
    output_mems[i] = rknn_create_mem_from_phys(ctx, output_physs[i], output_virts[i], output_attrs[i].size);
}

// Set input tensor memory
ret = rknn_set_io_mem(ctx, input_mems[0], &input_attrs[0]);
if (ret < 0) {
    printf("rknn_set_io_mem fail! ret=%d\n", ret);
    return -1;
}

// Set output tensor memory
for (uint32_t i = 0; i < io_num.n_output; ++i) {
    // set output memory and attribute
    ret = rknn_set_io_mem(ctx, output_mems[i], &output_attrs[i]);
    if (ret < 0) {
        printf("rknn_set_io_mem fail! ret=%d\n", ret);
        return -1;
    }
}
```

En plus de référencer l'adresse physique de la mémoire externe, la mémoire externe peut également être utilisée en référenceant une fd. Le code d'échantillonnage est le suivant:

```text
int mb_flags = RK_MMZ_ALLOC_TYPE_CMA | RK_MMZ_ALLOC_UNCACHEABLE;

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, mem_size.total_weight_size, mb_flags);
if (ret < 0) {
    printf("RK_MPI_MMZ_Alloc failed, ret: %d\n", ret);
    return ret;
}

void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
if (weight_virt == NULL) {
    printf("RK_MPI_MMZ_Handle2VirAddr failed!\n");
    return -1;
}

int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);
if (weight_fd < 0) {
    printf("RK_MPI_MMZ_Handle2Fd failed!\n");
    return -1;
}

weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);

int mb_flags = RK_MMZ_ALLOC_TYPE_CMA | RK_MMZ_ALLOC_UNCACHEABLE;

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, mem_size.total_weight_size, mb_flags);
if (ret < 0) {
    printf("RK_MPI_MMZ_Alloc failed, ret: %d\n", ret);
    return ret;
}

void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
if (weight_virt == NULL) {
    printf("RK_MPI_MMZ_Handle2VirAddr failed!\n");
    return -1;
}

int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);
if (weight_fd < 0) {
    printf("RK_MPI_MMZ_Handle2Fd failed!\n");
    return -1;
}

weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);
```

#### 5.3.2.2 MÉMOIRE DE MODEL ALLOCÉ EXTERNE {#5322-externally-allocated-model-memory}

Comme mentionné à la section 9.1, l'occupation de la mémoire du modèle est divisée en deux parties : une partie est la mémoire interne et l'autre partie est la mémoire de poids. Si l'application doit utiliser la mémoire du modèle allouée de l'extérieur, elle peut définir la mémoire utilisée par le poids du modèle et interne à travers les interfaces rknn_set_weight_mem() et rknn_set_internal_mem(). Voici l'exemple de référence :

```text
// Load RKNN Model
ret = rknn_init(&ctx, model_virt, model_size, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
TIME_END(rknn_init);
if (ret < 0) {
    printf("rknn_init fail! ret=%d\n", ret);
    return -1;
}

//query and inset input / output tensor
...

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, SIZE_ALIGN_128(mem_size.total_weight_size), mb_flags);
void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);
weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);
ret = rknn_set_weight_mem(ctx, weight_mem);
if (ret < 0) {
    printf("rknn_set_weight_mem fail! ret=%d\n", ret);
    return -1;
}
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);

// Allocate internal memory in outside
MB_BLK internal_mb;
rknn_tensor_mem* internal_mem;
ret = RK_MPI_MMZ_Alloc(&internal_mb, SIZE_ALIGN_128(mem_size.total_internal_size), mb_flags);
void* internal_virt = RK_MPI_MMZ_Handle2VirAddr(internal_mb);
int internal_fd = RK_MPI_MMZ_Handle2Fd(internal_mb);

internal_mem = rknn_create_mem_from_fd(ctx, internal_fd, internal_virt, mem_size.total_internal_size, 0);
ret = rknn_set_internal_mem(ctx, internal_mem);
if (ret < 0) {
    printf("rknn_set_internal_mem fail! ret=%d\n", ret);
    return -1;
}
printf("internal mb info: virt = %p, fd = %d, size: %d\n", internal_virt, internal_fd, mem_size.total_internal_size);
```

### 5.3.3 Réutilisation de la mémoire interne {#533-internal-memory-reuse}

L'API RKNN fournit un mécanisme pour la gestion externe de la mémoire NPU. Grâce au paramètre RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE, les utilisateurs peuvent spécifier que la mémoire de caractéristique intermédiaire du modèle est attribuée de l'extérieur. Les scénarios d'application typiques de cette fonction sont les suivants:

Pendant le déploiement, toute la mémoire NPU est attribuée par l'utilisateur, ce qui facilite l'arrangement global de la mémoire système entière.

Il est utilisé dans plusieurs scénarios de fonctionnement série, où la mémoire de caractéristique intermédiaire est réutilisée dans différents contextes, en particulier pour des appareils tels que RV1103/RV1106 où la mémoire est extrêmement serrée.

Par exemple, il y a deux modèles dans la figure ci-dessous. L'occupation de la tension interne du modèle 1 est plus grande que celle du modèle 2. Si les modèles 1 et 2 sont exécutés de façon séquentielle, il suffit d'un seul bloc de mémoire à l'adresse 0x00000000~0x000c4000 pour que les modèles 1 et 2 puissent être partagés. Après l'inférence des finitions du modèle 1, cette mémoire peut être utilisée par le modèle 2 pour lire et écrire des données de Tensor Interne, sauvant ainsi la mémoire.

![Figure 5-16 Exemple de deux modèles de Tenseurs internes partageant le même espace d'adresse mémoire](/assets/images/rknn-v250/sdk-guide/en/p179-figure-01.webp)

Figure 5-16 Exemple de deux modèles de Tenseurs internes partageant le même espace d'adresse mémoire

Supposons que le chemin du modèle 1 est model_path_a et le chemin du modèle 2 est model_path_b. Le code de l'échantillon est le suivant:

```text
rknn_init(&ctx_a, model_path_a, 0, RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_a, RKNN_QUERY_MEM_SIZE, &mem_size_a, sizeof(mem_size_a));
rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_b, RKNN_QUERY_MEM_SIZE, &mem_size_b, sizeof(mem_size_b));

// Get the largest internal size of the two models
max_internal_size = MAX(mem_size_a.total_internal_size,
mem_size_b.total_internal_size);
internal_mem_max = rknn_create_mem(ctx_a, max_internal_size);

// Set the internal memory of model a
internal_mem_a = rknn_create_mem_from_fd(ctx_a, internal_mem_max->fd, internal_mem_max->virt_addr, mem_size_a.total_internal_size, 0);
rknn_set_internal_mem(ctx_a, internal_mem_a);

// Set the internal memory of model b
internal_mem_b = rknn_create_mem_from_fd(ctx_b, internal_mem_max->fd, internal_mem_max->virt_addr, mem_size_b.total_internal_size, 0);
rknn_set_internal_mem(ctx_b, internal_mem_b);
```

### 5.3.4 Réutilisation multifils Contexte RKNN {#534-multi-threaded-reuse-rknn-context}

Dans un scénario multi-threaded, un modèle peut être exécuté par plusieurs threads en même temps. Si chaque thread initialise un contexte séparément, la consommation de mémoire sera très importante. Par conséquent, vous pouvez envisager de partager un contexte pour éviter la construction répétée de structures de données et réduire l'utilisation de la mémoire d'exécution. L'API RKNN fournit une interface pour réutiliser les contextes. L'interface est définie comme suit:

```text
int rknn_dup_context(rknn_context* context_in,rknn_context* context_out)
```

où context_in est le contexte déjà initialisé, et context_out est le contexte qui réutilise context_in. Comme le montre la figure ci-dessous, les structures modèles des deux contextes sont les mêmes, de sorte que les contextes peuvent être réutilisés.

![Figure 5-17 Exemple de deux contextes identiques de réutilisation des modèles](/assets/images/rknn-v250/sdk-guide/en/p181-figure-01.webp)

Figure 5-17 Exemple de deux contextes identiques de réutilisation des modèles

### 5.3.5 Les modèles à résolution multiple partagent les mêmes poids {#535-multiple-resolution-models-share-the-same-weights}

Lorsque plusieurs modèles avec des résolutions différentes ont les mêmes poids, ils peuvent partager les mêmes poids pour réduire l'utilisation de la mémoire. Dans les versions SDK RKNPU &lt;= 1.5.0, cette fonction peut réaliser des commutations dynamiques entre les modèles avec différentes résolutions avec une empreinte mémoire plus petite. Après la version 1.5.0, cette fonction a été remplacée par la fonction de forme dynamique.

Comme le montre la figure ci-dessous, les poids des modèles A et B sont exactement les mêmes.

![Figure 5-18 Exemple de deux modèles avec des résolutions différentes partageant des poids](/assets/images/rknn-v250/sdk-guide/en/p182-figure-01.webp)

Figure 5-18 Exemple de deux modèles avec des résolutions différentes partageant des poids

Les modèles à résolution multiple peuvent partager les mêmes poids en suivant les étapes suivantes :

1. Lors de la conversion du modèle RKNN, l'un des modèles est défini comme le modèle maître, et l'interface rknn.config définit le paramètre remove_weight=False; l'autre modèle est défini comme le modèle esclave, avec le paramètre remove_weight=True set. Le modèle maître RKNN contient des poids, et le modèle esclave RKNN ne contient pas de poids de classe convolutionnel.

2. Lors du déploiement, initialisez d'abord le modèle maître RKNN, puis initialisez le modèle esclave RKNN. Lors de l'initialisation du modèle esclave, utilisez le drapeau RKNN_FLAG_SHARE_WEIGHT_MEM et ajoutez le nouveau paramètre rknn_init_extend, dont la valeur est le contexte du modèle maître. Supposons que le chemin du modèle principal est model_A et le chemin du modèle esclave est model_B. Le code de l'échantillon est le suivant:

```text
rknn_context context_A;
rknn_context context_B;
ret = rknn_init(&context_A,model_A,0,0,NULL);
...
rknn_init_extend extend;
extend.ctx = context_A;
ret = rknn_init(&context_B,model_B,0,RKNN_FLAG_SHARE_WEIGHT_MEM,&extend);
```

{% endraw %}
