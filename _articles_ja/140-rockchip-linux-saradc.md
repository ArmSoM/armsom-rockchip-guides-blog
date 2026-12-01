---
title: RockchipLinux SARADC:V1/V2/V3のドライバー、DMAおよびテスト
description: RockchipLinux SARADC:V1/V2/V3ドライバ、DMAおよびテスト — V1.1.0 / V1.0.0
excerpt: RockchipLinux SARADC:V1/V2/V3のドライバー、DMAおよびテスト
translation_key: 140-rockchip-linux-saradc
slug: 140-rockchip-linux-saradc
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- SARADC
- DMA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux SARADC:V1/V2/V3のドライバー、DMAおよびテスト

中国語 RK-KF-YF-079 V1.1.0 (8ページ) は一般的な4言語ベースラインです。ユニークな英語 V1.0.0 (7ページ) 詳細は別々に追加されます。 中国スコープ: Rockchip/Linux 4.4、 4.19、 5.10、6.1。 このプラットフォームリファレンスは、ArmSoMボードのSARADC生成、ピン、参照電圧またはテストインターフェイスを確認していません。 SoC TRM、BSP、DTS をチェックしてください。例えば、IRQ/チャンネル番号はそのままコピーしないでください。どちらのソースもスタンドアローン技術的な図を持っています。ハードウェアのサンプリングテストは行われていません。

> ソース概要: 6 チャンネル、10 ビット、13MHz で 1MSPS; 中国ワーディングはデジタル・ツー・アナログ・コンバーターを呼び出す。 このワーディングと、実際のチップと 0–7 のテスト・チャネルを一致させ、サイレントなソース・値を変更しない。 DTS の例では、 io-channel-cells を使用し、 1.8V を 1024 に関連付ける。 実際のバインディング/解像度を確認します。 セクション6ログには、元の説明は537と538の両方が含まれていますが、両方とも保持されます。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . SARADC ドライバー {#1-saradc-driver}

### 1.1 ドライバーファイル {#11-driver-file}

ドライバーの道: `drivers/iio/adc/rockchip_saradc.c`

### 1.2 DTS ノードの構成 {#12-dts-node-configuration}

`Documentation/devicetree/bindings/iio/adc/rockchip-saradc.txt` を参照して下さい。 主変数:

- `interrupts = <GIC_SPI 62 IRQ_TYPE_LEVEL_HIGH 0>;`:変換完了を中断します。
- `io-channel-cells = <1>;`: 1 でなければなりません。 iio-bindings.txt を参照してください。
- `vref-supply = <&vccadc_ref>;`:ハードウェアの参照電圧を設定します。 ソースは、線形電圧/ADCの関係とSARADC値1024に対応する1.8Vの最大を提供します。

## 2. . SARADC の使用 {#2-using-saradc}

### 2.1 概要 {#21-overview}

IIOインスタンスとして、SARADC は `struct iio_dev` を初期化し、`iio_device_register(indio_dev)` 年までに登録する必要があります。`rockchip_saradc_probe` を参照してください。

主要な使用はアドックキーです。その主ドライバーは入力フレームワークに依存します:`struct input_polled_dev`を初期化し、`input_register_polled_device(poll_dev);`を使用して登録します。`drivers/input/keyboard/adc-keys.c`の`adc_keys_probe`を参照してください。

getevent を使用してキーをテストします。adc-key が event0 であると仮定すると、`getevent -s /dev/input/event0` はこの呼び出しチェーンに従います。

```text
adc_keys_poll -> iio_read_channel_processed -> iio_channel_read -> chan->indio_dev
->info->read_raw(rockchip_saradc_read_raw) -> iio_convert_raw_to_processed_unlocked
```

これは、完全なアドクキーサンプリングパスであり、SARADCの動作を追跡するために使用することができます。

### 2.2 ワークフロー {#22-workflow}

#### 2.2.1 サンプリング設定 {#221-sampling-configuration}

`rockchip_saradc_read_raw` はサンプリングを設定します。ドライバーでは、主に`start`コールバック`struct rockchip_saradc_data` で実装されています。したがって、3つのバージョン間の構成の違いは、このコールバックに主に依存しています。

##### 2.2.1.1 rockchip_saradc_start_v1 {#2211-rockchip_saradc_start_v1}

```text
writel_relaxed(8, info->regs + SARADC_DLY_PU_SOC);
```

パワーアップとサンプリング開始の遅延を設定します。

```text
writel(SARADC_CTRL_POWER_CTRL | (chan->channel & SARADC_CTRL_CHN_MASK) |
SARADC_CTRL_IRQ_ENABLE,info->regs + SARADC_CTRL);
```

サンプリングチャンネルを設定し、中断を有効にしてサンプリングを開始します。これらは、メインV1設定手順です。

##### 2.2.1.2 rockchip_saradc_start_v2 {#2212-rockchip_saradc_start_v2}

```text
writel_relaxed(0xc, info->regs + SARADC_T_DAS_SOC);
writel_relaxed(0x20, info->regs + SARADC_T_PD_SOC);
```

PHY の互換性の設定。

```text
val = FIELD_PREP(SARADC2_EN_END_INT, 1);
val |= SARADC2_EN_END_INT << 16;
writel_relaxed(val, info->regs + SARADC2_END_INT_EN);
```

END_INT割込みを有効にします。

```text
val = FIELD_PREP(SARADC2_START, 1) |
    FIELD_PREP(SARADC2_SINGLE_MODE, 1) |
    FIELD_PREP(SARADC2_CONV_CHANNELS, chn);
val |= (SARADC2_START | SARADC2_SINGLE_MODE | SARADC2_CONV_CHANNELS) << 16;
writel(val, info->regs + SARADC2_CONV_CON);
```

サンプリングモードとチャンネルを設定し、サンプリングを開始します。

##### 2.2.1.3 rockchip_saradc_start_v3 {#2213-rockchip_saradc_start_v3}

V3非DMA構成はV2と同じです。 V3 DMAモードはrockchip_saradc_start_v3_dmaを呼び出します。

###### 2.2.1.3.1 rockchip_saradc_start_v3_dma {#22131-rockchip_saradc_start_v3_dma}

```text
writel_relaxed(0x11, info->regs + SARADC_T_DAS_SOC);
writel_relaxed(0x20, info->regs + SARADC_T_PD_SOC);
writel_relaxed(0x0, info->regs + SARADC_T_SEL_SOC);
```

PHY の互換性の設定。

```text
val = FIELD_PREP(SARADC3_PMASTER_EN, 1);
val |= SARADC3_PMASTER_EN << 16;
writel_relaxed(val, info->regs + SARADC3_FIFO_CON);
```

FIFO の機能を有効にします。

```text
writel_relaxed((u64)info->dma_phys >> 32, info->regs + SARADC3_PADDR_BASE_H);
writel_relaxed(((u32)info->dma_phys) >> 2, info->regs + SARADC3_PADDR_BASE_L);
```

DMA 宛先バッファアドレスの設定

```text
writel_relaxed((SARADC3_DMA_SIZE >> 2) - 1, info->regs + SARADC3_PADDR_OFF_MAX);
```

DMA の書き込みバッファサイズを設定します。

```text
val = FIELD_PREP(SARADC3_EN_END_MAX_INT, 1);
val |= SARADC3_EN_END_MAX_INT << 16;
writel_relaxed(val, info->regs + SARADC2_END_INT_EN);
```

MAX_INT割込みの設定

```text
val = BIT(chn) << 16 | BIT(chn);
writel_relaxed(val, info->regs + SARADC3_AUTO_CH_EN);
```

選択したチャンネルを自動モードに設定します。

```text
val = FIELD_PREP(SARADC2_START, 1) |
    FIELD_PREP(SARADC3_AUTO_MODE, 1) |
    FIELD_PREP(SARADC2_CONV_CHANNELS, chn);
val |= (SARADC2_START | SARADC3_AUTO_MODE | SARADC2_CONV_CHANNELS) << 16;
writel(val, info->regs + SARADC2_CONV_CON);
```

連続サンプリングモードを設定し、サンプリングを開始します。

#### 2.2.2 サンプリング完了待ち {#222-wait-for-sampling-completion}

```text
wait_for_completion_timeout(&info->completion, SARADC_TIMEOUT)
```

#### 2.2.3 データの読み込み {#223-read-data}

完了すると、中断が発生します。 `rockchip_saradc_isr` は `info->last_val` のサンプルを貯え、`rockchip_saradc_read_raw` を目覚めさせ、 `*val = info->last_val` を通してそれを返すために `rockchip_saradc_read` を呼び出します。 バージョンの読み込み実装は次のとおりです。

```text
rockchip_saradc_read_v1
rockchip_saradc_read_v2
rockchip_saradc_read_v3
```

読み込み機能はシンプルで、ソースの解析は行いません。

#### 2.2.4 は SARADC を断ち切って下さい {#224-turn-saradc-off}

SARADC をオフにするには、次の関数を呼び出します。V1 のみ手動シャットダウンが必要です。サンプリング後に自動的に V2/V3 がシャットダウンします。

```text
rockchip_saradc_power_down
```

#### 2.2.5 まとめ {#225-summary}

サイクルをフルに構成し、`rockchip_saradc_read_raw`を介してSARADCを有効にします。, スタンピングを開始し、中断を待ちます. ハンドラは、割込みをクリア, サンプルを読みます, `rockchip_saradc_read_raw`を目覚め, サンプルを返し、SARADCをシャットダウン.

## 3. . カーネルの設定 {#3-kernel-configuration}

```text
Symbol: ROCKCHIP_SARADC [=y]
Type  : tristate
Prompt: Rockchip SARADC driver
    Location:
        -> Device Drivers
            -> Industrial I/O support (IIO [=y])
(1)             -> Analog to digital converters
    Defined at drivers/iio/adc/Kconfig:319
    Depends on: IIO [=y] && (ARCH_ROCKCHIP [=y] || ARM && COMPILE_TEST [=n]) &&
    RESET_CONTROLLER [=y]
```

## 4. . 一般的なSARADCインターフェイス {#4-common-saradc-interfaces}

1. ユーザスペースから ADC 値を取得する。 * はチャンネル番号です。

```sh
cat /sys/bus/iio/devices/iio\:device0/in_voltage*_raw
```

例えば、 channel0:

```sh
cat /sys/bus/iio/devices/iio\:device0/in_voltage0_raw
```

2. カーネルインタフェース: `iio_read_channel_raw()` は ADC 値を取得; `iio_read_channel_processed()` は電圧を取得します。

## 5. .. V2/V3 改善 {#5-v2v3-improvements}

V2はV1と互換性がなく、しきい値の割り込みや自動サンプリングモードを追加します。

V2 と互換性があり、外部メモリに DMA 書き込みを追加します。

## 6. .. テストインターフェイス {#6-test-interface}

有効:

```text
CONFIG_ROCKCHIP_SARADC_TEST_CHN
```

これは、sys の下の saradc_test_chn ノードを作成します。そのフルパスを割り当てます。

```text
echo chn > /sys/full_path_of_saradc_test_chn/saradc_test_chn
```

chn値 0–7 の場合、対応するチャンネルは継続的にサンプルされ、シリアルポート出力されます。

```text
chn[0] val = 537
chn[0] val = 537
chn[0] val = 538
```

ソースは、このログをチャンネル 0 として記述します。 サンプル値 537.

```text
echo 8 > /sys/full_path_of_saradc_test_chn/saradc_test_chn
```

有効なチャンネル数が最大8つ以上、サンプリングを停止する値を書きます。

## 英語 V1.0.0 補足: 古い V1 実装 {#english-v100-supplement-older-v1-implementation}

英語ページ5-6は8つのスクラムサイクルの遅延と明示的にリストパワーアップ、チャンネル選択、中断機能、サンプリング開始を指定します。完了後、中断後、サンプルはvalに割り当てられます。 `iio_convert_raw_to_processed_unlocked`は、それを電圧に変換します。 古いISRは、SARADC_DATAを直接読み、0を割込みをクリアし、SARADCをオフにする:

```c
*val = info->last_val;
info->last_val = readl_relaxed(info->regs + SARADC_DATA);
writel_relaxed(0, info->regs + SARADC_CTRL);
```

{% endraw %}
