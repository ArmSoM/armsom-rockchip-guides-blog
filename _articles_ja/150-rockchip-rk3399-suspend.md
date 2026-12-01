---
title: RockchipRK3399システムサスペンド:完全なDTS、ウェイクアップおよびローギングガイド
description: RockchipRK3399システムサスペンド:完全なDTS、ウェイクアップとローギングガイド — V1.0.0
excerpt: RockchipRK3399システムサスペンド:完全なDTS、ウェイクアップおよびローギングガイド
translation_key: 150-rockchip-rk3399-suspend
slug: 150-rockchip-rk3399-suspend
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: power
products: []
tags:
- ArmSoM
- Rockchip
- RK3399
- スケジュール
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK3399システムサスペンド:完全なDTS、ウェイクアップおよびローギングガイド

中国語V1.0.0、RK3399およびLinux 4.4/4.19を覆う完全な技術的なテキスト。 ArmSoMプラットフォーム参照のみ: 正確なボードの SoC、SDK/BSP、trust/ATF、カーネル、PMIC、パワーツリー、ウェイクアップピンを確認します。 ArmSoMボードの全てのサポートは確立しません。 中国語のPDFやスタンドアローンの技術的な数字は存在しません。すべての4つの言語は中国語のソースを共有します。 コード、設定、ログは、ハードウェアテスト済みのArmSoM結果ではなく、ソース例です。中断や電源コマンドは実行されません。

> 電源オフ、クロック、ウェイクソースの設定が誤って、履歴書やデータ損失の原因となる可能性があります。 ハードウェアに精通した技術者が使用前に例を検証します。 ソースコードのコメント、スペル、プレースホルダー、およびアンビグティは、定数を発明することなく保持されます。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . システム停止 {#1-system-suspend}

信頼のSoCプラットフォームでは、システム停止が信頼される プラットフォームによって実装が異なります。そのため、オプションとメソッドを中断してプラットフォーム間で転送してはならないため、このガイドはRK3399にのみ適用されます。 典型的な操作には、パワードメインを電力供給し、クロックとPLAを解除し、セルフリフレッシュでDRDを配置し、システムバスを低速クロック(24Mまたは32K)に切り替え、PMICをスリープモードにし、ウェイクアップソースを構成する。 製品固有の中断要件を満たすために、これらの設定は、ブート中にDTSノードを介して信頼するために渡されます。

### 1.1 ドライバーファイル {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3399.h
```

### 1.2 DTSノード {#12-dts-node}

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

## 2. . DTSの設定 {#2-dts-configuration}

現在サポートしている設定オプションは、次の項目で定義されています。

```text
./include/dt-bindings/suspend/rockchip-rk3399.h
```

### 2.1 一般的な構成 {#21-general-configuration}

構成プロパティ:

```text
rockchip,sleep-mode-config = <...>;
```

構成の定義:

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

### 2.2 電源構成 {#22-power-configuration}

構成プロパティ:

```text
rockchip,pwm-regulator-config = <...>;
```

構成の定義:

```text
// 使⽤ pwm-regulator
#define PWM0_REGULATOR_EN                       (1 << 0)
#define PWM1_REGULATOR_EN                       (1 << 1)
#define PWM2_REGULATOR_EN                       (1 << 2)
#define PWM3A_REGULATOR_EN                      (1 << 3)
#define PWM3B_REGULATOR_EN                      (1 << 4)
```

電源ノート:外部回路設計に応じてpwm-regulatorを使用するかどうかを決定します。 設定はハードウェアにマッチしなければなりません。

### 2.3 ウェイクアップ構成 {#23-wake-up-configuration}

構成プロパティ:

```text
rockchip,wakeup-config = <...>;
```

構成の定義:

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

ウェイクアップノート:カーネルステージ中にGICからenable_irq_wake()に登録されていない割込みは、システムが目覚めさせません。

### 2.4 デバッグ構成 {#24-debug-configuration}

構成プロパティ:

```text
rockchip,sleep-debug-en = <...>;
```

デバッグノート: 1 を割り当てると、デバッグ出力が有効になります。 ATF は、ログを中断/再開する際に印刷します。

### 2.5 APIO の電源オフ構成 {#25-apio-power-off-configuration}

構成プロパティ:

```text
rockchip,apios-suspend = <...>;
```

構成の定義:

```text
/* APIO 电压域 */
#define RKPM_APIO0_SUSPEND                      (1 << 0)
#define RKPM_APIO1_SUSPEND                      (1 << 1)
#define RKPM_APIO2_SUSPEND                      (1 << 2)
#define RKPM_APIO3_SUSPEND                      (1 << 3)
#define RKPM_APIO4_SUSPEND                      (1 << 4)
#define RKPM_APIO5_SUSPEND                      (1 << 5)
```

APIO ノート: RK3399 GPIO APIO ドメインは APIO1-APIO5 に分割されます。 ハードウェア回路がサポートすれば、APIOは中断時に独立して電源遮断できます。

### 2.6 GPIO制御電力 {#26-gpio-controlled-power}

構成プロパティ:

```text
rockchip,power-ctrl = <...>
```

構成例:

```text
// 休眠将GPIO1_C1拉⾼，控制外部电源断电
rockchip,power-ctrl = <&gpio1 RK_PC1 GPIO_ACTIVE_HIGH>,
```

## 3. . ログメッセージ {#3-log-messages}

システムの中断と再開中に、以下のとおり信頼メッセージを記述します。 一部の出力は、アノテーションの行に分割されます。 異なる低電力モードも異なるメッセージを生成する。実際の出力は権限を付与する。

RK3399システムはログを中断します:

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

RK3399システムはログを再開します:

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
