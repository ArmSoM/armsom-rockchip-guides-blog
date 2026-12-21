---
title: 'Rockchip クロック フレームワーク: PLL、DTS、ドライバー API、およびデバッグ'
description: PLL、クロックツリー構成、DTS 割り当て、Linux API、および debugfs をカバーする、ソース由来の Rockchip クロック フレームワーク リファレンス。
translation_key: 033-rockchip-clock-framework
slug: 033-rockchip-clock-framework
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products:
- Sige7
- Sige5
- CM5
- AIM7
- AIM5
tags:
- Rockchip
- 時計
- PLL
- device tree
- Linux kernel
keywords: ArmSoM Rockchipクロックフレームワーク PLL DTS Linuxクロック API RK3588 RK3576
excerpt: Rockchip Linux クロック ツリー、デバイス ツリー割り当て、およびクロック API の完全な作業リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Rockchip クロック フレームワーク: PLL、DTS、ドライバー API、およびデバッグ

これは *Rockchip Clock Developer Guide*、V1.2.0 (2024-08-02) から派生したプラットフォーム リファレンスであり、ArmSoM 検証レポートではありません。文書化された Rockchip Linux クロック フレームワーク: Linux 4.4/4.19/5.10 上の RK303X/RK312X/RK322X/RK3288X/RK3328/RK3368/RK3399/RV1108/PX30 について説明します。 4.19/5.10 の RV1126 および RK356X。 5.10 の RK3588 および RV1103B。および 6.1 の RK3576/RK3506。 ArmSoM ボードに適用する場合は、ボードの SoC、リリースされた BSP、CRU/PMUCRU マップ、DTS、およびブート チェーンを確認した後でのみ行ってください。以下の周波数、ジッター、電力の結果は ArmSoM ハードウェア測定によるものではありません。

中国語のソースは 24 ページ、英語のソースは 24 ページです。中国のソース数値は中国語で使用されます。こことロシア語では英語の数字が使用されています。表紙の法的通知、連絡先、対象読者向けのテキスト、および改訂履歴の表は削除されました。 [編集後記](/docs/rockchip-clock/EDITORIAL-NOTES.md)。

## 1. . 時計ツリーモデル {#1-clock-tree-model}

クロック サブシステムは Linux の計時クロックではありません。これは、USB や周辺機器ドライバーなどの SoC コンシューマーにクロックを供給する階層フレームワークです。クロック ツリーは、発振器/水晶、PLL、分周器、マルチプレクサ、ゲート、および消費ハードウェア ブロックから構築されます。プラットフォーム スキームは、PLL 設定、親クロック、分周器、およびマルチプレクサを選択します。 SoCによって異なります。

通常のワークフローは、クロックを有効または無効にし、そのレートを設定し、その親を選択するというものです。ソースでは実装が `drivers/clk/rockchip/clk-rk3xxx.c` にあります。 `include/dt-bindings/clock/rk3xxx-cru.h` または `include/dt-bindings/clock/rockchip,rk3xxx-cru.h` のバインディング ID。 `drivers/clk/rockchip/clk-xxx.c` での SoC 固有の処理。および汎用 API は `drivers/clk/` にあります。

![時計ツリーのソース図](/docs/rockchip-clock/assets/Rockchip_Developer_Guide_Clock_EN-p6-X67.webp)

## 2. . PLL、バス、ゲート {#2-pll-buses-and-gates}

| PLL | ソース内での主な役割 | 典型的なソース値 |
|---|---|---|
| APLL | CPU (`CLOCK_CORE`) | CPU周波数による変化 |
| DPLL | DDR (`CLOCK_DDR`) | DDR要件に伴う変更 |
| GPLL | バス/周辺機器フォールバック | 594 MHz または 1200 MHz;基本的な 100/200/300/400 MHz 出力をサポート |
| CPLL | GMAC/その他のフォールバックまたは LCDC | 例では 400/500/800/1000 MHz |
| NPLL | 他のデバイスのフォールバックまたは LCDC | 1188 MHz 例 |

ACLK はデータを転送します。 PCLK と HCLK は通常、レジスタ アクセスに使用されます。このソースでは、ACLK の場合は 100 – 300 MHz、PCLK の場合は 50 – 150 MHz、HCLK の場合は 37 – 150 MHz という幅広い設計範囲が示されています。通常、BUS には I2C/I2S/SPI などの低速デバイスが含まれますが、PERI は一般的に eMMC/GMAC/USB に対応します。これは固定ルールではありません。一部の SoC では、需要の高いペリフェラルに独立した ACLK を与えます。 RK3399は、高速`ACLK_PERIHP/HCLK_PERIHP/PCLK_PERIHP`と低速`ACLK_PERILP0/HCLK_PERILP0/PCLK_PERILP0/HCLK_PERILP1/PCLK_PERILP1`を分離して電力制御を行います。

ゲートは親/子参照でカウントされます。リーフを有効にすると、自動的にウォークして親が有効になります。関連するすべての子が閉じられた場合にのみ、親は閉じられます。したがって、ドライバーは親ゲートを強制するのではなく、文書化されたリーフ クロックを制御する必要があります。

## 3. . 初期クロックツリーの設定 {#3-initial-clock-tree-configuration}

Linux 4.4 以降、文書化された初期化ルートは `of_clk_set_defaults()` です。 `assigned-clocks` を読み取り、`assigned-clock-parents` と `assigned-clock-rates` のオプションのエントリを位置で照合します。 3 つのプロパティは 1 対 1 のままである必要があります。シフトされたリストは、意図した設定を間違ったクロックに暗黙的に適用します。

```dts
&cru {
        assigned-clocks = <&cru ACLK_VOP0>, <&cru HCLK_VOP0>,
                          <&cru PLL_GPLL>, <&cru PLL_CPLL>;
        assigned-clock-parents = <&cru VPLL>, <&cru VPLL>,
                                 <&cru GPLL>, <&cru GPLL>;
        assigned-clock-rates = <400000000>, <200000000>,
                               <594000000>, <800000000>;
};
```

フラグメントは、RK3399ソースの例から省略されます。実際のSoCのバインディング名を使用して、完全なリストを保持します。デフォルトで有効でないクロックが有効になり、消費者が要求されていないクロックは初期化後に無効にすることができます。ソースには3つの意図的な例外について説明します。

- 有効にしておく必要がある場合は、その名前を SoC `*_critical_clocks` リストに追加します。
- 未使用クロックのクリーンアップ中にゲート定義を無効にしてはいけない場合は、ゲート定義で `CLK_IGNORE_UNUSED` を使用します。表示される有効化カウントはゼロのままである可​​能性があります。
- カーネル 6.1 では、文書化されたブート引数 `clk_gate.always_on=1 pm_domains.always_on=1` を使用してすべてのクロックを保持するか、選択した定義に `CLK_IS_CRITICAL` を使用します。すべてのクロックをアクティブに保つと、電力と引き換えに診断の安全性が確保されます。

クロック ID は SoC バインディング ヘッダーによって定義されます。 `clk-rk3xxx.c` では、共通の登録マクロは、`GATE` (ゲート レジスタとビット)、`MUX` (親セレクター)、`COMPOSITE` (マルチプレクサ、除算器、ゲート) です。別の SoC から数値 ID を発明しないでください。

## 4. . ドライバーの統合とAPI {#4-driver-integration-and-api}

名前付きの DTS クロック リファレンスを優先します。ソースの TSADC パターンは次のとおりです。

```dts
clocks = <&cru SCLK_TSADC>, <&cru PCLK_TSADC>;
clock-names = "tsadc", "apb_pclk";
assigned-clocks = <&cru SCLK_TSADC>;
assigned-clock-rates = <750000>;
```

```c
#include <linux/clk.h>

dev->pclk = devm_clk_get(&pdev->dev, "tsadc");
dev->clk = devm_clk_get(&pdev->dev, "apb_pclk");
/* devm_clk_get(NULL, "g_p_saradc") is a legacy alternative when DTS has none. */
```

関連する API は、`devm_clk_get()`、`clk_get()/clk_put()`、`devm_clk_get_optional()`、`devm_clk_bulk_get()`、`devm_clk_bulk_get_all()`、`clk_prepare()/clk_unprepare()`、`clk_enable()/clk_disable()`、`clk_prepare_enable()/clk_disable_unprepare()`、`clk_get_rate()`、`clk_round_rate()`、および`clk_set_rate()` (Hz)。該当する場合は、マネージド API とバルク API が推奨されます。

`prepare`/`unprepare` はスリープすることができ、アトミック コンテキストで実行してはなりません。 `enable`/`disable` はアトミック操作です。結合された準備/有効化ペアは、非アトミックなコンテキストでのみ便利です。すべての取得/有効化パスには、プローブの失敗や削除パスを含む、一致する解放/無効化パスが必要です。

```c
thermal->num_clks = devm_clk_bulk_get_all(&pdev->dev, &thermal->clks);
if (thermal->num_clks < 1)
        return -ENODEV;
error = clk_bulk_prepare_enable(thermal->num_clks, thermal->clks);
/* ... */
clk_bulk_disable_unprepare(thermal->num_clks, thermal->clks);
```

## 5. .. デバッグ {#5-debugging}

まずランタイム ツリーを調べます。

```sh
cat /sys/kernel/debug/clk/clk_summary
cat /sys/kernel/debug/clk_saradc/clk_rate
echo 24000000 > /sys/kernel/debug/clk_saradc/clk_rate
echo 1 > /sys/kernel/debug/clk_saradc/clk_enable_count
echo 0 > /sys/kernel/debug/clk_saradc/clk_enable_count
# Kernel 6.1 source example:
echo 1 > /sys/kernel/debug/clk_saradc/clk_prepare_enable
echo 0 > /sys/kernel/debug/clk_saradc/clk_prepare_enable
```

Debugfs ノードはビルドとカーネルに依存します。それらの存在を本番環境の前提としてスクリプト化しないでください。このソースには、選択したクロックを `TEST_CLK_OUT` にルーティングし、そのマルチプレクサ、分周器、およびゲートを CRU に設定する方法も記載されています。 RK3399 の場合、図示のオフセットは CRU_MISC_CON `0x050c`、CRU_CLKSEL58_CON `0x01e8`、および CRU_CLKGATE13_CON `0x0334` であり、運用ベースに追加されます。出力ピンをプローブする前に、ボードの回路図と SoC TRM を確認してください。

## 6. .. PLLと時計設計制約 {#6-pll-and-clock-design-constraints}

ソーステーブルは `RK3036_PLL_RATE(rate, refdiv, fbdiv, postdiv1, postdiv2, dsmpd, frac)` を使用します。その式は次のとおりです。

```text
VCO  = 24 MHz × FBDIV / REFDIV       (source range: 450–2200 MHz)
FOUT = VCO / POSTDIV1 / POSTDIV2
POSTDIV1 >= POSTDIV2
```

例:`24 MHz × 99 / 2 = 1188 MHz`、その後`1188 / 2 / 1 = 594 MHz`。 より大きいVCOはジッタを減らしますが、力を高めます;より小さい`REFDIV`はPLLのロック時間を短くします。 ターゲットレートが不在の場合、パラメータは自動的に計算される場合がありますが、このソースの注意はVCOを最大にせず、PLLジッタが重要である場合には不適切です。

ディスプレイ DCLK はパネル解像度に従うため、通常、専用の PLL が必要です。ソースは、RK303X/RK312X/RK322X/RK3288XをCPLLに、RK3368をNPLLに、RK3399デュアルディスプレイをCPLL/VPLLに、RK3568の3ポートをHPLL/VPLLに、RK3588の4ポートをV0PLLと2つのHDMI PHY PLLに、RK3576の3つのポートをVPLLと1つのHDMI PHYにマップします。 PLL、および RK3506 を 1 つのポートの最も近いディビジョンに接続します。 RK3399 では、ソースの DTS 例が示すように、HDMI VOP DCLK を VPLL にバインドし、他の VOP を CPLL にバインドします。実際の表示ルーティングで必要な場合にのみ、役割を逆転させます。

I2S、UARTおよび他の僅かの分裂器のために、源は20回であるために僅か時計を親頻度要求します。関係が実質的なジッタおよび頻度間違いを作成することを逃すこと。イーサネットは一般にギガビットのイーサネットのための厳密な50 MHzの時計およびソースに従う125 MHzを必要とします;PLLの計画が必要な精密を供給できない場合外的な水晶を使用して下さい。RK3576/RK3506 PLLの参照は元の水晶入力か、または付加されたオーディオ構成を要求できます;Bronの同等にこのBSPCは必要として下さい;

## 7. . 安全なワークフロー {#7-safe-workflow}

1. 別の Rockchip SoC からコピーされたレジスタ アドレスではなく、ボードのリリースされた DTS およびクロック ドライバーから開始します。
2. 消費者、要求されたレート、許容誤差、親候補、およびすべての共有消費者を特定します。
3. Make DTS assignments positionally consistent; use `clk_round_rate()` before committing a new rate.
4. 親、実際のレートを確認し、`clk_summary` までのカウントを有効にします。 pinmux と回路図が安全である場合にのみ、テスト出力を測定します。
5. 一時停止/再開、周辺トラフィック、表示モード、イーサネット/シリアル精度をテストします。あらゆるソースレートを取締役会レベルの保証ではなく目標として扱います。
