---
title: RKNN2 SDK V2.5.0 · Analyse de performance et optimisation du réseau
description: RKNN2 SDK V2.5.0 · Analyse de performance et optimisation du réseau · Série complète de guides de développement
excerpt: Analyse des performances et optimisation du réseau
translation_key: rknn-v250-sdk-guide-performance
slug: rknn-v250-sdk-guide-performance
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

**RKNN2 SDK V2.5.0 · 20/22**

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

** Analyse du rendement et optimisation du réseau**

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 5.2 Analyse et optimisation du rendement {#52-performance-analysis-and-optimization}

Lors du déploiement d'un modèle, après avoir obtenu les résultats correctement, les utilisateurs auront d'autres besoins d'optimisation des performances. Cette section décrit comment adapter le modèle à la perspective du flux d'optimisation complet des performances du modèle. Il décrit ensuite les opérations les plus couramment utilisées par les utilisateurs : analyse des performances du modèle, optimisation au niveau des graphiques et optimisation au niveau des opérateurs. Le débit d'optimisation complet est représenté par la figure suivante:

![Figure 5-2 Débit d'optimisation des performances du modèle](/assets/localized/figures/en/d1af845bc2adbdbbbddd.webp)

Figure 5-2 Débit d'optimisation des performances du modèle

### 5.2.1 Processus d'analyse de l'optimisation des performances du modèle {#521-process-of-model-performance-optimization-analysis}

#### 5.2.1.1 CONTRÔLE DE L'ENVIRONNEMENT RUNTIME {#5211-checking-the-runtime-environment}

Au début de toute analyse de performance et optimisation, il faudrait d'abord établir le niveau de référence de l'environnement d'essai. Ce n'est que lorsque les valeurs de référence sont identiques que les données de performance mesurées sont significatives. Par exemple, la performance d'inférence du même modèle testé sans fréquences fixes fluctue considérablement, de sorte que la consommation de temps d'un lot d'essais ne peut être considérée comme le temps moyen à un seul cadre.

Plusieurs aspects doivent être pris en compte lors de la requête et de la mise en place des conditions et de la configuration de l'environnement d'essai:

Interroger et régler les fréquences du CPU, du DDR et du NPU

La fréquence fixe affecte directement la vitesse d'exécution; plus la fréquence est élevée, plus les performances sont bonnes. La relation entre les changements de fréquence et l'amélioration des performances n'est pas linéaire. L'augmentation de la fréquence augmente relativement la consommation d'énergie. Se référer au lien suivant pour les commandes de fréquence fixe : https://github.com/airockchip/rknn_model_zoo/blob/main/scaling_frequency.sh

Vous pouvez aussi utiliser la commande suivante pour définir le mode de performance :

```text
echo performance | tee $(find /sys/ -name *governor) /dev/null || true
```

- Vérification de la version du pilote du noyau NPU

Les éléments d'optimisation des performances de certaines fonctionnalités ou opérateurs sont liés à la version du pilote du noyau, et les versions du pilote du noyau plus récent peuvent appliquer les dernières implémentations sous-jacentes d'optimisation. Par conséquent, veuillez vérifier si une version pilote du noyau relativement récente est utilisée. Actuellement, il est recommandé de mettre à jour une version plus tard que le 0.9.2. Cette étape n'est pas une mise à jour obligatoire.

Les commandes pour la vérification de la version du pilote du noyau sont les suivantes:

```text
cat /sys/kernel/debug/rknpu/version # for RK3566/RK3568/RK3588/RK3562/RK3576
cat /proc/rknpu/version # for RV1106 series/RV1103 series/RV1126B
```

- Vérification de la charge NPU

La charge NPU est le pourcentage de temps que le NPU consacre à l'exécution des tâches dans une unité de temps. La charge reflète l'activité du NPU. Si la charge demandée est faible, elle indique que le NPU attend les soumissions de tâches plus longtemps, et il est nécessaire de vérifier le temps consommé par les copies d'entrée/sortie de données, l'optimisation du prétraitement et du post-traitement dans l'application, etc. Sinon, utilisez une approche de traitement multifils dans l'application pour augmenter la charge NPU.

Notez également que la charge NPU ne représente pas l'utilisation réelle de MAC. L'utilisation de MAC reflète l'efficacité d'exécution des tâches d'exécution dans les unités matérielles NPU.

Les commandes pour la requête de la charge NPU sont les suivantes:

```text
cat /sys/kernel/debug/rknpu/load
# or
cat /proc/debug/rknpu/load
```

#### 5.2.1.2 ANALYSE DU DÉPLOIEMENT {#5212-deployment-time-analysis}

Le processus de déploiement complet peut être divisé en trois aspects en termes de consommation de temps : temps d'application utilisateur, temps de copie des données entrées-sorties et temps d'inférence du modèle. L'analyse de la répartition du temps de chaque étape peut aider à identifier les priorités d'optimisation. La consommation de temps de ces étapes peut être mesurée par l'horodatage dans l'application.

Temps de demande de l'utilisateur :

Le temps d'application de l'utilisateur se réfère principalement au temps non-NPU pendant le processus d'inférence. Généralement, il comprend le pré-traitement, le post-traitement et le temps d'exécution du code logique. Les utilisateurs ont le contrôle total sur cette partie. Si le temps d'application est significativement élevé en proportion du temps global, outre l'optimisation et la simplification du code, l'utilisateur peut essayer d'accélérer certaines opérations à l'aide de matériel dédié.

Par exemple, les opérations de multiplication matricielle et d'ajout peuvent être accélérées en utilisant l'API Matmul pour invoquer le calcul assisté par NPU. De même, les opérations de mise à l'échelle d'images peuvent être accélérées en invoquant les interfaces de RGA.

Temps de copie entrée-sortie:

Lorsque vous utilisez l'API générale, il y a un temps de copie entre la mémoire entrée/sortie et la mémoire NPU. Cette fois-ci, vous pouvez imprimer l'API générale. Le temps de copie dépend de la performance du DDR et du CPU. Lorsque les données d'entrée-sortie sont petites, le temps de copie est faible. Cependant, lorsque les données sont grandes, il est temps ne peut pas être ignoré. Il est donc recommandé d'utiliser des API à copie zéro.

Lorsque vous utilisez des API à copie zéro, la mémoire entrée-sortie est directement accessible par le NPU. Pour une utilisation détaillée des interfaces à copie zéro, veuillez consulter l'interface RKNN Runtime Zero-Copy.

Temps d'inférence:

Le temps que consomme le NPU pour l'inférence est influencé par des facteurs tels que la taille du modèle et la version de l'optimisation du compilateur. Le temps de raisonnement de l'impression LOG de RKNN est différent à différents niveaux RKNN_LOG_LEVEL parce que l'impression LOG prend un certain temps.

En général, lorsque vous regardez le temps nécessaire pour l'inférence d'une image unique, le niveau LOG est fixé à 1, et la moyenne est prise après avoir exécuté plusieurs fois.

### 5.2.2 Analyse du rendement {#522-performance-analysis}

#### 5.2.2.1 OBTENIR DES RENSEIGNEMENTS PROFILS {#5221-obtain-profile-information}

Lorsque vous devez connaître la consommation de temps couche par couche de l'inférence du modèle, vous pouvez saisir la commande suivante avant d'exécuter le programme pour imprimer des informations détaillées :

```text
export RKNN_LOG_LEVEL=4
./run_rknn_test ./test.rknn ./input.jpg
```

Si elle est sur la plate-forme Android, vous pouvez obtenir des journaux détaillés par l'intermédiaire de la commande logcat après avoir exécuté.

Si vous utilisez rknn-toolkit2, vous pouvez utiliser la méthode suivante pour obtenir la consommation de temps de chaque couche:

```text
rknn.init_runtime(target=platform, perf_debug=True)
rknn.eval_perf()
```

Les renseignements sur le rapport d'analyse du rendement sont les suivants (seules les parties liées au rendement sont extraites)

![Figure 5-3 Rapport d'analyse des résultats](/assets/images/rknn-v250/sdk-guide/en/p164-figure-01.webp)

Figure 5-3 Rapport d'analyse des résultats

![Figure 5-4 Rapport d'analyse des résultats](/assets/images/rknn-v250/sdk-guide/en/p164-figure-02.webp)

Figure 5-4 Rapport d'analyse des résultats

Vous pouvez rapidement localiser les informations souhaitées à partir du profil de performance global et du profil de performance couche par couche, et formuler des stratégies d'optimisation ultérieures avec différents axes basés sur les données. Après avoir obtenu le profil, vous pouvez effectuer les analyses suivantes : analyser la consommation de temps couche par couche pour trouver les opérateurs très longs; analyser l'impact des opérateurs non-NPU; analyser les goulets d'étranglement de performance des opérateurs NPU. Ces questions sont examinées en détail ci-après.

#### 5.2.2.2 ANALYSE DE LA PAYE DE CONSUMATION DU TEMPS PAR LA PAYER {#5222-analyzing-the-time-consuming-layer-by-layer}

Comme le montre la figure ci-dessous, vous pouvez trouver les opérateurs très longs à partir de la colonne Temps et les optimiser en premier. Vous pouvez également regarder la colonne Type d'op pour savoir si les opérateurs très longs appartiennent au même type d'op, de sorte qu'ils peuvent être optimisés uniformément.

![Figure 5-5 Analyse des performances des opérateurs très longs](/assets/images/rknn-v250/sdk-guide/en/p164-figure-03.webp)

Figure 5-5 Analyse des performances des opérateurs très longs

Il est à noter qu'un opérateur très long n'est pas nécessairement un opérateur inefficace. Certains opérateurs consomment une grande quantité de puissance de calcul. Lorsque l'utilisation de la MAC d'un opérateur très long est très élevée, vous devriez déterminer si la taille/l'échelle de cet opérateur peut être réduite pour diminuer la consommation de temps. Cependant, lorsque des opérateurs très consommateurs de temps et très peu utilisés apparaissent, ces opérateurs sont au centre de l'optimisation.

#### 5.2.2.3 ANALYSE L'IMPACT DES OPÉRATEURS DE CPU {#5223-analyze-the-impact-of-cpu-operators}

Comme le montre la figure ci-dessous, vous pouvez voir que certains opérateurs très longs fonctionnent sur le CPU. La conversion de ces opérateurs CPU pour fonctionner sur le NPU peut grandement atténuer l'impact de leur consommation de temps élevée. De manière générale, la plupart des problèmes d'optimisation des performances des utilisateurs sont résolus après la conversion des opérateurs CPU en NPU. Par conséquent, porter une attention particulière à la consommation de temps des opérateurs de CPU.

![Figure 5-6 Analyse des performances de l'opérateur du processeur](/assets/images/rknn-v250/sdk-guide/en/p165-figure-01.webp)

Figure 5-6 Analyse des performances de l'opérateur du processeur

De façon générale, il y a plusieurs raisons pour lesquelles un opérateur fonctionne sur un non-PU :

La taille de l'opérateur dépasse la limite (vérifiez la taille de l'opérateur dans le document OpList)

L'opérateur ne supporte pas encore l'exécution sur le NPU (vérifiez si OpList supporte cet opérateur ; vous pouvez soumettre un problème sur le projet Github)

Les limitations matérielles du NPU le rendent non pris en charge (vérifiez si l'algorithme peut être remplacé de façon équivalente par une autre implémentation prise en charge par le NPU)

#### 5.2.2.4 ANALYSE DES BOTTES DE PERFORMANCE DE L'OPÉRATEUR DU NPU {#5224-analysis-of-npu-operator-performance-bottlenecks}

Lorsque vous considérez la consommation de temps élevée des opérateurs NPU, vous pouvez utiliser les trois colonnes DDR Cycles/NPU Cycles/Total Cycles pour déterminer si le goulot d'étranglement théorique de la consommation de temps de l'opérateur est un goulot d'étranglement de bande passante ou un goulot d'étranglement de puissance de calcul. Les cycles de DDR ici sont des données converties en fonction de la fréquence NPU, se référant au nombre de cycles requis, à la fréquence NPU, pour que l'opérateur de cette couche puisse lire et écrire des données, de sorte qu'il peut être directement comparé aux cycles NPU.

Comme le montre la figure ci-dessous:

![Figure 5-7 Analyse des goulots d'étranglement de l'opérateur du NPU](/assets/images/rknn-v250/sdk-guide/en/p166-figure-01.webp)

Figure 5-7 Analyse des goulots d'étranglement de l'opérateur du NPU

Lorsque les cycles de DDR du troisième calque sont beaucoup plus grands que les cycles NPU, cela signifie que le nombre de cycles que ce calque dépense la lecture et l'écriture des données est beaucoup plus grand que le nombre de cycles nécessaires pour l'opération, donc le goulot d'étranglement de ce Conv vient de bande passante.

Lorsque les cycles de DDR de la douzième couche sont beaucoup plus petits que les cycles NPU, cela signifie que le nombre de cycles que cette couche dépense lecture et écriture des données est beaucoup moins que le nombre de cycles nécessaires pour l'opération, donc le goulot d'étranglement de ce Conv vient de la puissance informatique.

Actuellement, la colonne Cycles NPU affiche principalement les Cycles requis par Conv; d'autres types d'opérateurs seront progressivement ajoutés plus tard.

### 5.2.3 Accélération quantitative {#523-quantitative-acceleration}

La quantification peut réduire considérablement le montant de calcul du modèle et économiser la consommation de bande passante. Par contre, la puissance de calcul INT8 du NPU est beaucoup plus grande que celle du FP16, de sorte que la quantification peut améliorer considérablement la vitesse de fonctionnement du modèle. Nous recommandons d'utiliser le déploiement de modèles quantitatifs. Pour plus de détails sur la façon d'utiliser la quantification du modèle, voir Introduction à la quantification.

### 5.2.4 Optimisation des graphiques {#524-graph-optimization}

L'optimisation graphique du modèle est la façon la plus facile de coordonner et d'optimiser le modèle dans une perspective globale. Après avoir analysé les opérateurs ou les sous-graphes qui prennent une forte proportion de temps, nous pouvons transformer le graphique de plusieurs façons différentes pour atteindre l'optimisation. L'optimisation des graphiques vise principalement à sauver les opérateurs redondants, à convertir les OP non NPU en NPU et à transformer les opérateurs à haute efficacité orientés vers le matériel. Ces objectifs peuvent parfois être contradictoires. Par exemple, pour convertir l'OP non NPU en NPU, il peut être nécessaire de recourir à quelques opérateurs supplémentaires. Cela peut sembler violer l'objectif de sauver les opérateurs redondants, mais l'amélioration globale de la performance de l'inférence est bénéfique.

Dans la chaîne d'outils RKNN-Toolkit2, la pile logicielle effectue déjà une optimisation graphique dans une certaine mesure pendant le processus de conversion du modèle. Cependant, ce processus n'est pas omnipotent et parfait. Certains scénarios qui n'ont pas été examinés auront encore des opérations redondantes. Les utilisateurs peuvent effectuer une optimisation graphique préventive basée sur certaines des idées introduites dans cette section. Ce qui suit n'est qu'une introduction à chaque méthode d'optimisation. Il n'est pas obligatoire et doit être utilisé de manière flexible dans les scénarios réels.

#### 5.2.4.1 CONVERT NON-NPU OP TO NPU OP {#5241-convert-non-npu-op-to-npu-op}

Pour les opérations non NPU, certaines transformations graphiques équivalentes peuvent être faites pour les remplacer par des opérateurs supportés par le NPU, de manière à atteindre l'objectif d'optimisation de leur conversion en NPU.

Par exemple, dans la figure ci-dessous, en prenant le modèle shufflenetv2_0.5 comme exemple, l'opération de shuffle de canal dans elle est remplacée par une convolution approximative. Les valeurs de poids sont 0/1, ce qui peut avoir pour effet de réorganiser les données. Si les opérations de Transposition et de Reformage ne peuvent pas être mises en œuvre sur le NPU, ces opérateurs peuvent être regroupés en un opérateur Conv pour réaliser la réorganisation des données.

![Figure 5-8 Réarrangement de la convolution](/assets/images/rknn-v250/sdk-guide/en/p167-figure-01.webp)

Figure 5-8 Réarrangement de la convolution

#### 5.2.4.2 UTILISATION DES CARACTÉRISTIQUES DE L'AIDE AU FEU POUR LA CONCEPTION DU RÉSEAU OU DE L'OPTIMISATION DES GRAPHIQUES {#5242-use-hardware-fuse-feature-to-design-network-or-graph-optimization}

Le NPU prend en charge la fusion de certaines combinaisons d'opérateurs. Le débit de fonctionnement de certains opérateurs peut être ajusté de manière appropriée pour s'adapter aux règles de fusion NPU et obtenir l'optimisation de la fusion de l'opérateur.

Bien que la pile logicielle RKNN effectue un certain degré d'optimisation graphique, elle ne peut pas couvrir entièrement toutes les situations. Dans certains cas particuliers, il peut y avoir des structures graphiques qui pourraient théoriquement être fusionnées et simplifiées, mais que l'optimisation finale du graphique ne parvient pas à fusionner. Les utilisateurs peuvent ajuster manuellement l'algorithme pour résoudre rapidement ce problème d'optimisation.

Par exemple, dans la figure ci-dessous, sans changer la justesse du calcul, en ajustant l'ordre des opérateurs Transpose et Clip, Conv et Clip sont fusionnés dans l'opération, améliorant ainsi les performances.

![Figure 5-9 Optimisation/fusion du graphique de l'opérateur](/assets/images/rknn-v250/sdk-guide/en/p168-figure-01.webp)

Figure 5-9 Optimisation/fusion du graphique de l'opérateur

Conception avec les règles de fusion. Les règles de fusion sont les suivantes:

| Règles de fusion soutenues | Règles de fusion soutenues par des plans futurs |
| --- | --- |
| Conv+Relu | Activation+Add(Mul) |
| Conv+PRelu(LeakyRelu) | Ajouter(Mul)+Activation |
| Conv+Clip | Conv+Mul |
| Conv+Sigmoïde(Tanh/Elu/Silu...) | Conv+Activation+Mul |
| Conv+Ajouter | Conv.+Activation+Palcissement |
| Conv+Activation+Ajouter | Conv+Activation+Add(Mul)+Palcissement |

#### 5.2.4.3 TRANSFORMATION DES SOUS-GRAPHIQUES {#5243-subgraph-transformation}

Lors de l'analyse d'une région graphique, la conception de l'algorithme pour la mise en œuvre d'un certain comportement poursuit parfois la clarté de l'expression sans tenir compte de l'impact de performance sur le déploiement réel, qui produit facilement des structures graphe complexes et redondantes. Grâce à l'équivalence algorithmique, le sous-graphe d'une région donnée peut être converti en un seul OP, réduisant les étapes de calcul de l'opérateur et réalisant le but d'optimisation.

Par exemple, la figure ci-dessous montre la transformation du graphique équivalent de Yolov5-nano, qui consolide plusieurs extractions complexes de données Slice en un Conv, formant un nouveau Conv et simplifiant grandement la structure du graphique.

Source de la solution: https://github.com/ultralytics/yolov5/issues/4825

![Figure 5-10 Transformation du graphique équivalent opérateur](/assets/images/rknn-v250/sdk-guide/en/p169-figure-01.webp)

Figure 5-10 Transformation du graphique équivalent opérateur

#### 5.2.4.4 "COMBINAGE DE TERMES SIMILAIRES" ET "EXTRAITANT DES FACTEURS COMMUNS" {#5244-combining-similar-terms-and-extracting-common-factors}

Lorsque certains opérateurs sont calculés plusieurs fois par succession, ils peuvent être simplifiés et fusionnés en un même opérateur, comme Reformage, Transpose, Slice, certains Add/Mul/Sub/Div, etc.

Par exemple, dans la figure ci-dessous, des opérateurs similaires peuvent être fusionnés en ajustant simplement l'ordre du graphique.

![Figure 5-11 Consolidation de termes similaires par l'opérateur](/assets/images/rknn-v250/sdk-guide/en/p169-figure-02.webp)

Figure 5-11 Consolidation de termes similaires par l'opérateur

Certaines structures graphiques ont des parties communes avec des opérations de même type qui peuvent être réordonnées et extraites en une seule opération.

Par exemple, dans la figure ci-dessous, en ajustant l'ordre de l'opérateur, les opérateurs répétitifs du même type peuvent être extraits séparément de sorte que l'opération ne soit exécutée qu'une seule fois.

![Figure 5-12 Fusion d'opérateurs répétitifs](/assets/images/rknn-v250/sdk-guide/en/p170-figure-01.webp)

Figure 5-12 Fusion d'opérateurs répétitifs

### 5.2.5 Optimisation du niveau de l'opérateur {#525-operator-level-optimization}

L'optimisation au niveau de l'opérateur d'un modèle est une optimisation à grain fin hautement ciblée, impliquant la conception de transformation spécifique de certains opérateurs pour améliorer encore les performances. L'optimisation des opérateurs est principalement liée à la conception de taille ciblée de l'opérateur, de sorte que les opérateurs fonctionnent aux spécifications de taille avec la plus grande efficacité de mise en œuvre matérielle. Par exemple, pour certains opérateurs de taille et d'échelle similaires, la consommation de temps de fonctionnement des opérations alignées et non alignées peut varier considérablement. La raison de la différence est que le matériel nécessite des opérations redondantes supplémentaires pour garantir l'exactitude de certains opérateurs de tailles non alignées. Par conséquent, la conception de la taille des opérateurs peut également avoir un impact important sur les performances du modèle. Les utilisateurs peuvent effectuer l'optimisation de l'opérateur à l'avance selon les idées suivantes.

#### 5.2.5.1 DESIGN DE TAILLE D'OP FRIENDE (NOT MANDATAIRE) {#5251-ddr-friendly-op-size-design-not-mandatory}

Sous certaines tailles alignées, en plus de l'efficacité supérieure du calcul NPU, la lecture et l'écriture au DDR est également plus amicale. Dans les mêmes conditions de bande passante, la lecture et l'écriture plus conviviales améliorent l'efficacité de la bande passante du DDR, ce qui améliore les performances. Voici quelques règles de taille qui sont plus conviviales pour la lecture et l'écriture de DDR. Ces règles ne sont pas obligatoires.

Canal aligné sur le montant d'alignement

Les tableaux d'alignement sont présentés ci-après :

Tableau 5-1 RK3566/RK3568

|  | Conv. |  | Conv. de profondeur | Autres programmes |
| --- | --- | --- | --- | --- |
| Dtype | Voie d'entrée | Canal de sortie | Canal de sortie &amp; d'entrée | Canal de sortie &amp; d'entrée |
| Int8 | 32 | 16 | 32 | 8 |
| Int16 | 16 | 8 | 16 | 4 |

|  | Conv. |  | Conv. de profondeur | Autres programmes |
| --- | --- | --- | --- | --- |
| Flotte 16 | 16 | 8 | 16 | 4 |
| BFloat16 | 16 | 8 | 16 | 4 |

Tableau 5-2 RK3588/RK3576/RV1126B

|  | Conv. |  | Conv. de profondeur | Autres programmes |
| --- | --- | --- | --- | --- |
| Dtype | Voie d'entrée | Canal de sortie | Canal de sortie &amp; d'entrée | Canal de sortie &amp; d'entrée |
| Int8 | 32 | 32 | 64 | 16 |
| Int16 | 32 | 16 | 32 | 8 |
| Flotte 16 | 32 | 16 | 32 | 8 |
| BFloat16 | 32 | 16 | 32 | 8 |
| TFloat32 | 16 | 16 | 16 | 4 |

Tableau 5-3 RV1106/RV1103

|  | Conv. |  | Conv. de profondeur | Autres programmes |
| --- | --- | --- | --- | --- |
| Dtype | Voie d'entrée | Canal de sortie | Canal de sortie &amp; d'entrée | Canal de sortie &amp; d'entrée |
| Int8 | 32 | 16 | 32 | 16 |
| Int16 | 16 | 16 | 16 | 8 |

Tableau 5-4 RK3562

|  | Conv. |  | Conv. de profondeur | Autres programmes |
| --- | --- | --- | --- | --- |
| Dtype | Voie d'entrée | Canal de sortie | Canal de sortie &amp; d'entrée | Canal de sortie &amp; d'entrée |
| Int8 | 32 | 16 | 32 | 16 |
| Int16 | 32 | 8 | 16 | 8 |
| Flotte 16 | 32 | 8 | 16 | 8 |
| BFloat16 | 32 | 8 | 16 | 8 |
| TFloat32 | 16 | 8 | 8 | 4 |

4 alignée en hauteur * Largeur &gt; 1

Pour les opérateurs de même échelle, une taille avec une largeur plus grande et une hauteur plus petite est plus conviviale pour la lecture et l'écriture de DDR. Comme le montre la figure ci-dessous, l'efficacité de convolution de la figure droite est supérieure à celle de la figure gauche.

![Figure 5-13 Comparaison des convolutions de la même spécification](/assets/images/rknn-v250/sdk-guide/en/p172-figure-01.webp)

Figure 5-13 Comparaison des convolutions de la même spécification

#### 5.2.5.2 DESIGNATION DE L'OPÉRATEUR DE HAUTE UTILISATION {#5252-design-of-high-utilization-operator}

Afin d'améliorer l'utilisation globale de la puissance de calcul dans la conception des modèles, il est généralement nécessaire d'éviter les opérateurs inefficaces et de sélectionner des modèles de taille d'opérateur qui sont faciles à obtenir une utilisation plus élevée. Dans les chapitres suivants, nous allons énumérer certains opérateurs inefficaces qui peuvent être évités autant que possible et discuter de la relation entre la taille de convolution et l'utilisation.

Éviter les opérateurs inefficaces

Essayez de réduire les trois types d'opérateurs suivants dans le modèle

Tableau 5-5 Trois types d'opérateurs inefficaces

| Transfert de données | Transformation de la taille | Fonction d'activation non-relu |
| --- | --- | --- |
| Transpose | Redimensionner | Sigmoïde |
| Remodeler | Tuile | Tanh |
| Séparer | Mise en commun | Plus doux |
| Concat | Pad | Swish dur |

Relation entre la taille de la convolution et l'utilisation

Comme la puissance et la bande passante du calcul influeront sur la performance de la convolution, l'utilisation de la MAC est souvent utilisée pour illustrer l'étendue de la puissance du calcul matériel lors de l'évaluation des performances.

La relation entre la taille et l'utilisation de la convolution est discutée ici comme une aide de référence de performance pour les utilisateurs à concevoir des modèles. Voici une référence brute fondée sur des données empiriques :

Notes sur les noms suivants: KH (hauteur du noyau), KW (largeur du noyau), KC (canal du noyau), type_bytes (largeur du poids du bits divisé par 8), Ksize (KW ou KH), Kstride (l'étrier dans la direction KW ou KH)

Lorsque le canal d'entrée et de sortie convolutionnelle Tensor satisfait aux exigences d'alignement (voir l'alignement des données du tableau en 8.4.1), le taux d'utilisation est plus élevé.

Lorsque le canal de l'entrée Tensor est &lt; 256, le taux d'utilisation est relativement élevé. Lorsque le canal est &gt; 512, le taux d'utilisation diminuera progressivement à mesure que le canal augmentera.

En termes de poids, le taux d'utilisation est relativement élevé lorsque KH* KW * KC * type_bytes &lt; 6K Bytes. L'utilisation diminuera considérablement lorsqu'elle dépassera une certaine taille.

Plus le rapport Ksize/Kstride est élevé, plus le taux d'utilisation est élevé. Par exemple (Ksize=3, Kstride=1 est mieux que Ksize=2, Kstride=1)

Le taux d'utilisation diminue lorsque la hauteur * Largeur de la sortie Tensor &lt; 16.

Plus la chaîne de la sortie Tensor est grande, plus le taux d'utilisation est élevé.

La discussion ci-dessus ne porte que sur les facteurs qui influent sur l'utilisation en raison de la taille indépendante. L'utilisation réelle de la MAC, illustrée par la convolution dans le modèle de déploiement réel, est le résultat d'une combinaison de nombreux facteurs.

#### 5.2.5.3 FUSION DU SOUS-GRAPHIQUE {#5253-subgraph-fusion}

La pile logicielle RKNN correspond à certaines relations graphiques spécifiques en opérateurs personnalisés, comme le montre la figure ci-dessous. S'ils ne sont pas fusionnés dans les opérateurs correspondants, vous pouvez vérifier si les relations de connexion sont différentes, ce qui n'a pas de correspondance.

![Figure 5-14 Fusion du sous-graphe Glu](/assets/images/rknn-v250/sdk-guide/en/p173-figure-01.webp)

Figure 5-14 Fusion du sous-graphe Glu

![Figure 5-15 Fusion du sous-graphe LayerNorm](/assets/images/rknn-v250/sdk-guide/en/p174-figure-01.webp)

Figure 5-15 Fusion du sous-graphe LayerNorm

Les règles de fusion sous-graphique actuellement prises en charge sont les suivantes:

Séparer + Sigmoïde + Mul -&gt; GLU

RéduireMean + Sub + Pow + RéduireMean + Ajouter + Pétrole + Div (+ Mul + Ajouter) -&gt; LayerNorm

{% endraw %}
