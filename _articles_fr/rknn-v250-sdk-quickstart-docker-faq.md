---
title: 'RKNN2 V2.5.0 Quickstart 6: Docker, problèmes de démarrage et références'
description: 'RKNN2 V2.5.0 swickstart 6: Docker, problèmes de démarrage et références · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 Quickstart 6: Docker, problèmes de démarrage et références'
translation_key: rknn-v250-sdk-quickstart-docker-faq
slug: rknn-v250-sdk-quickstart-docker-faq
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

[RKNN2 V2.5.0 démarrage rapide 5: détection et évaluation de la précision YOLOV5](/fr/articles/rknn-v250-sdk-quickstart-yolov5/)

**RKNN2 V2.5.0 swickstart 6: Docker, problèmes de démarrage et références**

{% raw %}

## 5. Exécuter la démo Python RKNN dans Docker (facultatif) {#5-run-rknn-python-demo-in-docker-optional}

Si vous devez exécuter la démo Python RKNN dans un environnement Docker, veuillez consulter le contenu de ce chapitre pour préparer l'environnement de développement.

Veuillez noter que nous fournissons ici une image Docker contenant l'environnement RKNN-Toolkit2, permettant aux utilisateurs de lancer directement la démo Python RKNN sans se soucier des problèmes d'installation d'environnement. Cependant, cette image Docker ne comprend qu'un environnement propre RKNN-Toolkit2 et est spécialement conçue pour exécuter la démo Python RKNN.

### 5.1 Installer Docker {#51-install-docker}

Si Docker est déjà installé, vous pouvez sauter cette étape. Si elle n'est pas installée, veuillez suivre la documentation officielle pour l'installation.

Lien de documentation officielle d'installation Docker: https://docs.docker.com/install/linux/docker- ce/ubuntu/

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

### 5.2 Préparer l'image RKNN-Toolkit2 {#52-prepare-the-rknn-toolkit2-image}

Cette section introduit deux méthodes pour créer l'environnement d'image RKNN-Toolkit2. Vous pouvez choisir l'une ou l'autre méthode.

**1. Créez l'image RKNN-Toolkit2 en utilisant un fichier Docker**

Dans le projet RKNN-Toolkit2, le dossier docker/docker_file fournit un fichier Dockerfile pour la construction de l'environnement de développement RKNN-Toolkit2. Les utilisateurs peuvent créer une image en utilisant la commande de construction de docker, comme indiqué ci-dessous :

```text
# Note: Replace 'xx' and 'x.x.x' with the actual version numbers
cd Projects/rknn-toolkit2/rknn-toolkit2/docker/docker_file/ubuntu_xx_xx_cpxx
docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

**2. Créez l'image RKNN-Toolkit2 en chargeant un fichier image Docker préemballé**

Téléchargez les fichiers de projet RKNN-Toolkit2 pour la version correspondante à partir du lien suivant. Après avoir extrait les fichiers, le dossier docker/docker_image fournit une image Docker préemballée avec tous les environnements de développement.

Docker fichier image lien de téléchargement du lecteur cloud: https://console.zbox.filez.com/l/I00fc3 (code d'extraction: rknn)

Exécutez la commande suivante pour charger le fichier image pour la version Python correspondante.

```text
# Note: Replace 'x.x.x' with the actual version number of RKNN-Toolkit2, and 'cpxx' with the Python version
docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

Une fois l'image créée ou chargée avec succès, vous pouvez afficher les informations de l'image Docker en utilisant la commande suivante :

```text
docker images
```

Les informations correspondantes de l'image RKNN-Toolkit2 sont affichées comme suit:

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

### 5.3 Lancer la démo Python RKNN dans Docker {#53-run-the-rknn-python-demo-in-docker}

Remarque : Assurez-vous que le tableau a installé l'environnement RKNPU2. Dans la négative, veuillez consulter la section 3.3 pour obtenir des instructions d'installation.

**1. Carter les fichiers et lancer le conteneur**

Veuillez consulter la section 1.5 pour télécharger le projet RKNN Model Zoo localement. Ensuite, mapper le conteneur dans le conteneur et exécuter le conteneur en utilisant la commande docker run. Après avoir couru, vous entrez dans l'environnement de la caisse du conteneur. Consultez les commandes suivantes :

```text
# Use the docker run command to create and run the RKNN-Toolkit2 container
# Map local files into the container by attaching the -v <host src folder>:<image dst folder> parameter
docker run -t -i --privileged \
    -v /dev/bus/usb:/dev/bus/usb \
    -v /Projects/rknn_model_zoo:/rknn_model_zoo \
    rknn-toolkit2:x.x.x-cpxx \
    /bin/bash
```

**2. Préparer le modèle et le convertir dans le conteneur**

Après avoir entré le conteneur, suivez les étapes de la section 4.2.1 pour télécharger et convertir le modèle YOLOV5 à l'intérieur du conteneur.

**3. Lancer la démo Python RKNN dans le conteneur**

Suivez les étapes de la section 4.2.2 pour exécuter la démo Python RKNN. Se référer à la commande suivante :

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd rknn_model_zoo/examples/yolov5/python

# Run the yolov5.py script to run the yolov5 model on the board
# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform}
# Note: Here, we use rk3588 as an example platform. If using a different board, modify the platform type in the command accordingly.
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588
```

Remarque : Lorsque vous utilisez USB pour connecter la carte de développement, assurez-vous qu'un seul service de serveur adb fonctionne sur l'ordinateur local et le conteneur Docker en même temps. Si vous devez connecter la carte de développement dans un conteneur Docker, exécutez le serveur de commande adb kill-server dans le terminal de l'ordinateur pour mettre fin au service de serveur adb sur l'ordinateur local.

## 6. Questions communes de démarrage et prochaines étapes {#6-common-startup-issues-and-next-steps}

Ce chapitre énumère les problèmes qui peuvent être rencontrés lors de la première exécution et les méthodes de dépannage correspondantes. Pour connaître la FAQ complète, les problèmes de conversion des modèles, les problèmes de précision, les problèmes de performance et les problèmes de mémoire, veuillez consulter le chapitre 10 «FAQ» du document du guide de développement SDK RKNN2.

### 6.1 Dispositifs adb ne montre aucun dispositif {#61-adb-devices-shows-no-device}

Vous pouvez essayer les méthodes suivantes pour résoudre ce problème:

1. Vérifiez si la connexion est correcte, reconnectez le câble de données, essayez d'utiliser un port USB différent sur l'ordinateur, ou remplacez le câble de données.

2. Lorsque vous utilisez USB pour connecter la carte de développement, assurez-vous qu'un seul service de serveur adb fonctionne sur l'ordinateur local et le conteneur Docker en même temps. Par exemple, si vous devez connecter le tableau de développement dans un conteneur Docker, exécutez le serveur de commande adb kill-server dans le terminal de l'ordinateur pour mettre fin au service de serveur adb sur l'ordinateur local.

3. Si vous rencontrez l'erreur suivante, elle indique que adb n'est pas installé. Vous devez exécuter la commande d'installation sudo apt install adb pour installer adb.

```text
command 'adb' not found, but can be installed with:
sudo apt install adb
```

### 6.2 Démarrer manuellement le service rknn_server {#62-manually-start-the-rknn_server-service}

La fonction de débogage embarqué de RKNN-Toolkit2 exige que la carte ait installé l'environnement RKNPU2 et que le service rknn_server fonctionne.

Cependant, certaines cartes de développement peuvent ne pas avoir le service rknn_server démarré par défaut après l'alimentation ou redémarrer. Cela peut entraîner des erreurs telles que E init_runtime : Le rknn_server sur le périphérique connecté est anormale lors de l'exécution de la démo Python RKNN. Dans ce cas, veuillez consulter la section 3.3.2 pour obtenir des précisions sur le démarrage manuel du service rknn_server.

### 6.3 Navigation des documents {#63-document-navigation}

Après la première exécution, veuillez saisir le document principal correspondant selon votre tâche, au lieu de chercher l'API complète ou la configuration avancée dans ce démarrage rapide.

| Contenu à explorer plus avant | Document principal / entrée |
| --- | --- |
| Configuration complète d'installation, de conversion et de quantification RKNN-Toolkit2 | Guide de développement du SDK RKNN2 |
| Méthodes, paramètres et valeurs de retour de la boîte à outils (API Python) | Guide de développement du SDK RKNN2 |
| Référence API de l'exécution C | Référence de l'API RKNN2 Durée d'exécution C |
| Installation de la boîte à outils / Environnement NPU / conversion du modèle / évaluation du modèle FAQ | Guide de développement du SDK RKNN2 |
| Analyse de précision du modèle (accuracy_analysis) | Guide de développement du SDK RKNN2 |
| Installation RKNN-Toolkit2 basée sur Docker | Guide de développement du SDK RKNN2 |
| Utilisation de chaque exemple de modèle dans le zoo modèle RKNN | rknn_model_zoo/exemples/&lt;model_name&gt;/README.md |

{% endraw %}
