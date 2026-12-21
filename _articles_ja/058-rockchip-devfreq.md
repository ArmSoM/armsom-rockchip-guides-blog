---
title: 'Rockchip Devfreq 完全ガイド: GPU、DDR、および BUS DVFS'
description: レギュレーター、OPP/PVTM、IR-Drop、低温補償、シナリオ/ロード/VOP 帯域幅スケーリングを含む Rockchip GPU、DDR、BUS Devfreq 構成を完全なコマンドとソース バージョンの違いとともに理解します。
translation_key: 058-rockchip-devfreq
slug: 058-rockchip-devfreq
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: power
products: []
tags:
- Rockchip
- 開発周波数
- DVFS
- OPP
- PVTM
- Linux
keywords: ArmSoM Rockchip Devfreq DVFS OPP PVTM Linux
excerpt: レギュレーター、OPP/PVTM、IR-Drop、低温補償、シナリオ/ロード/VOP 帯域幅スケーリングを含む Rockchip GPU、DDR、BUS Devfreq 構成を完全なコマンドとソース バージョンの違いとともに理解します。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Devfreq 完全ガイド: GPU、DDR、および BUS DVFS

これは、ArmSoMハードウェアテストチュートリアルではなく、RockchipDevfreqプラットフォームリファレンスです。 ソース製品バージョン表は、すべてのチップとLinux 4.4 / 4.19をリストします。そのステートメントは、すべてのArmSoMボードまたは現在のBSPのサポートを確立しません。 事例を適応させる前に、SOC、ボードパワー設計、PMIC/レギュレータ、クロックツリー、OPPテーブル、eFuse/OTP/PVTMサポート、SDK/BSP/カーネルドライバを確認します。 周波数、電圧、または検証なしで設定を登録する直接使用しないでください。 ログ、テストの結論および頻度限界は源に属し、ArmSoMの測定ではないです。 周波数/電圧コマンドは実行されません。 中国語はV1.1.1(26ページ)、英語V1.0.0(30ページ)です。 章の構造はマッチしますが、バージョンラベルと説明は異なる。 原物を主張することなく、各完全な体が保持されます。 中国語は中国原画を使用しています。英語とロシア語は英語の元図を使用します。 ロシアは、完全な英語の技術的な体を翻訳します。 ソースコードのコメントは保存されます。

| ソースチップの範囲 | カーネルのバージョン |
| --- | --- |
| すべてのチップ (ソースの文言、ボードごとの検証が必要) | Linux 4.4 / Linux 4.19 |

[編集メモ](/docs/rockchip-devfreq/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . 導入事例 {#1-introduction}

Devfreq は、指定されたガバナに従って周波数と電圧を動的に変更するためにカーネル開発者によって定義されたフレームワーク モデルです。性能を考慮して消費電力を下げることも効果的です。 Devfreq は CPUFreq に似ていますが、CPUFreq は CPU にのみ使用され、Devfreq は CPU に加えて周波数を動的に変更する必要があるモジュールに使用されます。 Devfreq フレームワークは、ガバナー、コア、ドライバー、イベントで構成されます。ソフトウェアのフレームワークは次のとおりです。

![建築図は、英語の原画からPDFまで。 5月5日](/docs/rockchip-devfreq/assets/en-p5-1.webp)

Devfreqガバナー：周波数をいつ変更するか、どの周波数に変更するかを決定するために使用されます。カーネルには次のガバナーが含まれています。

- シンプルオンデマンド：負荷に応じて周波数を動的に変更します。

- userspace：ユーザーモードアプリケーションが周波数を変更するために提供されるユーザーインターフェース。

- powersave：消費電力を優先し、周波数を常に最低値に設定します。

- パフォーマンス：パフォーマンスを優先し、周波数を常に最高の値に設定します。

- dmc ondemand：シンプルなオンデマンドをベースとし、シーンやvop帯域幅に応じた周波数変更をサポートし、DDR周波数スケーリングに特化しています。

Devfreq コア： devfreq ガバナー、devfreq ドライバーをカプセル化および抽象化し、明確なインターフェイスを定義します。

Devfreq ドライバ：周波数テーブルの初期化と目標周波数の設定に使用します。

Devfreqイベント：デバイスの負荷情報を監視するために使用されます。

## 2. . コードパス {#2-code-path}

ガバナー関連のコード:

```text
drivers/devfreq/governor_simpleondemand.c /* simple ondemand governor */
drivers/devfreq/governor_performance.c /* performance governor */

drivers/devfreq/governor_powersave.c /* powersave governor */
drivers/devfreq/governor_userspace.c /* userspace governor */
drivers/devfreq/rockchip_dmc.c     /* dmc ondemand governor */
```

イベント関連のコード:

```text
drivers/devfreq/devfreq-event.c
drivers/devfreq/event/rockchip-dfi.c /* monitor DDR read and write cycles */
drivers/devfreq/event/rockchip-nocp.c /* monitor bytes accessed by each module */
```

コア関連のコード:

```text
drivers/devfreq/devfreq.c
```

ドライバー関連のコード:

```text
drivers/devfreq/rockchip_dmc.c                  /* DMC driver
*/

drivers/gpu/arm/midgard/backend/gpu/mali_kbase_devfreq.c /* GPU driver
*/
drivers/gpu/arm/bifrost_for_linux/backend/gpu/mali_kbase_devfreq.c /* GPU driver
*/
drivers/gpu/arm/bifrost/backend/gpu/mali_kbase_devfreq.c /* GPU driver
*/
drivers/gpu/arm/mali400/mali/linux/mali_devfreq.c /* GPU driver
*/
drivers/devfreq/rockchip_bus.c                  /* bus driver
*/
drivers/soc/rockchip/rockchip_opp_select.c    /* interface for
opp */
```

## 3. . メニュー設定 {#3-menuconfig-configuration}

```text
Device Drivers --->
   [*] Generic Dynamic Voltage and Frequency Scaling (DVFS) support --->
      --- Generic Dynamic Voltage and Frequency Scaling (DVFS) support

         *** DEVFREQ Governors *** /* devfreq governor */
      -*- Simple Ondemand
<*> Performance
<*> Powersave
   *** DEVFREQ Drivers ***

<*> ARM ROCKCHIP BUS DEVFREQ Driver /* bus devfreq driver */
<*> ARM ROCKCHIP DMC DEVFREQ Driver /* dmc devfreq driver */
[*] DEVFREQ-Event device Support --->
   --- DEVFREQ-Event device Support
   -*- ROCKCHIP DFI DEVFREQ event Driver /* dfi event driver */
   /* nocp event driver */
   <*> ROCKCHIP NoC (Network On Chip) Probe DEVFREQ event Driver
```

実際の状況に応じて、異なるプラットフォームの構成を変更してください。

## 4. . デバイスツリー構成 {#4-device-tree-configuration}

### 4.1 GPU DVFS 構成 {#41-gpu-dvfs-configuration}

#### 4.1.1 クロック構成 {#411-clock-configuration}

プラットフォームの実際の状況に応じて、一般的にDTSIファイルにあるGPUノードに「クロック」と「クロックネーム」プロパティを追加します。クロックの設定説明の詳細については、関連するRockchipクロック開発ドキュメントを参照してください。たとえば、RK3399を服用してください。

```text
gpu: gpu@ff9a0000 {
   compatible = "arm,malit860",

            "arm,malit86x",
            "arm,malit8xx",
            "arm,mali-midgard";
   ...
   clocks = <&cru ACLK_GPU>;
   clock-names = "clk_mali";
   ...
};
```

#### 4.1.2 レギュレータの構成 {#412-regulator-configuration}

製品ハードウェアの電源ソリューションによると、一般的にボードレベルのDTSファイルであるGPUノードに「mali-supply」プロパティを追加します。 レギュレータの詳細な設定手順については、レギュレータとPMICに関連する開発文書を参照してください。 RK3399を例に挙げてください。

```text
&i2c0 {
   ...
   vdd_gpu: syr828@41 {

      compatible = "silergy,syr828";
      reg = <0x41>;
      vin-supply = <&vcc5v0_sys>;
      regulator-compatible = "fan53555-reg";
      pinctrl-0 = <&vsel2_gpio>;

      vsel-gpios = <&gpio1 14 GPIO_ACTIVE_HIGH>;
      regulator-name = "vdd_gpu";
      regulator-min-microvolt = <712500>;
      regulator-max-microvolt = <1500000>;
      regulator-ramp-delay = <1000>;
      fcs,suspend-voltage-selector = <1>;
      regulator-always-on;
      regulator-boot-on;
      regulator-initial-state = <3>;
         regulator-state-mem {
         regulator-off-in-suspend;
      };

   };
};

&gpu {
   status = "okay";
   mali-supply = <&vdd_gpu>;
};
```

#### 4.1.3 OPPテーブルの構成 {#413-opp-table-configuration}

カーネルは、周波数と電圧の関連構成をデバイスツリーに配置します。これらのノードを構成する構成情報を OPP テーブルと呼びます。 OPP テーブル ノードには、OPP ノードの周波数と電圧、漏れ構成プロパティ、および PVTM 構成プロパティが含まれます。

OPP の詳細な構成手順については、次のドキュメントを参照してください。

```text
Documentation/devicetree/bindings/opp/opp.txt
Documentation/power/opp.txt
```

##### 4.1.3.1 OPP テーブルの追加 {#4131-add-opp-table}

プラットフォームの実際の状況に応じて、OPPテーブルノードを追加し、一般的にDTSIファイルにあるGPUノードに「操作ポイントv2」プロパティを追加します。 たとえば、RK3399 を 取ります。

```text
&gpu {
   operating-points-v2 = <&gpu_opp_table>;

};

gpu_opp_table: opp-table2 {
   compatible = "operating-points-v2";

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>; /* unit in Hz */
      opp-microvolt = <800000>;    /* unit in uV */
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;

      opp-microvolt = <1100000>;
   };
}
```

##### 4.1.3.2 OPP の削除 {#4132-delete-opp}

開発者がいくつかの周波数ポイントを削除する必要がある場合は、次の方法を使用できます。

方法 1: 「status = "disabeld";」を追加します。対応する OPP ノードに送信します。例:

編集者注: ソースの説明ではこれが無効になっていますが、コードでは無効になっています。元の不一致は保持されます。実際の設定をドライバーに対して検証します。

```text
gpu_opp_table: opp-table2 {
   compatible = "operating-points-v2";


   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>; /* unit in Hz */
      opp-microvolt = <800000>;    /* unit in uV */
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;
      opp-microvolt = <1100000>;
      status = "disabled";
   };
}
```

方法 2: ボードレベル DTS で OPP テーブル ノードを再引用し、「status = "disabeld";」を追加します。対応する OPP ノードに送信します。例:

編集者注: ソースの説明ではこれが無効になっていますが、コードでは無効になっています。元の不一致は保持されます。実際の設定をドライバーに対して検証します。

```text
&gpu_opp_table {
   opp-800000000 {

      status = "disabled";
   }；
};
```

#### 4.1.4 漏れに応じて OPP テーブルを変更する {#414-modify-opp-table-according-to-leakage}

IDDQ (集積回路のQuiescentの流れ)、私達はまたそれを漏出と呼びます。GPUの漏出は特定の電圧を提供するときGPUのquiescent流れを意味します。GPUがVD論理にある場合、GPUの漏出は論理漏出と等しいです、それはVDの論理に特定の電圧を提供し、キセントの現在の価値を得ます。作り出す破片では、漏出価値はeFuseかOTPに書かれます。

##### 4.1.4.1 漏れ電流に応じて電圧を変更する {#4141-modify-voltage-according-to-leakage}

背景: テストにより、リークの小さなチップの Vmin はリークの大きなチップよりも大きいことがわかったので、リークの大きなチップの電圧を下げて消費電力を削減し、パフォーマンスを向上させることができます。

機能説明: eFuse または OTP から GPU リーク値を取得し、特定のテーブルからの漏れに対応する電圧セレクタを取得すると、各 OPP のプロパティ "opp-microvolt-&lt;selector&gt;" を見つけることができ、OPP のターゲット電圧です。

設定方法: まず、eFuse または OTP に関連するコードを追加する必要があります。詳細については、eFuse および OTP の関連ドキュメントを参照してください。次に、3 つのプロパティ「rockchip,leak-voltage-sel」、「nvmem-cells」、および「nvmem-cell-names」を OPP テーブル ノードに追加します。同時に、実際の状況に応じて、OPP ノードに「opp-microvolt-&lt;name&gt;」を追加します。これらの設定は通常、DTSI ファイル内にあります。 RK3328 を例に挙げます。

編集者注: ソースの説明では、rockchip,leakage-voltage-sel が使用されていますが、コードと中国語の原文では、rockchip,leakage-voltage-sel が使用されています。この不一致は追跡可能にするために保持されます。

```text
gpu_opp_table: gpu-opp-table {
   compatible = "operating-points-v2";


   /*
   * Get GPU leakage from eFuse or OTP
   */
   nvmem-cells = <&gpu_leakage>;
   nvmem-cell-names = "gpu_leakage";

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

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>;
      opp-microvolt = <950000>;

      opp-microvolt-L0 = <950000>;
      opp-microvolt-L1 = <950000>;
   };
   ...
   opp-500000000 {
      opp-hz = /bits/ 64 <500000000>;
      opp-microvolt = <1150000>;
      opp-microvolt-L0 = <1150000>;
      opp-microvolt-L1 = <1100000>;
   };
};
```

この機能をオフにするには、プロパティ「rockchip,leak-voltage-sel」を削除すると、OPP は「opp-microvolt」で指定された電圧を使用します。

編集者注: ソースの説明では、rockchip,leakage-voltage-sel が使用されていますが、コードと中国語の原文では、rockchip,leakage-voltage-sel が使用されています。この不一致は追跡可能にするために保持されます。

#### 4.1.5 PVTM に従って OPP テーブルを変更する {#415-modify-opp-table-according-to-pvtm}

GPU PVTM (プロセス-電圧-温度モニター) は、GPU の近くに配置されるモジュールで、チップ間のパフォーマンスの違いを反映できます。プロセス、電圧、温度の影響を受けます。

##### 4.1.5.1 PVTM に従って電圧を変更する {#4151-modify-voltage-according-to-pvtm}

背景: テストの結果、小型 PVTM チップの Vmin は大型 PVTM チップよりも大きいことがわかったので、大型 PVTM チップの電圧を下げて消費電力を削減し、パフォーマンスを向上させることができます。

機能の説明: 指定された電圧と周波数での PVTM 値を取得し、それを基準温度での PVTM 値に変換し、特定のテーブルから PVTM に対応する電圧セレクターを取得します。その後、各 OPP でプロパティ「opp-microvolt-&lt;selector&gt;」を見つけることができます。これが OPP のターゲット電圧です。

設定方法: まず、PVTM に関連するコードを追加します。コードの詳細については、PVTM の関連ドキュメントを参照してください。次に、プロパティ「rockchip,pvtm-voltage-sel」、「rockchip,thermal-zone」、「rockchip,pvtm-&lt;name&gt;」を OPP テーブル ノードに追加します。さまざまなプロセスの場合は、プロパティ「nvmem-cells」と「nvmem-cell-names」を追加します。実際の条件に従って、OPP ノードに「opp-microvolt-&lt;name&gt;」を追加します。これらの設定は通常、DTSI ファイル内にあります。 RK3399 を例に挙げます。

```text
gpu_opp_table: opp-table2 {
   compatible = "operating-points-v2";


   /*
   * If PVTM value is between 0 and 121000, OPP will use the voltage specified
by
   * "opp-microvolt-L0"
   * If PVTM value is between 121001 and 125500, OPP will use the voltage
specified by
   * "opp-microvolt-L1"
   * If PVTM value is between 125501 and 128500, OPP will use the voltage
specified by
   * "opp-microvolt-L2"
   * If PVTM value is between 128501 and 999999, OPP will use the voltage
specified by

   * "opp-microvolt-L3"
   *
   * If deleted "rockchip,pvtm-voltage-sel" or PVTM value exceeds the range of
the
   * table, OPP will use the voltage specified by "opp-microvolt".
   */
   rockchip,pvtm-voltage-sel = <
      0     121000 0
      121001 125500 1
      125501 128500 2

      128501 999999 3
   >;
   /* Before get PVTM value, change GPU frequency to 200000Khz */
   rockchip,pvtm-freq = <200000>;
   /* Before get PVTM value, change GPU voltage to 900000uV */
   rockchip,pvtm-volt = <900000>;
   /* PVTM channel, format <channel sel> */
   rockchip,pvtm-ch = <3 0>;
   rockchip,pvtm-sample-time = <1000>; /* PVTM sampling time, unit is us */
   rockchip,pvtm-number = <10>; /* PVTM sampling number */
   rockchip,pvtm-error = <1000>; /* error can be afford between sampling
data */

   rockchip,pvtm-ref-temp = <41>; /* refrence temperature */
   /*
   * Proportional coefficient of temperature, when below reference temperature
use the
   * first coefficient, when higher use the second one
   */
   rockchip,pvtm-temp-prop = <46 12>;
   rockchip,thermal-zone = "gpu-thermal"; /* get temperature from soc-thermal
*/

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>;
      opp-microvolt = <800000>;

      opp-microvolt-L0 = <800000>;
      opp-microvolt-L1 = <800000>;
      opp-microvolt-L2 = <800000>;
      opp-microvolt-L3 = <800000>;
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;
      opp-microvolt = <1100000>;
      opp-microvolt-L0 = <1100000>;
      opp-microvolt-L1 = <1075000>;
      opp-microvolt-L2 = <1050000>;

      opp-microvolt-L3 = <1025000>;
   };
};
```

この機能をオフにするには、プロパティ「rockchip,pvtm-voltage-sel」を削除すると、OPP は「opp-microvolt」で指定された電圧を使用します。

#### 4.1.6 IR-Dropに従ってOPPテーブルを変更する {#416-modify-opp-table-according-to-ir-drop}

IR-Drop は、集積回路内の電源およびグランド ネットワークで電圧が降下または上昇する現象です。ここでは電源リップルと基板レイアウトによるリップル電圧の場合を考えます。

背景: 一部の顧客のソリューションのリップル電圧が低いことが判明しました。 EVB と同じ OPP テーブルを使用すると、一部の周波数の電圧が低くなり、システムの安定性に影響します。この場合、IR-Dropに従ってOPPテーブルを調整する必要があります。

機能の説明: 各周波数における EVB のリップルとプロトタイプ ボードのリップルの差は、この周波数に追加する必要がある電圧です。

補足は CN PDF p.3 から翻訳されました。 11、§4.1.6: 結果として生じる電圧が最大許容電圧を超える場合、その動作点は削除されます。

設定方法: プロパティ「rockchip,max-volt」、「rockchip,evb-irdrop」、および「rockchip,board-irdrop」を OPP テーブル ノードに追加します。「rockchip,board-irdrop」は通常、ボードレベルの DTS ファイルで設定され、その他は DTSI ファイルで設定されます。

たとえば、RK3326 を呼び出して、DTSI は次のようになります。

```text
gpu_opp_table: gpu-opp-table {
   compatible = "operating-points-v2";


   rockchip,max-volt = <1175000>; /* the highest voltage, unit is uV */
   rockchip,evb-irdrop = <25000>; /* ripple voltage of EVB or SDK */
   ...
}
```

ボードレベルの DTS は次のように構成されます。

```text
&gpu_opp_table {
   /*

   * max IR-drop values on different freq condition for this board!
   */
   /*
   * ripple voltage at diffrent frequencies
   * If frequency is between 200Mhz-520MHz, ripple voltage is 50000uV, the
target
   * voltage will add 25000uV(50000-25000(EVB ripple voltage))
   */
   rockchip,board-irdrop = <
      /* MHz MHz uV */
        200 520 50000
   >;
};
```

この機能をオフにするには、プロパティ「rockchip,board-irdrop」を削除します。

#### 4.1.7 幅広い温度構成 {#417-wide-temperature-configuration}

広い温度とは、通常、周囲温度が - 40℃ ～ + 85℃ であることを意味します。

背景: 一部のプラットフォームは低温環境では不安定ですが、ある周波数で電圧を上げると安定することが判明しています。この場合、温度に応じて電圧を調整する必要があります。

機能説明: 温度が特定の値より低いことをシステムが検出すると、各周波数の電圧を上昇させます。ある周波数の電圧がシステムによって制限されている最大電圧を超える場合、これらの周波数は禁止されます。つまり、これらの周波数なしで動作します。温度が常温に戻ると電圧はデフォルトの状態に戻ります。

構成方法: 低温をサポートするには、プロパティ「rockchip,temp-hysteresis」、「rockchip,low-temp」、「rockchip,low-temp-min-volt」、「rockchip,low-temp-adjust-volt」、「rockchip,max-volt」を OPP テーブル ノードに追加します。

これらの設定は、一般的にDTSIファイルで、RK3399を例にとります。

```text
gpu_opp_table: opp-table2 {
   compatible = "operating-points-v2";


   /*
   * Hysteresis parameter, unit is millicelusius, prevent from entry into low
   * temperatures or high temperatures frequently
   * For example, when temperature less than 0 Celsius degrees, work on the low
   * temperature state, higher than 5 Celsius degrees, return to normal state.
   */
   rockchip,temp-hysteresis = <5000>;
   rockchip,low-temp = <0>; /* Threshold for low temperature,
millicelsius */
   rockchip,low-temp-min-volt = <900000>; /* Minimum voltage at low temperature,
uV */
   /* At lower temperature state, add 25mV to frequency at 0-800MHz */

   rockchip,low-temp-adjust-volt = <
      /* MHz MHz  uV */
        0    800  25000
   >;
   rockchip,max-volt = <1150000>; /* highest voltage, unit is uV */
   ...
}
```

#### 4.1.8 アップスレッショルドおよびダウンディファレンシャルの構成 {#418-upthreshold-and-downdifferential-configuration}

背景: シンプルなオンデマンド ガバナには、アップスレッショルドとダウンディファレンシャルの 2 つのパラメータがあり、デフォルト値は 90 と 5 です。負荷が 90% を超えると、周波数は最高周波数に調整されます。負荷が 90% 未満および 90% ～ 5% を超える場合は、電流周波数を変更しないでください。負荷が 90%-5% 未満の場合、負荷がほぼ 90%-5%/2 になるように周波数が適切な値に調整されます。デフォルトの構成では、シナリオによっては、GPU が適切なタイミングで周波数を上げられず、フレーム損失が発生します。したがって、構成を変更する必要があります。

設定方法: GPU ノードにプロパティ「upthreshold」と「downDifference」を追加します。

これらの設定は、一般的にDTSIファイルで、RK3288を例にとります。

```text
gpu: gpu@ffa30000 {
   compatible = "arm,malit764",
            "arm,malit76x",

            "arm,malit7xx",
            "arm,mali-midgard";
   reg = <0x0 0xffa30000 0x0 0x10000>;

   upthreshold = <75>;
   downdifferential = <10>;
   ...
}
```

### 4.2 DMC DVFS 構成 {#42-dmc-dvfs-configuration}

DMC（Dynamic Memory Controller）DVFS は、DDR の電圧と周波数を動的にスケーリングすることを意味します。

#### 4.2.1 クロック構成 {#421-clock-configuration}

プラットフォームの実際の状況に応じて、一般的にDTSIファイルであるDMCノードに「クロック」プロパティを追加します。 時計の設定説明について詳しくお読みになる場合は、関連するRockchipクロック開発ドキュメントを参照してください。 たとえば、RK3399 を 取ります。

```text
dmc: dmc {
   compatible = "rockchip,rk3399-dmc";
   ...

   clocks = <&cru SCLK_DDRCLK>;
   clock-names = "dmc_clk";
   ...
};
```

#### 4.2.2 レギュレータの構成 {#422-regulator-configuration}

実際の製品ハードウェアの電源ソリューションによると、一般的にボードレベルのDTSファイルにあるDMCノードに「中央供給」プロパティを追加します。 レギュレータの詳細な構成手順については、レギュレータとPMICに関する開発文書を参照してください。 たとえば、RK3399 を 取ります。

```text
&i2c0 {
   ...

   rk808: pmic@1b {
      ...
      regulators {
         vdd_center: DCDC_REG1 {
           regulator-always-on;
           regulator-boot-on;
           regulator-min-microvolt = <750000>;
           regulator-max-microvolt = <1350000>;
           regulator-ramp-delay = <6001>;
           regulator-name = "vdd_center";
           regulator-state-mem {

              regulator-off-in-suspend;
           };
         };
      };
   };
};

&dmc {
   status = "okay";
   center-supply = <&vdd_center>;
};
```

#### 4.2.3 OPPテーブルの構成 {#423-opp-table-configuration}

カーネルは、周波数と電圧の関連構成をデバイスツリーに配置します。これらのノードを構成する構成情報を OPP テーブルと呼びます。 OPP テーブル ノードには、OPP ノードの周波数と電圧、漏れ構成プロパティ、および PVTM 構成プロパティが含まれます。

OPP の詳細な構成手順については、次のドキュメントを参照してください。

```text
Documentation/devicetree/bindings/opp/opp.txt
Documentation/power/opp.txt
```

##### 4.2.3.1 OPP テーブルの追加 {#4231-add-opp-table}

プラットフォームの実際の状況に応じて、OPPテーブルノードを追加し、一般的にDTSIファイルでDMCノードに「操作ポイントv2」プロパティを追加します。 たとえば、RK3399 を 取ります。

```text
&dmc {
   operating-points-v2 = <&dmc_opp_table>;

};

dmc_opp_table: opp-table3 {
   compatible = "operating-points-v2";

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>; /* Hz */
      opp-microvolt = <900000>;    /* uV */
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;
      opp-microvolt = <900000>;

   };
};
```

##### 4.2.3.2 OPP の削除 {#4232-delete-opp}

開発者がいくつかの周波数ポイントを削除する必要がある場合は、次の方法を使用できます。

方法 1: 「status = "disabeld";」を追加します。対応する OPP ノードに送信します。例:

編集者注: ソースの説明ではこれが無効になっていますが、コードでは無効になっています。元の不一致は保持されます。実際の設定をドライバーに対して検証します。

```text
dmc_opp_table: opp-table3 {
   compatible = "operating-points-v2";


   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>; /* Hz */
      opp-microvolt = <800000>;    /* uV */
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;
      opp-microvolt = <900000>;
      status = "disabled";
   };
}
```

方法 2: ボードレベル DTS の「OPP Table」ノードを再引用し、「status = "disabeld";」を追加します。対応する OPP ノードに送信します。例:

編集者注: ソースの説明ではこれが無効になっていますが、コードでは無効になっています。元の不一致は保持されます。実際の設定をドライバーに対して検証します。

```text
&dmc_opp_table {
   opp-800000000 {
      status = "disabled";

   };
};
```

#### 4.2.4 漏れに応じて OPP テーブルを変更する {#424-modify-opp-table-according-to-leakage}

IDDQ (集積回路の量の流れ)、私達はまた漏出を呼ぶ。DDRの漏出は特定の電圧を提供するときDDRのquiescent流れを意味します。破片の生産では、漏出価値はeFuseかOTPに書かれます。

補足は CN PDF p.3 から翻訳されました。 15、§4.2.4: DDR が VD ロジックに属する場合、DDR リークはロジック リークと同等であり、指定された電圧がロジック ドメインに供給されたときの静的電流として測定されます。

##### 4.2.4.1 漏れ電流に応じて電圧を変更する {#4241-modify-voltage-according-to-leakage}

背景: テストにより、リークの小さなチップの Vmin はリークの大きなチップよりも大きいことがわかったので、リークの大きなチップの電圧を下げて消費電力を削減し、パフォーマンスを向上させることができます。

機能説明: eFuse または OTP から DDR リーク値を取得し、特定のテーブルからの漏れに対応する電圧セレクタを取得すると、OPP ごとにプロパティ "opp-microvolt-&lt;selector&gt;" を見つけることができ、OPP のターゲット電圧です。

設定方法: まず、eFuse または OTP に関連するコードを追加する必要があります。詳細については、eFuse および OTP の関連ドキュメントを参照してください。次に、OPP テーブル ノードに 3 つのプロパティ「rockchip,leakage-voltage-sel」、「nvmem-cells」、および「nvmem-cell-names」を追加します。一方、実際の状況に応じて、OPP ノードに「opp-microvolt-&lt;name&gt;」プロパティを追加します。これらの設定は通常、「DTSI」ファイル内にあります。 RK3328 を例に挙げます。

```text
dmc_opp_table: dmc-opp-table {
   compatible = "operating-points-v2";


   /*
   * Get DDR leakage from eFuse or OTP
   */
   nvmem-cells = <&logic_leakage>;
   nvmem-cell-names = "ddr_leakage";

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

   opp-400000000 {
      opp-hz = /bits/ 64 <400000000>;
      opp-microvolt = <950000>;

      opp-microvolt-L0 = <950000>;
      opp-microvolt-L1 = <950000>;
   };
   ...
   opp-1066000000 {
      opp-hz = /bits/ 64 <1066000000>;
      opp-microvolt = <1175000>;
      opp-microvolt-L0 = <1175000>;
      opp-microvolt-L1 = <1150000>;
   };
};
```

この機能をオフにするには、プロパティ "rockchip,leakage-voltage-sel" を削除すると、OPP は "opp-microvolt" で指定された電圧を使用します。

#### 4.2.5 PVTM に従って OPP を変更する {#425-modify-opp-according-to-pvtm}

##### 4.2.5.1 PVTM に従って電圧を変更する {#4251-modify-voltage-according-to-pvtm}

背景: テストの結果、小型 PVTM チップの Vmin は大型 PVTM チップよりも大きいことがわかったので、大型 PVTM チップの電圧を下げて消費電力を削減し、パフォーマンスを向上させることができます。

機能の説明: 指定された電圧と周波数での PVTM 値を取得し、それを基準温度での PVTM 値に変換し、特定のテーブルから PVTM に対応する電圧セレクターを取得します。その後、各 OPP でプロパティ「opp-microvolt-&lt;selector&gt;」を見つけることができます。これが OPP のターゲット電圧です。

設定方法: まず、PVTM に関連するコードを追加します。コードの詳細については、PVTM の関連ドキュメントを参照してください。次に、プロパティ「rockchip,pvtm-voltage-sel」、「rockchip,thermal-zone」、「rockchip,pvtm-&lt;name&gt;」を OPP テーブル ノードに追加します。さまざまなプロセスの場合は、プロパティ「nvmem-cells」と「nvmem-cell-names」を追加します。実際の条件に従って、OPP ノードに「opp-microvolt-&lt;name&gt;」を追加します。これらの設定は通常、DTSI ファイル内にあります。 PX30 を例に挙げます。

```text
dmc_opp_table: dmc-opp-table {
   compatible = "operating-points-v2";


   /*
   * If PVTM value is between 0 and 50000, OPP will use the voltage specified
by "opp-
   * microvolt-L0"
   * If PVTM value is between 50001 and 54000, OPP will use the voltage
specified by
   * "opp-microvolt-L1"
   * If PVTM value is between 54001 and 60000, OPP will use the voltage
specified by
   * "opp-microvolt-L2"
   * If PVTM value is between 60001 and 99999, OPP will use the voltage
specified by

   * "opp-microvolt-L3"
   *
   * If deleted "rockchip,pvtm-voltage-sel" or PVTM value exceeds the range of
the
   * table, OPP will use the voltage specified by "opp-microvolt".
   */
   rockchip,pvtm-voltage-sel = <
      0     50000 0
      50001 54000 1
      54001 60000 2
      60001 99999 3
   >;

   /* PVTM channel, format <channel sel>, here reuse the PVTM value of the CPU
*/
   rockchip,pvtm-ch = <0 0>;

   opp-194000000 {
      opp-hz = /bits/ 64 <194000000>;
      opp-microvolt = <950000>;
      opp-microvolt-L0 = <950000>;
      opp-microvolt-L1 = <950000>;
      opp-microvolt-L2 = <950000>;
      opp-microvolt-L3 = <950000>;
   };
   ...

   opp-786000000 {
      opp-hz = /bits/ 64 <786000000>;
      opp-microvolt = <1100000>;
      opp-microvolt-L0 = <1100000>;
      opp-microvolt-L1 = <1050000>;
      opp-microvolt-L2 = <1025000>;

      opp-microvolt-L3 = <1000000>;
      status = "disabled";
   };
};
```

この機能をオフにするには、プロパティ「rockchip,pvtm-voltage-sel」を削除すると、OPP は「opp-microvolt」で指定された電圧を使用します。

#### 4.2.6 IR-Dropに従ってOPPテーブルを変更する {#426-modify-opp-table-according-to-ir-drop}

IR-Drop は、集積回路内の電源およびグランド ネットワークで電圧が降下または上昇する現象です。ここでは電源リップルと基板レイアウトによるリップル電圧の場合を考えます。

背景: 一部の顧客のソリューションのリップル電圧が低いことが判明しました。 EVB と同じ OPP テーブルを使用すると、一部の周波数の電圧が低くなり、システムの安定性に影響します。この場合、IR-Dropに従ってOPPテーブルを調整する必要があります。

機能の説明: 各周波数における EVB のリップルとプロトタイプ ボードのリップルの差は、この周波数に追加する必要がある電圧です。

補足は CN PDF p.3 から翻訳されました。 17、§4.2.6: 結果として生じる電圧が最大許容電圧を超える場合、その動作点は削除されます。

設定方法: プロパティ "rockchip,max-volt", "rockchip,evb-irdrop" と OPP テーブルノードに "rockchip,board-irdrop" を追加することは、一般的にボードレベルの DTS ファイルで構成されています。 たとえば、RK3326 を例にすると、 DTSI は次のようになります。

```text
dmc_opp_table: dmc-opp-table {
   compatible = "operating-points-v2";


   rockchip,max-volt = <1150000>; /* the highest voltage, unit is uV */
   rockchip,evb-irdrop = <25000>; /* ripple voltage of EVB or SDK */
   ...
}
```

ボードレベルの DTS は次のように構成されます。

```text
&dmc_opp_table {
   /*

   * max IR-drop values on different freq condition for this board!
   */
   /*
   * ripple voltage at diffrent frequencies
   * If frequency is between 451Mhz-800MHz, ripple voltage is 75000uV, the
target
   * voltage will add 50000uV(75000-25000(EVB ripple voltage))
   */
   rockchip,board-irdrop = <
      /* MHz MHz uV */
        451 800 75000
   >;
};
```

この機能をオフにするには、プロパティ「rockchip,board-irdrop」を削除します。

#### 4.2.7 シナリオに応じた変更頻度 {#427-change-frequency-according-to-scenario}

背景: DDR 周波数が固定されている場合、周波数が高くなると消費電力が高くなり、周波数が低くなるとパフォーマンスが低下するため、製品要件を満たすことが困難になります。ベンチマーク、ビデオ、スタンバイなど、DDR 帯域幅が比較的明確な特定のシナリオでは、パフォーマンスや消費電力のさまざまなニーズを満たすために、DDR 周波数を動的に増減します。

関数の説明: システムが特定の特別なシーンを入力するとき、シナリオで指定された周波数にDDR周波数を変更します。 同時に複数のシーンを入力すると、最大値がかかるでしょう。 シナリオでは、SYS_STATUS_DUALVIEWとSYS_STATUS_DUALVIEWでは、DDR周波数スケーリングをサポートできないため、これらの2つのシナリオを入力すると、より高いDDR周波数でシーンを入力する場合でも、DDR周波数はこれらの2つのシナリオを終了するまで保持します。

設定方法: DMC ノードに「システム・スタタス・フレック」プロパティーを追加し、RK3399 を例に取り込む。

```text
&dmc {
   status = "okay";
   ...

   system-status-freq = <
      /* system status freq(KHz) */
      /*
      * Except for the scenarios defined below, this frequency is constant
used in
      * other scenarios
      */
      SYS_STATUS_NORMAL 800000
      SYS_STATUS_REBOOT 528000 /* set frequency before reboot */
      SYS_STATUS_SUSPEND 200000 /* set frequency after screen is off */
      SYS_STATUS_VIDEO_1080P 200000 /* set frequency before play 1080p video
*/
      SYS_STATUS_VIDEO_4K 600000 /* set frequency before play 4k video*/

      SYS_STATUS_VIDEO_4K_10B 800000 /* set frequency before play 4k 10bit
video */
      SYS_STATUS_PERFORMANCE 800000 /* set frequency before run benchmark */
      /* modified the minimum frequency after touching the screen */
      SYS_STATUS_BOOST 400000
      /* fixed DDR frequency before the second screen display*/
      SYS_STATUS_DUALVIEW 600000
      SYS_STATUS_ISP   600000 /* fix DDR frequency before ISP work */
   >;
}
```

#### 4.2.8 負荷に応じて周波数を変更する {#428-change-frequency-according-to-load}

背景: カバーできるシナリオはほとんどありませんが、その他のシナリオでは、パフォーマンスと消費電力を最適化するために、DDR 使用率に応じて DDR 周波数を動的に変更する必要があります。

機能説明: DDRの有効活用を定期的に検出し、DDR帯域幅の特定のシナリオ要件を考慮したシンプルなオンデマンアルゴリズムに従ってターゲット周波数を選択することができ、最大値が最終的に選択されます。 それは、シナリオSYS_STATUS_DUALVIEWとSYS_STATUS_ISPの下に、DDR周波数が固定されていることを指摘する必要があります。

設定方法:プロパティ "devfreq-events"、 "upthreshold", "downdifferential", "システム-status-freq", "自動分freq" と DMC ノードに "auto-freq-en" を追加, RK3399 を例として取ります:

```text
&dmc {
   status = "okay";
   ...

   devfreq-events = <&dfi>;  /* Monitor DDR utilization through dfi */
   /*
   * When the load exceeds 40%, change to the highest frequency,
   * When the load is less than 40% and greater than 40% -20%, maintain the
current
   * frequency
   * When the load is less than 40% -20%, it will be change to a frequency so
that
   * the load is almost equals to 40% - 20% / 2.
   */
   upthreshold = <40>;
   downdifferential = <20>;
   system-status-freq = <

      /* system status freq(KHz) */
      /*
      * Except for the scenarios defined below, this frequency is constant
used in
      * other scenarios
      */
      SYS_STATUS_NORMAL 800000
      SYS_STATUS_REBOOT 528000 /* set frequency before reboot */
      SYS_STATUS_SUSPEND 200000 /* set frequency after screen is off */
      SYS_STATUS_VIDEO_1080P 200000 /* set frequency before play 1080p video
*/
      SYS_STATUS_VIDEO_4K 600000 /* set frequency before play 4k video*/

      SYS_STATUS_VIDEO_4K_10B 800000 /* set frequency before play 4k 10bit
video */
      SYS_STATUS_PERFORMANCE 800000 /* set frequency before run benchmark */
      /* modified the minimum frequency after touching the screen */
      SYS_STATUS_BOOST 400000
      /* fixed DDR frequency before the second screen display*/
      SYS_STATUS_DUALVIEW 600000
      SYS_STATUS_ISP   600000 /* fix DDR frequency before ISP work */
   >;
   /*
   * In addition to the scenarios defined above, set the minimum frequency for
other
   * scenarios to prevent the screen splash.

   */
   auto-min-freq = <400000>;
   auto-freq-en = <1>;       /* 1 is enabled, 0 is disabled */
};
```

#### 4.2.9 VOP帯域幅に応じて周波数を変更する {#429-change-frequency-according-to-vop-bandwidth}

背景: auto-freq を有効にした後、スプラッシュ スクリーンを防ぐために最小頻度を制限するプロパティ「auto-min-freq」を追加する必要があります。したがって、これらのシナリオでは電力を最適化する余地がまだあるため、VOP 帯域幅に基づいて DDR 周波数を変更できます。

機能の説明: 各フレームが表示される前に、VOP ドライバーはまずこのフレームの DDR 帯域幅要件を計算し、次に帯域幅に従って DDR の最小周波数を変更します。

設定方法:プロパティ "vop-bw-dmc-freq" を DMC ノードに追加し、RK3399 を例に挙げます。

```text
&dmc {
   status = "okay";
   ...

   /*
   * bandwidth is 0-577MB/s, the minimum DDR frequency is 200MHz.
   * bandwidth is 578-1701MB/s, the minimum DDR frequency is 300MHz.
   * bandwidth is 1702-99999MB/s, the minimum DDR frequency is 400MHz.
   */
   vop-bw-dmc-freq = <
   /* min_bw(MB/s) max_bw(MB/s) freq(KHz) */
      0    577    200000
      578  1701   300000
      1702 99999  400000
   >;
   /*

   * After support changing frequency according to VOP bandwidth, this value can
be
   * changed to a low frequency.
   */
   auto-min-freq = <200000>;
};
```

### 4.3 バス DVFS 構成 {#43-bus-dvfs-configuration}

GPU と DMC に加えて、PLL、CCI など、周波数と電圧を動的に変更する必要があるモジュールもいくつかあります。それらは BUS DVFS に分類されます。

#### 4.3.1 PLL DVFS 構成 {#431-pll-dvfs-configuration}

背景: 一部のプラットフォームでは、PLL の周波数が特定の値を超えると、PLL が配置されている電圧ドメインの電圧を上げる必要があるため、PLL の周波数に応じて電圧を変更する必要があることがわかっています。

機能説明: Clock Notifier を登録することで PLL 周波数を監視します。 PLL 周波数が上昇している場合は、まず電圧を上げてから周波数を上げます。 PLL 周波数が低下している場合は、まず周波数を下げ、次に電圧を下げます。

設定方法: プロパティ「rockchip,busfreq-policy」、「クロック」、「クロック名」、「オペレーティングポイント-v2」、および「バス供給」をデバイスノードに追加します。

DTSIファイルの設定は、次のようにPX30を例に取ります。

```text
bus_apll: bus-apll {
   compatible = "rockchip,px30-bus";

   /*
   * Use clkfreq policy to monitor PLL frequency. If PLL frequency is raising,
   * first raise the voltage and then increase the frequency. If PLL frequency
is
   * going down, first decrease the frequency and then decrease the voltage.
   */
   rockchip,busfreq-policy = "clkfreq";
   clocks = <&cru PLL_APLL>;       /* Clock configuration */
   clock-names = "bus";
   operating-points-v2 = <&bus_apll_opp_table>; /* OPP Table configuration */
   status = "disabled";
};


bus_apll_opp_table: bus-apll-opp-table {
   compatible = "operating-points-v2";
   opp-shared;
   /*
   * If PLL frequency less than or equal to 1008MHz, voltage is 950mV,
   * if greater than 1008MHz, voltage is 1000mV
   */
   opp-1512000000 {
      opp-hz = /bits/ 64 <1512000000>;
      opp-microvolt = <1000000>;
   opp-1008000000 {
      opp-hz = /bits/ 64 <1008000000>;

      opp-microvolt = <950000>;
   };
};
```

ボード構成は次のとおりです。

```text
&i2c0 {
   status = "okay";

   rk809: pmic@20 {
      compatible = "rockchip,rk809";
      reg = <0x20>;
      ...
      regulators {
         vdd_logic: DCDC_REG1 {
           regulator-always-on;

           regulator-boot-on;
           regulator-min-microvolt = <950000>;
           regulator-max-microvolt = <1350000>;
           regulator-ramp-delay = <6001>;
           regulator-initial-mode = <0x2>;
           regulator-name = "vdd_logic";
           regulator-state-mem {
              regulator-on-in-suspend;
              regulator-suspend-microvolt = <950000>;
           };
         };
      }

   }
}

&bus_apll {
   /*
   * regulator configuration,
   * it should be modified according to the actual product hardware power
solution
   */
   bus-supply = <&vdd_logic>;
   status = "okay";
};
```

## 5. .. ユーザーインターフェイスの紹介 {#5-user-interface-introduction}

デバイスが devfreq を正常に登録すると、ディレクトリ "/sys/class/devfreq/" にユーザー モード インターフェイスを含むサブディレクトリ ("ff9a0000.gpu" など) が生成されます。次のように、ユーザー モード インターフェイスを介してガバナーを切り替えたり、現在の周波数を確認したり、周波数を変更したりすることができます。

```text
available_frequencies /* available frequencies */
available_governors  /* available devfreq governors */

cur_freq             /* the current frequency */
governor             /* current devfreq governor */
load                 /* current load */
max_freq             /* the maximum frequency */
min_freq             /* the minimum frequency */
polling_interval     /* the polling interval in ms. 0 disables polling */
target_freq          /* the last frequency set by software*/
trans_stat           /* scaling times and running time at each frequency
*/
```

## 6. .. よくある質問 {#6-faq}

### 6.1 OPPテーブルの確認方法 {#61-how-to-check-opp-table}

以下のコマンドを入力します。

```text
cat /sys/kernel/debug/opp/opp_summary
```

たとえば、PX30 を 取ります。

```text
 device          rate(Hz) target(uV) min(uV) max(uV)
-------------------------------------------------------------------
 platform-dmc

                194000000  950000   950000   950000
                328000000  950000   950000   950000
                450000000  950000   950000   950000
                528000000  975000   975000   975000
                666000000  1000000 1000000  1000000
 platform-ff400000.gpu
                200000000  950000   950000   950000
                300000000  950000   950000   950000
                400000000  1025000 1025000  1025000
                480000000  1100000 1100000  1100000
 platform-bus-apll
               1008000000  950000   950000   950000

               1512000000  1000000 1000000  1000000
```

### 6.2 周波数を修正する方法 {#62-how-to-fix-frequency}

方法 1: OPP テーブルで不要な OPP を無効にし、必要なものはそのままにしておきます。 PX30 を例として、GPU 周波数を 400MHz に固定します。

```text
gpu_opp_table: gpu-opp-table {
   compatible = "operating-points-v2";
   ...

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>;
      opp-microvolt = <950000>;
      opp-microvolt-L0 = <950000>;
      opp-microvolt-L1 = <950000>;
      opp-microvolt-L2 = <950000>;
      opp-microvolt-L3 = <950000>;
      status = "disabled";
   };
   opp-300000000 {
      opp-hz = /bits/ 64 <300000000>;
      opp-microvolt = <975000>;

      opp-microvolt-L0 = <975000>;
      opp-microvolt-L1 = <950000>;
      opp-microvolt-L2 = <950000>;
      opp-microvolt-L3 = <950000>;
      status = "disabled";

   };
   opp-400000000 {
      opp-hz = /bits/ 64 <400000000>;
      opp-microvolt = <1050000>;
      opp-microvolt-L0 = <1050000>;
      opp-microvolt-L1 = <1025000>;
      opp-microvolt-L2 = <975000>;
      opp-microvolt-L3 = <950000>;
   };
   opp-480000000 {
      opp-hz = /bits/ 64 <480000000>;
      opp-microvolt = <1125000>;

      opp-microvolt-L0 = <1125000>;
      opp-microvolt-L1 = <1100000>;
      opp-microvolt-L2 = <1050000>;
      opp-microvolt-L3 = <1000000>;
      status = "disabled";
   };
};
```

メソッド2:実行時にコマンドを実行します。たとえば、PX30を呼び出します。コマンドは次のようになります。

```text
/* set governor to userspace */
echo userspace > /sys/class/devfreq/ff400000.gpu/governor

/* set frequency to 400MHz */
echo 400000000 > /sys/class/devfreq/ff400000.gpu/userspace/set_freq
/* check the current frequency */
cat /sys/class/devfreq/ff400000.gpu/cur_freq
```

### 6.3 現在の周波数の確認方法 {#63-how-to-check-the-current-frequency}

devfreq のユーザー インターフェイスとクロックの debugfs インターフェイスにより、周波数を確認できます。

たとえば、PX30 を呼び出して、コマンドは次のようになります。

```text
/* Method 1: devfreq userspace interface */
cat /sys/class/devfreq/ff400000.gpu/cur_freq


/* Method 2: clock debug interface */
cat /sys/kernel/debug/clk/aclk_gpu/clk_rate
```

### 6.4 現在の電圧の確認方法 {#64-how-to-check-the-current-voltage}

調整装置のデバッグインターフェースで電圧を確認することができます。たとえば、PX30 を、GPU の電圧をチェックし、コマンドは次のようになります。

```text
/* here vdd_logic is not fixed name, please modify */
cat /sys/kernel/debug/regulator/vdd_logic/voltage
```

### 6.5 電圧と周波数を個別に設定する方法 {#65-how-to-set-voltage-and-frequency-separately}

たとえば、PX30 GPU を 400MHz に周波数を設定し、1000mV への電圧を設定します。

```text
/* set governor to userspace */
echo userspace > /sys/class/devfreq/ff400000.gpu/governor


/* set frequency to 400MHz */
echo 400000000 > /sys/kernel/debug/clk/aclk_gpu/clk_rate
cat /sys/kernel/debug/clk/aclk_gpu/clk_rate

/* set voltage to 1000mV */
echo 1000000 > /sys/kernel/debug/regulator/vdd_logic/voltage
cat /sys/kernel/debug/regulator/vdd_logic/voltage
```

注: 周波数を上げる場合は、まず電圧を上げてから周波数を上げ、周波数が下がる場合は、最初に周波数を下げてから電圧を下げます。

### 6.6 OPPの電圧の確認方法 {#66-how-to-check-the-voltage-of-the-opp}

PVTM に従って電圧の変更をサポートしている場合は、以下のコマンドを入力します。

```text
dmesg | grep pvtm
```

たとえば、RK3399 をそのまま取ります。以下にプリントします。

```text
[  0.669456] cpu cpu0: temp=22222, pvtm=138792 (140977 + -2185)
[  0.670601] cpu cpu0: pvtm-volt-sel=0

[  0.683008] cpu cpu4: temp=22222, pvtm=148761 (150110 + -1349)
[  0.683109] cpu cpu4: pvtm-volt-sel=0
[  1.495247] rockchip-dmc dmc: Failed to get pvtm
[  3.366028] mali ff9a0000.gpu: temp=22777, pvtm=120824 (121698 + -874)
/* pvtm-volt-sel = 0, opp-microvolt-L0 property will be used in GPU OPP table */
[  3.366915] mali ff9a0000.gpu: pvtm-volt-sel=0
```

同様に、漏れに応じた電圧の変更をサポートしている場合は、次のコマンドを入力すると、同様の印刷出力が表示されます。

```text
dmesg | grep leakage
```

### 6.7 漏れ電流の確認方法 {#67-how-to-check-current-leakage}

以下にコマンドを入力してください

```text
dmesg | grep leakage
```

たとえば、RK3399 CPU を以下のようにします。

```text
[  0.656175] cpu cpu0: leakage=10
[  0.671092] cpu cpu4: leakage=20

[  1.492769] rockchip-dmc dmc: Failed to get leakage
/* leakage=15，GPU's leakage is 15mA*/
[  3.341084] mali ff9a0000.gpu: leakage=15
```

### 6.8 OPPの電圧変更方法 {#68-how-to-change-voltage-of-opp}

方法 1: OPP の各電圧を直接変更します。

たとえば、200MHz には 25000uV を追加します。デフォルトでは、たとえば次のようになります。

```text
opp-200000000 {
   opp-hz = /bits/ 64 <200000000>;
   opp-microvolt = <800000>;

   opp-microvolt-L0 = <800000>;
   opp-microvolt-L1 = <800000>;
   opp-microvolt-L2 = <800000>;
   opp-microvolt-L3 = <800000>;
};
```

変更後は以下のようになります。

```text
opp-200000000 {
   opp-hz = /bits/ 64 <200000000>;

   /* Add 25000uV for each property */
   opp-microvolt = <825000>;
   opp-microvolt-L0 = <825000>;
   opp-microvolt-L1 = <825000>;
   opp-microvolt-L2 = <825000>;
   opp-microvolt-L3 = <825000>;
};
```

方法 2: IR-Drop 構成を変更して電圧を変更します。こちらのドキュメントの第 4.2.6 章を参照してください。

たとえば、GPU 周波数 200MHz で 25000uV 増加します。たとえば、IR-Drop のデフォルトは次のようになります。

```text
&gpu_opp_table {
   /*
   * max IR-drop values on different freq condition for this board!

   */
   /*
   * ripple voltage at diffrent frequencies
   * 200Mhz-520MHz，ripple voltage is 50000uV，the target voltage will increase
by
   * 25000uV（50000-25000(EVB ripple voltage))

   */
   rockchip,board-irdrop = <
      /* MHz MHz uV */
        200 520 50000
   >;
};
```

変更後:

```text
&gpu_opp_table {
   /*

   * max IR-drop values on different freq condition for this board!
   */
   /*
   * ripple voltage at diffrent frequencies
   * 200Mhz-299MHz，ripple voltage is 50000uV，the target voltage will increase
by
   * 50000uV（75000-25000(EVB ripple voltage))
   * 300Mhz-520MHz，ripple voltage is 50000uV，the target voltage will increase
by
   * 25000uV（50000-25000(EVB ripple voltage))
   */
   rockchip,board-irdrop = <
      /* MHz MHz uV */

        200 299 75000 /* from 50000 to 75000 */
        300 520 50000
   >;
};
```

{% endraw %}
