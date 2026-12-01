---
title: 'Système de rochip RK356X Suspendance: guide complet de veille et de logging'
description: 'Support système Rockchip RK356X: guide complet de veille et de logging DTS — V1.0.0'
excerpt: 'Système de rochip RK356X Suspendance: guide complet de veille et de logging'
translation_key: 152-rockchip-rk356x-suspend
slug: 152-rockchip-rk356x-suspend
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
reference_products:
- Sige3
- CM3
- AIM3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- RK356X
- suspendre
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Système de rochip RK356X Suspendance: guide complet de veille et de logging

Texte technique complet de la version chinoise V1.0.0, couvrant RK356X et Linux 4.19 / 5.10. Référence de la plate-forme ArmSoM uniquement: vérifier le tableau exact SoC, SDK/BSP, confiance/ATF, noyau, PMIC, arbre de puissance et épingles de réveil. Ceci n'établit pas de support pour chaque tableau ArmSoM. Pas de PDF anglais ou chiffres techniques autonomes sont présents; les quatre langues partagent la source chinoise. Le code, la configuration et les journaux sont des exemples sources, et non des résultats ArmSoM testés sur le matériel; aucune commande de suspension ou de puissance n'a été exécutée.

> Les réglages incorrects de l'alimentation, de l'horloge ou de la source de réveil peuvent empêcher le retour ou causer une perte de données. Avoir un ingénieur familier avec le matériel vérifier des exemples avant l'utilisation. Les commentaires, l'orthographe, les placeholders et les ambiguïtés sont conservés sans inventer de constantes.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Système suspendu {#1-system-suspend}

Sur les plateformes SoC avec confiance, la suspension du système est mise en place en confiance. Sa mise en œuvre diffère par plate-forme, de sorte que les options et les méthodes de suspension ne doivent pas être transférées entre plates-formes; ce guide s'applique uniquement à RK356X. Les opérations typiques comprennent l'alimentation en courant, les modules IP, les horloges et les PLL inactivables, la mise en place du DDR dans l'auto-réfrigérant, le passage du bus système à une horloge basse vitesse (24M ou 32K), l'alimentation en vdd_arm/vdd_log et la configuration des sources de réveil. Pour répondre aux exigences de suspension spécifiques du produit, ces paramètres sont passés à confiance par l'intermédiaire des nœuds DTS pendant le démarrage.

### 1.1 Fichiers du pilote {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3568.h
```

### 1.2 Noeud DTS {#12-dts-node}

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-rk3568";
    status = "okay";
    // 休眠log开关配置，0：关闭打印， 1：打开打印
    rockchip,sleep-debug-en = <1>;
    // 常规配置
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMOFF_LOGOFF
        | RKPM_SLP_CENTER_OFF
        | RKPM_SLP_HW_PLLS_OFF
        | RKPM_SLP_PMUALIVE_32K
        | RKPM_SLP_OSC_DIS
        | RKPM_SLP_PMIC_LP
        | RKPM_SLP_32K_PVTM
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
./include/dt-bindings/suspend/rockchip-rk3568.h
```

### 2.1 Configuration générale {#21-general-configuration}

Propriété de configuration & #160;:

```text
rockchip,sleep-mode-config = <...>;
```

Définitions de configuration:

```text
// 休眠 CPU 处在 WFI 状态，只有调试时⽤到
#define RKPM_SLP_WFI                    BIT(0)
// 休眠 cpu_pd power down
#define RKPM_SLP_ARMOFF                 BIT(1)
// 休眠 ddr 进⼊⾃刷新且处在 retention 状态
#define RKPM_SLP_CENTER_OFF             BIT(2)
// 休眠 logic 断电
#define RKPM_SLP_ARMOFF_LOGOFF          BIT(3)
// ⽀持 uboot 低功耗模式
#define RKPM_SLP_FROM_UBOOT             BIT(4)
// 休眠 PMIC 进⼊低功耗模式
#define RKPM_SLP_PMIC_LP                BIT(5)
// 休眠 PLL poweroff
#define RKPM_SLP_HW_PLLS_OFF            BIT(6)
// 休眠 pmu pd 切到 32k
#define RKPM_SLP_PMUALIVE_32K           BIT(7)
// 休眠 OSC 关闭
#define RKPM_SLP_OSC_DIS                BIT(8)
// 休眠 32K 时钟源由外部提供
#define RKPM_SLP_32K_EXT                BIT(9)
// 休眠 32k 时钟源由内部PVTM产⽣
#define RKPM_SLP_32K_PVTM               BIT(10)
```

### 2.2 Configuration de la source de réveil {#22-wake-up-source-configuration}

Propriété de configuration & #160;:

```text
rockchip,wakeup-config = <...>;
```

Définitions de configuration:

```text
// ⽀持enable_irq_wake的中断唤醒
#define RKPM_CPU0_WKUP_EN               BIT(0)
// ⽀持 GPIO 唤醒
#define RKPM_GPIO_WKUP_EN               BIT(4)
// ⽀持 UART0 唤醒， ，需要24M不能关闭
#define RKPM_UART0_WKUP_EN              BIT(5)
// ⽀持 SDMMC 唤醒
#define RKPM_SDMMC0_WKUP_EN             BIT(6)
#define RKPM_SDMMC1_WKUP_EN             BIT(7)
#define RKPM_SDMMC2_WKUP_EN             BIT(8)
// ⽀持 USB 唤醒
#define RKPM_USB_WKUP_EN                BIT(9)
// ⽀持 PCIE 唤醒
#define RKPM_PCIE_WKUP_EN               BIT(10)
// ⽀持 VAD 唤醒
#define RKPM_VAD_WKUP_EN                BIT(11)
// ⽀持 TIMER 唤醒，需要 24M 不能关闭
#define RKPM_TIMER_WKUP_EN              BIT(12)
// ⽀持 PWM0 唤醒，需要 24M 不能关闭
#define RKPM_PWM0_WKUP_EN               BIT(13)
// ⽀持 TIMEOUT 唤醒，⼀般⽤于调试
#define RKPM_TIMEOUT_WKUP_EN            BIT(14)
// ⽀持 USB 协议唤醒， 需要 24M 不能关闭
#define RKPM_USB_LINESTATE_WKUP_EN      BIT(16)
```

Note de réveil: RKPM_GPIO_WKUP_EN prend en charge uniquement le groupe de broches GPIO0 comme source de réveil. La source recommande d'attribuer les signaux de réveil requis à GPIO0 dans la conception matérielle.

### 2.3 Configuration du débogage {#23-debug-configuration}

Propriété de configuration & #160;:

```text
rockchip,sleep-debug-en = <...>;
```

Note de débogue : l'attribution de 1 permet la sortie de débogue. Les journaux suspendus et repris par ATF sont imprimés pendant la suspension/reprise.

## 3. Messages de journal {#3-log-messages}

Voici une explication des messages de confiance pendant la suspension et la reprise du système. Certaines sorties sont divisées en lignes pour annotation. Différents modes de faible puissance produisent également des messages différents; la sortie réelle fait autorité.

Système RK356X suspend log:

```text
// abcdegh是休眠流程进⾏到哪⼀步骤的标志
// sleep mode config 休眠模式
abcdeghINFO:    sleep mode config[0x5ec]:
INFO:           mode: RKPM_SLP_CENTER_PD
INFO:           mode: RKPM_SLP_ARMOFF_LOGOFF
INFO:           mode: RKPM_SLP_PMIC_LP
INFO:           mode: RKPM_SLP_HW_PLLS_PD
INFO:           mode: RKPM_SLP_PMUALIVE_32K
INFO:           mode: RKPM_SLP_OSC_DIS
INFO:           mode: RKPM_SLP_32K_PVTM
// ⽀持的唤醒源
INFO:    wakeup source config[0x10]:
INFO:           Enable GPIO0 interrupt as wakeup source
ijsramwfi
```

Le système RK356X reprend le journal :

```text
// 唤醒打印
INFO:    [TEST]: wakeup count: 0
INFO:    wake interput ID: 65
INFO:    WAKEUP SOURCE: 0x10
INFO:           GPIO0 interrupt as wakeup source
INFO:                   GPIO0A3
// 唤醒源
GPIO interrupt wakeup
gpio0a3中断唤醒系统
```

{% endraw %}
