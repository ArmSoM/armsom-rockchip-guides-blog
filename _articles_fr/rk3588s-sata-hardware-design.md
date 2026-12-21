---
title: 'RK3588S SATA: trois contrôleurs et PHYs partagés'
description: 'RK3588S SATA: trois contrôleurs et PHYs partagés. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S SATA: trois contrôleurs et PHYs partagés. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-sata-hardware-design
slug: rk3588s-sata-hardware-design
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
image: /assets/localized/figures/en/2809a71298102cb343df.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S SATA: trois contrôleurs et PHYs partagés

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.5; §3.4.7

## Dessinez d'abord la matrice des mux {#draw-the-mux-matrix-first}

Les deux contrôleurs RK3588S SATA utilisent PIPE_PHY0 et PIPE_PHY2, partagés avec PCIe2.0; PHY2 sert également USB3 HOST2. Le guide énumère 1.5/3/6Gbps et Port Multiplier, pas une garantie que CM7S ou Sige7S expose les deux ports. Déterminer les canaux disponibles à partir de la documentation du produit avant de choisir les connecteurs et les paramètres BSP.

## Valider séparément les signaux et la puissance d'entraînement {#validate-signals-and-drive-power-separately}

La référence utilise 10nF dans TX et RX, de préférence 0201; ne pas copier les condensateurs PCIe. SATA_CP_DET, MP_SWITCH et CP_POD sont des ressources de contrôle partagées, donc la connexion à chaud nécessite une conception délibérée. Alimentation et essai du moteur courant spin-up externe; vérifier les écritures soutenues, les erreurs, la prise à chaud et la récupération de perte de puissance.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Raccord SATA | 10nF ±20%; TX et RX |
| Cible différentielle | 100 Μ ± 10 %; retour de la source 90 Μ ± 10 % |
| Longueur / intra-paire | <6po/ <6mil |
| Recommandé par comptage | Recommandé ≤2 |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S SATA: trois contrôleurs et PHYs partagés · 2-92](/assets/localized/figures/en/2809a71298102cb343df.webp)](/assets/localized/figures/en/2809a71298102cb343df.webp)

Original chinois · PDF 91 · 2-92

[![RK3588S SATA: trois contrôleurs et PHYs partagés · 2-93](/assets/localized/figures/en/d37c9fd2b88dbb4ee76b.webp)](/assets/localized/figures/en/d37c9fd2b88dbb4ee76b.webp)

Original chinois · PDF 93 · 2-93

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S USB et Type-C: contrôleurs, PHYs et récupération](/fr/articles/rk3588s-usb-typec-hardware-design/)
- [RK3588S PCIe: voies, horloges de référence et fournitures](/fr/articles/rk3588s-pcie-hardware-design/)
