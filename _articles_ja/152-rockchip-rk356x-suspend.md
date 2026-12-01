---
title: RockchipRK356Xシステムサスペンド:完全なDTS、ウェイクアップおよびローギングガイド
description: RockchipRK356Xシステムサスペンド:完全なDTS、ウェイクアップとローギングガイド — V1.0.0
excerpt: RockchipRK356Xシステムサスペンド:完全なDTS、ウェイクアップおよびローギングガイド
translation_key: 152-rockchip-rk356x-suspend
slug: 152-rockchip-rk356x-suspend
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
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
- スケジュール
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK356Xシステムサスペンド:完全なDTS、ウェイクアップおよびローギングガイド

中国語V1.0.0、RK356XおよびLinux 4.19/ 5.10を覆う完全な技術的なテキスト。 ArmSoMプラットフォーム参照のみ: 正確なボードの SoC、SDK/BSP、trust/ATF、カーネル、PMIC、パワーツリー、ウェイクアップピンを確認します。 ArmSoMボードの全てのサポートは確立しません。 中国語のPDFやスタンドアローンの技術的な数字は存在しません。すべての4つの言語は中国語のソースを共有します。 コード、設定、ログは、ハードウェアテスト済みのArmSoM結果ではなく、ソース例です。中断や電源コマンドは実行されません。

> 電源オフ、クロック、ウェイクソースの設定が誤って、履歴書やデータ損失の原因となる可能性があります。 ハードウェアに精通した技術者が使用前に例を検証します。 ソースコードのコメント、スペル、プレースホルダー、およびアンビグティは、定数を発明することなく保持されます。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . システム停止 {#1-system-suspend}

信頼のSoCプラットフォームでは、システム停止が信頼される プラットフォームによって実装が異なります。そのため、オプションとメソッドを中断してプラットフォーム間で転送してはならないため、このガイドはRK356Xにのみ適用されます。 典型的な操作には、電源ドメイン、IPモジュール、クロックとPLAを解除し、セルフリフレッシュにDRRを配置し、システムバスを低速クロック(24Mまたは32K)に切り替え、vdd_arm / vdd_logをオフにし、ウェイクアップソースの設定を行います。 製品固有の中断要件を満たすために、これらの設定は、ブート中にDTSノードを介して信頼するために渡されます。

### 1.1 ドライバーファイル {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3568.h
```

### 1.2 DTSノード {#12-dts-node}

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

## 2. . DTSの設定 {#2-dts-configuration}

現在サポートしている設定オプションは、次の項目で定義されています。

```text
./include/dt-bindings/suspend/rockchip-rk3568.h
```

### 2.1 一般的な構成 {#21-general-configuration}

構成プロパティ:

```text
rockchip,sleep-mode-config = <...>;
```

構成の定義:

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

### 2.2 ウェイクアップソースの設定 {#22-wake-up-source-configuration}

構成プロパティ:

```text
rockchip,wakeup-config = <...>;
```

構成の定義:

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

ウェイクアップノート:RKPM_GPIO_WKUP_ENは、GPIO0ピングループのみをウェイクアップソースとしてサポートしています。 ソースは、ハードウェア設計でGPIO0に必要なウェイクアップ信号を割り当てることをお勧めします。

### 2.3 デバッグ構成 {#23-debug-configuration}

構成プロパティ:

```text
rockchip,sleep-debug-en = <...>;
```

デバッグノート: 1 を割り当てると、デバッグ出力が有効になります。 ATF は、ログを中断/再開する際に印刷します。

## 3. . ログメッセージ {#3-log-messages}

システムの中断と再開中に、以下のとおり信頼メッセージを記述します。 一部の出力は、アノテーションの行に分割されます。 異なる低電力モードも異なるメッセージを生成する。実際の出力は権限を付与する。

RK356Xシステムはログを中断します:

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

RK356Xシステムはログを再開します:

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
