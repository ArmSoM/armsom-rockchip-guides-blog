---
title: 'RK2118 NPU Quickstart, partie 1: matériel, connexions et console série'
description: 'RK2118 NPU quickstart, partie 1: matériel, connexions et console série · RKNN2 V2.5.0'
excerpt: 'RK2118 NPU Quickstart, partie 1: matériel, connexions et console série'
translation_key: rknn-v250-rk2118-hardware
slug: rknn-v250-rk2118-hardware
lang: fr
date: '2026-10-28'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RK2118
- RKNN
- Boîte à outils2
- Filetage RT
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence de la plate-forme pour le tableau d'évaluation source RK_EVB1_RK2118G_V20 (RK2118). Aucune carte ArmSoM correspondante n'a été confirmée; n'appliquez pas ces instructions de câblage directement à RK3588/RK3576. Basé sur les chapitres 1 à 2 (pages 4 à 7) du RKNN2 RK2118 QuickStart V2.5.0. Le SDK suivant utilise RT-Thread; aucun noyau Linux ou BSP validé n'est spécifié ici. Aucun test matériel ArmSoM n'a été effectué.

Comparaison des sources : les deux PDF sont V2.5.0. Les étapes de connexion chinoises appellent USB2.0 HOST un port clignotant, tandis que les sections ultérieures l'utilisent également pour une clé USB; les étapes de connexion anglaises omettre la déclaration de port clignotant. Vérifier le schéma de la carte et le guide clignotant avant l'utilisation; ne pas déduire le mode port de cette formulation. Le chinois conserve sa séquence source, tandis que l'anglais, le russe et l'allemand suivent la séquence anglaise. L'article chinois utilise cinq chiffres chinois-PDF; les autres langues utilisent cinq chiffres anglais-PDF.

[Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

<!-- rk2118-series:start -->

**Série de démarrage rapide RK2118 · 1/5**

**RK2118 NPU quickstart, partie 1: matériel, connexions et console série**

[RK2118 NPU quickstart, partie 2: environnement hôte et installation Toolkit2](/fr/articles/rknn-v250-rk2118-host-environment/)

[RK2118 NPU quickstart, partie 3: firmware RT-Thread et DSP](/fr/articles/rknn-v250-rk2118-firmware/)

[RK2118 NPU quickstart, partie 4: conversion du modèle, entrées USB et résultats d'inférence](/fr/articles/rknn-v250-rk2118-model-demo/)

[RK2118 NPU quickstart, partie 5: Docker, FAQ et références](/fr/articles/rknn-v250-rk2118-docker-faq/)

<!-- rk2118-series:end -->

{% raw %}

## 1. Présentation {#1-introduction}

Ce document présente en détail les besoins des débutants sur la façon d'utiliser rapidement RKNN-Toolkit2 sur un ordinateur pour effectuer la conversion du modèle et le déployer sur une carte de développement Rockchip.

Plateformes prises en charge: RK2118

## 2. Préparer le Conseil du développement {#2-prepare-development-board}

Ce chapitre explique comment connecter le tableau de développement à un ordinateur, divisé en trois parties :

- Liste de contrôle du matériel

- Introduction au Conseil de développement et outils de connexion

- Connecter le Conseil de développement à l'ordinateur

### 2.1 Liste de contrôle du matériel {#21-hardware-checklist}

| Matériel | Quantité |
| --- | --- |
| Ordinateur | 1 |
| RK_EVB1_RK2118G_V20 carte de développement | 1 |
| Câble de données USB-A | 1 |
| Câble de données USB-C | 1 |
| Adaptateur d'alimentation RK2118 | 1 |

Note : Dans les sections suivantes, la carte de développement RK_EVB1_RK2118G_V20 est abrégée sous la forme de RK2118.

### 2.2 Introduction au Conseil du développement {#22-introduction-to-development-board}

**1. Conseil du développement**

![Figure 2-1 Tableau de développement RK_EVB1_RK2118G_V20](/assets/images/rknn-v250/rk2118/en/p005-figure-01.webp)

Figure 2-1 Tableau de développement RK_EVB1_RK2118G_V20

![Figure 2-2 Tableau de développement RK_EVB1_RK2118G_V20](/assets/images/rknn-v250/rk2118/en/p005-figure-02.webp)

Figure 2-2 Tableau de développement RK_EVB1_RK2118G_V20

**2. Câble de données pour la connexion carte de développement et ordinateur**

![Figure 2-3 Câble de données USB-C](/assets/images/rknn-v250/rk2118/en/p006-figure-01.webp)

Figure 2-3 Câble de données USB-C

![Figure 2-4 Câble de données USB-A](/assets/images/rknn-v250/rk2118/en/p006-figure-02.webp)

Figure 2-4 Câble de données USB-A

**3. Adaptateur de puissance**

![Figure 2-5 Adaptateur d'alimentation avec sortie 12V-2A](/assets/images/rknn-v250/rk2118/en/p006-figure-03.webp)

Figure 2-5 Adaptateur d'alimentation avec sortie 12V-2A

### 2.3 Connectez le Conseil de développement à l'ordinateur {#23-connect-the-development-board-to-the-computer}

Cette section illustre le processus de connexion en utilisant la carte de développement RK2118 comme exemple.

- Préparer un ordinateur avec Ubuntu 18.04, Ubuntu 20.04 ou Ubuntu 22.04 système d'exploitation.

- Veuillez noter que le type et l'emplacement de l'interface de câble de données sur le panneau de développement peuvent varier entre les lots de production. Consultez le schéma ou la documentation fourni pour localiser l'interface de puissance et connecter l'adaptateur de puissance de la carte de développement.

- Activer le commutateur d'alimentation et attendre que le système de la carte de développement démarre.

- Utilisez un câble USB Type-C pour connecter le port de la carte de développement à l'ordinateur.

- Utilisez un outil de communication série sur l'ordinateur pour surveiller l'état du RK2118. Par exemple, vous pouvez utiliser l'application « minicom » pour établir une connexion série. Le taux de baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud b baud baud baud baud baud baud baud b a b b b baud bb baud baud baud b baud baud baud baud baud baud baud baud baud baud baud b a b b b b b b b b b b baud b baud b b b b b a b baud b b b b b b b b baud baud b b baud baud baud b b b b b b baud b baud b b b b b b b b b a a a a a b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b

{% endraw %}
