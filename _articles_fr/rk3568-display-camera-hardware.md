---
title: 'Affichage et caméras RK3568 : VOP, MIPI, HDMI et puissance'
description: 'Affichage et caméras RK3568 : VOP, MIPI, HDMI et puissance — Circuits basés sur la source, contraintes d''interface, limites PCB et validation.'
translation_key: rk3568-display-camera-hardware
slug: rk3568-display-camera-hardware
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
image: /assets/localized/figures/en/1d618f8653d54f5299b2.webp
excerpt: 'Affichage et caméras RK3568 : VOP, MIPI, HDMI et puissance — Circuits basés sur la source, contraintes d''interface, limites PCB et validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Affichage et caméras RK3568 : VOP, MIPI, HDMI et puissance

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §2.3.9-2.3.10; §3.2.25-3.2.26 · EN PCB §1.4, §1.7, §1.9-1.10, §1.16-1.18**

## Les contrôleurs d'affichage ne sont pas des comptes de connecteurs {#display-controllers-are-not-connector-counts}

La source VOP a trois ports de sortie alimentant les chemins HDMI2.0, MIPI DSI, LVDS, eDP, RGB et BT1120/656, sous réserve du multiplexage. HDMI2.0 est spécifié jusqu'à 4096×2160@60Hz. DSI TX0 est 1920×1080@60Hz et partage son PHY Combo avec LVDS TX, spécifié à 1280×800@60Hz. Vérifier le routage VOP et le BSP pour les sorties simultanées plutôt que d'ajouter tous les noms d'interface.

## Examiner les données de la caméra, les horloges et les rails comme un ensemble {#review-camera-data-clocks-and-rails-as-a-set}

Le CSI RX PHY à quatre voies prend en charge une ou deux liaisons à quatre voies; en mode fractionné, utiliser CLK0 et D[3:2] utiliser CLK1. Sélectionnez AVDD/DOVDD/DVDD, PWDN, reset, I2C et MCLK à partir de la feuille de données du capteur. La séquence illustrée 1.8V→1.2V→2.8V est une référence, non universelle. Deux capteurs avec des adresses I2C identiques nécessitent une gestion de conflit; le guide suggère des bus I2C séparés.

## Protection et contraintes à grande vitesse {#protection-and-high-speed-constraints}

HDMI TMDS ESD capacité parasitaire ≤0,4pF; d'autres signaux sont recommandés ≤1pF. REXT est de 1620, 1%. L'inadéquation intra-paire de PCB HDMI est <12mil et l'inadéquation horloge/paire de données <480mil. MIPI utilise <12mil dans les paires et <36mil données-à-horloge. Séparer les paires différentielles adjacentes avec les goupilles au sol aux connecteurs, avec des goupilles courtes à point d'essai près du connecteur. Inclure les éléments rétroéclairage, tactile et capteur dans la validation.

## VGA nécessite un pont {#vga-requires-a-bridge}

RK3568 ne fournit pas de VGA natif; la source utilise un pont externe tel que RTD2166. Une liste de fonctionnalités d'affichage n'est pas une preuve d'un port VGA natif. Suivez la conception de pont pour la puissance, la remise à zéro, HPD, 5V synchronisation, 75-termination vidéo et connecteur TVS. Par exemple, ne retirez pas occasionnellement la pin32 RTD2166 lors du portage du schéma.

## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| HDMI | 100-±10 %; intra <12mil; CLK/données <480mil |
| MIPI | 100-±10 %; intra <12mil; données/CLK <36mil |
| LVDS | 100-±10 %; intra < 20mil; données/CLK 60mil |
| eDP | 100±10%; intra <12mil; 100nF±20% |

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![Affichage et caméras RK3568: VOP, MIPI, HDMI et puissance — Guide matériel chinois, PDF 91](/assets/localized/figures/en/1d618f8653d54f5299b2.webp)](/assets/localized/figures/en/1d618f8653d54f5299b2.webp)

Guide du matériel chinois · PDF 91

[![Affichage et caméras RK3568: VOP, MIPI, HDMI et puissance — Guide matériel chinois, PDF 95](/assets/localized/figures/en/150a613d8cc7cc01aecc.webp)](/assets/localized/figures/en/150a613d8cc7cc01aecc.webp)

Guide du matériel chinois · PDF 95

[![Affichage et caméras RK3568: VOP, MIPI, HDMI et puissance — Guide matériel chinois, PDF 98](/assets/localized/figures/en/b32dbd3797614bf3b422.webp)](/assets/localized/figures/en/b32dbd3797614bf3b422.webp)

Guide matériel chinois · PDF 98

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [RK3568 Matériel Ethernet : double GMAC, RGMII et QSGMII](/fr/articles/rk3568-ethernet-rgmii-qsgmii-hardware/)
- [RK3568 audio et contrôle: I2S, UART, SPI, CAN et I2C](/fr/articles/rk3568-audio-control-interfaces-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
