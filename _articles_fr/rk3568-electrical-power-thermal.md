---
title: 'RK3568 guide électrique et thermique: fournitures, I/O et résistance thermique'
description: Séparer les limites de contrainte des conditions d'exploitation; préserver les conditions de TBD et d'essai pour les fournitures, USB, PLL et données thermiques.
excerpt: Séparer les limites de contrainte des conditions d'exploitation; préserver les conditions de TBD et d'essai pour les fournitures, USB, PLL et données thermiques.
translation_key: rk3568-electrical-power-thermal
slug: rk3568-electrical-power-thermal
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige3
tags:
- RK3568
- fiche technique
- conception matérielle
- ArmSoM
image: /assets/datasheet-series-20261110/rk3568-datasheet-p19.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Cet article utilise la révision de la fiche technique spécifiée. Les valeurs sont des spécifications du fournisseur, et non des mesures ArmSoM; aucune nouvelle validation matérielle n'a été effectuée. Vérifiez la révision de silicium, le schéma de carte, SDK/BSP, le noyau et les pilotes. Les explications et les tableaux modifiables aident à lire; consultez le PDF original pour connaître la spécification complète et les définitions de bits non développées ici.

**RK3568 · Rockchip RK3568 Fiche technique V1.2-20210601.pdf · PDF 54–62.**


[![RK3568 guide électrique et thermique: fournitures, I/O et résistance thermique](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

* Figure originale en anglais, source PDF p. 19.*


## Limites de stress et points d'exploitation {#stress-limits-and-operating-points}

Les maxima absolus ne sont pas des valeurs de réglage. Les valeurs recommandées de Min/Typ/Max ne remplacent pas les tables de séquençage, d'analyse transitoire ou de fréquence/tension spécifiques au silicium. Mesurer à la puce pendant les transitions de démarrage, de ralenti et de charge, pas seulement à la sortie du régulateur.

## Fournitures et horloges recommandées {#recommended-supplies-and-clocks}


### PDF 55 {#pdf-55}


| Rail / horloge | Min. | Tapez | Max. | Unité |
|---|---|---|---|---|
| VDD_CPU | 0.8 | 0.9 | 1.2 | V |
| VDD_GPU | 0.8 | 0.9 | 1.1 | V |
| VDD_NPU | 0.8 | 0.9 | 1.1 | V |
| VDD_LOGIC | 0.81 | 0.9 | 0.99 | V |
| PMU_VDD_LOGIC_0V9 | 0.81 | 0.9 | 0.99 | V |
| PMUIO1 | 2.97 | 3.3 | 3.63 | V |
| VCCIO1,VCCIO2, VCCIO3, VCCIO4VCCIO5, VCCIO6, VCCIO7, PMUIO2 | 2.97 1.62 | 3.3 1.8 | 3.63 1.98 | V |
| DDR3 / DDRPHY_VDDQ/DDRPHY_VDDQL | 1.425 | 1.5 | 1.575 | V |
| DDR3L / DDRPHY_VDDQ/DDRPHY_VDDQL | 1.283 | 1.35 | 1.417 | V |
| LPDDR3 / DDRPHY_VDDQ/DDRPHY_VDDQL | 0.994 | 1.2 | 1.3 | V |
| DDR4 / DDRPHY_VDDQ/DDRPHY_VDDQL | 0.994 | 1.2 | 1.3 | V |
| LPDDR4 / DDRPHY_VDDQ/DDRPHY_VDDQL | 1.0 | 1.1 | 1.21 | V |
| LPDDR4X / DDRPHY_VDDQ | 1.0 | 1.1 | 1.21 | V |
| LPDDR4X / DDRPHY_VDDQL | 0.54 | 0.6 | 0.66 | V |
| PMUPLL_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| PMUPLL_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| SYSPLL_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| SYSPLL_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| USB2_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| USB2_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| USB2_AVDD_3V3 | 2.97 | 3.3 | 3.63 | V |
| USB3_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| USB3_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| USB3_AVDD_3V3 | 2.97 | 3.3 | 3.63 | V |
| MULTI_PHY_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| MULTI_PHY_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| PCIE30_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| PCIE30_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI_CSI_RX_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| MIPI_CSI_RX_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI_DSI_TX0/LVDS_TX0_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| MIPI_DSI_TX0/LVDS_TX0_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI_DSI_TX1_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| MIPI_DSI_TX1_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| EDP/DP_TX_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| EDP/DP_TX_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| HDMI_TX_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| HDMI_TX_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| SARADC_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |


### Les données sont disponibles dans le format PDF 56 {#pdf-56}


| Rail / horloge | Min. | Tapez | Max. | Unité |
|---|---|---|---|---|
| OTP_VCC_1V8 | 1.62 | 1.8 | 1.98 | V |
| OSC | NA | 24 | NA | MHz |
| CPU | NA | NA | TBD | GHz |
| GPU | NA | NA | TBD | MHz |
| NPU | NA | NA | 1.0 | GHz |
| TA | 0 | NA | 80 | ℃ |



## Niveaux GPIO et résistances internes {#gpio-levels-and-internal-resistors}



| Article | Spécification / note de source |
|---|---|
| 3.3 V I/O: VIL | −0.3…0.8 V |
| 3.3 V I/O: VIH | 2.0...VDDO+0.3 V |
| 3.3 V I/O: VOL | −0.3…0.4 V |
| 3.3 V I/O: VOH | 2.4...VDDO+0.3 V |
| 1.8 V I/O: VIL max | 0,35 × VDDO |
| 1.8 V I/O: VIH min | 0.65 × VDDO |
| 1.8 V I/O: VOH min | 1.4 V |
| Tirs internes | 16 / NA / 43 k. (min./typ/max.) |



## Paramètres PLL et USB {#pll-and-usb-parameters}



| Article | Spécification / note de source |
|---|---|
| PLL entier: Fin / Fvco / Fout | 10–800 / 475–1900 / 9–1900 MHz |
| PLV entier: serrure | 1000 typ / 1500 cycles d'entrée-horloge max |
| LVL fractionnel: Fin / Fvco / Fout | 1–1200 / 950–3800 / 19–3800 MHz |
| PLL fractionnel: serrure | 250 typ / 500 cycles d'entrée-horloge max |
| Résistance à la sortie USB | 40.5 / 45 / 49.5 Ω |
| Haute USB HS | 360 / 400 / 440 mV |
| USB HS faible | −40 / 0 / 40 mV |
| Déconnecter USB | 570 / 590 / 625 mV |
| USB scuuelch | 100 / 112 / 150 mV |



## Limites de température et de refroidissement {#temperature-and-cooling-limits}

La résistance thermique est une simulation de fournisseur sur un PCB spécifié, et non une mesure ArmSoM. L'enclos, la zone en cuivre, le débit d'air, le dissipateur de chaleur et la distribution de l'énergie affectent l'élévation de la température. La plage de détection n'est pas la plage de fonctionnement ambiante.

| Article | Spécification / note de source |
|---|---|
| αJA / αJB / αJC | 15.925 / 10.813 / 0.487 °C/W |
| Modèle thermique | PCB 4 couches · 114.3 × 101.6 mm · 1.6 mm · ambiant 25 °C |
| Tj | Source requise en dessous de 125 °C |
| Ta | 0…80 °C |
| SARADC | 10 bits · ≤1 MS/s |
| TSADC | −20...120 °C; table électrique: ±5 °C résolution |



## Problèmes de sources préservées {#preserved-source-issues}

RK3568 maxima absolue/recommandée diffèrent: CPU 1.25/1.2 V; GPU/NPU 1.2/1.1 V. Les maxima de fréquence CPU/GPU restent à déterminer; les listes NPU peuvent atteindre 1 GHz. La source LPDDR3/DDR4 minimum est 0.994 V, conservée plutôt que changée silencieusement en 1.14 V. Une entrée de 80 à 120 ↓ Multi-PHY utilise un libellé de désaccentuation; vérifier le nom et l'unité par rapport à la spécification PHY.

Ne pas copier RK3528 USB déconnecter ou scuuelch seuils. La fuite DDR est soumise à un test 125 °C et ne peut pas définir directement les bilans de puissance à température ambiante.

## Produits ArmSoM et limites d'application {#armsom-products-and-application-limits}

Sige3 utilise RK3568B2. Cet article se réfère à la fiche technique générale RK3568 V1.2 et ne remplace pas la vérification de la variante de commande B2, de la révision de carte et des interfaces exposées.

- [Sige3](https://www.armsom.org/sige3) · [Docs](https://docs.armsom.org/armsom-sige3)

## Série de fiches techniques et PDF original {#datasheet-series-and-original-pdf}

- [RK3568 aperçu](/fr/articles/rk3568-datasheet-v12/)
- [Paquet et broches RK3568: toutes les 636 assignations de boules](/fr/articles/rk3568-package-pin-reference/)
- [Architecture RK3568 : DDR, affichages et PHYs partagés](/fr/articles/rk3568-architecture-phy-resource-planning/)
- [RK3568 guide électrique et thermique: alimentation, I/O et résistance thermique](/fr/articles/rk3568-electrical-power-thermal/)
- [Télécharger le PDF complet original](/assets/datasheet-series-20261110/Rockchip-RK3568-Datasheet-V1.2-20210601.pdf)
