---
title: 'Conception audio RK3506: SAI, PDM, ASRC et DSM'
description: 'Conception audio RK3506: SAI, PDM, ASRC et DSM. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.'
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3506-audio-hardware-design
slug: rk3506-audio-hardware-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/12ba923d8ee01f719762.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception audio RK3506: SAI, PDM, ASRC et DSM

Basé sur le guide de conception du matériel RK3506 V1.0 (2024-09), couvrant les catégories G2 et B/J. Vérifier les paquets, la mémoire, les rails et les broches par variante et les interfaces CM1/Forge1 par rapport à la documentation de la carte. Il s'agit d'un article de sujet d'ingénierie, pas d'une traduction page par page complète. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM. Valider le SDK/BSP, le noyau et le firmware.

**RK3506 Conception du matériel Guide_V1.0_20240904_CN.pdf** · §2.3.7; §3.3.13

## Dessiner d'abord l'horloge et les chemins de données {#draw-clock-and-data-paths-first}

Seuls SAI0–3 sont externes; SAI4 se connecte en interne à ACODEC ADC. SAI0/1 peut se combiner en voies 5TX+5RX et SAI2/3 en voies 2TX+2RX, mais ces modes ne sont pas des contrôleurs supplémentaires. SAI2 M0/M1 sont des alternatives pour la même interface. SAI3 sélectionne le DSM interne ou l'IO externe; DSM exclut le SAI3 externe. La source indique d'abord des échantillons SAI de 16 à 32 bits et plus tard de 8 à 32 bits. Confirmez le mode sélectionné dans le TRM et le SDK réel.

## Microphones numériques et horloges asynchrones {#digital-microphones-and-asynchronous-clocks}

PDM fonctionne comme récepteur maître, avec deux canaux sur chacune des quatre lignes de données : jusqu'à huit microphones, ou six microphones plus deux canaux de retour en boucle. PDM_CLK recommande la résiliation de la série 33.SAI MCLK/SCLK/LRCK recommande généralement 22. Ne fusionnez pas les règles d'interface distinctes. Deux blocs ASRC couvrent 8–384kHz et les ratios de conversion 1/8–8, manipulant des taux d'échantillonnage différents ou des taux nominaux égaux à partir d'horloges non synchronisées. ASRC est une ressource de traitement interne, et non un autre port externe.

## Choisissez le chemin analogique pour la cible qualité {#choose-the-analog-path-for-the-quality-target}

Les prompts HMI à faible coût peuvent utiliser DSM via un filtre RC et un amplificateur; une plus grande fidélité favorise un codec externe/DAC. ACODEC fournit une entrée différentielle de microphone. Préserver ses condensateurs VCM et AVDD1V6 de 2,2μF; la référence d'entrée utilise des condensateurs de la série 1μF. Planifiez des horloges SAI/PDM multi-appareils comme des chaînes de bruyère, gardez les horloges séparément avec le sol via pas plus de 300mil à distance et gardez l'audio loin de LCD, DDR, la puissance de commutation et RF. Valider le bruit muet, la cartographie des canaux, la capture/le playback simultané, la synchronisation à long terme et le réveil, pas seulement un clip sonore.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![RK3506 conception audio: SAI, PDM, ASRC et DSM · PDF 66](/assets/localized/figures/en/12ba923d8ee01f719762.webp)](/assets/localized/figures/en/12ba923d8ee01f719762.webp)

PDF 66

[![Conception audio RK3506: SAI, PDM, ASRC et DSM · PDF 71](/assets/localized/figures/en/22070cf75306415ef478.webp)](/assets/localized/figures/en/22070cf75306415ef478.webp)

PDF 71

[![Conception audio RK3506: SAI, PDM, ASRC et DSM · PDF 73](/assets/localized/figures/en/917b9361a188a0ad600f.webp)](/assets/localized/figures/en/917b9361a188a0ad600f.webp)

PDF 73

[![RK3506 conception audio: SAI, PDM, ASRC et DSM · PDF 74](/assets/localized/figures/en/0d88f175b9e04a94a93c.webp)](/assets/localized/figures/en/0d88f175b9e04a94a93c.webp)

PDF 74

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1) · [CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1) · [Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3506-hardware-design-series/)
- [Système minimal RK3506 : horloges, réinitialisation et récupération](/fr/articles/rk3506-clock-boot-reset-design/)
- [Domaines de puissance RK3506: limites G2, B/J et porteuse](/fr/articles/rk3506-power-domains-design/)
- [RK3506 DDR, eMMC et FSPI: circuits et routage](/fr/articles/rk3506-ddr-storage-hardware-design/)
- [Display RK3506, USB et RM_IO allouement](/fr/articles/rk3506-display-usb-io-design/)
- [Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes](/fr/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 examen thermique, ESD et de production](/fr/articles/rk3506-thermal-esd-production-design/)
