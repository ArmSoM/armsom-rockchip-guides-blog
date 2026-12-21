---
title: 'Horloges RK3588S: 24MHz, 32kHz et layout'
description: 'Horloges RK3588S: 24MHz, 32kHz et layout. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Horloges RK3588S: 24MHz, 32kHz et layout. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-clock-hardware-design
slug: rk3588s-clock-hardware-design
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
image: /assets/localized/figures/en/545e8221ab28eba2d4dc.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Horloges RK3588S: 24MHz, 32kHz et layout

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.1.1; §3.4.1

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

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Horloges RK3588S: 24MHz, 32kHz et layout · 2-1](/assets/localized/figures/en/545e8221ab28eba2d4dc.webp)](/assets/localized/figures/en/545e8221ab28eba2d4dc.webp)

Original chinois · PDF 22 · 2-1

[![Horloges RK3588S: 24MHz, 32kHz et mise en page · 3-37](/assets/localized/figures/en/0bcdb790c90ac0383713.webp)](/assets/localized/figures/en/0bcdb790c90ac0383713.webp)

Original chinois · PDF 169 · 3-37

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S et CM7S conception de support: ressources et validation](/fr/articles/rk3588s-cm7s-carrier-design/)
- [RK3588S réinitialisation, chien de garde et protection thermique](/fr/articles/rk3588s-reset-watchdog-hardware/)
