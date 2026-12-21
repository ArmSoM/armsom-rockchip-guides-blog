---
title: 'Rockchip CPUFreq 完全ガイド: CPU DVFS、OPP、PVTM およびトラブルシューティング'
description: Rockchip CPU クロック、レギュレーター、OPP テーブルを構成します。漏れ/PVTM 電圧の選択、IR ドロップ補償、温度の取り扱い、およびデバッグの例に従ってください。 ArmSoM 適応を評価するためのプラットフォーム リファレンス。
translation_key: 057-rockchip-cpufreq
slug: 057-rockchip-cpufreq
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: power
products: []
tags:
- Rockchip
- CPU周波数
- DVFS
- OPP
- PVTM
- Linux
keywords: ArmSoM Rockchip CPUFreq DVFS OPP PVTM Linux
excerpt: Rockchip CPU クロック、レギュレーター、OPP テーブルを構成します。漏れ/PVTM 電圧の選択、IR ドロップ補償、温度の取り扱い、およびデバッグの例に従ってください。 ArmSoM 適応を評価するためのプラットフォーム リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip CPUFreq 完全ガイド: CPU DVFS、OPP、PVTM およびトラブルシューティング

これは、ArmSoMハードウェアテストチュートリアルではなく、RockchipCPUFreqプラットフォームリファレンスです。 ソース製品バージョン表は、すべてのチップとLinux 4.4 / 4.19をリストします。そのステートメントは、すべてのArmSoMボードまたは現在のBSPのサポートを確立しません。 事例を適応させる前に、SOC、ボードパワー設計、PMIC/レギュレータ、クロックツリー、OPPテーブル、eFuse/OTP/PVTMサポート、SDK/BSP/カーネルドライバを確認します。 周波数、電圧、または検証なしで設定を登録する直接使用しないでください。 ログ、テストの結論および頻度限界は源に属し、ArmSoMの測定ではないです。 周波数/電圧コマンドは実行されません。 原本はV1.1.1(中国語21ページ/英語25ページ)です。各体は保持され、ソースの不整合性が文書化されます。 中国語は中国原画を使用しています。英語とロシア語は、英語の元図を使用します。 ロシアは、完全な英語の技術的な体を翻訳します。 ソースコードのコメントは保存されます。

| ソースチップの範囲 | カーネルのバージョン |
| --- | --- |
| すべてのチップ (ソースの文言、ボードごとの検証が必要) | Linux 4.4 / Linux 4.19 |

[編集メモ](/docs/rockchip-cpufreq/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . プロフィール {#1-overview}

CPUFreq は、指定されたガバナに従って CPU 周波数と電圧を動的に変更するためにカーネル開発者によって定義されたフレームワーク モデルです。 CPUの性能を考慮してCPUの消費電力を下げることが効果的です。 CPUFreq フレームワークは、ガバナー、コア、ドライバー、統計で構成されます。ソフトウェアのアーキテクチャは以下のとおりです。

![建築図は、英語の原画からPDFまで。 5月5日](/docs/rockchip-cpufreq/assets/en-p5-1.webp)

CPUFreq ガバナー：CPU 周波数をいつ変更するか、どの周波数に変更するかを決定するために使用されます。カーネルには次のガバナーが含まれています。

- 保守的：CPU 負荷に応じて周波数を動的に変更し、周波数を一定の割合で滑らかに増減します。

- ondemand：CPU負荷に応じて周波数を動的に変更します。最高周波数または最低周波数から直接変更するなど、周波数が大きく変化する場合があります。

- インタラクティブ：CPU 負荷に応じて周波数を動的に変更します。オンデマンドと比較して、応答が速く、パラメータが多く、より柔軟です。

- userspace：ユーザーモードアプリケーションが周波数を変更するためのユーザーインターフェースが提供されます。

- powersave：消費電力を優先し、周波数を常に最低値に設定します。

- パフォーマンス：パフォーマンスを優先し、周波数を常に最高の値に設定します。

- schedutil：EAS 用の特別なガバナー。 EAS (Energy Aware Scheduling) は、CPUFreq および CPU Idle の戦略と組み合わせた新世代のタスク スケジューリング戦略であり、タスクに対して実行中の CPU を選択するときに、パフォーマンスと消費電力の両方を考慮して、システムのエネルギー消費を最小限に抑え、パフォーマンスに影響を与えません。

CPUFreq コア：cpufreq ガバナー、cpufreq ドライバーをカプセル化および抽象化し、明確なインターフェイスを定義します。

CPUFreqドライバ：CPU周波数テーブルの初期化とCPU周波数の設定に使用します。

CPUFreq stats：cpufreq に関する統計を提供します。

## 2. . コードパス {#2-code-path}

ガバナー関連のコード:

```text
drivers/cpufreq/cpufreq_conservative.c /* conservative governor */
drivers/cpufreq/cpufreq_ondemand.c /* ondemand governor */
drivers/cpufreq/cpufreq_interactive.c /* interactive governor */

drivers/cpufreq/cpufreq_userspace.c /* userspace governor */
drivers/cpufreq/cpufreq_performance.c /* performance governor */
kernel/sched/cpufreq_schedutil.c /* schedutil governor */
```

統計関連のコード:

```text
drivers/cpufreq/cpufreq_stats.c
```

コア関連のコード:

```text
drivers/cpufreq/cpufreq.c
```

ドライバー関連のコード:

```text
drivers/cpufreq/cpufreq-dt.c     /* platform driver */
drivers/cpufreq/rockchip-cpufreq.c /* platform device */
drivers/soc/rockchip/rockchip_opp_select.c /* interface for changing opp */
```

## 3. . 設定 {#3-configuration}

### 3.1 メニュー構成 {#31-menuconfig}

```text
CPU Power Management --->
   CPU Frequency scaling --->
      [*] CPU Frequency scaling

      <*> CPU frequency translation statistics /* cpufreq stats */
[ ]  CPU frequency translation statistics details
[*] CPU frequency time-in-state statistics
   Default CPUFreq governor (interactive) ---> /* cpufreq governor */

<*> 'performance' governor
<*> 'powersave' governor
<*> 'userspace' governor for userspace frequency scaling
<*> 'ondemand' cpufreq policy governor
-*- 'interactive' cpufreq policy governor
<*> 'conservative' cpufreq governor
[ ] 'schedutil' cpufreq policy governor
   *** CPU frequency scaling drivers ***
<*> Generic DT based cpufreq driver /* platform driver */
< > Generic ARM big LITTLE CPUfreq driver
<*> Rockchip CPUfreq driver        /* platform device */
```

「デフォルトの CPUFreq ガバナー」を通じて、周波数スケーリング ガバナーを選択し、実際の製品要件に応じて変更できます。

### 3.2 クロック構成 {#32-clock-configuration}

プラットフォームの実際の状況に応じて、CPU ノード (通常は DTSI ファイル) に「クロック」プロパティを追加します。クロックの構成説明の詳細が必要な場合は、関連する Rockchip クロック開発ドキュメントを参照してください。

RK3326、RK3328などの非big.LITTLEコアプラットフォームでは、CPU0ノードに「クロック=&lt;&cru ARMCLK&gt;」を追加してください。 たとえば、RK3328を服用してください。

```text
cpu0: cpu@0 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   clocks = <&cru ARMCLK>;
};
```

RK3368、RK3399 などの big.LITTLE コア プラットフォームの場合は、「クロック = &lt;&cru ARMCLKB&gt;;」を追加してください。ビッグコアの各 CPU ノードに「クロック = &lt;&cru ARMCLKL&gt;;」を追加します。 RK3399 を例として、各小さなコアの CPU ノードに接続します。

```text
cpu_l0: cpu@0 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   clocks = <&cru ARMCLKL>;
};

cpu_l1: cpu@1 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";
   ...
   clocks = <&cru ARMCLKL>;
};
cpu_l2: cpu@2 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   clocks = <&cru ARMCLKL>;
};

cpu_l3: cpu@3 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";
   ...
   clocks = <&cru ARMCLKL>;
};

cpu_b0: cpu@100 {

   device_type = "cpu";
   compatible = "arm,cortex-a72", "arm,armv8";
   ...
   clocks = <&cru ARMCLKB>;
};

cpu_b1: cpu@101 {
   device_type = "cpu";
   compatible = "arm,cortex-a72", "arm,armv8";
   ...
   clocks = <&cru ARMCLKB>;
};
```

注: クロックが構成されていない場合、CPUFreq ドライバーは失敗し、次のエラーが出力されます。

```text
cpu cpu0: failed to get clock: -2
cpufreq-dt: probe of cpufreq-dt failed with error -2
```

### 3.3 レギュレータの構成 {#33-regulator-configuration}

実際の製品のハードウェア電源ソリューションに従って、CPU ノードに「cpu-supply」プロパティを追加します。これは通常、ボードレベルの DTS ファイルです。レギュレータの詳細な構成手順については、レギュレータと PMIC に関連する開発ドキュメントを参照してください。

非big.LITTLEコアプラットフォームでは、CPU0ノードに「cpu-supply」プロパティを追加し、RK3328を例に挙げてください。

```text
&i2c1 {
   status = "okay";
   rk805: rk805@18 {

      compatible = "rockchip,rk805";
      status = "okay";
      ...
      regulators {
         compatible = "rk805-regulator";
         status = "okay";
         ...
         vdd_arm: RK805_DCDC2 {
           regulator-compatible = "RK805_DCDC2";
           regulator-name = "vdd_arm";
           regulator-init-microvolt = <1225000>;

           regulator-min-microvolt = <712500>;
           regulator-max-microvolt = <1450000>;
           regulator-initial-mode = <0x1>;
           regulator-ramp-delay = <12500>;
           regulator-boot-on;
           regulator-always-on;
           regulator-state-mem {
              regulator-mode = <0x2>;
              regulator-on-in-suspend;
              regulator-suspend-microvolt = <950000>;
           };
         };

         ...
      };
   };
};

&cpu0 {
   cpu-supply = <&vdd_arm>;
};
```

big.LITTLE コアプラットフォームでは、各 CPU ノードに「cpu-supply」を追加し、RK3399 を例に挙げてください。

```text
&cpu_l0 {
   cpu-supply = <&vdd_cpu_l>;

};

&cpu_l1 {
   cpu-supply = <&vdd_cpu_l>;
};

&cpu_l2 {
   cpu-supply = <&vdd_cpu_l>;
};

&cpu_l3 {
   cpu-supply = <&vdd_cpu_l>;
};


&cpu_b0 {
   cpu-supply = <&vdd_cpu_b>;
};

&cpu_b1 {
   cpu-supply = <&vdd_cpu_b>;
};
```

注: レギュレータが設定されていない場合でも、cpufreq ドライバは正常にロードできます。電圧は変えずにCPU周波数を変えると考えられます。ただし、周波数がある値を超えると、低電圧によりクラッシュする可能性があります。

### 3.4 OPPテーブルの構成 {#34-opp-table-configuration}

カーネルは、周波数と電圧の関連構成をデバイスツリーに配置します。これらのノードを構成する構成情報を OPP テーブルと呼びます。 OPP テーブル ノードには、OPP ノードの周波数と電圧、漏れ構成プロパティ、および PVTM 構成プロパティが含まれます。

OPP の詳細な構成手順については、次のドキュメントを参照してください。

```text
Documentation/devicetree/bindings/opp/opp.txt
Documentation/power/opp.txt
```

#### 3.4.1 OPP テーブルの追加 {#341-add-opp-table}

プラットフォームの実際の状況に応じて、OPPテーブルノードを追加し、DTSIファイルで一般的に各CPUノードの下に「操作ポイントv2」プロパティを追加します。 たとえば、RK3328を服用してください。

```text
cpu0: cpu@0 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   operating-points-v2 = <&cpu0_opp_table>;
};
cpu1: cpu@1 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";
   ...
   operating-points-v2 = <&cpu0_opp_table>;
};
cpu2: cpu@2 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   operating-points-v2 = <&cpu0_opp_table>;
};
cpu3: cpu@3 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";
   ...
   operating-points-v2 = <&cpu0_opp_table>;
};

cpu0_opp_table: opp_table0 {
   compatible = "operating-points-v2";
   opp-shared; /* indicate the OPP Table is shared by multiple CPUs. */


   /*
   * The frequency conversion factor, it will be converted into a frequency by
a
   * certain algorithm, indicating the highest frequency limited by this
platform, and
   * the higher frequency will be deleted. For example, "13" is converted to
   * frequency "1296MHz", the frequency more than 1296MHz in the OPP Table will
be
   * deleted. It is used to prevent the error of filling in a high frequency

which
   * isn't supported by the platform and it would be no need generally.
   */
   rockchip,avs-scale = <13>;

   opp-408000000 {
      opp-hz = /bits/ 64 <408000000>; /* Hz */
      opp-microvolt = <950000 950000 1350000>;/* uV, <target min max> */
      /* ns, the time required to complete the transformation */
      clock-latency-ns = <40000>;
      /*
      * when suspend or the entire big or little cores are shut down, the CPU

      * frequency will be set to the OPP freqency. Only one OPP node contains
this
      * property in a OPP Table.
      */
      opp-suspend;
   };
   ...
   opp-1296000000 {
      opp-hz = /bits/ 64 <1296000000>;
      opp-microvolt = <1350000 1350000 1350000>;
      clock-latency-ns = <40000>;
   };
}
```

注: OPP テーブルに「operating-points-v2」が含まれていない場合、cpufreq は初期化に失敗し、システムは周波数と電圧を変更できず、以下のようなエラーが表示されます。

```text
cpu cpu0: OPP-v2 not supported
cpu cpu0: couldn't find opp table for cpu:0, -19
```

#### 3.4.2 OPP の削除 {#342-delete-opp}

開発者がいくつかの周波数ポイントを削除する必要がある場合は、次の方法を使用できます。

方法 1: 「status = "disabeld";」を追加します。対応する OPP ノードに送信します。例:

編集者注: ソースの説明ではこれが無効になっていますが、コードでは無効になっています。元の不一致は保持されます。実際の設定をドライバーに対して検証します。

```text
cpu0_opp_table: opp_table0 {
   compatible = "operating-points-v2";
   opp-shared;


   opp-408000000 {
      opp-hz = /bits/ 64 <408000000>;
      opp-microvolt = <950000 950000 1350000>;
      clock-latency-ns = <40000>;
   };
   ...
   opp-1296000000 {
      opp-hz = /bits/ 64 <1296000000>;
      opp-microvolt = <1350000 1350000 1350000>;
      clock-latency-ns = <40000>;
      status = "disabled";

   };
}
```

方法 2: ボードレベル DTS の「OPP Table」ノードを再引用し、「status = "disabeld";」を追加します。対応する OPP ノードに送信します。例:

編集者注: ソースの説明ではこれが無効になっていますが、コードでは無効になっています。元の不一致は保持されます。実際の設定をドライバーに対して検証します。

```text
&cpu0_opp_table {
   opp-1296000000 {

      status = "disabled";
   }；
};
```

### 3.5 漏れに応じて OPP テーブルを変更する {#35-modify-opp-table-according-to-leakage}

IDDQ (集積回路の量の流れ)、私達はまた漏出を呼ぶ。 CPUの漏出は特定の電圧を提供するときCPUのquiescent流れを意味します。破片の生産では、漏出価値はeFuseかOTPに書かれます。

#### 3.5.1 漏れ電流に応じて電圧を変更する {#351-modify-voltage-according-to-leakage}

背景: テストにより、リークの小さなチップの Vmin はリークの大きなチップよりも大きいことがわかったので、リークの大きなチップの電圧を下げて消費電力を削減し、パフォーマンスを向上させることができます。

機能説明: eFuse または OTP から CPU リーク値を取得し、特定のテーブルからの漏れに対応する電圧セレクターを取得すると、OPP ごとにプロパティ "opp-microvolt-&lt;selector&gt;" を見つけることができ、OPP のターゲット電圧です。

設定方法: まず、eFuse または OTP に関連するコードを追加する必要があります。詳細については、eFuse および OTP の関連ドキュメントを参照してください。次に、OPP Table ノードに 3 つのプロパティ「rockchip,leak-voltage-sel」、「nvmem-cells」、および「nvmem-cell-names」を追加します。一方、実際の状況に応じて、OPP ノードに「opp-microvolt-&lt;name&gt;」プロパティを追加します。これらの設定は通常、「DTSI」ファイル内にあります。 RK3328 を例に挙げます。

```text
cpu0_opp_table: cpu0-opp-table {
   compatible = "operating-points-v2";

   opp-shared;

   /*
   * Get CPU leakage from eFuse or OTP
   */
   nvmem-cells = <&cpu_leakage>;
   nvmem-cell-names = "cpu_leakage";

   /*
   * If leakage is between 1mA and 10mA, OPP will use the voltage specified by
   * opp-microvolt-L0.
   * If leakage is between 11mA and 254mA, OPP will use the voltage specified
by
   * opp-microvolt-L1

   *
   * If delete "rockchip,leakage-voltage-sel" or leakage exceed the range, OPP
will
   * use the voltage specified by "opp-microvolt".
   */
   rockchip,leakage-voltage-sel = <
      1  10  0
      11 254 1
   >;

   opp-408000000 {
      opp-hz = /bits/ 64 <408000000>;

      opp-microvolt = <950000 950000 1350000>;
      opp-microvolt-L0 = <950000 950000 1350000>;
      opp-microvolt-L1 = <950000 950000 1350000>;
      clock-latency-ns = <40000>;
      opp-suspend;
   };
   ...
   opp-1296000000 {
      opp-hz = /bits/ 64 <1296000000>;
      opp-microvolt = <1350000 1350000 1350000>;
      opp-microvolt-L0 = <1350000 1350000 1350000>;
      opp-microvolt-L1 = <1300000 1300000 1350000>;
      clock-latency-ns = <40000>;

   };
};
```

この機能をオフにするには、プロパティ "rockchip,leak-voltage-sel" を削除すると、OPP は "opp-microvolt" で指定された電圧を使用します。

編集者注: ソースの説明では、rockchip,leakage-voltage-sel が使用されていますが、コードと中国語の原文では、rockchip,leakage-voltage-sel が使用されています。この不一致は追跡可能にするために保持されます。

### 3.6 PVTM に従って OPP テーブルを変更する {#36-modify-opp-table-according-to-pvtm}

CPU PVTM (プロセス-電圧-温度モニター) は、CPU の近くに配置され、チップ間のパフォーマンスの違いを反映できるモジュールです。プロセス、電圧、温度の影響を受けます。

#### 3.6.1 PVTM に従って電圧を変更する {#361-modify-voltage-according-to-pvtm}

背景: テストの結果、小型 PVTM チップの Vmin は大型 PVTM チップよりも大きいことがわかったので、大型 PVTM チップの電圧を下げて消費電力を削減し、パフォーマンスを向上させることができます。

機能の説明: 指定された電圧と周波数での PVTM 値を取得し、それを基準温度での PVTM 値に変換し、特定のテーブルから PVTM に対応する電圧セレクターを取得します。その後、各 OPP でプロパティ「opp-microvolt-&lt;selector&gt;」を見つけることができます。これが OPP のターゲット電圧です。

設定方法: まず、PVTM に関連するコードを追加します。コードの詳細については、PVTM の関連ドキュメントを参照してください。次に、プロパティ「rockchip,pvtm-voltage-sel」、「rockchip,thermal-zone」、「rockchip,pvtm-&lt;name&gt;」を OPP テーブル ノードに追加します。さまざまなプロセスの場合は、プロパティ「nvmem-cells」と「nvmem-cell-names」を追加します。実際の条件に従って、OPP ノードに「opp-microvolt-&lt;name&gt;」を追加します。これらの設定は通常、DTSI ファイル内にあります。 RK3288 を例に挙げます。

```text
cpu0_opp_table: opp_table0 {
   compatible = "operating-points-v2";
   opp-shared;


   ...
   /*
   * Get CPU process infomation from eFuese or OTP
   * If only contains one process, you should do nothing with process_version.
   * If contains more than one's, need to adding below
   */
   nvmem-cells = <&process_version>;
   nvmem-cell-names = "process";

   /*
   * IF only one process，please add property "rockchip,pvtm-voltage-sel" to OPP

Table
   * node, and add "opp-microvolt-L0","opp-microvolt-L1" to OPP node for
distinguish
   * voltage.
   * If more than one process: for example process0 and process1, if this 2
process
   * configuration different with each other, please add "rockchip,p0-pvtm-
voltage-
   * sel","rockchip,p1-pvtm-voltage-sel" to OPP Table and add "opp-microvolt-
P0-L0",
   * "opp-microvolt-P1-L0" to OPP node for distinguish voltage
   * If this 2 process are the same process configuration, adding
"rockchip,pvtm-

   * voltage-sel" is eghough.
   *
   * If PVTM value is between 0 and 14300, OPP will use the voltage specified
by "opp-
   * microvolt-L0"
   * If PVTM value is between 14301 and 15000, OPP will use the voltage
specified by
   * "opp-microvolt-L1"
   * If PVTM value is between 15001 and 16000, OPP will use the voltage
specified by
   * "opp-microvolt-L2"
   * If PVTM value is between 15001 and 16000, OPP will use the voltage

specified by
   * "opp-microvolt-L3"
   *
   * If deleted "rockchip,pvtm-voltage-sel" or PVTM value exceeds the range of
the
   * table, OPP will use the voltage specified by "opp-microvolt".
   */
   rockchip,pvtm-voltage-sel = <
      0     14300 0
      14301 15000 1
      15001 16000 2

      16001 99999 3
   >;
   /* Before get PVTM value, chang CPU frequency to 408000Khz */
   rockchip,pvtm-freq = <408000>;
   /* Before get PVTM value, change CPU voltage to 1000000uV */
   rockchip,pvtm-volt = <1000000>;
   /* PVTM channel, format <channel sel> */
   rockchip,pvtm-ch = <0 0>;
   rockchip,pvtm-sample-time = <1000>; /* PVTM sampling time, unit is us */
   rockchip,pvtm-number = <10>; /* PVTM sampling number */
   rockchip,pvtm-error = <1000>; /* error can be afford between sampling
data */

   rockchip,pvtm-ref-temp = <35>; /* refrence temperature */
   /*
   * Proportional coefficient of temperature, when below reference temperature
use the
   * first coefficient, when higher use the second one
   */
   rockchip,pvtm-temp-prop = <(-18) (-18)>;
   rockchip,thermal-zone = "soc-thermal"; /* get temperature from soc-thermal
*/

   opp-126000000 {
      opp-hz = /bits/ 64 <126000000>;
      opp-microvolt = <950000 950000 1350000>;

      opp-microvolt-L0 = <950000 950000 1350000>;
      opp-microvolt-L1 = <950000 950000 1350000>;
      opp-microvolt-L2 = <950000 950000 1350000>;
      opp-microvolt-L3 = <950000 950000 1350000>;
      clock-latency-ns = <40000>;
   };
   ...
   opp-1608000000 {
      opp-hz = /bits/ 64 <1608000000>;
      opp-microvolt = <1350000 1350000 1350000>;
      opp-microvolt-L0 = <1350000 1350000 1350000>;
      opp-microvolt-L1 = <1350000 1350000 1350000>;

      opp-microvolt-L2 = <1300000 1300000 1350000>;
      opp-microvolt-L3 = <1250000 1250000 1350000>;
      clock-latency-ns = <40000>;
   };
};
```

この機能をオフにするには、プロパティ「rockchip,pvtm-voltage-sel」を削除すると、OPP は「opp-microvolt」で指定された電圧を使用します。

### 3.7 IR-Dropに従ってOPPテーブルを変更する {#37-modify-opp-table-according-to-ir-drop}

IR-Drop は、集積回路内の電源およびグランド ネットワークで電圧が降下または上昇する現象です。ここでは電源リップルと基板レイアウトによるリップル電圧の場合を考えます。

背景: 一部の顧客のソリューションのリップル電圧が低いことが判明しました。 EVB と同じ OPP テーブルを使用すると、一部の周波数の電圧が低くなり、システムの安定性に影響します。この場合、IR-Dropに従ってOPPテーブルを調整する必要があります。

機能の説明: 各周波数における EVB のリップルとプロトタイプ ボードのリップルの差は、この周波数に追加する必要がある電圧です。

設定方法: プロパティ「rockchip,max-volt」、「rockchip,evb-irdrop」、および「rockchip,board-irdrop」を OPP テーブル ノードに追加します。「rockchip,board-irdrop」は通常、ボードレベルの DTS ファイルで設定され、その他は DTSI ファイルで設定されます。

RK3326 を例に挙げると、DTSI は次のように構成されています。

```text
cpu0_opp_table: cpu0-opp-table {
   compatible = "operating-points-v2";

   opp-shared;

   rockchip,max-volt = <1350000>; /* the highest voltage, unit is uV */
   rockchip,evb-irdrop = <25000>; /* ripple voltage of EVB or SDK */
}
```

ボードレベルの DTS は次のように構成されます。

```text
&cpu0_opp_table {
   /*
   * max IR-drop values on different freq condition for this board!

   */
   /*
   * ripple voltage at diffrent frequencies
   * If frequency is between 0MHz-815MHz, ripple voltage is 37500uV, the target
   * voltage will add 12500uV(37500-25000(EVB ripple voltage))
   * If frequency is between 816Mhz-1119MHz, ripple voltage is 50000uV, the
target
   * voltage will add 25000uV(50000-25000(EVB ripple voltage))
   * If frequency is between 816Mhz-1119MHz, ripple voltage is 50000uV, the
target
   * voltage will add 50000uV(75000-25000(EVB ripple voltage))
   */

   rockchip,board-irdrop = <
   /*MHz MHz  uV */
      0    815   37500
      816  1119  50000
      1200 1512  75000
   >;
};
```

この機能をオフにするには、プロパティ「rockchip,board-irdrop」を削除します。

### 3.8 幅広い温度構成 {#38-wide-temperature-configuration}

広い温度とは、通常、周囲温度が - 40℃ ～ + 85℃ であることを意味します。

背景: 一部のプラットフォームは低温環境では不安定ですが、ある周波数で電圧を上げた後は安定して動作できることがわかっています。この場合、温度に応じて電圧を調整する必要があります。また、高温・高電圧下ではチップの寿命が短くなることがわかっており、温度に応じて周波数や電圧を制限することも必要です。

機能説明: 温度が特定の値より低いことをシステムが検出すると、各周波数の電圧を上昇させます。ある周波数の電圧がシステムによって制限されている最大電圧を超える場合、これらの周波数は禁止されます。つまり、これらの周波数なしで動作します。温度が常温に戻ると電圧はデフォルトの状態に戻ります。システムが温度が特定の値より高いことを検出すると、電圧が特定の値を超える頻度が制限されます。温度が正常に戻り、周波数制限が解除されます。

構成方法: 低温をサポートするには、プロパティ「rockchip,temp-hysteresis」、「rockchip,low-temp」、「rockchip,low-temp-min-volt」、「rockchip,low-temp-adjust-volt」、「rockchip,max-volt」を OPP テーブル ノードに追加します。高温をサポートするには、プロパティ「rockchip,temp-hysteresis」、「rockchip,high-temp」および「rockchip,high-temp-max-volt」を OPP テーブル ノードに追加します。これらの設定は通常、DTSI ファイル内にあります。

```text
cpu0_opp_table: opp_table0 {
   compatible = "operating-points-v2";

   opp-shared;

   /*
   * Hysteresis parameter, unit is millicelusius, prevent from entry into low
   * temperatures or high temperatures frequently
   * For example, when temperature less than 0 Celsius degrees, work on the low
   * temperature state, higher than 5 Celsius degrees, return to normal state.
   * Temperature is higher than 85 Celsius degrees work on the high temperature
state,
   * less than 80 Celsius degrees to return to normal state.
   */
   rockchip,temp-hysteresis = <5000>;
   rockchip,low-temp = <0>; /* Threshold for low temperature, millicelsius*/

   rockchip,low-temp-min-volt = <900000>; /* Minimum voltage at low
temperature, uV */
   /* In lower temperature state, add 25mV to frequency at 0-1800MHz */
   rockchip,low-temp-adjust-volt = <
      /* MHz MHz  uV */
        0    1800 25000
   >;
   /* highest voltage, unit is uV */
   rockchip,max-volt = <1250000>;

   rockchip,high-temp = <85000>; /* Threshold for high temperature,
millicelsius */

   /*
   * the highest voltage at high temperature state, if value exceeds which, the
   * frequency will be ristricted
   */
   rockchip,high-temp-max-volt = <1200000>;
   ...

}
```

## 4. . ユーザーインターフェイスの紹介 {#4-user-interface-introduction}

RK3288、RK3326、RK3328、すべてのコアは1つのクロックを共有し、同じユーザーインターフェイス "/sys/devices/system/cpu/cpufreq/policy0/"を持っています。

ビッグ・リトル・プラットフォーム(RK3368、RK3399)は、2つのクラスターがそれぞれ独立したクロックとユーザー・インタフェースを持っています。例えば、クラスター0は少しコアであり、インターフェイスは「/sys/devices/system/cpu/cpufreq/」ディレクトリにあります。この例では、クラスター1は大きなコアであり、インターフェイスはディレクトリにある」/sys/devices/system/cpu/cpufreq/in_export/cpufreq/in-exclucluc4clucluclucluclufreq/

ユーザーインターフェイスを通じて、次のようにガバナーを変更したり、現在の周波数を確認したり、周波数を変更したりすることができます。

```text
related_cpus          /* All CPUs at the same cluster*/
affected_cpus         /* All online CPUs at the same cluster */
cpuinfo_transition_latency /* the transition time of two frequencies, unit is

ns */
cpuinfo_max_freq      /* the maximun operated frequency */
cpuinfo_min_freq      /* the minimun operated frequency */
cpuinfo_cur_freq      /* current frequency get from hardware */
scaling_available_frequencies /* available frequencies */
scaling_available_governors /* available cpufreq governors */
scaling_governor      /* current cpufreq governor */
scaling_cur_freq      /* the last frequency set by software*/
scaling_max_freq      /* the maximum frequency restricted on software*/
scaling_min_freq      /* the minimum frequency restricted on software*/
scaling_setspeed      /* used to change frequency when governor is
userspace */
stats/time_in_state   /* record work time at each frequency, unit is 10ms

*/
stats/total_trans     /* record frequency scaling times */
stats/trans_table     /* record frequency scaling times of each frequency
*/
```

## 5. .. よくある質問 {#5-faq}

### 5.1 異なるプラットフォームの最大周波数 {#51-maximum-frequency-of-different-platforms}

| チップセット | ARMコア | 最大周波数 |
| --- | --- | --- |
| RK312x | 4 * A7 | 1200MHz |
| RK322x | 4 * A7 | 1464MHz |
| RK3288 | 4 * A17 | 1608MHz |
| RK3328 | 4 * A53 | 1296MHz |
| RK3368 | 4 * A53 + 4 * A53 | 1512MHz(大きい) + 1200MHz(小さい) |
| RK3399 | 2 * A72 + 4 * A53 | 1800MHz(大きい) + 1416MHz(小さい) |

### 5.2 OPPテーブルの確認方法 {#52-how-to-check-opp-table}

以下のコマンドを入力します。

```text
cat /sys/kernel/debug/opp/opp_summary
```

たとえば、PX30 を

```text
 device          rate(Hz) target(uV) min(uV) max(uV)
-------------------------------------------------------------------
 cpu0

                408000000  950000   950000  1350000
                600000000  950000   950000  1350000
                816000000  1000000 1000000  1350000
               1008000000  1125000 1125000  1350000
               1200000000  1275000 1275000  1350000
               1248000000  1300000 1300000  1350000
               1296000000  1350000 1350000  1350000
               1416000000  1350000 1350000  1350000
               1512000000  1350000 1350000  1350000
```

### 5.3 OPPの電圧変更方法 {#53-how-to-change-voltage-of-opp}

方法 1: OPP の各電圧を直接変更します。

たとえば、816MHz には 25000uV を追加します。デフォルトでは、たとえば次のようになります。

```text
opp-816000000 {
   opp-hz = /bits/ 64 <816000000>;

   opp-microvolt = <1075000 1075000 1350000>;
   opp-microvolt-L0 = <1075000 1075000 1350000>;
   opp-microvolt-L1 = <1050000 1050000 1350000>;
   opp-microvolt-L2 = <1000000 1000000 1350000>;
   opp-microvolt-L3 = <950000 950000 1350000>;
   clock-latency-ns = <40000>;
   opp-suspend;
};
```

変更後は以下のようになります。

```text
opp-816000000 {
   opp-hz = /bits/ 64 <816000000>;
   /* Unit is uV, format <target min max>, add 25000000 to target and min,

   * max is the highest voltage, don't change it.
   */
   opp-microvolt = <1100000 1100000 1350000>;
   opp-microvolt-L0 = <1100000 1100000 1350000>;
   opp-microvolt-L1 = <107500 1075000 1350000>;
   opp-microvolt-L2 = <1025000 1025000 1350000>;
   opp-microvolt-L3 = <975000 975000 1350000>;
   clock-latency-ns = <40000>;
   opp-suspend;
};
```

方法 2: IR-Drop 構成を変更して電圧を変更します。こちらのドキュメントの第 3.7 章を参照してください。

たとえば、408MHz 未満の CPU 周波数では 25000uV 増加します。たとえば、IR-Drop のデフォルトは次のようになります。

```text
&cpu0_opp_table {
   /*

   * max IR-drop values on different freq condition for this board!
   */
   /*
   * ripple voltage at diffrent frequencies
   * 0Mhz-815MHz，ripple voltage is 37500uV，the target voltage will increase by
   * 12500uV（37500-25000(EVB ripple voltage))
   * 816Mhz-1119MHz，ripple voltage is 50000uV，the target voltage will increase
by
   * 12500uV（50000-25000(EVB ripple voltage))
   * 1200Mhz-1512MHz，ripple voltage is 75000uV，the target voltage will
increase by
   * 50000uV (75000-25000(EVB ripple voltage))
   */

   rockchip,board-irdrop = <
   /*MHz MHz  uV */
      0    815   37500
      816  1119  50000
      1200 1512  75000
   >;
};
```

変更後:

```text
&cpu0_opp_table {
   /*
   * max IR-drop values on different freq condition for this board!

   */
   /*
   * ripple voltage at diffrent frequencies
   * 0Mhz-408Mhz,ripple voltage is 62500uV, the target voltage will increase by
   * 37500uV(62500-25000(EVB ripple voltage)
   * 409Mhz-815MHz，ripple voltage is 37500uV，the target voltage will increase
by
   * 12500uV(37500-25000(EVB ripple voltage))
   * 816Mhz-1119MHz，ripple voltage is 50000uV，the target voltage will increase
by

   * 12500uV(50000-25000(EVB ripple voltage))
   * 1200Mhz-1512MHz，ripple voltage is 75000uV，the target voltage will
increase by
   * 50000uV((75000-25000(EVB ripple voltage))
   */
   rockchip,board-irdrop = <
   /*MHz MHz  uV */
      0    408   62500 /* from 37500 to 62500 */
      409  815   37500
      816  1119  50000
      1200 1512  75000
   >;

};
```

### 5.4 周波数を修正する方法 {#54-how-to-fix-frequency}

方法 1: menuconfig でガバナーをユーザースペースに設定し、cru devicetree ノードで CPU 周波数を設定します。

方法2:OPPテーブルで必要ないOPPを無効化し、必要なものを一人で残します。 たとえば、RK3308 を取る, 以下のように CPU 周波数を 1008Mhz に固定します。

```text
cpu0_opp_table: cpu0-opp-table {
      compatible = "operating-points-v2";
      opp-shared;


      opp-408000000 {
         opp-hz = /bits/ 64 <408000000>;
         opp-microvolt = <950000 950000 1340000>;
         clock-latency-ns = <40000>;
         opp-suspend;
         status = "disabled";
      };
      opp-600000000 {
         opp-hz = /bits/ 64 <600000000>;
         opp-microvolt = <950000 950000 1340000>;
         clock-latency-ns = <40000>;

         status = "disabled";
      };
      opp-816000000 {
         opp-hz = /bits/ 64 <816000000>;
         opp-microvolt = <1025000 1025000 1340000>;
         clock-latency-ns = <40000>;
         status = "disabled";
      };
      opp-1008000000 {
         opp-hz = /bits/ 64 <1008000000>;
         opp-microvolt = <1125000 1125000 1340000>;
         clock-latency-ns = <40000>;
      };
   opp-1200000000 {
      opp-hz = /bits/ 64 <1200000000>;
      opp-microvolt = <1250000 1250000 1340000>;

      clock-latency-ns = <40000>;
      status = "disabled";
   };
   opp-1296000000 {
      opp-hz = /bits/ 64 <1296000000>;
      opp-microvolt = <1300000 1300000 1340000>;
      clock-latency-ns = <40000>;
      status = "disabled";
   };
};
```

方法 3: デバイスの実行時にコマンドを使用する:

RK3288 のような非大きい.LITTLE の中心のチップセットは、命令続きますあります:

```text
/* set governor to userspace */
echo userspace > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor

/* set frequency to 216MHz */
echo 216000 > /sys/devices/system/cpu/cpufreq/policy0/scaling_setspeed
```

コマンドは、RK3399 のような big.LITTLE コアチップセットの場合、次のようにします。

```text
/* set LITTLE core governor to userspace */
echo userspace > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
/* set LITTLE core frequency to 216Mhz */

echo 216000 > /sys/devices/system/cpu/cpufreq/policy0/scaling_setspeed

/* set big core governor to userspace */
echo userspace > /sys/devices/system/cpu/cpufreq/policy4/scaling_governor
/* set big core frequceny to 408Mhz */
echo 408000 > /sys/devices/system/cpu/cpufreq/policy4/scaling_setspeed
```

注意: cpufreq ノードを介して CPU 周波数を設定すると、2 つの周波数が同じ電圧を保持する場合を除き、通常は同時に電圧が変更されます。

### 5.5 現在の周波数の確認方法 {#55-how-to-check-current-frequency}

cpufreq のユーザー インターフェイスとクロックの debugfs インターフェイスにより、周波数を確認できます。

big.LITTLE コア チップセット以外の場合、コマンドは次のとおりです。

```text
/* Method 1: cpufreq userspace interface */
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq


/* Method 2: clock debug interface */
cat /sys/kernel/debug/clk/armclk/clk_rate
```

big.LITTLE コア チップセットの場合、コマンドは次のとおりです。

```text
/* Method 1: cpufreq userspace interface */
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq /* LITTLE core
frequency */

cat /sys/devices/system/cpu/cpufreq/policy4/scaling_cur_freq /* big core
frequency */

/* Method 2: clock debug interface*/
cat /sys/kernel/debug/clk/armclkl/clk_rate /* LITTLE core frequency*/
cat /sys/kernel/debug/clk/armclkb/clk_rate /* big core frequency */
```

### 5.6 現在の電圧の確認方法 {#56-how-to-check-current-voltage}

big.LITTLE コア チップセット以外の場合、コマンドは次のとおりです。

```text
/* here vdd_core is not the fixing name, please modify */
cat /sys/kernel/debug/regulator/vdd_core/voltage
```

big.LITTLE コア チップセットの場合、コマンドは次のとおりです。

```text
/* here vdd_core_l and vdd_core_b are not the fixing name, please modify */
cat /sys/kernel/debug/regulator/vdd_core_l/voltage /* LITTLE core voltage*/

cat /sys/kernel/debug/regulator/vdd_core_b/voltage /* big core voltage*/
```

### 5.7 電圧と周波数を個別に設定する方法 {#57-how-to-set-voltage-and-frequency-separately}

cpufreq ガバナーをユーザー空間に設定します。5.4 章の方法 3 を参照してください。

周波数を設定し、以下のようにクロック debugfs インターフェイスを使用します。

```text
/* For non big.LITTLE core chipset,like RK3288, set frequency to 216MHz */
echo 216000000 > /sys/kernel/debug/clk/armclk/clk_rate /* set frequency */

cat /sys/kernel/debug/clk/armclkl/clk_rate /* get frequency */

/*
 * For big.LITTLE core chipset, such as RK3399, set LITTLE core frequncy to
216MHz, set
 * big core frequency to 408MHz
 */
echo 216000000 > /sys/kernel/debug/clk/armclkl/clk_rate /* set LITTLE core
frequency */
cat /sys/kernel/debug/clk/armclkl/clk_rate /* get LITTLE core
frequency*/
echo 408000000 > /sys/kernel/debug/clk/armclkb/clk_rate /* set big core frequency
*/

cat /sys/kernel/debug/clk/armclkb/clk_rate /* get big core
frequency*/
```

電圧を設定し、以下のようにレギュレータ debugfs インターフェイスを使用します。

```text
/*
 * For non big.LITTLE core chipset,like RK3288, set voltage to 950mV
 * vdd_core is not the fixed name, please modify according to the actual

regulator
 * configuration
 */
echo 950000 > /sys/kernel/debug/regulator/vdd_core/voltage /* set voltage */
cat /sys/kernel/debug/regulator/vdd_core/voltage /* get voltage */

/*
 * For big.LITTLE core chipset, such as RK3399, LITTLE core set to 950mV, big
core set
 * to 1000mV
 * vdd_core_l and vdd_core_b are not the fixed name, please modify according to
the

 * actual regulator configuration
 */
/* set LITTLE core voltage */
echo 950000 > /sys/kernel/debug/regulator/vdd_core_l/voltage
/* get LITTLE core voltage */
cat /sys/kernel/debug/regulator/vdd_core_l/voltage
echo 950000 > /sys/kernel/debug/regulator/vdd_core_b/voltage /* set big core
voltage */
cat /sys/kernel/debug/regulator/vdd_core_b/voltage /* get big core
voltage */
```

注意: 周波数を上げる前に、まず電圧を上げてください。周波数を下げる前に、周波数を下げてから電圧を下げてください。

### 5.8 OPPの電圧の確認方法 {#58-how-to-check-the-voltage-of-the-opp}

PVTM に従って電圧の変更をサポートしている場合は、以下のコマンドを入力します。

```text
dmesg | grep pvtm
```

たとえば、RK3399 をそのまま取ります。以下にプリントします。

```text
[  0.669456] cpu cpu0: temp=22222, pvtm=138792 (140977 + -2185)
/* pvtm-volt-sel=0, opp-microvolt-L0 property will be used in little cpu OPP
table */

[  0.670601] cpu cpu0: pvtm-volt-sel=0
[  0.683008] cpu cpu4: temp=22222, pvtm=148761 (150110 + -1349)
/* pvtm-volt-sel=1, opp-microvolt-L1 property will be used in big cpu OPP table
*/
[  0.683109] cpu cpu4: pvtm-volt-sel=1
[  1.495247] rockchip-dmc dmc: Failed to get pvtm
[  3.366028] mali ff9a0000.gpu: temp=22777, pvtm=120824 (121698 + -874)
[  3.366915] mali ff9a0000.gpu: pvtm-volt-sel=0
```

同様に、漏れに応じた電圧の変更をサポートしている場合は、次のコマンドを入力すると、同様の印刷出力が表示されます。

```text
dmesg | grep leakage
```

### 5.9 漏れ電流の確認方法 {#59-how-to-check-current-leakage}

以下にコマンドを入力してください

```text
dmesg | grep leakage
```

たとえば、RK3399 CPU を以下のようにします。

```text
[  0.656175] cpu cpu0: leakage=10 /* leakage=10，little cpu leakage is 10mA */
[  0.671092] cpu cpu4: leakage=20 /* leakage=20，big cpu leakage is 20mA */
[  1.492769] rockchip-dmc dmc: Failed to get leakage

[  3.341084] mali ff9a0000.gpu: leakage=15
```

{% endraw %}
