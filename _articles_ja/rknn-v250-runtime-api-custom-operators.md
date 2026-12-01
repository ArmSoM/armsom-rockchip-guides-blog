---
layout: article
title: RKNN Runtime C API V2.5.0 — 顧客登録と属性
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-custom-operators
slug: rknn-v250-runtime-api-custom-operators
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — 顧客登録と属性 | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — 顧客登録と属性 | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-custom-operators/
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

<!-- source EN p34 unit 386 -->

### 5.6. . カスタム オペレータ {#56-custom-operators}

<!-- source EN p34 unit 387 -->

カスタム演算子登録とオペレータ属性検索。

<!-- source EN p34 unit 388 -->

### rknn_register_custom_ops {#rknn_register_custom_ops}

<!-- source EN p34 unit 389 -->

コンテキストが正常に初期化されると、この関数は、カスタム演算子タイプ、バックエンド型を実行したり、OpenCLカーネル情報、コールバック関数ポインタを実行したり、コンテキスト内の複数のカスタム演算子情報を登録するために使われます。 認証された登録の後、推論フェーズ中に、rknn_runインターフェイスは開発者が実装したコールバック関数を呼び出します。

<!-- source EN p34 unit 390 -->

| API | rknn_register_custom_ops |
| --- | --- |
| 説明 | コンテキストに複数のカスタム演算子を登録します。 |
| パラメータ | rknn_context *context:rknn_contextポインター。 関数が呼び出される前に、コンテキストは初期化されなければなりません。 |
| パラメータ | rknn_custom_op* の op: カスタム演算子情報配列、配列の各要素は rknn_custom_op 構造オブジェクトです。 |
| パラメータ | uint32_t custom_op_num:カスタムオペレータ情報配列の長さ。 |
| 戻る | int: エラーコード(ステータスコード参照) |

<!-- source EN p35 unit 392 -->

サンプル コード:

<!-- source EN p35 unit 393 -->

```c
// CPU operators
rknn_custom_op user_op[2];
memset(user_op, 0, 2 * sizeof(rknn_custom_op));
strncpy(user_op[0].op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op[0].version = 1;
user_op[0].target = RKNN_TARGET_TYPE_CPU;
user_op[0].init = custom_op_init_callback;
user_op[0].compute = compute_custom_softmax_float32;
user_op[0].destroy = custom_op_destroy_callback;

strncpy(user_op[1].op_type, "ArgMax", RKNN_MAX_NAME_LEN - 1);
user_op[1].version = 1;
user_op[1].target = RKNN_TARGET_TYPE_CPU;
user_op[1].init = custom_op_init_callback;
user_op[1].compute = compute_custom_argmax_float32;
user_op[1].destroy = custom_op_destroy_callback;

ret = rknn_register_custom_ops(ctx, user_op, 2);
if (ret < 0) {
  printf("rknn_register_custom_ops fail! ret = %d\n", ret);
  return -1;
}
```

<!-- source EN p35 unit 394 -->

### rknn_custom_op_get_op_attr {#rknn_custom_op_get_op_attr}

<!-- source EN p35 unit 395 -->

この機能は、Softmax 演算子の軸パラメータなど、カスタム オペレータのコールバック関数でカスタム オペレータのパラメーター情報を取得するために使用されます。 これは、カスタム 演算子 パラメータと rknn_custom_op_attr 構造ポインターのフィールド名を渡します。 このインターフェイスを呼び出すと、パラメータ値は rknn_custom_op_attr 構造内のデータ メンバーに保存されます。 開発者は、返された構造の dtype メンバーに応じてポインタを強制します。 特定の言語の配列にそれを変換し、その変数は、C の要素を 特定の値 値 に 読み込まれます。

<!-- source EN p35 unit 396 -->

| API | rknn_custom_op_get_op_attr |
| --- | --- |
| 説明 | カスタム演算子のパラメーターまたはプロパティを取得します。 |
| パラメータ | rknn_custom_op_context* op_ctx:カスタムオペレータコンテキストポインター。 |
| パラメータ | const char* attr_name:カスタム演算子パラメータのフィールド名。 |
| パラメータ | rknn_custom_op_attr* op_attr:カスタム演算子パラメータ値を表す構造。 |
| 戻る | 値なし |

<!-- source EN p35 unit 397 -->

サンプル コード:

<!-- source EN p35 unit 398 -->

```c
rknn_custom_op_attr op_attr;
rknn_custom_op_get_op_attr(op_ctx, "axis", &op_attr);
if (op_attr.n_elems == 1 && op_attr.dtype == RKNN_TENSOR_INT64) {
   axis = ((int64_t*)op_attr.data)[0];
}
...
```

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
