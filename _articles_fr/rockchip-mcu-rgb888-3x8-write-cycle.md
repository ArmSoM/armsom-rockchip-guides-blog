---
title: Pourquoi un écran MCU en RGB888_3X8 ne tient plus les 60 Hz
description: La résolution reste identique mais il faut trois transferts par pixel. Vérifiez le cycle d’écriture du bus 8080 avant de modifier l’arbre de périphériques.
excerpt: La résolution reste identique mais il faut trois transferts par pixel. Vérifiez le cycle d’écriture du bus 8080 avant de modifier l’arbre de périphériques.
translation_key: rockchip-mcu-rgb888-3x8-write-cycle
slug: rockchip-mcu-rgb888-3x8-write-cycle
lang: fr
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM1
tags:
- MCU
- RGB888
- '8080'
image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image_alt: Deux formats de bus imposent des horloges différentes. Les pointillés marquent la limite de cet exemple.
---

## Inclure les intervalles et le format du bus

L’exemple compte 345 positions par ligne avec les intervalles de suppression, 505 lignes et neuf cycles par transfert. À 60 Hz, un transfert par pixel exige 94,0815 MHz. `MEDIA_BUS_FMT_RGB888_3X8` transmet séparément trois octets et demande 282,2445 MHz.

## Déduire le plafond de fréquence

Supposons une durée minimale de 66 ns par transfert. Neuf cycles doivent couvrir au moins cet intervalle. Le plafond vaut donc environ 136,36 MHz. Tripler la fréquence violerait cette contrainte.

```text
60 × 345 × 505 × 9 × 1 =  94 081 500 Hz
60 × 345 × 505 × 9 × 3 = 282 244 500 Hz
9 / (66 × 10⁻⁹ s)       ≈ 136.36 MHz
24 × 345 × 505 × 9 × 3 = 112 897 800 Hz
```

![Deux formats de bus imposent des horloges différentes. Les pointillés marquent la limite de cet exemple.](/assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp)

*Deux formats de bus imposent des horloges différentes. Les pointillés marquent la limite de cet exemple.*

## Trouver un point de test

À 24 Hz et trois transferts, il faut 112,90 MHz, soit environ 79,7 ns par transfert. Si la dalle accepte cette cadence, vérifiez contrôleur, diviseur réel, largeur d’impulsion et temps de préparation et de maintien des données. Affichez des bandes et mesurez WR.

Pour une carte porteuse CM1, réunissez transferts par pixel, cycle minimal et mesure de WR. Ces valeurs d’exemple ne sont pas les réglages du module.

**Peut-on retenir 24 Hz en production ?**

Une seule condition est satisfaite. Vérifiez câblage, plage de rafraîchissement, initialisation et fluidité. Si les 60 Hz sont impératifs, réévaluez la largeur du bus ou la dalle.

## Documentation et articles associés

- Rockchip · RGB and MCU Interfaces V1.1.0 · RK-YH-YF-483 · p. 17–19
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 Documentation matérielle](https://docs.armsom.org/armsom-cm1)
- [Guide du développeur Rockchip RGB/MCU : mappage des broches, panneaux, SPI et synchronisation](/fr/articles/052-rockchip-rgb-mcu/)
