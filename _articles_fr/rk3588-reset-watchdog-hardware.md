---
title: RK3588 réinitialisation, surveillance et protection thermique
description: RK3588 réinitialiser, chien de garde et protection thermique. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.
excerpt: RK3588 réinitialiser, chien de garde et protection thermique. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.
translation_key: rk3588-reset-watchdog-hardware
slug: rk3588-reset-watchdog-hardware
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
image: /assets/rk3588-hardware-series/rk3588-en-p29.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 réinitialisation, surveillance et protection thermique

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.1.2; §3.4.1

## Largeur du pouls est séparée du délai de démarrage {#pulse-width-is-separate-from-startup-delay}

NPOR_u à M31 est actif faible. Le guide spécifie 100 cycles de 24MHz et aussi au moins 4μs; 100/24MHz 4,167μs, donc exactement 4.000μs est insuffisant. Placez 100nF près de la broche et tirez jusqu'à PMUIO1_1V8. L'attente ≥1ms après la stabilisation du dernier rail avant de libérer la remise à zéro est une exigence distincte.

## Valider l'ensemble du réseau de réinitialisation {#validate-the-whole-reset-network}

RK806-1/2 libère RESETB après le retard de démarrage; tirer bas pendant le fonctionnement ou le sommeil répète la séquence de puissance. Le chien de garde et sept modules de température TSADC participent également à la protection contre la remise à zéro. Observez ensemble RESETn, rails et UART. Cochez le bouton → TVS → 100 ↓ → filtre → CPU/PRIC, en gardant à l'écart les connecteurs et les bords en métal.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| NPOR_u | M31; faible activité |
| Réinitialisation minimale | 100 cycles @24MHz -4.167μs |
| Condensateur de filtre | 100nF |
| Dépêchage | PMUIO1_1V8 |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 réinitialisation, chien de garde et protection thermique · 2-3](/assets/rk3588-hardware-series/rk3588-en-p29.webp)](/assets/rk3588-hardware-series/rk3588-en-p29.webp)

Original anglais · PDF 29 · 2-3

[![RK3588 réinitialisation, chien de garde et protection thermique · 2-5](/assets/rk3588-hardware-series/rk3588-en-p30.webp)](/assets/rk3588-hardware-series/rk3588-en-p30.webp)

Original anglais · PDF 30 · 2-5

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [Urbanismes RK3588: 24MHz, 32kHz et layout](/fr/articles/rk3588-clock-hardware-design/)
- [Botte et récupération RK3588 : Maskrom, JTAG et UART](/fr/articles/rk3588-boot-debug-hardware/)
