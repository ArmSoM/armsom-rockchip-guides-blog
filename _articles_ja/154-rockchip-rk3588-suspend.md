---
title: RK3588システムサスペンド:パワーモード、DTSおよびウェイクアップ
description: RK3588システムサスペンド:電源モード、DTSおよびウェイクアップ - V1.1.0
excerpt: RK3588システムサスペンド:パワーモード、DTSおよびウェイクアップ
translation_key: 154-rockchip-rk3588-suspend
slug: 154-rockchip-rk3588-suspend
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: power
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- スケジュール
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RK3588システムサスペンド:パワーモード、DTSおよびウェイクアップ

RK3588、カーネル 5.10 用の完全な中国ソース V1.1.0。 ArmSoMプラットフォーム参照のみ:実際のボード、SoC、SDK/BSP、信頼/BL31、カーネル、PMIC、パワーツリー、クリスタル、ウェイクアップ回路を確認します。 これは、すべてのArmSoMボード上のサポートの証拠ではありません。 中国語の元が供給されなかったり、中国語のソースに従う4つの言語すべて。 スタンドアローンの技術的な数字は含まないでください。すべての構成とログはコピー可能なテキストのままです。 ArmSoM のハードウェアテストや、中断/電源コマンドが実行されていない。

> 電源オフやウェイクアップの設定が誤った場合、履歴書の紛失やデータ損失を防止できます。 ソースマクロ、ログ値、プレースホルダーが保持されます。使用前に実際のBSPを確認してください。 パスはコードがRKPM_TIME_OUT_WKUP_ENを使用する間、RKPM_TIMEOUT_WAKEUP_ENを使用します。 たとえば、RKPM_PMUMCU_CEC_WKUP_EN を使うが、リストされたマクロは定義しない。定義は発明されていない。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . システム停止 {#1-system-suspend}

信頼のSoCsでは、システム停止が信頼される。 実装はプラットフォーム間で異なります。そのため、他のプラットフォームから構成オプションとメソッドを中断することは変更できない参照ではありません。 ガイドはRK3588のみに適用されます。 典型的なサスペンスシーケンスは、電力ドメインとIPブロックを遮断し、クロックとPLAを無効化し、DDRを自己リフレッシュにし、システムバスを遅くするクロック(24Mまたは32K)に切り替え、vdd_arm / vdd_logを電源を切り、ウェイクアップソースを設定します。 異なる製品要件を満たすために、関連する DTS ノードの設定は、ブート中に信頼に渡されます。

### 1.1 ドライバーファイル {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3588.h
```

### 1.2 DTSノード {#12-dts-node}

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

## 2. . DTSの設定 {#2-dts-configuration}

現在サポートしている設定オプションは、次の項目で定義されています。

```text
./include/dt-bindings/suspend/rockchip-rk3588.h
```

### 2.1 一般的な構成 {#21-general-configuration}

構成プロパティ:

```text
rockchip,sleep-mode-config = <...>;
```

構成の定義:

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

注意:製品に必要なウェイクアップソースのオプションを設定します。 USB のウェイクアップのために、USB 力およびクロックは中断の間に活動的ままにしなければならず、従って RKPM_SLP_ARMOFF_LOGOFF、RKPM_SLP_PMU_DIS_OSC および RKPM_SLP_PMU_PMUALIVE_32K は選ばれません。

### 2.2 ウェイクアップ構成 {#22-wake-up-configuration}

構成プロパティ:

```text
rockchip,wakeup-config = <...>;
```

構成の定義:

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

注意: RKPM_GPIO_WKUP_EN (プレッダー): の GPIO0 –4, のみ GPIO0 ピンは、このウェイクアップモードによってサポートされています。 GPIO0 割込み信号は、GICを通さずにPMU状態のマシンに直接行きます。 ハードウェア設計中、現場で必要なウェイクアップソースを配置 GPIO0 どこでも可能です。 RKPM_CPU0_WKUP_EN (秒選択): GIC に登録される全てのウェイク可能な割り込みをサポート enable_irq_wake () カーネルでは、より多くのソースをカバー RKPM_GPIO_WKUP_EN . . . しかし、カーネルモジュール間でのウェイクアップソース管理を配布しているため、予期しない割込みはシステムが目覚める可能性があります。 RKPM_TIMEOUT_WAKEUP_EN : デフォルトの1秒のタイムアウト割込みで、内部PMUタイマーによるウェイクアップ。一般的には開発中の中断/再開テストにのみ使用されます。

### 2.3 デバッグ構成 {#23-debug-configuration}

構成プロパティ:

```text
rockchip,sleep-mode-config = <...>;
```

構成の定義:

```text
#define RKPM_SLP_TIME_OUT_WKUP      BIT(25)
#define RKPM_SLP_PMU_DBG            BIT(26)
```

デバッグノート:RKPM_SLP_TIME_OUT_WKUP:有効にすると、システムが中断して約1秒後に自動的に目覚めし、PMU内部タイマーのみがそれを覚めることができます。 このオプションは、テストを中断/再開し、デバッグするだけです。 RKPM_SLP_PMU_DBGは、サスペンション中にPMU状態-機械状態を示すGPIO0_A5の波形を継続的に出力します。 中断/再開テストとデバッグのみ。

### 2.4 I/O 保持構成 {#24-io-retention-configuration}

このプロパティを使用して、vdd_logic がオフに保たれたまま I/O レベルを保持します。 プロパティ:

```text
rockchip,sleep-io-ret-config = <
    (0
    | RKPM_VCCIO1_RET_EN
    ...
    )
>;
```

構成の定義:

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

注意: I/O レベルを保持するには、I/O ドメインを設定し、そのドメインを電源を入れておく。 それ以外の場合は、レベルを保持できません。

### 2.5 仮想電源オフ構成 {#25-virtual-power-off-configuration}

一部の製品は、シャットダウン時に物理的に切断できません。 サスペンドはシャットダウンの代わりに電力消費を削減できます。 プロパティ:

```text
// 0：关闭假关机模式， 1：开启假关机模式；开启假关机模式后，系统⾛关机流程时就会跑到休眠流程中去
rockchip,virtual-poweroff = <...>;

// 配置关机时的唤醒中断号，系统收到唤醒中断信号后重启开机
rockchip,virtual-poweroff-irqs = < xx xx xx ...>;
```

## 3. . ログメッセージ {#3-log-messages}

中断・再開時の信頼メッセージは以下の通りです。 出力ラインは分割され、アノテーションが容易になります。 異なる中断された電源モードは、異なるログを生成します。実際の出力は、権限です。 プロパティ:

```text
rockchip,sleep-debug-en = <...>;
```

0: ログを中断しない。 1: ログを一時停止する。 RK3588システムはログを中断します:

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

RK3588システムはログを再開します:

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

## 4. . 典型的な構成 {#4-typical-configurations}

### 4.1 論理電源オフモード {#41-logic-power-off-mode}

中断電力を削減するために、vdd_logic を切るモードです。 構成:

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

### 4.2 uart0 ウェイクアップ {#42-uart0-wake-up}

UART のウェイクアップが必要な場合は、uart0 を好みます。 pd_pmu1に属し、論理が電源オフしている間システムを目覚めることができ、電力消費を削減します。 構成:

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

注:uart0 のウェイクアップは 24M の水晶を運転し続け続けるように要求します、従って供給は切り離されなければなりません。

### 4.3 pwm ウェイクアップ {#43-pwm-wake-up}

赤外線ウェイクアップでは、PWMのウェイクアップを使用します。 構成:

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

注意: pwm のウェイクアップは 24M の水晶を運転し続けなければならないので、その供給は切り離さなければなりません。 vdd_logicは、引き続き機能を維持する必要があります。

### 4.4 mcu ウェイクアップ {#44-mcu-wake-up}

中断フィルタリングなどの停止中にPMU MCUが動作しない場合は、MCUウェイクアップを使用します。 構成:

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

注意: mcu のウェイクアップは 24M の水晶を運転し続け続けるように要求します、従って供給は切り離されなければなりません。 vdd_logicは、引き続き機能を維持する必要があります。

### 4.5 gpio ウェイクアップ {#45-gpio-wake-up}

gpio0 のウェイクアップでは、 ロジックの電源オフ構成は、 gpio0 が pd_pmu にあるため十分です。 gpio1–4ウェイクアップでは、vdd_logicは引き続き機能しなければなりません。 構成:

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

注意:gpio1–4ウェイクアップは24Mの結晶を稼働させ続けるように要求します。そのため、その供給はオフにしないでください。

{% endraw %}
