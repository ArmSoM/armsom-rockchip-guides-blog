---
title: 'Guide du développeur Rockchip GPIO : noyau, U-Boot, débogage, suspension et interruptions'
description: Référence GPIO complète couvrant les domaines IO, DTS, le code du pilote, U-Boot, sysfs, le réveil, les outils de débogage et la FAQ.
translation_key: 068-rockchip-gpio
slug: 068-rockchip-gpio
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- Rockchip
- GPIO
- U-Boot
- RK3588
- RK3399
keywords: ArmSoM Rockchip GPIO IOMUX U-Boot
excerpt: Référence GPIO complète couvrant les domaines IO, DTS, le code du pilote, U-Boot, sysfs, le réveil, les outils de débogage et la FAQ.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur Rockchip GPIO : noyau, U-Boot, débogage, suspension et interruptions

Cet article suit entièrement la source chinoise V1.0.1 de 42 pages. L'anglais et le russe traduisent entièrement son corps technique. Aucun PDF anglais correspondant n'a été fourni : les trois langues utilisent les 17 figures PDF originales en chinois. Les étiquettes anglaises existantes dans ces figures sont conservées ; ils ne prétendent pas provenir d’une source anglaise. Le code, les commandes, les commentaires et les journaux conservent leur langue source ; les légendes sont localisées.

La table d'applicabilité source indique toutes les plateformes Rockchip, mais les exemples individuels concernent RK3399, RK3588 Android12, RV1103/RV1106, RV1108 et d'autres plateformes distinctes. Il s'agit d'une référence de plate-forme ArmSoM. Vérifiez la carte réelle, SoC, SDK/BSP, version noyau/U-Boot, multiplexage de broches et fourniture. Ne pas déduire la prise en charge de chaque carte ou version. La source ne fournit pas de version unique du noyau; certains exemples mentionnent les paramètres noyau-5.10 et Android. Aucune validation matérielle ArmSoM n'a été effectuée; tous les journaux et exemples proviennent de la source.

**Risque matériel :** une inadéquation de tension dans le domaine IO peut endommager les broches. Les écritures directes dans les registres, la sortie GPIO, le contrôle de l'horloge et les paramètres de suspension peuvent affecter les périphériques, le système et les fournitures. Aucune commande, correctif ou opération matérielle n'a été exécuté. Les auteurs, les licences et les métadonnées des validations techniques dans le code et les correctifs référencés sont conservés.

| Portée du chipset source |
|---|
| Toutes les plateformes Rockchip |

Pour les mises en garde sur les sources, les réparations d'extraction et les vérifications de chapitre, voir
[NOTES ÉDITORIALES](/docs/rockchip-gpio/EDITORIAL-NOTES.md). [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source CN PDF p.4, block 0 -->

## 1. IO-Domain {#1-io-domain}

<!-- Source CN PDF p.4, block 1 -->

Les niveaux de sortie IO typiques incluent 1,8 V, 3,0 V et 3,3 V. La tension de sortie dépend de la tension du domaine d'alimentation de l'IO, qui est déterminée par l'alimentation matérielle.

<!-- Source CN PDF p.4, block 2 -->

io-domain est un paramètre logiciel pour les registres de domaine de puissance IO. Si cela ne correspond pas à la fourniture matérielle réelle, les E/S de ce domaine peuvent devenir incontrôlables et produire des signaux incorrects ou non conformes. Si une E/S se comporte anormalement, que son multiplexage est correct et qu'aucun autre utilisateur ne l'a demandé, mais que les signaux mesurés restent erronés ou que le logiciel ne peut pas définir des niveaux de sortie haut/bas, vérifiez les registres du domaine de puissance correspondants. Pour le guide détaillé de développement io-domain, consultez la documentation fournie avec le SDK.

<!-- Source CN PDF p.4, block 3 -->

Chemin de documentation du SDK Android : `RKDocs\common\IO-Domain`

<!-- Source CN PDF p.4, block 4 -->

Chemin de documentation du SDK Linux : `docs\cn\Common\IO-DOMAIN`

<!-- Source CN PDF p.4, block 5 -->

Remarque : certains SDK n'incluent pas le document de développement io-domain. Suivez les instructions ci-dessous ou obtenez-le auprès du contact FAE approprié.

<!-- Source CN PDF p.4, block 6 -->

Faites une attention particulière aux puces RK plus récentes telles que RK3588, RK3562, RV1106 et RV1103 : selon la source, elles ne nécessitent pas de configuration logicielle de io_domains car la puce s'adapte automatiquement au domaine tension. Pour vérifier, construire le firmware EVB par défaut et inspecter le fichier `.xxx.dtb.dts.tmp` caché enregistré lors de la compilation du noyau. Si ce fichier temporaire n'a pas de réglage io-domaine, la configuration logicielle du domaine tension n'est pas requise.

<!-- Source CN PDF p.4, block 7 -->

### 1.1 Configuration du noyau {#11-kernel-configuration}

<!-- Source CN PDF p.4, block 8 -->

En utilisant RK3399 comme exemple, ouvrez le chapitre GRM/PMUGRF de son TRM et recherchez des mots clés tels que VSEL, volsel et vsel pour localiser les registres io-domaine.

<!-- Source CN PDF p.5, block 9 -->

![Chiffre technique de la source chinoise, p.5](/docs/rockchip-gpio/assets/cn-p05-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.5.*

`GRF_IO_VSEL` — Adresse : base opérationnelle + offset (`0x0e640`).

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 31:16 | RW | 0x0000 | write_enable: bit0~15 write enable. Lorsque bit16=1, le logiciel peut écrire bit0; lorsque bit16=0, il ne peut pas. Lorsque bit17=1, le logiciel peut écrire bit1; lorsque bit17=0, il ne peut pas. ...... Lorsque bit31=1, le logiciel peut écrire bit15; lorsque bit31=0, il ne peut pas. |
| 15:4 | RO | 0x0 | Réservé |
| 3 | RW | 0x0 | gpio1830_gpio4cd_ms: 1=b0: le domaine IO fonctionne à 3.0V; 1=b1: le domaine IO fonctionne à 1.8V. |
| 2 | RW | 0x0 | sdmmc_gpio4b_ms: 1=b0: le domaine IO fonctionne à 3.0V; 1=b1: le domaine IO fonctionne à 1.8V. |
| 1 | RW | 0x0 | audio_gpio3d4a_ms: 1=b0: le domaine IO fonctionne à 3.0V; 1=b1: le domaine IO fonctionne à 1.8V. |
| 0 | RW | 0x0 | bt656_gpio2ab_ms: 1=b0: le domaine IO fonctionne à 3.0V; 1=b1: le domaine IO fonctionne à 1.8V. |

<!-- Source CN PDF p.5, block 10 -->

![Chiffre technique de la source chinoise, p.5](/docs/rockchip-gpio/assets/cn-p05-figure2.webp)

*Figure technique issue de la source chinoise, PDF p.5.*

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 9 | RW | 0x1 | pmu1830_vol: PMU IO 1.8V/3.0V selection. 0: Le domaine IO fonctionne à 3.0V; 1: le domaine IO fonctionne à 1.8V. |

<!-- Source CN PDF p.5, block 11 -->

Après avoir localisé les registres par mot-clé, vérifiez la source correspondant aux pins du schéma. Par exemple, supposons que la ligne entière des broches gpio2 ne puisse pas être contrôlée correctement :

<!-- Source CN PDF p.6, block 12 -->

![Figure technique de la source chinoise, p.6](/docs/rockchip-gpio/assets/cn-p06-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.6.*

<!-- Source CN PDF p.6, block 13 -->

Cette rangée de broches utilise l'alimentation APIO2. Dans le répertoire du noyau SDK, ouvrez `kernel/Documentation/devicetree/bindings/power/rockchip-io-domain.txt`. Il décrit en détail la définition logicielle de l'offre APIO2:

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

Rechercher dans le répertoire dts pour io_domain pour trouver :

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

Assurez-vous que le paramètre de fourniture de logiciel correspondant correspond au matériel :

<!-- Source CN PDF p.6, block 18 -->

```text
bt656-supply = <&vcc1v8_dvp>;
```

<!-- Source CN PDF p.6, block 19 -->

Inspectez les informations du nœud de débogage :

<!-- Source CN PDF p.6, block 20 -->

```text
console:/ # cat sys/kernel/debug/regulator/regulator_summary
```

<!-- Source CN PDF p.7, block 21 -->

Le paramètre 1.8V ici n'est correct que s'il est conforme au schéma. S'il diffère, modifiez le paramètre pour qu'il corresponde.

<!-- Source CN PDF p.7, block 22 -->

### 1.2 Configuration U-Boot {#12-u-boot-configuration}

<!-- Source CN PDF p.7, block 23 -->

Voir la section 9.13 de `RKDocs/rk3399/Rockchip_RK3399_Developer_Guide_Android7.1_Software_CN&EN.pdf`, qui ajoute la configuration io-domaine dans la branche rkdevelop de U-Boot. Cette fonctionnalité résout les problèmes suivants :

<!-- Source CN PDF p.7, block 24 -->

Il corrige des niveaux d'IO incorrects ou une incapacité à configurer iomux causée par un réglage io-domaine incorrect dans U-Boot. Sans un réglage io-domaine dans U-Boot, la puce utilise ses paramètres par défaut jusqu'à ce que le noyau charge la configuration correcte DTS, une période d'environ 3~4s. Si un io-domaine est connecté à 3.0V mais sa configuration par défaut est 1.8V, l'inadéquation de tension peut endommager l'IO RK3399.

<!-- Source CN PDF p.7, block 25 -->

Configurez le domaine io du noyau et confirmez que U-Boot et le noyau contiennent ces deux commits (`u-boot/drivers/power/rockchip-io-domain.c`) :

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

## 2. Développement de GPIO dans le noyau {#2-developing-gpio-in-the-kernel}

<!-- Source CN PDF p.7, block 28 -->

Ce chapitre présente la configuration et les méthodes de développement GPIO dans le noyau.

<!-- Source CN PDF p.7, block 29 -->

### 2.1 Multiplexage GPIO {#21-gpio-multiplexing}

<!-- Source CN PDF p.7, block 30 -->

Configuration DTS

<!-- Source CN PDF p.8, block 31 -->

La configuration suivante utilise le RK3588 Android12 comme exemple. Pour faire fonctionner gpio3b7, configurez `enable-gpios = <&gpio3 RK_PB7 GPIO_ACTIVE_HIGH>` dans DTS. Pour éviter que la broche ne soit multiplexée vers une autre fonction avant le démarrage du noyau et ne devienne indisponible en tant que GPIO, utilisez pinctrl-names et pinctrl-0 pour sélectionner la fonctionnalité GPIO. Pour demander une interruption IO, gpio3b6 illustre la configuration comme une entrée de déclenchement Schmitt.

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

Les nœuds référencés par pinctrl-0 doivent suivre ces règles :

<!-- Source CN PDF p.8, block 34 -->

Ils doivent être sous le nœud pinctrl, utiliser la structure fonction+groupe et suivre les autres règles de base du DTS. Le format de fonction+groupe est:

<!-- Source CN PDF p.8, block 35 -->

```text
function {
    group {
        rockchip,pin = <gpiobank gpionum iomuxfunc &config>;
    };
};
```

<!-- Source CN PDF p.8, block 36 -->

iomuxfunc spécifie la fonction multiplexée; RK_FUNC_GPIO sélectionne GPIO. config sets pull-up, pull-down, Schmitt-trigger en mode d'entrée et force de l'entraînement. Voir le fichier SDK rockchip-pinconf.dtsi; RK liste les configurations disponibles sous le nœud pinctrl DTS, comme suit:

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

Ici `drive-strength = <2>` sélectionne le niveau de force de l'entraînement 2, donc 2 est écrit au registre de force de l'entraînement. Pour RK3588, le TRM liste les niveaux de force de l'entraînement gpio2a0 dans la figure suivante; le niveau 2 représente 50ohm.

<!-- Source CN PDF p.10, block 40 -->

![Chiffre technique tiré de la source chinoise, p.10](/docs/rockchip-gpio/assets/cn-p10-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.10.*

TRM RK3588

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 2:0 | RW | 0x6 | gpio2a0_ds: GPIO2A0 DS control, driver-force selection. 3'b000: 100ohm; 3'b001: 66ohm; 3'b010: 50ohm; 3'b011: 40ohm; 3'b100: 33ohm; 3'b101: 25ohm. |

<!-- Source CN PDF p.10, block 41 -->

Code du pilote utilisateur

<!-- Source CN PDF p.10, block 42 -->

En utilisant RK3588 Android12 comme exemple, une fois DTS configuré, le pilote utilisateur lit cette configuration pour faire fonctionner GPIO. Il peut demander et faire fonctionner GPIO en utilisant les fonctions suivantes.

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

Exemple de code d'opération GPIO pour le pilote utilisateur :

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

Selon DTS, le pilote utilisateur obtient gpio3b7 en utilisant `devm_gpiod_get_index(&pdev->dev, "enable", 0, GPIOD_OUT_HIGH)`. GPIO_ACTIVE_HIGH dans DTS définit une polarité active-haute, et GPIOD_OUT_HIGH initialise gpio3b7 comme sortie. `gpiod_set_value(enable_gpio, 1)` drive gpio3b7 haut. Pour demander un IRQ comme indiqué ci-dessus, obtenez d'abord gpio3b6 avec `devm_gpiod_get_index(&pdev->dev, "irq", 0, GPIOD_IN)` et initialisez-le comme entrée. Demandez l'IRQ par `gpiod_to_irq(irq_gpio)` et `request_irq(irq, irq_demo_handler, IRQF_TRIGGER_FALLING, "demo_irq", NULL)`.

<!-- Source CN PDF p.12, block 50 -->

### 2.2 Entrée et sortie GPIO {#22-gpio-input-and-output}

<!-- Source CN PDF p.12, block 51 -->

Dans DTS, définissez les noms de pinctrl pour par défaut et configurez la propriété GPIO dans pinctrl-0 comme pcfg_output_high ou pcfg_output_low pour obtenir directement des valeurs élevées ou basses. Le pilote applique automatiquement les propriétés GPIO dans pinctrl-0 quand il charge.

<!-- Source CN PDF p.12, block 52 -->

Par exemple :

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

Pour l'entrée GPIO, pcfg_pull_none ou pcfg_pull_none_smt est généralement suffisant.

<!-- Source CN PDF p.13, block 56 -->

### 2.3 Modification dynamique du multiplexage IO {#23-dynamically-changing-io-multiplexing}

<!-- Source CN PDF p.13, block 57 -->

Le multiplexage de pin IO peut être modifié dynamiquement : par exemple, une pin peut servir d'UART pendant une phase d'exécution du noyau et comme GPIO ordinaire pendant une autre. La configuration suivante utilise RK3588 Android12 comme exemple.

<!-- Source CN PDF p.13, block 58 -->

Configuration DTS

<!-- Source CN PDF p.13, block 59 -->

Outre les quatre états définis par le noyau, les noms pinctrl peuvent spécifier des états personnalisés. L'état par défaut sélectionne les broches uart3 et est automatiquement lié et appliqué par le noyau une fois les correspondances du pilote utilisateur ; le pilote n'a pas besoin de l'appliquer à nouveau. Pour les états personnalisés, voir pinctrl-names="iomux-exchange". Le pilote peut analyser l'état et sélectionner dynamiquement le multiplexage des broches selon les besoins.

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

Code du pilote utilisateur

<!-- Source CN PDF p.14, block 62 -->

Le pilote obtient des ressources pinctrl avec devm_pinctrl_get, obtient l'état GPIO personnalisé avec pinctrl_lookup_state et applique l'état IO avec pinctrl_select_state. Exemple de code de pilote:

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

Si le code ci-dessus n'appelle pas iomux_exchange(1), les pins sont par défaut vers UART. Après le démarrage, entrez la commande suivante pour inspecter le multiplexage d'IO :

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

gpio1-16 et gpio1-17 sont configurés comme des broches UART. Après avoir appelé iomux_exchange(1), inspectez-les à nouveau :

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

gpio1-16 et gpio1-17 sont passés avec succès à la fonctionnalité GPIO.

<!-- Source CN PDF p.16, block 70 -->

## 3. Développement du GPIO en U-Boot {#3-developing-gpio-in-u-boot}

<!-- Source CN PDF p.16, block 71 -->

GPIO peut être utilisé en U-Boot en lisant et en écrivant directement les adresses de registre avec readl et writel, mais ce code n'est pas portable. Cette section décrit plutôt le fonctionnement par un pilote U-Boot. En utilisant RK3588 Android12 comme exemple, la configuration U-Boot DTS et le code de pilote sont affichés ci-dessous.

<!-- Source CN PDF p.16, block 72 -->

### 3.1 Développement d'un pilote de LED U-Boot {#31-developing-a-u-boot-led-driver}

<!-- Source CN PDF p.16, block 73 -->

Configuration DTS

<!-- Source CN PDF p.16, block 74 -->

U-Boot possède ses propres fichiers DTS. Le DTB correspondant est généré automatiquement lors de la compilation et ajouté à u-boot.bin. La configuration GPIO DTS dans U-Boot est la même que dans le noyau, sauf que le nœud doit inclure u-boot, dm-spl ou u-boot, dm-pre-reloc.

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

Note : la configuration gpio-leds en DTS est normalement placée dans le noyau. L'option d'étiquette doit être fournie, sinon led_gpio.c échoue pendant la liaison. Le patch suivant imprime le réglage de l'étiquette:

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

Après avoir construit U-Boot, inspectez le contenu du DTB avec fdtdump :

<!-- Source CN PDF p.17, block 80 -->

```text
fdtdump ./u-boot.dtb | less
```

<!-- Source CN PDF p.17, block 81 -->

Code du pilote utilisateur

<!-- Source CN PDF p.17, block 82 -->

Voici le pilote LED en U-Boot. Activez d'abord ces options :

<!-- Source CN PDF p.17, block 83 -->

```text
/u-boot/configs/rk3588_defconfig
CONFIG_LED=y
CONFIG_LED_GPIO=y
```

<!-- Source CN PDF p.17, block 84 -->

Le code-cadre est présenté ci-dessous :

<!-- Source CN PDF p.17, block 85 -->

```text
u-boot/drivers/led/led-uclass.c // 默认编译
u-boot/drivers/led/led_gpio.c // 支持 compatible = "gpio-leds"
```

<!-- Source CN PDF p.17, block 86 -->

Interfaces de code pertinentes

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

Appeler led_get_by_label suffit pour allumer la LED. Dans l'exemple ci-dessous, appelez led_get_by_label de board_late_init. Après le démarrage du système, les LED connectées à gpio2a0 et gpio2a1 devraient s'allumer.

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

Contrairement au noyau, U-Boot n'initie pas automatiquement la sonde pour les paires de pilotes de périphériques enregistrées pendant l'initialisation, même s'il utilise un modèle de pilote de périphériques. L'utilisateur doit explicitement déclencher la sonde. Ainsi led_gpio_probe fonctionne seulement après que l'utilisateur appelle led_get_by_label. Le fonctionnement principal de led_get_by_label est device_probe, qui invoque la sonde du pilote LED. led_set_state peut alors contrôler si la LED est allumée ou éteinte.

<!-- Source CN PDF p.18, block 91 -->

<!-- Source CN PDF p.18, block 92 -->

En utilisant le pilote LED comme référence, un pilote GPIO personnalisé pour U-Boot peut être conçu. L'interface pour obtenir un pilote de périphérique utilisateur est:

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

Les interfaces de fonctionnement GPIO sont :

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

l'udevice est obtenu par uclass_id. L'immatriculation du pilote à DEL est indiquée ci-dessous:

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

UCLASS_LED est défini dans u-boot/include/dm/uclass-id.h.

<!-- Source CN PDF p.19, block 100 -->

### 3.2 Développement d'un pilote GPIO U-Boot {#32-developing-a-u-boot-gpio-driver}

<!-- Source CN PDF p.19, block 101 -->

Le pilote LED ci-dessus existe déjà dans U-Boot; les utilisateurs n'ont besoin que de configurer DTS et appeler ses interfaces. Voici une démo de développement de pilote GPIO pour U-Boot. Activer ces options :

<!-- Source CN PDF p.19, block 102 -->

```text
/u-boot/configs/rk3588_defconfig
CONFIG_DM_GPIO=y
CONFIG_GPIO_HOG=y
CONFIG_ARCH_ROCKCHIP=y
CONFIG_SPL_GPIO_SUPPORT=y
```

<!-- Source CN PDF p.19, block 103 -->

Configuration DTS

<!-- Source CN PDF p.19, block 104 -->

Par exemple, pour faire fonctionner gpio3b7, configurez U-Boot DTS comme suit :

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

Code du pilote utilisateur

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

Le pilote obtient gpio3b7 avec `gpio_request_by_name(dev, "enable-gpios", 0, &gpio_uboot, GPIOD_IS_OUT)` et le configure comme une sortie. L'utilisateur doit explicitement appeler l'interface pertinente pour exécuter la fonction de sonde GPIO, comme suit:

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

Appeler uclass_get_device_by_driver de board_late_init invoque finalement la sonde du pilote au-dessus. `dm_gpio_set_value(&gpio_uboot, 1)` conduit la sortie haute.

<!-- Source CN PDF p.21, block 112 -->

## 4. Développement GPIO dans l'espace utilisateur {#4-gpio-development-in-user-space}

<!-- Source CN PDF p.21, block 113 -->

Il existe de nombreuses façons de travailler avec GPIO dans l'espace utilisateur; cette section utilise la commande echo commune comme exemple. Le noyau Linux fournit une interface de débogage GPIO dans l'espace utilisateur sous /sys/class/gpio/:

<!-- Source CN PDF p.21, block 114 -->

```text
console:/sys/class/gpio# ls
export gpiochip128 gpiochip509 gpiochip96
gpiochip0 gpiochip32 gpiochip64 unexport
```

<!-- Source CN PDF p.21, block 115 -->

Le fichier d'exportation indique au système d'exporter le numéro de broche GPIO à contrôler; unexport supprime cette exportation. gpiochipN stocke des informations sur les registres GPIO du système, y compris le numéro de broche de base contrôlé par chaque registre, son nom et le nombre total de broches.

<!-- Source CN PDF p.21, block 116 -->

A titre d'exemple, exportez gpio1b1. Calculez d'abord son numéro : numéro de broche = base du registre de contrôle + numéro de bit dans ce registre. gpio1b1 = 32 + 9 = 41. Exporter gpio1b1 :

<!-- Source CN PDF p.21, block 117 -->

```text
console:/sys/class/gpio# echo 41 > export
```

<!-- Source CN PDF p.21, block 118 -->

Définissez la direction : entrée signifie entrée et sortie signifie sortie :

<!-- Source CN PDF p.21, block 119 -->

```text
console:/sys/class/gpio/gpio41# echo out > direction
```

<!-- Source CN PDF p.21, block 120 -->

Lisez la notice :

<!-- Source CN PDF p.21, block 121 -->

```text
console:/sys/class/gpio/gpio41# cat direction
```

<!-- Source CN PDF p.21, block 122 -->

Définissez la sortie :

<!-- Source CN PDF p.21, block 123 -->

```text
console:/sys/class/gpio/gpio41# echo 1 > value
```

<!-- Source CN PDF p.21, block 124 -->

Lire la valeur d'entrée/sortie :

<!-- Source CN PDF p.21, block 125 -->

```text
console:/sys/class/gpio/gpio41# cat value
```

<!-- Source CN PDF p.21, block 126 -->

Désexportez le code PIN :

<!-- Source CN PDF p.22, block 127 -->

```text
console:/sys/class/gpio# echo 41 > unexport
```

<!-- Source CN PDF p.22, block 128 -->

Ces opérations exigent que l'OI soit multiplexée sous le nom de GPIO. Si une autre fonction est sélectionnée, son entrée/sortie GPIO ne peut pas être actionnée. Vérifiez d'abord le multiplexage. Outre la lecture des registres avec l'outil io, la commande suivante affiche le multiplexage et la configuration pour toutes les broches:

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

## 5. Configuration de suspension et de réveil d'IO {#5-io-suspend-and-wakeup-configuration}

<!-- Source CN PDF p.23, block 131 -->

Les opérations de suspension/réveil au niveau de la puce sont désormais principalement implémentées dans ATF, dont le code correspondant n'est pas ouvert. Différents modes de faible consommation entrés pendant la veille du système peuvent être sélectionnés via DTS pour répondre aux exigences du produit. Les projets nécessitent différentes sources de réveil ; activer les sources appropriées dans DTS.

<!-- Source CN PDF p.23, block 132 -->

La séquence de veille arrête généralement les domaines d'alimentation, les IP des modules, les horloges et les PLL; met DDR en état de marche; commute le bus système en une horloge basse vitesse (24M ou 32K); active vdd_arm/vdd_log; et configure les sources de réveil. Pour répondre aux différentes exigences de veille, les paramètres sont passés en confiance lors du démarrage par l'intermédiaire des nœuds DTS. Exemple RK3588 :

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

### 5.1 Configuration du réveil GPIO {#51-configuring-gpio-wakeup}

<!-- Source CN PDF p.23, block 135 -->

Sur RK3588, l'alimentation de la broche GPIO0 est activée pendant la suspension par défaut et ne nécessite aucune configuration supplémentaire. Pour utiliser un GPIO en dehors de GPIO0 comme source de réveil, configurez les éléments suivants :

<!-- Source CN PDF p.23, block 136 -->

Gardez cette alimentation GPIO activée pendant la suspension.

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

L'arrêt en suspension du régulateur coupe cette alimentation pendant la suspension. Pour le conserver, remplacez-le par régulateur en suspension.

<!-- Source CN PDF p.24, block 139 -->

Configurez le nœud rockchip_suspend.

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

Dans rockchip_suspend, RKPM_SLP_ARMOFF_LOGOFF active vdd_arm et vdd_log. Changez-le en RKPM_SLP_ARMOFF_DDRPD pour conserver vdd_log. Configurez également RKPM_CPU0_WKUP_EN dans rockchip_suspend.

<!-- Source CN PDF p.24, block 142 -->

Tous les GPIO ne peuvent pas être une source de réveil. Vérifiez PMU_WAKEUP_INT_CON dans le TRM; de nombreuses plateformes supportent le réveil uniquement à partir du groupe GPIO0.

<!-- Source CN PDF p.25, block 143 -->

### 5.2 Configuration des niveaux GPIO pendant la suspension {#52-configuring-gpio-levels-during-suspend}

<!-- Source CN PDF p.25, block 144 -->

Exemple RK3399 :

<!-- Source CN PDF p.25, block 145 -->

```text
&rockchip_suspend {
    status = "okay";
+ rockchip,power-ctrl =
+ <&gpio1 17 GPIO_ACTIVE_HIGH>, //配置休眠时GPIO1_C1为高电平
+ <&gpio1 14 GPIO_ACTIVE_HIGH>; //配置休眠时GPIO1_B6为高电平
```

<!-- Source CN PDF p.25, block 146 -->

rockchip, power-ctrl ne peut sélectionner que les GPIO sur PMUIO1/2. Préférez GPIO0; sinon l'état IO ne peut pas être conservé après suspension. Le nouveau framework suspend restaure les IO dans des domaines de puissance non contrôlés par PMU à leur état par défaut pendant la suspension.

<!-- Source CN PDF p.25, block 147 -->

## 6. Élargisseurs GPIO {#6-gpio-expanders}

<!-- Source CN PDF p.25, block 148 -->

Ce chapitre décrit la configuration de base et l'utilisation des extenseurs GPIO. PCA9555 est l'exemple : un extenseur GPIO à usage général 16 bits avec support d'interruption et résistances de traction faibles pour les applications bus/SMBus I2c.

<!-- Source CN PDF p.25, block 149 -->

Configuration DTS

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

reset-gpio-index est le numéro GPIO, qui peut être confirmé en utilisant `cat /sys/kernel/debug/gpio`.

<!-- Source CN PDF p.25, block 152 -->

Appels du chauffeur

<!-- Source CN PDF p.25, block 153 -->

```text
ret |= of_property_read_u32(node, "reset-gpio-index",
        &test->reset_gpio_index);
gpio_to_desc(test->reset_gpio_index);
```

<!-- Source CN PDF p.26, block 154 -->

## 7. Employer I2C avec GPIO {#7-emulating-i2c-with-gpio}

<!-- Source CN PDF p.26, block 155 -->

Ce chapitre décrit la configuration I2C de base basée sur GPIO. Le pilote correspondant est kernel/drivers/i2c/busses/i2c-gpio.c.

<!-- Source CN PDF p.26, block 156 -->

Options de configuration

<!-- Source CN PDF p.26, block 157 -->

Définissez CONFIG_I2C_GPIO=y dans defconfig ou sélectionnez le bitbang basé sur GPIO I2C dans menuconfig.

<!-- Source CN PDF p.26, block 158 -->

![Figure technique de la source chinoise, p.26](/docs/rockchip-gpio/assets/cn-p26-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.26.*

<!-- Source CN PDF p.26, block 159 -->

L'option correspondante est :

<!-- Source CN PDF p.26, block 160 -->

```text
Device Drivers->
    I2C support --->
        I2C Hardware Bus support --->
            <*> GPIO-based bitbanging I2C
```

<!-- Source CN PDF p.26, block 161 -->

Configuration DTS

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

## 8. Outils de débogage GPIO {#8-gpio-debugging-tools}

<!-- Source CN PDF p.27, block 165 -->

Ce chapitre présente les outils de débogage GPIO.

<!-- Source CN PDF p.27, block 166 -->

### 8.1 Outil E/S {#81-io-tool}

<!-- Source CN PDF p.27, block 167 -->

Les plates-formes Rockchip fournissent l'outil IO pour lire et définir directement les valeurs de registre pour le débogage.

<!-- Source CN PDF p.27, block 168 -->

#### 8.1.1 Outil IO au stade du noyau {#811-io-tool-in-the-kernel-stage}

<!-- Source CN PDF p.27, block 169 -->

Android10 et plus tard nécessitent une configuration manuelle de débogage en raison des normes de sécurité. Par exemple, sur RK3399 Android12, activez ces options pour utiliser les commandes IO :

<!-- Source CN PDF p.27, block 170 -->

```text
kernel-5.10/kernel/configs/android-11.config
CONFIG_DEVMEM=y
```

<!-- Source CN PDF p.27, block 171 -->

Entrez io et appuyez sur Entrée dans le terminal série ou adb pour répertorier les paramètres de commande détaillés.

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

Interrogation du multiplexage GPIO avec l'outil IO

<!-- Source CN PDF p.28, block 175 -->

En utilisant RK3399 comme exemple, consultez les descriptions de son registre TRM pour déterminer le multiplexage des IO. Pour gpio4b0, le schéma montre ces fonctions possibles:

<!-- Source CN PDF p.28, block 176 -->

```text
GPIO4_B0/SDMMC0_D0/UART2A_RX_u
```

<!-- Source CN PDF p.28, block 177 -->

Cherchez gpio4b0 dans le RK3399 TRM pour trouver cette description du registre:

<!-- Source CN PDF p.28, block 178 -->

![Chiffre technique tiré de la source chinoise, p.28](/docs/rockchip-gpio/assets/cn-p28-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.28.*

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 1:0 | RW | 0x0 | gpio4b0_sel: GPIO4B[0] iomux selection. 2'b00: gpio; 2'b01: sdmmc_data0; 2'b10: uart2dbga_sin; 2'b11: réservé. |

<!-- Source CN PDF p.28, block 179 -->

Le TRM identifie GRF comme base de registre et 0x0e024 comme offset :

<!-- Source CN PDF p.28, block 180 -->

![Chiffre technique tiré de la source chinoise, p.28](/docs/rockchip-gpio/assets/cn-p28-figure2.webp)

*Figure technique issue de la source chinoise, PDF p.28.*

`GRF_GPIO4B_IOMUX` — Adresse : base opérationnelle + offset (`0x0e024`). Contrôle iomux GPIO4B.

<!-- Source CN PDF p.28, block 181 -->

Recherchez le mappage d'adresses dans la fiche technique et localisez l'adresse de base GRF :

<!-- Source CN PDF p.29, block 182 -->

![Chiffre technique tiré de la source chinoise, p.29](/docs/rockchip-gpio/assets/cn-p29-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.29.*

<!-- Source CN PDF p.29, block 183 -->

![Chiffre technique tiré de la source chinoise, p.29](/docs/rockchip-gpio/assets/cn-p29-figure2.webp)

*Figure technique issue de la source chinoise, PDF p.29.*

<!-- Source CN PDF p.29, block 184 -->

Ajouter le décalage à la base GRF pour obtenir l'adresse du registre de multiplexage gpio4b0, 0xff77e024. Entrez dans le terminal série ou adb:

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

La première ligne de sortie est :

<!-- Source CN PDF p.30, block 188 -->

```text
ff77e024: 00000555 0000855f 00000000 00000000
```

<!-- Source CN PDF p.30, block 189 -->

Les quatre valeurs correspondent à ces adresses :

<!-- Source CN PDF p.30, block 190 -->

```text
0xff77e024、0xff77e028、0xff77e02c、0xff77e030
```

<!-- Source CN PDF p.30, block 191 -->

Correspondance en hexadécimal :

<!-- Source CN PDF p.30, block 192 -->

```text
0xff77e024：00000555
```

<!-- Source CN PDF p.30, block 193 -->

Convertissez 0x555 en binaire et complétez en 32 bits :

<!-- Source CN PDF p.30, block 194 -->

```text
0000 0000 0000 0000 0000 0101 0101 0101
```

<!-- Source CN PDF p.30, block 195 -->

La valeur convertie s'exécute du moins significatif à droite au plus significatif à gauche : le bit le plus droit est bit 0 et le bit le plus gauche 31. Correspondez ces bits à GRF_GPIO4B_IOMUX pour interpréter le résultat.

<!-- Source CN PDF p.30, block 196 -->

![Chiffre technique de la source chinoise, p.30](/docs/rockchip-gpio/assets/cn-p30-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.30.*

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 1:0 | RW | 0x0 | gpio4b0_sel: GPIO4B[0] iomux selection. 2'b00: gpio; 2'b01: sdmmc_data0; 2'b10: uart2dbga_sin; 2'b11: réservé. |

<!-- Source CN PDF p.30, block 197 -->

Dans la conversion binaire de la sortie série, les bits [1:0] sont 01, en sélectionnant sdmmc_data0. Cela confirme le multiplexage gpio4b0 actuel. Si ce n'est pas l'état souhaité, localisez le code qui l'a sélectionné.

<!-- Source CN PDF p.30, block 198 -->

Comment le multiplexage peut-il être localisé dans le code ? Supposons que gpio4b0 soit entraîné par GPIO haut/bas, mais la requête rapporte sdmmc_data0. D'abord, trouvez le noeud sdmmc dans DTS et vérifiez si sa propriété pinctrl fait également référence à ce GPIO.

<!-- Source CN PDF p.30, block 199 -->

Écriture de registres avec l'outil IO

<!-- Source CN PDF p.30, block 200 -->

Pour écrire temporairement un registre pour une expérience, utilisez io -w.

<!-- Source CN PDF p.30, block 201 -->

Par exemple, après avoir lu le registre avec `io -4 -r 0xff77e024`, écrivez 1 dans le bit 0 de 0xff77e024 comme suit :

<!-- Source CN PDF p.31, block 202 -->

Pourquoi le bit 16 de la valeur hexadécimale suivant l'adresse du registre doit-il être 1 ? Les bits 16 à 31 sont des bits écrivant-enable et par défaut à 0, ce qui signifie que l'écriture est désactivée. Pour écrire bit 0, son bit 16 correspondant est également à 1. Cette description suit la description du registre:

<!-- Source CN PDF p.31, block 203 -->

![Chiffre technique tiré de la source chinoise, p.31](/docs/rockchip-gpio/assets/cn-p31-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.31.*

`GRF_GPIO4B_IOMUX` — Adresse : base opérationnelle + offset (`0x0e024`). Contrôle iomux GPIO4B.

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 31:16 | RW | 0x0000 | write_enable: bit0~15 write enable. Lorsque bit16=1, le logiciel peut écrire bit0; lorsque bit16=0, il ne peut pas. Lorsque bit17=1, le logiciel peut écrire bit1; lorsque bit17=0, il ne peut pas. ...... Lorsque bit31=1, le logiciel peut écrire bit15; lorsque bit31=0, il ne peut pas. |

<!-- Source CN PDF p.31, block 204 -->

Les valeurs de registre écrites avec l'outil IO ne persistent pas après le redémarrage.

<!-- Source CN PDF p.31, block 205 -->

Inspection des registres GPIO avec l'outil IO

<!-- Source CN PDF p.31, block 206 -->

Register reads peut également déterminer si un GPIO est une entrée ou une sortie et si sa sortie est élevée ou faible. Pour gpio4b0, recherchez ADRESSE MAPPING dans la RK3399 TRM pour trouver la base GPIO4 :

<!-- Source CN PDF p.31, block 207 -->

![Chiffre technique tiré de la source chinoise, p.31](/docs/rockchip-gpio/assets/cn-p31-figure2.webp)

*Figure technique issue de la source chinoise, PDF p.31.*

| Module | Socle | Taille |
| --- | --- | --- |
| GPIO4 | FF79_0000 | 32K |

<!-- Source CN PDF p.31, block 208 -->

Query GPIO4 état avec la commande io:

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

Interpréter en utilisant les descriptions de registre GPIO dans le RK3399 TRM. Par exemple, pour inspecter gpio4b0:

<!-- Source CN PDF p.32, block 212 -->

![Chiffre technique tiré de la source chinoise, p.32](/docs/rockchip-gpio/assets/cn-p32-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.32.*

10.4.1 Résumé des registres

| Nom | Décalage | Taille | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- | --- |
| GPIO_SWPORTA_DR | 0x0000 | W | 0x00000000 | Registre de données du port A |
| GPIO_SWPORTA_DDR | 0x0004 | W | 0x00000000 | Registre de direction des données du port A |
| GPIO_INTEN | 0x0030 | W | 0x00000000 | Registre d'activation des interruptions |
| GPIO_INTMASK | 0x0034 | W | 0x00000000 | Registre des masques d'interruption |
| GPIO_INTTYPE_LEVEL | 0x0038 | W | 0x00000000 | Registre de niveau d'interruption |
| GPIO_INT_POLARITY | 0x003c | W | 0x00000000 | Registre de polarité d'interruption |
| GPIO_INT_STATUS | 0x0040 | W | 0x00000000 | Statut d'interruption du port A |
| GPIO_INT_RAWSTATUS | 0x0044 | W | 0x00000000 | Statut d'interruption brute du port A |
| GPIO_DEBOUNCE | 0x0048 | W | 0x00000000 | Registre d'activation anti-rebond |
| GPIO_PORTA_EOI | 0x004c | W | 0x00000000 | Port A effacer le registre d'interruption |
| GPIO_EXT_PORTA | 0x0050 | W | 0x00000000 | Port A registre de port externe |
| GPIO_LS_SYNC | 0x0060 | W | 0x00000000 | Registre d'activation de synchronisation sensible au niveau |

Taille : B = accès en octets (8 bits) ; HW = accès demi-mot (16 bits) ; W = accès MOT (32 bits).

<!-- Source CN PDF p.32, block 213 -->

Le décalage 0x4 est le registre de direction et le décalage 0x0 est le registre de données. Lire le registre de direction 0xff790004 retourne 0x6a400000. Ses bits correspondent à ce qui suit :

<!-- Source CN PDF p.32, block 214 -->

| gpio4d | gpio4c | gpio4b | gpio4a |
|---|---|---|---|
| 0x6a | 0x40 | 0x00 | 0x00 |

<!-- Source CN PDF p.32, block 215 -->

Chaque paire de chiffres hexadécimaux convertit en huit bits binaires, correspondant de droite à gauche aux broches 0 à 7. Par exemple, 0x6a devient 0110 1010, dont les bits de droite à gauche représentent gpio4d0 par gpio4d7. Selon la description du registre:

<!-- Source CN PDF p.32, block 216 -->

![Chiffre technique tiré de la source chinoise, p.32](/docs/rockchip-gpio/assets/cn-p32-figure2.webp)

*Figure technique issue de la source chinoise, PDF p.32.*

`RK3399 TRM` — Adresse : base opérationnelle + offset (`0x0004`). Port Un registre de direction des données.

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 31:0 | RW | 0x00000000 | gpio_swporta_ddr: les valeurs écrites dans ce registre contrôlent indépendamment la direction du bit de données correspondant dans le port A. 0: entrée (par défaut); 1: sortie. |

<!-- Source CN PDF p.32, block 217 -->

gpio4b0 est donc actuellement une entrée. Si c'était une sortie, 0xFF790000 afficherait son niveau élevé/faible. Pour le mode d'entrée, lisez 0xFF790050 (GPIO_EXT_PORTA) pour déterminer le niveau d'entrée.

<!-- Source CN PDF p.33, block 218 -->

#### 8.1.2 Outil IO dans U-Boot {#812-io-tool-in-u-boot}

<!-- Source CN PDF p.33, block 219 -->

Maintenez ctrl + c pendant le démarrage de U-Boot pour accéder à la ligne de commande. U-Boot fournit de nombreuses commandes ; entrer ? pour lister ceux actuellement pris en charge :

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

Pour les versions antérieures, utilisez la configuration suivante, reconstruisez U-Boot et téléchargez-le :

<!-- Source CN PDF p.33, block 222 -->

Activez la macro suivante pour utiliser les commandes IO :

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

U-Boot peut également utiliser la commande md.

<!-- Source CN PDF p.33, block 225 -->

Ajoutez la macro suivante pour utiliser md :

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

Définir le délai de démarrage :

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

Ces options sont activées dans la configuration par défaut de Rockchip. La source recommande des commandes md pour l'accès au registre. Les opérations sont les suivantes :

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

Lire l'exemple : afficher 0x10 éléments de données consécutifs commençant à l'adresse 0x76000000.

<!-- Source CN PDF p.34, block 232 -->

```text
=> md.l 0x76000000 0x10
76000000: fffffffe ffffffff ffffffff ffffffff ................
76000010: ffffffdf ffffffff feffffff ffffffff ................
76000020: ffffffff ffffffff ffffffff ffffffff ................
76000030: ffffffff ffffffff ffffffff ffffffff ................
```

<!-- Source CN PDF p.34, block 233 -->

Exemple d'écriture : attribuez 0x1234 à l'adresse 0x76000000.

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

### 8.2 Outil IOMUX {#82-iomux-tool}

<!-- Source CN PDF p.34, block 236 -->

iomux est un binaire compilé par GCC qui obtient et met des pins GPIO à travers des appels ioctl vers le périphérique rockchip-pinctrl. Il est désactivé par défaut; définissez CONFIG_ROCKCHIP_IOMUX=y dans defconfig.

<!-- Source CN PDF p.34, block 237 -->

Source de l'outil iomux :

<!-- Source CN PDF p.34, block 238 -->

```text
kernel/tools/testing/selftests/rkpinctrl/iomux.c
```

<!-- Source CN PDF p.34, block 239 -->

Méthode de construction :

<!-- Source CN PDF p.35, block 240 -->

```text
gcc kernel/tools/testing/selftests/rkpinctrl/iomux.c -o iomux
```

<!-- Source CN PDF p.35, block 241 -->

Utilisation :

<!-- Source CN PDF p.35, block 242 -->

Exemple : définissez GPIO0_B7 à func1.

<!-- Source CN PDF p.35, block 243 -->

```text
[root@RK3588:/]# iomux 0 15 1
```

<!-- Source CN PDF p.35, block 244 -->

Exemple : obtenir GPIO0_B7 iomux.

<!-- Source CN PDF p.35, block 245 -->

```text
[root@RK3588:/]# iomux 0 15
mux get (GPIO0-15) = 1
```

<!-- Source CN PDF p.35, block 246 -->

### 8.3 Outil Pinconfig {#83-pinconfig-tool}

<!-- Source CN PDF p.35, block 247 -->

PinConfig fournit des ingénieurs matériels et logiciels avec une configuration et une vérification unifiées d'IO. Les puces prises en charge dans la source sont RK3588, RK3566, RK3568, RV1126 et RV1109.

<!-- Source CN PDF p.35, block 248 -->

Pour des instructions détaillées, voir PinConfig_UserManual.pdf fourni avec l'outil.

<!-- Source CN PDF p.35, block 249 -->

### 8.4 Outil PinDebug {#84-pindebug-tool}

<!-- Source CN PDF p.35, block 250 -->

PinDebug est un outil de débogage de broches pour la requête des propriétés iomux et la configuration des broches. Les puces prises en charge dans la source sont RK3588, RK3566, RK3568, RV1126, RV1109, RV1106, RV1103 et RK3528.

<!-- Source CN PDF p.35, block 251 -->

Pour des instructions détaillées, voir PinDebug_UserManual.pdf fourni avec l'outil.

<!-- Source CN PDF p.35, block 252 -->

## 9. Procédure de dépannage GPIO {#9-gpio-troubleshooting-procedure}

<!-- Source CN PDF p.35, block 253 -->

Ce chapitre donne la procédure de dépannage de base du GPIO. Suivez ces étapes lorsque l’entrée ou la sortie GPIO ne peut pas être contrôlée.

<!-- Source CN PDF p.35, block 254 -->

### 9.1 Vérifier l'alimentation électrique {#91-verify-the-power-supply}

<!-- Source CN PDF p.35, block 255 -->

Mesurez la tension d'alimentation des broches du domaine d'alimentation GPIO. Est-ce normal et conforme au schéma ? La configuration du domaine io DTS est-elle correcte ? La vérification la plus directe consiste à lire les registres du domaine io avec io. Pour la configuration du domaine d'alimentation, consultez le chapitre IO-Domain.

<!-- Source CN PDF p.35, block 256 -->

### 9.2 Vérifier le multiplexage des E/S {#92-verify-io-multiplexing}

<!-- Source CN PDF p.35, block 257 -->

La plupart des échecs de contrôle GPIO se produisent parce que la broche est multiplexée vers une autre fonction. Utilisez les outils de débogage GPIO, généralement io, pour lire directement le registre de multiplexage ; voir le chapitre sur les outils de débogage. Une vérification préliminaire peut également être effectuée à l'aide du fichier DTS temporaire.

<!-- Source CN PDF p.36, block 258 -->

### 9.3 Vérifier l'état de l'horloge GPIO {#93-verify-gpio-clock-state}

<!-- Source CN PDF p.36, block 259 -->

Par exemple, lire les registres GPIO4 avec l'outil IO peut retourner :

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

Toutes les valeurs du résultat sont suspectement identiques. Si certaines ou toutes les valeurs lues par io sont la même valeur inhabituelle, l'horloge GPIO est désactivée et les lectures/écritures ne sont pas disponibles. Activer l'horloge RK3399 GPIO4; rechercher le TRM RK3399 pour gpio4_en:

<!-- Source CN PDF p.36, block 262 -->

![Chiffre technique tiré de la source chinoise, p.36](/docs/rockchip-gpio/assets/cn-p36-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.36.*

`CRU_CLKGATE_CON31` — Adresse: base opérationnelle + offset (`0x037c`). Registre interne de la transmission d'horlogerie 31. Base CRU FF76_0000, taille 64K.

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 5 | RW | 0x0 | pclk_gpio4_en: pclk_gpio4 horloge-désactiver bit. Lorsque HAUT, désactiver l'horloge. |

<!-- Source CN PDF p.36, block 263 -->

Lisez d'abord l'état actuel de l'horloge GPIO4 en utilisant io. Un bit de registre élevé signifie désactivé:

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

Le résultat 0x000001b8 est binaire 0001 1011 1000. L'horloge de GPIO4 correspond au bit 5, compté à partir du droit; ce bit est 1, signifiant désactivé. Activez-le pour permettre la lecture et l'écriture normales de io:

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

Outre l'écriture des registres, l'horloge peut être activée via l'interface système, par exemple :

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

Remarque : l'activation de l'horloge GPIO dépend du fait que le GPIO soit actif, par exemple lors d'une interruption ou d'un transfert de données ; il n'est pas directement déterminé par la configuration ou les appels API.

<!-- Source CN PDF p.38, block 271 -->

### 9.4 Vérifier les conflits causés par d'autres pilotes GPIO {#94-check-conflicts-caused-by-other-gpio-drivers}

<!-- Source CN PDF p.38, block 272 -->

Si une broche conçue comme GPIO a des réglages corrects de multiplexage et de domaine de puissance, mais que la forme d'onde oscilloscope ne suit pas les transitions élevées/faibles dans votre pilote, un autre pilote peut l'utiliser. Ajouter la sortie de débogage en gpio_direction_output et gpio_direction_input comme ci-dessous pour imprimer toutes les opérations GPIO.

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

Pour étudier le comportement incontrôlable de RK3588 gpio4b3, utilisez d'abord cette commande pour déterminer le nombre de broches de base de gpio4a0:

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

Calculez le numéro de broche gpio4b3 :

<!-- Source CN PDF p.39, block 278 -->

```text
gpio4b3 = 128 + (B-A) * 8 + 3 = 128 + 1 * 8 + 3 = 139
```

<!-- Source CN PDF p.39, block 279 -->

Recherchez les messages contenant 139 :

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

### 9.5 Vérifier les registres GPIO {#95-verify-gpio-registers}

<!-- Source CN PDF p.39, block 282 -->

Si le domaine d'alimentation IO et la réinitialisation IO sont confirmés corrects, lisez/écrivez directement les registres GPIO avec io pour déterminer enfin si la configuration logicielle est responsable.

<!-- Source CN PDF p.39, block 283 -->

Vérifiez ces trois registres GPIO :

<!-- Source CN PDF p.39, block 284 -->

Registre de données de port : registre de sortie GPIO (bas/haut)

<!-- Source CN PDF p.39, block 285 -->

Registre de direction des données du port : registre de direction GPIO (entrée/sortie)

<!-- Source CN PDF p.39, block 286 -->

Registre de données du port externe : niveau réel du port externe GPIO (faible/élevé)

<!-- Source CN PDF p.39, block 287 -->

Par exemple, lorsque GPIO est configuré à un niveau élevé, si le registre de sortie est à 1 et le registre de direction à 1 mais que le niveau du port externe est à 0, la cause est très probablement matérielle : les circuits externes tirent le GPIO à un niveau bas.

<!-- Source CN PDF p.39, block 288 -->

## 10. FAQ {#10-faq}

<!-- Source CN PDF p.39, block 289 -->

### 10.1 Le niveau de sortie ne peut pas être contrôlé à la mise sous tension {#101-output-level-cannot-be-controlled-at-power-on}

<!-- Source CN PDF p.39, block 290 -->

Le logiciel ne peut pas contrôler le niveau immédiatement au démarrage. Sélectionnez un GPIO dont l'état matériel par défaut possède le pull-up ou le pull-down requis. En utilisant RK3399 gpio2c2 sans circuit externe comme exemple, confirmez l'état par défaut dans la feuille de données ou par le suffixe dans le nom de la broche schématique :

<!-- Source CN PDF p.39, block 291 -->

![Chiffre technique de la source chinoise, p.39](/docs/rockchip-gpio/assets/cn-p39-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.39.*

<!-- Source CN PDF p.40, block 292 -->

Pour un niveau élevé à la mise sous tension, sélectionnez une broche GPIO avec le suffixe -u ; pour un niveau bas, sélectionnez-en un avec -d.

<!-- Source CN PDF p.40, block 293 -->

Certaines broches ne sont pas GPIO par défaut. Vérifiez la valeur de réinitialisation du registre de multiplexage dans le TRM ; Les broches JTAG, par exemple, sont par défaut en mode JTAG.

<!-- Source CN PDF p.40, block 294 -->

### 10.2 Interruptions GPIO parasites {#102-spurious-gpio-interrupts}

<!-- Source CN PDF p.40, block 295 -->

Pour les interruptions de GPIO fallacieuses, activez le mode de déclenchement Schmitt en configurant le GPIO sous la forme de pcfg_pull_none_smt.

<!-- Source CN PDF p.40, block 296 -->

### 10.3 RV1103/RV1106 gpio3b0~gpio3c3 ne peut pas être contrôlé {#103-rv1103rv1106-gpio3b0gpio3c3-cannot-be-controlled}

<!-- Source CN PDF p.40, block 297 -->

RV1103/RV1106 gpio3b0~gpio3c3 sont spéciaux : le mode GPIO nécessite une configuration de registre supplémentaire, et ils ne peuvent être que des entrées. Les modes GPIO et MIPI pour ce groupe sont mutuellement exclusifs. Suivez ces étapes :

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

### 10.4 RV1108 gpio1a0~gpio1b1 ne peut pas être contrôlé {#104-rv1108-gpio1a0gpio1b1-cannot-be-controlled}

<!-- Source CN PDF p.40, block 300 -->

Le texte source se réfère ici à RV1108 gpio3b0~gpio3c3. Pour les configurer comme GPIO, définissez DPHY_LVDS_TTL en mode TTL comme suit:

<!-- Source CN PDF p.40, block 301 -->

```text
io -4 0x2022838C 0x00000004 #enable TTL mode，disable LVDS mode，disable mipi mode
io -4 0x202283AC 0x000000fd #disable Data Lane，disable Clock Lane
```

<!-- Source CN PDF p.40, block 302 -->

### 10.5 RK3588 gpio4d2 et gpio4d3 ne peuvent pas être contrôlés {#105-rk3588-gpio4d2-and-gpio4d3-cannot-be-controlled}

<!-- Source CN PDF p.40, block 303 -->

Pour RK3588, et pour d'autres plateformes comme RK3576 avec le même numéro, consultez force_jtag dans le manuel avant de sélectionner le mode GPIO:

<!-- Source CN PDF p.41, block 304 -->

![Chiffre technique tiré de la source chinoise, p.41](/docs/rockchip-gpio/assets/cn-p41-figure1.webp)

*Figure technique issue de la source chinoise, PDF p.41.*

`SYS_GRF_SOC_CON6` — Adresse : base opérationnelle + offset (`0x0318`).

| Peu | Attr. | Réinitialiser la valeur | Descriptif |
| --- | --- | --- | --- |
| 31:16 | WO | 0x0000 | write_enable : écrivez individuellement pour chacun des 16 bits inférieurs. 1'b0 : écrivez l'accès désactivé; 1'b1 : écrivez l'accès activé. |
| 15 | RW | 0x0 | pciephy_dtb_sel: sélection DTB PCIEPHY. 1'b0: sélectionnez sortie DTB PHY PCIE0 vers IO; 1'b1: sélectionnez sortie DTB PHY PCIE1 vers IO. |
| 14 | RW | 0x1 | force_jtag: activez le forçage de SDMMC IO en JTAG. Lorsque force_jtag est élevé, gpio4_d2_sel est 0x1, gpio4_d3_sel est 0x1, et SDMMC_DETECTN est inactif, basculez SDMMC IO en fonction du CPU JTAG. |

<!-- Source CN PDF p.41, block 305 -->

Effacer le bit force_jtag par défaut :

<!-- Source CN PDF p.41, block 306 -->

```text
io -4 0xFD58C318 0x40000000 #disable force_jtag
io -4 0xFD5F8098 0x0F000000 #iomux set to gpio
```

<!-- Source CN PDF p.41, block 307 -->

### 10.6 /sys/class/gpio est absent du SDK Android {#106-sysclassgpio-is-missing-from-the-android-sdk}

<!-- Source CN PDF p.41, block 308 -->

Dans device/rockchip/rk3588/BoardConfig.mk, définissez `BOARD_BUILD_GKI := false` et activez CONFIG_DEBUG_GPIO et CONFIG_GPIO_SYSFS dans la configuration du noyau.

<!-- Source CN PDF p.41, block 309 -->

### 10.7 Relecture incorrecte du niveau GPIO {#107-incorrect-gpio-level-readback}

<!-- Source CN PDF p.41, block 310 -->

1\. IOMUX est-il configuré en GPIO ?

<!-- Source CN PDF p.41, block 311 -->

2\. Le registre GPIO DDR est-il configuré pour l'entrée ?

<!-- Source CN PDF p.41, block 312 -->

3\. L'horloge GPIO est-elle activée ?

<!-- Source CN PDF p.41, block 313 -->

4\. GPIO a-t-il un pull-up interne/externe ?

<!-- Source CN PDF p.41, block 314 -->

5\. Lire GPIO_EXT_PORT pour vérifier le niveau GPIO. Ce registre reflète le niveau de broche réel, de sorte que IOMUX et DDR doivent être configurés correctement et les tractions ne doivent pas laisser un état d'impédance élevée.

<!-- Source CN PDF p.41, block 315 -->

### 10.8 Liaison d'une interruption GPIO à un cœur spécifique {#108-binding-a-gpio-interrupt-to-a-specific-core}

<!-- Source CN PDF p.41, block 316 -->

Les modifications suivantes du patch interrompent l'affinité en CPU2:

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

### 10.9 Latence de réponse aux interruptions GPIO {#109-gpio-interrupt-response-latency}

<!-- Source CN PDF p.42, block 320 -->

1\. Changer l'affinité d'interruption.

<!-- Source CN PDF p.42, block 321 -->

2\. CONFIG_HZ=1000 // Changer l'intervalle de tic

<!-- Source CN PDF p.42, block 322 -->

- Une valeur HZ élevée, telle que 1000 : une interruption du minuteur se produit tous les 1ms, et le planificateur a un délai d'au plus 1ms avant de répondre à une nouvelle tâche.
- Une valeur HZ faible, telle que 100 : une interruption se produit tous les 10ms et la latence du changement de tâche peut atteindre 10ms.

<!-- Source CN PDF p.42, block 323 -->

3\. Augmentez la fréquence du processeur.

<!-- Source CN PDF p.42, block 324 -->

4\. Appliquez un correctif en temps réel en suivant la documentation en `docs\Patches\Real-Time-Performance`.

{% endraw %}
