---
title: Rockchip RKNN Runtime C API:ベースAPI、Matmul、カスタムオペレーターの完全リファレンス
description: プラットフォームのサポート、コンパイル、構造、パラメータ、例、およびすべてのエラーコードをカバーする完全なRKNN C API V2.3.2参照。 ソースの一貫性が文書化されています。
translation_key: 094-rockchip-rknn-runtime-c-api
slug: 094-rockchip-rknn-runtime-c-api
lang: ja
date: '2026-10-22'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- RKNN
- 実行時間
- NPU
- C API の
keywords: ArmSoM Rockchip RKNN の操業時間 C API RK3588 RK3576
excerpt: プラットフォームのサポート、コンパイル、構造、パラメータ、例、およびすべてのエラーコードをカバーする完全なRKNN C API V2.3.2参照。 ソースの一貫性が文書化されています。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RKNN Runtime C API:ベースAPI、Matmul、カスタムオペレーターの完全リファレンス

## ArmSoM の適用性とソース {#armsom-applicability-and-source}

ソースはRK-YH-YF-413、V2.3.2です:52中国語ページと57英語ページ。中国語は中国原文に従います。英語は英語の原文に従い、ロシア語とドイツ語に完全に翻訳されます。どちらのソースには技術的なイラストやコードのスクリーンショットが含まれています。すべての技術的な表は編集可能であり、すべてのコードはコピー可能なテキストです。数字は発明されていません。 ソーススコープには、RV1103/RV1103B/RV1106/RV1106B/RV1126B、RK2118、RK3562およびRK3566/RK3568/RK3576/RK3588シリーズが含まれており、個々のAPI、クエリ、パラメータは、すべてのサポートされていません プラットフォーム;各サポートマトリクスにご相談ください。 これはArmSoMプラットフォームの適応リファレンスのみです。特定のボード、SDK/BSP、カーネル/ドライバの組み合わせは検証されていません。RKNPUランタイム、モデルフォーマット、およびターゲットNPUハードウェアと一致します。コード、ハードウェア、またはパフォーマンステストが実行されていない、ソース例はArmSoM測定ではありません。

編集上の注意: DEVICE_MEM_INFOは、その行列と競合する賛成をサポートしています。一部のINPUT / OUTPUT名、CPU / GPU列、およびゼロコピーの破壊命令も疑問に思っています。ソース値が保持されます。これは検証済みの実行可能な補正ではありません。例を使用する前に、編集メモと実際のSDKヘッダーを確認してください。

[編集メモ](/docs/rockchip-rknn-runtime-c-api/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/)

<!-- source: EN PDF p6; unit 0 -->

## 1. . プロフィール {#1-overview}

<!-- source: EN PDF p6; unit 1 -->

RKNN C API は、RKNPU Runtime (runtime Library) の C 言語インタフェースです。RKNN C API を使用することで、開発者は NPU の計算力を効率的に使用でき、RKNN モデルの推論や行列の乗算処理タスクを実行できます。この記事では、各関数、データ構造、RKNN C API のコード定義を記述しています。

<!-- source: EN PDF p6; unit 2 -->

## 2. . サポートされているハードウェアプラットフォーム {#2-supported-hardware-platforms}

<!-- source: EN PDF p6; unit 3 -->

このドキュメントは、次のハードウェア プラットフォームに適用されます。

<!-- source: EN PDF p6; unit 4 -->

RV1103

<!-- source: EN PDF p6; unit 5 -->

RV1103B

<!-- source: EN PDF p6; unit 6 -->

RV1106

<!-- source: EN PDF p6; unit 7 -->

RV1106B

<!-- source: EN PDF p6; unit 8 -->

RV1126B

<!-- source: EN PDF p6; unit 9 -->

RK2118

<!-- source: EN PDF p6; unit 10 -->

RK3562

<!-- source: EN PDF p6; unit 11 -->

RK3566シリーズ

<!-- source: EN PDF p6; unit 12 -->

RK3568シリーズ

<!-- source: EN PDF p6; unit 13 -->

RK3576シリーズ

<!-- source: EN PDF p6; unit 14 -->

RK3588シリーズ

<!-- source: EN PDF p7; unit 15 -->

## 3. . RKNPUのコンパイル手順 {#3-rknpu-compilation-instructions}

<!-- source: EN PDF p7; unit 16 -->

開発者がアプリケーションをコンパイルするときは、インターフェイス関数が配置されているヘッダファイルと、ハードウェアプラットフォームやシステムタイプに応じて対応するRKNPUランタイムライブラリへのリンクを必ず含める必要があります。以下はRKNN C APIヘッダーファイルとランタイムライブラリファイルについて説明します。

<!-- source: EN PDF p7; unit 17 -->

### 3.1 RKNN C API ヘッダファイル {#31-rknn-c-api-header-files}

<!-- source: EN PDF p7; unit 18 -->

異なる機能特性により、RKNN C APIのインターフェースは3つの部分に分けられます。各部分の関数、データ構造の定義、ヘッダファイルの間の対応する関係は次のとおりです。

<!-- source: EN PDF p7; unit 19 -->

1\. RKNNモデルの展開のための基本的なインターフェイスとデータ構造を定義する「rknn_api.h」。

<!-- source: EN PDF p7; unit 20 -->

2\. 「rknn_matmul_api.h」は、行列の乗算インターフェイスとデータ構造を定義します。

<!-- source: EN PDF p7; unit 21 -->

3\. 「rknn_custom_op.h」は、カスタム演算子インタフェースとデータ構造を定義します。

<!-- source: EN PDF p7; unit 22 -->

### 3.2 Linux用のRKNPUランタイムライブラリ {#32-rknpu-runtime-library-for-linux}

<!-- source: EN PDF p7; unit 23 -->

1 円 について RK3562 , RK3566 シリーズ, RK3568 シリーズ, RK3576 シリーズ, RK3588 シリーズと RV1126B ハードウェアプラットフォーム、RKNPUランタイムライブラリファイルです。 librknnrt.so で に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に の に は の に の に の に の は の に の に の は ? &lt;sdk_path&gt; /rknpu2/runtimeディレクトリ、場所 &lt;sdk_path&gt; RockchipNPUソフトウェア開発キットのパスです。

<!-- source: EN PDF p7; unit 24 -->

2\。 RV1106 / RV1103 / RV1106B / RV1103Bハードウェアプラットフォームの場合、RKNPUランタイムライブラリファイルはlibrknnmrt.soで&lt;sdk_path&gt; / rknpu2 /ランタイムディレクトリです。

<!-- source: EN PDF p7; unit 25 -->

### 3.3 RKNPUランタイムライブラリ(Android用) {#33-rknpu-runtime-library-for-android}

<!-- source: EN PDF p7; unit 26 -->

AndroidプラットフォームでRKNN APIを呼び出すには2つの方法があります。

<!-- source: EN PDF p7; unit 27 -->

1\. アプリケーションは、librknnrt.soを直接リンクすることができます。

<!-- source: EN PDF p7; unit 28 -->

2\. Androidプラットフォーム上でHIDLが実装したlibrknn_api_android.soへのアプリケーションリンク。

<!-- source: EN PDF p7; unit 29 -->

CTS/VTSテストを渡す必要があるAndroidデバイスは、AndroidプラットフォームHIDL(librknn_api_android.soは行列の乗算とカスタム演算子機能が含まれていません)に基づいて実装されたRKNN APIを使用する必要があります。 デバイスがCTS / VTSテストを通過する必要がない場合、librknnrt.soを直接使用することをお勧めします(マトリックスの乗算とカスタムオペレータ機能を含みます)。 各インタフェースコールプロセスへのリンクはより短く、より良いパフォーマンスを提供することができます。

<!-- source: EN PDF p7; unit 30 -->

Android HIDL で実装した RKNN API のコードは、ベンダー/ロックチップ/ハードウェア/インターフェイス/ニューラルネットワークスディレクトリにあります。

<!-- source: EN PDF p7; unit 31 -->

RK3562/RK3566/RK3568/RK3576/RK3588 AndroidシステムSDK。 Androidシステムがコンパイルされた後、RKNPUに関連する一連のライブラリファイルが生成されます(アプリケーション開発のために、librknn_api_android.soをリンクして使用する必要があります)。

<!-- source: EN PDF p7; unit 32 -->

```c
/vendor/lib/librknn_api_android.so
/vendor/lib/librknnhal_bridge.rockchip.so
/vendor/lib64/librknn_api_android.so
/vendor/lib64/librknnhal_bridge.rockchip.so
/vendor/lib64/rockchip.hardware.neuralnetworks@1.0.so
/vendor/lib64/rockchip.hardware.neuralnetworks@1.0-adapter-helper.so
/vendor/lib64/hw/rockchip.hardware.neuralnetworks@1.0-impl.so
/vendor/bin/hw/rockchip.hardware.neuralnetworks@1.0-service
```

<!-- source: EN PDF p8; unit 33 -->

あるいは、次のコマンドを使用して、上記ライブラリを別々に再コンパイルし、生成することができます。

<!-- source: EN PDF p8; unit 34 -->

```c
mmm vendor/rockchip/hardware/interfaces/neuralnetworks/ -j8
```

<!-- source: EN PDF p8; unit 35 -->

### 3.4 RK2118のためのRKNPUのランタイム・ライブラリ {#34-rknpu-runtime-library-for-rk2118}

<!-- source: EN PDF p8; unit 36 -->

RK2118 のハードウェアプラットフォームでは、RKNPU のランタイムライブラリファイルは RK2118 のシステム SDK にあります。Rockchip_RK2118_Quick_Start_RKNN_SDK_EN.pdf のセクション「Prepare RK2118 SDK」を参照してください。

<!-- source: EN PDF p9; unit 37 -->

## 4. . RKNN C API 説明 {#4-rknn-c-api-description}

<!-- source: EN PDF p9; unit 38 -->

### 4.1 各ハードウェアプラットフォームのC APIサポート {#41-c-api-support-of-each-hardware-platform}

<!-- source: EN PDF p9; unit 39 -->

異なるチッププラットフォームの異なるハードウェア特性により、RKNN C API インターフェイスとインターフェースパラメーターのサポートも異なります。各ハードウェアプラットフォームの RKNN C API インターフェイスサポートは、それぞれに示されています。

<!-- source: EN PDF p9; unit 40 -->

表4-1:

<!-- source: EN PDF p9; unit 41 -->

各ハードウェアプラットフォームの表4-1 RKNN C APIインターフェイスサポート

<!-- source: EN PDF p9,10; unit 42,43 -->

|  | RKNN C API の仕様 | RV1126B/RK3562/RK3566/ RK3568 | RK3576/RK3588 | RV1106/RV1103/ RV1103B/RV1106B | RK2118 |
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

<!-- source: EN PDF p10; unit 44 -->

rknn_query 機能を使用して各ハードウェアプラットフォームでサポートされているクエリパラメータは、表4 - 2:に示されます。

<!-- source: EN PDF p10; unit 45 -->

表4-2 ハードウェアプラットフォームごとにrknn_query機能でサポートされているクエリパラメータ

<!-- source: EN PDF p10; unit 46 -->

|  | rknn_queryのparams | RV1126B/RK3562/RK3566/ RK3568 | RK3576/ RK3588 | RV1106/RV1103/ RV1103B/RV1106B/RK2118 |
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

<!-- source: EN PDF p10; unit 47 -->

### 4.2 基本データ構造の定義 {#42-definition-of-basic-data-structcture}

<!-- source: EN PDF p10; unit 48 -->

#### rknn_sdk_version {#rknn_sdk_version}

<!-- source: EN PDF p10; unit 49 -->

RKNN SDKのバージョン情報を示すために、rknn_sdk_version の構造が使われています。以下の表は定義を示しています。

<!-- source: EN PDF p10; unit 50 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| api_version | 文字[] | SDK API のバージョン情報 |
| drv_version | 文字[] | SDK ドライバーバージョン情報 |

<!-- source: EN PDF p11; unit 51 -->

#### rknn_input_output_num {#rknn_input_output_num}

<!-- source: EN PDF p11; unit 52 -->

構造 rknn_input_output_num は入力と出力のテスタの数を表します、次のテーブルは定義を示します。

<!-- source: EN PDF p11; unit 53 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| n_input | uint32_t | 入力テンソルの数。 |
| n_output | uint32_t | 出力のテンソルの数。 |

<!-- source: EN PDF p11; unit 54 -->

#### rknn_input_range {#rknn_input_range}

<!-- source: EN PDF p11; unit 55 -->

構造 rknn_input_range は入力サポート形状リスト情報を表しています。入力インデックス、サポートされている形状の数、データレイアウトフォーマット、名前、形状リストが含まれています。特定の構造の定義は、次の表に示されています。

<!-- source: EN PDF p11; unit 56 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| インデックス | uint32_t | 入力のインデックス位置。 |
| shape_number | uint32_t | RKNNモデルでサポートされている入力形状の数です。 |
| フィードバック | rknn_tensor_format | 形状に対応したデータレイアウトフォーマット |
| 名前 | 文字[] | 入力の名前。 |
| dyn_range | uint32_t[][] | 複数の形状配列を含む2次元配列で、形状を最初に保存します。 |
| n_dims | uint32_t | 各形状配列の有効な寸法の数。 |

<!-- source: EN PDF p12; unit 57 -->

#### rknn_tensor_attr {#rknn_tensor_attr}

<!-- source: EN PDF p12; unit 58 -->

構造 rknn_tensor_attr はモデルのテノールの属性を表しています。次の表は定義を示しています。

<!-- source: EN PDF p12,13; unit 59,60 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| インデックス | uint32_t | 入力と出力のテンソルのインデックス位置を示します。 |
| n_dims | uint32_t | テンソル寸法の個数。 |
| ダイムス | uint32_t[] | 各次元の値は。 |
| 名前 | 文字[] | テナー名。 |
| n_elems | uint32_t | テンサーデータ要素の数。 |
| サイズ | uint32_t | テンサーデータのメモリサイズ。 |
| フィードバック | rknn_tensor_format | テンソル寸法のフォーマットは、以下の形式です。 RKNN_TENSOR_NCHW、RKNN_TENSOR_NHWC、RKNN_TENSOR_NC1HWC2 |
| 型 号 | rknn_tensor_type | テナーのデータタイプには次のデータタイプがあります: RKNN_TENSOR_FLOAT32、RKNN_TENSOR_FLOAT16、RKNN_TENSOR_INT8、RKNN_TENSOR_UINT8、RKNN_TENSOR_INT16、RKNN_TENSOR_UINT16、RKNN_TENSOR_INT32、RKNN_TENSOR_INT64、RKNN_TENSOR_BOOL |
| qnt_type | rknn_tensor_qnt_type | テンソルの量子化のタイプは、次の種類の量子化を持っています: RKNN_TENSOR_QNT_NONE:定量化されていません; RKNN_TENSOR_QNT_DFP:動的固定ポイント量子化; RKNN_TENSOR_QNT_AFFINE_ASYMMETRIC:非対称的な量子化。 |
| フリガナ | int8_t | RKNN_TENSOR_QNT_DFP:定量化パラメータ。 |
| スケール | フロート | RKNN_TENSOR_QNT_AFFINE_ASYMMETRIC:定量化パラメータ。 |
| w_stride | uint32_t | 実際に1行の画像データを保存するピクセル数。1行の有効なデータピクセル数と等しいもの + ハードウェアに埋め込まれた無効ピクセル数が、次の行に素早くジャンプする(単位:ピクセル)。 |
| size_with_stride | uint32_t | 実際のバイトサイズ画像データ(バイトサイズを含む無効ピクセル)。 |
| pass_through | uint8_t | 0: 変換されていないデータを意味します。 1: 変換されたデータ、注記:変換には正規化と量子化が含まれます。 |
| h_stride | uint32_t | これはマルチバッチ入力のコンテキストでのみ使用され、ユーザーが設定できます。 これにより、NPU がすべてのバッチのメモリアドレスの先頭を正しく読み出すことができる。 元のモデル入力高さ+ハードウェアに埋め込まれる無効ピクセル数と同等で、次の行へ素早くジャンプします。 値が0の場合、モデル入力高さ(単位:ピクセル)と同じです。 |

<!-- source: EN PDF p13; unit 61 -->

#### rknn_perf_detail {#rknn_perf_detail}

<!-- source: EN PDF p13; unit 62 -->

構造 rknn_perf_detailは、モデルの性能の詳細を表しています。 構造の定義は、次の表に示されます。(注:RV1106/RV1103/RV1106B/RV1103B/RK2118はサポートされていない)

<!-- source: EN PDF p13; unit 63 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| perf_data | チャイルド* | パフォーマンスの詳細には、文字列型に格納されているネットワークの各レイヤーの実行時間が含まれています。 |
| data_len | uint64_t | perf_dataの文字列型のデータ長。 |

<!-- source: EN PDF p13; unit 64 -->

#### rknn_perf_run {#rknn_perf_run}

<!-- source: EN PDF p13; unit 65 -->

構造 rknn_perf_runは、モデルの総推論時間を表しています。 構造の定義は、次の表に示されます。(注:RV1106/RV1103/RV1106B/RV1103B/RK2118はサポートされていない)

<!-- source: EN PDF p13; unit 66 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| run_duration | int64_t | マイクロ秒単位でネットワーク(入力/出力の設定を含む)の総推論時間。 |

<!-- source: EN PDF p14; unit 67 -->

#### rknn_mem_size {#rknn_mem_size}

<!-- source: EN PDF p14; unit 68 -->

構造 rknn_mem_size は、モデルを初期化したときにメモリ割り当てを表します。構造の定義は、次の表に示されます。

<!-- source: EN PDF p14; unit 69 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| total_weight_size | uint32_t | ネットワークの重みに割り当てられたメモリサイズ。 |
| total_internal_size | uint32_t | ネットワーク内部のテンソルに割り当てられたメモリサイズ。 |
| total_dma_allocated_size | uint64_t | ネットワークに割り当てられたすべてのdmaメモリサイズ。 |
| total_sram_size | uint32_t | NPU 用に予約した SRAM の RK3588 メモリサイズのみ (詳細は &lt;&lt;RK3588_NPU_SRAM_usage.md&gt;&gt; を参照)。 |
| free_sram_size | uint32_t | RK3588 専用、現在の利用可能な SRAM (詳細は &lt;&lt;RK3588_NPU_SRAM_usage.md&gt;&gt; を参照) 。 |
| 日报社(7月27日) | uint32_t | 受付中 |

<!-- source: EN PDF p14; unit 70 -->

#### rknn_tensor_mem {#rknn_tensor_mem}

<!-- source: EN PDF p14; unit 71 -->

構造 rknn_tensor_mem は、テンソルのメモリ情報を表しています。構造の定義は、次の表に示されています。

<!-- source: EN PDF p14; unit 72 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| virt_addr | 無効* | テンソルの仮想アドレス。 |
| phys_addr | uint64_t | テンソルの物理的なアドレス。 |
| fd | int32_t | テンソルのファイル記述子。 |
| オフセット | int32_t | fd と仮想アドレスのオフセット。 |
| サイズ | uint32_t | 実際のサイズは、テンソルです。 |
| フラグ | uint32_t | rknn_tensor_mem には、次の種類のフラグがあります。RKNN_TENSOR_MEMORY_FALGS_ALLOC_INSIDE: 実行時に rknn_tensor_mem 構造が作成されることを示します。 RKNN_TENSOR_MEMORY_FLAGS_FROM_FD: これは、fd によって作成された rknn_tensor_mem を表しています。 RKNN_TENSOR_MEMORY_FLAGS_FROM_PHYS: それは、物理的なアドレスによって生成された rknn_tensor_mem を表します。 ユーザーはフラグに注意を払う必要はありません。 |
| priv_data | 無効* | 個人情報。 |

<!-- source: EN PDF p15; unit 73 -->

#### rknn_input {#rknn_input}

<!-- source: EN PDF p15; unit 74 -->

構造 rknn_input は、rknn_inputs_set 関数にパラメーターとして使用されるモデルにデータ入力を表しています。次の表は定義を示しています。

<!-- source: EN PDF p15; unit 75 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| インデックス | uint32_t | この入力のインデックス位置。 |
| ブルガリア | 無効* | 入力データのバッファのポインタ。 |
| サイズ | uint32_t | 入力データのバッファのメモリサイズ。 |
| pass_through | uint8_t | 1 に設定すると、 buf は、あらかじめ処理することなくモデルの入力ノードに直接設定されます。 |
| 型 号 | rknn_tensor_type | 入力データの種類 |
| フィードバック | rknn_tensor_format | 入力データの形式。 |

<!-- source: EN PDF p15; unit 76 -->

#### rknn_output {#rknn_output}

<!-- source: EN PDF p15; unit 77 -->

構造 rknn_output は、rknn_outputs_get 関数にパラメーターとして使用されるモデルのデータ出力を表しています。この構造は、rknn_outputs_get を呼び出すとデータとともに割り当てられます。次の表は、rknn_output の各メンバーの定義を示しています。

<!-- source: EN PDF p15; unit 78 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| want_float | uint8_t | 出力データがフロートタイプに変換する必要があるかどうかを指示します。このフィールドはユーザーによって設定されます。 |
| is_prealloc | uint8_t | 出力データを格納するバッファがあらかじめ割り当てられているかどうかを指示します。このフィールドはユーザによって設定されます。 |
| インデックス | uint32_t | この出力のインデックス位置は、このフィールドはユーザが設定します。このフィールドはインターフェイスによって返されます。 |
| ブルガリア | 無効* | 出力データバッファを指すポインタは、インターフェイスによってこのフィールドが返されます。 |
| サイズ | uint32_t | バイト単位でデータバッファサイズを出力すると、インターフェイスによってこのフィールドが返されます。 |

<!-- source: EN PDF p16; unit 79 -->

#### rknn_init_extend {#rknn_init_extend}

<!-- source: EN PDF p16; unit 80 -->

構造 rknn_init_extend は、モデルが初期化されると拡張情報を表しています。 現在、RV1106/RV1103/RV1106B/RV1103B/98700904789/RK2118 では利用できません。 構造の定義は、次の表に示されています。

<!-- source: EN PDF p16; unit 81 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| ctx | rknn_context | 初期化した rknn_context オブジェクト。 |
| real_model_offset | int32_t | .rknn モデルファイルにある実際のオフセット。 初期化パラメータとしてファイルパスを使用するか、ゼロコピーモデルバッファとして有効です。 |
| real_model_size | uint32_t | rknnモデルファイルの実サイズ。 初期化パラメータとしてファイルパスを使用するか、ゼロコピーモデルバッファとして有効です。 |
| model_buffer_fd | int32_t | 初期化後、NPU が割り当てられたモデルメモリで表した fd は、RKNN_FLAG_MODEL_BUFFER_ZERO_COPY フラグで表します。 |
| model_buffer_flags | uint32_t | RKNN_FLAG_MODEL_BUFFER_ZERO_COPY フラグで初期化した後、モデルメモリが割り当てられたメモリフラグ。 |
| 予約済み | uint8_t[] | 保存されたデータ。 |

<!-- source: EN PDF p16; unit 82 -->

#### rknn_run_extend {#rknn_run_extend}

<!-- source: EN PDF p16; unit 83 -->

構造 rknn_run_extend は、モデルの推論中に拡張情報を表しています。 現在利用できません。 構造の定義は、次の表に示されます。

<!-- source: EN PDF p16; unit 84 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| frame_id | uint64_t | 現行の推論の枠のインデックス。 |
| non_block | int32_t | 0 はモードを妨げる、1 は非妨害モードを意味します、非妨げモードは rknn_run 呼出しがすぐに戻ることを意味します。 |
| timeout_ms | int32_t | ミリ秒単位の推論のタイムアウト。 |
| fence_fd | int32_t | ブロックされていない不本(未利用可能)のために。 |

<!-- source: EN PDF p16; unit 85 -->

#### rknn_output_extend {#rknn_output_extend}

<!-- source: EN PDF p16; unit 86 -->

構造 rknn_output_extend は、出力の拡張情報を取得することを意味します。 現在利用できません。 構造の定義は、次の表に示されます。

<!-- source: EN PDF p16; unit 87 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| frame_id | int32_t | 出力結果のフレームインデックス。 |

<!-- source: EN PDF p17; unit 88 -->

#### rknn_custom_string {#rknn_custom_string}

<!-- source: EN PDF p17; unit 89 -->

構造 rknn_custom_string は、RKNN モデルを変換する際にユーザが設定したカスタム文字列を表します。構造の定義は、次の表に示されます。

<!-- source: EN PDF p17; unit 90 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 文字列 | 文字[] | ユーザー定義の文字列。 |

<!-- source: EN PDF p18; unit 91 -->

### 4.3 基本APIの説明 {#43-description-of-basic-api}

<!-- source: EN PDF p18; unit 92 -->

#### rknn_init {#rknn_init}

<!-- source: EN PDF p18; unit 93 -->

rknn_init初期化機能は、rknn_contextオブジェクトを作成し、RKNNモデルをロードし、フラグとrknn_init_extend構造に基づいて特定の初期化動作を実行することです。

<!-- source: EN PDF p18; unit 94 -->

| API | rknn_init |
| --- | --- |
| 説明 | rknn コンテキストを初期化します。 |
| パラメータ | rknn_context *context: rknn_contextオブジェクトのポインタ。 |
|  | void *model: RKNNモデルのバイナリデータ、RKNNモデルのパス。 パラメータサイズが0を超えると、モデルはバイナリデータを表します。パラメータサイズが0と等しい場合、モデルはRKNNモデルパスを表します。 |
|  | uint32_tサイズ:バイナリデータにモデルが保存されると、モデルのサイズを示します。 パスとしてモデルが与えられたときのサイズは0です。 |
|  | uint32_t フラグ:初期化フラグ、デフォルト初期化の動作は 0 に設定する必要があります。 |
|  | rknn_init_extend:特定の初期化中に拡張情報。 現時点で無効な状態です。これはNULLに渡される必要があります。 共有重量を使うと、別のrknn_contextのポインタを別のモデルに渡す必要があります。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p18; unit 95 -->

サンプル コード:

<!-- source: EN PDF p18; unit 96 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
```

<!-- source: EN PDF p18; unit 97 -->

各初期化フラグは、次の通り説明されます。

<!-- source: EN PDF p18; unit 98 -->

RKNN_FLAG_COLLECT_PERF_MASK: 実行時にネットワークの各レイヤーの時間に問い合わせるために使用されます。

<!-- source: EN PDF p18; unit 99 -->

RKNN_FLAG_MEM_ALLOC_OUTSIDE: ユーザが割り当てられているモデルの入力、出力、重量、および中間のテンソルの記憶を示すのに使用されています。 主に2つの機能があります:

<!-- source: EN PDF p18; unit 100 -->

1\. メモリは、システム全体のメモリの全体的な配置を容易にするユーザによって割り当てられます。

<!-- source: EN PDF p18; unit 101 -->

2\。 特に記憶が非常に堅いRV1106/RV1103/RV1106B/RV1103B/RK2118のような状態のために、メモリ再使用のために使用される。

<!-- source: EN PDF p18; unit 102 -->

A型とモデルB型が2つあると仮定します。 これら2つのモデルはシリーズで動作するように設計されているため、2つのモデルの中間のテンソルのメモリを再利用できます。 サンプルコードは以下の通りです。

<!-- source: EN PDF p18,19; unit 103,104 -->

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

<!-- source: EN PDF p19; unit 105 -->

RKNN_FLAG_SHARE_WEIGHT_MEM:別のモデルの重量を共有するのに使用されて重量。 主に可変長モデル入力をシミュレートするために使用しました(RKNPUランタイムライブラリバージョンが1.5.0以上である後、この関数は動的形状機能に置き換えられます)。 例えば、いくつかのスピーチモデルでは入力長さが可変的ですが、NPUは可変長入力をサポートできないため、異なる解像度で複数のRKNNモデルを生成する必要があります。 それらの中、RKNNモデルが1個だけ、重量を持たずに、他のRKNNモデルも重量を持たない。 太りすぎなRKNNモデルを初期化する際に、このフラグを使うと、現在のコンテキストが完全なRKNNモデルの重みを共有できます。 AとBの解像度を2機種で要求すると仮定すると、以下の手順で利用プロセスが行われます。

<!-- source: EN PDF p19; unit 106 -->

1\. RKNN-Toolkit2 を使用して、A の解像度でモデルを生成します。

<!-- source: EN PDF p19; unit 107 -->

2\. RKNN-Toolkit2を使用して、重量なしで解像度Bでモデルを生成します。 rknn.config()では、remove_weightは真に設定する必要があります。 主な目的は、モデルBのサイズを減らすことです。

<!-- source: EN PDF p19; unit 108 -->

3\. ボード上で、モデルAを通常初期化します。

<!-- source: EN PDF p19; unit 109 -->

4\. RKNN_FLAG_SHARE_WEIGHT_MEMのフラグを通したモデルBを初期化します。

<!-- source: EN PDF p19; unit 110 -->

5\. 他は元の方法で使用する必要があります。 ボード参照コードは次のとおりです。

<!-- source: EN PDF p19; unit 111 -->

```c
rknn_context ctx_a, ctx_b;
rknn_init(&ctx_a, model_path_a, 0, 0, NULL);

rknn_init_extend extend;
extend.ctx = ctx_a;
rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_SHARE_WEIGHT_MEM, &extend);
```

<!-- source: EN PDF p19; unit 112 -->

RKNN_FLAG_COLLECT_MODEL_INFO_ONLY: 空のコンテキストを初期化するために使われます。 モデルは、重量メモリの合計サイズと中間のテンソルの合計サイズをクエリするためにrknn_queryインターフェイスを呼び出すことができますが、推論を実行することはできません。

<!-- source: EN PDF p19; unit 113 -->

RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE: ユーザがモデルの中間のテンソルが割り当てられていることを指示します。 複数のモデル間の中間のテンソルのメモリを管理し、再使用するのにユーザーによってよく使われます。

<!-- source: EN PDF p19; unit 114 -->

RKNN_FLAG_EXECUTE_FALLBACK_PRIOR_DEVICE_GPU: NPU がサポートしていないすべてのレイヤーが GPU 上で実行するのを好むことを示しますが、GPU 上で実行することが保証されていません。 実際の実行バックエンドデバイスは、オペレータのランタイム サポートに依存します。

<!-- source: EN PDF p19; unit 115 -->

RKNN_FLAG_ENABLE_SRAM: 中間のテンソルの記憶がSRAMに可能な限り割り当てられていることを示します;

<!-- source: EN PDF p19; unit 116 -->

RKNN_FLAG_SHARE_SRAM: 別のコンテキストのSRAMメモリアドレス空間を共有しようとする現在のコンテキストで使用されます。 現在のコンテキストが初期化されると、RKNN_FLAG_ENABLE_SRAMフラグが有効になっている必要があります。

<!-- source: EN PDF p20; unit 117 -->

RKNN_FLAG_DISABLE_PROC_HIGH_PRIORITY: 現在のコンテキストがデフォルトのプロセス優先度を使用することを指示します。このフラグが設定されていない場合は、プロセスの素晴らしい値が-19です。

<!-- source: EN PDF p20; unit 118 -->

RKNN_FLAG_DISABLE_FLUSH_INPUT_MEM_CACHE:ランタイムは入力のテンソルキャッシュをフラッシュしません。ユーザーは、入力テンソルがrknn_runを呼び出す前にキャッシュをフラッシュしていることを確認してください。

<!-- source: EN PDF p20; unit 119 -->

RKNN_FLAG_DISABLE_FLUSH_OUTPUT_MEM_CACHE: 実行時間は、出力のテンソルキャッシュを積極的にクリアしません。この場合、ユーザーがoutput_mem-&gt;virt_addrに直接アクセスしてキャッシュの一貫性の問題につながることができます。ユーザーがoutput_mem-&gt;virt_addrを使用するつもりなら、キャッシュをリフレッシュするためにrknn_mem_sync(ctx、mem、RKNN_MEMORY_SYNC_FROM_DEVICE)を利用する必要があります。このフラグは通常、NPUからの出力データがCPUアクセス時に使用されていない場合に使用されます。

<!-- source: EN PDF p20; unit 120 -->

RKNN_FLAG_MODEL_BUFFER_ZERO_COPY: これは、rknn_initインターフェイスの着信モデルバッファが、rknn_create_memまたはrknn_create_mem2インタフェースによって割り当てられたメモリであり、モデルバッファはランタイム内のメモリ占有を減らすために一度コピーする必要はありませんが、ユーザーは、モデルメモリがコンテキストが破壊される前に有効であることを確認する必要があります。 そして、コンテキストを破壊した後にメモリが無料です。 コンテキストを初期化するとき、rknn_init はインターフェイスの rknn_init_extend パラメータで、real_model_offset、real_model_size、model_buffer_fd、model_buffer_flags rknn_tensor_mem は rknn_create_mem2 インターフェイスに基づいて返されます。

<!-- source: EN PDF p20; unit 121 -->

RKNN_MEM_FLAG_ALLOC_NO_CONTEXT: rknn_create_mem2 インターフェイスを使用してメモリを割り当てるとき、このフラグを設定した後、ctx パラメータは 0 または NULL であることができます。 そのため、ユーザーは、コンテキストを初期化する前に NPU ドライバーによって割り当てられたメモリを取得でき、返されたメモリ構造は rknn_destroy_mem インターフェイスを使用してリリースされ、リリースされたインターフェースは、任意のコンテキストをパラメーターとして使用できます。 以下のような例のコード:

<!-- source: EN PDF p20; unit 122 -->

```c
 rknn_tensor_mem* model_mem = rknn_create_mem2(ctx, model_size,
RKNN_MEM_FLAG_ALLOC_NO_CONTEXT);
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

<!-- source: EN PDF p20; unit 123 -->

#### rknn_set_core_mask {#rknn_set_core_mask}

<!-- source: EN PDF p20; unit 124 -->

この関数は、NPU 内で実行される特定のコアを設定します。現在、RK3588 と RK3576 でのみ動作します。単一のコア NPU アーキテクチャでプラットフォームに設定されている場合、エラーコードを返します。

<!-- source: EN PDF p20,21; unit 125,126 -->

| API | rknn_set_core_mask |
| --- | --- |
| 説明 | NPU のコアをセットします。 |
| パラメータ | rknn_context コンテキスト: rknn コンテキストのオブジェクト。 |
|  | rknn_core_mask core_mask:NPUのコア設定の仕様。 それは次の選択を持っています: RKNN_NPU_CORE_AUTO : 自動モードを参照して、それはNPUの内側のアイドルコアを選択することを意味する; RKNN_NPU_CORE_0 : NPU0コアで実行します。 RKNN_NPU_CORE_1: NPU1コアで実行する。 RKNN_NPU_CORE_2: NPU2コアで実行する。 RKNN_NPU_CORE_0_1:NPU0とNPU1コアを同時に実行する。 RKNN_NPU_CORE_0_1_2:NPU0、NPU1とNPU2の両方で同時に実行。 RKNN_NPU_CORE_ALL:プラットフォームに応じてNPUコアのすべてで実行します。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p21; unit 127 -->

```c
rknn_context ctx;
rknn_core_mask core_mask = RKNN_NPU_CORE_0;
int ret = rknn_set_core_mask(ctx, core_mask);
```

<!-- source: EN PDF p21; unit 128 -->

マルチコアモード(RKNN_NPU_CORE_0_1とRKNN_NPU_CORE_0_1_2を有効にするとき)の場合、次のオプスはより良い加速を持っています: Conv、DepwiseConvolution、Add、Concat、Relu、Clip、Relu6、StresholdedRelu。 Prelu、LeakyRelu。 ほかのタイプのオペは、コア0にフォールバックして実行を継続します。 将来のアップデートでは、プールやConvTranpのようないくつかのオプスがサポートされます。

<!-- source: EN PDF p21; unit 129 -->

#### rknn_set_batch_core_num {#rknn_set_batch_core_num}

<!-- source: EN PDF p21; unit 130 -->

rknn_set_batch_core_num は、マルチバッチ RKNN モデルの NPU コア数 (RKNN ツールキット2 変換中に 1 を超える rknn_batch_size を設定することでエクスポートされたモデル) を指定します。この機能は、RK3588 と RK3576 プラットフォームのみをサポートしています。

<!-- source: EN PDF p21; unit 131 -->

| API | rknn_set_batch_core_num |
| --- | --- |
| 説明 | 複数のバッチRKNNモデルの実行にNPUコア数を設定します。 |
| パラメータ | rknn_context コンテキスト: rknn コンテキストのオブジェクト。 |
|  | int core_num: 実行するコアの数を指定します。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p21; unit 132 -->

サンプル コード:

<!-- source: EN PDF p21; unit 133 -->

```c
rknn_context ctx;
int ret = rknn_set_batch_core_num(ctx, 2);
```

<!-- source: EN PDF p21; unit 134 -->

#### rknn_dup_context {#rknn_dup_context}

<!-- source: EN PDF p21; unit 135 -->

rknn_dup_contextは同じモデルを参照する新しいコンテキストオブジェクトを作成します。新しいコンテキストは、複数のスレッドで同じモデルを実行する際にモデルの重みが再使用される必要がある状態に役立ちます(RV1106/RV1103/RV1106B/RV1103B/RK2118)。

<!-- source: EN PDF p22; unit 136 -->

| API | rknn_dup_context |
| --- | --- |
| 説明 | 同じモデルのコンテクストを新規作成し、モデルの重みを再利用します。 |
| パラメータ | rknn_context *context_in:rknn_contextオブジェクトのポインタ。 関数が呼び出された後、入力コンテキストの obejct は初期化されます。 |
|  | rknn_context *context_out: この新しい作成したオブジェクトに関する情報が返されるrknn_context出力オブジェクトのポインタ。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p22; unit 137 -->

サンプル コード:

<!-- source: EN PDF p22; unit 138 -->

```c
rknn_context ctx_in;
rknn_context ctx_out;
int ret = rknn_dup_context(&ctx_in, &ctx_out);
```

<!-- source: EN PDF p22; unit 139 -->

#### rknn_destroy {#rknn_destroy}

<!-- source: EN PDF p22; unit 140 -->

rknn_context とその関連リソースを解放するために使用される機能です。

<!-- source: EN PDF p22; unit 141 -->

| API | rknn_destroy |
| --- | --- |
| 説明 | rknn_contextオブジェクトとその関連リソースを破壊します。 |
| パラメータ | rknn_context コンテキスト: 破壊されるつもりである rknn_context オブジェクト。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p22; unit 142 -->

サンプル コード:

<!-- source: EN PDF p22; unit 143 -->

```c
rknn_context ctx;
int ret = rknn_destroy(ctx);
```

<!-- source: EN PDF p23; unit 144 -->

#### rknn_query {#rknn_query}

<!-- source: EN PDF p23; unit 145 -->

rknn_query は、モデル入力や出力情報、レイヤーバイレイヤー実行時間、モデルの合計推論時間、SDK バージョン、メモリ使用情報、ユーザー定義文字列などの情報をクエリできます。

<!-- source: EN PDF p23; unit 146 -->

| API | rknn_query |
| --- | --- |
| 説明 | モデルとSDKに関する情報を問い合わせます。 |
| パラメータ | rknn_context コンテキスト: rknn_contex のオブジェクト。 |
|  | rknn_query_cmd : クエリコマンド。 |
|  | void* info: クエリの結果を保存する構造オブジェクト。 |
|  | uint32_tのサイズ:情報構造の目的のサイズ。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p23; unit 147 -->

現在、SDK は、以下のクエリコマンドをサポートしています。

<!-- source: EN PDF p23,24; unit 148,149 -->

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

<!-- source: EN PDF p24; unit 150 -->

次に、各クエリコマンドを詳細に説明します。

<!-- source: EN PDF p24; unit 151 -->

##### 1. . SDKバージョンの問い合わせ {#1-query-the-sdk-version}

<!-- source: EN PDF p24; unit 152 -->

RKNN SDK のバージョン情報をクエリするために、RKNN_QUERY_SDK_VERSION コマンドを使うことができます。まず rknn_sdk_version 構造オブジェクトを作成する必要があります。

<!-- source: EN PDF p24; unit 153 -->

サンプル コード:

<!-- source: EN PDF p24; unit 154 -->

```c
rknn_sdk_version version;
ret = rknn_query(ctx, RKNN_QUERY_SDK_VERSION, &version,
         sizeof(rknn_sdk_version));
printf("sdk api version: %s\n", version.api_version);
printf("driver version: %s\n", version.drv_version);
```

<!-- source: EN PDF p24; unit 155 -->

##### 2. . 入力と出力のテンソルの数を問い合わせる {#2-query-the-number-of-input-and-output-tensor}

<!-- source: EN PDF p24; unit 156 -->

RKNN_QUERY_IN_OUT_NUMコマンドは、モデル入力と出力のTensor数をクエリするために使用できます。 rknn_input_output_num構造オブジェクトを最初に作成する必要があります。

<!-- source: EN PDF p24; unit 157 -->

サンプル コード:

<!-- source: EN PDF p24; unit 158 -->

```c
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));
printf("model input num: %d, output num: %d\n", io_num.n_input, io_num.n_output);
```

<!-- source: EN PDF p24; unit 159 -->

##### 3. . クエリ入力 テンソル属性(一般的な API インターフェイス用) {#3-query-input-tensor-attribute-for-general-api-interface}

<!-- source: EN PDF p25; unit 160 -->

コマンドは、モデル入力テンソルの属性をクエリするために、RKNN_QUERY_INPUT_ATTRコマンドを使うことができます。 最初に rknn_tensor_attr 構造オブジェクトを作成する必要があります(注: テーナー queried によって

<!-- source: EN PDF p25; unit 161 -->

RV1106/RV1103/RV1106B/RV1103B/RK2118はもともとネイティブに入ったテンソルです)。

<!-- source: EN PDF p25; unit 162 -->

サンプル コード:

<!-- source: EN PDF p25; unit 163 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
  input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p25; unit 164 -->

##### 4. . クエリ出力のTensor属性(一般的なAPIインターフェース用) {#4-query-output-tensor-attribute-for-general-api-interface}

<!-- source: EN PDF p25; unit 165 -->

出力モデルのTensorの属性をクエリするために、RKNN_QUERY_OUTPUT_ATTRコマンドを使うことができます。まず、rknn_tensor_attr構造オブジェクトを作成する必要があります。

<!-- source: EN PDF p25; unit 166 -->

サンプル コード:

<!-- source: EN PDF p25; unit 167 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
  output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_OUTPUT_ATTR, &(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p25; unit 168 -->

##### 5. .. モデルの層別レイヤー推論時間 {#5-query-layer-by-layer-inference-time-of-model}

<!-- source: EN PDF p25; unit 169 -->

rknn_run インターフェイスが呼び出されると、RKNN_QUERY_PERF_DETAIL コマンドはマイクロ秒単位のレイヤー・バイ・レイヤー・インフェレンス・タイムを照会するために使用できます。このコマンドを使用する前提は、rknn_init インターフェイスのフラグ・パラメータが RKNN_FLAG_COLLECT_PERF_MASK フラグを含む必要があることです。

<!-- source: EN PDF p25; unit 170 -->

サンプル コード:

<!-- source: EN PDF p25; unit 171 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, RKNN_FLAG_COLLECT_PERF_MASK, NULL);
...
ret = rknn_run(ctx,NULL);
...
rknn_perf_detail perf_detail;
ret = rknn_query(ctx, RKNN_QUERY_PERF_DETAIL, &perf_detail, sizeof(perf_detail));
```

<!-- source: EN PDF p25; unit 172 -->

##### 6. .. モデルの合計推論時間を問い合わせる {#6-query-total-inference-time-of-model}

<!-- source: EN PDF p25; unit 173 -->

rknn_run インターフェイスが呼び出された後、RKNN_QUERY_PERF_RUN コマンドは、マイクロ秒でモデル(入力/出力の設定を含む)の推論時間を照会するために使用することができます。

<!-- source: EN PDF p25; unit 174 -->

サンプル コード:

<!-- source: EN PDF p25; unit 175 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
...
ret = rknn_run(ctx,NULL);
...
rknn_perf_run perf_run;
ret = rknn_query(ctx, RKNN_QUERY_PERF_RUN, &perf_run, sizeof(perf_run));
```

<!-- source: EN PDF p26; unit 176 -->

##### 7. . モデルのメモリ割り当てをクエリする {#7-query-the-memory-allocation-of-the-model}

<!-- source: EN PDF p26; unit 177 -->

rknn_initインターフェイスが呼び出されると、ユーザーが自身でネットワークのメモリを割り当てる必要があるとき、RKNN_QUERY_MEM_SIZEコマンドは、モデルの体重とネットワーク内の内部メモリ(入力と出力を除く)を照会するために使用できます。 このコマンドを使用する要件は、rknn_initインターフェイスのフラグパラメータがRKNN_FLAG_MEM_ALLOC_OUTSIDEフラグを有効にする必要があることです。

<!-- source: EN PDF p26; unit 178 -->

サンプル コード:

<!-- source: EN PDF p26; unit 179 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, RKNN_FLAG_MEM_ALLOC_OUTSIDE , NULL);
rknn_mem_size mem_size;
ret = rknn_query(ctx, RKNN_QUERY_MEM_SIZE, &mem_size, sizeof(mem_size));
```

<!-- source: EN PDF p26; unit 180 -->

##### 8. . モデル内のユーザー定義文字列をクエリする {#8-query-user-defined-string-in-the-model}

<!-- source: EN PDF p26; unit 181 -->

rknn_init インターフェイスが呼び出されると、RKNN モデルを生成する際にユーザがカスタム文字列を追加した場合には、RKNN_QUERY_CUSTOM_STRING コマンドはユーザー定義の文字列を取得するために使用できます。例えば、RKNN モデルを変換するとき、ユーザーは「RGB」のカスタム文字で埋め込まれて、RKNN モデルの入力は BGR 形式の 3 チャンネル画像であるということを識別します。実行時に、データは「RGB」に基づいて変換されます。

<!-- source: EN PDF p26; unit 182 -->

サンプル コード:

<!-- source: EN PDF p26; unit 183 -->

```c
rknn_context ctx;
int ret = rknn_init(&ctx, model_data, model_data_size, 0, NULL);
rknn_custom_string custom_string;
ret = rknn_query(ctx, RKNN_QUERY_CUSTOM_STRING, &custom_string, sizeof(custom_string));
```

<!-- source: EN PDF p26; unit 184 -->

##### 9. . ネイティブ入力テンソル属性をクエリ(ゼロコピーAPIインターフェースの場合) {#9-query-native-input-tensor-attribute-for-zero-copy-api-interface}

<!-- source: EN PDF p26; unit 185 -->

RKNN_QUERY_NATIVE_INPUT_ATTRコマンド(RKNN_QUERY_NATIVE_NC1HWC2_INPUT_ATTRと同じ)は、モデル入力テンソルのネイティブ属性をクエリするために使用できます。 ユーザーは、まずrknn_tensor_attr構造オブジェクトを作成する必要があります。

<!-- source: EN PDF p26; unit 186 -->

サンプル コード:

<!-- source: EN PDF p26; unit 187 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
  input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_NATIVE_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p26; unit 188 -->

##### 日 時 ネイティブ出力の tensor 属性をクエリします(ゼロコピー API インターフェイスの場合) {#10-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source: EN PDF p26; unit 189 -->

RKNN_QUERY_NATIVE_OUTPUT_ATTRコマンド(RKNN_QUERY_NATIVE_NC1HWC2_OUTPUT_ATTRと同じ)は、モデル出力テンソルのネイティブ属性をクエリするために使用できます。 ユーザーは、まずrknn_tensor_attr構造オブジェクトを作成する必要があります。

<!-- source: EN PDF p26; unit 190 -->

サンプル コード:

<!-- source: EN PDF p27; unit 191 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
  output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_NATIVE_OUTPUT_ATTR,
&(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p27; unit 192 -->

##### 11.11.11 ネイティブ出力の tensor 属性をクエリします(ゼロコピー API インターフェイスの場合) {#11-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source: EN PDF p27; unit 193 -->

コマンドRKNN_QUERY_NATIVE_NHWC_INPUT_ATTRは、モデル入力テンソルのNHWC属性をクエリするために使用できます。 ユーザーは、rknn_tensor_attr構造オブジェクトを最初に作成する必要があります。

<!-- source: EN PDF p27; unit 194 -->

サンプル コード:

<!-- source: EN PDF p27; unit 195 -->

```c
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++) {
  input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_NATIVE_NHWC_INPUT_ATTR,
&(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p27; unit 196 -->

##### 日 時 ネイティブ出力の tensor 属性をクエリします(ゼロコピー API インターフェイスの場合) {#12-query-native-output-tensor-attribute-for-zero-copy-api-interface}

<!-- source: EN PDF p27; unit 197 -->

出力モデルのNHWC属性をクエリするために、RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTRコマンドを使うことができます。ユーザーはまずrknn_tensor_attr構造オブジェクトを作成する必要があります。

<!-- source: EN PDF p27; unit 198 -->

サンプル コード:

<!-- source: EN PDF p27; unit 199 -->

```c
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++) {
  output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTR,
&(output_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p27,27; unit 200,201 -->

##### 日 時 RKNNモデルがサポートする動的入力形状情報(注:RV1106/RV1103/RV1106B/RV1103B/RK2118はこのインターフェイスをサポートしていません) {#13-query-the-dynamic-input-shape-information-supported-by-the-rknn-model-note-rv1106rv1103rv1106brv1103brk2118-does-not-support-this-interface}

<!-- source: EN PDF p27; unit 202 -->

rknn_init インターフェイスが呼び出された後、入力形状の数、入力形状の一覧、入力形状のレイアウトや名前、その他情報など、モデルがサポートする入力形状情報を照会するために、RKNN_QUERY_INPUT_DYNAMIC_RANGE コマンドで渡します。 rknn_input_range 構造オブジェクトは最初に作成する必要があります。

<!-- source: EN PDF p27; unit 203 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p27; unit 204 -->

```c
rknn_input_range dyn_range[io_num.n_input];
memset(dyn_range, 0, io_num.n_input * sizeof(rknn_input_range));
for (uint32_t i = 0; i < io_num.n_input; i++) {
  dyn_range[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_INPUT_DYNAMIC_RANGE, &dyn_range[i],
sizeof(rknn_input_range));
}
```

<!-- source: EN PDF p28,28; unit 205,206 -->

##### 日 時 モデルバッファのメモリ情報(注:RV1106/RV1103/RV1106B/RV1103B/RK2118はこのインターフェイスをサポートしていません) {#14-query-the-memory-information-of-model-buffernote-rv1106rv1103rv1106brv1103brk2118-does-not-support-this-interface}

<!-- source: EN PDF p28; unit 207 -->

rknn_init インターフェイスが呼び出されると、RKNN_QUERY_DEVICE_MEM_INFO コマンドは、fd や物理アドレスを含む実行時に生成されたモデルバッファの属性を照会できます。

<!-- source: EN PDF p28; unit 208 -->

```c
rknn_tensor_mem mem_info;
memset(&mem_info, 0, sizeof(mem_info));
ret = rknn_query(ctx, RKNN_QUERY_DEVICE_MEM_INFO, &mem_info, sizeof(mem_info));
```

<!-- source: EN PDF p28; unit 209 -->

##### 15. . RKNNモデルで現在使用している入力動的形状をクエリ {#15-query-the-input-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source: EN PDF p28; unit 210 -->

rknn_set_input_shapes インターフェイスが呼び出された後、RKNN_QUERY_CURRENT_INPUT_ATTR コマンドでモデルが現在使用している入力属性情報を照会します。 rknn_tensor_attr構造は、最初に作成する必要があります(注記:

<!-- source: EN PDF p28; unit 211 -->

RV1106/RV1103/RV1103B/RV1106B/RK2118はこの命令を支えません。

<!-- source: EN PDF p28; unit 212 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p28; unit 213 -->

```c
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++) {
  cur_input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p28; unit 214 -->

##### 16. . RKNNモデルで現在使用している出力動的形状をクエリ {#16-query-the-output-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source: EN PDF p28; unit 215 -->

rknn_set_input_shapes インターフェイスが呼び出された後、RKNN_QUERY_CURRENT_OUTPUT_ATTR コマンドでモデルが現在使用している出力属性情報を照会します。 rknn_tensor_attr構造は、最初に作成する必要があります(注記:

<!-- source: EN PDF p28; unit 216 -->

RV1106/RV1103/RV1103B/RV1106B/RK2118はこの命令を支えません。

<!-- source: EN PDF p28; unit 217 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p28; unit 218 -->

```c
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++) {
  cur_output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p28; unit 219 -->

##### 17. . RKNNモデルで現在使用しているネイティブ入力動的形状をクエリ {#17-query-the-native-input-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source: EN PDF p28; unit 220 -->

rknn_set_input_shapes インターフェイスが呼び出された後、RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR コマンドでモデルが現在使用しているネイティブ入力属性情報を照会します。 rknn_tensor_attr構造は、最初に作成する必要があります(注記:

<!-- source: EN PDF p28; unit 221 -->

RV1106/RV1103/RV1103B/RV1106B/RK2118はこの命令を支えません。

<!-- source: EN PDF p28; unit 222 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p29; unit 223 -->

```c
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++) {
  cur_input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR,
&(cur_input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p29; unit 224 -->

##### 18. . RKNNモデルで現在使用しているネイティブ出力の動的形状をクエリ {#18-query-the-native-output-dynamic-shape-currently-used-by-the-rknn-model}

<!-- source: EN PDF p29; unit 225 -->

rknn_set_input_shapes インターフェイスが呼び出された後、RKNN_QUERY_CURRENT_OUTPUT_ATTR コマンドでモデルが現在使用しているネイティブ出力属性情報を照会します。 rknn_tensor_attr構造は、最初に作成する必要があります(注記:

<!-- source: EN PDF p29; unit 226 -->

RV1106/RV1103/RV1103B/RV1106B/RK2118はこの命令を支えません。

<!-- source: EN PDF p29; unit 227 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p29; unit 228 -->

```c
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++) {
  cur_output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
}
```

<!-- source: EN PDF p30; unit 229 -->

#### rknn_inputs_set {#rknn_inputs_set}

<!-- source: EN PDF p30; unit 230 -->

モデルはrknn_inputs_set機能によって置くことができます入力データ。 複数の入力に対応できる機能で、それぞれrknn_input構造物オブジェクトです。 ユーザーは、rknn_inputs_set関数(注:RV1106/RV1103/RV1103B/RV1106B/RK2118)で渡る前に、これらのオブジェクトフィールドを設定する必要があります。

<!-- source: EN PDF p30; unit 231 -->

| API | rknn_inputs_set |
| --- | --- |
| 説明 | 型式入力データをセットします。 |
| パラメータ | rknn_context コンテキスト: rknn_contex のオブジェクト。 |
|  | uint32_t n_inputs: 入力数。 |
|  | rknn_input入力[]: rknn_inputの配列。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p30; unit 232 -->

サンプル コード:

<!-- source: EN PDF p30; unit 233 -->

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

<!-- source: EN PDF p30; unit 234 -->

#### rknn_run {#rknn_run}

<!-- source: EN PDF p30; unit 235 -->

rknn_run 関数はモデルの推論を行います。入力データは、rknn_inputs_set 関数または rknn_run が呼び出される前にゼロコピーインターフェイスで構成する必要があります。

<!-- source: EN PDF p30; unit 236 -->

| API | rknn_run |
| --- | --- |
| 説明 | モデルの推論を実行します。 |
| パラメータ | rknn_context コンテキスト: rknn_contex のオブジェクト。 |
|  | rknn_run_extend*は拡張機能の拡張機能です。 現在使用しているものではなく、NULLのみを承諾したもの。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p30; unit 237 -->

サンプル コード:

<!-- source: EN PDF p30; unit 238 -->

```c
ret = rknn_run(ctx, NULL);
```

<!-- source: EN PDF p31; unit 239 -->

#### rknn_outputs_get {#rknn_outputs_get}

<!-- source: EN PDF p31; unit 240 -->

rknn_outputs_get 関数は、モデルから出力データを取得できます。この関数は、関数が呼び出される前に、作成し、回転時に初期化する必要がある rknn_output 構造オブジェクト(注: RV1106/RV1103/RV1106B/RV1103B/RK2118 未サポート)です。

<!-- source: EN PDF p31; unit 241 -->

出力データにバッファを格納する2つの方法があります。

<!-- source: EN PDF p31; unit 242 -->

1\. ユーザはバッファを割り当て、解放します。この場合、rknn_output.is_preallocは1に設定する必要があります。rknn_output.bufはユーザーの割り当てられたバッファにポイントします。

<!-- source: EN PDF p31; unit 243 -->

2\. 一方は、rknnによって割り当てられます。 この時点で、rknn_output .is_preallocは0に設定する必要があります。 関数が実行されると、rknn_output.bufは出力データを生成し、保存します。

<!-- source: EN PDF p31; unit 244 -->

| API | rknn_outputs_get |
| --- | --- |
| 説明 | 出力データをモデルに差し込みます。 |
| パラメータ | rknn_context コンテキスト: rknn_context のオブジェクト。 |
|  | uint32_t n_outputs:出力数。 |
|  | rknn_output出力[]: rknn_outputの配列。 |
|  | rknn_run_extend* は、拡張機能の確保、現在使用していません。 NULLのみの対応 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p31; unit 245 -->

サンプル コード:

<!-- source: EN PDF p31; unit 246 -->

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

<!-- source: EN PDF p31; unit 247 -->

#### rknn_outputs_release {#rknn_outputs_release}

<!-- source: EN PDF p31; unit 248 -->

rknn_outputs_release 関数は、rknn_output オブジェクトの関連リソースを解放します。

<!-- source: EN PDF p31; unit 249 -->

| API | rknn_outputs_release |
| --- | --- |
| 説明 | rknn_outputオブジェクトを解放します。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | uint32_t n_outputs:出力数。 |
|  | rknn_output 出力[]: rknn_output の配列がリリースされる。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p31; unit 250 -->

サンプル コード:

<!-- source: EN PDF p32; unit 251 -->

```c
ret = rknn_outputs_release(ctx, io_num.n_output, outputs);
```

<!-- source: EN PDF p32; unit 252 -->

#### rknn_create_mem_from_phys {#rknn_create_mem_from_phys}

<!-- source: EN PDF p32; unit 253 -->

ユーザーがNPUのメモリを割り当てたい場合、rknn_create_mem_from_phys機能はrknn_tensor_mem構造を作成し、ポインタを返すことができます。 この機能は、物理的なアドレス、仮想アドレス、サイズ、およびrknn_tensor_mem構造への外部メモリに関連する情報を渡します。

<!-- source: EN PDF p32; unit 254 -->

| API | rknn_create_mem_from_phys |
| --- | --- |
| 説明 | rknn_tensor_mem構造を作成し、物理アドレスを介してメモリを割り当てます。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | uint64_t phys_addr: バッファの物理的なアドレス。 |
|  | *virt_addr: バッファの仮想アドレス、fdに対応するメモリの開始アドレスです。 |
|  | uint32_tのサイズ:緩衝のサイズ。 |
| 戻る | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |

<!-- source: EN PDF p32; unit 255 -->

サンプル コード:

<!-- source: EN PDF p32; unit 256 -->

```c
//suppose we have got buffer information as input_phys, input_virt and size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem_from_phys(ctx, input_phys, input_virt, size);
```

<!-- source: EN PDF p33; unit 257 -->

#### rknn_create_mem_from_fd {#rknn_create_mem_from_fd}

<!-- source: EN PDF p33; unit 258 -->

ユーザーがNPUのメモリを割り当てたい場合、rknn_create_mem_from_fdはrknn_tensor_mem構造を作成し、ポインタを返します。この機能はファイル記述子、論理アドレスおよびサイズで満たされ、外部メモリに関連する情報はrknn_tensor_mem構造に割り当てられます。

<!-- source: EN PDF p33; unit 259 -->

| API | rknn_create_mem_from_fd |
| --- | --- |
| 記述 変数 | rknn_tensor_mem構造を作成し、ファイル記述子を通してメモリを割り当てます。 |
|  | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | int32_t fd: バッファのファイル記述子。 |
|  | *virt_addr: バッファの仮想アドレス、fd の先頭を示します。 |
|  | uint32_tのサイズ:緩衝のサイズ。 |
|  | int32_tオフセット:ファイル記述子と仮想アドレスに対応するオフセット。 |
| 戻る | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |

<!-- source: EN PDF p33; unit 260 -->

サンプル コード:

<!-- source: EN PDF p33; unit 261 -->

```c
//suppose we have got buffer information as input_fd, input_virt and size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem_from_fd(ctx, input_fd, input_virt, size, 0);
```

<!-- source: EN PDF p33; unit 262 -->

#### rknn_create_mem {#rknn_create_mem}

<!-- source: EN PDF p33; unit 263 -->

ユーザーがNPUで直接使用できるメモリを割り当てたい場合、rknn_create_mem関数は、ユーザが指定したメモリサイズを割り当て、rknn_tensor_mem構造を返すことができます。

<!-- source: EN PDF p33; unit 264 -->

| API | rknn_create_mem |
| --- | --- |
| 説明 | 実行時に内部でrknn_tensor_mem構造を作成し、メモリを割り当てます。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | uint32_tのサイズ:緩衝のサイズ。 |
| 戻る | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |

<!-- source: EN PDF p33; unit 265 -->

サンプル コード:

<!-- source: EN PDF p33; unit 266 -->

```c
//suppose we have got buffer size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem(ctx, size);
```

<!-- source: EN PDF p34; unit 267 -->

#### rknn_create_mem2 {#rknn_create_mem2}

<!-- source: EN PDF p34; unit 268 -->

ユーザーがNPUで直接使用できるメモリを割り当てたい場合、rknn_create_mem2関数は、ユーザが指定したメモリサイズとメモリタイプを割り当て、rknn_tensor_mem構造を返すことができます。

<!-- source: EN PDF p34; unit 269 -->

| API | rknn_create_mem2 |
| --- | --- |
| 説明 | 実行時に内部でrknn_tensor_mem構造を作成し、メモリを割り当てます。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | uint64_tのサイズ:緩衝のサイズ。 |
|  | uint64_t alloc_flags: 割り当てられたメモリがキャッシュ可能かどうかを制御します。 RKNN_FLAG_MEMORY_CACHEABLE:キャッシュ可能なメモリを作成します。 RKNN_FLAG_MEMORY_NON_CACHEABLE: キャッシュできないメモリを作成。 RKNN_FLAG_MEMORY_FLAGS_DEFAULT:RKNN_FLAG_MEMORY_CACHEABLEとサメ |
| 戻る | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |

<!-- source: EN PDF p34; unit 270 -->

rknn_create_mem2とrknn_create_memの主な違いは、rknn_create_mem2がalloc_flagsをもたらすことです。これは、割り当てられたメモリがキャッシュ可能かどうかを指定できます。ただし、rknn_create_memは指定できません。デフォルトはキャッシュ可能です。

<!-- source: EN PDF p34; unit 271 -->

サンプル コード:

<!-- source: EN PDF p34; unit 272 -->

```c
//suppose we have got buffer size
rknn_tensor_mem* input_mems [1];
input_mems[0] = rknn_create_mem2(ctx, size, RKNN_FLAG_MEMORY_NON_CACHEABLE);
```

<!-- source: EN PDF p34; unit 273 -->

#### rknn_destroy_mem {#rknn_destroy_mem}

<!-- source: EN PDF p34; unit 274 -->

rknn_destroy_mem は、rknn_tensor_mem 構造を破壊します。ただし、ユーザが割り当てるメモリは手動で解放する必要があります。

<!-- source: EN PDF p34; unit 275 -->

| API | rknn_destroy_mem |
| --- | --- |
| 説明 | 破壊的な rknn_tensor_mem 構造。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p34; unit 276 -->

サンプル コード:

<!-- source: EN PDF p34; unit 277 -->

```c
rknn_tensor_mem* input_mems [1];
int ret = rknn_destroy_mem(ctx, input_mems[0]);
```

<!-- source: EN PDF p35; unit 278 -->

#### rknn_set_weight_mem {#rknn_set_weight_mem}

<!-- source: EN PDF p35; unit 279 -->

ユーザがネットワークの重みに対して割り当てられたメモリがある場合、対応するrknn_tensor_mem構造を初期化した後、NPUはrknn_set_weight_mem関数を介してメモリを使用することができます。この機能は、rknn_runを呼び出す前に呼び出される必要があります。

<!-- source: EN PDF p35; unit 280 -->

| API | rknn_set_weight_mem |
| --- | --- |
| 説明 | 重み記憶情報を含むrknn_tensor_mem構造をセットアップします。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | rknn_tensor_mem*: テンソル記憶情報構造ポインタ。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p35; unit 281 -->

サンプル コード:

<!-- source: EN PDF p35; unit 282 -->

```c
rknn_tensor_mem* weight_mems [1];
int ret = rknn_set_weight_mem(ctx, weight_mems[0]);
```

<!-- source: EN PDF p35; unit 283 -->

#### rknn_set_internal_mem {#rknn_set_internal_mem}

<!-- source: EN PDF p35; unit 284 -->

ユーザがネットワーク内の内部のテンソルに対して割り当てられたメモリがある場合、対応するrknn_tensor_mem構造を初期化した後、NPUはrknn_set_internal_mem関数を介してメモリを使用することができます。 この機能は、rknn_runを呼び出す前に呼び出される必要があります。

<!-- source: EN PDF p35; unit 285 -->

| API | rknn_set_internal_mem |
| --- | --- |
| 説明 | ネットワーク内の内部のテンソルメモリ情報を含むrknn_tensor_mem構造を設定します。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | rknn_tensor_mem*: テンサー記憶情報構造へのポインタ。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p35; unit 286 -->

サンプル コード:

<!-- source: EN PDF p35; unit 287 -->

```c
rknn_tensor_mem* internal_tensor_mems [1];
int ret = rknn_set_internal_mem(ctx, internal_tensor_mems[0]);
```

<!-- source: EN PDF p35; unit 288 -->

#### rknn_set_io_mem {#rknn_set_io_mem}

<!-- source: EN PDF p35; unit 289 -->

ユーザがネットワーク内の入力/出力のテンソルに対して、対応するrknn_tensor_mem構造を初期化した後に、NPUはrknn_set_io_mem関数を介してメモリを使用することができます。この機能は、rknn_runを呼び出す前に呼び出される必要があります。

<!-- source: EN PDF p35,36; unit 290,291 -->

| API | rknn_set_io_mem |
| --- | --- |
| 説明 | ネットワーク内の入力/出力のテンソルメモリ情報を含むrknn_tensor_mem構造を設定します。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | rknn_tensor_mem*: テンサー記憶情報構造へのポインタ。 |
|  | rknn_tensor_attr *:入力または出力のテンソルバッファの属性。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p36; unit 292 -->

サンプル コード:

<!-- source: EN PDF p36; unit 293 -->

```c
rknn_tensor_attr output_attrs[1];
rknn_tensor_mem* output_mems[1];
ret = rknn_query(ctx, RKNN_QUERY_NATIVE_OUTPUT_ATTR, &(output_attrs[0]), sizeof(rknn_tensor_attr));
output_mems[0] = rknn_create_mem(ctx, output_attrs[0].size_with_stride);
rknn_set_io_mem(ctx, output_mems[0], &output_attrs[0]);
```

<!-- source: EN PDF p36; unit 294 -->

#### rknn_set_input_shape(非推奨) {#rknn_set_input_shapedeprecated}

<!-- source: EN PDF p36; unit 295 -->

このインターフェースは廃止されました。入力形状をバインドするためにrknn_set_input_shapesインターフェイスを利用してください。現在のバージョンは利用できません。このインタフェースを引き続き使用したい場合は、バージョン1.5.0 SDKを使用し、バージョン1.5.0の使い方ガイドドキュメントを参照してください。

<!-- source: EN PDF p37; unit 296 -->

#### rknn_set_input_shapes {#rknn_set_input_shapes}

<!-- source: EN PDF p37; unit 297 -->

動的形状入力 RKNN モデルでは、現在使用している入力形状は、インフェレンスの前に指定する必要があります。インターフェイスは、入力数と rknn_tensor_attr 配列で渡します。これは、各入力形状と対応するデータレイアウト情報を含みます。各 rknn_tensor_attr 構造オブジェクトのインデックス、名前、形状(ダイム)およびメモリレイアウト情報(fmt)が満たされる必要があります。 rknn_tensor_attr 構造体の他のメンバーは設定する必要はありません。 このインターフェイスを使用する前に、rknn_query 関数を使用して、入力形状の数と RKNN モデルがサポートされている動的形状のリストを照会することができます。入力データの形状は、モデルがサポートされている入力形状のリストにある必要があります。初めて実行するか、新しい入力形状を切り替えるときは、このインターフェイスを新しい形状を設定する必要があります。そうしないで、このインターフェイスを繰り返し呼び出しする必要はありません。

<!-- source: EN PDF p37; unit 298 -->

| API | rknn_set_input_shapes |
| --- | --- |
| 説明 | 現行のモデルで使われている入力形状を設定します。 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | uint32_t n_inputs:入力テンソルの数。 |
|  | rknn_tensor_attr *:入力形状のすべての情報を渡すためのテンソルの属性配列ポインタ。 ユーザは、各入力属性構造のインデックス、名前、ダイム、fmt、n_dimsメンバーを設定する必要があります。また、他のメンバーは設定する必要はありません。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p37; unit 299 -->

サンプル コード:

<!-- source: EN PDF p37; unit 300 -->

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

<!-- source: EN PDF p38; unit 301 -->

#### rknn_mem_sync {#rknn_mem_sync}

<!-- source: EN PDF p38; unit 302 -->

rknn_create_mem 関数によって作成されたメモリは、デフォルトでキャッシュ可能なフラグを持っています。キャッシュ可能なフラグで作成されるメモリでは、CPU と NPU が同時に使用している場合、キャッシュの動作はデータ一貫性の問題を引き起こします。このインターフェイスは、このメモリ内の CPU と NPU がアクセスしたデータを一貫性のある状態に保つために、キャッシュ可能なフラグで作成したメモリを同期させるために使用されます。

<!-- source: EN PDF p38; unit 303 -->

| API | rknn_mem_sync |
| --- | --- |
| 説明 | CPUキャッシュとDDRデータを同期 |
| パラメータ | rknn_context コンテキスト: rknn_context オブジェクト。 |
|  | rknn_tensor_mem* メモ: テンソルメモリ情報構造ポインタ。 |
|  | rknn_mem_sync_modeモード: 爽やかなCPUキャッシュとDDRデータ用のモードを示します。 RKNN_MEMORY_SYNC_TO_DEVICE: CPU キャッシュデータを DDR に同期させることを指示します。 このモードは通常、NPUがCPUがメモリに書き込みした後に同じメモリにアクセスする前に、キャッシュバックにデータを書き込みするために使われます。 RKNN_MEMORY_SYNC_FROM_DEVICE: DDR データを CPU キャッシュに同期させることを指示します。 メモリにNPUが書き込みした後に通常使われます。 このモードを使用して、CPUが同じメモリにアクセスし、CPUがDDRからデータを再読み込みする次回の時にキャッシュデータを無効にします。 RKNN_MEMORY_SYNC_BIDIRECTIONAL: CPU キャッシュデータを DDR に同期し、CPU が DDR からデータを再読み込みするという指示を示します。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p38; unit 304 -->

サンプル コード:

<!-- source: EN PDF p38; unit 305 -->

```c
ret =rknn_mem_sync(ctx, &outputs[0].mem,
RKNN_MEMORY_SYNC_FROM_DEVICE);
if (ret < 0) {
  fprintf(stderr, " rknn_mem_sync error! ret=%d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p39; unit 306 -->

### 4.4 マトリックスの乗算データ構造の定義 {#44-definition-of-matrix-multiplication-data-structure}

<!-- source: EN PDF p39; unit 307 -->

#### rknn_matmul_info {#rknn_matmul_info}

<!-- source: EN PDF p39; unit 308 -->

rknn_matmul_infoは、行列の乗算、入力と出力の行列のデータ型およびメモリ配置のサイズを含む行列の乗算を実行するための仕様情報を示します。構造の定義は、次の表に示されています。

<!-- source: EN PDF p39,40; unit 309,310 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| M | int32_t | 行数の行数。 |
| K | int32_t | 行列の列数。 |
| N | int32_t | B行列の列数。 |
| 型 号 | rknn_matmul_type | 入力と出力の行列のデータタイプ: RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32: 行列AとBがタイプfloat16であることを示し、行列Cはタイプフロートのである; RKNN_INT8_MM_INT8_TO_INT32: 行列AとBは型int8であり、行列Cは型int32であることを示します; RKNN_INT8_MM_INT8_TO_INT8: 行列AとBは型int8のインテットを、 行列Cは型int8のことです。RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16::: 行列AとBがタイプfloat16のマトリクスであり、行列Cはタイプfloat16です。 RKNN_FLOAT16_MM_INT8_TO_FLOAT32:行列Aは型float16のマトリクスAが、行列Bは型int8であり、行列Cはタイプフロートであることを示します。 RKNN_FLOAT16_MM_INT8_TO_FLOAT16:行列Aはfloat16の型であるインテージ、行列Bは型int8です、 行列Cはタイプfloat16です。RKNN_FLOAT16_MM_INT4_TO_FLOAT32:行列Aが型float16、行列Bは型int4であり、行列Cはタイプフロートです。 RKNN_FLOAT16_MM_INT4_TO_FLOAT16:行列Aが型float16のことを示し、行列Bは型int4であり、行列Cはタイプfloat16です。 RKNN_INT8_MM_INT8_TO_FLOAT32:行列AとBは型int8のインテュレーション 行列Cはタイプフロートのことです。RKNN_INT4_MM_INT4_TO_INT16: 行列AとBが型int4であり、行列Cは型int16です。 RKNN_INT8_MM_INT4_TO_INT32:行列Aは型int8の行列Bは型int4であり、行列Cは型int32です。 |
| B_layout | int16_t | B行列のメモリレイアウト。 0: [K,N] 形状の配置を指示します。 RKNN_MM_LAYOUT_NORM: 行列Bが元の形状に従って配置されていることを示します。例えば、KxNの形状; RKNN_MM_LAYOUT_NATIVE:行列Bは、高性能形状RKNN_MM_LAYOUT_TP_NORMで配置されていることを示します。 行列Bは、トランポーズ後の形状に応じて配置されます。つまり、NxKの形状行 |
| B_quant_type | int16_t | 行列Bの量子化方法の種類を指定します。 RKNN_QUANT_TYPE_PER_LAYER_SYM: マトリックスBは、Per-Layerメソッドに従って対称的に定量化されます。RKNN_QUANT_TYPE_PER_LAYER_ASYM: マトリックスBは、Per-Layerメソッドに応じて非対称的に定量化されます。 RKNN_QUANT_TYPE_PER_CHANNEL_SYM: マトリックスBは、Per-Channelメソッドに従って対称的に定量化されます。 RKNN_QUANT_TYPE_PER_CHANNEL_ASYM: 行列Bは、Per-Channelモードで非対称的に定量化されていることを示します。 RKNN_QUANT_TYPE_PER_GROUP_SYM:行列Bは、パーグループモードで対称的に定量化されていることを示しています。 RKNN_QUANT_TYPE_PER_GROUP_ASYM: 行列Bは、Per-Groupメソッドに従って非対称的に定量化されます |
| AC_layout | int16_t | マトリックス A および Matrix C のデータをどのように配置するかを指定します。 RKNN_MM_LAYOUT_NORM: 独自の形状でAとCをマトリックス化したことを示します。 RKNN_MM_LAYOUT_NATIVE:高性能形状のMortrices AとCを表します |
| AC_quant_type | int16_t | 数値化型AとCの数値化タイプを指定します。 RKNN_QUANT_TYPE_PER_LAYER_SYM: パーレイヤー方式の数学AとCの対称的な定量化を表します。 RKNN_QUANT_TYPE_PER_LAYER_ASYM: パーレイヤ方式における数学AとCの非対称的な量子化を表します。 |
| iommu_domain_id | int32_t | 行列のコンテキストが横たわる IOMMU アドレス空間ドメインのインデックス。 IOMMUアドレス空間は、コンテキスト1対1に対応するため、各IOMMUアドレス空間のサイズは4 GBです。 このパラメータは、主に、Mirtrices A、B、Cのパラメーターが大きい場合で使用され、NPUが1つのドメインで4 GB以上のメモリを割り当てた後、別のドメインに切り替える必要があります。 |
| group_size | int16_t | グループ化が有効になっているときのみ、グループ内の要素の数が影響します。 |
| 予約済み | int8_t[] | 受付場所 |

<!-- source: EN PDF p41; unit 311 -->

#### rknn_matmul_tensor_attr {#rknn_matmul_tensor_attr}

<!-- source: EN PDF p41; unit 312 -->

rknn_matmul_tensor_attrは、行列の名前、形状、サイズ、データ型を含む各行列の属性を表します。 構造の定義は、次の表に示されます。

<!-- source: EN PDF p41; unit 313 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 名前 | 文字[] | 行列の名前。 |
| n_dims | uint32_t | 行列の寸法の数。 |
| ダイムス | uint32_t[] | 行列の形状。 |
| サイズ | uint32_t | 行列のサイズ。 |
| 型 号 | rknn_tensor_type | 行列のデータ型 |

<!-- source: EN PDF p41; unit 314 -->

#### rknn_matmul_io_attr {#rknn_matmul_io_attr}

<!-- source: EN PDF p41; unit 315 -->

rknn_matmul_io_attrは、行列のすべての入力と出力のテンソルバの属性を表します。これは、行列A、B、Cの属性を含みます。構造の定義は、次の表に示されます。

<!-- source: EN PDF p41; unit 316 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| A | rknn_matmul_tensor_attr | 行列Aのテンソル属性。 |
| B | rknn_matmul_tensor_attr | 行列Bのテンソル属性。 |
| C | rknn_matmul_tensor_attr | 行列Cのテンソル属性。 |

<!-- source: EN PDF p41; unit 317 -->

#### rknn_quant_params {#rknn_quant_params}

<!-- source: EN PDF p41; unit 318 -->

rknn_quant_paramsは、スケールとzero_point配列の名前とポインタと長さを含む行列の量化パラメータを表します。 名前は、行列を初期化したときに得られるrknn_matmul_io_attr構造から得ることができる行列の名前を特定するために使用される。 構造定義は、次の表で示されます。

<!-- source: EN PDF p41; unit 319 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 名前 | 文字[] | 行列の名前。 |
| スケール | フロート* | 行列のスケール配列ポインタ。 |
| scale_len | int32_t | 行列のスケール配列の長さ |
| zp | int32_t* | 行列のzero_point配列ポインタ |
| zp_len | int32_t | 行列のzero_point配列の長さ |

<!-- source: EN PDF p41; unit 320 -->

#### rknn_matmul_shape {#rknn_matmul_shape}

<!-- source: EN PDF p41; unit 321 -->

rknn_matmul_shapeは、特定の形状のM、K、Nの行列乗算を表しています。 動的形状の行列乗数コンテキストを初期化する際には、すべての入力形状を表すために、図形の数を提供し、rknn_matmul_shape構造配列を使用する必要があります。 構造定義は、次の表に示されます。

<!-- source: EN PDF p42; unit 322 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| M | int32_t | 行数の行数。 |
| K | int32_t | 行列Aの列の数。 |
| N | int32_t | 行列Cの列の数。 |

<!-- source: EN PDF p43; unit 323 -->

### 4.5 マトリックスの乗算APIの説明 {#45-description-of-matrix-multiplication-api}

<!-- source: EN PDF p43; unit 324 -->

#### rknn_matmul_create {#rknn_matmul_create}

<!-- source: EN PDF p43; unit 325 -->

この関数の機能は、行列の乗算仕様およびその他の情報に基づいて行列の乗算コンテキストの初期化を完了し、入力と出力のテンソルの形状、サイズ、データタイプおよび他の情報を返すことです。 ここでは、rknn_matmul_ctxポインターとrknn_contextは同じデータ構造です。

<!-- source: EN PDF p43; unit 326 -->

| API | rknn_matmul_create |
| --- | --- |
| 説明 | 行列の乗算コンテキストを初期化します。 |
| パラメータ | rknn_matmul_ctx* ctx: マトリックスの乗算のコンテキスト ポインタ。 |
|  | rknn_matmul_info*情報:行列の乗算の指定情報構造へのポインタ。 |
|  | rknn_matmul_io_attr* io_attr: 行列の乗算入力と出力のテンソル属性構造へのポインタ。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p43; unit 327 -->

サンプル コード:

<!-- source: EN PDF p43; unit 328 -->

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

<!-- source: EN PDF p43; unit 329 -->

#### rknn_matmul_set_io_mem {#rknn_matmul_set_io_mem}

<!-- source: EN PDF p43; unit 330 -->

この関数は、行列の乗算操作のために入力/出力メモリを設定するために使用されます。この関数を呼び出す前に、まず、rknn_create_memインターフェイスによって作成されたrknn_tensor_mem構造ポインタを使用し、その後、rknn_matmul_tensor_attr関数で返されたマトリックスA、BまたはCのrknn_matmul_create構造ポインタと機能にそれを渡し、コンテキスト内の行列の乗算に入力および出力メモリを設定します。 この関数を呼び出す前に、行列Aと行列Bのデータがrknn_matmul_infoで設定されたメモリの配置に従って準備されるべきです。

<!-- source: EN PDF p44; unit 331 -->

| API | rknn_matmul_set_io_mem |
| --- | --- |
| 説明 | 行列の乗算のための入出力メモリを設定します。 |
| パラメータ | rknn_matmul_ctx ctx: マトリックスの乗算コンテキスト。 |
|  | rknn_tensor_mem* メモ: 記憶情報構造の段階から段階的に記憶するポインタ。 |
|  | rknn_matmul_tensor_attr* attr: 行列の乗算入力および出力の tensor 属性構造へのポインタ。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p44; unit 332 -->

サンプル コード:

<!-- source: EN PDF p44; unit 333 -->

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

<!-- source: EN PDF p45; unit 334 -->

#### rknn_matmul_set_core_mask {#rknn_matmul_set_core_mask}

<!-- source: EN PDF p45; unit 335 -->

この関数は、行列の乗算(RK3588 と RK3576 プラットフォームのみがサポート)で利用可能な NPU コアを設定するために使われます。この関数を呼び出す前に、rknn_matmul_create 関数を介して行列の乗算コンテキストを初期化する必要があります。この関数によって設定できるマスク値は、行列の乗算操作のパフォーマンスと効率を向上させるために使用するコアを指定します。

<!-- source: EN PDF p45; unit 336 -->

| API | rknn_matmul_set_core_mask |
| --- | --- |
| 説明 | 行列の乗算操作のためのNPUのコアマスクを設定します。 |
| パラメータ | rknn_matmul_ctx ctx: マトリックスの乗算コンテキスト。 |
|  | rknn_core_mask core_mask: 利用可能なNPUコアを指定するために使用される行列乗算操作のNPUコアマスク値。 マスクの各ビットはコアを表します。 対応するビットが1の場合、コアが利用可能であることを意味しています。そうしないと、コアが利用できなくなったこと(詳細なマスクの説明については、rknn_set_core_mask APIパラメーターを参照してください)。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p45; unit 337 -->

サンプル コード:

<!-- source: EN PDF p45; unit 338 -->

```c
rknn_matmul_set_core_mask(ctx, RKNN_NPU_CORE_AUTO);
```

<!-- source: EN PDF p45; unit 339 -->

#### rknn_matmul_set_quant_params {#rknn_matmul_set_quant_params}

<!-- source: EN PDF p45; unit 340 -->

rknn_matmul_set_quant_paramsは各行列の量子化パラメータを設定し、量子化パラメータ設定の2つのメソッドをサポートしています。 Per-Channelの量子化とPer-Layerの量子化。 Per-Channelの量子化を使用する場合、rknn_quant_paramsのスケールとzp配列の長さはNと等しいです。 パーレイヤの量子化を使用する場合、rknn_quant_paramsのスケールとzp配列は長さ1を持っています。 rknn_matmul_runの前にこのインターフェイスを呼び出して、すべてのマトリックスの量子化パラメータを設定します。 このインタフェースが呼び出されていない場合は、デフォルトの量子化方法は、Per-Layerの量子化、scale=1.0、zero_point=0です。

<!-- source: EN PDF p45; unit 341 -->

| API | rknn_matmul_set_quant_params |
| --- | --- |
| 説明 | 行列の量子化パラメータを設定します。 |
| パラメータ | rknn_matmul_ctx ctx: 行列の乗算コンテキスト。 |
|  | rknn_quant_params* パラメータ:行列の量子化パラメータ情報。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p45; unit 342 -->

サンプル コード:

<!-- source: EN PDF p46; unit 343 -->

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

<!-- source: EN PDF p46; unit 344 -->

#### rknn_matmul_get_quant_params {#rknn_matmul_get_quant_params}

<!-- source: EN PDF p46; unit 345 -->

rknn_matmul_get_quant_params は、rknn_matmul_type 型が RKNN_INT8_MM_INT8_TO_INT32 と Per-Channel の量子化モードと等しいときに使用され、スケール正規化後、行列 B のすべてのチャネルのスケール値を取得するために使用されます。得られたスケール値は、C のスケール値を得るために A の元のスケール値によって多岐に渡ります。行列 C が実質スケールを持たないとき、C のスケールをほぼ計算することができます。

<!-- source: EN PDF p46; unit 346 -->

| API | rknn_matmul_get_quant_params |
| --- | --- |
| 説明 | 行列Bの量子化パラメータを取得します。 |
| パラメータ | rknn_matmul_ctx ctx: 行列の乗算コンテキスト。 |
|  | rknn_quant_params* パラメータ: 行列Bの量化パラメータ情報。 |
|  | float* スケール: 行列 B のスケールポインター。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p46; unit 347 -->

サンプル コード:

<!-- source: EN PDF p46; unit 348 -->

```c
float b_scale;
rknn_matmul_get_quant_params(ctx, &params_b, &b_scale);
```

<!-- source: EN PDF p47; unit 349 -->

#### rknn_matmul_create_dynamic_shape {#rknn_matmul_create_dynamic_shape}

<!-- source: EN PDF p47; unit 350 -->

rknn_matmul_create_dynamic_shapeは動的形状の行列の乗算コンテキストを作成するために使用されます。このインターフェイスは、rknn_matmul_info構造、形状の数と対応する形状配列に渡す必要があります。形状配列は複数のM、K、N値を記録します。成功した初期化後、すべての入力と出力のマトリックスの形状、サイズ、データタイプを含むrknn_matmul_io_attrの配列を取得します。現在、それは複数の異なるM、K、Nを設定のみをサポートしています。

<!-- source: EN PDF p47; unit 351 -->

| API | rknn_matmul_create_dynamic_shape |
| --- | --- |
| 説明 | 動的形状の行列の乗算のためのコンテキストを初期化します。 |
| パラメータ | rknn_matmul_ctx *ctx: 行列の乗算コンテキストポインタ。 |
|  | rknn_matmul_info*情報:マトリックスの乗算の指定情報構造のポインター。 それらの中、M、K、N は設定する必要はありません。 |
|  | int shape_num: 行列のコンテキストでサポートされている形状の数。 |
|  | rknn_matmul_shape dynamic_shapes[]:行列のコンテキストによって支えられる形の配列。 |
|  | rknn_matmul_io_attr io_attrs[]:行列の乗算入力と出力のテンソル属性構造配列。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p47; unit 352 -->

サンプル コード:

<!-- source: EN PDF p47; unit 353 -->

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

<!-- source: EN PDF p47; unit 354 -->

#### rknn_matmul_create_dyn_shape(非推奨) {#rknn_matmul_create_dyn_shapedeprecated}

<!-- source: EN PDF p47; unit 355 -->

このインターフェイスは非推奨であり、代わりにrknn_matmul_create_dynamic_shapeインタフェースが使われています。

<!-- source: EN PDF p48; unit 356 -->

#### rknn_matmul_set_dynamic_shape {#rknn_matmul_set_dynamic_shape}

<!-- source: EN PDF p48; unit 357 -->

行列の乗算で使用される特定の形状を指定するには、rknn_matmul_set_dynamic_shape が使用されます。動的な形状の行列の乗算コンテキストを作成した後、入力パラメータとして rknn_matmul_shape 構造の 1 つを選択し、このインターフェイスを呼び出して、操作に使用する形状を設定します。

<!-- source: EN PDF p48; unit 358 -->

| API | rknn_matmul_set_dynamic_shape |
| --- | --- |
| 説明 | 行列の乗算形状を設定します。 |
| パラメータ | rknn_matmul_ctx ctx: 行列の乗算コンテキスト。 |
|  | rknn_matmul_shape* 形状: 行列の乗算に使用する形状を指定します。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p48; unit 359 -->

サンプル コード:

<!-- source: EN PDF p48; unit 360 -->

```c
ret = rknn_matmul_set_dynamic_shape(ctx, &shapes[0]);
if (ret != 0) {
 fprintf(stderr, "rknn_matmul_set_dynamic_shapes fail!\n");
 return -1;
}
```

<!-- source: EN PDF p49; unit 361 -->

#### rknn_B_normal_layout_to_native_layout {#rknn_b_normal_layout_to_native_layout}

<!-- source: EN PDF p49; unit 362 -->

rknn_B_normal_layout_to_native_layoutは、マトリクスB(KxN)の元の形状で配置されたデータを高性能データアレンジで整理したデータを変換するために使用されます。

<!-- source: EN PDF p49; unit 363 -->

| API | rknn_B_normal_layout_to_native_layout |
| --- | --- |
| 説明 | 元の形状から高性能形状まで、行列Bのデータ配列を変換します。 |
| パラメータ | void* B_input:元の形のマトリックスBのデータ ポインター。 |
|  | void* B_output:高性能の型マトリックスBのデータ ポインター。 |
|  | int K: 行数B. |
|  | int N: 行列Bの列の数。 |
|  | ドットsubN:rknn_matmul_io_attr構造のB.dims[2]と等しい。 |
|  | ドットsubK:rknn_matmul_io_attr構造のB.dims[3]と等しい。 |
|  | rknn_matmul_info*情報:行列の乗算のための情報structのポインタ。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p49; unit 364 -->

サンプル コード:

<!-- source: EN PDF p49; unit 365 -->

```c
int32_t subN = io_attr.B.dims[2];
int32_t subK = io_attr.B.dims[3];
rknn_B_normal_layout_to_native_layout(B_Matrix, B->virt_addr, K, N, subN, subK, &info);
```

<!-- source: EN PDF p49; unit 366 -->

#### rknn_matmul_run {#rknn_matmul_run}

<!-- source: EN PDF p49; unit 367 -->

この関数は、行列の乗算操作を実行し、出力行列Cで結果を保存するために使われます。この関数を呼び出す前に、入力行列AとBはデータを最初に準備し、rknn_matmul_set_io_mem関数を介して入力バッファにそれらを設定する必要があります。出力行列Cは、出力行列をrknn_matmul_set_io_mem関数を介して出力バッファに設定し、出力行列のテンソル属性はrknn_matmul_create関数を介して取得します。

<!-- source: EN PDF p49; unit 368 -->

| API | rknn_matmul_run |
| --- | --- |
| 説明 | 行列の乗算操作を行います。 |
| パラメータ | rknn_matmul_ctx ctx: マトリックスの乗算コンテキスト。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p49; unit 369 -->

サンプル コード:

<!-- source: EN PDF p49; unit 370 -->

```c
int ret = rknn_matmul_run(ctx);
```

<!-- source: EN PDF p50; unit 371 -->

#### rknn_matmul_destroy {#rknn_matmul_destroy}

<!-- source: EN PDF p50; unit 372 -->

この関数は、行列の乗算操作コンテキストを破壊し、関連するリソースを解放するために使われます。 rknn_matmul_create 関数によって作成された行列の乗算ポインタを使用して、この機能を破壊するために呼び出す必要があります。

<!-- source: EN PDF p50; unit 373 -->

| API | rknn_matmul_destroy |
| --- | --- |
| 説明 | 行列の乗算コンテキストを破壊します。 |
| パラメータ | rknn_matmul_ctx ctx: マトリックスの乗算コンテキスト。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p50; unit 374 -->

サンプル コード:

<!-- source: EN PDF p50; unit 375 -->

```c
int ret = rknn_matmul_destroy(ctx);
```

<!-- source: EN PDF p51; unit 376 -->

### 4.6 カスタムオペレータのデータ構造の定義 {#46-definition-of-custom-operator-data-structure}

<!-- source: EN PDF p51; unit 377 -->

#### rknn_gpu_op_context {#rknn_gpu_op_context}

<!-- source: EN PDF p51; unit 378 -->

rknn_gpu_op_contextは、指定されたGPUによって実行されるカスタム演算子のコンテキスト情報を表します。構造の定義は、次の表に示されます。

<!-- source: EN PDF p51; unit 379 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| cl_context | 無効* | OpenCL の cl_context オブジェクトは、使用時に cl_context に強制型変換を強制してください。 |
| cl_command_queue | 無効* | OpenCL の cl_command_queue オブジェクトは、使用時に cl_command_queue に強制型変換を強制してください。 |
| cl_kernel | 無効* | OpenCL の cl_kernel オブジェクトは、使用時に cl_kernel に強制型変換を強制してください。 |

<!-- source: EN PDF p51; unit 380 -->

#### rknn_custom_op_context {#rknn_custom_op_context}

<!-- source: EN PDF p51; unit 381 -->

rknn_custom_op_contextは、カスタム演算子のコンテキスト情報を表しています。構造の定義は、次のテーブルに示されます。

<!-- source: EN PDF p51; unit 382 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| ターゲット | rknn_target_type | カスタム演算子を実行バックエンドデバイス: RKNN_TARGET_TYPE_CPU: CPU RKNN_TARGET_TYPE_CPU: GPU |
| internal_ctx | rknn_custom_op_interal_context | オペレータ内のプライベートなコンテキスト。 |
| gpu_ctx | rknn_gpu_op_context | カスタム演算子のOpenCLコンテキスト情報が含まれています。 実行バックエンドデバイスが GPU の場合、コールバック関数内のこの構造から cl_context などの OpenCL オブジェクトが取得されます。 |
| priv_data | 無効* | 開発者が管理するために残されたデータポインタ。 |

<!-- source: EN PDF p52; unit 383 -->

#### rknn_custom_op_tensor {#rknn_custom_op_tensor}

<!-- source: EN PDF p52; unit 384 -->

rknn_custom_op_tensorは、カスタム演算子の入力/出力のテンソル情報を表します。構造の定義は、次の表に示されます。

<!-- source: EN PDF p52; unit 385 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 属性 | rknn_tensor_attr | テンソルの名前、形状、サイズ、その他の情報が含まれています。 |
| ミーム | rknn_tensor_mem | テンソルのメモリアドレス、fd、有効なデータオフセットおよびその他の情報が含まれています。 |

<!-- source: EN PDF p52; unit 386 -->

#### rknn_custom_op_attr {#rknn_custom_op_attr}

<!-- source: EN PDF p52; unit 387 -->

rknn_custom_op_attrは、カスタム演算子のパラメータまたは属性情報を表しています。構造の定義は、次のテーブルに示されます。

<!-- source: EN PDF p52; unit 388 -->

| フィールド | タイプ | 意味 |
| --- | --- | --- |
| 名前 | 文字[] | カスタム演算子のパラメータ名。 |
| dtype の | rknn_tensor_type | 各要素のデータ型。 |
| n_elems | uint32_t | 要素の数。 |
| データ | 無効* | パラメータデータのメモリセグメントの仮想アドレス。 |

<!-- source: EN PDF p53; unit 389 -->

#### rknn_custom_op {#rknn_custom_op}

<!-- source: EN PDF p53; unit 390 -->

rknn_custom_opは、カスタム演算子の登録情報を表しています。構造の定義は、次の表に示されます。

<!-- source: EN PDF p53,54; unit 391,392 -->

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

<!-- source: EN PDF p55; unit 393 -->

### 4.7 カスタム オペレータ API の説明 {#47-description-of-custom-operator-api}

<!-- source: EN PDF p55; unit 394 -->

#### rknn_register_custom_ops {#rknn_register_custom_ops}

<!-- source: EN PDF p55; unit 395 -->

コンテキストが正常に初期化されると、この関数は、カスタム演算子タイプ、バックエンド型を実行したり、OpenCLカーネル情報、コールバック関数ポインタを実行したり、コンテキスト内の複数のカスタム演算子情報を登録するために使われます。 認証された登録の後、推論フェーズ中に、rknn_runインターフェイスは開発者が実装したコールバック関数を呼び出します。

<!-- source: EN PDF p55; unit 396 -->

| API | rknn_register_custom_ops |
| --- | --- |
| 説明 | コンテキストに複数のカスタム演算子を登録します。 |
| パラメータ | rknn_context *context:rknn_contextポインター。 関数が呼び出される前に、コンテキストは初期化されなければなりません。 |
|  | rknn_custom_op* の op: カスタム演算子情報配列、配列の各要素は rknn_custom_op 構造オブジェクトです。 |
|  | uint32_t custom_op_num:カスタムオペレータ情報配列の長さ。 |
| 戻る | int: エラーコード(RKNN Error Codeを参照してください)。 |

<!-- source: EN PDF p55; unit 397 -->

サンプル コード:

<!-- source: EN PDF p55; unit 398 -->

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

<!-- source: EN PDF p56; unit 399 -->

#### rknn_custom_op_get_op_attr {#rknn_custom_op_get_op_attr}

<!-- source: EN PDF p56; unit 400 -->

この機能は、Softmax 演算子の軸パラメータなど、カスタム オペレータのコールバック関数でカスタム オペレータのパラメーター情報を取得するために使用されます。 これは、カスタム 演算子 パラメータと rknn_custom_op_attr 構造ポインターのフィールド名を渡します。 このインターフェイスを呼び出すと、パラメータ値は rknn_custom_op_attr 構造内のデータ メンバーに保存されます。 開発者は、返された構造の dtype メンバーに応じてポインタを強制します。 特定の言語の配列にそれを変換し、その変数は、C の要素を 特定の値 値 に 読み込まれます。

<!-- source: EN PDF p56; unit 401 -->

| API | rknn_custom_op_get_op_attr |
| --- | --- |
| 説明 | カスタム演算子のパラメーターまたはプロパティを取得します。 |
| パラメータ | rknn_custom_op_context* op_ctx:カスタムオペレータコンテキストポインター。 |
|  | const char* attr_name:カスタム演算子パラメータのフィールド名。 |
|  | rknn_custom_op_attr* op_attr:カスタム演算子パラメータ値を表す構造。 |
| 戻る | 値なし |

<!-- source: EN PDF p56; unit 402 -->

サンプル コード:

<!-- source: EN PDF p56; unit 403 -->

```c
rknn_custom_op_attr op_attr;
rknn_custom_op_get_op_attr(op_ctx, "axis", &op_attr);
if (op_attr.n_elems == 1 && op_attr.dtype == RKNN_TENSOR_INT64) {
  axis = ((int64_t*)op_attr.data)[0];
}
…
```

<!-- source: EN PDF p57; unit 404 -->

## 5. .. RKNN エラーコード {#5-rknn-error-code}

<!-- source: EN PDF p57; unit 405 -->

RKNN API の戻りコードは、次の表に示すように定義されます。

<!-- source: EN PDF p57; unit 406 -->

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
| RKNN_ERR_INCOMPATILE_OPTIMIZATION_LEVEL_VERSION (-12) | 最適化レベルモードは、現在のドライバと互換性がないRKNNモデルです。 |
| RKNN_ERR_TARGET_PLATFORM_UNMATCH (-13) | 現在のプラットフォームでは対応しておりません。 |

{% endraw %}
