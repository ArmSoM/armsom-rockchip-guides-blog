---
title: 'Boot et stockage RK3308: horloges, FLASH_SEL et récupération'
description: 'Boot et stockage RK3308 : horloges, FLASH_SEL et récupération. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.'
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3308-clock-boot-storage-design
slug: rk3308-clock-boot-storage-design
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
image: /assets/localized/figures/en/96aca57fba4eadca2baf.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Boot et stockage RK3308: horloges, FLASH_SEL et récupération

Basé sur le guide de conception de matériel RK3308 V1.0 (2018-09-14), avec la note de compatibilité 2023 V1.1 utilisée pour identifier les limites des variantes. P2 Pro utilise RK3308B-S; la référence historique ne remplace pas sa conception de carte. Cet article n'est pas une traduction page par page. Les valeurs de source ne sont pas des mesures ArmSoM. Vérifiez les interfaces réelles, SDK/BSP, noyau et firmware pour la révision du tableau.

**RK3308硬件设计指南_V1.0_20180914.pdf** · §2.1; §2.4.1; §2.4.6–2.4.7

## Gardez la portée historique explicite {#keep-the-historical-scope-explicit}

Le guide 2018 V1.0 décrit RK3308/RK3308G, et non pas les exigences complètes pour le RK3308B-S utilisé par P2 Pro. Sa référence d'horloge est 24MHz, ±20ppm et ESR-. La charge de 15pF est un exemple spécifique au cristal. NPOR est actif bas dans le domaine 1.8V ; la référence fait référence à NPOR_BYPASS pour permettre une remise interne. Il exige que la VCC_IO surveillée pour la remise interne reste à la référence 3.3V, et non 3.0V. Pour les variantes S, vérifiez également le document de compatibilité plus récent.

## Vérifiez le support de démarrage et la tension ensemble {#check-boot-media-and-voltage-together}

La priorité de démarrage documentée est NAND, eMMC, SPI Flash/SFC, SDMMC, puis USB OTG Device. FLASH_SEL est GPIO0_A4 (R3), échantillonné à la puissance : 0 correspond à VCCIO3=3.3V et 1 à 1.8V. Un périphérique ne doit pas perturber ce niveau lors de la remise à zéro. eMMC est 8bit, 4.5.1 et HS200 sans CMD Queue; placez 22- . dans CLK pendant que CMD/data se connectent directement. SFC prend en charge la botte NOR/NAND et utilise également 22- . Correspondez le périphérique flash au chargeur de démarrage, à l'initialisation DDR et aux listes de support; une interface de couplage standard ne suffit pas à établir le support.

## Carte SD versus débogage UART {#sd-card-versus-uart-debugging}

Par défaut, UART2_M1 partage des pins avec SDMMC. Lorsqu'une carte TF est utilisée, réservez UART2_M0 et changez-la dans un logiciel plutôt que de supposer que le port de débogage original reste utilisable. SARADC_IN1 sert également la récupération : avec le firmware présent, tenez-le à 0V, pas plus que 100mV, pendant le démarrage ; relâchez-le à 1.8V après que le PC détecte Rockusb. Préserver le retrait et utiliser l'espacement des codes-clés ADC supérieur à 35. Pendant le comport-up, identifier si la défaillance se produit dans ROM, initialisation DDR, stockage ou le noyau avant de remplacer les dispositifs aveuglément.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![Boot et stockage RK3308: horloges, FLASH_SEL et récupération · PDF 17](/assets/localized/figures/en/96aca57fba4eadca2baf.webp)](/assets/localized/figures/en/96aca57fba4eadca2baf.webp)

PDF 17

[![Boot et stockage RK3308 : horloges, FLASH_SEL et récupération · PDF 18](/assets/localized/figures/en/10f6bee487be0ad98bae.webp)](/assets/localized/figures/en/10f6bee487be0ad98bae.webp)

PDF 18

[![Boot et stockage RK3308 : horloges, FLASH_SEL et récupération · PDF 20](/assets/localized/figures/en/5a0b0deabb4d4b0bec0d.webp)](/assets/localized/figures/en/5a0b0deabb4d4b0bec0d.webp)

PDF 20

[![Boot et stockage RK3308 : horloges, FLASH_SEL et récupération · PDF 49](/assets/localized/figures/en/3956c0dee2d634fd79fa.webp)](/assets/localized/figures/en/3956c0dee2d634fd79fa.webp)

PDF 49

[![Boot et stockage RK3308 : horloges, FLASH_SEL et récupération · PDF 50](/assets/localized/figures/en/8ce5d565399a957c8778.webp)](/assets/localized/figures/en/8ce5d565399a957c8778.webp)

PDF 50

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro) · [P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3308-hardware-design-series/)
- [RK3308 puissance et DDR: rails, variantes de secours et S](/fr/articles/rk3308-power-ddr-hardware-design/)
- [Rayons de microphone RK3308 : analogique, I2S, PDM et loopback](/fr/articles/rk3308-audio-array-hardware-design/)
- [RK3308 périphériques: USB, RMII, affichage et débogage](/fr/articles/rk3308-usb-network-peripheral-design/)
- [RK3308 examen thermique, ESD et de production](/fr/articles/rk3308-thermal-esd-production-design/)
