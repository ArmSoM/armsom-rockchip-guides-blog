---
title: Rockchip RK805 PMIC開発者ガイド:パワー、DTSおよびデバッギング
description: 'Rockchip RK805 PMIC開発者ガイド: Power, DTS, Debugging — V1.1.1'
excerpt: 'Rockchip RK805 PMIC開発者ガイド: Power, DTS, Debugging — V1.1.1'
translation_key: 118-rockchip-rk805-pmic
slug: 118-rockchip-rk805-pmic
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK805
- PMIC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

ソース RK-KF-YF-127 V1.1.1、RK805、Linux 3.10 / 4.4 / 4.19。 PMICのサブモジュール、コンセプト、機能、DTSおよび問題診断をカバーします。 プラットフォーム参照のみ:ArmSoMボードのPMIC、SoC、SDK/BSP、カーネル、供給および配線を確認します。 いいえArmSoMハードウェア検証。 中国ソースのみが利用可能です。 すべての4つの言語は、任意の英語版を含む元の数字を使用します。 組み込みのPDFファイルはありません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

<!-- cn PDF p.4 -->

## 1. . 基本情報 {#1-basics}

<!-- cn PDF p.4 -->

### 1.1 概要 {#11-overview}

<!-- cn PDF p.4 -->

RK805は高性能のPMIC統合4の高現在のDCDCDCs、3 LDO、1 RTCおよび調節可能な電源オンのシーケンシングです。システム供給は一般にDCDCかLDOです;彼らの特徴は従います(別の参照を合わせる)。

<!-- cn PDF p.4 -->

1. DCDC: 大きい入出力電圧相違の高性能、しかし高いさざ波および費用;大きい電圧相違および高現在の負荷のために適した。PWMによいさざ波の一時的な応答がしかし効率を下げるあります;PFMは有効なが限られた負荷機能があります。

<!-- cn PDF p.4 -->

2. LDO: 大きい電圧相違および安価の低い効率。例えば、1.1V LDOの出力は効率を改善するためにVCCIO_3.3V DCDCから供給することができます。回路が許可するところ、DCDCの出力からのLDOに動力を与えられたsequencingを考慮に入れます。

<!-- cn PDF p.4 -->

### 1.2 関数 {#12-functions}

<!-- cn PDF p.4 -->

RK805 は 4 つの部分に分けることができます:

<!-- cn PDF p.4 -->

1. 調整装置:各DCDCDC/LDOの電力状態を制御して下さい。

<!-- cn PDF p.4 -->

2. RTC:時計の時計の時計の保管とタイマー。

<!-- cn PDF p.4 -->

3. GPIO: out1 と out2 はプッシュプル出力ピンで、通常の GPIO として使用可能ですが、出力のみです。

<!-- cn PDF p.4 -->

4. Pwrkey:AP GPIOを保存し、電源ボタンプレス/リリースを検出します。

<!-- cn PDF p.5 -->

### 1.3 破片ピン機能 {#13-chip-pin-functions}

<!-- cn PDF p.5 -->

![中国語PDFからオリジナルフィギュア - p.5](/docs/rockchip-rk805-pmic/assets/cn-p005-figure-01.webp)

*中国PDFのオリジナル図 — p.5*

<!-- cn PDF p.5 -->

以下にSLEEPとINTに特に注意を払ってください。

<!-- cn PDF p.5 -->

![中国語PDFからオリジナルフィギュア - p.5](/docs/rockchip-rk805-pmic/assets/cn-p005-figure-02.webp)

*中国PDFのオリジナル図 — p.5*

<!-- cn PDF p.6 -->

![中国語PDFからオリジナルフィギュア - p.6](/docs/rockchip-rk805-pmic/assets/cn-p006-figure-01.webp)

*中国PDFのオリジナル図 — p.6*

<!-- cn PDF p.6 -->

ピン定義(上の図から行ずつ渡る; ソース名とI/Oマーカーを保持)

| ピン番号。 | ピン名 | 説明 |
| --- | --- | --- |
| 1 | EN | 電源オン/オフは、有効で高く、内部800kの操業停止を地面に有効にします |
| 2 | SLEEP | 睡眠モード制御入力 |
| 3 | LDO1 | LDO1出力 |
| 4 | VCC5 | LDO1/2の電源 |
| 5 | LDO2 | LDO2出力 |
| 6 | INT | 中断された要求ピン、開いた下水管 |
| 7 | SCL | I2Cクロック入力 |
| 8 | SDA | I2Cデータ入力と出力 |
| 9 | RESETB | 電源の後にピンをリセットし、アクティブにロー |
| 10 | FB2 | バック2の出力フィードバック電圧 |
| 11 | SW2 | バック2のノードを切り替える |
| 12 | VCC2 | バック2の電源 |
| 13 | VCC1 | バック1の電源 |
| 14 | SW1 | バック1のノードを切り替える |
| 15 | FB1 | バック1の出力フィードバック電圧 |
| 16 | OUT1 | 一般デジタル出力ピン1、CMOS出力、高レベルはVFB4です |
| 17 | OUT2 | 一般デジタル出力ピン2、CMOS出力、高レベルはVFB4です |
| 18 | XIN | 32.768KHz水晶発振器の入力 |
| 19 | XOUT | 32.768KHz水晶発振器の出力 |
| 20 | VREF | 内部の参照の電圧 |
| 21 | REFGND | 参照の地面 |
| 22 | VCCA | コントローラーの電源 |
| 23 | VCC6 | LDO3の電源 |
| 24 | LDO3 | LDO3出力 |
| 25 | CLK32K | 32.768KHzクロック出力、オープンドレイン |
| 26 | FB4 | バック4の出力フィードバック電圧 |
| 27 | SW4 | バック4のノードを切り替える |
| 28 | VCC4 | バック4の電源 |
| 29 | VCC3 | バック3の電源 |
| 30 | SW3 | バック3のノードを切り替える |
| 31 | FB3 | バック3の出力フィードバック電圧 |
| 32 | PWRON | 主入力、活動的な低い、VCCAへの内部17kのプルアップの力 |
| 露出パッド | 博覧会の地面 | グラウンド |

### 1.4 重要な概念 {#14-important-concepts}

<!-- cn PDF p.6 -->

I2C 7ビット スレーブアドレス: 0x18. PMIC には 3 つの動作モードがあります。

<!-- cn PDF p.6 -->

1. ノーマルモード:通常のシステム動作中に PMIC は通常のモードであり、 pmic_sleep は低くなります。

<!-- cn PDF p.6 -->

2. スリープモード: スタンバイ電力を最小限にするために、PMICは、選択した出力電圧を下げたり、製品のニーズに応じて出力をオフにする独自の消費を減らします。APは、I2Cを介して眠りのためにpmic_sleepを設定し、スリープに入るように上昇させます。 SoCのウェイクアップでは、低速およびPMIC出口の睡眠を返します。

<!-- cn PDF p.6 -->

3. 停止モード:APはI2Cによるシャットダウン用にpmic_sleepを設定し、システム全体に電力を供給します。

- pmic_sleep:低い平均正常な操作;高いは睡眠か操業停止を選びます。
- pmic_int:通常、高低域の割込みと処理されるまで低いまま。
- out1/out2:プッシュプル一般的なGPIO出力のみ。
- pmic_pwron:電源ボタンを接続して下さい;ドライバーは出版物/解放を検出します。
- DCDCはPWM(PWM)、PFM、AUTOの切替をそれぞれ対応しています。AUTOは効率的ですが、不十分な波動応答が欠きます。安定性のために、ランタイムはPWMを使用し、睡眠はAUTO PWM/PFMを使用します。
- DCDC3の電圧調節:

<!-- cn PDF p.7 -->

DCDC3の電圧は、外部ディバイダー抵抗器を介してのみ、レジスタを介して変更することはできません。 必要に応じて、周辺機器を変更します。 Rockchipは、通常、VCC_DDRのためにそれを使用します。 ランタイムDC / LDO調整範囲続きます。

<!-- cn PDF p.7 -->

1. DCDC電圧範囲は不連続です:

<!-- cn PDF p.7 -->

| 電圧範囲(V) | ステップ(mV) | 値(V) |
| --- | --- | --- |
| 0.7125 ~ 1.45 | 12.5 | 0.7125、0.725、0.737.5、 ......、1.45 |
| 1.8 ~ 2.2 | 200 | 1.8、 2.0、2.2 |
| 2.3 | なし | 2.3 |

<!-- cn PDF p.7 -->

2. LDOの電圧範囲は連続的なです:

<!-- cn PDF p.7 -->

| 電圧範囲(V) | ステップ(mV) | 値(V) |
| --- | --- | --- |
| 0.8 ~ 3.4 | 100 | 0.8、 0.9、1.0、1.1、 1.2、 ...... 3.4 |

<!-- cn PDF p.7 -->

### 1.5 電源オン条件とシーケンス {#15-power-on-conditions-and-sequence}

<!-- cn PDF p.7 -->

1. 電源オン: 任意の条件の接尾: EN は、低から高に変化します。 EN は、高と RTC 警報割込みが発生します。 EN は、高と PWRON が押下されます。

<!-- cn PDF p.7 -->

2. SoCプラットフォームは、異なる供給シーケンスを必要とする場合があります。以下の利用可能なシーケンスについては、最新のデータシートを参照してください。

<!-- cn PDF p.7 -->

![中国語PDFからオリジナルフィギュア - p.7](/docs/rockchip-rk805-pmic/assets/cn-p007-figure-01.webp)

*中国PDFのオリジナル図 — p.7*

<!-- cn PDF p.8 -->

ソーステーブルの編集可能な転写 4-1: RK805-0 AP=Null、BOOT(OTP)=0; RK805-1 AP=RK3228、BOOT(OTP)=1; RK805-2 AP=RK1108、BOOT(OTP)=1。

| 出力 | 電圧範囲(ステップ) | 最高の流れ | RK805-0の電圧/順序 | RK805-1の電圧/順序 | RK805-2の電圧/順序 |
| --- | --- | --- | --- | --- | --- |
| BUCK1 | 0.7125V–1.45V (12.5mV) / 1.8V / 2V / 2.2V / 2.3V | 2.5A | 1.0V / 2 | 1.1V / 2 | 1.0V / 2 |
| BUCK2 | 0.7125V–1.45V (12.5mV) / 1.8V / 2V / 2.2V / 2.3V | 2.5A | 1.0V / 2 | 1.1V / 2 | 1.0V / X |
| BUCK3 | 外部抵抗器で設定 | 1.5A | X / 3 | X / 3 | X / 3 |
| BUCK4 | 0.8V–3.5V (0.1V) | 1.5A | 3.3V / 5 | 3.3V / 5 | 3.3V / 5 |
| LDO1 | 0.8V–3.4V (0.1V) | 300mA | 1.0V / 1 | 1.8V / 4 | 1.0V / 1 |
| LDO2 | 0.8V–3.4V (0.1V) | 300mA | 1.8V / 4 | 1.8V / 4 | 1.8V / 4 |
| LDO3 | 0.8V–3.4V (0.1V) | 100mA | 1.0V / 1 | 1.0V / 1 | 1.0V / 1 |
| RESETB |  |  | X / 8 | X / 10 | X / 10 |

## 2. . 設定 {#2-configuration}

<!-- cn PDF p.8 -->

### 2.1 ドライバーとメニュー設定 {#21-driver-and-menuconfig}

<!-- cn PDF p.8 -->

Kernel 3.10の設定。RK805はRK816のドライバーを再使用します:

<!-- cn PDF p.8 -->

```text
drivers/mfd/rk816.c
drivers/input/misc/rk816-pwrkey.c
drivers/rtc/rtc-rk816.c
drivers/gpio/gpio-rk816.c
drivers/regulator/rk816-regulator.c
```

<!-- cn PDF p.8 -->

対応メニュー設定オプション:

<!-- cn PDF p.8 -->

```text
CONFIG_MFD_RK816
CONFIG_GPIO_RK816
CONFIG_RTC_RK816
CONFIG_REGULATOR_RK816
CONFIG_INPUT_RK816_PWRKEY
```

<!-- cn PDF p.8 -->

Kernel 4.4の設定。RK805ドライバファイル:

<!-- cn PDF p.8 -->

```text
drivers/mfd/rk808.c
drivers/input/misc/rk8xx-pwrkey.c
drivers/rtc/rtc-rk808.c
drivers/gpio/gpio-rk8xx.c
drivers/regulator/rk818-regulator.c
drivers/clk/clk-rk808.c
```

<!-- cn PDF p.8 -->

対応メニュー設定オプション:

<!-- cn PDF p.8 -->

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_GPIO_RK8XX
CONFIG_REGULATOR_RK818
CONFIG_INPUT_RK8XX_PWRKEY
CONFIG_COMMON_CLK_RK808
```

<!-- cn PDF p.8 -->

Kernel 4.19の設定。RK805ドライバファイル:

<!-- cn PDF p.9 -->

```text
drivers/mfd/rk808.c
drivers/input/misc/rk805-pwrkey.c       // 跟4.4内核不同
drivers/rtc/rtc-rk808.c
drivers/pinctrl/pinctrl-rk805.c         // 跟4.4内核不同
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
```

<!-- cn PDF p.9 -->

対応メニュー設定オプション:

<!-- cn PDF p.9 -->

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_PINCTRL_RK805
CONFIG_REGULATOR_RK808
CONFIG_INPUT_RK805_PWRKEY
CONFIG_COMMON_CLK_RK808
```

<!-- cn PDF p.9 -->

### 2.2 DTSの設定 {#22-dts-configuration}

<!-- cn PDF p.9 -->

Kernel 3.10 DTSには、I2Cの添付ファイル、メインノード、レギュレータ、rtc、パワーオフが含まれます。

<!-- cn PDF p.9 -->

```text
&i2c1 {
    rk805: rk805@18 {
        reg = <0x18>;
        status = "okay";
    };
};

#include "../../../arm/boot/dts/rk805.dtsi"
&rk805 {
    gpios = <&gpio2 GPIO_A6 GPIO_ACTIVE_HIGH>, <&gpio2 GPIO_D2 GPIO_ACTIVE_LOW>;
    rk805,system-power-controller;
    gpio-controller;
    #gpio-cells = <2>;

    rtc {
        status = "disabled";
    };

    regulators {
        rk805_dcdc1_reg: regulator@0 {
            regulator-name = "vdd_logic";
            regulator-min-microvolt = <700000>;
            regulator-max-microvolt = <1500000>;
            regulator-initial-mode = <0x1>;
            regulator-initial-state = <3>;
            regulator-boot-on;
            regulator-always-on;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-enabled;
                regulator-state-uv = <1000000>;
            };
        };
        rk805_dcdc2_reg: regulator@1 {
                    .............
        };
        rk805_dcdc3_reg: regulator@2 {
                    .............
        };
        .................................
    };
};
```

<!-- cn PDF p.10 -->

1. I2Cノードの下の完全な rk805 ノードにアタッチし、ステータス = "okay" を設定します。

<!-- cn PDF p.10 -->

2. メインノード: 以下は変更されてはならない。

<!-- cn PDF p.10 -->

```text
rk805,system-power-controller：声明RK805具备管理系统下电的功能；
gpio-controller：声明RK805具有GPIO的功能；
#gpio-cells：使⽤者引⽤RK805的GPIO时需要指定的参数个数;
```

<!-- cn PDF p.10 -->

RK805 GPIO の使用 gpios = <&rk805 0 GPIO_ACTIVE_LOW> を参照するため。パラメーター 1 は固定 &rk805; パラメータ 2 は 0 (out1) または 1 (out2) です。パラメーター 3 は極性です。メインノードの編集可能な gpios は、pmic_int を最初に指定し、 pmic_sleep 秒。

<!-- cn PDF p.10 -->

3. レギュレータ特性:

- 規制名:供給名、回路図に優先的にマッチング;regulator_getによって一致。
- 調整装置min-microvolt/調整装置最高マイクロボルト:最低/最高のランタイム電圧。
- 調整器初期モード: 実行時間 DCDC モード、通常 1; 1 力 pwm、2 自動 pwm/pfm。
- 調整機能:DCDCDCモードをスリープし、通常2。同じ値。
- 規制初期状態: モードを中断し、3つでなければなりません。
- 規制-boot-on: 登録時に有効
- 規制当局-always-on:禁止ランタイムシャットダウンと登録を有効にします。
- 規制当局対応: 睡眠中に電源をオンにします。 規制当局が無効に置き換えてオフにします。
- 調整装置-state-uv:睡眠が力を切り取らないときスタンバイの電圧。

<!-- cn PDF p.11 -->

規制-min-microvolt と調整装置-max-microvolt が等しい場合、登録は電圧を自動的にセットし、供給を有効にします。 規制当局-boot-on またはレギュレータ-always-on も自動で有効になります: 等しい限界は指定された電圧を設定します。 不等しい制限は PMIC ハードウェアのデフォルト電源オン電圧を保持します。

<!-- cn PDF p.11 -->

4. RTC: たとえば、ボックス製品でRTCを無効にするには、ノードを追加し、明示的にステータス = "disabled" を設定してください。 有効にするには、RTCノード全体を削除するか、ステータス = "okay" を設定します。

<!-- cn PDF p.11 -->

5. パワーオフ

<!-- cn PDF p.11 -->

```text
gpio_poweroff {
    compatible = "gpio-poweroff";
    gpios = <&gpio2 GPIO_D2 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

<!-- cn PDF p.11 -->

RK805 は、pmic_sleep を上げて PMIC 全体を出力します。このノードをルートの下に追加します。gpios は編集可能で、pmic_sleep を識別します。

<!-- cn PDF p.11 -->

Kernel 4.4 DTSには、I2Cの添付ファイル、メインノード、rtc、pwrkey、gpio、レギュレータが含まれます。

<!-- cn PDF p.11 -->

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
    rk805: rk805@18 {
        compatible = "rockchip,rk805";
        status = "okay";
        reg = <0x18>;
        interrupt-parent = <&gpio2>;
        interrupts = <6 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pmic_int_l>;
        rockchip,system-power-controller;
        wakeup-source;
        gpio-controller;
        #gpio-cells = <2>;
        rtc {
            status = "disabled";
        };
        pwrkey {
            status = "disabled";
        };
        gpio {
            status = "okay";
        };
        regulators {
            compatible = "rk805-regulator";
            status = "okay";
            #address-cells = <1>;
            #size-cells = <0>;
            vdd_logic: RK805_DCDC1@0 {
                regulator-compatible = "RK805_DCDC1";
                regulator-name = "vdd_logic";
                regulator-init-microvolt = <1100000>;
                regulator-min-microvolt = <712500>;
                regulator-max-microvolt = <1450000>;
                regulator-initial-mode = <0x1>;
                regulator-ramp-delay = <12500>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1000000>;
                };
            };

            vdd_arm: RK805_DCDC2@1 {
                .................
            };
            vcc_ddr: RK805_DCDC3@2 {
                .................
            };
            .............................
        };
    };
};
```

<!-- cn PDF p.12 -->

1. I2Cノードの下の完全な rk805 ノードにアタッチし、ステータス = "okay" を設定します。

<!-- cn PDF p.12 -->

2. メインノード: 以下は変更されてはならない。

<!-- cn PDF p.12 -->

```text
compatible = "rockchip,rk805";
reg = <0x18>;
rockchip,system-power-controller;
wakeup-source;
gpio-controller;
#gpio-cells = <2>;
```

<!-- cn PDF p.12 -->

編集可能なフィールドは、ピンクセルルールに従います。

<!-- cn PDF p.13 -->

割込み親: pmic_int を所有する GPIO コントローラー; 割込み: ピンの索引およびそのコントローラー内の極性; pinctrl の名前: 固定「デフォルト」; pinctrl-0: ピンクセルで定義される pmic_int への参照。

<!-- cn PDF p.13 -->

3. rtc、pwrkey、gpio: メニュー設定で選択されている場合は、対応する DTS ノードをステータス = "disabled" で追加します。 ドライバーは無効のままです。 起動エラーログが表示されるので、無視できます。 有効にするには、対応するノードを削除するか、ステータス = "okay" を使用します。

<!-- cn PDF p.13 -->

4. レギュレータ:

- 規制対応:登録名;変更不可、または読み込み不可
- 規制名: 供給名、できればハードウェアにマッチする; regulator_get はそれを使用します。
- 調整装置-init-microvolt: カーネルで非有効なu-bootの初期電圧。
- 調整装置min-microvolt/調整装置最高マイクロボルト:ランタイムの最低/最高。
- 調整器初期モード: 実行時間 DCDC モード、通常 1; 1 力 pwm、2 自動 pwm/pfm。
- 調整モード:DCDCDCモードを、通常2回眠します;同じ値。
- 規制初期状態: モードを中断し、3つでなければなりません。
- 規制-boot-on: 登録時に有効
- 規制当局-always-on:禁止ランタイムシャットダウンと登録を有効にします。
- 調整器ランプの遅れ:DCDCDC電圧上昇の時間、固定12500。
- 規制当局による監視: 睡眠中に電力を維持します。規制当局の停止に置き換えて、電源をオフにします。
- 調整装置サスペンド・マイクロボルト:電源がオンにとどまる場合スタンバイの電圧。

<!-- cn PDF p.13 -->

カーネル 4.19: 4.4 DTS をフォローします。 違い: gpio の子ノードは不要ですが、他のモジュールは gpios = <&rk805 0 GPIO_ACTIVE_LOW> で RK805 ピンを参照しています。

<!-- cn PDF p.13 -->

### 2.3 機能インターフェイス {#23-function-interfaces}

<!-- cn PDF p.13 -->

次のインターフェイスは通常の調整装置をオン/オフ、電圧設定および読書覆います。

<!-- cn PDF p.13 -->

1. 規制当局:struct調整器*regulator_get(struct device *dev、constchar *id)。 devはNULLであるかもしれません。 idはDTSの規制名と一致します。

<!-- cn PDF p.13 -->

2. リリース: void regulator_put (struct の調整装置 *regulator)

<!-- cn PDF p.14 -->

3. 有効:int regulator_enable(struct調整器*調整装置)

<!-- cn PDF p.14 -->

4. 無効:int regulator_disable (structの調整装置*regulator)

<!-- cn PDF p.14 -->

5. 電圧を読んで下さい:int regulator_get_voltage (structの調整装置*regulator)

<!-- cn PDF p.14 -->

6. 電圧を置いて下さい:int regulator_set_voltage (structの調整装置*regulator、int min_uV、int max_uV)。 発信者はmin_uV = max_uVを保障しなければなりません。

<!-- cn PDF p.14 -->

7. 例

<!-- cn PDF p.14 -->

```text
struct regulator *rdev_logic;

rdev_logic = regulator_get(NULL, "vdd_logic");          // 获取vdd_logic
regulator_enable(rdev_logic);                           // 使能vdd_logic
regulator_set_voltage(rdev_logic, 1100000, 1100000);    // 设置电压1.1v
regulator_disable(rdev_logic);                          // 关闭vdd_logic
regulator_put(rdev_logic);                              // 释放vdd_logic
```

<!-- cn PDF p.14 -->

Kernels 4.4 および 4.19 は、割り当てられたリソースを管理するための devm_ 規制インタフェースも提供します。

<!-- cn PDF p.14 -->

## 3. . デバッグ {#3-debugging}

<!-- cn PDF p.14 -->

### 3.1カーネル 3.10 {#31-kernel-310}

<!-- cn PDF p.14 -->

PMIC ドライバーの使用ロジックはシンプルで、最終登録構成が重要である。RK805 のインスペクトは、/sys/rk816/rk816_test を経由して登録する。読み: `echo r [addr] > /sys/rk816/rk816_test`. 書き込み: `echo w [addr] [value] > /sys/rk816/rk816_test`. 例: `echo r 0x2f > /sys/rk816/rk816_test` は 0x9b として示される 0x2f を登録する。

<!-- cn PDF p.14 -->

![中国語PDFからオリジナルフィギュア - p.14](/docs/rockchip-rk805-pmic/assets/cn-p014-figure-01.webp)

正当なソース画像コンテンツ(ソース例; 読みやすいクリップされたエッジの断片は推測されません):

```text
1|shell@rk3228h:/ # echo r 0x2f > /sys/rk816/rk816_test
[  283.091704]  [2:             sh:  618] ------zhangqing: get cmd = r
[  283.091766]  [2:             sh:  618] CMD : r 2f
[  283.091914]  [2:             sh:  618]
[  283.091914]  [2:             sh:  618] 2f 9b
```

*中国PDFからオリジナルフィギュア-p.14*

<!-- cn PDF p.14 -->

`echo w 0x2f 0x9c > /sys/rk816/rk816_test`セットは0x2fを0x9cに登録します。

<!-- cn PDF p.15 -->

成功を確認するために書面を書いてから戻って読んでください。

<!-- cn PDF p.15 -->

![中国語PDFからオリジナルフィギュア - p.15](/docs/rockchip-rk805-pmic/assets/cn-p015-figure-01.webp)

正当なソース画像コンテンツ(ソース例; 読みやすいクリップされたエッジの断片は推測されません):

```text
1|shell@rk3228h:/ # echo r 0x2f > /sys/rk816/rk816_test
[  283.091704]  [2:             sh:  618] ------zhangqing: get cmd = r
[  283.091766]  [2:             sh:  618] CMD : r 2f
[  283.091914]  [2:             sh:  618]
[  283.091914]  [2:             sh:  618] 2f 9b
```

*中国PDFからオリジナルフィギュア-p.15*

<!-- cn PDF p.15 -->

### 3.2カーネル4.4 {#32-kernel-44}

<!-- cn PDF p.15 -->

コマンドの構文はカーネル3.10と一致しますが、カーネル4.4は/sys/rk8xx/rk8xx_dbgを使用します。

<!-- cn PDF p.15 -->

### 3.3 カーネル 4.19 {#33-kernel-419}

<!-- cn PDF p.15 -->

カーネル4.4コマンドを参照してください。

編集ノート: ソースの電圧テーブルは、補正を推測することなく保持される明らかなチポが0.737.5が含まれています。 スクリーンショットを登録するには、ArmSoM測定ではなく、ソース例です。

{% endraw %}
