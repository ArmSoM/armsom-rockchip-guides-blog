---
title: 'Matériel audio RK3588: tableaux I2S, PDM et microphone'
description: 'Matériel audio RK3588: I2S, PDM et microphones. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Matériel audio RK3588: I2S, PDM et microphones. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-audio-hardware-design
slug: rk3588-audio-hardware-design
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- conception matérielle
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p158.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Matériel audio RK3588: tableaux I2S, PDM et microphone

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.9; §3.4.20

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

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel audio RK3588: tableaux I2S, PDM et microphone · 2-165](/assets/rk3588-hardware-series/rk3588-en-p158.webp)](/assets/rk3588-hardware-series/rk3588-en-p158.webp)

Original anglais · PDF 158 · 2-165

[![Matériel audio RK3588: tableaux I2S, PDM et microphone · 2-171](/assets/rk3588-hardware-series/rk3588-en-p167.webp)](/assets/rk3588-hardware-series/rk3588-en-p167.webp)

Original anglais · PDF 167 · 2-171

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 DP et eDP: PHYs, AUX et couplages partagés](/fr/articles/rk3588-dp-edp-hardware-design/)
- [RK3588 matériel Ethernet: GCAC, PHY et direction de l'horloge](/fr/articles/rk3588-gmac-hardware-design/)
