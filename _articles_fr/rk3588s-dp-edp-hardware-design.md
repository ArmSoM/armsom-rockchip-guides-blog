---
title: 'RK3588S DP et eDP: PHYs, AUX et couplages partagés'
description: 'RK3588S DP et eDP: PHYs partagés, AUX et couplage. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S DP et eDP: PHYs partagés, AUX et couplage. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-dp-edp-hardware-design
slug: rk3588s-dp-edp-hardware-design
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
image: /assets/localized/figures/en/37be56fd631aa0732179.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S DP et eDP: PHYs, AUX et couplages partagés

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.8.1; §2.3.8.3; §3.4.3; §3.4.11

## Des noms similaires ne signifient pas des circuits identiques {#similar-names-do-not-mean-identical-circuits}

DP0 partage des PHY avec USB Type-C; eDP partage avec HDMI TX. Les liens principaux du DP utilisent les liaisons principales de 100nF, eDP 220nF et AUX 100nF. Ne pas échanger l'impédance, le couplage et les broches. Câble, connecteur, entrée d'affichage et BSP font tous partie du canal.

## Exigences et portée de TYPEC0 {#typec0-requirements-and-scope}

Préservez les trois fournitures TYPEC0_DP0 et le REXT de 8,2k-s, 1% même lorsque l'interface n'est pas utilisée, comme spécifié. eDP utilise une liaison principale de 220nF et un couplage AUX de 100nF; vérifier le connecteur et l'impédance du câble. RK3588S a un DP Combo. Le libellé résiduel TYPEC1 ou TX1 ne crée pas de deuxième interface.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Impédance DP-seulement / USB-DP | 100Ω / 95Ω; ±10% |
| Impédance eDP | 90.0 ± 10 %; câble d'attelage |
| Raccordement de liaison principale DP / eDP | 100nF / 220nF |
| Raccordement aux deux côtés | 100nF |
| Longueur / intra-paire | <6po/ <6mil |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S DP et eDP: PHYs partagés, AUX et couplage · 2-122](/assets/localized/figures/en/37be56fd631aa0732179.webp)](/assets/localized/figures/en/37be56fd631aa0732179.webp)

Original chinois · PDF 114 · 2-122

[![RK3588S DP et eDP: PHYs, AUX et couplages partagés · 2-129](/assets/rk3588s-hardware-series/rk3588s-cn-p119.webp)](/assets/rk3588s-hardware-series/rk3588s-cn-p119.webp)

Original chinois · PDF 119 · 2-129

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S MIPI affiche : intégration D-PHY, C-PHY et panneau](/fr/articles/rk3588s-mipi-display-hardware/)
- [Matériel audio RK3588S: tableaux I2S, PDM et microphone](/fr/articles/rk3588s-audio-hardware-design/)
