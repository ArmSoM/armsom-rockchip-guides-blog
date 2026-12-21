---
title: 'Extension haute vitesse RK3568: USB, SATA, Muxing PCIe et horloges'
description: 'Extension haute vitesse RK3568: USB, SATA, PCIe et horloges — Circuits basés sur des sources, contraintes d''interface, limites PCB et validation.'
translation_key: rk3568-usb-sata-pcie-hardware
slug: rk3568-usb-sata-pcie-hardware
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
image: /assets/localized/figures/en/0c45e741d4f64656ad87.webp
excerpt: 'Extension haute vitesse RK3568: USB, SATA, PCIe et horloges — Circuits basés sur des sources, contraintes d''interface, limites PCB et validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Extension haute vitesse RK3568: USB, SATA, Muxing PCIe et horloges

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §2.3.4-2.3.8 · EN PCB §1.1-1.6**

## Dessinez d'abord la matrice d'allocation de PHY {#draw-the-phy-allocation-matrix-first}

MULTI_PHY0 sélectionne USB3 OTG0 ou SATA0. MULTI_PHY1 sélectionne USB3 HOST1, SATA1 ou QSGMII/SGMII. MULTI_PHY2 sélectionne PCIe2.0, SATA2 ou QSGMII/SGMII. Le nombre de contrôleurs ne peut pas être ajouté comme ports utilisables simultanément. Paire USB3 SuperSpeed avec son USB2 PHY prescrit; OTG0 DP/DM et VBUSDET restent le chemin de téléchargement du firmware.

## PCIe2 et PCIe3 ont des directions d'horloge différentes {#pcie2-and-pcie3-have-different-clock-directions}

PCIe2.0 est x1 RC; REFCLK par défaut pour la sortie et peut également être entré. PCIe3.0 a un PHY à deux voies configuré comme x2 RC, x2 EP ou deux ports RC x1. Son REFCLK est uniquement en entrée et nécessite une source HCSL conforme au PCIe3.0. Utiliser des broches CLKREQn/WAKen fonctionnelles et un groupe M0/M1/M2 par interface. PERSTn peut être GPIO; PERSTn fonctionnel doit correspondre au groupe. Les contrôles standard des fentes sont 3.3V et doivent correspondre au domaine IO.

## Gérer le couplage et l'impédance par interface {#manage-coupling-and-impedance-by-interface}

La source de PCB en anglais spécifie USB3 TX 100nF, SATA TX/RX 10nF, PCIe2 TX 100nF et PCIe3 TX 220nF, tous ±20%, de préférence 0201. Les données USB utilisent 90-±10%, SATA 100-±10%, PCIe 85-±10% et PCIe REFCLK 100-±10%. Une règle universelle --100.- pour toutes les paires de vitesses est incorrecte. La simulation post-layout est recommandée pour PCIe3, y compris le connecteur, les vias, les condensateurs et la perte de canal complet.

## Valider la combinaison d'interface réelle {#validate-the-real-interface-combination}

Geler le contrôleur, PHY, horloge, groupe IO, puissance et matrice DTS avant le dénombrement, le taux cible, suspendre/reprendre et les tests de transfert continu. La source énumère jusqu'à cinq appareils par port SATA par l'intermédiaire d'un multiplicateur de port; cela ne permet pas de qualifier les pilotes arbitraires ou les tableaux d'extension. Sa table PCIe indique également -Max inter-pair skew <6inches, égal à la limite de longueur totale. Conserver cette formulation source sans la traiter comme une cible précise.

## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| USB3 | 90-±10 %; <12mil; <6in; 100nF±20 % |
| SATA3 | 100-0 % ± 10 %; < 12mil; <6in; 10nF±20 % |
| PCIe2 | 85.0 ± 10 %; <12mil; <6in; 100nF±20% |
| PCIe3 | 85- Μ±10 %; <12mil; <6in; 220nF±20 % |

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![Extension haute vitesse RK3568: USB, SATA, PCIe et horloges — Guide matériel chinois, PDF 74](/assets/localized/figures/en/0c45e741d4f64656ad87.webp)](/assets/localized/figures/en/0c45e741d4f64656ad87.webp)

Guide du matériel chinois · PDF 74

[![Extension haute vitesse RK3568: USB, SATA, PCIe et horloges — Guide matériel chinois, PDF 80](/assets/rk3568-hardware-series/rk3568-cn-p80.webp)](/assets/rk3568-hardware-series/rk3568-cn-p80.webp)

Guide matériel chinois · PDF 80

[![Extension haute vitesse RK3568: USB, SATA, PCIe et horloges — Guide matériel chinois, PDF 88](/assets/localized/figures/en/f1f220d19a660a508e3f.webp)](/assets/localized/figures/en/f1f220d19a660a508e3f.webp)

Guide du matériel chinois · PDF 88

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [Store de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC](/fr/articles/rk3568-storage-emmc-fspi-sdmmc-hardware/)
- [RK3568 Matériel Ethernet : double GMAC, RGMII et QSGMII](/fr/articles/rk3568-ethernet-rgmii-qsgmii-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
