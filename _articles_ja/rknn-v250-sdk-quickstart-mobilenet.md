---
title: 'RKNN2 V2.5.0 クイックスタート 4: MobileNet の変換と展開'
description: 'RKNN2 V2.5.0 クイックスタート 4: MobileNet の変換と展開 · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 クイックスタート 4: MobileNet の変換と展開'
translation_key: rknn-v250-sdk-quickstart-mobilenet
slug: rknn-v250-sdk-quickstart-mobilenet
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

**RKNN2 V2.5.0 クイックスタート 4: MobileNet 変換とデプロイメント**

[RKNN2 V2.5.0 クイックスタート 5:YOLOv5 検出と精度評価](/ja/articles/rknn-v250-sdk-quickstart-yolov5/)

[RKNN2 V2.5.0 クイックスタート 6: Docker, スタートアップの問題と参照](/ja/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

## 4. . サンプルモデルの実行 {#4-run-example-models}

この章では、MobileNet(画像分類)とYOLOv5(オブジェクト検出)の2つの例を使用して、「モデルをゲット→ボード上で実行→コンパイルして展開→ボード上で実行→実行→結果をチェック」の最小限のクローズループを実証します。 完全なモデル変換設定、定量化方法、精度/性能/記憶評価、API呼び出しシーケンスについては、RKNN2 SDK開発ガイドドキュメントを参照してください。

### 4.1 画像の分類例を実行 {#41-run-the-image-classification-example}

このセクションでは、画像分類モデルの変換、オンボードの実行、およびボードの展開について紹介する例として MobileNet モデルを説明します。 たとえば、例/mobilenet ディレクトリに

#### 4.1.1 変換モデル {#411-convert-the-model}

rknn_model_zoo/examples/mobilenet/model ディレクトリに切り替えて、MobileNet ONNX モデルをダウンロードするために、download_model.sh スクリプトを実行します。

```text
# Switch to the rknn_model_zoo/examples/mobilenet/model directory
cd Projects/rknn_model_zoo/examples/mobilenet/model

# Download the mobilenetv2-12.onnx model
./download_model.sh
```

rknn_model_zoo/examples/mobilenet/pythonディレクトリに切り替えて、mobilenet.pyスクリプトを実行します。 このスクリプトは、ONNXモデルをRKNNモデルに変換します。

```text
# Switch to the rknn_model_zoo/examples/mobilenet/python directory
cd Projects/rknn_model_zoo/examples/mobilenet/python

# Usage: python mobilenet.py --model <onnx_model> --target <TARGET_PLATFORM> [--dtype <i8/fp>]
# Note: Here, the example is for the rk3588 platform. If using a different board, modify the platform type in the command accordingly
python mobilenet.py --model ../model/mobilenetv2-12.onnx --target rk3588
```

--dtype が省略された場合、i8 (8-bit の量子化) にデフォルト値を設定し、fp は量子化を意味しません。 変換後、このコマンドは開発ボードを接続せずにPCシミュレータに直接侵入します。 変換されたモデルは、デフォルトでexamples/mobilenet/model/mobilenet_v2.rknnとして保存されます。

#### 4.1.2 RKNN Pythonデモを実行 {#412-run-the-rknn-python-demo}

シミュレーターの推論: --npu_device_test 変数なしで、推論は PC のシミュレータで動きます。 コマンドは、ボードなしで迅速な検証に適したセクション4.1.1と同じです。

オンボードの実行: オンボードのデバッグを介してボード上の不当を実行する --npu_device_test パラメータを追加します。

```text
python mobilenet.py --model ../model/mobilenetv2-12.onnx --target rk3588 --npu_device_test
```

スクリプトの実行が成功すると、TOP5 の分類結果は次のようになります。

```text
-----TOP 5-----
[494] score=0.990035 class=n03017168 chime, bell, gong
[469] score=0.003907 class=n02939185 caldron, cauldron
[653] score=0.001089 class=n03764736 milk can
[747] score=0.000945 class=n04023962 punching bag, punch bag, punching ball,
punchball
[442] score=0.000712 class=n02825657 bell cote, bell cot
```

四角括弧の値は、クラスインデックス、スコアは自信スコアであり、クラスはクラス名です。

#### 4.1.3 RKNN Cデモを実行 {#413-run-the-rknn-c-demo}

RKNN C デモを実行するには、まず C/C++ ソースコードを実行ファイルに変換し、ボードにプッシュして最後にボード上で実行する必要があります。 コンパイルする前に、コンパイルツールを最初にインストールします(セクション3.4):ANDROID_NDK_PATHをAndroidボード用のbuild-android.shスクリプトの先頭に置きます。または、GCC_COMPILERはLinuxボード用のbuild-linux.shスクリプトの先頭で設定します。 ビルドスクリプトのパラメーターについては、各例のディレクトリにある README.md を参照してください。

・・・ 編集**

```text
# Board running on the Android system
# Note: configure ANDROID_NDK_PATH at the beginning of the build-android.sh script
cd Projects/rknn_model_zoo
./build-android.sh -t rk3588 -a arm64-v8a -d mobilenet

# Board running on the Linux system
# Note: configure GCC_COMPILER at the beginning of the build-linux.sh script
cd Projects/rknn_model_zoo
./build-linux.sh -t rk3588 -a aarch64 -d mobilenet
```

2 . ボードにファイルをプッシュ**

コンパイル後、実行ファイルはインストールディレクトリの下のrknn_mobilenet_demoフォルダにあります。

```text
# Board running on the Android system
adb root
adb push install/rk3588_android_arm64-v8a/rknn_mobilenet_demo /data/

# Board running on the Linux system
adb push install/rk3588_linux_aarch64/rknn_mobilenet_demo /userdata/
```

3。 ボード上のデモを実行**

```text
# Switch to the board
adb shell

# Switch to the rknn_mobilenet_demo directory
# /data/rknn_mobilenet_demo for Android, /userdata/rknn_mobilenet_demo for Linux
cd /userdata/rknn_mobilenet_demo

# Set the library dependency environment
export LD_LIBRARY_PATH=./lib

# Run the executable file
# Usage: ./rknn_mobilenet_demo <model_path> <input_path>
./rknn_mobilenet_demo model/mobilenet_v2.rknn model/bell.jpg
```

出力は、セクション4.1.2と同じTOP5フォーマットです。

{% endraw %}
