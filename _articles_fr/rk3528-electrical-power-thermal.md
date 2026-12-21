---
title: 'RK3528 guide électrique et thermique: fournitures, I/O et résistance thermique'
description: Séparer les limites de contrainte des conditions d'exploitation; préserver les conditions de TBD et d'essai pour les fournitures, USB, PLL et données thermiques.
excerpt: Séparer les limites de contrainte des conditions d'exploitation; préserver les conditions de TBD et d'essai pour les fournitures, USB, PLL et données thermiques.
translation_key: rk3528-electrical-power-thermal
slug: rk3528-electrical-power-thermal
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige1
tags:
- RK3528
- fiche technique
- conception matérielle
- ArmSoM
image: /assets/datasheet-series-20261110/rk3528-datasheet-p14.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Cet article utilise la révision de la fiche technique spécifiée. Les valeurs sont des spécifications du fournisseur, et non des mesures ArmSoM; aucune nouvelle validation matérielle n'a été effectuée. Vérifiez la révision de silicium, le schéma de carte, SDK/BSP, le noyau et les pilotes. Les explications et les tableaux modifiables aident à lire; consultez le PDF original pour connaître la spécification complète et les définitions de bits non développées ici.

**RK3528 · Rockchip RK3528 Fiche technique V1.0-20230522.pdf · PDF 23–28.**


[![RK3528 guide électrique et thermique: fournitures, I/O et résistance thermique](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)

* Figure originale en anglais, source PDF p. 14.*


## Limites de stress et points d'exploitation {#stress-limits-and-operating-points}

Les maxima absolus ne sont pas des valeurs de réglage. Les valeurs recommandées de Min/Typ/Max ne remplacent pas les tables de séquençage, d'analyse transitoire ou de fréquence/tension spécifiques au silicium. Mesurer à la puce pendant les transitions de démarrage, de ralenti et de charge, pas seulement à la sortie du régulateur.

## Fournitures et horloges recommandées {#recommended-supplies-and-clocks}


### PDF 23 {#pdf-23}


| Rail / horloge | Min. | Tapez | Max. | Unité |
|---|---|---|---|---|
| CPU_DVDD | 0.81 | 0.90 | TBD | V |
| GPU_DVDD | 0.81 | 0.90 | TBD | V |
| LOGIC_DVDD | 0.81 | 0.90 | 0.99 | V |
| PMU_LOGIC_DVDD | 0.81 | 0.90 | 0.99 | V |
| PMU_PLL_AVDD1V8 DDR_PLL_AVDD1V8 | 1.62 | 1.8 | TBD | V |
| VCCIOi(i=0~4) | 1.62 3.0 | 1.8 3.3 | 1.98 3.465 | V |
| PMUIO_VCC3V3 | 3.0 | 3.3 | 3.465 | V |
| HDMI_TX_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| USB20_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| USB20_AVDD3V3 | 3.0 | 3.3 | 3.6 | V |
| FEPHY_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| FEPHY_AVDD3V3 | 2.97 | 3.3 | 3.63 | V |
| OTP_VCC1V8 | 1.62 | 1.8 | 1.98 | V |
| VDAC_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| ACODEC_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |


### PDF 24 {#pdf-24}


| Rail / horloge | Min. | Tapez | Max. | Unité |
|---|---|---|---|---|
| PCIE20_USB30_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| SARADC_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| DDR3 / DDR_VDDQ | 1.425 | 1.5 | 1.575 | V |
| DDR3L / DDR_VDDQ | 1.283 | 1.35 | 1.417 | V |
| LPDDR3 / DDR_VDDQ | 1.14 | 1.2 | 1.3 | V |
| DDR4 / DDR_VDDQ | 1.14 | 1.2 | 1.3 | V |
| LPDDR4 / DDR_VDDQ | 1.06 | 1.1 | 1.17 | V |
| LPDDR4X / DDR_VDDQL | 0.54 | 0.6 | 0.66 | V |
| CPU | NA | NA | TBD | GHz |
| GPU | NA | NA | TBD | MHz |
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
| Tirs internes | 16 / 26 / 43 k. (Min/Typ/Max) |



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
| Déconnecter USB | 570 / 600 / 664 mV |
| USB scuuelch | 100 / NA / 150 mV |



## Limites de température et de refroidissement {#temperature-and-cooling-limits}

La résistance thermique est une simulation de fournisseur sur un PCB spécifié, et non une mesure ArmSoM. L'enclos, la zone en cuivre, le débit d'air, le dissipateur de chaleur et la distribution de l'énergie affectent l'élévation de la température. La plage de détection n'est pas la plage de fonctionnement ambiante.

| Article | Spécification / note de source |
|---|---|
| αJA / αJB / αJC | 22.8 / 9.3 / 6.87 °C/W |
| Modèle thermique | PCB 4 couches · 114.3 × 101.6 mm |
| Tj | Source requise en dessous de 125 °C |
| Ta | 0…80 °C |
| SARADC | 10 bits · ≤1 MS/s |
| TSADC | −40...125 °C · ±3 °C précision · résolution 0.6 °C |



## Problèmes de sources préservées {#preserved-source-issues}

De nombreuses maxima absolues RK3528, des tensions et fréquences maximales CPU/GPU et le maximum d'alimentation PLL restent à déterminer. Ne remplacez pas une autre valeur de chips. Le chapitre de caractéristiques donne une résolution de température 5 °C; la table électrique donne une précision 0.6 °C et ±3 °C. Le guidage thermique nécessite Tj sous 125 °C, tandis que la ligne de température de la température de la valeur absolue indique NA; confirmer ces différences avec le fournisseur.

Les DAC-93 dB SNR et −84 dB THD utilisent des conditions de source, y compris 1 kHz, 48 kHz et une charge de 600 ↓, pas une promesse pour chaque charge.

## Produits ArmSoM et limites d'application {#armsom-products-and-application-limits}

Sige1 est le point d'entrée du produit RK3528. Les capacités de puce ne signifient pas que chaque interface est exposée sur la carte; utilisez la documentation Sige1 pour les connecteurs, les tensions, les images et les assignations de broches.

- [Sige1](https://www.armsom.org/sige1) · [Docs](https://docs.armsom.org/armsom-sige1)

## Série de fiches techniques et PDF original {#datasheet-series-and-original-pdf}

- [RK3528 aperçu](/fr/articles/rk3528-datasheet-v10/)
- [Architecture RK3528 : mémoire, vidéo 4K et PHYs partagés](/fr/articles/rk3528-architecture-memory-media/)
- [Paquet et broches RK3528: toutes les assignations de 401 boules](/fr/articles/rk3528-package-pin-reference/)
- [RK3528 guide électrique et thermique: alimentation, I/O et résistance thermique](/fr/articles/rk3528-electrical-power-thermal/)
- [Télécharger le PDF complet original](/assets/datasheet-series-20261110/Rockchip-RK3528-Datasheet-V1.0-20230522.pdf)
