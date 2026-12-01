---
title: RK3576システムサスペンド:パワーモード、DTSおよびウェイクアップ
description: RK3576システムサスペンド:電源モード、DTSおよびWake-up — V1.0.0
excerpt: RK3576システムサスペンド:パワーモード、DTSおよびウェイクアップ
translation_key: 153-rockchip-rk3576-suspend
slug: 153-rockchip-rk3576-suspend
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: power
products: []
tags:
- ArmSoM
- Rockchip
- RK3576
- スケジュール
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RK3576システムサスペンド:パワーモード、DTSおよびウェイクアップ

RK3576、カーネル6.10用の完全な中国ソースV1.0.0。 ArmSoMプラットフォーム参照のみ:実際のボード、SoC、SDK/BSP、信頼/BL31、カーネル、PMIC、パワーツリー、クリスタル、ウェイクアップ回路を確認します。 これは、すべてのArmSoMボード上のサポートの証拠ではありません。 中国語の元が供給されなかったり、中国語のソースに従う4つの言語すべて。 スタンドアローンの技術的な数字は含まないでください。すべての構成とログはコピー可能なテキストのままです。 ArmSoM のハードウェアテストや、中断/電源コマンドが実行されていない。

> 電源オフやウェイクアップの設定が誤った場合、履歴書の紛失やデータ損失を防止できます。 ソースマクロ、ログ値、プレースホルダーが保持されます。使用前に実際のBSPを確認してください。 パスはコードがRKPM_TIMEOUT_WKUP_ENを使用する間、RKPM_TIMEOUT_WAKEUP_ENを使用します。 たとえば、RKPM_SLP_PMIC_LP を使うが、リストされたマクロは定義しない。定義は発明されていない。 ソース製品バージョン表は、明示的にLinux 6.10を印刷します。 これは、無解決のソースの問題として保持され、黙って6.1に変更されません。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . システム停止 {#1-system-suspend}

SOCs では、b31 でシステム停止が実施されます。 実装はプラットフォーム間で異なります。そのため、他のプラットフォームから構成オプションとメソッドを中断することは変更できない参照ではありません。 ガイドはRK3576のみに適用されます。 典型的なサスペンスシーケンスは、電力ドメインとIPブロックを遮断し、クロックとPLAを無効化し、DDRを自己リフレッシュにし、システムバスを遅くするクロック(24Mまたは32K)に切り替え、vdd_arm / vdd_logを電源を切り、ウェイクアップソースを設定します。 異なる製品要件を満たすために、関連する DTS ノードの設定は、ブート中に bl31 に渡されます。

### 1.1 ドライバーファイル {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3576.h
```

### 1.2 DTSノード {#12-dts-node}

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

## 2. . DTSの設定 {#2-dts-configuration}

現在サポートしている設定オプションは、次の項目で定義されています。

```text
./include/dt-bindings/suspend/rockchip-rk3576.h
```

### 2.1 一般的な構成 {#21-general-configuration}

プロパティ

```text
rockchip,sleep-mode-config = <...>;
```

設定オプション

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

注意:製品に必要なウェイクアップソースのオプションを設定します。 USB のウェイクアップのために、USB 力およびクロックは中断の間に活動的ままにしなければならず、従って RKPM_SLP_ARMOFF_LOGOFF、RKPM_SLP_PMU_DIS_OSC および RKPM_SLP_PMU_PMUALIVE_32K は選ばれません。 RKPM_SLP_PMU_DBG: 有効にすると、PMU ステートマシンは、内部状態を一時停止する際、GPIO0_B0 の特定の波形を継続的に出力します。 中断・再開テストやデバッグのみです。

RKPM_SLP_TIME_OUT_WKUP: 有効にすると、システムが一時停止してから自動的に目覚めし、PMU内部タイマーのみがそれを覚めることができます。 このオプションは、テストを中断/再開し、デバッグするだけです。

### 2.2 ウェイクアップ構成 {#22-wake-up-configuration}

プロパティ

```text
rockchip,wakeup-config = <...>;
```

設定オプション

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

注意: RKPM_GPIO_WKUP_EN (先を細くされる):

のりょう GPIO0 –4, のみ GPIO0 ピンは、このウェイクアップモードによってサポートされています。 GPIO0 割込み信号は、GICを通さずにPMU状態のマシンに直接行きます。 ハードウェア設計中、現場で必要なウェイクアップソースを配置 GPIO0 どこでも可能です。 RKPM_CPU0_WKUP_EN (秒選択): GIC に登録される全てのウェイク可能な割り込みをサポート enable_irq_wake () カーネルでは、より多くのソースをカバー RKPM_GPIO_WKUP_EN . . . しかし、カーネルモジュール間でのウェイクアップソース管理を配布しているため、予期しない割込みはシステムが目覚める可能性があります。 RKPM_TIMEOUT_WAKEUP_EN : デフォルトの1秒のタイムアウト割込みで、内部PMUタイマーによるウェイクアップ。一般的には開発中の中断/再開テストにのみ使用されます。

### 2.3 I/O保持構成 {#23-io-retention-configuration}

このプロパティを使用して、vdd_logic がオフに保たれたまま I/O レベルを保持します。 プロパティ:

```text
rockchip,sleep-io-ret-config = <
    (0
    | RKPM_VCCIO0_RET_EN
    ...
    )
>;
```

設定オプション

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

注意: I/O レベルを保持するには、I/O ドメインを設定し、そのドメインを電源を入れておく。 それ以外の場合は、レベルを保持できません。

### 2.4 スリーピン構成 {#24-sleep-pin-configuration}

休眠ピンは、停止中に電源を切る. 実際のハードウェア設計に従ってそれらを構成して下さい。 プロパティ:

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

設定オプション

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

Note: RK3576 は、スリープピン0 を高く運転するデフォルトです。

### 2.5 仮想電源オフ構成 {#25-virtual-power-off-configuration}

一部の製品は、シャットダウン時に物理的に切断できません。 サスペンドはシャットダウンの代わりに電力消費を削減できます。 プロパティ:

```text
// 0：关闭假关机模式， 1：开启假关机模式。
rockchip,virtual-poweroff = <...>;

// 配置关机时的唤醒中断号，系统收到唤醒中断信号后重启开机
rockchip,virtual-poweroff-irqs = < xx xx xx ...>;
```

Note: ロックチップがない場合、仮想電源オフのirqsは設定されていない場合、pwm0 channel0はデフォルトのウェイクアップソースです。

## 3. . ログメッセージ {#3-log-messages}

中断と再開中にb31メッセージを記述します。 出力ラインは分割され、アノテーションが容易になります。 異なる中断された電源モードは、異なるログを生成します。実際の出力は、権限です。 プロパティ:

```text
// 0：休眠时不会打印log， 1：休眠时会打印log
rockchip,sleep-debug-en = <...>;
```

RK3576システム停止ログ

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

RK3576システム再開ログ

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

## 4. . 典型的な構成 {#4-typical-configurations}

### 4.1 論理電源オフモード {#41-logic-power-off-mode}

中断電力を削減するために、vdd_logic を切るモードです。 構成:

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

### 4.2 PMU1のパワー・オフ・モード {#42-pmu1-power-off-mode}

ロジックを電源オフするだけでなく、このモードはpd pmu1を無効にし、PMUIO1供給をオフに切り替えるサポートも行います。 ロジック電源オフモードよりも消費電力が少ない。 構成:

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

### 4.3 uart1 ウェイクアップ {#43-uart1-wake-up}

UART のウェイクアップが必要な場合は、uart1 を好みます。 pd_pmu1に属し、論理が電源オフしている間システムを目覚めることができ、電力消費を削減します。 構成:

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

注意:uart1ウェイクアップは24Mの結晶を稼働させ続けるように要求します。そのため、その供給はオフにしないでください。

### 4.4 usbウェイクアップ {#44-usb-wake-up}

USB のウェイクアップのために、できれば PMU の供給と USB 0.75V、1.8V および 3.3V の供給を結合します。 これにより、USB のウェイクアップをロジックで電源オフし、消費量を削減できます。 構成:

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

注:usb のウェイクアップは 24M の水晶を運転し続け続けるように要求します、従って供給は切り離されなければなりません。

### 4.5 プム ウェイクアップ {#45-pwm-wake-up}

赤外線ウェイクアップはPWMのウェイクアップを必要とします。 pwm0 が pd_pmu1 にあるので、赤外線を pwm0 チャネル0 に接続し、論理が消えている間システムを目覚めさせ、消費を減らすことができます。 構成:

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

注意: pwm のウェイクアップは 24M の水晶を運転し続けなければならないので、その供給は切り離さなければなりません。

### 4.6 mcu ウェイクアップ {#46-mcu-wake-up}

中断フィルタリングなどの停止中にPMU MCUが動作しない場合は、MCUウェイクアップを使用します。 構成:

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

注意: mcu のウェイクアップは 24M の水晶を運転し続け続けるように要求します、従って供給は切り離されなければなりません。 vdd_logicは、引き続き機能を維持する必要があります。

### 4.7 gpio ウェイクアップ {#47-gpio-wake-up}

gpio0 のウェイクアップでは、 ロジックの電源オフ構成は、 gpio0 が pd_pmu にあるため十分です。 gpio1–4ウェイクアップでは、vdd_logicは引き続き機能しなければなりません。 構成:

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

注意:gpio1–4ウェイクアップは24Mの結晶を稼働させ続けるように要求します。そのため、その供給はオフにしないでください。

{% endraw %}
