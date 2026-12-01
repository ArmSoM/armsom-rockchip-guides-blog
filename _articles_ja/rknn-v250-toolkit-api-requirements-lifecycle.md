---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — 要件とオブジェクトのライフサイクル
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-toolkit-api-requirements-lifecycle
slug: rknn-v250-toolkit-api-requirements-lifecycle
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- ツールキット
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — 要件とオブジェクトのライフサイクル | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN-Toolkit2 Python API V2.5.0 — 要件とオブジェクトのライフサイクル | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-toolkit-api-requirements-lifecycle/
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

<!-- source EN p5 unit 0 -->

## 1 条件 {#1-requirement}

<!-- source EN p5 unit 1 -->

### 1.1 適当な破片モデル {#11-applicable-chip-model}

<!-- source EN p5 unit 2 -->

RV1103

<!-- source EN p5 unit 3 -->

RV1103B

<!-- source EN p5 unit 4 -->

RV1106

<!-- source EN p5 unit 5 -->

RV1106B

<!-- source EN p5 unit 6 -->

RV1126B

<!-- source EN p5 unit 7 -->

RK2118

<!-- source EN p5 unit 8 -->

RK3562

<!-- source EN p5 unit 9 -->

RK3566シリーズ

<!-- source EN p5 unit 10 -->

RK3568シリーズ

<!-- source EN p5 unit 11 -->

RK3576シリーズ

<!-- source EN p5 unit 12 -->

RK3588シリーズ

<!-- source EN p5 unit 13 -->

注意: RK3566 / RK3568 / RK3576 / RK3588 集団的に参照される RK3566 系列 / RK3568 系列 / RK3576 系列 / RK3588 次のテキストのシリーズ。

<!-- source EN p5 unit 14 -->

### 1.2 要件の依存関係 {#12-requirements-dependencies}

<!-- source EN p5 unit 15 -->

オペレーティング システム環境の次の条件を満たすことを推薦します:

<!-- source EN p5 unit 16 -->

| オペレーティング システム版 | Ubuntu18.04(x64) の | Ubuntu20.04(x64) の | Ubuntu22.04(x64) の | Ubuntu24.04(x64) の |
| --- | --- | --- | --- | --- |
| Pythonのバージョン | 3.6 / 3.7 | 3.8 / 3.8 | 3.10 / 3.11 | 3.12 |

<!-- source EN p5 unit 17 -->

ARM64のため:

<!-- source EN p5 unit 18 -->

| オペレーティング システム版 | Debian10(x64) | Debian11(x64) | Debian12(x64) |
| --- | --- | --- | --- |
| Pythonのバージョン | 3.6 / 3.7 | 3.8 / 3.8 | 3.10 / 3.11 / 3.12 |

<!-- source EN p5 unit 19 -->

注:

<!-- source EN p5 unit 20 -->

1. pythonライブラリの依存関係の詳細については、doc/requirements*.txt を参照してください。

<!-- source EN p5 unit 21 -->

2. このドキュメントは、主にUbuntu 20.04 / Python3.8を例として使用しています。

<!-- source EN p5 unit 22 -->

### 1.3 ディープラーニングフレームワークをサポート {#13-supported-deep-learning-framework}

<!-- source EN p5 unit 23 -->

RKNN-Toolkit2がサポートするディープラーニングフレームワークには、カフェ、テノールフロー、テノールフローライト、ONNX、ダークネット、PyTorchなどがあります。

<!-- source EN p5 unit 24 -->

RKNN-Toolkit2と各ディープラーニングフレームワークのバージョン間の対応する関係は次のとおりです。

<!-- source EN p6 unit 25 -->

| RKNN-ツールキット2 | カフェ | TensorFlow | TFライト | ONNX | ダークネット | パイトーチ |
| --- | --- | --- | --- | --- | --- | --- |
| 1.4.0 1.4.2 1.5.0 1.5.2 | 1.0 | 1.12.0 ~2.8.0 | スキーマバージョン=3 | 1.7.0 ~1.10.0 | コミットID:810d7f7 | 1.6.0 ~1.10.1 |
| 1.6.0 | 1.0 | 1.12.0 ~2.14.0 | スキーマバージョン=3 | 1.7.0 ~1.14.0 | コミットID:810d7f7 | 1.6.0 ~1.13.1 |
| 2.0.0 2.1.0 2.2.0 | 1.0 | 1.12.0 ~2.14.0 | スキーマバージョン=3 | 1.7.0 ~1.14.1 | コミットID:810d7f7 | 1.10.1 ~2.1.0 |
| 2.3.0 ~2.5.0 | 1.0 | 1.12.0 ~2.14.0 | スキーマバージョン=3 | 1.7.0 ~1.17.0 | コミットID:810d7f7 | 1.10.1 ~2.4.0 |

<!-- source EN p6 unit 26 -->

注:

<!-- source EN p6 unit 27 -->

1. TensorFlow のバージョンの互換性のため、TensorFlow 1.12.0 以前のバージョンでエクスポートされた pb ファイルも理論的にサポートされています。 異なるTensorFlowバージョンの互換性の詳細については、公式のドキュメントを参照してください。 https://www.tensorflow.org/guide/versions

<!-- source EN p6 unit 28 -->

2. TFLiteの異なるバージョンのスキーマは互換であるため、スキーマバージョンRKNN-Toolkit2と比較して、異なるスキーマからエクスポートされたTFLiteモデルは、負荷障害を引き起こす可能性があります。

<!-- source EN p6 unit 29 -->

3. RKNN-Toolkit2 が使用するカフェプロトコルは、ベルキーリーの公式変更に基づくプロトコルです。 berkeleyの公式修正に基づくプロトコルは、https://github.com/BVLC/caffe/tree/master/src/caffe/protoとコミットIDは828dd10です。 RKNN-Toolkit2は、このベースでいくつかのOPを追加します。

<!-- source EN p6 unit 30 -->

4. ONNXリリースバージョンとオフセットバージョンとIRバージョンの関係については、onnxruntime公式サイト:https://github.com/microsoft/onnxruntime/blob/v1.10.0/docs/Versioning.mdをご覧ください。

<!-- source EN p6 unit 31 -->

5. DarkNetの公式Githubリンク:https://github.com/pjreddie/darknet. RKNN-Toolkit2の現在の変換ルールは、マスターブランチ(コミット番号:810d7f7)の最新の投稿に基づいています。

<!-- source EN p6 unit 32 -->

6. PyTorchモデル(torchscriptモデル)をロードする際には、PyTorchと同じバージョンを使用してモデルをエクスポートし、モデルをRKNNモデルに変換することをお勧めします。 RKNNモデルへの移行時に、不当性が生じる場合があります。

<!-- source EN p6 unit 33 -->

7. ARM64はPyTorchとONNXのみに対応しています。 現時点では他のフレームワークはサポートされていません。

<!-- source EN p7 unit 34 -->

## 2 RKNNオブジェクトとリソースライフサイクル {#2-rknn-object-and-resource-lifecycle}

<!-- source EN p7 unit 35 -->

初期化/リリース関数グループは、必要に応じてRKNNオブジェクトを初期化およびリリースするためのAPIインターフェイスで構成されています。 RKNN() は、RKNN- Toolkit2 のすべての API インターフェイスを使用する前に呼び出され、タスクが終了したときにオブジェクトを解放するために release() メソッドを呼び出す必要があります。

<!-- source EN p7 unit 36 -->

RKNNオブジェクトが初期化されると、ユーザーはモデルの読み込み、ビルドなどの詳細なログ情報を印刷するために使用される動詞とverbose_fileパラメータを設定できます。動詞パラメータのデータタイプは bool です。このパラメータの値が True に設定されている場合、RKNN-Toolkit2 は詳細なログ情報を表示します。 verbose_file のデータタイプは文字列です。このパラメータの値はファイルパスに設定されている場合は、このログは True に書かれます(このファイルには)。

<!-- source EN p7 unit 37 -->

サンプルコードは以下の通りです。

<!-- source EN p7 unit 38 -->

```python
# Print the detailed log information.
rknn = RKNN(verbose=True)

...

rknn.release()
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

編集ノート: 例ログはSDK 1.5.2をまだ表示し、V2.5.0測定ではなく、履歴例のままにします。 Ubuntu20.04 の Python セルは異なる (中国語 3.8/3.9; 英語 3.8/3.8 も Debian11 と異なる)。 ARM64 セクションは、Debian x64 をラベル付けします。 ソース値を保持します。実際のインストールパッケージを確認します。 V2.5.0 は C++ のコーデンの章を加え、量子化とメモリ戦略を改良します。 古いパラメーターは新しいソースを置き換えていません。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
