---
title: 'Rockchip GPIO 出力クロック: ピン マッピング、DTS、およびテスト手順'
description: Pinmux 用の Rockchip GPIO クロック出力リファレンス、サポートされているクロック周波数、DTS 構成、および SoC 固有のテスト例。
translation_key: 034-rockchip-gpio-output-clocks
slug: 034-rockchip-gpio-output-clocks
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: hardware
products:
- Sige7
- Sige5
- CM5
- AIM7
- AIM5
tags:
- Rockchip
- GPIO
- クロック出力
- ピンマックス
- DTS
keywords: ArmSoMのRockchipGPIOの出力クロック ピンマックスRK3588 RK3576
excerpt: SoC 固有の GPIO 出力クロック ピン マッピング、DTS パターン、および安全な検証手順。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Rockchip GPIO 出力クロック: ピン マッピング、DTS、およびテスト手順

このソース由来のリファレンスは、*Rockchip Gpio Output Clocks*、V1.4.0 (2025-04-16) に基づいています。 It is not an ArmSoM hardware validation report. RK3399、RK1808、RK3328、RK3308、RV1126、PX30、RK3566/RK3568、RK3588、RK3528、RK3576、RK2118、および RV1126B/RV1126B-P について説明します。出力を有効にする前に、ボードの回路図、コネクタの配線、IO 電圧ドメイン、ピンの所有権、リリースされた BSP およびターゲット SoC TRM を確認してください。 ArmSoM ボードについては、波形、信号整合性、またはペリフェラル互換性の結果は保証されていません。

The English source has 29 pages. It contains no extractable figure assets.法律/連絡先資料、対象読者、および改訂履歴を意図的に省略しています。 [編集後記](/docs/rockchip-gpio-output-clocks/EDITORIAL-NOTES.md)。

## 1. . GPIOクロック出力は、 {#1-what-gpio-clock-output-is-for}

SoC IO は、選択された内部基準クロックを出力して、外部発振器を置き換え、周辺回路を削減できます。これは、次の 3 つの条件がすべて満たされる場合にのみ機能します。

1. 選択したピンの IOMUX は、そのクロック出力機能をサポートします。
2. クロック ソースとレートは、対象となる消費者向けに設定されます。
3. IO ドライブの設定とボードの電気パスにより、許容可能な波形が生成されます。

情報源は、24 MHz クリスタルを交換する際の最高品質のオプションとして直接 24 MHz クリスタル バイパスを特定しています。 PLL 分周器の出力は低品質になる可能性があります。ペリフェラル自体の基準クロック制限によって、ペリフェラルが使用可能かどうかが決まります。この文書から安全なドライブ強度を推測しないでください。実際のボードで測定してください。

## 2. . ハードウェア対応 {#2-hardware-correspondence}

| SoC | 時計名 | GPIO | ソースでサポートされている周波数 |
|---|---|---|---|
| RK3288 | `SCLK_TESTOUT` | GPIO0_C1 | 24 MHz, 32 kHz |
| RK3328 | `SCLK_TESTOUT` | GPIO1_A6 | 24 MHz, 32 kHz |
| PX30 | `SCLK_TEST_OUT` | GPIO1_D6かGPIO0_B5 | 24 MHz, 32 kHz |
| RK3308 | `SCLK_TESTOUT` | GPIO0_A4 | 24 MHz, 32 kHz |
| RV1108 | `SCLK_TESTOUT` | GPIO0_A6 | 24 MHz, 32 kHz |
| RV1126 | `SCLK_TESTOUT` | GPIO1_A4 | 24 MHz, 32 kHz |
| RK3368 | `SCLK_TESTOUT` | GPIO0_B0 | 24 MHz, 32 kHz |
| RK3399 | `SCLK_TESTOUT` | GPIO2_D1かGPIO0_B0 | 24 MHz, 32 kHz |
| RK3566/8 | `CLK_WIFI` | GPIO0_A0 | 24 MHz |
| RK3566/8 | `CLK_MAC0_OUT` | GPIO2_C1 | 24/25/50/125 MHz |
| RK3566/8 | `CLK_MAC1_OUT` | GPIO3_B0かGPIO4_B3 | 24/25/50/125 MHz |
| RK3566/8 | `CLK_CIF_OUT` | GPIO4_C0 | 24/27/37.125 MHz |
| RK3566/8 | `CLK_CAM0_OUT` | GPIO4_A7 | 24/27/37.125 MHz |
| RK3588 | `REFCLKOUT` | GPIO0_A0 | 24 MHz |
| RK3588 | `CLK_GMAC_50M` | GPIO4_C3 | 50/125 MHz |
| RK3588 | `REFCLK25M_ETH0` | GPIO4_B0 | 25/50 MHz |
| RK3588 | `CLK_DEEPSLOW` | GPIO2_C5 | 32 kHz |
| RK3588 | `CLK_MIPI_CAMARAOUT_M0..M4` | GPIO4_B1, GPIO1_B6/B7/D6/D7 | 24/27/37.125 MHz |
| RK3588 | `CLK_CIF_OUT` | GPIO4_B4 | 24/27/37.125 MHz |
| RK3588 | `REFCLK25M_ETH1` | GPIO3_A6 | 25/50 MHz |

| SoC | Clock/output | GPIO | ソースでサポートされている周波数 |
|---|---|---|---|
| RK3528 | `CLK_REFOUT` | GPIO0_A1かGPIO3_C3 | 24 MHz |
| RK3528 | `CLK_DEEPSLOW` | GPIO3_C3かGPIO1_C3 | 32 kHz |
| RK3528 | `CLK_TESTOUT` | GPIO2_A5 | 構成に応じて異なります |
| RK3576 | `REF_CLK0/1/2_OUT` | GPIO0_A0/B4/B5 | 12/24/27/37.125 MHz |
| RK3576 | `CLK_32K_OUT` | GPIO0_A2 | 32 kHz |
| RK3576 | `ETH_CLK0/1_25M_OUT` | GPIO3_A4/GPIO2_D7; GPIO2_D6/GPIO1_D5 | 25/27/50/125 MHz |
| RK3576 | `VI_CIF_CLKOUT` | GPIO3_A2 | 24/27/37.125 MHz |
| RK3576 | `CAM_CLK0/1/2_OUT` | GPIO3_D7/GPIO2_D2; GPIO4_A0/GPIO2_D6; GPIO4_A1/GPIO2_D7 | 24/25/26/27/37.125/50 MHz |
| RK3576 | `UFS_REFCLK` | GPIO4_D1 | 24/26 MHz |
| RK2118 | `REF_CLK0/1_OUT` | GPIO3_B1 / GPIO0_A3 | 24/24.576/40/49.152/50 MHz |
| RK2118 | `ETH_CLK_25M_OUT` | GPIO0_A2 | 25/50 MHz |
| RK2118 | `OSC_CLK_OUT` / `CLK_32K` | GPIO0_B3 / GPIO0_A4 | 水晶バイパス/32 kHz |
| RV1126B/P | `SAI0/1/2_MCLK` | GPIO7_A2/GPIO6_A4; GPIO1_B0/GPIO4_A3; GPIO3_B6/GPIO5_A3 | 12.288/24/24.576/49.152 MHz |
| RV1126B/P | `CAM_CLK0..3_OUT`, `VI_CIF_CLKOUT`, `ETH_CLK_25M_OUT` | ソース定義の代替ピン | 24/25/26/27/37.125/50 MHz |
| RV1126B/P | `CLK_32K_OUT` / `CLK_REFOUT` | GPIO0_A2 / GPIO0_A0 | 32 kHz / 24 MHz |

同じパッドが複数の行に表示される場合があります。 Pinmux、パッケージ、およびボードのルーティングが実際の機能を選択します。 2 つの選択肢を同時に有効にしないでください。

## 3. . DTSパターン {#3-dts-pattern}

ソースでサポートされているプログラマブル出力の場合は、pinctrl を選択し、目的のクロックをバインドし、必要に応じて親を設定し、レートを指定します。

```dts
pinctrl-names = "default";
pinctrl-0 = <&test_clkout>;
assigned-clocks = <&cru SCLK_TESTOUT>;
assigned-clock-parents = <&xin24m>;
assigned-clock-rates = <24000000>;
clocks = <&cru SCLK_TESTOUT>;
clock-names = "soc_24M";
```

識別子は SoC によって異なります (`SCLK_TEST_OUT`、`SCLK_TESTCLKOUT1/2`、`CLK_WIFI`、`CLK_CIFOUT_OUT`、またはカメラ/イーサネット出力)。 pinctrl グループも SoC およびボード固有です。 RK3528 は特別に呼び出されます。 `CLK_TESTOUT` は内部セルフテスト用に予約されています。 `CLK_REFOUT` は 24 MHz に固定されており、有効/無効のみ可能です。 `CLK_DEEPSLOW` は 32 kHz に固定されており、有効/無効およびレート変更はサポートされていません。そこで必要なのは pinctrl だけです。

## 4. . ランタイムテスト例 {#4-runtime-test-examples}

debugfs は開発イメージ上でのみ使用し、指定されたクロック/ノードとピン機能が確認された後にのみ使用してください。これらのソース例は SoC 固有です。

```sh
# RK3399: select 24 MHz and enable testout1, then pinmux GPIO2_D1
echo 24000000 > /sys/kernel/debug/clk/clk_testout1_pll_src/clk_rate
echo 24000000 > /sys/kernel/debug/clk/clk_testout1/clk_rate
echo 1 > /sys/kernel/debug/clk/clk_testout1/clk_enable_count
io -4 0xff77e004 0x000c0008

# RK3566/RK3568: 25 MHz MAC0 output
echo 25000000 > /sys/kernel/debug/clk/clk_mac0_out/clk_rate
echo 1 > /sys/kernel/debug/clk/clk_mac0_out/clk_enable_count
io -4 0xfdc60048 0x00070003

# RK3588: 50 MHz GMAC output, 6.1-style prepare-enable node
echo 50000000 > /sys/kernel/debug/clk/clk_gmac_50m/clk_rate
echo 1 > /sys/kernel/debug/clk/clk_gmac_50m/clk_prepare_enable
io -4 0xfd5f8090 0xf0001000

# RK3576: 50 MHz Ethernet reference output
echo 50000000 > /sys/kernel/debug/clk/refclko25m_gmac0_out/clk_rate
echo 1 > /sys/kernel/debug/clk/refclko25m_gmac0_out/clk_prepare_enable
io -4 0x26044064 0x000f0003
```

RK3288、RK3328、PX30、RK3308、RV110X、RV1126、RK3368、RK3528、RK2118、および RV1126B/P の追加のソース コマンド シーケンスは、クロスプラットフォーム コマンドとして表現されるのではなく、ペアの PDF インベントリに SoC 固有のソース マテリアルとして意図的に保持されます。 `io -4` 書き込みを無関係な SoC に貼り付けないでください。CRU/GRF アドレス、書き込みマスク セマンティクス、およびフィールド レイアウトが異なります。

## 5. .. BSP導入ノート {#5-bsp-implementation-notes}

ソースは、クロック バインディング ID、親名配列、および `GATE`/`MUX`/`COMPOSITE` (または同等の) ブランチを関連する Rockchip クロック ドライバーに追加し、DTS からそれを参照します。代表的なパターンは次のとおりです。

```c
PNAME(mux_sclk_testout_p) = { "xin24m", "armclk", /* SoC-specific parents */ };
COMPOSITE(SCLK_TESTOUT, "sclk_testout", mux_sclk_testout_p,
          CLK_SET_RATE_NO_REPARENT, /* target SoC registers and fields */);
```

これは、すべてのSoCのコードをコンパイルできないパターンです。 ターゲットカーネル生成、その結合ヘッダーおよびCRUドライバの正確なパッチセクションを使用します。 DTS制御が不明な場合は、ソースはピンセルのドキュメントに相談する警告します。 IO-rich RK3568/RK3588デザインでは、最初に有効なクロックツーIO対応を特定し、SoC例に従う。

## 6. .. 検証チェックリスト {#6-verification-checklist}

1. 選択したパッドが物理的に配線されており、ブート/デバッグ/ストレージによって使用されておらず、互換性のある IO 電圧ドメイン内にあることを確認します。
2. pinctrl が同じパッド名の GPIO 機能ではなく、クロック機能を適用していることを確認します。
3. プローブする前に、`clk_summary` で親/レート/有効状態を確認してください。
4. SoC ボールだけでなく、ペリフェラル ピンでも周波数、デューティ サイクル、振幅、起動動作を測定します。
5. ダウンストリーム周辺機器の耐性テストとシステムのサスペンド/再開テストを実行します。イーサネットとオーディオについては、負荷時のリンク/クロック ロックの動作を検証します。
