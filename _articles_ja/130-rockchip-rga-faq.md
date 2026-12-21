---
title: RockchipRGA FAQ:バージョン、パフォーマンス、画像処理およびエラー診断
description: RockchipRGA FAQ:バージョン、パフォーマンス、画像処理およびエラー診断 — V1.1.3
excerpt: RockchipRGA FAQ:バージョン、パフォーマンス、画像処理およびエラー診断 — V1.1.3
translation_key: 130-rockchip-rga-faq
slug: 130-rockchip-rga-faq
lang: ja
date: '2026-10-23'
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
- RGA
- ライブラリー
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

ソース RK-PC-YF-404 V1.1.3、RGA1/RGA2/RGA3、リブガおよびRGAのドライバーを覆います。 カーネル、SDK/BSP、およびソースバージョン表と実際のチップに対する機能制限をチェックします。これはユニバーサルArmSoMの互換性ではありません。 プラットフォーム参照は、ArmSoMハードウェア検証なしでのみ行われます。 ソースコードのRK3566やその他測定値がArmSoMテスト結果ではありません。 中国語は中国語PDFの図を使用しています。EN/RU/DEは英語の数字を使用します。 コマンドは実行されていない例を文書化します。 デバッグチェック/チルト、周波数、キャッシュ、メモリマッピングの変更は、システムに影響を及ぼし、プラットフォーム検証後の開発者評価を必要とする場合があります。

[ArmSoM Docs](https://docs.armsom.org/)・[librga](https://github.com/airockchip/librga)

<!-- en PDF p.4 -->

## 1. . プロフィール {#1-overview}

<!-- en PDF p.4 -->

RGA ドライバーとユーザモード API ライブラリでは、RGA ハードウェアが RK プラットフォームで呼び出されるときに、OSD (On Screen Display) と GUI (Graphics User Interface) でグラフ描画加速を実現するために、一般的な問題がいくつかまとめられています。

<!-- en PDF p.5 -->

## 2. . バージョンの説明 {#2-version-description}

<!-- en PDF p.5 -->

### 2.1 ハードウェア版 {#21-hardware-version}

<!-- en PDF p.5 -->

RGAハードウェアは、RGA1、RGA2、RGA3の3つのバージョンで構成されています。 詳細なプラットフォーム情報、サポートされている機能、および制限については、Rockchip_Developer_Guide_RGA_ENのセクション紹介を参照してください。

<!-- en PDF p.5 -->

### 2.2 ソフトウェアバージョン {#22-software-version}

<!-- en PDF p.5 -->

以下は、一般的なバージョンのクエリメソッドのみです。詳細は、Rockchip_Developer_Guide_RGA_EN —リリースノート章を参照してください。

<!-- en PDF p.5 -->

#### 2.2.1 図書館 {#221-librga}

<!-- en PDF p.5 -->

API バージョン番号は、メジャー、マイナー、リビジョン、ビルドで構成されています。バージョン番号の4つのレベルは、さまざまな機能更新に対応します。バージョンクエリ より一般的なクエリメソッドは以下の通りです。

<!-- en PDF p.5 -->

```text
strings librga.so |grep rga_api |grep version
```

<!-- en PDF p.5 -->

更新バージョン バージョンが要件を満たしていないことが判明した場合、次の方法でソースコードまたはプレコンパイルされたライブラリファイルを取得できます。 github: https://github.com/airockchip/librga Zbox Cloud: https://console.zbox.filez.com/l/fuGojC (取得コード: rkrga)

<!-- en PDF p.5 -->

RGAドライバ ドライババージョン番号は、メジャー、マイナー、リビジョン、ビルドで構成されています。バージョン番号の4つのレベルは、さまざまなレベルの機能更新に対応しています。通常、HALライブラリとドライバーはリリースされたSDKでマッチングされ、バージョン検証は、リブガ内で行われます。リブガが別々に更新されると、次のエラーが発生した場合は、対応するバージョンにドライバを更新する必要があります。バージョンクエリ

<!-- en PDF p.6 -->

異なるチッププラットフォームは、デバッグノードの開口部パスが異なります。通常、次の2つのパスがあります。

<!-- en PDF p.6 -->

```text
cat /sys/kernel/debug/rkrga/driver_version
cat /proc/rkrga/driver_version
```

<!-- en PDF p.6 -->

更新バージョン バージョンが要件を満たしていないことが判明した場合、次の方法でソースコードまたはプレコンパイルされたライブラリファイルを取得できます。 Zboxクラウド:https://console.zbox.filez.com/l/7oOrKO(コード:rkrga)

<!-- en PDF p.6 -->

#### 2.2.2 バージョン対応 {#222-version-correspondence}

<!-- en PDF p.6 -->

RGA を使用する場合は、現在の動作環境が正常に動作することを確認する必要があります。以下の表では、一般的に使用される librga とドライバのバージョン間の対応を示します。

<!-- en PDF p.6 -->

| ライブラリバージョン | マッチングドライバー | ハードウェアサポート |
| --- | --- | --- |
| バージョンなし | SDK のドライバ | RGA1、RGA2 |
| 1.0.0 ~ 1.3.2 | RGA デバイスドライバ(カーネル - 4.4 以上) RGA2 デバイスドライバ(バージョンまたは v2.1.0 なし) | RGA1、RGA2 |
| > 1.4.0 | RGA のマルチコア装置ドライバー(v1.2.0 およびそれ以上) | RGA2、RGA3 |
| > 1.9.0 | RGA デバイスドライバ(kernel-4.4以上) RGA2 デバイスドライバ(バージョンまたはv2.1.0なし) RGA マルチコア デバイスドライバ(v1.2.0以上) | RGA1、RGA2、RGA3 |

<!-- en PDF p.6 -->

通常はSDKバージョンのマッチがリリースされていますが、一部のアプリケーションはより高いバージョンに依存しているためです。 librga.so 、RGAモジュール コードの更新パッケージを得るために次のBayduクラウドリンクを使用できます。 https://console.zbox.filez.com/l/mu2SOR (取得コード: rkrga) update-to- MULTI_RGA 元のドライバーがRGA装置ドライバーまたは RGA2 デバイスドライバは、この更新パッケージを使用して、ドライバーをRGAマルチコアデバイスドライバに更新し、一致するバージョンのライブラリを更新します。 MUTIL_RGA 元のドライバがRGAマルチコアデバイスドライバーの場合、このアップデートパッケージを使用して、ドライババージョンを更新し、一致するバージョンのリブガを更新します。 RGA2 元のドライバーがいつあるか RGA2 デバイスドライバは、この更新パッケージを使用して、ドライババージョンを更新し、リブガのマッチングバージョンを更新します。 RGA1

<!-- en PDF p.7 -->

元のドライバが RGA デバイス ドライバーの場合、この更新パッケージを使用して、ドライバのバージョンを更新し、一致するバージョンの librga を更新します。

<!-- en PDF p.8 -->

## 3. . デバッグ手順 {#3-debugging-instructions}

<!-- en PDF p.8 -->

### 3.1 HALログ {#31-hal-logs}

<!-- en PDF p.8 -->

#### 3.1.1 ログ スイッチ {#311-log-switch}

<!-- en PDF p.8 -->

Android の Android は、Librga が HAL ログ印刷を有効にしているかどうかを構成するために Android プロパティを使用してサポートします。: ログプリントを有効にします。

<!-- en PDF p.8 -->

```text
setprop vendor.rga.log 1
logcat -s librga
```

<!-- en PDF p.8 -->

ログレベルを設定:ログレベルは、フルプリント(0)、DEFAULT(1)、DEBUG(3)、INFO(4)、WRANING (5)、ERROR(6)に分けられます。

<!-- en PDF p.8 -->

```text
setprop vendor.rga.log_level 6
```

<!-- en PDF p.8 -->

Linux は環境変数(librga 1.9.0 以上)を設定することで HAL ログ印刷を有効に/無効化するサポートします。ログプリントを有効にします。

<!-- en PDF p.8 -->

```text
export ROCKCHIP_RGA_LOG=1
```

<!-- en PDF p.8 -->

ログレベルを設定:ログレベルは、フルプリント(0)、DEFAULT(1)、DEBUG(3)、INFO(4)、WRANING (5)、ERROR(6)に分けられます。

<!-- en PDF p.8 -->

```text
export ROCKCHIP_RGA_LOG_LEVEL=6
```

<!-- en PDF p.8 -->

#### 3.1.2 ログの説明 {#312-log-description}

<!-- en PDF p.8 -->

初期化ログ 各プロセスが librga を初めて呼び出すと、現在の API バージョン番号などの単一行とプリント情報が初期化されます。

<!-- en PDF p.9 -->

```text
E rockchiprga: rga_api version 1.9.0_[0]
```

<!-- en PDF p.9 -->

ドライババージョンがリブガバージョンに一致しない場合は、対応するエラーログが表示されます。ドライバーバージョンが下がると、互換性モードが始まり、シングルトンが初期化したときに次のログが印刷されます。この時点で、ログによって示されているバージョンにドライバを更新するか、互換性モードで実行し続けることができます。

<!-- en PDF p.9 -->

```text
librga fail to get driver version! Compatibility mode will be enabled.

29 im2d_rga_impl rga_version_below_minimun_range_user_driver(310): The driver may be
compatible, but it is best to update the driver to version 1.2.4. You can try to update the
SDK or update the <SDK>/kernel/drivers/video/rockchip/rga3 directory individually. current
version: librga 1.8.5, driver .
```

<!-- en PDF p.9 -->

libgaバージョンが低い場合、無効なパラメータに関連するエラーは、現在のlibgaバージョンが低すぎることを示すimStrError()を介して返されます。また、libaバージョンの更新が必要である必要があります。

<!-- en PDF p.9 -->

```text
Invalid parameters: invaild GraphicBuffer, can not get fd and virtual address,
```

<!-- en PDF p.9 -->

ログの実行

<!-- en PDF p.9 -->

```text
D librga  : <<<<-------- print rgaLog -------->>>>                              //The parameters passed to librga are printed as follows.
D librga  : src->hnd = 0x0 , dst->hnd = 0x0 , src1->hnd = 0x0                   //The handle passed in by the three channels (src、src1、dst).
D librga  : src: Fd = 00 , phyAddr = 0x0 , virAddr = 0xb400007431ed6040         //Parameters passed in src channel, representing DMA_FD, physical address and virtual address respectively.
D librga  : dst: Fd = 00 , phyAddr = 0x0 , virAddr = 0xb400007431b4f040         //Parameters passed in dst channel, representing DMA_FD, physical address, and virtual address respectively.
D librga  : src: Fd = -01 , buf = 0xb400007431ed6040, mmuFlag = 1, mmuType = 0  //The src channel configures the value for the type of memory passed and whether or not MMU is enabled, where the HAL selects the virtual address to pass into the driver.
D librga  : dst: Fd = -01 , buf = 0xb400007431b4f040, mmuFlag = 1, mmuType = 0  //The dst channel configures the value for the type of memory passed and whether or not MMU is enabled, where HAL selects the virtual address to pass in the driver.
E librga  : blend = 0 , perpixelAlpha = 1                                       //Blending mode and whether the image format includes an Alpha value.
D librga  : scaleMode = 0 , stretch = 0;                                        //scale mode (RGA1).
E librga  : rgaVersion = 3.200000  , ditherEn =0                                //Hardware version, Y4 Dither enabled.
D librga  : srcMmuFlag = 1 , dstMmuFlag = 1 , rotateMode = 0                    //MMU enable flag, rotation mode.
D librga  : <<<<-------- rgaReg -------->>>>                                    //Parameters configuration of the driver are printed as follows.
E librga  : render_mode=0 rotate_mode=0                                         //RGA rendering mode, rotation mode.
E librga  : src:[0,b400007431ed6040,b400007431fb7040],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0    //Memory, image parameters, format information of src channel.
E librga  : dst:[0,b400007431b4f040,b400007431c30040],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0    //Memory, image parameters, format information of dst channel.
E librga  : pat:[0,0,0],x-y[0,0],w-h[0,0],vw-vh[0,0],f=0                        //Memory, image parameters, format information of pat/src1 channel. This channel is not used in current mode, therefore the parameters are set to 0. //The following are some of the parameters that developers usually don't have to care about, which is to configure for librga different modes of the driver.
E librga  : ROP:[0,0,0],LUT[0]                                                  //ROP and LUT configuration.
E librga  : color:[0,0,0,0,0]                                                   //Colorkey configuration（max color, min color）, color-filling configuration (foreground color, background color, color-filling).
E librga  : MMU:[1,0,80000521]                                                  //MMU configuration.
E librga  : mode[0,0,0,0]                                                       //Palette、 csc、colorkey configuration.
E librga  : Full CSC : en[0]                                                    //Full csc enabled flag.
E librga  : gr_color_x [0, 0, 0]                                                // Color-filling configuration, corresponding the value of R, G, B.
```

<!-- en PDF p.10 -->

### 3.2 ドライバーデバグノード {#32-driver-debug-node}

<!-- en PDF p.10 -->

#### 3.2.1 ログ スイッチ {#321-log-switch}

<!-- en PDF p.10 -->

ノードアドレスをデバッグする 異なるSDKカーネルの構成は異なります。一般的に、RGAのデバッグノードは、次の2つのディレクトリーのいずれかまたは両方に存在します。デフォルトで有効になっているCONFIG_ROCKCHIP_RGA_DEBUG_FSコンパイルオプションでカーネルを使用してください。

<!-- en PDF p.10 -->

```text
/sys/kernel/debug
```

<!-- en PDF p.10 -->

ROCKCHIP_RGA_PROC_FSコンパイルオプションでカーネルを使う

<!-- en PDF p.10 -->

```text
/proc
```

<!-- en PDF p.10 -->

デフォルトで有効化するだけでなく、独自のプロジェクト要件に応じてカーネルコンパイルオプションを変更して、カスタムRGAデバッグノードパスを実行することもできます。

<!-- en PDF p.11 -->

#### 3.2.2 ノード名をデバッグする {#322-debug-node-name}

<!-- en PDF p.11 -->

異なるドライバのデバッグノードの名前は異なります。その後更新されたドライバでrkrgaとして統一され、rgax_debugの名前は非推奨です。

<!-- en PDF p.11 -->

| ドライバー名 | ノードパス |
| --- | --- |
| RGA装置ドライバー | rga_debug |
| RGA2 デバイスドライバ(バージョンなし) | rga2_debug |
| RGA2 デバイスドライバ(v2.1.0) | キルガ |
| RGA のマルチコア装置ドライバー | キルガ |

<!-- en PDF p.11 -->

#### 3.2.3 デバッグノード機能 {#323-debug-node-function}

<!-- en PDF p.11 -->

##### 3.2.3.1 概要 {#3231-overview}

<!-- en PDF p.11 -->

rga_debug/rga2_debug rga_debug/rga2_debug ノードは実行中のログが有効/無効化できるだけをサポートしています。 rkrga このバージョンのデバッグノードは、実行中のログ、負荷クエリ、バージョンクエリ、ハードウェア情報クエリ、およびメモリ/タスクマネージャのステータスクエリを有効/無効化するなどの機能をサポートしています。

<!-- en PDF p.11 -->

##### 3.2.3.2 ログを実行 {#3232-running-log}

<!-- en PDF p.11 -->

###### 3.2.3.2.1 ログスイッチ {#32321-log-switch}

ノード名をデバッグする

<!-- en PDF p.11 -->

| ドライバー名 | ノードパス |
| --- | --- |
| RGA装置ドライバー | rga_debug/rgaの特長 |
| RGA2装置ドライバー(無しの張力) | rga2_debug/rga2の特長 |
| RGA2 デバイスドライバ(v2.1.0) | rkrga/debug(オプション) |
| RGA のマルチコア装置ドライバー | rkrga/debug(オプション) |

<!-- en PDF p.11 -->

デバッグの説明

<!-- en PDF p.12 -->

異なるドライババージョンのログのデバッグ方法は同じで、それらはすべてrga/rga2/debugノードで動作します。 RGAマルチコアデバイスドライバーを例にとると、対応するディレクトリにあるCatノードを介して、対応する関数の説明を得ることができます。

<!-- en PDF p.12 -->

```text
/# cd /sys/kerne/debug/rkrga/
/# cat debug
REG [DIS]
MSG [DIS]
TIME [DIS]
INT [DIS]
CHECK [DIS]
STOP [DIS]

help:
 'echo reg > debug' to enable/disable register log printing.
 'echo msg > debug' to enable/disable message log printing.
 'echo time > debug' to enable/disable time log printing.
 'echo int > debug' to enable/disable interruppt log printing.
 'echo check > debug' to enable/disable check mode.
 'echo stop > debug' to enable/disable stop using hardware
```

<!-- en PDF p.12 -->

echo reg > debug:このコマンドは、RGAレジスタ設定情報の印刷を切り替えます。 開いたら、RGAレジスタの設定が印刷されます。 echo msg> debug:Thisコマンドは、RGAレジスタの上位レイヤー設定情報の印刷を切り替えます。 開いたときに、RGAレジスタに上レベルの呼び出しで渡されたパラメータが出力されます。 echo time> debug:このコマンドは、RGAタイム情報の出力を切り替えます。 開いたとき、各カーネルが自動的に実行されると、RGAが実行されているかどうかは、そのエラーが確認されます。 srcデータやdstデータをキャッシュ前にプリントログを通して問題があるかどうか確認することができます。 echo stop> debug:ThisコマンドはRGAの作業状況を切り替えます。 開いたら、rgaは直接作業せずに返します。 いくつかの特殊な例で使用されているモード。 echo int> debug:このコマンドはRGAレジスタ割込み情報の印刷を切り替えます。 開いた場合、RGAが中断された後、割込みレジスタと状態のベースが印刷されます。 エラーがエラーの場合、 GAが正常に動作するかどうかは、 GAが実行されます。

<!-- en PDF p.13 -->

ログ印刷の開口部と終了コマンドは同じです。 コマンドを入力してステート(オン/オフ)を切り替えるたびに、 コマンド(「開くxxx」または「閉じる」)を入力した後に印刷されたログを、 ネコデバッダノードまたはログ情報を介してログを確認することができます。 印刷が期待どおりにオン/オフになっているかどうかにかかわらず、 。 RGA マルチコアデバイスを例として、実行中のログ「msg」を開きます。

<!-- en PDF p.13 -->

```text
/# cd /sys/kernel/debug/rkrga/
/# cat debug
REG [DIS]
MSG [DIS]
TIME [DIS]
INT [DIS]
CHECK [DIS]
STOP [DIS]

help:
 'echo reg > debug' to enable/disable register log printing.
 'echo msg > debug' to enable/disable message log printing.
 'echo time > debug' to enable/disable time log printing.
 'echo int > debug' to enable/disable interruppt log printing.
 'echo check > debug' to enable/disable check mode.
 'echo stop > debug' to enable/disable stop using hardware
/# echo msg > debug
/# cat debug
REG [DIS]
MSG [EN]
TIME [DIS]
INT [DIS]
CHECK [DIS]
STOP [DIS]

help:
 'echo reg > debug' to enable/disable register log printing.
 'echo msg > debug' to enable/disable message log printing.
 'echo time > debug' to enable/disable time log printing.
 'echo int > debug' to enable/disable interruppt log printing.
 'echo check > debug' to enable/disable check mode.
 'echo stop > debug' to enable/disable stop using hardware
/# echo msg > debug
/# cat debug
REG [DIS]
MSG [DIS]
TIME [DIS]
INT [DIS]
CHECK [DIS]
STOP [DIS]

help:
 'echo reg > debug' to enable/disable register log printing.
 'echo msg > debug' to enable/disable message log printing.
 'echo time > debug' to enable/disable time log printing.
 'echo int > debug' to enable/disable interruppt log printing.
 'echo check > debug' to enable/disable check mode.
'echo stop > debug' to enable/disable stop using hardware
```

<!-- en PDF p.14 -->

ログの印刷:

<!-- en PDF p.14 -->

```text
/# echo reg > /sys/kerne/debug/rkrga/debug
/# dmesg -c                     //For logs opened through nodes, the printing level is KERNEL_DEBUG. You need to run the dmesg command to view the corresponding logs on the serial port or adb. [ 4802.344683] rga2: open rga2 reg!
/# echo reg > /sys/kernel/debug/rga2_debug/rga2
/# dmesg -c
[ 5096.412419] rga2: close rga2 reg!
```

<!-- en PDF p.14 -->

###### 3.2.3.2.2 ログの説明 {#32322-log-description}

RGA の問題デバッグでは、RGA ハードウェアの作業を確認するには、ログが必要です。HAL パラメータがドライバーに渡されると、次のログは対応するパラメーターを記述します。通常、デバッグ用の msg、reg、または time モードを使用します。msg モード RGA デバイスドライバ、RGA2 デバイス ドライバー

<!-- en PDF p.14 -->

```text
rga2: open rga2 test MSG!                               //Open 'msg' log printing.
rga2: cmd is RGA2_GET_VERSION                           //Get version number, which queries hardware version the first time each process calls librga.
rga2: cmd is RGA_BLIT_SYNC                              //Current working mode.
rga2: render_mode:bitblt,bitblit_mode=0,rotate_mode:0   //Render_mode: display calling interface, bitblit_mode: current blending mode（0：two-channel mode A+B->B, 1: three-channel mode A+B->C, rotate_mode: rotation angle.
rga2: src : y=0 uv=b4000072cc8bc040 v=b4000072cc99d040 aw=1280 ah=720 vw=1280 vh=720
xoff=0 yoff=0 format=RGBA8888
                                                        //Parameters of src channel of image data y:fd, uv:virtual address, v：vw * vh + uv, aw and ah：actual width and height, the actual area of image. operation, vw、vh:virtual width and height, the size of image itself, xoff、yoff: offset in the x and y directions, format：image format.
rga2: dst : y=0 uv=b4000072cc535040 v=b4000072cc616040 aw=1280 ah=720 vw=1280 vh=720
xoff=0 yoff=0 format=RGBA8888
                                                        //Parameters of dst channel of image data.
rga2: mmu : src=01 src1=00 dst=01 els=00                //MMU enabled flag，0 for close，1 for open.
rga2: alpha : flag 0 mode0=0 mode1=0                    //Configuration of blending.
rga2: blend mode is no blend                            //Blend mode.
rga2: yuv2rgb mode is 0                                 //Csc mode.
rga2: *** rga2_blit_sync proc ***
```

<!-- en PDF p.14 -->

RGA のマルチコア デバイス ドライバーの記憶マネージャーの丸太

<!-- en PDF p.15 -->

```text
rga: import buffer info:
rga_common: external: memory = 0xb400007458406000, type = virt_addr
                                                    //memory：memory value，type： memory type
rga_common: memory param: w = 1280, h = 720, f = RGBA8888(0x0), size = 0
                                                    //w/h/f：Describe the memory size in the form of image canvas, size: memory size
rga_dma_buf: iova_align size = 3686400
```

<!-- en PDF p.15 -->

求人依頼ログ

<!-- en PDF p.15 -->

```text
rga: Blit mode: request id = 192732                 //running mode and request id
rga_debugger: render_mode = 0, bitblit_mode=0, rotate_mode = 0
                                                    //render_modedisplay calling interface，bitblit_mode: current blending mode（0：two-channel mode A+B->B, 1: three-channel mode A+B->C, rotate_mode: rotation angle.
rga_debugger: src: y = 19 uv = 0 v = e1000 aw = 1280 ah = 720 vw = 1280 vh = 720
                                                    //Parameters of src channel of image data y:fd, uv:virtual address, v：vw * vh + uv, aw and ah：actual width and height, the actual area of image. operation, vw、vh:virtual width and height, the size of image itself.
rga_debugger: src: xoff = 0, yoff = 0, format = 0x0, rd_mode = 1
                                                    //, xoff、yoff: offset in the x and y directions, format：image format, rd_mode：Current channel read/write data mode（1：raster，2：FBC，3：tile 16*16）.
rga_debugger: dst: y=1a uv=0 v=e1000 aw=1280 ah=720 vw=1280 vh=720
                                                    //Parameters of dst channel of image data.
rga_debugger: dst: xoff = 0, yoff = 0, format = 0x0, rd_mode = 1
rga_debugger: mmu: mmu_flag=0 en=0                  //MMU enabled flag，0 for close，1 for open.This configuration is disabled when called with
rga_buffer_handle_t, and the driver chooses the optimal configuration.
rga_debugger: alpha: rop_mode = 0                   //alpha/ROP mode enable/disable.
rga_debugger: yuv2rgb mode is 0                     //CSC mode config
rga_debugger: set core = 0, priority = 0, in_fence_fd = -1
                                                    //set_core：user mode specified core，priority：user mode specified priority，in_fence_fd：acquire_fence fd passed by user mode.
```

<!-- en PDF p.15 -->

ハードウェアマッチングログ

<!-- en PDF p.16 -->

```text
rga_policy: start policy on core = 1
rga_policy: start policy on core = 2
rga_policy: start policy on core = 4                //Iterate over all core support cases.
rga_policy: RGA2 only support under 4G memory!      //Corresponding to the log of the reason why the core does not support.
rga_policy: optional_cores = 3                      //The current request can match the hardware core collection.
rga_policy: assign core: 1                          //The hardware core identifier bound after matching.
```

<!-- en PDF p.16 -->

ハードウェア構成のログ

<!-- en PDF p.16 -->

```text
rga3_reg: render_mode:bitblt, bitblit_mode=0, rotate_mode:0
rga3_reg: win0: y = ffc70000 uv = ffd51000 v = ffd89400 src_w = 1280 src_h = 720
rga3_reg: win0: vw = 1280 vh = 720 xoff = 0 yoff = 0 format = RGBA8888
rga3_reg: win0: dst_w = 1280, dst_h = 720, rd_mode = 0
rga3_reg: win0: rot_mode = 1, en = 1, compact = 1, endian = 0
rga3_reg: wr: y = ff8e0000 uv = ff9c1000 v = ff9f9400 vw = 1280 vh = 720
rga3_reg: wr: ovlp_xoff = 0 ovlp_yoff = 0 format = RGBA8888 rdmode = 0
rga3_reg: mmu: win0 = 00 win1 = 00 wr = 00
rga3_reg: alpha: flag 0 mode0=0 mode1=a0a
rga3_reg: blend mode is no blend
rga3_reg: yuv2rgb mode is 0
```

<!-- en PDF p.16 -->

‘reg’ モード

<!-- en PDF p.16 -->

```text
rga2: open rga2 reg!                                    //Open 'reg' log printing.
rga2: CMD_REG                                           //Configuration of command register.
rga2: 00000000 00000000 00000040 000e1040
rga2: 00119440 00000000 00000500 02cf04ff
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000040
rga2: 000e1040 00119440 00000500 02cf04ff
rga2: 00000000 00000000 0000ff00 ffffffff
rga2: 00000007 00000000 00000000 00000101
rga2: 07a80000 00000000 07a800e4 00000000
rga2: CSC_REG                                           //Configuration of full csc register.
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000000
rga2: CMD_READ_BACK_REG                                 //Read back of full command register.
rga2: 00000000 00000000 00000040 000e1040
rga2: 00119440 00000000 00000500 02cf04ff
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000040
rga2: 000e1040 00119440 00000500 02cf04ff
rga2: 00000000 00000000 0000ff00 ffffffff
rga2: 00000007 00000000 00000000 00000101
rga2: 07a80000 00000000 07a800e4 00000000
rga2: CSC_READ_BACK_REG                                 //Read back of full csc register.
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000000
```

<!-- en PDF p.17 -->

'time'モード rga2

<!-- en PDF p.17 -->

```text
rga2: sync one cmd end time 2414                    //Print the RGA. hardware time of the work,in us.
```

<!-- en PDF p.17 -->

複数rga バージョン 1.3.0 未満

<!-- en PDF p.17 -->

```text
rga3_reg: set cmd use time = 196                    //Time elapsed from start processing request to configuration register.
rga_job: hw use time = 554                          //Time-consuming from hardware startup to hardware interrupt return.
rga_job: (pid:3197) job done use time = 751         //Time-consuming from the start of processing the request to the completion of the request.
rga_job: (pid:3197) job clean use time = 933        //Time-consuming from the start of processing the request to the completion of the request resource processing.
```

<!-- en PDF p.17 -->

バージョン1.3.0以上

<!-- en PDF p.17 -->

```text
rga_mm: request[3300], get buffer_handle info cost 188 us
rga3_reg: request[3300], generate register cost time 2 us
rga3_reg: request[3300], set register cost time 301 us
rga_job: request[3300], hardware[RGA3_core0] cost time 539 us
rga_mm: request[3300], put buffer_handle info cost 153 us
rga_job: request[3300], job done total cost time 1023 us
rga_job: request[3300], job cleanup total cost time 1030 us
```

<!-- en PDF p.17 -->

##### 3.2.3.3 バージョン情報クエリ {#3233-version-information-query}

<!-- en PDF p.17 -->

現在のドライバ名とドライババージョンをクエリするには、次のコマンドを使用します。

<!-- en PDF p.17 -->

```text
/# cat driver_version
RGA multicore Device Driver: v1.2.23
```

<!-- en PDF p.18 -->

##### 3.2.3.4 クエリをロードする {#3234-load-query}

<!-- en PDF p.18 -->

RGA のロードステータスをクエリするには、次のコマンドを使用します。

<!-- en PDF p.18 -->

```text
/# cat load
num of scheduler = 3                                    //The number of hardware cores currently equipped.
================= load ==================
scheduler[0]: rga3_core0
         load = 0%                                      //Core load ratio.
-----------------------------------
scheduler[1]: rga3_core1
         load = 0%
-----------------------------------
scheduler[2]: rga2
         load = 0%
-----------------------------------
```

<!-- en PDF p.18 -->

##### 3.2.3.5 メモリマネージャのクエリ {#3235-memory-manager-query}

<!-- en PDF p.18 -->

メモリマネージャでメモリステータスを照会するには、次のコマンドを使用します。

<!-- en PDF p.18 -->

```text
/# cat mm_session
rga_mm dump:
buffer count = 3                                        //The number of buffers saved in the memory manager
===============================================================
handle = 34 refcount = 1 mm_flag = 0x2  tgid = 3210
virtual address:
         va = 0xb400007286e1c000, pages = 0x00000000ae081f65, size = 3686400
         iova = 0xffc70000, offset = 0x0, sgt = 0x00000000cc976f9e, size = 3686400, map_core = 0x1
                                                        //memory information
---------------------------------------------------------------
handle = 35 refcount = 1 mm_flag = 0x2  tgid = 3210
virtual address:
         va = 0xb400007286a95000, pages = 0x000000002f083efc, size = 3686400
         iova = 0xff8e0000, offset = 0x0, sgt = 0x0000000062bb1297, size = 3686400, map_core = 0x1
---------------------------------------------------------------
handle = 36 refcount = 1 mm_flag = 0x2  tgid = 3210
virtual address:
         va = 0xb40000728670e000, pages = 0x00000000785fef63, size = 3686400
         iova = 0xff550000, offset = 0x0, sgt = 0x00000000cdd7688d, size = 3686400, map_core = 0x1
---------------------------------------------------------------
```

<!-- en PDF p.19 -->

##### 3.2.3.6 ジョブリクエストクエリ {#3236-job-request-query}

<!-- en PDF p.19 -->

ジョブマネージャーのリクエストで次のコマンドを使用して、ジョブの状態を要求します。

<!-- en PDF p.19 -->

```text
/# cat request_manager
rga internal request dump:
request count = 1                                       //The number of job requests in the job manager.
===============================================================
------------------ request: 200073 ------------------
         set cmd num: 1, finish job: 0, failed job: 0, flags = 0x0, ref = 2
                                                        //Job request completion status.
         cmd dump:                                      //Job request information.
                 rotate_mode = 0
                 src: y = 25 uv = 0 v = e1000 aw = 1280 ah = 720 vw = 1280 vh = 720
                 src: xoff = 0, yoff = 0, format = 0x0, rd_mode = 1
                 dst: y=26 uv=0 v=e1000 aw=1280 ah=720 vw=1280 vh=720
                 dst: xoff = 0, yoff = 0, format = 0x0, rd_mode = 1
                 mmu: mmu_flag=0 en=0
                 alpha: rop_mode = 0
                 yuv2rgb mode is 0
                 set core = 0, priority = 0, in_fence_fd = -1
```

<!-- en PDF p.19 -->

##### 3.2.3.7 ハードウェア情報クエリ {#3237-hardware-information-query}

<!-- en PDF p.19 -->

下記のコマンドを使用して、現在のハードウェア情報を取り扱う:

<!-- en PDF p.19 -->

```text
/# cat hardware
===================================
rga3_core0, core 1: version: 3.0.76831                  //Parameters such as the hardware version equipped with the core and supported function options.
input range: 68x2 ~ 8176x8176
output range: 68x2 ~ 8128x8128
scale limit: 1/8 ~ 8
byte_stride_align: 16
max_byte_stride: 32768
csc: RGB2YUV 0xf YUV2RGB 0xf
feature: 0x4
mmu: RK_IOMMU
-----------------------------------
rga3_core1, core 2: version: 3.0.76831
input range: 68x2 ~ 8176x8176
output range: 68x2 ~ 8128x8128
scale limit: 1/8 ~ 8
byte_stride_align: 16
max_byte_stride: 32768
csc: RGB2YUV 0xf YUV2RGB 0xf
feature: 0x4
mmu: RK_IOMMU
-----------------------------------
rga2, core 4: version: 3.2.63318
input range: 2x2 ~ 8192x8192
output range: 2x2 ~ 4096x4096
scale limit: 1/16 ~ 16
byte_stride_align: 4
max_byte_stride: 32768
csc: RGB2YUV 0x7 YUV2RGB 0x7
feature: 0x5f
mmu: RGA_MMU
-----------------------------------
```

<!-- en PDF p.20 -->

##### 3.2.3.8 ダンプ実行データ {#3238-dump-running-data}

<!-- en PDF p.20 -->

実行中のデータをデバッグするために、次のコマンドを使用します。 デバッグノード構成を使用して、RGAデータの次の数フレームを指定したディレクトリに書き込むことができます。 このノードがなければ、現在のカーネルはデータを書き、書き込むためにカーネルをサポートしていないことを意味します。 ダンプのデータパスを設定し、ダンプ操作データが有効になっていると、このフォルダに出力されます。

<!-- en PDF p.20 -->

```text
/# echo /data/rga_image > dump_path
/# dmesg -c
rga_debugger: dump path change to: /data/rga_image
```

<!-- en PDF p.20 -->

ダンプのデータフレーム数を設定します。

<!-- en PDF p.20 -->

```text
/# echo 1 > dump_image
/# dmesg -c
rga_debugger: dump image 1

.... RGA running ....

/# dmesg -c
rga_debugger: dump image to:
/data/rga_image/1_core1_src_plane0_virt_addr_w1280_h720_RGBA8888.bin
rga_debugger: dump image to:
/data/rga_image/1_core1_dst_plane0_virt_addr_w1280_h720_RGBA8888.bin

/# ls /data/rga_image/
1_core1_dst_plane0_virt_addr_w1280_h720_RGBA8888.bin
1_core1_src_plane0_virt_addr_w1280_h720_RGBA8888.bin
                                                        //Input (src), output (dst) running image data
```

<!-- en PDF p.21 -->

## 4. Q & A {#4-q--a}

<!-- en PDF p.21 -->

Q&Aの形でRGAに関する一般的な質問を紹介します。問題がこのセクションにない場合、関連するログと予備分析情報をソートし、RGAモジュールを維持しているエンジニアのためのRedmineプラットフォームにそれを提出してください。

<!-- en PDF p.21 -->

### 4.1 パフォーマンスコンサルティング {#41-performance-consulting}

<!-- en PDF p.21 -->

Q1.1:RGAの効率性を評価する方法 A1.1: RGA がコピーを実行すると、理論時間(この関数はデータコピー評価のみをサポートしています): 1 枚の画像コピー = 幅×高さ/RGA が 1 秒 = 幅×高さ/(RGA がクロックサイクル× RGA 周波数ごとに処理できるピクセル数) で必要な時間 1920×1080のサイズの画像をコピーする理論的な消費時間 RGA (300Mに設定周波数) は: RGA1 : 1920 × 1080 / (1×300000000) = 0.06912s RGA2: 1920 × 1080 / (2×300000000) = 0.003456s RGA3: 1920 x 1080 / (4×300000000) = 0.001728s 実際の消費時間は、メモリの種類によって異なります 使用される。 メモリの高値から低域までの異なるタイプの効率は、物理的なアドレス > dma_fd > 仮想アドレスです。 システムの負荷がない場合、実際の処理時間は、理論的な時間の約1.1-1.2回であり、dma_fdの消費時間は、理論的な時間を消費する約1.3-1.5倍であり、実際の時間は理論的な時間の消費量は約1.8-2.1回であり、CPUによって大きく影響されます。 一般的に、dma_fdをメモリタイプとして使用することを推奨し、アクセシビリティと効率性のバランスが良好である。 仮想アドレスは、RGAについて学習する際に、シンプルで使いやすいメモリタイプとしてのみ使用されます。 以下は、システムがRK3566に負荷がないときに異なるRGA周波数の実際のテストデータを示しています。 試験環境:

<!-- en PDF p.22 -->

| チッププラットフォーム | RK3566 |
| --- | --- |
| システムプラットフォーム | アンドロイド 11 |
| RGAの頻度 | 300 M |
| CPUの頻度 | 1.8 の Ghz |
| GPUの頻度 | 800 M |
| DDRの頻度 | 1056 M |

<!-- en PDF p.22 -->

試験データ:

<!-- en PDF p.22 -->

| 解像度 | 記憶タイプ | 理論時間(us) | 実際の時間(us) |
| --- | --- | --- | --- |
| 1280 × 720 | グラフィックバッファ(キャッシュ) | 1,536 | 2,620 |
| 1280 × 720 | GraphicBuffer(キャッシュなし) | 1,536 | 2,050 |
| 1280 × 720 | Drm バッファ(キャッシュ) | 1,536 | 2,190 |
| 1280 × 720 | 物理アドレス(Drm) | 1,536 | 2,000 |
| 1920 × 1080 | グラフィックバッファ(キャッシュ) | 3,456 | 5,500 |
| 1920 × 1080 | GraphicBuffer(キャッシュなし) | 3,456 | 4,180 |
| 1920 × 1080 | Drm バッファ(キャッシュ) | 3,456 | 4,420 |
| 1920 × 1080 | 物理アドレス(Drm) | 3,456 | 4,100 |
| 3840 × 2160 | グラフィックバッファ(キャッシュ) | 13,824 | 21,500 |
| 3840 × 2160 | GraphicBuffer(キャッシュなし) | 13,824 | 15,850 |
| 3840 × 2160 | Drm バッファ(キャッシュ) | 13,824 | 16,800 |
| 3840 × 2160 | 物理アドレス(Drm) | 13,824 | 15,600 |

<!-- en PDF p.22 -->

Q1.2:理論式はコピーの評価方法だけを提供し、他のモードを評価する方法か。 A1.2:現在コピーの方式だけは評価の使用のために利用できます。 スケールおよびクロップのような他のモードは、より大きい決断の2つのイメージをコピーの方式に取ることによって評価することができます。それは通常スケーリングおよびクロップのサイズに従って変動します。 実際のテストのシナリオでは、そのモードが実際に示すように、DVAはそれをテストするモードの開始時間です。 実際のテストの頻度は、DDRVの実際のテストの動作速度が、それについての実際の結果の低下であるために、それをテストするモードの開始します。

<!-- en PDF p.22 -->

Q1.3:RGAが特定のシナリオで不当に実行されるのはなぜですか?デモを実行している限り2倍まで服用できますか?

<!-- en PDF p.23 -->

A1.3:RGAのバス優先度は、現在のRKプラットフォームで最も低いです。帯域幅リソースがタイトな場合、例えばISPの実行中のマルチプレックスシナリオでは、RGAは帯域幅リソース不足によりDDRにデータをタイムリーに読み書きできません。これにより、RGAの大規模な遅延と性能劣化が大幅に低下します。

<!-- en PDF p.23 -->

Q1.4:RGAの効率性は、当社の製品のニーズを満たすことができません。 改善方法は? A1.4:一部のチップ(2021年以前)の工場ファームウェアのRGA周波数は、最高周波数ではありません。 例えば、チップのRGA周波数は3399や1126など400Mまで対応可能。 RGA 周波数は、次の 2 つの方法で改善できます。コマンド (一時修正、デバイス再起動時に復元された周波数) クエリ RGA 周波数

<!-- en PDF p.23 -->

```text
cat /sys/kernel/debug/clk/clk_summary | grep rga                //Query rga frequency.
```

<!-- en PDF p.23 -->

RGA周波数の修正

<!-- en PDF p.23 -->

```text
echo 400000000 > /sys/kernel/debug/clk/aclk_rga/clk_rate        //Modify 400000000 to the needed frequency.
```

<!-- en PDF p.23 -->

RGA周波数を変更するためのdtsを修正(再起動後には周波数がまだ設定されます) 次の例では、RK3288のdtsでRGA周波数を変更する方法を示します。 ユーザーは、他のプラットフォームの対応するdtsでRGA周波数を変更することができます。

<!-- en PDF p.23 -->

```text
diff --git a/arch/arm/boot/dts/rk3288-android.dtsi b/arch/arm/boot/dts/rk3288-android.dtsi
index 02938b0..10a1dc4 100644
--- a/arch/arm/boot/dts/rk3288-android.dtsi
+++ b/arch/arm/boot/dts/rk3288-android.dtsi
@@ -450,6 +450,8 @@
        compatible = "rockchip,rga2";
        clocks = <&cru ACLK_RGA>, <&cru HCLK_RGA>, <&cru SCLK_RGA>;
        clock-names = "aclk_rga", "hclk_rga", "clk_rga";
+       assigned-clocks = <&cru ACLK_RGA>, <&cru SCLK_RGA>;
+       assigned-clock-rates = <300000000>, <300000000>;
        dma-coherent;
 };
```

<!-- en PDF p.23 -->

Q1.5:RGA のサポートは、コマンドやインターフェイスを通じて、現在の RGA ハードウェア利用(ロード)を照会しますか? A1.5:RGA マルチコア デバイス ドライバーは、ハードウェアの読み込みを監視する機能をサポートしています。詳細は、デバッグ手順を参照してください。-ドライバ デバッグノード—ノード機能のデバッグ — クエリ

<!-- en PDF p.23 -->

Q1.6:RGAが非同期モードの呼び出しは、いくつかのシナリオで同期モードよりも遅くなるのはなぜですか?

<!-- en PDF p.24 -->

A1.6:RGA デバイス ドライバー、RGA2 デバイス ドライバーは、非同期モードの識別子がオープン デバイス ノードであり、シングルトン モードでのリブガのプロセスは 1 つの fd のみを開くので、imsync() は、プロセスの非同期モードが終了するまで戻らないことを待ちます。 RGA マルチコア デバイス ドライバーはフェンス メカニズムを導入しているため、そのリクエストのリアルタイム処理のために、そのような問題はありません。

<!-- en PDF p.24 -->

Q1.7:コピー用のRGAを呼び出すために仮想アドレスを使用するときに時間を費やすと、memcpyよりも高くなります。最適化方法はありますか? A1.7:一般的には、仮想アドレスを使用してRGAを呼び出すことをお勧めしません。なぜなら、高いCPU負荷を持つシナリオでRGAを呼び出すための仮想アドレスを使用する効率は非常に低下します。 これは、RGAドライバの物理アドレスページテーブルに仮想アドレスの一部がCPUによって計算され、仮想アドレス自体は物理的なアドレスに変換されるためです。 アドレスページの表自体のプロセスは非常に時間がかかり、さらに、仮想アドレスは通常、ユーザーモードインターフェイス同期キャッシュを持っていないので、ドライバは、すべてのフレームごとにキャッシュを同期させるために仮想アドレスを強制します。 そのため、一般的には、物理的なアドレスやdma_fdを使用して、リブガを呼び出すことをお勧めします。

<!-- en PDF p.24 -->

Q1.8: RGA を呼び出すときに CPU 負荷が高いのはなぜですか? A1.8: RGA を呼び出すとき基本的な必要な CPU 負荷に加えて、次の状況では追加の CPU 負荷を引き起こす可能性があります。

<!-- en PDF p.24 -->

1)。 仮想アドレスを使用してRGAを呼び出すと、仮想アドレス自体はCPUのアクセスアドレスです。これは、CPUのクエリと計算による現在のプロセスのマッピングテーブルを介してハードウェア認識可能な離散物理的なアドレステーブルに変換する必要があるCPUのアクセスアドレスです。したがって、追加のCPU負荷が導入されます。一般的に、実際の製品シナリオで仮想アドレスを使用してRGAを呼び出すことは推奨されません。そして、ビジネスロジックが唯一のアドレスに存在する限り、RGAを呼び出すためにdma-buf fdを使用することをお勧めします。

<!-- en PDF p.24 -->

2)。 使用される仮想アドレスがキャッシュ可能であるとき、RGAのドライバーは有効なキャッシュによるハードウェア記憶アクセスの前後にキャッシュデータの同期を強制します、そしてそれはキャッシュおよび記憶を同期させるCPU負荷を高めます。 一般的なバーチャルアドレス割り当ては他のハードウェア アクセスのために設計されていないので、キャッシュを同期するためのインターフェイスがあります、それはドライバーがバーチャル アドレスのためのキャッシュの同期を強制するために必要です。

<!-- en PDF p.24 -->

3)。 dma-buf fd を使用して RGA を呼び出すと、デフォルトの割り当てられたキャッシュ可能なバッファを割り当て、カーネルの dma-buf 処理はキャッシュ同期を強制します。これにより、RGA が呼び出されるたびに重要な CPU 負荷が生じる可能性があります。 これは、キャッシュとメモリ同期によって導入された CPU 負荷によるものです。 この場合には、dma-buf をキャッシュ無効にすることで割り当てることが推奨されます。

<!-- en PDF p.24 -->

Q1.9: 8G DDRを運ぶとき、RGAの効率が4Gより悪いのはなぜですか。 A1.9:現行のRGA1/RGA2 MMUは、物理アドレスの32ビットのみをサポートしているため、4G以上のDDRを搭載したデバイスでは、メモリが4Gを超えるバッファがRGAに渡された場合、RGAドライバは、DMAインターフェイスを介してスイノポンドによって予約されたメモリに最高のアドレスをコピーし、RGAの対応するアドレスを読み取りおよび書き込みに戻します。 作業が終了したら、結果はdmaを介して前のハイターゲットアドレスにコピーされます。そのため、CPUの関与が増加し、libaの作業時間を大幅に増加させました。 RGA2 / RGA1だけを設定して、

<!-- en PDF p.25 -->

デバイスのDDRは、4 GBよりも大きいです。 RGAを呼び出してRGAの効率性を確保するときに、4 GBメモリよりも少ない使用することをお勧めします。 RGA Multicore Device ドライバーでは、アクセス制限されたメモリに swiotlb メカニズムが無効になり、呼び出し主は RGA の効率性を確保するために呼び出しの失敗を表示することにより、合理的なメモリリコールを適用するように直接通知されます。 通常、次のログを伴う: HAL ログ:

<!-- en PDF p.25 -->

```text
RgaBlit(1483) RGA_BLIT fail: Invalid argument
Failed to call RockChipRga interface, please use 'dmesg' command to view driver error log.
```

<!-- en PDF p.25 -->

ハードウェア一致の丸太:

<!-- en PDF p.25 -->

```text
rga_policy: invalid function policy                         //Indicates that there are invalid parameters, which means that no hardware can access the memory configured by the current request.
rga_job: job assign failed                                  //Failed to match hardware core
rga_job: failed to get scheduler, rga_job_commit(403)
rga_job: (pid:3524) job clean use time = 19
rga_job: request[282567] task[0] job_commit failed.
rga_job: rga request commit failed!
rga: request[282567] submit failed!
```

<!-- en PDF p.25 -->

ドライバーの踏込みログ:

<!-- en PDF p.25 -->

```text
rga_policy: start policy on core = 4
[82116.782252] rga_policy: RGA2 only support under 4G memory!
                                                            //Indicates that the currently equipped RGA2 core only supports memory within 4G. [82116.782256] rga_policy: optional_cores = 0 [82116.782258] rga_policy: invalid function policy [82116.782260] rga_policy: assign core: -1 [82116.782262] rga_job: job assign failed
```

<!-- en PDF p.25 -->

そのため、このシナリオでは、4G以内のメモリをリブガと呼ぶように適用することをお勧めします。 4Gメモリを割り当てる一般的な方法は、次のサンプルコードで見ることができます: &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_dma32_demo.cpp &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_graphicbuffer_demo.cpp

<!-- en PDF p.25 -->

Q1.10: ログに印刷されたハードウェア時間よりも API 時間が高まるのはなぜですか? Q1.10.1: 「TIME」 を実行しているログを通して、マップ/アンマップバッファがあまりにも多くの時間を要することがわかりました。 Q1.10.2: カーネルログタイムスタンプの比較では、「MSG」ログと「REG」ログのタイムスタンプ間の大きなギャップが明らかにされます。 Q1.10.3: 同じパラメータ構成は、異なるメモリアロケータを使用して、実行時間にのみ異なる結果が大きいです。

<!-- en PDF p.26 -->

A1.10: ここでの時間のかかる例外の理由は、外部バッファのメモリマッピング動作(マップ/アンマップ)によって引き起こされます。 外部バッファは、RGAドライバにマッピングされ、埋め込む必要があるため、ハードウェアが最終的に指定されたバッファにアクセスできることを確認します。 異なる割り当てに対応する基礎実装の違いは、ドライバーマップとメモリを結合するときに異なる時間消費につながることができます。API 時間の消費量がハードウェアの時間の消費よりもはるかに大きい場合のように見える状況になります。 余分時間の消費の一般的なdma-bufのアロケータはイオン、V4L2、等です。 通常、これらの違いはキャッシュの同期に関連しており、このタイプの問題は、異なる割り当てを使用する時間の消費を比較することで確認することができます。 このタイプの問題は通常、次の方法で最適化することができます。

<!-- en PDF p.26 -->

1)。地図/unmapプロセスの時間の消費の点では比較的より適度である記憶アロケータを選ぶことができます。共通のものはdma_heap、DRMおよび対応するラッパー記憶アソテーターです。 これらのメモリアシテータによって割り当てられた記憶を使用してRGAを呼び出すためのサンプルコードです。 &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_dma_demo.cpp &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_drm_demo.cpp

<!-- en PDF p.26 -->

2)。この問題に対応する呼び出しシナリオは、wrapbuffer_fd() を介して rga_buffer_t をカプセル化するか、importbuffer_fd を使用して 1 つのフレームだけを実行し、すぐに releasebuffer_handle を実行することです。 これは、バッファがすべてのフレームを変更する一時的なテストやシナリオの通常ですが、実際の製品では、繰り返しバッファの割り当てがパフォーマンスが悪いし、不当です。 一般的に、バッファプロセス全体を最適化することをお勧めします。 全体的な手順は次のとおりです。

<!-- en PDF p.26 -->

1. buffer_pool を構成し、バッファを回転バッファとして使用する割り当てを行います。実際のシナリオに従って設定されているサイズです。

<!-- en PDF p.26 -->

2. このバッファをimportbuffer_fd() で RGAにインポートし、RGAのbuffer_handleを取得します。

<!-- en PDF p.26 -->

3. 回転したbuffer_handleを使用して、RGAを呼び出して画像操作を実行し、繰り返し回転およびループします。

<!-- en PDF p.26 -->

4. このbuffer_poolのバッファが不要になった場合、releasebuffer_handle() を呼び出して、バッファのこの部分の参照を RGA で解放し、その後にバッファが解放され、破壊されるようにします。

<!-- en PDF p.26 -->

5. buffer_pool では、不要なバッファを解放します。上記のプロセス設計によると、アロケータのマップ/アンマップ動作が異常な時間消費を引き起こす場合でも、importbuffer_fd()/releasebuffer_handle() の呼び出しに収束され、実際のランタイムの各フレームにコールが影響がなくなったとしても、コールはもはや発生しません。これはメモリアロケータの実装の違いによるパフォーマンスの違いを回避するための良い方法です。

<!-- en PDF p.26 -->

3)。 メモリアステーションとビジネスプロセスが変更できないシナリオのために、時間消費の最適化は、使用されるメモリアステーションのマップ/アンマッププロセスを変更することによってのみ行うことができます。 これは非常に危険な動作であり、あなたはあなたがすべてのメモリの使用を認識していることを確実にする必要があります。 アソテータモジュールの動作を適用した後、それを赤色化して、技術的なサポートのための対応するメモリアソシエテーメンサに相談してください。

<!-- en PDF p.26 -->

Q1.11: importbuffer_fd()/importbuffer_virtualaddr() が時間消費を呼ぶのはなぜですか? なぜこの API を呼び出す必要がありますか?

<!-- en PDF p.27 -->

A1.11: このインタフェースの関連使用と指示は、ソースコードディレクトリにある「Rockchip_Developer_Guide_RGA_EN」の「概要」章で見ることができます。 「画像バッファ プリプロセッシング」は、使用説明書の「使用説明書」です。 importbuffer_xx() の機能は、外部バッファを RGA ドライバーにインポートすることです。そのため、その後のフレーム RGA 呼び出しは、buffer_handle を介してバッファへ素早くアクセスすることができます。 外部バッファをインポートするには、RGA の動作を欠かせません。 バッファと RGA 応答する作業は、RGA の動作を要する時間が必要です。

<!-- en PDF p.27 -->

Q1.12:RGAは並列操作をサポートしていますか? 複数のスレッドからRGAを呼び出すと、個々のフレームの時間を増加または倍増させるのはなぜですか? A1.12: RGA API は複数のスレッド/プロセスで並列呼び出しをサポートできますが、実際のハードウェア上で並行して画像処理を実行できるかどうかは、現在使用している RGA コアの数に依存します。 つまり、インストールしたコア数が並列タスクの最大サポート数です。 コア数を超えたタスクは、待機状態をコアがアイドル状態に入るまで入力します。 そのため、並列呼び出し数がハードウェアでサポートされている最大同時コール数を超えた場合、一部のフレームコールでは、ハードウェアがアイドルになるのを待ち受ける時間を増加させます。 具体的には、次のデバッグノード(特定の指示については、「Drive Debugging Node」セクションの「ハードウェア情報クエリ」セクションを参照してください)を介して、現在のチップのコアとサポート機能の数を得ることができます。

<!-- en PDF p.27 -->

```text
/# cat hardware
```

<!-- en PDF p.27 -->

### 4.2 機能コンサルティング {#42-functions-consulting}

<!-- en PDF p.27 -->

Q2.1:RGAのバージョンが現在のチッププラットフォームで利用可能であるか、どのような機能が利用できるかを知っていますか? A2.1:「Rockchip_Developer_Guide_RGA_EN」を参照してください。 RGAバージョンとサポート情報の概要。異なるシステムには、異なるソースコードパスがあります。 異なるSDKSのライブラリソースコードディレクトリパスは次のとおりです。 Android 7.0以降 SDK:ハードウェア/ロックチップ/librga Android 7.0 以上、SDK以下:ハードウェア/rk29/librga Linux SDK: 外部/ 外部/ 外部ディスク: GUI/Linux SDK: 外部/Linux/Linux DX/Linux などのSDK:

<!-- en PDF p.27 -->

Q2.2:ハードウェアアクセラレーションのRGAを呼び出す方法は? 参照のためのデモはありますか?

<!-- en PDF p.28 -->

A2.2:1)。API 呼び出しインターフェースについては、<Rockchip_Developer_Guide_RGA_EN> - API を参照してください。

<!-- en PDF p.28 -->

2)。デモはサンプル/ rga_im2d_demoにあります。デモは内部的にほとんどのRGA APIを実装し、対応するRGA関数をコマンドで実行します。また、RGAが何らかのシナリオで正しく機能するかをテストするためのツールとして使用できます。RGAについて初めて学習している開発者はデモを実行し、RGAの実際の機能を理解し、自分のニーズに応じて対応する機能を実装するためにパラメータを変更し、最終的にRGA独自のプロジェクトで呼び出しようとすることをお勧めします。

<!-- en PDF p.28 -->

3)。 一般的なアプリケーション用の共通サンプルコードは、 ├── allocator_demo:Memory allocator 関連サンプルコード

<!-- en PDF p.28 -->

├── alpha_demo:アルファブレンド、オーバーレイ関連サンプルコード

<!-- en PDF p.28 -->

├── async_demo:非同期モード関連サンプルコード

<!-- en PDF p.28 -->

├── config_demo:Thread のグローバル構成関連のサンプルコード

<!-- en PDF p.28 -->

├── copy_demo:画像処理、コピー関連サンプルコード

<!-- en PDF p.28 -->

├── crop_demo:画像クロッピングとスプライス関連サンプルコード

<!-- en PDF p.28 -->

├── cvtcolor_demo:画像変換、カラースペース変換関連サンプルコード

<!-- en PDF p.28 -->

├── fill_demo:画像は関連サンプルコードを埋めます

<!-- en PDF p.28 -->

├── mosaic_demo:mosaic 関連サンプルコード

<!-- en PDF p.28 -->

├── padding_demo:パディング関連サンプルコード

<!-- en PDF p.28 -->

├── resize_demo:関連サンプルコードをイメージ変更

<!-- en PDF p.28 -->

├── rop_demo:ROP関連サンプルコード

<!-- en PDF p.28 -->

└── transform_demo:画像処理関連サンプルコード

<!-- en PDF p.28 -->

Q2.3:RGAのサポート情報?Q2.3.1:RGAでサポートされているフォーマットはどのようなものですか? A2.3.1:詳細なサポート情報については、<Rockchip_Developer_Guide_RGA_EN>を参照してください。概要 - 対応するチップバージョンのRGAのフォーマットサポート情報を確認するようにサポートされているイメージフォーマット。ユーザーはクエリ文字列(RGA_INPUT_FORMAT \|RGA_OUTPUT_FORMAT)を呼び出してもよいですか?サポートされている入力および出力フォーマットを現在のハードウェアの問い合わせる。 Q2.3.2:ScalingはRGAがサポートしているか?

<!-- en PDF p.29 -->

A2.3.2:詳細なサポート情報については、<Rockchip_Developer_Guide_RGA_EN>を参照してください。 - 概要 - 対応するチップバージョンのRGAでサポートされているクエリスケーリング比への設計インデックス。ユーザーは、クエリ文字列(RGA_SCALE_LIMIT)を呼び出しても、現在のハードウェアでサポートされているスケーリング比を問い合わせることができます。 Q2.3.3:RGAでサポートされている最大解像度は? A2.3.3: 詳細なサポート情報については、<Rockchip_Developer_Guide_RGA_EN> を参照してください。 - 概要 - デザインインデックスは、対応するチップバージョンのRGAでサポートされている最大入力および出力解像度をクエリします。ユーザーは、クエリ文字列(RGA_MAX_INPUT \|RGA_MAX_OUTPUT)を呼び出すこともできます。現在のハードウェアがサポートする最大入力/出力解像度をクエリできます。 A2.3:一般的には、RGAサポートに関するご質問がある場合は、RGAサポート情報に関する詳細な説明を提供する「<Rockchip_Developer_Guide_RGA_EN」を参照してください。

<!-- en PDF p.29 -->

Q2.4:新しいバージョンのライブラリは、古いバージョンとどのように伝えるかによって異なりますか? A2.4:Among 現在のRKプラットフォームのリリースされたすべてのSDK、バージョン番号を取得できない旧バージョンのライブラリが主に配布され、バージョン番号をクエリする新しいバージョンのライブラリ。 バージョンリブガのサポートとメンテナンスは停止しています。 主な機能は、2020年11月以前にリリースされたSDKが旧バージョンのリブガに読み込まれていることです。 一部のチッププラットフォームは、6月2021(V2.5以下)前にリリースされたRK3399 Linux SDKなどの旧バージョンのリブガでもリリースされています。このバージョンのリブガは、新しいドライバに完全に適合し、色偏差、異常フォーマット、その他の問題が発生する可能性があるため、一緒に使用することをお勧めします。 新しいカーネルを使用するときは、新しいバージョンのライブラリを更新し、新しいバージョンのライブラリを使用するときに、カーネルが一致するように更新されるべきです。 サポートされているクエリバージョンのライブラリは、現在サポートとメンテナンスの主なバージョンであり、主な機能はソースディレクトリの下にim2d_apiディレクトリを追加することです。 このバージョンは、旧バージョンのリブガと統合し、IM2D API を使用するのが簡単で簡単な導入も行っています。また、IM2D ライブラリと呼ばれる。新しいバージョンのリブアは、新しい IM2D API だけでなく、RockchipRga と C_XXX インターフェイスもサポートしています。API の詳細については、<Rockchip_Developer_Guide_RGA_EN>を参照してください。 このバージョンでは、クエリ文字列(RGA_VERSION)を介してクエリーをクエリーで取得できるソフトウェア管理バージョン番号を追加します。一般的に、旧バージョンのリブガサポート情報については、依存の問題を回避するために、全体的なSDKを更新することをお勧めします。 古いドライバや新しいカーネルを持つ古いバージョンのリブガを使用するには強くお勧めしません。 特定のシナリオで明らかなエラーを引き起こす可能性があります。

<!-- en PDF p.29 -->

Q2.5:RGAに整列要件がありますか? A2.5:異なるフォーマットには、異なるアライメント要件があります。 RGAハードウェア自体は、単語の整列方法の各行のデータがフェッチされます。つまり、4バイト/ 32ビットです。 例えば、RGBAフォーマット自体には、32ビット(4×8ビット)の単一のピクセル記憶サイズがあります。そのため、アライメント要件はありません。 RGB565のフォーマットの記憶サイズは16ビット(5bit + 6bit + 5bit)です、従ってそれは2直線を必要とします;RGB888のフォーマットの貯蔵のサイズは24ビット(3の× 8bit)です、従ってフォーマットはRGAハードウェアの32bitのフェッチングの条件を満たすために4直線を必要とします;YUVのフォーマットの貯蔵は比較的特別です、独自の直線の条件は2つの直線を必要とします、Yチャネルの単一ピクセル記憶サイズは8bitです、従ってYUVのフォーマットは32ビットを合わせる4直線を必要とします RGAハードウェアの要件。 YUVフォーマットYチャンネルは、420/422に従って4つのピクセルのストレージサイズを決定するために、RGAハードウェアのフェッチング要件を満たすように、4アライメントを必要とします。 YUVフォーマットは4アライメントを必要とします。 他には、フォーマットアライメントが原則に似ています。 仕様は、

<!-- en PDF p.30 -->

質問は、幅のstride、YUVフォーマットの実際の幅と高さのアライメント要件、フォーマット自体の特性によるオフセットも2アライメントが必要です。 特定のアライメント制限については、「Rockchip_Developer_Guide_RGA_EN」を参照してください。

<!-- en PDF p.30 -->

Q2.6:RGAは、一度に複数の長方形を描画したり、複数の操作を実行したりすることができますか? RGAの作業方法は? A2.6:RGAは、ハードウェア上で順次動作させることができます。つまり、タスクの終了と次の構成が始まります。したがって、複数の長方形を一度に描画する代わりに、非同期モードは、RGAの作業をアンダーリングドライバーに構成するために使用できます。 RGAは、ドライバーが管理した作業キューで作業を格納し、順番に完了します。 そのため、上層がRGAを呼び出しる必要がある場合は、その作業を強制的に調整します。

<!-- en PDF p.30 -->

※Q2.7:RGA対応YUVフォーマットの塗りつぶし機能はありますか? A2.7:旧バージョンのリブガはYUVフォーマットに対応していません。以下の投稿サポートで、より新しいバージョンのリブガのみがサポートされます。そのような投稿がない場合は、SDKを最新バージョンにアップデートしてください。

<!-- en PDF p.30 -->

```text
commit 8c526a6bb9d0e43b293b885245bb53a3fa8ed7f9
Author: Yu Qiaowei <cerf.yu@rock-chips.com>
Date:   Wed Dec 23 10:57:28 2020 +0800

    Color fill supports YUV format as input source.

    Signed-off-by: Yu Qiaowei <cerf.yu@rock-chips.com>
    Change-Id: I0073c31d770da513f81b9b64e4c27fee2650f30b
```

<!-- en PDF p.30 -->

この機能は、出力がYUV形式に設定できる以外に、RGB値を設定することで色を埋めるRGBカラーフィラーAPIと同じです。

<!-- en PDF p.30 -->

Q2.8:RGA対応のYUYVフォーマットは? A2.8:旧バージョンのlibrga(2020年10月以前にリリースされたSDKのlibrga)は、以下の投稿サポートで、より新しいバージョンのlibga(****im2d_API**と)のみ、YUYV形式をサポートしていません。そのような投稿がない場合は、SDKを最新バージョンにアップデートしてください。

<!-- en PDF p.30 -->

```text
commit db278db815d147c0ff7a80faae0ea795ceffd341
Author: Yu Qiaowei <cerf.yu@rock-chips.com>
Date:   Tue Nov 24 19:50:17 2020 +0800

    Add support for Y4/YUV400/YUYV in imcheck().

    Signed-off-by: Yu Qiaowei <cerf.yu@rock-chips.com>
    Change-Id: I3cfea7c8bb331b65b5bc741956da47924eeda6e1
```

<!-- en PDF p.31 -->

Q2.9:RGAはグレースケール入力と出力のスケーリングをサポートしていますか? A2.9:旧バージョンのリブガ(2020年10月以前にリリースされたSDKのリブアガ)はこのフォーマットをサポートしていません。このフォーマットは、libagaの新しいバージョン1.2.2のみ(ソースディレクトリにある**im2d_API**と)のみがグレースケール入力をサポートしています。もしリブガバージョンがこれよりも低い場合は、SDKを最新バージョンにアップデートしてください。 RGAハードウェア自体はグレースケールフォーマットをサポートしていないため、ここで使用したグレースケールフォーマットはUVチャンネルなしでYUV形式として表されるRK_FORMAT_Y400です。 YUVのみYチャンネルは256オーダーグレースケールです。 YUVフォーマットなので、ここでは色域の問題に注意を払う必要があります。 CSCをYUV形式に変換すると、デフォルトはBT.601制限範囲であり、制限範囲のYチャンネルは0〜255で、CSC変換(RGB〜YUV)が出力されるとY400フォーマットで、色域空間を変換する際に、フルレンジフラグの設定に注意を払う必要があります。

<!-- en PDF p.31 -->

Q2.10:RK3399のROPコードが対応しない結果なしでRV1126で実行されるのはなぜですか? A2.10:RK3399とRV1126のRGAはRGA2-ENHANCEですが、そのサブバージョンは異なります。また、ROP機能はRV1126から切り出されています。 詳細な機能サポート情報については、サポート機能のクエリには、<Rockchip_Developer_Guide_RGA_EN> またはコールクエリ文字列(RGA_FEATURE)を参照してください。

<!-- en PDF p.31 -->

Q2.11:RGAの他の機能が正常である間、RGBおよびYUVのフォーマット変換で深刻な色の相違(tooピンクか余りに緑)のための理由は何ですか。 期待:

<!-- en PDF p.31 -->

![原本英語PDF図 — p.31](/docs/rockchip-rga-faq/assets/en-p031-figure-01.webp)

※オリジナルPDFファイル — p.31*

<!-- en PDF p.31 -->

実際の結果:

<!-- en PDF p.32 -->

![オリジナルPDFファイル — p.32](/docs/rockchip-rga-faq/assets/en-p032-figure-01.webp)

※オリジナルPDFファイル — p.32*

<!-- en PDF p.32 -->

A2.11:これは、通常、リブガとカーネル間の不一致によって引き起こされます。 詳細なバージョンの説明については、A2.4 を参照してください。 問題は通常、Githubで利用可能なリブガが11月前にリリースされたSDKで使用されます。

<!-- en PDF p.32 -->

2020. GithubのLibrgaは、古いバージョンのRGAドライバと一致しない新しいバージョンです。 ここでは、色空間に関するいくつかの構成が変更され、明らかな色の偏差を引き起こします。 この問題には2つのソリューションがあります。SDKまたはRGAドライバを更新し、ドライバと一致するリブガを維持することです。 新機能のライブラリでのみ利用可能な機能が不要な場合は、SDKで提供されるリブガを使用するだけです。

<!-- en PDF p.32 -->

Q2.12:RGAがOSDオーバーレイサブタイトルをどのように実装しますか? 期待:

<!-- en PDF p.33 -->

![オリジナルPDFファイル — p.33](/docs/rockchip-rga-faq/assets/en-p033-figure-01.webp)

※オリジナルPDFファイル — p.33*

<!-- en PDF p.33 -->

A2.12:出力がRGB形式の場合、imblend() はこれを実装するために使うことができ、通常はsrcをモード上で選択し、srcチャンネルイメージはdstチャンネルイメージにオーバーレイされます。 出力が YUV 形式の場合、** imcomposite ()** はこれを実装するために使用することができ、通常、src1 チャンネルイメージが src チャネルイメージにオーバーレイされ、その後、dst チャネルに出力されます。 この関数のブレンド原理は Porter-Duff ブレンドモデルです。 詳細については、<Rockchip_Developer_Guide_RGA_EN> - API - 画像ブレンドを参照してください。 RGA は異なる出力フォーマットの異なる構成を必要とする理由は、RGA2 には 3 つのイメージチャネルがあります。src、src1/pat、dst は、src チャネルが YUV2RGB 変換、src1/pat および dst チャネルのみ RGB2YUV 変換をサポートしています。 RGA の内部のブレンドは RGB 形式で実行する必要があります。 そのため、YUV画像にRGB画像がオーバーレイされていることを確認するためには、srcはオーバーレイ背景画像YUVとして使用する必要があります。 Src1はオーバーレイRGBフォアグラウンドイメージとして使用され、ブレンドされたRGB画像は最終的にdstチャネルによって出力されるYUV形式に変換されます。 サンプルコードを見ることができる: &lt;librga_souce_path&gt;/samples/alpha_demo/src/rga_alpha_osd_demo.cpp** &lt;librga_souce_path&gt;/samples/alpha_demo/src/rga_alpha_yuv_demo.cpp**

<!-- en PDF p.33 -->

Q2.13:RGAがYUVとRGB形式の変換を実装するために呼び出されると、なぜ明るさや数値差が現れるのでしょうか? A2.13:理由は大きく2種類に分けられます。

<!-- en PDF p.33 -->

1)。 YUV と RGB の相互変換構成が同じであるとき、一部のピクセル値はわずかに異なります(通常 1)、RGA ハードウェアが CSC 機能を実行したときにの式の精度の違いによって引き起こされます。 RGA1 および RGA2 の CSC の公式の非正常精度は 8bit であり、RGA3 は 10bit です。この場合、結果が丸められたときにいくつかの計算の正確さは ±1 エラーになります。

<!-- en PDF p.34 -->

2)。 RGB2YUV および YUV2RGB の転換のために構成される CSC モードが異なっているとき、新しい版の librga の RGB2YUV および YUV2RGB のデフォルト CSC モードは BT.601-limit _range です。 対応する color_space_mode のメンバー変数が不正確に構成されるとき、色のスペースの異なった構成は相互変換の大きい変更をもたらします。 古いバージョンのlibgaでは、RGB2YUVはデフォルトでBT.601- full_rangeであり、YUV2RGBはデフォルトではBT.709-limit_rangeです。 2種類の変換の異なる色空間構成のために、相互変換に大きな変化があります。

<!-- en PDF p.34 -->

Q2.14:空白のフォーマット変換のための色空間の設定方法? A2.14:フォーマット変換のための色のスペースを構成する空白のバージョン。

<!-- en PDF p.34 -->

1)。 新しいバージョンのlibgaでは、<Rockchip_Developer_Guide_RGA_EN> - API - Image Format変換を参照してください。モードパラメータの設定に焦点を当てます。

<!-- en PDF p.34 -->

2)。 古いバージョンの librga では、Normal/NormaRga.cpp で、そのソースコードのソースコードを yuvToRgbMode 値に変更する必要があります。対応するパラメータは以下の通りです。

<!-- en PDF p.34 -->

| フォーマット変換 | カラースペース | パラメータ |
| --- | --- | --- |
| YUV2RGB | BT.601-limit_range | yuvToRgbMode = 0x1 &lt;&lt; 0; |
| YUV2RGB | BT.601-full_range | yuvToRgbMode = 0x2 &lt;&lt; 0; |
| YUV2RGB | BT.709-limit_range | yuvToRgbMode = 0x3 &lt;&lt; 0; |
| RGB2YUV | BT.601-limit_range | yuvToRgbMode = 0x2 &lt;&lt; 4; |
| RGB2YUV | BT.601-full_range | yuvToRgbMode = 0x1 &lt;&lt; 4; |
| RGB2YUV | BT.709-limit_range | yuvToRgbMode = 0x3 &lt;&lt; 4; |

<!-- en PDF p.34 -->

Q2.15: RGA を呼び出して、アルファオーバーレイを実行しても効果がないのはなぜですか? A2.15:2つの入力画像のアルファ値が 0xFF であるかどうかを確認します。オーバーレイ中のフォアグラウンドイメージのアルファ値が 0xFF である場合、結果はフォアグラウンドイメージが背景画像を直接上書きするということです。結果は影響がないので、実際には正しい結果です。

<!-- en PDF p.34 -->

Q2.16:RGAを呼び出して、アルファオーバーレイを実行します。 フォアグラウンドイメージのアルファ値は0x0です。 なぜ結果が完全に透明ではないのですか? フォアグラウンドイメージ:(黒と白、ロックチップアルファは0x00)

<!-- en PDF p.35 -->

![オリジナルPDFファイル — p.35](/docs/rockchip-rga-faq/assets/en-p035-figure-01.webp)

※オリジナルPDFファイル — p.35*

<!-- en PDF p.35 -->

期待:

<!-- en PDF p.35 -->

![オリジナルPDFファイル — p.35](/docs/rockchip-rga-faq/assets/en-p035-figure-02.webp)

※オリジナルPDFファイル — p.35*

<!-- en PDF p.35 -->

実際の結果:

<!-- en PDF p.36 -->

![オリジナルPDF図 — p.36](/docs/rockchip-rga-faq/assets/en-p036-figure-01.webp)

※オリジナルPDFファイル — p.36*

<!-- en PDF p.36 -->

A2.16:通常の設定モードでは、デフォルトカラー値が対応するアルファ値によってあらかじめ変更されていますが、元の画像の色値が直接読み込まれているとアルファ値で事前にマルチプリマルチされていないため、imblendを呼び出すときに追加のフラグビットを追加する必要があります。 処理されたイメージの色値がアルファ値であらかじめマルチプレマルチプルされる必要はありません。 呼び出し方法の詳細については、「Rockchip_Developer_Guide_RGA_EN」を参照してください - API - 画像のブレンド。

<!-- en PDF p.36 -->

Q2.17:IM2D APIは1つのRGA呼び出しで複数の関数を実装できますか? A2.17:Yesは、<Rockchip_Developer_Guide_RGA_EN> - API - Imageプロセスを参照し、他のIM2D APIの実装を参照して、improcess()の使用を理解してください。

<!-- en PDF p.36 -->

Q2.18:RGAが画像の回転を行なうように呼び出されると、出力イメージが伸びるのか? 期待:

<!-- en PDF p.37 -->

![原本英語PDF図 — p.37](/docs/rockchip-rga-faq/assets/en-p037-figure-01.webp)

※オリジナルPDFファイル — p.37*

<!-- en PDF p.37 -->

実際の結果:

<!-- en PDF p.38 -->

![オリジナルPDF図 — p.38](/docs/rockchip-rga-faq/assets/en-p038-figure-01.webp)

※オリジナルPDFファイル — p.38*

<!-- en PDF p.38 -->

A2.18: 90°または270°を回転させると、ユーザーがスケーリングを実行するためにRGAが望まない場合は、ユーザーは画像の幅と高さを交換する必要があります。 そうでなければ、RGAドライバは、回転+スケーリングの動作にデフォルトで、結果はストレッチの効果です。

<!-- en PDF p.38 -->

Q2.19:RGB888出力スケーリング結果は、画像がスラントされ、黒い線を持っていることを示していますか? 入力(1920の× 1080):

<!-- en PDF p.38 -->

![オリジナルPDF図 — p.38](/docs/rockchip-rga-faq/assets/en-p038-figure-02.webp)

※オリジナルPDFファイル — p.38*

<!-- en PDF p.38 -->

出力(1282の× 720):

<!-- en PDF p.39 -->

![オリジナルPDFファイル — p.39](/docs/rockchip-rga-faq/assets/en-p039-figure-01.webp)

*オリジナルPDFファイル — p.39*

<!-- en PDF p.39 -->

A2.19:この問題は、RGB888のフォーマットの直線的な要件、仮想幅によって引き起こされます4つのアライメントを必要とします、構成されたイメージパラメータを確認してください。 整列要件については、Q2.5を参照してください。

<!-- en PDF p.39 -->

Q2.20:システムプロセスによっては、RGAの出力が不動であるというエラーを引き起こしているのは何か? A2.20:通常RGA例外は、この問題が発生したときに、ユーザーは問題がRGAの問題かどうかを把握する必要がある、fuzzy画面の現象を引き起こしません。 一部のシステムプロセスでは、RGA入力データが異常かどうかを確認する必要があります。fwrite() を呼び出して、メモリデータをファイルへ書き込むことができます。 RGA を呼び出す前に、ソースデータが正常かどうかを確認します。 ファイルを書く方法に精通していない場合は、コア/ rgautils.cpp ディレクトリの output_buf_data_to_file() 関数の実装を参照してください。

<!-- en PDF p.39 -->

Q2.21:RGAを呼び出して画像処理をすると、小さな黒いか緑色のストライプが現れます。理由は何ですか?

<!-- en PDF p.40 -->

![オリジナルPDFファイル — p.40](/docs/rockchip-rga-faq/assets/en-p040-figure-01.webp)

*オリジナルPDFファイル — p.40*

<!-- en PDF p.40 -->

A2.21:これは、仮想アドレスではなく、キャッシュが呼び出されるときにキャッシュを有効にするバッファによって引き起こされ、キャッシュはCPUの動作前後に同期されません。 キャッシュを同期する方法がわからない場合は、samples/allocator_demo/src/rga_allocator_dma_cache_demo.cppの使用法を参照することができます。

<!-- en PDF p.40 -->

Q2.22:同じ表示領域でRGAスケーリングを使用するときに画面ジッタを引き起こします RK3588 ?????? A2.22: 特別な設計のために RK3588 RGAコアの2種類(1つ)を装備しています。 RGA2 と2 RGA3 )、スケーリングアルゴリズムのサンプリング動作の違いがあり、画像の全体的なシフトを左上または右下に移動させます。 ディスプレイの品質が重要であるシナリオでは、アルゴリズムの違いによるジッタを避けるためにコアを指定することをお勧めします。 コアを指定するには、次のサンプルコードを参照できます。 &lt;librga_souce_path&gt;/samples/config_demo/src/rga_config_single_core_demo.cpp &lt;librga_souce_path&gt;/samples/config_demo/src/rga_config_thread_core_demo.cpp

<!-- en PDF p.40 -->

### 4.3 HALエラー {#43-hal-error}

<!-- en PDF p.40 -->

#### 4.3.1 IM2D_API エラー {#431-im2d_api-error}

<!-- en PDF p.40 -->

Q3.1.1: imcheck() のエラーに対処する方法

<!-- en PDF p.40 -->

```text
check error! Invalid parameters: dst, Error yuv not align to 2, rect[x,y,w,h] = [0, 0, 1281,
720], wstride = 1281, hstride = 720, format = 0xa00(nv12)
output support format : RGBA_8888 RGB_888 RGB_565 RGBA_4444 RGBA_5551 YUV420/YUV422
YUV420_10bit/YUV422_10bit YUYV420 YUYV422 YUV400/Y4
```

<!-- en PDF p.41 -->

A3.1.1: imcheck() API は、検証 API として機能し、リブガに渡されるデータ構造のパラメータが正しいかどうかを判断します。これは、ハードウェアの制限がトリガーされたかどうか、関数がサポートされているかどうか、などです。 IMStrError() の引数として imcheck() のエラー値を渡すことができます。 どの条件がトリガーされたか、またはどのパラメータが間違っていたかを確認するために使用できるエラーメッセージです。 このエラーは、Y1 がエラーの制限を負いません。 そのため、YUV1 は、このエラーがエラーの制限が2 です。

<!-- en PDF p.41 -->

Q3.1.2: 特定のパラメータが印刷指示にない場合、imstrError() エラープロンプトでエラーは何ですか?

<!-- en PDF p.41 -->

```text
Fatal error: Failed to call RockChipRga interface, please use 'dmesg' command to view driver
error log.
```

<!-- en PDF p.41 -->

A3.1.2:つまり、設定が im2d api の検証を通過し、バックレベルドライバーで構成されていることを意味しています。 dmesg を介してドライバーのエラーレポートを確認することができます。

<!-- en PDF p.41 -->

#### 4.3.2 RockchipRga API エラー {#432-rockchiprga-api-error}

<!-- en PDF p.41 -->

Q3.2.1:「rgaCtx=(nil)」のエラーに対処する方法? .1:1) . エラーは、API と呼ばれることで、 librga モジュールが初期化されていないことを発見し、エラーを返すことが原因となります。 現在のバージョンでは、エラーは通常、一部の古いコードによって引き起こされますが、RgaInit/RgaDeInit/c_RkRgaInit/c_RkRgaDeInit インターフェイスを使用して RGA モジュールの初期化を管理し、API の現在のバージョンで使用した単調モードが異常な DeInit の場合、エラーが発生します。 ユーザーは、コード内のInit/DeInit関連の呼び出しを削除する必要があります。

<!-- en PDF p.41 -->

2)。 このエラーは、ドライバーが正常にプローブに失敗したり、ドライバデバイスノード(/dev/rga)へのアクセスが制限されたときに報告されます。

<!-- en PDF p.41 -->

Q3.2.2:エラー「RgaBlit(1027) RGA_BLITが失敗する原因は、"RGA_COLORFILL(1027) RGA_BLITが失敗する: 」? A3.2.2:ヘッダのエラーが発生した場合、ドライバが実行できなかった後に現在のRGAタスクが返ってくることを意味します。特定の理由で、ドライバーがdmesgを介してログをチェックする必要があります。 Q3.2.2.1:「RgaBlit(1027) RGA_BLIT が失敗しました:型ライターではない」? A3.2.2.1:このエラーは通常、パラメータエラーによって引き起こされます。 仮想幅が実際の幅の合計よりも小さく、対応する方向のオフセットであるか、アライメントが要件を満たしているかどうか、スケーリング要因をチェックすることをお勧めします。 より包括的なエラー検出機構を備えたIM2D APIを使用して、開発プロジェクトが開発され、開発者にとって便利です。 Q3.2.2.2:「RgaBlit(1349) RGA_BLIT は失敗します: 悪いファイル記述子」?

<!-- en PDF p.42 -->

A3.2.2.2:このエラーは、デバイスノードに渡された現在のfdが無効であることを示しているioctlエラーです。 libgaの更新や、RGA初期化プロセスが変更されているか確認してみてください。 Q3.2.2.3:「RgaBlit(1360) RGA_BLIT 失敗:悪いアドレス」? A3.2.2.3: エラーは通常、カーネル(一般的にはアウトオブボーン)に渡されたsrc/src1/dstチャネルのメモリアドレスの問題によって引き起こされます。 「ログ取得と説明」 - このドキュメントの「ドライバデバッグノード」を参照して、ドライバーのロギングを開き、障害のあるメモリを見つけます。 Q3.2.2.4:「RgaBlit(1466) RGA BIITは失敗します:無効な引数」A3.2.2.4:このエラーは、着信パラメータが現在のチップのコア機能と制限要件を満たしていないときに報告された無効なパラメータエラーです。 現在設定したタスクパラメータがRGAコアを搭載した現在のチップの要件を満たしているかどうかを確認することを推奨します。

<!-- en PDF p.42 -->

Q3.2.3:ログエラー「err ws[100,1280,1280]」、"Error srcRect“? A3.2.3:エラーは明らかなパラメータエラーです。 "err ws"は幅のstrideパラメーターエラーを表します。 以下に示すパラメータは、[X_offeset、幅、width_stride]です。 これらは、X方向のオフセットの合計と stride の動作範囲が大きいため、エラーは 1380 よりも大きいです。

<!-- en PDF p.42 -->

```text
E librga  : err ws[100,1280,1280]                                           //Represent the width stride error.
E librga  : [RgaBlit,731]Error srcRect                                      //Represent the src channel error.
E rockchiprga: fd-vir-phy-hnd-format[0, 0xb400006eb6ea9040, 0x0, 0x0, 0]    //Input address (fd, virtual address, physical address, handle) of  corresponding src channel.
E rockchiprga: rect[100, 0, 1280, 720, 1280, 720, 1, 0]                     //Image parameters of corresponding src channel are: X direction offset, Y direction offset, width of the actual operation area, height of the actual operation area, image width (virtual width), image height (virtual height), image format, size ( parameters currently not used) respectively.
E rockchiprga: f-blend-size-rotation-col-log-mmu[0, 0, 0, 0, 0, 0, 1]       //Represents the mode configuration in the call.
E rockchiprga: fd-vir-phy-hnd-format[0, 0xb400006eb2ea6040, 0x0, 0x0, 0]    //Parameters of corresponding dst channel.
E rockchiprga: rect[0, 0, 1920, 1080, 1920, 1080, 1, 0]
E rockchiprga: f-blend-size-rotation-col-log-mmu[0, 0, 0, 0, 0, 0, 1]
E rockchiprga: This output the user parameters when rga call blit fail      //Error information.
```

<!-- en PDF p.43 -->

### 4.4カーネルエラー {#44-kernel-errors}

<!-- en PDF p.43 -->

Q4.1:「RGA2」がvma、結果=32769、pageCount = 65537を得るのに失敗した原因は? A4.1:このエラーは通常、仮想アドレスの実際のメモリサイズが必要なメモリサイズよりも小さいという事実によって引き起こされます(つまり、仮想アドレスを使用してRGAが呼び出されるとき、画像のパラメータに従って計算された現在のチャネルのイメージに必要なメモリ)。 バッファのサイズを調べるだけです。 アプリケーションとコールが一緒に実行されていないいくつかのシナリオでは、RGAを呼び出す前に画像のサイズを暗示して、問題が不足しているメモリサイズによって引き起こされるかどうかを確認することができます。 通常「rga2マップsrc0メモリが失敗しました」では、このケースに示すように、メモリの問題のチャンネルが確認できるようになり、srcチャネルはバッファサイズの実際のアプリケーションでこのエラーを引き起こしました。

<!-- en PDF p.43 -->

Q4.2:エラー「rga2_reg_init、[868] は mmu 情報エラーを設定した」の原因は何ですか? A4.2:このエラーは、通常、適用されるメモリのサイズ、Q4.1と同じであるため、物理的なアドレスページのテーブルのエラーに対する fd または仮想アドレス変換を表します。

<!-- en PDF p.43 -->

Q4.3:エラー “rga:dma_buf_get が fd[328] に失敗した場合、通常、バッファ内で例外が発生したかを指していますか? Q4.3:このエラーは、カーネルが dma のインターフェイスを通過したときに報告されます。 fd の申請プロセスを確認し、 RGA を呼び出す前に fd が利用可能な外部の liga であることを検証することをお勧めします。

<!-- en PDF p.43 -->

Q4.4:「RGA2」がpte、結果=-14、pageCount = 112」、rga2_reg_init、[868]セットmmu情報エラーの原因は? Q4.1 にaccroding を点検した後、Q4.2 はエラーが同じままです。 この場合、DRMが割り当てる物理アドレスが使用されます。 MMAP でマッピングされた仮想アドレスを経由して RGA に渡されるメモは正しいです。 A4.4:この問題は、アロケータDRM自体によって引き起こされます。 DRM自体は、ユーザモードが物理アドレスを取得することを判断します。カーネルモードは通常仮想アドレスを必要としません。そのため、バッファを割り当てると対応するkmapがリリースされます。 kmap のリリーは、仮想アドレスマッピングに影響を与えず、ユーザーモードでの使用は影響しません。 しかし、このバッファのユーザモードの仮想アドレスがRGAドライバに渡され、ドライバーは物理アドレスページの表の変換クエリを実行した場合、バッファのkmapがリリースされたため、カーネルがクラッシュし、対応するページテーブルエントリがクライドされていないか、間違ったアドレスがアクセスされます。 このシナリオでは、DRM はユーザモードが kmap を解放するために DRM を望むかどうかを把握するためのインターフェイスフラグビットを提供します。つまり、マップされた仮想アドレスをカーネルに渡しても構いません。

<!-- en PDF p.44 -->

```text
(1) drm buffer application options add ROCKCHIP_BO_ALLOC_KMAP definition.
+   /* keep kmap for cma buffer or alloc kmap for other type memory */
+   ROCKCHIP_BO_ALLOC_KMAP  = 1 << 4,
(2) When applying for drm memory, add drm buffer option ROCKCHIP_BO_ALLOC_KMAP.
    struct drm_mode_create_dumb arg;
    ...
-   arg.flags = ROCKCHIP_BO_CONTIG;
+   arg.flags = ROCKCHIP_BO_CONTIG | ROCKCHIP_BO_ALLOC_KMAP;    //ROCKCHIP_BO_ALLOC_KMAP is valid only when used together with ROCKCHIP_BO_CONTIG.
    ret = drmIoctl(drm_fd, DRM_IOCTL_MODE_CREATE_DUMB, &arg);
```

<!-- en PDF p.44 -->

カーネルが次の投稿を含むかどうかを確認し、そうでない場合はSDKを更新してください。

<!-- en PDF p.44 -->

```text
commit 1a81ee3e2d3726b9382ff2c48d08f4d837bc0143
Author: Sandy Huang <hjc@rock-chips.com>
Date:   Mon May 10 16:52:04 2021 +0800

    drm/rockchip: gem: add flag ROCKCHIP_BO_ALLOC_KMAP to assign kmap

    RGA need to access CMA buffer at kernel space, so add this flag to keep kernel
    line mapping for RGA.

    Change-Id: Ia59acee3c904a495792229a80c42f74ae34200e3
    Signed-off-by: Sandy Huang <hjc@rock-chips.com>
```

<!-- en PDF p.44 -->

Q4.5: 「RGA_MMU 未サポートメモリを4Gよりも大きい!」 エラーを解決する方法は? A4.5: このエラーは通常、HALレイヤーのエラーに相当します。

<!-- en PDF p.44 -->

```text
RgaBlit(1483) RGA_BLIT fail: Invalid argument
Failed to call RockChipRga interface, please use 'dmesg' command to view driver error log.
```

<!-- en PDF p.44 -->

このエラーは、現在設定されている画像タスクのために構成されたメモリが、現在の一致するハードウェアコアのメモリ要件を満たすことができないことを示しています。 RGAの異なるハードウェアバージョンのIOMMUには、割り当てられたメモリが対応するハードウェアの制限を超えた場合、メモリビット数の異なる要件が異なるため、このエラーが表示されます。 RGAの異なるハードウェアバージョンの制限の詳細については、<Rockchip_Developer_Guide_RGA_CN> - デザインセクションの概要を参照してください。 このエラーが発生したとき、通常、以下の手順を実行します。

<!-- en PDF p.44 -->

1. 複数のRGAを搭載したチッププラットフォーム(例えば、RK3588には2つのRGA3コアと1 RGA2コアが装備されています)、importbuffer_xxインターフェイスがハンドルを取得するために使用されていない場合、 しかし、wrapbuffer_xxインターフェイスは直接im2d apiを呼び出すのに使用されます: importbuffer_xxは、事前にRGAドライバメモリに外部メモリをマッピングするために使用されていないため、メモリが実際のタスクマッチングで対応するコアの制限を満たしていないかどうかを事前に知ることは不可能です。 そのため、高負荷のシナリオでこのエラーが発生することがあります。 外部に importbuffer_xx を使うことをお勧めします。この問題を回避するために、メモリを RGA ドライバーにインポートします。

<!-- en PDF p.45 -->

2. 複数のRGAを搭載したチッププラットフォーム(例: RK3588 装備されている2 RGA3 コアと1 RGA2 コア)、 importbuffer_xx インターフェイスはハンドルを取得するために使用されますが、問題はまだ存在します。 設定されたイメージタスクのパラメータをチェックして、機能やフォーマットがのみサポートされているかどうかを確認することができます RGA2 core(制限されたメモリアクセスのコア) が構成されます。 テイクアウト RK3588 例えば、色は機能および YUV422 /420平面フォーマットは両方 RGA2 コアはユニークな機能とフォーマットを、このシナリオでは、4G内のメモリがRGAを呼び出すために割り当てられている必要があります。 4Gメモリを割り当てる一般的な方法は、次のサンプルコードで見ることができます。 &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_dma32_demo.cpp &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_graphicbuffer_demo.cpp 他のアロケータを、例えば使用すれば mpp_buffer, v4l2_buffer, drm_buffer など、対応するアロケータが4G内のメモリ容量の限られた割当をサポートしているか確認し、対応する方法に応じてコンポジットRGAハードウェアで必要なメモリを適用するかどうかを確認してください。

<!-- en PDF p.45 -->

3. チッププラットフォームでは、RK3399、RK3568、Rk3566のみを1つのRGA(RGA2など)を運ぶだけを保有しています。チッププラットフォームには、限られたメモリアクセスを備えたコアが装備されているとき、RGAを呼び出すときにコアのメモリ要件を満たすメモリを適用する必要があります。このソリューションは、上記のシナリオ2と同じです。

<!-- en PDF p.45 -->

4. DRM、 malloc、 new などのメモリアシテータを使用してメモリの割り当てをサポートしていない場合、uboot のメモリマッピング範囲を変更することで解決することもできます。 uboot 関連の変更については、SDK のドキュメントで uboot开发文档->Chapter-8 调试手段->修改DDR容量 を参照し、メモリマッピング範囲を 0~4G メモリ領域内で制限してください。

<!-- en PDF p.45 -->

Q4.6: "rga_policy:無効な機能ポリシー"と "rga_job:ジョブアサイン失敗"エラーの原因は何ですか? A4.6: ドライバの操作ログを開いて、特定のエラーの理由を確認できます。 ドライバーの実行ログを有効にするには、実行ログの詳細な説明については、《Driver Debug Node》を参照してください。

<!-- en PDF p.45 -->

```text
/# echo msg > /sys/kerne/debug/rkrga/debug
/# dmesg       //For logs opened through nodes, the printing level is KERNEL_DEBUG. You need to run the dmesg command to view the corresponding logs on the serial port or adb. [ 4802.344683] rga2: open rga2 reg!
```

<!-- en PDF p.45 -->

デバッグノードの実行ログスイッチの状態をチェックすることで、対応する MSG ロギングスイッチがオンになっているか確認できます。

<!-- en PDF p.45 -->

```text
/# cat /sys/kerne/debug/rkrga/debug
REG [DIS]
MSG [EN]
TIME [DIS]
INT [DIS]
MM [DIS]
```

<!-- en PDF p.45 -->

実行問題のシナリオ, あなたは、実行ログに基づいてコアマッチングフェーズで対応するタスクのための特定の一致の失敗の理由を見ることができます:

<!-- en PDF p.46 -->

```text
rga_policy: start policy on core = 4
rga_policy: RGA2 only support under 4G memory! //Indicates that the current RGA2 core only supports memory within 4G.
rga_policy: optional_cores = 0
rga_policy: invalid function policy
rga_policy: assign core: -1
rga_job: job assign failed
rga_policy: start policy on core = 1
rga_policy: core = 1, break on rga_check_dst //Corresponding to the core unsupported reason log, here is the image parameter of the dst channel does not meet the current core requirements (you can check the document to confirm the core support, here core 0x1, 0x2 are RGA3 core, 0x4 is RGA2 core)
rga_policy: start policy on core = 2
rga_policy: core = 2, break on rga_check_dst //Corresponding to the log of reasons not supported by the core, same as above.
rga_policy: start policy on core = 4
rga_policy: RGA2 only support under 4G memory! //Corresponding to the reason log that the core does not support, it indicates that the reason for the current mismatch is that the core does not support memory other than 4G memory space.
  rga_policy: optional_cores = 0
rga_policy: invalid function policy
rga_policy: assign core: -1 // After traversing all cores, if there is no matching core, a matching failure error will be reported.
rga_job: job assign failed
```

<!-- en PDF p.46 -->

上記2の場合、対応するログに従って設定されたパラメータ情報を確認し、対象変更をすることができます。

<!-- en PDF p.46 -->

Q4.7:Rga:Rga errq! INT[701],STATS[1] のエラーの原因は? A4.7:RGA ハードウェア実行中に例外が発生したときに通常、この問題が発生します。メモリアウトオブバウンドや異常な構成などの例外には多くの理由があります。この問題が発生した場合は、メモリがバインド外に渡されたかどうかを確認することをお勧めしています。

<!-- en PDF p.46 -->

Q4.8:エラー「rga:Rga sync pid 1001が1タスクを待機させる」原因は? A4.8:ハードウェアのタイムアウトエラーの理由は多くあります。次のように、障害を修正できます。

<!-- en PDF p.46 -->

1)。 全体的なプロセスを確認し、他のモジュールまたはアプリケーションがバッファをロックしているか異常に占有しているか確認してください。同じバッファが他のモジュールによって異常に占有されている場合、RGAはデータを適切に読み書きできません。 200ms内で作業が完了できない場合、ドライバは例外で返し、エラーメッセージを報告します。

<!-- en PDF p.46 -->

2)。 現在のシステムの使用のDDRの帯域幅そして利用を点検して下さい。RGAのバス優先順位が低いので、DDRの負荷が十分にであるとき、RGAが200msで完了しなかったらドライバーは例外と戻り、間違いメッセージを報告します。

<!-- en PDF p.47 -->

3)。他のIPモジュールが、ISPやvpuなどのかどうかをチェックし、RGAタイムアウトエラーが発生する前にエラーが報告されていることを確認します。同じバスのハードウェアが故障している場合は、RGAは正常に動作しない場合があります。 200ms内で作業が完了できない場合、ドライバは例外で返し、エラーメッセージを報告します。

<!-- en PDF p.47 -->

4)。 現在のRGA周波数(Q1.4のRGA周波数関連操作を参照してください)を確認してください。いくつかのシナリオでは、同じバスのモジュールは、RGA周波数に影響する頻度を下げる可能性があります。 RGA周波数減少は、作業が200ms内で完了できない場合、全体的なパフォーマンス低下につながる、ドライバは例外で返し、エラーメッセージを報告します。

<!-- en PDF p.47 -->

5)。 いくつかのチップのRGAは、RGA周波数が上昇するが、電圧が、RGAの全体的なパフォーマンスが大幅に低下し、指定されたしきい値内で作業が完了することはできません。 その結果、ドライバは例外で返し、エラーメッセージを報告します。 このシナリオでは、開発者はRGA周波数を適切な周波数に変更することをお勧めしています。 オーバークロックは、全体的なチップの安定性と耐用年数に影響を及ぼすので、この動作は強くお勧めしません。

<!-- en PDF p.47 -->

6)。 ソースデータはFBCデータではないとき、対応するチャネルをFBCモードに誤って設定すると、FBCがデータをデコードしないようにし、ハードウェアのタイムアウトにもつながります。 FBC設定が存在するときにハードウェアのタイムアウトがある場合、FBCをオンにして比較して検証してみてください。

<!-- en PDF p.47 -->

7)。 上記のシナリオのいずれかでエラーが見つからない場合は、RGAタイムアウトエラーが報告された後に、ターゲットメモリにデータを書き込み、データの一部がRGAに書かれているかどうかを確認します。 一部のデータはRGAに書かれている場合、reconfirmシナリオ1〜5を見直します。 これは明らかに不十分なRGAパフォーマンスによって引き起こされます。 RGAによるターゲットメモリにデータが書かれていない場合は、対応するログ情報と関連実験を収集し、RGAメンテナンスに連絡してください。

<!-- en PDF p.47 -->

Q4.9:タイムアウトエラーが発生した場合は、「rga_job:ハードウェアが終了したが、ソフトウェアはタイムアウト!」ログを伴います。 理由は何ですか? A4.9:このログが表示された場合、現在のシステム環境の中断に責任のあるCPUコアが優先されていることを意味し、RGAドライバは、ハードウェアが半分の端で割落した後、下半のソフト割を待つようにしました。 ドライバーが設定したタイムアウトのしきい値が超過した後、ドライバーはタイムアウトエラーを報告します。 CPUを優先するアプリケーションレイヤーにリアルタイム処理が起きると、この種の状況はよくあります。これにより、ドライブデバイスが正常に動作しなくなることがあります。 CPUリソースを強制的に優先するために、リアルタイムのプロセスを使用することをお勧めします。 この問題が発生した場合は、CPUコアの中断を回避するためにCPU側からのみ最適化できます。 デバイスドライバのSoftirqsを実行できません。

<!-- en PDF p.47 -->

Q4.10: プロセスが正常に終了したときに、次のエラーメッセージの理由は何ですか? rga_mm: [tgid:500] ユーザがrga_mmを終了したときにハンドル[622]の参照を決定: [tgid:500] ユーザがA4.10を終了したときにハンドル[623]の参照を決定: これらのログが表示された場合、ID 500はRGA buffer_handle(特定のリーク623)を持っていることを示します。 一般的に、622は、次の処理が原因となります。

<!-- en PDF p.47 -->

1). importbuffer_xx() API を呼び出すと、releasebuffer_handle() はすぐに呼び出されず、RGA buffer_handle が速やかにリリースされていない。

<!-- en PDF p.48 -->

2)。同じ記憶ブロックを複数の回輸入することは、一度にreleasebuffer_handle()呼ぶだけ、従ってRGA buffer_handleの漏出に導く。

<!-- en PDF p.48 -->

3)。異常な適用出口。この場合、プロセス終了による対応後処理は行いません。原則として、これはまだreleasebuffer_handle()を輸入RGA buffer_handleの呼び出すことと等しいです。これらの問題については、コアの理由は、importbuffer_xx()とreleasebuffer_handle()がペアでは使用されていないことです。 これにより、対応するプロセスが終了したときにRGA buffer_handlesはまだインスタンスを保持します。 メモリ保護スタンドポイントから、ドライバーはこれらのバッファハンドルを破壊し、その後、対応するログをプリントして、この異常な動作に注意が必要なことを思い出させます。 Q4.11: 次のメモリ関連のエラーメッセージの理由は何ですか? rga:12491 12491 : ID[58447384]: バッファのみ 1382400 バイトのハンドル[555]から取得しますが、現在の要求は 3686400 バイト A4.11 です。 このエラーメッセージでは、現在設定されている画像パラメータは 3686400バイトのバッファサイズを必要とすることを示していますが、構成された RGA buffer_handle は 1382400バイトのバッファサイズしかありません。 そのため、現在設定されているバッファは、画像パラメータの設定の要件を満たすことができません。このタイプの問題は、importbuffer_xx() API 呼び出し時に設定されているサイズが実際の画像処理に必要なサイズに矛盾する場合に一般的に起こります。 例えば、このエラーメッセージでは、importbuffer で設定されているサイズは 1280 * 720 * 1.5 (NV12) = 1382400バイトでしたが、実際にこの buffer_handle で使用した画像パラメータは 1280 * 720 RGBA8888 で、バッファサイズを 1280 * 720 * 4 = 3686400バイト必要とされます。 この不透明度は、要件を満たしていないバッファサイズにつながり、エラーメッセージが返されるようにします。

編集ノート:ソースはV1.1.3ですが、中国語の番号RGAドライバは2.2.2で、バージョン対応は2.2.3です。英語はRGAドライバーの無数のままで、2.2.2を通信するために使用しています。ソースコードの番号付けは保持されます。中国語ソースの補足:RK3566テストテーブルは、RGA2-EHANCE(原文)、英語からなる行を別々に指定します。 一般的なデバッグトグル例は、同じ具体的な例の前に、`echo <cmd> > <节点名>`(最終プレースホルダはノード名を意味します)です。 Sourceコマンドは、/sys/kerne/と/sys/kernel/を混合し、トレーサビリティのために保持されるため、実際のデバイスノードが使用する前に検証します。デバッグやハードウェアの変更は実行されません。

{% endraw %}
