---
title: 'RK3588S puissance PCB et PDN: cuivre, retours et découplage'
description: 'Puissance RK3588S PCB et PDN : cuivre, retour et découplage. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Puissance RK3588S PCB et PDN : cuivre, retour et découplage. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-power-pcb-pdn-design
slug: rk3588s-power-pcb-pdn-design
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
image: /assets/localized/figures/en/b9ee73105bea554d0c21.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S puissance PCB et PDN: cuivre, retours et découplage

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §3.4.2

## Le nombre de Capacitateurs n'est pas suffisant {#capacitor-count-is-not-enough}

Le sol par le biais du compte sur les condensateurs d'entrée/sortie Buck à courant élevé devrait correspondre aux vias côté positif. Vérifier la largeur effective du cuivre et les goulets d'étranglement après perforation; éviter les goulots de décompression thermique sur les connexions de puissance critiques. Le placement de RK806 équilibre les chemins courts avec la distribution de chaleur plutôt que de minimiser la distance.

## Vérifier l'impédance par bande de fréquence {#check-impedance-by-frequency-band}

Le tableau 3-7 définit les cibles PDN BIG dépendantes de la fréquence, et non une valeur universelle du condensateur. Les modèles ont besoin de régulateur, avions, vias, paquet et condensateur ESR/ESL. Ce sont des recommandations de référence, pas des résultats ArmSoM mesurés. Mesurer le trempage et l'anneauage pendant les étapes de charge et corréler avec la température, les horloges et les erreurs.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| BIG PDN 100kHz–1MHz | ≤0.025Ω |
| BIG PDN 1–30MHz | ≤0.04Ω |
| BIG PDN 30–100MHz | ≤0.14Ω |
| Référence via courant (<1V) | 0.5A; source 0.5×0.3mm par exemple |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S puissance PCB et PDN: cuivre, retours et découplage · 3-53](/assets/localized/figures/en/b9ee73105bea554d0c21.webp)](/assets/localized/figures/en/b9ee73105bea554d0c21.webp)

Original chinois · PDF 178 · 3-53

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s](/fr/articles/rk3588s-high-speed-pcb-review/)
- [RK3588S conception thermique: résistance de référence et validation du système](/fr/articles/rk3588s-thermal-hardware-design/)
