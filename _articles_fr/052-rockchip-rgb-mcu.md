---
title: 'Guide du développeur Rockchip RGB/MCU : mappage des broches, panneaux, SPI et synchronisation'
description: Protocoles RVB/MCU complets, prise en charge de la plate-forme, cartes de broches, arborescences de périphériques, séquences d'initialisation, formules de fréquence d'images et écriture/lecture d'images.
translation_key: 052-rockchip-rgb-mcu
slug: 052-rockchip-rgb-mcu
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- RGB
- MCU
- RK3576
- RK3506
- RV1126B
- SPI
keywords: ArmSoM Rockchip RGB MCU Panel SPI RK3576 RK3506
excerpt: Protocoles RVB/MCU complets, prise en charge de la plate-forme, cartes de broches, arborescences de périphériques, séquences d'initialisation, formules de fréquence d'images et écriture/lecture d'images.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur Rockchip RGB/MCU : mappage des broches, panneaux, SPI et synchronisation

C'est une référence de plateforme Rockchip RGB/MCU. Le tableau de support V1.7.1 énumère les RK1808, RK312X/PX3SE, RK3288, RK3308B/BS, RK3326/PX30, RK3506, RK3562, RK3568, RK3576, RV1103/1106, RV1109/RV1126 et RV1126B, avec différentes capacités. Il n'établit pas de soutien sur chaque carte ArmSoM. Les configurations SPI/panel distinguent le noyau 4.19 et plus tôt du 5.10 et plus tard. Vérifier la carte SDK/BSP, l'interface exposée, le multiplexage des broches, la tension et le timing des panneaux. Aucune validation matérielle ArmSoM n'a été effectuée; les valeurs de source et les illustrations sont des exemples de plate-forme.

Source : Rockchip_Developer_Guide_RGB_MCU_CN.pdf, V1.7.1, 34 pages. Seul le chinois était fourni. Traduction anglais/russe du corps technique complet ; les trois versions utilisent les figures PDF chinoises, sans revendiquer d'étiquettes d'images traduites.

[Notes éditoriales](/docs/rockchip-rgb-mcu/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. Concepts de base {#1-basic-concepts}

### Interface 1.1 RVB {#11-rgb-interface}

RVB est également appelé DPI (Display Pixel Interface). Il utilise quatre signaux de synchronisation : Vsync, Hsync, Den (Enable) et DCLK (Dotclk). La méthode de synchronisation distingue le mode DE du mode SYNC. La synchronisation de sortie Rockchip RVB peut prendre en charge les deux.

![Calendrier du mode DE](/docs/rockchip-rgb-mcu/assets/cn-p4-1.webp)

*Synchronisation en mode DE*

#### 1.1.1 Mode DE {#111-de-mode}

La validité de DB[23:0] dépend uniquement de Den. La source indique que les données sont valides au niveau bas et invalides autrement.

#### 1.1.2 Mode SYNCHRONISATION {#112-sync-mode}

![Calendrier en mode SYNC](/docs/rockchip-rgb-mcu/assets/cn-p5-1.webp)

*Synchronisation en mode SYNC*

Les données DB[23:0] sont synchronisées par Vsync et Hsync et analysées selon le timing ci-dessus.

### 1.2 Interface MCU {#12-mcu-interface}

MCU est également appelé DBI ou l'interface 8080. Il prend en charge la communication bidirectionnelle entre TX et RX, avec quatre signaux de synchronisation: RS (CSX), CSN (D/CX), WEN (WRX) et REN (RDX). Ce paragraphe source introductive indique que Rockchip supporte uniquement MCU TX; le tableau de plate-forme ultérieur énumère séparément le support de lecture pour RK3506 et RV1126B. L'incohérence est conservée pour examen.

#### 1.2.1 Synchronisation d'écriture {#121-write-timing}

![MCU temps d'écriture](/docs/rockchip-rgb-mcu/assets/cn-p6-1.webp)

*Calendrier d'écriture du MCU*

Les CSX, D/CX et WRX roulent en séquence basse. Tant que DB[23:0] est valide, WRX passe d'abord au niveau bas, puis au niveau haut.

#### 1.2.2 Synchronisation de lecture {#122-read-timing}

![MCU lire la chronologie et les données initiales du mannequin](/docs/rockchip-rgb-mcu/assets/cn-p6-2.webp)

*Le MCU lit le timing et les données factices initiales*

CSX, D/CX et RDX sont pilotés en séquence basse. Tant que DB[23:0] est valide, RDX passe d'abord au niveau bas, puis au niveau haut.

Avant la lecture, effectuez une opération d'écriture pour envoyer l'adresse du registre au panneau.

La première lecture renvoie des données invalides ; les données valides commencent à la deuxième lecture.

La lecture MCU est couramment utilisée pour le débogage des panneaux, l'identification des ID de panneaux pour une compatibilité multi-panneaux et la fonctionnalité de lecture de trame décrite plus loin.

#### 1.2.3 Modes contournement et normal {#123-bypass-and-normal-modes}

Le mode Bypass est utilisé lorsque le MCU et le panneau échangent des commandes via des opérations d'écriture/lecture.

L'envoi de commandes init/deinit à partir de panel-init-sequence/panel-exit-sequence et l'exécution d'écriture/lecture de trame sont des opérations en mode contournement. Consultez les sections de configuration logicielle correspondantes ci-dessous.

En mode normal, l'hôte envoie les données d'image via MCU dans la RAM du panneau pour un affichage normal. Ce mode démarre normalement après la transmission de la séquence d'initialisation du panneau et la confirmation de l'initialisation réussie du panneau.

Le mode contournement peut inclure des opérations d'écriture et de lecture ; le mode normal inclut uniquement les opérations d’écriture.

## 2. Support de la plateforme Rockchip {#2-rockchip-platform-support}

| Plateforme SoC | Prise en charge RVB | Prise en charge du microcontrôleur | Prise en charge de la lecture MCU | Version VOP | Chemin du port vidéo (VOP 2.0) | Modes de sortie pris en charge |
| --- | --- | --- | --- | --- | --- | --- |
| RK1808 | Y | Y | N | VOP 1.0 |  | RGB666/RGB565 |
| RK312X/PX3SE | Y | N | N | VOP 1.0 |  | RGB888/RGB666/RGB565 |
| RK3288 | Y | Y | N | VOP 1.0 |  | RGB888/RGB666/RGB565/RGB3x8 |
| RK3308B/RK3308BS | Y | Y | N | VOP 1.0 |  | RGB888/RGB666/RGB565/RGB3x8 |
| RK3326/PX30 | Y | Y | N | VOP 1.0 |  | RGB888/RGB666/RGB565 |
| RK3506 | Y | Y | Y | VOP 1.0 |  | RGB888/RGB666/RGB565/RGB3x8/RGB3x6/RGB2x8 |
| RK3562 | Y | Y | N | Voix de la Voix 2.0 | VP0 | RGB888/RGB666/RGB565/RGB3x8 |
| RK3568 | Y | N | N | Voix de la Voix 2.0 | VP2 | RGB888/RGB666/RGB565 |
| RK3576 | Y | Y | N | Voix de la Voix 2.0 | VP1/VP2 | RGB888/RGB666/RGB565/RGB3x8/RGB3x6/RGB2x8 |
| RV1103 | Y | Y | N | VOP 1.0 |  | RGB3x8 |
| RV1106 | Y | Y | N | VOP 1.0 |  | RGB666/RGB565/RGB3x8 |
| RV1109/RV1126 | Y | Y | N | VOP 1.0 |  | RGB888/RGB666/RGB565/RGB3x8 |
| RV1126B | Y | Y | Y | VOP 1.0 |  | RGB888/RGB666/RGB565/RGB3x8/RGB3x6/RGB2x8 |

Pour les VOP et VP (Port vidéo), reportez-vous à Rockchip_Developer_Guide_DRM_Display_Driver_CN.

## 3. Connexions matérielles {#3-hardware-connections}

### 3.1 RK3562/RK3576/RK3506/RV1126B {#31-rk3562rk3576rk3506rv1126b}

| Nom du composant | Nom de la broche | RGB888 (MCU) | RGB666 (MCU) | RGB565 (MCU) | RGB3x8 (MCU) | RGB3x6 (MCU) | RGB2x8 (MCU) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | VO_LCDC_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | VO_LCDC_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | VO_LCDC_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | VO_LCDC_DEN | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) |
| R7_D23 | VO_LCDC_D23 | √ | √ | √ | √ (D7_m1) | √ (D5_m1) | √ (D7_m1) |
| R6_D22 | VO_LCDC_D22 | √ | √ | √ | √ (D6_m1) | √ (D4_m1) | √ (D6_m1) |
| R5_D21 | VO_LCDC_D21 | √ | √ | √ | √ (D5_m1) | √ (D3_m1) | √ (D5_m1) |
| R4_D20 | VO_LCDC_D20 | √ | √ | √ | √ (D4_m1) | √ (D2_m1) | √ (D4_m1) |
| R3_D19 | VO_LCDC_D19 | √ | √ | √ | √ (D3_m1) | √ (D1_m1) | √ (D3_m1) |
| R2_D18 | VO_LCDC_D18 | √ | √ | × | × | × | × |
| R1_D17 | VO_LCDC_D17 | √ | × | × | × | × | × |
| R0_D16 | VO_LCDC_D16 | √ | × | × | × | × | × |
| G7_D15 | VO_LCDC_D15 | √ | √ | √ | √ (D2_m1) | √ (D0_m1) | √ (D2_m1) |
| G6_D14 | VO_LCDC_D14 | √ | √ | √ | √ (D1_m1) | × | √ (D1_m1) |
| G5_D13 | VO_LCDC_D13 | √ | √ | √ | √ (D0_m1) | × | √ (D0_m1) |
| G4_D12 | VO_LCDC_D12 | √ | √ | √ | √ (D7_m0) | √ (D5_m0) | √ (D7_m0) |
| G3_D11 | VO_LCDC_D11 | √ | √ | √ | √ (D6_m0) | √ (D4_m0) | √ (D6_m0) |
| G2_D10 | VO_LCDC_D10 | √ | √ | √ | √ (D5_m0) | √ (D3_m0) | √ (D5_m0) |
| G1_D9 | VO_LCDC_D9 | √ | × | × | × | × | × |
| G0_D8 | VO_LCDC_D8 | √ | × | × | × | × | × |
| B7_D7 | VO_LCDC_D7 | √ | √ | √ | √ (D4_m0) | √ (D2_m0) | √ (D4_m0) |
| B6_D6 | VO_LCDC_D6 | √ | √ | √ | √ (D3_m0) | √ (D1_m0) | √ (D3_m0) |
| B5_D5 | VO_LCDC_D5 | √ | √ | √ | √ (D2_m0) | √ (D0_m0) | √ (D2_m0) |
| B4_D4 | VO_LCDC_D4 | √ | √ | √ | √ (D1_m0) | × | √ (D1_m0) |
| B3_D3 | VO_LCDC_D3 | √ | √ | √ | √ (D0_m0) | × | √ (D0_m0) |
| B2_D2 | VO_LCDC_D2 | √ | √ | × | × | × | × |
| B1_D1 | VO_LCDC_D1 | √ | × | × | × | × | × |
| B0_D0 | VO_LCDC_D0 | √ | × | × | × | × | × |

### 3.2 RK3568 {#32-rk3568}

| Nom du composant | Nom de la broche | RGB888 | RGB666 | RGB565 |
| --- | --- | --- | --- | --- |
| DCLK | LCDC_CLK | DCLK | DCLK | DCLK |
| VSYNC | LCDC_VSYNC | VSYNC | VSYNC | VSYNC |
| HSYNC | LCDC_HSYNC | HSYNC | HSYNC | HSYNC |
| DEN | LCDC_DEN | DEN | DEN | DEN |
| R7_D23 | LCDC_D23 | √ | √ | √ |
| R6_D22 | LCDC_D22 | √ | √ | √ |
| R5_D21 | LCDC_D21 | √ | √ | √ |
| R4_D20 | LCDC_D20 | √ | √ | √ |
| R3_D19 | LCDC_D19 | √ | √ | √ |
| R2_D18 | LCDC_D18 | √ | √ | × |
| R1_D17 | LCDC_D17 | √ | × | × |
| R0_D16 | LCDC_D16 | √ | × | × |
| G7_D15 | LCDC_D15 | √ | √ | √ |
| G6_D14 | LCDC_D14 | √ | √ | √ |
| G5_D13 | LCDC_D13 | √ | √ | √ |
| G4_D12 | LCDC_D12 | √ | √ | √ |
| G3_D11 | LCDC_D11 | √ | √ | √ |
| G2_D10 | LCDC_D10 | √ | √ | √ |
| G1_D9 | LCDC_D9 | √ | × | × |
| G0_D8 | LCDC_D8 | √ | × | × |
| B7_D7 | LCDC_D7 | √ | √ | √ |
| B6_D6 | LCDC_D6 | √ | √ | √ |
| B5_D5 | LCDC_D5 | √ | √ | √ |
| B4_D4 | LCDC_D4 | √ | √ | √ |
| B3_D3 | LCDC_D3 | √ | √ | √ |
| B2_D2 | LCDC_D2 | √ | √ | × |
| B1_D1 | LCDC_D1 | √ | × | × |
| B0_D0 | LCDC_D0 | √ | × | × |

### 3.3 RK312X/PX3SE/RK3288/RK3308B/RK3308BS/RK3328/RK3326/PX30/RV1109/RV1126 {#33-rk312xpx3serk3288rk3308brk3308bsrk3328rk3326px30rv1109rv1126}

| Nom du composant | Nom de la broche | RGB888 (MCU) | RGB666 (MCU) | RGB666_CPADHI (MCU) | RGB565 (MCU) | RGB565_CPADHI (MCU) | RGB3x8 (MCU) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | LCDC_CLK/LCD_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | LCDC_VSYNC/LCD_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | LCDC_HSYNC/LCD_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | LCDC_DEN/LCD_DEN | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) |
| R7_D23 | LCDC_D23/LCD_D23 | √ | × | √ | × | √ | × |
| R6_D22 | LCDC_D22/LCD_D22 | √ | × | √ | × | √ | × |
| R5_D21 | LCDC_D21/LCD_D21 | √ | × | √ | × | √ | × |
| R4_D20 | LCDC_D20/LCD_D20 | √ | × | √ | × | √ | × |
| R3_D19 | LCDC_D19/LCD_D19 | √ | × | √ | × | √ | × |
| R2_D18 | LCDC_D18/LCD_D18 | √ | × | √ | × | × | × |
| R1_D17 | LCDC_D17/LCD_D17 | √ | √ | × | × | × | × |
| R0_D16 | LCDC_D16/LCD_D16 | √ | √ | × | × | × | × |
| G7_D15 | LCDC_D15/LCD_D15 | √ | √ | √ | √ | √ | × |
| G6_D14 | LCDC_D14/LCD_D14 | √ | √ | √ | √ | √ | × |
| G5_D13 | LCDC_D13/LCD_D13 | √ | √ | √ | √ | √ | × |
| G4_D12 | LCDC_D12/LCD_D12 | √ | √ | √ | √ | √ | × |
| G3_D11 | LCDC_D11/LCD_D11 | √ | √ | √ | √ | √ | × |
| G2_D10 | LCDC_D10/LCD_D10 | √ | √ | √ | √ | √ | × |
| G1_D9 | LCDC_D9/LCD_D9 | √ | √ | × | √ | × | × |
| G0_D8 | LCDC_D8/LCD_D8 | √ | √ | × | √ | × | × |
| B7_D7 | LCDC_D7/LCD_D7 | √ | √ | √ | √ | √ | √ |
| B6_D6 | LCDC_D6/LCD_D6 | √ | √ | √ | √ | √ | √ |
| B5_D5 | LCDC_D5/LCD_D5 | √ | √ | √ | √ | √ | √ |
| B4_D4 | LCDC_D4/LCD_D4 | √ | √ | √ | √ | √ | √ |
| B3_D3 | LCDC_D3/LCD_D3 | √ | √ | √ | √ | √ | √ |
| B2_D2 | LCDC_D2/LCD_D2 | √ | √ | √ | √ | × | √ |
| B1_D1 | LCDC_D1/LCD_D1 | √ | √ | × | √ | × | √ |
| B0_D0 | LCDC_D0/LCD_D0 | √ | √ | × | √ | × | √ |

### 3.4 RK1808/RV1106 {#34-rk1808rv1106}

| Nom du composant | Nom de la broche | RGB666 (MCU) | RGB565 (MCU) | RGB565 (MCU) | RGB3x8 (MCU) |
| --- | --- | --- | --- | --- | --- |
| DCLK | LCDC_CLK/LCD_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | LCDC_VSYNC/LCD_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | LCDC_HSYNC/LCD_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | LCDC_DEN/LCD_DEN | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) |
| R5_D17 | LCDC_D17/LCD_D17 | √ | × | × | × |
| R4_D16 | LCDC_D16/LCD_D16 | √ | × | × | × |
| R3_D15 | LCDC_D15/LCD_D15 | √ | √ | √ | × |
| R2_D14 | LCDC_D14/LCD_D14 | √ | √ | √ | × |
| R1_D13 | LCDC_D13/LCD_D13 | √ | √ | √ | × |
| R0_D12 | LCDC_D12/LCD_D12 | √ | √ | √ | × |
| G5_D11 | LCDC_D11/LCD_D11 | √ | √ | √ | × |
| G4_D10 | LCDC_D10/LCD_D10 | √ | √ | √ | × |
| G3_D9 | LCDC_D9/LCD_D9 | √ | √ | √ | × |
| G2_D8 | LCDC_D8/LCD_D8 | √ | √ | √ | × |
| G1_D7 | LCDC_D7/LCD_D7 | √ | √ | √ | √ |
| G0_D6 | LCDC_D6/LCD_D6 | √ | √ | √ | √ |
| B5_D5 | LCDC_D5/LCD_D5 | √ | √ | √ | √ |
| B4_D4 | LCDC_D4/LCD_D4 | √ | √ | √ | √ |
| B3_D3 | LCDC_D3/LCD_D3 | √ | √ | √ | √ |
| B2_D2 | LCDC_D2/LCD_D2 | √ | √ | √ | √ |
| B1_D1 | LCDC_D1/LCD_D1 | √ | √ | √ | √ |
| B0_D0 | LCDC_D0/LCD_D0 | √ | √ | √ | √ |

### 3.5 RV1103 {#35-rv1103}

| Nom du composant | Nom de la broche | RGB3x8 (MCU) |
| --- | --- | --- |
| DCLK | LCDC_CLK | DCLK(RS) |
| VSYNC | LCDC_VSYNC | VSYNC(CSN) |
| HSYNC | LCDC_HSYNC | HSYNC(WRN) |
| DEN | LCDC_DEN | DEN(RDN) |
| D7 | LCDC_D7 | √ |
| D6 | LCDC_D6 | √ |
| D5 | LCDC_D5 | √ |
| D4 | LCDC_D4 | √ |
| D3 | LCDC_D3 | √ |
| D2 | LCDC_D2 | √ |
| D1 | LCDC_D1 | √ |
| D0 | LCDC_D0 | √ |

### 3.6 RV1126B-P {#36-rv1126b-p}

RV1126B-P introduit une carte de données pour maintenir le schéma de connexion matérielle de l'ancienne RV1126. Différentes cartes de données orientent les données vers différentes broches matérielles.

Les définitions complètes de la carte de données sont en include/dt-bindings/display/rockchip_vop.h :

```text
/* mcu_data[23:0] */
#define ROCKCHIP_MCU_DATA_MAP_DATA_1x24 0
/*

 * { mcu_data[7:3], 3'b0, mcu_data[2:0], mcu_data[7:5], 2'b0, mcu_data[4:0], 3'b0 }
 * That is:
 *   LCDC_D23 -> MCU_D7_M1
 *   LCDC_D22 -> MCU_D6_M1
 *   LCDC_D21 -> MCU_D5_M1
 *   LCDC_D20 -> MCU_D4_M1
 *   LCDC_D19 -> MCU_D3_M1
 *   LCDC_D18 -> N/A
 *   LCDC_D17 -> N/A
 *   LCDC_D16 -> N/A
 *   LCDC_D15 -> MCU_D2_M1
 *   LCDC_D14 -> MCU_D1_M1

 *   LCDC_D13 -> MCU_D0_M1
 *   LCDC_D12 -> MCU_D7_M0
 *   LCDC_D11 -> MCU_D6_M0
 *   LCDC_D10 -> MCU_D5_M0
 *   LCDC_D9 -> N/A

 *   LCDC_D8 -> N/A
 *   LCDC_D7 -> MCU_D4_M0
 *   LCDC_D6 -> MCU_D3_M0
 *   LCDC_D5 -> MCU_D2_M0
 *   LCDC_D4 -> MCU_D1_M0
 *   LCDC_D3 -> MCU_D0_M0
 *   LCDC_D2 -> N/A
 *   LCDC_D1 -> N/A
 *   LCDC_D0 -> N/A
 */
#define ROCKCHIP_MCU_DATA_MAP_DATA_WITH_DUMMY_0 1
```

Pour RV1126B standard, les connexions MCU par défaut ci-dessous correspondent à ROCKCHIP_MCU_DATA_MAP_DATA_WITH_DUMMY_0.

| Nom du composant | Nom de la broche | RGB888 (MCU) | RGB666 (MCU) | RGB565 (MCU) | RGB3x8 (MCU) | RGB3x6 (MCU) | RGB2x8 (MCU) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | VO_LCDC_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | VO_LCDC_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | VO_LCDC_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | VO_LCDC_DEN | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) |
| R7_D23 | VO_LCDC_D23 | √ | √ | √ | √ (D7_m1) | √ (D5_m1) | √ (D7_m1) |
| R6_D22 | VO_LCDC_D22 | √ | √ | √ | √ (D6_m1) | √ (D4_m1) | √ (D6_m1) |
| R5_D21 | VO_LCDC_D21 | √ | √ | √ | √ (D5_m1) | √ (D3_m1) | √ (D5_m1) |
| R4_D20 | VO_LCDC_D20 | √ | √ | √ | √ (D4_m1) | √ (D2_m1) | √ (D4_m1) |
| R3_D19 | VO_LCDC_D19 | √ | √ | √ | √ (D3_m1) | √ (D1_m1) | √ (D3_m1) |
| R2_D18 | VO_LCDC_D18 | √ | √ | × | × | × | × |
| R1_D17 | VO_LCDC_D17 | √ | × | × | × | × | × |
| R0_D16 | VO_LCDC_D16 | √ | × | × | × | × | × |
| G7_D15 | VO_LCDC_D15 | √ | √ | √ | √ (D2_m1) | √ (D0_m1) | √ (D2_m1) |
| G6_D14 | VO_LCDC_D14 | √ | √ | √ | √ (D1_m1) | × | √ (D1_m1) |
| G5_D13 | VO_LCDC_D13 | √ | √ | √ | √ (D0_m1) | × | √ (D0_m1) |
| G4_D12 | VO_LCDC_D12 | √ | √ | √ | √ (D7_m0) | √ (D5_m0) | √ (D7_m0) |
| G3_D11 | VO_LCDC_D11 | √ | √ | √ | √ (D6_m0) | √ (D4_m0) | √ (D6_m0) |
| G2_D10 | VO_LCDC_D10 | √ | √ | √ | √ (D5_m0) | √ (D3_m0) | √ (D5_m0) |
| G1_D9 | VO_LCDC_D9 | √ | × | × | × | × | × |
| G0_D8 | VO_LCDC_D8 | √ | × | × | × | × | × |
| B7_D7 | VO_LCDC_D7 | √ | √ | √ | √ (D4_m0) | √ (D2_m0) | √ (D4_m0) |
| B6_D6 | VO_LCDC_D6 | √ | √ | √ | √ (D3_m0) | √ (D1_m0) | √ (D3_m0) |
| B5_D5 | VO_LCDC_D5 | √ | √ | √ | √ (D2_m0) | √ (D0_m0) | √ (D2_m0) |
| B4_D4 | VO_LCDC_D4 | √ | √ | √ | √ (D1_m0) | × | √ (D1_m0) |
| B3_D3 | VO_LCDC_D3 | √ | √ | √ | √ (D0_m0) | × | √ (D0_m0) |
| B2_D2 | VO_LCDC_D2 | √ | √ | × | × | × | × |
| B1_D1 | VO_LCDC_D1 | √ | × | × | × | × | × |
| B0_D0 | VO_LCDC_D0 | √ | × | × | × | × | × |

RV1126B-P utilise ROCKCHIP_MCU_DATA_MAP_DATA_1x24 de sorte que la sortie matérielle MCU correspond à la précédente RV1126. Ses connexions sont indiquées ci-dessous:

| Nom du composant | Nom de la broche | RGB888 (MCU) | RGB666 (MCU) | RGB666_CPADHI (MCU) | RGB565 (MCU) | RGB565_CPADHI (MCU) | RGB3x8 (MCU) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | LCDC_CLK/LCD_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | LCDC_VSYNC/LCD_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | LCDC_HSYNC/LCD_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | LCDC_DEN/LCD_DEN | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) | DEN(RDN) |
| R7_D23 | LCDC_D23/LCD_D23 | √ | × | √ | × | √ | × |
| R6_D22 | LCDC_D22/LCD_D22 | √ | × | √ | × | √ | × |
| R5_D21 | LCDC_D21/LCD_D21 | √ | × | √ | × | √ | × |
| R4_D20 | LCDC_D20/LCD_D20 | √ | × | √ | × | √ | × |
| R3_D19 | LCDC_D19/LCD_D19 | √ | × | √ | × | √ | × |
| R2_D18 | LCDC_D18/LCD_D18 | √ | × | √ | × | × | × |
| R1_D17 | LCDC_D17/LCD_D17 | √ | √ | × | × | × | × |
| R0_D16 | LCDC_D16/LCD_D16 | √ | √ | × | × | × | × |
| G7_D15 | LCDC_D15/LCD_D15 | √ | √ | √ | √ | √ | × |
| G6_D14 | LCDC_D14/LCD_D14 | √ | √ | √ | √ | √ | × |
| G5_D13 | LCDC_D13/LCD_D13 | √ | √ | √ | √ | √ | × |
| G4_D12 | LCDC_D12/LCD_D12 | √ | √ | √ | √ | √ | × |
| G3_D11 | LCDC_D11/LCD_D11 | √ | √ | √ | √ | √ | × |
| G2_D10 | LCDC_D10/LCD_D10 | √ | √ | √ | √ | √ | × |
| G1_D9 | LCDC_D9/LCD_D9 | √ | √ | × | √ | × | × |
| G0_D8 | LCDC_D8/LCD_D8 | √ | √ | × | √ | × | × |
| B7_D7 | LCDC_D7/LCD_D7 | √ | √ | √ | √ | √ | √ |
| B6_D6 | LCDC_D6/LCD_D6 | √ | √ | √ | √ | √ | √ |
| B5_D5 | LCDC_D5/LCD_D5 | √ | √ | √ | √ | √ | √ |
| B4_D4 | LCDC_D4/LCD_D4 | √ | √ | √ | √ | √ | √ |
| B3_D3 | LCDC_D3/LCD_D3 | √ | √ | √ | √ | √ | √ |
| B2_D2 | LCDC_D2/LCD_D2 | √ | √ | √ | √ | × | √ |
| B1_D1 | LCDC_D1/LCD_D1 | √ | √ | × | √ | × | √ |
| B0_D0 | LCDC_D0/LCD_D0 | √ | √ | × | √ | × | √ |

Normalement, ni RV1126B ni RV1126B-P ne nécessitent de configuration supplémentaire. Si une modification est nécessaire, elle peut être spécifiée dans DTS.

L'exemple ci-dessous configure RV1126B pour utiliser les connexions matérielles RV1126 précédentes. C'est déjà la valeur par défaut pour RV1126B-P.

```text
&rgb {
   /*

   * RV1126 compatible pin output mode 0.
   * MCU: ROCKCHIP_MCU_DATA_MAP_DATA_1x24
   */
   rockchip,data-map-mode = <0>;
};
```

## 4. Configuration du logiciel {#4-software-configuration}

### 4.1 Afficher les chemins {#41-display-paths}

![Voies RGB/MCU pour VOP 1.0/2.0](/docs/rockchip-rgb-mcu/assets/cn-p15-1.webp)

*Chemins RVB/MCU pour VOP 1.0/2.0*

VOP (Video Output Process) est l'unité de traitement de Rockchip. VOP 1.0 et VOP 2.0 diffèrent principalement en multi-affichage support; voir Rockchip_Developer_Guide_DRM_Display_Driver_CN. Les diagrammes de gauche et de droite montrent les chemins RGB/MCU pour VOP 1.0 et VOP 2.0 respectivement. VOP lit et traite les données d'image à partir du DDR, puis les envoie au RGB/MCU. L'interface convertit l'image en un flux conforme au protocole et la transmet au panneau.

### 4.2 Configuration du panneau {#42-panel-configuration}

Pour le pilote de panneau RGB, voir drivers/gpu/drm/panel/panel-simple.c. Un noeud typique de panneau est:

```text
/ {
   panel: panel {

      compatible = "simple-panel";
      bus-format = <MEDIA_BUS_FMT_RGB888_1X24>;
      backlight = <&backlight>;
      enable-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
      enable-delay-ms = <20>;
      reset-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_LOW>;
      reset-delay-ms = <10>;
      status = "okay";

      display-timings {

         native-mode = <&fx070_dhm11boe_timing>;

         fx070_dhm11boe_timing: timing0 {
           clock-frequency = <50000000>;
           hactive = <1024>;
           vactive = <600>;
           hback-porch = <140>;
           hfront-porch = <160>;
           vback-porch = <20>;
           vfront-porch = <20>;
           hsync-len = <20>;
           vsync-len = <2>;

           hsync-active = <0>;
           vsync-active = <0>;
           de-active = <0>;
           pixelclk-active = <0>;
         };
      };

      port {
         panel_in_rgb: endpoint {
           remote-endpoint = <&rgb_out_panel>;
         };
      };
   };

};

&backlight {
   pwms = <&pwm9 0 25000 0>;
   status = "okay";
};
```

Définissez le format bus en fonction du mode d'affichage du panneau, généralement déterminé à partir de ses définitions de broches de feuille de données et de la prise en charge du mode d'affichage du pilote-IC. Les macros DTS sont définies dans include/uapi/linux/media-bus-format.h. Leurs cartes matérielles sont les suivantes :

| Mode d'affichage | Format des autobus | Cycles par pixel |
| --- | --- | --- |
| RGB888 (24bit) | MEDIA_BUS_FMT_RGB888_1X24 | 1 |
| RGB666 (18bit) | MEDIA_BUS_FMT_RGB666_1X18 | 1 |
| RGB666_CPADHI (18bit) | MEDIA_BUS_FMT_RGB666_1X24_CPADHI | 1 |
| RGB565 (16 bits) | MEDIA_BUS_FMT_RGB565_1X16 | 1 |
| RGB565_CPADHI (16 bits) | MEDIA_BUS_FMT_RGB565_1X24_CPADHI | 1 |
| RGB3x8 (8bit) | MEDIA_BUS_FMT_RGB888_3X8 MEDIA_BUS_FMT_RGB888_3X8 | 3 |
| RGB4x8(8bit) | MEDIA_BUS_FMT_RGB888_DUMMY_4X8 MEDIA_BUS_FMT_BGR888_DUMMY_4X8 | 4 |

Modifier la configuration des pwms du nœud arrière pour correspondre au câblage réel. Assurez-vous que le rétroéclairage est allumé avant d'afficher une image. Voir Rockchip_Developer_Guide_Linux_PWM_CN.

Configurez Enable-gpios/reset-gpios et Enable-delay-ms/reset-delay-ms/prepare-delay-ms/unprepare-delay-ms/disable-delay-ms en fonction des exigences d'alimentation/de réinitialisation du panneau et du circuit matériel réel.

Facultatif : activez l'alimentation du panneau de commande normalement. Sa configuration GPIO dépend du circuit d'alimentation.

Facultatif : le panneau expose généralement une broche de réinitialisation et décrit les conditions de réinitialisation dans sa fiche technique. La configuration GPIO dépend du circuit de réinitialisation.

Facultatif : configurez enable-delay-ms/reset-delay-ms/prepare-delay-ms/unprepare-delay-ms/disable-delay-ms en fonction de la puissance/réinitialisation/synchronisation du signal de la fiche technique.

La fiche technique du panneau recommande des valeurs d'affichage-timings. Ils peuvent être ajustés dans les limites minimales/maximales spécifiées pour la demande. La fiche technique suivante correspond au nœud du panneau d'exemple:

![Tableau de chronométrage du panneau d'origine](/docs/rockchip-rgb-mcu/assets/cn-p17-1.webp)

*Exemple original de tableau de synchronisation des panneaux*

| Mode | Paramètre | Symbole | Min. | Tapez | Max. | Unité | Remarque |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DE | Horloge à points | 1/tCLK | 45 | 51.2 | 57 | MHz |  |
| DE | Service d'impulsion DCLK | Tcwh | 40 | 50 | 60 | % |  |
| DE | Total horizontal | tH | 1324 | 1344 | 1364 | tCLK |  |
| DE | Efficace horizontalement | tHA |  | 1024 |  | tCLK |  |
| DE | Blanc horizontal | tHB | 300 | 320 | 340 | tCLK |  |
| DE | Total vertical | tV | 625 | 635 | 645 | tH |  |
| DE | Efficace verticalement | tVA |  | 600 |  | tH |  |
| DE | Blanc vertical | tVB | 25 | 35 | 45 | tH |  |
| SYNC | Total horizontal | TH | 1324 | 1344 | 1364 | tCLK |  |
| SYNC | Largeur d'impulsion horizontale | Thpw |  | 20 | - | tCLK | thb + thpw = 160DCLK (fixe) |
| SYNC | Porche arrière horizontal | Thb |  | 140 | - | tCLK | thb + thpw = 160DCLK (fixe) |
| SYNC | Porche horizontal | Thfp | 140 | 160 | 180 | tCLK |  |
| SYNC | Efficace horizontalement | THA |  | 1024 |  | tCLK |  |
| SYNC | Total vertical | TV | 625 | 635 | 645 | e |  |
| SYNC | Largeur d'impulsion verticale | Tvpw |  | 3 | - | e | tvpw + tvb = 23 (fixe) |
| SYNC | Porche arrière vertical | Télévision | - | 20 | - | e | tvpw + tvb = 23 (fixe) |
| SYNC | Porche vertical | TVFP | 2 | 12 | 22 | e |  |
| SYNC | Verticale valide | télévision |  | 600 |  | e |  |

La structure et les descriptions des membres de la DRM display_timing sont en include/video/display_timing.h:

```text
/*
 * Single "mode" entry. This describes one set of signal timings a display can
 * have in one setting. This struct can later be converted to struct videomode

 * (see include/video/videomode.h). As each timing_entry can be defined as a
 * range, one struct display_timing may become multiple struct videomodes.
 *
 * Example: hsync active high, vsync active low
 *
 *            Active Video
 * Video ______________________XXXXXXXXXXXXXXXXXXXXXX_____________________
 *  |<- sync ->|<- back ->|<----- active ----->|<- front ->|<- sync..
 *  |    |  porch |        |  porch |
 *
 * HSync _|¯¯¯¯¯¯¯¯¯¯|___________________________________________|¯¯¯¯¯¯¯¯¯
 *

 * VSync ¯|__________|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|_________
 */
struct display_timing {
   struct timing_entry pixelclock;

   struct timing_entry hactive; /* hor. active video */
   struct timing_entry hfront_porch; /* hor. front porch */
   struct timing_entry hback_porch; /* hor. back porch */
   struct timing_entry hsync_len; /* hor. sync len */

   struct timing_entry vactive; /* ver. active video */
   struct timing_entry vfront_porch; /* ver. front porch */
   struct timing_entry vback_porch; /* ver. back porch */

   struct timing_entry vsync_len; /* ver. sync len */

   enum display_flags flags; /* display flags */
};
```

Pour RVB/MCU, la fréquence d'horloge dans les timings d'affichage détermine la fréquence d'images de sortie VOP. Le calcul utilise les propriétés de synchronisation DRM htotal et vtotal. Un extrait suit ; voir include/drm/drm_modes.h pour plus de détails.

Le calcul du taux d'image est implémenté par drm_mode_vrefresh() dans drivers/gpu/drm/drm_modes.c. Avec le taux de trame indiqué par fr, la formule est:

```text
fr = clock / (htotal * vtotal)
```

```text
/**
 * struct drm_display_mode - DRM kernel-internal display mode structure

 * @hdisplay: horizontal display size
 * @hsync_start: horizontal sync start
 * @hsync_end: horizontal sync end
 * @htotal: horizontal total size
 * @hskew: horizontal skew?!
 * @vdisplay: vertical display size
 * @vsync_start: vertical sync start
 * @vsync_end: vertical sync end
 * @vtotal: vertical total size
 * @vscan: vertical scan?!
......
 *

 * The horizontal and vertical timings are defined per the following diagram.
 *
 * ::
 *
 *
 *          Active           Front      Sync       Back
 *         Region           Porch                  Porch
 *   <-----------------------><----------------><-------------><-------------->
 *    //////////////////////|
 *    ////////////////////// |
 *   ////////////////////// |.................. ................
 *                                  _______________

 *   <----- [hv]display ----->
 *   <------------- [hv]sync_start ------------>
 *   <--------------------- [hv]sync_end --------------------->
 *   <-------------------------------- [hv]total ----------------------------->*
 *
......
 */

/**
 * drm_mode_vrefresh - get the vrefresh of a mode
 * @mode: mode
 *
 * Returns:

 * @modes's vrefresh rate in Hz, rounded to the nearest integer. Calculates the
 * value first if it is not yet set.
 */
int drm_mode_vrefresh(const struct drm_display_mode *mode)
{
   unsigned int num, den;

   if (mode->htotal == 0 || mode->vtotal == 0)
      return 0;

   num = mode->clock;
   den = mode->htotal * mode->vtotal;


   if (mode->flags & DRM_MODE_FLAG_INTERLACE)
      num *= 2;
   if (mode->flags & DRM_MODE_FLAG_DBLSCAN)
      den *= 2;
   if (mode->vscan > 1)
      den *= mode->vscan;

   return DIV_ROUND_CLOSEST_ULL(mul_u32_u32(num, 1000), den);
}
EXPORT_SYMBOL(drm_mode_vrefresh);
```

#### 4.2.1 Initialisation SPI {#421-spi-initialization}

Certains panneaux RVB nécessitent des commandes d'initialisation via SPI. drivers/gpu/drm/panel/panel-simple.c prend en charge le protocole d'interface série 3 fils 9 bits :

![Protocole d'initialisation SPI 9 bits à trois fils](/docs/rockchip-rgb-mcu/assets/cn-p20-1.webp)

*Protocole d'initialisation SPI 9 bits à trois fils*

Le matériel Rockchip SPI prend en charge les unités de transfert de 4/8/16 bits, alors que ce protocole utilise 9 bits. Par conséquent, Panel-Simple implémente SPI via le bit-banging GPIO.

Configuration typique pour le noyau 5.10 et versions ultérieures :

```text
spi_gpio: spi-gpio {
   compatible = "spi-gpio";

   #address-cells = <0x1>;
   #size-cells = <0x0>;
   pinctrl-names = "default";
   pinctrl-0 = <&spi_gpio_pins>;
   spi-delay-us = <10>;
   status = "okay";

   sck-gpios = <&gpio4 RK_PA5 GPIO_ACTIVE_HIGH>;
   miso-gpios = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;
   mosi-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_HIGH>;
   cs-gpios = <&gpio4 RK_PA4 GPIO_ACTIVE_HIGH>;
   num-chipselects = <1>;


   /*
   * 320x480 RGB/MCU screen K350C4516T
   */
   panel: panel {
      compatible = "simple-panel-spi";
      reg = <0>;
      bus-format = <MEDIA_BUS_FMT_RGB666_1X18>;
      backlight = <&backlight>;
      enable-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
      enable-delay-ms = <20>;
      reset-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_LOW>;
      reset-delay-ms = <10>;

      prepare-delay-ms = <20>;
      unprepare-delay-ms = <20>;
      disable-delay-ms = <20>;
      init-delay-ms = <10>;
      width-mm = <217>;
      height-mm = <136>;
      rockchip,cmd-type = "spi";

      status = "okay";

      // type:0 is cmd, 1 is data
      panel-init-sequence = [
         /* type delay num val1 val2 val3 */
         00 00 01 e0
         01 00 01 00
         ......
         00 78 01 11
         00 00 01 29
      ];


      panel-exit-sequence = [
         //type delay num val1 val2 val3
         00 0a 01 28
         00 78 01 10
      ];

      display-timings {
         native-mode = <&kd050fwfba002_timing>;

         kd050fwfba002_timing: timing0 {
           /*
            * 10453500 for RGB666(18bit)
            */

           clock-frequency = <10453500>;
           hactive = <320>;
           vactive = <480>;
           hback-porch = <10>;
           hfront-porch = <5>;
           vback-porch = <10>;
           vfront-porch = <5>;
           hsync-len = <10>;
           vsync-len = <10>;
           hsync-active = <0>;
           vsync-active = <0>;
           de-active = <0>;

           pixelclk-active = <1>;
         };
      };

      port {
         panel_in_rgb: endpoint {
           remote-endpoint = <&rgb_out_panel>;
         };
      };
   };
};
```

Activer CONFIG_SPI_GPIO et configurer sck-gpios, miso-gpios, mosi-gpios et

cs-gpios selon le matériel; voir drivers/spi/spi-gpio.c. Le nœud du panneau est essentiellement le même que ci-dessus, avec ces points:

Changer compatible en "simple-panel-spi".

Réglez rockchip, cmd-type sur "spi".

Remplissez panel-init-sequence/panel-exit-sequence avec les séquences init/deinit appropriées.

Pour le noyau 4.19 et précédent, SPI RGB SDI/SCL/CS est émulé directement par GPIO dans un simple panneau sans pilote SPI tiers. Notez que SDI n'est pas supporté : la propriété DTS nommée SDI fait référence à SDO matériel, une typo dans la version initiale. Exemple :

```text
panel: panel {
   compatible = "simple-panel";

   ......
   spi-sdi-gpios = <&gpio1 RK_PC7 GPIO_ACTIVE_HIGH>;
   spi-scl-gpios = <&gpio1 RK_PD0 GPIO_ACTIVE_HIGH>;
   spi-cs-gpios = <&gpio1 RK_PD1 GPIO_ACTIVE_HIGH>;
   ......
   rockchip,cmd-type = "spi";

   /* type:0 is cmd, 1 is data */
   panel-init-sequence = [
      /* type delay num val1 val2 val3 */
       00  00 01 e0
       ......
       00  78 01 11

       00  00 01 29
   ];

   panel-exit-sequence = [
      /* type delay num val1 val2 val3 */
      00 0a 01 28
      00 78 01 10
   ];
   ......
};
```

Configurations de référence SPI RGB par version du noyau :

noyau 4.19 et versions antérieures : arch/arm64/boot/dts/rockchip/rk3308-evb-ext-v10.dtsi

noyau 5.10 et versions ultérieures : arch/arm64/boot/dts/rockchip/rk3562-evb1-lp4x-v10-rgb-k350c4516t.dts

### 4.3 Interface RVB {#43-rgb-interface}

Le pilote RGB est drivers/gpu/drm/rockchip/rockchip_rgb.c. Configuration DTS de référence:

```text
&rgb {
   status = "okay";

   pinctrl-0 = <&rgb666_pins>;
   ports {
      port@1 {
         reg = <1>;


         rgb_out_panel: endpoint {
           remote-endpoint = <&panel_in_rgb>;
         };
      };
   };
};

//VOP 1.0
&rgb_in_vop {
   status = "okay";
};


//VOP 2.0
&rgb_in_vp0 {
   status = "okay";
};
```

La configuration du noeud RGB diffère entre VOP 1.0 et VOP 2.0. Configurations de référence:

VOP 1.0 : arch/arm/boot/dts/rv1106-evb-ext-rgb-v10.dtsi.

VOP 2.0 : arch/arm64/boot/dts/rockchip/rk3562-evb1-lp4x-v10-rgb-FX070-DHM11BOE-A.dts.

Choisissez pinctrl en fonction des connexions matérielles réelles. Les définitions de l'ordre des broches sont en rkxxxx-pinctrl.dtsi/rvxxxx-pinctrl.dtsi.

### 4.4 Interface microcontrôleur {#44-mcu-interface}

L'interface MCU et les pilotes de panneaux MCU sont en drivers/gpu/drm/rockchip/rockchip_rgb.c. Le DTS est essentiellement le même que pour RGB, avec une sélection et un calendrier supplémentaires en mode MCU. Configuration de référence:

```text
&rgb {
   status = "okay";

   rockchip,data-sync-bypass;
   pinctrl-names = "default";
   /*
   * rgb3x8_pins_m0/rgb3x8_pins_m1 for RGB3x8(8bit)
   * rgb565_pins for RGB565(16bit)
   */
   pinctrl-0 = <&rgb565_pins>;

   /*
   * 320x480 RGB/MCU screen K350C4516T
   */
   mcu_panel: mcu-panel {
      /*

      * MEDIA_BUS_FMT_RGB888_3X8 for RGB3x8(8bit)
       * MEDIA_BUS_FMT_RGB565_1X16 for RGB565(16bit)
       */
      bus-format = <MEDIA_BUS_FMT_RGB565_1X16>;

      backlight = <&backlight>;
      enable-gpios = <&gpio1 RK_PA3 GPIO_ACTIVE_LOW>;
      enable-delay-ms = <20>;
      reset-gpios = <&gpio1 RK_PA4 GPIO_ACTIVE_LOW>;
      reset-value = <0>;
      reset-delay-ms = <10>;
      prepare-delay-ms = <20>;
      unprepare-delay-ms = <20>;
      disable-delay-ms = <20>;
      init-delay-ms = <10>;
      width-mm = <217>;
      height-mm = <136>;


      // type:0 is cmd, 1 is data
      panel-init-sequence = [
         //type delay num val1 val2 val3
          ......
          01  00 01 55 /*
                       * interface pixel format:
                       * 66 for RGB3x8(8bit)
                       * 55 for RGB565(16bit)
                       */
          ......
          01  00 01 a0 /*
                       * frame rate control:

                       * 70 (45hz) for RGB3x8(8bit)
                       * a0 (60hz) for RGB565(16bit)
                       */
          ......
          01  00 01 02 /*
                       * display function control:
                       * 32 for RGB
                       * 02 for MCU
                       */
          00  78 01 11
          00  32 01 29
          00  00 01 2c

      ];

      panel-exit-sequence = [
         //type delay num val1 val2 val3
          00  0a 01 28
          00  78 01 10
      ];

      display-timings {
         native-mode = <&kd050fwfba002_timing>;

         kd050fwfba002_timing: timing0 {
            /*
             * 7840125 for frame rate 45Hz
             * 10453500 for frame rate 60Hz
             */

            clock-frequency = <10453500>;
            hactive = <320>;
            vactive = <480>;
            hback-porch = <10>;
            hfront-porch = <5>;
            vback-porch = <10>;
            vfront-porch = <5>;
            hsync-len = <10>;
            vsync-len = <10>;
            hsync-active = <0>;
            vsync-active = <0>;
            de-active = <0>;

            pixelclk-active = <1>;
         };
      };

      port {
            panel_in_rgb: endpoint {
               remote-endpoint = <&rgb_out_panel>;
            };
         };
      };

      ports {
         rgb_out: port@1 {

            reg = <1>;
            #address-cells = <1>;
            #size-cells = <0>;

            rgb_out_panel: endpoint@0 {
               reg = <0>;
               remote-endpoint = <&panel_in_rgb>;
            };
         };
      };
   };
};


//VOP 1.0
&rgb_in_vop {
   status = "okay";
};

&vop {
   status = "okay";

   /*
    * Default config is as follows:
    *
    * mcu-pix-total = <9>;
   * mcu-cs-pst = <1>;
   * mcu-cs-pend = <8>;
   * mcu-rw-pst = <2>;

   * mcu-rw-pend = <5>;
   * mcu-hold-mode = <0>; // default set to 0
   *
   * To increase the frame rate, reduce all parameters because
   * the max dclk rate of mcu is 150M in rv1103/rv1106.
   */
   mcu-timing {
      mcu-pix-total = <5>;
      mcu-cs-pst = <1>;
      mcu-cs-pend = <4>;
      mcu-rw-pst = <2>;
      mcu-rw-pend = <3>;


      mcu-hold-mode = <0>; // default set to 0
   };
};

//VOP 2.0
&rgb_in_vp0 {
   status = "okay";
};

&vp0 {
   status = "okay";


   /*
   * Default config is as follows:
   *
   * mcu-pix-total = <9>;
   * mcu-cs-pst = <1>;
   * mcu-cs-pend = <8>;
   * mcu-rw-pst = <2>;
   * mcu-rw-pend = <5>;
   * mcu-hold-mode = <0>; // default set to 0
   *
   * To increase the frame rate, reduce all parameters because
   * the max dclk rate of mcu is 150M in rk3562.

   */
   mcu-timing {
      mcu-pix-total = <5>;
      mcu-cs-pst = <1>;
      mcu-cs-pend = <4>;
      mcu-rw-pst = <2>;
      mcu-rw-pend = <3>;

      mcu-hold-mode = <0>; // default set to 0
   };
};
```

La configuration des nœuds MCU diffère entre VOP 1.0 et VOP 2.0. Configurations de référence:

VOP 1.0 : arch/arm/boot/dts/rv1106-evb-ext-mcu-v10.dtsi.

VOP 2.0 : arch/arm64/boot/dts/rockchip/rk3562-evb1-lp4x-v10-mcu-k350c4516t.dts. Le pilote sélectionne MCU ou RVB à l'aide de rockchip, data-sync-bypass sous le nœud RVB. Sans la propriété, RVB est la valeur par défaut ; l’activer sélectionne MCU.

Pour le noyau-5.10 et plus tard, placer le panneau MCU sous le noeud rgb. Pour le noyau-4.19 et plus tôt, initialisez-le par simple panneau comme un noeud indépendant. Lorsque vous déplacez un noeud de panneau à partir du simple panneau sous rgb, notez:

Nommez le nœud mcu-panel ; le pilote utilise ce nom pour identifier et analyser les paramètres du panneau MCU.

La propriété compatible peut être supprimée ; ce n'est pas obligatoire.

Un panneau MCU a généralement besoin d'une séquence d'initialisation pour le mode d'affichage, le format pixel et le taux d'image (selon son IC de pilote), et d'une séquence de déinitialisation pour l'éteindre ou entrer en mode faible puissance. Pour la séquence de panneaux init et la séquence de panneaux exit:

Le fabricant du panneau fournit la séquence, qui doit généralement être convertie d'un fichier C en DTS.

Chaque ligne de séquence contient, de gauche à droite : le type de commande cmd/data, le délai en ms, la longueur des données en octets et les données.

Le taux de trame est normalement configuré pendant l'initialisation de la séquence et doit correspondre au taux calculé dans la configuration du panneau. L'exemple du manuel pilote-IC indique:

![Table de registre originale FRMCTR1 frame-rate-control](/docs/rockchip-rgb-mcu/assets/cn-p27-1.webp)

*Tableau original de registre de la vitesse de l'image FRMCTR1*

| FRMCTR1 (B1h) | D/CX | RDX | WRX | D[23:8] | D7..D0 | HEX |
| --- | --- | --- | --- | --- | --- | --- |
| Commande | 0 | 1 | ↑ | XX | 1 0 1 1 0 0 0 1 | B1h |
| 1er paramètre | 1 | 1 | ↑ | XX | FRS[3:0] / 0 / 0 / DIVA[1:0] | B0h |
| 2ème paramètre | 1 | 1 | ↑ | XX | 0 / 0 / 0 / RTNA[4:0] | 11h |

![Extrait original de la cartographie FRS/frame-rate](/docs/rockchip-rgb-mcu/assets/cn-p27-2.webp)

*Extrait original du mappage FRS/frame-rate*

| FRS[3:0] | CNT | Hz / TE OFF (R34h) | Hz / TE activé (R35h), VBP+VFP &lt;24 |
| --- | --- | --- | --- |
| 0000 | 37 | 28.78 | 27.64 |
| 0001 | 35 | 30.38 | 29.17 |
| 0010 | 33 | 32.17 | 30.89 |
| 0011 | 31 | 34.18 | 32.82 |
| 0100 | 29 | 36.46 | 35.01 |
| 0101 | 27 | 39.06 | 37.51 |
| 0110 | 25 | 42.07 | 40.40 |
| 0111 | 23 | 45.57 | 43.76 |
| 1000 | 21 | 49.71 | 47.74 |
| 1001 | 19 | 54.69 | 52.52 |
| 1010 | 17 | 60.76 | 58.35 |
| 1011 | 15 | 68.36 | 65.65 |
| 1100 | 13 | 78.13 | 75.03 |
| 1101 | 11 | 91.15 | 87.53 |

mcu-timing configure les signaux de contrôle en mode normal CSN/WEN/REN. Ses propriétés correspondent aux intervalles ci-dessous. Les exigences détaillées en matière de synchronisation et d'intervalle proviennent de la fiche technique du panneau utilisé dans l'exemple DTS. Ce qui suit explique comment configurer le timing MCU et la fréquence d'horloge dans les timings d'affichage.

![MCU temps de contrôle-signal en mode normal](/docs/rockchip-rgb-mcu/assets/cn-p28-1.webp)

*Synchronisation du signal de commande en mode normal MCU*

![Calendrier d'écriture/de lecture du groupe](/docs/rockchip-rgb-mcu/assets/cn-p28-2.webp)

*Temporisation d'écriture/lecture du panneau*

![Exigences initiales de temps pour le pilote du panneau-IC](/docs/rockchip-rgb-mcu/assets/cn-p29-1.webp)

*Exigences de synchronisation du pilote de panneau d'origine-IC*

| Signal | Symbole | Paramètre | Min. | Max. | Unité | Descriptif |
| --- | --- | --- | --- | --- | --- | --- |
| DCX | goûter | Temps de configuration de l'adresse | 0 | - | ns | - |
| DCX | que | Temps de maintien de l'adresse (écriture/lecture) | 0 | - | ns | - |
| CSX | tchw | CSX largeur d'impulsion élevée | 0 | - | ns | - |
| CSX | tcs | Configuration de la sélection de puce (écriture) | 15 | - | ns | - |
| CSX | trcs | Configuration de sélection de puce (lecture de l'ID) | 45 | - | ns | - |
| CSX | trcsfm | Configuration de sélection de puce (lire FM) | 355 | - | ns | - |
| CSX | tcsf | Attente de sélection de puce (écriture/lecture) | 0 | - | ns | - |
| WRX | twc | Cycle d'écriture | 30 | - | ns | - |
| WRX | putain | Contrôle d'écriture haute durée | 15 | - | ns | - |
| WRX | tournoyer | Contrôle d'écriture de faible durée | 15 | - | ns | - |
| RDX (FM) | trcfm | Cycle de lecture (FM) | 450 | - | ns | Lire la mémoire d'image |
| RDX (FM) | trdhfm | Contrôle de lecture haute durée (FM) | 90 | - | ns | Lire la mémoire d'image |
| RDX (FM) | trdlfm | Contrôle de lecture faible durée (FM) | 355 | - | ns | Lire la mémoire d'image |
| RDX (ID) | trc | Cycle de lecture (ID) | 160 | - | ns | Lire les données d'identification |
| RDX (ID) | trdh | Contrôle de lecture haute durée | 90 | - | ns | Lire les données d'identification |
| RDX (ID) | trdl | Contrôle de lecture faible durée | 45 | - | ns | Lire les données d'identification |
| DB[23:0], DB[17:0], DB[15:0], DB[8:0], DB[7:0] | tdst | Configuration des données d'écriture | 10 | - | ns | Maximum : CL=30pF ; minimum : CL=8pF |
| DB[23:0], DB[17:0], DB[15:0], DB[8:0], DB[7:0] | tdht | Conservation des données d'écriture | 10 | - | ns | Maximum : CL=30pF ; minimum : CL=8pF |
| DB[23:0], DB[17:0], DB[15:0], DB[8:0], DB[7:0] | trat | Accès en lecture | - | 40 | ns | Maximum : CL=30pF ; minimum : CL=8pF |
| DB[23:0], DB[17:0], DB[15:0], DB[8:0], DB[7:0] | trafm | Accès en lecture | - | 340 | ns | Maximum : CL=30pF ; minimum : CL=8pF |
| DB[23:0], DB[17:0], DB[15:0], DB[8:0], DB[7:0] | foulé | Désactivation de la sortie de lecture | 20 | 80 | ns | Maximum : CL=30pF ; minimum : CL=8pF |

Que le total soit mcu-pix-total en mcu-timing. La fiche technique du panneau exige que l'intervalle MCU_PIX_TOTAL ne soit pas plus court que tmin:

La fiche technique du panneau donne twc = 40, tandis que la fiche technique du pilote-IC donne twc = 30 ; utilisez la plus grande valeur.

```text
tmin = T_CHW + T_AST + T_WC + T_CHW = 40 ns
```

Le panneau d'exemple prend en charge MEDIA_BUS_FMT_RGB888_3X8 et MEDIA_BUS_FMT_RGB565_1X16. Laissez cpp indiquer Cycles Par Pixel, le nombre de cycles utilisés pour transmettre un pixel (voir Configuration du panneau). Leurs taux de trame maximaux théoriques, frs-max et frp-max, sont:

```text
fr < 1000000000 / (htotal * ptotal * cpp * tmin)
htotal = hactive + hback-porch + hfront-porch + hsync-len = 345
vtotal = vactive + vback-porch + vfront-porch + vsync-len = 505
fr_s-max < 1000000000 / (345 * 505 * 3 * 40) ≈ 47.83 Hz
fr_p-max < 1000000000 / (345 * 505 * 1 * 40) ≈ 143.49 Hz
```

Note éditoriale : la formule source générale utilise `ptotal`, mais la substitution numérique utilise `505` (le `vtotal` indiqué). Les deux sont conservés sans corriger silencieusement la formule.

La source sélectionne donc frs = 45(Hz) pour le rgb3x8 série et frp = 60(Hz) pour le rgb1x16 parallèle.

Ci-dessous, le suffixe s signifie série et le suffixe p signifie parallèle.

Les valeurs de fréquence d'horloge dans les timings d'affichage sont :

```text
clock_s = fr_s * htotal * vtotal = 45 * 345 * 505 = 7840125
clock_p = fr_p * htotal * vtotal = 60 * 345 * 505 = 10453500
```

Chaque plate-forme limite la valeur de MCU dclk. Voir mcu_max_dclk_rate dans drivers/gpu/drm/rockchip/rockchip_rgb.c; elle est normalement de 150000000 Hz. La vérification est implémentée dans rockchip_rgb_encoder_mode_valid().

En utilisant dclkmax et la fréquence d'images fr configurée dans la séquence d'initialisation (normalement 60 Hz), calculez le ptotal maximum :

```text
ptotal_max < dclk_max / (cpp * clock) - 1
ptotal_s-max < 150000000 / (3 * 7840125) - 1 ≈ 5.38
ptotal_p-max < 150000000 / (1 * 10453500) - 1 ≈ 13.35
```

Choisissez la valeur la plus petite, ptotal = 5, et déterminez les valeurs de synchronisation mcu restantes à partir du chronogramme.

Enfin, validez les valeurs réelles calculées par rapport aux exigences de synchronisation de la fiche technique.

Le dclk réel du MCU n'est pas simplement une fréquence d'horloge issue des horaires d'affichage ; cela dépend également du mcu-pix-total dans le mcu-timing et des cycles par pixel :

```text
dclk = clock * cpp * (ptotal + 1)
dclk_s = 7840125 * 3 * 6 = 141122250
dclk_p = 10453500 * 1 * 6 = 62721000
```

Les deux valeurs de dclk restent en dessous de dclkmax. Les durées réelles de MCU_PIX_TOTAL sont:

```text
t_s = (ptotal + 1) * 1000000000 / dclk_s ≈ 42.52 ns
t_p = (ptotal + 1) * 1000000000 / dclk_p ≈ 95.66 ns
```

Les deux durées MCU_PIX_TOTAL t satisfont à l'exigence de dépasser 40 ns.

#### 4.4.1 Synchronisation du contournement du MCU {#441-mcu-bypass-timing}

Les plates-formes MCU précoces comme RK3308 et PX30 utilisent le même timing pour les modes de contournement et les modes normaux. À partir de RK3562, la conception IC a été optimisée et le pilote fournit un délai de contournement par défaut pour la plupart des besoins d'écriture/de lecture. Voir les définitions de vop_mcu_bypass_cfg dans drivers/gpu/drm/rockchip/rockchip_vop_reg.c et drivers/gpu/drm/rockchip/rockchip_vop2_reg.c, par exemple:

```text
static struct rockchip_mcu_timing rk3506_mcu_bypass_timing = {
   .mcu_pix_total = 26,
   .mcu_cs_pst = 3,

   .mcu_cs_pend = 24,
   .mcu_rw_pst = 6,
   .mcu_rw_pend = 15,
};

static const struct vop_mcu_bypass_cfg rk3506_mcu_bypass_cfg = {
   .timing = &rk3506_mcu_bypass_timing,
   .dclk_rate = 120000000,
};
```

Si le timing de contournement par défaut ne répond pas aux exigences de l'application, spécifiez-le dans DTS ; voir arch/arm/boot/dts/rk3506g-evb1-v10-mcu-k350c4516t.dts :

```text
&vop {
   mcu-timing {

      mcu-pix-total = <5>;
      mcu-cs-pst = <1>;
      mcu-cs-pend = <4>;
      mcu-rw-pst = <2>;
      mcu-rw-pend = <3>;

      mcu-hold-mode = <0>;
   };

   mcu-bypass-timing {
      mcu-pix-total = <9>;
      mcu-cs-pst = <1>;
      mcu-cs-pend = <8>;

      mcu-rw-pst = <2>;
      mcu-rw-pend = <7>;

      mcu-hold-mode = <0>;
   };
};
```

Le mode Bypass peut inclure des lectures MCU. Les limites minimales de synchronisation de lecture sont normalement supérieures aux limites de synchronisation d'écriture (voir l'exemple de fiche technique précédent), de sorte que la synchronisation de contournement mcu est généralement calculée à partir des limites de lecture pour satisfaire à la fois les exigences d'écriture et de lecture.

#### 4.4.2 Écriture/lecture de trame MCU {#442-mcu-frame-writeread}

En mode normal du MCU, l'écriture/lecture de trame permet d'échanger des commandes entre l'hôte et le panneau entre les trames, par exemple la lecture des registres d'état ou la modification de la position de départ de l'affichage. Il est couramment utilisé dans les tests de contrainte électrostatique ou pour les panneaux nécessitant une mise à jour du démarrage de l'affichage par image.

Activer la fonction en configurant la séquence panneau-cadre dans DTS. Voir arch/arm/boot/dts/rk3506g-evb1-v10-mcu-k350c4516t.dts:

```text
&rgb {
   ......
   mcu_panel: mcu-panel {

      ......
      panel-frame-sequence = [
         //type delay num val1 val2 val3
          00  00 01 0a
          02  00 01 0a
          02  00 01 0a
          00  00 01 2c
      ];
      ......
   };
   ......
};
```

L'écriture/lecture inter-frame est implémentée en drivers/gpu/drm/rockchip/rockchip_rgb.c :

```text
static void mcu_interframe_work_func(struct work_struct *work)
{
   struct rockchip_mcu_panel *mcu_panel =

      container_of(work, struct rockchip_mcu_panel, interframe_work);
   struct drm_panel *panel = &mcu_panel->base;
   struct drm_display_mode *mode = mcu_panel->desc->mode;
   struct drm_crtc *crtc = mcu_panel->encoder->crtc;
   u32 timeout = DIV_ROUND_CLOSEST_ULL(1000, drm_mode_vrefresh(mode));
   int ret;

   ret = rockchip_drm_wait_vact_end(crtc, timeout);
   if (ret) {
      DRM_DEV_ERROR(panel->dev, "wairt vact end timed out\n");
      return;
   }


   ret = rockchip_mcu_panel_xfer_mcu_cmd_seq(mcu_panel, mcu_panel->desc->frame_seq);
   if (ret) {
      DRM_DEV_ERROR(panel->dev, "failed to send frame cmds seq\n");
      return;
   }

   schedule_work(&mcu_panel->interframe_work);
};
```

Pour les exigences d’application spécifiques, modifiez l’implémentation de l’élément de travail ci-dessus.

## 5. Procédure de débogage {#5-debugging-procedure}

1\. Vérifier les connexions matérielles de chaque broche RGB/MCU. Les cartes des broches peuvent différer d'une plate-forme à l'autre; voir

Connexions matérielles ci-dessus.

![Exemple de connexions RGB/MCU](/docs/rockchip-rgb-mcu/assets/cn-p33-1.webp)

*Exemple de connexions de broches RVB/MCU*

2\. Utilisez la fiche technique du panneau pour configurer la polarité d'activation/réinitialisation, le séquencement d'alimentation et le canal PWM du rétroéclairage. Pour les panneaux MCU, configurez également la séquence d'initialisation correcte.

![Exemple de réinitialisation, d'activation et de rétroéclairage Connexions PWM](/docs/rockchip-rgb-mcu/assets/cn-p33-2.webp)

*Exemple de réinitialisation, d'activation et de rétroéclairage des connexions PWM*

3\. Avec le rétroéclairage allumé, vérifiez à nouveau les niveaux d'activation/réinitialisation. Si les mesures sont toujours inattendues, vérifiez que iomux sélectionne correctement GPIO.

## 6. Questions communes {#6-common-issues}

### 6.1 RVB/MCU affiche une image avec du bruit ou un désalignement {#61-rgbmcu-displays-an-image-with-noise-or-misalignment}

Essayez d'inverser la polarité dclk en utilisant pixelclk-active sous display-timings. Cela modifie la phase relative de dclk et des données.

```text
display-timings {
   native-mode = <&fx070_dhm11boe_timing>;


   fx070_dhm11boe_timing: timing0 {
      clock-frequency = <50000000>;
      hactive = <1024>;
      vactive = <600>;
      hback-porch = <140>;
      hfront-porch = <160>;
      vback-porch = <20>;
      vfront-porch = <20>;
      hsync-len = <20>;
      vsync-len = <2>;
      hsync-active = <0>;
      vsync-active = <0>;

      de-active = <0>;
      pixelclk-active = <0>; // 1 翻转，0 不翻转
   };
};
```

{% endraw %}
