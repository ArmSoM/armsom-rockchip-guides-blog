---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — Construction, quantification hybride et exportation
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-toolkit-api-build-quantize-export
slug: rknn-v250-toolkit-api-build-quantize-export
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- boîte à outils
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — Construction, quantification hybride et exportation Exclusivité complète des paramètres, exemples et contraintes de la plate-forme
excerpt: RKNN-Toolkit2 Python API V2.5.0 — Construction, quantification hybride et exportation Exclusivité complète des paramètres, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-toolkit-api-build-quantize-export/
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

<!-- source EN p15 unit 75 -->

## 5 API de construction et de quantification de modèles {#5-model-building-and-quantization-apis}

<!-- source EN p15 unit 76 -->

### 5.1 Modèle de bâtiment RKNN {#51-building-rknn-model}

<!-- source EN p15 unit 77 -->

| API | construire |
| --- | --- |
| Descriptif | Construire le modèle RKNN correspondant selon le modèle importé. |
| Paramètre | do_quantization : Indique s'il faut quantifier le modèle. La valeur par défaut est Vrai. |
| Paramètre | dataset: Un ensemble de données d'entrée pour corriger les paramètres de quantification. Actuellement prend en charge le format de fichier texte, l'utilisateur peut placer le chemin de l'image ( jpg ou png ) ou le fichier npy qui est utilisé pour la rectification. Un chemin de fichier pour chaque ligne. Comme : a.jpg b.jpg ou a.npy b.npy S'il y a plusieurs entrées, les fichiers correspondants sont divisés par espace. Tel que : a.jpg a2.jpg b.jpg b2.jpg ou a.npy a2.npy b.npy b2.npy Note : Il est généralement recommandé de sélectionner l'image de quantification qui est compatible avec la scène de prédiction. |
| Paramètre | rknn_batch_size: Utilisez pour ajuster la taille du lot d'entrée. par défaut n'est Aucun. Si plus de 1, NPU peut inférencer plusieurs cadres d'image d'entrée ou données d'entrée dans une seule inférence. Par exemple, l'entrée originale de MobileNet est [1, 224, 224, 3], la forme de sortie est [1, 1001]. Lorsque rknn_batch_size est réglé à 4, la forme d'entrée de MobileNet devient [4, 224, 224, 3], la forme de sortie devient [4, 1001]. Remarque : 1. rknn_batch_size peut améliorer les performances (augmenter l'utilisation du noyau) uniquement sur les plates-formes multi-cœur NPU, de sorte que la valeur de rknn_batch_size est recommandée pour correspondre au nombre de cœurs NPU. 2. Après la modification de rknn_batch_size, la forme de l'entrée et de la sortie sera modifiée. Ainsi, les entrées de l'inférence doivent être définies pour corriger la taille. Il faut aussi traiter les produits retournés après traitement. |
| Paramètre | auto_hybrid : Indique s'il faut activer la quantification hybride automatique pour régler la précision ou le dépassement. La valeur par défaut est Faux, ce qui signifie qu'aucun ajustement n'est effectué. Lorsque le modèle est quantifié, l'activation de auto_hybrid convertira les opérations avec la distance cosine et la distance euclidienne en dessous des seuils spécifiés en calcul FP16 (actuellement seulement supporté pour la quantisation 'w8a8'). Lorsque le modèle n'est pas quantifié, l'activation de auto_hybrid convertira les opérations qui dépassent la plage de valeurs FP16 en calcul de INT16. Remarque : 1. Les seuils de distance cosine et euclidienne peuvent être configurés en utilisant auto_hybrid_cos_thresh et auto_hybrid_euc_thresh dans l'interface de configuration. |
| Valeur de retour | 0: Construisez avec succès. |
| Valeur de retour | -1: La construction a échoué. |

<!-- source EN p16 unit 78 -->

Le code de l'échantillon est le suivant:

<!-- source EN p16 unit 79 -->

```python
# Build and quantize RKNN model
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
```

<!-- source EN p16 unit 80 -->

### 5.2 Quantification hybride {#52-hybrid-quantization}

<!-- source EN p16 unit 81 -->

#### 5.2.1 hybrid_quantization_step1 {#521-hybrid_quantization_step1}

<!-- source EN p16 unit 82 -->

Lors de l'utilisation de la fonction de quantification hybride, l'interface principale appelée dans la première phase est hybrid_quantization_step1, qui est utilisé pour générer le fichier temporaire du modèle (.model), le fichier de données (.data) et le fichier de configuration de quantisation (.quantization.cfg). Les détails de l'interface sont les suivants :

<!-- source EN p16 unit 83 -->

| API | hybrid_quantization_step1 |
| --- | --- |
| Descriptif | Les fichiers de modèles temporaires correspondants, les fichiers de données et les profils de quantification sont générés selon le modèle original chargé. |
| Paramètre | ensemble de données: voir le modèle 5.1 de construction RKNN. |
| Paramètre | rknn_batch_size: voir le modèle 5.1 du bâtiment RKNN. |
| Paramètre | proposition: Générer des suggestions de configuration de quantification hybride. La valeur par défaut est Faux. |
| Paramètre | proposal_dataset_size: La taille de l'ensemble de données utilisé pour la proposition. La valeur par défaut est 1. Parce que la fonction de proposition prend du temps, donc la taille par défaut est 1. |
| Paramètre | custom_hybrid : Sélectionnez le sous-graphe de quantification hybride en fonction de plusieurs ensembles de noms d'entrée et de noms de sortie spécifiés par l'utilisateur. Le format est [[input0_name, output0_name], [input1_name, output1_name], ...]. La valeur par défaut est None. Note : Les noms d'entrée et de sortie doivent être choisis en fonction du fichier temporaire du modèle (.model). |
| Valeur de retour | 0: succès. |
| Valeur de retour | - 1 : échec. |

<!-- source EN p16 unit 84 -->

Le code de l'échantillon est le suivant:

<!-- source EN p16 unit 85 -->

```python
# Call hybrid_quantization_step1 to generate quantization config
ret = rknn.hybrid_quantization_step1(dataset='./dataset.txt')
```

<!-- source EN p16 unit 86 -->

#### 5.2.2 hybrid_quantization_step2 {#522-hybrid_quantization_step2}

<!-- source EN p16 unit 87 -->

Lors de l'utilisation de la fonction de quantification hybride, l'interface primaire pour générer un appel de phase de RKNN quantifié hybride est hybrid_quantization_step2. Les détails de l'interface sont les suivants:

<!-- source EN p16 unit 88 -->

| API | hybrid_quantization_step2 |
| --- | --- |
| Descriptif | Le fichier temporaire du modèle, le fichier de données, le profil de quantification et l'ensemble de données de correction sont reçus en tant qu'entrées, et le modèle RKNN quantisé hybride est généré. |
| Paramètre | model_input: Le chemin temporaire du fichier modèle (.model) généré dans le hybrid_quantization_step1. |
| Paramètre | data_input : Le chemin de fichier de données du modèle (.data) généré dans le hybrid_quantization_step1. |
| Paramètre | model_quantization_cfg : Chemin vers le fichier de configuration de quantification du modèle modifié (.quantization.cfg) généré par hybrid_quantization_step1. |
| Valeur de retour | 0: succès. |
| Valeur de retour | - 1 : échec. |

<!-- source EN p17 unit 90 -->

Le code de l'échantillon est le suivant:

<!-- source EN p17 unit 91 -->

```python
# Call hybrid_quantization_step2 to generate hybrid quantized RKNN model
ret = rknn.hybrid_quantization_step2(
               model_input='./ssd_mobilenet_v2.model',
               data_input='./ssd_mobilenet_v2.data',
               model_quantization_cfg='./ssd_mobilenet_v2.quantization.cfg')
```

<!-- source EN p18 unit 92 -->

## 6 Modèle RKNN d'exportation {#6-export-rknn-model}

<!-- source EN p18 unit 93 -->

Le modèle RKNN construit par l'interface ‘build-definition' peut être enregistré en tant que fichier, il peut être utilisé pour le déploiement du modèle.

<!-- source EN p18 unit 94 -->

| API | export_rknn |
| --- | --- |
| Descriptif | Enregistrer le modèle RKNN dans le fichier spécifié (suffixé avec ".rknn"). |
| Paramètre | export_path : le chemin du fichier de modèle RKNN généré. |
| Valeur de retour | 0: Exporter avec succès. |
| Valeur de retour | -1: L'exportation a échoué. |

<!-- source EN p18 unit 95 -->

Le code de l'échantillon est le suivant:

<!-- source EN p18 unit 96 -->

```python
# save the built RKNN model as a mobilenet_v1.rknn file in the current path
ret = rknn.export_rknn(export_path='./mobilenet_v1.rknn')
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Notes rédactionnelles : Les journaux d'exemples montrent encore SDK 1.5.2 et restent des exemples historiques, et non des mesures V2.5.0. La cellule Ubuntu20.04 Python diffère (chinois 3.8/3.9; anglais 3.8/3.8, également différent pour Debian11) ; la section ARM64 étiquette toujours Debian x64. Les valeurs de source sont conservées; vérifier le paquet d'installation réel. V2.5.0 ajoute le chapitre C++ codegen et raffine les stratégies de quantification et de mémoire ; les paramètres plus anciens n'ont pas remplacé la nouvelle source.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
