---
title: 'RK2118 NPU quickstart, partie 5: Docker, FAQ et références'
description: 'RK2118 NPU quickstart, partie 5: Docker, FAQ et références · RKNN2 V2.5.0'
excerpt: 'RK2118 NPU quickstart, partie 5: Docker, FAQ et références'
translation_key: rknn-v250-rk2118-docker-faq
slug: rknn-v250-rk2118-docker-faq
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

**RK2118 série de démarrage rapide · 5/5**

[RK2118 NPU quickstart, partie 1: matériel, connexions et console série](/fr/articles/rknn-v250-rk2118-hardware/)

[RK2118 NPU quickstart, partie 2: environnement hôte et installation Toolkit2](/fr/articles/rknn-v250-rk2118-host-environment/)

[RK2118 NPU quickstart, partie 3: firmware RT-Thread et DSP](/fr/articles/rknn-v250-rk2118-firmware/)

[RK2118 NPU quickstart, partie 4: conversion du modèle, entrées USB et résultats d'inférence](/fr/articles/rknn-v250-rk2118-model-demo/)

**RK2118 NPU quickstart, partie 5 : Docker, FAQ et références**

<!-- rk2118-series:end -->

{% raw %}

## 5. Conversion du modèle RKNN dans Docker (facultatif) {#5-rknn-model-conversion-in-docker-optional}

Si vous devez exécuter la démo Python RKNN dans un environnement Docker, veuillez consulter le contenu de ce chapitre pour préparer l'environnement de développement.

Veuillez noter que nous fournissons ici une image Docker contenant l'environnement RKNN-Toolkit2, permettant aux utilisateurs de lancer directement la démo Python de RKNN sans se soucier des problèmes d'installation d'environnement. Cependant, cette image Docker ne comprend qu'un environnement propre RKNN-Toolkit2 et est spécialement conçue pour exécuter la démo Python de RKNN.

Ce chapitre est divisé en trois parties:

- Installer Docker

- Installez l'environnement RKNN-Toolkit2 dans Docker

- Comment exécuter la démo Python RKNN

### 5.1 Installer Docker {#51-install-docker}

Si Docker est déjà installé, vous pouvez sauter cette étape. Si elle n'est pas installée, veuillez suivre la documentation officielle pour l'installation.

Lien de documentation officielle d'installation Docker: https://docs.docker.com/install/linux/docker-ce/ubuntu/

Remarque : Il est nécessaire d'ajouter l'utilisateur au groupe 'docker'.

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

La sortie de référence pour une installation réussie est la suivante:

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
```

### 5.2 Installer l'environnement RKNN-Toolkit2 dans Docker {#52-install-the-rknn-toolkit2-environment-in-docker}

#### 5.2.1 Préparer l'image RKNN-Toolkit2 {#521-prepare-the-rknn-toolkit2-image}

Cette section introduit deux méthodes pour créer l'environnement d'image RKNN-Toolkit2. Vous pouvez choisir l'une ou l'autre méthode.

**1. Créer l'image RKNN Toolkit2 en utilisant un fichier Docker**

Dans le projet RKNN-Toolkit2, le dossier 'docker/docker_file' fournit un fichier Dockerfile pour la construction de l'environnement de développement RKNN-Toolkit2. Les utilisateurs peuvent créer une image en utilisant la commande 'docker build', comme indiqué ci-dessous:

```text
# Note: Replace 'xx' and 'x.x.x' with the actual version numbers
cd Projects/rknn-toolkit2/rknn-toolkit2/docker/docker_file/ubuntu_xx_xx_cpxx
docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

**2. Créez l'image RKNN Toolkit2 en chargeant un fichier image Docker pré-emballé**

Téléchargez les fichiers de projet RKNN-Toolkit2 pour la version correspondante à partir du lien suivant. Après avoir extrait les fichiers, le dossier 'docker/docker_image' fournit une image Docker préemballée avec tous les environnements de développement.

Télécharger le lien depuis le lecteur cloud: https://console.zbox.filez.com/l/I00fc3 (Code d'extraction: rknn)

Exécutez la commande suivante pour charger la version Python correspondante du fichier image.

```text
# Note: Replace 'x.x.x' with the actual version number of RKNN-Toolkit2, and 'cpxx' with the Python version
docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

#### 5.2.2 Renseignements sur l'image de requête {#522-query-image-information}

Après avoir créé ou chargé une image avec succès, vous pouvez visualiser les informations d'image Docker en utilisant la commande suivante :

```text
docker images
```

Les informations correspondantes de l'image RKNN-Toolkit2 sont affichées comme suit.

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

### 5.3 Conversion du modèle {#53-model-conversion}

- Carte les fichiers et lance le conteneur

Veuillez consulter le chapitre 3.1 pour télécharger le projet de fil rt localement. Ensuite, mapper le conteneur dans le conteneur et exécuter le conteneur en utilisant la commande 'docker run'. Après avoir couru, il passera à l'environnement de la caisse du conteneur. Se référer aux commandes suivantes :

```text
# Use the docker run command to create and run the RKNN Toolkit2 container
# Map local files into the container by attaching the -v <host src folder>:<image dst folder> parameter
docker run -t -i --privileged \
    -v /dev/bus/usb:/dev/bus/usb \
    -v /Projects/rt-thread:/rt-thread \
    rknn-toolkit2:x.x.x-cpxx \
    /bin/bash
```

- Conversion du modèle

Passez au répertoire rt-thread/components/rknpu/examples/rknn_benchmark/res et exécutez le script convert.py.

```text
cd rt-thread/components/rknpu/examples/rknn_benchmark/res
python convert.py
```

## 6. FAQ {#6-faq}

### 6.1 Aucun dispositif adb visible {#61-no-adb-device-visible}

RK2118 ne supporte actuellement pas le débogage via adb, de sorte que vous ne verrez aucun périphérique adb lors de l'utilisation de cette commande.

### 6.2 Le rôle du service rknn_demo_server {#62-the-role-of-the-rknn_demo_server-service}

Le service rknn_demo_server sur RK2118 n'est pas utilisé pour le débogage de carte avec RKNN-Toolkit2. Il fournit plutôt le service de communication entre le PSD et l'unité de gestion.

## 7. Documents de référence {#7-reference-documents}

- Pour des descriptions plus détaillées de l'utilisation et de l'interface de RKNN-Toolkit2 et RKNPU2, veuillez consulter RKNN2_SDK_Development_Guide_V2.5.0.pdf .

- Pour les documents pertinents de RK2118, veuillez consulter Rockchip_Developer_Guide_RK2118_CN.pdf .

Remarque : Pour les documents à l'appui dont le nom de fichier fixe n'est pas précisé dans ce guide, utilisez les noms de document réels dans le paquet de diffusion SDK actuel.

{% endraw %}
