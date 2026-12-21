---
title: 'RK3588S PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s'
description: 'RK3588S PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-high-speed-pcb-review
slug: rk3588s-high-speed-pcb-review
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
image: /assets/localized/figures/en/00b18f5666304d1a8e79.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §3.2–3.3

## Identifier les liens rapides réels {#identify-the-actual-fast-links}

Le tableau 3-1 énumère DP1.4 à 8.1Gbps et HDMI2.1 à 12Gbps. Les règles RK3588 PCIe3.0 n'ajoutent pas PCIe3.0 à RK3588S. Examiner le tissage en verre pour les liaisons à ≥8GT/s de plus de 1,5po; 10°–35° d'acheminement est une option. La référence par rayon de forage est 0.1mm et rayon de pad 0.2mm; simulez à nouveau pour une pile différente.

## Préserver les chemins de retour après avoir annulé {#preserve-return-paths-after-voiding}

Si L2 est enlevé sous un condensateur, L3 doit fournir du sol; si L2/L3 est enlevé, L4 doit fournir du sol, avec des points de terre à proximité. Les dimensions s'appliquent à la pile et aux pièces EVB. Les traces à grande vitesse pertinentes plus de 1,5 po nécessitent une attention particulière, par exemple en virage incliné. Évaluer le module complet/la carte porteuse/le canal de connexion par simulation ou mesure.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Examen du verre-tissage | 8GT/s et longueur > 1,5 po |
| Exemple d'angle | 10°–35° |
| Référence par rayons | Forage 0.1mm; pad 0.2mm |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S PCB à grande vitesse: plaquettes et vias au-dessus de 8GT/s · 3-30](/assets/localized/figures/en/00b18f5666304d1a8e79.webp)](/assets/localized/figures/en/00b18f5666304d1a8e79.webp)

Original chinois · PDF 163 · 3-30

[![RK3588S PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s · 3-34](/assets/localized/figures/en/c83be9b8ae7e66ba7be9.webp)](/assets/localized/figures/en/c83be9b8ae7e66ba7be9.webp)

Original chinois · PDF 165 · 3-34

[![RK3588S PCB à haute vitesse: tampons et vias au-dessus de 8GT/s · 3-36](/assets/localized/figures/en/b78d566d01b36b422b06.webp)](/assets/localized/figures/en/b78d566d01b36b422b06.webp)

Original chinois · PDF 166 · 3-36

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S empilement et ventilateur: HDI versus trou traversant](/fr/articles/rk3588s-pcb-stackup-fanout/)
- [RK3588S puissance PCB et PDN: cuivre, retourne et découplage](/fr/articles/rk3588s-power-pcb-pdn-design/)
