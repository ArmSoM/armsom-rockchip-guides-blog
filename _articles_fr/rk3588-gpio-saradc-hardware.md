---
title: 'RK3588 GPIO et SARADC : entrées de domaines et de boutons'
description: 'RK3588 GPIO et SARADC : entrées de domaines et de boutons. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 GPIO et SARADC : entrées de domaines et de boutons. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-gpio-saradc-hardware
slug: rk3588-gpio-saradc-hardware
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- conception matérielle
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p92.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 GPIO et SARADC : entrées de domaines et de boutons

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.1.10; §2.3.2; §2.3.16

## Vérifier les domaines avant de connecter les périphériques {#check-domains-before-connecting-peripherals}

PMUIO1, EMMCIO, VCCIO1 et VCCIO3 sont fixes 1.8V; PMUIO2, VCCIO2 et VCCIO4/5/6 sélectionner 1.8V ou 3.3V. Les broches de compagne 1.8V fixes et les broches sélectionnables ne doivent pas mélanger la rétention S0/S3. La reconnaissance automatique de certains domaines ne permet pas les signaux 5V.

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

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 GPIO et SARADC : entrées de domaines et de boutons · 2-71](/assets/rk3588-hardware-series/rk3588-en-p92.webp)](/assets/rk3588-hardware-series/rk3588-en-p92.webp)

Original anglais · PDF 92 · 2-71

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 matériel Ethernet: GCAC, PHY et direction de l'horloge](/fr/articles/rk3588-gmac-hardware-design/)
- [RK3588 UART, SPI, CAN, I2C et PWM attribution](/fr/articles/rk3588-serial-control-hardware/)
