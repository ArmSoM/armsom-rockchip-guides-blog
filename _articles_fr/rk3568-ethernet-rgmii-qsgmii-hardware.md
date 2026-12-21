---
title: 'Matériel Ethernet RK3568 : double GMAC, RGMII et QSGMII'
description: 'RK3568 Matériel Ethernet: double GMAC, RGMII et QSGMII — Circuits basés sur des sources, contraintes d''interface, limites PCB et validation.'
translation_key: rk3568-ethernet-rgmii-qsgmii-hardware
slug: rk3568-ethernet-rgmii-qsgmii-hardware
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
image: /assets/localized/figures/en/e0e01aac2112038d5d2f.webp
excerpt: 'RK3568 Matériel Ethernet: double GMAC, RGMII et QSGMII — Circuits basés sur des sources, contraintes d''interface, limites PCB et validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Matériel Ethernet RK3568 : double GMAC, RGMII et QSGMII

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §2.3.6; §2.3.12; §3.2.22 · EN PCB §1.8; §1.19**

## Séparer les MAC, les PHY et les modes d'interface {#separate-macs-phys-and-interface-modes}

RK3568 possède deux GMAC : RGMII prend en charge 10/100/1000Mbps, RMII 10/100Mbps. QSGMII peut transporter quatre ports dans le protocole, mais cette puce n'a que deux MAC, donc le guide le limite explicitement à deux ports Ethernet. La série QSGMII/SGMII partage les ressources de MAC avec la base de données RGMII/RMII, et son PCS choisit soit MULTI_PHY1 ou MULTI_PHY2, pas les deux.

## L'exemple RTL8211F n'est pas universel {#the-rtl8211f-example-is-not-universal}

Dans l'exemple source, RTL8211F/FI réinitialise est 3.3V-seulement avec 100nF à proximité. RSET est de 2,49k. Un PHY différent a besoin d'un nouvel examen de la remise, rails, straps, horloge, retard interne et robinets du centre du transformateur. Vérifiez l'orientation de la broche vers le haut/vers le bas de l'onglet RJ45 contre l'empreinte, et pas seulement son contour.

## Vérifier le timing avec l'isolement {#check-timing-together-with-isolation}

Correspondez aux données RGMII TX/facile à celles de TXCLK et RX/valable à celles de RXCLK séparément. Le guide anglais des PCB spécifie <120mil inadéquation, <5in longueur et 50-±10% impédance à un seul bout; TX et RX ne sont pas un groupe correspondant. QSGMII/SGMII utilise 100±10%, la paire intra-minute <12mil, la longueur <6in et la référence 100nF±20% couplage. Examiner les sorties des transformateurs, l'isolement et les chemins de retour des surtensions. Les exemples de protection ne sont pas des résultats de certification du système.

## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| GMAC | 2 |
| QSGMII / SGMII | 5Gbps / 1.25Gbps |
| RGMII | 50-±10 %; <120mil; <5in |
| RTL8211F/FI RSET | 2.49kΩ ±1% |
| MDIO | Décollage de 1,5 à 1,8 k |

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![Matériel Ethernet RK3568: double GMAC, RGMII et QSGMII — Guide matériel chinois, PDF 82](/assets/localized/figures/en/e0e01aac2112038d5d2f.webp)](/assets/localized/figures/en/e0e01aac2112038d5d2f.webp)

Guide du matériel chinois · PDF 82

[![RK3568 Matériel Ethernet: double GMAC, RGMII et QSGMII — Guide matériel chinois, PDF 126](/assets/localized/figures/en/8987acd50c866165f594.webp)](/assets/localized/figures/en/8987acd50c866165f594.webp)

Guide matériel chinois · PDF 126

[![RK3568 Matériel Ethernet: double GMAC, RGMII et QSGMII — Guide matériel chinois, PDF 187](/assets/localized/figures/en/5ebb7808f93295d98311.webp)](/assets/localized/figures/en/5ebb7808f93295d98311.webp)

Guide du matériel chinois · PDF 187

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [Dilatation haute vitesse RK3568: USB, SATA, Muxing PCIe et horloges](/fr/articles/rk3568-usb-sata-pcie-hardware/)
- [RK3568 écran et caméras: VOP, MIPI, HDMI et puissance](/fr/articles/rk3568-display-camera-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
