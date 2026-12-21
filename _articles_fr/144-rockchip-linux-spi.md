---
title: 'Guide de développement SPI Linux Rockchip: Master/Slave, Pilotes et Performance'
description: 'Guide de développement SPI Linux Rockchip: Master/Slave, Pilotes et Performance — V3.7.0'
excerpt: 'Guide de développement SPI Linux Rockchip: Master/Slave, Pilotes et Performance — V3.7.0'
translation_key: 144-rockchip-linux-spi
slug: 144-rockchip-linux-spi
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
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

Référence de la plate-forme, source RK-KF-YF-020 (CN) / RK-KF-YF-075 (EN) V3.7.0, pour les SoCs Rockchip listés et les BSP Linux 4.4/4.19+; vérifier chaque fonction. Les cartes/SDK ArmSoM correspondantes ne sont pas confirmées et aucune validation matérielle n'a été effectuée. Vérifiez SoC, noyau, patchs, instance de contrôleur, IOMUX, tensions et câblage. Les commandes/résultats sont des exemples de fournisseurs, et non des mesures ArmSoM. Les quatre langues suivent la ligne de base technique chinoise avec des notes en anglais seulement. Les exemples de sources différentes sont conservés séparément à la fin, et non en mélange silencieux. Les chiffres chinois servent ZH; les originaux anglais servent EN/RU/DE.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

<!-- cn PDF p.6 -->

## 1. Caractéristiques de l'IPS Rockchip {#1-feature-of-rockchip-spi}

<!-- cn PDF p.6 -->

SPI (interface périphérique série). Linux 4.4 fonctionnalités: Motorola SPI par défaut; 8/16-bit mots; horloge programmable; quatre modes; une ou deux puces sélectionne par contrôleur. En mode esclave, seul SPI_CS0N peut servir d'entrée CS, sans commutation GPIO pendant le transfert ou la substitution CS1N. Linux 4.19 prend en charge à la fois esclave et maître dans le cadre. (Base de référence chinoise; la source anglaise - -Le mode esclave SPI n'est pas adopté.)

<!-- cn PDF p.6 -->

### 1.1 Taux d ' interface SPI {#11-spi-interface-rate}

<!-- cn PDF p.6 -->

| SOC | Mode Master Interface vitesse maximale | Vitesse maximale de l'interface en mode esclave |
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
| Autres | 50MHz | 16MHz |

<!-- cn PDF p.7 -->

Note : La vitesse maximale de l'interface est le taux théorique, qui est affecté par la qualité du câblage PCB de l'appareil. La mesure réelle prévaudra Pour des raisons de stratégie PLL, certaines plateformes ne peuvent pas diviser la fréquence avec précision à la valeur limite supérieure. En réalité, la valeur de division de fréquence maximale prévaudra Pour RV1126B, différentes interfaces SPI prennent en charge des vitesses maximales variables : spi1m1 prend en charge jusqu'à 50MHz, spi0m0 prend en charge jusqu'à 25MHz, tandis que toutes les autres interfaces SPI sont limitées à la vitesse maximale 20MHz.

<!-- cn PDF p.7 -->

## 2. Logiciel de noyau {#2-kernel-software}

<!-- cn PDF p.7 -->

### 2.1 Chemin du code {#21-code-path}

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

### 2.2 Configuration du périphérique SPI: RK SPI comme Port Master {#22-spi-device-configuration-rk-spi-as-master-port}

<!-- cn PDF p.7 -->

Configuration du noyau

<!-- cn PDF p.7 -->

```text
Device Drivers  --->
    [*] SPI support  --->
        <*>   Rockchip SPI controller driver
```

<!-- cn PDF p.7 -->

Configuration du nœud DTS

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

spi-max-fréquence est l'horloge de sortie divisée de spicklk assigné-clock-taux. Division interne est pair et au moins 2: spicklk assigné-taux d'horloge &gt;= 2*spi-max-fréquence. Pour 50MHz IO, utiliser des taux-horloges assignés = &lt;100000000&gt;, fréquence spi-max = &lt;50000000&gt;. PLL sélectionne la valeur la plus proche ne dépassant pas 100MHz; diviser par 2 pour environ 50MHz. Ne pas placer l'épic en dessous de 24M. (Même la division et l'arrondi PLL sont explicites dans la base de référence chinoise.)

<!-- cn PDF p.8 -->

### 2.3 Configuration du périphérique SPI : RK SPI comme port d'esclave {#23-spi-device-configuration-rk-spi-as-slave-port}

<!-- cn PDF p.8 -->

Patch de clé Recommandé d'utiliser le code source SPI nclavard spi-rockchip-slave.c, comme problème de version SDK, veuillez confirmer que le SDK a le patch suivant:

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

Instructions Si aucun correctif de ce genre, le client peut directement se référer au projet Redmine FAE -&gt; Document -&gt; Configuration de développement -&gt; SPI Path. Configuration du noyau

<!-- cn PDF p.8 -->

```text
Device Drivers  --->
    [*] SPI support  --->
        [*]   SPI slave protocol handlers
        [*]   Rockchip SPI Slave controller driver
```

<!-- cn PDF p.8 -->

Configuration du nœud DTS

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

Note : RK SPI permet la transmission DMA par défaut, et le mode esclave ne recommande pas d'éteindre la transmission DMA. Lorsqu'un transfert dépasse le nombre de caches du contrôleur, le logiciel le configurera pour le transfert DMA afin d'éviter d'interrompre la transmission correspondante en temps opportun.

<!-- cn PDF p.9 -->

### 2.4 Avis d'esclave de l'IPS {#24-spi-slave-notice}

<!-- cn PDF p.9 -->

#### 2.4.1 Mode de performance suggéré {#241-suggest-performance-mode}

<!-- cn PDF p.9 -->

Lorsque le taux maître dépasse une certaine fréquence, il est recommandé de régler le processus de transfert en mode performance pour éviter la conversion de fréquence DRAM causant un débordement du cache du contrôleur : bits_per_word = 8btis, le taux maître est supérieur à 5MHz bits_per_word = 16btis, le taux maître est supérieur à 10MHz Code de référence :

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

Exécutez tous les transferts d'esclaves en mode performance si possible. set/clear a des frais généraux; configurez au niveau de l'application pour éviter les appels fréquents. Sur débordement, l'esclave ne peut pas terminer le DMA et les blocs sans revenir; inspectez SPI-&gt;SPI_RISR.

<!-- cn PDF p.10 -->

#### 2.4.2 Suggérer 16 bits Largeur {#242-suggest-16bits-width}

<!-- cn PDF p.10 -->

Utiliser pleinement la capacité de fifo esclave pour accélérer et minimiser l'éclatement 2, ce qui peut accélérer le taux de transmission de DMA en fin d'esclave et éviter que fifo ne soit empilé en raison d'un mouvement insuffisant.

<!-- cn PDF p.10 -->

#### 2.4.3 Autres notes {#243-other-notes}

<!-- cn PDF p.10 -->

SPI Esclave Notes Test Spi est un esclave, d'abord commencer l'esclave lu, puis commencer l'écriture du maître, sinon l'esclave ne l'aura pas encore lu et le maître a déjà écrit. Écrire des esclaves, le maître lit doit aussi commencer l'écriture d'esclaves d'abord, parce que seulement après que le maître envoie clk, l'esclave travaillera, et le maître enverra ou recevra immédiatement des données. Exemple : Sur la base du chapitre 3 : Premier esclave : echo write 0 1 16 &gt; /dev/spi_misc_test Alors maître : echo read 0 1 16 &gt; /dev/spi_misc_test

<!-- cn PDF p.10 -->

### 2.5 Pilote de périphérique SPI {#25-spi-device-driver}

<!-- cn PDF p.10 -->

pilote de périphérique d'enregistrement:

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

Pour les opérations de lecture et d'écriture SPI, veuillez vous référer à include/linux/spi/spi.h .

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

### 2.6 Configuration du périphérique SPI en mode utilisateur {#26-user-mode-spi-device-configuration}

<!-- cn PDF p.12 -->

Mode utilisateur Le périphérique SPI signifie que l'interface SPI est actionnée directement dans l'espace utilisateur, ce qui le rend pratique pour de nombreux pilotes périphériques SPI qui fonctionnent dans l'espace utilisateur. Il n'est pas nécessaire de changer le noyau pour faciliter le développement des pilotes. Configuration du noyau

<!-- cn PDF p.12 -->

```text
Device Drivers  --->
    [*] SPI support  --->
        [*]   User mode SPI device driver support
```

<!-- cn PDF p.12 -->

Configuration DTS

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

Utilisation de l'instruction Une fois le périphérique du pilote enregistré avec succès, un périphérique comme celui-ci s'affichera : /dev/spidev1.1 Pour la démonstration de l'opération spidev, veuillez vous référer à : Kernel 4.4 Documentation/spi/spidev_test.c Kernel 4.19 et suivants tools/spi/spidev_test.c Après la compilation du projet du noyau, entrez le chemin correspondant et entrez la commande suivante pour compiler directement le programme standard d'application SPI :

<!-- cn PDF p.12 -->

```text
make CROSS_COMPILE=~/path-to-toolchain/gcc-xxxxx-toolchain/bin/xxxx-linux-gnu-       # 选择 kernel 所⽤ CROSS_COMPILE
```

<!-- cn PDF p.12 -->

Il prend en charge la configuration des périphériques SPI esclaves. Se référer à "Configuration du périphérique SPI: RK SPI As Slave Port", dans lequel le sous-noeud de configuration DTS devrait rester "rockchip, spidev"

<!-- cn PDF p.13 -->

### 2.7 Soutien cs-gpios {#27-support-cs-gpios}

<!-- cn PDF p.13 -->

Les utilisateurs peuvent utiliser l'attribut cs-gpios de spi-bus pour mettre en œuvre la simulation cs de gpio pour étendre le signal de sélection de puces SPI. Les utilisateurs peuvent se référer au document du noyau Documentation/devicetree/bindings/spi/spi-bus.txt pour en savoir plus sur cs-gpios.

<!-- cn PDF p.13 -->

#### 2.7.1 Configuration de Linux 4.4 {#271-configuration-of-linux-44}

<!-- cn PDF p.13 -->

Ce support nécessite plus de correctifs de support. Veuillez contacter l'ingénieur RK pour les correctifs correspondants.

<!-- cn PDF p.13 -->

#### 2.7.2 Configuration de Linux 4.19 et plus {#272-configuration-of-linux-419-and-above}

<!-- cn PDF p.13 -->

Prendre spi1_cs2n dans GPIO0_C4 par exemple : Réglez la broche cs-gpio et référez-la dans le nœud SPI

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

Le nœud SPI réaffecte la broche CS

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

Remarque : Si vous voulez étendre cs avec gpio, tous les cs doivent être convertis en fonction gpio et pris en charge par la propriété cs-gpios.

<!-- cn PDF p.14 -->

## 3. Pilote de test SPI dans le noyau {#3-spi-testing-driver-in-kernel}

<!-- cn PDF p.14 -->

### 3.1 Chemin du code {#31-code-path}

<!-- cn PDF p.14 -->

```text
drivers/spi/spi-rockchip-test.c
```

<!-- cn PDF p.15 -->

### 3.2 Configuration du dispositif d'essai SPI {#32-spi-testing-device-configuration}

<!-- cn PDF p.15 -->

Patch de noyau:

<!-- cn PDF p.15 -->

```text
需要⼿动添加编译：
drivers/spi/Makefile
+obj-y                                  += spi-rockchip-test.o
```

<!-- cn PDF p.15 -->

Configuration DTS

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

Registre des pilotes

<!-- cn PDF p.15 -->

```text
[    0.457137]
rockchip_spi_test_probe:name=spi_test_bus0_cs0,bus_num=0,cs=0,mode=11,speed=16000000
[    0.457308]
rockchip_spi_test_probe:name=spi_test_bus0_cs1,bus_num=0,cs=1,mode=11,speed=16000000
```

<!-- cn PDF p.15 -->

### 3.3 Commande d ' essai {#33-test-command}

<!-- cn PDF p.15 -->

```text
echo write 0 10 255 > /dev/spi_misc_test
echo write 0 10 255 init.rc > /dev/spi_misc_test
echo read 0 10 255 > /dev/spi_misc_test
echo loop 0 10 255 > /dev/spi_misc_test
echo setspeed 0 1000000 > /dev/spi_misc_test
```

<!-- cn PDF p.15 -->

Ce qui précède signifie : Echo type id nombre de boucles transfert longueur &gt; /dev/spi_misc_test Echo setspeed id fréquence (en Hz) &gt; /dev/spi_misc_test Vous pouvez modifier le cas de test par vous-même si vous le souhaitez.

<!-- cn PDF p.16 -->

## 4. Logiciel SPI Slave dans le noyau {#4-spi-slave-software-in-kernel}

<!-- cn PDF p.16 -->

### 4.1 Présentation {#41-introduction}

<!-- cn PDF p.16 -->

SPI master/slave utilise normalement un protocole, p. ex. SPI NOR avec SDFP JEDEC (orthographe des sources). RK fournit un protocole de référence personnalisé/pilote où il n'existe pas de système universel. Linux utilise une file d'attente de transfert : une priorité élevée après le réveil ne peut garantir le temps réel en raison de la programmation. RK esclave a besoin de reconfiguration contrôleur pour chaque transfert, de sorte qu'un signal de bande latérale prête informe le maître; GPIO IRQ sur le bord de chute est recommandé. Le protocole nécessite ready-gpios: 1) les appels d'esclaves spi_sync; 2) permet GPIO_SLV_READY; 3) master confirme prêt et démarre; 4) des horloges maîtresses suffisantes complètent le transfert.

<!-- cn PDF p.16 -->

![Figure source en anglais (p.19)](/docs/rockchip-linux-spi/assets/en-p019-figure-01.webp)

* Chiffre de source en anglais (p.19)*

<!-- cn PDF p.16 -->

Définir deux types de paquets : paquet Ctrl : 2B cmd, addr 2B (adresse offset de tampon d'application définie par l'esclave RK), données 4B (habituellement utilisées pour spécifier la longueur de transmission des paquets de données ultérieurs) paquet de données Définir deux types de transmission : transmission Ctrl, contenant seulement 1 paquet ctrl Transfert de données, y compris deux transferts SPI de 1 paquet ctrl et 1 paquet de données spidev_rkslv support SPI_OBJ_APP_RAM_SIZE Bytes tampon d'application pour tampon de transmission, La transmission de données 1 paquet ctrl addr 2B initié par le maître SPI points à l'adresse offset cache Périphérique Driver Key Patch :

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

Remarque : Si aucun correctif de ce type n'est prévu, le client peut directement se référer au document Redmine FAE Project -&gt; Document -&gt; Configuration de développement -&gt; SPI Path. Code source du pilote:

<!-- cn PDF p.17 -->

```text
drivers/spi/spidev-rkslv.c
drivers/spi/spidev-rkmst.c
```

<!-- cn PDF p.17 -->

Description de la source: drivers/spi/spidev-rkslv.c:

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

Mettre en œuvre les activités

<!-- cn PDF p.18 -->

![Chiffre de source en anglais (p.21)](/docs/rockchip-linux-spi/assets/en-p021-figure-01.webp)

* Chiffre de source en anglais (p.21)*

<!-- cn PDF p.18 -->

L'objectif de fournir "SPI Slave Software In Kernel" est de fournir une référence pour les pilotes de protocole et de périphérique, et le client final devrait également définir leurs exigences de produit sur le tampon d'application de la fin esclave pour réaliser des affaires.

<!-- cn PDF p.19 -->

### 4.2 Configuration du dispositif d'essai des esclaves SPI {#42-spi-slave-testing-device-configuration}

<!-- cn PDF p.19 -->

Configuration de déficonfig & #160;:

<!-- cn PDF p.19 -->

```text
CONFIG_SPI_SLAVE_ROCKCHIP_OBJ=y
```

<!-- cn PDF p.19 -->

Configuration de référence des dts de fin d'esclaves RK SPI:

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

Configuration de référence des dts maître SPI RK:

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

### 4.3 Commande d ' essai {#43-test-command}

<!-- cn PDF p.19 -->

SPI master lance un test de transmission de données à un seul paquet

<!-- cn PDF p.19 -->

```text
echo cmd addr length > /dev/spidev_rkmst_misc
```

<!-- cn PDF p.19 -->

cmd supporte la lecture/écriture/duplex.

<!-- cn PDF p.20 -->

addr: peer slave application-buffer offset in Bytes, décimal only. length: data-packet length in Bytes, décimal only. Exemple:

<!-- cn PDF p.20 -->

```text
echo write 128 128 > /dev/spidev_rkmst_misc
echo read 128 128 > /dev/spidev_rkmst_misc
echo duplex 128 128 > /dev/spidev_rkmst_misc
```

<!-- cn PDF p.20 -->

SPI master lance l'automatisation des tests

<!-- cn PDF p.20 -->

```text
echo autotest length loops compare > /dev/spidev_rkmst_misc
```

<!-- cn PDF p.20 -->

Note : autotest : entrée fixe, test de transmission complète des données duplex, puis test de transmission des données lues et écrites, et résultats de débit de sortie Le test par défaut pour utiliser l'adresse offset tampon d'application d'esclave opposé 0 longueur : La longueur du paquet de données, en Bytes, ne prend en charge que les boucles d'entrée décimales : Définissez le nombre de cycles de test de pression comparer : 1 - activer la vérification, 0 - désactiver la vérification (supporter des scénarios spécifiques, comme les données de sortie continue pour les tests de signal) La résistance est la suivante :

<!-- cn PDF p.20 -->

```text
echo autotest 1024 64 1 > /dev/spidev_rkmst_misc
```

<!-- cn PDF p.20 -->

Essais d'esclaves SPI

<!-- cn PDF p.20 -->

```text
echo appmem 0 256 > ./dev/spidev_rkslv_misc      #打印 application buffer 数据
echo verbose 1 > ./dev/spidev_rkslv_misc         #开启传输传输过程 debug log，echo verbose 0 关 闭打印
```

<!-- cn PDF p.20 -->

## 5. FAQ {#5-faq}

<!-- cn PDF p.20 -->

### 5.1 SPI aucun signal {#51-spi-no-signal}

<!-- cn PDF p.20 -->

Confirmer que le pilote est en marche avant le débogage Assurez-vous que la configuration IOMUX des broches SPI 4 est correcte. Confirmer que pendant l'envoi de TX, la broche TX a une forme d'onde normale, CLK a un signal CLOCK normal, et le signal CS est tiré bas. Si la fréquence de l'horloge est élevée, en envisageant d'augmenter la force de l'entraînement pour améliorer le signal. Comment juger simplement si SPI DMA est activé ou non? Si l'impression de port série n'a pas les mots-clés suivants, DMA est activé avec succès:

<!-- cn PDF p.20 -->

```text
[    0.457137] Failed to request TX DMA channel
[    0.457237] Failed to request RX DMA channel
```

<!-- cn PDF p.21 -->

### 5.2 Comment concevoir le code d'application dans SPI {#52-how-to-design-application-code-in-spi}

<!-- cn PDF p.21 -->

Veuillez sélectionner l'interface de fonction objet appropriée avant d'écrire le pilote. Driver de périphérique SPI personnalisé Référez-vous à " Driver de périphérique SPI ", par exemple : drivers/spi/spi-rockchip-test.c. Programme d'application basé sur le nœud standard de périphérique spidev Se référer à "Configuration du périphérique SPI en mode utilisateur"

<!-- cn PDF p.21 -->

### 5.3 Retarder la configuration de l ' horloge de prélèvement {#53-delay-sampling-clock-configuration}

<!-- cn PDF p.21 -->

Dans le cas d'un taux élevé d'IO SPI, le mode normal de l'IPS peut toujours ne pas correspondre au délai de sortie des appareils externes, et le maître RK SPI read peut ne pas être en mesure d'échantillonner des données valides. La logique RSD SPI doit être activée pour retarder l'horloge d'échantillonnage. La logique de contrôle RSD (lisez le délai d'échantillonnage) RK SPI a les caractéristiques suivantes : Les valeurs assimilables sont 0, 1, 2, 3 L'unité de retard est 1 spi_clk cycle, c.-à-d. l'horloge de travail du contrôleur, voir « Configuration du périphérique SPI » pour les détails du délai réel rx-sample-delay est la valeur effective RSD la plus proche de la valeur de réglage DTS, sous réserve de spi_clk 200MHz, cycle 5ns, par exemple : Le délai configurable réel de RSD est 0, 5ns, 10ns et 15ns. Le délai d'échantillonnage RX est fixé à 12ns, ce qui est proche de la valeur effective de 10ns, donc le délai final est 10ns.

<!-- cn PDF p.21 -->

### 5.4 Description de la méthode de transmission SPI {#54-spi-transmission-method-description}

<!-- cn PDF p.21 -->

Maître prend en charge IRQ/DMA/CPU; esclave prend en charge IRQ/DMA. Par défaut : IRQ pour la longueur &lt; profondeur FIFO, DMA pour la longueur &gt;= profondeur FIFO. La profondeur FIFO est normalement de 64 pour les SoCs sur le noyau 4.19+. Master peut garder le mode combiné, désactiver DMA pour IRQ seulement, ou utiliser rockchip,poll-seulement pour CPU seulement. L'esclave ne peut pas changer de mode. Sous la profondeur de FIFO, un transfert génère une interruption.

<!-- cn PDF p.22 -->

À &gt;= profondeur FIFO avec transfert IRQ, le filigrane est de moitié FIFO, habituellement 32 articles, produisant environ des éléments / 32 interruptions. DMA ne génère pas d'interruption SPI-contrôleur; il utilise le callback fini DMA.

<!-- cn PDF p.22 -->

### 5.5 Modes d'emploi optimal du taux de transfert et du processeur SPI {#55-spi-transfer-rate-and-cpu-usage-optimization-directions}

<!-- cn PDF p.22 -->

Les raisons de la lenteur des taux de transfert SPI et de l'utilisation élevée du processeur sous une lourde charge d'OI sont habituellement liées à une petite granularité de transfert et à des demandes de transfert fréquentes, ce qui implique les éléments suivants : Planification des fils SPI Horaires interrompus (voir la section « Explication du mode de transfert SPI » pour confirmer si des transferts interrompus sont utilisés) Planification des temps de ralenti CPU Instructions recommandées pour l'optimisation :

<!-- cn PDF p.22 -->

1. Activer la suspension automatique avec un délai de 500ms (la valeur spécifique peut varier en fonction des tests réels). Modifier le noeud DTS en ajoutant la propriété rockchip,autosuspend-delay-ms.

<!-- cn PDF p.22 -->

2. Réduire la charge de processeur : passer à des transferts basés sur IRQ, qui peuvent avoir des avantages par rapport à DMA. Se reporter à la sous-section « Transferts de commutateur vers IRQ » pour référence au patch.

<!-- cn PDF p.22 -->

3. Réduire la charge de CPU : Si vous utilisez les transferts DMA, modifiez la ligne d'eau TX DMA pour réduire le temps que le CPU passe à attendre que les transferts FIFO soient complétés dans la fonction de rappel DMA. Consultez le patch « Modify SPI Waterline ». Références de lots : Passer aux transferts IRQ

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

Modifier la ligne d'eau SPI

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

## Différences de sources: exemples et note en anglais {#source-differences-english-examples-and-note}

Les exemples anglais suivants diffèrent de la base de référence chinoise dans les commentaires, l'emballage ou le contenu d'exemple. Ils sont conservés pour traçabilité, et non comme configurations interchangeables. La dernière note en anglais seulement indique que les correctifs ciblent le pilote SPI Rockchip et RV1126-EVB-V10 DTS; d'autres matériels/logiciels peuvent nécessiter une adaptation. La division explicite chinoise, l'arrondi vers le bas et le blocage sans sortie sur le débordement sont les points de base communs; la contradiction anglaise --bloc et sortie-- est pas adoptée.

### EN p.8 / unité source 38 {#en-p8--source-unit-38}

```text
drivers/spi/spi.c               /* SPI Driver framework */
drivers/spi/spi-rockchip.c      /* RK SPI Slave implement of interface */
drivers/spi/spi-rockchip-slave.c      /* RK SPI Slave implement of interface */
drivers/spi/spidev.c            /* Create SPI device node for using */
```

### EN p.9 / unité source 39 {#en-p9--source-unit-39}

```text
drivers/spi/spi-rockchip-test.c /* SPI test driver, it needs to add to Makefile compiler manually. */
Documentation/spi/spidev_test.c /* SPI test tool in user state */
```

### EN p.9 / unité source 44 {#en-p9--source-unit-44}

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

### EN p.10 / unité source 53 {#en-p10--source-unit-53}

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

### EN p.11 / unité source 54 {#en-p11--source-unit-54}

```text
        spi-cpha;                                   //set CPHA = 1, do not configure otherwise
        spi-cpol;                                   //set CPOL = 1, do not configure otherwise
        spi-lsb-first;                              //IO Input lsb first
        status = "okay";                            //enable device node
    };
};
```

### EN p.14 / unité source 78 {#en-p14--source-unit-78}

```text
make CROSS_COMPILE=~/path-to-toolchain/gcc-xxxxx-toolchain/bin/xxxx-linux-gnu-       # Choose kernel toolchain
```

### EN p.17 / Unité source 98 {#en-p17--source-unit-98}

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

### EN p.20 / unité source 115 {#en-p20--source-unit-115}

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

### EN p.20 / unité source 117 {#en-p20--source-unit-117}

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

### FR p.21 / unité source 125 {#en-p21--source-unit-125}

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

### EN p.22 / unité source 127 {#en-p22--source-unit-127}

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

### EN p.23 / Unité source 138 {#en-p23--source-unit-138}

```text
echo appmem 0 256 > ./dev/spidev_rkslv_misc      #Print application buffer data
echo verbose 1 > ./dev/spidev_rkslv_misc         #Enable the transmission process debug log,
echo verbose 0, and close printing
```

{% endraw %}
