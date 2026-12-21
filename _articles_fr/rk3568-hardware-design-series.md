---
title: 'Conception matérielle RK3568 : 10 circuits, PCB et sujets de production'
description: 'Conception matérielle RK3568: 10 circuits, PCB et sujets de production — Circuits basés sur la source, contraintes d''interface, limites de PCB et de validation.'
translation_key: rk3568-hardware-design-series
slug: rk3568-hardware-design-series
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
image: /assets/rk3568-hardware-series/rk3568-cn-p20.webp
excerpt: 'Conception matérielle RK3568: 10 circuits, PCB et sujets de production — Circuits basés sur la source, contraintes d''interface, limites de PCB et de validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception matérielle RK3568 : 10 circuits, PCB et sujets de production

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

## Choisir un thème de conception {#choose-a-design-topic}

1. [Système minimal RK3568 : horloges, réinitialisation, démarrage et débogage](/fr/articles/rk3568-boot-clock-reset-hardware/)
2. [RK3568 domaines de puissance et d'IO: RK809-5, rails discrets et veille](/fr/articles/rk3568-power-io-domain-hardware/)
3. [RK3568 conception DDR: dispositifs, topologie, contraintes de CCE et de routage](/fr/articles/rk3568-ddr-topology-routing/)
4. [Store de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC](/fr/articles/rk3568-storage-emmc-fspi-sdmmc-hardware/)
5. [Dilatation haute vitesse RK3568: USB, SATA, Muxing PCIe et horloges](/fr/articles/rk3568-usb-sata-pcie-hardware/)
6. [RK3568 Matériel Ethernet : double GMAC, RGMII et QSGMII](/fr/articles/rk3568-ethernet-rgmii-qsgmii-hardware/)
7. [RK3568 écran et caméras: VOP, MIPI, HDMI et puissance](/fr/articles/rk3568-display-camera-hardware/)
8. [RK3568 audio et contrôle: I2S, UART, SPI, CAN et I2C](/fr/articles/rk3568-audio-control-interfaces-hardware/)
9. [RK3568 Conception PCB: empilage, écoulement d'échappement et chemins de retour](/fr/articles/rk3568-pcb-stackup-return-path-design/)
10. [RK3568 examen de la production: conception thermique, ESD, montage et stockage](/fr/articles/rk3568-thermal-esd-assembly-hardware/)

## Portée et utilisation de cette série {#scope-and-use-of-this-series}

Lire à partir du système minimum à travers la puissance, la mémoire, le stockage, IO à grande vitesse, le réseautage, multimédia, les commandes, PCB et la production. Les deux PDF ne correspondent pas aux éditions linguistiques; leurs champs d'application distincts sont identifiés. Il s'agit d'une réorganisation thématique d'ingénierie, pas d'un remplacement pour chaque pin carte, table de topologie ou liste de périphériques dans les originaux. Vérifiez les originaux, le MRT actuel, l'errata et le SDK réel avant la mise en œuvre.

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
