---
title: RKNN2 SDK V2.5.0・ゼロコピーインターフェースとI/O制約
description: RKNN2 SDK V2.5.0・ゼロコピーインターフェースとI/O制約・完全開発ガイドシリーズ
excerpt: ゼロコピーインターフェイスとI/O制約
translation_key: rknn-v250-sdk-guide-zero-copy
slug: rknn-v250-sdk-guide-zero-copy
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

RKNN2 SDK V2.5.0・8/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

[5. 量子化、混合量子化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)

[6. 推論、精度、性能、メモリの評価](/ja/articles/rknn-v250-sdk-guide-evaluation/)

[7. Runtime のライフサイクル、レイアウト、メモリ](/ja/articles/rknn-v250-sdk-guide-runtime-basics/)

**ゼロコピーインターフェイスとI/O制約**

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

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 3.1.6 RKNNのランタイムゼロ コピー インターフェイス {#316-rknn-runtime-zero-copy-interface}

#### 3.1.6.1 ゼロ・COPY 導入 {#3161-zero-copy-introduction}

現在、RK3562 / RK3566 / RK3568 / RK3576 / RK3588 / RV1126BのAPIの2グループが、一般的なAPIインターフェイスとゼロコピープロセスAPIインターフェース、およびRV1103シリーズ/ RV1106シリーズは、ゼロコピープロセスAPIインタフェースをサポートしています。 ゼロコピー例コードについては、rknpu2 プロジェクトで例/rknn_zero_copy ディレクトリを参照して下さい。 詳しい情報と、rknpu2のコードリポジトリについては、リンクをご覧ください:https://github.com/airockchip/rknn-toolkit2/tree/master/rknpu2.

RKNNモデルの推論を行うと、出力処理を実行している入力処理、NPU の3つの主要なプロセスを経て、生データは大きく分けられます。 現在、モデル入力フォーマットや量子化方法により、インターフェイス内の2つの処理フローがあります。一般的なAPIとゼロコピーAPIは、図3-5および図3-6で示されています。 API の 2 つのグループの主な違いは、フレームのデータが更新されるたびに、一般的なインターフェイスは、外部モジュールによって割り当てられたデータを NPU の実行時間入力メモリにコピーする必要があります。一方、ゼロコピー プロセス インターフェイスは、事前に割り当てられたメモリ(NPU のランタイムによって作成されたメモリを含むか、DRM フレームワークなどの他の外部フレームワークによって作成されるメモリを含みます)を使用しており、メモリのコピーを削減し、より良いパフォーマンスを提供し、帯域幅を低下させます。 ユーザ入力データが仮想アドレスのみである場合、一般的なAPIインターフェースのみが使用できます。ユーザ入力データに物理的なアドレスやfdがある場合、両方のインターフェイスのグループが使用できる。 一般的な API とゼロコピー API は、混合された方法で呼び出せません。

![ソース技術図](/assets/images/rknn-v250/sdk-guide/en/p071-vector-731.webp)

図3-5 一般的なAPIのデータ処理フロー

![ソース技術図](/assets/images/rknn-v250/sdk-guide/en/p071-vector-734.webp)

図3-6 ゼロコピーAPIのデータ処理フロー

1. 一般API

一般的なAPIの流れは図3-5で示します。 データの正規化、量子化、データレイアウト変換、およびCPU上で実行されるデータの解読(ゼロコピー入力要件が満たされた場合、NPU上での正規化と量子化が実行されますが、入力データは、モデルの入力バッファにCPUによってコピーされなければなりません)、モデル自体の推論はNPUで実行されます。

1. ゼロコピー API

図3-6にゼロコピーAPIのフローを示します。 一般的な API のデータ処理フローを最適化します。ゼロコピー API、正規化、量子化、モデルの推論は NPU 上で実行されますが、出力データレイアウト変換と CPU または NPU 上で実行される解体プロセスが使用されます。 ゼロコピー API は、一般的な API よりも、入力データを効率的にフローする処理を行います。

コピーのゼロのシナリオの使用条件は、次の表に示されます。

表3-2 ゼロコピー入力要件

| 入力寸法 | RV1103B / RV1106B / RK3566 / RK3568 | RK3562 / RK3576 / RK3588 / RV1103 / RV1106 / RV1126B |
| --- | --- | --- |
| 4次元、チャネルの数は1、3、4です | 幅8バイト整列 | 幅16バイト整列 |
| 4次元ではない | 合計サイズ 8 バイト アラインメント | 合計サイズ 16 バイト アライメント |

#### 3.1.6.2 C API ゼロコピシープロセス {#3162-c-api-zero-copy-process}

ゼロコピーAPIインターフェイスは、rknn_tensor_memory構造を使用し、推論前に作成し、設定する必要があります。また、構造内のメモリ情報は、インフェレンス後に読み込まれます。 ユーザーがモデルのモジュールメモリ(入力/出力/重量/インターメディアテクト結果)を割り当てる必要があるか、メモリ表現(ファイル記述子/物理アドレスなど)に応じて、図3-9に示すように、次の3つの典型的なゼロコピー呼び出しプロセスがあります。 赤の部分は、インターフェイスとデータ構造をゼロコピー用に特別に追加し、イタリックは、インタフェースコール間で渡されたデータ構造を示しています。

実行時間によって割り当てられた入出力記憶

![図 3-7 Zero-copy API インターフェイス呼び出しプロセス (入力/出力を内部に割り当て)](/assets/images/rknn-v250/sdk-guide/en/p073-figure-01.webp)

図 3-7 Zero-copy API インターフェイス呼び出しプロセス (入力/出力を内部に割り当て)

図3-7 に示すように、入力/出力メモリがランタイムによって割り当てられたとき、rknn_create_mem() インターフェイスは rknn_tensor_memory 構造を作成するために呼び出され、rknn_set_io_mem() は入力と出力 rknn_tensor_memory 構造をセットします。

rknn_create_mem() インターフェイスで作成した入力/出力メモリ情報構造は、ファイル記述子メンバーと物理アドレスが格納されます。 RGAインターフェイスは、NPU:preprocess_rga() が割り当てられたメモリ情報を使用しており、RGAインタフェースは stream_fd が RGA インターフェイスの入力ソースのメモリデータを表し、postprocess_cpu() は、後処理の CPU 実装を表しています。

外部に入力/出力メモリを割り当てられた

![ソース技術図](/assets/images/rknn-v250/sdk-guide/en/p074-vector-754.webp)

図 3-8 Zero-copy API インターフェイス呼び出しプロセス (入力/出力を外部に割り当て)

図3-8に示すように、入力/出力メモリが外部に割り当てられたとき、rknn_create_mem_from_fd()/rknn_create_mem_from_phys() インターフェイスは、rknn_tensor_memory構造を作成するために呼び出され、rknn_set_io_mem()は入力と出力されたrknn_tensor_memory構造を設定します。 flush_cache は、ユーザーが割り当てられたメモリタイプに関連付けられたインターフェイスを呼び出す必要があることを示します。出力キャッシュをフラッシュします。

入力/出力/重量/中間の結果の記憶は外面的に割り当てられます

![ソース技術図](/assets/images/rknn-v250/sdk-guide/en/p075-vector-771.webp)

図3-9 ゼロコピーAPIインターフェースコールプロセス(入力/出力/重量/インターメディアテクトの結果は外部に割り当て)

図3-9に示すように、入力/出力/重量/インターメディアトの結果メモリが外部に割り当てられたとき、rknn_create_mem_from_fd()/rknn_create_mem_from_phys() インターフェイスは、rknn_tensor_memory 構造を作成するために呼び出されます。rknn_set_io_mem() 入力と出力 rknn_tensor_memory 構造を設定します。 rknn_set_weight_mem()/rknn_set_internal_mem()は、重量/中間結果rknn_tensor_memory構造をセットします。

#### 3.1.6.3 C API ゼロコピシー エイジ {#3163-c-api-zero-copy-usage}

図3-7 をとって、ゼロコピー API インターフェイス呼び出しプロセス (input/output は内部で割り当てられます)、例えば、使用方法は次のようにします。

rknn_query()

入力:

関連する属性(注記、RKNN_QUERY_INPUT_ATTRではなく)をクエリするために、RKNN_QUERY_NATIVE_INPUT_ATTRを使用します。 queried fmt(レイアウトとも呼ばれる)が異なる場合、事前にデータを処理する方法も異なります。 ハードウェアの効率性に最適な入力レイアウトとタイプを問い合わせる方法です。

rknn_query() の入力例は以下の通りです。

. . レイアウトがRKNN_TENSOR_NCHWである場合、入力は一般的に4次元であり、データ型は bool か int64です。 NPU にデータを渡す場合は、NPU の NCHW 形式で配置する必要があります。

. . レイアウトがRKNN_TENSOR_NHWCである場合、入力は一般に4次元であり、データ タイプはfloat16/int8/uint8であり、入力チャネルの数は1、3または4です。 NPU にデータを渡す場合は、NPU の NHWC 形式で配置する必要があります。 pass_through=1 の場合、幅は、クエリされた w_stride 値に応じて、固定アライメントする必要があることに注意してください。

. . レイアウトがRKNN_TENSOR_NC1HWC2である場合、入力は一般に4次元であり、データ タイプはfloat16/int8であり、入力チャネルの数は1、3または4ではありません。 pass_through=0 時、入力データは NHWC 形式で配置され、インターフェイスは内部で NHWC から NC1HWC2 への CPU 変換を実行します。 pass_through=1 の場合、入力データは NC1HWC2 形式で配置され、ユーザーは外部に変換する必要があります。

d. . レイアウトがRKNN_TENSOR_UNDEFINEDである場合、入力は一般に4次元ではないです。 NPU にデータを渡す場合は、ONNX モデルの入力形式に応じて NPU に渡される必要があります。 NPU は、意味/std 処理やレイアウト変換を実行しません。

ユーザーが必要とする入力構成がクエリインターフェイスで得られるrknn_tensor_attr構造と異なっている場合、rknn_tensor_attr構造はそれに応じて変更することができます。 現在、テーブル3-3でサポートされているmodifiable入力データタイプが表示されます。 特別な注意: クエリされたデータタイプが uint8 で、ユーザーが float32 のデータに渡したいなら、 rknn_tensor_attr 構造のサイズは元のサイズを 4 回に変更されなければならないし、その中のデータタイプは RKNN_TENSOR_FLOAT32 に修正する必要があります。 このように変更した後、ハードウェアの効率は最適化されず、内部でCPUを呼び出してデータ型変換を実行します。

表3-3 入力 modifiableデータ型テーブル

| ユーザタイプ/クライドモデルタイプ | ブール | int8 | float16 | int16 | int32 | インサート64 |
| --- | --- | --- | --- | --- | --- | --- |
| ブール | Y |  |  |  |  |  |
| int8 |  | Y |  |  |  |  |
| uint8 |  | Y | Y |  |  |  |
| float32 |  | Y | Y |  |  |  |
| float16 |  |  | Y |  |  |  |
| int16 |  |  |  | Y |  |  |
| int32 |  |  |  |  | Y |  |
| インサート64 |  |  |  |  |  | Y |

出力:

関連する属性(注記、RKNN_QUERY_OUTPUT_ATTRではなく)をクエリするために、RKNN_QUERY_NATIVE_OUTPUT_ATTRを使用します。 切り取りされたfmt(レイアウトとも呼ばれる)が異なる場合、必要な後処理も異なります。 出力レイアウトやハードウェアの効率性に最適なタイプを問い合わせる方法です。

出力が4次元で、NHWCレイアウトで4次元出力を必要とする場合、関連する属性をクエリするためにRKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTRを使うことができます。 このように、NHWCレイアウトの出力を直接入手できます。

rknn_query() の出力例は以下の通りです。

. . レイアウトがRKNN_TENSOR_NC1HWC2の場合、出力は一般的に4次元であり、データ型はfloat16/int8です。 ユーザーが NCHW レイアウトを必要とするときは、NC1HWC2 から NCHW への変換は外部に実行する必要があります。

. . レイアウトがRKNN_TENSOR_UNDEFINEDの場合、出力は一般的に4次元ではなく、データ型はfloat16/int8です。 外部にレイアウト変換を行う必要はありません。

. . レイアウトがRKNN_TENSOR_NCHWの場合、出力は一般的に4次元であり、データ型はfloat16/int8です。 外部にレイアウト変換を行う必要はありません。

d. . レイアウトがRKNN_TENSOR_NHWCの場合、出力は一般的に4次元であり、データ型はfloat16/int8です。 ユーザーはレイアウトを照会するためにRKNN_QUERY_NATIVE_NHWC_OUTPUT_ATTRインターフェイスを呼び出すとき、このケースは一般的に起こります。

ユーザーが要求する出力構成がクエリインターフェイスで得られるrknn_tensor_attr構造と異なっている場合、rknn_tensor_attr構造はそれに応じて変更することができます。 設定情報はテーブル3-5と表3-4に表示します。 特別な注意: queried 出力データ型が int8 で、ユーザーは float32 出力を取得したい場合、 rknn_tensor_attr 構造のサイズは元のサイズを 4 回に修正されなければならないし、その中のデータタイプは RKNN_TENSOR_FLOAT32 に変更する必要があります。 このように変更した後、ハードウェアの効率は最適化されず、内部でCPUを呼び出してデータ型変換を実行します。

表3-5 出力 modifiable データ タイプ テーブル

| ユーザタイプ/クライドモデルタイプ | ブール | int8 | float16 | int16 | int32 | インサート64 |
| --- | --- | --- | --- | --- | --- | --- |
| ブール | Y |  |  |  |  |  |
| int8 |  | Y |  |  |  |  |
| uint8 |  |  |  |  |  |  |
| float32 |  | Y | Y |  |  |  |
| float16 |  |  | Y |  |  |  |
| int16 |  |  |  | Y |  |  |
| int32 |  |  |  |  | Y |  |
| インサート64 |  |  |  |  |  | Y |

表3-4 出力 modifiableレイアウト タイプ テーブル

| ユーザレイアウト/モデルレイアウトをクエリ | NC1HWC2 | NCHW | NHWC | UNDEFINE |
| --- | --- | --- | --- | --- |
| NC1HWC2 | Y |  |  |  |
| NCHW | Y | Y |  |  |
| NHWC |  |  | Y |  |
| UNDEFINE |  |  |  | Y |

ゼロコピーインターフェイス NPU 出力構成は、 RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B 表3-6で示され、サポートされるゼロコピーインターフェイスNPUの出力構成は RV1106/RV1106B/RV1103/RV1103B 表 3-7 に示されます。

表3-6 RK3562/RK3566/RK3568/RK3576/RK3588/RV1126Bゼロコピー インターフェイスNPUによって支えられる出力構成

| モデルタイプ | 出力データ型 | 出力寸法 | サポートされている出力レイアウト |
| --- | --- | --- | --- |
| int8モデル | int8/float16/float32 | 寸法: 4 | NCHW/NC1HWC2/NHWC |
| int8モデル | int8/float16/float32 | 非4次元 | UNDEFINE |
| float16 モデル | float16/float32 | 寸法: 4 | NCHW/NC1HWC2/NHWC |
| float16 モデル | float16/float32 | 非4次元 | UNDEFINE |

表 3-7 RV1103/RV1103B/RV1106/RV1106Bゼロコピー インターフェイス NPU によって支えられる出力構成

| モデルタイプ | 出力データ型 | 出力寸法 | サポートされている出力レイアウト |
| --- | --- | --- | --- |
| int8モデル | インサート8 / フロート16 | 寸法: 4 | NCHW/NC1HWC2/NHWC |
| int8モデル | インサート8 / フロート16 | 非4次元 | UNDEFINE |

rknn_create_mem

ゼロコピーAPIインターフェイスは、rknn_tensor_memory構造を使用し、推論前に作成し、設定する必要があります。また、構造内のメモリ情報は、インフェレンス後に読み込まれます。 RKNN_QUERY_NATIVE_INPUT_ATTR と RKNN_QUERY_NATIVE_OUTPUT_ATTR によってクエリされたレイアウトとタイプを変更する必要がない場合、デフォルト設定の size_with_stride でメモリを作成するだけです。 対応するレイアウトとタイプが変更されている場合は、対応するサイズ(例えば出力データ型がint8の場合、ユーザーはfloat32出力を取得したい場合、元のサイズを4回に変更する必要があります)に従ってメモリを作成する必要があります。

rknn_set_io_mem

rknn_set_io_mem() は、モデル入力/出力メモリ情報を含む rknn_tensor_mem 構造を設定するために使われます。 rknn_init() と同様に、最初は一度だけ呼び出され、rknn_run() は繰り返し実行できます。

{% endraw %}
