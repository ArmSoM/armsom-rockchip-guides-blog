---
title: 'RK3588S et RK806: arbres à puissance PMI simple et double'
description: 'RK3588S et RK806 : arbres à puissance PMIC simples et doubles. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S et RK806 : arbres à puissance PMIC simples et doubles. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-rk806-pmic-design
slug: rk3588s-rk806-pmic-design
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
image: /assets/localized/figures/en/beb0e28f882f7793981c.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S et RK806: arbres à puissance PMI simple et double

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.2.3–2.2.5

## Sélectionnez la référence complète {#select-the-complete-reference}

Les deux éléments RK806-2 et RK806-1 plus les fournitures externes sont des architectures distinctes, et non un design avec une seule puce enlevée. Migrer l'allocation de sortie, les valeurs par défaut, le séquençage, le bus de commande, dormir et se remettre ensemble. L'entrée de la PPIC 2.7–5.5V n'est pas une spécification d'entrée de la carte ArmSoM.

## Synchronisation et mise en page {#synchronization-and-layout}

EXT_EN attribue maître/esclave; SYNC/SYNC_CLK synchronise le double design, avec VDC/PWRON/RESET connecté comme indiqué. Un seul PICM utilise le mode maître avec SYNC/SYNC_CLK ouvert. Prioriser les voies à courant élevé et les boucles de condensateur au sol tout en gérant la concentration de chaleur. Le courant maximal n'est pas une valeur continue à chaque température.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Entrée RK806 | 2.7–5.5V |
| Forfait | 7×7mm QFN68 |
| Double référence | RK806-2 |
| Référence unique | RK806-1 + fournitures externes |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S et RK806 : arbres à puissance PMI simple et double · 2-58](/assets/localized/figures/en/beb0e28f882f7793981c.webp)](/assets/localized/figures/en/beb0e28f882f7793981c.webp)

Original chinois · PDF 70 · 2-58

[![RK3588S et RK806 : arbres à puissance PMIC simples et doubles · 2-61](/assets/localized/figures/en/80c5f132a1200296fac2.webp)](/assets/localized/figures/en/80c5f132a1200296fac2.webp)

Original chinois · PDF 73 · 2-61

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [Séquençage de la puissance RK3588S: RESETn et S0/S3](/fr/articles/rk3588s-power-sequencing-design/)
- [Circuits de DDR RK3588S: LPDDR4/4X/5 et capacité](/fr/articles/rk3588s-ddr-circuit-design/)
