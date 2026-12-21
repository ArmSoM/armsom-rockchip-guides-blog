---
title: 'RK3568 audio et contrôle: I2S, UART, SPI, CAN et I2C'
description: 'RK3568 audio et contrôle: I2S, UART, SPI, CAN et I2C — Circuits basés sur des sources, contraintes d''interface, limites de PCB et de validation.'
translation_key: rk3568-audio-control-interfaces-hardware
slug: rk3568-audio-control-interfaces-hardware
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
image: /assets/rk3568-hardware-series/rk3568-cn-p113.webp
excerpt: 'RK3568 audio et contrôle: I2S, UART, SPI, CAN et I2C — Circuits basés sur des sources, contraintes d''interface, limites de PCB et de validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568 audio et contrôle: I2S, UART, SPI, CAN et I2C

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §2.3.11; §2.3.13-2.3.17 · PDF 111–125.132–137**

## L'audio interne n'est pas un groupe de broches externes {#internal-audio-is-not-an-external-pin-group}

Sur quatre contrôleurs I2S, I2S0 se connecte en interne à HDMI2.0 TX et n'est pas muxed à l'IO externe. I2S1 fournit 8 TX + 8 RX avec I2S/PCM/TDM; I2S2 et I2S3 fournissent chacun 2 TX + 2 RX avec I2S/PCM. La source énumère 16–32 bits, jusqu'à 192kHz et l'opération maître/esclave, mais les modes de protocole sur un contrôleur sont mutuellement exclusifs. Décider les rôles de codec, MCLK/BCLK/LRCK, l'approvisionnement analogique et les niveaux IO ensemble.

## Sélectionner les groupes mux dans leur ensemble {#select-mux-groups-as-a-whole}

M0/M1/M2 sur UART, SPI et CAN décrivent des emplacements alternatifs d'une fonction, pas des ports indépendants : TX_M0 ne peut être jumelé avec RX_M1. La source compte 10 UART, quatre SPI généraux, trois CAN, six I2C et jusqu'à 16 canaux PWM. Ce sont des ressources de contrôleur, et non une garantie qu'un conseil les expose. GPIO suffixe _u/_d/_z signifie réinitialiser pull-up/pull-down/high-impedance; revoir réinitialiser et les états de démarrage périphérique.

## Câblage I2C, SPI et de bord à bord {#i2c-spi-and-board-to-board-wiring}

I2C0 est réservé par défaut au PICM. La traction recommandée SCL/SDA est de 2,2k-s, ajustée pour le chargement des autobus et attachée au rail d'OI correct. Évitez les conflits; HDMI DDC est dédié. General SPI utilise une résistance à l'horloge de référence 22. , et supporte 4/8/16-bit, maître/esclave et plein/demi duplex. Valider la résistance de série, TVS, mise à la terre et câble ensemble sur les liaisons de bord à bord; nus SoC IO n'est pas une interface industrielle au niveau du champ.

## Résoudre le libellé du taux CAN {#resolve-the-can-rate-wording}

Page 134 liste CAN 2.0B avec 1Mbps et 8Mbps sans séparer clairement les modes de protocole ou les phases de vitesse. Ceci n'établit pas de CAN classique à 8Mbps ou de CAN FD vérifié. Vérifiez la configuration de la MRT, du pilote de contrôleur, de l'émetteur et du bus. Pour la réception infrarouge PWM, vérifiez que le domaine d'IO sélectionné reste alimenté et peut réveiller le système en veille.

## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| I2S0 | HDMI interne |
| I2S1 | 8 TX + 8 RX |
| I2S2 / I2S3 | 2 TX + 2 RX chacun |
| I2C | ≤ 400Kbit/sec; 7-bit/10-bit |
| SPI | 4 / 8 / 16-bit; CLK 22 |

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![RK3568 audio et contrôle: I2S, UART, SPI, CAN et I2C — Guide matériel chinois, PDF 113](/assets/rk3568-hardware-series/rk3568-cn-p113.webp)](/assets/rk3568-hardware-series/rk3568-cn-p113.webp)

Guide matériel chinois · PDF 113

[![RK3568 audio et contrôle: I2S, UART, SPI, CAN et I2C — Guide matériel chinois, PDF 135](/assets/localized/figures/en/164ddfe070305ef1e7cb.webp)](/assets/localized/figures/en/164ddfe070305ef1e7cb.webp)

Guide du matériel chinois · PDF 135

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [RK3568 écran et caméras: VOP, MIPI, HDMI et puissance](/fr/articles/rk3568-display-camera-hardware/)
- [RK3568 Conception PCB: empilage, écoulement d'échappement et chemins de retour](/fr/articles/rk3568-pcb-stackup-return-path-design/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
