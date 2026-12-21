---
title: 'RK3588S eMMC: horloge, pull-ups et strobe'
description: 'RK3588S eMMC: horloge, pull-ups et strobe. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S eMMC: horloge, pull-ups et strobe. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-emmc-hardware-design
slug: rk3588s-emmc-hardware-design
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
image: /assets/localized/figures/en/2e8609f2b7e56131be4d.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S eMMC: horloge, pull-ups et strobe

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.1.8; §3.4.12

## Appliquer la connexion V1.2 horloge {#apply-the-v12-clock-connection}

Tableau 2-5 Places 0. - en CLK à RK3588S et 10pF au sol à eMMC. D0 et CMD utilisent des pull-ups externes de 10k. Strobe obtient 0.--0 sur l'appareil et un retirage réservé de 47k.--. Ne pas appliquer un modèle à tous les signaux; l'emplacement des composants est important.

## Valider les fournitures et le mode {#validate-supplies-and-mode}

EMMCIO et le dispositif à double alimentation sont des préoccupations différentes; vérifier le séquençage du dispositif pour la partie exacte. Vérifiez les listes de support et les versions Loader/BSP, puis testez le mode cible, le démarrage à froid, les transferts soutenus et la récupération de perte de puissance. CM7S eMMC est sur le module; le remplacement ou l'accès externe doit suivre la documentation du module, et non l'inférence d'un dessin SoC.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| CLK | 0.0 à SoC; 10pF à eMMC |
| D0 / CMD | 10k-. Décollage |
| Strobe | 0.0 à eMMC; réserve 47k. |
| Impédance/longueur des PCB | 50-±10%/ <3.5in |
| Interchangement de données d'horloge | <120mil |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S eMMC: horloge, pull-ups et strobe · 2-21](/assets/localized/figures/en/2e8609f2b7e56131be4d.webp)](/assets/localized/figures/en/2e8609f2b7e56131be4d.webp)

Original chinois · PDF 40 · 2-21

[![RK3588S eMMC: horloge, pull-ups et strobe · 2-22](/assets/localized/figures/en/4c0086464b1ea91fdeb2.webp)](/assets/localized/figures/en/4c0086464b1ea91fdeb2.webp)

Original chinois · PDF 41 · 2-22

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [Renvoi de DDR RK3588S : correspondance longueur/délai](/fr/articles/rk3588s-ddr-pcb-routing/)
- [RK3588S Flash FSPI: démarrage, alimentation et correspondance](/fr/articles/rk3588s-fspi-boot-hardware/)
