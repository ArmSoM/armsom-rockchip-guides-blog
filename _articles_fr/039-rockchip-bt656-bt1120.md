---
title: 'Rockchip BT.656 / BT.1120 TX : synchronisation, mappage des broches et configuration de l''affichage Linux'
description: Référence complète pour la synchronisation progressive/entrelacée, l'EAV/SAV, la prise en charge de la plate-forme, le câblage, la configuration DTS et DRM, ainsi que les 12 FAQ sources.
translation_key: 039-rockchip-bt656-bt1120
slug: 039-rockchip-bt656-bt1120
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- Rockchip
- BT.656
- BT.1120
- DRM
- afficher
keywords: ArmSoM Rockchip BT656 BT1120 TX DTS Linux DRM RK3588 RK3576
excerpt: Référence complète pour la synchronisation progressive/entrelacée, l'EAV/SAV, la prise en charge de la plate-forme, le câblage, la configuration DTS et DRM, ainsi que les 12 FAQ sources.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Rockchip BT.656 / BT.1120 TX : synchronisation, mappage des broches et configuration de l'affichage Linux

Il s'agit d'une adaptation complète du Rockchip BT.656 TX et BT.1120 TX Developer Guide V2.2.0 (RK-YH-YF-178). Seul un PDF chinois a été fourni ; L'anglais et le russe sont des traductions complètes. Les six figures sources proviennent de ce PDF : les étiquettes anglaises existantes dans une figure n'impliquent pas un PDF source en anglais. Les tableaux sont modifiables et les tableaux intégrés dans les images conservent la figure originale ainsi que les données copiables.

Il s'agit d'une référence de plateforme Rockchip BSP, pas d'une promesse de support sur chaque carte ArmSoM. La table source de version produit suit. RK3576 apparaît dans les sections capacités et câblage mais est absent de cette table de version noyau; aucune version noyau n'est inventée pour elle. Utilisez cette référence avec ArmSoM [Sige5](https://docs.armsom.org/armsom-sige5) (RK3576) ou [Sige7](https://docs.armsom.org/armsom-sige7) (RK3588) seulement après avoir vérifié les broches routed, le matériel de support, la puissance, le récepteur, le SDK/BSP et le pilote du noyau. Aucune validation matérielle ArmSoM n'a été effectuée.

| Puce | Version du noyau |
|---|---|
| RV1109/RV1126 | Noyau Linux 4.19 et versions ultérieures |
| RV1103/RV1106 | Noyau Linux 5.10 et versions ultérieures |
| RK356X | Noyau Linux 4.19 et versions ultérieures |
| RK3588 | Noyau Linux 5.10 et versions ultérieures |
| RK3562 | Noyau Linux 5.10 et versions ultérieures |
| RK3506 | Noyau Linux 6.1 et versions ultérieures |
| RV1126B | Noyau Linux 6.1 et versions ultérieures |

## 1. Concepts de base {#1-basic-concepts}

BT.656 et BT.1120 définissent respectivement les interfaces SDTV et HDTV. Les codes de référence temporelle EAV et SAV comportent une synchronisation intégrée pendant la suppression ; les données utilisent YCbCr 4:2:2. Certains manuels appellent ces signaux vidéo ou YUV. Sur les plates-formes RK décrites par la source, les données d'image et les codes de référence temporelle ont une profondeur de 8 bits. Consulter la Rec. UIT-R BT.1120 et Rec. ITU-R BT.656 pour les détails du protocole.

### 1.1 Synchronisation du balayage progressif (P) {#11-progressive-p-scan-timing}

![Scannage progressif : vidéo active, suppression et positions EAV/SAV dans un cadre](/docs/rockchip-bt656-bt1120/assets/cn-p04-figure1.webp)

### 1.2 Synchronisation du balayage entrelacé (I) {#12-interlaced-i-scan-timing}

![Scan entrelacé : vidéo active, codes de suppression et de référence pour deux champs](/docs/rockchip-bt656-bt1120/assets/cn-p05-figure1.webp)

### 1.3 Codes de référence temporelle {#13-timing-reference-codes}

Les trois premiers mots sont fixés à `0xFF, 0x00, 0x00` ; le quatrième dépend de la position de numérisation. Bit9 est fixé à 1. Dans Bit8(F), la source décrit F=0 comme champ pair et F=1 comme champ impair. Bit7(V) vaut 0 pour une ligne contenant une vidéo active et 1 sinon. Bit6(H) est 0 pour SAV et 1 pour EAV. Le bit [5,2] (P3, P2, P1, P0) est calculé à partir de F/V/H. Le bit[1,0] est fixé à 0 ; pour un fonctionnement RK 8 bits, ces deux bits faibles peuvent être considérés comme absents.

```text
Bit5 = V XOR H
Bit4 = F XOR H
Bit3 = F XOR V
Bit2 = F XOR V XOR H
```

![Affectation de bits de code de référence et définitions progressives/entrelacées](/docs/rockchip-bt656-bt1120/assets/cn-p06-figure1.webp)

| Mot | 9 (MSB) | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 (LSB) |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 1 | F | V | H | P3 | P2 | P1 | P0 | 0 | 0 |

La figure source définit en outre F=1 dans le champ/segment 2 et F=0 dans le champ/segment 1 pour les systèmes à trame entrelacée/segmentée. V=1 pendant la suppression de champ/segment et 0 ailleurs. Dans les systèmes progressifs F=0 ; V = 1 pendant la suppression de trame et 0 ailleurs. Dans les deux cas H=1 pour EAV et H=0 pour SAV. Les bits de protection pour chaque combinaison (F, V, H) suivent.

![Tableau de protection-bit SAV/EAV](/docs/rockchip-bt656-bt1120/assets/cn-p07-figure1.webp)

| Bit9 | F | V | H | P3 | P2 | P1 | P0 | Bit1 | Bit0 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |

La combinaison de ces définitions donne les codes de référence temporelle suivants pour les intervalles de suppression :

| EAV | CODE | SAV | CODE |
|---|---|---|---|
| 1 | 0XFF 0X00 0X00 0X9D | 0 | 0XFF 0X00 0X00 0X80 |
| 3 | 0XFF 0X00 0X00 0XB6 | 2 | 0XFF 0X00 0X00 0XAB |
| 5 | 0XFF 0X00 0X00 0XDA | 4 | 0XFF 0X00 0X00 0XC7 |
| 7 | 0XFF 0X00 0X00 0XF1 | 6 | 0XFF 0X00 0X00 0XEC |

## 2. Support de la plateforme RK {#2-rk-platform-support}

| Plateforme SoC | Prise en charge BT.656 | Prise en charge BT.1120 | Modes de numérisation |
|---|---|---|---|
| RV1109/RV1126 | N | Y | Progressif uniquement |
| RV1103 | Y | N | Progressif et entrelacé |
| RV1106 | Y | Y | Progressif et entrelacé |
| RK3566/RK3568 | Y | Y | Progressif et entrelacé |
| RK3588 | Y | Y | Progressif et entrelacé |
| RK3562 | Y | Y | Progressif et entrelacé |
| RK3576 | Y | Y | Progressif et entrelacé |
| RK3506 | Y | Y | Progressif et entrelacé |
| RV1126B | Y | Y | Progressif et entrelacé |

## 3. Connexions matérielles {#3-hardware-connections}

### 3.1 RV1109/RV1126/RV1103/RV1106/RK3566/RK3568/RK3588 {#31-rv1109rv1126rv1103rv1106rk3566rk3568rk3588}

Trois configurations de câblage sont prises en charge ci-dessous. Définissez la correspondance `bus_format` dans DTS ou dans le pilote du convertisseur en fonction du câblage réel.

![BT.656 et deux systèmes de câblage BT.1120 avec bus_format](/docs/rockchip-bt656-bt1120/assets/cn-p08-figure1.webp)

| Interface | Horloge | D15 | D14 | D13 | D12 | D11 | D10 | D9 | D8 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | bus_format |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BT.656 | Horloge | - | - | - | - | - | - | - | - | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | MEDIA_BUS_FMT_UYVY8_2X8 |
| BT.1120 (1) | Horloge | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 | C7 | C6 | C5 | C4 | C3 | C2 | C1 | C0 | MEDIA_BUS_FMT_YUYV8_1X16 |
| BT.1120 (2) | Horloge | C7 | C6 | C5 | C4 | C3 | C2 | C1 | C0 | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 | MEDIA_BUS_FMT_UYVY8_1X16 |

### 3.2 RK3562/RK3576/RK3506/RV1126B {#32-rk3562rk3576rk3506rv1126b}

BT.656 envoie simultanément des données d'image aux groupes de broches m0 et m1, permettant un affichage unique ou deux affichages en miroir selon les besoins.

| Nom du composant | Nom de la broche | BT1120 | BT656 |
|---|---|---|---|
| Format des autobus | × | MEDIA_BUS_FMT_YUYV8_1X16/ MEDIA_BUS_FMT_UYVY8_1x16 | MEDIA_BUS_FMT_UYVY8_2X8 |
| DCLK | VO_LCDC_CLK | DCLK(RS) | DCLK(RS) |
| R7_D23 | VO_LCDC_D23 | √ | √ (D7_m1) |
| R6_D22 | VO_LCDC_D22 | √ | √ (D6_m1) |
| R5_D21 | VO_LCDC_D21 | √ | √ (D5_m1) |
| R4_D20 | VO_LCDC_D20 | √ | √ (D4_m1) |
| R3_D19 | VO_LCDC_D19 | √ | √ (D3_m1) |
| R2_D18 | VO_LCDC_D18 | × | × |
| R1_D17 | VO_LCDC_D17 | × | × |
| R0_D16 | VO_LCDC_D16 | × | × |
| G7_D15 | VO_LCDC_D15 | √ | √ (D2_m1) |
| G6_D14 | VO_LCDC_D14 | √ | √ (D1_m1) |
| G5_D13 | VO_LCDC_D13 | √ | √ (D0_m1) |
| G4_D12 | VO_LCDC_D12 | √ | √ (D7_m0) |
| G3_D11 | VO_LCDC_D11 | √ | √ (D6_m0) |
| G2_D10 | VO_LCDC_D10 | √ | √ (D5_m0) |
| G1_D9 | VO_LCDC_D9 | × | × |
| G0_D8 | VO_LCDC_D8 | × | × |
| B7_D7 | VO_LCDC_D7 | √ | √ (D4_m0) |
| B6_D6 | VO_LCDC_D6 | √ | √ (D3_m0) |
| B5_D5 | VO_LCDC_D5 | √ | √ (D2_m0) |
| B4_D4 | VO_LCDC_D4 | √ | √ (D1_m0) |
| B3_D3 | VO_LCDC_D3 | √ | √ (D0_m0) |
| B2_D2 | VO_LCDC_D2 | × | × |
| B1_D1 | VO_LCDC_D1 | × | × |
| B0_D0 | VO_LCDC_D0 | × | × |

### 3.3 RV1126B-P {#33-rv1126b-p}

RV1126B-P introduit des cartes de données pour conserver la compatibilité avec les câblages RV1126 antérieurs. Une carte de données sélectionne les broches qui transportent les données. Les définitions de `include/dt-bindings/display/rockchip_vop.h` sont les suivantes:

```text
 /* { 8'd0, BT1120[15:0] } */
 #define ROCKCHIP_BT1120_DATA_MAP_DATA_PADLO 0
 /* { BT1120[15:0], 8'd0 }*/

 #define ROCKCHIP_BT1120_DATA_MAP_DATA_PADHI 1
 /*
  * { BT1120[15:11], 3'd0, BT1120[10:5], 2'd0, BT1120[4:0], 3'b0 }
  * That is:
  *   LCDC_D23 -> BT1120_D15
  *   LCDC_D22 -> BT1120_D14
  *   LCDC_D21 -> BT1120_D13
  *   LCDC_D20 -> BT1120_D12
  *   LCDC_D19 -> BT1120_D11
  *   LCDC_D18 -> N/A
  *   LCDC_D17 -> N/A
  *   LCDC_D16 -> N/A

  *   LCDC_D15 -> BT1120_D10
  *   LCDC_D14 -> BT1120_D9
  *   LCDC_D13 -> BT1120_D8
  *   LCDC_D12 -> BT1120_D7
  *   LCDC_D11 -> BT1120_D6
  *   LCDC_D10 -> BT1120_D5
  *   LCDC_D9 -> N/A
  *   LCDC_D8 -> N/A
  *   LCDC_D7 -> BT1120_D4
  *   LCDC_D6 -> BT1120_D3
  *   LCDC_D5 -> BT1120_D2
  *   LCDC_D4 -> BT1120_D1
  *   LCDC_D3 -> BT1120_D0

  *   LCDC_D2 -> N/A
  *   LCDC_D1 -> N/A
  *   LCDC_D0 -> N/A
  */
 #define ROCKCHIP_BT1120_DATA_MAP_DATA_WITH_DUMMY_0 3
 /* { 16'd0, BT656[7:0] }*/
 #define ROCKCHIP_BT656_DATA_MAP_PADLO 0
 /* { 8'd0, BT656[7:0], 8'd0 }*/
 #define ROCKCHIP_BT656_DATA_MAP_DUMMY_HI_LO 1
 /* { BT656[7:0], 16'd0 }*/
 #define ROCKCHIP_BT656_DATA_MAP_PADHI 2
 /*

  * { BT656[7:3], 3'd0, BT656[2:0], BT656[7:5], 2'd0, BT656[4:0], 3'd0 }
  * That is:
  *   LCDC_D23 -> BT656_D7_M1
  *   LCDC_D22 -> BT656_D6_M1
  *   LCDC_D21 -> BT656_D5_M1
  *   LCDC_D20 -> BT656_D4_M1
  *   LCDC_D19 -> BT656_D3_M1
  *   LCDC_D18 -> N/A
  *   LCDC_D17 -> N/A
  *   LCDC_D16 -> N/A
  *   LCDC_D15 -> BT656_D2_M1
  *   LCDC_D14 -> BT656_D1_M1
  *   LCDC_D13 -> BT656_D0_M1
  *   LCDC_D12 -> BT656_D7_M0
  *   LCDC_D11 -> BT656_D6_M0
  *   LCDC_D10 -> BT656_D5_M0

  *   LCDC_D9 -> N/A
  *   LCDC_D8 -> N/A
  *   LCDC_D7 -> BT656_D4_M0
  *   LCDC_D6 -> BT656_D3_M0
  *   LCDC_D5 -> BT656_D2_M0
  *   LCDC_D4 -> BT656_D1_M0
  *   LCDC_D3 -> BT656_D0_M0
  *   LCDC_D2 -> N/A
  *   LCDC_D1 -> N/A
  *   LCDC_D0 -> N/A
  */
 #define ROCKCHIP_BT656_DATA_MAP_DATA_WITH_DUMMY_0 3
```

Le câblage par défaut de RV1126B correspond respectivement à `ROCKCHIP_BT1120_DATA_MAP_DATA_WITH_DUMMY_0` et `ROCKCHIP_BT656_DATA_MAP_DATA_WITH_DUMMY_0`, comme indiqué ci-dessous.

| Nom du composant | Nom de la broche | BT1120 | BT656 |
|---|---|---|---|
| Format des autobus | × | MEDIA_BUS_FMT_YUYV8_1X16/ MEDIA_BUS_FMT_UYVY8_1x16 | MEDIA_BUS_FMT_UYVY8_2X8 |
| DCLK | VO_LCDC_CLK | DCLK(RS) | DCLK(RS) |
| R7_D23 | VO_LCDC_D23 | √ | √ (D7_m1) |
| R6_D22 | VO_LCDC_D22 | √ | √ (D6_m1) |
| R5_D21 | VO_LCDC_D21 | √ | √ (D5_m1) |
| R4_D20 | VO_LCDC_D20 | √ | √ (D4_m1) |
| R3_D19 | VO_LCDC_D19 | √ | √ (D3_m1) |
| R2_D18 | VO_LCDC_D18 | × | × |
| R1_D17 | VO_LCDC_D17 | × | × |
| R0_D16 | VO_LCDC_D16 | × | × |
| G7_D15 | VO_LCDC_D15 | √ | √ (D2_m1) |
| G6_D14 | VO_LCDC_D14 | √ | √ (D1_m1) |
| G5_D13 | VO_LCDC_D13 | √ | √ (D0_m1) |
| G4_D12 | VO_LCDC_D12 | √ | √ (D7_m0) |
| G3_D11 | VO_LCDC_D11 | √ | √ (D6_m0) |
| G2_D10 | VO_LCDC_D10 | √ | √ (D5_m0) |
| G1_D9 | VO_LCDC_D9 | × | × |
| G0_D8 | VO_LCDC_D8 | × | × |
| B7_D7 | VO_LCDC_D7 | √ | √ (D4_m0) |
| B6_D6 | VO_LCDC_D6 | √ | √ (D3_m0) |
| B5_D5 | VO_LCDC_D5 | √ | √ (D2_m0) |
| B4_D4 | VO_LCDC_D4 | √ | √ (D1_m0) |
| B3_D3 | VO_LCDC_D3 | √ | √ (D0_m0) |
| B2_D2 | VO_LCDC_D2 | × | × |
| B1_D1 | VO_LCDC_D1 | × | × |
| B0_D0 | VO_LCDC_D0 | × | × |

Pour correspondre au câblage RV1126 antérieur, RV1126B-P par défaut est de `ROCKCHIP_BT1120_DATA_MAP_DATA_PADLO` pour BT.1120 et `ROCKCHIP_BT656_DATA_MAP_PADLO` pour BT.656. Les connexions suivent.

![Câblage par défaut RV1126B-P](/docs/rockchip-bt656-bt1120/assets/cn-p12-figure1.webp)

| Interface | Horloge | D15 | D14 | D13 | D12 | D11 | D10 | D9 | D8 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | bus_format |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BT.656 | Horloge | - | - | - | - | - | - | - | - | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | MEDIA_BUS_FMT_UYVY8_2X8 |
| BT.1120 (1) | Horloge | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 | C7 | C6 | C5 | C4 | C3 | C2 | C1 | C0 | MEDIA_BUS_FMT_YUYV8_1X16 |
| BT.1120 (2) | Horloge | C7 | C6 | C5 | C4 | C3 | C2 | C1 | C0 | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 | MEDIA_BUS_FMT_UYVY8_1X16 |

Les deux plateformes ont normalement un câblage prédéfini et n'ont pas besoin de réglage supplémentaire. Si une modification est nécessaire, utilisez DTS. Cet exemple fait que RV1126B utilise le câblage RV1126 plus tôt; il est déjà par défaut sur RV1126B-P.

```text
 &rgb {
    /*
    * RV1126 compatible pin output mode 0.

    *
    * BT1120: ROCKCHIP_BT1120_DATA_MAP_DATA_PADLO
    * BT656: ROCKCHIP_BT656_DATA_MAP_PADLO
    */
    rockchip,data-map-mode = <0>;
 };
```

## 4. Configuration du logiciel {#4-software-configuration}

### 4.1 Activation de BT.656/BT.1120 {#41-enabling-bt656bt1120}

(1) Si le périphérique de réception n'a besoin d'aucun pilote logiciel côté émetteur (pas d'enregistrement du connecteur DRM), configurez le nœud du panneau DTS :

```text
 panel {
    ……

    bus-format = MEDIA_BUS_FMT_YUYV8_1X16; //or
 MEDIA_BUS_FMT_YUYV8_1X16/MEDIA_BUS_FMT_UYVY8_1X16
    ……
 }
```

(2) Si un pilote côté émetteur et un connecteur DRM sont requis, utilisez la méthode DTS ci-dessus ou définissez le format dans le `drm_connector_helper_funcs -> get_modes` du pilote de connecteur. Voir `drivers/gpu/drm/bridge/sii902x.c`:

```text
 static int sii902x_get_modes(struct drm_connector *connector)
 {
    u32 bus_format = MEDIA_BUS_FMT_YUYV8_1X16;//depend on hardware

    ……
    drm_display_info_set_bus_formats(&connector->display_info, &bus_format, 1);
    ……
 }
```

Avec `bus_format` configuré par l'une ou l'autre méthode, le pilote VOP active BT.656/BT.1120 et définit le mappage des broches correspondant.

### 4.2 Configuration du timing {#42-timing-configuration}

Il existe trois méthodes de configuration du temps. Premièrement, pour un produit à résolution fixe, configurer le timing dans le noeud de panneau DTS. Exemple progressif:

```text
 timing_1080p: timing-1080p {
    clock-frequency = <148500000>;

    hactive = <1920>;
    vactive = <1080>;
    hback-porch = <100>;
    hfront-porch = <200>;
    vback-porch = <10>;
    vfront-porch = <10>;
    hsync-len = <20>;
    vsync-len = <20>;
    hsync-active = <0>;
    vsync-active = <0>;
    de-active = <0>;
    pixelclk-active = <0>;
 };
```

Exemple entrelacé :

```text
 timing_ntsc: timing-ntsc {
    clock-frequency = <13500000>;
    hactive = <720>;

    vactive = <480>;
    hback-porch = <43>;
    hfront-porch = <33>;
    vback-porch = <36>;
    vfront-porch = <3>;
    hsync-len = <62>;
    vsync-len = <6>;
    hsync-active = <0>;
    vsync-active = <0>;
    de-active = <0>;
    pixelclk-active = <0>;
    interlaced;

    doubleclk; //only NTSC(480i60) mode and PAL(576i50) mode need this property
 };
```

Deuxièmement, lisez EDID. Si l'écran prend en charge plusieurs résolutions et fournit EDID, suivez le pilote sii902x et lisez EDID sur DDC/I2C pour obtenir les modes pris en charge.

```text
 //dts
 &i2c3 {
    clock-frequency = <400000>;
    status = "okay";

    sii9022: sii9022@39 {
       compatible = "sil,sii9022";
       reg = <0x39>;
       pinctrl-names = "default";
       ……
       ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
            reg = <0>;
            sii9022_in_rgb: endpoint {
               remote-endpoint = <&rgb_out_sii9022>;

            };
          };
       };
    };
 };

 &rgb {
    status = "okay";
    ……
    ports {
       port@1 {
          reg = <1>;
          #address-cells = <1>;

          #size-cells = <0>;

          rgb_out_sii9022: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&sii9022_in_rgb>;
          };
       };
    };
 };

 //drivers/gpu/drm/bridge/sii902x.c
 static int sii902x_probe(struct i2c_client *client, const struct i2c_device_id *id)

 {
    ……
    i2c_set_clientdata(client, sii902x);
    sii902x->i2cmux =
    i2c_mux_alloc(client->adapter, dev, 1, 0, I2C_MUX_GATE, sii902x_i2c_bypass_select,
 sii902x_i2c_bypass_deselect);
    if (!sii902x->i2cmux)
       return -ENOMEM;
    sii902x->i2cmux->priv = sii902x;
    return i2c_mux_add_adapter(sii902x->i2cmux, 0, 0, 0);
    ……
 }
 static int sii902x_get_modes(struct drm_connector *connector)
 {
    struct sii902x *sii902x = connector_to_sii902x(connector);


    edid = drm_get_edid(connector, sii902x->i2cmux->adapter[0]);
    drm_connector_update_edid_property(connector, edid);
    if (edid) {
       if (drm_detect_hdmi_monitor(edid))
          output_mode = SII902X_SYS_CTRL_OUTPUT_HDMI;
       num = drm_add_edid_modes(connector, edid);
       kfree(edid);
    }
 }
```

Troisièmement, définir les modes dans le pilote de connecteur. Ceci est utile lors du débogage ou lorsque plusieurs résolutions sont nécessaires sans canal I2C/DDC. Exemple de sii902x.c :

```text
 static int sii902x_get_modes(struct drm_connector *connector)
 {

    struct sii902x *sii902x = connector_to_sii902x(connector);

    ……
    for (i = 0; i < ARRAY_SIZE(sii902x_default_modes); i++) {
       const struct drm_display_mode *ptr = &sii902x_default_modes[i];

       mode = drm_mode_duplicate(connector->dev, ptr);
       if (mode) {
          if (!i)
            mode->type = DRM_MODE_TYPE_PREFERRED;
          drm_mode_probed_add(connector, mode);
          ret++;
       }

    }
    ……
 }
```

## 5. Foire aux questions {#5-frequently-asked-questions}

### 5.1 Gamme complète ou portée limitée ? {#51-full-range-or-limited-range}

La sortie utilise une plage limitée : les données d'image actives sont `[16, 235]` ; seuls les codes de référence temporelle peuvent contenir `0xFF, 0x00`.

### 5.2 Comment vérifier la sortie configurée ? {#52-how-can-the-configured-output-be-checked}

Exécutez `cat /sys/kernel/debug/dri/0/summary`, inspectez `bus_format` sous VOP/VP et comparez-le avec les tableaux de la section 3. Exemple de sortie de source :

```text
 cat /sys/kernel/debug/dri/0/summary
    Video Port0: ACTIVE

    ……
    bus_format[2025]: YUV8_1X24
    ……
```

### 5.3 Les signaux sont-ils basés sur des normes ? {#53-are-the-signals-standards-based}

La source répond oui : la conception est basée sur la Rec. UIT-R BT.656 et Rec. UIT-R BT.1120. Il ne s’agit pas d’un test de conformité indépendant effectué pour cet article ; notez également les différences de données de suppression au §5.12.

### 5.4 Déclenchement sur un ou deux fronts ? {#54-single-edge-or-dual-edge-triggering}

Le déclenchement sur un seul front est utilisé. Par défaut, le front montant de l'horloge est centré dans les données. Si le récepteur nécessite le front descendant, réglez DTS `pixelclk-active` sur `1`.

### 5.5 Fichiers de référence DTS {#55-dts-reference-files}

```text
BT.656: arch/arm64/boot/dts/rockchip/rk3568-evb6-ddr3-v10-rk630-bt656-to-cvbs.dts
BT.1120: arch/arm64/boot/dts/rockchip/rk3568-evb2-lp4x-v10-bt1120-to-hdmi.dts
```

### 5.6 Comment les convertisseurs tiers sont-ils pilotés ? {#56-how-are-third-party-converters-driven}

Si le convertisseur fonctionne après la mise sous tension sans programmation de registre, configurez les GPIO et les alimentations dans le nœud du panneau DTS et assurez-vous d'une alimentation correcte. Aucun pilote supplémentaire n'est nécessaire ; `rockchip_rgb.c` enregistre l'encodeur et le connecteur DRM.

Si une programmation de registre est requise, configurez les GPIO et les fournitures DTS et implémentez un pilote de convertisseur. `rockchip_rgb.c` enregistre l'encodeur ; le pilote du convertisseur enregistre le connecteur, lié via un pont DRM. Voir `drivers/gpu/drm/bridge/sii902x.c`.

### 5.7 Comment RK628 BT.1120 est-il utilisé? {#57-how-is-rk628-bt1120-used}

La source fait référence à `Rockchip_DRM_RK628_Porting_Guide_CN`.

### 5.8 Relation avec la caméra BT.656/BT.1120 {#58-relationship-to-camera-bt656bt1120}

Ce guide couvre les sorties parallèles BT.656 TX/BT.1120 TX. Les interfaces de caméra sont des entrées parallèles BT.656 RX/BT.1120 RX. Ils utilisent les mêmes protocoles ; Les documents de développement RX doivent être obtenus via le support technique du fournisseur ou l'équipe du ISP et ne font pas partie de ce guide TX.

### 5.9 Relation avec la VOP {#59-relationship-to-vop}

BT.656/BT.1120 sont des sorties parallèles avec synchronisation intégrée. VOP compose plusieurs couches (tampons), puis envoie le résultat via ces interfaces.

### 5.10 Relation avec RVB {#510-relationship-to-rgb}

BT.656/BT.1120 utilise la synchronisation intégrée ; RVB a des signaux HSYNC/VSYNC/DEN séparés. Ce sont des interfaces d'affichage indépendantes sans relation directe entre l'affichage et le pipeline, bien que leurs broches IO puissent être multiplexées.

### 5.11 HSYNC/VSYNC/DEN sont-ils acheminés vers des E/S externes ? {#511-are-hsyncvsyncden-routed-to-external-io}

- RV1126/RV1109/RK3562/RK3576 : tous sont exposés; les données retardent les signaux de synchronisation par un cycle d'horloge.
- RV1126B: tous sont exposés. BT.1120 Les données sont synchrones; BT.656 Les données sont en décalage par 2 cycles d'horloge.
- RK3566/RK3568/RK3588: aucun n'est exposé.
- RV1103/RV1106/RK3506 : tous sont exposés et les données sont synchrones.

### 5.12 Suppression des données {#512-blanking-data}

Pour RV1126/RK3566/RK3568/RK3588, BT.656 les données de nettoyage sont `0x80 0x10 0x80 0x10`; les canaux Y et UV de BT.1120 utilisent également `0x80 0x10 0x80 0x10`. La source note explicitement que ces données de nettoyage BT.1120 diffèrent du protocole et peuvent causer des problèmes d'affichage sur les récepteurs sensibles.

Sur d'autres plates-formes, les données de suppression BT.656 sont `0x80 0x10 0x80 0x10` ; BT.1120 utilise `0x80` sur Y et `0x10` sur UV. Ces valeurs sources sont conservées sans permuter Y/UV.

## Notes éditoriales {#editorial-notes}

Le x minuscule de la source dans `MEDIA_BUS_FMT_UYVY8_1x16`, la macro répétée dans l'exemple du panneau DTS et la sortie §5.2 `YUV8_1X24` sont conservés. Vérifiez-les par rapport aux liaisons et pilotes réels du noyau. Les valeurs Y/UV du §5.12 et les descriptions des numéros de champ du §1.3 ne doivent pas être modifiées silencieusement. [Dossier éditorial complet](/docs/rockchip-bt656-bt1120/EDITORIAL-NOTES.md).
