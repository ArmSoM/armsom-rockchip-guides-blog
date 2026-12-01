---
title: RKNN Toolkit Lite2 V2.5.0、パート1:インストール、ResNet18、および返還の慣行
description: RKNN Toolkit Lite2 V2.5.0、パート1:インストール、ResNet18、および返還の慣行 · RKNN2 V2.5.0
excerpt: RKNN Toolkit Lite2 V2.5.0、パート1:インストール、ResNet18、および返還の慣行
translation_key: rknn-v250-lite-api-installation
slug: rknn-v250-lite-api-installation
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

RKNN Toolkit Lite2 V2.5.0、Debian 10/11/12 aarch64、SoCs のプラットフォームリファレンス ArmSoM ボードでは、SoC、アーキテクチャ、Python ホイール、BSP NPU ドライバー、ランタイムの互換性を検証します。 ハードウェアテストは行いません。 ソース暗号化セクションでは、Lite2 インストールテーブルよりも多くのプラットフォームをリストします。どちらも、推論による Lite2 デバイスサポートを拡張することなく保持されます。

中国語と英語のV2.5.0ソースから適応し、セクション番号を保持します。 中国語は中国語の数字を使用しています。英語、ロシア語、ドイツ語は英語のソース図を使用します。 PDF ラップ、テーブルの継続、コードのインデントが復元されます。 出力例はArmSoMテストではありません。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

**RKNN Toolkit Lite2 V2.5.0、パート1:インストール、ResNet18、および返還条約**

[RKNN Toolkit Lite2 V2.5.0, パート2: ライフサイクル, 入力レイアウトと出力再利用](/ja/articles/rknn-v250-lite-api-programming-model/)

[RKNN Toolkit Lite2 V2.5.0, パート3:モデルの読み込み, 暗号化とランタイムの初期化](/ja/articles/rknn-v250-lite-api-loading-runtime/)

[RKNN Toolkit Lite2 V2.5.0, パート4: 推論, デバイスとバージョンのクエリ API](/ja/articles/rknn-v250-lite-api-inference-queries/)

[RKNN Toolkit Lite2 V2.5.0, パート5: エラーチェック, コアマスクとロギング](/ja/articles/rknn-v250-lite-api-errors/)

{% raw %}

## 1. . API リファレンスの概要 {#1-api-reference-overview}

このマニュアルでは、RKNN Toolkit Lite2のPython APIについて説明します。 RKNNLiteオブジェクトに焦点を合わせ、環境要件、モデルロード、ランタイム初期化、モデルの推論、SDKバージョンクエリ、およびサポートプラットフォームクエリをカバーします。

RKNN Toolkit Lite2 は、Rockchip NPU プラットフォームで RKNN モデルをデプロイするために使用されます。 RKNN Toolkit2 でモデル変換を行い、このマニュアルのスコープ外です。

### 1.1 適当な版およびプラットホーム {#11-applicable-version-and-platforms}

RKNN Toolkit Lite2 V2.5.0 に対応したドキュメントです。

現在サポートしている範囲は次のとおりです。

| アイテム | 対応範囲 |
| --- | --- |
| RKNN Toolkit Lite2バージョン | V2.5.0 |
| ハードウェアプラットフォーム | RK3562、RK3566シリーズ、RK3568シリーズ、RK3576シリーズ、RK3588シリーズ |
| オペレーティング システム | Debian 10 / 11 / 12 (aarch64) |
| フィードバック | 3.8 / 3.9 / 3.10 / 3.11 / 3.12 |
| Python の依存関係 | numpy, ruamel.yaml, プシチル |

### 1.2 設置および環境の組み立て {#12-installation-and-environment-setup}

RKNN Toolkit Lite2は、pip3インストールでインストールできます。

python3 または pip3 がインストールされていない場合は、まず必要なベースパッケージをインストールします。

```text
sudo apt-get update
sudo apt-get install -y python3 python3-dev python3-pip gcc
```

依存モジュールはインストール中にソースコードをコンパイルする必要があるため、python3-devとgccはビルドの失敗を避けるために一緒にインストールされます。

たとえば opencv-python と numpy も使う:

```text
sudo apt-get install -y python3-opencv
sudo apt-get install -y python3-numpy
```

注:

1. RKNN Toolkit Lite2自体はopencv-pythonに依存しませんが、例では画像を処理するために使用されます。

2. pip3 で直接numpyをインストールすると、Debian 10ファームウェアに失敗する可能性があります。 上記システムパッケージのインストール方法を推奨します。

各RKNN Toolkit Lite2プラットフォームのインストールパッケージはSDKパッケージディレクトリにあります。 このディレクトリを入力し、Pythonバージョンに対応したWheelをインストールします。

```text
# Python 3.8
pip3 install rknn_toolkit_lite2-2.x.0-cp38-cp38-linux_aarch64.whl

# Python 3.9
pip3 install rknn_toolkit_lite2-2.x.0-cp39-cp39-linux_aarch64.whl

# Python 3.10
pip3 install rknn_toolkit_lite2-2.x.0-cp310-cp310-linux_aarch64.whl

# Python 3.11
pip3 install rknn_toolkit_lite2-2.x.0-cp311-cp311-linux_aarch64.whl

# Python 3.12
pip3 install rknn_toolkit_lite2-2.x.0-cp312-cp312-linux_aarch64.whl
```

### 1.3 基本的な使用法の流れ {#13-basic-usage-flow}

RKNN Toolkit Lite2 を使用する前に、RKNN Toolkit2 を使用して、ディープラーニングフレームワークから RKNN モデルにエクスポートされたモデルを変換します。

基本的な使用法の流れはあります:

```text
Create RKNNLite object
    ↓
load_rknn()
    ↓
init_runtime()
    ↓
Prepare and preprocess input data
    ↓
inference()
    ↓
Post-process inference results
    ↓
release()
```

どこ:

RKNNLite() は RKNN Toolkit Lite2 の Python オブジェクトを作成します。

load_rknn() は RKNN モデルを読み込む;

init_runtime() はランタイム環境を初期化します。

inference() はモデルの推論を実行します。

release() は、使用後 RKNNLite オブジェクトリソースを解放します。

inference() を呼び出す前に、入力データを準備してプリプロセスし、実際の入力情報に従って data_format やその他のパラメータを設定します。 推論後、出力は、通常、後処理を要求し、上層のアプリケーション機能を完了します。

### 1.4 導入事例 {#14-example-program}

SDK は、例のディレクトリに resnet18 の例を出力します。 たとえば、ResNet18モデルを読み込んで、推論を実行し、テストイメージのTop-5分類結果を出力します。

次のように実行します。

1. RKNN Toolkit Lite2 をインストールした開発ボードを用意します。

2. 開発ボードに例をコピーします。

3. 例/resnet18 ディレクトリを入力し、実行します。

```text
python3 test.py
```

参照の出力:

```text
-----TOP 5-----
[812]: 0.999442994594574
[404]: 0.0004096269840374589
[657]: 3.284541890025139e-05
[833]: 2.6112385967280716e-05
[895]: 1.8509887013351545e-05
```

### 1.5 API のリターン・コンベンション {#15-api-return-conventions}

現在の RKNNLite Python 実装によると、メイン API は、次の返しの慣行を使用します。

| API | ノーマルリターン | 失敗・特別リターン |
| --- | --- | --- |
| load_rknn() | 0 | -1 |
| list_devices() | (adb_devices、ntb_devices)、両方の項目はリストオブジェクトです | 別々の故障リターンが定義されていない |
| init_runtime() | 0 | パラメータのバリデーション、モデルのロード、ランタイムの作成、または初期化が失敗した場合-1を返します。 |
| 推論() | リスト; 各項目は出力のndarrayです。 get_frame_id=True の場合、返されたリストの最後にフレーム ID が付加されます。 | 返し なし 実行時間が初期化されていない場合、または入力を設定した場合、モデルを実行するか、出力の取得に失敗した場合 |
| get_sdk_version() | SDKバージョン情報文字列 | 返し なし 実行時間が初期化されていないか、クエリが失敗した場合 |
| list_support_target_platform() | プラットフォームクエリ機能で返される dict | 返し 指定されたRKNNモデルパスが存在しない場合、 None |
| リリース() | なし | なし |

ステータスコードを返す API の場合、 明示的に返り値を確認してください。 たとえば:

```text
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_AUTO)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
```

inference() では、get_sdk_version() と list_support_target_platform() は、前提条件が満たされていないとき、または内部操作が失敗したときに、返り値が無効な結果を処理するのを避けるために None かどうかもチェックします。

{% endraw %}
