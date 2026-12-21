---
title: RKLLM SDK 1.2.3 完全ガイド:モデル変換、NPUインフェレンスおよびサーバー展開
description: RKLLM SDK 1.2.3 完全ガイド:モデル変換、NPU 推論とサーバーの展開 — RK3576、RK3588、RK3562、RV1126B;SDK 1.2.3。
translation_key: 096-rockchip-rkllm-sdk
slug: 096-rockchip-rkllm-sdk
lang: ja
date: '2026-10-22'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- AIM5
- LM7
- W3
products: []
tags:
- ArmSoM
- Rockchip
- RKLLM
- RK3588
- RK3576
- NPU
excerpt: RKLLM SDK 1.2.3 完全ガイド:モデル変換、NPU 推論とサーバーの展開 — RK3576、RK3588、RK3562、RV1126B;SDK 1.2.3。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RKLLM SDK 1.2.3 完全ガイド:モデル変換、NPUインフェレンスおよびサーバー展開

この完全な技術記事は、RKLLM SDK 1.2.3 に従います。中国語は中国語PDFをフォローします。英語は英語PDFに従います。ロシア語とドイツ語は完全に英語の体を翻訳します。中国語は中国語の元の数字を使用しています。他の3つの言語は英語の元の数字を使用します。 PDFはバージョン1.2.3ですが、例のレイアウト、コメント、およびいくつかの説明は異なるです。彼らは黙って混合されていません。 ソースリストRK3576、RK3588、RK3562およびRV1126Bは、RKNPU 0.9.8をチェックし、Linux 5.10.209/6.1.84、GCC 10.2とAndroid NDKを議論する必要があります。 これはArmSoMプラットフォーム適応リファレンスです:正確なボード、SDK / BSP、カーネルとモデルの組み合わせは、すべて未検証のままです。 ハードウェアテストや測定は行いません。ソースの「Latest」は、現在の最新リリースではなく、バージョンコンテキストを参照します。

> Source-example 注意: 元の Python のインデント、フル幅の括弧、混合された JSON/Python の定数、インタフェースの種類とクロス環境には、編集ノートに文書化されていない問題が記載されています。例は実行可能保証されません。 check=False は証明書の検証を無効にします。 trust_remote_code=True は外部コードを使用できます。 chmod 777 は許可を拡張します。ドライバーの交換、カーネルの書き込み、0.0 で聴くと共有する、および True は、 ドライバは、 は、 別の 測定値が異なります。

[ArmSoM Docs](https://docs.armsom.org/)・[RKLLM](https://github.com/airockchip/rknn-llm)・[EDITORIAL-NOTES](/docs/rockchip-rkllm-sdk/EDITORIAL-NOTES.md)

<!-- PDF p.7; extraction unit 0 -->

## 1 RKLLMの紹介 {#1-introduction-to-rkllm}

<!-- PDF p.7; extraction unit 1 -->

### 1.1 RKLLMツールチェーンの紹介 {#11-introduction-to-rkllm-toolchain}

<!-- PDF p.7; extraction unit 2 -->

#### 1.1.1 RKLLM-Toolkitの紹介 {#111-introduction-to-rkllm-toolkit}

<!-- PDF p.7; extraction unit 3 -->

RKLLM-Toolkitは、PC上で大きな言語モデルを定量化し、変換する機能を持つユーザーを提供する開発キットです。 ツールが提供するPythonインターフェイスにより、次の機能が便利に達成できます。

<!-- PDF p.7; extraction unit 4 -->

1) モデル変換: これは、Hugging Face または GGUF フォーマットの RKLLM モデルへの大きな言語モデル (LLM) の変換をサポートし、サポートされているモデルは、LLaMA、Qwen、Qwen2、Qwen2-VL、Qwen3-VL、Phi-2、Phi-3、ChatGLM3、Gemma、Gemma3、Gemma3、Gemma3n、MennLM2、TeleChat2、TeleChat、 MiniCPM-S、MiniCPM、MiniCPM3、MiniCPM4、DeepSeekOCR、InternVL3。 変換されたRKLLMモデルは、RockchipNPUプラットフォーム上でロードおよび使用することができます。

<!-- PDF p.7; extraction unit 5 -->

2) 量子化機能:固定ポイントモデルに浮動小数点モデルの定量化をサポート。現在サポートされている量子化タイプには、a. w4a16;b. w4a16グループ化量子化(サポートグループサイズ:32, 64, 128);c. w8a8;d. w8a8グループ化された量子化(サポートグループサイズ:128, 256, 512);

<!-- PDF p.7; extraction unit 6 -->

#### 1.1.2 RKLLMランタイム入門 {#112-introduction-to-rkllm-runtime}

<!-- PDF p.7; extraction unit 7 -->

RKLLM Runtimeは、RKLLM-Toolkit変換から得られるRKLLMモデルをロードし、Rockchip NPUを介してインフェレンスを実行します。 RKLLMモデルの推論プロセスを通し、ユーザーは、インフェレンスパラメータの設定を指定するための自律性を保持し、さまざまなテキスト生成方法論を定義し、定義済みのコールバック関数を介してモデルからインフェレンス結果をシームレスに取得します。

<!-- PDF p.8; extraction unit 8 -->

### 1.2 RKLLM開発プロセスの紹介 {#12-introduction-to-the-rkllm-development-process}

<!-- PDF p.8; extraction unit 9 -->

RKLLMの全体的な開発プロセスは主に2つのフェーズで構成されています:PCのモデル変換とボードサイドでの展開と実行:

<!-- PDF p.8; extraction unit 10 -->

1) PCのモデル変換: このフェーズでは、提供されたHugging FaceフォーマットLLMは、RockchipNPUプラットフォーム上で効率的な推論のためのRKLLM形式に変換されます。 このステップには、次のとおりです。 モデル取得: から大きな言語モデルを入手してください。) オープンソースの大きな言語モデルをハッギングフェイスフォーマットで入手してください。 b) 保存されたモデル構造がハッギングフェイスプラットフォーム上のモデルと一致している要件を持つ、自発的な大きな言語モデル。 c) GGUFモデル、現在q4_0とfp16タイプのみをサポートしています。 b. モデル読み込み: rkllm.load_huggingface() 関数でモデルをハブス形式でロードし、 rkllm.load_gguf() 関数で gguf フォーマットモデルをロードします。 c. モデル化構成: rkllm.build() 関数を利用して RKLLM モデルをビルドし、強化されたハードウェアのデプロイ性能のためのモデルの定量化を実行することができます。 また、構造プロセス中に異なる最適化レベルと定量タイプを選択します。 d. モデルエクスポート: RKLLMモデルを .rkllm 形式ファイルとしてエクスポートします。 rkllm.export_rkllm() 以降展開のための機能。

<!-- PDF p.8; extraction unit 11 -->

2) ボード・サイドでの展開と実行: このフェーズでは、モデルの実際の展開と実行を伴います。通常、次のステップを組み込んでいます。 モデル初期化:RKLLMモデルをRockchipNPUプラットフォームにロードし、目的のテキスト生成方法を定義するためにモデルパラメータを設定し、リアルタイムのインフェレンス結果を受け取るための事前定義コールバック関数を呼び出します。 b. モデルインフェレンス:モデルとモデルの入力を渡すことで、インフェレンス操作を実行します。

<!-- PDF p.9; extraction unit 12 -->

実行中のモデルの推論。ユーザーは、あらかじめ定義されたコールバック関数を介して、インフェレンス結果を継続的に取得することができます。 c. モデルリリース:インフェレンスプロセスを完了した後、他のタスクがNPUの計算リソースを利用することを可能にするためにモデルリソースを解放します。 これらの2つのステップは、完全なRKLLM開発プロセスを構成するので、成功した変換、デバッグ、および究極のRockchipNPU上のLLMの効率的な展開を保証します。

<!-- PDF p.9; extraction unit 13 -->

### 1.3 適当なハードウェア プラットホーム {#13-applicable-hardware-platforms}

<!-- PDF p.9; extraction unit 14 -->

この文書が主に適用されるハードウェアプラットフォーム: RK3576、RK3588、RK3562、RV1126B。 。

<!-- PDF p.10; extraction unit 15 -->

## 2 開発環境準備 {#2-development-environment-preparation}

<!-- PDF p.10; extraction unit 16 -->

RKLLM ツールチェーンの zip ファイルは、RKLLM-Toolkit の whl インストーラー、RKLLM Runtime ライブラリと参照サンプルコードの関連ファイルが含まれています。 特定のフォルダー構造は以下のとおりです。

<!-- PDF p.10; extraction unit 17 -->

```text
doc
└──Rockchip_RKLLM_SDK_CN.pdf   # RKLLM SDK Documentation(Chinese)
└──Rockchip_RKLLM_SDK_EN.pdf   # RKLLM SDK Documentation(English)

examples
├──multimodal_model_demo    # Multimodal Inference Example
├──rkllm_api_demo           # Board-side Inference Example
└──rkllm_server_demo        # RKLLM-Server Deployment Example

rkllm-runtime
│   └── Android
│        └── librkllm_api
│             └──arm64-v8a
│                  └── librkllmrt.so  # 64位 Runtime库
│             └──armeabi-v7a
│                  └── librkllmrt.so   # 32 位Runtime库
│             └──include
│                  └── rkllm.h
│   └── Linux
│        └── librkllm_api
│             └──aarch64
│                  └── librkllmrt.so  # 64位Runtime库
│             └──armhf
│                  └── librkllmrt.so  # 32位Runtime库
│             └──include
│                  └── rkllm.h

rkllm-toolkit
│   └── packages
│        └──rkllm_toolkit-x.x.x-cp3xx-cp3xx-linux_x86_64.whl
│   └── examples

rknpu-driver
└──rknpu_driver_x.x.x_xxxxxxx.tar.bz2

scripts
├──fix_freq_rk3576.sh   # Fixed-frequency Script for RK3576
└──fix_freq_rk3588.sh   # Fixed-frequency Script for RK3588
└──fix_freq_rk3562.sh   # Fixed-frequency Script for RK3562
└──fix_freq_rv1126b.sh  # Fixed-frequency Script for RV1126B
```

<!-- PDF p.10; extraction unit 18 -->

この章では、RKLLM-ToolkitとRKLLM Runtimeをインストールするための詳細な手順について説明します。 特定の使用説明書については、第3章の指示を参照してください。

<!-- PDF p.11; extraction unit 19 -->

### 2.1 RKLLM-Toolkitのインストール {#21-installation-of-rkllm-toolkit}

<!-- PDF p.11; extraction unit 20 -->

このセクションでは、主にpip installコマンドでRKLLM-Toolkitをインストールする方法について説明します。 ユーザーは、RKLLM-Toolkitツールチェーンのインストールを完了するために、次の詳細な手順を参照してください。

<!-- PDF p.11; extraction unit 21 -->

#### 2.1.1 Pip によるインストール {#211-installation-via-pip}

<!-- PDF p.11; extraction unit 22 -->

##### 2.1.1.1 Miniforge3 のインストール {#2111-installation-of-miniforge3}

<!-- PDF p.11; extraction unit 23 -->

Python環境の複数のバージョンの必要性を避けるため、Python環境を管理するためにminiforge3を使うことをお勧めします。miniforge3がインストールされているか確認し、condaのバージョン情報を確認してください。既にインストールされている場合は、このセクションをスキップできます。

<!-- PDF p.11; extraction unit 24 -->

```text
conda -V
# If "conda: command not found" is displayed, it indicates that conda is not installed.
# For example, version information could be displayed as conda 23.9.0
```

<!-- PDF p.11; extraction unit 25 -->

miniforge3インストールパッケージをダウンロードします。

<!-- PDF p.11; extraction unit 26 -->

```text
wget -c https://mirrors.bfsu.edu.cn/github-release/conda-forge/miniforge/LatestRelease/Miniforge3-Linux-x86_64.sh
```

<!-- PDF p.11; extraction unit 27 -->

miniforge3 をインストールします。

<!-- PDF p.11; extraction unit 28 -->

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

<!-- PDF p.11; extraction unit 29 -->

##### 2.1.1.2 RKLLM-Toolkitコンダ環境を作成します {#2112-create-rkllm-toolkit-conda-environment}

<!-- PDF p.11; extraction unit 30 -->

コンダベース環境を活性化します。

<!-- PDF p.11; extraction unit 31 -->

```text
source ~/miniforge3/bin/activate # directory of miniforge3
# (base) xxx@xxx-pc:~$
```

<!-- PDF p.11; extraction unit 32 -->

Python バージョン3.8(推奨)でRKLLM-ToolkitというConda環境を作成します。

<!-- PDF p.11; extraction unit 33 -->

```text
conda create -n RKLLM-Toolkit python=3.8
```

<!-- PDF p.11; extraction unit 34 -->

RKLLM-Toolkit Conda環境をアクティブに。

<!-- PDF p.11; extraction unit 35 -->

```text
conda activate RKLLM-Toolkit
# (RKLLM-Toolkit) xxx@xxx-pc:~$
```

<!-- PDF p.11; extraction unit 36 -->

##### 2.1.1.3 RKLLM-Toolkitのインストール {#2113-installing-rkllm-toolkit}

<!-- PDF p.11; extraction unit 37 -->

RKLLM-Toolkit Conda環境では、pipコマンドを使用して、提供されたインストールを行います。

<!-- PDF p.12; extraction unit 38 -->

ツールチェーン.whlパッケージを直接。インストールプロセス中に、インストーラはRKLLM-Toolkitツールに必要な依存関係を自動的にダウンロードします。

<!-- PDF p.12; extraction unit 39 -->

```text
pip3 install rkllm_toolkit-x.x.x-cp3xx-cp3xx-linux_x86_64.whl
```

<!-- PDF p.12; extraction unit 40 -->

次のコマンドを実行してもエラーが発生しないと、インストールが成功します。

<!-- PDF p.12; extraction unit 41 -->

```text
python
from rkllm.api import RKLLM
```

<!-- PDF p.12; extraction unit 42 -->

### 2.2 RKLLMランタイムの使用方法の紹介 {#22-introduction-for-rkllm-runtime-usage}

<!-- PDF p.12; extraction unit 43 -->

RKLLM ツールチェーンファイル内では、RKLLM の実行時間に次のコンポーネントが含まれている。

<!-- PDF p.12; extraction unit 44 -->

1) librkllmrt.so:RKLLM Runtimeライブラリは適しています。

<!-- PDF p.12; extraction unit 45 -->

2) include/rkllm.h:関連構造と関数の定義の説明を含む、librkllmrt.so へのヘッダファイルを取り扱う。 RKLLM ツールチェーンを使用してデプロイイン推論コードを作成するとき、コンパイルの修正を確実にするために、上記のヘッダファイルと関数ライブラリに適切なリンクを適切に行うことが重要です。 コードの実際のランタイム中に、上記の関数ライブラリファイルをボードおよび完全な環境設定を通して、ボードに成功した転送を確保するために等しく重要です。

<!-- PDF p.12; extraction unit 46 -->

```text
export LD_LIBRARY_PATH=/path/to/your/lib
```

<!-- PDF p.12; extraction unit 47 -->

### 2.3 RKLLMランタイムのコンパイル要件 {#23-compilation-requirements-for-rkllm-runtime}

<!-- PDF p.12; extraction unit 48 -->

RKLLM Runtime を利用すると、gcc コンパイルツールのバージョンに注意を払うことが不可欠です。 相互コンパイルツール gcc-arm-10.2-2020.11-x86_64-aarch64-none-linux-gnu をお勧めします。 相互コンパイルツールは、後方互換性がよくありますが、上向きの互換性がないため、バージョン10.2未満の使用は控えてください。 Androidプラットフォームを使用するかどうかを選択し、Android実行ファイルを作成する必要がある場合は、Android NDKツールを使用して相互コンパイルをお勧めします。 下記のリンクからダウンロードできます: Android NDK のクロスコンパイルツールのダウンロード リンク. r21e のバージョンの使用をお勧めします。 コンパイルスクリプトの特定のコンパイル方法も参照できます。

<!-- PDF p.13; extraction unit 49 -->

例/rkllm_api_demo/deploy ディレクトリー

<!-- PDF p.13; extraction unit 50 -->

### 2.4 カーネルアップデート {#24-kernel-update}

<!-- PDF p.13; extraction unit 51 -->

提供 RKLLM の NPU カーネルのより高いバージョンの要件により、ユーザーは、モデルの推論のために RKLLM ランタイムを使用する前に、ボード上の NPU カーネルがバージョン v0.9.8 であることを検証する必要があります。 特定のクエリコマンドは次のとおりです。

<!-- PDF p.13; extraction unit 52 -->

```text
# Execute the following command to query the NPU kernel version.
cat /sys/kernel/debug/rknpu/version

# Confirm that the command output is as follows:
# RKNPU driver: v0.9.8
```

<!-- PDF p.13; extraction unit 53 -->

queried NPUカーネルバージョンがv0.9.8より下がっている場合は、ファームウェアの公式アドレスに進んで更新用の最新のファームウェアをダウンロードしてください。 非公式ファームウェアを使用しているユーザーは、カーネルを更新する必要があります。 RKNPU ドライバーパッケージは、カーネル-5.10 とカーネル6.1 の 2 つの主要なカーネルバージョンをサポートしています。 カーネル-5.10 では、GitHub-rockchip-linux/kernelatdevelop-5.10 で特定のバージョンを使用することをお勧めします。 カーネル6.1では、6.1.84などの特定のバージョンを使用することをお勧めします。 カーネルのルートディレクトリにある Makefile 内の特定のバージョン番号を確認することができます。 カーネルをアップグレードする具体的な手順は次のとおりです。

<!-- PDF p.13; extraction unit 54 -->

1) rknpu_driver_0.9.8_20241009.tar.bz2をダウンロードしてください。

<!-- PDF p.13; extraction unit 55 -->

2) 圧縮されたファイルを解凍し、RKNPUドライバを現在のカーネルコードディレクトリ(kernel/drivers/rknpu)に上書きします。

<!-- PDF p.13; extraction unit 56 -->

3) カーネルをコンパイルします。

<!-- PDF p.13; extraction unit 57 -->

4) 新しくコンパイルされたカーネルをデバイスにフラッシュします。 エラーログが図2-1で示されていると、カーネルコンパイルプロセス中に遭遇します。

<!-- PDF p.13; extraction unit 58 -->

![RKLLMオリジナル技術図 — PDF p.13](/docs/rockchip-rkllm-sdk/assets/en-p013-figure-02.webp)

元のログのコピー可能(ArmSoM測定ではなく、ぼやけたアカウントが再構築されていない)

```text
drivers/rknpu/rknpu_gem.c: In function 'rknpu_gem_mmap_pages':
drivers/rknpu/rknpu_gem.c:891:2: error: implicit declaration of function 'vm_flags_set' [-Werror=implicit-function-declaration]
  891 |  vm_flags_set(vma, VM_MIXEDMAP);
      |  ^~~~~~~~~~~~
drivers/rknpu/rknpu_gem.c: In function 'rknpu_gem_mmap_buffer':
drivers/rknpu/rknpu_gem.c:988:2: error: implicit declaration of function 'vm_flags_clear' [-Werror=implicit-function-declaration]
  988 |  vm_flags_clear(vma, VM_PFNMAP);
      |  ^~~~~~~~~~~~~~
cc1: all warnings being treated as errors
make[2]: *** [scripts/Makefile.build:273: drivers/rknpu/rknpu_gem.o] Error 1
make[1]: *** [scripts/Makefile.build:516: drivers/rknpu] Error 2
make[1]: *** Waiting for unfinished jobs....
  AR      drivers/iio/built-in.a
make: *** [Makefile:1929: drivers] Error 2
MAKE KERNEL IMAGE FAILED.
```

<!-- PDF p.14; extraction unit 59 -->

図2-1:カーネルコンパイルエラーの例では、次のコードを追加することで、カーネルヘッダーファイルkernel/include/linux/mm.hを変更する必要があります。

<!-- PDF p.14; extraction unit 60 -->

```text
static inline void vm_flags_set(struct vm_area_struct *vma,
                          vm_flags_t flags){
      vma->vm_flags |= flags;
}

static inline void vm_flags_clear(struct vm_area_struct *vma,
                            vm_flags_t flags){
      vma->vm_flags &= ~flags;
}
```

<!-- PDF p.15; extraction unit 61 -->

## 3 RKLLM の指示ガイド {#3-rkllm-instruction-guide}

<!-- PDF p.15; extraction unit 62 -->

### 3.1 モデル変換 {#31-model-conversion}

<!-- PDF p.15; extraction unit 63 -->

RKLLM-Toolkitは、モデル変換と量子化機能を提供します。 RKLLM-Toolkitのコア機能の1つとして、ユーザーはHugging FaceフォーマットまたはGGUFフォーマットでLMをRKLLMモデルに変換し、RockchipNPU上のRKLLMモデルの展開と実行を有効にすることができます。 このセクションでは、LLM用のRKLLM-Toolkitによるモデル変換の具体的な実装に焦点を当て、ユーザーのための参照として役立ちます。

<!-- PDF p.15; extraction unit 64 -->

#### 3.1.1 RKLLMの初期化 {#311-rkllm-initialization}

<!-- PDF p.15; extraction unit 65 -->

このセクションでは、ユーザーはワークフロー全体の最初のステップであるRKLLMオブジェクトを初期化する必要があります。例えば、RKLLM()コンストラクタ関数を使用して、RKLLMオブジェクトを初期化します。

<!-- PDF p.15; extraction unit 66 -->

#### 3.1.2 読み込みモデル {#312-loading-models}

<!-- PDF p.15; extraction unit 67 -->

RKLLM を初期化した後、ユーザーはモデルの特定のパスを渡すために rkllm.load_huggingface() 関数を呼び出す必要があります。 RKLLM-Toolkit は、対応するパスに基づいて、Hugging Face 形式または GGUF 形式で大きな言語モデルをロードし、その後の変換と定量化操作を有効にします。 特定の関数定義は次のとおりです。

<!-- PDF p.16; extraction unit 68 -->

表3-1はload_huggingface機能のためのインターフェイス指定をインターフェイスさせます

<!-- PDF p.16; extraction unit 69 -->

| 機能 | load_huggingface |
| --- | --- |
| 導入事例 | ハブスフェイスフォーマットでオープンソースLMをロードするために使用されます。 |
| パラメータ | モデル: LLMファイルが保存されるパスは、その後の変換と量子化のためにモデルをロードするために使われます。 model_lora: LoRAの体重のファイルパス。変換するとき、モデルは対応するベースモデルパスを指す必要があります。デバイス:モデル変換に使用するデバイスを指定します。2つのオプションをサポートしています: cudaとcpu。dtype:重量のデータタイプ。 利用可能なオプションには、float32、float16、bfloat16が含まれます。 float16 または bfloat16 を使用すると、メモリ消費量を削減できますが、定量化精度に影響する可能性があります。 custom_config:モデルのカスタム設定ファイル。 詳細は、カスタムモデル変換セクションを参照してください。 load_weight: 体重をロードするかどうか。 偽物に設定すると、実際の重量は読み込まれません。 |
| 返品について | 0 はモデルのローディングを成功させます;-1 はモデルのローディングの失敗を示します。 |

<!-- PDF p.16; extraction unit 70 -->

以下は、例のコードです。

<!-- PDF p.16; extraction unit 71 -->

```text
ret = rkllm.load_huggingface(
   model = './huggingface_model_dir',
   model_lora = './huggingface_lora_model_dir')
if ret != 0:
   print('Load model failed!')
```

<!-- PDF p.17; extraction unit 72 -->

表3-2 load_gguf機能のためのインターフェイス指定

<!-- PDF p.17; extraction unit 73 -->

| 機能 | load_gguf |
| --- | --- |
| 導入事例 | GGUF形式のオープンソースの大型言語モデルをロードし、数値型q4_0とfp16をサポート。 GGUF-format LoRAモデルは、このインターフェイスを介してRKLLMモデルにロードおよび変換することもできます。 |
| パラメータ | モデル: LLMファイルが保存されるパスは、その後の変換と量子化のためにモデルをロードするために使われます。 |
| 返品について | 0 はモデルのローディングを成功させます;-1 はモデルのローディングの失敗を示します。 |

<!-- PDF p.17; extraction unit 74 -->

以下は、例のコードです。

<!-- PDF p.17; extraction unit 75 -->

```text
ret = rkllm.load_gguf(model = './model-Q4_0.gguf')
if ret != 0:
   print('Load model failed!')
```

<!-- PDF p.17; extraction unit 76 -->

#### 3.1.3 RKLLMモデルの建設 {#313-construction-for-rkllm-model}

<!-- PDF p.17; extraction unit 77 -->

rkllm.load_huggingface() 関数をロードした後、次のステップは rkllm.build() 関数を使って RKLLM モデルを構築することです。モデルの会話中に、ユーザーは、モデルのサイズを減らし、Rockchip NPU で推論性能を向上させることができます。 rkllm.build() 関数の特定の定義は次のとおりです。

<!-- PDF p.18; extraction unit 78 -->

ビルド機能の表3-3インターフェイス仕様

<!-- PDF p.18; extraction unit 79 -->

| 機能 | ビルド |
| --- | --- |
| 導入事例 | RKLLMモデルの構築と変換プロセス中に特定の量子化操作を定義するために使用される。 |
| パラメータ | do_quantization : このパラメータは、モデル上での量子化操作を実行するかどうかを制御し、それを真に設定することを推奨します。 optimization_level : このパラメータは、量子化精度の最適化を実行するために設定するために使用されます。 利用可能な設定は、0 が最適化されず、1 が精度の最適化を意味しない {0, 1} です。 精度の最適化により、モデルの推論性能が低下する可能性があります。 quantized_dtype : このパラメータは、特定の種類の量子化を設定するために使われます。 現在、対応しているタイプは「w4a16」、"w4a16"、" w4a16_g32", "w4a16_g64", "w4a16_g128", "w8a8", "w8a8_g128", "w8a8_g256", "w8a8_g512 ". "w4a16" は、体重の4ビット量化と活性化のための量子化を意味しています。" w4a16_g64 「 体重(グループサイズ=64)の4ビットグループ化と活性化のための量子化を意味しています。 "w8a8"は、体重と活性化の両方の8ビット定量を意味します。 " w8a8_g128 「 体重と活性化(グループsize=128)の8ビットグループ化量を意味する。 とりあえず RK3576 とりあえず RV1126B プラットフォームは、"w4a16"、5つのクエンテーションタイプをサポート w4a16_g32", "w4a16_g64", "w4a16_g128 ","w8a8" と "w8a8" とりあえず RK3588 プラットフォームは4つの定量化タイプをサポートしています: "w8a8"、 " w8a8_g128", "w8a8_g256 と の と は と は 、 と は ' w8a8_g512 .... とりあえず RK3562 プラットフォームは、これらの量子化タイプをサポートしています:「w8a8」, 「 w4a16_g32", "w4a16_g64", "w4a16_g128", "w4a8_g32 .... GGUFモデルでは、対応する定量化タイプ q4_0 は、 w4a16_g32 .... 注: 線形層の出力寸法を分割する必要があります。そうしないと、量子化は失敗します! quantized_algorithm : 定量化精度の最適化アルゴリズム、選択可能なオプションが「normal」または「gdq」である。 量子化タイプは「ノーマル」と「gdq」と「grq」のアルゴリズムのみが「w4a16」をサポートし、「w4a16」の量子化をグループ化し、GPU加速度が必要で、高計算力が必要になります。このアルゴリズムはより高速で、gdqアルゴリズムと比較して少ないメモリを消費します。 4ビットの量子化では、grqアルゴリズムが優先される必要があります。 LoRAモジュールを用いた定量化精度向上をサポートします。 インポートしたLoRAモデルがない場合、"などのアルゴリズムを使用できます。 normal_r [164] または " gdq_r [1~64] - たとえば " normal_r8", "grq_r8 または " gdq_r8 .... 最後は、量子モデルとLoRAモデルの両方がエクスポートされ、ランタイムは両方のモデルを読み込み、推論を実行します。 num_npu_core :モデルの推論に使用するNPUコアの数。 とりあえず RK3576 " は、" のオプションは [1, 2] で、 RK3562 ", オプションは [1] です。" RK3588 "、" は [1, 2, 3] と " RV1126B ,オプションは[1]です。 extra_qparams : "gdq" と "grq" アルゴリズムを使用して、*.qparams の量子重みキャッシュファイルを作成します。 このパラメータは、モデルエクスポートの開始をするために *.qparams パスに設定できます。データセット: JSON としてフォーマットされた量子化校正に使用されるデータセット。 コンテンツの一例は、入力が質問(プロンプト付き)である場合、対象は回答です。 複数のデータエントリは、リスト内の辞書として保存されます。 hybrid_rate : ハイブリッド量子化率( ANSI [0,1)]) 量子化タイプが "w4a16"/"w8a8" の場合、モデルは " w4a16_g"/"w8a8_g 「指定速度の型は精度を向上します。 量子化型をグループ化する場合 w4a16_g"/"w8a8_g 「, モデルは、推論性能を向上させるために、指定された速度で "w4a16"/"w8a8" 型をミックスします. いつか hybrid_rate 値が0で、ハイブリッド量は実行されません。 target_platform : 機種を稼働させるハードウェアプラットフォーム「"」を含むオプション RK3576” ,"RK3588”,"RK3562 と の と の は と の に と は と ' RV1126B". max_context : 最大コンテキストの長さは、最大16,384をサポートし、32に整列する必要があります。 |
| 返品について | 0 はモデル変換と量子化を成功させる;-1 はモデル変換の失敗を示す。 |

<!-- PDF p.20; extraction unit 82 -->

以下は、例のコードです。

<!-- PDF p.20; extraction unit 83 -->

```text
ret = rkllm.build(
       do_quantization=True,
       optimization_level=1,
       quantized_dtype='w8a8',
       quantized_algorithm="normal",
       num_npu_core=3,
       extra_qparams=None,
       dataset="quant_data.json",
       hybrid_rate=0,
       target_platform='rk3588')
```

<!-- PDF p.20; extraction unit 84 -->

#### 3.1.4 輸出モデル {#314-exporting-model}

<!-- PDF p.20; extraction unit 85 -->

rkllm.build() 関数を使用して RKLLM モデルをビルドした後、ユーザーは rkllm.export_rkllm() 関数を使用して、その後のモデル展開のための RKNN モデルとして RKNN モデルを保存できます。 rkllm.export_rkllm() 関数の特定のパラメーター定義は次のとおりです。

<!-- PDF p.20; extraction unit 86 -->

export_rkllm機能のためのテーブル3-4インターフェイス指定

<!-- PDF p.20; extraction unit 87 -->

| 機能 | export_rkllm |
| --- | --- |
| 導入事例 | 変換されたRKLLMモデルを、その後の推論のために保存するために使用される。 |
| パラメータ | export_path: RKLLMモデルファイルをエクスポートするための保存パス。 LoRAモデルは、RKLLMモデルのファイル名に_lora suffixで自動的に保存されます。 |
| 返品について | 0 はモデルの輸出および保存を示します;-1 はモデル輸出失敗を示します。 |

<!-- PDF p.20; extraction unit 88 -->

以下は、例のコードです。

<!-- PDF p.20; extraction unit 89 -->

```text
ret = rkllm.export_rkllm(export_path = './model.rkllm'）
if ret != 0:
   print('Export model failed!')
```

<!-- PDF p.21; extraction unit 90 -->

#### 3.1.5 GPTQモデル変換 {#315-gptq-model-conversion}

<!-- PDF p.21; extraction unit 91 -->

ユーザーは、上記のツールで提供される量子化アルゴリズムを使用することに加えて、RKLLMモデルに変換する前に、AutoGPTQオープンソースの量子化ツールを使用して、フローティングポイントモデルを4ビット/8ビットモデルに変えることができます。 AutoGPTQを使用してフローティングポイントモデルを定量化する場合、次のパラメータを設定する必要があります。

<!-- PDF p.21; extraction unit 92 -->

```text
bits=4
sym=true
group_size=32/64/128
desc_act=false
bits=8
sym=true
group_size=128/256/512
desc_act=false
```

<!-- PDF p.21; extraction unit 93 -->

ここでは、HuggingFace 形式の GPTQ モデルを RKLLM モデルに変換する例を示します。

<!-- PDF p.21; extraction unit 94 -->

```text
modelpath = '/path/to/Model-Instruct-GPTQ-Int4'
llm = RKLLM()
ret = llm.load_huggingface(model=modelpath, model_lora = None,
device='cuda')
if ret != 0:
   print('Load model failed!')
   exit(ret)
# Build model
dataset = None
qparams = None
target_platform = "RK3576"
optimization_level = 1
quantized_dtype = "w4a16_g32" #w4a16_g64 or w4a16_g128
quantized_algorithm = "normal"
num_npu_core = 2
ret = llm.build(do_quantization=True,
optimization_level=optimization_level, quantized_dtype=quantized_dtype,
             quantized_algorithm=quantized_algorithm,
target_platform=target_platform, num_npu_core=num_npu_core,
extra_qparams=qparams, dataset=dataset)
if ret != 0:
   print('Build model failed!')
   exit(ret)
# Export rkllm model
ret = llm.export_rkllm(f"./{os.path.basename(modelpath)}_{quantized_dtype}_{target_platform}.rkllm")
if ret != 0:
   print('Export model failed!')
   exit(ret)
```

<!-- PDF p.22; extraction unit 95 -->

#### 3.1.6 の習慣は転換します {#316-custom-model-conversion}

<!-- PDF p.22; extraction unit 96 -->

ユーザーがモデル構造や名前を変更した場合、変更された全体的なアーキテクチャは以下のようにして、モデルを変換するためにカスタム関数を使うことができます。

<!-- PDF p.22; extraction unit 97 -->

```text
           TOKEN_EMBD
             ↓
        embd_scale(optional)
             ↓
         ┌─ x
         │  ↓
         │  ATTN_NORM
         │  ↓
         │  attn
         │  ↓
         │  ATTN_POST_NORM(optional)
         │  ↓
         │  hidden_state_scale(optional)
         │  ↓
         │  cross attn(optional)
         │  ↓
   ┌─   └► +
   │
   │        ↓
   │     FFN_NORM
   │        ↓
   │        MLP
   │        ↓
   │   FFN_POST_NORM(optional)
   │        ↓
   │   hidden_state_scale(optional)
   │        ↓
   └───►   +

             ...
             ↓
         OUTPUT_NORM
             ↓
        lm_head_scale(optional)
             ↓
           OUTPUT
```

<!-- PDF p.22; extraction unit 98 -->

Qwenモデルを例にすると、modeling_qwen.pyファイル内の対応する変数名が、次のようにカスタム設定ファイルに埋め込まれるはずです。

<!-- PDF p.23; extraction unit 99 -->

```text
{
   "BLOCKNAME": "QWenBlock",
   "TOKEN_EMBD": "wte",
   "ATTN_NORM": "ln_1",
   "ATTN_Q_NORM": "",
   "ATTN_K_NORM": "",
   "CROSS_ATTN_NORM": "",
   "CROSS_ATTN_Q": "",
   "ATTN_Q": "",
   "ATTN_K": "",
   "ATTN_V": "",
   "ATTN_QKV": "attn.c_attn",
   "ATTN_KV": "",
   "KV_CONTINUOUS": "true",
   "ATTN_OUT": "attn.c_proj",
   "CROSS_ATTN_OUT": "",
   "ATTN_POST_NORM": "",
   "FFN_NORM": "ln_2",
   "FFN_UP": "mlp.w1",
   "FFN_GATE": "mlp.w2",
   "ACT_TYPE": "silu",
   "FFN_DOWN": "mlp.c_proj",
   "FFN_POST_NORM": "",
   "OUTPUT_NORM": "ln_f",
   "OUTPUT": "lm_head"
}
```

<!-- PDF p.23; extraction unit 100 -->

ACT_TYPEの利用可能なオプションは、["silu", "gelu", "relu", "fatrelu", "squarerelu", "swiglu"]です。 ATTN_NORMとFFN_NORMはRMSNrmのみをサポートしています。

<!-- PDF p.23; extraction unit 101 -->

ATTN_QKV または ATTN_KV が使用されている場合は、重量が連続した K&#124;V に分割できるかどうかを確認する必要があります。 彼らが目立っている場合は、KV_CONTINUOUS を真に設定します。 例えば、Qwen モデルの c_attn の重量は、連続的に保存され、Q、K、V にサイズで順次分割することができます。 対照的に、InternLM2モデルのwqkv重量は、Q、K、Vがhead_dimによって交差する非連続的に保存されます。

<!-- PDF p.23; extraction unit 102 -->

Qwen 1.8Bモデルのmodeling_qwen.pyファイル定義は次のとおりです。

<!-- PDF p.24; extraction unit 103 -->

```text
class QWenLMHeadModel(QWenPreTrainedModel):
     def __init__(self, config):
       super().__init__(config)
         self.transformer = QWenModel(config)
         self.lm_head = nn.Linear(config.hidden_size,
config.vocab_size, bias=False)
class QWenModel(QWenPreTrainedModel):
   _keys_to_ignore_on_load_missing = ["attn.masked_bias"]

   def __init__(self, config):
       super().__init__(config)
       self.wte = nn.Embedding(self.vocab_size, self.embed_dim)
       self.ln_f = RMSNorm(
          self.embed_dim,
          eps=config.layer_norm_epsilon,
       )
class QWenBlock(nn.Module):
   def __init__(self, config):
       super().__init__()
       hidden_size = config.hidden_size
       self.bf16 = config.bf16

       self.ln_1 = RMSNorm(
          hidden_size,
          eps=config.layer_norm_epsilon,
       )
       self.attn = QWenAttention(config)
       self.ln_2 = RMSNorm(
          hidden_size,
          eps=config.layer_norm_epsilon,
       )
       self.mlp = QWenMLP(config)
class QWenAttention(nn.Module):
   def __init__(self, config):
       super().__init__()

       self.c_attn = nn.Linear(config.hidden_size, 3 *
self.projection_size)

       self.c_proj = nn.Linear(
          config.hidden_size, self.projection_size, bias=not
config.no_bias
       )

class QWenMLP(nn.Module):
   def __init__(self, config):
       super().__init__()
       self.w1 = nn.Linear(
          config.hidden_size, config.intermediate_size // 2, bias=not
config.no_bias
       )
       self.w2 = nn.Linear(
          config.hidden_size, config.intermediate_size // 2, bias=not
config.no_bias
       )
       ff_dim_in = config.intermediate_size // 2
       self.c_proj = nn.Linear(ff_dim_in, config.hidden_size, bias=not
config.no_bias)
```

<!-- PDF p.25; extraction unit 104 -->

トランスフォーメーションサポートのモデルを含むカスタムモデル変換では、リファレンスハグスフェイスモデル構造を提供します。カスタマイズ用のコンフィギュレーションファイルは次のようにします。

<!-- PDF p.25; extraction unit 105 -->

```text
{
   "BLOCKNAME": "CustomDecoderLayer",
   "TOKEN_EMBD": "embed_tokens",
   "ATTN_NORM": "input_layernorm",
   "ATTN_Q_NORM": "",
   "ATTN_K_NORM": "",
   "CROSS_ATTN_NORM": "cross_layernorm",
   "CROSS_ATTN_Q": "cross_attn.cross_q_proj",
   "ATTN_Q": "",
   "ATTN_K": "",
   "ATTN_V": "",
   "ATTN_QKV": "self_attn.qkv_proj",
   "ATTN_KV": "",
   "KV_CONTINUOUS": "true",
   "ATTN_OUT": "self_attn.o_proj",
   "CROSS_ATTN_OUT": "cross_attn.cross_o_proj",
   "ATTN_POST_NORM": "",
   "FFN_NORM": "post_attention_layernorm",
   "FFN_UP": "mlp.up_proj",
   "FFN_GATE": "mlp.gate_proj",
   "ACT_TYPE": "silu",
   "FFN_DOWN": "mlp.down_proj",
   "FFN_POST_NORM": "",
   "OUTPUT_NORM": "norm",
   "OUTPUT": "lm_head"
}
```

<!-- PDF p.25; extraction unit 106 -->

#### 3.1.7 古いバージョンモデルの更新 {#317-update-for-old-version-model}

<!-- PDF p.25; extraction unit 107 -->

バージョン1.1以降バージョンとバージョン1.0.2が大きく異なるため、rkllm.update_rkllm()は、最新バージョンに1.0.2モデルを更新するために提供されます。 モデルを更新するとき、先に述べたモデルの読み込みとビルド手順を実行する必要はありません。 代わりに、アップデートは、このインターフェイスを介して直接実行することができ、更新後、モデルの量子化タイプなどのパラメータは変更されません。 ここでは、機能とそのパラメータの説明は次のとおりです。

<!-- PDF p.26; extraction unit 108 -->

表3-5はupdate_rkllm機能のためのインターフェイス指定にインターフェイスします

<!-- PDF p.26; extraction unit 109 -->

| 機能 | update_rkllm |
| --- | --- |
| 導入事例 | バージョン1.0.2から最新バージョンにモデルを更新 |
| パラメータ | モデル: RKLLM のモデルへのパス 1.0.2. |
| 返品について | 0 はモデルの更新が成功していることを示します。-1 はモデル更新が失敗したことを示しています。 |

<!-- PDF p.26; extraction unit 110 -->

以下は、例のコードです。

<!-- PDF p.26; extraction unit 111 -->

```text
ret = llm.update_rkllm(model = "./model_1.0.2version.rkllm")
if ret != 0:
   print('Load model failed!')
   exit(ret)
```

<!-- PDF p.26; extraction unit 112 -->

#### 3.1.8 シミュレーション精度評価 {#318-simulation-accuracy-evaluation}

<!-- PDF p.26; extraction unit 113 -->

ユーザーが rkllm.build() 関数を介して RKLLM モデルをビルドした後、 rkllm.get_logits() 関数を使用して PC 上でシミュレーション精度評価を実行できます。 rkllm.get_logits() 関数の特定のパラメーター定義は次のとおりです。

<!-- PDF p.26; extraction unit 114 -->

表3-6はget_logits機能のためのインターフェイス指定をインターフェイスさせます

<!-- PDF p.26; extraction unit 115 -->

| 機能 | get_logits |
| --- | --- |
| 導入事例 | PC上でのシミュレーション精度評価に使用されます。 |
| パラメータ | 入力: シミュレーション入力形式は、ハッギングフェイスモデルの推論と同じです。 例として、{"input_ids": "、"top_k": 1、...} |
| 返品について | モデルが推論する値。 |

<!-- PDF p.26; extraction unit 116 -->

Wikitext のデータセットで PPL (perplexity) のテストを実行するには、この関数を使用するための例のコードは次のとおりです。

<!-- PDF p.27; extraction unit 117 -->

```text
def eval_wikitext(llm):
   seqlen = 512
   tokenizer = AutoTokenizer.from_pretrained(
       modelpath,
       trust_remote_code=True
       )
   #Dataset download link:
   #https://huggingface.co/datasets/Salesforce/wikitext/tree/main/wikitext-2-raw-v1
   testenc = load_dataset("parquet", data_files='./wikitext/wikitext-2-raw-1/test-00000-of-00001.parquet', split='train')
   testenc = tokenizer(
       "\n\n".join(testenc['text']),
       return_tensors="pt").input_ids
   nsamples = testenc.numel() // seqlen
   nlls = []
   for i in tqdm(range(nsamples), desc="eval_wikitext: "):
       batch = testenc[:, (i * seqlen): ((i + 1) * seqlen)]
       inputs = {"input_ids": batch}
       lm_logits = llm.get_logits(inputs)
       if lm_logits is None:
          print("get logits failed!")
          return
       shift_logits = lm_logits[:, :-1, :]
       shift_labels = batch[:, 1:].to(lm_logits.device)
       loss_fct = nn.CrossEntropyLoss().to(lm_logits.device)
       loss = loss_fct(shift_logits.view(-1, shift_logits.size(-1)),
shift_labels.view(-1))
       neg_log_likelihood = loss.float() * seqlen
       nlls.append(neg_log_likelihood)
   ppl = torch.exp(torch.stack(nlls).sum() / (nsamples * seqlen))
   print(f'wikitext-2-raw-1-test ppl: {round(ppl.item(), 2)}')
```

<!-- PDF p.27; extraction unit 118 -->

#### 3.1.9 模倣されたモデル 推論 {#319-simulated-model-inference}

<!-- PDF p.27; extraction unit 119 -->

ユーザーが rkllm.build() 関数を使用して RKLLM モデルをビルドした後、 rkllm.chat_model() 関数を使って PC 上でシミュレートされた推論を実行できます。 rkllm.chat_model() 関数の特定のパラメーター定義は次のとおりです。

<!-- PDF p.27; extraction unit 120 -->

表3-7はchat_model機能のためのインターフェイス指定にインターフェイスします

<!-- PDF p.27; extraction unit 121 -->

| 機能 | chat_model |
| --- | --- |
| 導入事例 | PC上でモデルの推論をシミュレートするために使用される。 |
| パラメータ | メッセージ:テキスト入力は、適切なプロンプトを含む必要があります。 args:top_kなどのサンプリングパラメータなどの推論設定パラメータ。 |
| 返品について | モデルが推論する値。 |

<!-- PDF p.28; extraction unit 122 -->

以下は、例のコードです。

<!-- PDF p.28; extraction unit 123 -->

```text
args ={
   "max_length":128,
   "top_k":1,
   "temperature":0.8,
   "do_sample":True,
   "repetition_penalty":1.1
   }

mesg = "Human: How’s the weather today?\nAssistant:"
print(llm.chat_model(mesg, args))
```

<!-- PDF p.28; extraction unit 124 -->

上記の操作は、RKLLM-Toolkitでモデル変換と定量化のすべてのステップをカバーしています。 異なる要件やアプリケーションシナリオに応じて、ユーザーは、カスタム設定のための異なる構成オプションと定量化方法を選択して、その後の展開を容易にすることができます。

<!-- PDF p.28; extraction unit 125 -->

### 3.2 基板面での推論実装 {#32-inference-implementation-in-board-side}

<!-- PDF p.28; extraction unit 126 -->

この章では、一般的な API インターフェイス関数の使用方法を紹介します。ユーザーは、この章の内容を参照して、C++ コードを構築し、取締役会の RKLLM モデルの推論を実装して、推論結果を得ることができます。RKLLM 基板側の推論実装は次のとおりです。

1)コールバック関数のコールバック() を定義します。

2) RKLLMモデルパラメーター構造 RKLLMParam を定義します。

3) rkllm_init() で RKLLM モデルを初期化します。

4) rkllm_run() とのモデルの推論を実行して下さい。

5) コールバック関数のコールバック() によって返されるリアルタイムのインフェレンス結果を処理する。

6) RKLLMモデルとリリースリソースをrkllm_destroy()で破壊します。 この章のその後、ドキュメントは各ステップの詳細な説明を提供し、関与する機能の詳細な説明を提供します。

<!-- PDF p.29; extraction unit 127 -->

#### 3.2.1 コールバック関数を定義する {#321-define-callback-function}

<!-- PDF p.29; extraction unit 128 -->

コールバック関数は、RKLLMモデルからリアルタイム出力結果を受け取るために使用されます。 RKLLMの初期化とRKLLMモデルの推論プロセス中にコールバック関数に継続的に出力される結果が、毎回1つのトークンのみを返します。 ここでは、コールバック関数が出力結果をターミナルにリアルタイムで印刷する例を示します。

<!-- PDF p.29; extraction unit 129 -->

```text
int callback(RKLLMResult* result, void* userdata, LLMCallState state)
{
   if(state == LLM_RUN_NORMAL){
       printf("%s", result->text);
   }
   if (state == LLM_RUN_FINISH) {
       printf("finish\n");
   } else if (state == LLM_RUN_ERROR){
       printf("\run error\n");
   }
   return 0;
}
```

<!-- PDF p.29; extraction unit 130 -->

1) LLMCallState はステータスフラグで、その特定の定義は以下の通りです。

<!-- PDF p.29; extraction unit 131 -->

LLMCallStateステータスフラグの表 3-8 の説明

<!-- PDF p.29; extraction unit 132 -->

| 定義 | LLMCallState(エルムコールスタディ) |
| --- | --- |
| 導入事例 | RKLLMの現在の実行状態を示すために使用される。 |
| 報酬値 | LLM_RUN_NORMAL: RKLLMモデルが現在進行中であることを示します。 LLM_RUN_FINISH: RKLLMモデルが侵入を終わらせることを示します。 LLM_RUN_WAITING: RKLLMから現在デコードされた文字が完全なUTF-8エンコーディングではなく、次のデコード結果と連結する必要があることを示します。 LLM_RUN_ERROR: エラーが不本質中に発生したことを示します。 |

<!-- PDF p.29; extraction unit 133 -->

コールバック関数の設計プロセス中に、LLMCallState の異なる状態に基づいて、ユーザーは異なるポスト処理動作を設定できます。

<!-- PDF p.29; extraction unit 134 -->

2) RKLLMResult は、戻り値構造であり、その特定の定義は次の通りです。

<!-- PDF p.30; extraction unit 135 -->

表3-9 RKLLM結果構造の解説

<!-- PDF p.30; extraction unit 136 -->

| 定義 | 研究開発 |
| --- | --- |
| 導入事例 | 現行の推論生成結果を返すために使用される。 |
| シュトゥットフィールド | const char* テキスト: 現在の推論によって生成されたテキストコンテンツを示します。 int32_t token_id: 現在の推論によって生成される token_id を示します。 RKLLMResultLogits は、現在の推論中に生成されたログ情報を表現します。 RKLLMInferode が RKLLM_INFER_GET_LOGITS に設定されるときのみ返されます。 RKLLMPerfStat perf: 現在の推論の最後に、パフォーマンス統計を示します。 RKLLM_RUN_FINISH状態にのみデータを返します。 |

<!-- PDF p.30; extraction unit 137 -->

3) RKLLMResultLogits は、戻り値構造であり、その特定の定義は次の通りです。

<!-- PDF p.30; extraction unit 138 -->

表3-9 RKLLMResultLogitsStructureの説明

<!-- PDF p.30; extraction unit 139 -->

| 定義 | RKLLMResultログ |
| --- | --- |
| 導入事例 | 現行の推論生成されたログを返すために使用します。 |
| シュトゥットフィールド | const float* logits: は、現在の推論によって生成されたログを示します。 int vocab_size:indicates は、現在の推論によって生成される token_id をインテグレーションします。 int num_tokens: トークンの回数をインテグレーションします。ユーザーは、vocab_size と num_tokens に基づいてログのサイズを計算することができます。 |

<!-- PDF p.30; extraction unit 140 -->

コールバック関数の設計プロセス中に、RKLLMResult の値に基づいて異なるポスト処理の動作を設定できます。

<!-- PDF p.30; extraction unit 141 -->

#### 3.2.2 RKLLMParamを定義する {#322-define-rkllmparam}

<!-- PDF p.30; extraction unit 142 -->

RKLLMParam構造はRKLLMの詳細情報を記述し、定義するのに使用されています。特定の定義は次のとおりです。

<!-- PDF p.31; extraction unit 143 -->

表3-10 RKLLMParam構造の説明

<!-- PDF p.31; extraction unit 144 -->

| 定義 | カルロラ |
| --- | --- |
| 導入事例 | RKLLMモデルの詳細なパラメータを定義するために使用される。 |
| シュトゥットフィールド | const char* のコンバート model_path : RKLLMモデルファイルへのパス int32_t num_npu_core :モデルの推論中に使われるNPUコアの数; " RK3576 「プラットフォームは、設定可能な範囲[1, 2]を持っています。 " RK3588 " は [1, 3]; ボール use_gpu : プレフィルの加速のためにGPUを使用するかどうか、デフォルトオプションは偽物です。 int32_t max_context_len : 推論中の最大のコンテキスト長さ; int32_t max_new_tokens : 生成されたトークンの最大数が、継承する。 int32_t top_k : top-k sampling は、モデルが予測する最高確率で、トップ K トークンからのみ、次のトークンを選択するためのテキスト生成方法です。 これにより、低確率や無意味トークンを生成するリスクが軽減されます。 上位のk値(例、100)は、より多様なテキスト生成を可能とするトークンの選択を検討し、10など、より低い値が最も有望なトークンに集中し、より保守的なテキストを生成します。 デフォルト値は40です。 フロート top_p : 核サンプリングとも呼ばれるトップPサンプリングは、少なくともpの累積能力を持つトークン群から次のトークンを選択する別のテキスト生成方法です。 トークンの確率とサンプルトークンの数を考慮して多様性と品質のバランスをとります。 より一層のトップP値(例、0.95)は、より多様なテキスト生成を結果的に行い、より低い値(例えば0.5)はより集中的で保守的なテキストを生成します。 デフォルト値は0.9です。 温度を浮動小数メートルにすることで、生成されたテキストのランダム性を制御し、出力トークンの確率分布を調整します。 高温(1.5など)で、よりランダムでクリエイティブな出力を実現。 温度が高ければ、次のトークンを選択する際に、より多様な出力と予期しない出力を実現したほうが、より低い確率でオプションを検討します。 低温(0.5など)で、より集中的かつ保守的な出力をします。 低温は、モデルが高確率トークンを選ぶ可能性が高いことを意味し、より一貫性のある予測可能な出力をもたらします。 0 の温度の極端な場合には、モデルは常に最も確率の高い次のトークンを選択し、毎回同じ出力を生成します。 ランダム性と決定主義のバランスをとり、出力が均一で予測可能で、ランダムで解釈できないようにするために、デフォルト値は0.8です。フロート repeat_penalty : 生成されたテキストのトークンシーケンス繰り返しの発生を制御し、モデルが反復的または単調なテキストを生成するのを防ぐことができます。 値が高い(例、1.5)は、より低い値(例えば、0.9)がより寛大である一方で、繰り返しの強いペナルティを課す。 デフォルト値は1.1です。 フロート frequency_penalty :単語/フレーズの繰り返しを貫通するための要因, 単語/フレーズを使用して確率を全体的に高め、低周波数でそれらを使用する可能性を増加させる要因. 生成されたテキストを多角化させる可能性がありますが、期待通りに理解しにくいテキストや、想定されていないテキストも結果的に生じる可能性があります。 範囲は、デフォルト値の[-2.0, 2.0]で、0のデフォルト値です。 int32_t mirostat: テキスト生成プロセス中に生成されたテキストの品質を積極的に維持するアルゴリズム。 一貫性と多様性のバランスをとり、過度の繰り返し(退屈な罠)や不透明(混乱の罠)による低品質の出力を回避することを目指しています。 値空間は、0 がアルゴリズムを活性化しないと示している {0, 1, 2} で、 mirostat アルゴリズムを使用して 1 が示し、 mirostat 2.0 アルゴリズムを使用して 2 が示す。 mirostat_tau : 生成されたテキストの期待する複雑さ値を表す、 mirostat 用のターゲットエントロピーを設定オプション。 ターゲットエントロピーを調整することで、生成されたテキストのコヒーレンスと多様性のバランスをコントロールできます。 値がより濃縮され、一貫性のあるテキストになります。高い値は、より多様化するテキストを導きます。おそらく、より低い一貫性で。 デフォルト値は5.0です。フロート mirostat_eta : mirostat の学習率を設定できるオプションで、生成されたテキストに対するフィードバックに対するアルゴリズムの応答性に影響します。 学習率が低下すると、学習率が上昇し、アルゴリズムがより敏感になります。 デフォルト値は0.1です。 bool skip_special_token : 特別なトークンをスキップし、そのトークンが終了時など出力されないかどうか &lt; ツイート &gt; . ボオール is_async : 非同期モードを使用するかどうか。 const char img_start *: 複数のモジュール入力イメージのエンコーディングのための開始マーカーを置く選択は、マルチモーダル入力モードで構成する必要があります。 const char img_end *: 複数のモジュール入力イメージのエンコーディングのためのエンド マーカーを置く選択は、マルチモーダル入力モードで構成する必要があります。 const char img_content *: 複数のモジュール入力イメージのエンコーディングのためのコンテンツマーカーを設定するオプション。これは、マルチモーダル入力モードで構成する必要があります。 n_keep : KVキャッシュをクリアする際に、最初に保持するキャッシュエントリの数。 多ターン会話では、 n_keep 値が少なくとも限りある必要があります system_prompt 長尺 長 RKLLM 拡張パラメータ extend_param : 推論を制御するための特別なパラメータ。 |

<!-- PDF p.34; extraction unit 147 -->

表3-11 RKLLM拡張パラメータ構造の説明

<!-- PDF p.34; extraction unit 148 -->

| 定義 | RKLLM 拡張パラメータ |
| --- | --- |
| 導入事例 | 推論を制御するための特別なパラメータ。 |
| シュトゥットフィールド | int32_t base_domain_id : RKLLMモデルの初期化を開始するドメインから、デフォルトは0です。 int8_t embed_flash : メモリを節約するために、フラッシュメモリ内のモデルの語彙を保存するかを制御します。 0 に設定して、無効化と 1 を有効にします。 int8_t enabled_cpus_num : CPU の個数を、推論に使用するように設定します。 チップモデルにより、範囲が異なります。 のために RK3588 /3576、範囲は1-8です;のために RK3562 、範囲は4に置かれるデフォルトと1-4です。 uint32_t enabled_cpus_mask : バイナリマスクを使用して、特定のCPUコアが不妊に用いられる設定を行います。 でん rkllm.h マクロは CPU 番号を表すためにあらかじめ定義されており、フォーマットを使って設定できます。 CPU4 &#124; CPU5 &#124; CPU6 &#124; CPU7. uint8_t n_batch : 並列推論のレベルを設定します。デフォルト値は1です。 int8_t use_cross_attn : 断面の有効化を可能とするかどうかを設定します。 |

<!-- PDF p.34; extraction unit 149 -->

実際のコード構造では、RKLLMParamは、その定義を初期化し、要件に応じて対応するモデルパラメータを設定するために、rkllm_createDefaultParam()関数を呼び出す必要があります。 サンプルコードは以下の通りです。

<!-- PDF p.34; extraction unit 150 -->

```text
RKLLMParam param = rkllm_createDefaultParam();
param.model_path = "model.rkllm";
param.top_k = 1;
param.max_new_tokens = 256;
param.max_context_len = 512;
```

<!-- PDF p.34; extraction unit 151 -->

#### 3.2.3 入力 シュルクットを定義する {#323-define-input-struct}

<!-- PDF p.34; extraction unit 152 -->

異なる入力データ型に対応するため、RKLLMInput 入力struct は定義され、現在 4 つのタイプの入力を受け付けています。テキスト、イメージ、テキスト、トークン ID、およびエンコードされたベクトル。 特定の定義は次のとおりです。

<!-- PDF p.35; extraction unit 153 -->

表3-12 RKLLM入力構造の説明

<!-- PDF p.35; extraction unit 154 -->

| 定義 | RKLLMインプット |
| --- | --- |
| 導入事例 | 入力データの種類が異なる場合 |
| シュトゥットフィールド | RKLLMInputType input_type: 入力モード;  const char* ロール: 入力タイプ、オプション値: ["user", "tool"]; bool enable_thinking: Qwen3の思考モードを有効にするかどうか; union: 具体的に次のフォームを含む異なる入力データ型を保存するために使用される: const char prompt_input*: 自然な言語テキストを渡すために使用されるテキストプロンプト入力; RKLLMEmbedInput embed_input: 処理された特徴ベクトルを表すベクトル入力を埋め込む; RKLLMTokenInput token_input: トークン入力、トークン化されたトークン化されたトークン順序を渡るのに使用される; RKLLMMultiModalInput multimodal_input: 多変種入力は、画像やテキストの結合された入力のような多変種データを渡すことができます; |

<!-- PDF p.35; extraction unit 155 -->

表3-13 RKLLMInputType構造の説明

<!-- PDF p.35; extraction unit 156 -->

| 定義 | RKLLM入力タイプ |
| --- | --- |
| 導入事例 | 入力データの型を表すために使用される。 |
| 報酬値 | RKLLM_INPUT_PROMPT: 入力データが文句のテキストであることを示します。 RKLLM_INPUT_TOKEN: 入力データがトークンIDであることを示します。 RKLLM_INPUT_EMBED: 入力データがエンコードされたベクトルであることを示します。 RKLLM_INPUT_MULTIMODAL: 入力データが画像とテキストで構成されていることを示します。 |

<!-- PDF p.36; extraction unit 157 -->

入力データは、テキストが平文の場合、input_data を使用して直接入力できます。入力データがトークン ID、エンコードされたベクトル、画像、テキストで構成されるとき、RKLLMInput は RKLLMTokenInput、RKLLMEmbedInput、RKLLMMultiModalInput 構造と組み合わせて使用する必要があります。具体的な導入は次のとおりです。

<!-- PDF p.36; extraction unit 158 -->

1) RKLLMTokenInput は、トークン ID を受け取る入力 struct です。特定の定義は次のとおりです。

<!-- PDF p.36; extraction unit 159 -->

表3-14 RKLLMTokenInput構造の説明

<!-- PDF p.36; extraction unit 160 -->

| 定義 | RKLLMトークン入力 |
| --- | --- |
| 導入事例 | token_idデータを受信するために使用される。 |
| シュトゥットフィールド | int32_t input_ids*:入力トークンIDのメモリポインター。 size_t n_tokens: 入力データ内のトークンの数。 |

<!-- PDF p.36; extraction unit 161 -->

2) RKLLMEmbedInput は、エンコードされたベクトルを受信する入力 struct です。特定の定義は次のとおりです。

<!-- PDF p.36; extraction unit 162 -->

表3-15 RKLLMEmbedInput構造の説明

<!-- PDF p.36; extraction unit 163 -->

| 定義 | カルムブドインプット |
| --- | --- |
| 導入事例 | 埋め込むデータを受け取るのに使用されて。 |
| シュトゥットフィールド | float embed*: 入力トークンの埋め込みのためのメモリポインタ。 size_t n_tokens: 入力データ内のトークンの数。 |

<!-- PDF p.36; extraction unit 164 -->

3) RKLLMMultiModalInput は、画像やテキストを受信する入力 struct です。特定の定義は次のとおりです。

<!-- PDF p.37; extraction unit 165 -->

表3-16 RKLLMMultiModalInputの構造の説明

<!-- PDF p.37; extraction unit 166 -->

| 定義 | RKLLMMultiModalInput(RKLLMMultiModalInput)の特長 |
| --- | --- |
| 導入事例 | 映像やテキストデータを受信するために使用します。 |
| シュトゥットフィールド | charプロンプト*: 入力テキストのメモリポインタ。入力イメージの埋め込みのためのimage_embed*:記憶ポインタ。 size_t n_image_tokens: 入力イメージの埋め込みのためのトークンの数。 size_t n_image:入力画像の数;複数の連続フレームの入力をサポートしています。 size_t image_width: 計算のembeddings に使用する入力イメージの幅は、mrope の計算変数に使用されます。 size_t image_height: 計算の埋め込み時に使用される入力画像の高さ、mropeの計算パラメーターに使用されます。 |

<!-- PDF p.37; extraction unit 167 -->

RKLLMは異なる推論モードをサポートし、RKLLMInferParam構造を定義します。 現在、インフェレンスプロセス中にプリロードされたLoRAモデルとの共同推論をサポートしたり、その後の推論加速のためにPrompt Cacheを保存したりします。 特定の定義は次のとおりです。

<!-- PDF p.38; extraction unit 168 -->

表3-17 RKLLMInferParam構造の説明

<!-- PDF p.38; extraction unit 169 -->

| 定義 | RKLLMInferParam(RKLLMInferParam)の使い方 |
| --- | --- |
| 導入事例 | 異なる推論モードを定義するために使用します。 |
| シュトゥットフィールド | RKLLMInferModeモード: 推論モード、RKLLM_INFER_GENERATEの正常な推論モードおよびRKLLM_INFER_GET_LOGITS付加的な丸太の反論モードを支える。 RKLLMLoraParam lora_params*: 複数の LoRA がロードされるとき、どの LoRA が推論するかを選択するために使用される Inference の間に使用される LoRA のパラメーター構成。 LoRAが不要であればNULLに設定します。 RKLLMPromptCacheParam prompt_cache_params*: 推論中にPrompt Cacheを使用するためのパラメータ設定。 プロンプトキャッシュ生成が不要の場合、NULLに設定します。 keep_history: 推論中に歴史的文脈を保持するかどうかを示す。 複数ターン会話で1セット。 |

<!-- PDF p.38; extraction unit 170 -->

表3-18 RKLLMLoraParam構造の説明

<!-- PDF p.38; extraction unit 171 -->

| 定義 | RKLLMLoraParam(ルカルモラ) |
| --- | --- |
| 導入事例 | 推論中に LoRA を使用するパラメーターを定義するために使用します。 |
| シュトゥットフィールド | const char lora_adapter_name*: 推論中に使われる LoRAの名前。 |

<!-- PDF p.38; extraction unit 172 -->

表3-19 RKLLMPromptCacheParam構造の説明

<!-- PDF p.38; extraction unit 173 -->

| 定義 | RKLLMPromptCacheParam(RKLLM)の使い方 |
| --- | --- |
| 導入事例 | 推論中にPrompt Cacheを使用するパラメータを定義するために使用される。 |
| シュトゥットフィールド | int save_prompt_cache: 侵入時にPrompt Cacheを保存するかどうかを示します。 1 は、それが必須であり、 0 はそれではありません。  const char prompt_cache_path*: 子猫の子猫を保存するためのパス。 設定されていない場合は、デフォルトは "./prompt_cache.bin" です。 |

<!-- PDF p.39; extraction unit 174 -->

以下は、RKLLMPromptCacheParam の使用例です。

<!-- PDF p.39; extraction unit 175 -->

```text
// Initialize and Set Prompt Cache Parameters(if needed)
RKLLMPromptCacheParam prompt_cache_params;
// Enable saving Prompt Cache
prompt_cache_params.save_prompt_cache = true;
// Specify cache file path
prompt_cache_params.prompt_cache_path = "./prompt_cache.bin";
rkllm_infer_params.prompt_cache_params = &prompt_cache_params;
```

<!-- PDF p.39; extraction unit 176 -->

#### 3.2.4 初期化モデル {#324-initialize-model}

<!-- PDF p.39; extraction unit 177 -->

モデルの初期化の前に、LMHandle ハンドルを事前に定義する必要があります。このハンドルは、モデルの初期化、推論、リソースリリースプロセスに使用されます。これらの 3 つのプロセスを渡る LLMHandle ハンドルオブジェクトを統一することによってのみ、モデルの推論プロセスが正しく完了できることに注意してください。モデルの推論前に、ユーザーは rkllm_init() 関数を介してモデル初期化を完了する必要があります。特定の関数定義は次のとおりです。

<!-- PDF p.39; extraction unit 178 -->

表3-20はrkllm_init機能のためのインターフェイス指定をインターフェイスさせます

<!-- PDF p.39; extraction unit 179 -->

| 機能 | rkllm_init |
| --- | --- |
| 導入事例 | RKLLMモデルの特定のパラメータと推論設定を初期化するために使用される。 |
| パラメータ | LLMHandle* ハンドル: 対応するハンドルにモデルを登録して、その後のインフェレンスとリリースコールを呼び出します。 RKLLMParam* パラメータ構造はモデルで定義されます。 LLMResultCallback: モデルからリアルタイム出力を受信し、処理するために使用されるコールバック関数です。 |
| 返品について | 0 は初期化プロセスが正常であることを示します。-1 は初期化の失敗を示します。 |

<!-- PDF p.39; extraction unit 180 -->

以下は、例のコードです。

<!-- PDF p.39; extraction unit 181 -->

```text
LLMHandle llmHandle = nullptr;
rkllm_init(&llmHandle, &param, callback);
```

<!-- PDF p.40; extraction unit 182 -->

#### 3.2.5 推論モデル {#325-inference-model}

<!-- PDF p.40; extraction unit 183 -->

RKLLMモデルの初期化プロセスが完了すると、rkllm_run() 関数を使ってモデルの推論を実行できます。 リアルタイムの推論結果は、初期化時に定義されたコールバック関数を使用して処理することができます。 rkllm_run() の特定の関数定義は次のとおりです。

<!-- PDF p.40; extraction unit 184 -->

表3-21 rkllm_run機能のためのインターフェイス指定

<!-- PDF p.40; extraction unit 185 -->

| 機能 | rkllm_run |
| --- | --- |
| 導入事例 | 初期化したRKLLMモデルを用いた結果の推論を実行するために使用します。 |
| パラメータ | LLMHandle ハンドル:モデル初期化時に登録された対象ハンドル。 RKLLMInput rkllm_input*:モデルの不燃のための入力データ。 詳細は、入力構造の定義のセクション3.2.3を参照してください。 RKLLMInferParam rkllm_infer_params*:モデル推論プロセスの間に渡る変数。 詳細は、入力構造の定義でセクション 3.2.3 を参照してください。 void* userdata: user-defined 関数ポインタは、通常デフォルトで NULL に設定されます。 |
| 返品について | 0 はモデルの推論が普通動くことを示します;-1 はモデルの不当を呼ぶ失敗を示します; |

<!-- PDF p.40; extraction unit 186 -->

#### 3.2.6 中断されたモデル 推論 {#326-interrupt-model-inference}

<!-- PDF p.40; extraction unit 187 -->

モデルの推論中に、ユーザーは、rkllm_abort() 関数を呼び出して、推論プロセスを中断することができます。特定の関数定義は次のとおりです。

<!-- PDF p.40; extraction unit 188 -->

表3-22はrkllm_abort機能のためのインターフェイス指定にインターフェイスします

<!-- PDF p.40; extraction unit 189 -->

| 機能 | rkllm_ アーク |
| --- | --- |
| 導入事例 | RKLLMモデルの推論プロセスを中断するのに使用される。 |
| パラメータ | LLMHandle ハンドル:モデル初期化時に登録されたターゲットハンドル。 |
| 返品について | 0 はモデルの中断を成功させる;-1 はモデルを割く失敗を示す。 |

<!-- PDF p.41; extraction unit 190 -->

#### 3.2.7 リリースモデル {#327-release-model}

<!-- PDF p.41; extraction unit 191 -->

全てのモデルの不本意呼び出しが完了したら、ユーザーは、RKLLMモデルを破壊し、CPU、GPU、NPUコンピューティングリソースを割り当てるrkllm_destroy()関数を呼び出す必要があります。 特定の関数定義は次のとおりです。

<!-- PDF p.41; extraction unit 192 -->

表3-23 rkllm_destroy機能のためのインターフェイス指定

<!-- PDF p.41; extraction unit 193 -->

| 機能 | rkllm_ 破壊する |
| --- | --- |
| 導入事例 | RKLLMモデルを破壊し、すべてのコンピューティングリソースを解放するために使用される。 |
| パラメータ | LLMHandle ハンドル:モデル初期化時に登録されたターゲットハンドル。 |
| 返品について | 0 は RKLLM モデルの破壊と解放を表します。-1 はモデルを解放する失敗を示します。 |

<!-- PDF p.41; extraction unit 194 -->

以下は、例のコードです。

<!-- PDF p.41; extraction unit 195 -->

```text
// llmHandle is the the target handle registered
rkllm_destroy(llmHandle);
```

<!-- PDF p.41; extraction unit 196 -->

#### 3.2.8 負荷 LoRA モデル {#328-load-lora-model}

<!-- PDF p.41; extraction unit 197 -->

RKLLMは、ローラモデルを同時に実行するサポートをしています。 rkllm_runインターフェイスを呼び出す前に、rkllm_load_loraインターフェイスを介してローラモデルを読み込むことができます。 RKLLMは複数のロラモデルをロードすることができます。 rkllm_load_loraへの各呼び出しは、1 LoRAモデルをロードします。 特定の関数の定義は次のとおりです。

<!-- PDF p.41; extraction unit 198 -->

表3-24 rkllm_load_lora機能のためのインターフェイス指定

<!-- PDF p.41; extraction unit 199 -->

| 機能 | rkllm_load_lora |
| --- | --- |
| 導入事例 | ベースモデルのLoRAモデルをロードするために使用されます。 |
| パラメータ | LLMHandle ハンドル:モデル初期化時に登録された対象ハンドル。 セクション 3.2.4 を参照してモデルを初期化します。 RKLLMLoraAdapter lora_adapter*: LoRAモデルをロードするためのパラメータ。 |
| 返品について | 0 は LoRA モデルが正常にロードされたことを示します。-1 はモデルの読み込みに失敗しました。 |

<!-- PDF p.42; extraction unit 200 -->

表3-25 RKLLMLoraの適応体の構造の説明

<!-- PDF p.42; extraction unit 201 -->

| 定義 | RKLLMLoraアダプター |
| --- | --- |
| 導入事例 | LoRAモデルをロードするときにパラメーターを設定するために使用されます。 |
| シュトゥットフィールド | const char* lora_adapter_path: LoRAモデルへのパスをロードします。 const char* lora_adapter_name: ロードされるべきLoRAモデルの名前、ユーザによって定義される、推論中に指定されたLoRAを選択するために使用される。 フロートスケール: LoRAモデルが推論中にベースモデルのパラメータを調整する度。 |

<!-- PDF p.42; extraction unit 202 -->

LoRA をロードするためのコードは次のとおりです。

<!-- PDF p.42; extraction unit 203 -->

```text
RKLLMLoraAdapter lora_adapter;
memset(&lora_adapter, 0, sizeof(RKLLMLoraAdapter));
lora_adapter.lora_adapter_path = "lora.rkllm";
lora_adapter.lora_adapter_name = "lora_name";
lora_adapter.scale = 1.0;
ret = rkllm_load_lora(llmHandle, &lora_adapter);
if (ret != 0) {
   printf("\nload lora failed\n");
}
```

<!-- PDF p.42; extraction unit 204 -->

#### 3.2.9 ロードプロンプトキャッシュ {#329-load-prompt-cache}

<!-- PDF p.42; extraction unit 205 -->

モデルの推論プロセス中に、プレフィルステージは、特に、プロンプトが長いときに計算されたリソースと時間をかなり多く消費します。 このプロセスを加速するために、RKLLMはファイルからPrompt Cacheをロードするのをサポートしています。 キャッシュされたコンテンツを再利用することにより、プレフィルステージで費やした時間を大幅に削減し、全体的な推論効率を改善することができます。 侵入のためのrkllm_runインターフェイスを呼び出す前に、prompt_cache_paramsパラメータが正しく設定されていることを確認してください。 このステップでは、モデルが不当後に対応するPrompt Cacheファイルを生成することができます。 最初の時間に不本性を実行すると、システムは自動的にPrompt Cacheファイルを作成します。 このファイルは、その後のタスクで再利用することができるPrefillステージに必要な中間結果が含まれています。 その後の推論タスクでは、rkllm_load_prompt_cache インターフェイスを呼び出すことで、以前に生成された Prompt Cache ファイルを読み込むことができます。特定の関数定義は以下の通りです。

<!-- PDF p.43; extraction unit 206 -->

表3-26 rkllm_load_prompt_cache機能のためのインターフェイス指定

<!-- PDF p.43; extraction unit 207 -->

| 機能 | rkllm_load_prompt_cache |
| --- | --- |
| 導入事例 | プロンプトキャッシュファイルをロードするために使用します。 |
| パラメータ | LLMHandle ハンドル: モデル初期化中に登録されたターゲットハンドル(セクション 3.2.4 初期化モデルを参照)。 const char* prompt_cache_path: 読み込まれる Prompt Cache ファイルへのパス。 |
| 返品について | 0 は、プロンプトキャッシュファイルが正常にロードされたことを示します。-1 は読み込みが失敗したことを示します。 |

<!-- PDF p.43; extraction unit 208 -->

表3-27 rkllm_release_prompt_cache機能のためのインターフェイス指定

<!-- PDF p.43; extraction unit 209 -->

| 機能 | rkllm_release_prompt_cache |
| --- | --- |
| 導入事例 | プロンプトキャッシュを解放するために使用される。 |
| パラメータ | LLMHandle ハンドル:モデル初期化時に登録された対象ハンドル(セクション 3.2.4 初期化モデルを参照)。 |
| 返品について | 0 は、Prompt Cache モデルが正常にリリースされたことを示します。-1 はモデルリリースが失敗したことを示しています。 |

<!-- PDF p.43; extraction unit 210 -->

注: RKLLM は、先頭から prompt_cache と同じ入力の部分を検出します。 入力形式が PROMPT_PREFIX + テキスト + PROMPT_POSTFIX と固定されている場合は、Prompt Cache を PROMPT_PREFIX の一部だけ生成できます。 読み込み後、結果のこの部分を後続の推論で再使用できます。 RKLLMは複数のPrompt Cacheファイルを生成するのをサポートしています。 異なるPrompt Cacheファイルが必要となる場合は、対応するファイルを単に読み込むことができます。 別のPrompt Cacheファイルに切り替える必要がある場合や、ロードされたPrompt Cacheを必要としなくなった場合は、明示的にrkllm_release_prompt_cacheインターフェイスを呼び出してリリースしてください。

<!-- PDF p.44; extraction unit 211 -->

ここでは、Prompt Cacheをロードするためのコードです。

<!-- PDF p.44; extraction unit 212 -->

```text
// Initialize and set the Prompt Cache parameters, then call the run interface to generate the Prompt Cache file.

RKLLMPromptCacheParam prompt_cache_params;
// Whether to save the prompt cache
prompt_cache_params.save_prompt_cache = true;
// If you need to save the prompt cache, specify the absolute path of the cache file.
prompt_cache_params.prompt_cache_path = "/data/prompt_cache.bin";
rkllm_infer_params.prompt_cache_params = &prompt_cache_params;
rkllm_infer_params.mode = RKLLM_INFER_GENERATE;
rkllm_input.input_type = RKLLM_INPUT_PROMPT;
rkllm_input.prompt_input = (char *)prompt.c_str();
rkllm_run(llmHandle, &rkllm_input, &rkllm_infer_params, NULL);
// Load the prompt cache file to reduce prefill time.
rkllm_load_prompt_cache(llmHandle, "./prompt_cache.bin");
if (ret != 0) {
   printf("\nload Prompt Cache failed\n");
}
rkllm_run(llmHandle, &rkllm_input, &rkllm_infer_params, NULL);
```

<!-- PDF p.44; extraction unit 213 -->

#### 3.2.10 KVキャッシュ管理 {#3210-kv-cache-management}

<!-- PDF p.44; extraction unit 214 -->

RKLLMは、単一のターンとマルチターンの対話の両方に使用できるKVキャッシュの手動クリアをサポートしています。 キャッシュクリア機能を呼び出すと、keep_system_promptが1に設定されている場合、システムプロンプト(現時点で)が保持されます。 そうでなければ、キャッシュ全体が消去されます。 関数定義は次のとおりです。

<!-- PDF p.45; extraction unit 215 -->

表3-28はrkllm_clear_kv_cache機能のためのインターフェイス指定をインターフェイスさせます

<!-- PDF p.45; extraction unit 216 -->

| 機能 | rkllm_clear_kv_cache |
| --- | --- |
| 導入事例 | KVキャッシュをクリアするために使用します。 |
| パラメータ | LLMHandle ハンドル:モデル初期化時に登録された対象ハンドル(セクション 3.2.4 初期化モデルを参照)。 keep_system_prompt:システムプロンプト(1を保持する、0をクリアする)を保持するかどうか。 start_pos: 削除されるKVキャッシュの開始位置ID、start_posポジションの包括的なもの、使用する必要はありません。手動でnullptrに設定してください。 end_pos: 削除されるKVキャッシュの終了位置ID、end_posポジションの排他的な、使用する必要はありません。手動でnullptrに設定してください。 Note: 設定されたポジションで KV キャッシュを削除することは、一時停止モードの不本機能を使用する場合にのみサポートされます。 特定の範囲[start_pos, end_pos]が提供されている場合、keep_system_promptは無視され、この範囲内のkvキャッシュは代わりにクリアされます。 |
| 返品について | 0: KVキャッシュのクリアを成功させるための指示。-1:KVキャッシュをクリアする失敗を示す。 |

<!-- PDF p.45; extraction unit 217 -->

#### 3.2.11チャットテンプレート設定 {#3211-chat-template-settings}

<!-- PDF p.45; extraction unit 218 -->

ユーザーがテキストを入力すると、RKLLMはテキストをプリプロセッシングします。 プリプロセッシング時に、HuggingFaceモデルのchat_templateフィールドに基づいて、自動的にプロンプトテンプレートを解析し、適用します。 tokenizer_config.jsonファイル. カスタマイズが必要な場合は、次の機能を使用してリセットできます。 ここでは、system_prompt は、モデルの動作を導くためのシステムプロンプトとして機能します。 prompt_prefix は、ユーザ入力の前に追加された接頭辞です。 prompt_postfix は、ユーザ入力後に追加された接尾辞です。 特定の関数定義は、次のようになります。 ユーザーがテンプレートをリセットした後、enable_thinkingオプションは無効になり、ユーザーはカスタムプロンプト内で設定する必要があります。

<!-- PDF p.46; extraction unit 219 -->

表3-29はrkllm_set_chat_template機能のためのインターフェイス指定にインターフェイスします

<!-- PDF p.46; extraction unit 220 -->

| 機能 | rkllm_set_chat_template |
| --- | --- |
| 導入事例 | プロンプトテンプレートを設定するために使用されます。 |
| パラメータ | LLMHandle ハンドル:モデル初期化時に登録された対象ハンドル(セクション 3.2.4 初期化モデルを参照)。 system_prompt: システムのプロンプトはモデルの動作を導きます。 prompt_prefix: ユーザ入力前の接頭辞。 prompt_postfix: ユーザ入力後のサフィックス。 |
| 返品について | 0:チャットテンプレートの成功を示す。 -1:チャットテンプレートを設定できなかったことを示します。 |

<!-- PDF p.46; extraction unit 221 -->

#### 3.2.12 関数呼び出し設定 {#3212-function-calling-settings}

<!-- PDF p.46; extraction unit 222 -->

RKLLMは、関数呼び出しによるモデルと外部システム間の構造化された相互作用をサポートし、大規模な言語モデルの機能を拡張し、知識の増強や正確なデータ検索などのタスクでのパフォーマンスを向上させることができます。 関数呼び出しモードが有効になっている場合、アプリケーションは、モデルに関数定義を渡すことができます。 ユーザーのクエリに基づいて、モデルは、関数呼び出しが必要かどうかを決定し、指定されたフォーマットでコールリクエストを出力します。 アプリケーションは、モデルの結果をモデルに基づいて、対応する関数を呼び出すと、RKLLMは、関数の呼び出しを継続して、関数の動作を再開するようにします。

<!-- PDF p.47; extraction unit 223 -->

表3-30はrkllm_set_chat_template機能のためのインターフェイス指定をインターフェイスさせます

<!-- PDF p.47; extraction unit 224 -->

| 機能 | rkllm_set_function_tools |
| --- | --- |
| 導入事例 | 関数 システムのプロンプト、ツール関数の定義、およびツール応答識別子を含む構成を呼び出します。 |
| パラメータ | LLMHandle ハンドル:モデル初期化時に登録された対象ハンドル(セクション 3.2.4 初期化モデルを参照)。 system_prompt: システムのプロンプトはモデルの動作を導きます。ツール: json-formatted関数定義文字列は、その名前、目的、パラメータフォーマットを含む利用可能な関数を記述します。 tool_response_str: ツール関数呼び出し結果の識別子タグ, 通常の会話コンテンツからそれらを区別するために使用される. |
| 返品について | 0: 成功した構成を示します。-1: は設定の失敗を示します。 |

<!-- PDF p.47; extraction unit 225 -->

例:まずツールを構成します。

```text
std::string system_prompt = "You are Qwen, created by Alibaba Cloud. You are a helpful assistant.\n\nCurrent Date: 2024-09-30";
std::string tools = R"([
   {
       "type": "function",
       "function": {
          "name": "get_current_temperature",
          "description": "Get current temperature at a location.",
          "parameters": {
             "type": "object",
             "properties": {
                 "location": {
                    "type": "string",
                    "description": "The location to get the temperature for, in the format \"City, State, Country\"."
                 },
                 "unit": {
                    "type": "string",
                    "enum": ["celsius", "fahrenheit"],
                    "description": "The unit to return the temperature in. Defaults to \"celsius\"."
                 }
             },
             "required": ["location"]
          }
       }
   },
   {
       "type": "function",
       "function": {
          "name": "get_temperature_date",
          "description": "Get temperature at a location and date.",
          "parameters": {
             "type": "object",
             "properties": {
                 "location": {
                    "type": "string",
                    "description": "The location to get the temperature for, in the format \"City, State, Country\"."
                 },
                 "date": {
                    "type": "string",
                    "description": "The date to get the temperature for, in the format \"Year-Month-Day\"."
                 },
                 "unit": {
                    "type": "string",
                    "enum": ["celsius", "fahrenheit"],
                    "description": "The unit to return the temperature in. Defaults to \"celsius\"."
                 }
             },
             "required": ["location", "date"]
          }
       }
   }
])";

rkllm_set_function_tools(llmHandle, system_prompt.c_str(),
tools.c_str(), "tool_response");
```

<!-- PDF p.48; extraction unit 227 -->

次に、推論プロセス中に、rkllm_runと統合して、関数呼び出しチェーンを実装します。

<!-- PDF p.49; extraction unit 228 -->

```text
// User's question
RKLLMInferParam rkllm_infer_params;
memset(&rkllm_infer_params, 0, sizeof(RKLLMInferParam));
rkllm_infer_params.mode = RKLLM_INFER_GENERATE;
rkllm_infer_params.keep_history = 0;

RKLLMInput rkllm_input;
rkllm_input.input_type = RKLLM_INPUT_PROMPT;
rkllm_input.enable_thinking = false;

rkllm_input.role = "user";
rkllm_input.prompt_input = "What's the temperature in San Francisco now? How about tomorrow?";

rkllm_run(llmHandle, &rkllm_input, &rkllm_infer_params, NULL);

// the first call to rkllm_run will return the name of the tool function that needs to be called;

<tool_call>
{"name": "get_current_temperature", "arguments": {"location": "San Francisco"}}
</tool_call>
<tool_call>
{"name": "get_temperature_date", "arguments": {"location": "San Francisco", "date": "2024-10-01"}}
</tool_call>

// return the tool call result to llm, and the role must be set to "tool"

rkllm_input.role = "tool";
rkllm_input.prompt_input = R"([
   {
       "temperature": 26.1,
       "location": "San Francisco",
       "unit": "celsius"
   },
   {
       "temperature": 25.9,
       "location": "San Francisco",
       "date": "2024-09-30",
       "unit": "celsius"
   }
])";

rkllm_run(llmHandle, &rkllm_input, &rkllm_infer_params, NULL);

// final result
"The current temperature in San Francisco is 26.1°C. Tomorrow, the temperature is expected to be 25.9°C."
```

<!-- PDF p.50; extraction unit 229 -->

#### 3.2.13 クロス テンション設定 {#3213-cross-attention-settings}

<!-- PDF p.50; extraction unit 230 -->

RKLLMは、クロスアテンションの不本性をサポートしています。ユーザーは、エンコーダが生成したK/Vキャッシュ、マスク、および位置情報を次の機能を介してクロスアテンション計算するためのデコーダーに入力することができます。クロスアテンションはカスタムモデルの推論のためにのみサポートされています。モデル変換方法はセクション3.1.6で詳しくあります。

<!-- PDF p.50; extraction unit 231 -->

表3-31はrkllm_set_cross_attn_params機能のためのインターフェイス指定にインターフェイスします

<!-- PDF p.50; extraction unit 232 -->

| 機能 | rkllm_set_cross_attn_params |
| --- | --- |
| 導入事例 | 断面保持パラメータの設定に使用されます。 |
| パラメータ | LLMHandle ハンドル:モデル初期化時に登録された対象ハンドル(セクション 3.2.4 初期化モデルを参照)。 RKLLMCrossAttnParam* cross_attn_params: 断面保存パラメータ。 |
| 返品について | 0: 成功した構成を示します。-1: は設定の失敗を示します。 |

<!-- PDF p.50; extraction unit 233 -->

表3-32 RKLLMCrossAttnParam構造の説明

<!-- PDF p.50; extraction unit 234 -->

| 機能 | RKLLMクロスアットンパラメータ |
| --- | --- |
| 導入事例 | 断面保持パラメータ |
| シュトゥットフィールド | - float* encoder_k_cache: エンコーダ出力キーキャッシュのポインタ - float* encoder_v_cache: エンコーダ出力値キャッシュへのポインタ - float*エンコーダマスク:エンコーダの注意マスク - int32_t* encoder_pos: 入力トークンの位置情報 - int* num_tokens: エンコーダに入力トークンの数 |

<!-- PDF p.51; extraction unit 235 -->

#### 3.2.14 マルチバッチ並列推論 {#3214-multi-batch-parallel-inference}

<!-- PDF p.51; extraction unit 236 -->

RKLLMは複数のバッチの同時推論をサポートしています(それはバッチの数が8を超えないことを推奨しています)。以下は、2つのバッチを使用して推論するための例です。

<!-- PDF p.51; extraction unit 237 -->

 モデルを初期化する際には、param.extend_param.n_batch パラメータは2.にチェックする必要があります。 • 複数のバッチを推論するために使用する場合、コールバックの RKLLMInput と RKLLMResult は、 n_batch のサイズの配列です。 • すべてのバッチの推論結果は、コールバックで同期的に返されます。 特定のバッチのトークン ID が終わると、それはバッチ処理時にのみ、バッチ処理を行う必要があります。

<!-- PDF p.52; extraction unit 238 -->

```text
#include <string.h>
#include <unistd.h>
#include <string>
#include "rkllm.h"
#include <fstream>
#include <iostream>
#include <csignal>
#include <vector>

using namespace std;
LLMHandle llmHandle = nullptr;

std::string output_texts[10];

int callback(RKLLMResult *result, void *userdata, LLMCallState state)
{
   if (state == RKLLM_RUN_FINISH)
   {
       printf("\nrkllm run finish\n");
   } else if (state == RKLLM_RUN_ERROR) {
       printf("\nrkllm run error\n");
   } else if (state == RKLLM_RUN_NORMAL) {
       RKLLMResult batch1 = result[0];
       RKLLMResult batch2 = result[1];
       if (batch1.text) {
          output_texts[0] += batch1.text;
          printf("batch 0 %s\n", output_texts[0].c_str());
       }
       if (batch2.text) {
          output_texts[1] += batch2.text;;
          printf("batch 1 %s\n", output_texts[1].c_str());
       }
   }
   return 0;
}

int main(int argc, char **argv)
{
   if (argc < 4) {
       std::cerr << "Usage: " << argv[0] << " model_path max_new_tokens max_context_len\n";
       return 1;
   }

   RKLLMParam param = rkllm_createDefaultParam();
   param.model_path = argv[1];
   param.top_k = 1;
   param.top_p = 0.95;
   param.temperature = 0.8;
   param.repeat_penalty = 1.1;
   param.frequency_penalty = 0.0;
   param.presence_penalty = 0.0;
   param.max_new_tokens = std::atoi(argv[2]);
   param.max_context_len = std::atoi(argv[3]);
   param.skip_special_token = true;
   param.extend_param.base_domain_id = 0;
   param.extend_param.embed_flash = 1;
   param.extend_param.n_batch = 2;
   int ret = rkllm_init(&llmHandle, &param, callback);
   if (ret == 0){
       printf("rkllm init success\n");
   } else {
       printf("rkllm init failed\n");
       exit_handler(-1);
   }

   RKLLMInput rkllm_input[2];
   memset(&rkllm_input, 0, sizeof(RKLLMInput)*2);
   RKLLMInferParam rkllm_infer_params;
   memset(&rkllm_infer_params, 0, sizeof(RKLLMInferParam));
   output_texts[0].clear();
   output_texts[1].clear();

   rkllm_infer_params.mode = RKLLM_INFER_GENERATE;
   rkllm_infer_params.keep_history = 0;

   rkllm_input[0].input_type = RKLLM_INPUT_PROMPT;
   rkllm_input[0].role = "user";
   rkllm_input[0].enable_thinking = false;
   rkllm_input[0].prompt_input = "上联: 江边惯看千帆过";

   rkllm_input[1].input_type = RKLLM_INPUT_PROMPT;
   rkllm_input[1].role = "user";
   rkllm_input[1].enable_thinking = false;
   rkllm_input[1].prompt_input = "以咏梅为题目，帮我写一首古诗，要求包含梅花、白雪等元素。";

   printf("robot: ");
   rkllm_run(llmHandle, &rkllm_input[0], &rkllm_infer_params, NULL);

   rkllm_destroy(llmHandle);
   return 0;
}
```

<!-- PDF p.53; extraction unit 240 -->

#### 3.2.15 モデル推論のヒューズ {#3215-model-inference-pause}

<!-- PDF p.53; extraction unit 241 -->

RKLLMはコールバックで1を返すことで、一回モードのパユース推論をサポートしています。 不当がパワフルされると、KVキャッシュはクリアされず、ユーザーは入力を変更し、その後rkllm_runを呼び出して、推論を再開することができます。

<!-- PDF p.53; extraction unit 242 -->

#### 3.2.16 モデル性能データコールバック {#3216-model-performance-data-callback}

<!-- PDF p.53; extraction unit 243 -->

RKLLMは、推論プロセスの最後に単一の推論のための戻り値データをサポートしています。これは、プレフィルとデコードの推論、トークン数、メモリ使用量に費やした合計時間を含みます。返されたデータの構造は、次の通り定義されます。

<!-- PDF p.54; extraction unit 244 -->

表3-33 RKLLMPerStat構造の説明

<!-- PDF p.54; extraction unit 245 -->

| 定義 | RKLLMPerfStat の特長 |
| --- | --- |
| 導入事例 | 戻りモデル推論性能データ |
| シュトゥットフィールド | - フロートprefill_time_ms:プレフィルステージで費やした合計時間、ミリ秒 - int prefill_tokens:プレフィルステージのトークンの総数 - フロートgenerate_time_ms:生成ステージで費やされた合計時間、 ミリ秒単位 - int generate_tokens:生成ステージのトークンの総数 - フロートmemory_usage_mb:侵入プロセス中のメモリ使用量、メガバイトでVmHWMによって測定される |

<!-- PDF p.54; extraction unit 246 -->

### 3.3 基板面推論例 {#33-board-side-inference-example}

<!-- PDF p.54; extraction unit 247 -->

ディレクトリ、例/rkllm_api_demoは、ボードサイト上の推論のためのC++プロジェクトを含みます。そして、このドキュメントで同期的に更新されます。さらに、コンパイルスクリプトは、ユーザーがプロジェクトのコンパイルとRKLLMモデルの基板側の推論を容易にするために提供されます。

<!-- PDF p.54; extraction unit 248 -->

#### 3.3.1 事例集の完全コード {#331-complete-code-of-example-project}

<!-- PDF p.54; extraction unit 249 -->

推論コールのC++コードの例は、ツールチェーンの例/rkllm_api_demo/deploy/srcディレクトリにあります。 llm_demo.cppファイルは、大規模な言語モデルの推論の例として機能します。 これらの例には、モデルの初期化、推論、コールバック関数による出力処理、モデルリソースのリリースなど、フルプロセスが含まれます。 ユーザーは、適切な機能を実行するための関連コードを参照することができます。

<!-- PDF p.54; extraction unit 250 -->

#### 3.3.2 事例紹介プロジェクト {#332-instructions-for-example-project}

<!-- PDF p.54; extraction unit 251 -->

例/rkllm_api_demo/deploy のディレクトリでは、RKLLM モデルの侵入を呼び込むためのサンプルコードが含まれているだけでなく、コンパイルスクリプト build-android.sh とビルド linux.sh も含まれます。 このセクションでは、コンパイルを行うサンプルコードの使用方法について簡単な説明を提供します。

<!-- PDF p.55; extraction unit 252 -->

build-linux.shスクリプトを使用して、Linuxシステム用の実行ファイル: まず、ユーザーは、セクション2.3のコンパイルツールの推奨バージョンが10.2以上であることに注目して、独自の方法でクロスコンパイルツールを用意する必要があります。 コンパイルプロセスの前に、ユーザーはbuild-linux.sh自体でクロスコンパイルツールへのパスを交換する必要があります。

<!-- PDF p.55; extraction unit 253 -->

```text
# Set the path of the cross-compiler GCC_COMPILER_PATH=~/gcc-arm-10.2-2020.11-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu
```

<!-- PDF p.55; extraction unit 254 -->

続いて、ユーザーはコンパイルプロセスを開始するためにbuild-linux.shを使うことができます。コンパイルが完了すると、ユーザーは対応するllm_demoプログラムを入手し、インストール/demo_linux_aarch64 / llm_demoディレクトリにインストールされます。これに従い、実行ファイル、ライブラリフォルダ、およびRKLLMモデル(RKLLM-Toolkitツールを使用して事前に変換および定量化)がボードにプッシュする必要があります。

<!-- PDF p.55; extraction unit 255 -->

```text
adb push install/demo_Linux_aarch64  /data
adb push /PC/path/to/your/rkllm/model /data/demo_Linux_aarch64
```

<!-- PDF p.55; extraction unit 256 -->

上記の手順を完了した後、ユーザーはadbを使用してボードのターミナルインターフェイスに入り、対応する/data/demo_linux_aarch64ディレクトリに移動できます。その後、ボード上のRKLLMモデルの推論は、次のコマンドを使用して呼び出されることができます。

<!-- PDF p.55; extraction unit 257 -->

```text
adb shell
cd /data/demo_linux_aarch64
export LD_LIBRARY_PATH=./lib
./llm_demo /path/to/your/rkllm/model 1024 2048
```

<!-- PDF p.55; extraction unit 258 -->

上記の操作では、ユーザーは、インフェレンスインターフェースの例を入力することができ、ボード側のモデルとインフェレンスをやり取りし、RKLLMモデルからリアルタイムのインフェレンス結果を得ることができます。

<!-- PDF p.55; extraction unit 259 -->

#### 3.3.3 モニターの不当の性能およびログ・ビュー {#333-monitor-inference-performance-and-log-viewing}

<!-- PDF p.55; extraction unit 260 -->

ボードのインフェレンス時に RKLLM のパフォーマンスやログを表示する必要がある場合は、次のコマンドを実行できます。

<!-- PDF p.55; extraction unit 261 -->

```text
# View only TTFT, TPS, and memory usage data
export RKLLM_LOG_LEVEL=1
# In addition to performance data, also prints cache length and more details
export RKLLM_LOG_LEVEL=2
```

<!-- PDF p.56; extraction unit 262 -->

![RKLLMオリジナル技術図 — PDF p.56](/docs/rockchip-rkllm-sdk/assets/en-p056-figure-02.webp)

元のログのコピー可能(ArmSoM測定ではなく、ぼやけたアカウントが再構築されていない)

```text
Model initialization: 834.82 ms
Stage       Total Time (ms)  Tokens  Time per Token (ms)  Tokens per Second
Prefill     306.31           13      23.56                42.44
Generate    1918.31          9       213.15               4.69
Peak Memory Usage (GB): 0.52
```

<!-- PDF p.56; extraction unit 263 -->

図3-1 RKLLM ハードウェアプラットフォーム上の性能ログ

<!-- PDF p.56; extraction unit 264 -->

### 3.4 ボードサイドサーバの実装 {#34-implementation-of-board-side-server}

<!-- PDF p.56; extraction unit 265 -->

RKLLM-Toolkitを使用してモデルを変換し、RKLLMモデルを取得すると、ユーザーはLinux開発ボード上のサーバーサイドサービスを展開することができます。 これは、Linuxデバイス上のサーバーの設定と、ローカルエリアネットワークのみんなにネットワークインターフェイスを公開することを含みます。 続いて、RKLLMモデルは、指定されたアドレスを介して他のユーザーによってアクセスすることができ、効率的なおよび簡潔な相互作用を促進します。 このセクションでは、2つの異なるサーバーのデプロイメントを紹介します。

<!-- PDF p.56; extraction unit 266 -->

1) フラスコに基づいて RLM-Server-Flask: ユーザーはリクエストリクエストリクエストを使用してクライアントとサーバー間で API アクセスを達成することができます。提供される RKLLM-Server-Flask の例には、一般的な会話例と関数呼び出し機能をサポートする一ラウンドの会話例が含まれます。

<!-- PDF p.56; extraction unit 267 -->

2) Gradio に基づく RKLLM-Server-Gradio: 提供した例を参照することで、ユーザーは視覚的な相互作用のために Web サーバーを迅速に構築できます。 さらに、Gradio API インターフェースの活用例を説明します。これにより、ユーザーは二次開発を実行できます。 上記サーバ実装のどちらの例も、例/rkllm_server_demoディレクトリにあります。 このディレクトリには、実装の特定のコード、ワンクリックデプロイスクリプト、およびAPIインターフェイスの呼び出し例が含まれます。 ユーザーは、参照とさらなる開発のための異なる例を選ぶことができます。 ディレクトリ構造は次の通りです。

<!-- PDF p.57; extraction unit 268 -->

```text
examples/rkllm_server_demo
├──rkllm_server          # Board-side Deployment Required Files
│   └── lib                    # RKLLM Runtime
│   └── flask_server.py            # RKLLM-Server-Flask Example
│   └── gradio_server.py           # RKLLM-Server-Gradio Example
├──build_rkllm_server_flask.sh # One-click Deployment Script -Flask
├──build_rkllm_server_gradio.sh# One-click Deployment Script -Gradio
├──chat_api_flask.py           # API Interface Example -Flask
├──chat_api_gradio.py          # API Interface Example -Gradio
└──Readme.md
```

<!-- PDF p.57; extraction unit 269 -->

#### 3.4.1 RKLLM-Server-Flask の展開例 {#341-deployment-example-of-rkllm-server-flask}

<!-- PDF p.57; extraction unit 270 -->

RKLLM-Server-Flask の展開例では、メインフォーカスは、Farskフレームワークを使用してサーバー側を設定しています。クライアント側では、リクエスト応答構造を使用してデータが送信され、API アクセスを実現します。ユーザーは、API 呼び出しプロセス中に特定のデータ構造をサーバーに送信します。主な内容は次のとおりです。

<!-- PDF p.57; extraction unit 271 -->

```text
{
   "model": "No models available",
   "messages": [
     {"role": "system",
       "content": "You are a helpful assistant."
     },
     {
       "role": "user",
       "content": "Hello!"
     }
   ],
   "stream": false,
   "enable_thinking": False,
   "tools": None

}
```

<!-- PDF p.57; extraction unit 272 -->

それらの中、"model" と "stream" は、ストリーミングの推論伝送を開始するかどうか、特定のモデルを呼び出す特定のモデルを指定します。"messages" 内の「content」データは重要なユーザー入力です。 "enable_thinking" は、モデルがこの関数をサポートしているかどうかに基づいて、このオプションを設定する必要があるかどうかを、応答時に深く考えているかを示します。 "tools" は、関数呼び出し関数 (refer Section 3.2. ) でユーザー定義された関数の機能の説明です。 このオプションは、このオプションは、このオプションを、このモデルがサポートされていないか、この関数は、この機能が、この設定を要求するかどうかを「サポートするかどうかに指定します。

<!-- PDF p.58; extraction unit 273 -->

サーバが返したデータに関しては、ストリーミングの不当な送信が選択されているかどうかに応じて、データ出力の構造が異なります。非流入設定で返されたデータコンテンツは以下の通りです。

<!-- PDF p.58; extraction unit 274 -->

```text
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "gpt-3.5-turbo-0125",
  "system_fingerprint": "fp_44709d6fcb",
  "choices": [{
   "index": 0,
   "message": {
     "role": "assistant",
     "content": "\n\nHello there, how may I assist you today?",},
   "logprobs": null,
   "finish_reason": "stop"
  }],
  "usage": {
   "prompt_tokens": 9,
   "completion_tokens": 12,
   "total_tokens": 21
  }
}
```

<!-- PDF p.58; extraction unit 275 -->

ストリーミングのインフェレンス伝送が選択されていない場合、最も重要な部分は、モデルによって提供されるインフェレンス結果を表す「choices」セクションの下の「メッセージ」コンテンツです。 対照的に、ストリーミングインフェレンス伝達が有効になっている場合、サーバーはストリーミングインフェレンスプロセス中に異なるポイントでモデルの出力結果を含む応答オブジェクトを返します。 各瞬間のデータ内容は、次のとおりです。

<!-- PDF p.58; extraction unit 276 -->

```text
{
"id": "chatcmpl-123",
  "object": "chat.completion.chunk",
  "created": 1677652288,
  "model": "gpt-3.5-turbo-0125",
  "system_fingerprint": "fp_44709d6fcb",
  "choices": [{
   "index": 0,
   "delta": {
     "role": "assistant",
     "content": "\n\nHello there, how may I assist you today?",},
   "logprobs": null,
   "finish_reason": "stop"
  }]
}
```

<!-- PDF p.58; extraction unit 277 -->

ストリーミング送信からデータを受信した後、ユーザーは「choices」の部分内の「delta」のデータセクションに焦点を合わせる必要があります。 また、「finish_reason」が空になっている場合(なし)、モデルが依然として不本状態にあることを示します。まだデータが完全に生成されていないことを示します。 「finish_reason」のときだけ

<!-- PDF p.59; extraction unit 278 -->

ストリーミングインフェレンスが終了している「停止」を返します。 RKLLM-Server-Flask の提供するデプロイメント例と API アクセス例では、伝送データ構造の同一の定義を確認できます。デプロイされた RKLLM-Server-Flask の一般性を確保します。この章のその後のセクションでは、サーバーのワンクリック展開スクリプト、サーバのデプロイメントの重要な設定、クライアント側 API アクセス用のスクリプト設計を別途紹介します。

<!-- PDF p.59; extraction unit 279 -->

##### 3.4.1.1 サーバー側: RKLLM-Server-Flask 用のワンクリックデプロイメントスクリプト {#3411-server-side-one-click-deployment-script-for-rkllm-server-flask}

<!-- PDF p.59; extraction unit 280 -->

RKLLM-Server-Flask のワンクリック展開スクリプトは build_rkllm_server_flask.sh という名前で、rkllm_server_demo ディレクトリにあります。このスクリプトは、Linux 開発ボードに RKLLM- Server-Flask サーバーをすばやくセットアップするのに役立ちます。このスクリプトを使用する前に、ユーザーは以下に注意する必要があります。

<!-- PDF p.59; extraction unit 281 -->

1) 開発ボードがネットワークに接続されていることを Ethernet ケーブルで確認します。adb シェルの "ifconfig" コマンドを使用して、開発ボードの特定の IP アドレスを決定します。RKLLM-Server-Flask は、ローカルエリアネットワーク内のこの IP アドレスでサーバーを設定し、クライアントのアクセスを受け入れるでしょう。

<!-- PDF p.59; extraction unit 282 -->

2) ユーザーは、RKLLMモデルを事前に変換する必要があります。ワンクリックデプロイスクリプトを実行する前に、RKLLMモデルがLinuxボードにプッシュされていることを確認してください。ユーザーは、直接PCからbuild_rkllm_server_flask.shスクリプトを呼び出すことができます(開発ボードではありません)。RKLLM-Server-FlaskサーバーをLinux開発ボード上にすばやくデプロイします。ワンクリックデプロイスクリプトbuild_rkllm_server_flask.shの特定の使用は次のとおりです。

<!-- PDF p.59; extraction unit 283 -->

```text
./build_rkllm_server_flask.sh
   --workshop [RKLLM-Server Working Path]
   --model_path [Absolute Path of Converted RKLLM Model on Board] --platform [Target Platform: RK3588/RK3576/RK3562/RV1126B]
   [--lora_model_path [LoRA Model Path]]
   [--prompt_cache_path [Prompt Cache File Path]]
```

<!-- PDF p.59; extraction unit 284 -->

`workshop` パラメータは、ボード上の RKLLM-Server-Flask の作業ディレクトリを指定します。 `model_path` パラメータは、RKLLM-Toolkit で変換された RKLLM モデルの絶対パスを表し、RKLLM-Server-Flask はこのモデルから読みます

<!-- PDF p.60; extraction unit 285 -->

操作中のパス。`platform`パラメータは、現在のプラットフォームタイプを指定します。RK3588、RK3576、RK3562、RV1126B。`lora_model_path`と`prompt_cache_path`パラメータはオプションで、ユーザーがLoRAモデルをロードしたり、プロンプト機能を使用する必要があるときにファイルパスを指定するために使用できます。以下は、ワンクリックデプロイスクリプト`build_rkllm_server_flask.sh`を使用する簡単な例です。

<!-- PDF p.60; extraction unit 286 -->

```text
./build_rkllm_server_flask.sh
   --workshop /path/to/workshop
   --model_path /path/to/model.rkllm
   --platform rk3588
```

<!-- PDF p.60; extraction unit 287 -->

上記のコマンドを実行した後、ワンクリック展開スクリプトは次の手順を実行します。

<!-- PDF p.60; extraction unit 288 -->

1) 基板上のLinux環境を確認してください。

<!-- PDF p.60; extraction unit 289 -->

2) インストールされていない場合は、Flaskライブラリを自動的にインストールします。

<!-- PDF p.60; extraction unit 290 -->

3) rkllm_server_demo/rkllm_server の下の必要なファイルをボードに押します。

<!-- PDF p.60; extraction unit 291 -->

4) RKLLM-Server-Flask のプリセット作業ディレクトリに RKLLM モデルをインデックス化します。端末で「RKLLM Model が初期化されました!」というメッセージが表示されたら、RKLLM-Server-Flask の例が正常に起動していることを示します。

<!-- PDF p.60; extraction unit 292 -->

![RKLLMオリジナル技術図 — PDF p.60](/docs/rockchip-rkllm-sdk/assets/en-p060-figure-02.webp)

元のログのコピー可能(ArmSoM測定ではなく、ぼやけたアカウントが再構築されていない)

```text
=========init....===========
rkllm-runtime version: 1.0.2b9, rknpu driver version: 0.9.7, platform: RK3588
load prompt cache from '/data/cw/prompt_cache.bin'
loaded a prompt cache with prompt size of 27 tokens
RKLLM Model has been initialized successfully!
===========================
 * Serving Flask app 'flask_server'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:8080
 * Running on http://172.16.10.79:8080
Press CTRL+C to quit
```

<!-- PDF p.60; extraction unit 293 -->

図3-2 RKLLM-Server-Flask のターミナルで成功したデプロイメントを成功させる 特定のコードロジックを build_rkllm_server_flask.sh で参照することで、RKLLM-Server-Flask の詳細なデプロイメントプロセスが確認できます。これにより、ユーザーはサーバーのデプロイメントの実装をより柔軟にカスタマイズできます。 ワンクリック展開スクリプトのステップ3で、スクリプトは、RKLLM Runtimeの現在のバージョンをrkllm_server/lib/librkllmrt.soに自動的に同期させることが重要です。これにより、実行時にflask_server.pyが現在のバージョンのlibrkllmrt.soを呼び出すことが保証されます。

<!-- PDF p.61; extraction unit 294 -->

##### 3.4.1.2 サーバー側: RKLLM-Server-Flask の例の入門 {#3412-server-side-introductions-for-rkllm-server-flask-example}

<!-- PDF p.61; extraction unit 295 -->

このセクションでは、RKLLM-Server-Flask のデプロイメント例の実装方法を概説し、導入することで、ユーザーは潜在的な二次開発のためのサンプルコードの構造ロジックを理解するのに役立ちます。 RKLLM-Server-Flask の展開例は、主にフラスコライブラリに依存して、サーバーの基本実装を実現します。また、RKLLM モデルの推論については、Python の ctypes ライブラリは、RKLLM Runtime ライブラリを直接呼び出して選択されます。 rkllm_server/flask_server.pyの全体的な実装では、Ctypes 経由で librkllmrt.so を呼び出すためには、あらかじめ librkllmrt.so に対応するヘッダーファイル rkllm.h に基づいて、Python で関連構造を定義する必要があります。 Flask サーバーがユーザーに送信されたstruct データを受け取ったら、関連する関数を呼び出して RKLLM モデルに不当性を実行します。 flask_server.pyの特定のコード実装は、主に次の手順で構成されています。

<!-- PDF p.61; extraction unit 296 -->

![RKLLMオリジナル技術図 — PDF p.61](/docs/rockchip-rkllm-sdk/assets/en-p061-figure-02.webp)

<!-- PDF p.61; extraction unit 297 -->

図 3-3 RKLLM-Server-Flask 展開実装プロセスの概要

<!-- PDF p.61; extraction unit 298 -->

1) RKLLM Runtime をロード: 動的ライブラリのパスを設定し、ctypes を使用して動的ライブラリ librkllmrt.so をロードして、RKLLM Runtime の解析を実現します。

<!-- PDF p.61; extraction unit 299 -->

2) Runtime の外部実装を補完する: Python コードでは、Ctypes を使用して、RKLLM Runtime ヘッダファイルから関連する実装の外部定義を完了します。データ構造の定義、コールバック関数、初期化関数、推論関数、関数を破壊し、LoRA/Prompt Cache の関数をロードします。

<!-- PDF p.61; extraction unit 300 -->

3) 完全なクラス関数をカプセル化:さまざまなランタイムデータタイプと関数に基づいて

<!-- PDF p.62; extraction unit 301 -->

ステップ2で実装されたインターフェイスは、RKLLMの初期化、推論、破壊、その他の操作を容易にして、より簡単な呼び出しに統合する完全なクラス機能がカプセル化されます。

<!-- PDF p.62; extraction unit 302 -->

4) RKLLM-Server-Flask の設定: ステップ 3 でカプセル化された完全なクラス機能を使用して、Flamsk の起動時にユーザー指定パラメータに基づいて RKLLM モデルをロードするなど、Flamsk サーバーを構築し、ユーザ入力の形式を定義し、入力を解析するためのメソッドは、ストリーミング/非ストリーミングのインフェレンスコールメソッド間で区別し、インフェレンス出力の返り形式とコールバック関数の特定の実装を定義し、コールバック関数の処理を処理します。 RKLLMリリース 上記のモジュールの特定の実装は、rkllm_server/flask_server.py のコードの本体を形成し、RKLLM-Server-Flask のデプロイメントを補完します。ユーザーは、RKLLM モデルの初期化定義を変更して、異なるカスタムモデルを実行できます。さらに、ユーザーは独自のカスタムサーバーの展開を実装するための RKLLM-Server-Flask デプロイ例を参照することができます。

<!-- PDF p.62; extraction unit 303 -->

##### 3.4.1.3 クライアント側: API アクセス例 {#3413-client-side-api-access-example}

<!-- PDF p.62; extraction unit 304 -->

rkllm_server_demo/chat_api_flask.py は、基本的な会話のデモ (main_demo1 の主要なコードと) および関数呼び出しをサポートする一周の会話のデモ (main_demo2 のメインコードと) が含まれています。

<!-- PDF p.62; extraction unit 305 -->

###### 3.4.1.3.1 例1 - 通常の会話 {#34131-example-1---normal-conversation}

<!-- PDF p.62; extraction unit 306 -->

例は一般的な質問と回答者の会話です。このセクションでは、一般的な会話例を詳細に説明します。

<!-- PDF p.62; extraction unit 307 -->

1) RKLLM-Server-Flask のネットワークアドレスを定義します。ユーザーは、Linux 開発ボードの特定の IP に基づいて、ターゲットアドレスを設定する必要があります。フラスコフレームワークで設定されたポート番号、アクセスのための関数名。

<!-- PDF p.62; extraction unit 308 -->

```text
server_url = 'http://172.16.10.xx:8080/rkllm_chat'
```

<!-- PDF p.62; extraction unit 309 -->

2) APIアクセスの形式を定義し、非ストリーミング伝送とストリーミング送信のオプションを使用して、非ストリーミング送信にデフォルトで設定します。

<!-- PDF p.63; extraction unit 310 -->

```text
main_demo1(is_streaming=True)
```

<!-- PDF p.63; extraction unit 311 -->

3) セッションオブジェクトを定義し、request.Session() を使用して API アクセスインターフェースとサーバー間の通信プロセスを設定します。ユーザーは実際の開発ニーズに応じて変更をカスタマイズできます。

<!-- PDF p.63; extraction unit 312 -->

```text
session = requests.Session()
session.keep_alive = False  # Close the connection pool
adapter = requests.adapters.HTTPAdapter(max_retries=5)
session.mount('https://', adapter)
session.mount('http://', adapter)
```

<!-- PDF p.63; extraction unit 313 -->

4) API 呼び出し時に送信されたデータをラップするために使用される構造を定義します。 RKLLM-Server- Flask へのアクセスは、この構造内でカプセル化されます。

<!-- PDF p.63; extraction unit 314 -->

```text
# Prepare the data to be sent
# model: the model defined by the user when setting up RKLLM-Server, which has no effect here
# messages: the questions input by the user; supports adding multiple questions to messages
# stream: whether to enable streaming dialogue, same as the OpenAI interface
# enable_thinking: whether to enable deep thinking
# tools: user's description of custom functions
data = {
   "model": 'your_model_deploy_with_RKLLM_Server',
   "messages": [{"role": "user", "content": user_message}],
   "stream": is_streaming,
   "enable_thinking": False,
   "tools": None
}
```

<!-- PDF p.63; extraction unit 315 -->

5) RKLLM-Server-Flask サーバーにリクエストを送信し、返されたデータを取得します。

<!-- PDF p.63; extraction unit 316 -->

```text
responses = session.post(server_url, json=data, headers=headers,
stream=is_streaming, verify=False)
```

<!-- PDF p.63; extraction unit 317 -->

6) 返されたデータ構造の解析方法を定義します。

<!-- PDF p.64; extraction unit 318 -->

```text
# Parse the response
# Non-streaming transmission
if not is_streaming:
       if responses.status_code == 200:
       print("Q:", data["messages"][-1]["content"])
       print("A:", json.loads(responses.text)["choices"][-1]["message"]["content"])
   else:
       print("Error:", responses.text)

# Streaming transmission
else:
   if responses.status_code == 200:
       print("Q:", data["messages"][-1]["content"])
       print("A:", end="")
       for line in responses.iter_lines():
if line:
             line = json.loads(line.decode('utf-8'))
             if line["choices"][-1]["finish_reason"] != "stop":
                 print(line["choices"][-1]["delta"]["content"], end="")

                 sys.stdout.flush()
   else:
       print('Error:', responses.text)
```

<!-- PDF p.64; extraction unit 319 -->

ステップ1から6までの全体的なプロセスは、RKLLM-Server-FlaskサーバーのAPIアクセス方法を表します。ユーザーは、上記の例のコードに基づいてカスタム機能を開発することができます。ユーザーがRKLLM-Server-Flaskの特定のアドレスを検証するために重要であり、つまりIPアドレス、ポート番号、およびサーバーが入力を受け入れる関数インターフェイスを生成できます。さらに、送信受取構造の特定の要件に遭遇すると、ユーザーはクライアントの実行側と機能側の両方の要件をカスタマイズできます。

<!-- PDF p.64; extraction unit 320 -->

###### 3.4.1.3.2 例2 - 関数呼び出しによる一回転会話 {#34132-example-2---single-turn-conversation-with-function-calling}

<!-- PDF p.64; extraction unit 321 -->

LLMは、トレーニング終了後に発生したイベントを含む、トレーニングデータに含まれていない情報についての知識はありません。 また、確率的手法で学習するので、数学計算など、固定ルールセットで管理されるタスクは十分に精度が取れない。 この制限に対処するため、関数呼び出しは、モデルがより正確でリアルタイムな情報を取得するために、ユーザの要求に基づいて、自動的に定義された機能を呼び出すことを可能にします。 このセクションでは、気象クエリタスクを例に使った関数呼び出し機能について説明します。 シナリオ: ユーザは、サンフランシスコの現在の気温と明日の温度のためにLMを尋ねたいとします. 実際の質問に答えられないモデルです。 しかし、

<!-- PDF p.65; extraction unit 322 -->

ユーザーは、都市の温度を調べる2つの機能があります。別の機能では、特定の日付の温度を取得できます。この目標は、これらの2つの機能をモデルに活用して正確な回答を生成することです。

1) RKLLM-Server-Flask のネットワークアドレスを定義します。ユーザーは、Linux 開発ボードの特定の IP に基づいて、ターゲットアドレスを設定する必要があります。フラスコフレームワークで設定されたポート番号、アクセスのための関数名。

<!-- PDF p.65; extraction unit 323 -->

```text
server_url = 'http://172.16.10.166:8080/rkllm_chat'
```

<!-- PDF p.65; extraction unit 324 -->



2) APIアクセスの形式を定義し、非ストリーミング伝送とストリーミング送信のオプションを使用して、非ストリーミング伝送にデフォルトで設定します。

<!-- PDF p.65; extraction unit 325 -->

```text
main_demo2(is_streaming=True)
```

<!-- PDF p.65; extraction unit 326 -->



3) APIアクセスインターフェースとサーバー間の通信プロセスを構成するために、request.Session() を使用してセッションオブジェクトを定義します。ユーザーは実際の開発ニーズに応じて変更をカスタマイズできます。

<!-- PDF p.65; extraction unit 327 -->

```text
session = requests.Session()
session.keep_alive = False
adapter = requests.adapters.HTTPAdapter(max_retries=5)
session.mount('https://', adapter)
session.mount('http://', adapter)
```

<!-- PDF p.65; extraction unit 328 -->



4) LLM が呼び出すために必要な関数を定義します。get_current_temperature は指定された都市の現在の温度を返し、get_temperature_date 関数は指定された日付で指定された都市の温度を返します。

<!-- PDF p.66; extraction unit 329 -->

```text
def get_current_temperature(location: str, unit: str = "celsius"):
       """
       Get current temperature at a location.

       Args:
          location: The location to get the temperature for, in the
format "City, State, Country".
          unit: The unit to return the temperature in. Defaults to
"celsius". (choices: ["celsius", "fahrenheit"])

       Returns:
          the temperature, the location, and the unit in a dict
       """
       return {
          "temperature": 26.1,
          "location": location,
          "unit": unit,
       }

def get_temperature_date(location: str, date: str, unit: str =
"celsius"):
       """
       Get temperature at a location and date.

       Args:
          location: The location to get the temperature for, in the
format "City, State, Country".
          date: The date to get the temperature for, in the format
"Year-Month-Day".
          unit: The unit to return the temperature in. Defaults to
"celsius". (choices: ["celsius", "fahrenheit"])

       Returns:
          the temperature, the location, the date and the unit in a
dict
       """
       return {
          "temperature": 25.9,
          "location": location,
          "date": date,
          "unit": unit}
```

<!-- PDF p.66; extraction unit 330 -->



5) カスタム関数の説明を定義します。この例では、TOOLS には 2 つの関数の説明が含まれています。各関数の説明には JSON オブジェクトには 2 つのフィールドが格納されています: type: 文字列、ツールタイプを指定するのに使われています。現在 "function" は有効な関数です: オブジェクト、関数を使用する方法の詳細な説明。 各関数は、JSON オブジェクトで、名前: string は関数名を示します。説明: string は関数の目的を説明しています。パラメーター: JSON スキーマ (https://json-schema.org/learn/getting-started-step-by-step), は、

<!-- PDF p.67; extraction unit 331 -->

関数で受け入れられるパラメータを指定します。JSON Schema の構成方法を学ぶためのリンクを参照してください。注目すべきフィールドには、タイプ、必須、および列が含まれます。

<!-- PDF p.68; extraction unit 332 -->

```text
TOOLS = [
       {
          "type": "function",
          "function": {
             "name": "get_current_temperature",
             "description": "Get current temperature at a location.",
             "parameters": {
                 "type": "object",
                 "properties": {
                    "location": {
                       "type": "string",
                       "description": 'The location to get the temperature for, in the format "City, State, Country".',
                    },
                    "unit": {
                       "type": "string",
                       "enum": ["celsius", "fahrenheit"],
                       "description": 'The unit to return the temperature in. Defaults to "celsius".',
                    },
                 },
                 "required": ["location"],
             },
          },
       },
       {
          "type": "function",
          "function": {
             "name": "get_temperature_date",
             "description": "Get temperature at a location and date.",
             "parameters": {
                 "type": "object",
                 "properties": {
                    "location": {
                       "type": "string",
                       "description": 'The location to get the temperature for, in the format "City, State, Country".',
                    },
                    "date": {
                       "type": "string",
                       "description": 'The date to get the temperature for, in the format "Year-Month-Day".',
                    },
                    "unit": {
                       "type": "string",
                       "enum": ["celsius", "fahrenheit"],
                       "description": 'The unit to return the temperature in. Defaults to "celsius".',
                    },
                 },
                 "required": ["location", "date"],
             },
          },
       },
   ]
```

<!-- PDF p.68; extraction unit 333 -->



6) API 呼び出しプロセス中に送信されたデータをパッケージするために使用される構造を定義します。 ユーザーのアクセス

<!-- PDF p.69; extraction unit 334 -->

RKLLM-Server-Flask には、この構造に最初の呼び出しを LLM に開始します。

<!-- PDF p.69; extraction unit 335 -->

```text
# Prepare the data to be sent
# model: The model defined by the user when setting up RKLLM-Server, which has no effect here
# messages: Questions entered by the user; this example only supports one question, i.e., a single round of dialogue
# stream: Whether to enable streaming dialogue
# enable_thinking: Whether to enable deep thinking
# tools: User description of custom functions

messages = [
   {"role": "system", "content": "You are Qwen, created by Alibaba Cloud. You are a helpful assistant.\n\nCurrent Date: 2024-09-30"},
   {"role": "user",  "content": "What's the temperature in San Francisco now? How about tomorrow?"},
   ]

data = {
       "model": 'your_model_deploy_with_RKLLM_Server',
       "messages": messages,
       "stream": False,
       "enable_thinking": False,
       "tools": TOOLS
   }

# Send a POST request
responses = session.post(server_url, json=data, headers=headers,
stream=False, verify=False)
```

<!-- PDF p.69; extraction unit 336 -->

LLM への最初の呼び出しは、次のようになります。つまり、ユーザ定義関数の入力パラメータを返します。

<!-- PDF p.69; extraction unit 337 -->

```text
server_answer = json.loads(responses.text)["choices"][-1]["message"]["content"]
matches = re.findall(r"<tool_call>\s*(\{.*?\})\s*</tool_call>",
''.join(server_answer), re.DOTALL)
print("server_answer:", server_answer, '\n')

'''
The following is the output of print("server_answer:", server_answer,
'\n')

server_answer: <tool_call>
{"name": "get_current_temperature", "arguments": {"location": "San Francisco"}}
</tool_call>
<tool_call>
{"name": "get_temperature_date", "arguments": {"location": "San Francisco", "date": "2024-10-01"}}
</tool_call>
'''
```

<!-- PDF p.69; extraction unit 338 -->



7) 次に、LM の返りをパースし、LLM への 2 番目の呼び出しの入力を構成し、LLM への 2 番目の呼び出しを開始します。

<!-- PDF p.70; extraction unit 339 -->

```text
result = [json.loads(match) for match in matches]
for function_call in result:
   messages.append({'role': 'assistant', 'content': '',
'function_call':function_call})

tool_calls = [{'function': result[i]} for i in range(len(result))]
function_call = []
for tool_call in tool_calls:
   if fn_call := tool_call.get("function"):
       fn_name: str = fn_call["name"]
       fn_args: dict = fn_call["arguments"]
       fn_res: str = json.dumps(get_function_by_name(fn_name)(**fn_args))
       messages.append({'role': 'tool', 'name': fn_name,
'content':fn_res})

print("messages:", messages, '\n')

'''
The following is the output of print("messages:", messages, '\n')

messages: [{'role': 'system', 'content': 'You are Qwen, created by
Alibaba Cloud. You are a helpful assistant.\n\nCurrent Date: 2024-09-30'}, {'role': 'user', 'content': "What's the temperature in San Francisco now? How about tomorrow?"}, {'role': 'assistant', 'content':
'', 'function_call': {'name': 'get_current_temperature', 'arguments':
{'location': 'San Francisco'}}}, {'role': 'assistant', 'content': '',
'function_call': {'name': 'get_temperature_date', 'arguments':
{'location': 'San Francisco', 'date': '2024-10-01'}}}, {'role': 'tool',
'name': 'get_current_temperature', 'content': '{"temperature": 26.1,
"location": "San Francisco", "unit": "celsius"}'}, {'role': 'tool',
'name': 'get_temperature_date', 'content': '{"temperature": 25.9,
"location": "San Francisco", "date": "2024-10-01", "unit":
"celsius"}'}]
'''

data = {
"model": 'your_model_deploy_with_RKLLM_Server',
"messages": messages,
"stream": is_streaming,
"enable_thinking": False,
"tools": TOOLS
}

# Send a POST request
responses = session.post(server_url, json=data, headers=headers,
stream=is_streaming, verify=False)
```

<!-- PDF p.70; extraction unit 340 -->



8) 返されたデータ構造を 2 番目の呼び出しから LLM にパースし、モデルの最終回答を得るには、サンフランシスコの現在の温度と明日の温度。

<!-- PDF p.71; extraction unit 341 -->

```text
if not is_streaming:
       # Parse the response
       if responses.status_code == 200:
          print("A:", json.loads(responses.text)["choices"][-1]["message"]["content"])
       else:
          print("Error:", responses.text)
else:
   if responses.status_code == 200:
       print("A:", end="")
       for line in responses.iter_lines():
       if line:
          line = json.loads(line.decode('utf-8'))
          if line["choices"][-1]["finish_reason"] != "stop":
             print(line["choices"][-1]["delta"]["content"], end="")
             sys.stdout.flush()
   else:
       print('Error:', responses.text)

'''
The following is the output of print()

A:The current temperature in San Francisco is 26.1°C. Tomorrow, the temperature is expected to be 25.9°C.
'''
```

<!-- PDF p.71; extraction unit 342 -->

1～8 の手順で説明した全体的なプロセスは、RKLLM-Server-Flask バックエンドで関数呼び出しを使用する方法の例として機能します。ユーザーは、上記のサンプルコードに基づいてカスタム機能を開発することができます。ユーザーが選択した LLM が関数呼び出し機能をサポートしていることに注意することが重要です。さらに、Qwen3-0.6B などの比較的限られた機能を持つモデルでは、モデルは最初にコールした後にユーザー定義関数の入力パラメータを正確に返すことができないため、機能コールが失敗することがあります。

<!-- PDF p.71; extraction unit 343 -->

#### 3.4.2 RKLLM-Server-Gradioの展開例 {#342-deployment-example-of-rkllm-server-gradio}

<!-- PDF p.71; extraction unit 344 -->

Gradioは、機械学習モデルのインタラクティブなインターフェイスを素早く構築するために使用されるシンプルで使いやすいPythonライブラリです。このセクションでは、Gradioを使用してLinuxデバイスにRKLLM- Server-Gradioをすばやくデプロイし、ローカルネットワーク内のサーバーに直接アクセスしてRKLLMモデルの推論を実行します。次の図は、RKLLM-Server-Gradioを正常にデプロイした後にWebインターフェイスの例を示します。

<!-- PDF p.72; extraction unit 345 -->

![RKLLMオリジナル技術図 — PDF p.72](/docs/rockchip-rkllm-sdk/assets/en-p072-figure-02.webp)

<!-- PDF p.72; extraction unit 346 -->

図3-4 RKLLM-Server デプロイメント例の外部アクセスページ (現 rkllm_server_demo ディレクトリ)では、RKLLM- Server-Gradio デプロイメントの特定の実装コードが図 3-3 に含まれている。ユーザーは、直接ワンクリック展開スクリプト build_rkllm_server_gradio.sh を使用して、RKLLM-Server-Gradio をすばやく設定することもできます。成功すると、ユーザーは Web インターフェイスまたは API を介して、インフェレンス用の RKLLM モデルにアクセスすることができます。

<!-- PDF p.72; extraction unit 347 -->

##### 3.4.2.1 サーバー側: RKLLM-Server-Gradio 導入事例 {#3421-server-side-introductions-for-rkllm-server-gradio-example}

<!-- PDF p.72; extraction unit 348 -->

ワンクリック展開スクリプト build_rkllm_server_gradio.sh は、Linux開発ボード上の RKLLM-Server-Gradio のクイックセットアップを容易にするように設計されています。 RKLLM-Server-Flask のセットアッププロセスと同様に、ワンクリックデプロイスクリプトを使用する前に、次の点に注意を払う必要があります。

<!-- PDF p.72; extraction unit 349 -->

1) 開発ボードがネットワークに接続されていることを Ethernet ケーブルで確認します。adb の ifconfig コマンドを使用して、開発ボードの特定の IP アドレスを照会します。RKLLM- Server-Gradio は、この IP アドレスを使用してローカルネットワーク内のサーバーとしてクライアントアクセスを受け入れるように設定されます。

<!-- PDF p.72; extraction unit 350 -->

2) RKLLMモデルのスムーズな変換を完了し、ワンクリック展開スクリプトを実行する前に、RKLLMモデルをLinuxボードにプッシュする必要があります。

<!-- PDF p.73; extraction unit 351 -->

ワンクリック展開スクリプトbuild_rkllm_server_gradio.shの使用は、build_rkllm_server_flask.shのそれに似ています。

<!-- PDF p.73; extraction unit 352 -->

```text
./build_rkllm_server_gradio.sh
   --workshop [RKLLM-Server Working Path]
   --model_path [Absolute Path of Converted RKLLM Model on Board] --platform [Target Platform: RK3588/RK3576/RK3562/RV1126B]
   [--lora_model_path [LoRA Model Path]]
   [--prompt_cache_path [Prompt Cache File Path]]
```

<!-- PDF p.73; extraction unit 353 -->

同様に、ワークショップパラメータは、RKLLM-Server-Gradioの動作ディレクトリをデバイス上で指定します。 model_pathパラメータは、RKLLMモデルの絶対パスを表し、RKLLM-Toolkitを使用して変換された、およびRKLLM-Server-Gradioは、動作中にこのパスからモデルを読みます。プラットフォームパラメータは、RK3588、などのプラットフォームタイプが使用されることを仕様しています。 RK3576、RK3562またはRV1126B;lora_model_pathおよびprompt_cache_pathは任意変数です、ユーザーがLoRAモデルをロードするためのファイルパスを指定したり、必要に応じてPrompt機能を利用できるようにします。 ユーザーは、直接、RKLLM-Server-Gradio の例を迅速に展開するために、次のコマンドを使用して、PC側(開発ボードにはありません)の build_rkllm_server_gradio.sh スクリプトを呼び出すことができます。

<!-- PDF p.73; extraction unit 354 -->

```text
./build_rkllm_server_gradio.sh
   --workshop /user/data
   --model_path /user/data/model.rkllm
   --platform rk3588
```

<!-- PDF p.73; extraction unit 355 -->

上記のコマンドを実行した後、ワンクリック展開スクリプトは次の手順を実行します。

<!-- PDF p.73; extraction unit 356 -->

1) 基板上のLinux環境を確認してください。

<!-- PDF p.73; extraction unit 357 -->

2) インストールされていない場合は、自動的にGradioライブラリをインストールします。

<!-- PDF p.73; extraction unit 358 -->

3) rkllm_server_demo/rkllm_server の下の必要なファイルをボードに押します。

<!-- PDF p.73; extraction unit 359 -->

4) RKLLM-Server-Gradio のプリセット作業ディレクトリに RKLLM モデルをインデックス化します。端末で「RKLLM Model が初期化されました!」というメッセージが表示されたら、RKLLM-Server-Gradio の例が正常に起動していることを示します。

<!-- PDF p.74; extraction unit 360 -->

![RKLLMオリジナル技術図 — PDF p.74](/docs/rockchip-rkllm-sdk/assets/en-p074-figure-02.webp)

元のログのコピー可能(ArmSoM測定ではなく、ぼやけたアカウントが再構築されていない)

```text
warnings.warn(
=========init....===========
rkllm-runtime version: 1.0.2b9, rknpu driver version: 0.9.7, platform: RK3588
load prompt cache from '/data/cw/prompt_cache.bin'
loaded a prompt cache with prompt size of 27 tokens
RKLLM Model has been initialized successfully!
===========================
Running on local URL:  http://0.0.0.0:8080
To create a public link, set `share=True` in `launch()`.
```

<!-- PDF p.74; extraction unit 361 -->

図3-5 RKLLM-Server-Gradioのターミナルで成功したデプロイメントを成功させる build_rkllm_server_gradio.sh の特定のコードを参照することで、ユーザーは RKLLM-Server-Gradio の例の詳細な展開プロセスを理解することができます。これにより、ユーザーはカスタムサーバーを柔軟にデプロイすることができます。 build_rkllm_server_gradio.shのステップ3で、ワンクリック展開スクリプトが自動的にrkllm_server/lib/librkllmrt.soにRKLLMランタイムの現在のバージョンを同期させることが重要です。これにより、gradio_server.pyが実行時にlibrkllmrt.soをインデックス化し、ユーザーはサーバーをカスタマイズする際にlibrkllmrt.soの呼び出しに注意を払う必要があります。

<!-- PDF p.74; extraction unit 362 -->

##### 3.4.2.2 サーバー側: RKLLM-Server-Gradio 導入事例 {#3422-server-side-introductions-for-rkllm-server-gradio-example}

<!-- PDF p.74; extraction unit 363 -->

RKLLM-Server-Gradioの展開実装はRKLLM-Server-Flaskと似ています。また、ctypesライブラリを使用して、RKLLMモデルの推論を直接呼び出して実行します。特定のデプロイメントの実装プロセスは、以下の図で参照できます。

<!-- PDF p.74; extraction unit 364 -->

![RKLLMオリジナル技術図 — PDF p.74](/docs/rockchip-rkllm-sdk/assets/en-p074-figure-03.webp)

<!-- PDF p.74; extraction unit 365 -->

図3-6 RKLLM-Server-Flask デプロイメントの実装プロセスの概要 違いは、RKLLM-Server-Gradio が、サーバーのセットアップとクライアントとの通信を完了し、シンプルなウェブベースのサービスを提供するために、グラディオライブラリを使用することを選ぶことです。 これには、RKLLM-Server-Gradio の Gradio インターフェイスの具体的な処理が必要です。

<!-- PDF p.75; extraction unit 366 -->



1) Gradio 関数ライブラリは入力と出力データの完全な通信を提供します。そのため、Flamsk 経由でサーバーの複雑な入力出力実装を定義する必要はありません。

2)Gradioは、異なる制御要素に基づいて展開フレームワークです。 使用法中に、さまざまなGradioコンポーネントを呼び出して、インターフェイスの設計を完了し、トリガー条件、関数呼び出しロジック、各要素の異なるコンポーネント間でのデータフローロジックを指定する必要があります。 ユーザーは、rkllm_server/gradio_server.pyのメインコードを参照して、RKLLM-Server-Gradioの特定の実装を理解し、その中のRKLLMモデルの初期化定義を変更することで、RKLLMモデルのカスタムデプロイを実装することができます。 RKLLM-Server-Gradioは、それぞれのサーバーに独自のモデルを実装することができます。

<!-- PDF p.75; extraction unit 367 -->

##### 3.4.2.3 クライアント: RKLLM-Server-Gradio 利用手順 {#3423-client-rkllm-server-gradio-usage-instructions}

<!-- PDF p.75; extraction unit 368 -->

Linux開発ボードにRKLLM-Server-Gradioを正常にデプロイした後、ユーザーは「インターフェイスアクセス」と「APIアクセス」の2つのメソッドでアクセスすることができます。

<!-- PDF p.75; extraction unit 369 -->

1) インターフェイスアクセス: RKLLM-Server-Gradioをワンクリック展開スクリプトで正常に起動すると、ユーザーは直接RKLLMモデルにアクセスして、現在のローカルエリアネットワーク内のコンピュータ上の任意のWebブラウザを開き、「board_IP:8080」(例:「172.16.10.178:8080」を図3に示すように。) Gradio は、コードスニペットやマークダウンテキストなどの RKLLM モデルの出力結果の形式に適応し、Markdown や Markdown などの自動でマークダウン、HTML などの構文を自動的に統合します。 また、RKLLM-Server のセットアップ中にアクセスキューが起動します。 複数のユーザーが同時に RKLLM-Server とやり取りする場合、送信された順番で入力が処理され、返されます。 RKLLM- Server とのユーザーのやり取りが不当な状態にあるとき(つまり、対話ボックスが強調表示されている)、サーバーは現在のインフェレンスが完了するまで、ユーザーの次の入力を受け付けないことに注意してください。

<!-- PDF p.75; extraction unit 370 -->

2) API Access: rkllm_server_demo ディレクトリーでは、chat_api_gradio.py が提供されます。gradio_client を PC にインストールした後(コマンド: pip install gradio_client)、ユーザーは、RKLLM-Server とのみ、グラフィカルインターフェイスに依存することなく、API インターフェイスを介して対話できます。

<!-- PDF p.76; extraction unit 371 -->

以下図。chat_api_gradio.pyを使用する前に、以下のコードに示すように、開発ボードの現在のIPアドレスと一致するコード内のIPアドレスを変更することが重要である。

<!-- PDF p.76; extraction unit 372 -->

```text
from gradio_client import Client
client = Client("http://172.16.10.xx:8080/")
```

<!-- PDF p.76; extraction unit 373 -->

![RKLLMオリジナル技術図 — PDF p.76](/assets/localized/figures/en/0593f27d5a192716617a.webp)

元のログのコピー可能(ArmSoM測定ではなく、ぼやけたアカウントが再構築されていない)

```text
(base) [原图已模糊 / blurred in original]/rkllm/rkllm-runtime/examples/rkllm_server_demo$ python chat_api.py
===========================
在终端中输入您的问题，即可与 RKLLM 模型进行对话....
===========================
请输入您的问题: 请给出福州的介绍
Loaded as API: http://172.16.10.102:8080/ ✓
Q: 请给出福州的介绍
A: 福州，福建省省会，位于中国东南沿海的大陆架上，东临太平洋，西隔台湾海峡与台湾岛相望；北濒东海，南界巴士海峡与菲律宾群岛相对。全市总面积13247平方千米，其中市区面积6580平方千米。福州市气候温暖湿润，四季分明，是著名的“鱼米之乡”。福州是中国东南沿海重要的港口城市和风景名胜区，拥有众多的历史文化遗产和自然景观。
请输入您的问题:
```

<!-- PDF p.76; extraction unit 374 -->

図 3-7 端末のAPI呼び出しでRKLLM-Server-Gradioにアクセスすると、特定のニーズに基づいて2つのクライアントの呼び出し方法を選択できます。 例えば、ローカルエリアネットワーク内でインタラクティブなサービスを提供する場合、インターフェイスアクセス方法を使用することをお勧めします。 一方、RKLLM-Server-Gradioへのアクセス動作をカスタマイズする必要がある場合は、API Access をさらに開発するために推奨します。 最後に、RKLLM-Server-Gradioの実装では、OpenAI-APIと同様のデータ送受信のためのデータ構造の定義はありません。 そのため、このデプロイメントの実装はOpenAI-APIインターフェースと互換性がありません。 さらなる開発を行う際は、ユーザは特定の関数の実装を参照する必要があります。 chat_api_gradio.py . . . OpenAI-API インターフェースとの互換性が必要な場合は、RKLLM- Server-Flask の実装を参照してください。

<!-- PDF p.77; extraction unit 375 -->

## 4 参照 {#4-reference}

<!-- PDF p.77; extraction unit 376 -->

RKLLM: https://github.com/airockchip/rknn-llm RKNN: https://github.com/airockchip/rknn-toolkit2

## 原液リンクインデックス {#original-source-link-index}

[developer.arm.com: 10-2-2020-11](https://developer.arm.com/downloads/-/gnu-a/10-2-2020-11)

[github.com: AutoGPTQ](https://github.com/AutoGPTQ/AutoGPTQ)

[github.com: rknn-llm](https://github.com/airockchip/rknn-llm)

[github.com: rknpu-driver](https://github.com/airockchip/rknn-llm/tree/main/rknpu-driver)

[github.com: rknn-toolkit2](https://github.com/airockchip/rknn-toolkit2)

[github.com: 非サポートされていない-ダウンロード](https://github.com/android/ndk/wiki/Unsupported-Downloads)

[github.com: 開発-5.10](https://github.com/rockchip-linux/kernel/tree/develop-5.10)

{% endraw %}
