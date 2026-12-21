---
title: 'RKNN2 V2.5.0 クイックスタート 3: Toolkit、Android/Linux Runtime、コンパイラ'
description: 'RKNN2 V2.5.0 クイックスタート 3: ツールキット, Android/Linux のランタイムとコンパイラ · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 クイックスタート 3: Toolkit、Android/Linux Runtime、コンパイラ'
translation_key: rknn-v250-sdk-quickstart-environment
slug: rknn-v250-sdk-quickstart-environment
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

**RKNN2 V2.5.0 クイックスタート 3: Toolkit, Android/Linux Runtime and compilers**

[RKNN2 V2.5.0 クイックスタート 4: MobileNet 変換と展開](/ja/articles/rknn-v250-sdk-quickstart-mobilenet/)

[RKNN2 V2.5.0 クイックスタート 5:YOLOv5 検出と精度評価](/ja/articles/rknn-v250-sdk-quickstart-yolov5/)

[RKNN2 V2.5.0 クイックスタート 6: Docker, スタートアップの問題と参照](/ja/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

## 3. . ホスト・ボード環境準備 {#3-host-and-board-environment-preparation}

### 3.1 RKNN-Toolkit2をインストール {#31-install-rknn-toolkit2}

推奨コンダ+ピップ設置パスのみを素早く開始します。 Docker ベースのインストールについては、第 5 章を参照してください。

#### 3.1.1 Python環境をインストール {#311-install-the-python-environment}

Python 3.8(推奨バージョン)がシステムにインストールされていない場合、または複数のバージョンのPythonをインストールしている場合は、Miniforge Condaを使用して新しいPython 3.8環境を作成することをお勧めします。

ステップ1:Miniforgeコンダをインストールする

コンピューターのターミナル ウィンドウで次のコマンドを実行して、Miniforge Conda がインストールされているかどうかを確認します。すでにインストールされている場合は、この手順をスキップできます。

```text
conda -V
# Reference output: conda 23.3.1, indicating that the Miniforge Conda version is 23.3.1
# If it shows 'conda: command not found', it means Miniforge Conda is not installed.
```

Miniforge Condaがインストールされていない場合は、次のリンクからMiniforge Condaインストーラをダウンロードできます。 https://github.com/conda-forge/miniforge/releases/download/25.3.0-1/Miniforge3-25.3.0-1-Linux-x86_64.sh

次に、次のコマンドを使用して Miniforge Conda をインストールします。

```text
# Copy to the user directory
cp /path/to/Miniforge3-25.3.0-1-Linux-x86_64.sh ~

# Grant executable permissions
chmod 777 Miniforge3-25.3.0-1-Linux-x86_64.sh

# Run the installation script
bash Miniforge3-25.3.0-1-Linux-x86_64.sh
```

ステップ2: Python環境を作成する

Miniforge Condaをインストールした後、コンピューターのターミナルウィンドウで次のコマンドを実行してCondaベース環境に切り替えます。

```text
source ~/miniforge3/bin/activate # The installation directory of Miniforge
# Upon success, the command prompt will change to the following form:
# (base) xxx@xxx:~$
```

以下のコマンドを使用して、ツールキット2 という名前の Python 3.8 環境を作成します。

```text
conda create -n toolkit2 python=3.8
```

ツールキット2 環境を活性化します。 RKNN-Toolkit2は、この環境にインストールされます。

```text
conda activate toolkit2
# Upon success, the command prompt will change to the following form:
# (toolkit2) xxx@xxx:~$
```

Note: デフォルトでは、ツールkit2環境で以降のPythonコマンドを実行します。

#### 3.1.2 RKNN-Toolkit2をインストール {#312-install-rknn-toolkit2}

ツールキット2環境をアクティブにした後、ピップソースまたはローカルホイールパッケージを使用してRKNN-Toolkit2をインストールすることができます。

方法1: pipソースでインストールする

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

方法2:ローカルホイールパッケージでインストールする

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

### 3.2 Toolkitのインストールを確認します {#32-verify-the-toolkit-installation}

ツールキット2 環境を有効化し、実行します。

```text
python -c "from rknn.api import RKNN; print('RKNN-Toolkit2 import OK')"
```

出力が次の場合:

```text
RKNN-Toolkit2 import OK
```

基本的なツールキットのインポートチェックパス。

インストールが失敗した場合は、RKNN-Toolkit2環境のインストールの失敗を解決するための詳細なソリューションを提供するRKNN2 SDK開発ガイド文書のセクション5.4.2 "RKNN-Toolkit2インストールの問題"を参照してください。

### 3.3 RKNPU2環境をボードにインストールまたはチェックする {#33-install-or-check-the-rknpu2-environment-on-the-board}

ボード上でデモを実行する前に、NPUドライバ、rknn_serverサービス、およびランタイムライブラリが正しくインストールされていることを確認してください。

#### 3.3.1 NPU ドライバーのバージョンを確認します。 {#331-confirm-the-npu-driver-version}

ボード上で以下のコマンドを実行して、RKNPU2ドライババージョンをクエリすることができます。

```text
dmesg | grep -i rknpu
```

下記の図のように、現行のRKNPU2ドライババージョンは0.8.8となります。

![英語版のソースコード・PDF 16](/assets/images/rknn-v250/sdkquick/en/p016-figure-01.webp)

*英語のソース図・PDF 16*

図3-1 RKNPU2ドライババージョン情報

Rockchip開発ボードの公式ファームウェアは、RKNPU2ドライバをインストールします。 上記のコマンドがNPUドライババージョンを照会できない場合は、NPUドライバをインストールしていないサードパーティのファームウェアを使用している場合があります。 ファームウェアソースコードをお持ちの場合は、カーネルコンフィグのCONFIG_ROCKCHIP_RKNPUオプションの値を変更してNPUドライバを連携させたい場合は、カーネルドライバを再コンパイルし、フラッシュします。 RKNPU2ドライババージョン >= 0.9.8 が推奨されます。

#### 3.3.2 rknn_serverとランタイムライブラリをチェックする {#332-check-rknn_server-and-the-runtime-library}

RKNN-Toolkit2のオンボードデバッグ機能は、RKNPU2環境がインストールされているボードとrknn_serverサービスの実行が必要です。 ボードにrknn_serverとランタイムライブラリがインストールされていない場合、またはバージョンが矛盾している場合は、RKNPU2環境を再インストールする必要があります。

ほとんどの場合、開発ボードには、バージョン一貫性のあるRKNPU2環境がデフォルトで装備されています。 以下に示すコマンドで確認することができます。(RKNPU2環境がインストールされていない場合やバージョンが矛盾している場合は、RKNPU2環境をインストール/更新するために、セクション3.3.3の手順に従ってください。)

・・・ Androidシステム上で実行するボード**

RKNPU2環境がインストールされているかどうかを確認してください。 rknn_serverサービスを開始できる場合は、RKNPU2環境が既にボードにインストールされていることを意味します。

```text
# Switch to the board
adb shell

# Start rknn_server
su
setenforce 0
/vendor/bin/rknn_server &
```

下記の出力が表示された場合、RKNPU2 環境がインストールされていることを示すrknn_serverサービスが正常に開始されたことを意味する。

```text
start rknn server, version: x.x.x
```

バージョンが一貫性のあるかどうかを確認してください。

```text
# Query rknn_server version
strings /vendor/bin/rknn_server | grep -i "rknn_server version"

# Query librknnrt.so library version
# For 64-bit systems
strings /vendor/lib64/librknnrt.so | grep -i "librknnrt version"
# For 32-bit systems
strings /vendor/lib/librknnrt.so | grep -i "librknnrt version"
```

次の出力が表示された場合、rknn_serverバージョンがx.x.xで、librknnrt.soのバージョンはx.x.xです。

```text
rknn_server version: x.x.x
librknnrt version: x.x.x
```

2 . Linuxシステム上で実行するボード**

RKNPU2環境がインストールされているかどうかを確認してください。 rknn_serverサービスを開始できる場合は、RKNPU2環境が既にボードにインストールされていることを意味します。

```text
# Switch to the board
adb shell

# Start rknn_server
restart_rknn.sh
```

下記の出力が表示された場合、RKNPU2 環境がインストールされていることを示すrknn_serverサービスが正常に開始されたことを意味する。

```text
start rknn server, version: x.x.x
```

バージョンが一貫性のあるかどうかを確認してください。

```text
# Query rknn_server version
strings /usr/bin/rknn_server | grep -i "rknn_server version"

# Query librknnrt.so library version
strings /usr/lib/librknnrt.so | grep -i "librknnrt version"
```

次の出力が表示された場合、rknn_serverバージョンがx.x.xで、librknnrt.soのバージョンはx.x.xです。

```text
rknn_server version: x.x.x
librknnrt version: x.x.x
```

#### 3.3.3 RKNPU2環境のインストール/更新 {#333-installupdate-the-rknpu2-environment}

異なるボードシステムでは、異なるRKNPU2環境の設置が必要です。各システムのインストール方法をご紹介します。

Note: 既にバージョン一貫性のあるRKNPU2環境をインストールしている場合は、このセクションをスキップできます。

・・・ Androidシステム上で実行するボード**

rknpu2ディレクトリに切り替えて、対応するrknn_serverとlibrknnrt.soをボードに押し込むためにadbツールを使用して、rknn_serverを開始します。 次のコマンドを参照してください。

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

2 . Linuxシステム上で実行するボード**

rknpu2ディレクトリに切り替えて、対応するrknn_serverとlibrknnrt.soをボードに押し込むためにadbツールを使用して、rknn_serverを開始します。 次のコマンドを参照してください。

```text
# Switch to the rknpu2 directory
cd Projects/rknn-toolkit2/rknpu2

# Push rknn_server to the board
# Note: In 64-bit Linux systems, BOARD_ARCH corresponds to the aarch64 directory; in 32-bit systems, it corresponds to the armhf directory.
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

### 3.4 コンパイルツールをインストールする {#34-install-compilation-tools}

#### 3.4.1 CMakeをインストール {#341-install-cmake}

コンピューター端末で次のコマンドを実行します。

```text
# Update package list
sudo apt update

# Install cmake
sudo apt install cmake
```

#### 3.4.2 インストーラー {#342-install-compilers}

##### 3.4.2.1 開発ボードのシステムタイプとアーキテクチャの確認 {#3421-confirm-the-system-type-and-architecture-of-the-development-board}

利便性のために、この文書の残りの部分は「ボード」を使用して開発ボード側を参照します。

ステップ1:ボードのシステムタイプを確認します

コンピューター端末で次のコマンドを実行します。

```text
adb shell getprop ro.build.version.release
```

出力が数値 (Android システム バージョン) の場合、ボードが Android システム上で実行されていることを示します。

```text
12
```

それ以外の場合、ボードは Linux システム上で実行されます。

```text
/bin/sh: getprop: not_found
```

ステップ2:ボードのシステムアーキテクチャを確認します

ボードが Android システムで実行されている場合は、コンピューター上で次のコマンドを実行してシステム アーキテクチャをクエリできます。

```text
adb shell getprop ro.product.cpu.abi
```

このコマンドのリファレンス出力は、Arm64-v8a が ARM 64-bit アーキテクチャ、ABI バージョン 8. を示すものです。

```text
arm64-v8a
```

ボードが Linux システムで実行されている場合は、コンピューター上で次のコマンドを実行して、システム アーキテクチャをクエリできます。

```text
adb shell uname -a
```

このコマンドのリファレンス出力は、aarch64 が ARM 64 ビットアーキテクチャを示すものです。

```text
Linux Rockchip 5.10.160 #183 SMP Tue Oct 24 18:52:11 CST 2023 aarch64 GNU/Linux
```

##### 3.4.2.2 Androidシステム開発ボードにNDKをインストール {#3422-install-ndk-on-the-android-system-development-board}

スコープ: このセクションは、Androidシステムで開発ボードに適用される。 Linux のシステムでボードが実行されている場合は、このセクションをスキップしてください。

NDKダウンロードURL(r19c版をダウンロードすることをお勧めします):https://dl.google.com/android/repository/android-ndk-r19c-linux-x86_64.zip

ソフトウェアパッケージを抽出する

NDKソフトウェアパッケージをProjectsフォルダに抽出することをお勧めします。 所在地は、次のとおりです。

```text
Projects
├── rknn-toolkit2
├── rknn_model_zoo
└── android-ndk-r19c # This path will be used when compiling the RKNN C Demo
```

この時点で、NDKコンパイラへのパスはProjects/android-ndk-r19cです。

##### 3.4.2.3 Linuxシステム開発ボードにGCCクロスコンパイラをインストール {#3423-install-the-gcc-cross-compiler-on-the-linux-system-development-board}

スコープ: このセクションは、Linux システムで開発ボードに適用される。 Android のシステムでボードが実行されている場合は、このセクションをスキップしてください。

GCCのダウンロードURL

ボードは64ビットシステムです:https://developer.arm.com/-/cdn-downloads/permalink/legacy-linaro-gnu-toolchains/6.3-2017.05/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz

ボードは32ビットシステムです:https://developer.arm.com/-/cdn-downloads/permalink/legacy-linaro-gnu-toolchains/6.3-2017.05/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf.tar.xz

ソフトウェアパッケージを抽出する

GCCソフトウェアパッケージをProjectsフォルダに抽出することをお勧めします。 たとえば64ビットシステムでGCCパッケージを服用すると、次の場所になります。

```text
Projects
├── rknn-toolkit2
├── rknn_model_zoo
└── gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu # This path will be used when compiling the RKNN C Demo
```

この時点で、GCCコンパイラへのパスはProjects/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnuです。

### 3.5 環境 事前チェック {#35-environment-pre-check}

モデル変換を開始する前に、次のチェックを一度に完了することをお勧めします。

```text
# Toolkit
conda activate toolkit2
python -c "from rknn.api import RKNN; print('Toolkit OK')"

# Compilation tools
cmake --version

# Devices
adb devices
```

RKNN C デモを実行する必要があれば、ボードシステムに応じてコンパイラパスも確認します。

Androidシステム上で実行されるボード:NDKパス(例、プロジェクト/アンドロイド-ndk-r19c)を確認します。

Linux システム上で実行されるボード: GCC コンパイラパス (例、Projects/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu ) を確認します。

{% endraw %}
