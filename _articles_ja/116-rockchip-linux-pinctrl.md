---
title: RockchipLinuxのPinctrl:完全なGPIO、IMUXのドライブ強さおよびDTSガイド
description: RockchipLinuxのPinctrl:完全なGPIO、IOMUXのドライブ強さおよびDTSガイド– V1.0.0;Linux 4.19/5.10。
translation_key: 116-rockchip-linux-pinctrl
slug: 116-rockchip-linux-pinctrl
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- ピンクセル
- GPIO
- IOMUX
excerpt: RockchipLinuxのPinctrl:完全なGPIO、IOMUXのドライブ強さおよびDTSガイド– V1.0.0;Linux 4.19/5.10。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

このガイドは、承認された一般的なベースラインとして中国語V1.0.0を使用してPIN-CTRLとDTSをカバーし、追加の材料を翻訳します。 中国ID RK-KF-YF-200; 英語ID RK-KF-YF-136。 範囲: RK3568/RK3399/RK3368/RK3288/PX30/RK3128/RK3126/RV1126; Linux-5.10 RK3588/RV1106。 プラットフォーム参照のみ:実際のArmSoMボードピン、VCCIO、SDK/BSP、カーネル、TRMを検証します。ハードウェア検証はありません。このバージョンでは、英語PDFオリジナル図を使用しています。

> 機密保持:中国/ポートのピンのインデックスは0–7です。英語は0–31と言います。 中国語はRK3399の前のmAおよびRK1808の後のレベルを言います; 英語はmAの前にRK1808およびRK3399からのレベル言う。 体は中国語を保ち、チップの動作を確認していません。特定のTRMとドライバーに相談してください。 中国語のみドライバー詳細、SMT、初期移行、PWM、FAQ 4.2/4.3 は翻訳済みです。 ソースロックチップ、ピン(単一)、2cm0とinit/defaultの括弧は、無声で修正されていないままです。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)

## 1 ピンネームルール {#1-pin-naming-rules}

RockchipピンIDは、コントローラ(バンク)、ポート、ピンインデックスで構成されています。

### 1.1 GPIOの {#11-gpio}

GPIO コントローラーの数が等しいバンクの数。 ポートは A、B、C および D です; ポートのピンのインデックスは 0、1,2、3、4、5、6 または 7. たとえば、RK3588-TRM.pdf の状態の第 20 GPIO の章: 5 つの GPIO があります (GPIO0 に PD_PMU、GPIO1/GPIO2/GPIO3/GPIO4 に PD_BUS8989898989898989898989898989 。 5 つのコントローラーは、それぞれ 32 IO を制御します。 GPIO は、GPIO の動作を設定します。 GPIO ポートは、GPIO ポートは、GPIO の動作を設定します。

### 1.2 免疫 {#12-iomux}

Rockchip ピンは複数の機能を提供できます。 1 つのコントローラーの代替ピン ルートは通常 m0、m1、m2 などと呼ばれます。例えば、2 つのルートを持つ I2C コントローラーに 2cm0 と i2cm1 (保持されるソースの綴り) があります。Pinmux は GRF/PMUGRF に残り、RK3588 で IOC を呼び出します。 RK3588 の例:

```text
BUS_IOC_GPIO1B_IOMUX_SEL_H
Address: Operational Base + offset (0x002C)
gpio1b7_sel
4'h0: GPIO
4'h2: MIPI_CAMERA2_CLK_M0
4'h3: SPDIF1_TX_M0
4'h4: PCIE30X2_PERSTN_M3
4'h5: HDMI_RX_CEC_M2
4'h6: SATA2_ACT_LED_M1
4'h9: I2C5_SDA_M3
4'ha: UART1_RX_M1
4'hb: PWM13_M2
```

RK3588 I2C5 IOMUXは以下に示します。

![RK3588 I2C5ルーティング、英語ソース図](/docs/rockchip-linux-pinctrl/assets/en-p006-figure-01.webp)

※RK3588 I2C5ルーティング、英語ソース図*

複数のルートでは、より柔軟なハードウェア設計が可能になります。1.8V または 3.3V で動作する周辺機器では、異なる VCCIO 電圧ドメインのピンを選択することができます。注記: ルート選択レジスタの設定は、TX タイプピンではなく、RX タイプのピンに影響します。

### 1.3 プル {#13-pull}

Rockchip IO PAD bias は、通常、`bias-disable`、`bias-pull-up`、`bias-pull-down` の 3 つのモードをサポートしています。 IO PAD で構成をプルし、GPIO と IOMUX の両方モードで適用します。

### 1.4 ドライブ・ストリクス {#14-drive-strength}

IO PADドライブの強度は、プロセス技術に依存します。 中国のソースは、RK3399 が mA の強度を構成する前にチップスを言います。RK1808 のチップは、一般的に、数値はレジスタ設定であるレベルを使用します。 RK3588 TRMは、次のGPIO0_C7例(gpio0c7_ds、GPIO0C7 DS制御ドライバの強度選択を与えます):

```text
3'b000: 100ohm
3'b100: 66ohm
```

残りの強さとドライバーレベルのマッピングは次の通りです。

```text
3'b010: 50ohm
3'b110: 40ohm
3'b001: 33ohm
3'b101: 25ohm

3'b000: Level0
3'b100: Level4
3'b010: Level2
3'b110: Level6
3'b001: Level1
3'b101: Level5
```

DTSでは、`drive-strength=<5>;`はレベル5を選択し、`3'b101`をレジスタに書きます。

### 1.5 SMT (サミットトリガー) {#15-smt-schmitt-trigger}

ほとんどのRockchipは、デフォルトで無効にされたIO PAD SMTをサポートしています。 エッジジッタを抑制し、VIH / VIL電圧間隔を広くし、信号安定性を向上させます。 I2C SCL / SDAは、通常、SMTをデフォルトで有効にします。

## 2 ドライバー導入 {#2-driver-introduction}

Rockchipのピニカルは、Pinctrlドライバ(`drivers/pinctrl/pinctrl-rockchip.c`)とGPIOドライバ(`drivers/gpio/gpio-rockchip.c`)で構成されています。 ピニクルは、主力ドライバーであり、PINMUX、PINCONF、GPIO用のIO操作をexposes。 GPIOドライバは、GPIOおよびIRQを含むgpioチップ機能を実行しています。

### 2.1 ピンクサールロックチップ {#21-pinctrl-rockchip}

`//TO-DO` — ソースは実装の詳細はここに提供していません。

### 2.2 gpio-rockchip {#22-gpio-rockchip}

`//TO-DO` — ソースは実装の詳細はここに提供していません。

## 3 DTS導入 {#3-dts-introduction}

Rockchip DTS は通常、最後のノードとして soc.dtsi の pinctrl ノードを、例えば rk3588s.dtsi に置きます。

ピンクセルノードは、標準プラットフォームデバイスではなく、regがありません。そのレジスタベースは`rockchip,grf=<&grf>;`を介して供給されます。ドライバは、IOMUXとPINCONFを構成するために、このベースにオフセットを追加します。 GPIOはgpioノードのregアドレスを使用します。例:`arch/arm64/boot/dts/rockchip/rk3588s.dtsi`。

```text
{
    pinctrl: pinctrl {
        compatible = "rockchip,rk3588-pinctrl";
        rockchip,grf = <&ioc>;
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;

        gpio0: gpio@fd8a0000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfd8a0000 0x0 0x100>;
            interrupts = <GIC_SPI 277 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO0>, <&cru DBCLK_GPIO0>;

            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };

        gpio1: gpio@fec20000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfec20000 0x0 0x100>;
            interrupts = <GIC_SPI 278 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO1>, <&cru DBCLK_GPIO1>;

            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };

        gpio2: gpio@fec30000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfec30000 0x0 0x100>;
            interrupts = <GIC_SPI 279 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO2>, <&cru DBCLK_GPIO2>;

            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };

        gpio3: gpio@fec40000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfec40000 0x0 0x100>;
            interrupts = <GIC_SPI 280 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO3>, <&cru DBCLK_GPIO3>;
            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };

        gpio4: gpio@fec50000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfec50000 0x0 0x100>;
            interrupts = <GIC_SPI 281 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO4>, <&cru DBCLK_GPIO4>;

            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };
    };
};
```

`arch/arm64/boot/dts/rockchip/rk3588s-pinctrl.dtsi` は rk3588s.dtsi にも含まれています。

### 3.1 ピンクセルインスタンスを作成する {#31-create-pinctrl-instances}

rk3588s-pinctrl.dtsiは既にすべてのRK3588s IOMUXインスタンスを列挙しています。モジュールは通常新しいものを作成する必要はありません。新しいインスタンスは、次の規則に従う必要があります。

1. ピンクセルノードの下に配置します。

2. 関数+グループフォームに追加します。

3. 関数 + グループ形式は:

```text
function {
    group {
        rockchip,pin = <bank gpio func &ref>;
    };
};
```

4. 基本DTSルールに従う。

### 3.2 参照ピンカル {#32-reference-pinctrl}

モジュールは、ピンクセルの名前とピンクセル-0 をピンクセルで参照し、モジュールをピンクセルドライバにリンクします。 RK3588 uart2 の例:

```text
{
    uart2: serial@feb50000 {
        compatible = "rockchip,rk3588-uart", "snps,dw-apb-uart";
        reg = <0x0 0xfeb50000 0x0 0x100>;
        interrupts = <GIC_SPI 333 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru SCLK_UART2>, <&cru PCLK_UART2>;
        clock-names = "baudclk", "apb_pclk";
        reg-shift = <2>;
        reg-io-width = <4>;
        dmas = <&dmac0 10>, <&dmac0 11>;
        pinctrl-names = "default";
        pinctrl-0 = <&uart2m1_xfer>;
        status = "disabled";
    };
};
```

uart2m1_xferは、ピンキールグループです。モジュールは複数のグループを同時に参照することができます。 RK3588 pdm1の例:

```text
{
    pdm1: pdm@fe4c0000 {
        compatible = "rockchip,rk3588-pdm";
        reg = <0x0 0xfe4c0000 0x0 0x1000>;
        clocks = <&cru MCLK_PDM1>, <&cru HCLK_PDM1>;
        clock-names = "pdm_clk", "pdm_hclk";
        assigned-clocks = <&cru MCLK_PDM1>;
        assigned-clock-parents = <&cru PLL_AUPLL>;
        dmas = <&dmac1 4>;
        dma-names = "rx";
        power-domains = <&power RK3588_PD_AUDIO>;
        pinctrl-names = "default";
        pinctrl-0 = <&pdm1m0_clk
                 &pdm1m0_clk1
                 &pdm1m0_sdi0
                 &pdm1m0_sdi1
                 &pdm1m0_sdi2
                 &pdm1m0_sdi3>;
/* 等同于如下写法 */
/*
 *      pinctrl-0 = <&pdm1m0_clk>,
 *                  <&pdm1m0_clk1>,
 *                  <&pdm1m0_sdi0>,
 *                  <&pdm1m0_sdi1>,
 *                  <&pdm1m0_sdi2>,
 *                  <&pdm1m0_sdi3>;
 */
        #sound-dai-cells = <0>;
        status = "disabled";
    };
};
```

pinctrl-name は複数の state をサポートしています。Pinctrl は 4 つの標準状態を定義します。

```text
#define PINCTRL_STATE_DEFAULT "default"
#define PINCTRL_STATE_INIT "init"
#define PINCTRL_STATE_IDLE "idle"
#define PINCTRL_STATE_SLEEP "sleep"
```

"init" はドライバープローブ中に適用されます。プローブの後には、デフォルトに戻す可能性があります。 ソース括弧は、プローブが別の状態を選択した場合、それは "init" に戻って切り替えることはありません。 このワーディングは検証のために保持されます。 ピンクセルの名前をカスタマイズでき、ドライバによって一致して解析する必要があります。 RK3588 pwm4 例:

```text
{
    pwm4: pwm@febd0000 {
        compatible = "rockchip,rk3588-pwm", "rockchip,rk3328-pwm";
        reg = <0x0 0xfebd0000 0x0 0x10>;
        #pwm-cells = <3>;
        pinctrl-names = "active";
        pinctrl-0 = <&pwm4m0_pins>;
        clocks = <&cru CLK_PWM1>, <&cru PCLK_PWM1>;
        clock-names = "pwm", "pclk";
        status = "disabled";
    };
};
```

## 4 よくある質問 {#4-faq}

### 4.1 ユーザースペースから IOMUX の設定 {#41-configure-iomux-from-userspace}

iomuxは、ロックチップピンキーセルデバイスでioctlを使用するgccビルドバイナリで、現在のIOMUX値を設定または読みます。 ビルド:

```text
gcc tools/testing/selftests/rkpinctrl/iomux.c -o iomux
```

使用法例:GPIO0_B7を func1 に置きます。

```text
[root@RK3588:/]# iomux 0 15 1
```

例: 現在の GPIO0_B7 IOMUX 値を読みます。

```text
[root@RK3588:/]# iomux 0 15
mux get (GPIO0-15) = 1
```

### 4.2 GPIOレベルを設定する {#42-set-a-gpio-level}

GPIOは特定のモジュールに属していないが、代わりに、起動時にできるだけ早く高または低レベルを必要とする電源スイッチとして機能するかもしれません。 通常、固定電圧調整器またはGPIOによって切り替えられた1のために使用される「調整」を使用してください。 例:GPIO2_A1を高に設定します。

```text
/ {
    foo_name: foo-name {
        compatible = "regulator-fixed";
        pinctrl-names = "default";
        pinctrl-0 = <&gpio_foo>;
        regulator-name = "vcc-foo";
        regulator-always-on;
    };
};

&pinctrl {
    gpio-foo {
        gpio_foo: gpio-foo {
            rockchip,pins = <2 RK_PA1 RK_FUNC_GPIO &pcfg_output_high>;
        };
    };
};
```

### 4.3 モジュール pinctrl-0 に効果がありません {#43-module-pinctrl-0-has-no-effect}

モジュールは通常、デフォルト IOMUX または IOCONFIG を構成する pinctrl-name と pinctrl-0 を使用しますが、これらのプロパティはすべてのノードに無差別に追加できません。 driver_probe_device によって呼び出されるモジュールはそれらを使うことができます。デバッグのために、呼び出しを検査するために `drivers/base/dd.c` で pinctrl_bind_pins にログインします。

{% endraw %}
