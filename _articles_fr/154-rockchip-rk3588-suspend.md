---
title: 'Suspendre du système RK3588 : Modes d''alimentation, DTS et réveil'
description: 'Suspendre du système RK3588: Modes d''alimentation, DTS et réveil — V1.1.0'
excerpt: 'Suspendre du système RK3588 : Modes d''alimentation, DTS et réveil'
translation_key: 154-rockchip-rk3588-suspend
slug: 154-rockchip-rk3588-suspend
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- suspendre
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Suspendre du système RK3588 : Modes d'alimentation, DTS et réveil

Source chinoise complète V1.1.0 pour RK3588, noyau 5.10. Référence de la plate-forme ArmSoM uniquement : vérifier le tableau, SoC, SDK/BSP, trust/BL31, noyau, PMIC, arbre de puissance, cristal et circuit de réveil. Ce n'est pas une preuve de soutien sur chaque carte de ArmSoM. Aucun original en anglais n'a été fourni; les quatre langues suivent la source chinoise. Il ne contient pas de chiffres techniques autonomes; toutes les configurations et les journaux restent des textes copiables. Aucun test matériel ArmSoM ou aucune commande de suspension/puissance n'a été effectué.

> Les réglages incorrects de l'alimentation ou du réveil peuvent empêcher le retour ou causer la perte de données. Les macros sources, les valeurs log et les supports de place sont conservés; vérifiez le FSP réel avant utilisation. La prose utilise RKPM_TIMEOUT_WAKEUP_EN alors que le code utilise RKPM_TIME_OUT_WKUP_EN. Les exemples utilisent RKPM_PMUMCU_CEC_WKUP_EN mais les macros listées ne le définissent pas ; aucune définition n'a été inventée.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Système suspendu {#1-system-suspend}

Dans les SoC avec confiance, la suspension du système est mise en place en fiducie. L'implémentation diffère d'une plate-forme à l'autre, de sorte que les options de configuration et les méthodes de suspension d'autres plates-formes ne sont pas des références interchangeables. Ce guide s'applique uniquement à RK3588. Une séquence de suspension typique permet de désactiver les domaines d'alimentation et les blocs IP, de désactiver les horloges et les PLL, de mettre DDR en état de fonctionnement, de passer le bus système à une horloge lente (24M ou 32K), de désactiver vdd_arm/vdd_log et de configurer les sources de réveil. Pour répondre aux différentes exigences du produit, les paramètres DTS-node pertinents sont passés en confiance pendant le démarrage.

### 1.1 Fichiers du pilote {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3588.h
```

### 1.2 Noeud DTS {#12-dts-node}

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-rk3588";
    status = "okay";
    // 休眠log开关配置，0：关闭打印， 1：打开打印
    rockchip,sleep-debug-en = <1>;
    // 常规配置
    rockchip,sleep-mode-config = <
        (0
         | RKPM_SLP_ARMOFF_DDRPD
         | RKPM_SLP_PMU_PMUALIVE_32K
         | RKPM_SLP_PMU_DIS_OSC
         | RKPM_SLP_32K_EXT
         | RKPM_SLP_PMU_DBG
        )
        >;
    // 唤醒源配置
    rockchip,wakeup-config = <
        (0
         | RKPM_GPIO_WKUP_EN
        )
        >;
};
```

## 2. Configuration DTS {#2-dts-configuration}

Les options de configuration actuellement prises en charge sont définies dans:

```text
./include/dt-bindings/suspend/rockchip-rk3588.h
```

### 2.1 Configuration générale {#21-general-configuration}

Propriété de configuration & #160;:

```text
rockchip,sleep-mode-config = <...>;
```

Définitions de configuration:

```text
// 断电vdd_arm，需要硬件电路设计上能⽀持
#define RKPM_SLP_ARMOFF             BIT(1)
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
```

Notes: Configurez les options pour les sources de réveil requises par le produit. Pour le réveil USB, la puissance et les horloges USB doivent rester actives pendant la suspension, de sorte que RKPM_SLP_ARMOFF_LOGOFF, RKPM_SLP_PMU_DIS_OSC et RKPM_SLP_PMU_PMUALIVE_32K ne doivent pas être sélectionnés.

### 2.2 Configuration de réveil {#22-wake-up-configuration}

Propriété de configuration & #160;:

```text
rockchip,wakeup-config = <...>;
```

Définitions de configuration:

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
// USB DEV 唤醒
#define RKPM_USB_WKUP_EN        BIT(11)
// UART0唤醒
#define RKPM_UART0_WKUP_EN      BIT(12)
// VAD唤醒
#define RKPM_VAD_WKUP_EN        BIT(13)
// RK TIMER 唤醒
#define RKPM_TIMER_WKUP_EN      BIT(14)
// ⽀持所有的中断唤醒（不经过GIC管理），不推荐使⽤
#define RKPM_SYSINT_WKUP_EN     BIT(15)
// PMU内部timer唤醒（默认1s），⽤于测试和debug
#define RKPM_TIME_OUT_WKUP_EN   BIT(16)
```

Notes: RKPM_GPIO_WKUP_EN (préféré): De GPIO0–4, seules les broches GPIO0 sont prises en charge par ce mode de réveil. Les signaux d'interruption GPIO0 vont directement à la machine d'état PMU sans passer par le GIC. Lors de la conception du matériel, placer les sources de réveil nécessaires sur GPIO0 dans la mesure du possible. RKPM_CPU0_WKUP_EN (deuxième choix) : prend en charge toutes les interruptions pouvant être activées par sillage enregistrées avec le GIC par enable_irq_wake() dans le noyau, couvrant plus de sources que RKPM_GPIO_WKUP_EN. Cependant, cela distribue la gestion des sources de réveil parmi les modules du noyau, de sorte que les interruptions inattendues peuvent réveiller le système. RKPM_TIMEOUT_WAKEUP_EN: réveil par le minuteur PMU interne, avec une interruption de temps par défaut 1s; généralement utilisé seulement pour les essais de suspension/reprise pendant le développement.

### 2.3 Configuration du débogage {#23-debug-configuration}

Propriété de configuration & #160;:

```text
rockchip,sleep-mode-config = <...>;
```

Définitions de configuration:

```text
#define RKPM_SLP_TIME_OUT_WKUP      BIT(25)
#define RKPM_SLP_PMU_DBG            BIT(26)
```

Remarques de débogue : RKPM_SLP_TIME_OUT_WKUP : Lorsque le système est activé, il s'enroule automatiquement après environ 1s en suspension et seul le minuteur interne PMU peut le réveiller. Cette option est uniquement pour les essais de suspension/reprise et le débogage. RKPM_SLP_PMU_DBG produit en continu une forme d'onde sur GPIO0_A5 montrant l'état de la machine d'état PMU pendant la suspension; seulement pour les essais et le débogage de suspension/reprise.

### 2.4 Configuration de rétention des I/O {#24-io-retention-configuration}

Utilisez cette propriété pour maintenir un niveau d'E/S pendant la suspension avec vdd_logic éteint. Biens :

```text
rockchip,sleep-io-ret-config = <
    (0
    | RKPM_VCCIO1_RET_EN
    ...
    )
>;
```

Définitions de configuration:

```text
// ⽀持配置以下⼋个io域
#define RKPM_EMMCIO_RET_EN      BIT(0)
#define RKPM_VCCIO1_RET_EN      BIT(1)
#define RKPM_VCCIO2_RET_EN      BIT(2)
#define RKPM_VCCIO3_RET_EN      BIT(3)
#define RKPM_VCCIO4_RET_EN      BIT(4)
#define RKPM_VCCIO5_RET_EN      BIT(5)
#define RKPM_VCCIO6_RET_EN      BIT(6)
#define RKPM_PMUIO2_RET_EN      BIT(7)
```

Remarque : Pour conserver un niveau d'E/S, configurez son domaine d'E/S et maintenez ce domaine alimenté. Sinon, le niveau ne peut pas être retenu.

### 2.5 Configuration de la coupure virtuelle {#25-virtual-power-off-configuration}

Certains produits ne peuvent pas couper l'énergie à l'arrêt. Suspend peut remplacer l'arrêt pour réduire la consommation d'énergie. Biens :

```text
// 0：关闭假关机模式， 1：开启假关机模式；开启假关机模式后，系统⾛关机流程时就会跑到休眠流程中去
rockchip,virtual-poweroff = <...>;

// 配置关机时的唤醒中断号，系统收到唤醒中断信号后重启开机
rockchip,virtual-poweroff-irqs = < xx xx xx ...>;
```

## 3. Messages de journal {#3-log-messages}

Voici les explications des messages de confiance pendant la suspension et la reprise. Certaines lignes de sortie sont divisées pour faciliter l'annotation. Différents modes de suspension produisent des logs différents; la sortie réelle fait autorité. Biens :

```text
rockchip,sleep-debug-en = <...>;
```

0: Pas de journal de suspension; 1: Imprimer le journal de suspension. Système RK3588 suspend log:

```text
//休眠所⽤trust bl31版本及commit信息
INFO:    BL31: v2.3():v2.3-264-g378cb8595:derrick.huang

//休眠模式配置及休眠次数打印
INFO:    enter: cfg=0x5000604, sleeptimes:1

//休眠模式打印
INFO:    armoff_ddrpd
INFO:    pmu_pmualive_32k
INFO:    pmu_dis_osc
INFO:    32k ext
INFO:    pmu debug

//休眠gpio中断配置状态打印
INFO:    GPIO0_INTEN: 0xffff 0xffff 0xff7f 0xefff 0x0 0xc81e142d
INFO:    GPIO1_INTEN: 0xffff 0xffff 0xffff 0xffff 0x0 0xe82863
INFO:    GPIO2_INTEN: 0xffff 0xffff 0xffff 0xffff 0x0 0xffefcef7
INFO:    GPIO3_INTEN: 0xffff 0xffff 0xeffe 0xffff 0x0 0xf0044483
INFO:    GPIO4_INTEN: 0xffff 0xffff 0xffff 0xffff 0x0 0xe0dc2003

//休眠关键寄存器信息打印
INFO:    PMU1_PWR_CON(0x1) PMU1_CRU_PWR_CON(0x23) PMU1_WAKEUP_INT_CON(0x100)
PMU2_BUS_IDLE_ST(0x27fffff 0x0) PMU2_BUS_IDLE_ACK(0x27fffff 0x0)
PMU2_PWR_GATE_ST(0x67ffffff 0x0)
PMU2_BUS_IDLE_CON(0x0 0xfd80 0xf007) PMU2_BIU_AUTO_CON(0xffff 0xffff 0x7)
PMU2_PWR_GATE_CON(0x0 0x9000 0x3)
PMU2_VOL_GATE_CON(0x7 0x0 0x3)
PMU2_QCHANNEL_PWR_CON(0x0) PMU2_QCHANNEL_STATUS(0xfe0007f)
PMU1_DDR_PWR_CON(0x747 0x747 0x747 0x747)
PMU1_DDR_PWR_SFTCON(0x900 0x900 0x900 0x900)
PMU1_PLLPD_CON(0xffff 0x3)
PMU2_DSU_PWR_CON(0x3)
PMU2_CORE_PWR_CON0(0x1 0x1)
PMU2_CORE_AUTO_PWR_CON0(0x0 0x0)
PMU2_CLUSTER_IDLE_CON(0x75)
INFO:    PMU0_PWR_CON(0x0) PMU0_WAKEUP_INT_CON(0x0)
PMU0_DDR_RET_CON(0x0 0x0)
PMU1_GRF_SOC_CON2(0x7777) PMU0_GRF_OS_REGS9(0xd8394dc7)
```

Le système RK3588 reprend le journal :

```text
// 唤醒流程步骤打印
012376543edcba2

// 唤醒源
INFO:      gpio0_a7
INFO:    wake up status: 0x100
INFO:    the wake up information:
INFO:    GPIO0 interrupt wakeup
INFO:    GPIO0: 0x80
```

## 4. Configurations typiques {#4-typical-configurations}

### 4.1 Mode d ' arrêt logique {#41-logic-power-off-mode}

Ce mode prend en charge l'arrêt de vdd_logic pour réduire la puissance de suspension. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-rk3588";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_LOGOFF
        | RKPM_SLP_PMU_PMUALIVE_32K
        | RKPM_SLP_PMU_DIS_OSC
        | RKPM_SLP_32K_EXT
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        )
    >;
};
```

### 4.2 Uart0 réveil {#42-uart0-wake-up}

Si un réveil UART est nécessaire, préférez uart0. Il appartient à pd_pmu1 et peut réveiller le système pendant que la logique est éteinte, réduisant la consommation d'énergie. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-rk3588";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_LOGOFF
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        | RKPM_UART0_WKUP_EN
        )
    >;
};
```

Note : uart0 wake-up exige que le cristal 24M reste en marche, de sorte que son alimentation ne doit pas être désactivée.

### 4.3 Réveil de la veille {#43-pwm-wake-up}

Pour le réveil infrarouge, utilisez le réveil PWM. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-rk3588";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_DDRPD
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_CPU0_WKUP_EN
        | RKPM_GPIO_WKUP_EN
        )
    >;
};
```

Remarque : le réveil pwm exige que le cristal 24M reste en marche, de sorte que son alimentation ne doit pas être désactivée. vdd_logic doit également rester alimenté.

### 4,4 mcu de réveil {#44-mcu-wake-up}

Si le MCU PMU doit effectuer un travail pendant la suspension, comme interrompre le filtrage, utilisez le réveil MCU. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-rk3588";
    status = "okay";
    rockchip,sleep-debug-en = <1>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_DDRPD
        )
    >;
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        | RKPM_PMUMCU_CEC_WKUP_EN
        )
    >;
};
```

Note : Le réveil mcu nécessite que le cristal 24M reste en marche, de sorte que son alimentation ne doit pas être désactivée. vdd_logic doit également rester alimenté.

### 4,5 gpio réveil {#45-gpio-wake-up}

Pour le réveil de gpio0, la configuration logique de l'alimentation est suffisante car gpio0 est en pd_pmu. Pour le réveil gpio1–4, vdd_logic doit rester alimenté. Configuration & #160;:

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-rk3588";
    status = "okay";
    rockchip,sleep-debug-en = <0>;
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_DDRPD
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

Remarque : le réveil gpio1–4 nécessite que le cristal 24M reste en marche, de sorte que son alimentation ne doit pas être désactivée.

{% endraw %}
