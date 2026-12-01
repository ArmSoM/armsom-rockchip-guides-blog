---
title: 'Perspectives RK3688: cibles phares de nouvelle génération et plans de produits ArmSoM'
description: Examiner les informations sur les progrès réalisés par les Rockchip et les objectifs de performance historiques de RK3688, sa distinction avec RK3668 et les priorités d'évaluation pour les développeurs.
excerpt: Examiner les informations sur les progrès réalisés par les Rockchip et les objectifs de performance historiques de RK3688, sa distinction avec RK3668 et les priorités d'évaluation pour les développeurs.
translation_key: rockchip-rk3688-outlook
slug: rockchip-rk3688-outlook
lang: fr
date: '2026-10-28'
author: ArmSoM
category: ai
products: []
tags:
- ArmSoM
- Rockchip
- RK3688
- perspectives de la plateforme
- EI bord
image: /assets/localized/zh/rockchip-next-generation/rk3688-outlook.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK3688 est une direction importante pour la plateforme phare de la nouvelle génération de Rockchip. Les développeurs travaillant sur l'IA bord, la robotique et l'informatique intégrée haute performance ont des raisons de le suivre, tandis que les projets réels doivent encore passer des feuilles de route aux spécifications finales et à la validation du système.

**ArmSoM prévoit de suivre de près le développement de la plateforme RK3688 et d'introduire rapidement les produits connexes une fois que l'approvisionnement en puces, le support logiciel et la validation du produit le permettent.** Cet article sépare les progrès publics vérifiés, les objectifs de performance historiques et les conseils de développement, sans appliquer les paramètres RK3668 à RK3688.

![Perspectives RK3688 : une cible GPU historique et phare de processus avancé de 2 TFLOPS, cible NPU historique de 32 TOPS et l'ordre de lancement divulgué dans le rapport du troisième trimestre](/assets/localized/zh/rockchip-next-generation/rk3688-outlook.svg)

*Une infographie basée sur les divulgations officielles. Les objectifs de rendement datent de juillet 2025; les progrès font référence au rapport du troisième trimestre 2026. Ce n'est pas une spécification finale ou une photographie de produit.*

## Derniers progrès officiels: suite RK3668 {#最新官方进展rk3668-之后推出}

Dans son rapport du troisième trimestre de 2026, Rockchip a déclaré que RK3668 approche de la production et que RK3688 suivrait. Le rapport ne précisait pas la date de livraison de l'échantillon RK3688, la date de lancement du tableau de développement ou la date d'approvisionnement en volume stable. [Source : Rapport du troisième trimestre 2026 de Rockchip](https://static.cninfo.com.cn/finalpage/2026-10-27/1225627336.PDF)

Cela place RK3688 dans la séquence de développement de produits de prochaine génération, mais ne justifie pas de le présenter comme une carte de développement déjà disponible. La conception du matériel, l'adaptation du système, les essais fonctionnels et la validation de stabilité continuent de séparer une feuille de route de puce de la livraison des produits finaux.

## Quelles cibles de rendement ont été officiellement divulguées? {#官方曾披露哪些性能目标}

Dans le record d'activité de juillet 2025 relatif aux relations avec les investisseurs, Rockchip a placé RK3688 comme un fleuron de processus avancé de nouvelle génération et a divulgué des cibles CPU, GPU et NPU, tout en conservant la possibilité d'ajuster la définition ultérieure du produit à mesure que le marché change. [Source : Record d'activité des relations avec les investisseurs Rockchip](https://sns.sseinfo.com/resources/images/upload/202508/202508010938050688052378.pdf)

| Article | Objectif officiel historique | Notes de lecture |
|---|---|---|
| CPU | Environ 300 000; le document original écrit l'unité comme DMPIS | Conserver la notation originale; l'unité doit être vérifiée et n'est pas un résultat de référence pour les demandes |
| GPU | 2 TFLOPS | La divulgation ne précise pas complètement la précision ou les conditions d'essai |
| NPU | 32 TOPS | Une cible à ce moment-là; la méthode de comptage et la définition finale restent à confirmer |
| Orientation du processus | Un processus plus avancé | Les revendications de nœuds circulants ne sont pas traitées comme des spécifications finales ici |

Ces chiffres reflètent l'orientation du développement à ce moment-là, et non un tableau de configuration final pour la sélection des jurys. Les feuilles de route, les résumés d'exposition et les spéculations à partir de dates différentes ne devraient pas être regroupés en spécifications de production apparemment complètes.

## Pourquoi ne pas le comparer directement avec RK3668 44 TOPS ? {#为什么不能直接拿-rk3668-的-44-tops-来比较}

Le matériau RK3668 fourni comprend un chiffre 44 TOPS **sparse-compute**, alors que le chiffre RK3688 32 TOPS ci-dessus provient d'une divulgation officielle antérieure. Les dates diffèrent, et la précision, les conditions de sparsité et les définitions finales des produits ne sont pas alignées.

Le plus grand nombre ne peut à lui seul établir quelle puce offre une performance d'IA réelle plus forte. Les paramètres CPU, GPU, mémoire et PCIe de RK3668 ne doivent pas non plus être appliqués directement à RK3688.

Configuration du processeur RK3688, modèle GPU exact, combinaisons de mémoire, comptages d'interface, consommation d'énergie et support logiciel doivent être pris de sa propre documentation finale. Comparer la même tâche dans des conditions de modèle, de précision, de logiciel et d'exploitation cohérentes.

## Quatre priorités d'évaluation pour les développeurs {#开发者应重点关注的四个方向}

Voici des recommandations pour une évaluation ultérieure, et non une liste de fonctionnalités RK3688 confirmées.

### 1. Efficacité réelle de l'exécution du modèle AI {#1-ai-模型的实际执行效率}

Au-delà du calcul de pointe, valider la conversion, la couverture de l'opérateur, la précision de quantification, le temps jusqu'au premier résultat, le débit et l'utilisation de mémoire. Des chiffres de calcul égaux ne garantissent pas un comportement égal entre les modèles.

### 2. Mouvement des données à travers le système {#2-系统中的数据传输}

Les transferts entre caméras, stockage, réseau, processeurs et accélérateurs affectent les applications réelles. La vision multicaméra et l'analyse des bords doivent tester la pression de mémoire avec leurs propres volumes de données et tâches simultanées, plutôt que d'évaluer les unités de calcul seules.

### 3. Environnement logiciel et maintenance {#3-软件环境与维护}

Une plateforme utilisable a besoin d'images système, de pilotes, d'outils de développement, de méthodes de débogage et de documentation claire. Lors de la migration d'un projet existant, vérifiez l'architecture du programme, les dépendances de la bibliothèque, les pilotes périphériques et les flux de travail de déploiement au lieu d'assumer la compatibilité complète.

### 4. Conditions d'exploitation durables {#4-持续运行条件}

Puissance, refroidissement, charge de travail prolongée et stabilité périphérique déterminent si un produit peut être déployé de façon fiable. Les résultats de pointe courts et les performances durables nécessitent des essais séparés.

## Quels projets peuvent être préparés à l'avance? {#哪些项目值得提前准备}

L'informatique de pointe, la robotique, les interfaces complexes entre l'homme et la machine et les applications intelligentes locales peuvent commencer à collecter des exigences pour un nouveau phare. Les robots peuvent combiner perception, planification et communications; les terminaux de bord peuvent combiner acquisition, inférence et stockage locaux; les appareils de bureau et multimédia ont besoin d'applications et de graphiques adaptés.

Ce sont des directives d'évaluation possibles, et non la preuve que RK3688 répond déjà aux exigences de performance, de fiabilité ou de certification d'un secteur particulier. Les projets dont les dates de livraison sont fermes devraient être menés autour de plateformes validées et considérer la nouvelle plateforme comme une option d'évaluation ultérieure.

## ArmSoM prévoit de suivre rapidement avec les produits connexes {#armsom-将第一时间跟进相关产品}

ArmSoM prévoit suivre cette plateforme et introduire rapidement les produits connexes une fois que l'approvisionnement en puces, le soutien logiciel et la validation de produit le permettent, fournissant aux développeurs un point d'entrée d'évaluation matérielle et de développement d'application. Les facteurs de forme de produit, les configurations de mémoire, les mises en page d'interface, les systèmes d'exploitation pris en charge, les prix et la disponibilité seront annoncés par les canaux officiels au fur et à mesure que le développement progressera.

Les projets qui envisagent la plateforme peuvent déjà collecter leurs charges de travail, leurs dépendances logicielles, leurs exigences en matière de modèles, leurs combinaisons périphériques et leurs budgets d'alimentation/refroidissement. Une fois les spécifications finales et les plateformes de développement disponibles, utilisez des tâches réelles pour décider s'il faut migrer.

![Quatre étapes d'évaluation : confirmation des spécifications, échantillons et logiciels, validation des panneaux et livraison des produits](/assets/localized/zh/rockchip-next-generation/development-checkpoints.svg)

*Un diagramme éditorial d'évaluation du développement de ArmSoM, et non un calendrier de livraison ou une déclaration indiquant que les étapes ont été terminées.*

- [Parcourir les articles techniques de ArmSoM](/fr/library/)
- [Lire la documentation officielle de développement ArmSoM](https://docs.armsom.org/zh/)
- [Explorer les cas d'application open-source sur les plateformes existantes](/fr/library/?category=projects)

## Lectures supplémentaires et limites des sources {#相关阅读与资料边界}

- [Lire la perspective de la plateforme RK3668](/fr/articles/rockchip-rk3668-outlook/)

* Matériel compilé le 28 octobre 2026. Il s'agit d'une perspective de plateforme : les paramètres prévus ne sont ni des spécifications de production définitives ni des mesures ArmSoM. Les configurations et les modalités de livraison des produits sont sujettes à des annonces officielles.*
