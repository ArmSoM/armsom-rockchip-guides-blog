---
title: 'Caméras RK3588S : planification CSI, D/C PHY et CIF'
description: 'Caméras RK3588S : CSI, D/C PHY et CIF. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Caméras RK3588S : CSI, D/C PHY et CIF. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-camera-hardware-design
slug: rk3588s-camera-hardware-design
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
image: /assets/localized/figures/en/f7da2f3899a25d9831c4.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Caméras RK3588S : planification CSI, D/C PHY et CIF

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.7.1-2.3.7.3; §3.4.10; §3.4.22

## Planifier séparément les PHY dédiés et les PHY Combo {#plan-dedicated-and-combo-phys-separately}

RK3588S possède un récepteur DPHY RX dédié à 1×4 ou 2×2 voies, plus deux récepteurs Combo D/C. Le taux de référence dédié à la DPHY est 2.5Gbps/lane. Le mode Combo DPHY manque de calibrage et préfère une ou deux voies. Un modèle à quatre voies doit satisfaire T_lane0≥T_lane1≥T_lane2≥T_lane3; le timing du réexamen doit être particulièrement indiqué chez ≥1.5Gbps/lane.

## Niveaux CIF et validation du système {#cif-levels-and-system-validation}

CIF couvre VCCIO5/VCCIO6; les deux fournitures doivent être en accord avec le capteur IO, y compris les pull-ups I2C. Le câblage MIPI n'établit pas de support de capteur BSP : les pilotes, l'arborescence des périphériques et la configuration des FSI sont toujours nécessaires. Commencez par un seul flux, puis validez le mode multi-stream cible, fonctionnement soutenu, cadres tombés, stabilité de l'horloge et température.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Taux de source DPHY RX dédié | 2.5Gbps/lane |
| Impédance de la cible DPHY | 100-10%; recul 95-10% |
| Paire DPHY / inadéquation des données de l'horloge | <6mil/ <12mil |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Caméras RK3588S : CSI, D/C PHY et CIF planification · 2-100](/assets/localized/figures/en/f7da2f3899a25d9831c4.webp)](/assets/localized/figures/en/f7da2f3899a25d9831c4.webp)

Original chinois · PDF 99 · 2-100

[![Caméras RK3588S : CSI, D/C PHY et CIF planification · 2-102](/assets/localized/figures/en/08e8d6ef9762d1654e67.webp)](/assets/localized/figures/en/08e8d6ef9762d1654e67.webp)

Original chinois · PDF 100 · 2-102

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S PCIe: voies, horloges de référence et fournitures](/fr/articles/rk3588s-pcie-hardware-design/)
- [RK3588S versus RK3588S2: PHYs de la caméra et compatibilité](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
