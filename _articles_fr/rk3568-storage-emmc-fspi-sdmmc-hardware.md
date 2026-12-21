---
title: 'Stockage de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC'
description: 'Stockage de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC — Circuits basés sur des sources, contraintes d''interface, limites PCB et validation.'
translation_key: rk3568-storage-emmc-fspi-sdmmc-hardware
slug: rk3568-storage-emmc-fspi-sdmmc-hardware
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige3
tags:
- RK3568
- conception matérielle
- PCB
image: /assets/localized/figures/en/8ff50f4845dc0ce13337.webp
excerpt: 'Stockage de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC — Circuits basés sur des sources, contraintes d''interface, limites PCB et validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Stockage de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §2.1.8–2.1.10; §2.3.1 · EN PCB §1.11–1.15**

## Les broches partagées déterminent la conception de la chaussure {#shared-pins-determine-the-boot-design}

eMMC, NAND et FSPI partagent les ressources de l'interface. VCCIO2 et FLASH_VOL_SEL doivent être d'accord avant de démarrer; la correction logicielle après le démarrage est trop tardive. Le guide énumère les modes eMMC 4.41/4,51/5.0/5.1, 1/4/8-bit et HS200. Sélectionnez un mode pris en charge par le périphérique, chargeur et BSP. Une mise en page multi-empreintes nécessite une révision de branche et de stub, pas seulement des noms de réseau correspondants.

## Résistants, dépannages et récupération {#resistors-pull-ups-and-recovery}

eMMC D0 et CMD utilisent des pull-ups externes de 10k.ClK a 22. au SoC, et Data Strobe a 0. . au eMMC avec la possibilité de 47k. FSPI D2/D3 utilise 10k-ш pull-ups et CLK 22. ; Flash et VCCIO2 partagent une offre. La source décrit également la suppression de démarrage de point de test pour Maskrom, nécessite la libération du court après détection et met en garde contre l'utilisation courante parce que les OI peuvent être endommagés. Préservez d'abord un chemin de téléchargement normal pour Loader.

## La puissance de la carte SD diffère de la tension du signal {#sd-card-power-differs-from-signal-voltage}

Capable de démarrage SDMMC0 est dans VCCIO3. SDMMC1 par défaut vers SDIO Wi-Fi dans VCCIO4 et n'est pas une source de démarrage du système. Les limites du contrôleur source sont 200MHz pour SDMMC0 /1 et 150MHz pour SDMMC2 - Oui. Carte SD La DMV reste à 3.3V; SD3 0 opération interrupteurs du domaine IO de 3.3V à 1.8V après négociation. La capacité ESD est <1pF pour SD3 .0, détendu à 9pF pour SD2 - 0. Ne confondez pas le changement d'IO avec la puissance de la carte de commutation.

## Traduire les cibles de vitesse en contraintes PCB {#translate-speed-targets-into-pcb-constraints}

Les tableaux anglais des PCB précisent 50-±10% pour ces bus à une extrémité. L'inadéquation des données à la montre de eMMC est <120mil avec une longueur <4in; l'inadéquation FSPI est <200mil et la longueur <4in. L'inadéquation SDIO/SDMMC est <120mil, avec une longueur <6 po à ≤50Mbps et <4 po au-dessus de 50Mbps. L'unité source Mbps est conservée, et non pas changée silencieusement en MHz. Tester la vitesse cible, la variation de l'appareil, la récupération de la perte de puissance et l'IO soutenue.

## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| eMMC CLK / D0 / CMD | 22 Écus / 10 k Écus - Décollage / 10 k Écus - Déballage |
| FSP CLK / D2 / D3 | 22 Écus / 10 k Écus - Décollage / 10 k Écus - Déballage |
| Longueur eMMC / FSPI | <4po/ <4po |
| SDMMC0/1 / SDMMC2 | ≤200MHz / ≤150MHz |

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![Stockage de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC — Guide matériel chinois, PDF 38](/assets/localized/figures/en/8ff50f4845dc0ce13337.webp)](/assets/localized/figures/en/8ff50f4845dc0ce13337.webp)

Guide matériel chinois · PDF 38

[![Stockage de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC — Guide matériel chinois, PDF 41](/assets/localized/figures/en/0cc49a791422ffdfb809.webp)](/assets/localized/figures/en/0cc49a791422ffdfb809.webp)

Guide matériel chinois · PDF 41

[![Stockage de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC — Guide matériel chinois, PDF 68](/assets/localized/figures/en/745be56fb19e5159f21a.webp)](/assets/localized/figures/en/745be56fb19e5159f21a.webp)

Guide matériel chinois · PDF 68

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [RK3568 conception DDR: dispositifs, topologie, contraintes de CCE et de routage](/fr/articles/rk3568-ddr-topology-routing/)
- [Dilatation haute vitesse RK3568: USB, SATA, Muxing PCIe et horloges](/fr/articles/rk3568-usb-sata-pcie-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
