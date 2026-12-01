---
title: 'Rockchip FLEXBUS ADC/DAC ガイド: パラレル コンバータ、DMA、および IIO'
description: 'Rockchip FLEXBUS ADC/DAC ガイド: パラレル コンバータ、DMA、および IIO には、完全な技術セクション、コード、パラメータ、およびソースの注意事項が記載されています。'
translation_key: 060-rockchip-flexbus-adc-dac
slug: 060-rockchip-flexbus-adc-dac
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- Rockchip
- FLEXBUS
keywords: ArmSoM Rockchip Rockchip-フレックスバス-adc-dac
excerpt: 'Rockchip FLEXBUS ADC/DAC ガイド: パラレル コンバータ、DMA、および IIO には、完全な技術セクション、コード、パラメータ、およびソースの注意事項が記載されています。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip FLEXBUS ADC/DAC ガイド: パラレル コンバータ、DMA、および IIO

この完全なソースベースの技術の記事はArmSoMプラットフォームリファレンスです。 ソーススコープ:RK3576、Linuxカーネル6.1。 実際のボード、SoC、SDK/BSPブランチ、ピン、周辺機器を検証して使用する前に確認します。 ボードレベルのハードウェア検証が行われず、すべてのArmSoMボードのサポートは黙っていません。 出力と測定は、ArmSoMテスト結果ではなく、ソース例です。

中国語は中国の情報源に従います。英語は英語のソースに従います。英語の技術本体をロシア語に完全に翻訳します。コード、コメント、コマンド出力はソース言語を保持します。ソース技術団体には独立した技術図や表は含まれていません。何も発明されていません。

ソースのバージョンはどちらも V1.0.0 です。

**操作上の注意:** 予約メモリ、DMA、ピンの多重化、およびデバイスの書き込みはハードウェアに影響を与えます。読み取り用のコマンドが用意されています。ハードウェア操作は実行されませんでした。回路図、電源、タイミング、実際のデバイスを検証します。 DTS 内の xxx または省略記号はソース プレースホルダーであり、完全に使用可能な構成ではありません。

**ソースの問題:** 英語の §2.3.1 では iio:device1 となっていますが、そのコマンドと中国語の説明では iio:device2 が使用されています。どちらのソースでも、§2.3.2 は device0 に変更されますが、次のプロンプトは device2 です。これらの元の値は保持されます。書き込む前に、名前ファイルを使用して DAC を識別します。デバイス番号をむやみにコピーしないでください。

ソースと修復: [編集メモ](/docs/rockchip-flexbus-adc-dac/EDITORIAL-NOTES.md)。公式参照: [ArmSoM](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)。

ソース製品バージョン表 (PDF p.2; ソース範囲、ボードレベルの検証ではありません):

| チップセット | カーネルのバージョン |
| --- | --- |
| RK3576 | 6.1 |

<!-- Source EN PDF p.5, block 0 -->

## 1. . FLEXBUS ADCモード {#1-flexbus-adc-mode}

<!-- Source EN PDF p.5, block 1 -->

### 1.1 概要 {#11-overview}

<!-- Source EN PDF p.5, block 2 -->

FLEXBUS ADC モードは、TI ADS6144 (https://www.ti.com/product/ADS6144) や ADI LTC2207 (https://www.analog.com/en/products/ltc2207.html).) などの高速並列 ADC デバイスとインターフェースする FLEXBUS1 です。SPI や I2C などのインターフェース タイプを持つ ADC デバイスはサポートされていません。

<!-- Source EN PDF p.5, block 3 -->

クロック周波数最大100MHz

<!-- Source EN PDF p.5, block 4 -->

最大16ビットの解像度

<!-- Source EN PDF p.5, block 5 -->

### 1.2 構成 {#12-configuration}

<!-- Source EN PDF p.5, block 6 -->

#### 1.2.1 ハードウェア構成 {#121-hardware-configuration}

<!-- Source EN PDF p.5, block 7 -->

ADC デバイスの LSB は、FLEXBUS1_D0 に接続する必要があります。, などの 10ビット ADC から FLEXBUS1_D[9:0], 16 ビット ADC から FLEXBUS1_D[15:0]

<!-- Source EN PDF p.5, block 8 -->

スレーブモードは、デバイスがFLEXBUS1にCLKを提供し、マスターモードは、FLEXBUS1がデバイスにCLKを提供することを示しています

<!-- Source EN PDF p.5, block 9 -->

#### 1.2.2 カーネル構成 {#122-kernel-configuration}

<!-- Source EN PDF p.5, block 10 -->

FLEXBUS ADC モードは iio/adc フレームワークに依存します。

<!-- Source EN PDF p.5, block 11 -->

`Device Drivers -> Multifunction device drivers -> Rockchip Flexbus`

<!-- Source EN PDF p.5, block 12 -->

`Device Drivers -> Industrial I/O support -> Analog to digital converters -> Rockchip Flexbus ADC opmode driver`

<!-- Source EN PDF p.5, block 13 -->

#### 1.2.3 dtsi 構成 {#123-dtsi-configuration}

<!-- Source EN PDF p.5, block 14 -->

RK3576プラットフォームとRK3576 TEST1ボード、FLEXBUS1 for ADC を例に挙げます。

<!-- Source EN PDF p.5, block 15 -->

rk3576.dtsi:

<!-- Source EN PDF p.5, block 16 -->

```text
flexbus: flexbus@2a2f0000 {
    ......
    flexbus_adc: adc {
        compatible = "rockchip,flexbus-adc";
        #io-channel-cells = <0>;
        rockchip,slave-mode; // Configuring this is the slave mode, not configuring this is the master mode
        rockchip,free-sclk; // Configuring this is clock keeps output, not configuring this is clock follows data
        rockchip,auto-pad; // Default configuration
        rockchip,cpol; // Configuring this is CPOL = 1, not configuring this is 0
        rockchip,cpha; // Configuring this is CPHA = 1, not configuring this is 0
        rockchip,dfs = <16>; // data frames
        status = "disabled";
    };
    flexbus_dac: dac {
        ......
    };
};
```

<!-- Source EN PDF p.6, block 18 -->

ロックチップ、スレーブモード:この設定でスレーブモードは、デバイスは、CLKをFLEXBUS1に提供し、これを設定せずにマスターモードである、FLEXBUS1は、デバイスにCLKを提供します

<!-- Source EN PDF p.6, block 19 -->

rockchip,free-sclk: これを設定すると、クロックは出力を維持します。これを設定しないと、クロックはデータに従います (この設定はマスター モードでのみ有効です)

<!-- Source EN PDF p.6, block 20 -->

Rockchip,cpol、rockchip,cpha: SPI プロトコル定義と同じ、デバイス データシートのタイミング図に従って構成

<!-- Source EN PDF p.6, block 21 -->

Rockchip,dfs: データ フレーム、4、8、16 の構成のみをサポートします。デバイスの解像度が 4、8、または 16 ではない場合は、切り上げる必要があります。たとえば、14 ビット分解能の ADC デバイスを使用する場合、rockchip,dfs を 16 に設定する必要があり、データ受信時にソフトウェア処理を通じて 14 ビット データのみが取得されます。

<!-- Source EN PDF p.6, block 22 -->

arch/arm64/boot/dts/rockchip/rk3576-test1.dtsi:

<!-- Source EN PDF p.6, block 23 -->

```text
&flexbus {
    rockchip,flexbus0-opmode = <ROCKCHIP_FLEXBUS0_OPMODE_xxx>;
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
```

<!-- Source EN PDF p.7, block 24 -->

#### 1.2.4 ドライバーファイル {#124-driver-file}

<!-- Source EN PDF p.7, block 25 -->

ドライバーファイルはdrivers/iio/adc/rockchip-flexbus-adc.cです。

<!-- Source EN PDF p.7, block 26 -->

rockchip_flexbus_adc_read_block()は、ADCデバイスデータを読み込みます。主な操作は次のとおりです。

<!-- Source EN PDF p.7, block 27 -->

(1) `rockchip_flexbus_writel(rkfb, FLEXBUS_RX_NUM, num_of_dfs);`

<!-- Source EN PDF p.7, block 28 -->

dfs の RX の数を設定します (dtsi の Rockchip,dfs)

<!-- Source EN PDF p.7, block 29 -->

(2) `rockchip_flexbus_writel(rkfb, FLEXBUS_DMA_DST_ADDR0, (ulong)dst_phys >> 2);`

<!-- Source EN PDF p.7, block 30 -->

dstバッファの物理アドレスを設定する

<!-- Source EN PDF p.7, block 31 -->

(3) `rockchip_flexbus_writel(rkfb, FLEXBUS_DMA_DST_LEN0, dst_len);`

<!-- Source EN PDF p.7, block 32 -->

dstバッファーの長さを構成する

<!-- Source EN PDF p.7, block 33 -->

(4) `rockchip_flexbus_writel(rkfb, FLEXBUS_ENR, FLEXBUS_RX_ENR);`

<!-- Source EN PDF p.7, block 34 -->

RX転送を有効にする

<!-- Source EN PDF p.7, block 35 -->

(5) `wait_for_completion_timeout(&rkfb_adc->completion, FLEXBUS_ADC_TIMEOUT)`

<!-- Source EN PDF p.7, block 36 -->

RX転送が完了し、中断を生成するのを待ちます(割込みハンドラはrockchip_flexbus_adc_isr())

<!-- Source EN PDF p.7, block 37 -->

(6) `rockchip_flexbus_writel(rkfb, FLEXBUS_ENR, FLEXBUS_RX_DIS);`

<!-- Source EN PDF p.7, block 38 -->

RX転送を無効にする

<!-- Source EN PDF p.7, block 39 -->

### 1.3 共通インターフェース {#13-common-interface}

<!-- Source EN PDF p.7, block 40 -->

#### 1.3.1 FLEXBUS ADC対応デバイスの確認 {#131-check-the-device-corresponding-to-flexbus-adc}

<!-- Source EN PDF p.7, block 41 -->

たとえば:

<!-- Source EN PDF p.7, block 42 -->

```text
root@rk3576-buildroot:/# cat /sys/bus/iio/devices/iio\:device0/name
2a2f0000.flexbus:adc
```

<!-- Source EN PDF p.7, block 43 -->

FLEXBUS ADC は iio:device0 に対応します。

<!-- Source EN PDF p.7, block 44 -->

#### 1.3.2 ADC 値の取得 {#132-get-adc-value}

<!-- Source EN PDF p.7, block 45 -->

```text
root@rk3576-buildroot:/# cd /sys/bus/iio/devices/iio\:device0
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device0# cat in_voltage_raw
33004
```

<!-- Source EN PDF p.8, block 46 -->

#### 1.3.3 クロック周波数の取得と変更 {#133-get-and-change-clock-frequency}

<!-- Source EN PDF p.8, block 47 -->

クロック周波数を取得します。

<!-- Source EN PDF p.8, block 48 -->

```text
root@rk3576-buildroot:/# cd /sys/bus/iio/devices/iio\:device0
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device0# cat in_voltage_sampling_frequency
99000000
```

<!-- Source EN PDF p.8, block 49 -->

現在のクロック周波数は 99MHz です。

<!-- Source EN PDF p.8, block 50 -->

クロック周波数を変更します。

<!-- Source EN PDF p.8, block 51 -->

```text
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device0# echo 25000000 > in_voltage_sampling_frequency
```

<!-- Source EN PDF p.8, block 52 -->

クロック周波数が25MHzに変更されます。

<!-- Source EN PDF p.8, block 53 -->

注:

<!-- Source EN PDF p.8, block 54 -->

マスターモードのみがクロック周波数の取得と変更をサポートしています。 スレーブモードのCLKは、ADCデバイスから来ています

<!-- Source EN PDF p.8, block 55 -->

クロック周波数最大100MHz

<!-- Source EN PDF p.8, block 56 -->

## 2. . FLEXBUS DACモード {#2-flexbus-dac-mode}

<!-- Source EN PDF p.8, block 57 -->

### 2.1 概要 {#21-overview}

<!-- Source EN PDF p.8, block 58 -->

FLEXBUS DACモードは、ADI max5885(https://www.analog.com/en/products/max5885.html)およびADI AD9744(SPIやI2Cなどのインタフェースタイプを備えたhttps://www.analog.com/en/products/ad9744.html). DACデバイスがサポートされていない)などの高速並列DACデバイスを横断するFLEXBUS0です。

<!-- Source EN PDF p.8, block 59 -->

クロック周波数最大100MHz

<!-- Source EN PDF p.8, block 60 -->

最大16ビットの解像度

<!-- Source EN PDF p.8, block 61 -->

### 2.2 構成 {#22-configuration}

<!-- Source EN PDF p.8, block 62 -->

#### 2.2.1 ハードウェア構成 {#221-hardware-configuration}

<!-- Source EN PDF p.8, block 63 -->

DACデバイスのLSBは、FLEXBUS0_D[9:0]、16ビットDACからFLEXBUS0_D[15:0]に10ビットDACのようなFLEXBUS0_D0に接続する必要があります

<!-- Source EN PDF p.9, block 64 -->

#### 2.2.2 カーネル構成 {#222-kernel-configuration}

<!-- Source EN PDF p.9, block 65 -->

FLEXBUS DAC モードは iio/dac フレームワークに依存します。

<!-- Source EN PDF p.9, block 66 -->

`Device Drivers -> Multifunction device drivers -> Rockchip Flexbus`

<!-- Source EN PDF p.9, block 67 -->

`Device Drivers -> Industrial I/O support -> Digital to analog converters -> Rockchip Flexbus DAC opmode driver`

<!-- Source EN PDF p.9, block 68 -->

#### 2.2.3 dtsi 設定 {#223-dtsi-configuration}

<!-- Source EN PDF p.9, block 69 -->

RK3576プラットフォームとRK3576 TEST1ボード、DAC用FLEXBUS0を例に挙げます。

<!-- Source EN PDF p.9, block 70 -->

rk3576.dtsi:

<!-- Source EN PDF p.9, block 71 -->

```text
flexbus: flexbus@2a2f0000 {
    ......
    flexbus_adc: adc {
        ......
    };
    flexbus_dac: dac {
        compatible = "rockchip,flexbus-dac";
        #io-channel-cells = <0>;
        rockchip,free-sclk; // Configuring this is clock keeps output, not configuring this is clock follows data
        rockchip,cpol; // Configuring this is CPOL = 1, not configuring this is 0
        rockchip,cpha; // Configuring this is CPHA = 1, not configuring this is 0
        rockchip,dfs = <16>; // data frames
        status = "disabled";
    };
};
```

<!-- Source EN PDF p.9, block 72 -->

Rockchip,free-sclk: これを設定すると、クロックは出力を維持します。これを設定しないと、クロックはデータに追従します

<!-- Source EN PDF p.9, block 73 -->

Rockchip,cpol、rockchip,cpha: SPI プロトコル定義と同じ、デバイス データシートのタイミング図に従って構成

<!-- Source EN PDF p.9, block 74 -->

Rockchip,dfs: データ フレーム、4、8、16 の構成のみをサポートします。デバイスの解像度が 4、8、または 16 ではない場合は、切り上げる必要があります。たとえば、14 ビット解像度の DAC デバイスを使用する場合、rockchip,dfs を 16 に設定する必要があり、送信データの bit15 と bit14 は 0 に置き換えられます。

<!-- Source EN PDF p.9, block 75 -->

arch/arm64/boot/dts/rockchip/rk3576-test1.dtsi:

<!-- Source EN PDF p.9, block 76 -->

```text
&flexbus {
    rockchip,flexbus0-opmode = <ROCKCHIP_FLEXBUS0_OPMODE_DAC>; // FLEXBUS0 selects DAC mode
    rockchip,flexbus1-opmode = <ROCKCHIP_FLEXBUS1_OPMODE_xxx>;
    status = "okay"; // Enable FLEXBUS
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

<!-- Source EN PDF p.10, block 78 -->

#### 2.2.4 ドライバーファイル {#224-driver-file}

<!-- Source EN PDF p.10, block 79 -->

ドライバーファイルはdrivers/iio/dac/rockchip-flexbus-dac.cです。

<!-- Source EN PDF p.10, block 80 -->

rockchip_flexbus_dac_write_block()はDAC装置にデータを送信する機能です。主な操作は次のとおりです。

<!-- Source EN PDF p.10, block 81 -->

(1) `rockchip_flexbus_writel(rkfb, FLEXBUS_TX_NUM, num_of_dfs);`

<!-- Source EN PDF p.10, block 82 -->

dfs の TX 数を設定します (dtsi の Rockchip,dfs)

<!-- Source EN PDF p.10, block 83 -->

(2) `rockchip_flexbus_writel(rkfb, FLEXBUS_TXWAT_START, val);`

<!-- Source EN PDF p.10, block 84 -->

ウォーターラインの構成

<!-- Source EN PDF p.10, block 85 -->

(3) `rockchip_flexbus_writel(rkfb, FLEXBUS_DMA_SRC_ADDR0, (ulong)src_phys >> 2);`

<!-- Source EN PDF p.10, block 86 -->

srcバッファの物理アドレスを設定する

<!-- Source EN PDF p.10, block 87 -->

(4) `rockchip_flexbus_writel(rkfb, FLEXBUS_DMA_SRC_LEN0, src_len);`

<!-- Source EN PDF p.10, block 88 -->

srcバッファの長さを設定する

<!-- Source EN PDF p.10, block 89 -->

(5) `rockchip_flexbus_writel(rkfb, FLEXBUS_ENR, FLEXBUS_TX_ENR);`

<!-- Source EN PDF p.10, block 90 -->

TX転送を有効にする

<!-- Source EN PDF p.10, block 91 -->

(6) `wait_for_completion_timeout(&rkfb_dac->completion, FLEXBUS_DAC_TIMEOUT)`

<!-- Source EN PDF p.10, block 92 -->

TX転送が完了し、中断を生成するのを待ちます(割込みハンドラはrockchip_flexbus_dac_isr())

<!-- Source EN PDF p.10, block 93 -->

(7) `rockchip_flexbus_writel(rkfb, FLEXBUS_ENR, FLEXBUS_TX_DIS);`

<!-- Source EN PDF p.10, block 94 -->

TX転送を無効にする

<!-- Source EN PDF p.10, block 95 -->

### 2.3 共通インターフェース {#23-common-interface}

<!-- Source EN PDF p.10, block 96 -->

#### 2.3.1 FLEXBUS DAC対応デバイスを確認する {#231-check-the-device-corresponding-to-flexbus-dac}

<!-- Source EN PDF p.10, block 97 -->

たとえば:

<!-- Source EN PDF p.10, block 98 -->

```text
root@rk3576-buildroot:/# cat /sys/bus/iio/devices/iio\:device2/name
2a2f0000.flexbus:dac
```

<!-- Source EN PDF p.11, block 99 -->

FLEXBUS DAC は iio:device1 に対応します。

<!-- Source EN PDF p.11, block 100 -->

#### 2.3.2 DAC へのデータの送信 {#232-send-data-to-dac}

<!-- Source EN PDF p.11, block 101 -->

```text
root@rk3576-buildroot:/# cd /sys/bus/iio/devices/iio\:device0
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device2# echo 16383 > out_voltage_raw
```

<!-- Source EN PDF p.11, block 102 -->

#### 2.3.3 クロック周波数の取得と変更 {#233-get-and-change-clock-frequency}

<!-- Source EN PDF p.11, block 103 -->

クロック周波数を取得します。

<!-- Source EN PDF p.11, block 104 -->

```text
root@rk3576-buildroot:/# cd /sys/bus/iio/devices/iio\:device2
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device2# cat out_voltage_sampling_frequency
99000000
```

<!-- Source EN PDF p.11, block 105 -->

現在のクロック周波数は 99MHz です。

<!-- Source EN PDF p.11, block 106 -->

クロック周波数を変更します。

<!-- Source EN PDF p.11, block 107 -->

```text
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device2# echo 25000000 > out_voltage_sampling_frequency
```

<!-- Source EN PDF p.11, block 108 -->

クロック周波数が25MHzに変更されます。

<!-- Source EN PDF p.11, block 109 -->

注:

<!-- Source EN PDF p.11, block 110 -->

クロック周波数最大100MHz

{% endraw %}
