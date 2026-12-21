---
title: 'RV1103/RV1106 RKNN démarrage rapide 4: conversion YOLOV5, déploiement Python et C'
description: 'RV1103/RV1106 RKNN Quickstart 4: conversion YOLOV5, déploiement Python et C · RKNN2 V2.5.0'
excerpt: 'RV1103/RV1106 RKNN démarrage rapide 4: conversion YOLOV5, déploiement Python et C'
translation_key: rknn-v250-rv1106-yolov5
slug: rknn-v250-rv1106-yolov5
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- RV1103
- RV1106
- Mini Durée
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence plate-forme pour le démarrage rapide RKNN2 V2.5.0 RV1103/RV1103B/RV1106/RV1106B, en utilisant le pilote SDK, le pilote RKNPU2 et le librknnmrt.so correspondant. Aucune carte ArmSoM correspondante n'a été confirmée. Les sorties de log et d'inférence source Linux 5.10.160 sont des exemples, et non des tests matériels ArmSoM. Vérifiez la puissance, les connexions et les pilotes contre le BSP de la carte réelle.

Source: PDFs locaux en chinois et anglais V2.5.0. Le chinois utilise le texte et les chiffres chinois; l'anglais, le russe et l'allemand utilisent la source anglaise. Tous les chapitres techniques, commandes et tableaux sont conservés; les enveloppements de ligne PDF et l'indentation répertoire-arbre sont restaurés. Un pilote plus âgé dans un journal d'échantillons n'est pas la version recommandée; voir la recommandation de source ci-dessous. Vérifiez les téléchargements non appuyés et les installations de pip en fonction du SDK réel.

[Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RV1103/RV1106 RKNN démarrage rapide 1: flux de déploiement, plates-formes et dépôts](/fr/articles/rknn-v250-rv1106-deployment-flow/)

[RV1103/RV1106 RKNN démarrage rapide 2 : connexions matérielles et contrôles des appareils](/fr/articles/rknn-v250-rv1106-hardware/)

[RV1103/RV1106 RKNN démarrage rapide 3: environnement hôte et mini-temps de fonctionnement](/fr/articles/rknn-v250-rv1106-host-runtime/)

**RV1103/RV1106 RKNN démarrage rapide 4: conversion YOLOV5, déploiement Python et C**

[RV1103/RV1106 RKNN Quickstart 5: Docker, numéros et références de première sortie](/fr/articles/rknn-v250-rv1106-docker-faq/)

{% raw %}

## 4. Lancer le premier modèle général {#4-run-the-first-general-model}

Ce chapitre utilise RV1106 et YOLOv5 comme exemples pour compléter l'acquisition de modèles, la conversion de modèles RKNN, l'inférence de bord Python et le déploiement côté carte C/C++.

Note : Les paramètres et l'utilisation peuvent différer d'un modèle Zoo à l'autre. Suivez le README.md dans le répertoire d'exemples correspondant.

### 4.1 Obtenir l'exemple et le modèle {#41-obtain-the-example-and-model}

RKNN Model Zoo fournit un code d'exemple pour les modèles communs. La structure du répertoire du projet est la suivante:

```text
rknn_model_zoo
├── 3rdparty # Third-party libraries
├── datasets # Datasets
├── examples # Example code
├── utils # Common utilities, such as file operations and drawing
├── build-android.sh # Build script for Android development boards
├── build-linux.sh # Build script for Linux development boards
└── ...
```

Prendre YOLOV5 comme exemple:

```text
rknn_model_zoo
├── examples
│   └── yolov5
│       ├── cpp # C/C++ example code
│       ├── model # Models, test images, and other files
│       ├── python # Model conversion script and Python example code
│       └── README.md
└── ...
```

Passez au répertoire du modèle et exécutez download_model.sh pour télécharger le modèle YOLOV5 ONNX:

```text
cd Projects/rknn_model_zoo/examples/yolov5/model

# Download the yolov5 ONNX model
# Example download result: model/yolov5s_relu.onnx
./download_model.sh
```

### 4.2 Convertir le modèle {#42-convert-the-model}

Passez au répertoire d'exemples YOLOV5 Python et utilisez convert.py pour convertir le modèle ONNX en modèle RKNN :

```text
cd Projects/rknn_model_zoo/examples/yolov5/python

# Usage: python convert.py model_path [rv1103|rv1103b|rv1106|rv1106b] [i8/fp] [output_path]
python convert.py ../model/yolov5s_relu.onnx rv1106 i8 ../model/yolov5s_relu.rknn
```

Note: Les modèles RKNN générés pour RV1103/RV1106 ne peuvent pas être partagés avec RV1103B/RV1106B. Lorsque vous utilisez une autre carte de développement, modifiez le paramètre de la plate-forme dans la commande en conséquence.

### 4.3 Lancer la démo Python RKNN {#43-run-the-rknn-python-demo}

La démo Python RKNN peut exécuter le modèle RKNN YOLOV5 converti sur la carte par le débogage à bord:

```text
cd Projects/rknn_model_zoo/examples/yolov5/python

# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform} --img_show
# --img_show displays the result image
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rv1106 --img_show
```

Si vous voulez exécuter le modèle ONNX original sur l'ordinateur en premier, exécutez :

```text
python yolov5.py --model_path ../model/yolov5s_relu.onnx --img_show
```

L'image d'entrée par défaut est model/bus.jpg . La sortie est indiquée ci-dessous :

![Chiffre source en anglais · PDF 22](/assets/images/rknn-v250/rv1106/en/p022-figure-01.webp)

* Chiffre source en anglais · PDF 22*

Figure 4-1 Image de sortie de démonstration de Python RKNN

Si la démo Python complète l'inférence avec succès, la conversion du modèle de base, la connexion ADB, rknn_server et le chemin Mini Runtime côté carte ont été vérifiés.

### 4.4 Compiler et déployer la démo RKNN C {#44-compile-and-deploy-the-rknn-c-demo}

La démo Python et la démo C utilisent le même modèle RKNN converti, de sorte que les sections 4.1 et 4.2 n'ont pas besoin d'être répétées.

Pour exécuter la démo complète RKNN C, compilez le code source C/C++ dans un exécutable, puis poussez les bibliothèques exécutables, modèle, test d'image et dépendance vers le tableau.

#### 4.4.1 Compilation {#441-compilation}

Prenez comme exemple RV1106 exécutant Linux avec l'architecture armhf. RV1103/RV1103B sont également des tableaux de développement Linux.

Avant d'exécuter build-linux.sh , spécifiez le chemin de compilateur croisé GCC local. Ajouter la ligne suivante au début de build-linux.sh :

```text
GCC_COMPILER=Projects/arm-rockchip831-linux-uclibcgnueabihf/bin/arm-rockchip831-linux-uclibcgnueabihf
```

Puis compilez :

```text
cd Projects/rknn_model_zoo

# Usage: ./build-linux.sh -t <target> -a <arch> -d <build_demo_name> [-b <build_type>] [-m]
# -t : target (rv1103/rv1106); rv1103b/rv1106b and rv1103/rv1106 can share code other than models
# -a : arch (aarch64/armhf)
# -d : demo name, corresponding to a subdirectory under examples, such as yolov5 or mobilenet
# -b : build_type(Debug/Release)
# -m : enable address sanitizer; build_type must be set to Debug
./build-linux.sh -t rv1106 -a armhf -d yolov5
```

#### 4.4.2 Pousse les fichiers à la carte {#442-push-files-to-the-board}

Après compilation, un dossier d'installation est généré sous rknn_model_zoo . Il contient les bibliothèques exécutables, de dépendance, de modèle et d'image de test. La structure du répertoire est similaire à celle qui suit:

```text
install
└── rv1106_linux_armhf
    └── rknn_yolov5_demo
        ├── lib
        ├── model
        └── rknn_yolov5_demo
```

Poussez le répertoire de démonstration entier sur le tableau :

```text
cd Projects/rknn_model_zoo

# For different models and platforms, select the corresponding path under install
adb push install/rv1106_linux_armhf/rknn_yolov5_demo /data/
```

### 4.5 Exécuter sur le tableau et vérifier la sortie {#45-run-on-the-board-and-verify-the-output}

Entrez le tableau et exécutez l'exécutable :

```text
adb shell

cd /data/rknn_yolov5_demo/

# Set the dependency library environment
export LD_LIBRARY_PATH=/data/rknn_yolov5_demo/lib

# Usage: ./rknn_yolov5_demo <model_path> <input_path>
./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg
```

Par défaut, l'image de sortie est enregistrée sous rknn_yolov5_demo/out.png . Exécutez la commande suivante sur l'ordinateur pour tirer le résultat :

```text
adb pull /data/rknn_yolov5_demo/out.png .
```

L'image de sortie est montrée ci-dessous :

![Figure source anglaise · PDF 25](/assets/images/rknn-v250/rv1106/en/p025-figure-01.webp)

* Chiffre source en anglais · PDF 25*

Figure 4-2 Image de sortie de démonstration RKNN C

Si out.png peut être généré et tiré avec succès, la première vérification de la compilation C/C++, du déploiement des fichiers, du chargement Mini Runtime et de l'inférence côté carte est terminée.

### 4.6 Évaluation de l'exactitude des ensembles de données (facultatif) {#46-dataset-accuracy-evaluation-optional}

Le répertoire rknn_model_zoo/datasets est utilisé pour stocker les ensembles de données pour l'évaluation de la précision. Pour YOLOv5, téléchargez d'abord l'ensemble de données de validation COCO.

```text
cd Projects/rknn_model_zoo/datasets/COCO

# Download the val2017 dataset
python download_eval_dataset.py
```

Pour effectuer l'évaluation de la précision des ensembles de données, installez des pycotools et spécifiez le mode d'évaluation et le chemin de l'ensemble de données en utilisant --coco_map_test et --img_folder :

```text
pip install pycocotools

cd Projects/rknn_model_zoo/examples/yolov5/python

python yolov5.py \
    --model_path ../model/yolov5s_relu.rknn \
    --target rv1106 \
    --img_folder ../../../datasets/COCO/val2017 \
    --coco_map_test
```

{% endraw %}
