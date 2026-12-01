---
layout: article
title: RKNN Runtime C API V2.5.0 — Drapeaux de périphérique, de contexte et d'initialisation
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-runtime-api-device-context
slug: rknn-v250-runtime-api-device-context
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- durée
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — Drapeaux de périphérique, de contexte et d'initialisation Exclusivement paramètres, exemples et contraintes de la plate-forme
excerpt: RKNN Runtime C API V2.5.0 — Drapeaux de périphérique, de contexte et d'initialisation Exclusivement paramètres, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-runtime-api-device-context/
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

<!-- source EN p13 unit 88 -->

## 5. Référence de la fonction {#5-function-reference}

<!-- source EN p13 unit 89 -->

Fonctions de l'API

<!-- source EN p13 unit 90 -->

L'API C RKNN est classée par fonction comme suit:

<!-- source EN p13 unit 91 -->

| Catégorie | Descriptif |
| --- | --- |
| 5.1. Appareil et contexte | Initialisation et destruction du contexte d'exécution, configuration du noyau NPU. |
| 5.2. Demande | Demander des attributs de modèle, version SDK, utilisation de la mémoire et autres informations. |
| 5.3. Exécution par inférence | Définir l'entrée, exécuter l'inférence, obtenir la sortie et le réglage dynamique de la forme. |
| 5.4. Ténèbre et mémoire | Attribution de mémoire de tension, libération, synchronisation et réglage de mémoire défini par l'utilisateur. |
| 5.5. Multiplication de matrice | Création de contexte de multiplication de matrice, réglage de mémoire, paramètres de quantification et exécution. |
| 5.6. Opérateurs personnalisés | Enregistrement personnalisé de l'opérateur et récupération des attributs de l'opérateur. |

<!-- source EN p13 unit 92 -->

### 5.1. Appareil et contexte {#51-device-and-context}

<!-- source EN p13 unit 93 -->

Initialisation et destruction du contexte d'exécution, configuration du noyau NPU.

<!-- source EN p13 unit 94 -->

### rknn_init {#rknn_init}

<!-- source EN p13 unit 95 -->

La fonction d'initialisation rknn_init est de créer un objet rknn_context, de charger le modèle RKNN et d'effectuer des comportements d'initialisation spécifiques basés sur les structures de drapeau et rknn_init_extend.

<!-- source EN p13 unit 96 -->

| API | rknn_init |
| --- | --- |
| Descriptif | Initialiser le contexte de rknn. |
| Paramètres | rknn_context *contexte : Le pointeur de l'objet rknn_context. |
| Paramètres | vide *modèle: Données binaires pour le modèle RKNN ou le chemin du modèle RKNN. Lorsque la taille du paramètre est supérieure à 0, le modèle représente les données binaires; lorsque la taille du paramètre est égale à 0, le modèle représente le chemin du modèle RKNN. |
| Paramètres | Taille uint32_t : Lorsque le modèle est stocké dans des données binaires, il indique la taille du modèle. La taille est 0 lorsque le modèle est donné comme chemin. |
| Paramètres | Flag uint32_t : Flag d'initialisation, le comportement d'initialisation par défaut doit être réglé à 0. |
| Paramètres | rknn_init_extend: L'information étendue pendant l'initialisation spécifique. Il est actuellement désactivé, ce qui indique que cela doit être passé par la NULL. Si vous utilisez le poids de partage, il doit passer le pointeur d'un autre rknn_context pointant vers un autre modèle. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p13 unit 97 -->

Code de l'échantillon:

<!-- source EN p13 unit 98 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
```

<!-- source EN p13 unit 99 -->

Chaque drapeau d'initialisation est expliqué comme suit:

<!-- source EN p13 unit 100 -->

RKNN_FLAG_PRIOR_HIGH: Définir un contexte hautement prioritaire.

<!-- source EN p13 unit 101 -->

RKNN_FLAG_PRIOR_MEDIUM: Définir le contexte de priorité moyenne.

<!-- source EN p13 unit 102 -->

RKNN_FLAG_PRIOR_LOW: Définir un contexte de faible priorité.

<!-- source EN p13 unit 103 -->

RKNN_FLAG_ASYNC_MASK: Mode asynchrone. Lorsque cette option est activée, rknn_outputs_get ne bloque pas pendant trop longtemps car elle récupère directement le résultat du cadre précédent, qui peut augmenter le taux d'image en mode à simple filetage, au prix de rknn_outputs_get ne récupérant pas le résultat du cadre actuel. En mode multi-threaded, vous n'avez pas besoin d'activer ce mode.

<!-- source EN p13 unit 104 -->

RKNN_FLAG_COLLECT_PERF_MASK: utilisé pour interroger l'heure de chaque couche du réseau au moment de l'exécution;

<!-- source EN p14 unit 105 -->

RKNN_FLAG_MEM_ALLOC_OUTSIDE : utilisé pour indiquer que la mémoire tenseur entrée, sortie, poids et intermédiaire du modèle sont tous attribués par l'utilisateur. Elle a principalement deux fonctions :

<!-- source EN p14 unit 106 -->

1) Toute la mémoire est attribuée par l'utilisateur, ce qui facilite l'arrangement global de la mémoire système entière.

<!-- source EN p14 unit 107 -->

2) Utilisé pour la réutilisation de mémoire, surtout pour des situations comme RV1106/RV1103/RV1106B/RV1103B/RK2118 où la mémoire est extrêmement serrée.

<!-- source EN p14 unit 108 -->

Supposons qu'il y a deux modèles, le modèle A et le modèle B. Ces deux modèles sont conçus pour fonctionner en série, de sorte que la mémoire des tenseurs intermédiaires des deux modèles peut être réutilisée. Le code de l'échantillon est le suivant:

<!-- source EN p14 unit 109 -->

```c
rknn_context ctx_a, ctx_b;

rknn_init(&ctx_a, model_path_a, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_a, RKNN_QUERY_MEM_SIZE, &mem_size_a, sizeof(mem_size_a));

rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_b, RKNN_QUERY_MEM_SIZE, &mem_size_b, sizeof(mem_size_b));

max_internal_size = MAX(mem_size_a.total_internal_size, mem_size_b.total_internal_size);
internal_mem_max = rknn_create_mem(ctx_a, max_internal_size);

internal_mem_a = rknn_create_mem_from_fd(ctx_a, internal_mem_max->fd,
      internal_mem_max->virt_addr, mem_size_a.total_internal_size, 0);
rknn_set_internal_mem(ctx_a, internal_mem_a);

internal_mem_b = rknn_create_mem_from_fd(ctx_b, internal_mem_max->fd,
      internal_mem_max->virt_addr, mem_size_b.total_internal_size, 0);
rknn_set_internal_mem(ctx_b, internal_mem_b);
```

<!-- source EN p14 unit 110 -->

RKNN_FLAG_SHARE_WEIGHT_MEM: Poids utilisé pour partager le poids d'un autre modèle. Principalement utilisée pour simuler l'entrée de modèle de longueur variable (cette fonction est remplacée par la fonction de forme dynamique après que la version RKNPU soit supérieure ou égale à 1.5.0). Par exemple, pour certains modèles de parole, la longueur d'entrée est variable, mais comme le NPU ne peut pas supporter l'entrée de longueur variable, il est nécessaire de générer plusieurs modèles RKNN avec des résolutions différentes. Parmi eux, un seul modèle RKNN conserve des poids complets, et les autres modèles RKNN n'ont pas de poids. Lors de l'initialisation d'un modèle RKNN non pondéré, l'utilisation de ce drapeau permet au contexte actuel de partager les poids du modèle RKNN complet. En supposant que deux modèles avec les résolutions A et B sont nécessaires, le processus d'utilisation est le suivant :

<!-- source EN p14 unit 111 -->

1) Utilisez RKNN-Toolkit2 pour générer un modèle avec la résolution A.

<!-- source EN p14 unit 112 -->

2) Utilisez RKNN-Toolkit2 pour générer un modèle avec résolution B sans poids. Dans rknn.config(), remove_weight doit être réglé à True. Le but principal est de réduire la taille du modèle B.

<!-- source EN p14 unit 113 -->

3) Sur le tableau, initialisez le modèle A normalement.

<!-- source EN p14 unit 114 -->

4) Initialiser le modèle B à travers les drapeaux de RKNN_FLAG_SHARE_WEIGHT_MEM.

<!-- source EN p14 unit 115 -->

5) D'autres devraient être utilisés de la manière originale. Le code de référence de la carte est le suivant:

<!-- source EN p14 unit 116 -->

```c
rknn_context ctx_a, ctx_b;
rknn_init(&ctx_a, model_path_a, 0, 0, NULL);

rknn_init_extend extend;
extend.ctx = ctx_a;
rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_SHARE_WEIGHT_MEM, &extend);
```

<!-- source EN p14 unit 117 -->

RKNN_FLAG_FENCE_IN_OUTSIDE: Envoyer la clôture fd de l'extérieur.

<!-- source EN p14 unit 118 -->

RKNN_FLAG_FENCE_OUT_OUTSIDE: Obtenez la clôture fd de l'intérieur.

<!-- source EN p14 unit 119 -->

RKNN_FLAG_COLLECT_MODEL_INFO_ONLY: utilisé pour initialiser un contexte vide. Il ne peut appeler l'interface rknn_query que pour interroger la taille totale de la mémoire de poids du modèle et la taille totale du tenseur intermédiaire, mais ne peut pas effectuer d'inférence;

<!-- source EN p14 unit 120 -->

RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE : Indique que l'utilisateur attribue le tenseur intermédiaire du modèle. Il est souvent utilisé par l'utilisateur pour gérer et réutiliser la mémoire de tenseur intermédiaire entre plusieurs modèles;

<!-- source EN p15 unit 121 -->

RKNN_FLAG_EXECUTE_FALLBACK_PRIOR_DEVICE_GPU : Indique que tous les calques non supportés par le NPU sont préférés pour fonctionner sur le GPU, mais il n'est pas garanti pour fonctionner sur le GPU. Le dispositif de secours réel dépend du support d'exécution pour l'opérateur;

<!-- source EN p15 unit 122 -->

RKNN_FLAG_ENABLE_SRAM: Indique que la mémoire de tenseur intermédiaire est attribuée sur SRAM autant que possible;

<!-- source EN p15 unit 123 -->

RKNN_FLAG_SHARE_SRAM: utilisé pour le contexte actuel pour essayer de partager l'espace d'adresse mémoire SRAM d'un autre contexte. Il est nécessaire que l'indicateur RKNN_FLAG_ENABLE_SRAM soit activé lorsque le contexte actuel est initialisé;

<!-- source EN p15 unit 124 -->

RKNN_FLAG_DISABLE_PROC_HIGH_PRIORITY : Indique que le contexte actuel utilise la priorité par défaut du processus. Si ce drapeau n'est pas défini, la valeur du processus est -19;

<!-- source EN p15 unit 125 -->

RKNN_FLAG_DISABLE_FLUSH_INPUT_MEM_CACHE : L'exécution ne fait pas rincer le cache de tenseur d'entrée, l'utilisateur doit s'assurer que le tenseur d'entrée a rincé le cache avant d'appeler rknn_run.

<!-- source EN p15 unit 126 -->

RKNN_FLAG_DISABLE_FLUSH_OUTPUT_MEM_CACHE : L'exécution n'efface pas activement le cache de tenseur de sortie. Dans ce cas, l'accès direct à output_mem->virt_addr par l'utilisateur peut entraîner des problèmes de cohérence du cache. Si l'utilisateur a l'intention d'utiliser output_mem->virt_addr, il est nécessaire d'utiliser rknn_mem_sync(ctx, mem, RKNN_MEMORY_SYNC_FROM_DEVICE) pour rafraîchir le cache. Ce drapeau est généralement utilisé lorsque les données de sortie du NPU ne sont pas accessibles par le CPU, comme lorsque les données de sortie sont accessibles par le GPU ou RGA.

<!-- source EN p15 unit 127 -->

RKNN_FLAG_MODEL_BUFFER_ZERO_COPY : Cela signifie que le tampon du modèle entrant de l'interface rknn_init est la mémoire attribuée par l'interface rknn_create_mem ou rknn_create_mem2, et que le tampon du modèle n'a pas besoin d'être copié une fois à l'intérieur de l'exécution pour réduire l'occupation de la mémoire de l'exécution, mais l'utilisateur doit s'assurer que la mémoire du modèle est valide avant la destruction du contexte. Et libérer cette mémoire après avoir détruit le contexte. Lorsque vous initialisez un contexte, rknn_init les paramètres rknn_init_extend de l'interface, dont les membres real_model_offset, real_model_size, model_buffer_fd et model_buffer_flags rknn_tensor_mem retournés sur la base de l'interface rknn_create_mem2.

<!-- source EN p15 unit 128 -->

RKNN_MEM_FLAG_ALLOC_NO_CONTEXT : Lorsque vous répartissez la mémoire à l'aide d'interfaces rknn_create_mem2, après avoir défini ce drapeau, le paramètre ctx est autorisé à être 0 ou NULL. Ainsi, l'utilisateur peut obtenir la mémoire attribuée par le pilote NPU avant d'initialiser n'importe quel contexte, et la structure de mémoire retournée doit être libérée en utilisant l'interface rknn_destroy_mem, et l'interface libérée peut utiliser n'importe quel contexte comme paramètre. Exemple de code tel que:

<!-- source EN p15 unit 129 -->

```c
  rknn_tensor_mem* model_mem = rknn_create_mem2(ctx, model_size, RKNN_MEM_FLAG_ALLOC_NO_CONTEXT);
  memcpy(model_mem->virt_addr, model_data, model_size);
  rknn_init_extend init_ext;
  memset(&init_ext, 0, sizeof(rknn_init_extend));
  init_ext.real_model_offset = 0;
  init_ext.real_model_size = model_size;
  init_ext.model_buffer_fd = model_mem->fd;
  init_ext.model_buffer_flags = model_mem->flags;
  int ret = rknn_init(&ctx, model_mem->virt_addr, model_size, RKNN_FLAG_MODEL_BUFFER_ZERO_COPY,
&init_ext);

  // do rknn inference...

  rknn_destroy_mem(ctx, model_mem);
  rknn_destroy(ctx);
```

<!-- source EN p15 unit 130 -->

### rknn_set_core_mask {#rknn_set_core_mask}

<!-- source EN p15 unit 131 -->

Cette fonction définit les noyaux spécifiques qui s'exécutent à l'intérieur du NPU. Pour l'instant, elle ne fonctionne qu'à RK3588 et RK3576. Elle retournera le code d'erreur s'il est réglé sur une plate-forme avec une architecture NPU monocore.

<!-- source EN p15 unit 132 -->

| API | rknn_set_core_mask |
| --- | --- |
| Descriptif | Réglez les cœurs pour le NPU. |
| Paramètres | Contexte rknn_context : L'objet du contexte rknn. |
| Paramètres | rknn_core_mask core_mask: La spécification du réglage du noyau NPU. Il a les choix suivants : RKNN_NPU_CORE_AUTO : Se référant au mode automatique, ce qui signifie qu'il sélectionnera le noyau de ralenti à l'intérieur du NPU; RKNN_NPU_CORE_0 : Courant sur le noyau NPU0; RKNN_NPU_CORE_1 : Courant sur le noyau NPU1; RKNN_NPU_CORE_2 : Courant sur le noyau NPU2; RKNN_NPU_CORE_0_1: Exécutant simultanément sur le noyau NPU0 et NPU1; RKNN_NPU_CORE_0_1_2: Exécutant simultanément sur NPU0, NPU1 et NPU2. RKNN_NPU_CORE_ALL: Courir sur tous les cœurs NPU selon la plate-forme; |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p16 unit 134 -->

```c
rknn_context ctx;
rknn_core_mask core_mask = RKNN_NPU_CORE_0;
int ret = rknn_set_core_mask(ctx, core_mask);
```

<!-- source EN p16 unit 135 -->

Pour le mode multi-cœurs (lorsqu'il permet RKNN_NPU_CORE_0_1 et RKNN_NPU_CORE_0_1_2), les opérations suivantes ont une meilleure accélération : Conv, ProfondeurConvolution, Ajouter, Concat, Relu, Clip, Relu6, StresholdedRelu. Prelu, LeakyRelu. Un autre type d'op va revenir à Core0 pour continuer à fonctionner. Dans la mise à jour future, certaines opérations comme Pool ou ConvTranpose seront supportées.

<!-- source EN p16 unit 136 -->

### rknn_set_batch_core_num {#rknn_set_batch_core_num}

<!-- source EN p16 unit 137 -->

La fonction rknn_set_batch_core_num spécifie le nombre de cœurs NPU du modèle RKNN multi-blocs (le modèle exporté en réglant rknn_batch_size plus de 1 lors de la conversion RKNN-Toolkit2). Cette fonction ne prend en charge que la plate-forme RK3588 et RK3576.

<!-- source EN p16 unit 138 -->

| API | rknn_set_batch_core_num |
| --- | --- |
| Descriptif | Définissez le nombre de cœurs NPU pour le modèle RKNN multi-blocs. |
| Paramètres | Contexte rknn_context : L'objet du contexte rknn. |
| Paramètres | int core_num: Spécifie le nombre de cœurs à exécuter. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p16 unit 139 -->

Code de l'échantillon:

<!-- source EN p16 unit 140 -->

```c
rknn_context ctx;
int ret = rknn_set_batch_core_num(ctx, 2);
```

<!-- source EN p16 unit 141 -->

### rknn_dup_context {#rknn_dup_context}

<!-- source EN p16 unit 142 -->

Le rknn_dup_context crée un nouvel objet contextuel se référant au même modèle. Le nouveau contexte est utile dans la condition où le poids du modèle doit être réutilisé lors de l'exécution du même modèle sur le multifil (Indisponible pour RV1106/RV1103/RV1106B/RV1103B/RK2118) .

<!-- source EN p16 unit 143 -->

| API | rknn_dup_context |
| --- | --- |
| Descriptif | Crée un nouveau contexte pour le même modèle, pour réutiliser le poids du modèle. |
| Paramètres | rknn_context *context_in : Le pointeur de l'objet rknn_context. Après l'appel de la fonction, l'obejct du contexte d'entrée sera initialisé. |
| Paramètres | rknn_context *context_out : Le pointeur d'un objet de sortie rknn_context où les informations sur ce nouvel objet créé sont retournées. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p16 unit 144 -->

Code de l'échantillon:

<!-- source EN p17 unit 145 -->

```c
rknn_context ctx_in;
rknn_context ctx_out;
int ret = rknn_dup_context(&ctx_in, &ctx_out);
```

<!-- source EN p17 unit 146 -->

### rknn_destroy {#rknn_destroy}

<!-- source EN p17 unit 147 -->

Cette fonction est utilisée pour libérer le rknn_context et ses ressources connexes.

<!-- source EN p17 unit 148 -->

| API | rknn_destroy |
| --- | --- |
| Descriptif | Détruisez l'objet rknn_context et ses ressources connexes. |
| Paramètres | Contexte rknn_context : L'objet rknn_context qui va être détruit. |
| Retour | int: Code d'erreur (voir Codes d'état). |

<!-- source EN p17 unit 149 -->

Code de l'échantillon:

<!-- source EN p17 unit 150 -->

```c
rknn_context ctx;
int ret = rknn_destroy(ctx);
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Mises en garde des sources : Les numéros de chapitre et la sortie d'exemple sont conservés; les anciennes versions SDK dans les journaux d'exemple ne sont pas la version courante du document. La source Runtime passe du chapitre 3 à 5 et répète les numéros de sous-sections. Sa table de paramètres rknn_init appelles élargit désactivés, tandis que les types ultérieurs décrivent les champs user_key et les champs de poids partagé. La prose native dynamo-output utilise RKNN_QUERY_CURRENT_OUTPUT_ATTR, mais son exemple utilise RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR. Certaines descriptions NHWC/NC1HWC2 natives confondent aussi entrée et sortie. Vérifier par rapport aux en-têtes V2.5.0 réels et au SDK cible ; ce ne sont pas des comportements validés. La référence de RK2118 indique RKNN3_RK2118_Quick_Start.pdf, alors que le répertoire actuel contient un guide de démarrage rapide RKNN2.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
