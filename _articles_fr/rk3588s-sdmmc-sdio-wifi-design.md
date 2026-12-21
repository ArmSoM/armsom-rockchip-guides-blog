---
title: 'RK3588S SDMMC et SDIO Wi-Fi : commutation de tension et protection'
description: 'RK3588S SDMMC et SDIO Wi-Fi : commutation de tension et protection. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S SDMMC et SDIO Wi-Fi : commutation de tension et protection. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-sdmmc-sdio-wifi-design
slug: rk3588s-sdmmc-sdio-wifi-design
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
image: /assets/localized/figures/en/067f59a3622b0f70ffab.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S SDMMC et SDIO Wi-Fi : commutation de tension et protection

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.1; §3.4.13-3.4.14; §3.4.19

## Puissance de carte séparée de la tension IO {#separate-card-power-from-io-voltage}

La carte SD VDD est 3.3V. Le passage de VCCIO2 à 1.8V après la négociation de SD3.0 ne signifie pas que la puissance de la carte de commutation à 1.8V. La sélection des démarrages SDMMC/JTAG dépend également de SDMMC_DET. La référence utilise 22 . sur les données/CMD/CLK, 100 . sur le DET et le découplage plus ESD près de la prise.

## Wi-Fi a également besoin d'horloge et de revue RF {#wi-fi-also-needs-clock-and-rf-review}

Vérifiez le module IO, la direction UART/PCM et l'amplitude 32.768kHz; π correspondant à l'antenne de réserve. Sélectionnez la charge cristalline pour le module; le guide donne une tolérance de température ambiante de 10ppm pour Wi-Fi. La capacité de protection SD3.0 doit être <1pF, de sorte que les ajouts ESD ne doivent pas charger arbitrairement le bus. Connexion d'essai, débit, sommeil/éveil et cycles de puissance.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Carte SD | 3.3V |
| Capacité ESD SD3.0 | <1pF |
| Référence ESD uniquement SD2.0 | ≤9pF |
| Données/CMD/CLK; DET | 22Ω; 100Ω |
| Impédance/longueur des PCB | 50 χ 10 % / < 4 po |
| Interchangement de données d'horloge | <120mil |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S SDMMC et SDIO Wi-Fi : commutation de tension et protection · 2-66](/assets/localized/figures/en/067f59a3622b0f70ffab.webp)](/assets/localized/figures/en/067f59a3622b0f70ffab.webp)

Original chinois · PDF 78 · 2-66

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S Flash FSPI: démarrage, alimentation et correspondance](/fr/articles/rk3588s-fspi-boot-hardware/)
- [RK3588S USB et Type-C: contrôleurs, PHYs et récupération](/fr/articles/rk3588s-usb-typec-hardware-design/)
