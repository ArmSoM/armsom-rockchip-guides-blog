---
title: 'Périphériques RK3308 : USB, RMII, affichage et débogage'
description: 'Périphériques RK3308 : USB, RMII, affichage et débogage. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.'
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3308-usb-network-peripheral-design
slug: rk3308-usb-network-peripheral-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- P2pro
tags:
- RK3308
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/3d9001ca97cd457f6636.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Périphériques RK3308 : USB, RMII, affichage et débogage

Basé sur le guide de conception de matériel RK3308 V1.0 (2018-09-14), avec la note de compatibilité 2023 V1.1 utilisée pour identifier les limites des variantes. P2 Pro utilise RK3308B-S; la référence historique ne remplace pas sa conception de carte. Cet article n'est pas une traduction page par page. Les valeurs de source ne sont pas des mesures ArmSoM. Vérifiez les interfaces réelles, SDK/BSP, noyau et firmware pour la révision du tableau.

**RK3308硬件设计指南_V1.0_20180914.pdf** · §2.4; compatibilité V1.1 §7

## Vérifiez le suffixe avant la conception USB {#check-the-suffix-before-usb-design}

Sur le RK3308 original, USB0 est OTG/flashing et USB1 est hôte. La référence utilise 2.2. dans DP/DM et 100. dans ID. L'exigence USB_RBIAS 2018 de 133.100% appartient à l'ancienne silicium : la note 2023 marque C15 comme NC sur SMIC S, exigeant que le dispositif de résistance externe GF correspondant change. P2 Pro utilise B-S; inspecte son schéma réel avant de juger la population de composants plutôt que d'ajouter une résistance à partir de l'ancien dessin.

## Réviser le réseau en tant que système {#review-networking-as-a-system}

100Mbps RMII a besoin d'un PHY externe. Son horloge peut provenir d'un cristal ou MAC_CLK; définir la direction à partir de la référence choisie. Si la réinitialisation de PHY utilise un circuit RC, le guide nécessite une puissance PHY contrôlable. MDIO a encore besoin d'un pull-up. SDIO 3.0 Wi-Fi/BT doit correspondre aux niveaux SDIO/UART SoC, direction CTS/RTS et chemin PCM. Tableau de sources 2-20 étiquettes RMII données MAC_TXD[2:0]/RXD[2:0]. Traitez cela comme non résolu et consultez PinOut/TRM plutôt que d'inventer un troisième fil de données RMII.

## Maintenir l'affichage et l'accès au service cohérents {#keep-display-and-service-access-coherent}

Le LLCM expose 18 signaux de données; sélectionnez la cartographie RGB/MCU à partir du diagramme source. La DRE, la DR, la CS, le CMD, le panneau MCU exigent une cartographie fonctionnelle définie et non une substitution arbitraire du GPIO. Réserve UART2_M0 lorsque SDMMC est en conflit avec UART2_M1. Les connecteurs externes ont également besoin d'une protection en série, de chemins de retour ESD et de contrôles non motorisés. Valider le trafic réseau soutenu, la prise à chaud USB, l'affichage de rafraîchissement et audio simultanément, car le succès d'interface isolée ne prouve pas la stabilité du système.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![Périphériques RK3308 : USB, RMII, affichage et débogage · PDF 43](/assets/localized/figures/en/3d9001ca97cd457f6636.webp)](/assets/localized/figures/en/3d9001ca97cd457f6636.webp)

PDF 43

[![Périphériques RK3308 : USB, RMII, affichage et débogage · PDF 45](/assets/localized/figures/en/37f94e9feee9320af30c.webp)](/assets/localized/figures/en/37f94e9feee9320af30c.webp)

PDF 45

[![Périphériques RK3308 : USB, RMII, affichage et débogage · PDF 47](/assets/localized/figures/en/3b50987428b350a07072.webp)](/assets/localized/figures/en/3b50987428b350a07072.webp)

PDF 47

[![Périphériques RK3308 : USB, RMII, affichage et débogage · PDF 48](/assets/localized/figures/en/6e33410ee69b68584a4a.webp)](/assets/localized/figures/en/6e33410ee69b68584a4a.webp)

PDF 48

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro) · [P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3308-hardware-design-series/)
- [Support et stockage RK3308: horloges, FLASH_SEL et récupération](/fr/articles/rk3308-clock-boot-storage-design/)
- [RK3308 puissance et DDR: rails, variantes de secours et S](/fr/articles/rk3308-power-ddr-hardware-design/)
- [Rayons de microphone RK3308 : analogique, I2S, PDM et loopback](/fr/articles/rk3308-audio-array-hardware-design/)
- [RK3308 examen thermique, ESD et de production](/fr/articles/rk3308-thermal-esd-production-design/)
