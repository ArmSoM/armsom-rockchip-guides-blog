---
title: 'Conception RK3576 DP/eDP: répartition PHY, AUX et écarts de couplage'
description: 'Conception RK3576 DP/eDP : répartition PHY, AUX et écarts de couplage. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Conception RK3576 DP/eDP : répartition PHY, AUX et écarts de couplage. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-dp-edp-hardware-design
slug: rk3576-dp-edp-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p115.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Conception RK3576 DP/eDP: répartition PHY, AUX et écarts de couplage

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.8.1, §2.3.8.3; DP/eDP PCB

## DP et eDP utilisent différentes ressources {#dp-and-edp-use-different-resources}

DP 1.4 partage un PHY Combo avec USB3 OTG0 et supporte les voies 1/2/4 à 1.62/2.7/5.4/8.1Gbps. eDP 1.3 partage son PHY avec HDMI, prend en charge 1/2/4 voies à 1.62/2,7/5.4Gbps, et le guide interdit l'échange de voies. Vérifiez l'exposition réelle des matrices et des panneaux pour les écrans MST, les écrans multiples ou les écrans de type C plutôt que de compter les sorties d'affichage uniquement.

## Aux et un conflit de condensateur source {#aux-and-a-source-capacitor-conflict}

Les données DP et AUX utilisent 100nF; placez les condensateurs AUX près du connecteur. La résistance de référence est de 8,2k-. Les conseils schématiques eDP indiquent 100nF mais la table PCB indique 220nF±20%: CN PDF 106–107/222; le schéma anglais et PDF 244 diffèrent également. Les deux sont conservés ici. Résoudre contre la conception de référence actuelle, le récepteur et le fournisseur avant de choisir le BOM.

## Contrôler la puissance et l'entraînement des liaisons {#check-power-as-well-as-link-training}

L'impédance de référence est 100. pour DP dédié, 95. pour USB et 90. pour eDP, il est compatible avec son câble. Vérifier les AUX, HPD, entraînement, séquençage des panneaux/feux arrière et réveil. Pour un écran noir, distinguer les AUX manquants, l'échec d'entraînement et le rétroéclairage désactivé avant de changer à plusieurs reprises les horaires vidéo.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| DP / eDP Zdiff | 100 Écus (95 Écus partagés) / 90 Écus |
| Insuffisance intra-paire | <6mil |
| Longueur du tracé | <6pouces |
| eDP AC: non résolu | 100nF / 220nF ±20% |
| Recommandé par comptage | ≤2 |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Conception RK3576 DP/eDP: répartition PHY, AUX et écarts de couplage · 2-116](/assets/rk3576-hardware-series-2/rk3576-en-p115.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p115.webp)

Original anglais · PDF 115 · 2-116

[![RK3576 DP/eDP conception: PHY répartition, AUX et accouplements des écarts · 2-121](/assets/rk3576-hardware-series-2/rk3576-en-p118.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p118.webp)

Original anglais · PDF 118 · 2-121

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Matériel HDMI : FRL/TMDS, niveaux DDC et protection](/fr/articles/rk3576-hdmi-hardware-design/)
- [RK3576 matériel audio : SAI, PDM, ASRC et disposition du microphone](/fr/articles/rk3576-audio-hardware-design/)
