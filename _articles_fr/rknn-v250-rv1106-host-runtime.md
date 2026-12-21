---
title: 'RV1103/RV1106 RKNN swickstart 3: environnement hôte et mini temps d''exécution'
description: 'RV1103/RV1106 RKNN swickstart 3: environnement hôte et mini temps de fonctionnement · RKNN2 V2.5.0'
excerpt: 'RV1103/RV1106 RKNN swickstart 3: environnement hôte et mini temps d''exécution'
translation_key: rknn-v250-rv1106-host-runtime
slug: rknn-v250-rv1106-host-runtime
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

**RV1103/RV1106 RKNN démarrage rapide 3: environnement hôte et mini temps de fonctionnement**

[RV1103/RV1106 RKNN démarrage rapide 4: conversion YOLOV5, déploiement Python et C](/fr/articles/rknn-v250-rv1106-yolov5/)

[RV1103/RV1106 RKNN Quickstart 5: Docker, numéros et références de première sortie](/fr/articles/rknn-v250-rv1106-docker-faq/)

{% raw %}

## 3. Installation de l'environnement d'accueil et de la carte {#3-host-and-board-environment-setup}

Ce chapitre prépare RKNN-Toolkit2, RKNPU2 et les outils de compilation nécessaires pour la première série. Le flux principal utilise l'installation directe sur l'ordinateur. Si vous voulez utiliser Docker, consultez le chapitre 5.

### 3.1 Installer la trousse d'outils RKNN2 {#31-install-rknn-toolkit2}

#### 3.1.1 Installer l'environnement Python {#311-install-the-python-environment}

Si Python 3.8 (recommandé) n'est pas installé sur le système, ou si plusieurs environnements Python existent, il est recommandé d'utiliser Miniforge pour créer un environnement Python 3.8 indépendant.

Étape 1: Installer Miniforge

Tout d'abord, vérifiez si Miniforge est déjà installé. Si elle est installée, sautez cette étape.

```text
conda -V
# Reference output: conda 23.3.1, indicating that the Miniforge conda version is 23.3.1
# If 'conda: command not found' is displayed, Miniforge is not installed
```

Si Miniforge n'est pas installé, téléchargez l'installateur:

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

Puis exécutez :

```text
chmod +x Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

Étape 2: Créer l'environnement Python

Entrez l'environnement de base Miniforge :

```text
source ~/miniforge3/bin/activate
# Upon successful activation, the command prompt changes to:
# (base) xxx@xxx:~$
```

Créer un environnement Python 3.8 nommé toollowline2 :

```text
conda create -n toolkit2 python=3.8
```

Activer l'environnement de la boîte à outils2 :

```text
conda activate toolkit2
# Upon successful activation, the command prompt changes to:
# (toolkit2) xxx@xxx:~$
```

Note : Toutes les commandes subséquentes liées au Python sont supposées être exécutées dans l'environnement toollowline2.

#### 3.1.2 Installer RKNN-Toolkit2 {#312-install-rknn-toolkit2}

Après avoir activé l'environnement toollowline2, RKNN-Toolkit2 peut être installé soit à partir de la source pip, soit à partir d'un paquet de roues local.

Méthode 1: Installer à partir de la source pip

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, upgrade it using:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

Méthode 2: Installation à partir d'un paquet de roues local

```text
# Switch to the rknn-toolkit2 directory
cd Projects/rknn-toolkit2/rknn-toolkit2

# Select the requirements file according to the Python version and processor architecture
# cpxx is the Python version number
pip install -r packages/x86_64/requirements_cpxx.txt
# pip install -r packages/arm64/arm64_requirements_cpxx.txt

# Install RKNN-Toolkit2
# x.x.x is the RKNN-Toolkit2 version number, and cpxx is the Python version number
pip install packages/x86_64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
# pip install packages/arm64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_aarch64.manylinux2014_aarch64.whl
```

### 3.2 Vérifier l'installation de la boîte à outils {#32-check-the-toolkit-installation}

Gardez l'environnement toollowline2 activé et entrez en mode interactif Python :

```text
python
```

Importez ensuite la classe RKNN :

```text
from rknn.api import RKNN
```

Si aucune erreur n'est signalée pendant l'importation, la vérification d'installation RKNN-Toolkit2 de base est passée.

Si l'installation échoue, reportez-vous aux sections d'installation et de dépannage RKNN-Toolkit2 de RKNN2_SDK_Development_Guide.

### 3.3 Installer ou vérifier l'environnement RKNPU2 à l'aide du système de gestion {#33-install-or-check-the-board-side-rknpu2-environment}

Pour plus de commodité, le reste du document utilise la « carte » pour se référer au tableau de développement.

La fonction de débogage embarqué de RKNN-Toolkit2 nécessite l'installation de l'environnement RKNPU2 sur la carte et de rknn_server pour fonctionner.

| Composante | Descriptif |
| --- | --- |
| Serveur RKNN (rknn_server) | Un service de proxy de fond qui fonctionne sur le tableau de développement. Il traite les données envoyées par l'ordinateur à travers USB et invoque le Mini Runtime côté carte pour effectuer l'inférence |
| Mini-temps de fonctionnement de RKNPU2 (librknnmrt.so) | Charge les modèles RKNN dans le système et invoque le NPU pour effectuer l'inférence |

#### 3.3.1 Vérifier la version du pilote RKNPU2 {#331-check-the-rknpu2-driver-version}

Exécutez la commande suivante sur le tableau pour interroger la version du pilote RKNPU2 :

```text
dmesg | grep -i rknpu
```

Comme le montre la figure suivante, la version du pilote RKNPU2 dans cet exemple est 0,8.5:

![Figure source en anglais · PDF 16](/assets/images/rknn-v250/rv1106/en/p016-figure-01.webp)

* Chiffre source en anglais · PDF 16*

Figure 3-1 Renseignements sur la version du pilote RKNPU2

Le firmware officiel de la carte de développement Rockchip comprend le pilote RKNPU2. Si la commande ci-dessus ne peut pas interroger la version du pilote NPU, un firmware tiers sans le pilote NPU peut être utilisé. Si le code source du firmware est disponible, définissez CONFIG_ROCKCHIP_RKNPU à y dans la configuration du noyau, recompilez le pilote du noyau et clignez-le.

Recommandation: version pilote RKNPU2 >= 0.9.2.

#### 3.3.2 Vérifier RKNPU2 Mini Runtime et serveur {#332-check-rknpu2-mini-runtime-and-server}

Si RKNN Server ou la bibliothèque Mini Runtime n'est pas installée sur le tableau, ou si leurs versions sont incohérentes, réinstallez l'environnement RKNPU2.

Remarque :

1. Si un modèle RKNN avec des dimensions d'entrée dynamiques est utilisé, les versions de la bibliothèque RKNN Server et Mini Runtime doivent être >= 1.5.0.

2. Les versions de rknn_server , la bibliothèque Mini Runtime et RKNN-Toolkit2 doivent être cohérentes. Il est recommandé d'installer des composants de la même dernière version.

Étape 1: Vérifiez si rknn_server peut être démarré

```text
# Switch to the board
adb shell

# Start rknn_server
restart_rknn.sh
```

Si la sortie est similaire à celle qui suit, rknn_server a démarré avec succès :

```text
start rknn server, version: x.x.x
```

Étape 2: Vérifiez les versions Serveur et Mini Runtime

```text
# Query the rknn_server version
strings /oem/usr/bin/rknn_server | grep -i "rknn_server version"

# Query the librknnmrt.so version
strings /oem/usr/lib/librknnmrt.so | grep -i "librknnmrt version"
```

Sortie de référence:

```text
rknn_server version: x.x.x
librknnmrt version: x.x.x
```

#### 3.3.3 Installer ou mettre à jour l'environnement RKNPU2 {#333-install-or-update-the-rknpu2-environment}

Si un environnement RKNPU2 compatible avec la version est déjà installé, sautez cette section.

Passez au répertoire rknpu2, utilisez ADB pour pousser les rknn_server et librknnmrt.so correspondants vers la carte, puis démarrez rknn_server :

```text
# Switch to the rknpu2 directory
cd Projects/rknn-toolkit2/rknpu2

# Push rknn_server to the board
adb push runtime/Linux/rknn_server/armhf-uclibc/usr/bin/* /oem/usr/bin

# Push librknnmrt.so
adb push runtime/Linux/librknn_api/armhf-uclibc/librknnmrt.so /oem/usr/lib

# Switch to the board
adb shell

# Grant executable permissions
chmod +x /oem/usr/bin/rknn_server
chmod +x /oem/usr/bin/start_rknn.sh
chmod +x /oem/usr/bin/restart_rknn.sh

# Restart the rknn_server service
restart_rknn.sh
```

### 3.4 Installer des outils de compilation {#34-install-compilation-tools}

#### 3.4.1 Installer CMake {#341-install-cmake}

Exécutez les commandes suivantes dans le terminal informatique :

```text
# Update package list
sudo apt update

# Install cmake
sudo apt install cmake
```

#### 3.4.2 Installer le compilateur {#342-install-the-compiler}

##### 3.4.2.1 Confirmer l ' architecture du système du Conseil de développement {#3421-confirm-the-development-board-system-architecture}

Exécutez la commande suivante sur l'ordinateur :

```text
adb shell uname -a
```

La sortie de référence est montrée ci-dessous. armv7l indique l'architecture ARMv7, qui appartient à l'architecture armhf. Ce type d'architecture sera utilisé plus tard lors de la compilation de la démo RKNN C.

```text
Linux Rockchip 5.10.160 #1 Tue Oct 24 18:52:11 CST 2023 armv7l GNU/Linux
```

##### 3.4.2.2 Installer le compilateur croisé GCC {#3422-install-the-gcc-cross-compiler}

Lien de téléchargement du CCG : https://console.zbox.filez.com/l/c1cKaR (Code d'extraction : rknn ).

Après le téléchargement, extraire le paquet. Il est recommandé d'extraire le paquetage GCC dans le répertoire Projets:

```text
Projects
├── rknn-toolkit2
├── rknn_model_zoo
└── arm-rockchip831-linux-uclibcgnueabihf
```

Le chemin du compilateur GCC utilisé dans les exemples suivants est :

```text
Projects/arm-rockchip831-linux-uclibcgnueabihf/bin/arm-rockchip831-linux-uclibcgnueabihf
```

### 3.5 Prévérification de l'environnement de fonctionnement {#35-runtime-environment-pre-check}

Avant la conversion du modèle, il est recommandé de procéder aux vérifications suivantes:

| Vérifier l'élément | Commande ou emplacement | Résultat prévu |
| --- | --- | --- |
| Boîte à outils | Entrez Python comme décrit dans la section 3.2 et exécutez à partir de rknn.api import RKNN | Aucune erreur |
| Modèle Zoo | Projets/rknn_model_zoo/exemples/yolov5 | Exemple de répertoire existe |
| ADB | Dispositifs adb | Le statut de la carte de développement est un dispositif |
| Pilote RKNPU2 | shell adb "dmesg &#124; grep -i rknpu" | Les informations du pilote RKNPU2 peuvent être consultées |
| Serveur RKNN | shell adb restart_rknn.sh | rknn_server commence normalement |
| Version Mini Runtime | Interroger les versions de rknn_server et librknnmrt.so | Les versions sont cohérentes |
| Marque | Châssis --version | Les informations de version sont affichées correctement |
| GCC | Vérifier les projets/arm-rockchip831-linux-uclibcgnueabihf | Le répertoire des compilateurs croisés existe |

Après les vérifications ci-dessus passent, continuer avec le premier modèle.

{% endraw %}
