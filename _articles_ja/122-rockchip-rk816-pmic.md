---
title: 完全なRockchipRK816 PMICガイド:ピン、シーケンシング、DTS、パワーおよびデバッギング
description: 完全なRockchipRK816 PMICガイド:ピン、シーケンシング、DTS、パワーとデバッギング - V1.0.1
excerpt: 完全なRockchipRK816 PMICガイド:ピン、シーケンシング、DTS、パワーとデバッギング - V1.0.1
translation_key: 122-rockchip-rk816-pmic
slug: 122-rockchip-rk816-pmic
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK816
- PMIC
- DTS
- 規制当局
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipRK816 PMICガイド:ピン、シーケンシング、DTS、パワーおよびデバッギング

中国のソースV1.0.1、カーネルスコープ3.10 / 4.4 / 4.19。 技術的なプレファスは、RK816サブモジュールの概念、関数、DTS構成とトラブルシューティングを紹介します。 完全な技術的な体が保持されます。 英語PDFは使用できません。 すべての4つの言語は中国語PDFオリジナル図を使用しています。 すでに英語ラベルをベアリングしています。 プラットフォーム参照:実際のArmSoM PMIC、SoC、パワーツリー、ピン、SDK/BSP、およびすべての腕は、腕テストを行いませんでした。 腕は、すべてのハードウェアをサポートしていません。

> 電圧、ピンモード、およびレジスタの書き込みは、電源遮断や損傷ハードウェアです。これらは、実行されていないソース例です。 ソース`0.737.5`、電圧/シーケンステーブルの違い、`regulator-ramp-delay` 12500対例6001、およびクレームされた4つの関数versus実際のリストカウントは推測なしで保持されます。 主なプロパティ例:reg = <0x18>は、完全なDTSおよびICから0x1aと異なるし、元のアドレスを保持する必要があります。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . 基本情報 {#1-basics}

### 1.1 概要 {#11-overview}

RK816は4つの高性能のPMIC統合4の現在のDCDCDCs、1のBOOSTのコンバーター、6 LDO、1 OTGの出力、1 RTCおよび調節可能なパワー・アップのシーケンシング、プラスの切換えの充満、理性的な力パス管理およびコロンボのカウンターです。システム供給はDCDCおよびLDOに分けられます;他の参照で利用できるより多くの細部との彼らの一般的な特徴は続きます。

1. DCDC: 大きい入出力電圧相違で有効、しかし比較的高いさざ波および費用を使って; 従って大きい電圧低下および高現在の負荷のために使用される。 2 つの共通モードはよいさざ波/transient 応答のが、効率を下げる、および PFM のより高い効率のがより弱い負荷機能の PWM です。

2. LDO: 大きい入出力電圧相違の低い効率、しかし安価。システムを最大限に活用して下さい転換の効率を改善するために: 1.1V LDO の出力のために、その入力は VCCIO_3.3V DCDC によって供給することができます。回路が許可するところ、LDO の入力を DCDC の出力に、考慮にパワーアップのシーケンスを取るために接続して下さい。

### 1.2 関数 {#12-functions}

ユーザの視点から、RK816 関数は 4 つの部分として記述されます:

1. 規制:個々のDCDCDCおよびLDOの供給の状態を制御します。

2. rtc: 時計保管、タイミングおよび関連機能を提供します。

3. gpio: out1 と out2 は、通常の GPIO として使用可能なプッシュプル出力ですが、出力のみです。

4. pwrkey: 1つのAP GPIOを保存し、電源キーのプレス/リリースを検出します。

5. 充電および燃料ゲージ機能については、こちらでは詳しくありません。Rockchip_RK818_RK816_Developer_Guide_Fuel_Gauge_CNを参照してください。

### 1.3 ピン機能 {#13-pin-functions}

![中国語PDFオリジナル・p5](/docs/rockchip-rk816-pmic/assets/cn-p005-figure-01.webp)

*中国語PDFオリジナル・p5*

下記の説明でSLEEPとINTピンに特に注意を払ってください。

![中国語PDFオリジナル・p6](/docs/rockchip-rk816-pmic/assets/cn-p006-figure-01.webp)

*中国語PDFオリジナル・p6*

![中国語PDFオリジナル・p6](/docs/rockchip-rk816-pmic/assets/cn-p006-figure-02.webp)

*中国語PDFオリジナル・p6*

上記元のテーブルの編集可能転写。

| ピン番号。 | 名前 | 説明 |
| --- | --- | --- |
| 1 | SCL | I2Cクロック入力 |
| 2 | SDA | I2Cデータ入力/出力 |
| 3 | INT | 中断された要求 |
| 4 | SW5 | 充電器/ブーム切換ノード |
| 5 | MIDU | USB 供給の中間ポイント/ブーツの出力 |
| 6 | USB | USBの電源 |
| 7 | VCC3 | BUCK3の電源 |
| 8 | SW3 | BUCK3のスイッチングノード |
| 9 | VFB3 | BUCK3の出力フィードバックの電圧 |
| 10 | XIN | 32.768KHz水晶発振器の入力 |
| 11 | XOUT | 32.768KHz水晶発振器の出力 |
| 12 | PWRON | 電源オン/オフ機能、アクティブロー、供給する内部20kプルアップ |
| 13 | VCC2 | BUCK2の電源 |
| 14 | SW2 | BUCK2のスイッチングノード |
| 15 | VFB2 | BUCK2の出力フィードバックの電圧 |
| 16 | VCC1 | BUCK1の電源 |
| 17 | SW1 | BUCK1のスイッチングノード |
| 18 | VFB1 | BUCK1の出力フィードバックの電圧 |
| 19 | NRESPWON | パワーオン後のリセット、アクティブロー |
| 20 | CLK32K | 32.768KHzクロック出力、オープンドレイン |
| 21 | LDO3 | LDO3出力 |
| 22 | VCC5 | LDO1/2/3の電源 |
| 23 | LDO1 | LDO1出力 |
| 24 | LDO2 | LDO2出力 |
| 25 | REFGND | 参照の地面 |
| 26 | VREF | 内部の参照の電圧 |
| 27 | LDO4 | LDO4出力 |
| 28 | LDO5 | LDO5出力 |
| 29 | VCC6 | LDO4/5/6の電源 |
| 30 | LDO6 | LDO6出力 |
| 31 | VCCRTC | RTCの供給;1uFコンデンサーとのGNDへのdecouple |
| 32 | SNSN | バッテリー充電/放電電流-密負ターミナル |
| 33 | SNSP | バッテリー充電/放電電流-密正ターミナル |
| 34 | TS(GPIO1) | サーミスターの入力; 地面にサーミスターを接続して下さい、電池のパックの中の通常; 多機能 GPIO1 |
| 35 | BAT | 電池の肯定的なターミナル |
| 36 | SYS | システム端末 |
| 37 | SW4 | BUCK4のスイッチングノード |
| 38 | VFB4 | BUCK4の出力フィードバックの電圧 |
| 39 | VCC4 | BUCK4の電源 |
| 40 | SLEEP | 睡眠モード制御入力 |
| 露出パッド | 博覧会の地面 | グラウンド |

### 1.4 重要な概念 {#14-important-concepts}

I2Cアドレス: 7ビット スレーブアドレス `0x1a`. PMIC は 3 つのオペレーティング モードがあります。

1. PMICの正常なモード:正常なシステム操作の間にPMICは正常なモードであり、pmic_sleepは低いです。

2. PMICスリープモードは、システム停止中にPMIC消費を削減します。製品要件に応じて、一部のレール電圧が低下または無効に出力されます。スタンドバイAPでは、I2Cを超える睡眠としてpmic_sleepを設定し、眠りに入るように上昇させます。 SoCがウェイクすると、pmic_sleepは低速でPMIC出口が眠ります。

3. PMIC の操業停止モード: システム操業停止の間に、PMIC はシステム全体を出力します。 AP は I2C を締めるのための pmic_sleep を構成し、そして操業停止を書き入れるために pmic_sleep を上げます。

pmic_sleep ピン:

通常は、PMICを通常のモードで保つ、通常は低く、それを眠りまたは操業停止に引き起こすことを上げます。

**pmic_int:** 通常、高; 割込みは低速に駆動し、割込みが処理されるまで低くなります。

**pmic_pwron:** このピンにハードウェア電源キーを接続して下さい;ドライバーはそれによって出版物/解放を検出します。

** DCDC モード:** PWM (力PWM) および PFM の横に、自動は PWM と PFM の間で動的に転換します。 PMIC は PWM および AUTO PWM/PFM を支えます。 AUTO はより高い効率が、より悪いさざ波/transient 応答を備えています。 安定性のために、操作の間に PWM を使用して中断される間 AUTO PWM/PFM に転換して下さい。

**DCDC3の電圧:**この特別な柵はレジスタによって電圧を変えることができません;外的なディバイダーの抵抗器はそれを設定します。電圧を変えるために外的なハードウェアを変えて下さい。Rockchipの設計は一般にVCC_DDRのためにそれを使用します。

** DCDC および LDO の電圧調節の範囲:**

**出力1/out2:** は出力モードだけを支える普通のプッシュプル GPIO です。

1. 連続した DCDC の電圧範囲:

| 電圧範囲(V) | ステップ(mV) | 電圧設定(V) |
| --- | --- | --- |
| 0.7125 ~ 1.45 | 12.5 | 0.7125、0.725、0.737.5、 ......、1.45 |
| 1.8 ~ 2.2 | 200 | 1.8、 2.0、2.2 |
| 2.3 | なし | 2.3 |

2. 連続的な LDO の電圧:

| 電圧範囲(V) | ステップ(mV) | 電圧設定(V) |
| --- | --- | --- |
| 0.8 ~ 3.4 | 100 | 0.8、 0.9、1.0、1.1、 1.2、 ...... 3.4 |

### 1.5 電源オン条件とシーケンス {#15-power-on-conditions-and-sequence}

1. 電源オン条件: PMIC の次の力のいずれか:

- 低いから高いへのENの転移。
- ENは高く、RTC警報割込みは起こります。
- ENは高く、PWRONのキーを押します。

2. 電源シーケンシング: SoCプラットフォームは異なるレールシーケンスを要求できます。 現在のシーケンスは以下に示されています。 特定のデータシートの最新の適用データシートを参照してください。

![中国語PDFオリジナル・p8](/docs/rockchip-rk816-pmic/assets/cn-p008-figure-01.webp)

*中国語PDFオリジナル・p8*


元のイメージから区切るシーケンステーブル。ブランク、X、OTP、ON/OFFは保持されます。

| レール | 出力範囲 | 最高の流れ | 1 (RK816B-1) デフォルトの電圧 | 1 (RK816B-1) シーケンス | 0 (RK816B-2) デフォルトの電圧 | 0 (RK816B-2) シーケンス | 0 (RK816B-3) デフォルトの電圧 | 0 (RK816B-3) シーケンス |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BUCK1 | 0.7125V-2.3V (0.7125-1.45Vのステップ12.5mV) | 2A | 1.1V | 2 | 1.0V | 3 | 1.1V | 2 |
| BUCK2 | 0.7125V-2.3V (0.7125-1.45Vのステップ12.5mV) | 2A | 1.1V | 1 | 2.2V | 1 | 1.1V | 1 |
| BUCK3 | 外部抵抗器 | 1A | x | 3 | x | 4 | x | 3 |
| BUCK4 | 0.8V-3.5V (ステップ0.1V) | 1A | 3.3V | 1 | 3.3V | 6 | 3.3V | 1 |
| BOOST | 4.7V-5.4V (ステップ0.1V) | 2A | 5V | OFF | 5V | OFF | 5V | OFF |
| LDO1 | 0.8V-3.4V (ステップ0.1V) | 300mA | 1.0V | OFF | 1.0V | 2 | 1.8V | OFF |
| LDO2 | 0.8V-3.4V (ステップ0.1V) | 300mA | 1.8V | 1 | 1.8V | 5 | 1.8V | 1 |
| LDO3 | 0.8V-3.4V (ステップ0.1V) | 100mA | 1.1V | 1 | 1.0V | 2 | 1.1V | 1 |
| LDO4 | 0.8V-3.4V (ステップ0.1V) | 300mA | 1.0V | OFF | 3.3V | 6 | 3.3V | OFF |
| LDO5 | 0.8V-3.4V (ステップ0.1V) | 300mA | 3.0V | 4 | 1.8V | OFF | 3.3V | 4 |
| LDO6 | 0.8V-3.4V (ステップ0.1V) | 300mA | 3.0V | 4 | 2.8V | OFF | 3.3V | 4 |

## 2. . 設定 {#2-configuration}

### 2.1 ドライバーとメニュー設定 {#21-drivers-and-menuconfig}

カーネル 3.10 構成。 RK816 ドライバファイル (RK816 ドライバーを使用)

```text
drivers/mfd/rk816.c
drivers/input/misc/rk816-pwrkey.c
drivers/rtc/rtc-rk816.c
drivers/gpio/gpio-rk816.c
drivers/regulator/rk816-regulator.c
drivers/power/rk816_battery.c
```

参照 RK816 DTS ファイル:

```text
arch/arm/boot/dts/rk816.dtsi
arch/arm/boot/dts/rk3126-86v-rk816.dts
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK816
CONFIG_GPIO_RK816
CONFIG_RTC_RK816
CONFIG_REGULATOR_RK816
CONFIG_INPUT_RK816_PWRKEY
CONFIG_BATTERY_RK816
```

Kernel 4.4の設定。RK816ドライバファイル:

```text
drivers/mfd/rk808.c
drivers/input/misc/rk8xx-pwrkey.c
drivers/rtc/rtc-rk808.c
drivers/gpio/gpio-rk8xx.c
drivers/regulator/rk808-regulator.c
drivers/clk/clk-rk808.c
drivers/power/rk816_battery.c
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_GPIO_RK8XX
CONFIG_REGULATOR_RK808
CONFIG_INPUT_RK8XX_PWRKEY
CONFIG_COMMON_CLK_RK808
CONFIG_BATTERY_RK816
```

Kernel 4.19の設定。RK816ドライバファイル:

```text
drivers/mfd/rk808.c
drivers/input/misc/rk816-pwrkey.c       // 跟4.4内核不同
drivers/rtc/rtc-rk808.c
drivers/pinctrl/pinctrl-rk816.c         // 跟4.4内核不同
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
drivers/power/rk816_battery.c
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_PINCTRL_RK816
CONFIG_REGULATOR_RK808
CONFIG_INPUT_RK816_PWRKEY
CONFIG_COMMON_CLK_RK808
CONFIG_BATTERY_RK816
```

### 2.2 DTSの設定 {#22-dts-configuration}

カーネル 3.10 構成

DTS構成は、I2Cの添付ファイル、メインプロパティ、レギュレータ、rtcおよびパワーオフセクションで構成されています。

```text
&i2c1 {
    rk816: rk816@1a {
        reg = <0x1a>;
        status = "okay";
    };
};

/include/ "rk816.dtsi"
&rk816 {
    gpios = <&gpio1 GPIO_A5 GPIO_ACTIVE_HIGH>, <&gpio1 GPIO_A1 GPIO_ACTIVE_LOW>;
    rk816,system-power-controller;
    rk816,support_dc_chg = <1>;/*1: dc chg; 0:usb chg*/
    io-channels = <&adc 0>;
    gpio-controller;
    #gpio-cells = <2>;
    rtc {
        status = "okay";
    };

    regulators {
        rk816_dcdc1_reg: regulator@0{
            regulator-name= "vdd_arm";
            regulator-min-microvolt = <700000>;
            regulator-max-microvolt = <1500000>;
            regulator-initial-mode = <0x1>;
            regulator-initial-state = <3>;
            regulator-always-on;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-disabled;
                regulator-state-uv = <900000>;
            };
        };

        rk816_dcdc2_reg: regulator@1 {
            regulator-name= "vdd_logic";
            regulator-min-microvolt = <700000>;
            regulator-max-microvolt = <1500000>;
            regulator-initial-mode = <0x1>;
            regulator-initial-state = <3>;
            regulator-always-on;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-enabled;
                regulator-state-uv = <1000000>;
            };
        };
        rk816_dcdc3_reg: regulator@2 {
                    .............
        };
        .................................
    };
};
```

1. I2C 添付ファイル: 適切な i2c ノードの下に完全な RK816 ノードを配置し、`status = "okay";` を設定します。

2. 主な特性 — 以下を変更しません。

`rk816,system-power-controller`: は、RK816がシステム電源オフを管理していると宣言します。

`gpio-controller`:RK816 GPIO機能を宣言します。

`#gpio-cells`: RK816 GPIOを参照する際に必要な引数の数。

RK816 GPIOを参照するには、`gpios = <&rk816 0 GPIO_ACTIVE_LOW>;`を使用します。 最初の引数:&rk816、固定。 第二:GPIOインデックス、0 = out1または1 = out2のみ。 第三:GPIO極性。 構成可能な主なgpiosプロパティ:最初のpmic_int、その後pmic_sleep。

3. 規制当局

- `regulator-name`: 供給名;回路図に一致します。 regulator_getはこの名前を使用します。

- `regulator-min-microvolt`:操作の間に最低の調節可能な電圧。

- `regulator-max-microvolt`:操作の間に最高の調節可能な電圧。

- `regulator-initial-mode`:DCDCのランタイム モード、普通1:1 =力PWM;2 =自動PWM/PFM。

- `regulator-state-mode`:DCDCはモードを、普通中断します2:1 =力PWM;2 =自動PWM/PFM。

- `regulator-initial-state`: 中断状態; でなければなりません 3.

- `regulator-boot-on`: 規制当局を登録する際にレールを有効にします。

- `regulator-always-on`: 操作中にレールを取り外し、登録時に有効にします。

- `regulator-state-enabled`: 中断の間に動力を与えられる保って下さい; 電源遮断に調整装置状態disabledと取り替えて下さい。

- `regulator-state-uv`:柵が動力を与えられた残っているときスタンバイの電圧。

注:

規制-min-microvolt が調整装置-max-microvolt と同等にすると、フレームワークは、ユーザーが介入することなく、登録時にレールを電圧で有効化します。

規制-boot-on またはレギュレータ・アウェイ・オン・プレゼントでは、フレームワークは登録時にレールを有効とします。最小限の電圧と最大電圧が等しい場合は、その電圧を設定します。異なる場合、レールは PMIC ハードウェア・デフォルト電源電圧で残っています。

4. rtc: RTC が不要な場合(例: ボックス製品)、上記に示すノードを追加し、明示的に `status = "disabled"` を設定してください。RTC を有効にするには、RTC ノード全体を削除したり、`status = "okay"` を設定したりします。

5. パワーオフ

```text
gpio_poweroff {
    compatible = "gpio-poweroff";
    gpios = <&gpio2 GPIO_D2 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

RK816 は、pmic_sleep を上げて PMIC 全体を出力できるので、このノードを root に追加します。 構成可能な gpios プロパティは pmic_sleep を識別します。 この機能を登録せずに、RK816 ソフトウェアのシャットダウンも使用可能で、同じプロセスを RK808 と RK818 に続いています。

カーネル4.4 DTSの設定:i2cの添付ファイル、メインプロパティ、rtc、pwrkey、gpioおよび規制当局。

```text
&pinctrl {
    pmic {
        pmic_int_l: pmic-int-l {
        rockchip,pins =
            <2 6 RK_FUNC_GPIO &pcfg_pull_up>;   /* gpio2_a6 */
        };
    };
};
&i2c1 {
    status = "okay";
    rk816: pmic@1a {
        compatible = "rockchip,rk816";
        reg = <0x1a>;
        interrupt-parent = <&gpio0>;
        interrupts = <2 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pmic_int_l>;
        rockchip,system-power-controller;
        wakeup-source;
        gpio-controller;
        #gpio-cells = <2>;
        #clock-cells = <1>;
        clock-output-names = "rk816-clkout1", "rk816-clkout2";
        extcon = <&u2phy>;
        vcc1-supply = <&vcc_sys>;
        vcc2-supply = <&vcc_sys>;
        vcc3-supply = <&vcc_sys>;
        vcc4-supply = <&vcc_sys>;
        vcc5-supply = <&vcc_io>;
        vcc6-supply = <&vcc_sys>;
        gpio {
            status = "okay";
        };
        pwrkey {
            status = "okay";
        };
        rtc {
            status = "okay";
        };
        battery {
            compatible = "rk816-battery";
            ocv_table = < 3500 3625 3685 3697 3718 3735 3748
                    3760 3774 3788 3802 3816 3834 3853
                    3877 3908 3946 3975 4018 4071 4106>;
            design_capacity = <2500>;
            design_qmax = <2750>;
            bat_res = <100>;
            max_input_current = <1500>;
            max_chrg_current = <1300>;
            max_chrg_voltage = <4200>;
            sleep_enter_current = <300>;
            sleep_exit_current = <300>;
            sleep_filter_current = <100>;
            power_off_thresd = <3500>;
            zero_algorithm_vol = <3850>;
            max_soc_offset = <60>;
            monitor_sec = <5>;
            virtual_power = <0>;
            power_dc2otg = <0>;
            dc_det_adc = <0>;
        };

        regulators {

            vdd_arm: DCDC_REG1{
                regulator-name= "vdd_arm";
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1500000>;
                regulator-ramp-delay = <6001>;
                regulator-initial-mode = <1>;
                regulator-always-on;
                regulator-boot-on;
                regulator-state-mem {
                    regulator-off-in-suspend;
                    regulator-suspend-microvolt = <900000>;
                };
            };

            vdd_log: DCDC_REG2 {
                regulator-name= "vdd_logic";
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1500000>;
                regulator-ramp-delay = <6001>;
                regulator-initial-mode = <1>;
                regulator-always-on;
                regulator-boot-on;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1000000>;
                };
            };
            vcc_ddr: RK816_DCDC3@2 {
                .................
            };
            .............................
        };
    };
};
```

1. i2c 添付ファイル: 対応する i2c ノードの RK816 ノードをフル配置し、`status = "okay";` を設定します。

2. 主な特性 — 以下を変更しません。

```text
compatible = "rockchip,rk816";
reg = <0x18>;
rockchip,system-power-controller;
wakeup-source;
gpio-controller;
#gpio-cells = <2>;
```

ピンクセルルールに従って設定可能:

- 割込み親:pmic_intを所有するGPIOのコントローラー。
- 中断: そのコントローラーのpmic_intのピン索引そして極性。
- pinctrl-name: 変更しない; "default" として固定される。
- pinctrl-0: ピンクリップで定義されている pmic_int ピン参照。

3. rtc、pwrkey、gpio: メニュー設定で選択されたが、必要でないと、対応するノードをDTSに追加し、`status = "disabled"`を明示的にセットします。 ドライバはロードされません。 これにより、ブートエラーログは無視されることがあります。 有効にするには、ノードを削除するか、`status = "okay"`を設定します。

4. 規制当局

- `regulator-compatible`: ドライバーマッチングに必要な名前; 変更は、負荷が失敗する原因.

- `regulator-name`: 供給名;回路図に一致します。 regulator_getはこの名前を使用します。

- `regulator-init-microvolt`:U-Bootの初期電圧;カーネルで無効。

- `regulator-min-microvolt`:操作の間に最低の調節可能な電圧。

- `regulator-max-microvolt`:操作の間に最高の調節可能な電圧。

- `regulator-initial-mode`:DCDCのランタイム モード、普通1:1 =力PWM;2 =自動PWM/PFM。

- `regulator-mode`:DCDCはモードを、普通中断します2:1 =力PWM;2 =自動PWM/PFM。

- `regulator-initial-state`: 中断状態; でなければなりません 3.

- `regulator-boot-on`: 規制当局を登録する際にレールを有効にします。

- `regulator-always-on`: 操作中にレールを取り外し、登録時に有効にします。

- `regulator-ramp-delay`:DCDC電圧上昇時間; ソース固定値12500。

- `regulator-on-in-suspend`: 中断の間に電源を保って下さい; 電源遮断に調整装置オフ・イン・サスペンドと取り替えて下さい。

- `regulator-suspend-microvolt`:柵が動力を与えられた残っているときスタンバイの電圧。

カーネル 4.19 DTS の設定

カーネル4.4 DTS の設定を参照してください。違い: カーネル 4.19 は gpio の子ノードを必要としませんが、他のモジュールは RK816 ピンを `gpios = <&rk816 0 GPIO_ACTIVE_LOW>;` で参照します。

### 2.3 機能インターフェイス {#23-function-interfaces}

次のインターフェイスは共通の調整装置操作をカバーします: 有効にして下さい、無効にしましたり電圧を置き、そして電圧を得ます。

1. 規制当局を入手:

`struct regulator *regulator_get(struct device *dev, const char *id)`

デフォルトで dev の NULL を使用します。 id は DTS のレギュレータ名にマッチします。

2. リリースの調整装置:

`void regulator_put(struct regulator *regulator)`

3. 規制当局を有効にする:

`int regulator_enable(struct regulator *regulator)`

4. 無効な調整装置:

`int regulator_disable(struct regulator *regulator)`

5. 電圧調整器を得て下さい:

`int regulator_get_voltage(struct regulator *regulator)`

6. 調整器電圧を置いて下さい:

`int regulator_set_voltage(struct regulator *regulator, int min_uV, int max_uV)`

呼び出し側は、min_uV = max_uV を確実にしなければなりません。

7. 例

```text
struct regulator *rdev_logic;

rdev_logic = regulator_get(NULL, "vdd_logic");          // 获取vdd_logic
regulator_enable(rdev_logic);                           // 使能vdd_logic
regulator_set_voltage(rdev_logic, 1100000, 1100000);    // 设置电压1.1v
regulator_disable(rdev_logic);                          // 关闭vdd_logic
regulator_put(rdev_logic);                              // 释放vdd_logic
```

Kernel 4.4と 4.19は、デベロッパの割り当てられたリソースを管理するために、レギュレータ・インタフェースのプレフィックスされたdevm_も提供しています。

## 3. . デリバリー {#3-debug}

### 3.1 3.10 カーネル {#31-310-kernel}

PMIC ドライバーロジックは比較的単純です。最終レジスタ設定はメインフォーカスです。一般的なデバッグ方法は、RK816 が `/sys/rk816/rk816_test` を介して登録を検査することです。

読む: `echo r [addr] > /sys/rk816/rk816_test`

執筆: `echo w [addr] [value] > /sys/rk816/rk816_test`

例:`echo r 0x2f > /sys/rk816/rk816_test` は 0x2f を読み込み、ソースの結果は 0x9b です。

![中国語PDFオリジナル・p16](/docs/rockchip-rk816-pmic/assets/cn-p016-figure-01.webp)

*中国語PDFオリジナル・p16*

`echo w 0x2f 0x9c > /sys/rk816/rk816_test`セットは0x2fを0x9cに登録します。 書き込み後、成功を確認するように戻ってください。

![中国語PDFオリジナル・p17](/docs/rockchip-rk816-pmic/assets/cn-p017-figure-01.webp)

*中国語PDFオリジナル・p17*

> ソースチェック: 書き込み例は 0x9c を指定しますが、次の元の画像は 0x9b を読み込み、以前のスクリーンショットを繰り返します。 成功した書き込みを実証しません。 安全な手順を使用して、実際のハードウェアで個別に確認します。

### 3.2 4.4 カーネル {#32-44-kernel}

コマンドの形式はカーネル3.10から変更されません。パスが異なるだけです。カーネル4.4は`/sys/rk8xx/rk8xx_dbg`を使用します。

### 3.3 4.19 カーネル {#33-419-kernel}

カーネル4.4コマンドを参照してください。

{% endraw %}
