---
title: 'RKNN2 V2.5.0 démarrage rapide 5: détection et évaluation de la précision YOLOV5'
description: 'RKNN2 V2.5.0 démarrage rapide 5: détection et évaluation de la précision YOLOV5 · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 démarrage rapide 5: détection et évaluation de la précision YOLOV5'
translation_key: rknn-v250-sdk-quickstart-yolov5
slug: rknn-v250-sdk-quickstart-yolov5
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- RK3588
- RK3576
- V2.5.0
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Portée: RKNN2 V2.5.0 référence de plate-forme couvrant RK3562, la série RK3566/3568/3576/3588 et RV1126B. Une carte ArmSoM avec la même SoC a encore besoin d'un BSP, pilote NPU et Runtime correspondant; ne copiez pas directement la puissance de Rockchip EVB, USB ou firmware hypothèses. Les exigences relatives à l'hôte et au pilote sont énumérées ci-dessous. Aucune validation matérielle ArmSoM n'a été effectuée.

Adapté des sources locales de la version V2.5.0 chinoise et anglaise, en conservant les numéros de section. Le chinois utilise des chiffres chinois; l'anglais, le russe et l'allemand utilisent des chiffres anglais-source. Les enveloppes PDF, les tableaux et l'indentation de code sont restaurés. Les sorties d'exemple ne sont pas des tests ArmSoM.

[Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RKNN2 V2.5.0 démarrage rapide 1: flux de déploiement, plates-formes et dépôts SDK](/fr/articles/rknn-v250-sdk-quickstart-deployment-flow/)

[RKNN2 V2.5.0 démarrage rapide 2: connexion matérielle et contrôle ADB](/fr/articles/rknn-v250-sdk-quickstart-hardware/)

[RKNN2 V2.5.0 démarrage rapide 3: Toolkit, Android/Linux Runtime et compilateurs](/fr/articles/rknn-v250-sdk-quickstart-environment/)

[RKNN2 V2.5.0 démarrage rapide 4: conversion et déploiement de MobileNet](/fr/articles/rknn-v250-sdk-quickstart-mobilenet/)

**RKNN2 V2.5.0 démarrage rapide 5: détection et évaluation de la précision YOLOV5**

[RKNN2 V2.5.0 swickstart 6: Docker, problèmes de démarrage et références](/fr/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

### 4.2 Exécuter l'exemple de détection d'objets {#42-run-the-object-detection-example}

Cette section prend le modèle YOLOV5 comme exemple pour introduire la conversion, le fonctionnement à bord, le déploiement de la carte et l'évaluation de la précision du modèle de détection d'objets. L'exemple se trouve dans le répertoire examples/yolov5.

#### 4.2.1 Convertir le modèle {#421-convert-the-model}

Passez au répertoire rknn_model_zoo/exemples/yolov5/modèle et exécutez le script download_model.sh. Ce script téléchargera un modèle YOLOV5 ONNX disponible et le stockera dans le répertoire de modèles actuel. Se référer aux commandes suivantes :

```text
# Switch to the rknn_model_zoo/examples/yolov5/model directory
cd Projects/rknn_model_zoo/examples/yolov5/model

# Run the download_model.sh script to download the yolov5 ONNX model
# For example, the downloaded ONNX model is stored at model/yolov5s_relu.onnx
./download_model.sh
```

Passez au répertoire rknn_model_zoo/examples/yolov5/python et lancez le script convert.py. Ce script convertit le modèle ONNX original en modèle RKNN. Consultez les commandes suivantes :

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the convert.py script to convert the original ONNX model to RKNN format
# Usage: python convert.py model_path [rk3566|rk3588|rk3562] [i8/fp] [output_path]
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
```

Où i8 permet la quantification 8 bits. Une fois la conversion terminée, le fichier de modèle .rknn correspondant est généré dans le répertoire de modèle.

#### 4.2.2 Lancer la démo Python RKNN {#422-run-the-rknn-python-demo}

La démo Python RKNN exécute le modèle YOLOV5 sur la carte de développement via le débogage embarqué. Passez au répertoire rknn_model_zoo/examples/yolov5/python et exécutez le script yolov5.py :

```text
# Run the yolov5.py script to run the yolov5 model on the board
# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform} --img_show

# If the --img_show parameter is included, the result image will be displayed
# Note: Here, the example is for the rk3588 platform. If using a different board, modify the platform type in the command accordingly
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_show

# If you want to run the original onnx model on the computer first, you can use the following command
# Usage: python yolov5.py --model_path {onnx_model} --img_show
python yolov5.py --model_path ../model/yolov5s_relu.onnx --img_show
```

Après l'exécution réussie du script, les informations de sortie seront les suivantes. Dans ce contexte, le champ « classe » représente la catégorie prévue, « score » est le score de confiance, « (xmin, ymin) » sont les coordonnées du coin supérieur gauche de la boîte de détection, et « (xmax, ymax) » sont les coordonnées du coin inférieur droit de la boîte de détection.

```text
# class @ (xmin, ymin, xmax, ymax) score
person @ (209 244 286 506) 0.884
person @ (478 238 559 526) 0.868
person @ (110 238 230 534) 0.825
bus @ (94 129 553 468) 0.705
person @ (79 354 122 516) 0.339
```

L'image d'entrée par défaut est model/bus.jpg et l'image de résultat est comme indiqué ci-dessous:

![Figure source anglaise · PDF 27](/assets/images/rknn-v250/sdkquick/en/p027-figure-01.webp)

* Chiffre source anglais · PDF 27*

Figure 4-1 Résultats de visualisation de la démo Python RKNN

#### 4.2.3 Lancer la démo RKNN C {#423-run-the-rknn-c-demo}

Pour exécuter une démo RKNN C, vous devez d'abord compiler le code source C/C++ dans un fichier exécutable, puis le pousser vers le tableau, et enfin le lancer sur le tableau. Avant de compiler, installez les outils de compilation d'abord (voir Section 3.4): configurez ANDROID_NDK_PATH au début du script build-android.sh pour les cartes Android, ou GCC_COMPILER au début du script build-linux.sh pour les cartes Linux. Pour les paramètres des scripts de compilation, reportez-vous à README.md dans chaque répertoire d'exemples.

**1. Compilation**

```text
# Board running on the Android system
# Note: configure ANDROID_NDK_PATH at the beginning of the build-android.sh script
cd Projects/rknn_model_zoo
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5

# Board running on the Linux system
# Note: configure GCC_COMPILER at the beginning of the build-linux.sh script
cd Projects/rknn_model_zoo
./build-linux.sh -t rk3588 -a aarch64 -d yolov5
```

**2. Poussez les fichiers au conseil**

Après compilation, le fichier exécutable est situé dans le dossier rknn_yolov5_demo sous le répertoire d'installation:

```text
# Board running on the Android system
adb root
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo /data/

# Board running on the Linux system
adb push install/rk3588_linux_aarch64/rknn_yolov5_demo /userdata/
```

**3. Lancer la démo sur le conseil**

```text
# Switch to the board
adb shell

# Switch to the rknn_yolov5_demo directory
# /data/rknn_yolov5_demo for Android, /userdata/rknn_yolov5_demo for Linux
cd /userdata/rknn_yolov5_demo

# Set the library dependency environment
export LD_LIBRARY_PATH=./lib

# Run the executable file
# Usage: ./rknn_yolov5_demo <model_path> <input_path>
./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg
```

Par défaut, l'image de sortie est enregistrée sur le chemin rknn_yolov5_demo/out.png . Vous pouvez utiliser l'outil adb pour le tirer de la carte à la machine locale. Dans le terminal informatique local, exécutez la commande suivante :

```text
# Pull to the local current directory
adb pull /userdata/rknn_yolov5_demo/out.png .
```

L'image de sortie est la suivante:

![Figure source anglaise · PDF 29](/assets/images/rknn-v250/sdkquick/en/p029-figure-01.webp)

* Chiffre source anglais · PDF 29*

Figure 4-2 Résultats de la visualisation de la démo RKNN C

Pour la première course, vous devez seulement confirmer que la démo se termine normalement et génère out.png . Les résultats réels de la détection peuvent varier selon la version du modèle, l'image d'entrée et l'environnement d'exécution.

#### 4.2.4 Évaluation de l'exactitude des ensembles de données (facultatif) {#424-dataset-accuracy-evaluation-optional}

Le répertoire rknn_model_zoo/datasets stocke les ensembles de données pour l'évaluation de la précision. Vous devez d'abord télécharger l'ensemble de données d'évaluation et l'enregistrer dans ce répertoire. Par exemple, pour le modèle YOLOv5, l'ensemble de données COCO doit être téléchargé. Passez au répertoire rknn_model_zoo/datasets/COCO et lancez le script download_eval_dataset.py. Ce script va télécharger le jeu de données val2017 et le stocker dans le répertoire COCO actuel. Consultez les commandes suivantes :

```text
# Switch to the rknn_model_zoo/datasets/COCO directory
cd Projects/rknn_model_zoo/datasets/COCO

# Run the download_eval_dataset.py script to download the COCO dataset
python download_eval_dataset.py
```

Lors de l'évaluation de la précision des ensembles de données, vous devez spécifier le paramètre --coco_map_test et le chemin --img_folder . Consultez les commandes suivantes :

```text
# Please install pycocotools first
pip install pycocotools

# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the yolov5.py script
python yolov5.py \
    --model_path ../model/yolov5s_relu.rknn \
    --target rk3588 \
    --img_folder ../../../datasets/COCO/val2017 \
    --coco_map_test
```

Note: Pour l'analyse de précision au niveau du modèle (comparant les résultats d'inférence du modèle quantifié avec ceux du modèle à point flottant couche par couche), utilisez l'interface rknn.accuracy_analysis() de RKNN-Toolkit2. Pour plus de détails, consultez la section « Analyse de l'exactitude des modèles » du document du guide de développement du SDK RKNN2.

{% endraw %}
