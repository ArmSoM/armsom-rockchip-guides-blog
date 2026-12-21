---
title: 'Conception thermique RK3576: résistance thermique, conduction de PCB et charges soutenues'
description: 'Conception thermique RK3576: résistance thermique, conduction de PCB et charges soutenues. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Conception thermique RK3576: résistance thermique, conduction de PCB et charges soutenues. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-thermal-hardware-design
slug: rk3576-thermal-hardware-design
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- conception matérielle
- CM5
- Sige5
image: /assets/rk3576-hardware-series-2/rk3576-en-p254.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Conception thermique RK3576: résistance thermique, conduction de PCB et charges soutenues

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · Chapitre 4

## La résistance thermique a des conditions définies {#thermal-resistance-has-defined-conditions}

Le guide rapporte la simulation d'un tableau JEDEC 2S2P en convection naturelle sans dissipateur de chaleur. Il ne représente pas directement CM5, Sige5 ou un boîtier personnalisé. ΦJA, γJB, φJC et шJT décrivent différents chemins ou conditions de caractérisation et ne sont pas interchangeables. La multiplication de γJC par la puissance du système ne donne pas de hausse de température entre les deux parties.

## Optimiser la mise en page thermique et de puissance ensemble {#optimize-thermal-and-power-layout-together}

L'espacement de référence entre les PMIC et les SoC est de 20–50mm, en équilibrant la perte de cuivre et le couplage thermique. Le cuivre, les vias thermiques et le matériau d'interface forment tous le chemin thermique; une plaque métallique seule est insuffisante. Les porte-modules doivent respecter la mécanique des modules, la hauteur des composants et les points de montage, en évitant la pression sur les composants non supportés.

## Enregistrer l'état d'équilibre et le grottling {#record-steady-state-and-throttling}

Utilisez l'enceinte finale, l'orientation et la température ambiante pour CPU, NPU, vidéo et des charges de travail combinées réalistes. Température de log, fréquence, puissance et débit au fil du temps jusqu'à stabilité. Les pics courts n'établissent pas de performance soutenue. Conserver la gestion thermique du noyau plutôt que de désactiver la protection des repères. Aucune nouvelle mesure ArmSoM n'est revendiquée ici.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| αJJ | 15.84°C/W |
| αJB | 6.96°C/W |
| αJC | 0.67°C/W |
| -JT | 0.031°C/W |
| Espacement des références PMIC–SoC | 20–50mm |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Conception thermique RK3576: résistance thermique, conduction des PCB et charges durables · 4-1](/assets/rk3576-hardware-series-2/rk3576-en-p254.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p254.webp)

Original anglais · PDF 254 · 4-1

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [PCB d'alimentation RK3576 et PDN : RK806S-5, boucles de rétroaction et de courant élevé](/fr/articles/rk3576-power-pcb-pdn-design/)
- [RK3576 ESD et EMI : décharge du connecteur, réinitialisation de l'immunité et revue de production](/fr/articles/rk3576-esd-emi-reliability-design/)
