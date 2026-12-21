---
title: 'Routement DDR RK3588S : correspondance longueur et délai'
description: 'Routement de DDR RK3588S : correspondance longueur/délai. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Routement de DDR RK3588S : correspondance longueur/délai. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-ddr-pcb-routing
slug: rk3588s-ddr-pcb-routing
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
image: /assets/localized/figures/en/17b5d4e3f26ab06694ca.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Routement DDR RK3588S : correspondance longueur et délai

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §3.4.2.14

## Utiliser les tables de routage RK3588S {#use-the-rk3588s-routing-tables}

Les tableaux 3-13, 3-14 et 3-15 du paragraphe 3.4.2.14 couvrent les LPDDR5, LPDDR4X et LPDDR4. Leurs contraintes de longueur supposent un routage interne sur une référence HDI de 10 couches. Ne pas importer la règle 16ps pour une carte à trous traversants de 8 couches à partir d'un guide différent RK3588. Cible DQ/DM 45, adresse/contrôle 50 et paires différentielles 90, toutes ±10 %.

## Définir les groupes d'octets et l'espacement {#define-byte-groups-and-spacing}

Pour LPDDR5, l'erreur de DQ/DM à DQS/WCLK est ≤25mil, l'adresse/le contrôle à CLK ≤40mil, l'erreur de paire ≤5mil et DQS/WCLK à CLK ≤200mil. LPDDR4X permet ≤250mil entre DQS et CLK. L'espacement des données est au moins deux fois plus large que les traces; les données sont transmises de préférence trois fois, au moins deux fois. Valider avec les journaux d'entraînement, la température, la contrainte de fréquence cible et les bottes froides répétées.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Impédance de LPDDR5 DQ/DM | 45Ω ±10% |
| Adresse/contrôle LPDDR5 | 50Ω ±10% |
| Cible différentielle LPDDR5 | 90Ω ±10% |
| Erreur de correction des octets | DQ/DM - -DQS/WCLK: ≤ 25mil |
| Inadéquation de l'adresse | ≤ 40mil |
| Incohérence différentielle | ≤5mil |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Routement de DDR RK3588S : correspondance longueur et délai · 3-85](/assets/localized/figures/en/17b5d4e3f26ab06694ca.webp)](/assets/localized/figures/en/17b5d4e3f26ab06694ca.webp)

Original chinois · PDF 200 · 3-85

[![Routement RDR RK3588S : correspondance longueur et délai · 3-91](/assets/localized/figures/en/e98a377c14e581138ca4.webp)](/assets/localized/figures/en/e98a377c14e581138ca4.webp)

Original chinois · PDF 203 · 3-91

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [Circuits de DDR RK3588S: LPDDR4/4X/5 et capacité](/fr/articles/rk3588s-ddr-circuit-design/)
- [RK3588S eMMC: horloge, pull-ups et strobe](/fr/articles/rk3588s-emmc-hardware-design/)
