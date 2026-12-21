---
title: 'RK3588 SDMMC et SDIO Wi-Fi : commutation de tension et protection'
description: 'RK3588 SDMMC et SDIO Wi-Fi : commutation de tension et protection. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 SDMMC et SDIO Wi-Fi : commutation de tension et protection. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-sdmmc-sdio-wifi-design
slug: rk3588-sdmmc-sdio-wifi-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p88.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 SDMMC et SDIO Wi-Fi : commutation de tension et protection

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.1; §3.4.15-3.4.16; §3.4.21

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

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 SDMMC et SDIO Wi-Fi : commutation de tension et protection · 2-67](/assets/rk3588-hardware-series/rk3588-en-p88.webp)](/assets/rk3588-hardware-series/rk3588-en-p88.webp)

Original anglais · PDF 88 · 2-67

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 Flash FSPI: démarrage, alimentation et correspondance](/fr/articles/rk3588-fspi-boot-hardware/)
- [RK3588 USB et Type-C: contrôleurs, PHYs et récupération](/fr/articles/rk3588-usb-typec-hardware-design/)
