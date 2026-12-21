---
title: Rockchip RK806 PMIC開発者ガイド:パワー、DTSおよびデバッギング
description: 'Rockchip RK806 PMIC開発者ガイド: Power, DTS, Debugging — V1.0.0'
excerpt: 'Rockchip RK806 PMIC開発者ガイド: Power, DTS, Debugging — V1.0.0'
translation_key: 119-rockchip-rk806-pmic
slug: 119-rockchip-rk806-pmic
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK806
- PMIC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

ソース RK-KF-YF-199 V1.0.0、RK806、Linux 5.10。 PMICのサブモジュール、概念、機能、DTSおよび問題診断をカバーします。 プラットフォーム参照のみ:ArmSoMボードのPMIC、SoC、SDK/BSP、カーネル、供給および配線を検証します。 いいえArmSoMハードウェア検証。 中国ソースのみが利用可能です。 4つの言語はすべて、すべての英語の埋め込みラベルを含むオリジナルの数字を使用します。 このドキュメントは、このドキュメントでは適用されません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

<!-- cn PDF p.4 -->

## 1. . 基本情報 {#1-basics}

<!-- cn PDF p.4 -->

### 1.1 概要 {#11-overview}

<!-- cn PDF p.4 -->

RK806は10の高現在のDCDCDCs、5 NLDO、6 PLDOsを統合し、調節可能な電源装置を配列します。システム供給はDCDCおよびLDOの次の特性と(別の参照を合わせる)です。

<!-- cn PDF p.4 -->

1. DCDC: 大きい入出力電圧相違の高性能、しかし高いさざ波および費用;大きい電圧相違および高現在の負荷のために適した。PWMによいさざ波の一時的な応答がしかし効率を下げるあります;PFMは有効なが限られた負荷機能があります。

<!-- cn PDF p.4 -->

2. PLDO: 前の PMIC LDOs のような、入力最低 2.0V および最高の 5.5V。

<!-- cn PDF p.4 -->

3. NLDO:1.1V入力および0.9V出力のような低い入出力電圧および低下の損失を支えて下さい。

<!-- cn PDF p.4 -->

### 1.2 関数 {#12-functions}

<!-- cn PDF p.4 -->

RK806 は 3 つのグループに分類します。

<!-- cn PDF p.4 -->

1. 調整装置:各DCDCDC/LDOの電力状態を制御して下さい。

<!-- cn PDF p.4 -->

2. GPIO: 3 IO は、PMIC 全体をスタンバイに入れ、別々に割り当てられた供給のスタンバイを制御したり、通常の GPIO として機能することができます。

<!-- cn PDF p.4 -->

3. Pwrkey: 電源ボタンプレス/リリースを検出し、AP GPIO 1 つを保存します。

<!-- cn PDF p.5 -->

### 1.3 破片ピン機能 {#13-chip-pin-functions}

<!-- cn PDF p.5 -->

![中国語PDFからオリジナルフィギュア - p.5](/docs/rockchip-rk806-pmic/assets/cn-p005-figure-01.webp)

*中国PDFのオリジナル図 — p.5*

<!-- cn PDF p.5 -->

以下にSLEEPとINTに特に注意を払ってください。

<!-- cn PDF p.6 -->

![中国語PDFからオリジナルフィギュア - p.6](/docs/rockchip-rk806-pmic/assets/cn-p006-figure-01.webp)

*中国PDFのオリジナル図 — p.6*

<!-- cn PDF p.7 -->

![中国語PDFからオリジナルフィギュア - p.7](/docs/rockchip-rk806-pmic/assets/cn-p007-figure-01.webp)

*中国PDFのオリジナル図 — p.7*

<!-- cn PDF p.7 -->

ピン定義(上の図から行ずつ渡る; ソース名とI/Oマーカーを保持)

| ピン番号。 | ピン名 | 説明 | I/O |
| --- | --- | --- | --- |
| 1 | VCC9 | バック9の電源 | I |
| 2 | SYNC | マスター/スレーブ同期信号 | I/O |
| 3 | SYNC_CLK | 32k同期クラク | I/O |
| 4 | PWRON | 電源キー、内部プルアップ約45K | I |
| 5 | VOUT8 | バック8の出力フィードバック電圧 | O |
| 6 | SW8 | バック8のノードを切り替える | O |
| 7 | VCC8 | バック8の電源 | I |
| 8 | NLDO5 | NMOS LDO5の出力 | O |
| 9 | VCC14 | NLDO3/4/5の電源 | I |
| 10 | NLDO4 | NMOS LDO4の出力 | O |
| 11 | NLDO3 | NMOS LDO3の出力 | O |
| 12 | NLDO2 | NMOS LDO2の出力 | O |
| 13 | VCC13 | NLDO1/2の電源 | I |
| 14 | NLDO1 | NMOS LDO1の出力 | O |
| 15 | MOSI/SCL | SPI MOSI、I2C SCL の特長 | I/O |
| 16 | MISO/SDA/PWRCRTL3 | SPI MISO、I2C SDA、PWRCRTL3制御 | I/O |
| 17 | CLK | SPI の CLK | O |
| 18 | CS | I2C/SPI を選択します。VCCA に接続された I2C を選択します。 | I |
| 19 | INT | インタールプト | O |
| 20 | VCCIO/PLDO6 | PMOS LDO6 出力; SPI/I2C インターフェイスのための VCCIO | O |
| 21 | VCCA | アナログ供給、PLDO6およびシステム論理の電源 | I |
| 22 | VCC4 | バック4の電源 | I |
| 23 | SW4 | バック4のノードを切り替える | O |
| 24 | VOUT4 | バック4の出力フィードバック電圧 | O |
| 25 | VOUT10 | バック10の出力フィードバック電圧 | O |
| 26 | SW10 | バック10のノードを切り替える | O |
| 27 | VCC10 | バック10の電源 | I |
| 28 | VCC6 | バック6の電源 | I |
| 29 | SW6 | バック6のノードを切り替える | O |
| 30 | VOUT6 | バック6の出力フィードバック電圧 | O |
| 31 | FB6 | 外部ディバイダー抵抗モードフィードバック電圧のバック6 | O |
| 32 | VDC | 信号のVDC力 | I |
| 33 | VCC2 | バック2の電源 | I |
| 34 | VCC2 | バック2の電源 | I |
| 35 | SW2 | バック2のノードを切り替える | O |
| 36 | SW2 | バック2のノードを切り替える | O |
| 37 | VOUT2 | バック2の出力フィードバック電圧 | O |
| 38 | FB2 | 外部ディバイダー抵抗モードフィードバック電圧のバック2 | O |
| 39 | EXT_EN | 制御延長DCDCDCは有効にします;マスター/スレーブ選択 | I |
| 40 | RESETB | AP のリセット | I/O |
| 41 | VOUT7 | バック7の出力フィードバック電圧 | O |
| 42 | SW7 | バック7の切換ノード | O |
| 43 | VCC7 | バック7の電源 | I |
| 44 | VCC5 | バック5の電源 | I |
| 45 | SW5 | バック5のノードを切り替える | O |
| 46 | VOUT5 | バック5の出力フィードバック電圧 | O |
| 47 | FB5 | 外部ディバイダー抵抗モードフィードバック電圧 バック5 | O |
| 48 | FB1 | 外部ディバイダー抵抗モードフィードバック電圧のバック1 | O |
| 49 | VOUT1 | バック1の出力フィードバック電圧 | O |
| 50 | SW1 | バック1のノードを切り替える | O |
| 51 | SW1 | バック1のノードを切り替える | O |
| 52 | VCC1 | バック1の電源 | I |
| 53 | VCC1 | バック1の電源 | I |
| 54 | VCC3 | バック3の電源 | I |
| 55 | SW3 | バック3のノードを切り替える | O |
| 56 | VOUT3 | バック3の出力フィードバック電圧 | O |
| 57 | PLDO3 | PMOS LDO3の出力 | O |
| 58 | PLDO2 | PMOS LDO2の出力 | O |
| 59 | VCC11 | PLDO1/2/3の電源 | I |
| 60 | PLDO1 | PMOS LDO1の出力 | O |
| 61 | PWRCRTL2 | PWRCRTL2制御 | I/O |
| 62 | PWRCRTL1 | PWRCRTL1制御 | I/O |
| 63 | PLDO4 | PMOS LDO4の出力 | O |
| 64 | VCC12 | PLDO4/5の電源 | I |
| 65 | PLDO5 | PMOS LDO5の出力 | O |
| 66 | FB9 | 外部ディバイダー抵抗モードフィードバック電圧のバック9 | O |
| 67 | VOUT9 | バック9の出力フィードバック電圧 | O |
| 68 | SW9 | バック9のノードを切り替える | O |
| 展示会情報 | ePAD | グラウンド |  |

### 1.4 重要な概念 {#14-important-concepts}

<!-- cn PDF p.7 -->

SPI と I2C 通信はチップでサポートされます。 文書化されたソフトウェアは、SPI のみをサポートし、デフォルトの SPI 周波数 1M です。 PMIC には 3 つの動作モードがあります。

<!-- cn PDF p.7 -->

1. ノーマルモード: 通常の動作時、pmic_sleepのアクティブレベルは設定可能です。

<!-- cn PDF p.8 -->

2. スリープモード:選択した出力や製品要件に応じて、供給を無効にすることで、スタンドバイ消費を削減します。APはSPIを介して眠りにpmic_sleepを設定し、それを高めます。 SoCのウェイクアップでは、低速およびPMIC出口のスリープを返します。

<!-- cn PDF p.8 -->

3. 停止:APはSPIを通してpmic_sleepを構成し、システム電力をオフにするためにそれを上げます。

- int: 処理されるまで中断の間に、通常高く、低い。
- pwrcrtl1/pwrcrtl2/pwrcrtl3:通常のGPIOとして使用可能です。 ソースは、3つをリストしているにもかかわらず「2つのピン」と言います。 この検証のための矛盾を保持します。
- pwron: プレス/リリース検出用の電源ボタンを接続します。
- DCDC:PWM(PWM)、PFMおよびAUTOの切換え。自動はさざ波の一時的な応答のために有効しかしより悪いです。ランタイムは安定性のためのPWMを使用します;睡眠はAUTO PWM/PFMを使用します。
- PLDO6: PMIC/AP VCCIOを供給します。 これらのIOは、少なくとも1.8V、使用されるときはいつでも電力を必要とします。 PLDO6は、通常、1.8Vの下やスタンバイで無効にする必要があります。
- DCDC/LDOのランタイム電圧範囲は続きます。

<!-- cn PDF p.8 -->

1. DCDC電圧範囲は不連続です:

<!-- cn PDF p.8 -->

| 電圧範囲(V) | ステップ(mV) | 値(V) |
| --- | --- | --- |
| 0.7125 ~ 1.45 | 6.25 | 0.5、0.50625、 ...... 1.5 |
| 1.5~ 3.4 | 25 | 1.5、1.525、...... 3.4 |

<!-- cn PDF p.8 -->

2. NLDO/PLDO の電圧範囲は連続的なです:

<!-- cn PDF p.8 -->

| 電圧範囲(V) | ステップ(mV) | 値(V) |
| --- | --- | --- |
| 0.5 ~ 3.4 | 12.5 | 0.5125、0.525、...... 3.4 |

<!-- cn PDF p.8 -->

### 1.5 デュアル・ピーミ操作 {#15-dual-pmic-operation}

<!-- cn PDF p.8 -->

マスター/スレーブは、最初の電源オンでEXT_ENによって決定されます:VCCAにショートしたEXT_ENは、スレーブを選択;フローティングまたはプルダウン選択マスター。 2つのRK806sは、チップ間のSYNC_CLKとSYNCを接続します。 マスターは32K近くSYNC_CLKを供給します。 スレーブはそれを受け取ります。 SYNCは、電源同期、電源、電源オフ、および調整を同期します。

<!-- cn PDF p.9 -->

マスター/スレーブPWRONピンを一緒に接続し、電源オンを有効にして外部リセットボタン入力のためにRESETBピンを一緒に接続します。 VDCピンは一緒に接続することができます、またはスレーブVDCはマスターEXT_ENに接続することができます。

<!-- cn PDF p.9 -->

## 2. . 設定 {#2-configuration}

<!-- cn PDF p.9 -->

### 2.1 ドライバーとメニュー設定 {#21-driver-and-menuconfig}

<!-- cn PDF p.9 -->

RK806のドライバーファイル:

<!-- cn PDF p.9 -->

```text
drivers/mfd/rk806-core.c
drivers/mfd/rk806-spi.c
drivers/pinctrl/pinctrl-rk806.c
drivers/regulator/rk806-regulator.c
```

<!-- cn PDF p.9 -->

対応メニュー設定オプション:

<!-- cn PDF p.9 -->

```text
CONFIG_PINCTRL_RK806=y
CONFIG_MFD_RK806_SPI=y
CONFIG_REGULATOR_RK806=y
```

<!-- cn PDF p.9 -->

### 2.2 DTSの設定 {#22-dts-configuration}

<!-- cn PDF p.9 -->

Kernel 5.10 DTSにはSPIの添付ファイル、GPIO、レギュレータが含まれます。 単一RK806 DTS:

<!-- cn PDF p.9 -->

```text
&pinctrl {
         pmic {
                soc_slppin_gpio: soc_slppin_gpio {
                        rockchip,pins = <0 RK_PA2
                                RK_FUNC_GPIO &pcfg_output_low>;
                };
                soc_slppin_shutdown: soc_slppin_shutdown {
                        rockchip,pins = <0 RK_PA2
                                RK_FUNC_GPIO &pcfg_output_high>;
                };
        };
};

&spi2 {
        status = "okay";
        assigned-clocks = <&cru CLK_SPI2>;
        assigned-clock-rates = <200000000>;
        num-cs = <&spi2 {
        status = "okay";
        assigned-clocks = <&cru CLK_SPI2>;
        assigned-clock-rates = <200000000>;
        num-cs = <2>;

        rk806single@0 {
                compatible = "rockchip,rk806";
                spi-max-frequency = <1000000>;
                reg = <0x0>;

                interrupt-parent = <&gpio0>;
                interrupts = <7 IRQ_TYPE_LEVEL_LOW>;

                pinctrl-names = "default", "pmic-sleep", "pmic-power-off", "pmic-reset";
                pinctrl-0 = <&soc_slppin_gpio>, <&rk806_dvs1_null>, <&rk806_dvs2_null>, <&rk806_dvs3_null>;
                pinctrl-1 = <&soc_slppin_gpio>, <&rk806_dvs1_slp>, <&rk806_dvs2_null>, <&rk806_dvs3_null>;
                pinctrl-2 = <&rk806_dvs1_pwrdn>, <&rk806_dvs2_null>, <&rk806_dvs3_null>;
                pinctrl-3 = <&rk806_dvs1_rst>, <&rk806_dvs2_null>, <&rk806_dvs3_null>;

                /* 2800mv-3500mv */
                low_voltage_threshold = <3000>;
                /* 2700mv-3400mv */
                shutdown_voltage_threshold = <2700>;
                /* 140 160 */
                shutdown_temperture_threshold = <160>;
                hotdie_temperture_threshold = <115>;

                /* 0: restart PMU;
                 * 1: reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode;
                 * 2: Reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode,
                 *    and simultaneously pull down the RESETB PIN for 5mS before releasing
                 */
                pmic-reset-func = <1>;

                vcc1-supply = <&vcc5v0_sys>;
                vcc2-supply = <&vcc5v0_sys>;
                vcc3-supply = <&vcc5v0_sys>;
                vcc4-supply = <&vcc5v0_sys>;
                vcc5-supply = <&vcc5v0_sys>;
                vcc6-supply = <&vcc5v0_sys>;
                vcc7-supply = <&vcc5v0_sys>;
                vcc8-supply = <&vcc5v0_sys>;
                vcc9-supply = <&vcc5v0_sys>;
                vcc10-supply = <&vcc5v0_sys>;
                vcc11-supply = <&vcc_2v0_pldo_s3>;
                vcc12-supply = <&vcc5v0_sys>;
                vcc13-supply = <&vcc_1v1_nldo_s3>;
                vcc14-supply = <&vcc_1v1_nldo_s3>;
                vcca-supply = <&vcc5v0_sys>;2>;

                regulators {
                        vdd_gpu_s0: vdd_gpu_mem_s0: DCDC_REG1 {
                                regulator-always-on;
                                regulator-boot-on;
                                regulator-min-microvolt = <550000>;
                                regulator-max-microvolt = <950000>;
                                regulator-ramp-delay = <12500>;
                                regulator-name = "vdd_gpu_s0";
                                regulator-state-mem {
                                        regulator-off-in-suspend;
                                };
                        };

                        vdd_cpu_lit_s0: vdd_cpu_lit_mem_s0: DCDC_REG2 {
                                regulator-always-on;
                                regulator-boot-on;
                                regulator-min-microvolt = <550000>;
                                regulator-max-microvolt = <950000>;
                                regulator-ramp-delay = <12500>;
                                regulator-name = "vdd_cpu_lit_s0";
                                regulator-state-mem {
                                        regulator-off-in-suspend;
                                };
                        };

                        vdd_log_s0: DCDC_REG3 {
                            .................
                        };

                        vdd_vdenc_s0: vdd_vdenc_mem_s0: DCDC_REG4 {
                            .................
                       };
                       .............................
               };
        };
};
```

<!-- cn PDF p.11 -->

デュアルRK806 DTS:

<!-- cn PDF p.11 -->

```text
&pinctrl {
    pmic {
            soc_slppin_gpio: soc_slppin_gpio {
                    rockchip,pins = <0 RK_PA2
                            RK_FUNC_GPIO &pcfg_output_low>;
            };
            soc_slppin_shutdown: soc_slppin_shutdown {
                    rockchip,pins = <0 RK_PA2
                            RK_FUNC_GPIO &pcfg_output_high>;
            };
    };
};

&spi2 {
        status = "okay";
        assigned-clocks = <&cru CLK_SPI2>;
        assigned-clock-rates = <200000000>;
        num-cs = <2>;
        rk806master@0 {
                compatible = "rockchip,rk806";
                spi-max-frequency = <1000000>;
                reg = <0x0>;

                interrupt-parent = <&gpio0>;
                interrupts = <7 IRQ_TYPE_LEVEL_LOW>;
                /* 0: restart PMU;
                 * 1: reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode;
                 * 2: Reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode,
                 *    and simultaneously pull down the RESETB PIN for 5mS before releasing
                 */
                pmic-reset-func = <1>;

                vcc1-supply = <&vcc5v0_sys>;
                vcc2-supply = <&vcc5v0_sys>;
                .................
                vcca-supply = <&vcc5v0_sys>;
                regulators {
                        vdd_gpu_s0: DCDC_REG1 {
                                regulator-always-on;
                                regulator-boot-on;
                                regulator-min-microvolt = <550000>;
                                regulator-max-microvolt = <950000>;
                                regulator-ramp-delay = <12500>;
                                regulator-name = "vdd_gpu_s0";
                                regulator-state-mem {
                                        regulator-off-in-suspend;
                                };
                      };
                        vdd_npu_s0: DCDC_REG2 {
                        .................
                        }；
                        .................
              };
       };
       rk806slave@1 {
                compatible = "rockchip,rk806";
                spi-max-frequency = <1000000>;
                reg = <0x01>;

                interrupt-parent = <&gpio0>;
                interrupts = <7 IRQ_TYPE_LEVEL_LOW>;
                /* 0: restart PMU;
                 * 1: reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode;
                 * 2: Reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode,
                 *    and simultaneously pull down the RESETB PIN for 5mS before releasing
               */
                pmic-reset-func = <1>;

                vcc1-supply = <&vcc5v0_sys>;
                vcc2-supply = <&vcc5v0_sys>;
                .................
                vcca-supply = <&vcc5v0_sys>;

                pwrkey {
                        status = "disabled";
                };
                regulators {
                        vdd_cpu_big1_s0: DCDC_REG1 {
                                regulator-always-on;
                                regulator-boot-on;
                                regulator-min-microvolt = <550000>;
                                regulator-max-microvolt = <950000>;
                                regulator-ramp-delay = <12500>;
                                regulator-name = "vdd_cpu_big1_s0";
                                regulator-state-mem {
                                        regulator-off-in-suspend;
                                };
                        };
                        vdd_cpu_big0_s0: DCDC_REG2 {
                        .................
                        };
                        .................
                };
       };
};
```

<!-- cn PDF p.13 -->

1. SPI ノードの下の rk806 ノードをアタッチし、ステータス = "okay" を設定します。

<!-- cn PDF p.13 -->

2. メインノード: 以下は変更されてはならない。

<!-- cn PDF p.13 -->

```text
compatible = "rockchip,rk806";
spi-max-frequency = <1000000>;
reg = <0x0>;

interrupt-parent = <&gpio0>;
interrupts = <7 IRQ_TYPE_LEVEL_LOW>;
```

<!-- cn PDF p.13 -->

編集可能で、次のピンクセルルール: 割込み式親は、pmic_intのGPIOコントローラーを選択します。割込み式は、そのコントローラ内のピンインデックスと極性を定義します。

<!-- cn PDF p.13 -->

3. pwrkey/gpio: 未使用の場合、ステータス = "disabled" でこれらの DTS ノードを追加します。 ドライバーは有効になりません。 起動エラーログが無視されることがあります。

<!-- cn PDF p.14 -->

```text
pwrkey {
        status = "disabled";
};
```

<!-- cn PDF p.14 -->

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

<!-- cn PDF p.14 -->

Kernel 5.10 設定:上記カーネル5.10 DTSの設定を参照して下さい。

<!-- cn PDF p.14 -->

### 2.3 機能インターフェイス {#23-function-interfaces}

<!-- cn PDF p.14 -->

次のインターフェイスは通常の調整装置をオン/オフ、電圧設定および読書覆います。

<!-- cn PDF p.14 -->

1. 規制当局: `struct regulator *devm_regulator_get_optional(struct device *dev, const char *id)`. dev は現在のデバイスです。 id は DTS -supply プロパティに対応しています。

<!-- cn PDF p.14 -->

2. リリース: void regulator_put (struct の調整装置 *regulator)

<!-- cn PDF p.14 -->

3. 有効:int regulator_enable(struct調整器*調整装置)

<!-- cn PDF p.14 -->

4. 無効:int regulator_disable (structの調整装置*regulator)

<!-- cn PDF p.14 -->

5. 調整電圧をゲット

<!-- cn PDF p.15 -->

`int regulator_get_voltage(struct regulator *regulator)`

<!-- cn PDF p.15 -->

6. 電圧を置いて下さい: `int regulator_set_voltage(struct regulator *regulator, int min_uV, int max_uV)`。 発信者はmin_uV <= max_uVを保障しなければなりません。

<!-- cn PDF p.15 -->

7. 例

<!-- cn PDF p.15 -->

```text
struct regulator *vdd_ana;

vdd_ana = devm_regulator_get_optional(dev, "power");
/* 从dts获取power-supply
   power-supply = <&vcc3v3_lcd0_n> */
regulator_enable(vdd_ana);
regulator_disable(vdd_ana);                         // 关闭vdd_ana
regulator_put(vdd_ana);                             // 释放vdd_ana
```

<!-- cn PDF p.15 -->

## 3. . デバッグ {#3-debugging}

<!-- cn PDF p.15 -->

### 3.1 カーネル {#31-kernel}

<!-- cn PDF p.15 -->

PMIC ドライバーロジックはシンプルで、最終レジスタ設定は中央です。一般的なデバッグエントリは /sys/kernel/debug/regulator です。

<!-- cn PDF p.15 -->

![中国語PDFからオリジナルフィギュア - p.15](/docs/rockchip-rk806-pmic/assets/cn-p015-figure-01.webp)

正当なソース画像コンテンツ(ソース例; 読みやすいクリップされたエッジの断片は推測されません):

```text
console:/ # ls /sys/kernel/debug/regulator/
avcc_1v8_codec_s0         vcc5v0_sys             vdd_0v75_s3
avcc_1v8_s0               vcc5v0_usb             vdd_0v85_s0
avdd1v8_ddr_pll_s0        vcc5v0_usbdcin         vdd_1v8_pll_s0
avdd_0v75_s0              vcc_1v1_nldo_s3        vdd_2v0_pldo_s3
avdd_0v85_s0              vcc_1v8_cam_s0         vdd_cpu_big0_mem_s0
avdd_1v2_cam_s0           vcc_1v8_s0             vdd_cpu_big0_s0
avdd_1v2_s0               vcc_2v8_cam_s0         vdd_cpu_big1_mem_s0
pcie20_avdd0v85           vcc_3v3_s0             vdd_cpu_big1_s0
pcie20_avdd1v8            vcc_3v3_s3             vdd_cpu_lit_mem_s0
pcie30_avdd0v75           vcc_3v3_sd_s0          vdd_cpu_lit_s0
pcie30_avdd1v8            vcc_mipicsi0           vdd_ddr_pll_s0
pldo6_s3                  vcc_mipicsi1           vdd_ddr_s0
reg-dummy-regulator-dummy vcc_mipidcphy0         vdd_gpu_mem_s0
regulator_summary        vccio_1v8_s3           vdd_gpu_s0
supply_map               vccio_sd_s0            vdd_log_s0
vbus5v0_typec             vdd1_1v8_ddr_s3        vdd_npu_mem_s0
vcc12v_dcin               vdd2_ddr_s3            vdd_npu_s0
vcc3v3_lcd0_n             vdd21_0v9_ddr_s3       vdd_vdenc_mem_s0
vcc3v3_pcie30             vdd_0v75_hdmi_edp_s0   vdd_vdenc_s0
vcc5v0_host               vdd_0v75_pll_s0        vddq_ddr_s0
```

*中国PDFからオリジナルフィギュア-p.15*

<!-- cn PDF p.15 -->

/sys/kernel/debug/regulator/regulator_summary

<!-- cn PDF p.16 -->

![中国語PDFからオリジナルフィギュア - p.16](/docs/rockchip-rk806-pmic/assets/cn-p016-figure-01.webp)

正当なソース画像コンテンツ(ソース例; 読みやすいクリップされたエッジの断片は推測されません):

```text
 regulator                    use open bypass opmode  voltage current min max
 regulator-dummy                5 5 0 unknown 0mV 0mA 0mV 0mV
    fe210000.sata-target         1                 0mA 0mV 0mV
    fe210000.sata-phy            1                 0mA 0mV 0mV
    fe210000.sata-ahci           1                 0mA 0mV 0mV
    backlight-power             1                 0mA 0mV 0mV
    regulator-dummy             0                 0mA 0mV 0mV
 vcc12v_dcin                    3 4 0 unknown 12000mV 0mA 12000mV 12000mV
    vcc12v_dcin                  0                 0mA 0mV 0mV
    vcc5v0_sys                  30 30 0 unknown 5000mV 0mA 5000mV 5000mV
       vcc5v0_sys                0                 0mA 0mV 0mV
       vdd_gpu_s0                1 3 0 normal 750mV 0mA 550mV 950mV
          fb000000.gpu-mali      0                 0mA 750mV 950mV
          fb000000.gpu-mali      0                 0mA 0mV 0mV
          vdd_gpu_s0             0                 0mA 0mV 0mV
       vdd_npu_s0                1 1 0 normal 750mV 0mA 550mV 950mV
          vdd_npu_s0             0                 0mA 0mV 0mV
       vdd_log_s0                1 1 0 normal 750mV 0mA 750mV 750mV
          vdd_log_s0             0                 0mA 0mV 0mV
       vdd_vdenc_s0              1 1 0 normal 750mV 0mA 550mV 950mV
          vdd_vdenc_s0           0                 0mA 0mV 0mV
       vdd_gpu_mem_s0            1 3 0 normal 750mV 0mA 675mV 950mV
          fb000000.gpu-mem       0                 0mA 750mV 950mV
          fb000000.gpu-mem       0                 0mA 0mV 0mV
          vdd_gpu_mem_s0         0                 0mA 0mV 0mV
       vdd_npu_mem_s0            1 1 0 normal 750mV 0mA 675mV 950mV
          vdd_npu_mem_s0         0                 0mA 0mV 0mV
       vdd_2v0_pldo_s3           9 9 0 normal 2000mV 0mA 2000mV 2000mV
          vdd_2v0_pldo_s3        0                 0mA 0mV 0mV
          avcc_1v8_s0            1 3 0 unknown 1800mV 0mA 1800mV 1800mV
             avcc_1v8_s0         0                 0mA 0mV 0mV
             pcie20_avdd1v8      0 1 0 unknown 1800mV 0mA 1800mV 1800mV
                pcie20_avdd1v8   0                 0mA 0mV 0mV
             pcie30_avdd1v8      0 1 0 unknown 1800mV 0mA 1800mV 1800mV
                pcie30_avdd1v8   0                 0mA 0mV 0mV
          vdd1_1v8_ddr_s3        1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             vdd1_1v8_ddr_s3     0                 0mA 0mV 0mV
          avcc_1v8_codec_s0      1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             avcc_1v8_codec_s0   0                 0mA 0mV 0mV
          avdd_1v2_cam_s0        1 1 0 unknown 1200mV 0mA 1200mV 1200mV
             avdd_1v2_cam_s0     0                 0mA 0mV 0mV
          avdd_1v2_s0            1 1 0 unknown 1200mV 0mA 1200mV 1200mV
             avdd_1v2_s0         0                 0mA 0mV 0mV
          vcc_1v8_cam_s0         1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             vcc_1v8_cam_s0      0                 0mA 0mV 0mV
          avdd1v8_ddr_pll_s0     1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             avdd1v8_ddr_pll_s0  0                 0mA 0mV 0mV
          vdd_1v8_pll_s0         1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             vdd_1v8_pll_s0      0                 0mA 0mV 0mV
       vdd_vdenc_mem_s0          1 1 0 normal 750mV 0mA 675mV 950mV
          vdd_vdenc_mem_s0       0                 0mA 0mV 0mV
       vdd2_ddr_s3               1 1 0 normal 1100mV 0mA 0mV 0mV
          vdd2_ddr_s3            0                 0mA 0mV 0mV
       vcc_1v1_nldo_s3           6 6 0 normal 1100mV 0mA 1100mV 1100mV
          vcc_1v1_nldo_s3        0                 0mA 0mV 0mV
       avdd_0v75_s0              1 2 0 unknown 750mV 0mA 750mV 750mV
```

*中国PDFのオリジナル図 — p.16*

<!-- cn PDF p.16 -->

各供給のプロパティと電圧値は次のノードから確認できます。

<!-- cn PDF p.16 -->

![中国語PDFからオリジナルフィギュア - p.16](/docs/rockchip-rk806-pmic/assets/cn-p016-figure-02.webp)

正当なソース画像コンテンツ(ソース例; 読みやすいクリップされたエッジの断片は推測されません):

```text
console:/sys/kernel/debug/regulator/vdd_gpu_mem_s0 # ls
bypass_count  fb000000.gpu-mem  mode        vdd_gpu_mem_s0
consumers     force_disable   open_count  voltage
enable        load            use_count
```

*中国PDFのオリジナル図 — p.16*

<!-- cn PDF p.16 -->

### 3.2カーネル 5.10 {#32-kernel-510}

<!-- cn PDF p.16 -->

カーネル 5.10 コマンドを参照してください。

編集ノート: ソース BUCK テーブル状態 0.7125–1.45 しかしリスト 0.5–1.5; NLDO 範囲は 0.5 から始まりますが、最初のリストされた値は 0.5125 です。 解析は 3 つの PWR の CTRL ピンを記述しますが、2 つも述べます。 ピン名は PWRCRTL を使用し、 SPI CLK は O がマークされます。 全ては、分光補正なしで保持されます。 適応前に確認します。

ソースDTSの洞窟:ページ9文字は、`num-cs = <&spi2 {`で終了し、繰り返しSPIプロパティで続いて、ページ12にはフル幅セミコロンも含まれています。 これは直接コンパイル可能な完全なDTSではありません。 これらのソースの問題は推測するのではなく保持されます。 対応するBSPソースから検証してください。 元のセクション3.1見出しは、「カーネル」のみをバージョンなしで述べています。

{% endraw %}
