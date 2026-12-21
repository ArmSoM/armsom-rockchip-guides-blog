---
title: 'Conception thermique RK3588S: résistance de référence et validation du système'
description: 'Conception thermique RK3588S : résistance de référence et validation du système. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Conception thermique RK3588S : résistance de référence et validation du système. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-thermal-hardware-design
slug: rk3588s-thermal-hardware-design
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
image: /assets/localized/figures/en/50ce26df0ff335c2650f.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Conception thermique RK3588S: résistance de référence et validation du système

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §4

## La simulation n'est pas une hausse de température du module {#simulation-is-not-module-temperature-rise}

Le tableau 4-1 provient d'un emballage spécifié et du modèle JEDEC en PCB à éléments finis: 200×140mm, 1.6mm, dix couches, pas de dissipateur de chaleur. Ne pas appliquer directement à CM7S, un support CM7S ou un boîtier Sige7S. ΦJA, γJB et φJC utilisent différents points de référence et ne sont pas des entrées de dissipateur de chaleur interchangeables.

## Valider les chemins thermiques et la protection {#validate-thermal-paths-and-protection}

Vérifiez l'interface, le réceptacle, l'enceinte et les voies ambiantes, la pression de montage et l'isolation électrique. L'espacement 20–50mm RK3588S/RK806 est une référence de tableau, et non une instruction pour modifier les internes du module. Tester la charge de travail, la fréquence, la température et la latence d'application avec la politique thermique BSP réelle; la protection invalidante ne démontre pas la performance.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Source: αJA / αJB / αJC | 8.2 / 3.7 / 0.01 °C/W; simulation |
| Source PCB | 200×140mm; 1.6mm; 10 couches |
| Espacement des références PMIC–SoC | RK3588S–RK806: 20–50mm |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S conception thermique: résistance de référence et validation du système · 4-1](/assets/localized/figures/en/50ce26df0ff335c2650f.webp)](/assets/localized/figures/en/50ce26df0ff335c2650f.webp)

Original chinois · PDF 230 · 4-1

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S puissance PCB et PDN: cuivre, retourne et découplage](/fr/articles/rk3588s-power-pcb-pdn-design/)
- [RK3588S ESD et EMI: protection de l'interface et chemins de retour](/fr/articles/rk3588s-esd-emi-hardware-design/)
