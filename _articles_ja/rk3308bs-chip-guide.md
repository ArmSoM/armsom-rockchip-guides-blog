---
title: RK3308B-S 解説：音声、オーディオ、ネットワーク対応組み込み機器
description: P2 Pro とともに RK3308B-S の CPU、コーデック、VAD、通信機能を解説し、資料間で異なる周波数や表示機能の記載を区別します。
excerpt: P2 Pro とともに RK3308B-S の CPU、コーデック、VAD、通信機能を解説し、資料間で異なる周波数や表示機能の記載を区別します。
translation_key: rk3308bs-chip-guide
slug: rk3308bs-chip-guide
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
image: /assets/rk3308bs/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![オリジナルイラスト — RK3308B-S](/assets/rk3308bs/block-diagram.webp)

RK3308B-Sは、オーディオキャプチャ、再生、および埋め込まれた接続に焦点を当てています。 四Cortex-A35コア、オーディオコーデック、デジタルオーディオインターフェイスにより、音声端末、ネットワークオーディオノード、機器ゲートウェイの候補が作成されます。 ArmSoM P2 Pro は、チップ機能からアプリケーションプロトタイプに移行するためのボードインターフェイスとLinux開発リソースを供給します。

## 建築・配置 {#architecture-and-positioning}

| ブロック | RK3308B-S V1.0 の機能 | 応用の役割 |
|---|---|---|
| CPU | 4つのCortex-A35、Armv8-Aのネオン | アプリケーション、プロトコル、音声処理 |
| キャッシュ | 32KB L1の指示、32KB L1データ、256KB L2 | 性能はワークロードによってまた決まります |
| メモリ | 16ビットDDR2/DDR3/DDR3L/LPDDR2、512MBアドレス空間まで | 制御された記憶使用の組み込みソフトウェア |
| リファレンス | 8つのマイクロフォンADCチャネル、ステレオDACまで | キャプチャ、ヘッドフォン、ライン出力 |
| デジタルオーディオ | I2S/PCM/TDM、PDM、SPDIF、内部リンクを含む | 実際の外部ボード接続をチェック |
| VAD | 音声アクティビティの検出と関連するストレージ | 後日認識ステージのイベント情報 |
| ネットワーク/USB | 温度範囲: 10/100M MAC、USB2.0 | PHY、無線モジュールおよびドライバーは関係を完了します |

RK3506J または RK3588 CPU、NPU、ビデオ、またはこのチップへの拡張クレームを転送しないでください。 64ビットCPUは、すべてのイメージのuserspace 64ビットを生成しません。 P2 Pro ワイヤレス接続は、SoC 無線ハードウェアを内蔵していない、別のオンボードモジュールから来ています。

## なぜ時計速度の前にオーディオを調べる {#why-examine-audio-before-clock-speed}

マルチマイクの作業は同期、チャンネルの注文、クロック、ゲイン、ノイズから始まります。 B-S マニュアルでは、最大 8 つのアナログマイク入力と PDM デジタルマイクロフォンを記述しています。これらは、自動的に添加、プラグアンドプレイリソースではありません。 コンポーネント、ピンの多重化、ドライバ、帯域幅は使用可能な構成を決定します。

VAD は、コマンドの意味ではなく、アクティビティを検知します。 ワード、音声認識、エコーのキャンセル、ビームフォーミング、音声合成はアルゴリズムとソフトウェアの統合を必要とします。 試験なし、認識距離、精度、または完全なボードスタンバイ電力を約束しないでください。

## 3つの開発パス {#three-development-paths}

**声ターミナル:** キャプチャ → 処理 → アクティビティ/偽の決定 → コマンド処理 → トークフィードバック. 1つのチャネルから始めて、配列を拡大し、実際のエンクロージャと背景ノイズでテストします。

**ネットワークの可聴周波ノード:** 受信 → バッファ/デコード → 音声出力。 通知端末、デスクトッププレイヤー、またはプロトタイプを放送する。 別のコーデック、ジッタ、ボリュームおよびアンプの回路を検証します。

**軽量のIoTのゲートウェイ:**センサー/シリアル入力→検証とバッファー→アップロード。 サービスとログの成長を制限します。 速いイーサネットはこのギガビットのルーターか高速貯蔵のプラットホームをしません。

## 周波数および表示の矛盾 {#frequency-and-display-discrepancies}

このページの付属B-S V1.0電気テーブル67のリスト**1.1GHz**最大A35周波数。 P2 Pro のドキュメントには、**1.2GHz と 1.3GHz** の両方が含まれています。 サイレントに最も高い図を採用しないでください。シリコンリビジョン、BSP、動作条件を確認します。

RockchipのジェネリックRK3308ページは、このB-Sマニュアルが1080pと言う間、720PまでのRGB / MCUを述べています。 そのソースの区別を保持します。. チップディスプレイコントローラはP2 ProのHDMIビデオコネクタではありません。 必要な信号が実際に露出されていることを確認してください。

## P2 Proで始める {#start-with-p2-pro}

ハードウェアリビジョンに一致する画像を使用して、オーディオ、ネットワーク、ストレージを確認し、ソフトウェアバージョンをフリーズします。 購入した設定に対して、eMMCとPoEのオプションをチェックしてください。 仲間の記事は、オーディオ、ゲートウェイ、マニュアルをカバーしています。 すべてのシナリオは、顧客の展開や測定結果ではなく、開発提案です。

## 関連記事・公式リソース {#related-articles-and-official-resources}

- [ArmSoM P2 Pro:マイクキャプチャ、音声インタラクション、ネットワークオーディオ](/ja/articles/p2pro-voice-audio-applications/)
- [ArmSoM P2 Pro:IoT取得と軽量ゲートウェイ開発](/ja/articles/p2pro-iot-lightweight-gateway/)
- [RK3308B-SデータシートV1.0:ダウンロード、オーディオアーキテクチャ、電気ガイド](/ja/articles/rk3308bs-datasheet-v10/)
- [Rockchipオーディオ](/ja/articles/023-rockchip-audio/)
- [RockchipRK3308](https://www.rock-chips.com/a/cn/product/RK33xilie/2018/0614/908.html)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — BSP](https://github.com/ArmSoM/armsom-p2pro-bsp)
