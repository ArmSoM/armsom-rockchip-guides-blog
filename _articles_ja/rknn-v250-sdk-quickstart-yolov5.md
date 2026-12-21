---
title: RKNN2 V2.5.0 クイックスタート 5:YOLOv5 検出と精度評価
description: RKNN2 V2.5.0 クイックスタート 5:YOLOv5 検出と精度の評価 · RKNN2 V2.5.0
excerpt: RKNN2 V2.5.0 クイックスタート 5:YOLOv5 検出と精度評価
translation_key: rknn-v250-sdk-quickstart-yolov5
slug: rknn-v250-sdk-quickstart-yolov5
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

規模:RKNN2 V2.5.0プラットフォーム参照カバーRK3562、RK3566/3568/3576/3588シリーズおよびRV1126B。 同じ SoC を持つ ArmSoM ボードは、BSP、NPU ドライバーとランタイムのマッチングが必要です。Rockchip EVB パワー、USB またはファームウェアの前提を直接コピーしないでください。 ホストおよびドライバーの条件は次リストされています。 ArmSoM ハードウェア検証は行いません。

中国語と英語のV2.5.0ソースから適応し、セクション番号を保持します。 中国語は中国語の数字を使用しています。英語、ロシア語、ドイツ語は英語のソース図を使用します。 PDF ラップ、テーブルの継続、コードのインデントが復元されます。 出力例はArmSoMテストではありません。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RKNN2 V2.5.0 クイックスタート1:展開フロー、プラットフォーム、SDKリポジトリ](/ja/articles/rknn-v250-sdk-quickstart-deployment-flow/)

[RKNN2 V2.5.0 クイックスタート 2: ハードウェア接続と ADB チェック](/ja/articles/rknn-v250-sdk-quickstart-hardware/)

[RKNN2 V2.5.0 クイックスタート 3: Toolkit, Android/Linux Runtime and compilers](/ja/articles/rknn-v250-sdk-quickstart-environment/)

[RKNN2 V2.5.0 クイックスタート 4: MobileNet 変換と展開](/ja/articles/rknn-v250-sdk-quickstart-mobilenet/)

**RKNN2 V2.5.0 クイックスタート 5:YOLOv5 検出と精度評価**

[RKNN2 V2.5.0 クイックスタート 6: Docker, スタートアップの問題と参照](/ja/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

### 4.2 オブジェクト検出例を実行 {#42-run-the-object-detection-example}

オブジェクト検出モデルの変換、オンボード実行、ボード展開、精度評価などをご紹介する例としてYOLOv5モデルを説明します。 例は、yolov5 ディレクトリーにあります。

#### 4.2.1 モデルを変換する {#421-convert-the-model}

rknn_model_zoo/examples/yolov5/modelディレクトリに切り替えて、download_model.shスクリプトを実行します。 このスクリプトは、利用可能なYOLOv5 ONNXモデルをダウンロードして、現在のモデルディレクトリに格納します。 以下のコマンドを参照してください。

```text
# Switch to the rknn_model_zoo/examples/yolov5/model directory
cd Projects/rknn_model_zoo/examples/yolov5/model

# Run the download_model.sh script to download the yolov5 ONNX model
# For example, the downloaded ONNX model is stored at model/yolov5s_relu.onnx
./download_model.sh
```

rknn_model_zoo/examples/yolov5/python ディレクトリに切り替えて、convert.py スクリプトを実行します。このスクリプトは元の ONNX モデルを RKNN モデルに変換します。次のコマンドを参照してください。

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the convert.py script to convert the original ONNX model to RKNN format
# Usage: python convert.py model_path [rk3566|rk3588|rk3562] [i8/fp] [output_path]
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
```

i8 が 8 ビットの量子化が可能になる場所。 変換が完了すると、対応する .rknn モデルファイルがモデルディレクトリに生成されます。

#### 4.2.2 RKNN Python デモを実行 {#422-run-the-rknn-python-demo}

RKNN Python Demo は、開発ボード上のデバッグで YOLOv5 モデルを実行します。 rknn_model_zoo/examples/yolov5/pythonディレクトリに切り替えて、yolov5.pyスクリプトを実行します。

```text
# Run the yolov5.py script to run the yolov5 model on the board
# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform} --img_show

# If the --img_show parameter is included, the result image will be displayed
# Note: Here, the example is for the rk3588 platform. If using a different board, modify the platform type in the command accordingly
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_show

# If you want to run the original onnx model on the computer first, you can use the following command
# Usage: python yolov5.py --model_path {onnx_model} --img_show
python yolov5.py --model_path ../model/yolov5s_relu.onnx --img_show
```

スクリプトの実行が成功すると、出力情報は以下のようになります。 この文脈では、予測されたカテゴリ「クラス」フィールドは、"スコア"は自信のスコアです。"(xmin、ymin)"は、検出ボックスの左上隅の座標であり、「(xmax、ymax)"は、検出ボックスの右下隅の座標です。

```text
# class @ (xmin, ymin, xmax, ymax) score
person @ (209 244 286 506) 0.884
person @ (478 238 559 526) 0.868
person @ (110 238 230 534) 0.825
bus @ (94 129 553 468) 0.705
person @ (79 354 122 516) 0.339
```

デフォルト入力イメージはモデル/bus.jpgで、結果画像は以下に示す通りです。

![英語版のソースコード・PDF 27](/assets/images/rknn-v250/sdkquick/en/p027-figure-01.webp)

*英語のソース図・PDF 27*

図4-1 RKNN Pythonデモの可視化結果

#### 4.2.3 RKNN Cデモを実行 {#423-run-the-rknn-c-demo}

RKNN C デモを実行するには、まず C/C++ ソースコードを実行ファイルに変換し、ボードにプッシュして最後にボード上で実行する必要があります。 コンパイルする前に、コンパイルツールを最初にインストールします(セクション3.4):ANDROID_NDK_PATHをAndroidボード用のbuild-android.shスクリプトの先頭に置きます。または、GCC_COMPILERはLinuxボード用のbuild-linux.shスクリプトの先頭で設定します。 ビルドスクリプトのパラメーターについては、各例のディレクトリにある README.md を参照してください。

・・・ 編集**

```text
# Board running on the Android system
# Note: configure ANDROID_NDK_PATH at the beginning of the build-android.sh script
cd Projects/rknn_model_zoo
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5

# Board running on the Linux system
# Note: configure GCC_COMPILER at the beginning of the build-linux.sh script
cd Projects/rknn_model_zoo
./build-linux.sh -t rk3588 -a aarch64 -d yolov5
```

2 . ボードにファイルをプッシュ**

コンパイル後、実行ファイルはインストールディレクトリの下のrknn_yolov5_demoフォルダにあります。

```text
# Board running on the Android system
adb root
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo /data/

# Board running on the Linux system
adb push install/rk3588_linux_aarch64/rknn_yolov5_demo /userdata/
```

3。 ボード上のデモを実行**

```text
# Switch to the board
adb shell

# Switch to the rknn_yolov5_demo directory
# /data/rknn_yolov5_demo for Android, /userdata/rknn_yolov5_demo for Linux
cd /userdata/rknn_yolov5_demo

# Set the library dependency environment
export LD_LIBRARY_PATH=./lib

# Run the executable file
# Usage: ./rknn_yolov5_demo <model_path> <input_path>
./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg
```

デフォルトでは、出力イメージは、rknn_yolov5_demo/out.png パスで保存されます。 基板からローカルマシンまで引き出すために、アdb ツールを使うことができます。 ローカルコンピューター端末では、次のコマンドを実行します。

```text
# Pull to the local current directory
adb pull /userdata/rknn_yolov5_demo/out.png .
```

出力イメージは次のとおりです。

![英語版のソースコード・PDF 29](/assets/images/rknn-v250/sdkquick/en/p029-figure-01.webp)

*英語のソース図・PDF 29*

図4-2 RKNN Cデモの可視化結果

最初の実行では、デモが正常に終了し、.png を生成することだけを確認する必要があります。 実際の検出結果は、モデルバージョン、入力イメージ、ランタイム環境により異なる場合があります。

#### 4.2.4 データセットの正確さの評価(任意) {#424-dataset-accuracy-evaluation-optional}

rknn_model_zoo/datasets ディレクトリは、データセットを精度評価用に格納します。 まずは評価データセットをダウンロードして、このディレクトリに保存する必要があります。 例えば、YOLOv5モデルでは、COCOデータセットのダウンロードが必要です。 rknn_model_zoo/datasets/COCOCO ディレクトリに切り替えて、download_eval_dataset.py スクリプトを実行します。 このスクリプトは、val2017 のデータセットをダウンロードして、現在の COCO ディレクトリに格納します。 以下のコマンドを参照してください。

```text
# Switch to the rknn_model_zoo/datasets/COCO directory
cd Projects/rknn_model_zoo/datasets/COCO

# Run the download_eval_dataset.py script to download the COCO dataset
python download_eval_dataset.py
```

データセットの精度評価を行う場合は、-coco_map_test パラメータとデータセットパス --img_folder を指定する必要があります。 以下のコマンドを参照してください。

```text
# Please install pycocotools first
pip install pycocotools

# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the yolov5.py script
python yolov5.py \
    --model_path ../model/yolov5s_relu.rknn \
    --target rk3588 \
    --img_folder ../../../datasets/COCO/val2017 \
    --coco_map_test
```

注:モデルレベルの精度解析(フローティングポイントモデルレイヤーのそれらと定量モデルの推論結果を比較)では、RKNN-Toolkit2のrknn.accuracy_analysis()インタフェースを使用します。 詳細は、RKNN2 SDK開発ガイドの「モデル精度解析」セクションを参照してください。

{% endraw %}
