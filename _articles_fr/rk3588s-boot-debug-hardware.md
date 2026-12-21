---
title: 'Boot et récupération RK3588S: Maskrom, JTAG et UART'
description: 'Boot et récupération RK3588S : Maskrom, JTAG et UART. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Boot et récupération RK3588S : Maskrom, JTAG et UART. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-boot-debug-hardware
slug: rk3588s-boot-debug-hardware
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
image: /assets/localized/figures/en/e7c14b11f574a0429971.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Boot et récupération RK3588S: Maskrom, JTAG et UART

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.1.4–2.1.6; §2.3.2

## Gardez une voie de récupération utilisable {#keep-a-usable-recovery-path}

SARADC_IN0_BOOT chez AW15 est dédié à la sélection de démarrage; LEVEL1 sélectionne Maskrom. Conserver USB2.0 OTG0 pour les téléchargements. Le démarrage ROM ne démarre pas directement à partir d'un SSD PCIe: le code Flash FSPI initialise d'abord PCIe puis charge le système SSD. Un OS sur NVMe n'implique pas le démarrage NVMe natif de ROM.

## Préserver les débogages et les pull-ups par défaut {#preserve-debug-and-default-pull-ups}

SDMMC_DET doit être stable avant la fin de la remise à zéro : faible pour le SDMMC, élevé pour ARM JTAG. Par défaut, l'exploitation est effectuée sur UART2_M0 à 1500000bps; conservez les résistances RX/TX 100. La traction SARADC_IN1 10kш évite une entrée de récupération non définie. Les utilisateurs du module doivent vérifier les broches et les niveaux de connecteur plutôt que d'utiliser les positions de la balle SoC.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Pin de démarrage | SARADC_IN0_BOOT / AW15 |
| Débogues | UART2_M0 / 1500000bps |
| SDMMC_DET | 0: CGSM; 1: ARM JTAG |
| Récupération | SARADC_IN1: 10kΩ |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Boot et récupération RK3588S : Maskrom, JTAG et UART · 2-6](/assets/localized/figures/en/e7c14b11f574a0429971.webp)](/assets/localized/figures/en/e7c14b11f574a0429971.webp)

Original chinois · PDF 26 · 2-6

[![Boot et récupération RK3588S: Maskrom, JTAG et UART · 2-10](/assets/localized/figures/en/7cb1376ed0444d5519d7.webp)](/assets/localized/figures/en/7cb1376ed0444d5519d7.webp)

Original chinois · PDF 29 · 2-10

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S réinitialisation, chien de garde et protection thermique](/fr/articles/rk3588s-reset-watchdog-hardware/)
- [Râles RK3588S: exigences de démarrage et PHYs inutilisés](/fr/articles/rk3588s-power-rail-planning/)
