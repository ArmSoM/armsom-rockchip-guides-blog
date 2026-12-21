---
title: Rockchip熱:温度制御、電力アロケータおよびRK3576
description: Rockchip熱:温度制御、電力アロケータおよびRK3576 — V1.2.0/V1.1.1
excerpt: Rockchip熱:温度制御、電力アロケータおよびRK3576
translation_key: 145-rockchip-thermal
slug: 145-rockchip-thermal
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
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
- サーマル
- RK3576
- RK3399
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip熱:温度制御、電力アロケータおよびRK3576

中国語のV1.2.0(19ページ)を追記した4つの言語は、ユニークな英語V1.1.1(21ページ)の詳細を補完しました。 ソースは、Linux4.4/4.19とRK3576からLinux6.1までの非RK3576の例をスコープ化します。中国の追加 3.2.2と3.3.2は完全に保持されます。 ArmSoMプラットフォーム参照:ボード/ SoC、BSP、PMIC配線および冷却設計を確認します。 万能の板支持や、温度閾値の安全が確認されていない。 中国語は中国建築図を使用しています。EN/RU/DEはオリジナルの英語図を使用します。 計算はソース例で、ハードウェアテストは行いません。

> ソースの問題は保持:中国パスpower_allocator。 英語がpower_allocator.cを持っている間、Cを欠いています。 RK3576 は、コア A53/A72 をラベル付けします。 threshold=75 を記述しますが、85−70 を置換し、 1353mW は表示された式に従わない。 RK3399 t_scaleの中間表現はまた778250とのreconciliationを要求します。 オリジナルは変更されず、製品熱設計に直接使用してはならない。 熱制御を無効にすることは、通常の動作に推奨されるだけでなく、ソースのデバッグ材料として保存されます。 コマンドは実行されません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . プロフィール {#1-overview}

カーネル開発者が、チップセットを過熱防止するために、特定の知事に従ってシステム温度を制御するためのフレームワークモデルです。 熱フレームワークは知事、中心、冷却装置およびセンサーのドライバーから成っています。 ソフトウェアアーキテクチャは以下です。

![サーマルソフトウェアアーキテクチャ(英語オリジナル)](/docs/rockchip-thermal/assets/en-p005-figure-01.webp)

サーマルソフトウェアアーキテクチャ(英語オリジナル)

サーマル・知事は、冷却装置周波数を削減する距離と方法を決定する。 ソースにリストされているLinux4.4の知事は次のとおりです。

- power_allocator: PID制御は、温度によって電力を動的に割り当て、周波数制限に変換します。
- step_wise:温度に従ってステップの頻度を減らします。
- フェアシェア:より多くの周波数レベルでデバイスを優先します。
- userspace: 中国語は周波数制限なしと言います。英語は、熱イベントのuserspaceを正当化するだけです。

サーマルコアは、知事とドライバーを抽象化し、インターフェイスを定義します。 温度センサードライバーが、tsadcなどの温度を付与します。 サーマル冷却装置は、CPU、GPU、DDRなどの熱源または冷却装置です。

## 2. . コードパス {#2-code-path}

ガバナー関連のコード:

```text
drivers/thermal/power_allocator.    /* power allocator温控策略 */
drivers/thermal/step_wise.c         /* step wise温控策略 */
drivers/thermal/fair_share.c        /* fair share温控策略 */
drivers/thermal/user_space.c        /* userspace温控策略 */
```

冷却装置関連のコード:

```text
drivers/thermal/devfreq_cooling.c
drivers/thermal/cpu_cooling.c
```

コア関連のコード:

```text
drivers/thermal/thermal_core.c
```

ドライバー関連のコード:

```text
drivers/thermal/rockchip_thermal.c    /* 除了RK3368外的其他平台的tsadc驱动 */
drivers/thermal/rk3368_thermal.c      /* RK3368平台tsadc驱动 */
```

## 3. . 設定方法 {#3-configuration-method}

### 3.1 メニュー設定 {#31-menuconfig-configuration}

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

「デフォルト熱知事」設定オプションで熱知事を選択することができます。 開発者は実際のプロダクト条件に従ってそれを変更できます。

### 3.2 Tsadc 設定 {#32-tsadc-configuration}

#### 3.2.1 導入事例 {#321-example-configuration}

温度を得られる熱制御の熱センサーとしてTsadcは使用されます。 通常、DTSI と DTS の両方で設定を行う必要があります。 テイクアウト RK3399 たとえば、DTSI には以下のような設定が含まれます。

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

DTS構成はCRUの調整かGPIOの調整、低い電圧調整または高圧調整を選ぶために主に使用されます。 GPIOリセットとして設定したい場合、ハードウェアは、TSadc出力ピンをPMICリセットピンに接続する必要があります。そうしないと、CRUリセットとして設定できます。

```text
&tsadc {
    rockchip,hw-tshut-mode = <1>;        /* tshut mode 0:CRU 1:GPIO */
    rockchip,hw-tshut-polarity = <1>;    /* tshut polarity 0:LOW 1:HIGH */
    status = "okay";
};
```

`Documentation/devicetree/bindings/thermal/rockchip-thermal.txt` を参照して下さい。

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

ロックチップがない場合、hw-tshut-mode は CRU、 pinctrl-name、pinctrl-0 および pinctrl-1 は不必要です。 ソースは CRU を推奨します。 GPIOモードには3つのプロパティがすべて必要です。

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

### 3.3 パワーアオケーター知事構成 {#33-power-allocator-governor-configuration}

パワーアソテータ熱知事は、電流温度に応じて冷却装置のための電力を動的に割り当てるために、PID(プロポーション・インテグラル・ディフェレンシャル)制御を導入しています。 温度が低い場合、割り当てられた力は比較的大きいです、すなわち、作動の頻度高いです。 温度上昇に伴い、全力が徐々に低下し、動作周波数も徐々に減少し、温度に応じた周波数を制限します。

#### 3.3.1 導入事例 {#331-example-configuration}

#### 3.3.1.1 CPU の設定 {#3311-cpu-configuration}

サーマルコントロールの冷却装置としてCPUは、ノード内の「#cooling-cells」、ダイナミックパワー係数」属性を含める必要があります。 たとえば、RK3399 を 取ります。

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

#### 3.3.1.2 GPU の設定 {#3312-gpu-configuration}

GPU は、熱制御の冷却装置として、ノードと power_model サブノードの「#cooling-cells」属性を含める必要があります。 たとえば、RK3399 を 取ります。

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

#### 3.3.1.3 サーマルゾーン構成 {#3313-thermal-zone-configuration}

熱地帯のノードは熱知事の関連パラメータを構成し、対応するユーザー モード インターフェイスを発生させるために主に使用されます。 たとえば、RK3399 を 取ります。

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

`Documentation/devicetree/bindings/thermal/thermal.txt` と `Documentation/thermal/power_allocator.txt` を参照。

#### 3.3.1.4 熱変数調節 {#3314-thermal-parameter-adjustment}

いくつかのパラメータは、チップセットと関連しており、通常は変更する必要はありません。 特定のパラメーターは、実際の製品要件に応じて調整する必要があります。 一般的には、以下の手順で行うことができます。

1. 対象温度を確認してください。 温度が70度以上(温度がより頻繁に満たす)、85度を超える高温で、115度を超えるとシステムを再起動し、熱制御が動作するように望むと仮定します。 設定を下回すと、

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

2. 冷却装置を確認します。 たとえば、RK3399 を、CPU や GPU を使用する製品もあります。設定の下の操作はできます。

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

一部の製品はCPUのみで設定できます。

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

3. 持続可能なパワーを調節します。 70度から85度までのレンジは、温度が上昇すると、電力が一定程度に減少すると、システムが比較的大きな電力値を提供することを意味します。温度が上昇し続けると、電力が低下し、周波数が低下し、周波数が低下し始めます。 そのため、70度を超えると温度を取得する時間間隔を短くし、周波数を間違いなく低下させないため、持続可能値を変更して頻度を削減することができます。 70度を超える熱制御戦略が動作し始めると、温度を取得する時間間隔を短くすることであるという仮定は、75度(この設定は熱制御の始まりに周波数変動を減らすことができます)の制限を開始します。 それから私達はすべての冷却装置の最高の電力消費の合計に等しい75度の力の価値を、そして次第にデバッグに、それまで減らすことができます私達の条件を合わせます置くことができます。 電力消費量は静的電力消費量と動的電力消費量を含んでいます。 計算式は以下の通りです。

静的力: a、b、c、d、C は DTSI の定数で、通常デフォルトで残されます; T は温度および V の電圧、実際の条件のために調節されます。 動的力: C は DTSI の定数をデフォルトで残します、V は電圧および F 頻度で、実際の条件のために選ばれます。 オリジナルの式とコメントに従う。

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

例えば、RK3399 を例にとり、A53、A72、GPU が全て機能し、制限される必要があると仮定します。実際に使用した最大周波数は 1416MHz(1125mV)、1800MHz(1200mV)、800MHz(1100mV)で、以下のように消費電力を計算することができます。

A53 動的電力は、ダイナミックパワー係数 C=100、V=1125mV、F=1416MHz および 4 つのコアを使用します。 A72はC=436、V=1200mV、F=1800MHzおよび2つの中心を使用します。 GPU の動的力は動的係数 C=733、V=1100mV および F=800MHz を使用します。 GPU静的電力は静的係数=411000とts=<32000 4700 -80 2>を使用します。 C=411000、a=2、b=-80、c=4700、d=32000、t=75000mCの回転開始、V=1100mV。 ソースは、GPUのみの静的電力を含みます。 計算例はエクセルテーブルで便利に使うように提案します。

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

75度を超える頻度を減少させる見込みなので、最大電力75度で電力を設定し、以下の式で計算して持続可能な価値を得ることができる。

```text
sustainable + 2 * sustainable / (target- threshold) * (target- 75) = P_75
sustainable + 2 * sustainable / (85 - 70) * (85 - 75) = 4110
sustainable = 1761mW
```

DTSIで1761年ほどの持続可能なパワーをセットし、Antutu、Geekbenchなどのさまざまなシナリオを実際にテストし、トレースデータをキャプチャし、周波数と温度の変化を分析したり、リサツールを使用して画像を分析したり、期待に一致しないかどうかを確認したり、期待に一致しない場合は、値が減少し、期待を満たすまでデバッグを続けます。

4. 貢献を調節して下さい。 冷却デバイスの対応する貢献を調節し、設定されていない場合でも、周波数を減少させると、シーケンスと範囲を調整することができます。また、1024として設定されます。 高温環境では、A53とA72の両方がフルロードで実行されていると、A53の周波数が低下しやすくなることがわかりました。A72の頻度を優先的に減らしたい場合は、A53の貢献を増やすことができます。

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

5. 解析するトレースデータを取得します。 まず、メニュー設定のトレース関連の構成を有効にする必要があります。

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

方法1:トレースcmdを通したログを捕獲し、リサツールパッケージにトレースcmdがあり、リサ環境インストールに関する文書を参照します。 ターゲットボードにアdb をプッシュし、次に、以下のコマンドで熱制御関連のログを取得:

```text
/* -b指定缓存的大小,单位是Kb,不同的平台DDR容量不一样,可能需要调整 */
trace-cmd record -e thermal -e thermal_power_allocator -b 102400
```

Ctrl+C は、録画ログを停止し、現在のディレクトリに trace.dat ファイルを生成し、以下のコマンドでフォーマットを変換できます。

```text
trace-cmd report trace.dat > trace.txt
```

それからファイルをPCに引き、直接分析するか、または分析するためにリサ用具を使用するために開くようにadbを使用して下さい。 または、 trace.dat ファイルを PC に引き込み、PC で trace.txt に変換するために trace-cmd を使うこともできます。 方法2:トレースcmdツールがない場合、コマンドを使用して熱制御関連のログを取得することもできます。 熱制御関連の跡を有効にして下さい:

```text
echo 1 > /sys/kernel/debug/tracing/events/thermal/enable
echo 1 > /sys/kernel/debug/tracing/events/thermal_power_allocator/enable
echo 1 > /sys/kernel/debug/tracing/tracing_on
```

直接トレースデータを出力し、ファイルとして保存します。

```text
cat /sys/kernel/debug/tracing/trace
```

または直接 adb を介してファイルを引き出す:

```text
/* 获取数据后,可以直接打开trace.txt进行分析,或者使用lisa工具分析 */
adb pull /sys/kernel/debug/tracing/trace ./trace.txt
```

その他の操作:

```text
echo 0 > /sys/kernel/debug/tracing/tracing_on  /* 暂停抓取数据 */
echo 0 > /sys/kernel/debug/tracing/trace       /* 清空之前的数据 */
```

#### 3.3.2 RK3576 {#332-rk3576}

CPUを例に合わせ、その動的電力係数は通常変更されません。 GPU は静的電力を計算せず、power_model サブノードを必要としません。CPU のように構成します。

```text
gpu: gpu@27800000 {
    ...
    #cooling-cells = <2>;                  /* cooling device标识,表示该设备可以作为一
个cooling device */
    dynamic-power-coefficient = <1625>;    /* 用于计算动态功耗的参数 */
    status = "disabled";
};
```

サーマルゾーンの設定とパラメータ調整の例を使用してください。 持続可能な電力のために、小さなコアの最大の周波数/電圧、大きなコアとGPUは2208MHz / 950mV、2304MHz / 950mVおよび950MHz / 850mV:

動的力: C は DTSI の定数、普通変更されていないです; V は電圧および F の頻度、実際の状態のために選ばれます。

```text
动态功耗公式:
    /* C是常量,在DTSI中配置,保持默认值即可,V是电压,F是频率,需要根据实际情况调整 */
    P(d)= C * V^2 * F
```

ソースは最初のクラスターA53をラベル付けします:動的電力係数C = 120、V = 950mV、F = 2208MHz、4コア。 2番目のA72をラベル付けします。:C = 320、V = 950mV、F = 2304MHz、4コア。 GPU: C=1625、V=850mV、F=950MHz。 ソースは計算方法だけを提示し、Excelテーブルを提案します。コアラベルは未修正の保留検証のままです。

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

より頻繁に見本抽出する 75°C の上で制御が始めるべきであるならば、回転は 77°C の後で始まり、温度は 85°C を超過しなければ、threshold=75 および target=85 を置きません。 77°Cで電力を最大電力に等しく設定し、次の元の式を使用して持続可能に計算します。

```text
sustainable + 2 * sustainable / (target- threshold) * (target- 77) = P_max
sustainable + 2 * sustainable / (85 - 70) * (85 - 77) = 4734
sustainable = 1353mW
```

当初はDTSIで持続可能なパワー=1353を設定しました。 直感、Geekbench および他のシナリオをテストし、追跡を捕獲し、直接または lisa のプロットと頻度/温度を分析します。 結果が期待と異なる場合、値と繰り返しを調整します。

## 4. . ユーザーインターフェイスの紹介 {#4-user-interface-introduction}

ユーザインタフェースは /sys/class/thermal/ のディレクトリにあり、詳細な内容は DTSI の熱ゾーンノード構成に対応しています。 一部のプラットフォームには、熱ゾーンノードの1つのサブノードしか存在しません。そのため、 thermal_zone0 /sys/class/thermal/ のディレクトリにあるサブディレクトリ。 一部のプラットフォームには2つのサブノードがあり、対応するプラットフォームは thermal_zone0 とりあえず thermal_zone1 /sys/class/thermal/ のディレクトリにあるサブディレクトリ。 ユーザモードインターフェイスを通して熱制御の作戦を転換し、現在の温度を等点検できます。 テイクアウト RK3399 たとえば、 /sys/class/thermal/ thermal_zone0 / ディレクトリには、一般的に使用される情報は次のとおりです。

フィールドの説明: `temp` は現在の温度です。 `available_policies` リストは、サポートされている知事と `policy` が現在のものを選択します。 `sustainable_power`は、希望する最大温度に対応する力です。 `integral_cutoff`はPIDの必要な言葉を制御します:現在の温度マイナスの所望の最高温度は`integral_cutoff`よりより少しでなければなりません。 `k_d` と `k_i` は D と I のパラメーターです。 `k_po` と `k_pu` は P パラメータです。 `mode=enabled`では、定期的な温度読書は、回転が必要かどうかを決定します。 `disabled`はこの機能をオフにします。 `type`は熱地帯を識別します。 `trip_point_0_*`、`trip_point_1_*`、`trip_point_2_*`フィールドは、`trips`で構成されているしきい値に対応する。 `cooling-maps`に対応した冷却デバイスの状態:`cdev0`は1つの冷却デバイスを表し、一部のプラットフォームでは`cdev1`、`cdev2`などを公開しています。 `cur_state`は現在の周波数レベルであり、`max_state`はソースによって記述されるようにレベルの最大数であり、`type`は装置タイプです。 `cdev0_weight`は、冷却デバイスの電力を計算する際に適用される要因です。 原点リストやコメントは下記にまとめておきます。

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

`Documentation/thermal/sysfs-api.txt` を参照して下さい。

## 5. .. 共通課題 {#5-common-issues}

### 5.1 消火熱制御 {#51-disable-thermal-control}

方法1:メニュー設定でデフォルト熱知事をuser_spaceに設定します。

```text
<*> Generic Thermal sysfs driver  --->
    --- Generic Thermal sysfs driver
    [*]   APIs to parse thermal data out of device tree
    [*]   Enable writable trip points
        Default Thermal governor (user_space)  --->  /* power_allocator改为
user_space */
```

方法2:起動後に熱制御を無効にするためにコマンドを使用してください。 まず、熱知事をuser_spaceに切り替え、つまり、ユーザインタフェース内のポリシーノードをuser_spaceに変更します。 または、モードを無効に設定します。 その後、周波数制限を解除し、つまり、ユーザーインターフェイス内のすべてのcdevのcur_stateを0として設定します。 たとえば、RK3399 を取る, user_space にコンガクタを切り替える:

```text
echo user_space > /sys/class/thermal/thermal_zone0/policy
```

またはモードを無効にするように設定します。

```text
echo disabled > /sys/class/thermal/thermal_zone0/mode
```

頻度制限を取除いて下さい:

```text
/* 具体有多少个cdev,根据实际情况修改 */
echo 0 > /sys/class/thermal/thermal_zone0/cdev0/cur_state
echo 0 > /sys/class/thermal/thermal_zone0/cdev1/cur_state
echo 0 > /sys/class/thermal/thermal_zone0/cdev2/cur_state
```

### 5.2 現在の温度を得られる {#52-acquire-current-temperature}

thermal_zone0 または thermal_zone1 のディレクトリにあるテンプノードを見てみましょう。 デバッグコンソールでコマンドを下回るコマンドで、CPU温度を取得するために、RK3399 を例に取ります。

```text
cat /sys/class/thermal/thermal_zone0/temp
```

デバッグコンソールでGPU温度を取得するために、以下のコマンドを入力します。

```text
cat /sys/class/thermal/thermal_zone1/temp
```

{% endraw %}
