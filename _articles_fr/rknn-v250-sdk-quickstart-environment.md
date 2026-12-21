---
title: 'RKNN2 V2.5.0 démarrage rapide 3: Toolkit, Android/Linux Runtime et compilateurs'
description: 'RKNN2 V2.5.0 démarrage rapide 3: Toolkit, Android/Linux Durée et compilateurs · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 démarrage rapide 3: Toolkit, Android/Linux Runtime et compilateurs'
translation_key: rknn-v250-sdk-quickstart-environment
slug: rknn-v250-sdk-quickstart-environment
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

**RKNN2 V2.5.0 démarrage rapide 3: Toolkit, Android/Linux Runtime et compilateurs**

[RKNN2 V2.5.0 démarrage rapide 4: conversion et déploiement de MobileNet](/fr/articles/rknn-v250-sdk-quickstart-mobilenet/)

[RKNN2 V2.5.0 démarrage rapide 5: détection et évaluation de la précision YOLOV5](/fr/articles/rknn-v250-sdk-quickstart-yolov5/)

[RKNN2 V2.5.0 swickstart 6: Docker, problèmes de démarrage et références](/fr/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

## 3. Préparation de l'environnement de l'hôte et du conseil {#3-host-and-board-environment-preparation}

### 3.1 Installer la trousse d'outils RKNN2 {#31-install-rknn-toolkit2}

Ce démarrage rapide ne couvre que le chemin d'installation recommandé de Conde + pip. Pour l'installation à base de Docker, veuillez consulter le chapitre 5.

#### 3.1.1 Installer l'environnement Python {#311-install-the-python-environment}

Si Python 3.8 (version recommandée) n'est pas installé sur votre système, ou s'il y a plusieurs versions de Python installées, il est recommandé d'utiliser Miniforge Conda pour créer un nouvel environnement Python 3.8.

Étape 1: Installer Miniforge Conde

Dans la fenêtre du terminal de l'ordinateur, exécutez la commande suivante pour vérifier si Miniforge Conda est installé. Si vous avez déjà installé, vous pouvez sauter cette étape.

```text
conda -V
# Reference output: conda 23.3.1, indicating that the Miniforge Conda version is 23.3.1
# If it shows 'conda: command not found', it means Miniforge Conda is not installed.
```

Si Miniforge Conde n'est pas installé, vous pouvez télécharger l'installateur Miniforge Conde depuis le lien suivant : https://github.com/conda-forge/miniforge/releases/download/25.3.0-1/Miniforge3-25.3.0-1-Linux-x86_64.sh

Ensuite, installez Miniforge Conda en utilisant la commande suivante :

```text
# Copy to the user directory
cp /path/to/Miniforge3-25.3.0-1-Linux-x86_64.sh ~

# Grant executable permissions
chmod 777 Miniforge3-25.3.0-1-Linux-x86_64.sh

# Run the installation script
bash Miniforge3-25.3.0-1-Linux-x86_64.sh
```

Étape 2: Créer l'environnement Python

Après avoir installé Miniforge Coda, exécutez la commande suivante dans la fenêtre du terminal sur l'ordinateur pour passer à l'environnement de base de Coda :

```text
source ~/miniforge3/bin/activate # The installation directory of Miniforge
# Upon success, the command prompt will change to the following form:
# (base) xxx@xxx:~$
```

Créer un environnement Python 3.8 nommé toollowline2 en utilisant la commande suivante :

```text
conda create -n toolkit2 python=3.8
```

Activer l'environnement toollowline2. RKNN-Toolkit2 sera installé dans cet environnement:

```text
conda activate toolkit2
# Upon success, the command prompt will change to the following form:
# (toolkit2) xxx@xxx:~$
```

Note : Les commandes Python suivantes sont exécutées par défaut dans l'environnement toollowline2.

#### 3.1.2 Installer RKNN-Toolkit2 {#312-install-rknn-toolkit2}

Après avoir activé l'environnement toollowline2, vous pouvez installer RKNN-Toolkit2 en utilisant la source de pip ou un paquet de roues locales.

Méthode 1: Installer via pip source

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

Méthode 2: Installation via un paquet de roues local

```text
# Switch to the rknn-toolkit2 directory
cd Projects/rknn-toolkit2/rknn-toolkit2

# Please choose the appropriate requirements file based on the Python version and processor architecture:
# where cpxx is the Python version
pip install -r packages/x86_64/requirements_cpxx.txt
# pip install -r packages/arm64/arm64_requirements_cpxx.txt

# Install RKNN-Toolkit2
# Please choose the appropriate wheel package file based on the Python version and processor architecture:
# where x.x.x is the RKNN-Toolkit2 version number, cpxx is the Python version
pip install packages/x86_64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
# pip install packages/arm64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_aarch64.manylinux2014_aarch64.whl
```

### 3.2 Vérifier l'installation de la boîte à outils {#32-verify-the-toolkit-installation}

Gardez l'environnement toolkit2 activé et exécutez :

```text
python -c "from rknn.api import RKNN; print('RKNN-Toolkit2 import OK')"
```

Si la sortie est :

```text
RKNN-Toolkit2 import OK
```

les passes de base Toolkit d'importation.

Si l'installation échoue, veuillez consulter la section 5.4.2 « RKNN-Toolkit2 Installation Issue » du document du guide de développement SDK RKNN2, qui fournit des solutions détaillées pour résoudre les défaillances d'installation d'environnement RKNN-Toolkit2.

### 3.3 Installer ou vérifier l'environnement RKNPU2 sur le conseil {#33-install-or-check-the-rknpu2-environment-on-the-board}

Avant de lancer la démo sur le tableau, assurez-vous que le pilote NPU, le service rknn_server et la bibliothèque Runtime sont correctement installés.

#### 3.3.1 Confirmer la version du pilote NPU {#331-confirm-the-npu-driver-version}

Vous pouvez exécuter la commande suivante sur le tableau pour interroger la version du pilote RKNPU2 :

```text
dmesg | grep -i rknpu
```

Comme le montre la figure suivante, la version actuelle du pilote RKNPU2 est 0.8.8.

![Figure source en anglais · PDF 16](/assets/images/rknn-v250/sdkquick/en/p016-figure-01.webp)

* Chiffre source en anglais · PDF 16*

Figure 3-1 Renseignements sur la version du pilote RKNPU2

Le firmware officiel des cartes de développement Rockchip installe toutes le pilote RKNPU2. Si la commande ci-dessus ne peut pas interroger la version du pilote NPU, vous pouvez utiliser un firmware tiers, qui peut ne pas avoir le pilote NPU installé. Si vous avez le code source du firmware, vous pouvez changer la valeur de l'option CONFIG_ROCKCHIP_RKNPU dans la configuration du noyau à 'y' pour intégrer le pilote NPU, puis recompiler le pilote du noyau et le flasher. Il est recommandé que la version du pilote RKNPU2 >= 0.9.8.

#### 3.3.2 Vérifier rknn_server et la bibliothèque Runtime {#332-check-rknn_server-and-the-runtime-library}

La fonction de débogage embarqué de RKNN-Toolkit2 exige que la carte ait installé l'environnement RKNPU2 et que le service rknn_server fonctionne. Si le tableau n'a pas installé rknn_server et la bibliothèque Runtime, ou si leurs versions sont incohérentes, vous devez réinstaller l'environnement RKNPU2.

Dans la plupart des cas, le tableau de développement est déjà équipé par défaut d'un environnement RKNPU2 compatible avec la version. Vous pouvez confirmer cela avec les commandes suivantes. (Si l'environnement RKNPU2 n'est pas installé ou si les versions ne sont pas cohérentes, veuillez suivre les étapes de la section 3.3.3 pour installer/mettre à jour l'environnement RKNPU2.)

**1. Conseil d'administration fonctionnant sur le système Android**

Vérifiez si l'environnement RKNPU2 est installé : si vous pouvez démarrer le service rknn_server, cela signifie que l'environnement RKNPU2 est déjà installé sur la carte.

```text
# Switch to the board
adb shell

# Start rknn_server
su
setenforce 0
/vendor/bin/rknn_server &
```

Si la sortie suivante est affichée, cela signifie que le service rknn_server a été démarré avec succès, ce qui indique que l'environnement RKNPU2 est installé.

```text
start rknn server, version: x.x.x
```

Vérifiez si les versions sont cohérentes:

```text
# Query rknn_server version
strings /vendor/bin/rknn_server | grep -i "rknn_server version"

# Query librknnrt.so library version
# For 64-bit systems
strings /vendor/lib64/librknnrt.so | grep -i "librknnrt version"
# For 32-bit systems
strings /vendor/lib/librknnrt.so | grep -i "librknnrt version"
```

Si la sortie suivante est affichée, cela signifie que la version rknn_server est x.x.x, et la version de librknnrt.so est x.x.x.

```text
rknn_server version: x.x.x
librknnrt version: x.x.x
```

**2. Le tableau fonctionne sur le système Linux**

Vérifiez si l'environnement RKNPU2 est installé : si vous pouvez démarrer le service rknn_server, cela signifie que l'environnement RKNPU2 est déjà installé sur la carte.

```text
# Switch to the board
adb shell

# Start rknn_server
restart_rknn.sh
```

Si la sortie suivante est affichée, cela signifie que le service rknn_server a été démarré avec succès, ce qui indique que l'environnement RKNPU2 est installé.

```text
start rknn server, version: x.x.x
```

Vérifiez si les versions sont cohérentes:

```text
# Query rknn_server version
strings /usr/bin/rknn_server | grep -i "rknn_server version"

# Query librknnrt.so library version
strings /usr/lib/librknnrt.so | grep -i "librknnrt version"
```

Si la sortie suivante est affichée, cela signifie que la version rknn_server est x.x.x, et la version de librknnrt.so est x.x.x.

```text
rknn_server version: x.x.x
librknnrt version: x.x.x
```

#### 3.3.3 Installer/Mettre à jour l'environnement RKNPU2 {#333-installupdate-the-rknpu2-environment}

Différents systèmes de panneaux nécessitent l'installation de différents environnements RKNPU2. Les sections suivantes présentent les méthodes d'installation de chaque système.

Remarque : Si vous avez déjà installé un environnement RKNPU2 compatible avec la version, vous pouvez sauter cette section.

**1. Conseil d'administration fonctionnant sur le système Android**

Passez au répertoire rknpu2, utilisez l'outil adb pour pousser les rknn_server et librknnrt.so correspondants vers le tableau, puis démarrez rknn_server. Consultez les commandes suivantes :

```text
# Switch to the rknpu2 directory
cd Projects/rknn-toolkit2/rknpu2

# Switch to root user permissions
adb root

# Remount the file system as read-write
adb remount

# Push the rknn_server executable
# Note: In a 64-bit Android system, BOARD_ARCH corresponds to the arm64 directory; in 32-bit systems, it corresponds to the arm directory.
adb push runtime/Android/rknn_server/${BOARD_ARCH}/rknn_server /vendor/bin/

# Push the librknnrt.so library
# For 64-bit systems
adb push runtime/Android/librknn_api/arm64-v8a/librknnrt.so /vendor/lib64/
# For 32-bit systems
adb push runtime/Android/librknn_api/armeabi-v7a/librknnrt.so /vendor/lib/

# Switch to the board
adb shell

# Grant executable permissions
chmod +x /vendor/bin/rknn_server

# Restart the rknn_server service
su
setenforce 0
/vendor/bin/rknn_server &
```

**2. Le tableau fonctionne sur le système Linux**

Passez au répertoire rknpu2, utilisez l'outil adb pour pousser les rknn_server et librknnrt.so correspondants vers le tableau, puis démarrez rknn_server. Consultez les commandes suivantes :

```text
# Switch to the rknpu2 directory
cd Projects/rknn-toolkit2/rknpu2

# Push rknn_server to the board
# Note: In 64-bit Linux systems, BOARD_ARCH corresponds to the aarch64 directory; in 32-bit systems, it corresponds to the armhf directory.
adb push runtime/Linux/rknn_server/${BOARD_ARCH}/usr/bin/* /usr/bin

# Push librknnrt.so
adb push runtime/Linux/librknn_api/${BOARD_ARCH}/librknnrt.so /usr/lib

# Switch to the board
adb shell

# Grant executable permissions
chmod +x /usr/bin/rknn_server
chmod +x /usr/bin/start_rknn.sh
chmod +x /usr/bin/restart_rknn.sh

# Restart the rknn_server service
restart_rknn.sh
```

### 3.4 Installer des outils de compilation {#34-install-compilation-tools}

#### 3.4.1 Installer CMake {#341-install-cmake}

Dans le terminal informatique, exécutez la commande suivante :

```text
# Update package list
sudo apt update

# Install cmake
sudo apt install cmake
```

#### 3.4.2 Installer les compilateurs {#342-install-compilers}

##### 3.4.2.1 Confirmer le type de système et l'architecture du Conseil du développement {#3421-confirm-the-system-type-and-architecture-of-the-development-board}

Pour plus de commodité, le reste du document utilise la « carte » pour se référer au côté de la carte de développement.

Étape 1: Confirmer le type de système de la carte

Dans le terminal informatique, exécutez la commande suivante :

```text
adb shell getprop ro.build.version.release
```

Si la sortie est un nombre (version Android), il indique que le tableau est en cours d'exécution sur le système Android.

```text
12
```

Sinon, le tableau fonctionne sur le système Linux.

```text
/bin/sh: getprop: not_found
```

Étape 2: Confirmer l'architecture système du tableau

Si le tableau est en cours d'exécution sur le système Android, vous pouvez exécuter la commande suivante sur l'ordinateur pour interroger l'architecture du système:

```text
adb shell getprop ro.product.cpu.abi
```

La sortie de référence de cette commande est la suivante, où arm64-v8a indique l'architecture ARM 64 bits, ABI version 8.

```text
arm64-v8a
```

Si le tableau est en cours d'exécution sur le système Linux, vous pouvez exécuter la commande suivante sur l'ordinateur pour interroger l'architecture du système :

```text
adb shell uname -a
```

La sortie de référence de cette commande est la suivante, où aarch64 indique l'architecture ARM 64 bits.

```text
Linux Rockchip 5.10.160 #183 SMP Tue Oct 24 18:52:11 CST 2023 aarch64 GNU/Linux
```

##### 3.4.2.2 Installer NDK sur le Conseil de développement du système Android {#3422-install-ndk-on-the-android-system-development-board}

Portée : Cette section s'applique aux tableaux de développement avec le système Android. Si le tableau est en cours d'exécution sur le système Linux, veuillez sauter cette section.

URL de téléchargement NDK (il est recommandé de télécharger la version r19c): https://dl.google.com/android/repository/android-ndk-r19c-linux-x86_64.zip

Extraire le logiciel

Il est recommandé d'extraire le logiciel NDK dans le dossier Projets. L'emplacement est le suivant:

```text
Projects
├── rknn-toolkit2
├── rknn_model_zoo
└── android-ndk-r19c # This path will be used when compiling the RKNN C Demo
```

À ce stade, le chemin vers le compilateur NDK est Projets/android-ndk-r19c .

##### 3.4.2.3 Installer le processeur croisé GCC sur le Linux System Development Board {#3423-install-the-gcc-cross-compiler-on-the-linux-system-development-board}

Portée : Cette section s'applique aux tableaux de développement avec le système Linux. Si le tableau est en cours d'exécution sur le système Android, veuillez sauter cette section.

URL de téléchargement de GCC

Le tableau est un système 64 bits : https://developer.arm.com/-/cdn-downloads/permalink/legacy-linaro-gnu-toolchains/6.3-2017.05/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz

Le tableau est un système 32 bits: https://developer.arm.com/-/cdn-downloads/permalink/legacy-linaro-gnu-toolchains/6.3-2017.05/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf.tar.xz

Extraire le logiciel

Il est recommandé d'extraire le logiciel GCC dans le dossier Projets. En prenant comme exemple le paquet GCC pour un système 64 bits, l'emplacement est le suivant:

```text
Projects
├── rknn-toolkit2
├── rknn_model_zoo
└── gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu # This path will be used when compiling the RKNN C Demo
```

À ce stade, le chemin menant au compilateur du CCG est Projects/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu .

### 3.5 Précontrôle de l'environnement {#35-environment-pre-check}

Avant de commencer la conversion du modèle, il est recommandé de procéder aux vérifications suivantes à la fois:

```text
# Toolkit
conda activate toolkit2
python -c "from rknn.api import RKNN; print('Toolkit OK')"

# Compilation tools
cmake --version

# Devices
adb devices
```

Si vous devez exécuter la démo RKNN C, confirmez également le chemin du compilateur selon le système de carte:

Conseil d'administration du système Android: confirmer le chemin NDK (par exemple, Projets/android-ndk-r19c);

Plan d'exploitation du système Linux : confirmer le chemin du compilateur GCC (p. ex., Projects/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu ).

{% endraw %}
