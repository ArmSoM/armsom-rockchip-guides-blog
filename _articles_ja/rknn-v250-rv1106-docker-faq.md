---
title: 'RV1103/RV1106 RKNN クイックスタート 5: Docker、初回実行の問題と参照'
description: 'RV1103/RV1106 RKNN クイックスタート 5: Docker、初回実行の問題と参照 · RKNN2 V2.5.0'
excerpt: 'RV1103/RV1106 RKNN クイックスタート 5: Docker、初回実行の問題と参照'
translation_key: rknn-v250-rv1106-docker-faq
slug: rknn-v250-rv1106-docker-faq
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

[RV1103/RV1106 RKNN クイックスタート 3:ホスト環境とミニランタイム](/ja/articles/rknn-v250-rv1106-host-runtime/)

[RV1103/RV1106 RKNN クイックスタート 4:YOLOv5変換、Python、C 展開](/ja/articles/rknn-v250-rv1106-yolov5/)

**RV1103/RV1106 RKNN クイックスタート 5: Docker, 初回実行の問題と参照**

{% raw %}

## 5. .. Docker で RKNN Python Demo を実行します(オプション) {#5-run-the-rknn-python-demo-in-docker-optional}

RKNN-Toolkit2環境を直接コンピュータにインストールしたくない場合は、RKNN-Toolkit2環境を含むDockerイメージを使用して、RKNN Pythonデモを実行できます。

Note: この章の Docker イメージには、RKNN-Toolkit2 環境のみが含まれているため、主に RKNN Python Demo を実行するために使われています。 ボード側のRKNPU2環境は、セクション3.3に従って準備する必要があります。

### 5.1 Dockerのインストール {#51-install-docker}

Docker が既にインストールされている場合は、このセクションをスキップします。 それ以外の場合は、Docker の公式インストールガイドを参照してください: https://docs.docker.com/install/linux/docker-ce/ubuntu/.

インストール後、現在のユーザをドッカーユーザーグループに追加します。

```text
# Create the docker group
sudo groupadd docker

# Add the current user to the docker group
sudo usermod -aG docker $USER

# Activate the docker group
newgrp docker

# Verify that docker commands can be executed without sudo
docker run hello-world
```

成功すると、以下のような出力が表示されます。

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
```

### 5.2 RKNN-Toolkit2 Dockerイメージを用意する {#52-prepare-the-rknn-toolkit2-docker-image}

または、Dockerfile からイメージを作成したり、パッケージ化された Docker イメージファイルを読み込みたりできます。

#### 5.2.1 Dockerfile からイメージを作成する {#521-build-an-image-from-a-dockerfile}

RKNN-Toolkit2プロジェクトでDocker/docker_fileディレクトリはDockerfilesを提供します。

```text
# xx and x.x.x represent version numbers. Replace them with the actual values
cd Projects/rknn-toolkit2/rknn-toolkit2/docker/docker_file/ubuntu_xx_xx_cpxx

docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

#### 5.2.2 パッケージイメージをロードする {#522-load-a-packaged-image}

Docker イメージのダウンロード リンク: https://console.zbox.filez.com/l/I00fc3 (抽出コード: rknn ).

実行:

```text
# x.x.x is the RKNN-Toolkit2 version, and cpxx is the Python version

docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

#### 5.2.3 画像の確認 {#523-check-the-image}

```text
docker images
```

参照の出力:

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

### 5.3 コンテナで RKNN Python デモを実行 {#53-run-the-rknn-python-demo-in-the-container}

まず、RKNNモデルの動物園をセクション1.5に従ってローカルに準備し、ディレクトリとUSBデバイスをコンテナにマップします。

```text
# -v <host src folder>:<image dst folder> maps a local directory into the container

docker run -t -i --privileged \
    -v /dev/bus/usb:/dev/bus/usb \
    -v "$HOME/Projects/rknn_model_zoo:/rknn_model_zoo" \
    rknn-toolkit2:x.x.x-cpxx \
    /bin/bash
```

コンテナを入ると、モデルを用意します。

```text
cd /rknn_model_zoo/examples/yolov5/model
./download_model.sh
```

モデルを変換します。

```text
cd /rknn_model_zoo/examples/yolov5/python
python convert.py ../model/yolov5s_relu.onnx rv1106 i8 ../model/yolov5s_relu.rknn
```

RKNN Pythonデモを実行します。

```text
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rv1106
```

スクリプトが正常に実行した後、出力は以下に似ています。クラスは予測されたクラスで、スコアは自信のスコア(xmin、ymin)は検出ボックスの左上座標であり、(xmax、ymax)は右下座標です。

```text
# class @ (xmin, ymin, xmax, ymax) score
person @ (209 243 286 510) 0.880
person @ (479 238 560 527) 0.871
person @ (109 238 231 534) 0.840
bus @ (91 129 555 464) 0.692
```

## 6. .. 一般的なファーストランの問題と次のステップ {#6-common-first-run-issues-and-next-steps}

この章では、最初の実行中に発生した最も一般的な接続、サーバー、およびメモリの問題のみがカバーされます。 ツールのインストール、モデル変換、システム的なトラブルシューティングの詳細については、RKNN2_SDK_Development_Guideを参照してください。 API関連の問題については、使用しているインターフェースに応じてRKNN2_Toolkit_Python_API_Reference、RKNN2_Toolkit_Lite_Python_API_Reference、またはRKNN2_Runtime_C_API_Referenceを参照してください。

### 6.1 装置は認識されないことができません {#61-device-cannot-be-recognized}

adb デバイスが表示されない場合は、次の順にチェックします。

1. ケーブルが正しく接続されているか確認し、再接続します。

2. コンピューターに別のUSBポートを試す。

3. データケーブルを交換します。

4. USB 経由で開発ボードを接続する際には、ローカルコンピューターと Docker コンテナ間で ADB Server が 1 つだけ実行されていることを確認してください。 開発ボードをDockerコンテナから接続する必要がある場合は、まずローカルコンピュータで次のコマンドを実行します。

```text
adb kill-server
```

エラーが表示される場合は、システムに ADB をインストールしません。

```text
command 'adb' not found, but can be installed with:
sudo apt install adb
```

インストール:

```text
sudo apt install adb
```

### 6.2 rknn_serverは正しく開始しません {#62-rknn_server-does-not-start-correctly}

RKNN-Toolkit2のオンボードデバッグ機能は、正しく実行するために、RKNPU2環境をボードとrknn_serverにインストールする必要があります。 開発ボードシステムでは、rknn_serverは起動時に自動的に起動しません。 この場合、RKNN Python Demo を実行しても、以下のようになります。

```text
E init_runtime: The rknn_server on the concected device is abnormal.
```

手動で起動します。

```text
adb shell
restart_rknn.sh
```

問題が主張している場合は、コンポーネントとバージョンをチェックするために、RKNPU2ミニランタイムとサーバーに戻って3.3.2に戻ります。

### 6.3 不十分な記憶はモデルのローディングの失敗を引き起こします {#63-insufficient-memory-causes-model-loading-failure}

RV1103/RV1103B/RV1106/RV1106Bの開発板は記憶が限られている。 rkipc プロセスが既にボード上で実行されている場合、モデルの読み込みは、次のエラーで失敗する可能性があります。

```text
E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_MODEL_INVALID
```

ボードを入力し、rkipc プロセスを終了します。

```text
adb shell

# View the currently running processes and find the PID corresponding to rkipc
top

# Terminate the rkipc process
kill -9 PID
```

### 6.4 次のステップのドキュメント {#64-next-step-documentation}

最初の実行が完了したら、このクイックスタートで完全な開発フロー、API 説明、または高度な設定を継続する代わりに、関連するプライマリドキュメントを参照してください。

| ニーズ検索/目標の学習 | 推薦された参照 |
| --- | --- |
| RK3588 とその他のプラットフォーム: 初回の RKNN2 SDK 環境設定、モデル変換、デプロイ検証 | RKNN2_SDK_QuickStart |
| RK2118プラットフォーム: 初回RKNN2 SDK環境設定、モデル変換、デプロイ検証 | RKNN2_RK2118_QuickStart |
| エンドツーエンドの開発:RKNN2ソフトウェアスタックアーキテクチャ、モデル変換と量子化、精度/パフォーマンス分析、完全な展開、トラブルシューティング | RKNN2_SDK_Development_Guide |
| PC 側モデル変換と解析: RKNN-Toolkit2 Python API メソッド、パラメータ、および値を返す | RKNN2_Toolkit_Python_API_Reference |
| 軽量のボード・サイド・Pythonの展開: RKNN-Toolkit-Lite2 Python APIメソッド、パラメータ、および戻り値 | RKNN2_Toolkit_Lite_Python_API_Reference |
| ボード・サイドのC/C++展開: ボード・サイドのC API、構造、列挙、エラー・コード、ミニ・ランタイム関連のインターフェイス | RKNN2_Runtime_C_API_Reference |
| モデルの互換性評価: RKNN はオペレータ リストおよび関連の制約を支えました | RKNN2_Supported_Operators_and_Constraints_Reference |

注意: この文書は、RV1103/RV1103B/RV1106/RV1106B の対象となります。 このガイド全体で利用するボード・サイドのランタイム・ライブラリは、RKNPU2ミニランタイム(librknnmrt.so)です。 RKNN2_Runtime_C_API_Referenceは、ランタイムC APIリファレンスのドキュメント名です。 ご使用の際は、現在のプラットフォームおよびSDKバージョンに該当するインターフェースを選択します。

{% endraw %}
