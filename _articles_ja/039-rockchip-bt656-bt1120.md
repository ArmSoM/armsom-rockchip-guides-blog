---
title: 'Rockchip BT.656 / BT.1120 TX: タイミング、ピン マッピング、および Linux ディスプレイ構成'
description: プログレッシブ/インターレース タイミング、EAV/SAV、プラットフォーム サポート、配線、DTS および DRM 構成、および 12 件のソース FAQ に関する完全なリファレンス。
translation_key: 039-rockchip-bt656-bt1120
slug: 039-rockchip-bt656-bt1120
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- Rockchip
- BT.656
- BT.1120
- DRM
- ディスプレイ
keywords: ArmSoMRockchipBT656 BT1120 TX DTS Linux DRM RK3588 RK3576
excerpt: プログレッシブ/インターレース タイミング、EAV/SAV、プラットフォーム サポート、配線、DTS および DRM 構成、および 12 件のソース FAQ に関する完全なリファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Rockchip BT.656 / BT.1120 TX: タイミング、ピン マッピング、および Linux ディスプレイ構成

これは、Rockchip BT.656 TX および BT.1120 TX 開発者ガイド V2.2.0 (RK-YH-YF-178) を完全に適応させたものです。中国語の PDF のみが提供されました。英語とロシア語は全訳です。 6 つのソース図はすべてその PDF からのものです。図内の既存の英語ラベルは、英語のソース PDF を意味しません。テーブルは編集可能で、画像に埋め込まれたテーブルはコピー可能なデータとともに元の図を保持します。

これは Rockchip BSP プラットフォームのリファレンスであり、すべての ArmSoM ボードでのサポートを約束するものではありません。ソース製品バージョンの表は次のとおりです。 RK3576 は機能と配線のセクションに表示されますが、このカーネル バージョンの表には含まれていません。そのためにカーネルのバージョンが発明されたわけではありません。 ArmSoM [Sige5](https://docs.armsom.org/armsom-sige5) (RK3576) または [Sige7](https://docs.armsom.org/armsom-sige7) (RK3588) では、配線されたピン、キャリア ハードウェア、電源、レシーバー、SDK/BSP、およびカーネル ドライバーを確認した後でのみ、このリファレンスを使用してください。 ArmSoM ハードウェア検証は実行されていません。以下の例はソースの例です。

| チップ | カーネルのバージョン |
|---|---|
| RV1109/RV1126 | Linux カーネル 4.19 以降 |
| RV1103/RV1106 | Linux カーネル 5.10 以降 |
| RK356X | Linux カーネル 4.19 以降 |
| RK3588 | Linux カーネル 5.10 以降 |
| RK3562 | Linux カーネル 5.10 以降 |
| RK3506 | Linux カーネル 6.1 以降 |
| RV1126B | Linux カーネル 6.1 以降 |

## 1. . 基本コンセプト {#1-basic-concepts}

BT.656 と BT.1120 はそれぞれ SDTV インターフェイスと HDTV インターフェイスを定義します。 EAV および SAV タイミング基準コードは、ブランキング中に埋め込み同期を伝送します。データは YCbCr 4:2:2 を使用します。一部のマニュアルでは、これらの信号をビデオ信号または YUV 信号と呼んでいます。ソースで説明されている RK プラットフォームでは、画像データとタイミング基準コードの両方の深さが 8 ビットです。 Rec に相談してください。 ITU-R BT.1120 および Rec.プロトコルの詳細については、ITU-R BT.656 を参照してください。

### 1.1 プログレッシブ（P）スキャンのタイミング {#11-progressive-p-scan-timing}

![進歩的なスキャン:フレーム内の活動的なビデオ、blankingおよびEAV/SAVの位置](/docs/rockchip-bt656-bt1120/assets/cn-p04-figure1.webp)

### 1.2 インターレース (I) スキャンのタイミング {#12-interlaced-i-scan-timing}

![インターレーススキャン:2つの分野のための活動的なビデオ、ブランキングおよび参照コード](/docs/rockchip-bt656-bt1120/assets/cn-p05-figure1.webp)

### 1.3 タイミング基準コード {#13-timing-reference-codes}

最初の 3 つの単語は `0xFF, 0x00, 0x00` に固定されています。 4 番目はスキャン位置によって異なります。 Bit9 は 1 に固定されています。Bit8(F) では、ソースは F=0 を偶数フィールド、F=1 を奇数フィールドとして記述しています。ビット 7(V) は、アクティブなビデオを含むラインの場合は 0、それ以外の場合は 1 です。ビット 6(H) は SAV の場合は 0、EAV の場合は 1 です。 Bit[5,2] (P3,P2,P1,P0) は F/V/H から計算されます。ビット[1,0]は0に固定されます。 8 ビット RK 演算の場合、これらの下位 2 ビットは存在しないと見なすことができます。

```text
Bit5 = V XOR H
Bit4 = F XOR H
Bit3 = F XOR V
Bit2 = F XOR V XOR H
```

![リファレンスコードビットの割り当てとプログレッシブ/インターレース定義](/docs/rockchip-bt656-bt1120/assets/cn-p06-figure1.webp)

| 言葉 | 9 (MSB) | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 (LSB) |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 1 | F | V | H | P3 | P2 | P1 | P0 | 0 | 0 |

ソース図はさらに、インターレース/セグメント化フレーム システムのフィールド/セグメント 2 で F=1 とフィールド/セグメント 1 で F=0 を定義します。フィールド/セグメントのブランキング中は V=1、それ以外の場合は 0。プログレッシブ システムでは F=0。フレームブランキング中は V=1、それ以外の場合は 0。どちらの場合も、EAV の場合は H=1、SAV の場合は H=0 です。各 (F、V、H) の組み合わせの保護ビットは次のとおりです。

![SAV/EAV保護ビットテーブル](/docs/rockchip-bt656-bt1120/assets/cn-p07-figure1.webp)

| ビット9 | F | V | H | P3 | P2 | P1 | P0 | ビット1 | ビット0 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |

これらの定義を組み合わせると、ブランキング期間の次のタイミング参照コードが得られます。

| EAV | CODE | SAV | CODE |
|---|---|---|---|
| 1 | 0XFF 0X00 0X00 0X9D | 0 | 0XFF 0X00 0X00 0X80 |
| 3 | 0XFF 0X00 0X00 0XB6 | 2 | 0XFF 0X00 0X00 0XAB |
| 5 | 0XFF 0X00 0X00 0XDA | 4 | 0XFF 0X00 0X00 0XC7 |
| 7 | 0XFF 0X00 0X00 0XF1 | 6 | 0XFF 0X00 0X00 0XEC |

## 2. . RKプラットフォームのサポート {#2-rk-platform-support}

| SoC プラットフォーム | BT.656のサポート | BT.1120のサポート | スキャンモード |
|---|---|---|---|
| RV1109/RV1126 | N | Y | プログレッシブのみ |
| RV1103 | Y | N | プログレッシブおよびインターレース |
| RV1106 | Y | Y | プログレッシブおよびインターレース |
| RK3566/RK3568 | Y | Y | プログレッシブおよびインターレース |
| RK3588 | Y | Y | プログレッシブおよびインターレース |
| RK3562 | Y | Y | プログレッシブおよびインターレース |
| RK3576 | Y | Y | プログレッシブおよびインターレース |
| RK3506 | Y | Y | プログレッシブおよびインターレース |
| RV1126B | Y | Y | プログレッシブおよびインターレース |

## 3. . ハードウェア接続 {#3-hardware-connections}

### 3.1 RV1109/RV1126/RV1103/RV1106/RK3566/RK3568/RK3588 {#31-rv1109rv1126rv1103rv1106rk3566rk3568rk3588}

以下の 3 つの配線配置がサポートされています。実際の配線に合わせて、DTS またはコンバータドライバのマッチング`bus_format` を設定してください。

![bus_format とのBT.656 および 2 つの BT.1120 の配線の整理](/docs/rockchip-bt656-bt1120/assets/cn-p08-figure1.webp)

| インターフェース | 時計 | D15 | D14 | D13 | D12 | D11 | D10 | D9 | D8 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | bus_format |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BT.656 | 時計 | - | - | - | - | - | - | - | - | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | MEDIA_BUS_FMT_UYVY8_2X8 |
| BT.1120 (1) | 時計 | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 | C7 | C6 | C5 | C4 | C3 | C2 | C1 | C0 | MEDIA_BUS_FMT_YUYV8_1X16 |
| BT.1120 (2) | 時計 | C7 | C6 | C5 | C4 | C3 | C2 | C1 | C0 | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 | MEDIA_BUS_FMT_UYVY8_1X16 |

### 3.2 RK3562/RK3576/RK3506/RV1126B {#32-rk3562rk3576rk3506rv1126b}

BT.656 は、画像データを m0 ピン グループと m1 ピン グループの両方に同時に送信し、必要に応じてシングル ディスプレイまたはミラーリングされたデュアル ディスプレイを可能にします。

| コンポーネント名 | ピン名 | BT1120 | BT656 |
|---|---|---|---|
| バスフォーマット | × | MEDIA_BUS_FMT_YUYV8_1X16/ MEDIA_BUS_FMT_UYVY8_1x16 | MEDIA_BUS_FMT_UYVY8_2X8 |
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

RV1126B-P は、以前の RV1126 配線との互換性を保持するためにデータマップを導入しています。 データマップは、データを運ぶピンを選択します。 `include/dt-bindings/display/rockchip_vop.h` の定義は次のとおりです。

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

RV1126B のデフォルト配線は、以下に示すように、それぞれ `ROCKCHIP_BT1120_DATA_MAP_DATA_WITH_DUMMY_0` および `ROCKCHIP_BT656_DATA_MAP_DATA_WITH_DUMMY_0` に対応します。

| コンポーネント名 | ピン名 | BT1120 | BT656 |
|---|---|---|---|
| バスフォーマット | × | MEDIA_BUS_FMT_YUYV8_1X16/ MEDIA_BUS_FMT_UYVY8_1x16 | MEDIA_BUS_FMT_UYVY8_2X8 |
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

以前のRV1126配線に一致させるために、RV1126B-PはBT.1120およびBT.656のための`ROCKCHIP_BT1120_DATA_MAP_DATA_PADLO`にデフォルトでデフォルトで`ROCKCHIP_BT656_DATA_MAP_PADLO`。 接続続きます。

![デフォルト RV1126B-P 配線](/docs/rockchip-bt656-bt1120/assets/cn-p12-figure1.webp)

| インターフェース | 時計 | D15 | D14 | D13 | D12 | D11 | D10 | D9 | D8 | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | bus_format |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BT.656 | 時計 | - | - | - | - | - | - | - | - | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | MEDIA_BUS_FMT_UYVY8_2X8 |
| BT.1120 (1) | 時計 | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 | C7 | C6 | C5 | C4 | C3 | C2 | C1 | C0 | MEDIA_BUS_FMT_YUYV8_1X16 |
| BT.1120 (2) | 時計 | C7 | C6 | C5 | C4 | C3 | C2 | C1 | C0 | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 | MEDIA_BUS_FMT_UYVY8_1X16 |

プラットフォームは、通常、あらかじめ定義された配線を持ち、追加の設定を必要としません。変更が必要な場合は、DTSを使用してください。 この例では、RV1126Bは、以前のRV1126配線を使用します。 RV1126B-Pのデフォルトです。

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

## 4. . ソフトウェア構成 {#4-software-configuration}

### 4.1 BT.656/BT.1120の有効化 {#41-enabling-bt656bt1120}

(1) 受信デバイスに送信側ソフトウェア ドライバーが必要ない (DRM コネクタの登録がない) 場合は、DTS パネル ノードを構成します。

```text
 panel {
    ……

    bus-format = MEDIA_BUS_FMT_YUYV8_1X16; //or
 MEDIA_BUS_FMT_YUYV8_1X16/MEDIA_BUS_FMT_UYVY8_1X16
    ……
 }
```

(2) 送信機側のドライバーとDRMコネクタの登録が必要な場合は、上記DTS方式を使用して、またはコネクタのドライバの`drm_connector_helper_funcs -> get_modes`でフォーマットを設定してください。 `drivers/gpu/drm/bridge/sii902x.c` を参照してください。

```text
 static int sii902x_get_modes(struct drm_connector *connector)
 {
    u32 bus_format = MEDIA_BUS_FMT_YUYV8_1X16;//depend on hardware

    ……
    drm_display_info_set_bus_formats(&connector->display_info, &bus_format, 1);
    ……
 }
```

いずれかの方法で `bus_format` を設定すると、VOP ドライバーは BT.656/BT.1120 を有効にし、対応するピン マッピングを設定します。

### 4.2 タイミング設定 {#42-timing-configuration}

タイミング設定方法は3つあります。 まず、固定解像度の製品を、DTSパネルノードでタイミングを設定します。 進歩的な例:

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

インターレースの例:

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

次に、EDIDを読み取ります。ディスプレイが複数の解像度をサポートし、EDID を提供する場合は、sii902x ドライバーに従い、DDC/I2C 経由で EDID を読み取り、サポートされているモードを取得します。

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

第三に、コネクターのドライバーのモードを定義して下さい。 デバッグ中や、I2C/DDC チャネルなしで複数の解像度が必要な場合に便利です。 sii902x.c からの例:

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

## 5. .. よくある質問 {#5-frequently-asked-questions}

### 5.1 全範囲か限定範囲か? {#51-full-range-or-limited-range}

出力は限られた範囲を使用します: アクティブな画像データは `[16, 235]`; `0xFF, 0x00` を含むことができるのはタイミング基準コードのみです。

### 5.2 設定された出力はどのように確認できますか? {#52-how-can-the-configured-output-be-checked}

`cat /sys/kernel/debug/dri/0/summary`を実行し、VOP/VPの下の`bus_format`を検査し、セクション3の表と比較します。 ソース出力例:

```text
 cat /sys/kernel/debug/dri/0/summary
    Video Port0: ACTIVE

    ……
    bus_format[2025]: YUV8_1X24
    ……
```

### 5.3 信号は標準に基づいていますか? {#53-are-the-signals-standards-based}

情報源は「はい」と答えています。設計は Rec に基づいています。 ITU-R BT.656 および Rec. ITU-R BT.1120。これは、この記事のために実行された独立したコンプライアンス テストではありません。 §5.12 のブランキングデータの違いにも注意してください。

### 5.4 シングルエッジまたはデュアルエッジトリガ? {#54-single-edge-or-dual-edge-triggering}

シングルエッジトリガが使用されます。デフォルトでは、クロックの立ち上がりエッジがデータの中央に配置されます。レシーバーがそこで立ち下がりエッジを必要とする場合は、DTS `pixelclk-active` を `1` に設定します。

### 5.5 DTS 参照ファイル {#55-dts-reference-files}

```text
BT.656: arch/arm64/boot/dts/rockchip/rk3568-evb6-ddr3-v10-rk630-bt656-to-cvbs.dts
BT.1120: arch/arm64/boot/dts/rockchip/rk3568-evb2-lp4x-v10-bt1120-to-hdmi.dts
```

### 5.6 サードパーティ製コンバータはどのように動作しますか? {#56-how-are-third-party-converters-driven}

レジスタ プログラミングを行わずに電源投入後にコンバータが動作する場合は、DTS パネル ノードで GPIO と電源を構成し、正しい電力が供給されていることを確認します。追加のドライバーは必要ありません。 `rockchip_rgb.c` は、DRM エンコーダーとコネクタを登録します。

レジスタ プログラミングが必要な場合は、DTS GPIO と電源を構成し、コンバータ ドライバを実装します。 `rockchip_rgb.c` はエンコーダーを登録します。コンバータ ドライバーは、DRM ブリッジを介してリンクされたコネクタを登録します。 `drivers/gpu/drm/bridge/sii902x.c` を参照してください。

### 5.7 RK628 BT.1120の使い方は? {#57-how-is-rk628-bt1120-used}

出典は`Rockchip_DRM_RK628_Porting_Guide_CN`を参照しています。

### 5.8 カメラBT.656/BT.1120との関係 {#58-relationship-to-camera-bt656bt1120}

このガイドでは、パラレル出力 BT.656 TX/BT.1120 TX について説明します。カメラインターフェースはパラレル入力BT.656 RX/BT.1120 RX。これらは同じプロトコルを使用します。 RX 開発ドキュメントは、ベンダーのテクニカル サポートまたは ISP チームを通じて入手する必要があり、この TX ガイドには記載されていません。

### 5.9 VOPとの関係 {#59-relationship-to-vop}

BT.656/BT.1120 は、同期機能が組み込まれたパラレル出力です。 VOP は複数のレイヤー (バッファー) を合成し、その結果をこれらのインターフェイスを通じて送信します。

### 5.10 RGBとの関係 {#510-relationship-to-rgb}

BT.656/BT.1120 は組み込み同期を使用します。 RGB には個別の HSYNC/VSYNC/DEN 信号があります。これらは、ディスプレイとパイプラインの直接的な関係のない独立したディスプレイ インターフェイスですが、IO ピンは多重化されている可能性があります。

### 5.11 HSYNC/VSYNC/DEN は外部 IO にルーティングされていますか? {#511-are-hsyncvsyncden-routed-to-external-io}

- RV1126/RV1109/RK3562/RK3576: 全てが露出している; データは1クロックサイクルで同期信号をラグします。
- RV1126B: 全てが露出しています。BT.1120データは同期です。BT.656データは2クロックサイクルで遅れます。
- RK3566/RK3568/RK3588: どれも露出します。
- RV1103/RV1106/RK3506: 全てが露出され、データは同期です。

### 5.12 ブランキングデータ {#512-blanking-data}

RV1126/RK3566/RK3568/RK3588、BT.656 空白データは `0x80 0x10 0x80 0x10` です; Y および UV チャネル両方BT.1120 はまた `0x80 0x10 0x80 0x10` を使用します。 ソースは、この BT.1120 空白データはプロトコルと異なることを明確にし、敏感な受信機に表示問題を引き起こす可能性があります。

他のプラットフォームでは、BT.656 ブランキング データは `0x80 0x10 0x80 0x10` です。 BT.1120 は、Y で `0x80` を使用し、UV で `0x10` を使用します。これらのソース値は、Y/UV を交換せずに保持されます。

## 編集メモ {#editorial-notes}

ソースの小文字の x (`MEDIA_BUS_FMT_UYVY8_1x16`)、DTS パネルの例で繰り返されたマクロ、および §5.2 `YUV8_1X24` の出力は保持されます。実際のカーネル バインディングおよびドライバーと照らし合わせてチェックしてください。 §5.12 の Y/UV 値と §1.3 のフィールド番号の説明は、サイレントに変更してはなりません。 [編集記録全文](/docs/rockchip-bt656-bt1120/EDITORIAL-NOTES.md)。
