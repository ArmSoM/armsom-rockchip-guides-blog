---
title: 'Rockchip PLL スペクトラム拡散: EMI、SSMOD、および SSCG ガイド'
description: 'Rockchip PLL スペクトラム拡散構成リファレンス: パラメーター、レジスターの例、U-Boot/カーネルの変更、ジッターおよび安定性の制限。'
translation_key: 035-rockchip-pll-spread-spectrum
slug: 035-rockchip-pll-spread-spectrum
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
- PLL
- SSCG
- SSMOD
- EMI
- RK3588
- RK3576
keywords: ArmSoMのRockchipPLLはスペクトルSSCG SSMOD EMI RK3588 RK3576を広げます
excerpt: Rockchip PLL スペクトラム拡散クロッキングの完全なパラメータ、レジスタ、およびリスク リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip PLL スペクトラム拡散: EMI、SSMOD、および SSCG ガイド

これは、ArmSoM検証レポートではなく、ソース由来のプラットフォームリファレンスです。 Sige7/AIM7 (RK3588) および Sige5/CM5/AIM5 (RK3576) を含む文書化された支えられた SoC を使用して板に SoC/BSP のレベルで適用します。 正確なCRUレジスタマップ、PLLの親の木、下流の消費者を確認し、登録をする前にファームウェア/カーネルをブートします。 ArmSoMEMI、ジッタ、安定性、認証測定は行いません。

出典: *Rockchip PLL 周波数拡散機能の詳細説明*、V1.8.0、2025 年 4 月 16 日。中国の情報源は 13 ページあります。英語版ソースは改訂履歴が別なので12ページあります。中国語の 6 ～ 7 ページと英語の 5 ～ 6 ページには、対応するソース図が含まれています。表紙/法律資料、対象読者、改訂履歴は省略されています。 [編集後記](/docs/rockchip-pll-ssmod-clock/EDITORIAL-NOTES.md)。

## 1. . スプレッドスペクトラムのコンセプト {#1-spread-spectrum-concept}

多くの場合、クロック エッジはシステム内で最も高い周波数の信号であり、EMI の一般的な発生源となります。スペクトラム拡散クロック生成 (SSCG/SSG) は、クロック周波数を変調して、狭い周波数帯域に集中するエネルギーを分散します。これにより、基本波と奇数高調波のピークが低くなります。同期データ、アドレス、および制御信号がクロック ソースで変調されるため、これはシステム レベルの技術です。

![ソース図: SSG の原則](/docs/rockchip-pll-ssmod-clock/assets/Rockchip_Developer_Guide_Pll_Ssmod_Clock_EN-p5-X42.webp)

### 1.1 パラメータ {#11-parameters}

- **変調率**: 設定範囲を横断して、出力頻度が急速に変化する。 セットアップ/ホールドの問題を回避するために、ソースクロック周波数のはるかに下回るはずであり、まだ、可聴性20 Hz〜20 kHz領域上。 ソースは典型的な30〜120 kHz範囲を状態にします。
- **変調度**: ソース周波数からの周波数偏差。パーセンテージで表されます。一般に、深さが深いほど EMI ピークは低くなりますが、システムが許容できる範囲内に留める必要があります。

![出典:EMIは異なる変調深さでピークをピーク](/docs/rockchip-pll-ssmod-clock/assets/Rockchip_Developer_Guide_Pll_Ssmod_Clock_EN-p6-X48.webp)

## 2. . PLLパラメータ構成 {#2-pll-parameter-configuration}

### 2.1 一般PLL(RK3588を除く) {#21-general-plls-except-rk3588}

1. 分数モードを有効にする: `dsmpd = 0` を設定します。フラクショナル モードのない PLL はスペクトラム拡散をサポートしません。
2. `ssmod_reset = 0`、`ssmod_disable_sscg = 0`、`ssmod_bp = 0`を設定します。
3. `ssmod_spread = n`、`n = 0…0x1f` で振幅を設定します。 `n`は`0.n%`を表します。
4. `ssmod_divval = n`、`n = 0…0xf`でレートを設定します。

```text
spread-spectrum rate (Hz) = 24000000 / refdiv / 128 / n
```

`refdiv`は、通常1のPLLパラメータで、ソースに応じています。 ターゲットTRMを確認してください。 RK3399だけで外部ベクトルテーブルが必要です:`ssmod_sel_ext_wave = 1`と`ssmod_ext_maxaddr = 0xff`を設定します。

### 2.2 RK3588 PLLs {#22-rk3588-plls}

- ディザモードを有効にするには、`sscg_en = 1` を設定します (`0` は無効にします)。
- `mrr = 0…63` を使用して振幅を設定します。出典公式: `MR = mfr * mrr / m / 32`。
- `mfr = 0…255` を使用してレートを設定します。出典公式: `MF = Fin / p / mfr / 32`。
- `sel_pf`: `0` ダウンスプレッド、`1` アップスプレッド、`1x` センタースプレッドを設定します。ソースはジッターのため、一般にセンタースプレッドを推奨しています。

## 3. . 事例集 {#3-register-examples}

これらの例はソース コマンドであり、普遍的な安全なレシピではありません。アドレス、ターゲット PLL、およびビット エンコーディングは SoC 固有です。

```sh
# RK3399 GPLL
io -4 0xff760094 0x00010001
io -4 0xff760090 0x1f000100
io -4 0xff760090 0x00f000f0
io -4 0xff760094 0xff00ff00
io -4 0xff76008c 0x00080000
io -4 0xff760090 0x00070000

# RK3328 CPLL / PX30 GPLL / RK3308 VPLL0 / RV1126 HPLL / RK1808 GPLL
# use each target's CRU base address; amplitude is 0x1f000800,
# rate is 0x00f00060, then fractional mode and SSMOD enable.

# RK356X GPLL
io -4 0xfdd2004c 0x1f000800
io -4 0xfdd2004c 0x00f00060
io -4 0xfdd20044 0x10000000
io -4 0xfdd2004c 0x00070000

# RK3588 GPLL
io -4 0xfd7c01cc 0x00ff000c
io -4 0xfd7c01cc 0x3f000500
io -4 0xfd7c01cc 0xc0008000
io -4 0xfd7c01d0 0x00010001

# RK3576 GPLL
io -4 0x272001cc 0x00ff000c
io -4 0x272001cc 0x3f000500
io -4 0x272001cc 0xc0008000
io -4 0x272001d0 0x00010001
```

このソースには、RK3528 (`0xff4a006c`/`0xff4a0064`)、RK3562 (`0xff10006c`/`0xff100064`)、RK2118 V0PLL (`0x50b1002c`/`0x50b10024`)、RV1103B の同等の一般 PLL 例も示されています。 (`0x2006006c`/`0x20060064`)、RK3506 (`0xff9b000c`/`0xff9b0004`)、RV1126B/RV1126B-P (`0x2000002c`/`0x20000024`)。それらのシーケンスは、上記と同じ振幅/レート/フラクショナル モード/イネーブル順序を保持します。すべての完全な書き込み値に対してソース PDF とターゲット TRM を使用します。 RK3036、RK312X、RK322X、RK3188、RK3288、RK3368はソースによりこの機能をサポートしていません。

提案されたレートは30 kHzです。 ソースは普遍的な広さを与えません:実験室の測定およびEMIの証明によってそれを決定して下さい。 同じようなPLLsは一致のPLAの基底アドレスを、コピーされた住所要求しません。

## 4. . 持続的な構成 {#4-persistent-configuration}

パラメータが解決したら、初期設定を行います。 RK3399 では、ソースコードは `drivers/clk/rockchip/clk_rk3399.c` で U ボット書き込みと、`drivers/clk/rockchip/clk-rk3399.c` でカーネルが書き込み、クロックの初期化後、プロバイダを登録する前に。 DPLL/DDR SSC では、ローダーにそれを適用します。 DDR クロックを他の場所で変更すると、システムが不安定またはクラッシュさせることができます。

代表的なRK3399 Uブートの順序:

```c
writel(0x1f001f00, &priv->cru->dpll_con[4]);
writel(0x00f00060, &priv->cru->dpll_con[4]);
writel(0x7f002700, &priv->cru->dpll_con[5]);
writel(0x00080000, &priv->cru->dpll_con[3]);
writel(0x00070000, &priv->cru->dpll_con[4]);
writel(0x00010001, &priv->cru->dpll_con[5]);
```

## 5. .. エンジニアリングの限界と検証 {#5-engineering-limits-and-validation}

SSCG は、イーサネットや CAN など、精度が重視される一部のクロックには不適切です。これによりジッターが発生し、セットアップ/ホールド エラー、高いエラー率、または PLL ロック損失が発生する可能性があります。情報源は、追加される周期ジッターが約 0.05% 未満であると推定していますが、これは基板レベルの保証ではありません。

PLL SSC を有効にすると、その PLL より下のすべてのセルフクロックに影響します。 eMMC や SDIO などの共有コンシューマには異なる EMI ニーズがある可能性があるため、両方を検証した後でのみ妥協点を選択してください。 DDR、USB、SDIO、I2C、SPI、I2S、USB3.0、PCIe、および eDP は SSC 要件を定義する場合があります。それらの仕様を使用してください。必要な場合にのみ SSC を有効にし、EMI を満たす最小の深さを使用します。 USB2.0 は SSC 後の周波数テストに失敗する可能性があります。 PHY エラスティック バッファのサイズは許容誤差に影響します。すべてのプロジェクトを個別の安定性と互換性のケースとして扱います。
{% endraw %}
