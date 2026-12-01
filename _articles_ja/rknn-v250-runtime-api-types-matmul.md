---
layout: article
title: RKNN Runtime C API V2.5.0 — マトリックスの乗算構造
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-types-matmul
slug: rknn-v250-runtime-api-types-matmul
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — マトリックスの乗算構造 | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — マトリックスの乗算構造 | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-types-matmul/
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

<!-- source EN p40 unit 449 -->

### 6.3. の マトリックスの多様化の構造 {#63-matrix-multiplication-structures}

<!-- source EN p40 unit 450 -->

### rknn_matmul_info {#rknn_matmul_info}

<!-- source EN p40 unit 451 -->

rknn_matmul_infoは、行列の乗算、入力と出力の行列のデータ型およびメモリ配置のサイズを含む行列の乗算を実行するための仕様情報を示します。構造の定義は、次の表に示されています。

<!-- source EN p40 unit 452 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| M | int32_t | 行数の行数。 |
| K | int32_t | 行列の列数。 |
| N | int32_t | B行列の列数。 |
| 型 号 | rknn_matmul_type | 入力と出力の行列のデータタイプ: RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32: 行列AとBがタイプfloat16であることを示し、行列Cはタイプフロートのである; RKNN_INT8_MM_INT8_TO_INT32: 行列AとBは型int8であり、行列Cは型int32であることを示します; RKNN_INT8_MM_INT8_TO_INT8: 行列AとBは型int8のインテットを、 行列Cは型int8のことです。RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16::: 行列AとBがタイプfloat16のマトリクスであり、行列Cはタイプfloat16です。 RKNN_FLOAT16_MM_INT8_TO_FLOAT32:行列Aは型float16のマトリクスAが、行列Bは型int8であり、行列Cはタイプフロートであることを示します。 RKNN_FLOAT16_MM_INT8_TO_FLOAT16:行列Aはfloat16の型であるインテージ、行列Bは型int8です、 行列Cはタイプfloat16です。RKNN_FLOAT16_MM_INT4_TO_FLOAT32:行列Aが型float16、行列Bは型int4であり、行列Cはタイプフロートです。 RKNN_FLOAT16_MM_INT4_TO_FLOAT16:行列Aが型float16のことを示し、行列Bは型int4であり、行列Cはタイプfloat16です。 RKNN_INT8_MM_INT8_TO_FLOAT32:行列AとBは型int8のインテュレーション 行列Cはタイプフロートのことです。RKNN_INT4_MM_INT4_TO_INT16: 行列AとBが型int4であり、行列Cは型int16です。 RKNN_INT8_MM_INT4_TO_INT32:行列Aは型int8の行列Bは型int4であり、行列Cは型int32です。 |
| B_layout | int16_t | B行列のメモリレイアウト。 0: [K,N] 形状の配置を指示します。 RKNN_MM_LAYOUT_NORM: 行列Bが元の形状に従って配置されていることを示します。例えば、KxNの形状; RKNN_MM_LAYOUT_NATIVE:行列Bは、高性能形状のRKNN_MM_LAYOUT_TP_NORMで配置されていることを示します。 行列Bは、トランスポーズ後の形状に応じて配置されます。 |
| B_quant_type | int16_t | 行列Bの量子化方法の種類を指定します。 RKNN_QUANT_TYPE_PER_LAYER_SYM: マトリックスBは、Per-Layerメソッドに従って対称的に定量化されます。RKNN_QUANT_TYPE_PER_LAYER_ASYM: マトリックスBは、Per-Layerメソッドに応じて非対称的に定量化されます。 RKNN_QUANT_TYPE_PER_CHANNEL_SYM: マトリックスBは、Per-Channelメソッドに従って対称的に定量化されます。 RKNN_QUANT_TYPE_PER_CHANNEL_ASYM: 行列Bは、Per-Channelモードで非対称的に定量化されていることを示します。 RKNN_QUANT_TYPE_PER_GROUP_SYM:行列Bは、パーグループモードで対称的に定量化されていることを示しています。 RKNN_QUANT_TYPE_PER_GROUP_ASYM: 行列Bは、Per-Groupメソッドに従って非対称的に定量化されます |
| AC_layout | int16_t | マトリックス A および Matrix C のデータをどのように配置するかを指定します。 RKNN_MM_LAYOUT_NORM: 独自の形状でAとCをマトリックス化したことを示します。 RKNN_MM_LAYOUT_NATIVE:高性能形状で配置されたマトリックスAとCを表します |
| AC_quant_type | int16_t | 数値化型AとCの数値化タイプを指定します。 RKNN_QUANT_TYPE_PER_LAYER_SYM: パーレイヤー方式の数学AとCの対称的な定量化を表します。 RKNN_QUANT_TYPE_PER_LAYER_ASYM: パーレイヤ方式における数学AとCの非対称的な量子化を表します。 |
| iommu_domain_id | int32_t | 行列のコンテキストが横たわる IOMMU アドレス空間ドメインのインデックス。 IOMMUアドレス空間は、コンテキスト1対1に対応するため、各IOMMUアドレス空間のサイズは4 GBです。 このパラメータは、主に、Mirtrices A、B、Cのパラメーターが大きい場合で使用され、NPUが1つのドメインで4 GB以上のメモリを割り当てた後、別のドメインに切り替える必要があります。 |
| group_size | int16_t | グループ化が有効になっているときのみ、グループ内の要素の数が影響します。 |
| 予約済み | int8_t[] | 受付場所 |

<!-- source EN p42 unit 455 -->

### rknn_matmul_tensor_attr {#rknn_matmul_tensor_attr}

<!-- source EN p42 unit 456 -->

rknn_matmul_tensor_attrは、行列の名前、形状、サイズ、データ型を含む各行列の属性を表します。 構造の定義は、次の表に示されます。

<!-- source EN p42 unit 457 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 名前 | 文字[] | 行列の名前。 |
| n_dims | uint32_t | 行列の寸法の数。 |
| ダイムス | uint32_t[] | 行列の形状。 |
| サイズ | uint32_t | 行列のサイズ。 |
| 型 号 | rknn_tensor_type | 行列のデータ型 |

<!-- source EN p42 unit 458 -->

### rknn_matmul_io_attr {#rknn_matmul_io_attr}

<!-- source EN p42 unit 459 -->

rknn_matmul_io_attrは、行列のすべての入力と出力のテンソルバの属性を表します。これは、行列A、B、Cの属性を含みます。構造の定義は、次の表に示されます。

<!-- source EN p42 unit 460 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| A | rknn_matmul_tensor_attr | 行列Aのテンソル属性。 |
| B | rknn_matmul_tensor_attr | 行列Bのテンソル属性。 |
| C | rknn_matmul_tensor_attr | 行列Cのテンソル属性。 |

<!-- source EN p42 unit 461 -->

### rknn_quant_params {#rknn_quant_params}

<!-- source EN p42 unit 462 -->

rknn_quant_paramsは、スケールとzero_point配列の名前とポインタと長さを含む行列の量化パラメータを表します。 名前は、行列を初期化したときに得られるrknn_matmul_io_attr構造から得ることができる行列の名前を特定するために使用される。 構造定義は、次の表で示されます。

<!-- source EN p42 unit 463 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 名前 | 文字[] | 行列の名前。 |
| スケール | フロート* | 行列のスケール配列ポインタ。 |
| scale_len | int32_t | 行列のスケール配列の長さ |
| zp | int32_t* | 行列のzero_point配列ポインタ |
| zp_len | int32_t | 行列のzero_point配列の長さ |

<!-- source EN p42 unit 464 -->

### rknn_matmul_shape {#rknn_matmul_shape}

<!-- source EN p42 unit 465 -->

rknn_matmul_shapeは、特定の形状のM、K、Nの行列乗算を表しています。 動的形状の行列乗数コンテキストを初期化する際には、すべての入力形状を表すために、図形の数を提供し、rknn_matmul_shape構造配列を使用する必要があります。 構造定義は、次の表に示されます。

<!-- source EN p42 unit 466 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| M | int32_t | 行数の行数。 |
| K | int32_t | 行列Aの列の数。 |
| N | int32_t | 行列Cの列の数。 |

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
