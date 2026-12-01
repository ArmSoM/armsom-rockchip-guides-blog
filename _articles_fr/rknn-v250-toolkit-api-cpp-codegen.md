---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — Génération, construction et exécution d'exemples de déploiement C++
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-toolkit-api-cpp-codegen
slug: rknn-v250-toolkit-api-cpp-codegen
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- boîte à outils
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — Génération, construction et exécution d'exemples de déploiement C++ Exclusivité complète, exemples et contraintes de la plate-forme
excerpt: RKNN-Toolkit2 Python API V2.5.0 — Génération, construction et exécution d'exemples de déploiement C++ Exclusivité complète, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-toolkit-api-cpp-codegen/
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

<!-- source EN p27 unit 150 -->

## 10 Générer un exemple de déploiement C++ {#10-generate-c-deployment-example}

<!-- source EN p27 unit 151 -->

| API | codegen |
| --- | --- |
| Descriptif | Génére un exemple de déploiement C++ pour un modèle RKNN exporté. L'exemple passe par l'API RKNN C à copie zéro, rend compte de la performance et peut enregistrer les résultats de l'inférence en fichiers NPY. |
| Paramètre | output_path: Répertoire dans lequel générer le projet d'exemple C++. |
| Paramètre | entrées : Liste optionnelle des chemins de fichiers d'entrée du modèle. La valeur par défaut est None. Les fichiers JPG, JPEG, PNG et NPY sont pris en charge. Un chemin de chaîne unique est également accepté pour un modèle à entrée unique. Le nombre de fichiers doit correspondre au nombre d'entrées du modèle, et les fichiers doivent être commandés dans l'ordre d'entrée du modèle. La forme de chaque tableau NPY doit correspondre à la forme d'entrée du modèle original correspondant; un tableau NPY en quatre dimensions utilise la disposition NCHW. |
| Paramètre | écraser : Indique s'il faut écraser un répertoire output_path existant. La valeur par défaut est Faux. Si le répertoire existe et que cette valeur est Faux, l'API échoue. Si cette valeur est Vrai, le répertoire existant est supprimé avant que le projet ne soit régénéré. |
| Valeur de retour | 0: Succès. -1: Échec. |

<!-- source EN p27 unit 152 -->

### 10.1 Générer un exemple {#101-generate-an-example}

<!-- source EN p27 unit 153 -->

Appelez export_rknn avant d'appeler codegen. Dans l'exemple suivant, l'image spécifiée est utilisée pour exécuter le modèle une fois sur le PC. Les sorties sont enregistrées sous forme de données dorées pour la vérification côté périphérique, et la commande d'entrée par défaut est écrite à run.sh .

<!-- source EN p27 unit 154 -->

```python
# Export the RKNN model before generating the C++ deployment example.
ret = rknn.export_rknn('./mobilenet_v2.rknn')
if ret != 0:
    print('Export RKNN model failed!')
    exit(ret)

ret = rknn.codegen(output_path='./rknn_app_demo',
                  inputs=['./mobilenet_v2/dog_224x224.jpg'],
                  overwrite=True)
if ret != 0:
    print('Generate C++ demo failed!')
    exit(ret)
```

<!-- source EN p27 unit 155 -->

Pour un modèle multi-entrées, passez une liste contenant un fichier pour chaque entrée de modèle. Par exemple:

<!-- source EN p27 unit 156 -->

```python
ret = rknn.codegen(output_path='./rknn_app_demo',
                  inputs=['./input0.npy', './input1.npy'],
                  overwrite=True)
```

<!-- source EN p27 unit 157 -->

Si inputs=None , codegen génère toujours un projet C++ qui peut être utilisé pour les tests de performance, mais il ne génère pas de données d'entrée ou de sorties dorées. Le programme de l'appareil ne permet donc pas d'enregistrer ou de comparer les sorties à moins que des chemins d'entrée valides ne soient fournis au moment de l'exécution. L'argument de compilation de données n'est pas utilisé comme substitut de l'argument d'entrée de codegen.

<!-- source EN p28 unit 158 -->

### 10.2 Fichiers générés {#102-generated-files}

<!-- source EN p28 unit 159 -->

Après une génération réussie, output_path contient les fichiers et répertoires principaux suivants. Le répertoire de données est généré lorsque les entrées sont spécifiées.

<!-- source EN p28 unit 160 -->

```text
rknn_app_demo/
├── CMakeLists.txt
├── README.md / README_EN.md
├── build_linux.sh / build_android.sh
├── run.sh
├── src/ # RKNN C API inference example
├── libs/ # NPY, image resize, layout, and data type utilities
└── data/
    ├── inputs/ # Inputs prepared by codegen
    └── outputs/golden/ # FP32 reference outputs generated by the Python API
```

<!-- source EN p28 unit 161 -->

Pour les entrées d'image, OpenCV lit et redimensionne l'image pendant la génération. L'exemple C++ généré utilise stb pour lire l'image et effectue un redimensionnement de la boîte aux lettres lorsque sa taille ne correspond pas à l'entrée du modèle. Comme ces implémentations de traitement d'image diffèrent, la similitude cosine entre une sortie de périphérique et sa sortie dorée peut être inférieure à 0,9999. Pour les entrées de modèle qui ne peuvent pas utiliser directement une image, l'étape de génération convertit l'entrée en un fichier NPY FP32.

<!-- source EN p28 unit 162 -->

### 10.3 Construire et exécuter {#103-build-and-run}

<!-- source EN p28 unit 163 -->

Spécifiez d'abord le dépôt local RKNPU2. La construction Linux utilise un compilateur croisé. Pour RV1103/RV1103B/RV1106/RV1106B, définissez également GCC_COMPILER dans le préfixe de la chaîne d'outils. Définir ANDROID_NDK_PATH lors de la construction pour Android.

<!-- source EN p28 unit 164 -->

Le script de construction Linux prend en charge RV1103, RV1103B, RV1106, RV1106B, RV1126B, RK3562, RK3566, RK3568, RK3576, RK3588 et RK3588S. Le script de construction Android prend en charge RK3562, RK3566, RK3568, RK3576 et RK3588.

<!-- source EN p28 unit 165 -->

```text
cd ./rknn_app_demo
export RKNPU2=/path/to/rknpu2

# Linux; replace rk3562 with the actual target platform.
./build_linux.sh rk3562

# Android
export ANDROID_NDK_PATH=/path/to/android-ndk
./build_android.sh rk3562
```

<!-- source EN p28 unit 166 -->

Le répertoire de déploiement résultant est install/rknn_app_demo_Linux ou install/rknn_app_demo_Android . Poussez le répertoire entier sur le périphérique et exécutez le script généré :

<!-- source EN p28 unit 167 -->

```text
adb push ./install/rknn_app_demo_Linux /data/
adb shell
cd /data/rknn_app_demo_Linux
./run.sh
```

<!-- source EN p29 unit 168 -->

Sinon, invoquer l'exécutable directement :

<!-- source EN p29 unit 169 -->

```text
./rknn_app_demo <model_path> [input_paths] [repeat_times]
```

<!-- source EN p29 unit 170 -->

Si input_paths est omis, le programme n'exécute que l'inférence et ne rapporte que la performance; il n'enregistre pas les sorties.

<!-- source EN p29 unit 171 -->

Pour un modèle multi-entrées, joignez les chemins d'entrée avec # dans l'ordre d'entrée du modèle. Par exemple : ./data/inputs/input0.npy#./data/inputs/input1.npy .

<!-- source EN p29 unit 172 -->

repeat_times est un entier positif qui définit le nombre de boucles d'inférence. Pour régler le compte de boucle sans spécifier les entrées, passez une chaîne vide, par exemple : ./rknn_app_demo ./mobilenet_v2.rknn "" 100 .

<!-- source EN p29 unit 173 -->

Lorsque des entrées valides sont fournies, toutes les sorties sont enregistrées sous la forme de fichiers NPY FP32 dans des données/sorties/temps de run . Si une sortie de référence du même nom existe dans data/outputs/golden , le programme imprime également la similarité cosine entre les deux fichiers.

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Notes rédactionnelles : Les journaux d'exemples montrent encore SDK 1.5.2 et restent des exemples historiques, et non des mesures V2.5.0. La cellule Ubuntu20.04 Python diffère (chinois 3.8/3.9; anglais 3.8/3.8, également différent pour Debian11) ; la section ARM64 étiquette toujours Debian x64. Les valeurs de source sont conservées; vérifier le paquet d'installation réel. V2.5.0 ajoute le chapitre C++ codegen et raffine les stratégies de quantification et de mémoire ; les paramètres plus anciens n'ont pas remplacé la nouvelle source.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
