---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — Exigences et cycle de vie des objets
date: '2026-10-29'
author: ArmSoM
lang: fr
translation_key: rknn-v250-toolkit-api-requirements-lifecycle
slug: rknn-v250-toolkit-api-requirements-lifecycle
category: ai
tags:
- RKNN
- NPU
- Boîte à outils RKNN2
- V2.5.0
- boîte à outils
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — Exigences et cycle de vie des objets Obtenir des paramètres complets, des exemples et des contraintes de plate-forme
excerpt: RKNN-Toolkit2 Python API V2.5.0 — Exigences et cycle de vie des objets Obtenir des paramètres complets, des exemples et des contraintes de plate-forme
permalink: /fr/articles/rknn-v250-toolkit-api-requirements-lifecycle/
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

<!-- source EN p5 unit 0 -->

## 1 Besoin {#1-requirement}

<!-- source EN p5 unit 1 -->

### 1.1 Modèle de puce applicable {#11-applicable-chip-model}

<!-- source EN p5 unit 2 -->

RV1103

<!-- source EN p5 unit 3 -->

RV1103B

<!-- source EN p5 unit 4 -->

RV1106

<!-- source EN p5 unit 5 -->

RV1106B

<!-- source EN p5 unit 6 -->

RV1126B

<!-- source EN p5 unit 7 -->

RK2118

<!-- source EN p5 unit 8 -->

RK3562

<!-- source EN p5 unit 9 -->

Série RK3566

<!-- source EN p5 unit 10 -->

Série RK3568

<!-- source EN p5 unit 11 -->

Série RK3576

<!-- source EN p5 unit 12 -->

Série RK3588

<!-- source EN p5 unit 13 -->

Note: RK3566 / RK3568 / RK3576 / RK3588 sont collectivement appelés RK3566 series / RK3568 series / RK3576 series / RK3588 series dans le texte suivant.

<!-- source EN p5 unit 14 -->

### 1.2 Dépendances des exigences {#12-requirements-dependencies}

<!-- source EN p5 unit 15 -->

Il est recommandé de satisfaire aux exigences suivantes dans l'environnement du système d'exploitation:

<!-- source EN p5 unit 16 -->

| Version du système d'exploitation | Ubuntu18.04(x64) | Ubuntu20.04(x64) | Ubuntu22.04(x64) | Ubuntu24.04(x64) |
| --- | --- | --- | --- | --- |
| Version Python | 3.6 / 3.7 | 3.8 / 3.8 | 3.10 / 3.11 | 3.12 |

<!-- source EN p5 unit 17 -->

Pour ARM64:

<!-- source EN p5 unit 18 -->

| Version du système d'exploitation | Debian10(x64) | Debian11(x64) | Debian12(x64) |
| --- | --- | --- | --- |
| Version Python | 3.6 / 3.7 | 3.8 / 3.8 | 3.10 / 3.11 / 3.12 |

<!-- source EN p5 unit 19 -->

Remarque :

<!-- source EN p5 unit 20 -->

1. Pour plus de détails sur les dépendances de la bibliothèque python, voir doc/requirements*.txt

<!-- source EN p5 unit 21 -->

2. Ce document utilise principalement Ubuntu 20.04 / Python3.8 comme exemple.

<!-- source EN p5 unit 22 -->

### 1.3 Cadre d'apprentissage approfondi soutenu {#13-supported-deep-learning-framework}

<!-- source EN p5 unit 23 -->

Les cadres d'apprentissage approfondi soutenus par RKNN-Toolkit2 comprennent Caffe, TensorFlow, TensorFlow Lite, ONNX, DarkNet et PyTorch.

<!-- source EN p5 unit 24 -->

La relation correspondante entre RKNN-Toolkit2 et la version de chaque cadre d'apprentissage profond est la suivante:

<!-- source EN p6 unit 25 -->

| Boîte à outils RKNN2 | Café | TensorFlow | TF Lite | ONNX | DarkNet | PyTorch |
| --- | --- | --- | --- | --- | --- | --- |
| 1.4.0 1.4.2 1.5.0 1.5.2 | 1.0 | 1.12.0 ~2.8.0 | Schéma version=3 | 1.7.0 ~1.10.0 | Numéro de la commande: 810d7f7 | 1.6.0 ~1.10.1 |
| 1.6.0 | 1.0 | 1.12.0 ~2.14.0 | Schéma version=3 | 1.7.0 ~1.14.0 | Numéro de la commande: 810d7f7 | 1.6.0 ~1.13.1 |
| 2.0.0 2.1.0 2.2.0 | 1.0 | 1.12.0 ~2.14.0 | Schéma version=3 | 1.7.0 ~1.14.1 | Numéro de la commande: 810d7f7 | 1.10.1 ~2.1.0 |
| 2.3.0 ~2.5.0 | 1.0 | 1.12.0 ~2.14.0 | Schéma version=3 | 1.7.0 ~1.17.0 | Numéro de la commande: 810d7f7 | 1.10.1 ~2.4.0 |

<!-- source EN p6 unit 26 -->

Remarque :

<!-- source EN p6 unit 27 -->

1. En raison de la compatibilité des versions TensorFlow, les fichiers pb exportés par les versions avant TensorFlow 1.12.0 sont également pris en charge en théorie. Pour plus d'informations sur la compatibilité des différentes versions TensorFlow, veuillez consulter la documentation officielle: https://www.tensorflow.org/guide/versions

<!-- source EN p6 unit 28 -->

2. Comme les schémas de différentes versions de TFLite sont incompatibles les uns avec les autres, le modèle TFLite exporté à partir d'un schéma différent par rapport à la version schéma RKNN-Toolkit2 peut causer une défaillance de chargement.

<!-- source EN p6 unit 29 -->

3. Les protocoles Caffe utilisés par RKNN-Toolkit2 sont le protocole basé sur la modification officielle de Berkeley. Le protocole basé sur la modification officielle de Berkeley provient de : https://github.com/BVLC/caffe/tree/master/src/caffe/proto et l'ID de commit est 828dd10. RKNN-Toolkit2 ajoute des OP sur cette base.

<!-- source EN p6 unit 30 -->

4. Pour la relation entre les versions de version ONNEX et les versions opset et IR, veuillez vous référer au site officiel onnxruntime: https://github.com/microsoft/onnxruntime/blob/v1.10.0/docs/Versioning.md

<!-- source EN p6 unit 31 -->

5. Le lien officiel Github de DarkNet: https://github.com/pjreddie/darknet. RKNN-Toolkit2S les règles de conversion actuelles sont basées sur la dernière soumission de la branche maître (numéro de commande: 810d7f7).

<!-- source EN p6 unit 32 -->

6. Lors du chargement du modèle PyTorch (modèle de script), il est recommandé d'utiliser la même version de PyTorch pour exporter le modèle et convertir le modèle en modèle RKNN. L'incohérence peut entraîner une défaillance lors du transfert vers le modèle RKNN.

<!-- source EN p6 unit 33 -->

7. ARM64 prend uniquement en charge les PyTorch et ONNX. D'autres cadres ne sont pas soutenus pour le moment.

<!-- source EN p7 unit 34 -->

## 2 RKNN : cycle de vie des objets et des ressources {#2-rknn-object-and-resource-lifecycle}

<!-- source EN p7 unit 35 -->

Le groupe de fonctions initialisation/release se compose d'interfaces API pour initialiser et libérer l'objet RKNN au besoin. Le RKNN() doit être appelé avant d'utiliser toutes les interfaces API de RKNN- Toolkit2, et appeler la méthode release() pour libérer l'objet lorsque la tâche est terminée.

<!-- source EN p7 unit 36 -->

Lorsque l'objet RKNN est en cours d'initation, les utilisateurs peuvent définir des paramètres verbeux et verbose_file, utilisés pour imprimer des informations de journal détaillées de chargement, de construction, etc. Le type de données du paramètre verbeux est bool. Si la valeur de ce paramètre est définie à True, le RKNN-Toolkit2 va imprimer des informations de journal détaillées. Le type de données de verbose_file est une chaîne. Si la valeur de ce paramètre est définie sur un chemin de fichier, les informations de journal détaillées seront écrites dans ce fichier (le verbeux doit également être défini à True).

<!-- source EN p7 unit 37 -->

Le code de l'échantillon est le suivant:

<!-- source EN p7 unit 38 -->

```python
# Print the detailed log information.
rknn = RKNN(verbose=True)

...

rknn.release()
```

{% endraw %}

## Source et notes d ' ordre rédactionnel {#source-and-editorial-notes}

Les chapitres techniques sont divisés par usage. Code, identifiants et paramètres sont conservés. Le chinois suit la source chinoise; l'anglais, le russe et l'allemand suivent la source anglaise. Aucun chiffre inventé n'est ajouté aux chapitres sans chiffres.

Notes rédactionnelles : Les journaux d'exemples montrent encore SDK 1.5.2 et restent des exemples historiques, et non des mesures V2.5.0. La cellule Ubuntu20.04 Python diffère (chinois 3.8/3.9; anglais 3.8/3.8, également différent pour Debian11) ; la section ARM64 étiquette toujours Debian x64. Les valeurs de source sont conservées; vérifier le paquet d'installation réel. V2.5.0 ajoute le chapitre C++ codegen et raffine les stratégies de quantification et de mémoire ; les paramètres plus anciens n'ont pas remplacé la nouvelle source.

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) · [Document ArmSoM](https://docs.armsom.org/)
