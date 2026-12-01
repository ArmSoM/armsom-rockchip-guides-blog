---
title: RK3576およびRK3588のGPIO I2CおよびSPIのための装置木の上敷
description: ArmSoM RK3576 または RK3588 の設計を拡張する際に、オーバーレイとピン制御を意図的に使用してください。
translation_key: 004-device-tree-overlays-gpio-i2c-spi
slug: device-tree-overlays-gpio-i2c-spi
date: 2026-10-12
author: ArmSoM 編集部
category: interfaces
products:
- Sige5
- Sige7
tags:
- Linuxデバイスツリー
- GPIO
- I2C
- SPI
- ArmSoM 40ピンヘッダー
keywords: Linux デバイス ツリー、GPIO、I2C、SPI、ArmSoM 40 ピン ヘッダー
canonical_url: ''
lang: ja
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3576およびRK3588のGPIO I2CおよびSPIのための装置木の上敷

ArmSoM RK3576 または RK3588 の設計を拡張する際に、オーバーレイとピン制御を意図的に使用してください。

![デバイスツリーは、RK3576とRK3588ワークフロー図のGPIO I2CとSPIのオーバーレイ](/assets/004-device-tree-overlays-gpio-i2c-spi-flow.svg)

## この記事で判断できること {#what-this-article-helps-you-decide}

デバイス ツリーの変更は、ハードウェアの意図を説明します。 GPIO ヘッダー ピンは、その代替機能と電気的制約が確認されるまでは安全に再利用できません。このガイドはエンジニアリング ワークフローであり、正確な ArmSoM 製品およびリビジョンの回路図、リリース ノート、または安全手順に代わるものではありません。

## 対象プラットフォーム {#platform-context}

ArmSoM ピン テーブルには、40 ピン ヘッダー信号ごとの複数の機能が示されています。 Linux オーバーレイのドキュメントでは、オーバーレイの変更がベース ツリーに対してどのように解決されるかについて説明しています。

実務では、ボード、BSP／イメージのバージョン、周辺機器のリビジョン、電源構成、再現可能なコマンドを一つのプロジェクト記録にまとめます。現場で問題を診断しやすくなり、研究室で動作した構成が文書化されないまま必須条件になることを防げます。

## 再現可能な導入手順 {#reproducible-starting-procedure}

最小限のノードから開始し、カーネルと一致する dtc でコンパイルし、ブート後にライブ ツリーを検査します。

```bash
/dts-v1/; /plugin/;
/ { fragment@0 { target-path = "/"; __overlay__ { demo { compatible = "vendor,demo"; status = "okay"; }; }; }; };
```

コマンドの出力、カーネルとイメージの版、ボードのリビジョン、接続した周辺機器の識別情報を記録します。記憶媒体への書き込み、起動設定の変更、電源制御を行うコマンドは、実行前に対象ボードのマニュアルで手順を確認してください。

![デバイスツリーは、RK3576とRK3588検証ループ図のGPIO I2CとSPI用のオーバーレイ](/assets/004-device-tree-overlays-gpio-i2c-spi-validation.svg)

## 検証チェックリスト {#validation-checklist}

- [ ] ArmSoM ボードの正確な型番、リビジョン、メモリー／ストレージ構成、給電方法を確認します。
- [ ] `uname -a` の出力、イメージ／ビルドの版、起動時のシリアルログ全体を保存します。
- [ ] 性能を調整する前に、対象のハードウェアノードまたはコネクターを確認します。
- [ ] 変更は一度に一項目とし、変更前後の記録を残します。
- [ ] 結果を示す際は、負荷、環境、ソフトウェアの版、測定方法を併記します。

## トラブルシューティング {#troubleshooting}

**症状：想定したデバイスや動作が確認できない。** 実行中のイメージとデバイスツリーを製品資料と照合し、その後で電源、ケーブルの向き、コネクターの接続状態、起動ログを確認します。

**症状: コマンドは存在しますが、予期しない結果が得られます。** これは構文のデモであり、ボード対応のオーバーレイではありません。正確な ArmSoM カーネル ツリーからラベル、pinctrl グループ、レギュレーター、およびバス アドレスを解決します。

**症状：一度は動作した設定が再起動後に失われる。** 変更をイメージ、起動設定、デバイスツリー、サービス定義のどこに保存すべきか、または一時的な実行時コマンドで設定していたのかを確認します。シリアルログと最小限の再現手順を保存してください。

## 結果を公表する際の注意 {#publishing-notes}

この記事では、確認していないベンチマーク値、互換性、実測結果を示していません。測定結果を追加する場合は、試験機、ソフトウェアの版、負荷、周囲環境、反復回数、元の記録を併記してください。

## 参考資料 {#references}

- [ArmSoM オープンソース ハードウェア デベロッパー センター](https://docs.armsom.org/)
- [ArmSoM Sige5 RK3576 の製品資料](https://docs.armsom.org/armsom-sige5)
- [ArmSoM Sige7 RK3588 の製品資料](https://docs.armsom.org/armsom-sige7)
- [ArmSoM AIM5 RK3576 の製品資料](https://docs.armsom.org/armsom-aim5)
- [ArmSoM AIM7 RK3588 の製品資料](https://docs.armsom.org/armsom-aim7)
- [Linux カーネル DeviceTree ドキュメント](https://docs.kernel.org/devicetree/)
- [Rockchip RK3588 簡単なデータシート](https://www.rock-chips.com/uploads/pdf/2022.8.26/191/RK3588%20Brief%20Datasheet.pdf)


## 公開前の確認 {#pre-publication-check}

- [ ] 製品機能、ピン、インターフェースの説明を、現在のボード資料と照合します。
- [ ] 必要に応じて、汎用コマンドを対象イメージ／リリースで検証済みのコマンドに置き換えます。
- [ ] スクリーンショット、図、代替テキストが最終的なボードと手順に合っていることを確認します。
- [ ] ページ先頭のメタデータに正規 URL と著者／編集者の表示を追加します。
- [ ] 安全性、書き込み手順、電気的条件、提供状況に関する記述を技術責任者が確認します。
