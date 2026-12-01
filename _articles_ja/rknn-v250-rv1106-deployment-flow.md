---
title: 'RV1103/RV1106 RKNN クイックスタート 1: デプロイフロー、プラットフォーム、リポジトリ'
description: 'RV1103/RV1106 RKNN クイックスタート 1: デプロイフロー、プラットフォーム、リポジトリー・RKNN2 V2.5.0'
excerpt: 'RV1103/RV1106 RKNN クイックスタート 1: デプロイフロー、プラットフォーム、リポジトリ'
translation_key: rknn-v250-rv1106-deployment-flow
slug: rknn-v250-rv1106-deployment-flow
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- RV1103
- RV1106
- 最小限のランタイム
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RKNN2 V2.5.0 RV1103/RV1103B/RV1106/RV1106Bのクイックスタートのためのプラットホームの参照、一致板SDK、RKNPU2のドライバーおよびlibrknnmrt.soを使用して。 対応するArmSoMボードが確認されていません。 ソースLinux 5.10.160ログと推論出力は、ArmSoMのハードウェアテストではなく、例です。 実際のボードBSPに対して、電源、接続、ドライバーを確認します。

出典: 現地の中国と英語V2.5.0 PDF 中国語は中国語のテキストと数字を使用しています。英語、ロシア語、ドイツ語は英語のソースを使用します。 技術的な章、コマンド、テーブルはすべて保持されます。PDF行ラップとディレクトリツリーのインデントは復元されます。 サンプルログの古いドライバは推奨バージョンではありません。 下記のソースの推奨事項を参照してください。 未導入のダウンロードと、実際のSDKに対するピップのインストールをチェックします。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

**RV1103/RV1106 RKNN クイックスタート 1: 展開フロー, プラットフォームとリポジトリ**

[RV1103/RV1106 RKNN クイックスタート 2: ハードウェア接続とデバイスチェック](/ja/articles/rknn-v250-rv1106-hardware/)

[RV1103/RV1106 RKNN クイックスタート 3:ホスト環境とミニランタイム](/ja/articles/rknn-v250-rv1106-host-runtime/)

[RV1103/RV1106 RKNN クイックスタート 4:YOLOv5変換、Python、C 展開](/ja/articles/rknn-v250-rv1106-yolov5/)

[RV1103/RV1106 RKNN クイックスタート 5: Docker, 初回実行の問題と参照](/ja/articles/rknn-v250-rv1106-docker-faq/)

{% raw %}

## 1. . はじめに {#1-before-you-begin}

このガイドでは、ハードウェア接続、環境チェック、モデル変換、オンボードデバッグ、C/C++展開など、RV1103/RV1103B/RV1106/RV1106Bで最初のRKNN SDKが実行されるのを最短パスで提供します。

注:開発フローの完成、モデル変換、定量化、環境インストール、および系統的なトラブルシューティングについては、RKNN2_SDK_Development_Guideを参照してください。 RKNN-Toolkit2 Python API は、RKNN2_Toolkit_Python_API_Reference を参照します。 RKNN-Toolkit- Lite2 Python API では、RKNN2_Toolkit_Lite_Python_API_Reference を参照してください。 基板側C APIとRKNPU2ミニランタイム(librknnmrt.so)関連インターフェースについては、RKNN2_Runtime_C_API_Referenceを参照してください。

### 1.1 ガイドの目的 {#11-goals-of-this-guide}

このガイドを補完した後、次のことができます。

1. 開発ホストと開発ボードが正しく接続されていることを確認してください。

2. RKNN-Toolkit2開発環境をインストールして検証します。

3. ボード側のRKNPU2ミニランタイム(librknnmrt.so)とrknn_serverをチェックまたは更新してください。

4. RKNN Model のモデルを YOLOv5 のモデルをダウンロードし、それを RKNN モデルに変換します。

5. RKNN Pythonデモを使用して、オンボードの推論を完了します。

6. ボード上でRKNN Cデモをコンパイルして実行し、出力を確認します。

### 1.2 RKNN SDK の展開フローを理解する {#12-understand-the-rknn-sdk-deployment-flow}

RV1103/RV1103B/RV1106/RV1106B で最初に実行されるのは、主に開発ボード上のコンピュータおよびランタイム環境の開発ツールを含みます。

| コンポーネント | 所在地:東京都 | 説明 |
| --- | --- | --- |
| RKNN-ツールキット2 | コンピュータ | ONNXモデルなどのオリジナルモデルをRKNNモデルに変換し、オンボードデバッグをサポート |
| RKNNモデル動物園 | コンピュータ | モデル変換例、Pythonデモ、C/C++デモを提供 |
| rknn_server | 開発ボード | USBを介してコンピュータによって送信されたオンボードの推論リクエストを処理する |
| RKNPU2ミニランタイム(librknnmrt.so) | 開発ボード | RKNNモデルをロードし、NPUを呼び出して、推論を実行 |

RKNPU2ミニランタイムとRKNPU2ランタイムの違いは次のとおりです。

| アイテム | RKNPU2ミニランタイム | RKNPU2のランタイム |
| --- | --- | --- |
| Runtime ライブラリ | librknnmrt.so | librknnrt.so |
| ポジション | RV1103/RV1103B/RV1106/RV1106Bのような資源禁忌のプラットホームのための合理化されたランタイム | 標準 RKNPU2 の操業時間 |
| ガイドへの適用可能性 | 対応可能。 後日、このガイドでは、ボード側のランタイムリファレンスはlibrknnmrt.soを参照しています。 | ガイドの一例に該当しない librknnmrt.soをlibrknnrt.soと交換しないでください。 |

注:このガイドの残りの部分では、RKNPU2ミニランタイムは、ボード側のlibrknnmrt.soに特に言及します。 このセクションを除き、2つのランタイムのバリアントを区別するこのガイドは、ボード側のランタイムライブラリの「RKNPU2ランタイム」の一般的な用語を使用しないため、librknnrt.soとの混乱を避けるためです。

推奨される最初の実行パスは次のとおりです。

1. 開発ボードを接続し、それがadb装置で見ることができることを確認します。

2. RKNN-Toolkit2をインストールし、インポートチェックを完了します。

3. RKNPU2ドライバ、ミニランタイム、rknn_serverをチェックしてください。

4. YOLOv5 の例のモデルをダウンロードして、それを RKNN 形式に変換します。

5. RKNN Python Demo を最初に実行して、モデル変換とオンボードデバッグパスを確認します。

6. コンパイル、プッシュ、RKNN C Demo を実行して、ボード側のデプロイ検証を完了します。

### 1.3 サポートされているプラットフォームとバージョンの要件 {#13-supported-platforms-and-version-requirements}

下記のプラットフォームをサポートしています。

| プラットフォーム | サポート |
| --- | --- |
| RV1103 | サポートされています |
| RV1103B | サポートされています |
| RV1106 | サポートされています |
| RV1106B | サポートされています |

開発ホストの例は、Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04に基づいています。 python 3.8 は RKNN-Toolkit2 環境で推奨されます。

注意: RV1103/RV1106 で生成される RKNN モデルは、RV1103B/RV1106B と共有できません。 モデル変換中に実際の開発ボードに応じて正しいプラットフォームパラメータを選択します。

### 1.4 選択する 事例の種類 {#14-select-the-example-type}

今回紹介したガイドは、RKNN Model Zoo の YOLOv5 の例を初流に使用しています。

| 例 | 目的 | モデル 動物園のディレクトリ |
| --- | --- | --- |
| YOLOv5 Python デモ | 型式変換とオンボードの推論検証 | 例/yolov5/python |
| YOLOv5 C デモ | C/C++ コンパイルと基板側展開検証 | 例/yolov5/cpp |

PythonデモとCデモは、同じYOLOv5 ONNXモデルと同一のRKNNモデルを使用しており、このモデルは一度ダウンロードして変換する必要があります。

### 1.5 SDKおよび関連するリポジトリの取得 {#15-obtain-the-sdk-and-related-repositories}

RKNN関連のリポジトリ専用のディレクトリを作成することを推奨します。 例えば、プロジェクト名とRKNN-Toolkit2とRKNNモデルのZooをこのディレクトリに作成するフォルダを作成します。

```text
# Create the Projects folder
mkdir Projects

# Switch to this directory
cd Projects

# Download the RKNN-Toolkit2 repository
git clone https://github.com/airockchip/rknn-toolkit2.git --depth 1

# Download the RKNN Model Zoo repository
git clone https://github.com/airockchip/rknn_model_zoo.git --depth 1
```

Note: --depth 1 は、最新のコミットのみがクローン化されることを意味します。 git clone が失敗した場合は、GitHub から直接圧縮されたパッケージをダウンロードし、このディレクトリに抽出することもできます。

次の例で用いられるデフォルトディレクトリ構造は次のとおりです。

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
