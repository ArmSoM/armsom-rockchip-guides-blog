---
title: 完全なRockchipRK817 PMICガイド:ピン、力シーケンシング、DTSおよびデバッギング
description: 完全なRockchipRK817 PMICガイド:ピン、電源シーケンシング、DTSおよびデバッギング - V1.0.0
excerpt: 完全なRockchipRK817 PMICガイド:ピン、電源シーケンシング、DTSおよびデバッギング - V1.0.0
translation_key: 123-rockchip-rk817-pmic
slug: 123-rockchip-rk817-pmic
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- PMIC
- DTS
- バッテリー
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipRK817 PMICガイド:ピン、力シーケンシング、DTSおよびデバッギング

中国語のソースV1.0.0;カーネルスコープ4.4 / 4.19。 技術的な面目スコープには、モジュールの概念、関数、構成、トラブルシューティングが含まれています。 この入力に英語PDFが存在しません。 すべての4つの言語は、中国のソースから完全に派生し、元の技術的な数字を使用しています。 ArmSoMプラットフォーム参照のみ:実際のボードPMIC、SoC、SDK/BSP、カーネル、電源ツリー、バッテリー仕様を確認してください。 ハードウェアテストやブランケットボードサポートのクレームはありません。

> コード、パラメータ、ログはメーカーの例ではなくArmSoM測定です。 電力、充電電流、電圧または熱的変化は、電力損失、損傷、またはバッテリーの危険を引き起こす可能性があります。 異常な例を適用せず、通常の使用における熱保護を無効にしないでください。 ソースの矛盾は、定数補正なしで保持されます。 この記事では、編集ノートを参照してください。 ソースのrl817ドライバーパス、ロックアディレクトリ、0.737.5電圧ステップ、機能カウントおよびampr-delay値は、仕様値が確認されません。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . 基本情報 {#1-basics}

### 1.1 概要 {#11-overview}

RK817は高性能のPMIC統合4の高現在のDCDCDCs、9 LDOs、1のBOOST、1 SWITCH、1 RTC、1の高性能CODECの調節可能なパワーアップのシーケンシング、スイッチ充満、理性的なパワーパス管理およびcoulombのカウンターです。システム供給は一般にDCDCかLDOです;それらの一般的な特徴は従います(細部のためのconsultのそれ以上の材料)。

1. DCDC: 大きい入出力電圧相違で有効、しかし比較的高いさざ波および費用を使って; 従って大きい電圧低下および高現在の負荷のために使用される。 2 つの共通モードはよいさざ波/transient 応答のが、効率を下げる、および PFM のより高い効率のがより弱い負荷機能の PWM です。

2. LDO: 大きい入出力電圧相違の低い効率、しかし安価。システムを最大限に活用して下さい転換の効率を改善するために: 1.1V LDO の出力のために、その入力は VCCIO_3.3V DCDC によって供給することができます。回路が許可するところ、LDO の入力を DCDC の出力に、考慮にパワーアップのシーケンスを取るために接続して下さい。

### 1.2 関数 {#12-functions}

ユーザの視点から、RK817 関数は 4 つの部分として記述されます:

1. 規制:個々のDCDCDCおよびLDOの供給の状態を制御します。

2. rtc: 時計保管、タイミングおよび関連機能を提供します。

3. gpio: ピンクリップ機能付き通常のGPIO操作。

4. pwrkey: 1つのAP GPIOを保存し、電源キーのプレス/リリースを検出します。

5. clk: 32.768KHZクロック出力; 一つは、常にオンで制御できません。一方、ソフトウェア制御です。

6. codec: 192KHZ, 16bit, 32bit のサポート, DAC, ADC PDM までのサンプルレート. ここでカバーされていない; ソースは別のドキュメントを約束します。.

7. 充電および燃料ゲージ機能がここにカバーされていない、ソースは別の文書を約束します。

### 1.3 ピン機能 {#13-pin-functions}

![中国語PDFオリジナル・p6](/docs/rockchip-rk817-pmic/assets/cn-p006-figure-01.webp)

*中国語-PDF オリジナル・p6*

SLEEPとINTに特に注意を払ってください。スリープピンは、拡張GPIO機能も提供します。

![中国語PDFオリジナル・p7](/docs/rockchip-rk817-pmic/assets/cn-p007-figure-01.webp)

*中国語-PDF オリジナル・p7*

![中国語PDFオリジナル・p7](/docs/rockchip-rk817-pmic/assets/cn-p007-figure-02.webp)

*中国語-PDF オリジナル・p7*

![中国語PDFオリジナル・p8](/docs/rockchip-rk817-pmic/assets/cn-p008-figure-01.webp)

*中国語-PDF オリジナル・p8*

![中国語PDFオリジナル・p8](/docs/rockchip-rk817-pmic/assets/cn-p008-figure-02.webp)

*中国語-PDF オリジナル・p8*

上記元のテーブルの編集可能転写。

| ピン番号。 | 名前 | 説明 |
| --- | --- | --- |
| 1 | SCL | I2Cクロック入力 |
| 2 | SDA | I2Cデータ入力/出力(オープンドレイン出力) |
| 3 | LDO7 | LDO7出力 |
| 4 | VCC7 | LDO7/8/9の電源 |
| 5 | LDO8 | LDO8出力 |
| 6 | LDO9 | LDO9出力 |
| 7 | INT | 中断された要求、開いた下水管 |
| 8 | FB2 | BUCK2の出力フィードバックの電圧 |
| 9 | SW2 | BUCK2のスイッチングノード |
| 10 | VCC2 | BUCK2の電源 |
| 11 | VCC1 | BUCK1の電源 |
| 12 | SW1 | BUCK1のスイッチングノード |
| 13 | FB1 | BUCK1の出力フィードバックの電圧 |
| 14 | LRCLK | I2S の組み立ての時計 |
| 15 | BCLK | I2Sビットクロック |
| 16 | MCLK | I2S 主クロック入力 |
| 17 | SDI | I2S DAC入力データ |
| 18 | SDO/PDMDATA | DSADC の I2S ADC 出力データ/PDM データを出力しました |
| 19 | PDMCLK | DSADC出力用PDM CLK |
| 20 | LDO3 | LDO3出力 |
| 21 | LDO2 | LDO2出力 |
| 22 | VCC5 | LDO1/2/3の電源 |
| 23 | LDO1 | LDO1出力 |
| 24 | VCC3 | BUCK3の電源 |
| 25 | SW3 | BUCK3のスイッチングノード |
| 26 | VBUCK3 | BUCK3出力 |
| 27 | FB3 | BUCK3の出力フィードバックの電圧 |
| 28 | LDO4 | LDO4の出力;I2S Pin14-Pin19のための内部供給 |
| 29 | LDO5 | LDO5出力 |
| 30 | VCC6 | LDO4/5/6の電源 |
| 31 | LDO6 | LDO6出力 |
| 32 | SPKP_OUT | 正式スピーカー駆動出力 |
| 33 | VCC_SPK_HP | スピーカーとヘッドフォンの供給 |
| 34 | SPKN_OUT | 負のスピーカー駆動装置出力 |
| 35 | VCC_CPVSS | 負のヘッドフォン電源 |
| 36 | CPN | 負電ポンプ切換ノード |
| 37 | CPP | 正式充電ポンプ切換ノード |
| 38 | VCC_CPVDD | 正式ヘッドフォン電源 |
| 39 | HPL_OUT | 左のヘッドホンチャネル出力 |
| 40 | HP_SNS | ヘッドフォンの参照の地面 |
| 41 | HPR_OUT | 右ヘッドホンチャンネル出力 |
| 42 | MICIN | 負のマイク入力 |
| 43 | MICIP | 正式マイクロホン入力 |
| 44 | VCC_1P8A | 内部1.8Vのアナログ回路の供給 |
| 45 | VCC_RTC | パワーサプライフィルター |
| 46 | VREF | 内部の参照の電圧 |
| 47 | GNDREF | 参照の地面 |
| 48 | VCC_1P8D | 内部1.8Vのデジタル回路の供給 |
| 49 | SLEEP | 睡眠モード制御入力 |
| 50 | XIN | 32.768KHz水晶発振器の入力 |
| 51 | XOUT | 32.768KHz水晶発振器の出力 |
| 52 | PWRON | パワーキー入力、アクティブロー、VCC_RTCへの内部17kプルアップ |
| 53 | SW5 | 充電器/ブーム切換ノード |
| 54 | MIDU/BOOST | USB 供給の中間ポイント/ブーツの出力 |
| 55 | USB/OTG | USB の供給/OTG の出力 |
| 56 | BAT | 電池の肯定的なターミナル |
| 57 | BAT | 電池の肯定的なターミナル |
| 58 | SYS | システム負荷および電池の充満のためのDC-DCの調整装置出力 |
| 59 | SYS | システム負荷および電池の充満のためのDC-DCの調整装置出力 |
| 60 | GATE/GPIO | 外部 PMOS を制御し、導電抵抗を低減したり、GPIO をレジスタで選択した |
| 61 | TS/GPIO | サーミスタを地面に接続します。ADC制御選択は内部ADCのアナログ入力として使用するか、または登録によってGPIOを選んで下さい |
| 62 | SNSP | バッテリー充電/放電電流-密正ターミナル |
| 63 | SNSN | バッテリー充電/放電電流-密負ターミナル |
| 64 | FB4 | BUCK4の出力フィードバックの電圧 |
| 65 | SW4 | BUCK4のスイッチングノード |
| 66 | VCC4 | BUCK4の電源 |
| 67 | RESETB | パワーオン後のリセット、アクティブロー |
| 68 | CLK32K | 32.768KHzクロック出力、オープンドレイン |
| 露出パッド | 博覧会の地面 | グラウンド |

### 1.4 重要な概念 {#14-important-concepts}

I2Cアドレス: 7ビット スレーブアドレス `0x20`. PMIC は 3 つのオペレーティング モードがあります。

1. PMICの正常なモード:正常なシステム操作の間にPMICは正常なモードであり、pmic_sleepは低いです。

2. PMICスリープモードは、システム停止中にPMIC消費を削減します。製品要件に応じて、一部のレール電圧が低下または無効に出力されます。スタンドバイAPでは、I2Cを超える睡眠としてpmic_sleepを設定し、眠りに入るように上昇させます。 SoCがウェイクすると、pmic_sleepは低速でPMIC出口が眠ります。

3. PMICの操業停止モード:PMICはシステム全体を出力します。 APはI2Cを越える操業停止としてpmic_sleepを構成し、ピンを上げます。 通常はpmic_sleepは正常なモードのために低いです;睡眠か操業停止への高いスイッチ。 RK817では、このピンは、ピンクリップを使用して選択した必須関数が多重化されます。

1. SLEEP:SLEEPモードを切り替えます。

2. パワーオフ:パワーダウン。

3. リセット:リセット。

4. アイドル:効果なし。

**pmic_int:** は、割込みが起こるとき、そして扱われるまで低い普通高く、低くなります。

**pmic_pwron:** ハードウェア電源キーは、ここで接続する必要があります。このピンを介してプレス/リリースをドライバーが検出します。

** DCDC モード:** PWM (力 PWM)および PFM、自動切換えの動的。 PMIC は PWM および AUTO PWM/PFM を支えます。 自動は有効ですが、より悪いさざ波/一時的な応答があります。 動く間安定性の使用 PWM のために中断される間、AUTO PWM/PFM に転換します。

**DCDC3の電圧:**はレジスタによって変更できません;外的なディバイダーの抵抗器はそれを設定します。別の電圧のための外的なハードウェアを変えて下さい。Rockchipは一般にVCC_DDRのためにそれを使用します。

** DCDC/LDO のランタイム電圧範囲:**

1. 連続した DCDC の電圧範囲:

| 電圧範囲(V) | ステップ(mV) | 電圧設定(V) |
| --- | --- | --- |
| 0.7125 ~ 1.5 | 12.5 | 0.7125、0.725、0.737.5、 ......、1.5 |
| 1.6 ~ 2.4 | 100 | 1.6、1.7、1.8、1.9、......、2.4 |

2. 連続的な LDO の電圧:

| 電圧範囲(V) | ステップ(mV) | 電圧設定(V) |
| --- | --- | --- |
| 0.6 ~ 3.4 | 25 | 0.6、0.625、0.65、0.675、...... 、3.4 |

### 1.5 電源オン条件とシーケンス {#15-power-on-conditions-and-sequence}

1. 電源オン条件: PMIC の次の力のいずれか:

- 低いから高いへのENの転移。
- ENは高く、RTC警報割込みは起こります。
- ENは高く、PWRONのキーを押します。
- 充電は高いまま、充電器が差し込みます。

2. 電源シーケンシング: SoCプラットフォームは異なるレールシーケンスを要求できます。 現在のシーケンスは以下に示されています。 特定のデータシートの最新の適用データシートを参照してください。

![中国語PDFオリジナル・p10](/docs/rockchip-rk817-pmic/assets/cn-p010-figure-01.webp)

*中国語-PDF オリジナル・p10*


| 出力 | 出力範囲 | 最高の流れ | RK817-1のデフォルト電圧 | RK817-1 順序 |
| --- | --- | --- | --- | --- |
| BUCK1 | 0.5V–2.4V | 2.5A | 1.1V | 1 |
| BUCK2 | 0.5V–2.4V | 2.5A | 1.1V | 1 |
| BUCK3 | X(外部分岐器) / 0.5V-2.4V(内部分岐器) | 1.5A | x | 3 |
| BUCK4 | 0.5V–3.4V | 1.5A | 3.0V | 4 |
| BOOST | 4.7V–5.4V | 1.5A | 5.0V | OFF |
| LDO1 | 0.6V–3.4V | 400mA | 1.0V | 1 |
| LDO2 | 0.6V–3.4V | 400mA | 1.8V | 2 |
| LDO3 | 0.6V–3.4V | 100mA | 1.0V | 1 |
| LDO4 | 0.6V–3.4V | 400mA | 3.0V | 4 |
| LDO5 | 0.6V–3.4V | 400mA | 3.0V | 4 |
| LDO6 | 0.6V–3.4V | 400mA | 3.0V | 4 |
| LDO7 | 0.6V–3.4V | 400mA | 2.8V | OFF |
| LDO8 | 0.6V–3.4V | 400mA | 1.8V | OFF |
| LDO9 | 0.6V–3.4V | 400mA | 1.5V | OFF |
| OTG | = ボースト | 1.5A | 5.0V | OFF |

## 2. . 設定 {#2-configuration}

### 2.1 ドライバーとメニュー設定 {#21-drivers-and-menuconfig}

Kernel 4.4の設定。RK817ドライバファイル:

```text
drivers/mfd/rk808.c
drivers/input/misc/rk8xx-pwrkey.c
drivers/rtc/rtc-rk808.c
drivers/gpio/gpio-rk8xx.c
drivers/regulator/rk808-regulator.c
drivers/clk/clk-rk808.c
drivers/power/rl817_battery.c
drivers/power/rl817_charger.c
sound/soc/codecs/rl817_codec.c
```

参照 RK817 DTS ファイル:

```text
arch/arm64/boot/dts/rockchi/rk3326-evb-lp3-v10.dtsi
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_GPIO_RK8XX
CONFIG_REGULATOR_RK818
CONFIG_INPUT_RK8XX_PWRKEY
CONFIG_COMMON_CLK_RK808
CONFIG_BATTERY_RK817
CONFIG_CHARGER_RK817
SND_SOC_RK817
```

Kernel 4.19の設定。RK817ドライバファイル:

```text
drivers/mfd/rk808.c
drivers/input/misc/rk805-pwrkey.c       // 跟4.4内核不同
drivers/rtc/rtc-rk808.c
drivers/pinctrl/pinctrl-rk805.c         // 跟4.4内核不同
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
drivers/power/rl817_battery.c
drivers/power/rl817_charger.c
sound/soc/codecs/rl817_codec.c
```

参照 RK817 DTS ファイル:

```text
arch/arm64/boot/dts/rockchi/rk3326-evb-lp3-v10.dtsi
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_PINCTRL_RK805
CONFIG_REGULATOR_RK808
CONFIG_INPUT_RK805_PWRKEY
CONFIG_COMMON_CLK_RK808
CONFIG_BATTERY_RK817
CONFIG_CHARGER_RK817
SND_SOC_RK817
```

### 2.2 DTSの設定 {#22-dts-configuration}

カーネル4.4 DTSの設定:i2cの添付ファイル、メインプロパティ、rtc、pwrkey、gpioおよび規制当局。

```text
&pinctrl {
    pmic {
        pmic_int: pmic_int {
            rockchip,pins =
                <0 RK_PA7 RK_FUNC_GPIO &pcfg_pull_up>;
        };
        soc_slppin_gpio: soc_slppin_gpio {
            rockchip,pins =
                <0 RK_PA4 RK_FUNC_GPIO &pcfg_output_low>;
        };
        soc_slppin_slp: soc_slppin_slp {
            rockchip,pins =
                <0 RK_PA4 RK_FUNC_1 &pcfg_pull_none>;
        };
        soc_slppin_rst: soc_slppin_rst {
            rockchip,pins =
                <0 RK_PA4 RK_FUNC_2 &pcfg_pull_none>;
        };
    };
};
&i2c1 {
    status = "okay";
    rk817: pmic@20 {
        compatible = "rockchip,rk817";
        reg = <0x20>;
        interrupt-parent = <&gpio0>;
        interrupts = <7 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default", "pmic-sleep",
                "pmic-power-off", "pmic-reset";
        pinctrl-0 = <&pmic_int>;
        pinctrl-1 = <&soc_slppin_slp>, <&rk817_slppin_slp>;
        pinctrl-2 = <&soc_slppin_gpio>, <&rk817_slppin_pwrdn>;
        pinctrl-3 = <&soc_slppin_rst>, <&rk817_slppin_rst>;
        rockchip,system-power-controller;
        wakeup-source;
        #clock-cells = <1>;
        clock-output-names = "rk808-clkout1", "rk808-clkout2";
        //fb-inner-reg-idxs = <2>;
        /* 1: rst regs (default in codes), 0: rst the pmic */
        pmic-reset-func = <1>;
        vcc1-supply = <&vccsys>;
        vcc2-supply = <&vccsys>;
        vcc3-supply = <&vccsys>;
        vcc4-supply = <&vccsys>;
        vcc5-supply = <&vccsys>;
        vcc6-supply = <&vccsys>;
        vcc7-supply = <&vcc_3v0>;
        vcc8-supply = <&vccsys>;
        vcc9-supply = <&dcdc_boost>;
        pwrkey {
            status = "okay";
};
pinctrl_rk8xx: pinctrl_rk8xx {
    gpio-controller;
    #gpio-cells = <2>;
    rk817_ts_gpio1: rk817_ts_gpio1 {
        pins = "gpio_ts";
        function = "pin_fun1";
        /* output-low; */
        /* input-enable; */
    };
    rk817_gt_gpio2: rk817_gt_gpio2 {
        pins = "gpio_gt";
        function = "pin_fun1";
    };
    rk817_pin_ts: rk817_pin_ts {
        pins = "gpio_ts";
        function = "pin_fun0";
    };
    rk817_pin_gt: rk817_pin_gt {
        pins = "gpio_gt";
        function = "pin_fun0";
    };
    rk817_slppin_null: rk817_slppin_null {
        pins = "gpio_slp";
        function = "pin_fun0";
    };
    rk817_slppin_slp: rk817_slppin_slp {
        pins = "gpio_slp";
        function = "pin_fun1";
    };
    rk817_slppin_pwrdn: rk817_slppin_pwrdn {
        pins = "gpio_slp";
        function = "pin_fun2";
    };
    rk817_slppin_rst: rk817_slppin_rst {
        pins = "gpio_slp";
        function = "pin_fun3";
    };
};
regulators {
    vdd_logic: DCDC_REG1 {
        regulator-always-on;
        regulator-boot-on;
        regulator-min-microvolt = <950000>;
        regulator-max-microvolt = <1350000>;
        regulator-ramp-delay = <6001>;
        regulator-initial-mode = <0x2>;
        regulator-name = "vdd_logic";
        regulator-state-mem {
            regulator-on-in-suspend;
            regulator-suspend-microvolt = <950000>;
        };
    };
    vdd_arm: DCDC_REG2 {
        regulator-always-on;
        regulator-boot-on;
        regulator-min-microvolt = <950000>;
        regulator-max-microvolt = <1350000>;
        regulator-ramp-delay = <6001>;
        regulator-initial-mode = <0x2>;
        regulator-name = "vdd_arm";
        regulator-state-mem {
            regulator-off-in-suspend;
            regulator-suspend-microvolt = <950000>;
        };
    };
    vcc_ddr: RK817_DCDC3@2 {
        .................
    };
    .............................
};
battery {
    compatible = "rk817,battery";
    ocv_table = <3500 3625 3685 3697 3718 3735 3748
    3760 3774 3788 3802 3816 3834 3853
    3877 3908 3946 3975 4018 4071 4106>;
    design_capacity = <2500>;
    design_qmax = <2750>;
    bat_res = <100>;
    sleep_enter_current = <300>;
    sleep_exit_current = <300>;
    sleep_filter_current = <100>;
    power_off_thresd = <3500>;
    zero_algorithm_vol = <3850>;
    max_soc_offset = <60>;
    monitor_sec = <5>;
    sample_res = <10>;
    virtual_power = <1>;
};
charger {
    compatible = "rk817,charger";
    min_input_voltage = <4500>;
    max_input_current = <1500>;
    max_chrg_current = <2000>;
    max_chrg_voltage = <4200>;
    chrg_term_mode = <0>;
    chrg_finish_cur = <300>;
    virtual_power = <0>;
    dc_det_adc = <0>;
    extcon = <&u2phy>;
        };

        rk817_codec: codec {
            #sound-dai-cells = <0>;
            compatible = "rockchip,rk817-codec";
            clocks = <&cru SCLK_I2S1_OUT>;
            clock-names = "mclk";
            pinctrl-names = "default";
            pinctrl-0 = <&i2s1_2ch_mclk>;
            hp-volume = <20>;
            spk-volume = <3>;
            status = "okay";
        };
    };
};
```

1. i2c 添付ファイル: 対応する i2c ノードの RK817 ノードをフル配置し、`status = "okay";` を設定します。

2. 主な特性 — 以下を変更しません。

```text
compatible = "rockchip,rk817";
reg = <0x20>;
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

5. 電源遮断: RK817は、I/O信号を介して直接シャットダウンすることができます。カーネルは、準備のためにpm_shutdown_prepare_fnを登録します。主にRTCの中断を解除し、特別なI / O IOMUXを設定しています。 ソースは、実際のシャットダウンが起こると述べています。 pm_power_offは、直接電源オフにIC / Oを変更します。

```text
static int rk817_shutdown_prepare(struct rk808 *rk808)
{
    int ret;

    /* close rtc int when power off */
    regmap_update_bits(rk808->regmap,
               RK817_INT_STS_MSK_REG1,
               (0x3 << 5), (0x3 << 5));
    regmap_update_bits(rk808->regmap,
               RK817_RTC_INT_REG,
               (0x3 << 2), (0x0 << 2));

    if (rk808->pins && rk808->pins->p && rk808->pins->power_off) {
        ret = regmap_update_bits(rk808->regmap,
                     RK817_SYS_CFG(3),
                     RK817_SLPPIN_FUNC_MSK,
                     SLPPIN_NULL_FUN);
        if (ret) {
            pr_err("shutdown: config SLPPIN_NULL_FUN error!\n");
            return 0;
        }

        ret = regmap_update_bits(rk808->regmap,
                     RK817_SYS_CFG(3),
                     RK817_SLPPOL_MSK,
                     RK817_SLPPOL_H);
        if (ret) {
            pr_err("shutdown: config RK817_SLPPOL_H error!\n");
            return 0;
        }
        ret = pinctrl_select_state(rk808->pins->p,
                       rk808->pins->power_off);
        if (ret)
            pr_info("%s:failed to activate pwroff state\n",
                __func__);
        else
            return ret;
    }

    /* pmic sleep shutdown function */
    ret = regmap_update_bits(rk808->regmap,
                 RK817_SYS_CFG(3),
                 RK817_SLPPIN_FUNC_MSK, SLPPIN_DN_FUN);
    return ret;
}
```

6. clk: 以下のように、RK817クロックを使用してノードを参照します。

`clocks = <&rk817 1>;`

ファースト引数: &rk817, 固定。第二引数:クロックインデックス、0または1のみ; 0 = rk817-clkout1、1 = rk817-clkout2。

カーネル 4.19 DTS の設定

カーネル4.4 DTS の設定を参照してください。違い: カーネル 4.19 は gpio の子ノードを必要としませんが、他のモジュールは RK817 ピンを `gpios = <&rk817 0 GPIO_ACTIVE_LOW>;` で参照します。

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

rdev_logic = regulator_get(NULL, "vdd_logic");      // 获取vdd_logic
regulator_enable(rdev_logic);               // 使能vdd_logic
regulator_set_voltage(rdev_logic, 1100000, 1100000);    // 设置电压1.1v
regulator_disable(rdev_logic);              // 关闭vdd_logic
regulator_put(rdev_logic);              // 释放vdd_logic
```

Kernel 4.4と 4.19は、デベロッパの割り当てられたリソースを管理するために、レギュレータ・インタフェースのプレフィックスされたdevm_も提供しています。

## 3. . デリバリー {#3-debug}

### 3.1 カーネル {#31-kernel}

コマンドの形式はカーネル3.10から変更されません。パスが異なるだけです。カーネル4.4は`/sys/rk8xx/rk8xx_dbg`を使用します。

### 3.2 カーネル {#32-kernel}

カーネル4.4コマンドを参照してください。

{% endraw %}
