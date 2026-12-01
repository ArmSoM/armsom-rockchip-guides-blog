---
title: Rockchipサードパーティシステム適応ガイド
description: Rockchipサードパーティシステム適応ガイド — V1.0.2
excerpt: Rockchipサードパーティシステム適応ガイド
translation_key: 206-rockchip-third-party-system-adaptation
slug: 206-rockchip-third-party-system-adaptation
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- デビアン
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipサードパーティシステム適応ガイド

ArmSoMプラットフォーム参照、RK-KF-YF-917 V1.0.2、中国語/英語9/10ページ。 ソーススコープ: RK3568/Linux 4.19 と RK3588/Linux 5.10, 主に Debian のようなユーザースペースライブラリやサービス. これにより、すべてのArmSoMボードにインストールが保証されません。 実際の SoC、SDK/BSP、カーネル、アーキテクチャ、パッケージ ABI、GPU、カメラ、ワイヤレスモジュールを確認します。 コマンドはArmSoMハードウェアで実行されていないソース例です。

ソースは V1.0.2 です。8 章の全ての章で、テーブルとすべての例が保持されます。 技術的な数字は発生しません。 §4.1は表と§4.6は開いている間に opengl と述べています。 この矛盾は、現在のサポート行列として提示されていない、保存されます。 §5.5 uri/file/quotes/display のシンクコマンドは、不完全なソース例です。 §6.2英語は、`/tmp /0.yuv`をスペース、対中国`/tmp/0.yuv`を持っています。 ソースのスペルは保持され、フラグが付けられます。使用前に実際の構文とノードを検証します。

## 1. . RKプラットフォームで必要なハードウェアの適応 {#1-hardware-adaptation-required-on-rk-platform}

GPU: グラフィック処理ユニット、それはまた、幾何学的な変換と光処理を加速するために主に使用されて表示コア、ビジョンプロセッサとして知られています, 立方マッピングと頂点のブレンド, テクスチャ圧縮とバンプマッピング, デュアルテクスチャクアッドピクセル256ビットレンダリングエンジンなど. 現時点では、RKプラットフォームのGPUハードウェアがSOCに統合されています。 RGA: 2Dグラフィックスアクセラレータは、2Dグラフィックスの回転、クロップ、スケーリング、その他の操作を加速するために使用される。 現時点では、RKプラットフォームのRGAハードウェアがSOCに統合されています。 VPU:ビデオコーデックを加速するために使用されるビデオ処理ユニットは、複数のフォーマットをサポートしています。 現在、RKプラットフォームのVPUハードウェアがSOCに統合されました。 ISP:ISPのキー機能は、フロントエンドイメージセンサーから出力された信号をポスト処理することです。 現時点では、RKプラットフォームのISPハードウェアがSOCに統合されています。 NPU: 埋め込まれた神経ネットワーク処理ユニットは、「データ主導の並列コンピューティング」アーキテクチャを採用しており、特にビデオや画像などの大規模なマルチメディアデータを処理するのが得意です。 NPUプロセッサは、ニューラルネットワークの動作を加速し、ニューラルネットワークの操作の効率性が低下し、ニューラルネットワークの動作を解決するために使用されるモノのインターネットの人工知能のために特別に設計されています。 現時点では、RKプラットフォームのNPUハードウェアがSOCに統合されています。 Wi-Fi/BT:開発ボードに適応した距離通信モジュール。

## 2. . RKプラットフォーム上のソフトウェア適応 {#2-software-adaptation-on-rk-platform}

| ソースコードパス | 説明 |
| --- | --- |
| SDK/外部/libmali | RKプラットフォームが現在提供されているハードウェアgpu用のユーザーモード機能インターフェイス、主にOpengles一般的なインタフェース、現在のメインストリームのdebianのようなディスプレイフレームワークには、xserverとウェイランド、システムに適応したAPPによって使用されるソフトウェアインターフェイスは、対応する変更を行う必要があります。 |
| SDK/外部/xserver | 現在、RKプラットフォームはxserverハードウェアアクセラレーション用のパッチを持っています。 xserver を使ってディスプレイフレームワークを調べる場合は、このリポジトリのパッチ適応を参照してください。 |
| SDK/外部/Linux-rga | RKプラットフォームが提供するハードウェアRGAのユーザーモード機能インターフェイス。 |
| SDK/外部/mpp | RKプラットフォームが提供するハードウェアVPUのユーザーモード機能インターフェイス。 |
| SDK/外部/rknpu2 | RKプラットフォームが提供するハードウェアNPUのユーザーモード機能インターフェイス。 |
| SDK/外部/camera_engine_rkaiq | RK プラットフォームが提供するハードウェア ISP ユーザーモードのインターフェース。 |
| SDK/外部/drm-cursor | RKプラットフォームが提供するハードウェアマウスレイヤー用のユーザーモード機能インターフェイス。 |

## 3. . ソフトウェア開発適応の特別メモ {#3-special-notes-of-software-development-adaptation}

ソフトウェアを適応させると、デビアのようなシステムには多くのバージョン依存関係があります。 次のパッケージのインストールが失敗した場合は、ソースコードをターゲットデバイスに再配置してコンパイルする必要があります。 Compile コマンド:

```text
cd 'Source code directory'
sudo apt build-dep .
sudo DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -rfakeroot -b -d  -us
```

## 4. . ディスプレイサービス適応 {#4-display-services-adaptation}

### 4.1 概要 {#41-overview}

debian のようなシステム上の表示サービスは次の部品から成っています: 表示塗布 + グラフィック表示フレームワーク + グラフィック表示インターフェイス + グラフィック表示ハードウェアを処理して下さい、主流表示適用は x11、gnome、kde、xfce4、sdl2 等を含んでいます。 グラフィックディスプレイフレームワークは、主にウェイランド、xserver、gbm を含みます。 現在、ロックチップはグラフィック表示インターフェースでのみopenglがサポートされています。 当然のことながら、ハードウェア処理のグラフィック表示はGPUです。 以下は、いくつかの表示フレームワークの組み合わせをリストします。(この文書の執筆時間に注意を払います。詳細は、公式サイトを参照してください)

| ディスプレイアプリケーション | サポートされているグラフィカルなディスプレイフレームワーク | サポートされているグラフィカル表示インターフェイス |
| --- | --- | --- |
| x11 | サーバ | オープニンググル/gbm |
| ノーム | xserver/wayland のファイル | オープニンググル/gbm |
| フィードバック | xserver/wayland のファイル | オープニンググル/gbm |
| エクスクルーシブ4 | サーバ | オープニンググル/gbm |
| sdl2の特長 | xserver/wayland のファイル | オープニンググル/gbm |

上記の表によると、デビアシステムを適応させると、フロントエンド(つまり、ディスプレイアプリケーションが何であるか)を知ることが重要です。そして、グラフィックフレームワークがxserverまたはウェイランドを使用して適切な適応をするために使用するかどうかを知ることは重要です。

### 4.2 GPU適応 {#42-gpu-adaptation}

まず、システム、xserver、またはウェイランドで使用されている表示フレームワーク(現在のところ、これらの2つのフレームワークのみがサポートされています)を確認し、SDK/debian/packages/「ARCH」/libmali/libmali-***.deb たとえば、システムがrk3588プラットフォームでx11を使用している場合、および rk3588プラットフォームで使用されるGPUモデルはvalhall-g610-g6p0で、インストールする必要があります。

```text
SDK/debian/packages/arm64/libmali/libmali-valhall-g610-g6p0-x11_1.9-1_arm64.deb
```

### 4.3 RGA適応 {#43-rga-adaptation}

インストール パッケージ:

```text
SDK/debian/packages/'ARCH'/rga/*.deb
```

### 4.4 ドラム・カーサーダ適応 {#44-drm-cursor-adaptation}

インストール パッケージ:

```text
SDK/debian/packages/arm64/libdrm-cursor/*.deb
```

### 4.5 xserver 適応 {#45-xserver-adaptation}

xserver の多くのバージョンがあるので、最初にシステムで使用されている xserver のバージョンを確認し、ソースコードパッチに基づいて xserver のバージョンに移植し、再構築する必要があります。 生成されたパッチ:

```text
cd 'source directory'

git format-patch e4f4521ca
```

以下は、バージョン1.20.11のコンパイルされたインストールパッケージです。

```text
SDK/debian/packages/'ARCH'/xserver/xserver-common_1.20.11-1_all.deb

SDK/debian/packages/'ARCH'/xserver/xserver-xorg-core_1.20.11-1_'ARCH'.deb

SDK/debian/packages/'ARCH'/xserver/xserver-xorg-legacy_1.20.11-1_'ARCH'.deb
```

xserver は、初期化操作を行うためのブートスクリプトも必要です。 つまり、debian のようなシステムであれば、ブートスクリプトをシステムにコピーしてみると良いでしょう。 いない場合は、スクリプトを参照して自分で設定してください。

```text
SDK/debian/overlay/etc/X11
```

### 4.6 適応が成功したかどうかを確認する方法 {#46-how-to-verify-if-the-adaptation-is-successful}

ディスプレイサービス加速は、オープングルの標準的なインタフェースを使用します。 お使いのシステムが opengl を使用している場合は、開いている範囲に移植してください。 適応が成功した場合は、画面をレンダリングしたりウィンドウをドラッグするとき、プラットフォーム関連のgpuノードをチェックし、RK3588プラットフォームなどのgpu利用状況の変化があります。

```text
cat /sys/devices/platform/fb000000.gpu/utilisation
```

注意: 異なるプラットフォームのgpuノードは異なります。

## 5. .. Codec サービス 適応 {#5-codec-service-adaptation}

### 5.1 概要 {#51-overview}

コーデックサービスは、次の部分で構成されています: 上部層マルチメディアフレームワークソフトウェア + 中間層mpp +ハードウェアコーデック オープンソースコミュニティで一般的に使用される上部のコーデックフレームワークは、gstreamerなどを含む。 gstreamerは、以下で示す例として使用されます。 ミドルレイヤーmppライブラリは、一般的なサードパーティソフトウェア(gstreamerなど)とハードウェアコーデックの中間層として機能します。

### 5.2 mpp適応 {#52-mpp-adaptation}

インストール パッケージ:

```text
SDK/debian/packages/'ARCH'/mpp/*.deb
```

注意: 一部のノードの権限設定については、

```text
SDK/debian/overlay/etc/udev/rules.d/99-rockchip-permissions.rules
```

mpp が正常に設定されているかどうかを確認するには:

```text
# mpi_enc_test -w 1920 -h 1080 -t 7 -o /tmp/test.h264
# mpi_dec_test -w 1920 -h 1080 -t 7 -i /tmp/test.h264
```

### 5.3 マルチメディアソフトウェアの適応 {#53-multimedia-software-adaptation}

顧客のための多くのマルチメディアフレームワークがあります。 顧客のプレーヤーは、ビデオコーデックを適応させるためにmppのインターフェイスを直接呼び出しることができることを推奨します。 詳細はmpp "Rockchip_Developer_Guide_MPP_CN.pdf"のインターフェースドキュメントを参照してください。

### 5.4 GStreamerの適応 {#54-gstreamer-adaptation}

gstベース用のパッケージは、現在RKプラットフォームによって適応されています。:

```text
SDK/debian/packages/'ARCH'/gst-plugins-base1.0/*.deb
SDK/debian/packages/'ARCH'/gst-plugins-bad1.0/*.deb
SDK/debian/packages/'ARCH'/gst-plugins-good1.0/*.deb
```

RKプラットフォームは、GStreamerの一般的なマルチメディアフレームワークもサポートしています。 事前に公式のGStreamerコンポーネントをインストールする必要があります(システムバージョンが互換性がある場合、上記のgstベースプレコンパイルパッケージをインストールすることもできます)。そして、gst-rockchipプラグインをインストールします。

```text
SDK/debian/packages/'ARCH'/gst-rkmpp/*.deb
```

### 5.5 適応が成功したかどうかを確認する方法 {#55-how-to-verify-if-the-adaptation-is-successful}

```text
sudo GST_DEBUG=2 gst-launch-1.0 playbin uri=file 'absolute video path' video-sink=“show sink” audio-sink=fakesink
```

mpp が呼び出されるヒントがあれば、ハードウェアのデコードが正常に適応されることを意味します。

## 6. .. カメラサービス適応 {#6-camera-service-adaptation}

### 6.1 camera_engine_rkaiqの適応 {#61-camera_engine_rkaiq-adaptation}

インストール パッケージ:

```text
SDK/debian/packages/'ARCH'/rkaiq/camera_engine_rkaiq_'ARCH'.deb
```

### 6.2 適応が成功したかどうかを確認する方法 {#62-how-to-verify-if-the-adaptation-is-successful}

異なるプラットフォーム上の異なるカメラの(ノード、フォーマット、解像度など)が異なるかを確認し、キャプチャされた画像が正しいかどうかを確認してください。

```text
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-skip=3 --stream-to=/tmp /0.yuv --stream-count=1 --stream-poll
```

## 7. . NPUサービス適応 {#7-npu-service-adaptation}

### 7.1 rknn_runtimeの適応 {#71-rknn_runtime-adaptation}

rknn_runtimeは主にユーザーモードライブラリで、ファイルシステムにコピーします。

```text
SDK/external/rknpu2/Linux/librknn_api/'ARCH'/librknn_api.so

SDK/external/rknpu2/Linux/librknn_api/'ARCH'/librknnrt.so
```

### 7.2 rknn_serverの適応 {#72-rknn_server-adaptation}

rknn_serverは、主にPC上で使用しているrknntool2ツールがオンボード通信に使用されるサービスです。 PC上でモデルを訓練する場合は、このケースでは、サービスが要求されていない、ボードにrknnとインポートに変換されます。

```text
SDK/external/rknpu2/Linux/rknn_server/'ARCH'/usr/bin/*
```

### 7.3 rknnデモ {#73-rknn-demo}

以下を参照してください。

```text
SDK/external/rknpu2/examples
```

## 8. . Wi-Fi/BTサービス適応 {#8-wi-fibt-service-adaptation}

詳細は「Rockchip_Developer_Guide_Linux_WIFI_BT_CN.pdf」をご覧ください。 SDKには、あらかじめコンパイルしたパッケージがあります。

```text
SDK\debian\packages\'ARCH'\rkwifibt\*.deb
```

[ArmSoM Docs](https://docs.armsom.org/)

{% endraw %}
