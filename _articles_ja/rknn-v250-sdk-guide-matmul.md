---
title: RKNN2 SDK V2.5.0・Matmul APIとMtrixのレイアウト
description: RKNN2 SDK V2.5.0・Matmul API・Mtrixレイアウト・完全開発ガイドシリーズ
excerpt: Matmul API とマトリックスのレイアウト
translation_key: rknn-v250-sdk-guide-matmul
slug: rknn-v250-sdk-guide-matmul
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

RKNN2 SDK V2.5.0・11/22**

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

**Matmul API と行列のレイアウト**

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

## 4. . 高度な機能と拡張 {#4-advanced-features-and-extensions}

## 4.1 高度なランタイム機能 {#41-advanced-runtime-features}

### 4.1.1 マトリックスの多plication API {#411-matrix-multiplication-api}

Matmul APIは、NPU(RK2118 / RV1103シリーズ/ RV1106シリーズ)で行列乗算操作を実行するRuntimeが提供するC APIの別々のセットです。 マトリックスの乗算は線形アルゲブラの重要な操作です。 動作は、C=AB の以下のように定義されます。 M×K の行列である場合、B は K×N の行列であり、C は M×N の行列です。

#### 4.1.1.1 特長と使いやすさ {#4111-features-and-usage}

主に、Matmul API は、ディープラーニングのパラメータ計算タスクに使用されます。 例えば、現在広く使われているトランスモデル構造(自己保持機構と経緯ニューラルネットワークレイヤー)のメインモジュールで行列乗算を行なうため、行列乗算の効率はトランスモデルの全体的な性能に非常に重要です。 Matmul API には、次の特性があります。

効率性: 基礎層はRKNPUと、高性能および低い電力の消費の利点を提供します。

柔軟: RKNNモデルをロードする必要はありません。 エンド・サイド・コンピューティングに一般的に使用される3つの入力データ型、int4、int8、float16をサポートし、外部メモリを使用するための別のメモリ割り当てインターフェイスやメカニズムを提供しているため、ユーザーは、入力と出力メモリを管理および再利用することができます。

#### 4.1.1.2 MATMUL API FLOW CHART(マルチ) {#4112-matmul-api-flow-chart}

![ソース技術図](/assets/images/rknn-v250/sdk-guide/en/p090-vector-929.webp)

図4-1 基本のMatmul APIの流れ図

まず、Matmul APIの構造とインターフェイスは、開発者のプログラムをコンパイルする際に含まれている必要があるrknn_matmul_api.hヘッダーファイルにあります。 上記図に基本的Matmul APIの使用状況の流れが示されています。

Matmul API の使用には、以下の手順が用いられます。

1. コンテキストを作成します。: M、K、N を含む rknn_matmul_info 構造を設定し、入力と出力の行列のデータタイプ、入力および出力行列で使用されるデータレイアウト、およびその他の情報;その後、コンテキストを初期化するために rknn_matmul_create インターフェイスを呼び出します。 初期化後、入力と出力の行列のテンソル情報を含むrknn_matmul_io_attr構造ポインターを入手してください。

2. NPUコアをオンに指定します(マルチコアNPUでチッププラットフォームでのみ有効)。rknn_matmul_set_core_maskを呼び出して、マスクを設定して特定のNPUコアを指定して計算を実行します。 マルチコアNPUを搭載したチッププラットフォームでは、このインタフェースが呼び出されていないときにデフォルトの動作が自動的にアイドルコアを選択することです。

3. 計算パラメータの行列A、B、C:rknn_matmul_set_quant_paramsを呼び出して、対応する行列の量子化パラメータ値を含むrknn_quant_params構造に渡します。 このインターフェイスが呼び出されていないときのデフォルトの動作は、各行列のscale=1.0、zero_point=0です。

4. 入力と出力メモリを作成します。: 入力と出力行列のテンソル情報のサイズに応じてメモリを作成するために、rknn_create_memインターフェイスを呼び出します。

5. 入力データに記入します。入力された行列AとBのデータを形状やデータタイプに応じて入力し、量子化値で量子化パラメータを設定します。

6. 入力と出力メモリを設定します。rknn_matmul_set_io_mem を呼び出して、データがコンテキストに埋め込まれた入力行列を記録し、出力メモリもコンテキストに記録されます。 メモリアドレスを記録するほか、このインターフェイスは設定されたレイアウトに従ってデータを並べ替えるので、入力データが入力または更新された後に呼び出される必要があります。 この動作は、ゼロコピーAPIのrknn_set_io_memインターフェースのものと異なる。

7. 行列の乗算を実行します。入力と出力メモリが設定された後、rknn_matmul_run を呼び出すと、行列の乗算を実行します。

8. 出力を処理します:行列の乗算が実行された後、設定されたレイアウトに従って出力メモリから結果を読み込みます。

9. リソースを破壊:実行が完了した後、rknn_destroy_memとrknn_matmul_destroyを呼び出して、それぞれメモリとコンテキストリソースを破壊します。

#### 4.1.1.3 MATMUL APIの運用開始 {#4113-advanced-usage-of-matmul-api}

コンテキストを作成するときは、rknn_matmul_info 構造を設定する必要があります。 rknn_matmul_infoは、行列の乗算を実行するために使用される仕様情報を表しています。 行列の乗算のスケールと入力および出力の行列のデータの種類とデータレイアウトが含まれています。 それらの中、B_layout と AC_layout は、高性能なデータレイアウトを設定するために使われます。 特定の構造定義は、次の表に示されます。

表4-1 rknn_matmul_info構造の定義

| メンバー | データ型 | 説明 |
| --- | --- | --- |
| M | int32_t | 行列 A の行数 |
| K | int32_t | 行列 A の列数 |

| メンバー | データ型 | 説明 |
| --- | --- | --- |
| N | int32_t | 行列 B の列数 |
| 型 号 | rknn_matmul_type | 入力と出力の行列のデータタイプ: RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32: 行列AとBがタイプfloat16であることを示します。行列Cはタイプfloat32です。 RKNN_INT8_MM_INT8_TO_INT32: 行列AとBは型int8であり、行列Cは型int32です。 RKNN_INT8_MM_INT8_TO_INT8: 行列A、B、Cは型int8のことです。 RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16: は、タイプfloat16のA、BおよびCがタイプであることを示します。 RKNN_FLOAT16_MM_INT8_TO_FLOAT32: 行列Aはタイプfloat16、行列Bが型int8であり、行列Cはfloat32です。 RKNN_FLOAT16_MM_INT8_TO_FLOAT16: 行列Aはタイプfloat16、行列Bは型int8の行列Bであり、Cはタイプfloat16のことです。 RKNN_FLOAT16_MM_INT4_TO_FLOAT32: 行列 A はタイプ float16 の、行列 B は型 int4 であり、行列 C はタイプ float32 のことです。 RKNN_FLOAT16_MM_INT4_TO_FLOAT16: 行列 A はタイプ float16 の行列 B はタイプ int4 であり、行列 C はタイプ float16 です。 RKNN_INT8_MM_INT8_TO_FLOAT32: は、行列 A と B が型 int8 であることを示します。行列 C は、型 float32 のことです。 RKNN_INT4_MM_INT4_TO_INT16: 行列AとBは型int4であり、行列Cは型int16であることを示します。 RKNN_INT8_MM_INT4_TO_INT32:行列Aは型int8の行列Bが型int4であり、行列Cは型int32であることを示します |
| B_layout | int16_t | 行列Bのデータレイアウト RKNN_MM_LAYOUT_NORM: 行列Bが元の形状で配置されていることを示します。すなわち、KxN形状; RKNN_MM_LAYOUT_NATIVE:行列Bは、高性能形状で配置されていることを示しています。 RKNN_MM_LAYOUT_TP_NORM:行列Bは、トランポーズ後の形状に配置されていることを示します。つまり、NxK形状 |
| B_quant_type | int16_t | 行列Bの量子化タイプ。 RKNN_QUANT_TYPE_PER_LAYER_SYM: 行列Bは、Per-Layerの方法で対称的に定量化されていることを示します。 RKNN_QUANT_TYPE_PER_LAYER_ASYM:行列Bは、パーレイヤの方法で非対称的に定量化されていることを示しています。 RKNN_QUANT_TYPE_PER_CHANNEL_SYM:行列Bは、パーチャネル方式で対称的に定量化されていることを示します。 RKNN_QUANT_TYPE_PER_CHANNEL_ASYM: 行列Bは、パーチャネル方式で非対称的に定量化されていることを示します。 RKNN_QUANT_TYPE_PER_GROUP_SYM:行列Bは、グループごとの方法で対称的に定量化されることを示しています。 RKNN_QUANT_TYPE_PER_GROUP_ASYM:行列Bは、パーグループ方式で非対称的に定量化されていることを示します。 |

| メンバー | データ型 | 説明 |
| --- | --- | --- |
| AC_layout | int16_t | 数学AとCのデータレイアウト RKNN_MM_LAYOUT_NORM: 数学AとCが元の形状に配置されていることを示します。 RKNN_MM_LAYOUT_NATIVE: 数学AとCが高性能な形状で配置されていることを示します。レイアウトの詳細な説明については、4.1.1.4の高性能データレイアウトを参照してください。 |
| AC_quant_type | int16_t | 量子化タイプ AとC. RKNN_QUANT_TYPE_PER_LAYER_SYM: 数学AとCは、Per-Layerの方法で対称的に定量化されていることを示します。 RKNN_QUANT_TYPE_PER_LAYER_ASYM: 数学AとCは、パーレイヤの方法で非対称的に定量化されていることを示しています。 |
| iommu_domain_id | int32_t | 行列のコンテキストが横たわる IOMMU アドレス空間ドメインのインデックス。 コンテキスト1対1に対応するIOMMUアドレス空間と、各IOMMUアドレス空間は4GBサイズです。 主に、Mirtrices A、B、Cの仕様が大きい場合、ドメイン内のNPUによって割り当てられたメモリが4GBを超える場合、別のドメインに切り替える必要があります。 |
| group_size | int16_t | グループ内の要素の数。 グループ化が有効になった後のみ効果をとります。 |
| 予約済み | int8_t[] | フィールド |

それらの中、行列Aの元の形状はMxKで、行列Bの元の形状はKxNであり、行列Cの元の形状はMxNです。

##### 4.1.1.3.1 指定された量子化パラメータによるマトリックスの乗算 {#41131-matrix-multiplication-with-specified-quantization-parameters}

行列製品の高ビットデータが、量子化パラメータに応じて低ビットデータに定量化する必要がある場合は、例えば、数学AとBは型int8であり、行列Cは型int8のものであり、行列の量子化パラメータを設定する必要があります。 量子化パラメータは、rknn_quant_params構造で表されるスケールとzero_pointから構成されます。 数学AとCの定量化パラメータは、rknn_matmul_set_quant_paramsインターフェイスを介して設定されます。 量子化パラメータが正常に設定された後、パーチャネル量子化モードの行列Bの量子化パラメータは、rknn_matmul_get_quant_paramsインターフェイスを介して読み込むことができます。 rknn_quant_paramsのデータ構造の定義は、次の表に示されます。

表4-2 rknn_quant_paramsの構造の定義

| メンバー | データ型 | 説明 |
| --- | --- | --- |
| 名前 | 文字[] | 行列の名前 |
| スケール | フロート* | 量子化パラメータスケール配列の先頭アドレス |
| scale_len | int32_t | 量子化パラメータスケール配列の長さ |
| zp | int32_t* | 量子化パラメータzero_point配列の最初のアドレス |
| zp_len | int32_t | 量子化パラメータの長さ zero_point 配列 |

Matmulは、パーレイヤ、パーシャネル、パーグループ、および量子化パラメータの違いは次の3つの量子化方法をサポートしています。

Per-Layerメソッド: スケールと zp 配列の長さは 1 です。

Per-Channelメソッド: スケールと zp 配列の長さは N です。

Per-Group メソッド: スケールと zp 配列の長さは N*K/group_size です。 各グループ内の要素数は、group_size で指定され、同じグループ内の要素が同じ量子化パラメータを共有します。 量子化パラメータ配列の保存順序の面では、K/group_sizeグループの定量化パラメータが最初に保存され、N量子化パラメータが保存されます。

各量子化方法は、対称的な量子化または非対称的な量子化のいずれかであることができます。対称的な量子化は、zpが0で、非対称的な量子化はzpが0でないことを意味します。

##### 4.1.1.3.2 動的形状入力のマトリックスの乗算 {#41132-matrix-multiplication-of-dynamic-shape-input}

![ソース技術図](/assets/images/rknn-v250/sdk-guide/en/p095-vector-973.webp)

図4-2 動的形状入力のためのMatmul API呼び出しプロセス

上記図に動的形状入力用のMatmul APIの使用量の流れが示されています。 動的形状のMatmul APIと基本Matmul APIの違いは次のとおりです。

1. コンテキストを作成します。: 形状と必要な形状の数を設定し、入力と出力の行列のデータタイプ、入力および出力行列で使用されるデータレイアウト、およびその他の情報を含む rknn_matmul_info 構造を設定します。 動的形状のMatmulインターフェイスパラメータrknn_matmul_infoではM、K、Nは設定する必要はありません。 次に、rknn_matmul_create_dynamic_shape インターフェイスを呼び出してコンテキストを初期化します。 初期化後、全ての形状構成で入力と出力行列のテンソル情報を含むrknn_matmul_io_attr構造配列を取得します。

2. 入力と出力メモリを作成します。まず、rknn_matmul_io_attr構造配列から最大テンソルサイズを取得し、rknn_create_memインターフェイスを呼び出して、最大入力と出力行列テンソルサイズを使用してメモリを作成します。

3. 入力形状を設定します。rknn_matmul_set_dynamic_shape インターフェイスを呼び出し、rknn_matmul_shape ポインタで渡ることで、現在の推論プロセスで使用される形状を設定します。

4. 入力と出力メモリを設定します。rknn_matmul_set_io_mem を呼び出して、データがコンテキストに埋め込まれた入力行列を記録し、出力メモリもコンテキストに記録されます。 渡された rknn_tensor_mem パラメータは、以前に作成した最大サイズの入力と出力メモリであり、rknn_matmul_tensor_attr パラメータは、現在の形状に対応する行列属性情報です。

#### 4.1.1.4 高性能化のためのデータレイアウト {#4114-the-data-layout-for-high-performance}

NPUは専用のハードウェアアーキテクチャなので、MxKやKxNなどの元の形状のデータを最も効率的なものにするためです。同様に、MxN形状のCマトリックスを記述することは最も効率的ではありません。 特別なデータレイアウトで、より高いパフォーマンスを実現できます。 AC_layout パラメータは、マトリックス A と C が高性能なデータレイアウトを使用するかどうかを制御し、B_layout パラメーターは、行列 B が高性能のデータレイアウトを使用するかどうかを制御します。 行列Aの元の形状がMxKであると仮定すると、行列Bの元の形状はKxNであり、行列Cの元の形状はMxNである。 必要なデータレイアウトは以下の通りです。

1. AC_layout=RKNN_MM_LAYOUT_NORMとB_layout=RKNN_MM_LAYOUT_NORMの場合、行列Aの形状は[M,K]で、行列Bの形状は[K,N]で、行列Cの形状は[M,N]です。

2. AC_layout=RKNN_MM_LAYOUT_NATIVE と B_layout=RKNN_MM_LAYOUT_NATIVE の場合、異なるチッププラットフォームとデータタイプの下でのマトリックス A、B、C の高性能なデータレイアウトは、次の表に示されています(分割結果はテーブル全体が丸められ、余分な部分は 0 でパッド入りします):

3. B_layout=RKNN_MM_LAYOUT_NORMとB_layout=RKNN_MM_LAYOUT_TP_NORMの違いは、前者は、行列Bは[K,N]の形状にあるが、後者は[N,K]の形状にある。後者はより良い実行効率を提供します。

表4-3 各チッププラットフォーム上のマトリックスA、B、Cの高性能形状

|  | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| 形状(int4) | 未対応 | 未対応 | [K/32,M,32] | [K/32,M,32] |
| B形(int4) | 未対応 | 未対応 | [N/64,K/32,64,32]* | [N/64,K/32,64,32] |
| C形(int16) | 未対応 | 未対応 | [N/8,M,8] | [N/8,M,8] |
| 形状(int8) | [K/16,M,16] | [K/8,M,8] | [K/16,M,16] | [K/16,M,16] |
| B形(int8) | [N/16,K/32,16,32] | [N/16,K/32,16,32] | [N/32,K/32,32,32]* | [N/32,K/32,32,32] |
| C形(int32) | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] |
| 形状(float16) | [K/8,M,8] | [K/4,M,4] | [K/8,M,8] | [K/8,M,8] |
| B形(フロート16) | [N/8,K/32,8,32] | [N/8,K/16,8,16] | [N/16,K/32,16,32] | [N/16,K/32,16,32] |
| C形(float32) | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] |

【!NOTE】

上記表のデータは、AとB(A、B)の「サメ型」ケースの高性能な形状です。 RK3576/RV1126Bは「heterogeneous」入力、すなわち、AおよびBは異なったデータ タイプを持つことを許可します。 「heterogeneous」の入力ケースでは、C型に対応した「same-type」ケースのB形と同じ、Bの高性能データレイアウトです。 例えば、A が型 int4 の場合、B は type float16 で、C は type float32 の型で、B の高性能データレイアウトは [N/16,K/32,16,32] です。 rknn_B_normal_layout_to_native_layout インターフェイスは、B の元の形状を高性能なレイアウトに変換する機能を提供します。

RK3566/RK3568プラットフォームとint8データ型を例にすると、[M,K]から[K/8,M,8]に変形した行列Aの要素が下図に示されます。

![ソース技術図](/assets/images/rknn-v250/sdk-guide/en/p097-vector-1012.webp)

図4-3 整形部の要素対応図 [M,K]から[K/8,M,8]へ変換

図では、行列Aの(i,j)-th要素に対応するデータがDi,jです。左図はshape=[M,K]と行列で、右図の各小さな行列にshape=[M,8]、上から下までそれらK/8があります。

元の形状から高性能形状へのマトリックスAまたはCを変換するための例は以下の通りです。

```text
template <typename Ti, typename To>
void norm_layout_to_perf_layout(Ti *src, To *dst, int32_t M, int32_t K, int32_t
subK){
    int outter_size = (int)std::ceil(K * 1.0f / subK);
    for (int i = 0; i < outter_size; i++)
    {
        for (int m = 0; m < M; m++)
        {
           for (int j = 0; j < subK; j++)
           {
               int ki = i * subK + j;
               if (ki >= K)
               {
                 dst[i * M * subK + m * subK + j] = 0;
               }
               else
               {
                 dst[i * M * subK + m * subK + j] = src[m * K + ki];
               }
           }
        }
    }
}
```

RK3566/RK3568プラットフォームとint8データタイプを例にすると、[K,N]から[N/16,K/32,16,32]に変形した行列Bの要素が下図に示されます。

![ソース技術図](/assets/images/rknn-v250/sdk-guide/en/p099-vector-1026.webp)

図4-4 ドット8型マトリクスBの要素対応図は[K, N]から[N/16, K/32, 16, 32]に変わっていました。

図では、行列Bの(i,j)-th要素に対応するデータがDi,jです。左図はshape=[K,N]と行列で、右側の図の各小さなキューブはshape=[K/32,16,32]、上から下までそれらのN/16を持っています。

元の形状から高性能形状へのマトリックスBを変換するための例は以下の通りです。

```text
template <typename Ti, typename To>
voi norm_layout_to_native_layout(Ti *src, To *dst, int32_t K, int32_t N, int32_t
subN, int32_t subK)
{
    int N_remain = (int)std::ceil(N * 1.0f / subN);
    int K_remain = (int)std::ceil(K * 1.0f / subK);
    for (int i = 0; i < N_remain; i++)
    {
        for (int j = 0; j < K_remain; j++)
        {
           for (int n = 0; n < subN; n++)
           {
               int ni = i * subN + n;
               for (int k = 0; k < subK; k++)
               {
                   int ki = j * subK + k;
                   if (ki < K && ni < N)
                   {
                       dst[((i * K_remain + j) * subN + n) * subK + k] = src[ki * N + ni];
                   }
                   else
                   {
                       dst[((i * K_remain + j) * subN + n) * subK + k] = 0;
                   }
               }
           }
        }
    }
}
```

【!NOTE】

完全なMatmul APIの例コードについては、https://github.com/airockchip/rknn-toolkit2/tree/master/rknpu2/examples/rknn_matmul_api_demo.を参照してください。

##### 4.1.1.4.1 マトリックス仕様制限 {#41141-matrix-specification-restrictions}

ハードウェアアーキテクチャに基づいて、Matmul API を実装し、ハードウェア仕様の対象となります。 パラメータには、次の制限があります。

AC_layout と B_layout は、独自に設定できます。 AC_layout および B_layout は、RKNN_MM_LAYOUT_NORM または RKNN_MM_LAYOUT_TP_NORM をすべてのハードウェアプラットフォームでサポートします。RK3566/RK3568 プラットフォームを除き、RKNN_MM_LAYOUT_TP_NORM をサポートします。

Matmulインターフェイスは、さまざまな入力と出力データビット幅をサポートしています。 各プラットフォームでサポートされている行列データ型の組み合わせは、次の表に示します。

表4-4 マトリクスA、BおよびCのデータ型の組み合わせはMatamulインターフェイスによって支えられます

| シリアル番号 | RK356X | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- |
| 1 | RKNN_INT8_MM_INT8_TO_INT32 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT16 |
| 2 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32 | RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32 |
| 3 |  | RKNN_INT8_MM_INT8_TO_INT32 | RKNN_INT8_MM_INT8_TO_INT32 |
| 4 |  | RKNN_FLOAT16_MM_INT8_TO_FLOAT32 | RKNN_INT8_MM_INT8_TO_FLOAT32 |
| 5 |  | RKNN_FLOAT16_MM_INT4_TO_FLOAT16 | RKNN_INT8_MM_INT8_TO_INT8 |
| 6 |  | RKNN_FLOAT16_MM_INT4_TO_FLOAT32 | RKNN_INT4_MM_INT4_TO_INT16 |
| 7 |  | RKNN_INT8_MM_INT4_TO_INT32 |  |

RK356X が RK3562/RK3566/RK3568 などのプラットフォームを参照するところ。 float16 の浮動小数点の形式は IEEE-754 標準に従います。特定のフォーマットについては、IEEE-754 の半分を参照してください。

マットのKとNのサイズ制限は、次の通りです。

各チッププラットフォーム上のKとNの表4-5サイズの制限

|  | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| Kサイズ制限(int4) | 未対応 | 未対応 | * | 32 整列 |
| Kサイズ制限(int8) | K &lt;= 10240 および K mod 32 = 0 | K &lt;= 10240 および K mod 32 = 0 | 32 整列 | 32 整列 |
| Kサイズ制限(float16) | K &lt;= 10240 および K mod 32 = 0 | K &lt;= 10240 および K mod 32 = 0 | 32 整列 | 32 整列 |
| Nサイズ制限(int4) | 未対応 | 未対応 | * | N &lt;= 8192 および N のmod 64 = 0 |
| Nサイズ制限(int8) | N &lt;= 4096 と N のMOD 16 = 0 | N &lt;= 4096 と N のMOD 16 = 0 | N &lt;= 4096 と N のモジュール 32 = 0 | N &lt;= 4096 と N のモジュール 32 = 0 |
| Nサイズ制限(float16) | N &lt;= 4096 と N のMOD 16 = 0 | N &lt;= 4096 と N のMOD 16 = 0 | N &lt;= 4096 と N のモジュール 32 = 0 | N &lt;= 4096 と N のモジュール 32 = 0 |

【!NOTE】

* 同じプラットフォーム上のAのデータ型に対応するBのものとは、サイズとアライメントの制限が同じであることを示します。 例えば、RKNN_FLOAT16_MM_INT4_TO_FLOAT32の組み合わせタイプのBのサイズとアライメントの制限は、RKNN_FLOAT16_MM_FLOAT16_TO_FLOAT32の組み合わせと同じです。

RK3588のため:

K &gt; 8192 のとき、B は T の区分に分裂します、

```text
int T = std::ceil(K / 8192);
```

例えば: 通常のレイアウト -&gt; のネイティブレイアウト、K = 20488、N = 4096、T = 3 は、3 つのセグメントにデータを分割します。

```text
subN = rknn_matmul_io_attr.B.dims[2];
subK = rknn_matmul_io_attr.B.dims[3];
```

K,Nの変換プロセスは以下のとおりです。

```text
                     (8196, 4096) (4096 / subN, 8196 / subK, subN, subK)
 (K, N) = (20488, 4096)->(8196, 4096)->(4096 / subN, 8196 / subK, subN, subK)
         normal layout (4096, 4096) (4096 / subN, 4096 / subK, subN, subK)
                   T normal layout T native layout
```

直接データ変換のためにrknn_B_normal_layout_to_native_layoutインターフェイスを使用することをお勧めします。

RK3576/RV1126B: K &gt; 4096 の B が T の区分に割れるとき、

```text
int T = std::ceil(K / 4096);
```

例えば: 通常のレイアウト -&gt; のネイティブレイアウト、K = 10240、N = 2048、T = 3 は、3 つのセグメントにデータを分割します。

```text
subN = rknn_matmul_io_attr.B.dims[2];
subK = rknn_matmul_io_attr.B.dims[3];
```

K,Nの変換プロセスは以下のとおりです。

```text
                        (4096, 2048) (2048 / subN, 4096 / subK, subN, subK)
(K, N) = (10240, 2048) -> (4096, 2048) -> (2048 / subN, 4096 / subK, subN, subK)
        normal layout (2048, 2048) (2048 / subN, 2048 / subK, subN, subK)
                     T normal layout T native layout
```

直接データ変換のためにrknn_B_normal_layout_to_native_layoutインターフェイスを使用することをお勧めします。

{% endraw %}
