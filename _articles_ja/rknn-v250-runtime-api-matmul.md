---
layout: article
title: RKNN Runtime C API V2.5.0 — マトリックスの乗算APIと動的形状
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-matmul
slug: rknn-v250-runtime-api-matmul
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — マトリックスの乗算APIと動的形状 | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — マトリックスの乗算APIと動的形状 | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-matmul/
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

<!-- source EN p30 unit 332 -->

### ...... マトリックスの多重化 {#55-matrix-multiplication}

<!-- source EN p30 unit 333 -->

マトリックスの乗算コンテキストの作成、メモリ設定、量子化パラメータおよび実行。

<!-- source EN p30 unit 334 -->

### rknn_matmul_create {#rknn_matmul_create}

<!-- source EN p30 unit 335 -->

この関数の機能は、行列の乗算仕様およびその他の情報に基づいて行列の乗算コンテキストの初期化を完了し、入力と出力のテンソルの形状、サイズ、データタイプおよび他の情報を返すことです。 ここでは、rknn_matmul_ctxポインターとrknn_contextは同じデータ構造です。

<!-- source EN p30 unit 336 -->

| API | rknn_matmul_create |
| --- | --- |
| 説明 | 行列の乗算コンテキストを初期化します。 |
| パラメータ | rknn_matmul_ctx* ctx: マトリックスの乗算のコンテキスト ポインタ。 |
| パラメータ | rknn_matmul_info*情報:行列の乗算の指定情報構造へのポインタ。 |
| パラメータ | rknn_matmul_io_attr* io_attr: 行列の乗算入力と出力のテンソル属性構造へのポインタ。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p30 unit 337 -->

サンプル コード:

<!-- source EN p30 unit 338 -->

```c
rknn_matmul_info info;
memset(&info, 0, sizeof(rknn_matmul_info));
info.M = 4;
info.K = 64;
info.N = 32;
info.type = RKNN_INT8_MM_INT8_TO_INT32;
info.B_layout = RKNN_MM_LAYOUT_NORM;
info.AC_layout = RKNN_MM_LAYOUT_NORM;

rknn_matmul_io_attr io_attr;
memset(&io_attr, 0, sizeof(rknn_matmul_io_attr));

int ret = rknn_matmul_create(&ctx, &info, &io_attr);
if (ret < 0) {
   printf("rknn_matmul_create fail! ret=%d\n", ret);
   return -1;
}
```

<!-- source EN p30 unit 339 -->

### rknn_matmul_set_io_mem {#rknn_matmul_set_io_mem}

<!-- source EN p30 unit 340 -->

この関数は、行列の乗算操作のために入力/出力メモリを設定するために使用されます。この関数を呼び出す前に、まず、rknn_create_memインターフェイスによって作成されたrknn_tensor_mem構造ポインタを使用し、その後、rknn_matmul_tensor_attr関数で返されたマトリックスA、BまたはCのrknn_matmul_create構造ポインタと機能にそれを渡し、コンテキスト内の行列の乗算に入力および出力メモリを設定します。 この関数を呼び出す前に、行列Aと行列Bのデータがrknn_matmul_infoで設定されたメモリの配置に従って準備されるべきです。

<!-- source EN p30 unit 341 -->

| API | rknn_matmul_set_io_mem |
| --- | --- |
| 説明 | 行列の乗算のための入出力メモリを設定します。 |
| パラメータ | rknn_matmul_ctx ctx: マトリックスの乗算コンテキスト。 |
| パラメータ | rknn_tensor_mem* メモ: 記憶情報構造の段階から段階的に記憶するポインタ。 |
| パラメータ | rknn_matmul_tensor_attr* attr: 行列の乗算入力および出力の tensor 属性構造へのポインタ。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p30 unit 342 -->

サンプル コード:

<!-- source EN p31 unit 343 -->

```c
// Create A
rknn_tensor_mem* A = rknn_create_mem(ctx, io_attr.A.size);
if (A == NULL) {
  printf("rknn_create_mem fail!\n");
  return -1;
}
memset(A->virt_addr, 1, A->size);
rknn_matmul_io_attr io_attr;
memset(&io_attr, 0, sizeof(rknn_matmul_io_attr));

int ret = rknn_matmul_create(&ctx, &info, &io_attr);
if (ret < 0) {
  printf("rknn_matmul_create fail! ret=%d\n", ret);
  return -1;
}
// Set A
ret = rknn_matmul_set_io_mem(ctx, A, &io_attr.A);
if (ret < 0) {
  printf("rknn_matmul_set_io_mem fail! ret=%d\n", ret);
  return -1;
}
```

<!-- source EN p31 unit 344 -->

### rknn_matmul_set_core_mask {#rknn_matmul_set_core_mask}

<!-- source EN p31 unit 345 -->

この関数は、行列の乗算(RK3588 と RK3576 プラットフォームのみがサポート)で利用可能な NPU コアを設定するために使われます。この関数を呼び出す前に、rknn_matmul_create 関数を介して行列の乗算コンテキストを初期化する必要があります。この関数によって設定できるマスク値は、行列の乗算操作のパフォーマンスと効率を向上させるために使用するコアを指定します。

<!-- source EN p31 unit 346 -->

| API | rknn_matmul_set_core_mask |
| --- | --- |
| 説明 | 行列の乗算操作のためのNPUのコアマスクを設定します。 |
| パラメータ | rknn_matmul_ctx ctx: マトリックスの乗算コンテキスト。 |
| パラメータ | rknn_core_mask core_mask: 利用可能なNPUコアを指定するために使用される行列乗算操作のNPUコアマスク値。 マスクの各ビットはコアを表します。 対応するビットが1の場合、コアが利用可能であることを意味しています。そうしないと、コアが利用できなくなったこと(詳細なマスクの説明については、rknn_set_core_mask APIパラメーターを参照してください)。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p31 unit 347 -->

サンプル コード:

<!-- source EN p31 unit 348 -->

```c
rknn_matmul_set_core_mask(ctx, RKNN_NPU_CORE_AUTO);
```

<!-- source EN p31 unit 349 -->

### rknn_matmul_set_quant_params {#rknn_matmul_set_quant_params}

<!-- source EN p31 unit 350 -->

rknn_matmul_set_quant_paramsは各行列の量子化パラメータを設定し、量子化パラメータ設定の2つのメソッドをサポートしています。 Per-Channelの量子化とPer-Layerの量子化。 チャネルのパー・チャネルの量子化を使うと、rknn_quant_paramsのスケールおよびzpの配列の長さはNに等しいです。 パーレイヤーの量子化を使用する場合、rknn_quant_params のスケールと zp 配列は長さ1を持っています。 rknn_matmul_runの前にこのインターフェイスを呼び出して、すべてのマトリックスの量子化パラメータを設定します。 このインターフェイスが呼び出されていない場合、デフォルトのクオンタイズ方法は、Per-Layerの量子化、scale=1.0、zero_point=0です。

<!-- source EN p31 unit 351 -->

| API | rknn_matmul_set_quant_params |
| --- | --- |
| 説明 | 行列の量子化パラメータを設定します。 |
| パラメータ | rknn_matmul_ctx ctx: 行列の乗算コンテキスト。 |
| パラメータ | rknn_quant_params* パラメータ:行列の量子化パラメータ情報。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p31 unit 352 -->

サンプル コード:

<!-- source EN p32 unit 353 -->

```c
rknn_quant_params params_a;
memcpy(params_a.name, io_attr.A.name, RKNN_MAX_NAME_LEN);
params_a.scale_len = 1;
params_a.scale = (float *)malloc(params_a.scale_len * sizeof(float));
params_a.scale[0] = 0.2;
params_a.zp_len = 1;
params_a.zp = (int32_t *)malloc(params_a.zp_len * sizeof(int32_t));
params_a.zp[0] = 0;
rknn_matmul_set_quant_params(ctx, &params_a);
```

<!-- source EN p32 unit 354 -->

### rknn_matmul_get_quant_params {#rknn_matmul_get_quant_params}

<!-- source EN p32 unit 355 -->

rknn_matmul_get_quant_params は、rknn_matmul_type 型が RKNN_INT8_MM_INT8_TO_INT32 と Per-Channel の量子化モードと等しいときに使用され、スケール正規化後、行列 B のすべてのチャネルのスケール値を取得するために使用されます。得られたスケール値は、C のスケール値を得るために A の元のスケール値によって多岐に渡ります。行列 C が実質スケールを持たないとき、C のスケールをほぼ計算することができます。

<!-- source EN p32 unit 356 -->

| API | rknn_matmul_get_quant_params |
| --- | --- |
| 説明 | 行列Bの量子化パラメータを取得します。 |
| パラメータ | rknn_matmul_ctx ctx: 行列の乗算コンテキスト。 |
| パラメータ | rknn_quant_params* パラメータ: 行列Bの量化パラメータ情報。 |
| パラメータ | float* スケール: 行列 B のスケールポインター。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p32 unit 357 -->

サンプル コード:

<!-- source EN p32 unit 358 -->

```c
float b_scale;
rknn_matmul_get_quant_params(ctx, &params_b, &b_scale);
```

<!-- source EN p32 unit 359 -->

### rknn_matmul_create_dyn_shape (非推奨) {#rknn_matmul_create_dyn_shape-deprecated}

<!-- source EN p32 unit 360 -->

このインターフェイスは非推奨であり、代わりにrknn_matmul_create_dynamic_shapeインタフェースが使われています。

<!-- source EN p32 unit 361 -->

### rknn_matmul_create_dynamic_shape {#rknn_matmul_create_dynamic_shape}

<!-- source EN p32 unit 362 -->

rknn_matmul_create_dynamic_shapeは動的形状の行列の乗算コンテキストを作成するために使用されます。このインターフェイスは、rknn_matmul_info構造、形状の数と対応する形状配列に渡す必要があります。形状配列は複数のM、K、N値を記録します。成功した初期化後、すべての入力と出力のマトリックスの形状、サイズ、データタイプを含むrknn_matmul_io_attrの配列を取得します。現在、それは複数の異なるM、K、Nを設定のみをサポートしています。

<!-- source EN p32 unit 363 -->

| API | rknn_matmul_create_dynamic_shape |
| --- | --- |
| 説明 | 動的形状の行列の乗算のためのコンテキストを初期化します。 |
| パラメータ | rknn_matmul_ctx *ctx: 行列の乗算コンテキストポインタ。 |
| パラメータ | rknn_matmul_info*情報:マトリックスの乗算の指定情報構造のポインター。 それらの中、M、K、N は設定する必要はありません。 |
| パラメータ | int shape_num: 行列のコンテキストでサポートされている形状の数。 |
| パラメータ | rknn_matmul_shape dynamic_shapes[]:行列のコンテキストによって支えられる形の配列。 |
| パラメータ | rknn_matmul_io_attr io_attrs[]:行列の乗算入力と出力のテンソル属性構造配列。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p32 unit 364 -->

サンプル コード:

<!-- source EN p33 unit 365 -->

```c
const int shape_num = 2;
rknn_matmul_shape shapes[shape_num];
for (int i = 0; i < shape_num; ++i) {
  shapes[i].M = i+1;
  shapes[i].K = 64;
  shapes[i].N = 32;
}
rknn_matmul_io_attr io_attr[shape_num];
memset(io_attr, 0, sizeof(rknn_matmul_io_attr) * shape_num);

int ret = rknn_matmul_create_dynamic_shape(&ctx, &info, shape_num, shapes, io_attr);
if (ret < 0) {
  fprintf(stderr, " rknn_matmul_create_dynamic_shape fail! ret=%d\n", ret);
  return -1;
}
```

<!-- source EN p33 unit 366 -->

### rknn_matmul_set_dynamic_shape {#rknn_matmul_set_dynamic_shape}

<!-- source EN p33 unit 367 -->

行列の乗算で使用される特定の形状を指定するには、rknn_matmul_set_dynamic_shape が使用されます。動的な形状の行列の乗算コンテキストを作成した後、入力パラメータとして rknn_matmul_shape 構造の 1 つを選択し、このインターフェイスを呼び出して、操作に使用する形状を設定します。

<!-- source EN p33 unit 368 -->

| API | rknn_matmul_set_dynamic_shape |
| --- | --- |
| 説明 | 行列の乗算形状を設定します。 |
| パラメータ | rknn_matmul_ctx ctx: 行列の乗算コンテキスト。 |
| パラメータ | rknn_matmul_shape* 形状: 行列の乗算に使用する形状を指定します。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p33 unit 369 -->

サンプル コード:

<!-- source EN p33 unit 370 -->

```c
ret = rknn_matmul_set_dynamic_shape(ctx, &shapes[0]);
if (ret != 0) {
  fprintf(stderr, "rknn_matmul_set_dynamic_shapes fail!\n");
  return -1;
}
```

<!-- source EN p33 unit 371 -->

rknn_B_normal_layout_to_native_layout

<!-- source EN p33 unit 372 -->

rknn_B_normal_layout_to_native_layoutは、マトリクスB(KxN)の元の形状で配置されたデータを高性能データアレンジで整理したデータを変換するために使用されます。

<!-- source EN p33 unit 373 -->

| API | rknn_B_normal_layout_to_native_layout |
| --- | --- |
| 説明 | 元の形状から高性能形状まで、行列Bのデータ配列を変換します。 |
| パラメータ | void* B_input:元の形のマトリックスBのデータ ポインター。 |
| パラメータ | void* B_output:高性能の型マトリックスBのデータ ポインター。 |
| パラメータ | int K: 行数B. |
| パラメータ | int N: 行列Bの列の数。 |
| パラメータ | ドットsubN:rknn_matmul_io_attr構造のB.dims[2]と等しい。 |
| パラメータ | ドットsubK:rknn_matmul_io_attr構造のB.dims[3]と等しい。 |
| パラメータ | rknn_matmul_info*情報:行列の乗算のための情報structのポインタ。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p33 unit 374 -->

サンプル コード:

<!-- source EN p34 unit 375 -->

```c
int32_t subN = io_attr.B.dims[2];
int32_t subK = io_attr.B.dims[3];
rknn_B_normal_layout_to_native_layout(B_Matrix, B->virt_addr, K, N, subN, subK, &info);
```

<!-- source EN p34 unit 376 -->

### rknn_matmul_run {#rknn_matmul_run}

<!-- source EN p34 unit 377 -->

この関数は、行列の乗算操作を実行し、出力行列Cで結果を保存するために使われます。この関数を呼び出す前に、入力行列AとBはデータを最初に準備し、rknn_matmul_set_io_mem関数を介して入力バッファにそれらを設定する必要があります。出力行列Cは、出力行列をrknn_matmul_set_io_mem関数を介して出力バッファに設定し、出力行列のテンソル属性はrknn_matmul_create関数を介して取得します。

<!-- source EN p34 unit 378 -->

| API | rknn_matmul_run |
| --- | --- |
| 説明 | 行列の乗算操作を行います。 |
| パラメータ | rknn_matmul_ctx ctx: マトリックスの乗算コンテキスト。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p34 unit 379 -->

サンプル コード:

<!-- source EN p34 unit 380 -->

```c
int ret = rknn_matmul_run(ctx);
```

<!-- source EN p34 unit 381 -->

### rknn_matmul_destroy {#rknn_matmul_destroy}

<!-- source EN p34 unit 382 -->

この関数は、行列の乗算操作コンテキストを破壊し、関連するリソースを解放するために使われます。 rknn_matmul_create 関数によって作成された行列の乗算ポインタを使用して、この機能を破壊するために呼び出す必要があります。

<!-- source EN p34 unit 383 -->

| API | rknn_matmul_destroy |
| --- | --- |
| 説明 | 行列の乗算コンテキストを破壊します。 |
| パラメータ | rknn_matmul_ctx ctx: マトリックスの乗算コンテキスト。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p34 unit 384 -->

サンプル コード:

<!-- source EN p34 unit 385 -->

```c
int ret = rknn_matmul_destroy(ctx);
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
