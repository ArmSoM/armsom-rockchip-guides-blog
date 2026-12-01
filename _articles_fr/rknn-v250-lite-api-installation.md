---
title: 'RKNN Toolkit Lite2 V2.5.0, partie 1: installation, ResNet18 et conventions de retour'
description: 'RKNN Toolkit Lite2 V2.5.0, partie 1: installation, ResNet18 et conventions de retour · RKNN2 V2.5.0'
excerpt: 'RKNN Toolkit Lite2 V2.5.0, partie 1: installation, ResNet18 et conventions de retour'
translation_key: rknn-v250-lite-api-installation
slug: rknn-v250-lite-api-installation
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

Référence de la plate-forme pour la boîte à outils RKNN Lite2 V2.5.0, Debian 10/11/12 aarch64 et les SoC listés dans la source. Pour une carte ArmSoM, vérifiez la compatibilité SoC, architecture, roue Python, pilote NPU BSP et Runtime. Aucun essai matériel n'a été effectué. La section de chiffrement source énumère plus de plateformes que la table d'installation Lite2 ; les deux sont conservés sans étendre le support de l'appareil Lite2 par inférence.

Adapté des sources locales de la version V2.5.0 chinoise et anglaise, en conservant les numéros de section. Le chinois utilise des chiffres chinois; l'anglais, le russe et l'allemand utilisent des chiffres anglais-source. Les enveloppes PDF, les tableaux et l'indentation de code sont restaurés. Les sorties d'exemple ne sont pas des tests ArmSoM.

[Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

**RKNN Toolkit Lite2 V2.5.0, partie 1: installation, ResNet18 et conventions de retour**

[RKNN Toolkit Lite2 V2.5.0, partie 2: cycle de vie, mise en page d'entrée et réutilisation de sortie](/fr/articles/rknn-v250-lite-api-programming-model/)

[RKNN Toolkit Lite2 V2.5.0, partie 3: chargement, cryptage et initialisation du modèle](/fr/articles/rknn-v250-lite-api-loading-runtime/)

[RKNN Toolkit Lite2 V2.5.0, partie 4: API de recherche d'inférence, de périphérique et de version](/fr/articles/rknn-v250-lite-api-inference-queries/)

[RKNN Toolkit Lite2 V2.5.0, partie 5: vérification des erreurs, Masque de base et logage](/fr/articles/rknn-v250-lite-api-errors/)

{% raw %}

## 1. Aperçu de la référence de l'API {#1-api-reference-overview}

Ce manuel décrit les API Python de RKNN Toolkit Lite2. Il se concentre sur l'objet RKNNLite et couvre les exigences d'environnement, le chargement des modèles, l'initialisation de l'exécution, l'inférence des modèles, la requête de version SDK et la requête de plate-forme supportée.

RKNN Toolkit Lite2 est utilisé pour déployer des modèles RKNN sur les plateformes NPU Rockchip. La conversion de modèle est effectuée par RKNN Toolkit2 et est hors du champ d'application de ce manuel.

### 1.1 Version et plateformes applicables {#11-applicable-version-and-platforms}

Ce document correspond à la boîte à outils RKNN Lite2 V2.5.0.

La gamme actuellement prise en charge est:

| Article | Portée supportée |
| --- | --- |
| Version RKNN Toolkit Lite2 | V2.5.0 |
| Plates-formes matérielles | RK3562, série RK3566, série RK3568, série RK3576, série RK3588 |
| Système d'exploitation | Debian 10 / 11 / 12 (aarch64) |
| Python | 3.8 / 3.9 / 3.10 / 3.11 / 3.12 |
| Dépendances des pythons | numpy, ruamel.yaml, psutil |

### 1.2 Installation et aménagement de l'environnement {#12-installation-and-environment-setup}

RKNN Toolkit Lite2 peut être installé avec pip3 install .

Si python3 ou pip3 n'est pas installé, installez d'abord les paquets de base requis :

```text
sudo apt-get update
sudo apt-get install -y python3 python3-dev python3-pip gcc
```

Certains modules dépendants doivent compiler le code source pendant l'installation, de sorte que python3-dev et gcc sont installés ensemble pour éviter les défaillances de construction.

Les exemples utilisent aussi opencv-python et numpy :

```text
sudo apt-get install -y python3-opencv
sudo apt-get install -y python3-numpy
```

Remarques :

1. RKNN Toolkit Lite2 lui-même ne dépend pas de opencv-python , mais les exemples l'utilisent pour traiter des images.

2. L'installation de numpy directement avec pip3 peut échouer sur le firmware Debian 10. La méthode d'installation du système-emballage ci-dessus est recommandée.

Les paquets d'installation pour chaque plateforme RKNN Toolkit Lite2 sont situés dans le répertoire des paquets SDK. Entrez ce répertoire et installez la roue correspondant à la version Python :

```text
# Python 3.8
pip3 install rknn_toolkit_lite2-2.x.0-cp38-cp38-linux_aarch64.whl

# Python 3.9
pip3 install rknn_toolkit_lite2-2.x.0-cp39-cp39-linux_aarch64.whl

# Python 3.10
pip3 install rknn_toolkit_lite2-2.x.0-cp310-cp310-linux_aarch64.whl

# Python 3.11
pip3 install rknn_toolkit_lite2-2.x.0-cp311-cp311-linux_aarch64.whl

# Python 3.12
pip3 install rknn_toolkit_lite2-2.x.0-cp312-cp312-linux_aarch64.whl
```

### 1.3 Débit d'utilisation de base {#13-basic-usage-flow}

Avant d'utiliser RKNN Toolkit Lite2, utilisez RKNN Toolkit2 pour convertir les modèles exportés à partir de cadres d'apprentissage profond en modèles RKNN.

Le flux d'utilisation de base est:

```text
Create RKNNLite object
    ↓
load_rknn()
    ↓
init_runtime()
    ↓
Prepare and preprocess input data
    ↓
inference()
    ↓
Post-process inference results
    ↓
release()
```

où:

RKNNLite() crée l'objet RKNN Toolkit Lite2 Python;

load_rknn() charge un modèle RKNN;

init_runtime() initialise l'environnement Runtime;

inférence() effectue l'inférence du modèle;

release() libère les ressources d'objets RKNNLite après utilisation.

Avant d'appeler inference(), préparez et préprocédez les données d'entrée, puis configurez data_format et d'autres paramètres en fonction des informations d'entrée réelles. Après inférence, les sorties nécessitent normalement un post-traitement pour compléter la fonctionnalité d'application de la couche supérieure.

### 1.4 Programme d'exemples {#14-example-program}

Le SDK fournit un exemple resnet18 dans le répertoire des exemples. L'exemple charge un modèle ResNet18, exécute une inférence et produit les résultats de classement Top-5 pour l'image d'essai.

Exécutez-le comme suit:

1. Préparer un tableau de développement avec RKNN Toolkit Lite2 installé.

2. Copier l'exemple dans le tableau de développement.

3. Saisissez le répertoire examples/resnet18 et lancez :

```text
python3 test.py
```

Sortie de référence:

```text
-----TOP 5-----
[812]: 0.999442994594574
[404]: 0.0004096269840374589
[657]: 3.284541890025139e-05
[833]: 2.6112385967280716e-05
[895]: 1.8509887013351545e-05
```

### 1.5 Conventions de retour d'API {#15-api-return-conventions}

Selon l'implémentation actuelle de RKNNLite Python, les principales API utilisent les conventions de retour suivantes:

| API | Retour normal | Défaut / retour spécial |
| --- | --- | --- |
| load_rknn() | 0 | -1 |
| list_devices() | (adb_devices, ntb_devices), où les deux éléments sont des objets de liste | Aucune déclaration de défaillance séparée n'est définie |
| init_runtime() | 0 | Retourne -1 si la validation des paramètres, le chargement des modèles, la création d'un temps d'exécution ou l'initialisation échoue |
| inférence() | liste ; chaque élément est un ndarray de sortie. Si get_frame_id=True, l'ID du cadre est annexé à la fin de la liste retournée | Renvoie None si l'exécution n'est pas initialisée, ou si la configuration des entrées, l'exécution du modèle ou la récupération des sorties échoue |
| get_sdk_version() | Chaîne d'information de version SDK | Renvoie None si l'exécution n'est pas initialisée ou si la requête échoue |
| list_support_target_platform() | dict retourné par la fonction de requête de la plate-forme | Renvoie None si le chemin de modèle RKNN spécifié n'existe pas |
| libération() | Aucun | Aucun |

Pour les API qui retournent des codes d'état, vérifiez explicitement la valeur de retour. Par exemple:

```text
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_AUTO)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
```

Pour inference() , get_sdk_version() et list_support_target_platform() , vérifiez également si la valeur de retour n'est pas nulle pour éviter le traitement de résultats invalides lorsque les conditions préalables ne sont pas remplies ou qu'une opération interne échoue.

{% endraw %}
