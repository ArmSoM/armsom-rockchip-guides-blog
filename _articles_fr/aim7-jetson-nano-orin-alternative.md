---
title: 'AIM7 comme alternative à Jetson Nano/Orin : évaluation matérielle et migration RKNN'
description: Examinez les spécifications d’AIM7, les conditions d’intégration et la migration vers RKNN, avec des exemples d’applications illustrés.
excerpt: Examinez les spécifications d’AIM7, les conditions d’intégration et la migration vers RKNN, avec des exemples d’applications illustrés.
translation_key: aim7-jetson-nano-orin-alternative
slug: aim7-jetson-nano-orin-alternative
lang: fr
date: '2026-11-02'
author: ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- AIM7
- Sige7
- LM7
- Rockchip
- ArmSoM
image: /assets/rk3588/aim7.png
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Pour un projet utilisant Jetson Nano ou un module Jetson Orin particulier, ArmSoM AIM7 offre une plateforme RK3588 à évaluer. CPU, GPU et NPU remplissent différents rôles. La pertinence dépend du modèle, des périphériques, des dépendances logicielles et des exigences du système complet.

![Module ArmSoM AIM7](/assets/rk3588/aim7.png)

## Nano et Orin ne sont pas une cible de compatibilité {#nano-and-orin-are-not-one-compatibility-target}

La documentation AIM7 décrit une conception SO-DIMM de 260 broches et un chemin de compatibilité Jetson Nano, tout en exigeant des contrôles de broches, de puissance et de périphériques spécifiques au carte porteuse. **Un connecteur correspondant ne prouve pas la compatibilité universelle de la carte porteuse.**

Orin comprend Orin Nano, Orin NX, AGX Orin et d'autres variantes. Cet article ne prétend pas que AIM7 est un remplacement universel de plug-in pour eux. Identifier le module exact d'abord et examiner son carte porteuse. Pour une combinaison non vérifiée, commencez l'évaluation du logiciel sur un support AIM7 validé.

## Projets à évaluer {#projects-worth-evaluating}

Prioritaires systèmes dont la logique opérationnelle fonctionne principalement sur un processeur Linux, dont les modèles peuvent être exportés et convertis, dont les choix de caméra/affichage restent flexibles, et dont les objectifs de performance peuvent être testés avec des échantillons réels. La classification, la détection, les terminaux d'information et l'analyse vidéo-événement sont des points de départ potentiels.

Un projet construit autour d'opérateurs CUDA personnalisés, de plugins TensorRT ou de pipelines spécifiques à NVIDIA nécessite beaucoup plus de portage. Ne comparez pas les prix des modules sans frais de développement, de test et de maintenance, ni la parité de promesse avec chaque modèle Orin.

## Quels changements de TensorRT à RKNN? {#what-changes-from-tensorrt-to-rknn}

| Composante existante | Voie d'évaluation AIM7 |
|---|---|
| Logique d'application Python/C++ | Reconstruire et tester les dépendances sur le système Linux cible |
| Modèle d'origine | Exporter une représentation supportée, puis convertir avec RKNN-Toolkit2 |
| Moteur TensorRT / opérateurs CUDA | Pas directement utilisable comme modèle RKNN; adapter le moteur et les opérateurs |
| Caméra, affichage et vidéo | Examiner les pilotes Rockchip et les interfaces d'accélération pertinentes |
| Conteneurs | Reconstruction pour l'architecture, les bibliothèques et l'accès aux appareils correspondants |

Le flux documenté de Rockchip convertit les modèles sur un ordinateur de développement et les exécute par le biais des interfaces C/C++ ou Python sur la carte. La conversion réussie n'est que le début : vérifier les opérateurs non soutenus, la précision de la quantification, le prétraitement et le posttraitement.

## Décider avec le même jeu d'essai {#decide-with-the-same-test-set}

1. Correction du modèle Jetson original, des versions logicielles et des entrées réelles.
2. Précision des enregistrements, latence, débit, mémoire et puissance du système entier P50/P95.
3. Utiliser les mêmes entrées et les mêmes règles d'acceptation sur AIM7 ; comparer les sorties avant la vitesse.
4. Ajouter la caméra, le réseau, l'enregistrement et l'affichage; mesurer le pipeline complet.
5. Valider charge soutenue, récupération, mises à jour et retour.

Aucun rapport de performance de remplacement n'est inventé ici. La division des valeurs de TOPS mesurées avec différentes précision, sparosité ou modes de puissance ne règle pas l'adéquation. La valeur de AIM7 doit être établie par les résultats acceptables de l'application.

## Prochaine étape {#next-step}

Recueillir la structure du modèle, les dimensions d'entrée, la liste périphérique, le SKU actuel Jetson et les exigences de performance avant de choisir AIM7 et un support correspondant. Sige7 peut prototyper le logiciel RK3588 pendant que les exigences évoluent; LM7 peut être considéré lorsque le produit final a besoin d'un module soudé.

## Série et liens de produits {#series-and-product-links}

- [RK3588 expliqué: huit cœurs CPU, NPU 6 TOPS et expansion à grande vitesse](/fr/articles/rk3588-chip-guide/)
- [Sige7 et LM7: six chemins d'application RK3588 du prototype au produit](/fr/articles/sige7-lm7-rk3588-applications/)
- [RK3588 Fiche technique V1.4: téléchargement, diagramme de blocs, paquet et guide électrique](/fr/articles/rk3588-datasheet-v14/)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7) · [Sige7](https://docs.armsom.org/armsom-sige7) · [LM7](https://docs.armsom.org/armsom-lm7)

## Références {#references}

- [Rockchip RK3588](https://www.rock-chips.com/a/en/products/RK35_Series/2022/0926/1660.html)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://docs.armsom.org/armsom-lm7)
- [modules Jetson NVIDIA](https://developer.nvidia.com/embedded/jetson-modules)
- [Coffret d'outils RKNN2](https://github.com/airockchip/rknn-toolkit2)
