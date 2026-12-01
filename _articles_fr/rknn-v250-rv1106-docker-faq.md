---
title: 'RV1103/RV1106 RKNN Quickstart 5: Docker, numéros de première sortie et références'
description: 'RV1103/RV1106 RKNN swickstart 5 : Docker, numéros et références de première sortie · RKNN2 V2.5.0'
excerpt: 'RV1103/RV1106 RKNN Quickstart 5: Docker, numéros de première sortie et références'
translation_key: rknn-v250-rv1106-docker-faq
slug: rknn-v250-rv1106-docker-faq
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

[RV1103/RV1106 RKNN démarrage rapide 4: conversion YOLOV5, déploiement Python et C](/fr/articles/rknn-v250-rv1106-yolov5/)

**RV1103/RV1106 RKNN swickstart 5 : Docker, numéros et références de première sortie**

{% raw %}

## 5. Lancer la démo Python RKNN dans Docker (facultatif) {#5-run-the-rknn-python-demo-in-docker-optional}

Si vous ne voulez pas installer l'environnement RKNN-Toolkit2 directement sur l'ordinateur, vous pouvez utiliser une image Docker contenant l'environnement RKNN-Toolkit2 pour exécuter la démo Python de RKNN.

Note : L'image Docker de ce chapitre ne contient que l'environnement RKNN-Toolkit2 et est principalement utilisée pour exécuter la démo Python RKNN. L'environnement RKNPU2 côté carte doit encore être préparé conformément à la section 3.3.

### 5.1 Installer Docker {#51-install-docker}

Si Docker est déjà installé, sautez cette section. Sinon, consultez le guide d'installation officiel Docker : https://docs.docker.com/install/linux/docker-ce/ubuntu/.

Après l'installation, ajoutez l'utilisateur actuel au groupe d'utilisateurs Docker :

```text
# Create the docker group
sudo groupadd docker

# Add the current user to the docker group
sudo usermod -aG docker $USER

# Activate the docker group
newgrp docker

# Verify that docker commands can be executed without sudo
docker run hello-world
```

Lorsque la sortie est réussie, elle est affichée comme suit :

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
```

### 5.2 Préparer l'image de la trousse d'outils RKNN2 Docker {#52-prepare-the-rknn-toolkit2-docker-image}

Vous pouvez soit construire une image à partir d'un fichier Dockerfile, soit charger un fichier d'image Docker emballé.

#### 5.2.1 Construire une image à partir d'un fichier Docker {#521-build-an-image-from-a-dockerfile}

Le répertoire docker/docker_file du projet RKNN-Toolkit2 fournit Dockerfiles:

```text
# xx and x.x.x represent version numbers. Replace them with the actual values
cd Projects/rknn-toolkit2/rknn-toolkit2/docker/docker_file/ubuntu_xx_xx_cpxx

docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

#### 5.2.2 Charger une image emballée {#522-load-a-packaged-image}

Lien de téléchargement d'image Docker: https://console.zbox.filez.com/l/I00fc3 (Code d'extraction: rknn ).

Exécuter :

```text
# x.x.x is the RKNN-Toolkit2 version, and cpxx is the Python version

docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

#### 5.2.3 Vérifier l'image {#523-check-the-image}

```text
docker images
```

Sortie de référence:

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

### 5.3 Lancer la démo Python RKNN dans le conteneur {#53-run-the-rknn-python-demo-in-the-container}

D'abord, préparez localement le zoo modèle RKNN conformément à la section 1.5, puis mapez le répertoire et le périphérique USB dans le conteneur:

```text
# -v <host src folder>:<image dst folder> maps a local directory into the container

docker run -t -i --privileged \
    -v /dev/bus/usb:/dev/bus/usb \
    -v "$HOME/Projects/rknn_model_zoo:/rknn_model_zoo" \
    rknn-toolkit2:x.x.x-cpxx \
    /bin/bash
```

Après avoir pénétré dans le contenant, préparer le modèle:

```text
cd /rknn_model_zoo/examples/yolov5/model
./download_model.sh
```

Convertir le modèle:

```text
cd /rknn_model_zoo/examples/yolov5/python
python convert.py ../model/yolov5s_relu.onnx rv1106 i8 ../model/yolov5s_relu.rknn
```

Lancer la démo Python RKNN :

```text
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rv1106
```

Après que le script ait réussi, la sortie est similaire à la suivante. class est la classe prédite, score est le score de confiance, (xmin, ymin) est la coordonnée supérieure gauche de la boîte de détection, et (xmax, ymax) est la coordonnée inférieure droite.

```text
# class @ (xmin, ymin, xmax, ymax) score
person @ (209 243 286 510) 0.880
person @ (479 238 560 527) 0.871
person @ (109 238 231 534) 0.840
bus @ (91 129 555 464) 0.692
```

## 6. Questions communes relatives aux premières courses et prochaines étapes {#6-common-first-run-issues-and-next-steps}

Ce chapitre ne couvre que les problèmes de connexion, de serveur et de mémoire les plus courants rencontrés lors de la première exécution. Pour plus d'informations sur l'installation des outils, la conversion des modèles et le dépannage systématique, reportez-vous à RKNN2_SDK_Development_Guide. Pour les questions liées à l'API, reportez-vous à RKNN2_Toolkit_Python_API_Reference, RKNN2_Toolkit_Lite_Python_API_Reference ou RKNN2_Runtime_C_API_Reference selon l'interface utilisée.

### 6.1 Impossible de reconnaître l'appareil {#61-device-cannot-be-recognized}

Si aucun appareil n'est affiché par les appareils adb, vérifiez les éléments suivants dans l'ordre :

1. Vérifiez si le câble est correctement connecté et reconnectez-le.

2. Essayez un autre port USB sur l'ordinateur.

3. Remplacer le câble de données.

4. Lors de la connexion de la carte de développement par USB, assurez-vous qu'un seul serveur ADB fonctionne entre l'ordinateur local et le conteneur Docker. Si vous devez connecter le tableau de développement à partir d'un conteneur Docker, lancez d'abord la commande suivante sur l'ordinateur local :

```text
adb kill-server
```

Si l'erreur suivante s'affiche, ADB n'est pas installé sur le système :

```text
command 'adb' not found, but can be installed with:
sudo apt install adb
```

Installez-le en utilisant :

```text
sudo apt install adb
```

### 6.2 rknn_server ne démarre pas correctement {#62-rknn_server-does-not-start-correctly}

La fonction de débogage embarqué de RKNN-Toolkit2 nécessite l'installation de l'environnement RKNPU2 sur la carte et de rknn_server pour fonctionner correctement. Sur certains systèmes de cartes de développement, rknn_server n'est pas démarré automatiquement au démarrage. Dans ce cas, exécuter la démo Python RKNN peut produire:

```text
E init_runtime: The rknn_server on the concected device is abnormal.
```

Démarrez manuellement :

```text
adb shell
restart_rknn.sh
```

Si le problème persiste, retournez à la 3.3.2 Vérifiez RKNPU2 Mini Runtime et Server pour vérifier les composants et les versions.

### 6.3 Mémoire insuffisante Causes Modèle Défaillance de chargement {#63-insufficient-memory-causes-model-loading-failure}

Les cartes de développement RV1103/RV1103B/RV1106/RV1106B ont une mémoire limitée. Si le processus rkipc est déjà en cours sur le tableau, le chargement du modèle peut échouer avec l'erreur suivante:

```text
E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_MODEL_INVALID
```

Entrez le tableau et terminez le processus rkipc:

```text
adb shell

# View the currently running processes and find the PID corresponding to rkipc
top

# Terminate the rkipc process
kill -9 PID
```

### 6.4 Documentation sur les étapes suivantes {#64-next-step-documentation}

Après la première exécution, se référer au document principal correspondant pour les tâches de développement ultérieures au lieu de continuer à chercher des flux de développement complets, des descriptions d'API ou une configuration avancée dans ce démarrage rapide.

| Besoin de recherche / Objectif d'apprentissage | Référence recommandée |
| --- | --- |
| RK3588 et autres plateformes : configuration d'environnement pour la première fois RKNN2 SDK, conversion de modèles et vérification du déploiement | RKNN2_SDK_QuickStart |
| Plateforme RK2118 : configuration d'environnement RKNN2 SDK, conversion de modèles et vérification du déploiement | RKNN2_RK2118_QuickStart |
| Développement de bout en bout : architecture de pile logicielle RKNN2, conversion et quantification des modèles, analyse de précision/performance, déploiement complet et dépannage | RKNN2_SDK_Development_Guide |
| Conversion et analyse de modèles côté PC : méthodes, paramètres et valeurs de retour de l'API Python RKNN-Toolkit2 | RKNN2_Toolkit_Python_API_Reference |
| Déploiement Python côté carte légère : méthodes, paramètres et valeurs de l'API Python RKNN-Toolkit-Lite2 | RKNN2_Toolkit_Lite_Python_API_Reference |
| Déploiement C/C++ côté carte : API C côté carte, structures, dénombrements, codes d'erreur et interfaces liées à Mini Runtime | RKNN2_Runtime_C_API_Reference |
| Évaluation de la compatibilité des modèles: liste des opérateurs supportés par RKNN et contraintes connexes | RKNN2_Supported_Operators_and_Constraints_Reference |

Note: Le présent document est destiné à RV1103/RV1103B/RV1106/RV1106B. La bibliothèque d'exécution côté carte utilisée dans ce guide est RKNPU2 Mini Runtime ( librknnmrt.so ). RKNN2_Runtime_C_API_Reference est le nom du document pour la référence de l'API Runtime C. Lors de son utilisation, sélectionnez les interfaces applicables à la plate-forme actuelle et à la version SDK.

{% endraw %}
