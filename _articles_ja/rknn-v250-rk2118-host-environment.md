---
title: RK2118 NPUのクイックスタート、パート2:ホスト環境とツールキット2インストール
description: RK2118 NPUのクイックスタート、パート2:ホスト環境とツールキット2インストール•RKNN2 V2.5.0
excerpt: RK2118 NPUのクイックスタート、パート2:ホスト環境とツールキット2インストール
translation_key: rknn-v250-rk2118-host-environment
slug: rknn-v250-rk2118-host-environment
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RK2118
- RKNN
- ツールキット2
- RTスレッド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK_EVB1_RK2118G_V20(RK2118)およびそのマッチングRTスレッドSDKのプラットフォームリファレンス 対応するArmSoMボードが確認されていないため、これらの指示を別のSoCに直接転送しないでください。 検証済みBSPやLinuxカーネルを指定せず、ArmSoMのハードウェアテストは行いません。

出典:中国と英語のRKNN2 RK2118 QuickStart V2.5.0;元のセクション番号は保持されます。 中国語は、そのソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 PDF 形式のファイル名、URL、コメント、コマンドが再結合されます。 セクション 5.3 RT-Thread ダウンロードの 3.1 ポイント, しかし、ダウンロード手順は 3.3.1. Docker コマンドは /rt-thread をマウントします。その後のコマンドは相対パス rt-thread/ を使用します。コンテナの作業ディレクトリを確認してください。 未就業の不在が無事に書き込まれていない。 サンプルログ、45msおよび参照出力はArmSoMテストではなく、ソースに属します。 ピン留め/整数インストールコマンドはV2.5.0を保証するものではありません。実際のSDKを確認してください。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

<!-- rk2118-series:start -->

**RK2118のクイックスタート シリーズ・2/5**

[RK2118 NPU クイックスタート, パート 1: ハードウェア, 接続とシリアルコンソール](/ja/articles/rknn-v250-rk2118-hardware/)

**RK2118 NPUのクイックスタート、パート2:ホスト環境とツールキット2のインストール**

[RK2118 NPU クイックスタート, パート 3: RT-スレッドと DSP ファームウェア](/ja/articles/rknn-v250-rk2118-firmware/)

[RK2118 NPU クイックスタート, パート 4: モデル変換, USB 入力と推論結果](/ja/articles/rknn-v250-rk2118-model-demo/)

[RK2118 NPU クイックスタート, パート 5: Docker, FAQ と参照](/ja/articles/rknn-v250-rk2118-docker-faq/)

<!-- rk2118-series:end -->

{% raw %}

## 3. . 開発環境の整備 {#3-prepare-development-environment}

この章では、開発環境をコンピュータに直接インストールする方法を紹介します。以降のサンプルプログラムの実行処理についても、直接インストールを例にして説明します。 Docker 環境でサンプルプログラムを実行する必要がある場合は、第 5 章を参照して開発環境を準備してください。

この章は 3 つの部分に分かれています。

- RKNN 関連リポジトリのダウンロード

- RKNN-Toolkit2環境をコンピュータにインストールする

- RK2118 SDK を準備する

### 3.1 RKNN 関連リポジトリのダウンロード {#31-download-rknn-related-repositories}

RKNNリポジトリを格納する新しいディレクトリを作成することを推奨します。 例えば、「Projects」という名前のフォルダを作成し、そのディレクトリにRKNN-Toolkit2リポジトリを配置します。 以下を参照してください。

```text
# Create the 'Projects' folder
mkdir Projects

# Switch to this directory
cd Projects

# Download the RKNN-Toolkit2 repository
git clone https://github.com/airockchip/rknn-toolkit2.git --depth 1

# Notice:
# 1. Parameter --depth 1 means to clone only the latest commit
# 2. If the 'git clone' command fails, you can also download the compressed file directly from GitHub and unzip it locally in this directory.
```

全体的なディレクトリ構造:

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
```

### 3.2 RKNN-Toolkit2環境をコンピュータにインストールする {#32-install-the-rknn-toolkit2-environment-on-the-computer}

#### 3.2.1 Pythonのインストール {#321-install-python}

Python 3.8 環境がシステムにインストールされていない場合、または複数のバージョンのPythonをインストールしている場合は、Miniforgeを使用して新しいPython 3.8環境を作成することをお勧めします。

##### 3.2.1.1 miniforgeをインストール {#3211-install-miniforge}

コンピュータの端末ウィンドウで、以下のコマンドを実行して、miniforgeがインストールされているかどうかを確認します。 既にインストールされている場合は、この手順をスキップできます。

```text
conda -V
# Reference output: conda 24.3.0, indicating that Miniforge Conda version is 24.3.0
# If it shows 'conda: command not found', it means Miniforge Conda is not installed.
```

Miniforgeがインストールされていない場合は、次のリンクからMiniforgeインストーラをダウンロードできます。

```text
https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

次に、以下のコマンドでminiforgeをインストールします。

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

##### 3.2.1.2 最小限の Python 環境を作る {#3212-create-python-environment-using-miniforge}

コンピュータのターミナルウィンドウで、コンダベース環境に切り替えるには、次のコマンドを実行します。

```text
source /opt/miniforge3/bin/activate
# Upon successful activation, the command prompt will change to the following form:
# (base) xxx@xxx:~$
```

次のコマンドを使用して、「toolkit2」という名前の Python 3.8 環境を作成します。

```text
conda create -n toolkit2 python=3.8
```

「toolkit2」環境をアクティブ化します。続いて、この環境にRKNN-Toolkit2をインストールします。

```text
conda activate toolkit2
# (toolkit2) xxx@xxx:~$
```

#### 3.2.2 RKNN-Toolkit2のインストール {#322-install-rknn-toolkit2}

'toolkit2' 環境をアクティブにした後、 pip ソースまたはローカル ホイール パッケージを使用して RKNN-Toolkit2 をインストールできます。 - pip ソース経由でインストールします。

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

- ローカルホイールパッケージ経由でインストールする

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

#### 3.2.3 RKNN-Toolkit2環境が正常にインストールされているか確認する {#323-check-if-the-rknn-toolkit2-environment-is-installed-successfully}

次のコマンドを実行します。エラーが報告されない場合は、RKNN-Toolkit2 環境が正常にインストールされたことを示します。

```text
# Switch to Python interactive mode
python

# Import the RKNN class
from rknn.api import RKNN
```

インストールが失敗した場合は、RKNN2_SDK_Development_Guide_V2.5.0.pdfのドキュメントの「RKNN-Toolkit2インストールの問題」を参照してください。 RKNN-Toolkit2環境インストールの失敗を解決するための詳細なソリューションを提供します。

{% endraw %}
