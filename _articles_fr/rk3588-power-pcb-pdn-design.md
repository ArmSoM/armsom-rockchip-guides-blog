---
title: 'RK3588 puissance PCB et PDN: cuivre, retours et découplage'
description: 'Puissance RK3588 PCB et PDN : cuivre, retour et découplage. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Puissance RK3588 PCB et PDN : cuivre, retour et découplage. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-power-pcb-pdn-design
slug: rk3588-power-pcb-pdn-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p222.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 puissance PCB et PDN: cuivre, retours et découplage

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §3.4.2

## Le nombre de Capacitateurs n'est pas suffisant {#capacitor-count-is-not-enough}

Le sol par le biais du compte sur les condensateurs d'entrée/sortie Buck à courant élevé devrait correspondre aux vias côté positif. Vérifier la largeur effective du cuivre et les goulets d'étranglement après perforation; éviter les goulots de décompression thermique sur les connexions de puissance critiques. Le placement de RK806 équilibre les chemins courts avec la distribution de chaleur plutôt que de minimiser la distance.

## Vérifier l'impédance par bande de fréquence {#check-impedance-by-frequency-band}

Le tableau 3-7 définit les cibles PDN BIG dépendantes de la fréquence, et non une valeur universelle du condensateur. Les modèles ont besoin de régulateur, avions, vias, paquet et condensateur ESR/ESL. Ce sont des recommandations de référence, pas des résultats ArmSoM mesurés. Mesurer le trempage et l'anneauage pendant les étapes de charge et corréler avec la température, les horloges et les erreurs.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| BIG PDN 100kHz–1MHz | ≤0.02Ω |
| BIG PDN 1–30MHz | ≤0.03Ω |
| BIG PDN 30–100MHz | ≤0.1Ω |
| Référence via courant (<1V) | 0.5A; source 0.5×0.3mm par exemple |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 puissance PCB et PDN: cuivre, retours et découplage · 3-60](/assets/rk3588-hardware-series/rk3588-en-p222.webp)](/assets/rk3588-hardware-series/rk3588-en-p222.webp)

Original anglais · PDF 222 · 3-60

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s](/fr/articles/rk3588-high-speed-pcb-review/)
- [RK3588 conception thermique: résistance de référence et validation du système](/fr/articles/rk3588-thermal-hardware-design/)
