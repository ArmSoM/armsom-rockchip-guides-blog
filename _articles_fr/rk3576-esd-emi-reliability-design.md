---
title: 'RK3576 ESD et EMI: décharge de connecteur, réinitialiser l''immunité et examen de la production'
description: 'RK3576 ESD et EMI: décharge de connecteur, réinitialiser l''immunité et examen de la production. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'RK3576 ESD et EMI: décharge de connecteur, réinitialiser l''immunité et examen de la production. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-esd-emi-reliability-design
slug: rk3576-esd-emi-reliability-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p258.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 ESD et EMI: décharge de connecteur, réinitialiser l'immunité et examen de la production

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · Chapitres 5 à 6

## La protection a besoin d'un véritable chemin de décharge {#protection-needs-a-real-discharge-path}

Placer les dispositifs ESD à l'entrée du connecteur de sorte que les signaux passent la protection avant d'atteindre la puce. Garder la décharge du sol courte et éloignée des circuits sensibles. La protection à haute vitesse doit satisfaire aux exigences de capacité et de tension. Les gammes de résistance ESD génériques ne remplacent pas les valeurs HDMI, USB ou SDIO spécifiques à l'interface.

## Examiner la remise, les horloges et l'enceinte ensemble {#review-reset-clocks-and-enclosure-together}

Le guide recommande au moins 5mm à partir des bords des cartes pour la remise, l'horloge et l'interruption des filets. Placez NPOR 100nF près de la puce avec un sol voisin via. Gardez l'horloge à amortissement près de la source et préférez le routage intérieur avec un retour continu. Les puits de chaleur et les enceintes peuvent aussi rayonner; valider la mise à la terre au niveau du système plutôt que d'ajouter des étranglements à mode commun à plusieurs reprises.

## Transformer les conseils en essais traçables {#turn-guidance-into-traceable-tests}

Enregistrer les symptômes de port, de polarité, de point d'essai, de mode et d'échec. Après la vérification ESD, la remise à zéro, la communication, le stockage et la récupération; l'absence d'un accident ne prouve pas l'intégrité des données. Avant l'examen de la production soudure, l'humidité et l'emballage. Source MSL3 durée de vie du sol est de 168 heures à ≤30°C/60%RH, pas une promesse de stockage pour les emballages arbitraires. Choisissez les niveaux d'essai dans la norme de produit cible; aucune certification n'est revendiquée.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Distance de bord du réseau sensible | ≥5mm |
| Filtre NPOR | 100nF |
| Distance d'amortissement de l'horloge | ≤ 400mil |
| Durée de vie du plancher de référence MSL3 | 168h; ≤30°C / 60%RH |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 ESD et EMI: décharge de connecteur, réinitialiser l'immunité et examen de la production · 5-1](/assets/rk3576-hardware-series-2/rk3576-en-p258.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p258.webp)

Original anglais · PDF 258 · 5-1

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 conception thermique : résistance thermique, conduction PCB et charges soutenues](/fr/articles/rk3576-thermal-hardware-design/)
