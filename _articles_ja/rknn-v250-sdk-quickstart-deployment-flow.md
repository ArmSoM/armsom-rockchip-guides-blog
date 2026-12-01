---
title: 'RKNN2 V2.5.0 クイックスタート 1: デプロイフロー、プラットフォーム、SDKリポジトリ'
description: RKNN2 V2.5.0 クイックスタート1:展開フロー、プラットフォーム、SDKリポジトリー・RKNN2 V2.5.0
excerpt: 'RKNN2 V2.5.0 クイックスタート 1: デプロイフロー、プラットフォーム、SDKリポジトリ'
translation_key: rknn-v250-sdk-quickstart-deployment-flow
slug: rknn-v250-sdk-quickstart-deployment-flow
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- RK3588
- RK3576
- V2.5.0
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

規模:RKNN2 V2.5.0プラットフォーム参照カバーRK3562、RK3566/3568/3576/3588シリーズおよびRV1126B。 同じ SoC を持つ ArmSoM ボードは、BSP、NPU ドライバーとランタイムのマッチングが必要です。Rockchip EVB パワー、USB またはファームウェアの前提を直接コピーしないでください。 ホストおよびドライバーの条件は次リストされています。 ArmSoM ハードウェア検証は行いません。

中国語と英語のV2.5.0ソースから適応し、セクション番号を保持します。 中国語は中国語の数字を使用しています。英語、ロシア語、ドイツ語は英語のソース図を使用します。 PDF ラップ、テーブルの継続、コードのインデントが復元されます。 出力例はArmSoMテストではありません。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

**RKNN2 V2.5.0 クイックスタート 1: デプロイフロー, プラットフォームとSDKリポジトリ**

[RKNN2 V2.5.0 クイックスタート 2: ハードウェア接続と ADB チェック](/ja/articles/rknn-v250-sdk-quickstart-hardware/)

[RKNN2 V2.5.0 クイックスタート 3: Toolkit, Android/Linux Runtime and compilers](/ja/articles/rknn-v250-sdk-quickstart-environment/)

[RKNN2 V2.5.0 クイックスタート 4: MobileNet 変換と展開](/ja/articles/rknn-v250-sdk-quickstart-mobilenet/)

[RKNN2 V2.5.0 クイックスタート 5:YOLOv5 検出と精度評価](/ja/articles/rknn-v250-sdk-quickstart-yolov5/)

[RKNN2 V2.5.0 クイックスタート 6: Docker, スタートアップの問題と参照](/ja/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

## 1. . 開始前 {#1-before-you-start}

最短パスでRKNN2 SDKの初回起動、ハードウェア接続、環境準備、モデル変換、オンボードデバッグ、ボードデプロイなど、お客様を歩くことができます。 変換原理、量子化設定、完全なAPIリファレンス、系統的なトラブルシューティングは、このガイドのスコープを超えています。 対応する書類は必ずご参照下さい。

※開発ワークフローの完全化、ツールキットインターフェースの説明、精度/性能/メモリー解析などについては、RKNN2 SDK開発ガイドをご覧ください。 サポートされているハードウェア、オペレーティングシステム、バージョン範囲はSDKリリースパッケージの対象となります。 このページは、最初の実行に必要な情報をリストに表示するだけです。

### 1.1 ガイドの目的 {#11-guide-objectives}

このガイドを補完した後、次のことができます。

1. ホストコンピューター、開発ボード、およびRKNPU2ランタイム環境が利用可能であることを確認し、

2. ONNXモデルを変換するためにRKNN-Toolkit2を使う。

3. ボード上のデバッグで、Pythonデモを実行します。

4. Cデモをコンパイルし、ボード上で実行します。

5. 必要に応じて、完全な開発、APIリファレンス、またはトラブルシューティングの文書に移動します。

### 1.2 ソフトウェアフレームワークおよびキーコンポーネント {#12-software-framework-and-key-components}

RKNN2 SDK開発ワークフローは、主にPC側開発キットと開発ボードのランタイム環境の2つの部品で構成されています。

PC 側開発キット: RKNN-Toolkit2 を使用して、ONNX、PyTorch、TensorFlow などのディープラーニングフレームワークで訓練されたモデルを RKNN 形式に変換し、オンボードのデバッグを介して開発ボード上のモデルを確認することができます。 RKNN Model Zoo では、モデル変換や展開例をモデル化しています。

開発ボードのランタイム環境:モデル変換後、開発ボード上でRKNPU2ランタイムを使用してRKNNモデルをロードおよび実行できます。

重要なコンポーネントは以下の通りです。

| コンポーネント | ランニングロケーション | 説明 |
| --- | --- | --- |
| RKNN-ツールキット2 | PC側 | モデル変換、量子化、オンボードデバッグなどのコア機能のPythonツールキット |
| RKNN サーバー (rknn_server) | ボード側 | PCから送信されたコマンドとデータを受信するバックグラウンドプロキシサービス、対応するボード側のランタイムインターフェイスを呼び出して実行し、結果をPCに返します |
| RKNPU2の操業時間(librknnrt.so) | ボード側 | RKNNモデルをロードし、NPU上でRKNNモデルの推論を実行 |
| RKNNモデル動物園 | PC側/基板側 | YOLOv5、YOLOv8、MobileNetなどの共通モデル用のコンバージョンスクリプトやPython/C++例コードを提供 |

### 1.3 事例を選択 {#13-select-the-example}

このガイドでは、最初のワークフロー全体で次の2つの例を使用します。

| 例 | 目的 | モデル ズームディレクトリ |
| --- | --- | --- |
| モバイルネット | 画像分類例 | 事例・モバイルネット |
| YOLOv5の特長 | オブジェクト検出例 | ヨロフ5 |

各モデルの例では、サンプルコードのPythonとC/C++バージョンの両方を提供します。 便利なためには、RKNN Python DemoとRKNN C Demoというドキュメントの残りの部分を呼ぶ。 異なるデモは、使用状況によって異なる場合があります。 各ディレクトリのREADME.md の手順に従ってください。

### 1.4 サポートされているプラットフォームとバージョンの要件 {#14-supported-platforms-and-version-requirements}

サポートされているプラットフォームは以下の通りです。

| カテゴリ | 説明 |
| --- | --- |
| ハードウェアプラットフォーム | RK3562、RK3566シリーズ、RK3568シリーズ、RK3576シリーズ、RK3588シリーズ、RV1126B |
| ホストコンピュータ | Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04 |
| Pythonのバージョン | 3.8 (推奨) |
| RKNPU2ドライババージョン | >= 0.9.8 推奨 |

注: rknn_server、ランタイムライブラリ(librknnrt.so)、RKNN-Toolkit2のバージョンが一貫していることを確認してください。 最新版をインストールすることをお勧めします。 動的入力寸法で RKNN モデルを使用する場合、rknn_server と Runtime ライブラリのバージョンは >= 1.5.0 でなければなりません。

### 1.5 SDK および Companion リポジトリの取得 {#15-obtain-the-sdk-and-companion-repositories}

RKNNリポジトリを格納する新しいディレクトリを作成することを推奨します。 例えば、プロジェクト名を挙げたフォルダを作成し、そのディレクトリにRKNN-Toolkit2とRKNNモデルのZooリポジトリを配置します。 以下を参照してください。

```text
# Create the 'Projects' folder
mkdir Projects

# Switch to this directory
cd Projects

# Download the RKNN-Toolkit2 repository
git clone https://github.com/airockchip/rknn-toolkit2.git --depth 1

# Download the RKNN Model Zoo repository
git clone https://github.com/airockchip/rknn_model_zoo.git --depth 1

# Notice:
# 1. Parameter --depth 1 means to clone only the latest commit
# 2. If the 'git clone' command fails, you can also download the compressed file directly from GitHub and unzip it locally in this directory.
```

次の例で用いられるデフォルトディレクトリ構造:

```text
Projects
├── rknn-toolkit2
│   ├── doc
│   ├── rknn-toolkit2
│   │   ├── packages
│   │   ├── docker
│   │   └── ...
│   ├── rknpu2
│   │   ├── runtime
│   │   └── ...
│   └── ...
└── rknn_model_zoo
    ├── datasets
    ├── examples
    └── ...
```

{% endraw %}
