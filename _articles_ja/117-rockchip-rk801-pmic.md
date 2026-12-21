---
title: Rockchip RK801 PMIC開発者ガイド:Power, DTS, 登録デバッグ
description: RockchipRK801 PMIC開発者ガイド:パワー、DTSおよび登録のデバッグ — V1.1.0
excerpt: RockchipRK801 PMIC開発者ガイド:パワー、DTSおよび登録のデバッグ — V1.1.0
translation_key: 117-rockchip-rk801-pmic
slug: 117-rockchip-rk801-pmic
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK801
- PMIC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

プラットフォーム参照: RK-KF-YF-C57 V1.1.0、RK801 / Linux 6.1。 サブモジュール、コンセプト、関数、DTSおよび一般的な問題診断をカバーします。 ArmSoMボードのPMIC、SoC、SDK/BSP、カーネル、パワーデザイン、配線を確認します。 ユニバーサルボードの互換性は要求されません。 例ではArmSoMハードウェアで検証されていません。 中国は中国図を使用しています。 EN/RUDEは、ハードウェアが実行されていない、文書は実行されません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.5 -->

## 1. . 基本情報 {#1-basics}

<!-- en PDF p.5 -->

### 1.1 概要 {#11-overview}

<!-- en PDF p.5 -->

RK801は4つの高電流DCDCs、2 LDO、1 SWITCH、1 PWRONの調節可能な電源オンの順序および他の機能を統合する高性能PMICです。 一般的に、システム内の電源はDCDCとLDOの2種類に分けられます。 電源2種類の主な特徴は以下の通りです(詳細は、ご自身でご確認ください)。

<!-- en PDF p.5 -->

1. DCDC:入力出力電圧差が大きいとき高性能は、大きいさざ波および高い費用の問題が大きいので、それは大きい電圧相違および大きい現在の負荷のために使用されます。 一般に2つの働くモードがあります:PWMモード(よいさざ波の一時的な応答、低い効率)およびPFMモード(高性能、しかし悪い負荷機能)。

<!-- en PDF p.5 -->

2. LDO: 入力出力電圧差が大きい場合の低効率、安価。 LDOの変換効率を改善するために、システムはそのような関連最適化を行います: LDOの出力電圧は、1.1V、効率を向上させるために、その入力電圧は、VCCIO_3.3VのDCから供給することができます。 したがって、回路が許可されている場合、LDOをDCDC DCの出力回路に接続しようとするが、電源系統に注意してください。

<!-- en PDF p.5 -->

### 1.2 破片機能 {#12-chip-functions}

<!-- en PDF p.5 -->

ユーザーの視点から、RK801の機能は2つの部分に分けることができます。

<!-- en PDF p.5 -->

1. 調整機能:各DCDCDCおよびLDOの電力状態を制御して下さい;

<!-- en PDF p.5 -->

2. Pwrkey関数:AP 用の GPIO を保存できる電源ボタンのプレス/リリースを検知します。

<!-- en PDF p.6 -->

### 1.3 破片 ピン {#13-chip-pins}

<!-- en PDF p.6 -->

![オリジナル英語図 — p.6](/docs/rockchip-rk801-pmic/assets/en-p006-figure-01.webp)

*オリジナル英語図 — p.6*

<!-- en PDF p.6 -->

次の説明では、PWRCTRLとINTピンは特別な注意が必要です。

<!-- en PDF p.7 -->

![オリジナル英語図 — p.7](/docs/rockchip-rk801-pmic/assets/en-p007-figure-01.webp)

*オリジナル英語図 — p.7*

<!-- en PDF p.7 -->

![オリジナル英語図 — p.7](/docs/rockchip-rk801-pmic/assets/en-p007-figure-02.webp)

*オリジナル英語図 — p.7*

<!-- en PDF p.7 -->

ピン定義(上の図から行ずつ渡る; ソース名とI/Oマーカーを保持)

| ピン番号。 | ピン名 | 説明 |
| --- | --- | --- |
| 1 | VCC4 | BUCK4の電源 |
| 2 | SCL | I2Cクロック入力(出力ドレインを開く) |
| 3 | SDA | I2Cデータ入力と出力(ドレイン出力を開く) |
| 4 | RESETB | 電源の後にピンをリセットし、アクティブにロー |
| 5 | VCCA | 内部回路の電源 |
| 6 | BST2 | 高圧のBootstrapコンデンサー BUCK2 |
| 7 | INT | 中断された要求ピン(開いた出力ドレイン) |
| 8 | SW2 | 高電圧の切換ノード BUCK2 |
| 9 | VCCH2 | 高電圧の電源 BUCK2 |
| 10 | VOUT2 | 高圧の出力フィードバック電圧 BUCK2 |
| 11 | PWRCTLR | PWRCTLR制御入力 |
| 12 | VOUT1 | 高圧の出力フィードバック電圧 BUCK1 |
| 13 | VCCH1 | 高電圧の電源 BUCK1 |
| 14 | SW1 | 高電圧の切換ノード BUCK1 |
| 15 | BST1 | 高圧のBootstrapコンデンサー BUCK1 |
| 16 | LDO2 | LDO2出力 |
| 17 | VCC6 | LDO2の電源 |
| 18 | VCC5 | LDO1の電源 |
| 19 | LDO1 | LDO1出力 |
| 20 | VDC | VDC入力 |
| 21 | VCC3 | BUCK3の電源 |
| 22 | SW3 | BUCK3のスイッチングノード |
| 23 | VFB3 | BUCK3の出力フィードバックの電圧 |
| 24 | VSW | SWITCH 出力 |
| 25 | PWRON | 主入力、活動的な低い、内部22k抵抗器はVCCAに高い引っ張ります |
| 26 | VCC7 | SWITCHの電源 |
| 27 | VOUT4 | BUCK4の出力フィードバックの電圧 |
| 28 | SW4 | BUCK4のスイッチングノード |
| 露出パッド | 博覧会の地面 | グラウンド |

### 1.4 重要な概念 {#14-important-concepts}

<!-- en PDF p.7 -->

I2Cアドレス 7ビット スレーブアドレス: 0x27 PMIC に 3 つの働くモードがあります

<!-- en PDF p.7 -->

1. PMIC の正常なモード システムが普通動くとき、PMIC は正常なモードにあり、今度は pmic_pwrctrl は低レベルにあります。

<!-- en PDF p.7 -->

2. PMICスリープモード システムがスリープモードに入ると、スタンバイの消費電力は可能な限り低くする必要があります。 PMICは、睡眠モードに切り替えて、独自の消費電力を削減します。 今回は、一般的には、いくつかのパスの出力電圧を低下させるか、実際の製品要件に応じて設定できる出力を直接オフにする。 スタンバイシステムが待機している場合、

<!-- en PDF p.8 -->

APは、pmic_pwrctrlをI2Cの指示でスリープモードに設定し、PMICがスリープ状態に入るようにpmic_pwrctrlをプルします。 SoCが起きると、pmic_pwrctrlは低レベルに戻り、PMICはスリープモードを終了します。

<!-- en PDF p.8 -->

3. PMIC の操業停止モード システムが操業停止プロセスに入るとき、PMIC はシステム全体のパワーダウン操作を完了する必要があります。AP は I2C の指示によって停止モードに pmic_pwrctrl を構成し、そして PMIC が操業停止状態を書き入れるように pmic_pwrctrl を引っ張ります。 現在、ドライバーは DTS の構成およびシナリオに従って上記のモードの間で自動的に転換します、従ってユーザーはこれを心配する必要はありません。 pmic_pwrctrlピン 通常低レベルで、PMICは通常のモードです。 ピンが高引くと、スリープモードまたはシャットダウンモードに切り替えます。 pmic_intピン 通常、高レベルでは、割込みが発生した場合は低レベルになります。 割込みが処理されていない場合は、低レベルのままになります。 pmic_pwronピン Pwrkey関数は、電源ボタンをこのピンに接続するためのハードウェアを必要とし、ドライバはボタンプレス/リリースを検出するためにこのピンを使用します。 各DCDCDCDCDCの動作モードにはPWM(また、力PWMと呼ばれる)とPFMモードがありますが、PMICは、通常、AUTOモードを呼び出すものです。 PMICはPWMおよび自動PWM/PFMモードを支えます。自動モードに高性能が、さざ波の一時的な応答が悪いです。システム安定性の考察のために、それは操業時間の間にPWMモードに置き、システムは睡眠を書き入れるときAUTO PWM/PFMに転換します。 DCDC3の電圧調節DCDC3の電源はスペシャルです-電圧は登録によって変更できません、それは外的な回路の電圧ディバイダーの抵抗器を通してだけ調節することができます。従って、電圧を変える必要がある場合、周辺機器ハードウェアを変更して下さい。Rockchipの解決では、それはVCC_DDRとして一般に使用されます。DCDCおよびLDO DCDCの電圧範囲のランタイム電圧調整の範囲は不連続です(コメントかデータシートを見て下さい):

<!-- en PDF p.8 -->

```text
// BUCK1
static const struct linear_range rk801_buck1_voltage_ranges[] = {
   REGULATOR_LINEAR_RANGE(500000,   0, 80, 12500), /* 0.5V - 1.5V, step 12.5mV */
   REGULATOR_LINEAR_RANGE(1800000, 81, 82, 400000),/* 1.8V - 2.2V */
   REGULATOR_LINEAR_RANGE(3300000, 83, 83, 0), /* 3.3V */
   REGULATOR_LINEAR_RANGE(5000000, 84, 84, 0), /* 5.0V */
   REGULATOR_LINEAR_RANGE(5250000, 85, 85, 0), /* 5.25V */
};

// BUCK2
static const struct linear_range rk801_buck2_voltage_ranges[] = {
   REGULATOR_LINEAR_RANGE(800000,  0, 2, 50000),   /* 0.8V - 0.9V */
   REGULATOR_LINEAR_RANGE(1800000, 3, 4, 400000),  /* 1.8V - 2.2V */
   REGULATOR_LINEAR_RANGE(3300000, 5, 5, 0),   /* 3.3V */
   REGULATOR_LINEAR_RANGE(5000000, 6, 6, 0),   /* 5.0V */
   REGULATOR_LINEAR_RANGE(5250000, 7, 7, 0),   /* 5.25V */
};

// BUCK4
static const struct linear_range rk801_buck4_voltage_ranges[] = {
   REGULATOR_LINEAR_RANGE(500000,   0, 80, 12500), /* 0.5V - 1.5V */
   REGULATOR_LINEAR_RANGE(1800000, 81, 82, 400000),/* 1.8V - 2.2V */
   REGULATOR_LINEAR_RANGE(2500000, 83, 83, 0), /* 2.5V */
   REGULATOR_LINEAR_RANGE(2800000, 84, 84, 0), /* 2.8V */
   REGULATOR_LINEAR_RANGE(3000000, 85, 85, 0), /* 3.0V */
   REGULATOR_LINEAR_RANGE(3300000, 86, 86, 0), /* 3.3V */
};
```

<!-- en PDF p.9 -->

LDOの電圧は連続的なです:

<!-- en PDF p.9 -->

| 電圧範囲(V) | ステップ(mV) |
| --- | --- |
| 0.5 ~ 3.4 | 50 |

<!-- en PDF p.9 -->

### 1.5 電源オン条件とシーケンス {#15-power-on-conditions-and-sequence}

<!-- en PDF p.9 -->

1. 電源オン条件 PMIC は、次の条件のいずれかが満たされている限り電源を供給することができます: VDC ピンは、電源オフ状態のプレス PWRON キーをトリガーする

<!-- en PDF p.9 -->

2. 電源オンシーケンス各SOCプラットフォームには、電源ごとの電源オンシーケンスに関する異なる要件があります。 現在、次の電源オンシーケンスがあります。 詳細については、最新のデータシートを参照してください。

<!-- en PDF p.9 -->

## 2. . 設定 {#2-configuration}

<!-- en PDF p.9 -->

### 2.1 ドライバーとメニュー設定 {#21-driver-and-menuconfig}

<!-- en PDF p.9 -->

ドライバーファイル:

<!-- en PDF p.9 -->

```text
drivers/mfd/rk808.c
drivers/regulator/rk801-regulator.c
drivers/input/misc/rk805-pwrkey.c
```

<!-- en PDF p.9 -->

メニュー構成構成:

<!-- en PDF p.10 -->

```text
CONFIG_MFD_RK808
CONFIG_REGULATOR_RK801
CONFIG_INPUT_RK805_PWRKEY
```

<!-- en PDF p.10 -->

### 2.2 ドライバーバージョン {#22-driver-version}

<!-- en PDF p.10 -->

ドライバ機能の完全性と安定性を確保するために、少なくとも次のバージョンにアップデートしてください。 drivers/mfd/rk808.c:

<!-- en PDF p.10 -->

```text
commit 0439f30ead1393813d69a01587530652908c9171
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Fri Jun 13 17:19:25 2025 +0800

    mfd: rk808: Print full chip id of rk801

    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
    Change-Id: I195858d23c862d0f961acb4c04bb1102ab9954c9
```

<!-- en PDF p.10 -->

drivers/regulator/rk801-regulator.c:

<!-- en PDF p.10 -->

```text
commit 1a81f4f6344f7cd4203be508150daeedc00fbedb
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Thu May 29 11:39:58 2025 +0800

    mfd: rk801: Add support for pwrctrl active pol set and reboot rst

    - Don't require pwrctrl dvs if hw compatible version >= 3.
    - Auto parse pwrctrl active pol from GPIO_ACTIVE_{HIGH,LOW} flag.
    - Reset pmic and soc when system reboot if required.

    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
    Change-Id: I29e60c2a717cee5c9d1e3c6e46ee687352d4a1be
```

<!-- en PDF p.10 -->

### 2.3 DTSの構成 {#23-dts-configuration}

<!-- en PDF p.10 -->

DTS構成は下記のものを含んでいます:I2Cの土台、主体、調整装置および他の部品。 以下は、arch/arm/boot/dts/rk3506-rk801.dtsを例にとります。 ハードウェア設計:

<!-- en PDF p.11 -->

![オリジナル英語図 — p.11](/docs/rockchip-rk801-pmic/assets/en-p011-figure-01.webp)

*オリジナル英語図 — p.11*

<!-- en PDF p.11 -->

DTS の構成:

<!-- en PDF p.11 -->

```text
&i2c0 {
    status = "okay";
    ......

    rk801: rk801@27 {
        // Cannot be modified.
        compatible = "rockchip,rk801";
        status = "okay";
        reg = <0x27>;

        // PMIC_INT pin configuration. Here is GPIO0_C2, active low.
        interrupt-parent = <&gpio0>;
        interrupts = <RK_PC2 IRQ_TYPE_LEVEL_LOW>;

        // PWRCTRL pin configuration. Here is GPIO0_C1, active high.
        pwrctrl-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;

        // Pinctrl configuration.
        pinctrl-names = "default", "pmic-reset";
        // Initialize pmic_int pin state.
        pinctrl-0 = <&pmic_int>;
        // Set the state of pwrctrl when rebooting. After this configuration, PMIC will reset its various voltages together with the SoC.
        pinctrl-1 = <&soc_pwrctrl_reset>;

        // Cannot be modified. Declare that RK801 has the function of managing system power-down.
        rockchip,system-power-controller;

        // Cannot be modified. Declare PMIC_INT as a wake-up source.
        wakeup-source;

        // Input sources for each regulator.
        // vcc1~7 correspond to: BUCK1/2/3/4, LDO1/2, SWITCH.
        vcc1-supply = <&vcc12v_dc>;
        vcc2-supply = <&vcc12v_dc>;
        vcc3-supply = <&vcc5v0_sys>;
        vcc4-supply = <&vcc5v0_sys>;
        vcc5-supply = <&vcc3v3_sys>;
        vcc6-supply = <&vcc3v3_sys>;
        vcc7-supply = <&vcc3v3_sys>;
        regulators {
            vcc3v3_sys: DCDC_REG1 {
                regulator-name = "vcc3v3_sys";
                regulator-min-microvolt = <3300000>;
                regulator-max-microvolt = <3300000>;
                regulator-initial-mode = <0x1>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <3300000>;
                };
            };

            vcc5v0_sys: DCDC_REG2 {
                regulator-name = "vcc5v0_sys";
                regulator-min-microvolt = <5000000>;
                regulator-max-microvolt = <5000000>;
                regulator-initial-mode = <0x1>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <5000000>;
                };
            };

            vcc_ddr: DCDC_REG3 {
                regulator-name = "vcc_ddr";
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-on-in-suspend;
                };
            };

            vdd_cpu: DCDC_REG4 {
                regulator-name = "vdd_cpu";
                regulator-min-microvolt = <500000>;
                regulator-max-microvolt = <1500000>;
                regulator-initial-mode = <0x1>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-off-in-suspend;
                };
            };
            vdd0v9_sys: LDO_REG1 {
                regulator-name = "vdd0v9_sys";
                regulator-min-microvolt = <900000>;
                regulator-max-microvolt = <900000>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <900000>;
                };
            };

            vcc_1v8: LDO_REG2 {
                regulator-name = "vcc_1v8";
                regulator-min-microvolt = <1800000>;
                regulator-max-microvolt = <1800000>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1800000>;
                };
            };

            vcc_3v3: SWITCH_REG {
                regulator-name = "vcc_3v3";
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-on-in-suspend;
                };
            };
        };
    };
};

&pinctrl {
    ......

    pmic {
        // pmic_int is set to normally high level, that is, active low.
        pmic_int: pmic-int {
            rockchip,pins = <0 RK_PC2 RK_FUNC_GPIO &pcfg_pull_up>;
        };

        // The level state that the pwrctrl pin should maintain during system reset, must be opposite to the SoC's default power-on state.
        // For example: if the default power-on is down, configure as output high; otherwise, configure as output low.
        soc_pwrctrl_reset: soc-pwrctrl-reset {
            rockchip,pins = <0 RK_PC1 RK_FUNC_GPIO &pcfg_output_high>;
        };
    };
};
```

<!-- en PDF p.14 -->

規制設定項目: 規制対応 : ドライバーが登録されると一致する必要がある名前を変更することはできません。そうしないと、ロードが失敗します。 規制名 : 電源の名前、ハードウェアの図と一致させるようにしておくことをお勧めします。この名前は、regulator_get インターフェイスを使用するときに一致する必要があります。 規制当局 - 差出電圧: u-boot ステージ、カーネルステージで無効に、 最小限の電圧; pw の制御装置は、 動作する pw の動作時、 動作電圧を制限します。 規制当局を登録する際に有効になります。規制当局-always-on:この属性が存在する場合、この電源が実行時にオフにすることができず、規制当局を登録するときに有効になります。規制当局-オンサスペンド:睡眠中に電源オン状態を保ちます。 この電源をオフにするには、それを「調整器オフインサスペンド」に変更します。 規制当局-suspend-microvolt : 電力が眠りに切断されないときにスタンバイ電圧。 説明: 規制のmin-microvoltと規制当局-max-microvoltの電圧が等しい場合は、システムフレームワークはこの電圧を設定し、この電源をデフォルトで有効にします。 ユーザの介入なしに、この電源が異なる場合。 デフォルトの設定は、P-micro 調整装置が、 設定されたとき、 設定された電圧が、 設定された電圧が、 設定された電圧が、 設定されているか、 設定された電圧が、 設定されます。

<!-- en PDF p.14 -->

pwrkey 設定項目: rk801 ノードで pwrkey ノードが指定されていない場合は、有効化と同等です。 必ずオフにするか確認したら、手動でノードを追加し、無効にするように指定してください。

<!-- en PDF p.14 -->

```text
rk801: rk801@27 {

    ......

    pwrkey {
        status = "disabled";
    };
};
```

<!-- en PDF p.15 -->

### 2.4 機能インターフェイス {#24-function-interfaces}

<!-- en PDF p.15 -->

次のインターフェイスは基本的に調整装置、オフ、電圧設定、電圧取得、等を含む毎日の使用を満たすことができます:

<!-- en PDF p.15 -->

1. 規制当局:struct調整器*regulator_get(struct device *dev、constt char *id) devはデフォルトでNULLで入力できます。idはdtsの正規のrequire-name属性に対応しています。

<!-- en PDF p.15 -->

2. リリースレギュレータ 無効 regulator_put(structulator *regulator)

<!-- en PDF p.15 -->

3. 調整可能なレギュレータ int regulator_enable(structulator *regulator)

<!-- en PDF p.15 -->

4. ディスブルレギュレータint regulator_disable(struct調整器*調整装置)

<!-- en PDF p.15 -->

5. 調整器電圧intt regulator_get_voltage (structの調整装置*regulator)を得て下さい

<!-- en PDF p.15 -->

6. 調整器電圧intt regulator_set_voltage(structulator *regulator、int min_uV、int max_uV)を設定します。 渡されたパラメータは、min_uV = max_uV、呼び出し器によって保証されることを確認します。

<!-- en PDF p.15 -->

7. 例

<!-- en PDF p.15 -->

```text
struct regulator *rdev_logic;

rdev_logic = regulator_get(NULL, "vdd_logic");          // Get vdd_logic
regulator_enable(rdev_logic);                           // Enable vdd_logic
regulator_set_voltage(rdev_logic, 1100000, 1100000);    // Set voltage 1.1v
regulator_disable(rdev_logic);                          // Disable vdd_logic
regulator_put(rdev_logic);                              // Release vdd_logic
```

<!-- en PDF p.15 -->

説明: Kernels 4.4以降は、デベロッパが申請する必要があるリソースを管理するのに役立つために、デベロッパから始まるレギュレータインタフェースも提供しています。

<!-- en PDF p.15 -->

## 3. . デバッグ {#3-debugging}

<!-- en PDF p.15 -->

PMICに関与するドライバーは、使用ロジックの面では複雑ではないため、フォーカスは最終登録設定です。ユーザーは、カーネルの組み込みi2cdumpコマンドを使用できます。または、次のメソッドを使用できます。Node: /sys/rk8xx/rk8xx_dbg

<!-- en PDF p.16 -->

```text
# Read register
echo r [addr]  > /sys/rk8xx/rk8xx_dbg
# Write register
echo w [addr] [value] > /sys/rk8xx/rk8xx_dbg
```

<!-- en PDF p.16 -->

使用例：

<!-- en PDF p.16 -->

```text
echo r 0x2f > /sys/rk8xx/rk8xx_dbg          # Read the value of register 0x2f
echo w 0x2f 0x9c > /sys/rk8xx/rk8xx_dbg     # Set the value of register 0x2f to 0x9c
```

<!-- en PDF p.16 -->

書き込みが成功しているかどうかを確認するには、書き込み操作が完了した後に再びそれを読んでください。

編集ノート: ピンテーブルは、PWRCTRL を使用するが、 PWRCTLR を使用します。 ソースのスペルを保持します。 適応前にハードウェアのドキュメントを確認します。

{% endraw %}
