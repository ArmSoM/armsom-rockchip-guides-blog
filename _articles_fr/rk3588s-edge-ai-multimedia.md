---
title: 'RK3588S bord AI et multimédia: planifier un produit avec CM7S ou Sige7S'
description: Planifiez des applications de vision, d'affichage et intégrées avec accélération RK3588S, déploiement de modèles et critères d'acceptation mesurables.
excerpt: Planifiez des applications de vision, d'affichage et intégrées avec accélération RK3588S, déploiement de modèles et critères d'acceptation mesurables.
translation_key: rk3588s-edge-ai-multimedia
slug: rk3588s-edge-ai-multimedia
lang: fr
date: '2026-11-01'
author: ArmSoM
category: ai
products:
- CM7S
- Sige7S
tags:
- RK3588S
- CM7S
- Sige7S
- ArmSoM
- Rockchip
image: /assets/rk3588s/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Une conception efficace de RK3588S attribue le travail aux moteurs matériels appropriés et évite les copies inutiles de données. CM7S et Sige7S fournissent des points de départ pour cette approche. Les chemins d'application proposés ci-dessous ne sont pas des déploiements de clients vérifiés ni des résultats de référence.

## Analyse de la vision locale {#local-vision-analysis}

Un pipeline typique est l'entrée de caméra ou de flux → capture/décode → redimensionnement et conversion de format → inférence NPU → post-traitement → affichage ou téléchargement de résultat. Le processeur gère la logique d'affaires, la vidéo prise en charge passe par les codecs matériels, les transformations d'images compatibles peuvent utiliser RGA, et converti les modèles pris en charge exécuté sur le NPU.

![Blocs matériels RK3588S](/assets/rk3588s/block-diagram.webp)

Prototype sur Sige7S avec un dispositif d'entrée validé. Considérez un porte-avions CM7S lorsque le choix du capteur, l'isolement ou les exigences de boîtier exigent du matériel personnalisé. La capture seule est insuffisante : exposition, équilibre blanc, distorsion de la lentille et réglage du QI affectent la qualité de l'inférence.

## Affichages interactifs et terminaux multimédias {#interactive-displays-and-multimedia-terminals}

Le traitement intégré des graphiques, du décodage et de l'affichage fait que RK3588S vaut la peine d'être évalué pour les terminaux d'information et les applications vidéo locales. Une spécification de décodeur 8K ne signifie pas que chaque navigateur, lecteur et connecteur est 8K. Le support de format, les chemins d'accélération, les câbles et les écrans doivent tous correspondre.

Tester le contenu réel, y compris la profondeur de bits, le codec, les sous-titres et la composition de l'interface utilisateur. Lorsque l'IA fonctionne simultanément, mesurer la pression de mémoire, la température et la latence de bout en bout plutôt que le débit maximal d'un moteur.

## Intégration dans un appareil dédié {#integration-into-a-dedicated-device}

CM7S peut placer le calcul RK3588S sur un support personnalisé avec des connecteurs spécifiques à l'application et des interfaces de communication. Les connexions CAN ou RS485 de niveau système nécessitent également des émetteurs-récepteurs, une protection et parfois une isolation. Un contrôleur interne n'est pas un port de bus de terrain fini.

## Logiciels et critères d'acceptation {#software-and-acceptance-criteria}

Le dépôt RKNN-Toolkit2 de Rockchip fournit des outils de conversion et de déploiement. L'ancienne boîte à outils RKNN est incompatible avec la boîte à outils2. Évaluer séparément RKNN-LLM pour les modèles de langue. Vérifier les opérateurs et les exemples dans la version sélectionnée; le support du cadre ne prouve pas à lui seul qu'il est compatible avec un modèle arbitraire.

| Étape | Enregistrer |
|---|---|
| Conversion | Version d'outil, hachage de modèle, forme d'entrée, jeu de données d'étalonnage |
| Précision | Avant/après les résultats du même ensemble de validation |
| Déploiement | Révision du tableau, image, noyau, pilote et temps d'exécution |
| Résultats | Latence de bout en bout, débit, charge CPU, température et puissance |
| Fiabilité | Longs essais, récupération de puissance, entrées invalides et endurance de stockage |

Commencez par un exemple reproductible, puis introduisez votre modèle et vos données. La documentation ArmSoM et les documents RKNN de ce blog aident à établir la voie du développement. Mesurer le taux de trame, la puissance et la précision du produit cible avant de faire des allégations de performance.


## Autres lectures et ressources de produits {#further-reading-and-product-resources}

- [RK3588S expliqué: huit cœurs de processeur, un NPU 6 TOPS et des plates-formes ArmSoM](/fr/articles/rk3588s-chip-guide/)
- [CM7S ou Sige7S? Choisir une plateforme de développement RK3588S](/fr/articles/cm7s-sige7s-rk3588s-selection/)
- [RK3588S Fiche technique V1.3: téléchargement, diagramme de blocs et guide de lecture du matériel](/fr/articles/rk3588s-datasheet-v13/)

### Produits et ressources de développement {#products-and-development-resources}

- [CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)
- [Citerne d'outils RKNN-Rockchip2](https://github.com/airockchip/rknn-toolkit2) · [RKNN-LLM](https://github.com/airockchip/rknn-llm)

- [RKNN-Toolkit2 V2.5.0: YOLOV5](/fr/articles/rknn-v250-sdk-quickstart-yolov5/)
- [Rockchip MPP](/fr/articles/089-rockchip-mpp/)
- [RGA IM2D API](/fr/articles/129-rockchip-rga-im2d-api/)
