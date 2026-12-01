---
title: 'Rockchip FLEXBUS ガイド: 動作モード、カーネル、および DTS 構成'
description: 'Rockchip FLEXBUS ガイド: 完全な技術セクション、コード、パラメータ、およびソースの注意事項を含む動作モード、カーネルおよび DTS 構成。'
translation_key: 059-rockchip-flexbus
slug: 059-rockchip-flexbus
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- Rockchip
- FLEXBUS
keywords: ArmSoM Rockchip Rockchipフレックスバス
excerpt: 'Rockchip FLEXBUS ガイド: 完全な技術セクション、コード、パラメータ、およびソースの注意事項を含む動作モード、カーネルおよび DTS 構成。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip FLEXBUS ガイド: 動作モード、カーネル、および DTS 構成

この完全なソースベースの技術の記事はArmSoMプラットフォームリファレンスです。 ソーススコープ:RK3576、Linuxカーネル6.1。 実際のボード、SoC、SDK/BSPブランチ、ピン、周辺機器を検証して使用する前に確認します。 ボードレベルのハードウェア検証が行われず、すべてのArmSoMボードのサポートは黙っていません。 出力と測定は、ArmSoMテスト結果ではなく、ソース例です。

中国語は中国の情報源に従います。英語は英語のソースに従います。英語の技術本体をロシア語に完全に翻訳します。コード、コメント、コマンド出力はソース言語を保持します。ソース技術団体には独立した技術図や表は含まれていません。何も発明されていません。

ソースのバージョンはどちらも V1.0.0 です。

**操作上の注意:** 予約メモリ、DMA、ピンの多重化、およびデバイスの書き込みはハードウェアに影響を与えます。読み取り用のコマンドが用意されています。ハードウェア操作は実行されませんでした。回路図、電源、タイミング、実際のデバイスを検証します。 DTS 内の xxx または省略記号はソース プレースホルダーであり、完全に使用可能な構成ではありません。

ソースと修復: [編集メモ](/docs/rockchip-flexbus/EDITORIAL-NOTES.md)。公式参照: [ArmSoM](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)。

ソース製品バージョン表 (PDF p.2; ソース範囲、ボードレベルの検証ではありません):

| チップセット | カーネルのバージョン |
| --- | --- |
| RK3576 | 6.1 |

<!-- Source EN PDF p.5, block 0 -->

## 1. . FLEXBUSの概要 {#1-flexbus-overview}

<!-- Source EN PDF p.5, block 1 -->

FLEXBUS モジュールは、FLEXBUS0とFLEXBUS1の2つの部品で構成されます。 FLEXBUS0はTXをサポートし、TXは一部のモードでサポートされています。 FLEXBUS1はRXのみをサポートしています。 FLEXBUS0とFLEXBUS1はそれぞれ1つの周辺機器に接続することができます。 FLEXBUS0とFLEXBUS1の両方を使用できます。または、FLEXBUS0またはFLEXBUS1のみを使用できます。

<!-- Source EN PDF p.5, block 2 -->

FLEXBUS0は、以下のモードをサポートしています。

<!-- Source EN PDF p.5, block 3 -->

1 円 高速並列DAC(DAC)

<!-- Source EN PDF p.5, block 4 -->

. . SPI プロトコルをシングル/クォード SPI 伝送に主に使用し、外部 SPI フラッシュと QSPI スクリーンをサポートしています。

<!-- Source EN PDF p.5, block 5 -->

FLEXBUS1は、以下のモードをサポートしています。

<!-- Source EN PDF p.5, block 6 -->

1 円 高速並列ADC(短距離用ADC)

<!-- Source EN PDF p.5, block 7 -->

. . DVP(ディバイス)

<!-- Source EN PDF p.5, block 8 -->

FLEXBUS0 と FLEXBUS1 それぞれ 1 CLK、1 CSn と 16 データピンがあります。 プラットフォームの制限や IOMUX の設定に依存して使用できる実際のピン。

<!-- Source EN PDF p.5, block 9 -->

## 2. . FLEXBUSの活用 {#2-use-of-flexbus}

<!-- Source EN PDF p.5, block 10 -->

### 2.1 カーネル構成 {#21-kernel-configuration}

<!-- Source EN PDF p.5, block 11 -->

`Device Drivers -> Multifunction device drivers -> Rockchip Flexbus`

<!-- Source EN PDF p.5, block 12 -->

### 2.2 dtsi 構成 {#22-dtsi-configuration}

<!-- Source EN PDF p.5, block 13 -->

RK3576プラットフォームとRK3576 TEST1ボード、DAC用FLEXBUS0、ADC用FLEXBUS1など

<!-- Source EN PDF p.5, block 14 -->

rk3576.dtsi:

<!-- Source EN PDF p.5, block 15 -->

```text
flexbus: flexbus@2a2f0000 {
    compatible = "rockchip,rk3576-flexbus";
    reg = <0x0 0x2a2f0000 0x0 0x200>;
    interrupts = <GIC_SPI 369 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru CLK_HSGPIO_TX>, <&cru CLK_HSGPIO_RX>,
    <&cru ACLK_HSGPIO>, <&cru HCLK_HSGPIO>;
    clock-names = "tx_clk_flexbus", "rx_clk_flexbus",
    "aclk_flexbus", "hclk_flexbus";
    rockchip,grf = <&ioc_grf>; // GRF needs to be configured for FLEXBUS
    status = "disabled";
    flexbus_adc: adc {
        ......
    };
    flexbus_dac: dac {
        ......
    };
};
```

<!-- Source EN PDF p.6, block 17 -->

必要なモードに基づいて、子ノード構成(例えば、flexbus_adcとflexbus_dac)を変更します。詳細は各モードに対応するドキュメントを参照してください。その他の設定は通常変更する必要はありません。

<!-- Source EN PDF p.6, block 18 -->

arch/arm64/boot/dts/rockchip/rk3576-test1.dtsi:

<!-- Source EN PDF p.6, block 19 -->

```text
&flexbus {
    rockchip,flexbus0-opmode = <ROCKCHIP_FLEXBUS0_OPMODE_DAC>; // FLEXBUS0 selects DAC mode
    rockchip,flexbus1-opmode = <ROCKCHIP_FLEXBUS1_OPMODE_ADC>; // FLEXBUS1 selects ADC mode
    status = "okay"; // Enable FLEXBUS
};
&flexbus_adc {
    pinctrl-names = "default";
    pinctrl-0 = <&flexbus1m4_csn &flexbus1_clk
             &flexbus1_d0 &flexbus1_d1 &flexbus1_d2 &flexbus1_d3
             &flexbus1_d4 &flexbus1_d5 &flexbus1_d6 &flexbus1_d7
             &flexbus1_d8 &flexbus1_d9 &flexbus1_d10 &flexbus1_d11
             &flexbus1m1_d12 &flexbus1m1_d13 &flexbus1m1_d14 &flexbus1m1_d15>;
// Configure IOMUX for FLEXBUS1 ADC mode
    status = "okay"; // Enable ADC mode
};
&flexbus_dac {
    pinctrl-names = "default";
    pinctrl-0 = <&flexbus0m4_csn &flexbus0_clk
             &flexbus0_d0 &flexbus0_d1 &flexbus0_d2 &flexbus0_d3
             &flexbus0_d4 &flexbus0_d5 &flexbus0_d6 &flexbus0_d7
             &flexbus0_d8 &flexbus0_d9 &flexbus0_d10 &flexbus0_d11
             &flexbus0_d12 &flexbus0m0_d13 &flexbus0m0_d14 &flexbus0m0_d15>;
// Configure IOMUX for FLEXBUS0 DAC mode
    status = "okay"; // Enable DAC mode
};
```

<!-- Source EN PDF p.6, block 20 -->

FLEXBUS0およびFLEXBUS1で使用される実際のモードに「ロックチップ、フレックスバス0-opmode」および「ロックチップ、フレックスバス1-opmode」を置きます。モードはinclude/dt-bindings/mfd/rockchip-flexbus.hで定義されます。使用しない場合は、ROCKCHIP_FLEXBUS0_OPMODE_NULLかROCKCHIP_FLEXBUS1_OPMODE_NULLに置いて下さい。

<!-- Source EN PDF p.7, block 21 -->

### 2.3 ドライバーファイル {#23-driver-file}

<!-- Source EN PDF p.7, block 22 -->

ドライバーファイルはdrivers/mfd/rockchip-flexbus.cです。ここでは、レジスタの読み取り/書き込みや初期化などの基本的な操作のみを説明します。各モードのコードは、対応するフレームワークにあります。各モードの対応するドキュメントを参照してください。

{% endraw %}
