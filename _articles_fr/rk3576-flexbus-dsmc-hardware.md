---
title: 'RK3576 FlexBus et DSMC: FPGA, PSRAM et routage parallèle'
description: 'RK3576 FlexBus et DSMC: FPGA, PSRAM et routage parallèle. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'RK3576 FlexBus et DSMC: FPGA, PSRAM et routage parallèle. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-flexbus-dsmc-hardware
slug: rk3576-flexbus-dsmc-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p156.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 FlexBus et DSMC: FPGA, PSRAM et routage parallèle

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.11–12; PCB DSMC/FlexBus

## Distinctionner les bus d'abord {#distinguish-the-buses-first}

FlexBus0 transmet ou reçoit; FlexBus1 est uniquement réceptionné, avec des modes 2/4/8/16bit et une horloge de référence maximale de 100MHz. DSMC cible DDR PSRAM ou FPGA avec 8/16bits, quatre puces sélectionnent et horloges jusqu'à 100MHz. La largeur égale ne rend pas les contrôleurs interchangeables; il faut faire correspondre le protocole par les pairs, les bords d'échantillonnage et les logiciels.

## Domaines IO et emballage des données {#io-domains-and-data-packing}

FlexBus utilise principalement VCCIO5, avec des broches supplémentaires sur VCCIO2; des tensions de correspondance lorsque les deux sont utilisés. Les largeurs non standard peuvent être emballées plus en mémoire : 3bit en 4bit et 5/6/7bit en 8bit. La largeur de l'épingle ne définit pas la disposition du tampon. DSMC utilise VCCIO5; INT0/1 ont des chemins matériels tandis que INT2/3 utilisent la manipulation de logiciels, affectant les budgets de latence.

## Revue des branches par topologie {#review-branches-by-topology}

DSMC limite plus que la longueur totale : L2/L3 en dessous de 500mil, L4 en dessous de 1pouce, L5 en dessous de 100mil; L1 plus la branche principale applicable en dessous de 5pouces, l'inadéquation de la branche en T en dessous de 100mil. Conserver les définitions de la source L1–L5; les chiffres ne peuvent pas être transférés à une topologie différente. Valider les motifs fixes, les longueurs de bordure et les transferts continus pour l'ordre des bits, les bords des horloges et les erreurs d'emballage.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Horloge | ≤100MHz |
| DSMC Z | 50 φ simple / 100 γ différentiel ±10% |
| Données CLK DSMC | <120mil |
| Données CLK de FlexBus | <180mil |
| Longueur du chemin principal | <5pouces |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 FlexBus et DSMC: FPGA, PSRAM et routage parallèle · 2-153](/assets/rk3576-hardware-series-2/rk3576-en-p156.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p156.webp)

Original anglais · PDF 156 · 2-153

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 interfaces de contrôle : UART, I2C/I3C, SPI, CAN et PWM](/fr/articles/rk3576-industrial-control-interfaces/)
- [RK3576 Empilement et sortance de PCB : six/huit couches et BGA à pas mixte](/fr/articles/rk3576-pcb-stackup-fanout/)
