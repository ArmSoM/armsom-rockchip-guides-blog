---
title: RK3588のハードウェア テスト報告書の読書:力、DDRおよびインターフェイス検証
description: RK3588ベンダーのレポートで23のテストグループをAIM7、Sige7、LM7プロジェクトのレビューと測定計画に変えます。
excerpt: RK3588ベンダーのレポートで23のテストグループをAIM7、Sige7、LM7プロジェクトのレビューと測定計画に変えます。
translation_key: rk3588-hardware-test-report
slug: rk3588-hardware-test-report
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- ハードウェア設計
- ArmSoM
image: /assets/localized/figures/en/61b2f9c8eb7249aa504e.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

タスク重視のガイドでは、キー仕様、制限、元の図をソースに説明しています。 ページごとの翻訳や、完全ピン/登録マニュアルではありません。 ベンダー例はArmSoM測定ではありません。 実際のボードのリビジョン、スキーマティック、SDK/BSP、カーネル、およびドライバを実際に適用する前にチェックし、この記事では新しいハードウェア検証が行われなかった。

**主なソース:** `RK3588_HW_Test_Report_Summary V1.3_20230215.pdf`·PDF 51ページ.

## 参照方法、あなたの板のための承認無し {#a-reference-method-not-approval-for-your-board}

51ページレポートには、パワー、DDR、ストレージ、ビデオ、ネットワーク、オーディオを網羅する23グループが含まれています。 測定値を定義し、条件を保持し、マージン行動を調べるのに役立ちます。 AIM7、Sige7およびLM7はRK3588プロダクトを文書化しましたが、異なったキャリア、インターフェイス、冷却および供給は自身の結果を必要とします。

ファイル名は V1.3_20230215 と書かれています。カバーはまだ V1.2_20220829 を言います。 リビジョンテーブルは、V1.3とRGMIIのアップデートをpに追加します。 44. の 実際のファイルに従って、バージョンの不備を保持します。

## 23グループを組織する {#organize-the-23-groups}

| ソース番号 | 試験グループ | 保持する条件と証拠 |
| --- | --- | --- |
| 01–03 | 供給のさざ波、電力順序、消費 | 負荷、包囲された、柵、テスト ポイント、調査、制動機および測定の境界 |
| 04–06 | LPDDR4, LPDDR5, eMMC | 装置/BOM、DDRの初期化、頻度、温度、タイミングおよび支えられたI/O |
| 07–09 | PCIe3.0、PCIe2.0、SATA3.0 | リンクモード、車線、ケーブル/アダプター、目/波形および支えられた交通 |
| 10–12 | HDMI TX、タイプC DP、eDP | 出力モード、車線、表示/負荷、コネクターおよび据え付け品 |
| 13–16 | MIPI D/C の PHY、MIPI DPHY、USB3.0、USB2.0 | 率、方向、モード、負荷、ケーブルおよびテスト ポイント |
| 17–20 | RGMII, SDMMC, SPDIF, UART | I/O電圧、頻度、方向、タイミングおよび間違いの状態 |
| 21–23 | I2S, PDM, I2C | 時計、サンプル/バスレート、負荷、プルアップおよびエッジ |

電源と起動、メモリの安定性、個々のインタフェース、そして最終的に同時負荷および温度境界で始まります。 デスクトップに到達し、ネットワークリンクを確立したり、一つのビデオを再生したりすることは、この計画をカバーしていません。



[![ベンダー供給のさざ波テストおよび条件](/assets/localized/figures/en/61b2f9c8eb7249aa504e.webp)](/assets/localized/figures/en/61b2f9c8eb7249aa504e.webp)

*ベンダー供給リップルテストと条件 — 元の中国図; このバッチで対応する英語図が見つかりませんでした。 `RK3588_HW_Test_Report_Summary V1.3_20230215.pdf`、PDF p。 必須項目



## Ripple測定では、定義された設定が必要です {#ripple-measurements-require-a-defined-setup}

ページ 6 は RK3588 EVB、24°C の包囲された、最高の TSADC 75°C および Antu 8.4.3/stressapptest の負荷を使用します。 また、永続性、50Ωおよび無効な帯域幅制限を記録します。 これらは、測定設定をユニバーサル接続方法ではなく記述します。 50Ω入力前にプローブと継手がレールを不適切にロードしないことを確認します。

地上鉛の長さ、テストポイント、帯域幅、ピークからピークまでピーク波、平均電圧および繰り返しを記録して下さい。 アイドルとバーストのロードは、異なる結果を得ることができます。 負荷条件のないスクリーンショットは再現が困難です。



[![RK3588 NVR DEMOの電力シーケンス例](/assets/hardware-reference-20261110/rk3588-test-p07.webp)](/assets/hardware-reference-20261110/rk3588-test-p07.webp)

※RK3588 NVR DEMOの電源シーケンス例 — 元の中国図; 対応する英語図は、このバッチで見つかりませんでした。 `RK3588_HW_Test_Report_Summary V1.3_20230215.pdf`、PDF p。 郵便番号



## 成功したブートは正しいシーケンシングを確立しません {#successful-boot-does-not-establish-correct-sequencing}

. . . 7 配列例では、RK3588 NVR DEMO を 1 つの RK806-1 で使用しています。 それらの信号をあなたの力木に、有効化し、調整し、参照の時計にマップして下さい。 コールドブート、急速再起動、過電圧および低電力除去をチェックしてください。 初期値ではAIM7、Sige7、LM7のタイミングは変更できません。

. . . 12 消費サマリーは、`RK3588 Power Consumption Test Report V1.1_20220829_CN` に別途参照します。 本記事では、その要約だけでボードアダプターの評価を導いたりしません。 周辺スタートアップ電流、変換損失、冷却は予算に所属しています。

## 機能、信号の質および安定性を別に受け入れて下さい {#accept-function-signal-quality-and-stability-separately}

デバイス列挙は、作業リンクの一部だけを実証します。 PCIe/SATA/USB では、熱安定化後の交渉率、ダウングレード、エラー、スループットを確認します。 ディスプレイ、ピクセルのフォーマット、リフレッシュレート、ジッタ、レシーバーをチェックします。 DDRの結果は、実際のメモリ、ルーティング、初期化を識別する必要があります。

試験されたLPDDR4/LPDDR5装置およびインターフェイス モードはすべてのArmSoMプロダクトの同一部分をほとんどないしません。 メモリ、キャリア、コネクタ、ケーブルの変更は、影響を受けるテストを再評価する必要があります。 古いスクリーンショットは新しいハードウェアを修飾することはできません。



[![オリジナルRGMIIテストテーブルとノート](/assets/hardware-reference-20261110/rk3588-test-p44.webp)](/assets/hardware-reference-20261110/rk3588-test-p44.webp)

※原発のRGMIIテストテーブルとノート — 元の中国図; 対応する英語図はこのバッチに見つかりませんでした。 `RK3588_HW_Test_Report_Summary V1.3_20230215.pdf`、PDF p。 お電話でのお問い合わせ



## RGMIIは信号の所有権を図っています {#rgmii-illustrates-signal-ownership}

外部のRTL8211 PHYに由来する`tR_RXC/tF_RXC`を識別します。 これは、シグナルのソースを区別します。システム検証中に SoC で到着するクロックを無視するだけではありません。 タイミング障害を割り当てる前に送信機、受信機、遅延構成およびプローブポイントを特定します。

## 有用なテスト記録のための最小証拠 {#minimum-evidence-for-a-useful-test-record}

板/キャリアの修正、BOM、イメージ/kernel、周囲温度、装置/キャリブレーション、接続図、負荷、受諾基礎、未加工結果および再テストの結論を保って下さい。 ベンダーの参照、プロジェクトターゲット、および測定をボードに分けます。 それぞれの失敗に再現可能なステップを追加します。

Sige7は、アプリケーション/周辺評価の開始点を提供できます。 AIM7またはLM7プロジェクトには、同じレコードでキャリア、接続、冷却を必ず含める必要があります。 製品選択は、システムフォームとインターフェイスを追って、このベンダーレポートの存在だけではありません。


## 製品と開発リソース {#products-and-development-resources}

- **AIM7** — [製品](https://www.armsom.org/aim7)・[ドキュメント](https://docs.armsom.org/armsom-aim7)
- **Sige7** — [製品](https://www.armsom.org/sige7)・[ドキュメント](https://docs.armsom.org/armsom-sige7)
- **LM7** — [製品](https://www.armsom.org/lm7)・[ドキュメント](https://docs.armsom.org/armsom-lm7)


## さらなる読書 {#further-reading}

- [RK3588 NVR リファレンス設計](/ja/articles/rk3588-nvr-reference-design/)
- [生産工程とチェックリスト](/ja/articles/rockchip-hardware-production-checklist/)
