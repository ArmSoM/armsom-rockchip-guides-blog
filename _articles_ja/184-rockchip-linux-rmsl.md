---
title: 'RockchipRMSL Linux: 深さのストリーム、API、デコードおよび表示'
description: 'RockchipRMSL Linux: 深さのストリーム、API、デコードと表示・V1.0.1'
excerpt: 'RockchipRMSL Linux: 深さのストリーム、API、デコードおよび表示'
translation_key: 184-rockchip-linux-rmsl
slug: 184-rockchip-linux-rmsl
lang: ja
date: '2026-10-24'
category: camera
tags:
- ArmSoM
- Rockchip
- RMSL
- カメラ
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}



プラットフォーム参照:vendor V1.0.1(RK-KF-YF-355)は、Linux SDKでRMSLの使用と開発インターフェイスについて説明します。 この構造化されたライト3Dカメラは30Kのスネックプロジェクター、5メガピクセルRGBのカメラ、1メガピクセル全体的なシャッターIRのカメラおよびIRの照明器を統合しましたり、支払、アクセス管理、gesture/bodyの認識および高精度3Dモデル化のために、。 特定のArmSoMボード、カーネル、BSPは統合されていないため、USB電源、依存関係、デバイスノードを確認してください。 パフォーマンスは、ArmSoM測定ではなく、ベンダーの例データです。コマンドは実行されません。 ZHは中国図を使用しています。EN/RU/DEは英語図を使用します。



[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)



<!-- en PDF p.4; unit 0 -->

## 1. . RMSLモジュールインターフェイス入門 {#1-introduction-to-rmsl-module-interface}

<!-- en PDF p.4; unit 1 -->

### 1.1 概要 {#11-overview}

<!-- en PDF p.4; unit 2 -->

Rockchip RMSLモジュールはUSBプラグおよび演劇装置です、深さ、RGBおよびIRの3つの出力があります。 出力される深さはYUYVデータ、RGBおよびIR出力MJPGデータを出力しました。

<!-- en PDF p.4; unit 3 -->

| 映像ビデオ | マックス。 ソリューション | フォーマット | フレームレート | 説明 |
| --- | --- | --- | --- | --- |
| 奥行 奥行 | 640x480 | YUYV | 15fpsの | 出力分散イメージ、深さの画像に変換したり、アルゴリズムに応じてクラウドイメージをポイントすることができます |
| RGB | 1920x1080 | MJPG | 30fpsの | 出力 RGB イメージ、NV12 フォーマットに解読できる |
| IR | 640x480 | MJPG | 15fpsの | 出力赤外線イメージ、NV12のフォーマットに解読できる |

<!-- en PDF p.4; unit 4 -->

### 1.2 RMSL モジュール {#12-rmsl-module}

<!-- en PDF p.4; unit 5 -->

RK RMSLのモデル番号はSN番号から取得できます。 現在、RK構造化ライトモデルを以下の通りサポートしています。

<!-- en PDF p.4; unit 6 -->

| モデル | SNの一致いいえ。 | インターフェース |
| --- | --- | --- |
| RMSL201-1301 | r2011301xxxxxxxxx | USB |

<!-- en PDF p.4; unit 7 -->

### 1.3 Buildroot の設定 {#13-configurations-in-buildroot}

<!-- en PDF p.4; unit 8 -->

Buildroot Linux SDK では、開発インターフェイスとリファレンスデモは、app/demo/rmsl ディレクトリにあります。 デフォルト SDK リリースバージョンでは、プログラムが作成されません。 ビルドルートの設定を有効にする必要があります BR2_PACKAGE_APP_DEMO_RMSL 建物の有効化 このプログラムが依存する次のアプリケーションパッケージも有効にする必要があります。 BR2_PACKAGE_CAMERA_ENGINE_RKISP 、V4L2データストリームを得るために使用される BR2_PACKAGE_MPP 、MJPGを解読するのに使用される BR2_PACKAGE_LINUX_RGA 、表示のための YUV データを処理するのに使用される BR2_PACKAGE_LIBDRM 画面(オプション)に表示するために使用されるメモ:マクロスイッチやRMSlデモコードがない場合、最新のSDKに更新するか、githubリポジトリから入手してください。

<!-- en PDF p.5; unit 9 -->

外部/camera_engine_rkisp/は86dc5bf1アプリに更新する必要があります:rkisp_api:usbカメラのサポートを追加します。 最新バージョンにSDKが更新されていない場合は、githubリポジトリから取得できます。

<!-- en PDF p.5; unit 10 -->

### 1.4 ビルドと実行 {#14-build-and-run}

<!-- en PDF p.5; unit 11 -->

SDK ディレクトリを入力し、以下のコマンドでモジュールをビルドします。

<!-- en PDF p.5; unit 12 -->

```text
# make app_demo
```

<!-- en PDF p.5; unit 13 -->

再構築が必要なときは、次のコマンドを参照してください。

<!-- en PDF p.5; unit 14 -->

```text
# make app_demo-dirclean
# make app_demo
```

<!-- en PDF p.5; unit 15 -->

建物を完成後、rmsl_linux_demoとrmsl_toolの2つの実行可能バイナリが生成されます。

<!-- en PDF p.5; unit 16 -->

```text
# ls -1 /usr/bin/rmsl*
/usr/bin/rmsl_linux_demo
/usr/bin/rmsl_tool
```

<!-- en PDF p.5; unit 17 -->

依存関係が多すぎるため、セクション1.3後にクリーンなビルドを作ることをお勧めします。 RMSL モジュールを接続すると、rmsl_toolはデバイス情報を表示できます。 デバイスのノード情報を取得する

<!-- en PDF p.5; unit 18 -->

```text
# rmsl_tool --list_devices
Device /dev/video6 info:
      usb interface: UVC DEPTH
        driver name: uvcvideo
          card type: RV1108
           bus_info: usb-ff340000.usb-1
Device /dev/video8 info:
      usb interface: UVC RGB
        driver name: uvcvideo
          card type: RV1108
           bus_info: usb-ff340000.usb-1
Device /dev/video10 info:
      usb interface: UVC IR
        driver name: uvcvideo
          card type: RV1108
           bus_info: usb-ff340000.usb-1
```

<!-- en PDF p.5; unit 19 -->

Note: それぞれ3つのビデオデバイスノード/dev/video6、/dev/video8、/dev/video10、DEPTH、RGB、IRデバイスがあります。 また、USBデバイスノード、ドライバ情報などの他の情報を表示します。 RMSLのSN番号とソフトウェアバージョンを検索します。

<!-- en PDF p.6; unit 20 -->

```text
# rmsl_tool --get_sn --get_version --device /dev/video6
SN: R2011301200801448
Version: 2.2.0
```

<!-- en PDF p.6; unit 21 -->

デバイスは、データストリームを取得する前に初期化されるべきです。

<!-- en PDF p.6; unit 22 -->

```text
# rmsl_tool --init --device /dev/video6
```

<!-- en PDF p.6; unit 23 -->

デバイスは、データフローを終了した後に非初期化されるべきです。

<!-- en PDF p.6; unit 24 -->

```text
# rmsl_tool --deinit --device /dev/video6
```

<!-- en PDF p.6; unit 25 -->

データのフローを終わらせた後、デバイスをリセットすることもできます。

<!-- en PDF p.6; unit 26 -->

```text
# rmsl_tool --reset --device /dev/video6
```

<!-- en PDF p.6; unit 27 -->

RMSL が初期化されると、v4l2-ctl や vlc などのオープンソースツールがデータストリームを取得することができるが、データストリームの形式とサイズに注意を払う必要があります。 rmslデモで提供される別のツールrmsl_linux_demoは、initを含む完全な使用を実証するために使用されます。データストリーム、デコード、deinit、表示などの機能を取得します。 rmsl_linux_demoはRMSLを正しく初期化したため、まず初期化を行うにはrmsl_toolを使う必要はありません。 rmsl_linux_demoの使用法の助け:

<!-- en PDF p.6; unit 28 -->

```text
# rmsl_linux_demo --help
Usage of rmsl_linux_demo:
To display and/or save decode frames to files:
 --screen-width,   screen width,  required if need display
 --screen-height,  screen height, required if need display
 --no-display,     disable display, by default it's enabled
 --save-ir-to,     path to save IR    decoded frames in NV12
 --save-depth-to,  path to save DEPTH decoded frames with bpp = 16
 --save-rgb-to,    path to save RGB   decoded frames in NV12
```

<!-- en PDF p.6; unit 29 -->

上記のように、rmsl_linux_demoはデータストリームを取得したり、ファイルとして保存したり、画面上に表示したりする機能を提供します。 表示機能がデフォルトでオンになっています。表示を必要としない場合は、 --no-display パラメータを使用して無効にします。 画面に画像を表示:

<!-- en PDF p.6; unit 30 -->

```text
# rmsl_linux_demo --screen-width 1536 --screen-height 2048

UVC DEPTH: /dev/video5: draw in (0, 480)[640 x 480]
UVC RGB: /dev/video7: draw in (320, 0)[640 x 480]
UVC IR: /dev/video9: draw in (640, 480)[640 x 480]
```

<!-- en PDF p.7; unit 31 -->

![RMSL・PDF を埋め込む](/docs/rockchip-linux-rmsl/assets/en-p007-figure-01.webp)

<!-- en PDF p.7; unit 32 -->

上記写真は、RK3288画面(1536x2048)の3つの画像を表示します。上から下へ左に、それぞれRGB、DEPTH、IRです。 深さのイメージがRGB565のフォーマットのdisparityイメージを直接表示するサイズはすべて640x480です。 画像を表示しないでくださいが、デコード後にフレームを保存します

<!-- en PDF p.7; unit 33 -->

```text
# rmsl_linux_demo --no-display \
                  --save-ir-to    /tmp/ir.bin  \
                  --save-rgb-to   /tmp/rgb.bin \
                  --save-depth-to /tmp/depth.bin
```

<!-- en PDF p.7; unit 34 -->

上記の例では、表示機能が無効化され、3つのフレームデータはファイルに保存されます。 ir.binは、640x480 NV12フレームデータrgb.binを保存し、640x480 NV12フレームデータを保存します。 depth.binは、640x480深さデータを保存します。 ピクセルあたり2バイト 上記の3つの例では、データストリームサイズは640 * 480デフォルトではありますが、RGBカメラは1080p出力をサポートすることができます。 YUVPlayer(windows Environment)やmplayer(Linux環境)は、PC上でキャプチャしたファイルを表示するために使用されます。mplayerの使用については、以下のコマンドを参照してください。

<!-- en PDF p.7; unit 35 -->

```text
# mplayer /tmp/ir.bin -loop 0 -demuxer rawvideo -fps 15 \
    -rawvideo w=640:h=480:size=$((640*480*3/2)):format=nv12

# mplayer /tmp/rgb.bin -loop 0 -demuxer rawvideo -fps 15 \
    -rawvideo w=640:h=480:size=$((640*480*3/2)):format=nv12

# mplayer /tmp/depth.bin -loop 0 -demuxer rawvideo -fps 15 \
    -rawvideo w=640:h=480:size=$((640*480*2)):format=rgb16
```

<!-- en PDF p.8; unit 36 -->

## 2. . デモコードの紹介 {#2-demo-code-introduction}

<!-- en PDF p.8; unit 37 -->

ソースコードは、RMSLの設定、クエリインターフェイス、データストリームの取得、デコード化、表示機能を含むapp/demo/rmsl/ディレクトリにあります。

<!-- en PDF p.8; unit 38 -->

```text
# tree app/demo/rmsl/
app/demo/rmsl/
├── CMakeLists.txt
├── main.c              # main of rmsl_linux_demo
├── rkdrm_display.c     # use DRM to display directly on Overlay Plane of
Rockchip devices
├── rkdrm_display.h
├── rmsl_api.h          # RMSL API Definition
├── rmsl_ctrl.c         # Implementation of rmsl control, query and other
routines
├── rmsl_depth.c        # Implementation of depth image conversion
├── rmsl_tool.c         # The rmsl_tool source code
├── vpu_decode.c        # vpu jpeg hardware decoding interface
└── vpu_decode.h
```

<!-- en PDF p.8; unit 39 -->

### 2.1 RMSL 制御インターフェイス {#21-rmsl-control-interface}

<!-- en PDF p.8; unit 40 -->

バージョンを入手:

<!-- en PDF p.8; unit 41 -->

```text
int rmsl_get_version(int fd, char *ver, int size);
```

<!-- en PDF p.8; unit 42 -->

各パラメータの説明: fd、/dev/video ノードの file 記述子、返されたバージョン番号のサイズ、ver 配列のサイズ、成功では RMSL_DATA_SIZE_QUERY 戻り値が減らない、エラーが発生した場合はエラー値。 SN番号を取得する:

<!-- en PDF p.8; unit 43 -->

```text
int rmsl_get_sn(int fd, char *sn, int size);
```

<!-- en PDF p.8; unit 44 -->

各パラメータの説明: fd、/dev/video ノードの file 記述子、返された SN 番号のサイズ、sn 配列のサイズ、成功では RMSL_DATA_SIZE_QUERY リターン 0 以下ではないべきではなく、エラーが発生した場合にエラー値を返します。 デバイスを初期化/非初期化:

<!-- en PDF p.8; unit 45 -->

```text
int rmsl_init_device(int fd);
int rmsl_deinit_device(int fd);
```

<!-- en PDF p.8; unit 46 -->

デバイスを初期化または非初期化して、ビデオノードがデータを出力する。

<!-- en PDF p.9; unit 47 -->

各パラメータの説明: fd、/dev/video ノードのファイル記述子が成功した場合 0 を返す、またはエラー値が発生した場合。 デバイスをリセットする

<!-- en PDF p.9; unit 48 -->

```text
int rmsl_reset_device(int fd);
```

<!-- en PDF p.9; unit 49 -->

各パラメータの説明: fd、/dev/video ノードのファイル記述子が成功した場合 0 を返す、またはエラー値が発生した場合。 中断モードを入って下さい:

<!-- en PDF p.9; unit 50 -->

```text
int rmsl_suspend_device(int fd);
```

<!-- en PDF p.9; unit 51 -->

各パラメータの説明: fd、/dev/video ノードのファイル記述子が成功した場合 0 を返す、またはエラー値が発生した場合。 ビデオデバイスのファイルパスを取得します。

<!-- en PDF p.9; unit 52 -->

```text
int rmsl_get_devices(char *dev_depth, char *dev_ir, char *dev_rgb, int silent);
```

<!-- en PDF p.9; unit 53 -->

/dev/video6、/dev/video8 などの3つのビデオデバイスのファイルパスを取得します。 各パラメータの説明: dev_depth、深さデバイスのパスを返す dev_ir、IRデバイス dev_rgbのパスを返し、RGBデバイスのサイレントパスを戻し、1はログ出力を意味しません。 0は、エラーが発生した場合に、いくつかのログリターン0を印刷します。 深度フレームデータをクラウドイメージと深度画像のポイントに変換:

<!-- en PDF p.9; unit 54 -->

```text
int rmsl_get_point_cloud_depth(const uint16_t *pIn, struct rmsl_pc *pc_out,
                               uint16_t *depth_out, int width, int height);
```

<!-- en PDF p.9; unit 55 -->

分散画像に応じて、雲の画像と深度画像の点数に変換します。 各パラメータの説明:pIn、ディフトデバイスからの分散イメージフレームデータ、BPPは16 pc_out、出力ポイントクラウドイメージです。 NULL の場合、ポイントクラウドイメージは depth_out を計算せず、出力深さの画像は出力されます。 NULL の場合、深さ画像は幅を計算しない、画像の高さの幅、画像の戻り値の高さ: 0 は成功した計算を意味します

<!-- en PDF p.10; unit 56 -->

負はエラーを意味します。正0は、モジュールの元のフレームデータがすでに深度画像であり、計算は必要ありません。(そのような場合はありません)

<!-- en PDF p.10; unit 57 -->

### 2.2 データストリームの取得 {#22-get-data-stream}

<!-- en PDF p.10; unit 58 -->

rkisp_api.soは、rmsl_linux_demoでデータストリームを取得するために使用されます。 一般的なUSBカメラモジュールと比較して、複数の初期化操作が必要です。 rkisp_api.soインターフェースの詳細については、「Rockchip_Developer_Guide_Linux_Camera_EN.pdf」を参照してください。

<!-- en PDF p.10; unit 59 -->

### 2.3 デコード {#23-decoding}

<!-- en PDF p.10; unit 60 -->

RockchipMPPライブラリは、このデモでMJPGをデコードするために使われます。 解読のためにrkisp_apiからMPPに得られたデータストリームを送信します。 解読されたバッファはRGAによって再サイズ/コピーされ、スクリーンで表示する可能性があるため、このデモはRGAからデコードされたバッファとしてバッファを割り当てます。 解読のためのソースコード:

<!-- en PDF p.10; unit 61 -->

```text
ret = vpu_decode_jpeg_init(&ctx->decoder, ctx->width, ctx->height);
while (has new frame)
    vpu_decode_jpeg_doing(&ctx->decoder, ctx->cur_frame->buf,
            ctx->cur_frame->size, ctx->rga_bo_fd, ctx->rga_bo.ptr);
vpu_decode_jpeg_done(&ctx->decoder);
```

<!-- en PDF p.10; unit 62 -->

Note: デコダーは、vpuデコードハンドルrga_bo_fdで、RGAバッファハンドルrga_bo.ptrは、RGAバッファの仮想アドレスです

<!-- en PDF p.10; unit 63 -->

### 2.4 ディスプレイ {#24-display}

<!-- en PDF p.10; unit 64 -->

データを効率的に処理し、さまざまなRockchipの特性を考慮に入れるために、rmsl_linux_demoのディスプレイは、libdrmインターフェイスを直接使用し、3つの画像はRGAを介してターゲットバッファの特定のオフセットにコピーされ、最終的にRockchipVOPのオーバーレイPlaneに送信されます。 下記の手順で、メインの工程をご覧いただけます。

<!-- en PDF p.11; unit 65 -->

RGBのカメラMJPGフレームIRのカメラMJPGフレーム

![RMSL・PDF p.11](/docs/rockchip-linux-rmsl/assets/en-p011-vector-01.webp)

<!-- en PDF p.11; unit 66 -->

MPPのデコードMPPのデコード

<!-- en PDF p.11; unit 67 -->

深さのカメラ フレームRGB NV12フレームの赤外線NV12フレーム

<!-- en PDF p.11; unit 68 -->

アルゴリズム計算アルゴリズム計算アルゴリズムRGAコピーRGAトランスコードをrgb565にコピーし、RGAトランスコードをrgb565にコピーしてコピーする

<!-- en PDF p.11; unit 69 -->

深度画像 ポイントクラウドイメージ 3つの画像がマージした後のバッファを表示

<!-- en PDF p.11; unit 70 -->

VOP のオーバーレイのレベルの表示

<!-- en PDF p.11; unit 71 -->

ここには2つの前提があります。1つのオーバーレイ層だけを補うことができます。 そのため、RGAを使用して、対象バッファの異なるオフセットに画像をコピーします。 例えば、px30/rk3326 に 1 つのオーバーレイレイヤーしか存在しません。 デモ用である RGB565 と、デプスの BPP が 16 になるように RGB565 が動作するからです。 RGB565 形式の表示で、深さフレームの輪郭はかなり明確です。 RGAトランスコードやコピーの追加ステップがありますが、RGAハードウェアアクセラレーションは効率的に行います。 デモは、px30、rk3288、およびrk3399プラットフォームで15fpsで表示できます。 IR・デプスカメラは15fpsしかないので、最大フレームレートは15fpsです。 パフォーマンスを最適化するために、次の方法を検討することができます。複数のオーバーレイレイヤーが利用可能であれば、NV12形式は別の平面に直接表示できます。 オーバーレイレイヤーは、RGBと赤外線NV12フレームの表示の2つ、深さ画像表示の他で合計3つのオーバーレイレイヤーが必要です。 このようにして、RGA のトランスコードやコピー手順をスキップできます。 RGBカメラは30fpsのフレームレートにも到達できます。 特に、浮動小数点の操作を伴う点群画像を処理する必要がある場合、マルチスレッドは、対立性を向上させることができます。

<!-- en PDF p.11; unit 72 -->

#### 2.4.1 QTアプリケーションとの統合 {#241-integration-with-qt-application}

<!-- en PDF p.11; unit 73 -->

メニューやボタンなどのUIコンポーネントを描画するためにQTアプリケーションが必要な場合は、ビデオオーバーレイ平面用のメインUIでビデオエリアを予約できます。 オーバーレイレイヤー(ビデオ)が常にUI上にあることに注意すべきです。そのため、動画領域に重複するポップアップダイアログやメニューなどがある場合は、一時的にビデオオーバーレイ平面を非表示にすることができます。 上記は、一種のアイデアを提示するだけなので、必要に応じて独自のデザインをしてください。

<!-- en PDF p.11; unit 74 -->

## 3. . よくある質問 {#3-faqs}

<!-- en PDF p.12; unit 75 -->

### 3.1 カメラの開口部後にデバイスが切断 {#31-device-disconnected-after-opening-camera}

<!-- en PDF p.12; unit 76 -->

電源が不足しているのは、その理由です。 外部電源のUSBハブに接続してください。

## ソースの違い {#source-differences}

英語版のソースは「正0」と述べています。中国語は0よりも大きいと言いますが、ソースはすでに深度画像であり、計算は必要ありません(現在のところそのような場合はありません)。 実際のライブラリの返送契約を検証します。 以下に代替ソースコードは、組み合わせたスクリプトではなく独立した例で構成されています。

CN PDF p.8・37**

```text
# tree app/demo/rmsl/
app/demo/rmsl/
├── CMakeLists.txt
├── main.c              # rmsl_linux_demo的主程序
├── rkdrm_display.c     # ⽤于overlay直接显⽰
├── rkdrm_display.h
├── rmsl_api.h          # rmsl 主要接⼝定义
├── rmsl_ctrl.c         # rmsl 控制、查询等⽅法的实现
├── rmsl_depth.c        # 深度图转换的实现
├── rmsl_tool.c         # rmsl_tool的主程序
├── vpu_decode.c        # vpu jpeg硬件解码接⼝
└── vpu_decode.h
```

{% endraw %}
