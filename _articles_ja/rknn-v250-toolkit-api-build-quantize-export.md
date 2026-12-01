---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — ビルド、ハイブリッド定量化およびエクスポート
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-toolkit-api-build-quantize-export
slug: rknn-v250-toolkit-api-build-quantize-export
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- ツールキット
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — ビルド、ハイブリッド定量化とエクスポート | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN-Toolkit2 Python API V2.5.0 — ビルド、ハイブリッド定量化とエクスポート | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-toolkit-api-build-quantize-export/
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

<!-- source EN p15 unit 75 -->

## 5 モデル ビルドと定量化 API {#5-model-building-and-quantization-apis}

<!-- source EN p15 unit 76 -->

### 5.1 RKNNモデルの構築 {#51-building-rknn-model}

<!-- source EN p15 unit 77 -->

| API | ビルド |
| --- | --- |
| 説明 | インポートモデルに応じて対応するRKNNモデルを構築します。 |
| パラメータ | do_quantization:モデルを定量化するかどうか。デフォルト値は真です。 |
| パラメータ | dataset: 量子化パラメータの整合のための入力データセット。 現在、テキストファイルフォーマットをサポートしており、ユーザーは画像(jpgまたはpng)のパスや、修正に使用するnpyファイルを配置することができます。 各行のファイルパス。 たとえば: a.jpg b.jpg や a.npy b.npy 複数の入力がある場合、対応するファイルはスペースによって分けられます。 など: a.jpg a2.jpg b.jpg b2.jpg または a.npy a2.npy b.npy b2.npy Note: 一般的には、予測シーンと一致している定量化画像を選択することを推奨しています。 |
| パラメータ | rknn_batch_size: 入力のバッチ サイズを調整するために使用します。デフォルトは None です。 1 を超える場合、NPU は複数の入力画像のフレームを継承したり、1 つの推論でデータを入力することができます。 例えば、MobileNetのオリジナル入力は[1,224,224,3]で、出力形状は[1,1001]です。 rknn_batch_size が 4 に設定されると、MobileNet の入力形状は [4,224, 3] になり、出力形状は [4, 1001] になります。 注意: 1. rknn_batch_sizeはNPUマルチコアプラットフォームでのみ性能(コア利用率)を向上させることができるため、NPUコアの個数に合わせてrknn_batch_sizeの値が推奨されます。 2. . rknn_batch_sizeが変更された後、入力と出力の形状が変更されます。 そのため、インフェレンスの入力は正しいサイズに設定する必要があります。 返された出力をポスト処理で処理することも必要です。 |
| パラメータ | auto_hybrid: 精度やオーバーフローを調整するために自動ハイブリッド定量を有効にするかどうか。 デフォルト値は False で、調整が行わない。 モデルは定量化されると、auto_hybrid が、指定された境界下にあるコサイン距離と、指定した境界下から FP16 計算(現在のところ 'w8a8' 量子化のためにのみサポート) で動作を変換します。 モデルは定量化されていない場合、auto_hybrid が FP16 値範囲を超えた動作を INT16 計算に変えることを可能にします。 注意: 1. 設定インターフェースのauto_hybrid_cos_threshとauto_hybrid_euc_threshを使用して、コサイン距離とエクリッド距離の境界を設定できます。 |
| 戻り値 | 0: 正常にビルドします。 |
| 戻り値 | -1: ビルド失敗。 |

<!-- source EN p16 unit 78 -->

サンプルコードは以下の通りです。

<!-- source EN p16 unit 79 -->

```python
# Build and quantize RKNN model
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
```

<!-- source EN p16 unit 80 -->

### 5.2ハイブリッド定量化 {#52-hybrid-quantization}

<!-- source EN p16 unit 81 -->

#### 5.2.1 hybrid_quantization_step1 {#521-hybrid_quantization_step1}

<!-- source EN p16 unit 82 -->

ハイブリッド量子化機能を利用する場合、第一相で呼ばれるメインインターフェイスは、一時モデルファイル(.model)、データファイル(.data)、量子化設定ファイル(.quantization.cfg)を生成するために使用されるhybrid_quantization_step1です。 インターフェイスの詳細は以下です。

<!-- source EN p16 unit 83 -->

| API | hybrid_quantization_step1 |
| --- | --- |
| 説明 | ロードされた元のモデルに従って、仮モデルファイル、データファイル、および量子化プロファイルを生成します。 |
| パラメータ | データセット: RKNN のビルド 5.1 を参照してください。 |
| パラメータ | rknn_batch_size: RKNNモデルの5.1ビルドを参照してください。 |
| パラメータ | 提案: ハイブリッド定量設定の提案を生成する。デフォルト値は偽値です。 |
| パラメータ | proposal_dataset_size:提案に使用するデータセットのサイズ。 デフォルト値は1です。 提案機能が時間がかかりますので、デフォルトサイズは1です。 |
| パラメータ | custom_hybrid: ユーザが指定した入力名と出力名を複数セットに合わせ、ハイブリッド定量化サブグラフを選択します。 フォーマットは[[input0_name、output0_name]、[input1_name、output1_name]、...]です。 デフォルト値は None です。 Note: 仮モデルファイル(.model)に基づいて、入力名と出力名を選択する必要があります。 |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source EN p16 unit 84 -->

サンプルコードは以下の通りです。

<!-- source EN p16 unit 85 -->

```python
# Call hybrid_quantization_step1 to generate quantization config
ret = rknn.hybrid_quantization_step1(dataset='./dataset.txt')
```

<!-- source EN p16 unit 86 -->

#### 5.2.2 hybrid_quantization_step2 {#522-hybrid_quantization_step2}

<!-- source EN p16 unit 87 -->

ハイブリッド定量化機能を使用する場合、ハイブリッド定量化RKNNモデルのフェーズコールを生成するための第一次インターフェイスはhybrid_quantization_step2です。 インターフェイスの詳細は以下の通りです。

<!-- source EN p16 unit 88 -->

| API | hybrid_quantization_step2 |
| --- | --- |
| 説明 | 仮モデルファイル、データファイル、量子化プロファイル、補正データセットは入力として受信され、ハイブリッド定量型RKNNモデルは生成されます。 |
| パラメータ | model_input: hybrid_quantization_step1で生成される一時モデルファイル(.model)パス。 |
| パラメータ | data_input: hybrid_quantization_step1で生成されたモデルデータファイル(.data)パス。 |
| パラメータ | model_quantization_cfg: hybrid_quantization_step1 が生成するモデルの定量化設定ファイル (.quantization.cfg) へのパス。 |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source EN p17 unit 90 -->

サンプルコードは以下の通りです。

<!-- source EN p17 unit 91 -->

```python
# Call hybrid_quantization_step2 to generate hybrid quantized RKNN model
ret = rknn.hybrid_quantization_step2(
               model_input='./ssd_mobilenet_v2.model',
               data_input='./ssd_mobilenet_v2.data',
               model_quantization_cfg='./ssd_mobilenet_v2.quantization.cfg')
```

<!-- source EN p18 unit 92 -->

## 6 輸出 RKNN モデル {#6-export-rknn-model}

<!-- source EN p18 unit 93 -->

ビルドインターフェースで構築したRKNNモデルは、ファイルとして保存でき、デプロイメントをモデル化できます。

<!-- source EN p18 unit 94 -->

| API | export_rknn |
| --- | --- |
| 説明 | 指定されたファイルでRKNNモデルを保存します( ".rknn" で追加)。 |
| パラメータ | export_path:生成されたRKNNモデルファイルのパス。 |
| 戻り値 | 0: 成功する輸出。 |
| 戻り値 | -1: エクスポートが失敗しました。 |

<!-- source EN p18 unit 95 -->

サンプルコードは以下の通りです。

<!-- source EN p18 unit 96 -->

```python
# save the built RKNN model as a mobilenet_v1.rknn file in the current path
ret = rknn.export_rknn(export_path='./mobilenet_v1.rknn')
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

編集ノート: 例ログはSDK 1.5.2をまだ表示し、V2.5.0測定ではなく、履歴例のままにします。 Ubuntu20.04 の Python セルは異なる (中国語 3.8/3.9; 英語 3.8/3.8 も Debian11 と異なる)。 ARM64 セクションは、Debian x64 をラベル付けします。 ソース値を保持します。実際のインストールパッケージを確認します。 V2.5.0 は C++ のコーデンの章を加え、量子化とメモリ戦略を改良します。 古いパラメーターは新しいソースを置き換えていません。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
