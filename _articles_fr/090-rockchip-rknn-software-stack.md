---
title: 'Rockchip RKNN: Toolkit2, Runtime, Platforms et v2.3.2 Référence'
description: 'Référence technique complète README PDF: architecture RKNN, liste de plateformes, téléchargements, notes de compatibilité Python, lien LLM et v2.3.2 modifications, avec la figure originale.'
translation_key: 090-rockchip-rknn-software-stack
slug: 090-rockchip-rknn-software-stack
lang: fr
date: '2026-10-21'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- Rockchip
- RKNN
- RK3588
- RK3576
- NPU
- Boîte à outils2
keywords: ArmSoM Rockchip RKNN Toolkit2 Durée d'exécution RK3588 RK3576 NPU
excerpt: 'Référence technique complète README PDF: architecture RKNN, liste de plateformes, téléchargements, notes de compatibilité Python, lien LLM et v2.3.2 modifications, avec la figure originale.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RKNN: Toolkit2, Runtime, Platforms et v2.3.2 Référence

## applicabilité et source de ArmSoM {#armsom-applicability-and-source}

Il s'agit d'une référence de plateforme Rockchip, pas d'un rapport de test ArmSoM. La source liste les plateformes incluant RK3588 et RK3576 mais ne spécifie aucune carte, SDK/BSP ou version du noyau. Vérifier le pilote NPU correspondant, Runtime, Toolkit, système d'exploitation et support du modèle avant de l'adapter à une carte ArmSoM particulière; un nom SoC correspondant à lui seul ne prouve pas la compatibilité. README.pdf dans les répertoires chinois et anglais est byte-Iemmense et son corps est anglais. Chinois, russe et allemand traduisent pleinement ce même contenu. chinois utilise la figure du répertoire chinois PDF (dont les étiquettes sont en anglais); anglais, russe et allemand utilisent l'original du répertoire anglais correspondant. Il n'y a pas de numéro de version de document; v2.3.2 identifie l'instant du logiciel, pas une revendication sur la dernière version.

[Notes de rédaction](/docs/rockchip-rknn-software-stack/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/)

## 1. Désignation des marchandises {#1-description}

La pile logicielle RKNN aide les utilisateurs à déployer rapidement des modèles AI sur des puces Rockchip. Son cadre général suit.

![Diagramme original de la prise de logiciel RKNN, PDF page 1](/docs/rockchip-rknn-software-stack/assets/en-p001-framework.png)

Pour utiliser RKNPU, lancez d'abord RKNN-Toolkit2 sur un ordinateur pour convertir le modèle formé en format RKNN, puis effectuez une inférence sur la carte de développement en utilisant l'API C ou l'API Python de RKNN.

- **RKNN-Toolkit2** est un kit de développement logiciel pour la conversion, l'inférence et l'évaluation des performances sur PC et plateformes NPU Rockchip.
- **RKNN-Toolkit-Lite2** fournit des interfaces de programmation Python pour les plateformes NPU Rockchip, aidant à déployer des modèles RKNN et accélérer la mise en œuvre d'applications AI.
- **RKNN Runtime** fournit des interfaces de programmation C/C++ pour les plateformes NPU Rockchip, aidant à déployer des modèles RKNN et accélérant la mise en œuvre d'applications AI.
- **Le pilote du noyau RKNPU** interagit avec le matériel NPU. Il est open source et peut être trouvé dans le code du noyau Rockchip.

## 2. Plates-formes supportées dans la source {#2-supported-platforms-in-the-source}

- Série RK3588
- Série RK3576
- Série RK3566/RK3568
- Série RK3562
- RV1103/RV1106
- RV1103B/RV1106B
- RV1126B
- RK2118

Pour RK1808/RV1109/RV1126/RK3399Pro, la source renvoie plutôt les lecteurs aux projets suivants. Ne les mélangez pas avec la liste de plateformes Toolkit2 ci-dessus :

- [Boîte à outilsrknn](https://github.com/airockchip/rknn-toolkit)
- [rknpu](https://github.com/airockchip/rknpu)
- [RK3399Pro_npu](https://github.com/airockchip/RK3399Pro_npu)

## 3. Télécharger {#3-download}

Tous les paquets, images Docker, exemples, documentation et outils de plate-forme peuvent également être obtenus à partir de [RKNPU2_SDK](https://console.zbox.filez.com/l/I00fc3); les listes sources récupèrent le code `rknn`. D'autres exemples sont disponibles dans [rknn_model_zoo](https://github.com/airockchip/rknn_model_zoo). Ce sont des références de téléchargement de documents sources; aucun logiciel n'a été téléchargé ou exécuté pendant cette œuvre.

## 4. Notes et versions Python {#4-notes-and-python-versions}

RKNN-Toolkit2 n'est pas compatible avec [RKNN-Toolkit](https://github.com/airockchip/rknn-toolkit). La source énumère les versions suivantes de Python :

- Python 3,6
- Python 3.7
- Python 3.8
- Python 3.9
- Python 3.10
- Python 3.11
- Python 3.12

La source dit -La dernière version: v2.3.2. Ceci enregistre l'instantané PDF, pas la dernière version actuellement, et n'affirme pas que chaque paquet supporte chaque version Python listée ci-dessus.

## 5. LLM DE RKNN {#5-rknn-llm}

Pour le déploiement de LLM (Grande Langage Model), la source introduit un SDK nommé RKNN-LLM; voir [rknn-llm](https://github.com/airockchip/rknn-llm). Le lien et le nom originaux sont conservés plutôt que remplacés silencieusement par un autre nom de produit.

## 6. Changements techniques dans v2.3.2 {#6-technical-changes-in-v232}

- Prise en charge de la plateforme RV1126B.
- Amélioration du soutien aux opérations d'einsum et de Norm.
- Ajout de la fonctionnalité automatique de précision mixte.
- Capacités d'optimisation graphique améliorées.

Pour les versions plus anciennes, la source se réfère à `CHANGELOG`. Son hyperlien PDF cible un fichier local interne, et non une page publique. Le nom de fichier est conservé sans publier un chemin interne cliquable; consultez le CHANGELOG fourni avec le SDK en utilisation.

{% endraw %}
