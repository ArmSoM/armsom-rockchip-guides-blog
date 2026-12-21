---
title: 'RK3588S GPIO et SARADC : entrées de domaines et de boutons'
description: 'RK3588S GPIO et SARADC : entrées de domaines et de boutons. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S GPIO et SARADC : entrées de domaines et de boutons. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-gpio-saradc-hardware
slug: rk3588s-gpio-saradc-hardware
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM7s
- Sige7s
tags:
- RK3588S
- conception matérielle
- CM7s
- Sige7s
image: /assets/localized/figures/en/4089eeb956f322909b90.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S GPIO et SARADC : entrées de domaines et de boutons

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.1.10; §2.3.2; §2.3.16

## Vérifier les domaines avant de connecter les périphériques {#check-domains-before-connecting-peripherals}

PMUIO1, EMMCIO et VCCIO1 sont fixes 1.8V; PMUIO2, VCCIO2 et VCCIO4/5/6 sélectionner 1.8V ou 3.3V. Les broches de compagne 1.8V fixes et les broches sélectionnables ne doivent pas mélanger la rétention S0/S3. La reconnaissance automatique de certains domaines ne permet pas les signaux 5V.

## Toutes les chaînes ADC ne sont pas gratuites {#not-all-adc-channels-are-free}

SARADC est 12 bits, 1MS/s, 0–1.8V avec huit entrées; IN0_BOOT est dédié et IN1 conserve la récupération avec 10k. Ajouter 1nF à proximité des entrées utilisées et ESD avant la série de boutons résistance. La relation source ±35 code-clé/123mV n'est pas claire en même temps que la résolution 12 bits; déterminer les seuils à partir de l'échelle réelle du pilote et des tensions mesurées, et non une conversion supposée.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| SARADC | 12bit; 1MS/s; 0–1.8V |
| Inputs réservés | Récupération IN0_BOOT; IN1 |
| Filtre d'entrée | 1nF |
| Récupération | 10kΩ |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S GPIO et SARADC : entrées de domaines et de boutons · 2-69](/assets/localized/figures/en/4089eeb956f322909b90.webp)](/assets/localized/figures/en/4089eeb956f322909b90.webp)

Original chinois · PDF 81 · 2-69

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S matériel Ethernet: GCAC, PHY et direction de l'horloge](/fr/articles/rk3588s-gmac-hardware-design/)
- [RK3588S UART, SPI, CAN, I2C et PWM attribution](/fr/articles/rk3588s-serial-control-hardware/)
