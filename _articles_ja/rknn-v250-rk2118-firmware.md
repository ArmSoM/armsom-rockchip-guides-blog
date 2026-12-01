---
title: RK2118 NPUのクイックスタート、パート3:RTスレッドとDSPファームウェア
description: RK2118 NPUのクイックスタート、パート3:RTスレッドとDSPファームウェア・RKNN2 V2.5.0
excerpt: RK2118 NPUのクイックスタート、パート3:RTスレッドとDSPファームウェア
translation_key: rknn-v250-rk2118-firmware
slug: rknn-v250-rk2118-firmware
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

**RK2118のクイックスタート・シリーズ・3/5**

[RK2118 NPU クイックスタート, パート 1: ハードウェア, 接続とシリアルコンソール](/ja/articles/rknn-v250-rk2118-hardware/)

[RK2118 NPU クイックスタート, パート 2: ホスト環境とツールキット2 インストール](/ja/articles/rknn-v250-rk2118-host-environment/)

**RK2118 NPUのクイックスタート、パート3:RTスレッドとDSPファームウェア**

[RK2118 NPU クイックスタート, パート 4: モデル変換, USB 入力と推論結果](/ja/articles/rknn-v250-rk2118-model-demo/)

[RK2118 NPU クイックスタート, パート 5: Docker, FAQ と参照](/ja/articles/rknn-v250-rk2118-docker-faq/)

<!-- rk2118-series:end -->

{% raw %}

### 3.3 RK2118 SDKを用意する {#33-prepare-rk2118-sdk}

NPU の例は RK2118 SDK に含まれているため、まず RK2118 SDK ソースコードを用意する必要があります。

#### 3.3.1 リポジトリのダウンロード {#331-repository-download}

- リポジトリツールをダウンロードします。 既にインストールされているリポジトリがインストールされている場合は、この手順をスキップしてください。

```text
git clone ssh://git@www.rockchip.com.cn/repo/rk/tools/repo -b stable
export PATH=/path/to/repo:$PATH
```

- リポジトリのダウンロード

```text
mkdir rt-thread
cd rt-thread
repo init --repo-url ssh://git@www.rockchip.com.cn/repo/rk/tools/repo -u ssh://git@www.rockchip.com.cn/rtos/rt-thread/rk/platform/release/manifests -b master -m rk2118.xml
.repo/repo/repo sync
```

※本プロジェクトでは、アクセス許可が必要です。Rockchipのお申し込みは、ご確認下さい。

#### 3.3.2 コンパイル環境の準備 {#332-compilation-environment-preparation}

rt-thread/Rockchips-docs/manuals/rk2118ディレクトリのRockchip_Developer_Guide_RK2118_CN.pdfを参照して、開発環境を構築してください。

#### 3.3.3 RK2118ファームウェアコンパイル {#333-rk2118-firmware-compilation}

##### 3.3.3.1 RKNPU サポートを有効にする {#3331-enable-rknpu-support}

Rockchip_Developer_Guide_RK2118_CN.pdfの「CPUファームウェアコンパイル」の4章を参照して、ファームウェアをコンパイルし、RKNPUサポートを有効にします。 rt-thread プロジェクトの主要なディレクトリに戻り、次のコマンドを実行します。

```text
cd bsp/rockchip/rk2118
cp board/evb1_v20/defconfig_npu_demo .config
scons --menuconfig
```

下記オプションがオンになっていることを確認してください。

```text
RT-Thread Components --->
  [*] DFS: device virtual file system --->
       [*] Using posix-like functions, open/read/write/close
       [*] Using working directory
       (4) The maximal number of mounted file system
       (4) The maximal number of file system type
       (16) The maximal number of opened files
       [*] Using mount table for file system
       [*] Enable elm-chan fatfs
RT-Thread board config --->
  [*] using DRAM, only available for RK2118B or RK2118G
  [*] Enable hifi4 driver
  HIFI4 Project --->
    [*] HIFI4 Projects
    (X) npu Demo
  rknn dsp communication config --->
    [*] Enable rknn dsp demo communication for rk2118
RT-Thread rockchip RK2118 drivers --->
  Enable RKNPU Driver --->
    [*] Enable RKNPU Driver
    (X) RKNPU Driver in DSP
```

注:

- ボード/evb1_v20/defconfig_npu_demoは既に上記のすべてのオプションが含まれているので、手動設定は一般的に不要な。 scons --menuconfigは一時的な検査や実験にのみ使用されるべきである。

- NPU ドライバーの場所は、DSP の RKNPU ドライバー ( RT_USING_RKNPU_DSP_DRIVER ) を選択します。 このSDKでは、NPUデモはHIFI4 DSP0(コンポーネント/hifi4/samples/rk2118/npu_demo)でRKNNファームウェアを実行し、CPU0はrknn_demo_serverを介してDSPと通信します。 CPU 方向の "RKNPU ドライバー RTT" パスは、このデモと互換性がありません。

- 「npu Demo」を選択した後、RKNN DSP通信コンポーネントが自動的に選択され、DSPメモリレイアウトファイル components/hifi4/samples/rk2118/npu_demo/mem_layout.hが自動的に固定されます。 マニュアルの設定は不要です。

- 各回 build.sh が実行されると、.config は対応する defconfig で上書きされます。 永続的な構成変更のため、直接板/evb1_v20/defconfig_npu_demoを変更して下さい。

- このボードのファームウェアビルドとパッケージコマンドは、./build.shボード/evb1_v20 /パッケージファイルnpu_demo

これは、dsp0、dsp1、およびnpu_demoのためのdsp2ファームウェアのパーティションを含むImage/update.imgを生成します。

##### 3.3.3.2 ファームウェアとパッケージのコンパイル {#3332-compile-firmware-and-package}

```text
cd bsp/rockchip/rk2118
./build.sh board/evb1_v20/package-file npu_demo
```

このコマンドは、ビルドとパッケージのステップを1つの操作で実行します。

1. .config をボード/evb1_v20/defconfig_npu_demo と上書きし、CPU0/CPU1 ファームウェアをビルドします。

2. 呼び出されたmkimage.shは、dsp0.bin、dsp1.bin、およびdsp2.binをコンポーネント/hifi4/rt/dsp_fw/npu_demo/からDSPファームウェアのパーティション(タイプ=0x400)として画像にパッケージ化します。

3. Image/update.img で最終イメージを生成します。

注:

- CPU 側コードのみが変更されている場合は、scons -j32 を実行してファームウェアを再構築し、./mkimage.sh ボード/evb1_v20/package-file npu_demo を実行してイメージをパッケージ化することができます。

- DSPプロジェクトが変更された場合(例えば、コンポーネント/hifi4/samples/rk2118/npu_demo/npu_demo_dsp0)、最初にXtensaプロジェクトを再構築してrtt/dsp_fw/npu_demo/の下でdsp0.binを再生し、パッケージコマンドを実行する必要があります。 それ以外の場合は、画像は古いDSPファームウェアを含まなくなります。

- DSPファームウェアのパーティションパスは、mkimage.sh(npu_demo)への第二引数によって自動的に更新されます。 パッケージファイルを手動で変更しないでください。

##### 3.3.3.3 ファームウェアのフラッシュ {#3333-flashing-firmware}

Rockchip_Developer_Guide_RK2118_CN.pdfのセクション4.1.3.4、「ファームウェアの焼却」を参照してください。 SDK に含まれているアップグレードツールを使用して、update.img をフラッシュすることもできます。

```text
upgrade_tool uf Image/update.img
```

{% endraw %}
