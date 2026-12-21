---
title: 'RK3506 DDR, eMMC et FSPI: circuits et routage'
description: 'RK3506 DDR, eMMC et FSPI : circuits et routage. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.'
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3506-ddr-storage-hardware-design
slug: rk3506-ddr-storage-hardware-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/64993f05322c0f0d4cc5.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506 DDR, eMMC et FSPI: circuits et routage

Basé sur le guide de conception du matériel RK3506 V1.0 (2024-09), couvrant les catégories G2 et B/J. Vérifier les paquets, la mémoire, les rails et les broches par variante et les interfaces CM1/Forge1 par rapport à la documentation de la carte. Il s'agit d'un article de sujet d'ingénierie, pas d'une traduction page par page complète. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM. Valider le SDK/BSP, le noyau et le firmware.

**RK3506 Conception matérielle Guide_V1.0_20240904_CN.pdf** · §2.1.6–2.1.8; §3.3.9–3.3.12

## DDR interne et DDR externe {#internal-versus-external-ddr}

G2 intègre 128MB DDR3L, fourni de l'extérieur à 1.35V avec découplage local. B/J utilise une DDR2/DDR3/DDR3L externe sur un canal 16bit; la limite d'adresse 1GB documentée est une capacité de contrôleur, pas de mémoire CM1 ou Forge1. DDR_VDDQ typique est 1.5V pour DDR3, 1.35V pour DDR3L et 1.8V pour DDR2. Ne pas réordonner l'AC. Les swaps DQ sont autorisés au sein d'un groupe ou en tant que groupes complets, et non pas les remappements arbitraires. Laisser le contrôleur DDR_RZQ ouvert, mais connecter le DDR3/3L ZQ au sol à 240.100%. Gardez le contrôleur DDR_VDDQ et DRAM VDD/VDDQ alimentés pendant l'auto-réfrigérant.

## Placer les limites de DDR dans les règles PCB {#put-ddr-limits-into-the-pcb-rules}

Les tableaux DDR2/3/3L précisent 50±10% de différence à un seul bout et 100±10% de différence. Dans un octet, l'inadéquation DQ/DM-à-DQS est ≤50mil; adresse/contrôle-à-CLK ≤100mil; l'inadéquation DQS et CLK intra-pair ≤12mil; l'inadéquation DQS-à-CLK ≤450mil. Placez un retour au sol via à l'intérieur du centre d'un signal 25mil par le biais de couches changeantes, maintenez la continuité de référence et utilisez l'espacement de serpentine ≥3W. Un modèle de fournisseur doit aussi correspondre au dispositif de DDR et au firmware; sa qualification ne qualifie pas de nouveau tableau.

## Ne pas décrire cette eMMC comme étant une HS400 à huit bits {#do-not-describe-this-emmc-as-eight-bit-hs400}

Ici eMMC utilise SDMMC, spécification 4.51, largeur 1/4bit et DDR50. Ajouter les pull-ups recommandées de 10k.. sur D0 et CMD et 22... à la sortie de l'horloge SoC. La prise en charge des fils NOR/NAND, SDR et 1/2/4 par le FSPI sur VCCIO2. Réserve 10k. Assemblages sur D2/D3 et 22. Assemblage près du SoC sur CLK; flash d'alimentation du même domaine. Références des PCB: eMMC <3in, FSPI <4in, les deux 50-±10% un seul bout avec horloge/données d'inadéquation <100mil. Valider le démarrage à froid, la récupération, les lectures/écritures soutenues et la récupération de perte de puissance en fonction de la liste des appareils pour le SDK réel.

## Paramètres de routage DDR2 / DDR3 / DDR3L {#ddr2--ddr3--ddr3l-routing-parameters}

| Vérifier | Source requise |
| --- | --- |
| Impédance à une seule fin | 50Ω ±10% |
| Impédance différentielle | 100Ω ±10% |
| Dans l'octet : DQ / DM à DQS | ≤ 50mil |
| CS / ODT / CKE à CLK | ≤ 100mil |
| Autre adresse/contrôle à l'inadéquation CLK | ≤ 100mil |
| DQS_P / DQS_N; CLK_P / CLK_N Inter-pair | ≤ 12mil |
| DQS à CLK inadéquation | ≤ 450mil |
| Entre octets; DQ-à-octets | ≥2W |
| DQ-à-DQS et CLK-à-autres espaces | Recommandé ≥3W; 2W minimum |

Source: tableaux 3 à 17 et 3 à 18, PDF132-133. W est la largeur des traces. Certaines rubriques sources appellent interchangement de longueur -délay difference , tout en spécifiant mil; conserver l'unité de longueur plutôt que de la traiter comme du temps.

## Carte complète du signal de PHY RK3506B/J DDR {#complete-rk3506bj-ddr-phy-signal-map}

| Pin de paquet | DDR3 / DDR3L | DDR2 |
| --- | --- | --- |
| V23 | DDR3_A0 | DDR2_A3 |
| W20 | DDR3_A1 | DDR2_A4 |
| V22 | DDR3_A2 | DDR2_A7 |
| 1N13 | DDR3_A3 | DDR2_A1 |
| W18 | DDR3_A4 | DDR2_A2 |
| 1N14 | DDR3_A5 | DDR2_A5 |
| Y20 | DDR3_A6 | DDR2_A6 |
| T22 | DDR3_A7 | DDR2_A9 |
| Y21 | DDR3_A8 | DDR2_A8 |
| U22 | DDR3_A9 | DDR2_A12 |
| W17 | DDR3_A10 | DDR2_RASN |
| W22 | DDR3_A11 | DDR2_A11 |
| W23 | DDR3_A12 | DDR2_A0 |
| T23 | DDR3_A13 | DDR2_A13 |
| Y22 | DDR3_A14 | DDR2_A14 |
| Y17 | DDR3_A15 | DDR2_A15 |
| 1M9 | DDR3_WEN | DDR2_BA1 |
| 1N8 | DDR3_CASN | DDR2_BA0 |
| 1M8 | DDR3_RASN | DDR2_WEN |
| 1N12 | DDR3_BA0 | DDR2_A10 |
| Y18 | DDR3_BA1 | DDR2_CASN |
| 1N9 | DDR3_BA2 | DDR2_BA2 |
| W15 | DDR_CKE | DDR_CKE |
| 1M11 | DDR_CSN | DDR_CSN |
| 1N10 | DDR_ODT | DDR_ODT |
| 1M13 | DDR3_RESET | -- |
| Y14 | DDR_CLKP | DDR_CLKP |
| W14 | DDR_CLKN | DDR_CLKN |
| Y13 | DDR_DQ0 | DDR_DQ0 |
| Y12 | DDR_DQ1 | DDR_DQ1 |
| Y11 | DDR_DQ2 | DDR_DQ2 |
| 1M6 | DDR_DQ3 | DDR_DQ3 |
| 1M5 | DDR_DQ4 | DDR_DQ4 |
| 1N6 | DDR_DQ5 | DDR_DQ5 |
| W9 | DDR_DQ6 | DDR_DQ6 |
| 1N5 | DDR_DQ7 | DDR_DQ7 |
| 1N4 | DDR_DM0 | DDR_DM0 |
| Y10 | DDR_DQS0P | DDR_DQS0P |
| W10 | DDR_DQS0N | DDR_DQS0N |
| Y7 | DDR_DQ8 | DDR_DQ8 |
| W7 | DDR_DQ9 | DDR_DQ9 |
| Y6 | DDR_DQ10 | DDR_DQ10 |
| Y3 | DDR_DQ11 | DDR_DQ11 |
| W6 | DDR_DQ12 | DDR_DQ12 |
| Y2 | DDR_DQ13 | DDR_DQ13 |
| 1N1 | DDR_DQ14 | DDR_DQ14 |
| 1N2 | DDR_DQ15 | DDR_DQ15 |
| 1M4 | DDR_DM1 | DDR_DM1 |
| Y4 | DDR_DQS1P | DDR_DQS1P |
| W4 | DDR_DQS1N | DDR_DQS1N |

Source: tableau 2-4, PDF28-30. Les orthographes de broches comme `1N13` et `1M9` sont conservés exactement; vérifier l'emballage officiel de B/J PinOut avant la fabrication de PCB plutôt que d'enlever un caractère de tête. Les signaux d'adresse/de commande CA ne peuvent pas être échangés. DQ peut être échangé au sein d'un groupe ou en tant que groupe entier, sous réserve de la configuration de référence et d'initialisation. Laisser `DDR_RZQ` ouvert; connecter le DDR3/DDR3L périphérique ZQ à la terre jusqu'à 240. La rétention automatique nécessite à la fois le contrôleur `DDR_VDDQ` et l'appareil `VDD/VDDQ` pour rester alimenté. Ce tableau ne décrit pas les broches de DDR externes sur G2 ni ne prouve que CM1/Forge1 expose ces signaux.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![RK3506 DDR, eMMC et FSPI : circuits et routage · PDF 28](/assets/localized/figures/en/64993f05322c0f0d4cc5.webp)](/assets/localized/figures/en/64993f05322c0f0d4cc5.webp)

PDF 28

[![RK3506 DDR, eMMC et FSPI : circuits et routage · PDF 30](/assets/localized/figures/en/f7080a0d32f506552ed1.webp)](/assets/localized/figures/en/f7080a0d32f506552ed1.webp)

PDF 30

[![RK3506 DDR, eMMC et FSPI : circuits et routage · PDF 32](/assets/localized/figures/en/07f73b678aebefd2aa07.webp)](/assets/localized/figures/en/07f73b678aebefd2aa07.webp)

PDF 32

[![RK3506 DDR, eMMC et FSPI : circuits et routage · PDF 34](/assets/localized/figures/en/1e8bd6999aa07ed02d22.webp)](/assets/localized/figures/en/1e8bd6999aa07ed02d22.webp)

PDF 34

[![RK3506 DDR, eMMC et FSPI : circuits et routage · PDF 130](/assets/localized/figures/en/a8e251b7e372be2fb891.webp)](/assets/localized/figures/en/a8e251b7e372be2fb891.webp)

PDF 130

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1) · [CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1) · [Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3506-hardware-design-series/)
- [Système minimal RK3506 : horloges, réinitialisation et récupération](/fr/articles/rk3506-clock-boot-reset-design/)
- [Domaines de puissance RK3506: limites G2, B/J et porteuse](/fr/articles/rk3506-power-domains-design/)
- [Display RK3506, USB et RM_IO allouement](/fr/articles/rk3506-display-usb-io-design/)
- [RK3506 conception audio: SAI, PDM, ASRC et DSM](/fr/articles/rk3506-audio-hardware-design/)
- [Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes](/fr/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 examen thermique, ESD et de production](/fr/articles/rk3506-thermal-esd-production-design/)
