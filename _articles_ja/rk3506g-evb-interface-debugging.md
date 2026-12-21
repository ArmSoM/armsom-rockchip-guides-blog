---
title: 'RK3506G EVB1 デバッグ: 表示、CAN および CM1/Forge1 統合境界'
description: RK3506G EVB1のブート、シリアルデバッグ、ストレージオプション、I2C、RS485とJTAG共有を確認し、RK3506J製品の違いを明示的に保ちます。
excerpt: RK3506G EVB1のブート、シリアルデバッグ、ストレージオプション、I2C、RS485とJTAG共有を確認し、RK3506J製品の違いを明示的に保ちます。
translation_key: rk3506g-evb-interface-debugging
slug: rk3506g-evb-interface-debugging
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- CM1
- Forge1
tags:
- RK3506G
- ハードウェア設計
- ArmSoM
image: /assets/hardware-reference-20261110/rk3506g-evb-p12.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

タスク重視のガイドでは、キー仕様、制限、元の図をソースに説明しています。 ページごとの翻訳や、完全ピン/登録マニュアルではありません。 ベンダー例はArmSoM測定ではありません。 実際のボードのリビジョン、スキーマティック、SDK/BSP、カーネル、およびドライバを実際に適用する前にチェックし、この記事では新しいハードウェア検証が行われなかった。

**主なソース:** `Rockchip_RK3506G_EVB1_User_Guide_V1.0_20240719_CN.pdf`·PDF 40ページ.

## J製品からGの参照を分離 {#separate-the-g-reference-from-j-products}

マニュアルターゲット`RK_EVB1_RK3506G_V10_20240511Pana.brd`。 そのテーブルは、128MB DDR3LとオプションのeMMCを提供します。キットには、12V/3Aの供給と1280×720 MIPIパネルがあります。 CM1 および Forge1 は RK3506J プロダクトを文書化されます。 G EVBのメモリ、温度グレード、供給またはピンを直接転送しないでください。



[![RK3506G EVB1システム図](/assets/hardware-reference-20261110/rk3506g-evb-p12.webp)](/assets/hardware-reference-20261110/rk3506g-evb-p12.webp)

※RK3506G EVB1システム図 — 中国語のオリジナル図形、対応する英語図はこのバッチに見つかりませんでした。 `Rockchip_RK3506G_EVB1_User_Guide_V1.0_20240719_CN.pdf`、PDF p。 日 時



## 参照板の開発経路 {#development-paths-on-the-reference-board}

| パス | ソースの実装 | 接続前にチェック |
| --- | --- | --- |
| HMI | 2-lane MIPI DSI + RGBの拡張 | パネルのタイミング、バックライト、接触およびケーブル |
| 機器ネットワーク | 1つの速いイーサネットRJ45;60pinによる第2のFEPHY | 拡張 PHY、力、多重化およびドライバー |
| 制御拡張 | RGB/FLEXBUS/DSMC シェア 60pin | 抵抗器構成とピンマックス(ピンマックス) |
| フィールドコミュニケーション | 缶とRS485 | トランシーバー、終了、配線および地上の参照 |
| オーディオ | 1スピーカー、2アナログマイクとオンボードコーデック | 実際のルート、クロック、ミキサー |
| USB | OTG0タイプCのダウンロード用;OTG1タイプ-A | コネクターの形ではなく、ロール、供給およびドライバー |



[![RK3506G EVB1インターフェイスレイアウト](/assets/localized/figures/en/403248eb99b7bf940fbb.webp)](/assets/localized/figures/en/403248eb99b7bf940fbb.webp)

*RK3506G EVB1インターフェイスレイアウト — 元の中国図; 対応する英語図は、このバッチで発見されていません。 `Rockchip_RK3506G_EVB1_User_Guide_V1.0_20240719_CN.pdf`、PDF p。 日 時



## ダウンロードとシリアルアクセスを最初に確立 {#establish-download-and-serial-access-first}

ソースは、ダウンロードツールv3.28以降を使用します。 MASKROMまたはV+(RECOVERY)で適切なモードを入力し、検出を確認し、一致するLoader、パラメータ、Ubootなどのファイルを選択します。 ローダは、低`SARADC_IN1`を使用します。 実際のボードのサプライ/ボタンの指示に従って、書き込み前にバックアップします。

デバッグタイプCは、`1500000`(1.5M)バウドでUSB-UARTで、OTG0のダウンロードと異なる。 電源オンからユーザスペースへログをキープします。 カーネルの故障を調べる前に、供給、ケーブル、ポートをチェックします。 ADB 対応のイメージは、次の機能を利用することができます。

```sh
adb devices
adb shell
```

## 任意eMMCは人口の選択です {#optional-emmc-is-a-population-choice}

ページ27は、名前付き参照ボードのみにこの修正テーブルを与えます。

| ネットショップ | 源のジャンパーの方向 |
| --- | --- |
| eMMC_CLKOUT | `R1614→R1644` |
| eMMC_CMD | `R1615→R1639` |
| eMMC_D0 | `R1616→R1640` |
| eMMC_D1 | `R1617→R1641` |
| eMMC_D2 | `R1645→R1642` |
| eMMC_D3 | `R1146→R1143` |

最後の行の番号は、以前の行と異なる。それは、R16xxに静かに変更されていない、保存されます。 変更前に回路図、BOM、アセンブリ手順およびローダー/パーティションの設定を確認してください。 これらは、CM1 または Forge1 をそれらの位置で変更するための指示ではありません。

## I2C、終了、JTAG は条件 {#i2c-termination-and-jtag-have-conditions}

I2C0 ホスト HYM8563TS でん `0x51` とりあえず ES8388 でん `0x11` , 両方 3.3V . . . タッチではI2C2を `0x28/0x29`, 3.3V . . . EVBのオーディオセクションでは、自動的に機能しません。 RK730 配線の文書。

RS485は120Ωの終了スイッチを提供します。 完全なバストポロジーに従って、すべてのノードで無条件にすることはできません。 電源を切った回路に対して、CAN/RS485 配線と供給をチェックします。

JTAG_M0はWi-Fi SDIOリソースを共有します。マニュアルには、対応するスイッチ構成が必要です。 JTAGヘッダーはTMS/TCKポジションを交換します。M0はGND、TMS、TCC、VCCです。M1はGND、TCK、TMS、VCCです。 接続に不十分なIdenticalヘッダー形状です。

## 製品のソースの問題と移行 {#source-issues-and-migration-to-products}

Wi-Fiテーブルは`1T21`をプリントし、概要は1T1Rと言います。 このページはRK3576ヘッダーを保持し、UART図JTAGをラベル付けします。 これらは、追加のハードウェア機能ではなく、一貫性を記録しています。

Forge1 は HMI、ゲートウェイ、インターフェースで評価できます。カスタムキャリアの CM1 です。 メモリ、ブート媒体、入力供給、表示、バス、ソフトウェアバージョンのチェックリストを再構築します。 UI、ネットワーク、ストレージ、フィールドバスの負荷を組み合わせる前に、個々のインターフェイスと回復テストを完了し、温度と長期安定性を評価します。


## 製品と開発リソース {#products-and-development-resources}

- **CM1** — [製品](https://www.armsom.org/cm1)・[ドキュメント](https://docs.armsom.org/armsom-cm1)
- **Forge1** — [製品](https://www.armsom.org/forge1)・[ドキュメント](https://docs.armsom.org/armsom-forge1)


## さらなる読書 {#further-reading}

- [Forge1 応用計画](/ja/articles/forge1-industrial-hmi-gateway/)
- [RK730 音声コーデック](/ja/articles/rk730-audio-codec-design/)
