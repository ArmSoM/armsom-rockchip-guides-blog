---
title: 'RV1103/RV1106 RKNN démarrage rapide 1: flux de déploiement, plateformes et dépôts'
description: 'RV1103/RV1106 RKNN démarrage rapide 1: flux de déploiement, plateformes et dépôts · RKNN2 V2.5.0'
excerpt: 'RV1103/RV1106 RKNN démarrage rapide 1: flux de déploiement, plateformes et dépôts'
translation_key: rknn-v250-rv1106-deployment-flow
slug: rknn-v250-rv1106-deployment-flow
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

**RV1103/RV1106 RKNN démarrage rapide 1: flux de déploiement, plates-formes et dépôts**

[RV1103/RV1106 RKNN démarrage rapide 2 : connexions matérielles et contrôles des appareils](/fr/articles/rknn-v250-rv1106-hardware/)

[RV1103/RV1106 RKNN démarrage rapide 3: environnement hôte et mini-temps de fonctionnement](/fr/articles/rknn-v250-rv1106-host-runtime/)

[RV1103/RV1106 RKNN démarrage rapide 4: conversion YOLOV5, déploiement Python et C](/fr/articles/rknn-v250-rv1106-yolov5/)

[RV1103/RV1106 RKNN Quickstart 5: Docker, numéros et références de première sortie](/fr/articles/rknn-v250-rv1106-docker-faq/)

{% raw %}

## 1. Avant de commencer {#1-before-you-begin}

Ce guide fournit le chemin le plus court pour terminer la première course RKNN SDK sur RV1103/RV1103B/RV1106/RV1106B, y compris la connexion matérielle, les vérifications d'environnement, la conversion de modèle, le débogage à bord et le déploiement C/C++ sur le tableau.

Note: Pour le flux de développement complet, la conversion et la quantisation des modèles, l'installation d'environnement et le dépannage systématique, se référer à RKNN2_SDK_Development_Guide. Pour les API Python RKNN-Toolkit2, reportez-vous à RKNN2_Toolkit_Python_API_Reference. Pour les API Python de RKNN-Toolkit-Lite2, reportez-vous à RKNN2_Toolkit_Lite_Python_API_Reference. Pour les API C côté carte et les interfaces RKNPU2 Mini Runtime ( librknnmrt.so ) liées, reportez-vous à RKNN2_Runtime_C_API_Reference.

### 1.1 Objectifs du présent guide {#11-goals-of-this-guide}

Après avoir rempli ce guide, vous devriez être en mesure de :

1. Confirmez que l'hôte et le tableau de développement sont correctement connectés.

2. Installez et vérifiez l'environnement de développement RKNN-Toolkit2.

3. Vérifiez ou mettez à jour les mini-runtimes RKNPU2 côté carte ( librknnmrt.so ) et rknn_server .

4. Utilisez le modèle RKNN Zoo pour télécharger le modèle YOLOv5 et le convertir en modèle RKNN.

5. Compléter une inférence à bord en utilisant la démo Python RKNN.

6. Compilez et exécutez la démo RKNN C sur le tableau et vérifiez la sortie.

### 1.2 Comprendre le flux de déploiement du SDK RKNN {#12-understand-the-rknn-sdk-deployment-flow}

La première exécution sur RV1103/RV1103B/RV1106/RV1106B implique principalement des outils de développement sur l'ordinateur et l'environnement d'exécution sur le tableau de développement.

| Composante | Lieu | Descriptif |
| --- | --- | --- |
| Boîte à outils RKNN2 | Ordinateur | Convertit les modèles originaux tels que les modèles ONNEX en modèles RKNN et prend en charge le débogage embarqué |
| Zoo modèle RKNN | Ordinateur | Fournit des exemples de conversion de modèles, des démos Python et des démos C/C++ |
| rknn_server | Conseil du développement | Poignées des requêtes d'inférence embarquées envoyées par l'ordinateur par USB |
| Mini-temps de fonctionnement de RKNPU2 (librknnmrt.so) | Conseil du développement | Charge les modèles RKNN et invoque le NPU pour effectuer une inférence |

Les différences entre RKNPU2 Mini Runtime et RKNPU2 Runtime sont les suivantes:

| Article | Mini-temps d'exécution RKNPU2 | RKNPU2 Durée d'exécution |
| --- | --- | --- |
| Bibliothèque d'exécution | librknnmrt.so | librknnrt.so |
| Positionnement | Un temps d'exécution simplifié pour les plateformes à ressources limitées telles que RV1103/RV1103B/RV1106/RV1106B | RKNPU2 standard Durée d'exécution |
| Applicabilité au présent guide | Applicable. Toutes les références d'exécution côté carte plus tard dans ce guide se réfèrent à librknnmrt.so. | Sans objet pour les exemples du présent guide. Ne pas remplacer librknnmrt.so par librknnrt.so. |

Note: Dans le reste de ce guide, RKNPU2 Mini Runtime se réfère spécifiquement au librknnmrt.so côté carte . Sauf dans cette section, qui distingue les deux variantes Runtime, ce guide n'utilise pas le terme générique "RKNPU2 Runtime" pour la bibliothèque d'exécution côté carte, pour éviter toute confusion avec librknnrt.so .

Le chemin de premier passage recommandé est :

1. Connectez la carte de développement et confirmez qu'elle est visible dans les appareils adb .

2. Installez RKNN-Toolkit2 et remplissez la vérification d'importation.

3. Vérifiez le pilote RKNPU2, Mini Runtime et rknn_server .

4. Téléchargez le modèle d'exemple YOLOv5 et convertissez-le au format RKNN.

5. Exécutez la démo Python RKNN d'abord pour vérifier la conversion du modèle et le chemin de débogage à bord.

6. Compilez, poussez et lancez la démo RKNN C pour terminer la vérification du déploiement côté carte.

### 1.3 Plateformes et exigences de version supportées {#13-supported-platforms-and-version-requirements}

Ce guide soutient les plateformes suivantes:

| Plateforme | Assistance |
| --- | --- |
| RV1103 | Pris en charge |
| RV1103B | Pris en charge |
| RV1106 | Pris en charge |
| RV1106B | Pris en charge |

Les exemples d'hôte de développement sont basés sur Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04. Python 3.8 est recommandé pour l'environnement RKNN-Toolkit2.

Note: Les modèles RKNN générés pour RV1103/RV1106 ne peuvent pas être partagés avec RV1103B/RV1106B. Sélectionnez le bon paramètre de plate-forme en fonction du tableau de développement réel lors de la conversion du modèle.

### 1.4 Sélectionnez le type d'exemple {#14-select-the-example-type}

Ce guide utilise l'exemple YOLOv5 dans le zoo modèle RKNN tout au long du flux de première sortie.

| Exemple | Objectif | Répertoire du Zoo modèle |
| --- | --- | --- |
| Démo Python YOLOV5 | Conversion du modèle et vérification de la valeur à l'intérieur du véhicule | exemples/yolov5/python |
| Démo YOLOV5 C | C/C++ et vérification du déploiement côté carte | exemples/yolov5/cpp |

La démo Python et la démo C utilisent le même modèle YOLOV5 ONNX et le même modèle RKNN converti, de sorte que le modèle n'a besoin d'être téléchargé et converti qu'une seule fois.

### 1.5 Obtenir le SDK et les dépôts connexes {#15-obtain-the-sdk-and-related-repositories}

Il est recommandé de créer un répertoire dédié aux dépôts RKNN. Par exemple, créez un dossier nommé Projets et placez RKNN-Toolkit2 et RKNN Model Zoo dans ce répertoire.

```text
# Create the Projects folder
mkdir Projects

# Switch to this directory
cd Projects

# Download the RKNN-Toolkit2 repository
git clone https://github.com/airockchip/rknn-toolkit2.git --depth 1

# Download the RKNN Model Zoo repository
git clone https://github.com/airockchip/rknn_model_zoo.git --depth 1
```

Note : --profondeur 1 signifie que seul le dernier commit est cloné. Si git clone échoue, vous pouvez également télécharger le paquet compressé directement à partir de GitHub et l'extraire dans ce répertoire.

La structure par défaut du répertoire utilisée dans les exemples suivants est :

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
