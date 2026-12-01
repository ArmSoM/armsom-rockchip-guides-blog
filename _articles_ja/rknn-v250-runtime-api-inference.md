---
layout: article
title: RKNN Runtime C API V2.5.0 — 入力、実行、出力、動的形状
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-inference
slug: rknn-v250-runtime-api-inference
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — 入力、実行、出力、動的形状 | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — 入力、実行、出力、動的形状 | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-inference/
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## プラットフォームスコープとソース {#platform-scope-and-source}

この記事はRKNN V2.5.0ベンダーPDFに従います。 ソースにリストされているチップとインターフェイスのみスコープです。 ArmSoM ボードでは、まず SoC、NPU ドライバー、Toolkit/Runtime、SDK/BSP、カーネルバージョンを確認してください。 ArmSoM ハードウェア検証は行いません。 ソース例と測定は、ArmSoM のテスト結果ではありません。

## シリーズナビゲーション {#series-navigation}

- [プラットフォーム、ヘッダー、リンク](/ja/articles/rknn-v250-runtime-api-overview-linking/)
- [メモリー所有物と一般/ゼロコピーフロー](/ja/articles/rknn-v250-runtime-api-conventions-zero-copy/)
- [デバイス、コンテキスト、初期化フラグ](/ja/articles/rknn-v250-runtime-api-device-context/)
- [モデル、テンソル、ダイナミック形状のクエリ](/ja/articles/rknn-v250-runtime-api-query/)
- [入力、実行、出力、動的形状](/ja/articles/rknn-v250-runtime-api-inference/)
- [センサーメモリ割り当てと同期](/ja/articles/rknn-v250-runtime-api-tensor-memory/)
- [Matrixの乗算APIと動的形状](/ja/articles/rknn-v250-runtime-api-matmul/)
- [カスタムオペレーター登録と属性](/ja/articles/rknn-v250-runtime-api-custom-operators/)
- [統計コード、テンソル、メモリ、拡張タイプ](/ja/articles/rknn-v250-runtime-api-types-common/)
- [マトリックス多様体構造](/ja/articles/rknn-v250-runtime-api-types-matmul/)
- [カスタム演算子タイプと非推奨APIマイグレーション](/ja/articles/rknn-v250-runtime-api-types-custom-migration/)

{% raw %}

<!-- source EN p23 unit 245 -->

### 5.3. . 推論実行 {#53-inference-execution}

<!-- source EN p23 unit 246 -->

入力を設定し、推論を実行し、出力と動的形状の設定を取得します。

<!-- source EN p23 unit 247 -->

### rknn_inputs_set {#rknn_inputs_set}

<!-- source EN p23 unit 248 -->

モデルはrknn_inputs_set機能によって置くことができます入力データ。 複数の入力に対応できる機能で、それぞれrknn_input構造物オブジェクトです。 ユーザーは、rknn_inputs_set関数(注:RV1106/RV1103/RV1103B/RV1106B/RK2118)で渡る前に、これらのオブジェクトフィールドを設定する必要があります。

<!-- source EN p23 unit 249 -->

| API | rknn_inputs_set |
| --- | --- |
| 説明 | 型式入力データをセットします。 |
| パラメータ | rknn_context コンテキスト: rknn_contex のオブジェクト。 |
| パラメータ | uint32_t n_inputs: 入力数。 |
| パラメータ | rknn_input入力[]: rknn_inputの配列。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p23 unit 250 -->

サンプル コード:

<!-- source EN p23 unit 251 -->

```c
rknn_input inputs[1];
memset(inputs, 0, sizeof(inputs));
inputs[0].index = 0;
inputs[0].type = RKNN_TENSOR_UINT8;
inputs[0].size = img_width*img_height*img_channels;
inputs[0].fmt = RKNN_TENSOR_NHWC;
inputs[0].buf = in_data;
inputs[0].pass_through = 0;

ret = rknn_inputs_set(ctx, 1, inputs);
```

<!-- source EN p23 unit 252 -->

### rknn_run {#rknn_run}

<!-- source EN p23 unit 253 -->

rknn_run 関数はモデルの推論を行います。入力データは、rknn_inputs_set 関数または rknn_run が呼び出される前にゼロコピーインターフェイスで構成する必要があります。

<!-- source EN p23 unit 254 -->

| API | rknn_run |
| --- | --- |
| 説明 | モデルの推論を実行します。 |
| パラメータ | rknn_context コンテキスト: rknn_contex のオブジェクト。 |
| パラメータ | rknn_run_extend*は拡張機能の拡張機能です。 現在使用しているものではなく、NULLのみを承諾したもの。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p23 unit 255 -->

サンプル コード:

<!-- source EN p23 unit 256 -->

```c
ret = rknn_run(ctx, NULL);
```

<!-- source EN p23 unit 257 -->

### rknn_outputs_get {#rknn_outputs_get}

<!-- source EN p23 unit 258 -->

rknn_outputs_get 関数は、モデルから出力データを取得できます。この関数は、関数が呼び出される前に、作成し、回転時に初期化する必要がある rknn_output 構造オブジェクト(注: RV1106/RV1103/RV1106B/RV1103B/RK2118 未サポート)です。

<!-- source EN p24 unit 260 -->

出力データにバッファを格納する2つの方法があります。

<!-- source EN p24 unit 261 -->

1. ユーザはバッファを割り当て、解放します。 この場合、rknn_output.is_preallocは1に設定する必要があります。rknn_output.bufはユーザーの割り当てられたバッファにポイントします。

<!-- source EN p24 unit 262 -->

2. 他にも、rknnが割り当てられている。 今回はrknn_output .is_preallocは0に設定する必要があります。 機能が実行された後、出力データを保存し、rknn_output.buf が作成されます。

<!-- source EN p24 unit 263 -->

| API | rknn_outputs_get |
| --- | --- |
| 説明 | 出力データをモデルに差し込みます。 |
| パラメータ | rknn_context コンテキスト: rknn_context のオブジェクト。 |
| パラメータ | uint32_t n_outputs:出力数。 |
| パラメータ | rknn_output出力[]: rknn_outputの配列。 |
| パラメータ | rknn_run_extend* は、拡張機能の確保、現在使用していません。 NULLのみの対応 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p24 unit 264 -->

サンプル コード:

<!-- source EN p24 unit 265 -->

```c
rknn_output outputs[io_num.n_output];
memset(outputs, 0, sizeof(outputs));
for (int i = 0; i < io_num.n_output; i++) {
   outputs[i].index = i;
   outputs[i].is_prealloc = 0;
   outputs[i].want_float = 1;
}
ret = rknn_outputs_get(ctx, io_num.n_output, outputs, NULL);
```

<!-- source EN p24 unit 266 -->

### rknn_outputs_release {#rknn_outputs_release}

<!-- source EN p24 unit 267 -->

rknn_outputs_release 関数は、rknn_output オブジェクトの関連リソースを解放します。

<!-- source EN p24 unit 268 -->

| API | rknn_outputs_release |
| --- | --- |
| 説明 | rknn_outputオブジェクトを解放します。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | uint32_t n_outputs:出力数。 |
| パラメータ | rknn_output 出力[]: rknn_output の配列がリリースされる。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p24 unit 269 -->

サンプル コード:

<!-- source EN p24 unit 270 -->

```c
ret = rknn_outputs_release(ctx, io_num.n_output, outputs);
```

<!-- source EN p24 unit 271 -->

### rknn_set_input_shape (非推奨) {#rknn_set_input_shape-deprecated}

<!-- source EN p24 unit 272 -->

このインターフェースは廃止されました。入力形状をバインドするためにrknn_set_input_shapesインターフェイスを利用してください。現在のバージョンは利用できません。このインタフェースを引き続き使用したい場合は、バージョン1.5.0 SDKを使用し、バージョン1.5.0の使い方ガイドドキュメントを参照してください。

<!-- source EN p24 unit 273 -->

### rknn_set_input_shapes {#rknn_set_input_shapes}

<!-- source EN p24 unit 274 -->

動的形状入力 RKNN モデルでは、現在使用している入力形状は、インフェレンスの前に指定する必要があります。インターフェイスは、入力数と rknn_tensor_attr 配列で渡します。これは、各入力形状と対応するデータレイアウト情報を含みます。各 rknn_tensor_attr 構造オブジェクトのインデックス、名前、形状(ダイム)およびメモリレイアウト情報(fmt)が満たされる必要があります。 rknn_tensor_attr 構造体の他のメンバーは設定する必要はありません。 このインターフェイスを使用する前に、rknn_query 関数を使用して、入力形状の数と RKNN モデルがサポートされている動的形状のリストを照会することができます。入力データの形状は、モデルがサポートされている入力形状のリストにある必要があります。初めて実行するか、新しい入力形状を切り替えるときは、このインターフェイスを新しい形状を設定する必要があります。そうしないで、このインターフェイスを繰り返し呼び出しする必要はありません。

<!-- source EN p25 unit 276 -->

| API | rknn_set_input_shapes |
| --- | --- |
| 説明 | 現行のモデルで使われている入力形状を設定します。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | uint32_t n_inputs:入力テンソルの数。 |
| パラメータ | rknn_tensor_attr *:入力形状のすべての情報を渡すためのテンソルの属性配列ポインタ。 ユーザは、各入力属性構造のインデックス、名前、ダイム、fmt、n_dimsメンバーを設定する必要があります。また、他のメンバーは設定する必要はありません。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p25 unit 277 -->

サンプル コード:

<!-- source EN p25 unit 278 -->

```c
for (int i = 0; i < io_num.n_input; i++) {
   for (int j = 0; j < input_attrs[i].n_dims; ++j) {
      input_attrs[i].dims[j] = dyn_range[i].dyn_range[0][j];
   }
}
ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
if (ret < 0) {
   fprintf(stderr, "rknn_set_input_shapes error! ret=%d\n", ret);
   return -1;
}
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
