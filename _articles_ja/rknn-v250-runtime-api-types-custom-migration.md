---
layout: article
title: RKNN Runtime C API V2.5.0 — 顧客型と非推奨APIマイグレーション
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-types-custom-migration
slug: rknn-v250-runtime-api-types-custom-migration
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — 顧客型と非推奨APIマイグレーション | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — 顧客型と非推奨APIマイグレーション | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-types-custom-migration/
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

<!-- source EN p43 unit 467 -->

### 6.4. 6.4. カスタム オペレータ構造 {#64-custom-operator-structures}

<!-- source EN p43 unit 468 -->

### rknn_gpu_op_context {#rknn_gpu_op_context}

<!-- source EN p43 unit 469 -->

rknn_gpu_op_contextは、指定されたGPUによって実行されるカスタム演算子のコンテキスト情報を表します。構造の定義は、次の表に示されます。

<!-- source EN p43 unit 470 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| cl_context | 無効* | OpenCL の cl_context オブジェクトは、使用時に cl_context に強制型変換を強制してください。 |
| cl_command_queue | 無効* | OpenCL の cl_command_queue オブジェクトは、使用時に cl_command_queue に強制型変換を強制してください。 |
| cl_kernel | 無効* | OpenCL の cl_kernel オブジェクトは、使用時に cl_kernel に強制型変換を強制してください。 |

<!-- source EN p43 unit 471 -->

### rknn_custom_op_context {#rknn_custom_op_context}

<!-- source EN p43 unit 472 -->

rknn_custom_op_contextは、カスタム演算子のコンテキスト情報を表しています。構造の定義は、次のテーブルに示されます。

<!-- source EN p43 unit 473 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| ターゲット | rknn_target_type | カスタム演算子を実行バックエンドデバイス: RKNN_TARGET_TYPE_CPU: CPU RKNN_TARGET_TYPE_CPU: GPU |
| internal_ctx | rknn_custom_op_interal_context | オペレータ内のプライベートなコンテキスト。 |
| gpu_ctx | rknn_gpu_op_context | カスタム演算子のOpenCLコンテキスト情報が含まれています。 実行バックエンドデバイスが GPU の場合、コールバック関数内のこの構造から cl_context などの OpenCL オブジェクトが取得されます。 |
| priv_data | 無効* | 開発者が管理するために残されたデータポインタ。 |

<!-- source EN p43 unit 474 -->

### rknn_custom_op_tensor {#rknn_custom_op_tensor}

<!-- source EN p43 unit 475 -->

rknn_custom_op_tensorは、カスタム演算子の入力/出力のテンソル情報を表します。構造の定義は、次の表に示されます。

<!-- source EN p43 unit 476 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 属性 | rknn_tensor_attr | テンソルの名前、形状、サイズ、その他の情報が含まれています。 |
| ミーム | rknn_tensor_mem | テンソルのメモリアドレス、fd、有効なデータオフセットおよびその他の情報が含まれています。 |

<!-- source EN p43 unit 477 -->

### rknn_custom_op_attr {#rknn_custom_op_attr}

<!-- source EN p43 unit 478 -->

rknn_custom_op_attrは、カスタム演算子のパラメータまたは属性情報を表しています。構造の定義は、次のテーブルに示されます。

<!-- source EN p43 unit 479 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 名前 | 文字[] | カスタム演算子のパラメータ名。 |
| dtype の | rknn_tensor_type | 各要素のデータ型。 |
| n_elems | uint32_t | 要素の数。 |
| データ | 無効* | パラメータデータのメモリセグメントの仮想アドレス。 |

<!-- source EN p43 unit 480 -->

### rknn_custom_op {#rknn_custom_op}

<!-- source EN p43 unit 481 -->

rknn_custom_opは、カスタム演算子の登録情報を表しています。構造の定義は、次の表に示されます。

<!-- source EN p43 unit 482 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| バージョン | uint32_t | カスタム演算子バージョン番号。 |
| ターゲット | rknn_target_type | カスタム演算子実行バックエンドタイプ。 |
| op_type | 文字[] | 注文オペレータ タイプ。 |
| cl_kernel_name | 文字[] | OpenCL カーネル関数名。 |
| cl_kernel_source | チャイルド* | OpenCL リソース名。 cl_source_size が 0 と等しいとき、ファイルの絶対パスを表します。cl_source_size が 0 を超えると、カーネル関数のコードの文字列を表します。 |
| cl_source_size | uint64_t | cl_kernel_source が文字列の場合、文字列の長さを示します。 cl_kernel_source がファイルパスの場合、0 に設定されます。 |
| cl_build_options | 文字[] | OpenCLカーネルのコンパイルオプション。 |
| サインイン | int (*) (rknn_custom_op_context* op_ctx、rknn_custom_op_tensor*の入力、uint32_t n_inputs、rknn_custom_op_tensor*の出力、uint32_t n_outputs); | カスタム演算子の初期化コールバック関数ポインター。 一度登録を済ませてから 必要がない場合はNULLに設定できます。 |
| 準備 | int (*) (rknn_custom_op_context* op_ctx、rknn_custom_op_tensor*の入力、uint32_t n_inputs、rknn_custom_op_tensor*の出力、uint32_t n_outputs); | コールバック関数ポインターをプリプロセッシングします。 rknn_run の1回に電話をかけて下さい。 必要がない場合はNULLに設定できます。 |
| コンテンツ | int (*) (rknn_custom_op_context* op_ctx、rknn_custom_op_tensor*の入力、uint32_t n_inputs、rknn_custom_op_tensor*の出力、uint32_t n_outputs); | カスタム演算子関数のコールバック関数ポインタ。 rknn_run の1回に電話をかけて下さい。 NULL に設定できません。 |
| compute_native | int (*) (rknn_custom_op_context* op_ctx、rknn_custom_op_tensor*の入力、uint32_t n_inputs、rknn_custom_op_tensor*の出力、uint32_t n_outputs); | 高性能なコンピューティングコールバック機能ポインター。 と計算コールバック関数の違いは、入力と出力のテンソルの形式です。 未対応のNLLに、現在設定されています。 |
| 破壊する | ドット(*) (rknn_custom_op_context* op_ctx); | リソースを破壊するためのコールバック関数ポインタ。 rknn_destroy の1回に電話をかけて下さい。 |

<!-- source EN p45 unit 484 -->

## 7. . APIの変更、廃止、移行 {#7-api-changes-deprecation-and-migration}

<!-- source EN p45 unit 485 -->

各RKNN C APIバージョンのインターフェースの追加、修正、廃止については、このマニュアルの先頭にある「リビジョン履歴」テーブルで記述します。

<!-- source EN p45 unit 486 -->

現在のバージョン(V2.5.0)には、以下の非推奨インターフェースが搭載されています。 交換インターフェースはご使用ください。

<!-- source EN p45 unit 487 -->

| 推奨インターフェース | 交換インターフェイス |
| --- | --- |
| rknn_set_input_shape | rknn_set_input_shapes |
| rknn_matmul_create_dyn_shape | rknn_matmul_create_dynamic_shape |

<!-- source EN p45 unit 488 -->

上記非推奨インターフェースの詳細については、5.7 の rknn_set_input_shape (非推奨) の 5.3 推論実行と rknn_matmul_create_dyn_shape (非推奨) の 5.5 行列の乗算.

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
