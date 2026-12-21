---
title: 'Rockchip RKNN SDK クイック スタート: モデル変換、ボード デプロイメント、および Docker'
description: ボード接続、Miniforge、Toolkit2、RKNPU2、YOLOv5 Python/C例、精度評価、Dockerトラブルシューティングの完全V2.3.2ガイド。
translation_key: 091-rockchip-rknn-sdk-quick-start
slug: 091-rockchip-rknn-sdk-quick-start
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
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- Rockchip
- RKNN
- RK3588
- RK3576
- ツールキット2
- NPU
keywords: ArmSoMRockchipRKNN SDK Toolkit2 RKNPU2 YOLOv5
excerpt: ボード接続、Miniforge、Toolkit2、RKNPU2、YOLOv5 Python/C例、精度評価、Dockerトラブルシューティングの完全V2.3.2ガイド。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RKNN SDK クイック スタート: モデル変換、ボード デプロイメント、および Docker

## ArmSoM の適用性とソース {#armsom-applicability-and-source}

これは Rockchip プラットフォームのリファレンスであり、ArmSoM テスト レポートではありません。出典: RK-JC-YF-416、RKNN SDK V2.3.2、中国語 27 ページ、英語 29 ページ。中国語はその出典に従います。英語は原文に従い、ロシア語とドイツ語に完全に翻訳されています。中国語では、16 の中国語の PDF 図をすべて使用します。英語/ロシア語/ドイツ語は 16 の英語 PDF 原本を使用します。画像の Rockchip リファレンス ボード、コネクタ、電源アダプタは ArmSoM ボード仕様ではありません。 12V-2A/12V-3A を ArmSoM ハードウェアに直接適用しないでください。ソースには RK3562、RK3566/3568/3576/3588 シリーズおよび RV1126B がリストされていますが、ArmSoM ボード SDK/BSP、ファームウェア、またはカーネルの組み合わせは指定されていません。電源、OTG/adb、NPU ドライバー、Toolkit2/サーバー/ランタイムの互換性を確認します。 Linux 5.10.160、ドライバー 0.8.8、検出とログはソースの例です。インストール/デバッグ コマンドやハードウェア/パフォーマンス テストは実行されませんでした。 V2.3.2 はソース スナップショットであり、最新バージョンに関する主張ではありません。

> 安全性と編集上の注意: ソース コマンドには、root、adb remount、setenforce 0、docker グループ メンバーシップ、および --privileged が含まれます。これらはデバイス/ホストのセキュリティ境界に影響します。これらは保存されたソース参照であり、運用環境での使用が検証された命令ではありません。バージョン、パス、番号付けの違い、およびスクリーンショットのエラー ログについては、編集メモを参照してください。危険なコマンド オプションはサイレントに書き換えられていません。

[編集メモ](/docs/rockchip-rknn-sdk-quick-start/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/)


<!-- source: EN PDF p3; unit 0 -->

## 1 はじめに {#1-introduction}

<!-- source: EN PDF p3; unit 1 -->

このドキュメントは、RKNN-Toolkit2をコンピュータで素早く使用する方法に関する初心者のための詳細な導入を提供し、モデル変換を実行し、RKNPU2を使用してRockchip開発ボードにデプロイします。 このドキュメントで使用される例は、RKNNモデル動物園に統合されています。

<!-- source: EN PDF p3; unit 2 -->

対応プラットフォーム: RK3562、RK3566シリーズ、RK3568シリーズ、RK3576シリーズ、RK3588シリーズ、RV1126B。

<!-- source: EN PDF p3; unit 3 -->

## 2 開発ボードの準備 {#2-prepare-development-board}

<!-- source: EN PDF p3; unit 4 -->

この章では、開発ボードをコンピュータに接続する方法を 2 つの部分に分けて説明します。

<!-- source: EN PDF p3; unit 5 -->

開発ボードと接続ツールの紹介

<!-- source: EN PDF p3; unit 6 -->

開発ボードをコンピュータに接続する

<!-- source: EN PDF p3; unit 7 -->

### 2.1 開発ボードと接続ツールの概要 {#21-introduction-to-development-board-and-connection-tools}

<!-- source: EN PDF p3; unit 8 -->

1 円 開発ボード

<!-- source: EN PDF p4; unit 9 -->

![英語版のソースからの技術図、ページ4](/docs/rockchip-rknn-sdk-quick-start/assets/en-p004-figure-01.webp)

<!-- source: EN PDF p4; unit 10 -->

図2-1 RK3562開発ボード

<!-- source: EN PDF p4; unit 11 -->

![英語版のソースからの技術図、ページ4](/docs/rockchip-rknn-sdk-quick-start/assets/en-p004-figure-02.webp)

<!-- source: EN PDF p4; unit 12 -->

図2-2 RK3566開発ボード

<!-- source: EN PDF p5; unit 13 -->

![英語版のソースからの技術図、5ページ目](/docs/rockchip-rknn-sdk-quick-start/assets/en-p005-figure-01.webp)

<!-- source: EN PDF p5; unit 14 -->

図2-3 RK3568開発ボード

<!-- source: EN PDF p5; unit 15 -->

![英語版のソースからの技術図、5ページ目](/docs/rockchip-rknn-sdk-quick-start/assets/en-p005-figure-02.webp)

<!-- source: EN PDF p5; unit 16 -->

図2-4 RK3588開発ボード

<!-- source: EN PDF p6; unit 17 -->

![英語版のソースからの技術図、ページ6](/docs/rockchip-rknn-sdk-quick-start/assets/en-p006-figure-01.webp)

<!-- source: EN PDF p6; unit 18 -->

図2-5 RK3576開発ボード

<!-- source: EN PDF p6; unit 19 -->

![英語版のソースからの技術図、ページ6](/docs/rockchip-rknn-sdk-quick-start/assets/en-p006-figure-02.webp)

<!-- source: EN PDF p6; unit 20 -->

図2-6 RV1126B開発ボード

<!-- source: EN PDF p7; unit 21 -->

![英語のソースからの技術図, ページ 7](/docs/rockchip-rknn-sdk-quick-start/assets/en-p007-figure-01.webp)

<!-- source: EN PDF p7; unit 22 -->

図2-7 RV1126B開発ボード(サイドビュー)

<!-- source: EN PDF p7; unit 23 -->

. . 開発ボードとコンピュータを接続するためのデータケーブル

<!-- source: EN PDF p7; unit 24 -->

![英語のソースからの技術図, ページ 7](/docs/rockchip-rknn-sdk-quick-start/assets/en-p007-figure-02.webp)

<!-- source: EN PDF p7; unit 25 -->

図2-8 USB-Aデータケーブル(RK3562/RK3568開発ボード用)

<!-- source: EN PDF p7; unit 26 -->

![英語のソースからの技術図, ページ 7](/docs/rockchip-rknn-sdk-quick-start/assets/en-p007-figure-03.webp)

<!-- source: EN PDF p7; unit 27 -->

図2-9 マイクロUSBデータケーブル(RK3566開発ボード用)

<!-- source: EN PDF p8; unit 28 -->

![英語のソースからの技術図、ページ8](/docs/rockchip-rknn-sdk-quick-start/assets/en-p008-figure-01.webp)

<!-- source: EN PDF p8; unit 29 -->

図2-10 USB-Cデータケーブル(RK3576/RK3588開発ボード用)

<!-- source: EN PDF p8; unit 30 -->

3 円 パワーアダプター

<!-- source: EN PDF p8; unit 31 -->

![英語のソースからの技術図、ページ8](/docs/rockchip-rknn-sdk-quick-start/assets/en-p008-figure-02.webp)

<!-- source: EN PDF p8; unit 32 -->

図2-11 12V-2A出力付きパワーアダプター(RK3562/RK3566/RK3568開発ボード用)

<!-- source: EN PDF p8; unit 33 -->

![英語のソースからの技術図、ページ8](/docs/rockchip-rknn-sdk-quick-start/assets/en-p008-figure-03.webp)

<!-- source: EN PDF p8; unit 34 -->

図2-12 12V-3A出力付きパワーアダプター(RK3576/RK3588開発ボード用)

<!-- source: EN PDF p8; unit 35 -->

### 2.2 開発ボードをコンピュータに接続する {#22-connect-the-development-board-to-the-computer}

<!-- source: EN PDF p8; unit 36 -->

RK3568をコンピュータに開発ボードを接続する方法を説明する例として挙げます。

<!-- source: EN PDF p8; unit 37 -->

1\。 Ubuntu18.04 / Ubuntu20.04 / Ubuntu22.04 オペレーティング システムを搭載したコンピューターを準備します。

<!-- source: EN PDF p8; unit 38 -->

2\。写真で電源インターフェイスの場所を見つけて、開発ボードの電源アダプターを接続します。

<!-- source: EN PDF p9; unit 39 -->

3\。データ ケーブルを使用して開発ボードとコンピュータを接続します。 (生産バッチが異なるため、開発ボードのデータ ケーブル インターフェイスの種類と位置が変更される場合があることに注意してください。通常、OTG という文字が印刷されているインターフェイスがデータ ケーブル インターフェイスです。)

<!-- source: EN PDF p9; unit 40 -->

4\。電源スイッチをオンにして、開発ボード システムが起動するまで待ちます。

<!-- source: EN PDF p9; unit 41 -->

![英語のソースからの技術図, ページ 9](/docs/rockchip-rknn-sdk-quick-start/assets/en-p009-figure-01.webp)

<!-- source: EN PDF p9; unit 42 -->

図2-13 RK3568開発ボード

<!-- source: EN PDF p9; unit 43 -->

1 円 開発ボードがコンピュータに接続されているか確認してください

<!-- source: EN PDF p9; unit 44 -->

コンピュータのターミナル ウィンドウ (コマンド ライン インターフェイス) で、次のコマンドを実行します。

<!-- source: EN PDF p9; unit 45 -->

```text
# If adb has not been installed, please install it first using 'sudo apt install adb'
adb devices
```

<!-- source: EN PDF p9; unit 46 -->

成功した接続の出力情報は、13af7b28115662cdがRK3568のデバイスIDである場合、次のとおりです。 デバイスが表示されていない場合は、トラブルシューティングについては、第6.1項を参照してください。

<!-- source: EN PDF p9; unit 47 -->

```text
$ adb devices
List of devices attached
13af7b28115662cd device
```

<!-- source: EN PDF p9; unit 48 -->

## 3 開発環境の準備 {#3-prepare-development-environment}

<!-- source: EN PDF p9; unit 49 -->

この章では、開発環境をコンピュータに直接インストールする方法を紹介します。以降のサンプルプログラムの実行処理についても、直接インストールを例にして説明します。 Docker 環境でサンプルプログラムを実行する必要がある場合は、第 5 章を参照して開発環境を準備してください。

<!-- source: EN PDF p9; unit 50 -->

この章は 4 つの部分に分かれています。

<!-- source: EN PDF p9; unit 51 -->

RKNN 関連リポジトリのダウンロード

<!-- source: EN PDF p9; unit 52 -->

RKNN-Toolkit2環境をコンピュータにインストールする

<!-- source: EN PDF p10; unit 53 -->

コンパイルツールをコンピュータにインストールする

<!-- source: EN PDF p10; unit 54 -->

ボードにRKNPU2環境をインストール

<!-- source: EN PDF p10; unit 55 -->

### 3.1 RKNN 関連リポジトリのダウンロード {#31-download-rknn-related-repositories}

<!-- source: EN PDF p10; unit 56 -->

RKNN リポジトリを保存する新しいディレクトリを作成することをお勧めします。たとえば、「Projects」という名前のフォルダーを作成し、そのディレクトリに RKNN-Toolkit2 および RKNN Model Zoo リポジトリを配置します。次のコマンドを参照してください。

<!-- source: EN PDF p10; unit 57 -->

```text
# Create the 'Projects' folder
mkdir Projects

# Switch to this directory
cd Projects

# Download the RKNN-Toolkit2 repository
git clone https://github.com/airockchip/rknn-toolkit2.git --depth 1

# Download the RKNN Model Zoo repository
git clone https://github.com/airockchip/rknn_model_zoo.git --depth 1

# Notice:
# 1. Parameter --depth 1 means to clone only the latest commit
# 2. If the 'git clone' command fails, you can also download the compressed file directly from GitHub and unzip it locally in this directory.
```

<!-- source: EN PDF p10; unit 58 -->

全体的なディレクトリ構造:

<!-- source: EN PDF p10; unit 59 -->

```text
Projects
├── rknn-toolkit2
│ ├── doc
│ ├── rknn-toolkit2
│ │ ├── packages
│ │ ├── docker
│ │ └── ...
│ ├── rknpu2
│ │ ├── runtime
│ │ └── ...
│ └── ...
└── rknn_model_zoo
  ├── datasets
  ├── examples
  └── ...
```

<!-- source: EN PDF p10; unit 60 -->

### 3.2 RKNN-Toolkit2環境をコンピュータにインストールする {#32-install-the-rknn-toolkit2-environment-on-the-computer}

<!-- source: EN PDF p10; unit 61 -->

#### 3.2.1 Pythonのインストール {#321-install-python}

<!-- source: EN PDF p10; unit 62 -->

Python 3.8 環境がシステムにインストールされていない場合、または Python の複数のバージョンがインストールされている場合は、Miniforge Conda を使用して新しい Python 3.8 環境を作成することをお勧めします。

<!-- source: EN PDF p11; unit 63 -->

##### 3.2.1.1 Miniforge Conda のインストール {#3211-install-miniforge-conda}

<!-- source: EN PDF p11; unit 64 -->

コンピューターのターミナル ウィンドウで次のコマンドを実行して、Miniforge Conda がインストールされているかどうかを確認します。すでにインストールされている場合は、この手順をスキップできます。

<!-- source: EN PDF p11; unit 65 -->

```text
conda -V
# Reference output: conda 23.9.0, indicating that Miniforge Conda version is 23.9.0
# If it shows 'conda: command not found', it means Miniforge Conda is not installed.
```

<!-- source: EN PDF p11; unit 66 -->

Miniforge Conda がインストールされていない場合は、次のリンクから Miniforge Conda インストーラーをダウンロードできます。

<!-- source: EN PDF p11; unit 67 -->

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

<!-- source: EN PDF p11; unit 68 -->

次に、次のコマンドを使用して Miniforge Conda をインストールします。

<!-- source: EN PDF p11; unit 69 -->

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

<!-- source: EN PDF p11; unit 70 -->

##### 3.2.1.2 Miniforge Conda を使用した Python 環境の作成 {#3212-create-python-environment-using-miniforge-conda}

<!-- source: EN PDF p11; unit 71 -->

コンピューターのターミナル ウィンドウで次のコマンドを実行して、Miniforge conda ベース環境に切り替えます。

<!-- source: EN PDF p11; unit 72 -->

```text
source ~/miniforge3/bin/activate
# Upon successful activation, the command prompt will change to the following form:
# (base) xxx@xxx:~$
```

<!-- source: EN PDF p11; unit 73 -->

次のコマンドを使用して、「toolkit2」という名前の Python 3.8 環境を作成します。

<!-- source: EN PDF p11; unit 74 -->

```text
conda create -n toolkit2 python=3.8
```

<!-- source: EN PDF p11; unit 75 -->

「toolkit2」環境をアクティブ化します。続いて、この環境にRKNN-Toolkit2をインストールします。

<!-- source: EN PDF p11; unit 76 -->

```text
conda activate toolkit2
# Upon successful activation, the command prompt will change to the following form:
# (toolkit2) xxx@xxx:~$
```

<!-- source: EN PDF p11; unit 77 -->

#### 3.2.2 RKNN-Toolkit2のインストール {#322-install-rknn-toolkit2}

<!-- source: EN PDF p11; unit 78 -->

「toolkit2」環境をアクティブ化した後、pip ソースまたはローカル ホイール パッケージを使用して RKNN-Toolkit2 をインストールできます。

<!-- source: EN PDF p11; unit 79 -->

pip ソース経由でインストールする

<!-- source: EN PDF p11; unit 80 -->

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

<!-- source: EN PDF p11; unit 81 -->

ローカルホイールパッケージ経由でインストールする

<!-- source: EN PDF p12; unit 82 -->

```text
# Switch to the rknn-toolkit2 directory
cd Projects/rknn-toolkit2/rknn-toolkit2

# Please choose the appropriate requirements file based on the Python version and processor architecture:
# where cpxx is the Python version
pip install -r packages/x86_64/requirements_cpxx.txt
# pip install -r packages/arm64/arm64_requirements_cpxx.txt

# Install RKNN-Toolkit2
# Please choose the appropriate wheel package file based on the Python version and processor architecture:
# where x.x.x is the RKNN-Toolkit2 version number, cpxx is the Python version
pip install packages/x86_64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
# pip install packages/arm64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_aarch64.manylinux2014_aarch64.whl
```

<!-- source: EN PDF p12; unit 83 -->

#### 3.2.3 RKNN-Toolkit2環境が正常にインストールされているか確認する {#323-check-if-the-rknn-toolkit2-environment-is-installed-successfully}

<!-- source: EN PDF p12; unit 84 -->

次のコマンドを実行します。エラーが報告されない場合は、RKNN-Toolkit2 環境が正常にインストールされたことを示します。

<!-- source: EN PDF p12; unit 85 -->

```text
# Switch to Python interactive mode
python

# Import the RKNN class
from rknn.api import RKNN
```

<!-- source: EN PDF p12; unit 86 -->

インストールが失敗した場合は、「Rockchip_RKNPU_User_Guide_RKNN_SDK_EN.pdf」ドキュメントの第 10.2 章「RKNN-Toolkit2 インストールの問題」を参照してください。 RKNN-Toolkit2 環境のインストールの失敗を解決するための詳細なソリューションを提供します。

<!-- source: EN PDF p12; unit 87 -->

### 3.3 コンピュータにコンパイル ツールをインストールする {#33-install-compilation-tools-on-the-computer}

<!-- source: EN PDF p12; unit 88 -->

#### 3.3.1 CMake のインストール {#331-install-cmake}

<!-- source: EN PDF p12; unit 89 -->

コンピューター端末で次のコマンドを実行します。

<!-- source: EN PDF p12; unit 90 -->

```text
# Update package list
sudo apt update

# Install cmake
sudo apt install cmake
```

<!-- source: EN PDF p12; unit 91 -->

#### 3.3.2 コンパイラのインストール {#332-install-compiler}

<!-- source: EN PDF p12; unit 92 -->

##### 3.3.2.1 開発ボードのシステムタイプとアーキテクチャの確認 {#3321-confirm-the-system-type-and-architecture-of-the-development-board}

<!-- source: EN PDF p12; unit 93 -->

便宜上、このドキュメントの残りの部分では、開発ボードを指すために「ボード」を使用します。

<!-- source: EN PDF p12; unit 94 -->

1 円 基板のシステムタイプを確認

<!-- source: EN PDF p12; unit 95 -->

コンピューター端末で次のコマンドを実行します。

<!-- source: EN PDF p12; unit 96 -->

```text
adb shell getprop ro.build.version.release
```

<!-- source: EN PDF p12; unit 97 -->

出力が数値 (Android システム バージョン) の場合、ボードが Android システム上で実行されていることを示します。

<!-- source: EN PDF p13; unit 98 -->

```text
$ adb shell getprop ro.build.version.release
12
```

<!-- source: EN PDF p13; unit 99 -->

それ以外の場合、ボードは Linux システム上で実行されます。

<!-- source: EN PDF p13; unit 100 -->

```text
$ adb shell getprop ro.build.version.release
/bin/sh: getprop: not_found
```

<!-- source: EN PDF p13; unit 101 -->

1 円 基板のシステムアーキテクチャを確認します

<!-- source: EN PDF p13; unit 102 -->

ボードが Android システムで実行されている場合は、コンピューター上で次のコマンドを実行してシステム アーキテクチャをクエリできます。

<!-- source: EN PDF p13; unit 103 -->

```text
adb shell getprop ro.product.cpu.abi
```

<!-- source: EN PDF p13; unit 104 -->

このコマンドのリファレンス出力は次のとおりです。ここで、arm64-v8a は ARM 64 ビット アーキテクチャ、ABI バージョン 8 を示します。

<!-- source: EN PDF p13; unit 105 -->

```text
$ adb shell getprop ro.product.cpu.abi
arm64-v8a
```

<!-- source: EN PDF p13; unit 106 -->

ボードが Linux システムで実行されている場合は、コンピューター上で次のコマンドを実行して、システム アーキテクチャをクエリできます。

<!-- source: EN PDF p13; unit 107 -->

```text
adb shell uname -a
```

<!-- source: EN PDF p13; unit 108 -->

このコマンドのリファレンス出力は次のとおりです。ここで、aarch64 は ARM 64 ビット アーキテクチャを示します。

<!-- source: EN PDF p13; unit 109 -->

```text
$ adb shell uname -a
Linux Rockchip 5.10.160 #183 SMP Tue Oct 24 18:52:11 CST 2023 aarch64 GNU/Linux
```

<!-- source: EN PDF p13; unit 110 -->

##### 3.3.2.2 Android システム開発ボードへの NDK のインストール {#3322-install-ndk-on-android-system-development-board}

<!-- source: EN PDF p13; unit 111 -->

注: このセクションは、Android システムを搭載した開発ボードに適用されます。ボードが Linux システムで実行されている場合は、このセクションをスキップしてください。

<!-- source: EN PDF p13; unit 112 -->

NDK ダウンロード URL (r19c バージョンをダウンロードすることをお勧めします): [https://dl.google.com/android/repository/android-ndk-r19c-linux-x86_64.zip](https://dl.google.com/android/repository/android-ndk-r19c-linux-x86_64.zip)]

<!-- source: EN PDF p13; unit 113 -->

ソフトウェアパッケージを抽出する

<!-- source: EN PDF p13; unit 114 -->

NDK ソフトウェア パッケージを「プロジェクト」フォルダーに抽出することをお勧めします。場所は次のとおりです。

<!-- source: EN PDF p13; unit 115 -->

```text
Projects
├── rknn-toolkit2
├── rknn_model_zoo
└── android-ndk-r19c # This path will be used when compiling RKNN C Demo
```

<!-- source: EN PDF p13; unit 116 -->

この時点で、NDK コンパイラーへのパスは Projects/android-ndk-r19c です。

<!-- source: EN PDF p14; unit 117 -->

##### 3.3.2.3 Linux システム開発ボードへの GCC クロスコンパイラーのインストール {#3323-install-gcc-cross-compiler-on-linux-system-development-board}

<!-- source: EN PDF p14; unit 118 -->

注: このセクションは、Linux システムを搭載した開発ボードに適用されます。ボードが Android システムで実行されている場合は、このセクションをスキップしてください。

<!-- source: EN PDF p14; unit 119 -->

GCC ダウンロード URL

<!-- source: EN PDF p14; unit 120 -->

ボードは 64 ビット システムです: [https://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/aarch64-linux-gnu/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz](https://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/aarch64-linux-gnu/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz)]

<!-- source: EN PDF p14; unit 121 -->

ボードは 32 ビット システムです: [https://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/arm-linux-gnueabihf/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf.tar.xz](https://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/arm-linux-gnueabihf/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf.tar.xz)]

<!-- source: EN PDF p14; unit 122 -->

ソフトウェアパッケージを抽出する

<!-- source: EN PDF p14; unit 123 -->

GCC ソフトウェア パッケージを「プロジェクト」フォルダーに抽出することをお勧めします。 64 ビット システム用の GCC パッケージを例に挙げると、場所は次のとおりです。

<!-- source: EN PDF p14; unit 124 -->

```text
  Projects
  ├── rknn-toolkit2
  ├── rknn_model_zoo
  └── gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu # This path will be used when compiling the RKNN C Demo
```

<!-- source: EN PDF p14; unit 125 -->

この時点で、GCCコンパイラへのパスはProjects/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnuです。

<!-- source: EN PDF p14; unit 126 -->

### 3.4 RKNPU2環境をボードにインストールする {#34-install-rknpu2-environment-on-the-board}

<!-- source: EN PDF p14; unit 127 -->

#### 3.4.1 RKNPU2ドライババージョンを確認します {#341-confirm-the-rknpu2-driver-version}

<!-- source: EN PDF p14; unit 128 -->

ボード上で以下のコマンドを実行して、RKNPU2ドライババージョンをクエリすることができます。

<!-- source: EN PDF p14; unit 129 -->

```text
dmesg | grep -i rknpu
```

<!-- source: EN PDF p14; unit 130 -->

下記の図のように、現行のRKNPU2ドライババージョンは0.8.8となります。

<!-- source: EN PDF p14; unit 131 -->

![英語のソースからの技術図, ページ 14](/docs/rockchip-rknn-sdk-quick-start/assets/en-p014-figure-01.webp)

コピー可能なソース ログの転写 (ソース エラー メッセージを含む。ArmSoM テストではない):

```text
rk3588_s_evb7:/ $ dmesg | grep -i rknpu
[    2.919448] [    T1] RKNPU fdab0000.npu: Adding to iommu group 0
[    2.919608] [    T1] RKNPU fdab0000.npu: RKNPU: rknpu iommu is enabled, using iommu mode
[    2.920935] [    T1] RKNPU fdab0000.npu: can't request region for resource [mem 0xfdab0000-0xfdabffff]
[    2.920959] [    T1] RKNPU fdab0000.npu: can't request region for resource [mem 0xfdac0000-0xfdacffff]
[    2.920973] [    T1] RKNPU fdab0000.npu: can't request region for resource [mem 0xfdad0000-0xfdadffff]
[    2.921339] [    T1] [drm] Initialized rknpu 0.8.8 20230428 for fdab0000.npu on minor 1
[    2.924082] [    T1] RKNPU fdab0000.npu: RKNPU: bin=0
[    2.924994] [    T1] RKNPU fdab0000.npu: leakage=10
[    2.925052] [    T1] debugfs: Directory 'fdab0000.npu-rknpu' with parent 'vdd_npu_s0' already present!
[    2.931816] [    T1] RKNPU fdab0000.npu: pvtm=866
[    2.936313] [    T1] RKNPU fdab0000.npu: pvtm-volt-sel=3
[    2.937408] [    T1] RKNPU fdab0000.npu: avs=0
[    2.937608] [    T1] RKNPU fdab0000.npu: l=10000 h=85000 hyst=5000 l_limit=0 h_limit=800000000 h_table=0
[    2.948777] [    T1] RKNPU fdab0000.npu: failed to find power_model node
[    2.948814] [    T1] RKNPU fdab0000.npu: RKNPU: failed to initialize power model
[    2.948826] [    T1] RKNPU fdab0000.npu: RKNPU: failed to get dynamic-coefficient
```

<!-- source: EN PDF p14; unit 132 -->

図3-1 RKNPU2ドライババージョン情報

<!-- source: EN PDF p14; unit 133 -->

Rockchip開発ボードの公式ファームウェアは、RKNPU2ドライバをすべてインストールします。上記のコマンドがNPUドライババージョンをクエリできない場合、NPUドライバをインストールしていないサードパーティのファームウェアを使用している場合があります。ファームウェアソースコードをお持ちの場合は、カーネルコンフィグのCONFIG_ROCKCHIP_RKNPUオプションの値を変更して、NPUドライバを統合し、カーネルドライバを再コンパイルし、フラッシュを解除することができます。RKNPU2ドライババージョン> 0.92 = 0.92。

<!-- source: EN PDF p15; unit 135 -->

#### 3.4.2 RKNPU2環境がインストールされているかどうかを確認します {#342-check-if-the-rknpu2-environment-is-installed}

<!-- source: EN PDF p15; unit 136 -->

RKNN-Toolkit2のオンボードデバッグ機能は、ボード上のRKNPU2環境のインストールとrknn_serverサービスの開始を必要とします。 RKNPU2環境の2つの基本的な概念は次のとおりです。

<!-- source: EN PDF p15; unit 137 -->

RKNN サーバー: 開発ボード上で実行されるバックグラウンド プロキシ サービス。このサービスの主な機能は、コンピュータからUSB経由で送信されたデータをボードRuntimeに相当するインターフェースを呼び出して処理し、処理結果をコンピュータに返すことです。

<!-- source: EN PDF p15; unit 138 -->

RKNPU2ランタイムライブラリ(librknnrt.so):主な責任は、システムにRKNNモデルをロードし、専用のニューラル処理ユニット(NPU)を呼び出すことでRKNNモデルの推論操作を実行することです。

<!-- source: EN PDF p15; unit 139 -->

ボードにRKNN Serverとランタイムライブラリがインストールされていない、またはRKNN Serverおよびランタイムライブラリのバージョンが一致しない場合は、RKNPU2環境を再インストールする必要があります。 (注: 1. RKNNモデルを動的入力寸法で使用する場合は、RKNN Serverとランタイムライブラリバージョン> = 1.5.0が必要です。 2. RKNN Server、ランタイムライブラリ、RKNN-Toolkit2のバージョンが一貫していることを確認してください。 最新バージョンをインストールすることをお勧めします)

<!-- source: EN PDF p15; unit 140 -->

ほとんどの場合、開発ボードには、デフォルトでRKNPU2環境の一貫したバージョンが既に搭載されています。このコマンドは、次のコマンドで確認することができます。(RKNPU2環境がインストールされていない場合やバージョンが矛盾している場合は、次のセクションの手順に従って、RKNPU2環境をインストール/更新してください)

<!-- source: EN PDF p15; unit 141 -->

1 円 ボードはAndroidシステム上で実行されます

<!-- source: EN PDF p15; unit 142 -->

RKNPU2環境がインストールされているかどうかをチェック

<!-- source: EN PDF p15; unit 143 -->

rknn_serverサービスを開始できると、RKNPU2環境が既にボードにインストールされていることを意味する。

<!-- source: EN PDF p15; unit 144 -->

```text
# Switch to the board
adb shell

# Start rknn_server
su
setenforce 0
/vendor/bin/rknn_server &
```

<!-- source: EN PDF p15; unit 145 -->

次の出力が表示された場合、rknn_serverサービスは正常に起動していることを意味します。RKNPU2環境がインストールされていることを示します。

<!-- source: EN PDF p15; unit 146 -->

```text
start rknn server, version: x.x.x
```

<!-- source: EN PDF p15; unit 147 -->

バージョンが一致しているかどうかを確認する

<!-- source: EN PDF p15; unit 148 -->

```text
# Query rknn_server version
strings /vendor/bin/rknn_server | grep -i "rknn_server version"

# Query librknnrt.so library version
# For 64-bit systems
strings /vendor/lib64/librknnrt.so | grep -i "librknnrt version"

# For 32-bit systems
strings /vendor/lib/librknnrt.so | grep -i "librknnrt version"
```

<!-- source: EN PDF p16; unit 149 -->

次の出力が表示された場合、rknn_serverバージョンがx.x.xで、librknnrt.soのバージョンはx.x.xです。

<!-- source: EN PDF p16; unit 150 -->

```text
rknn_server version: x.x.x
librknnrt version: x.x.x
```

<!-- source: EN PDF p16; unit 151 -->

1 円 ボードはLinuxシステム上で実行されます

<!-- source: EN PDF p16; unit 152 -->

RKNPU2環境がインストールされているかどうかをチェック

<!-- source: EN PDF p16; unit 153 -->

rknn_serverサービスを開始できると、RKNPU2環境が既にボードにインストールされていることを意味する。

<!-- source: EN PDF p16; unit 154 -->

```text
# Switch to the board
adb shell

# Start rknn_server
restart_rknn.sh
```

<!-- source: EN PDF p16; unit 155 -->

次の出力が表示された場合、rknn_serverサービスは正常に起動していることを意味します。RKNPU2環境がインストールされていることを示します。

<!-- source: EN PDF p16; unit 156 -->

```text
start rknn server, version: x.x.x
```

<!-- source: EN PDF p16; unit 157 -->

バージョンが一致しているかどうかを確認する

<!-- source: EN PDF p16; unit 158 -->

```text
# Query rknn_server version
strings /usr/bin/rknn_server | grep -i "rknn_server version"

# Query librknnrt.so library version
strings /usr/lib/librknnrt.so | grep -i "librknnrt version"
```

<!-- source: EN PDF p16; unit 159 -->

次の出力が表示された場合、rknn_serverバージョンがx.x.xで、librknnrt.soのバージョンはx.x.xです。

<!-- source: EN PDF p16; unit 160 -->

```text
rknn_server version: x.x.x
librknnrt version: x.x.x
```

<!-- source: EN PDF p16; unit 161 -->

#### 3.4.3 RKNPU2環境のインストール/更新 {#343-installupdate-the-rknpu2-environment}

<!-- source: EN PDF p16; unit 162 -->

異なるボードシステムでは、異なるRKNPU2環境の設置が必要です。各システムのインストール方法をご紹介します。

<!-- source: EN PDF p16; unit 163 -->

Note: 既にバージョン一貫性のあるRKNPU2環境をインストールしている場合は、このセクションをスキップできます。

<!-- source: EN PDF p16; unit 164 -->

1 円 ボードはAndroidシステム上で実行されます

<!-- source: EN PDF p16; unit 165 -->

rknpu2ディレクトリに切り替えて、対応するrknn_serverとlibrknnrt.soをボードに押し込むためにadbツールを使用して、rknn_serverを開始します。 次のコマンドを参照してください。

<!-- source: EN PDF p16; unit 166 -->

```text
# Switch to the rknpu2 directory
cd Projects/rknn-toolkit2/rknpu2

# Switch to root user permissions
adb root
# Remount the file system as read-write
adb remount

# Push the rknn_server executable
# Note: In a 64-bit Android system, BOARD_ARCH corresponds to the arm64 directory; in 32-bit systems, it corresponds to the arm directory.
adb push runtime/Android/rknn_server/${BOARD_ARCH}/rknn_server /vendor/bin/

# Push the librknnrt.so library
# For 64-bit systems
adb push runtime/Android/librknn_api/arm64-v8a/librknnrt.so /vendor/lib64/

# For 32-bit systems
adb push runtime/Android/librknn_api/armeabi-v7a/librknnrt.so /vendor/lib/

# Switch to the board
adb shell

# Grant executable permissions
chmod +x /vendor/bin/rknn_server

# Restart the rknn_server service
su
setenforce 0
/vendor/bin/rknn_server &
```

<!-- source: EN PDF p17; unit 168 -->

1 円 ボードはLinuxシステム上で実行されます

<!-- source: EN PDF p17; unit 169 -->

rknpu2ディレクトリに切り替えて、対応するrknn_serverとlibrknnrt.soをボードに押し込むためにadbツールを使用して、rknn_serverを開始します。 次のコマンドを参照してください。

<!-- source: EN PDF p17; unit 170 -->

```text
# Switch to the rknpu2 directory
cd Projects/rknn-toolkit2/rknpu2

# Push rknn_server to the board
# Note: In 64-bit Linux systems, BOARD_ARCH corresponds to the aarch64 directory. in 32-bit systems, it corresponds to the armhf directory.
adb push runtime/Linux/rknn_server/${BOARD_ARCH}/usr/bin/* /usr/bin

# Push librknnrt.so
adb push runtime/Linux/librknn_api/${BOARD_ARCH}/librknnrt.so /usr/lib

# Switch to the board
adb shell

# Grant executable permissions
chmod +x /usr/bin/rknn_server
chmod +x /usr/bin/start_rknn.sh
chmod +x /usr/bin/restart_rknn.sh

# Restart the rknn_server service
restart_rknn.sh
```

<!-- source: EN PDF p18; unit 171 -->

## 4 サンプルプログラムの実行 {#4-run-example-programs}

<!-- source: EN PDF p18; unit 172 -->

この章では、開発ボード上でサンプル プログラムをすばやく実行する方法を紹介します。これは 3 つの部分に分かれています。

<!-- source: EN PDF p18; unit 173 -->

RKNN模型動物園の紹介

<!-- source: EN PDF p18; unit 174 -->

RKNN Python デモを実行する方法

<!-- source: EN PDF p18; unit 175 -->

RKNN C デモを実行する方法

<!-- source: EN PDF p18; unit 176 -->

### 4.1 RKNN 模型動物園の紹介 {#41-introduction-to-rknn-model-zoo}

<!-- source: EN PDF p18; unit 177 -->

RKNN Model Zoo は、ユーザーが Rockchip の開発ボードでさまざまな一般的なモデルを迅速に実行できるように設計されたサンプル コードを提供します。プロジェクトのディレクトリ構造は次のとおりです。

<!-- source: EN PDF p18; unit 178 -->

```text
rknn_model_zoo
├── 3rdparty # Third-party libraries
├── datasets # Datasets
├── examples # Example code
├── utils # Commonly used methods
├── build-android.sh # Compilation script for Android system board
├── build-linux.sh # Compilation script for Linux system board
└── ...
```

<!-- source: EN PDF p18; unit 179 -->

サンプル ディレクトリには、MobileNet や YOLO などの一般的なモデル サンプルがいくつかあります。各モデル サンプルには、サンプル コードの Python バージョンと C/C++ バージョンの両方が提供されます (便宜上、これらを RKNN Python デモおよび RKNN C デモと呼びます)。 YOLOv5 モデルを例に挙げると、そのディレクトリ構造は次のとおりです。

<!-- source: EN PDF p18; unit 180 -->

```text
rknn_model_zoo
├── examples
│ └── yolov5
│ ├── cpp # C/C++ version of the sample code
│ ├── model # Models, test images, and other files
│ ├── python # Python version of the sample code
│ └── README.md
└── ...
```

<!-- source: EN PDF p18; unit 181 -->

### 4.2 RKNN Python デモを実行する方法 {#42-how-to-run-rknn-python-demo}

<!-- source: EN PDF p18; unit 182 -->

ここでは、YOLOv5 を例として、RKNN Python Demo の使い方を紹介します。

<!-- source: EN PDF p18; unit 183 -->

注: 異なる RKNN Python デモでは、使用方法が異なる場合があります。それぞれのディレクトリにある README.md ファイルの手順に従ってください。

<!-- source: EN PDF p18; unit 184 -->

#### 4.2.1 モデルの準備 {#421-prepare-model}

<!-- source: EN PDF p18; unit 185 -->

rknn_model_zoo/examples/yolov5/modelディレクトリに切り替え、download_model.shスクリプトを実行します。このスクリプトは、利用可能なYOLOv5 ONNXモデルをダウンロードして、現在のモデルディレクトリに格納します。次のコマンドを参照してください。

<!-- source: EN PDF p19; unit 186 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/model directory
cd Projects/rknn_model_zoo/examples/yolov5/model

# Run the download_model.sh script to download the yolov5 ONNX model
# For example, the downloaded ONNX model is stored at model/yolov5s_relu.onnx
./download_model.sh
```

<!-- source: EN PDF p19; unit 187 -->

#### 4.2.2 モデル変換 {#422-model-conversion}

<!-- source: EN PDF p19; unit 188 -->

rknn_model_zoo/examples/yolov5/python ディレクトリに切り替えて、convert.py スクリプトを実行します。このスクリプトは元の ONNX モデルを RKNN モデルに変換します。次のコマンドを参照してください。

<!-- source: EN PDF p19; unit 189 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the convert.py script to convert the original ONNX model to RKNN format
# Usage: python convert.py model_path [rk3566|rk3588|rk3562] [i8/fp] [output_path]
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
```

<!-- source: EN PDF p19; unit 190 -->

#### 4.2.3 RKNN Python デモの実行 {#423-run-rknn-python-demo}

<!-- source: EN PDF p19; unit 191 -->

rknn_model_zoo/examples/yolov5/python ディレクトリに切り替え、yolov5.py スクリプトを実行し、オンボードのデバッグを使用して開発ボード上でYOLOv5モデルを実行できます。次のコマンドを参照してください。

<!-- source: EN PDF p19; unit 192 -->

```text
# Switch to the Projects/rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the yolov5.py script to execute YOLOv5 model on the edge device
# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform} --img_show

# If the --img_show parameter is included, the result image will be displayed
# Note: Here, the example is for the rk3588 platform. if using a different board, modify the platform type in the command accordingly
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_show

# If you want to run the original onnx model on the computer first, you can use the following command
# Usage: python yolov5.py --model_path {onnx_model} --img_show
python yolov5.py --model_path ../model/yolov5s_relu.onnx --img_show
```

<!-- source: EN PDF p19; unit 193 -->

デフォルトの入力画像はmodel/bus.jpgで、出力画像は以下のようになります。

<!-- source: EN PDF p20; unit 194 -->

![英語版のソースからの技術図、ページ20](/docs/rockchip-rknn-sdk-quick-start/assets/en-p020-figure-01.webp)

<!-- source: EN PDF p20; unit 195 -->

図 4-1 RKNN Python デモの出力イメージ

<!-- source: EN PDF p20; unit 196 -->

#### 4.2.4 精度評価（オプション） {#424-accuracy-evaluation-optional}

<!-- source: EN PDF p20; unit 197 -->

rknn_model_zoo/datasets ディレクトリは、精度評価用のデータセットを保存します。まず、評価データをダウンロードして、このディレクトリに保存する必要があります。例えば、YOLOv5 モデルの場合、COCO のデータセットのダウンロードが必要です。rknn_model_zoo/datasets/CO ディレクトリを入力し、download_eval_dataset.py スクリプトを実行します。このスクリプトは、現在の COCO ディレクトリに val2017 のデータセットをダウンロードし、保存します。参照は次のとおりです。

<!-- source: EN PDF p20; unit 198 -->

```text
# Switch to the rknn_model_zoo/datasets/COCO directory
cd Projects/rknn_model_zoo/datasets/COCO

# Run the download_eval_dataset.py script to download the COCO dataset
python download_eval_dataset.py
```

<!-- source: EN PDF p20; unit 199 -->

精度評価を実行するときは、-coco_map_test パラメータとデータセットパス --img_folder を指定する必要があります。参照コマンドは以下の通りです。

<!-- source: EN PDF p21; unit 200 -->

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

<!-- source: EN PDF p21; unit 201 -->

### 4.3 RKNN C デモを実行する方法 {#43-how-to-run-rknn-c-demo}

<!-- source: EN PDF p21; unit 202 -->

YOLOv5 モデルを例として、RKNN C デモの使用法を紹介します。

<!-- source: EN PDF p21; unit 203 -->

注: 異なる RKNN C デモの使用法には違いがある場合があります。それぞれのディレクトリにある README.md ファイルに記載されている手順に従って実行してください。

<!-- source: EN PDF p21; unit 204 -->

#### 4.3.1 モデルの準備 {#431-prepare-model}

<!-- source: EN PDF p21; unit 205 -->

rknn_model_zoo/examples/yolov5/modelディレクトリに切り替え、download_model.shスクリプトを実行します。このスクリプトは、利用可能なYOLOv5 ONNXモデルをダウンロードして、現在のモデルディレクトリに格納します。次のコマンドを参照してください。

<!-- source: EN PDF p21; unit 206 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/model directory
cd Projects/rknn_model_zoo/examples/yolov5/model

# Run the download_model.sh script to download the yolov5 ONNX model
# For example, the downloaded ONNX model is stored at model/yolov5s_relu.onnx
./download_model.sh
```

<!-- source: EN PDF p21; unit 207 -->

#### 4.3.2 モデル変換 {#432-model-conversion}

<!-- source: EN PDF p21; unit 208 -->

rknn_model_zoo/examples/yolov5/python ディレクトリに切り替えて、convert.py スクリプトを実行します。このスクリプトは元の ONNX モデルを RKNN モデルに変換します。次のコマンドを参照してください。

<!-- source: EN PDF p21; unit 209 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the convert.py script to convert the original ONNX model to RKNN format
# Usage: python convert.py model_path [rk3566|rk3588|rk3562] [i8/fp] [output_path]
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
```

<!-- source: EN PDF p21; unit 210 -->

#### 4.3.3 RKNN C デモの実行 {#433-run-rknn-c-demo}

<!-- source: EN PDF p21; unit 211 -->

RKNN C デモを実行するには、まず C/C++ ソース コードを実行可能ファイルにコンパイルする必要があります。その後、実行可能ファイル、モデル ファイル、入力イメージ、およびその他の関連ファイルを開発ボードにプッシュします。最後に、開発ボード上で実行可能ファイルを実行します。

<!-- source: EN PDF p21; unit 212 -->

異なるボードシステムには、異なる実行プロセスがあります。 ここでは、AndroidシステムのRK3588プラットフォームと、RKNN Cデモを実行しているプロセスを簡略的に導入するためのLinuxシステムのRK356xプラットフォームを取ります。

<!-- source: EN PDF p22; unit 213 -->

##### 4.3.3.1 コンパイル {#4331-compilation}

<!-- source: EN PDF p22; unit 214 -->

ボードは Android システムで実行されています

<!-- source: EN PDF p22; unit 215 -->

たとえば、Androidシステム(arm64-v8aアーキテクチャ)でRK3588プラットフォームをコンパイルするには、'rknn_model_zoo'ディレクトリに'build-android.sh'スクリプトを使用する必要があります。 'build-android.sh'スクリプトを実行する前に、ローカルNDKコンパイラパスとして、コンパイラ「ANDROID_NDK_PATH」へのパスを指定する必要があります。 'build-android.sh'スクリプトを追加するには、次のコマンドが必要です。

<!-- source: EN PDF p22; unit 216 -->

```text
# Add the following line to the beginning of the 'build-android.sh' script
ANDROID_NDK_PATH=Projects/android-ndk-r19c
```

<!-- source: EN PDF p22; unit 217 -->

それから、'rknn_model_zoo' ディレクトリで、'build-android.sh' スクリプトを実行し、次のコマンドを参照します。

<!-- source: EN PDF p22; unit 218 -->

```text
# Switch to the rknn_model_zoo directory
cd Projects/rknn_model_zoo

# Run the build-android.sh script
# Usage: ./build-android.sh -t <target> -a <arch> -d <build_demo_name> [-b <build_type>] [-m]
# -t : target (rk356x/rk3588) # Platform type
# -a : arch (arm64-v8a/armeabi-v7a) # Edge device system architecture
# -d : demo name # Corresponding to the name of the subfolders under the examples directory, such as yolov5, MobileNet
# -b : build_type (Debug/Release)
# -m : enable address sanitizer, build_type needs to be set to Debug
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5
```

<!-- source: EN PDF p22; unit 219 -->

ボードは Linux システム上で実行されています

<!-- source: EN PDF p22; unit 220 -->

Linux システム (aarch64 アーキテクチャ) で RK356x のプラットフォームを例にすると、コンパイル用の 'rknn_model_zoo' ディレクトリに 'build-linux.sh' スクリプトを使用する必要があります。 'build-linux.sh' スクリプトを実行する前に、コンパイラへのパスを指定する必要があります。'GCC_COMPILER,' はローカル GCC コンパイラパスとして指定します。 'build-linux.sh' スクリプトでは、次のコマンドを追加します。

<!-- source: EN PDF p22; unit 221 -->

```text
# Add the following line to the beginning of the 'build-linux.sh' script
GCC_COMPILER=Projects/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu
```

<!-- source: EN PDF p22; unit 222 -->

それから、'rknn_model_zoo' ディレクトリで、'build-linux.sh' スクリプトを実行し、次のコマンドを参照します。

<!-- source: EN PDF p22; unit 223 -->

```text
# Switch to the rknn_model_zoo directory
cd Projects/rknn_model_zoo

# Run the build-linux.sh script
# Usage: ./build-linux.sh -t <target> -a <arch> -d <build_demo_name> [-b <build_type>] [-m]
# -t : target (rk356x/rk3588) # Platform type, rk3568/rk3566 are both unified as rk356x
# -a : arch (aarch64/armhf) # Edge device system architecture
# -d : demo name # Corresponding to the name of the subfolders under the examples directory, such as yolov5, MobileNet
# -b : build_type(Debug/Release)
# -m : enable address sanitizer, build_type needs to be set to Debug
./build-linux.sh -t rk356x -a aarch64 -d yolov5
```

<!-- source: EN PDF p23; unit 224 -->

##### 4.3.3.2 ファイルをボードにプッシュする {#4332-push-files-to-the-board}

<!-- source: EN PDF p23; unit 225 -->

コンパイル後、'install' フォルダは 'rknn_model_zoo' ディレクトリで生成されます。コンパイルされた実行ファイルと入力画像などの関連ファイルが含まれています。ディレクトリ構造は次のとおりです。

<!-- source: EN PDF p23; unit 226 -->

```text
install
├── rk356x_linux_aarch64 # rk356x platform
└── rk3588_android_arm64-v8a # rk3588 platform
 └── rknn_yolov5_demo
   ├── lib # Dependency library
   ├── model # Store models, test images and other files
   └── rknn_yolov5_demo # Executable file
```

<!-- source: EN PDF p23; unit 227 -->

ファイルをボードにプッシュするには、ボード システムのタイプに応じて異なるプロセスが必要になります。

<!-- source: EN PDF p23; unit 228 -->

ボードは Android システムで実行されています

<!-- source: EN PDF p23; unit 229 -->

RK3588プラットフォーム上のAndroidシステムの場合:

<!-- source: EN PDF p23; unit 230 -->

```text
# Switch to the rknn_model_zoo directory
cd Projects/rknn_model_zoo

# Switch to root user permissions
adb root

# Push the entire rknn_yolov5_demo folder to the board
# Note: The rknn_yolov5_demo folder contains an executable file with the same name, rknn_yolov5_demo
# Note: When using different models and platforms, it is recommended to find the corresponding path directly under the 'install' directory
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo/ /data/
```

<!-- source: EN PDF p23; unit 231 -->

ボードは Linux システム上で実行されています

<!-- source: EN PDF p23; unit 232 -->

RK356xプラットフォームのLinuxシステムの場合:

<!-- source: EN PDF p23; unit 233 -->

```text
# Switch to the rknn_model_zoo directory
cd Projects/rknn_model_zoo

# Push the entire rknn_yolov5_demo folder to the board
# Note: The rknn_yolov5_demo folder contains an executable file with the same name, rknn_yolov5_demo
# Note: When using different models and platforms, it is recommended to find the corresponding path directly under the 'install' directory
adb push install/rk356x_linux_aarch64/rknn_yolov5_demo /data/
```

<!-- source: EN PDF p23; unit 234 -->

##### 4.3.3.3 開発ボードでのデモの実行 {#4333-run-the-demo-on-development-board}

<!-- source: EN PDF p23; unit 235 -->

次のコマンドを実行して、開発ボード上で実行可能ファイルを実行します。

<!-- source: EN PDF p24; unit 236 -->

```text
# Switch to the board
adb shell

# Switch to the rknn_yolov5_demo directory
cd /data/rknn_yolov5_demo/

# Set the library dependency environment
export LD_LIBRARY_PATH=./lib

# Run the executable file
# Usage: ./rknn_yolov5_demo <model_path> <input_path>
./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg
```

<!-- source: EN PDF p24; unit 237 -->

##### 4.3.3.4 結果の表示 {#4334-view-results}

<!-- source: EN PDF p24; unit 238 -->

デフォルトでは、出力イメージは、rknn_yolov5_demo/out.png パスで保存されます。adb ツールを使用して、ボードからローカルマシンに引き出すことができます。ローカルコンピューターターミナルで、次のコマンドを実行します。

<!-- source: EN PDF p24; unit 239 -->

```text
# Pull to the local current directory
adb pull /data/rknn_yolov5_demo/out.png .
```

<!-- source: EN PDF p24; unit 240 -->

出力イメージは次のとおりです。

<!-- source: EN PDF p25; unit 241 -->

![英語のソースからの技術図, ページ 25](/docs/rockchip-rknn-sdk-quick-start/assets/en-p025-figure-01.webp)

<!-- source: EN PDF p25; unit 242 -->

図 4-2 RKNN C デモの出力イメージ

<!-- source: EN PDF p25; unit 243 -->

## 5 Docker で RKNN Python デモを実行する (オプション) {#5-run-rknn-python-demo-in-docker-optional}

<!-- source: EN PDF p25; unit 244 -->

Docker 環境で RKNN Python デモを実行する必要がある場合は、この章の内容を参照して開発環境を準備してください。

<!-- source: EN PDF p25; unit 245 -->

ここでは、RKNN-Toolkit2 環境を含む Docker イメージを提供するため、ユーザーは環境のインストールの問題を気にせずに RKNN Python デモを直接実行できることに注意してください。ただし、この Docker イメージにはクリーンな RKNN-Toolkit2 環境のみが含まれており、RKNN Python デモを実行するために特別に設計されています。

<!-- source: EN PDF p25; unit 246 -->

この章は 3 つの部分に分かれています。

<!-- source: EN PDF p25; unit 247 -->

Dockerをインストールする

<!-- source: EN PDF p25; unit 248 -->

RKNN-Toolkit2 環境を Docker にインストールする

<!-- source: EN PDF p25; unit 249 -->

RKNN Python デモを実行する方法

<!-- source: EN PDF p26; unit 250 -->

### 5.1 Dockerのインストール {#51-install-docker}

<!-- source: EN PDF p26; unit 251 -->

Docker がすでにインストールされている場合は、この手順をスキップできます。インストールされていない場合は、公式ドキュメントに従ってインストールしてください。

<!-- source: EN PDF p26; unit 252 -->

Docker インストールの公式ドキュメントのリンク: [https://docs.docker.com/install/linux/docker-ce/ubuntu/](https://docs.docker.com/install/linux/docker-ce/ubuntu/)]

<!-- source: EN PDF p26; unit 253 -->

注: ユーザーを「docker」グループに追加する必要があります。

<!-- source: EN PDF p26; unit 254 -->

```text
# Create the docker group
sudo groupadd docker

# Add the current user to the docker group
sudo usermod -aG docker $USER

# Update to activate the docker group
newgrp docker

# Verify that docker commands can be executed without sudo
docker run hello-world
```

<!-- source: EN PDF p26; unit 255 -->

インストールが成功した場合の参照出力は次のとおりです。

<!-- source: EN PDF p26; unit 256 -->

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
```

<!-- source: EN PDF p26; unit 257 -->

### 5.2 Docker への RKNN-Toolkit2 環境のインストール {#52-install-the-rknn-toolkit2-environment-in-docker}

<!-- source: EN PDF p26; unit 258 -->

#### 5.2.1 RKNN-Toolkit2 イメージの準備 {#521-prepare-the-rknn-toolkit2-image}

<!-- source: EN PDF p26; unit 259 -->

このセクションでは、RKNN-Toolkit2 イメージ環境を作成する 2 つの方法を紹介します。どちらかの方法を選択できます。

<!-- source: EN PDF p26; unit 260 -->

1 円 Dockerfile を使って RKNN Toolkit2 イメージを作成する

<!-- source: EN PDF p26; unit 261 -->

RKNN-Toolkit2プロジェクトでは、Docker/docker_fileフォルダはRKNN- Toolkit2開発環境を構築するDockerfileを提供します。 以下に示すように、ユーザーは「docker build」コマンドを使用してイメージを作成できます。

<!-- source: EN PDF p26; unit 262 -->

```text
# Note: Replace 'xx' and 'x.x.x' with the actual version numbers
cd Projects/rknn-toolkit2/rknn-toolkit2/docker/docker_file/ubuntu_xx_xx_cpxx

docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

<!-- source: EN PDF p26; unit 263 -->

. . あらかじめパッケージされた Docker イメージファイルをロードして RKNN Toolkit2 イメージを作成

<!-- source: EN PDF p26; unit 264 -->

RKNN-Toolkit2プロジェクトファイルを次のリンクから対応するバージョンにダウンロードします。 ファイルを抽出した後、Docker/docker_imageフォルダは、すべての開発環境でパッケージされたDockerイメージを提供します。

<!-- source: EN PDF p27; unit 265 -->

クラウドドライブからのダウンロードリンク: [https://console.zbox.filez.com/l/I00fc3](https://console.zbox.filez.com/l/I00fc3) (抽出コード: rknn)]

<!-- source: EN PDF p27; unit 266 -->

次のコマンドを実行して、イメージ ファイルの対応する Python バージョンをロードします。

<!-- source: EN PDF p27; unit 267 -->

```text
# Note: Replace 'x.x.x' with the actual version number of RKNN-Toolkit2, and 'cpxx' with the Python version

docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

<!-- source: EN PDF p27; unit 268 -->

#### 5.2.2 画像情報のクエリ {#522-query-image-information}

<!-- source: EN PDF p27; unit 269 -->

イメージの作成またはロードが正常に完了したら、次のコマンドを使用して Docker イメージ情報を表示できます。

<!-- source: EN PDF p27; unit 270 -->

```text
docker images
```

<!-- source: EN PDF p27; unit 271 -->

対応するRKNN-Toolkit2の画像情報は以下のように表示されます。

<!-- source: EN PDF p27; unit 272 -->

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

<!-- source: EN PDF p27; unit 273 -->

### 5.3 RKNN Python デモを実行する方法 {#53-how-to-run-rknn-python-demo}

<!-- source: EN PDF p27; unit 274 -->

注意: ボードにRKNPU2環境がインストールされていることを確認してください。 そうでない場合は、インストール手順については、第3.4章のコンテンツを参照してください。

<!-- source: EN PDF p27; unit 276 -->

ファイルをマッピングしてコンテナを実行する

<!-- source: EN PDF p27; unit 277 -->

RKNN Model Zoo プロジェクトをローカルにダウンロードするには、第 3.1 章を参照してください。次に、それをコンテナーにマップし、「docker run」コマンドを使用してコンテナーを実行します。実行後、コンテナの bash 環境に切り替わります。次のコマンドを参照してください。

<!-- source: EN PDF p27; unit 278 -->

```text
# Use the docker run command to create and run the RKNN Toolkit2 container
# Map local files into the container by attaching the -v <host src folder>:<image dst folder> parameter
docker run -t -i --privileged \
  -v /dev/bus/usb:/dev/bus/usb \
  -v /Projects/rknn_model_zoo:/rknn_model_zoo \
  rknn-toolkit2:x.x.x-cpxx \
  /bin/bash
```

<!-- source: EN PDF p27; unit 279 -->

モデルの準備

<!-- source: EN PDF p27; unit 280 -->

rknn_model_zoo/examples/yolov5/modelディレクトリに切り替え、download_model.shスクリプトを実行します。このスクリプトは、利用可能なYOLOv5 ONNXモデルをダウンロードして、現在のモデルディレクトリに格納します。次のコマンドを参照してください。

<!-- source: EN PDF p27; unit 281 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/model directory
cd rknn_model_zoo/examples/yolov5/model

# Run the download_model.sh script to download the yolov5 onnx model
./download_model.sh

# For example, the downloaded onnx model will be stored at model/yolov5s_relu.onnx
```

<!-- source: EN PDF p28; unit 282 -->

モデル変換

<!-- source: EN PDF p28; unit 283 -->

rknn_model_zoo/examples/yolov5/python ディレクトリに切り替えて、convert.py スクリプトを実行します。このスクリプトは元の ONNX モデルを RKNN モデルに変換します。次のコマンドを参照してください。

<!-- source: EN PDF p28; unit 284 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd Projects/rknn_model_zoo/examples/yolov5/python

# Run the convert.py script to convert the original ONNX model to RKNN format
# Usage: python convert.py model_path [rk3566|rk3588|rk3562] [i8/fp] [output_path]

python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
```

<!-- source: EN PDF p28; unit 285 -->

RKNN Python デモを実行する

<!-- source: EN PDF p28; unit 286 -->

rknn_model_zoo/examples/yolov5/python ディレクトリに切り替え、yolov5.py スクリプトを実行し、オンボードのデバッグを使用して開発ボード上でYOLOv5モデルを実行できます。次のコマンドを参照してください。

<!-- source: EN PDF p28; unit 287 -->

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd rknn_model_zoo/examples/yolov5/python

# Run the yolov5.py script to run the yolov5 model on the board
# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform}
# Note: Here, we use rk3588 as an example platform. If using a different board, modify the platform type in the command accordingly.
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588
```

<!-- source: EN PDF p28; unit 288 -->

スクリプトが正常に実行されると、出力情報は次のようになります。このコンテキストでは、「クラス」フィールドは予測されたカテゴリを表し、「スコア」は信頼スコア、「(xmin, ymin)」は検出ボックスの左上隅の座標、「(xmax, ymax)」は検出ボックスの右下隅の座標です。

<!-- source: EN PDF p28; unit 289 -->

```text
# class @ （xmin, ymin, xmax, ymax）score
person @ (209 244 286 506) 0.884
person @ (478 238 559 526) 0.868
person @ (110 238 230 534) 0.825
bus @ (94 129 553 468) 0.705
person @ (79 354 122 516) 0.339
```

<!-- source: EN PDF p28; unit 290 -->

## 6 よくある質問 {#6-frequently-asked-questions}

<!-- source: EN PDF p28; unit 291 -->

### 6.1 コマンド「adb devices」でデバイスが表示されない {#61-command-adb-devices-does-not-show-the-device}

<!-- source: EN PDF p28; unit 292 -->

この問題を解決するには、次の方法を試すことができます。

<!-- source: EN PDF p28; unit 293 -->

1\。接続が正しいかどうかを確認し、データ ケーブルを再接続するか、コンピュータの別の USB ポートを使用してみるか、データ ケーブルを交換してください。

<!-- source: EN PDF p28; unit 294 -->

2\。 USB を使用して開発ボードに接続する場合は、ローカル コンピューターと Docker コンテナーで同時に実行できる adb サーバー サービスが 1 つだけであることを確認してください。たとえば、Docker コンテナ内の開発ボードに接続する必要がある場合は、コンピュータのターミナルでコマンド adb kill-server を実行して、ローカル コンピュータ上の adb サーバー サービスを終了します。

<!-- source: EN PDF p29; unit 295 -->

3\。次のエラーが発生した場合は、adb がインストールされていないことを示しています。 adbをインストールするには、インストールコマンドsudo apt install adbを実行する必要があります。

<!-- source: EN PDF p29; unit 296 -->

```text
command 'adb' not found, but can be installed with:
sudo apt install adb
```

<!-- source: EN PDF p29; unit 297 -->

### 6.2 手動で rknn_server サービスを始めて下さい {#62-manually-start-the-rknn_server-service}

<!-- source: EN PDF p29; unit 298 -->

RKNN-Toolkit2 のオンボードデバッグ機能は、RKNPU2 環境がインストールされているボードが必要です。 rknn_server サービスは実行されます。

<!-- source: EN PDF p29; unit 299 -->

ただし、一部の開発ボードでは、電源投入または再起動後にデフォルトで rknn_server サービスが開始されない場合があります。これにより、「E init_runtime: RKNN Python Demo の実行中に接続されたデバイスの rknn_server が異常です」などのエラーが発生する可能性があります。このような場合は、ボードに切り替えて、rknn_server サービスを手動で開始する必要があります。 rknn_serverサービスの起動方法については、「3.4.2 RKNPU2環境がインストールされているか確認する」を参照してください。

<!-- source: EN PDF p29; unit 300 -->

## 7 参考資料 {#7-reference-documentation}

<!-- source: EN PDF p29; unit 301 -->

RKNN-Toolkit2とRKNPU2の詳細な使用方法とインターフェイスの指示については、「Rockchip_RKNPU_User_Guide_RKNN_SDK_EN.pdf」マニュアルを参照してください。

{% endraw %}
