---
title: RV1103/RV1106 RKNNのクイックスタート3:ホスト環境とミニランタイム
description: 'RV1103/RV1106 RKNN クイックスタート 3: ホスト環境とミニランタイム ・ RKNN2 V2.5.0'
excerpt: RV1103/RV1106 RKNNのクイックスタート3:ホスト環境とミニランタイム
translation_key: rknn-v250-rv1106-host-runtime
slug: rknn-v250-rv1106-host-runtime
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

**RV1103/RV1106 RKNNのクイックスタート3:ホスト環境とミニランタイム**

[RV1103/RV1106 RKNN クイックスタート 4:YOLOv5変換、Python、C 展開](/ja/articles/rknn-v250-rv1106-yolov5/)

[RV1103/RV1106 RKNN クイックスタート 5: Docker, 初回実行の問題と参照](/ja/articles/rknn-v250-rv1106-docker-faq/)

{% raw %}

## 3. . ホスト・ボード環境設定 {#3-host-and-board-environment-setup}

この章では、RKNN-Toolkit2、RKNPU2、および最初の実行に必要なコンパイルツールを用意します。 コンピュータの直接インストールを使用するメインフロー。 Docker を使う場合は、第5章を参照してください。

### 3.1 RKNN-Toolkit2をインストール {#31-install-rknn-toolkit2}

#### 3.1.1 Python環境をインストール {#311-install-the-python-environment}

python 3.8(推奨)がシステムにインストールされていない場合、または複数のPython環境が存在する場合は、Miniforgeを使用して独立したPython 3.8環境を作成することをお勧めします。

ステップ1:Miniforgeをインストールする

まず、Miniforgeがインストールされているかどうかを確認します。 インストールされている方は、この手順を飛ばしてください。

```text
conda -V
# Reference output: conda 23.3.1, indicating that the Miniforge conda version is 23.3.1
# If 'conda: command not found' is displayed, Miniforge is not installed
```

Miniforgeがインストールされていない場合は、インストーラをダウンロードしてください。

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

次に、次を実行します。

```text
chmod +x Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

ステップ2: Python環境を作成する

最小限のベース環境を入力してください。

```text
source ~/miniforge3/bin/activate
# Upon successful activation, the command prompt changes to:
# (base) xxx@xxx:~$
```

ツールキット2 という名前の Python 3.8 環境を作成します。

```text
conda create -n toolkit2 python=3.8
```

ツールキット2 環境を活性化:

```text
conda activate toolkit2
# Upon successful activation, the command prompt changes to:
# (toolkit2) xxx@xxx:~$
```

Note: 続いているPython関連のコマンドは、ツールkit2環境で実行されると仮定します。

#### 3.1.2 RKNN-Toolkit2をインストール {#312-install-rknn-toolkit2}

ツールキット2環境をアクティブにした後、PipソースまたはローカルホイールパッケージからRKNN-Toolkit2をインストールすることができます。

方法1: ピップソースからインストールする

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, upgrade it using:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

方法2:ローカルホイールパッケージからインストールする

```text
# Switch to the rknn-toolkit2 directory
cd Projects/rknn-toolkit2/rknn-toolkit2

# Select the requirements file according to the Python version and processor architecture
# cpxx is the Python version number
pip install -r packages/x86_64/requirements_cpxx.txt
# pip install -r packages/arm64/arm64_requirements_cpxx.txt

# Install RKNN-Toolkit2
# x.x.x is the RKNN-Toolkit2 version number, and cpxx is the Python version number
pip install packages/x86_64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
# pip install packages/arm64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_aarch64.manylinux2014_aarch64.whl
```

### 3.2 Toolkitインストールをチェックする {#32-check-the-toolkit-installation}

ツールキット2 環境をアクティブにし、Python インタラクティブモードを入力します。

```text
python
```

次に、RKNNクラスをインポートします。

```text
from rknn.api import RKNN
```

インポート中にエラーが報告されていない場合は、RKNN-Toolkit2インストールチェックが渡されました。

インストールが失敗した場合は、RKNN2_SDK_Development_GuideのRKNN-Toolkit2インストールとトラブルシューティングセクションを参照してください。

### 3.3 ボードサイドのRKNPU2環境をインストールまたは確認する {#33-install-or-check-the-board-side-rknpu2-environment}

便宜上、このドキュメントの残りの部分では、開発ボードを指すために「ボード」を使用します。

RKNN-Toolkit2のオンボードデバッグ機能は、RKNPU2環境をボードにインストールし、実行するrknn_serverが必要です。

| コンポーネント | 説明 |
| --- | --- |
| RKNN サーバー (rknn_server) | 開発ボード上で実行される背景プロキシサービス。 USB を介してコンピュータによって送信されたデータを処理し、基板側のミニランタイムを呼び起こすと、侵入を防止 |
| RKNPU2ミニランタイム(librknnmrt.so) | システムにRKNNモデルを読み込んで、NPUを呼び出して、推論を実行します |

#### 3.3.1 RKNPU2ドライババージョンをチェックする {#331-check-the-rknpu2-driver-version}

ボード上で以下のコマンドを実行して、RKNPU2ドライババージョンをクエリします。

```text
dmesg | grep -i rknpu
```

以下図のように、この例のRKNPU2ドライババージョンは0.8.5です。

![英語版のソースコード・PDF 16](/assets/images/rknn-v250/rv1106/en/p016-figure-01.webp)

*英語のソース図・PDF 16*

図3-1 RKNPU2ドライババージョン情報

オフィシャルRockchip開発ボードファームウェアには、RKNPU2ドライバが含まれています。 上記コマンドがNPUドライババージョンを照会できない場合は、NPUドライバなしでサードパーティのファームウェアが使用している場合があります。 ファームウェアソースコードが利用可能な場合は、カーネルの設定でCONFIG_ROCKCHIP_RKNPUをyに設定し、カーネルドライバを再構築し、フラッシュします。

推奨: RKNPU2ドライババージョン >= 0.9.2。

#### 3.3.2 RKNPU2ミニランタイムとサーバーをチェック {#332-check-rknpu2-mini-runtime-and-server}

RKNN Server または Mini Runtime ライブラリがボードにインストールされていない場合、またはバージョンが矛盾している場合は、RKNPU2 環境を再インストールします。

注:

1. 動的入力寸法の RKNN モデルが使用される場合は、RKNN Server と Mini Runtime ライブラリバージョンは >= 1.5.0 でなければなりません。

2. rknn_server、ミニランタイムライブラリ、RKNN-Toolkit2のバージョンは一貫性のあるはずです。 コンポーネントを同じ最新リリースからインストールすることをお勧めします。

ステップ1: rknn_serverが起動できるかどうかを確認します

```text
# Switch to the board
adb shell

# Start rknn_server
restart_rknn.sh
```

以下のように出力すると、rknn_serverが正常に起動しました。

```text
start rknn server, version: x.x.x
```

ステップ2:サーバーとミニランタイムバージョンをチェックする

```text
# Query the rknn_server version
strings /oem/usr/bin/rknn_server | grep -i "rknn_server version"

# Query the librknnmrt.so version
strings /oem/usr/lib/librknnmrt.so | grep -i "librknnmrt version"
```

参照の出力:

```text
rknn_server version: x.x.x
librknnmrt version: x.x.x
```

#### 3.3.3 RKNPU2環境のインストールまたは更新 {#333-install-or-update-the-rknpu2-environment}

バージョン一貫性のあるRKNPU2環境が既にインストールされている場合は、このセクションをスキップします。

rknpu2ディレクトリに切り替えて、ADBを使用して、対応するrknn_serverとlibrknnmrt.soをボードに押し込み、その後rknn_serverを起動します。

```text
# Switch to the rknpu2 directory
cd Projects/rknn-toolkit2/rknpu2

# Push rknn_server to the board
adb push runtime/Linux/rknn_server/armhf-uclibc/usr/bin/* /oem/usr/bin

# Push librknnmrt.so
adb push runtime/Linux/librknn_api/armhf-uclibc/librknnmrt.so /oem/usr/lib

# Switch to the board
adb shell

# Grant executable permissions
chmod +x /oem/usr/bin/rknn_server
chmod +x /oem/usr/bin/start_rknn.sh
chmod +x /oem/usr/bin/restart_rknn.sh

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

#### 3.4.2 コンパイル者をインストールする {#342-install-the-compiler}

##### 3.4.2.1 開発ボードシステムアーキテクチャの確認 {#3421-confirm-the-development-board-system-architecture}

コンピュータ上で次のコマンドを実行します。

```text
adb shell uname -a
```

参照出力は、以下に示す。armv7lは、アームフアーキテクチャに属するARMv7アーキテクチャを示します。 RKNN Cデモをコンパイルすると、後でこのアーキテクチャタイプが使用されます。

```text
Linux Rockchip 5.10.160 #1 Tue Oct 24 18:52:11 CST 2023 armv7l GNU/Linux
```

##### 3.4.2.2 GCC クロスコンパイル {#3422-install-the-gcc-cross-compiler}

GCCのダウンロードリンク:https://console.zbox.filez.com/l/c1cKaR(抽出コード:rknn)。

ダウンロード後、パッケージを抽出します。 GCCパッケージをProjectsディレクトリに抽出することをお勧めします。

```text
Projects
├── rknn-toolkit2
├── rknn_model_zoo
└── arm-rockchip831-linux-uclibcgnueabihf
```

以下の例で用いられるGCCコンパイラパスは以下のとおりです。

```text
Projects/arm-rockchip831-linux-uclibcgnueabihf/bin/arm-rockchip831-linux-uclibcgnueabihf
```

### 3.5ランタイム環境 事前チェック {#35-runtime-environment-pre-check}

モデル変換の前に、次のチェックを完了することをお勧めします。

| チェック項目 | コマンドまたは場所 | 期待される結果 |
| --- | --- | --- |
| ツールキット | セクション3.2で記述されているようにPythonを入力し、rknn.apiインポートRKNNから実行します | エラーなし |
| モデル 動物園 | プロジェクト/rknn_model_zoo/例/yolov5 | ディレクトリが存在する例 |
| ADB | adb デバイス | 開発ボードの状態はデバイスです |
| RKNPU2のドライバー | adb シェル "dmesg &#124; grep -i rknpu" | RKNPU2ドライバ情報は、queriedすることができます |
| RKNN サーバー | シェルのrestart_rknn.sh | rknn_serverはノーマル・スタート |
| 最小ランタイムバージョン | rknn_serverとlibrknnmrt.soのバージョンをクエリする | 版は一貫しています |
| メルマケ | 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: 作者: | 正しく表示されているバージョン情報 |
| GCC | プロジェクト/アームロックチップ831-linux-uclibcgnueabihf をチェック | クロスコンパイルディレクトリが存在します |

上記パスのチェックをした後、最初のモデルで続けてください。

{% endraw %}
