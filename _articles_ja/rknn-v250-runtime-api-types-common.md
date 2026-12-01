---
layout: article
title: RKNN Runtime C API V2.5.0 — ステータスコード、テンソル、メモリ、拡張タイプ
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-types-common
slug: rknn-v250-runtime-api-types-common
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — ステータスコード、テンソル、メモリ、拡張タイプ | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — ステータスコード、テンソル、メモリ、拡張タイプ | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-types-common/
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

<!-- source EN p36 unit 399 -->

## 6. .. タイプ 参照 {#6-type-reference}

<!-- source EN p36 unit 400 -->

### 6.1. . ステータスコード {#61-status-codes}

<!-- source EN p36 unit 401 -->

RKNN API の戻りコードは、次の表に示すように定義されます。

<!-- source EN p36 unit 402 -->

| エラーコード | 新着情報 |
| --- | --- |
| RKNN_SUCC(0) | 実行は成功しています。 |
| RKNN_ERR_FAIL (-1) | 実行エラー。 |
| RKNN_ERR_TIMEOUT (-2) | 実行時間アウト。 |
| RKNN_ERR_DEVICE_UNAVAILABLE (-3) | NPU デバイスは使用できません。 |
| RKNN_ERR_MALLOC_FAIL (-4) | メモリ割り当てが失敗しました。 |
| RKNN_ERR_PARAM_INVALID (-5) | パラメータエラー。 |
| RKNN_ERR_MODEL_INVALID (-6) | RKNNモデルが無効です。 |
| RKNN_ERR_CTX_INVALID (-7) | rknn_contextは無効です。 |
| RKNN_ERR_INPUT_INVALID (-8) | rknn_input オブジェクトは無効です。 |
| RKNN_ERR_OUTPUT_INVALID (-9) | rknn_output オブジェクトは無効です。 |
| RKNN_ERR_DEVICE_UNMATCH (-10) | バージョンは一致しません。 |
| RKNN_ERR_INCOMPATILE_PRE_COMPILE_MODEL (-11) | このRKNNモデルは、pre_compileモードを使用しますが、現在のドライバと互換性がありません。 |
| RKNN_ERR_INCOMPATILE_OPTIMIZATION_LEVEL_VERSION (-12) | 最適化レベルモードは、現在のドライバと互換性がないRKNNモデルです。 |
| RKNN_ERR_TARGET_PLATFORM_UNMATCH (-13) | 現在のプラットフォームでは対応しておりません。 |
| RKNN_ERR_KEY_INVALID (-14) | 復号化キーの封筒は無効か、または解析できません。 |
| RKNN_ERR_DECRYPT_FAILED (-15) | モデルまたはキー封筒の復号化が失敗しました。 |
| RKNN_ERR_SOC_BIND_FAILED (-16) | 現在のSoCプラットフォームは、任意の境界プラットフォーム(SoCバインド障害)と一致しません。 |

<!-- source EN p36 unit 403 -->

### 6.2. . 共通の構造 {#62-common-structures}

<!-- source EN p36 unit 404 -->

### rknn_sdk_version {#rknn_sdk_version}

<!-- source EN p36 unit 405 -->

RKNN SDKのバージョン情報を示すために、rknn_sdk_version の構造が使われています。以下の表は定義を示しています。

<!-- source EN p36 unit 406 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| api_version | 文字[] | SDK API のバージョン情報 |
| drv_version | 文字[] | SDK ドライバーバージョン情報 |

<!-- source EN p36 unit 407 -->

### rknn_input_output_num {#rknn_input_output_num}

<!-- source EN p36 unit 408 -->

構造 rknn_input_output_num は入力と出力のテスタの数を表します、次のテーブルは定義を示します。

<!-- source EN p36 unit 409 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| n_input | uint32_t | 入力テンソルの数。 |
| n_output | uint32_t | 出力のテンソルの数。 |

<!-- source EN p36 unit 410 -->

### rknn_input_range {#rknn_input_range}

<!-- source EN p37 unit 411 -->

構造 rknn_input_range は入力サポート形状リスト情報を表しています。入力インデックス、サポートされている形状の数、データレイアウトフォーマット、名前、形状リストが含まれています。特定の構造の定義は、次の表に示されています。

<!-- source EN p37 unit 412 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| インデックス | uint32_t | 入力のインデックス位置。 |
| shape_number | uint32_t | RKNNモデルでサポートされている入力形状の数です。 |
| フィードバック | rknn_tensor_format | 形状に対応したデータレイアウトフォーマット |
| 名前 | 文字[] | 入力の名前。 |
| dyn_range | uint32_t[][] | 複数の形状配列を含む2次元配列で、形状を最初に保存します。 |
| n_dims | uint32_t | 各形状配列の有効な寸法の数。 |

<!-- source EN p37 unit 413 -->

### rknn_tensor_attr {#rknn_tensor_attr}

<!-- source EN p37 unit 414 -->

構造 rknn_tensor_attr はモデルのテノールの属性を表しています。次の表は定義を示しています。

<!-- source EN p37 unit 415 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| インデックス | uint32_t | 入力と出力のテンソルのインデックス位置を示します。 |
| n_dims | uint32_t | テンソル寸法の個数。 |
| ダイムス | uint32_t[] | 各次元の値は。 |
| 名前 | 文字[] | テナー名。 |
| n_elems | uint32_t | テンサーデータ要素の数。 |
| サイズ | uint32_t | テンサーデータのメモリサイズ。 |
| フィードバック | rknn_tensor_format | テンソル寸法のフォーマットは、以下の形式です。 RKNN_TENSOR_NCHW、RKNN_TENSOR_NHWC、RKNN_TENSOR_NC1HWC2 |
| 型 号 | rknn_tensor_type | テスタのデータタイプに、次のデータタイプがあります:RKNN_TENSOR_FLOAT32、RKNN_TENSOR_FLOAT16、RKNN_TENSOR_INT8、RKNN_TENSOR_UINT8、RKNN_TENSOR_INT16、RKNN_TENSOR_UINT16、RKNN_TENSOR_INT32、RKNN_TENSOR_UINT32、RKNN_TENSOR_INT64、RKNN_TENSOR_BOOL、RKNN_TENSOR_INT4、RKNN_TENSOR_BFLOAT16 |
| qnt_type | rknn_tensor_qnt_type | テンソルの量子化のタイプは、次の種類の量子化を持っています: RKNN_TENSOR_QNT_NONE:定量化されていません; RKNN_TENSOR_QNT_DFP:動的固定ポイント量子化; RKNN_TENSOR_QNT_AFFINE_ASYMMETRIC:非対称的な量子化。 |
| フリガナ | int8_t | RKNN_TENSOR_QNT_DFP:定量化パラメータ。 |
| zp | int32_t | RKNN_TENSOR_QNT_AFFINE_ASYMMETRICの量子化のためのゼロ ポイント。 |
| スケール | フロート | RKNN_TENSOR_QNT_AFFINE_ASYMMETRIC:定量化パラメータ。 |
| w_stride | uint32_t | 実際に1行の画像データを保存するピクセル数。1行の有効なデータピクセル数と等しいもの + ハードウェアに埋め込まれた無効ピクセル数が、次の行に素早くジャンプする(単位:ピクセル)。 |
| size_with_stride | uint32_t | 実際のバイトサイズ画像データ(バイトサイズを含む無効ピクセル)。 |
| pass_through | uint8_t | 0: 変換されていないデータを意味します。 1: 変換されたデータ、注記:変換には正規化と量子化が含まれます。 |
| h_stride | uint32_t | これはマルチバッチ入力のコンテキストでのみ使用され、ユーザーが設定できます。 これにより、NPU がすべてのバッチのメモリアドレスの先頭を正しく読み出すことができる。 元のモデル入力高さ+ハードウェアに埋め込まれる無効ピクセル数と同等で、次の行へ素早くジャンプします。 値が0の場合、モデル入力高さ(単位:ピクセル)と同じです。 |

<!-- source EN p37 unit 416 -->

### rknn_perf_detail {#rknn_perf_detail}

<!-- source EN p38 unit 417 -->

構造 rknn_perf_detailは、モデルの性能の詳細を表しています。 構造の定義は、次の表に示されます。(注:RV1106/RV1103/RV1106B/RV1103B/RK2118はサポートされていない)

<!-- source EN p38 unit 418 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| perf_data | チャイルド* | パフォーマンスの詳細には、文字列型に格納されているネットワークの各レイヤーの実行時間が含まれています。 |
| data_len | uint64_t | perf_dataの文字列型のデータ長。 |

<!-- source EN p38 unit 419 -->

### rknn_perf_run {#rknn_perf_run}

<!-- source EN p38 unit 420 -->

構造 rknn_perf_runは、モデルの総推論時間を表しています。 構造の定義は、次の表に示されます。(注:RV1106/RV1103/RV1106B/RV1103B/RK2118はサポートされていない)

<!-- source EN p38 unit 421 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| run_duration | int64_t | マイクロ秒単位でネットワーク(入力/出力の設定を含む)の総推論時間。 |

<!-- source EN p38 unit 422 -->

### rknn_mem_size {#rknn_mem_size}

<!-- source EN p38 unit 423 -->

構造 rknn_mem_size は、モデルを初期化したときにメモリ割り当てを表します。構造の定義は、次の表に示されます。

<!-- source EN p38 unit 424 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| total_weight_size | uint32_t | ネットワークの重みに割り当てられたメモリサイズ。 |
| total_internal_size | uint32_t | ネットワーク内部のテンソルに割り当てられたメモリサイズ。 |
| total_dma_allocated_size | uint64_t | ネットワークに割り当てられたすべてのdmaメモリサイズ。 |
| total_sram_size | uint32_t | NPU で予約した SRAM のメモリサイズ RK3588 のみ (\&lt;\ を参照)<br&gt;&lt;RK3588_NPU_SRAM_usage.md&gt;> 詳しくはこちら) |
| free_sram_size | uint32_t | RK3588 専用、現行の SRAM (\&lt;\ 参照)<br&gt;&lt;RK3588_NPU_SRAM_usage.md&gt;> 詳しくはこちら) |
| 日报社(7月27日) | uint32_t | 受付中 |

<!-- source EN p38 unit 425 -->

### rknn_tensor_mem {#rknn_tensor_mem}

<!-- source EN p38 unit 426 -->

構造 rknn_tensor_mem は、テンソルのメモリ情報を表しています。構造の定義は、次の表に示されています。

<!-- source EN p38 unit 427 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| virt_addr | 無効* | テンソルの仮想アドレス。 |
| phys_addr | uint64_t | テンソルの物理的なアドレス。 |
| fd | int32_t | テンソルのファイル記述子。 |
| オフセット | int32_t | fd と仮想アドレスのオフセット。 |
| サイズ | uint32_t | 実際のサイズは、テンソルです。 |
| フラグ | uint32_t | rknn_tensor_mem には、次の種類のフラグがあります。RKNN_TENSOR_MEMORY_FLAGS_ALLOC_INSIDE: 実行時に rknn_tensor_mem 構造が作成されることを示します。 RKNN_TENSOR_MEMORY_FLAGS_FROM_FD: これは、fd によって作成された rknn_tensor_mem を表しています。 RKNN_TENSOR_MEMORY_FLAGS_FROM_PHYS: それは、物理的なアドレスによって生成された rknn_tensor_mem を表します。 ユーザーはフラグに注意を払う必要はありません。 |
| priv_data | 無効* | 個人情報。 |

### rknn_input {#rknn_input}

<!-- source EN p38 unit 428 -->

構造 rknn_input は、rknn_inputs_set 関数にパラメーターとして使用されるモデルにデータ入力を表しています。次の表は定義を示しています。

<!-- source EN p38 unit 429 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| インデックス | uint32_t | この入力のインデックス位置。 |
| ブルガリア | 無効* | 入力データのバッファのポインタ。 |
| サイズ | uint32_t | 入力データのバッファのメモリサイズ。 |
| pass_through | uint8_t | 1 に設定すると、 buf は、あらかじめ処理せずにモデルの入力ノードに直接設定されます。 |
| 型 号 | rknn_tensor_type | 入力データの種類 |
| フィードバック | rknn_tensor_format | 入力データの形式。 |

<!-- source EN p39 unit 431 -->

### rknn_output {#rknn_output}

<!-- source EN p39 unit 432 -->

構造 rknn_output は、rknn_outputs_get 関数にパラメーターとして使用されるモデルのデータ出力を表しています。この構造は、rknn_outputs_get を呼び出すとデータとともに割り当てられます。次の表は、rknn_output の各メンバーの定義を示しています。

<!-- source EN p39 unit 433 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| want_float | uint8_t | 出力データがフロートタイプに変換する必要があるかどうかを指示します。このフィールドはユーザーによって設定されます。 |
| is_prealloc | uint8_t | 出力データを格納するバッファがあらかじめ割り当てられているかどうかを指示します。このフィールドはユーザによって設定されます。 |
| インデックス | uint32_t | この出力のインデックス位置は、このフィールドはユーザが設定します。このフィールドはインターフェイスによって返されます。 |
| ブルガリア | 無効* | 出力データバッファを指すポインタは、インターフェイスによってこのフィールドが返されます。 |
| サイズ | uint32_t | バイト単位でデータバッファサイズを出力すると、インターフェイスによってこのフィールドが返されます。 |

<!-- source EN p39 unit 434 -->

### rknn_decrypt_key_mem {#rknn_decrypt_key_mem}

<!-- source EN p39 unit 435 -->

構造体 rknn_decrypt_key_mem 暗号化されたモデルのキー封筒を渡すためのヘルパーなstructです rknn_init で、 user_key 会員会員 rknn_init_extend . . . 構造の定義は、次の表に示されます。

<!-- source EN p39 unit 436 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| key_data | 無効* | RKKEキー封筒メモリへのポインタ。 |
| key_size | uint32_t | バイトのキーエンベロープの長さ。 |

<!-- source EN p39 unit 437 -->

### rknn_init_extend {#rknn_init_extend}

<!-- source EN p39 unit 438 -->

構造 rknn_init_extendは、モデルが初期化されると拡張情報を表しています。 構造の定義は、次の表に示されます。

<!-- source EN p39 unit 439 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| ctx | rknn_context | 初期化した rknn_context オブジェクト。 |
| real_model_offset | int32_t | .rknn モデルファイルにある実際のオフセット。 初期化パラメータとしてファイルパスを使用するか、ゼロコピーモデルバッファとして有効です。 |
| real_model_size | uint32_t | rknnモデルファイルの実サイズ。 初期化パラメータとしてファイルパスを使用するか、ゼロコピーモデルバッファとして有効です。 |
| model_buffer_fd | int32_t | 初期化後、NPU が割り当てられたモデルメモリで表した fd は、RKNN_FLAG_MODEL_BUFFER_ZERO_COPY フラグで表します。 |
| model_buffer_flags | uint32_t | RKNN_FLAG_MODEL_BUFFER_ZERO_COPY フラグで初期化した後、モデルメモリが割り当てられたメモリフラグ。 |
| user_key | rknn_decrypt_key_mem* | ユーザが指定した暗号化キー(rknn_decrypt_key_mem*)へのポインタ。 RKCE 暗号化されたモデルをロードするのに使用される。 プレーンテキストモデルのNULLに設定します。 |
| 予約済み | uint8_t[] | 保存されたデータ。 |

<!-- source EN p39 unit 440 -->

### rknn_run_extend {#rknn_run_extend}

<!-- source EN p39 unit 441 -->

構造 rknn_run_extend は、モデルの推論中に拡張情報を表しています。 現在利用できません。 構造の定義は、次の表に示されます。

<!-- source EN p40 unit 442 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| frame_id | uint64_t | 現行の推論の枠のインデックス。 |
| non_block | int32_t | 0 はモードを妨げる、1 は非妨害モードを意味します、非妨げモードは rknn_run 呼出しがすぐに戻ることを意味します。 |
| timeout_ms | int32_t | ミリ秒単位の推論のタイムアウト。 |
| fence_fd | int32_t | ブロックされていない不本(未利用可能)のために。 |

<!-- source EN p40 unit 443 -->

### rknn_output_extend {#rknn_output_extend}

<!-- source EN p40 unit 444 -->

構造 rknn_output_extend は、出力の拡張情報を取得することを意味します。 現在利用できません。 構造の定義は、次の表に示されます。

<!-- source EN p40 unit 445 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| frame_id | uint64_t | 出力結果のフレームインデックス。 |

<!-- source EN p40 unit 446 -->

### rknn_custom_string {#rknn_custom_string}

<!-- source EN p40 unit 447 -->

構造 rknn_custom_string は、RKNN モデルを変換する際にユーザが設定したカスタム文字列を表します。構造の定義は、次の表に示されます。

<!-- source EN p40 unit 448 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 文字列 | 文字[] | ユーザー定義の文字列。 |

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
