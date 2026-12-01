---
title: 'RKNN2 V2.5.0 クイックスタート 6: Docker、スタートアップの問題と参照'
description: 'RKNN2 V2.5.0 クイックスタート 6: Docker、起動の問題と参照 · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 クイックスタート 6: Docker、スタートアップの問題と参照'
translation_key: rknn-v250-sdk-quickstart-docker-faq
slug: rknn-v250-sdk-quickstart-docker-faq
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

[RKNN2 V2.5.0 クイックスタート 5:YOLOv5 検出と精度評価](/ja/articles/rknn-v250-sdk-quickstart-yolov5/)

**RKNN2 V2.5.0 クイックスタート 6: Docker, スタートアップの問題と参照**

{% raw %}

## 5. .. Docker で RKNN Python デモを実行 (オプション) {#5-run-rknn-python-demo-in-docker-optional}

Docker 環境で RKNN Python デモを実行する必要がある場合は、この章の内容を参照して開発環境を準備してください。

ここでは、RKNN-Toolkit2環境を含むDockerイメージを提供しており、環境インストールの問題を気にすることなく、RKNN Pythonデモを直接実行できます。 しかし、この Docker イメージには、クリーンな RKNN-Toolkit2 環境のみが搭載され、RKNN Python Demo を実行するための特別設計です。

### 5.1 Dockerのインストール {#51-install-docker}

Docker がすでにインストールされている場合は、この手順をスキップできます。インストールされていない場合は、公式ドキュメントに従ってインストールしてください。

ドッカーのインストール公式ドキュメントリンク:https://docs.docker.com/install/linux/docker- ce/ubuntu/

注: ユーザーを「docker」グループに追加する必要があります。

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

インストールが成功した場合の参照出力は次のとおりです。

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
```

### 5.2 RKNN-Toolkit2イメージを用意する {#52-prepare-the-rknn-toolkit2-image}

このセクションでは、RKNN-Toolkit2 イメージ環境を作成する 2 つの方法を紹介します。どちらかの方法を選択できます。

・・・ Dockerfile を使って RKNN-Toolkit2 イメージを作成する**

RKNN-Toolkit2プロジェクトでは、Docker/docker_fileフォルダはRKNN-Toolkit2開発環境を構築するDockerfileを提供します。 以下に示すように、Docker buildコマンドを使用してイメージを作成できます。

```text
# Note: Replace 'xx' and 'x.x.x' with the actual version numbers
cd Projects/rknn-toolkit2/rknn-toolkit2/docker/docker_file/ubuntu_xx_xx_cpxx
docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

2 . あらかじめパッケージされた Docker イメージファイルを読み込むことで RKNN-Toolkit2 イメージを作成**

RKNN-Toolkit2プロジェクトファイルを以下のリンクから対応するバージョンへダウンロードします。 ファイルを抽出した後、Docker/docker_imageフォルダは、すべての開発環境で、あらかじめパッケージされたDockerイメージを提供します。

Dockerイメージファイルクラウドドライブのダウンロードリンク:https://console.zbox.filez.com/l/I00fc3(抽出コード:rknn)

対応するPythonバージョンのイメージファイルをロードするために、次のコマンドを実行します。

```text
# Note: Replace 'x.x.x' with the actual version number of RKNN-Toolkit2, and 'cpxx' with the Python version
docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

画像を正常に作成またはロードした後、次のコマンドを使用して Docker イメージ情報を表示できます。

```text
docker images
```

対応するRKNN-Toolkit2画像情報は、次のようになります。

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

### 5.3 開発者がDockerでRKNN Pythonデモを実行 {#53-run-the-rknn-python-demo-in-docker}

※RKNPU2環境がインストールされていることを確認してください。 インストール手順については、セクション3.3を参照してください。

・・・ ファイルをマップしてコンテナを実行**

こちらのセクション1.5を参考に、RKNNモデルズのプロジェクトをローカルでダウンロードしてください。 コンテナにマップし、Docker runコマンドを使用してコンテナを実行します。 実行後、コンテナのバッシュ環境を入力します。 以下を参照してください。

```text
# Use the docker run command to create and run the RKNN-Toolkit2 container
# Map local files into the container by attaching the -v <host src folder>:<image dst folder> parameter
docker run -t -i --privileged \
    -v /dev/bus/usb:/dev/bus/usb \
    -v /Projects/rknn_model_zoo:/rknn_model_zoo \
    rknn-toolkit2:x.x.x-cpxx \
    /bin/bash
```

2 . モデルを用意してコンテナで変換する**

コンテナを入力後、セクション4.2.1の手順に従って、コンテナ内のYOLOv5モデルをダウンロードして変換します。

3。 コンテナでRKNN Pythonデモを実行**

セクション4.2.2で手順を実行して、RKNN Pythonデモを実行します。 以下のコマンドを参照してください。

```text
# Switch to the rknn_model_zoo/examples/yolov5/python directory
cd rknn_model_zoo/examples/yolov5/python

# Run the yolov5.py script to run the yolov5 model on the board
# Usage: python yolov5.py --model_path {rknn_model} --target {target_platform}
# Note: Here, we use rk3588 as an example platform. If using a different board, modify the platform type in the command accordingly.
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588
```

注:開発ボードを接続するためにUSBを使用する場合は、ローカルコンピュータとDockerコンテナで同時に1つのAdbサーバーサービスが実行されていることを確実にしてください。 開発ボードをDockerコンテナに接続する必要がある場合は、コンピューターのターミナルでコマンドadb Kill-serverを実行して、ローカルコンピュータ上でadbサーバーサービスを終了します。

## 6. .. 共通のスタートアップの問題と次のステップ {#6-common-startup-issues-and-next-steps}

この章では、最初の実行中に遭遇する可能性のある問題と、対応するトラブルシューティング方法について説明します。 完全なFAQ、モデル変換の問題、精度の問題、性能の問題、およびメモリ問題については、RKNN2 SDK開発ガイドドキュメントの第10章「FAQ」を参照してください。

### 6.1 adbデバイスはデバイスを表示しません {#61-adb-devices-shows-no-device}

この問題を解決するには、次の方法を試すことができます。

1. 接続が正しいかどうかを確認し、データケーブルを再接続し、コンピュータ上の異なるUSBポートを使用してみてください。またはデータケーブルを交換します。

2. 開発ボードを接続するためにUSBを使用する場合は、ローカルコンピュータとDockerコンテナで同時に1つのAdbサーバーサービスが実行されていることを確認してください。 例えば、Dockerコンテナで開発ボードを接続する必要がある場合は、コンピューターのターミナルにあるコマンドadb Kill-serverを実行してローカルコンピュータ上でadbサーバーサービスを終了させます。

3. 次のエラーが発生した場合は、adbがインストールされていないことを示します。 インストールコマンドsudo apt install adbを実行して、adbをインストールする必要があります。

```text
command 'adb' not found, but can be installed with:
sudo apt install adb
```

### 6.2 手動で rknn_server サービスを始めて下さい {#62-manually-start-the-rknn_server-service}

RKNN-Toolkit2のオンボードデバッグ機能は、RKNPU2環境がインストールされているボードとrknn_serverサービスの実行が必要です。

しかし、一部の開発ボードには、電源オンまたは再起動後にrknn_serverサービスがデフォルトで起動されていない場合があります。 これは、E init_runtime:RKNN Pythonデモを実行したときに接続されたデバイス上のrknn_serverなどのエラーが発生することができます。 そのような場合は、rknn_serverサービスを開始するためのマニュアルの詳細については、セクション3.3.2を参照してください。

### 6.3 ドキュメントナビゲーション {#63-document-navigation}

実行後、タスクに応じて対応するメインドキュメントを入力してください。このクイックスタートで完全なAPIや高度な設定を探す代わりに、このクイックスタートをオンにします。

| さらなる探求のためのコンテンツ | 主要文書・エントリー |
| --- | --- |
| RKNN-Toolkit2のインストール、モデル変換、および量子化設定を完了して下さい | RKNN2 SDK開発ガイド |
| ツールキットメソッド、パラメータ、および戻り値(Python API) | RKNN2 SDK開発ガイド |
| Runtime C API リファレンス | RKNN2のランタイムC APIの参照 |
| ツールキットのインストール/NPU環境/モデル変換/モデル評価 FAQ | RKNN2 SDK開発ガイド |
| 型式精度解析(accuracy_analysis) | RKNN2 SDK開発ガイド |
| Docker ベースの RKNN-Toolkit2 インストール | RKNN2 SDK開発ガイド |
| RKNNモデル動物園の各モデル例の使用法 | rknn_model_zoo/例/&lt;model_name&gt;/README.md |

{% endraw %}
