---
layout: article
title: RKNN-Toolkit2 Python API V2.5.0 — 実行時間、オペレータの登録と推論
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-toolkit-api-runtime-inference
slug: rknn-v250-toolkit-api-runtime-inference
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- ツールキット
products: []
reference_products: []
description: RKNN-Toolkit2 Python API V2.5.0 — 実行時間、オペレータの登録と推論 | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN-Toolkit2 Python API V2.5.0 — 実行時間、オペレータの登録と推論 | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-toolkit-api-runtime-inference/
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

<!-- source EN p19 unit 97 -->

## 7 実行時間初期化とインフェレンス API {#7-runtime-initialization-and-inference-apis}

<!-- source EN p19 unit 98 -->

### 7.1 RKNNモデルの読み込み {#71-loading-rknn-model}

<!-- source EN p19 unit 99 -->

| API | load_rknn |
| --- | --- |
| 説明 | RKNNモデルをロードします。 RKNNモデルをロードした後、モデル構成のステップを実行し、モデルのロードとRKNNモデルの構築を行う必要はありません。 ロードされたモデルは、NPUハードウェアに接続し、推論や性能データ取得に限られます。 シミュレータや精度解析では使用できません。 |
| パラメータ | path: RKNNモデルファイルのパス。 |
| 戻り値 | 0: 成功に荷を積んで下さい。 |
| 戻り値 | -1: 失敗した負荷。 |

<!-- source EN p19 unit 100 -->

サンプルコードは以下の通りです。

<!-- source EN p19 unit 101 -->

```python
# Load the mobilenet_v1 RKNN model in the current path
ret = rknn.load_rknn(path='./mobilenet_v1.rknn')
```

<!-- source EN p19 unit 102 -->

### 7.2 稼働時間環境を初期化 {#72-initialize-runtime-environment}

<!-- source EN p19 unit 103 -->

推論や性能評価の前に、ランタイム環境を初期化する必要があります。このインターフェイスは、ランタイム(ハードウェアプラットフォームまたはソフトウェアシミュレータ)の種類を決定します。

<!-- source EN p19 unit 104 -->

| API | init_runtime |
| --- | --- |
| 説明 | 実行環境を初期化します。 |
| パラメータ | 対象: ターゲットハードウェアプラットフォームは、rv1103'、rv1103b'、rv1106'、rv1106b'、rv1126b'、'rk3562'、'rk3566'、'rk3568'、'rk3576'、および'rk3588'をサポートしています。 デフォルト値は「なし」で、モデルがシミュレータ上で実行されることを意味します。 Note: ターゲットが None に設定されると、ビルドまたは hybrid_quantization インターフェイスは最初に呼び出される必要があります。 |
| パラメータ | device_id: デバイス識別番号、複数のデバイスがPCに接続されている場合は、このパラメータは「list_devices」インターフェイスを呼び出すことで取得できる指定する必要があります。 デフォルト値は None です。 |
| パラメータ | perf_debug:性能評価のためのデバッグモードの選択。 デバッグモードでは、各レイヤーの実行時間を取得することが出来ます。それ以外の場合は、モデルの実行時間のみが付与できます。 デフォルト値は False です。 |
| パラメータ | eval_mem:メモリ評価モードに入るかどうか。 True を設定した場合、eval_memory インターフェイスはモデルの実行メモリ使用量を後から取得できます。 デフォルト値は False です。 |
| パラメータ | async_mode:非同期モードを使用するかどうか。 デフォルト値は False です。 推論インターフェイスを呼び出すと、入力画像、モデルの実行、および推論結果の取得の設定が伴います。 非同期モードが有効になっている場合、前のフレームの推論と同時に現在のフレームの入力をセットすると、最初のフレームに加えて、各フレームは設定入力時間を非表示にすることができ、パフォーマンスを向上させることができます。 非同期モードでは、毎回インフェレンス結果が返されます。(未対応) |
| パラメータ | core_mask: 実行時にNPUコアを設定。 サポートされているプラットフォームは、RK3588 / RK3576で、サポートされている構成は次のとおりです。 RKNN.NPU_CORE_AUTO: 現在のアイドルNPUコアで自動的に実行される自動スケジューリングモデルを示します。 RKNN.NPU_CORE_0: NPU0 コアで実行中のインサイダー。 RKNN.NPU_CORE_1: NPU1 コアで実行中のインサイダー。 RKNN.NPU_CORE_2: NPU2 コアで実行中のインサイダー。 RKNN.NPU_CORE_0_1: NPU0とNPU1コアを同時に実行するインサイダー。 RKNN.NPU_CORE_0_1_2: NPU0、NPU1、NPU2 のコアで同時に動くことを示す。 RKNN.NPU_CORE_ALL:プラットフォームに応じてNPUコアの数で実行されているインサイダー。 デフォルト値は「RKNN.NPU_CORE_AUTO」です。 注意: RK3576は2コアしかないので、NPU_CORE_2とNPU_CORE_0_1_2は設定できません。 |
| パラメータ | fallback_prior_device: OPがNPUでサポートされていないときに、フォールバックの先行デバイスを設定します。 現在サポートしています。'gpu'または'cpu'、'gpu'は、gpuハードウェアを持っているプラットフォームのみ有効です。 デフォルト値は'cpu' です。 |
| 戻り値 | 0: 実行時間環境を正常に初期化します。 |
| 戻り値 | -1:ランタイム環境の初期化が失敗しました。 |

<!-- source EN p20 unit 106 -->

サンプルコードは以下の通りです。

<!-- source EN p20 unit 107 -->

```python
# Initialize the runtime environment
ret = rknn.init_runtime(target='rk3566')
```

<!-- source EN p20 unit 108 -->

### 7.3 カスタム オペレーターを登録します。 {#73-register-custom-operator}

<!-- source EN p20 unit 109 -->

このインターフェイスの機能は、カスタム演算子を登録することです。

<!-- source EN p20 unit 110 -->

| API | reg_custom_op |
| --- | --- |
| 説明 | ONNXモデルのみ対応するカスタム演算子を登録します。 |
| パラメータ | custom_op:カスタム演算子クラス。 ユーザは、ONNX OP仕様の内ではなく、新しいOPをカスタマイズする必要があります。 この新しいOPのop_typeは「cst」から始めることを推奨しており、shape_inferと「compute」関数はユーザが実装する必要があります。 注:custom_opのオペレータ クラスは、カスタム演算子でRKNNモデルの変換と生成だけに使用されます。 デバイス側で展開する場合は、「RKNN SDK ユーザーガイド」の第5.5章を参照する必要があります。 |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source EN p21 unit 111 -->

サンプルコードは以下の通りです。

<!-- source EN p21 unit 112 -->

```python
import numpy as np
from rknn.api.custom_op import get_node_attr
class cstSoftmax:
    op_type = 'cstSoftmax'
    def shape_infer(self, node, in_shapes, in_dtypes):
        out_shapes = in_shapes.copy()
        out_dtypes = in_dtypes.copy()
        return out_shapes, out_dtypes
    def compute(self, node, inputs):
        x = inputs[0]
        axis = get_node_attr(node, 'axis')
        x_max = np.max(x, axis=axis, keepdims=True)
        tmp = np.exp(x - x_max)
        s = np.sum(tmp, axis=axis, keepdims=True)
        outputs = [tmp / s]
        return outputs

ret = rknn.reg_custom_op(cstSoftmax)
```

<!-- source EN p21 unit 113 -->

### 7.4 RKNNモデルとの推論 {#74-inference-with-rknn-model}

<!-- source EN p21 unit 114 -->

このインターフェイスは、RKNNモデルの推論をキックオフし、推論の結果を得る。

<!-- source EN p21 unit 115 -->

| API | 推論 |
| --- | --- |
| 説明 | 指定された入力で不本性を実行し、推論結果を取得するモデルを使用します。 実行時間環境を初期化する際に、ターゲットがRockchipNPUに設定されている場合は、指定されたハードウェアプラットフォーム上でモデルの推論を実行します。 対象がセットされていない場合、シミュレータ上でモデルの推論が行われます。 |
| パラメータ | 入力: チェックを差し込み、オブジェクトタイプは ndarray です。 |
| パラメータ | data_format:入力データのレイアウトリスト。 "nchw" または "nhwc" は、4次元入力のみ有効です。 デフォルト値は None で、全ての入力レイアウトは "nhwc" です。 |
| パラメータ | inputs_pass_through:pass_throughの旗。 デフォルト値は None で、全ての入力がパスされていないことを意味します。 非pass_throughモードでは、入力がNPUドライバに渡される前に、ツールは平均を減らし、バリアンスを分割します。 pass_throughモードでは、これらの操作は実行されません。 このパラメータの値はリストです。 例えば、input0 と入力1 を渡すと、このパラメータの値は [1, 0] です。 |
| 戻り値 | result: 推論の結果、オブジェクトタイプはndarrayリストです。 |

<!-- source EN p21 unit 116 -->

サンプルコードは以下の通りです。

<!-- source EN p21 unit 117 -->

分類モデルについては、mobilenet_v1 など、コードは次の通りです(完全なコードの example/tfilte/mobilenet_v1 を参照して下さい):

<!-- source EN p21 unit 118 -->

```python
# Preform inference for a picture with a model and get a top-5 result
outputs = rknn.inference(inputs=[img])
show_outputs(outputs)
```

<!-- source EN p22 unit 119 -->

top-5の結果は、次のようになります。

<!-- source EN p22 unit 120 -->

```text
-----TOP 5-----
[ 156] score:0.928223 class:"Shih-Tzu"
[ 155] score:0.063171 class:"Pekinese, Pekingese, Peke"
[ 205] score:0.004299 class:"Lhasa, Lhasa apso"
[ 284] score:0.003096 class:"Persian cat"
[ 285] score:0.000171 class:"Siamese cat, Siamese"
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

編集ノート: 例ログはSDK 1.5.2をまだ表示し、V2.5.0測定ではなく、履歴例のままにします。 Ubuntu20.04 の Python セルは異なる (中国語 3.8/3.9; 英語 3.8/3.8 も Debian11 と異なる)。 ARM64 セクションは、Debian x64 をラベル付けします。 ソース値を保持します。実際のインストールパッケージを確認します。 V2.5.0 は C++ のコーデンの章を加え、量子化とメモリ戦略を改良します。 古いパラメーターは新しいソースを置き換えていません。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
