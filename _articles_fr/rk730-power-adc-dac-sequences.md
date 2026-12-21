---
title: 'Démarrage et arrêt de RK730 : puissance, enregistrement ADC et lecture DAC'
description: Les six séquences sources avec adresses et valeurs bit, les problèmes de numérotation d'arrêt ADC et les vérifications d'intégration du pilote.
excerpt: Les six séquences sources avec adresses et valeurs bit, les problèmes de numérotation d'arrêt ADC et les vérifications d'intégration du pilote.
translation_key: rk730-power-adc-dac-sequences
slug: rk730-power-adc-dac-sequences
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK730
- fiche technique
- conception matérielle
- ArmSoM
image: /assets/rk3572-hardware-20261119/rk730-v12-application.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Mis à jour en fonction de la fiche technique V1.2 de RK730. Les paramètres sont des spécifications du fournisseur, pas des mesures matérielles ArmSoM. Révision de silicium de correspondance, connexions de carte, SDK/BSP et pilote. Tous les chiffres proviennent de l'original anglais fourni.

[![Démarrage et arrêt de RK730 : puissance, enregistrement ADC et lecture DAC](/assets/rk3572-hardware-20261119/rk730-v12-application.webp)](/assets/rk3572-hardware-20261119/rk730-v12-application.webp)

*RK730 démarrage et arrêt : puissance, enregistrement ADC et lecture DAC*

## Ce sont des séquences de référence, pas un script exécutable {#these-are-reference-sequences-not-an-executable-script}

Les tableaux suivent les pages 45 à 47 du haut au bas. Une affectation de champ modifie les bits nommés, pas le registre entier; préserver d'autres bits et respecter le verrouillage du pilote et la gestion de l'alimentation. Les retards non spécifiés par la source ne sont pas inventés. Vérifiez le pilote, les horloges, la cartographie des canaux et le circuit analogique avant utilisation.

## Six séquences complètes {#six-complete-sequences}


### Mise en marche du système {#system-power-up}


| Ordre de lecture | Étiquette source | Attribution de zones | Action / groupe |
|---|---|---|---|
| 1 | 0 | — | Appliquer les fournitures analogiques et numériques |
| 2 | 1 | `0x1F[7]=1'b1` | Activer le VMID LDO |
| 3 | 2 | `0x10[7:0]=8'b00000000` | Système PLL |


### Puissance du système {#system-power-down}


| Ordre de lecture | Étiquette source | Attribution de zones | Action / groupe |
|---|---|---|---|
| 1 | 0 | — | Garder les fournitures allumées; désactiver d'abord le DAC et le DCA |
| 2 | 1 | `0x10[7:0]=8'b11111111` | Système de réduction d'alimentation PLL |
| 3 | 2 | `0x1F[7]=1'b0` | Désactiver le VMID LDO |
| 4 | 3 | — | Supprimer les fournitures analogiques et numériques |


### Activer ADC {#enable-adc}


| Ordre de lecture | Étiquette source | Attribution de zones | Action / groupe |
|---|---|---|---|
| 1 | 0 | — | Alimentation complète du système |
| 2 | 1 | `0x01[7]=1'b0` | HK_TOP_1 |
| 3 | 2 | `0x0A[0]=1'b0` | MIC_BOOST_0 |
| 4 | 3 | `0x0B[0]=1'b0` | MIC_BOOST_1 |
| 5 | 4 | `0x0C[0]=1'b0` | MIC_BOOST_2 |
| 6 | 5 | `0x0D[0]=1'b0; 0x0D[7:6]=2'b01` | MIC_BOOST_3 |
| 7 | 6 | `0x0E[0]=1'b0` | ADC_PGA_BLOCK_0 |
| 8 | 7 | `0x0F[0]=1'b0; 0x0F[7:6]=2'b01` | ADC_PGA_BLOCK_1 |
| 9 | 8 | `0x04[1:0]=2'b00` | ADC_0 |
| 10 | 9 | `0x06[4]=1'b1; 0x06[3]=1'b1` | ADC_2 |
| 11 | 10 | `0x07[5:4]=2'b01` | ADC_3 |
| 12 | 11 | `0x41[2:0]=3'b010` | SRT |
| 13 | 12 | `0x44[7]=1'b1` | VUCTL |
| 14 | 13 | `0x69[0]=1'b0` | I2S_CKM |
| 15 | 14 | `0x6F[6]=1'b0` | I2S_TXCR1 |
| 16 | 15 | `0x71[7:0]=8'b10001000` | I2S_TXCMD |
| 17 | 16 | `0x40[7:6]=2'b11` | DIGEN |
| 18 | 17 | `0x40[5:4]=2'b11` | DIGEN |
| 19 | 18 | — | Démarrer l'enregistrement |


### Désactiver les étiquettes ADC (d'origine des étiquettes d'étape conservées) {#disable-adc-original-step-labels-preserved}


| Ordre de lecture | Étiquette source | Attribution de zones | Action / groupe |
|---|---|---|---|
| 1 | 0 | — | Arrêter l'enregistrement; garder les canaux temporairement |
| 2 | 1 | `0x40[5:4]=2'b00` | DIGEN |
| 3 | 2 | `0x40[7:6]=2'b00` | DIGEN |
| 4 | 3 | `0x71[7:0]=8'b00000000` | I2S_TXCMD |
| 5 | 8 | `0x04[1:0]=2'b11` | ADC_0 |
| 6 | 7 | `0x0F[0]=1'b1; 0x0E[0]=1'b1` | ADC_PGA_BLOCK_1 / ADC_PGA_BLOCK_0 |
| 7 | 6 | `0x0D[0]=1'b1` | MIC_BOOST_3 |
| 8 | 4 | `0x0C[0]=1'b1` | MIC_BOOST_2 |
| 9 | 3 | `0x0B[0]=1'b1` | MIC_BOOST_1 |
| 10 | 2 | `0x0A[0]=1'b1` | MIC_BOOST_0 |
| 11 | 1 | `0x01[7]=1'b1` | HK_TOP_1 |


### Activer le DAC {#enable-dac}


| Ordre de lecture | Étiquette source | Attribution de zones | Action / groupe |
|---|---|---|---|
| 1 | 0 | — | Alimentation complète du système |
| 2 | 1 | `0x01[7:6]=2'b00` | HK_TOP_1 |
| 3 | 2 | `0x41[6:4]=3'b010` | SRT |
| 4 | 3 | `0x44[6]=1'b1` | VUCTL |
| 5 | 4 | `0x69[7:0]=8'b00111010` | I2S_CKM |
| 6 | 5 | `0x40[7:4]=4'b0101` | DIGEN |
| 7 | 6 | `0x40[7:4]=4'b0000` | DIGEN |
| 8 | 7 | `0x69[7:0]=8'b00000000` | I2S_CKM |
| 9 | 8 | `0x6E[7]=1'b1` | I2S_RXCMD |
| 10 | 9 | `0x40[3:0]=4'b0101` | DIGEN |
| 11 | 10 | `0x40[3:0]=4'b1111` | DIGEN |
| 12 | 11 | `0x4F[7:4]=4'b0000` | DDAC_FILTER |
| 13 | 12 | `0x08[2:0]=3'b000` | DAC_0 |
| 14 | 13 | `0x09[6:4]=3'b000` | DAC_1 |
| 15 | 14 | `0x21[7:0]=8'b10000000` | HP_0 |
| 16 | 15 | `0x24[7:0]=8'b10000000` | SPK_0 |
| 17 | 16 | — | Démarrer la lecture |


### Désactiver le DAC {#disable-dac}


| Ordre de lecture | Étiquette source | Attribution de zones | Action / groupe |
|---|---|---|---|
| 1 | 0 | — | Mute d'abord |
| 2 | 1 | `0x24[3:2]=2'b11` | SPK_0 |
| 3 | 2 | `0x21[3:2]=2'b11` | HP_0 |
| 4 | 3 | `0x09[6:4]=3'b111` | DAC_1 |
| 5 | 4 | `0x08[2:0]=3'b111` | DAC_0 |
| 6 | 5 | `0x40[3:0]=4'b0101` | DIGEN |
| 7 | 6 | `0x40[3:0]=4'b0000` | DIGEN |
| 8 | 7 | `0x6E[7]=1'b0` | I2S_RXCMD |
| 9 | 8 | `0x01[7:6]=2'b11` | HK_TOP_1 |



## Conflits de numérotation et continuations de page {#numbering-conflicts-and-page-continuations}

Les étiquettes d'arrêt ADC sont 0,1,2,3,7,8,6,7,4,3,2,1, avec répétitions et inversion. Les étiquettes originales sont conservées en même temps que l'ordre de lecture; elles ne sont pas triées numériquement. L'ADC permet la 9e étape croise une page, et les deux 0x06[4] et 0x06[3] sont conservés. La transition DIGEN de 0101 à 0000 est également préservée; ne pas effondrer les opérations intermédiaires parce que les valeurs finales se répètent.

## Quelles sont les informations à fournir par la validation du tableau? {#what-board-validation-should-record}

Enregistrer les rails d'alimentation, les formes d'onde MCLK/BCLK/LRCLK, la révision du pilote, les réglages d'échantillons et les différences de registre autour des transitions. Vérifiez l'ADC avec une amplitude d'entrée connue, puis DAC avec une charge définie; inspectez la mute, le bruit, les pops et la récupération. L'arrêt du système désactive les chemins audio avant de supprimer les fournitures externes. Il s'agit de recommandations de validation, et non d'une revendication de tests ArmSoM terminés.

## Produits ArmSoM et limites d'application {#armsom-products-and-application-limits}

CM1 et Forge1 sont des références de plate-forme pour les conceptions périphériques audio. Cet article ne réclame pas de support de pilote à bord RK730 ou vérifié. Vérifiez d'abord si les niveaux requis I2S, I2C, horloges et tension sont exposés.

- [CM1](https://www.armsom.org/cm1) · [Docs](https://docs.armsom.org/armsom-cm1)
- [Forge1](https://www.armsom.org/armsom-forge1) · [Docs](https://docs.armsom.org/armsom-forge1)

## Articles connexes RK730 {#related-rk730-articles}

- [RK730 aperçu](/fr/articles/rk730-audio-codec-design/)
- [Paquet, pinout et fournitures RK730: un codec audio QFN28](/fr/articles/rk730-package-power-pinout/)
- [RK730 horloges et pistes audio: PLL, I2S, sidetone et I2C](/fr/articles/rk730-clocks-audio-i2c/)
- [RK730 référence de registre: 65 adresses, réinitialises et groupes de contrôle](/fr/articles/rk730-register-map-reference/)
- [Démarrage et arrêt RK730 : puissance, enregistrement ADC et lecture DAC](/fr/articles/rk730-power-adc-dac-sequences/)
## Vérification de révision des séquences {#sequence-revision-check}

Les six séquences de puissance, d'arrêt, de CDA et de DAC ont été vérifiées sur les pages V1.2 45 à 47. Les tâches et l'ordre des bits littéraux sont conservés. Les fils d'alimentation externe et les broches NC doivent également suivre les nouvelles définitions; les séquences de registres ne peuvent compenser le câblage incorrect.
