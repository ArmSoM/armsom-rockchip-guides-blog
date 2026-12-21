---
title: RKNN2 SDK V2.5.0・FAQ・エラー処理・参考文献
description: RKNN2 SDK V2.5.0・FAQ・エラー処理・参照・完全開発ガイドシリーズ
excerpt: よくある質問、エラー処理、参照
translation_key: rknn-v250-sdk-guide-faq
slug: rknn-v250-sdk-guide-faq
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

RKNN2 SDK V2.5.0・22/22**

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

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

**FAQ、エラー処理、参照**

{% raw %}

## 5.4 よくある質問とエラー処理 {#54-faqs-and-error-handling}

### 5.4.1 NPU SDK環境問題 {#541-npu-sdk-environment-problem}

バージョンの互換性

NPUカーネルドライバとランタイム

NPUカーネルドライバをバージョン 0.9.2以降にアップグレードすることをお勧めします。 問題が発生した場合は、NPUカーネルの最新バージョンに最初に更新します。

RKNN-Toolkit2 と Runtime 版がエクスポートしたモデル間の互換性の関係は、以下の表に示されています。

RKNNモデルとランタイムバージョンの表5-6対応

| RKNNモデルバージョン | ランタイムバージョン |
| --- | --- |
| 1.2.0 | &gt;=1.2.0 および &lt;=1.5.0 |
| 1.3.0 | &gt;=1.3.0 および &lt;=1.5.0 |
| 1.4.0 | &gt;=1.4.0 および &lt;=1.5.0 |
| 1.5.0 | 1.5.0 |
| 1.5.2 | &gt;=1.5.2 |
| 1.6.0 | &gt;=1.5.2 |
| 2.0.0 | &gt;=2.0.0 |
| 2.1.0 | &gt;=2.0.0 |

NPU カーネルドライバーを更新する方法

NPUドライバを更新するために、完全なファームウェアをアップグレードすることをお勧めします。 対応するファームウェアはベンダーが提供できます。

ボード上のDocker環境でNPUを使用する

ボード上のDockerでアプリケーションを展開する場合、NPUリソースを使用する場合は、コンテナを起動する際にNPU関連のリソースをマッピングする必要があります。 参照コマンドは以下の通りです。

```text
docker run -t -i --privileged -v /dev/dri/renderD129:/dev/dri/renderD129 -v /proc/device-
tree/compatible:/proc/device-tree/compatible -v /usr/lib/librknnrt.so:/usr/lib/librknnrt.so ai_application:v1.0.0
/bin/bash
```

以下に示すパラメータに注意を払ってください。 - /dev/dri/renderD129: RK3588 NPUデバイスノード。 このノードで実行時に NPU を有効にします。 - /proc/device-tree/compatible: このファイルは SOC モデルを記録します。 RKNN-Toolkit Lite2などのコンポーネントは、現在のSOC情報を取得するには、このファイルに依存しています。 - /usr/lib/librknnrt.so:ランタイムライブラリが保存される場所。 RKNN-Toolkit Lite2とRKNPU2 C APIは、このファイルをNPUリソースを使用するように頼っています。 - ai_application:v1.0.0:コンテナが起動する画像名とバージョン。

### 5.4.2 RKNN-Toolkit2インストールの問題 {#542-rknn-toolkit2-installation-issue}

RKNN-Toolkit2の依存性制約は厳格で、インストールが失敗する

依存ライブラリがインストールされているが、一部のライブラリのバージョンが要件に一致しない場合は、インストールコマンドの後に「no-deps」パラメータを追加して、Pythonライブラリをインストールしたときに環境チェックをスキップできます。 たとえば:

```text
pip install rknn-toolkit2*.whl --no-deps
```

PyTorch 依存症ノート

RKNN-Toolkit2のPyTorchモデルロード機能はPyTorchに依存します。 浮動小数点モデルと定量モデル(QAT、PTQ定量モデルを含む)にPyTorchモデルを分割します。

PyTorch 1.6.0 でエクスポートされたモデルでは、RKNN-Toolkit2 がロード障害を避けるために、PyTorch バージョンを下げることが推奨されます。

定量化モデル(QAT、PTQ)では、PyTorch 1.10~1.13.1 を使用してモデルをエクスポートし、RKNN-Toolkit2 が1.10~1.13.1 に依存する PyTorch バージョンをアップグレードすることを推奨しています。

また、PyTorchモデルをロードする際には、PyTorchバージョンが元のモデルをエクスポートするのに使用されていたのは、RKNN-Toolkit2が依存するPyTorchバージョンとなるべく一貫性のあるものであることを推奨しています。

推奨PyTorchバージョンは1.6.0、1.0.1、1.01、1.13.1です。

テンソルフロー依存症ノート

RKNN-Toolkit2のTensorFlowモデルロード機能はTensorFlowに依存します。 TensorFlow 版と互換性が悪いため、他のバージョンでは RKNN-Toolkit2 モデルの読み込みエラーが発生する可能性があります。 そのため、TensorFlowモデルをロードする際には、TensorFlowバージョンが元のモデルをエクスポートするのに使用されることを推奨します。RKNN-Toolkit2はTensorFlowバージョンと一致しています。

テンソルフローバージョンによる問題は通常、"rknn.load_tensorflow()"ステージに反映され、エラーメッセージは依存するテンソルフローパスにポイントされます。

推奨TensorFlowバージョンは2.6.2または2.8.0です。

RKNN-Toolkit2インストールパッケージネーミングルール バージョンのリリースアーティファクトを取る

1.5.2 たとえば、RKNN-Toolkit2 ホイールパッケージの命名規則は次の通りです。

```text
rknn_toolkit2-1.5.2+b642f30c-cp38-cp38-linux_x86_64.whl
```

rknn_toolkit2: ツール名。

1.5.2: バージョン番号。

b642f30c: コミット ID。

cp&lt;xx&gt;-cp&lt;xx&gt;: 該当するPythonのバージョン、例えば、cp38-cp38は、該当するPythonバージョンが3.8であることを意味します。

linux_x86_64:システムタイプとCPUアーキテクチャ。

お使いのオペレーティングシステム、CPUアーキテクチャ、およびPythonバージョンに応じて対応するパッケージをインストールしてください。それ以外の場合はインストールが失敗します。

RKNN-Toolkit2のARM Linuxバージョンがあります

RKNN-Toolkit2 は ARM Linux 版 を 持たずに ARM に インストールされていない。 ARM Linux でインフェレンスするために Python インターフェイスを使用する必要がある場合は、ARM Linux 上で Python にインフェレンスを実行できる RKNN-Toolkit-lite2 をインストールできます。

bfloat16 依存ライブラリはインストールできません

以下のようにbfloat16依存ライブラリをインストールする際にエラーが発生します。

![図5-19 bfloat16依存ライブラリのインストール失敗ログ](/assets/images/rknn-v250/sdk-guide/en/p185-figure-01.webp)

図5-19 bfloat16依存ライブラリのインストール失敗ログ

Alibaba ソースに pip ソースを変更したり、 RKNN-Toolkit2 をバージョンアップしたり
1.5.0以降(バージョン1.5.0以降は依存性を解除)
bfloat16 ライブラリ

### 5.4.3 モデル変換パラメータの説明 {#543-model-conversion-parameters-description}

主にモデル変換ステージでよく使われるパラメータの使用方法をカバーします。

モデルで決定される変数

モデル変換中に、 rknn.config() と rknn.build() インターフェイスはモデル変換結果に影響します。

rknn.load_onnx() および rknn.load_tensorflow() で指定された入力と出力ノードは、モデル変換結果に影響を及ぼします。

rknn.load_pytorch() および rknn.load_tensorflow() で指定された入力サイズはモデル変換結果に影響します。

モデル変換の次の基本ステップを参照できます。

1. 定量化データを用意し、dataset.txtファイルを提供します。

2. rknn.config() インターフェイスで、RK3566、RV1106 など、モデルで使用するために NPU プラットフォームを決定し、target_platform パラメータを埋めます。

3. 入力が3チャンネルの画像で、量子化データはイメージ形式(jpg、pngなど)の場合、モデル入力がRGBかBGRであるか確認して、 rknn.config() インターフェイスの quant_img_RGB2BGR パラメータの値を決定する必要があります。

4. rknn.config インターフェイスの mean_values と std_values パラメータの値を決定するためにモデルのトレーニング中に使用される正規化パラメータを確認します。

5. モデルの入力サイズを確認し、 rknn.load_pytorch() インターフェイスの input_size_list パラメーターなど、ロードインターフェイスの対応するパラメータに記入します。

6. rknn.config() インターフェイスの quantized_dtype パラメータの値を決定するために、モデルの量子化ビットの数を確認します。 モデルは定量化されていないか、既に量子化されたモデルがロードされると、このステップは無視できます。

7. rknn.config() インターフェイスで quantized_algorithm パラメータの値を決定するために、モデルの量子化に使用する量子化アルゴリズムを確認します。 モデルは定量化されていないか、既に量子化されたモデルがロードされると、このステップは無視できます。

8. rknn.build() インターフェイスの do_quantization パラメータの値を決定するために、モデルが定量化されるべきかどうかを確認します。 モデルを定量化するために、 rknn.build() インターフェイスの dataset パラメータも入力して、量子化の校正データを指定する必要があります。

.9. RKNNモデルのクロスプラットフォーム対応**

rknn.config()のtarget_platformで設定されたプラットフォームパラメータの場合、互換性関係は次の通りです。

RK3566 および RK3568 プラットフォームで使用されているモデルは、それぞれ互いと互換性があります。

RK3588 および RK3588S プラットフォームで使用されているモデルは、それぞれ互いと互換性があります。

RV1103 および RV1106 プラットフォームで使用されているモデルは、それぞれ互いと互換性があります。

10 . 量子化校正データの形式と要件**

量子化校正データの形式には2つのオプションがあります。 一つは、RKNN-Toolkit2がOpenCVインターフェイスを介して読み込む画像フォーマット(jpg、png)です。もう1つはnpy形式で、RKNN-Toolkit2はnumpyインタフェースを介して読み込まれています。

非RGB/BGR画像入力のモデルでは、数値化データをnumpyのnpy形式で提供することをお勧めします。

11 . マルチ入力モデルのdataset.txtファイルへの記入方法**

定量化には、定量化データのパスを指定するには、dataset.txtファイルが必要です。 ルールは、モデルに複数の入力がある場合、複数の入力が同じ行に書かれ、スペースで区切られていることを指します。

例えば、量子化データ2セットを使用して単一入力モデルの場合:

```text
sampleA.npy
sampleB.npy
```

3つの入力を持つモデルでは、以下の2つの量子化データが埋め込まれています。

```text
sampleA_in0.npy sampleA_in1.npy sampleA_in2.npy
sampleB_in0.npy sampleB_in1.npy sampleB_in2.npy
```

12 . rknn.config()**のquant_img_RGB2BGRパラメータを確認してください。

数値化データとして画像(jpg,png)を使用する場合は、quant_img_RGB2BGRパラメータの設定を検討する必要があります。

RGB の画像でモデルを訓練する場合は、quant_img_RGB2BGR パラメータを False に設定するか、unset を離れます。 と、PythonのインフェレンスインターフェイスやRKNPU2 C API とのインフェレンスを実行すると、RGB イメージを入力します。

BGR画像でモデルを訓練する場合は、quant_img_RGB2BGRパラメータを真にセットします。 しかし、PythonのインフェレンスインターフェースやRKNPU2 C API とのインフェレンスを実行するとき、BGR イメージ(quant_img_RGB2BGR)を入力するだけで、量子化キャリブレーションセットから読み込まれる画像にのみ影響します。

量子化データがnumpyのnpy形式の場合、使用中の混乱を避けるためにquant_img_RGB2BGRパラメーターを使用しないことが推奨されます。

**13. 平均値、std、quant_img_RGB2BGRの計算順序 rknn.config()**

quant_img_RGB2BGRは、量子化中にキャリブレーションセット画像を読み込み、他のステップに影響を与えないときにチャネル変換が実行されるかどうかだけを制御します。RKNN-Toolkit2の推論インターフェイスとRKNPU2 C APIは、最初の平均サブトラクションを実行し、任意のチャンネル変換操作なしで、入力データの標準的な偏差(std)分のみを実行します。

**14. rknn.config() で mean_values と std_values を設定し、非3チャンネル入力または複数の入力がある場合**

mean_valuesとstd_valuesの設定形式は同じです。 たとえば、mean_values を 取ります。

入力に示すように、mean_values の値は [[channel_1、channel_2、channel_3、channel_4、...、channel_n] です。

複数の入力がある場合、mean_values の値は [[channel_1、channel_2、channel_3、channel_4、...、channel_n]、 [channel_1、channel_2、channel_3、channel_4、...、channel_n]、

15. . 量子化パラメータ補正アルゴリズムと量子化画像の数の選択**

RKNN-Toolkit2の量子化アルゴリズム(rknn.config()のquantized_algorithm)は、パラメータ補正、すなわち通常、mmse、kl_divergenceの3つのアルゴリズムを提供し、デフォルトで通常使用されます。 通常は、従来の量子化パラメータ補正アルゴリズムです。 mmseは、中間層の計算結果に反して、より高い推論精度を得るために一定の範囲内の体重値をクリップします。 mmse を使用することは、必ずしも量子化精度を向上させるものではありませんが、通常の方法と比較して、量子化はより多くのメモリを占め、より長いモデル変換時間がかかります。 kl_divergence 量子化アルゴリズムは、通常よりも幾分時間がかかり、 mmse よりもはるかに少ない、いくつかのシナリオで良好な改善を達成することができます(機能分布が不均一である場合)。

最初に通常のアルゴリズムを使用することをお勧めします。量子化の結果がうまくいかない場合、mmse または kl_divergence アルゴリズムを試してください。

通常のアルゴリズムやkl_divergenceアルゴリズムを使用する場合は、量子化に20-200セットのデータが推奨されます。 mmse を使用する場合は、20-50 組のデータをお勧めします。

16 . 定量化と非定量モデル間の入出力における差異**

一般的なRKNPU2 C APIを呼び出すとき(pass_throughやzero_copyを使用せずにC APIを呼び出す)、入力データのデータ型(uint8データ、フロートデータなど)は、モデルが定量化されているかどうかで何もしない。 出力データのデータタイプは、フロート32形式に自動的に処理するか、または出力ノードと同じデータ型がデータ型の場合、モデルの推論結果を直接出力することを選択できます。 Python のインフェレンスインターフェイスを使用して若干異なります。 特定の関係は次の通りです:

表5-7 Pythonインフェレンスインターフェースと一般的なC APIインターフェイスの違い

| 後モデルの量化 | Python の推論 (rknn.inference())) | C API の推論 (rknn.run())) (pass_through、zero_copy ノン) |
| --- | --- | --- |
| 入力タイプが制限されているかどうか | 制限なし rknn.inference() の入力は、データ型属性自体を運ぶnumpy配列であり、入力は RKNN モデルが必要とするデータ形式に自動的に変換されます。 | 制限なし rknn_inputsのrknn_tensor_typeパラメータは、実際の入力に応じてRKNN_TENSOR_FLOAT32、RKNN_TENSOR_FLOAT16、RKNN_TENSOR_INT8、RKNN_TENSOR_UIN8、RKNN_TENSOR_INT16に設定することができます。 設定すると、入力はRKNNモデルで必要なデータ形式に自動的に変換されます。 |
| 出力タイプが変化するかどうか | 変更なし モデルは、量子化されているかどうかに関係なく、Pythonの rknn.inference() インターフェイスはフロート出力を常に返します。 それ以外のデータタイプを選択することはできません。 | 変更しました。 RKNPU2 C API の rknn 出力の attr を使うと、want_float=1 はフロート出力を得られるように設定できます。 量子化後、want_float=0 を設定できます。この場合、最後のノードの生出力データが出力されると、例えば i8 で量子化した際に int8 のデータが出力されます。 |
| 入力形式が変更されるかどうか(NCHW、NHWC) | 変更なし モデルは、量子化されているかどうかに関係なく、 rknn.inference() インターフェイスの data_format パラメータは、必要に応じてnchw または nhwc に設定できます。 | 変更なし 機種が定量化されているかどうかに関わらず、 rknn 入力構造のrknn_tensor_formatパラメータは必要に応じてNCHWまたはNHWCに設定できます。 |

オンライン事前コンパイルモードはありますか?

RKNN-Toolkit2はオフラインのコンパイル済みモデルをエクスポートするだけをサポートし、オンライン事前コンパイル済みモデル(RKNN-Toolkit1)でサポートされているので、オフラインのコンパイルとオンラインコンパイル前のモード間の選択肢はありません。

RKNN-ToolkitがRK3566プラットフォーム上で変換するRKNNモデルを使用できます

いいえ。

RKNN-Toolkit で変換された RKNN モデルは、次のようなプラットフォームに該当します。 RK1806 / RK1808 / RK3399Pro / RV1109 / RV1126 ; ; RK3566 RKNN-Toolkit2 で変換された RKNN モデルが必要です。 RKNN-Toolkit2 で変換された RKNN モデルは、次のようなプラットフォームに使用できます。 RK3566 / RK3568 / RK3588 / RK3588S / RV1103 / RV1106 / RK3562 / RK3576 / RV1126B.

RKNN-Toolkitツールの使用に関する手順については、以下のプロジェクトを参照してください。

https://github.com/airockchip/rknn-toolkit

RKNN-Toolkit2 ツールの使用に関する手順については、以下のプロジェクトを参照してください。

https://github.com/airockchip/rknn-toolkit2

### 5.4.4 ディープラーニングフレームワークFAQ {#544-deep-learning-framework-faqs}

#### 5.4.4.1 RKNN-TOOLKIT2がサポートするフレームワークとコレスポンディングの倍率を調べる {#5441-deep-learning-frameworks-and-corresponding-versions-supported-by-rknn-toolkit2}

章2.1を参照してください。

#### 5.4.4.2 OP のサポートリスト(コーチのフレームワーク) {#5442-op-support-list-for-each-framework}

RKNN-Toolkit2は異なるフレームワークの異なるサポートレベルを持っています。 詳細は、以下のリンクのRKNNToolkit2_OP_Supportドキュメントを参照してください。

https://github.com/airockchip/rknn-toolkit2/blob/master/doc/

#### ONNXモデルの動作に関する5.4.4.3 FAQS {#5443-faqs-about-onnx-model-conversion}

モデルのロード時に「解析エラー メッセージ」が表示される

たとえば、examples/onnx/resnet50v2 モデルの変換は失敗し、次のようなプロンプトが表示されます。

```text
E load_onnx: Catch exception when loading onnx model: /rknn_resnet_demo/resnet50v2.onnx!

E lod_onnx: Traceback (most recent call last):

E load_onnx: File "rknn/api/rknn_base.py", line 1094, in rknn.api.rknn_base.RKNNBase.load_onnx

E load_onnx: File "/usr/local/lib/python3.6/dist-packages/onnx/__init__.py", line 115, in load_model

……

E load_onnx: google.protobuf.message.DecoderError: Error parsing message
```

そのため、resnet50v2.onnxモデルが破損している(モデル全体がダウンロードされていない場合)。 モデルを再ダウンロードし、MD5 値が正しいことを確認してください。

```text
22ed6e6a8fb9192f0980acca0c941414 resnet50v2.onnx
```

動的入力形状はサポートされていますか?

たとえば、ONNX の入力次元は [-1, 3, -1, -1] です。これは、バッチ、高さ、幅の次元が固定されていないことを意味します。バージョン 1.5.2 より前の RKNN-Toolkit2 は、動的入力形状をサポートしていません。

.5.2 以降は、rknn.config() の dynamic_input パラメーターを介した動的入力形状をサポートし、詳細は章 4.1.3 を参照してください。

出力ノードのカスタマイズ時にエラーが発生する

例えば、 rknn.load_onnx() を出力パラメータの設定で呼び出して、エラーは以下のように発生します。

```text
E load_onnx: the '378' in outputs=['378', '439', '500'] is invalied!
```

ログには、出力ノード 378 が無効であることが示されます。これは、outputs パラメーターを正しい出力ノード名に設定する必要があることを意味します。

#### 5.4.4.4 ピッチモデルの変換に関するFAQ {#5444-faqs-about-pytorch-model-conversion}

pytorch モデルをロードする際にエラーが発生します。torch._C は _jit_pass_inline 属性を持たない

エラーログは次のとおりです。

```text
'torch._C' has no attribute '_jit_pass_inline'
```

PyTorch をバージョン 1.6.0 以降にアップグレードしてください。

Pytorchモデルの保存形式

現在、torch.jit.trace() によってエクスポートされたモデルのみがサポートされています。 torch.save() インターフェイスは重みパラメータ辞書を保存するだけですが、これにはネットワーク構造情報が欠けており、通常はインポートして RKNN モデルに変換できません。

PytorchStreamReader が変換中に失敗しました

エラーログは次のとおりです。

```text
E Catch exception when loading pytorch model: ./mobilenet0.25_Final.pth!

E Traceback (most recent call last):

……

E cpp_module = torch._C.import_ir_module(cu, f, map_location, extra_files)

E RuntimeError: [enforce fail at inline container.cc:137]. PytorchStreamReader failed reading zip archive: faild
finding central directory frame #0 ……
```

その理由は、PyTorch モデルにはネットワーク構造情報が含まれていないためです。

通常 .pth ファイルには、重みが含まれているが、ネットワーク構造情報も含まれていません。 ネットワーク構造でモデルをエクスポートするには、対応するネットワーク構造を初期化し、net.load_state_dict() を使用して .pth 重みファイルを読み込みます。 次に、ネットワーク構造と重量を固着させるためにtorch.jit.trace()インタフェースを使用します。 最後に、torch.jit.save() を使用して、 .pt 形式のトレースされたモデルを保存します。これは rknn.load_pytorch() インターフェイスで RKNN モデルに変換できます。

変換中に遭遇したKeyError

エラーログは次のとおりです。

```text
E Traceback (most recent call last):

……

E KeyError: 'aten::softmax'
```

KeyError: ‘aten::xxx’ の形式のエラー メッセージが表示される場合は、オペレーターの現在のバージョンがそれをサポートしていないことを意味します。 RKNN-Toolkit2 はバージョンアップするたびにこのようなバグを修正していきます。この問題を解決するには、最新バージョンの RKNN-Toolkit2 を使用してください。

「入力中のシンタックスエラー」 変換中に発生したLexToken(xxx)のエラー

エラーログは次のとおりです。

```text
WARNING: Token 'COMMENT' defined, but not used

WARNING: There is 1 unused token

!!!!! Illegal character '"'

Syntax error in input! LexToken(NAMED_IDENTIFIER, 'fc', 1, 27)

!!!!! Illegal character '"'
```

このエラーにはさまざまな理由が考えられます。次の順序でトラブルシューティングを行ってください。

1) torch.nn.module はネットワークを作成するために継承されません。 torch.nn.module クラス タイプを継承してネットワークを作成し、torch.jit.trace() を使用して pt ファイルを生成してください。

2) RKNN-Toolkit2 1.4.0 以降のバージョンにアップデートするには、torch はバージョン 1.6.0、1.9.0、1.10.0 または 1.13.1 を推奨します。

#### 5.4.4.5 テンソフローモデルの変換に関するFAQ {#5445-faqs-about-tensorflow-model-conversion}

Tensorflow1.x モデル エラー

rknn.load_tensorflow() インターフェイスで tensorflow1.x モデルをロードすると、エラーメッセージが表示されます。

```text
E load_tensorflow: Catch exception when loading tensorflow model: ./yolov3_mobilenetv2.pb!

E load_tensorflow: Traceback (most recent call last):

……

E load_tensorflow: tensorflow.python.framework.errors_impl.InvalidArgumentError: Node
'MobilenetV2/expanded_conv/depthwise/BatchNorm/cond/Switch_1' expects to be colocated with unknown node
'MobilenetV2/expanded_conv/depthwise/BatchNorm/moving_mean'

E load_tensorflow: During handling of the above exception, another exception occurred:

E load_tensorflow: Traceback (most recent call last):

E load_tensorflow: File "rknn/api/rknn_base.py", line 990, in rknn.api.rknn_base.RKNNBase.load_tensorflow

……

E load_tensorflow: return func(*args, **kwargs)

E load_tensorflow: File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/importer.py", line
431, in import_graph_def

E load_tensorflow: raise ValueError(str(e))

E load_tensorflow: ValueError: Node 'MobilenetV2/expanded_conv/depthwise/BatchNorm/cond/Switch_1' expects
to be colocated with unknown node 'MobilenetV2/expanded_conv/depthwise/BatchNorm/moving_mean'
```

提案:

TensorFlow 1.x が現在インストールされている場合は、TensorFlow 2.x に更新してください。

RKNN-Toolkit2/RKNPU2を最新バージョンにアップデートします。

TransformGraph エラー

エラーログは次のとおりです。

```text
Traceback (most recent call last):

File "test.py", line 80, in <module>

input_size_list=[[1, 368, 368, 3]])

File "/usr/local/lib/python3.6/site-packages/rknn/api/rknn.py", line 68, in
load_tensorflow

input_size_list=input_size_list, outputs=outputs)

File "rknn/api/rknn_base.py", line 940, in
rknn.api.rknn_base.RKNNBase.load_tensorflow

File "/usr/local/lib/python3.6/dist-
packages/tensorflow/tools/graph_transforms/__init__", line 51, in
TransformGraph.transforms_string, status)

File "/usr/local/lib/python3.6/dist-
packages/tensorflow/python/framework/errors_impl.py". ;ome 548, in __exit__

C_api.TF_GetCode(self.status.status)

Tensorflow.python.framework.error_impl.InvalidArgumentError: Beta input to batch
norm has bad shape: [24]
```

理由:

1)RKNN-Toolkit2 はモデル最適化のために TensorFlow のネイティブ TransformGraph 関数を呼び出しますが、失敗します。

2)考えられる理由の 1 つは、モデルのエクスポートに使用された TensorFlow のバージョンが、現在インストールされているバージョンと互換性がなくなっていることです。

提案:

モデルは、TensorFlowバージョン1.14.0を使用して、または他のディープラーニングフレームワークで同じタイプのモデルを見つける。

"Shape は 4 ランクが 4 でなければならないが、 0" エラー

次のコマンドを使用して PB モデルをロードする場合:

```text
  rknn.load_tensorflow(tf_pb='./model.pb',

  inputs=["X","Y"],

  outputs=['generator/xs'],

  input_size_list=1, INPUT_SIZE, INPUT_SIZE, 3)
```

エラーが発生します:

```text
  E load_tensorflow: Catch exception when loading tensorflow model: ./model.pb!

  E load_tensorflow: Traceback (most recent call last):

  E load_tensorflow: File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/importer.py", line
427, in import_graph_def

  E load_tensorflow: graph._c_graph, serialized, options) # pylint: disable=protected-access

  E load_tensorflow: tensorflow.python.framework.errors_impl.InvalidArgumentError: Shape must be rank 4 but is
rank 0 for 'generator/conv2d_3/Conv2D' (op: 'Conv2D') with input shapes: [], [7,7,3,32].
```

そのため、モデルがマルチ入力モデルであり、rknn.load_tensorflow()のinput_size_listは仕様に従って埋め込まれていない場合があります。 下記の例・機能・multi_input_test の使い方は、下記をご覧ください。

```text
  rknn.load_tensorflow(tf_pb='./conv_128.pb',

  inputs=['input1', 'input2', 'input3', 'input4'],

  outputs=['output'],

  input_size_list=[[1, 128, 128, 3], [1, 128, 128, 3],

  [1, 128, 128, 3], [1, 128, 128, 1]])
```

モデル読み込みエラー時のトラブルシューティング

まず、元の深層学習フレームワークがモデルを読み込んで正しく呼び出すことができるかどうかを確認します。

第二に、RKNN-Toolkit2を最新バージョンにアップグレードしてください。 RKNN-Toolkit2がサポートしていないレイヤー(またはOP)がある場合、デバッグログはそれをプロンプトにする必要があります。 必要に応じて、RKNN(verbose=True) を呼び出して、コンバージョンログを有効にします。

それでも解決できない場合は、RKNN-Toolkit2 のバージョンと詳細なエラー ログを Rockchip NPU 開発チームに提供してください。

### 5.4.5 モデル定量問題 {#545-model-quantification-issues}

モデルサイズに対する量子化の影響

二つの状況があります。 インポートされたモデルが定量化されたモデルの場合、 rknn.build() インターフェイスの do_quantization=False は、モデル内の量子化パラメータを使用します。 インポートされたモデルがフローティングポイントモデルの場合、do_quantization=Falseは量子化操作を実行しませんが、ほぼ精度の損失なしでfloat32からfloat16に重量を変換します。 両ケースはモデルサイズを縮小し、モデル全体がスペースを占有する。

モデルを量子化するとき、画像はモデル入力のサイズと一致している必要がありますか?

不要です。

RKNN-Toolkit2 はこれらの画像のサイズを自動的に変更します。ただし、サイズ変更操作では画像情報も変更され、量子化精度に一定の影響を与える可能性があるため、入力サイズと一致する画像を使用することが最善です。

補正データが npy 形式などの非画像形式の場合、モデルが入力した形状と一致している必要があります。

量子化補正データがrknn_batch_sizeパラメーターに従って変更する必要があるかどうか

不要です。

rknn.build()のrknn_batch_sizeパラメータは、最終的にエクスポートされたRKNNモデルのバッチ次元のみを変更します(1からrknn_batch_size)、および量子化段階のプロセスには影響しません。 そのため、定量補正データはノンバッチモデルのように準備する必要があります。

モデルの量子化中に、一定時間が経過すると変換プログラムが停止するか強制終了される

モデルの量子化プロセス中に、RKNN-Toolkit2 はパーティション化されたシステム メモリを割り当てます。これにより、プログラムが強制終了または停止する可能性があります。

解決策: コンピューターのメモリを増やすか、仮想メモリ (スワップ パーティション) を増やします。

### 5.4.6 モデル変換の問題 {#546-model-conversion-issues}

一般的な変換バグエラー

以下のように変換エラーが出た場合、現在のバージョンのバグにより生じる可能性があります。 RKNN-Toolkit2を最新バージョンにアップデートしてみることができます。

infer_shapes の類似の間違い

```text
  (op_type:Mul, name:Where_2466_mul): Inferred elem type differs from existing elem type: (FLOAT) vs
(INT64)

  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1555, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 5409, in rknn.api.graph_optimizer.GraphOptimizer.run

  E build: File "rknn/api/graph_optimizer.py", line 5123, in
rknn.api.graph_optimizer.GraphOptimizer._fuse_ops

  E build: File "rknn/api/ir_graph.py", line 180, in rknn.api.ir_graph.IRGraph.rebuild

  E build: File "rknn/api/ir_graph.py", line 140, in rknn.api.ir_graph.IRGraph._clean_model

  E build: File "rknn/api/ir_graph.py", line 56, in rknn.api.ir_graph.IRGraph.infer_shapes

  E build: File "/home/anaconda3/envs/rk2/lib/python3.6/site-packages/onnx/shape_inference.py", line 35, in
infer_shapes

  E build: inferred_model_str = C.infer_shapes(model_str, check_type)

  E build: RuntimeError: Inferred elem type differs from existing elem type: (FLOAT) vs (INT64)
```

または:

```text
E build: Traceback (most recent call last):
E build: File "rknn/api/rknn_base.py", line 1643, in
rknn.api.rknn_base.RKNNBase.build
E build: File "rknn/api/graph_optimizer.py", line 6256, in
rknn.api.graph_optimizer.GraphOptimizer.fuse_ops
E build: File "rknn/api/ir_graph.py", line 285, in
rknn.api.ir_graph.IRGraph.rebuild
E build: File "rknn/api/ir_graph.py", line 149, in
rknn.api.ir_graph.IRGraph._clean_model
E build: File "rknn/api/ir_graph.py", line 62, in
rknn.api.ir_graph.IRGraph.infer_shapes
E build: File "/usr/local/lib/python3.6/dist-packages/onnx/shape_inference.py",
line 35, in infer_shapes
E build: inferred_model_str = C.infer_shapes(model_str, check_type)
E build: RuntimeError: Inferred shape and existing shape differ in rank: (0) vs
(3)
```

または:

```text
  (op_type:ReduceMax, name:ReduceMax_18): Interred shape and existing shape differ in rank: (3) vs (0)

  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  ……

  E build: RuntimeError: Interred shape and existing shape differ in rank: (3) vs (0)
```

- _p_fuse_two_mul と同様のエラー

```text
  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1643, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 6197, in
rknn.api.graph_optimizer.GraphOptimizer.fuse_ops

  E build: File "rknn/api/graph_optimizer.py", line 204, in rknn.api.graph_optimizer._p_fuse_two_mul

  E build: ValueError: non-broadcastable output operand with shape () doesn't match the broadcast shape
(3,2)
```

「セグメンテーション違反」と同様のエラー

例えば、picodet モデルを変換する際にエラーが発生します。

```text
I _fold_constant remove nodes = ['Shape_0', 'Gather_4', 'Shape_1', 'Gather_6',
'Unsqueeze_0', 'Concat_8', 'Cast_3']
**Segmentation fault (Core dumped)**
```

_p_fuse_mul_into_conv の類似エラー

```text
E build: Catch exception when building RKNN model:

……
E build: ValueError: non broadcastable output operand whith shape (1,258,1,256) doesn`t match the
broadcast shape (80256,258,1,256)
```

RKNNが運用者がサポートしているかどうかを判断する方法

直接モデル変換を実行します。 未対応の場合、関連するプロンプトが表示されます。

また、各フレームワークのオペレータサポートリストと詳細なRKNN演算子仕様制約を含む、<06_RKNN2_Supported_Operators_and_Constraints_Reference_V2.5.0"を参照することもできます。

変換中に拡張演算子がサポートされていないプロンプト

提案:

1) 新規バージョンはCPU上で拡張機能をサポートしました。 RKNN-Toolkit2 / RKNPU2を最新バージョンにアップデートしてみてください。

2) モデルを変更し、展開演算子の代わりに繰り返し演算子を使用します。

変換中の「減少した時のミート非支持の薄暗」

減少症、薄暗示における未支持のダイムを満たします。6はモデル変換中に現れます。次のようにします。

```text
D RKNN: [14:54:19.434] >>>>>> start: N4rknn17RKNNInitCastConstE
D RKNN: [14:54:19.434] <<<<<< end: N4rknn17RKNNInitCastConstE
D RKNN: [14:54:19.434] >>>>>> start: N4rknn20RKNNMultiSurfacePassE
D RKNN: [14:54:19.434] <<<<<< end: N4rknn20RKNNMultiSurfacePassE
D RKNN: [14:54:19.434] >>>>>> start: N4rknn14RKNNTilingPassE
D RKNN: [14:54:19.434] <<<<<< end: N4rknn14RKNNTilingPassE
D RKNN: [14:54:19.434] >>>>>> start: N4rknn23RKNNProfileAnalysisPassE
D RKNN: [14:54:19.434] <<<<<< end: N4rknn23RKNNProfileAnalysisPassE
D RKNN: [14:54:19.434] >>>>>> start: OpEmit
E RKNN: [14:54:19.438] Meet unsupported dims in reducesum, dims: 6
Aborted (core dumped)
```

現在、RKNNは6次元OPをサポートしていません。 ほとんどの場合、4次元のみがサポートされています。

非対応のOpを後処理することによって引き起こされる転換の間違い

非対応などの後処理のOpはRKNNではサポートしておりません。

グラフの後処理サブグラフは、例えば削除できます。

```text
rknn.load_onnx(model='picodet_xxx.onnx', outputs=['concat_4.tmp_0', 'tmp_16'])
```

削除されたサブグラフはCPU側で個別に処理されます。

「無効な展開形状」と同様のエラー

例えば、rvm_mobilenetv3_fp32.onnx を変換する際に次のエラーが発生します。

```text
[E:onnxruntime:, sequential_executor.cc:333 Execute] Non-zero status code
returned while running Expand node. Name:'Expand_294' Status Message: invalid
expand shape

E build: Catch exception when building RKNN model!
E build: Traceback (most recent call last):
E build: File "rknn/api/rknn_base.py", line 1638, in
rknn.api.rknn_base.RKNNBase.build
E build: File "rknn/api/graph_optimizer.py", line 5529, in
rknn.api.graph_optimizer.GraphOptimizer.fold_constant
E build: File "rknn/api/session.py", line 69, in rknn.api.session.Session.run
E build: File "/home/cx/work/tools/Anaconda3/envs/rknn/lib/python3.8/site-
packages/onnxruntime/capi/onnxruntime_inference_collection.py", line 124, in
run
E build: return self._sess.run(output_names, input_feed, run_options)
E build: onnxruntime.capi.onnxruntime_pybind11_state.InvalidArgument:
[ONNXRuntimeError] : 2 : INVALID_ARGUMENT : Non-zero status code returned while
running Expand node. Name:'Expand_294' Status Message: invalid expand shape
```

downsample_ratioの入力値がモデルの中間機能のサイズを変更するので、この種類のグラフは基本的に動的グラフです。 モデルは、downsample_ratioロジックを変更し、入力値を使用して中間機能の形状を制御することを推奨します。 動的グラフ機能を使用する場合は、RKNN-Toolkit2を1.5.2に更新した後、動的形状関数を使用して、モデルの動的グラフ(downsample_ratioロジックも変更する必要があります。入力値は、中間機能の形状を制御するために使用されなければなりません。現在、動的形状機能は、入力形状が可変的である場合にのみサポートされます)。

rknn.config()のmean_valuesエラープロンプト

平均/標準を次のように設定します。

```text
rknn.config(mean_values=[128, 128, 128], std_values=[128, 128, 128])
```

それからモデルを変換するときにエラーが起こります:

```text
--> Loading model

transpose_input for input_1: shape must be rank 4, ignored

E load_tflite: The len of mean_values ([128, 128, 128]) for input 0 is wrong, expect 32!
```

そのため、モデル入力が3チャンネル画像データではない(例えば、入力形状は1x32、非画像データ)。 この場合:

mean_values/std_valuesは入力チャネルの数に従って置く必要があります。

モデルは、 平均/std を指定する必要はありません。 rknn.config() は、 mean_values / std_values (平均/std はイメージ入力にのみ有効です) 省略できます。

機種が4次元以上でOpsを含んだ場合(5次元や6次元など)

モデルは4次元(5か6次元のような)のOpsを含んでいるとき、次の間違いは起こります:

```text
E build: Catch exception when building RKNN model!

E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1580, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/rknn_base.py", line 341, in rknn.api.rknn_base.RKNNBase._generate_rknn

E build: File "rknn/api/rknn_base.py", line 307, in rknn.api.rknn_base.RKNNBase._biild_rknn

E build: IndexError: vector::_M_range_check: __n (which is 4) >= this->size() (which is 4)
```

RKNNは現在、OP を 4 以上の次元でサポートしていません。 これらのノードを手動で削除できます。

RKNNは、ダイナミックな進化をサポート

現在、RK3588/RK3576/RV1126Bプラットフォームは、グループパラメータ1に設定された動的に関与するサポートをしています。 他のプラットフォームはサポートされていません。

「入力データ型 'float16' をサポートしていません」エラー

重みタイプが float16 である PyTorch で訓練されたモデルでは、RKNN に変換すると、次のエラーが発生します。

```text
--> Building model

E build: Not support input data type 'float16'

W build: ==================== WARN(3) =================

E rknn-toolkit2 version: 1.3.0-11912b58

E build: Catch exception when building RKNN model!

E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1638, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/graph_optimizer.py", line 5524, in rknn.api.graph_optimizer.GraphOptimzer.fold_constant

E build: File "rknn/api/load_checker.py", line 63, in rknn.api.load_checker.create_random_data

E build: File "rknn/api/rknn_log.py", line 113, in rknn.api.rknn_log.RKNNLog.e

E build: ValueError: Not support input data type 'float16'!
```

現在、RKNN-Toolkit2はまだフロート16重みタイプでPyTorchモデルをサポートしていません。それらはfloat32に変更する必要があります。

動的グラフ関連のエラー

モデルを変換するときに、次のようなエラーが発生した場合:

```text
E build: ValueError: The Op of 'NonZero' is not support! it will cause the graph to be a dynamic graph!
```

このOPを含むモデルは動的グラフであり、モデルは手動で変更する必要があることを示します。 OPを別のOPに置き換えたり、削除したりします。

RKNNモデルサイズ問題

変換完了後、変換したRKNNモデルは元のモデルよりも大きくなる可能性があり、モデルの入力形状に関係することもあります。 RKNNモデルには重量やグラフ構造情報だけでなく、NPUレジスタ構成情報も多数含まれているため、この現象は正常です。 また、ランタイムの効率性を向上させるため、OP分解などの動作が行われる場合があります。これにより、RKNNモデルが大きくなる可能性があります。

### 5.4.7 シミュレータまたはデバイスとの推論の説明 {#547-description-of-inference-with-simulator-or-device}

用語の説明

シミュレータの推論: RKNN-Toolkit2は、モデルの推論を実行し、開発ボードなしで推論結果を得ることができるLinux x86_64プラットフォーム上でシミュレータ機能を提供します。 (この関数の出力結果は、ボードの終了と一致しないかもしれません。 ボード接続やオンボードの侵入をおすすめします。

ボード接続による推論: ボードが PC に接続されている場合、RKNN-Toolkit2 Python API を使用してモデルを推論し、推論結果を取得します。

オンボードの推論: RKNPU2のC APIインターフェイスを使用して、推論結果を得ることができます。

シミュレータの推論結果がボードに接続されたものと一致しない

これが発生した場合、ボード側の結果が正しくないことを意味している可能性があります。

ハードウェアとドライバーの違いにより、シミュレータは基板と同じ結果を得る保証はありません。 しかし、差が大きすぎると、オンボードドライバーのバグによって引き起こされる可能性があり、問題はRKのNPUチームに解析やデバッグのために供給することができます。

ボード接続による推論の仕組み

基板接続による推論を使用する場合、RKNN-Toolkit2は、ボード側のrknn_serverと通信します。 通信中、PC側から基板側へモデルとモデル入力を伝送し、その後、モデルの推論を行うためにRKNPU2 C APIが呼び出されます。 基板側の侵入が完了すると、PCに結果が送られます。

ボード接続での推論結果とボード上での推論結果の違い

RKNPU2 C API に基づく基板接続の推論を実施 理論的には、結果はRKNPU2 C APIの推論結果と一致します。 二つの違いが大きい場合は、入力処理、データ型、データ配置(NCHW、NHWC)の違いがないかご確認ください。

差が非常に小さい場合、それは正常な現象であることに注意してください。画像の読み取り、データ型の変換などに異なるライブラリを使用すると、違いが発生する可能性があります。

オンボードでの推論は、ボード接続での推論よりも高速です

ボード接続によるデータコピーや伝送プロセスの付加的な処理を伴うため、RKNPU2 C API のオンボードの推論として性能は良好ではありません。そのため、NPU の実際の推論性能は、RKNPU2 C API のオンボードの推論の対象となります。

より詳細なログを取得する

基板接続に従えば、モデルの初期化と推論は開発ボード上で主に完了し、ボード端にログ情報が主に生成されます。

特定の基板側のデバッグ情報を取得するには、シリアルポートを介して開発ボードのオペレーティングシステムを入力することができます。 次に、次の2つのコマンドを実行して、ログを取得する環境変数を設定します。 シリアルポートウィンドウを閉じたままにして、ボードに接続されたことによる不本性を実行します。 今回は、ボード側のエラーメッセージがシリアルポートウィンドウに表示されます。

```text
export RKNN_LOG_LEVEL=5

restart_rknn.sh
```

バッチ推論のデータレイアウトの説明

囲い中の rknn.inference の入力データレイアウトは、1data_format='NCHW' または data_format='NHWC' で指定された NCHW または NHWC のいずれかに設定できます。 デフォルトは NHWC です。

rknn-toolkit2では、変換中にデフォルトで4D入力のONNXモデルがNCHW形式で表示されます。 しかし、RKNN を使用したインフェレンスを実行すると、デフォルトの入力レイアウトは NHWC で、ツールキットは内部的に NCHW から NHWC にデータを変換します。 推論中にdata_format='NCHW'が明示的に設定されている場合、このデフォルト変換はスキップされ、入力データはNCHW形式でas-is使用されます。特定の例については、このGitHubの問題の議論を参照してください「https://github.com/airockchip/rknn-toolkit2/issues/220”.

### 5.4.8 モデル評価に関する共通問題 {#548-common-issue-about-model-evaluation}

定量化モデル精度は期待どおりに良好ではありません

このドキュメントの第5.1章を参照してください。

定量モデルのどのフレームワークがサポートされていますか

RKNN-Toolkit2 1.4以降バージョンでは、TensorFlow、TensorFlow Lite、PyTorchフレームワークから定量化されたモデルをサポートしています。

ボード接続されたデバッグ中にデバイスに接続できない

基板接続精度解析(rknn.accuracy_analysis())中に次のエラーが発生します。

```text
  E accuracy_analysis: Connect to Device Failure (-1)

  E accuracy_analysis: Catch exception when init runtime!

  E accuracy_analysis: Traceback (most recent call last):

  E accuracy_analysis: File "rknn/api/rknn_base.py", line 2001, in rknn.api.rknn_base.RKNNBase.init_runtime

  E accuracy_analysis: File "rknn/api/rknn_runtime.py", line 194, in
rknn.api.rknn_runtime.RKNNRuntime.__init__

  E accuracy_analysis: File "rknn/api/rknn_platform.py", line 331, in rknn.api.rknn_platform.start_ntp_or_adb
```

または、ボード接続されたインフェレンス( rknn.inference )中に次のエラーが発生します。

```text
I target set by user is: rk3568
I Starting ntp or adb, target is RK3568
I Device [0c6a9900ef4871e1] not found in ntb device list.
I Start adb...
I Connect to Device success!
I NPUTransfer: Starting NPU Transfer Client, Transfer version 2.1.0
(b5861e7@2020-11-23T11:50:36)
D NPUTransfer: Transfer spec = local:transfer_proxy
D NPUTransfer: ERROR: socket read fd = 3, n = -1: Connection reset by peer
D NPUTransfer: Transfer client closed fd = 3

E RKNNAPI: rknn_init, server connect fail! ret = -9(ERROR_PIPE)!
E init_runtime: Catch exception when init_runtime!
E init_runtime: Traceback (most recent call last):
E init_runtime: File "rknn/api/rknn_base.py", line 2001, in
rknn.api.rknn_base.RKNNBase.init_runtime
E init_runtime: File "rknn/api/rknn_runtime.py", line 361, in
rknn.api.rknn_runtime.RKNNRuntime.build_graph
E init_runtime: Exception: RKNN init failed. error code:
RKNN_ERR_DEVICE_UNAVAILABLE
```

原因は、RKNN Server がボード上で起動されていない可能性がある。 1.2.2 の関連命令に従って、ボード上の RKNN サーバー サービスを実行して下さい。

ボード接続時に、rknn_init が-6 またはモデルの無効エラーを失敗し、返します

エラーメッセージは次のようになります。

```text
E RKNNAPI: rknn_init, msg_load_ack fail, ack = 1(ACK_FAIL), expect 0(ACK_SUCC)!

D NPUTransfer: Transfer client closed, fd = 4

E init_runtime: Catch exception when init runtime!

E init_runtime: Traceback (most recent call last):

E init_runtime: File "rknn/api/rknn_base.py", line 2011, in rknn.api.rknn_base.RKNNBase.init_runtime

E init_runtime: File "rknn/api/rknn_runtime.py", line 361, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_MODEL_INVALID
```

このエラーは通常、次の状況で発生します。

RKNNモデルを生成する場合、RKNN-Toolkit2とドライバの異なるバージョンが関係を対応しています。 RKNN-Toolkit2 / RKNPU2 および開発ボードのファームウェアを最新バージョンにアップグレードすることをお勧めします。

target_platformは正しく設定されていません。 例えば、 rknn.config() インターフェイスの target_platform がセットされていない場合、生成された RKNN モデルは RK3566/RK3568 でのみ実行できます。 他のプラットフォームで動作するため(RK3588/RK3588S/RV1103/RV1106/RK3562)、 rknn.config() インターフェイスを呼び出すときに対応する target_platform を設定する必要があります。

Dockerコンテナの侵入時にこの問題が発生した場合は、ホスト上のnpu_transfer_proxyプロセスが終了しず、通信例外を引き起こしているためである場合があります。 Docker コンテナを最初に終了し、ホストの npu_transfer_proxy プロセスを終了し、コンテナを再度入力して、インフェレンススクリプトを実行します。

RKNNモデル自体に問題があるかもしれません。 この場合、シリアルポートを介して開発ボードに接続し、環境変数RKNN_LOG_LEVEL=5を設定した後、restart_rknn.shを実行し、プログラムを再実行し、生成された詳細なログを記録し、RockchipNPUチームにそれらを供給することができます。

ボード接続時に、rknn_init() はデバイスが利用できなくなったエラーを失敗し、返します

エラーメッセージは次のようになります。

```text
E RKNNAPI: rknn_init, msg_ioctl_ack fail, data_len = 104985, except 102961!

D NPUTransfer: Transfer client closed, fd = 3

E init_runtime: Catch exception when init_runtime!

E init_runtime: Traceback (most recent call last):

E init_runtime: File "rknn/api/rknn_base.py", line 1961, in rknn.api.rknn_base.RKNNBase.init_runtime

E init_runtime: File "rknn/api/rknn_runtime.py", line 360, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_DEVICE_UNAVAILABLE
```

この問題の原因は複雑です。 下記に不具合がございますので、

RKNN-Toolkit2 / RKNPU2と開発ボードのシステムファームウェアが最新バージョンにアップグレードされていることを確認してください。 各コンポーネントのバージョンのクエリ方法は、1.2.2を参照してください。

また、デバイスが adb デバイスと rknn.list_devices() で表示されていることを確認し、そのターゲットと rknn.init_runtime() の device_id が正しく設定されていることを確認してください。

Runtime で "Invalid RKNN モデルバージョン 6" エラーが発生します

Runtime は、次のエラーを報告します。

```text
  Loading model …

  E RKNN: [09:13:25.728] 6, 1

  E RKNN: [09:13:25.728] Invalid RKNN model version 6

  E RKNN: [06:28:39.049] rknn_init, load model failed!

  Exception: RKNN init failed. error code: RKNN_ERR_FAIL
```

原因:

RKNN Runtime とモデルバージョンが互換性がありません。

提案:

対応するモデルとランタイムのバージョンをアップグレードするには、セクション16.1でバージョンの互換性を参照するか、同時に最新バージョンに直接アップグレードしてください。

Runtime で "Invalid RKNN 形式のエラーが発生します

Runtime は、次のエラーを報告します。

```text
Loading model …

E RKNN: [06:28:39.048] parseRKNN from buffer: Invalid RKNN format!

E RKNN: [06:28:39.049] rknn_init, load model failed!

rknn_init error ret=-1
```

原因:

1) モデル変換中に rknn.config() の target_platform は、正しく設定されていないか、(設定されていない場合は、デフォルトは RK3566) に設定されていないか、または設定されていない。

2) RKNN-Toolkit2 と互換性のない Runtime バージョンです。

提案:

1) 正しいtarget_platformを置きます。

2) RKNN-Toolkit2とRuntimeは同じバージョンに一緒に更新する必要があります。

rknn.inference()の経過時間は、rknn.eval_perf()の理論的な速度に矛盾しています。

rknn.inference() は PC + adb を介して基板接続されたインフェレンスを実行しているため、いくつかの固定データ伝送オーバーヘッドがありますので、それは rknn.eval_perf()の理論速度に矛盾しています。

よりリアルなフレームレートでは、RKNPU2 C API を使用して開発ボードに直接テストすることをお勧めします。

rknn.inference()のマルチバッチサポート

RKNN-Toolkit2 1.4.0以降では、RKNNモデルの構築時に入力画像の数は指定できます。 詳細な使用方法は、RKNN-Toolkit2 API マニュアルの rknn.build インターフェイスの説明を参照してください。

また、rknn_batch_sizeが1(例えば4と等しい)より大きい場合、Pythonの推論呼び出しは以下のように変更されるべきです。

```text
outputs = rknn.inference(inputs=[img])
```

に:

```text
img = np.expand_dims(img, 0)

img = np.concatenate((img, img, img, img), axis=0)

outputs = rknn.inference(inputs=[img])
```

完全な例については、例/関数/multi_batch/を参照してください。

複数のRKNNモデルの実行

2つ以上のモデルを実行すると、複数のRKNNオブジェクトを作成する必要があります。 1つのRKNNオブジェクトは、コンテキストと同様の1つのモデルに対応しています。 各モデルはモデルを初期化し、推論を実行し、各々の面で推論することなく、独自のコンテキストで推論結果を得る。 NPU 上でシリアルに実行するモデルです。

モデルは、非常に長い時間を要し、結果は間違っています

推論が20秒以上かかる場合、結果が誤りしていると、NPUのNPUハングバグが通常発生します。 この問題が発生した場合は、RKNN-Toolkit2 / RKNPU2を最新バージョンにアップデートしてみてください。

基板接続の推論結果が誤ってモデル入力が3次元の場合

機種入力が3次元の場合、基板接続の推論結果が誤りながらシミュレータシミュレーション結果が正しいことが発生する場合があります。 原因は、現在NPUの3次元入力対応がまだ完了していないことがあり、3次元サポートが後から改善される可能性があります。

提案:

初期設定から4次元への入力変更

RKNN-Toolkit2 / RKNPU2を最新バージョンにアップデートしてください。

ボード接続の不当な結果が誤り、各回に矛盾する

ONNXモデルをRKNNに変換した後、シミュレータシミュレーションの結果は、毎回正確で一貫していますが、ボード接続された推論結果は誤って、毎回矛盾しています。 今回の問題は、ボード上のNPUカーネルドライバのバグによるものとなる可能性があります。 この場合、ボード上のNPUカーネルドライバを更新する必要があります。最新のRKNN-Toolkit2 / RKNPU2も更新する必要があります。

モデルは多くのResize OPsを含んでいるとき正確さの低下

ONNXモデルにResize OPが多数ある場合、RKNNへの変換後の精度劣化が確認されます。 考えられる原因は:

1) 精度の劣化は、NPUが現在ハードウェアレベルのリサイズ(後からサポートされる)をサポートしていないためであり、変換ツールはResizeをConvTransposeに変換し、わずかな精度の損失を引き起こします。

2) 複数のResizeのOpをシリーズに搭載している場合、多すぎると、より大きな精度が低下する可能性があります。

提案:

1) 現時点では、Resize(例えば、ResizeをConvTransposeに変えるなど)の使用を避けるようにしてください。

2) optimization_level=2 パラメータを rknn.config() に追加できます。 この場合、Resize Op は CPU で実行され、精度が低下しませんが、パフォーマンスは劣化します。

推論結果は、do_quantizationが偽造にセットされる後のすべてのナンです

rknn.build() インターフェイスの do_quantization が True に設定されると、推論結果は正常ですが、False に設定された後、すべての推論結果は nan になります。 原因は、do_quantization=False のとき、RKNN モデルの計算タイプは fp16 であるが、モデルの中間層の出力範囲(例えば、convolution)は fp16 (65536) の範囲を上回るかもしれないことであるかもしれません(例えば -51597~75642)。

提案:

トレーニング中に、中間層の出力がfp16の代表的な範囲を超えていないことを確認してください(この問題は一般的にBN層を追加することによって解決されます)。

QATモデルとRKNNモデルの結果を矛盾させる

PyTorchフレームワークでQATを訓練し、RKNNモデルに変換した分類モデル。 PyTorch と RKNN でこのモデルを推論すると、それぞれ異なる結果が得られます。 原因は、PyTorchの推論がRKNNの推論方法がqnnpackに近づいているので、エンジン='qnnpack'を設定しなかったことであるかもしれません。

モデルが実行されるときにメモリ使用量を取得する方法

rknn.eval_memory() インターフェイスを使用できます。 出力ログに合計項目があります。これは、メモリ使用量が合計です。

性能評価時に、KCN.init_runtime()のperf_debugパラメータが有効または無効化される場合のパフォーマンスデータの違い

perf_debugが有効になっていると、各レイヤーの情報を収集するためにいくつかのデバッグコードが追加され、並列メカニズムが無効になる可能性があるため、perf_debug=Falseが経過した時間が長くなります。

perf_debugを有効にする主な目的は、モデルが経過した時間の大きな割合を占める層を持っているかどうかをチェックし、最適化計画の設計に基づいてこれを使用することです。

ドッカーは、環境が使われています。 ボード接続の不本性は以前働いたが、ドッカーを再起動した後、環境初期化段階で不当が立ち往生するのか?

ドッカーが再起動すると、npu_transfer_proxyは異常終了と似た状態に残っているため、開発ボード上のRKNN Serverはホスト接続が切断されていないことを検知できません。 この場合、開発ボードを再起動して、RKNN Server の接続状態をリセットする必要があります。

### 5.4.9 C API 利用状況 よくある質問 {#549-c-api-usage-faq}

rknn_outputs_release() は rknn_output 配列を解放しますか?

rknn_outputs_release()は、rknn_outputs_get()と組み合わせて呼び出されます。 rknn_output 配列のバッファのみがリリースされます。 rknn_destroy_mem() と同じ状況です。

rknn_create_memは、適切なサイズのメモリを作成するにはどうすればよいですか?

入力の場合、一般的な原則: 量子化された RKNN モデルである場合、rknn_create_mem() は rknn_tensor_attr の size_with_stride をメモリを割り当てるために使用されます。非定量モデルの場合、rknn_create_mem() は n_bytes_type * n_elems を使用してメモリを割り当てます。

出力用には、rknn_create_mem() は、n_bytes_type * n_elems をメモリを割り当てるために使用されます。

入力データを記入する方法

一般的な API を使用する場合は、4 次元入力では fmt は NHWC です。つまり、データの充填順序は [バッチ、高さ、幅、チャンネル] です。 非-4D入力の場合、fmtはUNDEFINEDで、モデルの元の形状に応じてデータが満たされていることを意味します。

ゼロコピーAPIを4D入力で使用する場合は、fmtはNHWC/NC1HWC2になります。 fmt=NC1HWC2 でデータを埋める方法は、"RKNN Runtime Zero Copy"の章を参照してください。 非-4D入力の場合、fmtはUNDEFINEDで、モデルの元の形状に応じてデータが満たされていることを意味します。

pass_throughの使い方

出力データ形式は、rknn_query()のRKNN_NATIVE_INPUT_ATTRコマンドで取得します。 チャンネル値1、3、4の場合、レイアウトはNHWCを使用し、NC1HWC2を使用する必要があります。非4次元形状の場合は、UNDEFINEDとしてレイアウトを指定することをお勧めします。

また、pass_throughモードでは、定量化されたモデルは、通常、入力テンソルのdtypeをINT8として指定し、非定量化モデルは、通常、入力テンソルのdtypeをFLOAT16として指定します。

「送信する失敗」エラーに対処する方法は?

誤差が、最初の層の回帰とゼロコピーインターフェイスで発生した場合、可能な原因は入力テンソルの不十分なメモリ割り当てです。 この場合、テンソル属性の size_with_stride はメモリを割り当てるために使用されます。

エラーが中央NPUレイヤーで発生した場合、モデル構成が間違っている可能性があります。 この時点で、エラーログに最新のSDKリンクを見つけることができます。 RKNNモデルを変換する際に、最新のツールチェーンをアップグレードしたり、このレイヤーをCPUに割り当てることをお勧めします。

「メットサポートxxx演算子」エラーに対処する方法?

ボードの端にデモを実行したときに同様のエラーが発生したとき、ボードの末尾のランタイム(librknnrt.so)は、この演算子をサポートしていないため、通常です。 ユーザーがRKNN関連のツールチェーンを最新バージョンに更新してから、再びモデルを変換し、ボード上のデモを再実行することをお勧めします。

同じエラーが最新のツールチェーンでまだ発生している場合は、ユーザーは自分でオペレータの実装を追加する必要があります。 演算子の実装をカスタマイズしたり、Redmineを通じてRKNNチームに報告したりするために、章4.2.1を参照することができます。

動的形状モデルがゼロコピープロセスにおける外部に割り当てられたメモリの使用をサポートしているかどうか

1.6.0以前のバージョンではサポートしていません。 後続バージョンでは、RKNN_FLAG_MEM_ALLOC_OUTSIDE フラグを使用してコンテキストを初期化します。

実行時間でのカスタムOPのパフォーマンスアクセス

これは、RKNN_LOG_LEVEL=4以上の設定で達成することができ、テストc apiデモを実行した後、カスタムオペを含む各レイヤーのパフォーマンスを出力します。

Note: カスタムのopのパフォーマンス時間は、計算コールバック関数の間に物事を行う必要があります。 例えば、カスタムGPUのopsには、clImportMemoryARM関数のタイムコスト、データレイアウトとデータ型(入力と出力の両方)と最終GPU OpenCLカーネルの実行時間が含まれます。

## 5.5 関連リソース {#55-related-resources}

RKNN: https://github.com/airockchip/rknn-toolkit2

RKNN_Model_Zoo: https://github.com/airockchip/rknn_model_zoo

RGA: https://github.com/airockchip/librgaの

{% endraw %}
