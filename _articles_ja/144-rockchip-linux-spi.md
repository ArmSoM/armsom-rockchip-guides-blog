---
title: 'RockchipLinux SPI開発者ガイド: マスター/スレーブ、ドライバーとパフォーマンス'
description: 'RockchipLinux SPI開発者ガイド: Master/Slave、ドライバ、パフォーマンス — V3.7.0'
excerpt: 'RockchipLinux SPI開発者ガイド: Master/Slave、ドライバ、パフォーマンス — V3.7.0'
translation_key: 144-rockchip-linux-spi
slug: 144-rockchip-linux-spi
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- SPI
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

プラットフォーム参照、ソース RK-KF-YF-020(CN)/RK-KF-YF-075(EN) V3.7.0、リストされているRockchip SoCs および Linux 4.4/4.19+ BSP; 各機能を確認します。 マッチングアームSoMボード/SDKは確認せず、ハードウェア検証は行いません。 SoC、カーネル、パッチ、コントローラーインスタンス、IOMUX、電圧、配線をチェックします。 コマンド/結果は、ArmSoM測定ではなく、ベンダーの例です。 中国語のテクニカルベースラインを英語のみでフォローする4つの言語がすべて追加されます。 ソースの一例を、無声に混ぜ合わせるのではなく、最後に別々に保持します。 中国語の数字はZHに役立ちます。英語の原物はEN/RU/DEに役立ちます。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

<!-- cn PDF p.6 -->

## 1. . RockchipSPIの特徴 {#1-feature-of-rockchip-spi}

<!-- cn PDF p.6 -->

SPI(シリアル周辺インターフェース) Linux 4.4 の機能: デフォルトで Motorola SPI; 8/16 ビットの単語; プログラム可能なクロック; 4 つのモード; 1 つまたは 2 つの破片はコントローラーごとに選択します。 スレーブモードでは、転送時やCS1N置換時にGPIO切替なしで、SPI_CS0NのみがCS入力として機能する場合があります。 Linux 4.19 では、フレームワーク内でスレーブとマスターの両方をさらにサポートしています。 (中国語ベースライン、英語のソースのみ SPI スレーブモードを保持する) ワーディングは採用されていません。)

<!-- cn PDF p.6 -->

### 1.1 SPIインターフェイス率 {#11-spi-interface-rate}

<!-- cn PDF p.6 -->

| SOC | マスターモードインターフェイス最高速度 | スレーブモード インターフェイス最高速度 |
| --- | --- | --- |
| RK3506 | 50MHz | 50MHz |
| RV1126B | 50MHz/25MHz/20MHz | 50MHz/25MHz/20MHz |
| RV1106B/RV1103B | 50MHz | 33MHz |
| RK3576 | 50MHz | 33MHz |
| RK3562 | 50MHz | 33MHz |
| RK3528 | 50MHz | 33MHz |
| RV1106/RV1103 | 50MHz | 33MHz |
| RK3588 | 50MHz | 33MHz |
| RV1126/RV1109 | 50MHz | 16MHz |
| RK3568 | 50MHz | 33MHz |
| RK1808 | 50MHz | 16MHz |
| RK3308 | 50MHz | 16MHz |
| スタッフ | 50MHz | 16MHz |

<!-- cn PDF p.7 -->

注:インターフェイスの最大速度は理論的な速度であり、デバイスのPCB配線の品質に影響されます。 実際の測定は、PLL戦略の理由により優先されるものとし、一部のプラットフォームは、上限値に正確に周波数を分割することはできません。 実際には、RV1126Bの周波数分裂値が優先され、異なるSPIインターフェイスのサポートは最大速度が変化します。 spi1m1は50MHz、spi0m0まで対応しています。25MHzまで対応しますが、他のすべてのSPIインターフェイスは20MHzまで制限されています。

<!-- cn PDF p.7 -->

## 2. . カーネルソフトウェア {#2-kernel-software}

<!-- cn PDF p.7 -->

### 2.1 コードパス {#21-code-path}

<!-- cn PDF p.7 -->

```text
drivers/spi/spi.c                spi驱动框架
drivers/spi/spi-rockchip.c       rk spi各接⼝实现
drivers/spi/spi-rockchip-slave.c rk spi slave各接⼝实现
drivers/spi/spidev.c             创建spi设备节点，⽤⼾态使⽤。
drivers/spi/spi-rockchip-test.c  spi测试驱动，需要⾃⼰⼿动添加到Makefile编译
Documentation/spi/spidev_test.c  ⽤⼾态spi测试⼯具
```

<!-- cn PDF p.7 -->

### 2.2 SPI装置構成:マスター ポートとしてRK SPI {#22-spi-device-configuration-rk-spi-as-master-port}

<!-- cn PDF p.7 -->

カーネルの構成

<!-- cn PDF p.7 -->

```text
Device Drivers  --->
    [*] SPI support  --->
        <*>   Rockchip SPI controller driver
```

<!-- cn PDF p.7 -->

DTSノード構成

<!-- cn PDF p.7 -->

```text
&spi1 {                                             //引⽤spi 控制器节点
    status = "okay";
    //assigned-clocks = <CLK_SPI1>;                 //默认不⽤配置，CLK_SPIn 请从 soc 对应的 dtsi ⾥确认
    //assigned-clock-rates = <200000000>;           //默认不⽤配置，SPI 设备⼯作时钟值
    //dma-names;                                    //默认不⽤配置，关闭 DMA ⽀持，仅⽀持 IRQ 传输
    //rockchip,poll-only;                           //默认不⽤配置，开启后强制使⽤ CPU 传输，仅⽀持 master mode 下配置
    //rx-sample-delay-ns = <10>;                    //默认不⽤配置，读采样延时，详细参考 “常⻅问 题”“延时采样时钟配置⽅案” 章节
    //rockchip,autosuspend-delay-ms = <500>;        //默认不⽤配置，Runtime PM autosuspend 延 时，详细参考 “SPI 传输速率及 CPU 负载优化”
    //rockchip,rt;                                  //默认不⽤配置，将spi数据传输进程放到 SCHED_FIFO类中，其优先级为50
    spi_test@10 {
        compatible ="rockchip,spi_test_bus1_cs0";   //与驱动对应的名字
        reg = <0>;                                  //⽚选0或者1
        spi-cpha;                                   //设置 CPHA = 1，不配置则为 0
        spi-cpol;                                   //设置 CPOL = 1，不配置则为 0
        spi-lsb-first;                              //IO 先传输 lsb
        spi-max-frequency = <24000000>;             //spi clk输出的时钟频率，不超过50M
        status = "okay";                            //使能设备节点
    };
};
```

<!-- cn PDF p.8 -->

spi-max周波数は、スピックルの割り当てられたクロックから分かれた出力クロックです。 内部分裂は、さらに少なくとも2: spiclk割り当てられたクロックレート&gt; = 2*spi-max周波数です。 50MHz IO では、割り当てられたクロックレート = &lt;100000000&gt;、spi-max-frequency = &lt;50000000&gt;. PLLは、100MHzを上回らない最も近い値を選択します。 2で分割して約50MHz.。 24M以下のスピックルは設定しないでください。(中国ベースラインでは、Even DivisionとPLLのラウンドが明示的です。)

<!-- cn PDF p.8 -->

### 2.3 SPI装置構成: スレーブ ポートとして RK SPI {#23-spi-device-configuration-rk-spi-as-slave-port}

<!-- cn PDF p.8 -->

キーパッチ SPI スレーブソースコード spi-rockchip-slave.c を使用するのに推奨されるSDK バージョンの問題は、SDK が次のパッチを持っていることを確認してください。

<!-- cn PDF p.8 -->

```text
commit 10cbf3c2c93fca6e5ec6c99b5bdb319ca0494d45
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Tue Nov 21 10:58:57 2023 +0800

    spi: rockchip-slave: Add code

    1.Implement one msg mechanism
    2.Support SRAM extension by dts rockchip,sram property

    Change-Id: I0fccc5d4347294488b5382ad3ba5ae72b35610f2
    Signed-Off-By: Jon Lin <jon.lin@rock-chips.com>
```

<!-- cn PDF p.8 -->

指示 このようなパッチがない場合、顧客は直接Redmine FAEプロジェクト -&gt;文書 -&gt;開発構成 -&gt; SPIパスを参照することができます。 カーネルの構成

<!-- cn PDF p.8 -->

```text
Device Drivers  --->
    [*] SPI support  --->
        [*]   SPI slave protocol handlers
        [*]   Rockchip SPI Slave controller driver
```

<!-- cn PDF p.8 -->

DTSノード構成

<!-- cn PDF p.8 -->

```text
&spi1 {
    compatible = "rockchip,spi-slave";       //优先使⽤ SPI slave 专⽤驱动
    status = "okay";
    //ready-gpios = <&gpio1 RK_PD2 GPIO_ACTIVE_LOW>;//建议配置，SPI slave 完成传输配置的信号，详细 参考“内核 SPI Slave 软件”章节
    //rockchip,cs-inactive-disable;                 //默认不⽤配置，当 SPI master 时序 tod_cs （Clk Rise To CS Rise Time） 超过多个 io 时钟周期，应开启配置来屏蔽检测 cs 释放动作
    slave {                                         //按照框架要求，SPI slave ⼦节点的命名需以 "slave" 开始
        compatible ="rockchip,spi_test_bus1_cs0";
        reg = <0>;                                  //⽚选仅⽀持 0
        spi-cpha;                                   //设置 CPHA = 1，不配置则为 0
        spi-cpol;                                   //设置 CPOL = 1，不配置则为 0
        spi-lsb-first;                              //IO 先传输 lsb
        status = "okay";                            //使能设备节点
    };
};
```

<!-- cn PDF p.9 -->

注: RK SPI は DMA 伝送をデフォルトで有効化し、スレーブモードは DMA 伝送をオフにすることを推奨しません。 転送がコントローラーのキャッシュ数を超えた場合、ソフトウェアはDMA転送のためにそれを構成し、対応する伝送をタイムリーに中断することを避けます。

<!-- cn PDF p.9 -->

### 2.4 SPI スレーブ通知 {#24-spi-slave-notice}

<!-- cn PDF p.9 -->

#### 2.4.1 提案のパフォーマンスモード {#241-suggest-performance-mode}

<!-- cn PDF p.9 -->

マスターレートが一定の周波数を超えた場合、コントローラーキャッシュオーバーフローを引き起こしたDRAM周波数変換を回避するために、パフォーマンスモードで転送プロセスを設定することを推奨します。 bits_per_word = 8btis、マスターIOレートは5MHz bits_per_word = 16btis、マスターIOレートは10MHzリファレンスコードを上回ります:

<!-- cn PDF p.9 -->

```text
diff --git a/drivers/spi/spi-rockchip-test.c b/drivers/spi/spi-rockchip-test.c
index 544d6038919a..c1037153ff86 100644
--- a/drivers/spi/spi-rockchip-test.c
+++ b/drivers/spi/spi-rockchip-test.c
@@ -36,6 +36,8 @@
 #include <linux/platform_data/spi-rockchip.h>
 #include <linux/uaccess.h>
 #include <linux/syscalls.h>
+#include <soc/rockchip/rockchip-system-status.h>
+#include <dt-bindings/soc/rockchip-system-status.h>

 #define MAX_SPI_DEV_NUM 10
 #define SPI_MAX_SPEED_HZ       12000000 @@ -242,8 +244,10 @@ static ssize_t spi_test_write(struct file *file,
                }

                start_time = ktime_get();
+               rockchip_set_system_status(SYS_STATUS_PERFORMANCE);
                for (i = 0; i < times; i++)
                        spi_read_slt(id, rxbuf, size);
+               rockchip_clear_system_status(SYS_STATUS_PERFORMANCE);
                end_time = ktime_get();
                cost_time = ktime_sub(end_time, start_time);
                us = ktime_to_us(cost_time);
```

<!-- cn PDF p.10 -->

可能な場合、すべてのスレーブ転送を実行します。 set/clear はオーバーヘッドを持ちます。 アプリケーションレベルで設定して頻繁に呼び出しを回避します。 オーバーフローでは、スレーブはDMAとブロックを戻さずに終わらせません。 SPI-&gt;SPI_RISRを検査します。 中国語ベースラインは、退出できないと述べています。英語のソースは、編集記録に残された矛盾「ブロックと出口」と言います。

<!-- cn PDF p.10 -->

#### 2.4.2 提案 16bit 幅 {#242-suggest-16bits-width}

<!-- cn PDF p.10 -->

スレーブのfifo容量を最大限に活用して、バースト2を加速し、最小限に抑える。これは、スレーブエンドDMA伝送速度を加速し、不十分な動きのために積み重ねられているfifoを回避することができます。

<!-- cn PDF p.10 -->

#### 2.4.3 その他の注意事項 {#243-other-notes}

<!-- cn PDF p.10 -->

SPI スレーブ テスト ノート Spi はスレーブです。, 最初にスレーブ リードを開始します。, マスター 書き込みを開始します。, それ以外の場合は、スレーブはまだ読みませんし、マスターが既に書かれています。. スレーブ書き込み, マスター読み取りも最初のスレーブ書き込みを開始する必要があります, マスターは、クラックを送信した後だけのために, スレーブが動作します, マスターはすぐにデータを送るか、受信します. 例:第3章に基づく最初のスレーブ:echo は 0 1 16 &gt; /dev/spi_misc_test を書いて、マスター: echo は 0 1 16 &gt; /dev/spi_misc_test を読みました

<!-- cn PDF p.10 -->

### 2.5 SPIデバイスドライバ {#25-spi-device-driver}

<!-- cn PDF p.10 -->

デバイスのドライバーを登録します。

<!-- cn PDF p.10 -->

```text
#include <linux/init.h>
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/of.h>
#include <linux/spi/spi.h>

static int spi_test_probe(struct spi_device *spi)
{
    int ret;
    if(!spi)
        return -ENOMEM;
    spi->bits_per_word= 8;
    ret= spi_setup(spi);
    if(ret < 0) {
        dev_err(&spi->dev,"ERR: fail to setup spi\n");
        return-1;
    }

    return ret;
}

static int spi_test_remove(struct spi_device *spi)
{
    printk("%s\n",__func__);
    return 0;
}

static const struct of_device_id spi_test_dt_match[]= {
    {.compatible = "rockchip,spi_test_bus1_cs0", },
    {.compatible = "rockchip,spi_test_bus1_cs1", },
    {},
};
MODULE_DEVICE_TABLE(of, spi_test_dt_match);

static struct spi_driver spi_test_driver = {
    .driver = {
        .name  = "spi_test",
        .owner = THIS_MODULE,
        .of_match_table = of_match_ptr(spi_test_dt_match),
    },
    .probe = spi_test_probe,
    .remove = spi_test_remove,
};

static int __init spi_test_init(void)
{
    int ret = 0;
    ret = spi_register_driver(&spi_test_driver);
    return ret;
}
module_init(spi_test_init);

static void __exit spi_test_exit(void)
{
    return spi_unregister_driver(&spi_test_driver);
}
module_exit(spi_test_exit);
```

<!-- cn PDF p.11 -->

SPI の読み込みと書き込み操作については、include/linux/spi/spi.h を参照してください。

<!-- cn PDF p.12 -->

```text
static inline int
spi_write(struct spi_device *spi,const void *buf, size_t len)
static inline int
spi_read(struct spi_device *spi,void *buf, size_t len)
static inline int
spi_write_and_read(structspi_device *spi, const void *tx_buf, void *rx_buf, size_t len)
```

<!-- cn PDF p.12 -->

### 2.6 ユーザーモード SPI デバイス構成 {#26-user-mode-spi-device-configuration}

<!-- cn PDF p.12 -->

ユーザー モード SPI 装置はユーザー スペースで直接 SPI インターフェイスを作動させることを意味し、多くの SPI 周辺機器のドライバーがユーザーのスペースで動くことのために便利になります。 カーネルをドライバー開発を容易にするために変更する必要はありません。 カーネルの構成

<!-- cn PDF p.12 -->

```text
Device Drivers  --->
    [*] SPI support  --->
        [*]   User mode SPI device driver support
```

<!-- cn PDF p.12 -->

DTS の設定

<!-- cn PDF p.12 -->

```text
&spi0 {
    status = "okay";
    max-freq = <50000000>;
    spi_test@0 {
        compatible = "rockchip,spidev";
        reg = <0>;
        spi-max-frequency = <5000000>;
    };
};
```

<!-- cn PDF p.12 -->

ドライバーデバイスが正常に登録された後、この名前のようなデバイスが表示されます。 /dev/spidev1.1 spidev 操作のデモについては、次のを参照してください。 カーネル 4.4 Documentation/spi/spidev_test.c カーネル 4.19 以降 tools/spi/spidev_test.c カーネルプロジェクトがコンパイルされた後、対応するパスを入力し、標準のSPIアプリプログラムを直接コンパイルするために次のコマンドを入力します。

<!-- cn PDF p.12 -->

```text
make CROSS_COMPILE=~/path-to-toolchain/gcc-xxxxx-toolchain/bin/xxxx-linux-gnu-       # 选择 kernel 所⽤ CROSS_COMPILE
```

<!-- cn PDF p.12 -->

SPI スレーブデバイスの構成をサポートしています。 DTS構成サブノードが「ロックチップ、spidev」のままにすべきである「SPI デバイス構成:RK SPI」を参照してください。

<!-- cn PDF p.13 -->

### 2.7 サポート cs-gpios {#27-support-cs-gpios}

<!-- cn PDF p.13 -->

ユーザーは、spi-bus の cs-gpios 属性を使用して、gpio シミュレーション cs を実装して SPI チップ選択信号を拡張できます。 ユーザーは、Cs-gpios についてもっと知るために、カーネルのドキュメント Documentation/devicetree/bindings/spi/spi-bus.txt を参照することができます。

<!-- cn PDF p.13 -->

#### Linux 4.4の2.7.1構成 {#271-configuration-of-linux-44}

<!-- cn PDF p.13 -->

より多くのサポートパッチが必要です。 対応するパッチについては、RKエンジニアにお問い合わせください。

<!-- cn PDF p.13 -->

#### 2.7.2 Linux 4.19 以降の設定 {#272-configuration-of-linux-419-and-above}

<!-- cn PDF p.13 -->

たとえば、GPIO0_C4 で spi1_cs2n を取りましょう。 cs-gpio ピンを設定し、SPI ノードで参照してください。

<!-- cn PDF p.13 -->

```text
diff --git a/arch/arm/boot/dts/rv1126-evb-v10.dtsi b/arch/arm/boot/dts/rv1126-evb-v10.dtsi
index 144e9edf1831..c17ac362289e 100644
--- a/arch/arm/boot/dts/rv1126-evb-v10.dtsi
+++ b/arch/arm/boot/dts/rv1126-evb-v10.dtsi

&pinctrl {
        ...
+
+       spi1 {
+               spi1_cs0n: spi1-cs1n {
+                       rockchip,pins =
+                               <0 RK_PC2 RK_FUNC_GPIO &pcfg_pull_up_drv_level_0>;
+               };
+               spi1_cs1n: spi1-cs1n {
+                       rockchip,pins =
+                               <0 RK_PC3 RK_FUNC_GPIO &pcfg_pull_up_drv_level_0>;
+               };
+               spi1_cs2n: spi1-cs2n {
+                       rockchip,pins =
+                               <0 RK_PC4 RK_FUNC_GPIO &pcfg_pull_up_drv_level_0>;
+               };
+       };
};

diff --git a/arch/arm/boot/dts/rv1126.dtsi b/arch/arm/boot/dts/rv1126.dtsi
index 351bc668ea42..986a85f13832 100644
--- a/arch/arm/boot/dts/rv1126.dtsi
+++ b/arch/arm/boot/dts/rv1126.dtsi

spi1: spi@ff5b0000 {
        compatible = "rockchip,rv1126-spi", "rockchip,rk3066-spi";
        reg = <0xff5b0000 0x1000>;
        interrupts = <GIC_SPI 11 IRQ_TYPE_LEVEL_HIGH>;
        #address-cells = <1>;
        #size-cells = <0>;
        clocks = <&cru CLK_SPI1>, <&cru PCLK_SPI1>;
        clock-names = "spiclk", "apb_pclk";
        dmas = <&dmac 3>, <&dmac 2>;
        dma-names = "tx", "rx";
        pinctrl-names = "default", "high_speed";
-       pinctrl-0 = <&spi1m0_clk &spi1m0_cs0n &spi1m0_cs1n &spi1m0_miso &spi1m0_mosi>;
-       pinctrl-1 = <&spi1m0_clk_hs &spi1m0_cs0n &spi1m0_cs1n &spi1m0_miso_hs &spi1m0_mosi_hs>;
+       pinctrl-0 = <&spi1m0_clk &spi1_cs0n &spi1_cs1n &spi1_cs2n &spi1m0_miso &spi1m0_mosi>;
+       pinctrl-1 = <&spi1m0_clk_hs &spi1_cs0n &spi1_cs1n &spi1_cs2n &spi1m0_miso_hs &spi1m0_mosi_hs>
        status = "disabled";
};
```

<!-- cn PDF p.14 -->

SPI ノードは CS ピンを再割り当てます

<!-- cn PDF p.14 -->

```text
+&spi1 {
+       status = "okay";
+       max-freq = <48000000>;
+       cs-gpios = <&gpio0 RK_PC2 GPIO_ACTIVE_LOW>, <&gpio0 RK_PC3 GPIO_ACTIVE_LOW>, <&gpio0 RK_PC4 GPIO_ACTIVE_LOW>;
        spi_test@0 {
                compatible = "rockchip,spi_test_bus1_cs0";
...
+       spi_test@2 {
+               compatible = "rockchip,spi_test_bus1_cs2";
+               id = <2>;
+               reg = <0x2>;
+               spi-cpha;
+               spi-cpol;
+               spi-lsb-first;
+               spi-max-frequency = <16000000>;
+       };
};
```

<!-- cn PDF p.14 -->

Note: gpio で cs を拡張したい場合、すべての cs は gpio 関数に変換し、cs-gpios プロパティでサポートする必要があります。

<!-- cn PDF p.14 -->

## 3. . カーネルのSPIテストドライバ {#3-spi-testing-driver-in-kernel}

<!-- cn PDF p.14 -->

### 3.1 コードパス {#31-code-path}

<!-- cn PDF p.14 -->

```text
drivers/spi/spi-rockchip-test.c
```

<!-- cn PDF p.15 -->

### 3.2 SPIテスト装置構成 {#32-spi-testing-device-configuration}

<!-- cn PDF p.15 -->

カーネルパッチ:

<!-- cn PDF p.15 -->

```text
需要⼿动添加编译：
drivers/spi/Makefile
+obj-y                                  += spi-rockchip-test.o
```

<!-- cn PDF p.15 -->

DTSコンフィギュレーション

<!-- cn PDF p.15 -->

```text
&spi0 {
    status = "okay";
    spi_test@0 {
        compatible = "rockchip,spi_test_bus0_cs0";
        id = <0>;                                       //这个属性spi-rockchip-test.c⽤来区分不 同的spi从设备的
        reg = <0>;                                      //chip select  0:cs0  1:cs1
        spi-max-frequency = <24000000>;                 //spi output clock
    };
    spi_test@1 {
        compatible = "rockchip,spi_test_bus0_cs1";
        id = <1>;
        reg = <1>;
        spi-max-frequency = <24000000>;
    };
};
```

<!-- cn PDF p.15 -->

ドライバーログ

<!-- cn PDF p.15 -->

```text
[    0.457137]
rockchip_spi_test_probe:name=spi_test_bus0_cs0,bus_num=0,cs=0,mode=11,speed=16000000
[    0.457308]
rockchip_spi_test_probe:name=spi_test_bus0_cs1,bus_num=0,cs=1,mode=11,speed=16000000
```

<!-- cn PDF p.15 -->

### 3.3 コマンドをテストする {#33-test-command}

<!-- cn PDF p.15 -->

```text
echo write 0 10 255 > /dev/spi_misc_test
echo write 0 10 255 init.rc > /dev/spi_misc_test
echo read 0 10 255 > /dev/spi_misc_test
echo loop 0 10 255 > /dev/spi_misc_test
echo setspeed 0 1000000 > /dev/spi_misc_test
```

<!-- cn PDF p.15 -->

上記の手段: Echo 型 id ループ転送長さの数値 &gt; /dev/spi_misc_test のエコー setspeed id 周波数 (Hz) &gt; /dev/spi_misc_test 必要に応じてテストケースを変更できます。

<!-- cn PDF p.16 -->

## 4. . カーネルでSPIスレーブソフトウェア {#4-spi-slave-software-in-kernel}

<!-- cn PDF p.16 -->

### 4.1 はじめに {#41-introduction}

<!-- cn PDF p.16 -->

SPI マスター/スレーブは、通常プロトコルを使用するなど JEDEC SDFP (ソースのスペル) で SPI NOR。 RK は、ユニバーサルスキームが存在しないカスタムリファレンスプロトコル/ドライバを提供します。 Linux は転送キューを使用します。: ウェイクアップ後の優先度が高いため、スケジューリングのリアルタイムを保証することができません。 RK スレーブは、すべての転送のためのコントローラーの再構成を必要とします。そのため、サイドバンドの既製の信号はマスターに通知します。GPIO IRQ 落下エッジは推奨されます。 プロトコルは準備が整ったgpiosが必要です。1) スレーブコールspi_sync; 2) GPIO_SLV_READYを有効にします。 3) マスターは準備が整え、開始を確認します。 4) 十分なマスタークロックは転送を完了します。

<!-- cn PDF p.16 -->

![英訳帳票(p.19)](/docs/rockchip-linux-spi/assets/en-p019-figure-01.webp)

*英語のソース図(p.19)*

<!-- cn PDF p.16 -->

パッケージの2つのタイプを定義します: Ctrl パケット: 2B cmd、2B addr (RK スレーブによって定義されるアプリケーションバッファオフセットアドレス)、4Bデータ(通常、その後のデータパケットの伝送長さを指定するために使用されます) データパケット 送信の2つのタイプを定義します。1つの ctrl パケットのデータ転送を含む 1つの ctrl パケットデータ転送のみ、1つのデータパケットを転送し、1つのデータパケット spidev_rkslv サポート SPI_OBJ_APP_RAM_SIZE 送信バッファのバイト アプリケーションバッファ、 キャッシュオフセットアドレスにSPIマスターポイントによって開始されるデータ伝送1 ctrlパケット2Bの加算器:

<!-- cn PDF p.17 -->

```text
commit d2fef34977c1a7aab3837d29ac8dc3b5378a2754 (HEAD -> develop-4.19)
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Wed Dec 20 12:02:14 2023 +0800

    spi: spidev_rkslv: Support dynamic adjustment of system performance

    If the DRAM frequency conversion jitters during the transmission process,
    it will cause the DMA to be unable to transport SPI FIFO data in a timely
    manner, resulting in FIFO overflow/underflow.

    Clear performance status for short cmd packet and Set the performance
    status for data packet.

    Change-Id: I65532ba309677a8d98c8277875a3bd358ca44e44
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- cn PDF p.17 -->

注意: このようなパッチがない場合、顧客はRedmine FAE Project -&gt; Document -&gt;開発構成 -&gt; SPIパスを直接参照することができます。 ドライバーのソースコード:

<!-- cn PDF p.17 -->

```text
drivers/spi/spidev-rkslv.c
drivers/spi/spidev-rkmst.c
```

<!-- cn PDF p.17 -->

ソースの説明: drivers/spi/spidev-rkslv.c:

<!-- cn PDF p.17 -->

```text
static int spidev_rkslv_ctrl_receiver_thread(void *p)                   //建⽴线程，线程内重复发 起传输
{
    while (1)
        spidev_rkslv_xfer(spidev);
}

static int spidev_rkslv_xfer(struct spidev_rkslv_data *spidev)          //传输⼊⼝
{
    spidev_slv_read(spidev, spidev->ctrlbuf, SPI_OBJ_CTRL_MSG_SIZE);    //1 ctrl packet，获取 并解析传输类型
    switch (ctrl->cmd) {                                                //1 data packet，根据 传输类型，定义 data packet 并完成收发
    case SPI_OBJ_CTRL_CMD_INIT:
        /* to-do */
    case SPI_OBJ_CTRL_CMD_READ:
        /* to-do */
    case SPI_OBJ_CTRL_CMD_WRITE:
        /* to-do */
    case SPI_OBJ_CTRL_CMD_DUPLEX:
        /* to-do */
    }
}
static const struct file_operations spidev_rkslv_misc_fops = {}          //注册 misc device 测试接⼝
```

<!-- cn PDF p.18 -->

drivers/spi/spidev-rkmst.c:

<!-- cn PDF p.18 -->

```text
static int spidev_rkmst_xfer(struct spidev_rkmst_data *spidev, void *tx, void *rx, u16 addr,
u32 len)  //传输⼊⼝
{
    spidev_rkmst_ctrl(spidev, cmd, addr, len);                           //1 ctrl packet，定 义传输类型
    switch (cmd) {                                                       //1 data packet，根 据传输类型，定义 data packet 并完成收发
    case SPI_OBJ_CTRL_CMD_READ:
        /* to-do */
    case SPI_OBJ_CTRL_CMD_WRITE:
        /* to-do */
    case SPI_OBJ_CTRL_CMD_DUPLEX:
        /* to-do */
    }
}

static const struct file_operations spidev_rkmst_misc_fops = {}          //注册 misc device 测试接⼝
```

<!-- cn PDF p.18 -->

業務の遂行

<!-- cn PDF p.18 -->

![英語版のソース図(p.21)](/docs/rockchip-linux-spi/assets/en-p021-figure-01.webp)

*英語のソース図(p.21)*

<!-- cn PDF p.18 -->

「SPI スレーブソフトウェア カーネル」を提供する目的は、プロトコルとデバイスドライバの参照を提供することであり、エンド顧客は、スレーブエンドのアプリケーションバッファに製品要件を定義してビジネスを実現する必要があります。

<!-- cn PDF p.19 -->

### 4.2 SPIスレーブテスト装置構成 {#42-spi-slave-testing-device-configuration}

<!-- cn PDF p.19 -->

Defconfig の設定:

<!-- cn PDF p.19 -->

```text
CONFIG_SPI_SLAVE_ROCKCHIP_OBJ=y
```

<!-- cn PDF p.19 -->

RK SPI スレーブエンド dts リファレンス構成:

<!-- cn PDF p.19 -->

```text
&spi1 {
    compatible = "rockchip,spi-slave";
    status = "okay";
    rockchip,cs-inactive-disable;                             //RK 内部互联使⽤ RK Linux SPI master 驱动，tod_cs 较⻓
    ready-gpios = <&gpio1 RK_PD3 GPIO_ACTIVE_LOW>;            //请设置为实际所⽤ GPIO
    slave {
        compatible = "rockchip,spi-obj-slave";
        reg = <0x0>;
        spi-cpha;
        spi-cpol;
        spi-lsb-first;
        spi-max-frequency = <50000000>;
    };
};
```

<!-- cn PDF p.19 -->

RK SPI マスター dts リファレンス構成:

<!-- cn PDF p.19 -->

```text
&spi0 {
    status = "okay";
    spi_test@00 {
        compatible = "rockchip,spi-obj-master";
        reg = <0x0>;
        spi-cpha;
        spi-cpol;
        spi-lsb-first;
        spi-max-frequency = <16000000>;
        ready-gpios = <&gpio1 RK_PD2 GPIO_ACTIVE_LOW>;         //请设置为实际所⽤ GPIO
    };
};
```

<!-- cn PDF p.19 -->

### 4.3 テストコマンド {#43-test-command}

<!-- cn PDF p.19 -->

SPI マスターは、単一のパケットデータ伝送テストを開始します

<!-- cn PDF p.19 -->

```text
echo cmd addr length > /dev/spidev_rkmst_misc
```

<!-- cn PDF p.19 -->

cmd は、読み書き/duplex をサポートしています。

<!-- cn PDF p.20 -->

addr: バイト内のピアスレーブアプリケーションバッファオフセット、非小数のみ。 length: バイトのデータパケットの長さ、小数だけ。 事例:

<!-- cn PDF p.20 -->

```text
echo write 128 128 > /dev/spidev_rkmst_misc
echo read 128 128 > /dev/spidev_rkmst_misc
echo duplex 128 128 > /dev/spidev_rkmst_misc
```

<!-- cn PDF p.20 -->

SPIマスターがテスト自動化を開始

<!-- cn PDF p.20 -->

```text
echo autotest length loops compare > /dev/spidev_rkmst_misc
```

<!-- cn PDF p.20 -->

Note: autotest: 固定入力、テストフルデュプレックスデータ伝送が最初に、データの読み込みと書き込みのテスト、および出力速度結果をテストします。テストのデフォルトは、反対のスレーブアプリケーションバッファオフセットアドレス0の長さを使用する:バイトのデータパケットの長さは、小数入力ループのみをサポートしています。 圧力テストサイクルの数を比較します:1 - 検証を有効にする、0 - 信号テストのための連続出力データなど、特定のシナリオをサポート) 強度は次のとおりです。

<!-- cn PDF p.20 -->

```text
echo autotest 1024 64 1 > /dev/spidev_rkmst_misc
```

<!-- cn PDF p.20 -->

SPI スレーブ テスト

<!-- cn PDF p.20 -->

```text
echo appmem 0 256 > ./dev/spidev_rkslv_misc      #打印 application buffer 数据
echo verbose 1 > ./dev/spidev_rkslv_misc         #开启传输传输过程 debug log，echo verbose 0 关 闭打印
```

<!-- cn PDF p.20 -->

## 5. .. よくある質問 {#5-faq}

<!-- cn PDF p.20 -->

### 5.1 SPI信号無し {#51-spi-no-signal}

<!-- cn PDF p.20 -->

デバッグの前にドライバーが実行されていることを確認してください。 SPI 4 ピンの IOMUX 構成が正しいことを確認します。 TX送信時、TXピンは通常の波形が付いており、CLKには通常のCLOCK信号が搭載され、CS信号が低い状態であることを確認します。 クロック周波数が高ければ、信号を改善するためにドライブの強さを高めることを考慮して下さい。 SPI DMAが有効になっているか否かを判断する方法は? シリアルポート印刷に次のキーワードがない場合、DMA は正常に有効になっています。

<!-- cn PDF p.20 -->

```text
[    0.457137] Failed to request TX DMA channel
[    0.457237] Failed to request RX DMA channel
```

<!-- cn PDF p.21 -->

### 5.2 SPI でアプリケーションコードを設計する方法 {#52-how-to-design-application-code-in-spi}

<!-- cn PDF p.21 -->

ドライバーを記述する前に、適切なオブジェクト関数インターフェイスを選択します。 カスタムSPIデバイスドライバは、例えばdrivers/spi/spi-rockchip-test.cの「SPIデバイスドライバ」を参照してください。 spidev標準デバイスノードに基づくアプリケーションプログラム 「ユーザーモードSPIデバイス構成」を参照

<!-- cn PDF p.21 -->

### 5.3 遅延サンプリングクロック設定 {#53-delay-sampling-clock-configuration}

<!-- cn PDF p.21 -->

SPI IO 率が高い場合、通常の SPI モードは外部デバイスの出力遅延に一致せず、RK SPI マスター読み取りでは有効なデータのサンプルができない場合があります。 SPI RSD ロジックは、サンプリングクロックを遅延させるように有効化する必要があります。 RK SPI RSD(読み取りサンプル遅延)制御ロジックには、次の特性があります。 代入可能な値は0, 1, 2, 3です。 遅延ユニットは1 spi_clkサイクルです。つまり、コントローラの作業クロックは、rx-sample-delay実際の遅延については、RSDの有効な値が、spi_clk 200MHzに準じるのは、 サイクル5ns、例えばRSDの実際の構成可能な遅延は0、5ns、10nsおよび15nsです。 RX サンプル遅延は10nsの有効な価値に近い12nsにセットされます、従って最終的な遅れは10nsです。

<!-- cn PDF p.21 -->

### 5.4 SPI伝送方法の記述 {#54-spi-transmission-method-description}

<!-- cn PDF p.21 -->

マスターはIRQ/DMA/CPUを支えます;スレーブはIRQ/DMAを支えます。 デフォルト:長さ&lt; FIFOの深さ、長さ&gt;= FIFOの深さのためのDMAのためのIRQ。 FIFO の深さは、通常 64 で、カーネル 4.19+ 上で SoCs の. マスターは、組み合わせモードを維持することができます, 無効に DMA IRQ 専用, またはロックチップを使用してください。,CPU のみのプル オン. スレーブはモードを変更できません。 FIFOの深さの下、転送は1つの中断を発生させます。

<!-- cn PDF p.22 -->

転送速度が低い&gt;= FIFOの深さでは、透かしは半分のFIFOであり、通常32項目は、大部分のアイテム/ 32割を生成します。 DMA は SPI 制御回路の割込みを生成しません。 DMA 完了したコールバックを使用します。

<!-- cn PDF p.22 -->

### 5.5 SPI転送速度とCPU使用率の最適化方向 {#55-spi-transfer-rate-and-cpu-usage-optimization-directions}

<!-- cn PDF p.22 -->

重IO負荷下でのSPI転送速度が遅くなる理由は、通常、小さな転送の粒度と頻繁に転送リクエストに関連しています。これは、次のものを含みます。 SPIスレッドスケジューリングインタールプスケジューリング(中断転送モードの説明を参照)セクションにしたがって、割込み転送が使用されるかどうかを確認します) CPU IDLEスケジューリング推奨最適化方向:

<!-- cn PDF p.22 -->

1. 500msの遅延で自動ランタイムを中断可能(実際のテストにより特定の値が異なる場合があります)。 ロックチップ、自動サスペンド・デレイ・ミリムプロパティーを追加することで、DTS ノードを変更します。

<!-- cn PDF p.22 -->

2. CPU負荷を削減:DMAよりも優れている可能性があるIRQベースの転送に切り替えます。 パッチ参照の「IRQ転送への切り替え」セクションを参照してください。

<!-- cn PDF p.22 -->

3. CPU負荷を削減: DMA転送を使用する場合、TX DMAのウォーターラインを変更して、FIFO転送がDMAコールバック機能で完了するまで待ち時間CPUの支出を減らすことができます。 「SPI の透かしを修正」パッチを参照してください。 パッチ参照:IRQ転送への切り替え

<!-- cn PDF p.22 -->

```text
diff --git a/arch/arm/boot/dts/rv1126-evb-v10.dtsi b/arch/arm/boot/dts/rv1126-evb-v10.dtsi
index 86dd23482d97..2cea93d2423f 100644
--- a/arch/arm/boot/dts/rv1126-evb-v10.dtsi
+++ b/arch/arm/boot/dts/rv1126-evb-v10.dtsi
@@ -1367,6 +1367,7 @@
        status = "okay";
        max-freq = <48000000>;
        cs-gpios = <0>, <0>, <&gpio0 RK_PC4 GPIO_ACTIVE_LOW>;
+       dma-names;
        spi_test@00 {
```

<!-- cn PDF p.22 -->

SPI の Waterline を修正

<!-- cn PDF p.22 -->

```text
diff --git a/drivers/spi/spi-rockchip.c b/drivers/spi/spi-rockchip.c
index 27fd6f671b12..bd0fa8c5f8c3 100644
--- a/drivers/spi/spi-rockchip.c
+++ b/drivers/spi/spi-rockchip.c
@@ -616,7 +616,8 @@ static void rockchip_spi_config(struct rockchip_spi *rs,
        else
                writel_relaxed(rs->fifo_len / 2 - 1, rs->regs + ROCKCHIP_SPI_RXFTLR);

-       writel_relaxed(rs->fifo_len / 2 - 1, rs->regs + ROCKCHIP_SPI_DMATDLR);
+       // writel_relaxed(rs->fifo_len / 2 - 1, rs->regs + ROCKCHIP_SPI_DMATDLR);
+       writel_relaxed(11, rs->regs + ROCKCHIP_SPI_DMATDLR);
        writel_relaxed(rockchip_spi_calc_burst_size(xfer->len / rs->n_bytes) - 1,
                       rs->regs + ROCKCHIP_SPI_DMARDLR);
        writel_relaxed(dmacr, rs->regs + ROCKCHIP_SPI_DMACR);
```

## ソースの違い:英語の例とノート {#source-differences-english-examples-and-note}

中国語のベースラインとは、コメントやラッピング、または例のコンテンツと異なる英語の例です。 それらは、変更可能な構成ではなく、トレーサビリティの動詞を保持しています。 英国のみの最終ノートは、RockchipSPIドライバとRV1126-EVB-V10 DTSをターゲットとするパッチが言う。他のハードウェア/ソフトウェアは適応を必要とする場合があります。 中国語の割賦も分割、逆流に出て行くことなくPLLのラウンドとブロックを下回るのは一般的なベースラインです。英語の「ブロックと出口」矛盾は採用されていません。

### EN p.8 / ソースユニット 38 {#en-p8--source-unit-38}

```text
drivers/spi/spi.c               /* SPI Driver framework */
drivers/spi/spi-rockchip.c      /* RK SPI Slave implement of interface */
drivers/spi/spi-rockchip-slave.c      /* RK SPI Slave implement of interface */
drivers/spi/spidev.c            /* Create SPI device node for using */
```

### EN p.9 / ソースユニット 39 {#en-p9--source-unit-39}

```text
drivers/spi/spi-rockchip-test.c /* SPI test driver, it needs to add to Makefile compiler manually. */
Documentation/spi/spidev_test.c /* SPI test tool in user state */
```

### EN p.9 / ソースユニット 44 {#en-p9--source-unit-44}

```text
&spi1 {                                  //Quote SPI controller node
    status = "okay";
    //assigned-clocks = <CLK_SPI1>;      //Not configured by default, depend on soc dtsi
    //assigned-clock-rates = <200000000>;//Not configured by default, spi controller work clock
    //dma-names;                         //Not configured by default, turn off DMA support, only supports IRQ transmission
    //rockchip,poll-only;                //Not configured by default,  turn to use CPU transmission, only master mode supported
    //rx-sample-delay-ns = <10>;         //Not configured by default, Read sampling delay. Please refer to "FAQ" and "Delay sampling clock configuration" for details
    //rockchip, autosuspend-delay-ms = <500>; //Not configured by default, Runtime PM autosuspend delay, refer to "SPI Transfer Rate and CPU Usage Optimization Directions" for details.
    //rockchip,rt;                       //Not configured by default,Place SPI data transfer process into SCHED_FIFO, its priority is 50
    spi_test@10 {
        compatible ="rockchip,spi_test_bus1_cs0";   //The name corresponding to the driver
        reg = <0>;                       //Chip select 0 or 1
        spi-cpha;                        //If configure it, cpha is 1
        spi-cpol;                        //If configure it,cpol is 1, the clk pin remains high level.
        spi-lsb-first;                   //IO firstly transfer lsb
        status = "okay";                 //Enable device node
        spi-max-frequency = <24000000>;  //This is clock frequency of SPI clk output,witch does not exceed 50M.
    };
};
```

### EN p.10 / ソースユニット 53 {#en-p10--source-unit-53}

```text
&spi1 {
    compatible = "rockchip,spi-slave";       //priority use SPI slave dedicated driver
    status = "okay";
    //ready-gpios = <&gpio1 RK_PD2 GPIO_ACTIVE_LOW>;//recommend configuring, SPI slave complete transmission flag, refer to "kernel SPI Slave Software" chapter
    //rockchip,cs-inactive-disable;                 //default do not configure, when SPI master timing tod_cs (Clock Rise To CS Rise Time) is over multiple io clock cycles, should open config to detect cs release action
    slave {                                         //according to framework requirement, SPI slave sub node's name should start with "slave"
        compatible ="rockchip,spi_test_bus1_cs0";
        reg = <0>;                                  //only support single chip select
```

### EN p.11 / ソースユニット 54 {#en-p11--source-unit-54}

```text
        spi-cpha;                                   //set CPHA = 1, do not configure otherwise
        spi-cpol;                                   //set CPOL = 1, do not configure otherwise
        spi-lsb-first;                              //IO Input lsb first
        status = "okay";                            //enable device node
    };
};
```

### EN p.14 / ソースユニット 78 {#en-p14--source-unit-78}

```text
make CROSS_COMPILE=~/path-to-toolchain/gcc-xxxxx-toolchain/bin/xxxx-linux-gnu-       # Choose kernel toolchain
```

### EN p.17 / ソースユニット 98 {#en-p17--source-unit-98}

```text
&spi0 {
    status = "okay";
    spi_test@0 {
        compatible = "rockchip,spi_test_bus0_cs0";
        id = <0>;       //This attribute is used to distinguish different SPI slave devices in "spi-rockchip-test.c".
        reg = <0>;      //chip select  0:cs0  1:cs1
        spi-max-frequency = <24000000>;                 //spi output clock
    };
    spi_test@1 {
        compatible = "rockchip,spi_test_bus0_cs1";
        id = <1>;
        reg = <1>;
        spi-max-frequency = <24000000>;
    };
};
```

### EN p.20 / 供給ユニット 115 {#en-p20--source-unit-115}

```text
static int spidev_rkslv_ctrl_receiver_thread(void *p)                   //Establish a thread and repeatedly initiate transfers within the thread
{
    while (1)
        spidev_rkslv_xfer(spidev);
}

static int spidev_rkslv_xfer(struct spidev_rkslv_data *spidev)          //Transmission entrance
{
    spidev_slv_read(spidev, spidev->ctrlbuf, SPI_OBJ_CTRL_MSG_SIZE);    //1 ctrl packet to obtain and parse the transmission type
    switch (ctrl->cmd) {                                                //1 data packet, define data packets based on the transmission type and complete sending and receiving
    case SPI_OBJ_CTRL_CMD_INIT:
            /* to-do */
    case SPI_OBJ_CTRL_CMD_READ:
            /* to-do */
    case SPI_OBJ_CTRL_CMD_WRITE:
            /* to-do */
    case SPI_OBJ_CTRL_CMD_DUPLEX:
            /* to-do */
    }
}

static const struct file_operations spidev_rkslv_misc_fops = {}          //Register misc device test interface
```

### EN p.20 / 供給ユニット 117 {#en-p20--source-unit-117}

```text
static int spidev_rkmst_xfer(struct spidev_rkmst_data *spidev, void *tx, void *rx, u16 addr,
u32 len)  //Transmission entrance
{
    spidev_rkmst_ctrl(spidev, cmd, addr, len);                           //1 ctrl packet, defining the transmission type
    switch (cmd) {                                                       //1 data packet, define data packets based on the transmission type and complete sending and receiving
    case SPI_OBJ_CTRL_CMD_READ:
            /* to-do */
    case SPI_OBJ_CTRL_CMD_WRITE:
            /* to-do */
    case SPI_OBJ_CTRL_CMD_DUPLEX:
            /* to-do */
    }
}

static const struct file_operations spidev_rkmst_misc_fops = {}          //Register misc device test interface
```

### EN p.21 / 供給ユニット 125 {#en-p21--source-unit-125}

```text
&spi1 {
    status = "okay";
    spi-slave;
    rockchip,cs-inactive-disable;                             //RK internal interconnection using RK Linux SPI master driver, and the tod_cs takes a long time
    ready-gpios = <&gpio1 RK_PD3 GPIO_ACTIVE_LOW>;            //Please set to the actual GPIO used
    slave {
        compatible = "rockchip,spi-obj-slave";
        reg = <0x0>;
        spi-cpha;
        spi-cpol;
        spi-lsb-first;
        spi-max-frequency = <50000000>;
    };
};
```

### EN p.22 / ソースユニット 127 {#en-p22--source-unit-127}

```text
&spi0 {
    status = "okay";
    spi_test@00 {
        compatible = "rockchip,spi-obj-master";
        reg = <0x0>;
        spi-cpha;
        spi-cpol;
        spi-lsb-first;
        spi-max-frequency = <16000000>;
        ready-gpios = <&gpio1 RK_PD2 GPIO_ACTIVE_LOW>;
    };
};
```

### EN p.23 / 供給ユニット 138 {#en-p23--source-unit-138}

```text
echo appmem 0 256 > ./dev/spidev_rkslv_misc      #Print application buffer data
echo verbose 1 > ./dev/spidev_rkslv_misc         #Enable the transmission process debug log,
echo verbose 0, and close printing
```

{% endraw %}
