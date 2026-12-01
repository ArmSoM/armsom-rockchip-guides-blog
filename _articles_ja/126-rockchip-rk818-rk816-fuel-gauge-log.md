---
title: 完全なRockchipRK818/RK816の燃料炉のログ:充電器、OTGおよび電池の米国
description: 完全なRockchipRK818/RK816の燃料-ガスログ:充電器、OTGおよび電池の米国– V1.1.0
excerpt: 完全なRockchipRK818/RK816の燃料-ガスログ:充電器、OTGおよび電池の米国– V1.1.0
translation_key: 126-rockchip-rk818-rk816-fuel-gauge-log
slug: 126-rockchip-rk818-rk816-fuel-gauge-log
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- PMIC
- DTS
- バッテリー
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipRK818/RK816の燃料炉のログ:充電器、OTGおよび電池の米国

中国語のソースV1.1.0;カーネルスコープ4.4 / 4.19。 技術的な面目スコープには、モジュールの概念、関数、構成、トラブルシューティングが含まれています。 この入力に英語PDFが存在しません。 すべての4つの言語は、中国のソースから完全に派生し、元の技術的な数字を使用しています。 ArmSoMプラットフォーム参照のみ:実際のボードPMIC、SoC、SDK/BSP、カーネル、電源ツリー、バッテリー仕様を確認してください。 ハードウェアテストやブランケットボードサポートのクレームはありません。

> コード、パラメータ、ログはメーカーの例ではなくArmSoM測定です。 電力、充電電流、電圧または熱的変化は、電力損失、損傷、またはバッテリーの危険を引き起こす可能性があります。 異常な例を適用せず、通常の使用で熱保護を無効にしないでください。 ソースの矛盾は、定数を推測することなく保持されます。 この記事では、編集ノートを参照してください。 ログはソースサンプルです。 フェーズ全体に値は、1つの連続テストまたは実際のバッテリー状態を確立しません。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

技術的なプレファス: RK818/RK816は、燃料の調整と充電管理を同様の実装で提供しています。 RK818は、各ステージで重要なログを記述します。 RK816は同じ説明を参照してください。

## 1. . 充電器/OTGの検出 {#1-chargerotg-detection}

### 1.1 ドライバーファイル {#11-driver-files}

```text
drivers/power/rk818_charger.c
```

このドライバーは、充電器/OTG接続と除去を検出し、充電電流を設定します。 メッセージは、プレフィックス "rk818-charger: ". "ac", "usb", "dc" と "otg" は異なるデバイスを識別します。 1 つは接続され、 0 が切断されます。 PMIC 自体は、充電器/OTG 接続イベントを検出できません。そのため、USB 通知チェーンメッセージに実際に充電器型検出が適用されます。

### 1.2 プローブフェーズ {#12-probe-phase}

DC の充電器の登録:

```text
rk818-charger: support dc
rk818-charger: not support dc
```

Type-C の充電器の通知チェーンを登録する:

```text
rk818-charger: register typec extcon evt notifier
```

従来のUSBの充電器の通知器鎖を登録すること:

```text
rk818-charger: register bc evt notifier
```

プローブが終了したときにデバイス接続:

```text
rk818-charger: ac=1, usb=0, dc=0, otg=0
```

ドライバー版:

```text
rk818-charger: driver version: 2.0
```

### 1.3 連続したフェーズ {#13-running-phase}

USB の通知器鎖からの充電器/OTG の関係そして取り外しでき事:

```text
rk818-charger: receive bc notifier event: DISCNT    // 充电器拔出
rk818-charger: receive bc notifier event: USB       // 电脑充电插⼊
rk818-charger: receive bc notifier event: AC        // 标准充电器插⼊
rk818-charger: receive bc notifier event: CDP1.5A   // CDP类型充电器插⼊
rk818-charger: receive bc notifier event: UNKNOWN   // 不识别的充电器插⼊
rk818-charger: receive bc notifier event: OTG ON    // OTG插⼊
rk818-charger: receive bc notifier event: OTG OFF   // OTG拔出
rk818-charger: detect dc charger in                 // DC插⼊
rk818-charger: detect dc charger out                // DC拔出
```

PMICは充電器タイプを識別できませんが、充電機器が接続されているかどうかを判断できます。

```text
rk818-charger: pmic: plug out
rk818-charger: pmic: plug in
```

OTG装置を接続/取除くとき 5V の供給の変更:

```text
rk818-charger: disable otg5v
rk818-charger: enable otg5v
```

デバイスおよび現在の情報は、すべての充電器/OTG接続または削除後に更新されます。

```text
rk818-charger: ac=1 usb=0 dc=0 otg=0 v=4200 chrg=1000 input=1800 virt=0
```

### 1.4 中断されたフェーズ {#14-suspend-phase}

中断中の OTG 5V 供給の変更:

```text
rk818-charger: suspend: otg 5v on
rk818-charger: suspend: otg 5v off
```

### 1.5 操業停止段階 {#15-shutdown-phase}

操業停止の間に現在の装置関係:

```text
rk818-charger: shutdown: ac=1 usb=0 dc=0 otg=0
```

## 2. . バッテリー充電検知 {#2-battery-charge-detection}

### 2.1 ドライバファイル {#21-driver-files}

```text
drivers/power/rk818_battery.c
drivers/power/rk818_battery.h
```

燃料計を実装し、バッテリー充電会計を提供します。 識別には「rk818-bat:」を使用します。

### 2.2 プローブフェーズ {#22-probe-phase}

バッテリーを接続した後の最初の電源オンは「最初に」生成します。

```text
rk818-bat: first on: dsoc=24, rsoc=24 cap=960, fcc=4000, ov=3840
```

クラッシュ後の継続的な消費などの異常なシャットダウンが発生した場合は、コロンボのカウンタの異常を取り除き、次のブートは修正を強制します。

```text
rk818-bat: system halt last time... cap: pre=2400, now=120
```

U-Boot が燃料ゲージを初期化した場合には、カーネルのドライバーは初期化の一部をスキップして、繰り返しを回避できます。

```text
rk818-bat: initialized yet..
```

プローブ中の初期のコロンブ・カウンターの状態:

```text
rk818-bat: dsoc=32 cap=1000 v=3780 ov=3900 rv=3890 min=25 psoc=32 pcap=1000
```

燃料ゲージ版:

```text
rk818-bat: driver version 7.1
```

### 2.3 連続したフェーズ {#23-running-phase}

充電の変更とドライバーがフレームワークに報告するたびに、次のメッセージが表示されます。最初のメッセージはライブパラメーターの状態を与えます。2つ目は、主にデバッグのために、ブート初期化中にキャプチャされたパラメータ状態を与えます。

```text
rk818-bat: changed: dsoc=22, rsoc=24, v=3820, ov=3770 c=1018, cap=960, f=4000,
st=cc cv, hotdie=0
rk818-bat: dl=10, rl=12, v=3670, halt=0, halt_n=0, max=0, init=0, sw=0, calib=0,
below0=0, force=0
```

### 2.4 中断されたフェーズ {#24-suspend-phase}

システムはディープスリープに入ると、長いスタンバイは、バッテリーがシャットダウン電圧の下落させることができます。 PMICは、その後、シャットダウン後にウェイク割込みを生成します。

```text
rk818-bat: lower power yet, power off system! v=3350, c=-125, dsoc=0
```

### 2.5 の操業停止段階 {#25-shutdown-phase}

シャッターダウンで表示される重要な情報:

```text
rk818-bat: shutdown: dl=0 rl=2 c=-1220 v=3460 cap=88 f=4000 ch=1 n=0 mode=1
rest=128
```

意味、順序で: `<displayed SOC>` `<real SOC>` `<current>` `<voltage>` `<remaining capacity>` `<full-charge capacity>` `<charger present?>` `<ignore remaining fields…>`。

## 3. . RK816の燃料ゲージについて {#3-about-the-rk816-fuel-gauge}

RK816 の燃料ゲージの実装は、RK818 とほぼ同じです。 充電器の検出と燃料-ゲージの変更が組み込まれています。

```text
drivers/power/rk816_battery.c
```

識別のための接頭辞「rk816-bat:」と、メッセージの内容はRK818に非常に似ています。 RK816の上記のRK818の説明を参照してください。

{% endraw %}
