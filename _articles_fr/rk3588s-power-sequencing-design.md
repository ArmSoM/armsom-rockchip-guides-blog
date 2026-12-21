---
title: 'Séquence de puissance RK3588S: RESETn et S0/S3'
description: 'Séquence de puissance RK3588S: RESETn et S0/S3. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Séquence de puissance RK3588S: RESETn et S0/S3. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-power-sequencing-design
slug: rk3588s-power-sequencing-design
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
image: /assets/rk3588s-hardware-series/rk3588s-cn-p72.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Séquence de puissance RK3588S: RESETn et S0/S3

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.1.10.3; §2.2.1.2-2.2.1.3

## Les séquences explicites sont prioritaires {#explicit-sequences-take-priority}

Un principe de première tension inférieure ne remplace pas les ordres explicites tels que MIPI_D/C_PHY_VDD → 1.8V → 1.2V. Utilisez l'arbre de puissance particulier, pas le tri numérique. Relâchez RESETn ≥1ms après la stabilisation du rail final tout en répondant aux exigences périphériques partagées. À l'arrêt, affirmer RESETn avant de retirer les fournitures.

## Essai de sommeil et de puissance arrière {#test-sleep-and-back-powering}

Les broches 1.8V fixes et les broches à tension sélectionnable d'un domaine doivent appartenir à S0 ou aux deux S3. Mesurez le démarrage à froid, la réinitialisation à chaud, le sommeil et l'arrêt, en vérifiant la puissance arrière depuis USB, HDMI et les contrôleurs externes. Les porteurs de modules suivent l'entrée du module et permettent les exigences plutôt que de recréer les fournitures internes de SoC.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Réinitialiser la publication | ≥1ms après stabilisation du rail final |
| Puissance réduite | RESETn faible → fournitures hors |
| Référence du Département de l ' information et de la coordination | DMV → 1.8V → 1.2V |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Séquence de puissance RK3588S: RESETn et S0/S3 · 2-60](/assets/rk3588s-hardware-series/rk3588s-cn-p72.webp)](/assets/rk3588s-hardware-series/rk3588s-cn-p72.webp)

Original chinois · PDF 72 · 2-60

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [Râles RK3588S: exigences de démarrage et PHYs inutilisés](/fr/articles/rk3588s-power-rail-planning/)
- [RK3588S et RK806: arbres à puissance PMI simple et double](/fr/articles/rk3588s-rk806-pmic-design/)
