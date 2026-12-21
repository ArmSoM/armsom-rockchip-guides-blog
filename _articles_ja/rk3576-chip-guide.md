---
title: RK3576 解説：8 コア CPU から ArmSoM のエッジ AI 製品へ
description: RK3576 の仕様と ArmSoM 製品への組み込み条件を、図と製品ドキュメントを交えて解説します。
excerpt: RK3576 の仕様と ArmSoM 製品への組み込み条件を、図と製品ドキュメントを交えて解説します。
translation_key: rk3576-chip-guide
slug: rk3576-chip-guide
lang: ja
date: '2026-11-02'
author: ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- CM5
- Sige5
- Rockchip
- ArmSoM
image: /assets/rk3576/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK3576 は、画像処理、推論、表示、通信をエッジ機器に統合します。選定では CPU のコア数だけでなく、アプリケーションの各処理を適切なアクセラレーターに割り当て、必要なインターフェースを備えた ArmSoM ボードまたはモジュールを選ぶことが重要です。

![RK3576ブロック図、データシートV1.0ページ22](/assets/rk3576/block-diagram.webp)

## CPU、GPU、NPU のロール {#cpu-gpu-and-npu-roles}

| ブロック | V1.0 の指定 | 応用の役割 |
|---|---|---|
| CPU | 4× Cortex-A72 + 4× Cortex-A53; 1MB/512KB L2 | OS、プロトコル、ビジネスロジック、および前処理 |
| GPU | Mali-G52 MC3 | UI 描画、およびドライバーが対応するグラフィックス処理 |
| NPU | 2 コアを協調または独立して使用。INT8 で 6 TOPS（原資料の注記あり） | サポートされている演算子でニューラルネットワークを変換 |
| メモリ | 16 ビットのチャネルを 2 本搭載。LPDDR4/4X-4266、LPDDR5-4800 に対応し、アドレス空間は最大 16GB | モデル、フレームバッファ、アプリケーションデータ |
| イメージング/ビデオ | 16MP ISP、RGAおよびビデオコーデック | キャプチャ、リサイズ、圧縮 |

これらはチップの機能であり、各ボードで全インターフェースを利用できるという意味ではありません。V1.0 の 41 ページでは、CPU、GPU、NPU の最大周波数は引き続き TBD（未定）と記載されています。動作周波数は実際の製品と OS イメージの設定で確認してください。V1.0 と新しい公式 Brief V1.2 は、6 TOPS の注記を **スパース演算（sparsity）**と説明しています。この値はモデルのフレームレートを示すものではなく、算出条件が異なる TOPS 値とそのまま比較することもできません。

## 実用的なエッジビジョンパイプライン {#a-practical-edge-vision-pipeline}

ワークステーション検査では、カメラがオブジェクトをキャプチャし、構成されたISPは画像の処理を行ない、RGAは再サイズと色の操作を処理することができ、NPUは変換モデルを実行し、CPUは決定ルールを適用し、イベントやレポート結果を保存します。 ディスプレイは、ステータスとレビュー画像を提供します。

現地のチェーンを保ち、生のビデオの伝達を減らすことができます。 結果はカメラのドライバー、照明、訓練データ、オペレータ適用範囲および記憶転送によって決まります。 エンドツーエンドレイテンシ、偽検出、および持続温度を測定するだけでなく、1つのNPU推論呼び出し。

## フォーマットでビデオ制限を読む {#read-video-limits-by-format}

V1.0 概要は、8K30 または 4K120 までのデコードを記述し、詳細なエントリでは、コーデック固有の制限を設定しています。 H.264 は、別のコーデックの上限を継承できません。 新しくなった公式のブリーフV1.2は、主にコーデックで4Kモードをリストします。このガイドは、リビジョンを無条件の最大仕様に結合しません。

解読、出力表示、同時並列ストリームは別々の質問です。 意図した解像度、フレームレート、ビットレート、ビットレート、ビット深さ、コーデックに一致するファイルをテストし、アプリケーションが本当にハードウェアアクセラレーションを使用することを確認します。 HDMIバージョンラベルは、すべての表示モードを保証するものではありません。

## Sige5 プロトタイプから CM5 製品まで {#from-a-sige5-prototype-to-a-cm5-product}

![ArmSoM CM5の計算モジュール](/assets/rk3576/cm5.webp)

Sige5は、周辺機器を直接接続し、アルゴリズム、ネットワーク、インタラクションを検証するためのSBCです。 CM5はエンクロージャ、コネクターおよび専門にされた周辺機器のまわりで設計されているキャリアのための計算モジュールです。 RK3576 を共有すると、アプリケーション体験が実行できますが、デバイスツリー、ピンのマルチプレックス、電源、冷却もレビューが必要です。

インテリジェント端末、HMI、ゲートウェイ、ハードウェアを選択する前に、必須の周辺機器をリストします。 PCIe、SATA、USB はコンボ PHY を共有している機能が、必ずしも一緒に動作することができない独立したポートではありません。

## 検証注文を提案 {#suggested-validation-order}

1. ボードリビジョン、OSイメージ、カーネル、NPUランタイムをフリーズします。
2. カメラ、ネットワーク、ストレージを検証し、独立して表示します。
3. 実データでモデルを変換し、精度とエンドツーエンドのパフォーマンスを測定します。
4. 回復、ログの回転、パワーロス処理および更新戦略を追加します。
5. 最終エンクロージャ内の持続荷重と温度テストを実行します。

これは、完全なArmSoMアプリケーションベンチマークのレポートではなく、技術的な解釈と提案された開発パスです。

## シリーズ・製品リンク {#series-and-product-links}

- [ArmSoM CM5 は Raspberry Pi CM4/CM5 の代替: 選択と移行](/ja/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [Sige5 で何ができる？ RK3576 を使った六つのエッジコンピューティング用途](/ja/articles/sige5-rk3576-applications/)
- [RK3576データシート V1.0:ダウンロード、パッケージ、電気および熱ガイド](/ja/articles/rk3576-datasheet-v10/)
- [ArmSoMCM5](https://www.armsom.org/cm5) · [ArmSoMSige5](https://docs.armsom.org/armsom-sige5)

## 参考資料 {#references}

- [RockchipRK3576](https://www.rock-chips.com/a/en/products/RK35_Series/2024/1212/2033.html)
- [RK3576 簡略 V1.2 (2025-08-28)](https://www.rock-chips.com/uploads/pdf/2024.3.18/191/RK3576%20Brief%20Datasheet%20V1.2-20250828.pdf)
- [ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)
- [ラズベリーパイCM5](https://www.raspberrypi.com/products/compute-module-5/)
