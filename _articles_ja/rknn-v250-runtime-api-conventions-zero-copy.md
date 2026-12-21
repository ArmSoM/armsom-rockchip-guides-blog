---
layout: article
title: RKNN Runtime C API V2.5.0 — メモリの所有権と一般/ゼロコピーフロー
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-conventions-zero-copy
slug: rknn-v250-runtime-api-conventions-zero-copy
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — メモリの所有権と一般/ゼロコピーの流れ | 完全なパラメーター、例、プラットフォームの制約
excerpt: RKNN Runtime C API V2.5.0 — メモリの所有権と一般/ゼロコピーの流れ | 完全なパラメーター、例、プラットフォームの制約
permalink: /ja/articles/rknn-v250-runtime-api-conventions-zero-copy/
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

<!-- source EN p8 unit 38 -->

## 3. . C API共通慣行 {#3-c-api-common-conventions}

<!-- source EN p8 unit 39 -->

### 3.1プラットフォームの差分 {#31-platform-differences}

<!-- source EN p8 unit 40 -->

異なるチッププラットフォームの異なるハードウェア特性により、RKNN C API インターフェイスとインターフェースパラメーターのサポートも異なります。 各ハードウェアプラットフォームのRKNN C APIインターフェイスサポートは、表3-1で示されています。

<!-- source EN p8 unit 41 -->

各ハードウェアプラットフォームに対応したテーブル3-1 RKNN C APIインターフェースのサポート

<!-- source EN p8 unit 42 -->

|  | RKNN C API の仕様 | RV1126B/RK3562/ RK3566/RK3568 | RK3576/RK3588 | RV1106/RV1103/ RV1103B/RV1106B | RK2118 |
| --- | --- | --- | --- | --- | --- |
| 1 | rknn_init | √ | √ | √ | √ |
| 2 | rknn_set_core_mask | × | √ | × | × |
| 3 | rknn_dup_context | √ | √ | × | × |
| 4 | rknn_destroy | √ | √ | √ | √ |
| 5 | rknn_query | √ | √ | √ | √ |
| 6 | rknn_inputs_set | √ | √ | × | × |
| 7 | rknn_run | √ | √ | √ | √ |
| 8 | rknn_wait | × | × | × | × |
| 9 | rknn_outputs_get | √ | √ | × | × |
| 10 | rknn_outputs_release | √ | √ | × | × |
| 11 | rknn_create_mem_from_mb_blk | × | × | × | × |
| 12 | rknn_create_mem_from_phys | √ | √ | √ | √ |
| 13 | rknn_create_mem_from_fd | √ | √ | √ | × |
| 14 | rknn_create_mem | √ | √ | √ | √ |
| 15 | rknn_destroy_mem | √ | √ | √ | √ |
| 16 | rknn_set_weight_mem | √ | √ | √ | √ |
| 17 | rknn_set_internal_mem | √ | √ | √ | √ |
| 18 | rknn_set_io_mem | √ | √ | √ | √ |
| 19 | rknn_set_input_shapes | √ | √ | × | × |
| 20 | rknn_mem_sync | √ | √ | √ | √ |
| 21 | rknn_matmul_create | √ | √ | × | × |
| 22 | rknn_matmul_set_io_mem | √ | √ | × | × |
| 23 | rknn_matmul_set_core_mask | × | √ | × | × |
| 24 | rknn_matmul_run | √ | √ | × | × |
| 25 | rknn_matmul_destroy | √ | √ | × | × |
| 26 | rknn_register_custom_ops | √ | √ | × | × |
| 27 | rknn_custom_op_get_op_attr | √ | √ | × | × |
| 28 | rknn_set_batch_core_num | × | √ | × | × |
| 29 | rknn_matmul_set_quant_params | √ | √ | × | × |
| 30 | rknn_matmul_get_quant_params | √ | √ | × | × |
| 31 | rknn_matmul_create_dynamic_shape | √ | √ | × | × |
| 32 | rknn_matmul_set_dynamic_shape | √ | √ | × | × |
| 33 | rknn_B_normal_layout_to_native_layout | √ | √ | × | × |
| 34 | rknn_create_mem2 | √ | √ | √ | √ |

<!-- source EN p9 unit 43 -->

rknn_query 機能を使用して各ハードウェアプラットフォームでサポートされているクエリパラメータは、表3-2に示されます。

<!-- source EN p9 unit 44 -->

表3-2 各ハードウェアプラットフォーム上でrknn_query機能でサポートされているクエリパラメータ

<!-- source EN p9 unit 45 -->

|  | rknn_queryのparams | RV1126B/RK3562/ RK3566/RK3568 | RK3576/ RK3588 | RV1106/RV1103/ RV1103B/RV1106B/RK2118 |
| --- | --- | --- | --- | --- |
| 1 | RKNN_QUERY_IN_OUT_NUM | √ | √ | √ |
| 2 | RKNN_QUERY_INPUT_ATTR | √ | √ | √ |
| 3 | RKNN_QUERY_OUTPUT_ATTR | √ | √ | √ |
| 4 | RKNN_QUERY_PERF_DETAIL | √ | √ | × |
| 5 | RKNN_QUERY_PERF_RUN | √ | √ | × |
| 6 | RKNN_QUERY_SDK_VERSION | √ | √ | √ |
| 7 | RKNN_QUERY_MEM_SIZE | √ | √ | √ |
| 8 | RKNN_QUERY_CUSTOM_STRING | √ | √ | √ |
| 9 | RKNN_QUERY_NATIVE_INPUT_ATTR | √ | √ | √ |
| 10 | RKNN_QUERY_NATIVE_OUTPUT_ATTR | √ | √ | √ |
| 11 | RKNN_QUERY_NATIVE_NC1HWC2_INPUT_ATTR | √ | √ | √ |
| 12 | RKNN_QUERY_NATIVE_NC1HWC2_OUTPUT_ATTR | √ | √ | √ |
| 13 | RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR | √ | √ | √ |
| 14 | RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR | √ | √ | √ |
| 15 | RKNN_QUERY_INPUT_DYNAMIC_RANGE | √ | √ | × |
| 16 | RKNN_QUERY_DEVICE_MEM_INFO | × | × | √ |
| 17 | RKNN_QUERY_CURRENT_INPUT_ATTR | √ | √ | × |
| 18 | RKNN_QUERY_CURRENT_OUTPUT_ATTR | √ | √ | × |
| 19 | RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR | √ | √ | × |
| 20 | RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR | √ | √ | × |

<!-- source EN p9 unit 46 -->

### 3.2 メモリ所有権 {#32-memory-ownership}

<!-- source EN p9 unit 47 -->

API によって割り当てられたメモリ: rknn_create_mem を介して割り当てられたテンソルのメモリは、呼び出し元が所有しており、使用していないときに rknn_destroy_mem を呼び出すことで解放されなければなりません。 二重解放を避けて下さい。

<!-- source EN p9 unit 48 -->

ユーザ割り当てられたメモリ: rknn_set_weight_mem、rknn_set_internal_mem、およびrknn_set_io_memによって受け入れられるユーザ割り当てられた記憶は発信者によって所有され、使用の後で発信者によって解放されなければなりません。

<!-- source EN p9 unit 49 -->

外部メモリラッパー:rknn_create_mem_from_fd、rknn_create_mem_from_phys、rknn_create_mem_from_mb_blk は、既に割り当てられたメモリ(ファイル記述子、物理アドレス、mb_blk)をゼロコピー用の RKNN フレームワークで割り当てました。 ラップされたrknn_tensor_memオブジェクトは、まだrknn_destroy_memを介してリリースされなければなりません。

<!-- source EN p9 unit 50 -->

### 3.3 入力および出力データ検証 {#33-input-and-output-data-validity}

<!-- source EN p9 unit 51 -->

入力配列と入力データは、呼び出し中にrknn_inputs_setのbufによって示される入力データが有効である必要があります。

<!-- source EN p9 unit 52 -->

rknn_outputs_getの出力配列は、あらかじめインデックスセットでユーザーによって作成されなければなりません。 is_preallocが1の場合、bufはユーザが事前割り当てられ、呼び出し中に有効にしなければなりません。 is_preallocが0の場合、bufはインターフェイスによって割り当てられ、rknn_outputs_releaseがリリースするまで有効でなければなりません。 リリース後、buf ポインタは無効になり、使用しなくなった。

<!-- source EN p9 unit 53 -->

rknn_set_io_mem を介して設定された入出力のテンソルメモリは、呼び出し中に有効のままであり、rknn_run を呼び出す前に設定する必要があります。

<!-- source EN p9 unit 54 -->

### 3.4 値とエラー処理の返し {#34-return-values-and-error-handling}

<!-- source EN p10 unit 55 -->

ほとんどのインターフェイスは、int ステータスコードを返します。 0 は成功を示します。負の値がエラーを示します。 いくつかのインターフェイスは、ポインタ(rknn_create_mem、rknn_create_mem_from_fd、rknn_create_mem_from_phys、rknn_create_mem_from_mb_blkなど)を返し、失敗時にNULLを返す。

<!-- source EN p10 unit 56 -->

完全なステータスコード定義については、6.1 ステータスコードを参照してください。

<!-- source EN p10 unit 57 -->

呼び出し側は、エラーを処理するときに、すべての呼び出しの戻り値をチェックし、ステータスコードに基づいて問題を見つけます(例えば、RKNN_ERR_DEVICE_UNMATCHはバージョンマッチを示します。また、RKNN_ERR_CTX_INVALIDは無効なコンテキストを示します)。

<!-- source EN p10 unit 58 -->

### 3.5 API 全般と Zero-copy API {#35-general-api-and-zero-copy-api}

<!-- source EN p10 unit 59 -->

RKNNモデルを推論すると、出力処理のNPU、入力処理の3つの主要な流れを経ちます。 機種入力フォーマットや量子化方法により、インターフェイス内の2つの処理フローがあります。一般的なAPIとゼロコピーAPIです。 利用とコールフローの主差は次のとおりです。

<!-- source EN p10 unit 60 -->

一般的な API: シンプルで使いやすいインターフェイス (rknn_inputs_set/rknn_outputs_get/rknn_outputs_release) のセットを提供します。 外部モジュールが割り当てられたデータは、毎回フレームデータを更新し、NPUランタイムの入力メモリにコピーする必要があります。 正規化、量子化、データレイアウト変換、および償却は主にCPU上で実行され、モデル推論はNPU上で実行されます。

<!-- source EN p10 unit 61 -->

ゼロコピー API: rknn_create_mem/rknn_create_mem_from_fd/rknn_create_mem_from_phys のようなインターフェイスによってメモリを作成またはラップし、その後、rknn_set_io_mem 経由で入力/出力メモリを設定します。 メモリコピーを削減し、パフォーマンスの向上と帯域幅の低下を直接使用(NPUランタイムやDRMなどの外部フレームワークにより作成)。 正規化、量子化、モデルの推論はすべてNPU上で実行します。

<!-- source EN p10 unit 62 -->

インターフェイス選択: ユーザ入力データが仮想アドレスのみを持っている場合、一般的なAPIのみが使用できます。入力データに物理的なアドレスやfdがある場合、ゼロコピーAPIが使用されます。 一般的なAPIとゼロコピーAPIは混在できません。

<!-- source EN p10 unit 63 -->

一般的な API 呼び出しフロー(図 3-1 で示されている):

<!-- source EN p10 unit 64 -->

1. 型番を初期化するために、rknn_init() を呼び出す。

<!-- source EN p10 unit 65 -->

2. 型番の入出力属性をクエリするために、rknn_query() を呼び出す。

<!-- source EN p10 unit 66 -->

3. 入力を前処理して下さい;

<!-- source EN p10 unit 67 -->

4. 入力データを設定するには、rknn_inputs_set() を呼び出す。

<!-- source EN p10 unit 68 -->

5. モデルは推論を実行するために、rknn_run() を呼び出す。

<!-- source EN p10 unit 69 -->

6. 推論結果データを取得するには、rknn_outputs_get() を呼び出す。

<!-- source EN p10 unit 70 -->

7. 出力を後処理して下さい;

<!-- source EN p10 unit 71 -->

8. 出力データメモリを解放するために rknn_outputs_release() を呼び出す。

<!-- source EN p10 unit 72 -->

9. RKNNを破壊するためにrknn_destroy()を呼び出す。

<!-- source EN p11 unit 73 -->

![ソースから図 PDF — 11](/assets/images/rknn-v250/apis/runtime/en/p011-figure-01.webp)

<!-- source EN p11 unit 74 -->

図3-1 一般的なAPIコールフロー

<!-- source EN p11 unit 75 -->

ゼロコピー API コールフロー(例として実行時間によって割り当てられた入力/出力メモリを図 3-2 で示します):

<!-- source EN p11 unit 76 -->

1. 型番を初期化するために、rknn_init() を呼び出す。

<!-- source EN p11 unit 77 -->

2. ネイティブ入力/出力属性をモデルのクエリに rknn_query() を呼び出す (RKNN_QUERY_NATIVE_INPUT_ATTR/RKNN_QUERY_NATIVE_OUTPUT_ATTR) 。

<!-- source EN p11 unit 78 -->

3. 入出力(任意);

<!-- source EN p11 unit 79 -->

4. 外部に割り当てられた記憶のための入力/出力 rknn_tensor_mem の構造(使用 rknn_create_mem_from_fd()/rknn_create_mem_from_phys()を)作成するために rknn_create_mem() 呼出し;

<!-- source EN p11 unit 80 -->

5. 入力/出力メモリを設定するには、rknn_set_io_mem() を呼び出す。

<!-- source EN p11 unit 81 -->

6. モデルは推論を実行するために、rknn_run() を呼び出す。

<!-- source EN p11 unit 82 -->

7. rknn_tensor_memの構造および後処理からの出力記憶情報を読みます;

<!-- source EN p11 unit 83 -->

8. 入力/出力メモリを解放するために rknn_destroy_mem() を呼ぶ;

<!-- source EN p11 unit 84 -->

9. RKNNを破壊するためにrknn_destroy()を呼び出す。

<!-- source EN p12 unit 85 -->

![ソースから図 PDF — 12](/assets/images/rknn-v250/apis/runtime/en/p012-figure-01.webp)

<!-- source EN p12 unit 86 -->

図3-2 Zero-copy API 呼び出しフロー(入力/出力を内部に割り当て)

<!-- source EN p12 unit 87 -->

rknn_set_io_mem()の詳細な使用については、5.4テスタとメモリ内のrknn_set_io_memを参照してください。

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
