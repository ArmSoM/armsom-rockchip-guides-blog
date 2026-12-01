---
title: 'RKNN2 V2.5.0 Quickstart 1: flux de déploiement, plateformes et dépôts SDK'
description: 'RKNN2 V2.5.0 démarrage rapide 1: flux de déploiement, plateformes et dépôts SDK · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 Quickstart 1: flux de déploiement, plateformes et dépôts SDK'
translation_key: rknn-v250-sdk-quickstart-deployment-flow
slug: rknn-v250-sdk-quickstart-deployment-flow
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

**RKNN2 V2.5.0 démarrage rapide 1: flux de déploiement, plates-formes et dépôts SDK**

[RKNN2 V2.5.0 démarrage rapide 2: connexion matérielle et contrôle ADB](/fr/articles/rknn-v250-sdk-quickstart-hardware/)

[RKNN2 V2.5.0 démarrage rapide 3: Toolkit, Android/Linux Runtime et compilateurs](/fr/articles/rknn-v250-sdk-quickstart-environment/)

[RKNN2 V2.5.0 démarrage rapide 4: conversion et déploiement de MobileNet](/fr/articles/rknn-v250-sdk-quickstart-mobilenet/)

[RKNN2 V2.5.0 démarrage rapide 5: détection et évaluation de la précision YOLOV5](/fr/articles/rknn-v250-sdk-quickstart-yolov5/)

[RKNN2 V2.5.0 swickstart 6: Docker, problèmes de démarrage et références](/fr/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

## 1. Avant de commencer {#1-before-you-start}

Ce guide utilise le chemin le plus court pour vous guider dans la première série du SDK RKNN2, couvrant la connexion matérielle, la préparation de l'environnement, la conversion de modèle, le débogage à bord et le déploiement de la carte. Les principes de conversion des modèles, la configuration de quantification, la référence complète de l'API et le dépannage systématique dépassent le cadre du présent guide. Veuillez vous référer aux documents correspondants.

Remarque : Pour le flux de travail complet du développement, les descriptions d'interface Toolkit, l'analyse de précision/performance/mémoire, etc., veuillez consulter le guide de développement SDK RKNN2. Le matériel, les systèmes d'exploitation et les gammes de versions pris en charge sont assujettis au paquet de version SDK. Ce guide ne énumère que les informations nécessaires pour la première manche.

### 1.1 Objectifs du guide {#11-guide-objectives}

Après avoir rempli ce guide, vous devriez être en mesure de :

1. Confirmer que l'ordinateur hôte, le tableau de développement et l'environnement d'exécution RKNPU2 sont disponibles;

2. Utiliser RKNN-Toolkit2 pour convertir un modèle ONNX;

3. Exécuter la démo Python sur le tableau par le débogage à bord;

4. Compilez la démo C et exécutez-la sur le tableau;

5. Naviguez vers les documents de développement, de référence API ou de dépannage complets au besoin.

### 1.2 Cadre logiciel et composants clés {#12-software-framework-and-key-components}

Le flux de travail de développement SDK RKNN2 comprend principalement deux parties : le kit de développement côté PC et l'environnement d'exécution du tableau de développement :

Kit de développement côté PC : Vous pouvez utiliser RKNN-Toolkit2 pour convertir les modèles formés avec des cadres d'apprentissage profonds tels que ONNEX, PyTorch et TensorFlow en format RKNN, et vérifier les modèles sur le tableau de développement via le débogage à bord. RKNN Model Zoo fournit des exemples de conversion et de déploiement de modèles.

Environnement d'exécution du tableau de développement : Après la conversion du modèle, vous pouvez utiliser le RKNPU2 Runtime sur le tableau de développement pour charger et exécuter les modèles RKNN.

Les principaux éléments sont les suivants :

| Composante | Lieu de fonctionnement | Descriptif |
| --- | --- | --- |
| Boîte à outils RKNN2 | Côté PC | Outil Python pour la conversion de modèles, la quantification, le débogage embarqué et d'autres fonctionnalités de base |
| Serveur RKNN (rknn_server) | Côté du conseil | Service proxy de fond qui reçoit les commandes et les données transmises depuis le PC, appelle les interfaces Runtime côté carte correspondantes pour les exécuter, et retourne les résultats au PC |
| RKNPU2 Durée de fonctionnement (librknnrt.so) | Côté du conseil | Charge les modèles RKNN et effectue l'inférence des modèles RKNN sur le NPU |
| Zoo modèle RKNN | Côté PC / côté carte | Fournit des scripts de conversion et un code d'exemple Python/C++ pour des modèles communs tels que YOLOv5, YOLOv8 et MobileNet |

### 1.3 Sélectionnez l'exemple {#13-select-the-example}

Ce guide utilise les deux exemples suivants tout au long du flux de travail de première ligne :

| Exemple | Objectif | Répertoire du Zoo modèle |
| --- | --- | --- |
| Réseau mobile | Exemple de classification d'image | exemples/mobilenet |
| YOLOV5 | Exemple de détection d'objets | exemples/yolov5 |

Chaque exemple de modèle fournit à la fois les versions Python et C/C++ du code échantillon. Pour plus de commodité, ils sont appelés la démo Python RKNN et la démo C RKNN dans le reste de ce document. Différentes démos peuvent différer en utilisation. Veuillez suivre les étapes de README.md dans chaque répertoire.

### 1.4 Plates-formes et exigences de version supportées {#14-supported-platforms-and-version-requirements}

Les plateformes prises en charge sont les suivantes:

| Catégorie | Descriptif |
| --- | --- |
| Plates-formes matérielles | RK3562, série RK3566, série RK3568, série RK3576, série RK3588, série RV1126B |
| Ordinateur hôte | Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04 |
| Version Python | 3.8 (recommandé) |
| Version du pilote RKNPU2 | >= 0,9.8 recommandé |

Remarque : Assurez-vous que les versions de rknn_server, de la bibliothèque Runtime (librknnrt.so) et de RKNN-Toolkit2 sont cohérentes. Il est recommandé d'installer les dernières versions. Si vous utilisez un modèle RKNN avec des dimensions d'entrée dynamiques, les versions de rknn_server et la bibliothèque Runtime doivent être >= 1.5.0.

### 1.5 Obtenir le SDK et les dépôts de compagnes {#15-obtain-the-sdk-and-companion-repositories}

Il est recommandé de créer un nouveau répertoire pour stocker les dépôts RKNN. Par exemple, créez un dossier nommé Projets et placez les dépôts zoologiques RKNN-Toolkit2 et RKNN Model dans ce répertoire. Consultez les commandes suivantes :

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

La structure par défaut du répertoire utilisée dans les exemples suivants :

```text
Projects
├── rknn-toolkit2
│   ├── doc
│   ├── rknn-toolkit2
│   │   ├── packages
│   │   ├── docker
│   │   └── ...
│   ├── rknpu2
│   │   ├── runtime
│   │   └── ...
│   └── ...
└── rknn_model_zoo
    ├── datasets
    ├── examples
    └── ...
```

{% endraw %}
