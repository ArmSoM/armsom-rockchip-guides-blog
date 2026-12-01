---
title: 'Rockchip FLEXBUS FSPI ガイド: SPI NOR フラッシュ、カーネル、および DTS'
description: 'Rockchip FLEXBUS FSPI ガイド: SPI NOR フラッシュ、カーネル、および DTS (完全な技術セクション、コード、パラメーター、およびソースの注意事項を含む)。'
translation_key: 061-rockchip-flexbus-fspi
slug: 061-rockchip-flexbus-fspi
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- Rockchip
- FLEXBUS
keywords: ArmSoM Rockchip Rockchip-フレックスバス-fspi
excerpt: 'Rockchip FLEXBUS FSPI ガイド: SPI NOR フラッシュ、カーネル、および DTS (完全な技術セクション、コード、パラメーター、およびソースの注意事項を含む)。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip FLEXBUS FSPI ガイド: SPI NOR フラッシュ、カーネル、および DTS

この完全なソースベースの技術記事は、ArmSoM プラットフォームのリファレンスです。ソース範囲: ソースに応じて FLEXBUS をサポートする SoC。ボードのサポートはまだ検証されていません (Linux カーネル 6.1)。使用前に実際のボード、SoC、SDK/BSP ブランチ、ピン、ペリフェラルを確認してください。ボードレベルのハードウェア検証は実行されておらず、すべての ArmSoM ボードでのサポートは暗黙に示されていません。出力と測定値はソースの例であり、ArmSoM のテスト結果ではありません。

中国語は中国の情報源に従います。英語は英語のソースに従います。英語の技術本体をロシア語に完全に翻訳します。コード、コメント、コマンド出力はソース言語を保持します。ソース技術団体には独立した技術図や表は含まれていません。何も発明されていません。

ソースのバージョンはどちらも V1.0.0 です。

**操作上の注意:** 予約メモリ、DMA、ピンの多重化、およびデバイスの書き込みはハードウェアに影響を与えます。読み取り用のコマンドが用意されています。ハードウェア操作は実行されませんでした。回路図、電源、タイミング、実際のデバイスを検証します。 DTS 内の xxx または省略記号はソース プレースホルダーであり、完全に使用可能な構成ではありません。

ソースと修復: [編集メモ](/docs/rockchip-flexbus-fspi/EDITORIAL-NOTES.md)。公式参照: [ArmSoM](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)。

ソース製品バージョン表 (PDF p.2; ソース範囲、ボードレベルの検証ではありません):

| チップセット | カーネルのバージョン |
| --- | --- |
| すべての SOC が FLEXBUS をサポート | 6.1 |

<!-- Source EN PDF p.5, block 0 -->

## 1. . FLEXBUS FSPIモード {#1-flexbus-fspi-mode}

<!-- Source EN PDF p.5, block 1 -->

### 1.1 概要 {#11-overview}

<!-- Source EN PDF p.5, block 2 -->

FLEXBUS FSPI モードとは、FLEXBUS を介して RK FSPI (Flexible Serial Peripheral Interface) をシミュレートすることによる、次のような対応する機能の実装を指します。

<!-- Source EN PDF p.5, block 3 -->

シングルライン出力/クワッドライン入力、Linux MTD クアッド SPI フラッシュ ドライバーの一般的な構成に適合

<!-- Source EN PDF p.5, block 4 -->

主な特徴：

<!-- Source EN PDF p.5, block 5 -->

最大100MHzのクロック周波数

<!-- Source EN PDF p.5, block 6 -->

### 1.2 構成 {#12-configuration}

<!-- Source EN PDF p.5, block 7 -->

#### 1.2.1 カーネル構成 {#121-kernel-configuration}

<!-- Source EN PDF p.5, block 8 -->

FLEXBUS FSPI モードは、標準 SPI フレームワーク ドライバーによって実装され、spi-mem 構造のみを実装し、spi-mem プロトコルをサポートする外部 SPI フラッシュまたはペリフェラルをサポートします。

<!-- Source EN PDF p.5, block 9 -->

```text
CONFIG_SPI=y
CONFIG_SPI_ROCKCHIP_FLEXBUS_FSPI=y
```

<!-- Source EN PDF p.5, block 10 -->

#### 1.2.2 DTS 構成 {#122-dts-configuration}

<!-- Source EN PDF p.5, block 11 -->

外部 SPI Nor フラッシュ サブデバイスを例に挙げます。

<!-- Source EN PDF p.5, block 12 -->

```text
&flexbus {
    rockchip,flexbus0-opmode = <ROCKCHIP_FLEXBUS0_OPMODE_SPI>;
    rockchip,flexbus1-opmode = <ROCKCHIP_FLEXBUS1_OPMODE_NULL>;
    status = "okay";
};
&flexbus_fspi {
    pinctrl-names = "default";
    pinctrl-0 = <&flexbus0m1_pins &flexbus0_clk_pins
                 &flexbus0_d0_pins &flexbus0_d1_pins
                 &flexbus0_d2_pins &flexbus0_d3_pins>;
    status = "okay";
    flash@0 {
        compatible = "jedec,spi-nor";
        reg = <0>;
        spi-max-frequency = <100000000>;
        spi-rx-bus-width = <4>;
        spi-tx-bus-width = <1>;
    };
};
```

<!-- Source EN PDF p.6, block 14 -->

説明:

<!-- Source EN PDF p.6, block 15 -->

mode_bitsはSPI_RX_QUADです:

<!-- Source EN PDF p.6, block 16 -->

spi-rx-bus-width を 4 に設定することをサポートします。

<!-- Source EN PDF p.6, block 17 -->

デフォルト設定は SPI モード 0、MSB モードです。dts の関連パラメータは調整できません。さらなる開発についてはコントローラのマニュアルを参照してください。

<!-- Source EN PDF p.6, block 18 -->

#### 1.2.3 ドライバーファイル {#123-driver-file}

<!-- Source EN PDF p.6, block 19 -->

ドライバー ファイルは drivers/spi/spi-rockchip-flexbus-fspi.c です。

{% endraw %}
