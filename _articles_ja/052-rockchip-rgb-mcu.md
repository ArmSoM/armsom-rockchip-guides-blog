---
title: 'Rockchip RGB/MCU 開発者ガイド: ピン マッピング、パネル、SPI、タイミング'
description: 完全な RGB/MCU プロトコル、プラットフォーム サポート、ピン マップ、デバイス ツリー、初期化シーケンス、フレーム レート公式、フレーム書き込み/読み取り。
translation_key: 052-rockchip-rgb-mcu
slug: 052-rockchip-rgb-mcu
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- RGB
- MCU
- RK3576
- RK3506
- RV1126B
- SPI
keywords: ArmSoMのRockchipRGB MCUのパネルSPI RK3576 RK3506
excerpt: 完全な RGB/MCU プロトコル、プラットフォーム サポート、ピン マップ、デバイス ツリー、初期化シーケンス、フレーム レート公式、フレーム書き込み/読み取り。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RGB/MCU 開発者ガイド: ピン マッピング、パネル、SPI、タイミング

これは、Rockchip RGB/MCU プラットフォームのリファレンスです。 V1.7.1 サポート表には、RK1808、RK312X/PX3SE、RK3288、RK3308B/BS、RK3326/PX30、RK3506、RK3562、RK3568、RK3576、RV1103/1106、RV1109/RV1126 がリストされています。 RV1126B、さまざまな機能を備えています。すべての ArmSoM ボードでのサポートを確立するわけではありません。 SPI/パネル構成は、カーネル 4.19 以前と 5.10 以降を区別します。ボードの SDK/BSP、公開インターフェイス、ピンの多重化、電圧、およびパネルのタイミングを確認します。 ArmSoM ハードウェア検証は実行されませんでした。ソース値と図はプラットフォームの例です。

出典: Rockchip_Developer_Guide_RGB_MCU_CN.pdf、V1.7.1、34 ページ。中国語のみが提供されました。技術本文全体を英語/ロシア語に翻訳します。 3 つのバージョンはすべて、翻訳された画像ラベルを主張せずに、中国語の PDF 図を使用します。

[編集メモ](/docs/rockchip-rgb-mcu/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . 基本コンセプト {#1-basic-concepts}

### 1.1 RGBインターフェース {#11-rgb-interface}

RGB は DPI (ディスプレイ ピクセル インターフェイス) とも呼ばれます。 Vsync、Hsync、Den (イネーブル)、および DCLK (Dotclk) の 4 つの同期信号を使用します。同期方法により、DE モードと SYNC モードが区別されます。 Rockchip RGB 出力タイミングは両方をサポートできます。

![DEモードタイミング](/docs/rockchip-rgb-mcu/assets/cn-p4-1.webp)

*DEモードのタイミング*

#### 1.1.1 DE モード {#111-de-mode}

DB[23:0] の有効性は Den にのみ依存します。ソースには、データはローレベルで有効で、それ以外の場合は無効であると記載されています。

#### 1.1.2 同期モード {#112-sync-mode}

![SYNCモードタイミング](/docs/rockchip-rgb-mcu/assets/cn-p5-1.webp)

*SYNCモードのタイミング*

DB[23:0]のデータは、Vsync、Hsyncにより同期され、上記のタイミングでスキャンされます。

### 1.2 MCUインターフェース {#12-mcu-interface}

MCU は DBI または 8080 インタフェースとも呼ばれます。 これは、TX と RX の双方向通信をサポートしています。 4 つの同期信号: RS (CSX)、CSN (D/CX)、WEN (WRX)、REN (RDX)。 この入門ソースの段落の状態は、Rockchipが MCU TX だけをサポートし、後でプラットフォーム表は、RK3506 と RV1126B の読み取りサポートを個別にリストします。 一貫性は、レビューを保持しています。

#### 1.2.1 書き込みタイミング {#121-write-timing}

![MCU の書き込みタイミング](/docs/rockchip-rgb-mcu/assets/cn-p6-1.webp)

*MCU書き込みタイミング*

CSX、D/CX、WRX は順番に Low に駆動されます。 DB[23:0] が有効である間、WRX は最初に Low になり、次に High になります。

#### 1.2.2 読み出しタイミング {#122-read-timing}

![MCU はタイミングと初期ダミーデータの読み込み](/docs/rockchip-rgb-mcu/assets/cn-p6-2.webp)

*MCUリードタイミングと初期ダミーデータ*

CSX、D/CX、RDX は順番に Low に駆動されます。 DB[23:0] が有効である間、RDX は最初に Low になり、次に High になります。

読み取る前に、書き込み操作を実行してレジスタアドレスをパネルに送信します。

最初の読み取りでは無効なデータが返されます。有効なデータは 2 回目の読み取りから始まります。

MCU 読み取りは、パネルのデバッグ、マルチパネル互換性のためのパネル ID の識別、および後述するフレーム読み取り機能に一般的に使用されます。

#### 1.2.3 バイパスモードと通常モード {#123-bypass-and-normal-modes}

バイパス モードは、MCU とパネルが書き込み/読み取り操作を通じてコマンドを交換するときに使用されます。

panel-init-sequence/panel-exit-sequence からの init/deinit コマンドの送信と、フレームの書き込み/読み取りの実行は、バイパス モードの操作です。以下の対応するソフトウェア構成セクションを参照してください。

通常モードでは、ホストは通常表示のために MCU を介して画像データをパネル RAM に送信します。このモードは通常、panel-init-sequence が送信され、パネルの初期化が成功したことが確認された後に開始されます。

バイパス モードには書き込み操作と読み取り操作が含まれる場合があります。通常モードには書き込み操作のみが含まれます。

## 2. . Rockchipプラットフォームのサポート {#2-rockchip-platform-support}

| SoC プラットフォーム | RGBサポート | MCUのサポート | MCU読み取りサポート | VOPバージョン | ビデオポートパス (VOP 2.0) | サポートされている出力モード |
| --- | --- | --- | --- | --- | --- | --- |
| RK1808 | Y | Y | N | VOP1.0 |  | RGB666/RGB565 |
| RK312X/PX3SE | Y | N | N | VOP1.0 |  | RGB888/RGB666/RGB565 |
| RK3288 | Y | Y | N | VOP1.0 |  | RGB888/RGB666/RGB565/RGB3x8 |
| RK3308B/RK3308BS | Y | Y | N | VOP1.0 |  | RGB888/RGB666/RGB565/RGB3x8 |
| RK3326/PX30 | Y | Y | N | VOP1.0 |  | RGB888/RGB666/RGB565 |
| RK3506 | Y | Y | Y | VOP1.0 |  | RGB888/RGB666/RGB565/RGB3x8/RGB3x6/RGB2x8 |
| RK3562 | Y | Y | N | VOP2.0 | VP0 | RGB888/RGB666/RGB565/RGB3x8 |
| RK3568 | Y | N | N | VOP2.0 | VP2 | RGB888/RGB666/RGB565 |
| RK3576 | Y | Y | N | VOP2.0 | VP1/VP2 | RGB888/RGB666/RGB565/RGB3x8/RGB3x6/RGB2x8 |
| RV1103 | Y | Y | N | VOP1.0 |  | RGB3x8 |
| RV1106 | Y | Y | N | VOP1.0 |  | RGB666/RGB565/RGB3x8 |
| RV1109/RV1126 | Y | Y | N | VOP1.0 |  | RGB888/RGB666/RGB565/RGB3x8 |
| RV1126B | Y | Y | Y | VOP1.0 |  | RGB888/RGB666/RGB565/RGB3x8/RGB3x6/RGB2x8 |

VOPとVP(ビデオポート)については、Rockchip_Developer_Guide_DRM_Display_Driver_CNを参照してください。

## 3. . ハードウェア接続 {#3-hardware-connections}

### 3.1 RK3562/RK3576/RK3506/RV1126B {#31-rk3562rk3576rk3506rv1126b}

| コンポーネント名 | ピン名 | RGB888 (MCU) | RGB666 (MCU) | RGB565 (MCU) | RGB3x8 (MCU) | RGB3x6 (MCU) | RGB2x8 (MCU) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | VO_LCDC_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | VO_LCDC_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | VO_LCDC_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | VO_LCDC_DEN | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) |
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

| コンポーネント名 | ピン名 | RGB888 | RGB666 | RGB565 |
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

| コンポーネント名 | ピン名 | RGB888 (MCU) | RGB666 (MCU) | RGB666_CPADHI (MCU) | RGB565 (MCU) | RGB565_CPADHI (MCU) | RGB3x8 (MCU) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | LCDC_CLK/LCD_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | LCDC_VSYNC/LCD_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | LCDC_HSYNC/LCD_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | LCDC_DEN/LCD_DEN | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) |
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

| コンポーネント名 | ピン名 | RGB666 (MCU) | RGB565 (MCU) | RGB565 (MCU) | RGB3x8 (MCU) |
| --- | --- | --- | --- | --- | --- |
| DCLK | LCDC_CLK/LCD_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | LCDC_VSYNC/LCD_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | LCDC_HSYNC/LCD_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | LCDC_DEN/LCD_DEN | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) |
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

| コンポーネント名 | ピン名 | RGB3x8 (MCU) |
| --- | --- | --- |
| DCLK | LCDC_CLK | DCLK(RS) |
| VSYNC | LCDC_VSYNC | VSYNC(CSN) |
| HSYNC | LCDC_HSYNC | HSYNC(WRN) |
| DEN | LCDC_DEN | デン(RDN) |
| D7 | LCDC_D7 | √ |
| D6 | LCDC_D6 | √ |
| D5 | LCDC_D5 | √ |
| D4 | LCDC_D4 | √ |
| D3 | LCDC_D3 | √ |
| D2 | LCDC_D2 | √ |
| D1 | LCDC_D1 | √ |
| D0 | LCDC_D0 | √ |

### 3.6 RV1126B-P {#36-rv1126b-p}

RV1126B-Pは、以前のRV1126のハードウェア接続スキームを維持するためにデータマップを導入しています。異なるデータマップは、異なるハードウェアピンにデータをルートします。

完全なデータマップ定義は include/dt-bindings/display/rockchip_vop.h にあります。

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

標準の RV1126B では、以下のデフォルトの MCU 接続は ROCKCHIP_MCU_DATA_MAP_DATA_WITH_DUMMY_0 に対応します。

| コンポーネント名 | ピン名 | RGB888 (MCU) | RGB666 (MCU) | RGB565 (MCU) | RGB3x8 (MCU) | RGB3x6 (MCU) | RGB2x8 (MCU) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | VO_LCDC_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | VO_LCDC_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | VO_LCDC_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | VO_LCDC_DEN | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) |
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

RV1126B-P は、MCU ハードウェア出力が以前の RV1126 にマッチするように ROCKCHIP_MCU_DATA_MAP_DATA_1x24 を使用します。その接続は以下のとおりです。

| コンポーネント名 | ピン名 | RGB888 (MCU) | RGB666 (MCU) | RGB666_CPADHI (MCU) | RGB565 (MCU) | RGB565_CPADHI (MCU) | RGB3x8 (MCU) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | LCDC_CLK/LCD_CLK | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) | DCLK(RS) |
| VSYNC | LCDC_VSYNC/LCD_VSYNC | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) | VSYNC(CSN) |
| HSYNC | LCDC_HSYNC/LCD_HSYNC | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) | HSYNC(WRN) |
| DEN | LCDC_DEN/LCD_DEN | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) | デン(RDN) |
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

通常、RV1126B と RV1126B-P のいずれも追加設定は不要です。変更が必要な場合は DTS で指定できます。

下記の例では、RV1126B を初期の RV1126 ハードウェア接続を使用するように設定します。 これは既に RV1126B-P のデフォルトです。

```text
&rgb {
   /*

   * RV1126 compatible pin output mode 0.
   * MCU: ROCKCHIP_MCU_DATA_MAP_DATA_1x24
   */
   rockchip,data-map-mode = <0>;
};
```

## 4. . ソフトウェア構成 {#4-software-configuration}

### 4.1 パスの表示 {#41-display-paths}

![VOP 1.0/2.0 の RGB/MCU パス](/docs/rockchip-rgb-mcu/assets/cn-p15-1.webp)

*VOP 1.0/2.0 の RGB/MCU パス*

VOP(Video output Process)は、Rockchipのディスプレイ処理ユニットです。 VOP 1.0とVOP 2.0は、主にマルチディスプレイサポートで異なります。 Rockchip_Developer_Guide_DRM_Display_Driver_CNを参照してください。 左右の図は、VOP 1.0とVOP 2.0のRGB / MCUパスをそれぞれ表示します。 VOPは、DDRから画像データを読み込み、処理し、RGB / MCUに送信します。 インターフェイスは、画像をプロトコルに準拠したストリームに変換し、パネルに送信します。

### 4.2 パネル構成 {#42-panel-configuration}

RGB パネルドライバーについては、drivers/gpu/drm/panel/panel-simple.c を参照してください。一般的なパネル ノードは次のとおりです。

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

パネルの表示モードに従ってバス形式を設定します。通常、データシートのピン定義とドライバー IC の表示モードのサポートから決定されます。 DTS マクロは include/uapi/linux/media-bus-format.h で定義されます。それらのハードウェア マッピングは次のとおりです。

| 表示モード | バスフォーマット | ピクセルあたりのサイクル数 |
| --- | --- | --- |
| RGB888 (24bit) 仕様 | MEDIA_BUS_FMT_RGB888_1X24 | 1 |
| RGB666 (18bit) の特長 | MEDIA_BUS_FMT_RGB666_1X18 | 1 |
| RGB666_CPADHI (18bit) の特長 | MEDIA_BUS_FMT_RGB666_1X24_CPADHI | 1 |
| RGB565 (16bit) 仕様 | MEDIA_BUS_FMT_RGB565_1X16 | 1 |
| RGB565_CPADHI (16bit) 仕様 | MEDIA_BUS_FMT_RGB565_1X24_CPADHI | 1 |
| RGB3x8 (8bit) 仕様 | MEDIA_BUS_FMT_RGB888_3X8 MEDIA_BUS_FMT_RGB888_3X8 | 3 |
| RGB4x8 (8bit) 仕様 | MEDIA_BUS_FMT_RGB888_DUMMY_4X8 MEDIA_BUS_FMT_BGR888_DUMMY_4X8 | 4 |

バックライトノードのpwms設定を変更して、実際の配線と一致させます。バックライトが画像を表示する前にオンになっていることを確認してください。 Rockchip_Developer_Guide_Linux_PWM_CNを参照してください。

パネルの電源/リセット タイミング要件および実際のハードウェア回路に従って、enable-gpios/reset-gpios およびenable-lay-ms/reset-lay-ms/prepare-lay-ms/unprepare-lay-ms/disable-delay-ms を設定します。

オプション: 有効にすると、通常はパネルの電源が制御されます。 GPIO 構成は電源回路によって異なります。

オプション: パネルは通常、リセット ピンを公開し、データシートにリセット条件を説明します。 GPIO の構成はリセット回路によって異なります。

オプション: データシートの電源/リセット/信号タイミングに従って、enable-lay-ms/reset-lay-ms/prepare-lay-ms/unprepare-lay-ms/disable-delay-ms を構成します。

パネルのデータシートでは、表示タイミングの値が推奨されています。これらは、アプリケーションに指定された最小/最大制限内で微調整できます。次のデータシートは、パネル ノードの例に対応します。

![元の例のパネルのタイミングのテーブル](/docs/rockchip-rgb-mcu/assets/cn-p17-1.webp)

*オリジナルサンプルパネルタイミングテーブル*

| モード | パラメータ | シンボル | 分 | タイプ | マックス | ユニット | 注記 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DE | ドットクロック | 1/tCLK | 45 | 51.2 | 57 | MHz |  |
| DE | DCLKパルスデューティ | ちくわ | 40 | 50 | 60 | % |  |
| DE | 横合計 | tH | 1324 | 1344 | 1364 | tCLK |  |
| DE | 水平有効 | tHA |  | 1024 |  | tCLK |  |
| DE | 横空白 | tHB | 300 | 320 | 340 | tCLK |  |
| DE | 垂直合計 | tV | 625 | 635 | 645 | tH |  |
| DE | 垂直有効 | tVA |  | 600 |  | tH |  |
| DE | 縦空白 | tVB | 25 | 35 | 45 | tH |  |
| SYNC | 横合計 | TH | 1324 | 1344 | 1364 | tCLK |  |
| SYNC | 水平パルス幅 | THPW |  | 20 | - | tCLK | thb + thpw = 160DCLK (固定) |
| SYNC | 横長のバックポーチ | THB |  | 140 | - | tCLK | thb + thpw = 160DCLK (固定) |
| SYNC | 横型フロントポーチ | THFP | 140 | 160 | 180 | tCLK |  |
| SYNC | 水平有効 | THA |  | 1024 |  | tCLK |  |
| SYNC | 垂直合計 | TV | 625 | 635 | 645 | 番目 |  |
| SYNC | 垂直パルス幅 | テレビ番組 |  | 3 | - | 番目 | tvpw + tvb = 23日（固定） |
| SYNC | 縦長のバックポーチ | テレビ | - | 20 | - | 番目 | tvpw + tvb = 23日（固定） |
| SYNC | 縦長のフロントポーチ | テレビFP | 2 | 12 | 22 | 番目 |  |
| SYNC | 垂直有効 | テレビ |  | 600 |  | 番目 |  |

DRM の display_timing 構造およびメンバーの説明は include/video/display_timing.h にあります:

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

RGB/MCU の場合、表示タイミングのクロック周波数によって VOP 出力フレーム レートが決まります。計算では、DRM タイミング プロパティ htotal および vtotal を使用します。以下に抜粋を示します。詳細については、include/drm/drm_modes.hを参照してください。

枠のレート計算はdrm_mode_vrefresh()によってdrivers/gpu/drm/drm_modes.cで行われます。フレームレートはfrで示されます、方式は次のとおりです。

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

#### 4.2.1 SPI の初期化 {#421-spi-initialization}

一部の RGB パネルでは、SPI を介した初期化コマンドが必要です。 drivers/gpu/drm/panel/panel-simple.c は、3 線式 9 ビット シリアル インターフェイス プロトコルをサポートしています。

![3線式9ビットSPI初期化プロトコル](/docs/rockchip-rgb-mcu/assets/cn-p20-1.webp)

*3 線式 9 ビット SPI 初期化プロトコル*

Rockchip SPI ハードウェアは 4/8/16 ビットの転送ユニットをサポートしますが、このプロトコルは 9 ビットを使用します。したがって、panel-simple は GPIO ビットバンギングを通じて SPI を実装します。

kernel-5.10 以降の一般的な構成:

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

CONFIG_SPI_GPIOを有効にし、sck-gpios、miso-gpios、mosi-gpiosおよび構成します

ハードウェアに応じた cs-gpios。 drivers/spi/spi-gpio.cを参照。パネル ノードは基本的に上記と同じですが、次の点が異なります。

互換性を「simple-panel-spi」に変更します。

Rockchip,cmd-type を「spi」に設定します。

panel-init-sequence/panel-exit-sequence に適切な init/deinit シーケンスを入力します。

カーネル 4.19 以前の場合、SPI RGB SDI/SCL/CS は、サードパーティの SPI ドライバーを使用せずに、シンプル パネルの GPIO によって直接エミュレートされます。 SDI は実際にはサポートされていないことに注意してください。SDI という名前の DTS プロパティはハードウェア SDO を参照していますが、これは初期バージョンのタイプミスです。例:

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

カーネル バージョンごとに SPI RGB 構成を参照します。

カーネル 4.19 以前: arch/arm64/boot/dts/rockchip/rk3308-evb-ext-v10.dtsi

カーネル 5.10 以降: arch/arm64/boot/dts/rockchip/rk3562-evb1-lp4x-v10-rgb-k350c4516t.dts

### 4.3 RGBインターフェース {#43-rgb-interface}

RGB ドライバーは drivers/gpu/drm/rockchip/rockchip_rgb.c です。 参照 DTS 構成:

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

VOP 1.0とVOP 2.0の異なるRGBノード構成 参照構成:

VOP 1.0: arch/arm/boot/dts/rv1106-evb-ext-rgb-v10.dtsi。

VOP 2.0: arch/arm64/boot/dts/rockchip/rk3562-evb1-lp4x-v10-rgb-FX070-DHM11BOE-A.dts。

実際のハードウェア接続に応じて pinctrl を選択してください。ピン順序の定義は rkxxxx-pinctrl.dtsi/rvxxxx-pinctrl.dtsi にあります。

### 4.4 MCUインターフェース {#44-mcu-interface}

MCUインターフェイスとMCUパネルドライバはdrivers/gpu/drm/rockchip/rockchip_rgb.cにあります。 DTSは、追加のMCUモード選択とタイミングでRGBと同じくらい基本的に同じです。 参照構成:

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

MCU ノード構成は VOP 1.0 と VOP 2.0 と異なる。 参照構成:

VOP 1.0: arch/arm/boot/dts/rv1106-evb-ext-mcu-v10.dtsi。

VOP 2.0: arch/arm64/boot/dts/rockchip/rk3562-evb1-lp4x-v10-mcu-k350c4516t.dts。ドライバーは、RGB ノードの下の Rockchip,data-sync-bypass を使用して MCU または RGB を選択します。プロパティを指定しないと、RGB がデフォルトになります。有効にすると MCU が選択されます。

カーネル 5.10 以降の場合は、MCU パネルを rgb ノードの下に配置します。カーネル 4.19 以前の場合は、simple-panel を通じて独立したノードとして初期化します。 RGB の下のシンプルパネルからパネル ノードを移動する場合は、次の点に注意してください。

ノードに mcu-panel という名前を付けます。ドライバーはこの名前を使用して、MCU パネルのパラメーターを識別および解析します。

互換性のあるプロパティは削除される可能性があります。それは必須ではありません。

MCUパネルは、ディスプレイモード、ピクセル形式、フレームレート(ドライバーICによって異なります)の初期化シーケンスと、オフまたは低電力モードに入るための決定的なシーケンスを必要とします。 パネル・インイット シーケンスおよびパネル・エクイティシースのため:

パネルの製造元がシーケンスを提供しますが、通常は C ファイルから DTS に変換する必要があります。

各シーケンス行には、左から右に、コマンド タイプ cmd/data、遅延 (ミリ秒)、データ長 (バイト)、およびデータが含まれます。

フレーム レートは通常、シーケンスの初期化中に設定され、パネル設定で計算されたレートと一致する必要があります。ドライバー IC のマニュアルの例には次のように記載されています。

![元のFRMCTR1フレームレート制御の登録テーブル](/docs/rockchip-rgb-mcu/assets/cn-p27-1.webp)

※オリジナルFRMCTR1フレームレートコントロールレジスタテーブル*

| FRMCTR1 (B1h) | D/CX | RDX | WRX | D[23:8] | D7..D0 | HEX |
| --- | --- | --- | --- | --- | --- | --- |
| コマンド | 0 | 1 | ↑ | XX | 1 0 1 1 0 0 0 1 | B1h |
| 第1パラメータ | 1 | 1 | ↑ | XX | FRS[3:0] / 0 / 0 / ディーバ[1:0] | B0h |
| 2番目のパラメータ | 1 | 1 | ↑ | XX | 0 / 0 / 0 / RTNA[4:0] | 11h |

![FRS/フレームレートマッピングのオリジナルエクセル](/docs/rockchip-rgb-mcu/assets/cn-p27-2.webp)

*FRS/フレームレート マッピングのオリジナルの抜粋*

| FRS[3:0] | CNT | Hz/TE オフ (R34h) | Hz / TE ON (R35h)、VBP+VFP &lt;24 |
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

mcu-timing は、ノーマルモード制御信号 CSN/WEN/REN を設定します。そのプロパティは以下の間隔に対応します。詳細なタイミングと間隔の要件は、DTS の例で使用されているパネルのデータシートから得られます。以下に、display-timing での mcu-timing と Clock-frequency の設定方法を説明します。

![MCU の正常なモード制御信号のタイミング](/docs/rockchip-rgb-mcu/assets/cn-p28-1.webp)

*MCU ノーマルモード制御信号のタイミング*

![パネル書き込み/読み取りタイミング](/docs/rockchip-rgb-mcu/assets/cn-p28-2.webp)

*パネル書き込み/読み出しタイミング*

![元のパネルのドライバーICのタイミングの条件](/docs/rockchip-rgb-mcu/assets/cn-p29-1.webp)

*オリジナルのパネルドライバーICのタイミング要件*

| 信号 | シンボル | パラメータ | 分 | マックス | ユニット | 説明 |
| --- | --- | --- | --- | --- | --- | --- |
| DCX | 味わう | アドレス設定時間 | 0 | - | ns | - |
| DCX | それ | アドレス保持時間（書き込み/読み取り） | 0 | - | ns | - |
| CSX | ち、 | CSX ハイパルス幅 | 0 | - | ns | - |
| CSX | TCS | チップセレクト設定（書き込み） | 15 | - | ns | - |
| CSX | トラック | チップセレクト設定（ID読み取り） | 45 | - | ns | - |
| CSX | trcsfm | チップセレクト設定（FM読み取り） | 355 | - | ns | - |
| CSX | TCSF | チップセレクト待ち(書き込み/読み出し) | 0 | - | ns | - |
| WRX | 二回 | 書き込みサイクル | 30 | - | ns | - |
| WRX | うーん | 書き込み制御の高持続時間 | 15 | - | ns | - |
| WRX | くるくる回る | 書き込み制御の Low 期間 | 15 | - | ns | - |
| RDX(FM) | trcfm | リードサイクル(FM) | 450 | - | ns | フレームメモリを読み出す |
| RDX(FM) | trdhfm | 読み取り制御ハイ持続時間 (FM) | 90 | - | ns | フレームメモリを読み出す |
| RDX(FM) | trdlfm | 読み取り制御ロー期間 (FM) | 355 | - | ns | フレームメモリを読み出す |
| RDX (ID) | trc | リードサイクル(ID) | 160 | - | ns | IDデータの読み取り |
| RDX (ID) | とーど | 読み取り制御の高持続時間 | 90 | - | ns | IDデータの読み取り |
| RDX (ID) | trdl | 読み取り制御の Low 期間 | 45 | - | ns | IDデータの読み取り |
| DB[23:0]、DB[17:0]、DB[15:0]、DB[8:0]、DB[7:0] | tdst | ライトデータの設定 | 10 | - | ns | 最大: CL=30pF;最小: CL=8pF |
| DB[23:0]、DB[17:0]、DB[15:0]、DB[8:0]、DB[7:0] | た | ライトデータホールド | 10 | - | ns | 最大: CL=30pF;最小: CL=8pF |
| DB[23:0]、DB[17:0]、DB[15:0]、DB[8:0]、DB[7:0] | トラット | 読み取りアクセス | - | 40 | ns | 最大: CL=30pF;最小: CL=8pF |
| DB[23:0]、DB[17:0]、DB[15:0]、DB[8:0]、DB[7:0] | トラットFM | 読み取りアクセス | - | 340 | ns | 最大: CL=30pF;最小: CL=8pF |
| DB[23:0]、DB[17:0]、DB[15:0]、DB[8:0]、DB[7:0] | 踏んだ | 読み取り出力の無効化 | 20 | 80 | ns | 最大: CL=30pF;最小: CL=8pF |

ptotal は mcu-pix-total で mcu-timing になります。 パネルデータシートは、tmin よりも短い値に MCU_PIX_TOTAL 間隔が必要です。

パネルのデータシートでは twc = 40 と示されていますが、ドライバー IC のデータシートでは twc = 30 と示されています。より大きな値を使用してください。

```text
tmin = T_CHW + T_AST + T_WC + T_CHW = 40 ns
```

たとえばパネルは、MEDIA_BUS_FMT_RGB888_3X8とMEDIA_BUS_FMT_RGB565_1X16をサポートしています。 cppはピクセルごとのサイクルを記述し、1つのピクセル(パネル構成を参照)を送信するために使用されるサイクルの数を記述してみましょう。 理論最大フレームレート、frs-maxおよびfrp-maxは、以下です。

```text
fr < 1000000000 / (htotal * ptotal * cpp * tmin)
htotal = hactive + hback-porch + hfront-porch + hsync-len = 345
vtotal = vactive + vback-porch + vfront-porch + vsync-len = 505
fr_s-max < 1000000000 / (345 * 505 * 3 * 40) ≈ 47.83 Hz
fr_p-max < 1000000000 / (345 * 505 * 1 * 40) ≈ 143.49 Hz
```

編集者注: 一般的なソースの式では `ptotal` が使用されますが、数値置換では `505` (記載されている `vtotal`) が使用されます。どちらも、式を黙って修正することなく保持されます。

したがって、ソースはシリアル rgb3x8 に対して frs = 45(Hz)、パラレル rgb1x16 に対して frp = 60(Hz) を選択します。

以下では、サフィックス s はシリアルを意味し、サフィックス p はパラレルを意味します。

display-timings のクロック周波数の値は次のとおりです。

```text
clock_s = fr_s * htotal * vtotal = 45 * 345 * 505 = 7840125
clock_p = fr_p * htotal * vtotal = 60 * 345 * 505 = 10453500
```

各プラットフォームはMCU dclkを制限します。 drivers/gpu/drm/rockchip/rockchip_rgb.cのmcu_max_dclk_rateを参照してください。 通常、150000000 Hzです。 チェックはrockchip_rgb_encoder_mode_valid()で実装されています。

dclkmax と初期化シーケンスで設定されたフレーム レート fr (通常は 60Hz) を使用して、最大 ptotal を計算します。

```text
ptotal_max < dclk_max / (cpp * clock) - 1
ptotal_s-max < 150000000 / (3 * 7840125) - 1 ≈ 5.38
ptotal_p-max < 150000000 / (1 * 10453500) - 1 ≈ 13.35
```

小さい方の値 ptotal = 5 を選択し、タイミング図から残りの mcu-timing 値を決定します。

最後に、計算された実際の値をデータシートのタイミング要件と照らし合わせて検証します。

実際の MCU dclk は、表示タイミングからの単純なクロック周波数ではありません。また、mcu-timing の mcu-pix-total とピクセルあたりのサイクル数にも依存します。

```text
dclk = clock * cpp * (ptotal + 1)
dclk_s = 7840125 * 3 * 6 = 141122250
dclk_p = 10453500 * 1 * 6 = 62721000
```

dclk 値が dclkmax 以下に残っています。実際の MCU_PIX_TOTAL の持続期間は次のとおりです。

```text
t_s = (ptotal + 1) * 1000000000 / dclk_s ≈ 42.52 ns
t_p = (ptotal + 1) * 1000000000 / dclk_p ≈ 95.66 ns
```

MCU_PIX_TOTALの持続期間tは40 nsを超過する条件を満たします。

#### 4.4.1 MCU バイパスのタイミング {#441-mcu-bypass-timing}

RK3308 や PX30 などの初期の MCU 対応プラットフォームは、バイパス モードと通常モードで同じタイミングを使用します。 RK3562 以降、IC 設計が最適化され、ドライバーはほとんどの書き込み/読み取りニーズにデフォルトのバイパス タイミングを提供します。 drivers/gpu/drm/rockchip/rockchip_vop_reg.c および drivers/gpu/drm/rockchip/rockchip_vop2_reg.c の vop_mcu_bypass_cfg 定義を参照してください。例:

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

デフォルトのバイパス タイミングがアプリケーションの要件を満たしていない場合は、DTS で指定します。 arch/arm/boot/dts/rk3506g-evb1-v10-mcu-k350c4516t.dts を参照:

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

バイパス モードには MCU 読み取りが含まれる場合があります。通常、最小読み取りタイミング制限は書き込みタイミング制限よりも大きいため (前のデータシートの例を参照)、mcu-bypass-timing は通常、書き込みと読み取りの両方の要件を満たすために読み取り制限から計算されます。

#### 4.4.2 MCUフレームの書き込み/読み出し {#442-mcu-frame-writeread}

MCU ノーマル モードでは、フレーム書き込み/読み取りにより、ステータス レジスタの読み取りや表示開始位置の変更など、フレーム間でホストとパネル間でコマンドを交換できます。これは、静電ストレス テストやフレームごとの表示開始更新が必要なパネルによく使用されます。

DTS の パネルフレーム シーケンスの設定で機能を有効にします。 arch/arm/boot/dts/rk3506g-evb1-v10-mcu-k350c4516t.dts を参照してください。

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

フレーム間の書き込み/読み取りは drivers/gpu/drm/rockchip/rockchip_rgb.c で実装されます。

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

特定のアプリケーション要件については、上記の作業項目の実装を変更します。

## 5. .. デバッグ手順 {#5-debugging-procedure}

1\。すべての RGB/MCU ピンのハードウェア接続を確認します。ピンのマッピングはプラットフォームごとに異なる場合があります。参照してください

上記のハードウェア接続。

![事例 RGB/MCU ピン接続](/docs/rockchip-rgb-mcu/assets/cn-p33-1.webp)

*RGB/MCUピン接続例*

2\。パネル データシートを使用して、イネーブル/リセット極性、電源シーケンス、およびバックライト PWM チャネルを構成します。 MCU パネルの場合は、正しい初期化シーケンスも設定します。

![設定例のリセット、有効化、バックライトのPWM接続](/docs/rockchip-rgb-mcu/assets/cn-p33-2.webp)

*リセット、イネーブル、バックライト PWM 接続の例*

3\。バックライトをオンにして、イネーブル/リセット レベルを再度確認します。それでも測定値が予期しない場合は、iomux が GPIO を正しく選択していることを確認してください。

## 6. .. 共通の問題 {#6-common-issues}

### 6.1 RGB/MCU で画像にノイズやずれが表示される {#61-rgbmcu-displays-an-image-with-noise-or-misalignment}

Display-timings の下で、pixelclk-active を使用して dclk 極性を反転してみてください。これにより、dclk とデータの相対位相が変化します。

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
