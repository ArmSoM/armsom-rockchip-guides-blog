---
title: ArmSoM P2 Pro:マイクキャプチャ、音声インタラクション、ネットワークオーディオ
description: VAD、アルゴリズム、ボードインターフェイスを分離しながら、P2 Proで音声ターミナル、ネットワーク再生、マルチチャネルキャプチャを計画します。
excerpt: VAD、アルゴリズム、ボードインターフェイスを分離しながら、P2 Proで音声ターミナル、ネットワーク再生、マルチチャネルキャプチャを計画します。
translation_key: p2pro-voice-audio-applications
slug: p2pro-voice-audio-applications
lang: ja
date: '2026-11-02'
author: ArmSoM
category: production
products:
- P2pro
tags:
- RK3308B-S
- RK3308
- プチプロ
- オーディオ
- クラウド
- ArmSoM
image: /assets/rk3308bs/p2pro-layout.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![オリジナルイラスト — ArmSoM P2 Pro](/assets/rk3308bs/p2pro-layout.webp)

マイク、出力、ネットワーク、Linuxソフトウェアを組み込むときに音声開発ボードが便利です。 RK3308B-SベースのArmSoM P2 Proは、音声のプロトタイプ、ネットワークオーディオノード、マルチチャネルキャプチャ実験に適しています。 複雑なアルゴリズムを加える前に安定した信号鎖を確立して下さい。

## 露出したインターフェイスを理解する {#understand-the-exposed-interfaces}

P2 Pro のドキュメントでは、8 個の MIC 入力、PDM/I2S、40 ピンヘッダーで出力される 2 つの行の出力と SPDIF の出力を、オーディオ ジャックにリストします。 MICインターフェイスは完全なマイクロフォンの配列が合いません。 マイク、ジオメトリ、ケーブル、キャプチャの設定を別々に選択します。

このオーディオ指向の40ピンヘッダーは、Raspberry Pi対応を想定してはいけません。 回路図、電圧、MICBIAS、差動入力を確認してください。 出力ラインはスピーカー出力ではありません。

## 音声コマンド端末 {#voice-command-terminal}

別々のキャプチャ、プリプロセッシング、イベント検出、認識、アクション、フィードバック。 VADは活動情報を供給します。 別にウェイクワードと認識ソフトウェアを選択します。 限られた語彙のローカル認識や、明示的に選択したリモートサービスを評価します。 ローカル処理には、CPU、メモリ、および精度テストが必要です。リモート処理では、ネットワーク、レイテンシ、データ処理の検討を追加します。

サイレンス、背景音楽、複数のスピーカー、デバイスの自身の再生と接続の損失をテストします。 偽のトリガーを記録します。, 見逃し、エンドツーエンドレイテンシを成功のウェイクアップではなく、. 認識範囲やバンドルされたアルゴリズムのライセンスはここに約束されていません。

## ネットワーク再生と通知 {#network-playback-and-notifications}

別の受信、緩衝、解読および再生。 実行中のテスト、回復の流れおよび容積の変更。 アンプを使用するときは、ラインレベルと接地を確認します。ヘッドフォン/ライン仕様は、スピーカ出力電力を終わらせません。

パブリックスペース通知、デスクトッププレーヤー、音声機器のフィードバックは、プロトタイプが可能です。 デバイス間で同期再生は、時間同期、クロックドリフト処理とバッファリングを必要とします。 Wi-Fi 単独では保証しません。

## マルチチャネルキャプチャ {#multichannel-capture}

極性を検証し、マイクとサンプル形式を生成し、個別にチャネルマッピングをチェックし、一緒にキャプチャします。 マニュアルは、内部のコーデック接続から外部オーディオIOを区別します。 コントローラーのカウントは独立した外部ポートカウントではありません。選択したインターフェイスのサンプルレート/チャネルの組み合わせを確認します。

これらの読み取り専用の列挙コマンドは、ALSAツールを必要とし、音声を録音しません。 それらをハードコーディングするのではなく、出力からデバイス番号を発見:

```sh
cat /proc/asound/cards
arecord -l
aplay -l
```

## 安定した操作に向ける {#towards-stable-operation}

ボードのリビジョン、イメージ、カーネル、サウンドカードの設定、マイク、供給を修正。 キャプチャの中断、サンプルを落とす、クロックドリフト、再生カップリングおよび温度をチェックします。 長時間録画では、容量とフラッシュ耐久性の計画が必要です。 公開されたクロック値の競合はアルゴリズムの性能を確立できません。 公式サイトのBSPとサイトの音声ガイドで続けてください。このシリーズでは、文書化されたコマンドはハードウェアテストではありません。

## 関連記事・公式リソース {#related-articles-and-official-resources}

- [RK3308B-S 説明:音声、音声、接続された組み込みデバイス](/ja/articles/rk3308bs-chip-guide/)
- [ArmSoM P2 Pro:IoT取得と軽量ゲートウェイ開発](/ja/articles/p2pro-iot-lightweight-gateway/)
- [RK3308B-SデータシートV1.0:ダウンロード、オーディオアーキテクチャ、電気ガイド](/ja/articles/rk3308bs-datasheet-v10/)
- [Rockchipオーディオ](/ja/articles/023-rockchip-audio/)
- [RockchipRK3308](https://www.rock-chips.com/a/cn/product/RK33xilie/2018/0614/908.html)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — BSP](https://github.com/ArmSoM/armsom-p2pro-bsp)

## マイクロホンアレイ検査と受入 {#microphone-array-testing-and-acceptance}

- [ArmSoM マイク配列のテスト:ラウドスピーカー、録画一貫性と音声機能](/ja/articles/rockchip-microphone-array-test/)
