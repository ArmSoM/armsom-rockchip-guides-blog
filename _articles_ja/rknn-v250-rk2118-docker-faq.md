---
title: RK2118 NPUのクイックスタート、パート5:ドッカー、FAQとリファレンス
description: 'RK2118 NPU クイックスタート、パート 5: Docker、FAQ、リファレンス・RKNN2 V2.5.0'
excerpt: RK2118 NPUのクイックスタート、パート5:ドッカー、FAQとリファレンス
translation_key: rknn-v250-rk2118-docker-faq
slug: rknn-v250-rk2118-docker-faq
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

**RK2118のクイックスタート・シリーズ・5/5**

[RK2118 NPU クイックスタート, パート 1: ハードウェア, 接続とシリアルコンソール](/ja/articles/rknn-v250-rk2118-hardware/)

[RK2118 NPU クイックスタート, パート 2: ホスト環境とツールキット2 インストール](/ja/articles/rknn-v250-rk2118-host-environment/)

[RK2118 NPU クイックスタート, パート 3: RT-スレッドと DSP ファームウェア](/ja/articles/rknn-v250-rk2118-firmware/)

[RK2118 NPU クイックスタート, パート 4: モデル変換, USB 入力と推論結果](/ja/articles/rknn-v250-rk2118-model-demo/)

**RK2118 NPUのクイックスタート、パート5:ドッカー、FAQと参照**

<!-- rk2118-series:end -->

{% raw %}

## 5. .. Docker の RKNN モデル変換 (オプション) {#5-rknn-model-conversion-in-docker-optional}

Docker 環境で RKNN Python デモを実行する必要がある場合は、この章の内容を参照して開発環境を準備してください。

ここでは、RKNN-Toolkit2 環境を含む Docker イメージを提供するため、ユーザーは環境のインストールの問題を気にせずに RKNN Python デモを直接実行できることに注意してください。ただし、この Docker イメージにはクリーンな RKNN-Toolkit2 環境のみが含まれており、RKNN Python デモを実行するために特別に設計されています。

この章は 3 つの部分に分かれています。

- Dockerをインストールする

- RKNN-Toolkit2 環境を Docker にインストールする

- RKNN Python デモを実行する方法

### 5.1 Dockerのインストール {#51-install-docker}

Docker がすでにインストールされている場合は、この手順をスキップできます。インストールされていない場合は、公式ドキュメントに従ってインストールしてください。

ドッカーのインストール公式ドキュメントリンク:https://docs.docker.com/install/linux/docker-ce/ubuntu/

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

### 5.2 Docker への RKNN-Toolkit2 環境のインストール {#52-install-the-rknn-toolkit2-environment-in-docker}

#### 5.2.1 RKNN-Toolkit2 イメージの準備 {#521-prepare-the-rknn-toolkit2-image}

このセクションでは、RKNN-Toolkit2 イメージ環境を作成する 2 つの方法を紹介します。どちらかの方法を選択できます。

・・・ Dockerfile を使って RKNN Toolkit2 イメージを作成する**

RKNN-Toolkit2プロジェクトでは、'docker/docker_file'フォルダはRKNN-Toolkit2開発環境を構築するDockerfileを提供します。 以下に示すように、'docker build' コマンドを使用してイメージを作成できます。

```text
# Note: Replace 'xx' and 'x.x.x' with the actual version numbers
cd Projects/rknn-toolkit2/rknn-toolkit2/docker/docker_file/ubuntu_xx_xx_cpxx
docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

2 . あらかじめパッケージされた Docker イメージファイルを読み込むことで RKNN Toolkit2 イメージを作成**

RKNN-Toolkit2プロジェクトファイルを以下のリンクから対応するバージョンへダウンロードします。 ファイルを抽出した後、'docker/docker_image' フォルダは、すべての開発環境で、あらかじめパッケージされた Docker イメージを提供します。

クラウドドライブからリンクをダウンロード: https://console.zbox.filez.com/l/I00fc3 (抽出コード: rknn)

次のコマンドを実行して、イメージ ファイルの対応する Python バージョンをロードします。

```text
# Note: Replace 'x.x.x' with the actual version number of RKNN-Toolkit2, and 'cpxx' with the Python version
docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

#### 5.2.2 画像情報のクエリ {#522-query-image-information}

イメージの作成またはロードが正常に完了したら、次のコマンドを使用して Docker イメージ情報を表示できます。

```text
docker images
```

対応するRKNN-Toolkit2の画像情報は以下のように表示されます。

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

### 5.3 モデル変換 {#53-model-conversion}

- ファイルをマッピングしてコンテナを実行する

rt-thread プロジェクトをローカルでダウンロードするには、3.1章を参照してください。 コンテナにマップして、'docker run' コマンドを使用してコンテナを実行します。 実行後、コンテナのバッシュ環境に切り替えます。 以下を参照してください。

```text
# Use the docker run command to create and run the RKNN Toolkit2 container
# Map local files into the container by attaching the -v <host src folder>:<image dst folder> parameter
docker run -t -i --privileged \
    -v /dev/bus/usb:/dev/bus/usb \
    -v /Projects/rt-thread:/rt-thread \
    rknn-toolkit2:x.x.x-cpxx \
    /bin/bash
```

- モデル変換

rt-thread/components/rknpu/examples/rknn_benchmark/resディレクトリに切り替え、convert.pyスクリプトを実行します。

```text
cd rt-thread/components/rknpu/examples/rknn_benchmark/res
python convert.py
```

## 6. .. よくある質問 {#6-faq}

### 6.1 Adb装置可視性無し {#61-no-adb-device-visible}

RK2118は現在、adbを介してデバッグをサポートしていないため、このコマンドを使用する際の任意のadbデバイスは見ません。

### 6.2 rknn_demo_serverサービスの役務 {#62-the-role-of-the-rknn_demo_server-service}

RK2118 の rknn_demo_server サービスは RKNN-Toolkit2 で板デバッグに使用することができません。 代わりに、DSPとMCUの通信サービスを提供します。

## 7. . 参照文書 {#7-reference-documents}

- RKNN-Toolkit2とRKNPU2のより詳細な使用方法とインターフェイスの説明については、RKNN2_SDK_Development_Guide_V2.5.0.pdfを参照してください。

- RK2118の関連文書については、Rockchip_Developer_Guide_RK2118_CN.pdfを参照してください。

注:このガイドで固定ファイル名が指定されていないドキュメントをサポートするために、現在のSDKリリースパッケージの実際のドキュメント名を使用します。

{% endraw %}
