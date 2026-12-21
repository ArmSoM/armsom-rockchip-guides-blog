---
title: RockchipLinuxグラフィックアーキテクチャとマルチディスプレイ
description: RockchipLinuxグラフィックアーキテクチャとマルチディスプレイ — V1.2.0
excerpt: RockchipLinuxグラフィックアーキテクチャとマルチディスプレイ
translation_key: 191-rockchip-linux-graphics
slug: 191-rockchip-linux-graphics
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- ArmSoM
- Rockchip
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinuxグラフィックアーキテクチャとマルチディスプレイ

供給された中国および英国のRockchipの源に基づくArmSoMのプラットホームの参照。 実際のボード、SOC、SDK/BSP、カーネル、周辺機器を個別にマッチさせる。これは、ArmSoMボードの全てのサポートを要求しません。 ソース例と測定はArmSoMテストではありません。 コマンドやハードウェアテストは実行されません。

オリジナルのビルドルート/Debian/Yocto 行列を歴史的参照として使用してください。実際の GPU、ドライバーパッケージ、および BSP に対する API を確認します。

V1.2.0 と、技術面の行列とフルボディを保持。 ZHは2つの中国図を使用します。EN/RU/DEは2つの英語図を使用します。 「いいえOPENGL」は、すべての破片、Mesaまたは後でBSPではなく、ソースドライバスタックを記述します。 ソースは、drmModeSetCrtc/SetPlane/PageFlip との間の関係を簡素化します。その説明を保持しますが、選択した libdrm バージョンに対する実際の API 定義を確認します。

| チップ | ビルドルート | デビアン | ヨクト |
| --- | --- | --- | --- |
| RK180X | Y | N | N |
| RK3036 | Y | N | N |
| RK312X/PX3SE | Y | N | N |
| RK322X | Y | N | N |
| RK3288 | Y | Y | Y |
| RK3308 | Y | N | N |
| RK3326/PX30 | Y | Y | Y |
| RK3358 | Y | N | N |
| RK3399/RK3399Pro | Y | Y | Y |
| RK356X | Y | Y | Y |
| RK3588 | Y | Y | Y |

## 1. . RockchipLinuxグラフィック紹介 {#1-rockchip-linux-graphics-introduction}

### 1.1 概要 {#11-overview}

DRM および DMA-BUF の技術に基づいて、Rockchip Linux グラフィックス処理モジュールは、ARM Linux 規格に準拠した効率的なグラフィック処理環境を提供します。 その主な利点は、その普遍的なアーキテクチャにあります。それはカスタマイズ開発プロセスを簡素化し、既存のコンポーネントの広範な使用を可能にし、ARM側で多くのオープンソースプロジェクトに好ましい適応プラットフォームを作る。 それでも、技術やアーキテクチャの複雑性、理解、応用により学習プロセスが必要になる可能性があります。 開発者は、docs/cn/Common/DISPLAY/、docs/cn/Linux/Graphics/文書、およびプラットフォームのコア技術をマスターするための重要なリソースであるRockchip wikiをコンサルティングすることで、詳細な情報とガイダンスを得ることができます。

### 1.2 チップセットハードウェアモジュールの紹介 {#12-chipset-hardware-modules-introduction}

#### 1.2.1 VOP (ビデオ出力プロセッサ) {#121-vop-video-output-processor}

VOP(Video output Processor)は、メモリフレームバッファからディスプレイデバイスに画像を送信し、表示ユニットが画像を表示(NV12、RGBバッファの入力など)するディスプレイインターフェイスです。 VOPの基本的な機能は、4K解像度がサポートされているか、AFBC(Arm Frame Buffer CompactComperibility)フォーマットの互換性など、各ディスプレイインタフェースでサポートされている最大の解像度など、さまざまなプラットフォーム間で異なります。 詳細は、docs/cn/Common/DISPLAY/Rockchip_Developer_Guide_DRM_Display_Driver_CN.pdf を参照してください。

#### 1.2.2 GPU(グラフィックプロセスユニット) {#122-gpu-graphics-process-unit}

GPUはオープン規格に基づくグラフィックアクセラレーションプラットフォームです。 GPU(GPGPU)の2Dグラフィックス、3Dグラフィックス、および一般パルスコンピューティングをサポートしています。 Rockchip Linux の GPU は OpenGles、EGL、OpenCl 用の API を提供していますが、OpenGL をサポートしていません。 基本的には、RockchipLinux GPUはOpenGLES、EGL、OpenClのAPIを提供していますが、OpenGLをサポートしていません。 対応するタイプは以下の通りです。(各チッププラットフォームでサポートされているタイプは異なりますので、詳細は対応するチップマニュアルを参照してください)OpenGL ES 3.0 OpenGL ES 2.0 OpenGL ES 1.1 OpenCL 1.2 OpenCL 1.1

ディスク 1.0

#### 1.2.3 RGA(ラスタ・グラフィックス・アクセラレーション) {#123-rga-raster-graphic-acceleration}

RockchipRGAは、スタンドアローンの2次元ラスターグラフィックスアクセラレーションユニットです。 ピクセル/ラインのデッサン、イメージのスケーリング、回転、ビットマップ操作、イメージの構成、等のような2Dグラフィック操作を、加速します。異なった破片のプラットホームによって支えられるイメージ フォーマットは異なっています。 詳しくは、対応するチップマニュアルをご覧ください。 ソースコードは「SDK/external/linux-rga」ディレクトリにあります。 詳細は、docs/en/Common/RGA/Rockchip_Developer_Guide_RGA_EN.pdf をご覧ください。

### 1.3 イメージ ソフトウェア モジュール 導入 {#13-image-software-module-introduction}

主焦点は、libdrm、Wayland、X11(コンポジタ)、Mesa、libmali、GTK(アプリケーション)の関連性を理解することにあります。 詳細は、Linux_Graphics_Stackを参照してください。

#### 1.3.1 リブドラム {#131-libdrm}

LIBDRMは、DRIを通じてカーネルと通信するために、ユーザスペースアプリケーション(Mesaや2Dドライバなど)を使用できるクロスドライバーミドルウェアです。 下記のDRM構造図をご覧ください。

![英語版のソースからの技術図](/docs/rockchip-linux-graphics/assets/en-p005-figure-01.webp)

LIBDRMは、ドライバーとユーザーレイヤー間の通信のためにDRMのライブラリです。 過去には、APPは直接、グラフィックドライバと通信するためにオープン(fb)を使うかもしれませんが、現在のハードウェアの進化では適していません。 理由は、次の通りです。複数のレイヤーがある場合はどうなりますか? 複数の画面がある場合、どうなりますか? vsyncの問題に対処する方法と、涙なしで同期する方法は? dmabuf を使ってメモリゼロコピーをクリアする方法 LIBDRMは、ユーザーレイヤーやドライブでこれらの問題に対処するために、X11やWaylandなどのバックエンドを表示するAPIを提供するのを容易にするために使用されています。 ループで動画を再生する広告機など、プログラムが比較的単純になられば、LIBDRMを直接呼び出すことができますが、LIBDRM APIを直接使用することをお勧めしません。 理由は、まず第一にLIBDRMは比較的新しいAPIであり、ユーザーはDRMのドライバー開発とWayland/Xserverの開発に限定されています。 また、LIBDRMの進化は比較的高速です。 たとえば、APIは原子とレガシーに分けられ、メーカーの実装により多くの効果が異なります。 Rockchip は製品プロジェクトを支援するコア API 性能効果を変更しました。そのため、同じ API は異なるプラットフォームで完全に異なる機能を実行できます。 X11とWaylandは使用することをお勧めしませんが、パッケージしたものを使用するかはお勧めできません。 例えば、広告プレーヤーがループでビデオを再生する場合、GStreamer を使用して、LIBDRM API を直接呼び出して表示する kmsink を選択します。 次のように理解できるDRMには、crtc、平面、およびコネクタの3つのコンセプトがあります。 コネクタは、1つのコネクターのnumと1つのHDMI、および1つのコネクターのnumを持つ1つのDSIなどの画面です。 crtcはvopを意味し、1つの画面は一般的に1つのcrtcに相当します。 平面は層です。 例えば、動画レイヤーは平面2で、UIは平面1に上り、動画はUIの一番上に上にあります。 DRM、レガシー、原子の2つのAPIグループがあります。 旧名から、初期の API で、ほとんどのプログラムが従来の API を使用するのを知っているでしょう。 drmModeSetCrtcには、drmModeSetPlaneとdrmModePageFlipが含まれています。 drmModeSetCrtcはUIの層および決断を置くために一般に使用されます。 drmModeSetPlaneはビデオのような別の層の表示を、置くのに使用されています。 パラメーターは: バッファ fd を表示、操作するレイヤー、表示するサイズ、バッファのサイズを表示します。 バッファをズームして画面に表示します。 Rockchipプラットフォームでは、このAPIは非同期です。 連続して2つを呼び出した後、前者は上書きされていきます。このとき、drmWaitVBlankは必要になるかもしれません。 どうしてもdrmModeSetPlaneは、多くの部品で呼ばれるのか? 従来のAPIに複数のレイヤーを表示したいので、 現在レイヤー1とレイヤー2が現在あると仮定すると、レイヤー1はdrmModeSetPlaneを一度呼び出し、レイヤー2もdrmModeSetPlaneを一度呼び、その後、それらはすべて時間同期ユニットを待ちます。 画面のリフレッシュレートが60Hzの場合、フレームの最大数は30fpsですか? この問題を解決するために、上流エンジニアは原子APIを開発しました。

アトミックAPIの本質は、すべてのレイヤーの更新情報を含むコミットとして知られています。 このように、drmModeSetPlaneを2回呼び出す必要はありませんが、すべてのパラメータで維持するために1つのdrmModeAtomicCommitがあります。

```text
mainline source code:
git clone https://gitlab.freedesktop.org/mesa/drm.git
```

詳細は、Rockchipウィキ公式サイトwiki_Libdrm.公式ドキュメントを参照してください。 遺産の例:アトミックのgstreamer例でlibdrm kmsinkでモデテスト:モデセットアトミック

#### 1.3.2 LALIのIBM {#132-libmali}

前に述べたように、GPUは opengles、egl、opencl API を提供していますので、LIBMALI を rootfs に追加して使用してください。 デフォルトバイナリはSDK/external/libmali です。 ネーミングルール:GPUモデルソフトウェアバージョンハードウェアバージョン(例えば、r1p0はRK3288とRK3288w)のビルドオプションを区別するために使用される。 以下の建物のオプションに注意を払ってください: 接尾辞なし。 x11-gbm です。 GBM は DRM を構成するメモリ・メカニズムであることに注意してください。 3.10カーネル以外のfbdevは使用しないでください。 たとえば、QT EGLFS などのプログラムで GBM が使われ、X11, Wayland に依存しません。 ウェイランドまたはウェイランド・グムは、ウェイランドが利用しています。

#### 1.3.3 ZERO-COPY(ゼロ・コーピニティ) {#133-zero-copy}

カメラやビデオなどのMaliでdmabufデータを表示することで、実際にdmabuf ZERO-COPY機構を使って最適化することができます。 それ以外の場合は、テクスチャをロードするとCPUのコピーが必要になります。 X11/Wayland には ZERO-COPY の設定があり、関連する Wayland dmabuf 情報を検索できます。

#### 1.3.4 X11 {#134-x11}

一般的なデスクトッププラットフォームと同様に、X11はGPU性能の問題があります。 ソースコードは「SDK/external/xserver」ディレクトリにあります。 X11の詳細については、次のリンクを参照することができます。

```text
https://en.wikipedia.org/wiki/X.Org_Server
https://www.comptechdoc.org/os/linux/howlinuxworks/linux_hlxwindows.html
https://dri.freedesktop.org/wiki/DDX/
https://www.freedesktop.org/wiki/Software/Glamor/
https://en.wikipedia.org/wiki/X.Org_Server
```

#### 1.3.5 ウェイランド {#135-wayland}

ウェイランド開発にYocto/Buildroot SDKを使用することをお勧めします。 効率性面では、WaylandはX11よりも若干優れており、主に互換性の問題が原因です。 デスクトップがなくても複数のウィンドウが要求されていない場合は、Wayland を使うと検討するかもしれません。 参照材料:

```text
https://en.wikipedia.org/wiki/Wayland
```

#### 1.3.6 なし {#136-none}

X11とWaylandに加えて、埋め込まれたシステムでよりよくある「なし」もあります。 例えば、LVGLとSDLはこのように動作します。

#### 1.3.7 ディスプレイアーキテクチャの選択 {#137-choosing-a-display-architecture}

EGLプログラム+ X11 X11ウェイランドなしマルチウィンドウ機能ニーズには、X11ウェイランドデスクトップ機能のニーズ、選択:4Kビデオ再生+フルスクリーン用X11:4Kビデオ再生+マルチウィンドウ用のX11ウェイランド:X11ウェイランド

### 1.4 多画面表示機能入門 {#14-introduction-to-multi-screen-display-features}

Debian/Buildroot プラットフォーム上の Rockchip Linux は、DP/HDMI/MIPI/eDP/LVDS とマルチスクリーンの同じまたは異なる表示機能をサポートするその他のディスプレイインターフェイスの組み合わせを可能にします。 デュアルスクリーン独立表示モードで動作する場合、ワンディスプレイインターフェイスは、プライマリ画面とセカンダリのように動作します。 以下は、デュアルスクリーン独立したディスプレイ機能の紹介です。

#### 1.4.1 Debianの二重スクリーンの表示特徴の紹介 {#141-debian-dual-screen-display-feature-introduction}

Debian では、X11 システムを使用して、xrandr を使用して、デュアル画面の同じか異なる表示機能を設定できます。 「xrandr」は、Wikipedia:X Window System 用の公式の RandR (Resize と Rotate) 設定ツールです。 スクリーン表示のサイズ、方向、および映し出すことを置くことができます。 複数モニターの状況については、マルチヘッドページを参照してください。

##### 1.4.1.1 デバイス名とデバイス名を表示 {#1411-display-device-and-device-name}

コマンドラインとデュアルスクリーン表示モードのインターフェイス設定の両方がサポートされています。 メニュー インターフェイス:マウスで右クリックし、Application-&gt;Settings-&gt;Display を選択します。

![英語版のソースからの技術図](/assets/localized/figures/en/64517e96edb54d2d58ed.webp)

コマンド:

```text
su linaro -c "DISPLAY=:0 xrandr"
```

出力:

```text
root@linaro-alip:/# su linaro -c "DISPLAY=:0 xrandr"
Screen 0: minimum 320 x 200, current 3000 x 1920, maximum 16384 x 16384
HDMI-1 connected 1920x1080+0+0 (normal left inverted right x axis y axis) 0mm x
0mm
   1920x1080     60.00*+  60.00
   1600x900      60.00
   1280x1024     60.02
   1280x720      60.00    60.00
   720x480       59.94    59.94
HDMI-2 disconnected (normal left inverted right x axis y axis)
DSI-1 connected 1080x1920+1920+0 (normal left inverted right x axis y axis) 0mm x
0mm
   1080x1920     59.90*+
DP-1 disconnected (normal left inverted right x axis y axis)
DP-2 disconnected (normal left inverted right x axis y axis)
```

現行システムに2つのディスプレイデバイスが存在すること、デバイス名はHDMI- 1とDSI-1である。

##### 1.4.1.2 デュアルスクリーン表示モード設定 {#1412-dual-screen-display-mode-setting}

同じ表示と異なる表示モードのデュアルスクリーンの両方がサポートされています。 異なる表示モードでは、4つのモードがサポートされています。右上、左上、下側。 メニューインターフェイス:表示設定では、マウスで画面の位置をドラッグすると、デュアルスクリーン表示モードを切り替えることができます。 コマンド:

```text
su linaro -c "DISPLAY=:0 xrandr --output HDMI-1 --above DSI-1"
```

--above パラメータは、右、左、下、同じように設定して、デュアルスクリーン表示モードを切り替えることができます。 デフォルト/サメ-asモードは、同じ表示でデュアルスクリーンです。

#### 1.4.2 デュアルスクリーン表示機能の紹介 {#142-dual-screen-display-function-introduction}

ビルドルートSDKのウェストンは、マルチスクリーンなどの多くの機能をサポートしており、同じ表示と異なる表示とホットプラグが利用できます。 異なる表示画面は、drm名(Weston起動ログまたは/sys/class/drm/card0-)に従って区別され、関連する構成は、以下のような環境変数で設定されます。

```text
    # /etc/profile.d/weston.sh
    export WESTON_DRM_PRIMARY=HDMI-A-1 # Specify HDMI-A-1 as primary monitor
    export WESTON_DRM_SINGLE_HEAD=1 # Force using single monitor
    export WESTON_DRM_MIRROR=1 # In mirror mode (multi-screen with the same display), without setting this environment variable will be with different display
    export WESTON_DRM_KEEP_RATIO=1 # In mirror mode, scaling maintains the aspect ratio, without setting this variable will be full screen by force
    export WESTON_DRM_HEAD_MODE=primary # Only enable primary monitor
    export WESTON_DRM_HEAD_MODE=internal # Only enable internal monitors
    export WESTON_DRM_HEAD_MODE=external # Only enable external monitors
    export WESTON_DRM_HEAD_MODE=external-dual # Enable all monitors, and prefer the external ones
    export WESTON_DRM_HEAD_FALLBACK=1 # Fallback to any available monitor when none matched
    export WESTON_DRM_MASTER=1 # Allow disabling unused monitors

    export WESTON_OUTPUT_FLOW=horizontal # Laying outputs horizontally by default
    export WESTON_OUTPUT_FLOW=vertical # Laying outputs vertically by default
    export WESTON_OUTPUT_FLOW=same-as # Laying outputs at (0,0) by default
```

ミラーモードで表示コンテンツをズームするときにRGAの加速に依存する必要があります。 同時に、weston.iniの出力セクションでのみ特定の画面を無効にするためにもサポートされています。

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

mode=off
# off|current|preferred|<WIDTHxHEIGHT@RATE>
```

詳細は、docs/en/Linux/Graphics/Rockchip_Developer_Guide_Buildroot_Weston_EN.pdf をご覧ください。

### 1.5 スクリーンの表示調節 {#15-screen-display-adjustment}

Linux プラットフォームでは、hue、彩度、コントラスト、明るさなどの画面パラメータをモデテストで調整できます。 プロパティーを -w &lt;obj_id&gt;:&lt;prop_name&gt; を使用して設定する、modetest -w オプションを使用します。 例えば、eDP画面のhueを設定するには: モデスト - Mロックチップは、eDP画面のコネクターIDを取得することができる92です。

```text
Connectors:
id      encoder status          name            size (mm)       modes   encoders
92      91      connected       eDP-1           129x171         1       91
  modes:
        name refresh (Hz) hdisp hss hse htot vdisp vss vse vtot)
  1536x2048 60 1536 1548 1564 1612 2048 2056 2060 2068 200000 flags: nhsync,
nvsync; type: preferred
...
```

eDPスクリーンのhue値を60に設定し、デフォルトhue値が50で、調整可能な範囲は0~100です。

```text
modetest -M rockchip -w 92:hue:60
```

同様に、LVDS/HDMI/MIPI などの他の画面の色合い、飽和、コントラスト、明るさも設定できます。 また、X11では、xrandr でガンマのプロパティを調整できます。 まず、ボードの「etc/X11/xorg.conf.d/20-modesetting.conf」が設定を含んだかどうかを確認してください。

```text
Option      "UseGammaLUT"    "true"
```

含まれていない場合は、xserver debパッケージをアップデートしてサポートを獲得してください。 コマンドを修正(画面を縮小し、RGBコンポーネントのガンマ重量を変更します):

```text
xrandr --output HDMI-1 --gamma 1:1:0.9
```

## ソース参照リンク {#source-reference-links}

[ArmSoM Docs](https://docs.armsom.org/)

[http://opensource.rock-chips.com/wiki_Graphics](http://opensource.rock-chips.com/wiki_Graphics)

[https://upload.wikimedia.org/wikipedia/commons/c/c2/Linux_Graphics_Stack_2013.svg](https://upload.wikimedia.org/wikipedia/commons/c/c2/Linux_Graphics_Stack_2013.svg)

[http://opensource.rock-chips.com/wiki_Libdrm](http://opensource.rock-chips.com/wiki_Libdrm)

[https://dri.freedesktop.org/docs/drm/gpu/drm-kms.html](https://dri.freedesktop.org/docs/drm/gpu/drm-kms.html)

[https://gitlab.freedesktop.org/mesa/drm/-/blob/main/tests/modetest/modetest.c](https://gitlab.freedesktop.org/mesa/drm/-/blob/main/tests/modetest/modetest.c)

[https://github.com/rockchip-linux/gstreamer-rockchip-extra/blob/master/gst/kms/gstkmssink.c](https://github.com/rockchip-linux/gstreamer-rockchip-extra/blob/master/gst/kms/gstkmssink.c)

[https://github.com/dvdhrm/docs/blob/master/drm-howto/modeset-atomic.c](https://github.com/dvdhrm/docs/blob/master/drm-howto/modeset-atomic.c)

[https://wiki.archlinux.org/index.php/Multihead](https://wiki.archlinux.org/index.php/Multihead)

{% endraw %}
