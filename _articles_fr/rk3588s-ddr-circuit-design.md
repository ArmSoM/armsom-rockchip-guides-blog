---
title: 'Circuits DDR RK3588S: LPDDR4/4X/5 et capacité'
description: 'Circuits DDR RK3588S: LPDDR4/4X/5 et capacité. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Circuits DDR RK3588S: LPDDR4/4X/5 et capacité. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-ddr-circuit-design
slug: rk3588s-ddr-circuit-design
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
image: /assets/localized/figures/en/4da722179a66770027d1.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Circuits DDR RK3588S: LPDDR4/4X/5 et capacité

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.1.7

## Sélectionner la capacité et le modèle ensemble {#select-capacity-and-template-together}

V1.2 décrit quatre canaux 16 bits formant 64 bits, jusqu'à 8GB par canal et au total 32GB. Les capacités schématiques 32 bits CH0/CH1 ne peuvent pas utiliser des capacités inégales telles que 4GB+2GB. Ceci est la portée de la version guide, pas une déclaration sur d'autres variantes ou plus tard BSP. Confirmez la partie mémoire, le paquetage, le firmware et le modèle comme un ensemble.

## La tension et la cartographie ne sont pas des changements d'étiquette {#voltage-and-mapping-are-not-label-changes}

Deux appareils 32 bits utilisent le DQ/CA point à point. Le modèle compatible correspond à R3809 et omet R3808 pour LPDDR4, ce qui inverse pour LPDDR4X. Ces concepteurs appartiennent au modèle source; vérifier les filets sur un autre schéma. LPDDR5 a besoin de ses propres WCK, cartographie et fournitures. CM7S intègre DDR, le travail de porteuse de transfert à la puissance d'entrée, les interfaces et le refroidissement.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| V1.2 bus | 4×16bit =64bit |
| V1.2 adresse | 8GB/canal; 32GB total |
| CH0 / CH1 | Capacité égale |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Circuits de DDR RK3588S: LPDDR4/4X/5 et capacité · 2-12](/assets/localized/figures/en/4da722179a66770027d1.webp)](/assets/localized/figures/en/4da722179a66770027d1.webp)

Original chinois · PDF 35 · 2-12

[![Circuits DDR RK3588S: LPDDR4/4X/5 et capacité · 2-18](/assets/localized/figures/en/161a0f5879d29f5f9bf3.webp)](/assets/localized/figures/en/161a0f5879d29f5f9bf3.webp)

Original chinois · PDF 38 · 2-18

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S et RK806: arbres à puissance PMI simple et double](/fr/articles/rk3588s-rk806-pmic-design/)
- [Renvoi de DDR RK3588S : correspondance longueur/délai](/fr/articles/rk3588s-ddr-pcb-routing/)
