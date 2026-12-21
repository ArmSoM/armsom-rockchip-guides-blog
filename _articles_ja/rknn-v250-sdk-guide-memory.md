---
title: RKNN2 SDK V2.5.0・メモリ解析、共有、再利用
description: RKNN2 SDK V2.5.0・メモリ解析・共有・再利用・完全開発ガイドシリーズ
excerpt: 記憶分析、共有および再使用
translation_key: rknn-v250-sdk-guide-memory
slug: rknn-v250-sdk-guide-memory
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

RKNN2 SDK V2.5.0・21/22**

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

[13. 動的形状モデルとデプロイ](/ja/articles/rknn-v250-sdk-guide-dynamic-shape/)

[14. マルチバッチ推論](/ja/articles/rknn-v250-sdk-guide-multi-batch/)

[15. RK3588/RK3576 の NPU SRAM](/ja/articles/rknn-v250-sdk-guide-sram/)

[16. キャッシュコヒーレンシとスパース推論](/ja/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. カスタム演算子：Python と C API](/ja/articles/rknn-v250-sdk-guide-custom-operators/)

[18. 暗号化モデルのデプロイ](/ja/articles/rknn-v250-sdk-guide-encryption/)

[19. 精度の問題の切り分け](/ja/articles/rknn-v250-sdk-guide-accuracy/)

[20. 性能分析とネットワーク最適化](/ja/articles/rknn-v250-sdk-guide-performance/)

**メモリー解析、共有、再利用**

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 5.3 メモリ分析と最適化 {#53-memory-analysis-and-optimization}

### 5.3.1 メモリ構成と解析方法の紹介 {#531-introduction-to-memory-composition-and-analysis-methods}

#### 5.3.1.1 メモリーコンピュレーション・ダリング RKNNモデル RUNTIME {#5311-memory-composition-during-rknn-model-runtime}

RKNNモデルのランタイムメモリは、主に4つの部品で構成されています:重量と内部のテンソル、構成を登録し、入力テンソルと出力テンソル。 実行時のメモリは通常、rknn_init で作成されます。

#### 5.3.1.2 モデル記憶分析方法 {#5312-model-memory-analysis-method}

rknn_init() インターフェイスが呼び出されると、ユーザーがモデルによって割り当てられたメモリを閲覧したり、モデルの重みを外部に割り当てる必要があるときに、rknn_query インターフェイスを呼び出して、RKNN_QUERY_MEM_SIZE でモデルの重みや内部メモリを照会する (入力と出力を除く)、 モデルの推論に使用するすべてのDMAメモリとSRAMメモリの占有率(SRAMがオンになっているか、この機能がないかどうか0)。

以下はサンプルコードです。

```text
 rknn_context ctx = 0;

 // Load RKNN Model
 int ret = rknn_init(&ctx, model_path, 0, NULL, NULL);
 if (ret < 0) {
    printf("rknn_init fail! ret=%d\n", ret);
    return -1;
 }

 // Get weight and internal mem size
 rknn_mem_size mem_size;
 ret = rknn_query(ctx, RKNN_QUERY_MEM_SIZE, &mem_size, sizeof(mem_size));
 if (ret != RKNN_SUCC) {
    printf("rknn_query fail! ret=%d\n", ret);
    return -1;
 }
 printf("total weight size: %d, total internal size: %d\n", mem_size.total_weight_size, mem_size.total_internal_size);
```

### 5.3.2 外部に割り当てられたメモリを使用する方法 {#532-how-to-use-externally-allocated-memory}

#### 5.3.2.1 EXTERNALLYオールコートインプットとアウトプットメモリー {#5321-externally-allocate-input-and-output-memory}

セクションC API Zero-Copy Processで言及されているものによると、ユーザーがゼロコピーAPIを使用している場合は、入力と出力のテンソルに対してメモリを外部に割り当て、NPUによって使用するために設定できます。 特定のプロセスについては、C API Zero-Copy Process のフローチャートを参照してください。 外部メモリ割り当て方式を使用するには、ゼロコピーAPIのみが使用できます。 この方法は、ユーザーが使用するためにNPUのメモリを手動で割り当てる必要があるシナリオに主に適用されます。また、NPUはrknn_create_mem()インターフェイスを介してメモリ自体を割り当てます。

外部メモリは、物理アドレスとfdsで記録でき、主に次の2つのインターフェイスで作成されます。

rknn_create_mem_from_phys(): 物理的なアドレスによるrknn_tensor_memの構造を作成して下さい

rknn_create_mem_from_fd(): fd で rknn_tensor_mem 構造を作成します。

mpi mmz でメモリを作成する例を示します。 この例では、rknn_create_mem_from_phys() インターフェイスを使用して、外部メモリの物理的なアドレスをインポートし、物理メモリ情報を運ぶ rknn のテンソルのメモ構造を作成します。 以下はサンプルコードです。

```text
// Create input tensor memory
rknn_tensor_mem* input_mems[1];
// default input type is int8 (normalize and quantize need compute in outside)
// if set uint8, will fuse normalize and quantize to npu
input_attrs[0].type = input_type;
// default fmt is NHWC, npu only support NHWC in zero copy mode
input_attrs[0].fmt = input_layout;

input_mems[0] = rknn_create_mem_from_phys(ctx, input_phys, input_virt, input_attrs[0].size_with_stride);

...

// Create output tensor memory
rknn_tensor_mem* output_mems[io_num.n_output];
for (uint32_t i = 0; i < io_num.n_output; ++i) {
    output_mems[i] = rknn_create_mem_from_phys(ctx, output_physs[i], output_virts[i], output_attrs[i].size);
}

// Set input tensor memory
ret = rknn_set_io_mem(ctx, input_mems[0], &input_attrs[0]);
if (ret < 0) {
    printf("rknn_set_io_mem fail! ret=%d\n", ret);
    return -1;
}

// Set output tensor memory
for (uint32_t i = 0; i < io_num.n_output; ++i) {
    // set output memory and attribute
    ret = rknn_set_io_mem(ctx, output_mems[i], &output_attrs[i]);
    if (ret < 0) {
        printf("rknn_set_io_mem fail! ret=%d\n", ret);
        return -1;
    }
}
```

外部メモリの物理アドレスを参照するだけでなく、fdを参照することで外部に割り当てられたメモリも使用できます。 以下はサンプルコードです。

```text
int mb_flags = RK_MMZ_ALLOC_TYPE_CMA | RK_MMZ_ALLOC_UNCACHEABLE;

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, mem_size.total_weight_size, mb_flags);
if (ret < 0) {
    printf("RK_MPI_MMZ_Alloc failed, ret: %d\n", ret);
    return ret;
}

void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
if (weight_virt == NULL) {
    printf("RK_MPI_MMZ_Handle2VirAddr failed!\n");
    return -1;
}

int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);
if (weight_fd < 0) {
    printf("RK_MPI_MMZ_Handle2Fd failed!\n");
    return -1;
}

weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);

int mb_flags = RK_MMZ_ALLOC_TYPE_CMA | RK_MMZ_ALLOC_UNCACHEABLE;

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, mem_size.total_weight_size, mb_flags);
if (ret < 0) {
    printf("RK_MPI_MMZ_Alloc failed, ret: %d\n", ret);
    return ret;
}

void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
if (weight_virt == NULL) {
    printf("RK_MPI_MMZ_Handle2VirAddr failed!\n");
    return -1;
}

int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);
if (weight_fd < 0) {
    printf("RK_MPI_MMZ_Handle2Fd failed!\n");
    return -1;
}

weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);
```

#### 5.3.2.2 EXTERNALLYオールカテードモデルメモリー {#5322-externally-allocated-model-memory}

9.1節で述べたように、モデルメモリの占有率は2つの部分に分けられます。1部は内部メモリであり、他の部分は重量記憶です。 外部に割り当てられたモデルメモリを使用する必要がある場合、rknn_set_weight_mem()とrknn_set_internal_mem()インタフェースを介してモデル重量と内部で使われるメモリを設定できます。 以下は参考例です。

```text
// Load RKNN Model
ret = rknn_init(&ctx, model_virt, model_size, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
TIME_END(rknn_init);
if (ret < 0) {
    printf("rknn_init fail! ret=%d\n", ret);
    return -1;
}

//query and inset input / output tensor
...

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, SIZE_ALIGN_128(mem_size.total_weight_size), mb_flags);
void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);
weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);
ret = rknn_set_weight_mem(ctx, weight_mem);
if (ret < 0) {
    printf("rknn_set_weight_mem fail! ret=%d\n", ret);
    return -1;
}
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);

// Allocate internal memory in outside
MB_BLK internal_mb;
rknn_tensor_mem* internal_mem;
ret = RK_MPI_MMZ_Alloc(&internal_mb, SIZE_ALIGN_128(mem_size.total_internal_size), mb_flags);
void* internal_virt = RK_MPI_MMZ_Handle2VirAddr(internal_mb);
int internal_fd = RK_MPI_MMZ_Handle2Fd(internal_mb);

internal_mem = rknn_create_mem_from_fd(ctx, internal_fd, internal_virt, mem_size.total_internal_size, 0);
ret = rknn_set_internal_mem(ctx, internal_mem);
if (ret < 0) {
    printf("rknn_set_internal_mem fail! ret=%d\n", ret);
    return -1;
}
printf("internal mb info: virt = %p, fd = %d, size: %d\n", internal_virt, internal_fd, mem_size.total_internal_size);
```

### 5.3.3 内部記憶の再利用 {#533-internal-memory-reuse}

RKNN API は、NPU メモリの外部管理のためのメカニズムを提供します。 RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE パラメータで、モデルの中間機能メモリが外部に割り当てられていることをユーザが指定できます。 この関数の典型的なアプリケーションシナリオは、次のようになります。

展開中に、すべての NPU メモリがユーザーによって割り当てられるため、システム メモリ全体の全体的な配置が容易になります。

特に、メモリが非常にタイトであるRV1103/RV1106のような装置のために、中間の特徴の記憶が異なったコンテキストを渡る再使用される複数のモデル連続したシナリオで使用されます。

たとえば、下の図には2つのモデルがあります。 モデル1の内包占有率はモデル2よりも大きいです。 モデル1とモデル2が順次実行されている場合は、アドレス0x00000000~0x000c4000でメモリのブロックはモデル1とモデル2に割り当てられている必要があります。 モデル1の推論が終わったら、このメモリはモデル2で読み書きし、内部のテスタデータを記述してメモリを保存することができます。

![図5-16 同じメモリアドレス空間を共有する2つのモデル内部テナーの例](/assets/images/rknn-v250/sdk-guide/en/p179-figure-01.webp)

図5-16 同じメモリアドレス空間を共有する2つのモデル内部テナーの例

モデルは1のパスがmodel_path_aであり、モデル2のパスはmodel_path_bです。 サンプルコードは以下の通りです。

```text
rknn_init(&ctx_a, model_path_a, 0, RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_a, RKNN_QUERY_MEM_SIZE, &mem_size_a, sizeof(mem_size_a));
rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_b, RKNN_QUERY_MEM_SIZE, &mem_size_b, sizeof(mem_size_b));

// Get the largest internal size of the two models
max_internal_size = MAX(mem_size_a.total_internal_size,
mem_size_b.total_internal_size);
internal_mem_max = rknn_create_mem(ctx_a, max_internal_size);

// Set the internal memory of model a
internal_mem_a = rknn_create_mem_from_fd(ctx_a, internal_mem_max->fd, internal_mem_max->virt_addr, mem_size_a.total_internal_size, 0);
rknn_set_internal_mem(ctx_a, internal_mem_a);

// Set the internal memory of model b
internal_mem_b = rknn_create_mem_from_fd(ctx_b, internal_mem_max->fd, internal_mem_max->virt_addr, mem_size_b.total_internal_size, 0);
rknn_set_internal_mem(ctx_b, internal_mem_b);
```

### 5.3.4 多面的再利用 RKNN コンテキスト {#534-multi-threaded-reuse-rknn-context}

複数スレッドのシナリオでは、複数のスレッドで同時にモデルを実行できます。 それぞれのスレッドがコンテキストを個別に初期化する場合、メモリ消費は非常に大きい。 そのため、データの構造を繰り返して、ランタイムメモリ使用量を削減するなど、コンテキストを共有することを検討することができます。 RKNN API は、コンテキストを再利用するためのインターフェイスを提供します。 インターフェイスは以下のように定義されます。

```text
int rknn_dup_context(rknn_context* context_in,rknn_context* context_out)
```

context_in は初期化されたコンテキストで、context_out は context_in を再使用するコンテキストです。 下の図のように、2つの文脈のモデル構造は同じなので、コンテキストは再利用できます。

![図5-17 同一モデルの2つのコンテクストを再使用例](/assets/images/rknn-v250/sdk-guide/en/p181-figure-01.webp)

図5-17 同一モデルの2つのコンテクストを再使用例

### 5.3.5 複数の解像度モデルは同じ重量を共有します {#535-multiple-resolution-models-share-the-same-weights}

異なる解像度の複数のモデルが同じ重量を持っている場合、メモリ使用量を減らすために同じ重量を共有することができます。 RKNPU SDK では、&lt;= 1.5.0 をバージョンアップし、異なる解像度のモデル間でダイナミックな切り替えを実現できます。 バージョン1.5.0以降は、ダイナミックな形状機能に置き換えられました。

下図に示すように、モデル A とモデル B の重量はまったく同じです。

![図5-18 異なる解像度の共有重量を持つ2つのモデルの例](/assets/images/rknn-v250/sdk-guide/en/p182-figure-01.webp)

図5-18 異なる解像度の共有重量を持つ2つのモデルの例

複数の解像度モデルは、以下の手順に従って同じ重量を共有することができます。

1. RKNNモデルを変換する際には、モデルの1つがマスターモデルとして設定され、 rknn.configインターフェイスは、remove_weight=False パラメータを設定します。他のモデルはスレーブモデルとして設定され、パラメータ remove_weight=True セットで設定されます。 マスターRKNNモデルは重量を含み、スレーブRKNNモデルは、複雑なクラス重量は含まれていません。

2. デプロイ時に、まずマスターRKNNモデルを初期化し、スレーブRKNNモデルを初期化します。 スレーブモデルの初期化時に、RKNN_FLAG_SHARE_WEIGHT_MEM フラグを使用し、マスターモデルのコンテキストである新しいパラメーター rknn_init_extend を追加します。 マスターモデルパスがmodel_Aとスレーブモデルパスがmodel_Bであるという仮定。 サンプルコードは以下の通りです。

```text
rknn_context context_A;
rknn_context context_B;
ret = rknn_init(&context_A,model_A,0,0,NULL);
...
rknn_init_extend extend;
extend.ctx = context_A;
ret = rknn_init(&context_B,model_B,0,RKNN_FLAG_SHARE_WEIGHT_MEM,&extend);
```

{% endraw %}
