---
title: RKNN2 SDK V2.5.0・モデル変換とONNX編集
description: RKNN2 SDK V2.5.0・モデル変換・ONNX編集・完全開発ガイドシリーズ
excerpt: モデル変換とONNX編集
translation_key: rknn-v250-sdk-guide-conversion
slug: rknn-v250-sdk-guide-conversion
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

RKNN2 SDK V2.5.0・4/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

**モデル変換とONNX編集**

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

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 2. . 型式変換、定量化、評価 {#2-model-conversion-quantization-and-evaluation}

## 2.1 一般的なモデル変換 {#21-general-model-conversion}

RKNN-Toolkit2は、モデル変換、パフォーマンス分析、展開、デバッグなど、豊富な機能を提供します。 RKNN- Toolkit2 のモデル変換機能に重点を置いています。 モデル変換は、RKNN-Toolkit2のコア関数の1つです。 さまざまなフレームワークからRKNN形式にディープラーニングモデルを変換して、RKNPU上で実行できます。 全体的なワークフローは:モデルの準備→変換パラメータの設定→モデルの読み込みとビルド→RKNNモデルのエクスポート→変換結果を確認します。 ユーザーは、モデル変換を実行する方法を理解するために、次のモデル変換フローチャートを参照することができます。

![図2-1 モデル変換のフローチャート](/assets/images/rknn-v250/sdk-guide/en/p029-figure-01.webp)

図2-1 モデル変換のフローチャート

現在、RKNN-Toolkit2 は、以下を含む複数の一般的な深層学習フレームワークのモデル変換をサポートしています。

カフェ

TensorFlow

テノールフローライト

ONNX

パイトーチ

ダークネット

ユーザーは、上記のフレームワークを使用して、事前学習されたモデルを訓練または取得し、RKNN形式に変換したり、RKNPUプラットフォーム上での推論をデプロイおよび実行するためにより効率的でより簡単にします。

### 2.1.1 モデル準備 {#211-model-preparation}

モデル変換の入力は、各ディープラーニングフレームワークから訓練またはエクスポートされた元のモデルです。 変換前の次の準備を完了します。

モデルソース: RKNN-Toolkit2(カフェ/テノールフロー/テノールフローライト/ONNX/PyTorch/ダークネット)がサポートするフレームワークから訓練または入手した事前訓練されたモデルを使用して、元のフレームワークでモデルが正しく干渉していることを確認してください。

入力/出力情報:モデルの入出力ノード名、入力図、データ型などを特定します。 読み込み時に明示的にこの情報を必要とするフレームワーク(例: TensorFlow の入出力/出力/input_size_list、PyTorch の input_size_list;; 続いて設定と読み込み API が使用されます。

モデルチェック:変換の前に、モデルが正しくエクスポートされたことを確認し、その演算子がサポートされています。ONNXモデルの場合、onnxruntimeは最初に、推論結果が元のフレームワークに一致していることを確認するために使用できることを確認するために使用することができる。

### 2.1.2 変換構成 {#212-conversion-configuration}

モデル変換の前に、ユーザーはモデル変換の正確さとパフォーマンスを確保するためにいくつかの構成を設定する必要があります。入力平均、正規化された値、量子化するかどうかなどの設定を含む構成パラメータは、rknn.config() インターフェイスを通じて設定できます。一般的に使用される構成パラメータの一部を以下に示します。

mean_values と std_values は、入力の平均値と正規化値を設定するために使われます。 これらの値は量子化プロセスで使用され、C API のインフェレンス中に画像が平均化され、正規化されなければならなくなり、デプロイ時間を短縮できます。

quant_img_RGB2BGRは、量子化中に量子化画像をロードする際に、RGBからBGR変換が最初に実行される必要があるかどうかを制御するために使用されます。 デフォルト値は false です。 定量補正時に効果を発揮し、モデルの推論段階に効果を発揮しません。 事前に入力処理を行う場合は、ユーザが処理する必要があります。 詳細は、第5章4.3項をご覧ください。 Note: quant_img_RGB2BGR= True が、モデルの推論シーケンスが RGB2BGR 変換を最初に実行すると、mean_valuesand std_values 操作が後で実行されます。

target_platform は RKNN モデルのターゲット プラットフォームを指定するために使用され、RV1103、RV1103B、RV1106、RV1106B、RV1126B、RK2118、RK3562、RK3566、RK3568、RK3576、RK3588 を現時点で支えます。

各レイヤーの量子化されたパラメータを計算する際に使用される量子化アルゴリズムを指定するには、quantized_algorithm を使用します。 ノーマル、mmse、kl_divergence、またはgdqを選択できます。 デフォルトアルゴリズムは正常です。 詳細な説明については、章3.1.7、6.1、6.2を参照してください。

quantized_methodは、レイヤー共有パラメータの重みを決定するために使用されるレイヤー、チャンネル、グループ{SIZE}をサポートしています。 デフォルトはチャンネルです。 詳細は、章3.1.7、6.1、6.2を参照してください。

optimization_levelはモデルの最適化レベルを変更するために使用され、モデル変換プロセスで使用されるいくつかのまたはすべての最適化ルールをオフにすることができます。 このパラメータのデフォルト値は3で、すべての最適化オプションがオンになります。 値が2または1の場合、一部のモデルの精度に影響を及ぼす可能性のある最適化オプションがオフになります。 値が0の場合、すべての最適化オプションがオフになります。

定量化タイプを指定するには、quantized_dtypeを使用します。 現在、線形非対称的な量子化のための INT8 がサポートされています。デフォルトは 'asymmetric_quantized-8' です。

custom_stringは、モデルの独自の反復のバージョン情報など、RKNNモデルにカスタム文字列情報を追加するために使用されます。 導入時に異なるRKNNモデルに応じて、特別な処理を容易にするRKNN_QUERY_CUSTOM_STRINGをクエリすることでこの情報を得ることができます。 デフォルト値は None です。

dynamic_inputは、動的入力をサポートし、ユーザーが指定した複数の入力形状に応じて動的入力の機能をシミュレートします。 デフォルト値は None です。 詳細は、章4.1.3を参照してください。

rknn.config() の仕様は、<03_RKNN2_Toolkit_Python_API_Reference_V2.5.0" のマニュアルを参照してください。 上記に共通するパラメータのみが記載されています。

コード例:

```text
rknn.config(
    mean_values=[[103.94, 116.78, 123.68]],
    std_values=[[58.82, 58.82, 58.82]],
    quant_img_RGB2BGR=False,
    target_platform='rk3566')
```

### 2.1.3 モデルローディングおよび建物 {#213-model-loading-and-building}

・・・ RKNNオブジェクトの初期化**

この段階では、まずRKNNオブジェクトを初期化する必要があります。これはワークフロー全体の最初のステップです。

RKNN() コンストラクタを使用してRKNNオブジェクトを初期化します。 ユーザーは、パラメータの動詞とverbose_fileに渡すことができます。

動詞パラメータは、画面の詳細なログ情報を表示するかどうかを決定します。

verbose_file パラメータが設定されて、動詞が True の場合、ログ情報は指定されたファイルに書き込まれます。

コード例:

```text
rknn = RKNN(verbose=True, verbose_file='./mobilenet_build.log')
```

2 . モデルローディングインターフェイス**

ユーザーは、対応するロードインターフェイスを使用して、異なるフレームワークからモデルファイルをインポートする必要があります。 RKNN-Toolkit2はカフェ、テソルフロー、TensorFlow Lite、ONNX、PyTorchなどを含むさまざまなロードインターフェイスを提供します。 以下は、各フレームワークのモデルロードインターフェイスへの簡単な導入です。

カフェ モデルローディング インターフェイス:

rknn.load_caffe() インターフェイスを使用して、カフェモデルをロードします。

モデルファイル(.prototxt suffix)パスと重量ファイル(.caffemodel suffix)パスを提供する必要があります。

モデルに複数の入力レイヤーがある場合、入力レイヤー名の順序を指定できます。

コード例:

```text
ret = rknn.load_caffe(model='./mobilenet_v2.prototxt', blobs='./mobilenet_v2.caffemodel')
```

TensorFlowモデルローディングインターフェイス:

rknn.load_tensorflow() インターフェイスを使用して、TensorFlow モデルをロードします。

出力ノード名、入力ノードの入力、出力ノード名など、TensorFlowモデルファイル(.pb suffix)パスをTensorFlowモデルファイル(.pb suffix)に提供する必要があります。

コード例:

```text
ret = rknn.load_tensorflow(tf_pb='./ssd_mobilenet_v1_coco_2017_11_17.pb',
              inputs=['Preprocessor/sub'],
              outputs=['concat', 'concat_1'],
              input_size_list=[[1, 300, 300, 3]])
```

TensorFlow Liteモデルローディングインターフェイス:

rknn.load_tflite() インターフェイスを使用して、TensorFlow Liteモデルをロードします。

テノールフローライトモデルファイル(.tflite suffix)パスを生成する必要があります。

コード例:

```text
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

- ONNXモデルロードインターフェース: - ONNXモデルをロードするために、rknn.load_onnx()インターフェイスを使用します。 - ONNXモデルファイル(.onnxサフィックス)パスを提供する必要があります。

コード例:

```text
ret = rknn.load_onnx(model='./arcface.onnx')
```

DarkNet モデルローディングインターフェイス:

rknn.load_darknet() インターフェイスを使用して、ダークネットモデルをロードします。

DarkNetモデルファイル(.cfg suffix)パスと重量ファイル(.weights suffix)パスを提供する必要があります。

コード例:

```text
ret = rknn.load_darknet(model='./yolov3-tiny.cfg', weight='./yolov3.weights')
```

- PyTorch モデル読み込みインターフェース: - rknn.load_pytorch() インターフェイスを使用して、PyTorchモデルを読み込む。 - PyTorchモデルファイル(.ptサフィックス)パスを提供し、モデルは、トーチスクリプト形式でなければなりません。

コード例:

```text
ret = rknn.load_pytorch(model='./resnet18.pt', input_size_list=[[1, 3, 224, 224]])
```

ユーザーは、モデル変換の正しいさを確保するために、異なるフレームワークからモデルを読み込むために適切なインターフェイスを選択することができます。

3。 RKNNモデルの構築**

元のモデルをロードした後、次のステップは、rknn.build() インターフェイスを介して RKNN モデルを構築することです。 モデルをビルドするときは、ユーザーがクオンタイズを実行するかどうかを選択できます。これにより、モデルサイズを削減し、RKNPUのパフォーマンスを向上させることができます。 rknn.build() インターフェイスのパラメーターは以下の通りです。

do_quantization: このパラメータは、モデルを定量化するかどうかを制御します。 設定はTrue に推奨されます。

dataset: このパラメータは、量子化の校正に使用されるデータセットを指定します。 データセットの形式はテキストファイルです。

dataset.txtの例:

```text
./imgs/ILSVRC2012_val_00000665.JPEG
./imgs/ILSVRC2012_val_00001123.JPEG
./imgs/ILSVRC2012_val_00001129.JPEG
./imgs/ILSVRC2012_val_00001284.JPEG
./imgs/ILSVRC2012_val_00003026.JPEG
./imgs/ILSVRC2012_val_00005276.JPEG
```

コード例:

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
```

### 2.1.4 RKNNモデルのエクスポート {#214-exporting-the-rknn-model}

rknn.build() インターフェイスで RKNN モデルをビルドした後、ユーザーは、後続モデル展開のための rknn.export_rknn() インターフェイスを介して RKNN モデルファイルをエクスポートすることができます。 rknn.export_rknn() インターフェイスのパラメーターは以下の通りです。

export_path:エクスポートされたモデルファイルのパス。

cpp_gen_cfg: このパラメータは、モデルをエクスポートする際にC++の展開例を生成するかどうかを決定します。

コード例:

```text
ret = rknn.export_rknn(export_path='./mobilenet_v1.rknn')
```

変換ワークフローが完了したら、リリース() インターフェイスを呼び出して、RKNN オブジェクトが占有するリソースを解放します。

```text
rknn.release()
```

### 2.1.5 変換結果検証 {#215-conversion-result-verification}

RKNNモデルをエクスポートした後、変換結果を確認することを推奨します。

シミュレータの推論検証: PC上で、 rknn.init_runtime(target=None)( rknn.inference()) を介してシミュレータでモデルに推論を実行し、元のフレームワークの元のモデルの推論結果と出力を比較する(コサイン距離は一貫性をチェックするために使用できる)変換中にエラーが導入されていないことを確認します。

ボード接続の不本検証:開発ボードをUSB経由でPCに接続し、実際のNPUハードウェア上の結果を確認するために、rknn.init_runtime(target=xxx)を介してボード接続された推論を実行します。

注: 精度解析、性能評価、メモリ評価などの詳細な評価方法は、2.3モデル評価を参照してください。

### 2.1.6 モデル転換用具:rknn_convert {#216-model-conversion-tool-rknn_convert}

rknn_convertはRKNN-Toolkit2が提供する一般的なモデル変換ツールのセットです。 上記 API インターフェイスをカプセル化することで、モデルに対応した yml 設定ファイルを編集して、モデルをコマンドで変換する必要があります。 以下は、rknn_convert ツールとサポートされているコマンドパラメーターを使用する方法の例です。

```text
python -m rknn.api.rknn_convert -t rk3588 -i ./model_config.yml -o ./output_path
```

上記のコマンドとパラメーターを使用することで、モデルをRKNN形式に変換し、変換されたモデルを指定された出力パスに保存することができます。 サポートされているコマンドパラメータは、次の通り記述されます。

-i:モデル構成ファイルのパス(.yml)

-o:変換されたモデルの出力パス。

-t: target_platform。 ターゲットプラットフォームは、rv1103、rv1103b、rv1106b、rv1106b、rv1126b、rk2118、rk3562、rk3566、rk3568、rk3576またはrk3588であることができます。

-e:(オプション) ボード接続されたランタイム中にモデルの時間消費とメモリ使用量を評価します。 -e を入力して有効にします。 注: 対応する開発ボードを接続し、正しくtarget_platformを設定してください。そうしないとエラーが報告されます。 複数のデバイスがある場合、 -d パラメータを使用して、デバイス ID を指定します。

-a:(任意) 生成された rknn モデルの精度を評価します。 シミュレータの精度評価を有効にするには、-a "xx1.jpg xx2.jpg" を入力してください。 基板接続精度評価を有効にするには、-d パラメータと一緒に使用します。

-v:(任意)画面に詳細なログ情報を印刷するかどうかを指定します。 -v を入力して印刷モードを有効にします。

-d: (任意) 単一の adb 装置および複数の adb 装置のための -d device_id のために -d を使用して下さい。 クエリー device_id を adb デバイスで。

以下は参照yml構成ファイル(object_detection.yml)です。

```text
models:
   # model output name
   name: object_detection
   # Original model framework
   platform: onnx
   # Model input file path
   model_file_path: ./object_detection.onnx
   # Describe information such as input and output shapes
   subgraphs:
     # model input tensor shape
     input_size_list:
       - 1,3,512,512
     # input tensor name
     inputs:
       - data
     # output tensor name
     outputs:
       - conv6-1
       - conv6-2
       - conv6-3
   # quantification flag
   quantize: true
   # Quantify dataset file path (relative yml path)
   dataset: ./dataset.txt
   configs:
     quantized_dtype: asymmetric_quantized-8
     # rknn.config mean_values
     mean_values: [127.5,127.5,127.5]
     # rknn.config std_values
     std_values: [128.0,128.0,128.0]
     # rknn.config quant_img_RGB2BGR
     quant_img_RGB2BGR: false
     # rknn.config quantized_algorithm
     quantized_algorithm: normal
```

この設定ファイルは、モデル名、元のモデルで使用されるフレームワーク、モデルファイルパス、入力および出力情報、および量子化を実行するためのかどうかなどの詳細な情報を含みます。 ユーザーは、モデルの特定の要件に応じて、対応する設定ファイルを編集できます。

モデル変換設定については、以下の表を参照してください。

表2-1 rknn_convertモデル変換設定パラメータの説明

| パラメータ | 記入項目を記入して下さい |
| --- | --- |
| -名前 | モデル出力名 |
| プラットフォーム | オリジナルモデルのフレームワーク、テンソルフロー、tflite、カフェ、onnx、ピトルチ、ダークネットをサポート |
| -model_file_path | 元のモデルファイルパス、単一モデルファイル入力に適用される例: tensorflow、tflite、onnx、pytorch |
| -量子化 | 量子化を有効にするかどうか |
| -データセット | 量子化データセットファイルパス(yml設定ファイルパスへの相対)。 accuracy_analysisが有効になっている場合、この項目は必須です。 |
| -prototxt_file_path | プラットフォームがカフェの場合、モデルのprototxtファイル |
| -caffemodel_file_path | プラットフォームがカフェの場合、モデルのカフェモデルファイル |
| -darknet_cfg_path | プラットフォームがダークネットの場合、モデルのcfgファイル |
| -darknet_weights_path | プラットフォームが暗くなると、モデルの重みファイル |
| -サブグラフ | 入力や出力形状などの情報記述 特定のフレームワークを除き、このパラメータとサブパラメータは一般的に入力する必要はありません。モデルのデフォルト値は使用されます。 |
| ----input_size_list | 入力テンソル(サブパラメータ)の形状 |
| ----inputsの特長 | (サブパラメータ) 入力テンソルの名前 |
| ----outputsの特長 | (サブパラメータ) 出力のテンソルの名前 |
| -configs | 対応する rknn.config() 設定 |
| ----quantized_dtype | 定量化タイプ。 RKNN_toolkit2:[asymmetric_quantized-8]に設定できます。(サブパラメータ)入力されていない場合は、デフォルト値が使用されます。 |
| ----mean_values | 入力の正規化値を意味します。 単入力RGBモデル(サブパラメータ)、[123.675,116.28,103.53]、複数の入力の場合、例えば[[123,116,103]、 [255,255,255] |
| ----std_values | 入力のstd正規化値。 単入力RGBモデルの場合、例えば(サブパラメータ) [58.395,58.295,58.391]; 複数の入力については、例えば、 [[[127,127]、 [255,255]] |
| ----quant_img_RGB2BGR | 量子化の口径測定のイメージが定量化のためにそれらを荷を積むとき最初にRGBからBGRに変える必要があるかどうか制御して下さい。 デフォルト値は False です |
| ----quantized_algorithm | 定量化アルゴリズム、['normal'、'kl_divergence'、'mmse']、(サブパラメータ)デフォルトから選択可能 |
| ----quantized_method | 定量化方法。 RKNN_toolkit2オプションは['layer', 'channel']、デフォルト(サブパラメータ)はチャンネルです。 |
| ----optimization_level | 最適化レベルを設定します。 デフォルトは3です。つまり、すべてのデフォルト(サブパラメータ)の最適化オプションを使用します。 |
| ----model_pruning | モデルのサイズを小さくするためにモデルをプルーンします。 デフォルトは false に設定します。true に (サブパラメータ) を設定することで、有効 |
| ----quantize_weight | 量子化パラメータが偽の場合、重量を量る量子モデルのサイズ(サブパラメータ)を削減します。 デフォルトは false に設定します。true に設定すると、有効になります。 |
| ----single_core_mode | 単心モデルのみを生成するかどうか、RKNNモデルの容量(サブパラメータ)とメモリ消費量を削減できます。 デフォルト値は False です。 RK3588/RK3576 に現在有効です。 デフォルト値は False です |

### RKNN-Toolkit2の2.1.7定量化機能 {#217-quantization-feature-of-rknn-toolkit2}

RKNN-Toolkit2は、複数の量子化方法と複数の量子化アルゴリズムを提供し、quantized_algorithmおよびquantized_methodパラメータをrknn.config()で選択します。 このセクションでは、一般的に使用されるNormal / MMSE / KL-Divergence量子化アルゴリズムとレイヤー/チャネル量子化方法について説明します。 GDQ量子化アルゴリズムとグループ量子化方法は、 2.2.3 内部数量化プロセスで記述されています。 以下は、これらの量子化アルゴリズムと機能量子化方法を紹介します。

量子化アルゴリズム:

通常の量子化アルゴリズム:モデル機能(feature)の最大値と最小限の浮動小数点値から直接量子化範囲の最大値と最小値を決定します。 機能分布が不均衡なとき、それは高速ですが、悪い実行します。 推奨量子化データセットサイズは、一般的に約20-100画像です。

MMSE量子化アルゴリズム:浮動小数点値間の平均角の損失を最小限に抑え、フローティングポイント値の量子化を定量化することで、量子化精度の損失を一定程度軽減することができます。 バイトフォースの反復を使わず、遅くなりますが、通常は通常のよりも高い精度を実現します。 推奨量子化データセットサイズは、一般的に約20-50画像であり、量子化時間に応じて調整できます。

KL-Divergence 量子化アルゴリズム: モデルの機能の浮動小数点と固定点値を 2 つの分布に抽象化し、境界を調整することにより分布を更新し、クレンジングの類似度を測定することにより、量子化範囲の最大値と最小値を決定する。 通常のものよりもはるかに少ないmmseよりも時間がかかり、いくつかのシナリオ(不均一な機能分布)で良好な改善を達成することができます。 推奨量子化データセットサイズは、一般的に約20-100画像です。

量化方法:

レイヤー量子化方法:同じネットワークレイヤーの全てのチャネルを全体として定量化します。すべてのチャネルは同じ量子化パラメータを共有します。

チャネル量子化方法: 単独で同じネットワーク層の各出力チャネルを定量化します。各チャネルに独自の量子化パラメータがあります。 一般的に、チャンネル方式はレイヤー方式よりも高精度なものとなります。

実際のモデルの量子化効果と要件によると、ユーザーは適切な量子化アルゴリズムと機能量子化方法を選択できます。 量子化の詳細については、第2.2章(モデル定量化)を参照してください。

GDQ定量化アルゴリズム:w4a16とw8a16のみ有効です。 w4a16とw8a16の重み量化精度を効果的に改善できます。 推奨量子化データセットサイズは200以上の画像です。 詳細は、2.2.3.2内部定量アルゴリズムを参照してください。

### 2.1.8 モデル剪定 {#218-model-pruning}

モデルの枝刈りは一般に、非可逆枝刈りと可逆枝刈りの 2 つの方法に分類できます。 RKNN-Toolkit2のモデル枝刈りはロスレス枝刈りであるため、モデルの浮動小数点精度を劣化させることなくモデルサイズと計算量を削減できます。さらに、モデルの量子化精度も向上させることができます。

しかし、全てのモデルは、無損失の剪定に使用できるわけではありません。 ロスレス剪定は、モデルの重みを除去するために、モデルに影響を与えない重みと機能チャネルを削除するためのモデルの軽量化度に基づいており、モデルの剪定設定が有効になった後、モデルのサイズと計算を削減する結果(設定する rknn.config() True への model_pruning パラメータ)、モデルは、モデル変換中に重量の間隔に応じて自動的に剪定されます。

モデルが正常に枝刈りされると、次のように結果が出力されます。

```text
I model_pruning results:

I Weight: -1.12145 MB (-6.9%)

I GFLOPs: -0.15563 (-13.4%)
```

そのうち、重みカットオフ 1.12145 MB (6.9% を占める)、モデル計算は 0.15563 GFLOP (13.4% を占める) 削減されました。

モデルのスパース性が不十分なためにプルーニングが失敗した場合、処理は行われないため (上記の情報も出力されません)、この構成は通常のモデル変換には影響しません。

### 2.1.9 ONNXモデル編集 {#219-onnx-model-editing}

RKNNモデルに改称した後、一部のモデルは冗長なオプスを持つ可能性があります。 冗長リシェイプとトランスポーズのオプスは、RKNNモデルのインプットと出力ノードに存在するのが一般的です。 RKNN-Toolkit2は、ONNXモデルの入力と出力寸法の定義を変更するために使用されるonnx_editインターフェイスを提供します。調整されたonnxモデルは、より良いパフォーマンスでRKNNモデルに変換し、冗長リシェイプを減らして、オプスを転写することができます。

#### 2.1.9.1 インターフェイスの記述 {#2191-interface-description}

使用例：

```text
from rknn.utils import onnx_edit
ret = onnx_edit(model = './concat_block.onnx',
  export_path = './concat_block_edited.onnx',
  inputs_transform = {'k_in': 'a,b,c,d->1,ad,b,c'},
  outputs_transform = {'k_cache': 'a,b,c,d->1,ab,c,d'},
  dataset = './dataset.txt'
)
```

[モデル] には、変更するモデルを入力します。これは必須パラメーターです。

Export_pathは、必要なパラメータである新しいモデルの生成パスに埋めます。

Inputs_transformは入力ノードの変換式辞書で、キーはノード名で、値は変換式です。 空の辞書にオプションのパラメーターとデフォルトを指定します。

Outputs_transformは出力ノードの変換式辞書に埋め込まれます。 空の辞書にオプションのパラメーターとデフォルトを指定します。

データセットは、入力データのパスセットファイルに記入します。 ファイル形式要件は、データセット用の rknn.build インターフェイスの要件と一致しています。 充填後、onnx_editインターフェイスは、モデルの入力と出力定義を調整するだけでなく、データセット内の対応するデータを調節し、新しいモデルの検証や定量化に使用できるexport_pathと同じレベルでディレクトリ内の新しいデータセットデータを生成します。 デフォルトではオプションのパラメータで空です。

#### 2.1.9.2 トランスフォーメーション・フォルマ・デクリプション {#2192-transformation-formula-description}

onnx_edit インターフェイスの inputs_transform および outputs_transform は変換式で満たされる必要があります。 変換式の定義は、einsum 演算子の定義に似ています。 例えば、'a,b,c,d-&gt;1,ad,b,c' 式は、元の寸法を 'a,b,c,d' に変換することを指します。 続いて '1,ad,b,c' になります。 変換式で充填するルールは以下の通りです。

「-&gt;」で区切られた 2 つの文字部分で構成されている必要があります。左側が元の文字の形状、右側が変形後の文字の形状です。

文字の形状に使用できる記号は、[a-z] または ',' '1' のみです。 「1」を除き、他の数値形状文字はサポートされていません。その理由は、同じ数字では転置のコンテキストを決定できないためです。

キャラクター [a-z] は独立して、シーケンシャル関係がないことと見なされます。つまり、'a,b-&gt;b,a' と 'c,a-&gt;a,c' は同じ変換を表します

式の左辺の元の文字の形を「,」でn個に区切ります。 n の数はモデルの寸法と一致する必要があります。たとえば、モデルの入力定義は [32,4,1,64] で、入力文字は 'a,b,c,d' または 'a,b,1,d' になります。

「1」を除く、元の文字形状のすべての記号は、変換後の文字形状に存在する必要があります。たとえば、「a,1,c,d-&gt;ac,d,1」は有効ですが、「a,1,c,d-&gt;ac,1」は無効で、「d」は欠落しています。

変換された文字の形状では、「a,b,c-&gt; a,1,cb,1,1」のように、任意の数の「1」を挿入して次元拡張効果を実現できます。

独自の文字形状により、複数の文字や代入式を使用して形状の分割を表現できます。たとえば、元の入力定義は [32,4,1,64]、'ab,c,d,qk[a=2,k =8]-&gt;aq,cd,1,kb' です。これは、32 を 2x16 に分割し、64 を 8x8 に分割してから、転置および整形操作を実行することを意味します。 「[ ]」の部分を代入式と呼び、複数の式は「,」記号で区切られます。さらに、分割内の特定の文字に値が割り当てられないことも許可されます。このとき、対応する形状は自動的に推測されます。たとえば、割り当て式では a=2 のみが与えられますが、モデルでは ab=32 であることがわかっているため、b=16 が自動的に推論されます。 if 推論された形状例外はエラーを直接報告します。たとえば、ab=32 です。 a=5 が割り当てられている場合、b=6.4 となり、次元は整数である必要があります。この場合、例外エラーがスローされます。

#### 2.1.9.3 トランスフォーメーション・フォルムラ・エクスパンプル {#2193-transformation-formula-example}

3 次元入力を 4 次元入力に変更します: 'a,b,c-&gt;a,b,1,c'

5 次元入力を 4 次元入力に変更します: 'a,b,c,d,e-&gt;ab,c,d,e'

転置(0,3,1,2)演算を実行します: 'a,b,c,d-&gt;a,d,b,c'

いくつかの次元を転置してマージします: 'a,b,c,d-&gt;d,acb,1'

ディメンションの分割、転置、ディメンションのマージ: 'a,bc,de,f[b=2,d=4]-&gt;ab,fe,dc,1'

{% endraw %}
