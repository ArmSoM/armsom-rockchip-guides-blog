---
title: 'RK2118 NPU Quickstart, partie 2: environnement hôte et installation Toolkit2'
description: 'RK2118 NPU quickstart, partie 2: environnement hôte et installation Toolkit2 · RKNN2 V2.5.0'
excerpt: 'RK2118 NPU Quickstart, partie 2: environnement hôte et installation Toolkit2'
translation_key: rknn-v250-rk2118-host-environment
slug: rknn-v250-rk2118-host-environment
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

**RK2118 série de démarrage rapide · 2/5**

[RK2118 NPU quickstart, partie 1: matériel, connexions et console série](/fr/articles/rknn-v250-rk2118-hardware/)

**RK2118 NPU Quickstart, partie 2: environnement hôte et installation Toolkit2**

[RK2118 NPU quickstart, partie 3: firmware RT-Thread et DSP](/fr/articles/rknn-v250-rk2118-firmware/)

[RK2118 NPU quickstart, partie 4: conversion du modèle, entrées USB et résultats d'inférence](/fr/articles/rknn-v250-rk2118-model-demo/)

[RK2118 NPU quickstart, partie 5: Docker, FAQ et références](/fr/articles/rknn-v250-rk2118-docker-faq/)

<!-- rk2118-series:end -->

{% raw %}

## 3. Préparer l ' environnement de développement {#3-prepare-development-environment}

Ce chapitre présente comment installer l'environnement de développement directement sur l'ordinateur. Le processus d'exécution du programme d'exemple suivant sera également expliqué en utilisant l'installation directe comme exemple. Si vous devez exécuter le programme d'échantillon dans un environnement Docker, vous pouvez consulter le chapitre 5 pour préparer l'environnement de développement.

Ce chapitre est divisé en trois parties:

- Télécharger les dépôts RKNN connexes

- Installez l'environnement RKNN-Toolkit2 sur l'ordinateur

- Préparer le SDK RK2118

### 3.1 Télécharger les dépôts RKNN {#31-download-rknn-related-repositories}

Il est recommandé de créer un nouveau répertoire pour stocker les dépôts RKNN. Par exemple, créez un dossier nommé « Projets » et placez les dépôts RKNN-Toolkit2 dans ce répertoire. Se référer aux commandes suivantes :

```text
# Create the 'Projects' folder
mkdir Projects

# Switch to this directory
cd Projects

# Download the RKNN-Toolkit2 repository
git clone https://github.com/airockchip/rknn-toolkit2.git --depth 1

# Notice:
# 1. Parameter --depth 1 means to clone only the latest commit
# 2. If the 'git clone' command fails, you can also download the compressed file directly from GitHub and unzip it locally in this directory.
```

Structure générale des répertoires:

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
```

### 3.2 Installer l'environnement RKNN-Toolkit2 sur ordinateur {#32-install-the-rknn-toolkit2-environment-on-the-computer}

#### 3.2.1 Installer Python {#321-install-python}

Si l'environnement Python 3.8 n'est pas installé sur votre système, ou s'il y a plusieurs versions de Python installées, il est recommandé d'utiliser Miniforge pour créer un nouvel environnement Python 3.8.

##### 3.2.1.1 Installation de miniforge {#3211-install-miniforge}

Dans la fenêtre du terminal de l'ordinateur, exécutez la commande suivante pour vérifier si miniforge est installé. Si vous avez déjà installé, vous pouvez sauter cette étape.

```text
conda -V
# Reference output: conda 24.3.0, indicating that Miniforge Conda version is 24.3.0
# If it shows 'conda: command not found', it means Miniforge Conda is not installed.
```

Si Miniforge n'est pas installé, vous pouvez télécharger l'installateur Miniforge à partir du lien suivant:

```text
https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

Ensuite, installez miniforge en utilisant la commande suivante :

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

##### 3.2.1.2 Créer un environnement Python en utilisant la miniforge {#3212-create-python-environment-using-miniforge}

Dans la fenêtre du terminal de l'ordinateur, exécutez la commande suivante pour passer à l'environnement de base de conda :

```text
source /opt/miniforge3/bin/activate
# Upon successful activation, the command prompt will change to the following form:
# (base) xxx@xxx:~$
```

Créer un environnement Python 3.8 nommé 'toolkit2' en utilisant la commande suivante :

```text
conda create -n toolkit2 python=3.8
```

Activez l'environnement « toolkit2 ». Par la suite, RKNN-Toolkit2 sera installé dans cet environnement.

```text
conda activate toolkit2
# (toolkit2) xxx@xxx:~$
```

#### 3.2.2 Installer la trousse d'outils RKNN2 {#322-install-rknn-toolkit2}

Après avoir activé l'environnement « toolkit2 », vous pouvez installer RKNN-Toolkit2 en utilisant la source pip ou un paquet de roues local : - Installer via la source pip

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

- Installer via un paquet de roues local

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

#### 3.2.3 Vérifier si l'environnement RKNN-Toolkit2 est installé avec succès {#323-check-if-the-rknn-toolkit2-environment-is-installed-successfully}

Exécutez la commande suivante. Si aucune erreur n'est signalée, elle indique que l'environnement RKNN-Toolkit2 a été installé avec succès.

```text
# Switch to Python interactive mode
python

# Import the RKNN class
from rknn.api import RKNN
```

Si l'installation échoue, veuillez vous référer au chapitre 5.4.2, « RKNN-Toolkit2 Installation Issues », dans le document « RKNN2_SDK_Development_Guide_V2.5.0.pdf ». Il fournit des solutions détaillées pour résoudre les défaillances d'installation d'environnement RKNN-Toolkit2.

{% endraw %}
