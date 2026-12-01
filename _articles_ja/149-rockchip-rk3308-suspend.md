---
title: RockchipRK3308システムサスペンド:完全なDTS、ウェイクアップおよびローギングガイド
description: RockchipRK3308システムサスペンド:完全なDTS、ウェイクアップとローギングガイド — V1.1.1
excerpt: RockchipRK3308システムサスペンド:完全なDTS、ウェイクアップおよびローギングガイド
translation_key: 149-rockchip-rk3308-suspend
slug: 149-rockchip-rk3308-suspend
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: power
reference_products:
- P2pro
products: []
tags:
- ArmSoM
- Rockchip
- RK3308
- スケジュール
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK3308システムサスペンド:完全なDTS、ウェイクアップおよびローギングガイド

中国語 V1.1.1 は、英語のソースに対する章で、共有技術ベースライン(V1.0.0 をカバーし、V1.1.0 を介してリビジョンテーブル)です。 範囲: RK3308、Linux 4.4/4.19。 中国語の改訂は、フォーマット変更を記述しています。技術的な章はクロスチェックされ、英語の明示的な範囲の文言は別々に表記されています。 負のソースはスタンドアローンの技術的な数字を持っています。 ArmSoMプラットフォーム参照のみ: SoC、ボード、SDK/BSP、信頼、カーネル、パワーツリー、ウェイクアップ回路を確認します。 ハードウェアテストや、中断/電源コマンドが実行されていない。

> 電源オフ、クロック、ウェイクソースの設定が誤って、履歴書やデータ損失の原因となる可能性があります。 ハードウェアに精通した技術者が使用前に例を検証します。 ソースコードのコメント、スペル、プレースホルダー、およびアンビグティは、定数を発明することなく保持されます。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . システム停止 {#1-system-suspend}

信頼のSoCプラットフォームでは、システム停止は信頼で処理されます。 実装は異なりますので、他のプラットフォームからのオプションやメソッドは設定参照として機能できません。このガイドはRK3308のみに適用されます。 典型的なサスペンション操作は、電力ドメイン、IPモジュール、クロック、PLAをセルフリフレッシュにし、システムバスを低速クロック(24Mまたは32K)に切り替え、vdd_armを電源遮断し、ウェイクアップソースを設定します。 製品の要件を満たすために、設定は、ブート時にDTSノードを介して信頼するために渡されます。

### 1.1 ドライバーファイル {#11-driver-files}

```text
./drivers/soc/rockchip/rockchip_pm_config.c
./drivers/firmware/rockchip_sip.c
./include/dt-bindings/suspend/rockchip-rk3308.h
```

### 1.2 DTSノード {#12-dts-node}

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

## 2. . DTSの設定 {#2-dts-configuration}

現在サポートしている設定オプションは、次の項目で定義されています。

```text
./include/dt-bindings/suspend/rockchip-rk3308.h
```

### 2.1 一般的な構成 {#21-general-configuration}

構成プロパティ:

```text
rockchip,sleep-mode-config = <...>;
```

構成の定義:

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

RK3308 はモードを 2 つの部門に分類します中断します。 VAD製品は、VAD/ACODEC/PDMおよび関連するIPおよびクロックが24Mクリスタルと関連PLLを行うため、VADウェイクアップが必要です。 Trust は、カーネルが VAD 関連のモードが無効になっているかどうかを最初にチェックします。 そうでない場合は、VAD 製品が想定され、VAD のウェイクアップをサポートする低電力モードを選択します。 非VAD製品では、動作を維持するためにIPを必要としません。 ほとんどのすべてのモジュールとクロックは、最小電力消費のために無効にすることができます。 システムのクロックは32Kまたは24Mに転換できます。

### 2.2 電源構成 {#22-power-configuration}

構成プロパティ:

```text
rockchip,pwm-regulator-config = <...>;
```

構成の定義:

```text
// 使⽤pwm-regulator
#define RKPM_PWM_REGULATOR          BIT(2)
```

電源ノート: pwm 調整器が外部ハードウェア回路設計から使用されるかどうかを判断します。

### 2.3 ウェイクアップ構成 {#23-wake-up-configuration}

構成プロパティ:

```text
rockchip,wakeup-config = <...>;
```

構成の定義:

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

ウェイクソース: RKPM_GPIO0_WAKEUP_EN が優先されます。 GPIO0-3 では、GPIO0 ピンのみがサポートされています。 割込み信号はPMUの状態機械に直接、GICをバイパスします。 ハードウェア設計で可能なGPIO0の必要なウェイクアップ信号を置いて下さい。 RKPM_ARM_GIC_WAKEUP_ENは2番目の選択肢です:

カーネルステージのGICからenable_irq_wake()に登録された全てのウェイク可能な割込みがサポートされています。また、RKPM_GPIO0_WAKEUP_EN以上のソースも提供しています。 しかし、カーネルモジュール全体でウェイクソース管理が配布され、意図しない割込みはシステムが目覚める可能性があります。 RKPM_TIMEOUT_WAKEUP_EN は、デフォルトで 5 秒後に出力される PMU 内部タイマーを使用します。 通常は開発の中断/再開テストのみです。

### 2.4 デバッグ構成 {#24-debug-configuration}

構成プロパティ:

```text
rockchip,sleep-mode-config = <...>;
```

構成の定義:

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

デバッグノート: 中断時に無効なクロックがシステム/モジュールの再開問題を引き起こしていると疑われる場合は、RKPM_DBG_CLK_UNGATEを有効にします。 中断時にレジスタ値を変更することが疑われる場合は、RKPM_DBG_REGを有効にします。 RKPM_DBG_FSM_SOUT は PMU のステート・マシンを継続的に出力させます内部状態を示すために中断される間 GPIO4_D5 の特定の波形を。 停止中にPMU状態のマシン自体がハングするときにのみ便利です。

### 2.5 再起動/リセット設定 {#25-rebootreset-configuration}

構成プロパティ:

```text
rockchip,apios-suspend = <...>;
```

構成の定義:

```text
#define GLB1RST_IGNORE_PWM0        BIT(23)
#define GLB1RST_IGNORE_PWM1        BIT(24)
#define GLB1RST_IGNORE_PWM2        BIT(25)
#define GLB1RST_IGNORE_GPIO0       BIT(26)
#define GLB1RST_IGNORE_GPIO1       BIT(27)
#define GLB1RST_IGNORE_GPIO2       BIT(28)
#define GLB1RST_IGNORE_GPIO3       BIT(29)
```

メモを再起動/リセット: RK3308 は、最初のグローバルソフトウェアのリセットにデフォルトで、再起動時にすべての IP モジュールをリセットします。 選択したIPを保存するために上記のオプションを設定します。 中国語のソースには、誤字の範囲のタイポグラフィーがあります。英語のソースは、pwm0〜3 /gpio0〜3はリセットを避けることができますが、実際のマクロリストはPWM0–2とGPIO0-3を列挙します。 ソースの不透明度を保ち、実装を検証します。 GPIO例:ソフトウェアが起動時にハイ/ローを駆動し、システム電力の動作を維持しなければならない「パワーホールド」ピンをいくつか提供しています。 再起動時にリセットされなければいけません。システムが電源オフになります。

## 3. . ログメッセージ {#3-log-messages}

以下は、信頼停止/再開メッセージについて説明しています。 一部の出力は、アノテーションの行に分割されます。異なる低電力モードは異なる出力を生成する。 実際のログは、権限を付与します。 RK3308はログを中断します:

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

RK3308はログを再開します:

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
