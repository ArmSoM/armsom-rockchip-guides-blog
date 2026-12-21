---
title: 'RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB'
description: 'RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-ddr-circuit-routing
slug: rk3528-rk3528a-ddr-circuit-routing
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige1
tags:
- RK3528
- RK3528A
- conception matérielle
image: /assets/localized/figures/en/dba7dcbb4eafdc1fdb96.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**§2.1.6; §3.3.3; PDF 23–32, 127–141**

## Geler la topologie lors de la sélection de la mémoire {#freeze-the-topology-when-selecting-memory}

Le contrôleur prend en charge DDR3/DDR3L/LPDDR3/DDR4/LPDDR4/LPDDR4X, un bus agrégé 32bits, deux rangs et jusqu'à l'adresse 4GB. Deux moitiés 16bit forment un canal 32bit; la source mentionne des arrangements asymétriques 1GB+2GB. Quatre appareils DDR3/DDR4 utilisent la topologie T pour le DQ et le Fly-by+T hybride pour l'AC; deux appareils 16 bits utilisent le DQ point à point et le Fly-by CA. Un seul appareil LPDDR utilise son modèle de point à point correspondant. Les changements de capacité ou de nombre de paquets affectent la topologie, l'interruption et la formation, et non seulement le BOM.

## Ne pas importer de règles d'échange et de ZQ d'un autre SoC {#do-not-import-swapping-and-zq-rules-from-another-soc}

DDR3/DDR3L/DDR4 permet des swaps à octet entier et des swaps DQ dans un octet, mais pas des swaps CA; les modèles compatibles 16bit et 16/32bit nécessitent le modèle de fournisseur. LPDDR3 D0–D7 et leurs associations DQS/DM doivent rester fixes; d'autres octets suivent les règles de swap énoncées. LPDDR4/4X ne permet ni les swaps DQ ni CA. SoC DDR_RZQ est 120-001, 1%: pour la terre pour DDR3/3L/4-LPDDR3 et DDRPHY_VDDQ pour LPDDR4/4X. Le dispositif mémoire ZQ utilise 240-, 1%, connecté au sol, VCC_DDR ou VCC0V6_DDR selon le type d'appareil.

## Règles de rail et d'appariement séparées par type de mémoire {#separate-rail-and-matching-rules-by-memory-type}

LPDDR4 utilise 1.1V pour DDRPHY_VDDQ et VDDQL; LPDDR4X utilise 1.1V/0.6V. Les résistances de référence R3004 et R3012 sont des options de population mutuellement exclusives. DDR3/DDR3L utilise 1.5V/1.35V, DDR4 1.2V. Pour LPDDR3, la source indique le nom nominal de 1.2V et un paramètre de compatibilité réel de 1.25V; vérifiez les limites de l'appareil sélectionnées. Le tableau LPDDR4X PCB spécifie 50-end et 100-end différentiel, à la fois ±10%; DQ/DM-to-DQS dans un octet ≤600mil, intra-DQS et intra-CLK ≤12mil, et DQS-to-CLK ≤1700mil. D'autres types de mémoire ont des tables séparées.

## Paramètres de référence {#reference-parameters}

| Article | Valeur de la source |
| --- | --- |
| Bus global / adresse | 32bit / 4GB |
| SoC RZQ | 120Ω ±1% |
| Appareil mémoire ZQ | 240Ω ±1% |
| LPDDR4X VDDQ / VDDQL | 1.1V / 0.6V |

## Cartographie complète des signaux de PHY DDR {#complete-ddr-phy-signal-mapping}

Les pages PDF 24–26 contiennent 74 lignes, identiques entre les deux tableaux sources extraits. Les identifiants sont conservés, y compris les caractères de source apparente `DDR33_A15` et `DDR33_ODT1`; résolvez-les contre PinOut/TRM plutôt que de créer de nouveaux noms nets. `------` signifie que la source ne fournit aucune cartographie. Le tableau ne remplace pas les restrictions d'enclenchement des signaux ci-dessus.

| DDRPHY | DDR4 | LPDDR4 / LPDDR4X | DDR3 | LPDDR3 |
| --- | --- | --- | --- | --- |
| DDRPHY_A_DQ0 | DDR4_DQL6_A | LPDDR4_DQ0_A | DDR3_D4 | LPDDR3_D0 |
| DDRPHY_A_DQ1 | DDR4_DQL2_A | LPDDR4_DQ1_A | DDR3_D0 | LPDDR3_D1 |
| DDRPHY_A_DQ2 | DDR4_DQL0_A | LPDDR4_DQ2_A | DDR3_D2 | LPDDR3_D2 |
| DDRPHY_A_DQ3 | DDR4_DQL1_A | LPDDR4_DQ3_A | DDR3_D1 | LPDDR3_D3 |
| DDRPHY_A_DQ4 | DDR4_DQL4_A | LPDDR4_DQ4_A | DDR3_D6 | LPDDR3_D4 |
| DDRPHY_A_DQ5 | DDR4_DQL5_A | LPDDR4_DQ5_A | DDR3_D7 | LPDDR3_D5 |
| DDRPHY_A_DQ6 | DDR4_DQL7_A | LPDDR4_DQ6_A | DDR3_D5 | LPDDR3_D6 |
| DDRPHY_A_DQ7 | DDR4_DQL3_A | LPDDR4_DQ7_A | DDR3_D3 | LPDDR3_D7 |
| DDRPHY_A_DM0 | DDR4_DML_A | LPDDR4_DM0_A | DDR3_DM0 | LPDDR3_DM0 |
| DDRPHY_A_DQS0 | DDR4_DQSL_P_A | LPDDR4_DQS0P_A | DDR3_DQS0P | LPDDR3_DQS0P |
| DDRPHY_A_DQSB0 | DDR4_DQSL_N_A | LPDDR4_DQS0N_A | DDR3_DQS0N | LPDDR3_DQS0N |
| DDRPHY_A_DQ8 | DDR4_DQU1_A | LPDDR4_DQ8_A | DDR3_D12 | LPDDR3_D19 |
| DDRPHY_A_DQ9 | DDR4_DQU5_A | LPDDR4_DQ9_A | DDR3_D14 | LPDDR3_D16 |
| DDRPHY_A_DQ10 | DDR4_DQU0_A | LPDDR4_DQ10_A | DDR3_D15 | LPDDR3_D21 |
| DDRPHY_A_DQ11 | DDR4_DQU2_A | LPDDR4_DQ11_A | DDR3_D9 | LPDDR3_D17 |
| DDRPHY_A_DQ12 | DDR4_DQU7_A | LPDDR4_DQ12_A | DDR3_D10 | LPDDR3_D20 |
| DDRPHY_A_DQ13 | DDR4_DQU3_A | LPDDR4_DQ13_A | DDR3_D8 | LPDDR3_D23 |
| DDRPHY_A_DQ14 | DDR4_DQU4_A | LPDDR4_DQ14_A | DDR3_D13 | LPDDR3_D22 |
| DDRPHY_A_DQ15 | DDR4_DQU6_A | LPDDR4_DQ15_A | DDR3_D11 | LPDDR3_D18 |
| DDRPHY_A_DM1 | DDR4_DMU_A | LPDDR4_DM1_A | DDR3_DM1 | LPDDR3_DM2 |
| DDRPHY_A_DQS1 | DDR4_DQSU_P_A | LPDDR4_DQS1P_A | DDR3_DQS1P | LPDDR3_DQS2P |
| DDRPHY_A_DQSB1 | DDR4_DQSU_N_A | LPDDR4_DQS1N_A | DDR3_DQS1N | LPDDR3_DQS2N |
| DDRPHY_B_DQ0 | DDR4_DQU4_B | LPDDR4_DQ0_B | DDR3_D29 | LPDDR3_D14 |
| DDRPHY_B_DQ1 | DDR4_DQU0_B | LPDDR4_DQ1_B | DDR3_D31 | LPDDR3_D12 |
| DDRPHY_B_DQ2 | DDR4_DQU1_B | LPDDR4_DQ2_B | DDR3_D28 | LPDDR3_D13 |
| DDRPHY_B_DQ3 | DDR4_DQU5_B | LPDDR4_DQ3_B | DDR3_D30 | LPDDR3_D8 |
| DDRPHY_B_DQ4 | DDR4_DQU7_B | LPDDR4_DQ4_B | DDR3_D26 | LPDDR3_D9 |
| DDRPHY_B_DQ5 | DDR4_DQU3_B | LPDDR4_DQ5_B | DDR3_D24 | LPDDR3_D15 |
| DDRPHY_B_DQ6 | DDR4_DQU6_B | LPDDR4_DQ6_B | DDR3_D27 | LPDDR3_D10 |
| DDRPHY_B_DQ7 | DDR4_DQU2_B | LPDDR4_DQ7_B | DDR3_D25 | LPDDR3_D11 |
| DDRPHY_B_DM0 | DDR4_DMU_B | LPDDR4_DM0_B | DDR3_DM3 | LPDDR3_DM1 |
| DDRPHY_B_DQS0 | DDR4_DQSU_P_B | LPDDR4_DQS0P_B | DDR3_DQS3P | LPDDR3_DQS1P |
| DDRPHY_B_DQSB0 | DDR4_DQSU_N_B | LPDDR4_DQS0N_B | DDR3_DQS3N | LPDDR3_DQS1N |
| DDRPHY_B_DQ8 | DDR4_DQL1_B | LPDDR4_DQ8_B | DDR3_D17 | LPDDR3_D27 |
| DDRPHY_B_DQ9 | DDR4_DQL3_B | LPDDR4_DQ9_B | DDR3_D19 | LPDDR3_D26 |
| DDRPHY_B_DQ10 | DDR4_DQL4_B | LPDDR4_DQ10_B | DDR3_D18 | LPDDR3_D30 |
| DDRPHY_B_DQ11 | DDR4_DQL6_B | LPDDR4_DQ11_B | DDR3_D22 | LPDDR3_D31 |
| DDRPHY_B_DQ12 | DDR4_DQL0_B | LPDDR4_DQ12_B | DDR3_D16 | LPDDR3_D28 |
| DDRPHY_B_DQ13 | DDR4_DQL2_B | LPDDR4_DQ13_B | DDR3_D20 | LPDDR3_D24 |
| DDRPHY_B_DQ14 | DDR4_DQL7_B | LPDDR4_DQ14_B | DDR3_D21 | LPDDR3_D25 |
| DDRPHY_B_DQ15 | DDR4_DQL5_B | LPDDR4_DQ15_B | DDR3_D23 | LPDDR3_D29 |
| DDRPHY_B_DM1 | DDR4_DML_B | LPDDR4_DM1_B | DDR3_DM2 | LPDDR3_DM3 |
| DDRPHY_B_DQS1 | DDR4_DQSL_P_B | LPDDR4_DQS1P_B | DDR3_DQS2P | LPDDR3_DQS3P |
| DDRPHY_B_DQSB1 | DDR4_DQSL_N_B | LPDDR4_DQS1N_B | DDR3_DQS2N | LPDDR3_DQS3N |
| DDRPHY_A0 | DDR4_A0 | LPDDR4_ODT1_CA_B | DDR3_A9 | LPDDR3_ODT2 |
| DDRPHY_A1 | DDR4_A1 | LPDDR4_CKE1_A | DDR3_A14 | ------ |
| DDRPHY_A2 | DDR4_A2 | LPDDR4_ODT0_CA_B | DDR3_A13 | LPDDR3_ODT3 |
| DDRPHY_A3 | DDR4_A3 | LPDDR4_CKE0_A | DDR3_A1 | ------ |
| DDRPHY_A4 | DDR4_A4 | LPDDR4_A0_B | DDR3_A2 | LPDDR3_A5 |
| DDRPHY_A5 | DDR4_A5 | LPDDR4_A1_A | DDR3_A4 | ------ |
| DDRPHY_A6 | DDR4_A6 | LPDDR4_CS1N_B | DDR3_A3 | LPDDR3_CSN2 |
| DDRPHY_A7 | DDR4_A7 | LPDDR4_A4_A | DDR3_A6 | ------ |
| DDRPHY_A8 | DDR4_A8 | LPDDR4_A4_B | DDR3_A5 | LPDDR3_A6 |
| DDRPHY_A9 | DDR4_A9 | LPDDR4_CLKP_A | DDR3_A11 | LPDDR3_A2 |
| DDRPHY_A10 | DDR4_A10 | LPDDR4_A1_B | DDR3_A0 | ------ |
| DDRPHY_A11 | DDR4_A11 | LPDDR4_A5_B | DDR3_A7 | LPDDR3_A7 |
| DDRPHY_A12 | DDR4_A12 | LPDDR4_A2_A | DDR3_A10 | LPDDR3_A4 |
| DDRPHY_A13 | DDR4_A13 | LPDDR4_CLKN_A | DDR3_A8 | LPDDR3_A3 |
| DDRPHY_A14 | DDR4_WEN/A14 | LPDDR4_CS0N_B | DDR3_ODT0 | LPDDR3_CSN3 |
| DDRPHY_A15 | DDR4_CASN/A15 | LPDDR4_A3_A | DDR3_BA1 | LPDDR3_A0 |
| DDRPHY_A16 | DDR4_RASN/A16 | LPDDR4_A0_A | DDR3_CKE0 | ------ |
| DDRPHY_ACTN | DDR4_ACTN | LPDDR4_A2_B | DDR3_CSN0 | LPDDR3_A9 |
| DDRPHY_BA0 | DDR4_BA0 | LPDDR4_CKE0_B | DDR3_BA2 | LPDDR3_CKE0 |
| DDRPHY_BA1 | DDR4_BA1 | LPDDR4_A5_A | DDR3_A12 | LPDDR3_A1 |
| DDRPHY_BG0 | DDR4_BG0 | LPDDR4_A3_B | DDR3_BA0 | LPDDR3_A8 |
| DDRPHY_BG1 | DDR4_BG1 | ------ | DDR33_A15 | ------ |
| DDRPHY_CKE | DDR4_CKE | LPDDR4_CKE1_B | DDR3_RASN | ------ |
| DDRPHY_CK | DDR4_CLKP | LPDDR4_CLKP_B | DDR3_CLKP | LPDDR3_CLKP |
| DDRPHY_CKB | DDR4_CLKN | LPDDR4_CLKN_B | DDR3_CLKN | LPDDR3_CLKN |
| DDRPHY_CSB0 | DDR4_CSN0 | LPDDR4_CS1N_A | DDR3_CASN | LPDDR3_CSN1 |
| DDRPHY_CSB1 | DDR4_CSN1 | LPDDR4_CS0N_A | DDR3_CSN1 | LPDDR3_CSN0 |
| DDRPHY_ODT0 | DDR4_ODT0 | LPDDR4_ODT1_CA_A | DDR3_WEN | LPDDR3_ODT0 |
| DDRPHY_ODT1 | DDR4_ODT1 | LPDDR4_ODT0_CA_A | DDR33_ODT1 | LPDDR3_ODT1 |
| DDRPHY_RESETN | DDR4_RESETN | LPDDR4_RESETN | DDR3_RESETN | ------ |


## Illustrations et lieux de provenance {#source-illustrations-and-locations}

Aucun original anglais correspondant n'a été fourni. Les quatre langues utilisent les chiffres PDF chinois ci-dessous, étiquetés séparément par puce et page physique; les images RK3528 ne sont pas présentées sous forme d'images RK3528A.

[![RK3528 · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 27](/assets/localized/figures/en/dba7dcbb4eafdc1fdb96.webp)](/assets/localized/figures/en/dba7dcbb4eafdc1fdb96.webp)

RK3528 · CN · PDF 27

[![RK3528 · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 30](/assets/localized/figures/en/2d26c25e25245b6663f9.webp)](/assets/localized/figures/en/2d26c25e25245b6663f9.webp)

RK3528 · CN · PDF 30

[![RK3528 · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 28](/assets/localized/figures/en/59b746606d7f9d0949a0.webp)](/assets/localized/figures/en/59b746606d7f9d0949a0.webp)

RK3528 · CN · PDF 28

[![RK3528 · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 31](/assets/localized/figures/en/96f65c58022113330e91.webp)](/assets/localized/figures/en/96f65c58022113330e91.webp)

RK3528 · CN · PDF 31

[![RK3528 · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 32](/assets/localized/figures/en/08e8f343f86572e5f5c4.webp)](/assets/localized/figures/en/08e8f343f86572e5f5c4.webp)

RK3528 · CN · PDF 32

[![RK3528A · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 27](/assets/localized/figures/en/17facd0f1a8c86252b10.webp)](/assets/localized/figures/en/17facd0f1a8c86252b10.webp)

RK3528A · CN · PDF 27

[![RK3528A · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 30](/assets/localized/figures/en/1b9ef39233f9ecfb5bc6.webp)](/assets/localized/figures/en/1b9ef39233f9ecfb5bc6.webp)

RK3528A · CN · PDF 30

[![RK3528A · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 28](/assets/localized/figures/en/6d576043db758bc41382.webp)](/assets/localized/figures/en/6d576043db758bc41382.webp)

RK3528A · CN · PDF 28

[![RK3528A · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 31](/assets/localized/figures/en/c11332ce23887cfa2620.webp)](/assets/localized/figures/en/c11332ce23887cfa2620.webp)

RK3528A · CN · PDF 31

[![RK3528A · RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB · PDF 32](/assets/localized/figures/en/dd1e8fca90aa10eff9e3.webp)](/assets/localized/figures/en/dd1e8fca90aa10eff9e3.webp)

RK3528A · CN · PDF 32

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/) · [ArmSoM Docs](https://docs.armsom.org/)
- [RK3528 / RK3528A conception matérielle: neuf sujets techniques](/fr/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge](/fr/articles/rk3528-rk3528a-power-sequencing/)
- [RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO](/fr/articles/rk3528-rk3528a-storage-sdio-design/)
