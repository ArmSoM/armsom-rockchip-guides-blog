---
title: 'RK3588 DP et eDP: PHYs, AUX et couplages partagés'
description: 'RK3588 DP et eDP: PHYs partagés, AUX et couplage. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 DP et eDP: PHYs partagés, AUX et couplage. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-dp-edp-hardware-design
slug: rk3588-dp-edp-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p146.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 DP et eDP: PHYs, AUX et couplages partagés

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.8.1; §2.3.8.3; §3.4.4; §3.4.13

## Des noms similaires ne signifient pas des circuits identiques {#similar-names-do-not-mean-identical-circuits}

DP0/1 partage des PHY avec USB Type-C; eDP partage avec HDMI TX. Les liens principaux du DP utilisent les liaisons principales de 100nF, eDP 220nF et AUX 100nF. Ne pas échanger l'impédance, le couplage et les broches. Câble, connecteur, entrée d'affichage et BSP font tous partie du canal.

## TYPEC0 a des connexions obligatoires même si inutilisées {#typec0-has-mandatory-connections-even-when-unused}

Gardez les trois TYPEC0_DP0 et 8,2kш, 1% REXT comme indiqué même lorsque TYPEC0 est inutilisé. Couple eDP AUX près de l'interface et conserve les dispositions de biais de référence. Le titre source indique eDP1.4 tandis que le corps dit V1.3; utiliser des exigences électriques explicites sans réclamer de capacité de protocole supplémentaire.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Impédance DP-seulement / USB-DP | 100Ω / 95Ω; ±10% |
| Impédance eDP | 90.0 ± 10 %; câble d'attelage |
| Raccordement de liaison principale DP / eDP | 100nF / 220nF |
| Raccordement aux deux côtés | 100nF |
| Longueur / intra-paire | <6po/ <6mil |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 DP et eDP: PHYs partagés, AUX et couplage · 2-151](/assets/rk3588-hardware-series/rk3588-en-p146.webp)](/assets/rk3588-hardware-series/rk3588-en-p146.webp)

Original anglais · PDF 146 · 2-151

[![RK3588 DP et eDP: PHYs partagés, AUX et couplage · 2-160](/assets/rk3588-hardware-series/rk3588-en-p152.webp)](/assets/rk3588-hardware-series/rk3588-en-p152.webp)

Original anglais · PDF 152 · 2-160

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 MIPI affiche : intégration D-PHY, C-PHY et panneau](/fr/articles/rk3588-mipi-display-hardware/)
- [Matériel audio RK3588: tableaux I2S, PDM et microphone](/fr/articles/rk3588-audio-hardware-design/)
