---
title: 'Horloges RK3588: 24MHz, 32kHz et layout'
description: 'Horloges RK3588: 24MHz, 32kHz et layout. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Horloges RK3588: 24MHz, 32kHz et layout. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-clock-hardware-design
slug: rk3588-clock-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p27.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Horloges RK3588: 24MHz, 32kHz et layout

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.1.1; §3.4.1

## Charge correspondante au cristal {#match-load-to-the-crystal}

Le 22. , à XOUT24M limite la conduite; ne modifiez pas arbitrairement le 510k. , entre XOUT24M et XIN24M. Crystal CL ne doit pas dépasser 12pF. Le 18pF illustré est spécifique au cristal de référence; déterminer la charge réelle à partir de CL et de parasites, de préférence en utilisant le C0G/NP0 et un cristal à quatre faces. La capacité de sonde affecte également l'oscillation.

## Réviser le réveil et les PCB ensemble {#review-wake-up-and-pcb-together}

Avant d'arrêter 24MHz, vérifiez les dépendances de wake-source. Le chemin de faible puissance utilise PMU_PVTM ou externe 32.768kHz et le réveil pertinent PMUIO1/2 IO. Placez le cristal près de la SoC sur le même côté lorsque cela est possible; gardez d'autres signaux hors de la projection cristal/XIN/XOUT, maintenez le sol adjacent et le sol de garde au point tous les 200 à 300mil.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Tolérance 24MHz | ≤ 20 ppm |
| Tolérance 32.768kHz | ±30ppm |
| Cycle d'essai 32kHz | 45–55% |
| amplitude 32kHz | 0.7×VDD ... VDD; VDD=PMUIO1 |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Horloges RK3588: 24MHz, 32kHz et layout · 2-1](/assets/rk3588-hardware-series/rk3588-en-p27.webp)](/assets/rk3588-hardware-series/rk3588-en-p27.webp)

Original anglais · PDF 27 · 2-1

[![Horloges RK3588: 24MHz, 32kHz et la disposition · 3-43](/assets/rk3588-hardware-series/rk3588-en-p211.webp)](/assets/rk3588-hardware-series/rk3588-en-p211.webp)

Original anglais · PDF 211 · 3-43

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 périphérique matériel AI: de la charge de travail à la validation](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 réinitialisation, chien de garde et protection thermique](/fr/articles/rk3588-reset-watchdog-hardware/)
