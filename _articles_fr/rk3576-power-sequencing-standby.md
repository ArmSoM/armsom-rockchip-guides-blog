---
title: 'Séquence de puissance et veille RK3576 : réinitialisation, rails et trajectoires de sillage retenus'
description: -La basse tension ne peut pas remplacer les exigences PHY individuelles. Cartez chaque dépendance ferroviaire, puis examinez le démarrage à froid, l'arrêt et chaque configuration de veille/éveil séparément.
excerpt: -La basse tension ne peut pas remplacer les exigences PHY individuelles. Cartez chaque dépendance ferroviaire, puis examinez le démarrage à froid, l'arrêt et chaque configuration de veille/éveil séparément.
translation_key: rk3576-power-sequencing-standby
slug: rk3576-power-sequencing-standby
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
image: /assets/rk3576-hardware-series/rk3576-en-p78.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# Séquence de puissance et veille RK3576 : réinitialisation, rails et trajectoires de sillage retenus

-La basse tension ne peut pas remplacer les exigences PHY individuelles. Cartez chaque dépendance ferroviaire, puis examinez le démarrage à froid, l'arrêt et chaque configuration de veille/éveil séparément.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.2.1; §2.2.4

## Exceptions de séquence et réinitialisation de la libération {#sequence-exceptions-and-reset-release}

Le DERPHY suit DVDD→CKE_VDDQ→VDDQ/CK_VDDQ; USB2 suit 0,75→1,8→3.3V, UFS et USB3/DP 0,85→1.8V. MIPIDCPHY a une séquence spéciale basse tension→1.8→1.2V, pas un ordre numérique ascendant. Relâchez RESET_L au moins 1ms après la stabilisation du dernier rail. Le guide suggère un délai pratique de 5–200ms, sous réserve des exigences externes du dispositif.

## Les rails maintenus dépendent de la source de sillage {#retained-rails-depend-on-the-wake-source}

Préservation minimale de la réserve DDRPHY_CKE_VDDQ, PMU_LOGIC_DVDD0V75, PMUIO0_VCC1V8 et PMUIO1_VCC, principalement en utilisant un sillage d'interruption PMUIO. USB HID sake nécessite également des fournitures d'oscillateur et de USB2 PHY. Les interruptions par VCCIO0–7 nécessitent les IO, LOGIC et LOGIC_MEM correspondants. La liste minimale des rails ne peut pas être appliquée à chaque produit.

## Essais de rétention et d'arrêt GPIO {#gpio-retention-and-shutdown-tests}

L'exemple Wi-Fi détend d'abord WIFI_REG_ON_H/BT_REG_ON_H haut et permet la rétention GPIO avant de supprimer les principales sources de logique/oscillateur, tout en conservant la puissance périphérique et l'IO. Il ne prouve pas qu'un BSP arbitraire implémente cela. Assert RESET_L avant l'arrêt. Conserver les différences GPIO3.3V–PMUIO0_1.8V et USB3.3V–USB1.8V dans les limites du guide -2V. Vérifiez l'alimentation en arrière des périphériques qui restent alimentés.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| Rail final à remettre en marche | ≥1ms | Référence pratique 5–200ms |
| Première étape d'arrêt | RESET_L = FAS | Puis supprimer les rails par domaine règles |
| Séquence du PMIC | RK806S-5 | Configuration fixe; pas RK806-2 |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de guide de conception · 2-54](/assets/rk3576-hardware-series/rk3576-en-p78.webp)](/assets/rk3576-hardware-series/rk3576-en-p78.webp)

Original anglais · PDF 78 · 2-54

[![RK3576 référence de conception-guide · 2-26 / 2-27](/assets/rk3576-hardware-series/rk3576-en-p58.webp)](/assets/rk3576-hardware-series/rk3576-en-p58.webp)

Original anglais · PDF 58 · 2-26 / 2-27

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
- [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
- [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
- [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)
