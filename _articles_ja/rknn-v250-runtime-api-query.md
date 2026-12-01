---
layout: article
title: RKNN Runtime C API V2.5.0 — モデル、テンソル、動的形状のクエリ
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-query
slug: rknn-v250-runtime-api-query
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — モデル、テンソル、ダイナミックシェイプのクエリ | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — モデル、テンソル、ダイナミックシェイプのクエリ | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-query/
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

<!-- source EN p17 unit 151 -->

### 5.2. . クエリ {#52-query}

<!-- source EN p17 unit 152 -->

クエリモデル属性、SDKバージョン、メモリ使用量、その他の情報。

<!-- source EN p17 unit 153 -->

### rknn_query {#rknn_query}

<!-- source EN p17 unit 154 -->

rknn_query 関数は、モデルの入力と出力情報、レイヤーバイレイヤー実行時間、モデルの合計推論時間、SDK バージョン、メモリ使用情報、ユーザー定義の文字列などのモデルや SDK の情報を照会できます。

<!-- source EN p17 unit 155 -->

| API | rknn_query |
| --- | --- |
| 説明 | モデルとSDKに関する情報を問い合わせます。 |
| パラメータ | rknn_context コンテキスト: rknn_contex のオブジェクト。 |
| パラメータ | rknn_query_cmd : クエリコマンド。 |
| パラメータ | void* info: クエリの結果を保存する構造オブジェクト。 |
| パラメータ | uint32_tのサイズ:情報構造の目的のサイズ。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p17 unit 156 -->

現在、SDK は、以下のクエリコマンドをサポートしています。

<!-- source EN p17 unit 157 -->

| Queryコマンド | 結果の構成を返す | 機能 |
| --- | --- | --- |
| RKNN_QUERY_IN_OUT_NUM | rknn_input_output_num | 入力と出力のテンサの数を問い合わせます。 |
| RKNN_QUERY_INPUT_ATTR | rknn_tensor_attr | 入力Tensor属性をクエリします。 |
| RKNN_QUERY_OUTPUT_ATTR | rknn_tensor_attr | 出力のTensor属性をクエリします。 |
| RKNN_QUERY_PERF_DETAIL | rknn_perf_detail | ネットワークの各レイヤーの実行時間を問い合わせます。 RKNN_FLAG_COLLECT_PERF_MASKのフラグがrknn_initを使って設定される場合にのみ動作します。 |
| RKNN_QUERY_PERF_RUN | rknn_perf_run | マイクロ秒内のインフェレンス(入力/出力の設定時間を除く)の合計時間を問い合わせます。 |
| RKNN_QUERY_SDK_VERSION | rknn_sdk_version | SDKバージョンの問い合わせ |
| RKNN_QUERY_MEM_SIZE | rknn_mem_size | ネットワーク内の重みや内部のテンソルに対して割り当てられたメモリサイズを問い合わせます。 |
| RKNN_QUERY_CUSTOM_STRING | rknn_custom_string | RKNNモデルでユーザー定義の文字列をクエリします。 |

<!-- source EN p18 unit 158 -->

<!-- source EN p18 unit 159 -->

| Queryコマンド | 結果の構成を返す | 機能 |
| --- | --- | --- |
| RKNN_QUERY_NATIVE_INPUT_ATTR | rknn_tensor_attr | コピーAPIインターフェイスをゼロコピーするときは、ネイティブ入力Tensor属性をクエリします。これは、NPUで直接読み込むモデルの入力属性です。 |
| RKNN_QUERY_NATIVE_OUTPUT_ATTR | rknn_tensor_attr | コピーAPIインターフェイスをゼロコピーするときは、NPUから直接モデル出力属性であるネイティブ出力Tensor属性をクエリします。 |
| RKNN_QUERY_NATIVE_NC1HWC2_INPUT_ATTR | rknn_tensor_attr | コピーAPIインターフェイスをゼロコピーするときは、ネイティブ入力Tensor属性をクエリします。これは、NPU.itが直接読み込むモデルの入力属性はRKNN_QUERY_NATIVE_INPUT_ATTRと同じです。 |
| RKNN_QUERY_NATIVE_NC1HWC2_OUTPUT_ATTR | rknn_tensor_attr | コピーAPIインターフェイスをゼロコピーするときは、ネイティブ出力のTensor属性をクエリします。これは、NPU.itが直接読み込むモデルの入力属性はRKNN_QUERY_NATIVE_OUTPUT_ATTRと同じです。 |
| RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR | rknn_tensor_attr | コピーAPIインターフェイスをゼロコピーするときは、ネイティブ入力Tensor属性をクエリします。これは、NPU.itが直接読み込むモデルの入力属性はRKNN_QUERY_NATIVE_INPUT_ATTRと同じです。 |
| RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR | rknn_tensor_attr | コピーAPIインターフェイスをゼロコピーするときは、NPUが直接読み込むモデル入力属性であるネイティブ出力NHWCのTensor属性を問い合わせます。 |
| RKNN_QUERY_DEVICE_MEM_INFO | rknn_tensor_mem | モデルバッファのメモリプロパティをクエリします。 |
| RKNN_QUERY_INPUT_DYNAMIC_RANGE | rknn_input_range | 動的形状をサポートするRKNNモデルを使用する場合は、形状、リスト、データレイアウト、形状に対応する名前などの入力情報をサポートするモデルをクエリします。 |
| RKNN_QUERY_CURRENT_INPUT_ATTR | rknn_tensor_attr | 動的形状をサポートするRKNNモデルを使用する場合は、モデルが使用する入力属性を現在の推論に問い合わせます。 |
| RKNN_QUERY_CURRENT_OUTPUT_ATTR | rknn_tensor_attr | 動的形状をサポートするRKNNモデルを使用する場合は、モデルが使用する出力属性を現在の推論に問い合わせます。 |
| RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR | rknn_tensor_attr | 動的形状をサポートするRKNNモデルを使用する場合、モデルの現在の推論で使われるNPUネイティブ入力属性をクエリします。 |
| RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR | rknn_tensor_attr | 動的形状をサポートするRKNNモデルを使用する場合、モデルの現在の推論で使われるNPUネイティブ出力属性をクエリします。 |

<!-- source EN p18 unit 171 -->

次に、各クエリコマンドを詳細に説明します。

<!-- source EN p18 unit 172 -->

#### 1. . SDKバージョンの問い合わせ {#1-query-the-sdk-version}

<!-- source EN p18 unit 173 -->

RKNN SDK のバージョン情報をクエリするために、RKNN_QUERY_SDK_VERSION コマンドを使うことができます。まず rknn_sdk_version 構造オブジェクトを作成する必要があります。

<!-- source EN p18 unit 174 -->

サンプル コード:

<!-- source EN p18 unit 175 -->

```c
rknn_sdk_version version;
ret = rknn_query(ctx, RKNN_QUERY_SDK_VERSION, &version,
             sizeof(rknn_sdk_version));
printf("sdk api version: %s\n", version.api_version);
printf("driver version: %s\n", version.drv_version);
```

<!-- source EN p18 unit 176 -->

#### 2. . 入力と出力のテンソルの数を問い合わせる {#2-query-the-number-of-input-and-output-tensor}

<!-- source EN p19 unit 177 -->

RKNN_QUERY_IN_OUT_NUMコマンドは、モデル入力と出力のTensor数をクエリするために使用できます。 rknn_input_output_num構造オブジェクトを最初に作成する必要があります。

<!-- source EN p19 unit 178 -->

サンプル コード:

<!-- source EN p19 unit 179 -->

```c
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));
printf("model input num: %d, output num: %d\n", io_num.n_input, io_num.n_output);
```

<!-- source EN p19 unit 180 -->

#### 3. . クエリ入力 テンソル属性(一般的な API インターフェイス用) {#3-query-input-tensor-attribute-for-general-api-interface}

<!-- source EN p19 unit 181 -->

出力されるモデルの入力テンソルの属性を照会するためにRKNN_QUERY_INPUT_ATTRコマンドを使うことができます。 まずはrknn_tensor_attr構造物オブジェクトを作成する必要があります(注:RV1106/RV1103/RV1106B/RV1103B/RK2118はもともとネイティブに入力されたテンソルです)。

<!-- source EN p19 unit 182 -->

サンプル コード:

<!-- source EN p19 unit 183 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
   input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p19 unit 184 -->

#### 4. . クエリ出力のTensor属性(一般的なAPIインターフェース用) {#4-query-output-tensor-attribute-for-general-api-interface}

<!-- source EN p19 unit 185 -->

出力モデルのTensorの属性をクエリするために、RKNN_QUERY_OUTPUT_ATTRコマンドを使うことができます。まず、rknn_tensor_attr構造オブジェクトを作成する必要があります。

<!-- source EN p19 unit 186 -->

サンプル コード:

<!-- source EN p19 unit 187 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
   output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_OUTPUT_ATTR, &(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p19 unit 188 -->

#### 5. .. モデルの層別レイヤー推論時間 {#5-query-layer-by-layer-inference-time-of-model}

<!-- source EN p19 unit 189 -->

rknn_run インターフェイスが呼び出された後、RKNN_QUERY_PERF_DETAIL コマンドは、マイクロ秒単位でレイヤーをバイレイヤー推論時間に問い合わせるのに使用できます。 このコマンドを使用する前提は、rknn_init インターフェイスのフラグパラメーターが RKNN_FLAG_COLLECT_PERF_MASK フラグを含む必要があることです。

<!-- source EN p19 unit 190 -->

サンプル コード:

<!-- source EN p19 unit 191 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, RKNN_FLAG_COLLECT_PERF_MASK, NULL);
...
ret = rknn_run(ctx,NULL);
...
rknn_perf_detail perf_detail;
ret = rknn_query(ctx, RKNN_QUERY_PERF_DETAIL, &perf_detail, sizeof(perf_detail));
```

<!-- source EN p19 unit 192 -->

#### 6. .. モデルの合計推論時間を問い合わせる {#6-query-total-inference-time-of-model}

<!-- source EN p19 unit 193 -->

rknn_run インターフェイスが呼び出された後、RKNN_QUERY_PERF_RUN コマンドは、マイクロ秒でモデル(入力/出力の設定を含む)の推論時間を照会するために使用することができます。

<!-- source EN p19 unit 194 -->

サンプル コード:

<!-- source EN p20 unit 195 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
...
ret = rknn_run(ctx,NULL);
...
rknn_perf_run perf_run;
ret = rknn_query(ctx, RKNN_QUERY_PERF_RUN, &perf_run, sizeof(perf_run));
```

<!-- source EN p20 unit 196 -->

#### 7. . モデルのメモリ割り当てをクエリする {#7-query-the-memory-allocation-of-the-model}

<!-- source EN p20 unit 197 -->

rknn_initインターフェイスが呼び出されると、ユーザーが自身でネットワークのメモリを割り当てる必要があるとき、RKNN_QUERY_MEM_SIZEコマンドは、モデルの体重とネットワーク内の内部メモリ(入力と出力を除く)を照会するために使用できます。 このコマンドを使用する要件は、rknn_initインターフェイスのフラグパラメータがRKNN_FLAG_MEM_ALLOC_OUTSIDEフラグを有効にする必要があることです。

<!-- source EN p20 unit 198 -->

サンプル コード:

<!-- source EN p20 unit 199 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, RKNN_FLAG_MEM_ALLOC_OUTSIDE , NULL);
rknn_mem_size mem_size;
ret = rknn_query(ctx, RKNN_QUERY_MEM_SIZE, &mem_size, sizeof(mem_size));
```

<!-- source EN p20 unit 200 -->

#### 8. . モデル内のユーザー定義文字列をクエリする {#8-query-user-defined-string-in-the-model}

<!-- source EN p20 unit 201 -->

rknn_init インターフェイスが呼び出されると、RKNN モデルを生成する際にユーザがカスタム文字列を追加した場合には、RKNN_QUERY_CUSTOM_STRING コマンドはユーザー定義の文字列を取得するために使用できます。例えば、RKNN モデルを変換するとき、ユーザーは「RGB」のカスタム文字で埋め込まれて、RKNN モデルの入力は BGR 形式の 3 チャンネル画像であるということを識別します。実行時に、データは「RGB」に基づいて変換されます。

<!-- source EN p20 unit 202 -->

サンプル コード:

<!-- source EN p20 unit 203 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
rknn_custom_string custom_string;
ret = rknn_query(ctx, RKNN_QUERY_CUSTOM_STRING, &custom_string, sizeof(custom_string));
```

<!-- source EN p20 unit 204 -->

#### 9. . ネイティブ入力テンソル属性をクエリ(ゼロコピーAPIインターフェースの場合) {#9-query-native-input-tensor-attribute-for-zero-copy-api-interface}

<!-- source EN p20 unit 205 -->

RKNN_QUERY_NATIVE_INPUT_ATTRコマンド(RKNN_QUERY_NATIVE_NC1HWC2_INPUT_ATTRと同じ)は、モデル入力テンソルのネイティブ属性をクエリするために使用できます。 ユーザーは、まずrknn_tensor_attr構造オブジェクトを作成する必要があります。

<!-- source EN p20 unit 206 -->

サンプル コード:

<!-- source EN p20 unit 207 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
   input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_NATIVE_INPUT_ATTR, &(input_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source EN p20 unit 208 -->

#### 9. . ネイティブ出力の tensor 属性をクエリします(ゼロコピー API インターフェイスの場合) {#9-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source EN p20 unit 209 -->

RKNN_QUERY_NATIVE_OUTPUT_ATTRコマンド(RKNN_QUERY_NATIVE_NC1HWC2_OUTPUT_ATTRと同じ)は、モデル出力テンソルのネイティブ属性をクエリするために使用できます。 ユーザーは、まずrknn_tensor_attr構造オブジェクトを作成する必要があります。

<!-- source EN p20 unit 210 -->

サンプル コード:

<!-- source EN p21 unit 211 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
   output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_NATIVE_OUTPUT_ATTR,
&(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p21 unit 212 -->

#### 日 時 ネイティブ入力テンソル属性をクエリ(ゼロコピーAPIインターフェースの場合) {#10-query-native-input-tensor-attribute-for-zero-copy-api-interface}

<!-- source EN p21 unit 213 -->

コマンドRKNN_QUERY_NATIVE_NHWC_INPUT_ATTRは、モデル入力テンソルのNHWC属性をクエリするために使用できます。 ユーザーは、rknn_tensor_attr構造オブジェクトを最初に作成する必要があります。

<!-- source EN p21 unit 214 -->

サンプル コード:

<!-- source EN p21 unit 215 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
   input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR,
&(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p21 unit 216 -->

#### 11.11.11 ネイティブ出力の tensor 属性をクエリします(ゼロコピー API インターフェイスの場合) {#11-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source EN p21 unit 217 -->

出力モデルのNHWC属性をクエリするために、RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTRコマンドを使うことができます。ユーザーはまずrknn_tensor_attr構造オブジェクトを作成する必要があります。

<!-- source EN p21 unit 218 -->

サンプル コード:

<!-- source EN p21 unit 219 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
   output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR,
&(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p21 unit 220 -->

#### 日 時 モデルバッファのメモリ情報(注:RV1106/RV1103/RV1106B/RV1103B/RK2118はこのインターフェイスをサポートしています) {#12-query-the-memory-information-of-model-buffernote-rv1106rv1103rv1106brv1103brk2118-supports-this-interface}

<!-- source EN p21 unit 222 -->

rknn_init インターフェイスが呼び出されると、RKNN_QUERY_DEVICE_MEM_INFO コマンドは、fd や物理アドレスを含む実行時に生成されたモデルバッファの属性を照会できます。

<!-- source EN p21 unit 223 -->

```c
rknn_tensor_mem mem_info;
memset(&mem_info, 0, sizeof(mem_info));
ret = rknn_query(ctx, RKNN_QUERY_DEVICE_MEM_INFO, &mem_info, sizeof(mem_info));
```

<!-- source EN p21 unit 224 -->

#### 日 時 RKNNモデルでサポートされている動的入力形状情報(注記: {#13-query-the-dynamic-input-shape-information-supported-by-the-rknn-model-note}

<!-- source EN p21 unit 225 -->

RV1106/RV1103/RV1106B/RV1103B/RK2118はこのインターフェイスを支えません)

<!-- source EN p21 unit 226 -->

rknn_init インターフェイスが呼び出された後、入力形状の数、入力形状の一覧、入力形状のレイアウトや名前、その他情報など、モデルがサポートする入力形状情報を照会するために、RKNN_QUERY_INPUT_DYNAMIC_RANGE コマンドで渡します。 rknn_input_range 構造オブジェクトは最初に作成する必要があります。

<!-- source EN p21 unit 227 -->

サンプルコードは以下の通りです。

<!-- source EN p22 unit 228 -->

```c
rknn_input_range dyn_range[io_num.n_input];
memset(dyn_range, 0, io_num.n_input * sizeof(rknn_input_range));
for (uint32_t i = 0; i < io_num.n_input; i++) {
   dyn_range[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_INPUT_DYNAMIC_RANGE, &dyn_range[i],
sizeof(rknn_input_range));
}
```

<!-- source EN p22 unit 229 -->

#### 日 時 RKNNモデルで現在使用している入力動的形状をクエリ {#14-query-the-input-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source EN p22 unit 230 -->

rknn_set_input_shapes インターフェイスが呼び出された後、RKNN_QUERY_CURRENT_INPUT_ATTR コマンドでモデルが現在使用している入力属性情報を照会します。 rknn_tensor_attr 構造は、最初に作成する必要があります(注: RV1106/RV1103/RV1103B/RV1106B/RK2118 はこのコマンドをサポートしていません)。

<!-- source EN p22 unit 231 -->

サンプルコードは以下の通りです。

<!-- source EN p22 unit 232 -->

```c
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++) {
   cur_input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source EN p22 unit 233 -->

#### 15. . RKNNモデルで現在使用している出力動的形状をクエリ {#15-query-the-output-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source EN p22 unit 234 -->

rknn_set_input_shapes インターフェイスが呼び出された後、RKNN_QUERY_CURRENT_OUTPUT_ATTR コマンドでモデルが現在使用している出力属性情報を照会します。 rknn_tensor_attr 構造は、最初に作成する必要があります(注: RV1106/RV1103/RV1103B/RV1106B/RK2118 はこのコマンドをサポートしていません)。

<!-- source EN p22 unit 235 -->

サンプルコードは以下の通りです。

<!-- source EN p22 unit 236 -->

```c
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++) {
   cur_output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source EN p22 unit 237 -->

#### 16.16.(日) RKNNモデルで現在使用しているネイティブ入力動的形状をクエリ {#16-query-the-native-input-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source EN p22 unit 238 -->

rknn_set_input_shapes インターフェイスが呼び出された後、RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR コマンドでモデルが現在使用しているネイティブ入力属性情報を照会します。 rknn_tensor_attr 構造は、最初に作成する必要があります(注: RV1106/RV1103/RV1103B/RV1106B/RK2118 はこのコマンドをサポートしていません)。

<!-- source EN p22 unit 239 -->

サンプルコードは以下の通りです。

<!-- source EN p22 unit 240 -->

```c
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++) {
   cur_input_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR,
&(cur_input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source EN p22 unit 241 -->

#### 17. . RKNNモデルで現在使用しているネイティブ出力の動的形状をクエリ {#17-query-the-native-output-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source EN p22 unit 242 -->

rknn_set_input_shapes インターフェイスが呼び出された後、RKNN_QUERY_CURRENT_OUTPUT_ATTR コマンドでモデルが現在使用しているネイティブ出力属性情報を照会します。 rknn_tensor_attr 構造は、最初に作成する必要があります(注: RV1106/RV1103/RV1103B/RV1106B/RK2118 はこのコマンドをサポートしていません)。

<!-- source EN p22 unit 243 -->

サンプルコードは以下の通りです。

<!-- source EN p23 unit 244 -->

```c
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++) {
   cur_output_attrs[i].index = i;
   ret = rknn_query(ctx, RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
