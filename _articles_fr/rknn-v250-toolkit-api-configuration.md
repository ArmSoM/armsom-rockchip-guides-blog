---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — Paramètres de configuration et de quantification du modèle
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-toolkit-api-configuration
slug: rknn-v250-toolkit-api-configuration
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- boîte à outils
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — Paramètres de configuration et de quantification des modèles Exclusivement paramètres, exemples et contraintes de plate-forme
excerpt: RKNN-Toolkit2 Python API V2.5.0 — Paramètres de configuration et de quantification des modèles Exclusivement paramètres, exemples et contraintes de plate-forme
permalink: /fr/articles/rknn-v250-toolkit-api-configuration/
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Portée et source de la plate-forme {#platform-scope-and-source}

Cet article suit le PDF du fournisseur RKNN V2.5.0. Seuls les puces et les interfaces listées dans la source sont en champ d'application. Pour une carte ArmSoM, vérifiez d'abord les versions SoC, NPU, Toolkit/Runtime, SDK/BSP et noyau. Aucune validation matérielle ArmSoM n'a été effectuée; les exemples de sources et les mesures ne sont pas des résultats de test ArmSoM.

## Navigation des séries {#series-navigation}

- [Exigences et cycle de vie de l'objet](/fr/articles/rknn-v250-toolkit-api-requirements-lifecycle/)
- [Paramètres de configuration et de quantification du modèle](/fr/articles/rknn-v250-toolkit-api-configuration/)
- [Plaçage de la Caffe, du TensorFlow, de l'ONNX et du PyTorch](/fr/articles/rknn-v250-toolkit-api-model-loading/)
- [Construction, quantification hybride et exportation](/fr/articles/rknn-v250-toolkit-api-build-quantize-export/)
- [Désorption, enregistrement et inférence de l'opérateur](/fr/articles/rknn-v250-toolkit-api-runtime-inference/)
- [Requêtes d'exactitude, de performance, de mémoire et de périphérique](/fr/articles/rknn-v250-toolkit-api-evaluation-query/)
- [Génération, construction et exécution d'exemples de déploiement C++](/fr/articles/rknn-v250-toolkit-api-cpp-codegen/)

{% raw %}

<!-- source EN p8 unit 39 -->

## 3 API de configuration du modèle {#3-model-configuration-api}

<!-- source EN p8 unit 40 -->

Avant de construire le modèle RKNN, il faut d'abord configurer le modèle via l'interface de configuration.

<!-- source EN p8 unit 41 -->

| API | configuration |
| --- | --- |
| Descriptif | Définir les paramètres de conversion du modèle. |
| Paramètre | mean_values : Les valeurs moyennes de l'entrée. Le format de paramètre est une liste. La liste contient une ou plusieurs sous-listes moyennes. Le modèle multi-entrées correspond à plusieurs sous-listes. La longueur de chaque sous-liste est conforme au nombre de canaux de l'entrée. Par exemple, si le paramètre est [[128,128,128]], cela signifie qu'une entrée soustrait 128 des valeurs des trois canaux. La valeur par défaut est None, signifie que tous les moyens sont zéro. |
| Paramètre | std_values : La valeur normalisée de l'entrée. Le format de paramètre est une liste. La liste contient une ou plusieurs sous-listes de valeurs normalisées. Le modèle multi-entrées correspond à plusieurs sous-listes. La longueur de chaque sous-liste est conforme au nombre de canaux de l'entrée. Par exemple, si le paramètre est [[128,128,128]], il signifie la valeur des trois canaux d'une entrée moins la valeur moyenne et ensuite diviser par 128. La valeur par défaut est None, signifie que toutes les stds sont une. |
| Paramètre | quant_img_RGB2BGR : Indique si l'opération RGB2BGR doit être effectuée en premier lors du chargement de l'image quantifiée. S'il y a plusieurs entrées, les paramètres correspondants pour chaque entrée sont divisés avec ‘, , comme [Vrai, Vrai, Faux]. La valeur par défaut est Faux. Cette configuration est généralement utilisée sur le modèle Caffe. La plupart des formations du modèle Caffe effectueront la conversion RGB2BGR sur l'image de l'ensemble de données d'abord. Pour l'instant, la configuration doit être réglée sur True. De plus, cette configuration n'est valable que pour le format d'image quantifié de jpg/png/bmp. Cette configuration est ignorée lorsque le format npy est lu. Par conséquent, lorsque l'entrée du modèle est BGR, npy doit également être en format BGR. Cette configuration est utilisée uniquement pour lire l'image quantifiée au stade de quantification (interface de construction) ou dans l'analyse quantitative de précision (interface accuracy_analysis), et ne sera pas enregistrée dans le modèle final RKNN. Par conséquent, si l'entrée du modèle est BGR, vous devez vous assurer que les données d'image importées sont également en format BGR avant d'appeler l'inférence de la boîte à outils ou la fonction d'exécution du C-API. |
| Paramètre | quantized_dtype: Type de quantification. Les types actuellement pris en charge sont "w8a8", "w4a16", "w8a16" et "w16a16i_dfp". La valeur par défaut est "w8a8". - w8a8: Le poids est une précision quantitative asymétrique de 8bits, et la valeur d'activation est une précision quantitative asymétrique de 8bits. (RK2118 non supporté) - w4a16: Le poids est une précision quantitative symétrique de 4bits, la valeur d'activation est une précision de 16bits. Les opérations supportées comprennent des convolutions avec des poids "groupe=1" et des poids constants, ainsi que des opérateurs MatMul avec des entrées constantes (que l'outil convertit automatiquement en convolutions équivalentes 1x1) ; d'autres opérateurs ne sont pas supportés. (Seulement RK3576/RV1126B pris en charge) - w8a16 : Le poids est de 8bit de précision quantitative asymétrique, la valeur d'activation est la précision du point flottant 16bit. (Seulement RK3562 supporté) - w16a16i_dfp : Le poids est la précision quantitative dynamique du point fixe 16bit, et la valeur d'activation est la précision quantitative dynamique du point fixe 16bit. (Seulement RV1103/RV1106 supporté) |
| Paramètre | quantized_algorithm : L'algorithme de quantification utilisé pour calculer les paramètres de quantification de chaque couche. Actuellement pris en charge: normal, mmse, kl_divergence et gdq. La valeur par défaut est normale. La caractéristique de l'algorithme de quantification normal est rapide. Les données de quantification recommandées sont généralement de 20 à 100 pièces. avec plus de données, la précision peut ne pas être encore améliorée. L'algorithme de quantification mmse est plus lent en raison de la méthode d'itération violente, mais a généralement une précision supérieure à la normale. Les données de quantification recommandées sont généralement d'environ 20 à 50 pièces. Les utilisateurs peuvent également augmenter ou diminuer la quantité de données en fonction de la durée de la quantification. L'algorithme de quantification kl_divergence prendra plus de temps que la normale, mais sera beaucoup moins que mmse. Dans certains scénarios (lorsque la distribution des fonctionnalités est inégale), de meilleurs effets d'amélioration peuvent être obtenus par -kl_divergence. Les données de quantification recommandées sont généralement d'environ 20 à 100 pièces. L'algorithme de quantification gdq est valable uniquement aux points w4a16 et w8a16, ce qui peut améliorer efficacement la précision du poids des points w4a16 et w8a16. Les données de quantification recommandées sont de plus de 200 pièces. |
| Paramètre | quantized_method : supporte actuellement le calque, le canal ou le groupe{SIZE}. La valeur par défaut est canal. - couche : chaque poids n'a qu'un seul jeu de paramètres de quantification. - canal : chaque canal de poids a son propre ensemble de paramètres de quantification. habituellement, le canal sera plus précis que le calque. - groupe{SIZE} : Sur la base du 'canal', le poids de chaque canal de sortie est subdivisé en plusieurs groupes selon {SIZE} sur le canal d'entrée. chaque groupe a un ensemble de paramètres de quantification. Habituellement, le groupe{SIZE} sera plus précis que le canal. {SIZE} est la valeur multiple de 32 entre 32 et 256, comme 'group32' ou 'group128'. group{SIZE} n'est actuellement valide que lorsque quantized_dtype = w4a16. |
| Paramètre | float_dtype: Utilisé pour spécifier le type de données flottantes dans le cas non quantifié, les types de données actuellement pris en charge sont float16. La valeur par défaut est flot16. |
| Paramètre | optimization_level: Niveau d'optimisation du modèle. La valeur par défaut est 3. En modifiant le niveau d'optimisation du modèle, vous pouvez désactiver certaines ou toutes les règles d'optimisation utilisées dans le processus de conversion du modèle. La valeur par défaut de ce paramètre est 3, et toutes les options d'optimisation sont activées. Lorsque la valeur est 2 ou 1, désactivez certaines options d'optimisation qui peuvent affecter la précision de certains modèles. Éteignez toutes les options d'optimisation lorsque la valeur est 0. |
| Paramètre | target_platform: Spécifiez la plateforme de puce cible sur laquelle repose le modèle RKNN. 'rv1103', 'rv1103b', 'rv1106', 'rv1106b', 'rv1126b', 'rk2118', 'rk3562', 'rk3566', 'rk3568', 'rk3576' et 'rk3588' sont actuellement pris en charge. La signature de la fonction par défaut est None, mais None n'est pas une valeur de configuration valide ; ce paramètre doit être défini lors de l'appel à config. |
| Paramètre | custom_string: Ajoutez des informations de chaîne personnalisées au modèle RKNN, puis pouvez interroger les informations à l'exécution. La valeur par défaut est None. |
| Paramètre | remove_weight: Enlevez les poids pour générer un modèle d'esclave RKNN qui peut partager les poids avec le modèle RKNN pondéré complet pour réduire la consommation de mémoire. La valeur par défaut est Faux. |
| Paramètre | compress_weight : Comprimez les poids du modèle, ce qui peut réduire la taille du modèle RKNN. La valeur par défaut est Faux. |
| Paramètre | single_core_mode : Indique s'il faut produire un seul modèle de noyau, ce qui peut réduire la taille et la consommation de mémoire du modèle RKNN. La valeur par défaut est Faux. Valable uniquement pour RK3588 / RK3576. La valeur par défaut est Faux. |
| Paramètre | model_pruning: Tailler le modèle qui peut réduire la taille et le calcul du modèle RKNN transformé pour les modèles à poids clairs. La valeur par défaut est Faux. |
| Paramètre | op_target: Utilisé pour spécifier la cible de chaque opération (NPU/CPU/GPU etc.), le format est {'op0_output_name':'cpu', 'op1_output_name':'cpu', ...}, ou via op_type, le format est {'op_type':'cpu‘, «op0_output_name»: «cpu»....}, supportant également l'utilisation de mélanges de ces deux types, par exemple: {«op_type»: «cpu‘, «op0_output_name»: «cpu»....}. La valeur par défaut est None. 'op0_output_name' et 'op1_output_name' sont les noms de tenseur de sortie de l'OP correspondant, qui peuvent être obtenus à partir des résultats retournés de la fonction accuracy_analysis. 'cpu' et 'npu' indiquent que la cible d'exécution de l'OP correspondant à ce tenseur est CPU ou NPU. Les options actuellement disponibles sont: 'cpu' / 'npu' / 'gpu' / 'auto', et 'auto' est pour sélectionner automatiquement la cible d'exécution. Grâce à op_type, il est obtenu à partir des résultats retournés de la fonctionnalité accuracy_analysis. Cela peut configurer la cible d'exécution de tous les OP avec ce op_type dans ce modèle, par exemple {'Add':'cpu', 'Expand':'cpu',....}. |
| Paramètre | dynamic_input: Simuler la fonction d'entrée dynamique en fonction de multiples ensembles de formes d'entrée spécifiées par l'utilisateur. le format est [[input0_shapeA, input1_shapeA, ...], [input0_shapeB, input1_shapeB, ...], ...]. La valeur par défaut est None, expérimentale. Par exemple, la forme d'entrée du modèle original est [1,3 224 224] ou [1,3 hauteur, largeur] ou [1,3-1,-1], mais le modèle pour le déploiement doit supporter trois formes d'entrée : [1,3 224 224], [1,3 192 192] et [1,3 160 160], vous pouvez définir dynamic_input=[[[1,3 224 224]], [1,3 192 192]], [[1,3 160 160]]]. Lors de la conversion au modèle RKNN pour l'inférence, les données d'entrée correspondant à la forme doivent être transmises. Remarque : 1. Cette fonction ne peut être activée que lorsque le modèle d'origine prend en charge l'entrée dynamique, sinon une erreur sera signalée. 2. Si la forme d'entrée du modèle original est dynamique, seuls les axes dynamiques peuvent définir des valeurs différentes. |
| Paramètre | quantize_weight: Lorsque 'do_quantization' de rknn.build est Faux, réduire la taille du modèle rknn en quantifiant certains poids. La valeur par défaut est Faux. |
| Paramètre | remove_reshape: Supprimez les entrées et sorties possibles de « Remodeler » dans le modèle pour améliorer les performances du modèle. par défaut, False. Note : L'activation de cette configuration peut modifier la forme des nœuds d'entrée ou de sortie du modèle. Vous devez prêter attention à l'impression des avertissements pendant le processus de conversion, et vous devez également considérer l'impact des changements de forme d'entrée et de sortie lors du déploiement. |
| Paramètre | sparse_infer: Inférence particulièrement marquée sur les modèles déjà sparsifiés pour améliorer les performances. Valable uniquement pour RK3576/RV1126B. par défaut, False. |
| Paramètre | enable_flash_attention : Indique s'il faut activer Flash Attention. par défaut, False. Note : FlashAttention est basé sur l'accélération https://arxiv.org/abs/2307.08691, et une utilisation réduite de la bande passante peut être réalisée par l'implémentation en boucle cache. Toutefois, cela pourrait entraîner une augmentation de la taille du modèle. Veuillez choisir si cette fonctionnalité doit être activée en fonction du scénario et du modèle spécifiques. Pour plus de détails, veuillez consulter la description « exSDPAttention » dans la « Liste des opérateurs de soutien de compilateur RKNN ». |
| Paramètre | auto_hybrid_cos_thresh: Le seuil de distance de cosine dans la quantification hybride automatique pendant la quantisation du modèle. La valeur par défaut est 0,98. |
| Paramètre | auto_hybrid_euc_thresh: Le seuil de distance euclidienne en quantification hybride automatique pendant la quantification du modèle. La valeur par défaut n'est pas valide, ce qui signifie qu'elle n'est pas activée. |
| Paramètre | memory_plan_strategy: Spécifie le schéma d'allocation de mémoire interne lors de la compilation du modèle RKNN, affectant l'utilisation de la mémoire du modèle final pendant l'inférence. Les options incluent -"BestFit, "GreedyBySize", "GreedyByLifetime" et "SlowPeakGrowth". Par défaut, comme "MeilleurFit". BestFit - Toutes les tâches sont triées par leur heure de départ. Si l'heure de début correspond, la tâche avec la plus grande empreinte mémoire est priorisée. Ensuite, les adresses de mémoire des tâches sont attribuées une par une. Parmi les adresses de mémoire attribuées, la tâche trouve le bloc de mémoire libre le plus proche de la tâche actuelle. GreedyBySize - Toutes les tâches sont triées par la taille de mémoire requise. Si la taille de la mémoire est la même, celle avec le temps de départ plus tôt prend la priorité. Alloquer un par un, et trouver la mémoire libre avec la taille la plus proche de la tâche courante dans l'adresse mémoire allouée. GreedyByLifetime - Toutes les tâches sont triées par leur heure de départ. Lorsque l'heure de départ est la même, celle avec une mémoire plus grande est donnée la priorité. Recueillir l'adresse finale de chaque mémoire attribuée comme candidat (y compris l'adresse 0 en plus), trouver l'adresse du candidat avec le plus long cycle de vie et aucun conflit dans le bit bas, et le parcourir en boucle jusqu'à ce que l'allocation soit terminée. SlowPeakGrowth - Toutes les tâches sont triées par heure de début. Lorsque l'heure de départ est la même, celle avec une mémoire plus grande est donnée la priorité. Recueillir l'adresse finale de chaque mémoire attribuée comme candidat (y compris l'adresse 0 en plus), trouver la tâche qui minimise la croissance de la mémoire maximale et l'adresse du candidat sans conflit dans le bit bas, et la traverser en boucle jusqu'à ce que l'allocation soit terminée. |
| Paramètre | compute_order: Spécifie l'ordre topologique du graphique pendant l'inférence RKNN. Ce paramètre affecte l'utilisation de la mémoire interne de certains modèles lors de l'inférence, en particulier des modèles à structures multibranches. Les options comprennent "Largeur d'abord" et "DepthFirst". Par défaut, comme "WidthFirst". |
| Valeur de retour | 0: La configuration a réussi. Rélève ValueError si la configuration est invalide. |

<!-- source EN p11 unit 45 -->

Le code de l'échantillon est le suivant:

<!-- source EN p11 unit 46 -->

```python
# model config
rknn.config(mean_values=[[103.94, 116.78, 123.68]],
           std_values=[[58.82, 58.82, 58.82]],
           quant_img_RGB2BGR=True,
           target_platform='rk3566')
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Notes rédactionnelles : Les journaux d'exemples montrent encore SDK 1.5.2 et restent des exemples historiques, et non des mesures V2.5.0. La cellule Ubuntu20.04 Python diffère (chinois 3.8/3.9; anglais 3.8/3.8, également différent pour Debian11) ; la section ARM64 étiquette toujours Debian x64. Les valeurs de source sont conservées; vérifier le paquet d'installation réel. V2.5.0 ajoute le chapitre C++ codegen et raffine les stratégies de quantification et de mémoire ; les paramètres plus anciens n'ont pas remplacé la nouvelle source.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
