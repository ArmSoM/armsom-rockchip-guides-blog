---
title: 'RK3506J 説明: 産業 HMI と接続機器'
description: RK3506Jは、ディスプレイ、機器の通信および制御ソフトウェアをコンパクトな組み込み端末に持ち込むことができます。
excerpt: RK3506Jは、ディスプレイ、機器の通信および制御ソフトウェアをコンパクトな組み込み端末に持ち込むことができます。
translation_key: rk3506j-chip-guide
slug: rk3506j-chip-guide
lang: ja
date: '2026-11-02'
author: ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506J
- RK3506B
- CM1
- Forge1
- Rockchip
- ArmSoM
image: /assets/rk3506/rk3506j.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![オリジナルイラスト — RK3506J](/assets/rk3506/rk3506j.webp)

RK3506Jは、ディスプレイ、機器の通信および制御ソフトウェアをコンパクトな組み込み端末に持ち込むことができます。 ArmSoM CM1は、カスタム製品用のモジュールルートを提供しています。Forge1は、ディスプレイ、プロトコル、アプリケーションを評価するための完全な開発ボードを提供します。 CPU の頻度だけよりデータの流れそしてインターフェイス条件を始めて下さい。

## ブロックが作業を分割する方法 {#how-the-blocks-divide-the-work}

| ブロック | 公共文書化能力 | エンジニアリングの役割 |
|---|---|---|
| CPU | 3つのCortex-A7中心;ArmSoMはまたCortex-M0を示します | Linux アプリケーションとシステム管理; M0 割り当ては BSP サポートに依存します |
| グラフィック | 2Dエンジンとディスプレイプロセッサ | 構成、スケーリングおよび回転 |
| メモリ | RK3506B/J:16ビットDDR2/DDR3/DDR3L | 設置容量は板によって決まります |
| ネットワーキング | RMII インターフェイス 2 | 外部PHYとボード接続が必要です |
| 接続性 | USB2.0 OTG、UART、SPI、I2C、CAN、PWM | ディスプレイ、センサー、機器 |
| 拡張機能 | DSMC、FLEXBUSおよびマトリックスIO | 複数回、タイミング、ドライバーをチェック |

3つのCortex-A7コアとCortex-M0は4つの同等のLinuxコアではありません。 グラフィックエンジンは汎用3D GPUではなく、2D加速です。 正式な製品ページではNPUのスループットがないので、このプラットフォームは大きな言語モデルの推論板として宣伝されるべきではありません。

## 5つのプロダクト指示 {#five-product-directions}

### 産業接触 HMI {#industrial-touch-hmi}

ステータス、設定、トレンド、アラームを1つのパネルにまとめます。 LVGLなどの軽量UIでタッチ応答を検証し、実際の機器プロトコルを接続します。 解像度、リフレッシュレート、フォント、イメージアセットはメモリとレイテンシに影響します。 静的なデモに依存するのではなく、実際のワークロードでアニメーションをテストします。

### 機器プロトコルゲートウェイ {#equipment-protocol-gateway}

シリアルまたは CAN データを収集し、ネットワーク上に構造化されたレコードを転送します。 分離された取得、検証、バッファリング、レポート。再接続と重複処理。 デュアルファストイーサネットは評価に役立ちますが、フルレート転送、プロトコル認証、ハードリアルタイムパフォーマンスを確立しません。

### 家電製品および建物制御 {#appliance-and-building-controls}

温度、照明、ファン、ローカルのやり取りを管理します。 NANDの耐久性および力の損失の回復のための必須制御はオフラインそして記述を保ちます。 リレー、アナログ入力、フィールド電圧は、GPIO配線ではなく外部回路を必要とします。

### 生産データ端末 {#production-data-terminal}

ローカル表示および周期的なアップロードのための記録の出力計算、作動状態および警報。 データベースを選ぶ前にサンプリングレート、タイムスタンプ、オフライン保持およびストレージの予算を定義します。 完成したArmSoMの顧客展開ではなく、アプリケーション提案です。

### 音声と音声のやり取り {#voice-and-audio-interaction}

Rockchipは、オーディオADC、DSM、SAI、PDMをリストします。 マイクロフォン配列、echo 処理、音声アルゴリズム、オーディオコンポーネントは統合を必要としています。 利用可能なインターフェイスは、既製のオフラインの音声認識を確立しません。

## Forge1の評価からCM1の統合まで {#from-forge1-evaluation-to-cm1-integration}

インターフェイス、UI、通信を検証するために Forge1 を使用します。 寸法、コネクタ、電源が変更される必要がある場合は、CM1とカスタムキャリアを検討してください。 RK3506J を共有すると、デバイスツリー、ストレージレイアウト、ディスプレイ、電源の設定が変更できないため、レビューが必要になる。

## 時計と異種間境界 {#clock-and-variant-boundaries}

公開ボードの周波数は異なります。 CM1 または Forge1 の固定最高時計を約束します。 配信されたイメージの頻度テーブル、動作モードおよび温度条件を使用して下さい。 同行PDFは、RK3506B V1.0**で、RK3506Jの電気仕様ではありません。

## 関連記事・公式リソース {#related-articles-and-official-resources}

- [ArmSoM CM1: 産業用端末用RK3506Jモジュール](/ja/articles/cm1-rk3506j-industrial-module/)
- [ArmSoM Forge1:産業ゲートウェイ、HMI、データ取得](/ja/articles/forge1-industrial-hmi-gateway/)
- [RK3506Bデータシート V1.0:ダウンロード、アーキテクチャ、ピン、電気設計](/ja/articles/rk3506b-datasheet-v10/)
- [RockchipRK3506](https://www.rock-chips.com/a/cn/product/RK35xilie/2025/1208/2125.html)
- [ArmSoM CM1](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://docs.armsom.org/armsom-forge1)
- [ArmSoM](https://www.armsom.org/)
