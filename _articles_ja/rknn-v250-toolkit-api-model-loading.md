---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — Caffe、TensorFlow、ONNX、PyTorch を読み込みます
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-toolkit-api-model-loading
slug: rknn-v250-toolkit-api-model-loading
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- ツールキット
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — Caffe、TensorFlow、ONNX、PyTorchをロードする | 完全なパラメーター、例、プラットフォームの制約
excerpt: RKNN-Toolkit2 Python API V2.5.0 — Caffe、TensorFlow、ONNX、PyTorchをロードする | 完全なパラメーター、例、プラットフォームの制約
permalink: /ja/articles/rknn-v250-toolkit-api-model-loading/
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## プラットフォームスコープとソース {#platform-scope-and-source}

この記事はRKNN V2.5.0ベンダーPDFに従います。 ソースにリストされているチップとインターフェイスのみスコープです。 ArmSoM ボードでは、まず SoC、NPU ドライバー、Toolkit/Runtime、SDK/BSP、カーネルバージョンを確認してください。 ArmSoM ハードウェア検証は行いません。 ソース例と測定は、ArmSoM のテスト結果ではありません。

## シリーズナビゲーション {#series-navigation}

- [要求とオブジェクトのライフサイクル](/ja/articles/rknn-v250-toolkit-api-requirements-lifecycle/)
- [モデル構成と定量化パラメータ](/ja/articles/rknn-v250-toolkit-api-configuration/)
- [カフェ・テナーフロー・ONNX・PyTorch](/ja/articles/rknn-v250-toolkit-api-model-loading/)
- [ビルド、ハイブリッド定量化、エクスポート](/ja/articles/rknn-v250-toolkit-api-build-quantize-export/)
- [運転時間、オペレーター登録および推論](/ja/articles/rknn-v250-toolkit-api-runtime-inference/)
- [Accuracy, performance, Memory, device query](/ja/articles/rknn-v250-toolkit-api-evaluation-query/) の仕様は、
- [C++展開例の生成、構築、実行](/ja/articles/rknn-v250-toolkit-api-cpp-codegen/)

{% raw %}

<!-- source EN p12 unit 47 -->

## 4 モデルローディングAPI {#4-model-loading-apis}

<!-- source EN p12 unit 48 -->

RKNN-Toolkit2は現在、Caffe、TensorFlow、TensorFlow Lite、ONNX、DarkNet、PyTorchのロード非RKNNモデルをサポートしています。 モデルをロードするときに異なる呼び出しインターフェイスがあります。 ローディングインターフェイスは、以下に記載されています。

<!-- source EN p12 unit 49 -->

### 4.1 カフェモデルの読み込み {#41-loading-caffe-model}

<!-- source EN p12 unit 50 -->

| API | load_caffe |
| --- | --- |
| 説明 | ロードカフェモデル。(ARM64で使用不可) |
| パラメータ | モデル:カフェモデル構造ファイルのパス(".prototxt"と同梱)。 |
| パラメータ | blobs: Caffeモデルバイナリデータファイル(.caffemodel で十分)のパス。 |
| パラメータ | input_name:カフェモデルに複数の入力がある場合、このパラメータで入力層名の順序を指定できます。例えば、['input1','input2','input3'] など、名前はモデルの入力名と一致する必要があることに注意します。デフォルト値は None です。つまり、シーケンスは Caffe モデルファイル(.prototxt のファイル)によって自動的に与えられることを意味します。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source EN p12 unit 51 -->

サンプルコードは以下の通りです。

<!-- source EN p12 unit 52 -->

```python
# Load the mobilenet_v2 Caffe model in the current path
ret = rknn.load_caffe(model='./mobilenet_v2.prototxt',
                     blobs='./mobilenet_v2.caffemodel')
```

<!-- source EN p12 unit 53 -->

### 4.2 ロードテノールフローモデル {#42-loading-tensorflow-model}

<!-- source EN p12 unit 54 -->

| API | load_tensorflow |
| --- | --- |
| 説明 | ロードテノールフローモデル。(ARM64では使用不可) |
| パラメータ | tf_pb:TensorFlowモデルファイルのパス(.pb で指定) |
| パラメータ | 入力:モデルの入力ノード(演算子名)、複数のノードで入力するようになりました。 入力ノードの文字列はリストにすべて配置されます。 |
| パラメータ | input_size_list:入力ノードの形状、すべての入力形状はリストに配置されます。 ssd_mobilenet_v1モデルの一例として、input_size_listパラメータは[[[1,300,300,3]]]に設定する必要があります。 |
| パラメータ | 出力:モデルの出力ノード(操作名)、複数のノードで出力できるようになりました。 出力ノードはリストにすべて配置されます。 |
| パラメータ | input_is_nchw:モデルの入力レイアウトが既にNCHWであるかどうか。 デフォルト値は False で、デフォルトの入力レイアウトは NHWC です。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source EN p13 unit 56 -->

サンプルコードは以下の通りです。

<!-- source EN p13 unit 57 -->

```python
# Load ssd_mobilenet_v1_coco_2017_11_17 TF model in the current path
ret = rknn.load_tensorflow(tf_pb='./ssd_mobilenet_v1_coco_2017_11_17.pb',
                         inputs=['Preprocessor/sub'],
                         outputs=['concat', 'concat_1'],
                         input_size_list=[[300, 300, 3]])
```

<!-- source EN p13 unit 58 -->

### 4.3 ロードテノールフローライトモデル {#43-loading-tensorflow-lite-model}

<!-- source EN p13 unit 59 -->

| API | load_tflite |
| --- | --- |
| 説明 | ロードテナーフローライトモデル。(ARM64では使用不可) |
| パラメータ | モデル:TensorFlow Liteモデルファイルのパス(.tfliteと同梱) |
| パラメータ | input_is_nchw:モデルの入力レイアウトが既にNCHWであるかどうか。 デフォルト値は False で、デフォルト入力レイアウトは NHWC です。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source EN p13 unit 60 -->

サンプルコードは以下の通りです。

<!-- source EN p13 unit 61 -->

```python
# Load the mobilenet_v1 TF-Lite model in the current path
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

<!-- source EN p13 unit 62 -->

### 4.4 ONNXモデルの読み込み {#44-loading-onnx-model}

<!-- source EN p13 unit 63 -->

| API | load_onnx |
| --- | --- |
| 説明 | ONNXモデルをロードします。 |
| パラメータ | モデル: ONNX のモデルファイル (.onnx で拡張子が付けられます) のパス。 |
| パラメータ | 入力:モデルの入力ノード(演算子名)、複数のノードで入力するようになりました。 入力ノードの文字列はリストにすべて配置されます。 デフォルト値は None で、モデルから取得します。 |
| パラメータ | input_size_list:入力ノードの形状、すべての入力形状はリストに配置されます。 入力が設定されている場合、input_size_listも設定する必要があります。 不燃性はなしです。 |
| パラメータ | input_initial_val:モデル入力の初期値を設定し、フォーマットはndarrayリストです。 デフォルト値は None です。 主に一定の入力を固定するために使用しました。 定数として修正する必要はありません入力のために、それは[なし、np.array([1])]のようなNoneに設定することができます。 |
| パラメータ | 出力:モデルの出力ノード(操作名)、複数のノードで出力できるようになりました。 出力ノードはリストにすべて配置されます。 デフォルト値は None で、モデルから取得します。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source EN p14 unit 65 -->

サンプルコードは以下の通りです。

<!-- source EN p14 unit 66 -->

```python
# Load the arcface onnx model in the current path
ret = rknn.load_onnx(model='./arcface.onnx')
```

<!-- source EN p14 unit 67 -->

### 4.5 ダークネットモデルの読み込み {#45-loading-darknet-model}

<!-- source EN p14 unit 68 -->

| API | load_darknet |
| --- | --- |
| 説明 | DarkNetモデルをロードします。 (ARM64では使用できません) |
| パラメータ | モデル: DarkNet モデル構造ファイルのパス(.cfg で指定) |
| パラメータ | 重量: 体重ファイルのパス(.weight で十分) |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source EN p14 unit 69 -->

サンプルコードは以下の通りです。

<!-- source EN p14 unit 70 -->

```python
# Load the yolov3-tiny DarkNet model in the current path
ret = rknn.load_darknet(model='./yolov3-tiny.cfg',
                       weight= './yolov3.weights')
```

<!-- source EN p14 unit 71 -->

### 4.6 積込み用PyTorchモデル {#46-loading-pytorch-model}

<!-- source EN p14 unit 72 -->

| API | load_pytorch |
| --- | --- |
| 説明 | ロードPyTorchモデル。 Quantization Aware Training (QAT) のモデルをサポートしているが、アップデートトーチバージョンを '1.9.0' 以上必要。 |
| パラメータ | モデル: PyTorchモデル構造ファイルのパス(".pt" で拡張子)、および、モデルをトーチスクリプト形式で必要とします。 |
| パラメータ | input_size_list:入力ノードの形状、すべての入力形状はリストに配置されます。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source EN p14 unit 73 -->

サンプルコードは以下の通りです。

<!-- source EN p14 unit 74 -->

```python
# Load the PyTorch model resnet18 in the current path
ret = rknn.load_pytorch(model='./resnet18.pt',
                       input_size_list=[[1,3,224,224]])
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

編集ノート: 例ログはSDK 1.5.2をまだ表示し、V2.5.0測定ではなく、履歴例のままにします。 Ubuntu20.04 の Python セルは異なる (中国語 3.8/3.9; 英語 3.8/3.8 も Debian11 と異なる)。 ARM64 セクションは、Debian x64 をラベル付けします。 ソース値を保持します。実際のインストールパッケージを確認します。 V2.5.0 は C++ のコーデンの章を加え、量子化とメモリ戦略を改良します。 古いパラメーターは新しいソースを置き換えていません。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
