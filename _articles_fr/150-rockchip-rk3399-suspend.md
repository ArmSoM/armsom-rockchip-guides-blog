---
title: 'Système de rochip RK3399 Suspendance: guide complet de veille et de logging'
description: 'Support système Rockchip RK3399: guide complet de veille et de logging DTS — V1.0.0'
excerpt: 'Système de rochip RK3399 Suspendance: guide complet de veille et de logging'
translation_key: 150-rockchip-rk3399-suspend
slug: 150-rockchip-rk3399-suspend
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
products: []
tags:
- ArmSoM
- Rockchip
- RK3399
- suspendre
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Système de rochip RK3399 Suspendance: guide complet de veille et de logging

Texte technique complet de la version chinoise V1.0.0, couvrant RK3399 et Linux 4.4 / 4.19. Référence de la plate-forme ArmSoM uniquement: vérifier le tableau exact SoC, SDK/BSP, confiance/ATF, noyau, PMIC, arbre de puissance et épingles de réveil. Cela n'établit pas de support pour chaque tableau ArmSoM. Pas de PDF anglais ou chiffres techniques autonomes sont présents; les quatre langues partagent la source chinoise. Le code, la configuration et les journaux sont des exemples sources, et non des résultats ArmSoM testés sur le matériel; aucune commande de suspension ou de puissance n'a été exécutée.

> Les réglages incorrects de l'alimentation, de l'horloge ou de la source de réveil peuvent empêcher le retour ou causer une perte de données. Avoir un ingénieur familier avec le matériel vérifier des exemples avant l'utilisation. Les commentaires, l'orthographe, les placeholders et les ambiguïtés sont conservés sans inventer de constantes.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Système suspendu {#1-system-suspend}

Sur les plateformes SoC en toute confiance, la suspension du système est mise en place en toute confiance. Son implémentation diffère par plate-forme, de sorte que les options et les méthodes de suspension ne doivent pas être transférées entre les plates-formes; ce guide s'applique uniquement à RK3399. Les opérations typiques comprennent l'alimentation en puissance, les horloges désactivantes et les PLL, le placement du DDR dans l'auto-réfrigérant, le passage du bus système à une horloge basse vitesse (24M ou 32K), la mise en mode veille du PMIC et la configuration des sources de réveil. Pour répondre aux exigences de suspension spécifiques du produit, ces paramètres sont passés à confiance par l'intermédiaire des nœuds DTS pendant le démarrage.

### 1.1 Fichiers du pilote {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3399.h
```

### 1.2 Noeud DTS {#12-dts-node}

```text
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-rk3399";
    status = "okay";
    // 常规配置
    rockchip,sleep-mode-config = <
        (0
        | RKPM_SLP_ARMPD
        | RKPM_SLP_PERILPPD
        | RKPM_SLP_DDR_RET
        | RKPM_SLP_CENTER_PD
        )
    >;
    // 唤醒源配置
    rockchip,wakeup-config = <
        (0
        | RKPM_GPIO_WKUP_EN
        )
    >;
    // 电源配置
    rockchip,pwm-regulator-config = <
        (0
        | PWM2_REGULATOR_EN
        )
    >;
    // 对应APIO断电
    rockchip,apios-suspend = <
        (0
        | RKPM_APIOxxx
        )
    >;
    // 休眠控制GPIO的电平，关断对应供电
    rockchip,power-ctrl =
                <&gpioX RK_PXX GPIO_ACTIVE_HIGH>;
};
```

## 2. Configuration DTS {#2-dts-configuration}

Les options de configuration actuellement prises en charge sont définies dans:

```text
./include/dt-bindings/suspend/rockchip-rk3399.h
```

### 2.1 Configuration générale {#21-general-configuration}

Propriété de configuration & #160;:

```text
rockchip,sleep-mode-config = <...>;
```

Définitions de configuration:

```text
// 休眠 CPU 处在 WFI 状态，只有调试时⽤到
#define RKPM_SLP_WFI                            (1 << 0)
// 休眠 cpu_pd power down
#define RKPM_SLP_ARMPD                          (1 << 1)
// 休眠perilp_pd power down
#define RKPM_SLP_PERILPPD                       (1 << 2)
// 休眠 ddr 进⼊⾃刷新且处在 retention 状态
#define RKPM_SLP_DDR_RET                        (1 << 3)
// 休眠 PLL power down
#define RKPM_SLP_PLLPD                          (1 << 4)
// 休眠 OSC disable，系统时钟切到 32K
#define RKPM_SLP_OSC_DIS                        (1 << 5)
// 休眠 center_pd power down
#define RKPM_SLP_CENTER_PD                      (1 << 6)
// 休眠 AP_OFF 会被拉⾼，⽤于控制 PMIC 或者其他分⽴电源进⼊休眠态
#define RKPM_SLP_AP_PWROFF                      (1 << 7)
```

### 2.2 Configuration de la puissance {#22-power-configuration}

Propriété de configuration & #160;:

```text
rockchip,pwm-regulator-config = <...>;
```

Définitions de configuration:

```text
// 使⽤ pwm-regulator
#define PWM0_REGULATOR_EN                       (1 << 0)
#define PWM1_REGULATOR_EN                       (1 << 1)
#define PWM2_REGULATOR_EN                       (1 << 2)
#define PWM3A_REGULATOR_EN                      (1 << 3)
#define PWM3B_REGULATOR_EN                      (1 << 4)
```

Note de puissance : décider s'il faut utiliser le régulateur pwm selon la conception du circuit externe. La configuration doit correspondre au matériel.

### 2.3 Configuration de réveil {#23-wake-up-configuration}

Propriété de configuration & #160;:

```text
rockchip,wakeup-config = <...>;
```

Définitions de configuration:

```text
// ⽀持所有的中断唤醒
#define RKPM_CLUSTER_L_WKUP_EN                  (1 << 0)
// ⽀持所有被指定到⼤核的中断唤醒
#define RKPM_CLUSTER_B_WKUPB_EN                 (1 << 1)
// ⽀持 GPIO 唤醒
#define RKPM_GPIO_WKUP_EN                       (1 << 2)
// ⽀持 SDIO 唤醒
#define RKPM_SDIO_WKUP_EN                       (1 << 3)
// ⽀持 SDMMC 唤醒
#define RKPM_SDMMC_WKUP_EN                      (1 << 4)
// ⽀持 TIMER 唤醒
#define RKPM_TIMER_WKUP_EN                      (1 << 6)
// ⽀持插拔 USB 唤醒
#define RKPM_USB_WKUP_EN                        (1 << 7)
// ⽀持 SOFTWARE 唤醒
#define RKPM_SFT_WKUP_EN                        (1 << 8)
// ⽀持 WDT 唤醒
#define RKPM_WDT_M0_WKUP_EN                     (1 << 9)
// ⽀持 TIMEOUT 唤醒，⼀般⽤于调试
#define RKPM_TIME_OUT_WKUP_EN                   (1 << 10)
// ⽀持 PWM 唤醒
#define RKPM_PWM_WKUP_EN                        (1 << 11)
// ⽀持 PCIE 唤醒
#define RKPM_PCIE_WKUP_EN                       (1 << 13)
// ⽀持 USB 协议唤醒
#define RKPM_USB_LINESTATE_WKUP_EN              (1 << 14)
```

Note de réveil : une interruption non enregistrée avec le GIC via enable_irq_wake() pendant la phase du noyau ne peut pas réveiller le système.

### 2.4 Configuration du débogueur {#24-debug-configuration}

Propriété de configuration & #160;:

```text
rockchip,sleep-debug-en = <...>;
```

Note de débogue : l'attribution de 1 permet la sortie de débogue. Les journaux suspendus et repris par ATF sont imprimés pendant la suspension/reprise.

### 2.5 Configuration de l'arrêt d'alimentation APIO {#25-apio-power-off-configuration}

Propriété de configuration & #160;:

```text
rockchip,apios-suspend = <...>;
```

Définitions de configuration:

```text
/* APIO 电压域 */
#define RKPM_APIO0_SUSPEND                      (1 << 0)
#define RKPM_APIO1_SUSPEND                      (1 << 1)
#define RKPM_APIO2_SUSPEND                      (1 << 2)
#define RKPM_APIO3_SUSPEND                      (1 << 3)
#define RKPM_APIO4_SUSPEND                      (1 << 4)
#define RKPM_APIO5_SUSPEND                      (1 << 5)
```

Note APIO : les domaines APIO RK3399 GPIO sont divisés en APIO1–APIO5. Si le circuit matériel le supporte, APIO peut être éteint indépendamment pendant la suspension.

### 2.6 Puissance contrôlée par GPIO {#26-gpio-controlled-power}

Propriété de configuration & #160;:

```text
rockchip,power-ctrl = <...>
```

Exemple de configuration :

```text
// 休眠将GPIO1_C1拉⾼，控制外部电源断电
rockchip,power-ctrl = <&gpio1 RK_PC1 GPIO_ACTIVE_HIGH>,
```

## 3. Messages de journal {#3-log-messages}

Voici une explication des messages de confiance pendant la suspension et la reprise du système. Certaines sorties sont divisées en lignes pour annotation. Différents modes de faible puissance produisent également des messages différents; la sortie réelle fait autorité.

Système RK3399 suspend log:

```text
// 休眠模式
INFO:    sleep mode config[0xde]:
INFO:           AP_PWROFF
INFO:           SLP_ARMPD
INFO:           SLP_PLLPD
INFO:           DDR_RET
INFO:           SLP_CENTER_PD
// ⽀持的唤醒源
INFO:    wakeup source config[0x804]:
INFO:           GPIO interrupt can wakeup system
INFO:           PWM interrupt can wakeup system
// 休眠需要控制的pwm regulator
INFO:    PWM CONFIG[0x4]:
INFO:           PWM: PWM2D_REGULATOR_EN
// 休眠需要控制的APIO
INFO:    APIOS info[0x0]:
INFO:           not config
// 通过GPIO控制的电源
INFO:    GPIO POWER INFO:
INFO:           GPIO1_C1
INFO:           GPIO1_B6
// 休眠模式寄存器的值
INFO:    PMU_MODE_CONG: 0x1466bf51
```

Le système RK3399 reprend le journal :

```text
// 唤醒打印
INFO:    RK3399 the wake up information:
INFO:    wake up status: 0x4
INFO:           GPIO interrupt wakeup
INFO:           GPIO0: 0x0
INFO:           GPIO1: 0x200000
INFO:           GPIO2: 0x0
INFO:           GPIO3: 0x0
INFO:           GPIO4: 0x0
// 唤醒源
GPIO interrupt wakeup
gpio1_c5中断唤醒系统
```

{% endraw %}
