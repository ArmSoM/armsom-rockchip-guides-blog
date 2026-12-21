---
title: RV1103/RV1106 RKNN クイックスタート 4:YOLOv5変換、Python、C 展開
description: RV1103/RV1106 RKNN クイックスタート 4:YOLOv5変換、Python、C 展開・RKNN2 V2.5.0
excerpt: RV1103/RV1106 RKNN クイックスタート 4:YOLOv5変換、Python、C 展開
translation_key: rknn-v250-rv1106-yolov5
slug: rknn-v250-rv1106-yolov5
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- RV1103
- RV1106
- 最小限のランタイム
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RKNN2 V2.5.0 RV1103/RV1103B/RV1106/RV1106Bのクイックスタートのためのプラットホームの参照、一致板SDK、RKNPU2のドライバーおよびlibrknnmrt.soを使用して。 対応するArmSoMボードが確認されていません。 ソースLinux 5.10.160ログと推論出力は、ArmSoMのハードウェアテストではなく、例です。 実際のボードBSPに対して、電源、接続、ドライバーを確認します。

出典: 現地の中国と英語V2.5.0 PDF 中国語は中国語のテキストと数字を使用しています。英語、ロシア語、ドイツ語は英語のソースを使用します。 技術的な章、コマンド、テーブルはすべて保持されます。PDF行ラップとディレクトリツリーのインデントは復元されます。 サンプルログの古いドライバは推奨バージョンではありません。 下記のソースの推奨事項を参照してください。 未導入のダウンロードと、実際のSDKに対するピップのインストールをチェックします。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RV1103/RV1106 RKNN クイックスタート1:展開フロー、プラットフォーム、リポジトリ](/ja/articles/rknn-v250-rv1106-deployment-flow/)

[RV1103/RV1106 RKNN クイックスタート 2: ハードウェア接続とデバイスチェック](/ja/articles/rknn-v250-rv1106-hardware/)

[RV1103/RV1106 RKNN クイックスタート 3:ホスト環境とミニランタイム](/ja/articles/rknn-v250-rv1106-host-runtime/)

**RV1103/RV1106 RKNN クイックスタート 4:YOLOv5 変換, Python と C の展開**

[RV1103/RV1106 RKNN クイックスタート 5: Docker, 初回実行の問題と参照](/ja/articles/rknn-v250-rv1106-docker-faq/)

{% raw %}

## 4. . 第一次一般モデルの実行 {#4-run-the-first-general-model}

この章では、RV1106とYOLOv5をモデル取得、RKNNモデル変換、Pythonオンボードの推論、C/C++基板側の展開を完了するための例として利用しています。

注意: パラメータと使用方法は、モデル動物園の一例と異なる場合があります。 対応する例のディレクトリにあるREADME.md に従ってください。

### 4.1 事例とモデルの取得 {#41-obtain-the-example-and-model}

RKNN Model Zoo は、一般的なモデルのコードを提供します。 プロジェクトディレクトリ構造は次の通りです。

```text
rknn_model_zoo
├── 3rdparty # Third-party libraries
├── datasets # Datasets
├── examples # Example code
├── utils # Common utilities, such as file operations and drawing
├── build-android.sh # Build script for Android development boards
├── build-linux.sh # Build script for Linux development boards
└── ...
```

YOLOv5を例に挙げる:

```text
rknn_model_zoo
├── examples
│   └── yolov5
│       ├── cpp # C/C++ example code
│       ├── model # Models, test images, and other files
│       ├── python # Model conversion script and Python example code
│       └── README.md
└── ...
```

モデルディレクトリに切り替えて、download_model.shを実行してYOLOv5 ONNXモデルをダウンロードします。

```text
cd Projects/rknn_model_zoo/examples/yolov5/model

# Download the yolov5 ONNX model
# Example download result: model/yolov5s_relu.onnx
./download_model.sh
```

### 4.2 モデルを変換する {#42-convert-the-model}

YOLOv5 Python の例ディレクトリに切り替えて、convert.py を使って ONNX モデルを RKNN モデルに変換します。

```text
cd Projects/rknn_model_zoo/examples/yolov5/python

# Usage: python convert.py model_path [rv1103|rv1103b|rv1106|rv1106b] [i8/fp] [output_path]
python convert.py ../model/yolov5s_relu.onnx rv1106 i8 ../model/yolov5s_relu.rknn
```

注意: RV1103/RV1106 で生成される RKNN モデルは、RV1103B/RV1106B と共有できません。 別の開発ボードを使用する場合は、そのコマンドのプラットフォームパラメータを以下のように変更します。

### 4.3 RKNN Pythonデモを実行 {#43-run-the-rknn-python-demo}

RKNN Python Demo は、オンボードデバッグを介して、ボード上で変換された YOLOv5 RKNN モデルを実行できます。

```text
cd Projects/rknn_model_zoo/examples/yolov5/python

# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform} --img_show
# --img_show displays the result image
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rv1106 --img_show
```

元のONNXモデルをコンピュータ上で最初に実行したい場合は、次のコマンドを実行します。

```text
python yolov5.py --model_path ../model/yolov5s_relu.onnx --img_show
```

デフォルト入力イメージはモデル/バス.jpg です。 出力は以下に示します:

![英語版のソースコード・PDF 22](/assets/images/rknn-v250/rv1106/en/p022-figure-01.webp)

*英語のソース図・PDF 22*

図4-1 RKNN Python デモ出力イメージ

Pythonデモが不本意をうまく完了すると、基本モデル変換、ADB接続、rknn_server、およびボードサイドミニランタイムパスが検証されています。

### 4.4 RKNN Cデモをコンパイルし、展開する {#44-compile-and-deploy-the-rknn-c-demo}

PythonデモとCデモは、同じ変換されたRKNNモデルを使用するので、セクション4.1と4.2は繰り返す必要はありません。

完全な RKNN C デモを実行するには、C/C++ ソースコードを実行可能にコンパイルし、実行可能、モデル、テストイメージ、および依存ライブラリをボードにプッシュします。

#### 4.4.1 編集 {#441-compilation}

アームフアーキテクチャでLinuxを実行しているRV1106を例に挙げます。 RV1103/RV1103BはLinux開発ボードです。

build-linux.shを実行する前に、ローカルGCCのクロスコンピラーパスを指定します。 build-linux.shの先頭に次の行を追加します。

```text
GCC_COMPILER=Projects/arm-rockchip831-linux-uclibcgnueabihf/bin/arm-rockchip831-linux-uclibcgnueabihf
```

コンパイル:

```text
cd Projects/rknn_model_zoo

# Usage: ./build-linux.sh -t <target> -a <arch> -d <build_demo_name> [-b <build_type>] [-m]
# -t : target (rv1103/rv1106); rv1103b/rv1106b and rv1103/rv1106 can share code other than models
# -a : arch (aarch64/armhf)
# -d : demo name, corresponding to a subdirectory under examples, such as yolov5 or mobilenet
# -b : build_type(Debug/Release)
# -m : enable address sanitizer; build_type must be set to Debug
./build-linux.sh -t rv1106 -a armhf -d yolov5
```

#### 4.4.2 ボードにファイルを押します {#442-push-files-to-the-board}

コンパイル後、rknn_model_zoo でインストールフォルダが生成されます。 実行可能、依存ライブラリ、モデル、テストイメージが含まれています。 ディレクトリ構造は、次のものと同じです。

```text
install
└── rv1106_linux_armhf
    └── rknn_yolov5_demo
        ├── lib
        ├── model
        └── rknn_yolov5_demo
```

デモディレクトリ全体をボードにプッシュします。

```text
cd Projects/rknn_model_zoo

# For different models and platforms, select the corresponding path under install
adb push install/rv1106_linux_armhf/rknn_yolov5_demo /data/
```

### 4.5 ボード上で実行し、出力を検証 {#45-run-on-the-board-and-verify-the-output}

ボードを入力し、実行可能を実行します。

```text
adb shell

cd /data/rknn_yolov5_demo/

# Set the dependency library environment
export LD_LIBRARY_PATH=/data/rknn_yolov5_demo/lib

# Usage: ./rknn_yolov5_demo <model_path> <input_path>
./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg
```

デフォルトでは、出力イメージはrknn_yolov5_demo/out.pngとして保存されます。 コンピュータ上で以下のコマンドを実行して結果を引き出す:

```text
adb pull /data/rknn_yolov5_demo/out.png .
```

出力イメージは以下に示します:

![英語版のソースコード・PDF 25](/assets/images/rknn-v250/rv1106/en/p025-figure-01.webp)

*英語のソース図・PDF 25*

図4-2 RKNN C デモ出力イメージ

out.png が生成され、正常にプルされた場合、C/C++ コンパイル、ファイル展開、ミニランタイムローディング、およびボードサイドのインフェレンスの最初の検証が完了します。

### 4.6 データセットの正確さの評価(任意) {#46-dataset-accuracy-evaluation-optional}

rknn_model_zoo/datasets ディレクトリは、データセットを精度評価用に保存するために使用されます。 YOLOv5では、COCOCO検証データセットを最初にダウンロードします。

```text
cd Projects/rknn_model_zoo/datasets/COCO

# Download the val2017 dataset
python download_eval_dataset.py
```

データセットの精度評価を行うには、pycocotools をインストールし、-coco_map_test と --img_folder を使用して評価モードとデータセットパスを指定してください。

```text
pip install pycocotools

cd Projects/rknn_model_zoo/examples/yolov5/python

python yolov5.py \
    --model_path ../model/yolov5s_relu.rknn \
    --target rv1106 \
    --img_folder ../../../datasets/COCO/val2017 \
    --coco_map_test
```

{% endraw %}
