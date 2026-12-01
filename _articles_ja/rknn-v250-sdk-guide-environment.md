---
title: RKNN2 SDK V2.5.0・環境・バージョン・ボード接続
description: RKNN2 SDK V2.5.0・環境・バージョン・ボード接続・完全開発ガイドシリーズ
excerpt: 環境・バージョン・ボード接続
translation_key: rknn-v250-sdk-guide-environment
slug: rknn-v250-sdk-guide-environment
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

RKNN2 SDK V2.5.0・2/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

**環境・バージョン・ボード接続**

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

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

## 1.2 版・開発環境 {#12-versions-and-development-environment}

RKNN-Toolkit2は、2つの異なるバージョンをサポートしており、もう1つはARM64のものです。 ARM64以外の同じインストール設定もまだサポートされていないドッカーです。 また、ARM64は、変換用のオンプレックスとピトルチフレームワークからモデルのみをサポートしています。 他のフレームワークからのモデルは、現時点でサポートしていません。

x86 と ARM64 のバージョンの違い:

| Deepleanring フレームワーク | x86 | ARM64 |
| --- | --- | --- |
| カフェ | ✔ | ✗ |
| TensorFlow | ✔ | ✗ |
| TFライト | ✔ | ✗ |
| ONNX | ✔ | ✔ |
| ダークネット | ✔ | ✗ |
| パイトーチ | ✔ | ✔ |

ツールの違い:

| 依存ツール | x86 | ARM64 |
| --- | --- | --- |
| adb | ✔ | ✗ |
| rknn_server | ✔ | ✗ |
| rknn ランタイム | ✔ | ✔ |

x86 または ARM64 を使用した場合の差:

主要な違いは、精度分析や推論などのデバッグ機能を使用しており、ARM64 Linux に ARM64 をインストールし、上記のこれらの機能を使用して、librknnrt.so が '/usr/lib64' にあることを確認する必要があります。 ARM64は、アdbをサポートしていないため、現在のボード上でのみ動作します。 しかし、x86 は rknn_server の更新と利用を要求し、必要に応じて、これらのデバッグ機能を使用して adb が利用でき、他のボードに接続できるようにします。

つまり、x86 と ARM64 は、精度解析や定量化に関しては性能差が大きいかもしれません。

※RK2118開発環境準備のため、<01_RKNN2_RK2118_QuickStart_V2.5.0> を参照してください。

### 1.2.1 RKNN-Toolkit2のインストール {#121-installing-rknn-toolkit2}

この章では、RKNN-Toolkit2 をインストールする 2 つの方法、Docker と Pip について説明します。ユーザーは好みに応じてどちらかの方法を選択できます。

#### 1.2.1.1 インストールバイアドッカー {#1211-installation-via-docker}

##### 1.2.1.1.1 Docker をインストール {#12111-install-docker}

Docker をインストールしたユーザーは、この手順をスキップできます。 Dockerをインストールしていない方は、インストールの公式マニュアルに従ってください。 公式のDockerの取付けの手動リンク:https://docs.docker.com/install/linux/docker-ce/ubuntu/.

注: ユーザーを docker グループに追加してください。

```text
# Create docker group
sudo groupadd docker
# Add the current user to the docker group
sudo usermod -aG docker $USER
# Update and activate the docker group
newgrp docker
# Verify that sudo is not needed to execute docker commands
docker run hello-world
```

機能する場合、結果は次のようになります。

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest
Hello from Docker!
```

##### 1.2.1.1.2 イメージの準備 {#12112-image-preparation}

RKNN-Toolkit2イメージ環境の準備方法と、どちらかのどちらかを選ぶことができる2つの方法を紹介します。

・・・ Dockerfile でイメージ環境を作成する**

RKNN-Toolkit2プロジェクトのDocker/docker_fileフォルダでは、RKNN- Toolkit2開発環境の構築のためのDockerfilesが提供されます。 ユーザーは、以下の通り、Dockerコマンドでイメージを作成します。

```text
# Note: xx and x.x.x below represent version numbers, please replace them with actual values
cd docker/docker_file/ubuntu_xx_xx_cpxx
docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

2 . 開発環境の全ての開発環境で Docker イメージを読み込みます**

RKNN-Toolkit2プロジェクトファイルの対応するバージョンをダウンロードします。 解凍後、Docker/docker_imageフォルダにあらかじめパッケージされたすべての開発環境でDockerイメージを入手してください。

ネットワークディスクのダウンロードリンク: https://console.zbox.filez.com/l/I00fc3.抽出コード: rknn

次のコマンドを実行して、Pythonバージョンに対応したイメージファイルを読み込みます。

```text
# Note: x.x.x represents the version number of RKNN-Toolkit2, and cpxx represents the Python version number
docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

##### 1.2.1.1.3 画像情報の取得 {#12113-querying-image-information}

イメージが正常に作成またはロードされたら、Docker イメージ情報を確認します。

```text
docker images
```

関連する RKNN-Toolkit2 イメージ情報が表示されます。

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

##### 1.2.1.1.4 イメージを実行 {#12114-running-the-image}

次のコマンドを実行して Docker イメージを実行すると、ユーザーはイメージの bash 環境に入ります。

```text
docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb rknn-toolkit2:x.x.x-cpxx /bin/bash
```

ユーザーは、「-v &lt;host src フォルダー&gt;:&lt;image dst フォルダー&gt;」パラメーターを追加することで、ドッカー環境に「例」フォルダコードをマッピングできます。

```text
docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb -v /your/rknn-toolkit2-x.x.x/examples:/examples rknn-
toolkit2:x.x.x-cpxx /bin/bash
```

##### 1.2.1.1.5 デモを実行 {#12115-running-the-demo}

```text
cd examples/onnx/yolov5
python test.py
```

スクリプトが正常に実行されると、結果は次のようになります。

```text
class score xmin, ymin, xmax, ymax
--------------------------------------------------
person 0.884 [ 208, 244, 286, 506]
person 0.868 [ 478, 236, 559, 528]
person 0.825 [ 110, 238, 230, 534]
person 0.339 [ 79, 353, 122, 516]
bus 0.705 [ 92, 128, 554, 467]
```

#### 1.2.1.2 インストールバイア ピップ {#1212-installation-via-pip}

##### 1.2.1.2.1 Python環境をインストール {#12121-install-python-environment}

Python 環境がすでにインストールされている場合、ユーザーはこの手順をスキップできます。

```text
sudo apt-get update
sudo apt-get install python3 python3-dev python3-pip
sudo apt-get install libxslt1-dev zlib1g zlib1g-dev libglib2.0-0 libsm6 libgl1-mesa-glx libprotobuf-dev gcc
```

RKNN-Toolkit2 をローカル環境 (非 Conda 仮想環境) にインストールしたい場合は、Python を正常にインストールした後、ステップ 2.1.2.4 に進んでください。

##### 1.2.1.2.2 コンダツールをインストール {#12122-install-conda-tool}

システムに複数のバージョンの Python がインストールされている場合は、Conda を使用して Python 環境を管理することをお勧めします。

Conda がインストールされているかどうかとバージョンを確認します。すでにインストールされている場合、ユーザーはこの手順をスキップできます。

```text
conda -V
# Prompt conda: command not found means conda is not installed.
# Successful installation will display the version such as: conda X.X.X
# X.X.X means version number, such as 23.9.0.
```

Conda インストール パッケージをダウンロードします。

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

Conda をインストールします。

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

ARM64バージョン:

Conda インストール パッケージをダウンロードします。

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-aarch64.sh
```

Conda をインストールします。

```text
chmod 777 Miniforge3-Linux-aarch64.sh
bash Miniforge3-Linux-aarch64.sh
```

##### 1.2.1.2.3 RKNN-Toolkit2コンダ環境を作成します。 {#12123-create-rknn-toolkit2-conda-environment}

Conda ベース環境に入ります。

```text
source ~/miniforge3/bin/activate # Miniforge install directory path
# (base) xxx@xxx-pc:~$
```

Python 3.8 バージョン (推奨バージョン) を使用して、「RKNN-Toolkit2」という名前の Conda 環境を作成します。

```text
conda create -n RKNN-Toolkit2 python=3.8
```

「RKNN-Toolkit2」Conda 環境に入ります。

```text
conda activate RKNN-Toolkit2
# (RKNN-Toolkit2) xxx@xxx-pc:~$
```

##### 1.2.1.2.4 RKNN-Toolkit2をインストール {#12124-install-rknn-toolkit2}

'RKNN-Toolkit2'Conda環境を有効にした後、Pipソースまたはローカルホイールパッケージを使用してRKNN-Toolkit2をインストールすることができます。 - ピップソースを介してインストールしてください

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

ローカルホイールパッケージ経由でインストールする

```text
# Please choose the appropriate requirements file based on the Python version and processor architecture:
# where cpxx is the Python version
pip install -r /rknn-toolkit2/packages/x86_64/requirements_cpxx.txt
# pip install -r /rknn-toolkit2/packages/arm64/arm64_requirements_cpxx.txt

# Install RKNN-Toolkit2
# Please choose the appropriate wheel package file based on the Python version and processor architecture:
# where x.x.x is the RKNN-Toolkit2 version number, cpxx is the Python version
pip install /rknn-toolkit2/packages/x86_64/rknn_toolkit2-x.x.x-cpxx-cpxx-
manylinux_2_17_x86_64.manylinux2014_x86_64.whl
# pip install /rknn-toolkit2/packages/arm64/rknn_toolkit2-x.x.x-cpxx-cpxx-
manylinux_2_17_aarch64.manylinux2014_aarch64.whl
```

以下のコマンドを実行してエラーが発生しなければ、インストールは成功です。

```text
$ python
>>> from rknn.api import RKNN
```

### 1.2.2 NPU装置環境のセットアップ {#122-npu-device-environment-setup}

#### 1.2.2.1 NPU ドライバのVERSION の報酬 {#1221-npu-driver-version-confirmation}

クエリコマンド:

```text
dmesg | grep -i rknpu
# or
cat /sys/kernel/debug/rknpu/version
# or
cat /sys/kernel/debug/rknpu/driver_version
# or
cat /proc/debug/rknpu/driver_version
```

クエリ結果:

```text
RKNPU driver: vX.X.X
```

X.X.X は、0.9.2 などのバージョン番号を意味します。

Rockchipのファームウェアは、RKNPUドライバがプリインストールされています。 上記のコマンドがNPUドライババージョンを照会できない場合は、サードパーティのファームウェアがRKNPUドライバをインストールしていない可能性があります。 カーネルの設定ファイルを開き、「CONFIG_ROCKCHIP_RKNPU=y」オプションで、カーネルのドライバーを再コンパイルし、フラッシュします。 RKNPU ドライバーバージョンが &gt;= 0.9.2 であることを推奨します。

#### 1.2.2.2 NPUのデバイス接続環境の適合 {#1222-npu-device-connection-environment-confirmation}

RKNN-Toolkit2のPC to Boardデバッグ機能には、開発側にRKNN Serverが必要です。これはデバイス上で実行されるバックグラウンド プロキシ サービスで、USB 経由でコンピュータから送信されたコマンドとデータを受信し、対応するインターフェイスを実行して、結果をコンピュータに返す役割を果たします。したがって、デバイスが RKNN サーバーを起動しているかどうかを確認する必要があります。

注: ARM64 は RKNN Server をデバッグに使用する必要はありません。 RKNN Toolkit2 用の ARM64 を使用した場合、このステップをスキップします。

開発ボード上で RKNN サーバー プロセスが実行されているかどうかを確認します。

```text
adb shell
ps | grep rknn_server
```

クエリ結果:

```text
702 root 1192 S grep rknn_server
```

RKNN サーバーのプロセス ID が照会された場合、それは RKNN サーバーが正常に起動したことを意味します。 RKNN サーバーのプロセス ID が照会されない場合は、次のコマンドを実行して RKNN サーバーを手動で起動し、照会します。

Android 上で RKNN サーバーを手動で起動します。

```text
su
setenforce 0
nohup /vendor/bin/rknn_server >/dev/null&
```

RK356X/RK3576/RK3588/RV1126B Linux システムからRKNNサーバーを手動で起動します。

```text
nohup /usr/bin/rknn_server >/dev/null&
```

RV1103/RV1103B/RV1106/RV1106B Linux システムからRKNNサーバーを手動で起動します。

```text
nohup /oem/usr/bin/rknn_server >/dev/null&
```

一般的に、Rockchip のファームウェアには、起動時に自動的に起動する RKNN サーバーが統合されています。自動起動がない場合、または手動起動に関連するファイルがない場合は、RKNN サーバーを手動でインストールまたは更新してください。

#### 1.2.2.3 RKNN のサーバーの設置および更新 {#1223-rknn-server-installation-and-update}

RKNN-Toolkit2のボード接続されたデバッグ機能は、RKNPU2環境をボードにインストールし、RKNN Serverサービスが開始される必要があります。 RKNPU2環境の2つの基本コンセプトは次のとおりです。

1. RKNN Server:開発ボード上で実行される背景プロキシサービス。 PCから送信されたデータをUSB経由で受信し、オンボードランタイムの対応するインターフェイスを実行し、PCに結果を返します。

2. RKNPU2ランタイムライブラリ

librknnrt.so: RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B板のためのランタイム ライブラリ。

librknnmrt.so: RV1103/RV1103B/RV1106/RV1106B板のためのランタイム ライブラリ。

RKNN Server がボードにインストールされていない場合、RKNN Server と Runtime ライブラリのバージョンが存在しないか、RKNN Server と Runtime ライブラリのバージョンが矛盾しているか、再インストールまたは更新する必要があります。

注:

1. 動的次元入力の RKNN モデルが使用される場合、RKNN サーバーと RKNPU2 のランタイム ライブラリは &gt;= 1.5.0 でなければなりません。

2. 2 GB よりも大きいモデルを使用する場合は、rknn_server バージョンは &gt;= 2.0.0b0 でなければなりません。

3. RV1103/RV1103B/RV1106/RV1106Bのような小さい記憶プラットホームでは、rknn_server版&gt;= 2.1.0を使用することを推薦します。

4. RKNN Server、RKNN-Toolkit2 のバージョンが一貫していることを確認してください。最新バージョンを全てインストールすることをお勧めします。

5. RK2118のRKNNサーバーは、RKNN- Toolkit2のボード接続されたデバッグ機能には使用されていません。 MCUと相互作用するDSPのためのサービスです。

6. ARM64バージョンはRKNNサーバーに依存しないため、起動または更新する必要はありません。 ただし、デバッグ機能は、オンボードのRKNPU2ランタイムライブラリに依存しているため、このライブラリがボードに存在するか確認し、最新バージョンに更新されます。

##### 1.2.2.3.1 RK356X/RK3576/RK3588/RV1126Bのプラットホーム {#12231-rk356xrk3576rk3588rv1126b-platform}

1. アンドロイドシステム

RKNN Server と librknnrt.so ライブラリのバージョンを確認してください。 バージョン番号が矛盾している場合、同じバージョンに更新してください。

```text
# Query the rknn_server version
strings /vendor/bin/rknn_server | grep -i "rknn_server version"
# Display the rknn_server version as X.X.X
# rknn_server version: X.X.X

# Query the librknnrt.so library version
# 64-bit system
strings /vendor/lib64/librknnrt.so | grep -i "librknnrt version"
# 32-bit system
strings /vendor/lib/librknnrt.so | grep -i "librknnrt version"
# Display the librknnrt library version as X.X.X
# librknnrt version: X.X.X
```

RKNN Server と librknnrt.so ライブラリを更新します。

```text
adb root
adb remount

# 64-bit system:
adb push runtime/Android/rknn_server/arm64/rknn_server /vendor/bin/
adb push runtime/Android/librknn_api/arm64-v8a/librknnrt.so /vendor/lib64

# 32-bit system:
adb push runtime/Android/rknn_server/arm/rknn_server /vendor/bin/
adb push runtime/Android/librknn_api/armeabi-v7a/librknnrt.so /vendor/lib

# Restart the RKNN Server:
adb shell
su
chmod +x /vendor/bin/rknn_server
nohup /vendor/bin/rknn_server >/dev/null&
sync
reboot
```

2. Linux システム

RKNN Server と librknnrt.so ライブラリのバージョンを確認してください。 不整合性がある場合、同じバージョンに更新してください。

```text
# Query the rknn_server version
strings /usr/bin/rknn_server | grep -i "rknn_server version"
# Display the rknn_server version as X.X.X
# rknn_server version: X.X.X

# Query the librknnrt.so library version
strings /usr/lib/librknnrt.so | grep -i "librknnrt version"
# Display the librknnrt library version as X.X.X
# librknnrt version: X.X.X
```

RKNN Server と librknnrt.so ライブラリを更新します。

64ビットシステム:

```text
adb push runtime/Linux/rknn_server/aarch64/usr/bin/* /usr/bin
adb push runtime/Linux/librknn_api/aarch64/librknnrt.so /usr/lib64
```

32ビットシステム:

```text
adb push runtime/Linux/rknn_server/armhf/usr/bin/* /usr/bin
adb push runtime/Linux/librknn_api/armhf/librknnrt.so /usr/lib
```

RKNN サーバーを再起動します。

```text
adb shell
chmod +x /usr/bin/rknn_server
nohup /usr/bin/rknn_server >/dev/null&
restart_rknn.sh
```

##### 1.2.2.3.2 RV1103/RV1103B/RV1106/RV1106Bのプラットホーム {#12232-rv1103rv1103brv1106rv1106b-platform}

RKNN Server と librknnmrt.so ライブラリのバージョンを確認してください。 不整合性がある場合、同じバージョンに更新してください。

```text
# Query the rknn_server version
strings /oem/usr/bin/rknn_server | grep -i "rknn_server version"
# Display the rknn_server version as X.X.X
# rknn_server version: X.X.X

# Query the librknnmrt.so library version
strings /oem/usr/lib/librknnmrt.so | grep -i "librknnmrt version"
# Display the librknnmrt library version as X.X.X
# librknnmrt version: X.X.X
```

RKNN Server と librknnmrt.so ライブラリを更新します。 RV1103 / RV1103B と RV1106 / RV1106B は同じ RKNN サーバーと librknnmrt.so ライブラリを使用します。

```text
adb push runtime/Linux/rknn_server/armhf-uclibc/usr/bin/* /oem/usr/bin
adb push runtime/Linux/librknn_api/armhf-uclibc/librknnmrt.so /oem/usr/lib

# Restart the RKNN Server:
adb shell
chmod +x /oem/usr/bin/rknn_server
nohup /oem/usr/bin/rknn_server >/dev/null&
restart_rknn.sh
```

#### 1.2.2.4 詳細を見る RKNN の SERVER LOGS {#1224-view-detailed-rknn-server-logs}

##### 1.2.2.4.1 アンドロイドシステム {#12241-android-system}

デバイス端末に入り、ログ レベルを設定します。

```text
adb shell
su
setenforce 0
setprop persist.vendor.rknn.server.log.level 5
```

現在の RKNN サーバー サービス プロセスを強制終了します。

```text
kill -9 `pgrep rknn_server`
```

RKNN サーバーが自動的に再起動しない場合、ユーザーは手動で起動して詳細なログを表示できます。

```text
nohup /vendor/bin/rknn_server >/dev/null&
logcat
```

##### 1.2.2.4.2 Linux システム {#12242-linux-system}

デバイス端末に入り、ログ レベルを設定します。

```text
adb shell
export RKNN_SERVER_LOGLEVEL=5
```

詳細なログを表示するには、RKNN サーバーを再起動します。

RK356X/RK3576/RK3588/RV1126Bのプラットホームのために、次のコマンドを実行して下さい:

```text
nohup /usr/bin/rknn_server >/dev/null&
```

RV1103/RV1103B/RV1106/RV1106Bのプラットホームのために、次のコマンドを実行して下さい:

```text
nohup /oem/usr/bin/rknn_server >/dev/null&
```

### 1.2.3 環境の検証 {#123-environment-verification}

環境設定後、以下の全てのコンポーネントが準備されていることを確認することをお勧めします。

・・・ RKNN-Toolkit2のインストールを確認する**

```text
# Enter Python interactive mode and import the RKNN class
python
>>> from rknn.api import RKNN
# No error means the installation succeeded
```

2 . デバイス接続を検証**

```text
# Query adb-connected devices on the PC
adb devices
# The connection is normal if device IDs are listed
```

注: Toolkit2 の ARM64 版は adb をサポートしていません。デバッグ機能は、ボード上でのみローカルで使用されます。そのため、この手順は検証する必要はありません。

3。 機内環境を検証**

NPU ドライバーバージョン、RKNN Server プロセスのステータス、および Runtime ライブラリが準備されているかどうかを確認します。 チェック、インストール、更新方法については、1.2.2 デバイス側 NPU 環境準備を参照してください。

4 . クエリコンポーネントバージョン**

トラブルシューティングを行うと、各コンポーネントのバージョン情報を以下のようにクエリできます。

```text
# Query the RKNN-Toolkit2 version
pip list | grep rknn-toolkit2

# Query the on-board rknn_server version (paths subject to 1.2.2)
strings /usr/bin/rknn_server | grep -i "rknn_server version"

# Query the on-board Runtime library version (RK356X / RK3576 / RK3588 / RV1126B platforms, path subject to 1.2.2)
strings /usr/lib64/librknnrt.so | grep -i "librknnrt version"

# Query the on-board Runtime library version (RV1103 / RV1103B / RV1106 / RV1106B platforms)
strings /oem/usr/lib/librknnmrt.so | grep -i "librknnmrt version"
```

注: RKNNモデルファイルは変換中に使用されるToolkit2バージョンを記録します。 異常なオンボードの実行をトラブルシューティングする際には、モデル変換バージョンとオンボードのランタイムライブラリバージョンを比較して、一貫性のあるかどうかを確認します。

{% endraw %}
