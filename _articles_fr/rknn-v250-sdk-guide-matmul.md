---
title: RKNN2 SDK V2.5.0 · API Matmul et la disposition des matrices
description: RKNN2 SDK V2.5.0 · API Matmul et la disposition des matrices · Série complète de guides de développement
excerpt: API Matmul et la disposition des matrices
translation_key: rknn-v250-sdk-guide-matmul
slug: rknn-v250-sdk-guide-matmul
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

**RKNN2 SDK V2.5.0 · 11/22**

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

** API Matmul et la disposition des matrices**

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

## 4. Caractéristiques et extensions avancées {#4-advanced-features-and-extensions}

## 4.1 Caractéristiques avancées du temps d'exécution {#41-advanced-runtime-features}

### 4.1.1 API de multiplication de matrice {#411-matrix-multiplication-api}

L'API Matmul est un ensemble distinct d'API C fourni par Runtime, qui est utilisé pour exécuter des opérations de multiplication de matrices sur le NPU (série RK2118 / RV1103 / série RV1106 ne sont pas encore pris en charge). La multiplication par matrice est une opération importante dans l'algèbre linéaire. L'opération est définie comme suit : C=AB. Lorsque A est une matrice M×K, B est une matrice K×N et C est une matrice M×N.

#### 4.1.1.1 CARACTÉRISTIQUES ET UTILISATION {#4111-features-and-usage}

L'API Matmul est principalement utilisée pour les tâches de calcul des paramètres dans l'apprentissage profond. Par exemple, la multiplication matricielle est largement utilisée pour le calcul dans les principaux modules de la structure du modèle Transformer actuellement largement utilisée (mécanisme d'auto-attention et couches réseau neuronales de flux), de sorte que l'efficacité de la multiplication matricielle est cruciale pour la performance globale des modèles Transformer. L'API Matmul a les caractéristiques suivantes:

Efficace : La couche sous-jacente est mise en œuvre avec RKNPU, offrant les avantages de la haute performance et de la faible consommation d'énergie.

Flexible : Pas besoin de charger un modèle RKNN. Il prend en charge int4, int8 et float16, les trois types de données d'entrée couramment utilisés pour l'informatique bord-face, et fournit une interface d'allocation de mémoire séparée ou un mécanisme pour utiliser la mémoire externe, afin que les utilisateurs puissent gérer et réutiliser la mémoire d'entrée et de sortie des matrices.

#### 4.1.1.2 CHART DE FLUX DE L'API MATUL {#4112-matmul-api-flow-chart}

![Chiffre technique de la source](/assets/images/rknn-v250/sdk-guide/en/p090-vector-929.webp)

Figure 4-1 Le diagramme de flux de l'API Matmul de base

Premièrement, les structures et interfaces de l'API Matmul sont situées dans le fichier d'en-tête rknn_matmul_api.h, qui doit être inclus lors de la compilation du programme du développeur. Le flux de l'utilisation de base de l'API Matmul est montré dans la figure ci-dessus.

L'utilisation de l'API Matmul implique généralement les étapes suivantes :

1. Créer le contexte : définir la structure rknn_matmul_info, qui contient M, K, N, les types de données des matrices d'entrée et de sortie, la mise en page des données utilisées par les matrices d'entrée et de sortie, et d'autres informations ; puis, appeler l'interface rknn_matmul_create pour initialiser le contexte. Après initialisation, obtenir le pointeur de structure rknn_matmul_io_attr, qui contient les informations de tenseur des matrices d'entrée et de sortie.

2. Spécifiez le noyau NPU à exécuter (seulement valide sur les plateformes de puces avec un NPU multi-core) : appelez rknn_matmul_set_core_mask et définissez le masque pour spécifier un certain noyau NPU pour effectuer le calcul. Sur les plateformes puces avec un processeur multi-core, le comportement par défaut lorsque cette interface n'est pas appelée est de sélectionner automatiquement un noyau inactif.

3. Définir les paramètres de quantification des matrices A, B et C : appeler rknn_matmul_set_quant_params pour passer dans la structure rknn_quant_params contenant les valeurs des paramètres de quantification des matrices correspondantes. Le comportement par défaut lorsque cette interface n'est pas appelée est scale=1.0, zero_point=0 pour chaque matrice.

4. Créer une mémoire d'entrée et de sortie : appelez l'interface rknn_create_mem pour créer une mémoire en fonction des tailles des informations de tenseur de matrice d'entrée et de sortie.

5. Remplissez les données d'entrée : remplissez les données des matrices d'entrée A et B selon la forme et le type de données, et définissez les paramètres de quantification avec les valeurs quantifiées.

6. Définir la mémoire d'entrée et de sortie : appeler rknn_matmul_set_io_mem pour enregistrer la matrice d'entrée remplie de données dans le contexte, et la mémoire de sortie est également enregistrée dans le contexte. Outre l'enregistrement des adresses mémoire, cette interface réorganise également les données selon la configuration, de sorte qu'elles doivent être appelées après que les données d'entrée sont remplies ou mises à jour. Ce comportement diffère de celui de l'interface rknn_set_io_mem dans l'API à copie zéro.

7. Exécutez la multiplication de matrice : après la configuration de la mémoire d'entrée et de sortie, appelez rknn_matmul_run pour effectuer la multiplication de matrice.

8. Traiter la sortie : après la multiplication de matrice, lire le résultat de la mémoire de sortie selon la configuration.

9. Détruisez les ressources : après la fin de l'exécution, appelez rknn_destroy_mem et rknn_matmul_destroy pour détruire les ressources de mémoire et de contexte respectivement.

#### 4.1.1.3 UTILISATION AVANCEE DE L'API MATMUL {#4113-advanced-usage-of-matmul-api}

Lors de la création du contexte, l'utilisateur est tenu de définir la structure rknn_matmul_info. rknn_matmul_info représente les informations de spécification utilisées pour effectuer la multiplication de matrices; il contient l'échelle de la multiplication de matrices, ainsi que les types de données et les schémas de données des matrices d'entrée et de sortie. Parmi eux, B_layout et AC_layout sont utilisés pour définir les mises en page de données haute performance. La définition de la structure spécifique est présentée dans le tableau suivant:

Tableau 4-1 Définition de la structure rknn_matmul_info

| État | Type de données | Descriptif |
| --- | --- | --- |
| M | int32_t | Le nombre de lignes de la matrice A |
| K | int32_t | Le nombre de colonnes de la matrice A |

| État | Type de données | Descriptif |
| --- | --- | --- |
| N | int32_t | Nombre de colonnes de la matrice B |
| type | rknn_matmul_type | Les types de données des matrices d'entrée et de sortie : RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32 : indique que les matrices A et B sont de type float16, et la matrice C est de type float32; RKNN_INT8_MM_INT8_TO_INT32 : indique que les matrices A et B sont de type int8, et la matrice C est de type int32; RKNN_INT8_MM_INT8_TO_INT8 : indique que les matrices A, B et C sont de type int8; RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16 : indique que les matrices A, B et C sont de type float16; RKNN_FLOAT16_MM_INT8_TO_FLOAT32 : indique que la matrice A est de type float16, la matrice B est de type int8, et la matrice C est de type float32; RKNN_FLOAT16_MM_INT8_TO_FLOAT16 : indique que la matrice A est de type float16, la matrice B est de type int8, et la matrice C est de type float16; RKNN_FLOAT16_MM_INT4_TO_FLOAT32 : indique que la matrice A est de type float16, la matrice B est de type int4, et la matrice C est de type float32; RKNN_FLOAT16_MM_INT4_TO_FLOAT16 : indique que la matrice A est de type float16, la matrice B est de type int4, et la matrice C est de type float16; RKNN_INT8_MM_INT8_TO_FLOAT32 : indique que les matrices A et B sont de type float8, et la matrice C est de type float32; RKNN_INT4_MM_INT4_TO_INT16 : indique que les matrices A et B sont de type int4, et la matrice C est de type int16; RKNN_INT8_MM_INT4_TO_INT32 : indique que la matrice A est de type int8, la matrice B est de type int4, et la matrice C est de type int32 |
| B_layout | int16_t | La disposition des données de la matrice B. RKNN_MM_LAYOUT_NORM : indique que la matrice B est disposée dans sa forme originale, c'est-à-dire la forme KxN; RKNN_MM_LAYOUT_NATIVE : indique que la matrice B est disposée dans une forme à haute performance; RKNN_MM_LAYOUT_TP_NORM : indique que la matrice B est disposée dans la forme après Transpose, c'est-à-dire la forme NxK |
| B_quant_type | int16_t | Le type de quantification de la matrice B. RKNN_QUANT_TYPE_PER_LAYER_SYM : indique que la matrice B est quantifiée symétriquement de la manière Per-Layer ; RKNN_QUANT_TYPE_PER_LAYER_ASYM : indique que la matrice B est quantifiée asymétriquement de la manière Per-Layer ; RKNN_QUANT_TYPE_PER_CHANNEL_SYM : indique que la matrice B est quantifiée symétriquement de la manière Per-Channel ; RKNN_QUANT_TYPE_PER_CHANNEL_ASYM : indique que la matrice B est quantifiée asymétriquement de la manière Per-Channel ; RKNN_QUANT_TYPE_PER_GROUP_SYM : indique que la matrice B est quantifiée symétriquement de la manière par groupe; RKNN_QUANT_TYPE_PER_GROUP_ASYM : indique que la matrice B est quantifiée asymétriquement de la manière par groupe |

| État | Type de données | Descriptif |
| --- | --- | --- |
| AC_layout | int16_t | La présentation des données des matrices A et C. RKNN_MM_LAYOUT_NORM : indique que les matrices A et C sont disposées dans leurs formes originales ; RKNN_MM_LAYOUT_NATIVE : indique que les matrices A et C sont disposées dans des formes à haute performance ; Pour une description détaillée des mises en page, veuillez vous référer au 4.1.1.4 Mise en page des données à haute performance |
| AC_quant_type | int16_t | Le type de quantification des matrices A et C. RKNN_QUANT_TYPE_PER_LAYER_SYM : indique que les matrices A et C sont quantifiées symétriquement de la manière par-Layer; RKNN_QUANT_TYPE_PER_LAYER_ASYM : indique que les matrices A et C sont quantifiées asymétriquement de la manière par-Layer |
| iommu_domain_id | int32_t | L'index de l'IOMU porte sur le domaine spatial où réside le contexte matriciel. Les espaces d'adresse IOMMU correspondent à des contextes individuels, et chaque espace d'adresse IOMMU est de taille 4GB. Ce paramètre est principalement utilisé lorsque les spécifications des matrices A, B et C sont grandes, et que la mémoire attribuée par le NPU dans un domaine dépasse 4GB et qu'un autre domaine doit être commuté. |
| group_size | int16_t | Le nombre d'éléments dans un groupe. Elle n'entre en vigueur qu'après l'activation de la quantification du groupe. |
| réservé | int8_t[] | Champ réservé |

Parmi eux, la forme originale de la matrice A est MxK, la forme originale de la matrice B est KxN, et la forme originale de la matrice C est MxN.

##### 4.1.1.3.1 Multiplication de matrices avec paramètres de quantification spécifiés {#41131-matrix-multiplication-with-specified-quantization-parameters}

Si les données à haute teneur en bits du produit matriciel doivent être quantifiées en données à faible teneur en bits selon les paramètres de quantification, par exemple, les matrices A et B sont de type int8 et la matrice C est de type int8, les paramètres de quantification des matrices doivent être définis. Les paramètres de quantification sont l'échelle et la zero_point, représentées par la structure rknn_quant_params. Les paramètres de quantification des matrices A et C sont définis par l'interface rknn_matmul_set_quant_params. Après que les paramètres de quantification ont été réglés avec succès, les paramètres de quantification de la matrice B en mode de quantification par canal peuvent être lus via l'interface rknn_matmul_get_quant_params. La définition de la structure de données rknn_quant_params est présentée dans le tableau suivant:

Tableau 4-2 Définition de la structure rknn_quant_params

| État | Type de données | Descriptif |
| --- | --- | --- |
| nom | ombilic, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulbe, le bulet, le bulet, le | Le nom de la matrice |
| Échelle | flotteur* | La première adresse du tableau d'échelle des paramètres de quantification |
| scale_len | int32_t | La longueur du tableau d'échelle des paramètres de quantification |
| zp | int32_t* | La première adresse du paramètre de quantification zero_point tableau |
| zp_len | int32_t | La longueur du paramètre de quantification zero_point tableau |

Matmul supporte trois méthodes de quantification : Per-Layer, Per-Channel et Per-Group, et les différences des paramètres de quantification sont les suivantes :

Méthode par layer : la longueur des tableaux d'échelle et de zp est 1.

Méthode par canal : la longueur des tableaux d'échelle et de zp est N.

Méthode par groupe : la longueur des tableaux d'échelle et de zp est N*K/group_size. Le nombre d'éléments dans chaque groupe est spécifié par group_size, et les éléments du même groupe partagent les mêmes paramètres de quantification. En termes d'ordre de stockage des tableaux de paramètres de quantification, les paramètres de quantification des groupes K/group_size sont stockés en premier, puis les paramètres de quantification N sont stockés.

Chaque méthode de quantification peut être soit la quantisation symétrique, soit la quantisation asymétrique : la quantisation symétrique signifie que zp est tout 0, et la quantisation asymétrique signifie que zp n'est pas tout 0.

##### 4.1.1.3.2 Multiplication matricielle de l'entrée dynamique de forme {#41132-matrix-multiplication-of-dynamic-shape-input}

![Chiffre technique de la source](/assets/images/rknn-v250/sdk-guide/en/p095-vector-973.webp)

Figure 4-2 Processus d'appel de l'API Matmul pour l'entrée de forme dynamique

Le débit de l'utilisation de l'API Matmul pour l'entrée de forme dynamique est montré dans la figure ci-dessus. Les différences entre l'API Matmul de forme dynamique et l'API Matmul de base sont les suivantes :

1. Créer le contexte : configurer le nombre de formes et les formes requises, et définir la structure rknn_matmul_info, qui contient les types de données des matrices d'entrée et de sortie, la mise en page des données utilisées par les matrices d'entrée et de sortie, et d'autres informations. Notez que M, K et N dans le paramètre d'interface Matmul de forme dynamique rknn_matmul_info n'ont pas besoin d'être configurés. Ensuite, appelez l'interface rknn_matmul_create_dynamic_shape pour initialiser le contexte. Après initialisation, obtenez le tableau de structure rknn_matmul_io_attr qui contient les informations de tenseur de matrice d'entrée et de sortie sous toutes les configurations de forme.

2. Créer une mémoire d'entrée et de sortie : d'abord obtenir la taille maximale de tenseur à partir du tableau de structure rknn_matmul_io_attr, puis appeler l'interface rknn_create_mem pour créer de la mémoire en utilisant les tailles maximales de tenseur de matrice d'entrée et de sortie.

3. Définissez la forme d'entrée : en appelant l'interface rknn_matmul_set_dynamic_shape et en passant dans le pointeur rknn_matmul_shape, définissez la forme utilisée dans le processus d'inférence courant.

4. Définir la mémoire d'entrée et de sortie : appeler rknn_matmul_set_io_mem pour enregistrer la matrice d'entrée remplie de données dans le contexte, et la mémoire de sortie est également enregistrée dans le contexte. Le paramètre rknn_tensor_mem passé est la mémoire d'entrée et de sortie de la taille maximale créée précédemment, et le paramètre rknn_matmul_tensor_attr est l'information d'attribut matriciel correspondant à la forme courante.

#### 4.1.1.4 LES DONNÉES DONT LA HAUTE PERFORMANCE {#4114-the-data-layout-for-high-performance}

Puisque le NPU est une architecture matérielle dédiée, lire des données sous des formes originales telles que MxK et KxN n'est pas la plus efficace; de même, écrire la matrice C dans la forme MxN n'est pas la plus efficace non plus. Les utilisateurs peuvent obtenir des performances plus élevées en utilisant des mises en page de données spéciales. Le paramètre AC_layout contrôle si les matrices A et C utilisent la disposition des données haute performance, et le paramètre B_layout contrôle si la matrice B utilise la disposition des données haute performance. Supposons que la forme originale de la matrice A est MxK, que la forme originale de la matrice B est KxN et que la forme originale de la matrice C est MxN. Les schémas de données requis sont les suivants :

1. Si AC_layout=RKNN_MM_LAYOUT_NORM et B_layout=RKNN_MM_LAYOUT_NORM, la forme de la matrice A est [M,K], la forme de la matrice B est [K,N], et la forme de la matrice C est [M,N].

2. Si AC_layout=RKNN_MM_LAYOUT_NATIVE et B_layout=RKNN_MM_LAYOUT_NATIVE, les schémas de données haute performance des matrices A, B et C sous différents types de puces et de données sont indiqués dans le tableau suivant (les résultats de la division dans le tableau sont arrondis, et les pièces supplémentaires sont rembourrées avec 0):

3. La différence entre B_layout=RKNN_MM_LAYOUT_NORM et B_layout=RKNN_MM_LAYOUT_TP_NORM est que dans la première, la matrice B est en forme de [K,N], tandis que dans la seconde, la matrice B est en forme de [N,K]; la seconde offre une meilleure efficacité d'exécution.

Tableau 4-3 Formes haute performance des matrices A, B et C sur chaque plateforme de puce

|  | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| Une forme (int4) | pas encore supporté | pas encore supporté | [K/32,M,32] | [K/32,M,32] |
| Forme B (int4) | pas encore supporté | pas encore supporté | [N/64,K/32,64,32]* | [N/64,K/32,64,32] |
| Forme C (int16) | pas encore supporté | pas encore supporté | [N/8,M,8] | [N/8,M,8] |
| Une forme (int8) | [K/16,M,16] | [K/8,M,8] | [K/16,M,16] | [K/16,M,16] |
| Forme B (int8) | [N/16,K/32,16,32] | [N/16,K/32,16,32] | [N/32,K/32,32,32]* | [N/32,K/32,32,32] |
| Forme C (int32) | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] |
| Une forme (flott16) | [K/8,M,8] | [K/4,M,4] | [K/8,M,8] | [K/8,M,8] |
| Forme B (float16) | [N/8,K/32,8,32] | [N/8,K/16,8,16] | [N/16,K/32,16,32] | [N/16,K/32,16,32] |
| Forme C (float32) | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] |

[!NOT]

Les schémas de données du tableau ci-dessus sont les formes à haute performance pour le cas de « même type » de A et B (c.-à-d., A et B ont le même type de données). RK3576/RV1126B prend en charge les entrées "hétérogéniques", c'est-à-dire que A et B sont autorisés à avoir différents types de données. Dans le cas d'entrée "hétérogénique", la disposition des données de haute performance de B est la même que la forme de B dans le cas du même type correspondant au type de C. Par exemple, si A est de type int4, B est de type float16 et C est de type float32, alors la disposition des données à haute performance de B est [N/16,K/32,16,32]. L'interface rknn_B_normal_layout_to_native_layout offre la fonctionnalité de convertir la forme originale de B en la mise en page haute performance.

Prendre les RK3566/RK3568 La correspondance des éléments de la matrice A, qui est passée de [M,K] à [K/8,M,8], est présentée dans la figure ci-dessous:

![Chiffre technique de la source](/assets/images/rknn-v250/sdk-guide/en/p097-vector-1012.webp)

Figure 4-3 Diagramme de correspondance des éléments de la matrice de type int8 A transformée de [M,K] à [K/8,M,8]

Dans la figure, les données correspondant à l'élément (i,j)-ème de la matrice A sont Di,j; la figure de gauche est une matrice avec forme=[M,K], et chaque petite matrice de la figure de droite a forme=[M,8], K/8 d'entre eux de haut en bas.

Le code exemple pour convertir la matrice A ou C de la forme originale à la forme haute performance est le suivant:

```text
template <typename Ti, typename To>
void norm_layout_to_perf_layout(Ti *src, To *dst, int32_t M, int32_t K, int32_t
subK){
    int outter_size = (int)std::ceil(K * 1.0f / subK);
    for (int i = 0; i < outter_size; i++)
    {
        for (int m = 0; m < M; m++)
        {
           for (int j = 0; j < subK; j++)
           {
               int ki = i * subK + j;
               if (ki >= K)
               {
                 dst[i * M * subK + m * subK + j] = 0;
               }
               else
               {
                 dst[i * M * subK + m * subK + j] = src[m * K + ki];
               }
           }
        }
    }
}
```

En prenant comme exemple la plate-forme RK3566/RK3568 et le type de données int8, la correspondance des éléments de la matrice B transformée de [K,N] à [N/16,K/32,16,32] est indiquée dans la figure ci-dessous:

![Chiffre technique de la source](/assets/images/rknn-v250/sdk-guide/en/p099-vector-1026.webp)

Figure 4-4 Diagramme de correspondance des éléments de la matrice de type int8 B transformée de [K, N] à [N/16, K/32, 16, 32]

Dans la figure, les données correspondant à l'élément (i,j)-ème de la matrice B sont Di,j; la figure de gauche est une matrice avec forme=[K,N], et chaque petit cube de la figure de droite a forme=[K/32,16,32], N/16 d'entre eux de haut en bas.

Le code exemple pour convertir la matrice B de la forme originale à la forme haute performance est le suivant:

```text
template <typename Ti, typename To>
voi norm_layout_to_native_layout(Ti *src, To *dst, int32_t K, int32_t N, int32_t
subN, int32_t subK)
{
    int N_remain = (int)std::ceil(N * 1.0f / subN);
    int K_remain = (int)std::ceil(K * 1.0f / subK);
    for (int i = 0; i < N_remain; i++)
    {
        for (int j = 0; j < K_remain; j++)
        {
           for (int n = 0; n < subN; n++)
           {
               int ni = i * subN + n;
               for (int k = 0; k < subK; k++)
               {
                   int ki = j * subK + k;
                   if (ki < K && ni < N)
                   {
                       dst[((i * K_remain + j) * subN + n) * subK + k] = src[ki * N + ni];
                   }
                   else
                   {
                       dst[((i * K_remain + j) * subN + n) * subK + k] = 0;
                   }
               }
           }
        }
    }
}
```

[!NOT]

Pour l'exemple complet de code d'API Matmul, voir https://github.com/airockchip/rknn-toolkit2/tree/master/rknpu2/examples/rknn_matmul_api_demo.

##### 4.1.1.4.1 Restrictions concernant les spécifications des matrices {#41141-matrix-specification-restrictions}

L'API Matmul est implémentée sur la base de l'architecture matérielle NPU et est soumise aux spécifications matérielles. Il comporte les restrictions suivantes sur les paramètres:

AC_layout et B_layout peuvent être configurés indépendamment. AC_layout et B_layout supportent RKNN_MM_LAYOUT_NORM ou RKNN_MM_LAYOUT_TP_NORM sur toutes les plates-formes matérielles, sauf pour la plate-forme RK3566/RK3568, toutes les autres plates-formes supportent RKNN_MM_LAYOUT_TP_NORM.

L'interface Matmul prend en charge une variété de largeurs de bits de données d'entrée et de sortie. Les combinaisons de types de données matricielles actuellement prises en charge par chaque plateforme sont présentées dans le tableau suivant:

Tableau 4-4 Combinaisons de types de données des matrices A, B et C supportées par l'interface Matmul

| Numéro de série | RK356X | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- |
| 1 | RKNN_INT8_MM_INT8_TO_INT32 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16 |
| 2 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32 |
| 3 |  | RKNN_INT8_MM_INT8_TO_INT32 | RKNN_INT8_MM_INT8_TO_INT32 |
| 4 |  | RKNN_FLOAT16_MM_INT8_TO_FLOAT32 | RKNN_INT8_MM_INT8_TO_FLOAT32 |
| 5 |  | RKNN_FLOAT16_MM_INT4_TO_FLOAT16 | RKNN_INT8_MM_INT8_TO_INT8 |
| 6 |  | RKNN_FLOAT16_MM_INT4_TO_FLOAT32 | RKNN_INT4_MM_INT4_TO_INT16 |
| 7 |  | RKNN_INT8_MM_INT4_TO_INT32 |  |

Lorsque RK356X fait référence à des plateformes telles que RK3562/RK3566/RK3568. Le format flottant float16 suit la norme IEEE-754; pour le format spécifique, veuillez consulter la moitié IEEE-754.

Les restrictions de taille de K et N à Matmul sont les suivantes:

Tableau 4-5 Restrictions de taille de K et N sur chaque plateforme de puce

|  | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| K limite de taille (int4) | pas encore supporté | pas encore supporté | * | 32-alignés |
| K limite de taille (int8) | K &lt;= 10240 et K mod 32 = 0 | K &lt;= 10240 et K mod 32 = 0 | 32-alignés | 32-alignés |
| Limite de calibre K (float16) | K &lt;= 10240 et K mod 32 = 0 | K &lt;= 10240 et K mod 32 = 0 | 32-alignés | 32-alignés |
| Limite de taille de l'azote (int4) | pas encore supporté | pas encore supporté | * | N &lt;= 8192 et N mod 64 = 0 |
| N limite de taille (int8) | N &lt;= 4096 et N mod 16 = 0 | N &lt;= 4096 et N mod 16 = 0 | N &lt;= 4096 et N mod 32 = 0 | N &lt;= 4096 et N mod 32 = 0 |
| N limite de taille (float16) | N &lt;= 4096 et N mod 16 = 0 | N &lt;= 4096 et N mod 16 = 0 | N &lt;= 4096 et N mod 32 = 0 | N &lt;= 4096 et N mod 32 = 0 |

[!NOT]

* indique que les restrictions de taille et d'alignement sont les mêmes que celles de B correspondant au type de données A sur la même plateforme. Par exemple, les restrictions de taille et d'alignement de B pour le type de combinaison RKNN_FLOAT16_MM_INT4_TO_FLOAT32 sont les mêmes que celles de la combinaison RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32.

Pour RK3588:

Lorsque K &gt; 8192, B sera divisé en segments T,

```text
int T = std::ceil(K / 8192);
```

Par exemple : mise en page normale -&gt; mise en page native, K = 20488, N = 4096, T = 3, les données seront divisées en 3 segments,

```text
subN = rknn_matmul_io_attr.B.dims[2];
subK = rknn_matmul_io_attr.B.dims[3];
```

Le processus de transformation de K,N est le suivant:

```text
                     (8196, 4096) (4096 / subN, 8196 / subK, subN, subK)
 (K, N) = (20488, 4096)->(8196, 4096)->(4096 / subN, 8196 / subK, subN, subK)
         normal layout (4096, 4096) (4096 / subN, 4096 / subK, subN, subK)
                   T normal layout T native layout
```

Il est recommandé d'utiliser l'interface rknn_B_normal_layout_to_native_layout pour la conversion directe des données.

Pour RK3576/RV1126B : Lorsque K &gt; 4096, B sera divisé en segments T,

```text
int T = std::ceil(K / 4096);
```

Par exemple : mise en page normale -&gt; mise en page native, K = 10240, N = 2048, T = 3, les données seront divisées en 3 segments,

```text
subN = rknn_matmul_io_attr.B.dims[2];
subK = rknn_matmul_io_attr.B.dims[3];
```

Le processus de transformation de K,N est le suivant:

```text
                        (4096, 2048) (2048 / subN, 4096 / subK, subN, subK)
(K, N) = (10240, 2048) -> (4096, 2048) -> (2048 / subN, 4096 / subK, subN, subK)
        normal layout (2048, 2048) (2048 / subN, 2048 / subK, subN, subK)
                     T normal layout T native layout
```

Il est recommandé d'utiliser l'interface rknn_B_normal_layout_to_native_layout pour la conversion directe des données.

{% endraw %}
