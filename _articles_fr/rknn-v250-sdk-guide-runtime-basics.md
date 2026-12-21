---
title: RKNN2 SDK V2.5.0 · Cycle de vie, mises en page et mémoire
description: RKNN2 SDK V2.5.0 · Cycle de vie, mises en page et mémoire d'exécution · Série complète de guides de développement
excerpt: Cycle de vie, mises en page et mémoire
translation_key: rknn-v250-sdk-guide-runtime-basics
slug: rknn-v250-sdk-guide-runtime-basics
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

**RKNN2 SDK V2.5.0 · 7/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

[5. Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)

[6. Évaluation de l’inférence, de la précision, des performances et de la mémoire](/fr/articles/rknn-v250-sdk-guide-evaluation/)

** Cycle de vie, mises en page et mémoire du runtime**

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

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 3. Déploiement du Conseil {#3-board-deployment}

## 3.1 Bases de déploiement des temps d'exécution {#31-runtime-deployment-basics}

Cette section décrit les concepts fondamentaux du RKNN Runtime et est la condition préalable au déploiement de la carte (avec l'API C ou Toolkit Lite). Il couvre le cycle de vie du modèle et du contexte, les formats de tenseurs et de mise en page des données, la mémoire entrée/sortie, l'inférence synchrone et asynchrone, ainsi que les conventions de gestion des erreurs et de publication des ressources.

### 3.1.1 Modèle et contexte Cycle de vie {#311-model-and-context-lifecycle}

rknn_context est la poignée de base du RKNN Runtime, représentant une instance contextuelle d'exécution. Toutes les opérations de chargement, de requête d'attributs et d'inférence sont effectuées par cette poignée. Pendant le déploiement du conseil, suivez strictement la convention de gestion du cycle de vie « create → use → detruit » pour éviter les fuites de ressources ou les exceptions d'exécution.

Créer : initialiser le contexte et charger le modèle RKNN via rknn_init() . Après une initialisation réussie, les poids du modèle et la mémoire interne nécessaires pour courir sont prêts.

Utiliser : après initialisation, interroger les attributs d'entrée/sortie du modèle via rknn_query() et exécuter l'inférence à plusieurs reprises à travers l'API générale ( rknn_inputs_set() / rknn_run() / rknn_outputs_get() ) ou l'API à copie zéro ( rknn_set_io_mem() + rknn_run()); la poignée reste inchangée. Sur RK3588 / RK3576, les cœurs NPU utilisés par le modèle peuvent être spécifiés via rknn_set_core_mask() avant inférence; voir la configuration 4.1.2 NPU multi-Core.

Détruire : après toutes les tâches d'inférence sont terminées, détruire le contexte via rknn_destroy() pour libérer toute la mémoire occupée par le modèle. La poignée ne peut pas être utilisée après destruction.

### 3.1.2 Formats de tension et de présentation des données {#312-tensors-and-data-layout-formats}

L'entrée et la sortie d'un modèle RKNN sont gérées par des tenseurs. Avant le déploiement à bord, utilisez rknn_query() pour interroger les attributs de tenseur ( rknn_tensor_attr), qui comprennent le nom du tenseur, la forme, le type de données (dtype), la mise en page des données (layout) et les paramètres de quantification (qnt_type / qnt_info), puis organiser les données d'entrée et analyser les données de sortie en conséquence.

Type de données (dtype): comprend FP32 / FP16 / INT8 / INT16 / UINT8, etc., déterminé par la configuration de quantification lors de la conversion du modèle; modèles quantifiés par défaut à INT8 (quantisation asymétrique).

Mise en page des données : principalement NCHW , NHWC , NC1HWC2 , et UNDEFINE ; NC1HWC2 est le format de mise en page de mémoire dédié au matériel RKNPU, voir ci-dessous pour plus de détails.

Actuellement, il existe quatre formats de mise en page de données de RKNN: NHWC , NCHW , NC1HWC2 , et UNDEFINE .

Les schémas de données du NHWC et du NCHW sont des schémas de données communs dans le cadre d'un apprentissage approfondi, et aucune explication supplémentaire n'est donnée dans cette section. Cette section est consacrée au stockage et à la conversion du format de données NC1HWC2 dédié au matériel RKNPU.

![Figure 3-1 Mise en page et stockage des données RKNPU NC1HWC2](/assets/images/rknn-v250/sdk-guide/en/p064-figure-01.webp)

Figure 3-1 Mise en page et stockage des données RKNPU NC1HWC2

Comme le montre la figure 3-1, le nombre 0 représente une partie des données, c'est-à-dire que les éléments de données C2 sont stockés à la fois, où C2 est déterminé par la plate-forme. Les contraintes de la règle C2 sur différentes plates-formes matérielles sont indiquées au tableau 3-1, et C1 est la valeur arrondie de C/C2. L'ordre dans lequel les données NC1HWC2 sont stockées est conforme à l'ordre des nombres croissants dans la figure : les données 0-15 sont stockées d'abord, puis les données 16-31. En prenant la plate-forme RK3568 comme exemple, lorsque la fonctionnalité est (1, 13, 4, 4) des données int8, la NC1HWC2 correspondante est (1, 2, 4, 4, 8); dans ce cas, C2 est 8 et C1 est 2. Pour les données de fonction stockées à des positions 16-31 en mémoire, seules les 5 premières données de chaque bloc de données C2 correspondant sont valides, et les 3 autres données sont des données d'alignement extra-conduites.

Tableau 3-1 Valeurs C2 pour différentes plates-formes matérielles

|  | RK2118 | RK3566/RK3568 | RK3588/RK3576/RV1126B | RV1103B/RV1106B | RV1103/RV1106 | RK3562 |
| --- | --- | --- | --- | --- | --- | --- |
| Int8 | / | 8 | 16 | 8 | 16 | 16 |
| flotteur16 | 4 | 4 | 8 | / | 8 | 8 |

Ensuite, le processus de conversion en mémoire des données NC1HWC2 en NCHW et NHWC est décrit en détail.

En prenant la fonction (1, 13, 2, 2) sur RK3568 comme exemple, pour la conversion des données dans la mise en page de mémoire, selon les exigences d'alignement ci-dessus, le NC1HWC2 correspondant à la fonction (1, 13, 2, 2) est (1, 2, 2, 8). Le stockage de NC1HWC2 est indiqué dans la figure ci-dessous, où les parties rouges sont des données non valides ajoutées pour l'alignement.

![Figure 3-2 Extension de la disposition des données NC1HWC2](/assets/images/rknn-v250/sdk-guide/en/p065-figure-01.webp)

Figure 3-2 Extension de la disposition des données NC1HWC2

Enlever les données invalides et les convertir en données NCHW , c'est-à-dire (1, 13, 2, 2), qui est arrangé en mémoire comme suit:

![Figure 3-3 Mise en page des données NCHW](/assets/images/rknn-v250/sdk-guide/en/p066-figure-01.webp)

Figure 3-3 Mise en page des données NCHW

Enlever les données invalides et les convertir en NHWC , c'est-à-dire (1, 2, 2, 13) des données, qui est disposée en mémoire comme suit:

![Figure 3-4 Présentation des données de la NHWC](/assets/images/rknn-v250/sdk-guide/en/p067-figure-01.webp)

Figure 3-4 Présentation des données de la NHWC

Code de l'exemple de conversion :

NC1HWC2 en NCHW : conversion d'un NC1HWC2 avec la disposition des données int8 en NCHW avec la disposition des données int8 est montré comme suit :

```text
/*
 *src: represents the address of the NC1HWC2 input tensor
 *dst: represents the address of the NCHW output tensor
 *dims: represents the shape information of NC1HWC2
 *channel: represents the value of C in NCHW
 * h : represents the value of h in NCHW
 * w: represents the value of w in NCHW
 */
int NC1HWC2_to_NCHW(const int8_t* src, int8_t* dst, int* dims, int channel, int h,
int w)
{
  int batch = dims[0];
  int C1 = dims[1];
  int C2 = dims[4];
  int hw_src = dims[2] * dims[3];
  int hw_dst = h * w;
  for (int i = 0; i < batch; i++) {
    src = src + i * C1 * hw_src * C2;
    dst = dst + i * channel * hw_dst;
    for (int c = 0; c < channel; ++c) {
      int plane = c / C2;
      const int8_t* src_c = plane * hw_src * C2 + src;
      int offset = c % C2;
      for (int cur_h = 0; cur_h < h; ++cur_h)
        for (int cur_w = 0; cur_w < w; ++cur_w) {
         int cur_hw = cur_h * w + cur_w;
         dst[c * hw_dst + cur_h * w + cur_w] = src_c[C2 * cur_hw + offset];
        }
    }
  }
  return 0;
}
```

NC1HWC2 en NHWC : la conversion d'un NC1HWC2 avec mise en page de données int8 en NHWC avec mise en page de données int8 est indiquée comme suit :

```text
/*
 *src: represents the address of the NC1HWC2 input tensor
 *dst: represents the address of the NCHW output tensor
 *dims: represents the shape information of NC1HWC2
 *channel: represents the value of C in NHWC
 * h : represents the value of h in NCHW
 * w: represents the value of w in NCHW
 */
int NC1HWC2_to_NHWC(const int8_t* src, int8_t* dst, int* dims, int channel, int h,
int w)
{
  int batch = dims[0];
  int C1 = dims[1];
  int C2 = dims[4];
  int hw_src = dims[2] * dims[3];
  int hw_dst = h * w;
  for (int i = 0; i < batch; i++) {
    src = src + i * C1 * hw_src * C2;
    dst = dst + i * channel * hw_dst;
    for (int cur_h = 0; cur_h < h; ++cur_h) {
      for (int cur_w = 0; cur_w < w; ++cur_w) {
        int cur_hw = cur_h * dims[3] + cur_w;
        for (int c = 0; c < channel; ++c) {
         int plane = c / C2;
         const auto* src_c = plane * hw_src * C2 + src;
         int offset = c % C2;
         dst[cur_h * w * channel + cur_w * channel + c] = src_c[C2 * cur_hw + offset];
        }
      }
    }
  }
  return 0;
}
```

### 3.1.3 Mémoire d'entrée/sortie {#313-inputoutput-memory}

Dans le RKNN Runtime, les données d'entrée/sortie du modèle sont transmises par des objets mémoire. Il y a deux façons — l'API générale et l'API à copie zéro — avec une gestion de mémoire différente:

API générale (en mode copie interne) : le tampon d'entrée est préparé par l'utilisateur (le membre buf de rknn_input pointe vers la mémoire de l'utilisateur); lorsque rknn_inputs_set() est appelé, le Runtime copie les données dans l'entrée du modèle. Après inférence, les sorties sont récupérées via rknn_outputs_get() (l'exécution attribue la mémoire de sortie et copie les résultats), et rknn_outputs_release() doit être appelé après utilisation pour libérer cette mémoire de sortie. La conversion de type, la conversion de la disposition et la normalisation des entrées/sorties sont toutes effectuées à l'intérieur du temps d'exécution; il est simple à utiliser et adapté à la plupart des scénarios.

API de copie zéro : la mémoire entrée/sortie accessible par le NPU est attribuée via rknn_create_mem() (ou la mémoire physique attribuée par l'extérieur via rknn_create_mem_from_fd() / rknn_create_mem_from_phys() ) et liée aux tenseurs via rknn_set_io_mem() ; le NPU lit/écrit la mémoire directement, éliminant la copie de données internes de l'API générale pour une meilleure performance. La taille de la mémoire, le type de données et la mise en page doivent correspondre strictement aux attributs tenseurs.

Suggestion de sélection : utilisez l'API générale pour le déploiement courant ou lorsque les performances ne sont pas critiques – c'est simple et fiable ; utilisez l'API à copie zéro pour obtenir des performances maximales (élimination du temps d'entrée/sortie), voir 3.1.6 Interface RKNN Runtime Zero-Copy.

Conventions de libération de mémoire:

1. La mémoire de sortie de l'API générale est libérée par rknn_outputs_release() après traitement; la mémoire entrée/sortie de l'API à copie zéro est libérée par rknn_destroy_mem() .

2. La mémoire doit être libérée avant la destruction du contexte ( rknn_destroy()); sinon les ressources peuvent s'échapper.

3. La mémoire libérée ne doit pas être utilisée à nouveau ; sinon le comportement n'est pas défini.

### 3.1.4 Inférence synchrone et asynchrone {#314-synchronous-and-asynchronous-inference}

L'interface d'inférence rknn_run() fournie par le RKNN Runtime est un appel de blocage synchrone : le thread appelant bloque jusqu'à ce que le NPU termine l'inférence et retourne le courant, après quoi les résultats de sortie peuvent être obtenus sans synchronisation supplémentaire.

La version actuelle de RKNN Runtime ne fournit pas d'interface d'inférence asynchrone. Si d'autres tâches doivent être exécutées en parallèle pendant l'inférence (par exemple, capture et prétraitement du cadre suivant), enveloppez-le au niveau de l'application avec plusieurs threads : par exemple, exécutez rknn_run() dans un thread d'inférence dédié tandis que le thread principal préprocéde les données, en passant les tâches entre le producteur et le consommateur par des files d'attente pour former un pipeline et améliorer le débit global.

Remarque : plusieurs threads ne doivent pas appeler simultanément rknn_run() sur le même contexte. Pour une inférence simultanée multifils, reportez-vous au 5.3.4 Réutilisation multifils RKNN Contexte et créez un contexte indépendant pour chaque thread via rknn_dup_context() .

### 3.1.5 Gestion des erreurs et mainlevée des ressources {#315-error-handling-and-resource-release}

Gestion des erreurs

Les fonctions de l'API RKNN C renvoient un code d'état int, où RKNN_SUCCESS (0) indique le succès et les valeurs négatives indiquent des erreurs. Lors du déploiement à bord, la valeur de retour de chaque appel API doit être vérifiée; en cas d'erreur, les opérations suivantes ne doivent pas se poursuivre — sauter au chemin de nettoyage des ressources et sortir, afin d'éviter un comportement non défini causé par l'exécution dans un état anormal.

Pour les définitions complètes des codes d'erreur, reportez-vous à la section „05_RKNN2_Runtime_C_API_Reference_V2.5.0. Lors du dépannage, des journaux peuvent être utilisés pour localiser le problème : définir la variable d'environnement RKNN_LOG_LEVEL=5 avant de lancer l'application produit des informations détaillées de débogage couche par couche. Pour l'analyse et la gestion des erreurs courantes, voir la section 5.4 FAQ et Gestion des erreurs.

Exemple de traitement des erreurs dans la phase d'initialisation (jump to the cleanup path on error):

```text
int ret = rknn_init(&ctx, model, model_len, 0, NULL);
if (ret != RKNN_SUCCESS) {
    printf("rknn_init failed! ret=%d\n", ret);
    goto out;
}
```

Mise à disposition des ressources

Les diverses ressources en déploiement à bord doivent être libérées dans l'ordre approprié pour éviter les fuites de ressources. Il est recommandé d'utiliser goto pour sauter sur un chemin de nettoyage unifié, en s'assurant que les ressources sont publiées correctement sur le chemin normal et le chemin d'erreur.

API générale : l'ordre de sortie est d'appeler d'abord rknn_outputs_release() pour libérer la mémoire de données de sortie, puis rknn_destroy() pour détruire le contexte.

```text
out:
    // Release the output data memory (general API)
    rknn_outputs_release(ctx, io_num.n_output, outputs);
    // Destroy the context
    if (ctx) rknn_destroy(ctx);
```

API Zero-copie : l'ordre de sortie est d'appeler d'abord rknn_destroy_mem() pour libérer les mémoires entrées et sorties une par une, puis détruire le contexte.

```text
out:
    // Release the input/output memory (zero-copy API; input_mems/output_mems are rknn_tensor_mem pointers returned by rknn_create_mem())
    for (int i = 0; i < io_num.n_input; i++) {
        rknn_destroy_mem(ctx, input_mems[i]);
    }
    for (int i = 0; i < io_num.n_output; i++) {
        rknn_destroy_mem(ctx, output_mems[i]);
    }
    // Destroy the context
    if (ctx) rknn_destroy(ctx);
```

Note : Après la destruction du contexte, toutes les ressources allouées en fonction de ce contexte ne peuvent plus être consultées. Assurez-vous que toutes les ressources ont été libérées avant la destruction du contexte.

{% endraw %}
