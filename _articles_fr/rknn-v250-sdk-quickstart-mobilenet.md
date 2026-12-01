---
title: 'RKNN2 V2.5.0 Quickstart 4: Conversion et déploiement de MobileNet'
description: 'RKNN2 V2.5.0 Quickstart 4: Conversion et déploiement de MobileNet · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 Quickstart 4: Conversion et déploiement de MobileNet'
translation_key: rknn-v250-sdk-quickstart-mobilenet
slug: rknn-v250-sdk-quickstart-mobilenet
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

**RKNN2 V2.5.0 démarrage rapide 4: conversion et déploiement de MobileNet**

[RKNN2 V2.5.0 démarrage rapide 5: détection et évaluation de la précision YOLOV5](/fr/articles/rknn-v250-sdk-quickstart-yolov5/)

[RKNN2 V2.5.0 swickstart 6: Docker, problèmes de démarrage et références](/fr/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

## 4. Exécuter des modèles d'exemples {#4-run-example-models}

Ce chapitre utilise deux exemples, MobileNet (classification d'image) et YOLOV5 (détection d'objets), pour démontrer une boucle fermée minimale de "obtenir le modèle -> convertir -> exécuter à bord -> compiler et déployer -> exécuter à bord -> vérifier les résultats". Pour la configuration complète de conversion du modèle, les méthodes de quantification, l'évaluation de précision/performance/mémoire et la séquence d'appel API, veuillez consulter le document du guide de développement SDK RKNN2.

### 4.1 Exécuter l'exemple de classification d'image {#41-run-the-image-classification-example}

Cette section prend le modèle MobileNet comme exemple pour introduire la conversion, le fonctionnement à bord et le déploiement du modèle de classification d'image. L'exemple se trouve dans le répertoire examples/mobilenet.

#### 4.1.1 Convertir le modèle {#411-convert-the-model}

Passez au répertoire rknn_model_zoo/exemples/mobilenet/modèle et exécutez le script download_model.sh pour télécharger le modèle MobileNet ONNX :

```text
# Switch to the rknn_model_zoo/examples/mobilenet/model directory
cd Projects/rknn_model_zoo/examples/mobilenet/model

# Download the mobilenetv2-12.onnx model
./download_model.sh
```

Passez au répertoire rknn_model_zoo/exemples/mobilenet/python et exécutez le script mobilenet.py. Ce script convertit le modèle ONNX en modèle RKNN:

```text
# Switch to the rknn_model_zoo/examples/mobilenet/python directory
cd Projects/rknn_model_zoo/examples/mobilenet/python

# Usage: python mobilenet.py --model <onnx_model> --target <TARGET_PLATFORM> [--dtype <i8/fp>]
# Note: Here, the example is for the rk3588 platform. If using a different board, modify the platform type in the command accordingly
python mobilenet.py --model ../model/mobilenetv2-12.onnx --target rk3588
```

Lorsque --dtype est par défaut i8 (8 bits quantification) si omis, et fp ne signifie pas de quantification. Après la conversion, cette commande lance une inférence directement sur le simulateur de PC sans connecter le tableau de développement. Le modèle converti est enregistré par défaut sous la forme de examples/mobilenet/model/mobilenet_v2.rknn.

#### 4.1.2 Lancer la démo Python RKNN {#412-run-the-rknn-python-demo}

Inférence du simulateur : Sans le paramètre --npu_device_test, l'inférence fonctionne sur le simulateur PC. La commande est la même que dans la section 4.1.1, qui est adapté pour une vérification rapide sans carte.

Exécution à bord : Ajout du paramètre --npu_device_test pour exécuter une inférence sur le tableau par débogage à bord :

```text
python mobilenet.py --model ../model/mobilenetv2-12.onnx --target rk3588 --npu_device_test
```

Après l'exécution réussie du script, les résultats de la classification TOP5 seront affichés comme suit:

```text
-----TOP 5-----
[494] score=0.990035 class=n03017168 chime, bell, gong
[469] score=0.003907 class=n02939185 caldron, cauldron
[653] score=0.001089 class=n03764736 milk can
[747] score=0.000945 class=n04023962 punching bag, punch bag, punching ball,
punchball
[442] score=0.000712 class=n02825657 bell cote, bell cot
```

La valeur entre crochets est l'index de classe, le score est le score de confiance et la classe est le nom de classe.

#### 4.1.3 Lancer la démo RKNN C {#413-run-the-rknn-c-demo}

Pour exécuter une démo RKNN C, vous devez d'abord compiler le code source C/C++ dans un fichier exécutable, puis le pousser vers le tableau, et enfin le lancer sur le tableau. Avant de compiler, installez les outils de compilation d'abord (voir Section 3.4): configurez ANDROID_NDK_PATH au début du script build-android.sh pour les cartes Android, ou GCC_COMPILER au début du script build-linux.sh pour les cartes Linux. Pour les paramètres des scripts de compilation, reportez-vous à README.md dans chaque répertoire d'exemples.

**1. Compilation**

```text
# Board running on the Android system
# Note: configure ANDROID_NDK_PATH at the beginning of the build-android.sh script
cd Projects/rknn_model_zoo
./build-android.sh -t rk3588 -a arm64-v8a -d mobilenet

# Board running on the Linux system
# Note: configure GCC_COMPILER at the beginning of the build-linux.sh script
cd Projects/rknn_model_zoo
./build-linux.sh -t rk3588 -a aarch64 -d mobilenet
```

**2. Poussez les fichiers au conseil**

Après compilation, le fichier exécutable est situé dans le dossier rknn_mobilenet_demo sous le répertoire d'installation:

```text
# Board running on the Android system
adb root
adb push install/rk3588_android_arm64-v8a/rknn_mobilenet_demo /data/

# Board running on the Linux system
adb push install/rk3588_linux_aarch64/rknn_mobilenet_demo /userdata/
```

**3. Lancer la démo sur le conseil**

```text
# Switch to the board
adb shell

# Switch to the rknn_mobilenet_demo directory
# /data/rknn_mobilenet_demo for Android, /userdata/rknn_mobilenet_demo for Linux
cd /userdata/rknn_mobilenet_demo

# Set the library dependency environment
export LD_LIBRARY_PATH=./lib

# Run the executable file
# Usage: ./rknn_mobilenet_demo <model_path> <input_path>
./rknn_mobilenet_demo model/mobilenet_v2.rknn model/bell.jpg
```

La sortie est dans le même format TOP5 que dans la section 4.1.2.

{% endraw %}
