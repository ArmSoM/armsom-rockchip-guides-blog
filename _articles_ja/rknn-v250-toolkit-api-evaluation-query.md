---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — 精度、パフォーマンス、メモリ、デバイスクエリ
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-toolkit-api-evaluation-query
slug: rknn-v250-toolkit-api-evaluation-query
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- ツールキット
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — 精度、パフォーマンス、メモリ、デバイスクエリ | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN-Toolkit2 Python API V2.5.0 — 精度、パフォーマンス、メモリ、デバイスクエリ | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-toolkit-api-evaluation-query/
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

<!-- source EN p23 unit 121 -->

## 8 精度、性能、およびメモリ評価 API {#8-accuracy-performance-and-memory-evaluation-apis}

<!-- source EN p23 unit 123 -->

### 8.1 量化の正確さの分析 {#81-quantization-accuracy-analysis}

<!-- source EN p23 unit 124 -->

このインターフェイスの機能は、量子化されたモデルと推論し、量的精度解析のために各レイヤーの出力を生成します。

<!-- source EN p23 unit 125 -->

| API | accuracy_analysis |
| --- | --- |
| 説明 | 量子化されたモデルとスナップショットを生成し、各レイヤーのダンプテンサーデータです。 両方のデータ型をスナップショットにダンプします。fp32 と量子は量的エラーを計算します。 注意: 1. このインターフェイスは、ビルドまたはhybrid_quantization_step2の後にのみ呼び出されます。 2. . 対象が None で元のモデルが定量化されたモデル(QAT モデル)の場合、呼び出しは失敗します。 3. . このインターフェイスで使われる量子化方法は、設定の整数と一致しています。 |
| パラメータ | 入力:画像のパスリスト(jpg/png/bmp/npy) |
| パラメータ | output_dir: 出力ディレクトリー、すべてのスナップショットデータがここに保存されます。 デフォルト値は './snapshot' です。 ターゲットが設定されていない場合、 次のコンテンツは、output_dir 以下で出力されます。 - ディレクトリシミュレータ: 量的モデル全体が完全に実行されると、各レイヤーの結果をシミュレータに保存します(出力はフロートに変換されています)。 - ディレクトリ黄金: フローティングポイントモデル全体が完全に実行されると、シミュレータ上の各レイヤーの結果を保存します。 - error_analysis.txt: マウスの間隔を録音します(entire_error と single_error) 各レイヤーは、シミュレータの各結果とシミュレータの同時進行とシミュレータの結果を保存します。 定量モデルの完全な計算中にシミュレータ上のフローティングポイントモデル。 異なるentire_error/single_errorは、各レイヤーの入力は、量子化モデルまたはフローティングポイントモデルから来ています。 詳細はerror_analysis.txtファイルを参照してください。 ターゲットが設定されている場合、より多くのコンテンツは「output_dir」で出力されます。 - ディレクトリランタイム: 量的モデル全体がNPUで完全に実行されると、各レイヤーの結果を保存します(出力はフロートに変換されています)。 - error_analysis.txt: 各レイヤーのコサイン距離(entire_error)をレコードし、クオンテッドモデルの完全な計算中にNPU上の各レイヤーを同時に結果します。 詳細はerror_analysis.txtファイルをご覧ください。 |
| パラメータ | 対象: ターゲットハードウェアプラットフォームは、rv1103'、rv1103b'、rv1106'、rv1106b'、rv1126b'、'rk3562'、'rk3566'、'rk3568'、'rk3576'、および'rk3588'をサポートしています。 デフォルト値は「なし」です。 ターゲットが設定されている場合は、NPUの各レイヤーの出力が取得され、精度を分析します。 |
| パラメータ | device_id: デバイス識別番号、複数のデバイスがPCに接続されている場合は、このパラメータは「list_devices」インターフェイスを呼び出すことで取得できる指定する必要があります。 デフォルト値は「なし」です。 |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source EN p23 unit 126 -->

サンプルコードは以下の通りです。

<!-- source EN p24 unit 127 -->

```python
# Accuracy analysis
ret = rknn.accuracy_analysis(inputs=['./dog_224x224.jpg'])
```

<!-- source EN p24 unit 128 -->

### 8.2 モデル性能を評価する {#82-evaluate-model-performance}

<!-- source EN p24 unit 129 -->

| API | eval_perf |
| --- | --- |
| 説明 | モデル性能を評価する。 モデルは、RV1103/RV1103B/RV1106/RV1106B/RV1126B/RK3562/RK3566/RK3568/RK3576/RK3588 に PC.If に接続される perf_debug を False にセットすれば、初期化のランタイム環境を経由して False に 性能情報は、モデルの実行時間のみを含むハードウェアから取得される「init_runtime」のインターフェースです。 perf_debugが真に設定されている場合、各レイヤーの実行時間も詳細にキャプチャされます。 |
| パラメータ | is_print: パフォーマンス情報を印刷するかどうか。デフォルト値は真です。 |
| パラメータ | fix_freq: ハードウェアの頻度を固定するかどうか。デフォルト値は真です。 |
| 戻り値 | perf_result:パフォーマンス情報(文字列)。 |

<!-- source EN p24 unit 130 -->

サンプルコードは以下の通りです。

<!-- source EN p24 unit 131 -->

```python
# Evaluate model performance
perf_detail = rknn.eval_perf()
```

<!-- source EN p24 unit 132 -->

### 8.3 記憶利用の評価 {#83-evaluating-memory-usage}

<!-- source EN p24 unit 133 -->

| API | eval_memory |
| --- | --- |
| 説明 | ハードウェアプラットフォーム上でモデルが実行されるとメモリ使用量を削減します。 モデルは、RV1103/RV1103B/RV1106/RV1106B/RV1126B/RK3562/RK3566/RK3568/RK3576/RK3588 PCに接続される。 |
| パラメータ | is_print: メモリ評価を印刷するかどうかは、正式な形式で結果を表示します。 デフォルト値は True です。 |
| 戻り値 | memory_detail:メモリ使用の詳細情報。 データ形式は辞書です。 以下に示すデータ: { 'weight_memory': 3698688、'internal_memory':1756160、'other_memory':484352、'total_memory': 5939200、 'weight_memory'は、モデル内の重量のメモリフットプリントを表しています。 - 'internal_memory'は、モデル内の内部のテンソルのメモリ使用量を表しています。 - 'other_memory'は、モデル内の他のテンソルのメモリ使用量を表します。 - 'total_memory'は、モデルのメモリフットプリント、つまり、 体重、内部のテンソルおよび他の記憶の合計。 |

<!-- source EN p24 unit 134 -->

サンプルコードは以下の通りです。

<!-- source EN p25 unit 135 -->

```python
# eval memory usage
memory_detail = rknn.eval_memory()
```

<!-- source EN p25 unit 136 -->

例ディレクトリの例/caffe/mobilenet_v2では、RK3588でモデルが実行される際のメモリ使用量は以下の通りに印刷されます。

<!-- source EN p25 unit 137 -->

```text
======================================================
           Memory Profile Info Dump
======================================================
NPU model memory detail(bytes):
    Weight Memory: 3.53 MiB
    Internal Tensor Memory: 1.67 MiB
    Other Memory: 473.00 KiB
    Total Memory: 5.66 MiB

INFO: When evaluating memory usage, we need consider
the size of model, current model size is: 4.09 MiB
======================================================
```

<!-- source EN p25 unit 138 -->

### 8.4 リストデバイス {#84-list-devices}

<!-- source EN p25 unit 139 -->

| API | list_devices |
| --- | --- |
| 説明 | リストは接続しました RV1103/RV1103B/RV1106/RV1106B/RV1126B/RK3562/RK3566/RK3568/RK3576/RK3588。 注意: ADBとNTBの2つのデバイス接続モードがあります。 複数のデバイスを接続する際にモードが同じであることを確認してください。 |
| パラメータ | なし。 |
| 戻り値 | adb_devicesリストとntb_devicesリストを返します。 PCに接続されていないデバイスがない場合、空のリストを2つ返します。 |

<!-- source EN p25 unit 140 -->

サンプルコードは以下の通りです。

<!-- source EN p25 unit 141 -->

```python
rknn.list_devices()
```

<!-- source EN p25 unit 142 -->

デバイスリストは以下のようなものがあります。

<!-- source EN p25 unit 143 -->

```text
*************************
all device(s) with adb mode:
VD46C3KM6N
*************************
```

<!-- source EN p26 unit 144 -->

## 9 SDKバージョン クエリ API {#9-sdk-version-query-api}

<!-- source EN p26 unit 145 -->

| API | get_sdk_version |
| --- | --- |
| 説明 | 参照されたSDKのAPIバージョンとドライババージョンを取得します。 Note: このインターフェイスを使用する前に、モデルをロードし、ランタイムを初期化する必要があります。 この API は、この API が使用できるようにするだけ RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588. |
| パラメータ | なし。 |
| 戻り値 | sdk_version: API とドライババージョン。データタイプは文字列です。 |

<!-- source EN p26 unit 146 -->

サンプルコードは以下の通りです。

<!-- source EN p26 unit 147 -->

```python
# Get SDK version
sdk_version = rknn.get_sdk_version()
print(sdk_version)
```

<!-- source EN p26 unit 148 -->

SDKバージョンは以下のようなものがあります。

<!-- source EN p26 unit 149 -->

```text
==============================================
RKNN VERSION:
    API: 1.5.2 (8babfea build@2023-08-25T02:31:12)
    DRV: rknn_server: 1.5.2 (8babfea build@2023-08-25T10:30:12)
    DRV: rknnrt: 1.5.3b13 (42cbca6f5@2023-10-27T10:13:21)
==============================================
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

編集ノート: 例ログはSDK 1.5.2をまだ表示し、V2.5.0測定ではなく、履歴例のままにします。 Ubuntu20.04 の Python セルは異なる (中国語 3.8/3.9; 英語 3.8/3.8 も Debian11 と異なる)。 ARM64 セクションは、Debian x64 をラベル付けします。 ソース値を保持します。実際のインストールパッケージを確認します。 V2.5.0 は C++ のコーデンの章を加え、量子化とメモリ戦略を改良します。 古いパラメーターは新しいソースを置き換えていません。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
