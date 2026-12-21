---
title: RKNN2 SDK V2.5.0・ダイナミックシェイプモデル・展開
description: RKNN2 SDK V2.5.0・ダイナミック形状モデル・展開・開発ガイドシリーズ
excerpt: ダイナミックシェイプモデルと展開
translation_key: rknn-v250-sdk-guide-dynamic-shape
slug: rknn-v250-sdk-guide-dynamic-shape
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

RKNN2 SDK V2.5.0・13/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

[5. 量子化、混合量子化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)

[6. 推論、精度、性能、メモリの評価](/ja/articles/rknn-v250-sdk-guide-evaluation/)

[7. Runtime のライフサイクル、レイアウト、メモリ](/ja/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. ゼロコピー API と入出力の制約](/ja/articles/rknn-v250-sdk-guide-zero-copy/)

[9. C API によるデプロイとコード生成](/ja/articles/rknn-v250-sdk-guide-c-deployment/)

[10. Toolkit Lite2 による Python デプロイ](/ja/articles/rknn-v250-sdk-guide-lite-deployment/)

[11. Matmul API と行列レイアウト](/ja/articles/rknn-v250-sdk-guide-matmul/)

[12. NPU のマルチコア設定と性能](/ja/articles/rknn-v250-sdk-guide-multicore/)

**ダイナミックシェイプモデルと展開**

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

### 4.1.3 動的形状 {#413-dynamic-shape}

#### 4.1.3.1 ダイナミックシェイプイントロダクション {#4131-dynamic-shape-introduction}

動的形状とは、モデル入力データの形状が実行時に変更できることを意味します。これは、入力データのサイズが固定されていない状況に対処し、モデルの柔軟性を高めるのに役立ちます。以前は静的形状のみをサポートしていた RKNN モデルの場合、ユーザーが複数の入力形状を使用する必要がある場合、従来のアプローチでは、モデルのデプロイ時に複数の RKNN モデルを生成し、複数のコンテキストを初期化して推論を個別に実行します。ただし、動的シェイプの導入後は、静的シェイプ RKNN モデルと同じサイズの動的シェイプ RKNN モデルのコピーのみを保持し、推論に 1 つのコンテキストを使用できるため、フラッシュと DDR の占有率が節約されます。動的形状は、画像処理とシーケンス モデルの推論において重要な役割を果たします。一般的なアプリケーション シナリオには次のようなものがあります。

BERT、GPT などの NLP モデルで一般的な、シーケンス長が変化するモデル

セグメンテーションやスタイル転送など、空間次元が異なるモデル

バッチ付きモデル、バッチ寸法が変更される

出力数が可変の物体検出モデル

#### 4.1.3.2 RKNN SDK のVERSIONおよびプラットフォームの要件 {#4132-rknn-sdk-version-and-platform-requirements}

RKNN-Toolkit2 バージョン&gt;=1.5.0

RKNPU ランタイム ライブラリ (librknnrt.so) バージョン &gt;=1.5.0

RK3562/RK3566/RK3568/RK3576/RK3588/RK3588S/RV1126BのプラットホームのNPUはこの機能をサポートしています

#### 4.1.3.3 ダイナミクス形状のジェネレーションRKNNモデル {#4133-generate-rknn-model-of-dynamic-shape}

このセクションでは、RKNN-Toolkit2のPythonインターフェイスを使用して動的形状でRKNNモデルを生成する手順を紹介します。

1. ダイナミック形状に対応したモデルの確認

ダイナミックな形状ではなく、モデルファイル自体が動的形状でRKNN-Toolkit2は、ダイナミックな形状でRKNNモデルに拡張するサポートをしています。 まず、モデル自体が動的な形状を制限する演算子やサブグラフ構造が含まれていないことを確認しなければなりません。 例えば、定数の形状が変更できず、変換プロセス中にRKNN-Toolkit2ツールがエラーを報告します。 動的形状の拡張がサポートされていない場合は、エラーメッセージに従ってモデル構造を変更し、モデルを再トレインしてダイナミック形状をサポートする必要があります。 ダイナミックな形状のモデルを、もともと使用することをお勧めします。

1. 使用する入力形状を設定します

NPU ハードウェア特性により、動的形状の RKNN モデルは入力形状の任意の変更をサポートせず、入力形状の限られた数を設定するためにユーザーが必要です。 複数の入力を持つモデルでは、各入力の形状の数は同じでなければなりません。 例えば、RKNN-Toolkit2 を使ってカフェモデルを変換するときは、Python コードの例は次の通りです。

```text
# Python
dynamic_input = [
    [[1,3,224,224]], # set the first shape for all inputs
    [[1,3,192,192]], # set the second shape for all inputs
    [[1,3,160,160]], # set the third shape for all inputs
]

# Pre-process config
rknn.config(mean_values=[103.94, 116.78, 123.68], std_values=[58.82, 58.82, 58.82],
quant_img_RGB2BGR=True, dynamic_input=dynamic_shapes)
```

上記インターフェース構成では、動的形状のRKNNモデルを生成し、3つの形状に対応したダイナミック形状([1,3,224,224]、[1,3,192,192]、[1,3,160,160]を生成します。

dynamic_inputの形状は、元のモデルフレームワークのレイアウトと一致しています。 例えば、同じ224x224サイズのRGB画像の分類では、TensorFlow/TFLiteモデルの入力は[1,224,224,3]で、ONNXモデルの入力は[1,3,224,224]となります。

1. 量子化

入力形状を設定した後、量子化が必要な場合は、量子化校正データセットを設定する必要があります。 ツールは、ユーザが設定した最大解像度入力を量子化(全ての入力サイズの最大合計の形状のグループ)で読みます。 たとえば、モデルに2つの入力が1つあります。1つは[1,224]と[1,112]の形状で、もう1つは[1,40]と[1,80]の形状です。 形状の1グループに入力されたすべてのサイズの合計は1224+140=264で、図形の2番目のグループのすべての入力サイズの合計は1112+180=192です。 形状のグループが1つ目の入力サイズは大きくなるので、それぞれ[1,224]と[1,40]の2つの入力を四捨五入します。

量子化の口径測定のデータセットがjpg/pngのイメージ フォーマットにある場合、ユーザーは量子化のために別の決断のイメージを使用することができます。従って用具は量子化の前にopencvのresize方法を使用して最高の決断にイメージをサイズ変更します。

量子化の口径測定のデータセットがnpyのフォーマットにある場合、ユーザーは最大解像度入力の形状を使用する必要があります。 量子化後、モデル内のすべての形状は、ランタイムでの推論のための量子化パラメータの同じセットを使用します。

また、rknn.config を呼び出すと、最大解像度入力形状も印刷されます。

```text
W config: The 'dynamic_input' function has been enabled, the MaxShape is dynamic_input[0] = [[1,224],[1,40]]!
The following functions are subject to the MaxShape:
1. The quantified dataset needs to be configured according to MaxShape
2. The eval_perf or eval_memory return the results of MaxShape
```

4. 推論評価または精度分析

動的形状のRKNNモデルで推論や精度解析を行う場合、ユーザーはステップ2で設定された図形のグループに入力を行わなければなりません。 静的形状のRKNNモデルシナリオとインターフェースの使用は一貫しており、ここでは詳細では説明しません。

ダイナミックな形状のRKNNモデルを作成する際の事例は、(https://github.com/airockchip/rknn-toolkit2/tree/master/rknn-toolkit2/examples/functions/dynamic_shape))をご覧ください。

#### 4.1.3.4 C API 開発 {#4134-c-api-deployment}

動的形状の RKNN モデルを取得した後、RKNPU2 C API を使用して展開します。インターフェースフォームによると、一般的な API とゼロコピー API のデプロイプロセスに分けられます。

##### 4.1.3.4.1 一般的なAPI {#41341-general-api}

一般的なAPIを使用して動的形状のRKNNモデルを展開するプロセスは、以下の図で示します。

![図4-5 動的形状入力インターフェースの一般的なAPI呼び出しプロセス](/assets/images/rknn-v250/sdk-guide/en/p110-figure-01.webp)

図4-5 動的形状入力インターフェースの一般的なAPI呼び出しプロセス

動的形状のRKNNモデルをロードした後、入力形状はランタイムで動的に変更できます。 まず、RKNNモデルがサポートする入力形状の一覧をrknn_query()で配布できます。 各入力でサポートされている形状リスト情報は、各入力の名称、データレイアウト情報、形状数、および各入力の特定の形状を含むrknn_input_range構造の形で返されます。 その後、rknn_set_input_shapes() インターフェイスを呼び出して、各入力の形状情報を含む rknn_tensor_attr 配列ポインタに渡すことで、現在の推論に使用する形状を設定できます。 入力形状を設定した後、rknn_query() は、現在の設定が成功した後に入力と出力形状をクエリするために再び呼び出せます。

最後に、一般的なAPIプロセスに従って、インフェレンスを完了します。 入力形状が切り替わるたびに、新しい形状は再び設定する必要があります。新しい形状のサイズの準備とrknn_inputs_set() インターフェイスが再び呼び出されます。 入出力を差し込み前に切る必要性がなければ、繰り返しrknn_set_input_shapes()インターフェイスを呼び出す必要はありません。

・・・ 初期化**

rknn_init() インターフェイスを呼び出して、動的形状の RKNN モデルを初期化します。

動的形状のRKNNモデルの場合、コンテキストを初期化する際には以下の制限があります。

体重共有機能はサポートされていません(RKNN_FLAG_SHARE_WEIGHT_MEMフラグとの初期化)。

コンテキスト再利用機能はサポートされていません(詳細はrknn_dup_contextインターフェースを参照してください)。

2 . RKNNモデルでサポートする入力形状の組み合わせを問い合わせる**

初期化後、RKNNモデルがサポートする入力形状のリストは、rknn_query() でクエリできます。 各入力でサポートされている形状リスト情報は、名前、レイアウト情報、サポートされている形状の数、および各入力の特定の形状を含むrknn_input_range構造の形で返されます。 C のコード例は、次のようになります。

```text
// Query the input shapes supported by the model
rknn_input_range dyn_range[io_num.n_input];
memset(dyn_range, 0, io_num.n_input * sizeof(rknn_input_range));
for (uint32_t i = 0; i < io_num.n_input; i++)
{
    dyn_range[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_INPUT_DYNAMIC_RANGE, &dyn_range[i], sizeof(rknn_input_range));
    if (ret != RKNN_SUCC)
    {
        fprintf(stderr, "rknn_query error! ret=%d\n", ret);
        return -1;
    }
    dump_input_dynamic_range(&dyn_range[i]);
}
```

注: 複数の入力モデルでは、全ての入力の形状は1対1で対応します。 例えば、RKNN のモデルには2つの入力と複数の形状が1つ目の入力の第一形は2つ目の入力の第1形と組み合わせて有効で、交差形状の組み合わせはありません。 たとえば、A の形状が [1,224] と [1,112] の A と B の形状は [1,40] と [1,80] の 2 つの入力をモデルにしました。 この場合、以下の2つの入力形状のグループのみがサポートされています。

A形状=[1,224]、B形状=[1,40]

A形状=[1,112]、B形状=[1,80]

3。 入力形状を設定**

入力データが入力データが初めて、または入力データの形状が変更される場合、rknn_set_input_shapes() インターフェイスは、入力形状を動的に変更するために呼び出される必要があります。 動的形状のRKNNモデルをロードした後、入力形状はランタイムで動的に変更できます。 rknn_set_input_shapes() インターフェイスを呼び出し、すべての入力の rknn_tensor_attr 配列に渡すことで、3 人のメンバーがダイム、n_dims および各 rknn_tensor_attr の fmt は、現在の推論のために使用される形を表します。 C のコード例は、次のようになります。

```text
/**
 dynamic inputs shape range:
 index=0, name=data, shape_number=2, range=[[1, 224, 224, 3],[1, 112, 224, 3]], fmt = NHWC
**/
input_attrs[0].dims[0] = 1;
input_attrs[0].dims[1] = 224;
input_attrs[0].dims[2] = 224;
input_attrs[0].dims[3] = 3;
input_attrs[0].fmt=RKNN_TENSOR_NHWC;
ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
if (ret < 0) {
  fprintf(stderr, "rknn_set_input_shapes error! ret=%d\n", ret);
  return -1;
}
```

それらの中、io_num.n_inputは入力数であり、input_attrsはモデル入力のrknn_tensor_attr構造配列です。

注: ここで設定した形状は、ステップ 2 で照会した形状リストに含まれている必要があります。

入力形状を設定した後、rknn_queryは、入力と出力形状をクエリし、現在の設定が成功すると再び呼び出せます。 C のコード例は、次のようになります。

```text
// Get the input and output shapes of the current inference
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++)
{
    cur_input_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]), sizeof(rknn_tensor_attr));
    if (ret < 0)
    {
        printf("rknn_init error! ret=%d\n", ret);
        return -1;
    }
    dump_tensor_attr(&cur_input_attrs[i]);
}
rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++)
{
    cur_output_attrs[i].index = i;
    ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]), sizeof(rknn_tensor_attr));
    if (ret != RKNN_SUCC)
    {
        printf("rknn_query fail! ret=%d\n", ret);
        return -1;
    }
    dump_tensor_attr(&cur_output_attrs[i]);
}
```

注:

rknn_set_input_shapeインターフェイスは、入力テンソルの形状が4次元で、それは4次元ではないとき、NFMの使用NHWCを要求します。

rknn_set_input_shapes が呼び出される前に、RKNN_QUERY_CURRENT 接頭辞でコマンドを用いてクエリされた形状情報が無効になります。

4 . 推論**

現行の入力形状を設定した後、入力テンソルの形状情報はcur_input_attrs配列に格納されているとします。 一般的な API インターフェイスを例にとらえ、C コードの例は次のようになります。

```text
// Set input information
rknn_input inputs[io_num.n_input];
memset(inputs, 0, io_num.n_input * sizeof(rknn_input));
for (int i = 0; i < io_num.n_input; i++)
{
    int height = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[1] : cur_input_attrs[i].dims[2];
    int width = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[2] : cur_input_attrs[i].dims[3];
    cv::resize(imgs[i], imgs[i], cv::Size(width, height));
    inputs[i].index = i;
    inputs[i].pass_through = 0;
    inputs[i].type = RKNN_TENSOR_UINT8;
    inputs[i].fmt = RKNN_TENSOR_NHWC;
    inputs[i].buf = imgs[i].data;
    inputs[i].size = imgs[i].total() * imgs[i].channels();
}

// Convert the input data into the correct format and put it into the input buffer
ret = rknn_inputs_set(ctx, io_num.n_input, inputs);
if (ret < 0)
{
    printf("rknn_input_set fail! ret=%d\n", ret);
    return -1;
}

// Run inference
printf("Begin perf ...\n");
double total_time = 0;
for (int i = 0; i < loop_count; ++i)
{
    int64_t start_us = getCurrentTimeUs();
    ret = rknn_run(ctx, NULL);
    int64_t elapse_us = getCurrentTimeUs() - start_us;
    if (ret < 0)
    {
        printf("rknn run error %d\n", ret);
        return -1;
    }
    total_time += elapse_us / 1000.f;
    printf("%4d: Elapse Time = %.2fms, FPS = %.2f\n", i, elapse_us / 1000.f, 1000.f
* 1000.f / elapse_us);
}
printf("Avg FPS = %.3f\n", loop_count * 1000.f / total_time);

// Get output results
rknn_output outputs[io_num.n_output];
memset(outputs, 0, io_num.n_output * sizeof(rknn_output));
for (uint32_t i = 0; i < io_num.n_output; ++i)
{
    outputs[i].want_float = 1;
    outputs[i].index = i;
    outputs[i].is_prealloc = 0;
}

ret = rknn_outputs_get(ctx, io_num.n_output, outputs, NULL);
if (ret < 0)
{
    printf("rknn_outputs_get fail! ret=%d\n", ret);
    return ret;
}

// Release the output buffer
ret = rknn_outputs_release(ctx, io_num.n_output, outputs);
```

##### 4.1.3.4.2 ゼロコピー API {#41342-zero-copy-api}

初期化後、ゼロコピーAPIでは、RKNNモデルでサポートされている入力形状のリストはrknn_query()を通し、入力と出力メモリはrknn_create_mem()インタフェースを呼び出すことで割り当てられます。 次に、rknn_set_input_shapes() インターフェイスを呼び出して、各入力の形状情報を含むrknn_tensor_attr配列ポインターに渡ることで、電流推論に使用する形状を設定できます。 入力形状を設定した後、rknn_query() は、入力と出力の形状を成功設定後にクエリするために再び呼び出せます。 最後に、rknn_set_io_mem() インターフェイスを呼び出して、必要な入力と出力メモリを設定します。 入力形状が切り替わるたびに、新しい形状は再び設定する必要があります。新しい形状のサイズの準備とrknn_set_io_mem() インターフェイスが再び呼び出されます。 入出力を差し込み前に切る必要がない場合、繰り返しrknn_set_input_shapes() インターフェイスを呼び出す必要はありません。 典型的な使用プロセスは、以下の図に示されます。

![ソース技術図](/assets/images/rknn-v250/sdk-guide/en/p116-vector-1172.webp)

図4-6 動的形状入力インターフェースのゼロコピーAPI呼び出しプロセス

RKNNモデルでサポートする入力形状の組み合わせを初期化、入力形状の設定は上記一般的なAPIと同じで、詳細に記述されません。

違いは入力形状を設定した後に使われるインタフェースが異なっていることです。 コピーの不本性Cコードの例は、次のようにします。

```text
// Create the largest input tensor memory
rknn_tensor_mem *input_mems[io_num.n_input];
for (int i = 0; i < io_num.n_input; i++) {
    // default input type is int8 (normalize and quantize need compute in outside)
    // if set uint8, will fuse normalize and quantize to npu
    input_attrs[i].type = RKNN_TENSOR_UINT8;
    // default fmt is NHWC, npu only support NHWC in zero copy mode
    input_attrs[i].fmt = RKNN_TENSOR_NHWC;
    input_mems[i] = rknn_create_mem(ctx, input_attrs[i].size_with_stride);
...
// Create the largest output tensor memory
rknn_tensor_mem *output_mems[io_num.n_output];
for (uint32_t i = 0; i < io_num.n_output; ++i) {
    // default output type is depend on model, this require float32 to compute top5
    // allocate float32 output tensor
    int output_size = output_attrs[i].size * sizeof(float);
    output_mems[i] = rknn_create_mem(ctx, output_size);
...
// Load the input and set the model input shape, which is called once each time the input shape is switched
for (int s = 0; s < shape_num; ++s) {
    for (int i = 0; i < io_num.n_input; i++) {
        for (int j = 0; j < input_attrs[i].n_dims; ++j) {
           input_attrs[i].dims[j] = shape_range[i].dyn_range[s][j];
    .....
    ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
    if (ret < 0) {
        fprintf(stderr, "rknn_set_input_shape error! ret=%d\n", ret);
        return -1;
    ....
    // Get the input and output shapes of the current inference
    printf("current input tensors:\n");
    rknn_tensor_attr cur_input_attrs[io_num.n_input];
    memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
    for (uint32_t i = 0; i < io_num.n_input; i++) {
        cur_input_attrs[i].index = i;
        // query info
        ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]), sizeof(rknn_tensor_attr));
        if (ret < 0) {
           printf("rknn_init error! ret=%d\n", ret);
           return -1;
        dump_tensor_attr(&cur_input_attrs[i]);
        ...
        printf("current output tensors:\n");
    rknn_tensor_attr cur_output_attrs[io_num.n_output];
    memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
    for (uint32_t i = 0; i < io_num.n_output; i++) {
        cur_output_attrs[i].index = i;
        // query info
        ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &
(cur_output_attrs[i]), sizeof(rknn_tensor_attr));
        if (ret != RKNN_SUCC) {
           printf("rknn_query fail! ret=%d\n", ret);
           return -1;
        ...
        dump_tensor_attr(&cur_output_attrs[i]);
    // Specify the number of NPU cores, only 3588/3576 is supported
    rknn_set_core_mask(ctx, (rknn_core_mask)core_mask);
    // Set input information
    rknn_input inputs[io_num.n_input];
    memset(inputs, 0, io_num.n_input * sizeof(rknn_input));
    std::vector<cv::Mat> resize_imgs;
    resize_imgs.resize(io_num.n_input);
    for (int i = 0; i < io_num.n_input; i++) {
        int height = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[1] : cur_input_attrs[i].dims[2];
        int width = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[2] : cur_input_attrs[i].dims[3];
        int stride = cur_input_attrs[i].w_stride;
        cv::resize(imgs[i], resize_imgs[i], cv::Size(width, height));
        int input_size = resize_imgs[i].total() * resize_imgs[i].channels();
        // Copy external data to the zero-copy input buffer
        if (width == stride)
           memcpy(input_mems[i]->virt_addr, resize_imgs[i].data, input_size);
        else {
           int height = cur_input_attrs[i].dims[1];
           int channel = cur_input_attrs[i].dims[3];
           // copy from src to dst with stride
           uint8_t *src_ptr = resize_imgs[i].data;
           uint8_t *dst_ptr = (uint8_t *)input_mems[i]->virt_addr;
           // width-channel elements
           int src_wc_elems = width * channel;
           int dst_wc_elems = stride * channel;
           for (int b = 0; b < cur_input_attrs[i].dims[0]; b++) {
               for (int h = 0; h < height; ++h) {
                   memcpy(dst_ptr, src_ptr, src_wc_elems);
                   src_ptr += src_wc_elems;
                   dst_ptr += dst_wc_elems;
           ....
    // Update the input zero-copy buffer memory
    for (int i = 0; i < io_num.n_input; i++) {
        cur_input_attrs[i].type = RKNN_TENSOR_UINT8;
        ret = rknn_set_io_mem(ctx, input_mems[i], &cur_input_attrs[i]);
        if (ret < 0) {
           printf("rknn_set_io_mem fail! ret=%d\n", ret);
           return -1;
     ....
    // Update the output zero-copy buffer memory
    for (uint32_t i = 0; i < io_num.n_output; ++i) {
        // default output type is depend on model, this require float32 to compute top5
        cur_output_attrs[i].type = RKNN_TENSOR_FLOAT32;
        cur_output_attrs[i].fmt = RKNN_TENSOR_NCHW;
        // set output memory and attribute
        ret = rknn_set_io_mem(ctx, output_mems[i], &cur_output_attrs[i]);
        if (ret < 0) {
           printf("rknn_set_io_mem fail! ret=%d\n", ret);
           return -1;
      ....
    // Inference
    printf("Begin perf ...\n");
    double total_time = 0;
    for (int i = 0; i < loop_count; ++i) {
        int64_t start_us = getCurrentTimeUs();
        ret = rknn_run(ctx, NULL);
        int64_t elapse_us = getCurrentTimeUs() - start_us;
        if (ret < 0) {
           printf("rknn run error %d\n", ret);
           return -1;
        ...
        total_time += elapse_us / 1000.f;
        printf("%4d: Elapse Time = %.2fms, FPS = %.2f\n", i, elapse_us / 1000.f, 1000.f * 1000.f / elapse_us);
    printf("Avg FPS = %.3f\n", loop_count * 1000.f / total_time);
```

注:

1. 動的形状のケースで rknn_set_io_mem() インターフェイスの場合、入力バッファの形状とサイズの説明:

2. 初期化が完了し、rknn_set_input_shapes() インターフェイスを呼び出す前に、入力と出力のテンサーの形状は、rknn_query() インターフェイスで、RKNN_QUERY_INPUT_ATTR と RKNN_QUERY_OUTPUT_ATTR が標準で最大です。 ユーザーは、これらの2つのコマンドから得られるサイズを使用して、入力と出力メモリを割り当てることができます。 複数の入力モデルでは、いくつかの入力の形状が最大のものではない場合があります。この場合、サポートされている形状の中で最大の仕様を検索し、最大の入力と出力メモリを割り当てる必要があります。

3. 入力が非4次元の場合、fmt=UNDEFINED を使用し、元のモデル入力形状のバッファにパスします。そのサイズは入力形状とタイプから計算されます。

4. 入力が4次元の場合、fmt=NHWC または NC1HWC2 がサポートされ、NHWC や NC1HWC2 のバッファと対応するサイズ(rknn_query 経由の対応するフィールドをクエリすることで形状とサイズが異なります)。

5. rknn_query() インターフェイスでは、フラグが RKNN_QUERY_CURRENT_INPUT_ATTR と RKNN_QUERY_CURRENT_OUTPUT_ATTR であるとき、元のモデルの入力/出力の形状が得られる。その形式は NHWC または UNDEFINED です。フラグが RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR と RKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTR の場合、NPU が最適なパフォーマンスでデータを読み込むときにモデルの入力/出力の形状が取得される フォーマットは NHWC か NC1HWC2 です。

6. rknn_set_io_mem() インターフェイスで使用される緩衝整理のフォーマットが NHWC であるとき、rknn_tensor_attr の形およびfmtは RKNN_QUERY_CURRENT_INPUT_ATTR によってqueried情報に従って置かれなければなりません; 使用される緩衝整理のフォーマットが NC1HWC2 である場合、それらは RKNN_QUERY_CURRENT_NATIVE_INPUT_ATTR によってqueried情報に従って置かれるべきです。

完全な動的形状C APIデモについては、(https://github.com/airockchip/rknn-toolkit2/tree/master/rknpu2/examples/rknn_dynamic_shape_input_demo))を参照してください。

{% endraw %}
