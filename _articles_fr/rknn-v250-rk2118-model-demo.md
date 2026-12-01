---
title: 'RK2118 NPU Quickstart, partie 4: conversion de modèle, entrées USB et résultats d''inférence'
description: 'RK2118 NPU quickstart, partie 4: conversion du modèle, entrées USB et résultats d''inférence · RKNN2 V2.5.0'
excerpt: 'RK2118 NPU Quickstart, partie 4: conversion de modèle, entrées USB et résultats d''inférence'
translation_key: rknn-v250-rk2118-model-demo
slug: rknn-v250-rk2118-model-demo
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RK2118
- RKNN
- Boîte à outils2
- Filetage RT
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence de la plate-forme pour RK_EVB1_RK2118G_V20 (RK2118) et son RT-Thread SDK correspondant. Aucune carte ArmSoM correspondante n'a été confirmée; ne transférez pas ces instructions directement à une autre SoC. Aucun noyau BSP ou Linux validé n'est spécifié et aucun test matériel ArmSoM n'a été effectué.

Source : local chinois et anglais RKNN2 RK2118 QuickStart V2.5.0; les numéros de section originaux sont conservés. Le chinois suit sa source; l'anglais, le russe et l'allemand suivent la source anglaise. Les noms de fichiers, URLs, commentaires et commandes en format PDF sont rejoins. La section 5.3 indique le point 3.1 pour le téléchargement du fil de travail, mais les étapes de téléchargement sont au 3.3.1. La commande Docker monte /rt-thread, tandis que la commande suivante utilise le chemin relatif rt-thread/...; vérifiez le répertoire de travail du conteneur. Cette divergence n'a pas été réécrite silencieusement. Les journaux d'échantillons, 45ms et les sorties de référence appartiennent à la source, et non aux tests ArmSoM. Les commandes d'installation non-découpées/dernières ne garantissent pas V2.5.0; vérifiez le SDK réel.

[Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

<!-- rk2118-series:start -->

**RK2118 série de démarrage rapide · 4/5**

[RK2118 NPU quickstart, partie 1: matériel, connexions et console série](/fr/articles/rknn-v250-rk2118-hardware/)

[RK2118 NPU quickstart, partie 2: environnement hôte et installation Toolkit2](/fr/articles/rknn-v250-rk2118-host-environment/)

[RK2118 NPU quickstart, partie 3: firmware RT-Thread et DSP](/fr/articles/rknn-v250-rk2118-firmware/)

**RK2118 NPU Quickstart, partie 4: conversion du modèle, entrées USB et résultats d'inférence**

[RK2118 NPU quickstart, partie 5: Docker, FAQ et références](/fr/articles/rknn-v250-rk2118-docker-faq/)

<!-- rk2118-series:end -->

{% raw %}

## 4. Exécuter des programmes d'exemples {#4-run-example-programs}

Ce chapitre présente comment exécuter rapidement un programme d'exemple au sein du conseil de développement. Il est divisé en trois parties:

- Introduction au SDK RKNN

- Conversion du modèle RKNN

- Comment utiliser la démo NPU

### 4.1 Introduction au SDK RKNN {#41-introduction-to-the-rknn-sdk}

L'inférence NPU RK2118 est effectuée par HIFI4 DSP0; CPU0 n'utilise pas directement le matériel NPU. Le code correspondant est divisé en trois parties:

```text
components/hifi4/samples/rk2118/npu_demo/ # DSP0 firmware project
| # (menuconfig: HIFI4 Project → npu Demo)
└── npu_demo_dsp0/
    └── src/rknn_api_test.c # Main test program on the DSP side; runs automatically at boot
components/hifi4/rtt/rknn_dsp_comm/ # CPU0-side service (rknn_demo_server)
                                        # Handshakes with the DSP and provides file I/O
components/hifi4/rtt/dsp_fw/npu_demo/ # DSP firmware for packaging
                                        # (dsp0.bin, updated automatically by the DSP build)
```

Le flux de données d'exécution est le suivant:

1. Après le démarrage du système, CPU0 charge le firmware DSP0 vers DSP0 et le démarre; rknn_demo_server devient prêt sur CPU0.

2. rknn_api_test.c sur DSP0 établit une poignée de main avec CPU0 par l'intermédiaire de la CIB, puis demande le fichier modèle ( check.rknn ) à partir du lecteur flash USB.

3. DSP0 appelle des API comme rknn_init et rknn_run pour effectuer une inférence sur le NPU.

4. CPU0 écrit la sortie d'inférence de retour sur le lecteur flash USB pour une comparaison élément par élément avec les données dorées sur le PC.

L'application côté CPU0 n'appelle pas directement les API RKNN. Toute la logique de test est située dans le firmware DSP0. Pour modifier la logique de test, rebâtir et emballer le firmware DSP; voir la section 3.3.3.

### 4.2 Conversion du modèle {#42-model-conversion}

Voici un exemple de MobileNetV1 pour expliquer comment convertir un modèle RKNN.

Saisissez le répertoire rt-thread/components/rknpu/examples/rknn_benchmark/res et exécutez le script convert.py. Le script convertit le modèle PB original en modèle RKNN:

```text
cd rt-thread/components/rknpu/examples/rknn_benchmark/res
python convert.py
```

Si la conversion réussit, mobilenetv1.rknn et dog.npy sont générés. dog.npy est le fichier d'entrée du modèle.

Remarque: Avant de préparer le lecteur flash USB dans la section suivante, renommer mobilenetv1.rknn en check.rknn et dog.npy en input_0.npy .

### 4.3 Comment utiliser la démo NPU {#43-how-to-use-the-npu-demo}

Ce qui suit utilise npu_demo comme exemple pour expliquer comment utiliser la démo NPU basée sur DSP.

#### 4.3.1 Méthode de fonctionnement {#431-running-method}

Après que le firmware est clignoté, DSP0 exécute automatiquement npu_demo pendant le démarrage du système; aucune commande ne doit être exécutée manuellement. Observez les journaux dans le port série. Tous les journaux ont le préfixe [DSP0 INFO].

#### 4.3.2 Préparation des fichiers sur la clé USB {#432-preparing-files-on-the-usb-flash-drive}

Préparez une clé USB formatée FAT32, placez les fichiers dans la structure de répertoire suivante, et insérez-les dans le port "USB 2.0 HOST" de la carte. Le système le monte automatiquement à /udisk :

```text
/udisk
└── golden/
    ├── check.rknn # Model file generated in Section 4.2
    └── t0/
        └── <input_tensor_name>.npy # One file for each model input
```

Exigences relatives aux fichiers d'entrée :

- Le fichier doit être un fichier NumPy .npy standard avec type de données flot32. Le nombre d'octets de données doit correspondre au nombre d'éléments d'entrée × 4. Le firmware effectue une validation stricte et signale l'inadéquation de la taille de l'entrée %d si la taille est incorrecte.

- Le nom du fichier doit être le nom du tenseur d'entrée du modèle, avec / , : , et . remplacé par _ . Par exemple, l'entrée du nom du tenseur :0 correspond à input_0.npy .

- Utilisez le nom du fichier imprimé dans le journal de série lors de la première exécution, comme le fichier de chargement : /udisk/golden/t0/xxx.npy .

- Le fichier .npy d'entrée est exporté de RKNN-Toolkit2 comme données dorées.

#### 4.3.3 Visionner les résultats {#433-viewing-the-results}

Les résultats sont disponibles en deux endroits :

1. Journal de série : Affiche les informations d'entrée/sortie du modèle, le temps de inférence NPU pour chaque itération, les valeurs minimales et maximales du tenseur de sortie, et les 16 premiers et derniers éléments. Le message rknn api test effectué indique que le test a été effectué avec succès.

2. Clé USB : La sortie complète est réécrite en tant que fichier flot32 à /udisk/golden/t0_`<output_tensor_name>`.npy (en utilisant les mêmes règles de nommage que ci-dessus). Il peut être lu directement avec NumPy et comparé élément par élément avec la sortie dorée sur le PC.

Extrait du journal de mesure source MobileNetV1 (pas un test ArmSoM):

```text
[DSP0 INFO] Read model file success: model_buffer = 0xA016CE80, model_size=...
[DSP0 INFO] index=0, name=input:0, n_dims=4, dims=[1, 224, 224, 3], ...
[DSP0 INFO] fmt=NHWC, w_stride=224, size_with_stride=301056, type=FP16
[DSP0 INFO] load file: /udisk/golden/t0/input_0.npy
[DSP0 INFO] Input 0 size check passed: 602112 bytes
[DSP0 INFO] NPU wait 0: Elapse Time = 45ms.
[DSP0 INFO] [0] MobilenetV1/Logits/SpatialSqueeze:0:
[DSP0 INFO] min = -8.1718752, max = 19.21875
```

Remarques :

- Pour remplacer le modèle, remplacer uniquement check.rknn et les fichiers .npy d'entrée sous t0/ sur la clé USB; la reconstruction du firmware n'est pas nécessaire.

- Pour modifier la logique de test, comme loop_count ou le commutateur de sauvegarde, rebâtir et emballer le firmware DSP; voir la section 3.3.3.

{% endraw %}
