---
title: 'Rockchip RKNN SDK Début rapide : conversion du modèle, déploiement de la carte et Docker'
description: Compléter V2.3.2 guide pour les connexions de carte, Miniforge, Toolkit2, RKNPU2, YOLOV5 Python/C exemples, évaluation de la précision et Docker dépannage.
translation_key: 091-rockchip-rknn-sdk-quick-start
slug: 091-rockchip-rknn-sdk-quick-start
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
- RK3588
- RK3576
- Boîte à outils2
- NPU
keywords: ArmSoM Rockchip RKNN SDK Toolkit2 RKNPU2 YOLOV5
excerpt: Compléter V2.3.2 guide pour les connexions de carte, Miniforge, Toolkit2, RKNPU2, YOLOV5 Python/C exemples, évaluation de la précision et Docker dépannage.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RKNN SDK Début rapide : conversion du modèle, déploiement de la carte et Docker

## applicabilité et source de ArmSoM {#armsom-applicability-and-source}

C'est une référence de plateforme Rockchip, pas un rapport de test ArmSoM. Sources : RK-JC-YF-416, RKNN SDK V2.3.2, 27 pages en chinois et 29 pages en anglais. Le chinois suit sa source; l'anglais suit sa source et est traduit en russe et en allemand. Le chinois utilise les 16 chiffres chinois PDF; l'anglais/russe/allemand utilise les 16 originaux anglais PDF. Les cartes de référence Rockchip photographiées, les connecteurs et les adaptateurs d'alimentation ne sont pas des spécifications ArmSoM board; ne pas appliquer 12V-2A/12V-3A directement au matériel ArmSoM. La source énumère les séries RK3562, RK3566/3568/3576/3588 et RV1126B, mais ne spécifie pas une combinaison ArmSoM sdK/BSP, firmware ou noyau. Vérifier la puissance, OTG/adb, pilote NPU et la compatibilité Toolkit2/Server/Runtime. Linux 5.10.160, pilote 0.8.8, détections et journaux sont des exemples sources. Aucune commande d'installation/debug ni aucun test de matériel/performance n'ont été exécutés. V2.3.2 est l'instantané source, et non une revendication concernant la dernière version.

> Sécurité et note éditoriale : les commandes sources incluent root, adb remount, setenforce 0, adhésion de groupe docker et --privileged. Ces paramètres affectent les limites de sécurité des appareils et des hôtes; ils sont conservés références sources, et non des instructions validées pour l'utilisation de la production. Voir les notes éditoriales pour les différences de version, de chemin et de numérotation et les journaux d'erreurs de capture d'écran. Les options de commande risquées n'ont pas été réécrites en silence.

[NOTES EDITORIELS](/docs/rockchip-rknn-sdk-quick-start/EDITORIAL-NOTES.md) · [Docs ArmSoM](https://docs.armsom.org/)


<!-- source: EN PDF p3; unit 0 -->

## 1 Présentation {#1-introduction}

<!-- source: EN PDF p3; unit 1 -->

Ce document fournit une introduction détaillée pour les débutants sur la façon d'utiliser rapidement RKNN-Toolkit2 sur un ordinateur pour effectuer la conversion du modèle et le déployer sur une carte de développement Rockchip utilisant RKNPU2. Les exemples utilisés dans ce document sont intégrés dans le zoo modèle RKNN.

<!-- source: EN PDF p3; unit 2 -->

Plateformes prises en charge: RK3562, série RK3566, série RK3568, série RK3576, série RK3588, série RV1126B.

<!-- source: EN PDF p3; unit 3 -->

## 2 Préparer le Conseil du développement {#2-prepare-development-board}

<!-- source: EN PDF p3; unit 4 -->

Ce chapitre explique comment connecter le tableau de développement à un ordinateur, divisé en deux parties :

<!-- source: EN PDF p3; unit 5 -->

Introduction au Conseil de développement et outils de connexion

<!-- source: EN PDF p3; unit 6 -->

Connecter le Conseil de développement à l'ordinateur

<!-- source: EN PDF p3; unit 7 -->

### 2.1 Introduction au conseil de développement et aux outils de connexion {#21-introduction-to-development-board-and-connection-tools}

<!-- source: EN PDF p3; unit 8 -->

1\. Conseil du développement

<!-- source: EN PDF p4; unit 9 -->

![Figure technique de la source anglaise, page 4](/docs/rockchip-rknn-sdk-quick-start/assets/en-p004-figure-01.webp)

<!-- source: EN PDF p4; unit 10 -->

Figure 2-1 Tableau de développement RK3562

<!-- source: EN PDF p4; unit 11 -->

![Figure technique de la source anglaise, page 4](/docs/rockchip-rknn-sdk-quick-start/assets/en-p004-figure-02.webp)

<!-- source: EN PDF p4; unit 12 -->

Figure 2-2 Tableau de développement RK3566

<!-- source: EN PDF p5; unit 13 -->

![Figure technique de la source anglaise, page 5](/docs/rockchip-rknn-sdk-quick-start/assets/en-p005-figure-01.webp)

<!-- source: EN PDF p5; unit 14 -->

Figure 2-3 Tableau de développement RK3568

<!-- source: EN PDF p5; unit 15 -->

![Figure technique de la source anglaise, page 5](/docs/rockchip-rknn-sdk-quick-start/assets/en-p005-figure-02.webp)

<!-- source: EN PDF p5; unit 16 -->

Figure 2-4 Tableau de développement RK3588

<!-- source: EN PDF p6; unit 17 -->

![Figure technique tirée de la source anglaise, page 6](/docs/rockchip-rknn-sdk-quick-start/assets/en-p006-figure-01.webp)

<!-- source: EN PDF p6; unit 18 -->

Figure 2-5 Tableau de développement RK3576

<!-- source: EN PDF p6; unit 19 -->

![Figure technique tirée de la source anglaise, page 6](/docs/rockchip-rknn-sdk-quick-start/assets/en-p006-figure-02.webp)

<!-- source: EN PDF p6; unit 20 -->

Figure 2-6 Tableau de développement RV1126B

<!-- source: EN PDF p7; unit 21 -->

![Figure technique de la source anglaise, page 7](/docs/rockchip-rknn-sdk-quick-start/assets/en-p007-figure-01.webp)

<!-- source: EN PDF p7; unit 22 -->

Figure 2-7 Tableau de développement RV1126B (vue latérale)

<!-- source: EN PDF p7; unit 23 -->

2\. Câble de données pour connecter carte de développement et ordinateur

<!-- source: EN PDF p7; unit 24 -->

![Figure technique de la source anglaise, page 7](/docs/rockchip-rknn-sdk-quick-start/assets/en-p007-figure-02.webp)

<!-- source: EN PDF p7; unit 25 -->

Figure 2-8 Câble de données USB-A (pour RK3562/RK3568)

<!-- source: EN PDF p7; unit 26 -->

![Figure technique de la source anglaise, page 7](/docs/rockchip-rknn-sdk-quick-start/assets/en-p007-figure-03.webp)

<!-- source: EN PDF p7; unit 27 -->

Figure 2-9 Câble de données Micro USB (pour carte de développement RK3566)

<!-- source: EN PDF p8; unit 28 -->

![Figure technique de la source anglaise, page 8](/docs/rockchip-rknn-sdk-quick-start/assets/en-p008-figure-01.webp)

<!-- source: EN PDF p8; unit 29 -->

Figure 2-10 Câble de données USB-C (pour carte de développement RK3576/RK3588)

<!-- source: EN PDF p8; unit 30 -->

3\. Adaptateur d'alimentation

<!-- source: EN PDF p8; unit 31 -->

![Figure technique de la source anglaise, page 8](/docs/rockchip-rknn-sdk-quick-start/assets/en-p008-figure-02.webp)

<!-- source: EN PDF p8; unit 32 -->

Figure 2-11 Adaptateur d'alimentation avec sortie 12V-2A (pour RK3562/RK3566/RK3568 carte de développement)

<!-- source: EN PDF p8; unit 33 -->

![Figure technique de la source anglaise, page 8](/docs/rockchip-rknn-sdk-quick-start/assets/en-p008-figure-03.webp)

<!-- source: EN PDF p8; unit 34 -->

Figure 2-12 Adaptateur d'alimentation avec sortie 12V-3A (pour carte de développement RK3576/RK3588)

<!-- source: EN PDF p8; unit 35 -->

### 2.2 Connectez le Conseil de Développement à l'ordinateur {#22-connect-the-development-board-to-the-computer}

<!-- source: EN PDF p8; unit 36 -->

Prendre RK3568 comme exemple pour illustrer comment connecter la carte de développement à l'ordinateur :

<!-- source: EN PDF p8; unit 37 -->

1\. Préparer un ordinateur avec le système d'exploitation Ubuntu18.04 / Ubuntu20.04 / Ubuntu22.04.

<!-- source: EN PDF p8; unit 38 -->

2\. Trouvez l'emplacement de l'interface d'alimentation dans l'image et connectez l'adaptateur d'alimentation de la carte de développement.

<!-- source: EN PDF p9; unit 39 -->

3\. Utilisez le câble de données pour connecter la carte de développement et l'ordinateur. (Notez que, en raison de différents lots de production, le type et l'emplacement de l'interface de câble de données de la carte de développement peuvent changer.

<!-- source: EN PDF p9; unit 40 -->

4\. Allumez l'interrupteur et attendez que le système de carte de développement démarre.

<!-- source: EN PDF p9; unit 41 -->

![Figure technique de la source anglaise, page 9](/docs/rockchip-rknn-sdk-quick-start/assets/en-p009-figure-01.webp)

<!-- source: EN PDF p9; unit 42 -->

Figure 2-13 RK3568 carte de développement

<!-- source: EN PDF p9; unit 43 -->

1\. Vérifier si le tableau de développement est connecté à l'ordinateur

<!-- source: EN PDF p9; unit 44 -->

Dans la fenêtre du terminal (interface de ligne de commande) de votre ordinateur, exécutez la commande suivante :

<!-- source: EN PDF p9; unit 45 -->

```text
# If adb has not been installed, please install it first using 'sudo apt install adb'
adb devices
```

<!-- source: EN PDF p9; unit 46 -->

Les informations de sortie d'une connexion réussie sont les suivantes, où 13af7b28115662cd est l'ID du périphérique de RK3568. S'il n'y a pas de périphérique affiché, veuillez vous référer au chapitre 6.1 pour le dépannage.

<!-- source: EN PDF p9; unit 47 -->

```text
$ adb devices
List of devices attached
13af7b28115662cd device
```

<!-- source: EN PDF p9; unit 48 -->

## 3 Préparer l'environnement de développement {#3-prepare-development-environment}

<!-- source: EN PDF p9; unit 49 -->

Ce chapitre présente comment installer l'environnement de développement directement sur l'ordinateur. Le processus d'exécution du programme d'exemple suivant sera également expliqué en utilisant l'installation directe comme exemple. Si vous devez exécuter le programme d'échantillon dans un environnement Docker, vous pouvez consulter le chapitre 5 pour préparer l'environnement de développement.

<!-- source: EN PDF p9; unit 50 -->

Ce chapitre est divisé en quatre parties:

<!-- source: EN PDF p9; unit 51 -->

Télécharger les dépôts RKNN connexes

<!-- source: EN PDF p9; unit 52 -->

Installez l'environnement RKNN-Toolkit2 sur l'ordinateur

<!-- source: EN PDF p10; unit 53 -->

Installer des outils de compilation sur l'ordinateur

<!-- source: EN PDF p10; unit 54 -->

Installez RKNPU2 Environnement sur le Conseil

<!-- source: EN PDF p10; unit 55 -->

### 3.1 Télécharger les dépôts RKNN {#31-download-rknn-related-repositories}

<!-- source: EN PDF p10; unit 56 -->

Il est recommandé de créer un nouveau répertoire pour stocker les dépôts RKNN. Par exemple, créez un dossier nommé « Projets » et placez les dépôts zoologiques RKNN-Toolkit2 et RKNN Model dans ce répertoire. Consultez les commandes suivantes :

<!-- source: EN PDF p10; unit 57 -->

```text
# Create the 'Projects' folder
mkdir Projects

# Switch to this directory
cd Projects

# Download the RKNN-Toolkit2 repository
git clone https://github.com/airockchip/rknn-toolkit2.git --depth 1

# Download the RKNN Model Zoo repository
git clone https://github.com/airockchip/rknn_model_zoo.git --depth 1

# Notice:
# 1. Parameter --depth 1 means to clone only the latest commit
# 2. If the 'git clone' command fails, you can also download the compressed file directly from GitHub and unzip it locally in this directory.
```

<!-- source: EN PDF p10; unit 58 -->

Structure générale des répertoires:

<!-- source: EN PDF p10; unit 59 -->

```text
Projects
├── rknn-toolkit2
│ ├── doc
│ ├── rknn-toolkit2
│ │ ├── packages
│ │ ├── docker
│ │ └── ...
│ ├── rknpu2
│ │ ├── runtime
│ │ └── ...
│ └── ...
└── rknn_model_zoo
  ├── datasets
  ├── examples
  └── ...
```

<!-- source: EN PDF p10; unit 60 -->

### 3.2 Installer l'environnement RKNN-Toolkit2 sur ordinateur {#32-install-the-rknn-toolkit2-environment-on-the-computer}

<!-- source: EN PDF p10; unit 61 -->

#### 3.2.1 Installer Python {#321-install-python}

<!-- source: EN PDF p10; unit 62 -->

Si l'environnement Python 3.8 n'est pas installé sur votre système, ou s'il existe plusieurs versions de Python installées, il est recommandé d'utiliser Miniforge Conde pour créer un nouvel environnement Python 3.8.

<!-- source: EN PDF p11; unit 63 -->

##### 3.2.1.1 Installer Miniforge Coda {#3211-install-miniforge-conda}

<!-- source: EN PDF p11; unit 64 -->

Dans la fenêtre du terminal de l'ordinateur, exécutez la commande suivante pour vérifier si Miniforge Conda est installé. Si vous avez déjà installé, vous pouvez sauter cette étape.

<!-- source: EN PDF p11; unit 65 -->

```text
conda -V
# Reference output: conda 23.9.0, indicating that Miniforge Conda version is 23.9.0
# If it shows 'conda: command not found', it means Miniforge Conda is not installed.
```

<!-- source: EN PDF p11; unit 66 -->

Si Miniforge Conda n'est pas installé, vous pouvez télécharger l'installateur Miniforge Conda à partir du lien suivant:

<!-- source: EN PDF p11; unit 67 -->

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

<!-- source: EN PDF p11; unit 68 -->

Ensuite, installez Miniforge Conda en utilisant la commande suivante :

<!-- source: EN PDF p11; unit 69 -->

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

<!-- source: EN PDF p11; unit 70 -->

##### 3.2.1.2 Créer un environnement Python en utilisant Miniforge Coda {#3212-create-python-environment-using-miniforge-conda}

<!-- source: EN PDF p11; unit 71 -->

Dans la fenêtre du terminal de l'ordinateur, exécutez la commande suivante pour passer à l'environnement de base de la conda Miniforge :

<!-- source: EN PDF p11; unit 72 -->

```text
source ~/miniforge3/bin/activate
# Upon successful activation, the command prompt will change to the following form:
# (base) xxx@xxx:~$
```

<!-- source: EN PDF p11; unit 73 -->

Créer un environnement Python 3.8 nommé 'toolkit2' en utilisant la commande suivante :

<!-- source: EN PDF p11; unit 74 -->

```text
conda create -n toolkit2 python=3.8
```

<!-- source: EN PDF p11; unit 75 -->

Activez l'environnement « toolkit2 ». Par la suite, RKNN-Toolkit2 sera installé dans cet environnement.

<!-- source: EN PDF p11; unit 76 -->

```text
conda activate toolkit2
# Upon successful activation, the command prompt will change to the following form:
# (toolkit2) xxx@xxx:~$
```

<!-- source: EN PDF p11; unit 77 -->

#### 3.2.2 Installer la trousse d'outils RKNN2 {#322-install-rknn-toolkit2}

<!-- source: EN PDF p11; unit 78 -->

Après avoir activé l'environnement «toolkit2», vous pouvez installer RKNN-Toolkit2 en utilisant la source de pip ou un paquet de roues local:

<!-- source: EN PDF p11; unit 79 -->

Installer via la source pip

<!-- source: EN PDF p11; unit 80 -->

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

<!-- source: EN PDF p11; unit 81 -->

Installer via un paquet de roues local

<!-- source: EN PDF p12; unit 82 -->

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

<!-- source: EN PDF p12; unit 83 -->

#### 3.2.3 Vérifier si l'environnement RKNN-Toolkit2 est installé avec succès {#323-check-if-the-rknn-toolkit2-environment-is-installed-successfully}

<!-- source: EN PDF p12; unit 84 -->

Exécutez la commande suivante. Si aucune erreur n'est signalée, elle indique que l'environnement RKNN-Toolkit2 a été installé avec succès.

<!-- source: EN PDF p12; unit 85 -->

```text
# Switch to Python interactive mode
python

# Import the RKNN class
from rknn.api import RKNN
```

<!-- source: EN PDF p12; unit 86 -->

Si l'installation échoue, veuillez vous référer au chapitre 10.2 « RKNN-Toolkit2 Installation Issue » dans le document « Rockchip_RKNPU_User_Guide_RKNN_SDK_EN.pdf ». Il fournit des solutions détaillées pour résoudre les défaillances d'installation d'environnement RKNN-Toolkit2.

<!-- source: EN PDF p12; unit 87 -->

### 3.3 Installer des outils de compilation sur l'ordinateur {#33-install-compilation-tools-on-the-computer}

<!-- source: EN PDF p12; unit 88 -->

#### 3.3.1 Installer CMake {#331-install-cmake}

<!-- source: EN PDF p12; unit 89 -->

Dans le terminal informatique, exécutez la commande suivante :

<!-- source: EN PDF p12; unit 90 -->

```text
# Update package list
sudo apt update

# Install cmake
sudo apt install cmake
```

<!-- source: EN PDF p12; unit 91 -->

#### 3.3.2 Installer le compilateur {#332-install-compiler}

<!-- source: EN PDF p12; unit 92 -->

##### 3.3.2.1 Confirmer le type et l'architecture du système du Conseil du développement {#3321-confirm-the-system-type-and-architecture-of-the-development-board}

<!-- source: EN PDF p12; unit 93 -->

Pour plus de commodité, le reste du document utilise la « carte » pour se référer au tableau de développement.

<!-- source: EN PDF p12; unit 94 -->

1\. Confirmer le type de système de la carte

<!-- source: EN PDF p12; unit 95 -->

Dans le terminal informatique, exécutez la commande suivante :

<!-- source: EN PDF p12; unit 96 -->

```text
adb shell getprop ro.build.version.release
```

<!-- source: EN PDF p12; unit 97 -->

Si la sortie est un nombre (version Android), il indique que le tableau est en cours d'exécution sur le système Android.

<!-- source: EN PDF p13; unit 98 -->

```text
$ adb shell getprop ro.build.version.release
12
```

<!-- source: EN PDF p13; unit 99 -->

Sinon, le tableau fonctionne sur le système Linux.

<!-- source: EN PDF p13; unit 100 -->

```text
$ adb shell getprop ro.build.version.release
/bin/sh: getprop: not_found
```

<!-- source: EN PDF p13; unit 101 -->

1\. Confirmer l'architecture système du tableau

<!-- source: EN PDF p13; unit 102 -->

Si le tableau est en cours d'exécution sur le système Android, vous pouvez exécuter la commande suivante sur l'ordinateur pour interroger l'architecture du système:

<!-- source: EN PDF p13; unit 103 -->

```text
adb shell getprop ro.product.cpu.abi
```

<!-- source: EN PDF p13; unit 104 -->

La sortie de référence pour cette commande est la suivante, où arm64-v8a indique l'architecture 64 bits ARM, version 8 ABI:

<!-- source: EN PDF p13; unit 105 -->

```text
$ adb shell getprop ro.product.cpu.abi
arm64-v8a
```

<!-- source: EN PDF p13; unit 106 -->

Si le tableau est en cours d'exécution sur le système Linux, vous pouvez exécuter la commande suivante sur l'ordinateur pour interroger l'architecture du système :

<!-- source: EN PDF p13; unit 107 -->

```text
adb shell uname -a
```

<!-- source: EN PDF p13; unit 108 -->

La sortie de référence de cette commande est la suivante, où aarch64 indique l'architecture ARM 64 bits :

<!-- source: EN PDF p13; unit 109 -->

```text
$ adb shell uname -a
Linux Rockchip 5.10.160 #183 SMP Tue Oct 24 18:52:11 CST 2023 aarch64 GNU/Linux
```

<!-- source: EN PDF p13; unit 110 -->

##### 3.3.2.2 Installer NDK sur Android Conseil de développement du système {#3322-install-ndk-on-android-system-development-board}

<!-- source: EN PDF p13; unit 111 -->

Note : Cette section s'applique aux tableaux de développement avec le système Android. Si la table est en cours d'exécution sur le système Linux, veuillez sauter cette section.

<!-- source: EN PDF p13; unit 112 -->

NDK Télécharger l'URL (il est recommandé de télécharger la version r19c): [https://dl.google.com/android/repository/android-ndk-r19c-linux-x86_64.zip](https://dl.google.com/android/repository/android-ndk-r19c-linux-x86_64.zip)

<!-- source: EN PDF p13; unit 113 -->

Extraire le logiciel

<!-- source: EN PDF p13; unit 114 -->

Il est recommandé d'extraire le logiciel NDK dans le dossier « Projets ». L'emplacement est le suivant:

<!-- source: EN PDF p13; unit 115 -->

```text
Projects
├── rknn-toolkit2
├── rknn_model_zoo
└── android-ndk-r19c # This path will be used when compiling RKNN C Demo
```

<!-- source: EN PDF p13; unit 116 -->

À ce stade, le chemin vers le compilateur NDK est Projets/android-ndk-r19c.

<!-- source: EN PDF p14; unit 117 -->

##### 3.3.2.3 Installer GCC Cross-Compiler sur Linux System Development Board {#3323-install-gcc-cross-compiler-on-linux-system-development-board}

<!-- source: EN PDF p14; unit 118 -->

Remarque : Cette section s'applique aux tableaux de développement avec le système Linux. Si la table est en cours d'exécution sur le système Android, veuillez sauter cette section.

<!-- source: EN PDF p14; unit 119 -->

GCC Télécharger l'URL

<!-- source: EN PDF p14; unit 120 -->

Le tableau est un système 64 bits : [https://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/aarch64-linux-gnu/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz](https://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/aarch64-linux-gnu/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz)

<!-- source: EN PDF p14; unit 121 -->

Le tableau est un système 32 bits : [https://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/arm-linux-gnueabihf/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf.tar.xz](https://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/arm-linux-gnueabihf/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf.tar.xz)

<!-- source: EN PDF p14; unit 122 -->

Extraire le logiciel

<!-- source: EN PDF p14; unit 123 -->

Il est recommandé d'extraire le logiciel GCC dans le dossier « Projets ». En prenant comme exemple le paquet GCC pour un système 64 bits, l'emplacement est le suivant:

<!-- source: EN PDF p14; unit 124 -->

```text
  Projects
  ├── rknn-toolkit2
  ├── rknn_model_zoo
  └── gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu # This path will be used when compiling the RKNN C Demo
```

<!-- source: EN PDF p14; unit 125 -->

À ce stade, le chemin menant au compilateur du CCG est : Projets/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu.

<!-- source: EN PDF p14; unit 126 -->

### 3.4 Installer RKNPU2 Environnement sur le Conseil {#34-install-rknpu2-environment-on-the-board}

<!-- source: EN PDF p14; unit 127 -->

#### 3.4.1 Confirmer la version du pilote RKNPU2 {#341-confirm-the-rknpu2-driver-version}

<!-- source: EN PDF p14; unit 128 -->

Vous pouvez exécuter la commande suivante sur le tableau pour interroger la version du pilote RKNPU2 :

<!-- source: EN PDF p14; unit 129 -->

```text
dmesg | grep -i rknpu
```

<!-- source: EN PDF p14; unit 130 -->

Comme le montre la figure suivante, la version actuelle du pilote RKNPU2 est 0.8.8.

<!-- source: EN PDF p14; unit 131 -->

![Figure technique de la source anglaise, page 14](/docs/rockchip-rknn-sdk-quick-start/assets/en-p014-figure-01.webp)

transcription du journal de sources (y compris les messages d'erreur source; pas un test ArmSoM):

```text
rk3588_s_evb7:/ $ dmesg | grep -i rknpu
[    2.919448] [    T1] RKNPU fdab0000.npu: Adding to iommu group 0
[    2.919608] [    T1] RKNPU fdab0000.npu: RKNPU: rknpu iommu is enabled, using iommu mode
[    2.920935] [    T1] RKNPU fdab0000.npu: can't request region for resource [mem 0xfdab0000-0xfdabffff]
[    2.920959] [    T1] RKNPU fdab0000.npu: can't request region for resource [mem 0xfdac0000-0xfdacffff]
[    2.920973] [    T1] RKNPU fdab0000.npu: can't request region for resource [mem 0xfdad0000-0xfdadffff]
[    2.921339] [    T1] [drm] Initialized rknpu 0.8.8 20230428 for fdab0000.npu on minor 1
[    2.924082] [    T1] RKNPU fdab0000.npu: RKNPU: bin=0
[    2.924994] [    T1] RKNPU fdab0000.npu: leakage=10
[    2.925052] [    T1] debugfs: Directory 'fdab0000.npu-rknpu' with parent 'vdd_npu_s0' already present!
[    2.931816] [    T1] RKNPU fdab0000.npu: pvtm=866
[    2.936313] [    T1] RKNPU fdab0000.npu: pvtm-volt-sel=3
[    2.937408] [    T1] RKNPU fdab0000.npu: avs=0
[    2.937608] [    T1] RKNPU fdab0000.npu: l=10000 h=85000 hyst=5000 l_limit=0 h_limit=800000000 h_table=0
[    2.948777] [    T1] RKNPU fdab0000.npu: failed to find power_model node
[    2.948814] [    T1] RKNPU fdab0000.npu: RKNPU: failed to initialize power model
[    2.948826] [    T1] RKNPU fdab0000.npu: RKNPU: failed to get dynamic-coefficient
```

<!-- source: EN PDF p14; unit 132 -->

Figure 3-1 Renseignements sur la version du pilote RKNPU2

<!-- source: EN PDF p14; unit 133 -->

Le firmware officiel des cartes de développement Rockchip installe le pilote RKNPU2. Si la commande ci-dessus ne peut pas demander la version du pilote NPU, vous pouvez utiliser le firmware tiers, qui peut ne pas avoir le pilote NPU installé. Si vous avez le code source du firmware, vous pouvez changer la valeur de l'option CONFIG_ROCKCHIP_RKNPU dans la configuration du noyau en 'y' pour intégrer le pilote NPU, puis recompiler le pilote du noyau et le flasher. Il est recommandé que la version du pilote RKNPU2 >= 0.9.2.

<!-- source: EN PDF p15; unit 135 -->

#### 3.4.2 Vérifier si l'environnement RKNPU2 est installé {#342-check-if-the-rknpu2-environment-is-installed}

<!-- source: EN PDF p15; unit 136 -->

La fonction de débogage embarqué de RKNN-Toolkit2 nécessite l'installation de l'environnement RKNPU2 sur la carte et le lancement du service rknn_server. Voici deux concepts de base dans l'environnement RKNPU2 :

<!-- source: EN PDF p15; unit 137 -->

RKNN Server: Un service proxy de fond fonctionnant sur la carte de développement. La fonction principale de ce service est d'appeler l'interface correspondant à la carte Runtime pour traiter les données transmises par l'ordinateur via USB, et de retourner les résultats de traitement à l'ordinateur.

<!-- source: EN PDF p15; unit 138 -->

RKNPU2 La bibliothèque Runtime (librknnrt.so) : La responsabilité principale est de charger le modèle RKNN dans le système et d'effectuer des opérations d'inférence du modèle RKNN en appelant une unité de traitement neuronal (NPU) dédiée.

<!-- source: EN PDF p15; unit 139 -->

Si la carte n'a pas installé de bibliothèques RKNN Server et Runtime, ou si les versions des bibliothèques RKNN Server et Runtime ne sont pas cohérentes, vous devez réinstaller l'environnement RKNPU2. (Note : 1. Si vous utilisez des modèles RKNN avec des dimensions d'entrée dynamiques, il faut des versions RKNN Server et Runtime >= 1.5.0. 2. Assurez-vous que les versions de RKNN Server, Runtime et RKNN-Toolkit2 sont cohérentes. Il est recommandé d'installer les dernières versions.)

<!-- source: EN PDF p15; unit 140 -->

Dans la plupart des cas, le tableau de développement est déjà équipé d'une version cohérente de l'environnement RKNPU2 par défaut. Vous pouvez confirmer cette option avec la commande suivante. (Si l'environnement RKNPU2 n'est pas installé ou que les versions ne sont pas cohérentes, veuillez suivre les étapes de la section suivante pour installer/mettre à jour l'environnement RKNPU2) :

<!-- source: EN PDF p15; unit 141 -->

1\. Le carte fonctionne sur le système Android

<!-- source: EN PDF p15; unit 142 -->

Vérifiez si l'environnement RKNPU2 est installé

<!-- source: EN PDF p15; unit 143 -->

Si vous pouvez démarrer le service rknn_server, cela signifie que l'environnement RKNPU2 est déjà installé sur la carte.

<!-- source: EN PDF p15; unit 144 -->

```text
# Switch to the board
adb shell

# Start rknn_server
su
setenforce 0
/vendor/bin/rknn_server &
```

<!-- source: EN PDF p15; unit 145 -->

Si la sortie suivante est affichée, cela signifie que le service rknn_server a été démarré avec succès, ce qui indique que l'environnement RKNPU2 est installé :

<!-- source: EN PDF p15; unit 146 -->

```text
start rknn server, version: x.x.x
```

<!-- source: EN PDF p15; unit 147 -->

Vérifiez si les versions sont cohérentes

<!-- source: EN PDF p15; unit 148 -->

```text
# Query rknn_server version
strings /vendor/bin/rknn_server | grep -i "rknn_server version"

# Query librknnrt.so library version
# For 64-bit systems
strings /vendor/lib64/librknnrt.so | grep -i "librknnrt version"

# For 32-bit systems
strings /vendor/lib/librknnrt.so | grep -i "librknnrt version"
```

<!-- source: EN PDF p16; unit 149 -->

Si la sortie suivante est affichée, cela signifie que la version rknn_server est x.x.x, et la version de librknnrt.so est x.x.x.

<!-- source: EN PDF p16; unit 150 -->

```text
rknn_server version: x.x.x
librknnrt version: x.x.x
```

<!-- source: EN PDF p16; unit 151 -->

1\. Le tableau fonctionne sur le système Linux

<!-- source: EN PDF p16; unit 152 -->

Vérifiez si l'environnement RKNPU2 est installé

<!-- source: EN PDF p16; unit 153 -->

Si vous pouvez démarrer le service rknn_server, cela signifie que l'environnement RKNPU2 est déjà installé sur la carte.

<!-- source: EN PDF p16; unit 154 -->

```text
# Switch to the board
adb shell

# Start rknn_server
restart_rknn.sh
```

<!-- source: EN PDF p16; unit 155 -->

Si la sortie suivante est affichée, cela signifie que le service rknn_server a été démarré avec succès, ce qui indique que l'environnement RKNPU2 est installé :

<!-- source: EN PDF p16; unit 156 -->

```text
start rknn server, version: x.x.x
```

<!-- source: EN PDF p16; unit 157 -->

Vérifiez si les versions sont cohérentes

<!-- source: EN PDF p16; unit 158 -->

```text
# Query rknn_server version
strings /usr/bin/rknn_server | grep -i "rknn_server version"

# Query librknnrt.so library version
strings /usr/lib/librknnrt.so | grep -i "librknnrt version"
```

<!-- source: EN PDF p16; unit 159 -->

Si la sortie suivante est affichée, cela signifie que la version rknn_server est x.x.x, et la version de librknnrt.so est x.x.x.

<!-- source: EN PDF p16; unit 160 -->

```text
rknn_server version: x.x.x
librknnrt version: x.x.x
```

<!-- source: EN PDF p16; unit 161 -->

#### 3.4.3 Installer/Mettre à jour l'environnement RKNPU2 {#343-installupdate-the-rknpu2-environment}

<!-- source: EN PDF p16; unit 162 -->

Différents systèmes de panneaux nécessitent l'installation de différents environnements RKNPU2. Les sections suivantes présentent les méthodes d'installation de chaque système.

<!-- source: EN PDF p16; unit 163 -->

Remarque : Si vous avez déjà installé un environnement RKNPU2 compatible avec la version, vous pouvez sauter cette section.

<!-- source: EN PDF p16; unit 164 -->

1\. Le carte fonctionne sur le système Android

<!-- source: EN PDF p16; unit 165 -->

Passez au répertoire rknpu2, utilisez l'outil adb pour pousser les rknn_server et librknnrt.so correspondants vers le tableau, puis démarrez rknn_server. Consultez les commandes suivantes :

<!-- source: EN PDF p16; unit 166 -->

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

<!-- source: EN PDF p17; unit 168 -->

1\. Le tableau fonctionne sur le système Linux

<!-- source: EN PDF p17; unit 169 -->

Passez au répertoire rknpu2, utilisez l'outil adb pour pousser les rknn_server et librknnrt.so correspondants vers le tableau, puis démarrez rknn_server. Consultez les commandes suivantes :

<!-- source: EN PDF p17; unit 170 -->

```text
# Switch to the rknpu2 directory
cd Projects/rknn-toolkit2/rknpu2

# Push rknn_server to the board
# Note: In 64-bit Linux systems, BOARD_ARCH corresponds to the aarch64 directory. in 32-bit systems, it corresponds to the armhf directory.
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

<!-- source: EN PDF p18; unit 171 -->

## 4 Exécutez des programmes d'exemples {#4-run-example-programs}

<!-- source: EN PDF p18; unit 172 -->

Ce chapitre présentera comment exécuter rapidement des programmes d'exemples au sein du conseil de développement. Il est divisé en trois parties:

<!-- source: EN PDF p18; unit 173 -->

Introduction au zoo modèle RKNN

<!-- source: EN PDF p18; unit 174 -->

Comment exécuter la démo Python RKNN

<!-- source: EN PDF p18; unit 175 -->

Comment exécuter la démo RKNN C

<!-- source: EN PDF p18; unit 176 -->

### 4.1 Introduction au zoo modèle RKNN {#41-introduction-to-rknn-model-zoo}

<!-- source: EN PDF p18; unit 177 -->

Le RKNN Model Zoo fournit un code d'exemple conçu pour aider les utilisateurs à exécuter rapidement divers modèles communs sur le tableau de développement de Rockchip. La structure du répertoire du projet est la suivante:

<!-- source: EN PDF p18; unit 178 -->

```text
rknn_model_zoo
├── 3rdparty # Third-party libraries
├── datasets # Datasets
├── examples # Example code
├── utils # Commonly used methods
├── build-android.sh # Compilation script for Android system board
├── build-linux.sh # Compilation script for Linux system board
└── ...
```

<!-- source: EN PDF p18; unit 179 -->

Dans le répertoire des exemples, il existe des exemples de modèles communs, comme MobileNet et YOLO, etc. Chaque exemple de modèle fournit à la fois les versions Python et C/C++ du code d'échantillon (pour plus de commodité, nous les appellerons RKNN Python Demo et RKNN C Demo). En prenant le modèle YOLOV5 comme exemple, sa structure de répertoire est la suivante:

<!-- source: EN PDF p18; unit 180 -->

```text
rknn_model_zoo
├── examples
│ └── yolov5
│ ├── cpp # C/C++ version of the sample code
│ ├── model # Models, test images, and other files
│ ├── python # Python version of the sample code
│ └── README.md
└── ...
```

<!-- source: EN PDF p18; unit 181 -->

### 4.2 Comment exécuter la démo Python RKNN {#42-how-to-run-rknn-python-demo}

<!-- source: EN PDF p18; unit 182 -->

Ici, nous prenons YOLOV5 comme exemple pour introduire l'utilisation de la démo Python RKNN.

<!-- source: EN PDF p18; unit 183 -->

Remarque : différentes démos Python RKNN peuvent avoir des différences d'utilisation. Veuillez suivre les étapes du fichier README.md dans chaque répertoire respectif.

<!-- source: EN PDF p18; unit 184 -->

#### 4.2.1 Préparer le modèle {#421-prepare-model}

<!-- source: EN PDF p18; unit 185 -->

Passez au répertoire rknn_model_zoo/exemples/yolov5/modèle et exécutez le script download_model.sh. Ce script téléchargera un modèle YOLOV5 ONNX disponible et le stockera dans le répertoire de modèles actuel. Consultez les commandes suivantes :

<!-- source: EN PDF p19; unit 186 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/model directory
cd Projects/rknn_model_zoo/examples/yolov5/model

# Run the download_model.sh script to download the yolov5 ONNX model
# For example, the downloaded ONNX model is stored at model/yolov5s_relu.onnx
./download_model.sh
```

<!-- source: EN PDF p19; unit 187 -->

#### 4.2.2 Conversion du modèle {#422-model-conversion}

<!-- source: EN PDF p19; unit 188 -->

Passez au répertoire rknn_model_zoo/examples/yolov5/python et lancez le script convert.py. Ce script convertit le modèle ONNX original en modèle RKNN. Consultez les commandes suivantes :

<!-- source: EN PDF p19; unit 189 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the convert.py script to convert the original ONNX model to RKNN format
# Usage: python convert.py model_path [rk3566|rk3588|rk3562] [i8/fp] [output_path]
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
```

<!-- source: EN PDF p19; unit 190 -->

#### 4.2.3 Lancer la démo Python RKNN {#423-run-rknn-python-demo}

<!-- source: EN PDF p19; unit 191 -->

Passez au répertoire rknn_model_zoo/examples/yolov5/python, exécutez le script yolov5.py et vous pouvez exécuter le modèle YOLOV5 sur la carte de développement en utilisant le débogage embarqué. Se référer à la commande suivante :

<!-- source: EN PDF p19; unit 192 -->

```text
# Switch to the Projects/rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the yolov5.py script to execute YOLOv5 model on the edge device
# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform} --img_show

# If the --img_show parameter is included, the result image will be displayed
# Note: Here, the example is for the rk3588 platform. if using a different board, modify the platform type in the command accordingly
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_show

# If you want to run the original onnx model on the computer first, you can use the following command
# Usage: python yolov5.py --model_path {onnx_model} --img_show
python yolov5.py --model_path ../model/yolov5s_relu.onnx --img_show
```

<!-- source: EN PDF p19; unit 193 -->

L'image d'entrée par défaut est model/bus.jpg et l'image de sortie est comme indiqué ci-dessous:

<!-- source: EN PDF p20; unit 194 -->

![Figure technique de la source anglaise, page 20](/docs/rockchip-rknn-sdk-quick-start/assets/en-p020-figure-01.webp)

<!-- source: EN PDF p20; unit 195 -->

Figure 4-1 Image de sortie de la démo Python RKNN

<!-- source: EN PDF p20; unit 196 -->

#### 4.2.4 Évaluation de l'exactitude (facultative) {#424-accuracy-evaluation-optional}

<!-- source: EN PDF p20; unit 197 -->

Le répertoire rknn_model_zoo/datasets stocke les ensembles de données pour l'évaluation de la précision. Vous devez d'abord télécharger l'ensemble de données d'évaluation et l'enregistrer dans ce répertoire. Par exemple, pour le modèle YOLOv5, il faut télécharger l'ensemble de données COCO. Saisissez le répertoire rknn_model_zoo/datasets/COCO et lancez le script download_eval_dataset.py. Ce script va télécharger le jeu de données val2017 et le stocker dans le répertoire COCO actuel. La commande de référence est la suivante :

<!-- source: EN PDF p20; unit 198 -->

```text
# Switch to the rknn_model_zoo/datasets/COCO directory
cd Projects/rknn_model_zoo/datasets/COCO

# Run the download_eval_dataset.py script to download the COCO dataset
python download_eval_dataset.py
```

<!-- source: EN PDF p20; unit 199 -->

Lors de l'évaluation de la précision, vous devez spécifier le paramètre --coco_map_test et le chemin de jeu de données --img_folder. La commande de référence est la suivante :

<!-- source: EN PDF p21; unit 200 -->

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

<!-- source: EN PDF p21; unit 201 -->

### 4.3 Comment exécuter la démo RKNN C {#43-how-to-run-rknn-c-demo}

<!-- source: EN PDF p21; unit 202 -->

Nous prenons le modèle YOLOv5 comme exemple pour introduire l'utilisation de la démo RKNN C.

<!-- source: EN PDF p21; unit 203 -->

Remarque : Il peut y avoir des différences dans l'utilisation de différentes démos RKNN C. Veuillez suivre les étapes décrites dans le fichier README.md dans leurs répertoires respectifs pour l'exécution.

<!-- source: EN PDF p21; unit 204 -->

#### 4.3.1 Préparer le modèle {#431-prepare-model}

<!-- source: EN PDF p21; unit 205 -->

Passez au répertoire rknn_model_zoo/exemples/yolov5/modèle et exécutez le script download_model.sh. Ce script téléchargera un modèle YOLOV5 ONNX disponible et le stockera dans le répertoire de modèles actuel. Consultez les commandes suivantes :

<!-- source: EN PDF p21; unit 206 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/model directory
cd Projects/rknn_model_zoo/examples/yolov5/model

# Run the download_model.sh script to download the yolov5 ONNX model
# For example, the downloaded ONNX model is stored at model/yolov5s_relu.onnx
./download_model.sh
```

<!-- source: EN PDF p21; unit 207 -->

#### 4.3.2 Conversion du modèle {#432-model-conversion}

<!-- source: EN PDF p21; unit 208 -->

Passez au répertoire rknn_model_zoo/examples/yolov5/python et lancez le script convert.py. Ce script convertit le modèle ONNX original en modèle RKNN. Consultez les commandes suivantes :

<!-- source: EN PDF p21; unit 209 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the convert.py script to convert the original ONNX model to RKNN format
# Usage: python convert.py model_path [rk3566|rk3588|rk3562] [i8/fp] [output_path]
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
```

<!-- source: EN PDF p21; unit 210 -->

#### 4.3.3 Lancer la démo RKNN C {#433-run-rknn-c-demo}

<!-- source: EN PDF p21; unit 211 -->

Pour exécuter une démo RKNN C, vous devez d'abord compiler le code source C/C++ dans un fichier exécutable. Ensuite, pousser le fichier exécutable, les fichiers modèles, les images d'entrée et d'autres fichiers connexes sur le panneau de développement. Enfin, exécuter le fichier exécutable sur le panneau de développement.

<!-- source: EN PDF p21; unit 212 -->

Différents systèmes de cartes ont différents processus d'exécution. Ici, nous prenons la plate-forme RK3588 du système Android et la plate-forme RK356x du système Linux comme exemples pour introduire brièvement le processus d'exécution de la démo RKNN C.

<!-- source: EN PDF p22; unit 213 -->

##### 4.3.3.1 Compilation {#4331-compilation}

<!-- source: EN PDF p22; unit 214 -->

Le carte fonctionne sur le système Android

<!-- source: EN PDF p22; unit 215 -->

En prenant comme exemple la plate-forme RK3588 avec le système Android (architecture Arm64-v8a), vous devez utiliser le script 'build-android.sh' dans le répertoire 'rknn_model_zoo' pour la compilation. Avant d'exécuter le script 'build-android.sh', vous devez spécifier le chemin vers le compilateur, 'ANDROID_NDK_PATH', comme chemin local du compilateur NDK. Dans le script 'build-android.sh', ajoutez la commande suivante :

<!-- source: EN PDF p22; unit 216 -->

```text
# Add the following line to the beginning of the 'build-android.sh' script
ANDROID_NDK_PATH=Projects/android-ndk-r19c
```

<!-- source: EN PDF p22; unit 217 -->

Ensuite, dans le répertoire 'rknn_model_zoo', exécutez le script 'build-android.sh', en se référant à la commande suivante:

<!-- source: EN PDF p22; unit 218 -->

```text
# Switch to the rknn_model_zoo directory
cd Projects/rknn_model_zoo

# Run the build-android.sh script
# Usage: ./build-android.sh -t <target> -a <arch> -d <build_demo_name> [-b <build_type>] [-m]
# -t : target (rk356x/rk3588) # Platform type
# -a : arch (arm64-v8a/armeabi-v7a) # Edge device system architecture
# -d : demo name # Corresponding to the name of the subfolders under the examples directory, such as yolov5, MobileNet
# -b : build_type (Debug/Release)
# -m : enable address sanitizer, build_type needs to be set to Debug
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5
```

<!-- source: EN PDF p22; unit 219 -->

Le tableau fonctionne sur le système Linux

<!-- source: EN PDF p22; unit 220 -->

En prenant comme exemple la plate-forme RK356x avec le système Linux (architecture aarch64), vous devez utiliser le script 'build-linux.sh' dans le répertoire 'rknn_model_zoo' pour la compilation. Avant d'exécuter le script 'build-linux.sh', vous devez spécifier le chemin vers le compilateur, 'GCC_COMPILER', comme chemin du compilateur GCC local. Dans le script 'build-linux.sh', ajoutez la commande suivante :

<!-- source: EN PDF p22; unit 221 -->

```text
# Add the following line to the beginning of the 'build-linux.sh' script
GCC_COMPILER=Projects/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu
```

<!-- source: EN PDF p22; unit 222 -->

Ensuite, dans le répertoire 'rknn_model_zoo', exécutez le script 'build-linux.sh', en se référant à la commande suivante:

<!-- source: EN PDF p22; unit 223 -->

```text
# Switch to the rknn_model_zoo directory
cd Projects/rknn_model_zoo

# Run the build-linux.sh script
# Usage: ./build-linux.sh -t <target> -a <arch> -d <build_demo_name> [-b <build_type>] [-m]
# -t : target (rk356x/rk3588) # Platform type, rk3568/rk3566 are both unified as rk356x
# -a : arch (aarch64/armhf) # Edge device system architecture
# -d : demo name # Corresponding to the name of the subfolders under the examples directory, such as yolov5, MobileNet
# -b : build_type(Debug/Release)
# -m : enable address sanitizer, build_type needs to be set to Debug
./build-linux.sh -t rk356x -a aarch64 -d yolov5
```

<!-- source: EN PDF p23; unit 224 -->

##### 4.3.3.2 Remettre les fichiers à la Commission {#4332-push-files-to-the-board}

<!-- source: EN PDF p23; unit 225 -->

Après compilation, un dossier 'install' sera généré dans le répertoire 'rknn_model_zoo'. Il contient le fichier exécutable compilé et les fichiers connexes tels que les images d'entrée. La structure du répertoire est la suivante:

<!-- source: EN PDF p23; unit 226 -->

```text
install
├── rk356x_linux_aarch64 # rk356x platform
└── rk3588_android_arm64-v8a # rk3588 platform
 └── rknn_yolov5_demo
   ├── lib # Dependency library
   ├── model # Store models, test images and other files
   └── rknn_yolov5_demo # Executable file
```

<!-- source: EN PDF p23; unit 227 -->

La mise en place de fichiers sur le tableau implique différents processus selon le type de système de tableau.

<!-- source: EN PDF p23; unit 228 -->

Le carte fonctionne sur le système Android

<!-- source: EN PDF p23; unit 229 -->

Pour le système Android sur la plate-forme RK3588:

<!-- source: EN PDF p23; unit 230 -->

```text
# Switch to the rknn_model_zoo directory
cd Projects/rknn_model_zoo

# Switch to root user permissions
adb root

# Push the entire rknn_yolov5_demo folder to the board
# Note: The rknn_yolov5_demo folder contains an executable file with the same name, rknn_yolov5_demo
# Note: When using different models and platforms, it is recommended to find the corresponding path directly under the 'install' directory
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo/ /data/
```

<!-- source: EN PDF p23; unit 231 -->

Le tableau fonctionne sur le système Linux

<!-- source: EN PDF p23; unit 232 -->

Pour le système Linux sur la plateforme RK356x :

<!-- source: EN PDF p23; unit 233 -->

```text
# Switch to the rknn_model_zoo directory
cd Projects/rknn_model_zoo

# Push the entire rknn_yolov5_demo folder to the board
# Note: The rknn_yolov5_demo folder contains an executable file with the same name, rknn_yolov5_demo
# Note: When using different models and platforms, it is recommended to find the corresponding path directly under the 'install' directory
adb push install/rk356x_linux_aarch64/rknn_yolov5_demo /data/
```

<!-- source: EN PDF p23; unit 234 -->

##### 4.3.3.3 Exécuter la démo sur le conseil de développement {#4333-run-the-demo-on-development-board}

<!-- source: EN PDF p23; unit 235 -->

Exécutez la commande suivante pour lancer le fichier exécutable sur le tableau de développement :

<!-- source: EN PDF p24; unit 236 -->

```text
# Switch to the board
adb shell

# Switch to the rknn_yolov5_demo directory
cd /data/rknn_yolov5_demo/

# Set the library dependency environment
export LD_LIBRARY_PATH=./lib

# Run the executable file
# Usage: ./rknn_yolov5_demo <model_path> <input_path>
./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg
```

<!-- source: EN PDF p24; unit 237 -->

##### 4.3.3.4 Voir les résultats {#4334-view-results}

<!-- source: EN PDF p24; unit 238 -->

Par défaut, l'image de sortie est enregistrée sur le chemin rknn_yolov5_demo/out.png. Vous pouvez utiliser l'outil adb pour le tirer de la carte à la machine locale. Dans le terminal informatique local, exécutez la commande suivante :

<!-- source: EN PDF p24; unit 239 -->

```text
# Pull to the local current directory
adb pull /data/rknn_yolov5_demo/out.png .
```

<!-- source: EN PDF p24; unit 240 -->

L'image de sortie est la suivante:

<!-- source: EN PDF p25; unit 241 -->

![Figure technique de la source anglaise, page 25](/docs/rockchip-rknn-sdk-quick-start/assets/en-p025-figure-01.webp)

<!-- source: EN PDF p25; unit 242 -->

Figure 4-2 Image de sortie de la démo RKNN C

<!-- source: EN PDF p25; unit 243 -->

## 5 Lancer la démo Python RKNN dans Docker (facultatif) {#5-run-rknn-python-demo-in-docker-optional}

<!-- source: EN PDF p25; unit 244 -->

Si vous devez exécuter la démo Python RKNN dans un environnement Docker, veuillez consulter le contenu de ce chapitre pour préparer l'environnement de développement.

<!-- source: EN PDF p25; unit 245 -->

Veuillez noter que nous fournissons ici une image Docker contenant l'environnement RKNN-Toolkit2, permettant aux utilisateurs de lancer directement la démo Python de RKNN sans se soucier des problèmes d'installation d'environnement. Cependant, cette image Docker ne comprend qu'un environnement propre RKNN-Toolkit2 et est spécialement conçue pour exécuter la démo Python de RKNN.

<!-- source: EN PDF p25; unit 246 -->

Ce chapitre est divisé en trois parties:

<!-- source: EN PDF p25; unit 247 -->

Installer Docker

<!-- source: EN PDF p25; unit 248 -->

Installez l'environnement RKNN-Toolkit2 dans Docker

<!-- source: EN PDF p25; unit 249 -->

Comment exécuter la démo Python RKNN

<!-- source: EN PDF p26; unit 250 -->

### 5.1 Installer Docker {#51-install-docker}

<!-- source: EN PDF p26; unit 251 -->

Si Docker est déjà installé, vous pouvez sauter cette étape. Si elle n'est pas installée, veuillez suivre la documentation officielle pour l'installation.

<!-- source: EN PDF p26; unit 252 -->

Lien de documentation officielle d'installation Docker: [https://docs.docker.com/install/linux/docker-ce/ubuntu/](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

<!-- source: EN PDF p26; unit 253 -->

Remarque : Il est nécessaire d'ajouter l'utilisateur au groupe 'docker'.

<!-- source: EN PDF p26; unit 254 -->

```text
# Create the docker group
sudo groupadd docker

# Add the current user to the docker group
sudo usermod -aG docker $USER

# Update to activate the docker group
newgrp docker

# Verify that docker commands can be executed without sudo
docker run hello-world
```

<!-- source: EN PDF p26; unit 255 -->

La sortie de référence pour une installation réussie est la suivante:

<!-- source: EN PDF p26; unit 256 -->

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
```

<!-- source: EN PDF p26; unit 257 -->

### 5.2 Installer l'environnement RKNN-Toolkit2 dans Docker {#52-install-the-rknn-toolkit2-environment-in-docker}

<!-- source: EN PDF p26; unit 258 -->

#### 5.2.1 Préparer l'image RKNN-Toolkit2 {#521-prepare-the-rknn-toolkit2-image}

<!-- source: EN PDF p26; unit 259 -->

Cette section introduit deux méthodes pour créer l'environnement d'image RKNN-Toolkit2. Vous pouvez choisir l'une ou l'autre méthode.

<!-- source: EN PDF p26; unit 260 -->

1\. Créez l'image RKNN Toolkit2 en utilisant un fichier Docker

<!-- source: EN PDF p26; unit 261 -->

Dans le projet RKNN-Toolkit2, le dossier docker/docker_file fournit un fichier Dockerfile pour la construction de l'environnement de développement RKNN- Toolkit2. Les utilisateurs peuvent créer une image en utilisant la commande 'docker build', comme indiqué ci-dessous :

<!-- source: EN PDF p26; unit 262 -->

```text
# Note: Replace 'xx' and 'x.x.x' with the actual version numbers
cd Projects/rknn-toolkit2/rknn-toolkit2/docker/docker_file/ubuntu_xx_xx_cpxx

docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

<!-- source: EN PDF p26; unit 263 -->

2\. Créez l'image RKNN Toolkit2 en chargeant un fichier image Docker pré-emballé

<!-- source: EN PDF p26; unit 264 -->

Téléchargez les fichiers de projet RKNN-Toolkit2 pour la version correspondante depuis le lien suivant. Après extraction des fichiers, le dossier docker/docker_image fournit une image Docker préemballée avec tous les environnements de développement.

<!-- source: EN PDF p27; unit 265 -->

Télécharger le lien depuis le lecteur cloud: [https://console.zbox.filez.com/l/I00fc3](https://console.zbox.filez.com/l/I00fc3) (Code d'extraction: rknn)

<!-- source: EN PDF p27; unit 266 -->

Exécutez la commande suivante pour charger la version Python correspondante du fichier image.

<!-- source: EN PDF p27; unit 267 -->

```text
# Note: Replace 'x.x.x' with the actual version number of RKNN-Toolkit2, and 'cpxx' with the Python version

docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

<!-- source: EN PDF p27; unit 268 -->

#### 5.2.2 Renseignements sur l'image de requête {#522-query-image-information}

<!-- source: EN PDF p27; unit 269 -->

Après avoir créé ou chargé une image avec succès, vous pouvez visualiser les informations d'image Docker en utilisant la commande suivante :

<!-- source: EN PDF p27; unit 270 -->

```text
docker images
```

<!-- source: EN PDF p27; unit 271 -->

Les informations correspondantes de l'image RKNN-Toolkit2 sont affichées comme suit.

<!-- source: EN PDF p27; unit 272 -->

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

<!-- source: EN PDF p27; unit 273 -->

### 5.3 Comment exécuter la démo Python RKNN {#53-how-to-run-rknn-python-demo}

<!-- source: EN PDF p27; unit 274 -->

Remarque : Veuillez vous assurer que le panneau a installé l'environnement RKNPU2. Sinon, consultez le contenu du chapitre 3.4 pour obtenir des instructions d'installation.

<!-- source: EN PDF p27; unit 276 -->

Carte les fichiers et lance le conteneur

<!-- source: EN PDF p27; unit 277 -->

Veuillez consulter le chapitre 3.1 pour télécharger le projet RKNN Model Zoo localement. Ensuite, mapper le conteneur dans le conteneur et exécuter le conteneur en utilisant la commande 'docker run'. Après avoir couru, il passera à l'environnement de la caisse du conteneur. Se référer aux commandes suivantes :

<!-- source: EN PDF p27; unit 278 -->

```text
# Use the docker run command to create and run the RKNN Toolkit2 container
# Map local files into the container by attaching the -v <host src folder>:<image dst folder> parameter
docker run -t -i --privileged \
  -v /dev/bus/usb:/dev/bus/usb \
  -v /Projects/rknn_model_zoo:/rknn_model_zoo \
  rknn-toolkit2:x.x.x-cpxx \
  /bin/bash
```

<!-- source: EN PDF p27; unit 279 -->

Préparer le modèle

<!-- source: EN PDF p27; unit 280 -->

Passez au répertoire rknn_model_zoo/exemples/yolov5/modèle et exécutez le script download_model.sh. Ce script téléchargera un modèle YOLOV5 ONNX disponible et le stockera dans le répertoire de modèles actuel. Consultez les commandes suivantes :

<!-- source: EN PDF p27; unit 281 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/model directory
cd rknn_model_zoo/examples/yolov5/model

# Run the download_model.sh script to download the yolov5 onnx model
./download_model.sh

# For example, the downloaded onnx model will be stored at model/yolov5s_relu.onnx
```

<!-- source: EN PDF p28; unit 282 -->

Conversion du modèle

<!-- source: EN PDF p28; unit 283 -->

Passez au répertoire rknn_model_zoo/examples/yolov5/python et lancez le script convert.py. Ce script convertit le modèle ONNX original en modèle RKNN. Consultez les commandes suivantes :

<!-- source: EN PDF p28; unit 284 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the convert.py script to convert the original ONNX model to RKNN format
# Usage: python convert.py model_path [rk3566|rk3588|rk3562] [i8/fp] [output_path]

python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
```

<!-- source: EN PDF p28; unit 285 -->

Lancer la démo Python RKNN

<!-- source: EN PDF p28; unit 286 -->

Passez au répertoire rknn_model_zoo/examples/yolov5/python, exécutez le script yolov5.py et vous pouvez exécuter le modèle YOLOV5 sur la carte de développement en utilisant le débogage embarqué. Se référer à la commande suivante :

<!-- source: EN PDF p28; unit 287 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd rknn_model_zoo/examples/yolov5/python

# Run the yolov5.py script to run the yolov5 model on the board
# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform}
# Note: Here, we use rk3588 as an example platform. If using a different board, modify the platform type in the command accordingly.
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588
```

<!-- source: EN PDF p28; unit 288 -->

Après l'exécution réussie du script, les informations de sortie seront les suivantes. Dans ce contexte, le champ "classe" représente la catégorie prévue, "score" est le score de confiance, "(xmin, ymin)" sont les coordonnées du coin supérieur gauche de la boîte de détection, et "(xmax, ymax)" sont les coordonnées du coin inférieur droit de la boîte de détection.

<!-- source: EN PDF p28; unit 289 -->

```text
# class @ （xmin, ymin, xmax, ymax）score
person @ (209 244 286 506) 0.884
person @ (478 238 559 526) 0.868
person @ (110 238 230 534) 0.825
bus @ (94 129 553 468) 0.705
person @ (79 354 122 516) 0.339
```

<!-- source: EN PDF p28; unit 290 -->

## 6 Foire aux questions {#6-frequently-asked-questions}

<!-- source: EN PDF p28; unit 291 -->

### 6.1 Commande 'adb devices' Ne montre pas le périphérique {#61-command-adb-devices-does-not-show-the-device}

<!-- source: EN PDF p28; unit 292 -->

Vous pouvez essayer les méthodes suivantes pour résoudre ce problème:

<!-- source: EN PDF p28; unit 293 -->

1\. Vérifiez si la connexion est correcte, reconnectez le câble de données, essayez d'utiliser un port USB différent sur l'ordinateur, ou remplacez le câble de données.

<!-- source: EN PDF p28; unit 294 -->

2\. Lors de l'utilisation d'USB pour connecter la carte de développement, veuillez vous assurer qu'un seul service de serveur adb peut fonctionner sur l'ordinateur local et le conteneur Docker en même temps. Par exemple, si vous devez connecter la carte de développement dans un conteneur Docker, exécutez le serveur de commande adb kill-server dans le terminal de l'ordinateur pour mettre fin au service de serveur adb sur l'ordinateur local.

<!-- source: EN PDF p29; unit 295 -->

3\. Si vous rencontrez l'erreur suivante, elle indique que adb n'est pas installé. Vous devez exécuter la commande d'installation sudo apt install adb pour installer adb.

<!-- source: EN PDF p29; unit 296 -->

```text
command 'adb' not found, but can be installed with:
sudo apt install adb
```

<!-- source: EN PDF p29; unit 297 -->

### 6.2 Démarrer manuellement le service rknn_server {#62-manually-start-the-rknn_server-service}

<!-- source: EN PDF p29; unit 298 -->

La fonctionnalité du débogage à bord dans RKNN-Toolkit2 nécessite l'installation de l'environnement RKNPU2 et le fonctionnement du service rknn_server.

<!-- source: EN PDF p29; unit 299 -->

Cependant, certaines cartes de développement peuvent ne pas avoir le service rknn_server démarré par défaut après l'alimentation ou le redémarrage. Cela peut entraîner des erreurs telles que E init_runtime : Le rknn_server sur le périphérique connecté est anormale lors de l'exécution de la démo Python RKNN. Dans ces cas, vous devez passer à la carte et démarrer manuellement le service rknn_server. Veuillez consulter la section 3.4.2, « Vérifier si l'environnement RKNPU2 est installé », pour plus de détails sur le démarrage du service rknn_server.

<!-- source: EN PDF p29; unit 300 -->

## 7 Documentation de référence {#7-reference-documentation}

<!-- source: EN PDF p29; unit 301 -->

Pour des instructions d'utilisation et d'interface plus détaillées de RKNN-Toolkit2 et RKNPU2, veuillez consulter le manuel "Rockchip_RKNPU_User_Guide_RKNN_SDK_EN.pdf".

{% endraw %}
