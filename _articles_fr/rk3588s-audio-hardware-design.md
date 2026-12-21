---
title: 'Matériel audio RK3588S: tableaux I2S, PDM et microphone'
description: 'Matériel audio RK3588S: I2S, PDM et microphones. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Matériel audio RK3588S: I2S, PDM et microphones. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-audio-hardware-design
slug: rk3588s-audio-hardware-design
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
image: /assets/localized/figures/en/92c4801a8501333919df.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Matériel audio RK3588S: tableaux I2S, PDM et microphone

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.9; §3.4.18

## Interfaces internes et externes séparées {#separate-internal-and-external-interfaces}

Seulement quatre des onze interfaces I2S sont exposées de l'extérieur; d'autres servent la vidéo. I2S0/1 supporte huit canaux et I2S/PCM/TDM, tandis que I2S2/3 fournit deux canaux I2S/PCM. Les comptages internes ne sont pas des comptages de port de carte porteuse. Après avoir choisi Codec/ADC/DAC, définir maître/esclave, MCLK, SCLK/LRCK, largeur de mot et taux d'échantillonnage.

## Revue horloges et chemins analogiques ensemble {#review-clocks-and-analog-paths-together}

Utilisez des horloges à chaîne de maisy pour plusieurs appareils I2S/PDM et évitez les longues branches. Le guide recommande 22- , au SoC et sur les voies d'horloges séparées. Gardez les microphones et les voies d'amplificateurs loin du DDR, de l'affichage, de la RF et des inductateurs. Les tableaux avec référence de lecture nécessitent la synchronisation des canaux et des contrôles de mappage logiciel, pas seulement un enregistrement sonore.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| I2S externe | 4 groupes |
| I2S0/1; I2S2/3 | 8 canaux; 2 canaux |
| Largeur de la source/taux d ' échantillonnage | 16–32bit/jusqu'à 192kHz |
| Référence de la série horloge | 22Ω |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Matériel audio RK3588S: tableaux I2S, PDM et microphone · 2-132](/assets/localized/figures/en/92c4801a8501333919df.webp)](/assets/localized/figures/en/92c4801a8501333919df.webp)

Original chinois · PDF 124 · 2-132

[![Matériel audio RK3588S : tableaux I2S, PDM et microphone · 2-138](/assets/localized/figures/en/8d26d4ab13b9fdb4b9d1.webp)](/assets/localized/figures/en/8d26d4ab13b9fdb4b9d1.webp)

Original chinois · PDF 132 · 2-138

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S DP et eDP: PHYs, AUX et couplages partagés](/fr/articles/rk3588s-dp-edp-hardware-design/)
- [RK3588S matériel Ethernet: GCAC, PHY et direction de l'horloge](/fr/articles/rk3588s-gmac-hardware-design/)
