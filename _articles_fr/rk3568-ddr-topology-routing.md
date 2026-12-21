---
title: 'Conception de DDR RK3568: appareils, topologie, CEC et contraintes de routage'
description: 'Conception de DDR RK3568: appareils, topologie, contraintes de CCE et de routage — Circuits basés sur la source, contraintes d''interface, limites PCB et validation.'
translation_key: rk3568-ddr-topology-routing
slug: rk3568-ddr-topology-routing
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
image: /assets/localized/figures/en/21ea0cbd306bb7b4d2cb.webp
excerpt: 'Conception de DDR RK3568: appareils, topologie, contraintes de CCE et de routage — Circuits basés sur la source, contraintes d''interface, limites PCB et validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception de DDR RK3568: appareils, topologie, CEC et contraintes de routage

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §2.1.7; §3.2.2 · EN PCB V1.0.0 §1.20–1.26**

## Choisissez d'abord le type de mémoire et la cartographie {#choose-memory-type-and-mapping-first}

Le guide énumère DDR3/DDR3L/LPDDR3/DDR4/LPDDR4/LPDDR4X, un bus 32 bits, deux rangs et jusqu'à l'adresse 8GB. Son support ECC 8 bits s'applique aux modes DDR3/DDR3L/DDR4 listés, pas tous les types. La cartographie PHY sur les pages PDF 26–28 change avec le type de mémoire. Ne réutilisez pas une carte nette DDR4 comme LPDDR4; les données schématiques, de formation, topologie et les appareils pris en charge doivent être d'accord.

## La topologie est plus que la commodité de routage {#topology-is-more-than-routing-convenience}

Le guide chinois illustre les arrangements en T et en vol pour DDR3/DDR3L et DDR4, ainsi que les connexions point à point pour LPDDR3/4/4X. Revoir la terminaison, la VREF, la RZQ, le découplage et le séquençage ensemble. Une conception compatible LPDDR4/4X doit vérifier les rails DDRPHY_VDDQ/VDDQL et DRAM; changer le numéro de pièce du logiciel est insuffisant. Inclure les changements de capacité, de température, de classement et de placement dans la formation et la validation du stress.

## Lire correctement les règles de correspondance LPDDR {#read-lpddr-matching-rules-correctly}

Les tables de PCB en anglais permettent de distinguer DQ/DM-to-DQS dans un octet inférieur à 600mil pour LPDDR3/4/4X et disent explicitement de ne pas allonger DQ/DM simplement pour correspondre à DQS : gardez-les courts. LPDDR3 CA–CLK est <30mil et DQS–CLK <1500mil; LPDDR4/4X utilisent respectivement <500mil et <1200mil. L'inadéquation intrapaire pour DQS et CLK est <12mil. Ces règles ne remplacent pas les contraintes segmentées T/fly-by pour DDR3/DDR4.

## Transformer les règles PCB en validation répétable {#turn-pcb-rules-into-repeatable-validation}

L'impédance de référence est 50-±10% mono-end et 100-±10% différentiel. Les octets à octets, les octets à octets, les octets à octets et les alvéoles CA sont au moins 2W. DQ-à-DQS et l'espacement de l'horloge à l'autre préfèrent 3W, 2W minimum. Produire un rapport de contrainte par groupe net avec topologie, empilage et vias, puis valider les démarrages à froid, les cycles de puissance répétés, les limites de température et la charge cible-fréquence. Aucune bande passante mesurée par ArmSoM ou aucune donnée de taux d'erreur n'est revendiquée.

## Restrictions concernant l'enroulement des épingles et le RZQ {#pin-swapping-and-rzq-restrictions}

DDR3/DDR3L et DDR4 permettent l'échange de tout-octet et le échange de DQ dans un octet, mais pas l'échange de CA. L'octet ECC ne peut pas échanger avec un octet normal; l'ordre DDR4 ECC DQ est également fixé. LPDDR3 doit conserver son premier octet D0–D7 et son DQS/DM associé; d'autres octets suivent les règles d'échange de sources. LPDDR4/4X ne permet ni l'échange de DQ ni de CA. DDR_RZQ (H7) utilise 120- ; 1 % pour la terre pour DDR3/DDR3L/DDR4/LPDDR3, mais pour DDRPHY_VDDQ pour LPDDR4/4X. La résistance identique ne signifie pas une terminaison identique.

## Source: problème de câblage ECC {#source-ecc-wiring-issue}

La page 28 de la Chine indique que DDR3/DDR3L DQSU se connecte à la fois à la fourniture et au sol, répétant un nom net. Ceci n'est pas converti en instruction de câblage; cochez la figure 2–12 et la feuille de données DRAM pour la polarité. Le tableau suivant conserve les 85 lignes PHY du tableau 2-5 pour l'examen net par net, et non comme schéma DRAM universel.

| PHY | DDR4 | LPDDR4/LPDDR4x | DDR3 | LPDDR3 |
| --- | --- | --- | --- | --- |
| DDR_DQ0_A | DDR4_DQL0_A | LPDDR4_DQ0_A | DDR3_DQ0 | LPDDR3_D15 |
| DDR_DQ1_A | DDR4_DQL2_A | LPDDR4_DQ1_A | DDR3_DQ1 | LPDDR3_D14 |
| DDR_DQ2_A | DDR4_DQL4_A | LPDDR4_DQ2_A | DDR3_DQ2 | LPDDR3_D10 |
| DDR_DQ3_A | DDR4_DQL6_A | LPDDR4_DQ3_A | DDR3_DQ3 | LPDDR3_D9 |
| DDR_DQ4_A | DDR4_DQL7_A | LPDDR4_DQ4_A | DDR3_DQ4 | LPDDR3_D13 |
| DDR_DQ5_A | DDR4_DQL5_A | LPDDR4_DQ5_A | DDR3_DQ5 | LPDDR3_D12 |
| DDR_DQ6_A | DDR4_DQL3_A | LPDDR4_DQ6_A | DDR3_DQ6 | LPDDR3_D8 |
| DDR_DQ7_A | DDR4_DQL1_A | LPDDR4_DQ7_A | DDR3_DQ7 | LPDDR3_D11 |
| DDR_DM0_A | DDR4_DML_A | LPDDR4_DM0_A | DDR3_DM0 | LPDDR3_DM1 |
| DDR_DQS0P_A | DDR4_DQSL_P_A | LPDDR4_DQS0P_A | DDR3_DQS0P | LPDDR3_DQS1P |
| DDR_DQS0N_A | DDR4_DQSL_N_A | LPDDR4_DQS0N_A | DDR3_DQS0N | LPDDR3_DQS1N |
| DDR_DQ8_A | DDR4_DQU3_A | LPDDR4_DQ8_A | DDR3_DQ8 | LPDDR3_D25 |
| DDR_DQ9_A | DDR4_DQU1_A | LPDDR4_DQ9_A | DDR3_DQ9 | LPDDR3_D24 |
| DDR_DQ10_A | DDR4_DQU7_A | LPDDR4_DQ10_A | DDR3_DQ10 | LPDDR3_D28 |
| DDR_DQ11_A | DDR4_DQU5_A | LPDDR4_DQ11_A | DDR3_DQ11 | LPDDR3_D29 |
| DDR_DQ12_A | DDR4_DQU2_A | LPDDR4_DQ12_A | DDR3_DQ12 | LPDDR3_D26 |
| DDR_DQ13_A | DDR4_DQU4_A | LPDDR4_DQ13_A | DDR3_DQ13 | LPDDR3_D31 |
| DDR_DQ14_A | DDR4_DQU6_A | LPDDR4_DQ14_A | DDR3_DQ14 | LPDDR3_D30 |
| DDR_DQ15_A | DDR4_DQU0_A | LPDDR4_DQ15_A | DDR3_DQ15 | LPDDR3_D27 |
| DDR_DM1_A | DDR4_DMU_A | LPDDR4_DM1_A | DDR3_DM1 | LPDDR3_DM3 |
| DDR_DQS1P_A | DDR4_DQSU_P_A | LPDDR4_DQS1P_A | DDR3_DQS1P | LPDDR3_DQS3P |
| DDR_DQS1N_A | DDR4_DQSU_N_A | LPDDR4_DQS1N_A | DDR3_DQS1N | LPDDR3_DQS3N |
| DDR_DQ0_B | DDR4_DQU7_B | LPDDR4_DQ0_B | DDR3_DQ16 | LPDDR3_D1 |
| DDR_DQ1_B | DDR4_DQU5_B | LPDDR4_DQ1_B | DDR3_DQ17 | LPDDR3_D5 |
| DDR_DQ2_B | DDR4_DQU3_B | LPDDR4_DQ2_B | DDR3_DQ18 | LPDDR3_D6 |
| DDR_DQ3_B | DDR4_DQU1_B | LPDDR4_DQ3_B | DDR3_DQ19 | LPDDR3_D4 |
| DDR_DQ4_B | DDR4_DQU0_B | LPDDR4_DQ4_B | DDR3_DQ20 | LPDDR3_D2 |
| DDR_DQ5_B | DDR4_DQU6_B | LPDDR4_DQ5_B | DDR3_DQ21 | LPDDR3_D3 |
| DDR_DQ6_B | DDR4_DQU4_B | LPDDR4_DQ6_B | DDR3_DQ22 | LPDDR3_D7 |
| DDR_DQ7_B | DDR4_DQU2_B | LPDDR4_DQ7_B | DDR3_DQ23 | LPDDR3_D0 |
| DDR_DM0_B | DDR4_DMU_B | LPDDR4_DM0_B | DDR3_DM2 | LPDDR3_DM0 |
| DDR_DQS0P_B | DDR4_DQSU_P_B | LPDDR4_DQS0P_B | DDR3_DQS2P | LPDDR3_DQS0P |
| DDR_DQS0N_B | DDR4_DQSU_N_B | LPDDR4_DQS0N_B | DDR3_DQS2N | LPDDR3_DQS0N |
| DDR_DQ8_B | DDR4_DQL0_B | LPDDR4_DQ8_B | DDR3_DQ24 | LPDDR3_D18 |
| DDR_DQ9_B | DDR4_DQL2_B | LPDDR4_DQ9_B | DDR3_DQ25 | LPDDR3_D19 |
| DDR_DQ10_B | DDR4_DQL4_B | LPDDR4_DQ10_B | DDR3_DQ26 | LPDDR3_D22 |
| DDR_DQ11_B | DDR4_DQL6_B | LPDDR4_DQ11_B | DDR3_DQ27 | LPDDR3_D23 |
| DDR_DQ12_B | DDR4_DQL7_B | LPDDR4_DQ12_B | DDR3_DQ28 | LPDDR3_D16 |
| DDR_DQ13_B | DDR4_DQL5_B | LPDDR4_DQ13_B | DDR3_DQ29 | LPDDR3_D17 |
| DDR_DQ14_B | DDR4_DQL1_B | LPDDR4_DQ14_B | DDR3_DQ30 | LPDDR3_D20 |
| DDR_DQ15_B | DDR4_DQL3_B | LPDDR4_DQ15_B | DDR3_DQ31 | LPDDR3_D21 |
| DDR_DM1_B | DDR4_DML_B | LPDDR4_DM1_B | DDR3_DM3 | LPDDR3_DM2 |
| DDR_DQS1P_B | DDR4_DQSL_P_B | LPDDR4_DQS1P_B | DDR3_DQS3P | LPDDR3_DQS2P |
| DDR_DQS1N_B | DDR4_DQSL_N_B | LPDDR4_DQS1N_B | DDR3_DQS3N | LPDDR3_DQS2N |
| DDR_ECC_DQ0 | DDR4_ECC_DQ7 | - | DDR3_ECC_DQ0 | - |
| DDR_ECC_DQ1 | DDR4_ECC_DQ0 | - | DDR3_ECC_DQ1 | - |
| DDR_ECC_DQ2 | DDR4_ECC_DQ2 | - | DDR3_ECC_DQ2 | - |
| DDR_ECC_DQ3 | DDR4_ECC_DQ1 | - | DDR3_ECC_DQ3 | - |
| DDR_ECC_DQ4 | DDR4_ECC_DQ6 | - | DDR3_ECC_DQ4 | - |
| DDR_ECC_DQ5 | DDR4_ECC_DQ4 | - | DDR3_ECC_DQ5 | - |
| DDR_ECC_DQ6 | DDR4_ECC_DQ3 | - | DDR3_ECC_DQ6 | - |
| DDR_ECC_DQ7 | DDR4_ECC_DQ5 | - | DDR3_ECC_DQ7 | - |
| DDR_ECC_DM | DDR4_ECC_DM | - | DDR3_ECC_DM | - |
| DDR_ECC_DQSP | DDR4_ECC_DQSP | - | DDR3_ECC_DQSP | - |
| DDR_ECC_DQSN | DDR4_ECC_DQSN | - | DDR3_ECC_DQSN | - |
| AC0 | DDR4_A0 | LPDDR4_CLKP_B | DDR3_A9 | - |
| AC1 | DDR4_A1 | - | DDR3_A2 | - |
| AC2 | DDR4_A2 | LPDDR4_A1_A | DDR3_A4 | LPDDR3_A6 |
| AC3 | DDR4_A3 | LPDDR4_CKE1_A | DDR3_A3 | - |
| AC4 | DDR4_A4 | LPDDR4_A3_B | DDR3_BA1 | LPDDR3_A3 |
| AC5 | DDR4_A5 | LPDDR4_A5_B | DDR3_A11 | LPDDR3_A2 |
| AC6 | DDR4_A6 | LPDDR4_A1_B | DDR3_A13 | LPDDR3_A1 |
| AC7 | DDR4_A7 | LPDDR4_ODT0_CA_B | DDR3_A8 | - |
| AC8 | DDR4_A8 | LPDDR4_ODT0_CA_A | DDR3_A6 | LPDDR3_A9 |
| AC9 | DDR4_A9 | LPDDR4_CLKN_B | DDR3_A5 | - |
| AC10 | DDR4_A10 | LPDDR4_CKE0_B | DDR3_A10 | - |
| AC11 | DDR4_A11 | LPDDR4_A0_A | DDR3_A7 | LPDDR3_A8 |
| AC12 | DDR4_A12 | LPDDR4_A3_A | DDR3_BA2 | - |
| AC13 | DDR4_A13 | LPDDR4_A0_B | DDR3_A14 | LPDDR3_A0 |
| AC14 | DDR4_A14_WEN | LPDDR4_A4_A | DDR3_A15 | LPDDR3_A5 |
| AC15 | DDR4_A15_CASN | LPDDR4_A2_A | DDR3_A0 | - |
| AC16 | DDR4_A16_RASN | LPDDR4_A5_A | DDR3_RASN | LPDDR3_A7 |
| AC17 | DDR4_ACTN | LPDDR4_CKE1_B | DDR3_CASN | - |
| AC18 | DDR4_BA0 | LPDDR4_A2_B | DDR3_A1 | - |
| AC19 | DDR4_BA1 | LPDDR4_A4_B | DDR3_A12 | LPDDR3_A4 |
| AC20 | DDR4_BG0 | LPDDR4_ODT1_CA_B | DDR3_WEN | - |
| AC21 | DDR4_BG1 | LPDDR4_ODT1_CA_A | DDR3_BA0 | - |
| AC22 | DDR4_CKE | LPDDR4_CKE0_A | DDR3_CKE | LPDDR3_CKE |
| AC23 | DDR4_CLKP | LPDDR4_CLKP_A | DDR3_CLKP | LPDDR3_CLKP |
| AC24 | DDR4_CLKN | LPDDR4_CLKN_A | DDR3_CLKN | LPDDR3_CLKN |
| AC25 | DDR4_CS0N | LPDDR4_CS0N_A | DDR3_ODT1 | LPDDR3_ODT0 |
| AC26 | DDR4_CS1N | LPDDR4_CS1N_A | DDR3_CS1N | LPDDR3_ODT1 |
| AC27 | DDR4_ODT0 | LPDDR4_CS1N_B | DDR3_ODT0 | LPDDR3_CS1N |
| AC28 | DDR4_ODT1 | LPDDR4_CS0N_B | DDR3_CS0N | LPDDR3_CS0N |
| AC29 | DDR4_RESETN | LPDDR4_RESETN | DDR3_RESETN | - |


## Tables de routage segmentées DDR3/DDR4 et ECC {#segmented-ddr3ddr4-and-ecc-routing-tables}

Anglais PCB pages 32–43 données séparées, contrôle et routage de commande. DDR3/DDR4 et leurs tables de données ECC partagent les règles de données ci-dessous, mais la région M de la topologie de contrôle ECC est 43±10%, et non la 50. Interpréter M, L1, L2a et L2b en utilisant le diagramme correspondant; appliquer une limite à la mauvaise branche est invalide. La source nécessite des voies de contrôle/commandes courtes et un espacement de CA ≥2W.

| Mode | Impédance | Contraintes de longueur de la source |
| --- | --- | --- |
| DDR3 / DDR3 ECT / DDR4 / DDR4 ECT: données | 50Ω±10% / 100Ω±10% | DQ–DQS <600mil; DM–DQS <600mil; DQS–CLK <1500mil; P/N <12mil |
| Contrôle DDR3 | 50Ω±10% / 100Ω±10% | CSN/CKE/ODT–CLK <30mil; L2a–L2b ≤20mil; L2a(CSn/CKE/ODT/CLK) ≤600mil |
| Contrôle DDR4 | 50Ω±10% / 100Ω±10% | CSN/CKE/ODT–CLK <30mil; L2a–L2b ≤20mil; L2a(CSn/CKE/ODT) ≤600mil |
| Commande DDR3 / DDR4 | 50Ω±10% | L1(commande–CLK) <600mil; L2a–L2b ≤20mil; L2a(commande) ≤600mil |
| DDR3 CEC / DDR4 CEC contrôle | M:43.±10%; extérieur M:50.±10%; différentiel:100.±10% | CSN/CKE/ODT–CLK <60mil |
| Commande DDR3 ECC / DDR4 ECC | M:50.±10%; extérieur M:50.±10% | commande–CLK <600mil |


## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| LPDDR3 CA–CLK / DQS–CLK | <30mil/ <1500mil |
| LPDDR4/4X CA–CLK / DQS–CLK | < 500mil / < 1200mil |
| DQ/DM–DQS | <600mil |
| DQS P/N; CLK P/N | < 12mil |

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![Conception de DDR RK3568: appareils, topologie, CEC et contraintes de routage — Guide matériel chinois, PDF 31](/assets/localized/figures/en/21ea0cbd306bb7b4d2cb.webp)](/assets/localized/figures/en/21ea0cbd306bb7b4d2cb.webp)

Guide matériel chinois · PDF 31

[![Conception de DDR RK3568: appareils, topologie, CEC et contraintes de routage — Guide matériel chinois, PDF 34](/assets/localized/figures/en/6c280492fd9637669faa.webp)](/assets/localized/figures/en/6c280492fd9637669faa.webp)

Guide du matériel chinois · PDF 34

[![Conception de DDR RK3568: appareils, topologie, CEC et contraintes d'acheminement — Guide anglais à haute vitesse PCB, PDF 44](/assets/rk3568-hardware-series/rk3568-pcb-en-p44.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p44.webp)

Guide français pour PCB à grande vitesse · PDF 44

[![Conception de DDR RK3568: appareils, topologie, CEC et contraintes d'acheminement — Guide anglais à haute vitesse PCB, PDF 33](/assets/rk3568-hardware-series/rk3568-pcb-en-p33.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p33.webp)

Guide français à haute vitesse pour PCB · PDF 33

[![Conception de DDR RK3568: appareils, topologie, CEC et contraintes d'acheminement — Guide anglais à haute vitesse PCB, PDF 34](/assets/rk3568-hardware-series/rk3568-pcb-en-p34.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p34.webp)

Guide anglais à haute vitesse pour PCB · PDF 34

[![Conception de DDR RK3568: appareils, topologie, CEC et contraintes d'acheminement — Guide à haute vitesse en anglais sur PCB, PDF 36](/assets/rk3568-hardware-series/rk3568-pcb-en-p36.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p36.webp)

Guide anglais à haute vitesse pour PCB · PDF 36

[![Conception de DDR RK3568: appareils, topologie, CEC et contraintes de routage — Guide français à haute vitesse PCB, PDF 37](/assets/rk3568-hardware-series/rk3568-pcb-en-p37.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p37.webp)

Guide français pour PCB à grande vitesse · PDF 37

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [RK3568 domaines de puissance et d'IO: RK809-5, rails discrets et veille](/fr/articles/rk3568-power-io-domain-hardware/)
- [Store de démarrage RK3568: circuits eMMC, FSPI, NAND et SDMMC](/fr/articles/rk3568-storage-emmc-fspi-sdmmc-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
