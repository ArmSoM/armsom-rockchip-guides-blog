---
title: CM7S ou Sige7S ? Choisir une plateforme de développement RK3588S
description: Comparer les formats CM7S et Sige7S, les exigences en matière d'alimentation et les travaux d'ingénierie avant de choisir une plateforme RK3588S.
excerpt: Comparer les formats CM7S et Sige7S, les exigences en matière d'alimentation et les travaux d'ingénierie avant de choisir une plateforme RK3588S.
translation_key: cm7s-sige7s-rk3588s-selection
slug: cm7s-sige7s-rk3588s-selection
lang: fr
date: '2026-11-01'
author: ArmSoM
category: production
products:
- CM7S
- Sige7S
tags:
- RK3588S
- CM7S
- Sige7S
- ArmSoM
- Rockchip
image: /assets/rk3588s/cm7s.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Choisir une plateforme RK3588S commence par le format produit : avez-vous besoin d'une carte assemblée avec connecteurs externes ou d'un module de calcul à l'intérieur de votre propre matériel ? **Sige7S prend en charge un démarrage rapide de l'application; CM7S prend en charge la personnalisation du support.** Ce n'est pas un classement des performances informatiques.

![Module ArmSoM CM7S](/assets/rk3588s/cm7s.webp)

## Choisissez la voie de développement {#choose-the-development-route}

| Besoins | Point de départ | Travaux de planification |
|---|---|---|
| Application ou démonstration Linux | Sige7S | Image, refroidissement, périphériques et validation d'application |
| Boîtier et connecteurs personnalisés | CM7S + carte porteuse personnalisé | Puissance, intégrité du signal, arborescence des appareils et validation du système |
| Logiciels pour un produit basé sur module | CM7S + CM7S-IO | Valider sur la carte porteuse, puis migrer vers le matériel personnalisé |

La documentation CM7S spécifie un module 55 × 40 × 1.6 mm et trois connecteurs de carte à carte de 100 broches. Un module permet au carte porteuse de se concentrer sur les interfaces d'application. Les dimensions similaires n'établissent pas la compatibilité avec les supports Raspberry Pi CM4/CM5 : vérifier les connecteurs, les assignations de broches et la puissance avant d'envisager une substitution.

## Sige7S: se concentrer d'abord sur la demande {#sige7s-focus-first-on-the-application}

![ArmSoM Sige7S ordinateur monoboard](/assets/rk3588s/sige7s.webp)

La documentation Sige7S énumère Gigabit Ethernet, Wi-Fi 6, HDMI, USB et un en-tête d'extension. Cela en fait un candidat pour un terminal d'inférence de bord, contrôleur d'affichage ou prototype Linux. Sélectionnez les caméras et les écrans à partir du connecteur de carte et les exigences du pilote, pas le maximum de silicium.

Par exemple, la connexion documentée Sige7S DP utilise deux voies et est notée jusqu'à 4K60. C'est une configuration différente de celle du maximum à quatre voies de la feuille de données de puce. Il faut aussi vérifier les nombres de voies, câbles et pilotes des caméras et des DSI.

## CM7S : construisez le support autour de votre appareil {#cm7s-build-the-carrier-around-your-device}

Évaluer le logiciel avec CM7S-IO, puis développer un support pour l'enceinte et les périphériques requis. Préserver les versions logicielles validées pendant la migration, mais valider à nouveau l'arborescence des périphériques, la séquence de puissance et les interfaces.

Gardez les fournitures de modules et de porteurs distincts : la documentation CM7S spécifie l'entrée 5V; CM7S-IO spécifie l'entrée 12V DC. Ne pas connecter la tension d'entrée de la carte porteuse directement aux broches de puissance du module. La documentation indique également les broches 2 et 4 CN2 sur CM7S v1.1; confirmez la révision et l'errata avant la conception.

## Cinq vérifications avant la commande {#five-checks-before-ordering}

1. Confirmez la configuration RAM et eMMC livrée.
2. Vérifier quels écrans, caméras et interfaces d'extension sont exposés.
3. Correspondez à l'image, au noyau, au temps d'exécution NPU et aux pilotes périphériques.
4. Valider la puissance maximale, le refroidissement, l'enceinte et les conditions ambiantes.
5. Enregistrement de l'image de production, procédure de récupération et révision matérielle.

La documentation Sige7S contient des entrées de dimension différentes. Utiliser des fichiers mécaniques pour la révision réelle plutôt que l'une ou l'autre valeur pour la conception de l'enceinte. Il s'agit d'une orientation de sélection, et non d'une comparaison de rendement mesurée.


## Autres lectures et ressources de produits {#further-reading-and-product-resources}

- [RK3588S expliqué: huit cœurs de processeur, un NPU 6 TOPS et des plates-formes ArmSoM](/fr/articles/rk3588s-chip-guide/)
- [RK3588S bord AI et multimédia: planifier un produit avec CM7S ou Sige7S](/fr/articles/rk3588s-edge-ai-multimedia/)
- [RK3588S Fiche technique V1.3: téléchargement, diagramme de blocs et guide de lecture du matériel](/fr/articles/rk3588s-datasheet-v13/)

### Produits et ressources de développement {#products-and-development-resources}

- [CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)
- [Citerne d'outils RKNN-Rockchip2](https://github.com/airockchip/rknn-toolkit2) · [RKNN-LLM](https://github.com/airockchip/rknn-llm)
