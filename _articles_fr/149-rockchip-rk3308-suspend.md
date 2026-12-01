---
title: 'Système de rochip RK3308 Suspendance: guide complet de veille et de logging'
description: 'Suspendre du système Rockchip RK3308: guide complet de veille et de logarithme DTS — V1.1.1'
excerpt: 'Système de rochip RK3308 Suspendance: guide complet de veille et de logging'
translation_key: 149-rockchip-rk3308-suspend
slug: 149-rockchip-rk3308-suspend
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
reference_products:
- P2pro
products: []
tags:
- ArmSoM
- Rockchip
- RK3308
- suspendre
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Système de rochip RK3308 Suspendance: guide complet de veille et de logging

Le chinois V1.1.1 est le point de référence technique partagé, vérifié chapitre par chapitre en fonction de la source anglaise (couverture V1.0.0, tableau de révision par V1.1.0). Portée : RK3308, Linux 4.4/4.19. La nouvelle révision chinoise décrit les changements de formatage; les chapitres techniques ont été recoupés et le libellé de la plage de valeurs explicite en anglais est noté séparément. Aucune des sources n'a de chiffres techniques autonomes. Référence de la plate-forme ArmSoM uniquement : vérifier SoC, carte, SDK/BSP, confiance, noyau, arbre de puissance et circuit de réveil. Aucun test matériel ni aucune commande de suspension/puissance n'ont été effectués.

> Les réglages incorrects de l'alimentation, de l'horloge ou de la source de réveil peuvent empêcher le retour ou causer une perte de données. Avoir un ingénieur familier avec le matériel vérifier des exemples avant l'utilisation. Les commentaires, l'orthographe, les placeholders et les ambiguïtés sont conservés sans inventer de constantes.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Système suspendu {#1-system-suspend}

Sur les plateformes SoC en confiance, la suspension du système est gérée en confiance. Les implémentations diffèrent, de sorte que les options et les méthodes d'autres plates-formes ne peuvent pas servir de référence de configuration; ce guide s'applique uniquement à RK3308. Les opérations de suspension typiques désactivent les domaines de puissance, les modules IP, les horloges et les PLL, mettent DDR en auto-réfrigérant, commutent le bus système en horloge basse vitesse (24M ou 32K), hors tension vdd_arm et configurent les sources de réveil. Pour répondre aux exigences du produit, la configuration est passée à confiance par l'intermédiaire des nœuds DTS au démarrage.

### 1.1 Fichiers du pilote {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3308.h
```

### 1.2 Noeud DTS {#12-dts-node}

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-rk3308";
    status = "okay";
    // 常规配置
    rockchip,sleep-mode-config = <
        (0
        | RKPM_PMU_HW_PLLS_PD
        | RKPM_DBG_FSM_SOUT
        )
    >;
    // 唤醒源配置
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO0_WAKEUP_EN
        )
    >;
    // 电源配置
    rockchip,pwm-regulator-config = <
        (0
        | RKPM_xxx
        )
    >;
    // reboot复位配置
    rockchip,apios-suspend = <
        (0
        | RKPM_xxx
        )
    >;
};
```

## 2. Configuration DTS {#2-dts-configuration}

Les options de configuration actuellement prises en charge sont définies dans:

```text
./include/dt-bindings/suspend/rockchip-rk3308.h
```

### 2.1 Configuration générale {#21-general-configuration}

Propriété de configuration & #160;:

```text
rockchip,sleep-mode-config = <...>;
```

Définitions de configuration:

```text
// 断电vdd_arm，需要硬件电路设计上能⽀持
#define RKPM_ARMOFF                 BIT(0)
// 关闭vad模块，不需要VAD唤醒时可关闭
#define RKPM_VADOFF                 BIT(1)
// 默认必选
#define RKPM_PMU_HW_PLLS_PD         BIT(3)
// 关闭24M晶振，最低功耗模式时可使能，需要配合选中下⾯的xxx_32K时钟源配置
#define RKPM_PMU_DIS_OSC            BIT(4)
// 使⽤PMU内部的32K时钟源作为系统时钟（相⽐外部32K时钟，推荐此⽅法）
#define RKPM_PMU_PMUALIVE_32K       BIT(5)
// 使⽤外部32K晶振作为系统时钟，不推荐
#define RKPM_PMU_EXT_32K            BIT(6)
// 默认不选
#define RKPM_DDR_SREF_HARDWARE      BIT(7)
// 默认不选
#define RKPM_DDR_EXIT_SRPD_IDLE     BIT(8)
// RKPM_ARMOFF的情况下关闭PDM的clk时钟
#define RKPM_PDM_CLK_OFF            BIT(9)
// 待机时pwm-regulator设置和maskrom⼀样的电压（否则会使⽤更低的电压，⽬前仅宽温芯⽚需要选择此项）
#define RKPM_PWM_VOLTAGE_DEFAULT    BIT(10)
```

Les modes de suspension RK3308 se répartissent en deux catégories. Les produits VAD nécessitent un réveil VAD pendant la suspension: VAD/AODEC/PDM et les horloges et IP connexes restent activés, tout comme le cristal 24M et les LLP associés. Trust vérifie d'abord si le mode lié à la VAD a été désactivé par le noyau; sinon, il suppose un produit VAD et sélectionne un mode de faible puissance prenant en charge le réveil VAD. Les produits non VAD ne nécessitent pas d'IP pour fonctionner; presque tous les modules et horloges peuvent être désactivés pour une consommation minimale. Leur horloge système peut passer à 32K ou 24M.

### 2.2 Configuration de la puissance {#22-power-configuration}

Propriété de configuration & #160;:

```text
rockchip,pwm-regulator-config = <...>;
```

Définitions de configuration:

```text
// 使⽤pwm-regulator
#define RKPM_PWM_REGULATOR          BIT(2)
```

Note de puissance: déterminer si pwm-régulateur est utilisé à partir de la conception du circuit externe du matériel.

### 2.3 Configuration de réveil {#23-wake-up-configuration}

Propriété de configuration & #160;:

```text
rockchip,wakeup-config = <...>;
```

Définitions de configuration:

```text
// ⽀持所有的中断唤醒（不经过GIC管理），不推荐使⽤
#define RKPM_ARM_PRE_WAKEUP_EN      BIT(11)
// ⽀持所有的中断唤醒（经过GIC管理的休眠可唤醒中断）
#define RKPM_ARM_GIC_WAKEUP_EN      BIT(12)
// SDMMC唤醒
#define RKPM_SDMMC_WAKEUP_EN        BIT(13)
#define RKPM_SDMMC_GRF_IRQ_WAKEUP_EN    BIT(14)
// RK TIMER唤醒
#define RKPM_TIMER_WAKEUP_EN        BIT(15)
// USB唤醒
#define RKPM_USBDEV_WAKEUP_EN       BIT(16)
// PMU内部timer唤醒（默认5s），⼀般⽤于测试休眠唤醒使⽤
#define RKPM_TIMEOUT_WAKEUP_EN      BIT(17)
// GPIO0唤醒
#define RKPM_GPIO0_WAKEUP_EN        BIT(18)
// VAD唤醒
#define RKPM_VAD_WAKEUP_EN          BIT(19)
```

Sources de réveil : RKPM_GPIO0_WAKEUP_EN est préféré. Parmi les broches GPIO0–3, seules les broches GPIO0 sont prises en charge. Leurs signaux d'interruption vont directement à la machine d'état PMU, contournant le GIC. Placez les signaux de réveil requis sur GPIO0 dans la mesure du possible dans la conception matérielle. RKPM_ARM_GIC_WAKEUP_EN est le deuxième choix :

Toutes les interruptions pouvant être activées par sillage enregistrées avec le GIC via enable_irq_wake() pendant la phase du noyau sont prises en charge, donnant plus de sources que RKPM_GPIO0_WAKEUP_EN. Cependant, la gestion de la source de sillage est répartie entre les modules du noyau et une interruption involontaire peut réveiller le système. RKPM_TIMEOUT_WAKEUP_EN utilise le minuteur interne PMU, qui s'éteint après 5s par défaut; il est normalement uniquement pour les tests de suspension/reprise de développement.

### 2.4 Configuration du débogueur {#24-debug-configuration}

Propriété de configuration & #160;:

```text
rockchip,sleep-mode-config = <...>;
```

Définitions de configuration:

```text
// 忽略
#define RKPM_DBG_INT_TIMER_TEST     BIT(22)
#define RKPM_DBG_WOARKAROUND        BIT(23)
#define RKPM_DBG_VAD_INT_OFF        BIT(24)
// 休眠时常开所有的clk
#define RKPM_DBG_CLK_UNGATE         BIT(25)
// 忽略
#define RKPM_DBG_CLKOUT             BIT(26)
// PMU状态机信号输出
#define RKPM_DBG_FSM_SOUT           BIT(27)
// 忽略
#define RKPM_DBG_FSM_STATE          BIT(28)
// DUMP某些寄存器：gpio/grf/sgrf...
#define RKPM_DBG_REG                BIT(29)
// 忽略
#define RKPM_DBG_VERBOSE            BIT(30)
#define RKPM_CONFIG_WAKEUP_END      BIT(31)
```

Remarques de débogue : activez RKPM_DBG_CLK_UNGATE si des horloges désactivées pendant la suspension sont suspectées de causer des problèmes de reprise système/module. Activez RKPM_DBG_REG si la confiance est soupçonnée de changer les valeurs de registre pendant la suspension. RKPM_DBG_FSM_SOUT fait que la machine d'état PMU produit en continu une forme d'onde spécifique sur GPIO4_D5 pendant la suspension pour indiquer son état interne.

### 2.5 Configuration de redémarrage/reset {#25-rebootreset-configuration}

Propriété de configuration & #160;:

```text
rockchip,apios-suspend = <...>;
```

Définitions de configuration:

```text
#define GLB1RST_IGNORE_PWM0        BIT(23)
#define GLB1RST_IGNORE_PWM1        BIT(24)
#define GLB1RST_IGNORE_PWM2        BIT(25)
#define GLB1RST_IGNORE_GPIO0       BIT(26)
#define GLB1RST_IGNORE_GPIO1       BIT(27)
#define GLB1RST_IGNORE_GPIO2       BIT(28)
#define GLB1RST_IGNORE_GPIO3       BIT(29)
```

Remarques de redémarrage/reset: RK3308 est par défaut le premier logiciel global réinitialisant, réinitialisant chaque module IP sur le redémarrage. Configurez les options ci-dessus pour préserver l'IP sélectionné. La source chinoise a mal formé la typographie de l'aire de répartition; la source anglaise dit explicitement pwm0–3/gpio0–3 peut éviter de se réinitialiser, tandis que la liste macro réelle ne énumère que PWM0–2 et GPIO0–3. Préserver cette divergence de source et vérifier la mise en oeuvre. Exemple GPIO : certains circuits fournissent une broche « power hold » que le logiciel doit conduire haut/bas tôt dans la démarrage pour maintenir l'alimentation du système. Il ne doit pas se remettre en marche, ou le système va s'éteindre.

## 3. Messages de journal {#3-log-messages}

Voici les explications de la confiance suspend/resume messages. Certaines sorties sont divisées en lignes pour l'annotation; différents modes de faible puissance produisent des sorties différentes. Les journaux réels font autorité. RK3308 suspend log:

```text
// 具备当唤醒源的pin脚
GPIO0_INTEN: 00000041
GPIO4_INTEN: 00001000
// kernel配置信息打印
v1.3(release):005c64b, cnt=1, config=0x8040009:armoff-hwplldown-ddrsw-gating-24M-
sout-
// 休眠流程步骤打印：每个字符都代表trust⾥的⼀个休眠步骤
0123a4
// vad相关模块的使能状态，1：使能，0：关闭
Enabling: vad(1) acodec(1) pdm(0) i2s_2(1)
// 各个模块占⽤的PLL情况， "Enabling"表⽰系统正在使⽤的PLL（因为不⼀定所有PLL都会开着）
DDR: vpll0 | VOICE(sum): vpll0 | I2S: vpll0 | PWM: dpll | Enabling: apll dpll
vpll0 | CRU_MODE: 3955
// "Disabling"表⽰待机时会被关闭的PLL
PMU Disabling: apll dpll vpll1
// PMU寄存器值（忽略）。"24Mhz"表⽰当前的系统时钟，如果当前是32K情况，则打印也随之变化体现
PMU: pd-000e wake-000c core-0bfb lo-180d hi-000e if-4001 24Mhz
// 休眠流程步骤打印。注意：打印完“wfi”就表⽰系统已经完全待机下去了！
5bRc678wfi
```

Journal de reprise de RK3308 :

```text
// 唤醒流程步骤打印
876ab543210
// 唤醒源
IRQ=89
PMU wakeup int: vad
VAD int=00000113
// 本次系统深度待机时⻓
Wfi total: 2.419s(this: 2.419s)
```

{% endraw %}
