---
title: 'RK3588S PCIe: voies, horloges de référence et fournitures'
description: 'RK3588S PCIe: voies, horloges de référence et fournitures. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S PCIe: voies, horloges de référence et fournitures. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-pcie-hardware-design
slug: rk3588s-pcie-hardware-design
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
image: /assets/localized/figures/en/72991c9352ea159c3129.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S PCIe: voies, horloges de référence et fournitures

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.6; §3.4.4

## Conception pour PCIe2.0 x1 {#design-for-pcie20-x1}

Le chapitre RK3588S spécifie deux contrôleurs RC PCIe2.0 x1 sur PHY0/2, et non l'architecture PCIe3.0 x4 RK3588. La page 95 conserve une référence PCIe3.0, et l'énoncé page-94 sur les modes qui ne fonctionnent pas ensemble manque de clarté. Suivez le diagramme de cartographie sans promettre de ports concurrents; confirmez le TRM et SDK. REFCLK est par défaut en sortie vers l'EP.

## Signalisations de commande et canal complet {#control-signals-and-the-full-channel}

CLKREQn/WAKEN nécessite des broches fonctionnelles du même groupe Mx. PERSTn peut utiliser GPIO; un PERSTn fonctionnel doit correspondre au groupe. Les niveaux standard de contrôle des fentes sont 3.3V, donc traduire au besoin. Utiliser le couplage 100nF, les données 85- . et 100- REFCLK. Examiner le module, le connecteur et la carte porteuse ensemble, puis tester le démarrage à froid, la vitesse cible, le retour et le trafic soutenu.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Contrôleurs PCIe | 2 × PCIe2.0 x1 RC |
| Impédance des données PCIe | 85Ω ±10% |
| Impédance de la REFCLK | 100Ω ±10% |
| Raccord PCIe | 100nF ±20% |
| Données / REFCLK intra-paire | <6mil/ <12mil |
| Longueur / vias | <6po/recommandé ≤2 |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S PCIe: voies, horloges de référence et fournitures · 2-94](/assets/localized/figures/en/72991c9352ea159c3129.webp)](/assets/localized/figures/en/72991c9352ea159c3129.webp)

Original chinois · PDF 94 · 2-94

[![RK3588S PCIe: voies, horloges de référence et fournitures · 2-95](/assets/localized/figures/en/b984a2a1014d2e038198.webp)](/assets/localized/figures/en/b984a2a1014d2e038198.webp)

Original chinois · PDF 96 · 2-95

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S SATA: trois contrôleurs et PHYs partagés](/fr/articles/rk3588s-sata-hardware-design/)
- [Caméralogies RK3588S: CSI, D/C PHY et CIF](/fr/articles/rk3588s-camera-hardware-design/)
