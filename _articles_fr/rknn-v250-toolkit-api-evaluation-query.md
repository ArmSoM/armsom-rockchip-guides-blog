---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — Demandes d'exactitude, de performance, de mémoire et de périphérique
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-toolkit-api-evaluation-query
slug: rknn-v250-toolkit-api-evaluation-query
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- boîte à outils
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — Demandes de précision, de performance, de mémoire et d'appareil Exclusivité complète des paramètres, exemples et contraintes de la plate-forme
excerpt: RKNN-Toolkit2 Python API V2.5.0 — Demandes de précision, de performance, de mémoire et d'appareil Exclusivité complète des paramètres, exemples et contraintes de la plate-forme
permalink: /fr/articles/rknn-v250-toolkit-api-evaluation-query/
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Portée et source de la plate-forme {#platform-scope-and-source}

Cet article suit le PDF du fournisseur RKNN V2.5.0. Seuls les puces et les interfaces listées dans la source sont en champ d'application. Pour une carte ArmSoM, vérifiez d'abord les versions SoC, NPU, Toolkit/Runtime, SDK/BSP et noyau. Aucune validation matérielle ArmSoM n'a été effectuée; les exemples de sources et les mesures ne sont pas des résultats de test ArmSoM.

## Navigation des séries {#series-navigation}

- [Exigences et cycle de vie de l'objet](/fr/articles/rknn-v250-toolkit-api-requirements-lifecycle/)
- [Paramètres de configuration et de quantification du modèle](/fr/articles/rknn-v250-toolkit-api-configuration/)
- [Plaçage de la Caffe, du TensorFlow, de l'ONNX et du PyTorch](/fr/articles/rknn-v250-toolkit-api-model-loading/)
- [Construction, quantification hybride et exportation](/fr/articles/rknn-v250-toolkit-api-build-quantize-export/)
- [Désorption, enregistrement et inférence de l'opérateur](/fr/articles/rknn-v250-toolkit-api-runtime-inference/)
- [Requêtes d'exactitude, de performance, de mémoire et de périphérique](/fr/articles/rknn-v250-toolkit-api-evaluation-query/)
- [Génération, construction et exécution d'exemples de déploiement C++](/fr/articles/rknn-v250-toolkit-api-cpp-codegen/)

{% raw %}

<!-- source EN p23 unit 121 -->

## 8 API d'évaluation de la précision, du rendement et de la mémoire {#8-accuracy-performance-and-memory-evaluation-apis}

<!-- source EN p23 unit 123 -->

### 8.1 Analyse de l'exactitude de la quantification {#81-quantization-accuracy-analysis}

<!-- source EN p23 unit 124 -->

La fonction de cette interface est inférence avec le modèle quantifié et génère des sorties de chaque couche pour l'analyse quantitative de précision.

<!-- source EN p23 unit 125 -->

| API | accuracy_analysis |
| --- | --- |
| Descriptif | Inférence avec le modèle quantisé et générer un instantané, c'est-à-dire des données de tenseur dump de chaque couche. Il va jeter un instantané des deux types de données comprennent fp32 & quant pour calculer l'erreur quantitative. Remarque : 1. Cette interface ne peut être appelée qu'après la construction ou hybrid_quantization_step2. 2. Si la cible n'est pas la cible et que le modèle original est un modèle quantifié (modèle QAT), l'appel échouera. 3. La méthode de quantification utilisée par cette interface est compatible avec le réglage en configuration. |
| Paramètre | entrées : la liste de chemin de l'image (jpg/png/bmp/npy). |
| Paramètre | output_dir: répertoire de sortie, toutes les données d'instantané seront stockées ici. La valeur par défaut est './snapshot'. Si la cible n'est pas définie, le contenu suivant sera affiché sous «output_dir» : - Simulateur de répertoire : Enregistrer les résultats de chaque calque sur simulateur lorsque le modèle quantitatif entier est entièrement exécuté (La sortie a été convertie en flat32). - Or du répertoire : Enregistrer les résultats de chaque calque sur simulateur lorsque le modèle à point flottant complet est complètement exécuté. - error_analysis.txt : Enregistrer la distance de cosine (entire_error et single_error) entre chaque calque sur simulateur et le modèle à point flottant sur simulateur pendant le calcul complet du modèle quantifié. La différence de entire_error/single_error est l'entrée de chaque couche est issue du modèle de quantification ou du modèle à point flottant. Consultez le fichier error_analysis.txt pour plus de détails. Si la cible est définie, plus de contenu sortira sous ‘output_dir=2: - Durée d'exécution du répertoire: Enregistrer les résultats de chaque calque lorsque le modèle quantitatif entier est entièrement exécuté en NPU (La sortie a été convertie en float32). - error_analysis.txt: Enregistrez la distance cosine (entire_error) entre chaque calque résultat sur simulateur et chaque calque sur NPU lors du calcul complet du modèle quantisé. Consultez le fichier error_analysis.txt pour plus de détails. |
| Paramètre | cible: la plate-forme matérielle cible prend maintenant en charge 'rv1103', 'rv1103b', 'rv1106', 'rv1106b', 'rv1126b', 'rk3562', 'rk3566', 'rk3568', 'rk3576' et 'rk3588'. La valeur par défaut est "Aucun". Si la cible est définie, la sortie de chaque couche de NPU sera obtenue, et l'analysera avec précision. |
| Paramètre | device_id: Numéro d'identité du périphérique, si plusieurs périphériques sont connectés à un PC, ce paramètre doit être spécifié qui peut être obtenu en appelant l'interface "list_devices". La valeur par défaut est "Aucun". |
| Valeur de retour | 0: succès. |
| Valeur de retour | - 1 : échec. |

<!-- source EN p23 unit 126 -->

Le code de l'échantillon est le suivant:

<!-- source EN p24 unit 127 -->

```python
# Accuracy analysis
ret = rknn.accuracy_analysis(inputs=['./dog_224x224.jpg'])
```

<!-- source EN p24 unit 128 -->

### 8.2 Évaluer le rendement du modèle {#82-evaluate-model-performance}

<!-- source EN p24 unit 129 -->

| API | eval_perf |
| --- | --- |
| Descriptif | Évaluer le rendement du modèle. Le modèle doit fonctionner sur RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588 qui se connecte au PC.Si vous définissez perf_debug à False lors de l'initialisation de l'environnement d'exécution via l'interface de -init_runtime , les informations de performance sont obtenues à partir du matériel, qui ne contient que la durée totale de fonctionnement du modèle. Si le perf_debug est défini à True, le temps de fonctionnement de chaque calque sera également capturé en détail. |
| Paramètre | is_print : Indique s'il faut imprimer les informations de performance. La valeur par défaut est Vrai. |
| Paramètre | fix_freq : S'il faut fixer la fréquence matérielle. La valeur par défaut est Vrai. |
| Valeur de retour | perf_result: Information sur les performances (chaînes). |

<!-- source EN p24 unit 130 -->

Le code de l'échantillon est le suivant:

<!-- source EN p24 unit 131 -->

```python
# Evaluate model performance
perf_detail = rknn.eval_perf()
```

<!-- source EN p24 unit 132 -->

### 8.3 Évaluation de l'utilisation de la mémoire {#83-evaluating-memory-usage}

<!-- source EN p24 unit 133 -->

| API | eval_memory |
| --- | --- |
| Descriptif | Renseignez l'utilisation de la mémoire lorsque le modèle est en cours d'exécution sur la plate-forme matérielle. Le modèle doit fonctionner sur RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588 qui est connecté au PC. |
| Paramètre | is_print : Indique s'il faut imprimer les résultats de l'évaluation de la mémoire au format canonique. La valeur par défaut est Vrai. |
| Valeur de retour | memory_detail: Informations détaillées sur l'utilisation de la mémoire. Le format des données est un dictionnaire. Les données montrent comme suit: { 'weight_memory': 3698688, 'internal_memory': 1756160, 'other_memory': 484352, 'total_memory': 5939200, } - Le 'weight_memory' représente l'empreinte mémoire des poids du modèle. - Le 'internal_memory' représente l'utilisation de la mémoire du tenseur interne dans le modèle. - Le 'other_memory' représente l'utilisation de la mémoire d'autres tenseurs dans le modèle. - Le 'total_memory' représente l'empreinte mémoire du modèle, c'est-à-dire la somme du poids, du tenseur interne et d'autres mémoires. |

<!-- source EN p24 unit 134 -->

Le code de l'échantillon est le suivant:

<!-- source EN p25 unit 135 -->

```python
# eval memory usage
memory_detail = rknn.eval_memory()
```

<!-- source EN p25 unit 136 -->

Pour les exemples/caffe/mobilenet_v2 dans le répertoire exemples, l'utilisation de la mémoire lorsque le modèle fonctionne sur RK3588 est imprimée comme suit:

<!-- source EN p25 unit 137 -->

```text
======================================================
           Memory Profile Info Dump
======================================================
NPU model memory detail(bytes):
    Weight Memory: 3.53 MiB
    Internal Tensor Memory: 1.67 MiB
    Other Memory: 473.00 KiB
    Total Memory: 5.66 MiB

INFO: When evaluating memory usage, we need consider
the size of model, current model size is: 4.09 MiB
======================================================
```

<!-- source EN p25 unit 138 -->

### 8.4 Liste des dispositifs {#84-list-devices}

<!-- source EN p25 unit 139 -->

| API | list_devices |
| --- | --- |
| Descriptif | Liste des RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588. Note: Il existe actuellement deux modes de connexion de périphérique: ADB et NTB. Assurez-vous que leurs modes sont les mêmes lors de la connexion de plusieurs appareils. |
| Paramètre | Aucune. |
| Valeur de retour | Retourner la liste adb_devices et la liste ntb_devices. S'il n'y a pas de périphériques connectés à PC, il retournera deux listes vides. |

<!-- source EN p25 unit 140 -->

Le code de l'échantillon est le suivant:

<!-- source EN p25 unit 141 -->

```python
rknn.list_devices()
```

<!-- source EN p25 unit 142 -->

La liste des appareils ressemble à ce qui suit :

<!-- source EN p25 unit 143 -->

```text
*************************
all device(s) with adb mode:
VD46C3KM6N
*************************
```

<!-- source EN p26 unit 144 -->

## API de requête de version SDK 9 {#9-sdk-version-query-api}

<!-- source EN p26 unit 145 -->

| API | get_sdk_version |
| --- | --- |
| Descriptif | Obtenez la version API et la version pilote de SDK référencé. Remarque : Avant d'utiliser cette interface, nous devons charger le modèle et initialiser l'exécution en premier. Et cette API ne peut être utilisée que sur RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588. |
| Paramètre | Aucune. |
| Valeur de retour | sdk_version: API et version du pilote. Le type de données est chaîne. |

<!-- source EN p26 unit 146 -->

Le code de l'échantillon est le suivant:

<!-- source EN p26 unit 147 -->

```python
# Get SDK version
sdk_version = rknn.get_sdk_version()
print(sdk_version)
```

<!-- source EN p26 unit 148 -->

La version SDK ressemble à ce qui suit :

<!-- source EN p26 unit 149 -->

```text
==============================================
RKNN VERSION:
    API: 1.5.2 (8babfea build@2023-08-25T02:31:12)
    DRV: rknn_server: 1.5.2 (8babfea build@2023-08-25T10:30:12)
    DRV: rknnrt: 1.5.3b13 (42cbca6f5@2023-10-27T10:13:21)
==============================================
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Notes rédactionnelles : Les journaux d'exemples montrent encore SDK 1.5.2 et restent des exemples historiques, et non des mesures V2.5.0. La cellule Ubuntu20.04 Python diffère (chinois 3.8/3.9; anglais 3.8/3.8, également différent pour Debian11) ; la section ARM64 étiquette toujours Debian x64. Les valeurs de source sont conservées; vérifier le paquet d'installation réel. V2.5.0 ajoute le chapitre C++ codegen et raffine les stratégies de quantification et de mémoire ; les paramètres plus anciens n'ont pas remplacé la nouvelle source.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
