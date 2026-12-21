---
title: 'RK3576 Compilation et ventilation des PCB : six/huit couches et BGA à points mixtes'
description: 'RK3576 empilement et fanout de PCB : six/huit couches et BGA à points mixtes. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'RK3576 empilement et fanout de PCB : six/huit couches et BGA à points mixtes. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-pcb-stackup-fanout
slug: rk3576-pcb-stackup-fanout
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p170.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 Compilation et ventilation des PCB : six/huit couches et BGA à points mixtes

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §3.1–3.2

## Faire le cumul satisfait à chaque impédance {#make-the-stackup-satisfy-every-impedance}

Le guide fournit des références de six couches, de pseudo-huit couches, de six couches et de huit couches, et non une épaisseur obligatoire pour tous les produits. Conserver la distribution diélectrique, le cuivre et la couche symétrique. Préférez le sol continu adjacent aux couches de composants et le sol à côté de la puissance. Différents matériaux de fabrication ou épaisseurs de changement largeur/gaps; recalculer les impédances internes/extérieures à un seul bout et différentielle plutôt que de copier des captures d'écran.

## Le pas mixte nécessite un routage d'évacuation local {#mixed-pitch-requires-local-escape-routing}

RK3576 a 698 balles avec 0,55/0,60/0.65mm emplacements. Deux rangées et parties extérieures du troisième peuvent s'échapper localement à un minimum de 3,5mil, puis passer rapidement à une largeur contrôlée par impédance. Disposer régulièrement les vias internes, laissant les canaux toutes les 2 à 4 lignes pour assurer la continuité du sol et de l'alimentation. La largeur minimale d'échappement n'est pas une recommandation pour toute la route à grande vitesse.

## Combiner la fabrication et les examens électriques {#combine-fabrication-and-electrical-reviews}

La référence de huit couches est TOP-GND-POWER-POWER/SIGNAL-GND-SIGNAL-GND-BOTTOM; 1.6mm et 1oz dans l'ensemble décrivent cette référence. Comparer le coût réel de six couches et la qualité du chemin de retour plutôt que de minimiser le nombre de couches seul. Avant la libération, confirmer les perceuses, les ponts à souder, le cuivre et l'impédance avec le manufacturier et inspecter les goulots d'avion créés par les voies de fuite.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| BGA | 698 boules |
| Emplacement | 0.55 / 0.60 / 0.65mm |
| Largeur d'échappement locale | ≥ 3,5 mil |
| Nombre de couches de référence | 6 / 8 couches |
| Poids du cuivre de référence | 1 oz |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 empilement et ventilation des PCB : six couches/huit couches et BGA à points mixtes · Tableau 3-1](/assets/rk3576-hardware-series-2/rk3576-en-p170.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p170.webp)

Original anglais · PDF 170 · Tableau 3-1

[![RK3576 Empilement et élimination des PCB : six couches/huit couches et points mixtes BGA · 3-3 / 3-4](/assets/rk3576-hardware-series-2/rk3576-en-p173.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p173.webp)

Original anglais · PDF 173 · 3-3 / 3-4

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 FlexBus et DSMC : FPGA, PSRAM et routage parallèle](/fr/articles/rk3576-flexbus-dsmc-hardware/)
- [RK3576 interfaces haut débit : impédance, chemins de retour, stubs et revue des canaux](/fr/articles/rk3576-high-speed-interface-design/)
