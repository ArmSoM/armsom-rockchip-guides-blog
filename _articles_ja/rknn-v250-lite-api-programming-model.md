---
title: RKNN Toolkit Lite2 V2.5.0、パート2:ライフサイクル、入力レイアウト、出力再利用
description: RKNN Toolkit Lite2 V2.5.0、パート2:ライフサイクル、入力レイアウト、出力再利用・RKNN2 V2.5.0
excerpt: RKNN Toolkit Lite2 V2.5.0、パート2:ライフサイクル、入力レイアウト、出力再利用
translation_key: rknn-v250-lite-api-programming-model
slug: rknn-v250-lite-api-programming-model
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- RK3588
- RK3576
- V2.5.0
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RKNN Toolkit Lite2 V2.5.0、Debian 10/11/12 aarch64、SoCs のプラットフォームリファレンス ArmSoM ボードでは、SoC、アーキテクチャ、Python ホイール、BSP NPU ドライバー、ランタイムの互換性を検証します。 ハードウェアテストは行いません。 ソース暗号化セクションでは、Lite2 インストールテーブルよりも多くのプラットフォームをリストします。どちらも、推論による Lite2 デバイスサポートを拡張することなく保持されます。

中国語と英語のV2.5.0ソースから適応し、セクション番号を保持します。 中国語は中国語の数字を使用しています。英語、ロシア語、ドイツ語は英語のソース図を使用します。 PDF ラップ、テーブルの継続、コードのインデントが復元されます。 出力例はArmSoMテストではありません。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RKNN Toolkit Lite2 V2.5.0, パート1: インストール, ResNet18とリターン・コンベンション](/ja/articles/rknn-v250-lite-api-installation/)

**RKNN Toolkit Lite2 V2.5.0、パート2:ライフサイクル、入力レイアウト、出力再利用**

[RKNN Toolkit Lite2 V2.5.0, パート3:モデルの読み込み, 暗号化とランタイムの初期化](/ja/articles/rknn-v250-lite-api-loading-runtime/)

[RKNN Toolkit Lite2 V2.5.0, パート4: 推論, デバイスとバージョンのクエリ API](/ja/articles/rknn-v250-lite-api-inference-queries/)

[RKNN Toolkit Lite2 V2.5.0, パート5: エラーチェック, コアマスクとロギング](/ja/articles/rknn-v250-lite-api-errors/)

{% raw %}

## 2. . RKNNLiteプログラミングモデル {#2-rknnlite-programming-model}

RKNNLiteはRKNN Toolkit Lite2のPythonエントリーポイントです。 アプリケーションは、RKNNモデルをロードするためにこのオブジェクトを使用して、ランタイムを初期化し、継承を実行し、クエリバージョン情報を実行し、リソースを解放します。

RKNN Toolkit Lite2は、デバイス側展開を想定しています。 RKNN Toolkit2 で RKNN モデルにディープラーニングフレームワークモデルを変換し、デバイス側アプリケーションは RKNNLite() → load_rknn() → init_runtime() → 推論() → リリース() → で実行します。

RKNNモデル、ランタイム、入力データ、NPUコア構成の関係を理解することで、第3章で説明したAPIを使用する際の役立ちます。

### 2.1 オブジェクトのライフサイクル {#21-object-lifecycle}

典型的なRKNN Toolkit Lite2のライフサイクルは次のとおりです。

```text
Create RKNNLite object
    ↓
load_rknn()
    ↓
init_runtime()
    ↓
Prepare and preprocess input data
    ↓
inference()
    ↓
Post-process inference results
    ↓
release()
```

どこ:

RKNNLite() は RKNNLite オブジェクトを作成し、動詞と verbose_file を経由して詳細なログを有効にすることができます。

load_rknn() は指定されたパスから RKNN モデルを読み込む。

init_runtime() はモデル実行に必要なランタイム環境を初期化します。

inference() は、準備された入力に対する推論を実行し、出力を返す。

release() RKNNLite オブジェクトに関連付けられたリソースを解放します。

init_runtime() は、モデルが load_rknn() でロードされているかを確認し、inference() はランタイムが初期化されているかを確認します。 そのため、通常の呼び出し順はload_rknn()→init_runtime()→inference()です。

典型的なアプリケーション構造は次のとおりです。

```text
rknn_lite = RKNNLite(verbose=True)

ret = rknn_lite.load_rknn('./model.rknn')
if ret != 0:
    print('Load RKNN model failed')
    exit(ret)

ret = rknn_lite.init_runtime(
    core_mask=RKNNLite.NPU_CORE_AUTO
)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)

outputs = rknn_lite.inference(inputs=[input_data])

# Post-process outputs according to the model type.
# ...

rknn_lite.release()
```

入力データは、inference() が呼び出される前にプリプロセスされ、入力寸法と実際のデータレイアウトに応じて data_format を設定する必要があります。 推論後、出力は通常、後処理を要求し、上層アプリケーションロジックを実行します。

### 2.2 モデル、ランタイム、およびインフェレンスとの関係 {#22-relationship-between-model-runtime-and-inference}

展開プロセスは、次のステージに分けることができます。

モデル変換: RKNN Toolkit2 を使用して、ディープラーニングフレームワークモデルを RKNN モデルに変換します。

モデルローディング: RKNNLite オブジェクトに RKNN モデルをロードするために load_rknn() を使用します。

Runtime 初期化:実行環境を初期化するために init_runtime() を使用します。

推論実行: 推論結果を得るために inference() を使う。

RKNN Toolkit2とRKNN Toolkit Lite2は、さまざまなステージで動作します。

| ステージ | ツール/API | 目的 |
| --- | --- | --- |
| モデル変換 | RKNNツールキット2 | ディープラーニングフレームワークモデルをRKNNモデルに変換 |
| モデルローディング | load_rknn() | デバイス側の実行にRKNNモデルをロード |
| 実行時初期化 | init_runtime() | 実行環境を初期化 |
| モデルの実行 | 推論() | 推論を実行し、出力を返す |
| リソースリリース | リリース() | ご使用後のRKNNLiteオブジェクトリソースを解放 |

推論 API 以外にも、RKNN Toolkit Lite2 では、バージョンとプラットフォームのクエリ API も提供しています。

```text
load_rknn()
    ↓
init_runtime()
    ↓
get_sdk_version()
```

get_sdk_version()は、ランタイムが正常に初期化された後にのみ呼び出せます。 Runtime が初期化されていない場合、API は None を返します。 init_runtime() 自体はロードされるモデルを必要としているので、通常のフローはまだ load_rknn() を最初に呼び、その後 init_runtime() 、そして最終的に get_sdk_version() 。

指定したRKNNモデルが実行できるチッププラットフォームのlist_support_target_platform()クエリ。 rknn_model パラメータを通した RKNN モデルパスを受け取ります。 型番パスを指定しない場合、API は RKNN Toolkit Lite2 が現在サポートしているチッププラットフォームをカテゴリ別にプリントします。

### 2.3 入力データ、データレイアウト、出力 {#23-input-data-data-layout-and-output}

インターフェイスの署名は、現在の inference() です。

```text
inference(
    inputs,
    data_type=None,
    data_format=None,
    inputs_pass_through=None,
    get_frame_id=False,
    reuse_outputs=False
)
```

入力はモデル入力リストです。 別のパラメータは、入力データタイプ、データレイアウト、パススルー設定、非同期モードのフレームID動作、および出力メモリ再使用構成を提供します。

#### 2.3.1 入出力 {#231-inputs}

型番入力データを渡すために入力します。 リストで、各リスト項目はndarrayです。 典型的な使用法:

```text
outputs = rknn_lite.inference(inputs=[img])
```

複数の入力モデルの場合:

```text
outputs = rknn_lite.inference(
    inputs=[input0, input1]
)
```

アプリケーションは、インフェレンス API を呼び出す前に、必要なプリプロセッシングを完了する必要があります。

#### 2.3.2 data_typeおよびdata_format {#232-data_type-and-data_format}

data_typeは入力データ型を指定します。 現在のインターフェイスによってリストされているタイプはint8、uint8、int16、float16、およびfloat32を含んでいます。 デフォルト値は None です。

data_formatは入力データレイアウトを指定します。 現在サポートしている値は "nhwc" と "nchw" です。 デフォルト値は None です。 このパラメータは、ランタイム入力設定ロジックに直接渡されますので、実際の入力バッファレイアウトに値が一致していることを確実にしなければなりません。

#### 2.3.3 inputs_pass_through {#233-inputs_pass_through}

inputs_pass_throughは、各入力のフラグを通したパスを設定します。 インターフェイスは、無効/有効化表示するために0 / 1を使用し、モデル入力に対応するリストとして値が提供されます。 デフォルト値は None です。

#### 2.3.4 get_frame_id {#234-get_frame_id}

get_frame_id デフォルトは False です。 False の場合、API は出力の ndarray リストを直接返します。 True の場合、ランタイムフレーム ID は出力リストの最後に追加されます。 これは、主に、入力と出力フレームが関連付けられている必要があるときに非同期モードで使用されます。

#### 2.3.5 reuse_outputs {#235-reuse_outputs}

reuse_outputsは、出力配列メモリが再利用される方法を制御します。 デフォルト値は False で、このパラメータはデフォルトの動作を変更しないオプションの最適化です。

False(デフォルト) の場合、inference() によって返される各出力の ndarray は独自のメモリを所有し、複数の呼び出しで有効に残します。 返品いただいた結果は、安全に保管することがあります。

True なら、API は内部再利用可能なステージングバッファのビューを直接返します。そのため、呼び出しごとに大きなメモリ割り当てが発生しません。 これは、次の推論の前に出力が十分に消費される長期実行のインフェレンスループに適しています。 Note: 返された配列は、次のinference() または get_outputs() 呼び出しによって上書きされます。 結果が保持されなければならない場合は、次の呼び出しの前にそれらをコピーしてください(例えば、np.array(出力))。

#### 2.3.6 推論出力および失敗のリターン {#236-inference-output-and-failure-return}

通常、inference() は出力の ndarray オブジェクトのリストを返します。

```text
Input ndarray list
        ↓
    inference()
        ↓
Output ndarray list
        ↓
Application post-processing
```

初期化されていない場合、または入力を設定する際に例外が発生した場合は、モデルを実行したり、出力を抽出したりすると、APIは None を返します。 そのため、後処理前の返り値をチェックして、アプリケーションコードを調べる必要があります。

### 2.4 NPU の中心構成 {#24-npu-core-configuration}

init_runtime()は、NPUコアの動作モードを構成するためにcore_maskパラメータを使用します。 デフォルト値は RKNNLite.NPU_CORE_AUTO です。

RKNNLite は、次のコアマスクの定数を定義しています。

| core_mask | 値 | 説明 |
| --- | --- | --- |
| リリース:RKNNLite.NPU_CORE_AUTO | 0 | 自動モード。 デフォルト値。 |
| リリース:RKNNLite.NPU_CORE_0 | 1 | コア0モード。 |
| リリース:RKNNLite.NPU_CORE_1 | 2 | コア1モード。 |
| リリース:RKNNLite.NPU_CORE_2 | 4 | コア2モード。 |
| リリース:RKNNLite.NPU_CORE_0_1 | 3 | コア 0/1 モードを組み合わせる。 |
| リリース:RKNNLite.NPU_CORE_0_1_2 | 7 | 中心 0/1/2 はモードを結合しました。 現在のインターフェイスの説明は、RK3588 でのみサポートされているためです。 |
| リリース:RKNNLite.NPU_CORE_ALL | バックナンバー | NPUコアはすべて。 |

core_maskはRK3576/RK3588だけ有効なソースコードのノートです。 コアの組み合わせは、実際にサポートしているチップによって異なる場合があります。また、ランタイムの検証に従う必要があります。 手動コア選択が不要な場合は、デフォルトの RKNNLite.NPU_CORE_AUTO を使用してください。

典型的な初期化:

```text
ret = rknn_lite.init_runtime(
    core_mask=RKNNLite.NPU_CORE_AUTO
)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
```

### 2.5 クエリ API とリソースリリース {#25-query-apis-and-resource-release}

機種の不本化に加え、RKNN Toolkit Lite2は、デバイス列挙、SDKバージョンクエリ、モデル対応プラットフォームクエリ、リソースリリースAPIを提供します。 異なる API には、異なる前提条件があります。

SDK バージョン クエリ

get_sdk_version() は、以下の取得に使用されます。

実行時バージョン;

ドライバーバージョン;

RKNNモデルバージョン情報

呼び出しシーケンスは:

```text
load_rknn()
    ↓
init_runtime()
    ↓
get_sdk_version()
```

例:

```text
sdk_version = rknn_lite.get_sdk_version()
```

この API を呼び出す前に、実行時間が正常に初期化されなければなりません。そうしないと、API は None を返します。

モデル サポートされている-Platform クエリ

list_support_target_platform() は、指定された RKNN モデルが実行できるチッププラットフォームをクエリします。

```text
rknn_lite.list_support_target_platform(
    rknn_model='mobilenet_v1.rknn'
)
```

rknn_model=None の場合、引数はプラットフォームクエリ関数に直接渡されます。これは、RKNN Toolkit Lite2 がサポートしているプラットフォームをリストします。 明示的に指定されたモデルパスが存在しない場合、空の文字列パスを含む、API は None を返します。

リソースリリース

RKNNLiteオブジェクトの操作を終了した後、呼び出します。

```text
rknn_lite.release()
```

完全な展開フローでは、リソースリリースはモデルの推論と関連クエリ操作の後に表示されます。

```text
RKNNLite()
    ↓
load_rknn()
    ↓
init_runtime()
    ↓
inference() / get_sdk_version()
    ↓
release()
```

release() は RKNNLite オブジェクトのライフサイクルの最終ステップです。 オブジェクト上でモデル実行が完了した後、関連するリソースを速やかにリリースします。

{% endraw %}
