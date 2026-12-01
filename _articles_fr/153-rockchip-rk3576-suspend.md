---
title: 'Suspendre du système RK3576 : Modes d''alimentation, DTS et réveil'
description: 'Suspendance du système RK3576: Modes d''alimentation, DTS et réveil — V1.0.0'
excerpt: 'Suspendre du système RK3576 : Modes d''alimentation, DTS et réveil'
translation_key: 153-rockchip-rk3576-suspend
slug: 153-rockchip-rk3576-suspend
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
products: []
tags:
- ArmSoM
- Rockchip
- RK3576
- suspendre
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Suspendre du système RK3576 : Modes d'alimentation, DTS et réveil

Source chinoise complète V1.0.0 pour RK3576, noyau 6.10. Référence de la plate-forme ArmSoM uniquement : vérifier le tableau, SoC, SDK/BSP, trust/BL31, noyau, PMIC, arbre de puissance, cristal et circuit de réveil. Ce n'est pas une preuve de soutien sur chaque carte de ArmSoM. Aucun original en anglais n'a été fourni; les quatre langues suivent la source chinoise. Il ne contient pas de chiffres techniques autonomes; toutes les configurations et les journaux restent des textes copiables. Aucun test matériel ArmSoM ou aucune commande de suspension/puissance n'a été effectué.

> Les réglages incorrects de l'alimentation ou du réveil peuvent empêcher le retour ou causer la perte de données. Les macros sources, les valeurs log et les supports de place sont conservés; vérifiez le FSP réel avant utilisation. La prose utilise RKPM_TIMEOUT_WAKEUP_EN alors que le code utilise RKPM_TIMEOUT_WKUP_EN. Les exemples utilisent RKPM_SLP_PMIC_LP mais les macros listées ne le définissent pas ; aucune définition n'a été inventée. La table de version de produit source imprime explicitement Linux 6.10; cela est conservé comme un problème de source non résolu, pas changé silencieusement à 6.1.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Système suspendu {#1-system-suspend}

Sur les SoC avec bl31, la suspension du système est implémentée en bl31. L'implémentation diffère d'une plate-forme à l'autre, de sorte que les options de configuration et les méthodes de suspension d'autres plates-formes ne sont pas des références interchangeables. Ce guide s'applique uniquement à RK3576. Une séquence de suspension typique permet de désactiver les domaines d'alimentation et les blocs IP, de désactiver les horloges et les PLL, de mettre DDR en état de fonctionnement, de passer le bus système à une horloge lente (24M ou 32K), de désactiver vdd_arm/vdd_log et de configurer les sources de réveil. Pour répondre à différentes exigences du produit, les paramètres de nœud DTS pertinents sont passés à bl31 pendant le démarrage.

### 1.1 Fichiers du pilote {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3576.h
```

### 1.2 Noeud DTS {#12-dts-node}

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "okay";
    // 休眠log开关配置，0：关闭打印， 1：打开打印
    rockchip,sleep-debug-en = <1>;
    // 常规配置
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_LOGOFF
        | RKPM_SLP_PMU_PMUALIVE_32K
        | RKPM_SLP_PMU_DIS_OSC
        | RKPM_SLP_PMIC_LP
        | RKPM_SLP_32K_EXT
        )
    >;
    // 唤醒源配置
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        )
    >;
    // io retention功能配置
    rockchip,sleep-io-ret-config = <
        (0)
    >;
    // sleep pin配置
    rockchip,sleep-pin-config = <
        (0
        | RKPM_SLEEP_PIN0_EN
        )
        (0)
    >;
};
```

## 2. Configuration DTS {#2-dts-configuration}

Les options de configuration actuellement prises en charge sont définies dans:

```text
./include/dt-bindings/suspend/rockchip-rk3576.h
```

### 2.1 Configuration générale {#21-general-configuration}

Propriété

```text
rockchip,sleep-mode-config = <...>;
```

Options de configuration

```text
// 断电vdd_arm，且DDR控制器断电，需要硬件电路设计上能⽀持
#define RKPM_SLP_ARMOFF_DDRPD       BIT(2)
// 断电vdd_arm和vdd_log，需要硬件电路设计上能⽀持
#define RKPM_SLP_ARMOFF_LOGOFF      BIT(3)
// 断电vdd_arm和vdd_log，且PMU1电源域断电，需要硬件电路设计上能⽀持
#define RKPM_SLP_ARMOFF_PMUOFF      BIT(4)

// 休眠时使⽤32K时钟源作为系统时钟
#define RKPM_SLP_PMU_PMUALIVE_32K   BIT(9)
// 关闭24M晶振，最低功耗模式时可使能，需要配合RKPM_SLP_PMU_PMUALIVE_32K使⽤
#define RKPM_SLP_PMU_DIS_OSC        BIT(10)
// 休眠时的32K时钟源是否选⽤外部的32K钟源，不配该选项则默认选⽤内部32K时钟源，需要配合RKPM_SLP_PMU_PMUALIVE_32K使⽤
#define RKPM_SLP_32K_EXT            BIT(24)
// 休眠定时唤醒功能，⽤于测试使⽤
#define RKPM_SLP_TIME_OUT_WKUP      BIT(25)
// 休眠时输出pmu状态机波形，⽤于debug使⽤
#define RKPM_SLP_PMU_DBG            BIT(26)
```

Notes: Configurez les options pour les sources de réveil requises par le produit. Pour le réveil USB, la puissance et les horloges USB doivent rester actives pendant la suspension, de sorte que RKPM_SLP_ARMOFF_LOGOFF, RKPM_SLP_PMU_DIS_OSC et RKPM_SLP_PMU_PMUALIVE_32K ne doivent pas être sélectionnés. RKPM_SLP_PMU_DBG: lorsque la machine d'état PMU est activée, elle produit en continu une forme d'onde spécifique sur GPIO0_B0 pendant la suspension pour indiquer son état interne. Ceci est seulement pour suspendre/reprendre les tests et le débogage.

RKPM_SLP_TIME_OUT_WKUP : Lorsque le système est activé, il s'enroule automatiquement après environ 1s en suspension, et seul le minuteur interne PMU peut le réveiller. Cette option est uniquement pour les essais de suspension/reprise et le débogage.

### 2.2 Configuration de réveil {#22-wake-up-configuration}

Propriété

```text
rockchip,wakeup-config = <...>;
```

Options de configuration

```text
// ⽀持所有的中断唤醒（经过GIC管理的休眠可唤醒中断），⼀般由cpu0运⾏休眠流程，需要时只配RKPM_CPU0_WKUP_EN即可
#define RKPM_CPU0_WKUP_EN       BIT(0)
#define RKPM_CPU1_WKUP_EN       BIT(1)
#define RKPM_CPU2_WKUP_EN       BIT(2)
#define RKPM_CPU3_WKUP_EN       BIT(3)
#define RKPM_CPU4_WKUP_EN       BIT(4)
#define RKPM_CPU5_WKUP_EN       BIT(5)
#define RKPM_CPU6_WKUP_EN       BIT(6)
#define RKPM_CPU7_WKUP_EN       BIT(7)
// GPIO0唤醒
#define RKPM_GPIO_WKUP_EN       BIT(8)
// SDMMC唤醒
#define RKPM_SDMMC_WKUP_EN      BIT(9)
// SDIO唤醒
#define RKPM_SDIO_WKUP_EN       BIT(10)
// USB DEV唤醒
#define RKPM_USB_WKUP_EN        BIT(11)
// UART1唤醒
#define RKPM_UART_WKUP_EN       BIT(12)
// MCU唤醒
#define RKPM_MCU_WKUP_EN        BIT(13)
// PMU TIMER唤醒
#define RKPM_TIMER_WKUP_EN      BIT(14)
// ⽀持所有的中断唤醒（不经过GIC管理），不推荐使⽤
#define RKPM_SYSINT_WKUP_EN     BIT(15)
// pwm唤醒，⼀般⽤于红外唤醒使⽤
#define RKPM_PWM_WKUP_EN        BIT(16)
// tsadc唤醒
#define RKPM_TSADC_WKUP_EN      BIT(17)
// hptimer唤醒
#define RKPM_HPTIMER_WKUP_EN    BIT(18)
// saradc唤醒
#define RKPM_SARADC_WKUP_EN     BIT(19)
// PMU内部timer唤醒（默认1s），⽤于测试和debug
#define RKPM_TIMEOUT_WKUP_EN    BIT(20)
```

Remarques: RKPM_GPIO_WKUP_EN (préféré):

De GPIO0–4, seules les broches GPIO0 sont prises en charge par ce mode de réveil. Les signaux d'interruption GPIO0 vont directement à la machine d'état PMU sans passer par le GIC. Lors de la conception du matériel, placer les sources de réveil nécessaires sur GPIO0 dans la mesure du possible. RKPM_CPU0_WKUP_EN (deuxième choix) : prend en charge toutes les interruptions pouvant être activées par sillage enregistrées avec le GIC par enable_irq_wake() dans le noyau, couvrant plus de sources que RKPM_GPIO_WKUP_EN. Cependant, cela distribue la gestion des sources de réveil parmi les modules du noyau, de sorte que les interruptions inattendues peuvent réveiller le système. RKPM_TIMEOUT_WAKEUP_EN: réveil par le minuteur PMU interne, avec une interruption de temps par défaut 1s; généralement utilisé seulement pour les essais de suspension/reprise pendant le développement.

### 2.3 Configuration de rétention des E/S {#23-io-retention-configuration}

Utilisez cette propriété pour maintenir un niveau d'E/S pendant la suspension avec vdd_logic éteint. Biens :

```text
rockchip,sleep-io-ret-config = <
    (0
    | RKPM_VCCIO0_RET_EN
    ...
    )
>;
```

Options de configuration

```text
// ⽀持配置以下九个io域
#define RKPM_VCCIO0_RET_EN      BIT(0)
#define RKPM_VCCIO1_RET_EN      BIT(1)
#define RKPM_VCCIO2_RET_EN      BIT(2)
#define RKPM_VCCIO3_RET_EN      BIT(3)
#define RKPM_VCCIO4_RET_EN      BIT(4)
#define RKPM_VCCIO5_RET_EN      BIT(5)
#define RKPM_VCCIO6_RET_EN      BIT(6)
#define RKPM_VCCIO7_RET_EN      BIT(7)
#define RKPM_PMUIO1_RET_EN      BIT(8)
```

Remarque : Pour conserver un niveau d'E/S, configurez son domaine d'E/S et maintenez ce domaine alimenté. Sinon, le niveau ne peut pas être retenu.

### 2.4 Configuration de la tige de sommeil {#24-sleep-pin-configuration}

Les épingles de sommeil éteindre l'alimentation pendant la suspension. Configurez-les selon la conception matérielle actuelle. Biens :

```text
rockchip,sleep-pin-config = <
    (0
    | RKPM_SLEEP_PIN0_EN
    ...
    )
    (0
    | RKPM_SLEEP_PIN0_ACT_LOW
    ...
    )
>;
```

Options de configuration

```text
// ⽀持以下三个sleep pin
#define RKPM_SLEEP_PIN0_EN          BIT(0)  /* GPIO0_A3 */
#define RKPM_SLEEP_PIN1_EN          BIT(1)  /* GPIO0_A4 */
#define RKPM_SLEEP_PIN2_EN          BIT(2)  /* GPIO0_A5 */

// 如果是拉低sleep pin来关闭电源，则配置下⾯对应项，默认拉⾼sleep pin
#define RKPM_SLEEP_PIN0_ACT_LOW     BIT(0)  /* GPIO0_A3 */
#define RKPM_SLEEP_PIN1_ACT_LOW     BIT(1)  /* GPIO0_A4 */
#define RKPM_SLEEP_PIN2_ACT_LOW     BIT(2)  /* GPIO0_A5 */
```

Remarque: RK3576 par défaut pour conduire la broche de sommeil0 haut.

### 2.5 Configuration de la coupure virtuelle {#25-virtual-power-off-configuration}

Certains produits ne peuvent pas couper l'énergie à l'arrêt. Suspend peut remplacer l'arrêt pour réduire la consommation d'énergie. Biens :

```text
// 0：关闭假关机模式， 1：开启假关机模式。
rockchip,virtual-poweroff = <...>;

// 配置关机时的唤醒中断号，系统收到唤醒中断信号后重启开机
rockchip,virtual-poweroff-irqs = < xx xx xx ...>;
```

Remarque : Si Rockchip,virtual-poweroff-irqs n'est pas configuré, pwm0 channel0 est la source de réveil par défaut.

## 3. Messages de journal {#3-log-messages}

Ce qui suit explique les messages bl31 pendant la suspension et la reprise. Certaines lignes de sortie sont divisées pour faciliter l'annotation. Différents modes de suspension produisent des logs différents; la sortie réelle fait autorité. Biens :

```text
// 0：休眠时不会打印log， 1：休眠时会打印log
rockchip,sleep-debug-en = <...>;
```

Système RK3576 suspendre log

```text
// 休眠所⽤bl31版本及commit信息
INFO:    BL31: v2.3():v2.3-775-gacfcb4fbd:derrick.huang, fwver: v1.05

// 休眠模式配置及休眠次数打印
INFO:    enter: cfg=0x1020608, sleeptimes:1

// 休眠模式打印
INFO:    deep
INFO:    armoff_logoff
INFO:    pmu_pmualive_32k
INFO:    pmu_dis_osc
INFO:    pmic_low_power
INFO:    32k ext
INFO:    io_ret (0x8)
INFO:    sleep_pin: 0x1 0x0
INFO:    GPIO POWER INFO:
INFO:           not config

// 休眠gpio中断配置状态打印
INFO:    GPIO0_INTEN: 0xffff 0xffff 0xfd9e 0xffff 0x0 0xd408611e
INFO:    GPIO1_INTEN: 0xffff 0xffff 0xffff 0xffff 0x0 0xef03f600
INFO:    GPIO2_INTEN: 0xffff 0xffff 0xffff 0xffff 0x0 0x9fdb0c20
INFO:    GPIO3_INTEN: 0xffff 0xffff 0xffff 0xffff 0x0 0xaf8c3ec4
INFO:    GPIO4_INTEN: 0xffff 0xffff 0xffff 0xffff 0x0 0xfe92c7d7

// 休眠系统中断状态打印
INFO:     IRQ_EN: 77
INFO:     IRQ_EN: 108
INFO:     IRQ_EN: 135
INFO:     IRQ_EN: 132
INFO:     IRQ_EN: 189
INFO:     IRQ_EN: 185
INFO:     IRQ_EN: 201
INFO:     IRQ_EN: 197
INFO:     IRQ_EN: 193
INFO:     IRQ_EN: 312
INFO:     IRQ_PED: 268

// 休眠关键寄存器信息打印
INFO:    PMU1_PWR_CON(0x2101) PMU1_CRU_PWR_CON(0x22f) PMU1_WAKEUP_INT_CON(0x100)
PMU2_BUS_IDLE_ST(0x7ffff) PMU2_PWR_GATE_ST(0x3ffffc1)
PMU2_BUS_IDLE_CON(0x0 0x3ff8)
PMU2_PWR_GATE_CON(0x3e 0x0)
PMU2_VOL_GATE_CON(0x31 0x200)
PMU1_DDR_PWR_CON(0x2b 0x2b)
PMU1_PLLPD_CON(0xfff)
INFO:    PMU0_PWR_CON(0x0) PMU0_WAKEUP_INT_CON(0x0)
PMU0_DDR_RET_CON(0x0 0x0) PMU0_GRF_OS_REGS17(0xe707d445)
PMU0GRF_SOC_CON5(0x64)
```

Système RK3576 reprendre le journal

```text
// 唤醒流程步骤打印
012abcdef3456789
987654fedcba3210

// 唤醒源
INFO:    wake up status: 0x100
INFO:    GPIO0 interrupt wakeup: 0x40

// gpio唤醒的话会打印出具体的gpio
INFO:      gpio0_a6
```

## 4. Configurations typiques {#4-typical-configurations}

### 4.1 Mode d ' arrêt logique {#41-logic-power-off-mode}

Ce mode prend en charge l'arrêt de vdd_logic pour réduire la puissance de suspension. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_LOGOFF
        | RKPM_SLP_PMU_PMUALIVE_32K
        | RKPM_SLP_PMU_DIS_OSC
        | RKPM_SLP_PMIC_LP
        | RKPM_SLP_32K_EXT
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        )
    >;
    rockchip,sleep-io-ret-config = <
        (0)
    >;
    rockchip,sleep-pin-config = <
        (0
        | RKPM_SLEEP_PIN0_EN
        )
        (0)
    >;
};
```

### 4.2 Mode d'arrêt de puissance PMU1 {#42-pmu1-power-off-mode}

En plus de la logique de coupure, ce mode désactive pd pmu1 et supporte l'arrêt de l'alimentation PMUIO1. Il consomme moins de puissance que le mode logique. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_PMUOFF
        | RKPM_SLP_PMU_PMUALIVE_32K
        | RKPM_SLP_PMU_DIS_OSC
        | RKPM_SLP_PMIC_LP
        | RKPM_SLP_32K_EXT
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        )
    >;
    rockchip,sleep-io-ret-config = <
        (0)
    >;
    rockchip,sleep-pin-config = <
        (0
        | RKPM_SLEEP_PIN0_EN
        )
        (0)
    >;
};
```

### 4.3 Uart1 réveil {#43-uart1-wake-up}

Si un réveil UART est nécessaire, préférez uart1. Il appartient à pd_pmu1 et peut réveiller le système pendant que la logique est éteinte, réduisant la consommation d'énergie. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_LOGOFF
        | RKPM_SLP_PMIC_LP
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        | RKPM_UART_WKUP_EN
        )
    >;
    rockchip,sleep-io-ret-config = <
        (0)
    >;
    rockchip,sleep-pin-config = <
        (0
        | RKPM_SLEEP_PIN0_EN
        )
        (0)
    >;
};
```

Note : Le réveil uart1 exige que le cristal 24M reste en marche, de sorte que son alimentation ne doit pas être désactivée.

### 4.4 réveil USB {#44-usb-wake-up}

Pour le réveil USB, combiner de préférence les fournitures USB 0.75V, 1.8V et 3.3V avec les fournitures PMU. Cela permet un réveil USB avec une logique désactivée et réduit la consommation. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_LOGOFF
        | RKPM_SLP_PMIC_LP
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        | RKPM_USB_WKUP_EN
        )
    >;
    rockchip,sleep-io-ret-config = <
        (0)
    >;
    rockchip,sleep-pin-config = <
        (0
        | RKPM_SLEEP_PIN0_EN
        )
        (0)
    >;
};
```

Note : le réveil USB nécessite que le cristal 24M reste en marche, de sorte que son alimentation ne doit pas être désactivée.

### 4.5 Pwm réveil {#45-pwm-wake-up}

Le réveil infrarouge nécessite le réveil PWM. Préférez connecter infrarouge à canal pwm00, puisque pwm0 est en pd_pmu1 et peut réveiller le système pendant que la logique est désactivée, réduisant la consommation. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_LOGOFF
        | RKPM_SLP_PMIC_LP
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        | RKPM_PWM_WKUP_EN
        )
    >;
    rockchip,sleep-io-ret-config = <
        (0)
    >;
    rockchip,sleep-pin-config = <
        (0
        | RKPM_SLEEP_PIN0_EN
        )
        (0)
    >;
};
```

Remarque : le réveil pwm exige que le cristal 24M reste en marche, de sorte que son alimentation ne doit pas être désactivée.

### 4,6 mcu réveil {#46-mcu-wake-up}

Si le MCU PMU doit effectuer un travail pendant la suspension, comme interrompre le filtrage, utilisez le réveil MCU. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_DDRPD
        | RKPM_SLP_PMIC_LP
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        | RKPM_MCU_WKUP_EN
        )
    >;
    rockchip,sleep-io-ret-config = <
        (0)
    >;
    rockchip,sleep-pin-config = <
        (0
        | RKPM_SLEEP_PIN0_EN
        )
        (0)
    >;
};
```

Note : Le réveil mcu nécessite que le cristal 24M reste en marche, de sorte que son alimentation ne doit pas être désactivée. vdd_logic doit également rester alimenté.

### 4,7 gpio réveil {#47-gpio-wake-up}

Pour le réveil de gpio0, la configuration logique de l'alimentation est suffisante car gpio0 est en pd_pmu. Pour le réveil gpio1–4, vdd_logic doit rester alimenté. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "okay";
    rockchip,sleep-debug-en = <0>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_DDRPD
        | RKPM_SLP_PMIC_LP
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        | RKPM_CPU0_WKUP_EN
        )
    >;
    rockchip,sleep-io-ret-config = <
        (0)
    >;
    rockchip,sleep-pin-config = <
        (0
        | RKPM_SLEEP_PIN0_EN
        )
        (0)
    >;
};
```

Remarque : le réveil gpio1–4 nécessite que le cristal 24M reste en marche, de sorte que son alimentation ne doit pas être désactivée.

{% endraw %}
