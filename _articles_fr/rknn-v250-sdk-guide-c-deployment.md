---
title: RKNN2 SDK V2.5.0 · C Déploiement de l'API et génération de code
description: RKNN2 SDK V2.5.0 · C Déploiement et génération de code de l'API · Série complète de guides de développement
excerpt: C Déploiement de l'API et génération de code
translation_key: rknn-v250-sdk-guide-c-deployment
slug: rknn-v250-sdk-guide-c-deployment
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

**RKNN2 SDK V2.5.0 · 9/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

[5. Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)

[6. Évaluation de l’inférence, de la précision, des performances et de la mémoire](/fr/articles/rknn-v250-sdk-guide-evaluation/)

[7. Cycle de vie du runtime, dispositions des données et mémoire](/fr/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. Interfaces zéro copie et contraintes d’entrée-sortie](/fr/articles/rknn-v250-sdk-guide-zero-copy/)

**C Déploiement de l'API et génération de code**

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

## 3.2 Déployer des modèles généraux avec l'API C {#32-deploying-general-models-with-the-c-api}

Le présent chapitre décrit le processus de déploiement de l'API générale C, qui couvre le processus d'invocation complet, depuis l'initialisation du modèle, la préparation des entrées et sorties et l'exécution des inférences jusqu'au traitement des sorties. Il convient pour le déploiement de la production et les scénarios sensibles aux performances. Pour le processus d'invocation de l'API à copie zéro C, reportez-vous à 3.1.6 Interface RKNN Runtime Zero-Copy.

### 3.2.1 Processus d'invocation complet {#321-complete-invocation-process}

La séquence d'appel typique pour déployer un modèle général avec l'API C est : initialisation du modèle → attributs d'entrée/sortie de requête → préparer et définir les entrées → exécuter l'inférence → obtenir des sorties → post-traitement → libérer des ressources. Le débit global est représenté dans la figure ci-dessous:

![Figure 3-10 Processus d'appel général de l'API](/assets/images/rknn-v250/sdk-guide/en/p080-figure-01.webp)

Figure 3-10 Processus d'appel général de l'API

Processus d'appel général de l'interface API RKNN :

1. Appeler rknn_init() pour initialiser le modèle;

2. Appeler rknn_query() pour interroger les attributs d'entrée et de sortie du modèle;

3. Pré-procéder à l'entrée;

4. Appeler rknn_inputs_set() pour configurer les données d'entrée;

5. Appeler rknn_run() pour exécuter l'inférence du modèle;

6. Appeler rknn_outputs_get() pour obtenir les données de résultat d'inférence;

7. Après traitement de la sortie;

8. Appeler rknn_outputs_release() pour libérer la mémoire de données de sortie;

9. Appeler rknn_destroy() pour détruire RKNN;

Le processus d'appel général de l'API est illustré à la figure 3-10.

Exemple de code du processus d'appel général de l'API :

```text
// Init RKNN model
ret = rknn_init(&ctx, model, model_len, 0, NULL);

// Get Model Input Output Number
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));

// Get Model Input Info
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++)
{
    input_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}

// Get Model Output Info
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++)
{
    output_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_OUTPUT_ATTR, &(output_attrs[i]), sizeof(rknn_tensor_attr));
}

rknn_input inputs[io_num.n_input];
rknn_output outputs[io_num.n_output];
memset(inputs, 0, sizeof(inputs));
memset(outputs, 0, sizeof(outputs));

// Pre-process
// Read Image
image_buffer_t src_image;
memset(&src_image, 0, sizeof(image_buffer_t));
ret = read_image(image_path, &src_image);

// Set Input Data
inputs[0].index = 0;
inputs[0].type = RKNN_TENSOR_UINT8;
inputs[0].fmt = RKNN_TENSOR_NHWC;
inputs[0].size = src_image.size;
inputs[0].buf = src_image.virt_addr;

ret = rknn_inputs_set(rknn_ctx, io_num.n_input, inputs);

// Run
ret = rknn_run(rknn_ctx, nullptr);

// Get Output Data
ret = rknn_outputs_get(rknn_ctx, io_num.n_output, outputs, NULL);

// Post-process
post_process(outputs, results);

// Release RKNN Output
rknn_outputs_release(rknn_ctx, io_num.n_output, outputs);

if (rknn_ctx != 0)
{
    rknn_destroy(rknn_ctx);
}
```

### 3.2.2 Initialisation du modèle {#322-model-initialization}

L'initialisation du modèle est effectuée via l'API rknn_init() qui charge le modèle RKNN et crée le contexte d'exécution; c'est la condition préalable de toutes les opérations ultérieures.

rknn_init() prend en charge deux modes de chargement du modèle :

Charger depuis le chemin de fichier : passez la chaîne de chemin de fichier .rknn par le paramètre model avec une taille définie à 0 ; l'exécution lit le fichier modèle lui-même.

Charger depuis la mémoire : lire le fichier .rknn dans la mémoire et passer le pointeur de données via le modèle avec la longueur des données via la taille . Convient aux scénarios où le modèle est préchargé en mémoire, ou déchiffré dans le code d'application après le chiffrement du modèle.

Le paramètre drapeau spécifie les drapeaux d'initialisation (p. ex. la collection de performances d'exécution RKNN_FLAG_COLLECT_PERF_MASK , la mémoire assignée par l'utilisateur RKNN_FLAG_MEM_ALLOC_OUTSIDE ); passe 0 pour l'initialisation par défaut. Le paramètre ext contient des informations d'extension; passez NULL en général.

```text
rknn_context ctx;
int ret = rknn_init(&ctx, "./model.rknn", 0, 0, NULL);
if (ret != RKNN_SUCCESS) {
    printf("rknn_init failed! ret=%d\n", ret);
    goto out;
}
```

Sur RK3588 / RK3576, les cœurs NPU utilisés par le modèle peuvent être spécifiés via rknn_set_core_mask() après initialisation; il doit correspondre à la configuration utilisée lors de la conversion du modèle. Voir la configuration 4.1.2 NPU multi-corres.

### 3.2.3 Préparation des entrées et sorties {#323-inputoutput-preparation}

Après initialisation du modèle, interrogez les attributs d'entrée/sortie du modèle et préparez les données d'entrée en conséquence.

**1. Interroger les attributs entrée/sortie**

Interrogez le nombre et les attributs des tenseurs d'entrée/sortie du modèle via rknn_query() : première requête RKNN_QUERY_IN_OUT_NUM pour les comptages, puis interrogez les attributs de chaque tenseur ( RKNN_QUERY_INPUT_ATTR / RKNN_QUERY_OUTPUT_ATTR ) pour obtenir la forme, le dtype, la mise en page, les paramètres de quantification, etc., qui sont utilisés pour organiser les données d'entrée et les résultats de sortie d'analyse.

```text
// Query the number of inputs and outputs
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));

// Query each input tensor's attributes
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++)
{
    input_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

**2. Préparer et définir les données d'entrée**

Après avoir préprogrammé les données d'entrée (rédimension, conversion de l'espace de couleur, etc.), remplissez la structure rknn_input et passez-la à l'exécution via rknn_inputs_set() :

indice : indice d'entrée.

buf / taille : pointeur de données d'entrée et taille en octets; taille égale le nombre d'éléments multiplié par le nombre d'octets par élément.

type : type de données d'entrée (par exemple RKNN_TENSOR_UINT8 ); si elle diffère du type d'entrée du modèle, l'exécution le convertit automatiquement.

fmt : mise en page des données d'entrée (par exemple RKNN_TENSOR_NHWC ); les entrées 4 dimensions doivent spécifier la bonne disposition, les entrées non 4 dimensions utilisent RKNN_TENSOR_UNDEFINED .

pass_through : si vous voulez sauter le prétraitement interne de l'exécution (normalisation, conversion de type, conversion de la disposition).

```text
rknn_input inputs[io_num.n_input];
memset(inputs, 0, sizeof(inputs));
inputs[0].index = 0;
inputs[0].type = RKNN_TENSOR_UINT8;
inputs[0].fmt = RKNN_TENSOR_NHWC;
inputs[0].size = src_image.size;
inputs[0].buf = src_image.virt_addr;

ret = rknn_inputs_set(ctx, io_num.n_input, inputs);
```

Remarque :

Si mean_values et std_values ont été configurés via rknn.config() pendant la conversion du modèle, l'exécution effectue automatiquement la normalisation pendant l'inférence API générale; aucune manipulation moyenne/std n'est nécessaire dans l'application, ce qui réduit efficacement le temps de déploiement.

L'ordre de canal (RGB / BGR) des données d'entrée doit correspondre à la configuration de formation du modèle. Si quant_img_RGB2BGR a été utilisé pendant la quantification, notez qu'il ne prend pas effet à l'heure de l'inférence; la conversion des canaux est la responsabilité de l'utilisateur.

La préparation des entrées diffère pour l'API à copie zéro : attribuer la mémoire via rknn_create_mem() et la lier avec rknn_set_io_mem() ; la taille de la mémoire, le dtype et la mise en page doivent correspondre strictement aux attributs de tenseur interrogés. Voir 3.1.6 Interface RKNN Runtime Zero-Copy pour plus de détails.

### 3.2.4 Inférence de marche {#324-running-inference}

Après que les entrées sont réglées, lancez l'inférence via rknn_run() . C'est un appel de blocage synchrone : quand il revient, l'inférence courante est complète.

```text
ret = rknn_run(ctx, nullptr);
if (ret < 0) {
    printf("rknn_run failed! ret=%d\n", ret);
    goto out;
}
```

Sur les plateformes multi-core RK3588 / RK3576, définissez le masque de base via rknn_set_core_mask() avant l'inférence (voir Initialisation du modèle 3.2.2). Pour les méthodes de mesure du temps d'inférence (question RKNN_QUERY_PERF_RUN, journaux RKNN_LOG_LEVEL), voir 5.2 Analyse et optimisation des performances.

### 3.2.5 Traitement des produits {#325-output-processing}

Après inférence, récupérer les données de sortie via rknn_outputs_get(), exécuter le post-traitement et appeler rknn_outputs_release() pour libérer la mémoire de sortie après utilisation.

```text
rknn_output outputs[io_num.n_output];
memset(outputs, 0, sizeof(outputs));
outputs[0].want_float = 1;
ret = rknn_outputs_get(ctx, io_num.n_output, outputs, NULL);
if (ret < 0) {
    printf("rknn_outputs_get failed! ret=%d\n", ret);
    goto out;
}

// Post-processing (e.g. argmax for classification, NMS for detection)
post_process(outputs, results);

// Release output memory
rknn_outputs_release(ctx, io_num.n_output, outputs);
```

Remarques lors de la lecture des données de sortie:

Type de données : avec want_float = 1 , l'exécution convertit les sorties en float32 avant de revenir ; avec want_float = 0 , le type de sortie original du modèle est retourné (données quantifiées INT8 pour les modèles quantisés, float16 pour les modèles non quantifiés), et la déquantisation en valeurs flottantes doit être faite avec les paramètres de quantification (échelle / zero_point) des attributs de tenseur interrogés.

Mise en page des données : l'API générale renvoie les sorties dans la mise en page originale du modèle ; les sorties 4 dimensions sont généralement NCHW , qui post-traitement devrait analyser en conséquence.

Libération de mémoire : la mémoire de sortie obtenue via rknn_outputs_get() est attribuée par l'exécution et doit être libérée via rknn_outputs_release() pour éviter les fuites ; l'API à copie zéro lit directement la mémoire liée et n'a pas de telle étape.

### 3.2.6 Générer le code de déploiement C {#326-generating-deployment-c-code}

RKNN-Toolkit2 version 2.0.0 ajoute une nouvelle interface Codegen, qui est utilisée pour générer le code de déploiement du modèle et simplifier la difficulté pour les développeurs de commencer. Codegen est recapsulé en fonction de l'interface de copie zéro de l'ICAP, et le style d'interface est compatible avec la démo dans RKNN_Model_Zoo. Le code de déploiement généré peut être utilisé pour tester directement les performances et vérifier la précision de l'inférence, et les développeurs peuvent également effectuer un développement secondaire basé sur le code généré.

Exemple d'utilisation :

```text
ret = rknn.codegen(output_path='./rknn_app_demo',
          inputs=['../../caffe/mobilenet_v2/dog_224x224.jpg'], overwrite=True)
```

Avant d'appeler l'interface de codegen, vous devez d'abord appeler l'interface rknn.export pour enregistrer le modèle RKNN.

output_path est le répertoire de dossiers de sortie, l'utilisateur peut configurer le nom du répertoire

Les entrées remplissent la liste de chemin de l'entrée du modèle. Il est permis de laisser vide. Le format de fichier valide est jpg/png/npy. Lorsque les fichiers npy sont utilisés comme entrée, les informations de dimension des données npy doivent être cohérentes avec les informations de dimension de l'entrée du modèle.

Lorsque l'écrasement est défini à True, les fichiers du répertoire spécifié par output_path seront écrasés. La valeur par défaut est Faux

Après avoir généré le code de déploiement, veuillez consulter les instructions du document README.md dans le répertoire de génération pour compiler et tester

Si les entrées sont remplies de valeurs valides, après inférence, l'exemple de code de déploiement évaluera la différence entre l'interface CAPI et le simulateur RKNN- Toolkit2. La méthode d'évaluation consiste à comparer la similarité de chaque sortie en cosinus.

Aucune restriction de plate-forme matérielle NPU, le système de carte est nécessaire pour être Linux ou Android

Soutient des modèles quantitatifs et non quantitatifs

{% endraw %}
