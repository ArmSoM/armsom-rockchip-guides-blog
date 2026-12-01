---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — Chargement de Caffe, TensorFlow, ONX et PyTorch
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-toolkit-api-model-loading
slug: rknn-v250-toolkit-api-model-loading
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- boîte à outils
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — Chargement de Caffe, TensorFlow, ONX et PyTorch
excerpt: RKNN-Toolkit2 Python API V2.5.0 — Chargement de Caffe, TensorFlow, ONX et PyTorch
permalink: /fr/articles/rknn-v250-toolkit-api-model-loading/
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

<!-- source EN p12 unit 47 -->

## 4 API de chargement de modèles {#4-model-loading-apis}

<!-- source EN p12 unit 48 -->

RKNN-Toolkit2 prend actuellement en charge la charge des modèles non-RKNN de Caffe, TensorFlow, TensorFlow Lite, ONNX, DarkNet, PyTorch. Il existe différentes interfaces d'appel pour le chargement des modèles, les interfaces de chargement sont décrites en détail ci-dessous.

<!-- source EN p12 unit 49 -->

### 4.1 Chargement du modèle Caffe {#41-loading-caffe-model}

<!-- source EN p12 unit 50 -->

| API | load_caffe |
| --- | --- |
| Descriptif | Modèle de charge Caffe. (Non disponible en ARM64) |
| Paramètre | modèle: Le chemin du fichier de structure de modèle Caffe (suffixé avec ".prototxt" ). |
| Paramètre | blobs: Le chemin du fichier de données binaires Caffe model (suffixé avec ".caffemodel"). |
| Paramètre | input_name: Lorsque le modèle Caffe a plusieurs entrées, vous pouvez spécifier l'ordre des noms de calques d'entrée à travers ce paramètre, comme ['input1','input2','input3'], mais noter que le nom doit être cohérent avec le nom d'entrée du modèle;La valeur par défaut est None, signifie que la séquence est automatiquement donnée par le fichier modèle Caffe (file suffix with .prototxt). |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source EN p12 unit 51 -->

Le code de l'échantillon est le suivant:

<!-- source EN p12 unit 52 -->

```python
# Load the mobilenet_v2 Caffe model in the current path
ret = rknn.load_caffe(model='./mobilenet_v2.prototxt',
                     blobs='./mobilenet_v2.caffemodel')
```

<!-- source EN p12 unit 53 -->

### 4.2 Chargement du modèle TensorFlow {#42-loading-tensorflow-model}

<!-- source EN p12 unit 54 -->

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

<!-- source EN p13 unit 56 -->

Le code de l'échantillon est le suivant:

<!-- source EN p13 unit 57 -->

```python
# Load ssd_mobilenet_v1_coco_2017_11_17 TF model in the current path
ret = rknn.load_tensorflow(tf_pb='./ssd_mobilenet_v1_coco_2017_11_17.pb',
                         inputs=['Preprocessor/sub'],
                         outputs=['concat', 'concat_1'],
                         input_size_list=[[300, 300, 3]])
```

<!-- source EN p13 unit 58 -->

### 4.3 Modèle TensorFlow Lite de chargement {#43-loading-tensorflow-lite-model}

<!-- source EN p13 unit 59 -->

| API | load_tflite |
| --- | --- |
| Descriptif | Modèle TensorFlow Lite. (Non disponible en ARM64) |
| Paramètre | model: Le chemin du fichier modèle TensorFlow Lite (suffixé avec ".tflite"). |
| Paramètre | input_is_nchw : Si la mise en page d'entrée du modèle est déjà NCHW. La valeur par défaut est False, c'est-à-dire que la mise en page par défaut est NHWC. |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source EN p13 unit 60 -->

Le code de l'échantillon est le suivant:

<!-- source EN p13 unit 61 -->

```python
# Load the mobilenet_v1 TF-Lite model in the current path
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

<!-- source EN p13 unit 62 -->

### 4.4 Chargement du modèle ONNX {#44-loading-onnx-model}

<!-- source EN p13 unit 63 -->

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

<!-- source EN p14 unit 65 -->

Le code de l'échantillon est le suivant:

<!-- source EN p14 unit 66 -->

```python
# Load the arcface onnx model in the current path
ret = rknn.load_onnx(model='./arcface.onnx')
```

<!-- source EN p14 unit 67 -->

### 4.5 Chargement du modèle DarkNet {#45-loading-darknet-model}

<!-- source EN p14 unit 68 -->

| API | load_darknet |
| --- | --- |
| Descriptif | Chargez le modèle DarkNet. (Non disponible en ARM64) |
| Paramètre | model: Le chemin du fichier de structure du modèle DarkNet (suffixé par ".cfg"). |
| Paramètre | poids: Le chemin du fichier de poids (suffixé avec ".weight"). |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source EN p14 unit 69 -->

Le code de l'échantillon est le suivant:

<!-- source EN p14 unit 70 -->

```python
# Load the yolov3-tiny DarkNet model in the current path
ret = rknn.load_darknet(model='./yolov3-tiny.cfg',
                       weight= './yolov3.weights')
```

<!-- source EN p14 unit 71 -->

### 4.6 Chargement du modèle PyTorch {#46-loading-pytorch-model}

<!-- source EN p14 unit 72 -->

| API | load_pytorch |
| --- | --- |
| Descriptif | Charger le modèle PyTorch. Soutenez le modèle de formation de connaissance quantique (QAT), mais devez mettre à jour la version de torche à « 1,9.0 » ou plus. |
| Paramètre | modèle: Le chemin du fichier de structure de modèle PyTorch (suffixé avec ".pt"), et besoin d'un modèle au format torchescript. |
| Paramètre | input_size_list : Les formes du nœud d'entrée, toutes les formes d'entrée sont placées dans une liste. |
| Valeur de retour | 0: Importer avec succès. |
| Valeur de retour | -1: L'importation a échoué. |

<!-- source EN p14 unit 73 -->

Le code de l'échantillon est le suivant:

<!-- source EN p14 unit 74 -->

```python
# Load the PyTorch model resnet18 in the current path
ret = rknn.load_pytorch(model='./resnet18.pt',
                       input_size_list=[[1,3,224,224]])
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Notes rédactionnelles : Les journaux d'exemples montrent encore SDK 1.5.2 et restent des exemples historiques, et non des mesures V2.5.0. La cellule Ubuntu20.04 Python diffère (chinois 3.8/3.9; anglais 3.8/3.8, également différent pour Debian11) ; la section ARM64 étiquette toujours Debian x64. Les valeurs de source sont conservées; vérifier le paquet d'installation réel. V2.5.0 ajoute le chapitre C++ codegen et raffine les stratégies de quantification et de mémoire ; les paramètres plus anciens n'ont pas remplacé la nouvelle source.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
