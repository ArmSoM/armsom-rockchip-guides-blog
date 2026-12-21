---
title: 'Rockchip I2C: コントローラーのフロー、タイミング、DTS および NACK/タイムアウトのデバッグ'
description: 完全な i2c-rk3x/i2c-rockchip 構成、I2C ツール、GPIO シミュレーション、および詳細なバス障害分析。
translation_key: 071-rockchip-i2c
slug: 071-rockchip-i2c
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- I2C
keywords: ArmSoM Rockchip Rockchip i2c
excerpt: 完全な i2c-rk3x/i2c-rockchip 構成、I2C ツール、GPIO シミュレーション、および詳細なバス障害分析。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip I2C: コントローラーのフロー、タイミング、DTS および NACK/タイムアウトのデバッグ

## ArmSoM の適用性とソース範囲 {#armsom-applicability-and-source-scope}

CN/EN V2.2.0 に基づいた、ArmSoM システムを適応させるためのプラットフォーム リファレンス。ここでは、ボード、SDK/BSP、カーネル、または配線の組み合わせはハードウェア検証されていません。以下のソース範囲は、すべての ArmSoM ボードまたはカーネルがこれらの機能をサポートすると主張するものではありません。正確な SoC、ボード回路図、SDK/BSP、カーネル ドライバー、pinmux を確認してください。コマンド、パッチ、ログ、測定値はソース例であり、ArmSoM テスト結果ではありません。

中国の数字は中国語の PDF からのものです。英語/ロシア語の図は英語の PDF からのものです。

| ソースSoC | ソースカーネルスコープ |
| --- | --- |
| すべてのチップ | すべてのバージョン |

Rockchip I2C は、SDA と SCL を使用して外部デバイス間でデータを転送します。各デバイスは固有のアドレスを持ち、MCU、LCD、メモリ、キーボード インターフェイスなどの機能に応じて送信または受信できます。コントローラは、I2C/SMBus、マスター モードのみ、最大 400kbps (一部のチップは 1000kbps) までのプログラム可能なレート、7 ビット/10 ビットのアドレッシング、および割り込みまたはポーリング操作ごとに最大 32 バイトをサポートします。バスにはプルアップ抵抗が必要です。それらの値はプルアップの強さを決定します。さまざまな SoC とカーネルは i2c-rk3x.c または i2c-rockchip.c を使用します。カーネル 3.10 では後者です。このソースの典型的な最大周波数は 1000K です。実際の SoC と電気的タイミングを検証します。

[編集メモ](/docs/rockchip-i2c/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

![I2C SDA/SCL のプルアップ配線 — ソース EN PDF p.2](/docs/rockchip-i2c/assets/en-p02-bus.webp)

*I2C SDA/SCL プルアップ配線 — ソース EN PDF p.2.*

<!-- Source EN PDF p.5, unit 0 -->

## 1. . I2Cの流れ {#1-i2c-flow}

<!-- Source EN PDF p.5, unit 1 -->

I2Cのフローは、カーネル4.4とカーネル3.10に関する両方のドライバで大まかなっています。 書き込みは、単純なTXモード(I2C_CON[1:0] = 2'b00)であり、読み物は一般的にTRXモード(I2C_CON[1:0] = 2'b01)を使用します。 次のI2Cコントローラの操作フロー図は、ソフトウェアが設定し、このI2Cコントローラのタスクを制御する手順を記述します。 説明モードと、およびモードは、モードを転送します。

<!-- Source EN PDF p.6, unit 2 -->

### 1.1 モードだけを分路して下さい(I2C_CON[1:0]=2'b00) {#11-trasmint-only-modei2c_con102b00}

<!-- Source EN PDF p.6, unit 3 -->

![I2C 送信専用コントローラフロー — ソース EN PDF p.6](/docs/rockchip-i2c/assets/en-p06-figure1.webp)

*I2C 送信専用コントローラーのフロー — ソース EN PDF p.6.*

<!-- Source EN PDF p.7, unit 4 -->

### 1.2 ミックスモード(I2C_CON[1:0]=2'b01またはI2C_CON[1:0]=2'b11) {#12-mix-mode-i2c_con102b01-or-i2c_con102b11}

<!-- Source EN PDF p.7, unit 5 -->

![I2C 混合モード コントローラーの流れ — ソース EN PDF p.7](/docs/rockchip-i2c/assets/en-p07-figure1.webp)

*I2C 混合モード コントローラーのフロー — ソース EN PDF p.7.*

<!-- Source EN PDF p.8, unit 6 -->

### 1.3 モードのみ受信 (I2C_CON[1:0]=2'b10) {#13-receive-only-mode-i2c_con102b10}

<!-- Source EN PDF p.8, unit 7 -->

![I2C 受信専用コントローラフロー — ソース EN PDF p.8](/docs/rockchip-i2c/assets/en-p08-figure1.webp)

*I2C 受信専用コントローラーのフロー — ソース EN PDF p.8.*

<!-- Source EN PDF p.8, unit 8 -->

上記は I2C の主なフローです。さらに実装するにはドライバー コードを参照してください。

<!-- Source EN PDF p.9, unit 9 -->

## 2. . I2C のドライバー変数構成 {#2-i2c-driver-parameter-configuration}

<!-- Source EN PDF p.9, unit 10 -->

I2C パラメータ設定の主な部分は、I2C 周波数の設定です。 I2C 標準プロトコルには立ち上がりエッジ時間と立ち下がりエッジ時間、特に立ち上がり時間に関する要件があるため、I2C 周波数はチップだけでなく、I2C SCL および SDA 立ち上がり時間にも関連して一致させることができます。プロトコルで指定された最大値を超えると、I2C 通信が失敗する可能性があります。プロトコルで指定されている最大値と最小値は次のとおりであり、それらの関係を図に示します。

<!-- Source EN PDF p.9, unit 11 -->

![I2C 周波数と上昇/降下限 — ソース EN PDF p.9](/docs/rockchip-i2c/assets/en-p09-figure1.webp)

*I2C 周波数と上昇/下降制限 — 出典 EN PDF p.9.*

| シンボル | パラメータ | 標準最小値 | 標準最大値 | 高速分 | ファストマックス | ファストプラス分 | ファストプラスマックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| fSCL | SCLクロック周波数 |  | 100 |  | 400 |  | 1000 | KHZ |
| トル | SDA/SCL立ち上がり時間 |  | 1000 | 20 | 300 |  | 120 | ns |
| TF | SDA/SCL 立ち下がり時間 |  | 300 | 20×(VDD/5.5V) | 300 | 20×(VDD/5.5V) | 300 | ns |

この図では、Tf 最小式の閉じ括弧が省略されています。リテラルのソーステキストは保持されます。ソース内の空白セルはゼロではなく空白です。

<!-- Source EN PDF p.9, unit 12 -->

立ち上がりエッジ Tr と立ち下がりエッジ Tf はオシロスコープで測定する必要があります。次の図を参照してください。

<!-- Source EN PDF p.9, unit 13 -->

![I2C 上昇/降下視鏡測定 — ソース EN PDF p.9](/docs/rockchip-i2c/assets/en-p09-figure2.webp)

*I2C 立ち上がり/立ち下がりオシロスコープ測定 — ソース EN PDF p.9.*

<!-- Source EN PDF p.9, unit 14 -->

I2C ドライバー i2c-rk3x.c と i2c-rockchip.c は同じではありません。違いは次のとおりです。

<!-- Source EN PDF p.9, unit 15 -->

### 2.1 ドライブi2c-rk3x.cの構成 {#21-configuration-for-drive-i2c-rk3xc}

<!-- Source EN PDF p.9, unit 16 -->

i2c-rk3x.cドライバの構成はDTSにあり、参照ファイルはDocumentation/devicetree/bindings/i2c/i2c-rk3x.txtです。 設定項目、i2c-scl-rising-time-ns、i2c-scl-falling-time-ns をハイライトします。

<!-- Source EN PDF p.9, unit 17 -->

クロック周波数: デフォルトの周波数は 100k です。デフォルトの周波数をそのまま使用できます。他の I2C 周波数は設定する必要があります。設定可能な最大周波数は、i2c-scl-rising-time-ns によって決まります。たとえば、400k を設定するには、クロック周波数= `<400000>`; と設定します。 dtsで。

<!-- Source EN PDF p.9, unit 18 -->

i2c-scl-rising-time-ns: SCL の立ち上がり時間はハードウェアによって決定され、プルアップ抵抗を変更することで時間を調整できます。オシロスコープで測定する必要があります。上の図を参照してください。たとえば、SCL の立ち上がりエッジが 265ns であることを測定し、i2c-scl-rising-time-ns= `<265>` を設定します。 dtsで。 (デフォルトの立ち上がり時間をそのままにすることもできますが、現在の立ち上がりエッジ時間が、設定された周波数の I2C 規格で定義されている最大立ち上がりエッジ時間を下回っていることを確認する必要があります)。

<!-- Source EN PDF p.9, unit 19 -->

i2c-scl-falling-time-ns: SCL の立ち下がりエッジ時間は、通常は変化せず、i2c-sda-falling-time-ns と同等です。 (デフォルトでも設定する必要はありません)。

<!-- Source EN PDF p.10, unit 20 -->

```text
&i2c1 {
    status = "okay";
    i2c-scl-rising-time-ns = <265>;
    i2c-scl-falling-time-ns = <11>;
    clock-frequency = <400000>;
    es8316: es8316@10 {
        #sound-dai-cells = <0>;
        compatible = "everest,es8316";
        reg = <0x10>;
        clocks = <&cru SCLK_I2S_8CH_OUT>;
        clock-names = "mclk";
        spk-con-gpio = <&gpio0 11 GPIO_ACTIVE_HIGH>;
        hp-det-gpio = <&gpio4 28 GPIO_ACTIVE_LOW>;
    };
};
```

<!-- Source EN PDF p.10, unit 21 -->

### 2.2 ドライバi2c-rockchip.cの設定 {#22-configuration-for-driver-i2c-rockchipc}

<!-- Source EN PDF p.10, unit 22 -->

i2c-rockchip.c ドライバーは、I2C 周波数と SCL の上昇端間の制約関係を引き続き守ります。より高い周波数が使用できるかどうかは、i2c-scl-rising-time-ns に依存します。I2C 周波数は、i2c_msg 構造でコード scl_rate メンバーで構成されています。デフォルトの頻度は、次の 200K 構成など、100k です。

<!-- Source EN PDF p.10, unit 23 -->

```text
struct i2c_msg xfer_msg;
xfer_msg[0].addr = client->addr;
xfer_msg[0].len = num;
xfer_msg[0].flags = client->flags;
xfer_msg[0].buf = buf;
xfer_msg[0].scl_rate = 200 * 1000; /* 200K i2c clock frequency */
```

<!-- Source EN PDF p.10, unit 24 -->

## 3. . I2C利用 {#3-i2c-usage}

<!-- Source EN PDF p.10, unit 25 -->

I2C を使用するための詳細な手順については、 Documentation/i2c/\* を参照してください。次のセクションでは、読み取りセクションと書き込みセクションに焦点を当てます。

<!-- Source EN PDF p.10, unit 26 -->

### 3.1 カーネル空間 {#31-kernel-space}

<!-- Source EN PDF p.10, unit 27 -->

Rockchip I2C 送受信通信は、Linux の標準インターフェイスを使用します。送信および受信セクションの説明については、カーネルの Documentation/i2c/writing-clients を参照してください。

<!-- Source EN PDF p.11, unit 28 -->

### 3.2 ユーザー空間 {#32-user-space}

<!-- Source EN PDF p.11, unit 29 -->

通常、I2C デバイスはカーネル ドライバーによって制御されます。ただし、バス上のすべてのデバイスには、/dev/i2c-%d インターフェイスを介してユーザー モードからアクセスすることもできます。カーネルの下の Documentation/i2c/dev-interface に詳しい説明と例があります。

<!-- Source EN PDF p.11, unit 30 -->

## 4. . I2C ツール {#4-i2c-tools}

<!-- Source EN PDF p.11, unit 31 -->

I2Cツールはオープンソースツールで、ダウンロードしてクロスコンパイルすることができます。コードのダウンロードアドレスは次のとおりです。 https://www.kernel.org/pub/software/utils/i2c-tools/ OR `<git clone git://git.kernel.org/pub/scm/utils/i2c-tools/i2c-tools.git>`

<!-- Source EN PDF p.11, unit 32 -->

コンパイル後、i2cdetect、i2cdump、i2cset、i2cget、i2ctransfer などのツールが生成され、コマンド ラインで直接使用できます。 I2C ツールはすべてオープンソースです。コンパイルと使用については、README とヘルプの手順を参照してください。

中国語 PDF p.11 からの補足: `i2cdetect` は I2C バスをリストし、そのデバイスをスキャンします。 `i2cdump` は I2C デバイスのすべてのレジスタ値を読み取ります。 `i2cget` は 1 つのレジスタを読み取ります。 `i2cset` はレジスタに書き込みます。

<!-- Source EN PDF p.11, unit 33 -->

## 5. .. I2C としての GPIO シミュレーション {#5-gpio-simulation-as-i2c}

<!-- Source EN PDF p.11, unit 34 -->

カーネルはGPIOとカーネルが実装されているとシミュレーションしています。 ドキュメントを参照してください。 Documentation/devicetree/bindings/i2c/i2c-gpio.txt

<!-- Source EN PDF p.11, unit 35 -->

以下は、dts での I2C ノードの使用例です。

<!-- Source EN PDF p.11, unit 36 -->

```text
i2c@4 {
        compatible = "i2c-gpio";
        gpios = <&gpio5 9 GPIO_ACTIVE_HIGH>, /* sda */
                <&gpio5 8 GPIO_ACTIVE_HIGH>; /* scl */
        i2c-gpio,delay-us = <2>; /* ~100 kHz */
        #address-cells = <1>;
        #size-cells = <0>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2c4_gpio>;
        status = "okay";
        gt9xx: gt9xx@14 {
                compatible = "goodix,gt9xx";
                reg = <0x14>;
                touch-gpio = <&gpio5 11 IRQ_TYPE_LEVEL_LOW>;
                reset-gpio = <&gpio5 10 GPIO_ACTIVE_HIGH>;
                max-x = <1200>;
                max-y = <1900>;
                tp-size = <911>;
                tp-supply = <&vcc_tp>;
                status = "okay";
        };
};
```

<!-- Source EN PDF p.12, unit 38 -->

GPIO 方式は効率が低いため、一般的に推奨されません。

<!-- Source EN PDF p.12, unit 39 -->

## 6. .. I2C よくある質問 {#6-i2c-faq}

<!-- Source EN PDF p.12, unit 40 -->

i2c ドライバーが 2 つあるため、この章はまだ 2 つの部分で構成されています。

<!-- Source EN PDF p.12, unit 41 -->

### 6.1 i2c-rk3x.c ドライバー {#61-i2c-rk3xc-driver}

<!-- Source EN PDF p.12, unit 42 -->

#### 6.1.1 NACK エラー {#611-nack-error}

<!-- Source EN PDF p.12, unit 43 -->

I2C トランスポート インターフェイスの戻り値が -6 (-ENXIO) の場合、NACK エラーとして示されます。つまり、スレーブ デバイスが応答しません。この問題は通常、ペリフェラルにあります。一般的なケースは次のとおりです。

<!-- Source EN PDF p.12, unit 44 -->

I2C アドレスが正しくありません。

<!-- Source EN PDF p.12, unit 45 -->

I2C スレーブ デバイスは、電源が入っていない、間違った電源投入シーケンス、デバイス エラーなどのエラー動作状態にあります。

<!-- Source EN PDF p.12, unit 46 -->

I2C タイミングはスレーブ デバイスの要件を満たしておらず、スレーブ デバイスも NACK 信号を生成します。たとえば、スレーブデバイスがリピートスタート信号を受信して​​いる間にストップ信号が必要な場合、NACK信号が発生します。

<!-- Source EN PDF p.12, unit 47 -->

外部信号によって引き起こされる I2C バスのバグは、オシロスコープで測定すると確認できます。

<!-- Source EN PDF p.12, unit 48 -->

#### 6.1.2 タイムアウトエラー {#612-timeout-error}

<!-- Source EN PDF p.12, unit 49 -->

##### 6.1.2.1 ケース 1 {#6121-case-1}

<!-- Source EN PDF p.12, unit 50 -->

I2Cログがタイムアウトされると、ipd: 0x00、state: 1 が発生し、I2C コントローラーは不規則に動作し、割込み状況を生成できず、開始タイミングは送信できません。 いくつかの可能性があります。

<!-- Source EN PDF p.12, unit 51 -->

I2C SCL または SDA ピン IO-MUX エラー。

<!-- Source EN PDF p.12, unit 52 -->

I2C のプルアップ電圧が正しくありません (電圧が不足している、またはプルアップ電源が供給されていないなど)。

<!-- Source EN PDF p.12, unit 53 -->

I2C ピンは周辺ハードウェアによって保持されており、電圧が正しくありません。

<!-- Source EN PDF p.12, unit 54 -->

I2C クロックが有効になっていない、またはクロック ソースが小さすぎます。

<!-- Source EN PDF p.12, unit 55 -->

I2CはCON_STARTとCON_STOPビットの両方で構成されます。

<!-- Source EN PDF p.13, unit 56 -->

##### 6.1.2.2 ケース 2 {#6122-case-2}

<!-- Source EN PDF p.13, unit 57 -->

I2C ログがタイムアウトし、ipd: 0x10、state: 1 が発生した場合、I2C コントローラーは正常に動作していますが、CPU は I2C 割り込みに応答できません。この時点で、cpu0 がブロックされている可能性があります (通常、I2C 割り込みは cpu0 上にあり、コマンド cat /proc/interrups で確認できます)。または、I2C 割り込みソースがオフになっていて、irq が CPU をトリガーして処理できない可能性があります。

<!-- Source EN PDF p.13, unit 58 -->

##### 6.1.2.3 ケース 3 {#6123-case-3}

<!-- Source EN PDF p.13, unit 59 -->

I2C ログがタイムアウトすると、ipd: 0x80、state: 1 が発生します。ipd は 0x80 です。これは、現在の SCL がスレーブによって保持されていることを意味します。さらにスレーブの場合は、どのスレーブによって保持されているかを確認する必要があります。

<!-- Source EN PDF p.13, unit 60 -->

1つ目は除外法で、末梢血管が少なく再発の可能性が高い場合に適用されます。

<!-- Source EN PDF p.13, unit 61 -->

2 番目の方法は、ハードウェアを変更する必要があります。抵抗は SCL バスに直列に接続されています。抵抗の両端に生成される電圧差は、下位側のペリフェラルが Low にプルされるスレーブであるかどうかを判断するために使用されます。抵抗の選択は I2C 送信に影響を与えることはなく、電圧差も発生するはずです。一般に、プルアップ抵抗の 1/20 以上にすることができます。また、ホストが電圧を引き下げた場合にも、電圧の差が確認できます。さらに、これに基づいて、オシロスコープで波形をキャプチャする方がより直感的です。さまざまなスレーブとホストの低レベル電圧を比較し、問題が発生しているときの値と一致する低レベル電圧を見つけます。対応するスレーブ デバイスまたはホストが低レベル電圧値に等しいため、バスの電圧がプルダウンされます。

<!-- Source EN PDF p.13, unit 62 -->

一般的な状況は、SDA がプルダウンされることです。誰がプルダウンしているかを証明するには、上記の「SCL がプルダウンされている」の方法も参照してください。

<!-- Source EN PDF p.13, unit 63 -->

### 6.2 i2c-rockchip.c ドライバー {#62-i2c-rockchipc-driver}

<!-- Source EN PDF p.13, unit 64 -->

#### 6.2.1 NACK エラー {#621-nack-error}

<!-- Source EN PDF p.13, unit 65 -->

I2C トランスポート インターフェイスの戻り値が -11(-EAGAIN) の場合、NACK エラーとして示されます。つまり、他のデバイスが応答しません。この問題は通常、スレーブ デバイスにあります。一般的なケースは次のとおりです。

<!-- Source EN PDF p.13, unit 66 -->

I2C アドレスが正しくありません。

<!-- Source EN PDF p.13, unit 67 -->

I2C スレーブ デバイスは、電源が入っていない、間違った電源投入シーケンス、デバイス エラーなどのエラー動作状態にあります。

<!-- Source EN PDF p.13, unit 68 -->

I2C タイミングはスレーブ デバイスの要件を満たしておらず、スレーブ デバイスも NACK 信号を生成します。たとえば、スレーブデバイスがリピートスタート信号を受信して​​いる間にストップ信号が必要な場合、NACK信号が発生します。

<!-- Source EN PDF p.13, unit 69 -->

外部信号によって引き起こされる I2C バスのバグは、オシロスコープで測定すると確認できます。

<!-- Source EN PDF p.14, unit 70 -->

#### 6.2.2 タイムアウトエラー {#622-timeout-error}

<!-- Source EN PDF p.14, unit 71 -->

##### 6.2.2.1 ケース 1 {#6221-case-1}

<!-- Source EN PDF p.14, unit 72 -->

I2Cログがタイムアウトされると、ipd: 0x00、state: 1 が発生し、I2C コントローラーは不規則に動作し、割込み状況を生成できず、開始タイミングは送信できません。 いくつかの可能性があります。

<!-- Source EN PDF p.14, unit 73 -->

I2C SCL または SDA ピン IO-MUX エラー。

<!-- Source EN PDF p.14, unit 74 -->

I2C のプルアップ電圧が正しくありません (電圧が不足している、またはプルアップ電源が供給されていないなど)。

<!-- Source EN PDF p.14, unit 75 -->

I2C ピンは周辺ハードウェアによって保持されており、電圧が正しくありません。

<!-- Source EN PDF p.14, unit 76 -->

I2C クロックが有効になっていない、またはクロック ソースが小さすぎます。

<!-- Source EN PDF p.14, unit 77 -->

I2CはCON_STARTとCON_STOPビットの両方で構成されます。

<!-- Source EN PDF p.14, unit 78 -->

##### 6.2.2.2 ケース 2 {#6222-case-2}

<!-- Source EN PDF p.14, unit 79 -->

I2C ログがタイムアウトし、ipd: 0x10、state: 1 が発生した場合、I2C コントローラーは正常に動作していますが、CPU は I2C 割り込みに応答できません。このとき、cpu0 がブロックされている可能性があります (通常、I2C 割り込みは cpu0 上にあり、コマンド cat /proc/interrups で確認できます)。または、I2C 割り込みソースがオフになっていて、irq が CPU をトリガーして処理できない可能性があります。

<!-- Source EN PDF p.14, unit 80 -->

##### 6.2.2.3 ケース 3 {#6223-case-3}

<!-- Source EN PDF p.14, unit 81 -->

I2C ログ タイムアウト、ipd: 0x80、state: 1 が発生した場合 (ここで ipd は 0x80 です)、または出力された scl washold by smile 、つまり現在の SCL がスレーブによって保持されている場合、さらにスレーブの場合はどのスレーブによって保持されていたかを確認する必要があります。

<!-- Source EN PDF p.14, unit 82 -->

1つ目の方法は除外法で、末梢血管が少なく再発の可能性が高い場合に適用されます。

<!-- Source EN PDF p.14, unit 83 -->

2 番目の方法は、ハードウェアを変更する必要があります。抵抗は SCL バスに直列に接続されています。抵抗の両端に生成される電圧差は、下位側のペリフェラルが Low にプルされるスレーブであるかどうかを判断するために使用されます。抵抗の選択は I2C 送信に影響を与えることはなく、電圧差も発生するはずです。一般に、プルアップ抵抗の 1/20 以上にすることができます。また、ホストが電圧を引き下げた場合にも、電圧の差が確認できます。さらに、これに基づいて、オシロスコープで波形をキャプチャする方がより直感的です。さまざまなスレーブとホストの低レベル電圧を比較し、問題が発生しているときの値と一致する低レベル電圧を見つけます。対応するスレーブ デバイスまたはホストが低レベル電圧値に等しいため、バスの電圧がプルダウンされます。

<!-- Source EN PDF p.14, unit 84 -->

一般的な状況は、SDA がプルダウンされることです。誰がプルダウンしているかを証明するには、上記の SCL がプルダウンされている方法も参照してください。

<!-- Source EN PDF p.14, unit 85 -->

ログに「i2c is not in idle (state =x)」が発生した場合、少なくとも 1 つの I2C バスがローであることを示します。解決策については、上記を参照してください。

<!-- Source EN PDF p.14, unit 86 -->

「state=1」は SDA が低いことを意味します。

<!-- Source EN PDF p.15, unit 87 -->

「state=2」は SCL がローであることを意味します。

<!-- Source EN PDF p.15, unit 88 -->

「state=3」は、SCL と SDA が両方とも Low であることを意味します。

<!-- Source EN PDF p.15, unit 89 -->

### 6.3 I2C波形 {#63-i2c-waveform}

<!-- Source EN PDF p.15, unit 90 -->

発生した I2C の問題がここに記載されていない場合、最善の方法は、I2C エラーが発生したときに波形を取得し、その波形から I2C の問題を分析することです。 I2C の波形は非常に便利で、ほとんどの問題を解決できます。エラーが発生している間、現在の i2c タスク (while(1) など) をスタックするように操作できます。最終的にオシロスコープでキャプチャされたエラーの波形がオシロスコープに表示されます。フィルタリングが必要な場合は、デバイスの I2C アドレスなどの条件を追加することもできます。

{% endraw %}
