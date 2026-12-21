---
title: 'rails RK3588S: exigences de démarrage et PHY non utilisés'
description: 'rails RK3588S: exigences de démarrage et PHYs inutilisés. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'rails RK3588S: exigences de démarrage et PHYs inutilisés. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-power-rail-planning
slug: rk3588s-power-rail-planning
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
image: /assets/localized/figures/en/5b98d5a0abc864d81397.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# rails RK3588S: exigences de démarrage et PHY non utilisés

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.2.1–2.2.2

## Les fonctions non utilisées n'impliquent pas de rails amovibles {#unused-functions-do-not-imply-removable-rails}

Le tableau 2-9 exige des fournitures initiales pour les CPU, les GPU, les NPU, les VDENC, les DDR, les PMU, les SARADC, les OTP, les EMMCIO, les VCCIO2, les USB2 PHY et les TYPEC0. Enregistrement de démarrage, de course, de sommeil, de charge, d'ondulation et de découplage par rail. La réduction de puissance du logiciel ne dispense pas les exigences initiales d'approvisionnement.

## Vérifiez chaque PHY Combo {#check-each-combo-phy}

RK3588S fournit PCIe2.0/SATA3.0 PHY0 et PCIe2.0/SATA3.0/USB3.0 PHY2, chacun avec des rails 0.85V et 1.8V. La source permet à un PHY non utilisé de rester hors d'alimentation seulement après que ses fonctions SATA/USB sont également exclues. TYPEC0 a une exigence de démarrage obligatoire distincte. Les noms de la source MIPI et le texte courant de pointe sont incohérents; recoupez le schéma.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| PCIe2.0 ondulation analogique | 0.85V: <20mV; 1.8V: <50mV |
| Fournitures PHY | PHY0 / PHY2: 0.85V + 1.8V |
| Démarrage obligatoire | TYPEC0_DP0; USB2 PHY; tableau 2-9 |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![rails RK3588S : exigences de démarrage et PHYs inutilisés · 2-46](/assets/localized/figures/en/5b98d5a0abc864d81397.webp)](/assets/localized/figures/en/5b98d5a0abc864d81397.webp)

Original chinois · PDF 60 · 2-46

[![rails RK3588S: exigences de démarrage et PHYs inutilisés · 2-47](/assets/localized/figures/en/14b57e59025cf409746c.webp)](/assets/localized/figures/en/14b57e59025cf409746c.webp)

Original chinois · PDF 61 · 2-47

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [Botte et récupération RK3588S : Maskrom, JTAG et UART](/fr/articles/rk3588s-boot-debug-hardware/)
- [Séquençage de la puissance RK3588S: RESETn et S0/S3](/fr/articles/rk3588s-power-sequencing-design/)
