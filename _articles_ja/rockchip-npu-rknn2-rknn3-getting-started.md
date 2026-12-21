---
title: ArmSoM NPU 開発入門：RK3588・RK3576・RK3572 の RKNN2 と RKNN3
description: Sige7、CM5、Zero5 向けの NPU 開発を解説。RKNN2/RKNN3 の選択から YOLO 実行、Android JNI、ゼロコピー、RK3572 のローカル LLM 連携まで学べます。
evidence_label: プラットフォーム参考資料
excerpt: Sige7、CM5、Zero5 向けの NPU 開発を解説。RKNN2/RKNN3 の選択から YOLO 実行、Android JNI、ゼロコピー、RK3572 のローカル LLM 連携まで学べます。
translation_key: rockchip-npu-rknn2-rknn3-getting-started
slug: rockchip-npu-rknn2-rknn3-getting-started
lang: ja
date: '2026-11-17'
author: ArmSoM
category: ai
products: []
reference_products:
- Sige7
- AIM7
- LM7
- CM5
- Sige5
tags:
- RKNN2
- RKNN3
- RK3588
- RK3576
- RK3572
- NPU
- Android
- ArmSoM
- Zero5
content_type: platform-reference
image: /assets/npu-rknn2-rknn3/route-en.webp
social_image: /assets/npu-rknn2-rknn3/route-en.webp
social_image_alt: RK3588・RK3576 は RKNN2、RK3572 は RKNN3
last_modified_at: '2026-12-01'
---

**推論を実行するチップに合わせてソフトウェアを選びます。RK3588/RK3588S と RK3576 は RKNN-Toolkit2、RK3572 は RKNN3-Toolkit を使用します。** RK3588 ホストに RK1820/RK1828 コプロセッサーを接続する場合、RKNN3 が担当するのは外部アクセラレーターです。ホスト内蔵 NPU は引き続き RKNN2 を使用します。

ArmSoM は、小型エッジ AI 機器向けに、RK3572 を搭載する **Zero5** を開発しています。Raspberry Pi Zero のフォームファクターを目指す製品であり、本記事の RKNN3 手順は Zero5 向けのモデルやアプリケーションを計画する際にも役立ちます。

本記事では、スタックの選択、ボードの確認、独立した開発環境の作成、参照モデルの実行、アプリへの組み込みを順に説明します。対象バージョンは RKNN-Toolkit2 2.5.0 と RKNN3-Toolkit 1.2.0。ホスト側のコマンドは Ubuntu x86_64 と Python 3.10 を前提とします。

> 対象範囲：Sige7、AIM7、LM7 などの RK3588 製品、CM5、Sige5 などの RK3576 製品を利用する開発者向けのプラットフォーム解説です。RK3572 の手順は公式 SDK に基づきます。ボードの OS イメージ、カーネルドライバー、Runtime は別途対応を確認してください。資料とサンプルコードを照合しており、ArmSoM 実機での推論性能測定を報告するものではありません。

![推論を行うチップに応じて RKNN2 または RKNN3 を選択](/assets/npu-rknn2-rknn3/route-en.svg)

## 1. パッケージを入れる前にスタックを選ぶ

| 構成要素 | RKNN2 | RKNN3 |
| --- | --- | --- |
| 本記事の主な対象 | RK3588/RK3588S、RK3576。公式一覧には RK3566/3568、RK3562、一部の RV シリーズ、RK2118 も含まれます | RK3572。RK1820/RK1828 はコプロセッサーとして動作 |
| PC の変換ツール | RKNN-Toolkit2 | RKNN3-Toolkit |
| Runtime ライブラリ | `librknnrt.so` | `librknn3_api.so`。RK3572 のネイティブ実行では `librknn3_api_native.so` も使用 |
| ボード接続デバッグ | `rknn_server` | RK3572 は `rknn3-server`、RK182X の通信には `rknn3_transfer_proxy` |
| ボード上の Python | RKNN-Toolkit-Lite2 | RKNN3-Toolkit Lite |
| 以下のサンプルで扱うファイル | `.rknn` | `.rknn` と、同じ変換で生成した `.weight` |
| 大規模言語モデル | 独立した RKNN-LLM SDK | RKNN3 の LLM ワークフローと `rkllm3-server`。モデルとプラットフォームの対応確認が必要 |

両 Toolkit のサンプルには `from rknn.api import RKNN` が登場します。しかし、**インポート文や拡張子が同じでも、モデル形式や Runtime に互換性があるとは限りません。** Toolkit 系統や対象チップを変更する際は、元のモデルから変換し直します。`.rknn` のファイル名を変えるだけでは移行できません。対応状況はリリースごとの公式一覧で確認してください：[RKNN2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf)、[RKNN3](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191)。

| ArmSoM 製品 | 内蔵 NPU の系統 | 開発前に確認すること |
| --- | --- | --- |
| [Sige7](https://www.armsom.org/sige7)、[AIM7](https://www.armsom.org/aim7)、[LM7](https://www.armsom.org/lm7) | RK3588 → RKNN2 | ボードやキャリア、電源と冷却、OS イメージ、ドライバー |
| [CM5](https://www.armsom.org/cm5)、[Sige5](https://www.armsom.org/sige5) | RK3576 → RKNN2 | モジュールとキャリアのリビジョン、カメラ入力、SDK、実装方法 |
| [ArmSoM Zero5 の製品計画](/ja/articles/rockchip-rk3572-armsom-zero-preview/) | RK3572 → RKNN3 | 小型エッジ AI 向けの先行開発。構成と OS 対応は正式な製品資料で確認 |

製品の仕様は [Sige7 のドキュメント](https://docs.armsom.org/armsom-sige7)と [CM5 のドキュメント](https://docs.armsom.org/armsom-cm5)をご確認ください。RK3588 のイメージ内に `librknn3_api.so` があっても、それは外部 RK182X 向けかもしれません。このライブラリの存在だけで内蔵 NPU の系統が変わるわけではありません。

## 2. 変換、接続評価、単体実行を分ける

![モデル変換、ボード接続評価、ボード上での単体実行という三段階](/assets/npu-rknn2-rknn3/workflow-en.svg)

| 段階 | 実行場所 | 確認する成果 |
| --- | --- | --- |
| 変換 | 選択した Toolkit 用の PC 環境 | 対象プラットフォーム、入力形式、前処理、キャリブレーションデータ、出力モデル |
| 接続評価 | PC と開発ボード | この実行モードに必要な通信部品を使い、実際の対象チップで出力を検証 |
| 単体実行 | ボード上の Runtime/C++ または Lite Python | アプリ自身がモデル、入力、出力、リソースの寿命を管理 |

`rknn_server` は RKNN2 の接続デバッグ用プロキシであり、最終的なアプリそのものではありません。単体の C/C++ アプリは Runtime を直接呼びます。PC 用デバッグサービスが常駐していないことだけでは、実装の失敗とは判断できません。RKNN3 でも接続実行とローカル実行を区別します。

まず入力画像を一枚に固定して動かします。その後にカメラ、デコーダー、ネットワーク、スレッドを加えると、モデルの問題を撮影、色順序、リサイズ、メモリーコピーの問題から切り分けやすくなります。

## 3. Android ボードの状態を先に確認する

開発ホストから以下の読み取り専用コマンドを実行します。Linux ボードでは SSH で対応する `/usr/lib`、`/usr/bin` などを確認してください。Android の `/vendor` パスは、一般的な Linux の共通パスではありません。

```bash
adb devices
adb shell getprop ro.board.platform
adb shell uname -m
adb shell 'ls -l /vendor/lib64/librknn* /vendor/bin/rknn* /dev/rknpu* /dev/dri/renderD*'
adb shell 'cat /sys/kernel/debug/rknpu/version'
```

最後のコマンドは debugfs の未マウント、権限不足、BSP ごとのパスの違いによって失敗することがあります。デバイスノードも `/dev/rknpu` や特定の `renderD` 番号とは限りません。ドライバーログ、ファームウェア資料、実際の列挙結果を合わせて判断します。推測したパスがないだけでは NPU の不在を意味しません。

ボードとキャリアのリビジョン、イメージの入手元、カーネル、NPU ドライバー、Runtime、Toolkit のバージョンを記録します。同一 SDK リリースに含まれる構成を優先してください。異なるリリースを組み合わせる場合は互換性資料を確認します。すべてのバージョン番号が常に完全一致しなければならない、という一般則にはしません。

## 4. RK3588 / RK3576：RKNN2 の基本手順

### 4.1 リポジトリと Python 環境を用意する

公式の [Toolkit2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) と [Model Zoo](https://github.com/airockchip/rknn_model_zoo/tree/837db8e992815ff8647eadb709f07067f4bc3a71)、または同等の完全な SDK ディレクトリを、それぞれ `~/Projects/rknn-toolkit2`、`~/Projects/rknn_model_zoo` に置きます。既存 SDK の版が一致していれば再ダウンロードは不要です。Python 3.10 と venv が利用できることを確認してください。

```bash
python3.10 -m venv ~/venvs/armsom-rknn2
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn-toolkit2/rknn-toolkit2
python -m pip install -r packages/x86_64/requirements_cp310.txt
python -m pip install packages/x86_64/rknn_toolkit2-2.5.0-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn-toolkit2'))"
```

対象リリースの依存パッケージを入れてから、対応する wheel をインストールします。`cp310` は Python 3.8 用ではなく、x86_64 ホスト用 wheel は aarch64 ボード用ではありません。ここでは venv を使いますが、Conda でも環境を分離できます。

### 4.2 接続デバッグが必要なときに rknn_server を起動する

まずファームウェアが既にサービスを起動していないか確認します。サービスがなく、シェルから NPU を使える開発イメージの場合は、SDK の Android arm64 バイナリを一時ディレクトリへ転送できます。エラーを確認しやすいよう、別の端末でフォアグラウンド実行します。

```bash
cd ~/Projects/rknn-toolkit2
adb push rknpu2/runtime/Android/rknn_server/arm64/rknn_server /data/local/tmp/rknn_server
adb shell 'chmod +x /data/local/tmp/rknn_server'
adb shell /data/local/tmp/rknn_server
```

この端末を開いたまま、別の端末から PC 推論を実行します。一時ディレクトリへの配置は、ライブラリ不足、デバイス権限、SELinux の問題を解消しません。失敗した層を調べてください。製品版では BSP ビルドで必要な部品と起動設定を組み込みます。読み取り専用の `/vendor` への書き込みやセキュリティ無効化を標準手順にはしません。

### 4.3 YOLOv5 で最初の対象を検証する

公式 Model Zoo の `yolov5s_relu.onnx` を使います。変換前に `datasets/COCO/coco_subset_20.txt` と、それが参照する画像がそろっているか確認してください。少量のサンプルデータは出発点であり、製品では実際の入力を代表するデータが必要です。[サンプルと引数](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov5/README.md)

```bash
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn_model_zoo/examples/yolov5/model
bash download_model.sh
cd ../python
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_save
```

`i8` は量子化を有効にします。画面のないホストでは `--img_save` を使い、`--img_show` は表示環境がある場合に使います。CM5/Sige5 の RK3576 を対象にする場合、**変換と推論の両方**の対象を変更し、出力名も分けます。

```bash
python convert.py ../model/yolov5s_relu.onnx rk3576 i8 ../model/yolov5s_relu_rk3576.rknn
python yolov5.py --model_path ../model/yolov5s_relu_rk3576.rknn --target rk3576 --img_save
```

正常終了、入力画像に合うクラス、保存された結果画像、ログ内の対象チップとバージョンを確認します。ここでは ArmSoM の FPS や遅延測定値を示していません。続きは [C/C++ 実装](/ja/articles/rknn-v250-sdk-guide-c-deployment/)または [Lite2 によるボード実行](/ja/articles/rknn-v250-sdk-guide-lite-deployment/)をご覧ください。

### 4.4 ボード上で C++ アプリを単体実行する

接続評価の次は、同じモデルを Android arm64 デモで実行して Runtime の直接呼び出しを確認します。SDK が対応する Android NDK と CMake を用意し、`ANDROID_NDK_PATH` を設定します。以下は開発ホストで実行します。ボード側には対応するドライバー、ライブラリ、実行権限が必要です。

```bash
cd ~/Projects/rknn_model_zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo /data/local/tmp/
adb shell 'cd /data/local/tmp/rknn_yolov5_demo && LD_LIBRARY_PATH=./lib ./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg'
adb pull /data/local/tmp/rknn_yolov5_demo/out.png .
```

取得した `out.png` を前の試験と比較し、クラス、枠の位置、前処理を確認します。CM5/Sige5 向けに変える場合、ビルド対象、インストール先、モデルを一緒に変更します。チップの引数だけを変えて RK3588 用モデルを残しても不十分です。その後、モデル初期化、推論、後処理をアプリのワーカースレッドへ移します。

## 5. RK3572：RKNN3 用の環境とモデルを分ける

### 5.1 もう一つの Python 環境を作る

[RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191) と [RKNN3 Model Zoo](https://github.com/airockchip/rknn3-model-zoo/tree/7f8c7d848448fa14cf16ba359ca98405c8bb94b5) を `~/Projects/rknn3-toolkit`、`~/Projects/rknn3-model-zoo` に配置します。venv を有効にしていなければ、最初の `deactivate` は省略してください。

```bash
deactivate
python3.10 -m venv ~/venvs/armsom-rknn3
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-toolkit/rknn3-toolkit
python -m pip install -r packages/requirements_cp310-1.2.0.txt
python -m pip install packages/x86_64/rknn3_toolkit-1.2.0-cp310-cp310-manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn3-toolkit'))"
```

確認した Python 3.10 用依存定義では、RKNN2 2.5.0 が `numpy<=1.26.4`、RKNN3 1.2.0 が `numpy>=2.0` を要求するため、同じ環境には共存できません。インポート後はインストール済み配布物と版を確認し、別の `rknn` モジュールと取り違えていないか調べます。

以下は RK3572 Android の接続モードの構成を調べるコマンドです。パスは BSP に合わせます。後述の C++ デモは PC 接続サービスをアプリにするものではなく、ローカルで Runtime を呼び出します。

```bash
adb shell 'ls -l /vendor/lib64/librknn3_api.so /vendor/lib64/librknn3_api_native.so'
adb shell 'ps -A | grep -E "rknn_server|rknn3-server"'
```

プロセス一覧で分かるのはサービスの実行有無であり、互換性ではありません。SDK の構成一覧、起動ログ、バイナリの対応も確認します。すべての `rknn3-server` が `-v` を版表示専用として扱うとは限りません。PC 接続評価に必要なサービスがない場合、許可された開発イメージ上で公式 Android arm64 バイナリを一時実行できます。

```bash
cd ~/Projects/rknn3-toolkit
adb push rknn3-runtime/rknn3-server/Android/arm64-v8a/rknn3-server /data/local/tmp/rknn3-server
adb shell 'chmod +x /data/local/tmp/rknn3-server'
adb shell /data/local/tmp/rknn3-server
```

端末を開いたまま起動エラーを確認します。既存のサービスがある場合は重複起動しません。共有ライブラリとデバイス権限は、引き続き BSP に応じた設定が必要です。

### 5.2 RK3572 向け YOLOv6 モデルを明示的に選ぶ

公式 1.2.0 入門手順では RK3572 に **`yolov6n.onnx`** を使用します。確認したダウンロードスクリプトでは RK182X 向けに最適化した `yolov6n_rknn3.onnx` が有効で、標準モデルの取得行はコメントアウトされています。そのまま実行するだけでは RK3572 用サンプルはそろいません。スクリプト内の標準モデル URL を使用します。

```bash
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-model-zoo/examples/yolov6/model
wget -O yolov6n.onnx https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov6/yolov6n.onnx
cd ../python
python convert.py ../model/yolov6n.onnx rk3572 i8
ls -lh ../model/yolov6n.rknn ../model/yolov6n.weight
```

`.rknn` と `.weight` の両方が同じ変換で生成されたことを確認します。`convert.py` の古いヘルプには `rk1820` だけが書かれていますが、1.2.0 の入門資料では `rk3572` が明記され、スクリプトもこの引数を `target_platform` に渡しています。[公式 RKNN3 資料](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc)・[変換スクリプト](https://github.com/airockchip/rknn3-model-zoo/blob/7f8c7d848448fa14cf16ba359ca98405c8bb94b5/examples/yolov6/python/convert.py)

### 5.3 Android arm64 サンプルをビルドして実行する

SDK が対応する CMake と Android NDK を入れ、`ANDROID_NDK_PATH` を実際の NDK ディレクトリに設定します。ボード側には対応する Runtime、ドライバー、実行権限が必要です。ビルドスクリプトはデモのインストール用ディレクトリを再生成します。

```bash
cd ~/Projects/rknn3-model-zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3572 -a arm64-v8a -b Release -d yolov6
adb push install/rk3572_android_arm64-v8a/rknn_yolov6_demo /data/local/tmp/
```

ボードのシェルで実行し、その後ホストに戻って画像を取得します。

```bash
adb shell
cd /data/local/tmp/rknn_yolov6_demo
export LD_LIBRARY_PATH=./lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
./rknn_yolov6_demo model/yolov6n.rknn model/yolov6n.weight model/bus.jpg 1
exit
adb pull /data/local/tmp/rknn_yolov6_demo/out.png .
```

最後の `1` はこのサンプルのコアマスクで、変換時の `core_num=1` に対応します。他のプラットフォームのマルチコア設定を流用しないでください。`out.png`、クラス、信頼度、座標を確認し、ログを保存します。公式サンプルや他者の計測値は、手元のボードの測定値ではありません。

Linux では対応する `build-linux.sh`、aarch64 クロスツールチェーン、Linux Runtime を使います。Android の ELF バイナリやライブラリはそのまま流用できません。API と寿命管理は [RKNN3 Runtime ガイド](/ja/articles/rknn3-v120-runtime-c-lifecycle/)を参照してください。

### 5.4 RK3572 のローカル LLM：準備済みモデルを HTTP で使う

YOLO の動作確認後は、別の言語モデルの処理系を検討できます。`rkllm3-server` は LLM/VLM 向けです。検出モデルを読み込んでも対話サービスにはなりません。対応する RKNN3 変換ツールで RK3572 向けモデルを準備してください。通常は `.rknn`、`.weight`、トークナイザーの `.gguf` が必要で、埋め込み重みを共有しない構成では `.embed.bin` も必要です。すべて同じエクスポート設定のファイルを使います。

以下は RKLLM3 Server V1.2.0 の Qwen2.5-3B の例に沿った起動コマンドです。対応モデル一式の準備が済んでいることを前提とします。ファイル名を実物に合わせ、モデル対応、メモリー消費、コンテキスト長を対象機で先に確認してください。**サービスを動かすボード上**で実行します。

```bash
./rkllm3-server \
  -m qwen2.5-3b.rknn \
  --weight qwen2.5-3b.weight \
  --vocab qwen2.5-3b.tokenizer.gguf \
  --embed qwen2.5-3b.embed.bin \
  --host 127.0.0.1 --port 8080 \
  -c 768 --n-predict 512
```

`-c 768` と `--n-predict 512` は例示であり、全モデル向けの推奨値ではありません。コマンドラインの `--n-predict` はハイフン表記です。コマンドライン引数とリクエスト JSON のフィールドは別のインターフェースです。サービスを起動したまま、ボードの別端末から確認します。

```bash
curl --fail --max-time 10 http://127.0.0.1:8080/health
curl --fail --max-time 10 http://127.0.0.1:8080/v1/models
curl --fail --max-time 120 http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Hello"}],"stream":false,"max_tokens":128}'
```

モデル読み込みを待ち、ヘルス状態、モデル一覧、短い回答を確認します。その後にストリーミング、タイムアウト、並行処理を試します。`127.0.0.1` にバインドすると同一機器からだけ接続できます。PC から ADB 経由で確認する場合はポートを転送します。

```bash
adb forward tcp:8080 tcp:8080
curl --fail --max-time 10 http://127.0.0.1:8080/health
```

これで PC のループバックアドレスが ADB を通してボードへ接続します。転送前の両アドレスは別のホストです。詳しくは [RKLLM3 サービス構築](/ja/articles/rknn3-v120-rkllm-server/)と[公式サーバー資料](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/06_RKLLM3_Server_User_Guide_V1.2.0.pdf)をご覧ください。

### 5.5 ArmSoM Zero5：小型機器にエッジ AI を組み込む

ArmSoM Zero5 は、小型機器への AI 推論の組み込みを目指す、RK3572 ベースの Zero フォームファクター製品として計画しています。筐体設計が固まる前から、モデルを選び、RKNN3 の演算子対応を確認し、入力取得、推論結果、アプリとの連携を準備できます。

Zero5 で検討できる開発方向には、次のようなものがあります。

- **小型の画像認識ノード：** 検出、分類、イベント通知を中心に構成します。固定画像で検証してから、カメラ取得と継続推論へ進みます。
- **ロボットの認識ユニット：** 認識した物体や状態を上位タスクへ渡します。運動制御や安全ロジックは、それぞれのリアルタイム要件に合わせて別途設計します。
- **オフライン対話端末：** スマートホーム機器、卓上アシスタント、携帯端末で、ローカル認識や言語モデルを検討できます。実モデルに合わせてメモリー、応答時間、冷却を確認します。

Zero5 は本記事では計画段階の製品として紹介しています。最終インターフェース、メモリー構成、OS イメージ、供給時期は正式発表に従います。導入を検討するチームは、このガイドで RKNN3 の変換とアプリ側のインターフェースを準備し、ボード資料がそろってから実装を仕上げられます。

[Zero5 の RK3572 / Zero フォームファクター計画](/ja/articles/rockchip-rk3572-armsom-zero-preview/)・[RK3572 ハードウェア設計シリーズ](/ja/articles/rk3572-hardware-design-series/)・[ArmSoM にプロジェクトや製品情報を問い合わせる](https://www.armsom.org/)

## 6. Android アプリに NPU 推論を組み込む

先に呼び出し元を決めます。カメラ画面を持つ APK、複数アプリで共有するシステムプロセス、ローカル言語モデルのクライアントでは、モデルの所有者、デバイス権限、結果の受け渡し、障害復旧が変わります。

![Android の三つの NPU 組み込み経路：JNI、システムサービス、ローカル HTTP](/assets/npu-rknn2-rknn3/android-en.svg)

| 組み込み方法 | 主な用途 | 役割分担 |
| --- | --- | --- |
| APK + JNI/NDK | カメラ検出、対話型画像認識 | Java/Kotlin が UI と入力を担当し、C/C++ がテンソル、モデル、Runtime を管理 |
| ネイティブ vendor プロセス + IPC | 複数アプリが共有する推論 | BSP が権限と起動を設定し、サービスがモデル、キュー、復旧を管理 |
| ローカル HTTP + RKLLM3 | チャット、音声アシスタントの言語処理 | クライアントが要求を送り、サービスが LLM/VLM とセッションを管理 |

### 6.1 RKNN2：公式 APK プロジェクトの構成を確認する

公式 [YOLOv5 Android APK サンプル](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/examples/rknn_yolov5_android_apk_demo) は RK3588、RK3566/RK3568、RK3562 を対象に挙げています。カメラ → RGA 前処理 → NPU → 表示という構成で Java/JNI の境界を確認できます。CM5/Sige5 の RK3576 では、イメージと移植の確認を別途行ってください。サンプルの対応一覧が自動的に拡張されるわけではありません。

| 構成要素 | 場所や設定 | 確認点 |
| --- | --- | --- |
| Runtime と前処理ライブラリ | `app/src/main/jniLibs/arm64-v8a/` | `librknnrt.so`。RGA 使用時は対応する `librga.so` も必要 |
| NPU ヘッダー | `app/src/main/cpp/rknn_api.h` | リンクする Runtime と一致 |
| JNI ライブラリ | `app/CMakeLists.txt` 内の `rknn4j` | Runtime、必要な RGA、Android の `log` をリンク |
| ABI | `abiFilters "arm64-v8a"` | APK、ネイティブ出力、依存ライブラリのアーキテクチャを統一 |
| Java ラッパー | `InferenceWrapper` | 初期化、推論、解放を同じモデル寿命で管理 |
| カメラとファイル | Manifest と実行時権限 | 対象 Android 版のカメラ・ストレージ規則に従う |

この版の `minSdkVersion 25` はプロジェクト設定であり、RKNN 全般の最低要件ではありません。README は RGA ドライバー 1.2.4 より新しい版と `librga.so` 1.4 より新しい版を要求しています。実際の BSP で確認し、古いストレージ権限や Gradle 設定も必要に応じて更新します。

モデルは初期化時に読み込み、動画推論はワーカースレッドで実行します。結果を UI へ渡す前に Java 側が所有するデータへコピーまたは変換してください。モデル読み込み、変換、NPU 待機を UI スレッドに置かないでください。カメラが推論より速い場合、キュー長を制限して表示の遅延が増え続けるのを防ぎます。

### 6.2 コピー最適化の前に通常の C API で正しさを確認する

以下は RKNN2 の呼び出し順を示す骨格であり、そのままコンパイルできるプログラムではありません。すべての戻り値を確認し、エラー経路でも取得済みのリソースを解放します。

```text
rknn_init
  -> rknn_query (input/output count, shape, type, layout)
  -> preprocess input
  -> rknn_inputs_set
  -> rknn_run
  -> rknn_outputs_get
  -> postprocess / copy results
  -> rknn_outputs_release
  -> rknn_destroy (after the last inference)
```

すべての入力と出力を問い合わせ、一出力モデルだと決めつけないでください。`rknn_outputs_get` の結果を使用またはコピーした後に `rknn_outputs_release` を呼びます。解放後のポインターを読み取ったり、寿命が終わったネイティブバッファを Java に渡したりしないでください。

### 6.3 ゼロコピーではバイト数、ストライド、形式を確認する

動画処理では `rknn_create_mem`、`rknn_set_io_mem`、外部バッファの取り込みでコピーを減らせます。ただし、**`n_elems` は要素数であり、一般的なバッファのバイト数ではありません。** FP16、FP32、行パディング、ネイティブ出力形式では必要なサイズが変わります。

問い合わせた属性が論理テンソルかネイティブテンソルかを確認し、型、レイアウト、行ストライド、必要バイト数、RGA 出力と NPU 入力の一致を調べます。選んだ API モードに従って `size`、`size_with_stride` などを使います。型や形式を変えたら再計算し、すべての割り当てに `n_elems` を渡すことは避けます。

ゼロコピーでもキャッシュ整合性、量子化後処理、所有権の管理は必要です。通常 API で正しい結果を得た後、同じ入力と測定条件で一段階ずつ置き換えます。[RKNN2 ゼロコピー実装](/ja/articles/rknn-v250-sdk-guide-zero-copy/)と[公式 Runtime ヘッダー](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/runtime/Android/librknn_api/include/rknn_api.h)も参照してください。

### 6.4 ネイティブシステムプロセス：ビルドと実行時権限

BSP に `librknnrt` モジュールが定義済みであれば、以下のように vendor 実行ファイルを定義できます。推論処理は `main.cpp` に実装します。これはビルド設定の断片であり、完全な Binder サービスではありません。

```bp
cc_binary {
    name: "armsom_npu_demo",
    srcs: ["main.cpp"],
    shared_libs: ["librknnrt", "liblog"],
    vendor: true,
}
```

必要なインストール対象を製品設定に加えます。

```makefile
PRODUCT_PACKAGES += librknnrt armsom_npu_demo
```

実際の SDK の `Android.bp` にあるモジュール名と vendor 利用可否に従います。常駐サービスには init、プロセスの実行主体、SELinux ドメイン、デバイス権限、復旧動作も必要です。APK から呼ぶなら IPC を用意します。ビルド成功や adb shell での実行だけでは、一般 APK のアクセス権限を確認したことにはなりません。[Android のライブラリ分離](https://source.android.com/docs/core/architecture/vndk/linker-namespace)・[SELinux](https://source.android.com/docs/security/features/selinux)

`rknn_server` は接続デバッグ用です。アプリが Runtime を直接呼ぶ場合は常駐不要です。ノード名と権限は BSP に合わせ、一律に書き込み権限を広げたり SELinux を無効化したりしないでください。

### 6.5 RK3572：JNI でも RKNN3 のライブラリと寿命管理を使う

Android arm64 ライブラリは `rknn3-runtime/rknn3-api/Android/arm64-v8a/` にあります。RK3572 のローカル推論では、対応する `librknn3_api.so`、`librknn3_api_native.so`、`rknn3_api.h` を使用します。Java/Kotlin → JNI → C API の構成は維持できますが、モデル読み込み、API、テンソル管理は RKNN3 に合わせます。

```text
rknn3_init
  -> rknn3_load_model_from_path (.rknn + .weight)
  -> rknn3_model_init
  -> rknn3_query
  -> allocate/configure input and output tensors
  -> rknn3_mem_sync (TO_DEVICE, when required)
  -> rknn3_run
  -> rknn3_mem_sync (FROM_DEVICE, when required)
  -> postprocess / copy results
  -> rknn3_destroy_mem (application-owned tensor memory)
  -> rknn3_destroy
```

割り当てフラグと Runtime 資料から、明示的なキャッシュ同期が必要か判断します。CPU が入力を書いた後の同期と、出力を読む前の同期は異なります。推論を終え、アプリ管理のテンソルメモリーを解放してからコンテキストを破棄します。[RKNN3 の寿命管理](/ja/articles/rknn3-v120-runtime-c-lifecycle/)・[公式ヘッダー](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/rknn3-runtime/rknn3-api/include/rknn3_api.h)

### 6.6 Android からローカル LLM サービスを呼ぶ

言語モデルのクライアントは OkHttp や Retrofit で `http://127.0.0.1:8080/v1/chat/completions` を呼び出せます。APK 内に NPU の JNI を実装する必要はありません。モデルサービスは同じ Android 機器上で動かします。クライアント側でタイムアウト、キャンセル、ストリーミング、再起動に対応してください。

Manifest にネットワーク利用を宣言します。

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

対象 Android 版の平文 HTTP ポリシーも確認します。ループバック用の例外が必要な場合は対象を限定し、全ドメインに平文を許可しないでください。[Android ネットワークセキュリティ設定](https://developer.android.com/privacy-and-security/security-config)

このインターフェースは LLM/VLM 向けです。YOLO を HTTP 化する場合は、画像入力、前処理、検出結果のプロトコルを別途設計します。任意のモデルファイルがチャット要求になるわけではありません。

## 7. RKNN2 と RKNN3：似た概念でも API 契約は異なる

| 段階 | RKNN2 | RKNN3 |
| --- | --- | --- |
| コンテキストとモデル | `rknn_init` | `rknn3_init` → `rknn3_load_model_from_path` → `rknn3_model_init` |
| 属性照会 | `rknn_query` | `rknn3_query` |
| 通常の推論 | `rknn_inputs_set` → `rknn_run` → `rknn_outputs_get` | 入出力の `rknn3_tensor` 配列を設定し、`rknn3_run` を呼ぶ |
| メモリー | `rknn_create_mem`、`rknn_set_io_mem`、`rknn_destroy_mem` | `rknn3_create_mem`、`rknn3_mem_sync`、`rknn3_destroy_mem` |
| 解放 | 通常の出力に `rknn_outputs_release`、最後に `rknn_destroy` | 所有権に従ってテンソルを解放し、最後に `rknn3_destroy` |

**コア数とコアマスク**も混同しやすい項目です。RK3588 の RKNN2 は三つのコアをビットで選択します。十進数の `3`、つまり `0x3` はコア 0 と 1 を選び、三コア全部を意味しません。

```text
RKNN2 / RK3588
core 0       = 0x1
core 1       = 0x2
core 2       = 0x4
core 0+1     = 0x3
core 0+1+2   = 0x7

RKNN3 / RK3572 example
conversion: core_num = 1
runtime:    run_core_mask = 0x1
```

本記事の RKNN3 サンプルは RK3572 向けです。RK182X のマルチコア設定を流用しないでください。RKNN2 の AUTO/ALL 列挙値の動作も、プラットフォーム、モデル、Runtime に依存します。コアを増やしても、処理全体が比例して速くなるとは限りません。

## 8. 層ごとにトラブルを切り分ける

| 症状 | 最初に調べる点 |
| --- | --- |
| `No module named 'torch'` | venv の選択、リリースの依存定義、誤った `--no-deps` 使用 |
| `libcublas.so` などが見つからない | PyTorch と依存関係。CUDA が不要なら互換性のある公式 CPU 版を検討 |
| インポートは成功するが接続できない | ADB 認証、ケーブルとポート、サービス、Runtime、デバイス権限、ログ |
| `.rknn` を読み込めない | Toolkit 系統、対象チップ、出力バージョン、RKNN3 の対応する `.weight` |
| 検出結果が不正 | RGB/BGR、リサイズとパディング、正規化、レイアウト、量子化データ、後処理 |
| 静止画は動くが動画が停止する | 取得、前処理、推論、後処理、コピー、表示を個別に測定 |
| `/vendor` に書き込めない | パーティション方針と BSP 統合。一時シェル試験では製品 APK の権限は確認できない |
| APK ビルドで `2 files found` | jniLibs と CMake IMPORTED が同じ `.so` を重複同梱していないか確認し、一つの同梱元に統一 |
| コア数・マスクのエラー | 変換時のコア数と実行時のビットマスクを分け、RK3572 の一コア設定をモデルと一致させる |
| APK のライブラリ読込失敗や `avc: denied` | ABI、依存関係、linker namespace、デバイス権限、SELinux を区別し、実プロセスの実行主体を確認 |

例えば RKNN2 の Python 3.10 環境で、CUDA が不要かつプロジェクトがこの版を許容すると確認した場合だけ、以下の公式 CPU パッケージを選べます。すべての環境に向けた再インストール指示ではありません。

```bash
python -m pip install --force-reinstall torch==2.4.0 --index-url https://download.pytorch.org/whl/cpu
python -m pip check
```

[PyTorch の公式バージョン案内](https://pytorch.org/get-started/previous-versions/)を確認してください。オフライン環境には同じアーキテクチャと Python 版の全依存パッケージ、モデル、キャリブレーション画像、リポジトリ一式が必要です。wheel 一つだけでは環境を再現できません。

[Android のネイティブライブラリ同梱方法](https://developer.android.com/studio/projects/gradle-external-native-builds#jniLibs)

## 9. 最初のモデルから再現可能なプロジェクトへ

ボードとキャリア、OS イメージ、Toolkit/Runtime/サービス/ドライバーの版、リポジトリのコミット、モデルと入力のチェックサム、前処理、コマンド、結果を保存します。初回読み込み時間、ウォームアップ後の推論、処理全体の時間を分けて測ります。条件が分からない二つの FPS 値をそのまま比較することは避けます。

次の開発基盤として [CM5](https://www.armsom.org/cm5)、[Sige5](https://www.armsom.org/sige5)、[Sige7](https://www.armsom.org/sige7)をご検討ください。さらに詳しくは [RKNN2 YOLOv5 と精度評価](/ja/articles/rknn-v250-sdk-quickstart-yolov5/)、[RKNN3 のプラットフォームとソフトウェア構成](/ja/articles/rknn3-v120-platform-guide/)へ進めます。
