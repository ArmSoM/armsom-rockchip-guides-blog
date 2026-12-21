---
title: RKNN2 SDK V2.5.0・C APIの展開とコード生成
description: RKNN2 SDK V2.5.0・C APIの展開とコード生成・完全開発ガイドシリーズ
excerpt: C API の展開とコード生成
translation_key: rknn-v250-sdk-guide-c-deployment
slug: rknn-v250-sdk-guide-c-deployment
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- V2.5.0
- NPU
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

プラットフォーム参照:この記事は、ソースが示す SoCs、Linux/Android Runtime と Toolkit の組み合わせだけを含む、Rockchip RKNN2 SDK V2.5.0 開発ガイドに従います。 特長は、各セクションのチップ、SDK、ドライバー、カーネルの条件下で適用されます。すべてのArmSoMボードに自動的に適用されません。 実際のArmSoM BSP、NPUドライバ、ランタイム、モデルバージョンの展開前にご確認ください。 いいえArmSoMハードウェア検証が行われました。ログ、パフォーマンス図、サンプルはソースに属しています。

ソースと校正:中国語のV2.5.0(182ページ)に従う。英語、ロシア語、ドイツ語は英語V2.5.0(208ページ)に従います。 ソース固有の技術情報を保持します。 古いバージョンのコンテンツは、新しいバージョンの事実として提示されません。 中国語の図は中国語PDFから来ています。EN/RU/DE図は別々の抽出されたベクトルフローチャートを含む英語PDFから来ています。 元のセクションと式番号は残ります。 ソースのクロスリファレンスは、まだ古いチャプター番号を使用します。動的形状のキャパシティ例には、「1224+140=264」、TP_NORMサポートステートメントの競合、init()/rknn.val_perf()などの名前は、後のAPIの説明と異なる。 これらのソースの問題は、実行前に実際のV2.5.0 SDKヘッダー/API参照に対してチェックを要求します。 コードとパラメータは残ります。PDFのラッピングとテーブルの継続が修復されます。

[Rockchip RKNN2 SDK V2.5.0](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

RKNN2 SDK V2.5.0・9/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

[5. 量子化、混合量子化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)

[6. 推論、精度、性能、メモリの評価](/ja/articles/rknn-v250-sdk-guide-evaluation/)

[7. Runtime のライフサイクル、レイアウト、メモリ](/ja/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. ゼロコピー API と入出力の制約](/ja/articles/rknn-v250-sdk-guide-zero-copy/)

**C API の展開とコード生成**

[10. Toolkit Lite2 による Python デプロイ](/ja/articles/rknn-v250-sdk-guide-lite-deployment/)

[11. Matmul API と行列レイアウト](/ja/articles/rknn-v250-sdk-guide-matmul/)

[12. NPU のマルチコア設定と性能](/ja/articles/rknn-v250-sdk-guide-multicore/)

[13. 動的形状モデルとデプロイ](/ja/articles/rknn-v250-sdk-guide-dynamic-shape/)

[14. マルチバッチ推論](/ja/articles/rknn-v250-sdk-guide-multi-batch/)

[15. RK3588/RK3576 の NPU SRAM](/ja/articles/rknn-v250-sdk-guide-sram/)

[16. キャッシュコヒーレンシとスパース推論](/ja/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. カスタム演算子：Python と C API](/ja/articles/rknn-v250-sdk-guide-custom-operators/)

[18. 暗号化モデルのデプロイ](/ja/articles/rknn-v250-sdk-guide-encryption/)

[19. 精度の問題の切り分け](/ja/articles/rknn-v250-sdk-guide-accuracy/)

[20. 性能分析とネットワーク最適化](/ja/articles/rknn-v250-sdk-guide-performance/)

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 3.2 C API で全般モデルを展開する {#32-deploying-general-models-with-the-c-api}

この章では、一般的なC APIの展開プロセスについて説明し、モデル初期化、入力/出力準備、出力処理への不当な実行からの完全な呼び出しプロセスをカバーしています。 生産展開や性能に敏感なシナリオに適しています。 ゼロコピーC APIの呼び出しプロセスについては、3.3.1.6 RKNN Runtime Zero-Copy Interfaceを参照してください。

### 3.2.1 完全な取消プロセス {#321-complete-invocation-process}

C API で一般的なモデルをデプロイするための典型的な呼び出しシーケンスは、モデルの初期化→クエリ入力/出力属性 → 準備と設定 インプット → 実行インフェレンス → 出力 → 処理 → リリースリソースを取得します。 下の図に、全体的な流れが示されます。

![図3-10 一般的なAPI呼び出しプロセス](/assets/images/rknn-v250/sdk-guide/en/p080-figure-01.webp)

図3-10 一般的なAPI呼び出しプロセス

RKNN 一般的な API インターフェイスはプロセスを呼び出します:

1. 型番を初期化するために、rknn_init() を呼び出す。

2. 型番の入力属性と出力属性をクエリするために、rknn_query() を呼び出す。

3. 入出力を前処理して下さい;

4. 入力データを構成するために、rknn_inputs_set() を呼び出す。

5. モデルは推論を実行するために、rknn_run() を呼び出す。

6. 推論結果データを取得するには、rknn_outputs_get() を呼び出す。

7. 出力を後処理して下さい;

8. 出力データメモリを解放するために rknn_outputs_release() を呼び出す。

9. RKNNを破壊するためにrknn_destroy()を呼び出す。

図3-10では、一般的なAPI呼び出しプロセスが示されています。

一般的な API 呼び出しプロセスの例コード:

```text
// Init RKNN model
ret = rknn_init(&ctx, model, model_len, 0, NULL);

// Get Model Input Output Number
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));

// Get Model Input Info
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++)
{
    input_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}

// Get Model Output Info
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++)
{
    output_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_OUTPUT_ATTR, &(output_attrs[i]), sizeof(rknn_tensor_attr));
}

rknn_input inputs[io_num.n_input];
rknn_output outputs[io_num.n_output];
memset(inputs, 0, sizeof(inputs));
memset(outputs, 0, sizeof(outputs));

// Pre-process
// Read Image
image_buffer_t src_image;
memset(&src_image, 0, sizeof(image_buffer_t));
ret = read_image(image_path, &src_image);

// Set Input Data
inputs[0].index = 0;
inputs[0].type = RKNN_TENSOR_UINT8;
inputs[0].fmt = RKNN_TENSOR_NHWC;
inputs[0].size = src_image.size;
inputs[0].buf = src_image.virt_addr;

ret = rknn_inputs_set(rknn_ctx, io_num.n_input, inputs);

// Run
ret = rknn_run(rknn_ctx, nullptr);

// Get Output Data
ret = rknn_outputs_get(rknn_ctx, io_num.n_output, outputs, NULL);

// Post-process
post_process(outputs, results);

// Release RKNN Output
rknn_outputs_release(rknn_ctx, io_num.n_output, outputs);

if (rknn_ctx != 0)
{
    rknn_destroy(rknn_ctx);
}
```

### 3.2.2 モデル初期化 {#322-model-initialization}

モデルは、RKNNモデルをロードし、ランタイムコンテキストを作成したrknn_init() APIを介して初期化が行われます。それは、すべてのその後の操作の前提条件です。

rknn_init()は2つのモデルローディングモードを支えます:

ファイル名パスから読み込む: .rknn モデルのファイルパス文字列をモデルパラメータで0に設定して渡す; Runtimeはモデルファイルを自身で読み込む。

メモリから読み込む: .rknn モデルファイルをメモリに読み、データ長をモデルでパスします。 モデルがメモリにプリロードされるか、モデル暗号化後にアプリケーションコードで復号化されるシナリオに適しています。

フラグパラメータは、初期化フラグ(例:ランタイムパフォーマンスコレクション RKNN_FLAG_COLLECT_PERF_MASK、ユーザー割り当てメモリ RKNN_FLAG_MEM_ALLOC_OUTSIDE)を指定します。デフォルト初期化に 0 を渡します。 ext パラメータは拡張子情報を取り扱っています。一般に NULL を渡します。

```text
rknn_context ctx;
int ret = rknn_init(&ctx, "./model.rknn", 0, 0, NULL);
if (ret != RKNN_SUCCESS) {
    printf("rknn_init failed! ret=%d\n", ret);
    goto out;
}
```

RK3588/RK3576では、モデルが使用するNPUコアは、初期化後rknn_set_core_mask()で指定できます。モデル変換時に使用される設定に一致する必要があります。 4.1.2 NPU のマルチコア構成を参照してください。

### 3.2.3 入力/出力準備 {#323-inputoutput-preparation}

初期化後、モデルの入出力属性をクエリし、それに応じて入力データを準備します。

・・・ クエリ入力/出力属性**

数値と属性をモデルの入力/出力のテンソルのrknn_query()で問い合わせます: 最初にクエリする RKNN_QUERY_IN_OUT_NUM カウントのクエリは、各テンソルの属性(RKNN_QUERY_INPUT_ATTR / RKNN_QUERY_OUTPUT_ATTR)をそれぞれクエリして、形状、dtype、レイアウト、量子化パラメータなどを取得するため、入力データと解析結果の整理に使用されます。

```text
// Query the number of inputs and outputs
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));

// Query each input tensor's attributes
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++)
{
    input_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}
```

2 . 入力データを準備して設定**

入力データをプリプロセッシング(サイズ、色空間変換など)した後、rknn_input構造を埋め、rknn_inputs_set()を介してランタイムに渡します。

インデックス : 入力インデックス

buf / size : バイト内のデータポインタとサイズを入力する。 大きさは、パーエレメントバイト数の要素数を等しくします。

型 : 入力データ型(例:入力データ型) RKNN_TENSOR_UINT8 ; モデル入力タイプと異なっている場合、ランタイムは自動的に変換します。

fmt : 入力データレイアウト(例:入力データレイアウト) RKNN_TENSOR_NHWC ); 4次元入力は正しいレイアウトを指定しなければ、非4次元入力はRKNN_TENSOR_UNDEFINEDを使用します。

pass_through : Runtimeの内部処理をスキップするかどうか (正規化、型変換、レイアウト変換)。

```text
rknn_input inputs[io_num.n_input];
memset(inputs, 0, sizeof(inputs));
inputs[0].index = 0;
inputs[0].type = RKNN_TENSOR_UINT8;
inputs[0].fmt = RKNN_TENSOR_NHWC;
inputs[0].size = src_image.size;
inputs[0].buf = src_image.virt_addr;

ret = rknn_inputs_set(ctx, io_num.n_input, inputs);
```

注:

機種変換時にmean_valuesとstd_valuesがrknn.config()で設定されている場合、Runtimeは一般的なAPIのインフェレンス中に自動的に正規化を実行します。アプリケーションでは平均/stdの処理は必要ありません。これにより、デプロイ時間を効果的に短縮できます。

入力データのチャンネル順(RGB/BGR)は、モデルのトレーニング設定に一致する必要があります。 量子化中に quant_img_RGB2BGR が使用されている場合は、推論時間に影響しないことに注意してください。チャネル変換はユーザーの責任です。

入力準備はゼロコピーAPIと異なる:rknn_create_mem()を介してメモリを割り当て、rknn_set_io_mem()で結合します。 メモリサイズ、dtype、レイアウトは厳密にクエリされたテンソル属性に一致しなければなりません。 詳細は、3.11 RKNN Runtime Zero-Copy Interface を参照してください。

### 3.2.4 ランニングインフェレンス {#324-running-inference}

入力がセットされた後、rknn_run() を経由して推論を実行して下さい。 同期ブロック呼び出しです。返ったら、現在の推論が完了します。

```text
ret = rknn_run(ctx, nullptr);
if (ret < 0) {
    printf("rknn_run failed! ret=%d\n", ret);
    goto out;
}
```

マルチコアRK3588 / RK3576プラットフォームでは、インフェレンス前のrknn_set_core_mask()でコアマスクを設定(3.32モデル初期化参照)。 推論時間(RKNN_QUERY_PERF_RUNクエリ、RKNN_LOG_LEVELログ)を測定する方法については、5.2パフォーマンス分析と最適化を参照してください。

### 3.2.5 出力処理 {#325-output-processing}

推論後、出力データをrknn_outputs_get()で取得し、後処理を実行し、使用後の出力メモリを解放するためにrknn_outputs_release()を呼び出す。

```text
rknn_output outputs[io_num.n_output];
memset(outputs, 0, sizeof(outputs));
outputs[0].want_float = 1;
ret = rknn_outputs_get(ctx, io_num.n_output, outputs, NULL);
if (ret < 0) {
    printf("rknn_outputs_get failed! ret=%d\n", ret);
    goto out;
}

// Post-processing (e.g. argmax for classification, NMS for detection)
post_process(outputs, results);

// Release output memory
rknn_outputs_release(ctx, io_num.n_output, outputs);
```

出力データの読み込み時の注意:

データ型: want_float = 1 で、ランタイムは出力を float32 に返送する前に変換します。 want_float = 0 で、モデルの元の出力タイプが返されます(四角形モデルのための INT8 定量化されたデータ、非定量化されたモデルのための float16)、 浮動小数点値への不整合は、クライドされたテンソル属性から定量パラメータ(スケール/zero_point)で行わなければなりません。

データレイアウト:一般的なAPIは、モデルの元のレイアウトで出力を返します。 4次元出力は一般的にNCHWであり、後処理はそれに応じて解析する必要があります。

メモリリリース: rknn_outputs_get() で得られる出力メモリは、ランタイムによって割り当てられ、漏れを避けるために rknn_outputs_release() を介して解放されなければならない。ゼロコピー API は、バインドメモリを直接読み出し、そのようなステップを持たない。

### 3.2.6 デプロイメント C コードの生成 {#326-generating-deployment-c-code}

RKNN-Toolkit2バージョン2.0.0は、モデルの展開コードを生成し、開発者が起動する難しさを簡単にするために使用される新しいCodegenインターフェイスを追加します。 コードゲンはCAPIゼロコピーインターフェースに基づいて再カプセル化され、インターフェイススタイルはRKNN_Model_Zooのデモと一致しています。 生成されたデプロイコードは、パフォーマンスを直接テストし、推論精度を検証するために使用できるため、生成されたコードに基づいて二次開発も行うことができる。

使用例：

```text
ret = rknn.codegen(output_path='./rknn_app_demo',
          inputs=['../../caffe/mobilenet_v2/dog_224x224.jpg'], overwrite=True)
```

codegen インターフェイスを呼び出す前に、まず rknn.export インターフェイスを呼び出して RKNN モデルを保存する必要があります。

output_pathは出力フォルダディレクトリで、ユーザはディレクトリ名を設定できます。

入力は、モデル入力のパス リストに入力します。空白のままでも構いません。有効なファイル形式は jpg/png/npy です。 npy ファイルを入力として使用する場合、npy データの次元情報はモデル入力の次元情報と一致している必要があります。

オーバーライトが True に設定されると、output_path で指定したディレクトリのファイルが上書きされます。 デフォルト値は False です

デプロイメント コードを生成した後、生成ディレクトリにある README.md ドキュメントの手順を参照してコンパイルしてテストしてください。

入力が有効な値で満たされた場合、インフェレンス後には、デプロイメントコードの例では、CAPI インターフェイスと RKNN- Toolkit2 シミュレータ間のインフェレンス結果の違いを評価します。 評価方法は、各出力のコサイン類似度を比較することです。

NPU ハードウェア プラットフォームの制限はありません。ボード システムは Linux または Android である必要があります

定量的モデルと非定量的モデルをサポート

{% endraw %}
