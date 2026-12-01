---
layout: article
title: RKNN Runtime C API V2.5.0 — テンソルメモリ割り当てと同期
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-tensor-memory
slug: rknn-v250-runtime-api-tensor-memory
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — テンソルメモリ割り当てと同期 | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — テンソルメモリ割り当てと同期 | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-tensor-memory/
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

<!-- source EN p25 unit 279 -->

### 5.4. . テナーとメモリ {#54-tensor-and-memory}

<!-- source EN p25 unit 280 -->

テンサーメモリの割り当て、リリース、同期およびユーザー定義のメモリ設定。

<!-- source EN p25 unit 281 -->

### rknn_create_mem_from_phys {#rknn_create_mem_from_phys}

<!-- source EN p25 unit 282 -->

ユーザーがNPUのメモリを割り当てたい場合、rknn_create_mem_from_phys機能はrknn_tensor_mem構造を作成し、ポインタを返すことができます。 この機能は、物理的なアドレス、仮想アドレス、サイズ、およびrknn_tensor_mem構造への外部メモリに関連する情報を渡します。

<!-- source EN p25 unit 283 -->

| API | rknn_create_mem_from_phys |
| --- | --- |
| 説明 | rknn_tensor_mem構造を作成し、物理アドレスを介してメモリを割り当てます。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | uint64_t phys_addr: バッファの物理的なアドレス。 |
| パラメータ | *virt_addr: バッファの仮想アドレス、fdに対応するメモリの開始アドレスです。 |
| パラメータ | uint32_tのサイズ:緩衝のサイズ。 |
| 戻る | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |

<!-- source EN p25 unit 284 -->

サンプル コード:

<!-- source EN p25 unit 285 -->

```c
//suppose we have got buffer information as input_phys, input_virt and size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem_from_phys(ctx, input_phys, input_virt, size);
```

<!-- source EN p25 unit 286 -->

### rknn_create_mem_from_fd {#rknn_create_mem_from_fd}

<!-- source EN p25 unit 287 -->

ユーザーがNPUのメモリを割り当てたい場合、rknn_create_mem_from_fdはrknn_tensor_mem構造を作成し、ポインタを返します。この機能はファイル記述子、論理アドレスおよびサイズで満たされ、外部メモリに関連する情報はrknn_tensor_mem構造に割り当てられます。

<!-- source EN p26 unit 288 -->

| API | rknn_create_mem_from_fd |
| --- | --- |
| 説明 | rknn_tensor_mem構造を作成し、ファイル記述子を通してメモリを割り当てます。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | int32_t fd: バッファのファイル記述子。 |
| パラメータ | *virt_addr: バッファの仮想アドレス、fd の先頭を示します。 |
| パラメータ | uint32_tのサイズ:緩衝のサイズ。 |
| パラメータ | int32_tオフセット:ファイル記述子と仮想アドレスに対応するオフセット。 |
| 戻る | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |

<!-- tensor-memory-source-difference:start -->

**出典差:**中国語PDF、ページ25、`void virt_addr`としてこのパラメータを書いて、その説明の最後に`*`を配置します。英語PDF、ページ26、`void *virt_addr`を書きます。 表は、対応するソースの文言を保持します。 これは、認証された API 宣言ではなく、ソース型の表記の矛盾です。使用前に実際の V2.5.0 SDK ヘッダを確認してください。

<!-- tensor-memory-source-difference:end -->

<!-- source EN p26 unit 289 -->

サンプル コード:

<!-- source EN p26 unit 290 -->

```c
//suppose we have got buffer information as input_fd, input_virt and size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem_from_fd(ctx, input_fd, input_virt, size, 0);
```

<!-- source EN p26 unit 291 -->

### rknn_create_mem {#rknn_create_mem}

<!-- source EN p26 unit 292 -->

ユーザーがNPUで直接使用できるメモリを割り当てたい場合、rknn_create_mem関数は、ユーザが指定したメモリサイズを割り当て、rknn_tensor_mem構造を返すことができます。

<!-- source EN p26 unit 293 -->

| API | rknn_create_mem |
| --- | --- |
| 説明 | 実行時に内部でrknn_tensor_mem構造を作成し、メモリを割り当てます。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | uint32_tのサイズ:緩衝のサイズ。 |
| 戻る | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |

<!-- source EN p26 unit 294 -->

サンプル コード:

<!-- source EN p26 unit 295 -->

```c
//suppose we have got buffer size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem(ctx, size);
```

<!-- source EN p26 unit 296 -->

rknn_create_mem2

<!-- source EN p26 unit 297 -->

ユーザーがNPUで直接使用できるメモリを割り当てたい場合、rknn_create_mem2関数は、ユーザが指定したメモリサイズとメモリタイプを割り当て、rknn_tensor_mem構造を返すことができます。

<!-- source EN p26 unit 298 -->

| API | rknn_create_mem2 |
| --- | --- |
| 説明 | 実行時に内部でrknn_tensor_mem構造を作成し、メモリを割り当てます。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | uint64_tのサイズ:緩衝のサイズ。 |
| パラメータ | uint64_t alloc_flags: 割り当てられたメモリがキャッシュ可能かどうかを制御します。 RKNN_FLAG_MEMORY_CACHEABLE: キャッシュ可能なメモリを作成します。 RKNN_FLAG_MEMORY_NON_CACHEABLE: キャッシュできないメモリを作成。 RKNN_FLAG_MEMORY_FLAGS_DEFAULT:RKNN_FLAG_MEMORY_CACHEABLE RKNN_FLAG_MEMORY_TRY_ALLOC_SRAM:SRAMのメモリを割り当てる権利;SRAMが十分でなければ、DRAMの残りのメモリを割り当てます。 |
| 戻る | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |

<!-- source EN p26 unit 299 -->

rknn_create_mem2とrknn_create_memの主な違いは、rknn_create_mem2がalloc_flagsをもたらすことです。これは、割り当てられたメモリがキャッシュ可能かどうかを指定できます。ただし、rknn_create_memは指定できません。デフォルトはキャッシュ可能です。

<!-- source EN p26 unit 300 -->

サンプル コード:

<!-- source EN p27 unit 301 -->

```c
//suppose we have got buffer size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem2(ctx, size, RKNN_FLAG_MEMORY_NON_CACHEABLE);
```

<!-- source EN p27 unit 302 -->

### rknn_destroy_mem {#rknn_destroy_mem}

<!-- source EN p27 unit 303 -->

rknn_destroy_mem は、rknn_tensor_mem 構造を破壊します。ただし、ユーザが割り当てるメモリは手動で解放する必要があります。

<!-- source EN p27 unit 304 -->

| API | rknn_destroy_mem |
| --- | --- |
| 説明 | 破壊的な rknn_tensor_mem 構造。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p27 unit 305 -->

サンプル コード:

<!-- source EN p27 unit 306 -->

```c
rknn_tensor_mem* input_mems [1];
int ret = rknn_destroy_mem(ctx, input_mems[0]);
```

<!-- source EN p27 unit 307 -->

### rknn_set_weight_mem {#rknn_set_weight_mem}

<!-- source EN p27 unit 308 -->

ユーザがネットワークの重みに対して割り当てられたメモリがある場合、対応するrknn_tensor_mem構造を初期化した後、NPUはrknn_set_weight_mem関数を介してメモリを使用することができます。この機能は、rknn_runを呼び出す前に呼び出される必要があります。

<!-- source EN p27 unit 309 -->

| API | rknn_set_weight_mem |
| --- | --- |
| 説明 | 重み記憶情報を含むrknn_tensor_mem構造をセットアップします。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p27 unit 310 -->

サンプル コード:

<!-- source EN p27 unit 311 -->

```c
rknn_tensor_mem* weight_mems [1];
int ret = rknn_set_weight_mem(ctx, weight_mems[0]);
```

<!-- source EN p27 unit 312 -->

### rknn_set_internal_mem {#rknn_set_internal_mem}

<!-- source EN p27 unit 313 -->

ユーザがネットワーク内の内部のテンソルに対して割り当てられたメモリがある場合、対応するrknn_tensor_mem構造を初期化した後、NPUはrknn_set_internal_mem関数を介してメモリを使用することができます。 この機能は、rknn_runを呼び出す前に呼び出される必要があります。

<!-- source EN p27 unit 314 -->

| API | rknn_set_internal_mem |
| --- | --- |
| 説明 | ネットワーク内の内部のテンソルメモリ情報を含むrknn_tensor_mem構造を設定します。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | rknn_tensor_mem*: テンサー記憶情報構造へのポインタ。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p27 unit 315 -->

サンプル コード:

<!-- source EN p27 unit 316 -->

```c
rknn_tensor_mem* internal_tensor_mems [1];
int ret = rknn_set_internal_mem(ctx, internal_tensor_mems[0]);
```

<!-- source EN p28 unit 317 -->

### rknn_set_io_mem {#rknn_set_io_mem}

<!-- source EN p28 unit 318 -->

ユーザがネットワーク内の入出力テンソルに対して、対応するrknn_tensor_mem構造を初期化した後に、NPUはrknn_set_io_mem関数を介してメモリを使用することができます。 rknn_run を呼び出す前にこの関数を呼び出す必要があります。 このインターフェイスは、ゼロコピーAPIに所属しています。 入力/出力のテンソルメモリは、実行時間(rknn_create_mem経由)または外部に割り当てることができます(rknn_create_mem_from_fd / rknn_create_mem_from_phys経由)。 rknn_initと同様に、rknn_set_io_memは、rknn_runが繰り返し呼ばれることができるのは最初から一度だけ呼び出す必要があります。

<!-- source EN p28 unit 319 -->

| API | rknn_set_io_mem |
| --- | --- |
| 説明 | ネットワーク内の入力/出力のテンソルメモリ情報を含むrknn_tensor_mem構造を設定します。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | rknn_tensor_mem*: テンサー記憶情報構造へのポインタ。 |
| パラメータ | rknn_tensor_attr *:入力または出力のテンソルバッファの属性。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p28 unit 320 -->

使用法のノート:

<!-- source EN p28 unit 321 -->

1. rknn_tensor_attr は、rknn_query インターフェイスで取得する必要があります。 ゼロコピー API では、入力/出力属性は、RKNN_QUERY_NATIVE_INPUT_ATTR/RKNN_QUERY_NATIVE_OUTPUT_ATTR (RKNN_QUERY_INPUT_ATTR/RKNN_QUERY_OUTPUT_ATTR ではなく) で、NPU ハードウェアの最も効率的なレイアウトとタイプを取得する必要があります。

<!-- source EN p28 unit 322 -->

2. 入力/出力メモリを作成する場合、 queried レイアウトとタイプが変更されなければ、size_with_stride で直接メモリサイズを割り当てます。 レイアウトとタイプが変更されている場合は、変更されたサイズ(例えば、出力データ型が int8 から float32 に変更されると、元のサイズが 4 回に変更される必要があります。 n_elems * sizeof(float) の仕様です。

<!-- source EN p28 unit 323 -->

3. 入力データは、クエリされたレイアウトや変更されたレイアウトに応じて配置する必要があります。 例えば、入力レイアウトが NHWC の場合、NHWC として指定します。 pass_through=1 の場合、幅は w_stride で整列する必要があるでしょう。

<!-- source EN p28 unit 324 -->

4. 推論後、出力メモリ情報をrknn_tensor_mem構造から読みます。外部に割り当てられたメモリのために、キャッシュは割り当てられたメモリタイプに関連付けられたインタフェースを介してフラッシュする必要があります。

<!-- source EN p28 unit 325 -->

サンプル コード:

<!-- source EN p29 unit 326 -->

```c
// Zero-copy API: query native attributes -> modify type/layout -> allocate memory -> set input/output memory
rknn_tensor_attr input_attrs[1], output_attrs[1];
rknn_tensor_mem* input_mems[1];
rknn_tensor_mem* output_mems[1];

memset(input_attrs, 0, sizeof(input_attrs));
input_attrs[0].index = 0;
rknn_query(ctx, RKNN_QUERY_NATIVE_INPUT_ATTR, &(input_attrs[0]), sizeof(rknn_tensor_attr));
// The default input type is int8 (normalize and quantize need to be computed outside);
// if uint8 is set, normalize and quantize will be fused into the NPU
input_attrs[0].type = RKNN_TENSOR_UINT8;
// The default fmt is NHWC, and the NPU only supports NHWC input in zero-copy mode
input_attrs[0].fmt = RKNN_TENSOR_NHWC;
input_mems[0] = rknn_create_mem(ctx, input_attrs[0].size_with_stride);
// Copy input data to input_mems[0]->virt_addr ...

memset(output_attrs, 0, sizeof(output_attrs));
output_attrs[0].index = 0;
rknn_query(ctx, RKNN_QUERY_NATIVE_OUTPUT_ATTR, &(output_attrs[0]), sizeof(rknn_tensor_attr));
// The default output type depends on the model; float32 is required here to compute top5
output_attrs[0].type = RKNN_TENSOR_FLOAT32;
output_mems[0] = rknn_create_mem(ctx, output_attrs[0].n_elems * sizeof(float));

// Set input/output memory
ret = rknn_set_io_mem(ctx, input_mems[0], &input_attrs[0]);
ret = rknn_set_io_mem(ctx, output_mems[0], &output_attrs[0]);

// Run inference
ret = rknn_run(ctx, NULL);
// Read the output result from output_mems[0]->virt_addr ...
```

<!-- source EN p29 unit 327 -->

### rknn_mem_sync {#rknn_mem_sync}

<!-- source EN p29 unit 328 -->

rknn_create_mem 関数によって作成されたメモリは、デフォルトでキャッシュ可能なフラグを持っています。キャッシュ可能なフラグで作成されるメモリでは、CPU と NPU が同時に使用している場合、キャッシュの動作はデータ一貫性の問題を引き起こします。このインターフェイスは、このメモリ内の CPU と NPU がアクセスしたデータを一貫性のある状態に保つために、キャッシュ可能なフラグで作成したメモリを同期させるために使用されます。

<!-- source EN p29 unit 329 -->

| API | rknn_mem_sync |
| --- | --- |
| 説明 | CPUキャッシュとDDRデータを同期 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
| パラメータ | rknn_tensor_mem* メモ: テンソルメモリ情報構造ポインタ。 |
| パラメータ | rknn_mem_sync_modeモード: 爽やかなCPUキャッシュとDDRデータ用のモードを示します。 RKNN_MEMORY_SYNC_TO_DEVICE: CPU キャッシュデータを DDR に同期させることを指示します。 このモードは通常、NPUがCPUがメモリに書き込みした後に同じメモリにアクセスする前に、キャッシュバックにデータを書き込みするために使われます。 RKNN_MEMORY_SYNC_FROM_DEVICE: DDR データを CPU キャッシュに同期させることを指示します。 メモリにNPUが書き込みした後に通常使われます。 このモードを使用して、CPUが同じメモリにアクセスし、CPUがDDRからデータを再読み込みする次回の時にキャッシュデータを無効にします。 RKNN_MEMORY_SYNC_BIDIRECTIONAL: CPU キャッシュデータを DDR に同期し、CPU が DDR からデータを再読み込みするという指示を示します。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p29 unit 330 -->

サンプル コード:

<!-- source EN p29 unit 331 -->

```c
ret =rknn_mem_sync(ctx, &outputs[0].mem,
RKNN_MEMORY_SYNC_FROM_DEVICE);
if (ret < 0) {
   fprintf(stderr, " rknn_mem_sync error! ret=%d\n", ret);
   return -1;
}
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
