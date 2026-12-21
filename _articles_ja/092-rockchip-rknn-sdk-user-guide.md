---
title: 'Rockchip RKNN SDK V2.3.2: 変換、導入、量子化、デバッグのための完全なユーザー ガイド'
description: 'RKNN SDK V2.3.2 プラットフォームの参照: RKNN-Toolkit2、ランタイム、C API、MatMul、カスタム演算子、スパールの推論、定量化、精度、パフォーマンス、FAQ。'
translation_key: 092-rockchip-rknn-sdk-user-guide
slug: 092-rockchip-rknn-sdk-user-guide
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
- NPU
- RKNN-ツールキット2
- RK3588
- RK3576
keywords: ArmSoM Rockchip RKNN SDK RKNN-Toolkit2 NPU 定量化
excerpt: 'RKNN SDK V2.3.2 プラットフォームの参照: RKNN-Toolkit2、ランタイム、C API、MatMul、カスタム演算子、スパールの推論、定量化、精度、パフォーマンス、FAQ。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RKNN SDK V2.3.2: 変換、導入、量子化、デバッグのための完全なユーザー ガイド

## ArmSoM の適用性とソース {#armsom-applicability-and-source}

これは Rockchip プラットフォームのリファレンスであり、ArmSoM ハードウェア テストではありません。ソースは RKNN SDK ユーザーガイド V2.3.2、中国語 165 ページ、英語 178 ページです。中国語は中国の情報源に従います。英語、ロシア語、ドイツ語は英語のソースに従います。中国のオリジナルの図は中国語でのみ使用されます。他のすべてのバージョンでは英語のオリジナルが使用されます。ソースでサポートされている SoC とソフトウェア要件は以下の通りです。特定の ArmSoM ボード、SDK/BSP、カーネル ドライバー、および RKNN ランタイムの組み合わせのサポートは検証されていません。導入前にボード SoC、NPU ドライバー、SDK/ランタイムのバージョン、サポートされているオペレーターを確認してください。すべてのパフォーマンス、精度、メモリ、アドレス、ログの例はソースからのものです。コードは実行されず、ハードウェアもテストされませんでした。

同じバージョンのソースは同一ではありません。中国語のパフォーマンス分析フローチャートは英語にはありません。英語のスパース推論テキストでは、32 を超える重みチャネル制限が追加されています。メモリ評価の例は異なります。ソースのタイプミス、一貫性のない API 説明、欠落値、切り取られたスクリーンショット テキストは、サイレントに修正されるのではなく、保持および文書化されます。方程式はソース作物と一緒に編集可能な表記法として提供されます。 round はソースの丸め演算を示します。ページ固有の詳細については、編集ノートを参照してください。

[編集メモ](/docs/rockchip-rknn-sdk-user-guide/EDITORIAL-NOTES.md) · [ArmSoM](https://docs.armsom.org/) · [RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

<!-- source: EN PDF p7; unit 0 -->

## 1 RKNN の概要 {#1-introduction-to-rknn}

<!-- source: EN PDF p7; unit 1 -->

### 1\.1 RKNN ツールチェーンの概要 {#11-introduction-to-rknn-toolchain}

<!-- source: EN PDF p7; unit 2 -->

#### 1\.1.1 RKNN ソフトウェア スタックの概要 {#111-overview-of-the-rknn-software-stack}

<!-- source: EN PDF p7; unit 3 -->

RKNN ソフトウェア スタックを使用すると、ユーザーは AI モデルを Rockchip チップに迅速に展開できます。全体的な枠組みは次のとおりです。

<!-- source: EN PDF p7; unit 4 -->

![図 1-1 RKNN ソフトウェア スタック](/docs/rockchip-rknn-sdk-user-guide/assets/en-p007-figure-01.webp)

<!-- source: EN PDF p7; unit 5 -->

図 1-1 RKNN ソフトウェア スタック

<!-- source: EN PDF p7; unit 6 -->

RKNPU を使用するには、ユーザーはまずコンピューター上で RKNN-Toolkit2 ツールを実行し、トレーニングされたモデルを RKNN 形式のモデルに変換し、RKNN C API または Python を使用して開発ボードにインストールする必要があります。

<!-- source: EN PDF p7; unit 7 -->

#### 1\.1.2 RKNN-Toolkit2 の機能の概要 {#112-introduction-to-rknn-toolkit2-features}

<!-- source: EN PDF p7; unit 8 -->

RKNN-Toolkit2 は、ユーザーがコンピュータ上でモデルを変換、推論、評価できるようにする開発スイートです。 RKNN-Toolkit2 のメイン図は次のとおりです。

<!-- source: EN PDF p7; unit 9 -->

![図 1-2 RKNN-Toolkit2 ソフトウェア図](/docs/rockchip-rknn-sdk-user-guide/assets/en-p007-figure-02.webp)

<!-- source: EN PDF p7; unit 10 -->

図 1-2 RKNN-Toolkit2 ソフトウェア図

<!-- source: EN PDF p7; unit 11 -->

このツールキットは、次の機能を実行するための便利な Python インターフェイスを提供します。

<!-- source: EN PDF p7; unit 12 -->

1\。モデル変換: PyTorch、ONNX、TensorFlow、TensorFlow Lite、Caffe、DarkNet、およびその他のモデルから RKNN モデルへの変換をサポートします。

<!-- source: EN PDF p8; unit 13 -->

2\。量子化機能: 浮動小数点モデルを固定小数点モデルに量子化することをサポートします。混合量子化機能もサポートします。

<!-- source: EN PDF p8; unit 14 -->

3\。モデル推論: RKNN モデルを推論のために指定された NPU デバイスに配布し、推論結果を取得します。または、コンピューター上で NPU をシミュレートして RKNN モデルを実行し、推論結果を取得します。

<!-- source: EN PDF p8; unit 15 -->

4\。パフォーマンスとメモリの評価: RKNN モデルを指定された NPU デバイスに配布し、実際のデバイスで実行するときのモデルのパフォーマンスとメモリ使用量を評価します。

<!-- source: EN PDF p8; unit 16 -->

5\。量子化精度解析：量子化モデルの各層の推論結果と浮動小数点モデルの推論結果との間のコサイン距離とユークリッド距離を与える機能で、量子化誤差がどのように発生するかを解析し、量子化モデルの精度を向上させるための情報を提供します。

<!-- source: EN PDF p8; unit 17 -->

6\。モデルの暗号化: 指定された暗号化レベルを使用して、RKNN モデル全体を暗号化します。

<!-- source: EN PDF p8; unit 18 -->

#### 1\.1.3 RKNN ランタイム機能の概要 {#113-introduction-to-rknn-runtime-features}

<!-- source: EN PDF p8; unit 19 -->

RKNN ランタイムは主に、RKNN モデルをロードし、NPU ドライバーを呼び出して NPU 上で RKNN モデルを推論します。 RKNN モデルを推論する場合、元のデータは、入力前処理、NPU 実行モデル、出力後処理という 3 つの主要なプロセスを通過する必要があります。現在、RKNN ランタイムは、異なるモデル入力形式と量子化方法に基づいて、一般 API とゼロコピー API の 2 つの処理フローを提供します。

<!-- source: EN PDF p8; unit 20 -->

一般 API: 使いやすい、シンプルで直接的な推論 API のセットを提供します。このプロセスを図 1-3 に示します。データの正規化、量子化、データ配置形式の変換、逆量子化は CPU で実行され、モデル推論は NPU で実行されます。

<!-- source: EN PDF p8; unit 21 -->

![図 1-3 一般 API のデータ処理フロー ゼロコピー API: プロセスを図 1-4 に示します。一般的な API のデータ処理フローを最適化します。データの正規化、量子化、モデル推論はすべて NPU で実行され、データ レイアウトの変換と NPU 出力の逆量子化は CPU または NPU で実行されます。ゼロコピー API は、入力データ フローの処理効率が高くなります。データをコピーせずに異なる IP コア間でデータを取得することをサポートし、CPU と DDR の帯域幅の消費を削減します。たとえば、カメラから取得したデータやデコードしたデータをゼロコピー API によって NPU に直接インポートできます。](/docs/rockchip-rknn-sdk-user-guide/assets/en-p008-figure-01.webp)

<!-- source: EN PDF p8; unit 22 -->

図 1-3 一般 API のデータ処理フロー ゼロコピー API: プロセスを図 1-4 に示します。一般的な API のデータ処理フローを最適化します。データの正規化、量子化、モデル推論はすべて NPU で実行され、データ レイアウトの変換と NPU 出力の逆量子化は CPU または NPU で実行されます。ゼロコピー API は、入力データ フローの処理効率が高くなります。データをコピーせずに異なる IP コア間でデータを取得することをサポートし、CPU と DDR の帯域幅の消費を削減します。たとえば、カメラから取得したデータやデコードしたデータをゼロコピー API によって NPU に直接インポートできます。

<!-- source: EN PDF p9; unit 23 -->

![図1-4 ゼロコピーAPIのデータ処理フロー](/docs/rockchip-rknn-sdk-user-guide/assets/en-p009-figure-02.webp)

<!-- source: EN PDF p9; unit 24 -->

図1-4 ゼロコピーAPIのデータ処理フロー

<!-- source: EN PDF p9; unit 25 -->

入力データが仮想アドレスのみの場合は、汎用APIのみ使用可能です。入力データに物理アドレスまたはファイル記述子 (fd) がある場合、両方の API セットを使用できます。

<!-- source: EN PDF p9; unit 26 -->

### 1\.2 RKNN 開発プロセスの概要 {#12-introduction-to-rknn-development-process}

<!-- source: EN PDF p9; unit 27 -->

ユーザーはフローチャートを参照して、主にモデル変換、モデル評価、オンボード展開と実行を含む RKNN の全体的な開発手順を理解できます。

<!-- source: EN PDF p9; unit 28 -->

![図 1-5 RKNN 開発フローチャート](/docs/rockchip-rknn-sdk-user-guide/assets/en-p009-figure-01.webp)

<!-- source: EN PDF p9; unit 29 -->

図 1-5 RKNN 開発フローチャート

<!-- source: EN PDF p9; unit 30 -->

#### 1\.2.1 モデル変換 {#121-model-conversion}

<!-- source: EN PDF p9; unit 31 -->

この段階では、RKNPU プラットフォームで効率的に推論できるように、元の深層学習モデルが RKNN 形式に変換されます。このステップには以下が含まれます。

<!-- source: EN PDF p9; unit 32 -->

元のモデルの取得: ONNX、PyTorch、TensorFlow などの一般的なフレームワークを使用して、深層学習モデルを取得またはトレーニングします。

<!-- source: EN PDF p9; unit 33 -->

モデル設定: 平均値、正規化、量子化オプション、ターゲット プラットフォームなどの必要な設定パラメータを RKNN-Toolkit2 に入力します。

<!-- source: EN PDF p9; unit 34 -->

モデルの読み込み: 適切な読み込みインターフェースを使用してモデルを RKNN-Toolkit2 にインポートし、モデルの種類に応じて正しい読み込み方法を選択します。

<!-- source: EN PDF p9; unit 35 -->

モデルの構築: rknn.build() インターフェースを使用して RKNN モデルを構築します。ユーザーは、ハードウェア上でのモデルのパフォーマンスを向上させるために量子化を実行するかどうかを選択できます。

<!-- source: EN PDF p9; unit 36 -->

モデルのエクスポート: 将来の展開のために、rknn.export\_rknn() インターフェイスを使用して、RKNN モデルをファイル (.rknn 形式) としてエクスポートします。

<!-- source: EN PDF p9; unit 37 -->

詳細については、第 3.1 章および第 4.2.1 章を参照してください。

<!-- source: EN PDF p10; unit 38 -->

#### 1\.2.2 モデルの評価 {#122-model-evaluation}

<!-- source: EN PDF p10; unit 39 -->

モデル評価ステージは、ユーザーがモデルのパフォーマンス、量子化精度、ボード上のメモリ使用量を分析するのに役立ちます。評価の主な手順には次の操作が含まれます。

<!-- source: EN PDF p10; unit 40 -->

PC からボードへのモデル デバッグ: このフェーズでは、推論とモデル検証のために Python を使用して PC を RKNPU プラットフォームに接続します。これには、モデルがボード上で正しく実行されることを確認するための入力データの前処理と出力結果の後処理が含まれます。

<!-- source: EN PDF p10; unit 41 -->

精度評価: rknn.accuracy\_analysis() インターフェイスを使用して、量子化モデルと浮動小数点モデル間の量子化誤差の出力分析を比較します。

<!-- source: EN PDF p10; unit 42 -->

パフォーマンス評価: rknn.eval\_perf() インターフェイスを使用して、プラットフォーム上のモデルの推論パフォーマンスを理解し、ユーザーがモデル構造をさらに最適化し、推論パフォーマンスを高速化できるようにします。

<!-- source: EN PDF p10; unit 43 -->

メモリ評価: rknn.eval\_memory() インターフェイスを使用してボード上のモデルのメモリ使用量を把握し、ユーザーがモデル構造をさらに最適化し、メモリ使用量を最小限に抑えるのに役立ちます。

<!-- source: EN PDF p10; unit 44 -->

詳細については、第 3.2 章、3.3 章、4.2.2 章、および 4.2.3 章を参照してください。

<!-- source: EN PDF p10; unit 45 -->

#### 1\.2.3 ボード側の展開と実行 {#123-board-side-deployment-and-execution}

<!-- source: EN PDF p10; unit 46 -->

この段階では、モデルの実際のデプロイメントと実行について説明します。通常、次の手順が含まれます。

<!-- source: EN PDF p10; unit 47 -->

モデルの初期化: RKNN モデルを RKNPU プラットフォームにロードし、前処理の準備をします。

<!-- source: EN PDF p10; unit 48 -->

モデルの前処理: 入力データを RKNPU プラットフォームにロードし、推論の準備をします。

<!-- source: EN PDF p10; unit 49 -->

モデル推論: 入力データをモデルに渡し、推論結果を取得することで推論操作を実行します。

<!-- source: EN PDF p10; unit 50 -->

モデルの後処理: 後処理の推論結果を取得し、後処理結果をアプリケーション側に渡します。

<!-- source: EN PDF p10; unit 51 -->

モデルのリリース: 推論プロセスが完了したら、他のタスクが RKNN モデルを使用できるようにモデル リソースを解放します。

<!-- source: EN PDF p10; unit 52 -->

詳細については、第 3.4 章および第 4.2.3 章を参照してください。

<!-- source: EN PDF p10; unit 53 -->

これら 3 つのステップは完全な RKNN 開発プロセスを構成し、RKNPU での人工知能モデルの変換、デバッグ、評価、効率的な展開を確実に成功させます。

<!-- source: EN PDF p10; unit 54 -->

### 1\.3 サポートされているハードウェア プラットフォーム {#13-supported-hardware-platforms}

<!-- source: EN PDF p10; unit 55 -->

このドキュメントは、次のハードウェア プラットフォームに適用されます。

<!-- source: EN PDF p10; unit 56 -->

RV1103、RV1103B、RV1106、RV1106B、RK2118、RK3562、RK3566シリーズ、RK3568シリーズ、RK3576、RK3588シリーズ、RV1126B

<!-- source: EN PDF p10; unit 57 -->

注意: RK3566\_RK3568は、このドキュメントでRK3566/RK3568シリーズを示すために使用されます。 RK3588は、この文書のRK3588 / RK3588Sシリーズを示すために使用されます。

<!-- source: EN PDF p10; unit 58 -->

### 1\.4 用語集 {#14-glossary}

<!-- source: EN PDF p10; unit 59 -->

RKNN モデル: RKNPU 上で実行される、サフィックス .rknn が付いたバイナリ ファイルです。

<!-- source: EN PDF p10; unit 60 -->

ボードによる推論: RKNN-Toolkit2 API インターフェースを使用してモデルを実行することを指します。実際には、モデルは開発ボード上の NPU 上で実行されます。

<!-- source: EN PDF p10; unit 61 -->

DRM: これは、Linux 上のグラフ表示フレームワークの主流であるダイレクト レンダリング マネージャーです。

<!-- source: EN PDF p11; unit 62 -->

テンソル: データの多次元配列。

<!-- source: EN PDF p11; unit 63 -->

fd: バッファを表すファイル記述子です。

<!-- source: EN PDF p11; unit 64 -->

NATIVE\_LAYOUT: NPU のネイティブ レイアウトを指します。つまり、NPU がこのメモリ レイアウトでデータを処理するときに最高のパフォーマンスが得られます。

<!-- source: EN PDF p11; unit 65 -->

i8 モデル: 8 ビット符号付き整数データで実行される量子化された RKNN モデル。

<!-- source: EN PDF p11; unit 66 -->

fp16 モデル: 16 ビットの半浮動データで実行される非量子化 RKNN モデル。

<!-- source: EN PDF p11; unit 67 -->

## 2 開発環境のセットアップ {#2-development-environment-setup}

<!-- source: EN PDF p11; unit 68 -->

RKNN-Toolkit2は、2つの異なるバージョンをサポートしており、もう1つはARM64のものです。 ARM64以外の同じインストール設定もまだサポートされていないドッカーです。 また、ARM64は、変換用のオンプレックスとピトルチフレームワークからモデルのみをサポートしています。 他のフレームワークからのモデルは、現時点でサポートしていません。

<!-- source: EN PDF p11; unit 69 -->

x86 と ARM64 のバージョンの違い:

<!-- source: EN PDF p11; unit 70 -->

| Deepleanring フレームワーク | x86 | ARM64 |
| --- | --- | --- |
| カフェ | ✔ | ✗ |
| TensorFlow | ✔ | ✗ |
| TFライト | ✔ | ✗ |
| ONNX | ✔ | ✔ |
| ダークネット | ✔ | ✗ |
| パイトーチ | ✔ | ✔ |

<!-- source: EN PDF p11; unit 71 -->

ツールの違い:

<!-- source: EN PDF p11; unit 72 -->

| 依存ツール | x86 | ARM64 |
| --- | --- | --- |
| adb | ✔ | ✗ |
| rknn\_server | ✔ | ✗ |
| rknn ランタイム | ✔ | ✔ |

<!-- source: EN PDF p11; unit 73 -->

x86 または ARM64 を使用した場合の差:

<!-- source: EN PDF p11; unit 74 -->

主要な違いは、精度分析や推論などデバッグ機能を使用しており、ARM64はARM64 Linuxにインストールされ、上記のこれらの機能を使用して、librknnrt.soが「/usr/lib64」にあることを確認する必要があります。 ARM64がadbをサポートしていないので、現在のボードでのみ動作します。 しかし、x86はrknn\serverを更新して使用し、abがこれらのデバッグ機能を使用して、必要に応じて他の機能に接続できるようにする必要があります。

<!-- source: EN PDF p11; unit 75 -->

つまり、x86 と ARM64 は、精度解析や定量化に関しては性能差が大きいかもしれません。

<!-- source: EN PDF p12; unit 76 -->

※RK2118開発環境準備のため、「Rockchip\_RK2118\_Quick\_Start\_RKNN\_SDK\_EN」を参照してください。

<!-- source: EN PDF p12; unit 77 -->

### 2\.1 RKNN-Toolkit2のインストール {#21-installation-of-rknn-toolkit2}

<!-- source: EN PDF p12; unit 78 -->

この章では、RKNN-Toolkit2 をインストールする 2 つの方法、Docker と Pip について説明します。ユーザーは好みに応じてどちらかの方法を選択できます。

<!-- source: EN PDF p12; unit 79 -->

#### 2\.1.1 Docker 経由のインストール {#211-installation-via-docker}

<!-- source: EN PDF p12; unit 80 -->

##### 2\.1.1.1 Docker をインストールする {#2111-install-docker}

<!-- source: EN PDF p12; unit 81 -->

すでに Docker をインストールしているユーザーは、この手順をスキップできます。 Dockerをインストールしていないユーザーは、公式マニュアルに従ってインストールしてください。公式 Docker インストール マニュアル リンク: https://docs.docker.com/install/linux/ docker-ce/ubuntu/。

<!-- source: EN PDF p12; unit 82 -->

注: ユーザーを docker グループに追加してください。

<!-- source: EN PDF p12; unit 83 -->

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

<!-- source: EN PDF p12; unit 84 -->

機能する場合、結果は次のようになります。

<!-- source: EN PDF p12; unit 85 -->

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest
Hello from Docker!
```

<!-- source: EN PDF p12; unit 86 -->

##### 2\.1.1.2 イメージの準備 {#2112-image-preparation}

<!-- source: EN PDF p12; unit 87 -->

このセクションでは、RKNN-Toolkit2 イメージ環境を準備するための 2 つの方法を紹介します。ユーザーはいずれかの方法を選択できます。

<!-- source: EN PDF p12; unit 88 -->

1 円 Dockerfile によるイメージ環境の形成

<!-- source: EN PDF p12; unit 89 -->

RKNN-Toolkit2 プロジェクトの docker/docker\_file フォルダには、RKNN-Toolkit2 開発環境を構築するための Dockerfile ファイルが提供されています。ユーザーは次のコマンドを使用してイメージを作成できます。

<!-- source: EN PDF p12; unit 90 -->

```text
cd docker/docker_file/ubuntu_xx_xx_cpxx
docker build -f Dockerfile_ubuntu_xx_xx_for_cpxx -t rknn-toolkit2:x.x.x-cpxx .
```

<!-- source: EN PDF p12; unit 91 -->

. . 開発環境をすべて備えた、あらかじめパッケージされた Docker イメージをロード

<!-- source: EN PDF p12; unit 92 -->

対応するバージョンの RKNN-Toolkit2 プロジェクト ファイルをダウンロードします。解凍後、すべての開発環境をパッケージ化した Docker イメージが docker/docker\_image フォルダーに提供されます。

<!-- source: EN PDF p12; unit 93 -->

ネットワーク ディスクのダウンロード リンク: https://console.zbox.filez.com/l/I00fc3. 抽出コード: rknn。

<!-- source: EN PDF p12; unit 94 -->

次のコマンドを実行して、Python バージョンに対応するイメージ ファイルを読み込みます。

<!-- source: EN PDF p13; unit 95 -->

```text
docker load --input rknn-toolkit2-x.x.x-cpxx-docker.tar.gz
```

<!-- source: EN PDF p13; unit 96 -->

##### 2\.1.1.3 画像情報のクエリ {#2113-querying-image-information}

<!-- source: EN PDF p13; unit 97 -->

イメージが正常に作成またはロードされたら、Docker イメージ情報を確認します。

<!-- source: EN PDF p13; unit 98 -->

```text
docker images
```

<!-- source: EN PDF p13; unit 99 -->

関連する RKNN-Toolkit2 イメージ情報が表示されます。

<!-- source: EN PDF p13; unit 100 -->

```text
REPOSITORY TAG IMAGE ID CREATED SIZE
rknn-toolkit2 x.x.x-cpxx xxxxxxxxxxxx 1 hours ago 5.89GB
```

<!-- source: EN PDF p13; unit 101 -->

##### 2\.1.1.4 イメージの実行 {#2114-running-the-image}

<!-- source: EN PDF p13; unit 102 -->

次のコマンドを実行して Docker イメージを実行すると、ユーザーはイメージの bash 環境に入ります。

<!-- source: EN PDF p13; unit 103 -->

```text
docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb rknn-toolkit2:x.x.x-cpxx /bin/bash
```

<!-- source: EN PDF p13; unit 104 -->

ユーザーは、「-v &lt;host src フォルダー&gt;: &lt;image dst フォルダー&gt;」パラメーターを追加することで、「example」フォルダーのコードを Docker 環境にマップできます。

<!-- source: EN PDF p13; unit 105 -->

```text
docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb -v /your/rknn-toolkit2-x.x.x/examples:/examples rknn-toolkit2:x.x.x-cpxx /bin/bash
```

<!-- source: EN PDF p13; unit 106 -->

##### 2\.1.1.5 デモの実行 {#2115-running-the-demo}

<!-- source: EN PDF p13; unit 107 -->

```text
cd examples/onnx/yolov5
python test.py
```

<!-- source: EN PDF p13; unit 108 -->

スクリプトが正常に実行されると、結果は次のようになります。

<!-- source: EN PDF p13; unit 109 -->

```text
class score xmin, ymin, xmax, ymax
--------------------------------------------------
person 0.884 [ 208, 244, 286, 506]
person 0.868 [ 478, 236, 559, 528]
person 0.825 [ 110, 238, 230, 534]
person 0.339 [ 79, 353, 122, 516]
bus 0.705 [ 92, 128, 554, 467]
```

<!-- source: EN PDF p13; unit 110 -->

#### 2\.1.2 Pip によるインストール {#212-installation-via-pip}

<!-- source: EN PDF p13; unit 111 -->

##### 2\.1.2.1 Python 環境のインストール {#2121-install-python-environment}

<!-- source: EN PDF p13; unit 112 -->

Python 環境がすでにインストールされている場合、ユーザーはこの手順をスキップできます。

<!-- source: EN PDF p13; unit 113 -->

```text
sudo apt-get update
sudo apt-get install python3 python3-dev python3-pip
sudo apt-get install libxslt1-dev zlib1g zlib1g-dev libglib2.0-0 libsm6 libgl1-mesa-glx libprotobuf-dev gcc
```

<!-- source: EN PDF p13; unit 114 -->

RKNN-Toolkit2 をローカル環境 (非 Conda 仮想環境) にインストールしたい場合は、Python を正常にインストールした後、ステップ 2.1.2.4 に進んでください。

<!-- source: EN PDF p14; unit 115 -->

##### 2\.1.2.2 Conda ツールをインストールする {#2122-install-conda-tool}

<!-- source: EN PDF p14; unit 116 -->

システムに複数のバージョンの Python がインストールされている場合は、Conda を使用して Python 環境を管理することをお勧めします。

<!-- source: EN PDF p14; unit 117 -->

Conda がインストールされているかどうかとバージョンを確認します。すでにインストールされている場合、ユーザーはこの手順をスキップできます。

<!-- source: EN PDF p14; unit 118 -->

```text
conda -V
# Prompt conda: command not found means conda is not installed.
# Successful installation will display the version such as: conda X.X.X
# X.X.X means version number, such as 23.9.0.
```

<!-- source: EN PDF p14; unit 119 -->

Conda インストール パッケージをダウンロードします。

<!-- source: EN PDF p14; unit 120 -->

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

<!-- source: EN PDF p14; unit 121 -->

Conda をインストールします。

<!-- source: EN PDF p14; unit 122 -->

```text
chmod 777 Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

<!-- source: EN PDF p14; unit 123 -->

ARM64バージョン:

<!-- source: EN PDF p14; unit 124 -->

Conda インストール パッケージをダウンロードします。

<!-- source: EN PDF p14; unit 125 -->

```text
wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-aarch64.sh
```

<!-- source: EN PDF p14; unit 126 -->

Conda をインストールします。

<!-- source: EN PDF p14; unit 127 -->

```text
chmod 777 Miniforge3-Linux-aarch64.sh
bash Miniforge3-Linux-aarch64.sh
```

<!-- source: EN PDF p14; unit 128 -->

##### 2\.1.2.3 RKNN-Toolkit2 Conda 環境の作成 {#2123-create-rknn-toolkit2-conda-environment}

<!-- source: EN PDF p14; unit 129 -->

Conda ベース環境に入ります。

<!-- source: EN PDF p14; unit 130 -->

```text
source ~/miniforge3/bin/activate # Miniforge install directory path
# (base) xxx@xxx-pc:~$
```

<!-- source: EN PDF p14; unit 131 -->

Python 3.8 バージョン (推奨バージョン) を使用して、「RKNN-Toolkit2」という名前の Conda 環境を作成します。

<!-- source: EN PDF p14; unit 132 -->

```text
conda create -n RKNN-Toolkit2 python=3.8
```

<!-- source: EN PDF p14; unit 133 -->

「RKNN-Toolkit2」Conda 環境に入ります。

<!-- source: EN PDF p14; unit 134 -->

```text
conda activate RKNN-Toolkit2
# (RKNN-Toolkit2) xxx@xxx-pc:~$
```

<!-- source: EN PDF p15; unit 135 -->

##### 2\.1.2.4 RKNN-Toolkit2 のインストール {#2124-install-rknn-toolkit2}

<!-- source: EN PDF p15; unit 136 -->

「RKNN-Toolkit2」Conda 環境をアクティブ化した後、pip ソースまたはローカル ホイール パッケージを使用して RKNN-Toolkit2 をインストールできます。

<!-- source: EN PDF p15; unit 137 -->

pip ソース経由でインストールする

<!-- source: EN PDF p15; unit 138 -->

```text
pip install rknn-toolkit2 -i https://pypi.org/simple

# If RKNN-Toolkit2 is already installed, you can upgrade it with the following command:
pip install rknn-toolkit2 -i https://pypi.org/simple --upgrade
```

<!-- source: EN PDF p15; unit 139 -->

ローカルホイールパッケージ経由でインストールする

<!-- source: EN PDF p15; unit 140 -->

```text
# Please choose the appropriate requirements file based on the Python version and processor architecture:
# where cpxx is the Python version
pip install -r /rknn-toolkit2/packages/x86_64/requirements_cpxx.txt
# pip install -r /rknn-toolkit2/packages/arm64/arm64_requirements_cpxx.txt

# Install RKNN-Toolkit2
# Please choose the appropriate wheel package file based on the Python version and processor architecture:
# where x.x.x is the RKNN-Toolkit2 version number, cpxx is the Python version
pip install /rknn-toolkit2/packages/x86_64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
# pip install /rknn-toolkit2/packages/arm64/rknn_toolkit2-x.x.x-cpxx-cpxx-manylinux_2_17_aarch64.manylinux2014_aarch64.whl
```

<!-- source: EN PDF p15; unit 141 -->

以下のコマンドを実行してエラーが発生しなければ、インストールは成功です。

<!-- source: EN PDF p15; unit 142 -->

```text
$ python
>>> from rknn.api import RKNN
```

<!-- source: EN PDF p15; unit 143 -->

### 2\.2 NPUデバイス環境のセットアップ {#22-npu-device-environment-setup}

<!-- source: EN PDF p15; unit 144 -->

#### 2\.2.1 NPUドライバーのバージョン確認 {#221-npu-driver-version-confirmation}

<!-- source: EN PDF p15; unit 145 -->

クエリコマンド:

<!-- source: EN PDF p15; unit 146 -->

```text
dmesg | grep -i rknpu
# or
cat /sys/kernel/debug/rknpu/version
# or
cat /sys/kernel/debug/rknpu/driver_version
# or
cat /proc/debug/rknpu/driver_version
```

<!-- source: EN PDF p15; unit 147 -->

クエリ結果:

<!-- source: EN PDF p15; unit 148 -->

```text
RKNPU driver: vX.X.X
```

<!-- source: EN PDF p15; unit 149 -->

X.X.X は、0.9.2 などのバージョン番号を意味します。

<!-- source: EN PDF p16; unit 150 -->

Rockchip のファームウェアには、RKNPU ドライバーがプリインストールされています。上記のコマンドで NPU ドライバーのバージョンを照会できない場合は、サードパーティのファームウェアに RKNPU ドライバーがインストールされていない可能性があります。 「CONFIG\_ROCKCHIP\_RKNPU=y」オプションを指定してカーネル構成ファイルを開き、カーネル ドライバーを再コンパイルしてフラッシュします。 RKNPU ドライバーのバージョンは &gt;= 0.9.2 であることをお勧めします。

<!-- source: EN PDF p16; unit 151 -->

#### 2\.2.2 NPUデバイスの接続環境確認 {#222-npu-device-connection-environment-confirmation}

<!-- source: EN PDF p16; unit 152 -->

RKNN-Toolkit2のPC to Boardデバッグ機能には、開発側にRKNN Serverが必要です。これはデバイス上で実行されるバックグラウンド プロキシ サービスで、USB 経由でコンピュータから送信されたコマンドとデータを受信し、対応するインターフェイスを実行して、結果をコンピュータに返す役割を果たします。したがって、デバイスが RKNN サーバーを起動しているかどうかを確認する必要があります。

<!-- source: EN PDF p16; unit 153 -->

注: ARM64 は RKNN Server をデバッグに使用する必要はありません。 RKNN Toolkit2 用の ARM64 を使用した場合、このステップをスキップします。

<!-- source: EN PDF p16; unit 154 -->

開発ボード上で RKNN サーバー プロセスが実行されているかどうかを確認します。

<!-- source: EN PDF p16; unit 155 -->

```text
adb shell
ps | grep rknn_server
```

<!-- source: EN PDF p16; unit 156 -->

クエリ結果:

<!-- source: EN PDF p16; unit 157 -->

```text
702 root 1192 S grep rknn_server
```

<!-- source: EN PDF p16; unit 158 -->

RKNN サーバーのプロセス ID が照会された場合、それは RKNN サーバーが正常に起動したことを意味します。 RKNN サーバーのプロセス ID が照会されない場合は、次のコマンドを実行して RKNN サーバーを手動で起動し、照会します。

<!-- source: EN PDF p16; unit 159 -->

Android 上で RKNN サーバーを手動で起動します。

<!-- source: EN PDF p16; unit 160 -->

```text
su
setenforce 0
nohup /vendor/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p16; unit 161 -->

RK356X/RK3576/RK3588/RV1126B Linux システムからRKNNサーバーを手動で起動します。

<!-- source: EN PDF p16; unit 162 -->

```text
nohup /usr/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p16; unit 163 -->

RV1103/RV1103B/RV1106/RV1106B Linux システムからRKNNサーバーを手動で起動します。

<!-- source: EN PDF p16; unit 164 -->

```text
nohup /oem/usr/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p16; unit 165 -->

一般的に、Rockchip のファームウェアには、起動時に自動的に起動する RKNN サーバーが統合されています。自動起動がない場合、または手動起動に関連するファイルがない場合は、RKNN サーバーを手動でインストールまたは更新してください。

<!-- source: EN PDF p16; unit 166 -->

#### 2\.2.3 RKNN サーバーのインストールとアップデート {#223-rknn-server-installation-and-update}

<!-- source: EN PDF p16; unit 167 -->

RKNN サーバーが開発ボードにインストールされていない場合、ランタイム ライブラリが見つからない場合、または RKNN サーバーとランタイム ライブラリの間にバージョンの不一致がある場合、ユーザーはそれらを再インストールまたは更新する必要があります。ここでは 2 つの基本的な概念を説明します。

<!-- source: EN PDF p17; unit 168 -->

1\。 RKNN サーバー: 開発ボード上で実行されるバックグラウンド プロキシ サービス。 USB経由でコンピュータから送信されたデータを受信し、ボード側ランタイムの対応するインターフェースを実行し、結果をPCに返します。

<!-- source: EN PDF p17; unit 169 -->

2\. RKNPU2ランタイムライブラリ

<!-- source: EN PDF p17; unit 170 -->

librknnrt.so: RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B開発板のためのランタイム ライブラリ。

<!-- source: EN PDF p17; unit 171 -->

librknnmrt.so: RV1103/RV1103B/RV1106/RV1106B開発板のためのランタイム・ライブラリ。

<!-- source: EN PDF p17; unit 172 -->

RKNN サーバーがボードにインストールされていない場合、ランタイム ライブラリが存在しない場合、または RKNN サーバーとランタイム ライブラリのバージョンが一致していない場合は、再インストールまたはアップデートする必要があります。

<!-- source: EN PDF p17; unit 173 -->

注:

<!-- source: EN PDF p17; unit 174 -->

1\. 動的入力次元で RKNN モデルを使用している場合は、RKNN Server と RKNPU2 Runtime ライブラリバージョンは &gt;= 1.5.0 でなければなりません。

<!-- source: EN PDF p17; unit 175 -->

2\。 2 GB より大きいモデルを使用する場合は、rknn\_server バージョン &gt;=2.0.0b0 を使用する必要があります。

<!-- source: EN PDF p17; unit 176 -->

3\. RV1103、RV1106、RV1103B、RV1106Bなどの小さなメモリプラットフォームでは、 rknn\_serverバージョン&gt;=2.1.0をお勧めします。

<!-- source: EN PDF p17; unit 177 -->

4\。 RKNN サーバー、ランタイム ライブラリ、および RKNN-Toolkit2 のバージョン間の一貫性を確保することが重要です。すべてのコンポーネントの最新バージョンをインストールすることをお勧めします。

<!-- source: EN PDF p17; unit 178 -->

5\. RK2118の rknn\_server サービスは RKNN-Toolkit2 でボードデバッグに使われません。代わりに、DSP と MCU 間の通信サービスが容易になります。

<!-- source: EN PDF p17; unit 179 -->

6\. ARM64バージョンはRKNNサーバーを必要としません。 したがって、RKNN Serverを更新して利用する必要はありません。 しかし、デバッグ機能はRKNPUランタイムライブラリに依存し、ボード上の最新の検証であることを確認します。

<!-- source: EN PDF p17; unit 180 -->

##### .2.3.1 RK356X/RK3576/RK3588/RV1126Bのプラットホーム {#2231-rk356xrk3576rk3588rv1126b-platform}

<!-- source: EN PDF p17; unit 181 -->

1 円 アンドロイドシステム

<!-- source: EN PDF p17; unit 182 -->

RKNNサーバーとlibrknnrt.soのバージョンを確認してください。バージョン番号が一致しない場合は、同じバージョンに更新します。

<!-- source: EN PDF p17; unit 183 -->

```text
# Query rknn_server version
strings /vendor/bin/rknn_server | grep -i "rknn_server version"
# Display rknn_server version is X.X.X, such as 1.6.0
# rknn_server version: X.X.X
# Query the librknnrt.so library version

# 64-bit system
strings /vendor/lib64/librknnrt.so | grep -i "librknnrt version"
# 32-bit system
strings /vendor/lib/librknnrt.so | grep -i "librknnrt version"
# Display the librknnrt library version is X.X.X, such as 1.6.0
# librknnrt version: X.X.X
```

<!-- source: EN PDF p17; unit 184 -->

RKNN サーバーと librknnrt.so を更新します。

<!-- source: EN PDF p17; unit 185 -->

```text
adb root
adb remount
```

<!-- source: EN PDF p17; unit 186 -->

64ビットシステム:

<!-- source: EN PDF p18; unit 187 -->

```text
adb push runtime/Android/rknn_server/arm64/rknn_server /vendor/bin/
adb push runtime/Android/librknn_api/arm64-v8a/librknnrt.so /vendor/lib64
```

<!-- source: EN PDF p18; unit 188 -->

32ビットシステム:

<!-- source: EN PDF p18; unit 189 -->

```text
adb push runtime/Android/rknn_server/arm/rknn_server /vendor/bin/
adb push runtime/Android/librknn_api/armeabi-v7a/librknnrt.so /vendor/lib
```

<!-- source: EN PDF p18; unit 190 -->

RKNN サーバーを再起動します。

<!-- source: EN PDF p18; unit 191 -->

```text
adb shell
su
chmod +x /vendor/bin/rknn_server
nohup /vendor/bin/rknn_server >/dev/null&
sync
reboot
```

<!-- source: EN PDF p18; unit 192 -->

. . Linux システム

<!-- source: EN PDF p18; unit 193 -->

RKNNサーバーとlibrknnrt.soのバージョンを確認してください。バージョン番号が一致しない場合は、同じバージョンに更新します。

<!-- source: EN PDF p18; unit 194 -->

```text
# Check rknn_server version
strings /usr/bin/rknn_server | grep -i "rknn_server version"
# Display rknn_server version is X.X.X, such as 1.6.0
# rknn_server version: X.X.X

# Query the librknnrt.so version
strings /usr/lib/librknnrt.so | grep -i "librknnrt version"
# Display the librknnrt version is X.X.X, such as 1.6.0
# librknnrt version: X.X.X
```

<!-- source: EN PDF p18; unit 195 -->

RKNN サーバーと librknnrt.so を更新します。

<!-- source: EN PDF p18; unit 196 -->

64ビットシステム:

<!-- source: EN PDF p18; unit 197 -->

```text
adb push runtime/Linux/rknn_server/aarch64/usr/bin/* /usr/bin
adb push runtime/Linux/librknn_api/aarch64/librknnrt.so /usr/lib64
```

<!-- source: EN PDF p18; unit 198 -->

32ビットシステム:

<!-- source: EN PDF p18; unit 199 -->

```text
adb push runtime/Linux/rknn_server/armhf/usr/bin/* /usr/bin
adb push runtime/Linux/librknn_api/armhf/librknnrt.so /usr/lib
```

<!-- source: EN PDF p18; unit 200 -->

RKNN サーバーを再起動します。

<!-- source: EN PDF p18; unit 201 -->

```text
adb shell
chmod +x /usr/bin/rknn_server
nohup /usr/bin/rknn_server >/dev/null&
restart_rknn.sh
```

<!-- source: EN PDF p19; unit 202 -->

##### .2.3.2 RV1103/RV1103B/RV1106/RV1106Bのプラットホーム {#2232-rv1103rv1103brv1106rv1106b-platform}

<!-- source: EN PDF p19; unit 203 -->

rknn\_server と librknnmrt.so のバージョンを確認してください。バージョン番号が一致しない場合は、同じバージョンに更新します。

<!-- source: EN PDF p19; unit 204 -->

```text
# Query rknn_server version
strings /oem/usr/bin/rknn_server | grep -i "rknn_server version"
# Display rknn_server version is X.X.X, such as 1.6.0
# rknn_server version: X.X.X

# Query the librknnrt.so version
strings /oem/usr/lib/librknnmrt.so | grep -i "librknnmrt version"
# Display the librknnrt version is X.X.X, such as 1.6.0
# librknnmrt version: X.X.X
```

<!-- source: EN PDF p19; unit 205 -->

RKNN サーバーと librknnmrt.so を更新します。 RV1103、RV1103B、RV1106 および RV1106B は同じ RKNN サーバーおよび librknnmrt.so を使用します。

<!-- source: EN PDF p19; unit 206 -->

```text
adb push runtime/Linux/rknn_server/armhf-uclibc/usr/bin/* /oem/usr/bin
adb push runtime/Linux/librknn_api/armhf-uclibc/librknnmrt.so /oem/usr/lib
```

<!-- source: EN PDF p19; unit 207 -->

RKNN サーバーを再起動します。

<!-- source: EN PDF p19; unit 208 -->

```text
adb shell
chmod +x /oem/usr/bin/rknn_server
nohup /oem/usr/bin/rknn_server >/dev/null&
restart_rknn.sh
```

<!-- source: EN PDF p19; unit 209 -->

#### 2\.2.4 詳細な RKNN サーバー ログの表示 {#224-view-detailed-rknn-server-logs}

<!-- source: EN PDF p19; unit 210 -->

##### 2\.2.4.1 Android システム {#2241-android-system}

<!-- source: EN PDF p19; unit 211 -->

デバイス端末に入り、ログ レベルを設定します。

<!-- source: EN PDF p19; unit 212 -->

```text
adb shell
su
setenforce 0
setprop persist.vendor.rknn.server.log.level 5
```

<!-- source: EN PDF p19; unit 213 -->

現在の RKNN サーバー サービス プロセスを強制終了します。

<!-- source: EN PDF p19; unit 214 -->

```text
kill -9 `pgrep rknn_server`
```

<!-- source: EN PDF p19; unit 215 -->

RKNN サーバーが自動的に再起動しない場合、ユーザーは手動で起動して詳細なログを表示できます。

<!-- source: EN PDF p19; unit 216 -->

```text
nohup /vendor/bin/rknn_server >/dev/null&
logcat
```

<!-- source: EN PDF p20; unit 217 -->

##### 2\.2.4.2 Linux システム {#2242-linux-system}

<!-- source: EN PDF p20; unit 218 -->

デバイス端末に入り、ログ レベルを設定します。

<!-- source: EN PDF p20; unit 219 -->

```text
adb shell
export RKNN_SERVER_LOGLEVEL=5
```

<!-- source: EN PDF p20; unit 220 -->

詳細なログを表示するには、RKNN サーバーを再起動します。

<!-- source: EN PDF p20; unit 221 -->

RK356X/RK3576/RK3588/RV1126Bのプラットホームのために、次のコマンドを実行して下さい:

<!-- source: EN PDF p20; unit 222 -->

```text
nohup /usr/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p20; unit 223 -->

RV1103/RV1103B/RV1106/RV1106Bのプラットホームのために、次のコマンドを実行して下さい:

<!-- source: EN PDF p20; unit 224 -->

```text
nohup /oem/usr/bin/rknn_server >/dev/null&
```

<!-- source: EN PDF p20; unit 225 -->

## 3 RKNN 基本操作ガイド {#3-rknn-basic-instruction-guide}

<!-- source: EN PDF p20; unit 226 -->

### 3\.1 モデル変換 {#31-model-conversion}

<!-- source: EN PDF p20; unit 227 -->

RKNN-Toolkit2 は、モデル変換、パフォーマンス分析、デプロイメント、デバッグなどの多くの機能を提供します。ここでは、RKNN-Toolkit2 のモデル変換機能に焦点を当てます。モデル変換は RKNN-Toolkit2 のコア機能の 1 つであり、ユーザーはこれを使用して、さまざまなフレームワークのさまざまな深層学習モデルを、RKNPU で実行される RKNN 形式に変換できます。ユーザーはモデル変換のフローチャートを参照して、モデル変換の実行方法を理解することができます。

<!-- source: EN PDF p21; unit 228 -->

![図 3-1 モデル変換のフローチャート](/docs/rockchip-rknn-sdk-user-guide/assets/en-p021-figure-01.webp)

<!-- source: EN PDF p21; unit 229 -->

図 3-1 モデル変換のフローチャート

<!-- source: EN PDF p21; unit 230 -->

現在、RKNN-Toolkit2 は、以下を含む複数の一般的な深層学習フレームワークのモデル変換をサポートしています。

<!-- source: EN PDF p21; unit 231 -->

Caffe(推奨バージョンは1.0)

<!-- source: EN PDF p21; unit 232 -->

TensorFlow(推奨バージョンは1.12.0～2.8.0)

<!-- source: EN PDF p21; unit 233 -->

TensorFlow Lite（推奨バージョンはスキーマバージョン = 3）

<!-- source: EN PDF p21; unit 234 -->

ONNX(推奨バージョンは1.7.0～1.10.0)

<!-- source: EN PDF p21; unit 235 -->

PyTorch(推奨バージョンは1.6.0～1.13.1)

<!-- source: EN PDF p21; unit 236 -->

Darknet(推奨バージョンはコミットID = 810d7f7)

<!-- source: EN PDF p21; unit 237 -->

ユーザーは、上記のフレームワークを使用して、事前トレーニングされたモデルをトレーニングまたは取得し、RKNN 形式に変換して、RKNPU プラットフォームでの展開と推論をより効率的に行うことができます。

<!-- source: EN PDF p21; unit 238 -->

#### 3\.1.1 RKNN の初期化とオブジェクトの解放 {#311-rknn-initialization-and-release-of-object}

<!-- source: EN PDF p21; unit 239 -->

この部分では、ユーザーは最初に RKNN オブジェクトを初期化する必要があります。これはワークフロー全体の最初のステップです。

<!-- source: EN PDF p21; unit 240 -->

RKNN オブジェクトを初期化します。

<!-- source: EN PDF p21; unit 241 -->

RKNN() コンストラクターを使用して RKNN オブジェクトを初期化します。ユーザーはパラメータverboseおよびverbose\_fileを渡すことができます。

<!-- source: EN PDF p22; unit 242 -->

詳細なログ情報を画面に表示するかどうかを決定します。

<!-- source: EN PDF p22; unit 243 -->

verbose\_file パラメータが設定されており、verbose が True に設定されている場合、ログ情報も指定されたファイルに書き込まれます。

<!-- source: EN PDF p22; unit 244 -->

コード例:

<!-- source: EN PDF p22; unit 245 -->

```text
rknn = RKNN(verbose=True, verbose_file='./mobilenet_build.log')
```

<!-- source: EN PDF p22; unit 246 -->

RKNN 関連の操作がすべて完了したら、ユーザーはリソースを解放する必要があります。これはワークフロー全体の最後のステップです。

<!-- source: EN PDF p22; unit 247 -->

リリースリソース:

<!-- source: EN PDF p22; unit 248 -->

release() を使用して rknn オブジェクトを解放します。

<!-- source: EN PDF p22; unit 249 -->

コード例:

<!-- source: EN PDF p22; unit 250 -->

```text
rknn.release()
```

<!-- source: EN PDF p22; unit 251 -->

#### 3\.1.2 Config 構成の説明 {#312-config-configuration-explanation}

<!-- source: EN PDF p22; unit 252 -->

モデル変換の前に、ユーザーはモデル変換の正確さとパフォーマンスを確保するためにいくつかの構成を設定する必要があります。入力平均、正規化された値、量子化するかどうかなどの設定を含む構成パラメータは、rknn.config() インターフェイスを通じて設定できます。一般的に使用される構成パラメータの一部を以下に示します。

<!-- source: EN PDF p22; unit 253 -->

means\_values と std\_values は、入力の平均値と正規化された値を設定するために使用されます。これらの値は定量化プロセスで使用されるため、デプロイメント時間を短縮するために C API 推論中に画像を平均化して正規化する必要がなくなりました。

<!-- source: EN PDF p22; unit 254 -->

quant\_img\_RGB2BGR は、量子化中に量子化イメージをロードするときに、RGB から BGR への変換を最初に実行する必要があるかどうかを制御するために使用されます。デフォルト値は false です。この設定は定量化補正中に有効になり、モデル推論段階では有効になりません。事前入力処理でユーザーが処理する必要があります。詳細な注意事項については、10.3 章を参照してください。注: 注: quant\_img\_RGB2BGR= True の場合、モデルの推論シーケンスでは、最初に RGB2BGR 変換を実行し、その後で、mean\_values および std\_values の演算を実行します。

<!-- source: EN PDF p22; unit 255 -->

target\_platformは、RKNNモデルのターゲットプラットフォームを指定するために使われます。RV1103、RV1103B、RV1106、RV1106B、RV1126B、RK2118、RK3562、RK3566、RK3568、RK3576、RK3588を現時点でサポートしています。

<!-- source: EN PDF p22; unit 256 -->

quantized\_algorithm は、各レイヤーの量子化パラメータを計算するときに使用される量子化アルゴリズムを指定するために使用されます。法線、mmse、または kl\_divergence を選択できます。デフォルトのアルゴリズムは通常です。詳細な説明については、第 3.1.7 章、6.1 章、および 6.2 章を参照してください。

<!-- source: EN PDF p22; unit 257 -->

quantized\_method は、各レイヤーの重みがパラメーターを共有するかどうかを決定するために使用されるレイヤーまたはチャネルをサポートします。デフォルトはチャンネルです。詳細については、第 3.1.7 章、6.1 章、および 6.2 章を参照してください。

<!-- source: EN PDF p22; unit 258 -->

optimization\_level はモデルの最適化レベルを変更するために使用され、モデル変換プロセスで使用される最適化ルールの一部またはすべてをオフにすることができます。このパラメータのデフォルト値は 3 で、すべての最適化オプションがオンになります。値が 2 または 1 の場合、一部のモデルの精度に影響を与える可能性のある一部の最適化オプションがオフになります。値が 0 の場合、すべての最適化オプションがオフになります。

<!-- source: EN PDF p22; unit 259 -->

量子化\_dtype は、量子化タイプを指定するために使用されます。現在、線形非対称的な量子化の INT8 がサポートされています。デフォルトは 'asymmetric\_quantized-8' です。

<!-- source: EN PDF p23; unit 260 -->

Custom\_string は、モデル自体の反復のバージョン情報などのカスタム文字列情報を RKNN モデルに追加するために使用されます。この情報は、RKNN\_QUERY\_CUSTOM\_STRING をクエリすることで取得でき、デプロイメント中にさまざまな RKNN モデルに応じた特別な処理が容易になります。デフォルト値は「なし」です。

<!-- source: EN PDF p23; unit 261 -->

Dynamic\_input は動的入力をサポートし、ユーザーが指定した複数の入力形状セットに従って動的入力の機能をシミュレートします。デフォルト値は「なし」です。詳細については、第 5.4 章を参照してください。

<!-- source: EN PDF p23; unit 262 -->

rknn.config() の詳細な仕様については、API マニュアルを参照してください。いくつかの一般的なパラメータのみが上にリストされています。

<!-- source: EN PDF p23; unit 263 -->

コード例:

<!-- source: EN PDF p23; unit 264 -->

```text
rknn.config(
    mean_values=[[103.94, 116.78, 123.68]],
    std_values=[[58.82, 58.82, 58.82]],
    quant_img_RGB2BGR=False,
    target_platform='rk3566')
```

<!-- source: EN PDF p23; unit 265 -->

#### 3\.1.3 モデル読み込みインターフェースの概要 {#313-introduction-to-interface-of-model-loading}

<!-- source: EN PDF p23; unit 266 -->

モデルの種類に応じて、ユーザーは対応する読み込みインターフェイスを使用してモデル ファイルを読み込む必要があります。 RKNN-Toolkit2 は、Caffe、TensorFlow、TensorFlow Lite、ONNX、PyTorch などのさまざまな読み込みインターフェイスを提供します。以下は、さまざまなタイプのモデル読み込みインターフェイスの簡単な紹介です。

<!-- source: EN PDF p23; unit 267 -->

カフェの読み込み:

<!-- source: EN PDF p23; unit 268 -->

rknn.load\_caffe() を使用して Caffe モデルをロードします。

<!-- source: EN PDF p23; unit 269 -->

モデル ファイル (.prototxt 接尾辞) のパスと重みファイル (.caffemodel 接尾辞) のパスを指定する必要があります。

<!-- source: EN PDF p23; unit 270 -->

モデルに複数の入力レイヤーがある場合、入力レイヤー名の順序を指定できます。

<!-- source: EN PDF p23; unit 271 -->

コード例:

<!-- source: EN PDF p23; unit 272 -->

```text
ret = rknn.load_caffe(model='./mobilenet_v2.prototxt', blobs='./mobilenet_v2.caffemodel')
```

<!-- source: EN PDF p23; unit 273 -->

TensorFlow の読み込み:

<!-- source: EN PDF p23; unit 274 -->

rknn.load\_tensorflow() を使用して TensorFlow モデルをロードします。

<!-- source: EN PDF p23; unit 275 -->

TensorFlow モデル ファイル (.pb 接尾辞) のパス、入力ノード名、入力ノードの形状、および出力ノード名を指定する必要があります。

<!-- source: EN PDF p23; unit 276 -->

コード例:

<!-- source: EN PDF p23; unit 277 -->

```text
ret = rknn.load_tensorflow(tf_pb='./ssd_mobilenet_v1_coco_2017_11_17.pb',
              inputs=['Preprocessor/sub'],
              outputs=['concat', 'concat_1'],
              input_size_list=[[1, 300, 300, 3]])
```

<!-- source: EN PDF p23; unit 278 -->

TensorFlow Lite の読み込み:

<!-- source: EN PDF p23; unit 279 -->

rknn.load\_tflite() を使用して TensorFlow Lite モデルをロードします。

<!-- source: EN PDF p23; unit 280 -->

TensorFlow モデル ファイル (.tflite 接尾辞) のパスを指定する必要があります。

<!-- source: EN PDF p23; unit 281 -->

コード例:

<!-- source: EN PDF p24; unit 282 -->

```text
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

<!-- source: EN PDF p24; unit 283 -->

ONNX ロード:

<!-- source: EN PDF p24; unit 284 -->

rknn.load\_onnx() を使用して ONNX モデルをロードします。

<!-- source: EN PDF p24; unit 285 -->

ONNX モデル ファイル (.onnx サフィックス) のパスを指定する必要があります。

<!-- source: EN PDF p24; unit 286 -->

コード例:

<!-- source: EN PDF p24; unit 287 -->

```text
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

<!-- source: EN PDF p24; unit 288 -->

ダークネットの読み込み:

<!-- source: EN PDF p24; unit 289 -->

rknn.load\_darknet() を使用して DarkNet モデルをロードします。

<!-- source: EN PDF p24; unit 290 -->

DarkNet モデル ファイル (拡張子 .cfg) と重みファイル (拡張子 .weights) へのパスを指定する必要があります。

<!-- source: EN PDF p24; unit 291 -->

コード例:

<!-- source: EN PDF p24; unit 292 -->

```text
ret = rknn.load_darknet(model='./yolov3-tiny.cfg', weight='./yolov3.weights')
```

<!-- source: EN PDF p24; unit 293 -->

PyTorch の読み込み:

<!-- source: EN PDF p24; unit 294 -->

rknn.load\_pytorch() を使用して PyTorch モデルをロードします。

<!-- source: EN PDF p24; unit 295 -->

PyTorch モデル ファイル (拡張子 .pt) へのパスを指定する必要があり、モデルは torchscript 形式である必要があります。

<!-- source: EN PDF p24; unit 296 -->

コード例:

<!-- source: EN PDF p24; unit 297 -->

```text
ret = rknn.load_pytorch(model='./resnet18.pt', input_size_list=[[1, 3, 224, 224]])
```

<!-- source: EN PDF p24; unit 298 -->

ユーザーは、モデルを確実に変換できるように、さまざまなタイプのモデルに応じてロードする適切なインターフェイスを選択できます。

<!-- source: EN PDF p24; unit 299 -->

#### 3\.1.4 RKNN モデルの構築 {#314-construct-rknn-model}

<!-- source: EN PDF p24; unit 300 -->

ユーザーが元のモデルをロードしたら、次は rknn.build() インターフェイスを通じて RKNN モデルを構築します。モデルを構築するときに、ユーザーは量子化を実行するかどうかを選択できます。これにより、モデルのサイズが削減され、RKNPU のパフォーマンスが向上します。 rknn.build() インターフェースのパラメーターは次のとおりです。

<!-- source: EN PDF p24; unit 301 -->

do\_quantization はモデルを量子化するかどうかを制御します。これを True に設定することをお勧めします。

<!-- source: EN PDF p24; unit 302 -->

データセットは、定量的キャリブレーションに使用されるデータセットを提供するために使用されます。データセットの形式はテキスト ファイルです。

<!-- source: EN PDF p24; unit 303 -->

dataset.txtの例:

<!-- source: EN PDF p24; unit 304 -->

```text
./imgs/ILSVRC2012_val_00000665.JPEG
./imgs/ILSVRC2012_val_00001123.JPEG
./imgs/ILSVRC2012_val_00001129.JPEG
./imgs/ILSVRC2012_val_00001284.JPEG
./imgs/ILSVRC2012_val_00003026.JPEG
./imgs/ILSVRC2012_val_00005276.JPEG
```

<!-- source: EN PDF p24; unit 305 -->

コード例

<!-- source: EN PDF p24; unit 306 -->

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
```

<!-- source: EN PDF p25; unit 307 -->

#### 3\.1.5 RKNN モデルのエクスポート {#315-export-rknn-model}

<!-- source: EN PDF p25; unit 308 -->

rknn.build() インターフェースを介して RKNN モデルを構築した後、rknn.export\_rknn() インターフェースを介して RKNN モデルをファイル (.rknn サフィックス) として保存してデプロイすることができます。 rknn.export\_rknn() のインターフェイス パラメーターは次のとおりです。

<!-- source: EN PDF p25; unit 309 -->

import\_pathこれは、エクスポートされたモデル ファイルへのパスです。

<!-- source: EN PDF p25; unit 310 -->

cpp\_gen\_cfg は、オプションで C++ デプロイメント サンプルを生成できます。

<!-- source: EN PDF p25; unit 311 -->

コード例

<!-- source: EN PDF p25; unit 312 -->

```text
ret = rknn.export_rknn(export_path='./mobilenet_v1.rknn')
```

<!-- source: EN PDF p25; unit 313 -->

これらの操作とインターフェイスは、RKNN-Toolkit2 モデル変換ステップをカバーします。さまざまな要件やアプリケーションのシナリオに応じて、ユーザーはさまざまな構成オプションと量子化アルゴリズムを選択して設定をカスタマイズし、その後の展開を容易にすることができます。

<!-- source: EN PDF p25; unit 314 -->

#### 3\.1.6 モデル変換ツール: RKNN\_Convert {#316-model-conversion-tool-rknn_convert}

<!-- source: EN PDF p25; unit 315 -->

RKNN\_CONVERT は、RKNN-Toolkit2 が提供するモデル変換ツールです。上記の API インターフェイスをカプセル化することで、ユーザーはモデルに対応する yml 設定ファイルを編集するだけで、指示に従ってモデルを変換できます。以下は、rknn\_convert ツールの使用方法とサポートされているコマンド パラメーターのコマンド例です。

<!-- source: EN PDF p25; unit 316 -->

```text
python -m rknn.api.rknn_convert -t rk3588 -i ./model_config.yml -o ./output_path
```

<!-- source: EN PDF p25; unit 317 -->

上記のコマンドとパラメーターを使用すると、ユーザーはモデルを RKNN 形式に変換し、変換されたモデルを指定された出力パスに保存できます。サポートされているコマンド パラメータは次のとおりです。

<!-- source: EN PDF p25; unit 318 -->

-i: モデル設定ファイル (.yml) のパス。

<!-- source: EN PDF p25; unit 319 -->

-o: 変換されたモデルの出力ディレクトリ。

<!-- source: EN PDF p25; unit 320 -->

-t: target\_platform。ターゲット プラットフォームは、rv1103、rv1103b、rv1106、rv1106b、rv1126b、rk2118、rk3562、rk3566、rk3568、rk3576、または rk3588 です。

<!-- source: EN PDF p25; unit 321 -->

-e: (オプション) ボード上で実行するときのモデルの実行時間とメモリ使用量を評価します。有効な場合は -e を入力してください。注: 必ずボードを接続し、ターゲット\_プラットフォームを正しく設定してください。そうしないと、エラーが報告されます。複数のデバイスを使用する場合、ユーザーは -d device\_id を設定してデバイス ID を選択する必要があります。

<!-- source: EN PDF p25; unit 322 -->

-a: (オプション) 生成された rknn モデルの精度を評価します。シミュレータの精度評価を有効にするには、コマンド ラインで -a "xx1.jpg xx2.jpg" と入力してください。ユーザーが精度分析を使用したい場合は、-d パラメーターを使用してください。

<!-- source: EN PDF p25; unit 323 -->

-v: (オプション) 詳細なログ情報を画面に出力するかどうかを指定します。印刷モードを有効にするには、ユーザーはコマンド ラインで -v を入力する必要があります。

<!-- source: EN PDF p25; unit 324 -->

-d: (オプション) 単一の adb デバイスには -d を使用し、複数の adb デバイスには -d device\_id を使用し、adb デバイスを通じて device\_id をクエリします。

<!-- source: EN PDF p25; unit 325 -->

以下に示すコードは、yaml の構成の例です。

<!-- source: EN PDF p25; unit 326 -->

```text
models:
  # model output name
  name: object_detection
  # Original model framework
  platform: onnx
  # Model input file path
  model_file_path: ./object_detection.onnx
  # Describe information such as input and output shapes
  subgraphs:
   # model input tensor shape
   input_size_list:
    - 1,3,512,512
   # input tensor name
   inputs:
    - data
   # output tensor name
   outputs:
    - conv6-1
    - conv6-2
    - conv6-3
  # quantification flag
  quantize: true
  # Quantify dataset file path (relative yml path)
  dataset: ./dataset.txt
  configs:
   quantized_dtype: asymmetric_quantized-8
   # rknn.config mean_values
   mean_values: [127.5,127.5,127.5]
   # rknn.config std_values
   std_values: [128.0,128.0,128.0]
   # rknn.config quant_img_RGB2BGR
   quant_img_RGB2BGR: false
   # rknn.config quantized_algorithm
   quantized_algorithm: normal
```

<!-- source: EN PDF p26; unit 328 -->

この構成ファイルには、モデルの名前、元のモデルで使用されているフレームワーク、モデル ファイルのパス、入出力情報、定量化を実行するかどうかなどの詳細情報が含まれています。ユーザーは、モデルの特定のニーズに応じて、対応する構成ファイルを変更できます。

<!-- source: EN PDF p26; unit 329 -->

yml 設定のファイル付録を以下に示します。

<!-- source: EN PDF p26; unit 330 -->

表 3-1 モデル変換設定の yml パラメータの説明

<!-- source: EN PDF p26; unit 331 -->

| パラメータ | ご記入が必要な内容 |
| --- | --- |
| -名前 | モデル出力ファイル名 |
| プラットフォーム | オリジナルモデルのフレームワーク、テンソルフロー、tflite、カフェ、onnx、ピトルチ、ダークネットをサポート |
| .model\_file\_path の一覧 | オリジナルのモデルファイルパス、例えば1つのモデルファイルに適した: tensorflow、tflite、onnx、pytorch |
| -量子化 | 量子化を使用するかどうか |
| -データセット | 量子化のためのデータセットのパス(必須相対パスのみ)。 もし、accuration\_analysis がオンになっている場合、このオプションは必須です。 |
| -prototxt\_file\_path | caffeモデルを使用する場合、モデルのprototxtファイル |
| -caffemodel\_file\_path | caffeモデルを使用する場合、モデルのcaffemodelファイル |
| -darknet\_cfg\_path | ダークネットモデルを使用する場合、モデルのcfgファイル |
| -darknet\_weights\_path | ダークネットモデルを使用する場合、モデルのウェイトファイル |
| -サブグラフ | 入力や出力形状などのモデル関連情報を記述するセクションです。 一般的に、このパラメータと同行するサブパラメータはオプションです。 これらの値は、特定のフレームワークを除き、モデルのデフォルト値で埋め込むことができます。 |
| ----input\_size\_list (サブパラメータ) | 入力テンソルの形状 |
| ----inputs (サブパラメータ) | 入力テンソルの名前 |
| ----outputs (サブパラメータ) | テンソルの出力名 |
| -configs | 対応する rknn.config() 設定 |
| ----quantized\_dtype (サブパラメータ) | RKNN-Toolkit2 の定量化タイプ: [asymmetric\_quantized- 8] にユーザーが入力できます。 入らない場合は、デフォルト値を使用します。 |
| ----mean\_values (サブパラメータ) | 単体入力は、モデル入力の手段は、複数の入力を持つモデルであった場合は、例えば[[123,116,103]、[255,255]など、RGBです。 |
| ----std\_values(サブパラメータ) | std のモデル入力。 たとえば、モデルは[58.395,58.295,58.391]などの単入RGBで、モデルは[[127,127,127]、 [255,255]などの複数の入力です。 |
| ---- 量\_img\_RGB2BGR (サブパラメータ) | ユーザが、量子化のために画像をロードする際に RGB2BGR を行う必要があるかどうかを記述します。 デフォルト値は false です。 |
| ----quantized\_algorithm (サブパラメータ) | 定量化アルゴリズム、['normal'、'kl\_divergence'、'mmse']を含むオプション、デフォルト値は正常 |
| ----quantized\_method (サブパラメータ) | Quantization メソッド、RKNN\_toolkit2 オプション (['layer', 'channel'])、デフォルトでチャンネルを使用する |
| ----optimization\_level (サブパラメータ) | 最適化レベルを設定します。 デフォルト値は 3 で、すべてのデフォルト最適化オプションを使用します。 |
| ----model\_pruning (サブパラメータ) | モデルのサイズを縮小するモデルをプルーン, デフォルトは偽物に, true にオン |
| ----quantize\_weight (サブパラメータ) | 量子化パラメータが偽の場合、重量を量ることにより、rknnモデルのサイズが縮小されます。 デフォルトは false で、有効にして下さい本当です |
| ----single\_core\_mode (サブパラメータ) | 単心モデルのみを生成しても、RKNNモデルのサイズとメモリ消費量を減らすことができます。 デフォルト値は false です。 RK3576/RK3588 専用機でご利用いただけます。 デフォルト値は false です。 |

<!-- source: EN PDF p28; unit 334 -->

#### 3\.1.7 RKNN-Toolkit2のモデル量子化機能 {#317-model-quantization-function-of-rknn-toolkit2}

<!-- source: EN PDF p28; unit 335 -->

RKNN-Toolkit2は、クオンタイズされた\_algorithmとクオンタイズされた\_methodパラメータをrknn.config()で選択できる2つのクオンタイズメソッドと3つのクエンタイズアルゴリズムを提供します。 以下は、これらの量子化アルゴリズムと機能量子化方法の紹介です。

<!-- source: EN PDF p28; unit 336 -->

3 つの量子化アルゴリズム:

<!-- source: EN PDF p28; unit 337 -->

1 円 通常の量子化アルゴリズム:モデル内の機能の最大値と最小限の浮動小数点値を計算することで、量子化範囲の最大値と最小値を決定します。 アルゴリズムは高速な速度で特徴付けられますが、機能分布が不均一なときに効果は悪いです。 定量データの使用量は、一般的に約20-100のデータサンプルです。

<!-- source: EN PDF p28; unit 338 -->

. . MMSE量子化アルゴリズム:浮動小数点数の四角誤差損失を最小限に抑え、浮動小数点数と定量化および非定量浮動小数点数の最小値を決定することで、大概なアウトイヤーによる量子化精度の損失の問題を軽減することができます。 激しい反復方法により速度が遅くなりますが、通常は通常のものよりも高い精度があります。 定量データの使用量は、一般的に約20-50のデータサンプルです。 ユーザーは、量子化時間の長さに応じて、適切な量子データ量を増加または減少させることができます。

<!-- source: EN PDF p28; unit 339 -->

3 円 KL-Divergence 定量アルゴリズム: モデル内の機能の浮動小数と固定点数を 2 つの分布に抽象化し、異なるしきい値を調整することにより、浮動小数と固定点数の分布を更新し、KL の分岐率によると2つの測定を行う。分布の類似度は、量子化範囲の最大値と最小値を決定するために使用されます。 撮影時間は通常のものよりも長くなりますが、mmseよりもはるかに少ないです。 いくつかのシナリオ(機能分布が理想的でない時)では、より良い改善結果を得ることができます。 定量データの使用量は、一般的に約20-100画像です。

<!-- source: EN PDF p28; unit 340 -->

2 つの定量化方法:

<!-- source: EN PDF p28; unit 341 -->

1\。 Layer quantization method: Layer quantization method quantizes all channels of the same layer network as a whole, and all channels share the same quantization parameters.

<!-- source: EN PDF p28; unit 342 -->

. . チャネル量子化方法:チャネル量子化法は、同じレイヤーネットワークのそれぞれのチャネルを独立して定量化し、各チャネルは独自の量子化パラメータを持っています。 通常、チャンネルの量子化方法は、レイヤー量子化法よりも高精度です。

<!-- source: EN PDF p28; unit 343 -->

実際のモデルの定量化効果と要件に基づいて、ユーザーは適切な定量アルゴリズムと機能定量方法を選択できます。より詳細な定量手順と原則については、seeChapter 6をしてください。

<!-- source: EN PDF p29; unit 344 -->

### 3\.2 モデルの評価 {#32-model-assessment}

<!-- source: EN PDF p29; unit 345 -->

#### 3\.2.1 モデルの推論 {#321-model-inferencing}

<!-- source: EN PDF p29; unit 346 -->

元のモデルを RKNN モデルに変換した後、シミュレーターまたはボード上でモデル推論を実行し、推論結果が正しいかどうかを後処理して確認できます。推論結果が正しくない場合は、定量モデルの精度分析を使用して、前後の処理プロセスが正しいかどうかを確認できます。

<!-- source: EN PDF p29; unit 347 -->

次のように rknn.init\_runtime() インターフェイス パラメーターを初期化します。

<!-- source: EN PDF p29; unit 348 -->

target: ターゲットのハードウェア プラットフォーム。デフォルト値は None で、推論はシミュレーターで実行されます。ユーザーがボード側の実際の推論結果を取得する必要がある場合、ユーザーは対応するプラットフォーム (RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588) を入力する必要があります。

<!-- source: EN PDF p29; unit 349 -->

device\_id: デバイス番号。デフォルトは「なし」です。ターゲットが設定されている場合、推論のために 1 つのデバイスのみが選択されます。コンピューターがボード推論のために複数のデバイスに接続されている場合、対応するデバイス ID を指定する必要があります。ネットワーク経由で ADB を使用してデバイス上でモデル推論を実行する場合、ユーザーは「adb connect [IP]」コマンドを手動で実行してデバイスに接続し、デバイス識別子 (通常は IP アドレス、または IP アドレスとそれに続くポート番号の形式) を入力する必要があります。 adb devices コマンドを使用して、接続されているすべてのデバイスを一覧表示します。

<!-- source: EN PDF p29; unit 350 -->

perf\_debug: パフォーマンス評価を実行するときにデバッグモードを有効にするかどうか。デフォルト値は False であり、モデルの実行時間は rknn.eval\_perf() インターフェイスを呼び出すことで取得できます。 True に設定すると、RV1103、RV1103B、RV1106 および RV1106B プラットフォームでサポートされていない各レイヤーの実行時間を追加できます。

<!-- source: EN PDF p29; unit 351 -->

eval\_mem: メモリ評価モードに入るかどうか。デフォルト値は false です。これを True に設定してメモリ評価モードに入ると、ユーザーは rknn.eval\_memory() インターフェイスを呼び出して、モデルの実行時のメモリ使用量を取得できます。

<!-- source: EN PDF p29; unit 352 -->

rknn.inference() インターフェースのパラメーターは次のとおりです。

<!-- source: EN PDF p29; unit 353 -->

inputs: 推論される入力のリスト (ndarray 形式)。

<!-- source: EN PDF p29; unit 354 -->

data\_format: 入力データのレイアウト リスト。4 次元入力に対してのみ有効です。形式は「NCHW」または「NHWC」です。デフォルト値は None です。これは、すべての入力レイアウトが NHWC であることを意味します。

<!-- source: EN PDF p29; unit 355 -->

コード例:

<!-- source: EN PDF p29; unit 356 -->

```text
ret = rknn.init_runtime(target=platform, device_id='515e9b401c060c0b')

# Preprocess
image_src = cv2.imread(IMG_PATH)
img = preprocess(image_src)

# Inference
outputs = rknn.inference(inputs=[img])

# Postprocess
outputs = postprocess(outputs)
```

<!-- source: EN PDF p29; unit 357 -->

注:

<!-- source: EN PDF p29; unit 358 -->

1\.ユーザーが「E RKNN: fd、ret:-1、errno: 12」エラーを割り当てる失敗した場合、RV1103またはRV1106プラットフォームに侵入すると、ユーザーは、ボードターミナルのRkLunch-stop.shを強制メモリを閉じる他のアプリケーションを省略することができます。

<!-- source: EN PDF p30; unit 359 -->

2\.ARM64バージョンでは、 rknn.init\_runtime() はデバイス\_id ではサポートされていません。

<!-- source: EN PDF p30; unit 360 -->

#### 3\.2.2 モデルの精度分析 {#322-model-accuracy-analysis}

<!-- source: EN PDF p30; unit 361 -->

定量的モデルの推論結果に問題がある場合は、rknn.accuracy\_analysis() を使用して精度を分析し、演算子の各層の精度を確認できます。

<!-- source: EN PDF p30; unit 362 -->

精度分析rknn.accuracy\_analysis() インターフェイスのパラメーターは次のとおりです。

<!-- source: EN PDF p30; unit 363 -->

inputs: ファイル入力パスのリスト (形式には jpg、png、bmp、npy が含まれます)。

<!-- source: EN PDF p30; unit 364 -->

output\_dir: The saved directory, the default value is './snapshot'.

<!-- source: EN PDF p30; unit 365 -->

ターゲット: ターゲットハードウェアプラットフォーム。デフォルト値は None です。対象(RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588)が設定され、各レイヤーの結果を得られる解析は、精度で行われます。

<!-- source: EN PDF p30; unit 366 -->

device\_id: デバイス ID。 Default is None, only using the emulator for precision analysis. If the target is set, only one device will be selected for accuracy analysis. If the computer is connected to multiple devices, the corresponding device ID needs to be specified.ネットワーク経由で ADB を使用してデバイス上で高精度分析を実行する場合、ユーザーは「adb connect [IP]」コマンドを手動で実行してデバイスに接続し、デバイス ID を入力する必要があります。通常は、IP アドレス、または IP アドレスとそれに続くポート番号の形式でデバイス ID を入力します。

<!-- source: EN PDF p30; unit 367 -->

注:

<!-- source: EN PDF p30; unit 368 -->

1 円 精密解析では、モデルが大きすぎて、基板上の収納容量が不足しているため、動作が失敗する場合があります。 ユーザーは、ボードターミナルのdf -hコマンドを使用してストレージ容量を確認することができます。 不十分なスペースがある場合、result\_dirの対応するパーティションが結果ファイルを保存するのに十分なスペースを持っていることを確認するためにuselessファイルを削除します。

<!-- source: EN PDF p30; unit 369 -->

2\。 rknn.load\_rknn() を通じて RKNN モデルをロードした後、RKNN モデルには元のモデル情報が欠如しているため、モデル精度分析機能は使用できません。

<!-- source: EN PDF p30; unit 370 -->

3\. ARM64バージョンでは、 rknn.accuracy\_analysis() はデバイス\_id ではサポートされていません。

<!-- source: EN PDF p30; unit 371 -->

コード例:

<!-- source: EN PDF p30; unit 372 -->

```text
ret = rknn.accuracy_analysis(inputs=[img_path], target=platform, device_id='515e9b401c060c0b')
```

<!-- source: EN PDF p30; unit 373 -->

精度解析結果は以下の通りです。

<!-- source: EN PDF p30; unit 374 -->

![図 3-2 精度解析結果](/docs/rockchip-rknn-sdk-user-guide/assets/en-p030-figure-01.webp)

```text
# simulator_error: calculate the output error of each layer of the simulator (compared to the 'golden' value).
# entire: output error of each layer between 'golden' and 'simulator', these errors will accumulate layer by layer.
# single: single-layer output error between 'golden' and 'simulator', can better reflect the single-layer accuracy of the simulator.
# runtime_error: calculate the output error of each layer of the runtime.
# entire: output error of each layer between 'golden' and 'runtime', these errors will accumulate layer by layer.
# single_sim: single-layer output error between 'simulator' and 'runtime', can better reflect the single-layer accuracy of runtime.
```

| レイヤー\_名前 | シミュレータ\_エラー cos 全体 | シミュレータ\_euc 全体のエラー | シミュレータ\_エラー単一 cos | シミュレータ\_エラー単一 EUC | runtime\_error cos全体 | ランタイム\_エラー euc 全体 | ランタイム\_エラー単一\_sim cos | ランタイム\_エラー単一\_sim euc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [入力]画像 | 1\.00000 | 0\.0 | 1\.00000 | 0\.0 |  |  |  |  |
| [exDataConvert] の画像\_int8 | 1\.00000 | 2\.5780 | 1\.00000 | 2\.5780 |  |  |  |  |
| [変換] 128 | 1\.00000 | 2\.5780 | 1\.00000 | 2\.5780 | 1\.00000 | 2\.5780 | 1\.00000 | 0\.0 |
| [変換] 286 |  |  |  |  |  |  |  |  |
| [レル] 131 | 0\.99977 | 37\.674 | 0\.99977 | 37\.674 | 0\.99977 | 37\.682 | 1\.00000 | 2\.0193 |
| [変換] 132 |  |  |  |  |  |  |  |  |
| [レル] 133 | 0\.99949 | 53\.789 | 0\.99960 | 47\.679 | 0\.99949 | 53\.790 | 1\.00000 | 3\.2487 |
| ... |  |  |  |  |  |  |  |  |
| [シグモイド] 283\_int8 | 0\.99903 | 3\.6972 | 0\.99995 | 0\.8721 |  |  |  |  |
| [exDataConvert] 283 | 0\.99903 | 3\.6972 | 0\.99996 | 0\.7372 | 0\.99908 | 3\.5866 | 1\.00000 | 0\.1702 |
| [変換] 280 |  |  |  |  |  |  |  |  |
| [シグモイド] 出力\_int8 | 0\.99934 | 6\.3987 | 0\.99995 | 1\.7267 |  |  |  |  |
| [exDataConvert] 出力 | 0\.99934 | 6\.3987 | 0\.99996 | 1\.4713 | 0\.99932 | 6\.4315 | 1\.00000 | 0\.3788 |

<!-- source: EN PDF p30; unit 375 -->

図 3-2 精度解析結果

<!-- source: EN PDF p30; unit 376 -->

次のように、精度の 4 つの列に分かれています。

<!-- source: EN PDF p31; unit 377 -->

|  |  |  |
| --- | --- | --- |
| シミュレータ\_error | 全体で | 黄金の結果と比較して、コサイン距離と卵胞距離は、最初から現在の層シミュレータの結果に比べます。 |
|  | シングル | 現在のレイヤー金入力を使うと、コサイン距離とユーカリ距離はシミュレータ結果と黄金の結果と比べられます。 |
| runtime\_error の実行 | 全体で | 実際の結果と、現在のレイヤーの先頭から最後まで黄金の結果の間のコサイン距離とエクリッド距離。 |
|  | シングル・シム | 現在のレイヤー金入力を使うと、ボードエンドの現在のレイヤーの実際の結果とシミュレータの結果の間のコサイン距離とエクリデス距離が比較されます。 |

<!-- source: EN PDF p31; unit 378 -->

#### 3\.2.3 モデルの性能評価 {#323-model-performance-evaluation}

<!-- source: EN PDF p31; unit 379 -->

インターフェイス rknn.eval\_perf() は、現在のハードウェア周波数を出力し、モデルのパフォーマンス評価結果を取得します。 fix\_freq パラメータは、ハードウェア (CPU/NPU/DDR を含む) の周波数を修正する必要があるかどうかを示します。ハードウェア周波数を True に設定する場合は、それ以外の場合は False に設定し、デフォルト値は True です。初期化時にrknn.init\_runtime()のperf\_debugパラメータをTrueに設定すると、各レイヤの消費時間と合計の消費時間が出力されます。 False の場合、総消費時間のみが出力されます。

<!-- source: EN PDF p31; unit 380 -->

注:

<!-- source: EN PDF p31; unit 381 -->

1\. プラットフォームRV1103、RV1103B、RV1106、RV1106Bは、Perf\_debugを真モードとしてサポートせず、モデルの総時間消費量のみを出力できます。

<!-- source: EN PDF p31; unit 382 -->

コード例:

<!-- source: EN PDF p31; unit 383 -->

```text
ret = rknn.init_runtime(target=platform, perf_debug=True)
perf_detail = rknn.eval_perf()
```

<!-- source: EN PDF p31; unit 384 -->

例えば、RK3588 を例にとり、eval\_perf を実行した後のハードウェア周波数出力は次のようにします(異なるファームウェアでサポートされている周波数は異なる場合があります)。 RK3588 CPU には、大きく小さなコアアーキテクチャが搭載されているため、CPU 周波数列は、KHz で複数の周波数値が出力されます。 NPU および DDR 周波数ユニットは、Hz です。

<!-- source: EN PDF p31; unit 385 -->

```text
CPU Current Frequency List:
  - 1800000
  - 2256000
  - 2304000
NPU Current Frequency List:
  - 1000000000
DDR Current Frequency List:
  - 2112000000
```

<!-- source: EN PDF p31; unit 386 -->

性能評価結果は以下の通りです。

<!-- source: EN PDF p32; unit 387 -->

![図 3-3 性能評価結果](/docs/rockchip-rknn-sdk-user-guide/assets/en-p032-figure-01.webp)

```text
Network Layer Information Table
ID | OpType | DataType | Target | InputShape | OutputShape | DDRCycles | NPUCycles | MaxCycles | Time(us) | MacUsage(%) | WorkLoad(0/1/2)--ImproveTherical | TaskNumber | RW(KB) | FullName
1 | InputOperator | UINT8 | CPU | \ | (1,3,224,224) | 0 | 0 | 0 | 22 | \ | 0.0%/0.0%/0.0%--Up:0.0% | 0/0 | 0 | InputOperator:data
2 | ConvRelu | UINT8 | NPU | (1,3,224,224),(32,3,3,3),(32) | (1,32,112,112) | 94150 | 112896 | 112896 | 428 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 3/0 | 151 | Conv:conv1
3 | ConvRelu | INT8 | NPU | (1,32,112,112),(32,32,1,1),(32) | (1,32,112,112) | 135965 | 50176 | 135965 | 351 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 393 | Conv:conv2_1/expand
4 | ConvRelu | INT8 | NPU | (1,32,112,112),(1,32,3,3),(32) | (1,32,112,112) | 135884 | 112896 | 135884 | 383 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 392 | Conv:conv2_1/dwise
5 | Conv | INT8 | NPU | (1,32,112,112),(16,32,1,1),(16) | (1,16,112,112) | 101942 | 50176 | 101942 | 219 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 392 | Conv:conv2_1/linear
...
52 | ConvRelu | INT8 | NPU | (1,960,7,7),(1,960,3,3),(960) | (1,960,7,7) | 18668 | 8640 | 18668 | 268 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 61 | Conv:conv6_3/dwise
53 | Conv | INT8 | NPU | (1,960,7,7),(320,960,1,1),(320) | (1,320,7,7) | 62983 | 19200 | 62983 | 295 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 348 | Conv:conv6_3/linear
54 | ConvRelu | INT8 | NPU | (1,320,7,7),(1280,320,1,1),(1280) | (1,1280,7,7) | 84248 | 25600 | 84248 | 322 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 425 | Conv:conv6_4
55 | Conv | INT8 | NPU | (1,1280,7,7),(1,1280,7,7),(1280) | (1,1280,1,1) | 23159 | 15680 | 23159 | 281 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 132 | Conv:pool6
56 | Conv | INT8 | NPU | (1,1280,1,1),(1000,1280,1,1),(1000) | (1,1000,1,1) | 218208 | 20480 | 218208 | 418 | 0.00/0.00/0.00 | 300.0%/0.0%/0.0%--Up:-200.0% | 1/0 | 1259 | Conv:fc7
57 | exDataConvert | INT8 | NPU | (1,1000,1,1) | (1,1000,1,1) | 509 | 0 | 509 | 257 | \ | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 0 | exDataConvert:fc7__cv
58 | exSoftmax13 | FLOAT16 | NPU | (1,1000,1,1),(1,1000,1,1) | (1,1000,1,1) | 1012 | 0 | 1012 | 287 | \ | 300.0%/0.0%/0.0%--Up:-200.0% | 7/1 | 3 | exSoftmax13:prob
59 | OutputOperator | FLOAT16 | CPU | (1,1000,1,1) | \ | 0 | 0 | 0 | 67 | \ | 300.0%/0.0%/0.0%--Up:-200.0% | 2/0 | 1 | OutputOperator:prob

Total Operator Elapsed Per Frame Time(us): 14374
Total Memory Read/Write Per Frame Size(KB): 12872.1

Operator Time Consuming Ranking Table
OpType | CallNumber | CPUTime(us) | GPUTime(us) | NPUTime(us) | TotalTime(us) | TimeRatio(%)
ConvRelu | 36 | 0 | 0 | 9319 | 9319 | 64.83%
Conv | 9 | 0 | 0 | 2238 | 2238 | 15.57%
ConvAdd | 10 | 0 | 0 | 2184 | 2184 | 15.19%
exSoftmax13 | 1 | 0 | 0 | 287 | 287 | 2.00%
exDataConvert | 1 | 0 | 0 | 257 | 257 | 1.79%
OutputOperator | 1 | 67 | 0 | 0 | 67 | 0.47%
InputOperator | 1 | 22 | 0 | 0 | 22 | 0.15%
```

<!-- source: EN PDF p32; unit 388 -->

図 3-3 性能評価結果

<!-- source: EN PDF p32; unit 389 -->

一部のパラメータの説明は次のとおりです。

<!-- source: EN PDF p32; unit 390 -->

| パラメータ | 説明 |
| --- | --- |
| ID | 各オペレーターのID |
| 操作タイプ | 各演算子の種類 |
| データ型 | 入力のデータ型 |
| ターゲット | オペレーターが実行するハードウェア(CPU/NPU/GPU) |
| 入力形状 | 入力の形状 |
| 出力形状 | 出力の形状 |
| DDRサイクル | DDR 読み取りおよび書き込みクロック サイクル |
| NPUサイクル | NPUはクロックサイクルをカウントします |
| 最大サイクル数 | DDRサイクルとNPUサイクルの最大値 |
| 時間(私たち) | 演算子の計算時間 (us) |
| Macの使用率(%) | MACの使用状況 |
| 作業負荷(0/1/2) | 0/1/2 中心の負荷状態(RK3588のプラットホームだけ) |
| 作業負荷(0/1/2) | 0/1 コア負荷条件(RK3576プラットフォームのみ) |
| RW(KB) | 読み書きされたデータの合計量 (KB) |
| フルネーム | オペレーターのフルネーム |
| フレーム時間(us)ごとの全オペレータによって脱出される | 模型推論の1フレームで費やした総時間 |
| フレームサイズごとの総記憶読書/ライト(KB) | モデル推論のための単一のフレームの総帯域幅消費 |
| 電話番号 | 単一フレーム内でこのオペレーターが実行される回数 |
| CPU時間(us) | 単一フレーム内でこのオペレーターが CPU 上で費やした合計時間 |
| GPU時間(us) | 単一フレーム内でこのオペレーターが GPU 上で費やした合計時間 |
| NPU時間(us) | 単一フレーム内でこのオペレーターが NPU に費やした合計時間 |
| 合計時間(us) | このオペレーターが 1 つのフレームに費やした合計時間 |
| 時間比率(%) | 単一フレームのこのオペレータの総時間の消費の比率は単一のフレームで総時間消費に時間を計ります |

<!-- source: EN PDF p33; unit 392 -->

#### 3\.2.4 モデルメモリの評価 {#324-model-memory-evaluation}

<!-- source: EN PDF p33; unit 393 -->

インターフェース rknn.eval\_memory() は、モデルのメモリ消費量の評価結果を取得できます。 rknn.init\_runtime()のeval\_memパラメータをTrueに設定すると各部のメモリ消費量も出力されます。

<!-- source: EN PDF p33; unit 394 -->

コード例:

<!-- source: EN PDF p33; unit 395 -->

```text
ret = rknn.init_runtime(target=platform, eval_mem=True)
memory_detail = rknn.eval_memory()
```

<!-- source: EN PDF p33; unit 396 -->

メモリ評価の結果を以下に示します。

<!-- source: EN PDF p33; unit 397 -->

```text
======================================================
      Memory Profile Info Dump
======================================================
NPU model memory detail(bytes):
  Weight Memory: 8.67 MiB
  Internal Tensor Memory: 7.42 MiB
  Other Memory: 3.03 MiB
  Total Memory: 19.12 MiB

INFO: When evaluating memory usage, we need consider
the size of model, current model size is: 11.86 MiB
======================================================
```

<!-- source: EN PDF p33; unit 398 -->

一部のパラメータの説明は次のとおりです。

<!-- source: EN PDF p33; unit 399 -->

| 総重量メモリ | モデル内の重みのメモリ使用量 (MB) |
| --- | --- |
| トータル内部のテンサーメモリ | モデル(MB)の特徴のためのテンサーメモリ使用量 |
| その他の記憶 | その他のメモリ使用量(レジスタ構成、入力、出力テンソルなど)(MB) |
| 総メモリ | モデルの合計メモリ使用量 (MB) |

<!-- source: EN PDF p33; unit 400 -->

### 3\.3 C デモを使用したボード上の推論 {#33-the-inferencing-on-board-with-c-demo}

<!-- source: EN PDF p33; unit 401 -->

一般的なAPIインターフェースの呼び出しプロセスを紹介します。 コピーの呼び出しプロセスは、第5.2章を参照してください。 RKNN 一般的な API インターフェイスはプロセスを呼び出します:

<!-- source: EN PDF p33; unit 402 -->

1\。 rknn\_init() はモデルを初期化します。

<!-- source: EN PDF p33; unit 403 -->

2\。 rknn\_query() はモデルの入力属性と出力属性をクエリします。

<!-- source: EN PDF p34; unit 404 -->

3\。入力を前処理します。

<!-- source: EN PDF p34; unit 405 -->

4\。 rknn\_inputs\_set() は入力データを構成します。

<!-- source: EN PDF p34; unit 406 -->

5\。 rknn\_run() はモデルを推論します。

<!-- source: EN PDF p34; unit 407 -->

6\。 rknn\_outputs\_get() で出力データの結果を取得します。

<!-- source: EN PDF p34; unit 408 -->

7\。出力を後処理します。

<!-- source: EN PDF p34; unit 409 -->

8\。 rknn\_outputs\_release() は出力データ メモリを解放します。

<!-- source: EN PDF p34; unit 410 -->

9\。 rknn\_destroy() は RKNN 関連リソースを破棄します。

<!-- source: EN PDF p34; unit 411 -->

一般的な API 呼び出しプロセスを図 3-4 に示します。黄色のフォントのプロセスは、ユーザーの動作を使用してループ内のデータを入力できることを示します。

<!-- source: EN PDF p34; unit 412 -->

![図 3-4 一般的な API のフローチャート](/docs/rockchip-rknn-sdk-user-guide/assets/en-p034-figure-01.webp)

<!-- source: EN PDF p34; unit 413 -->

図 3-4 一般的な API のフローチャート

<!-- source: EN PDF p34; unit 414 -->

一般的なAPIを利用したサンプルコード：

<!-- source: EN PDF p34; unit 415 -->

```text
// Init RKNN model
ret = rknn_init(&ctx, model, model_len, 0, NULL);

// Get Model Input Output Number
rknn_input_output_num io_num;
ret = rknn_query(ctx, RKNN_QUERY_IN_OUT_NUM, &io_num, sizeof(io_num));

// Get Model Input Info
rknn_tensor_attr input_attrs[io_num.n_input];
memset(input_attrs, 0, sizeof(input_attrs));
for (int i = 0; i < io_num.n_input; i++)
{
  input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_INPUT_ATTR, &(input_attrs[i]), sizeof(rknn_tensor_attr));
}

// Get Model Output Info
rknn_tensor_attr output_attrs[io_num.n_output];
memset(output_attrs, 0, sizeof(output_attrs));
for (int i = 0; i < io_num.n_output; i++)
{
  output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_OUTPUT_ATTR, &(output_attrs[i]), sizeof(rknn_tensor_attr));
}

rknn_input inputs[io_num.n_input];
rknn_output outputs[io_num.n_output];
memset(inputs, 0, sizeof(inputs));
memset(outputs, 0, sizeof(outputs));

// Pre-process
// Read Image
image_buffer_t src_image;
memset(&src_image, 0, sizeof(image_buffer_t));
ret = read_image(image_path, &src_image);

// Set Input Data
inputs[0].index = 0;
inputs[0].type = RKNN_TENSOR_UINT8;
inputs[0].fmt = RKNN_TENSOR_NHWC;
inputs[0].size = src_image.size;
inputs[0].buf = src_image.virt_addr;

ret = rknn_inputs_set(rknn_ctx, io_num.n_input, inputs);

// Run
ret = rknn_run(rknn_ctx, nullptr);

// Get Output Data
ret = rknn_outputs_get(rknn_ctx, io_num.n_output, outputs, NULL);

// Post-process
post_process(outputs, results);

// Release RKNN Output
rknn_outputs_release(rknn_ctx, io_num.n_output, outputs);

if (rknn_ctx != 0)
{
  rknn_destroy(rknn_ctx);
}
```

<!-- source: EN PDF p36; unit 417 -->

### 3\.4 ボード上の Python 推論 {#34-python-inferencing-on-borad}

<!-- source: EN PDF p36; unit 418 -->

RKNN-Toolkit Lite2 は、ボード側モデル推論用の Python インターフェイスをユーザーに提供し、ユーザーが AI アプリケーション開発に Python 言語を使用するのを容易にします。

<!-- source: EN PDF p36; unit 419 -->

注: RKNN-Toolkit Lite2 を使用して AI アプリケーションを開発する前に、各深層学習フレームワークによってエクスポートされたモデルを、RKNN-Toolkit2 を通じて RKNN モデルに変換する必要があります。詳細なモデル変換方法については、3.1 章を参照してください。

<!-- source: EN PDF p36; unit 420 -->

#### 3\.4.1 必要なシステム環境 {#341-requirement-of-system-environment}

<!-- source: EN PDF p36; unit 421 -->

RKNN-Toolkit Lite2 を使用するには、次の環境要件が必要です。

<!-- source: EN PDF p36; unit 422 -->

表 3-2 RKNN-Toolkit Lite2 の実行環境

<!-- source: EN PDF p36; unit 423 -->

| OS | Debian 10 / 11 (aarch64) |
| --- | --- |
| Pythonのバージョン | 3\.7 / 3.8 / 3.9 / 3.10 / 3.11 |
| Python の依存関係 | 'numpy' 'ruamel.yaml' 'psutils' の ' は、 |

<!-- source: EN PDF p36; unit 424 -->

#### 3\.4.2 ツールのインストール {#342-installation-of-tools}

<!-- source: EN PDF p36; unit 425 -->

pip3 install コマンドを使用して RKNN-Toolkit Lite2 をインストールしてください。インストール手順は次のとおりです。

<!-- source: EN PDF p36; unit 426 -->

python3/pip3 およびその他のプログラムがシステムにインストールされていない場合は、まず apt-get を通じてインストールしてください。インストール例は以下のとおりです。

<!-- source: EN PDF p36; unit 427 -->

```text
sudo apt-get update
sudo apt-get install -y python3 python3-dev python3-pip gcc
```

<!-- source: EN PDF p36; unit 428 -->

注: 一部の依存モジュールをインストールする場合は、ソース コードをコンパイルする必要があります。このとき、python3-dev と gcc が使用されるため、後で依存モジュールをインストールするときにコンパイルが失敗するのを避けるために、これら 2 つのパッケージもこのステップでインストールされます。

<!-- source: EN PDF p36; unit 429 -->

依存モジュールをインストールします: opencv-python と numpy。例を以下に示します。

<!-- source: EN PDF p36; unit 430 -->

```text
sudo apt-get install -y python3-opencv
sudo apt-get install -y python3-numpy
```

<!-- source: EN PDF p36; unit 431 -->

注:

<!-- source: EN PDF p36; unit 432 -->

1\。 RKNN-Toolkit Lite2 自体は opencv-python に依存しませんが、この例では画像を処理するためにこのモジュールを使用する必要があります。

<!-- source: EN PDF p36; unit 433 -->

2\。 Debian10 ファームウェアに pip3 を介して numpy をインストールすると失敗する場合があります。上記の方法でインストールすることをお勧めします。

<!-- source: EN PDF p36; unit 434 -->

RKNN-Toolkit Lite2のインストール

<!-- source: EN PDF p36; unit 435 -->

各プラットフォームのインストール パッケージは、SDK の rknn-toolkit-lite2/packages フォルダーに配置されます。パッケージフォルダーに入り、次のコマンドを実行してRKNN-Toolkit Lite2をインストールします。

<!-- source: EN PDF p37; unit 436 -->

```text
# Python 3.7
pip3 install rknn_toolkit_lite2-x.y.z-cp37-cp37m-linux_aarch64.whl
# Python 3.8
pip3 install rknn_toolkit_lite2-x.y.z-cp38-cp38-linux_aarch64.whl
# Python 3.9
pip3 install rknn_toolkit_lite2-x.y.z-cp39-cp39-linux_aarch64.whl
# Python 3.10
pip3 install rknn_toolkit_lite2-x.y.z-cp310-cp310-linux_aarch64.whl
# Python 3.11
pip3 install rknn_toolkit_lite2-x.y.z-cp311-cp311-linux_aarch64.whl
```

<!-- source: EN PDF p37; unit 437 -->

#### 3\.4.3 RKNN-Toolkit Lite2使用時の基本フローチャート {#343-basic-flow-chart-of-using-rknn-toolkit-lite2}

<!-- source: EN PDF p37; unit 438 -->

RKNN-Toolkit Lite2 を使用して RKNN モデルをデプロイする基本プロセスを以下のフローチャートに示します。

<!-- source: EN PDF p37; unit 439 -->

![図 3-5 RKNN-Toolkit Lite2 のフローチャート](/docs/rockchip-rknn-sdk-user-guide/assets/en-p037-figure-01.webp)

<!-- source: EN PDF p37; unit 440 -->

図 3-5 RKNN-Toolkit Lite2 のフローチャート

<!-- source: EN PDF p37; unit 441 -->

注:

<!-- source: EN PDF p37; unit 442 -->

1\。推論のために推論インターフェイスを呼び出す前に、ユーザーは入力データをロードし、対応する前処理を実行し、入力情報に基づいて推論インターフェイスのパラメーターを設定する必要があります。

<!-- source: EN PDF p37; unit 443 -->

2\。推論インターフェイスを呼び出した後、通常、上位層のアプリケーション関連機能を完了するために推論結果を処理する必要があります。

<!-- source: EN PDF p37; unit 444 -->

#### 3\.4.4 RKNN-Toolkit Lite2の実行例 {#344-example-of-running-rknn-toolkit-lite2}

<!-- source: EN PDF p37; unit 445 -->

SDK/rknn-toolkit-lite2/examplesのディレクトリには、RKNN-Toolkit Lite2をベースに開発された画像分類アプリケーションが提供されています。アプリケーションは、RKNN-Toolkit Lite2 のインターフェイスを呼び出して、Resnet18 RKNN モデルを読み込み、入力画像を予測し、上位 5 つの分類結果を出力します。

<!-- source: EN PDF p37; unit 446 -->

このデモを実行する手順は次のとおりです。

<!-- source: EN PDF p37; unit 447 -->

1\。 RKNN-Toolkit Lite2 がインストールされた開発ボードを準備します。

<!-- source: EN PDF p37; unit 448 -->

2\。ディレクトリ SDK/rknn-toolkit-lite2/examples を開発ボードにプッシュします。

<!-- source: EN PDF p37; unit 449 -->

3\。 example/resent18 のディレクトリに移動し、次のコマンドを実行してデモを実行します。

<!-- source: EN PDF p37; unit 450 -->

```text
python test.py
```

<!-- source: EN PDF p37; unit 451 -->

結果を以下に示します。

<!-- source: EN PDF p38; unit 452 -->

```text
model: resnet18
-----TOP 5-----
[812]: 0.999676 [class: space shuttle]
[404]: 0.000249 [class: airliner]
[657]: 0.000014 [class: missile]
[833]: 0.000009 [class: bullet train, bullet | submarine, pigboat, sub, U-boat]
[466]: 0.000009 [class: bullet train, bullet | submarine, pigboat, sub, U-boat]
```

<!-- source: EN PDF p38; unit 453 -->

#### 3\.4.5 RKNN-Toolkit Lite2 API の詳細な説明 {#345-rknn-toolkit-lite2-api-detailed-description}

<!-- source: EN PDF p38; unit 454 -->

この章では、RKNN-Toolkit Lite2 が提供するすべての API の使用方法を詳しく説明します。

<!-- source: EN PDF p38; unit 455 -->

##### 3\.4.5.1 RKNNLite の初期化と解放 {#3451-rknnlite-initialization-and-release}

<!-- source: EN PDF p38; unit 456 -->

RKNN-Toolkit Lite2 を使用する場合、ユーザーは RKNNLite() メソッドを呼び出して RKNNLite オブジェクトを初期化し、使用後にオブジェクトの rknn\_lite.release() メソッドを呼び出してリソースを解放する必要があります。

<!-- source: EN PDF p38; unit 457 -->

RKNNLite オブジェクトを初期化するときに、ユーザーは詳細なログ情報を出力するために、verbose パラメータとverbose\_file パラメータを設定できます。詳細パラメータは、詳細なログ情報を画面に出力するかどうかを指定します。 verbose\_file パラメータが設定されており、verbose パラメータ値が true の場合、ログ情報はこのパラメータで指定されたファイルにも書き込まれます。

<!-- source: EN PDF p38; unit 458 -->

コード例:

<!-- source: EN PDF p38; unit 459 -->

```text
# Output detailed log information to the screen and write it to the inference.log file
rknn_lite = RKNNLite(verbose=True, verbose_file='./inference.log')
# Only print detailed log information on the screen
rknn_lite = RKNNLite(verbose=True)
…
rknn_lite.release()
```

<!-- source: EN PDF p38; unit 460 -->

##### 3\.4.5.2 RKNN モデルのロード {#3452-loading-rknn-model}

<!-- source: EN PDF p38; unit 461 -->

| API | ロード\_rknn |
| --- | --- |
| 説明 | RKNN モデルをロードする |
| パラメータ | RKNN モデルへのパス |
| 戻る | 0: 成功を示す -1: 失敗を示す |

<!-- source: EN PDF p38; unit 462 -->

コード例:

<!-- source: EN PDF p38; unit 463 -->

```text
# Load the resnet18.rknn model from the current directory
ret = rknn_lite.load_rknn('./resnet_18.rknn')
```

<!-- source: EN PDF p38; unit 464 -->

##### 3\.4.5.3 init\_runtime の初期化 {#3453-initializing-the-init_runtime}

<!-- source: EN PDF p38; unit 465 -->

init\_runtime はモデル推論の前に呼び出す必要があります。

<!-- source: EN PDF p38; unit 466 -->

| API | 初期化\_ランタイム |
| --- | --- |
| 説明 | 実行環境を初期化する |
| パラメータ | core\_mask: NPU コア設定の仕様。 以下は、RKNNLite.NPU\_CORE\_AUTO:自動モードを参照する。 つまり、NPU - RKNNLite.NPU\_CORE\_0:NPU0コアで実行 - RKNNLite.NPU\_CORE\_1:NPU1コアで実行 - RKNNLite.NPU\_CORE\_2:NPU2コアで実行 - RKNNLite.NPU\_CORE\_1:RKNNLite.NPU\_CORE\_0:1: 同時にNPU0とNPU1コアの両方で実行 - RKNNLite.NPU\_CORE\_0\_1\_2: 同時にNPU0、NPU1、NPU2の両方で実行 - RKNNLite.NPU\_CORE\_ALL: すべてのnpuコアで実行 デフォルトの値はNPU\_CORE\_AUTO、 これは、デフォルトで自動スケジューリングモードが使用されます。 注意: このパラメータは、RK3576/RK3588 にのみ有効です |
| 戻る | 0: 成功を示す -1: 失敗を示す |

<!-- source: EN PDF p39; unit 468 -->

コード例:

<!-- source: EN PDF p39; unit 469 -->

```text
# to initialize the init_runtime
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_AUTO)
if ret != 0:
  print('Init runtime environment failed')
  exit(ret)
```

<!-- source: EN PDF p39; unit 470 -->

##### 3\.4.5.4 モデル推論 {#3454-model-inference}

<!-- source: EN PDF p39; unit 471 -->

| API | 推論 |
| --- | --- |
| 説明 | 指定された入力に対して推論を実行し、推論結果を返します。 |
| パラメータ | 入力: 出力データ(入力が4次元の場合、手動で4次元に拡大する必要があります) で読み込まれる画像など。 型はリストで、リストメンバーはndarrayです |
|  | data\_format: データ形式、タイプはリスト、各入力のオプション値「nhwc」、nchwは4次元入力のみ有効です。 デフォルト値は None です。 このパラメータが入力されていない場合は、4次元入力では、NHWCに従ってデータバッファを配置する必要があります。 非4次元入力の場合、モデル入力で必要な形式に応じてデータバッファを配置する必要があります。 このパラメータに入力したい場合、非4次元入力の場合は、モデル入力(nhwc または "nchw" で記入するかどうかにかかわらず)の形式に応じてデータバッファを配置する必要があります。 4次元入力の場合、このパラメータによって設定されたフォーマットに従ってデータバッファを配置する必要があります。 複数の入力モデルには、このパラメータで充填する際にすべての入力が含まれます。 |
| 戻る | 結果: Python リストのタイプで結果を推論し、そのメンバーは ndarray のタイプです |

<!-- source: EN PDF p39; unit 472 -->

例として分類を使用したモデル推論のコード例を以下に示します。

<!-- source: EN PDF p40; unit 473 -->

```text
# Get input data
img = cv2.imread('./space_shuttle_224.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img = np.expand_dims(img, 0)

# Inference
outputs = rknn_lite.inference(inputs=[img])

# Show the classification results
show_top5(outputs)
```

<!-- source: EN PDF p40; unit 474 -->

##### 3\.4.5.5 SDK バージョンのクエリ {#3455-query-sdk-version}

<!-- source: EN PDF p40; unit 475 -->

| API | \_SDK\_バージョンを取得 |
| --- | --- |
| 説明 | 実行時間、ドライバー、RKNNモデルのバージョン情報を取得します。 注:このインターフェイスを使用する前にモデルの読み込みとランタイム環境の初期化が完了する必要があります。 |
| パラメータ | なし |
| 戻る | sdk\_version: python 文字列の型で実行時間、ドライバー、RKNNモデルの情報を含む |

<!-- source: EN PDF p40; unit 476 -->

コード例:

<!-- source: EN PDF p40; unit 477 -->

```text
# Get SDK version information
……
sdk_version = rknn_lite.get_sdk_version()
……
```

<!-- source: EN PDF p40; unit 478 -->

以下に示すような情報を返します。

<!-- source: EN PDF p40; unit 479 -->

```text
==============================================
RKNN VERSION:
 API: 1.5.2 (71720f3fc@2023-08-21T09:29:52)
 DRV: 0.7.2
==============================================
```

<!-- source: EN PDF p40; unit 480 -->

##### 3\.4.5.6 モデルを実行するために利用可能なプラットフォームをクエリする {#3456-query-available-platform-for-running-model}

<!-- source: EN PDF p40; unit 481 -->

| API | リスト\_サポート\_ターゲット\_プラットフォーム |
| --- | --- |
| 説明 | 指定された RKNN モデルを実行できるチップ プラットフォームをクエリします |
| パラメータ | rknn\_model: RKNNモデルパス モデルパスが指定されていない場合、RKNN-Toolkit Lite2 がサポートしているチッププラットフォームはカテゴリで印刷されます。 |
| 戻る | support\_target\_platform: 実行できるチッププラットフォームを返します。 RKNNモデルパスが空であるか、存在しない場合は、 None が返されます。 |

<!-- source: EN PDF p40; unit 482 -->

コード例:

<!-- source: EN PDF p41; unit 483 -->

```text
rknn_lite.list_support_target_platform(rknn_model=’mobilenet_v1.rknn’)
```

<!-- source: EN PDF p41; unit 484 -->

結果を以下に示します。

<!-- source: EN PDF p41; unit 485 -->

```text
**************************************************
Target platforms filled in RKNN model: ['rk3566']
Target platforms supported by this RKNN model: ['RK3566', 'RK3568']
**************************************************
```

<!-- source: EN PDF p41; unit 486 -->

### 3\.5 行列乗算 API {#35-matrix-multiplication-api}

<!-- source: EN PDF p41; unit 487 -->

Matmul API は、Runtime によって提供される C API の別個のセットであり、NPU で行列乗算演算を実行するために使用されます (RV1103/RV1103B/RV1106/RV1106B/RK2118 はまだサポートしていません)。行列の乗算は線形代数における重要な演算です。操作は次のように定義されます。

<!-- source: EN PDF p41; unit 488 -->

C=AB、

<!-- source: EN PDF p41; unit 489 -->

ここで、A は M×K 行列、B は K×N 行列、C は M×N 行列です。

<!-- source: EN PDF p41; unit 490 -->

#### 3\.5.1 機能と使用法 {#351-features-and-usage}

<!-- source: EN PDF p41; unit 491 -->

Matmul API は、主に深層学習のパラメーター計算タスクに使用されます。たとえば、行列乗算は現在広く使用されている Transformer モデル構造の主要モジュール (セルフ アテンション メカニズムとフィードフォワード ニューラル ネットワーク層) で広範囲に使用されているため、行列乗算の効率は Transformer モデルの全体的なパフォーマンスにとって非常に重要です。次のような特徴があります。

<!-- source: EN PDF p41; unit 492 -->

効率的: Matmul API の最下層は、高性能と低消費電力の特性を持つ RKNPU を使用して実装されています。

<!-- source: EN PDF p41; unit 493 -->

柔軟性: RKNN モデルをロードする必要がなく、エッジ コンピューティングに一般的に使用される 3 つの入力データ型である int4、int8、float16 をサポートし、別個のメモリ割り当てインターフェイスまたは外部メモリを使用するメカニズムを提供し、ユーザーは行列の入出力メモリを管理および再利用できます。

<!-- source: EN PDF p41; unit 494 -->

#### 3\.5.2 Matmul API フローチャート {#352-matmul-api-flow-chart}

<!-- source: EN PDF p41; unit 495 -->

Matmul API の構造とインターフェイスはこのヘッダー ファイルにあるため、開発者はプログラムをコンパイルするときに rknn\_matmul\_api.h ヘッダー ファイルをインクルードする必要があります。

<!-- source: EN PDF p42; unit 496 -->

![オリジナル技術図(EN PDF p42)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p042-vector-01.webp)

<!-- source: EN PDF p42; unit 510 -->

図 3-6 基本的な Matmul API のフローチャート

<!-- source: EN PDF p42; unit 511 -->

Matmul API を使用する手順:

<!-- source: EN PDF p42; unit 512 -->

1\。コンテキストの作成: M、K、N、入力行列と出力行列のデータ型、入力行列と出力行列で使用されるデータ配置、その他の情報を含む rknn\_matmul\_info 構造体を設定し、rknn\_matmul\_create インターフェイスを呼び出してコンテキストを初期化します。初期化後、入力および出力行列テンソル情報を含む rknn\_matmul\_io\_attr 構造体ポインターを取得します。

<!-- source: EN PDF p43; unit 513 -->

2\。実行する NPU コアを指定します (マルチコア NPU チップ プラットフォームでのみ有効): rknn\_matmul\_set\_core\_mask を呼び出し、操作を実行する特定の NPU コアを指定するマスクを設定します。このインターフェイスを呼び出さないマルチコア NPU チップ プラットフォームのデフォルトの動作では、アイドル状態のコアが自動的に選択されます。

<!-- source: EN PDF p43; unit 514 -->

3\。行列 A、B、および C の量子化パラメータを設定します。rknn\_matmul\_set\_quant\_params を呼び出して、対応する行列量子化パラメータ値を含む rknn\_quant\_params 構造体を渡します。このインターフェイスを呼び出さないデフォルトの動作は、各行列のscale=1.0、zero\_point=0 です。

<!-- source: EN PDF p43; unit 515 -->

4\。入出力メモリの作成: rknn\_create\_mem インターフェイスを呼び出して、入出力行列テンソル情報のサイズに基づいてメモリを作成します。

<!-- source: EN PDF p43; unit 516 -->

5\。入力データの埋め込み：入力行列 A と B のデータを形状とデータ型に従って埋め込みます。また、量子化方法により量子化パラメータを設定します。

<!-- source: EN PDF p43; unit 517 -->

6\。入出力メモリの設定: 入出力メモリの設定: rknn\_matmul\_set\_io\_mem を呼び出して、データが埋め込まれた入力行列をコンテキストに記録します。出力メモリもコンテキストに記録されます。このインターフェイスは、メモリ アドレスを記録するだけでなく、設定されたレイアウトに従ってデータを再配置します。入力データを入力または更新した後に呼び出す必要があります。この動作は、ゼロコピー API の rknn\_set\_io\_mem インターフェイスとは異なります。

<!-- source: EN PDF p43; unit 518 -->

7\。行列乗算の実行: 入出力メモリを終了した後、rknn\_matmul\_run を呼び出して行列乗算を実行します。

<!-- source: EN PDF p43; unit 519 -->

8\。出力の処理：行列乗算を実行した後、設定されたレイアウトに従って出力メモリから結果を読み取ります。

<!-- source: EN PDF p43; unit 520 -->

9\。リソースの破棄: 実行後、rknn\_destroy\_mem および rknn\_matmul\_destroy を呼び出して、それぞれメモリ リソースとコンテキスト リソースを破棄します。

<!-- source: EN PDF p43; unit 521 -->

#### 3\.5.3 Matmul API の高度な使用法 {#353-advanced-usage-of-matmul-api}

<!-- source: EN PDF p43; unit 522 -->

コンテキストを作成するとき、ユーザーは rknn\_matmul\_info 構造体を設定する必要があります。行列乗算を実行するために使用される仕様情報を表します。これには、行列乗算のサイズ、入力行列と出力行列のデータ型とデータ レイアウトが含まれます。このうち、B\_layout と AC\_layout は、高パフォーマンスのデータ レイアウトを設定するために使用されます。特定の構造定義を次の表に示します。

<!-- source: EN PDF p43; unit 523 -->

表 3-3 rknn\_matmul\_info 構造体のメンバー

<!-- source: EN PDF p43; unit 524 -->

| メンバー | データ型 | 説明 |
| --- | --- | --- |
| M | int32\_t | 行列 A の行数 |
| K | int32\_t | 行列 A の列数 |
| N | int32\_t | 行列 B の列数 |
| 型 号 | rknn\_matmul\_type の一覧 | 入力と出力の行列のデータタイプ: RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32: 行列AとBはflo16タイプで、行列Cはflo32タイプです。 RKNN\_INT8\_MM\_INT8\_TO\_INT32: 行列AとBが型int8のインテットであり、行列Cはint32型です。 RKNN\_INT8\_MM\_INT8\_TO\_INT8: 行列A、B、Cが型int8のインテグレーション; RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT16: 行列A、B、Cが型floAT16のインテグレーション RKNN\_FLOAT16\_MM\_INT8\_TO\_FLOAT32: 行列Aはfloat16で、行列Bはint8で、行列Cはflo32です。 RKNN\_FLOAT16\_MM\_INT8\_TO\_FLOAT16: 行列Aは、float16型で、行列Bはint8型で、行列Cはflo16型です。 RKNN\_FLOAT16\_MM\_INT4\_TO\_FLOAT32:行列Aはfloat16で、行列Bはint4で、行列Cはfloat32です。 RKNN\_FLOAT16\_MM\_INT4\_TO\_FLOAT16: 行列Aはタイプfloat16、行列Bは型int4であり、行列Cはflo16です。 RKNN\_INT8\_MM\_INT8\_TO\_FLOAT32:行列AとBはint8タイプで、行列Cはflo32タイプです。 RKNN\_INT4\_MM\_INT4\_TO\_INT16: 行列AとBがint4タイプであることを示す、行列Cはint16タイプである; RKNN\_INT8\_MM\_INT4\_TO\_INT32: 行列Aは型int8で、型Bはint4であり、行列Cはint32型である |
| レイアウト | ドット16\_t | マトリックスBでデータがどのように配置されるか。 RKNN\_MM\_LAYOUT\_NORM: 行列Bは、元の形状に応じて配置されます。つまり、KxNの形状; RKNN\_MM\_LAYOUT\_NATIVE: 行列Bは、高性能形状に応じて配置されます。 RKNN\_MM\_LAYOUT\_TP\_NORM: 行列Bがトランスポーズ後の形状に応じて配置されていることを示します。つまり、NxKの形状 |
| B _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ | ドット16\_t | 行列Bの量子化方式の型 RKNN\_QUANT\_TYPE\_PER\_LAYER\_SYM: 行列Bは、Per-Layerメソッドに応じて対称的に定量化されます。 RKNN\_QUANT\_TYPE\_PER\_LAYER\_ASYM: 行列Bは、Per-Layerメソッドに従って非対称的に定量化されます。 RKNN\_QUANT\_TYPE\_PER\_CHANNEL\_SYM: 行列Bは、Per-Channelモードに応じて対称的に定量化されます。 RKNN\_QUANT\_TYPE\_PER\_CHANNEL\_ASYM: 行列Bは、Per-Channelメソッドに従って非対称的に定量化されます。 RKNN\_QUANT\_TYPE\_PER\_GROUP\_SYM: 表現行列Bは、Per-Groupメソッドに応じて対称的に定量化されます。 RKNN\_QUANT\_TYPE\_PER\_GROUP\_ASYM: Matrix Bは、Per-Groupメソッドに従って非対称的に定量化されます。 |
| レイアウト | ドット16\_t | 数学AとCのためにデータが配置される方法。 RKNN\_MM\_LAYOUT\_NORM: オリジナルの形状に応じてAとCをマトリックスするインテージ。 RKNN\_MM\_LAYOUT\_NATIVE: 高性能形状で配置されたマトリクスAとCを表します。仕様は3.5.4を参照できます。 |
| 型 号: 型 号 | ドット16\_t | 数学AとCのためにデータが配置される方法。 RKNN\_MM\_LAYOUT\_NORM: 元の形状に応じてAとCをマトリックス化したインテージ。 RKNN\_MM\_LAYOUT\_NATIVE: 高性能形状で配置されたマトリクスAとCを表します |
| iommu\_domain\_id ディレクティブ | int32\_t | 行列のコンテキストが横たわる IOMMU アドレス空間ドメインのインデックス。 IOMMUアドレス空間は、コンテキスト1対1に対応するため、各IOMMUアドレス空間のサイズは4GBです。 このパラメータは、主に、Matrices A、B、Cのパラメーター仕様が大きい場合で使用され、特定のドメインのNPUによって割り当てられたメモリは4GBを超えており、別のドメインに切り替える必要があります。 |
| グループ\_size | ドット16\_t | グループ化が有効になっているときのみ、グループ内の要素の数が影響します。 |
| 予約済み | int8\_t[] | 予約済みフィールド |

<!-- source: EN PDF p45; unit 527 -->

行列 A の元の形状は MxK、行列 B の元の形状は KxN、行列 C の元の形状は MxN です。

<!-- source: EN PDF p46; unit 528 -->

##### 3\.5.3.1 指定された量子化パラメータによる行列の乗算 {#3531-matrix-multiplication-with-specified-quantization-parameters}

<!-- source: EN PDF p46; unit 529 -->

行列積の高ビット データを量子化パラメータに従って低ビット データに量子化する必要がある場合 (たとえば、行列 A と B が int8 型で、行列 C が int8 型である場合)、行列の量子化パラメータを設定する必要があります。量子化パラメータは、scale と zero\_point で構成されます。rknn\_quant\_params を使用します。 この構造は、行列 A および C の量子化パラメータが rknn\_matmul\_set\_quant\_params インターフェイスを通じて設定されることを示します。量子化パラメータが正常に設定されると、チャネルごとの量子化モードで行列 B の量子化パラメータを rknn\_matmul\_get\_quant\_params インターフェイスを通じて読み取ることができます。 rknn\_quant\_params データ構造定義を次の表に示します。

<!-- source: EN PDF p46; unit 530 -->

表 3-4 rknn\_quant\_params 構造体の定義

<!-- source: EN PDF p46; unit 531 -->

| メンバー | データ型 | 説明 |
| --- | --- | --- |
| 名前 | 文字[] | マトリックスの名前 |
| スケール | フロート\* | 量子化パラメータスケール配列の先頭アドレス |
| スケール\_len | int32\_t | 量子化パラメータスケール配列の長さ |
| zp | int32\_t\* | 量子化パラメータzero\_point配列の先頭アドレス |
| zp\_len | int32\_t | 量子化パラメータの zero\_point 配列の長さ |

<!-- source: EN PDF p46; unit 532 -->

Matmul の量子化方法には、Per-Layer、Per-Channel、Per-Group の 3 種類があり、量子化パラメータは次のとおりです。

<!-- source: EN PDF p46; unit 533 -->

レイヤーごとの方法:scale 配列と zp 配列の長さは 1 です。

<!-- source: EN PDF p46; unit 534 -->

チャネルごとの方法:scale 配列と zp 配列の長さは N です。

<!-- source: EN PDF p46; unit 535 -->

グループごとのモード:scale 配列と zp 配列の長さは N\*K/group\_size で、各グループの要素の数は group\_size で指定され、同じグループ内の要素は同じ量子化パラメータ group\_size を共有します。

<!-- source: EN PDF p46; unit 536 -->

量子化には対称量子化と非対称量子化の2種類があり、対称量子化はzpがすべて0になることを意味し、非対称量子化はzpがすべて0ではないことを意味します。

<!-- source: EN PDF p47; unit 537 -->

##### 3\.5.3.2 動的形状入力の行列乗算 {#3532-matrix-multiplication-of-dynamic-shape-input}

<!-- source: EN PDF p47; unit 538 -->

![オリジナル技術図(EN PDF p47)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p047-vector-01.webp)

<!-- source: EN PDF p47; unit 554 -->

図 3-7 動的形状入力のための Matmul API 呼び出しプロセス

<!-- source: EN PDF p47; unit 555 -->

動的形状入力のための Matmul API の使用の流れを上図に示します。動的シェイプ Matmul API を使用する場合と基本的な Matmul API を使用する場合のプロセスの違いは次のとおりです。

<!-- source: EN PDF p47; unit 556 -->

1\。コンテキストを作成します。形状の数と必要な形状を構成し、入力行列と出力行列のデータ型、入力行列と出力行列で使用されるデータ配置、その他の情報が含まれる rknn\_matmul\_info 構造体を設定します。動的形状 Matmul インターフェイス パラメーター rknn\_matmul\_info の M、K、および N を設定する必要がないことに注意してください。次に、rknn\_matmul\_create\_dynamic\_shape インターフェイスを呼び出してコンテキストを初期化します。初期化後、

<!-- source: EN PDF p48; unit 557 -->

rknn\_matmul\_io\_attr 構造体配列。すべての形状構成における入力および出力行列テンソル情報が含まれます。

<!-- source: EN PDF p48; unit 558 -->

2\。入出力メモリの作成: まず、rknn\_matmul\_io\_attr 構造体配列から最大 Tensor サイズを取得し、rknn\_create\_mem インターフェイスを呼び出し、最大入出力行列 Tensor サイズを使用してメモリを作成します。

<!-- source: EN PDF p48; unit 559 -->

3\。入力形状を設定する: rknn\_matmul\_set\_dynamic\_shape インターフェイスを呼び出し、rknn\_matmul\_shape ポインターを渡すことによって、現在の推論プロセスで使用される形状を設定します。

<!-- source: EN PDF p48; unit 560 -->

4\。入出力メモリの設定: rknn\_matmul\_set\_io\_mem を呼び出して、データが埋め込まれた入力行列をコンテキストに記録します。出力メモリもコンテキストに記録されます。渡された rknn\_tensor\_mem\* パラメータは以前に作成した最大サイズの入出力メモリ、rknn\_matmul\_tensor\_attr\* パラメータは現在の形状に対応する行列属性情報です。

<!-- source: EN PDF p48; unit 561 -->

#### 3\.5.4 高パフォーマンスのためのデータ レイアウト {#354-the-data-layout-for-high-performance}

<!-- source: EN PDF p48; unit 562 -->

NPU は専用のハードウェア アーキテクチャであるため、MxK および KxN の元の形状データを読み取るのは最も効率的ではありません。同様に、MxN 形状の C 行列を記述することは最も効率的ではありません。ユーザーは特別なデータ配置方法を使用して、より効率的な結果を達成し、高いパフォーマンスを実現できます。 AC\_layout パラメーターは、行列 A および C が高性能データ レイアウトを使用するかどうかを制御し、B\_layout パラメーターは行列 B が高性能データ レイアウトを使用するかどうかを制御します。

<!-- source: EN PDF p48; unit 563 -->

行列 A の元の形状が MxK であると仮定すると、行列 B は KxN、行列 C は MxN になります。必要なデータ レイアウトは次のとおりです。

<!-- source: EN PDF p48; unit 564 -->

1\。 AC\_layout=RKNN\_MM\_LAYOUT\_NORM および B\_layout=RKNN\_MM\_LAYOUT\_NORM の場合、行列 A の形状は [M,K]、行列 B の形状は [K,N]、行列 C の形状は [M,N] になります。

<!-- source: EN PDF p48; unit 565 -->

2\。 AC\_layout=RKNN\_MM\_LAYOUT\_NATIVE および B\_layout=RKNN\_MM\_LAYOUT\_NATIVE の場合、異なるチップ プラットフォームおよびデータ型での行列 A、B、および C の高性能データは次の表に配置されます (表内の除算結果は切り上げられ、余分な部分は 0 で埋められます)。

<!-- source: EN PDF p48; unit 566 -->

3\。 B\_layout=RKNN\_MM\_LAYOUT\_NORM と B\_layout=RKNN\_MM\_LAYOUT\_TP\_NORM の違いは、前者の行列 B は [K,N] の形状であり、後者の行列 B は [N,K] の形状であり、後者の方が実行効率が高いことです。

<!-- source: EN PDF p49; unit 567 -->

表 3-5 個々のチップ プラットフォーム マトリックス A、B、および C の高性能形状

<!-- source: EN PDF p49; unit 568 -->

| 形状 | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| A(int4) | サポートされていない | サポートされていない | [K/32,M,32] | [K/32,M,32] |
| B(int4) | サポートされていない | サポートされていない | [N/64,K/32,64,32]\* | [N/64,K/32,64,32] |
| C(int16) | サポートされていない | サポートされていない | [N/8,M,8] | [N/8,M,8] |
| A(int8) | [K/16,M,16] | [K/8, M, 8] | [K/16,M,16] | [K/16,M,16] |
| B(int8) | [N/16,K/32,16,32] | [N/16,K/32,16,32] | [N/32,K/32,32,32]\* | [N/32,K/32,32,32] |
| C(int32) | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] |
| A(float16) | [K/8,M,8] | [K/4,M,4] | [K/8,M,8] | [K/8,M,8] |
| B(float16) | [N/8,K/32,8,32] | [N/8,K/16,8,16] | [N/16,K/32,16,32] | [N/16,K/32,16,32] |
| C(float32) | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] | [N/4,M,4] |

<!-- source: EN PDF p49; unit 569 -->

注記

<!-- source: EN PDF p49; unit 570 -->

上記表のデータは、AとB(AとBは同じデータタイプ)と同じタイプにまとめられます。 RK3576/RV1126Bは「異なる型」入力をサポートしています。つまり、AとBが異なるデータタイプを持つようにし、入力の「異なる型」の場合、Bの高性能データアレンジは、C型に対応する「同じ型」ケースのBと同じです。 例えば、A が型 int4 の場合、B は type float16 で、C は type float32 の場合には B の高性能データのデータ配列は [N/16,K/32,16,32] です。 'rknn\_B\_normal\_layout\_to\_native\_layout' インターフェイスは、B の元の形状を高性能な配列に変換する機能を提供します。

<!-- source: EN PDF p49; unit 571 -->

RK3566/RK3568プラットフォームとint8データタイプを例にすると、行列Aの要素関係は[M,K]から[K/8,M,8]に変わっていました。以下の図で示されています:

<!-- source: EN PDF p50; unit 572 -->

![オリジナル技術図(EN PDF p50)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p050-vector-01.webp)

<!-- source: EN PDF p50; unit 581 -->

図3-8 int8型行列Aの[M,K]から[K/8,M,8]への要素対応図

<!-- source: EN PDF p50; unit 582 -->

行列 A の (i, j) 番目の要素に対応するデータは Di, j です。左側の図は、shape=[M,K] の行列で、右側の図の各部分行列は、上から下に、shape=[M,8] を持ち、合計で K/8 個の部分行列があります。

<!-- source: EN PDF p50; unit 583 -->

行列 A または C を元の形状から高性能形状に変換するコード例は次のとおりです。

<!-- source: EN PDF p50; unit 584 -->

```text
template <typename Ti, typename To>
void norm_layout_to_perf_layout(Ti *src, To *dst, int32_t M, int32_t K, int32_t subK)
{
  int outter_size = (int)std::ceil(K * 1.0f / subK);
  for (int i = 0; i < outter_size; i++)
  {
    for (int m = 0; m < M; m++)
    {
      for (int j = 0; j < subK; j++)
      {
        int ki = i * subK + j;
        if (ki >= K)
        {
          dst[i * M * subK + m * subK + j] = 0;
        }
        else
        {
          dst[i * M * subK + m * subK + j] = src[m * K + ki];
        }
      }
    }
  }
}
```

<!-- source: EN PDF p51; unit 586 -->

RK3566/RK3568プラットフォームをベースに、[K, N]から[N/16, K/32, 16, 32]までのデータ型が変換された行列Bの要素対応を以下に示します。

<!-- source: EN PDF p51; unit 587 -->

![オリジナル技術図(EN PDF p51)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p051-vector-01.webp)

<!-- source: EN PDF p51; unit 595 -->

図3-9 int8型行列Bを[K, N]から[N/16, K/32, 16, 32]に変換した要素対応図

<!-- source: EN PDF p51; unit 596 -->

行列 B の (i, j) 要素に対応するデータは Di, j です。左の図は、shape=[K, N] の行列で、右の図の各小さな立方体は、shape=[K/32,16,32] です。上から下まで合計 N/16 個あります。

<!-- source: EN PDF p51; unit 597 -->

行列 B を元の形状から高性能な形状に変換するサンプル コードは次のとおりです。

<!-- source: EN PDF p51; unit 598 -->

```text
template <typename Ti, typename To>
void norm_layout_to_native_layout(Ti *src, To *dst, int32_t K, int32_t N, int32_t subN, int32_t subK)
{
  int N_remain = (int)std::ceil(N * 1.0f / subN);
  int K_remain = (int)std::ceil(K * 1.0f / subK);
  for (int i = 0; i < N_remain; i++)
  {
    for (int j = 0; j < K_remain; j++)
    {
      for (int n = 0; n < subN; n++)
      {
        int ni = i * subN + n;
        for (int k = 0; k < subK; k++)
        {
          int ki = j * subK + k;
          if (ki < K && ni < N)
          {
            dst[((i * K_remain + j) * subN + n) * subK + k] = src[ki * N + ni];
          }
          else
          {
            dst[((i * K_remain + j) * subN + n) * subK + k] = 0;
          }
        }
      }
    }
  }
}
```

<!-- source: EN PDF p52; unit 600 -->

注記

<!-- source: EN PDF p52; unit 601 -->

完全な Matmul API サンプル コードは、このリンクから参照できます。 https://github.com/airockchip/rknn-toolkit2/tre e/master/rknpu2/examples/rknn\_matmul\_api\_demo

<!-- source: EN PDF p52; unit 602 -->

##### 3\.5.4.1 行列仕様の制限 {#3541-matrix-specification-restrictions}

<!-- source: EN PDF p52; unit 603 -->

Matmul API は NPU ベースのハードウェア アーキテクチャ実装であり、ハードウェア仕様の影響を受けます。パラメータには次の制限があります。

<!-- source: EN PDF p52; unit 604 -->

AC\_layout と B\_layout は独立して設定できます。RKNN\_MM\_LAYOUT\_NORM または RKNN\_MM\_LAYOUT\_TP\_NORM は、AC\_layout および B\_layout ですべてのハードウェアプラットフォームでサポートされ、RKNN\_MM\_LAYOUT\_TP\_NORM は、RK3566/RK3568 以外のすべてのプラットフォームでサポートされています。

<!-- source: EN PDF p52; unit 605 -->

MATMUL インターフェイスは、さまざまな入出力データ ビット幅をサポートしており、各プラットフォームでサポートされている行列データ型を次の表にまとめています。

<!-- source: EN PDF p52; unit 606 -->

表 3-6 Matmul インターフェースでサポートされる行列 A、B、および C のデータ型

<!-- source: EN PDF p52; unit 607 -->

| シリアル番号 | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| 1 | RKNN\_INT8\_MM\_INT8\_TO\_INT32 | RKNN\_INT8\_MM\_INT8\_TO\_INT32 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT16 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT16 |
| 2 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32 | RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32 |
| 3 |  |  | RKNN\_INT8\_MM\_INT8\_TO\_INT32 | RKNN\_INT8\_MM\_INT8\_TO\_INT32 |
| 4 |  |  | RKNN\_FLOAT16\_MM\_INT8\_TO\_FLOAT32 | RKNN\_INT8\_MM\_INT8\_TO\_FLOAT32 |
| 5 |  |  | RKNN\_FLOAT16\_MM\_INT4\_TO\_FLOAT16 | RKNN\_INT8\_MM\_INT8\_TO\_INT8 |
| 6 |  |  | RKNN\_FLOAT16\_MM\_INT4\_TO\_FLOAT32 | RKNN\_INT4\_MM\_INT4\_TO\_INT16 |
| 7 |  |  | RKNN\_INT8\_MM\_INT4\_TO\_INT32 |  |

<!-- source: EN PDF p52; unit 608 -->

float16 浮動小数点形式は、IEEE-754 標準に従います。特定のフォーマットIEEE-754ハーフを参照してください。

<!-- source: EN PDF p53; unit 609 -->

K と N の制限サイズは次のとおりです。

<!-- source: EN PDF p53; unit 610 -->

表 3-7 各チップ プラットフォームの K および N のサイズ制限

<!-- source: EN PDF p53; unit 611 -->

|  | RK3562 | RK3566/RK3568 | RK3576/RV1126B | RK3588 |
| --- | --- | --- | --- | --- |
| Kサイズ制限(int4) | サポートされていません | サポートされていません | \* | 32 整列 |
| Kサイズ制限(int8) | K &lt;= 10240 および K mod 32 = 0 | K &lt;= 10240 および K mod 32 = 0 | 32 整列 | 32 整列 |
| Kサイズ制限(float16) | K &lt;= 10240 および K mod 32 = 0 | K &lt;= 10240 および K mod 32 = 0 | 32 整列 | 32 整列 |
| Nサイズ制限(int4) | サポートされていません | サポートされていません | \* | N &lt;= 8192 および N のmod 64 = 0 |
| Nサイズ制限(int8) | N &lt;= 4096 と N のMOD 16 = 0 | N &lt;= 4096 と N のMOD 16 = 0 | N &lt;= 4096 と N のモジュール 32 = 0 | N &lt;= 4096 と N のモジュール 32 = 0 |
| Nサイズ制限(float16) | N &lt;= 4096 と N のMOD 16 = 0 | N &lt;= 4096 と N のMOD 16 = 0 | N &lt;= 4096 と N のモジュール 32 = 0 | N &lt;= 4096 と N のモジュール 32 = 0 |

<!-- source: EN PDF p53; unit 612 -->

注記

<!-- source: EN PDF p53; unit 613 -->

\* は、サイズとアライメントの制限が、同じプラットフォーム上のデータ型 A に対応する B の制限と同じであることを示します。たとえば、RKNN\_FLOAT16\_MM\_INT4\_TO\_FLOAT32 組み合わせタイプ B には、RKNN\_FLOAT16\_MM\_FLOAT16\_TO\_FLOAT32 組み合わせと同じサイズとアライメント制限があります。

<!-- source: EN PDF p53; unit 614 -->

RK3588 のため:

<!-- source: EN PDF p53; unit 615 -->

K &gt; 8192 の場合、B データは T セグメントに分割されます。

<!-- source: EN PDF p53; unit 616 -->

```text
int T = std::ceil(K / 8192);
```

<!-- source: EN PDF p53; unit 617 -->

例: 通常のレイアウト -&gt; ネイティブ レイアウト K = 20488、N = 4096、T = 3、データは 3 つのセグメントに分割されます。

<!-- source: EN PDF p53; unit 618 -->

```text
subN = rknn_matmul_io_attr.B.dims[2];
subK = rknn_matmul_io_attr.B.dims[3];
```

<!-- source: EN PDF p53; unit 619 -->

変換時の K,N の形状、

<!-- source: EN PDF p53; unit 620 -->

```text
                     (8196, 4096) (4096 / subN, 8196 / subK, subN, subK)
 (K, N) = (20488, 4096)->(8196, 4096)->(4096 / subN, 8196 / subK, subN, subK)
         normal layout (4096, 4096) (4096 / subN, 4096 / subK, subN, subK)
                   T normal layout T native layout
```

<!-- source: EN PDF p54; unit 621 -->

直接データ変換するには、rknn\_B\_normal\_layout\_to\_native\_layout インターフェイスを使用することをお勧めします。

<!-- source: EN PDF p54; unit 622 -->

RK3576/RV1126B のため:

<!-- source: EN PDF p54; unit 623 -->

K &gt; 4096 の場合、B データは T セグメントに分割されます。

<!-- source: EN PDF p54; unit 624 -->

```text
int T = std::ceil(K / 4096);
```

<!-- source: EN PDF p54; unit 625 -->

例: 通常のレイアウト -&gt; ネイティブ レイアウト K = 10240、N = 2048、T = 3、データは 3 つのセグメントに分割されます。

<!-- source: EN PDF p54; unit 626 -->

```text
subN = rknn_matmul_io_attr.B.dims[2];
subK = rknn_matmul_io_attr.B.dims[3];
```

<!-- source: EN PDF p54; unit 627 -->

変換時の K,N の形状、

<!-- source: EN PDF p54; unit 628 -->

```text
                        (4096, 2048) (2048 / subN, 4096 / subK, subN, subK)
(K, N) = (10240, 2048) -> (4096, 2048) -> (2048 / subN, 4096 / subK, subN, subK)
        normal layout (2048, 2048) (2048 / subN, 2048 / subK, subN, subK)
                     T normal layout T native layout
```

<!-- source: EN PDF p54; unit 629 -->

直接データ変換するには、rknn\_B\_normal\_layout\_to\_native\_layout インターフェイスを使用することをお勧めします。

<!-- source: EN PDF p54; unit 630 -->

## 4 例 {#4-example}

<!-- source: EN PDF p54; unit 631 -->

RKNN は、MobileNet、YOLOv5 などのさまざまなモデルの例を提供します。コード プロジェクトは、https://github.com/airockchip/rknn\_model\_zoo/tree/main/examples ディレクトリにあります。

<!-- source: EN PDF p54; unit 632 -->

以下の操作は、コンダ環境のRK3588 Linuxプラットフォーム、Ubuntu22.04とPython3.8を例として取ります。開発環境のインストールについては、第2章を参照してください。他のプラットフォームの展開プロセスについては、&lt;Rockchip\_RKNPU\_Quick\_Start\_RKNN\_SDK&gt;を参照してください。

<!-- source: EN PDF p54; unit 633 -->

### 4\.1 モデルの導入例: MobileNet {#41-model-deployment-example-mobilenet}

<!-- source: EN PDF p54; unit 634 -->

この章では、MobileNet モデルの展開を例として、モデルの変換、ボードでのモデルの実行、モデルの評価、およびモデル ボードの展開を迅速に開始する方法を紹介します。

<!-- source: EN PDF p54; unit 635 -->

#### 4\.1.1 モデル変換 {#411-model-conversion}

<!-- source: EN PDF p54; unit 636 -->

1\。 rknn\_model\_zoo/examples/mobilenet/python ディレクトリに切り替えます。

<!-- source: EN PDF p54; unit 637 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p54; unit 638 -->

2\。モデル変換を実行し、画像推論を実行します。

<!-- source: EN PDF p54; unit 639 -->

```text
python mobilenet.py --model ../model/mobilenetv2-12.onnx --target rk3588
```

<!-- source: EN PDF p54; unit 640 -->

このコマンドを実行すると、モデルはコンピューター シミュレーター上で推論を実行します。変換されたモデルは、デフォルトでパス rknn\_model\_zoo/examples/mobilenet/model/mobilenet\_v2.rknn に保存されます。

<!-- source: EN PDF p55; unit 641 -->

#### 4\.1.2 デバイスで実行されるモデル {#412-model-running-with-device}

<!-- source: EN PDF p55; unit 642 -->

1\。 rknn\_model\_zoo/examples/mobilenet/python ディレクトリに切り替えます。

<!-- source: EN PDF p55; unit 643 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p55; unit 644 -->

2\。デバイス上でモデルを実行します。

<!-- source: EN PDF p55; unit 645 -->

```text
python mobilenet.py --target rk3588 --npu_device_test
```

<!-- source: EN PDF p55; unit 646 -->

このコマンドを実行すると、モデルはデバイス上で推論を実行します。

<!-- source: EN PDF p55; unit 647 -->

出力は次のとおりです。

<!-- source: EN PDF p55; unit 648 -->

```text
-----TOP 5-----
[494] score=0.99 class="n03017168 chime, bell, gong"
[469] score=0.00 class="n02939185 caldron, cauldron"
[653] score=0.00 class="n03764736 milk can"
[747] score=0.00 class="n04023962 punching bag, punch bag, punching ball, punchball"
[505] score=0.00 class="n03063689 coffeepot"
```

<!-- source: EN PDF p55; unit 649 -->

#### 4\.1.3 モデルの評価 {#413-model-evaluation}

<!-- source: EN PDF p55; unit 650 -->

RKNN は、RKNN モデルの最適化と展開を支援するために、(シミュレーターおよびオンデバイスの) 精度評価、時間のかかる評価、およびメモリ評価機能を提供します。

<!-- source: EN PDF p55; unit 651 -->

##### 4\.1.3.1 精度評価 {#4131-accuracy-evaluation}

<!-- source: EN PDF p55; unit 652 -->

1\。 rknn\_model\_zoo/examples/mobilenet/python ディレクトリに切り替えます。

<!-- source: EN PDF p55; unit 653 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p55; unit 654 -->

2\。モデルの精度分析を実行します。

<!-- source: EN PDF p55; unit 655 -->

```text
python mobilenet.py --target rk3588 --accuracy_analysis --npu_device_test
```

<!-- source: EN PDF p55; unit 656 -->

モデル精度分析の出力結果は次のとおりです。

<!-- source: EN PDF p55; unit 657 -->

```text
# simulator_error: calculate the output error of each layer of the simulator (compared to the 'golden' value).
# entire: output error of each layer between 'golden' and 'simulator', these errors will accumulate layer by layer.
# single: single-layer output error between 'golden' and 'simulator', can better reflect the single-layer accuracy of the simulator.
layer_name simulator_error
                  entire single
                cos euc cos euc
---------------------------------------------------------------
...
[Conv] 464 0.99202 | 4.1079 0.99998 | 0.1981
[Conv] output_conv 0.99308 | 13.235 0.99992 | 1.4133
[Reshape] output_int8 0.99308 | 13.235 0.99993 | 1.3043
[exDataConvert] output 0.99308 | 13.235 0.99993 | 1.3043

# runtime_error: calculate the output error of each layer of the runtime.
# entire: output error of each layer between 'golden' and 'runtime', these errors will accumulate layer by layer.
# single_sim: single-layer output error between 'simulator' and 'runtime', can better reflect the single-layer accuracy of runtime.
layer_name runtime_error
                  entire single_sim
                cos euc cos euc
---------------------------------------------------------------
...
[Conv] 464 0.99210 | 4.2718 1.00000 | 0.0
[Conv] output_conv 0.99203 | 14.847 1.00000 | 0.2007
[Reshape] output_int8
[exDataConvert] output 0.99203 | 14.847 1.00000 | 0.0
```

<!-- source: EN PDF p56; unit 659 -->

##### 4\.1.3.2 時間のかかる評価 {#4132-time-consuming-evaluation}

<!-- source: EN PDF p56; unit 660 -->

1\。 rknn\_model\_zoo/examples/mobilenet/python ディレクトリに切り替えます。

<!-- source: EN PDF p56; unit 661 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p56; unit 662 -->

2\。時間のかかるモデルの評価を実行します。

<!-- source: EN PDF p56; unit 663 -->

```text
python mobilenet.py --target rk3588 --eval_perf
```

<!-- source: EN PDF p56; unit 664 -->

時間のかかるモデル評価の出力結果は次のとおりです。

<!-- source: EN PDF p56; unit 665 -->

```text
---------------------------------------------------------------
    Network Layer Information Table
---------------------------------------------------------------
ID OpType DataType Target Time(us) ...
---------------------------------------------------------------
1 InputOperator UINT8 CPU 17
2 ConvClip UINT8 NPU 331
3 ConvClip INT8 NPU 429
4 Conv INT8 NPU 292
....
55 Conv INT8 NPU 374
56 Reshape INT8 CPU 61
57 OutputOperator INT8 CPU 11
---------------------------------------------------------------
Total Operator Elapsed Per Frame Time(us): 12631
Total Memory Read/Write Per Frame Size(KB): 10563
---------------------------------------------------------------

---------------------------------------------------------------
    Operator Time Consuming Ranking Table
---------------------------------------------------------------
OpType CallNumber ... NPUTime(us) TotalTime(us) TimeRatio(%)
---------------------------------------------------------------
ConvClip 35 8436 8436 66.79%
Conv 9 2093 2093 16.57%
ConvAdd 10 2013 2013 15.94%
Reshape 1 0 61 0.48%
InputOperator 1 0 17 0.13%
OutputOperator 1 0 11 0.09%
---------------------------------------------------------------
```

<!-- source: EN PDF p57; unit 667 -->

##### 4\.1.3.3 メモリの評価 {#4133-memory-evaluation}

<!-- source: EN PDF p57; unit 668 -->

1\。 rknn\_model\_zoo/examples/mobilenet/python ディレクトリに切り替えます。

<!-- source: EN PDF p57; unit 669 -->

```text
cd rknn_model_zoo/examples/mobilenet/python
```

<!-- source: EN PDF p57; unit 670 -->

2\。モデルのメモリ評価を実行します。

<!-- source: EN PDF p57; unit 671 -->

```text
python mobilenet.py --target rk3588 --eval_memory
```

<!-- source: EN PDF p57; unit 672 -->

モデルメモリ評価の出力結果は以下のとおりです。

<!-- source: EN PDF p57; unit 673 -->

```text
---------------------------------------------------------------
    Network Layer Information Table
---------------------------------------------------------------
ID OpType DataType Target Time(us) ...
---------------------------------------------------------------
1 InputOperator UINT8 CPU 17
2 ConvClip UINT8 NPU 331
3 ConvClip INT8 NPU 429
4 Conv INT8 NPU 292
....
55 Conv INT8 NPU 374
56 Reshape INT8 CPU 61
57 OutputOperator INT8 CPU 11
---------------------------------------------------------------
Total Operator Elapsed Per Frame Time(us): 12631
Total Memory Read/Write Per Frame Size(KB): 10563
---------------------------------------------------------------

---------------------------------------------------------------
    Operator Time Consuming Ranking Table
---------------------------------------------------------------
OpType CallNumber ... NPUTime(us) TotalTime(us) TimeRatio(%)
---------------------------------------------------------------
ConvClip 35 8436 8436 66.79%
Conv 9 2093 2093 16.57%
ConvAdd 10 2013 2013 15.94%
Reshape 1 0 61 0.48%
InputOperator 1 0 17 0.13%
OutputOperator 1 0 11 0.09%
---------------------------------------------------------------
```

<!-- source: EN PDF p57; unit 674 -->

#### 4\.1.4 デバイスへのモデルの展開 {#414-model-deployment-on-the-device}

<!-- source: EN PDF p57; unit 675 -->

1\。 rknn\_model\_zoo プロジェクトの下の build-linsx.sh スクリプトで gcc クロスコンパイラー パスを指定します。

<!-- source: EN PDF p57; unit 676 -->

```text
GCC_COMPILER=~/opts/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu
```

<!-- source: EN PDF p57; unit 677 -->

gcc クロスコンパイラーのダウンロードとインストール方法については、&lt;Rockchip\_RKNPU\_Quick\_Start\_RKNN\_SDK&gt; を参照してください。

<!-- source: EN PDF p58; unit 678 -->

. . 編集者

<!-- source: EN PDF p58; unit 679 -->

```text
cd rknn_model_zoo
./build-linux.sh -t rk3588 -a aarch64 -d mobilenet
```

<!-- source: EN PDF p58; unit 680 -->

3\。実行可能ファイルをボードにプッシュします。

<!-- source: EN PDF p58; unit 681 -->

```text
adb push install/rk3588_linux_aarch64/rknn_mobilenet_demo /userdata/
```

<!-- source: EN PDF p58; unit 682 -->

4\。デバイス上でモデルを実行します。

<!-- source: EN PDF p58; unit 683 -->

```text
adb shell

cd /userdata/rknn_mobilenet_demo
export LD_LIBRARY_PATH=./lib
./rknn_mobilenet_demo model/mobilenet_v2.rknn model/bell.jpg
```

<!-- source: EN PDF p58; unit 684 -->

出力は次のとおりです。

<!-- source: EN PDF p58; unit 685 -->

```text
-----TOP 5-----
[494] score=0.993227 class=n03017168 chime, bell, gong
[469] score=0.002560 class=n02939185 caldron, cauldron
[747] score=0.000466 class=n04023962 punching bag, punch bag, punching ball, punchball
[792] score=0.000466 class=n04208210 shovel
[618] score=0.000405 class=n03633091 ladle
```

<!-- source: EN PDF p58; unit 686 -->

### 4\.2 モデルの導入例: YOLOv5 {#42-model-deployment-example-yolov5}

<!-- source: EN PDF p58; unit 687 -->

#### 4\.2.1 モデル変換 {#421-model-conversion}

<!-- source: EN PDF p58; unit 688 -->

1\。ダウンロードモデル。

<!-- source: EN PDF p58; unit 689 -->

```text
cd rknn_model_zoo/examples/yolov5/model
./download_model.sh
```

<!-- source: EN PDF p58; unit 690 -->

2\。モデル変換を実行します。

<!-- source: EN PDF p58; unit 691 -->

```text
cd rknn_model_zoo/examples/yolov5/python
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5.rknn
```

<!-- source: EN PDF p58; unit 692 -->

変換されたモデルの保存パスは rknn\_model\_zoo/examples/yolov5/model/yolov5.rknn です。

<!-- source: EN PDF p58; unit 693 -->

#### 4\.2.2 デバイスで実行されるモデル {#422-model-running-with-device}

<!-- source: EN PDF p58; unit 694 -->

1\。 rknn\_model\_zoo/examples/yolov5/python ディレクトリに切り替えます。

<!-- source: EN PDF p58; unit 695 -->

```text
cd rknn_model_zoo/examples/yolov5/python
```

<!-- source: EN PDF p58; unit 696 -->

2\。デバイス上でモデルを実行します。

<!-- source: EN PDF p58; unit 697 -->

```text
python yolov5.py --model_path ../model/yolov5.rknn --target rk3588 --img_show
```

<!-- source: EN PDF p59; unit 698 -->

デフォルトの入力画像はmodel/bus.jpgで、結果の画像は次のようになります。

<!-- source: EN PDF p59; unit 699 -->

![図 4-1 Python デモの RKNN 出力イメージ](/docs/rockchip-rknn-sdk-user-guide/assets/en-p059-figure-01.webp)

<!-- source: EN PDF p59; unit 700 -->

図 4-1 Python デモの RKNN 出力イメージ

<!-- source: EN PDF p59; unit 701 -->

#### 4\.2.3 デバイスへのモデルの展開 {#423-model-deployment-on-the-device}

<!-- source: EN PDF p59; unit 702 -->

1\。 rknn\_model\_zoo プロジェクトの下の build-linsx.sh スクリプトで gcc クロスコンパイラー パスを指定します。

<!-- source: EN PDF p59; unit 703 -->

```text
GCC_COMPILER=~/opts/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu
```

<!-- source: EN PDF p59; unit 704 -->

gcc クロスコンパイラーのダウンロードとインストール方法については、&lt;Rockchip\_RKNPU\_Quick\_Start\_RKNN\_SDK&gt; を参照してください。

<!-- source: EN PDF p59; unit 705 -->

. . 編集:

<!-- source: EN PDF p59; unit 706 -->

```text
cd rknn_model_zoo
./build-linux.sh -t rk3588 -a aarch64 -d yolov5
```

<!-- source: EN PDF p59; unit 707 -->

3\。実行可能ファイルをデバイスにプッシュします。

<!-- source: EN PDF p59; unit 708 -->

```text
adb push install/rk3588_linux_aarch64/rknn_yolov5_demo /userdata/
```

<!-- source: EN PDF p60; unit 709 -->

4\。デバイス上でモデルを実行します。

<!-- source: EN PDF p60; unit 710 -->

```text
adb shell
cd userdata/rknn_yolov5_demo
export LD_LIBRARY_PATH=./lib
./rknn_yolov5_demo model/yolov5.rknn model/bus.jpg
```

<!-- source: EN PDF p60; unit 711 -->

5\。ボードの端から引き出して、ローカルで確認します。ローカル コンピューターのターミナルで、次のコマンドを実行します。

<!-- source: EN PDF p60; unit 712 -->

```text
adb pull /userdata/rknn_yolov5_demo/out.png .
```

<!-- source: EN PDF p60; unit 713 -->

出力イメージは次のとおりです。

<!-- source: EN PDF p60; unit 714 -->

![図 4-2 C デモの RKNN 出力イメージ](/docs/rockchip-rknn-sdk-user-guide/assets/en-p060-figure-01.webp)

<!-- source: EN PDF p60; unit 715 -->

図 4-2 C デモの RKNN 出力イメージ

<!-- source: EN PDF p61; unit 716 -->

## 5 RKNN の高度な命令 {#5-rknn-advanced-instructions}

<!-- source: EN PDF p61; unit 717 -->

### 5\.1 データ形式 {#51-data-formats}

<!-- source: EN PDF p61; unit 718 -->

現在、RKNN: NHWC, NCHW, NC1HWC2, UNDEFINEの4つのデータフォーマットがあります。 NHWCとNCHWのデータ形式は、ディープラーニングの一般的なデータフォーマットです。そのため、追加の説明はありません。 この章では、RKNPUハードウェア専用のNC1HWC2データの保存と変換に焦点を当てています。

<!-- source: EN PDF p61; unit 719 -->

![図5-1 RKNPU NC1HWC2のデータフォーマットとストレージ](/docs/rockchip-rknn-sdk-user-guide/assets/en-p061-figure-01.webp)

<!-- source: EN PDF p61; unit 720 -->

図5-1 RKNPU NC1HWC2のデータフォーマットとストレージ

<!-- source: EN PDF p61; unit 721 -->

図 5-1 に示すように、数字 0 は C2 データ ブロックのストレージを表し、C2 はプラットフォームによって決定されます。異なる RKNPU ハードウェア プラットフォームでの C2 のルール制約は表 5-1 に示すとおりであり、C1 は C/C2 の切り上げ値です。 NC1HWC2 データ ストレージの順序は、図 5-1 の数値増加の順序と一致しています。最初に 0 ～ 15 のデータが格納され、次に 16 ～ 31 のデータが格納されます。 RK3568 プラットフォームを例にとると、int8 特徴データが (1, 13, 4, 4) の場合、対応する NC1HWC2 は (1, 2, 4, 4, 8) になります。この場合、C2 は 8、C1 は 2 になります。また、16 ～ 31 の C2 データ ブロックでは、対応する各 C2 データ ブロックの最初の 5 データのみが有効で、残りの 3 データは追加でアラインされた無効データになります。

<!-- source: EN PDF p61; unit 722 -->

表 5-1 さまざまな RKNPU ハードウェア プラットフォーム上の C2

<!-- source: EN PDF p61; unit 723 -->

|  | RV1103/RV1106 | RV1103B/RV1106B | RK2118 | RK3562 | RK3566/RK3568 | RK3576/RK3588/RV1126B |
| --- | --- | --- | --- | --- | --- | --- |
| int8 | 16 | 8 | / | 16 | 8 | 16 |
| float16 | 8 | / | 4 | 8 | 4 | 8 |

<!-- source: EN PDF p61; unit 724 -->

次に、NC1HWC2データをNCHWとNHWCのデータフォーマットに変換するプロセスを紹介します。 以前のアライメント要件によると、RK3568プラットフォームを例に取ります。 対応するNC1HWC2は(1, 2, 2, 8, 8) 、 int8機能データが1, 13, 2, 2) の場合です。 NC1HWC2のストレージは、下の図で示されているように、赤い部分は無効なデータが付加されます。

<!-- source: EN PDF p62; unit 725 -->

![図5-2 NC1HWC2データ配置拡張](/docs/rockchip-rknn-sdk-user-guide/assets/en-p062-figure-01.webp)

<!-- source: EN PDF p62; unit 726 -->

図5-2 NC1HWC2データ配置拡張

<!-- source: EN PDF p62; unit 727 -->

無効なデータを削除し、NCHW、つまり (1, 13, 2, 2) 形式のデータに変換し、メモリ上に次のように配置します。

<!-- source: EN PDF p62; unit 728 -->

![図 5-3 NCHW のレイアウト](/docs/rockchip-rknn-sdk-user-guide/assets/en-p062-figure-02.webp)

<!-- source: EN PDF p62; unit 729 -->

図 5-3 NCHW のレイアウト

<!-- source: EN PDF p62; unit 730 -->

無効なデータを削除し、NHWC、つまり (1、2、2、13) 形式のデータに変換し、メモリ上に次のように配置します。

<!-- source: EN PDF p63; unit 731 -->

![図 5-4 NHWC のレイアウト](/docs/rockchip-rknn-sdk-user-guide/assets/en-p063-figure-01.webp)

<!-- source: EN PDF p63; unit 732 -->

図 5-4 NHWC のレイアウト

<!-- source: EN PDF p63; unit 733 -->

変換用のサンプルコードは以下のとおりです。

<!-- source: EN PDF p63; unit 734 -->

1\.NC1HWC2をNCHWに変換: にNC1HWC2をint8データ形式に変換

<!-- source: EN PDF p63; unit 735 -->

```text
/*
 *src: represents the address of NC1HWC2 tensor
 *dst: represents the address of the NCHW tensor
 *dims: represents the shape information of NC1HWC2
 *channel: represents the value of C in NCHW
 * h : represents the value of h in NCHW
 * w: represents the value of w in NCHW
 */
int NC1HWC2_to_NCHW(const int8_t* src, int8_t* dst, int* dims, int channel, int h, int w)
{
  int batch = dims[0];
  int C1 = dims[1];
  int C2 = dims[4];
  int hw_src = dims[2] * dims[3];
  int hw_dst = h * w;
  for (int i = 0; i < batch; i++) {
    src = src + i * C1 * hw_src * C2;
    dst = dst + i * channel * hw_dst;
    for (int c = 0; c < channel; ++c) {
    int plane = c / C2;
    const int8_t* src_c = plane * hw_src * C2 + src;
    int offset = c % C2;
    for (int cur_h = 0; cur_h < h; ++cur_h)
      for (int cur_w = 0; cur_w < w; ++cur_w) {
      int cur_hw = cur_h * w + cur_w;
      dst[c * hw_dst + cur_h * w + cur_w] = src_c[C2 * cur_hw + offset];
      }
    }
  }

  return 0;
}
```

<!-- source: EN PDF p63; unit 736 -->

2\.NC1HWC2をNHWCへ:NC1HWC2をint8データ形式に変換し、NHWCにint8データを変換する

<!-- source: EN PDF p63; unit 737 -->

```text
/*
 *src: represents the address of NC1HWC2 tensor
 *dst: represents the address of the NCHW tensor
 *dims: represents the shape information of NC1HWC2
 *channel: represents the value of C in NCHW
 * h : represents the value of h in NCHW
 * w: represents the value of w in NCHW
 */
int NC1HWC2_to_NHWC(const int8_t* src, int8_t* dst, int* dims, int channel, int h, int w)
{
  int batch = dims[0];
  int C1 = dims[1];
  int C2 = dims[4];
  int hw_src = dims[2] * dims[3];
  int hw_dst = h * w;
  for (int i = 0; i < batch; i++) {
    src = src + i * C1 * hw_src * C2;
    dst = dst + i * channel * hw_dst;
    for (int cur_h = 0; cur_h < h; ++cur_h) {
      for (int cur_w = 0; cur_w < w; ++cur_w) {
        int cur_hw = cur_h * dims[3] + cur_w;
        for (int c = 0; c < channel; ++c) {
          int plane = c / C2;
          const auto* src_c = plane * hw_src * C2 + src;
          int offset = c % C2;
          dst[cur_h * w * channel + cur_w * channel + c] = src_c[C2 * cur_hw + offset];
        }
      }
    }
  }
  return 0;
}
```

<!-- source: EN PDF p64; unit 739 -->

### 5\.2 RKNN ランタイム ゼロコピー インターフェイス {#52-rknn-runtime-zero-copy-interface}

<!-- source: EN PDF p64; unit 740 -->

#### 5\.2.1 ゼロコピーの概要 {#521-zero-copy-introduction}

<!-- source: EN PDF p64; unit 741 -->

RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B で使用できる API には、一般 API インターフェイスとゼロコピー API インターフェイスの 2 つのグループがありますが、RV1103/RV1103B/RV1106/RV1106B はゼロコピー API インターフェイスのみをサポートします。ゼロコピーのサンプル コードについては、rknpu2 プロジェクトのexamples/rknn\_zero\_copy ディレクトリを参照してください。 rknpu2 の詳細情報とコード ライブラリについては、リンク https://github. com/airockchip/rknn-toolkit2/tree/master/rknpu2 を参照してください。

<!-- source: EN PDF p64; unit 742 -->

RKNN モデルを推論する場合、元のデータは、入力処理、NPU 実行モデル、出力処理という 3 つの主要なプロセスを通過する必要があります。現在、さまざまなモデル入力形式と定量化方法に応じて、インターフェイス内には、図に示すように、一般 API とゼロコピー API の 2 つの処理プロセスがあります。

<!-- source: EN PDF p64; unit 743 -->

図 5-5 と図 5-6。2 つの API の主な違いは、一般的なインターフェイスがフレーム データを更新するたびに、実行時に外部に割り当てられたデータを NPU の入力メモリにコピーする必要があるのに対し、ゼロコピー インターフェイスは事前に割り当てられたメモリ (NPU または DRM などの他のフレームによって作成されたメモリを含む) を直接使用するため、メモリのコピーのコストが削減され、パフォーマンスが向上し、帯域幅が減少することです。ユーザー入力データが仮想アドレスのみを持つ場合、一般的な API インターフェイスのみを使用できます。ユーザー入力データに物理アドレスまたは fd がある場合、両方のインターフェイスのセットを使用できます。一般 API とゼロコピー API インターフェースを同時に呼び出すことはできません。

<!-- source: EN PDF p65; unit 744 -->

![図5-5 一般APIのデータ処理の流れ](/docs/rockchip-rknn-sdk-user-guide/assets/en-p065-figure-01.webp)

<!-- source: EN PDF p65; unit 745 -->

図5-5 一般APIのデータ処理の流れ

<!-- source: EN PDF p65; unit 746 -->

![図5-6 ゼロコピーAPIのデータ処理フロー](/docs/rockchip-rknn-sdk-user-guide/assets/en-p065-figure-02.webp)

<!-- source: EN PDF p65; unit 747 -->

図5-6 ゼロコピーAPIのデータ処理フロー

<!-- source: EN PDF p65; unit 748 -->

一般API

<!-- source: EN PDF p65; unit 749 -->

一般的な API の処理フローを図 5-5 に示します。データの正規化、量子化、データ形式変換、逆量子化は、NPU で実行されるモデルの推論を除き、CPU で実行されます (ゼロコピー入力のアラインメント要件が満たされている場合、正規化と量子化は NPU で実行されますが、入力データは CPU を使用してモデルの入力バッファーにコピーされる必要があります)。

<!-- source: EN PDF p65; unit 750 -->

ゼロコピー API

<!-- source: EN PDF p65; unit 751 -->

ゼロコピー API の処理フローを図 5-6 に示します。一般APIのデータ処理フローが最適化されています。ゼロコピー API の正規化、量子化、モデル推論はすべて NPU 上で実行されます。出力データ形式と逆量子化プロセスは CPU または NPU 上で実行されます。ゼロコピー API は、一般的な API よりも効率的に入力データ フローを処理します。

<!-- source: EN PDF p65; unit 752 -->

ゼロコピー シナリオの条件は次の表に示されています。

<!-- source: EN PDF p65; unit 753 -->

表 5-2 ゼロコピー入力のアライメント要件

<!-- source: EN PDF p65; unit 754 -->

| 入力寸法 | 入力アライメント要件 |  |
| --- | --- | --- |
|  | RV1103B/RV1106B/RK3566/RK3568 | RV1103/RV1106/RV1126B/RK3562/RK3576/RK3588 |
| 4次元、チャネルの数は1、3、4です | 幅8バイト整列 | 幅16バイト整列 |
| 4次元ではない | 合計サイズ 8 バイト アラインメント | 合計サイズ 16 バイト アライメント |

<!-- source: EN PDF p66; unit 755 -->

#### 5\.2.2 C API ゼロコピー プロセス {#522-c-api-zero-copy-process}

<!-- source: EN PDF p66; unit 756 -->

ゼロコピー API インターフェイスは rknn\_tensor\_memory 構造体を使用します。推論前に構造体を作成して設定し、推論後に構造体のメモリ情報を読み取る必要があります。ユーザーがモデルのモジュール メモリ (入力/出力/重み/内部結果) と異なるメモリ表現 (ファイル記述子/物理アドレスなど) を割り当てる必要があるかどうかに応じて、図 5-7 から図 5-9 に示すように、次の 3 つの典型的なゼロ コピー呼び出しプロセスがあります。赤いフォントはゼロ コピー用に特別に追加されたインターフェイスとデータ構造を示し、斜体はインターフェイス呼び出し間で渡されるデータ構造を示します。

<!-- source: EN PDF p66; unit 757 -->

1\。入出力メモリは実行時に割り当てられます。

<!-- source: EN PDF p66; unit 758 -->

![図 5-7: ゼロコピー API インターフェースのプロセス (入力/出力は内部的に割り当てられます)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p066-figure-01.webp)

<!-- source: EN PDF p66; unit 759 -->

図 5-7: ゼロコピー API インターフェースのプロセス (入力/出力は内部的に割り当てられます)

<!-- source: EN PDF p66; unit 760 -->

図 5-7 に示すように、ランタイムによって割り当てられた入出力メモリは rknn\_create\_mem() インターフェイスと呼ばれ、rknn\_tensor\_memory 構造体を作成し、rknn\_set\_io\_mem() は入力と出力の rknn\_tensor\_memory 構造体を設定します。

<!-- source: EN PDF p67; unit 761 -->

rknn\_create\_mem() インターフェイスによって作成される入出力メモリ情報構造体には、ファイル記述子と物理アドレスが含まれます。 RGA インターフェイスは NPU によって割り当てられたメモリ情報を使用します。preprocess\_rga() は RGA インターフェイスを表し、stream\_fd は RGA インターフェイスの入力ソース バッファを表します。postprocess\_cpu() は後処理の CPU 実装を表します。

<!-- source: EN PDF p67; unit 762 -->

. . 入力/出力メモリは外部に割り当てられます

<!-- source: EN PDF p67; unit 763 -->

![図 5-8 プロセスのゼロコピー API インターフェイス (入力/出力は外部に割り当てられます)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p067-figure-01.webp)

<!-- source: EN PDF p67; unit 764 -->

図 5-8 プロセスのゼロコピー API インターフェイス (入力/出力は外部に割り当てられます)

<!-- source: EN PDF p67; unit 765 -->

図 5-8 に示すように、入出力メモリは、rknn\_create\_mem\_from\_fd()/rknn\_create\_mem\_from\_phys() インターフェイスを使用して外部割り当てによって呼び出され、rknn\_tensor\_memory 構造体を作成し、rknn\_set\_io\_mem() を使用して入力および出力 rknn\_tensor\_memory 構造体を設定します。 lush\_cache は、出力キャッシュをフラッシュするために、割り当てられたメモリ タイプに関連付けられたインターフェイスを呼び出す必要があることを示します。

<!-- source: EN PDF p67; unit 766 -->

3\. . 入力/出力/重量/内部のテンソルの記憶は外部に割り当てられます

<!-- source: EN PDF p68; unit 767 -->

![図 5-9 ゼロコピー API インターフェースの処理 (入力/出力/重み/外部に割り当てられた内部テンソル)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p068-figure-01.webp)

<!-- source: EN PDF p68; unit 768 -->

図 5-9 ゼロコピー API インターフェースの処理 (入力/出力/重み/外部に割り当てられた内部テンソル)

<!-- source: EN PDF p68; unit 769 -->

図 5-9 に示すように、入力/出力/重み/内部結果メモリは、rknn\_create\_mem\_from\_fd()/rknn\_create\_mem\_from\_phys() インターフェイスによって外部に割り当てられ、rknn\_tensor\_memory 構造体を作成し、rknn\_set\_io\_mem() が入力と出力を設定します。 rknn\_tensor\_memory 構造体、rknn\_set\_weight\_mem()/rknn\_set\_internal\_mem() は重み/内部結果 rknn\_tensor\_memory 構造体を設定します。

<!-- source: EN PDF p69; unit 770 -->

#### 5\.2.3 C API ゼロコピーの使用法 {#523-c-api-zero-copy-usage}

<!-- source: EN PDF p69; unit 771 -->

図 5-6 のゼロコピー API インターフェース (入出力が内部的に割り当てられる) のプロセスを例にとると、使用方法は次のとおりです。

<!-- source: EN PDF p69; unit 772 -->

rknn\_query()

<!-- source: EN PDF p69; unit 773 -->

入力:

<!-- source: EN PDF p69; unit 774 -->

関連する属性をクエリするには、RKNN\_QUERY\_NATIVE\_INPUT\_ATTR を使用します (RKNN\_QUERY\_INPUT\_ATTR ではないことに注意してください)。クエリされるフォーマット（またはレイアウト）が異なると、前処理の方法も異なります。この方法でクエリされた入力レイアウトとタイプは、最適なハードウェア効率になります。

<!-- source: EN PDF p69; unit 775 -->

rknn\_query()の入力状況は以下のとおりです。

<!-- source: EN PDF p69; unit 776 -->

1\。レイアウトが RKNN\_TENSOR\_NCHW の場合、入力は通常 4 次元で、データ型は bool または int64 です。 NPU にデータを転送する場合も、NCHW 形式に整える必要があります。

<!-- source: EN PDF p69; unit 777 -->

2\。レイアウトが RKNN\_TENSOR\_NHWC の場合、入力は通常 4 次元で、データ型は float32/float16/int8/uint8 のいずれかになります。また、入力チャネル数は 1、3、4 のいずれかです。NPU にデータを転送する場合も、NHWC 形式に整えて NPU に送信する必要があります。 pass\_through=1 の場合、クエリされた w\_stride の値に応じて、幅を stride に合わせる必要がある場合があることに注意してください。

<!-- source: EN PDF p69; unit 778 -->

3\. レイアウトが RKNN\_TENSOR\_NC1HWC2 の場合、入力は一般的に4次元で、データ型は float16/int8 です。また、入力チャンネル数が 1、3 か 4 ではありません。 pass\_through=0 の場合、入力データは NHWC 形式で配置され、インターフェイスは NHWC から NC1HWC2 へ CPU 変換を実行します。 pass\_through=1 の場合、入力データは NC1HWC217 に整理され、外部形式に変換する必要があります。

<!-- source: EN PDF p69; unit 779 -->

4\。レイアウトが RKNN\_TENSOR\_UNDEFINED の場合、入力は通常 4 次元ではありません。 NPUにデータを転送する場合、ONNXモデルの入力フォーマットに従ってNPUにデータを渡す必要があります。 NPU は平均/標準処理やレイアウト変換を実行しません。

<!-- source: EN PDF p69; unit 780 -->

ユーザーが必要とする入力構成がクエリ インターフェイスによって取得された rknn\_tensor\_attr 構造と異なる場合、rknn\_tensor\_attr 構造を変更できます。現在サポートされている変更可能な入力データ型を表 5-3 に示します。特別な注意: クエリのデータ型が uint8 であるが、ユーザーが float32 型で渡したい場合は、rknn\_tensor\_attr 構造体のサイズを元のサイズの 4 倍に変更し、データ型を RKNN\_TENSOR\_FLOAT32 に変更する必要があります。このように変更すると、ハードウェア効率が最適化されなくなり、データ型変換を実行するためにインターフェイス内で CPU が内部的に呼び出されます。

<!-- source: EN PDF p69; unit 781 -->

表 5-3 入力変更可能データ型表

<!-- source: EN PDF p69; unit 782 -->

|  | rknn\_query で取得する入力データ型 |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  | ブール | int8 | float16 | int16 | int32 | int64 |
| ユーザが変更した入力データ型 | ブール | Y |  |  |  |  |  |
|  | int8 |  | Y |  |  |  |  |
|  | uint8 |  | Y | Y |  |  |  |
|  | float32 |  | Y | Y |  |  |  |
|  | float16 |  |  | Y |  |  |  |
|  | int16 |  |  |  | Y |  |  |
|  | int32 |  |  |  |  | Y |  |
|  | int64 |  |  |  |  |  | Y |

<!-- source: EN PDF p70; unit 784 -->

出力:

<!-- source: EN PDF p70; unit 785 -->

関連する属性をクエリするには、RKNN\_QUERY\_NATIVE\_OUTPUT\_ATTR を使用します (RKNN\_QUERY\_OUTPUT\_ATTR ではないことに注意してください)。クエリされるフォーマット（またはレイアウト）が異なると、前処理の方法も異なります。この方法でクエリされた出力レイアウトとタイプは、最適なハードウェア効率になります。

<!-- source: EN PDF p70; unit 786 -->

出力が 4 次元で、ユーザーが NHWC レイアウト出力を必要とする場合、RKNN\_QUERY\_NATIVE\_NHWC\_OUTPUT\_ATTR を使用して関連する属性をクエリできます。この方法では、NPU からネイティブ出力 nhwc レイアウトを直接クエリできます。

<!-- source: EN PDF p70; unit 787 -->

rknn\_query() の出力状況は以下のとおりです。

<!-- source: EN PDF p70; unit 788 -->

1 円 レイアウトが RKNN\_TENSOR\_NC1HWC2 の場合、出力は一般的に4次元で、

<!-- source: EN PDF p70; unit 789 -->

データ型はfloat16/int8です。ユーザーがNCHWレイアウトを必要とするとき、NC1HWC2からNCHWへの変換は外部に行われる必要があります。

<!-- source: EN PDF p70; unit 790 -->

. . レイアウトが RKNN\_TENSOR\_UNDEFINED の場合、出力は一般的に 4 次元ではなく、

<!-- source: EN PDF p70; unit 791 -->

データ型は float16/int8 です。ユーザーは外部でレイアウト変換を実行する必要はありません。

<!-- source: EN PDF p70; unit 792 -->

3\。レイアウトが RKNN\_TENSOR\_NCHW の場合、出力は通常 4 次元であり、データ型は次のとおりです。

<!-- source: EN PDF p70; unit 793 -->

float16/int8。ユーザーは外部でレイアウト変換を実行する必要はありません。

<!-- source: EN PDF p70; unit 794 -->

4 円 レイアウトが RKNN\_TENSOR\_NHWC の場合、出力は一般的に4次元とデータです。

<!-- source: EN PDF p70; unit 795 -->

型はfloat16/int8です。この状況は通常、ユーザーが RKNN\_QUERY\_NATIVE\_NHWC\_OUTPUT\_ATTR インターフェイスを呼び出してレイアウトをクエリすることによって発生します。

<!-- source: EN PDF p70; unit 796 -->

ユーザーが必要とする出力構成がクエリ インターフェイスによって取得された rknn\_tensor\_attr 構造と異なる場合、rknn\_tensor\_attr 構造を変更できます。変更可能な構成情報を表 5-4 および表 5-5 に示します。特別な注意: クエリ出力のデータ型が int8 で、float32 型の出力を取得したい場合は、rknn\_tensor\_attr 構造体のサイズを元のサイズの 4 倍に変更し、データ型を RKNN\_TENSOR\_FLOAT32 に変更する必要があります。このように変更すると、ハードウェア効率が最適化されなくなり、データ型変換を実行するためにインターフェイス内で CPU が内部的に呼び出されます。

<!-- source: EN PDF p70; unit 797 -->

表 5-4 出力変更可能データ型テーブル

<!-- source: EN PDF p70; unit 798 -->

|  | rknn\_query で取得する出力データ型 |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  | ブール | int8 | float16 | int16 | int32 | int64 |
| ユーザが変更した出力データ型 | ブール | Y |  |  |  |  |  |
|  | int8 |  | Y |  |  |  |  |
|  | uint8 |  |  |  |  |  |  |
|  | float32 |  | Y | Y |  |  |  |
|  | float16 |  |  | Y |  |  |  |
|  | int16 |  |  |  | Y |  |  |
|  | int32 |  |  |  |  | Y |  |
|  | int64 |  |  |  |  |  | Y |

<!-- source: EN PDF p71; unit 800 -->

表 5-5 出力レイアウトの種類

<!-- source: EN PDF p71; unit 801 -->

|  | rknn\_query が取得する出力レイアウト |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
|  | NC1HWC2 | NCHW | NHWC | UNDEFINED |  |
| ユーザが設定した出力レイアウト | NC1HWC2 | Y |  |  |  |
|  | NCHW | Y | Y |  |  |
|  | NHWC |  |  | Y |  |
|  | UNDEFINED |  |  |  | Y |

<!-- source: EN PDF p71; unit 802 -->

ゼロコピーインターフェイス NPU 出力構成は、RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B が表5-6で示されています。 コピーインターフェイス NPU 出力構成は、RV1103/RV1103B/RV1106/98700978309789/RV1106B が表5-7で表示されています。

<!-- source: EN PDF p71; unit 803 -->

表5-6出力構成はRK3562/RK3566/RK3568/RK3576/RK3588/RV1126Bゼロコピー インターフェイスNPUによって支えられます

<!-- source: EN PDF p71; unit 804 -->

| モデルタイプ | 出力データ型 | 出力寸法 | サポートされている出力レイアウト |
| --- | --- | --- | --- |
| int8 モデル | int8/float16/float32 | 4次元 | NCHW/NC1HWC2/NHWC |
|  |  | 4次元ではない | UNDEFINE |
| float16 モデル | float16/float32 | 4次元 | NCHW/NC1HWC2/NHWC |
|  |  | 4次元ではない | UNDEFINE |

<!-- source: EN PDF p72; unit 806 -->

表5-7 RV1103/RV1103B/RV1106/RV1106Bのゼロコピー インターフェイスNPUによって支えられる出力構成

<!-- source: EN PDF p72; unit 807 -->

```text
| Model type | Output data type | Output dimensions | Supported output layout |
|------------|------------------|-------------------|-------------------------|
| int8 Model | int8/float16 | 4 dimensions | NCHW/NC1HWC2/NHWC |
| | | Not 4 dimensions | UNDEFINE |
```

<!-- source: EN PDF p72; unit 808 -->

rknn\_create\_mem

<!-- source: EN PDF p72; unit 809 -->

ゼロコピー API インターフェイスは rknn\_tensor\_memory 構造体を使用し、推論前に構造体を作成して設定し、推論後に構造体のメモリ情報を読み取る必要があります。 RKNN\_QUERY\_NATIVE\_INPUT\_ATTR、RKNN\_QUERY\_NATIVE\_OUTPUT\_ATTR からレイアウトとタイプを変更する必要がない場合は、デフォルトで構成された size\_with\_stride がメモリ サイズの作成に直接使用されます。対応するレイアウトや種類が変更された場合は、対応するサイズに応じてメモリサイズを作成する必要があります。 (たとえば、出力データ型は int8 です。float32 型の出力を取得したい場合は、サイズを元のサイズの 4 倍に変更する必要があります)

<!-- source: EN PDF p72; unit 810 -->

rknn\_set\_io\_mem

<!-- source: EN PDF p72; unit 811 -->

rknn\_set\_io\_mem() は、モデルの入出力メモリ情報を含む rknn\_tensor\_mem 構造体を設定するために使用されます。 rknn\_init() と同様に、最初に 1 回呼び出すだけで済み、その後 rknn\_run() を繰り返し実行します。

<!-- source: EN PDF p72; unit 812 -->

### 5\.3 NPU マルチコア構成 {#53-npu-multi-core-configuration}

<!-- source: EN PDF p72; unit 813 -->

RK3588は3コアNPUを介してより強力なコンピューティングパワーを提供し、RK3576は2コアNPUを介してより強力なコンピューティングパワーを提供します。 この章では、モデルの推論効率を向上させるために、マルチコアNPUの設定方法の詳細を紹介します。

<!-- source: EN PDF p72; unit 814 -->

注: マルチコア動作は、大量の計算を行うネットワークに適しています。小規模ネットワークでは多少の改善が見られますが、シングルコアとマルチコアの切り替えによりパフォーマンスが低下する可能性もあります (この切り替えには CPU の介入が必要です)。

<!-- source: EN PDF p72; unit 815 -->

#### 5\.3.1 マルチコア動作の設定方法 {#531-multi-core-operation-configuration-method}

<!-- source: EN PDF p72; unit 816 -->

アプリケーション開発言語として Python を使用する場合、RKNN-Toolkit2 または RKNN-Toolkit Lite2 の init\_runtime() インターフェイスの "core\_mask" パラメーターを通じてモデル実行の NPU コアを設定できます。このパラメータの詳細な説明は次のとおりです。

<!-- source: EN PDF p72; unit 817 -->

アプリケーション開発言語として Python を使用する場合、RKNN-Toolkit2 または RKNN-Toolkit Lite2 の init\_runtime() インターフェイスの "core\_mask" パラメーターを通じてモデル実行の NPU コアを設定できます。このパラメータの詳細な説明は次のとおりです。

<!-- source: EN PDF p72; unit 818 -->

表 5-8 init\_runtime インターフェイス core\_mask パラメータの説明

<!-- source: EN PDF p73; unit 819 -->

| パラメータ | 説明 |
| --- | --- |
| core\_mask の使い方 | モデルランタイムでNPUコアを設定。 サポートされている構成は次のとおりです。 - NPU\_CORE\_AUTO: 自動スケジューリングモデルを指示します。 NPUコアの現在のIDLE NPUコアで自動実行する。 - NPU\_CORE\_0: NPUコア0で実行されるモデル。 - NPU\_CORE\_1: NPUコア1で実行されるモデル。 - NPU\_CORE\_2: NPUコア2で実行されているモデル。 - NPU\_CORE\_1: NPUコア0とコア1で同時に実行されるモデル。 - - NPU\_CORE\_0\_1\_2: NPUコア0、Core1、Core2で同時に実行するモデル。 - NPU\_CORE\_ALL:プラットフォームに応じて実行するNPUコアの数を選択します。 デフォルト値は NPU\_CORE\_AUTO です。 注: RKNN-Toolkit Lite2 でこのパラメータを設定すると、RKNNLite は RKNNLite.NPU\_CORE\_AUTO などの値の前に追加する必要があります。このパラメータが RKNN-Toolkit2 に設定されている場合、RKNN は RKNN.NPU\_CORE\_AUTO などの値の前に追加する必要があります。 |

<!-- source: EN PDF p73; unit 820 -->

RKNN-Toolkit2はNPUコアを設定します。参照コードは次のとおりです。

<!-- source: EN PDF p73; unit 821 -->

```text
# Init runtime environment
print('--> Init runtime environment')
ret = rknn.init_runtime(target='rk3588', core_mask=RKNN.NPU_CORE_0)
if ret != 0:
  print('Init runtime environment failed!')
  exit(ret)
print('done')
```

<!-- source: EN PDF p73; unit 822 -->

RKNN-Toolkit Lite2はNPUコアを設定します。参照コードは次のとおりです。

<!-- source: EN PDF p73; unit 823 -->

```text
......
# Init runtime environment
print('--> Init runtime environment')
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_0)
if ret != 0:
  print('Init runtime environment failed')
  exit(ret)
print('done')
......
```

<!-- source: EN PDF p73; unit 824 -->

アプリケーション開発言語として C/C++ を使用する場合は、rknn\_set\_core\_mask() インターフェイスを呼び出して、モデルを実行するための NPU コアを設定できます。インターフェイス core\_mask の詳細な説明は次のとおりです。

<!-- source: EN PDF p73; unit 825 -->

表 5-9 rknn\_set\_core\_mask インターフェイス core\_mask パラメータの説明

<!-- source: EN PDF p74; unit 826 -->

| パラメータ | 説明 |
| --- | --- |
| core\_mask の使い方 | モデルランタイムでNPUコアを設定。 サポートされている設定は、- RKNN\_NPU\_CORE\_AUTO: 自動スケジューリングモデルを指示します。 現在は idle NPU コアで自動実行されます。 - RKNN\_NPU\_CORE\_0: NPU Core0 上で実行されるモデル。 - RKNN\_NPU\_CORE\_1: NPU コア1 で実行されているモデル。 - RKNN\_NPU\_CORE\_2: NPU コア2 で実行されるモデル。 - RKNN\_NPU\_CORE\_1: NPU で実行されるモデル。 - RKNN\_NPU\_CORE\_0: NPU は、NPU で実行中のモデル NPUコア0とCore1を同時に実行します。 - RKNN\_NPU\_CORE\_0\_2: NPUコア0、Core1、Core2で同時に実行するモデル。 - RKNN\_NPU\_CORE\_ALL:プラットフォームに応じて実行するNPUコアの数を選択します。 |

<!-- source: EN PDF p74; unit 827 -->

C/C++ API を使用して、NPU コアで実行されるモデルをセットアップします。参照コードは次のとおりです。

<!-- source: EN PDF p74; unit 828 -->

```text
// rknn_context ctx;
rknn_core_mask core_mask = RKNN_NPU_CORE_0;
int ret = rknn_set_core_mask(ctx, core_mask);
```

<!-- source: EN PDF p74; unit 829 -->

#### 5\.3.2 マルチコアの実行ステータスを確認する {#532-check-multi-core-running-status}

<!-- source: EN PDF p74; unit 830 -->

この章では、マルチコア モードで実行する場合の RKNN モデルの効果について詳しく説明します。

<!-- source: EN PDF p74; unit 831 -->

RKNN-Toolkit2 を使用してモデル推論のために RKNPU デバイスに接続する場合は、rknn.init\_runtime() インターフェイスを呼び出すときに perf\_debug パラメーターを True に設定し、次に rknn.eval\_perf() インターフェイスを呼び出して各層の実行情報を出力する必要があります。参照コードは次のとおりです。

<!-- source: EN PDF p74; unit 832 -->

```text
# Init runtime environment
ret = rknn.init_runtime(target='rk3588', device_id='29d5dd97766a5c27', perf_debug=True)
if ret != 0:
  print('Init runtime environment failed!')
  exit(ret)

# Eval performance
rknn.eval_perf()
```

<!-- source: EN PDF p74; unit 833 -->

デバイス上でモデル推論を直接実行する場合は、アプリケーションを実行する前に RKNN\_LOG\_LEVEL を 4 以上に設定する必要があります。モデルの各層の実行情報が印刷されます。設定方法は以下の通りです。

<!-- source: EN PDF p74; unit 834 -->

```text
# Using the python interface provided by RKNN-Toolkit Lite2, just set verbose to True when creating the RKNNLite object.
rknnlite = RKNNLite(verbose=True)

# Using the C/C++ interface, you need to set the following environment variables before running the binary program
export RKNN_LOG_LEVEL=4
```

<!-- source: EN PDF p74; unit 835 -->

lenet モデルを例に挙げると、上記の設定を通過した後、端末は次のようなログを出力します (表示の都合上、InputShape、OutputShape、DDR Cycles、NPU Cycles、Total Cycles、Time(us)、MacUsage(%)、Task Number、Lut Number、RW(kb)、FullName およびその他のフィールドは削除されています)。

<!-- source: EN PDF p75; unit 836 -->

```text
ID OpType DataType Target WorkLoad(0/1/2)-ImproveTherical
1 InputOperator UINT8 CPU 100.0%/0.0%/0.0% - Up:0.0%
2 Conv UINT8 NPU 50.0%/50.0%/0.0% - Up:50.0%
3 MaxPool INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
4 Conv INT8 NPU 50.0%/50.0%/0.0% - Up:50.0%
5 MaxPool INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
6 ConvRelu INT8 NPU 48.1%/51.9%/0.0% - Up:48.1%
7 Conv INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
8 Softmax INT8 CPU 0.0%/0.0%/0.0% - Up:0.0%
9 OutputOperator FLOAT16 CPU 0.0%/0.0%/0.0% - Up:0.0%
Total Operator Elapsed Time(us): 591
Total Memory RW Amount(MB): 0
```

<!-- source: EN PDF p75; unit 837 -->

モデルの各レイヤーの実行情報の「WorkLoad(0/1/2)- ImprovementTherical」列は、マルチコア NPU でのみ出力されます。モデルの各層のタスクが NPU コアにどのように割り当てられるか、およびその理論的なパフォーマンスの向上が記録されます。例えば、「50.0%/50.0%/0.0% - Up:50.0%」は、この層の計算量をCore0が50%、Core1が50%を担当して分散することを意味します。シングルコア動作と比較して、この層のパフォーマンスは理論的には 50% 向上する可能性があります。 「100.0%/0.0%/0.0% - Up:0.0%」など、特定のレイヤーのパフォーマンスが向上していない場合、次の状況が存在する可能性があります。

<!-- source: EN PDF p75; unit 838 -->

この層の負荷は小さすぎて、NPU マルチコア タスク割り当ての粒度よりも小さいため、この層は単一コアで実行されます。

<!-- source: EN PDF p75; unit 839 -->

このタイプのオペレーターは、NPU ドライバーにマルチコア タスク セグメンテーションを実装せず、後続のバージョンでサポートされる予定です。マルチコア タスク セグメンテーションをサポートする既存の演算子には、Conv、DepthwiseConvolution、Add、Concat、Relu、Clip、Relu6、ThresholdedRelu、PRelu、および LeakyRelu が含まれます。

<!-- source: EN PDF p75; unit 840 -->

#### 5\.3.3 マルチコアのパフォーマンス向上のヒント {#533-multi-core-performance-improvement-tips}

<!-- source: EN PDF p75; unit 841 -->

マルチコアの実行パフォーマンスを向上させるには、次の方法を試すことができます。

<!-- source: EN PDF p75; unit 842 -->

CPU/DDR/NPU 周波数を最高に設定します

<!-- source: EN PDF p75; unit 843 -->

アプリケーションをCPUビッグコアにバインドする

<!-- source: EN PDF p75; unit 844 -->

NPU 割り込みを上記の対応する CPU ビッグ コアにバインドします。

<!-- source: EN PDF p75; unit 845 -->

異なるファームウェアに対応する固定周波数コマンドは異なります。第 8.1.1 章を参照してください。

<!-- source: EN PDF p75; unit 846 -->

アプリケーションを CPU4 コアに例として結合します。上記の最後の 2 つのポイントについては、次のスクリプトを参照してください。

<!-- source: EN PDF p75; unit 847 -->

```text
interrupts=$(cat /proc/interrupts | grep npu)
interrupts_array=($interrupts)

irq1=$(echo ${interrupts_array[0]} | awk -F ':' '{print $1}')
irq2=$(echo ${interrupts_array[14]} | awk -F ':' '{print $1}')
irq3=$(echo ${interrupts_array[28]} | awk -F ':' '{print $1}')

for irq in $irq1 $irq2 $irq3; do
 echo 4 > /proc/irq/$irq/smp_affinity_list
done

taskset 10 ./rknn_benchmark lenet.rknn "" 10 3 # The taskset mask value corresponding to CPU4 is 0x10
```

<!-- source: EN PDF p76; unit 848 -->

上記のスクリプトは次の操作を実行します。

<!-- source: EN PDF p76; unit 849 -->

cat /proc/interrupts &#124; grep npu コマンドを実行し、3 つの割り込み番号を解析します (コロンを削除します)。

<!-- source: EN PDF p76; unit 850 -->

各割り込み数のsmp\_affinity\_listを4に設定するには、ループを使用します(CPU4の対応IDは4)

<!-- source: EN PDF p76; unit 851 -->

タスクセット10 ./rknn\_benchmark lenet.rknn "" 10 3コマンドを実行します。 CPU4に対応するタスク・パラメータは10(タスクの特定の使用のために、次のことを参照してください:https://man7.org/linux/man-page s/man1/taskset.1.html)

<!-- source: EN PDF p76; unit 852 -->

上記操作により、NPU割込みとアプリケーション「rknn\_benchmark」は、NPU割込み処理のコア切換オーバーヘッドを除去できるCPU4上で実行されます。

<!-- source: EN PDF p76; unit 853 -->

### 5\.4 ダイナミックシェイプ {#54-dynamic-shape}

<!-- source: EN PDF p76; unit 854 -->

#### 5\.4.1 動的形状の概要 {#541-dynamic-shape-introduction}

<!-- source: EN PDF p76; unit 855 -->

動的形状とは、モデル入力データの形状が実行時に変更できることを意味します。これは、入力データのサイズが固定されていない状況に対処し、モデルの柔軟性を高めるのに役立ちます。以前は静的形状のみをサポートしていた RKNN モデルの場合、ユーザーが複数の入力形状を使用する必要がある場合、従来のアプローチでは、モデルのデプロイ時に複数の RKNN モデルを生成し、複数のコンテキストを初期化して推論を個別に実行します。ただし、動的シェイプの導入後は、静的シェイプ RKNN モデルと同じサイズの動的シェイプ RKNN モデルのコピーのみを保持し、推論に 1 つのコンテキストを使用できるため、フラッシュと DDR の占有率が節約されます。動的形状は、画像処理とシーケンス モデルの推論において重要な役割を果たします。一般的なアプリケーション シナリオには次のようなものがあります。

<!-- source: EN PDF p76; unit 856 -->

BERT、GPT などの NLP モデルで一般的な、シーケンス長が変化するモデル

<!-- source: EN PDF p76; unit 857 -->

セグメンテーションやスタイル転送など、空間次元が異なるモデル

<!-- source: EN PDF p76; unit 858 -->

バッチ付きモデル、バッチ寸法が変更される

<!-- source: EN PDF p76; unit 859 -->

出力数が可変の物体検出モデル

<!-- source: EN PDF p76; unit 860 -->

#### 5\.4.2 RKNN SDK のバージョンとプラットフォームの要件 {#542-rknn-sdk-version-and-platform-requirements}

<!-- source: EN PDF p76; unit 861 -->

RKNN-Toolkit2 バージョン&gt;=1.5.0

<!-- source: EN PDF p76; unit 862 -->

RKNPU ランタイム ライブラリ (librknnrt.so) バージョン &gt;=1.5.0

<!-- source: EN PDF p76; unit 863 -->

RK3562/RK3566/RK3568/RK3576/RK3588/RV1126Bのプラットホームはこの機能を支える

<!-- source: EN PDF p76; unit 864 -->

#### 5\.4.3 動的形状の RKNN モデルの生成 {#543-generate-rknn-model-of-dynamic-shape}

<!-- source: EN PDF p76; unit 865 -->

この章では、RKNN-Toolkit2 の Python インターフェイスを使用して、動的な形状を持つ RKNN モデルを生成する手順を紹介します。

<!-- source: EN PDF p76; unit 866 -->

1 円 ダイナミック形状に対応したモデルの確認

<!-- source: EN PDF p76; unit 867 -->

モデルファイル自体が動的形状でない場合、RKNN-Toolkit2は動的形状に展開されたRKNNモデルをサポートします。まず、ユーザーはモデル自体に動的形状を制限する演算子やサブグラフ構造がないことを確認する必要があります。たとえば、定数の形状は変更できません。RKNN-Toolkit2 ツールは変換プロセス中にエラーを報告します。動的形状拡張がサポートされていない場合、エラー メッセージに従って、ユーザーはモデル構造を変更し、動的形状をサポートするようにモデルを再トレーニングします。動的な形状のモデルを使用することをお勧めします。

<!-- source: EN PDF p76; unit 868 -->

. . 使用する入力形状を設定します

<!-- source: EN PDF p77; unit 869 -->

NPU ハードウェアの特性により、動的形状 RKNN モデルは入力形状の任意の変更をサポートせず、ユーザーは限られた数の入力形状を設定する必要があります。複数入力モデルの場合、各入力の形状の数は同じである必要があります。たとえば、RKNN-Toolkit2 を使用して Caffe モデルを変換する場合の Python コード例は次のとおりです。

<!-- source: EN PDF p77; unit 870 -->

```text
dynamic_input = [
  [[1,3,224,224]], # set the first shape for all inputs
  [[1,3,192,192]], # set the second shape for all inputs
  [[1,3,160,160]], # set the third shape for all inputs
]

# Pre-process config
rknn.config(mean_values=[103.94, 116.78, 123.68], std_values=[58.82, 58.82, 58.82],
      quant_img_RGB2BGR=True, dynamic_input=dynamic_shapes)
```

<!-- source: EN PDF p77; unit 871 -->

上記のインターフェイス構成は、[1,3,224,224]、[1,3,192,192]、および [1,3,160,160] の 3 つの形状をサポートする動的形状 RKNN モデルを生成します。 Dynamic\_input の形状は、元のモデル フレームのレイアウトと一致しています。たとえば、同じサイズ 224x224 の分類済み RGB イメージの場合、TensorFlow/TFLite モデルの入力は [1,224,224,3] ですが、ONNX モデルの入力は [1,3,224,224] です。

<!-- source: EN PDF p77; unit 872 -->

3 円 定量化

<!-- source: EN PDF p77; unit 873 -->

入力シェイプを設定した後、量子化する場合は、量子化キャリブレーション データセットを設定する必要があります。ツールキットは、量子化のためにユーザーが設定した最大解像度入力 (すべての入力サイズの合計である最大の形状セット) を読み取ります。たとえば、モデルには 2 つの入力があり、1 つの入力形状はそれぞれ [1,224] と [1,112] で、もう 1 つの入力形状はそれぞれ [1,40] と [1,80] です。最初のグループのシェイプのすべての入力サイズの合計は 1224+140=264、2 番目のグループのシェイプのすべての入力サイズの合計は 1112+180=192、最初のグループのシェイプのすべての入力サイズの合計の方が大きいため、[1,224] と [1,40] の 2 つの入力を使用して量子化します。

<!-- source: EN PDF p77; unit 874 -->

量子化キャリブレーション データセットが jpg/png 形式の場合、ツールキットは量子化する前に opencv のサイズ変更メソッドを使用して画像を最大解像度に拡大縮小するため、ユーザーはさまざまな解像度の画像を量子化に使用できます。

<!-- source: EN PDF p77; unit 875 -->

量子化キャリブレーション データセットが npy 形式の場合、ユーザーは最大解像度の入力シェイプを使用する必要があります。量子化後、モデル内のすべてのシェイプは、実行時の推論に同じ量子化パラメーターのセットを使用します。

<!-- source: EN PDF p77; unit 876 -->

さらに、次のように、rknn.config を呼び出すときに最大解像度の入力シェイプも出力されます。

<!-- source: EN PDF p77; unit 877 -->

```text
W config: The 'dynamic_input' function has been enabled, the MaxShape is dynamic_input[0] = [[1,224],[1,40]]!
The following functions are subject to the MaxShape:
1. The quantified dataset needs to be configured according to MaxShape
2. The eval_perf or eval_memory return the results of MaxShape
```

<!-- source: EN PDF p77; unit 878 -->

4 円 推論または精度分析

<!-- source: EN PDF p77; unit 879 -->

動的形状 RKNN モデルを推論または精度分析に使用する場合、ユーザーはステップ 2 で入力した形状セットの 1 つを提供する必要があります。インターフェイスの使用法は静的形状 RKNN モデルと一致しているため、ここでは詳しく説明しません。

<!-- source: EN PDF p77; unit 880 -->

動的形状 RKNN モデルを作成する完全な例については、(https://github.com/airoc kchip/rknn-toolkit2/tree/master/rknn-toolkit2/examples/functions/dynamic\_shape) を参照してください。

<!-- source: EN PDF p78; unit 881 -->

#### 5\.4.4 C API のデプロイメント {#544-c-api-deployment}

<!-- source: EN PDF p78; unit 882 -->

動的形状の RKNN モデルを取得した後、RKNPU2 C API を使用して展開します。インターフェースフォームによると、一般的な API とゼロコピー API のデプロイプロセスに分けられます。

<!-- source: EN PDF p78; unit 883 -->

##### 5\.4.4.1 一般 API {#5441-general-api}

<!-- source: EN PDF p78; unit 884 -->

一般的な API を使用して動的形状 RKNN モデルをデプロイするプロセスを次の図に示します。

<!-- source: EN PDF p79; unit 885 -->

![図5-10 動的形状入力インターフェースの一般API呼び出し処理)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p079-figure-01.webp)

<!-- source: EN PDF p79; unit 886 -->

図5-10 動的形状入力インターフェースの一般API呼び出し処理)

<!-- source: EN PDF p80; unit 887 -->

動的形状 RKNN モデルをロードした後、入力形状を実行時に動的に変更できます。まず、RKNN モデルでサポートされている入力形状リストは、rknn\_query() を通じてクエリできます。各入力でサポートされる形状リスト情報は、rknn\_input\_range 構造体の形式で返されます。この構造には、各入力の名前、データ レイアウト情報、形状の数、および特定の形状が含まれます。次に、rknn\_set\_input\_shapes() インターフェイスを呼び出し、各入力形状情報を含む rknn\_tensor\_attr 配列ポインタを渡して、現在の推論に使用される形状を設定します。設定が成功した後、rknn\_query() を再度呼び出して、入力形状と出力形状をクエリできます。

<!-- source: EN PDF p80; unit 888 -->

最後に、一般的な API プロセスに従って推論が完了します。入力シェイプを切り替えるたびに、新しいシェイプを設定し、新しいシェイプのデータを準備して、rknn\_inputs\_set() インターフェイスを再度呼び出す必要があります。推論前に入力シェイプを切り替える必要がない場合は、rknn\_set\_input\_shapes() インターフェイスを繰り返し呼び出す必要はありません。

<!-- source: EN PDF p80; unit 889 -->

1 円 初期化

<!-- source: EN PDF p80; unit 890 -->

rknn\_init() インターフェイスを呼び出して、動的形状 RKNN モデルを初期化します。

<!-- source: EN PDF p80; unit 891 -->

動的シェイプ RKNN モデルの場合、コンテキストを初期化するときに次の制限があります。

<!-- source: EN PDF p80; unit 892 -->

ウェイトシェア機能はサポートしていません(RKNN\_FLAG\_SHARE\_WEIGHT\_MEMフラグによる初期化)。

<!-- source: EN PDF p80; unit 893 -->

コンテキスト再利用機能はサポートされていません (詳細については、rknn\_dup\_context インターフェイスを参照してください)。

<!-- source: EN PDF p80; unit 894 -->

2\。 RKNN モデルでサポートされている入力形状リストをクエリします。

<!-- source: EN PDF p80; unit 895 -->

初期化が成功すると、RKNN モデルでサポートされる入力形状リストを rknn\_query() を通じてクエリできるようになります。各入力でサポートされる形状リスト情報は、rknn\_input\_range 構造体の形式で返されます。これには、各入力の名前、レイアウト情報、形状の数、および特定の形状が含まれます。 C コードの例は次のとおりです。

<!-- source: EN PDF p80; unit 896 -->

```text
// Query the input shape supported by the model
rknn_input_range dyn_range[io_num.n_input];
memset(dyn_range, 0, io_num.n_input * sizeof(rknn_input_range));
for (uint32_t i = 0; i < io_num.n_input; i++)
{
  dyn_range[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_INPUT_DYNAMIC_RANGE, &dyn_range[i],
sizeof(rknn_input_range));
  if (ret != RKNN_SUCC)
  {
    fprintf(stderr, "rknn_query error! ret=%d\n", ret);
    return -1;
  }
  dump_input_dynamic_range(&dyn_range[i]);
}
```

<!-- source: EN PDF p80; unit 897 -->

注: 複数入力モデルの場合、すべての入力形状は順番に 1 対 1 に対応します。たとえば、2 つの入力と複数の形状を持つ RKNN モデルでは、最初の入力の最初の形状と 2 番目の入力の組み合わせの最初の形状が有効であり、交差する形状の組み合わせはありません。たとえば、モデルには 2 つの入力 A と B があります。A の形状はそれぞれ [1,224] と [1,112]、B の形状はそれぞれ [1,40] と [1,80] です。現時点では、次の 2 つのケースの入力形状のみがサポートされています。

<!-- source: EN PDF p80; unit 898 -->

A形状=[1,224]、B形状=[1,40]

<!-- source: EN PDF p80; unit 899 -->

A形状=[1,112]、B形状=[1,80]

<!-- source: EN PDF p80; unit 900 -->

3 円 入力形状の設定

<!-- source: EN PDF p81; unit 901 -->

入力データが初めて設定される場合、または入力形状が変更される場合、rknn\_set\_input\_shapes() インターフェイスを呼び出して入力形状を動的に変更する必要があります。動的形状 RKNN モデルをロードした後、入力形状を実行時に動的に変更できます。 rknn\_set\_input\_shapes() インターフェイスを呼び出して、すべての入力の rknn\_tensor\_attr 配列を渡します。各 rknn\_tensor\_attr の 3 つのメンバー情報 (dims、n\_dims、fmt) は、現在の推論の形状を表します。 C コードの例は次のとおりです。

<!-- source: EN PDF p81; unit 902 -->

```text
/**
 dynamic inputs shape range:
 index=0, name=data, shape_number=2, range=[[1, 224, 224, 3],[1, 112, 224, 3]], fmt = NHWC
**/
input_attrs[0].dims[0] = 1;
input_attrs[0].dims[1] = 224;
input_attrs[0].dims[2] = 224;
input_attrs[0].dims[3] = 3;
input_attrs[0].fmt=RKNN_TENSOR_NHWC;
ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
if (ret < 0) {
  fprintf(stderr, "rknn_set_input_shapes error! ret=%d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p81; unit 903 -->

io\_num.n\_input のうち、input\_attrs はモデル入力の rknn\_tensor\_attr 構造体配列です。

<!-- source: EN PDF p81; unit 904 -->

注: ここで設定した形状は、ステップ 2 で照会した形状リストに含まれている必要があります。

<!-- source: EN PDF p81; unit 905 -->

入力形状を設定した後、rknn\_query を再度呼び出して、現在の設定が成功したかどうかの入力形状と出力形状をクエリできます。 C コードの例は次のとおりです。

<!-- source: EN PDF p81; unit 906 -->

```text
// Get the input and output shape of the current inference
rknn_tensor_attr cur_input_attrs[io_num.n_input];
memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_input; i++)
{
  cur_input_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]),
sizeof(rknn_tensor_attr));
  if (ret < 0)
  {
    printf("rknn_init error! ret=%d\n", ret);
    return -1;
  }
  dump_tensor_attr(&cur_input_attrs[i]);
}

rknn_tensor_attr cur_output_attrs[io_num.n_output];
memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
for (uint32_t i = 0; i < io_num.n_output; i++)
{
  cur_output_attrs[i].index = i;
  ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
  if (ret != RKNN_SUCC)
  {
    printf("rknn_query fail! ret=%d\n", ret);
    return -1;
  }
  dump_tensor_attr(&cur_output_attrs[i]);
}
```

<!-- source: EN PDF p82; unit 908 -->

注:

<!-- source: EN PDF p82; unit 909 -->

rknn\_set\_input\_shapes インターフェイスが入力テンソルが 4 次元で fmt が NHWC であること、または入力テンソルが 4 次元ではなく fmt が UNDEFINED であることを必要とする場合。

<!-- source: EN PDF p82; unit 910 -->

rknn\_set\_input\_shapes が呼び出される前に、RKNN\_QUERY\_CURRENT プレフィックスが付いたコマンドを使用してクエリされた形状情報は無効です。

<!-- source: EN PDF p82; unit 911 -->

4 円 カンファレンス

<!-- source: EN PDF p82; unit 912 -->

現在の入力形状を設定した後、入力 Tensor の形状情報が cur\_input\_attrs 配列に格納されていると仮定します。一般的な API インターフェイスを例として、C コードの例は次のとおりです。

<!-- source: EN PDF p82; unit 913 -->

```text
// Set input information
rknn_input inputs[io_num.n_input];
memset(inputs, 0, io_num.n_input * sizeof(rknn_input));
for (int i = 0; i < io_num.n_input; i++)
{
  int height = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[1] :
cur_input_attrs[i].dims[2];
  int width = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[2] :
cur_input_attrs[i].dims[3];
  cv::resize(imgs[i], imgs[i], cv::Size(width, height));
  inputs[i].index = i;
  inputs[i].pass_through = 0;
  inputs[i].type = RKNN_TENSOR_UINT8;
  inputs[i].fmt = RKNN_TENSOR_NHWC;
  inputs[i].buf = imgs[i].data;
  inputs[i].size = imgs[i].total() * imgs[i].channels();
}

// After converting the input data into the correct format, put it into the input buffer
ret = rknn_inputs_set(ctx, io_num.n_input, inputs);
if (ret < 0)
{
  printf("rknn_input_set fail! ret=%d\n", ret);
  return -1;
}

// Inferences
printf("Begin perf ...\n");
double total_time = 0;
for (int i = 0; i < loop_count; ++i)
{
  int64_t start_us = getCurrentTimeUs();
  ret = rknn_run(ctx, NULL);
  int64_t elapse_us = getCurrentTimeUs() - start_us;
  if (ret < 0)
  {
    printf("rknn run error %d\n", ret);
    return -1;
  }
  total_time += elapse_us / 1000.f;
  printf("%4d: Elapse Time = %.2fms, FPS = %.2f\n", i, elapse_us / 1000.f, 1000.f * 1000.f / elapse_us);
}
printf("Avg FPS = %.3f\n", loop_count * 1000.f / total_time);

// Get output results
rknn_output outputs[io_num.n_output];
memset(outputs, 0, io_num.n_output * sizeof(rknn_output));
for (uint32_t i = 0; i < io_num.n_output; ++i)
{
  outputs[i].want_float = 1;
  outputs[i].index = i;
  outputs[i].is_prealloc = 0;
}

ret = rknn_outputs_get(ctx, io_num.n_output, outputs, NULL);
if (ret < 0)
{
  printf("rknn_outputs_get fail! ret=%d\n", ret);
  return ret;
}

//Release the output buffer
ret = rknn_outputs_release(ctx, io_num.n_output, outputs);
```

<!-- source: EN PDF p83; unit 915 -->

##### 5\.4.4.2 ゼロコピー API {#5442-zero-copy-api}

<!-- source: EN PDF p83; unit 916 -->

ゼロコピー API の場合、初期化が成功した後、rknn\_query() を介して RKNN モデルでサポートされている入力形状リストをクエリでき、rknn\_create\_mem() インターフェイスを呼び出すことで割り当てられた入出力メモリをクエリできます。次に、rknn\_set\_input\_shapes() インターフェイスを呼び出し、各入力形状情報を含む rknn\_tensor\_attr 配列ポインタを渡して、現在の推論に使用される形状を設定します。設定が成功した後、rknn\_query() を再度呼び出して、入力形状と出力形状をクエリできます。最後に、rknn\_set\_io\_mem() インターフェイスを呼び出して、必要な入出力メモリを設定します。入力シェイプを切り替えるたびに、新しいシェイプを設定し、新しいシェイプのデータを準備して、rknn\_set\_io\_mem() インターフェイスを再度呼び出す必要があります。推論前に入力シェイプを切り替える必要がない場合は、rknn\_set\_input\_shapes() インターフェイスを繰り返し呼び出す必要はありません。一般的な使用プロセスを次の図に示します。

<!-- source: EN PDF p84; unit 917 -->

![図 5-11 動的形状入力インターフェースのゼロコピー API 呼び出しプロセス](/docs/rockchip-rknn-sdk-user-guide/assets/en-p084-figure-01.webp)

<!-- source: EN PDF p84; unit 918 -->

図 5-11 動的形状入力インターフェースのゼロコピー API 呼び出しプロセス

<!-- source: EN PDF p85; unit 919 -->

初期化、RKNNモデルがサポートする入力形状リストの問い合わせ、入力形状の設定は上記の一般的なAPIと同様であるため、ここでは説明を省略します。違いは、入力形状を設定した後に使用されるインターフェイスです。ゼロコピー推論の C コードの例は次のとおりです。

<!-- source: EN PDF p85; unit 920 -->

```text
// Create the largest input tensor memory
rknn_tensor_mem *input_mems[io_num.n_input];
for (int i = 0; i < io_num.n_input; i++) {
  // default input type is int8 (normalize and quantize need compute in outside)
  // if set uint8, will fuse normalize and quantize to npu
  input_attrs[i].type = RKNN_TENSOR_UINT8;
  // default fmt is NHWC, npu only support NHWC in zero copy mode
  input_attrs[i].fmt = RKNN_TENSOR_NHWC;
  input_mems[i] = rknn_create_mem(ctx, input_attrs[i].size_with_stride);
...
// Create the largest output tensor memory
rknn_tensor_mem *output_mems[io_num.n_output];
for (uint32_t i = 0; i < io_num.n_output; ++i) {
  // default output type is depend on model, this require float32 to compute top5
  // allocate float32 output tensor
  int output_size = output_attrs[i].size * sizeof(float);
  output_mems[i] = rknn_create_mem(ctx, output_size);
...
// Load the input and set the model input shape. This is called once each time the input shape is switched.
for (int s = 0; s < shape_num; ++s) {
  for (int i = 0; i < io_num.n_input; i++) {
    for (int j = 0; j < input_attrs[i].n_dims; ++j) {
      input_attrs[i].dims[j] = shape_range[i].dyn_range[s][j];
  ....
  ret = rknn_set_input_shapes(ctx, io_num.n_input, input_attrs);
  if (ret < 0) {
    fprintf(stderr, "rknn_set_input_shape error! ret=%d\n", ret);
    return -1;
  ...
  // Get the input and output shape of the current inference
  printf("current input tensors:\n");
  rknn_tensor_attr cur_input_attrs[io_num.n_input];
  memset(cur_input_attrs, 0, io_num.n_input * sizeof(rknn_tensor_attr));
  for (uint32_t i = 0; i < io_num.n_input; i++) {
    cur_input_attrs[i].index = i;
    // query info
    ret = rknn_query(ctx, RKNN_QUERY_CURRENT_INPUT_ATTR, &(cur_input_attrs[i]), sizeof(rknn_tensor_attr));

    if (ret < 0) {
      printf("rknn_init error! ret=%d\n", ret);
      return -1;
  dump_tensor_attr(&cur_input_attrs[i]);
  ...
  printf("current output tensors:\n");
  rknn_tensor_attr cur_output_attrs[io_num.n_output];
  memset(cur_output_attrs, 0, io_num.n_output * sizeof(rknn_tensor_attr));
  for (uint32_t i = 0; i < io_num.n_output; i++) {
    cur_output_attrs[i].index = i;
    // query info
    ret = rknn_query(ctx, RKNN_QUERY_CURRENT_OUTPUT_ATTR, &(cur_output_attrs[i]),
sizeof(rknn_tensor_attr));
     if (ret != RKNN_SUCC) {
       printf("rknn_query fail! ret=%d\n", ret);
       return -1;
   dump_tensor_attr(&cur_output_attrs[i]);
   ...
   // Specify the number of NPU cores, only 3588/3576 is supported
   rknn_set_core_mask(ctx, (rknn_core_mask)core_mask);

   // Set input information
   rknn_input inputs[io_num.n_input];
   memset(inputs, 0, io_num.n_input * sizeof(rknn_input));
   std::vector<cv::Mat> resize_imgs;
   resize_imgs.resize(io_num.n_input);
   for (int i = 0; i < io_num.n_input; i++) {
     int height = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[1] :
 cur_input_attrs[i].dims[2];
     int width = cur_input_attrs[i].fmt == RKNN_TENSOR_NHWC ? cur_input_attrs[i].dims[2] :
 cur_input_attrs[i].dims[3];
     int stride = cur_input_attrs[i].w_stride;
     cv::resize(imgs[i], resize_imgs[i], cv::Size(width, height));
     int input_size = resize_imgs[i].total() * resize_imgs[i].channels();
     // Copy external data to zero-copy input buffer
     if (width == stride)
       memcpy(input_mems[i]->virt_addr, resize_imgs[i].data, input_size);
     else {
       int height = cur_input_attrs[i].dims[1];
       int channel = cur_input_attrs[i].dims[3];
       // copy from src to dst with stride
       uint8_t *src_ptr = resize_imgs[i].data;
       uint8_t *dst_ptr = (uint8_t *)input_mems[i]->virt_addr;
       // width-channel elements
       int src_wc_elems = width * channel;
       int dst_wc_elems = stride * channel;
       for (int b = 0; b < cur_input_attrs[i].dims[0]; b++) {
         for (int h = 0; h < height; ++h) {
           memcpy(dst_ptr, src_ptr, src_wc_elems);
           src_ptr += src_wc_elems;
           dst_ptr += dst_wc_elems;
    ....
   // Update input zero-copy buffer
   for (int i = 0; i < io_num.n_input; i++) {
     cur_input_attrs[i].type = RKNN_TENSOR_UINT8;
     ret = rknn_set_io_mem(ctx, input_mems[i], &cur_input_attrs[i]);
     if (ret < 0) {
       printf("rknn_set_io_mem fail! ret=%d\n", ret);
       return -1;
   ....
   // Update output zero-copy buffer
   for (uint32_t i = 0; i < io_num.n_output; ++i) {
     // default output type is depend on model, this require float32 to compute top5
     cur_output_attrs[i].type = RKNN_TENSOR_FLOAT32;
     cur_output_attrs[i].fmt = RKNN_TENSOR_NCHW;
     // set output memory and attribute
     ret = rknn_set_io_mem(ctx, output_mems[i], &cur_output_attrs[i]);
     if (ret < 0) {
       printf("rknn_set_io_mem fail! ret=%d\n", ret);
      return -1;
  ....
  // Inference
  printf("Begin perf ...\n");
  double total_time = 0;
  for (int i = 0; i < loop_count; ++i) {
    int64_t start_us = getCurrentTimeUs();
    ret = rknn_run(ctx, NULL);
    int64_t elapse_us = getCurrentTimeUs() - start_us;
    if (ret < 0) {
      printf("rknn run error %d\n", ret);
      return -1;
    ...
    total_time += elapse_us / 1000.f;
    printf("%4d: Elapse Time = %.2fms, FPS = %.2f\n", i, elapse_us / 1000.f, 1000.f * 1000.f / elapse_us);
  ...
  printf("Avg FPS = %.3f\n", loop_count * 1000.f / total_time);
```

<!-- source: EN PDF p87; unit 923 -->

注:

<!-- source: EN PDF p87; unit 924 -->

1 円 動的形状、入力バッファの形状とサイズの説明の場合の rknn\_set\_io\_mem() インターフェイス:

<!-- source: EN PDF p87; unit 925 -->

初期化が完了し、rknn\_set\_input\_shapes() インターフェイスを呼び出す前に、rknn\_query() インターフェイスは RKNN\_QUERY\_INPUT\_ATTR および RKNN\_QUERY\_OUTPUT\_ATTR を使用して、入力および出力テンソルの形状をクエリし、通常は最大サイズになります。ユーザーは、これら 2 つのコマンドで取得したサイズを使用して、入出力メモリを割り当てることができます。複数入力モデルがある場合、一部の入力の形状が最大ではない可能性があります。この場合、サポートされている形状の中から最大のサイズを検索し、最大の入出力メモリを割り当てる必要があります。

<!-- source: EN PDF p87; unit 926 -->

入力が非 4 次元の場合は、fmt=UNDEFINED を使用し、元のモデルの入力形状のバッファ サイズを渡します。入力形状は、入力形状とタイプに基づいて計算されます。

<!-- source: EN PDF p87; unit 927 -->

入力が4次元の場合、fmt=NHWCまたはNC1HWC2がサポートされると、対応するフィールドは、形やサイズを取得するのは、NHWCまたはNC1HWC2形状および対応するサイズのバッファに渡されます。

<!-- source: EN PDF p87; unit 928 -->

rknn\_query() インターフェイスでは、フラグが RKNN\_QUERY\_CURRENT\_INPUT\_ATTR および RKNN\_QUERY\_CURRENT\_OUTPUT\_ATTR の場合、元のモデルの入出力形状が取得され、形式は NHWC または UNDEFINED になります。フラグが RKNN\_QUERY\_CURRENT\_NATIVE\_INPUT\_ATTR および RKNN\_QUERY\_CURRENT\_NATIVE\_OUTPUT\_ATTR の場合、NPU に最適なパフォーマンスでモデルの入出力を取得し、形式は NHWC または NC1HWC2 です。

<!-- source: EN PDF p87; unit 929 -->

2\. rknn\_set\_io\_mem() インターフェイスで使われるバッファの配列形式が NHWC の場合、 rknn\_tensor\_attr の形状と fmt は RKNN\_QUERY\_CURRENT\_INPUT\_ATTR によってクエリされた情報に従って設定する必要があります。 バッファの配列フォーマットが NC1HWC2 の場合、 rk\_QUERY\_CURRENT\_INPUT\_ATTR に指定した の形状と fmt を KR\_AT\_ATRKNN\_CURRRETOR にセットする必要があります。

<!-- source: EN PDF p87; unit 930 -->

完全な動的シェイプ C API デモについては、(https://github.com/airockchip/rknn-toolkit2/tree/ma ster/rknpu2/examples/rknn\_dynamic\_shape\_input\_demo) を参照してください。

<!-- source: EN PDF p88; unit 931 -->

### 5\.5 カスタム演算子 {#55-custom-operators}

<!-- source: EN PDF p88; unit 932 -->

#### 5\.5.1 はじめに {#551-introduction}

<!-- source: EN PDF p88; unit 933 -->

RKNN SDK はカスタム オペレーターのメカニズムを提供し、開発者が RKNN モデルの推論でカスタム オペレーターを定義して実行できるようにします。カスタム オペレーターを実装することにより、開発者は特定のハードウェア (CPU または GPU) に合わせてモデル関数を拡張および最適化し、ハードウェア リソースを最大限に活用し、推論速度を向上させることができます。同時に、カスタム オペレーターを開発するには、正確さとパフォーマンスを確保するために、ディープ ラーニング コンピューティングの原理とターゲット ハードウェア プラットフォームの特性を深く理解する必要があります。現在、ONNX モデルのカスタム オペレーターのみがサポートされています。

<!-- source: EN PDF p88; unit 934 -->

RKNN カスタム オペレーターには主に 2 つの主要な手順が含まれます。

<!-- source: EN PDF p88; unit 935 -->

RKNN-Toolkit2 を使用してカスタム オペレーターを登録し、RKNN モデルをエクスポートします。

<!-- source: EN PDF p88; unit 936 -->

カスタム オペレーターの C コード実装を作成し、RKNN API を介してロード、登録、実行します。

<!-- source: EN PDF p89; unit 937 -->

![図 5-12 カスタム オペレータの登録の完全なプロセス](/docs/rockchip-rknn-sdk-user-guide/assets/en-p089-figure-01.webp)

<!-- source: EN PDF p89; unit 938 -->

図 5-12 カスタム オペレータの登録の完全なプロセス

<!-- source: EN PDF p90; unit 939 -->

#### 5\.5.2 全体的なプロセス {#552-overall-process}

<!-- source: EN PDF p90; unit 940 -->

##### 5\.5.2.1 RKNN-Toolkit2 を使用してカスタム オペレーターを登録し、RKNN モデルをエクスポートする {#5521-use-rknn-toolkit2-to-register-custom-operators-and-export-rknn-models}

<!-- source: EN PDF p90; unit 941 -->

1\。 onnx モデルの準備: ONNX 仕様に従って、ユーザーはカスタム オペレーターの演算タイプ、名前、属性、入力/出力番号を設計し、オペレーターを onnx のトポロジ グラフの位置に挿入します。ユーザーは、onnx パッケージによって提供される API を使用して、onnx モデルを設計およびエクスポートします。

<!-- source: EN PDF p90; unit 942 -->

2\。カスタム オペレーター Python クラスを実装します。これには主に 2 つの関数インターフェイス、shape\_infer() と compute() が含まれ、rknn.reg\_custom\_op() を呼び出してオペレーターを登録します。

<!-- source: EN PDF p90; unit 943 -->

3\。 rknn.build() が正常に実行された場合は、推論を実行できます。そうでない場合は、ステップ 2 でshape\_infer() コードの実装を確認する必要があります。その後、シミュレーションを実行します。シミュレーション結果が正しい場合は、rknn.export\_rknn() インターフェイスを呼び出して RKNN モデルをエクスポートできます。それ以外の場合は、ステップ 2 の compute() コードを確認する必要があります。

<!-- source: EN PDF p90; unit 944 -->

##### 5\.5.2.2 カスタム オペレーターの C コード実装。RKNN API を介してロード、登録、実行します。 {#5522-c-code-implementation-of-the-custom-operator-load-register-and-execute-through-rknn-api}

<!-- source: EN PDF p90; unit 945 -->

1\。 rknn\_custom\_op.h の rknn\_custom\_op クラスに基づいて、カスタム オペレーターの C コード実装を作成します。書き込みが完了したら、rknn\_custom\_opクラスの情報を記入します。

<!-- source: EN PDF p90; unit 946 -->

2\。 rknn\_register\_custom\_ops() を呼び出して、rknn\_custom\_op クラスの情報を登録します。

<!-- source: EN PDF p90; unit 947 -->

3\。モデルの構築と推論については、一般 API またはゼロコピー API のプロセスを参照してください。モデルの詳細なログとダンプ機能をオンにして、カスタム オペレーターの実装が正しいことを確認できます。

<!-- source: EN PDF p90; unit 948 -->

##### 5\.5.2.3 RKNN-Toolkit2 デバイス接続推論または精度分析を使用する {#5523-use-rknn-toolkit2-device-connected-inference-or-accuracy-analysis}

<!-- source: EN PDF p90; unit 949 -->

ユーザーがカスタム オペレーターを含むモデルでデバイス接続精度解析を実行する必要がある場合は、カスタム オペレーターのコールバック関数実装コードを .so にコンパイルし、指定されたパスに配置して、rknn\_server を再起動する必要があります。詳細については、第 5.5.4.4 章を参照してください。

<!-- source: EN PDF p90; unit 950 -->

#### 5\.5.3 Python プロセス {#553-python-process}

<!-- source: EN PDF p90; unit 951 -->

現在、カスタム演算子をサポートしているのは onnx モデルのみであり、ユーザーは RKNN でサポートされている非 ONNX 標準演算子を追加できます。

<!-- source: EN PDF p90; unit 952 -->

非 ONNX 標準カスタム オペレータの追加は、ONNX オペレータ リストに存在しない新しいオペレータを追加するために使用されます。 ONNX 仕様を満たすことに加えて、オペレータは次の規則も満たす必要があります。

<!-- source: EN PDF p90; unit 953 -->

オペレーターの op\_type を ONNX 標準オペレーターと同じにすることはできません。 「cst」文字から始めることをお勧めします。

<!-- source: EN PDF p90; unit 954 -->

演算子は、各入出力の形状、データ型などを含め、他の演算子との接続関係を持たなければなりません。

<!-- source: EN PDF p90; unit 955 -->

演算子の入力属性は、単一の値または bool、int32、float32、および int64 型の配列をサポートします。

<!-- source: EN PDF p90; unit 956 -->

演算子定数入力は、bool、int32、float32、および int64 型をサポートします。この型は、量子化されていない ONNX モデルのデータ型を指します。

<!-- source: EN PDF p90; unit 957 -->

非 ONNX 標準演算子は ONNX SPEC の標準演算子ではないためです。したがって、ユーザーは、ONNX API または他のフレームワークの API を介して、非 ONNX 標準オペレーターを含む ONNX モデルを構築し、エクスポートする必要があります。

<!-- source: EN PDF p90; unit 958 -->

利便性のために、Softmaxの定義の簡単な変更は、ノンONNX標準演算子cstSoftmaxを含むONNXモデルを作成する例として使用されます。 変更方法は以下です。

<!-- source: EN PDF p91; unit 959 -->

```text
import onnx

path="test_softmax.onnx"
model=onnx.load(path)

for node in model.graph.node:
  if node.op_type =="Softmax":
    node.op_type = "cstSoftmax"
    ... # Modify the attribute definition of cstSoftmax, etc
onnx.save(model, "./test_softmax_custom.onnx")
```

<!-- source: EN PDF p91; unit 960 -->

カスタム オペレーターを含む onnx モデルを構築した後、Netron を使用して ONNX モデルを開いて、カスタム オペレーターが仕様を満たしているかどうかを確認できます。次に、次のようにカスタム オペレーター クラスを実装できます (カスタム Softmax を例にします)。

<!-- source: EN PDF p91; unit 961 -->

```text
import numpy as np
from rknn.api.custom_op import get_node_attr
class cstSoftmax:
  op_type = 'cstSoftmax'
  def shape_infer(self, node, in_shapes, in_dtypes):
    out_shapes = in_shapes.copy()
    out_dtypes = in_dtypes.copy()
    return out_shapes, out_dtypes
  def compute(self, node, inputs):
    x = inputs[0]
    axis = get_node_attr(node, 'axis')
    x_max = np.max(x, axis=axis, keepdims=True)
    tmp = np.exp(x - x_max)
    s = np.sum(tmp, axis=axis, keepdims=True)
    outputs = [tmp / s]
    return outputs
```

<!-- source: EN PDF p91; unit 962 -->

カスタム演算子は Python クラスである必要があります。

<!-- source: EN PDF p91; unit 963 -->

カスタム オペレーター クラスには、ONNX のカスタム オペレーター タイプの名前と一致する op\_type という名前の文字列変数が含まれている必要があります。

<!-- source: EN PDF p91; unit 964 -->

カスタム演算子クラスには、メンバー関数shape\_infer(self, node, in\_shapes, in\_dtypes)が含まれている必要があります。関数名とパラメータ名は一致している必要があります。一致していないとエラーが報告されます。この関数は、カスタム オペレーターの形状推論に使用されます。ノードの中には ONNX のオペレーター ノード オブジェクトがあり、これにはカスタム オペレーターの属性と入出力情報が含まれます。 in\_shapes は演算子のすべての入力の形状情報であり、形式は [shape\_0,shape\_1, ...] で、リスト内の形状のタイプはリストです。 in\_dtypes は演算子へのすべての入力の dtype 情報で、形式は [dtype\_0, dtype\_1, ...] で、リスト内の dtype の型は numpy の dtype です。さらに、この関数はオペレーターのすべての出力シェイプ情報と dtype 情報を返す必要があり、その形式は in\_shapes および in\_dtypes と一貫しています。

<!-- source: EN PDF p91; unit 965 -->

カスタム演算子クラスにはメンバー関数 compute(self, node, inputs) が含まれている必要があり、関数名とパラメーター名は一貫している必要があります。一貫していない場合はエラーが報告されます。この関数はカスタム演算子の推論に使用されます。ノードの中には ONNX のオペレーター ノード オブジェクトがあり、これにはカスタム オペレーターの属性と入出力情報が含まれます。 inputs は演算子の入力データで、形式は [array\_0, array\_1, ...] で、リスト内の dtype の型は numpy の ndarray です。さらに、この関数は、オペレーターのすべての出力データを入力と同じ形式で返す必要があります。

<!-- source: EN PDF p92; unit 966 -->

カスタム オペレーターにカスタム属性が含まれている場合は、rknn.api.custom\_op import get\_node\_attr からカスタム オペレーターの属性値を取得できます。

<!-- source: EN PDF p92; unit 967 -->

カスタム オペレーター クラスが完了したら、rknn.reg\_custom\_op() を通じてオペレーター クラスを登録できます。登録後、rknn.build() を呼び出して RKNN モデルを変換および生成できます。カスタム演算子クラスにより、モデル変換や推論などの通常の機能を保証できます。具体的な実装は次のとおりです (カスタム Softmax を例として取り上げます)。

<!-- source: EN PDF p92; unit 968 -->

```text
from rknn.api import RKNN
# Create RKNN object
rknn = RKNN(verbose=True)

# Pre-process config
print('--> Config model')
rknn.config(mean_values=[103.94, 116.78, 123.68], std_values=[58.82, 58.82, 58.82], quant_img_RGB2BGR=True,
target_platform='rk3566')
print('done')

print('--> Register cstSoftmax op')
ret = rknn.reg_custom_op(cstSoftmax())
if ret != 0:
  print('Register cstSoftmax op failed!')
  exit(ret)
print('done')

print('--> Loading model')
ret = rknn.load_onnx(model='mobilenet_v2.onnx')
if ret != 0:
  print('Load model failed!')
  exit(ret)
print('done')

# Build model
print('--> Building model')
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
if ret != 0:
  print('Build model failed!')
  exit(ret)
print('done')
```

<!-- source: EN PDF p92; unit 969 -->

rknn.reg\_custom\_op() は、rknn.config() と rknn.load\_xxx() の間で呼び出す必要があります。

<!-- source: EN PDF p92; unit 970 -->

#### 5\.5.4 C API のデプロイメント {#554-c-api-deployment}

<!-- source: EN PDF p92; unit 971 -->

カスタム オペレーターを使用して RKNN モデルを取得した後、デプロイメントのために C API の呼び出しを開始します。まず、カスタム オペレーターの構造とインターフェイスは rknn\_custom\_op.h にあり、開発者プログラムはこのヘッド ファイルをインクルードする必要があります。カスタム演算子を使用するプロセスを次の図に示します。

<!-- source: EN PDF p93; unit 972 -->

![図 5-13 カスタム オペレータを登録するための C API 呼び出しプロセス](/docs/rockchip-rknn-sdk-user-guide/assets/en-p093-figure-01.webp)

<!-- source: EN PDF p93; unit 973 -->

図 5-13 カスタム オペレータを登録するための C API 呼び出しプロセス

<!-- source: EN PDF p94; unit 974 -->

##### 5\.5.4.1 カスタム演算子構造の初期化 {#5541-initialize-custom-operator-structure}

<!-- source: EN PDF p94; unit 975 -->

rknn コンテキストを作成した後、開発者は rknn\_custom\_op 構造を作成し、カスタム オペレーター情報を設定する必要があります。オペレータ情報には次のものが含まれます。

<!-- source: EN PDF p94; unit 976 -->

version: オペレーターのバージョン。

<!-- source: EN PDF p94; unit 977 -->

target: オペレーターの実行バックエンド。現在、CPU と GPU をサポートしています。

<!-- source: EN PDF p94; unit 978 -->

op\_type: 演算子のタイプ。ONNX モデルのタイプと同じです。

<!-- source: EN PDF p94; unit 979 -->

cl\_kernel\_name: OpenCL コードの cl\_kernel 関数名。 GPU オペレーターを登録するときに構成する必要があります。

<!-- source: EN PDF p94; unit 980 -->

cl\_kernel\_source: カスタム オペレーターの .cl ファイルまたは OpenCL カーネル文字列のフル パス。 cl\_source\_size=0 の場合、.cl ファイルのフル パスを表します。 cl\_source\_size&gt;0 の場合、OpenCL カーネル コード文字列を表します。 GPU オペレーターを登録するときに構成する必要があります。

<!-- source: EN PDF p94; unit 981 -->

cl\_source\_size: cl\_kernel\_source のサイズ。サイズが 0 に等しい場合は特殊なケースであり、cl\_kernel\_source がパスであることを意味します。

<!-- source: EN PDF p94; unit 982 -->

cl\_build\_options: OpenCL カーネル コンパイル オプション。文字列として渡されます。 GPU オペレーターを登録するときに構成する必要があります。

<!-- source: EN PDF p94; unit 983 -->

init: オプション。rknn\_register\_custom\_ops で 1 回呼び出されます。

<!-- source: EN PDF p94; unit 984 -->

prepare: オプション、前処理コールバック関数です。 rknn\_run が prepare および compute/compute\_native コールバック関数を実行するたびに、実行順序は最初に prepare、最後に compute/compute\_native となります。

<!-- source: EN PDF p94; unit 985 -->

compute: 実装する必要があります。演算子計算コールバック関数。その入出力は NCHW float32 形式のデータです (nx モデルでは、入出力が int64 データ型の場合、int64 形式のデータになります)

<!-- source: EN PDF p94; unit 986 -->

compute\_native: 予約されています。NULL に設定してください。

<!-- source: EN PDF p94; unit 987 -->

destroy: オプション。rknn\_destory で 1 回実行されます。

<!-- source: EN PDF p94; unit 988 -->

init/prepare/compute コールバック関数のパラメータ定義仕様は次のとおりです。

<!-- source: EN PDF p94; unit 989 -->

rknn\_custom\_op\_context\* op\_ctx: op コールバック関数のコンテキスト情報

<!-- source: EN PDF p94; unit 990 -->

rknn\_custom\_op\_tensor\* 入力: op 入力テンソル データと情報

<!-- source: EN PDF p94; unit 991 -->

uint32\_t n\_inputs: 演算入力の数

<!-- source: EN PDF p94; unit 992 -->

rknn\_custom\_op\_tensor\* 出力: op 出力テンソル データと情報

<!-- source: EN PDF p94; unit 993 -->

uint32\_t n\_outputs: 演算出力の数

<!-- source: EN PDF p94; unit 994 -->

destroy コールバック関数にはパラメータが 1 つだけあります: rknn\_custom\_op\_context\* op\_ctx。

<!-- source: EN PDF p94; unit 995 -->

rknn\_custom\_op\_context

<!-- source: EN PDF p94; unit 996 -->

ターゲット (実行バックエンド デバイス)、GPU コンテキスト、カスタム オペレーター プライベート コンテキスト、および priv\_data が含まれます。このうち priv\_data は開発者によって管理されます (割り当て、読み取り、書き込み、および破棄)。 GPU コンテキストには、cl\_context、cl\_command\_queue、および cl\_kernel ポインターが含まれており、これらを強制型変換に渡して、対応する OpenCL オブジェクトを取得できます。

<!-- source: EN PDF p94; unit 997 -->

priv\_data は、ユーザーが構成するかどうかを選択できるポインターです。通常の使用法は、ユーザーが init() コールバック関数でリソースを作成し、priv\_data にメモリ アドレスをポイントし、prepare()/compute() コールバック関数で適用し、最後に destroy() コールバック関数内の destroy リソースで適用することです。

<!-- source: EN PDF p94; unit 998 -->

rknn\_custom\_op\_tensor

<!-- source: EN PDF p94; unit 999 -->

テンソル名、形状、サイズ、量子化パラメータ、仮想ベースアドレス、fd、データオフセット、その他の情報を含む入出力テンソル情報を表します。

<!-- source: EN PDF p95; unit 1000 -->

ユーザーは、コールバック compute() コールバック関数でオペレーターの入力および出力 Tensor メモリを作成する必要はありません。 compute() コールバック関数を開始すると、仮想アドレスに対応するデータが準備されます。仮想アドレスの計算式は、Tensor の実効アドレス = 仮想ベース アドレス + データ オフセットです。 mem メンバーの virt\_addr は仮想ベース アドレスを表し、mem メンバーのオフセットはデータ オフセット (バイト単位) を表します。ユーザーは、前の層オペレーターによって計算された出力データを指すコールバック関数内の入力テンソルの実効アドレスと、次の層オペレーターに送信される入力の出力テンソル ポイントの実効アドレスを読み取ることができます。

<!-- source: EN PDF p95; unit 1001 -->

rknn\_custom\_op\_attr

<!-- source: EN PDF p95; unit 1002 -->

開発者は、rknn\_custom\_op\_get\_op\_attr() インターフェイスを呼び出して属性フィールドに渡すことにより、属性情報を取得します。属性情報はrknn\_custom\_op\_attrで表されます。 rknn\_custom\_op\_attr 内の void 型バッファー、dtype、要素数はメモリ セグメントを表します。開発者は、dtype に基づいて C/C++ でバッファ ポインタ型を強制的にキャストすることで、対応する数値型の配列を取得できます。

<!-- source: EN PDF p95; unit 1003 -->

###### 5\.5.4.1.1 初期化コールバック関数 {#55411-init-callback-function}

<!-- source: EN PDF p95; unit 1004 -->

これは、オペレーター情報の解析や、一時バッファーの割り当てなど、一時バッファーまたは入出力バッファーの初期化に使用されます。 init コールバック関数のサンプルコードは次のとおりです。

<!-- source: EN PDF p95; unit 1005 -->

CPUオペレーター:

<!-- source: EN PDF p95; unit 1006 -->

```text
/**
* cpu kernel init callback for custom op
*/
int custom_op_init_callback(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t n_inputs,
              rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  printf("custom_op_init_callback\n");
  // create tmp buffer
  float* tmp_buffer = (float*)malloc(inputs[0].attr.n_elems * sizeof(float));
  op_ctx->priv_data = tmp_buffer;
  return 0;
}
```

<!-- source: EN PDF p95; unit 1007 -->

GPU オペレーター:

<!-- source: EN PDF p95; unit 1008 -->

```text
/**
* opencl kernel init callback for custom op
* */
int relu_init_callback_gpu(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t n_inputs,
             rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  printf("relu_init_callback_gpu\n");
  // 获取opencl context
  cl_context cl_ctx = (cl_context)op_ctx->gpu_ctx.cl_context;

  // create tmp cl buffer
  cl_mem* memObject = (cl_mem*)malloc(sizeof(cl_mem) * 2);
  memObject[0] = clCreateBuffer(cl_ctx, CL_MEM_READ_WRITE, inputs[0].attr.size, NULL, NULL);
  memObject[1] = clCreateBuffer(cl_ctx, CL_MEM_READ_WRITE, outputs[0].attr.size, NULL, NULL);
  op_ctx->priv_data = memObject;
  return 0;
}
```

<!-- source: EN PDF p96; unit 1009 -->

###### 5\.5.4.1.2 コールバック関数の準備 {#55412-prepare-callback-function}

<!-- source: EN PDF p96; unit 1010 -->

このコールバック関数はフレーム推論ごとに呼び出され、現在は将来のために予約されています。

<!-- source: EN PDF p96; unit 1011 -->

###### 5\.5.4.1.3 コールバック関数の計算 {#55413-compute-callback-function}

<!-- source: EN PDF p96; unit 1012 -->

これはカスタム演算子の計算関数であり、開発者は NCHW または UNDEFINED 形式および float32 データ型で入出力のコア関数を完了する必要があります。

<!-- source: EN PDF p96; unit 1013 -->

1 円 計算コールバック(CPU)

<!-- source: EN PDF p96; unit 1014 -->

ソフトマックス関数を実行すると仮定すると、CPU オペレーターの計算関数は次の例のようになります。

<!-- source: EN PDF p96; unit 1015 -->

```text
/**
* float32 kernel implemetation sample for custom op
* */
int compute_custom_softmax_float32(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t
n_inputs,
                 rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  unsigned char* in_ptr = (unsigned char*)inputs[0].mem.virt_addr + inputs[0].mem.offset;
  unsigned char* out_ptr = (unsigned char*)outputs[0].mem.virt_addr + outputs[0].mem.offset;
  int axis = 0;
  const float* in_data = (const float*)in_ptr;
  float* out_data = (float*)out_ptr;
  std::string name = "";
  rknn_custom_op_attr op_name;
  rknn_custom_op_get_op_attr(op_ctx, "name", &op_name);
  if (op_name.n_elems > 0 && op_name.dtype == RKNN_TENSOR_UINT8) {
    name = (char*)op_name.data;
  }

  rknn_custom_op_attr op_attr;
  rknn_custom_op_get_op_attr(op_ctx, "axis", &op_attr);
  if (op_attr.n_elems == 1 && op_attr.dtype == RKNN_TENSOR_INT64) {
    axis = ((int64_t*)op_attr.data)[0];
  }

  printf("op name = %s, axis = %d\n", name.c_str(), axis);
  float* tmp_buffer = (float*)op_ctx->priv_data;
  // kernel implemetation for custom op
  {
    int inside = 1;
    int outside = 1;
    int channel = 1;

    while (axis < 0) {
      axis += inputs[0].attr.n_dims;
    }

    for (int i = 0; i < axis; i++) {
      outside *= inputs[0].attr.dims[i];
    }
    channel = inputs[0].attr.dims[axis];
    for (int i = axis; i < inputs[0].attr.n_dims; i++) {
      inside *= inputs[0].attr.dims[i];
    }
    for (int y = 0; y < outside; y++) {
      const float* src_y = in_data + y * inside;
      float* dst_y = out_data + y * inside;
      float max_data = -FLT_MAX;
      float sum_data = 0.0f;

      for (int i = 0; i < inside; ++i) {
        max_data = fmaxf(max_data, src_y[i]);
      }
      for (int i = 0; i < inside; ++i) {
        tmp_buffer[i] = expf(src_y[i] - max_data);
        sum_data += tmp_buffer[i];
      }
      for (int i = 0; i < inside; ++i) {
        dst_y[i] = tmp_buffer[i] / sum_data;
      }
    }
  }
  return 0;
}
```

<!-- source: EN PDF p97; unit 1017 -->

. . 計算コールバック(GPU)

<!-- source: EN PDF p97; unit 1018 -->

GPU オペレーターの場合、開発者はコールバック関数で次の手順を実行できます。

<!-- source: EN PDF p97; unit 1019 -->

開発者は、rknn\_custom\_op\_context の gpu\_ctx から cl\_context、cl\_command\_queue、および cl\_kernel オブジェクトを取得できます。このプロセスでは、開発者はデータ型変換を実行する必要があります。

<!-- source: EN PDF p97; unit 1020 -->

必要に応じて、ユーザーが作成した op 入力または出力の cl\_mem オブジェクト バッファー。

<!-- source: EN PDF p97; unit 1021 -->

cl\_kernel の関数引数を設定します。

<!-- source: EN PDF p97; unit 1022 -->

OpenCL カーネルの入力バッファ データは現在、float データ型のみをサポートしています。他のタイプはサポートされていません。

<!-- source: EN PDF p97; unit 1023 -->

ゼロコピー利用の場合、開発者はclImportMemoryARMを使用して、入力テンソルのメモリをOpenCLでマッピングするのを支援することができます。入力テンソルには既に入力データが含まれているため、開発者は再びそれをコピーする必要はありません。このプロセスは、initコールバック関数で処理することができ、その後、priv\_mem構造はpriv\_dataメンバーに記録することができます。最後に、priv\_mem構造をreveと使用して、comput_dataを呼び出します。

<!-- source: EN PDF p97; unit 1024 -->

cl\_kernel をブロック方式で実行します。

<!-- source: EN PDF p97; unit 1025 -->

CL カーネル内の入力データは、NCHW 形式で提供されます。

<!-- source: EN PDF p97; unit 1026 -->

GPU 操作の完了後に CPU がデータにアクセスする必要がある場合、開発者はデータを読み取る前に rknn\_mem\_sync 関数を呼び出して出力 Tensor のキャッシュを更新する必要があります。

<!-- source: EN PDF p97; unit 1027 -->

開発者がカスタム レイヤーを実装して relu 関数を完成させたいと考えているとします。 GPU オペレーター計算関数の例は次のとおりです。

<!-- source: EN PDF p97; unit 1028 -->

```text
/**
* opencl kernel init callback for custom op
* */
int compute_custom_relu_float32(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t
num_inputs,
                rknn_custom_op_tensor* outputs, uint32_t num_outputs)
{
   std::string name = "";
   rknn_custom_op_attr op_name;
   rknn_custom_op_get_op_attr(op_ctx, "name", &op_name);
   if (op_name.n_elems > 0 && op_name.dtype == RKNN_TENSOR_UINT8) {
     name = (char*)op_name.data;
   }

   // // save input npy
   // char output_path[PATH_MAX];
   // sprintf(output_path, "%s/cpu_input%d.npy", ".", 0);
   // save_npy(output_path, (float*)in_data, &inputs[0].attr);

   // get context
   cl_context cl_ctx = (cl_context)op_ctx->gpu_ctx.cl_context;

   // get command queue
   cl_command_queue queue = (cl_command_queue)op_ctx->gpu_ctx.cl_command_queue;

   // get kernel
   cl_kernel kernel = (cl_kernel)op_ctx->gpu_ctx.cl_kernel;

   // import input/output buffer
   const cl_import_properties_arm props[3] = {
     CL_IMPORT_TYPE_ARM,
     CL_IMPORT_TYPE_DMA_BUF_ARM,
     0,
   };

   cl_int status;
   cl_mem inObject = clImportMemoryARM(cl_ctx, CL_MEM_READ_WRITE, props, &inputs[0].mem.fd,
                     inputs[0].mem.offset + inputs[0].mem.size, &status);
   if (status != CL_SUCCESS) {
     printf("Tensor: %s clImportMemoryARM failed\n", inputs[0].attr.name);
   }
   cl_mem outObject = clImportMemoryARM(cl_ctx, CL_MEM_READ_WRITE, props, &outputs[0].mem.fd,
                     outputs[0].mem.offset + outputs[0].mem.size, &status);
   if (status != CL_SUCCESS) {
     printf("Tensor: %s clImportMemoryARM failed\n", outputs[0].attr.name);
   }

   int in_type_bytes = get_type_bytes(inputs[0].attr.type);
   int out_type_bytes = get_type_bytes(outputs[0].attr.type);
   int in_offset = inputs[0].mem.offset / in_type_bytes;
   int out_offset = outputs[0].mem.offset / out_type_bytes;
   unsigned int elems = inputs[0].attr.n_elems;

   // set kernel args
   int argIndex = 0;
   clSetKernelArg(kernel, argIndex++, sizeof(cl_mem), &inObject);
   clSetKernelArg(kernel, argIndex++, sizeof(cl_mem), &outObject);
   clSetKernelArg(kernel, argIndex++, sizeof(int), &in_offset);
   clSetKernelArg(kernel, argIndex++, sizeof(int), &out_offset);
   clSetKernelArg(kernel, argIndex++, sizeof(unsigned int), &elems);

   // set global worksize
   const size_t global_work_size[3] = {elems, 1, 1};
  // enqueueNDRangeKernel
  clEnqueueNDRangeKernel(queue, kernel, 1, NULL, global_work_size, NULL, 0, NULL, NULL);

  // finish command queue
  clFinish(queue);

  // //cpu access data after sync to device
  // rknn_mem_sync(&outputs[0].mem, RKNN_MEMORY_SYNC_FROM_DEVICE);
  // // save output npy
  // char output_path[PATH_MAX];
  // sprintf(output_path, "%s/cpu_output%d.npy", ".", 0);
  // unsigned char* out_data = (unsigned char*)outputs[0].mem.virt_addr+outputs[0].mem.offset;
  // save_npy(output_path, (float*)out_data, &inputs[0].attr);
  return 0;
}
```

<!-- source: EN PDF p99; unit 1031 -->

###### 5\.5.4.1.4 コールバック関数の破棄 {#55414-destroy-callback-function}

<!-- source: EN PDF p99; unit 1032 -->

これは、カスタム オペレーターの一時バッファーまたは入出力バッファーを破棄するために使用されます。一時バッファを破棄するサンプルコードは次のとおりです。

<!-- source: EN PDF p99; unit 1033 -->

CPUオペレーター

<!-- source: EN PDF p99; unit 1034 -->

```text
/**
* cpu kernel destroy callback for custom op
*/
int custom_op_destroy_callback(rknn_custom_op_context* op_ctx)
{
  printf("custom_op_destroy_callback\n");
  // clear tmp buffer
  free(op_ctx->priv_data);
  return 0;
}
```

<!-- source: EN PDF p99; unit 1035 -->

GPUオペレーター

<!-- source: EN PDF p99; unit 1036 -->

```text
/**
* opencl kernel destroy callback for custom op
*/
int relu_destroy_callback_gpu(rknn_custom_op_context* op_ctx)
{
  // clear tmp buffer
  printf("relu_destroy_callback_gpu\n");
  cl_mem* memObject = (cl_mem*)op_ctx->priv_data;
  clReleaseMemObject(memObject[0]);
  clReleaseMemObject(memObject[1]);
  free(memObject);
  return 0;
}
```

<!-- source: EN PDF p100; unit 1037 -->

##### 5\.5.4.2 カスタム オペレータの登録 {#5542-register-custom-operator}

<!-- source: EN PDF p100; unit 1038 -->

rknn\_custom\_op 構造体を設定した後、rknn\_register\_custom\_ops() を呼び出して rknn\_context に登録する必要があります。このインターフェイスは、複数のカスタム オペレーターの同時登録をサポートします。

<!-- source: EN PDF p100; unit 1039 -->

CPU のコンピュートコールバック関数をコンパイルした後、"cstSoftmax" と "ArgMax" という CPU カスタム演算子を登録するためのコード例は次のとおりです。

<!-- source: EN PDF p100; unit 1040 -->

CPUオペレーター

<!-- source: EN PDF p100; unit 1041 -->

```text
// CPU operators
rknn_custom_op user_op[2];
memset(user_op, 0, 2 * sizeof(rknn_custom_op));
strncpy(user_op[0].op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op[0].version = 1;
user_op[0].target = RKNN_TARGET_TYPE_CPU;
user_op[0].init = custom_op_init_callback;
user_op[0].compute = compute_custom_softmax_float32;
user_op[0].destroy = custom_op_destroy_callback;

strncpy(user_op[1].op_type, "ArgMax", RKNN_MAX_NAME_LEN - 1);
user_op[1].version = 1;
user_op[1].target = RKNN_TARGET_TYPE_CPU;
user_op[1].init = custom_op_init_callback;
user_op[1].compute = compute_custom_argmax_float32;
user_op[1].destroy = custom_op_destroy_callback;

ret = rknn_register_custom_ops(ctx, user_op, 2);
if (ret < 0) {
  printf("rknn_register_custom_ops fail! ret = %d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p100; unit 1042 -->

GPUオペレーター

<!-- source: EN PDF p100; unit 1043 -->

GPU オペレーターの場合、OpenCL カーネル登録は定数文字列またはファイル パスの 2 つの方法でサポートされます。 rknn\_custom\_op 構造体の cl\_source\_size が 0 の場合、 cl\_kernel\_source は OpenCL カーネルのファイル パスを表します。 cl\_source\_size が 0 より大きい場合、 cl\_kernel\_source は OpenCL カーネル関数文字列を表します。 relu 関数を文字列として保存した OpenCL カーネルのサンプル コードは次のとおりです。

<!-- source: EN PDF p100; unit 1044 -->

```text
char* cl_kernel_source = "#pragma OPENCL EXTENSION cl_arm_printf : enable"
  "#pragma OPENCL EXTENSION cl_khr_fp16 : enable "
  " __kernel void relu_float(__global const float* input, __global float* output, int "
  "in_offset, int out_offset, const unsigned int elems) "
  "{"
  " int gid = get_global_id(0);"
  " if (gid < elems) {"
  " float in_value = input[in_offset + gid];"
  " output[out_offset + gid] = in_value >= 0.f ? in_value : 0.f;"
  " }"
  "}"
  "__kernel void relu_half(__global const half* input, __global half* output, int in_offset, "
  "int out_offset, const unsigned int elems)"
  "{"
  " int gid = get_global_id(0);"
  " if (gid < elems) {"
  " half in_value = input[in_offset + gid];"
  " output[out_offset + gid] = in_value >= 0.f ? in_value : 0.f;"
  " }"
  "}";
```

<!-- source: EN PDF p101; unit 1046 -->

OpenCL カーネル関数と GPU コンピューティング コールバック関数が完了したら、rknn\_custom\_op 構造体配列を設定し、GPU オペレーターを登録できます。 GPU オペレーターを登録するサンプル コードは次のとおりです。

<!-- source: EN PDF p101; unit 1047 -->

```text
// GPU operators
rknn_custom_op user_op[1];
memset(user_op, 0, sizeof(rknn_custom_op));
strncpy(user_op->op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op->version = 1;
user_op->target = RKNN_TARGET_TYPE_GPU;
user_op->init = relu_init_callback_gpu;
user_op->compute = compute_custom_relu_float32;
user_op->destroy = relu_destroy_callback_gpu;
#ifdef LOAD_FROM_PATH
user_op->cl_kernel_source = "./custom_op.cl";
user_op->cl_source_size = 0;
#else
user_op->cl_kernel_source = cl_kernel_source;
user_op->cl_source_size = strlen(cl_kernel_source);
#endif
strcpy(user_op->cl_kernel_name, "relu_float");

ret = rknn_register_custom_ops(ctx, user_op, 1);
if (ret < 0) {
  printf("rknn_register_custom_ops fail! ret = %d\n", ret);
  return -1;
}
```

<!-- source: EN PDF p101; unit 1048 -->

このインターフェイスを登録して呼び出す前に、カスタム オペレーターの op\_type を明確に定義し、オペレーター情報を準備して、rknn\_custom\_op 配列を構成する必要があります。各タイプのカスタム オペレーターは登録インターフェイスを 1 回呼び出す必要があり、ネットワーク上の同じタイプのオペレーターは 1 回だけ呼び出す必要があります。

<!-- source: EN PDF p101; unit 1049 -->

##### 5\.5.4.3 モデル推論 {#5543-model-inference}

<!-- source: EN PDF p101; unit 1050 -->

すべての演算子を登録した後、一般 API またはゼロコピー API プロセスを使用して推論を完了できます。

<!-- source: EN PDF p101; unit 1051 -->

##### 5\.5.4.4 接続されたデバイスの精度分析 {#5544-connected-device-accuracy-analysis}

<!-- source: EN PDF p101; unit 1052 -->

カスタム オペレーターのボード接続デバッグ機能には、rknn\_server バージョン &gt;= 1.6.0 が必要です。

<!-- source: EN PDF p101; unit 1053 -->

接続されたデバッグ中に、rknn\_server は dlopen を使用して、ユーザーがコンパイルしたカスタム オペレーター プラグイン ライブラリを特定のディレクトリから開き、オペレーター情報を取得します。プラグイン ライブラリにカスタム オペレーターを登録するには、ユーザーは get\_rknn\_custom\_op( ) という関数を実装する必要があります。

<!-- source: EN PDF p101; unit 1054 -->

ユーザーがカスタム オペレーターを含むモデルに対して接続デバイスの精度解析を実行する必要がある場合、具体的な手順は次のとおりです。

<!-- source: EN PDF p101; unit 1055 -->

1\。 get\_rknn\_custom\_op() 関数と必要なコールバック関数を実装し、システムに対応したライブラリにコンパイルします。コンパイルされたプラグイン ライブラリ名には「librkcst\_」という接頭辞を付ける必要があります。たとえば、ライブラリ名は librkcst\_relu.so です。

<!-- source: EN PDF p101; unit 1056 -->

2\。プラグインを /vendor/lib64/ (Android arm64-v8a) または /usr/lib/rknpu/op\_plugins (Linux) に配置します。

<!-- source: EN PDF p102; unit 1057 -->

3\。コンピューター上で RKNN-Toolkit2 の Python インターフェイスを使用して、接続されたデバイスの精度分析を実行します。

<!-- source: EN PDF p102; unit 1058 -->

get\_rknn\_custom\_op 関数のサンプル コードは次のとおりです。

<!-- source: EN PDF p102; unit 1059 -->

```text
/**
 * To obtain operator information to be registered, a plugin library must have one and only one of this function.
 */
RKNN_CUSTOM_OP_EXPORT rknn_custom_op* get_rknn_custom_op()
{
  // register a custom op
  memset(&user_op, 0, sizeof(rknn_custom_op));
  strncpy(user_op.op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
  user_op.version = 1;
  user_op.target = RKNN_TARGET_TYPE_CPU;
  user_op.init = custom_op_init_callback;
  user_op.compute = compute_custom_softmax_float32;
  user_op.destroy = custom_op_destroy_callback;
  return &user_op;
}
```

<!-- source: EN PDF p102; unit 1060 -->

get\_rknn\_custom\_op 関数は、RKNN\_CUSTOM\_OP\_EXPORT 属性を追加して、プラグインが get\_rknn\_custom\_op 関数シンボルをエクスポートできるようにする必要があります。

<!-- source: EN PDF p102; unit 1061 -->

rknn\_server は、dlopen を呼び出して特定のディレクトリにあるすべてのライブラリ ファイル ハンドルを取得し、dlsym 関数を使用して get\_rknn\_custom\_op 関数ポインタを取得します。カスタム演算子構造は、関数ポインターを呼び出すことで取得できます。サンプルコードは次のとおりです。

<!-- source: EN PDF p102; unit 1062 -->

```text
std::vector<std::string> get_all_plugin_paths(std::string plugin_dir)
{
  std::vector<std::string> plugin_paths;
  if (access(plugin_dir.c_str(), 0) != 0) {
    fprintf(stderr, "Can not access plugin directory: %s, please check it!\n", plugin_dir.c_str());
  }

  DIR* dir;
  struct dirent* ent;
  const char* prefix = RKNN_CSTOP_PLUGIN_PREFIX; // All library file names should start with this prefix

  if ((dir = opendir(plugin_dir.c_str())) != NULL) {
    while ((ent = readdir(dir)) != NULL) {
      if (ent->d_type == DT_REG) {
        const char* filename = ent->d_name;
        size_t len = strlen(filename);

        if (len > 10 && strncmp(filename, prefix, strlen(prefix)) == 0) {
          printf("Found plugin: %s file in %s\n", filename, plugin_dir.c_str());
          plugin_paths.push_back(plugin_dir + "/" + filename);
        }
      }
    }
    closedir(dir);
  } else {
    fprintf(stderr, "Unable to open directory");
  }
  return plugin_paths;
}

// the default path of the custom operator plugin libraries
std::string plugin_dir =
#if defined(__ANDROID__)
# if defined(__aarch64__)
  "/vendor/lib64/";
# else
  "/vendor/lib/";
# endif // __aarch64__
#elif defined(__linux__)
  "/usr/lib/rknpu/op_plugins/";
#endif

std::vector<std::string> plugin_paths = get_all_plugin_paths(plugin_dir);
std::vector<void*> so_handles;
for (auto path : plugin_paths) {
  printf("load plugin %s\n", path.c_str());
  void* plugin_lib = dlopen(path.c_str(), RTLD_NOW);
  char* error = dlerror();
  if (error != NULL) {
    fprintf(stderr, "dlopen %s fail: %s.\nPlease try to set 'export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:%s'\n",
        path.c_str(), error, plugin_dir.c_str());
    dlclose(plugin_lib);
    return -1;
  }
  printf("dlopen %s successfully!\n", path.c_str());
  get_custom_op_func custom_op_func = (get_custom_op_func)dlsym(plugin_lib, "get_rknn_custom_op");
  error = dlerror();
  if (error != NULL) {
    fprintf(stderr, "dlsym fail: %s\n", error);
    dlclose(plugin_lib);
    return -1;
  }

  rknn_custom_op* user_op = custom_op_func();
  ret = rknn_register_custom_ops(ctx, user_op, 1);
  if (ret < 0) {
    printf("rknn_register_custom_ops fail! ret = %d\n", ret);
    return -1;
  }
  so_handles.push_back(plugin_lib);
}
```

<!-- source: EN PDF p103; unit 1064 -->

プラグイン ライブラリには次の注意事項があります。

<!-- source: EN PDF p103; unit 1065 -->

カスタム オペレーター プラグイン ライブラリには 1 つのカスタム オペレーターのみを登録できます。複数のカスタム オペレーターを登録する必要がある場合は、複数のプラグイン ライブラリを作成する必要があります。

<!-- source: EN PDF p103; unit 1066 -->

プラグイン ライブラリの名前は、「librkcst\_」で始まり .so で終わる必要があります。

<!-- source: EN PDF p103; unit 1067 -->

C++ コードで実装されたプラグイン ライブラリの場合、C インターフェイスで関数シンボルを正しく開くには、関数定義の前後に次のマクロを追加する必要があります。

<!-- source: EN PDF p104; unit 1068 -->

```text
#ifdef __cplusplus
extern "C" {
#endif

//code

#ifdef __cplusplus
} // extern "C"
#endif
```

<!-- source: EN PDF p104; unit 1069 -->

dlopen がプラグイン ライブラリのロードに失敗した場合は、LD\_LIBRARY\_PATH 環境変数が設定されているかどうかを確認し、プラグイン ライブラリを含むディレクトリが指定されたパスに含まれていることを確認する必要があります。

<!-- source: EN PDF p104; unit 1070 -->

### 5\.6 マルチバッチ命令 {#56-multi-batch-instruction}

<!-- source: EN PDF p104; unit 1071 -->

#### 5\.6.1 マルチバッチの原則 {#561-multi-batch-principle}

<!-- source: EN PDF p104; unit 1072 -->

RK3588 NPU 内には 3 つのコアがあり、RK3576 NPU 内には 2 つのコアがあります。マルチバッチ推論をより効率的に行うために、マルチバッチ推論方法が提供されています。複数のバッチが有効な場合、コンテキストをコピーするために rknn\_dup\_context が内部的に呼び出されます (rknn\_dup\_context はコンテキストの内部のみをコピーし、重みは再利用されます)。 rknn\_batch\_size=2 の場合は 1 回コピーし、rknn\_batch\_size &gt;=3 の場合は 2 回コピーします (同時に動作するコアは 3 つだけなので、メモリの無駄を避けるためにコピーは 2 回のみです)。各コンテキスト core\_mask は 0 に設定され、複数のコア内での自動スケジューリングが可能になります。 rknn\_run() が実行されると、スレッド プールが内部的に作成され、3 つのスレッドが呼び出されて 3 つのコンテキストを同時に推論します。

<!-- source: EN PDF p104; unit 1073 -->

![図 5-14 マルチバッチの内部原理](/docs/rockchip-rknn-sdk-user-guide/assets/en-p104-figure-01.webp)

<!-- source: EN PDF p104; unit 1074 -->

図 5-14 マルチバッチの内部原理

<!-- source: EN PDF p105; unit 1075 -->

#### 5\.6.2 マルチバッチの使用 {#562-multi-batch-usage}

<!-- source: EN PDF p105; unit 1076 -->

マルチバッチの使用方法は次のとおりです。

<!-- source: EN PDF p105; unit 1077 -->

1\。 Python でマルチバッチ設定を有効にします。

<!-- source: EN PDF p105; unit 1078 -->

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt', rknn_batch_size=3)
```

<!-- source: EN PDF p105; unit 1079 -->

最適なパフォーマンスを達成するために、 rknn\_batch\_size は RK3588 の 3 個で、RK3576 では 2 個に 2 個を 1 つずつ 複数回 推奨します。

<!-- source: EN PDF p105; unit 1080 -->

. . コピーゼロインターフェイスを使用することをお勧めします

<!-- source: EN PDF p105; unit 1081 -->

#### 5\.6.3 マルチバッチ入出力設定 {#563-multi-batch-input-and-output-settings}

<!-- source: EN PDF p105; unit 1082 -->

マルチバッチ機能がオンの場合、クエリされる入出力サイズは、マルチバッチ機能がオフの場合の rknn\_batch\_size 倍になります。各コンテキストは独自の入力オフセットを計算し、この入力オフセットに従って推論のために入力データを取得し、次に独自の出力オフセットを計算し、この出力オフセットに従って独自の出力を書き込みます。 2 番目のバッチを例にとると、入力オフセットはクエリされた input\_size を rknn\_batch\_size で割ったもので、出力オフセットはクエリされた Output\_size を rknn\_batch\_size で割ったものです。

<!-- source: EN PDF p105; unit 1083 -->

![図 5-15 マルチバッチの内部入力および出力アドレス オフセット](/docs/rockchip-rknn-sdk-user-guide/assets/en-p105-figure-01.webp)

<!-- source: EN PDF p105; unit 1084 -->

図 5-15 マルチバッチの内部入力および出力アドレス オフセット

<!-- source: EN PDF p106; unit 1085 -->

### 5\.7 RK3588/RK3576 NPU SRAMの特長 {#57-rk3588rk3576-npu-sram}

<!-- source: EN PDF p106; unit 1086 -->

RK3588 SOC には内部に SRAM 1MB が含まれており、そのうちの 956KB は SOC 上のさまざまな IP で使用できます。 RKNPU の指定割り当てをサポートします。

<!-- source: EN PDF p106; unit 1087 -->

RK3576 SOC には内部に SRAM 512KB が含まれており、そのうちの 480KB は SOC 上のさまざまな IP で使用できます。 RKNPU の指定割り当てをサポートします。

<!-- source: EN PDF p106; unit 1088 -->

SRAM は、RKNPU アプリケーションが DDR 帯域幅の圧力を軽減するのに役立ちますが、推論時間に一定の影響を与える可能性があります。

<!-- source: EN PDF p106; unit 1089 -->

#### 5\.7.1 RKNPU の環境要件 {#571-rknpu-environmental-requirements}

<!-- source: EN PDF p106; unit 1090 -->

##### 5\.7.1.1 カーネル環境要件 {#5711-kernel-environment-requirements}

<!-- source: EN PDF p106; unit 1091 -->

RKNPU ドライバーのバージョン&gt;=0.8.0

<!-- source: EN PDF p106; unit 1092 -->

カーネル構成で CONFIG\_ROCKCHIP\_RKNPU\_SRAM=y を有効にする必要があります

<!-- source: EN PDF p106; unit 1093 -->

Android システム設定パスは次のとおりです。

<!-- source: EN PDF p106; unit 1094 -->

```text
<path-to-your-kernel>/arch/arm64/configs/rockchip_defconfig
```

<!-- source: EN PDF p106; unit 1095 -->

Linux システム構成パスは次のとおりです。

<!-- source: EN PDF p106; unit 1096 -->

```text
<path-to-your-kernel>/arch/arm64/configs/rockchip_linux_defconfig
```

<!-- source: EN PDF p106; unit 1097 -->

カーネルの対応する DTS は、システム SRAM から RKNPU に割り当てられる必要があります。

<!-- source: EN PDF p106; unit 1098 -->

システムからRKNPUにSRAMの必要なサイズを割り当てます。 RK3588に割り当てることができる最大サイズは956KBであり、RK3576に割り当てることができる最大サイズは480KBであり、サイズは4K整列する必要があります。

<!-- source: EN PDF p106; unit 1099 -->

注: SRAM は、コーデック モジュールなどのデフォルト システムの他の IP に割り当てられている場合があります。各 IP に割り当てられた SRAM 領域は重複できません。重複すると、同時読み取りと書き込みによってデータの混乱が発生します。

<!-- source: EN PDF p106; unit 1100 -->

956KBをRK3588と480KBをRKNPU用RK3576に割り当てる例は次のとおりです。

<!-- source: EN PDF p106; unit 1101 -->

RK3588:

<!-- source: EN PDF p106; unit 1102 -->

```text
syssram: sram@ff001000 {
  compatible = "mmio-sram";
  reg = <0x0 0xff001000 0x0 0xef000>;

  #address-cells = <1>;
  #size-cells = <1>;
  ranges = <0x0 0x0 0xff001000 0xef000>;
  /* Allocate RKNPU SRAM /
  / start address and size should be 4k algin */
  rknpu_sram: rknpu_sram@0 {
    reg = <0x0 0xef000>; // 956KB
  };
};
```

<!-- source: EN PDF p106; unit 1103 -->

割り当てられた SRAM を RKNPU ノードにマウントし、以下に示すように dtsi ファイルを変更します。

<!-- source: EN PDF p107; unit 1104 -->

```text
<path-to-your-kernel>/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
```

<!-- source: EN PDF p107; unit 1105 -->

```text
rknpu: npu@fdab0000 {
  compatible = "rockchip,rk3588-rknpu";
  /* ... /
  / Add reference RKNPU sram */
  rockchip,sram = <&rknpu_sram>;
  status = "disabled";
};
```

<!-- source: EN PDF p107; unit 1106 -->

RK3576:

<!-- source: EN PDF p107; unit 1107 -->

```text
sram: sram@3ff88000 {
  compatible = "mmio-sram";
  reg = <0x0 0x3ff88000 0x0 0x78000>;

  #address-cells = <1>;
  #size-cells = <1>;
  ranges = <0x0 0x0 0x3ff88000 0x78000>;
  /* Allocate RKNPU SRAM /
  / start address and size should be 4k algin */
  rknpu_sram: rknpu-sram@0 {
      reg = <0x0 0x78000>; // 480KB
  };
};
```

<!-- source: EN PDF p107; unit 1108 -->

割り当てられた SRAM を RKNPU ノードにマウントし、以下に示すように dtsi ファイルを変更します。

<!-- source: EN PDF p107; unit 1109 -->

```text
<path-to-your-kernel>/arch/arm64/boot/dts/rockchip/rk3576.dtsi
```

<!-- source: EN PDF p107; unit 1110 -->

```text
rknpu: npu@27700000 {
  compatible = "rockchip,rk3576-rknpu";
  /* ... /
  / Add reference RKNPU sram */
  rockchip,sram = <&rknpu_sram>;
  status = "disabled";
};
```

<!-- source: EN PDF p107; unit 1111 -->

##### 5\.7.1.2 RKNN SDK バージョン要件 {#5712-rknn-sdk-version-requirments}

<!-- source: EN PDF p107; unit 1112 -->

RKNPU ランタイム ライブラリ (librknnrt.so) バージョン &gt;=1.6.0

<!-- source: EN PDF p107; unit 1113 -->

#### 5\.7.2 使用法 {#572-usage}

<!-- source: EN PDF p107; unit 1114 -->

このコンテキストで SRAM を有効にするには、rknn\_init() インターフェイスの flags パラメーターに RKNN\_FLAG\_ENABLE\_SRAM を指定します。

<!-- source: EN PDF p107; unit 1115 -->

たとえば:

<!-- source: EN PDF p107; unit 1116 -->

```text
ret = rknn_init(&ctx, rknn_model, size, RKNN_FLAG_ENABLE_SRAM, NULL);
```

<!-- source: EN PDF p107; unit 1117 -->

RKNN\_FLAG\_ENABLE\_SRAM が設定されている場合、システムの利用可能な SRAM から可能な限り多くのメモリがモデルの内部 Tensor メモリとして割り当てられます。

<!-- source: EN PDF p108; unit 1118 -->

注:

<!-- source: EN PDF p108; unit 1119 -->

SRAM が特定の rknn コンテキストによって占有されている場合、他の rknn コンテキストはこのセグメントの SRAM の再利用をサポートしません。 rknn\_api.h の RKNN\_FLAG\_SHARE\_SRAM 関数はまだ実装されていません。

<!-- source: EN PDF p108; unit 1120 -->

特定の rknn コンテキストがすべての SRAM を占有していない場合、残りの SRAM は他の rknn コンテキストで使用できます。

<!-- source: EN PDF p108; unit 1121 -->

#### 5\.7.3 デバッグ {#573-debug}

<!-- source: EN PDF p108; unit 1122 -->

##### 5\.7.3.1 SRAM イネーブルのクエリ {#5731-query-sram-enable}

<!-- source: EN PDF p108; unit 1123 -->

以下に示すように、RKNPU に指定された SRAM のアドレス範囲とサイズ情報を含む、ブート カーネル ログを通じて SRAM が有効になっているかどうかを確認します。

<!-- source: EN PDF p108; unit 1124 -->

```text
rk3588_s:/ # dmesg | grep rknpu -i
RKNPU fdab0000.npu: RKNPU: sram region: [0x00000000ff001000, 0x00000000ff0f0000), sram size: 0xef000
```

<!-- source: EN PDF p108; unit 1125 -->

##### 5\.7.3.2 SRAM 使用量のクエリ {#5732-query-sram-usage}

<!-- source: EN PDF p108; unit 1126 -->

SRAM の使用状況はノードを通じて照会できます

<!-- source: EN PDF p108; unit 1127 -->

以下は未使用の SRAM のビット チャートです。各点は 4K サイズを表します。

<!-- source: EN PDF p108; unit 1128 -->

```text
rk3588_s:/ # cat /sys/kernel/debug/rknpu/mm
SRAM bitmap: "*" - used, "." - free (1bit = 4KB)
[000] [................................]
[001] [................................]
[002] [................................]
[003] [................................]
[004] [................................]
[005] [................................]
[006] [................................]
[007] [...............]
SRAM total size: 978944, used: 0, free: 978944
# Unit is Byte
```

<!-- source: EN PDF p108; unit 1129 -->

以下は、512KB SRAM を使用した後のビットチャートです。

<!-- source: EN PDF p108; unit 1130 -->

```text
rk3588_s:/ # cat /sys/kernel/debug/rknpu/mm
SRAM bitmap: "*" - used, "." - free (1bit = 4KB)
[000] [********************************]
[001] [********************************]
[002] [********************************]
[003] [********************************]
[004] [................................]
[005] [................................]
[006] [................................]
[007] [...............]
SRAM total size: 978944, used: 524288, free: 454656
# Unit is Byte
```

<!-- source: EN PDF p109; unit 1131 -->

##### 5\.7.3.3 RKNN API を介した SRAM サイズのクエリ {#5733-query-sram-size-through-rknn-api}

<!-- source: EN PDF p109; unit 1132 -->

rknn\_query() の RKNN\_QUERY\_MEM\_SIZE インターフェイスを介して SRAM サイズ情報をクエリします。

<!-- source: EN PDF p109; unit 1133 -->

```text
typedef struct _rknn_mem_size {
  uint32_t total_weight_size;
  uint32_t total_internal_size;
  uint64_t total_dma_allocated_size;
  uint32_t total_sram_size;
  uint32_t free_sram_size;
  uint32_t reserved[10];
} rknn_mem_size;
```

<!-- source: EN PDF p109; unit 1134 -->

total\_sram\_size のうち、システムが RKNPU に割り当てた SRAM の合計サイズを示します。単位はバイトです。

<!-- source: EN PDF p109; unit 1135 -->

free\_sram\_size は残りの RKNPU が使用できる SRAM のサイズを示します。単位はバイトです

<!-- source: EN PDF p109; unit 1136 -->

##### 5\.7.3.4 モデルの SRAM 占有率のクエリ {#5734-query-model-sram-occupancy}

<!-- source: EN PDF p109; unit 1137 -->

RKNPU デバイス環境では、RKNN アプリケーションを実行して SRAM 使用量の予測を出力する前に、次の環境変数を設定します。

<!-- source: EN PDF p109; unit 1138 -->

```text
export RKNN_LOG_LEVEL=3
```

<!-- source: EN PDF p109; unit 1139 -->

次のログに示されている、内部割り当て SRAM の層占有率:

<!-- source: EN PDF p109; unit 1140 -->

```text
---------------------------------------------------------------------------
Total allocated Internal SRAM Size: 524288, Addr: [0xff3e0000, 0xff460000)
---------------------------------------------------------------------------
---------------------------------------------------------------------+----------------------------------+-----------
ID User Tensor DataType OrigShape NativeShape | [Start End) Size | SramHit
---------------------------------------------------------------------+----------------------------------+-----------
1 ConvRelu input0 INT8 (1,3,224,224) (1,1,224,224,3) | 0xff3b0000 0xff3d4c00 0x00024c00 | \
2 ConvRelu output2 INT8 (1,32,112,112) (1,2,112,112,16) | 0xff404c00 0xff466c00 0x00062000 |
0x0005b400
3 ConvRelu output4 INT8 (1,32,112,112) (1,4,112,112,16) | 0xff466c00 0xff52ac00 0x000c4000 |
0x00000000
4 ConvRelu output6 INT8 (1,64,112,112) (1,4,112,112,16) | 0xff52ac00*0xff5eec00 0x000c4000 |
0x00000000
5 ConvRelu output8 INT8 (1,64,56,56) (1,4,56,56,16) | 0xff3e0000 0xff411000 0x00031000 |
0x00031000
6 ConvRelu output10 INT8 (1,128,56,56) (1,8,56,56,16) | 0xff411000 0xff473000 0x00062000 |
0x0004f000
7 ConvRelu output12 INT8 (1,128,56,56) (1,8,56,56,16) | 0xff473000 0xff4d5000 0x00062000 |
0x00000000
8 ConvRelu output14 INT8 (1,128,56,56) (1,8,56,56,16) | 0xff3e0000 0xff442000 0x00062000 |
0x00062000
9 ConvRelu output16 INT8 (1,128,28,28) (1,8,28,28,16) | 0xff442000 0xff45a800 0x00018800 |
0x00018800
10 ConvRelu output18 INT8 (1,256,28,28) (1,16,28,28,16) | 0xff3e0000 0xff411000 0x00031000 |
0x00031000
11 ConvRelu output20 INT8 (1,256,28,28) (1,16,28,28,16) | 0xff411000 0xff442000 0x00031000 |
0x00031000
12 ConvRelu output22 INT8 (1,256,28,28) (1,16,28,28,16) | 0xff3e0000 0xff411000 0x00031000 |
0x00031000
13 ConvRelu output24 INT8 (1,256,14,14) (1,16,14,14,16) | 0xff411000 0xff41d400 0x0000c400 |
0x0000c400
14 ConvRelu output26 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
15 ConvRelu output28 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
16 ConvRelu output30 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
17 ConvRelu output32 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
18 ConvRelu output34 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
19 ConvRelu output36 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
20 ConvRelu output38 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
21 ConvRelu output40 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
22 ConvRelu output42 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
23 ConvRelu output44 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3f8800 0xff411000 0x00018800 |
0x00018800
24 ConvRelu output46 INT8 (1,512,14,14) (1,32,14,14,16) | 0xff3e0000 0xff3f8800 0x00018800 |
0x00018800
25 ConvRelu output48 INT8 (1,512,7,7) (1,33,7,7,16) | 0xff3f8800 0xff3ff000 0x00006800 | 0x00006800
26 ConvRelu output50 INT8 (1,1024,7,7) (1,67,7,7,16) | 0xff3e0000 0xff3ed000 0x0000d000 |
0x0000d000
27 ConvRelu output52 INT8 (1,1024,7,7) (1,67,7,7,16) | 0xff3ed000 0xff3fa000 0x0000d000 |
0x0000d000
28 AveragePool output54 INT8 (1,1024,7,7) (1,67,7,7,16) | 0xff3e0000 0xff3ed000 0x0000d000 |
0x0000d000
29 Conv output55 INT8 (1,1024,1,1) (1,64,1,1,16) | 0xff3ed000 0xff3ed400 0x00000400 | 0x00000400
30 Softmax output56 INT8 (1,1000,1,1) (1,64,1,1,16) | 0xff3e0000 0xff3e0400 0x00000400 |
0x00000400
31 OutputOperator output57 FLOAT (1,1000,1,1) (1,1000,1,1) | 0xff3ae000 0xff3aefa0 0x00000fa0 | \
---------------------------------------------------------------------+----------------------------------+-----------
----------------------------------------
Total Weight Memory Size: 4260864
Total Internal Memory Size: 2157568
Predict Internal Memory RW Amount: 11068320
Predict Weight Memory RW Amount: 4260832
Predict SRAM Hit RW Amount: 6688768
----------------------------------------
```

<!-- source: EN PDF p110; unit 1142 -->

上のテキスト チャートの SRAM ヒットは、現在のレイヤー テンソルによって占有される SRAM サイズです。これは、SRAM をオンにしない場合と比較して、サイズに対応する DDR 読み取りおよび書き込みデータの量が節約されることを意味します。

<!-- source: EN PDF p110; unit 1143 -->

SRAM ヒット RW 量の予測は、モデル SRAM 全体の読み取りおよび書き込み予測であり、SRAM がオンになっていない場合と比較して、各フレームに保存できる DDR 読み取りおよび書き込みデータの量を示します。

<!-- source: EN PDF p110; unit 1144 -->

注: Linux 環境のログはターミナルにリダイレクトされ、Android 環境のログは logcat にリダイレクトされます。

<!-- source: EN PDF p111; unit 1145 -->

### 5\.8 モデルの枝刈り {#58-model-pruning}

<!-- source: EN PDF p111; unit 1146 -->

モデルの枝刈りは一般に、非可逆枝刈りと可逆枝刈りの 2 つの方法に分類できます。 RKNN-Toolkit2のモデル枝刈りはロスレス枝刈りであるため、モデルの浮動小数点精度を劣化させることなくモデルサイズと計算量を削減できます。さらに、モデルの量子化精度も向上させることができます。

<!-- source: EN PDF p111; unit 1147 -->

ただし、すべてのモデルがロスレス プルーニングに使用できるわけではありません。ロスレス プルーニングは、モデルの重みの疎化度に基づいて、モデルに影響を与えない一部の重みと特徴チャネルを削除し、その結果、モデルのサイズと計算を削減します。モデル プルーニング構成が有効になった後 (rknn.config() の model\_pruning パラメーターを True に設定)、モデルは、モデル変換中に重みの疎化の程度に従って自動的に枝刈りされます。

<!-- source: EN PDF p111; unit 1148 -->

モデルが正常に枝刈りされると、次のように結果が出力されます。

<!-- source: EN PDF p111; unit 1149 -->

```text
I model_pruning results:

I Weight: -1.12145 MB (-6.9%)

I GFLOPs: -0.15563 (-13.4%)
```

<!-- source: EN PDF p111; unit 1150 -->

そのうち、重みカットオフ 1.12145 MB (6.9% を占める)、モデル計算は 0.15563 GFLOP (13.4% を占める) 削減されました。

<!-- source: EN PDF p111; unit 1151 -->

モデルのスパース性が不十分なためにプルーニングが失敗した場合、処理は行われないため (上記の情報も出力されません)、この構成は通常のモデル変換には影響しません。

<!-- source: EN PDF p111; unit 1152 -->

### 5\.9 モデルの暗号化 {#59-model-encryption}

<!-- source: EN PDF p111; unit 1153 -->

モデルの暗号化とは、RKNN モデルを生成した後にそれをさらに処理することを指します。 rknn.export\_rknn() によって生成されたモデルを使用すると、Netron などのサードパーティ ツールを通じてグラフ構造を表示できます。モデルが暗号化されると、Netron などのサードパーティ ツールは、対応するネットワーク構造を表示して重みを取得できなくなり、モデルが保護されます。現在の暗号化された RKNN モデルは、暗号化されていないモデルと同じように使用できます。 RKNPU デバイス推論中に変更を加える必要はありません。パスワード保護については今後検討してまいります。

<!-- source: EN PDF p111; unit 1154 -->

使用方法は次のとおりです。

<!-- source: EN PDF p111; unit 1155 -->

```text
# Create RKNN object
rknn = RKNN()
# Export encrypted RKNN model
crypt_level= 1
ret = rknn.export_encrypted_rknn_model("input.rknn", "encrypt.rknn", crypt_level)
if ret != 0:
  print('Encrypt RKNN model failed!')
```

<!-- source: EN PDF p111; unit 1156 -->

crypt\_level は、1、2、3 の 3 つのレベルがある暗号化レベルを指定するために使用されます。デフォルト値は 1 です。レベルが高いほど、セキュリティが強化され、復号化に時間がかかります。逆も同様です。

<!-- source: EN PDF p111; unit 1157 -->

対応プラットフォーム: RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B

<!-- source: EN PDF p112; unit 1158 -->

### 5\.10 キャッシュ可能なメモリの一貫性 {#510-cacheable-memory-consistency}

<!-- source: EN PDF p112; unit 1159 -->

キャッシュ可能なメモリの一貫性の問題は、CPU デバイスと NPU デバイスの両方がキャッシュ フラグを使用して同じメモリにアクセスすると、CPU がデータをデータ キャッシュにキャッシュすることを意味します。 NPU がアクセスする DDR データが CPU キャッシュと一致しない場合、データ読み取りエラーが発生します。したがって、CPU と NPU によってアクセスされる DDR メモリ データの一貫性を確保するには、リフレッシュ キャッシュ インターフェイスを呼び出す必要があります。この章では、同期データの方向と、rknn\_mem\_sync インターフェイスを使用してキャッシュを更新する方法を紹介します。

<!-- source: EN PDF p112; unit 1160 -->

#### 5\.10.1 キャッシュ可能なメモリ同期の方向 {#5101-direction-of-cacheable-memory-synchronization}

<!-- source: EN PDF p112; unit 1161 -->

CPU がキャッシュ可能なメモリにデータを書き込み、その後 NPU がメモリにアクセスするときは、CPU キャッシュ内のデータが DDR と同期していることを確認する必要があります。このときの同期の方向は CPU から NPU デバイスです。 NPU がデータの書き込みを完了すると、CPU はメモリへのアクセスを開始します。メモリにアクセスするときは、DDR データが CPU キャッシュ内のデータと一致していることを確認してください。このとき、同期の方向は NPU デバイスから CPU です。 RKNN C API は、キャッシュ可能なメモリ同期の方向を示す rknn\_mem\_sync\_mode 列挙型を提供します。データ構造は次のとおりです。

<!-- source: EN PDF p112; unit 1162 -->

```text
/*
  The mode to sync cacheable rknn memory.
*/
typedef enum _rknn_mem_sync_mode {
RKNN_MEMORY_SYNC_TO_DEVICE = 0x1, /* the mode used for consistency of device access after CPU accesses
data. */
RKNN_MEMORY_SYNC_FROM_DEVICE = 0x2, /* the mode used for consistency of CPU access after device
accesses data. */
RKNN_MEMORY_SYNC_BIDIRECTIONAL =
  RKNN_MEMORY_SYNC_TO_DEVICE | RKNN_MEMORY_SYNC_FROM_DEVICE, /* the mode used for
consistency of data access
between device and CPU in both directions. */
} rknn_mem_sync_mode;
```

<!-- source: EN PDF p112; unit 1163 -->

RKNN\_MEMORY\_SYNC\_TO\_DEVICE: データ同期方向が CPU から NPU デバイスであることを示します

<!-- source: EN PDF p112; unit 1164 -->

RKNN\_MEMORY\_SYNC\_FROM\_DEVICE: データ同期方向が NPU デバイスから CPU であることを示します

<!-- source: EN PDF p112; unit 1165 -->

RKNN\_MEMORY\_SYNC\_BIDIRECTIONAL: データが NPU と CPU の間で両方向に同期されていることを示します。この列挙は、同期されたデータの方向がユーザーに不明な場合に使用できます。

<!-- source: EN PDF p112; unit 1166 -->

データ同期の方向を明確にする場合は、冗長な CPU キャッシュ リフレッシュ アクションによって引き起こされるパフォーマンスの損失を避けるために、一方向の CPU キャッシュ リフレッシュ モードを使用することをお勧めします。

<!-- source: EN PDF p112; unit 1167 -->

#### 5\.10.2 キャッシュ可能なメモリの同期 {#5102-synchronizing-cacheable-memory}

<!-- source: EN PDF p112; unit 1168 -->

データ同期の方向を明確にした後、rknn\_mem\_sync インターフェイスを使用してキャッシュ可能なメモリを同期できます。インターフェイスの形式は次のとおりです。

<!-- source: EN PDF p112; unit 1169 -->

```text
int rknn_mem_sync(rknn_context context, rknn_tensor_mem* mem, rknn_mem_sync_mode mode);
```

<!-- source: EN PDF p113; unit 1170 -->

これらの中で、コンテキストはコンテキスト(デフォルトでは、RV1103/RV1103B/RV1106/RV1106Bプラットフォーム)で、memはrknn\_tensor\_mem\*ポインタタイプがrknn\_create\_memインターフェイスで返され、モードは同期データの方向を示します。

<!-- source: EN PDF p113; unit 1171 -->

### 5\.11 モデルのスパース推論 {#511-model-sparse-inference}

<!-- source: EN PDF p113; unit 1172 -->

トレーニングフェーズのモデル重量を自動でスパースし、スパール推論にRKNNを使うとモデル推論時間を短縮する機能です。現在、RK3576のみが機能しています。

<!-- source: EN PDF p113; unit 1173 -->

#### 5\.11.1 スパース性の原理 {#5111-sparsity-principle}

<!-- source: EN PDF p113; unit 1174 -->

モデルの重みの疎さは、トレーニング中にユーザー定義の方法でゼロにリセットされます。具体的な方法には、4:2 入力方向のスパース化、4:2 出力方向のスパース化、16:4 入力および出力のスパース化、および 16:4 のスパース化が含まれます。出力と入力のスパース化。 4:2 入力方向スパース化の実装原理を図 5-16 に示します。入力方向に沿ってモデルの重みを設定し、4 つの連続する値のうち 2 つをゼロに選択します。トレーニング スパース モデルの重みの指定された方向が 4 整列ではない場合、パディング操作が実行され、有効にするにはスパース ウェイト チャネルの数が 32 より大きくなければならないことに注意してください。

<!-- source: EN PDF p113; unit 1175 -->

![図 5-16 4:2 入力方向スパーシティの原理図](/docs/rockchip-rknn-sdk-user-guide/assets/en-p113-figure-01.webp)

<!-- source: EN PDF p113; unit 1176 -->

図 5-16 4:2 入力方向スパーシティの原理図

<!-- source: EN PDF p113; unit 1177 -->

4 種類の重みスパース記述を表 5-10 に示します。ここで、入力方向と出力方向は重みの方向です。たとえば、2 次元の畳み込み形状は C\_out × C\_in × K\_h × K\_w、入力方向は C\_in、出力方向は C\_out です。スパース率 75% の方法では、事前トレーニング モデルは非スパース モデルまたはスパース モデルのいずれかになります。スパース化後の精度の低下を軽減するために、事前トレーニング モデルとして 4:2 の入力/出力方向のスパース化モデルを使用することをお勧めします。

<!-- source: EN PDF p113; unit 1178 -->

表 5-10 モデルの重みスパース化命令

<!-- source: EN PDF p113; unit 1179 -->

| 散布方法 | スペーシャリティ率 | 仕様 |
| --- | --- | --- |
| 4:2入力方向の拡大 | 50% | 入力方向に沿って重量を分散 |
| 4:2出力方向の拡大 | 50% | 出力方向に沿って重量を分散 |
| 16:4 入力および出力の間隔 | 75% | 最初に 4:2 を入力方向に沿ってスパースします。出力方向に沿って 4:2 を間隔で間隔します |
| 16:4出力と入力のスパース | 75% | 出力方向に沿って最初のスパース4:2、その後、入力方向に沿って4:2をスパッセ |

<!-- source: EN PDF p114; unit 1181 -->

#### 5\.11.2 スパースモデルのトレーニング {#5112-training-the-sparse-model}

<!-- source: EN PDF p114; unit 1182 -->

1 円 まず、cudaが使用できることを確認し、 autosparsityパッケージをインストールします。

<!-- source: EN PDF p114; unit 1183 -->

```text
pip install autosparsity-1.0-cp38-cp38m-linux_x86_64.whl
```

<!-- source: EN PDF p114; unit 1184 -->

自動スパース性インストール パッケージのパスは https://github.com/airockchip/rknn-toolkit2/tree/master/autospa rsity/packages です。

<!-- source: EN PDF p114; unit 1185 -->

2\。自動スパース化の例として、torchvision の resnet50 の 4:2 入力方向スパース化を取り上げます。

<!-- source: EN PDF p114; unit 1186 -->

```text
import torch
import torchvision.models as models
from autosparsity.sparsity import sparsity_model

if __name__ == "__main__":
  model = models.resnet50(pretrained=True).cuda()
  optimizer = None
  mode = 0
  sparsity_model(model, optimizer, mode)
  model.eval()
  x = torch.randn((1,3,224,224)).cuda()
  torch.onnx.export(
  model, x, 'resnet50.onnx', input_names=['inputs'], output_names=['outputs']
  )
```

<!-- source: EN PDF p114; unit 1187 -->

カスタム モデルをスパース化するには、モデルのトレーニング前に sparsity\_model 関数を追加するだけです。参考例は以下の通りです。

<!-- source: EN PDF p114; unit 1188 -->

```text
# insert model autosparsity code before training
import torch
import torchvision.models as models
from autosparsity.sparsity import sparsity_model

...

model = models.resnet34(pretrained=True).cuda()
mode = 0
sparsity_model(model, optimizer, mode)

# normal training
x, y = DataLoader(args)
for epoch in range(epochs):
  y_pred = model(x)
  loss = loss_func(y_pred, y)
  loss.backward()
  optimizer.step()
  ...
```

<!-- source: EN PDF p115; unit 1190 -->

注: アテンション モデルのスパース トレーニングは、トレーニングされたフロントエンド モデルに依存します。したがって、スパース トレーニングを実行する前に、まず「良好な」効果を持つモデルをトレーニングし、このモデルに基づいてスパース トレーニングを実行してください。

<!-- source: EN PDF p115; unit 1191 -->

sparsity\_model 関数のパラメーターの説明は次のとおりです。

<!-- source: EN PDF p115; unit 1192 -->

表 5-11 sparsity\_model 関数のパラメータの説明

<!-- source: EN PDF p115; unit 1193 -->

| パラメータ | 仕様 |
| --- | --- |
| モデル | オリジナルトレーニングモデル |
| オプティマイザー | 元のオプティマイザ、デフォルトはなし |
| モード | 分散方式、オプション値が0, 1, 2, 3で、デフォルトは0です:4:2入力方向のスパース(50%のスパーソリティー率) 1:4:2出力方向のスパースリファイ(50%のスパーシリティレート) 2:16:4入力と出力のスパースリフィケーション(75%のスパースレート) 3:16:4出力と入力スパース(75%のスパースレート) |
| ライブラリ | ログレベル、オプションの値は 0, 1, 2, デフォルトは 2 0: エラー 1: エラーと警告 2: エラー, 警告と情報 |
| ホワイトリスト | スペシフィケーションでサポートされているモジュールのリスト、 1dのコンブ、2dのコンブ、3dのコンブ、3dのコンブ、リニア、マルチヘッドの保持、デフォルト [torch.nn.Linear、torch.nn.Conv2d] |
| 許可\_layer\_name | パーサフィケーションを可能にするレイヤー名。 ユーザーが設定すると、許可されたレイヤーのみがスパールされます。 デフォルトは None です。 |
| は、\_layer\_name を 削除しました。 | 層名をスパースすることは許可されていません。 ユーザが設定した時にこのレイヤーをスキップします。 デフォルト [] |
| 速い | マスクを計算するためにfastメソッドを使用するように設定すると、デフォルトはFalse(デフォルトマスクの計算方法は一部のモデルでは無効になります。もし、spパースエラーが報告された場合、このパラメータをTrueに設定してください) |

<!-- source: EN PDF p115; unit 1194 -->

#### 5\.11.3 RKNN スパース推論の使用法 {#5113-rknn-sparse-inference-usage}

<!-- source: EN PDF p115; unit 1195 -->

RKNN-Toolkit2 の config() インターフェースの "sparse\_infer" パラメータを通じてモデルのスパース性の開始と終了を設定します。対応するパラメータは True/False で、デフォルトは False です。スパース推論を有効にするためのリファレンス コードは次のとおりです。

<!-- source: EN PDF p115; unit 1196 -->

```text
rknn.config(target_platform=’rk3576’, sparse_infer=True)
```

<!-- source: EN PDF p115; unit 1197 -->

Python コードの完全なスパース推論は、https://github.com/airockchip/rknn-toolkit2/tree/m aster/autosparsity/examples にあります。

<!-- source: EN PDF p115; unit 1198 -->

C APIを使用してデプロイする場合は、最初にRKNN-Toolkit2を使用してconfig()インターフェースの「sparse\_infer」パラメータをTrueに設定してスパース推論を使用したRKNNモデルを生成し、次に一般APIインターフェース・プロセスまたはゼロコピー・インターフェース・プロセスを通常どおり呼び出します。

<!-- source: EN PDF p116; unit 1199 -->

推論に Python コードを使用する場合、RKNN オブジェクトを構築するときにverbose=Trueを設定して、各レイヤーの疎性のログ出力を有効にすることができます。推論に C API を使用する場合は、環境変数 RKNN\_LOG\_LEVEL=4 を設定して、各レイヤーの疎性のログ出力を有効にします。ログ情報は次のとおりです。

<!-- source: EN PDF p116; unit 1200 -->

![図 5-17 4:2 入力方向のスパース Python 印刷ログ](/docs/rockchip-rknn-sdk-user-guide/assets/en-p116-figure-01.webp)

| ログプレフィックス | ID | 操作タイプ | データ型 | ターゲット | 入力形状 | 出力形状 | サイクル数(DDR/NPU/合計) | スパース比率 | RW(KB) | フルネーム |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D RKNN: [14:58:09.324] | 0 | 入力演算子 | INT8 | CPU | \ | (1,3,224,224) | 0/0/0 | \ | 0 | InputOperator:入力 |
| D RKNN: [14:58:09.324] | 1 | コンレル | INT8 | NPU | (1,3,224,224),(64,3,7,7),(64) | (1,64,112,112) | 129458/1229312/1229312 | 0% | 159 | コンバージョン:/conv1/コンバージョン |
| D RKNN: [14:58:09.324] | 2 | マックスプール | INT8 | NPU | (1,64,112,112) | (1,64,56,56) | 134430/0/134430 | \ | 784 | MaxPool:/maxpool/MaxPool |
| D RKNN: [14:58:09.324] | 3 | コンレル | INT8 | NPU | (1,64,56,56),(64,32,1,1),(64) | (1,64,56,56) | 53807/25088/53807 | 50%(IC) | 196 | 変換:/layer1/layer1.0/conv1/Conv |
| D RKNN: [14:58:09.324] | 4 | コンレル | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 53532/112896/112896 | 50%(IC) | 194 | 変換:/layer1/layer1.0/conv2/Conv |
| D RKNN: [14:58:09.324] | 5 | コンバージョン | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256) | (1,256,56,56) | 134568/100352/134568 | 50%(IC) | 197 | 変換:/layer1/layer1.0/conv3/Conv |
| D RKNN: [14:58:09.324] | 6 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 242112/100352/242112 | 50%(IC) | 981 | 変換:/layer1/layer1.0/ダウンサンプル/ダウンサンプル.0/変換 |
| D RKNN: [14:58:09.324] | 7 | コンレル | INT8 | NPU | (1,256,56,56),(64,128,1,1),(64) | (1,64,56,56) | 134362/50176/134362 | 50%(IC) | 783 | 変換:/layer1/layer1.1/conv1/Conv |
| D RKNN: [14:58:09.324] | 8 | コンレル | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 53532/112896/112896 | 50%(IC) | 194 | 変換:/layer1/layer1.1/conv2/Conv |
| D RKNN: [14:58:09.324] | 9 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 242112/100352/242112 | 50%(IC) | 981 | 変換:/layer1/layer1.1/conv3/Conv |
| D RKNN: [14:58:09.324] | 10 | コンレル | INT8 | NPU | (1,256,56,56),(64,128,1,1),(64) | (1,64,56,56) | 134362/50176/134362 | 50%(IC) | 783 | 変換:/layer1/layer1.2/conv1/Conv |
| D RKNN: [14:58:09.324] | 11 | コンレル | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 53532/112896/112896 | 50%(IC) | 194 | 変換:/layer1/layer1.2/conv2/Conv |
| D RKNN: [14:58:09.324] | 12 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 242112/100352/242112 | 50%(IC) | 981 | 変換:/layer1/layer1.2/conv3/Conv |
| D RKNN: [14:58:09.324] | 13 | コンレル | INT8 | NPU | (1,256,56,56),(128,128,1,1),(128) | (1,128,56,56) | 161179/100352/161179 | 50%(IC) | 783 | 変換:/layer2/layer2.0/conv1/Conv |
| D RKNN: [14:58:09.324] | 14 | コンレル | INT8 | NPU | (1,128,56,56),(128,64,3,3),(128) | (1,128,28,28) | 66118/112896/112896 | 50%(IC) | 384 | 変換:/layer2/layer2.0/conv2/Conv |
| D RKNN: [14:58:09.324] | 15 | コンバージョン | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512) | (1,512,28,28) | 67215/50176/67215 | 50%(IC) | 98 | 変換:/layer2/layer2.0/conv3/Conv |
| D RKNN: [14:58:09.324] | 16 | ConvAddRelu | INT8 | NPU | (1,256,56,56),(512,128,1,1),(512),... | (1,512,28,28) | 214540/100352/214540 | 50%(IC) | 1172 | 変換:/layer2/layer2.0/ダウンサンプル/ダウンサンプル.0/変換 |
| D RKNN: [14:58:09.324] | 17 | コンレル | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 66804/50176/66804 | 50%(IC) | 389 | 変換:/layer2/layer2.1/conv1/Conv |
| D RKNN: [14:58:09.324] | 18 | コンレル | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 25789/112896/112896 | 50%(IC) | 90 | 変換:/layer2/layer2.1/conv2/Conv |
| D RKNN: [14:58:09.324] | 19 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 120988/50176/120988 | 50%(IC) | 490 | 変換:/layer2/layer2.1/conv3/Conv |
| D RKNN: [14:58:09.324] | 20 | コンレル | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 66804/50176/66804 | 50%(IC) | 389 | 変換:/layer2/layer2.2/conv1/Conv |
| D RKNN: [14:58:09.324] | 21 | コンレル | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 25789/112896/112896 | 50%(IC) | 90 | 変換:/layer2/layer2.2/conv2/Conv |
| D RKNN: [14:58:09.324] | 22 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 120988/50176/120988 | 50%(IC) | 490 | 変換:/layer2/layer2.2/conv3/Conv |
| D RKNN: [14:58:09.324] | 23 | コンレル | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 66804/50176/66804 | 50%(IC) | 389 | 変換:/layer2/layer2.3/conv1/Conv |
| D RKNN: [14:58:09.324] | 24 | コンレル | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 25789/112896/112896 | 50%(IC) | 90 | 変換:/layer2/layer2.3/conv2/Conv |
| D RKNN: [14:58:09.324] | 25 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 120988/50176/120988 | 50%(IC) | 490 | 変換:/layer2/layer2.3/conv3/Conv |
| D RKNN: [14:58:09.324] | 26 | コンレル | INT8 | NPU | (1,512,28,28),(256,256,1,1),(256) | (1,256,28,28) | 79835/100352/100352 | 50%(IC) | 386 | 変換:/layer3/layer3.0/conv1/Conv |
| D RKNN: [14:58:09.324] | 27 | コンレル | INT8 | NPU | (1,256,28,28),(256,256,3,3),(256) | (1,256,14,14) | 112894/119808/119808 | 0% | 774 | 変換:/layer3/layer3.0/conv2/Conv |

<!-- source: EN PDF p116; unit 1201 -->

図 5-17 4:2 入力方向のスパース Python 印刷ログ

<!-- source: EN PDF p116; unit 1202 -->

![図 5-18 4:2 入力方向スパース C API 印刷ログ](/docs/rockchip-rknn-sdk-user-guide/assets/en-p116-figure-02.webp)

| ID | 操作タイプ | データ型 | ターゲット | 入力形状 | 出力形状 | サイクル数(DDR/NPU/合計) | 時間(私たち) | Macの使用率(%) | 作業負荷(0/1) | スパース比率 | RW(KB) | フルネーム |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 入力演算子 | UINT8 | CPU | \ | (1,3,224,224) | 0/0/0 | 6 | \ | 0\.0%/0.0% | \ | 0 | InputOperator:入力 |
| 2 | コンレル | INT8 | NPU | (1,3,224,224),(64,3,7,7),(64) | (1,64,112,112) | 70436/1229312/1229312 | 4281 | 9\.06/0.00 | 100\.0%/0.0% | 0% | 944 | コンバージョン:/conv1/コンバージョン |
| 3 | マックスプール | INT8 | NPU | (1,64,112,112) | (1,64,56,56) | 47923/0/47923 | 715 | \ | 100\.0%/0.0% | \ | 980 | MaxPool:/maxpool/MaxPool |
| 4 | コンレル | INT8 | NPU | (1,64,56,56),(64,32,1,1),(64) | (1,64,56,56) | 24118/25088/25088 | 164 | 12\.88/0.00 | 100\.0%/0.0% | 50%(IC) | 395 | 変換:/layer1/layer1.0/conv1/Conv |
| 5 | コンレル | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 24846/112896/112896 | 280 | 67\.88/0.00 | 100\.0%/0.0% | 50%(IC) | 413 | 変換:/layer1/layer1.0/conv2/Conv |
| 6 | コンバージョン | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256) | (1,256,56,56) | 72375/100352/100352 | 426 | 19\.83/0.00 | 100\.0%/0.0% | 50%(IC) | 992 | 変換:/layer1/layer1.0/conv3/Conv |
| 7 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 104319/100352/104319 | 498 | 16\.96/0.00 | 100\.0%/0.0% | 50%(IC) | 1776 | 変換:/layer1/layer1.0/ダウンサンプル/ダウンサンプル.0/変換 |
| 8 | コンレル | INT8 | NPU | (1,256,56,56),(64,128,1,1),(64) | (1,64,56,56) | 48494/50176/50176 | 300 | 28\.16/0.00 | 100\.0%/0.0% | 50%(IC) | 994 | 変換:/layer1/layer1.1/conv1/Conv |
| 9 | コンレル | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 24903/112896/112896 | 279 | 68\.12/0.00 | 100\.0%/0.0% | 50%(IC) | 415 | 変換:/layer1/layer1.1/conv2/Conv |
| 10 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 104336/100352/104336 | 492 | 17\.17/0.00 | 100\.0%/0.0% | 50%(IC) | 1776 | 変換:/layer1/layer1.1/conv3/Conv |
| 11 | コンレル | INT8 | NPU | (1,256,56,56),(64,128,1,1),(64) | (1,64,56,56) | 48522/50176/50176 | 297 | 28\.44/0.00 | 100\.0%/0.0% | 50%(IC) | 995 | 変換:/layer1/layer1.2/conv1/Conv |
| 12 | コンレル | INT8 | NPU | (1,64,56,56),(64,32,3,3),(64) | (1,64,56,56) | 24931/112896/112896 | 275 | 69\.11/0.00 | 100\.0%/0.0% | 50%(IC) | 415 | 変換:/layer1/layer1.2/conv2/Conv |
| 13 | ConvAddRelu | INT8 | NPU | (1,64,56,56),(256,32,1,1),(256),... | (1,256,56,56) | 104338/100352/104338 | 497 | 17\.00/0.00 | 100\.0%/0.0% | 50%(IC) | 1777 | 変換:/layer1/layer1.2/conv3/Conv |
| 14 | コンレル | INT8 | NPU | (1,256,56,56),(128,128,1,1),(128) | (1,128,56,56) | 64949/100352/100352 | 391 | 43\.21/0.00 | 100\.0%/0.0% | 50%(IC) | 1202 | 変換:/layer2/layer2.0/conv1/Conv |
| 15 | コンレル | INT8 | NPU | (1,128,56,56),(128,64,3,3),(128) | (1,128,28,28) | 31355/112896/112896 | 354 | 53\.69/0.00 | 100\.0%/0.0% | 50%(IC) | 671 | 変換:/layer2/layer2.0/conv2/Conv |
| 16 | コンバージョン | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512) | (1,512,28,28) | 37642/50176/50176 | 236 | 35\.79/0.00 | 100\.0%/0.0% | 50%(IC) | 531 | 変換:/layer2/layer2.0/conv3/Conv |
| 17 | ConvAddRelu | INT8 | NPU | (1,256,56,56),(512,128,1,1),(512),... | (1,512,28,28) | 81157/100352/100352 | 417 | 40\.51/0.00 | 100\.0%/0.0% | 50%(IC) | 1600 | 変換:/layer2/layer2.0/ダウンサンプル/ダウンサンプル.0/変換 |
| 18 | コンレル | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 25689/50176/50176 | 220 | 38\.40/0.00 | 100\.0%/0.0% | 50%(IC) | 532 | 変換:/layer2/layer2.1/conv1/Conv |
| 19 | コンレル | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 15434/112896/112896 | 267 | 71\.18/0.00 | 100\.0%/0.0% | 50%(IC) | 280 | 変換:/layer2/layer2.1/conv2/Conv |
| 20 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 53704/50176/53704 | 268 | 31\.52/0.00 | 100\.0%/0.0% | 50%(IC) | 926 | 変換:/layer2/layer2.1/conv3/Conv |
| 21 | コンレル | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 25694/50176/50176 | 218 | 38\.75/0.00 | 100\.0%/0.0% | 50%(IC) | 532 | 変換:/layer2/layer2.2/conv1/Conv |
| 22 | コンレル | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 15508/112896/112896 | 267 | 71\.18/0.00 | 100\.0%/0.0% | 50%(IC) | 282 | 変換:/layer2/layer2.2/conv2/Conv |
| 23 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 53765/50176/53765 | 270 | 31\.29/0.00 | 100\.0%/0.0% | 50%(IC) | 927 | 変換:/layer2/layer2.2/conv3/Conv |
| 24 | コンレル | INT8 | NPU | (1,512,28,28),(128,256,1,1),(128) | (1,128,28,28) | 25728/50176/50176 | 217 | 38\.93/0.00 | 100\.0%/0.0% | 50%(IC) | 533 | 変換:/layer2/layer2.3/conv1/Conv |
| 25 | コンレル | INT8 | NPU | (1,128,28,28),(128,64,3,3),(128) | (1,128,28,28) | 15655/112896/112896 | 267 | 71\.18/0.00 | 100\.0%/0.0% | 50%(IC) | 286 | 変換:/layer2/layer2.3/conv2/Conv |
| 26 | ConvAddRelu | INT8 | NPU | (1,128,28,28),(512,64,1,1),(512),... | (1,512,28,28) | 53772/50176/53772 | 273 | 30\.94/0.00 | 100\.0%/0.0% | 50%(IC) | 927 | 変換:/layer2/layer2.3/conv3/Conv |
| 27 | コンレル | INT8 | NPU | (1,512,28,28),(256,256,1,1),(256) | (1,256,28,28) | 35358/100352/100352 | 316 | 53\.46/0.00 | 100\.0%/0.0% | 50%(IC) | 671 | 変換:/layer3/layer3.0/conv1/Conv |
| 28 | コンレル | INT8 | NPU | (1,256,28,28),(256,256,3,3),(256) | (1,256,14,14) | 35572/119808/119808 | 531 | 71\.59/0.00 | 100\.0%/0.0% | 0% | 824 | 変換:/layer3/layer3.0/conv2/Conv |

<!-- source: EN PDF p116; unit 1203 -->

図 5-18 4:2 入力方向スパース C API 印刷ログ

<!-- source: EN PDF p116; unit 1204 -->

このうち、SparseRationはスパース率を表し、4:2入力方向スパースネスは50%(IC)、4:2出力方向スパースネスは50%(OC)、16:4入力出力スパースネスは16:4出力入力スパースネスに対応します。 75%。 0% は、スパース化が行われていないことを意味します。

<!-- source: EN PDF p116; unit 1205 -->

#### 5\.11.4 RKNN スパース推論の制限事項 {#5114-rknn-sparse-inference-restrictions}

<!-- source: EN PDF p116; unit 1206 -->

NPUハードウェアアーキテクチャに基づいて、Sparseインフェレンスが実装されています。ハードウェア仕様によって制限され、RK3576のスパルセインスフェレンスは2d Convとグループパラメータのみをサポートしています。その他の制限は次のとおりです。

<!-- source: EN PDF p116; unit 1207 -->

表5-12 RK3576のスパースの推論の制限

<!-- source: EN PDF p116; unit 1208 -->

|  | チャンネル数 | データ型 |
| --- | --- | --- |
| 4:2入力方向の拡大 | 入力は32整列、出力は32-一直線に並べられます | Int8 Float16 未サポート |
| 4:2出力方向の拡大 | 入力は32整列、出力は32-一直線に並べられます | Int8 Float16 未サポート |
| 16:4 入力および出力の間隔 | 入力は32整列、出力は32-一直線に並べられます | Int8 Float16 未サポート |
| 16:4出力と入力のスパース | 入力は32整列、出力は32-一直線に並べられます | Int8 Float16 未サポート |

<!-- source: EN PDF p117; unit 1209 -->

### 5\.12 コードジェネ {#512-codegen}

<!-- source: EN PDF p117; unit 1210 -->

RKNN-Toolkit2 バージョン 2.0.0 では、新しい Codegen インターフェイスが追加されています。これは、モデル展開コードを生成し、開発者が開始する際の困難を軽減するために使用されます。 Codegen は CAPI ゼロコピー インターフェイスに基づいて再カプセル化されており、インターフェイス スタイルは RKNN\_Model\_Zoo のデモと一致しています。生成された展開コードは、パフォーマンスを直接テストし、推論の精度を検証するために使用でき、開発者は生成されたコードに基づいて二次開発を行うこともできます。

<!-- source: EN PDF p117; unit 1211 -->

使用例：

<!-- source: EN PDF p117; unit 1212 -->

```text
ret = rknn.codegen(output_path='./rknn_app_demo',
          inputs=['../../caffe/mobilenet_v2/dog_224x224.jpg'], overwrite=True)
```

<!-- source: EN PDF p117; unit 1213 -->

codegen インターフェイスを呼び出す前に、まず rknn.export インターフェイスを呼び出して RKNN モデルを保存する必要があります。

<!-- source: EN PDF p117; unit 1214 -->

Output\_path は出力フォルダーのディレクトリです。ユーザーはディレクトリ名を構成できます。

<!-- source: EN PDF p117; unit 1215 -->

入力は、モデル入力のパス リストに入力します。空白のままでも構いません。有効なファイル形式は jpg/png/npy です。 npy ファイルを入力として使用する場合、npy データの次元情報はモデル入力の次元情報と一致している必要があります。

<!-- source: EN PDF p117; unit 1216 -->

オーバーライトが True に設定されると、 output\_path で指定されたディレクトリのファイルが上書きされます。 デフォルト値は False です

<!-- source: EN PDF p117; unit 1217 -->

デプロイメント コードを生成した後、生成ディレクトリにある README.md ドキュメントの手順を参照してコンパイルしてテストしてください。

<!-- source: EN PDF p117; unit 1218 -->

入力に有効な値が入力されている場合、推論後、デプロイメント コード例は、CAPI インターフェイスと RKNN-Toolkit2 シミュレーターの間の推論結果の違いを評価します。評価方法は各出力のコサイン類似度を比較することです。

<!-- source: EN PDF p117; unit 1219 -->

NPU ハードウェア プラットフォームの制限はありません。ボード システムは Linux または Android である必要があります

<!-- source: EN PDF p117; unit 1220 -->

定量的モデルと非定量的モデルをサポート

<!-- source: EN PDF p117; unit 1221 -->

### 5\.13 ONNX 編集 {#513-onnx-edit}

<!-- source: EN PDF p117; unit 1222 -->

一部のモデルには、RKNN モデルに変換された後に冗長な演算が含まれる場合があります。冗長な reshape および transpose 演算がモデルの入力ノードと出力ノードに存在するのが一般的であり、これは RKNN モデルの推論パフォーマンスに影響します。 RKNN-Toolkit2 は、ONNX モデルの入力および出力次元定義を変更するために使用される onnx\_edit インターフェイスを提供します。これにより、調整された onnx モデルをより優れたパフォーマンスで RKNN モデルに変換し、冗長な reshape および transpose 演算を削減できます。

<!-- source: EN PDF p117; unit 1223 -->

#### 5\.13.1 インターフェースの説明 {#5131-interface-description}

<!-- source: EN PDF p117; unit 1224 -->

使用例：

<!-- source: EN PDF p117; unit 1225 -->

```text
from rknn.utils import onnx_edit
ret = onnx_edit(model = './concat_block.onnx',
  export_path = './concat_block_edited.onnx',
  inputs_transform = {'k_in': 'a,b,c,d->1,ad,b,c'},
  outputs_transform = {'k_cache': 'a,b,c,d->1,ab,c,d'},
  dataset = './dataset.txt'
)
```

<!-- source: EN PDF p117; unit 1226 -->

[モデル] には、変更するモデルを入力します。これは必須パラメーターです。

<!-- source: EN PDF p117; unit 1227 -->

Export\_path には、新しいモデルの生成パスが入力されます。これは必須パラメータです。

<!-- source: EN PDF p118; unit 1228 -->

Inputs\_transform は入力ノードの変換式辞書に入力します。キーはノード名、値は変換式です。これはオプションのパラメータであり、デフォルトでは空の辞書が設定されます。

<!-- source: EN PDF p118; unit 1229 -->

Outputs\_transform は、出力ノードの変換式辞書に入力します。これはオプションのパラメータであり、デフォルトでは空の辞書が設定されます。

<!-- source: EN PDF p118; unit 1230 -->

データセットは入力データのパスセットファイルに入力されます。ファイル形式の要件は、データセットの rknn.build インターフェイスの要件と一致しています。入力後、onnx\_edit インターフェイスはモデルの入力定義と出力定義を調整するだけでなく、データセット内の対応するデータも調整し、export\_path と同じレベルのディレクトリに新しいデータセット データを生成します。これは新しいモデルの検証と定量化に使用できます。これはオプションのパラメータであり、デフォルトでは空です。

<!-- source: EN PDF p118; unit 1231 -->

#### 5\.13.2 変換式の説明 {#5132-transformation-formula-description}

<!-- source: EN PDF p118; unit 1232 -->

onnx\_edit インターフェイスの入力\_transform と出力\_transform には、変換式を入力する必要があります。変換式の定義は、einsum 演算子の定義と同様です。たとえば、「a,b,c,d-&gt;1,ad,b,c」という式は、元の寸法を「a,b,c,d」に変換することを指します。続いて「1,ad,b,c」。変換式を入力するためのルールは次のとおりです。

<!-- source: EN PDF p118; unit 1233 -->

「-&gt;」で区切られた 2 つの文字部分で構成されている必要があります。左側が元の文字の形状、右側が変形後の文字の形状です。

<!-- source: EN PDF p118; unit 1234 -->

文字の形状に使用できる記号は、[a-z] または ',' '1' のみです。 「1」を除き、他の数値形状文字はサポートされていません。その理由は、同じ数字では転置のコンテキストを決定できないためです。

<!-- source: EN PDF p118; unit 1235 -->

文字 [a-z] は独立しているとみなされ、順序関係はありません。つまり、「a,b-&gt;b,a」と「c,a-&gt;a,c」は同じ変換を表します。

<!-- source: EN PDF p118; unit 1236 -->

式の左辺の元の文字の形を「,」でn個に区切ります。 n の数はモデルの寸法と一致する必要があります。たとえば、モデルの入力定義は [32,4,1,64] で、入力文字は 'a,b,c,d' または 'a,b,1,d' になります。

<!-- source: EN PDF p118; unit 1237 -->

「1」を除く、元の文字形状のすべての記号は、変換後の文字形状に存在する必要があります。たとえば、「a,1,c,d-&gt;ac,d,1」は有効ですが、「a,1,c,d-&gt;ac,1」は無効で、「d」は欠落しています。

<!-- source: EN PDF p118; unit 1238 -->

変換された文字の形状では、「a,b,c-&gt; a,1,cb,1,1」のように、任意の数の「1」を挿入して次元拡張効果を実現できます。

<!-- source: EN PDF p118; unit 1239 -->

独自の文字形状により、複数の文字や代入式を使用して形状の分割を表現できます。たとえば、元の入力定義は [32,4,1,64]、'ab,c,d,qk[a=2,k =8]-&gt;aq,cd,1,kb' です。これは、32 を 2x16 に分割し、64 を 8x8 に分割してから、転置および整形操作を実行することを意味します。 「[ ]」の部分を代入式と呼び、複数の式は「,」記号で区切られます。さらに、分割内の特定の文字に値が割り当てられないことも許可されます。このとき、対応する形状は自動的に推測されます。たとえば、割り当て式では a=2 のみが与えられますが、モデルでは ab=32 であることがわかっているため、b=16 が自動的に推論されます。 if 推論された形状例外はエラーを直接報告します。たとえば、ab=32 です。 a=5 が割り当てられている場合、b=6.4 となり、次元は整数である必要があります。この場合、例外エラーがスローされます。

<!-- source: EN PDF p118; unit 1240 -->

#### 5\.13.3 変換式例 {#5133-transformation-formula-example}

<!-- source: EN PDF p118; unit 1241 -->

3 次元入力を 4 次元入力に変更します: 'a,b,c-&gt;a,b,1,c'

<!-- source: EN PDF p118; unit 1242 -->

5 次元入力を 4 次元入力に変更します: 'a,b,c,d,e-&gt;ab,c,d,e'

<!-- source: EN PDF p118; unit 1243 -->

転置(0,3,1,2)演算を実行します: 'a,b,c,d-&gt;a,d,b,c'

<!-- source: EN PDF p118; unit 1244 -->

いくつかの次元を転置してマージします: 'a,b,c,d-&gt;d,acb,1'

<!-- source: EN PDF p118; unit 1245 -->

ディメンションの分割、転置、ディメンションのマージ: 'a,bc,de,f[b=2,d=4]-&gt;ab,fe,dc,1'

<!-- source: EN PDF p119; unit 1246 -->

## 6 量子化の概要 {#6-introduction-to-quantization}

<!-- source: EN PDF p119; unit 1247 -->

### 6\.1 量子化の説明 {#61-quantization-explanation}

<!-- source: EN PDF p119; unit 1248 -->

#### 6\.1.1 量子化の定義 {#611-quantization-definition}

<!-- source: EN PDF p119; unit 1249 -->

モデルの量子化は、FLOAT32をINT8に変換するなど、ディープラーニングモデル内の浮動小数点パラメータと操作を固定ポイント表現に変換するプロセスを指します。量子化はメモリ使用量を減らし、モデルの圧縮と推論速度を達成することができますが、精度で損失の度数も引き起こすことができます。

<!-- source: EN PDF p119; unit 1250 -->

#### 6\.1.2 量子化計算原理 {#612-quantization-calculation-principle}

<!-- source: EN PDF p119; unit 1251 -->

線形非対称量子化を例に挙げると、浮動小数点数を符号付き固定小数点数に量子化する計算原理は次のとおりです。

![等量(6-1)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-01.webp)

```text
x_int = clamp(round(x / s) + z; -2^(b-1), 2^(b-1) - 1)
```

<!-- source: EN PDF p119; unit 1252 -->

x が浮動小数点数である x\_int は、四分化固定ポイント番号で、 round(·) は、丸操作を記述する、s は量子化スケール係数であり、z は量子化ゼロポイントであり、b は、INT8 データタイプで8などの量子化ビット幅です。 クランプは、次のように定義される分岐動作です。

![等量(6-2)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-02.webp)

```text
clamp(x; a, c) = a, if x < a
                 x, if a <= x <= c
                 c, if x > c
```

<!-- source: EN PDF p119; unit 1253 -->

固定小数点数を浮動小数点数に変換するプロセスは逆量子化と呼ばれ、次のように定義されます。

![等価 (6-3)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-03.webp)

```text
x ≈ x_hat = s (x_int - z)
```

<!-- source: EN PDF p119; unit 1254 -->

量子化範囲 (q\_min) とクリッピング範囲 (c\_min) が与えられると、量子化パラメーター s と z の計算式は次のようになります。

![等量(6-4)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-04.webp)

```text
s = (q_max - q_min) / (c_max - c_min) = (q_max - q_min) / (2^b - 1)
```

![等量(6-5)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p119-equation-05.webp)

```text
z = c_max - round(q_max / s) OR z = c_min - round(q_min / s)
```

<!-- source: EN PDF p119; unit 1256 -->

トランジション範囲が、例えば、INT8のトランジション範囲(-128、127)のデータ型によって決定される場合。 定量化範囲は、特定の詳細については、第6.1.6定量アルゴリズムを参照する異なる量子化アルゴリズムで決定されます。

<!-- source: EN PDF p119; unit 1257 -->

#### 6\.1.3 量子化エラー {#613-quantization-error}

<!-- source: EN PDF p119; unit 1258 -->

量子化により、モデルに一定レベルの精度の損失が生じます。式 (6-1) によると、量子化誤差は丸め誤差と切り捨て誤差、つまりround(・) とクランプ演算から生じます。丸め操作により、(-s/2, s/2) の範囲の丸め誤差が生じます。浮動小数点数 x が大きすぎ、スケールファクタ s が小さすぎる場合、量子化固定小数点数が切り捨て範囲を超えて切り捨てエラーが発生する可能性があります。理論的には、スケール係数 s を増やすと切り捨て誤差は減少しますが、丸め誤差は増加します。したがって、2 つの誤差のバランスを取るには、量子化誤差を最小限に抑えるように適切なスケール ファクターとゼロ点を設計する必要があります。

<!-- source: EN PDF p120; unit 1259 -->

#### 6\.1.4 線形対称量子化と線形非対称量子化 {#614-linear-symmetric-quantization-and-linear-asymmetric-quantization}

<!-- source: EN PDF p120; unit 1260 -->

線形量子化では、固定ポイント数間の間隔は均一です。 例えば、INT8 の線形量子化は偶数化範囲を 256 数字に分割します。 線形対称定量化では、ゼロ点は量子化データ型に基づいて決定され、定量固定ポイント数範囲の対称的な中心点に位置しています。 例えば、INT8のゼロ点は0です。 線形非対称的な量子化では、ゼロ点は式(6-5)に基づいて計算され、一般的に定量固定点数範囲の対称的な中心点に嘘をつくことはありません。

<!-- source: EN PDF p120; unit 1261 -->

対称量子化は、非対称量子化の簡略化されたバージョンです。理論的には、非対称量子化は不均一なデータ分布をより適切に処理できるため、実際には非対称量子化が一般的に使用されます。

<!-- source: EN PDF p120; unit 1262 -->

![図 6-1 線形対称量子化と線形非対称量子化](/docs/rockchip-rknn-sdk-user-guide/assets/en-p120-figure-01.webp)

<!-- source: EN PDF p120; unit 1263 -->

図 6-1 線形対称量子化と線形非対称量子化

<!-- source: EN PDF p120; unit 1264 -->

#### 6\.1.5 レイヤーごとの量子化とチャネルごとの量子化 {#615-per-layer-quantization-and-per-channel-quantization}

<!-- source: EN PDF p120; unit 1265 -->

レイヤごとの量子化では、ネットワーク層のすべてのチャネルが全体として量子化され、すべてのチャネルが同じ量子化パラメータを共有します。チャネルごとの量子化では、ネットワーク層の個々のチャネルが独立して量子化され、各チャネルには独自の量子化パラメータがあります。チャネルごとの量子化は、各チャネルの情報をより適切に保存し、異なるチャネル間の差異に適応して、より良い量子化結果を提供します。

<!-- source: EN PDF p120; unit 1266 -->

![図 6-2 レイヤーごとの量子化とチャネルごとの量子化](/docs/rockchip-rknn-sdk-user-guide/assets/en-p120-figure-02.webp)

<!-- source: EN PDF p120; unit 1267 -->

図 6-2 レイヤーごとの量子化とチャネルごとの量子化

<!-- source: EN PDF p120; unit 1268 -->

注: RKNN-Toolkit2 では、チャネルごとの量子化は重みにのみ適用されますが、アクティベーション値と中間値は依然としてレイヤーごとの量子化を使用して量子化されます。

<!-- source: EN PDF p120; unit 1269 -->

#### 6\.1.6 量子化アルゴリズム {#616-quantization-algorithms}

<!-- source: EN PDF p120; unit 1270 -->

量子化スケールファクタとゼロ点は量子化誤差に影響を与える重要なパラメータであり、量子化範囲の解は量子化パラメータを決定する際に決定的な役割を果たします。このセクションでは、量子化範囲を解決するための 3 つのアルゴリズム (Normal、KL-Divergence、および MMSE) を紹介します。

<!-- source: EN PDF p121; unit 1271 -->

標準量子化アルゴリズムは、浮動小数点数の最大値と最小値を計算することによって、量子化範囲の最大値と最小値を直接決定します。 6.1.2 章の量子化計算原理から、通常の量子化アルゴリズムは切り捨て誤差を導入しませんが、大きな外れ値が重大な丸め誤差を引き起こす可能性があるため、外れ値の影響を受けやすいことがわかります。

![等量 (6-6)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p121-equation-06.webp)

```text
q_min = min V
```

![酸味(6-7)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p121-equation-07.webp)

```text
q_max = max V
```

<!-- source: EN PDF p121; unit 1272 -->

ここで、V は浮動小数点数テンソルです。

<!-- source: EN PDF p121; unit 1273 -->

KL-Divergence 量子化アルゴリズムは、浮動小数点数と固定小数点数の分布を計算します。さまざまなしきい値を調整して分布を更新し、KL 発散を最小化して 2 つの分布間の類似性を最大化することで量子化範囲の最大値と最小値を決定します。 KL-Divergence 量子化アルゴリズムは、浮動小数点数と固定小数点数の間の分布の差を最小限に抑え、不均一なデータ分布に適切に適応し、いくつかの外れ値の影響を軽減できるようにします。

![等量(6-8)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p121-equation-08.webp)

```text
arg min_(q_min,q_max) H(Ψ(V), Ψ(V_int))
```

<!-- source: EN PDF p121; unit 1274 -->

ここで、H(・) は KL ダイバージェンスの計算式、Ψ(・) は対応するデータを離散分布に離散化する分布関数、V\_int は量子化された固定小数点数テンソルです。

<!-- source: EN PDF p121; unit 1275 -->

MMSE (最小平均二乗誤差) 量子化アルゴリズムは、浮動小数点数と量子化および逆量子化された浮動小数点数の間の平均二乗誤差損失を最小限に抑えることによって、量子化範囲の最大値と最小値を決定します。これにより、大きな外れ値によって引き起こされる量子化精度の損失がある程度軽減されます。 MMSE 量子化アルゴリズムは、近似解を求めるブルートフォース反復検索によって実装されるため、速度が遅くなり、メモリのオーバーヘッドが高くなります。ただし、通常、通常の量子化アルゴリズムと比較して、より高い量子化精度が実現されます。

![等量 (6-9)](/docs/rockchip-rknn-sdk-user-guide/assets/en-p121-equation-09.webp)

```text
arg min_(q_min,q_max) ||V - V_hat(q_min, q_max)||_F^2
```

<!-- source: EN PDF p121; unit 1276 -->

ここで、V^(q\_min, q\_max) は量子化および逆量子化形式を表し、‖·‖\_F はフロベニウス ノルムを表します。

<!-- source: EN PDF p121; unit 1277 -->

### 6\.2 量子化構成 {#62-quantization-configuration}

<!-- source: EN PDF p121; unit 1278 -->

#### 6\.2.1 量子化データ型 {#621-quantization-data-types}

<!-- source: EN PDF p121; unit 1279 -->

RKNN-Toolkit2は、定量化データ型としてINT8をサポートしています。

<!-- source: EN PDF p121; unit 1280 -->

#### 6\.2.2 量子化アルゴリズムの推奨事項 {#622-quantization-algorithm-recommendations}

<!-- source: EN PDF p121; unit 1281 -->

標準量子化アルゴリズムは高速に実行され、一般的なシナリオに適しています。

<!-- source: EN PDF p121; unit 1282 -->

KL-Divergence 量子化アルゴリズムは、Normal アルゴリズムよりもわずかに遅く実行されます。これにより、不均一な分布を持つモデルの量子化精度が向上し、いくつかの外れ値によって引き起こされる量子化精度の損失を軽減できます。

<!-- source: EN PDF p121; unit 1283 -->

MMSE 量子化アルゴリズムは実行速度が遅くなり、より多くのメモリを消費します。 KL-Divergence アルゴリズムと比較して、外れ値によって引き起こされる量子化精度の損失がより効果的に軽減されます。量子化に適したモデルの場合、ユーザーは MMSE 量子化アルゴリズムを使用して量子化精度を向上させることができます。ほとんどのシナリオでは、MMSE アルゴリズムは、Normal アルゴリズムや KL-Divergence アルゴリズムと比較して、より高い量子化精度を提供します。

<!-- source: EN PDF p121; unit 1284 -->

デフォルトでは、標準量子化アルゴリズムが使用されます。量子化精度の問題が発生した場合、ユーザーは KL-Divergence および MMSE 量子化アルゴリズムの使用を試すことができます。

<!-- source: EN PDF p122; unit 1285 -->

#### 6\.2.3 量子化キャリブレーション セットの推奨事項 {#623-quantization-calibration-set-recommendations}

<!-- source: EN PDF p122; unit 1286 -->

量子化キャリブレーション セットは、アクティベーション値の量子化範囲を計算するために使用されます。量子化キャリブレーション セットを選択するときは、モデルの実際のアプリケーション シナリオにおけるさまざまなデータ分布をカバーする必要があります。たとえば、分類モデルの場合、量子化キャリブレーション セットには、実際のアプリケーション シナリオのさまざまなカテゴリの画像が含まれている必要があります。一般に、20 ～ 200 枚の画像からなる量子化キャリブレーション セットを使用することをお勧めします。これは、量子化アルゴリズムの実行時間に基づいて調整できます。量子化キャリブレーション セット内の画像の数を増やすと、量子化アルゴリズムの実行時間が増加しますが、必ずしも量子化精度が向上するとは限らないことに注意してください。

<!-- source: EN PDF p122; unit 1287 -->

#### 6\.2.4 量子化設定方法 {#624-quantization-configuration-method}

<!-- source: EN PDF p122; unit 1288 -->

RKNN-Toolkit2 の量子化設定メソッドは、rknn.config() および rknn.build() インターフェイスに実装されています。量子化方法の設定は rknn.config() インターフェイスによって実装され、量子化スイッチとキャリブレーション セット パスの選択は rknn.build() インターフェイスによって実装されます。

<!-- source: EN PDF p122; unit 1289 -->

rknn.config() インターフェイスには、次の関連する量子化構成オプションが含まれています。

<!-- source: EN PDF p122; unit 1290 -->

quantized\_dtype: 量子化データ型を選択します。 現在、線形非対称 INT8 の量子化がサポートされています。デフォルト値は「asymmetric\_quantized-8」です。

<!-- source: EN PDF p122; unit 1291 -->

quantized\_algorithm: ノーマル、KL-ダイバージェンス、MMSE 量子化アルゴリズムなどの量子化アルゴリズムを選択します。オプションの値は「normal」、「kl\_divergence」、「mm​​se」で、デフォルト値は「normal」です。

<!-- source: EN PDF p122; unit 1292 -->

quantized\_method: レイヤーごとまたはチャンネルごとの量子化を選択します。オプションの値は「layer」と「channel」で、デフォルト値は「channel」です。

<!-- source: EN PDF p122; unit 1293 -->

rknn.build() インターフェイスには、次の関連する量子化構成オプションが含まれています。

<!-- source: EN PDF p122; unit 1294 -->

do\_quantization: 量子化を有効にするかどうかを指定します。デフォルト値は「False」です。

<!-- source: EN PDF p122; unit 1295 -->

dataset: 量子化キャリブレーション セットへのパスを指定します。デフォルト値は「なし」です。

<!-- source: EN PDF p122; unit 1296 -->

現在、テキストファイル形式がサポートされています。 ユーザーは、.txtファイル内の校正用の画像(jpgまたはpng形式)またはnpyファイルを格納することができます。 テキストファイルの各行はパスを表します。 たとえば:

<!-- source: EN PDF p122; unit 1297 -->

```text
a.jpg
b.jpg
```

<!-- source: EN PDF p122; unit 1298 -->

複数の入力がある場合、次のように、各入力に対応する各ファイルがスペースで区切られます。

<!-- source: EN PDF p122; unit 1299 -->

```text
a0.jpg a1.jpg
b0.jpg b1.jpg
```

<!-- source: EN PDF p122; unit 1300 -->

### 6\.3 ハイブリッド量子化 {#63-hybrid-quantization}

<!-- source: EN PDF p122; unit 1301 -->

ハイブリッド量子化では、モデルのさまざまな層にさまざまな量子化データ型が適用されます。量子化に適していないレイヤーに対しては、より高精度のデータ型を使用して、量子化精度の損失を軽減します。ただし、ハイブリッド高精度量子化では追加のオーバーヘッドが増加し、ユーザーはさまざまなレイヤーの量子化データ タイプを決定する必要があります。

<!-- source: EN PDF p123; unit 1302 -->

#### 6\.3.1 ハイブリッド量子化の使用法 {#631-usage-of-hybrid-quantization}

<!-- source: EN PDF p123; unit 1303 -->

パフォーマンスと精度のより良いバランスを実現するために、RKNN-Toolkit2 はハイブリッド量子化機能を提供します。ユーザーは、精度分析の出力結果に基づいて各レイヤーを量子化するかどうかを手動で指定できます。

<!-- source: EN PDF p123; unit 1304 -->

現在、ハイブリッド量子化機能は次の使用法をサポートしています。

<!-- source: EN PDF p123; unit 1305 -->

特定のクオンタイズレイヤーを非定量レイヤーに変更し、FLOAT16を使用して計算します。(NPUの非定量化計算はパフォーマンスが低下し、推論速度が低下することに注意してください。)

<!-- source: EN PDF p123; unit 1306 -->

各レイヤーの量子化パラメータも変更できます。 (量子化パラメータを変更することはお勧めしません。)

<!-- source: EN PDF p123; unit 1307 -->

#### 6\.3.2 ハイブリッド量子化使用のプロセス {#632-process-of-hybrid-quantization-usage}

<!-- source: EN PDF p123; unit 1308 -->

ハイブリッド量子化機能を使用する場合、4 つの特定の手順が必要になります。

<!-- source: EN PDF p123; unit 1309 -->

1\。オリジナルモデルを読み込み、量子化設定ファイル、一時モデルファイル、データファイルを生成します。具体的なインターフェイス呼び出しプロセスは次のとおりです。

<!-- source: EN PDF p123; unit 1310 -->

![図 6-3 ハイブリッド量子化ステップ 1](/docs/rockchip-rknn-sdk-user-guide/assets/en-p123-figure-01.webp)

<!-- source: EN PDF p123; unit 1311 -->

図 6-3 ハイブリッド量子化ステップ 1

<!-- source: EN PDF p123; unit 1312 -->

2\。最初のステップで生成された量子化構成ファイルを変更します。

<!-- source: EN PDF p123; unit 1313 -->

最初に、ハイブリッド\_quantization\_step1インターフェイスを呼び出した後、{model\_name}.quantization.cfg という設定ファイルが現在のディレクトリで生成されます。設定ファイルの形式は次のとおりです。

<!-- source: EN PDF p124; unit 1314 -->

```text
custom_quantize_layers:
  Conv__350:0: float16
  Conv__358:0: float16
  ....
quantize_parameters:
  ....
  FeatureExtractor/MobilenetV2/Conv/Relu6:0:
    qtype: asymmetric_quantized
    qmethod: layer
    dtype: int8
    min:
    - 0.0
    max:
    - 6.0
    scale:
    - 0.023529411764705882
    zero_point:
    - -128
  ....
```

<!-- source: EN PDF p124; unit 1315 -->

「custom\_quantize\_layers」セクションでは、テンソル名に続いて量子化タイプを指定することで、カスタム量子化レイヤーを追加できます。これにより、対応するレイヤーの操作タイプが指定されたタイプに変更されます。現在、利用可能な量子化データ型は「float16」です。

<!-- source: EN PDF p124; unit 1316 -->

「quantize\_parameters」セクションには、モデル内の各テンソルの量子化パラメーターが含まれています。各テンソルの量子化パラメータは、「tensor\_name: quantization\_properties\_and\_parameters」の形式で表されます。 「min」と「max」は量子化範囲の最小値と最大値を表します。ユーザーは、精度解析の出力結果を参照したり、Netron を使用して {model\_name}.model という名前の一時モデル ファイルを開いて、対応する出力テンソル名を表示したりできます。

<!-- source: EN PDF p124; unit 1317 -->

3\。 RKNN モデルを生成します。具体的なインターフェイス呼び出しプロセスは次のとおりです。

<!-- source: EN PDF p124; unit 1318 -->

![図 6-4 ハイブリッド量子化ステップ 3](/docs/rockchip-rknn-sdk-user-guide/assets/en-p124-figure-01.webp)

<!-- source: EN PDF p124; unit 1319 -->

図 6-4 ハイブリッド量子化ステップ 3

<!-- source: EN PDF p125; unit 1320 -->

4\。 3 番目のステップで生成された RKNN モデルを使用して推論を実行します。

<!-- source: EN PDF p125; unit 1321 -->

注: RKNN-Toolkit2 プロジェクトの「examples/functions/hybrid\_quant」ディレクトリの下に、ハイブリッド量子化のサンプルがあります。ユーザーはこの例を参照して、ハイブリッド量子化を実行できます。

<!-- source: EN PDF p125; unit 1322 -->

#### 6\.3.3 自動ハイブリッド量子化 {#633-automatic-hybrid-quantization}

<!-- source: EN PDF p125; unit 1323 -->

ハイブリッド量子化の使用を簡素化し、モデルのオーバーフローの問題を解決するために、RKNN-Toolkit2 は自動ハイブリッド量子化機能を提供します。ユーザーは auto\_hybrid インターフェイスを使用して、モデルの量子化中にユークリッド距離とコサイン距離のしきい値に基づいてハイブリッド量子化モデルを自動的に調整できます。非量子化モデルの場合、モデルの各層で fp16 オーバーフローがないかチェックし、オーバーフローした層を int16 計算に変換します。

<!-- source: EN PDF p125; unit 1324 -->

現在、自動ハイブリッド量子化機能は次の使用シナリオをサポートしています。

<!-- source: EN PDF p125; unit 1325 -->

1\。モデルの量子化中に、ハイブリッド量子化モデルは、ユークリッド距離およびコサイン距離のしきい値に基づいて自動的に調整できます。現在、int8 量子化から fp16 までの自動調整のみがサポートされています。

<!-- source: EN PDF p125; unit 1326 -->

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt', auto_hybrid=True)
```

<!-- source: EN PDF p125; unit 1327 -->

コサイン距離とユークリッド距離のしきい値は、設定インターフェイスで auto\_hybrid\_cos\_thresh と auto\_hybrid\_euc\_thresh を使用して設定できます。コサイン距離のデフォルト値は 0.98、ユークリッド距離のデフォルト値は None で、これは有効になっていないことを意味します。つまり、コサイン距離の精度がしきい値未満に指定されている演算子のみがデフォルトで fp16 に変換され、この時点でユークリッド距離のしきい値はオフになります。ユークリッド距離しきい値がオンになっている場合、コサイン距離しきい値より小さい演算子、またはユークリッド距離しきい値より大きい演算子は fp16 に変換されます。

<!-- source: EN PDF p125; unit 1328 -->

2\。非量子化モデルの場合、モデルの各層で fp16 オーバーフローがないかチェックし、オーバーフローした層を int16 計算に変換します。このとき、各レイヤーの数値範囲を計算するためのデータセットを提供する必要があります。

<!-- source: EN PDF p125; unit 1329 -->

```text
ret = rknn.build(do_quantization=False, dataset='./dataset.txt', auto_hybrid=True)
```

<!-- source: EN PDF p125; unit 1330 -->

指定された入力に基づいてレイヤーごとに最大値と最小値を計算します。最大値または最小値が fp16 の上限値または下限値を超える場合、該当層の演算子は int16 に変換されます。

<!-- source: EN PDF p125; unit 1331 -->

### 6\.4 量子化対応トレーニング (QAT) {#64-quantization-aware-training-qat}

<!-- source: EN PDF p125; unit 1332 -->

#### 6\.4.1 QAT の概要 {#641-introduction-to-qat}

<!-- source: EN PDF p125; unit 1333 -->

量子化対応トレーニング (QAT) は、低ビット量子化における精度損失の問題に対処することを目的としたトレーニング方法です。値の範囲を浮動小数点数から固定小数点数に変換すると精度が低下するため、低ビット量子化では精度が低下する可能性があります。 QAT トレーニング中に、量子化誤差がトレーニング損失関数に組み込まれるため、量子化パラメーターを使用したモデルのトレーニングが可能になります。

<!-- source: EN PDF p125; unit 1334 -->

RKNN-Toolkit2 が提供する Post Training Quantization (PTQ) と比較すると、これら 2 つの量子化方法の特徴は次のとおりです。

<!-- source: EN PDF p126; unit 1335 -->

| 定量化方法 | オリジナルフレームワークに基づく二次研修 | データセット | 体重パラメータを調整する | 損失機能 | パフォーマンス |
| --- | --- | --- | --- | --- | --- |
| トレーニング量(PTQ)の投稿 | いいえ | 未定のデータ量が少ない | いいえ | イルレフタン | 最適 |
| 定量化- ウェアトレーニング(QAT) | はい | 完全な訓練データセット | はい | トレーニングロス機能には定量損失が含まれています。 | QATをサポートしていない演算子がある場合、PTQよりも若干弱くなります。 |

<!-- source: EN PDF p126; unit 1336 -->

#### 6\.4.2 QAT 原則 {#642-qat-principle}

<!-- source: EN PDF p126; unit 1337 -->

QAT トレーニング中、すべての重みが保存され、計算が浮動小数点形式で実行されます。これにより、バックプロパゲーションが適切に機能し、モデルを効果的にトレーニングできることが保証されます。浮動小数点モデルのトレーニングとは異なり、QAT はモデル内の量子化可能な位置に FakeQuantize モジュールを挿入して、浮動小数点数から固定小数点数に変換する際の精度の損失をシミュレートします。これにより、損失関数が量子化を認識して最適化できるようになり、モデルが固定小数点モデルに変換されるときに正確な推論結果が保証されます。

<!-- source: EN PDF p126; unit 1338 -->

QAT トレーニングは広く使用されており、主流の推論フレームワークによってサポートされています。詳しい使用手順については、以下のリンクを参照してください。

<!-- source: EN PDF p126; unit 1339 -->

ピトーチ - https://pytorch.org/blog/quantization-in-practice/#quantization-aware-training-qat

<!-- source: EN PDF p126; unit 1340 -->

パドル - https://paddleslim.readthedocs.io/zh-cn/develop/api\_cn/dygraph/quanter/qat.html

<!-- source: EN PDF p126; unit 1341 -->

テンソルフロー - https://www.tensorflow.org/model\_optimization/guide/quantization/training

<!-- source: EN PDF p126; unit 1342 -->

#### 6\.4.3 QAT 使用ガイドライン {#643-qat-usage-guidelines}

<!-- source: EN PDF p126; unit 1343 -->

QAT を使用するには追加のトレーニング コードが必要であり、一部のオープンソース リポジトリの機能と競合する可能性があるため、次の条件が両方とも満たされる場合は QAT の使用を検討することをお勧めします。

<!-- source: EN PDF p126; unit 1344 -->

RKNN の PTQ 関数が精度要件を満たしていないことを確認するには、第 7 章の量子化精度調査を参照してください。

<!-- source: EN PDF p126; unit 1345 -->

ハイブリッド量子化について検討し、RKNN のハイブリッド量子化機能が精度とパフォーマンスの要件を満たしていないことを確認するには、第 6.3 章を参照してください。

<!-- source: EN PDF p126; unit 1346 -->

#### 6\.4.4 QAT の実装例と構成手順 {#644-qat-implementation-example-and-configuration-instructions}

<!-- source: EN PDF p126; unit 1347 -->

以下は、さまざまなフレームワークの QAT 機能に関するドキュメントです。実際の使用方法については公式ドキュメントを参照してください。

<!-- source: EN PDF p127; unit 1348 -->

PyTorch: https://pytorch.org/docs/stable/quantization.html (PyTorch には複数の量子化インターフェイスのセットがあります。RKNN は現在、FX インターフェイス、特に prepare\_qat\_fx インターフェイスとその関連インターフェイスから生成された量子化モデルをサポートしています。)

<!-- source: EN PDF p127; unit 1349 -->

パドル: https://www.paddlepaddle.org.cn/tutorials/projectdetail/3949129#anchor-14

<!-- source: EN PDF p127; unit 1350 -->

テンソルフロー: https://www.tensorflow.org/model\_optimization/guide/quantization/training

<!-- source: EN PDF p127; unit 1351 -->

PyTorch を例として、QAT の実装プロセスといくつかの重要な考慮事項を示します。

<!-- source: EN PDF p127; unit 1352 -->

```text
# for 1.10 <= torch <= 1.13
import torch
class M(torch.nn.Module):
 def __init__(self):
 super().__init__()
 self.conv = torch.nn.Conv(3, 8, 3, 1)

 def forward(self, x):
 x = self.conv(x)
 return x

# initialize a floating point model
float_model = M().train()

from torch.quantization import quantize_fx, QConfig, FakeQuantize, MovingAverageMinMaxObserver, MovingAveragePerChannelMinMaxObserver

qconfig = QConfig(activation=FakeQuantize.with_args(observer=
        MovingAverageMinMaxObserver,
        quant_min=0,
        quant_max=255,
        reduce_range=False), # reudece_range -> the default is True

 weight=FakeQuantize.with_args(observer=
      MovingAveragePerChannelMinMaxObserver,
      quant_min=-128,
      quant_max=127,
      dtype=torch.qint8,
      qscheme=torch.per_channel_affine,
      #qscheme->the default is torch.per_channel_symmetric
      reduce_range=False))
qconfig_dict = {"": qconfig}
model_qat = quantize_fx.prepare_qat_fx(float_model, qconfig_dict)

# define the training loop for quantization aware training
def train_loop(model, train_data):
 model.train()
 for image, target in data_loader:
  ...
# Run training
train_loop(model_qat, train_loop)

model_qat = quantize_fx.convert_fx(model_qat)
```

<!-- source: EN PDF p128; unit 1353 -->

上記のコード フローでは、RKNN ハードウェアの qconfig 設定に加えられた調整を除き、他のすべての操作は公式コードで提供されているガイダンスに従って実装されています。 qconfig には主に 2 つの変更があります。

<!-- source: EN PDF p128; unit 1354 -->

アクティベーション量子化設定では、reduce\_range を False として指定します。 reduce\_range が False の場合、有効な量子化範囲は -128 ～ 127 です。reduce\_range が True の場合、有効な量子化範囲は -64 ～ 63 となり、量子化パフォーマンスが低下します。 RKNN ハードウェアは、reduce\_range を False としてサポートします。

<!-- source: EN PDF p128; unit 1355 -->

重み量子化設定では、qscheme を torch.per\_channel\_affine として指定します。デフォルトの torch.per\_channel\_metric では、zero\_point が 0 に固定されるように制限されていますが、RKNN ハードウェアは非ゼロの zero\_point をサポートします。したがって、torch.per\_channel\_affine が選択されます。

<!-- source: EN PDF p128; unit 1356 -->

#### 6\.4.5 QAT でサポートされる演算子 {#645-supported-operators-in-qat}

<!-- source: EN PDF p128; unit 1357 -->

たとえば、QATプロセス、Convとリニア演算子で重量パラメータを量るのは、QATルールに従って最初に定量化されます。その後、他の演算子が検討されます。通常の量子化規則を満たした場合、それらは定期的な量子化で定量化されます。オペレータがQATと通常の量子化規則を満たしていない場合は、FP32計算ルールを維持します。

<!-- source: EN PDF p128; unit 1358 -->

フレームワークが異なれば、サポートのレベルも異なります。ユーザーは、次のリンクを参照して、使用しているフレームワークとバージョンに基づいてサポートされる量子化演算子の詳細情報を確認できます。

<!-- source: EN PDF p128; unit 1359 -->

ピトーチ: https://github.com/pytorch/pytorch/blob/main/torch/ao/quantization/quantization\_mappings.py

<!-- source: EN PDF p128; unit 1360 -->

パドル: https://github.com/PaddlePaddle/Paddle/blob/86df789a567f1285101c57b6e3ada4b952c58f48/python/pad dle/quantization/config.py

<!-- source: EN PDF p128; unit 1361 -->

Tensorflow: https://www.tensorflow.org/model\_optimization/api\_docs/python/tfmot/quantization/keras/QuantizeC onfig

<!-- source: EN PDF p128; unit 1362 -->

#### 6\.4.6 QAT モデルにおける浮動小数点演算子の処理 {#646-handling-of-floating-point-operators-in-qat-model}

<!-- source: EN PDF p128; unit 1363 -->

QAT モデルでは、演算子を量子化できない場合、浮動小数点演算が使用されます。これらの演算子を RKNN モデルに変換する場合、考慮すべきシナリオが 2 つあります。

<!-- source: EN PDF p128; unit 1364 -->

1\。前後の演算子は両方とも量子化可能です。

<!-- source: EN PDF p129; unit 1365 -->

![図 6-5 QAT OP の前後には定量化可能な演算子が続きます](/docs/rockchip-rknn-sdk-user-guide/assets/en-p129-figure-01.webp)

<!-- source: EN PDF p129; unit 1366 -->

図 6-5 QAT OP の前後には定量化可能な演算子が続きます

<!-- source: EN PDF p129; unit 1367 -->

上の左の図に示すように、元のモデルの gelu オペレーターは浮動小数点オペレーターですが、前後の conv2d オペレーターは量子化されています。 RKNN-Toolkit2 でモデルをロードすると、2 つの量子化演算子間の浮動小数点演算子が量子化演算子に変換され、精度を損なうことなく推論パフォーマンスが向上します。 RKNN モデルに変換した後の構造は、上の右の図のようになります。

<!-- source: EN PDF p129; unit 1368 -->

1\。量子化できない演算子は前後に存在します。

<!-- source: EN PDF p130; unit 1369 -->

![図 6-6 QAT OP の前後には数量化できない演算子が続きます](/docs/rockchip-rknn-sdk-user-guide/assets/en-p130-figure-01.webp)

<!-- source: EN PDF p130; unit 1370 -->

図 6-6 QAT OP の前後には数量化できない演算子が続きます

<!-- source: EN PDF p130; unit 1371 -->

上の左の図に示すように、元のモデルの gelu 演算子と Softmax 演算子は浮動小数点演算子ですが、前後の conv2d 演算子は量子化されています。 RKNN-Toolkit2 でモデルをロードする場合、量子化パラメータが gelu と Softmax にないため、浮動小数点形式のままになります。 RKNN モデルへの変換後、上の右図に示すように、逆量子化演算子 exDataConvert が exGelu の前に挿入され、量子化演算子 exDataConvert が Softmax の後に挿入されます。これらの挿入された量子化演算子と逆量子化演算子により、追加の遅延が発生します。

<!-- source: EN PDF p130; unit 1372 -->

#### 6\.4.7 QAT エクスペリエンスの概要 {#647-summary-of-qat-experience}

<!-- source: EN PDF p130; unit 1373 -->

1 円 QAT の設定

<!-- source: EN PDF p130; unit 1374 -->

QAT トレーニングでは、さまざまなハードウェアの特性に基づいて、より良い結果を達成するために構成を調整する必要があることがよくあります。 RKNPU の場合、第 6.4.4 章のコード手順を参照して qconfig パラメータを設定することをお勧めします。

<!-- source: EN PDF p130; unit 1375 -->

. . モデルの保存量子化パラメータの調整

<!-- source: EN PDF p130; unit 1376 -->

たとえば、シグモイド関数では、シグモイド演算子によってモデルに記録された量子化パラメータが、推論中に使用される実際の量子化パラメータではない可能性があります。公式コード (https://github.com/pytor ch/pytorch/blob/main/aten/src/ATen/native/quantized/cpu/qsigmoid.cpp) では、シグモイド関数の量子化パラメーターは推論中に調整され、最小値が 0、最大値が 0 に設定されます。

<!-- source: EN PDF p130; unit 1377 -->

3\。この現象に対処するために、RKNN-Toolkit2 はモデル変換段階でそのような演算子の量子化パラメータを調整し、推論結果を元の PyTorch 推論結果に近づけます。

<!-- source: EN PDF p131; unit 1378 -->

## 7 精度のトラブルシューティング {#7-accuracy-troubleshooting}

<!-- source: EN PDF p131; unit 1379 -->

モデルの精度の問題のトラブルシューティングには、通常、シミュレーターの精度のトラブルシューティングとボード側のランタイムの精度のトラブルシューティングという 2 つの側面が含まれます。正しいシミュレータ推論結果は、正しいボード側ランタイム推論の前提条件です。したがって、ボード側のランタイム精度の問題をトラブルシューティングする前に、シミュレータで正しい結果を保証することを優先することが重要です。

<!-- source: EN PDF p131; unit 1380 -->

したがって、この章では、シミュレータの精度のトラブルシューティングと実行時の精度のトラブルシューティングに関するトラブルシューティングの提案と解決策を示します。次の図は、具体的なトラブルシューティング手順を示しています。

<!-- source: EN PDF p131; unit 1381 -->

![図 7-1 精度分析のステップ](/docs/rockchip-rknn-sdk-user-guide/assets/en-p131-figure-01.webp)

<!-- source: EN PDF p131; unit 1382 -->

図 7-1 精度分析のステップ

<!-- source: EN PDF p131; unit 1383 -->

シミュレータの精度トラブルシューティングは、主に2つのサブステップに分けられます。シミュレータFP16の精度トラブルシューティングとシミュレータの定量化精度トラブルシューティング(上記の図のダークカラーボックス)。

<!-- source: EN PDF p131; unit 1384 -->

実行時精度のトラブルシューティングは、主に 2 つのサブステップに分かれています: 接続ボードの精度と実行時精度のトラブルシューティング (上図の明るい色のボックス)。

<!-- source: EN PDF p131; unit 1385 -->

コサイン距離は精度を判断するための基本的な基準として使用できますが、精度に対する量子化の最終的な影響については、データセットでの検証がまだ必要です。

<!-- source: EN PDF p131; unit 1386 -->

### 7\.1 シミュレータの精度のトラブルシューティング {#71-simulator-accuracy-troubleshooting}

<!-- source: EN PDF p131; unit 1387 -->

正しいシミュレータ推論結果は正しいボード側ランタイム推論の前提条件であるため、シミュレータ推論結果が正しいことを確認することを優先する必要があります。

<!-- source: EN PDF p131; unit 1388 -->

RKNN-Toolkit2上のシミュレータの推論は、FP16の推論と量子化の推論に分けることができます。 FP16推論結果は、定量化の推論のために正しいでなければなりません。 したがって、量子化の推論に関する精度の問題がある場合、最初にFP16の推論の正性を検証し、次に定量化の正確さの問題をトラブルシューティングする必要があります。

<!-- source: EN PDF p131; unit 1389 -->

#### 7\.1.1 シミュレータ FP16 精度 {#711-simulator-fp16-accuracy}

<!-- source: EN PDF p131; unit 1390 -->

RKNPUは現在、FP32の計算をサポートしていません。そのため、量子化が有効になっていないときに、シミュレータのデフォルトはFP16にです。元のモデルをFP16 RKNNモデルに変換するには、d\_quantizationパラメータセットFalseでrknn.build()インターフェイスを使用します。その後、rknn.init\_runtime(target=None)とrknn.inference()を呼び出して、結果FP16および結果を得るために、シミュレーション結果を出すために、rnn.inserence()インターフェイスを使用します。

<!-- source: EN PDF p132; unit 1391 -->

FP16の推論出力が誤っていれば、次のトラブルシューティングを実行できます。

<!-- source: EN PDF p132; unit 1392 -->

構成エラー

<!-- source: EN PDF p132; unit 1393 -->

モデルの構成情報は、主に rknn.config() インターフェイスに集中しています。同時に、FP16 の精度に影響を与える他の API では、設定情報も少々あります。主なパラメーターは以下の通りです。

<!-- source: EN PDF p132; unit 1394 -->

means\_values / std\_values: モデルの正規化パラメータ。一般に、元のモデルの入力正規化操作は、モデルの入力前処理で実装されます。ただし、推論中の RKNN モデルの場合、この正規化操作を含めることができます (量子化が有効な場合、量子化補正データセットが最初に正規化されます)。したがって、元のモデルに正規化ステップがある場合は、これらのパラメーターが元のモデルで使用されている正規化パラメーターと一致していることを確認してください。

<!-- source: EN PDF p132; unit 1395 -->

input\_size\_list: rknn.load\_tensorflow()、rknn.load\_pytorch()、および rknn.load\_onnx() インターフェイスの入力ノード形状情報が正しく構成されていない場合、誤った推論結果が得られます。

<!-- source: EN PDF p132; unit 1396 -->

入力 / 出力: rknn.load\_tensorflow() インターフェイスと rknn.load\_onnx() インターフェイスの入力ノード名と出力ノード名が正しく構成されていない場合、誤った推論結果が得られます。

<!-- source: EN PDF p132; unit 1397 -->

推論インターフェイスのパラメーター: rknn.inference() インターフェイスの入力パラメーターには、主に input と data\_format が含まれます。

<!-- source: EN PDF p132; unit 1398 -->

一般的にはPython環境では、cv2.imread() を使って画像データが読み込まれます。 この場合、cv2.imread() が BGR で読み込まれる画像フォーマットは BGR であることに注意することが重要です。 元のモデルの入力がBGR(ほとんどのカフェ モデルのような)である場合、RGBの順序を調節する必要性はありません。 しかし、元のモデルの入力がRGBの場合、ユーザーはcv2.cvtColor(img、cv2.COLOR\_BGR2RGB)を使用して画像データをRGBに変換する必要があります。 また、cv2.imread() で読み込まれた画像の形状寸法は3次元ですが、ほとんどのモデルの入力形状は4次元です。 そのため、np.expand\_dims(img, 0) を使用して、 rknn.inference() インターフェイスに渡す前に 4 次元に入力形状を拡大する必要があります。 cv2.imread() で読み込まれた画像のレイアウトは NHWC であり、data\_format のデフォルト値は NHWC なので、data\_format パラメータを設定する必要はありません。

<!-- source: EN PDF p132; unit 1399 -->

モデルの入力データが cv2.imread() で読み込まれない場合は、入力データのレイアウトを理解し、data\_format パラメーターを正しく設定する必要があります。また、入力データの形状が元のモデルと一致していることを確認してください。入力データが画像データの場合、その RGB 順序が元のモデルと一致していることを確認してください。

<!-- source: EN PDF p132; unit 1400 -->

パラメータ設定をチェックすることは重要なステップであり、多くのユーザーがFP16の不当な結果に遭遇する主な理由です。特定のトラブルシューティング手順は次のとおりです。

<!-- source: EN PDF p132; unit 1401 -->

1\。元の推論フレームワークで元のモデルを使用して推論を実行し、推論結果を保存します。

<!-- source: EN PDF p132; unit 1402 -->

2\. RKNN-Toolkit2を使用して元のモデルを変換し、推論します。 前のステップで同じ入力データを使用して、FP16の推論モード(set do\_quantization to False in rknn.build())に設定します。 また、 rknn.init\_runtime()のターゲットパラメータは、インフェレンス用のRKNN-Toolkit2シミュレータを呼び出すためにNoneに設定され、結果を保存します。

<!-- source: EN PDF p132; unit 1403 -->

3\。 2 つの推論の結果を比較します。結果が比較的一貫している場合 (コサイン距離を使用して一貫性を判断できます)、上記の構成が正しいことを示します。

<!-- source: EN PDF p132; unit 1404 -->

4\。結果に一貫性がない場合は、上記のパラメータが正しいかどうかを確認してください。

<!-- source: EN PDF p132; unit 1405 -->

上記のパラメータ構成が正しいことを確認し、結果がまだ矛盾していると確認された場合、FP16式範囲を超えるモデルのテンソルが原因であるかもしれません。

<!-- source: EN PDF p132; unit 1406 -->

FP16の表現範囲を超過

<!-- source: EN PDF p133; unit 1407 -->

FP32からFP16に変換すると、モデルの中間のテンソルはオーバーフローの問題に遭遇する可能性があります。モデルの推論のための典型的なデータタイプはFP32です。インフェレンス中のモデルのテンソルがFP16式範囲(-65504~5504)を超える値を持っている場合は、テンソルはオーバーフローし、異常なモデルの推論結果をもたらします。

<!-- source: EN PDF p133; unit 1408 -->

オーバーフローの問題の場合、ユーザーはシミュレータ FP16 の精度解析に rknn.accuracy\_analysis(..., target=None) インターフェイス (「モデル精度解析」を参照) を使用できます。解析結果のsimulator\_errorの列全体または単一列に異常値がある場合（「inf」などの単語が表示される場合）、FP16オーバーフローが発生する可能性があります。この場合、ユーザーはモデル内のすべてのテンソルが FP16 でオーバーフローしないようにモデル構造を変更してみることができます (BN 層の追加など)。

<!-- source: EN PDF p133; unit 1409 -->

上記のパラメータ構成が正しいことを確認し、FP16のオーバーフローがないと確認した場合、結果はまだ矛盾している、それはシミュレータの内部実装の問題かもしれません。 解析および解像度のためのRockchipNPUチームにモデルの再現ファイルを提供します。

<!-- source: EN PDF p133; unit 1410 -->

#### 7\.1.2 シミュレータの量子化精度 {#712-simulator-quantization-accuracy}

<!-- source: EN PDF p133; unit 1411 -->

FP16の精度の問題を台無しにした後、モデルは定量化することができます(rknn.build()インターフェイスを使用して、do\_quantizationパラメータをTrueに設定します)、そしてその後、rknn.accuracy\_analysis(...、 target=None)インターフェイス(モデル精度分析を参照)は、シミュレータの量子化精度解析を行います。

<!-- source: EN PDF p133; unit 1412 -->

分析結果で、シミュレーター\_error の列全体の精度が大幅に低下しており、シミュレーター\_error の 1 つの列で精度が大幅に低下した特定のレイヤーがないことが判明した場合は、主に次の領域を調査します。

<!-- source: EN PDF p133; unit 1413 -->

構成エラー

<!-- source: EN PDF p133; unit 1414 -->

FP16の推論と構成の問題と同様に、誤った設定は定量化推論精度の問題につながることができます。したがって、FP16の推論の正しい構成を保証する基礎では、次の量子化設定パラメータはまだチェックする必要があります。

<!-- source: EN PDF p133; unit 1415 -->

quant\_img\_RGB2BGR: 量子化された画像をロードする際に RGB2BGR 操作を実行するかどうかを指示します。 より詳細な情報については、量子\_img\_RGB2BGR パラメータの説明を参照してください。 このパラメータは、トレーニングイメージのチャネルオーダーと一致する必要があります。 量子化精度の重要な減少につながる可能性があります。

<!-- source: EN PDF p133; unit 1416 -->

optimization\_level: 最適化レベルの選択。デフォルトは 3 で、速度の優先順位を表します。この場合、パフォーマンスを向上させるために、精度にわずかに影響するいくつかの最適化ルールが有効になります。この設定を下げると (たとえば、0 に設定すると)、これらの最適化ルールは無効になります。

<!-- source: EN PDF p133; unit 1417 -->

dataset: rknn.build() インターフェースの量子化補正データセットの構成。これは、量子化プロセス中に各テンソルの適切な量子化パラメータ (scale/zero\_point) を計算するために使用されます。実際の展開シナリオと大きく異なる修正データセットが選択された場合、精度が低下する可能性があります。さらに、補正セットの画像が多すぎたり少なすぎたりすると、精度に影響が出る可能性があります (通常は 20 ～ 200 の画像を選択します)。

<!-- source: EN PDF p133; unit 1418 -->

量子化パラメータの設定の問題を具体的に確認するには、通常、次の手順に従います。

<!-- source: EN PDF p133; unit 1419 -->

1\。量子化推論を直接実行し、推論結果を確認して、元の推論フレームワークでの元のモデルの推論結果と比較します。結果の差がそれほど大きくない場合は、quant\_img\_RGB2BGR およびデータセット パラメーターが基本的に正しいと考えられます。

<!-- source: EN PDF p133; unit 1420 -->

. . 結果の差がまだ明らかである場合:

<!-- source: EN PDF p133; unit 1421 -->

元のモデルの入力イメージフォーマットがBGR(カフェモデルでは共通)の場合、量\_img\_RGB2BGRを真に変更します。モデル入力のRGB順に関しては、以前のFP16推論精度検証ステップで入力データ処理コードを参照できます。

<!-- source: EN PDF p134; unit 1422 -->

当初は、量子化(dataset.txtの1行のみを1行だけ保存)のために単一の画像を使用し、この画像を使用して推論を実行します。単一の画像の精度が大幅に向上した場合、量子化補正データセットの以前の選択が最適ではないことを示します。展開シナリオに一致させるより良い画像を再選択することを検討してください(改善が明らかでないと、データセットの問題ではないかもしれません)。

<!-- source: EN PDF p134; unit 1423 -->

もともと量子化のために使用していた画像が1つだけあれば(dataset.txtの1列のみです)、ユーザーは数式でより多くの画像を使用することができます。これは約20〜200の画像に増加することができます。

<!-- source: EN PDF p134; unit 1424 -->

上記の設定を確認した後、完全に誤った定量結果はありません。 誤った状況がない場合、上記設定を再度ご確認ください。 設定が正しいことを確認し、モデルの精度がまだ十分でないと、ユーザーは、量子化方法やアルゴリズムなどの関連構成を変更しようとすることができます。 量子化方法と量子化アルゴリズム

<!-- source: EN PDF p134; unit 1425 -->

一部のモデルは量子化に適していません。このような場合は、別の量子化方法やアルゴリズムに切り替えてみてください。現在、レイヤーとチャネルという 2 つの主要な量子化方法があり、rknn.config() インターフェイスの quantized\_method パラメータを通じて設定できます (デフォルトはチャネル)。量子化アルゴリズムには主に、normal、kl\_divergence、mmse が含まれます。これらは、rknn.config() インターフェイスの quantized\_algorithm パラメーターを通じて設定できます (デフォルトはnormal)。手順は次のとおりです。

<!-- source: EN PDF p134; unit 1426 -->

1\。元の方法がレイヤー量子化だった場合は、チャネル量子化に切り替えてみてください。一般に、チャネル量子化は、多くの場合、レイヤー量子化よりも大幅に高い精度を提供します。

<!-- source: EN PDF p134; unit 1427 -->

2\。量子化方式がすでにチャネルであるにもかかわらず精度が不十分な場合は、量子化アルゴリズムを標準から kl\_divergence または mmse に変更することを検討してください。これにより量子化時間が大幅に増加する可能性がありますが、通常よりも高い精度が得られることに注意してください。実行時のパフォーマンスには悪影響はありません。

<!-- source: EN PDF p134; unit 1428 -->

上記の方法を使用した後でも、シミュレータ\_error の列全体の精度が不十分なままで、単一列の一部のレイヤーで精度の大幅な低下が見られる場合は、これらのレイヤーのウェイト分散が不十分であり、量子化後の精度の大幅な低下につながる可能性があります。たとえば、Conv 層の重みの重み分布が非常に不均一な場合、ユーザーはモデルの精度をさらに向上させるためにハイブリッド量子化の使用を検討できます。手順は次のとおりです。

<!-- source: EN PDF p134; unit 1429 -->

1\。精度分析インターフェイスを使用して精度を分析し、精度がさらに低下する原因となっている層を特定し、対応する層の出力テンソル名を記録します。 (注: エラーはレイヤーごとに蓄積されるため、前面に近いレイヤーほど最終的な精度に大きな影響を与えます。したがって、シミュレーター\_error の単一列の精度損失とモデル内のレイヤーの位置の両方を考慮してください。)

<!-- source: EN PDF p134; unit 1430 -->

2\。ハイブリッド量子化方法を使用し、前のステップで取得したテンソル名をハイブリッド量子化構成ファイルに書き込みます (ハイブリッド量子化を参照)。

<!-- source: EN PDF p134; unit 1431 -->

3\。ハイブリッド定量化の手順を完了し、精度をテストします (ユーザーは引き続き精度分析インターフェイスを使用して、精度の変化を確認できます)。

<!-- source: EN PDF p134; unit 1432 -->

一般に、モデルの精度はハイブリッド量子化後に改善できます。改善が明らかでない場合、または十分でない場合は、ユーザーはより多くのレイヤーでハイブリッド量子化を実行してみることができます。ただし、これにより推論パフォーマンスも低下します。したがって、ハイブリッド量子化を適用する場合、ユーザーは精度と速度のバランスをとる必要があります。もう 1 つの特別な方法は、精度が低下した操作が最後の層にある場合、ユーザーはその層の操作の実行を後処理に移動することを選択でき、これによりこの層の精度の問題も効果的に回避できます。

<!-- source: EN PDF p134; unit 1433 -->

QAT(量子化認識トレーニング):

<!-- source: EN PDF p135; unit 1434 -->

ハイブリッド量子化後も精度がまだ不十分な場合、または精度は十分であるがハイブリッド量子化によりパフォーマンスが要件を満たしていない場合、ユーザーは量子化対応トレーニング (QAT) を使用してモデルを再トレーニングすることを検討できます。量子化パラメータを含むモデルをエクスポートします (例: ONNX、PyTorch、TensorFlow Lite などの形式)。量子化対応トレーニングの詳細については、「量子化対応トレーニング (QAT)」を参照してください。

<!-- source: EN PDF p135; unit 1435 -->

### 7\.2 実行時精度のトラブルシューティング {#72-runtime-accuracy-troubleshooting}

<!-- source: EN PDF p135; unit 1436 -->

シミュレータの精度が正常である場合、ボード側のC APIをデプロイする際に異常な推論結果がまだ発生することがあります。この問題には一般的に3つの理由があります。最初のものは、ボードの実行時間にバグが生じます。インターフェイスをプログラミングするとき、第二はRKNPU2 C APIの誤った使用です。第三は、モデルの事前処理や後処理が間違っています。

<!-- source: EN PDF p135; unit 1437 -->

このような問題が発生した場合、ユーザーはまずボード接続機能を使用して、ボードの実行時のバグが原因であるかどうかをすぐに確認できます。ボードの接続に問題がない場合は、C API のデプロイメントの問題を確認してください。

<!-- source: EN PDF p135; unit 1438 -->

#### 7\.2.1 ボード接続精度 {#721-board-connected-accuracy}

<!-- source: EN PDF p135; unit 1439 -->

1\。ボード接続デバッグ環境を構築した後(環境設定についてはNPUデバイス環境設定を参照)、ボードをUSB経由でコンピュータに接続し、RKNN-Toolkit2を使用してボード接続推論(rknn.init\_runtime()のtargetパラメータをtarget='rk3566'などに設定)を実行し、推論結果がおおよそ正しいかどうかを確認します(シミュレータはNPUハードウェアを厳密にシミュレートしていないため、結果が正しくない可能性があります)。シミュレータと完全に一致しているわけではありません）。

<!-- source: EN PDF p135; unit 1440 -->

2\。上記のステップでの推論結果がシミュレータの推論結果と大きく異なる場合、ボードの実行時にバグがあると最初に判断できます。この場合、ユーザーは精度分析インターフェイス (「モデル精度分析」を参照) を使用して、ボード接続の精度分析を実行できます (rknn.accuracy\_analysis() インターフェイスを使用し、target='rk3566' などのターゲット パラメーターを設定します)。精度解析が完了すると、各層の解析結果が出力されます。

<!-- source: EN PDF p135; unit 1441 -->

3\。分析結果の runtime\_error の単一\_sim 列を確認します。コサイン距離が低いか euc ユークリッド距離が高い (黄色または赤色で表示される) 場合、runtime\_error の列全体と simulator\_error の列全体の差が増大する結果、このレイヤーの実装時にランタイムの精度が低下したり、異常が発生したりする可能性があります。この場合、解析結果と再現されたモデルは、修理のために Rockchip NPU チームにフィードバックされます。

<!-- source: EN PDF p135; unit 1442 -->

#### 7\.2.2 実行時の精度 {#722-runtime-accuracy}

<!-- source: EN PDF p135; unit 1443 -->

ボード接続精度には問題がないが、精度に問題がある場合は、ユーザーが RKNN C API を使用してプログラミングする C/C++ コード自体に問題がある可能性があります。この場合、ユーザーは RKNN の C API のインターフェース構成が設定されているかどうかを注意深く確認する必要があります。正しいか、モデルの前処理と後処理のプロセスが正しいかどうか (シミュレータ側のプロセスと完全に一致している必要があります)。ユーザーは次の手順に従ってこれを表示できます。

<!-- source: EN PDF p135; unit 1444 -->

1 円 入力設定とデータの確認

<!-- source: EN PDF p135; unit 1445 -->

C API の入力が正しく設定されているかどうかを確認します。たとえば、RKNN-Toolkit2 は RKNN モデルを変換するときに平均と分散を構成しているため、C/C++ コードで正規化を実行する必要はありません。 3 次元入力の場合、チャネルの順序はモデルのトレーニング中に設定された入力チャネルと一致します。 4 次元入力形状の場合、fmt=NHWC;非 4 次元入力の場合、fmt=UNDEFINED。ユーザーが一般的な API を使用する場合、入力バッファーのサイズは、入力テンソル要素の数 \* 各要素のバイト数に等しくなります。ユーザーがゼロコピー API を使用する場合、rknn\_create\_mem インターフェイスによって作成されるメモリ サイズと入力データ形式については、「RKNN ランタイム ゼロコピーの使用法」の章を参照してください。

<!-- source: EN PDF p136; unit 1446 -->

設定が正しいことを確認した後、入力層のデータを確認する必要があります。ユーザーはアプリケーションを実行する前に RKNN\_LOG\_LEVEL=5 を設定できます。推論中のレイヤーごとの結果は、/data/dumps (Android システム) または /userdata/dumps (Linux システム) ディレクトリに numpy 形式のファイルで保存されます。 InputOperator フィールドを含む numpy ファイルが期待どおりかどうかを確認します。ユーザーが汎用 API を使用する場合、それは入力正規化の結果です。ユーザーがゼロコピー API を使用する場合、それは正規化前のデータです。

<!-- source: EN PDF p136; unit 1447 -->

. . 出力構成とデータをチェック

<!-- source: EN PDF p136; unit 1448 -->

入力が正しいことを確実にした後、コードの出力が正しく設定されているかどうかを確認します。例えば、ユーザーが一般的なAPIを使用する場合は、wend\_float=1を設定する際に出力はfloat32型の結果です。wend\_float=0を設定すると、出力は定量化されたデータタイプまたはFP16タイプ(非定量データタイプ)です。ユーザーがゼロコピーAPIを使用する場合は、入力したテキストを「RKNN Runtime 's' および url's's's で作成するメモリの形式を記述し、指定したファイルと、テキストを生成します。

<!-- source: EN PDF p136; unit 1449 -->

出力層のデータを確認してください。同様に、上記のレイヤーごとの numpy ファイルが生成された後、OutputOperator フィールドを含む numpy ファイルを開いて、データが正しいかどうかを確認します。入力結果が正しく確認されても出力が間違っている場合は、実行時の特定の入出力タイプの処理に問題がある可能性があります。この場合、解析結果と再現されたモデルは、修理のために Rockchip NPU チームにフィードバックされます。

<!-- source: EN PDF p136; unit 1450 -->

## 8 パフォーマンスの最適化 {#8-performance-optimization}

<!-- source: EN PDF p136; unit 1451 -->

### 8\.1 モデルのパフォーマンス最適化分析のプロセス {#81-process-of-model-performance-optimization-analysis}

<!-- source: EN PDF p136; unit 1452 -->

#### 8\.1.1 実行環境の確認 {#811-checking-the-runtime-environment}

<!-- source: EN PDF p136; unit 1453 -->

すべてのパフォーマンス分析と最適化の開始時に、テスト環境のベースラインを確立することが重要です。ベースラインが同じ場合にのみ、測定されたパフォーマンス データが意味を持つようになります。たとえば、異なる周波数で同じモデルの推論パフォーマンスをテストすると、大きな変動が生じる可能性があり、単一バッチの平均フレーム時間では表すことができません。

<!-- source: EN PDF p136; unit 1454 -->

テスト環境のクエリと構成を行う際には、いくつかの点を考慮する必要があります。

<!-- source: EN PDF p136; unit 1455 -->

CPU、DDR、および NPU 周波数のクエリと設定

<!-- source: EN PDF p136; unit 1456 -->

固定周波数は実行速度に直接影響しますが、一般に周波数が高いほどパフォーマンスが向上します。ただし、周波数の変化とパフォーマンスの向上の関係は線形ではありません。周波数を上げると消費電力も増加します。

<!-- source: EN PDF p136; unit 1457 -->

固定周波数を設定するためのコマンドを参照できます: https://github.com/airockchip/rknn\_model\_zoo/ blob/main/scaling\_frequency.sh

<!-- source: EN PDF p136; unit 1458 -->

あるいは、次のコマンドを使用してパフォーマンス モードを設定することもできます。

<!-- source: EN PDF p136; unit 1459 -->

```text
echo performance | tee $(find /sys/ -name *governor) /dev/null || true
```

<!-- source: EN PDF p136; unit 1460 -->

NPU カーネルドライバーのバージョンを確認する

<!-- source: EN PDF p136; unit 1461 -->

特定の機能または演算子のパフォーマンス最適化オプションは、カーネル ドライバーのバージョンに固有である場合があります。新しいカーネル ドライバー バージョンには、最新の基礎となる最適化実装を組み込むことができます。したがって、比較的新しいバージョンのカーネル ドライバーを使用しているかどうかを確認してください。バージョン0.8.8以降にアップデートすることをお勧めします。このステップは必須ではありません。

<!-- source: EN PDF p136; unit 1462 -->

次のコマンドを使用して、カーネル ドライバーのバージョンを確認できます。

<!-- source: EN PDF p137; unit 1463 -->

```text
cat /sys/kernel/debug/rknpu/version # for RK3566/RK3568/RK3588/RK3562/RK3576
cat /proc/rknpu/version # for RV1106/RV1106B/RV1103/RV1103B/RV1126B
```

<!-- source: EN PDF p137; unit 1464 -->

注: RK2118 は NPU バージョン番号をまだ確認していません。 NPU の負荷をチェックします。

<!-- source: EN PDF p137; unit 1465 -->

NPU 負荷は、NPU が単位時間内にタスクを実行している時間の割合を表します。負荷は NPU アクティビティのレベルを反映します。クエリされた負荷が低い場合は、NPU がタスクの送信を長時間待機していることを示します。このような場合、データの入出力のコピー時間、アプリケーションの前処理と後処理の最適化などの要因を調査する必要があります。または、アプリケーションでマルチスレッドを利用すると、NPU の負荷が増加する可能性があります。

<!-- source: EN PDF p137; unit 1466 -->

NPU 負荷は実際の MAC 使用率を直接表すものではないことに注意することが重要です。 MAC 使用率は、NPU ハードウェア ユニットでのタスク実行の効率を反映します。

<!-- source: EN PDF p137; unit 1467 -->

NPU 負荷をクエリするコマンドは次のとおりです。

<!-- source: EN PDF p137; unit 1468 -->

```text
cat /sys/kernel/debug/rknpu/load
# or
cat /proc/debug/rknpu/load
```

<!-- source: EN PDF p137; unit 1469 -->

注: RK2118 は NPU の負荷をまだ点検するサポートしません。

<!-- source: EN PDF p137; unit 1470 -->

#### 8\.1.2 導入時間の分析 {#812-deployment-time-analysis}

<!-- source: EN PDF p137; unit 1471 -->

導入プロセス全体は、時間消費の観点から、ユーザー アプリケーション時間、入出力データのコピー時間、モデル推論時間の 3 つの側面に分けることができます。各ステップの時間分布を分析すると、最適化の優先順位を特定するのに役立ちます。これらのステップの所要時間は、アプリケーションのタイムスタンプによって測定できます。

<!-- source: EN PDF p137; unit 1472 -->

ユーザー申請時間：

<!-- source: EN PDF p137; unit 1473 -->

ユーザー アプリケーション時間は主に、推論プロセス中の NPU 関連以外の時間を指します。通常、これには、論理コードの前処理、後処理、および実行時間が含まれます。ユーザーはこの部分を完全に制御できます。アプリケーション時間が全体の時間に比べて著しく長い場合、コードの最適化と簡素化に加えて、専用のハードウェアを使用して一部の操作の高速化を試みることができます。

<!-- source: EN PDF p137; unit 1474 -->

たとえば、行列の乗算と加算の演算は、Matmul API を使用して NPU 支援計算を呼び出すことで高速化できます。同様に、RGA のインターフェイスを呼び出すことで、画像のスケーリング操作を高速化できます。

<!-- source: EN PDF p137; unit 1475 -->

入出力コピー時間:

<!-- source: EN PDF p137; unit 1476 -->

一般 API を使用する場合、入出力メモリと NPU メモリ間のコピー時間が発生します。この時刻は、一般 API を呼び出すときに出力できます。コピー時間はDDRとCPUの性能に依存します。入出力データが小さい場合、コピー時間は短くなります。ただし、データが大きい場合は時間を無視できません。したがって、ゼロコピー API を使用することをお勧めします。

<!-- source: EN PDF p137; unit 1477 -->

ゼロコピー API を使用する場合、入出力メモリは NPU によって直接アクセスされます。ゼロコピー インターフェイスの詳細な使用方法については、「RKNN ランタイム ゼロコピー インターフェイス」を参照してください。

<!-- source: EN PDF p137; unit 1478 -->

推論時間:

<!-- source: EN PDF p137; unit 1479 -->

NPU が推論に費やす時間は、モデルのサイズやコンパイラ最適化のバージョンなどの要因に影響されます。 RKNN の LOG 出力の推論時間は、RKNN\_LOG\_LEVEL レベルによって異なります。これは、LOG 出力には一定の時間がかかるためです。

<!-- source: EN PDF p137; unit 1480 -->

一般に、単一フレームの推論にかかる時間を表示する場合、LOG レベルは 1 に設定され、複数回実行された後の平均が取得されます。

<!-- source: EN PDF p138; unit 1481 -->

### 8\.2 パフォーマンス分析 {#82-performance-analysis}

<!-- source: EN PDF p138; unit 1482 -->

#### 8\.2.1 プロファイル情報の取得 {#821-obtain-profile-information}

<!-- source: EN PDF p138; unit 1483 -->

レイヤーごとのモデル推論の消費時間を知る必要がある場合は、プログラムを実行する前に次のコマンドを入力して詳細情報を出力できます。

<!-- source: EN PDF p138; unit 1484 -->

```text
export RKNN_LOG_LEVEL=4
./run_rknn_test ./test.rknn ./input.jpg
```

<!-- source: EN PDF p138; unit 1485 -->

Android プラットフォームの場合は、実行後に logcat コマンドを使用して詳細なログを取得できます。

<!-- source: EN PDF p138; unit 1486 -->

RKNN-Toolkit2 を使用している場合は、次のメソッドを使用して各レイヤーの消費時間を取得できます。

<!-- source: EN PDF p138; unit 1487 -->

```text
rknn.init_runtime(target=platform, perf_debug=True)
rknn.eval_perf()
```

<!-- source: EN PDF p138; unit 1488 -->

次のパフォーマンス分析レポートを取得できます。

<!-- source: EN PDF p138; unit 1489 -->

![図 8-1 パフォーマンス分析レポート](/docs/rockchip-rknn-sdk-user-guide/assets/en-p138-figure-01.webp)

| 操作タイプ | 電話番号 | CPU時間(us) | GPU時間(us) | NPU時間(us) | 合計時間(us) | 時間比率(%) |
| --- | --- | --- | --- | --- | --- | --- |
| ConvLeakyRelu | 7 | 0 | 0 | 4584 | 4584 | 53\.77% |
| マックスプール | 6 | 0 | 0 | 2273 | 2273 | 26\.66% |
| コンバージョン | 2 | 0 | 0 | 846 | 846 | 9\.92% |
| ConvAdd | 1 | 0 | 0 | 511 | 511 | 5\.99% |
| スプリット | 1 | 0 | 0 | 152 | 152 | 1\.78% |
| リーキーレル | 1 | 0 | 0 | 68 | 68 | 0\.80% |
| 出力演算子 | 1 | 62 | 0 | 0 | 62 | 0\.73% |
| 入力演算子 | 1 | 29 | 0 | 0 | 29 | 0\.34% |

<!-- source: EN PDF p138; unit 1490 -->

図 8-1 パフォーマンス分析レポート

<!-- source: EN PDF p138; unit 1491 -->

![図 8-2 パフォーマンス分析レポート](/docs/rockchip-rknn-sdk-user-guide/assets/en-p138-figure-02.webp)

| ID | 操作タイプ | データ型 | ターゲット | 入力形状 | 出力形状 | DDRサイクル | NPUサイクル | 最大サイクル数 | 時間(私たち) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 入力演算子 | UINT8 | CPU | \ | (1,3,480,640) | 0 | 0 | 0 | 9 |
| 1 | ConvExSwish | INT8 | NPU | (1,3,480,640),(32,3,3,3),(32) | (1,32,240,320) | 794117 | 1382400 | 1382400 | 2805 |
| 2 | ConvExSwish | INT8 | NPU | (1,32,240,320),(64,32,3,3),(64) | (1,64,120,160) | 665207 | 691200 | 691200 | 1605 |
| 3 | ConvExSwish | INT8 | NPU | (1,64,120,160),(32,64,1,1),(32) | (1,32,120,160) | 332036 | 153600 | 332036 | 832 |
| 4 | ConvExSwish | INT8 | NPU | (1,64,120,160),(32,64,1,1),(32) | (1,32,120,160) | 332036 | 153600 | 332036 | 788 |
| 5 | ConvExSwish | INT8 | NPU | (1,32,120,160),(32,32,1,1),(32) | (1,32,120,160) | 248988 | 153600 | 248988 | 722 |
| 6 | ConvExSwish | INT8 | NPU | (1,32,120,160),(32,32,3,3),(32) | (1,32,120,160) | 250087 | 345600 | 345600 | 768 |
| 7 | 追加 | INT8 | NPU | (1,32,120,160),(1,32,120,160) | (1,32,120,160) | 329574 | 0 | 329574 | 298 |
| 8 | 連結 | INT8 | NPU | (1,32,120,160),(1,32,120,160) | (1,64,120,160) | 494407 | 0 | 494407 | 453 |
| 9 | ConvExSwish | INT8 | NPU | (1,64,120,160),(64,64,1,1),(64) | (1,64,120,160) | 497258 | 307200 | 497258 | 1427 |
| 10 | ConvExSwish | INT8 | NPU | (1,64,120,160),(128,64,3,3),(128) | (1,128,60,80) | 401859 | 691200 | 691200 | 962 |
| 11 | ConvExSwish | INT8 | NPU | (1,128,60,80),(64,128,1,1),(64) | (1,64,60,80) | 167682 | 76800 | 167682 | 405 |

<!-- source: EN PDF p138; unit 1492 -->

図 8-2 パフォーマンス分析レポート

<!-- source: EN PDF p138; unit 1493 -->

全体的なパフォーマンス プロファイルおよびレイヤーごとのパフォーマンス プロファイルに基づいて、必要な情報をすばやく見つけることができます。データに基づいて、さまざまな焦点を当てた後続の最適化戦略を策定できます。プロファイルを取得した後、次の分析を実行できます。時間消費をレイヤーごとに分析して、時間のかかるオペレーターを見つけます。非 NPU 演算子の影響を分析する。 NPU オペレーターのパフォーマンスのボトルネックを分析します。これについては以下で詳しく説明します。

<!-- source: EN PDF p138; unit 1494 -->

#### 8\.2.2 時間のかかるレイヤーごとの分析 {#822-analyzing-the-time-consuming-layer-by-layer}

<!-- source: EN PDF p138; unit 1495 -->

次の図に示すように、[時間] 列から時間のかかる演算子を見つけて、時間のかかる演算子を最初に最適化できます。また、[Op Type] 列を参照して、非常に時間のかかる演算子が同じ OpType に属しているかどうかを確認して、それらを均一に最適化することもできます。

<!-- source: EN PDF p139; unit 1496 -->

![図 8-3 時間のかかるオペレーターのパフォーマンス分析](/docs/rockchip-rknn-sdk-user-guide/assets/en-p139-figure-01.webp)

| ID | 操作タイプ | データ型 | ターゲット | 入力形状 | 出力形状 | DDRサイクル | NPUサイクル | 最大サイクル数 | 時間(私たち) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 117 | シグモイド | INT8 | NPU | (1,83,60,80) | (1,83,60,80) | 186625 | 0 | 186625 | 541 |
| 118 | コンレル | INT8 | NPU | (1,128,60,80),(128,128,3,3),(128) | (1,128,60,80) | 327096 | 1382400 | 1382400 | 1595 |
| 119 | コンレル | INT8 | NPU | (1,128,60,80),(128,128,3,3),(128) | (1,128,60,80) | 327096 | 1382400 | 1382400 | 1596 |
| 120 | コンバージョン | INT8 | NPU | (1,128,60,80),(4,128,1,1),(4) | (1,4,60,80) | 103405 | 19200 | 103405 | 150 |
| 121 | コンバージョン | INT8 | NPU | (1,128,60,80),(1,128,1,1),(1) | (1,1,60,80) | 103345 | 19200 | 103345 | 150 |
| 122 | シグモイド | INT8 | NPU | (1,1,60,80) | (1,1,60,80) | 32181 | 0 | 32181 | 142 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 144 | マル | INT8 | NPU | (1,83,60,80),(1,1,60,80) | (1,83,60,80) | 319655 | 0 | 319655 | 414 |
| 145 | リデュースマックス | INT8 | CPU | (1,83,60,80) | (1,1,60,80) | 0 | 0 | 0 | 7441 |
| 146 | ArgMax | INT8 | CPU | (1,83,60,80) | (1,1,60,80) | 0 | 0 | 0 | 7389 |
| 147 | 形を変える | INT64 | CPU | (1,1,60,80),(3) | (1,60,80) | 0 | 0 | 0 | 69 |
| 148 | 出力演算子 | INT64 | CPU | (1,60,80) | \ | 0 | 0 | 0 | 13 |

<!-- source: EN PDF p139; unit 1497 -->

図 8-3 時間のかかるオペレーターのパフォーマンス分析

<!-- source: EN PDF p139; unit 1498 -->

時間のかかるオペレーターが必ずしも非効率なオペレーターであるとは限りません。 Mac の使用率が高い場合は、時間の消費を減らすためにオペレータのサイズを縮小することを検討する必要があります。ただし、使用率が低い場合は、集中する必要があります。

<!-- source: EN PDF p139; unit 1499 -->

#### 8\.2.3 CPU オペレーターの影響を分析する {#823-analyze-the-impact-of-cpu-operators}

<!-- source: EN PDF p139; unit 1500 -->

以下の図に示すように、時間のかかる演算子が CPU 上で実行されていることがわかります。これらの CPU オペレーターを NPU に変換すると、時間のかかる操作の影響を大幅に改善できます。ユーザーのパフォーマンス最適化に関する問題のほとんどは、CPU オペレーターを NPU に変換した後に解決されます。したがって、CPU オペレーターの時間の浪費状況には特に注意を払う必要があります。

<!-- source: EN PDF p139; unit 1501 -->

![図 8-4 CPU オペレーターのパフォーマンス分析](/docs/rockchip-rknn-sdk-user-guide/assets/en-p139-figure-02.webp)

| 操作タイプ | 電話番号 | CPU時間(us) | GPU時間(us) | NPU時間(us) | 合計時間(us) | 時間比率(%) |
| --- | --- | --- | --- | --- | --- | --- |
| コンレル | 125 | 0 | 0 | 54613 | 54613 | 42\.09% |
| ConvExSwish | 35 | 0 | 0 | 20047 | 20047 | 15\.45% |
| リデュースマックス | 7 | 16104 | 0 | 0 | 16104 | 12\.41% |
| ArgMax | 7 | 14833 | 0 | 0 | 14833 | 11\.43% |
| 連結 | 36 | 0 | 0 | 10464 | 10464 | 8\.06% |
| コンバージョン | 25 | 0 | 0 | 3685 | 3685 | 2\.84% |
| exSoftmax13 | 1 | 0 | 0 | 1916 | 1916 | 1\.48% |
| サイズ変更 | 11 | 0 | 0 | 1893 | 1893 | 1\.46% |
| シグモイド | 12 | 0 | 0 | 1595 | 1595 | 1\.23% |
| 形を変える | 14 | 388 | 0 | 699 | 1087 | 0\.84% |
| マル | 7 | 0 | 0 | 1065 | 1065 | 0\.82% |
| 追加 | 7 | 0 | 0 | 1046 | 1046 | 0\.81% |
| マックスプール | 9 | 0 | 0 | 784 | 784 | 0\.60% |
| 出力演算子 | 32 | 569 | 0 | 0 | 569 | 0\.44% |
| 変換シグモイド | 1 | 0 | 0 | 40 | 40 | 0\.03% |
| 入力演算子 | 1 | 9 | 0 | 0 | 9 | 0\.01% |

<!-- source: EN PDF p139; unit 1502 -->

図 8-4 CPU オペレーターのパフォーマンス分析

<!-- source: EN PDF p139; unit 1503 -->

一般に、オペレーターが非 NPU で実行される理由は次のとおりです。

<!-- source: EN PDF p139; unit 1504 -->

オペレーターのサイズが制限を超えています (OpList ドキュメントのオペレーターのサイズ制限を参照)

<!-- source: EN PDF p139; unit 1505 -->

オペレーターはまだ NPU での操作をサポートしていません (OpList がこのオペレーターをサポートしているかどうかを確認してください。Github プロジェクトで問題を送信できます)

<!-- source: EN PDF p139; unit 1506 -->

NPU ハードウェア制限によりサポートできません (アルゴリズムは他の NPU でサポートされている他の実装と同等であるか)

<!-- source: EN PDF p140; unit 1507 -->

#### 8\.2.4 NPU オペレーターのパフォーマンスのボトルネックの分析 {#824-analysis-of-npu-operator-performance-bottlenecks}

<!-- source: EN PDF p140; unit 1508 -->

NPU オペレーターの時間がかかる問題を分析する場合、DDR サイクル/NPU サイクル/合計サイクルの 3 つの列に基づいて、オペレーターの時間がかかる理論上のボトルネックが帯域幅のボトルネックであるか、コンピューティング能力のボトルネックであるかを判断できます。 DDR サイクルとは、オペレーターが読み取りと書き込みに必要なサイクル数を指します。 NPU 周波数で必要なサイクル数に変換されているため、NPU サイクルと直接比較できます。

<!-- source: EN PDF p140; unit 1509 -->

以下に示すように:

<!-- source: EN PDF p140; unit 1510 -->

![図 8-5 NPU オペレーターのパフォーマンス分析](/docs/rockchip-rknn-sdk-user-guide/assets/en-p140-figure-01.webp)

| ID | 操作タイプ | データ型 | ターゲット | 入力形状 | 出力形状 | DDR サイクル | NPU サイクル | 合計サイクル数 | 時間(私たち) | MacUsage(% [クリップ済み] | タスク番号 | Regcmd サイズ | RW [クリップ] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 入力操作 [クリップ] | UINT8 | CPU | \ | (1,3,300,300) | 0 | 0 | 0 | 12 | \ | 0 | 0 | [切り取られた] |
| 1 | コンバージョン | UINT8 | NPU | (1,3,300,300) | (1,3,300,300) | 261543 | 1582 | 261543 | 585 | 0\.3 | 0 | 0 | 1 [切り抜き] |
| 2 | スプリット | INT8 | CPU | (1,3,300,300) | (1,1,300,300),(1 [クリップ] | 0 | 0 | 0 | 6677 | \ | 0 | 0 | [切り取られた] |
| 3 | コンバージョン | INT8 | NPU | (1,1,300,300) | (1,8,150,150) | 275553 | 17226 | 275553 | 1556 | 1\.23 | 0 | 0 | 1 [切り抜き] |
| 4 | コンバージョン | INT8 | NPU | (1,1,300,300) | (1,8,150,150) | 275553 | 17226 | 275553 | 1505 | 1\.27 | 0 | 0 | 1 [切り抜き] |
| 5 | コンバージョン | INT8 | NPU | (1,1,300,300) | (1,8,150,150) | 275553 | 17226 | 275553 | 1573 | 1\.22 | 0 | 0 | 1 [切り抜き] |
| 6 | 連結 | INT8 | CPU | (1,8,150,150) [切り抜き] | (1,24,150,150) | 0 | 0 | 0 | 4684 | \ | 0 | 0 | 1 [切り抜き] |
| 7 | コンバージョン | INT8 | NPU | (1,24,150,150) | (1,64,150,150) | 329723 | 67500 | 329723 | 684 | 10\.96 | 0 | 0 | 2 [切り抜き] |
| 8 | クリップ | INT8 | NPU | (1,64,150,150) | (1,64,150,150) | 438387 | 0 | 438387 | 729 | \ | 0 | 0 | 2 [切り抜き] |
| 9 | マックスプール | INT8 | NPU | (1,64,150,150) | (1,64,75,75) | 275490 | 0 | 275490 | 725 | \ | 0 | 0 | 1 [切り抜き] |
| 10 | コンバージョン | INT8 | NPU | (1,64,75,75) | (1,64,75,75) | 110676 | 45000 | 110676 | 281 | 17\.79 | 0 | 0 | [切り取られた] |
| 11 | クリップ | INT8 | NPU | (1,64,75,75) | (1,64,75,75) | 109676 | 0 | 109676 | 275 | \ | 0 | 0 | [切り取られた] |
| 12 | コンバージョン | INT8 | NPU | (1,64,75,75) | (1,192,75,75) | 253595 | 1215000 | 1215000 | 1456 | 92\.72 | 0 | 0 | 1 [切り抜き] |
| 13 | クリップ | INT8 | NPU | (1,192,75,75) | (1,192,75,75) | 328817 | 0 | 328817 | 599 | \ | 0 | 0 | 2 [切り抜き] |
| 14 | マックスプール | INT8 | NPU | (1,192,75,75) | (1,192,38,38) | 206599 | 0 | 206599 | 535 | \ | 0 | 0 | 1 [切り抜き] |
| 15 | 平均プール [切り取られた] | INT8 | CPU | (1,192,38,38) | (1,192,38,38) | 0 | 0 | 0 | 16159 | \ | 0 | 0 | [切り取られた] |
| 16 | コンバージョン | INT8 | NPU | (1,192,38,38) | (1,32,38,38) | 50564 | 17328 | 50564 | 192 | 10\.03 | 0 | 0 | [切り取られた] |
| 17 | クリップ | INT8 | NPU | (1,32,38,38) | (1,32,38,38) | 14169 | 0 | 14169 | 121 | \ | 0 | 0 | [切り取られた] |
| 18 | コンバージョン | INT8 | NPU | (1,192,38,38) | (1,64,38,38) | 58609 | 34656 | 58609 | 139 | 19\.95 | 0 | 0 | [切り取られた] |
| 19 | クリップ | INT8 | NPU | (1,64,38,38) | (1,64,38,38) | 28233 | 0 | 28233 | 132 | \ | 0 | 0 | [切り取られた] |
| 20 | コンバージョン | INT8 | NPU | (1,64,38,38) | (1,96,38,38) | 43855 | 155952 | 155952 | 304 | 57 | 0 | 0 | [切り取られた] |
| 21 | クリップ | INT8 | NPU | (1,96,38,38) | (1,96,38,38) | 42297 | 0 | 42297 | 152 | \ | 0 | 0 | [切り取られた] |
| 22 | コンバージョン | INT8 | NPU | (1,96,38,38) | (1,96,38,38) | 55095 | 233928 | 233928 | 399 | 65\.14 | 0 | 0 | [切り取られた] |
| 23 | クリップ | INT8 | NPU | (1,96,38,38) | (1,96,38,38) | 42297 | 0 | 42297 | 153 | \ | 0 | 0 | [切り取られた] |
| 24 | コンバージョン | INT8 | NPU | (1,192,38,38) | (1,64,38,38) | 58609 | 34656 | 58609 | 144 | 26\.74 | 0 | 0 | [切り取られた] |

<!-- source: EN PDF p140; unit 1511 -->

図 8-5 NPU オペレーターのパフォーマンス分析

<!-- source: EN PDF p140; unit 1512 -->

3 番目の層の場合、DDR サイクルは NPU サイクルよりもはるかに大きく、これは、この層がデータの読み取りと書き込みに消費するサイクル数が、動作に必要なサイクル数よりもはるかに大きいことを意味するため、Conv ボトルネックは帯域幅に起因します。

<!-- source: EN PDF p140; unit 1513 -->

12 番目のレイヤーの場合、DDR サイクルは NPU サイクルよりもはるかに小さく、このレイヤーでのデータの読み取りと書き込みに必要なサイクル数が、動作に必要なサイクル数よりもはるかに少ないことを意味するため、Conv ボトルネックは計算に起因します。

<!-- source: EN PDF p140; unit 1514 -->

現在、NPU Cycles 列には Conv に必要な Cycles のみが表示されており、他の演算子タイプは後で追加されます。

<!-- source: EN PDF p140; unit 1515 -->

### 8\.3 量的加速 {#83-quantitative-acceleration}

<!-- source: EN PDF p140; unit 1516 -->

量子化は、モデルの計算量を大幅に削減し、帯域幅の消費量を節約することができます。一方、NPUのINT8コンピューティングパワーは、FP16のそれよりもはるかに大きいため、量子化は、モデルの実行速度を大幅に向上させることができます。定量モデルの展開を使用することをお勧めします。モデルの量子化の使用方法の詳細については、導入を参照してください。

<!-- source: EN PDF p140; unit 1517 -->

### 8\.4 グラフの最適化 {#84-graph-optimization}

<!-- source: EN PDF p140; unit 1518 -->

モデルのグラフ最適化は、全体的な観点からモデルを調整および最適化する最も簡単な方法です。時間の大きな割合を占める演算子またはサブグラフを分析した後、最適化を達成するためにさまざまな方法でグラフを変換できます。グラフの最適化は主に、冗長なオペレーターを節約し、非 NPU OP を NPU に変換し、ハードウェア指向の高効率オペレーターを変換することを目的としています。これらの目標は、場合によっては矛盾する場合があります。たとえば、非 NPU OP を NPU に変換するには、いくつかの追加の演算子が必要になる場合があります。これは、冗長な演算子を節約するという目標に違反しているように見えるかもしれませんが、全体的な推論パフォーマンスの向上には有益です。意味のある。

<!-- source: EN PDF p141; unit 1519 -->

RKNN-Toolkit2 ツールチェーンでは、ソフトウェア スタックはモデル変換プロセス中にすでにある程度のグラフ最適化を実行しています。ただし、このプロセスは全能かつ完璧ではありません。考慮されていない一部のシナリオには、依然として冗長な操作が含まれます。ユーザーは、このセクションで紹介するいくつかのアイデアに基づいて、プリエンプティブなグラフ最適化を実行できます。以下は、それぞれの最適化方法の紹介にすぎません。これは必須ではないため、実際のシナリオでは柔軟に使用する必要があります。

<!-- source: EN PDF p141; unit 1520 -->

#### 8\.4.1 非 NPU OP を NPU OP に変換する {#841-convert-non-npu-op-to-npu-op}

<!-- source: EN PDF p141; unit 1521 -->

非 NPU 演算の場合、同等のグラフ変換をいくつか実行し、それらを NPU でサポートできる演算子に置き換えて、NPU の最適化を実現できます。

<!-- source: EN PDF p141; unit 1522 -->

たとえば、下図では shufflenetv2\_0.5 モデルを例として、チャネル シャッフル動作を畳み込み近似置換に変更しています。重み値は 0/1 で、データの再配置の効果を実現できます。 Transpose および Reshape 操作を NPU に実装できない場合は、これらの演算子を Conv 演算子に統合してデータの再配置を実現できます。

<!-- source: EN PDF p141; unit 1523 -->

![図 8-6 畳み込みの並べ替え](/docs/rockchip-rknn-sdk-user-guide/assets/en-p141-figure-01.webp)

<!-- source: EN PDF p141; unit 1524 -->

図 8-6 畳み込みの並べ替え

<!-- source: EN PDF p141; unit 1525 -->

#### 8\.4.2 ハードウェア ヒューズ機能を使用してネットワークまたはグラフの最適化を設計する {#842-use-hardware-fuse-feature-to-design-network-or-graph-optimization}

<!-- source: EN PDF p141; unit 1526 -->

NPU は一部の演算子の融合をサポートしており、一部の演算子の演算プロセスは NPU の融合ルールに適応するように適切に調整できます。

<!-- source: EN PDF p141; unit 1527 -->

RKNN ソフトウェア スタックはある程度のグラフ最適化を備えていますが、すべての状況を完全にカバーできるわけではありません。一部の特殊なケースでは、理論的には融合できるものの、最終的なグラフ最適化では融合できないグラフ構造が存在します。ユーザーはアルゴリズムを手動で調整して問題を解決できます。

<!-- source: EN PDF p141; unit 1528 -->

たとえば、次の図では、計算の正確さを変更せずに、Transpose オペレータと Clip オペレータの順序を調整することで、Conv と Clip の融合操作が実行され、パフォーマンスが向上します。

<!-- source: EN PDF p142; unit 1529 -->

![図 8-7 演算子グラフの最適化/融合](/docs/rockchip-rknn-sdk-user-guide/assets/en-p142-figure-01.webp)

<!-- source: EN PDF p142; unit 1530 -->

図 8-7 演算子グラフの最適化/融合

<!-- source: EN PDF p142; unit 1531 -->

ハードウェア融合ルールは次のとおりです。

<!-- source: EN PDF p142; unit 1532 -->

| サポートされている融合ルール | 将来の計画でサポートされる融合ルール |
| --- | --- |
| コンブ+レル | アクティベーション+追加(Mul) |
| Conv+PRelu(LeakyRelu) | 追加(Mul)+アクティブ化 |
| 変換+クリップ | 変換+計算 |
| Conv+Sigmoid(Tanh/Elu/Silu...) | コンバージョン+アクティベーション+Mul |
| 変換+追加 | コンバージョン+アクティベーション+プーリング |
| 変換+アクティベーション+追加 | 変換+アクティブ化+加算(Mul)+プーリング |

<!-- source: EN PDF p142; unit 1533 -->

#### 8\.4.3 サブグラフ変換 {#843-subgraph-transformation}

<!-- source: EN PDF p142; unit 1534 -->

特定のサブグラフを分析する場合、アルゴリズムは直観的であるために特定のデプロイメントのパフォーマンスへの影響を考慮していない場合があり、複雑で冗長なグラフ構造が生成されやすくなります。特定の領域のサブグラフは、アルゴリズムの等価性を通じて最適化できます。オペレーターの計算ステップを削減します。

<!-- source: EN PDF p142; unit 1535 -->

たとえば、以下の図は、Yolov5-nano の等価グラフ変換を示しています。これは、複数の複雑なスライス番号を Conv に統合して新しい Conv を形成し、グラフ構造を大幅に簡素化します。

<!-- source: EN PDF p142; unit 1536 -->

解決策のソース: https://github.com/ultralytics/yolov5/issues/4825

<!-- source: EN PDF p143; unit 1537 -->

![図 8-8 演算子の等価グラフ変換](/docs/rockchip-rknn-sdk-user-guide/assets/en-p143-figure-01.webp)

<!-- source: EN PDF p143; unit 1538 -->

図 8-8 演算子の等価グラフ変換

<!-- source: EN PDF p143; unit 1539 -->

#### 8\.4.4 「類似用語の結合」と「共通因子の抽出」 {#844-combining-similar-terms-and-extracting-common-factors}

<!-- source: EN PDF p143; unit 1540 -->

Reshape、Transpose、Slice、一部の Add/Mul/Sub/Div など、特定のオペレータを連続して複数回操作する場合、それらを同じオペレータに単純にマージすることができます。

<!-- source: EN PDF p143; unit 1541 -->

たとえば、次の図では、図の順序を調整するだけで、同様の演算子をマージできます。

<!-- source: EN PDF p143; unit 1542 -->

![図 8-9 類似した用語の演算子結合](/docs/rockchip-rknn-sdk-user-guide/assets/en-p143-figure-02.webp)

<!-- source: EN PDF p143; unit 1543 -->

図 8-9 類似した用語の演算子結合

<!-- source: EN PDF p143; unit 1544 -->

一部のグラフ構造には、同じタイプの操作を並べ替えて単一の操作に抽出できる共通部分がいくつかあります。

<!-- source: EN PDF p143; unit 1545 -->

たとえば、次の図では、オペレータの順序を調整して 1 つの操作のみを実行することで、変形オペレータを個別に抽出できます。

<!-- source: EN PDF p144; unit 1546 -->

![図 8-10 反復性演算子の結合](/docs/rockchip-rknn-sdk-user-guide/assets/en-p144-figure-01.webp)

<!-- source: EN PDF p144; unit 1547 -->

図 8-10 反復性演算子の結合

<!-- source: EN PDF p144; unit 1548 -->

### 8\.5 オペレーターレベルの最適化 {#85-operator-level-optimization}

<!-- source: EN PDF p144; unit 1549 -->

モデルのオペレーターレベルの最適化は、比較的ターゲットを絞った最適化であり、一部の特定のオペレーターの特定の変換設計により、パフォーマンスをさらに向上させることができます。オペレーターの最適化では、ターゲットとなるオペレーター サイズの設計と、ハードウェア実装に最も効率的なサイズ仕様での実行が重要です。たとえば、一部の演算子はサイズとスケールが似ており、整列された操作と整列されていない操作の実行時間は大きく異なる場合があります。違いの理由は、一部のサイズが調整されていない演算子の正確性を確保するために、ハードウェアが追加の冗長操作を必要とするためです。したがって、オペレーターのサイズ設計もモデルのパフォーマンスに大きな影響を与える可能性があります。ユーザーは、次のアイデアに従ってオペレーターを最適化できます。

<!-- source: EN PDF p144; unit 1550 -->

#### 8\.5.1 DDR フレンドリーな OP サイズ設計 (必須ではありません) {#851-ddr-friendly-op-size-design-not-mandatory}

<!-- source: EN PDF p144; unit 1551 -->

一部のアライメント サイズでは、NPU のコンピューティング効率が向上するだけでなく、DDR の読み取りと書き込みもより容易になります。同じ帯域幅条件下では、読み取りと書き込みがより容易になるため、DDR の帯域幅効率が向上し、より優れたパフォーマンスが実現されます。以下に、DDR の読み取りおよび書き込みに適したいくつかのサイズ ルールを示します。これらのルールは必須ではありません。

<!-- source: EN PDF p144; unit 1552 -->

チャネル調整要件

<!-- source: EN PDF p144; unit 1553 -->

アライメント要件を以下の表に示します。

<!-- source: EN PDF p144; unit 1554 -->

表8-1 RK3566/RK3568

<!-- source: EN PDF p144; unit 1555 -->

|  | コンバージョン |  | 深さ方向の変換 | その他OP |
| --- | --- | --- | --- | --- |
| ドキドキ | 入力チャネル | 出力チャネル | 入力 &amp; の出力チャネル | 入力 &amp; の出力チャネル |
| Int8 | 32 | 16 | 32 | 8 |
| Int16 | 16 | 8 | 16 | 4 |
| Float16 | 16 | 8 | 16 | 4 |
| BFloat16 | 16 | 8 | 16 | 4 |

<!-- source: EN PDF p145; unit 1556 -->

表8-2 RK3588/RK3576/RV1126B

<!-- source: EN PDF p145; unit 1557 -->

|  | コンバージョン |  | 深さ方向の変換 | その他OP |
| --- | --- | --- | --- | --- |
| ドキドキ | 入力チャネル | 出力チャネル | 入力 &amp; の出力チャネル | 入力 &amp; の出力チャネル |
| Int8 | 32 | 32 | 64 | 16 |
| Int16 | 32 | 16 | 32 | 8 |
| Float16 | 32 | 16 | 32 | 8 |
| BFloat16 | 32 | 16 | 32 | 8 |
| TFloat32 | 16 | 16 | 16 | 4 |

<!-- source: EN PDF p145; unit 1558 -->

表8-3 RV1106/RV1103

<!-- source: EN PDF p145; unit 1559 -->

|  | コンバージョン |  | 深さ方向の変換 | その他OP |
| --- | --- | --- | --- | --- |
| ドキドキ | 入力チャネル | 出力チャネル | 入力 &amp; の出力チャネル | 入力 &amp; の出力チャネル |
| Int8 | 32 | 16 | 32 | 16 |
| Int16 | 16 | 16 | 16 | 8 |

<!-- source: EN PDF p145; unit 1560 -->

表8-4 RK3562

<!-- source: EN PDF p145; unit 1561 -->

|  | コンバージョン |  | 深さ方向の変換 | その他OP |
| --- | --- | --- | --- | --- |
| ドキドキ | 入力チャネル | 出力チャネル | 入力 &amp; の出力チャネル | 入力 &amp; の出力チャネル |
| Int8 | 32 | 16 | 32 | 16 |
| Int16 | 32 | 8 | 16 | 8 |
| Float16 | 32 | 8 | 16 | 8 |
| BFloat16 | 32 | 8 | 16 | 8 |
| TFloat32 | 16 | 8 | 8 | 4 |

<!-- source: EN PDF p145; unit 1562 -->

高さ \* 幅 &gt; 1 のときに 4 が整列

<!-- source: EN PDF p145; unit 1563 -->

同じサイズの演算子の幅は大きく、高さは小さくなるため、DDR の読み取りと書き込みがより容易になります。以下に示すように: 右画像の畳み込み効率は左画像よりも高くなります。

<!-- source: EN PDF p146; unit 1564 -->

![図 8-11 同じサイズの畳み込みの比較](/docs/rockchip-rknn-sdk-user-guide/assets/en-p146-figure-01.webp)

<!-- source: EN PDF p146; unit 1565 -->

図 8-11 同じサイズの畳み込みの比較

<!-- source: EN PDF p146; unit 1566 -->

#### 8\.5.2 高使用率演算子の設計 {#852-design-of-high-utilization-operator}

<!-- source: EN PDF p146; unit 1567 -->

モデル設計におけるコンピューティング能力の全体的な使用率を向上させるには、一般に、非効率な演算子を避け、より高い使用率を達成しやすい演算子サイズの設計を選択する必要があります。次の章では、可能な限り回避できる非効率な演算子をいくつか挙げ、畳み込みのサイズと使用率の関係について説明します。

<!-- source: EN PDF p146; unit 1568 -->

非効率的なオペレーターを避ける

<!-- source: EN PDF p146; unit 1569 -->

モデル内の次の 3 種類の演算子を減らしてみてください。

<!-- source: EN PDF p146; unit 1570 -->

表 8-5 3 種類の非効率な演算子

<!-- source: EN PDF p146; unit 1571 -->

| データ転送 | サイズ変換 | Non-Relu活性化機能 |
| --- | --- | --- |
| トランスポーズ | サイズ変更 | シグモイド |
| 形を変える | タイル | タン |
| スプリット | プーリング | ソフトプラス |
| 連結 | パッド | ハードウィッシュ |

<!-- source: EN PDF p146; unit 1572 -->

畳み込みサイズと使用率の関係

<!-- source: EN PDF p146; unit 1573 -->

畳み込みのパフォーマンスは計算能力と帯域幅の両方に影響されるため、パフォーマンスを評価するときにハードウェアの計算能力の範囲を示すために MAC 使用率がよく使用されます。

<!-- source: EN PDF p146; unit 1574 -->

ここでは、畳み込みサイズと使用率の関係について、ユーザーがモデルを設計する際のパフォーマンスの参考資料として説明します。以下は経験データに基づく大まかな参考値です。

<!-- source: EN PDF p146; unit 1575 -->

次の名詞に関する注記: KH (カーネル高さ)、KW (カーネル幅)、KC (カーネル チャネル)、type\_bytes (重みビット幅を 8 で割った値)、Ksize (KW または KH)、Kstride (KW または KH 方向のストライド)

<!-- source: EN PDF p146; unit 1576 -->

畳み込み入力および出力 Tensor のチャネルがアライメント要件を満たしている場合 (8.4.1 のテーブル データのアライメントを参照)、使用率は高くなります。

<!-- source: EN PDF p146; unit 1577 -->

入力 Tensor のチャネルが &lt; 256 の場合、使用率は比較的高くなります。チャネルが&gt; 512 の場合、チャネルが増加するにつれて使用率は徐々に低下します。

<!-- source: EN PDF p147; unit 1578 -->

重みサイズに関しては、KH\* KW \* KC \* type\_bytes &lt; 6K バイトの場合に使用率が比較的高くなります。一定のサイズを超えると使用率が大幅に低下します。

<!-- source: EN PDF p147; unit 1579 -->

Ksize/Kstrideの比率が大きいほど、利用率が高い。 例えば(Ksize=3, Kstride=1 は Ksize=2, Kstride=1) よりも優れている

<!-- source: EN PDF p147; unit 1580 -->

出力テンソルの高さ \* 幅 &lt; 16 の場合、使用率は低下します。

<!-- source: EN PDF p147; unit 1581 -->

出力テンソルのチャネルが大きいほど、使用率が高くなります。

<!-- source: EN PDF p147; unit 1582 -->

上記の説明では、独立したサイズによって使用率に影響を与える要因のみを検討しています。実際の導入モデルでの畳み込みによって示される実際の MAC 使用率は、多くの要因の組み合わせの結果です。

<!-- source: EN PDF p147; unit 1583 -->

#### 8\.5.3 部分グラフ融合 {#853-subgraph-fusion}

<!-- source: EN PDF p147; unit 1584 -->

RKNN ソフトウェア スタックは、次の図に示すように、特定のグラフ関係をカスタム演算子と照合します。対応する演算子にマージされていない場合は、接続関係が異なるために一致しないことが確認できます。

<!-- source: EN PDF p147; unit 1585 -->

![図 8-12 Glu サブグラフ融合](/docs/rockchip-rknn-sdk-user-guide/assets/en-p147-figure-01.webp)

<!-- source: EN PDF p147; unit 1586 -->

図 8-12 Glu サブグラフ融合

<!-- source: EN PDF p148; unit 1587 -->

![図 8-13 LayerNorm サブグラフの融合](/docs/rockchip-rknn-sdk-user-guide/assets/en-p148-figure-01.webp)

<!-- source: EN PDF p148; unit 1588 -->

図 8-13 LayerNorm サブグラフの融合

<!-- source: EN PDF p148; unit 1589 -->

サポートされているサブグラフ融合ルールは次のとおりです。

<!-- source: EN PDF p148; unit 1590 -->

スプリット + シグモイド + マル -&gt; GLU

<!-- source: EN PDF p148; unit 1591 -->

ReduceMean + Sub + Pow + ReduceMean + Add + Sqrt + Div (+ Mul + Add) -&gt; LayerNorm

<!-- source: EN PDF p148; unit 1592 -->

## 9 メモリ使用量の最適化 {#9-memory-usage-optimization}

<!-- source: EN PDF p148; unit 1593 -->

### 9\.1 記憶の構成と解析方法の紹介 {#91-introduction-to-memory-composition-and-analysis-methods}

<!-- source: EN PDF p148; unit 1594 -->

#### 9\.1.1 RKNN モデル実行時のメモリ構成 {#911-memory-composition-during-rknn-model-runtime}

<!-- source: EN PDF p148; unit 1595 -->

RKNN モデルのランタイム メモリは主に、重みと内部テンソル、レジスタ設定、入力テンソル、出力テンソルの 4 つの部分で構成されます。ランタイム メモリは通常、rknn\_init 中に作成されます。

<!-- source: EN PDF p148; unit 1596 -->

#### 9\.1.2 モデルメモリ解析手法 {#912-model-memory-analysis-method}

<!-- source: EN PDF p148; unit 1597 -->

rknn\_init() インターフェイスが呼び出された後、ユーザーがモデルによって割り当てられたメモリを表示する必要がある場合、またはモデルの重みを外部に割り当てる必要がある場合は、rknn\_query インターフェイスを呼び出して RKNN\_QUERY\_MEM\_SIZE を渡して、モデルの重みと内部メモリ (入力と出力を除く)、モデル推論に使用されるすべての DMA メモリと SRAM メモリの占有量 (SRAM がオンになっていない場合、またはこれがない場合は 0) をクエリします。機能）。

<!-- source: EN PDF p148; unit 1598 -->

以下はサンプルコードです。

<!-- source: EN PDF p148; unit 1599 -->

```text
 rknn_context ctx = 0;
 // Load RKNN Model
 int ret = rknn_init(&ctx, model_path, 0, NULL, NULL);
 if (ret < 0) {
  printf("rknn_init fail! ret=%d\n", ret);
  return -1;
 }

 // Get weight and internal mem size
 rknn_mem_size mem_size;
 ret = rknn_query(ctx, RKNN_QUERY_MEM_SIZE, &mem_size, sizeof(mem_size));
 if (ret != RKNN_SUCC) {
  printf("rknn_query fail! ret=%d\n", ret);
  return -1;
 }
 printf("total weight size: %d, total internal size: %d\n", mem_size.total_weight_size, mem_size.total_internal_size);
```

<!-- source: EN PDF p149; unit 1601 -->

### 9\.2 外部割り当てメモリの使用方法 {#92-how-to-use-externally-allocated-memory}

<!-- source: EN PDF p149; unit 1602 -->

#### 9\.2.1 入出力メモリを外部から割り当てる {#921-externally-allocate-input-and-output-memory}

<!-- source: EN PDF p149; unit 1603 -->

「C API ゼロコピー プロセス」で説明されている内容によれば、ユーザーがゼロコピー API を使用する場合、入出力テンソルに外部からメモリを割り当て、NPU で使用できるように構成できます。具体的なプロセスについては、「C API ゼロコピー プロセス」のフローチャートを参照してください。外部メモリ割り当てを使用するには、ゼロコピー API のみを使用できることに注意してください。この方法は主に、rknn\_create\_mem() インターフェイスを通じて NPU にメモリを割り当てるのではなく、ユーザーが手動で NPU にメモリを割り当てる必要があるシナリオに適用できます。

<!-- source: EN PDF p149; unit 1604 -->

外部メモリは物理アドレスとfdを用いて記録することができ、主に以下の2つのインターフェースを通じて作成されます。

<!-- source: EN PDF p149; unit 1605 -->

rknn\_create\_mem\_from\_phys(): 物理アドレスを使用して rknn\_tensor\_mem 構造体を作成します。

<!-- source: EN PDF p149; unit 1606 -->

rknn\_create\_mem\_from\_fd(): fd を通じて rknn\_tensor\_mem 構造体を作成します。

<!-- source: EN PDF p149; unit 1607 -->

ここでは、mpi mmz を使用してメモリを作成する例を示します。この例では、rknn\_create\_mem\_from\_phys() インターフェイスを使用して外部メモリの物理アドレスを取得し、物理メモリ情報を含む rknn tensor mem 構造体を作成します。

<!-- source: EN PDF p149; unit 1608 -->

```text
......

// Create input tensor memory
rknn_tensor_mem* input_mems[1];
// default input type is int8 (normalize and quantize need compute in outside)
// if set uint8, will fuse normalize and quantize to npu
input_attrs[0].type = input_type;
// default fmt is NHWC, npu only support NHWC in zero copy mode
input_attrs[0].fmt = input_layout;

input_mems[0] = rknn_create_mem_from_phys(ctx, input_phys, input_virt, input_attrs[0].size_with_stride);

......

// Create output tensor memory
rknn_tensor_mem* output_mems[io_num.n_output];
for (uint32_t i = 0; i < io_num.n_output; ++i) {
  output_mems[i] = rknn_create_mem_from_phys(ctx, output_physs[i], output_virts[i], output_attrs[i].size);
}

// Set input tensor memory
ret = rknn_set_io_mem(ctx, input_mems[0], &input_attrs[0]);
if (ret < 0) {
  printf("rknn_set_io_mem fail! ret=%d\n", ret);
  return -1;
}

// Set output tensor memory
for (uint32_t i = 0; i < io_num.n_output; ++i) {
  // set output memory and attribute
  ret = rknn_set_io_mem(ctx, output_mems[i], &output_attrs[i]);
  if (ret < 0) {
    printf("rknn_set_io_mem fail! ret=%d\n", ret);
    return -1;
  }
}
```

<!-- source: EN PDF p150; unit 1610 -->

fdでは、外部メモリの物理アドレスを参照するだけでなく、外部に割り当てられたメモリも使用できます。以下はサンプルコードです。

<!-- source: EN PDF p150; unit 1611 -->

```text
int mb_flags = RK_MMZ_ALLOC_TYPE_CMA | RK_MMZ_ALLOC_UNCACHEABLE;

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, mem_size.total_weight_size, mb_flags);
if (ret < 0) {
  printf("RK_MPI_MMZ_Alloc failed, ret: %d\n", ret);
  return ret;
}
void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
if (weight_virt == NULL) {
  printf("RK_MPI_MMZ_Handle2VirAddr failed!\n");
  return -1;
}
int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);
if (weight_fd < 0) {
  printf("RK_MPI_MMZ_Handle2Fd failed!\n");
  return -1;
}
weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);
```

<!-- source: EN PDF p150; unit 1612 -->

#### 9\.2.2 外部に割り当てられたモデル メモリ {#922-externally-allocated-model-memory}

<!-- source: EN PDF p150; unit 1613 -->

メモリの構成と分析方法の紹介では、モデルのメモリ占有が 2 つの部分に分かれており、1 つの部分は内部メモリで、もう 1 つの部分は重みメモリであると述べました。アプリケーションが外部に割り当てられたモデル メモリを使用する必要がある場合は、rknn\_set\_weight\_mem()、rknn\_set\_internal\_mem() インターフェイスを通じて、モデルの重みと内部で使用されるメモリを設定できます。以下はサンプルコードです。

<!-- source: EN PDF p150; unit 1614 -->

```text
// Load RKNN Model
ret = rknn_init(&ctx, model_virt, model_size, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
TIME_END(rknn_init);
if (ret < 0) {
  printf("rknn_init fail! ret=%d\n", ret);
  return -1;
}

//query and inset input / output tensor
......

// Allocate weight memory in outside
MB_BLK weight_mb;
rknn_tensor_mem* weight_mem;
ret = RK_MPI_MMZ_Alloc(&weight_mb, SIZE_ALIGN_128(mem_size.total_weight_size), mb_flags);
void* weight_virt = RK_MPI_MMZ_Handle2VirAddr(weight_mb);
int weight_fd = RK_MPI_MMZ_Handle2Fd(weight_mb);

weight_mem = rknn_create_mem_from_fd(ctx, weight_fd, weight_virt, mem_size.total_weight_size, 0);

ret = rknn_set_weight_mem(ctx, weight_mem);
if (ret < 0) {
  printf("rknn_set_weight_mem fail! ret=%d\n", ret);
  return -1;
}
printf("weight mb info: virt = %p, fd = %d, size: %d\n", weight_virt, weight_fd, mem_size.total_weight_size);

// Allocate internal memory in outside
MB_BLK internal_mb;
rknn_tensor_mem* internal_mem;
ret = RK_MPI_MMZ_Alloc(&internal_mb, SIZE_ALIGN_128(mem_size.total_internal_size), mb_flags);
void* internal_virt = RK_MPI_MMZ_Handle2VirAddr(internal_mb);
int internal_fd = RK_MPI_MMZ_Handle2Fd(internal_mb);

internal_mem = rknn_create_mem_from_fd(ctx, internal_fd, internal_virt, mem_size.total_internal_size, 0);
ret = rknn_set_internal_mem(ctx, internal_mem);
if (ret < 0) {
  printf("rknn_set_internal_mem fail! ret=%d\n", ret);
  return -1;
}
printf("internal mb info: virt = %p, fd = %d, size: %d\n", internal_virt, internal_fd, mem_size.total_internal_size);
```

<!-- source: EN PDF p151; unit 1616 -->

### 9\.3 内部メモリの再利用 {#93-internal-memory-reuse}

<!-- source: EN PDF p151; unit 1617 -->

RKNN API は、NPU メモリの外部管理のためのメカニズムを提供します。 RKNN\_FLAG\_MEM\_ALLOC\_OUTSIDE パラメーターを使用して、モデルの中央にあるフィーチャー メモリが外部に割り当てられるように指定できます。この機能の一般的なアプリケーション シナリオは次のとおりです。

<!-- source: EN PDF p151; unit 1618 -->

展開中に、すべての NPU メモリがユーザーによって割り当てられるため、システム メモリ全体の全体的な配置が容易になります。

<!-- source: EN PDF p151; unit 1619 -->

複数のモデルシリアル実行中のシナリオで使用され、特にメモリが非常にタイトであるRV1103/RV1106などのデバイスのために、中間機能メモリは異なるコンテキストで再利用されます。

<!-- source: EN PDF p151; unit 1620 -->

たとえば、次の図には 2 つのモデルがあります。モデル 1 の内部テンソル占有率はモデル 2 よりも大きいです。モデル 1 とモデル 2 が連続して実行される場合、アプリケーションはモデル 1 とモデル 2 が共有するアドレス 0x00000000~0x000c4000 のメモリのみを割り当てることができます。モデル 1 の推論後、このメモリをモデル 2 が内部テンソル データの読み取りおよび書き込みに使用できるため、メモリが節約されます。

<!-- source: EN PDF p152; unit 1621 -->

![図 9-1 同じメモリ アドレス空間を共有する 2 つのモデル内部テンソルの例](/docs/rockchip-rknn-sdk-user-guide/assets/en-p152-figure-01.webp)

<!-- source: EN PDF p152; unit 1622 -->

図 9-1 同じメモリ アドレス空間を共有する 2 つのモデル内部テンソルの例

<!-- source: EN PDF p152; unit 1623 -->

モデル 1 のパスが「model\_path\_a」、モデル 2 のパスが「model\_path\_b」であるとします。サンプルコードは次のとおりです。

<!-- source: EN PDF p152; unit 1624 -->

```text
rknn_init(&ctx_a, model_path_a, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_a, RKNN_QUERY_MEM_SIZE, &mem_size_a, sizeof(mem_size_a));

rknn_init(&ctx_b, model_path_b, 0, RKNN_FLAG_MEM_ALLOC_OUTSIDE, NULL);
rknn_query(ctx_b, RKNN_QUERY_MEM_SIZE, &mem_size_b, sizeof(mem_size_b));

// Get the largest internal size of the two models
max_internal_size = MAX(mem_size_a.total_internal_size, mem_size_b.total_internal_size);
internal_mem_max = rknn_create_mem(ctx_a, max_internal_size);
// Set a model internal memory
internal_mem_a = rknn_create_mem_from_fd(ctx_a, internal_mem_max->fd,
internal_mem_max->virt_addr, mem_size_a.total_internal_size, 0);
rknn_set_internal_mem(ctx_a, internal_mem_a);
// Set b model internal memory
internal_mem_b = rknn_create_mem_from_fd(ctx_b, internal_mem_max->fd,
internal_mem_max->virt_addr, mem_size_b.total_internal_size, 0);
rknn_set_internal_mem(ctx_b, internal_mem_b);
```

<!-- source: EN PDF p153; unit 1625 -->

### 9\.4 マルチスレッドによる RKNN コンテキストの再利用 {#94-multi-threaded-reuse-rknn-context}

<!-- source: EN PDF p153; unit 1626 -->

マルチスレッドのシナリオでは、モデルは複数のスレッドによって同時に実行される場合があります。各スレッドが個別にコンテキストを初期化すると、メモリの消費量が非常に多くなります。したがって、アプリケーションはコンテキストの共有を検討して、RKNN コンテキストの繰り返しのメモリ割り当てを回避し、実行時のメモリ使用量を削減できます。

<!-- source: EN PDF p153; unit 1627 -->

RKNN API は、コンテキストを再利用するためのインターフェイスを提供します。インターフェースは次のように定義されます。

<!-- source: EN PDF p153; unit 1628 -->

```text
int rknn_dup_context(rknn_context* context_in,rknn_context* context_out)
```

<!-- source: EN PDF p153; unit 1629 -->

context\_in は初期化されたコンテキストであり、context\_out は context\_in を再利用するコンテキストです。

<!-- source: EN PDF p153; unit 1630 -->

以下の図に示すように、2 つのコンテキストのモデル構造は同じであるため、コンテキストを再利用できます。

<!-- source: EN PDF p153; unit 1631 -->

![図 9-2 2 つの同一モデルの再利用コンテキストの例](/docs/rockchip-rknn-sdk-user-guide/assets/en-p153-figure-01.webp)

<!-- source: EN PDF p153; unit 1632 -->

図 9-2 2 つの同一モデルの再利用コンテキストの例

<!-- source: EN PDF p153; unit 1633 -->

### 9\.5 複数の解像度モデルは同じ重みを共有します {#95-multiple-resolution-models-share-the-same-weights}

<!-- source: EN PDF p153; unit 1634 -->

解像度が異なる複数のモデルの重みが同じ場合、同じ重みを共有してメモリ使用量を削減できます。 RKNPU SDK のバージョンが 1.5.0 以下の場合、この機能は、少ないメモリ使用量で異なる解像度モデル間の動的な切り替えを実現できます。バージョン 1.5.0 以降、この機能はダイナミック シェイプ機能に置き換えられます。

<!-- source: EN PDF p153; unit 1635 -->

下図に示すように、モデル A とモデル B の重量はまったく同じです。

<!-- source: EN PDF p154; unit 1636 -->

![図 9-3 異なる解像度で重みを共有する 2 つのモデルの例](/docs/rockchip-rknn-sdk-user-guide/assets/en-p154-figure-01.webp)

<!-- source: EN PDF p154; unit 1637 -->

図 9-3 異なる解像度で重みを共有する 2 つのモデルの例

<!-- source: EN PDF p154; unit 1638 -->

アプリケーションは次の手順に従って、同じ重みを共有する複数解像度モデルを実現できます。

<!-- source: EN PDF p154; unit 1639 -->

1\。 RKNN モデルを変換する場合、モデルの 1 つがマスター モデルとして設定され、rknn.config インターフェイスでパラメーター Remove\_weight=False が設定され、もう 1 つのモデルがスレーブ モデルとして設定され、パラメーター Remove\_weight=True が設定されます。マスター RKNN モデルには重みが含まれていますが、スレーブ RKNN モデルには畳み込みクラスの重みが含まれていません。

<!-- source: EN PDF p154; unit 1640 -->

2\。デプロイするときは、最初にマスター RKNN モデルを初期化し、次にスレーブ RKNN モデルを初期化します。スレーブ モデルを初期化するときは、RKNN\_FLAG\_SHARE\_WEIGHT\_MEM フラグを使用し、rknn\_init\_extend パラメーターを追加します。このパラメータ値はマスター モデルのコンテキストです。メイン モデル パスが「model\_A」、スレーブ モデル パスが「model\_B」であるとします。サンプルコードは次のとおりです。

<!-- source: EN PDF p154; unit 1641 -->

```text
rknn_context context_A;
rknn_context context_B;
ret = rknn_init(&context_A,model_A,0,0,NULL);
...
rknn_init_extend extend;
extend.ctx = context_A;
ret = rknn_init(&context_B,model_B,0,RKNN_FLAG_SHARE_WEIGHT_MEM,&extend);
```

<!-- source: EN PDF p155; unit 1642 -->

## 10 トラブルシューティング {#10-trouble-shooting}

<!-- source: EN PDF p155; unit 1643 -->

### 10\.1 NPU SDK環境の問題 {#101-npu-sdk-environment-problem}

<!-- source: EN PDF p155; unit 1644 -->

バージョンの互換性

<!-- source: EN PDF p155; unit 1645 -->

NPU カーネル ドライバー &amp; ランタイム

<!-- source: EN PDF p155; unit 1646 -->

NPU カーネル ドライバーをバージョン 0.9.2 以降にアップグレードすることをお勧めします。問題が発生した場合は、最新の NPU カーネル ドライバー バージョンを更新して問題の解決を試みます。

<!-- source: EN PDF p155; unit 1647 -->

RKNN モデル(RKNN-Toolkit2 によって決定) &amp; 実行時間:

<!-- source: EN PDF p155; unit 1648 -->

表10-1 RKNNモデルとランタイムバージョンの対応

<!-- source: EN PDF p155; unit 1649 -->

| RKNNモデルバージョン | ランタイムバージョン |
| --- | --- |
| 1\.2.0 | &gt;=1.2.0 および &lt;=1.5.0 |
| 1\.3.0 | &gt;=1.3.0 および &lt;=1.5.0 |
| 1\.4.0 | &gt;=1.4.0 および &lt;=1.5.0 |
| 1\.5.0 | 1\.5.0 |
| 1\.5.2 | &gt;=1.5.2 |
| 1\.6.0 | &gt;=1.5.2 |
| 2\.0.0 | &gt;=2.0.0 |
| 2\.1.0 | &gt;=2.1.0 |

<!-- source: EN PDF p155; unit 1650 -->

NPU カーネルドライバーを更新する方法

<!-- source: EN PDF p155; unit 1651 -->

NPU ドライバーをアップグレードするには、ファームウェア全体をアップグレードすることをお勧めします。対応するファームウェアはボードの製造元から提供される必要があります。

<!-- source: EN PDF p155; unit 1652 -->

Docker での NPU の使用

<!-- source: EN PDF p155; unit 1653 -->

Docker コンテナーの起動時に、NPU リソースを特定のパスにマップします。参考コマンドは以下の通りです。

<!-- source: EN PDF p155; unit 1654 -->

```text
docker run -t -i --privileged -v /dev/dri/renderD129:/dev/dri/renderD129 -v /proc/device-tree/compatible:/proc/device-tree/compatible -v /usr/lib/librknnrt.so:/usr/lib/librknnrt.so ai_application:v1.0.0 /bin/bash
```

<!-- source: EN PDF p155; unit 1655 -->

パラメータの説明:

<!-- source: EN PDF p155; unit 1656 -->

/dev/dri/renderD129 は RK3588 の NPU デバイスノードです。このノードで実行時間は NPU を有効にします。

<!-- source: EN PDF p155; unit 1657 -->

/proc/device-tree/compatibility には SOC モデルが記録されます。 RKNN-Toolkit Lite2 などのコンポーネントは、このファイルに依存して現在の SOC 情報を取得します。

<!-- source: EN PDF p155; unit 1658 -->

/usr/lib/librknnrt.so はランタイムファイルです。 RKNN-Toolkit Lite2 と RKNPU2 C API は、NPU リソースを使用するためにこのファイルに依存しています。

<!-- source: EN PDF p155; unit 1659 -->

ai\_application:v1.0.0 は、&lt;Docker イメージ名&gt;:&lt;バージョン&gt; を意味します。

<!-- source: EN PDF p156; unit 1660 -->

### 10\.2 RKNN-Toolkit2 インストールの問題 {#102-rknn-toolkit2-installation-issue}

<!-- source: EN PDF p156; unit 1661 -->

依存関係が厳しすぎると、RKNN-Toolkit2 のインストールが妨げられます

<!-- source: EN PDF p156; unit 1662 -->

すべての依存ライブラリがインストールされましたが、一部のライブラリのバージョンと要件が一致しません。Python ホイール パッケージのインストール時に環境チェックをキャンセルするには、インストール コマンドの後に --no-deps パラメータを追加してみてください。

<!-- source: EN PDF p156; unit 1663 -->

```text
pip install rknn-toolkit2*.whl --no-deps
```

<!-- source: EN PDF p156; unit 1664 -->

PyTorch の依存関係

<!-- source: EN PDF p156; unit 1665 -->

推奨される PyTorch バージョンは、バージョン 1.6.0、1.9.0、1.10、または 1.13.1 です。

<!-- source: EN PDF p156; unit 1666 -->

PyTorch モデルの読み込み機能は PyTorch lib に依存します。 PyTorch のモデルは、浮動小数点モデルと量子化モデル (QAT および PTQ 量子化モデルを含む) に分類されます。

<!-- source: EN PDF p156; unit 1667 -->

PyTorch 1.6.0 によってエクスポートされたモデルの場合、モデルの読み込みエラーを回避するために、RKNN-Toolkit2 が依存する PyTorch バージョンをダウングレードすることをお勧めします。

<!-- source: EN PDF p156; unit 1668 -->

量子化モデル（QAT、PTQ）の場合は、PyTorch 1.10～1.13.1を使用してモデルをエクスポートし、RKNN-Toolkit2が依存するPyTorchのバージョンを1.10～1.13.1にアップグレードすることをお勧めします。

<!-- source: EN PDF p156; unit 1669 -->

要約すると、モデルのエクスポートに使用される PyTorch のバージョンは、RKNN-Toolkit2 が依存する PyTorch のバージョンと可能な限り一致することが推奨されます。

<!-- source: EN PDF p156; unit 1670 -->

TensorFlow の依存関係

<!-- source: EN PDF p156; unit 1671 -->

推奨される TensorFlow バージョンはバージョン 2.6.2、2.8.0 です。

<!-- source: EN PDF p156; unit 1672 -->

RKNN-Toolkit2 の TensorFlow モデル読み込み機能は TensorFlow lib に依存しています。 TensorFlow バージョン間の一般的な互換性により、他のバージョンでは RKNN-Toolkit2 読み込みモデル エラーが発生する可能性があります。したがって、モデルのエクスポートに使用される Tensorflow バージョンは、RKNN-Toolkit2 が依存する Tensorflow バージョンと可能な限り一致することが推奨されます。

<!-- source: EN PDF p156; unit 1673 -->

TensorFlow バージョンによって引き起こされる問題は通常、rknn.load\_tensorflow() ステージに反映され、エラー メッセージは依存する TensorFlow lib パスを指します。

<!-- source: EN PDF p156; unit 1674 -->

RKNN-Toolkit2 インストール パッケージの命名規則

<!-- source: EN PDF p156; unit 1675 -->

リリース バージョン 1.5.2 を例にとると、RKNN-Toolkit2 ホイール パッケージの命名規則は次のとおりです。

<!-- source: EN PDF p156; unit 1676 -->

```text
rknn_toolkit2-1.5.2+b642f30c-cp38-cp38-linux_x86_64.whl
```

<!-- source: EN PDF p156; unit 1677 -->

rknn\_toolkit2: ツール名。

<!-- source: EN PDF p156; unit 1678 -->

1\.5.2: バージョン。

<!-- source: EN PDF p156; unit 1679 -->

b642f30c: コミット ID。

<!-- source: EN PDF p156; unit 1680 -->

cp&lt;xx&gt;-cp&lt;xx&gt;: 該当する Python バージョン。たとえば、cp38-cp38 は、該当する Python バージョンが 3.8 であることを意味します。

<!-- source: EN PDF p156; unit 1681 -->

linux\_x86\_64: システムの種類と CPU アーキテクチャ。

<!-- source: EN PDF p156; unit 1682 -->

システム タイプ、CPU アーキテクチャ、または Python バージョンが一致しないと、RKNN-Toolkit2 のインストールが失敗します。

<!-- source: EN PDF p156; unit 1683 -->

RKNN-Toolkit2 ARM Linux バージョンは利用可能ですか?

<!-- source: EN PDF p157; unit 1684 -->

ARM Linux バージョンはありません。 ARM Linux での推論に Python インターフェイスを使用する必要がある場合は、ARM Linux での Python を使用した推論の実行をサポートする RKNN-Toolkit-lite2 をインストールできます。 bfloat16 lib インストールの失敗

<!-- source: EN PDF p157; unit 1685 -->

bfloat16 lib のインストール中に次のようなエラーが 1 つ発生しました。

<!-- source: EN PDF p157; unit 1686 -->

![図 10-1 bfloat16 依存ライブラリのインストール失敗ログ](/docs/rockchip-rknn-sdk-user-guide/assets/en-p157-figure-01.webp)

元のスクリーンショットは切り取られています。目に見えるテキストのみが転写されます。欠落した部分は再構築されません。

```text
bfloat16.cc:2013:57: note: expected a type, got ‘bfloat16’
bfloat16.cc:2013:57: error: type/value mismatch at argument 2 in templa
e, class Functor> struct greenwaves::{anonymous}::UnaryUFunc’
bfloat16.cc:2013:57: note: expected a type, got ‘bfloat16’
bfloat16.cc:2015:67: error: ‘>>’ should be ‘> >’ within a nested templa
RegisterUFunc<BinaryUFunc<bfloat16, bfloat16, ufuncs::NextAfter>>(
                                                               ^
bfloat16.cc:2015:58: error: type/value mismatch at argument 1 in templa
e, class Functor> struct greenwaves::{anonymous}::BinaryUFunc’
RegisterUFunc<BinaryUFunc<bfloat16, bfloat16, ufuncs::NextAfter>>(
```

<!-- source: EN PDF p157; unit 1687 -->

図 10-1 bfloat16 依存ライブラリのインストール失敗ログ

<!-- source: EN PDF p157; unit 1688 -->

pip ソースを Alibaba ソースに変更するか、RKNN-Toolkit2 を 1.5.0 以降のバージョンに更新します (1.5.0 以降のバージョンでは、bfloat16 ライブラリへの依存関係が削除されています)。

<!-- source: EN PDF p157; unit 1689 -->

### 10\.3 モデル変換パラメータの説明 {#103-model-conversion-parameters-description}

<!-- source: EN PDF p157; unit 1690 -->

この章では主に、モデル変換段階でよく使用されるパラメータの使用方法について説明します。

<!-- source: EN PDF p157; unit 1691 -->

モデルによって決定されるパラメータ

<!-- source: EN PDF p157; unit 1692 -->

モデル変換中、rknn.config() および rknn.build() インターフェイスはモデル変換結果に影響します。 rknn.load\_onnx、rknn.load\_tensorflow() は、モデルの変換結果に影響する入力ノードと出力ノードを指定します。 rknn.load\_pytorch() および rknn.load\_tensorflow() で指定された入力のサイズは、モデル変換の結果に影響します。

<!-- source: EN PDF p157; unit 1693 -->

モデル変換の基本的な手順は次のとおりです。

<!-- source: EN PDF p157; unit 1694 -->

1\. 量的データを用意し、dataset.txtファイルを提供します。

<!-- source: EN PDF p157; unit 1695 -->

2\. RK3566、RV1106などのNPUプラットフォームを決定し、rknn.config() インターフェイスで target\_platformパラメーターを埋めます。

<!-- source: EN PDF p157; unit 1696 -->

3\。入力が 3 チャンネル イメージで、定量化されたデータがイメージ形式 (jpg、png 形式など) である場合、rknn.config() インターフェイスの quant\_img\_RGB2BGR パラメーターの値を決定するには、モデルの入力が RGB か BGR かを確認する必要があります。

<!-- source: EN PDF p157; unit 1697 -->

4\。モデルのトレーニング中に正規化パラメーターを確認して、rknn.config インターフェイスの means\_values パラメーターと std\_values パラメーターの値を決定します。

<!-- source: EN PDF p157; unit 1698 -->

5\。モデルの入力サイズを確認し、rknn.load\_pytorch() インターフェイスの input\_size\_list パラメーターなど、ロード インターフェイスの対応するパラメーターを入力します。

<!-- source: EN PDF p157; unit 1699 -->

6\。 rknn.config() インターフェイスの quantized\_dtype パラメーターの値を決定するために、モデルに量子化ビットが必要であることを確認します。モデルを量子化する必要がない場合、またはすでに量子化されたモデルを読み込む場合、このステップは無視できます。

<!-- source: EN PDF p157; unit 1700 -->

7\。モデルの量子化で使用される量子化アルゴリズムを確認して、rknn.config() インターフェイスの quantized\_algorithm パラメーターの値を決定します。モデルを量子化する必要がない場合、またはすでに量子化されたモデルを読み込む場合、このステップは無視できます。

<!-- source: EN PDF p158; unit 1701 -->

8 円 rknn.build() インターフェイスの do\_quantization パラメータの値を決定するために、モデルが定量化を必要とするかを確認します。 量子化を有効にすると、量子化データを指定するには rknn.build() インターフェイスの dataset パラメータが必要です。 RKNNモデルのクロスプラットフォーム対応

<!-- source: EN PDF p158; unit 1702 -->

rknn.config() の target\_platform によって設定されるプラットフォーム パラメーターの互換性関係は次のとおりです。

<!-- source: EN PDF p158; unit 1703 -->

RK3566のRKNNモデルはRK3568で使用することができます。

<!-- source: EN PDF p158; unit 1704 -->

RK3588のRKNNモデルはRK3588sで使用することができます。

<!-- source: EN PDF p158; unit 1705 -->

RV1106のRKNNモデルはRV1103で使用することができます。

<!-- source: EN PDF p158; unit 1706 -->

量子化データのフォーマットと要件

<!-- source: EN PDF p158; unit 1707 -->

量子化データには 2 つの形式があります。 1 つは画像 (jpg、png) で、RKNN-Toolkit2 は OpenCV インターフェースを呼び出して読み取ります。もう 1 つは npy 形式で、RKNN-Toolkit2 は numpy を呼び出して読み取ります。

<!-- source: EN PDF p158; unit 1708 -->

非 RGB/BGR 画像入力を持つモデルの場合、量子化データを提供するために numpy の npy 形式を使用することをお勧めします。

<!-- source: EN PDF p158; unit 1709 -->

複数入力モデルのdataset.txtファイルの充填形式

<!-- source: EN PDF p158; unit 1710 -->

型定量化は、dataset.txtファイルで量子化データのパスを指定する必要があります。ルールは、1行が入力のセットとして機能することです。モデルに複数の入力がある場合、複数の入力は同じ行に書かれ、スペースによって区切られます。

<!-- source: EN PDF p158; unit 1711 -->

たとえば、2 セットの量子化データを含む単一入力モデルは次のようになります。

<!-- source: EN PDF p158; unit 1712 -->

```text
sampleA.npy
sampleB.npy
```

<!-- source: EN PDF p158; unit 1713 -->

たとえば、2 セットの量子化データを持つ 3 入力モデルは次のようになります。

<!-- source: EN PDF p158; unit 1714 -->

```text
sampleA_in0.npy sampleA_in1.npy sampleA_in2.npy
sampleB_in0.npy sampleB_in1.npy sampleB_in2.npy
```

<!-- source: EN PDF p158; unit 1715 -->

rknn.config()のquant\_img\_RGB2BGRパラメータを確認します。

<!-- source: EN PDF p158; unit 1716 -->

量子化データとして画像（jpg、png）を使用する場合は、quant\_img\_RGB2BGR パラメータを考慮する必要があります。

<!-- source: EN PDF p158; unit 1717 -->

訓練用にRGBイメージを使用する際、quant\_img\_RGB2BGRパラメータをFalseとして設定するか、無視する設定を設定します。その後、Python APIとRKNPU2 CAPIのインフェレンスインターフェースの両方にRGB画像が入力として使用します。

<!-- source: EN PDF p158; unit 1718 -->

モデルは、トレーニングのためにBGRイメージを使用しているとき、量\_img\_RGB2BGRパラメータを真にセットします。 その後、BGR画像をPython APIとRKNPU2 CAPIの推論インタフェースの両方の入力として使用します。 (quant\_img\_RGB2BGRは、量子化ステップで画像を読むことにのみ影響します)。

<!-- source: EN PDF p158; unit 1719 -->

量子化データが numpy の npy 形式で保存されている場合、混乱を避けるために quant\_img\_RGB2BGR パラメーターを使用しないことをお勧めします。

<!-- source: EN PDF p158; unit 1720 -->

rknn.config() での means、std、quant\_img\_RGB2BGR の計算順序

<!-- source: EN PDF p158; unit 1721 -->

quant\_img\_RGB2BGR パラメーターは、量子化ステップでのイメージの読み取りにのみ影響します。他のステップには影響しなくなりました。

<!-- source: EN PDF p158; unit 1722 -->

そのため、RKNN-Toolkit2 Python APIとRKNPU2 C APIの推論インターフェイスでは、最初に入力データは、まず、stdの分割で実行され、その後RKNNモデルに供給されます。

<!-- source: EN PDF p159; unit 1723 -->

非 3 チャネル入力または複数入力を使用するモデルの rknn.config() 推論での means\_valuesandstd\_values の設定。

<!-- source: EN PDF p159; unit 1724 -->

means\_values と std\_values の設定形式は一貫しています。平均値を例として考えてみましょう。

<!-- source: EN PDF p159; unit 1725 -->

入力に N チャネルがあると仮定すると、mean\_values の値は [[channel\_1, channel\_2, channel\_3, channel\_4, ..., channel\_n]] となります。

<!-- source: EN PDF p159; unit 1726 -->

複数の入力がある場合、mean\_values の値は [[チャンネル\_1、チャンネル\_2、チャンネル\_3、チャンネル\_4、...、チャンネル\_n]、[チャンネル\_1、チャンネル\_2、チャンネル\_3、チャンネル\_4、...、チャンネル\_n]] となります。

<!-- source: EN PDF p159; unit 1727 -->

量子化アルゴリズムと量子化枚数の選択

<!-- source: EN PDF p159; unit 1728 -->

RKNN-Toolkit2 の量子化アルゴリズム (rknn.config() の quantized\_algorithm) は、量子化パラメータ補正のための 3 つのアルゴリズム、つまり、normal、mmse、kl\_divergence を提供します。デフォルトでは法線が使用されます。

<!-- source: EN PDF p159; unit 1729 -->

ノーマルは基本的な量子化アルゴリズムです。

<!-- source: EN PDF p159; unit 1730 -->

mmse は、中間層の計算結果を反復し、重み値を特定の範囲内でクリップすることで、より高い推論精度を実現します。 mmse を使用しても量子化の精度が確実に向上するわけではありませんが、通常の方法と比較して、量子化により多くのメモリが占​​有され、より多くの時間がかかります。

<!-- source: EN PDF p159; unit 1731 -->

kl\_divergence には通常より時間がかかりますが、mmse よりははるかに短い時間です。一部のシナリオ (特徴量の分布が不均一な場合) では、より良い改善結果が得られることがあります。

<!-- source: EN PDF p159; unit 1732 -->

最初はノーマルを使用することをお勧めします。量子化精度が良くない場合は、mmse または kl\_divergence を使用してみてください。

<!-- source: EN PDF p159; unit 1733 -->

通常または kl\_divergence の場合、20 ～ 200 セットのデータが推奨されます。 mmse の場合、20 ～ 50 セットのデータが推奨されます。

<!-- source: EN PDF p159; unit 1734 -->

量子化モデルと非量子化モデルと比較した、推論中の入力と出力の違い

<!-- source: EN PDF p159; unit 1735 -->

一般的なRKNPU2 C APIを呼び出すとき(パス\_throughやゼロ\_copyを使用せずにC APIを呼び出すこと)、入力データのデータ型(uint8データ、フロートデータなど)は、モデルが定量化されているか否かで何もしないというわけではありません。出力データはfloat32形式に自動的に処理するか、モデルを定義した形式でフォーマットを保持することができます。Pythonのインフェレンスインターフェイスを使用するときには、いくつかの違いがあります。特定の関係は次のとおりです。

<!-- source: EN PDF p159; unit 1736 -->

表 10-2 Python 推論インターフェイスと一般的な C API インターフェイスの違い

<!-- source: EN PDF p159; unit 1737 -->

| 後モデルの量化 | Python のインフェレンス・インタフェース(rknn.inference())) | C API のインフェレンス・インタフェース(rknn.run())) (非パス\_through、zero\_copy) |
| --- | --- | --- |
| 入力タイプ制限 | 制限なし rknn.inference() の入力は、データ型属性を持つnumpy配列のリストです。 入力はRKNNモデルで必要なデータ型に自動的に変換されます。 | 制限なし rknn\_inputsの rknn\_tensor\_type パラメータは、RKNN\_TENSOR\_FLOAT32, RKNN\_TENSOR\_FLOAT16, RKNN\_TENSOR\_INT8, RK\_TENSOR\_UIN8, RKNN\_TENSOR\_INT16 を実際の入力に応じて指定できます。 指定した後、入力はRKNNモデルで必要なデータ型に自動的に変換されます。 |
| 出力データ型は変更されましたか? | 変更なし 量子化されていないかにかかわらず、Pythonの rknn.inference() インターフェイスはフロート型出力を常に返します。 それ以外のデータ型を指定することはできません。 | 変更しました。 RKNPU2 C API では、 rknn 出力の attr は、float=1 を設定してフロート出力を得ることができます。 量子化後、Wend\_float=0 はモデル定義の型で出力を取得するように設定できます。 例えば、i8 で四分化した場合、int8 のデータ出力。 |
| 入力形式は変更されましたか(NCHW、NHWC)? | 変更なし モデルは、量子化されているか否かにかかわらず、 rknn.inference() インターフェイスのデータ\_format パラメータは、必要に応じてnchw または nhwcに設定できます。 | 変更しました。 たとえ、モデルが定量化されているか否かにかかわらず、rknn 入力の rknn の rknn\_tensor\_format パラメータは、必要に応じて NCHW または NHWC にセットできます。 |

<!-- source: EN PDF p160; unit 1739 -->

オンラインプリコンパイルモードはありますか

<!-- source: EN PDF p160; unit 1740 -->

RKNN-Toolkit2 は、オフライン プリコンパイルされたモデルのエクスポートのみをサポートし、オンライン プリコンパイルされたモデル (RKNN-Toolkit1 でサポートされる) のエクスポートをサポートしないため、オフライン プリコンパイルとオンライン プリコンパイルの間でモードを選択することはできません。

<!-- source: EN PDF p160; unit 1741 -->

RKNN-Toolkitから変換されたRKNNモデルは、RK3566プラットフォームで使用できます

<!-- source: EN PDF p160; unit 1742 -->

それはできません。

<!-- source: EN PDF p160; unit 1743 -->

RKNN-Toolkit から変換された RKNN モデルは、RK1806 / RK1808 / RK3399Pro / RV1109 / RV1126 プラットフォームに適しています。 RK3566 プラットフォームには、RKNN-Toolkit2 から変換された RKNN モデルが必要です。 RKNN-Toolkit2から変換されたRKNNモデルは、RK2118/ RV1103B/ RV1103 / RV1106B / RV1106 / RV1126B / RK3562 / RK3566 / RK3568 / RK3576/ RK3588などのプラットフォームに適しています。

<!-- source: EN PDF p160; unit 1744 -->

RKNN-Toolkit の使用手順については、次のプロジェクトを参照してください:https://github.com/airockc hip/rknn-toolkit

<!-- source: EN PDF p160; unit 1745 -->

RKNN-Toolkit2 の使用方法については、次のプロジェクトを参照してください:https://github.com/airock chinp/rknn-toolkit2

<!-- source: EN PDF p160; unit 1746 -->

### 10\.4 深層学習フレームワークに関するよくある質問 {#104-deep-learning-framework-faqs}

<!-- source: EN PDF p160; unit 1747 -->

#### 10\.4.1 RKNN-Toolkit2 でサポートされる深層学習フレームワークと対応するバージョン {#1041-deep-learning-frameworks-and-corresponding-versions-supported-by-rknn-toolkit2}

<!-- source: EN PDF p160; unit 1749 -->

3.1章を参照してください。

<!-- source: EN PDF p160; unit 1750 -->

#### 10\.4.2 各フレームワークの OP サポート リスト {#1042-op-support-list-for-each-framework}

<!-- source: EN PDF p160; unit 1751 -->

RKNN-Toolkit2 には、フレームワークごとに異なるサポート レベルがあります。詳細については、次のリンクにある RKNNToolkit2\_OP\_Support ドキュメントを参照してください。

<!-- source: EN PDF p160; unit 1752 -->

https://github.com/airockchip/rknn-toolkit2/blob/master/doc/

<!-- source: EN PDF p161; unit 1753 -->

#### 10\.4.3 ONNX モデル変換に関する FAQ {#1043-faqs-about-onnx-model-conversion}

<!-- source: EN PDF p161; unit 1754 -->

モデルのロード時に「解析エラー メッセージ」が表示される

<!-- source: EN PDF p161; unit 1755 -->

たとえば、examples/onnx/resnet50v2 モデルの変換は失敗し、次のようなプロンプトが表示されます。

<!-- source: EN PDF p161; unit 1756 -->

```text
E load_onnx: Catch exception when loading onnx model: /rknn_resnet_demo/resnet50v2.onnx!

E lod_onnx: Traceback (most recent call last):

E load_onnx: File "rknn/api/rknn_base.py", line 1094, in rknn.api.rknn_base.RKNNBase.load_onnx

E load_onnx: File "/usr/local/lib/python3.6/dist-packages/onnx/__init__.py", line 115, in load_model

……

E load_onnx: google.protobuf.message.DecoderError: Error parsing message
```

<!-- source: EN PDF p161; unit 1757 -->

そのため、resnet50v2.onnxモデルが破損している(モデル全体がダウンロードされていない場合)。 モデルを再ダウンロードし、MD5 値が正しいことを確認してください。

<!-- source: EN PDF p161; unit 1758 -->

```text
22ed6e6a8fb9192f0980acca0c941414 resnet50v2.onnx
```

<!-- source: EN PDF p161; unit 1759 -->

動的入力形状はサポートされていますか?

<!-- source: EN PDF p161; unit 1760 -->

たとえば、ONNX の入力次元は [-1, 3, -1, -1] です。これは、バッチ、高さ、幅の次元が固定されていないことを意味します。バージョン 1.5.2 より前の RKNN-Toolkit2 は、動的入力形状をサポートしていません。

<!-- source: EN PDF p161; unit 1761 -->

バージョン 1.5.2 以降は、rknn.config() の Dynamic\_input パラメータを通じて動的入力シェイプをサポートします。詳細については、第 5.4 章を参照してください。

<!-- source: EN PDF p161; unit 1762 -->

出力ノードのカスタマイズ時にエラーが発生する

<!-- source: EN PDF p161; unit 1763 -->

たとえば、出力パラメータを設定して rknn.load\_onnx() を呼び出すと、次のようなエラーが発生します。

<!-- source: EN PDF p161; unit 1764 -->

```text
E load_onnx: the '378' in outputs=['378', '439', '500'] is invalied!
```

<!-- source: EN PDF p161; unit 1765 -->

ログには、出力ノード 378 が無効であることが示されます。これは、outputs パラメーターを正しい出力ノード名に設定する必要があることを意味します。

<!-- source: EN PDF p161; unit 1766 -->

#### 10\.4.4 Pytorch モデル変換に関する FAQ {#1044-faqs-about-pytorch-model-conversion}

<!-- source: EN PDF p161; unit 1767 -->

Pytorch モデルのロード時にエラーが発生します: torch.\_C には \_jit\_pass\_inline 属性がありません

<!-- source: EN PDF p161; unit 1768 -->

エラーログは次のとおりです。

<!-- source: EN PDF p161; unit 1769 -->

```text
'torch._C' has no attribute '_jit_pass_inline'
```

<!-- source: EN PDF p161; unit 1770 -->

PyTorch をバージョン 1.6.0 以降にアップグレードしてください。

<!-- source: EN PDF p161; unit 1771 -->

Pytorchモデルの保存形式

<!-- source: EN PDF p161; unit 1772 -->

現在、torch.jit.trace() によってエクスポートされたモデルのみがサポートされています。 torch.save() インターフェイスは重みパラメータ辞書を保存するだけですが、これにはネットワーク構造情報が欠けており、通常はインポートして RKNN モデルに変換できません。

<!-- source: EN PDF p161; unit 1773 -->

PytorchStreamReader が変換中に失敗しました

<!-- source: EN PDF p162; unit 1774 -->

エラーログは次のとおりです。

<!-- source: EN PDF p162; unit 1775 -->

```text
E Catch exception when loading pytorch model: ./mobilenet0.25_Final.pth!

E Traceback (most recent call last):

……

E cpp_module = torch._C.import_ir_module(cu, f, map_location, extra_files)

E RuntimeError: [enforce fail at inline container.cc:137]. PytorchStreamReader failed reading zip archive: faild
finding central directory frame #0 ……
```

<!-- source: EN PDF p162; unit 1776 -->

その理由は、PyTorch モデルにはネットワーク構造情報が含まれていないためです。

<!-- source: EN PDF p162; unit 1777 -->

通常、.pth ファイルには重みのみが含まれ、ネットワーク構造情報は含まれません。ネットワーク構造を含むモデルをエクスポートするには、対応するネットワーク構造を初期化してから、 net.load\_state\_dict() を使用して .pth 重みファイルをロードします。次に、torch.jit.trace() インターフェイスを使用して、ネットワークの構造と重みを固定します。最後に、torch.jit.save() を使用して、トレースされたモデルを .pt 形式で保存します。これは、rknn.load\_pytorch() インターフェイスで使用して、RKNN モデルに変換できます。変換中に KeyError が発生しました

<!-- source: EN PDF p162; unit 1778 -->

エラーログは次のとおりです。

<!-- source: EN PDF p162; unit 1779 -->

```text
E Traceback (most recent call last):

……

E KeyError: 'aten::softmax'
```

<!-- source: EN PDF p162; unit 1780 -->

KeyError: ‘aten::xxx’ の形式のエラー メッセージが表示される場合は、オペレーターの現在のバージョンがそれをサポートしていないことを意味します。 RKNN-Toolkit2 はバージョンアップするたびにこのようなバグを修正していきます。この問題を解決するには、最新バージョンの RKNN-Toolkit2 を使用してください。

<!-- source: EN PDF p162; unit 1781 -->

「入力中のシンタックスエラー」 変換中に発生したLexToken(xxx)のエラー

<!-- source: EN PDF p162; unit 1782 -->

エラーログは次のとおりです。

<!-- source: EN PDF p162; unit 1783 -->

```text
WARNING: Token 'COMMENT' defined, but not used

WARNING: There is 1 unused token

!!!!! Illegal character '"'

Syntax error in input! LexToken(NAMED_IDENTIFIER, 'fc', 1, 27)

!!!!! Illegal character '"'
```

<!-- source: EN PDF p162; unit 1784 -->

このエラーにはさまざまな理由が考えられます。次の順序でトラブルシューティングを行ってください。

<!-- source: EN PDF p162; unit 1785 -->

1) torch.nn.module はネットワークを作成するために継承されません。 torch.nn.module クラス タイプを継承してネットワークを作成し、torch.jit.trace() を使用して pt ファイルを生成してください。

<!-- source: EN PDF p162; unit 1786 -->

2) RKNN-Toolkit2 1.4.0 以降のバージョンにアップデートするには、torch はバージョン 1.6.0、1.9.0、1.10.0 または 1.13.1 を推奨します。

<!-- source: EN PDF p163; unit 1787 -->

#### Tensorflow モデル変換に関する 10\.4.5 FAQ {#1045-faqs-about-tensorflow-model-conversion}

<!-- source: EN PDF p163; unit 1788 -->

Tensorflow1.x モデル エラー

<!-- source: EN PDF p163; unit 1789 -->

rknn.load\_tensorflow() インターフェイスを使用して tensorflow1.x モデルをロードすると、エラー メッセージが表示されます。

<!-- source: EN PDF p163; unit 1790 -->

```text
E load_tensorflow: Catch exception when loading tensorflow model: ./yolov3_mobilenetv2.pb!

E load_tensorflow: Traceback (most recent call last):

……

E load_tensorflow: tensorflow.python.framework.errors_impl.InvalidArgumentError: Node
'MobilenetV2/expanded_conv/depthwise/BatchNorm/cond/Switch_1' expects to be colocated with unknown node
'MobilenetV2/expanded_conv/depthwise/BatchNorm/moving_mean'

E load_tensorflow: During handling of the above exception, another exception occurred:

E load_tensorflow: Traceback (most recent call last):

E load_tensorflow: File "rknn/api/rknn_base.py", line 990, in rknn.api.rknn_base.RKNNBase.load_tensorflow

……

E load_tensorflow: return func(*args, **kwargs)

E load_tensorflow: File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/importer.py", line
431, in import_graph_def

E load_tensorflow: raise ValueError(str(e))

E load_tensorflow: ValueError: Node 'MobilenetV2/expanded_conv/depthwise/BatchNorm/cond/Switch_1' expects
to be colocated with unknown node 'MobilenetV2/expanded_conv/depthwise/BatchNorm/moving_mean'
```

<!-- source: EN PDF p163; unit 1791 -->

提案:

<!-- source: EN PDF p163; unit 1792 -->

TensorFlow 1.x が現在インストールされている場合は、TensorFlow 2.x に更新してください。

<!-- source: EN PDF p163; unit 1793 -->

RKNN-Toolkit2/RKNPU2を最新バージョンにアップデートします。

<!-- source: EN PDF p163; unit 1794 -->

TransformGraph エラー

<!-- source: EN PDF p163; unit 1795 -->

エラーログは次のとおりです。

<!-- source: EN PDF p163; unit 1796 -->

```text
Traceback (most recent call last):

File "test.py", line 80, in <module>

input_size_list=[[1, 368, 368, 3]])

File "/usr/local/lib/python3.6/site-packages/rknn/api/rknn.py", line 68, in load_tensorflow

input_size_list=input_size_list, outputs=outputs)

File "rknn/api/rknn_base.py", line 940, in rknn.api.rknn_base.RKNNBase.load_tensorflow
File "/usr/local/lib/python3.6/dist-packages/tensorflow/tools/graph_transforms/__init__", line 51, in
TransformGraph.transforms_string, status)

File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/errors_impl.py". ;ome 548, in __exit__

C_api.TF_GetCode(self.status.status)

Tensorflow.python.framework.error_impl.InvalidArgumentError: Beta input to batch norm has bad shape: [24]
```

<!-- source: EN PDF p164; unit 1798 -->

理由:

<!-- source: EN PDF p164; unit 1799 -->

1)RKNN-Toolkit2 はモデル最適化のために TensorFlow のネイティブ TransformGraph 関数を呼び出しますが、失敗します。

<!-- source: EN PDF p164; unit 1800 -->

2)考えられる理由の 1 つは、モデルのエクスポートに使用された TensorFlow のバージョンが、現在インストールされているバージョンと互換性がなくなっていることです。

<!-- source: EN PDF p164; unit 1801 -->

提案:

<!-- source: EN PDF p164; unit 1802 -->

TensorFlow バージョン 1.14.0 を使用してモデルをエクスポートするか、他の深層学習フレームワークで同じタイプのモデルを検索します。 「形状はランク 4 である必要がありますが、ランク 0 です」エラー

<!-- source: EN PDF p164; unit 1803 -->

次のコマンドを使用して PB モデルをロードする場合:

<!-- source: EN PDF p164; unit 1804 -->

```text
  rknn.load_tensorflow(tf_pb='./model.pb',

  inputs=["X","Y"],

  outputs=['generator/xs'],

  input_size_list=1, INPUT_SIZE, INPUT_SIZE, 3)
```

<!-- source: EN PDF p164; unit 1805 -->

エラーが発生します:

<!-- source: EN PDF p164; unit 1806 -->

```text
  E load_tensorflow: Catch exception when loading tensorflow model: ./model.pb!

  E load_tensorflow: Traceback (most recent call last):

  E load_tensorflow: File "/usr/local/lib/python3.6/dist-packages/tensorflow/python/framework/importer.py", line
427, in import_graph_def

  E load_tensorflow: graph._c_graph, serialized, options) # pylint: disable=protected-access

  E load_tensorflow: tensorflow.python.framework.errors_impl.InvalidArgumentError: Shape must be rank 4 but is
rank 0 for 'generator/conv2d_3/Conv2D' (op: 'Conv2D') with input shapes: [], [7,7,3,32].
```

<!-- source: EN PDF p164; unit 1807 -->

原因としては、モデルが多入力モデルであり、rknn.load\_tensorflow() の input\_size\_list が仕様に従って入力されていないことが考えられます。 Examples/functions/multi\_input\_test の次の使用法を参照してください。

<!-- source: EN PDF p165; unit 1808 -->

```text
  rknn.load_tensorflow(tf_pb='./conv_128.pb',

  inputs=['input1', 'input2', 'input3', 'input4'],

  outputs=['output'],

  input_size_list=[[1, 128, 128, 3], [1, 128, 128, 3],

  [1, 128, 128, 3], [1, 128, 128, 1]])
```

<!-- source: EN PDF p165; unit 1809 -->

モデル読み込みエラー時のトラブルシューティング

<!-- source: EN PDF p165; unit 1810 -->

まず、元の深層学習フレームワークがモデルを読み込んで正しく呼び出すことができるかどうかを確認します。

<!-- source: EN PDF p165; unit 1811 -->

次に、RKNN-Toolkit2 を最新バージョンにアップグレードしてください。モデルに RKNN-Toolkit2 がサポートしていないレイヤー (または OP) がある場合、デバッグ ログにプロンプ​​トが表示されます。必要に応じて、RKNN(verbose=True) を呼び出して、さらに多くの変換ログを有効にします。

<!-- source: EN PDF p165; unit 1812 -->

それでも解決できない場合は、RKNN-Toolkit2 のバージョンと詳細なエラー ログを Rockchip NPU 開発チームに提供してください。

<!-- source: EN PDF p165; unit 1813 -->

### 10\.5 モデルの定量化の問題 {#105-model-quantification-issues}

<!-- source: EN PDF p165; unit 1814 -->

モデルサイズに対する量子化の影響

<!-- source: EN PDF p165; unit 1815 -->

状況は 2 つあります。インポートされたモデルが量子化モデルの場合、rknn.build() インターフェイスの do\_quantization=False はモデル内の量子化パラメーターを使用します。インポートされたモデルが浮動小数点モデルの場合、 do\_quantization=False は量子化操作を実行しませんが、精度をほとんど損なうことなく重みを float32 から float16 に変換します。どちらの場合もモデル サイズが小さくなり、モデル全体の占有スペースが小さくなります。

<!-- source: EN PDF p165; unit 1816 -->

モデルを量子化するとき、画像はモデル入力のサイズと一致している必要がありますか?

<!-- source: EN PDF p165; unit 1817 -->

不要です。

<!-- source: EN PDF p165; unit 1818 -->

RKNN-Toolkit2 はこれらの画像のサイズを自動的に変更します。ただし、サイズ変更操作では画像情報も変更され、量子化精度に一定の影響を与える可能性があるため、入力サイズと一致する画像を使用することが最善です。

<!-- source: EN PDF p165; unit 1819 -->

補正データが npy 形式などの非画像形式の場合、モデルが入力した形状と一致している必要があります。

<!-- source: EN PDF p165; unit 1820 -->

rknn\_batch\_size パラメータに従って量子化補正データを変更する必要があるかどうか

<!-- source: EN PDF p165; unit 1821 -->

不要です。

<!-- source: EN PDF p165; unit 1822 -->

rknn.build() の rknn\_batch\_size パラメーターは、最終的にエクスポートされた RKNN モデルのバッチ ディメンション (1 から rknn\_batch\_size まで) のみを変更し、量子化ステージのプロセスには影響しません。したがって、量子化補正データは非バッチモデルと同様に用意する必要があります。

<!-- source: EN PDF p165; unit 1823 -->

モデルの量子化中に、一定時間が経過すると変換プログラムが停止するか強制終了される

<!-- source: EN PDF p165; unit 1824 -->

モデルの量子化プロセス中に、RKNN-Toolkit2 はパーティション化されたシステム メモリを割り当てます。これにより、プログラムが強制終了または停止する可能性があります。

<!-- source: EN PDF p165; unit 1825 -->

解決策: コンピューターのメモリを増やすか、仮想メモリ (スワップ パーティション) を増やします。

<!-- source: EN PDF p166; unit 1826 -->

### 10\.6 モデル変換の問題 {#106-model-conversion-issues}

<!-- source: EN PDF p166; unit 1827 -->

よくある変換のバグ

<!-- source: EN PDF p166; unit 1828 -->

次のような変換エラーが発生した場合は、現在のバージョンのバグが原因である可能性があります。 RKNN-Toolkit2 を最新バージョンに更新してみてください。

<!-- source: EN PDF p166; unit 1829 -->

同様のエラーを推測\_形状します

<!-- source: EN PDF p166; unit 1830 -->

```text
  (op_type:Mul, name:Where_2466_mul): Inferred elem type differs from existing elem type: (FLOAT) vs
(INT64)

  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1555, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 5409, in rknn.api.graph_optimizer.GraphOptimizer.run

  E build: File "rknn/api/graph_optimizer.py", line 5123, in
rknn.api.graph_optimizer.GraphOptimizer._fuse_ops

  E build: File "rknn/api/ir_graph.py", line 180, in rknn.api.ir_graph.IRGraph.rebuild

  E build: File "rknn/api/ir_graph.py", line 140, in rknn.api.ir_graph.IRGraph._clean_model

  E build: File "rknn/api/ir_graph.py", line 56, in rknn.api.ir_graph.IRGraph.infer_shapes

  E build: File "/home/anaconda3/envs/rk2/lib/python3.6/site-packages/onnx/shape_inference.py", line 35, in
infer_shapes

  E build: inferred_model_str = C.infer_shapes(model_str, check_type)

  E build: RuntimeError: Inferred elem type differs from existing elem type: (FLOAT) vs (INT64)
```

<!-- source: EN PDF p166; unit 1831 -->

または:

<!-- source: EN PDF p166; unit 1832 -->

```text
  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1643, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 6256, in
rknn.api.graph_optimizer.GraphOptimizer.fuse_ops

  E build: File "rknn/api/ir_graph.py", line 285, in rknn.api.ir_graph.IRGraph.rebuild

  E build: File "rknn/api/ir_graph.py", line 149, in rknn.api.ir_graph.IRGraph._clean_model

  E build: File "rknn/api/ir_graph.py", line 62, in rknn.api.ir_graph.IRGraph.infer_shapes

  E build: File "/usr/local/lib/python3.6/dist-packages/onnx/shape_inference.py", line 35, in infer_shapes

  E build: inferred_model_str = C.infer_shapes(model_str, check_type)
  E build: RuntimeError: Inferred shape and existing shape differ in rank: (0) vs (3)
```

<!-- source: EN PDF p167; unit 1834 -->

または:

<!-- source: EN PDF p167; unit 1835 -->

```text
  (op_type:ReduceMax, name:ReduceMax_18): Interred shape and existing shape differ in rank: (3) vs (0)

  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  ……

  E build: RuntimeError: Interred shape and existing shape differ in rank: (3) vs (0)
```

<!-- source: EN PDF p167; unit 1836 -->

\_p\_fuse\_two\_mul 同様のエラー

<!-- source: EN PDF p167; unit 1837 -->

```text
  E build: Catch exception when building RKNN model!

  E build: Traceback (most recent call last):

  E build: File "rknn/api/rknn_base.py", line 1643, in rknn.api.rknn_base.RKNNBase.build

  E build: File "rknn/api/graph_optimizer.py", line 6197, in
rknn.api.graph_optimizer.GraphOptimizer.fuse_ops

  E build: File "rknn/api/graph_optimizer.py", line 204, in rknn.api.graph_optimizer._p_fuse_two_mul

  E build: ValueError: non-broadcastable output operand with shape () doesn't match the broadcast shape
(3,2)
```

<!-- source: EN PDF p167; unit 1838 -->

「セグメンテーション違反」と同様のエラー

<!-- source: EN PDF p167; unit 1839 -->

ピコデットモデル変換エラーなど:

<!-- source: EN PDF p167; unit 1840 -->

```text
 I _fold_constant remove nodes = ['Shape_0', 'Gather_4', 'Shape_1', 'Gather_6', 'Unsqueeze_0',
'Concat_8', 'Cast_3']

Segmentation fault (Core dumped)
```

<!-- source: EN PDF p167; unit 1841 -->

\_p\_fuse\_mul\_into\_conv 同様のエラー

<!-- source: EN PDF p167; unit 1842 -->

```text
E build: Catch exception when building RKNN model:

……
E build: ValueError: non broadcastable output operand whith shape (1,258,1,256) doesn`t match the
broadcast shape (80256,258,1,256)
```

<!-- source: EN PDF p167; unit 1843 -->

RKNNでOPがサポートされているかどうかを判断する方法

<!-- source: EN PDF p167; unit 1844 -->

モデルを直接変換します。サポートされていない場合は、関連するプロンプトが表示されます。

<!-- source: EN PDF p167; unit 1845 -->

次の 2 つのオペレータ サポート ドキュメントも参照できます。

<!-- source: EN PDF p167; unit 1846 -->

RKNN-Toolkit2 リリース パッケージの doc/RKNNToolKit2\_OP\_Support-x.x.x.md ドキュメント。これは、各フレームワークの大まかなサポート リストです。

<!-- source: EN PDF p168; unit 1847 -->

RKNPU2リリースパッケージの doc/RKNN\_Compiler\_Support\_Operator\_List\_vx.x.x.pdfドキュメントには、詳細な RKNN 演算子仕様が含まれています。 'expand' がサポートされていないことをプロンプト

<!-- source: EN PDF p168; unit 1848 -->

提案します:

<!-- source: EN PDF p168; unit 1849 -->

1\. 既に新しいバージョンでは、CPUの「拡張」をサポートしており、RKNN-Toolkit2 / RKNPU2を最新バージョンにアップデートすることができます。

<!-- source: EN PDF p168; unit 1850 -->

2\。モデルを変更し、「展開」の代わりに「繰り返し」を使用します。

<!-- source: EN PDF p168; unit 1851 -->

ヒント「reducesum でサポートされていない dim に対応する」

<!-- source: EN PDF p168; unit 1852 -->

モデル変換は、次のように「Reducum でサポートされていない dims に対応します、dims: 6」と表示されます。

<!-- source: EN PDF p168; unit 1853 -->

```text
D RKNN: [14:54:19.434] >>>>>> start: N4rknn17RKNNInitCastConstE

D RKNN: [14:54:19.434] <<<<<<<< end: N4rknn17RKNNInitCastConstE

D RKNN: [14:54:19.434] >>>>>> start: N4rknn20RKNNMultiSurfacePassE

D RKNN: [14:54:19.434] <<<<<<<< end: N4rknn20RKNNMultiSurfacePassE

D RKNN: [14:54:19.434] >>>>>> start: N4rknn14RKNNTilingPassE

D RKNN: [14:54:19.434] <<<<<<<< end: N4rknn14RKNNTilingPassE

D RKNN: [14:54:19.434] >>>>>> start: N4rknn23RKNNProfileAnalysisPassE

D RKNN: [14:54:19.434] <<<<<<<< end: N4rknn23RKNNProfileAnalysisPassE

D RKNN: [14:54:19.434] >>>>>> start: OpEmit

E RKNN: [14:54:19.438] Meet unsupported dims in reducesum, dims: 6

Aborted (core dumped)
```

<!-- source: EN PDF p168; unit 1854 -->

現在、RKNN は 6 次元 OP をサポートしていません。ほとんどの場合、4 次元のみをサポートします。他の次元にはいくつかの制限があります。

<!-- source: EN PDF p168; unit 1855 -->

NonMaxSuppressionによる変換エラー

<!-- source: EN PDF p168; unit 1856 -->

NonMaxSuppression、RKNN などの後処理 Ops は現在サポートされていません。

<!-- source: EN PDF p168; unit 1857 -->

次のように、グラフの後処理サブグラフ部分を削除できます。

<!-- source: EN PDF p168; unit 1858 -->

```text
rknn.load_onnx(model='picodet_xxx.onnx', outputs=['concat_4.tmp_0', 'tmp_16'])
```

<!-- source: EN PDF p168; unit 1859 -->

削除されたサブグラフは CPU 側で個別に処理されます。

<!-- source: EN PDF p168; unit 1860 -->

「無効な展開形状」と同様のエラー

<!-- source: EN PDF p168; unit 1861 -->

たとえば、rvm\_mobilenetv3\_fp32.onnx が変換されると、次のエラーが発生します。

<!-- source: EN PDF p168; unit 1862 -->

```text
[E:onnxruntime:, sequential_executor.cc:333 Execute] Non-zero status code returned while running Expand node.
Name:'Expand_294' Status Message: invalid expand shape

E build: Catch exception when building RKNN model!
E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1638, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/graph_optimizer.py", line 5529, in rknn.api.graph_optimizer.GraphOptimizer.fold_constant

E build: File "rknn/api/session.py", line 69, in rknn.api.session.Session.run

E build: File "/home/cx/work/tools/Anaconda3/envs/rknn/lib/python3.8/site-packages/onnxruntime/capi/onnxruntime_inference_collection.py", line 124, in run

E build: return self._sess.run(output_names, input_feed, run_options)

E build: onnxruntime.capi.onnxruntime_pybind11_state.InvalidArgument: [ONNXRuntimeError] : 2 :
INVALID_ARGUMENT : Non-zero status code returned while running Expand node. Name:'Expand_294' Status
Message: invalid expand shape
```

<!-- source: EN PDF p169; unit 1864 -->

downsample\_ratio の入力値によってモデルの内部特徴のサイズが変化するため、この種のグラフは本質的に動的グラフです。モデルのダウンサンプル\_比率のロジックを変更し、内部フィーチャの形状を制御するために入力値を使用しないことをお勧めします。ダイナミック グラフ関数を使用する必要がある場合は、RKNN-Toolkit2 を 1.5.2 に更新した後、dynamic\_shape 関数を使用してダイナミック グラフをシミュレートできます (モデルのダウンサンプル\_ratio のロジックも変更する必要があり、内部フィーチャの形状を制御するために入力値を使用しないでください。現在、dynamic\_shape 関数は入力形状が可変の場合のみサポートしています)。

<!-- source: EN PDF p169; unit 1865 -->

rknn.config() の平均\_値同様のエラー

<!-- source: EN PDF p169; unit 1866 -->

平均/標準を次のように設定します。

<!-- source: EN PDF p169; unit 1867 -->

```text
rknn.config(mean_values=[128, 128, 128], std_values=[128, 128, 128])
```

<!-- source: EN PDF p169; unit 1868 -->

エラーが報告されます:

<!-- source: EN PDF p169; unit 1869 -->

```text
--> Loading model

transpose_input for input_1: shape must be rank 4, ignored

E load_tflite: The len of mean_values ([128, 128, 128]) for input 0 is wrong, expect 32!
```

<!-- source: EN PDF p169; unit 1870 -->

そのため、モデルの入力は3チャンネル画像データではない(例えば、入力形状は1x32ではなく、画像データではない)。 今回は

<!-- source: EN PDF p169; unit 1871 -->

入力チャンネル数に応じて、mean\_values /std\_values を設定する必要があります。

<!-- source: EN PDF p169; unit 1872 -->

モデルが平均値/標準値を指定する必要がない場合、rknn.config は平均値/標準値/標準値を設定できません (通常、平均値/標準値は画像入力に対してのみ有効です)

<!-- source: EN PDF p169; unit 1873 -->

モデルに 4 次元を超える (5 または 6 次元) 場合、エラーが報告されます。

<!-- source: EN PDF p169; unit 1874 -->

モデル内に 4 次元を超える Ops (5 次元や 6 次元など) がある場合、次のエラーが報告されます。

<!-- source: EN PDF p170; unit 1875 -->

```text
E build: Catch exception when building RKNN model!

E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1580, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/rknn_base.py", line 341, in rknn.api.rknn_base.RKNNBase._generate_rknn

E build: File "rknn/api/rknn_base.py", line 307, in rknn.api.rknn_base.RKNNBase._biild_rknn

E build: IndexError: vector::_M_range_check: __n (which is 4) >= this->size() (which is 4)
```

<!-- source: EN PDF p170; unit 1876 -->

RKNN は、現在、OP を 4 以上の次元でサポートしていないため、手動で削除できます。 RKNNは、ダイナミックな進化をサポート

<!-- source: EN PDF p170; unit 1877 -->

現在、RK3588/RK3576/RV1126Bプラットフォームは、グループパラメータ1で動的に関与するサポートをしています。 他のプラットフォームはまだサポートされていません。

<!-- source: EN PDF p170; unit 1878 -->

「入力データ型 'float16' をサポートしていません」エラー

<!-- source: EN PDF p170; unit 1879 -->

Pytorch でトレーニングされたモデルの重みの型は float16 であり、RKNN に変換すると次のエラーが発生します。

<!-- source: EN PDF p170; unit 1880 -->

```text
--> Building model

E build: Not support input data type 'float16'

W build: ==================== WARN(3) =================

E rknn-toolkit2 version: 1.3.0-11912b58

E build: Catch exception when building RKNN model!

E build: Traceback (most recent call last):

E build: File "rknn/api/rknn_base.py", line 1638, in rknn.api.rknn_base.RKNNBase.build

E build: File "rknn/api/graph_optimizer.py", line 5524, in rknn.api.graph_optimizer.GraphOptimzer.fold_constant

E build: File "rknn/api/load_checker.py", line 63, in rknn.api.load_checker.create_random_data

E build: File "rknn/api/rknn_log.py", line 113, in rknn.api.rknn_log.RKNNLog.e

E build: ValueError: Not support input data type 'float16'!
```

<!-- source: EN PDF p170; unit 1881 -->

現在、RKNN-Toolkit2 は float16 重み型の Pytorch モデルをサポートしていないため、float32 に変更する必要があります。

<!-- source: EN PDF p170; unit 1882 -->

動的グラフ関連のエラー

<!-- source: EN PDF p170; unit 1883 -->

モデルを変換するときに、次のようなエラーが発生した場合:

<!-- source: EN PDF p170; unit 1884 -->

```text
E build: ValueError: The Op of 'NonZero' is not support! it will cause the graph to be a dynamic graph!
```

<!-- source: EN PDF p171; unit 1885 -->

OP はモデルが動的グラフになるようにし、モデルを手動で変更し、他の OP に置換したり削除する必要があることを意味します。 RKNNモデルサイズ問題

<!-- source: EN PDF p171; unit 1886 -->

モデル変換が完了すると、変換された RKNN モデルは元のモデルよりも大きくなる可能性があり、これはモデルの入力形状に関連している可能性もあります。 RKNN モデルには重みやグラフ構造情報だけでなく、多くの NPU レジスタ構成情報も含まれており、実行時の効率を向上させるために OP 逆アセンブリやその他の操作が実行される場合があり、これにより RKNN モデルが大きくなる場合があるため、この現象は正常です。

<!-- source: EN PDF p171; unit 1887 -->

### 10\.7 シミュレータまたはデバイスによる推論の説明 {#107-description-of-inference-with-simulator-or-device}

<!-- source: EN PDF p171; unit 1888 -->

用語の説明

<!-- source: EN PDF p171; unit 1889 -->

シミュレータ推論: RKNN-Toolkit2 は、Linux x86\_64 プラットフォーム上で、開発ボードなしでモデル推論を実行し、推論結果を取得できるシミュレータ機能を提供します。 (この関数の出力結果はボード側と一致しない可能性があります。ボード接続またはオンボードで推論することをお勧めします)。

<!-- source: EN PDF p171; unit 1890 -->

ボード接続による推論: ボードが PC に接続されている場合、RKNN-Toolkit2 Python API を使用してモデルを推論し、推論結果を取得します。

<!-- source: EN PDF p171; unit 1891 -->

オンボードの推論: RKNPU2のC APIインターフェイスを使用して、推論結果を得ることができます。

<!-- source: EN PDF p171; unit 1892 -->

シミュレータの推論結果がボードに接続されたものと一致しない

<!-- source: EN PDF p171; unit 1893 -->

これが発生した場合、ボード側の結果が正しくないことを意味している可能性があります。

<!-- source: EN PDF p171; unit 1894 -->

ハードウェアとドライバーの違いにより、シミュレーターがボードとまったく同じ結果を得ることが保証されていません。ただし、差が大きすぎる場合は、オンボードドライバーのバグが原因である可能性が高く、問題は分析とデバッグのために RK の NPU チームにフィードバックされます。

<!-- source: EN PDF p171; unit 1895 -->

ボード接続による推論の仕組み

<!-- source: EN PDF p171; unit 1896 -->

ボード接続のインフェレンスを使用する場合、RKNN-Toolkit2は、ボード側のrknn\_serverと通信します。 通信中に、モデルとモデルの入力はPC側からボード側に送信され、その後、RKNPU2 C APIはモデルの侵入を実行するために呼び出されます。 ボード側のインフェレンスが完了すると、結果はPCに送信されます。

<!-- source: EN PDF p171; unit 1897 -->

ボード接続での推論結果とボード上での推論結果の違い

<!-- source: EN PDF p171; unit 1898 -->

ボード接続によるインフェレンスは、RKNPU2 C API に基づいて実装されています。理論的には、結果は RKNPU2 C API のインフェレンス結果と一致します。2つの大きな違いがある場合、入力プリプロセッシング、データタイプ、データアレンジ(NCHW、NHWC)の違いがないかご確認ください。

<!-- source: EN PDF p171; unit 1899 -->

差が非常に小さい場合、それは正常な現象であることに注意してください。画像の読み取り、データ型の変換などに異なるライブラリを使用すると、違いが発生する可能性があります。

<!-- source: EN PDF p171; unit 1900 -->

オンボードでの推論は、ボード接続での推論よりも高速です

<!-- source: EN PDF p171; unit 1901 -->

ボード接続によるデータコピーや伝送プロセスの付加的な処理を伴うため、RKNPU2 C API のオンボードの推論として性能は良好ではありません。そのため、NPU の実際の推論性能は、RKNPU2 C API のオンボードの推論の対象となります。

<!-- source: EN PDF p171; unit 1902 -->

より詳細なログを取得する

<!-- source: EN PDF p171; unit 1903 -->

基板接続に従えば、モデルの初期化と推論は開発ボード上で主に完了し、ボード端にログ情報が主に生成されます。

<!-- source: EN PDF p172; unit 1904 -->

特定のボード側のデバッグ情報を取得するには、シリアル ポートを介して開発ボードのオペレーティング システムにアクセスします。次に、以下の2つのコマンドを実行して、ログを取得するための環境変数を設定します。シリアルポートウィンドウは閉じずに、ボードを接続した状態で推論を実行してください。このとき、シリアルポートウィンドウにボード側のエラーメッセージが表示されます。

<!-- source: EN PDF p172; unit 1905 -->

```text
export RKNN_LOG_LEVEL=5

restart_rknn.sh
```

<!-- source: EN PDF p172; unit 1906 -->

バッチ推論のデータレイアウトの説明

<!-- source: EN PDF p172; unit 1907 -->

推論中の rknn.inference の入力データ レイアウトは、1data\_format='NCHW' または data\_format='NHWC' で指定される NCHW または NHWC として構成できます。デフォルトはNHWCです。

<!-- source: EN PDF p172; unit 1908 -->

rknn-toolkit2 では、4D 入力を備えた ONNX モデルは通常、変換中にデフォルトで NCHW 形式になります。ただし、RKNN を使用して推論を実行する場合、デフォルトの入力レイアウトは NHWC であり、ツールキットは内部でデータを NCHW から NHWC に変換します。 data\_format='NCHW' が推論中に明示的に設定されている場合、このデフォルトの変換はスキップされ、入力データが NCHW 形式でそのまま使用されます。具体的な例については、この GitHub 問題「https://github.com/airockchip/rknn-toolkit2/issues/22 0」のディスカッションを参照してください。

<!-- source: EN PDF p172; unit 1909 -->

### 10\.8 モデル評価に関する一般的な問題 {#108-common-issue-about-model-evaluation}

<!-- source: EN PDF p172; unit 1910 -->

クオンタイズの精度が期待したほど良くない

<!-- source: EN PDF p172; unit 1911 -->

この文書の第 7 章を参照してください。

<!-- source: EN PDF p172; unit 1912 -->

現在サポートされている量子化モデルのフレームワーク

<!-- source: EN PDF p172; unit 1913 -->

RKNN-Toolkit2 1.4 以降は、TensorFlow、TensorFlow Lite、および PyTorch の量子化モデルをサポートします。

<!-- source: EN PDF p172; unit 1914 -->

ボード接続での推論中にデバイスへの接続に失敗しました

<!-- source: EN PDF p172; unit 1915 -->

rknn.accuracy\_analysis 中に次のエラーが発生します。

<!-- source: EN PDF p172; unit 1916 -->

```text
  E accuracy_analysis: Connect to Device Failure (-1)

  E accuracy_analysis: Catch exception when init runtime!

  E accuracy_analysis: Traceback (most recent call last):

  E accuracy_analysis: File "rknn/api/rknn_base.py", line 2001, in rknn.api.rknn_base.RKNNBase.init_runtime

  E accuracy_analysis: File "rknn/api/rknn_runtime.py", line 194, in
rknn.api.rknn_runtime.RKNNRuntime.__init__

  E accuracy_analysis: File "rknn/api/rknn_platform.py", line 331, in rknn.api.rknn_platform.start_ntp_or_adb
```

<!-- source: EN PDF p172; unit 1917 -->

または、rknn.inference のときに次のエラーが発生します。

<!-- source: EN PDF p172; unit 1918 -->

```text
  I target set by user is: rk3568

  I Starting ntp or adb, target is RK3568

  I Device [0c6a9900ef4871e1] not found in ntb device list.

  I Start adb…
  I Connect to Device success!

  I NPUTransfer: Starting NPU Transfer Client, Transfer version 2.1.0 (b5861e7@2020-11-23T11:50:36)

  D NPUTransfer: Transfer spec = local:transfer_proxy

  D NPUTransfer: ERROR: socket read fd = 3, n = -1: Connection reset by peer

  D NPUTransfer: Transfer client closed fd = 3

  E RKNNAPI: rknn_init, server connect fail! ret = -9(ERROR_PIPE)!

  E init_runtime: Catch exception when init_runtime!

  E init_runtime: Traceback (most recent call last):

  E init_runtime: File "rknn/api/rknn_base.py", line 2001, in rknn.api.rknn_base.RKNNBase.init_runtime

  E init_runtime: File "rknn/api/rknn_runtime.py", line 361, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

  E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_DEVICE_UNAVAILABLE
```

<!-- source: EN PDF p173; unit 1920 -->

そのため、ボードの最後に rknn\_server が有効になっていない可能性があります。 上記手順に従って、 rknn\_server サービスを、2.2 のセクションで実行してください。 rknn\_init は RKNN\_ERROR\_MODEL\_INVALID を返します。

<!-- source: EN PDF p173; unit 1921 -->

エラーログは次のとおりです。

<!-- source: EN PDF p173; unit 1922 -->

```text
E RKNNAPI: rknn_init, msg_load_ack fail, ack = 1(ACK_FAIL), expect 0(ACK_SUCC)!

D NPUTransfer: Transfer client closed, fd = 4

E init_runtime: Catch exception when init runtime!

E init_runtime: Traceback (most recent call last):

E init_runtime: File "rknn/api/rknn_base.py", line 2011, in rknn.api.rknn_base.RKNNBase.init_runtime

E init_runtime: File "rknn/api/rknn_runtime.py", line 361, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_MODEL_INVALID
```

<!-- source: EN PDF p173; unit 1923 -->

このエラーは通常、次の状況で発生します。

<!-- source: EN PDF p173; unit 1924 -->

rknnモデルを生成する際には、RKNN-Toolkit2とドライバの異なるバージョンが対応する関係性を持っています。 RKNN-Toolkit2 / RKNPU2と最新バージョンにボードのファームウェアをアップグレードすることをお勧めします。

<!-- source: EN PDF p173; unit 1925 -->

target\_platform が正しく設定されていません。たとえば、rknn.config() インターフェイスの target\_platform が設定されていない場合、生成された RKNN モデルは RK3566/RK3568 でのみ実行できます。他のプラットフォーム (RK3588/RK3588S/RV1103/RV1106/RK3562 など) で実行する場合は、rknn.config() インターフェイスを呼び出すときに、対応する target\_platform を設定する必要があります。

<!-- source: EN PDF p174; unit 1926 -->

Docker コンテナでの推論中にこのエラーが発生した場合は、ホスト上の npu\_transfer\_proxy プロセスが終了せず、通信異常が発生した可能性があります。まず Docker コンテナを終了し、ホスト上の npu\_transfer\_proxy プロセスを強制終了してから、コンテナに入って推論スクリプトを実行できます。

<!-- source: EN PDF p174; unit 1927 -->

RKNNモデルに問題があるかもしれません。 この場合、シリアルポートを使用して開発ボードに接続し、環境変数 RKNN\_LOG\_LEVEL=5 を設定した後に再起動\_rknn.sh を実行し、プログラムを実行して詳細なログを記録し、Rockchip NPU チームに返します。 rknn\_init は RKNN\_ERR\_DEVICE\_UNAVAILABLE を返します。

<!-- source: EN PDF p174; unit 1928 -->

エラーログは次のとおりです。

<!-- source: EN PDF p174; unit 1929 -->

```text
E RKNNAPI: rknn_init, msg_ioctl_ack fail, data_len = 104985, except 102961!

D NPUTransfer: Transfer client closed, fd = 3

E init_runtime: Catch exception when init_runtime!

E init_runtime: Traceback (most recent call last):

E init_runtime: File "rknn/api/rknn_base.py", line 1961, in rknn.api.rknn_base.RKNNBase.init_runtime

E init_runtime: File "rknn/api/rknn_runtime.py", line 360, in rknn.api.rknn_runtime.RKNNRuntime.build_graph

E init_runtime: Exception: RKNN init failed. error code: RKNN_ERR_DEVICE_UNAVAILABLE
```

<!-- source: EN PDF p174; unit 1930 -->

以下のように確認してください。

<!-- source: EN PDF p174; unit 1931 -->

RKNN-Toolkit2 / RKNPU2とデバイスのファームウェアが最新バージョンにアップグレードされていることを確認してください。 各コンポーネントバージョンのクエリ方法については、第2.2章を参照してください。

<!-- source: EN PDF p174; unit 1932 -->

さらに、adb devices コマンドまたは rknn.list\_devices() がデバイスを取得できること、および rknn.init\_runtime() のターゲットと device\_id が正しいことを確認してください。

<!-- source: EN PDF p174; unit 1933 -->

ランタイムでの「無効な RKNN モデル バージョン 6」エラー

<!-- source: EN PDF p174; unit 1934 -->

```text
  Loading model …

  E RKNN: [09:13:25.728] 6, 1

  E RKNN: [09:13:25.728] Invalid RKNN model version 6

  E RKNN: [06:28:39.049] rknn_init, load model failed!

  Exception: RKNN init failed. error code: RKNN_ERR_FAIL
```

<!-- source: EN PDF p174; unit 1935 -->

理由:

<!-- source: EN PDF p174; unit 1936 -->

ランタイム バージョンは RKNN モデルと互換性がありません。

<!-- source: EN PDF p174; unit 1937 -->

提案:

<!-- source: EN PDF p174; unit 1938 -->

RKNN-Toolkit2 と Runtime は同じバージョンに更新する必要があります。

<!-- source: EN PDF p174; unit 1939 -->

ランタイムでの「無効な RKNN 形式」エラー

<!-- source: EN PDF p174; unit 1940 -->

ランタイムで次のエラーが発生します。

<!-- source: EN PDF p175; unit 1941 -->

```text
Loading model …

E RKNN: [06:28:39.048] parseRKNN from buffer: Invalid RKNN format!

E RKNN: [06:28:39.049] rknn_init, load model failed!

rknn_init error ret=-1
```

<!-- source: EN PDF p175; unit 1942 -->

理由:

<!-- source: EN PDF p175; unit 1943 -->

1)モデル変換時のターゲット\_プラットフォームの設定が間違っているか、設定されていない可能性があります（設定されていない場合、デフォルトはrk3566です）。

<!-- source: EN PDF p175; unit 1944 -->

2)ランタイムバージョンがRKNN-Toolkit2と互換性がありません。

<!-- source: EN PDF p175; unit 1945 -->

提案します:

<!-- source: EN PDF p175; unit 1946 -->

1)正しいターゲット\_プラットフォームを設定します。

<!-- source: EN PDF p175; unit 1947 -->

2)RKNN-Toolkit2 と Runtime を同じバージョンに更新する必要があります。 rknn.inference は rknn.eval\_perf よりも遅い

<!-- source: EN PDF p175; unit 1948 -->

rknn.inference はボード接続での推論に PC &amp; adb を使用するため、一定のデータ送信オーバーヘッドがあり、これは rknn.eval\_perf の理論上の速度と一致しません。

<!-- source: EN PDF p175; unit 1949 -->

よりリアルなフレームレートでは、ボード上で直接RKNPU2 C APIを試験に使用することをお勧めします。

<!-- source: EN PDF p175; unit 1950 -->

rknn.inference() によってサポートされる複数のバッチ

<!-- source: EN PDF p175; unit 1951 -->

RKNN-Toolkit2 をバージョン 1.4.0 以降にアップグレードする必要があります。また、RKNN モデルを構築するときに入力画像の数を指定する必要があります。詳細な使用方法については、RKNN-Toolkit2 API リファレンス ドキュメントの rknn.build インターフェイスの説明を参照してください。

<!-- source: EN PDF p175; unit 1952 -->

さらに、rknn\_batch\_size が 1 より大きい (たとえば、4 に等しい) 場合、Python の推論コードは次のようになります。

<!-- source: EN PDF p175; unit 1953 -->

```text
outputs = rknn.inference(inputs=[img])
```

<!-- source: EN PDF p175; unit 1954 -->

次のように変更する必要があります:

<!-- source: EN PDF p175; unit 1955 -->

```text
img = np.expand_dims(img, 0)

img = np.concatenate((img, img, img, img), axis=0)

outputs = rknn.inference(inputs=[img])
```

<!-- source: EN PDF p175; unit 1956 -->

完全な例については、examples/functions/multi\_batch/ を参照してください。

<!-- source: EN PDF p175; unit 1957 -->

複数の RKNN モデルを使用して実行する

<!-- source: EN PDF p175; unit 1958 -->

2 つ以上のモデルを実行する場合は、複数の RKNN オブジェクトを作成する必要があります。 1 つの RKNN オブジェクトは、コンテキストに似たモデルに対応します。各モデルは、互いに推論することなく、独自のコンテキストでモデルを初期化し、推論を行い、推論結果を取得します。これらのモデルは、NPU 上でシリアルに推論されます。

<!-- source: EN PDF p175; unit 1959 -->

モデル推論に非常に時間がかかり、得られる結果は間違っています

<!-- source: EN PDF p175; unit 1960 -->

推論が20秒以上かかり、結果が誤った場合、NPUの「NPUハング」バグが通常あります。この問題が発生した場合は、RKNN-Toolkit2 / RKNPU2を最新バージョンに更新してみてください。

<!-- source: EN PDF p175; unit 1961 -->

入力が3次元の場合、ボードの推論結果が正しくない

<!-- source: EN PDF p176; unit 1962 -->

モデルの入力が3次元の場合、シミュレータの推論結果は正しくても、ボード接続の推論結果が間違っている場合。その理由としては、現在の NPU の入力 3 次元サポートが完全ではないことが考えられます。3 次元サポートは今後改善される予定です。

<!-- source: EN PDF p176; unit 1963 -->

提案します:

<!-- source: EN PDF p176; unit 1964 -->

モデルの入力を 4D に変更します。

<!-- source: EN PDF p176; unit 1965 -->

RKNN-Toolkit2 / RKNPU2を最新バージョンにアップデートしてください。 基板の推論結果が間違っており、毎回矛盾する

<!-- source: EN PDF p176; unit 1966 -->

シミュレータの結果は正しいです。結果は毎回一貫しています。しかし、ボードに接続されたことに気づくと、結果は誤って矛盾しています。この問題は、ボード上のNPUカーネルドライバのバグによって引き起こされる可能性があります。この場合、ボード上のNPUカーネルドライバは更新され、最新のRKNN-Toolkit2 / RKNPU2は一緒に更新する必要があります。

<!-- source: EN PDF p176; unit 1967 -->

モデル内に多くの Resize OP がある場合、精度が低下します

<!-- source: EN PDF p176; unit 1968 -->

ONNX モデルに Resize OP が多い場合、RKNN に変換すると精度が低下します。考えられる理由は次のとおりです。

<!-- source: EN PDF p176; unit 1969 -->

1\. 精度の低下は、NPUが現在ハードウェアレベルのリサイズ(将来的にサポートされる)をサポートしていないためであり、RKNN-Toolki2はReszieをConvTransposeに変換します。これにより、精度の損失がほとんど発生しません。

<!-- source: EN PDF p176; unit 1970 -->

2\. 複数のリサイズをシリーズに持っている場合、エラーが多すぎると、より少なくなる精度が低下する可能性があります。

<!-- source: EN PDF p176; unit 1971 -->

提案します:

<!-- source: EN PDF p176; unit 1972 -->

1\. 現在、リサイズの変更など、リサイズの使用を避けて、リサイズをコンブトランスポーズにし、再トレーニングをしてください。

<!-- source: EN PDF p176; unit 1973 -->

2\. パラメータの最適化\_level=2は、rknn.configに追加できます。この時点で、Resize OpはCPUを使用し、精度は低下しませんが、パフォーマンス劣化を引き起こします。

<!-- source: EN PDF p176; unit 1974 -->

推論結果は、do\_quantization = False のとき、すべての「nan」です

<!-- source: EN PDF p176; unit 1975 -->

rknn.build インターフェイスの do\_quantization が True に設定されている場合、推論結果は異常ではありませんが、False に設定されると、推論結果は「nan」になります。 この理由は、d\_quantization=False のとき、RKNN モデルの動作タイプは fp16 ですが、モデルの中間層(convolution など)の出力範囲は fp16 を上回るかもしれません(695562)、fp16 756 などの fp16 756 は 756 です。

<!-- source: EN PDF p176; unit 1976 -->

提案します:

<!-- source: EN PDF p176; unit 1977 -->

トレーニング時には、中間層の出力がfp16の範囲を超えていないことを確認する必要があります(この問題は一般的にBN層を追加することによって解決されます)。

<!-- source: EN PDF p176; unit 1978 -->

QATモデルとRKNNモデルの結果を矛盾させる

<!-- source: EN PDF p176; unit 1979 -->

QAT を使用して、Pytroch フレームワークの下の分類モデルを訓練し、それを RKNN モデルに変換します。 Pytorch と RKNN を使用して、それぞれモデルを注入し、結果が異なることがわかります。 そのため、Pytorch の推論は、RKNN の推論は qnnpack に近いため、engine='qnnpack' を設定しなかったかもしれません。

<!-- source: EN PDF p176; unit 1980 -->

モデルが実行されるときにメモリ使用量を取得する方法

<!-- source: EN PDF p176; unit 1981 -->

rknn.eval\_memory インターフェイスを使うと、出力ログに「total」があり、合計占められたサイズです。

<!-- source: EN PDF p176; unit 1982 -->

perf\_debug が True または False のときの違い

<!-- source: EN PDF p177; unit 1983 -->

perf\_debug=True が各レイヤーの情報を収集するために、デバッグコードが追加され、並列メカニズムが無効化されるため、perf\_debug=False がかかる時間がかかります。

<!-- source: EN PDF p177; unit 1984 -->

perf\_debug=True の主な理由は、モデルにより多くの時間消費層が存在するかどうかを調べ、これに基づいて最適化スキームを設計することです。 ドッカーを再起動した後、初期化環境ステージにインフェレンスが立ち往生しました

<!-- source: EN PDF p177; unit 1985 -->

これは、Dockerが再起動したときにnpu\_transfer\_proxyが異常終了状態になっているため、ボード上のrknn\_serverがホスト接続が切断されていないことを検知できないからです。 今回は、ボードを再起動し、rknn\_serverの接続状態をリセットする必要があります。

<!-- source: EN PDF p177; unit 1986 -->

### 10\.9 C API 利用方法 よくある質問 {#109-c-api-usage-faq}

<!-- source: EN PDF p177; unit 1987 -->

rknn\_outputs\_release() は rknn\_output 配列を解放しますか?

<!-- source: EN PDF p177; unit 1988 -->

rknn\_outputs\_release() は rknn\_outputs\_get() と組み合わせて呼び出されます。 rknn\_output 配列のバッファのみが解放されます。 同様の状況は rknn\_destroy\_mem() で存在します。

<!-- source: EN PDF p177; unit 1989 -->

rknn\_create\_mem は、適切なサイズのメモリを作成するにはどうすればよいですか?

<!-- source: EN PDF p177; unit 1990 -->

入力の場合、一般的な原則は: 量子化された RKNN モデルである場合、 rknn\_create\_mem() は、 rknn\_tensor\_attr の size\_with\_stride をメモリを割り当てるために使用されます。 量子化されたモデルであれば、 rknn\_create\_mem() は n\_bytes\_type \* n\_elems をallocate メモリに使用します。

<!-- source: EN PDF p177; unit 1991 -->

出力には、 rknn\_create\_mem() は n\_bytes\_type \* n\_elems をメモリを割り当てるために使用されます。

<!-- source: EN PDF p177; unit 1992 -->

入力データを記入する方法

<!-- source: EN PDF p177; unit 1993 -->

一般的な API を使用する場合は、4 次元入力では fmt は NHWC です。つまり、データの充填順序は [バッチ、高さ、幅、チャンネル] です。非 4D 入力の場合、 fmt は UNDEFINED で、モデルの元の形状に応じてデータが埋め込まれることを意味します。

<!-- source: EN PDF p177; unit 1994 -->

コピーAPIを4D入力で使用する場合は、fmtはNHWC/NC1HWC2となります。fmt=NC1HWC2のときのデータを満たす方法は、「RKNN Runtime Zero Copy」の章を参照してください。非4D入力の場合、fmtはUNDEFINEDで、モデルの元の形状に応じてデータが満たされることを意味します。

<!-- source: EN PDF p177; unit 1995 -->

pass\_through を使う方法

<!-- source: EN PDF p177; unit 1996 -->

入力データ形式は、rknn\_query() の RKNN\_NATIVE\_INPUT\_ATTR コマンドで取得されます。もし4次元形状の場合: チャネル値 1, 3, 4 の場合、レイアウトは NHWC の使用を要求し、NC1HWC2 を使用するチャンネルの値が他のチャンネル値である場合、それは非4次元形状の場合は、UNDEFINED としてレイアウトを指定することを推奨します。

<!-- source: EN PDF p177; unit 1997 -->

また、pass\_through モードでは、クオントされたモデルは通常、入力テンソルの dtype を INT8 として指定し、非定量化されたモデルは、通常、入力テンソルの dtype を FLOAT16 として指定します。

<!-- source: EN PDF p177; unit 1998 -->

「送信する失敗」エラーに対処する方法は?

<!-- source: EN PDF p177; unit 1999 -->

エラーが、コンボリューションの第一層とゼロコピーインターフェイスが使用される場合、可能な原因は入力テンソルのメモリ配分が不十分です。この場合、テンソル属性のsize\_with\_strideはメモリを割り当てるために使用されます。

<!-- source: EN PDF p177; unit 2000 -->

エラーが中央NPUレイヤーで発生した場合、モデル構成が間違っている可能性があります。 この時点で、エラーログに最新のSDKリンクを見つけることができます。 RKNNモデルを変換する際に、最新のツールチェーンをアップグレードしたり、このレイヤーをCPUに割り当てることをお勧めします。

<!-- source: EN PDF p177; unit 2001 -->

「メットサポートxxx演算子」エラーに対処する方法?

<!-- source: EN PDF p178; unit 2002 -->

ボードの端にデモを実行したときに同様のエラーが発生したとき、ボードの末尾のランタイム(librknnrt.so)は、この演算子をサポートしていないため、通常です。 ユーザーがRKNN関連のツールチェーンを最新バージョンに更新してから、再びモデルを変換し、ボード上のデモを再実行することをお勧めします。

<!-- source: EN PDF p178; unit 2003 -->

同じエラーが最新のツールチェーンでまだ発生している場合は、ユーザーは自分でオペレータの実装を追加する必要があります。 演算子の実装をカスタマイズしたり、Redmineを通じてRKNNチームに報告したりするために、第5.5章を参照することができます。 動的形状モデルがゼロコピープロセスにおける外部に割り当てられたメモリの使用をサポートしているかどうか

<!-- source: EN PDF p178; unit 2004 -->

1.6.0 前のバージョンではサポートしていません。後ほどのバージョンは RKNN\_FLAG\_MEM\_ALLOC\_OUTSIDE フラグを使用してコンテキストを初期化します。

<!-- source: EN PDF p178; unit 2005 -->

実行時間でのカスタムOPのパフォーマンスアクセス

<!-- source: EN PDF p178; unit 2006 -->

これは、RKNN\_LOG\_LEVEL=4以上の設定で実行し、テストc apiデモを実行して、カスタムのopを含む各レイヤーのパフォーマンスを出力します。

<!-- source: EN PDF p178; unit 2007 -->

Note: カスタムのopのパフォーマンス時間は、計算コールバック関数の間に物事を行う必要があります。 例えば、カスタムGPUのopsには、clImportMemoryARM関数のタイムコスト、データレイアウトとデータ型(入力と出力の両方)と最終GPU OpenCLカーネルの実行時間が含まれます。

<!-- source: EN PDF p178; unit 2008 -->

## 11 参照 {#11-reference}

<!-- source: EN PDF p178; unit 2009 -->

RKNN: https://github.com/airockchip/rknn-toolkit2

<!-- source: EN PDF p178; unit 2010 -->

RKNN\_モデル\_Zoo: https://github.com/airockchip/rknn\_model\_zoo

<!-- source: EN PDF p178; unit 2011 -->

RGA: https://github.com/airockchip/librgaの

{% endraw %}
