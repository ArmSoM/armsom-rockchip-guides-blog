---
title: RK3588S réinitialisation, surveillance et protection thermique
description: RK3588S réinitialiser, chien de garde et protection thermique. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.
excerpt: RK3588S réinitialiser, chien de garde et protection thermique. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.
translation_key: rk3588s-reset-watchdog-hardware
slug: rk3588s-reset-watchdog-hardware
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
image: /assets/localized/figures/en/8de503ba6508cd956b31.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S réinitialisation, surveillance et protection thermique

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.1.2; §3.4.1

## Largeur du pouls est séparée du délai de démarrage {#pulse-width-is-separate-from-startup-delay}

NPOR_u à V42 est actif faible. Le guide spécifie 100 cycles de 24MHz et aussi au moins 4μs; 100/24MHz 4,167μs, donc exactement 4.000μs est insuffisant. Placez 100nF près de la broche et tirez jusqu'à PMUIO1_1V8. L'attente ≥1ms après la stabilisation du dernier rail avant de libérer la remise à zéro est une exigence distincte.

## Valider l'ensemble du réseau de réinitialisation {#validate-the-whole-reset-network}

RK806-1/2 libère RESETB après le retard de démarrage; tirer bas pendant le fonctionnement ou le sommeil répète la séquence de puissance. Le chien de garde et sept modules de température TSADC participent également à la protection contre la remise à zéro. Observez ensemble RESETn, rails et UART. Cochez le bouton → TVS → 100 ↓ → filtre → CPU/PRIC, en gardant à l'écart les connecteurs et les bords en métal.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| NPOR_u | V42; faible activité |
| Réinitialisation minimale | 100 cycles @24MHz -4.167μs |
| Condensateur de filtre | 100nF |
| Dépêchage | PMUIO1_1V8 |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S réinitialisation, chien de garde et protection thermique · 2-3](/assets/localized/figures/en/8de503ba6508cd956b31.webp)](/assets/localized/figures/en/8de503ba6508cd956b31.webp)

Original chinois · PDF 24 · 2-3

[![RK3588S réinitialisation, chien de garde et protection thermique · 2-5](/assets/localized/figures/en/f225692d83a8a4ecf86c.webp)](/assets/localized/figures/en/f225692d83a8a4ecf86c.webp)

Original chinois · PDF 25 · 2-5

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [Urbanismes RK3588S: 24MHz, 32kHz et layout](/fr/articles/rk3588s-clock-hardware-design/)
- [Botte et récupération RK3588S : Maskrom, JTAG et UART](/fr/articles/rk3588s-boot-debug-hardware/)
