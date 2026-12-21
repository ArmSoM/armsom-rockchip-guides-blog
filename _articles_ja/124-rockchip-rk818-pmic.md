---
title: 完全なRockchipRK818 PMICガイド:ピン、力シーケンシング、DTSおよびデバッギング
description: 完全なRockchipRK818 PMICガイド:ピン、電源シーケンシング、DTSおよびデバッグ — V1.0.1
excerpt: 完全なRockchipRK818 PMICガイド:ピン、電源シーケンシング、DTSおよびデバッグ — V1.0.1
translation_key: 124-rockchip-rk818-pmic
slug: 124-rockchip-rk818-pmic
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

# 完全なRockchipRK818 PMICガイド:ピン、力シーケンシング、DTSおよびデバッギング

中国語のソースV1.0.1;カーネルスコープ3.10 / 4.4 / 4.19。 技術的な背景スコープには、モジュールの概念、関数、構成、トラブルシューティングが含まれています。 この入力に英語PDFはありません。 すべての4つの言語は中国のソースから完全に派生し、元の技術的な図を現在のところ使用します。 ArmSoMプラットフォーム参照のみ:実際のボードPMIC、SoC、SDK/BSP、カーネル、電源ツリー、バッテリー仕様を確認してください。 ハードウェアテストやブランケットボードサポートのクレームはありません。

> コード、パラメータ、ログはメーカーの例ではなくArmSoM測定です。 電力、充電電流、電圧または熱的変化は、電力損失、損傷、またはバッテリーの危険を引き起こす可能性があります。 異常な例を適用せず、通常の使用で熱保護を無効にしないでください。 ソースの矛盾は、定数を推測することなく保持されます。 この記事では、編集ノートを参照してください。 ソースHDIM5Vのスペル、0.737.5ステップ、RK808のシャットリファレンスダウンとramp-delay値は保留値が保留中の検証値です。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . 基本情報 {#1-basics}

### 1.1 概要 {#11-overview}

RK818は高性能のPMIC統合4の高現在のDCDCDCs、1の高現在のBOOST、9 LDO、1 SWITCHの1 HDIM5Vの出力(ソースの綴り)、1つのOTTの出力、1つのRTCの調節可能なシーケンシング、切換えの充満、理性的なパワーパス管理およびcoulombのカウンターです。システム供給は一般にDCDCかLDOです;それらの特徴は(細部のためのconsultの付加的な材料)続きます。

1. DCDC: 大きい入出力電圧相違で有効、しかし比較的高いさざ波および費用を使って; 従って大きい電圧低下および高現在の負荷のために使用される。 2 つの共通モードはよいさざ波/transient 応答のが、効率を下げる、および PFM のより高い効率のがより弱い負荷機能の PWM です。

2. LDO: 大きい入出力電圧相違の低い効率、しかし安価。システムを最大限に活用して下さい転換の効率を改善するために: 1.1V LDO の出力のために、その入力は VCCIO_3.3V DCDC によって供給することができます。回路が許可するところ、LDO の入力を DCDC の出力に、考慮にパワーアップのシーケンスを取るために接続して下さい。

### 1.2 関数 {#12-functions}

ユーザの視点から、RK818 関数は 4 つの部分として記述されます:

1. 規制:個々のDCDCDCおよびLDOの供給の状態を制御します。

2. rtc: 時計保管、タイミングおよび関連機能を提供します。

3. clk: 32.768KHZクロック出力; 一つは、常にオンで制御できません。一方、ソフトウェア制御です。

4. 充電および燃料ゲージ機能については、こちらでは詳しくありません。Rockchip_RK818_RK816_Developer_Guide_Fuel_Gauge_CNを参照してください。

### 1.3 ピン機能 {#13-pin-functions}

![中国語PDFオリジナル・p5](/docs/rockchip-rk818-pmic/assets/cn-p005-figure-01.webp)

*中国語-PDF オリジナル・p5*

下記の説明でSLEEPとINTピンに特に注意を払ってください。

![中国語PDFオリジナル・p5](/docs/rockchip-rk818-pmic/assets/cn-p005-figure-02.webp)

*中国語-PDF オリジナル・p5*

![中国語PDFオリジナル・p6](/docs/rockchip-rk818-pmic/assets/cn-p006-figure-01.webp)

*中国語-PDF オリジナル・p6*

![中国語PDFオリジナル・p6](/docs/rockchip-rk818-pmic/assets/cn-p006-figure-02.webp)

*中国語-PDF オリジナル・p6*

![中国語PDFオリジナル・p7](/docs/rockchip-rk818-pmic/assets/cn-p007-figure-01.webp)

*中国語-PDF オリジナル・p7*

上記元のテーブルの編集可能転写。

| ピン番号。 | 名前 | 説明 |
| --- | --- | --- |
| 1 | INT | 中断された要求、活動的な低い |
| 2 | SLEEP | 入力スイッチング睡眠/睡眠状態 |
| 3 | H_5V | HDMI用5v供給出力 |
| 4 | GND5 | パワーグラウンド |
| 5 | SW5 | スイッチ出力 |
| 6,7 | BOOST | BOOST の出力 |
| 8,9 | USB | USBからの入力 |
| 10 | MIDU | USB供給の中間ポイント |
| 11,12 | SW6 | スイッチ出力 |
| 13 | GND6 | パワーグラウンド |
| 14 | VLDO1 | LDO1出力 |
| 15 | VCC6 | LDOの電源 |
| 16 | VLDO2 | LDO2出力 |
| 17 | XIN | 32.768KHz水晶発振器の入力 |
| 18 | XOUT | 32.768KHz水晶発振器の出力 |
| 19 | BOOT0 | ブートシーケンス選択低ビット |
| 20 | BOOT1 | ブートシーケンス選択ハイビット |
| 21 | PWRON | 電源オン/オフ機能、アクティブロー、供給する内部100Kプルアップ |
| 22 | VCC3 | DCDC3の電源 |
| 23 | SW3 | DCDC3スイッチ出力 |
| 24 | GND3 | パワーグラウンド |
| 25 | VFB3 | DCDC3の出力フィードバックの電圧 |
| 26 | VFB2 | DCDC2の出力フィードバックの電圧 |
| 27 | GND2 | パワーグラウンド |
| 28,29 | SW2 | DCDC2スイッチ出力 |
| 30 | VCC2 | DCDC2の電源 |
| 31 | CLK32K1 | 32.768Kクロック1出力、オープンドレイン |
| 32 | CLK32K2 | 32.768Kクロック2出力、オープンドレイン |
| 33 | VDDIO | IOの電源 |
| 34 | NRESPWON | パワーオン後のリセット、アクティブロー |
| 35 | SCL | I2Cクロック入力 |
| 36 | SDA | I2Cデータ入力/出力 |
| 37 | VPP | 試験供給、適用で浮遊 |
| 38 | VFB1 | DCDC1の出力フィードバックの電圧 |
| 39 | VCC1 | DCDC1の電源 |
| 40,41 | SW1 | DCDC1スイッチ出力 |
| 42,43 | GND1 | パワーグラウンド |
| 44 | VLDO7 | LDO7出力 |
| 45 | VCC7 | LDOの電源 |
| 46 | VLDO5 | LDO5出力 |
| 47 | VLDO3 | LDO3出力 |
| 48 | VLDO4 | LDO4出力 |
| 49 | VLDO6 | LDO6出力 |
| 50 | VCC8 | SWITCHの電源 |
| 51 | VLDO8 | LDO8出力 |
| 52 | VLDO9 | LDO9出力 |
| 53 | VCC9 | LDOの電源 |
| 54 | VSWOUT | スイッチ出力 |
| 55 | VREF | 内部の参照の電圧 |
| 56 | REFGND | 参照の地面 |
| 57 | SNSN | バッテリー充電/放電電流-密負ターミナル |
| 58 | SNSP | バッテリー充電/放電電流-密正ターミナル |
| 59,60 | BAT | 電池の肯定的なターミナル |
| 61,62 | SYS | システム負荷および電池の充満のためのDC-DCの調整装置出力 |
| 63 | VCC4 | DCDC4の電源 |
| 64 | SW4 | DCDC4スイッチ出力 |
| 65 | VFB4 | DCDC4の出力フィードバックの電圧 |
| 66 | GND4 | パワーグラウンド |
| 67 | TS1 | Thermistor1入力; サーミスターを地面に、通常電池のパックで接続して下さい |
| 68 | TS2 | 地面にThermistor2入力。制御ビットがADCを選ぶとき内部ADCのアナログ入力はある場合もあります |
| 露出パッド | 博覧会の地面 | 熱・電気的強化のために地面に接続しなければならない |

### 1.4 重要な概念 {#14-important-concepts}

I2C 7ビット スレーブアドレス: 0x1c. PMIC は 3 つのオペレーティング モードがあります。.

1. PMICの正常なモード:正常なシステム操作の間にPMICは正常なモードであり、pmic_sleepは低いです。

2. PMICスリープモードは、システム停止中にPMIC消費を削減します。製品要件に応じて、一部のレール電圧が低下または無効に出力されます。スタンドバイAPでは、I2Cを超える睡眠としてpmic_sleepを設定し、眠りに入るように上昇させます。 SoCがウェイクすると、pmic_sleepは低速でPMIC出口が眠ります。

3. PMIC の操業停止モード: 操業停止の間に、PMIC はシステムを電源遮断します。 AP は I2C の上の pmic_sleep のための操業停止を選び、そして pmic_sleep を上げます。

**pmic_sleep:** 通常は通常のモードで低い;それを選ぶか、または操業停止。

**pmic_int:**通常高い、割込み時に低い運転;処理されるまで低いまま。

**pmic_pwron:** ハードウェア電源キーは、ここで接続する必要があります。このピンを介してプレス/リリースをドライバーが検出します。

** DCDC モード:** PWM (力 PWM)および PFM、自動切換えの動的。 PMIC は PWM および AUTO PWM/PFM を支えます。 自動は有効ですが、より悪いさざ波/一時的な応答があります。 動く間安定性の使用 PWM のために中断される間、AUTO PWM/PFM に転換します。

**DCDC3の電圧:**はレジスタによって変更できません;外的なディバイダーの抵抗器はそれを設定します。別の電圧のための外的なハードウェアを変えて下さい。Rockchipは一般にVCC_DDRのためにそれを使用します。

** DCDC/LDO のランタイム電圧範囲:**

1. 連続的なDCDCDC電圧範囲:

1. 連続的なDCDCDC電圧範囲:

| 電圧範囲(V) | ステップ(mV) | 電圧設定(V) |
| --- | --- | --- |
| 0.7125 ~ 1.45 | 12.5 | 0.7125、0.725、0.737.5、 ......、1.45 |
| 1.8 ~ 3.3 | 100 | 1.8、1.9、2.0、2.2....、3.3 |

2. 連続的な LDO の電圧:

| 電圧範囲(V) | ステップ(mV) | 電圧設定(V) |
| --- | --- | --- |
| 0.8 ~ 3.4 | 100 | 0.8、0.9、1.0、1.1、1.2、 ...... 3.4 |

### 1.5 電源オン条件とシーケンス {#15-power-on-conditions-and-sequence}

1. 電源オン条件: PMIC の次の力のいずれか:

- 低いから高いへのENの転移。
- ENは高く、RTC警報割込みは起こります。
- ENは高く、PWRONのキーを押します。

2. 電源シーケンシング: SoCプラットフォームは異なるレールシーケンスを要求できます。 現在のシーケンスは以下に示されています。 特定のデータシートの最新の適用データシートを参照してください。

![中国語PDFオリジナル・p9](/assets/localized/figures/en/5b5b2b2721a244f0ec48.webp)

*中国語-PDF オリジナル・p9*

![中国語PDFオリジナル・p9](/docs/rockchip-rk818-pmic/assets/cn-p009-figure-02.webp)

*中国語-PDF オリジナル・p9*


APマッピング: BOOT11 = RK3188/RK3168/RK3188M/RK3168M/RK3028A/RK3028/RK2928; BOOT10 = 部分的な OTP () BUCK1–4, LDO3/LDO4/LDO5/LDO7); BOOT01 = RK3066; BOOT00 RK818-1 = RK3288/RK3368; BOOT00 RK818 -2 = S-Product.

| レール | BOOT11の電圧 | BOOT11 シーケンス | BOOT10の電圧 | BOOT10 シーケンス | BOOT01の電圧 | BOOT01 シーケンス | BOOT00 RK818-1の電圧 | BOOT00 RK818-1の配列 | BOOT00 RK818-2の電圧 | BOOT00 RK818-2シーケンス |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BUCK1 | 1.1V | 3 | OTP | OTP | 1.2V | 3 | 1.1V | 3 | 1.0V | 12 |
| BUCK2 | 1.1V | 1 | OTP | OTP | 1.2V | 1 | 1.1V | 1 | 1.0V | 12 |
| BUCK3 | x | 4 | x | OTP | x | 4 | X | 3 | X | 13 |
| BUCK4 | 3.0V | 1 | OTP | OTP | 3.0V | 1 | 3.3V | 4 | 3.3V | 14 |
| LDO1 | 3.3V | x | 3.3V | x | 3.3V | x | 3.3V | x | 1.8V | 11 |
| LDO2 | 3.0V | x | 3V | x | 3.0V | x | 3.0V | x | X | X |
| LDO3 | 1.1V | 1 | OTP | OTP | 1.1V | 1 | 1.1V | x | 1.8V | 15 |
| LDO4 | 2.5V | 2 | OTP | OTP | 2.5V | 2 | 2.5V | x | 1.8V | 1 |
| LDO5 | 3V | 1 | OTP | OTP | 3.0V | 2 | 1.8V | 4 | 1.8V | 11 |
| LDO6 | 1.2V | x | 1.2V | x | 1.1V | x | 1.1V | x | X | X |
| LDO7 | 1.8V | 2 | OTP | OTP | 1.8V | 2 | 1.8V | 3 | 1.1V | 15 |
| LDO8 | 1.8V | x | 1.8V | x | 1.8V | x | 1.8V | x | 3.0V | 14 |
| LDO9 | 3.0V | 4 | 3.0V | 5 | 3.0V | 4 | 3.3V | 10 | 1.8V | 15 |
| SWITCH | x | x | x | x | x | x | x | 10 | x | x |
| OTG | 5V | x | 5V | x | 5V | x | 5V | x | 5V | x |
| HDMI_5V | 5V | x | 5V | x | 5V | x | 5V | x | 5V | x |

## 2. . 設定 {#2-configuration}

### 2.1 ドライバーとメニュー設定 {#21-drivers-and-menuconfig}

Kernel 3.10の設定 — RK818ドライバファイル:

```text
drivers/mfd/rk818.c
drivers/mfd/rk818-irq.c
drivers/rtc/rtc-rk818.c
drivers/power/rk818-battery.c
```

参照 RK818 DTS ファイル:

```text
arch/arm/boot/dts/rk818.dtsi
arch/arm64/boot/dts/rk3368-p9_818.dts
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK818
CONFIG_RTC_RK818
CONFIG_BATTERY_RK818
```

Kernel 4.4の設定。RK818ドライバファイル:

```text
drivers/mfd/rk808.c
drivers/rtc/rtc-rk808.c
drivers/regulator/rk808-regulator.c
drivers/clk/clk-rk808.c
drivers/power/rk818_charger.c
drivers/power/rk818_battery.c
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_REGULATOR_RK808
CONFIG_BATTERY_RK818
CONFIG_CHARGER_RK818
CONFIG_COMMON_CLK_RK808
```

Kernel 4.19の設定。RK818ドライバファイル:

```text
drivers/mfd/rk808.c
drivers/rtc/rtc-rk808.c
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
drivers/power/supply/rk818_battery.c
drivers/power/supply/rk818_charger.c
```

対応するメニュー設定のシンボル:

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_REGULATOR_RK808
CONFIG_BATTERY_RK818
CONFIG_CHARGER_RK818
CONFIG_COMMON_CLK_RK808
```

### 2.2 DTSの設定 {#22-dts-configuration}

Kernel 3.10 DTSの設定には、I2Cの添付ファイル、メインプロパティ、レギュレータ、RTC、パワーオフが含まれます。

```text
&i2c1 {
    rk818: rk818@1c {
        reg = <0x1c>;
        status = "okay";
    };
};

/include/ "../../../arm/boot/dts/rk818.dtsi"
&rk818 {
    gpios =<&gpio0 GPIO_A1 GPIO_ACTIVE_HIGH>,<&gpio0 GPIO_A0 GPIO_ACTIVE_LOW>;
    rk818,system-power-controller;
    pinctrl-names = "default";
    pinctrl-0 = <&gpio0_c1>;

    regulators {
        rk818_dcdc1_reg: regulator@0{
            regulator-name= "vdd_arm";/*vcc arm*/
            regulator-min-microvolt = <700000>;/*<725000>;*/
            regulator-max-microvolt = <1500000>;
            regulator-initial-mode = <0x2>;
            regulator-initial-state = <3>;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-disabled;
                regulator-state-uv =<900000>;
            };
        };

        rk818_dcdc2_reg: regulator@1 {
            regulator-name= "vdd_logic";/*vcc gpu*/
            regulator-min-microvolt = <700000>;
            regulator-max-microvolt = <1200000>;
            regulator-initial-mode = <0x2>;
            regulator-initial-state = <3>;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-enabled;
                regulator-state-uv = <1200000>;
            };
        };
        rk818_dcdc3_reg: regulator@2 {
                    .............
        };
        .................................
    };
};
```

1. I2C 添付ファイル: 適切な i2c ノードの下に完全な RK818 ノードを配置し、`status = "okay";` を設定します。

2. 主な特性 — 以下を変更しません。

`rk818,system-power-controller`は、RK818システム電源オフ管理を宣言します。

構成可能:gpiosはpmic_intを最初に指定し、pmic_sleep秒。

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

5. 電源: ソースは、RK808ドライバがシャットダウンを遮断し、PMIC出力を無効にするためにI2Cを書きます。 rk818_shutdownは、RTCの割込みを無効化するなどの、準備のアクションのためのsyscoreシャットダウンとして登録されています。

```text
static void rk818_shutdown(void)
{
    int ret;
    struct rk818 *rk818 = g_rk818;

    pr_info("%s\n", __func__);
    ret = rk818_set_bits(rk818, RK818_INT_STS_MSK_REG1,(0x3<<5),(0x3<<5));
//close rtc int when power off
    ret = rk818_clear_bits(rk818, RK818_RTC_INT_REG,(0x3<<2)); //close rtc int when power off
    /*disable otg_en*/
    ret = rk818_clear_bits(rk818, RK818_DCDC_EN_REG, (0x1<<7));

    mutex_lock(&rk818->io_lock);
    mdelay(100);
}

static struct syscore_ops rk818_syscore_ops = {
    .shutdown = rk818_shutdown,
};
```

rk808_device_shutdownは実際のI2Cの書き込みを実行して、PMIC出力をOFFにします。

```text
void rk818_device_shutdown(void)
{
    int ret, i;
    u8 reg = 0;
    struct rk818 *rk818 = g_rk818;

    for (i = 0; i < 10; i++) {
        pr_info("%s\n", __func__);
        ret = rk818_i2c_read(rk818, RK818_DEVCTRL_REG, 1, &reg);
        if (ret < 0)
            continue;
        ret = rk818_i2c_write(rk818, RK818_DEVCTRL_REG, 1,
                     (reg | (0x1 << 0)));
        if (ret < 0) {
            pr_err("rk818 power off error!\n");
            continue;
        }
    }
    while(1) wfi();
}
EXPORT_SYMBOL_GPL(rk818_device_shutdown);
```

カーネル4.4 DTSには、I2Cの添付ファイル、メインプロパティ、RTC、クランク、レギュレータ、充電器、バッテリーが含まれています。

```text
&i2c1 {
    status = "okay";
    rk818: pmic@1c {
        compatible = "rockchip,rk818";
        reg = <0x1c>;
        status = "okay";

        clock-output-names = "rk818-clkout1", "wifibt_32kin";
        interrupt-parent = <&gpio0>;
        interrupts = <1 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pmic_int_l>;
        rockchip,system-power-controller;
        wakeup-source;
        #clock-cells = <1>;

        vcc1-supply = <&vcc_sys>;
        vcc2-supply = <&vcc_sys>;
        vcc3-supply = <&vcc_sys>;
        vcc4-supply = <&vcc_sys>;
        vcc6-supply = <&vcc_sys>;
        vcc7-supply = <&vcc_sys>;
        vcc8-supply = <&vcc_sys>;
        vcc9-supply = <&vcc_io>;

        regulators {
            vdd_logic: DCDC_REG1 {
                regulator-name = "vdd_logic";
                regulator-always-on;
                regulator-boot-on;
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1450000>;
                regulator-ramp-delay = <6001>;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1000000>;
                };
            };

            vdd_gpu: DCDC_REG2 {
                regulator-name = "vdd_gpu";
                regulator-always-on;
                regulator-boot-on;
                regulator-min-microvolt = <800000>;
                regulator-max-microvolt = <1250000>;
                regulator-ramp-delay = <6001>;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1000000>;
                };
            };
            vcc_ddr: RK818_DCDC3@2 {
                .................
            };
            .............................
        };
    };
};
```

1. i2c 添付ファイル: 対応する i2c ノードの RK818 ノードをフル配置し、`status = "okay";` を設定します。

2. 主な特性 — 以下を変更しません。

```text
compatible = "rockchip,rk818";
reg = <0x1c>;
rockchip,system-power-controller;
wakeup-source;
#clock-cells = <1>;
```

ピンクセルルールに従って設定可能:

- 割込み親:pmic_intを所有するGPIOのコントローラー。
- 中断: そのコントローラーのpmic_intのピン索引そして極性。
- pinctrl-name: 変更しない; "default" として固定される。
- pinctrl-0: ピンクリップで定義されている pmic_int ピン参照。

3. rtc: メニュー設定で選択しても必要がない場合は、DTS の rtc ノードを追加し、`status = "disabled"` を明示的にセットします。 ドライバは有効になりません。 ブート時のエラーログはこの場合に無視できます。 有効にするには、ノードを削除するか、`status = "okay"` を設定します。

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

5. パワーオフ

Kernel 4.4は、RTCの割込みや特別なレジスタの設定など、事前の操作を行うpm_power_off_prepareを使用します。登録されたsyscoreのシャットダウンは、実際のPMICパワーオフを実行します。

6. clk: 以下のように、RK818クロックを使用してノードを参照します。

`clocks = <&rk818 1>;`

ファースト引数: &rk818, 固定。第二引数:クロックインデックス、0または1のみ; 0 = rk818-clkout1、1 = rk818-clkout2。

カーネル 4.19 DTS の設定

カーネル4.4 DTS の設定を参照してください。違い: カーネル 4.19 は gpio の子ノードを必要としませんが、他のモジュールは RK818 ピンを `gpios = <&rk818 0 GPIO_ACTIVE_LOW>;` で参照します。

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

PMIC ドライバーロジックは比較的単純です。最終レジスタ設定は中央です。一般的なデバッグ方法は、RK818 の登録を `/sys/rk818/rk818_test` 経由で検査することです。

読む: `echo r [addr] > /sys/rk818/rk818_test`

執筆: `echo w [addr] [value] > /sys/rk818/rk818_test`

### 3.2 4.4 カーネル {#32-44-kernel}

コマンドの形式はカーネル3.10から変更されません。パスが異なるだけです。カーネル4.4は`/sys/rk8xx/rk8xx_dbg`を使用します。

### 3.3 4.19 カーネル {#33-419-kernel}

カーネル4.4コマンドを参照してください。

{% endraw %}
