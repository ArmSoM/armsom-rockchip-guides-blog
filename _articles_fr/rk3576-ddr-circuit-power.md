---
title: 'Circuits et puissance de DDR RK3576: LPDDR4, LPDDR4X et LPDDR5'
description: La compatibilité avec le DDR implique plus que le paquet. Correspondance avec les fournitures de mémoire et de PHY, ZQ, les attributions de signal, de veille et de micrologiciel. Le tableau conserve les valeurs typiques de la source et sépare DRAM de PHY, ce qui empêche la confusion entre LPDDR4 , 1.1V et 0.61V.
excerpt: La compatibilité avec le DDR implique plus que le paquet. Correspondance avec les fournitures de mémoire et de PHY, ZQ, les attributions de signal, de veille et de micrologiciel. Le tableau conserve les valeurs typiques de la source et sépare DRAM de PHY, ce qui empêche la confusion entre LPDDR4 , 1.1V et 0.61V.
translation_key: rk3576-ddr-circuit-power
slug: rk3576-ddr-circuit-power
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- conception matérielle
- CM5
- Sige5
image: /assets/rk3576-hardware-series/rk3576-en-p36.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# Circuits et puissance de DDR RK3576: LPDDR4, LPDDR4X et LPDDR5

La compatibilité avec le DDR implique plus que le paquet. Correspondance avec les fournitures de mémoire et de PHY, ZQ, les attributions de signal, de veille et de micrologiciel. Le tableau conserve les valeurs typiques de la source et sépare DRAM de PHY, ce qui empêche la confusion entre LPDDR4 , 1.1V et 0.61V.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.7

## Limites d'interface et de capacité {#interface-and-capacity-boundaries}

RK3576 prend en charge LPDDR4/4X/5 avec deux canaux 16 bits, totalisant 32 bits. Jusqu'à 8GB par canal et 16GB total décrivent l'adresse SoC, pas tous les CM5 ou Sige5 SKU. Ne pas échanger arbitrairement DQ/CA; examiner les broches par rapport au modèle et au tableau 2-4. LPDDR5 introduit WCK à 2× ou 4× CK; LPDDR4 CKE et d'autres missions ne peuvent pas être simplement réutilisés.

## Séparateurs ZQ et PMIC {#zq-and-pmic-dividers}

PHY ZQ utilise 240-, 1% à DDRPHY_VDDQ_S0. LPDDR4X/5 se connecte à ce domaine, tandis que LPDDR4 ZQ se connecte à VDD2_DDR_S3. LPDDR4/4X ODT_CA se connecte à VDD2_DDR_S3. Après avoir sélectionné la mémoire, vérifiez les diviseurs à RK806S-5 FB6 (Pin31) pour VDDQ_DDR_S0 et FB9 (Pin66) pour VDD2_DDR_S3. Les valeurs typiques ne remplacent pas les tolérances à la mémoire ni les exigences de séquençage.

## Options en matière de population et disponibilité {#population-options-and-standby}

Dans RK3576_Template_LP4XD200P132SD6_24X34_2133MHz, LPDDR4 utilise la puissance basse et la puissance basse, le Q3800/Q3801/R3810/R3811/C3845 et omet R3805/R3807; l'option alternative LPDDR4 utilise R3805. LPDDR4X utilise R3807 et omet le circuit de la boîte verte correspondante. Ces références appartiennent seulement à ce modèle, et non aux modifications arbitraires apportées par la carte porteuse CM5. Conserver DDRPHY_CKE_VDDQ en attente et vérifier chaque rail contre la mémoire de la séquence JEDEC.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| DRAM VDD1 | 1.8 / 1.8 / 1.8V | Commandez tout au long de la commande: LPDDR4 / 4X / 5 |
| DRAM VDD2/VDD2H | 1.1 / 1.1 / 1.05V | LPDDR5 utilise en outre VDD2L=0.9V |
| DRAM VDDQ | 1.1 / 0.61 / 0.51V | Ne pas confondre avec les rails PHY |
| PHY VDDQ/CK_VDDQ | 0.61 / 0.61 / 0.51V | Typique |
| PHY CKE_VDDQ | 1.1 / 1.1 / 1.05V | Conserver en attente |
| PHY DVDD / PLL_DVDD | 0.75–0.85V | PLL_AVDD1V8=1.8V |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de conception-guide · 2-13](/assets/rk3576-hardware-series/rk3576-en-p36.webp)](/assets/rk3576-hardware-series/rk3576-en-p36.webp)

Original anglais · PDF 36 · 2-13

[![RK3576 référence de guide de conception · 2-15](/assets/rk3576-hardware-series/rk3576-en-p37.webp)](/assets/rk3576-hardware-series/rk3576-en-p37.webp)

Original anglais · PDF 37 · 2-15

## Produits ArmSoM et trajectoire de développement {#armsom-products-and-development-path}

CM5 apporte le calcul intégré à un support personnalisé; Sige5 prend en charge l'évaluation initiale Linux et périphérique. La capacité d'interface SoC ne signifie pas que les deux produits l'exposent. Vérifiez les connecteurs, la révision du tableau et l'image du système avant d'acheter ou de mettre en page.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Ordre de lecture des séries {#series-reading-order}

- [Série de conception matérielle RK3576: du système minimum au DDR et à l'USB](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 système minimum : de l'examen schématique au premier démarrage répétable](/fr/articles/rk3576-hardware-bringup/)
- [RK3576 horloges de conception: 24MHz cristal, 32kHz horloges de garde et périphériques](/fr/articles/rk3576-clock-circuit-design/)
- [Conception de réinitialisation RK3576 : NPOR, RK806S-5, chien de garde et arrêt thermique](/fr/articles/rk3576-reset-watchdog-design/)
- [RK3576 conception de démarrage et de débogage : straps, Maskrom, UART et JTAG](/fr/articles/rk3576-boot-debug-design/)
- [RK3576 rails et découplage : planification des approvisionnements CPU, GPU, NPU et LOGIC](/fr/articles/rk3576-power-domain-design/)
- [RK3576 et RK806S-5 : sélection PMIC, broches de contrôle et retour](/fr/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
- [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
- [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)
