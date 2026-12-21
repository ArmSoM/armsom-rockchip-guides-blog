---
title: RockchipLinuxの負荷テストと最適化
description: RockchipLinuxのパワー負荷テストと最適化 — RK3399、ビルドルート/デビア9、RK-SM-YF-385 V1.0.1
excerpt: RockchipLinuxの負荷テストと最適化
translation_key: 199-rockchip-linux-power-load-test
slug: 199-rockchip-linux-power-load-test
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3399
- Linux
- パワー
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinuxの負荷テストと最適化

ArmSoMプラットフォームのリファレンス。 ソース RK-SM-YF-385 V1.0.1は、システム性能、合理的な電力消費と安全のバランスを目指し、RK3399 の電力テスト、初期診断および最適化について説明します。 カーネルやSDK/BSPのバージョン、またはArmSoMボードの検証は行いません。 実際のボードの回路図、供給、表示、ドライバ、SDKをチェックして使用してください。 下記の測定はメーカー例で、ArmSoMテストではなく、ハードウェア検証は行いません。

中国語のソースのみが利用可能です。 英語、ロシア語、ドイツ語は完全な翻訳です。3つの数字はすべて中国語のオリジナルを使用しています。英語の数字は省略されています。 二つのラスターテーブルも編集可能なテーブルとして復元されます。 源サポート マトリックス:

| チップ | ビルドルート | デビア9 |
| --- | --- | --- |
| RK3399 | Y | Y |

## 1. . システムシナリオによる消費電力 {#1-power-consumption-by-system-scenario}

RK3399テスト条件:1.8GHzまでのCPU 4xA53+2xA72;856MHzまでのDDR;800MHzまでのGPU。 以下は、静的デスクトップ、ビデオ再生、ストレステスト、ビルドルート/ Debian 9 Linux の下のディープスリープをカバーしています。

### 1.1 ビルドルートのシナリオ測定 {#11-buildroot-scenario-measurements}

![ビルドルートのソース測定テーブル(中国語オリジナル)](/docs/rockchip-linux-power-load-test/assets/cn-p4-1.webp)

ビルドルートのソース測定テーブル(中国語オリジナル)

`RK_IND_EVB_RK3399_LP4D200P232SD8_V11_20190905` · `Sample:41810` · `693 Sample/S` · `00:01:00`

| 試験シナリオ | VCC_SOC (mW) | VCC12V_DCIN (V) | VCC12V_DCIN (mA) | VDD_CPU_B (V) | VDD_CPU_B (mA) | VDD_GPU (V) | VDD_GPU (mA) | VDD_LOG (V) | VDD_LOG (mA) | VDD_CENTER (V) | VDD_CENTER (mA) | VDD_CPU_L (V) | VDD_CPU_L (mA) | VCC_DDR (V) | VCC_DDR (mA) | VCC3V3_SYS (V) | VCC3V3_SYS (mA) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 静的デスクトップ(表示付き) | 1982.4726 | 11.932 | 907.6 | 0.856 | 16.5 | 0.862 | 60.5 | 0.96 | 276 | 0.924 | 531.7 | 0.832 | 18.5 | 1.088 | 58.1 | 3.26 | 331.7 |
| 静的なデスクトップ(削除される表示) | 1876.9895 | 12.02 | 708.9 | 0.853 | 14.8 | 0.86 | 57.5 | 0.963 | 227.6 | 0.921 | 496.8 | 0.829 | 10.2 | 1.091 | 57.2 | 3.259 | 327.5 |
| 1080pの変圧器3 | 2340.035 | 11.89 | 997.5 | 0.857 | 20.7 | 0.862 | 187.4 | 0.959 | 297.1 | 0.929 | 739.1 | 0.841 | 54.3 | 1.08 | 58.8 | 3.261 | 331.2 |
| 4K@30fps 鳥 | 2392.5669 | 11.881 | 1019.6 | 0.858 | 20.5 | 0.863 | 137.6 | 0.959 | 304.9 | 0.932 | 815.8 | 0.845 | 68.4 | 1.078 | 58.8 | 3.26 | 332 |
| Glmark2テスト | 2410.0431 | 11.887 | 1007.9 | 0.860 | 67.3 | 0.887 | 225.4 | 0.953 | 351 | 0.926 | 593.7 | 0.834 | 47.8 | 1.08 | 58.4 | 3.257 | 357.7 |
| ストレステスト | 4126.4532 | 11.736 | 1340 | 0.912 | 764.9 | 1.081 | 191.1 | 0.948 | 438.4 | 0.935 | 818.7 | 1.125 | 763.1 | 1.063 | 60.7 | 3.26 | 336.1 |
| ディープスリープテスト | 120.5585 | 12.325 | 22.1 | 0 | 0 | 0 | 0 | 0.979 | 35.1 | 0 | 0 | 0 | 0 | 1.093 | 53.6 | 3.287 | 8.4 |

ソース分析は、次の値(元に保持される丸め、テーブルから再入力されていない)を与えます。

| シナリオ | シンボル | パワー |
| --- | --- | --- |
| ディスプレイ | プッダ | 2.3W |
| 静的デスクトップ合計 | プイ | 10.8W |
| 1080Pビデオ合計 | プレッサー | 11.86W |
| 4K@30fps動画合計 | プビー | 12.1W |
| Glmark2 合計 | プグ | 11.98W |
| ストレステスト総 | ツイート | 15.72W |
| 静的デスクトップ SoC | プッシー | 1.88W |
| 1080PビデオSoC | プレス | 2.34W |
| 4K動画 SoC | プレズブ | 2.39W |
| Glmark2 SoC(グルマーク2) | プッシー | 2.41W |
| ストレステスト SoC | プッシー | 4.13W |
| ディープスリープ SoC | プッシー2 | 120.5mW |

### 1.2 Debian 9シナリオ測定 {#12-debian-9-scenario-measurements}

![Debian 9 ソース測定テーブル (中国語オリジナル)](/docs/rockchip-linux-power-load-test/assets/cn-p4-2.webp)

Debian 9 ソース測定テーブル (中国語オリジナル)

`RK_IND_EVB_RK3399_LP4D200P232SD8_V11_20190905` · `Sample:41810` · `693 Sample/S` · `00:01:00`

| 試験シナリオ | VCC_SOC (mW) | VCC12V_DCIN (V) | VCC12V_DCIN (mA) | VDD_CPU_B (V) | VDD_CPU_B (mA) | VDD_GPU (V) | VDD_GPU (mA) | VDD_LOG (V) | VDD_LOG (mA) | VDD_CENTER (V) | VDD_CENTER (mA) | VDD_CPU_L (V) | VDD_CPU_L (mA) | VCC_DDR (V) | VCC_DDR (mA) | VCC3V3_SYS (V) | VCC3V3_SYS (mA) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 静的デスクトップ(表示付き) | 1966.9842 | 11.927 | 909.3 | 0.856 | 15 | 0.866 | 52.3 | 0.961 | 270.7 | 0.924 | 525.7 | 0.833 | 14 | 1.088 | 59.2 | 3.261 | 333.3 |
| 静的なデスクトップ(削除される表示) | 1894.8035 | 12.021 | 700.9 | 0.853 | 17 | 0.863 | 55.6 | 0.963 | 228.7 | 0.921 | 499.8 | 0.83 | 15.1 | 1.09 | 57.9 | 3.259 | 330.2 |
| 1080pの変圧器3 | 2231.3292 | 11.907 | 959.9 | 0.857 | 18.3 | 0.864 | 61.1 | 0.952 | 356.5 | 0.927 | 701.5 | 0.832 | 25.6 | 1.085 | 58.4 | 3.26 | 333.9 |
| 4K@30fps 鳥 | 2381.1659 | 11.887 | 1006.8 | 0.857 | 25.8 | 0.864 | 66 | 0.951 | 366.7 | 0.931 | 815.8 | 0.836 | 32.7 | 1.078 | 58.4 | 3.259 | 338.6 |
| Glmark2テスト | 2342.1851 | 11.887 | 1006.8 | 0.866 | 84.7 | 0.954 | 231 | 0.953 | 351.2 | 0.926 | 591.4 | 0.833 | 19.6 | 1.083 | 58.7 | 3.26 | 333.2 |
| ストレステスト | 4057.176 | 11.729 | 1360 | 1.01 | 805.7 | 0.867 | 147.5 | 0.948 | 445.5 | 0.938 | 814.4 | 1.123 | 683.5 | 1.057 | 60 | 3.261 | 336.8 |
| ディープスリープテスト | 111.6261 | 12.325 | 20.9 | 0 | 0 | 0 | 0 | 0.979 | 32.3 | 0 | 0 | 0 | 0 | 1.094 | 53.3 | 3.287 | 6.6 |

ソース分析は、次の値(元に保持される丸め、テーブルから再入力されていない)を与えます。

| シナリオ | シンボル | パワー |
| --- | --- | --- |
| ディスプレイ | プッダ | 2.4W |
| 静的デスクトップ合計 | プイ | 10.84W |
| 1080Pビデオ合計 | プレッサー | 11.43W |
| 4K@30fps動画合計 | プビー | 11.96W |
| Glmark2 合計 | プグ | 11.97W |
| ストレステスト総 | ツイート | 15.95W |
| 静的デスクトップ SoC | プッシー | 1.89W |
| 1080PビデオSoC | プレス | 2.23W |
| 4K動画 SoC | プレズブ | 2.38W |
| Glmark2 SoC(グルマーク2) | プッシー | 2.34W |
| ストレステスト SoC | プッシー | 4.06W |
| ディープスリープ SoC | プッシー2 | 111.6mW |

## 2. . システムパワー最適化 {#2-system-power-optimization}

### 2.1 初期診断手順 {#21-initial-diagnostic-steps}

#### 2.1.1 総力を比較して下さい {#211-compare-total-power}

最初は、ボードの消費が正常であるかを評価するために同じシナリオのための総力を、参照として前方データを使用して比較します。 お客様がRockchip SDKボードと異なる場合、さらに消費量を削減します。 ハードウェアの違いとは別に、テスト条件を同一に保ちましょう。例えば、同じ1080P/4Kのビデオソースを使用し、eDPスクリーンとHDMIディスプレイを削除します。

#### 2.1.2 レールによる力を破壊する {#212-break-down-power-by-rail}

プロジェクトの力木を理解する。 数字はRK3399の掘削機板を示します。 回路からツリーを導出し、各関連回路(ソースは一般的に20mRを推奨)のシリーズ抵抗器を差し込み、電流を測定します。 ソースは、VCC3V3_SYS、VDD_CPU_B、VDD_CPU_L、VDD_GPU、VDD_LOG、VDD_0V9、VDD_CENTER、VCC_DDRおよびVCC_1V8を分けます。 まずは、大/小CPU、GPU、DDRの消費量と周波数スケーリングを比較します。 電圧が上昇した場合は、増分が12.5mvの整数であるかどうかを確認してください。 スケールポリシーが正常である場合、他の周辺機器を比較します。

![RK3399の掘削機の力木(中国の源)](/docs/rockchip-linux-power-load-test/assets/cn-p5-1.webp)

RK3399の掘削機の力木(中国の源)

#### 2.1.3 時計をチェック {#213-check-clocks}

サブシステムクロック周波数、enable_count、prepare_count、親子関係を調べる。 ソースコメントを保持する下にあるsaradcの例:

```text
# 获取总的Clock状态：
cat /sys/kernel/debug//clk/clk_summary
# 设置频率（单位 HZ）：
echo 24000000 > /sys/kernel/debug/clk_saradc/clk_rate
# 获取频率：
cat /sys/kernel/debug/clk_saradc/clk_rate
# 打开 clock：
echo 1 > /sys/kernel/debug/clk_saradc/clk_enable_count
# 关闭 clock：
echo 0 > /sys/kernel/debug/clk_saradc/clk_enable_count
```

enable_countは、ドライバーがclk_enableで時計を明示的に有効化したときに1によって増加します。 デフォルトの常時オンクロックは1つまたは0つのいずれかを表示し、メインフォーカスではない必要があります。 未使用のデバイスがCLK enable_cnt=0を持っているかどうかを確認してください。 そうでない場合は、ソースは手動で診断のために時計を無効にすることを示唆しています。 最初に有効なハードウェアが影響されないことを保障して下さい。

#### 2.1.4 パワードメイン(PD)のチェック {#214-check-power-domains-pd}

PDの状態を全てチェックします。 未使用のモジュールは中断されるべきです;PDはすべての装置が中断した後だけ消えます。 元の出力は、以下のページ境界を越え続けます。

```text
# cat /sys/kernel/debug/pm_genpd/pm_genpd_summary
domain status slaves
/device runtime status
----------------------------------------------------------------------
pd_vopl on
/devices/platform/ff8f3f00.iommu active
/devices/platform/ff8f0000.vop active
pd_vopb off
/devices/platform/ff903f00.iommu suspended
/devices/platform/ff900000.vop suspended
pd_vo on pd_vopb, pd_vopl
pd_tcpc1 on
/devices/platform/ff800000.phy active
pd_tcpc0 on
/devices/platform/ff7c0000.phy active
pd_isp1 on
/devices/platform/ff924000.iommu active
/devices/platform/ff920000.rkisp1 suspended
pd_isp0 on
/devices/platform/ff914000.iommu active
/devices/platform/ff910000.rkisp1 suspended
pd_hdcp on
/devices/platform/ff940000.hdmi active
```

vopb を使用して DTS の設定:

```text
vopb: vop@ff900000 {
    power-domains = <&power RK3399_PD_VOPB>;
};
```

DTS ノードで PD リファレンスがなければ、フレームワークはドメインを未使用と無効にし、起動後に無効にします。 PDリファレンスでは、vopドライバのランタイム操作がない場合、デバイスはサポートされていないため、PDは保持されます。 リファレンスとドライバーのランタイム操作の両方で、ドライバーはPDが有効になっているかを制御します。 実行時間の消費を削減するために、PDの概要とクロックツリーを調べて、未使用モジュールのPD/CLKをオフにして内部MOSトランジスタ漏れを回避します。

### 2.2 初期の最適化手順 {#22-initial-optimization-steps}

#### 2.2.1 デフォルトのバックライトの明るさを変更する {#221-change-default-backlight-brightness}

```text
[root@rk3399:/]# cat /sys/class/backlight/backlight/brightness
200
```

デフォルト範囲は0〜255です。 より大きい値は明るいです。 初期設定で100を設定し、アプリケーションが許すとさらに削減します。

```text
echo 100 > /sys/class/backlight/backlight/brightness
```

#### 2.2.2 リフレッシュレートを削減 {#222-reduce-refresh-rate}

実際のGPUフレームレートが意図したシナリオで30fps以下に滞在する場合、DSIリフレッシュレートを調整します。 これは、ソース部分的な差分です。 ソースは、ノードの端を省略しますので、スタンドアローンの完全なDTSではありません。

```text
native-mode= <&mipi_1280x800>;
mipi_1280x800: mipi-1280x800 {
-clock-frequency = <76000000>;
+ clock-frequency = <60000000>;//45fps
hactive = <800>;
vactive = <1280>;
hsync-len = <10>;
```

#### 2.2.3 ISPを無効にする {#223-disable-the-isp}

DTS で未使用のモジュールを無効化します。 USBカメラの場合、ソースはISPを無効化することを示唆しています。

```text
+&isp0{
+    status = "disabled";
+};
+
+&isp1 {
+    status = "disabled";
+};
+
+&isp0_mmu {
+    status = "disabled";
+};
+
+&isp1_mmu {
+    status = "disabled";
+};
```

#### 2.2.4 周波数スケールポリシーの変更 {#224-change-the-frequency-scaling-policy}

```text
--- a/arch/arm64/boot/dts/rockchip/rk3399-opp.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399-opp.dtsi
@@ -50,6 +50,8 @@
rockchip,temp-hysteresis = <5000>;
rockchip,low-temp = <10000>;
rockchip,low-temp-min-volt = <900000>;
+ rockchip,high-temp = <45000>;
+ rockchip,high-temp-max-volt = <1000000>;
nvmem-cells = <&cpul_leakage>, <&specification_serial_number>;
nvmem-cell-names = "cpu_leakage",
@@ -141,6 +143,8 @@
rockchip,temp-hysteresis = <5000>;
rockchip,low-temp = <10000>;
rockchip,low-temp-min-volt = <900000>;
+ rockchip,high-temp = <45000>;
+ rockchip,high-temp-max-volt = <1025000>;
nvmem-cells = <&cpub_leakage>, <&specification_serial_number>;
nvmem-cell-names = "cpu_leakage",
```

#### 2.2.5 ターゲット負荷を調節して下さい {#225-adjust-target-load}

デフォルトロードは90です。 ネココマンド内のPDFラインのブレイクのみが参加しました。

```text
[root@rk3399:/sys/devices/system/cpu/cpufreq/policy4/interactive]# cat target_loads
90
```

ソースは、次の値を提案します。 その例では、猫の出力が示され、書き込みコマンドは与えません。設定操作のために猫を間違いにしません。

```text
[root@rk3399:/sys/devices/system/cpu/cpufreq/policy4/interactive]# cat target_loads
65 1008000:70 1200000:75 1416000:80 1608000:90
```

## 編集と適応ノート {#editorial-and-adaptation-notes}

ソースは、`20mR`と`12.5mv`を保持しています。 彼らは通常、ミリオンとミリモルトを記述しますが、回路図とPMICを確認してください。 `/sys/kernel/debug//clk/clk_summary` と元の `clk_saradc` パスのダブルスラッシュが保持されます。実際のカーネルのデバッグに対して検証します。 SoC の電源、板入出力および表示残余条件は明瞭です; それらを混合しません。 表の値から、物語の丸みが書き込まれていない。 セクション 2.2.4 温度/電圧設定は、すべての SDK の安全性が極めて安全でない。

公正な参考: [Rockchip](https://www.rock-chips.com/); [ArmSoMの文書](https://docs.armsom.org/)。

{% endraw %}
