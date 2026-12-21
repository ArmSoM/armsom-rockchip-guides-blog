---
title: 'Rockchip GPIO 開発者ガイド: カーネル、U-Boot、デバッグ、サスペンド、および割り込み'
description: IO ドメイン、DTS、ドライバー コード、U-Boot、sysfs、ウェイクアップ、デバッグ ツール、FAQ をカバーする完全な GPIO リファレンス。
translation_key: 068-rockchip-gpio
slug: 068-rockchip-gpio
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- Rockchip
- GPIO
- Uブート
- RK3588
- RK3399
keywords: ArmSoM Rockchip GPIO IOMUX U-Boot
excerpt: IO ドメイン、DTS、ドライバー コード、U-Boot、sysfs、ウェイクアップ、デバッグ ツール、FAQ をカバーする完全な GPIO リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip GPIO 開発者ガイド: カーネル、U-Boot、デバッグ、サスペンド、および割り込み

この記事は、42 ページの中国語 V1.0.1 ソースに完全に従っています。英語とロシア語はその技術内容を完全に翻訳しています。対応する英語 PDF は提供されていません。3 言語すべてで 17 のオリジナルの中国語 PDF 図が使用されています。これらの図内の既存の英語ラベルはそのまま維持されます。これらは英語の情報源に由来するとは主張されていません。コード、コマンド、コメント、ログはソース言語を保持します。キャプションはローカライズされています。

ソースのアプリケータテーブルは、すべてのRockchipプラットフォームを言いますが、個々の例では、RK3399、RK3588 Android12、RV1103 / RV1106、RV1108、およびその他の異なるプラットフォームに関心を寄せています。 これはArmSoMプラットフォームのリファレンスです。 実際のボード、SOC、SDK/BSP、カーネル/U-Bootバージョン、ピンのマルチプレックスおよび供給を確認します。 ボードやバージョン毎にサポートを差し控えないでください。 ソースは単一のカーネルバージョンを供給しません。例として、カーネル-5.10とAndroidの設定を記述しています。 いいえArmSoMハードウェア検証が行われました。すべてのログと例はソースから来ます。

**ハードウェア リスク:** IO ドメインの電圧の不一致により、ピンが損傷する可能性があります。レジスタへの直接書き込み、GPIO 出力、クロック制御、サスペンド設定は、周辺機器、システム、電源に影響を与える可能性があります。コマンド、パッチ、ハードウェア操作は実行されませんでした。参照されたコードおよびパッチ内の作成者、ライセンス、テクニカル コミット メタデータは保持されます。

| ソースチップセットの範囲 |
|---|
| すべての Rockchip プラットフォーム |

ソースの警告、抽出修復、および章のチェックについては、を参照してください。
[編集メモ](/docs/rockchip-gpio/EDITORIAL-NOTES.md)。 [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source CN PDF p.4, block 0 -->

## 1. . IOドメイン {#1-io-domain}

<!-- Source CN PDF p.4, block 1 -->

一般的な IO 出力レベルには、1.8v、3.0v、および 3.3v があります。出力電圧は、ハードウェア電源によって決定される IO のパワードメイン電圧に依存します。

<!-- Source CN PDF p.4, block 2 -->

io-domain は、IO パワードメイン レジスタのソフトウェア設定です。実際のハードウェア電源と一致しない場合、そのドメイン内の IO が制御不能になり、誤った信号または非準拠の信号が生成される可能性があります。 IO の動作が異常で、その多重化は正しく、他のユーザーが要求していないにもかかわらず、測定された信号が間違ったままであるか、ソフトウェアが高/低出力レベルを設定できない場合は、対応するパワードメイン レジスタを確認してください。詳細な io-domain 開発ガイドについては、SDK に付属のドキュメントを参照してください。

<!-- Source CN PDF p.4, block 3 -->

Android SDK ドキュメントのパス: `RKDocs\common\IO-Domain`

<!-- Source CN PDF p.4, block 4 -->

Linux SDK ドキュメントのパス: `docs\cn\Common\IO-DOMAIN`

<!-- Source CN PDF p.4, block 5 -->

注: 一部の SDK には、io-domain 開発ドキュメントが含まれていません。以下の手順に従うか、FAE の適切な連絡先を通じて入手してください。

<!-- Source CN PDF p.4, block 6 -->

RK3588、RK3562、RV1106、RV1103などの新しいRKチップに特に注目してください。 ソースによると、それらはio_domainsのソフトウェア構成を必要としません。 チップは自動的に電圧ドメインに適応します。 チェックするには、デフォルトのEVBファームウェアを構築し、カーネルコンパイル中に保存された隠された`.xxx.dtb.dts.tmp`ファイルを検査します。 その一時的なファイルがない場合は、ソフトウェア設定されていない場合は、ドメインの設定は必須ではありません。

<!-- Source CN PDF p.4, block 7 -->

### 1.1 カーネルの設定 {#11-kernel-configuration}

<!-- Source CN PDF p.4, block 8 -->

たとえば、RK3399 を使用して、その TRM の GRM/PMUGRF 章を開き、VSEL、ボルセル、Vsel などのキーワードを検索して、io-domain レジスタを見つけます。

<!-- Source CN PDF p.5, block 9 -->

![中国産の原料、p.5の技術的な図](/docs/rockchip-gpio/assets/cn-p05-figure1.webp)

※中国製本所の技術的な図、PDF p.5.*

`GRF_IO_VSEL` — アドレス: 運用ベース+オフセット(`0x0e640`)

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 31:16 | RW | 0x0000 | write_enable:bit0~15 書き込み可能。bit16=1 の場合、ソフトウェアはビット0 を書くことができます。bit16=0 の場合、ソフトウェアはビット1を書けます。ビット17=1 の場合、ビット17=0 では、ビット1 がビット1 を書くことはできません。 ......ビット31=1 の場合、ソフトウェアはビット15 を書くことができます。ビット31=0 の場合、ソフトウェアはビット1 を書くことができません。 |
| 15:4 | RO | 0x0 | 予約済み |
| 3 | RW | 0x0 | gpio1830_gpio4cd_ms: 1'b0: IO ドメインは 3.0V で動作します。1'b1: IO ドメインは 1.8V で動作します。 |
| 2 | RW | 0x0 | sdmmc_gpio4b_ms: 1'b0: IO ドメインは 3.0V で動作します。1'b1: IO ドメインは 1.8V で動作します。 |
| 1 | RW | 0x0 | audio_gpio3d4a_ms: 1'b0: IO ドメインは 3.0V で動作します。1'b1: IO ドメインは 1.8V で動作します。 |
| 0 | RW | 0x0 | bt656_gpio2ab_ms: 1'b0: IO ドメインは 3.0V で動作します。1'b1: IO ドメインは 1.8V で動作します。 |

<!-- Source CN PDF p.5, block 10 -->

![中国産の原料、p.5の技術的な図](/docs/rockchip-gpio/assets/cn-p05-figure2.webp)

※中国製本所の技術的な図、PDF p.5.*

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 9 | RW | 0x1 | pmu1830_vol: PMU IO 1.8V/3.0V 選択。 0: IO ドメインは 3.0V で動作します。 1: IO ドメインは 1.8V で動作します。 |

<!-- Source CN PDF p.5, block 11 -->

キーワードでレジスタを配置した後、回路図内のピンに対応する供給を確認してください。例えば、gpio2ピンの行全体が正しく制御できないとします。

<!-- Source CN PDF p.6, block 12 -->

![中国産出先の技術的な図、p.6](/docs/rockchip-gpio/assets/cn-p06-figure1.webp)

※中国製本所の技術的な図、PDF p.6.*

<!-- Source CN PDF p.6, block 13 -->

このピンの行は、APIO2 供給を使用します。SDK カーネルディレクトリでは、`kernel/Documentation/devicetree/bindings/power/rockchip-io-domain.txt` を開きます。 APIO2 の供給のソフトウェア定義を詳しく説明します。

<!-- Source CN PDF p.6, block 14 -->

```text
Possible supplies for rk3399:
- bt656-supply: The supply connected to APIO2_VDD.
- audio-supply: The supply connected to APIO5_VDD.
- sdmmc-supply: The supply connected to SDMMC0_VDD.
- gpio1830 The supply connected to APIO4_VDD.
Possible supplies for rk3399 pmu-domains:
- pmu1830-supply:The supply connected to PMUIO2_VDD.
```

<!-- Source CN PDF p.6, block 15 -->

io_domain の dts ディレクトリを検索して、次の情報を検索します。

<!-- Source CN PDF p.6, block 16 -->

```text
&io_domains {
    status = "okay";
    bt656-supply = <&vcc1v8_dvp >;
    audio-supply = <&vcca1v8_codec>;
    sdmmc-supply = <&vcc_sdio>;
    gpio1830-supply = <&vcc_3v0>;
};
```

<!-- Source CN PDF p.6, block 17 -->

対応するソフトウェア供給設定がハードウェアにマッチすることを確認します。

<!-- Source CN PDF p.6, block 18 -->

```text
bt656-supply = <&vcc1v8_dvp>;
```

<!-- Source CN PDF p.6, block 19 -->

デバッグノード情報を特定します。

<!-- Source CN PDF p.6, block 20 -->

```text
console:/ # cat sys/kernel/debug/regulator/regulator_summary
```

<!-- Source CN PDF p.7, block 21 -->

スキーマチックに合意した場合にのみ、1.8Vの設定が正しいです。もしそれが異なる場合は、設定を一致させるために変更します。

<!-- Source CN PDF p.7, block 22 -->

### 1.2 Uボット構成 {#12-u-boot-configuration}

<!-- Source CN PDF p.7, block 23 -->

U-Bootのrkdevelopブランチにio-domain設定を追加する`RKDocs/rk3399/Rockchip_RK3399_Developer_Guide_Android7.1_Software_CN&EN.pdf`のセクション9.13を参照してください。 この機能は、次の問題が解決します。

<!-- Source CN PDF p.7, block 24 -->

これにより、U-Boot の不正な io-domain 設定によって引き起こされる不正な IO レベルまたは iomux の構成不能が修正されます。 U-Boot で io-domain 設定がないと、チップはカーネルが正しい DTS 構成をロードするまで (約 3 ～ 4 秒) デフォルトを使用します。 io-domain が 3.0V に接続されているが、そのデフォルト設定が 1.8V である場合、電圧の不一致により RK3399 IO が損傷する可能性があります。

<!-- Source CN PDF p.7, block 25 -->

カーネル io-domain を構成し、U-Boot とカーネルに次の 2 つのコミット (`u-boot/drivers/power/rockchip-io-domain.c`) が含まれていることを確認します。

<!-- Source CN PDF p.7, block 26 -->

```text
u-boot：
commit 5a4e354a116b45b8ac2311aaa3464a7e88cd13d5
Author: Jianqun Xu <jay.xu@rock-chips.com>
Date: Thu Mar 19 15:38:19 2020 +0800
power: support rockchip io-domain set
This patch should work with kernel dtb node property - "uboot-set" in io-domain node or pmu-io-domain node.
Change-Id: I86fa43d234091310ee08978ec42f5895fb010a8c
Signed-off-by: Jianqun Xu <jay.xu@rock-chips.com>
Signed-off-by: Wenping Zhang <wenping.zhang@rock-chips.com>
kernel：
commit f95ad65aabffa7450ff90a0dd4778cd5500de937
Author: Jianqun Xu <jay.xu@rock-chips.com>
Date: Fri Mar 20 09:52:57 2020 +0800
arm64: dts: rockchip: add 'uboot-set' in io-domain node for rk3399.
Add 'uboot-set' for io-domain node, which used by u-boot board init to set io domain.
Change-Id: Ia897e240c04d0b362551952278dadc8b4f2a8f2f
Signed-off-by: Jianqun Xu <jay.xu@rock-chips.com>
Signed-off-by: Wenping Zhang <wenping.zhang@rock-chips.com>
```

<!-- Source CN PDF p.7, block 27 -->

## 2. . カーネルでGPIOを開発 {#2-developing-gpio-in-the-kernel}

<!-- Source CN PDF p.7, block 28 -->

この章では、カーネルでの GPIO 開発の構成と方法を紹介します。

<!-- Source CN PDF p.7, block 29 -->

### 2.1 GPIO の多重化 {#21-gpio-multiplexing}

<!-- Source CN PDF p.7, block 30 -->

DTS 構成

<!-- Source CN PDF p.8, block 31 -->

次の構成は、例えば、RK3588 Android12 を使用します。 gpio3b7 を操作するには、DTS で `enable-gpios = <&gpio3 RK_PB7 GPIO_ACTIVE_HIGH>` を設定します。 カーネルが起動し、GPIO として利用できなくなった前に、ピンが複数の関数にマルチプレックスされるのを防ぐには、 pinctrl-names と pinctrl-0 を使用して GPIO 機能を選択します。 IO の割込みを要求するには、gpio3b6 は、Schmitt-trigger 入力として設定を説明します。

<!-- Source CN PDF p.8, block 32 -->

```text
/{
    gpio_demo: gpio-demo {
        status = "okay";
        compatible = "rockchip,gpio-demo";
        enable-gpios = <&gpio3 RK_PB7 GPIO_ACTIVE_HIGH>;
        irq-gpios = <&gpio3 RK_PB6 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&gpio_pin &gpio_irq>;
    };
};
&pinctrl {
    gpio-pin {
        gpio_pin: gpio-pin {
            // Configure gpio3b7 iomux to GPIO
            rockchip,pins = <3 RK_PB7 RK_FUNC_GPIO &pcfg_pull_none>;
        };
    };
    gpio-irq {
        gpio_irq: gpio-irq {
            // Configure gpio3b6 iomux to GPIO and schmidt input mode
            rockchip,pins = <3 RK_PB6 RK_FUNC_GPIO &pcfg_pull_none_smt>;
        };
    };
};
```

<!-- Source CN PDF p.8, block 33 -->

pinctrl-0 によって参照されるノードは、次の規則に従う必要があります。

<!-- Source CN PDF p.8, block 34 -->

これらは pinctrl ノードの下にあり、関数 + グループ構造を使用し、他の基本的な DTS ルールに従う必要があります。関数+グループの形式は次のとおりです。

<!-- Source CN PDF p.8, block 35 -->

```text
function {
    group {
        rockchip,pin = <gpiobank gpionum iomuxfunc &config>;
    };
};
```

<!-- Source CN PDF p.8, block 36 -->

iomuxfunc は、複数の関数を指定します。RK_FUNC_GPIO は GPIO を選択します。設定セットプルアップ、プルダウン、Schmitt-trigger 入力モードとドライブ強度を設定します。SDK ファイル rockchip-pinconf.dtsi を参照してください。RK は、DTS ピンクサー ノードの利用可能な構成を次のようにリストします。

<!-- Source CN PDF p.8, block 37 -->

```text
&pinctrl {
    pcfg_pull_up: pcfg-pull-up {
        bias-pull-up;
    };
    pcfg_pull_down: pcfg-pull-down {
        bias-pull-down;
    };
    pcfg_pull_none: pcfg-pull-none {
        bias-disable;
    };
    pcfg_pull_none_smt: pcfg-pull-none-smt {
        bias-disable;
        input-schmitt-enable;
    };
    pcfg_pull_none_drv_level_0: pcfg-pull-none-drv-level-0 {
        bias-disable;
        drive-strength = <0>;
    };
    ......
    pcfg_output_high: pcfg-output-high {
        output-high;
    };
    ......
    pcfg_output_low: pcfg-output-low {
        output-low;
    };
    ......
};
```

<!-- Source CN PDF p.9, block 39 -->

ここでは、`drive-strength = <2>` はドライブ強度レベル 2 を選択しているので、2 はドライブ強度レジスタに書かれています。 RK3588 では、TRM は、次の図で gpio2a0 ドライブ強度レベルをリストします。レベル 2 は 50 オーム を表します。

<!-- Source CN PDF p.10, block 40 -->

![中国産の原料、p.10の技術的な図](/docs/rockchip-gpio/assets/cn-p10-figure1.webp)

*中国の情報源からの技術図、PDF p.10.*

RK3588 TRMの特長

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 2:0 | RW | 0x6 | gpio2a0_ds:GPIO2A0 DS制御、ドライバー強さの選択。3'b000:100ohm;3'b001:66ohm;3'b010:50ohm;3'b011:40ohm;3'b100:33ohm;3'b101:25ohm。 |

<!-- Source CN PDF p.10, block 41 -->

ユーザードライバーコード

<!-- Source CN PDF p.10, block 42 -->

RK3588 Android12 を例に使用して、DTS が構成されると、その設定を GPIO で動作させるように読み取ります。次の機能を使用して GPIO をリクエストし、操作できます。

<!-- Source CN PDF p.10, block 43 -->

```text
// Get the GPIO device. If multiple devices are used, the index parameter must be included
struct gpio_desc *gpiod_get(struct device *dev, const char *con_id,
                    enum gpiod_flags flags)
struct gpio_desc *gpiod_get_index(struct device *dev,
                      const char *con_id, unsigned int idx,
                      enum gpiod_flags flags)
// Release the GPIO device
void gpiod_put(struct gpio_desc *desc)
void gpiod_put_array(struct gpio_descs *descs)
// Set gpio input/output
int gpiod_direction_input(struct gpio_desc *desc)
int gpiod_direction_output(struct gpio_desc *desc, int value)
// Get/Set gpio value
int gpiod_get_value(const struct gpio_desc *desc);
void gpiod_set_value(struct gpio_desc *desc, int value);
//Get the GPIO IRQ interrupt number
int gpiod_to_irq(const struct gpio_desc *desc)
......
```

<!-- Source CN PDF p.10, block 44 -->

ユーザー ドライバーの GPIO オペレーション コードの例:

<!-- Source CN PDF p.10, block 45 -->

```text
// SPDX-License-Identifier: GPL-2.0
/*
 * Copyright (c) 2020 Rockchip Electronics Co. Ltd.
 *
 * Author:Johnny Shi <nengqiang.shi@rock-chips.com>
 */
/* The following code is based on the RK3588 Android 12 platform */
#include <linux/gpio/consumer.h>
#include <linux/interrupt.h>
#include <linux/kernel.h>
#include <linux/math64.h>
#include <linux/module.h>
#include <linux/of_graph.h>
#include <linux/phy/phy.h>
#include <linux/platform_device.h>
static irqreturn_t irq_demo_handler(int irq, void *dev_id)
{
    printk("------irq_demo------\n");
    return IRQ_HANDLED;
}
static int gpio_demo_probe(struct platform_device *pdev)
{
    struct gpio_desc *enable_gpio, *irq_gpio;
    int irq;
    int ret;
    printk("------gpio_demo_probe------\n");
    // Get the gpio3b7 pin and set it as output
    enable_gpio = devm_gpiod_get_index(&pdev->dev, "enable", 0, GPIOD_OUT_HIGH);
    if (IS_ERR(enable_gpio)) {
        ret = PTR_ERR(enable_gpio);
         dev_err(&pdev->dev, "failed to request enable GPIO: %d\n", ret);
        return ret;
    }
    // Get the gpio3b6 pin and set it as input
    irq_gpio = devm_gpiod_get_index(&pdev->dev, "irq", 0, GPIOD_IN);
    if (IS_ERR(irq_gpio)) {
        ret = PTR_ERR(irq_gpio);
         dev_err(&pdev->dev, "failed to request irq GPIO: %d\n", ret);
        return ret;
    }
    // Get the gpio3b6 IRQ interrupt number and request IRQ
    irq = gpiod_to_irq(irq_gpio);
    ret = request_irq(irq, irq_demo_handler, IRQF_TRIGGER_FALLING, "demo_irq", NULL);
    if (ret) {
         dev_err(&pdev->dev, "failed to request IRQ: %d\n", ret);
        return ret;
    }
    // Set gpio3b7 pin output high
    gpiod_set_value(enable_gpio, 1);
    return 0;
}
static const struct of_device_id gpio_demo_of_match[] = {
    { .compatible = "rockchip,gpio-demo" },
    {}
};
static struct platform_driver gpio_demo_driver = {
    .driver = {
        .name = "gpio-demo",
        .of_match_table = of_match_ptr(gpio_demo_of_match),
    },
    .probe = gpio_demo_probe,
// .remove = gpio_demo_remove,
};
module_platform_driver(gpio_demo_driver);
MODULE_DESCRIPTION("Rockchip gpio demo driver");
MODULE_LICENSE("GPL v2");
```

<!-- Source CN PDF p.12, block 49 -->

DTSによると、ユーザドライバは`devm_gpiod_get_index(&pdev->dev, "enable", 0, GPIOD_OUT_HIGH)`を使用してgpio3b7を取得します。 DTSのGPIO_ACTIVE_HIGHは、アクティブハイ極性を設定し、GPIOD_OUT_HIGHは出力としてgpio3b7を初期化します。 `gpiod_set_value(enable_gpio, 1)`はgpio3b7を駆動します。 上記のようにIRQを要求するには、まず`devm_gpiod_get_index(&pdev->dev, "irq", 0, GPIOD_IN)`でgpio3b6を取得し、入力として初期化します。 リクエストIRQを`gpiod_to_irq(irq_gpio)`と`request_irq(irq, irq_demo_handler, IRQF_TRIGGER_FALLING, "demo_irq", NULL)`を通して987007789と9870047004789を経由して、INTを呼び出します。

<!-- Source CN PDF p.12, block 50 -->

### 2.2 GPIO 入出力 {#22-gpio-input-and-output}

<!-- Source CN PDF p.12, block 51 -->

DTS では、デフォルトで pinctrl-name を設定し、GPIO プロパティを pcfg_output_high または pcfg_output_low に設定して、直接高または低出力に出力します。ドライバーは、読み込まれたときに pinctrl-0 の GPIO プロパティを自動的に適用します。

<!-- Source CN PDF p.12, block 52 -->

たとえば:

<!-- Source CN PDF p.12, block 53 -->

```text
imx415: imx415@1a {
    compatible = "sony,imx415";
    reg = <0x1a>;
    clocks = <&cru CLK_MIPI_CAMARAOUT_M1>;
    clock-names = "xvclk";
    pinctrl-names = "default";
- pinctrl-0 = <&mipim0_camera1_clk>;
+ pinctrl-0 = <&mipim0_camera1_clk &test_gpio>; //添加一个test_gpio
    power-domains = <&power RK3588_PD_VI>;
    ......
}
&pinctrl {
    test {
        test_gpio: test-gpio {
            //GPIO3_B1配置为高电平输出，也可以配置为pcfg_output_low，低电平输出。
            rockchip,pins = <3 RK_PB1 RK_FUNC_GPIO &pcfg_output_high>;
        };
    };
}
```

<!-- Source CN PDF p.13, block 55 -->

GPIO入力の場合、pcfg_pull_none または pcfg_pull_none_smt は一般的に十分です。

<!-- Source CN PDF p.13, block 56 -->

### 2.3 IO多重化を動的に変更する {#23-dynamically-changing-io-multiplexing}

<!-- Source CN PDF p.13, block 57 -->

IO ピンの多重化は、例えば、カーネルの実行と別の間に通常の GPIO として 1 つのフェーズで UART として機能することができます。次の構成は、RK3588 アンドロイド12 を例に使用します。

<!-- Source CN PDF p.13, block 58 -->

DTS 構成

<!-- Source CN PDF p.13, block 59 -->

カーネルによって定義された 4 つの状態に加えて、pinctrl-names でカスタム状態を指定できます。デフォルトの状態では uart3 ピンが選択され、ユーザー ドライバーが一致した後、カーネルによって自動的にバインドおよび適用されます。ドライバーはそれを再度適用する必要はありません。カスタム状態については、pinctrl-names="iomux-exchange" を参照してください。ドライバーは状態を解析し、必要に応じてピンの多重化を動的に選択できます。

<!-- Source CN PDF p.13, block 60 -->

```text
/{
    iomux_exchange: iomux-exchange {
        compatible= "iomux-exchange-demo";
        pinctrl-names= "default", "iomux-exchange";
        pinctrl-0= <&uart3m0_xfer>;
        pinctrl-1= <&uart3m0_gpio>;
    };
    &pinctrl {
        uart3 {
            /omit-if-no-ref/
            uart3m0_xfer: uart3m0-xfer {
                rockchip,pins =
                    /* uart3_rx_m0 */
                    <1 RK_PC0 10 &pcfg_pull_up>,
                    /* uart3_tx_m0 */
                    <1 RK_PC1 10 &pcfg_pull_up>;
            };
        uart3-gpio{
            uart3m0_gpio: uart3m0-gpio {
                rockchip,pins =
                    <1 RK_PC0 RK_FUNC_GPIO &pcfg_pull_none>,
                    <1 RK_PC1 RK_FUNC_GPIO &pcfg_pull_none>;
            };
        };
    };
};
```

<!-- Source CN PDF p.13, block 61 -->

ユーザードライバーコード

<!-- Source CN PDF p.14, block 62 -->

devm_pinctrl_get でピンセルリソースを取得し、pinctrl_lookup_state でカスタム GPIO 状態を取得し、pinctrl_select_state で IO 状態を適用します。 ドライバーコード例:

<!-- Source CN PDF p.14, block 63 -->

```text
// SPDX-License-Identifier: GPL-2.0
/*
 * Copyright (c) 2020 Rockchip Electronics Co. Ltd.
 *
 * Author:Johnny Shi <nengqiang.shi@rock-chips.com>
 */
/* The following code is based on the RK3588 Android 12 platform */
#include <linux/gpio/consumer.h>
#include <linux/interrupt.h>
#include <linux/kernel.h>
#include <linux/math64.h>
#include <linux/module.h>
#include <linux/of_graph.h>
#include <linux/phy/phy.h>
#include <linux/platform_device.h>
#include <linux/pinctrl/consumer.h>
struct pinctrl *uart_pinctrl;
struct pinctrl_state *uart_default;//uart
struct pinctrl_state *uart_gpio;//gpio
static int iomux_exchange(int select) {
    int ret = 0;
    if (select) {
        ret = pinctrl_select_state(uart_pinctrl, uart_gpio);
    } else {
        ret = pinctrl_select_state(uart_pinctrl, uart_default);
    }
    return ret;
}
static int iomux_exchange_demo_probe(struct platform_device *pdev)
{
    printk("------iomux_exchange_demo_probe------\n");
    uart_pinctrl = devm_pinctrl_get(&pdev->dev);
    if (IS_ERR_OR_NULL(uart_pinctrl)) {
        printk("Failed to get pin ctrl\n");
        return PTR_ERR(uart_pinctrl);
    }
    // Gets the pinctrl status property of "default"
    uart_default = pinctrl_lookup_state(uart_pinctrl, "default");
    if (IS_ERR_OR_NULL(uart_default)) {
        printk("Failed to lookup pinctrl default state\n");
        return PTR_ERR(uart_default);
    }
    // Get the custom "iomux-exchange" pinctrl status properties
    uart_gpio = pinctrl_lookup_state(uart_pinctrl, "iomux-exchange");
    if (IS_ERR_OR_NULL(uart_gpio)) {
        printk("Failed to lookup pinctrl iomux-exchange state\n");
        return PTR_ERR(uart_gpio);
    }
    iomux_exchange(1);
    //iomux_exchange(0);
    return 0;
}
static const struct of_device_id iomux_exchange_demo_of_match[] = {
    { .compatible = "iomux-exchange-demo" },
    {}
};
static struct platform_driver iomux_exchange_demo_driver = {
    .driver = {
        .name = "iomux-exchange-demo",
        .of_match_table = of_match_ptr(iomux_exchange_demo_of_match),
    },
    .probe = iomux_exchange_demo_probe,
// .remove = iomux_exchange_demo_remove,
};
module_platform_driver(iomux_exchange_demo_driver);
MODULE_DESCRIPTION("Rockchip iomux exchange demo driver");
MODULE_LICENSE("GPL v2");
```

<!-- Source CN PDF p.15, block 65 -->

上記のコードで iomux_exchange(1) を呼び出さない場合、ピンの既定機能は UART です。起動後、次のコマンドで IO の多重化設定を確認します。

<!-- Source CN PDF p.15, block 66 -->

```text
console:/ # cat sys/kernel/debug/pinctrl/pinctrl-rockchip-pinctrl/pinmux-pins
......
pin 44 (gpio1-12): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 45 (gpio1-13): fde60000.dp gpio1:45 function dp group dp1-hpd
pin 46 (gpio1-14): 5-001a (GPIO UNCLAIMED) function mipi group mipim0-camera1-clk
pin 47 (gpio1-15): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 48 (gpio1-16): iomux-exchange (GPIO UNCLAIMED) function uart3 group uart3m0-xfer
pin 49 (gpio1-17): iomux-exchange (GPIO UNCLAIMED) function uart3 group uart3m0-xfer
pin 50 (gpio1-18): 7-0011 (GPIO UNCLAIMED) function i2s0 group i2s0-mclk
pin 51 (gpio1-19): fe470000.i2s (GPIO UNCLAIMED) function i2s0 group i2s0-idle
pin 52 (gpio1-20): (MUX UNCLAIMED) gpio1:52
pin 53 (gpio1-21): fe470000.i2s (GPIO UNCLAIMED) function i2s0 group i2s0-idle
......
```

<!-- Source CN PDF p.15, block 67 -->

gpio1-16 と gpio1-17 は UART ピンとして構成されます。 iomux_exchange(1) を呼び出した後、再度それらを検査します。

<!-- Source CN PDF p.16, block 68 -->

```text
console:/ # cat sys/kernel/debug/pinctrl/pinctrl-rockchip-pinctrl/pinmux-pins
......
pin 44 (gpio1-12): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 45 (gpio1-13): fde60000.dp gpio1:45 function dp group dp1-hpd
pin 46 (gpio1-14): 5-001a (GPIO UNCLAIMED) function mipi group mipim0-camera1-clk
pin 47 (gpio1-15): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 48 (gpio1-16): iomux-exchange (GPIO UNCLAIMED) function uart3-gpio group uart3m0-gpio
pin 49 (gpio1-17): iomux-exchange (GPIO UNCLAIMED) function uart3-gpio group uart3m0-gpio
pin 50 (gpio1-18): 7-0011 (GPIO UNCLAIMED) function i2s0 group i2s0-mclk
pin 51 (gpio1-19): fe470000.i2s (GPIO UNCLAIMED) function i2s0 group i2s0-idle
pin 52 (gpio1-20): (MUX UNCLAIMED) gpio1:52
pin 53 (gpio1-21): fe470000.i2s (GPIO UNCLAIMED) function i2s0 group i2s0-idle
......
```

<!-- Source CN PDF p.16, block 69 -->

gpio1-16 と gpio1-17 は GPIO 機能に正常に切り替えられました。

<!-- Source CN PDF p.16, block 70 -->

## 3. . U-BootでGPIOを開発 {#3-developing-gpio-in-u-boot}

<!-- Source CN PDF p.16, block 71 -->

GPIOは、直接読み書きしてU-Bootで操作することができますが、そのコードはポータブルではありません。 このセクションでは、代わりにU-Bootドライバを介して動作を記述します。 RK3588 Android12を使用して例として、U-Boot DTS設定とドライバコードは以下に示されています。

<!-- Source CN PDF p.16, block 72 -->

### 3.1 U-Boot LED ドライバーの開発 {#31-developing-a-u-boot-led-driver}

<!-- Source CN PDF p.16, block 73 -->

DTS 構成

<!-- Source CN PDF p.16, block 74 -->

U-Boot には独自の DTS ファイルがあります。対応する DTB はコンパイル中に自動的に生成され、u-boot.bin に追加されます。 U-Boot の GPIO DTS 構成は、ノードに u-boot,dm-spl または u-boot,dm-pre-reloc を含める必要があることを除いて、カーネルの構成と同じです。

<!-- Source CN PDF p.16, block 75 -->

```text
/{
    leds {
        compatible = "gpio-leds";
        status = "okay";
        u-boot,dm-spl;
        blue-led {
            u-boot,dm-spl;
            gpios = <&gpio2 RK_PA1 GPIO_ACTIVE_LOW>;
            label = "blue_full";
            default-state = "on";
        };
        green-led {
            u-boot,dm-spl;
            gpios = <&gpio2 RK_PA0 GPIO_ACTIVE_LOW>;
            label = "green_led";
            default-state = "on";
        };
    };
};
```

<!-- Source CN PDF p.17, block 77 -->

注: DTS の gpio-leds 構成は通常、カーネルに配置されます。 label オプションを指定する必要があります。それ以外の場合、led_gpio.c はバインド中に失敗します。次のパッチはラベル設定を出力します。

<!-- Source CN PDF p.17, block 78 -->

```text
diff --git a/drivers/led/led_gpio.c b/drivers/led/led_gpio.c
index 56702a1417..18062f2ac1 100644
--- a/drivers/led/led_gpio.c
+++ b/drivers/led/led_gpio.c
@@ -112,6 +112,7 @@ static int led_gpio_bind(struct udevice *parent)
                const char *label;
                label = ofnode_read_string(node, "label");
+ printf("%s: label %s\n", __func__, label);
                if (!label) {
                        debug("%s: node %s has no label\n", __func__,
                              ofnode_get_name(node));
```

<!-- Source CN PDF p.17, block 79 -->

U-Boot を構築した後、fdtdump を使用して DTB の内容を検査します。

<!-- Source CN PDF p.17, block 80 -->

```text
fdtdump ./u-boot.dtb | less
```

<!-- Source CN PDF p.17, block 81 -->

ユーザードライバーコード

<!-- Source CN PDF p.17, block 82 -->

以下では、U-Boot の LED ドライバーを紹介します。まず、次のオプションを有効にします。

<!-- Source CN PDF p.17, block 83 -->

```text
/u-boot/configs/rk3588_defconfig
CONFIG_LED=y
CONFIG_LED_GPIO=y
```

<!-- Source CN PDF p.17, block 84 -->

フレームワークのコードを以下に示します。

<!-- Source CN PDF p.17, block 85 -->

```text
u-boot/drivers/led/led-uclass.c // 默认编译
u-boot/drivers/led/led_gpio.c // 支持 compatible = "gpio-leds"
```

<!-- Source CN PDF p.17, block 86 -->

関連するコードインターフェイス

<!-- Source CN PDF p.17, block 87 -->

```text
// 获取led device
int led_get_by_label(const char *label, struct udevice **devp);
// 设置/获取led状态
int led_set_state(struct udevice *dev, enum led_state_t state);
enum led_state_t led_get_state(struct udevice *dev);
// 忽略，目前未做底层驱动实现
int led_set_period(struct udevice *dev, int period_ms);
```

<!-- Source CN PDF p.17, block 88 -->

呼び出しled_get_by_label LEDをオンにするのに十分です。 以下の例では、board_late_initからled_get_by_labelを呼び出す。 システムが起動した後、gpio2a0とgpio2a1に接続されたLEDは点灯する必要があります。

<!-- Source CN PDF p.18, block 89 -->

```text
/u-boot/arch/arm/mach-rockchip/board.c
#include <led.h>
int board_late_init(void)
{
    struct udevice *led_dev;
    ...
    led_get_by_label("blue_full", &led_dev);
    led_set_state(led_dev, LEDST_ON);
    ...
}
```

<!-- Source CN PDF p.18, block 90 -->

カーネルとは異なり、U-Bootはデバイス駆動モデルを使用しているにもかかわらず、初期化時に登録されたデバイスドライバペアのプローブを自動的に開始しません。ユーザーは明示的にプローブをトリガーする必要があります。したがって、led_gpio_probeは、ユーザーがled_get_by_labelを呼び出す直後にのみ動作します。led_get_by_labelのコア操作はdevice_probeで、LEDドライバーのプローブを呼び出します。led_set_stateは、LEDが点灯またはオフになっているかどうかを制御することができます。

<!-- Source CN PDF p.18, block 91 -->

<!-- Source CN PDF p.18, block 92 -->

LED ドライバーをリファレンスとして使用して、U-Boot 用のカスタム GPIO ドライバーを設計できます。ユーザーデバイスドライバーを取得するためのインターフェイスは次のとおりです。

<!-- Source CN PDF p.18, block 93 -->

```text
int uclass_get_device(enum uclass_id id, int index, struct udevice **devp);
int uclass_get_device_by_name(enum uclass_id id, const char *name,
struct udevice **devp);
int uclass_get_device_by_seq(enum uclass_id id, int seq, struct udevice **devp);
int uclass_get_device_by_of_offset(enum uclass_id id, int node, struct udevice
**devp);
int uclass_get_device_by_ofnode(enum uclass_id id, ofnode node, struct udevice
**devp);
int uclass_get_device_by_phandle_id(enum uclass_id id,
int phandle_id, struct udevice **devp);
int uclass_get_device_by_phandle(enum uclass_id id,
struct udevice *parent, struct udevice **devp);
int uclass_get_device_by_driver(enum uclass_id id,
const struct driver *drv, struct udevice
**devp);
int uclass_get_device_tail(struct udevice *dev, int ret, struct udevice **devp);
......
```

<!-- Source CN PDF p.18, block 94 -->

GPIO 操作インターフェイスは次のとおりです。

<!-- Source CN PDF p.18, block 95 -->

```text
// 申请/释放GPIO
int gpio_request_by_name(struct udevice *dev, const char *list_name,
int index, struct gpio_desc *desc, int flags);
int gpio_request_by_name_nodev(ofnode node, const char *list_name, int index,
struct gpio_desc *desc, int flags);
int gpio_request_list_by_name(struct udevice *dev, const char *list_name,
struct gpio_desc *desc_list, int max_count, int
flags);
int gpio_request_list_by_name_nodev(ofnode node, const char *list_name,
struct gpio_desc *desc_list, int max_count,
int flags);
int dm_gpio_free(struct udevice *dev, struct gpio_desc *desc)
// 配置GPIO方向。@flags：GPIOD_IS_OUT（输出）和 GPIOD_IS_IN（输入）
int dm_gpio_set_dir_flags(struct gpio_desc *desc, ulong flags);
// 设置/获取GPIO电平
int dm_gpio_get_value(const struct gpio_desc *desc)
int dm_gpio_set_value(const struct gpio_desc *desc, int value)
```

<!-- Source CN PDF p.19, block 97 -->

uclass_idでデバイスが入手できます。 LEDドライバの登録は下記に示されています。

<!-- Source CN PDF p.19, block 98 -->

```text
U_BOOT_DRIVER(led_gpio) = {
  .name = "gpio_led",
  .id = UCLASS_LED,
  .of_match = led_gpio_ids,
  .ops = &gpio_led_ops,
  .priv_auto_alloc_size = sizeof(struct led_gpio_priv),
  .bind = led_gpio_bind,
  .probe = led_gpio_probe,
  .remove = led_gpio_remove,
};
```

<!-- Source CN PDF p.19, block 99 -->

UCLASS_LEDはu-boot/include/dm/uclass-id.hで定義されます。

<!-- Source CN PDF p.19, block 100 -->

### 3.2 U-Boot GPIO ドライバーの開発 {#32-developing-a-u-boot-gpio-driver}

<!-- Source CN PDF p.19, block 101 -->

上記の LED ドライバーは U-Boot にすでに存在します。ユーザーは DTS を設定し、そのインターフェイスを呼び出すだけで済みます。以下は、U-Boot の GPIO ドライバー開発デモです。次のオプションを有効にします。

<!-- Source CN PDF p.19, block 102 -->

```text
/u-boot/configs/rk3588_defconfig
CONFIG_DM_GPIO=y
CONFIG_GPIO_HOG=y
CONFIG_ARCH_ROCKCHIP=y
CONFIG_SPL_GPIO_SUPPORT=y
```

<!-- Source CN PDF p.19, block 103 -->

DTS 構成

<!-- Source CN PDF p.19, block 104 -->

たとえば、gpio3b7 を動作させるには、U-Boot DTS を次のように設定します。

<!-- Source CN PDF p.19, block 105 -->

```text
gpio_uboot_demo {
    u-boot,dm-pre-reloc;
    compatible="gpio_uboot_demo";
    enable-gpios = <&gpio3 RK_PB7 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
&gpio3 {
    u-boot,dm-pre-reloc;
    status = "okay";
};
```

<!-- Source CN PDF p.19, block 106 -->

ユーザードライバーコード

<!-- Source CN PDF p.20, block 108 -->

```text
/*
 * Copyright (c) 2015 Google, Inc
 * Written by Simon Glass <sjg@chromium.org>
 *
 * SPDX-License-Identifier: GPL-2.0+
 */
/* The following code is based on the RK3588 Android 12 platform */
#include <common.h>
#include <dm.h>
#include <errno.h>
#include <asm/gpio.h>
#include <dm/lists.h>
#include <dm/ofnode.h>
static int gpio_uboot_demo_probe(struct udevice *dev)
{
    struct gpio_desc gpio_uboot ;
    int ret;
    printf("----gpio_uboot_demo_probe----\n");
    ret = gpio_request_by_name(dev, "enable-gpios", 0, &gpio_uboot, GPIOD_IS_OUT);
    if(ret)
    {
        printf("can not get eepro_wp gpio\n");
    }
    dm_gpio_set_value(&gpio_uboot, 1);
    return 0;
}
static int gpio_uboot_demo_remove(struct udevice *dev)
{
    printf("----gpio_uboot_demo_remove----\n");
    return 0;
}
static const struct udevice_id gpio_uboot_demo_ids[] = {
    { .compatible = "gpio_uboot_demo" },
    { }
};
U_BOOT_DRIVER(gpio_uboot_demo) = {
    .name = "gpio_uboot_demo",
    .id = UCLASS_GPIO,
    .of_match = gpio_uboot_demo_ids,
    .probe = gpio_uboot_demo_probe,
    .remove = gpio_uboot_demo_remove,
};
```

<!-- Source CN PDF p.20, block 109 -->

ドライバーは `gpio_request_by_name(dev, "enable-gpios", 0, &gpio_uboot, GPIOD_IS_OUT)` で gpio3b7 を取得し、それを出力として構成します。ユーザーは、次のように、関連するインターフェイスを明示的に呼び出して GPIO プローブ関数を実行する必要があります。

<!-- Source CN PDF p.21, block 110 -->

```text
/u-boot/arch/arm/mach-rockchip/board.c
int board_late_init(void)
{
    struct udevice *dev;
    ...
    uclass_get_device_by_driver(UCLASS_GPIO, DM_GET_DRIVER(gpio_uboot_demo), &dev);
    ...
}
```

<!-- Source CN PDF p.21, block 111 -->

board_late_init から uclass_get_device_by_driver を、最終的にドライバーのプローブを上回る呼び出し。 `dm_gpio_set_value(&gpio_uboot, 1)` は出力高を運転します。

<!-- Source CN PDF p.21, block 112 -->

## 4. . ユーザスペースでのGPIO開発 {#4-gpio-development-in-user-space}

<!-- Source CN PDF p.21, block 113 -->

ユーザー空間で GPIO を操作するにはさまざまな方法があります。このセクションでは、例として一般的な echo コマンドを使用します。 Linux カーネルは、/sys/class/gpio/ にユーザー空間 GPIO デバッグ インターフェイスを提供します。

<!-- Source CN PDF p.21, block 114 -->

```text
console:/sys/class/gpio# ls
export gpiochip128 gpiochip509 gpiochip96
gpiochip0 gpiochip32 gpiochip64 unexport
```

<!-- Source CN PDF p.21, block 115 -->

エクスポートファイルは、GPIOピン番号を制御するためにシステムをエクスポートするように指示します。エクスポート解除は、そのエクスポートを削除します。 gpiochipNは、各レジスタ、その名前、およびピンの合計数を制御するベースピン番号を含む、システムのGPIOレジスタに関する情報を保存します。

<!-- Source CN PDF p.21, block 116 -->

例として、gpio1b1 をエクスポートします。まずその番号を計算します: ピン番号 = 制御レジスタのベース + そのレジスタ内のビット番号。 gpio1b1 = 32 + 9 = 41。 gpio1b1 をエクスポートします。

<!-- Source CN PDF p.21, block 117 -->

```text
console:/sys/class/gpio# echo 41 > export
```

<!-- Source CN PDF p.21, block 118 -->

方向を設定します。in は入力を意味し、out は出力を意味します。

<!-- Source CN PDF p.21, block 119 -->

```text
console:/sys/class/gpio/gpio41# echo out > direction
```

<!-- Source CN PDF p.21, block 120 -->

方向を読んでください:

<!-- Source CN PDF p.21, block 121 -->

```text
console:/sys/class/gpio/gpio41# cat direction
```

<!-- Source CN PDF p.21, block 122 -->

出力を設定します。

<!-- Source CN PDF p.21, block 123 -->

```text
console:/sys/class/gpio/gpio41# echo 1 > value
```

<!-- Source CN PDF p.21, block 124 -->

入出力値を読み取ります。

<!-- Source CN PDF p.21, block 125 -->

```text
console:/sys/class/gpio/gpio41# cat value
```

<!-- Source CN PDF p.21, block 126 -->

ピンをアンエクスポートします。

<!-- Source CN PDF p.22, block 127 -->

```text
console:/sys/class/gpio# echo 41 > unexport
```

<!-- Source CN PDF p.22, block 128 -->

これらの操作では、IO を GPIO として多重化する必要があります。他の機能を選択した場合、その GPIO 入出力は操作できません。まず多重化を確認してください。 io ツールを使用してレジスタを読み取るほかに、次のコマンドはすべてのピンの多重化と構成を表示します。

<!-- Source CN PDF p.22, block 129 -->

```text
console:/ # cat sys/kernel/debug/pinctrl/pinctrl-rockchip-pinctrl/pinmux-pins
Pinmux settings per pin
Format: pin (name): mux_owner gpio_owner hog?
pin 0 (gpio0-0): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 1 (gpio0-1): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 2 (gpio0-2): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 3 (gpio0-3): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 4 (gpio0-4): (MUX UNCLAIMED) gpio0:4
pin 5 (gpio0-5): (MUX UNCLAIMED) gpio0:5
pin 6 (gpio0-6): ff420030.pwm (GPIO UNCLAIMED) function pwm3a group pwm3a-pin
pin 7 (gpio0-7): fe320000.dwmmc (GPIO UNCLAIMED) function sdmmc group sdmcc-cd
pin 8 (gpio0-8): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 9 (gpio0-9): (MUX UNCLAIMED) gpio0:9
pin 10 (gpio0-10): (MUX UNCLAIMED) gpio0:10
......
console:/ # cat sys/kernel/debug/gpio
gpiochip0: GPIOs 0-31, parent: platform/pinctrl, gpio0:
 gpio-1 ( |vcc3v0_sd ) out hi
 gpio-4 ( |bt_default_wake_host) in lo
 gpio-5 ( |GPIO Key Power ) in hi
 gpio-9 ( |bt_default_reset ) out lo
 gpio-10 ( |reset ) out hi
 gpio-11 ( |spk-con ) out lo
gpiochip1: GPIOs 32-63, parent: platform/pinctrl, gpio1:
 gpio-34 ( |int-n ) in hi
 gpio-45 ( |enable ) out hi
gpiochip2: GPIOs 64-95, parent: platform/pinctrl, gpio2:
 gpio-64 ( |vbus-5v ) out lo
 gpio-83 ( |bt_default_rts ) in hi
 gpio-90 ( |bt_default_wake ) in lo
gpiochip3: GPIOs 96-127, parent: platform/pinctrl, gpio3:
 gpio-111 ( |mdio-reset ) out hi
gpiochip4: GPIOs 128-159, parent: platform/pinctrl, gpio4:
 gpio-150 ( |? ) out hi
 gpio-153 ( |vcc5v0_host ) out hi
 gpio-157 ( |enable ) out hi
 gpio-158 ( |vcc_lcd ) out hi
```

<!-- Source CN PDF p.23, block 130 -->

## 5. .. IO の中断とウェイクアップの設定 {#5-io-suspend-and-wakeup-configuration}

<!-- Source CN PDF p.23, block 131 -->

チップレベルのサスペンド/ウェイクアップ操作は現在主に ATF に実装されていますが、関連するコードは公開されていません。システムスリープ中に入るさまざまな低電力モードは、製品要件を満たすために DTS を通じて選択できます。プロジェクトにはさまざまなウェイクアップ ソースが必要です。 DTS で適切なソースを有効にします。

<!-- Source CN PDF p.23, block 132 -->

スタンバイシーケンスは、一般的に電力ドメイン、モジュールIP、クロック、PLAをシャットダウンします。 DDRをセルフリフレッシュに置きます。 システムバスを低速クロック(24Mまたは32K)に切り替えます。 vdd_arm / vdd_logをオフし、ウェイクアップソースを設定します。 異なるスタンバイ要件に対応するために、設定は、DTSノードを介してブート中に信頼されます。 RK3588の例:

<!-- Source CN PDF p.23, block 133 -->

```text
arch/arm64/boot/dts/rockchip/rk3588s.dtsi
rockchip_suspend: rockchip-suspend {
        compatible = "rockchip,pm-rk3588";
        status = "disabled";
        // Set the sleep log switch. 0: printing is disabled, 1: printing is enabled
        rockchip,sleep-debug-en = <0>;
         // Sleep configuration
        rockchip,sleep-mode-config = <
                (0
                | RKPM_SLP_ARMOFF_LOGOFF //进入深度休眠断电vdd_arm和vdd_log
                | RKPM_SLP_PMU_PMUALIVE_32K //进入深度休眠时使用32K时钟源作为系统时钟
                | RKPM_SLP_PMU_DIS_OSC //关闭24M晶振，最低功耗模式时可使能
                | RKPM_SLP_32K_EXT //休眠时的32K时钟源是否选用外部的32K钟源
                )
        >;
        // Wakeup source configuration
        rockchip,wakeup-config = <
                (0
                | RKPM_GPIO_WKUP_EN //GPIO0唤醒
                )
        >;
};
```

<!-- Source CN PDF p.23, block 134 -->

### 5.1 GPIO ウェイクアップの構成 {#51-configuring-gpio-wakeup}

<!-- Source CN PDF p.23, block 135 -->

RK3588では、デフォルトで中断時にGPIO0ピン供給が有効になり、追加の構成を必要としません。 GPIO0外でGPIOを使用するには、ウェイクアップソースとして、次の設定を行います。

<!-- Source CN PDF p.23, block 136 -->

サスペンド中は、この GPIO 供給を有効にしておきます。

<!-- Source CN PDF p.24, block 137 -->

```text
vdd_log_s0: DCDC_REG3 {
    regulator-always-on;
    regulator-boot-on;
    regulator-min-microvolt = <675000>;
    regulator-max-microvolt = <750000>;
    regulator-ramp-delay = <12500>;
    regulator-name = "vdd_log_s0";
    regulator-state-mem {
    // regulator-off-in-suspend;
    regulator-on-in-suspend;
    regulator-suspend-microvolt = <750000>;
    };
};
```

<!-- Source CN PDF p.24, block 138 -->

regulator-off-in-suspend は、サスペンド中にこの電源をオフにします。オンのままにするには、レギュレータを一時停止状態に変更します。

<!-- Source CN PDF p.24, block 139 -->

rockchip_suspendノードの設定

<!-- Source CN PDF p.24, block 140 -->

```text
&rockchip_suspend {
        status = "okay";
        rockchip,sleep-debug-en = <1>;
        rockchip,sleep-mode-config = <
                (0
                 // | RKPM_SLP_ARMOFF_LOGOFF
                | RKPM_SLP_ARMOFF_DDRPD
                | RKPM_SLP_PMU_PMUALIVE_32K
                | RKPM_SLP_PMU_DIS_OSC
                | RKPM_SLP_32K_EXT
                )
        >;
        rockchip,wakeup-config = <
                (0
                | RKPM_GPIO_WKUP_EN
                | RKPM_CPU0_WKUP_EN
                )
        >;
};
```

<!-- Source CN PDF p.24, block 141 -->

rockchip_suspendでは、RKPM_SLP_ARMOFF_LOGOFFはvdd_armとvdd_logを電源遮断します。 RKPM_SLP_ARMOFF_DDRPDに変更して、vdd_logを保持します。 また、rockchip_suspendでRKPM_CPU0_WKUP_ENを設定することもできます。

<!-- Source CN PDF p.24, block 142 -->

GPIOは、ウェイクアップソースであってもよいわけではありません。 TRM で PMU_WAKEUP_INT_CON をチェックしてください。 多くのプラットフォームは、GPIO0 グループからのみウェイクアップをサポートしています。

<!-- Source CN PDF p.25, block 143 -->

### 5.2 サスペンド中の GPIO レベルの設定 {#52-configuring-gpio-levels-during-suspend}

<!-- Source CN PDF p.25, block 144 -->

RK3399の例:

<!-- Source CN PDF p.25, block 145 -->

```text
&rockchip_suspend {
    status = "okay";
+ rockchip,power-ctrl =
+ <&gpio1 17 GPIO_ACTIVE_HIGH>, //配置休眠时GPIO1_C1为高电平
+ <&gpio1 14 GPIO_ACTIVE_HIGH>; //配置休眠时GPIO1_B6为高电平
```

<!-- Source CN PDF p.25, block 146 -->

ロックチップ、パワー・クセルは、PMUIO1/2 で GPIO のみを選択できます。 プレパー GPIO0; それ以外の場合は、IO 状態が中断後に保持できません。 新しいサスペンドフレームワークは、非 PMU 制御電源ドメイン内の IO を中断中にデフォルト状態に戻します。

<!-- Source CN PDF p.25, block 147 -->

## 6. .. GPIO エクスパンダー {#6-gpio-expanders}

<!-- Source CN PDF p.25, block 148 -->

この章ではGPIOの拡張機能の基本的な構成と使用について説明します。PCA9555は、I2cバス/SMBusアプリケーション用の割込みサポートと弱プルアップ抵抗器を備えた16ビット汎用GPIO拡張機能です。

<!-- Source CN PDF p.25, block 149 -->

DTS 構成

<!-- Source CN PDF p.25, block 150 -->

```text
&i2c6 {
    status = "okay";
    pca9555_20: pca9555_20@20 {
        compatible = "nxp,pca9555";
        reg = <0x20>;
    };
    imx586: imx586@1a {
        compatible = "sony,imx586";
        status = "okay";
        reset-gpio-index = <503>;
        ......
    };
};
```

<!-- Source CN PDF p.25, block 151 -->

[reset-gpio-index] は GPIO 番号で、`cat /sys/kernel/debug/gpio` を使用して確認できます。

<!-- Source CN PDF p.25, block 152 -->

ドライバーの呼び出し

<!-- Source CN PDF p.25, block 153 -->

```text
ret |= of_property_read_u32(node, "reset-gpio-index",
        &test->reset_gpio_index);
gpio_to_desc(test->reset_gpio_index);
```

<!-- Source CN PDF p.26, block 154 -->

## 7. . GPIOでI2Cをエミュレート {#7-emulating-i2c-with-gpio}

<!-- Source CN PDF p.26, block 155 -->

この章では、基本的な GPIO ベースの I2C 構成について説明します。対応するドライバーはkernel/drivers/i2c/busses/i2c-gpio.cです。

<!-- Source CN PDF p.26, block 156 -->

設定オプション

<!-- Source CN PDF p.26, block 157 -->

設定する CONFIG_I2C_GPIO=y は、 defconfig で設定するか、メニュー設定で GPIO ベースのビットバンディング I2C を選択します。

<!-- Source CN PDF p.26, block 158 -->

![中国産の原料、p.26の技術的な図](/docs/rockchip-gpio/assets/cn-p26-figure1.webp)

*中国の情報源からの技術図、PDF p.26.*

<!-- Source CN PDF p.26, block 159 -->

対応するオプションは次のとおりです。

<!-- Source CN PDF p.26, block 160 -->

```text
Device Drivers->
    I2C support --->
        I2C Hardware Bus support --->
            <*> GPIO-based bitbanging I2C
```

<!-- Source CN PDF p.26, block 161 -->

DTS 構成

<!-- Source CN PDF p.26, block 162 -->

```text
i2c9: i2c@9 {
    compatible = "i2c-gpio";
    pinctrl-names = "default";
    pinctrl-0 = <&i2c9_xfer>;
    scl-gpios = <&gpio3 RK_PB3 GPIO_ACTIVE_HIGH>; //scl
    sda-gpios = <&gpio3 RK_PB4 GPIO_ACTIVE_HIGH>; //sda
    i2c-gpio,delay-us = <2>; /* ~100 kHz */
    #address-cells = <1>;
    #size-cells = <0>;
};
&pinctrl {
    i2c9 {
        /omit-if-no-ref/
        i2c9_xfer: i2c9-xfer {
            rockchip,pins =
                /* i2c9_scl */
                <3 RK_PB3 0 &pcfg_pull_none_smt>,
                /* i2c9_sda */
                <3 RK_PB4 0 &pcfg_pull_none_smt>;
        };
    };
};
```

<!-- Source CN PDF p.27, block 164 -->

## 8. . GPIOデバッグツール {#8-gpio-debugging-tools}

<!-- Source CN PDF p.27, block 165 -->

この章では、GPIO デバッグ ツールを紹介します。

<!-- Source CN PDF p.27, block 166 -->

### 8.1 IOツール {#81-io-tool}

<!-- Source CN PDF p.27, block 167 -->

Rockchip プラットフォームは、デバッグ用にレジスタ値を直接読み取り、設定するための IO ツールを提供します。

<!-- Source CN PDF p.27, block 168 -->

#### 8.1.1 カーネル段階の IO ツール {#811-io-tool-in-the-kernel-stage}

<!-- Source CN PDF p.27, block 169 -->

Android10以降は、セキュリティ標準の手動デバッグ設定が必要です。たとえば、RK3399 Android12では、IOコマンドを使用するためにこれらのオプションを有効にします。

<!-- Source CN PDF p.27, block 170 -->

```text
kernel-5.10/kernel/configs/android-11.config
CONFIG_DEVMEM=y
```

<!-- Source CN PDF p.27, block 171 -->

シリアル端末または adb で io と入力し、Enter キーを押すと、詳細なコマンド パラメータが一覧表示されます。

<!-- Source CN PDF p.27, block 172 -->

```text
console:/# io
Raw memory i/o utility - $Revision: 1.5 $
io -v -1|2|4 -r|w [-l <len>] [-f <file>] <addr> [<value>]
    -v Verbose, asks for confirmation
    -1|2|4 Sets memory access size in bytes (default byte)
    -l <len> Length in bytes of area to access (defaults to
               one access, or whole file length)
    -r|w Read from or Write to memory (default read)
    -f <file> File to write on memory read, or
               to read on memory write
    <addr> The memory address to access
    <val> The value to write (implies -w)
Examples:
    io 0x1000 Reads one byte from 0x1000
    io 0x1000 0x12 Writes 0x12 to location 0x1000
    io -2 -l 8 0x1000 Reads 8 words from 0x1000
    io -r -f dmp -l 100 200 Reads 100 bytes from addr 200 to file
    io -w -f img 0x10000 Writes the whole of file to memory
Note access size (-1|2|4) does not apply to file based accesses.
```

<!-- Source CN PDF p.28, block 174 -->

IO ツールを使用した GPIO 多重化のクエリ

<!-- Source CN PDF p.28, block 175 -->

たとえば、RK3399 を使用して、TRM レジスタの説明に IO の多重化を決定します。 gpio4b0 の場合、回路図はこれらの可能な関数を示しています。

<!-- Source CN PDF p.28, block 176 -->

```text
GPIO4_B0/SDMMC0_D0/UART2A_RX_u
```

<!-- Source CN PDF p.28, block 177 -->

この登録の説明を見つけるために、RK3399 TRM で gpio4b0 を検索します。

<!-- Source CN PDF p.28, block 178 -->

![中国産の原料、p.28の技術的な図](/docs/rockchip-gpio/assets/cn-p28-figure1.webp)

*中国の情報源からの技術図、PDF p.28.*

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 1:0 | RW | 0x0 | gpio4b0_sel: GPIO4B[0] 不必要な選択。 2'b00:gpio; 2'b01: sdmmc_data0; 2'b10: uart2dbga_sin; 2'b11:予約済み。 |

<!-- Source CN PDF p.28, block 179 -->

TRM は、GRF をレジスタ ベースとして、0x0e024 をそのオフセットとして識別します。

<!-- Source CN PDF p.28, block 180 -->

![中国産の原料、p.28の技術的な図](/docs/rockchip-gpio/assets/cn-p28-figure2.webp)

*中国の情報源からの技術図、PDF p.28.*

`GRF_GPIO4B_IOMUX` — アドレス: 操作ベース+オフセット(`0x0e024`)。 GPIO4Bのiomux制御。

<!-- Source CN PDF p.28, block 181 -->

データシートでアドレス マッピングを検索し、GRF ベース アドレスを見つけます。

<!-- Source CN PDF p.29, block 182 -->

![中国産出先の技術的な図、p.29](/docs/rockchip-gpio/assets/cn-p29-figure1.webp)

*中国の情報源からの技術図、PDF p.29.*

<!-- Source CN PDF p.29, block 183 -->

![中国産出先の技術的な図、p.29](/docs/rockchip-gpio/assets/cn-p29-figure2.webp)

*中国の情報源からの技術図、PDF p.29.*

<!-- Source CN PDF p.29, block 184 -->

GRF ベースにオフセットを加算して、gpio4b0 多重化レジスタ アドレス 0xff77e024 を取得します。シリアルターミナルまたは adb に次のように入力します。

<!-- Source CN PDF p.29, block 185 -->

```text
console:/ # io -4 -l 0x100 0xff77e024
ff77e024: 00000555 0000855f 00000000 00000000
ff77e034: 00000000 00000000 00000000 000002a5
ff77e044: 00005450 0000ff03 00000143 00000000
ff77e054: 00004010 00000001 00000000 0000aa80
ff77e064: 00000455 00002040 0000aaa1 00000000
ff77e074: 00000000 00000000 00000000 00000000
ff77e084: 00000000 00000000 00000000 00000000
ff77e094: 00000000 00000000 00000000 00000000
ff77e0a4: 000000ff 00000000 00000000 00000000
ff77e0b4: 00000000 00000000 00000000 00000000
ff77e0c4: 00000000 00000000 00000000 00000000
ff77e0d4: 00000000 00000000 00000000 00000000
ff77e0e4: 00000000 00000000 00000000 00000000
ff77e0f4: 00000000 00000000 00000000 00000000
ff77e104: 00000000 00000000 00000000 0000b01b
ff77e114: 00000001 00003000 00000000 00000018
```

<!-- Source CN PDF p.30, block 187 -->

最初の出力行は次のとおりです。

<!-- Source CN PDF p.30, block 188 -->

```text
ff77e024: 00000555 0000855f 00000000 00000000
```

<!-- Source CN PDF p.30, block 189 -->

4 つの値は次のアドレスに対応します。

<!-- Source CN PDF p.30, block 190 -->

```text
0xff77e024、0xff77e028、0xff77e02c、0xff77e030
```

<!-- Source CN PDF p.30, block 191 -->

16進数での対応：

<!-- Source CN PDF p.30, block 192 -->

```text
0xff77e024：00000555
```

<!-- Source CN PDF p.30, block 193 -->

0x555 をバイナリに変換し、32 ビットにパディングします。

<!-- Source CN PDF p.30, block 194 -->

```text
0000 0000 0000 0000 0000 0101 0101 0101
```

<!-- Source CN PDF p.30, block 195 -->

変換された値は、右から一番重要な左に最も重要であるまで実行されます。一番右側のビットは0で、一番左端は31ビットです。これらのビットをGRF_GPIO4B_IOMUXと一致して結果を解釈します。

<!-- Source CN PDF p.30, block 196 -->

![中国産出先の技術的な図、p.30](/docs/rockchip-gpio/assets/cn-p30-figure1.webp)

*中国の情報源からの技術図、PDF p.30.*

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 1:0 | RW | 0x0 | gpio4b0_sel: GPIO4B[0] 不必要な選択。 2'b00:gpio; 2'b01: sdmmc_data0; 2'b10: uart2dbga_sin; 2'b11:予約済み。 |

<!-- Source CN PDF p.30, block 197 -->

シリアル出力のバイナリ変換では、ビット[1:0]は01で、sdmmc_data0を選択します。 これは、現在のgpio4b0の多重化を確認します。 目的の状態ではない場合は、選択したコードを見つけます。

<!-- Source CN PDF p.30, block 198 -->

複数重なるコードはどのように配置できますか? gpio4b0 は GPIO が高/低であるべきですが、クエリは sdmmc_data0 を報告します。 DTS の sdmmc ノードを見つけ、その pinctrl プロパティもこの GPIO を参照しているかどうかを確認します。

<!-- Source CN PDF p.30, block 199 -->

IOツールを使用したレジスタの書き込み

<!-- Source CN PDF p.30, block 200 -->

実験用にレジスタに一時的に書き込むには、io -w を使用します。

<!-- Source CN PDF p.30, block 201 -->

たとえば、`io -4 -r 0xff77e024` でレジスタを読み取った後、次のように 0xff77e024 のビット 0 に 1 を書き込みます。

<!-- Source CN PDF p.31, block 202 -->

レジスタアドレスの下の16進数値でビットしなければならないのはなぜですか? ビット 16 から 31 は書き込み可能ビットと 0 のデフォルトで、書き込みが無効になっています。 ビット 0 を書くには、その対応する書き込み可能ビット 16 も 1 に設定する必要があります。 以下は、登録説明の次の通りです。

<!-- Source CN PDF p.31, block 203 -->

![中国産出先の技術的な図、p.31](/docs/rockchip-gpio/assets/cn-p31-figure1.webp)

*中国の情報源からの技術図、PDF p.31.*

`GRF_GPIO4B_IOMUX` — アドレス: 操作ベース+オフセット(`0x0e024`)。 GPIO4Bのiomux制御。

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 31:16 | RW | 0x0000 | write_enable:bit0~15 書き込み可能。bit16=1 の場合、ソフトウェアはビット0 を書くことができます。bit16=0 の場合、ソフトウェアはビット1を書けます。ビット17=1 の場合、ビット17=0 では、ビット1 がビット1 を書くことはできません。 ......ビット31=1 の場合、ソフトウェアはビット15 を書くことができます。ビット31=0 の場合、ソフトウェアはビット1 を書くことができません。 |

<!-- Source CN PDF p.31, block 204 -->

IO ツールで書き込まれたレジスタ値は、再起動後に保持されません。

<!-- Source CN PDF p.31, block 205 -->

IO ツールを使用した GPIO レジスタの検査

<!-- Source CN PDF p.31, block 206 -->

読み取りを登録すると、GPIOが入力または出力であるか、出力が高値か低くなるかを判断することもできます。 gpio4b0 では、RK3399 TRM で ADDRESS MAPPING を検索して GPIO4 ベースを検索します。

<!-- Source CN PDF p.31, block 207 -->

![中国産出先の技術的な図、p.31](/docs/rockchip-gpio/assets/cn-p31-figure2.webp)

*中国の情報源からの技術図、PDF p.31.*

| モジュール | ベース | サイズ |
| --- | --- | --- |
| GPIO4 | FF79_0000 | 32K |

<!-- Source CN PDF p.31, block 208 -->

io コマンドで GPIO4 の状態をクエリします。

<!-- Source CN PDF p.31, block 209 -->

```text
console:/ # io -4 -l 0x100 0xFF790000
ff790000: 42000000 6a400000 00000000 00000000
ff790010: 00000000 00000000 00000000 00000000
ff790020: 00000000 00000000 00000000 00000000
ff790030: ffffffff ffffffff 00000000 00000000
ff790040: 00000000 9434d0f9 00000000 00000000
ff790050: 438b2f06 00000000 00000000 00000000
ff790060: 00000000 00000000 00000000 3230372a
ff790070: 00000000 00000000 00000000 00000000
ff790080: 42000000 6a400000 00000000 00000000
ff790090: 00000000 00000000 00000000 00000000
ff7900a0: 00000000 00000000 00000000 00000000
ff7900b0: ffffffff ffffffff 00000000 00000000
ff7900c0: 00000000 9434d0f9 00000000 00000000
ff7900d0: 438b2f06 00000000 00000000 00000000
ff7900e0: 00000000 00000000 00000000 3230372a
ff7900f0: 00000000 00000000 00000000 00000000
```

<!-- Source CN PDF p.32, block 211 -->

それを解釈する GPIO の登録の説明を使用して RK3399 TRM. 例えば, gpio4b0 を検査します。:

<!-- Source CN PDF p.32, block 212 -->

![中国産出先の技術的な図、p.32](/docs/rockchip-gpio/assets/cn-p32-figure1.webp)

*中国の情報源からの技術図、PDF p.32.*

10.4.1 レジスタの概要

| 名前 | オフセット | サイズ | リセット値 | 説明 |
| --- | --- | --- | --- | --- |
| GPIO_SWPORTA_DR | 0x0000 | W | 0x00000000 | ポートAデータレジスタ |
| GPIO_SWPORTA_DDR | 0x0004 | W | 0x00000000 | ポートAデータ方向レジスタ |
| GPIO_INTEN | 0x0030 | W | 0x00000000 | 割り込みイネーブルレジスタ |
| GPIO_INTMASK | 0x0034 | W | 0x00000000 | 割り込みマスクレジスタ |
| GPIO_INTTYPE_LEVEL | 0x0038 | W | 0x00000000 | 割り込みレベルレジスタ |
| GPIO_INT_POLARITY | 0x003c | W | 0x00000000 | 割り込み極性レジスタ |
| GPIO_INT_STATUS | 0x0040 | W | 0x00000000 | ポートAの割り込みステータス |
| GPIO_INT_RAWSTATUS | 0x0044 | W | 0x00000000 | ポート A の生の割り込みステータス |
| GPIO_DEBOUNCE | 0x0048 | W | 0x00000000 | デバウンスイネーブルレジスタ |
| GPIO_PORTA_EOI | 0x004c | W | 0x00000000 | ポートA割り込みレジスタクリア |
| GPIO_EXT_PORTA | 0x0050 | W | 0x00000000 | ポートA外部ポートレジスタ |
| GPIO_LS_SYNC | 0x0060 | W | 0x00000000 | レベルセンシティブ同期イネーブルレジスタ |

サイズ: B = バイト (8 ビット) アクセス。 HW = ハーフワード (16 ビット) アクセス。 W = WORD (32 ビット) アクセス。

<!-- Source CN PDF p.32, block 213 -->

オフセット 0x4 は方向レジスタ、オフセット 0x0 はデータ レジスタです。方向レジスタ 0xff790004 を読み取ると、0x6a400000 が返されます。そのビットは次のように対応します。

<!-- Source CN PDF p.32, block 214 -->

| gpio4d | gpio4c | gpio4b | gpio4a |
|---|---|---|---|
| 0x6a | 0x40 | 0x00 | 0x00 |

<!-- Source CN PDF p.32, block 215 -->

16 進数の各ペアは、右から左にピン 0 ～ 7 に対応する 8 つの 2 進ビットに変換されます。たとえば、0x6a は 0110 1010 になり、そのビットは右から左に gpio4d0 ～ gpio4d7 を表します。レジスタの説明によると、次のようになります。

<!-- Source CN PDF p.32, block 216 -->

![中国産出先の技術的な図、p.32](/docs/rockchip-gpio/assets/cn-p32-figure2.webp)

*中国の情報源からの技術図、PDF p.32.*

`RK3399 TRM` — アドレス: 運用ベース + オフセット (`0x0004`)。ポート A データ方向レジスタ。

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 31:0 | RW | 0x00000000 | gpio_swporta_ddr: このレジスタに書かれている値が独立してポートAの対応するデータビットの方向を制御します。 0:入力(デフォルト); 1:出力。 |

<!-- Source CN PDF p.32, block 217 -->

gpio4b0 は、現在入力中です。出力が0xFF790000の場合、ハイ/ローレベルが表示されます。入力モードの場合は、入力レベルを決定する 0xFF790050 (GPIO_EXT_PORTA) をお読みください。

<!-- Source CN PDF p.33, block 218 -->

#### 8.1.2 U-Boot の IO ツール {#812-io-tool-in-u-boot}

<!-- Source CN PDF p.33, block 219 -->

U-Boot の起動中に Ctrl + C を押したままにして、コマンド ラインに入ります。 U-Boot には多数のコマンドが用意されています。入力 ？現在サポートされているものをリストするには:

<!-- Source CN PDF p.33, block 220 -->

```text
=> ?
? - alias for 'help'
android_print_hdr- print android image header
base - print or set address offset
bdinfo - print Board Info structure
bidram_dump- Dump bidram layout
boot - boot default, i.e., run 'bootcmd'
……
iomem - Show iomem data by device compatible(high priority) or node name
……
md - memory display
……
```

<!-- Source CN PDF p.33, block 221 -->

以前のバージョンの場合は、次の構成を使用し、U-Boot を再構築してダウンロードします。

<!-- Source CN PDF p.33, block 222 -->

IO コマンドを使用するには、次のマクロを有効にします。

<!-- Source CN PDF p.33, block 223 -->

```text
diff --git a/include/configs/rk_default_config.h b/include/configs/rk_default_config.h
index 9852917d4f..305de26347 100755
--- a/include/configs/rk_default_config.h
+++ b/include/configs/rk_default_config.h
@@ -304,7 +304,7 @@
/* rk io command tool */
-#undef CONFIG_RK_IO_TOOL
+#define CONFIG_RK_IO_TOOL
```

<!-- Source CN PDF p.33, block 224 -->

U-Boot では md コマンドも使用できます。

<!-- Source CN PDF p.33, block 225 -->

md を使用するには、次のマクロを追加します。

<!-- Source CN PDF p.33, block 226 -->

```text
diff --git a/include/configs/rk33plat.h b/include/configs/rk33plat.h
index 0906c0c091..3f94e9eabe 100755
--- a/include/configs/rk33plat.h
+++ b/include/configs/rk33plat.h
@@ -140,6 +140,7 @@
#define CONFIG_RK_GPIO_EXT_FUNC
#define CONFIG_CHARGE_LED
#define CONFIG_POWER_FUSB302
+ #define CONFIG_CMD_MEMORY
#endif
#if defined(CONFIG_RKCHIP_RK322XH)
```

<!-- Source CN PDF p.33, block 227 -->

ブート遅延を設定します。

<!-- Source CN PDF p.34, block 228 -->

```text
diff --git a/common/autoboot.c b/common/autoboot.c
index c27cc2c751..fe28adb2fd 100644
--- a/common/autoboot.c
+++ b/common/autoboot.c
@@ -146,6 +146,7 @@ static int abortboot_normal(int bootdelay)
{
int abort = 0;
unsigned long ts;
+ bootdelay = 3; //此处添加时间可自由定义，单位：秒
#ifdef CONFIG_MENUPROMPT
printf(CONFIG_MENUPROMPT);
```

<!-- Source CN PDF p.34, block 229 -->

これらのオプションは、デフォルトの Rockchip 構成で有効になっています。ソースでは、レジスタ アクセスには md コマンドを推奨しています。操作は次のとおりです。

<!-- Source CN PDF p.34, block 230 -->

```text
// 读操作
md - memory display
Usage: md [.b, .w, .l, .q] address [# of objects]
// 写操作
mw - memory write (fill)
Usage: mw [.b, .w, .l, .q] address value [count]
```

<!-- Source CN PDF p.34, block 231 -->

読み取り例: アドレス 0x76000000 から始まる 0x10 個の連続したデータを表示します。

<!-- Source CN PDF p.34, block 232 -->

```text
=> md.l 0x76000000 0x10
76000000: fffffffe ffffffff ffffffff ffffffff ................
76000010: ffffffdf ffffffff feffffff ffffffff ................
76000020: ffffffff ffffffff ffffffff ffffffff ................
76000030: ffffffff ffffffff ffffffff ffffffff ................
```

<!-- Source CN PDF p.34, block 233 -->

書き込み例: アドレス 0x76000000 に 0x1234 を割り当てます。

<!-- Source CN PDF p.34, block 234 -->

```text
=> mw.l 0x76000000 0xffff1234 // 高16位有mask
=> md.l 0x76000000 0x10 // 回读
76000000: ffff1234 ffffffff ffffffff ffffffff ................
76000010: ffffffdf ffffffff feffffff ffffffff ................
76000020: ffffffff ffffffff ffffffff ffffffff ................
76000030: ffffffff ffffffff ffffffff ffffffff ................
```

<!-- Source CN PDF p.34, block 235 -->

### 8.2 IOMUX ツール {#82-iomux-tool}

<!-- Source CN PDF p.34, block 236 -->

iomuxは、ロックチップピンキールデバイスへのioctl呼び出しを介してGPIOピンを取得およびセットするGCCコンパイルバイナリです。 デフォルトでは無効になっています。 defconfigでCONFIG_ROCKCHIP_IOMUX=yを設定してください。

<!-- Source CN PDF p.34, block 237 -->

iomux ツールのソース:

<!-- Source CN PDF p.34, block 238 -->

```text
kernel/tools/testing/selftests/rkpinctrl/iomux.c
```

<!-- Source CN PDF p.34, block 239 -->

ビルド方法:

<!-- Source CN PDF p.35, block 240 -->

```text
gcc kernel/tools/testing/selftests/rkpinctrl/iomux.c -o iomux
```

<!-- Source CN PDF p.35, block 241 -->

使用法:

<!-- Source CN PDF p.35, block 242 -->

例:GPIO0_B7を func1 に設定します。

<!-- Source CN PDF p.35, block 243 -->

```text
[root@RK3588:/]# iomux 0 15 1
```

<!-- Source CN PDF p.35, block 244 -->

例:GPIO0_B7 iomux を取得します。

<!-- Source CN PDF p.35, block 245 -->

```text
[root@RK3588:/]# iomux 0 15
mux get (GPIO0-15) = 1
```

<!-- Source CN PDF p.35, block 246 -->

### 8.3 Pinconfig ツール {#83-pinconfig-tool}

<!-- Source CN PDF p.35, block 247 -->

PinConfigは、統一されたIO構成と検証を備えたハードウェアおよびソフトウェアエンジニアを提供します。 ソースのサポートされているチップは、RK3588、RK3566、RK3568、RV1126、RV1109です。

<!-- Source CN PDF p.35, block 248 -->

詳細な手順については、ツールに付属のPinConfig_UserManual.pdfを参照してください。

<!-- Source CN PDF p.35, block 249 -->

### 8.4 ピンデバッグツール {#84-pindebug-tool}

<!-- Source CN PDF p.35, block 250 -->

PinDebugは、iomux をクエリし、ピンプロパティの設定を行うためのピンデバッグツールです。 ソースのサポートされているチップは、RK3588、RK3566、RK3568、RV1126、RV1109、RV1106、RV1103、RK3528 です。

<!-- Source CN PDF p.35, block 251 -->

詳細な手順については、ツールに付属のPinDebug_UserManual.pdfを参照してください。

<!-- Source CN PDF p.35, block 252 -->

## 9. . GPIOトラブルシューティング手順 {#9-gpio-troubleshooting-procedure}

<!-- Source CN PDF p.35, block 253 -->

この章では、GPIO の基本的なトラブルシューティング手順を説明します。 GPIO の入力または出力を制御できない場合は、次の手順に従ってください。

<!-- Source CN PDF p.35, block 254 -->

### 9.1 電源の確認 {#91-verify-the-power-supply}

<!-- Source CN PDF p.35, block 255 -->

GPIO 電源端子の電源電圧を測定します。 回路図と正常で一貫性がありますか? DTS io-domain の設定は正しいですか? io-domain のレジスタを io で読み込むための最も直接チェックです。 パワードメインの設定については、IO-Domain の章を参照してください。

<!-- Source CN PDF p.35, block 256 -->

### 9.2 IO多重化の検証 {#92-verify-io-multiplexing}

<!-- Source CN PDF p.35, block 257 -->

GPIO 制御エラーのほとんどは、ピンが別の機能に多重化されているために発生します。 GPIO デバッグ ツール (通常は io) を使用して、多重化レジスタを直接読み取ります。デバッグツールの章を参照してください。一時的な DTS ファイルを使用して事前チェックを行うこともできます。

<!-- Source CN PDF p.36, block 258 -->

### 9.3 GPIO クロック状態の確認 {#93-verify-gpio-clock-state}

<!-- Source CN PDF p.36, block 259 -->

例えば、IO ツールで GPIO4 レジスタを読み込みます。

<!-- Source CN PDF p.36, block 260 -->

```text
ff790000: 42400000 42400000 42400000 42400000
ff790010: 42400000 42400000 42400000 42400000
ff790020: 42400000 42400000 42400000 42400000
ff790030: 42400000 42400000 42400000 42400000
ff790040: 42400000 42400000 42400000 42400000
ff790050: 42400000 42400000 42400000 42400000
ff790060: 42400000 42400000 42400000 42400000
ff790070: 42400000 42400000 42400000 42400000
ff790080: 42400000 42400000 42400000 42400000
ff790090: 42400000 42400000 42400000 42400000
ff7900a0: 42400000 42400000 42400000 42400000
ff7900b0: 42400000 42400000 42400000 42400000
ff7900c0: 42400000 42400000 42400000 42400000
ff7900d0: 42400000 42400000 42400000 42400000
ff7900e0: 42400000 42400000 42400000 42400000
ff7900f0: 42400000 42400000 42400000 42400000
```

<!-- Source CN PDF p.36, block 261 -->

結果のすべての値は疑わしい同一です。 ioで読み込まれる一部の値またはすべての値が同じ異常な値である場合、 GPIOクロックは無効化され、読み取り/書き込みが利用できなくなります。 RK3399 GPIO4時計を有効にします。 RK3399 TRM をgpio4_enで検索します。

<!-- Source CN PDF p.36, block 262 -->

![中国産出先の技術的な図、p.36](/docs/rockchip-gpio/assets/cn-p36-figure1.webp)

*中国の情報源からの技術図、PDF p.36.*

`CRU_CLKGATE_CON31` — アドレス: 操作ベース+オフセット(`0x037c`)。 内部クロックゲートレジスタ31。 CRUベースFF76_0000、サイズ64K。

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 5 | RW | 0x0 | pclk_gpio4_en:pclk_gpio4クロックディスカブルビット。 とき、ハイ、時計を無効にします。 |

<!-- Source CN PDF p.36, block 263 -->

io を使用して、現在の GPIO4 クロックの状態を最初に読みます。 高いレジスタビットは無効です。

<!-- Source CN PDF p.36, block 264 -->

```text
io -4 -l 0x100 0xFF76037C
ff76037c: 000001b8 00000010 00000000 0000002a
ff76038c: 00000000 00000000 00000000 00000000
ff76039c: 00000000 00000000 00000000 00000000
ff7603ac: 00000000 00000000 00000000 00000000
ff7603bc: 00000000 00000000 00000000 00000000
ff7603cc: 00000000 00000000 00000000 00000000
ff7603dc: 00000000 00000000 00000000 00000000
ff7603ec: 00000000 00000000 00000000 00000000
ff7603fc: 00000000 00000000 000 00000 00000000
ff76040c: 00000000 00000000 00000000 00000000
ff76041c: 00000000 00000000 00004040 00000000
ff76042c: 00000014 00000000 00000000 00000000
ff76043c: 00000000 00000000 00000000 00000000
ff76044c: 00000000 00000000 00000000 00000000
ff76045c: 00000000 00000000 00000000 00000000
ff76046c: 00000000 00000000 00000000 00000000
```

<!-- Source CN PDF p.37, block 266 -->

結果 0x000001b8 は、バイナリ 0001 1011 1000 です。 GPIO4 の時計は、ビット 5 に相当します。そのビットは 1 です。 無効です。 通常の io が読み書きできるようにします。

<!-- Source CN PDF p.37, block 267 -->

```text
io -4 -w 0xFF76037C 0x00200000
io -4 -l 0x100 0xFF790000
ff790000: 42000000 6a400000 00000000 00000000
ff790010: 00000000 00000000 00000000 00000000
ff790020: 00000000 00000000 00000000 00000000
ff790030: ffffffff ffffffff 00000000 00000000
ff790040: 00000000 9434d0f9 00000000 00000000
ff790050: 438b2f06 00000000 00000000 00000000
ff790060: 00000000 00000000 00000000 3230372a
ff790070: 00000000 00000000 00000000 00000000
ff790080: 42000000 6a400000 00000000 00000000
ff790090: 00000000 00000000 00000000 00000000
ff7900a0: 00000000 00000000 00000000 00000000
ff7900b0: ffffffff ffffffff 00000000 00000000
ff7900c0: 00000000 9434d0f9 00000000 00000000
ff7900d0: 438b2f06 00000000 00000000 00000000
ff7900e0: 00000000 00000000 00000000 3230372a
ff7900f0: 00000000 00000000 00000000 00000000
```

<!-- Source CN PDF p.37, block 268 -->

レジスタに書き込む以外に、sys インターフェイスを通じてクロックを有効にすることもできます。次に例を示します。

<!-- Source CN PDF p.37, block 269 -->

```text
console:sys/kernel/debug/clk # cat clk_summary | grep gpio3
pclk_gpio3 0 1 0 100000000 0 0 50000
console:sys/kernel/debug/clk # ls pclk_gpio3
pclk_gpio3/clk_accuracy pclk_gpio3/clk_parent
pclk_gpio3/clk_available_parent pclk_gpio3/clk_phase
pclk_gpio3/clk_duty_cycle pclk_gpio3/clk_prepare_count
pclk_gpio3/clk_enable_count pclk_gpio3/clk_protect_count
pclk_gpio3/clk_flags pclk_gpio3/clk_rate
pclk_gpio3/clk_notifier_count
console:sys/kernel/debug/clk # echo 1 > pclk_gpio3/clk_enable_count
console:sys/kernel/debug/clk # cat clk_summary | grep gpio3
    pclk_gpio3 1 2 0 100000000 0 0 50000
```

<!-- Source CN PDF p.38, block 270 -->

注: GPIO クロックが有効かどうかは、割り込み中やデータ転送中など、GPIO がアクティブであるかどうかによって決まります。これは、構成や API 呼び出しによって直接決定されるものではありません。

<!-- Source CN PDF p.38, block 271 -->

### 9.4 他の GPIO ドライバーによって引き起こされる競合を確認する {#94-check-conflicts-caused-by-other-gpio-drivers}

<!-- Source CN PDF p.38, block 272 -->

GPIO が複数の設定とパワードメインの設定を正しく行っているように意図したピンが、オシロスコープの波形は、ドライバーの高い/低トランジションに従わないと、別のドライバが動作する可能性があります。 gpio_direction_output および gpio_direction_input でデバッグ出力を追加して、すべての GPIO 操作を印刷します。

<!-- Source CN PDF p.38, block 273 -->

```text
drivers/gpio/gpiolib.c
int gpiod_direction_input(struct gpio_desc *desc)
{
    + pr_info("%s: %d\n", __func__, desc_to_gpio(desc));
    ......
}
int gpiod_direction_output(struct gpio_desc *desc, int value)
{
    + pr_info("%s: %d\n", __func__, desc_to_gpio(desc));
    ......
}
```

<!-- Source CN PDF p.38, block 274 -->

RK3588 gpio4b3の制御不能な動作を調べるために、まずこのコマンドを使用して、gpio4a0のベースピン番号を決定します。

<!-- Source CN PDF p.38, block 275 -->

```text
root@rk3588-buildroot:/# cat /sys/kernel/debug/gpio
gpiochip0: GPIOs 0-31, parent: platform/fd8a0000.gpio, gpio0:
 gpio-26 ( |GTP_RST_PORT ) out hi
 gpio-27 ( |GTP_INT_IRQ ) in hi
gpiochip1: GPIOs 32-63, parent: platform/fec20000.gpio, gpio1:
 gpio-41 ( |vcc-mipicsi0-regulat) out lo
 gpio-42 ( |vcc-mipicsi1-regulat) out lo
gpiochip2: GPIOs 64-95, parent: platform/fec30000.gpio, gpio2:
 gpio-76 ( |reset ) out hi ACTIVE LOW
 gpio-77 ( |hdmirx-det ) in hi ACTIVE LOW
 gpio-84 ( |vcc-mipidcphy0-regul) out hi
gpiochip3: GPIOs 96-127, parent: platform/fec40000.gpio, gpio3:
 gpio-96 ( |bt_default_wake_host) in lo
 gpio-113 ( |ircut-open ) out lo
 gpio-115 ( |vcc3v3-pcie30 ) out lo
#gpio4a0的引脚首编号为128
gpiochip4: GPIOs 128-159, parent: platform/fec50000.gpio, gpio4:
 gpio-130 ( |reset ) out hi
 gpio-133 ( |reset ) out hi
 gpio-134 ( |sbu1-dc ) out lo
 gpio-135 ( |sbu2-dc ) out hi
 gpio-136 ( |vcc5v0-host ) out hi
gpio-137 ( |enable ) out lo
gpio-138 ( |enable ) out lo
gpio-152 ( |vbus5v0-typec ) out lo
```

<!-- Source CN PDF p.39, block 277 -->

gpio4b3 ピン番号を計算します。

<!-- Source CN PDF p.39, block 278 -->

```text
gpio4b3 = 128 + (B-A) * 8 + 3 = 128 + 1 * 8 + 3 = 139
```

<!-- Source CN PDF p.39, block 279 -->

139 を含むメッセージを探します。

<!-- Source CN PDF p.39, block 280 -->

```text
root@rk3588-buildroot:/# dmesg | grep "gpiod_direction_output"
[ 1.460212] gpiod_direction_output: 152
[ 1.460291] gpiod_direction_output: 115
[ 1.460391] gpiod_direction_output: 136
......
[ 1.735094] gpiod_direction_output: 133
[ 1.806359] gpiod_direction_output: 139 #有驱动控制了gpio4b3
[ 2.136271] gpiod_direction_output: 113
```

<!-- Source CN PDF p.39, block 281 -->

### 9.5 GPIO レジスタの検証 {#95-verify-gpio-registers}

<!-- Source CN PDF p.39, block 282 -->

IO パワー ドメインと IO リセットが正しいことが確認された場合は、io を使用して GPIO レジスタを直接読み書きして、ソフトウェア構成が原因であるかどうかを最終的に判断します。

<!-- Source CN PDF p.39, block 283 -->

次の 3 つの GPIO レジスタを確認します。

<!-- Source CN PDF p.39, block 284 -->

ポートデータレジスタ: GPIO 出力レジスタ (Low/High)

<!-- Source CN PDF p.39, block 285 -->

ポートデータ方向レジスタ: GPIO 方向レジスタ (入力/出力)

<!-- Source CN PDF p.39, block 286 -->

外部ポート データ レジスタ: 実際の GPIO 外部ポート レベル (Low/High)

<!-- Source CN PDF p.39, block 287 -->

たとえば、GPIO が High に設定されている場合、出力レジスタが 1、方向レジスタが 1 であるが外部ポート レベルが 0 の場合、原因はハードウェアである可能性が高く、外部回路が GPIO を Low に引き下げています。

<!-- Source CN PDF p.39, block 288 -->

## 日 時 よくある質問 {#10-faq}

<!-- Source CN PDF p.39, block 289 -->

### 10.1 電源投入時に出力レベルを制御できない {#101-output-level-cannot-be-controlled-at-power-on}

<!-- Source CN PDF p.39, block 290 -->

ソフトウェアは、電源オンですぐにレベルを制御することができません。 デフォルトのハードウェア状態が必要なプルアップまたはプルダウンを持っているGPIOを選択します。 外部の回路なしでRK3399 gpio2c2を使用して、データシートのデフォルト状態かスキーマティックピン名でサフィックスを確認します。

<!-- Source CN PDF p.39, block 291 -->

![中国産出先の技術的な図、p.39](/docs/rockchip-gpio/assets/cn-p39-figure1.webp)

*中国の情報源からの技術図、PDF p.39.*

<!-- Source CN PDF p.40, block 292 -->

電源投入時にハイレベルにするには、-u サフィックスが付いた GPIO ピンを選択します。低レベルの場合は、-d を使用して選択します。

<!-- Source CN PDF p.40, block 293 -->

一部のピンはデフォルトでは GPIO ではありません。 TRM の多重化レジスタのリセット値を確認します。たとえば、JTAG ピンはデフォルトで JTAG モードになります。

<!-- Source CN PDF p.40, block 294 -->

### 10.2 スプリアス GPIO 割り込み {#102-spurious-gpio-interrupts}

<!-- Source CN PDF p.40, block 295 -->

洗練された GPIO の中断のために、pcfg_pull_none_smt として GPIO を構成することによって Schmitt のトリガー モードを有効にして下さい。

<!-- Source CN PDF p.40, block 296 -->

### 10.3 RV1103/RV1106 gpio3b0~gpio3c3は制御できません {#103-rv1103rv1106-gpio3b0gpio3c3-cannot-be-controlled}

<!-- Source CN PDF p.40, block 297 -->

RV1103/RV1106 gpio3b0~gpio3c3は特別です:GPIOモードは付加的な登録構成を要求し、それらは入力だけである場合もあります。 当社グループのGPIOモードとMIPIモードは、相互に限定しています。 次の手順に従ってください:

<!-- Source CN PDF p.40, block 298 -->

```text
io -4 0xFF3B4804 0x40000000 #使能gpio3b的clk
io -4 0xFF3B4808 0x00100000 #使能gpio3c的clk
io -4 0xFF3E8000 0x7D #Clk/data lane enable
io -4 0xFF3E8080 0x5F #MIPI/LVDS enable
# 如果引脚是gpio3b6~gpio3b7和gpio3c0~gpio3c，则配置0xFF3E844C寄存器
io -4 0xFF3E844C 0x00010001 #切换csi_dphy_path0为TLL_MODE
# 如果引脚是gpio3b0~gpio3b5，则配置0xFF3E884C寄存器
io -4 0xFF3E884C 0x00010001 #切换csi_dphy_path1为TLL_MODE
io -4 0xFF55804c 0x00070000 #设置GPIO3_B4复用寄存器
```

<!-- Source CN PDF p.40, block 299 -->

### 10.4 RV1108 gpio1a0~gpio1b1は制御できません {#104-rv1108-gpio1a0gpio1b1-cannot-be-controlled}

<!-- Source CN PDF p.40, block 300 -->

ソーステキストは、RV1108 gpio3b0~gpio3c3 を参照します。 GPIO として設定するには、以下の通り DPHY_LVDS_TTL を TTL モードに設定します。

<!-- Source CN PDF p.40, block 301 -->

```text
io -4 0x2022838C 0x00000004 #enable TTL mode，disable LVDS mode，disable mipi mode
io -4 0x202283AC 0x000000fd #disable Data Lane，disable Clock Lane
```

<!-- Source CN PDF p.40, block 302 -->

### 10.5 RK3588 gpio4d2およびgpio4d3は制御できません {#105-rk3588-gpio4d2-and-gpio4d3-cannot-be-controlled}

<!-- Source CN PDF p.40, block 303 -->

RK3588 では、RK3576 などの他のプラットフォームで同じ問題で、GPIO モードを選択する前にマニュアルで force_jtag に相談してください。

<!-- Source CN PDF p.41, block 304 -->

![中国産の原料、p.41の技術的な図](/docs/rockchip-gpio/assets/cn-p41-figure1.webp)

*中国の情報源からの技術図、PDF p.41.*

`SYS_GRF_SOC_CON6` — アドレス: 運用ベース+オフセット(`0x0318`)

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 31:16 | WO | 0x0000 | write_enable: 個々の書き込みは、下 16 ビットごとに有効になります。 1'b0: 書き込みアクセス無効; 1'b1: 書き込みアクセスを有効にします。 |
| 15 | RW | 0x0 | pciephy_dtb_sel: PCIEPHY DTB 選択 1'b0: IO に出力される PCIE0 PHY DTB を選択します。1'b1: IO に出力される PCIE1 PHY DTB を選択します。 |
| 14 | RW | 0x1 | force_jtag: JTAG に SDMMC IO を強制することを可能にします。 force_jtag が高ければ、gpio4_d2_sel は 0x1 です、gpio4_d3_sel は 0x1 であり、SDMMC_DETECTN は非アクティブで、SDMMC IO を CPU JTAG 機能に転換します。 |

<!-- Source CN PDF p.41, block 305 -->

デフォルト force_jtag ビットをクリアします。

<!-- Source CN PDF p.41, block 306 -->

```text
io -4 0xFD58C318 0x40000000 #disable force_jtag
io -4 0xFD5F8098 0x0F000000 #iomux set to gpio
```

<!-- Source CN PDF p.41, block 307 -->

### 10.6 /sys/class/gpio が Android SDK にありません {#106-sysclassgpio-is-missing-from-the-android-sdk}

<!-- Source CN PDF p.41, block 308 -->

device/rockchip/rk3588/BoardConfig.mk では、`BOARD_BUILD_GKI := false` を設定し、カーネルの設定で CONFIG_DEBUG_GPIO と CONFIG_GPIO_SYSFS を有効にします。

<!-- Source CN PDF p.41, block 309 -->

### 10.7 不正な GPIO レベルのリードバック {#107-incorrect-gpio-level-readback}

<!-- Source CN PDF p.41, block 310 -->

1\。 IOMUX は GPIO として構成されていますか?

<!-- Source CN PDF p.41, block 311 -->

2\。 GPIO DDR レジスタは入力用に設定されていますか?

<!-- Source CN PDF p.41, block 312 -->

3\。 GPIOクロックは有効になっていますか?

<!-- Source CN PDF p.41, block 313 -->

4\。 GPIO には内部/外部プルアップがありますか?

<!-- Source CN PDF p.41, block 314 -->

5\. GPIOレベルをチェックするためにGPIO_EXT_PORTを読みます。 このレジスタは実際のピンレベルを反映していますので、 IOMUXとDDRは正しく構成されなければならないし、プルは高インピーダンス状態を残さない必要があります。

<!-- Source CN PDF p.41, block 315 -->

### 10.8 GPIO 割り込みを特定のコアにバインドする {#108-binding-a-gpio-interrupt-to-a-specific-core}

<!-- Source CN PDF p.41, block 316 -->

次のパッチは、CPU2への割込みの類縁を変化させます:

<!-- Source CN PDF p.41, block 317 -->

```text
--- a/drivers/gpio/gpio-rockchip.c
+++ b/drivers/gpio/gpio-rockchip.c
@@ -579,6 +579,25 @@ static int rockchip_interrupts_register(struct rockchip_pin_bank *bank)
        irq_set_chained_handler_and_data(bank->irq,
                                         rockchip_irq_demux, bank);
+ // +++ 新增：设置中断亲和性到CPU2 +++
+ {
+ struct cpumask cpumask;
+ int cpu = 2; // 指定CPU2
+
+ // 检查CPU2是否有效
+ if (cpu < num_possible_cpus()) {
+ cpumask_clear(&cpumask);
+ cpumask_set_cpu(cpu, &cpumask);
+ if (irq_set_affinity_hint(bank->irq, &cpumask)) {
+ dev_warn(bank->dev, "Failed to set IRQ affinity for CPU%d\n", cpu);
+ } else {
+ dev_warn(bank->dev, "IRQ%d affinity set to CPU%d\n", bank->irq, cpu);
+ }
+ } else {
+ dev_warn(bank->dev, "Invalid CPU%d for IRQ affinity\n", cpu);
+ }
+ }
+
        return 0;
 }
```

<!-- Source CN PDF p.42, block 319 -->

### 10.9 GPIO 割り込み応答レイテンシ {#109-gpio-interrupt-response-latency}

<!-- Source CN PDF p.42, block 320 -->

1\。割り込みアフィニティを変更します。

<!-- Source CN PDF p.42, block 321 -->

2\. CONFIG_HZ=1000 // タイマーのティック間隔を変更します

<!-- Source CN PDF p.42, block 322 -->

- 1000 などの高い HZ 値: タイマー割り込みは 1ms ごとに発生し、スケジューラーは新しいタスクに応答するまでに最大で 1ms の遅延が発生します。
- 100 などの低い HZ 値: 10ms ごとに割り込みが発生し、タスクスイッチの遅延が 10ms に達する可能性があります。

<!-- Source CN PDF p.42, block 323 -->

3\。 CPU周波数を上げます。

<!-- Source CN PDF p.42, block 324 -->

4\。 `docs\Patches\Real-Time-Performance` のドキュメントに従ってリアルタイム パッチを適用します。

{% endraw %}
