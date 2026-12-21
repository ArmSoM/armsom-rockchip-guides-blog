---
title: Attribution de RK3506, USB et RM_IO
description: Affichage RK3506, attribution USB et RM_IO. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3506-display-usb-io-design
slug: rk3506-display-usb-io-design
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
image: /assets/localized/figures/en/afab3e8a30201a13f20f.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Attribution de RK3506, USB et RM_IO

Basé sur le guide de conception du matériel RK3506 V1.0 (2024-09), couvrant les catégories G2 et B/J. Vérifier les paquets, la mémoire, les rails et les broches par variante et les interfaces CM1/Forge1 par rapport à la documentation de la carte. Il s'agit d'un article de sujet d'ingénierie, pas d'une traduction page par page complète. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM. Valider le SDK/BSP, le noyau et le firmware.

**RK3506 Conception matérielle Guide_V1.0_20240904_CN.pdf** · §2.3.4-2.3.6; §3.3.3-3.3.4; §3.3.11

## Sélectionner un chemin d'affichage d'abord {#select-one-display-path-first}

Le VOP a un port, supportant RGB/BT1120/BT656/MCU ou MIPI, avec un maximum documenté de 1280×1280@60Hz. Les noms d'interface ne peuvent pas être ajoutés ensemble pour promettre des affichages simultanés. Le LCDC appartient à VCCIO1 et doit correspondre à la tension du panneau; il est recommandé de faire appel à la source 33 Φ sur HSYNC/VSYNC et 22 Φ sur CLK. MIPI DSI TX a deux voies de données à 1.5Gbps/Lane. Réutiliser les pins MIPI comme GPO fournit des sorties 1.8V uniquement, pas des sorties générales bidirectionnelles GPIO.

## Ports USB et protection {#usb-ports-and-protection}

Parmi les deux ports USB2.0 OTG, conservez OTG0 pour clignoter. G2 n'expose pas OTG0 ID/VBUSDET, tandis que B/J; la détection basée sur GPIO doit éviter la rétroalimentation lorsque le PC est connecté mais que la carte est désactivée. Conserver 2.2. dans DP/DM et 100. dans ID; utiliser un interrupteur à courant limité pour l'hôte 5V. Le chapitre de circuit permet une capacité ESD jusqu'à 3pF, alors que le chapitre PCB recommande ≤0.4pF. Gardez les deux références visibles et utilisez le budget plus strict avec vérification du diagramme oculaire. Route USB : 90.±10%, inadéquation intra-paire <20mil, longueur <6in, de préférence au plus quatre vias et jamais plus de six.

## La flexibilité RM_IO a encore des limites {#rm_io-flexibility-still-has-limits}

RM_IO0–31 peut sélectionner la fonction ID0–98, mais une fonction donnée ne correspond qu'à une seule broche RM_IO. La matrice couvre PMUIO et VCCIO1; évitez de diviser les SAI/PDM/SPI sensibles au moment en fonction des domaines. Une division I2C nécessite des tensions égales, et PMUIO est fixé à 3.3V. Les références MIPI PCB sont 100±10% différentiel, inadéquation intra-paire <6mil, inadéquation de données à la paire d'horloges <18mil, longueur <6in et de préférence ≤4 vias. Construisez une matrice signal/fonction/domaine d'alimentation avant d'attribuer le connecteur, puis vérifiez le canal complet plutôt que la longueur de la carte nue.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![Affichage RK3506, attribution USB et RM_IO · PDF 56](/assets/localized/figures/en/afab3e8a30201a13f20f.webp)](/assets/localized/figures/en/afab3e8a30201a13f20f.webp)

Les données sont disponibles dans le format PDF 56

[![Affichage RK3506, attribution USB et RM_IO · PDF 60](/assets/localized/figures/en/30a821c00eb65a90a38d.webp)](/assets/localized/figures/en/30a821c00eb65a90a38d.webp)

PDF 60

[![Affichage RK3506, attribution USB et RM_IO · PDF 62](/assets/localized/figures/en/2a179311b4b2f4c9cf0e.webp)](/assets/localized/figures/en/2a179311b4b2f4c9cf0e.webp)

PDF 62

[![Affichage RK3506, attribution USB et RM_IO · PDF 64](/assets/localized/figures/en/8901a1ce89aed113b4f7.webp)](/assets/localized/figures/en/8901a1ce89aed113b4f7.webp)

PDF 64

[![Affichage RK3506, USB et RM_IO - L'allocation · PDF 121](/assets/localized/figures/en/4d08103334eccd577975.webp)](/assets/localized/figures/en/4d08103334eccd577975.webp)

PDF 121

[![RK3506 affichage, USB et RM_IO allocation · PDF 122](/assets/localized/figures/en/2a26e94a35ce9050ca4a.webp)](/assets/localized/figures/en/2a26e94a35ce9050ca4a.webp)

PDF 122

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1) · [CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1) · [Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3506-hardware-design-series/)
- [Système minimal RK3506 : horloges, réinitialisation et récupération](/fr/articles/rk3506-clock-boot-reset-design/)
- [Domaines de puissance RK3506: limites G2, B/J et porteuse](/fr/articles/rk3506-power-domains-design/)
- [RK3506 DDR, eMMC et FSPI: circuits et routage](/fr/articles/rk3506-ddr-storage-hardware-design/)
- [RK3506 conception audio: SAI, PDM, ASRC et DSM](/fr/articles/rk3506-audio-hardware-design/)
- [Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes](/fr/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 examen thermique, ESD et de production](/fr/articles/rk3506-thermal-esd-production-design/)
