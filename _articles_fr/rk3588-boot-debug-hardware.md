---
title: 'Boot et récupération RK3588: Maskrom, JTAG et UART'
description: 'Boot et récupération RK3588 : Maskrom, JTAG et UART. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Boot et récupération RK3588 : Maskrom, JTAG et UART. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-boot-debug-hardware
slug: rk3588-boot-debug-hardware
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
image: /assets/rk3588-hardware-series/rk3588-en-p31.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Boot et récupération RK3588: Maskrom, JTAG et UART

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.1.4–2.1.6; §2.3.2

## Gardez une voie de récupération utilisable {#keep-a-usable-recovery-path}

SARADC_IN0_BOOT chez AM16 est dédié à la sélection de démarrage; LEVEL1 sélectionne Maskrom. Conserver USB2.0 OTG0 pour les téléchargements. Le démarrage ROM ne démarre pas directement à partir d'un SSD PCIe: le code Flash FSPI initialise d'abord PCIe puis charge le système SSD. Un OS sur NVMe n'implique pas le démarrage NVMe natif de ROM.

## Préserver les débogages et les pull-ups par défaut {#preserve-debug-and-default-pull-ups}

SDMMC_DET doit être stable avant la fin de la remise à zéro : faible pour le SDMMC, élevé pour ARM JTAG. Par défaut, l'exploitation est effectuée sur UART2_M0 à 1500000bps; conservez les résistances RX/TX 100. La traction SARADC_IN1 10kш évite une entrée de récupération non définie. Les utilisateurs du module doivent vérifier les broches et les niveaux de connecteur plutôt que d'utiliser les positions de la balle SoC.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Pin de démarrage | SARADC_IN0_BOOT / AM16 |
| Débogues | UART2_M0 / 1500000bps |
| SDMMC_DET | 0: CGSM; 1: ARM JTAG |
| Récupération | SARADC_IN1: 10kΩ |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Boot et récupération RK3588 : Maskrom, JTAG et UART · 2-6](/assets/rk3588-hardware-series/rk3588-en-p31.webp)](/assets/rk3588-hardware-series/rk3588-en-p31.webp)

Original anglais · PDF 31 · 2-6

[![Boot et récupération RK3588: Maskrom, JTAG et UART · 2-10](/assets/rk3588-hardware-series/rk3588-en-p34.webp)](/assets/rk3588-hardware-series/rk3588-en-p34.webp)

Original anglais · PDF 34 · 2-10

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 réinitialisation, chien de garde et protection thermique](/fr/articles/rk3588-reset-watchdog-hardware/)
- [Râles RK3588: exigences de démarrage et PHYs inutilisés](/fr/articles/rk3588-power-rail-planning/)
