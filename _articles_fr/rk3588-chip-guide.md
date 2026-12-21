---
title: 'Comprendre le RK3588 : CPU à huit cœurs, NPU de 6 TOPS et interfaces rapides'
description: Découvrez les spécifications du RK3588, les points à vérifier pour l’intégration et des idées d’applications illustrées.
excerpt: Découvrez les spécifications du RK3588, les points à vérifier pour l’intégration et des idées d’applications illustrées.
translation_key: rk3588-chip-guide
slug: rk3588-chip-guide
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
image: /assets/rk3588/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK3588 combine l'informatique, l'imagerie, la vidéo et les périphériques rapides dans une même plateforme. ArmSoM offre trois points de départ : Sige7 pour le prototypage d'application directe, AIM7 pour un design modulé amovible et LM7 pour l'intégration LGA. Commencez par la façon dont les données entrent, sont traitées et quitte le système, puis choisissez le matériel.

![Diagramme de bloc original RK3588, V1.4 page 16](/assets/rk3588/block-diagram.webp)

## Architecture et responsabilités de calcul {#compute-architecture-and-responsibilities}

| Bloc | Description de la fiche technique V1.4 | Rôle de l'ingénierie |
|---|---|---|
| CPU | 4× Cortex-A76 + 4× Cortex-A55, partagé 3MB L3 | Logique d'application, services et pré-/post-traitement |
| GPU | Mali-G610 MP4, OpenGL ES 3.2, OpenCL 2.2, Vulkan 1.2 | Calcul graphique et avec support du pilote |
| NPU | Trois carottes, indépendantes ou coopérantes par paires/tous les trois; jusqu'à 6 TOPS | Réseaux neuronaux convertis et soutenus |
| Mémoire | Quatre canaux 16 bits; LPDDR4/4X/5; jusqu'à 32GB espace d'adresse | Multitâche, modèles et tampons de cadre |
| Expansion | Interfaces de combo PCIe 3.0 et PCIe 2.x/SATA/USB | Systèmes de stockage, périphériques et systèmes de capture |

Les versions de l'API graphique décrivent les capacités du document source; la disponibilité réelle dépend du système d'exploitation et du pilote. 6 TOPS n'est pas un modèle de taux d'image ou de langue-modèle jetons/s. Enregistrez la précision, la forme d'entrée, les opérateurs, le temps d'exécution et les conditions de mesure de bout en bout. Ne pas transférer la note de bas de page d'une autre puce vers ce document RK3588.

## Chaque codec n'est pas 8K60 {#not-every-codec-is-8k60}

| Codec/direction | Limite V1.4 détaillée |
|---|---|
| H.265, VP9, AVS2 décodeur | 8K60 |
| H.264 décodeur | 8K30 |
| Décodement AV1 | 4K60 |
| Code H.264/H.265 | 8K30 |

Ces limites s'appliquent aux configurations de codec spécifiées, et non aux flux complets de débits de débits de débits de débit. Pour un terminal d'analyse vidéo, validez le décodage, le redimensionnement, l'inférence, l'affichage et le stockage séparément, la surveillance des copies, de la bande passante et de la température soutenue.

## Le nombre de pixels du FSI nécessite un mode {#isp-pixel-counts-require-a-mode}

V1.4 énumère les modes dual-ISP de 48M (8064×6048@15) et 32M (6528×4898@30), et un mode 16M unique (4672×3504@30). Les références officielles aux 48MP, 32MP et 16MP doubles ne doivent pas être traitées comme des conditions d'exploitation identiques. L'intégration de la caméra nécessite également des pilotes de capteurs, un réglage, des objectifs et une synchronisation.

Un prototype d'inspection peut suivre la caméra → ISP → RGA préprocessing → NPU → décision CPU → afficher/déclarer. Stabiliser l'éclairage, les conditions de capture et les échantillons avant d'optimiser le modèle. Il s'agit d'un pipeline proposé, et non d'un point de repère d'inspection ArmSoM.

## RK3588 versus RK3588S : commencer par l'expansion {#rk3588-versus-rk3588s-start-with-expansion}

Leurs rôles de calcul central sont similaires, mais les capacités d'entrée PCIe 3.0 et HDMI de RK3588 ne doivent pas être copiées dans les spécifications du produit RK3588S. Pour les SSD rapides, les combinaisons externes de capture vidéo ou d'interface, vérifiez les ports SoC exacts, schématiques et exposés. Les interfaces disponibles n'impliquent pas que toutes les fonctions multiplexées peuvent fonctionner ensemble.

## Choisissez un point de départ ArmSoM {#choose-an-armsom-starting-point}

- **Sige7:** connecter l'affichage, le réseautage et le stockage pour valider les logiciels et les périphériques.
- **AIM7:** évaluer un support correspondant pour le développement divisé entre module et base.
- **LM7:** intégrer un module dans un produit avec des dimensions personnalisées, des interfaces et des exigences de fabrication.

Chaque besoin de validation par rapport à sa révision matérielle et son image. Le code d'application et l'expérience du modèle peuvent se prolonger, tandis que les arbres de l'appareil, la puissance, les caméras et le refroidissement nécessitent encore du travail. Il s'agit de propositions de sélection, non de demandes de prestations, de puissance ou de déploiement.

## Série et liens de produits {#series-and-product-links}

- [AIM7 en tant qu'alternative Jetson Nano/Orin: examen matériel et migration RKNN](/fr/articles/aim7-jetson-nano-orin-alternative/)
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
