---
layout: article
title: RKNN Runtime C API V2.5.0 — デバイス、コンテキスト、初期化フラグ
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-device-context
slug: rknn-v250-runtime-api-device-context
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — デバイス、コンテキスト、初期化フラグ | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — デバイス、コンテキスト、初期化フラグ | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-device-context/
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

<!-- source EN p13 unit 88 -->

## 5. .. 関数の参照 {#5-function-reference}

<!-- source EN p13 unit 89 -->

API 関数

<!-- source EN p13 unit 90 -->

RKNN C API は、以下の関数で分類されます。

<!-- source EN p13 unit 91 -->

| カテゴリ | 説明 |
| --- | --- |
| 5.1. . デバイスとコンテキスト | 実行時コンテキストの初期化と破壊、NPUコア構成。 |
| 5.2. . クエリ | クエリモデル属性、SDKバージョン、メモリ使用量、その他の情報。 |
| 5.3. . 推論実行 | 入力を設定し、推論を実行し、出力と動的形状の設定を取得します。 |
| 5.4. . テナーとメモリ | テンサーメモリの割り当て、リリース、同期およびユーザー定義のメモリ設定。 |
| ...... マトリックスの多重化 | マトリックスの乗算コンテキストの作成、メモリ設定、量子化パラメータおよび実行。 |
| 5.6. . カスタム オペレータ | カスタム演算子登録とオペレータ属性検索。 |

<!-- source EN p13 unit 92 -->

### 5.1. . デバイスとコンテキスト {#51-device-and-context}

<!-- source EN p13 unit 93 -->

実行時コンテキストの初期化と破壊、NPUコア構成。

<!-- source EN p13 unit 94 -->

### rknn_init {#rknn_init}

<!-- source EN p13 unit 95 -->

rknn_init初期化機能は、rknn_contextオブジェクトを作成し、RKNNモデルをロードし、フラグとrknn_init_extend構造に基づいて特定の初期化動作を実行することです。

<!-- source EN p13 unit 96 -->

| API | rknn_init |
| --- | --- |
| 説明 | rknn コンテキストを初期化します。 |
| パラメータ | rknn_context *context: rknn_contextオブジェクトのポインタ。 |
| パラメータ | void *model: RKNNモデルのバイナリデータ、RKNNモデルのパス。 パラメータサイズが0を超えると、モデルはバイナリデータを表します。パラメータサイズが0と等しい場合、モデルはRKNNモデルパスを表します。 |
| パラメータ | uint32_tサイズ:バイナリデータにモデルが保存されると、モデルのサイズを示します。 パスとしてモデルが与えられたときのサイズは0です。 |
| パラメータ | uint32_t フラグ:初期化フラグ、デフォルト初期化の動作は 0 に設定する必要があります。 |
| パラメータ | rknn_init_extend:特定の初期化中に拡張情報。 現時点で無効な状態です。これはNULLに渡される必要があります。 共有重量を使うと、別のrknn_contextのポインタを別のモデルに渡す必要があります。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p13 unit 97 -->

サンプル コード:

<!-- source EN p13 unit 98 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
```

<!-- source EN p13 unit 99 -->

各初期化フラグは、次の通り説明されます。

<!-- source EN p13 unit 100 -->

RKNN_FLAG_PRIOR_HIGH: 優先コンテキストを優先します。

<!-- source EN p13 unit 101 -->

RKNN_FLAG_PRIOR_MEDIUM:中優先コンテキストを設定します。

<!-- source EN p13 unit 102 -->

RKNN_FLAG_PRIOR_LOW: 優先度の高いコンテキストを設定します。

<!-- source EN p13 unit 103 -->

RKNN_FLAG_ASYNC_MASK:非同期モード。 有効化すると、rknn_outputs_getは、以前のフレームの結果を直接取得するので、あまりにも長くブロックしません。これにより、rknn_outputs_getのコストでフレームレートを単一スレッドモードで増加させることができます。 マルチスレッドモードでは、このモードを有効にする必要はありません。

<!-- source EN p13 unit 104 -->

RKNN_FLAG_COLLECT_PERF_MASK: 実行時にネットワークの各レイヤーの時間に問い合わせるために使用されます。

<!-- source EN p14 unit 105 -->

RKNN_FLAG_MEM_ALLOC_OUTSIDE: ユーザが割り当てられているモデルの入力、出力、重量、および中間のテンソルの記憶を示すのに使用されています。 主に2つの機能があります:

<!-- source EN p14 unit 106 -->

1) メモリは、システム全体の全体の全体の配置を容易にするユーザが割り当てられます。

<!-- source EN p14 unit 107 -->

2) 特に記憶再使用のために使用される、RV1106/RV1103/RV1106B/RV1103B/RK2118のような状態のためメモリは非常に堅くです。

<!-- source EN p14 unit 108 -->

A型とモデルB型が2つあると仮定します。 これら2つのモデルはシリーズで動作するように設計されているため、2つのモデルの中間のテンソルのメモリを再利用できます。 サンプルコードは以下の通りです。

<!-- source EN p14 unit 109 -->

```c
rknn_context ctx_a, ctx_b;

rknn_init(&ctx_a, model_path_a, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_a, RKNN_QUERY_MEM_SIZE, &mem_size_a, sizeof(mem_size_a));

rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_b, RKNN_QUERY_MEM_SIZE, &mem_size_b, sizeof(mem_size_b));

max_internal_size = MAX(mem_size_a.total_internal_size, mem_size_b.total_internal_size);
internal_mem_max = rknn_create_mem(ctx_a, max_internal_size);

internal_mem_a = rknn_create_mem_from_fd(ctx_a, internal_mem_max->fd,
      internal_mem_max->virt_addr, mem_size_a.total_internal_size, 0);
rknn_set_internal_mem(ctx_a, internal_mem_a);

internal_mem_b = rknn_create_mem_from_fd(ctx_b, internal_mem_max->fd,
      internal_mem_max->virt_addr, mem_size_b.total_internal_size, 0);
rknn_set_internal_mem(ctx_b, internal_mem_b);
```

<!-- source EN p14 unit 110 -->

RKNN_FLAG_SHARE_WEIGHT_MEM:別のモデルの重量を共有するのに使用されて重量。 主に可変長モデル入力をシミュレートするために使用しました(RKNPUランタイムライブラリバージョンが1.5.0以上である後、この関数は動的形状機能に置き換えられます)。 例えば、いくつかのスピーチモデルでは入力長さが可変的ですが、NPUは可変長入力をサポートできないため、異なる解像度で複数のRKNNモデルを生成する必要があります。 それらの中、RKNNモデルが1個だけ、重量を持たずに、他のRKNNモデルも重量を持たない。 太りすぎなRKNNモデルを初期化する際に、このフラグを使うと、現在のコンテキストが完全なRKNNモデルの重みを共有できます。 AとBの解像度を2機種で要求すると仮定すると、以下の手順で利用プロセスが行われます。

<!-- source EN p14 unit 111 -->

1) RKNN-Toolkit2 を使用して、解像度 A でモデルを生成する。

<!-- source EN p14 unit 112 -->

2) RKNN-Toolkit2 を使用して、解像度Bでモデルを重量なしで生成します。 rknn.config() では、remove_weight は True に設定します。 主目的はモデルBのサイズを減らすことです。

<!-- source EN p14 unit 113 -->

3) ボード上で、モデルAを初期化します。

<!-- source EN p14 unit 114 -->

4) RKNN_FLAG_SHARE_WEIGHT_MEMの旗を通したモデルBを初期化します。

<!-- source EN p14 unit 115 -->

5) 他は元の方法で使用されるべきです。 ボード参照コードは以下の通りです。

<!-- source EN p14 unit 116 -->

```c
rknn_context ctx_a, ctx_b;
rknn_init(&ctx_a, model_path_a, 0, 0, NULL);

rknn_init_extend extend;
extend.ctx = ctx_a;
rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_SHARE_WEIGHT_MEM, &extend);
```

<!-- source EN p14 unit 117 -->

RKNN_FLAG_FENCE_IN_OUTSIDE: フェンスを外から送ります。

<!-- source EN p14 unit 118 -->

RKNN_FLAG_FENCE_OUT_OUTSIDE: 内側からフェンスfdを取得します。

<!-- source EN p14 unit 119 -->

RKNN_FLAG_COLLECT_MODEL_INFO_ONLY: 空のコンテキストを初期化するために使われます。 モデルは、重量メモリの合計サイズと中間のテンソルの合計サイズをクエリするためにrknn_queryインターフェイスを呼び出すことができますが、推論を実行することはできません。

<!-- source EN p14 unit 120 -->

RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE: ユーザがモデルの中間のテンソルが割り当てられていることを指示します。 複数のモデル間の中間のテンソルのメモリを管理し、再使用するのにユーザーによってよく使われます。

<!-- source EN p15 unit 121 -->

RKNN_FLAG_EXECUTE_FALLBACK_PRIOR_DEVICE_GPU: NPU がサポートしていないすべてのレイヤーが GPU 上で実行するのを好むことを示しますが、GPU 上で実行することが保証されていません。 実際の実行バックエンドデバイスは、オペレータのランタイム サポートに依存します。

<!-- source EN p15 unit 122 -->

RKNN_FLAG_ENABLE_SRAM: 中間のテンソルの記憶がSRAMに可能な限り割り当てられていることを示します;

<!-- source EN p15 unit 123 -->

RKNN_FLAG_SHARE_SRAM: 別のコンテキストのSRAMメモリアドレス空間を共有しようとする現在のコンテキストで使用されます。 現在のコンテキストが初期化されると、RKNN_FLAG_ENABLE_SRAMフラグが有効になっている必要があります。

<!-- source EN p15 unit 124 -->

RKNN_FLAG_DISABLE_PROC_HIGH_PRIORITY: 現在のコンテキストがデフォルトのプロセス優先度を使用することを指示します。このフラグが設定されていない場合は、プロセスの素晴らしい値が-19です。

<!-- source EN p15 unit 125 -->

RKNN_FLAG_DISABLE_FLUSH_INPUT_MEM_CACHE:ランタイムは入力のテンソルキャッシュをフラッシュしません。ユーザーは、入力テンソルがrknn_runを呼び出す前にキャッシュをフラッシュしていることを確認してください。

<!-- source EN p15 unit 126 -->

RKNN_FLAG_DISABLE_FLUSH_OUTPUT_MEM_CACHE: 実行時間は、出力のテンソルキャッシュを積極的にクリアしません。 この場合、output_mem->virt_addr への直接アクセスで、ユーザーはキャッシュの一貫性の問題につながることができます。 ユーザーがoutput_mem->virt_addrを使うつもりなら、キャッシュをリフレッシュするためにrknn_mem_sync(ctx、mem、RKNN_MEMORY_SYNC_FROM_DEVICE)を利用する必要があります。 出力データはGPUやRGAでアクセスする場合など、CPUから出力データがアクセスされていない場合に使用されます。

<!-- source EN p15 unit 127 -->

RKNN_FLAG_MODEL_BUFFER_ZERO_COPY: これは、rknn_initインターフェイスの着信モデルバッファが、rknn_create_memまたはrknn_create_mem2インタフェースによって割り当てられたメモリであり、モデルバッファはランタイム内のメモリ占有を減らすために一度コピーする必要はありませんが、ユーザーは、モデルメモリがコンテキストが破壊される前に有効であることを確認する必要があります。 そして、コンテキストを破壊した後にメモリが無料です。 コンテキストを初期化するとき、rknn_init はインターフェイスの rknn_init_extend パラメータで、real_model_offset、real_model_size、model_buffer_fd、model_buffer_flags rknn_tensor_mem は rknn_create_mem2 インターフェイスに基づいて返されます。

<!-- source EN p15 unit 128 -->

RKNN_MEM_FLAG_ALLOC_NO_CONTEXT: rknn_create_mem2 インターフェイスを使用してメモリを割り当てるとき、このフラグを設定した後、ctx パラメータは 0 または NULL であることができます。 そのため、ユーザーは、コンテキストを初期化する前に NPU ドライバーによって割り当てられたメモリを取得でき、返されたメモリ構造は rknn_destroy_mem インターフェイスを使用してリリースされ、リリースされたインターフェースは、任意のコンテキストをパラメーターとして使用できます。 以下のような例のコード:

<!-- source EN p15 unit 129 -->

```c
  rknn_tensor_mem* model_mem = rknn_create_mem2(ctx, model_size, RKNN_MEM_FLAG_ALLOC_NO_CONTEXT);
  memcpy(model_mem->virt_addr, model_data, model_size);
  rknn_init_extend init_ext;
  memset(&init_ext, 0, sizeof(rknn_init_extend));
  init_ext.real_model_offset = 0;
  init_ext.real_model_size = model_size;
  init_ext.model_buffer_fd = model_mem->fd;
  init_ext.model_buffer_flags = model_mem->flags;
  int ret = rknn_init(&ctx, model_mem->virt_addr, model_size, RKNN_FLAG_MODEL_BUFFER_ZERO_COPY,
&init_ext);

  // do rknn inference...

  rknn_destroy_mem(ctx, model_mem);
  rknn_destroy(ctx);
```

<!-- source EN p15 unit 130 -->

### rknn_set_core_mask {#rknn_set_core_mask}

<!-- source EN p15 unit 131 -->

この関数は、NPU 内で実行される特定のコアを設定します。現在、RK3588 と RK3576 でのみ動作します。単一のコア NPU アーキテクチャでプラットフォームに設定されている場合、エラーコードを返します。

<!-- source EN p15 unit 132 -->

| API | rknn_set_core_mask |
| --- | --- |
| 説明 | NPU のコアをセットします。 |
| パラメータ | rknn_context コンテキスト: rknn コンテキストのオブジェクト。 |
| パラメータ | rknn_core_mask core_mask:NPUのコア設定の仕様。 それは次の選択を持っています: RKNN_NPU_CORE_AUTO : 自動モードを参照して、それはNPUの内側のアイドルコアを選択することを意味する; RKNN_NPU_CORE_0 : NPU0コアで実行します。 RKNN_NPU_CORE_1: NPU1コアで実行する。 RKNN_NPU_CORE_2: NPU2コアで実行する。 RKNN_NPU_CORE_0_1:NPU0とNPU1コアを同時に実行する。 RKNN_NPU_CORE_0_1_2:NPU0、NPU1とNPU2の両方で同時に実行。 RKNN_NPU_CORE_ALL:プラットフォームに応じてNPUコアのすべてで実行します。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p16 unit 134 -->

```c
rknn_context ctx;
rknn_core_mask core_mask = RKNN_NPU_CORE_0;
int ret = rknn_set_core_mask(ctx, core_mask);
```

<!-- source EN p16 unit 135 -->

マルチコアモード(RKNN_NPU_CORE_0_1とRKNN_NPU_CORE_0_1_2を有効にするとき)の場合、次のオプスはより良い加速を持っています: Conv、DepwiseConvolution、Add、Concat、Relu、Clip、Relu6、StresholdedRelu。 Prelu、LeakyRelu。 ほかのタイプのオペは、コア0にフォールバックして実行を継続します。 将来のアップデートでは、プールやConvTranpのようないくつかのオプスがサポートされます。

<!-- source EN p16 unit 136 -->

### rknn_set_batch_core_num {#rknn_set_batch_core_num}

<!-- source EN p16 unit 137 -->

rknn_set_batch_core_num は、マルチバッチ RKNN モデルの NPU コア数 (RKNN ツールキット2 変換中に 1 を超える rknn_batch_size を設定することでエクスポートされたモデル) を指定します。この機能は、RK3588 と RK3576 プラットフォームのみをサポートしています。

<!-- source EN p16 unit 138 -->

| API | rknn_set_batch_core_num |
| --- | --- |
| 説明 | 複数のバッチRKNNモデルの実行にNPUコア数を設定します。 |
| パラメータ | rknn_context コンテキスト: rknn コンテキストのオブジェクト。 |
| パラメータ | int core_num: 実行するコアの数を指定します。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p16 unit 139 -->

サンプル コード:

<!-- source EN p16 unit 140 -->

```c
rknn_context ctx;
int ret = rknn_set_batch_core_num(ctx, 2);
```

<!-- source EN p16 unit 141 -->

### rknn_dup_context {#rknn_dup_context}

<!-- source EN p16 unit 142 -->

rknn_dup_contextは同じモデルを参照する新しいコンテキストオブジェクトを作成します。新しいコンテキストは、複数のスレッドで同じモデルを実行する際にモデルの重みが再使用される必要がある状態に役立ちます(RV1106/RV1103/RV1106B/RV1103B/RK2118)。

<!-- source EN p16 unit 143 -->

| API | rknn_dup_context |
| --- | --- |
| 説明 | 同じモデルのコンテクストを新規作成し、モデルの重みを再利用します。 |
| パラメータ | rknn_context *context_in:rknn_contextオブジェクトのポインタ。 関数が呼び出された後、入力コンテキストの obejct は初期化されます。 |
| パラメータ | rknn_context *context_out: この新しい作成したオブジェクトに関する情報が返されるrknn_context出力オブジェクトのポインタ。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p16 unit 144 -->

サンプル コード:

<!-- source EN p17 unit 145 -->

```c
rknn_context ctx_in;
rknn_context ctx_out;
int ret = rknn_dup_context(&ctx_in, &ctx_out);
```

<!-- source EN p17 unit 146 -->

### rknn_destroy {#rknn_destroy}

<!-- source EN p17 unit 147 -->

rknn_context とその関連リソースを解放するために使用される機能です。

<!-- source EN p17 unit 148 -->

| API | rknn_destroy |
| --- | --- |
| 説明 | rknn_contextオブジェクトとその関連リソースを破壊します。 |
| パラメータ | rknn_context コンテキスト: 破壊されるつもりである rknn_context オブジェクト。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p17 unit 149 -->

サンプル コード:

<!-- source EN p17 unit 150 -->

```c
rknn_context ctx;
int ret = rknn_destroy(ctx);
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
