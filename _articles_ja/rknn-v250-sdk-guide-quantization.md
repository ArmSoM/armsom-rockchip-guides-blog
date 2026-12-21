---
title: RKNN2 SDK V2.5.0・定量化、ハイブリッド定量化、QAT
description: RKNN2 SDK V2.5.0・定量化、ハイブリッド定量化、QAT・完全開発ガイドシリーズ
excerpt: 定量化、ハイブリッド量子化、QAT
translation_key: rknn-v250-sdk-guide-quantization
slug: rknn-v250-sdk-guide-quantization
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

RKNN2 SDK V2.5.0・5/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

**定量化、ハイブリッド量子化、QAT**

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

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 2.2 モデル量子化 {#22-model-quantization}

### 2.2.1 定量化の基本的な考え方 {#221-basic-concepts-of-quantization}

#### 2.2.1.1 定量化の定義 {#2211-quantization-definition}

モデルの量子化は、FP32をINT8に変換するなど、ディープラーニングモデルの浮動小数点パラメータや活性化値の変換を固定ポイント表現にすることを指します。 定量化はメモリ使用量を削減し、モデル圧縮と推論加速を有効にしますが、通常、一定度の精度損失をもたらします。

浮動小数点値と固定ポイント数の間のマッピング機能の形式によると、量子化は線形量子化と非線形量子化に分けることができます。 一般的な非線形量子化方法には、指数関数的な量子化、コードブックの量子化、および部分的に線形量子化が含まれます。 RKNN-Toolkit2は、線形量子化のみをサポートしています。 線形量子化では、固定点数間の間隔は均一です。例えば、INT8の線形量子化は均一量子化範囲を256に均等に分けます。それはまた均一量子化と呼ばれる理由です。 量子化ゼロポイントが0であるかどうかによると、線形量子化は対称的な量子化および非対称的な量子化に分けることができます。 対称定量化は、非対称的な量子化の簡素化された形態です。非対称的な量子化は通常、非均一なデータ分布をよりよく処理するため、非対称的な量子化がより一般的に練習で使用されます。

![図2-2 リニア対称定量化とリニア非対称定量化](/assets/images/rknn-v250/sdk-guide/en/p041-figure-01.webp)

図2-2 リニア対称定量化とリニア非対称定量化

#### 2.2.1.2 定量化の処理 {#2212-quantization-calculation}

線形非対称的な量子化を例にとり、フローティングポイント数を数値化して署名された固定点数に計算するという計算は次のようにします。

```text
x_int = clamp(round(x / s) + z; -2^(b-1), 2^(b-1)-1)  (6-1)
```

$x が浮動小数点数である x int は、定量固定ポイント番号で、 ⋅ ⋅ は、ラウンド・ツー・インレス操作の s は量子化スケール係数で、 z は量子化ゼロポイントであり、 b は量子化ビット幅です。例えば、b は INT8 データタイプは 8 です。以下に示すように、クランプ $ はトランケーション動作です。

```text
clamp(x; a, c) = a, if x < a; x, if a <= x <= c; c, if x > c.  (6-2)
```

固定点数をフローティングポイント番号に戻すと、以下のように定義される非定量化と呼ばれます。

```text
x ≈ x_hat = s × (x_int - z)  (6-3)
```

x が擬似定量浮動小数点数とも呼ばれるところ。 量子化計算の丸みと分岐操作により、xはxとまったく同じではありません。それらの違いは量子化エラーと呼ばれます。

量子化の範囲は$ (q min、q max)およびtruncationの範囲(c分、c最高)であるようにして下さい。 量子化パラメータsとz$は、次のように計算されます。

```text
s = (q_max - q_min) / (c_max - c_min) = (q_max - q_min) / (2^b - 1)  (6-4)
```

```text
z = c_max - round(q_max / s) OR z = c_min - round(q_min / s)  (6-5)
```

トランジション範囲が定量化されたデータタイプで決定される場所。例えば、INT8のトランジション範囲は(-128、127)です。 定量化範囲は、特定の量子化アルゴリズムで決定されます。 上記の定義でz=0を設定することで、線形対称定量化の計算定義が生成されます。

#### 2.2.1.3 定量化の粒度 {#2213-quantization-granularity}

量子化の粒度はモデルの浮動小数点のテンソルのどの変数が全体として量られるかを定義します。 RKNN-Toolkit2は、パーレイヤ/パーチャネル/グループ3つの定量化の粒度をサポートしています。 レイヤーの量子化は、レイヤーの体重や活性化の全てのチャネルを全チャネルに定量化し、すべてのチャネルが同じ量子化パラメータを共有します。 チャネルの量子化は、各チャネルが独自の量子化パラメータを持つ各レイヤーの体重の出力チャネルをそれぞれ定量化します。 グループ量は、線形層の重みにのみ適用されます。 Per-Channel 量子化の上部に、各出力チャネルの要素はグループに分割され、各グループは独立して定量化されます。

![図2-3 層ごと、パーチャネル、グループ定量化](/assets/images/rknn-v250/sdk-guide/en/p042-figure-01.webp)

図2-3 層ごと、パーチャネル、グループ定量化

注:RKNN-Toolkit2では、グループとパーチャネルの量子化の両方が重量だけに適用され、活性化および中間値はまだ Per-Layer 量子化を使用します。 グループ定量化は、w4a16 の線形層のみ有効です。

#### 2.2.1.4 定量化アルゴリズム {#2214-quantization-algorithms}

量子化アルゴリズムは、浮動小数点のテンソルから低ビット固定ポイント表現と、特定の量子化フォーム(例:線形量子化)に基づく量子化パラメータへのマッピングを解決するためのスキームです。 実装により、定量化- 意識訓練と後処理量子化の2つのカテゴリに分類されます。 定量化-aware トレーニングの微調整モデルと定量化パラメータの訓練は、精度を向上させるために; 通常、トレーニングパイプラインと大量のトレーニングデータの深い理解が必要です。したがって、モデルのデプロイメントツールチェーンで直接使用されていません。 後処理量は通常、小さな校正データセットだけを要求します。また、どれも、コストが低いで定量化パラメータを取得できます。 RKNN- Toolkit2 は、4 つの後処理量子化アルゴリズムをサポートしています: ノーマル/KL-Divergence/MMSE および GDQ.

### 2.2.2 定量化プロセスの概要 {#222-overview-of-the-quantization-process}

RKNN-Toolkit2は、後処理量(PTQ):量子化がモデル変換と一体化され、内部量子化プロセスを介して行われます。 浮動小数点モデルは、まずツールキットにロードされ、量子化が実行され、rknn.config() を通じてエクスポートされたRKNNモデル ──▶ rknn.load_xxx() ──▶ rknn.build() ──▶ rknn.export_rknn() 。 全体量子化プロセスは:

```text
Floating-point model ──▶ rknn.config() to configure quantization parameters ──▶
rknn.load_xxx() to load the model ──▶ rknn.build(do_quantization=True, dataset=...)
to quantize and build ──▶ rknn.export_rknn() to export the RKNN model
```

量子化プロセスの重要な要素と、その構成場所:

量子化データ型: rknn.config() の quantized_dtype で設定 ; RKNN- Toolkit2 は w8a8, w4a16, w8a16 およびその他の量子化データ型 (2.2.3.1 データ型参照) をサポートしています。

量子化アルゴリズム: rknn.config()のquantized_algorithmによって構成される;4つの後training量子化アルゴリズムは支えられます:ノーマル/KL-Divergence/MMSE/GDQ (2.2.1.4の沈殿物) 量子化アルゴリズム、2.2.3.2内部量子化アルゴリズムの細部。

量子化の粒度: rknn.config()のquantized_methodによって構成される; 3つの粒度は支えられます:層(層)/チャネル(パー・チャネル)/グループ{SIZE} (グループ)。

量子化の口径測定セット: rknn.build()のデータセットパラメーターで指定され、活性化の量子化パラメータを計算する(2.2.3.3口径測定データ準備を参照)。

ハイブリッド量子化:高精度なデータ型を定量化に敏感なレイヤーに割り当て、精度の損失を緩和する(2.2.2ハイブリッド量参照)。

定量化-aware トレーニング (QAT): 訓練と微調整モデルのパラメータの間の偽物定量ノードをインサートします。 後処理量が精度要件を満たすことができないシナリオに適しています( 2.2.5 定量化-Aware Training を参照してください)。

### 2.2.3 内部量子化プロセス {#223-internal-quantization-process}

#### 2.2.3.1 データ型 {#2231-data-types}

RKNN-Toolkit2内部量子化がサポートする量子化データ型はw8a8、w4a16、w8a16、w4a8、w16a16iおよびw16a16i_dfp、w8a8のデフォルト値です。 w4/w8/w16は、重量が対応するビット幅(int4/int8/int16)に量られることを意味します、 a8/a16 は、活性化が int8/float16 に定量化されることを意味します。 量子化データ型は、次のように記述します。

w8a8 (デフォルト): 8ビット非対称定量精度の体重、8ビット非対称定量定量精度での活性化。 RK2118ではサポートしていません。

w4a16: 4ビット非対称定量精度の重み、16ビット浮動小数点精度での活性化。 RK3576/RV1126B でのみサポート

w8a16: 8ビット非対称定量精度の重み、16ビット浮動小数点精度での活性化。 RK3562 でのみサポート

w4a8:4ビット非対称定量精度の重み、8ビット非対称定量精度での活性化。 未対応の対応

w16a16i: 16ビット非対称定量精度の重み、16ビット非対称定量定量精度での活性化。 RV1103/RV1106 でのみサポート

w16a16i_dfp: 16ビット動的固定ポイント量子化精度の重み、16ビット動的固定ポイント量子化精度での活性化。 RV1103/RV1106 でのみサポート

#### 2.2.3.2 外部量子化アルゴリズム {#2232-internal-quantization-algorithms}

内部量子化は4つの量子化アルゴリズムを支えます: ノーマル/KL-Divergence/MMSE/GDQ:

ノーマル: 量子化範囲を、最大値と最小限の浮動小数点値から直接決定します。 クリップエラーは導入せず、アウトリエに敏感なもの。一般的なシナリオでは高速で適している。 量子化の範囲は次のように計算されます。

```text
q_min = min V  (6-6)
```

```text
q_max = max V  (6-7)
```

V が浮動小数点のテンソルである場所。

KL-Divergence: 浮動小数点と固定点値の分布を比較し、しきい値を調整し、KL の分岐を最小限にすることで量子化範囲を決定します。 ユニフォームのデータ分布に適し、数少ないアウトイヤーの影響を緩和します。通常よりも若干遅くなります。

```text
argmin_(q_min,q_max) H(Ψ(V), Ψ(V_int))  (6-8)
```

H(⋅,⋅)はKLの分岐である、Ψ(⋅)は、データを分離した分布にマッピングする機能であり、V intは定量化された固定ポイントテンソルです。

MMSE: 浮動小数点値と浮動小数点値の平均角誤差を最小限に抑え、定量化範囲を決定します。 精度が向上するが、計算が要求される。それは遅く、メモリのオーバーヘッドが高まっている。 KL-Divergence と比較して、それはしばしば、より優れた慣性シナリオで実行します。

```text
argmin_(q_min,q_max) ||V - V_hat(q_min,q_max)||_F²  (6-9)
```

V(q min、q max)はVの定量式定量式定量化型であり、 ⋅ ・・・ フロブニウス・ノルムです。

GDQ: quantized_dtypeがw4a16またはw8a16の場合にのみ有効です。 w4a16とw8a16の体重量定量精度を効果的に改善できます。 推奨量子化データセットサイズは200以上の画像です。 GDQ アルゴリズムの詳細については、<03_RKNN2_Toolkit_python_API_Reference_V2.5.0>マニュアルを参照してください。

最初にノーマルアルゴリズムを使用することをお勧めします。定量化精度の問題が発生した場合は、KL-Divergence、MMSE、GDQをお試しください。 w4a16 / w8a16 の定量化のために、まず GDQ アルゴリズムを試してください。

#### 2.2.3.3 取引データ処理 {#2233-calibration-data-preparation}

内部量子化プロセスでは、校正データセットを使用して、活性化の量子化範囲を計算します。 モデルの実際のアプリケーションシナリオの異なるデータ分布をカバーする必要があります。例えば、分類モデルのキャリブレーションデータセットは、実際のシナリオから異なるカテゴリの画像を含む必要があります。 20〜200画像の校正データセットは、量子化アルゴリズムの実行時間に応じて調整可能です。GDQ定量化アルゴリズムを使用する場合、200以上の画像の校正データセットをお勧めします。 他の量子化アルゴリズムでは、校正データセットのサイズがランタイムを増加させるが、必ずしも精度が向上しない。

内部量子化校正データは、テキストファイルフォーマットをサポートしています。校正画像(jpgまたはpng)のパスを.txtファイル、行ごとの1つのパスに書きます。

```text
a.jpg
b.jpg
```

複数の入力の場合、各入力のファイルをスペースで区切る:

```text
a0.jpg a1.jpg
b0.jpg b1.jpg
```

#### 2.2.3.4 コンセント {#2234-concrete-example}

例1:ResNet50内部の量子化プロセス例:

```text
from rknn.api import RKNN

model_path = "resnet50-v2-7.onnx" ## Floating-point ONNX model exported in advance
output_path = 'resnet50-v2-7.rknn'
DATASET_PATH = '../../../datasets/imagenet/ILSVRC2012_img_val_samples/dataset_20.txt'

# Create RKNN object
rknn = RKNN(verbose=False)

# Pre-process config
print('--> Config model')
rknn.config(mean_values=[[255*0.485, 255*0.456, 255*0.406]],
           std_values=[[255*0.229, 255*0.224, 255*0.225]],
           target_platform="rk3588",
           quantized_dtype='w8a8', ## "w4a16", "w8a16" etc. are optional (subject to actual platform support)
           quantized_algorithm='normal', ## "MMSE", "KL-Divergence", "GDQ" are optional
           quantized_method='channel',)
print('done')

# Load model
print('--> Loading model')
ret = rknn.load_onnx(model=model_path, inputs=['data'], input_size_list=[[1, 3,
224, 224]])

if ret != 0:
    print('Load model failed!')
    exit(ret)
print('done')

# Build model
print('--> Building model')
ret = rknn.build(do_quantization=True, dataset=DATASET_PATH)
if ret != 0:
    print('Build model failed!')
    exit(ret)
print('done')

# Export rknn model
print('--> Export rknn model')
ret = rknn.export_rknn(output_path)
if ret != 0:
    print('Export rknn model failed!')
    exit(ret)
print('done')
```

### 2.2.4 ハイブリッド定量化 {#224-hybrid-quantization}

ハイブリッド量子化は、モデルの異なるレイヤーに異なる量子化データタイプを適用し、高精度なデータタイプを使用して、量子化に適したレイヤーを表現し、モデル量子化による精度損失を緩和します。 しかし、ハイブリッドクオンタイズは追加のオーバーヘッドを導入し、各レイヤーの量子化データ型を決定するためにユーザーが必要とする。

#### 2.2.4.1 ハイブリッド量子化の使用法 {#2241-usage-of-hybrid-quantization}

パフォーマンスと精度のより良いバランスを実現するために、RKNN-Toolkit2 はハイブリッド量子化機能を提供します。ユーザーは、精度分析の出力結果に基づいて各レイヤーを量子化するかどうかを手動で指定できます。

現在、ハイブリッド量子化機能は次の使用法をサポートしています。

1. 指定されたクオンタイズレイヤーを非定量化レイヤーに変更します。例えば、FLOAT16で計算します。(NPUの非定量化された計算出力が下がっているため、推論速度は多少減少します。)

2. 各レイヤーの量子化パラメータも変更できます。(定量化パラメータの変更は推奨されません)

#### 2.2.4.2 ハイブリッド量子化の処理 {#2242-process-of-hybrid-quantization-usage}

ハイブリッド量子化機能を使用する場合、4 つの特定の手順が必要になります。

1. 元のモデルをロードし、量子化設定ファイル、一時モデルファイル、データファイルを生成します。 特定のインターフェイス呼び出しプロセスは次の通りです。

![図2-4 ハイブリッド定量化ステップ1](/assets/images/rknn-v250/sdk-guide/en/p047-figure-01.webp)

図2-4 ハイブリッド定量化ステップ1

1. 最初のステップで生成されたクオンタイズ設定ファイルを変更します。

最初に hybrid_quantization_step1 インターフェイスを呼び出した後、設定ファイル {model_name}.quantization.cfg は現在のディレクトリで生成されます。 設定ファイルの形式は次のとおりです。

```text
custom_quantize_layers:
  Conv__350:0: float16
  Conv__358:0: float16
  ....
quantize_parameters:
  ....
  FeatureExtractor/MobilenetV2/Conv/Relu6:0:
    qtype: asymmetric_quantized
    qmethod: layer
    dtype: int8
    min:
    - 0.0
    max:
    - 6.0
    scale:
    - 0.023529411764705882
    zero_point:
    - -128
  ....
```

「custom_quantize_layers」セクションでは、ユーザーはクオンタイズタイプに続くテンソルの名前を指定することでカスタムクオンタイズレイヤーを追加できます。 対応するレイヤーの動作タイプを指定したタイプに変更します。 現在、利用可能な量子化データ型は「float16」です。

モデルは、各テンソルの量子化パラメータを「quantize_parameters」セクションに格納します。 各テンソルの定量化パラメータは「tensor_name:quantization_properties_and_parameters」の形式で表示されます。 "min" と "max" は、量子化範囲の最小値と最大値を表します。 ユーザーは、精度分析の出力結果を参照したり、Netronを使用して、対応する出力のテンソル名を表示する仮モデルファイル{model_name}.modelを開くことができます。

1. RKNNモデルを生成します。 特定のインターフェイス呼び出しプロセスは次の通りです。

![図2-5 ハイブリッド定量化ステップ3](/assets/images/rknn-v250/sdk-guide/en/p049-figure-01.webp)

図2-5 ハイブリッド定量化ステップ3

1. 3番目のステップで生成されたRKNNモデルを使用して、推論を実行します。

注: RKNN-Toolkit2プロジェクトでは、「例/関数/hybrid_quant」ディレクトリの下に、ハイブリッド定量化の例があります。 ユーザーは、この例を参考にしてハイブリッド定量化を実行することができます。

#### 2.2.4.3 自動油圧式定量測定 {#2243-automatic-hybrid-quantization}

ハイブリッド定量化を使いやすくし、モデルオーバーフローの問題の解決のために、RKNN-Toolkit2は自動ハイブリッド定量化機能を提供します。 auto_hybridインターフェイスを通して、ユーザーはモデルの量子化の間にEuclideanの間隔およびcosineの間隔のしきい値に基づいて雑種の定量化モデルを自動的に調節できます;モデルは非量子化されるとき、それはfp16の流出が起こるか層によって層を点検し、流出する層をint16計算に変えます。

現在、自動ハイブリッド定量化機能では、以下の用途に対応しております。

1. 型番化中、ハイブリッド型定量化モデルは、Euclidean距離とコサイン距離の境界に基づいて自動的に調整されます。 現在、int8 数量化から fp16 までの自動調整のみ対応しています。

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt', auto_hybrid=True)
```

設定インターフェースのauto_hybrid_cos_threshとauto_hybrid_euc_threshを経由して、コサイン距離とEuclidean距離の境界を設定できます。 コスイン距離のしきい値が0.98にデフォルトで、Euclidean距離のしきい値はデフォルトでは有効ではありません。 つまり、デフォルトでは、コサイン距離の精度が指定されたしきい値の下にある演算子のみがfp16に変換され、その場合、Euclidean距離のしきい値が効果がない。 ユークリッド距離のしきい値が有効になっている場合、コサイン距離がコサイン距離のしきい値の下にあるオペレータや、ユークリッド距離がユークリッド距離のしきい値の上にあります。 fp16 に変換されます。

1. モデルは非定量化されている場合、fp16 のオーバーフローが発生したか、オーバーフローレイヤーを int16 計算に変換するか、レイヤーでチェックします。 この場合、各レイヤーの数値範囲を計算するためにデータセットが提供されなければなりません

```text
ret = rknn.build(do_quantization=False, dataset='./dataset.txt', auto_hybrid=True)
```

各レイヤーの最大値と最小値が、指定した入力に基づいて計算されます。 fp16 の上限または下限を超えた場合、対応するレイヤーの演算子は int16 に変換されます。

### 2.2.5 定量化-アウェアトレーニング(QAT) {#225-quantization-aware-training-qat}

#### 2.2.5.1 qatへの導入 {#2251-introduction-to-qat}

定量化・アウェアトレーニング(QAT)は、低ビット量化における精度損失の問題に対処するための訓練方法です。 低ビットの量子化は、フローティングポイント番号から固定ポイント数のインカーズ精度損失まで値範囲を変換することで、精度の損失を得ることができます。 QATトレーニング中に、定量化エラーはトレーニングロス機能に組み込まれており、定量化パラメータでモデルのトレーニングを可能にします。

RKNN-Toolkit2 が提供する Post Training Quantization (PTQ) と比較すると、これら 2 つの量子化方法の特徴は次のとおりです。

| 定量化方法 | オリジナルフレームワークに基づく二次研修 | データセット | 体重パラメータを調整する | 損失機能 | パフォーマンス |
| --- | --- | --- | --- | --- | --- |
| トレーニング量(PTQ)の投稿 | いいえ | 未定のデータ量が少ない | いいえ | イルレフタン | 最適 |
| 定量化- ウェアトレーニング(QAT) | はい | 完全な訓練データセット | はい | トレーニングロス機能には定量損失が含まれています。 | QATをサポートしていない演算子がある場合、PTQよりも若干弱くなります。 |

#### 2.2.5.2 QAT プル {#2252-qat-principle}

QAT トレーニング中、すべての重みが保存され、計算が浮動小数点形式で実行されます。これにより、バックプロパゲーションが適切に機能し、モデルを効果的にトレーニングできることが保証されます。浮動小数点モデルのトレーニングとは異なり、QAT はモデル内の量子化可能な位置に FakeQuantize モジュールを挿入して、浮動小数点数から固定小数点数に変換する際の精度の損失をシミュレートします。これにより、損失関数が量子化を認識して最適化できるようになり、モデルが固定小数点モデルに変換されるときに正確な推論結果が保証されます。

QAT トレーニングは広く使用されており、主流の推論フレームワークによってサポートされています。詳しい使用手順については、以下のリンクを参照してください。

ピトーチ - https://pytorch.org/blog/quantization-in-practice/#quantization-aware-training-qat

パドル - https://paddleslim.readthedocs.io/zh-cn/develop/api_cn/dygraph/quanter/qat.html

テンソルフロー - https://www.tensorflow.org/model_optimization/guide/quantization/training

#### 2.2.5.3 QAT の使用法のガイドライン {#2253-qat-usage-guidelines}

QATは追加のトレーニングコードが必要で、オープンソースのリポジトリのコードはQAT機能と競合する可能性があるため、以下の条件が満たしたときにモデルの定量化のためのQATトレーニングを使用することを検討することをお勧めします。

1. 定量化精度のトラブルシューティングを第5.1章で記述して実行し、RKNNのPTQ機能が精度要件を満たしていないことを確認します。

2. RKNNのハイブリッド定量化機能が精度と性能要件を満たしていないことを確認するために、第2章2.4で説明されているようにハイブリッド量定量化を試してみてください。

#### 2.2.5.4 qat の要求の試験および構成の指示 {#2254-qat-implementation-example-and-configuration-instructions}

以下は、さまざまなフレームワークの QAT 機能に関するドキュメントです。実際の使用方法については公式ドキュメントを参照してください。

PyTorch: https://pytorch.org/docs/stable/quantization.html (PyTorch は複数の定量インターフェイスを持っています。 RKNN は、FX インターフェイスから生成された定量化されたモデル、特に prepare_qat_fx インターフェイスおよび関連するインタフェースをサポートしています。)

パドル: https://www.paddlepaddle.org.cn/tutorials/projectdetail/3949129#anchor-14

テンソルフロー: https://www.tensorflow.org/model_optimization/guide/quantization/training

PyTorch を例として、QAT の実装プロセスといくつかの重要な考慮事項を示します。

```text
# for 1.10 <= torch <= 1.13
import torch
class M(torch.nn.Module):
    def __init__(self):
        super().__init__()
        self.conv = torch.nn.Conv(3, 8, 3, 1)

    def forward(self, x):
        x = self.conv(x)
        return x

# initialize a floating point model
float_model = M().train()

from torch.quantization import quantize_fx, QConfig, FakeQuantize, MovingAverageMinMaxObserver, MovingAveragePerChannelMinMaxObserver

qconfig = QConfig(activation=FakeQuantize.with_args(observer=
        MovingAverageMinMaxObserver,
        quant_min=0,
        quant_max=255,
        reduce_range=False), # reudece_range -> the default is True

 weight=FakeQuantize.with_args(observer=
      MovingAveragePerChannelMinMaxObserver,
      quant_min=-128,
      quant_max=127,
      dtype=torch.qint8,
      qscheme=torch.per_channel_affine,
      #qscheme->the default is torch.per_channel_symmetric
      reduce_range=False))
qconfig_dict = {"": qconfig}
model_qat = quantize_fx.prepare_qat_fx(float_model, qconfig_dict)

# define the training loop for quantization aware training
def train_loop(model, train_data):
    model.train()
for image, target in data_loader:
    ...
# Run training
train_loop(model_qat, train_loop)

model_qat = quantize_fx.convert_fx(model_qat)
```

上記のコード フローでは、RKNN ハードウェアの qconfig 設定に加えられた調整を除き、他のすべての操作は公式コードで提供されているガイダンスに従って実装されています。 qconfig には主に 2 つの変更があります。

アクティベーション・クオンタイズの設定は、reduce_rangeを偽物と指定します。 reduce_range が偽物の場合、有効な量子化範囲は -128 から 127 です。 reduce_rangeが真の場合、有効な量子化範囲は-64から63までで、より悪い量子化性能になります。 RKNN ハードウェアは、reduce_range を False としてサポートします。

重み量子化の設定は、torch.per_channel_affine として qscheme を指定します。 デフォルトtorch.per_channel_symmetricは、zero_pointを0で固定するのを制限しますが、RKNNハードウェアは非ゼロzero_pointをサポートしています。 そのため、torch.per_channel_affineが選ばれています。

#### 2.2.5.5 支援されたオペレーターが QAT で {#2255-supported-operators-in-qat}

たとえば、QATプロセス、Convとリニア演算子で重量パラメータを量るのは、QATルールに従って最初に定量化されます。その後、他の演算子が検討されます。通常の量子化規則を満たした場合、それらは定期的な量子化で定量化されます。オペレータがQATと通常の量子化規則を満たしていない場合は、FP32計算ルールを維持します。

フレームワークが異なれば、サポートのレベルも異なります。ユーザーは、次のリンクを参照して、使用しているフレームワークとバージョンに基づいてサポートされる量子化演算子の詳細情報を確認できます。

ピトーチ: https://github.com/pytorch/pytorch/blob/main/torch/ao/quantization/quantization_mappings.py

パドル: https://github.com/PaddlePaddle/Paddle/blob/86df789a567f1285101c57b6e3ada4b952c58f48/pyt hon/paddle/quantization/config.py

テノールフロー:https://www.tensorflow.org/model_optimization/api_docs/python/tfmot/quantization/keras/Quantiz eConfig

#### 2.2.5.6 QATモデルのフロアティング・ポイント・オペレータのハンドリング {#2256-handling-of-floating-point-operators-in-qat-model}

QATモデルでは、オペレータが定量化できないとき、フローティングポイント計算が使用されます。 そのような演算子がRKNNモデルに変換されると、考慮すべき2つのシナリオがあります。

1. 定量化可能な演算子で先行して続行します。

![図2-6 QAT OPは、定量化可能な演算子で優先され、続いている](/assets/images/rknn-v250/sdk-guide/en/p054-figure-01.webp)

図2-6 QAT OPは、定量化可能な演算子で優先され、続いている

上記図の左に示すように、元のモデルのゲル演算子はフローティングポイント演算子であり、それが量子化された演算子である前後のコンブ演算子です。 RKNN- Toolkit2 がモデルをロードすると、2 つの定量化された演算子間でフローティングポイント演算子を数値化した演算子に変換し、推論性能を改善します。この操作は精度に影響を与えません。 RKNNモデルへの変換後、上記図の右側に構造が示されています。

1. 未確認の演算子は、前後に存在します。

![図2-7 QAT OP は、非定量演算子で優先して、従った](/assets/images/rknn-v250/sdk-guide/en/p055-figure-01.webp)

図2-7 QAT OP は、非定量演算子で優先して、従った

上記図の左に示すように、元のモデルのゲルとソフトマックス演算子はフローティングポイント演算子であり、それらが量子化された演算子の前後にコンブ演算子です。 RKNN-Toolkit2 がモデルをロードすると、ゲル化とソフトマックスの定量化パラメータが欠落しているため、ゲル化とソフトマックスはフローティングポイントタイプに残ります。 RKNNモデルへの変換後、上記の図の右側に構造が示されています。RKNNモデルは、ゲル化前の解体演算子と軟化後の定量化演算子をインサートし、これらは定量化および解体演算子をインサートし、すべての追加の時間消費を紹介します。

#### 2.2.5.7 バット・エクスペリエンスの臨時 {#2257-summary-of-qat-experience}

1. QAT の設定

異なるハードウェアの特性に応じて、QATのトレーニングは、より良い結果を得るために設定調整を必要とすることが多いです。 RKNPU では、2.2.5.4 QAT 実装例と構成手順のコード指示を参照して qconfig パラメータを設定することをお勧めします。

1. モデルに保存された定量化パラメータは二次調整が必要

sigmoidを例に挙げます。モデルのsigmoid演算子によって記録される量子化パラメータは、実際に不妊中に使用されていない可能性があります。 公式コード(https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/quantized/cpu/qsigmoid.cpp),では、シグマイドの量子化パラメータは、推論中に調整され、0と最大1に設定します。

このような演算子では、RKNN-Toolkit2 は QAT モデルを変換する際にモデル変換段階の量子化パラメータを調整し、本来の PyTorch 推論結果に近い推論結果を作る。

{% endraw %}
