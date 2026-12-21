---
title: 'Thermique Rockchip: contrôle de température, alcoator de puissance et RK3576'
description: 'Thermique Rockchip: contrôle de température, alcoator de puissance et RK3576 — V1.2.0 / V1.1.1'
excerpt: 'Thermique Rockchip: contrôle de température, alcoator de puissance et RK3576'
translation_key: 145-rockchip-thermal
slug: 145-rockchip-thermal
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- Thermique
- RK3576
- RK3399
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Thermique Rockchip: contrôle de température, alcoator de puissance et RK3576

Quatre langues suivent le chinois V1.2.0 (19 pages), complété par des détails uniques en anglais V1.1.1 (21 pages). La source couvre des exemples non-RK3576 vers Linux4.4/4.19 et RK3576 vers Linux6.1; les ajouts chinois 3.2.2 et 3.3.2 sont conservés intégralement. Référence de la plate-forme ArmSoM: vérifier la conception du panneau/SoC, BSP, PMIC et le câblage et le refroidissement. Aucun support universel de la carte ou de la sécurité de ces seuils de température n'est confirmé. Le chinois utilise la figure d'architecture chinoise; EN/RU/DE utilise la figure anglaise originale. Tous les calculs sont des exemples de sources; aucun essai matériel n'a été effectué.

> Les problèmes de source retenus : le chemin chinois power_allocator. manque c, alors que l'anglais a power_allocator.c. L'exemple RK3576 indique toujours les carottes A53/A72; il indique le seuil=75 mais remplace 85−70, et 1353mW ne suit pas l'équation affichée. L'expression intermédiaire RK3399 t_scale nécessite également une réconciliation avec 778250. Les valeurs originales restent inchangées et ne doivent pas être utilisées directement pour la conception thermique du produit. La commande thermique de désactivation est conservée uniquement comme matériau de débogage de source, non recommandé pour un fonctionnement normal; aucune commande n'a été exécutée.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. Aperçu général {#1-overview}

Thermique est un modèle de cadre défini par les développeurs de noyaux qui prennent en charge le contrôle de la température du système selon le régulateur spécifique afin d'éviter la surchauffe du chipset. Le cadre thermique est constitué de régulateur, de cœur, de dispositif de refroidissement et de pilote de capteur. L'architecture du logiciel est la suivante:

![Architecture du logiciel thermique (original anglais)](/docs/rockchip-thermal/assets/en-p005-figure-01.webp)

Architecture du logiciel thermique (original anglais)

Le régulateur thermique décide si et jusqu'à quel point réduire la fréquence d'un dispositif de refroidissement. Les gouverneurs Linux4.4 listés par la source sont:

- power_allocator: Le contrôle PID attribue dynamiquement la puissance par température et la convertit en limites de fréquence.
- step_wise : réduit la fréquence en plusieurs étapes selon la température.
- partage équitable : priorise les appareils avec plus de niveaux de fréquence.
- userspace: Chinen dit aucune limite de fréquence; l'anglais ajoute qu'il ne fait que notifier l'espace utilisateur des événements thermiques.

Le cœur thermique absorbe les gouverneurs et les pilotes et définit leurs interfaces. Un capteur thermique acquiert la température, comme tsadc. Un dispositif de refroidissement thermique est une source de chaleur ou un dispositif de refroidissement, comme le processeur, le processeur ou le DDR.

## 2. Chemin du code {#2-code-path}

Code associé au gouverneur :

```text
drivers/thermal/power_allocator.    /* power allocator温控策略 */
drivers/thermal/step_wise.c         /* step wise温控策略 */
drivers/thermal/fair_share.c        /* fair share温控策略 */
drivers/thermal/user_space.c        /* userspace温控策略 */
```

Code du dispositif de refroidissement:

```text
drivers/thermal/devfreq_cooling.c
drivers/thermal/cpu_cooling.c
```

Code associé au noyau :

```text
drivers/thermal/thermal_core.c
```

Code associé au pilote :

```text
drivers/thermal/rockchip_thermal.c    /* 除了RK3368外的其他平台的tsadc驱动 */
drivers/thermal/rk3368_thermal.c      /* RK3368平台tsadc驱动 */
```

## 3. Méthode de configuration {#3-configuration-method}

### 3.1 Configuration de menuconfig {#31-menuconfig-configuration}

```text
<*> Generic Thermal sysfs driver  --->
    --- Generic Thermal sysfs driver
    [*]   APIs to parse thermal data out of device tree
    [*]   Enable writable trip points
        Default Thermal governor (power_allocator)  --->    /* default thermal
governor */
    [ ]   Fair-share thermal governor
    [ ]   Step_wise thermal governor                            /* step_wise
governor */
    [ ]   Bang Bang thermal governor
    [*]   User_space thermal governor                           /* user_space
governor */
    -*-   Power allocator thermal governor                      /*
power_allocator governor */
    [*]   generic cpu cooling support                           /* cooling device
*/
    [ ]   Generic clock cooling support
    [*]   Generic device cooling support                        /* cooling device
*/
    [ ]   Thermal emulation mode support
    < >   Temperature sensor driver for Freescale i.MX SoCs
    <*>   Rockchip thermal driver                               /* thermal sensor
driver */
    < >     rk_virtual thermal driver
    <*>     rk3368 thermal driver legacy                        /* thermal sensor
driver */
```

Il est capable de sélectionner le régulateur thermique par l'option de configuration "Default Thermal regower". Les développeurs peuvent le modifier en fonction des exigences réelles du produit.

### 3.2 Configuration de Tsadc {#32-tsadc-configuration}

#### 3.2.1 Configuration de l'exemple {#321-example-configuration}

Tsadc comme capteur thermique dans la commande thermique est utilisé pour acquérir la température. Habituellement, il faut faire la configuration en DTSI et DTS. Prenez RK3399 comme exemple, DTSI inclut ci-dessous la configuration:

```text
tsadc: tsadc@ff260000 {
    compatible = "rockchip,rk3399-tsadc";
    reg = <0x0 0xff260000 0x0 0x100>;                   /* 寄存器基地址和寄存器地址总
⻓度 */
    interrupts = <GIC_SPI 97 IRQ_TYPE_LEVEL_HIGH 0>;    /* 中断号及中断触发方式 */
    assigned-clocks = <&cru SCLK_TSADC>;                /* 工作时钟,750KHz */
    assigned-clock-rates = <750000>;
    clocks = <&cru SCLK_TSADC>, <&cru PCLK_TSADC>;      /* 工作时钟和配置时钟 */
    clock-names = "tsadc", "apb_pclk";
    resets = <&cru SRST_TSADC>;                         /* 复位信号 */
    reset-names = "tsadc-apb";
    rockchip,grf = <&grf>;                              /* 引用grf模块,部分平台需要
*/
    rockchip,hw-tshut-temp = <120000>;                  /* 过温重启阈值,120摄氏度 */
    /* tsadc输出引脚配置,支持两种模式:gpio和otpout */
    pinctrl-names = "gpio", "otpout";
    pinctrl-0 = <&otp_gpio>;
    pinctrl-1 = <&otp_out>;
    /*
     * thermal sensor标识,表示tsadc可以作为一个thermal sensor,
     * 并指定了引用tsadc节点的时候需要带几个参数。
     * 如果SoC里面只有一个tsadc,可以设置为0,超过一个必须设置为1。
     */
    #thermal-sensor-cells = <1>;
    status = "disabled";
};

/* IO口配置 */
pinctrl: pinctrl {
    ...
    tsadc {
        /* 配置为gpio模式 */
        otp_gpio: otp-gpio {
            rockchip,pins = <1 6 RK_FUNC_GPIO &pcfg_pull_none>;
        };
        /* 配置为over temperature protection模式 */
        otp_out: otp-out {
            rockchip,pins = <1 6 RK_FUNC_1 &pcfg_pull_none>;
        };
    };
    ....
}
```

La configuration DTS est principalement utilisée pour sélectionner la réinitialisation CRU ou GPIO, la réinitialisation basse tension ou la réinitialisation haute tension. Il faut faire attention à cela, si vous voulez configurer comme GPIO réinitialisation, le matériel doit connecter la broche de sortie tsadc à la broche de réinitialisation PMIC, sinon elle ne peut être configurée que comme la réinitialisation CRU.

```text
&tsadc {
    rockchip,hw-tshut-mode = <1>;        /* tshut mode 0:CRU 1:GPIO */
    rockchip,hw-tshut-polarity = <1>;    /* tshut polarity 0:LOW 1:HIGH */
    status = "okay";
};
```

Se référer à `Documentation/devicetree/bindings/thermal/rockchip-thermal.txt`.

#### 3.2.2 RK3576 {#322-rk3576}

```text
tsadc: tsadc@2ae70000 {
    compatible = "rockchip,rk3576-tsadc";
    reg = <0x0 0x2ae70000 0x0 0x400>;                   /* 寄存器基地址和寄存器地址总
⻓度 */
    interrupts = <GIC_SPI 123 IRQ_TYPE_LEVEL_HIGH>;     /* 中断号及中断触发方式 */
    clocks = <&cru CLK_TSADC>, <&cru PCLK_TSADC>;       /* 工作时钟和配置时钟 */
    clock-names = "tsadc", "apb_pclk";
    assigned-clocks = <&cru CLK_TSADC>;                 /* 工作时钟,2MHz */
    assigned-clock-rates = <2000000>;
    resets = <&cru SRST_TSADC>, <&cru SRST_P_TSADC>;    /* 复位信号 */
    reset-names = "tsadc", "tsadc-apb";
    #thermal-sensor-cells = <1>;
    rockchip,hw-tshut-temp = <120000>;                  /* 过温重启阈值,120摄氏度 */
    rockchip,hw-tshut-mode = <0>;                       /* tshut mode 0:CRU
1:GPIO */
    rockchip,hw-tshut-polarity = <0>;                   /* tshut polarity 0:LOW
1:HIGH */
    status = "disabled";
};
```

Lorsque le mode rockchip,hw-tshut-mode est CRU, les noms pinctrl, pinctrl-0 et pinctrl-1 sont inutiles; la source recommande CRU. Le mode GPIO nécessite les trois propriétés suivantes :

```text
tsadc: tsadc@2ae70000 {
    ...
    rockchip,hw-tshut-polarity = <1>;    /* tshut polarity 0:LOW 1:HIGH */
    pinctrl-names = "gpio", "otpout";
    pinctrl-0 = <&otp_gpio>;
    pinctrl-1 = <&tsadc_ctrl_pins>;
    status = "disabled";
};
/* rk3576-pinctrl.dtsi中需要有otp_gpio和tsadc_ctrl_pins */
&pinctrl {
    ...
    tsadc_ctrl {
        /omit-if-no-ref/
        otp_gpio: otp-gpio {
            rockchip,pins = <0 RK_PA1 RK_FUNC_GPIO &pcfg_pull_none>;
        };
        /omit-if-no-ref/
        tsadc_ctrl_pins: tsadc_ctrl-pins {
            rockchip,pins =
                /* tsadc_ctrl_org */
                <0 RK_PA1 10 &pcfg_pull_none>;
        };
    };
    ....
}
```

### 3.3 Configuration du gouverneur de l'algorithme de puissance {#33-power-allocator-governor-configuration}

Le régulateur thermique de puissance de l'allocateur introduit le contrôle PID (Proportion-Intégral-Differential) pour répartir dynamiquement la puissance des dispositifs de refroidissement en fonction de la température du courant. Lorsque la température est basse, la puissance allocatable est relativement grande, c'est-à-dire que la fréquence de fonctionnement est élevée. À mesure que la température augmente, la puissance allocatable diminue progressivement et la fréquence de fonctionnement diminue progressivement, de manière à limiter la fréquence en fonction de la température.

#### 3.3.1 Configuration de l'exemple {#331-example-configuration}

#### 3.3.1.1 Configuration du processeur {#3311-cpu-configuration}

Le processeur comme dispositif de refroidissement dans le contrôle thermique doit inclure les attributs "#refroidissement-cellules", "coefficient de puissance dynamique" dans le nœud. Prenez RK3399 comme exemple:

```text
cpu_l0: cpu@0 {
    device_type = "cpu";
    compatible = "arm,cortex-a53", "arm,armv8";
    reg = <0x0 0x0>;
    enable-method = "psci";
    #cooling-cells = <2>;                 /* cooling device标识,表示该设备可以作为一
个cooling device */
    clocks = <&cru ARMCLKL>;
    cpu-idle-states = <&CPU_SLEEP &CLUSTER_SLEEP>;
    dynamic-power-coefficient = <100>;    /* 动态功耗常数C,动态功耗公式为Pdyn=C*V^2*F
*/
};
...
cpu_b0: cpu@100 {
    device_type = "cpu";
    compatible = "arm,cortex-a72", "arm,armv8";
    reg = <0x0 0x100>;
    enable-method = "psci";
    #cooling-cells = <2>;                 /* cooling device标识,表示该设备可以作为一
个cooling device */
    clocks = <&cru ARMCLKB>;
    cpu-idle-states = <&CPU_SLEEP &CLUSTER_SLEEP>;
    dynamic-power-coefficient = <436>;    /* 用于计算动态功耗的参数 */
};
```

#### 3.3.1.2 Configuration du GPU {#3312-gpu-configuration}

Le GPU comme dispositif de refroidissement dans le contrôle thermique doit inclure l'attribut "#cooling-cells" dans le nœud et le sous-noeud power_model. Prenez RK3399 comme exemple :

```text
gpu: gpu@ff9a0000 {
    compatible = "arm,malit860",
    "arm,malit86x",
    "arm,malit8xx",
    "arm,mali-midgard";

    reg = <0x0 0xff9a0000 0x0 0x10000>;

    interrupts = <GIC_SPI 19 IRQ_TYPE_LEVEL_HIGH 0>,
    <GIC_SPI 20 IRQ_TYPE_LEVEL_HIGH 0>,
    <GIC_SPI 21 IRQ_TYPE_LEVEL_HIGH 0>;
    interrupt-names = "GPU", "JOB", "MMU";

    clocks = <&cru ACLK_GPU>;
    clock-names = "clk_mali";
    #cooling-cells = <2>;                     /* cooling device标识,表示该设备可以作
为一个cooling device */
    power-domains = <&power RK3399_PD_GPU>;
    power-off-delay-ms = <200>;
    status = "disabled";

    gpu_power_model: power_model {
        compatible = "arm,mali-simple-power-model";
        static-coefficient = <411000>;    /* 用于计算静态功耗的参数 */
        dynamic-coefficient = <733>;      /* 用于计算动态功耗的参数 */
        ts = <32000 4700 (-80) 2>;        /* 用于计算静态功耗的参数 */
        thermal-zone = "gpu-thermal";     /* 从gpu-thermal获取温度,用于计算静态功耗
*/
    };
};
```

#### 3.3.1.3 Configuration de la zone thermique {#3313-thermal-zone-configuration}

Le nœud de zone thermique est principalement utilisé pour configurer les paramètres connexes du régulateur thermique et générer l'interface de mode utilisateur correspondante. Prenez RK3399 comme exemple:

```text
thermal_zones: thermal-zones {
    /* 一个节点对应一个thermal zone,并包含温控策略相关参数 */
    soc_thermal: soc-thermal {
        /* 温度高于trip-point-0指定的值,每隔20ms获取一次温度 */
        polling-delay-passive = <20>; /* milliseconds */
        /* 温度低于trip-point-0指定的值,每隔1000ms获取一次温度 */
        polling-delay = <1000>; /* milliseconds */
        /* 温度等于trip-point-1指定的值时,系统分配给cooling device的能量 */
        sustainable-power = <1000>; /* milliwatts */
        /* 当前thermal zone通过tsadc0获取温度 */
        thermal-sensors = <&tsadc 0>;

        /* trips包含不同温度阈值,不同的温控策略,配置不一定相同 */
        trips {
            /*
             * 温控阈值,超过该值温控策略开始工作,但不一定⻢上限制频率,
             * power小到一定程度才开始限制频率
             */
            threshold: trip-point-0 {
                /* 超过70摄氏度,温控策略开始工作,并且70摄氏度也是tsadc触发中断的一个阈值
*/
                temperature = <70000>; /* millicelsius */
                /* 温度低于temperature-hysteresis时触发中断,当前未实现,但是框架要求必须
填 */
                hysteresis = <2000>; /* millicelsius */
                type = "passive"; /* 表示超过该温度值时,使用polling-delay-passive */
            };
            /* 温控目标温度,期望通过降频使得芯片不超过该值 */
            target: trip-point-1 {
                /* 期望通过降频使得芯片不超过85摄氏度,并且85摄氏度也是tsadc触发中断的一个阈
值 */
                temperature = <85000>; /* millicelsius */
                /* 温度低于temperature-hysteresis时触发中断,当前未实现,但是框架要求必须
填 */
                hysteresis = <2000>; /* millicelsius */
                type = "passive"; /* 表示超过该温度值时,使用polling-delay-passive */
            };
            /* 过温保护阈值,如果降频后温度仍然上升,那么超过该值后,让系统重启 */
            soc_crit: soc-crit {
                /* 超过115摄氏度重启,并且115摄氏度也是tsadc触发中断的一个阈值  */
                temperature = <115000>; /* millicelsius */
                /* 温度低于temperature-hysteresis时触发中断,当前未实现,但是框架要求必须
填 */
                hysteresis = <2000>; /* millicelsius */
                type = "critical"; /* 表示超过该温度值时,重启 */
            };
        };

        /* cooling device配置节点,每个子节点代表一个cooling device */
        cooling-maps {
            map0 {
                /*
                 * 表示在target trip下,该cooling device才起作用,
                 * 对于power allocater策略必须填target
                 */
                trip = <&target>;
                /* A53做为cooloing device, THERMAL_NO_LIMIT不起作用,但必须填 */
                cooling-device =
                    <&cpu_l0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <4096>; /* 计算功耗时乘以4096/1024倍,用于调整降频顺序和
尺度 */
            };
            map1 {
                /*
                 * 表示在target trip下,该cooling device才起作用,
                 * 对于power allocater策略必须填target
                 */
                trip = <&target>;
                /* A72做为cooloing device, THERMAL_NO_LIMIT不起作用,但必须填 */
                cooling-device =
                    <&cpu_b0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <1024>;/* 计算功耗时乘以1024/1024倍,用于调整降频顺序和尺
度 */
            };
            map2 {
                /*
                 * 表示在target trip下,该cooling device才起作用,
                 * 对于power allocater策略必须填target
                 */
                trip = <&target>;
                /* GPU做为cooloing device, THERMAL_NO_LIMIT不起作用,但必须填 */
                cooling-device =
                    <&gpu THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <4096>;/* 计算功耗时乘以4096/1024倍,用于调整降频顺序和尺
度 */
            };
        };
    };
    /* 一个节点对应一个thermal zone,并包含温控策略相关参数,当前thermal zone只用于获取温度
*/
    gpu_thermal: gpu-thermal {
        /* 包含温控策略配置的情况下才起作用,架要求必须填 */
        polling-delay-passive = <100>; /* milliseconds */
        /* 每隔1000ms获取一次温度 */
        polling-delay = <1000>; /* milliseconds */

        /* 当前thermal zone通过tsadc1获取温度 */
        thermal-sensors = <&tsadc 1>;
    };
};
```

Voir `Documentation/devicetree/bindings/thermal/thermal.txt` et `Documentation/thermal/power_allocator.txt`.

#### 3.3.1.4 Réglage des paramètres thermiques {#3314-thermal-parameter-adjustment}

Certains paramètres sont liés au chipset et ne doivent généralement pas changer. Certains paramètres doivent être ajustés en fonction des exigences réelles du produit. Généralement, vous pouvez faire comme suit:

1. Confirmez la température cible. Supposons que nous voulons que le contrôle thermique commence à fonctionner lorsque la température est de plus de 70 degrés (acquiert la température plus fréquemment), la température la plus élevée ne doit pas dépasser 85 degrés, et redémarrer le système lorsque plus de 115 degrés. Ensuite, nous pouvons faire ci-dessous la configuration:

```text
thermal_zones: thermal-zones {
    soc_thermal: soc-thermal {
        ....
        trips {
            threshold: trip-point-0 {
                /*
                 * 70度以上温控开始工作,缩短了获取温度的是时间间隔,但不一定⻢上降频,
                 * 还跟sustainable-power有关
                 */
                temperature = <70000>; /* millicelsius */
                hysteresis = <2000>; /* millicelsius */
                type = "passive";
            };
            target: trip-point-1 {
                /* 期望最高温度不超过85度 */
                temperature = <85000>; /* millicelsius */
                hysteresis = <2000>; /* millicelsius */
                type = "passive";
            };
            soc_crit: soc-crit {
                /* 超过115度系统重启 */
                temperature = <115000>; /* millicelsius */
                hysteresis = <2000>; /* millicelsius */
                type = "critical";
            };
        };
    ...
    }
};
```

2. Confirmez le dispositif de refroidissement. Prenons RK3399 comme exemple, certains produits doivent utiliser CPU et GPU, nous pouvons faire ci-dessous la configuration:

```text
thermal_zones: thermal-zones {
    soc_thermal: soc-thermal {
        ...
        /* A53、A72、GPU三个模块都作为cooling device,可通过降频降温 */
        cooling-maps {
            map0 {
                trip = <&target>;
                cooling-device =
                    <&cpu_l0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <4096>;
            };
            map1 {
                trip = <&target>;
                cooling-device =
                    <&cpu_b0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <1024>;
            };
            map2 {
                trip = <&target>;
                cooling-device =
                    <&gpu THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <4096>;
            };
        };
    ...
    };
};
```

Certains produits utilisent uniquement CPU, nous pouvons le faire ci-dessous configuration:

```text
thermal_zones: thermal-zones {
    soc_thermal: soc-thermal {
        ...
        /* 只有A53、A72两个模块作为cooling device,可通过降频降温 */
        cooling-maps {
            map0 {
                trip = <&target>;
                cooling-device =
                    <&cpu_l0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <4096>;
            };
            map1 {
                trip = <&target>;
                cooling-device =
                    <&cpu_b0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <1024>;
            };
        };
    ...
    };
};
```

3. Régler la puissance durable. La plage de 70 degrés à 85 degrés fixée à l'étape (1) signifie que le système fournira une puissance relativement grande avec 70 degrés, lorsque la température augmente, la puissance diminue progressivement, lorsque la puissance diminue dans une certaine mesure, il commencera à diminuer la fréquence, si la température continue à augmenter, la puissance continue à diminuer, et la fréquence continue également à diminuer. Ainsi, il raccourcit seulement l'intervalle de temps pour acquérir la température lorsque plus de 70 degrés, pas certainement diminuer la fréquence, vous pouvez changer la valeur durable pour ajuster le temps pour diminuer la fréquence. Supposons que lorsque la stratégie de commande thermique commence à fonctionner à plus de 70 degrés, c'est-à-dire pour raccourcir l'intervalle de temps pour acquérir la température, commence à limiter la fréquence lorsque 75 degrés (ce réglage peut réduire la fluctuation de fréquence au début de la commande thermique), ne dépassant pas 85 degrés au maximum. Ensuite, nous pouvons définir la valeur de puissance avec 75 degrés égale à la somme de la consommation maximale de tous les dispositifs de refroidissement, puis diminuer progressivement pour déboguer, jusqu'à ce qu'il réponde à notre exigence. La consommation d'énergie contient une consommation d'énergie statique et dynamique. Les formules de compensation sont les suivantes:

Puissance statique: a, b, c, d et C sont des constantes DTSI, normalement laissées à défaut; T est la tension de température et V, ajustée pour les conditions réelles. Puissance dynamique : C est une constante DTSI laissée à sa position par défaut, V est tension et fréquence F, choisie pour les conditions réelles. Les formules et commentaires originaux suivent.

```text
静态功耗公式:
    /* a、b、c、d、C是常量,在DTSI中配置,保持默认值即可,T是温度,V是电压,需要根据实际情况调
整 */
    t_scale = (a * T^3) + (b * T^2) + (c * T) + d
    v_scale = V^3
    P(s)= C * T_scale * V_scale
动态功耗公式:
    /* C是常量,在DTSI中配置,保持默认值即可,V是电压,F是频率,需要根据实际情况调整 */
    P(d)= C * V^2 * F
```

Prenons comme exemple RK3399, en supposant que les fréquences maximales utilisées sont toutes des fréquences A53, A72 et GPU et doivent être limitées, que les fréquences maximales effectivement utilisées sont 1416MHz(1125mV), 1800MHz(1200mV) et 800MHz(1100mV), puis nous pouvons calculer la consommation d'énergie comme suit:

La puissance dynamique A53 utilise le coefficient de puissance dynamique C=100, V=1125mV, F=1416MHz et quatre cœurs. A72 utilise C=436, V=1200mV, F=1800MHz et deux carottes. La puissance dynamique du GPU utilise le coefficient de dynamique C=733, V=1100mV et F=800MHz. La puissance statique du GPU utilise le coefficient statique = 411000 et ts = <32000 4700 -80 2> : C=411000, a=2, b=-80, c=4700, d=32000, T=75000mC au début du throttling, V=1100mV. La source inclut la puissance statique uniquement pour GPU. Ce sont des exemples de calcul; il suggère d'utiliser une table Excel pour faciliter les choses.

```text
A53 动态功耗:C = 100(dynamic-power-coefficient配置为100),V = 1125mV,F = 1416MHz,
四核
    P_d_a53 = 100 * 1125 * 1125 * 1416 * 4 / 1000000000 = 716 mW

A72 动态功耗:C = 436(dynamic-power-coefficient配置为436),V = 1200mV,F = 1800MHz,
双核
    P_d_a72 = 436 * 1200 * 1200 * 1800 * 2 / 1000000000 = 2260 mW

GPU 动态功耗:C = 733(dynamic-coefficient配置为733),V = 1100mV,F = 800MHz
    P_d_gpu = 733 * 1100 * 1100 * 800 / 1000000000 = 709 mW

GPU 静态功耗:DTSI中static-coefficient配置为411000,ts配置为32000 4700 -80 2,则C =
411000,
a = 2,b = -80,c = 4700,d = 32000,温度为开始降频的温度值T = 75000mC,V = 1100mV
    t_scale = ( 2 * 75000 * 75000 * 75000 / 1000000 ) + ( -80 * 75000 * 75000 /
1000) +
    ( 4700 * 75000 ) + 32000 * 1000 =  778250
    v_scale = 1100 * 1100 * 1100 / 1000000 = 1331
    P_s_gpu = 411000 * 778250 / 1000000 * 1331 / 1000000 = 425mW

    P_max = P_d_a53 + P_d_a72 + P_d_gpu + P_s_gpu = 4110mW

    注意:当前只有GPU有计算静态功耗;当前只是列出计算方法,实际上通过exel表格计算比较方便;
```

Nous nous attendons à diminuer la fréquence de plus de 75 degrés, afin de pouvoir régler la puissance avec 75 degrés comme la plus grande puissance, puis calculer à travers la formule ci-dessous pour obtenir la valeur durable:

```text
sustainable + 2 * sustainable / (target- threshold) * (target- 75) = P_75
sustainable + 2 * sustainable / (85 - 70) * (85 - 75) = 4110
sustainable = 1761mW
```

D'abord définissez la puissance durable comme 1761 dans DTSI, testez en fait les différents scénarios tels que Antutu, Geekbench et ainsi de suite, capturez les données de trace, analysez le changement de fréquence et de température, ou utilisez l'outil lisa pour dessiner l'image pour analyser, voir si la correspondance avec l'attente ou, si elle ne correspond pas à l'attente, diminuez la valeur, continuez le débogage, jusqu'à ce qu'elle réponde à l'attente.

4. Ajustement de la contribution. Régler la contribution correspondante du dispositif de refroidissement peut ajuster la séquence et l'étendue tout en diminuant la fréquence, même si elle n'est pas configurée, il sera également réglé comme 1024. Si dans un environnement à haute température, A53 et A72 sont en marche avec pleine charge, il est plus facile de diminuer la fréquence de A53, si maintenant vous voulez diminuer la fréquence de A72 avec priorité, vous pouvez augmenter la contribution de A53, par exemple:

```text
thermal_zones: thermal-zones {
    soc_thermal: soc-thermal {
        ...
        cooling-maps {
            map0 {
                trip = <&target>;
                cooling-device =
                    <&cpu_l0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <4096>; /* 从默认值1024,改为4096 */
            };
            map1 {
                trip = <&target>;
                cooling-device =
                    <&cpu_b0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
                contribution = <1024>;
            };
        };
    ...
    };
};
```

5. Acquérir des données de trace à analyser. Premièrement, il faut activer les configurations de trace dans menuconfig.

```text
Kernel hacking  --->
    [*] Tracers  --->
        --- Tracers
        [ ]   Kernel Function Tracer
        [ ]   Enable trace events for preempt and irq disable/enable
        [ ]   Interrupts-off Latency Tracer
        [ ]   Preemption-off Latency Tracer
        [ ]   Scheduling Latency Tracer
        [*]   Trace process context switches and events
        [ ]   Trace syscalls
        [ ]   Create a snapshot trace buffer
        Branch Profiling (No branch profiling)  --->
        [ ]   Trace max stack
        [ ]   Support for tracing block IO actions
        [ ]   Add tracepoint that benchmarks tracepoints
        < >   Ring buffer benchmark stress tester
        [ ]   Ring buffer startup self test
        [ ]   Show enum mappings for trace events
        [*]   Trace gpio events
```

Méthode 1: capture du log à travers trace-cmd, il y a trace-cmd dans le paquet outil lisa, se référer aux documents liés lisa pour l'installation de lisa environnement. Poussez le trace-cmd sur la carte cible par adb, puis obtenez le log lié au contrôle thermique à travers les commandes ci-dessous:

```text
/* -b指定缓存的大小,单位是Kb,不同的平台DDR容量不一样,可能需要调整 */
trace-cmd record -e thermal -e thermal_power_allocator -b 102400
```

Ctrl+C peut arrêter l'enregistrement du journal, générer le fichier trace.dat dans le répertoire courant, transformer le format par la commande ci-dessous:

```text
trace-cmd report trace.dat > trace.txt
```

Ensuite, utilisez adb pour tirer le fichier sur PC, directement ouvert pour analyser ou utiliser l'outil lisa pour analyser. Ou vous pouvez tirer le fichier trace.dat sur PC, et utiliser trace-cmd pour le convertir en trace.txt dans PC. Méthode 2: S'il n'y a pas d'outil de trace-cmd, la commande d'utilisation peut également acquérir le log lié au contrôle thermique. Activer la trace liée au contrôle thermique :

```text
echo 1 > /sys/kernel/debug/tracing/events/thermal/enable
echo 1 > /sys/kernel/debug/tracing/events/thermal_power_allocator/enable
echo 1 > /sys/kernel/debug/tracing/tracing_on
```

Imprimez directement les données de trace, et enregistrez comme un fichier :

```text
cat /sys/kernel/debug/tracing/trace
```

Ou retirez directement le fichier via adb:

```text
/* 获取数据后,可以直接打开trace.txt进行分析,或者使用lisa工具分析 */
adb pull /sys/kernel/debug/tracing/trace ./trace.txt
```

Autres opérations:

```text
echo 0 > /sys/kernel/debug/tracing/tracing_on  /* 暂停抓取数据 */
echo 0 > /sys/kernel/debug/tracing/trace       /* 清空之前的数据 */
```

#### 3.3.2 RK3576 {#332-rk3576}

Configurer le processeur comme dans l'exemple; son coefficient de puissance dynamique est normalement inchangé. Le GPU ne calcule pas la puissance statique et n'a pas besoin de sous-noeud power_model ; configurez-le comme un CPU :

```text
gpu: gpu@27800000 {
    ...
    #cooling-cells = <2>;                  /* cooling device标识,表示该设备可以作为一
个cooling device */
    dynamic-power-coefficient = <1625>;    /* 用于计算动态功耗的参数 */
    status = "disabled";
};
```

Utilisez l'exemple de configuration de la zone thermique et de réglage des paramètres. Pour une puissance durable, les fréquences/tensions maximales des petites carottes, des grosses carottes et du GPU sont 2208MHz/950mV, 2304MHz/950mV et 950MHz/850mV:

Puissance dynamique: C est la constante DTSI, normalement inchangée; V est la tension et la fréquence F, sélectionnées pour la situation réelle.

```text
动态功耗公式:
    /* C是常量,在DTSI中配置,保持默认值即可,V是电压,F是频率,需要根据实际情况调整 */
    P(d)= C * V^2 * F
```

La source étiquette le premier cluster A53 : dynamique-puissance-coefficient C=120, V=950mV, F=2208MHz, quatre carottes. Elle marque le second A72 : C=320, V=950mV, F=2304MHz, quatre carottes. GPU : C=1625, V=850mV, F=950MHz. La source ne présente que la méthode de calcul et suggère une table Excel; les étiquettes de base restent non corrigées en attendant la vérification.

```text
A53 动态功耗:C = 120(dynamic-power-coefficient配置为120),V = 950mV,F = 2208MHz,四
核
    P_d_a53 = 120 * 950 * 950 * 2208 * 4 / 1000000000 = 957 mW

A72 动态功耗:C = 320,V = 950mV,F = 2304MHz,四核
    P_d_a72 = 320 * 950 * 950 * 2304 * 4 / 1000000000 = 2662 mW

GPU 动态功耗:C = 1625,V = 850mV,F = 950MHz
    P_d_gpu = 1625 * 850 * 850 * 950 / 1000000000 = 1115 mW

    P_max = P_d_a53 + P_d_a72 + P_d_gpu = 4734mW

    注意:当前只是列出计算方法,实际上通过exel表格计算比较方便;
```

Si le contrôle doit commencer au-dessus de 75°C avec un échantillonnage plus fréquent, le grottling devrait commencer après 77°C et la température ne devrait pas dépasser 85°C, fixer le seuil=75 et la cible=85. Réglez la puissance à 77°C égale à la puissance maximale, puis calculez la durabilité en utilisant les équations originales suivantes:

```text
sustainable + 2 * sustainable / (target- threshold) * (target- 77) = P_max
sustainable + 2 * sustainable / (85 - 70) * (85 - 77) = 4734
sustainable = 1353mW
```

Initialement défini la puissance durable=1353 dans DTSI. Test Antutu, Geekbench et d'autres scénarios, capture des traces et analyse de fréquence/température directement ou avec les placettes de lisa. Si les résultats diffèrent des attentes, ajuster la valeur et répéter.

## 4. Introduction de l'interface utilisateur {#4-user-interface-introduction}

L'interface utilisateur est dans le répertoire de /sys/class/thermal/, et le contenu détaillé correspond à la configuration du nœud de zone thermique en DTSI. Certaines plateformes n'ont qu'un seul nœud sous le noeud de zone thermique, il n'y a donc que le sous-dossier thermal_zone0 sous le répertoire /sys/class/thermal/. Certaines plateformes ont deux sous-nœuds, et il y aura en conséquence des sous-dossiers thermal_zone0 et thermal_zone1 sous le répertoire /sys/class/thermal/. Grâce à l'interface en mode utilisateur, il est capable de changer la stratégie de commande thermique, de vérifier la température actuelle et ainsi de suite. Prenons comme exemple RK3399 le répertoire /sys/class/thermal/thermal_zone0/ comprend les informations couramment utilisées ci-dessous:

Descriptions des champs : `temp` est la température courante ; `available_policies` liste les régulateurs supportés et `policy` sélectionne la température courante. `sustainable_power` est la puissance correspondant à la température maximale souhaitée. `integral_cutoff` contrôle le terme intégral PID : la température courante moins la température maximale souhaitée doit être inférieure à `integral_cutoff`. `k_d` et `k_i` sont les paramètres D et I; `k_po` et `k_pu` sont des paramètres P. Avec `mode=enabled`, les valeurs périodiques de température déterminent si le throttling est nécessaire; `disabled` éteint cette fonction. `type` identifie la zone thermique. Les champs `trip_point_0_*`, `trip_point_1_*` et `trip_point_2_*` correspondent aux seuils configurés dans `trips`. Les états des dispositifs de refroidissement correspondent à `cooling-maps`: `cdev0` représente un dispositif de refroidissement, et certaines plates-formes exposent également `cdev1`, `cdev2`, etc. Son `cur_state` est le niveau de fréquence actuel, `max_state` est le nombre maximal de niveaux décrit par la source, et `type` est le type d'appareil. `cdev0_weight` est le facteur appliqué lors du calcul de la puissance de l'appareil de refroidissement. La liste des champs d'origine et les commentaires sont conservés ci-dessous.

```text
temp                                /* 当前温度 */
available_policies                  /* 支持的温控策略 */
policy                              /* 当前使用的温控策略 */
sustainable_power                   /* 期望的最高温度下对应的power值 */
integral_cutoff                     /* PID算法中I的触发条件:当前温度-期望的最高温度
<integral_cutoff */
k_d                                 /* PID算法中计算D的时候用的参数 */
k_i                                 /* PID算法中计算I的时候用的参数 */
k_po                                /* PID算法中计算P的时候用的参数 */
k_pu                                /* PID算法中计算P的时候用的参数 */
mode                                /* enabled:自带定时获取温度,判断是否需要降频。
disabled关闭该功能 */
type                                /* 当前thermal zone的类型 */
/* 不同的温度阈值,对应trips节点的配置 */
trip_point_0_hyst
trip_point_0_temp
trip_point_0_type
trip_point_1_hyst
trip_point_1_temp
trip_point_1_type
trip_point_2_hyst
trip_point_2_temp
trip_point_2_type
/* 不同cooling devic的状态,对应cooling-maps节点的配置 */
cdev0                               /* 代表一个cooling devic,有的平台还有cdev1、
cdev2等 */
    cur_state                   /* 该cooling device当前频率的档位 */
    max_state                   /* 该cooling device最多有几个档位 */
    type                        /* 该cooling device的类型 */
cdev0_weight                        /* 该cooling devic在计算power时扩大的倍数 */
```

Se référer à `Documentation/thermal/sysfs-api.txt`.

## 5. Questions communes {#5-common-issues}

### 5.1 Désactiver le contrôle thermique {#51-disable-thermal-control}

Méthode 1: définissez le régulateur thermique par défaut comme user_space dans menuconfig.

```text
<*> Generic Thermal sysfs driver  --->
    --- Generic Thermal sysfs driver
    [*]   APIs to parse thermal data out of device tree
    [*]   Enable writable trip points
        Default Thermal governor (user_space)  --->  /* power_allocator改为
user_space */
```

Méthode 2: Utilisez la commande pour désactiver le contrôle thermique après le démarrage. Premièrement, changez le régulateur thermique en user_space, c'est-à-dire changez le nœud de la politique dans l'interface utilisateur en user_space; ou définissez le mode comme désactivé; puis supprimez la limitation de fréquence, c'est-à-dire définissez cur_state de tous les cdev dans l'interface utilisateur comme 0. Prenez RK3399 comme exemple, passez le gouverneur à user_space:

```text
echo user_space > /sys/class/thermal/thermal_zone0/policy
```

Ou définissez le mode comme désactivé:

```text
echo disabled > /sys/class/thermal/thermal_zone0/mode
```

Supprimer la limitation de fréquence:

```text
/* 具体有多少个cdev,根据实际情况修改 */
echo 0 > /sys/class/thermal/thermal_zone0/cdev0/cur_state
echo 0 > /sys/class/thermal/thermal_zone0/cdev1/cur_state
echo 0 > /sys/class/thermal/thermal_zone0/cdev2/cur_state
```

### 5.2 Acquérir la température actuelle {#52-acquire-current-temperature}

Il suffit de regarder le nœud temp dans le répertoire de thermal_zone0 ou thermal_zone1. Prenez RK3399 comme exemple, entrée sous la commande dans la console de débogage pour acquérir la température CPU:

```text
cat /sys/class/thermal/thermal_zone0/temp
```

Entrée sous la commande de débogage console pour acquérir la température GPU:

```text
cat /sys/class/thermal/thermal_zone1/temp
```

{% endraw %}
