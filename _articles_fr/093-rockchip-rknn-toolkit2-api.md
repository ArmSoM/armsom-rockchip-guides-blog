---
title: 'Référence de l''API RKNN-Toolkit2 : Configuration, conversion, quantification et inférence'
description: Référence complète V2.3.2 pour les dépendances framework, tous les paramètres API Toolkit2, quantification hybride, précision/performance/évaluation de mémoire et opérateurs personnalisés.
translation_key: 093-rockchip-rknn-toolkit2-api
slug: 093-rockchip-rknn-toolkit2-api
lang: fr
date: '2026-10-22'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- Rockchip
- RKNN
- Boîte à outils2
- RK3588
- RK3576
keywords: ArmSoM Rockchip RKNN Toolkit2 Python API quantisation
excerpt: Référence complète V2.3.2 pour les dépendances framework, tous les paramètres API Toolkit2, quantification hybride, précision/performance/évaluation de mémoire et opérateurs personnalisés.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Référence de l'API RKNN-Toolkit2 : Configuration, conversion, quantification et inférence

## applicabilité et source de ArmSoM {#armsom-applicability-and-source}

C'est une référence de plateforme Rockchip, pas un rapport de test ArmSoM. Sources : RK-YH-YF-412, V2.3.2, 22 pages en chinois et 25 pages en anglais. Le chinois suit la source chinoise; l'anglais suit la source anglaise, entièrement traduite en russe et en allemand. Aucun des deux PDF ne contient de chiffres techniques; tout le contenu est modifiable texte, tableaux et code, sans images en anglais inventé. La source couvre RV1103/RV1103B/RV1106/RV1106B/RV1126B, RK2118, RK3562 et RK3566/3568/3576/3588 série, mais ne spécifie aucune combinaison SDK/BSP ou noyau pour une carte ArmSoM en béton. Vérifiez le pilote NPU, les versions Toolkit2/Runtime/Server, l'hôte OS/architecture, Python, le format framework et le format du modèle. Ne généralisez pas les capacités x64 à ARM64. Version, top-5, sorties de mémoire et SDK sont des exemples sources, pas des tests ArmSoM. V2.3.2 est l'instantané source, et non une revendication sur la dernière version.

> Note éditoriale : les sources de même version diffèrent encore. Pour Ubuntu20.04, la cellule Python chinoise est 3.8/3.9, mais l'anglais dit 3.8/3.8; la section ARM64 étiquette les entrées Debian x64. Les valeurs sources sont conservées sans deviner la compatibilité. Voir les notes éditoriales pour toutes les mises en garde; les exemples d'API/code ne sont pas des adaptations validées par ArmSoM.

[NOTES EDITORIELS](/docs/rockchip-rknn-toolkit2-api/EDITORIAL-NOTES.md) · [Docs ArmSoM](https://docs.armsom.org/)


<!-- source: EN PDF p4; unit 0 -->

## 1 Besoin {#1-requirement}

<!-- source: EN PDF p4; unit 1 -->

### 1.1 Modèle de puce applicable {#11-applicable-chip-model}

<!-- source: EN PDF p4; unit 2 -->

RV1103

<!-- source: EN PDF p4; unit 3 -->

RV1103B

<!-- source: EN PDF p4; unit 4 -->

RV1106

<!-- source: EN PDF p4; unit 5 -->

RV1106B

<!-- source: EN PDF p4; unit 6 -->

RV1126B

<!-- source: EN PDF p4; unit 7 -->

RK2118

<!-- source: EN PDF p4; unit 8 -->

RK3562

<!-- source: EN PDF p4; unit 9 -->

Série RK3566

<!-- source: EN PDF p4; unit 10 -->

Série RK3568

<!-- source: EN PDF p4; unit 11 -->

Série RK3576

<!-- source: EN PDF p4; unit 12 -->

Série RK3588

<!-- source: EN PDF p4; unit 13 -->

Note: RK3566 / RK3568 / RK3576 / RK3588 sont collectivement appelés RK3566 series / RK3568 series / RK3576 series / RK3588 series dans le texte suivant.

<!-- source: EN PDF p4; unit 14 -->

### 1.2 Dépendances des exigences {#12-requirements-dependencies}

<!-- source: EN PDF p4; unit 15 -->

Il est recommandé de satisfaire aux exigences suivantes dans l'environnement du système d'exploitation:

<!-- source: EN PDF p4; unit 16 -->

| Version du système d'exploitation | Ubuntu18.04 (x64) | Ubuntu20.04 (x64) | Ubuntu22.04 (x64) | Ubuntu24.04 (x64) |
| --- | --- | --- | --- | --- |
| Version Python | 3.6 / 3.7 | 3.8 / 3.8 | 3.10 / 3.11 | 3.12 |

<!-- source: EN PDF p4; unit 17 -->

Pour ARM64:

<!-- source: EN PDF p4; unit 18 -->

| Version du système d'exploitation | Debian10 (x64) | Debian11 (x64) | Debian12 (x64) |
| --- | --- | --- | --- |
| Version Python | 3.6 / 3.7 | 3.8 / 3.8 | 3.10 / 3.11 / 3.12 |

<!-- source: EN PDF p4; unit 19 -->

Remarque :

<!-- source: EN PDF p4; unit 20 -->

1\. Pour plus de détails sur les dépendances de la bibliothèque python, voir doc/requirements*.txt

<!-- source: EN PDF p4; unit 21 -->

2\. Ce document utilise principalement Ubuntu 20.04 / Python3.8 comme exemple.

<!-- source: EN PDF p4; unit 22 -->

### 1.3 Cadre d'apprentissage approfondi soutenu {#13-supported-deep-learning-framework}

<!-- source: EN PDF p4; unit 23 -->

Les cadres d'apprentissage approfondi soutenus par RKNN-Toolkit2 comprennent Caffe, TensorFlow, TensorFlow Lite, ONNX, DarkNet et PyTorch.

<!-- source: EN PDF p4; unit 24 -->

La relation correspondante entre RKNN-Toolkit2 et la version de chaque cadre d'apprentissage profond est la suivante:

<!-- source: EN PDF p5; unit 25 -->

| Boîte à outils RKNN2 | Café | TensorFlow | TF Lite | ONNX | DarkNet | PyTorch |
| --- | --- | --- | --- | --- | --- | --- |
| 1.4.0 1.4.2 1.5.0 1.5.2 | 1.0 | 1.12.0 ~2.8.0 | Schéma version=3 | 1.7.0 ~1.10.0 | Numéro de la commande: 810d7f7 | 1.6.0 ~1.10.1 |
| 1.6.0 | 1.0 | 1.12.0 ~2.14.0 | Schéma version=3 | 1.7.0 ~1.14.0 | Numéro de la commande: 810d7f7 | 1.6.0 ~1.13.1 |
| 2.0.0 2.1.0 2.2.0 | 1.0 | 1.12.0 ~2.14.0 | Schéma version=3 | 1.7.0 ~1.14.1 | Numéro de la commande: 810d7f7 | 1.10.1 ~2.1.0 |
| 2.3.0 2.3.2 | 1.0 | 1.12.0 ~2.14.0 | Schéma version=3 | 1.7.0 ~1.17.0 | Numéro de la commande: 810d7f7 | 1.10.1 ~2.4.0 |

<!-- source: EN PDF p5; unit 26 -->

Remarque :

<!-- source: EN PDF p5; unit 27 -->

1\. En raison de la compatibilité des versions TensorFlow, les fichiers pb exportés par les versions avant TensorFlow 1.12.0 sont également pris en charge en théorie. Pour plus d'informations sur la compatibilité des différentes versions TensorFlow, veuillez consulter la documentation officielle : [https://www.tensorflow.org/guide/versions](https://www.tensorflow.org/guide/versions)

<!-- source: EN PDF p5; unit 28 -->

2\. Comme les schémas de différentes versions de TFLite sont incompatibles les uns avec les autres, le modèle TFLite exporté d'un schéma différent par rapport à la version de schéma RKNN-Toolkit2 peut causer une défaillance de chargement.

<!-- source: EN PDF p5; unit 29 -->

3\. Les protocoles Caffe utilisés par RKNN-Toolkit2 sont le protocole basé sur la modification officielle de Berkeley. Le protocole basé sur la modification officielle de Berkeley provient de: [https://github.com/BVLC/caffe/tree/master/src/caffe/proto](https://github.com/BVLC/caffe/tree/master/src/caffe/proto) et l'ID de commit est 828dd10. RKNN-Toolkit2 ajoute quelques OP sur cette base.

<!-- source: EN PDF p5; unit 30 -->

4\. Pour connaître la relation entre les versions de version ONNEX et les versions opset et IR, veuillez consulter le site officiel onnxruntime: [https://github.com/microsoft/onnxruntime/blob/v1.10.0/docs/Versioning.md](https://github.com/microsoft/onnxruntime/blob/v1.10.0/docs/Versioning.md)

<!-- source: EN PDF p5; unit 31 -->

5\. Le lien officiel Github de DarkNet: [https://github.com/pjreddie/darknet.](https://github.com/pjreddie/darknet.) RKNN-Toolkit2 , les règles de conversion actuelles sont basées sur la dernière soumission de la branche maître (numéro de commande: 810d7f7).

<!-- source: EN PDF p5; unit 32 -->

6\. Lors du chargement du modèle PyTorch (modèle de script), il est recommandé d'utiliser la même version de PyTorch pour exporter le modèle et convertir le modèle en modèle RKNN. L'incohérence peut entraîner une défaillance lors du transfert au modèle RKNN.

<!-- source: EN PDF p5; unit 33 -->

7\. ARM64 prend uniquement en charge le PyTorch et ONNX. L'autre cadre n'est pas supporté actuellement.

<!-- source: EN PDF p6; unit 34 -->

## 2 Description de l'API RKNN-Toolkit2 {#2-rknn-toolkit2-api-description}

<!-- source: EN PDF p6; unit 35 -->

### 2.1 Initialisation et libération du RKNN {#21-rknn-initialization-and-release}

<!-- source: EN PDF p6; unit 36 -->

Le groupe de fonctions initialisation/release se compose d'interfaces API pour initialiser et libérer l'objet RKNN au besoin. Le RKNN() doit être appelé avant d'utiliser toutes les interfaces API de RKNN-Toolkit2, et appeler la méthode release() pour libérer l'objet lorsque la tâche est terminée.

<!-- source: EN PDF p6; unit 37 -->

Lorsque l'objet RKNN est en cours d'initation, les utilisateurs peuvent définir des paramètres verbeux et verbose_file, utilisés pour imprimer des informations de journal détaillées de chargement, de construction, etc. Le type de données du paramètre verbeux est bool. Si la valeur de ce paramètre est définie à True, le RKNN-Toolkit2 va imprimer des informations de journal détaillées. Le type de données de verbose_file est une chaîne. Si la valeur de ce paramètre est définie sur un chemin de fichier, les informations de journal détaillées seront écrites dans ce fichier (le verbeux doit également être défini à True).

<!-- source: EN PDF p6; unit 38 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p6; unit 39 -->

```text
# Print the detailed log information.
rknn = RKNN(verbose=True)

…

rknn.release()
```

<!-- source: EN PDF p6; unit 40 -->

### 2.2 Configuration du modèle {#22-model-configuration}

<!-- source: EN PDF p6; unit 41 -->

Avant de construire le modèle RKNN, il faut d'abord configurer le modèle via l'interface de configuration.

<!-- source: EN PDF p6; unit 42 -->

| API | configuration |
| --- | --- |
| Descriptif | Définir les paramètres de conversion du modèle. |
| Paramètre | mean_values : Les valeurs moyennes de l'entrée. Le format de paramètre est une liste. La liste contient une ou plusieurs sous-listes moyennes. Le modèle multi-entrées correspond à plusieurs sous-listes. La longueur de chaque sous-liste est conforme au nombre de canaux de l'entrée. Par exemple, si le paramètre est [[128,128,128]], cela signifie qu'une entrée soustrait 128 des valeurs des trois canaux. La valeur par défaut est None, signifie que tous les moyens sont zéro. |
| Paramètre | std_values : La valeur normalisée de l'entrée. Le format de paramètre est une liste. La liste contient une ou plusieurs sous-listes de valeurs normalisées. Le modèle multi-entrées correspond à plusieurs sous-listes. La longueur de chaque sous-liste est conforme au nombre de canaux de l'entrée. Par exemple, si le paramètre est [[128,128,128]], il signifie la valeur des trois canaux d'une entrée moins la valeur moyenne et ensuite diviser par 128. La valeur par défaut est None, signifie que toutes les stds sont une. |
| Paramètre | quant_img_RGB2BGR : Indique si l'opération RGB2BGR doit être effectuée en premier lors du chargement de l'image quantifiée. S'il y a plusieurs entrées, les paramètres correspondants pour chaque entrée sont divisés avec ‘, , comme [Vrai, Vrai, Faux]. La valeur par défaut est Faux. Cette configuration est généralement utilisée sur le modèle Caffe. La plupart des formations du modèle Caffe effectueront la conversion RGB2BGR sur l'image de l'ensemble de données d'abord. Pour l'instant, la configuration doit être réglée sur True. De plus, cette configuration n'est valable que pour le format d'image quantifié de jpg/png/bmp. Cette configuration est ignorée lorsque le format npy est lu. Par conséquent, lorsque l'entrée du modèle est BGR, npy doit également être en format BGR. Cette configuration est utilisée uniquement pour lire l'image quantifiée au stade de quantification (interface de construction) ou dans l'analyse quantitative de précision (interface accuracy_analysis), et ne sera pas enregistrée dans le modèle final RKNN. Par conséquent, si l'entrée du modèle est BGR, vous devez vous assurer que les données d'image importées sont également en format BGR avant d'appeler l'inférence de la boîte à outils ou la fonction d'exécution du C-API. |
| Paramètre | quantized_dtype: type de quantification, les types de quantification actuellement pris en charge sont "w8a8", "w4a16", "w8a16", "w4a8", "w16a16i" et "w16a16i_dfp". La valeur par défaut est "w8a8". - w8a8: Le poids est la précision quantitative asymétrique de 8bits, et la valeur d'activation est la précision quantitative asymétrique de 8bits. (RK2118 non supporté) - w4a16: Le poids est la précision quantitative asymétrique de 4bits, la valeur d'activation est la précision de 16bits. (Seulement RK3576/RV1126B pris en charge) - w8a16: Le poids est la précision quantitative asymétrique de 8bits, la valeur d'activation est la précision du point flottant 16bit. (Seulement RK3562 supporté) - w4a8: Le poids est la précision quantitative asymétrique 4bit, la valeur d'activation est la précision quantitative asymétrique 8bit. (Non supportée) - w16a16i: Le poids est la précision quantitative asymétrique 16bit, la valeur d'activation est de précision quantitative asymétrique 16bit. (Seulement RV1103/RV1106 supporté) - w16a16i_dfp: Le poids est de précision quantitative dynamique à point fixe 16bit, et la valeur d'activation est de précision quantitative dynamique à point fixe 16bit. (Seulement RV1103/RV1106 supporté) |
| Paramètre | quantized_algorithm : L'algorithme de quantification utilisé pour calculer les paramètres de quantification de chaque couche. Actuellement pris en charge: normal, mmse, kl_divergence et gdq. La valeur par défaut est normale. La caractéristique de l'algorithme de quantification normal est rapide. Les données de quantification recommandées sont généralement de 20 à 100 pièces. avec plus de données, la précision peut ne pas être encore améliorée. L'algorithme de quantification mmse est plus lent en raison de la méthode d'itération violente, mais a généralement une précision supérieure à la normale. Les données de quantification recommandées sont généralement d'environ 20 à 50 pièces. Les utilisateurs peuvent également augmenter ou diminuer la quantité de données en fonction de la durée de la quantification. L'algorithme de quantification kl_divergence prendra plus de temps que la normale, mais sera beaucoup moins que mmse. Dans certains scénarios (lorsque la distribution des fonctionnalités est inégale), de meilleurs effets d'amélioration peuvent être obtenus par -kl_divergence. Les données de quantification recommandées sont généralement d'environ 20 à 100 pièces. L'algorithme de quantification gdq est valable uniquement aux points w4a16 et w8a16, ce qui peut améliorer efficacement la précision du poids des points w4a16 et w8a16. Les données de quantification recommandées sont de plus de 200 pièces. |
| Paramètre | quantized_method : supporte actuellement le calque, le canal ou le groupe{SIZE}. La valeur par défaut est canal. - couche : chaque poids n'a qu'un seul jeu de paramètres de quantification. - canal : chaque canal de poids a son propre ensemble de paramètres de quantification. habituellement, le canal sera plus précis que le calque. - groupe{SIZE} : Sur la base du 'canal', le poids de chaque canal de sortie est subdivisé en plusieurs groupes selon {SIZE} sur le canal d'entrée. chaque groupe a un ensemble de paramètres de quantification. Habituellement, le groupe{SIZE} sera plus précis que le canal. {SIZE} est la valeur multiple de 32 entre 32 et 256, comme 'group32' ou 'group128'. group{SIZE} n'est actuellement valide que lorsque quantized_dtype = w4a16. |
| Paramètre | float_dtype: Utilisé pour spécifier le type de données flottantes dans le cas non quantifié, les types de données actuellement pris en charge sont float16. La valeur par défaut est flot16. |
| Paramètre | optimization_level: Niveau d'optimisation du modèle. La valeur par défaut est 3. En modifiant le niveau d'optimisation du modèle, vous pouvez désactiver certaines ou toutes les règles d'optimisation utilisées dans le processus de conversion du modèle. La valeur par défaut de ce paramètre est 3, et toutes les options d'optimisation sont activées. Lorsque la valeur est 2 ou 1, désactivez certaines options d'optimisation qui peuvent affecter la précision de certains modèles. Éteignez toutes les options d'optimisation lorsque la valeur est 0. |
| Paramètre | target_platform: Spécifiez la plateforme de puce cible sur laquelle repose le modèle RKNN. 'rv1103', 'rv1103b', 'rv1106', 'rv1106b', 'rv1126b', 'rk2118', 'rk3562', 'rk3566', 'rk3568', 'rk3576' et 'rk3588' sont actuellement pris en charge. La valeur par défaut est None. |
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
| Valeur de retour | Aucune. |

<!-- source: EN PDF p10; unit 47 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p10; unit 48 -->

```text
# model config
rknn.config(mean_values=[[103.94, 116.78, 123.68]],
     std_values=[[58.82, 58.82, 58.82]],
     quant_img_RGB2BGR=True,
     target_platform='rk3566')
```

<!-- source: EN PDF p10; unit 49 -->

### 2.3 Modèle de chargement {#23-loading-model}

<!-- source: EN PDF p10; unit 50 -->

RKNN-Toolkit2 prend actuellement en charge la charge des modèles non-RKNN de Caffe, TensorFlow, TensorFlow Lite, ONNX, DarkNet, PyTorch. Il existe différentes interfaces d'appel pour le chargement des modèles, les interfaces de chargement sont décrites en détail ci-dessous.

<!-- source: EN PDF p10; unit 51 -->

#### 2.3.1 Modèle de chargement Caffe {#231-loading-caffe-model}

<!-- source: EN PDF p10; unit 52 -->

| API | load_caffe |
| --- | --- |
| Descriptif | Modèle de charge Caffe. (Non disponible en ARM64) |
| Paramètre | modèle: Le chemin du fichier de structure de modèle Caffe (suffixé avec ".prototxt" ). |
| Paramètre | blobs: Le chemin du fichier de données binaires Caffe model (suffixé avec ".caffemodel"). |
| Paramètre | input_name: Lorsque le modèle Caffe a plusieurs entrées, vous pouvez spécifier l'ordre des noms de calques d'entrée à travers ce paramètre, comme ['input1','input2','input3'], mais noter que le nom doit être cohérent avec le nom d'entrée du modèle;La valeur par défaut est None, signifie que la séquence est automatiquement donnée par le fichier modèle Caffe (file suffix with .prototxt). |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source: EN PDF p11; unit 54 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p11; unit 55 -->

```text
# Load the mobilenet_v2 Caffe model in the current path
ret = rknn.load_caffe(model='./mobilenet_v2.prototxt',
          blobs='./mobilenet_v2.caffemodel')
```

<!-- source: EN PDF p11; unit 56 -->

#### 2.3.2 Modèle de chargement de TensorFlow {#232-loading-tensorflow-model}

<!-- source: EN PDF p11; unit 57 -->

| API | load_tensorflow |
| --- | --- |
| Descriptif | Chargez le modèle TensorFlow. (Non disponible en ARM64) |
| Paramètre | tf_pb: Le chemin du fichier modèle TensorFlow (suffixé par ".pb"). |
| Paramètre | entrées : Le noeud d'entrée (operand name) du modèle, entrée avec plusieurs nœuds est maintenant pris en charge. Toutes les chaînes de nœuds d'entrée sont placées dans une liste. |
| Paramètre | input_size_list : Les formes du nœud d'entrée, toutes les formes d'entrée sont placées dans une liste. Comme dans l'exemple du modèle ssd_mobilenet_v1, le paramètre input_size_list doit être réglé à [[1300300,3]]. |
| Paramètre | sorties : Le nœud de sortie (operand name) du modèle, sortie avec plusieurs nœuds est maintenant pris en charge. Tous les nœuds de sortie sont placés dans une liste. |
| Paramètre | input_is_nchw : Si la mise en page d'entrée du modèle est déjà NCHW. La valeur par défaut est Faux, signifie que la mise en page d'entrée par défaut est NHWC. |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source: EN PDF p11; unit 58 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p11; unit 59 -->

```text
# Load ssd_mobilenet_v1_coco_2017_11_17 TF model in the current path
ret = rknn.load_tensorflow(tf_pb='./ssd_mobilenet_v1_coco_2017_11_17.pb',
            inputs=['Preprocessor/sub'],
            outputs=['concat', 'concat_1'],
            input_size_list=[[300, 300, 3]])
```

<!-- source: EN PDF p12; unit 60 -->

#### 2.3.3 Modèle de lite de chargement de tension {#233-loading-tensorflow-lite-model}

<!-- source: EN PDF p12; unit 61 -->

| API | load_tflite |
| --- | --- |
| Descriptif | Modèle TensorFlow Lite. (Non disponible en ARM64) |
| Paramètre | model: Le chemin du fichier modèle TensorFlow Lite (suffixé avec ".tflite"). |
| Paramètre | input_is_nchw : Si la mise en page d'entrée du modèle est déjà NCHW. La valeur par défaut est False, c'est-à-dire que la mise en page par défaut est NHWC. |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source: EN PDF p12; unit 62 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p12; unit 63 -->

```text
# Load the mobilenet_v1 TF-Lite model in the current path
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

<!-- source: EN PDF p12; unit 64 -->

#### 2.3.4 Chargement du modèle ONNX {#234-loading-onnx-model}

<!-- source: EN PDF p12; unit 65 -->

| API | load_onnx |
| --- | --- |
| Descriptif | Charger le modèle ONNX. |
| Paramètre | model: Le chemin du fichier modèle ONNX (suffixé avec ".onnx"). |
| Paramètre | entrées : Le noeud d'entrée (operand name) du modèle, entrée avec plusieurs nœuds est maintenant pris en charge. Toutes les chaînes de nœuds d'entrée sont placées dans une liste. La valeur par défaut est None, signifie obtenir du modèle. |
| Paramètre | input_size_list : Les formes du nœud d'entrée, toutes les formes d'entrée sont placées dans une liste. Si les entrées sont définies, le input_size_list doit être aussi défini. defualt est None. |
| Paramètre | input_initial_val : Définissez la valeur initiale de l'entrée du modèle, le format est la liste ndarray. La valeur par défaut est None. Principalement utilisé pour fixer une entrée comme constante, Pour l'entrée qui n'a pas besoin d'être corrigée comme constante, elle peut être réglée à None, comme [Aucune, np.array([1])]. |
| Paramètre | sorties : Le nœud de sortie (operand name) du modèle, sortie avec plusieurs nœuds est maintenant pris en charge. Tous les nœuds de sortie sont placés dans une liste. La valeur par défaut est None, signifie obtenir du modèle. |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source: EN PDF p12; unit 66 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p13; unit 67 -->

```text
# Load the arcface onnx model in the current path
ret = rknn.load_onnx(model='./arcface.onnx')
```

<!-- source: EN PDF p13; unit 68 -->

#### 2.3.5 Chargement du modèle DarkNet {#235-loading-darknet-model}

<!-- source: EN PDF p13; unit 69 -->

| API | load_darknet |
| --- | --- |
| Descriptif | Chargez le modèle DarkNet. (Non disponible en ARM64) |
| Paramètre | model: Le chemin du fichier de structure du modèle DarkNet (suffixé par ".cfg"). |
| Paramètre | poids: Le chemin du fichier de poids (suffixé avec ".weight"). |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source: EN PDF p13; unit 70 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p13; unit 71 -->

```text
# Load the yolov3-tiny DarkNet model in the current path
ret = rknn.load_darknet(model='./yolov3-tiny.cfg',
           weight= './yolov3.weights')
```

<!-- source: EN PDF p13; unit 72 -->

#### 2.3.6 Modèle de chargement PyTorch {#236-loading-pytorch-model}

<!-- source: EN PDF p13; unit 73 -->

| API | load_pytorch |
| --- | --- |
| Descriptif | Charger le modèle PyTorch. Soutenez le modèle de formation de connaissance quantique (QAT), mais devez mettre à jour la version de torche à « 1,9.0 » ou plus. |
| Paramètre | modèle: Le chemin du fichier de structure de modèle PyTorch (suffixé avec ".pt"), et besoin d'un modèle au format torchescript. |
| Paramètre | input_size_list : Les formes du nœud d'entrée, toutes les formes d'entrée sont placées dans une liste. |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source: EN PDF p13; unit 74 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p13; unit 75 -->

```text
# Load the PyTorch model resnet18 in the current path
ret = rknn.load_pytorch(model='./resnet18.pt',
           input_size_list=[[1,3,224,224]])
```

<!-- source: EN PDF p14; unit 76 -->

### 2.4 Modèle de construction RKNN {#24-building-rknn-model}

<!-- source: EN PDF p14; unit 77 -->

| API | construire |
| --- | --- |
| Descriptif | Construire le modèle RKNN correspondant selon le modèle importé. |
| Paramètre | do_quantization : Indique s'il faut quantifier le modèle. La valeur par défaut est Vrai. |
| Paramètre | dataset: Un ensemble de données d'entrée pour corriger les paramètres de quantification. Actuellement prend en charge le format de fichier texte, l'utilisateur peut placer le chemin de l'image ( jpg ou png ) ou le fichier npy qui est utilisé pour la rectification. Un chemin de fichier pour chaque ligne. Comme : a.jpg b.jpg ou a.npy b.npy S'il y a plusieurs entrées, les fichiers correspondants sont divisés par espace. Tel que : a.jpg a2.jpg b.jpg b2.jpg ou a.npy a2.npy b.npy b2.npy Note : Il est généralement recommandé de sélectionner l'image de quantification qui est compatible avec la scène de prédiction. |
| Paramètre | rknn_batch_size: Utilisez pour ajuster la taille du lot d'entrée. par défaut n'est Aucun. Si plus de 1, NPU peut inférencer plusieurs cadres d'image d'entrée ou données d'entrée dans une seule inférence. Par exemple, l'entrée originale de MobileNet est [1, 224, 224, 3], la forme de sortie est [1, 1001]. Lorsque rknn_batch_size est réglé à 4, la forme d'entrée de MobileNet devient [4, 224, 224, 3], la forme de sortie devient [4, 1001]. Remarque : 1. rknn_batch_size peut améliorer les performances (augmenter l'utilisation du noyau) uniquement sur les plates-formes multi-cœur NPU, de sorte que la valeur de rknn_batch_size est recommandée pour correspondre au nombre de cœurs NPU. 2. Après la modification de rknn_batch_size, la forme de l'entrée et de la sortie sera modifiée. Ainsi, les entrées de l'inférence doivent être définies pour corriger la taille. Il faut aussi traiter les produits retournés après traitement. |
| Paramètre | auto_hybrid : Indique s'il faut activer la quantification hybride automatique pour régler la précision ou le dépassement. La valeur par défaut est Faux, ce qui signifie qu'aucun ajustement n'est effectué. Lorsque le modèle est quantifié, l'activation de auto_hybrid convertira les opérations avec la distance cosine et la distance euclidienne en dessous des seuils spécifiés en calcul FP16 (actuellement seulement supporté pour la quantisation 'w8a8'). Lorsque le modèle n'est pas quantifié, l'activation de auto_hybrid convertira les opérations qui dépassent la plage de valeurs FP16 en calcul de INT16. Remarque : 1. Les seuils de distance cosine et euclidienne peuvent être configurés en utilisant auto_hybrid_cos_thresh et auto_hybrid_euc_thresh dans l'interface de configuration. |
| Valeur de retour | 0: Construisez avec succès. |
| Valeur de retour | -1: La construction a échoué. |

<!-- source: EN PDF p15; unit 79 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p15; unit 80 -->

```text
# Build and quantize RKNN model
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
```

<!-- source: EN PDF p15; unit 81 -->

### 2.5 Modèle RKNN d ' exportation {#25-export-rknn-model}

<!-- source: EN PDF p15; unit 82 -->

Le modèle RKNN construit par l'interface ‘build-definition' peut être enregistré en tant que fichier, il peut être utilisé pour le déploiement du modèle.

<!-- source: EN PDF p15; unit 83 -->

| API | export_rknn |
| --- | --- |
| Descriptif | Enregistrer le modèle RKNN dans le fichier spécifié (suffixé avec ".rknn"). |
| Paramètre | export_path : le chemin du fichier de modèle RKNN généré. |
| Valeur de retour | 0: Exporter avec succès. |
| Valeur de retour | -1: L'exportation a échoué. |

<!-- source: EN PDF p15; unit 84 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p15; unit 85 -->

```text
# save the built RKNN model as a mobilenet_v1.rknn file in the current path
ret = rknn.export_rknn(export_path='./mobilenet_v1.rknn')
```

<!-- source: EN PDF p15; unit 86 -->

### 2.6 Chargement du modèle RKNN {#26-loading-rknn-model}

<!-- source: EN PDF p15; unit 87 -->

| API | load_rknn |
| --- | --- |
| Descriptif | Charger le modèle RKNN. Après le chargement du modèle RKNN, il n'est pas nécessaire d'effectuer les étapes de configuration du modèle, de chargement du modèle et de construction du modèle RKNN. Et le modèle chargé se limite à la connexion au matériel NPU pour l'acquisition de données d'inférence ou de performance. Il ne peut être utilisé pour l'analyse de simulateur ou de précision. |
| Paramètre | chemin : chemin du fichier modèle RKNN. |
| Valeur de retour | 0: Charger avec succès. |
| Valeur de retour | -1: La charge a échoué. |

<!-- source: EN PDF p15; unit 88 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p16; unit 89 -->

```text
# Load the mobilenet_v1 RKNN model in the current path
ret = rknn.load_rknn(path='./mobilenet_v1.rknn')
```

<!-- source: EN PDF p16; unit 90 -->

### 2.7 Initialiser l'environnement d'exécution {#27-initialize-the-runtime-environment}

<!-- source: EN PDF p16; unit 91 -->

Avant d'inférence ou d'évaluation des performances, l'environnement d'exécution doit être initialisé. Cette interface détermine le type d'exécution (plateforme matérielle ou simulateur de logiciel).

<!-- source: EN PDF p16; unit 92 -->

| API | init_runtime |
| --- | --- |
| Descriptif | Initialiser l'environnement d'exécution. |
| Paramètre | cible: la plate-forme matérielle cible prend maintenant en charge 'rv1103', 'rv1103b', 'rv1106', 'rv1106b', 'rv1126b', 'rk3562', 'rk3566', 'rk3568', 'rk3576' et 'rk3588'. La valeur par défaut est "Aucun", signifie que le modèle fonctionne sur simulateur. Remarque : Lorsque la cible est définie à None, l'interface build ou hybrid_quantization doit être appelée en premier. |
| Paramètre | device_id: Numéro d'identité du périphérique, si plusieurs périphériques sont connectés à un PC, ce paramètre doit être spécifié qui peut être obtenu en appelant l'interface "list_devices". La valeur par défaut est None. |
| Paramètre | perf_debug: option de mode débogue pour l'évaluation des performances. En mode débogage, le temps de fonctionnement de chaque couche peut être obtenu, sinon seul le temps de fonctionnement total du modèle peut être donné. La valeur par défaut est Faux. |
| Paramètre | eval_mem : Indique si vous entrez le mode d'évaluation de la mémoire. Si défini True, l'interface eval_memory peut être appelée plus tard pour récupérer l'utilisation de la mémoire du modèle en cours d'exécution. La valeur par défaut est Faux. |
| Paramètre | async_mode : Indique s'il faut utiliser le mode asynchrone. La valeur par défaut est Faux. Lorsque vous appelez l'interface d'inférence, il faut définir l'image d'entrée, exécuter le modèle et récupérer le résultat d'inférence. Si le mode asynchrone est activé, le réglage de l'entrée du cadre courant sera effectué simultanément avec l'inférence du cadre précédent, de sorte que, en plus du premier cadre, chaque cadre ultérieur peut masquer le temps d'entrée du paramètre, améliorant ainsi les performances. En mode asynchrone, le résultat d'inférence retourné à chaque fois est le cadre précédent. (Non supporté) |
| Paramètre | core_mask: Définit les cœurs NPU à l'exécution. La plate-forme prise en charge est RK3588 / RK3576, et les configurations prises en charge sont les suivantes : RKNN.NPU_CORE_AUTO : Indique le modèle de programmation automatique, qui fonctionne automatiquement sur le noyau NPU actuellement inactif. RKNN.NPU_CORE_0: Indique l'exécution du noyau NPU0. RKNN.NPU_CORE_1: Indique l'exécution du noyau NPU1. RKNN.NPU_CORE_2: Indique l'exécution du noyau NPU2. RKNN.NPU_CORE_0_1: Indique l'exécution simultanée des cœurs NPU0 et NPU1. RKNN.NPU_CORE_0_1_2: Indique les cœurs NPU0, NPU1, NPU2 en même temps. RKNN.NPU_CORE_ALL: Indique le nombre de cœurs NPU en fonction de la plate-forme. La valeur par défaut est "RKNN.NPU_CORE_AUTO". Note : RK3576 n'a que 2 cœurs, de sorte que NPU_CORE_2 et NPU_CORE_0_1_2 ne peuvent pas être configurés. |
| Paramètre | fallback_prior_device: définissez le périphérique précédent lorsque OP n'est pas supporté par NPU. actuellement pris en charge: 'gpu' ou 'cpu', 'gpu' est uniquement valable pour la plate-forme qui a du matériel gpu. La valeur par défaut est 'cpu'. |
| Valeur de retour | 0: Initialiser l'environnement d'exécution avec succès. |
| Valeur de retour | -1: Initialiser l'environnement d'exécution a échoué. |

<!-- source: EN PDF p17; unit 94 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p17; unit 95 -->

```text
# Initialize the runtime environment
ret = rknn.init_runtime(target='rk3566')
```

<!-- source: EN PDF p17; unit 96 -->

### 2.8 Inférence avec le modèle RKNN {#28-inference-with-rknn-model}

<!-- source: EN PDF p17; unit 97 -->

Cette interface démarre l'inférence du modèle RKNN et obtient le résultat de l'inférence.

<!-- source: EN PDF p17; unit 98 -->

| API | inférence |
| --- | --- |
| Descriptif | Utilisez le modèle pour effectuer l'inférence avec l'entrée spécifiée et obtenir le résultat de l'inférence. Si la cible est définie sur le NPU Rockchip lors de l'initialisation de l'environnement d'exécution, l'inférence du modèle est effectuée sur la plate-forme matérielle spécifiée. Si la cible n'est pas définie, l'inférence du modèle est effectuée sur le simulateur. |
| Paramètre | entrées : Liste des entrées à déduire, Le type d'objet est ndarray. |
| Paramètre | data_format: La liste de mise en page des données d'entrée. "nchw" ou "nhwc" , valable uniquement pour les entrées de 4 dims. La valeur par défaut est None, signifie que toutes les entrées sont en page "nhwc". |
| Paramètre | inputs_pass_through: Le drapeau pass_through. La valeur par défaut est None, signifie que toutes les entrées ne sont pas transmises. En mode non-pass_through, l'outil réduira la moyenne, divisera la variance, etc. avant que l'entrée soit passée au pilote NPU; en mode pass_through, ces opérations ne seront pas effectuées. La valeur de ce paramètre est une liste. Par exemple, pour passer input0 et non input1, la valeur de ce paramètre est [1, 0]. |
| Valeur de retour | résultats : Le résultat de l'inférence, le type d'objet est la liste ndarray. |

<!-- source: EN PDF p18; unit 100 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p18; unit 101 -->

Pour le modèle de classification, comme mobilenet_v1, le code est le suivant (voir exemple/tfilte/mobilenet_v1 pour le code complet):

<!-- source: EN PDF p18; unit 102 -->

```text
# Preform inference for a picture with a model and get a top-5 result
outputs = rknn.inference(inputs=[img])
show_outputs(outputs)
```

<!-- source: EN PDF p18; unit 103 -->

Le résultat du top 5 est le suivant :

<!-- source: EN PDF p18; unit 104 -->

```text
-----TOP 5-----
[ 156] score:0.928223 class:"Shih-Tzu"
[ 155] score:0.063171 class:"Pekinese, Pekingese, Peke"
[ 205] score:0.004299 class:"Lhasa, Lhasa apso"
[ 284] score:0.003096 class:"Persian cat"
[ 285] score:0.000171 class:"Siamese cat, Siamese"
```

<!-- source: EN PDF p18; unit 105 -->

### 2.9 Évaluer la performance du modèle {#29-evaluate-model-performance}

<!-- source: EN PDF p18; unit 106 -->

| API | eval_perf |
| --- | --- |
| Descriptif | Évaluer le rendement du modèle. Le modèle doit fonctionner sur RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588 qui se connecte au PC.Si vous définissez perf_debug à False lors de l'initialisation de l'environnement d'exécution via l'interface de -init_runtime , les informations de performance sont obtenues à partir du matériel, qui ne contient que la durée totale de fonctionnement du modèle. Si le perf_debug est défini à True, le temps de fonctionnement de chaque calque sera également capturé en détail. |
| Paramètre | is_print : Indique s'il faut imprimer les informations de performance. La valeur par défaut est Vrai. |
| Paramètre | fix_freq : S'il faut fixer la fréquence matérielle. La valeur par défaut est Vrai. |
| Valeur de retour | perf_result: Information sur les performances (chaînes). |

<!-- source: EN PDF p18; unit 107 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p19; unit 108 -->

```text
# Evaluate model performance
perf_detail = rknn.eval_perf()
```

<!-- source: EN PDF p19; unit 109 -->

### 2.10 Évaluation de l'utilisation de la mémoire {#210-evaluating-memory-usage}

<!-- source: EN PDF p19; unit 110 -->

| API | eval_memory |
| --- | --- |
| Descriptif | Renseignez l'utilisation de la mémoire lorsque le modèle est en cours d'exécution sur la plate-forme matérielle. Le modèle doit fonctionner sur RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588 qui est connecté au PC. |
| Paramètre | is_print : Indique s'il faut imprimer les résultats de l'évaluation de la mémoire au format canonique. La valeur par défaut est Vrai. |
| Valeur de retour | memory_detail: Informations détaillées sur l'utilisation de la mémoire. Le format des données est un dictionnaire. Les données montrent comme suit: { 'weight_memory': 3698688, 'internal_memory': 1756160, 'other_memory': 484352, 'total_memory': 5939200, } - Le 'weight_memory' représente l'empreinte mémoire des poids du modèle. - Le 'internal_memory' représente l'utilisation de la mémoire du tenseur interne dans le modèle. - Le 'other_memory' représente l'utilisation de la mémoire d'autres tenseurs dans le modèle. - Le 'total_memory' représente l'empreinte mémoire du modèle, c'est-à-dire la somme du poids, du tenseur interne et d'autres mémoires. |

<!-- source: EN PDF p19; unit 111 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p19; unit 112 -->

```text
# eval memory usage
memory_detail = rknn.eval_memory()
```

<!-- source: EN PDF p19; unit 113 -->

Pour les exemples/caffe/mobilenet_v2 dans le répertoire exemples, l'utilisation de la mémoire lorsque le modèle fonctionne sur RK3588 est imprimée comme suit:

<!-- source: EN PDF p19; unit 114 -->

```text
======================================================
     Memory Profile Info Dump
======================================================
NPU model memory detail(bytes):
  Weight Memory: 3.53 MiB
  Internal Tensor Memory: 1.67 MiB
  Other Memory: 473.00 KiB
  Total Memory: 5.66 MiB

INFO: When evaluating memory usage, we need consider
the size of model, current model size is: 4.09 MiB
======================================================
```

<!-- source: EN PDF p20; unit 115 -->

### 2.11 Obtenir la version SDK {#211-get-sdk-version}

<!-- source: EN PDF p20; unit 116 -->

| API | get_sdk_version |
| --- | --- |
| Descriptif | Obtenez la version API et la version pilote de SDK référencé. Remarque : Avant d'utiliser cette interface, nous devons charger le modèle et initialiser l'exécution en premier. Et cette API ne peut être utilisée que sur RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588. |
| Paramètre | Aucune. |
| Valeur de retour | sdk_version: API et version du pilote. Le type de données est chaîne. |

<!-- source: EN PDF p20; unit 117 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p20; unit 118 -->

```text
# Get SDK version
sdk_version = rknn.get_sdk_version()
print(sdk_version)
```

<!-- source: EN PDF p20; unit 119 -->

La version SDK ressemble à ce qui suit :

<!-- source: EN PDF p20; unit 120 -->

```text
==============================================
RKNN VERSION:
  API: 1.5.2 (8babfea build@2023-08-25T02:31:12)
  DRV: rknn_server: 1.5.2 (8babfea build@2023-08-25T10:30:12)
  DRV: rknnrt: 1.5.3b13 (42cbca6f5@2023-10-27T10:13:21)
==============================================
```

<!-- source: EN PDF p20; unit 121 -->

### 2.12 Quantification hybride {#212-hybrid-quantization}

<!-- source: EN PDF p20; unit 122 -->

#### 2.12.1 hybrid_quantization_step1 {#2121-hybrid_quantization_step1}

<!-- source: EN PDF p20; unit 123 -->

Lors de l'utilisation de la fonction de quantification hybride, l'interface principale appelée dans la première phase est hybrid_quantization_step1, qui est utilisé pour générer le fichier de modèle temporaire (&lt;model_name&gt;.model), le fichier de données (&lt;model_name&gt;.data) et le fichier de configuration de quantification (&lt;model_name&gt;.quantization.cfg). Les détails de l'interface sont les suivants :

<!-- source: EN PDF p20; unit 124 -->

| API | hybrid_quantization_step1 |
| --- | --- |
| Descriptif | Les fichiers de modèles temporaires correspondants, les fichiers de données et les profils de quantification sont générés selon le modèle original chargé. |
| Paramètre | ensemble de données: voir 2.4 Modèle RKNN de construction. |
| Paramètre | rknn_batch_size: Voir le modèle 2.4 de la RKNN. |
| Paramètre | proposition: Générer des suggestions de configuration de quantification hybride. La valeur par défaut est Faux. |
| Paramètre | proposal_dataset_size: La taille de l'ensemble de données utilisé pour la proposition. La valeur par défaut est 1. Parce que la fonction de proposition prend du temps, donc la taille par défaut est 1. |
| Paramètre | custom_hybrid : Sélectionnez le sous-graphe de quantification hybride en fonction de plusieurs ensembles de noms d'entrée et de noms de sortie spécifiés par l'utilisateur. Le format est [[input0_name, output0_name], [input1_name, output1_name], ...]. La valeur par défaut est None. Remarque : Les noms d'entrée et de sortie doivent être choisis en fonction du fichier temporaire du modèle (&lt;model_name&gt;.model). |
| Valeur de retour | 0: succès. |
| Valeur de retour | - 1 : échec. |

<!-- source: EN PDF p21; unit 126 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p21; unit 127 -->

```text
# Call hybrid_quantization_step1 to generate quantization config
ret = rknn.hybrid_quantization_step1(dataset='./dataset.txt')
```

<!-- source: EN PDF p21; unit 128 -->

#### 2.12.2 hybrid_quantization_step2 {#2122-hybrid_quantization_step2}

<!-- source: EN PDF p21; unit 129 -->

Lors de l'utilisation de la fonction de quantification hybride, l'interface primaire pour générer un appel de phase de RKNN quantifié hybride est hybrid_quantization_step2. Les détails de l'interface sont les suivants:

<!-- source: EN PDF p21; unit 130 -->

| API | hybrid_quantization_step2 |
| --- | --- |
| Descriptif | Le fichier temporaire du modèle, le fichier de données, le profil de quantification et l'ensemble de données de correction sont reçus en tant qu'entrées, et le modèle RKNN quantisé hybride est généré. |
| Paramètre | model_input: Le fichier de modèle temporaire (&lt;model_name&gt;.model) est généré dans le chemin hybrid_quantization_step1. |
| Paramètre | data_input: Le fichier de données du modèle (&lt;model_name&gt;.data) est généré dans le chemin hybrid_quantization_step1. |
| Paramètre | model_quantization_cfg: Chemin vers le fichier de configuration de quantification du modèle modifié (&lt;model_name&gt;.quantization.cfg) généré par hybrid_quantization_step1. |
| Valeur de retour | 0: succès. |
| Valeur de retour | - 1 : échec. |

<!-- source: EN PDF p21; unit 131 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p21; unit 132 -->

```text
# Call hybrid_quantization_step2 to generate hybrid quantized RKNN model
ret = rknn.hybrid_quantization_step2(
       model_input='./ssd_mobilenet_v2.model',
       data_input='./ssd_mobilenet_v2.data',
       model_quantization_cfg='./ssd_mobilenet_v2.quantization.cfg')
```

<!-- source: EN PDF p22; unit 133 -->

### 2.13 Analyse quantitative de précision {#213-quantitative-accuracy-analysis}

<!-- source: EN PDF p22; unit 134 -->

La fonction de cette interface est inférence avec le modèle quantifié et génère des sorties de chaque couche pour l'analyse quantitative de précision.

<!-- source: EN PDF p22; unit 135 -->

| API | accuracy_analysis |
| --- | --- |
| Descriptif | Inférence avec le modèle quantisé et générer un instantané, c'est-à-dire des données de tenseur dump de chaque couche. Il va jeter un instantané des deux types de données comprennent fp32 & quant pour calculer l'erreur quantitative. Remarque : 1. Cette interface ne peut être appelée qu'après la construction ou hybrid_quantization_step2. 2. Si la cible n'est pas la cible et que le modèle original est un modèle quantifié (modèle QAT), l'appel échouera. 3. La méthode de quantification utilisée par cette interface est compatible avec le réglage en configuration. |
| Paramètre | entrées : la liste de chemin de l'image (jpg/png/bmp/npy). |
| Paramètre | output_dir: répertoire de sortie, toutes les données d'instantané seront stockées ici. La valeur par défaut est './snapshot'. Si la cible n'est pas définie, le contenu suivant sera affiché sous «output_dir» : - Simulateur de répertoire : Enregistrer les résultats de chaque calque sur simulateur lorsque le modèle quantitatif entier est entièrement exécuté (La sortie a été convertie en flat32). - Or du répertoire : Enregistrer les résultats de chaque calque sur simulateur lorsque le modèle à point flottant complet est complètement exécuté. - error_analysis.txt : Enregistrer la distance de cosine (entire_error et single_error) entre chaque calque sur simulateur et le modèle à point flottant sur simulateur pendant le calcul complet du modèle quantifié. La différence de entire_error/single_error est l'entrée de chaque couche est issue du modèle de quantification ou du modèle à point flottant. Consultez le fichier error_analysis.txt pour plus de détails. Si la cible est définie, plus de contenu sortira sous ‘output_dir=2: - Durée d'exécution du répertoire: Enregistrer les résultats de chaque calque lorsque le modèle quantitatif entier est entièrement exécuté en NPU (La sortie a été convertie en float32). - error_analysis.txt: Enregistrez la distance cosine (entire_error) entre chaque calque résultat sur simulateur et chaque calque sur NPU lors du calcul complet du modèle quantisé. Consultez le fichier error_analysis.txt pour plus de détails. |
| Paramètre | cible: la plate-forme matérielle cible prend maintenant en charge 'rv1103', 'rv1103b', 'rv1106', 'rv1106b', 'rv1126b', 'rk3562', 'rk3566', 'rk3568', 'rk3576' et 'rk3588'. La valeur par défaut est "Aucun". Si la cible est définie, la sortie de chaque couche de NPU sera obtenue, et l'analysera avec précision. |
| Paramètre | device_id: Numéro d'identité du périphérique, si plusieurs périphériques sont connectés à un PC, ce paramètre doit être spécifié qui peut être obtenu en appelant l'interface "list_devices". La valeur par défaut est "Aucun". |
| Valeur de retour | 0: succès. |
| Valeur de retour | - 1 : échec. |

<!-- source: EN PDF p23; unit 136 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p23; unit 137 -->

```text
# Accuracy analysis
ret = rknn.accuracy_analysis(inputs=['./dog_224x224.jpg'])
```

<!-- source: EN PDF p23; unit 138 -->

### 2.14 Liste des dispositifs {#214-list-devices}

<!-- source: EN PDF p23; unit 139 -->

| API | list_devices |
| --- | --- |
| Descriptif | Liste des RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588. Note: Il existe actuellement deux modes de connexion de périphérique: ADB et NTB. Assurez-vous que leurs modes sont les mêmes lors de la connexion de plusieurs appareils. |
| Paramètre | Aucune. |
| Valeur de retour | Retourner la liste adb_devices et la liste ntb_devices. S'il n'y a pas de périphériques connectés à PC, il retournera deux listes vides. |

<!-- source: EN PDF p23; unit 140 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p23; unit 141 -->

```text
rknn.list_devices()
```

<!-- source: EN PDF p23; unit 142 -->

La liste des appareils ressemble à ce qui suit :

<!-- source: EN PDF p23; unit 143 -->

```text
*************************
all device(s) with adb mode:
VD46C3KM6N
*************************
```

<!-- source: EN PDF p23; unit 144 -->

### 2.15 Modèle RKNN chiffré d'exportation {#215-export-encrypted-rknn-model}

<!-- source: EN PDF p23; unit 145 -->

La fonction de cette interface est de chiffrer le modèle RKNN ordinaire et d'obtenir le modèle chiffré.

<!-- source: EN PDF p23; unit 146 -->

| API | export_encrypted_rknn_model |
| --- | --- |
| Descriptif | Le modèle RKNN commun est chiffré selon le niveau de chiffrement spécifié par l'utilisateur. Note: RV1103/RV1103B/RV1106/RV1106B/RK2118 n'est pas encore pris en charge. |
| Paramètre | input_model: Le chemin du modèle RKNN à crypter. |
| Paramètre | output_model: Enregistrer le chemin du modèle chiffré. La valeur par défaut est None, signifie que le {original_model_name}.crypt.rknn sera le chemin de sauvegarde du modèle chiffré. |
| Paramètre | crypt_level: Niveau de cryptographie, actuellement, niveau de support 1, 2 ou 3. La valeur par défaut est 1. Plus le niveau est élevé, plus la sécurité est élevée et plus le déchiffrement est long; au contraire, plus la sécurité est faible, plus le déchiffrement est rapide. |
| Valeur de retour | 0: Succès. |
| Valeur de retour | - C'est un échec. |

<!-- source: EN PDF p24; unit 148 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p24; unit 149 -->

```text
ret = rknn.export_encrypted_rknn_model('test.rknn')
```

<!-- source: EN PDF p24; unit 150 -->

### 2.16 Enregistrer l'opérateur personnalisé {#216-register-custom-operator}

<!-- source: EN PDF p24; unit 151 -->

La fonction de cette interface est d'enregistrer un opérateur personnalisé.

<!-- source: EN PDF p24; unit 152 -->

| API | reg_custom_op |
| --- | --- |
| Descriptif | Enregistrez l'opérateur personnalisé, uniquement pris en charge pour le modèle ONNX. |
| Paramètre | custom_op: Classe opérateur personnalisée. Pour l'utilisateur doit personnaliser un nouveau OP, qui n'est pas dans la spécification OP ONNX. Le op_type de ce nouveau OP est recommandé pour commencer par «cst», et les fonctions «shape_infer» et «compute» doivent être mises en œuvre par l'utilisateur. Note : La classe opérateur custom_op est uniquement utilisée pour la conversion et la génération de modèles RKNN avec opérateurs personnalisés. Lors du déploiement sur le côté de l'appareil, vous devez également vous référer au chapitre 5.5 du « Guide utilisateur SDK RKNN ». |
| Valeur de retour | 0: Succès. |
| Valeur de retour | - C'est un échec. |

<!-- source: EN PDF p24; unit 153 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p24; unit 154 -->

```text
import numpy as np
from rknn.api.custom_op import get_node_attr
class cstSoftmax:
  op_type = 'cstSoftmax'
  def shape_infer(self, node, in_shapes, in_dtypes):
    out_shapes = in_shapes.copy()
    out_dtypes = in_dtypes.copy()
    return out_shapes, out_dtypes
  def compute(self, node, inputs):
    x = inputs[0]
    axis = get_node_attr(node, 'axis')
    x_max = np.max(x, axis=axis, keepdims=True)
    tmp = np.exp(x - x_max)
    s = np.sum(tmp, axis=axis, keepdims=True)
    outputs = [tmp / s]
    return outputs

ret = rknn.reg_custom_op(cstSoftmax)
```

<!-- source: EN PDF p25; unit 155 -->

### 2.17 Générer un exemple de déploiement C++ {#217-generate-c-deployment-example}

<!-- source: EN PDF p25; unit 156 -->

| API | codegen |
| --- | --- |
| Descriptif | Générer un exemple de déploiement C++ |
| Paramètre | output_path : le répertoire de dossiers de sortie, l'utilisateur peut configurer le nom du répertoire |
| Paramètre | entrées : Remplit la liste de chemin de l'entrée du modèle. Il est permis de laisser le blanc. Le format de fichier valide est jpg/png/npy. Lorsque des fichiers npy sont utilisés comme entrée, les informations de dimension des données npy doivent être cohérentes avec les informations de dimension de l'entrée du modèle |
| Paramètre | écraser : Lorsque l'écrasement est défini à True, les fichiers du répertoire spécifié par output_path seront écrasés. La valeur par défaut est Faux |
| Valeur de retour | 0: Succès. |
| Valeur de retour | - C'est un échec. |

<!-- source: EN PDF p25; unit 157 -->

Le code de l'échantillon est le suivant:

<!-- source: EN PDF p25; unit 158 -->

```text
ret = rknn.codegen(output_path='./rknn_app_demo',
        inputs=['./mobilenet_v2/dog_224x224.jpg'],
        overwrite=True)
```

{% endraw %}
