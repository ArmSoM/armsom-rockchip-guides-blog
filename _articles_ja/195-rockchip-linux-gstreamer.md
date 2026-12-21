---
title: RockchipLinux GStreamerユーザーガイド
description: RockchipLinux GStreamer ユーザーガイド — V1.2.1
excerpt: RockchipLinux GStreamerユーザーガイド
translation_key: 195-rockchip-linux-gstreamer
slug: 195-rockchip-linux-gstreamer
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- Sige1
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- Gストリーマー
- MPP
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux GStreamerユーザーガイド

RockchipRK-YH-YF-921、中国語と英語V1.2.1(2024-01-16)に基づいて、技術的な章1〜12を保持します。 中国語はベースラインです。英語の添加と矛盾は下図です。 このArmSoMプラットフォームのリファレンスでは、実際のSoC、ボード、SDK/BSP、カーネル、周辺機器をチェックする必要があります。 コマンドやハードウェアテストは実行されません。 コードブロックは、ソースコマンド、コメント、およびgst-inspect出力を保存します。 デフォルトと範囲は、ソースコードバージョンを記述します。

| ソリューション | GStreamerバージョン |
| --- | --- |
| ビルドルート | 1.22.x |
| Debian 10 (バスター) | 1.14.4 |
| Debian 11 (Bullseye) の動画を再生 | 1.18.5 |
| ヨクト | 1.20.x |

## 1. . Gstreamerの紹介 {#1-introduction-to-gstreamer}

GStreamerはオープンソースのマルチメディアフレームワークです。 現在、すべてのLinux SDKのマルチメディア(IPCを除く)は、主にGStreamerを使用してアプリとコーデックコンポーネントを接続します。 GStreamerプラグインの強力な機能を使用して、GStreamerプラグインはRockchipハードウェアに適応し、アプリが加速のためにハードウェアコーデックを使うことができるようにします。

### 1.1 GStreamerビデオコーデック適応スキーム {#11-gstreamer-video-codec-adaptation-scheme}

下の図のように、ビデオエンコーディングの基本的なプロセスを記述する例としてビデオ再生を、Rockchipプラットフォーム上でデコードし表示します。

![RockchipLinux GStreamerユーザーガイド](/docs/rockchip-linux-gstreamer/assets/en-p005-figure-01.webp)

ビデオファイル(mp4)は、最初にビデオ(h264、h265エンコーディングなど)とデバイザーによるオーディオストリームにデカールされ、ビデオストリームはビデオデコーダー(mppvideodecやmppjpegdecなど)によってデコーダーされます。 オーディオストリームはオーディオデコーダーによってデコードされ、最終的にデコーデッドビデオデータは、ディスプレイプラグイン(xvimagesink、ウェイランズ、ink、ink、等)を介して表示するために送信されます。 等)、音声再生プラグイン(ALASinkなど)を通じて音を再生するために、デコードされたオーディオデータをサウンドカードに送信します。 Rockchipプラットフォームは、デコードプラグインを含むRockchipプラグインを介してビデオエンコーディングとデコードのためのハードウェアアクセラレーションを実行します:mppvideodecとmppjpegdec;エンコーディングプラグイン:mpph264enc、mppvp8enc、mppjpegencなど。 GStreamerは、ビデオデコードステージで最初にRockchipのプラグインを呼び出します。 一般的なプロセスは次のとおりです。mppvideodec などのプラグインは、MPP が提供する API を呼び出すため、MPP は Rockchip プラットフォームの video コーデックミドルウェアで、vpu ドライバー (vpu_service) を呼び出します。 ハードウェアコーデック機能もMPPが提供するテストデモ(mpi_dec_test\mpi_enc_testなど)から直接テストできます。 ディスプレイプラグイン(xvimagesink、waylandsinkなど)を介してデコードされたビデオデータは、ディスプレイ用のディスプレイデバイスに送信されます。 異なるディスプレイプラグインは、異なるディスプレイアーキテクチャAPIを呼び出して、さまざまなディスプレイアーキテクチャと接続します。 例えば、xvimagesink は X11 のディスプレイアーキテクチャに接続するために X11 の API を呼び出すため、Waylandink の API は Wayland のディスプレイアーキテクチャなどに接続します。

関連する特定の表示は、SDKドキュメンテーションRockchip_Developer_Guide_Linux_Graphics_EN.pdf MPPソースコードを参照します。 &lt;SDK&gt;/external/mpp/、MPP関連のドキュメントを参照してください。&lt;SDK&gt;/docs/Linux/Multimedia/Rockchip_Developer_Guide_MPP_EN.pdfテストデモを参照してください。&lt;SDK&gt;/external/mpp/test

## 2. . ソースコードとビルド {#2-source-code-and-build}

### 2.1 ソースコードのパス {#21-path-of-the-source-code}

Buildroot: Gstreamer および関連プラグインのソースコードはネットワークからダウンロードして RK が提供するパッチを適用することができます。 詳細は、&lt;SDK&gt;/buildroot/package/gstreamer1/ をご覧ください。 Debian: Debian のソースコードをダウンロードするための Debian リポジトリで検索し、Debian11 用のバージョン 1.14.4 で提供されるパッチを適用します。 Gstreamer-rockchip: MPPプラグインとrkximagesinkのソースコードは、ディレクトリにあります。&lt;SDK&gt;/external/gstreamer-rockchip、Buildroot、Debianは同じリポジトリを共有します。

### 2.2 ビルド {#22-build}

buildroot:関連するマクロを有効にします(デフォルトで有効になっています)、SDKルートディレクトリに直接ビルドします。 マクロはすべて&lt;SDK&gt;/buildroot/configs/rockchip/*_gst.config でパッケージ化され、ターゲット構成に含めます。 BR2_PACKAGE_GSTREAMER1_18やBR2_PACKAGE_GSTREAMER1_20などのビルドバージョンを選択できるようにサポートしました。

```text
BR2_PACKAGE_MPP=y
BR2_PACKAGE_MPP_ALLOCATOR_DRM=y
BR2_PACKAGE_GSTREAMER1_ROCKCHIP=y
BR2_PACKAGE_LINUX_RGA=y
BR2_PACKAGE_CA_CERTIFICATES=y
BR2_PACKAGE_LIBSOUP_SSL=y
BR2_PACKAGE_GSTREAMER1=y
BR2_PACKAGE_GST1_PLUGINS_BASE=y
BR2_PACKAGE_GST1_PLUGINS_BASE_PLUGIN_ALSA=y
BR2_PACKAGE_GST1_PLUGINS_BASE_PLUGIN_VIDEOCONVERT=y
BR2_PACKAGE_GST1_PLUGINS_BASE_PLUGIN_VIDEOTESTSRC=y
BR2_PACKAGE_GST1_PLUGINS_GOOD=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_AUDIOPARSERS=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_AUTODETECT=y
```

```text
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_DEINTERLACE=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_FLV=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_GDKPIXBUF=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_MATROSKA=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_MPG123=y
BR2_PACKAGE_GST1_PLUGINS_GOOD_PLUGIN_SOUPHTTPSRC=y
BR2_PACKAGE_GST1_PLUGINS_BAD=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_DVBSUBOVERLAY=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_DVDSPU=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_JPEGFORMAT=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_KMS=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_MPEGDEMUX=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_MPEG2ENC=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_VIDEOPARSERS=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_ADPCMDEC=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_ADPCMENC=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_FAAD=y
BR2_PACKAGE_GST1_PLUGINS_UGLY=y
BR2_PACKAGE_GST1_PLUGINS_UGLY_PLUGIN_ASFDEMUX=y
BR2_PACKAGE_GST1_PLUGINS_UGLY_PLUGIN_DVDLPCMDEC=y
BR2_PACKAGE_GST1_PLUGINS_UGLY_PLUGIN_DVDSUB=y
BR2_PACKAGE_GST1_PLUGINS_UGLY_PLUGIN_MPEG2DEC=y
...
```

プラグインの完全なリストは、メニュー設定-&gt;Targetパッケージ-&gt;Audioとビデオアプリケーション-&gt;gstreamer 1.xで見つけることができます。 Debian: ソースコードは、ボード上に置くべきで、ソースコードのルートディレクトリにあるdebianディレクトリが存在することを確認してください。 ソースのルートディレクトリを入力し、実行します。

```text
# 1 Update software sources
apt update
# 2 Install dependent libraries
apt build-dep .
# 3 Optional: start building the deb installation package
dpkg-buildpackage -b -d -uc -us
# After the building is completed, the deb installation package will be generated
in the upper directory, which can be installed by using dpkg -i xxx.deb.
# 3 Optional: build and install
meson build && ninja -C build install
```

一般的に、コンパイルやインストールなどのオプションが統一されていることを確認することができるデブのインストールパッケージを構築する最初の方法を使用することをお勧めします。 Note: コンパイルオプションは、ビデオ- format.h などのヘッダーファイル内のマクロ定義に依存しているため、libgstreamer-plugins-base1.0-devパッケージを最初にインストールして、video-format.h などのヘッダーを最新に確認し、特定の機能がオンになっていることを確認してください。 プラグインが不足している場合は、コンパイルスクリプトとログをチェックし、ターゲットプラグインのすべての依存関係をインストールし、ターゲットプラグインがdebian/*.installに含まれていることを確認してください。

## 3. . 一般的に使用されるコマンド {#3-commonly-used-commands}

パイプラインを素早く構築するためのgst-launch-1.0 Gstreamerランチャーは、以下の例です。

```text
# Generate a video by videotestsrc, and display it through xvimagesink
gst-launch-1.0 videotestsrc ! xvimagesink
```

gst-play-1.0 Gstreamer プレーヤーは、さまざまなストリーミングメディアを再生するために使用される、例は次のとおりです。

```text
  # Play test.mp4 and display it through xvimagesink
  gst-play-1.0 test.mp4 --videosink=xvimagesink
  # Commonly used command options
--flags          # bit0: video, bit1: audio, bit2: subtitle, such as --flags=1
means only video is played
  --videosink    # specify videosink
  --audiosink    # specify audiosink
  --use-playbin3 # use playbin3, otherwise use playbin2
```

gst-inspect-1.0 プラグインのすべてのプラグインや詳細な情報などをリストするためのファインダーです。例えば:

```text
# Without any parameters, list all plugins
gst-inspect-1.0
# List all information about the xvimagesink plugin
gst-inspect-1.0 xvimagesink
```

gst-discoverer-1.0 発見者コマンドは、uriのストリーム形式を分析し、欠落しているプラグインがあれば、例は以下のようになります。

```text
# analyze local file
gst-discoverer-1.0 test.mp4
# analyze rtsp streaming
gst-discoverer-1.0 rtsp://127.0.0.1:8554/
```

ログ機能を有効にする

```text
  #Set environment variables
  export GST_DEBUG=2
  #Or specified before the command, and invalid after the end of the command
  GST_DEBUG=2 gst-play-1.0 ...

  #Specify different log levels for different modules, support wildcards,
fpsdisplaysink is specified as DEBUG (5), xvimage* is specified as FIXME (3),
others are specified as WARNING (2)
  GST_DEBUG=2,fpsdisplaysink:5,xvimage*:3
```

ログレベルは、ERROR(1)、WARNING(2)、FIXME(3)、INFO(4)、DEBUG(5)、LOG(6)、TRACE(7)に分けられます。

## 4. . プラグイン {#4-plugins}

主に、Rockchipが開発したプラグインや一般的に使われているプラグインを紹介します。 プラグインの詳細は公式オンラインドキュメントを参照してください。 Gstreamerのプラグインは、ソース、送信者、シンクの3つの主要なカテゴリに分類されます。 Sourceプラグインは、データのみを生成しますが、ファイル読み込み用のファイルrc、指定された画像を生成するためのvideotestsrcなどのデータを受信しません。 送信者は、データを受信し、データを処理する処理を実行し、その後、いくつかのデミュア、コーデック、ファイルなど、ダウンストリームに送信します。 シンクプラグインはデータのみを受信しますが、ファイルを保存するファイル、イメージをレンダリングするための方法ランズンなどのデータを生成しません。 プラグインは、gst-plugins-base、gst-plugins-bad、gst-plugins-good、gst-plugins- ugly などに分類されます。 一般的に使用されるプラグイン、プラグインプロパティ、および典型的なパイプライン例は以下に説明されています。 プラグインとプラグインの説明の完全なリストは、gst-check-1.0 コマンドで直接表示できます。

### 4.1 gstreamer-rockchipの {#41-gstreamer-rockchip}

ソースコードパスは&lt;SDK&gt;/external/gstreamer-rockchipです。

#### 4.1kmssrcの {#411-kmssrc}

指定したオブジェクトから画像データを取得します。 ソースコードパスは、&lt;SDK&gt;/external/gstreamer-rockchip/gst/kmsrc です。例のパイプライン

```text
# Get and render image
gst-launch-1.0 kmssrc ! waylandsink
# Get and render image with specified framerate
gst-launch-1.0 kmssrc sync-fb=0 ! 'video/x-raw,framerate=10/1' ! fpsdisplaysink
video-sink=fakesink
# Get and encode image
gst-launch-1.0 kmssrc sync-fb=0 ! mpph264enc ! h264parse ! filesink
location=/tmp/out.h264
```

プロパティコネクタ-id

指定したコネクタからイメージデータを取得し、 id を modetest -c でチェックします。

```text
connector-id        : DRM connector ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

crtc-id 指定された crtc からイメージデータを取得し、modetest -p で ID をチェックします。

```text
crtc-id             : DRM crtc ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

encoder-id 指定されたエンコーダから画像データを取得する、modetest -e で ID をチェックします。

```text
encoder-id          : DRM encoder ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

fb-id 指定した fb からイメージデータを取得し、 id を modetest -p でチェックします。

```text
fb-id               : DRM FB ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

平面 ID 指定した平面から画像データを取得する、 id を modetest -p でチェックします。

```text
plane-id            : DRM plane ID (0 = unspecified)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

dma-feature(dma-feature) の口コミを投稿します。

```text
dma-feature         : Enable GST DMA feature
                      flags: readable, writable
                      Boolean. Default: false
```

フレームレート制限

```text
framerate-limit     : Limited framerate
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 120
```

numバッファ

```text
num-buffers         : Number of buffers to output before sending EOS (-1 =
unlimited)
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

同期fb

```text
sync-fb             : Sync with FB flip
                      flags: readable, writable
                      Boolean. Default: true
```

同期 - vblank

```text
sync-vblank         : Sync with vblank
                      flags: readable, writable
                      Boolean. Default: true
```

#### 4.1.2 エムピー・ビデオデカ {#412-mppvideodec}

MPP API をデコードする呼び出し サポートH263、H264、H265、AV1、VP8、VP9、MPEG。 異なるプラットフォームには、さまざまなデコード機能が搭載されており、詳細はデータシートを参照してください。 ソースコードパスは、&lt;SDK&gt;/external/gstreamer-rockchip/gst/rockchipmpp/です。例パイプライン

```text
# mppvideodec has the highest rank, it will be automatically selected.
gst-play-1.0 test.mp4
# or create the pipeline menually
gst-launch-1.0 filesrc location=test.mp4 ! parsebin ! mppvideodec ! waylandsink
```

プロパティアームafbc ARM AFBC を使用して、より良いパフォーマンスを得るように試みますが、すべてのシンクのために動作しません。

```text
arm-afbc            : Prefer ARM AFBC compressed format
                      flags: readable, writable
                      Boolean. Default: false
```

作物長方形

```text
crop-rectangle      : The crop rectangle ('<x, y, width, height>')
                      flags: writable
                      Default: "<  >"
                      GstValueArray of GValues of type "gint" Write only
```

dma-feature(dma-feature) の口コミを投稿します。

```text
dma-feature         : Enable GST DMA feature
                      flags: readable, writable
                      Boolean. Default: false
```

速いモード

```text
fast-mode           : Enable MPP fast decode mode
                      flags: readable, writable
                      Boolean. Default: true
```

無視エラー

```text
ignore-error        : Ignore MPP decode errors
                      flags: readable, writable
                      Boolean. Default: true
```

フォーマット RGAによる変換。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
format              : Prefered output format
                      flags: readable, writable
                      Enum "GstMppVideoDecFormat" Default: 0, "auto"
                         (0): auto             - Auto
                         (23): NV12             - NV12
                         (24): NV21             - NV21
                         (2): I420             - I420
                         (3): YV12             - YV12
                         (51): NV16             - NV16
                         (60): NV61             - NV61
                         (30): BGR16            - BGR565
                         (15): RGB              - RGB
                         (16): BGR              - BGR
                         (11): RGBA             - RGBA8888
                         (12): BGRA             - BGRA8888
                         (7): RGBx             - RGBX8888
                         (8): BGRx             - BGRX8888
```

RGAによる幅のスケール。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
width               : Width (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

RGAによる高さスケール。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
height              : Height (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

RGAによる回転回転。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
rotation            : Rotation
                      flags: readable, writable
                      Enum "GstMppDecRotation" Default: 0, "0"
                         (0): 0                - Rotate 0
                         (90): 90               - Rotate 90
                         (180): 180              - Rotate 180
                         (270): 270              - Rotate 270
```

#### 4.1.3mppjpegdec(エムピーピーピー) {#413-mppjpegdec}

MPP API を呼び出して、jpeg をデコードします。 異なるプラットフォームには、さまざまなデコード機能が搭載されており、詳細はデータシートを参照してください。 ソースコードパスは、&lt;SDK&gt;/external/gstreamer-rockchip/gst/rockchipmpp/です。例パイプライン

```text
gst-launch-1.0 filesrc location=nv12.jpg ! parsebin ! mppjpegdec ! filesink
location=nv12.yuv
```

プロパティ 作物長方形

```text
crop-rectangle      : The crop rectangle ('<x, y, width, height>')
                      flags: writable
                      Default: "<  >"
                      GstValueArray of GValues of type "gint" Write only
```

dma-feature(dma-feature) の口コミを投稿します。

```text
dma-feature         : Enable GST DMA feature
                      flags: readable, writable
                      Boolean. Default: false
```

速いモード

```text
fast-mode           : Enable MPP fast decode mode
                      flags: readable, writable
                      Boolean. Default: true
```

無視エラー

```text
ignore-error        : Ignore MPP decode errors
                      flags: readable, writable
                      Boolean. Default: true
```

フォーマット RGAによる変換。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
format              : Prefered output format
                      flags: readable, writable
                      Enum "GstMppVideoDecFormat" Default: 0, "auto"
                         (0): auto             - Auto
                         (23): NV12             - NV12
                         (24): NV21             - NV21
                         (2): I420             - I420
                         (3): YV12             - YV12
                         (51): NV16             - NV16
                         (60): NV61             - NV61
                         (30): BGR16            - BGR565
                         (15): RGB              - RGB
                         (16): BGR              - BGR
                         (11): RGBA             - RGBA8888
                         (12): BGRA             - BGRA8888
                         (7): RGBx             - RGBX8888
                         (8): BGRx             - BGRX8888
```

RGAによる幅のスケール。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
width               : Width (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

RGAによる高さスケール。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
height              : Height (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

RGAによる回転回転。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
rotation            : Rotation
                      flags: readable, writable
                      Enum "GstMppDecRotation" Default: 0, "0"
                         (0): 0                - Rotate 0
                         (90): 90               - Rotate 90
                         (180): 180              - Rotate 180
                         (270): 270              - Rotate 270
```

#### 4.1.4 mpph264enc/mpph265enc/mppvp8enc {#414-mpph264encmpph265encmppvp8enc}

MPP API をエンコードする呼び出し サポートH264、H265、VP8。 異なるプラットフォームには、さまざまなデコード機能が搭載されており、詳細はデータシートを参照してください。 ソースコードパスは、&lt;SDK&gt;/external/gstreamer-rockchip/gst/rockchipmpp/です。例パイプライン

```text
# Encode 10s long 640x320@NV12 raw to H264 and package to MP4 file.
gst-launch-1.0 videotestsrc num-buffers=600 ! video/x-
raw,format=NV12,width=640,height=320,framerate=60/1 ! mpph264enc ! h264parse !
qtmux ! filesink location=h264.mp4
# Encode 10s long 640x320@NV12 raw to H265 and package to MP4 file.
gst-launch-1.0 videotestsrc num-buffers=600 ! video/x-
raw,format=NV12,width=640,height=320,framerate=60/1 ! mpph265enc ! h265parse !
qtmux ! filesink location=h265.mp4
# Encode 10s long 640x320@NV12 raw to VP8 and package to MP4 file.
gst-launch-1.0 videotestsrc num-buffers=600 ! video/x-
raw,format=NV12,width=640,height=320,framerate=60/1 ! mppvp8enc ! qtmux !
filesink location=vp8.mp4
```

プロパティアームafbc

```text
arm-afbc            : Input is ARM AFBC compressed format
                      flags: readable, writable
                      Boolean. Default: false
```

bps

```text
bps                 : Target BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

ビープスマックス

```text
bps-max             : Max BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

フィードバック

```text
bps-min             : Min BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

ゴップ

```text
gop                 : Group of pictures starting with I frame (-1 = FPS, 1 = all
I frames)
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

qp-initの

```text
qp-init             : Initial QP (lower value means higher quality)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 26
```

qp-maxの

```text
qp-max              : Max QP (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 0
```

qp-max-iの

```text
qp-max-i            : Max Intra QP (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 0
```

qp-min の

```text
qp-min              : Min QP (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 0
```

qp-min-iの特長

```text
qp-min-i            : Min Intra QP (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 51 Default: 0
```

rcモード

```text
rc-mode             : RC mode
                      flags: readable, writable
                      Enum "GstMppEncRcMode" Default: 1, "cbr"
                         (0): vbr              - Variable bitrate
                         (1): cbr              - Constant bitrate
                         (2): fixqp            - Fixed QP
```

幅

RGAによるスケール 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
width               : Width (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

RGAによる高さスケール。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
height              : Height (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

RGAによる回転回転。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
rotation            : Rotation
                      flags: readable, writable
                      Enum "GstMppEncRotation" Default: 0, "0"
                         (0): 0                - Rotate 0
                         (90): 90               - Rotate 90
                         (180): 180              - Rotate 180
                         (270): 270              - Rotate 270
```

#### 4.1.5mppjpegenc(エムピーピーピーピーピーピーピーピーピーピー) {#415-mppjpegenc}

MPP API を呼び出して、jpeg をエンコードします。 異なるプラットフォームには、さまざまなデコード機能が搭載されており、詳細はデータシートを参照してください。 ソースコードパスは、&lt;SDK&gt;/external/gstreamer-rockchip/gst/rockchipmpp/です。例パイプライン

```text
# Encode 640x320@NV12 raw to jpeg file.
gst-launch-1.0 videotestsrc num-buffers=1 ! video/x-
raw,format=NV12,width=640,height=320,framerate=60/1 ! mppjpegenc ! filesink
location=nv12.jpg
```

プロパティアームafbc

```text
arm-afbc            : Input is ARM AFBC compressed format
                      flags: readable, writable
                      Boolean. Default: false
```

bps

```text
bps                 : Target BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

ビープスマックス

```text
bps-max             : Max BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

フィードバック

```text
bps-min             : Min BPS (0 = auto calculate)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

qファクター

```text
q-factor            : Quality Factor
                      flags: readable, writable
                      Unsigned Integer. Range: 1 - 99 Default: 80
```

qf-maxの

```text
qf-max              : Max Quality Factor
                      flags: readable, writable
                      Unsigned Integer. Range: 1 - 99 Default: 99
```

qf-min の

```text
qf-min              : Min Quality Factor
                      flags: readable, writable
                      Unsigned Integer. Range: 1 - 99 Default: 1
```

rcモード

```text
rc-mode             : RC mode
                      flags: readable, writable
                      Enum "GstMppEncRcMode" Default: 1, "cbr"
                         (0): vbr              - Variable bitrate
                         (1): cbr              - Constant bitrate
                         (2): fixqp            - Fixed QP
```

RGAによる幅のスケール。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
width               : Width (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

RGAによる高さスケール。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
height              : Height (0 = original)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 2147483647 Default: 0
```

RGAによる回転回転。 設定で BR2_PREFER_ROCKCHIP_RGA を有効にし、環境変数の GST_MPP_NO_RGA をアンセットします。

```text
rotation            : Rotation
                      flags: readable, writable
                      Enum "GstMppEncRotation" Default: 0, "0"
                         (0): 0                - Rotate 0
                         (90): 90               - Rotate 90
                         (180): 180              - Rotate 180
                         (270): 270              - Rotate 270
```

#### 4.1.6 rkximagesink(キルクス) {#416-rkximagesink}

X API を呼び出して、DRM API でウィンドウを描画し、画像をレンダリングします。 ゼロコピーレンダリングに使用され、VOPのハードウェア層を占めます。 ソースコードパスは、&lt;SDK&gt;/external/gstreamer-rockchip/gst/rkximage/です。例パイプライン

```text
gst-launch-1.0 videotestsrc ! rkximagesink
```

プロパティーコネクタ ID 指定されたコネクタに画像データをレンダリングし、 id をモデテスト - c でチェックします。

```text
connector-id        : DRM connector id
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

平面 ID 指定された平面に画像データをレンダリングし、 id を modetest -p でチェックします。

```text
plane-id            : DRM plane id
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

同期する

```text
sync                : Sync on the clock
                      flags: readable, writable
                      Boolean. Default: true
```

### 4.2コア要素 {#42-core-elements}

#### 4.2.1 偽物シンク {#421-fakesink}

データのための黒い穴。 パイプライン例

```text
gst-launch-1.0 filesrc location=/tmp/test ! fakesink
gst-play-1.0 /oem/SampleVideo_1280x720_5mb.mp4 --audiosink=fakesink
```

#### 4.2.2 データシート {#422-filesrc}

ファイル例パイプラインの任意のポイントから読みます

```text
gst-launch-1.0 filesrc location=/tmp/test ! filesink location=/tmp/test2
gst-launch-1.0 filesrc location=nv12_640x320.yuv blocksize=307200 ! video/x-
raw,format=NV12,width=640,height=320 ! mpph264enc ! filesink location=out.h264
```

プロパティブロックサイズ

```text
blocksize           : Size in bytes to read per buffer (-1 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 4294967295 Default: 4096
```

所在地:東京都

```text
location            : Location of the file to read
                      flags: readable, writable, changeable only in NULL or READY
state
                      String. Default: null
```

numバッファ

```text
num-buffers         : Number of buffers to output before sending EOS (-1 =
unlimited)
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

#### 4.2.3 ファイル形式 {#423-filesink}

ストリームをファイルに書き込む。 パイプライン例

```text
gst-launch-1.0 filesrc location=/tmp/test ! filesink location=/tmp/test2
```

プロパティブロックサイズ

```text
blocksize           : Size in bytes to pull per buffer (0 = default)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 4294967295 Default: 4096
```

所在地:東京都

```text
location            : Location of the file to write
                      flags: readable, writable
                      String. Default: null
```

### 4.3 gst1-プラグインベース {#43-gst1-plugins-base}

#### 4.3.1 の apprc {#431-appsrc}

アプリケーションがパイプラインにバッファをフィードできるように、コーディング例は、gst-plugins-ベース-&lt;version&gt;/tests/examples/app/を参照します。

#### 4.3.2 の appink {#432-appsink}

アプリケーションの生バッファへのアクセスを許可します。, コーディング例は、gst-plugins-ベース-&lt;version&gt;/tests/examples/app/を参照してください。.

#### 4.3.3 解読式デコーデビン/デコーデカン3 {#433-decodebindecodebin3}

生媒体へのオートプラグおよびデコード。 パイプライン例

```text
gst-launch-1.0 filesrc location=/oem/SampleVideo_1280x720_5mb.mp4 ! decodebin !
waylandsink
gst-launch-1.0 filesrc location=/oem/SampleVideo_1280x720_5mb.mp4 ! decodebin
name=d d. ! waylandsink d. ! pulsesink
```

#### 4.3.4 プレイビン/playbin3 {#434-playbinplaybin3}

尿からメディアを自動プラグアンドプレイ。 パイプライン例

```text
gst-launch-1.0 playbin uri=file:///oem/SampleVideo_1280x720_5mb.mp4
# select sinks menually, enable video and audio
gst-launch-1.0 playbin uri=file:///oem/SampleVideo_1280x720_5mb.mp4
videosink=waylandsink audiosink=pulsesink flags=3
```

プロパティ オーディオシンク

```text
audio-sink          : the audio output element to use (NULL = default sink)
                      flags: readable, writable
                      Object of type &quot;GstElement&quot;
```

フラグ

```text
flags               : Flags to control behaviour
                      flags: readable, writable
                      Flags "GstPlayFlags" Default: 0x00000617, "soft-
colorbalance+deinterlace+soft-volume+text+audio+video"
                         (0x00000001): video            - Render the video stream
                         (0x00000002): audio            - Render the audio stream
                         (0x00000004): text             - Render subtitles
                         (0x00000008): vis              - Render visualisation
when no video is present
                         (0x00000010): soft-volume      - Use software volume
                         (0x00000020): native-audio     - Only use native audio
formats
                         (0x00000040): native-video     - Only use native video
formats
                         (0x00000080): download         - Attempt progressive
download buffering
                         (0x00000100): buffering        - Buffer demuxed/parsed
data
                         (0x00000200): deinterlace      - Deinterlace video if
necessary
                         (0x00000400): soft-colorbalance - Use software color
balance
                         (0x00000800): force-filters    - Force audio/video
filter(s) to be applied
                         (0x00001000): force-sw-decoders - Force only software-
based decoders (no effect for playbin3)
```

ビデオシンク

```text
video-sink          : the video output element to use (NULL = default sink)
                      flags: readable, writable
                      Object of type "GstElement"
```

#### 4.3.5 uridecodebin/uridecodebin3 {#435-uridecodebinuridecodebin3}

URIを原材料に自動でデコードし、 パイプライン例

```text
gst-launch-1.0 uridecodebin uri=file:///oem/SampleVideo_1280x720_5mb.mp4 !
waylandsink
gst-launch-1.0 uridecodebin uri=file:///oem/SampleVideo_1280x720_5mb.mp4 name=d
d. ! waylandsink d. ! pulsesink
```

プロパティ uri

```text
uri                 : URI to decode
                      flags: readable, writable
                      String. Default: null
```

#### 4.3.6 ビデオコンバーター {#436-videoconvert}

1つのカラースペースから別のカラースペースにビデオを変換します。 RGA 2Dの加速を支えて下さい。 異なるプラットフォームの RGA には、さまざまな機能があります。詳細はデータシートを参照してください。 メニュー設定でBR2_PREFER_ROCKCHIP_RGAをエンバレし、GST_VIDEO_CONVERT_USE_RGA=1をエクスポートします。 パイプライン例

```text
# uncomment these two variables in /etc/profile.d/gst.sh, or export manually
export GST_VIDEO_CONVERT_USE_RGA=1
export GST_VIDEO_FLIP_USE_RGA=1
gst-launch-1.0 videotestsrc ! video/x-raw,format=NV12 ! videoconvert ! video/x-
raw,format=BGRA ! waylandsink
```

#### 4.3.7 ビデオスケール {#437-videoscale}

映像のサイズ変更 RGA 2Dの加速を支えて下さい。 異なるプラットフォームの RGA には、さまざまな機能があります。詳細はデータシートを参照してください。 メニュー設定でBR2_PREFER_ROCKCHIP_RGAをエンバレし、GST_VIDEO_CONVERT_USE_RGA=1をエクスポートします。 パイプライン例

```text
# uncomment these two variables in /etc/profile.d/gst.sh, or export manually
export GST_VIDEO_CONVERT_USE_RGA=1
export GST_VIDEO_FLIP_USE_RGA=1
gst-launch-1.0 videotestsrc ! video/x-raw,width=640,height=320 ! videoscale !
video/x-raw,width=1280,height=720 ! waylandsink
```

#### 4.3.8 映像テスト {#438-videotestsrc}

テストビデオストリームを作成します。 パイプライン例

```text
  # create a default stream
  gst-launch-1.0 videotestsrc ! xvimagesink
  # create a 1920x1080@NV12 stream
  gst-launch-1.0 videotestsrc ! "video/x-raw,width=1920,height=1080,format=
(string)NV12" ! xvimagesink
```

#### 4.3.9 xvimagesink の使い方 {#439-xvimagesink}

Xv ベースのビデオシンク。 パイプライン例

```text
gst-launch-1.0 videotestsrc ! xvimagesink
```

### 4.4 gst1-プラグイン-良い {#44-gst1-plugins-good}

#### 4.4.1 v4l2src {#441-v4l2src}

Video4Linux2 デバイスからフレームを読みます。 パイプライン例

```text
gst-launch-1.0 v4l2src ! video/x-raw,width=1920,height=1080,format=NV12 !
waylandsink
```

プロパティデバイス

```text
device              : Device location
                      flags: readable, writable
                      String. Default: "/dev/video-camera0"
```

最小バッファ

```text
min-buffers         : Override the driver's min buffers (0 means auto)
                      flags: readable, writable
                      Unsigned Integer. Range: 0 - 64 Default: 0
```

numバッファ

```text
num-buffers         : Number of buffers to output before sending EOS (-1 =
unlimited)
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

#### 4.4.2 rtspsrcの特長 {#442-rtspsrc}

RTSP(RFC 2326)を介してネットワーク上のデータを受信します。 パイプライン例

```text
gst-launch-1.0 rtspsrc location=rtsp://192.168.1.105:8554/ ! rtph264depay !
h264parse ! mppvideodec ! waylandsink
```

プロパティの場所

```text
location            : Location of the RTSP url to read
                      flags: readable, writable
                      String. Default: null
```

#### 4.4.3 ビデオフリップ {#443-videoflip}

フリップと動画を回転させます。 RGA 2Dの加速を支えて下さい。 異なるプラットフォームの RGA には、さまざまな機能があります。詳細はデータシートを参照してください。 メニュー設定でBR2_PREFER_ROCKCHIP_RGAをエンバレし、GST_VIDEO_FLIP_USE_RGA=1をエクスポートします。 パイプライン例

```text
# uncomment these two variables in /etc/profile.d/gst.sh, or export manually
export GST_VIDEO_CONVERT_USE_RGA=1
export GST_VIDEO_FLIP_USE_RGA=1
gst-launch-1.0 videotestsrc ! videoflip video-direction=90r ! waylandsink
```

プロパティビデオ方向

```text
video-direction     : Video direction: rotation and flipping
                      flags: readable, writable, controllable, changeable in
NULL, READY, PAUSED or PLAYING state
                      Enum "GstVideoOrientationMethod" Default: 0, "identity"
                         (0): identity         - GST_VIDEO_ORIENTATION_IDENTITY
                         (1): 90r              - GST_VIDEO_ORIENTATION_90R
                         (2): 180              - GST_VIDEO_ORIENTATION_180
                         (3): 90l              - GST_VIDEO_ORIENTATION_90L
                         (4): horiz            - GST_VIDEO_ORIENTATION_HORIZ
                         (5): vert             - GST_VIDEO_ORIENTATION_VERT
                         (6): ul-lr            - GST_VIDEO_ORIENTATION_UL_LR
                         (7): ur-ll            - GST_VIDEO_ORIENTATION_UR_LL
                         (8): auto             - GST_VIDEO_ORIENTATION_AUTO
                         (9): custom           - GST_VIDEO_ORIENTATION_CUSTOM
```

### 4.5 gst1-プラグイン-バッド {#45-gst1-plugins-bad}

#### 4.8kmssinkの特長 {#451-kmssink}

Linuxカーネルモード設定APIを使用してビデオシンク。 パイプライン例

```text
gst-launch-1.0 videotestsrc ! kmssink
```

プロパティコネクタ-id

```text
connector-id        : DRM connector id
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

フルスクリーン

```text
fullscreen          : Force showing fullscreen
                      flags: readable, writable
                      Boolean. Default: false
```

hdr 対応

```text
hdr-enable          : Enable HDR
                      flags: readable, writable
                      Boolean. Default: true
```

平面ID

```text
plane-id            : DRM plane id
                      flags: readable, writable
                      Integer. Range: -1 - 2147483647 Default: -1
```

レンダリング長方形

```text
render-rectangle    : The render rectangle ('<x, y, width, height>')
                      flags: writable
                      Default: "<  >"
                      GstValueArray of GValues of type "gint" Write only
```

同期する

```text
sync                : Sync on the clock
                      flags: readable, writable
                      Boolean. Default: true
```

同期モード

```text
sync-mode           : Prefered frame syncing mode
                      flags: readable, writable
                      Enum "GstKMSSyncMode" Default: 0, "auto"
                         (0): auto             - Sync with page flip or vblank
event
                         (1): flip             - Sync with page flip event
                         (2): vblank           - Sync with vblank event
                         (3): none             - Ignore syncing
```

#### 4.5.2 ウェイランドシンク {#452-waylandsink}

ウェイランド表面への出力。 パイプライン例

```text
gst-launch-1.0 videotestsrc ! waylandsink
```

プロパティフルスクリーン

```text
fullscreen          : Whether the surface should be made fullscreen
                      flags: readable, writable
                      Boolean. Default: false
```

レイヤー

```text
layer               : Wayland window layer
                      flags: readable, writable
                      Enum "GstWlWindowLayer" Default: 1, "normal"
                         (0): top              - Top
                         (1): normal           - Normal
                         (2): bottom           - Bottom
```

レンダリング長方形

```text
render-rectangle    : The render rectangle ('<x, y, width, height>')
                      flags: writable
                      Default: "<  >"
                      GstValueArray of GValues of type "gint" Write only
```

回転方法

```text
rotate-method       : rotate method
                      flags: readable, writable
                      Enum "GstVideoOrientationMethod" Default: 0, "identity"
                         (0): identity         - GST_VIDEO_ORIENTATION_IDENTITY
                         (1): 90r              - GST_VIDEO_ORIENTATION_90R
                         (2): 180              - GST_VIDEO_ORIENTATION_180
                         (3): 90l              - GST_VIDEO_ORIENTATION_90L
                         (4): horiz            - GST_VIDEO_ORIENTATION_HORIZ
                         (5): vert             - GST_VIDEO_ORIENTATION_VERT
                         (6): ul-lr            - GST_VIDEO_ORIENTATION_UL_LR
                         (7): ur-ll            - GST_VIDEO_ORIENTATION_UR_LL
                         (8): auto             - GST_VIDEO_ORIENTATION_AUTO
                         (9): custom           - GST_VIDEO_ORIENTATION_CUSTOM
```

同期する

```text
sync                : Sync on the clock
                      flags: readable, writable
                      Boolean. Default: true
```

#### 4.5.3 fpsディスプレイシンク {#453-fpsdisplaysink}

stdout のオーバーレイやテキストとして、ビデオの現在のフレームレートとドロップレートを表示します。 パイプライン例

```text
  # debug level TRACE(7) for avg-rate per second, debug level DEBUG(5) for
min/max rate.
  GST_DEBUG=fpsdisplaysink:7 gst-play-1.0 --flags=3 --videosink="fpsdisplaysink
video-sink=xvimagesink signal-fps-measurements=true text-overlay=false
sync=false"
```

プロパティ信号-fps測定

```text
signal-fps-measurements: If the fps-measurements signal should be emitted.
                      flags: readable, writable
                      Boolean. Default: false
```

同期する

```text
sync                : Sync on the clock (if the internally used sink doesn't have
this property it will be ignored
                      flags: readable, writable
                      Boolean. Default: true
```

テキストオーバーレイ

```text
text-overlay        : Whether to use text-overlay
                      flags: readable, writable
                      Boolean. Default: true
```

ビデオシンク

```text
video-sink          : Video sink to use (Must only be called on NULL state)
                      flags: readable, writable
                      Object of type "GstElement"
```

## 5. .. Rockchip MPPプラグイン {#5-rockchip-mpp-plugins}

デコード/エンコードプラグインはMPPをベースにしています。デコードプラグインのベースクラスはGstVideoDecoderクラスで、エンコードプラグインのベースクラスはGstVideoEncoderクラスです。 ソースコードのパスは、&lt;SDK&gt;/external/gstreamer-rockchip/gst/rockchipmppです。 デコダーのサポートのフォーマットはJPEG、MPEG、VP8、VP9、H264、H265 1です。 エンコーダのサポートのフォーマットはJPEG、H264、H265、VP8です。

### 5.1 グラムppdec {#51-gstmppdec}

ソースコードのパスは、gstreamer-rockchip/gst/rockchipmppで、mppvideodec、mppjpegdec など、説明のmppvideodecを以下に取ります。

```text
gstreamer-rockchip/gst/rockchipmpp/
├── gstmppdec.c
├── gstmppdec.h
├── gstmppjpegdec.c
├── gstmppjpegdec.h
├── gstmppvideodec.c
├── gstmppvideodec.h
……
```

#### 5.1.1 主な機能の説明 {#511-description-of-major-functions}

gst_mpp_dec_start:MPPおよびアオケーターを作成します。 gst_mpp_dec_set_format:MPPを、組み立てるコーデックのタイプおよびフォーマット、速いモードのような特性、無視の間違いを構成して下さい。

gst_mpp_dec_handle_frame : MPPからmppパケットをMPPから取得 get_mpp_packet 、MPPに送って下さい send_mpp_packet データを全て入力した後 gst_mpp_dec_loop : 解読フレームを作製 poll_mpp_frame , 次のプラグインにプッシュ. gst_mpp_dec_rga_convert : お客様がフォーマット変換、回転、スケール、クロップなどの操作を行う必要がある場合は、RGA 2 ですべての操作が完了した後に次のプラグインにプッシュします。

#### 5.1.2 主な特性の説明 {#512-description-of-major-properties}

回転の角度、0°、90°、180°、270°は利用できます。幅:ゼロはスケーリングしません。高さ:ゼロはスケーリングしません。クロップ長方形:&lt;x、y、w、h&gt;によって作物の範囲を指定しました。つまり&lt;x、y&gt;、次のプラグインにw*hイメージを刻む。 スケールリングは、クロップよりも優先度が高いので、クロップパラメータは、クロップ長方形=「&lt;1920、0、1920、1080&gt;」幅= 3840高さ= 1080 を指定すると、処理ロジックの図で示されているように、スケール幅と高さに基づいて計算する必要があります。

![RockchipLinux GStreamerユーザーガイド](/docs/rockchip-linux-gstreamer/assets/en-p030-figure-01.webp)

arm-afbc: ARM フレームバッファ圧縮, デフォルトで無効に, RK3399などのいくつかのプラットフォームは、AFBCをサポートしていません. DDR帯域幅占有を削減でき、一部のチップのデコード効率が大幅に向上します。フォーマット: 出力形式。 0-"auto でなければ、フォーマットは変換されます。高速モード: MPP の高速モードを有効にします。 例えば、RK3588プラットフォームではデコード処理の部分を並列化してデコード効率を改善することができます。 デフォルトでエンバル。無視エラー:MPPデコーダーのエラーを無視し、デコードされたフレームを出力します。 デフォルトで有効化。

### 5.2 グラムペン {#52-gstmppenc}

ソースコードのパスは、gstreamer-rockchip/gst/rockchipmppで、mpph264enc、mppvp8enc、mppjpegencなどを含む。 以下は、mpph264enc を記述例として取ります。

```text
gstreamer-rockchip/gst/rockchipmpp/
├── gstmppenc.c
├── gstmppenc.h
├── gstmppjpegenc.c
├── gstmppjpegenc.h
├── gstmpph264enc.c
├── gstmpph264enc.h
……
```

#### 5.2.1 主な機能の説明 {#521-description-of-major-functions}

gst_mpp_enc_start:MPP、設定コーデックタイプとフォーマットを作成します。 gst_mpp_enc_apply_properties:gop、bpsなどのプロパティを設定します。 gst_mpp_enc_handle_frame: 最後のプラグインからバッファを取得し、保存します。 gst_mpp_rga_convert: 回転などの操作が必要となる場合は、バッファを格納する前にRGA 3で完了します。 gst_mpp_enc_loop: キューの中で最も古いフレームを取得, encode_put_frameでMPPに送信, そして、encode_get_packetによってパケットを取り戻す, その後、次のプラグインにパケットをプッシュ.

#### 5.2.2 主な特性の説明 {#522-description-of-major-properties}

幅: ゼロスケーリングなし。高さ:ゼロスケーリングなし。 rcモード:ビットレート制御モード、VBR、CBRおよび固定QPをサポートしています。 bps:ターゲットビットレート、固定QPモードで無視されます。 bps-max:マックスビットレート、固定QPモードで無視されます。 bps-min:ミニビットレート、固定QPモードで無視されます。 ゴップ:グループオブピクチャ、2つのIフレームの間隔。 0 は、フレームが 1 つだけあることを示します。他のフレームは P フレーム、1 はすべての I フレームを意味します。 2 は、シーケンスが I P I P I P I P であることを意味します。 デフォルトでは、Gopはフレームレートと等しい。レベル:SPSのlevel_idcパラメータをインケートします。プロファイル:SPSのprofile_idcパラメータをインケートします。回転角度:回転、0°、90°、180°、270°は無効です。

## 6. .. 環境変数 {#6-environment-variables}

一般的な環境変数は /etc/profile.d/gst.sh にソートされます。 詳細な手順については、スクリプト内のコメントを直接表示できます。

```text
# Convert to NV12(using RGA) when output format is NV12_10.
export GST_MPP_DEC_DISABLE_NV12_10=1
# Convert to NV12(using RGA) when output format is NV16_10.
export GST_MPP_DEC_DISABLE_NV16_10=1
# Convert to NV12(using RGA) when output format is not NV12.
export GST_MPP_VIDEODEC_DEFAULT_FORMAT=NV12
# Try to use ARM AFBC to get better performance, but not work for all sinks.
export GST_MPP_VIDEODEC_DEFAULT_ARM_AFBC=1
# Preferred formats for V4L2
export GST_V4L2_PREFERRED_FOURCC=NV12:YU12:NV16:YUY2
# Preferred formats for videoconvert
export GST_VIDEO_CONVERT_PREFERRED_FORMAT=NV12:NV16:I420:YUY2
# Max resolution for v4l2src
export GST_V4L2SRC_MAX_RESOLUTION=3840x2160
# Min buffers for V4L2 plugins
export GST_V4L2_MIN_BUFS=64
# Try RGA 2D accel in videoconvert, videoscale and videoflip.
# NOTE: Might not success, and might behave different from the official plugin.
export GST_VIDEO_CONVERT_USE_RGA=1
export GST_VIDEO_FLIP_USE_RGA=1
...
```

## 7. . コマンド例 {#7-command-examples}

### 7.1 ビデオ プレイバック {#71-video-playback}

```text
gst-play-1.0 --flags=3 --videosink="fpsdisplaysink video-sink=xvimagesink signal-
fps-measurements=true text-overlay=false sync=false" --audiosink="alsasink
device=hw:0,0" test.mp4
```

### 7.2 複数のビデオ再生 {#72-multiple-video-playback}

```text
# Use the render-rectangle of waylandsink for different rendering positions
gst-launch-1.0 filesrc location=/usr/local/test.mp4 ! parsebin ! mppvideodec !
waylandsink render-rectangle='<0,0,400,400>' &
gst-launch-1.0 filesrc location=/usr/local/test.mp4 ! parsebin ! mppvideodec !
waylandsink render-rectangle='<0,500,400,400>' &
gst-launch-1.0 filesrc location=/usr/local/test.mp4 ! parsebin ! mppvideodec !
waylandsink render-rectangle='<0,1000,400,400>' &
```

### 7.3 符号化とプレビュー {#73-encode-and-preview}

ティープラグインを使用して、カメラキャプチャのデータコピー、エンコーディング用のmpph264encへの最初の方法は、ファイルシンクでファイルに保存し、第二の方法はレンダリングを表示するためにautovideosinkに送信します。 tシャツプラグインの後にキュープラグインを追加し、データをバッファリングできるので、ストリームブロックを避けてください。

```text
gst-launch-1.0 v4l2src ! 'video/x-raw,format=NV12' ! tee name=tv ! queue !
mpph264enc ! 'video/x-h264' ! h264parse ! 'video/x-h264' ! filesink
location=/data/out.h264 tv. ! queue ! autovideosink
```

### 7.4 の割れたストリーム {#74-split-stream}

qtdemuxなどのプラグインは、オーディオパッド、ビデオパッド、サブタイトルパッドなど、ソースパッドだけを生成します。 プラグインの名前をつけて、ターゲットストリームを取得できます。 次の例として、qtdemux を qt に qt と qt.audio_0 は最初のオーディオストリームです。qt.video_0 は最初のビデオストリームで、これらの 2 つのストリームを異なるファイルに保存します。 キュープラグインも必要です。 異なるプラグインには、パッドの異なる名前スタイルがあります。 gst-inspectコマンドで確認したり、qt のように直接使用できます。 ! キュー ! パイプライン内の mppvideodec は、gstreamerフレームワークが次のプラグインでキャップを交渉します。

```text
gst-launch-1.0 filesrc location=test.mp4 ! qtdemux name=qt qt.audio_0 ! queue !
filesink location=audio.bin qt.video_0 ! queue ! filesink location=video.bin
```

## 8. . アクアテック {#8-afbc}

AFBCは、帯域幅を節約するために使用される圧縮フォーマットであるARMフレームバッファ圧縮の略です。 現在、mppvideodecプラグインがサポートするAFBCのエンコーディングフォーマットは次のとおりです。 H264、H265、VP9、およびサポートされているカラーフォーマットは、NV12、NV12 10bit、NV16です。 開口する方法は次のとおりです。

```text
# Enable global AFBC，applicable to situations where mppvideodec cannot be
directly operated using some command like gst-play-1.0
export GST_MPP_VIDEODEC_DEFAULT_ARM_AFBC=1
# Enable afbc for current pipeline
gst-launch-1.0 filesrc location=/test.mp4 ! parsebin ! mppvideodec arm-afbc=true
! waylandsink
```

方法ランズンとxvimagesinkは、AFBC形式のレンダリングや、kmssink/rkximagesink を使ったディスプレイ用のクラスター平面をサポートし、この方法は排他的な平面を必要とします。 以下は、例です。

```text
# GST_DEBUG=*mpp*:4 enable the log of mpp plugin, you can use the log to check if
the AFBC is enabled successfully, if "AFBC" is not printed, it may be
unsuccessfully opened or the format does not in support
GST_DEBUG=*mpp*:4 gst-play-1.0 --flags=3 --videosink=waylandsink test.mp4
GST_DEBUG=*mpp*:4 gst-play-1.0 --flags=3 --videosink="kmssink plane-id=101"
...
0:00:00.256819945 29143   0x7f70008700 INFO                  mppdec
gstmppdec.c:465:gst_mpp_dec_apply_info_change:<mppvideodec0> applying NV12(AFBC)
1920x1080 (1920x1104)
...
```

### 8.1 AFBC はデコードされたデータをダンプします {#81-afbc-dump-the-decoded-data}

GStreamer でハードウェアのデコードされたデータが正しいかどうかを確認したい場合は、次の方法でデコードされたデータを(通常 NV12 および他のフォーマットイメージ)ダンプできます。

1. MPPのログ機能のオン

```text
export mpp_debug=0x400
```

そこで、MPPのダンプを/dataディレクトリにデコードするデータがあります。 MPP 付属のダンプデバッグ機能です。 AFBCが有効になっている場合、ダンプはサポートされません。AFBCが有効になっていないと、ダンプされたデータは一般的にNV12形式で、生演奏者(または他の生データプレーヤー)で閲覧できます。

2. GStreamerのプラグインファイルシンクダンプをデコードしたデータに使用します。 AFBCがオンまたはノーにしてもダンプをサポートしている。 利用方法は、以下の通りです。

```text
gst-launch-1.0 uridecodebin uri=file://xxx ! filesink location=xxx.yuv
```

xxx.yuvファイルにあるAFBCのデコードされたデータです。 AFBCがオンになっているため、ダンプされたイメージは、再生元(または他の生データプレーヤー)で閲覧できる前に解凍する必要があります。 解凍コマンド(解凍ソフトウェアafbcDecは、関連する人物から無料で入手する必要があります):

```text
./afbcDec filename w h format afbcmode
#eg: ./afbcDec 178_Surfa_id-26_1088x1824_z-0.bin 1088 1824 0 1
# 0=RGBA,1=NV12,2=RGB888, afbcmode 0=afbc, 1=afbc|YTR
```

afbcDec による出力イメージ形式は ARGB です。 ビデオの各フレームが正しいかどうかを確認したい場合は、ファイルシンクによってダンプされたファイルをフレームに分割する必要があります。上記の解凍ソフトウェアは、1つのフレームのデータだけを転送することができますが、ダンプされたビデオのすべてのフレームは同じファイルにあります。 フレームを分割する例は以下の通りです。

```text
# GST_DEBUG view the size of each frame
GST_DEBUG=filesink:6 gst-launch-1.0 uridecodebin uri=file://xxx ! filesink
location=xxx.yuv

0:00:01.224149631 14266   0x7f7c00ab00 DEBUG  filesink
gstfilesink.c:769:gst_file_sink_flush_buffer:<filesink0> Flushing out buffer of
size 1390080
# Use the split command to split frames
split -b 1390080 -a 5 -d  xxx.yuv dump_frame
```

## 9. . サブタイトル {#9-subtitle}

字幕がオンになっていると、遅延が発生します。 通常、字幕合成はビデオからいくつかの画像をインターセプトし、それらをRGBに変換し、字幕を合成し、表示のためにそれらを送信する前にソースフォーマットにそれらを変換する必要があります。 つまり、デコードの時間のかかる時間消費もサブタイトル合成の時間を消費することを考慮する必要があります。 、全体的なフレームレートを低下させる。 gst-play-1.0 コマンドを使用して、テストと字幕を --flags=3 でオフにすることができます。 QTなどのフレームワークを使用して、ビデオレイヤーの独立して字幕を実装する必要があります。

## 日 時 層の割り当て {#10-layers-assignment}

rkximagesink や kmsink を使う場合、専用のハードウェアレイヤーを持たせて、プラグインは自動的に再生するレイヤーを見つけます。しかし、自動的に見つかったレイヤーは要件を満たしていないため、レイヤーを手動で指定する必要があります。その方法は次のようにします。

```text
gst-play-1.0 --flags=3 test.mp4 --videosink="kmssink plane-id=117"
```

117は、/sys/kernel/debug/dri/0/state ノードで確認できる対象レイヤーの ID です。 次のコマンドを使用して、すべてのレイヤーをリストできます。

```text
root@linaro-alip:/# cat /sys/kernel/debug/dri/0/state | grep "plane\["
plane[57]: Smart1-win0
plane[71]: Cluster1-win0
plane[87]: Smart0-win0
plane[101]: Cluster0-win0
plane[117]: Esmart1-win0
plane[131]: Esmart0-win0
# You can also use cat /sys/kernel/debug/dri/0/state directly to list complete
information
```

平面[xx]は平面のidです。 通常、異なるレイヤーは異なるフォーマットをサポートしています。 例えば、クラスタはAFBCをサポートしていますが、EsmartはAFBCをサポートしていません。 詳細はデータシートまたはTRMをご覧ください。 ノードが存在しない場合は、modetest -p でリストできます。

## 11.11.11 Gstreamerのパイプラインを分析 {#11-analyzing-gstreamer-pipeline}

Gstreamer は、パイプラインの状態を解析用のドットファイルにダンプする方法を提供します。 コマンドは以下のようにします。

```text
# Execute thess cmds in DUT
# Enable dump dot files
$ export GST_DEBUG_DUMP_DOT_DIR=/tmp
# Run your tests
$ gst-play-1.0 test.mp4
# Check if the dot files are dumped successfully
$ ls -alF /tmp/*.dot
-rw-rw-r-- 1 root root 49141 1  16 10:35 /tmp/0.00.00.385340438-gst-play.async-
done.dot
# Execute thess cmds in PC
$ adb pull /tmp/0.00.00.385340438-gst-play.async-done.dot .
$ dot 0.00.00.385340438-gst-play.async-done.dot -Tpng > out.png
```

out.png は、gstreamer パイプラインの全体的なステータスを表示します。 パイプラインには複数のドットファイルが点数の異なる場所で、解析のために1つずつ変換できます。 コマンドのドットは、 graphviz パッケージにあります。ダウンロードリンクは、https://www.graphviz.or g/download/です。

## 日 時 よくある質問 {#12-faq}

### 12.1 4K 30FPSを再生するときは、ラギングはありませんが、4K 60FPSを再生するときは、ラギングがあります {#121-there-is-no-lagging-when-playing-4k-30fps-but-there-is-lagging-when-playing-4k-60fps}

システムロード、DDR帯域幅、その他問題により、4K 60FPSは達成できません。 AFBCを有効にするには、AFBCの章を参照してください。 また、フレームレートが60FPSに達することができないとき、フレームレートが、同期時にビデオフレームタイムスタンプが時計と一致しない原因となる、gst-play-1.0 test.mp4 --flags=3 --videoink="waylandsink sync=false"などの字幕とシンクの同期機能は、ビデオフレームタイムスタンプをオンにすると、画面のタイムスタンプはクロックと一致しません。

### 12.2 いくつかのソースを再生するとき、比較的遅れがあり、CPUの使用は非常に高い {#122-there-is-relatively-lagging-when-playing-some-sources-and-the-cpu-usage-is-very-high}

現在ハードデコードは、H264、H265、VP8、VP9、MPEGをサポートしています。 シリアルポートやdmesgがデコードされていない印刷を持っているかどうかを確認するために、エコー0x100 &gt; / sys / モジュール/ rk_vcodec /パラメータ/ mpp_dev_debugを介してDEBUGをオンにすることができます。 未だ、ハードデコードではサポートされていないフォーマットになる場合があります。

### 12.3 一部のソースは再生できません。, LOG は、ラギングであり、進捗が印刷されていないか、進捗は常に 0 {#123-some-sources-cannot-be-played-log-is-lagging-and-the-progress-is-not-printed-or-the-progress-is-always-0}

たとえば、gst-play-1.0 --flags=3 --use-playbin3 test.mp4 のように playbin3 を使うようにしてください。

### AFBCがオンになった後4Kビデオを再生するとき12.4フリッカー {#124-flickering-when-playing-4k-video-after-afbc-is-turned-on}

最初に性能モード、`echo performance | tee $(find /sys/ -name *governor)`をオンにすることを確かめて下さい。 すると、縦画面を使用して水平ビデオを再生するなど、垂直方向に明らかなスケーリングがないかを確認します。この場合、AFBCのパフォーマンスはAFBC以外のパフォーマンスほど良いものではありません。

### 12.5 映像で再生するが、音無し {#125-play-with-pictures-but-no-sound}

手動で、gst-play-1.0 --flags=3 test.mp4 -- audiosink="alsink device=hw:0,0" などのオーディオシンクを指定できます。 プレイなどの基本的なテストツールを使用して動作し、gstreamerを使ってテストするのをお勧めします。

### 12.6 解凍コマンド afbcDec を実行した場合、エラーが報告されます。ライブラリ libgraphic_lsf.so は欠落しています {#126-when-running-the-decompression-command-afbcdec-an-error-is-reported-the-library-libgraphic_lsfso-is-missing}

libgraphic_lsf.soを取得するには、関連する人物を見つけて、欠落しているlibgraphic_lsf.soライブラリを/usr/lib/ディレクトリにプッシュします。

### 12.7 v4l2srcフレームが低下 {#127-v4l2src-frame-droped}

1. 性能モードを有効にして下さい、`echo performance | tee $(find /sys/ -name *governor)`

2. コマンドは、v4l2-ctl で、v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=3 --stream-skip=1 -- stream-poll , node /dev/video0 とフォーマットは必要に応じて変更されるべきです。

3. v4l2-ctl で測定した fps が期待どおりでも、v4l2src プラグインでは期待どおりにならない場合は、v4l2src の min-buffers プロパティを試してください。原資料のコマンド例：gst-launch-1.0 v4l2src min- buffers=64 ! video/x-raw,width=1920,height=1080,format=NV12 ! waylandsink .

4. キュープラグインを使用するようにしてください。

```text
# min-threshold-time in ns, it is 5s here
gst-launch-1.0 v4l2src ! queue max-size-buffers=0 max-size-time=0 max-size-
bytes=0 min-threshold-time=5000000000 ! autovideosink
```

5. ts-offset をビデオに指定してください。

```text
# ts-offset in ns, it is 0.5s here
gst-launch-1.0 v4l2src ! queue max-size-bytes=1000000000 max-size-buffers=0 max-
size-time=0 ! autovideosink ts-offset=500000000
```

6. 強制可能 v4l2src バッファコピー:

```text
gst1-plugins-good $ git diff
diff --git a/sys/v4l2/gstv4l2object.c b/sys/v4l2/gstv4l2object.c
index 2fb9091b..efa94561 100644
@@ -4792,6 +4794,7 @@ gst_v4l2_object_decide_allocation (GstV4l2Object * obj,
GstQuery * query)
  /* We can't share our own pool, if it exceed V4L2 capacity */
  if (min + obj->min_buffers + 1 > VIDEO_MAX_FRAME)
    can_share_own_pool = FALSE;
+  can_share_own_pool = FALSE;

  /* select a pool */
  switch (obj->mode) {
```

### 12.8 v4l2src 交渉が失敗しました {#128-v4l2src-negotiation-failed}

v4l2-ctl -d /dev/video0 --list-formats-ext は、すべてのフォーマットと解像度をリストし、node /dev/video0 は必要に応じて変更する必要があります。 カメラが YUV(NV12、NV16 など)、RGB(BGRA、BGRx など)出力をサポートしている場合、カメラの出力を処理するためにビデオシンク、ビデオエンコーダを使用できます。 JPEG出力に対応したカメラが、mppjpegdecを使ってカメラの出力をデコードする。 カメラ出力が後続プラグインでサポートされているフォーマットに一致しない場合は、フォーマット変換用の2つのプラグイン間でビデオコンバータープラグインを追加できます。

### HDMIIN の 12.9 v4l2src {#129-v4l2src-with-hdmiin}

通常、v4l2src プラグインは HDMIIN (または HDMIRX) ストリームデータを読み込みます。 ご使用方法はカメラと同じです。 grep '' /sys/class/video4linux/*/name で hdmirx ノードを検索できます。

### 12.10 v4l2srcは4K上のフレームをキャッチできません {#1210-v4l2src-cannot-catch-frame-over-4k}

スクリプト、編集/etc/profile.d/gst.shで制限されています。エクスポートGST_V4L2SRC_MAX_RESOLUTION=3840x2160を変更します。 ビルドルートの元のファイルは、&lt;SDK&gt;/buildroot/package/gstreamer1/gstremaer1/gst.sh、debianでは&lt;SDK&gt;/debian/overlay/etc/profile.d/gst.shです。

1. プラグインがサポートするフォーマットのみをここにリストします。 特定のチップがサポートしているかどうか、関連するデータシートをご確認ください。

2. 現時点では、RK3588、RGA機能などの一部のプラットフォームは異常なので、使用することをお勧めしません。

3. 現時点では、RK3588、RGA機能などの一部のプラットフォームは異常なので、使用することをお勧めしません。

## ソースの和解と中国ベースラインの追加 {#source-reconciliation-and-chinese-baseline-additions}

- ビルドルートの設定は異なります。中国では`<SDK>/buildroot/configs/rockchip/multimedia/gst/`を指しています。英語は`<SDK>/buildroot/configs/rockchip/*_gst.config`を仕様し、`BR2_PACKAGE_GSTREAMER1_18` / `BR2_PACKAGE_GSTREAMER1_20`を追加します。 実際のSDKツリーを確認してください。 中国語は、Debianパッチは、Redmineなどのチャネルを通じて開発者から入手できると述べています。
- 中国の人格は、ソース、フィルタ、シンクを区別します。 コアは、ほぼマルチメディア処理なしで基本的なクラスと要素定義を供給します。プラグインは、その処理を実行します。 ソースは、新しい GitLab ツリーがコアとプラグインライブラリをサブプロジェクトとして結合するというノートです。
- 中国語の章5は、英語の章4もリストするAV1をさらにリストしますが、英語の章5は省略しています。 実際のチップサポートでは、データシートが必要です。 中国語はデフォルトで`gop=-1`を指しています:フレームレートから派生したGOPを1秒あたりのIフレームを与えます。 デフォルトは、0/auto への 0°、幅/高さへのデコーダの回転および出力フォーマット。
- アップストリーム入力時にエンコーダ `arm-afbc` が AFBC-compressed である場合、有効にする必要があります。 `bps`、`bps-max`、`bps-min`は、結果のビットレートとその境界です。 `qp-init`およびJPEG `q-factor`は品質とビットレートに影響を与えます。 エンコーダ幅/高さは入力寸法を記述します。不一致の呼び出しRGAのスケーリング、および回転は入力バッファに影響を与えます。 デコーダの幅/高さ/フォーマットは出力寸法/形式を指定します。 AFBCは帯域幅を低下させ、VOPなどのモジュールで消費することができます。
- `kmssrc dma-feature`はDMAの緩衝を出力します、一方中国のデコーダーの特性記述はDMAの緩衝を入れました。 `framerate-limit`はレートをキャップします。 `num-buffers`は、要求されたカウント後にEOSを発光します。 `sync-fb`はFBのフリップおよび`sync-vblank`にvblank続いています。 デコーダ`crop-rectangle`は作物を選びます; `fast-mode`はサポートされたプラットホーム/フォーマットを改善します; `ignore-error`はMPPによって報告される間違いを無視します。
- エンコーダに未加工 YUV 入力のために、`filesrc blocksize` はフレームのサイズと一致しなければなりません: デフォルト 4096 は通常より小さいです、そしてエンコーダーの間違いを引き起こすことができます。 `location`は絶対パスか相対パスを受け入れます;`num-buffers`はフレームの計算を限度します。 `filesink blocksize`はブロック/フレームのサイズであり、`location`は保存パスです。 `fakesink`はすべてのデータを捨て、オーディオを無効にするために使用することができます。
- `appsrc`は、アプリケーションがプライベート暗号化されたストリームを復号化した後、例えば外部データをインポートします。 `appsink`は、アルゴリズム処理用のデコードされたフレームなど、データをエクスポートします。 これらは、便利なスタンドアローンコマンド・ライン・エレメントではなく、チーフ・コーディング・インタフェースです。 それらはペアリングすることができます: appink、プロセス、そしてappsrcでreinsert。 以下は`gst-plugins-base-<version>/tests/examples/app/`です。
- `decodebin`はデコーダを選択し、現在のときにオーディオ、ビデオ、字幕用の別のパスを作成します。 `playbin`はデコーデビンを統合し、適切なシンクを自動的に選択します。 `uridecodebin`はデコーデビンを統合し、URIからソースを選択します。 中国語は、`file://`、`rtps://`、`http://`をリストします。 `rtps://`は、意図したRTSPのURIに対してチェックされるために、ソースのスペルとして保持されます。
- `audio-sink`は、例えば、alsasink またはパルスシンクを選択します。 `video-sink` は、例えば、方法ランズンや kmsink を選択します。 `flags` は、メディアがレンダリングされる制御を行います。 `videotestsrc`は異なるフォーマットと解像度を生成します。 中国語は、XvimagesinkとWaylandsinkをGPU堆積出力として記述しています。 kmsinkは排他的なハードウェア平面を必要とします。 一部のプラットフォームでは、RGAがない場合:アクセラレーションを有効にする前にデータシートにご相談ください。
- `v4l2src device`はノードを選択し、`min-buffers`は最小ドライバーバッファリングを設定し、`num-buffers`は出力フレームを制限します。 `rtspsrc location`はストリームURLです。 `video-direction`はオリエンテーションを置きます。 シンク`connector-id`、`plane-id`、`render-rectangle`、`fullscreen`、`hdr-enable`、`sync-mode`、`layer`、`rotate-method`および`sync`は、コネクター、平面、出力領域、フルスクリーン、HDRのフレーム同期モード、積み重ね層、 回転とクロックの同期をそれぞれ。 `signal-fps-measurements`は測定信号を可能にします;`text-overlay`は速度を上敷きます;`fpsdisplaysink video-sink`は実際のレンダラーを選び、それにイメージを転送します。
- RGA 警告は、供給されたソースバージョンを記述します。すべての SDK の現在の検証ではありません。 `gstremaer1/gst.sh` は、ソースのスペルを保持します。 中国語は、英語が`mppvideodec`を使用している場合は、`mppvidedec`を使用しています。SDKに対する識別子を確認します。 PDF 行は、コマンドブロック内のラップは実行境界をシェルしません。

{% endraw %}
