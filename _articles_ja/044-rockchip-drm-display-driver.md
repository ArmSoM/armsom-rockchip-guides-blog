---
title: 'Rockchip DRM ディスプレイ ドライバー: 完全な VOP、DCLK、およびマルチスクリーン ガイド'
description: U-Boot およびカーネル ドライバー、DTS、色域、VOP/DCLK 割り当て、マルチ ディスプレイ、タイミング、帯域幅、デバッグ、FAQ を網羅した完全な Rockchip DRM V5.9.0 リファレンス。
translation_key: 044-rockchip-drm-display-driver
slug: 044-rockchip-drm-display-driver
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products:
- Sige7
- Sige3
- Sige5
- CM5
tags:
- DRM
- VOP
- DCLK
- RK3588
- RK3576
- Linux
keywords: ArmSoMのRockchipDRM VOP DCLK RK3588 RK3576の多スクリーン
excerpt: U-Boot およびカーネル ドライバー、DTS、色域、VOP/DCLK 割り当て、マルチ ディスプレイ、タイミング、帯域幅、デバッグ、FAQ を網羅した完全な Rockchip DRM V5.9.0 リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip DRM ディスプレイ ドライバー: 完全な VOP、DCLK、およびマルチスクリーン ガイド

## ArmSoM の適用性 {#armsom-applicability}

これは、ArmSoMテストレポートではなく、ベンダープラットフォームリファレンスです。 公式のArmSoMの文書は、RK3588、Sige3をRK3568B2として識別し、Sige5/CM5はRK3576として識別します。 対応するSoCチャプターは、これらのプラットフォームを通知することができますが、ボードの実際の表示インタフェース、SDK/BSPブランチ、デバイスツリー、カーネルパッチを検証します。 ソースは、以下に示すようにLinux 4.4、4.95、5.15、6.1をカバーしています。カーネルバージョンだけでは、メインラインカーネルにはこれらのベンダーの機能が含まれていることを確立していません。 ターゲットハードウェア、レジスタ、クロック、メモリ、電圧変更が検証されていない。

出典: 中国語と英語の *Rockchip DRM ディスプレイ ドライバー開発者ガイド* は両方とも V5.9.0 を示しています。中国語の PDF は 81 ページ、英語の PDF は 87 ページあります。中国語は中国語のオリジナルに従います。英語とロシア語は英語の原文に従います。章の番号は一致していますが、表のレイアウト、用語、および例の文言は異なります。 [編集メモ](/docs/rockchip-drm-display-driver/EDITORIAL-NOTES.md) を参照してください。中国語では、55 のオリジナルの中国語 PDF 図をすべて使用します。英語とロシア語は、独立したファイルとして保存されている 55 のオリジナルの英語 PDF 図をすべて使用します。技術的以外の表紙資料、対象読者、改訂履歴は省略されています。技術バージョンと 12 章すべてが保持されます。 [ArmSoM の公式ドキュメント](https://docs.armsom.org/) に対してボードの適合性を確認してください。

> 閲覧上の注意: 以下のパラメータとログはソースの例であり、ArmSoM の測定値ではありません。ソースの不確実性には、600MHz 境界、PLL 周波数分割の文言、レイヤー割り当て数、およびファイル名が含まれます。元の技術情報は保持され、編集ノートに個別に記録されます。電圧、クロック、IOMMU、およびレジスタの変更には、ターゲット BSP およびハードウェア制限に対する検証が必要です。これらを実稼働デバイスに直接適用しないでください。

## 序文と製品版 {#preface-and-product-versions}

このガイドでは、DRM フレームワークにおける Rockchip プロセッサの VOP およびディスプレイ インターフェイスの基本的な特性、ワークフロー、および一般的な問題について説明します。その目的は、DRM ディスプレイ ドライバー フレームワークとハードウェア インターフェイスの理解を深め、一般的な問題の迅速な診断と解決を可能にすることです。

| チップ | カーネルのバージョン |
| --- | --- |
| RK3036 | Linux カーネル 4.4 以降 |
| RK312X/PX3SE | Linux カーネル 4.4 以降 |
| RK3288 | Linux カーネル 4.4 以降 |
| RK322X/RK312XH | Linux カーネル 4.4 以降 |
| RK3308 | Linux カーネル 4.4 以降 |
| RK322XH/RK332X | Linux カーネル 4.4 以降 |
| RK3326/PX30 | Linux カーネル 4.4 以降 |
| RK3368/PX5 | Linux カーネル 4.4 以降 |
| RK3399 | Linux カーネル 4.4 以降 |
| RK1808 | Linux カーネル 4.4 以降 |
| RV1109/RV1126 | Linuxカーネル4.19以降 |
| RK356X | Linuxカーネル4.19以降 |
| RK3588 | Linuxカーネル5.10以降 |
| RV1103/RV1106 | Linuxカーネル5.10以降 |
| RK3528 | Linuxカーネル4.19以降 |
| RK3562 | Linuxカーネル5.10以降 |
| RK3576 | Linux カーネル 6.1 以降 |
| RK3506 | Linux カーネル 6.1 以降 |
| RV1126B | Linux カーネル 6.1 以降 |

## 1. . Rockchipプラットフォーム表示サブシステム(DSS)の概要 {#1-overview-of-rockchip-platform-display-sub-system-dss}

ディスプレイサブシステムは、Rockchipプラットフォーム上に表示出力に関連するソフトウェアおよびハードウェアシステムに関する一般的な用語です。 これは、VOP(RK3188やRK3066などの古いプラットフォームのLCDC)、およびRGB、BT1120、BT656、I80(MCUディスプレイインターフェイス)、LVDS、MIPI DSI、EPD、DP、HDMI、およびソフトウェアドライバなどの信号出力モジュールが含まれます。

ディスプレイ システム全体のハードウェア フレームワークを次の図に示します。

![ソース図: 1. Rockchipプラットフォーム表示サブシステム(DSS)の概要、PDF p 七五三十七](/docs/rockchip-drm-display-driver/assets/en-p7-X148.webp)

VOP 1.0 ディスプレイ サブシステム アーキテクチャ

![ソース図: 1. Rockchipプラットフォーム表示サブシステム(DSS)の概要、PDF p 七五三十七](/docs/rockchip-drm-display-driver/assets/en-p7-X150.webp)

VOP 2.0 ディスプレイ サブシステム アーキテクチャ

上記の DSS ブロック図からわかるように、ディスプレイ パス全体の最後には、RGA、GPU、および VPU で構成されるディスプレイ グラフィックス アクセラレーション モジュールがあります。これらは、画像処理に最適化されたハードウェア IP であり、画像の生成とさらなる処理を効率的に行うことができます (たとえば、GPU は OpenGL 機能による画像レンダリング機能を提供し、RGA は画像データのズーム、回転、合成などの 2D 処理を実行でき、VPU はビデオ デコードを効率的に実行できます)。これにより、CPU の負荷が軽減されます。

これらの画像加速モジュールによって処理されたデータは DDR に保存され、VOP によって読み取られます。アプリケーション要件に応じてアルファオーバーレイ、色空間変換、ガンマ補正、HDR変換などの処理を行った後、対応するディスプレイインターフェイスモジュール（HDMI/DP/DSI/RGB/LVDS）に送信されます。これらのインターフェイス モジュールは、受信したデータをそれぞれのプロトコルに準拠するデータ ストリームに変換し、ディスプレイまたは画面に送信して、エンドユーザーに表示します。

現在、Rockchip プラットフォームには、VOP 1.0 と VOP 2.0 の 2 つの VOP アーキテクチャがあります。それらの主な違いは、複数のディスプレイをサポートする方法です。 VOP 1.0 は複数の VOP を使用してマルチ画面表示を実現します。つまり、通常の場合、1 つの VOP は同時に 1 つの独立した表示タイミングしか出力できず、1 つの画面を駆動して独立したコンテンツを表示します。 2 画面表示が必要な場合は、2 つの VOP が必要です。したがって、RK3288、RK3399、PX30 などのデュアル スクリーン ディスプレイをサポートするプラットフォームには、2 つの独立した VOP があります。

VOP 2.0 は統合ディスプレイ アーキテクチャを採用しています。つまり、SOC 全体には VOP が 1 つだけありますが、VOP の後端には複数の独立したビデオ ポート (VP と略称) 出力インターフェイスがあります。これらの VP は同時に独立して動作し、独立した表示タイミングを出力できます。たとえば、上記の VOP 2.0 のブロック図では、3 つの VP を使用して、3 画面の異なる表示を同時に実現できます。

どのチップが VOP 1.0 アーキテクチャを採用し、どのチップが VOP 2.0 アーキテクチャを採用しているかを知りたい場合は、後述の「ディスプレイ機能」の章の内容を参照してください。

## 2. . DRMの概要 {#2-overview-of-drm}

DRM は、表示出力、バッファ割り当て、およびフレームバッファリングを管理するダイレクトレンダリングマネージャの略です。対応する userspace ライブラリは libdrm です。 libdrm ライブラリは、一連のフレンドリーなコントロールカプセル化を提供し、ユーザーが簡単に表示を制御し、バッファに適用できるようにします。 DRM のデバイスノードは、X が 0-15 から値である「/dev/dri/cardX」であり、 /dev/dri/card0 はデフォルトで使用されます。

Linux 4.4 カーネル以降、Rockchip プラットフォーム上のディスプレイ ドライバーはすべて DRM ディスプレイ フレームワークに切り替わりました。

システムでは複数のDRMデバイスが存在し、これらのデバイスによって生成されるデバイスノード/dev/dri/cardXが固定されていないことを指摘すべきです。DRMドライバのロード順に関連しています。

たとえば、現在の Rockchip プラットフォームでは、ディスプレイ サブシステムと NPU ドライバーの両方が DRM フレームワークを使用しています。したがって、ほとんどの場合、システム上には /dev/dri/card0 と /dev/dri/card1 という 2 つのデバイス ノードが表示されます。ただし、card0、card1、およびディスプレイ サブシステムと NPU の間には固定された対応関係はありません。通常、最初にロードされたドライバーがcard0として登録されます。

アプリケーションが DRM ディスプレイ デバイスを開く必要がある場合、 /dev/dri/card0 または /dev/dri/card1 を開いた後、アプリケーションはデバイスがディスプレイ デバイスであるかどうかをさらに判断する必要があります。 Rockchip プラットフォームには現在 2 つの方法があります。

1. libdrmが提供するdrmIsKMS(int fd) APIを使用して、オープンデバイスを確認し、デバイスがディスプレイ機能をサポートするかどうかを決定します。 NPUデバイスは表示機能をサポートしていません。

2. libdrmが提供するdrmOpen(「ロックチップ」、NULL)を使用して、ロックチップドラムドライバーを強制的に開く。

### 2.1 基本概念 {#21-basic-concepts}

ディスプレイ パス上のさまざまなハードウェア モジュールの管理を容易にするために、DRM では次の概念が定義されています。

| 基本コンセプト | 説明 |
| --- | --- |
| CRTC | コントローラーを表示します。 ロックチッププラットフォームでは、SOC内部VOP(一部の文書のLCDC)モジュールまたはVOP2の動画ポートの抽象化です。 |
| 飛行機 | レイヤー。 Rockchip プラットフォームでは、SOC 内部 VOP (LCDC) モジュールの Win 層の抽象化です。 |
| エンコーダ | 出力コンバーター、RGB、LVDS、DSI、eDP、DP、HDMI、CVBS、VGAのような表示インターフェイスを参照すること |
| コネクタ | エンコーダーとパネル間のインターフェース部分 |
| 橋 | ブリッジ装置、一般にDSI2HDMIの転換の破片のようなエンコーダーの後で接続される転換の破片を登録するのに使用される |
| パネル | 一般に、さまざまな LCD ディスプレイ デバイスを抽象化した画面を指します。 |
| GEM | ION、DMA BUFFER と同様の、DRM に基づくバッファ管理と割り当て |

### 2.2 表示パス {#22-display-path}

![出典図:2.2 展示パス、PDF p 日 時 分](/docs/rockchip-drm-display-driver/assets/en-p9-X162.webp)

### 2.3 DRM ドライバーと libdrm の間の対話プロセス {#23-interaction-process-between-drm-driver-and-libdrm}

![出典図:DRMドライバーとlibdrmの2.3インタラクションプロセス。 PDF p。 日 時 分](/docs/rockchip-drm-display-driver/assets/en-p10-X166.webp)

## 3. . ソフトウェアドライバ {#3-software-drivers}

### 3.1 U-Boot ドライバー {#31-u-boot-driver}

U-Boot のディスプレイ ドライバーは主に、起動ロゴ表示と充電インターフェイス表示の 2 つの機能を提供します。

Rockchip プラットフォームでは、ブート ロゴは通常、U-Boot ロゴの表示とカーネル ロゴの表示の 2 段階に分かれています。

![出典図:3.1 Uボットドライバ、PDF p。 日 時 分](/docs/rockchip-drm-display-driver/assets/en-p10-X167.webp)

デフォルトの U-Boot ロゴ

![出典図:3.1 Uボットドライバ、PDF p。 日 時 時](/docs/rockchip-drm-display-driver/assets/en-p11-X173.webp)

デフォルトのカーネルロゴ

これらの2つのロゴは、デフォルトでLinuxカーネルのルートディレクトリ(logo.bmpとlogo_kernel.bmp)に配置されます。 Linuxカーネルがコンパイルされると、resource.imgにパッケージ化され、Boot.imgにパッケージされます。

U-Boot が起動すると、これら 2 つのファイルがメモリにロードされます。 U-Boot ロゴは U-Boot 段階で表示され、メモリ内のカーネル ロゴのアドレスは U-Boot によって Linux カーネルに渡され、Linux カーネルの drm ドライバーの初期化段階で表示されます。

#### 3.1.1 ドライバーディレクトリ {#311-driver-directory}

```text
drivers/video/drm/
```

#### 3.1.2 ドライバーファイル {#312-driver-files}

| ドライバー | ファイル |
| --- | --- |
| コアコア | rockchip_display.c rockchip_crtc.c rockchip_connector.c rockchip_phy.c rockchip_panel.c rockchip_bridge.c |
| VOP | rockchip_vop.c rockchip_vop_reg.c rockchip_vop2.c rockchip_vop2_reg.c |
| RGB | rockchip_rgb.c inno_video_combo_phy.c |
| LVDS | rockchip_lvds.c inno_video_combo_phy.c |
| MIPI-DSI | drm_mipi_dsi.c dw_mipi_dsi2.c inno_mipi_phy.c inno_video_combo_phy.c samsung_mipi_dcphy.c |
| eDP | rockchip_analogix_dp.c rockchip_analogix_dp_reg.c |
| HDMI | dw_hdmi.c rockchip_dw_hdmi.c rockchip-inno-hdmi-phy.c inno_hdmi.c dw_hdmi_qp.c rockchip_dw_hdmi_qp.c phy-rockchip-samsung-hdptx-hdmi.c |
| TVE /CVBS | rockchip_drm_tve.c |
| DP | dw-dp.c drm_dp_helper.c phy-rockchip-usbdp.c |

上記のドライバー ファイルは、さまざまな U-Boot バージョンで若干調整される場合がありますが、ほとんどのドライバー ファイルとフレームワーク部分は基本的に変更されていません。参照時に実際の状況に応じて調整できます。

#### 3.1.3 インターフェースの説明 {#313-interface-description}

1 円 U ボットロゴの表示

```text
void rockchip_show_logo(void)
```

2\。指定された bmp 画像を表示します。現在、主に充電ロゴを表示するために使用されます。

```text
void rockchip_show_bmp(const char *bmp)
```

3\。 dtb ファイルを変更して、U-Boot で決定されたいくつかの変数 (サイズ、アドレス、形式、出力など) をカーネルに渡します。

スキャンタイミング、カーネルロゴのオーバースキャン設定など。

```text
void rockchip_display_fixup(void *blob)
```

#### 3.1.4 ロゴ表示アプリケーションの説明 {#314-logo-display-application-description}

1 円 U ボットロゴを有効にする

ロゴは、対応するディスプレイインターフェースの route_xxx ノードが Linux カーネル dts (U-Boot ディスプレイ モジュールと Linux カーネルが同じ dtb を共有) で制御されます。 ここでは、xxx は dsi, edp, hdmi, lvds となります。 具体的には、dts のキーワードのルートを検索してください。

MIPI DSI0 を例にとり、対応するボードレベルの dts ファイル内の route_dsi0 ノードを見つけて "okay" にステータスを設定します。

```text
&route_dsi0 {
     status = "okay";
     connect = <&vp3_out_dsi0>;
};
```

connect 属性については、後の「DTS 構成」の章の詳細な説明を参照します。

. . U-Bootロゴをフルスクリーン表示するように構成

デフォルトでは、ロゴは中央に配置されます。全画面表示が必要な場合は、対応するインターフェースのルートノードを変更してください。

例えば、DSI0フルスクリーンにロゴ出力を表示する必要がある場合は、route_dis0のモード属性を「フルスクリーン」に変更します。

![出典図: 3.1.4 ロゴ表示アプリケーションの説明; PDF p. 日 時 分](/docs/rockchip-drm-display-driver/assets/en-p13-X187.webp)

3\. . ロゴの映像の条件

U-Boot ロゴと Linux カーネル ロゴの解像度は同じです。 VOP 仮想幅はワード単位であるため、解像度の幅は 4 ピクセルに揃える必要があります。 4 ピクセルに揃えられておらず、全画面表示する必要がある画面の場合、画像を 4 ピクセルまで揃えることができ、同時に logo,mode = "fullscreen" を設定します。

8 ビット、16 ビット、24 ビット、および 32 ビットの bmp 画像のみがサポートされています。

U-BootロゴとLinuxカーネルのロゴは、ロゴが同時に有効になっている必要があります。つまり、両方のロゴ.bmpとlogo_kernel.bmpが提供されなければなりません。

4 円 ブートログの確認

ロゴ機能が有効になっており、正常に動作している場合は、U-Boot 段階で次のようなログが表示されます。

```text
Rockchip UBOOT DRM driver version: v1.0.1
vp0 have layer nr:2[0 2 ], primary plane: 2
vp1 have layer nr:2[1 3 ], primary plane: 3
vp2 have layer nr:2[6 8 ], primary plane: 8
vp3 have layer nr:2[7 9 ], primary plane: 9
Using display timing dts
dsi@fde20000: detailed mode clock 132000 kHz, flags[a]
  H: 1080 1095 1099 1129
  V: 1920 1935 1937 1952
bus_format: 100e
VOP update mode to: 1080x1920p0, type: MIPI0 for VP3
VOP VP3 enable Esmart3[654x270->654x270@213x825] fmt[2] addr[0xedf04000]
final DSI-Link bandwidth: 880000 Kbps x 4
......
hdmi_select_link_config use tmds mode
mode:1920x1080 bus_format:0x100a
hdmi@fde80000: detailed mode clock 148500 kHz, flags[5]
  H: 1920 2008 2052 2200
  V: 1080 1084 1089 1125
bus_format: 100a
VOP update mode to: 1920x1080p0, type: HDMI0 for VP0
......
VOP VP0 enable Esmart0[654x270->654x270@633x405] fmt[2] addr[0xedf04000]
......
CLK: (uboot. arm: enter 1200000 KHz, init 1200000 KHz, kernel 0N/A)
```

VP0とVP3の両方にロゴが表示されることがわかります。

VP0の表示決断は1920 x 1080であり、表示インターフェイスはHDMIです。

VP3の表示決断は1080 x 1920であり、表示インターフェイスはMIPI DSIです。

表示されるロゴのサイズは654×270です。

5 円 固定角度でロゴを回転させる方法

ポートレートやランドスケープスクリーンの理由により、表示用の特定の角度でロゴを回転させたい場合は、PC上で回転して新しい画像として保存し、カーネルプロジェクトでlog.bmpとkernel_logo.bmpを置き換えることができます。

6 円 分割モードロゴ表示

分割モードは、 1 つの crtc が 2 つのコネクタに接続されていることを意味し、2 つの画面を接続します。左と右画面が異なるコンテンツを表示し、完全なイメージにスプライスされる場合は、左と右画面の写真を PC にスプライスして、それらを完全なイメージとして保存し、カーネルプロジェクトで logo.bmp と kernel_logo.bmp を置き換えます。

. . 一つの画像だけを表示する方法

ubootとカーネルのステージ中に1枚の画像だけを表示したい場合は、logo.bmpとkernel_logo.bmpは同じ画像を使用して、または「ロゴ、uboot」と「ロゴ、kernel」の属性をdtsファイルのルートノードの下に同じ画像に使用できます。

8 円 4K解像度ロゴ表示機能をサポートする方法

各プラットフォームのdefconfigでは4Kロゴピクチャの通常表示をサポートできません。シリアル ポートには次のようなログが記録されます。

```text
......
bmp[logo.bmp] size[23MB] is over the limitation MAX_IMAGE_BYTES[8MB]
failed to display uboot logo
CLK: (uboot. arm: enter 1008000 KHz, init 1008000 KHz, kernel 0N/A)
 bpll 816000 KHz
 lpll 816000 KHz
......
```

たとえば、RK3576プラットフォームを利用するには、以下の変更が必要です。

```text
diff --git a/drivers/video/drm/rockchip_display.c b/drivers/video/drm/rockchip_display.c
index b1773ba6942..d1606db1ba5 100644
--- a/drivers/video/drm/rockchip_display.c
+++ b/drivers/video/drm/rockchip_display.c
@@ -52,7 +52,7 @@
#define RK_BLK_SIZE 512
#define BMP_PROCESSED_FLAG 8399
#define BYTES_PER_PIXEL sizeof(uint32_t)
-#define MAX_IMAGE_BYTES (8 * 1024 * 1024)
+#define MAX_IMAGE_BYTES (32 * 1024 * 1024)
DECLARE_GLOBAL_DATA_PTR;
static LIST_HEAD(rockchip_display_list);
diff --git a/include/configs/rk3576_common.h b/include/configs/rk3576_common.h
index 16abba314c5..b4a8ec3b898 100644
--- a/include/configs/rk3576_common.h
+++ b/include/configs/rk3576_common.h
@@ -22,7 +22,7 @@
#endif
#define CONFIG_SPL_LOAD_FIT_ADDRESS 0x42000000

-#define CONFIG_SYS_MALLOC_LEN (32 << 20)
+#define CONFIG_SYS_MALLOC_LEN (32 << 21)
#define CONFIG_SYS_CBSIZE 1024
#ifdef CONFIG_SUPPORT_USBPLUG
```

設定項目CONFIG_DRM_MEM_RESERVED_SIZE_MBYTESは64 MBに修正する必要があります。

上記の変更の理由は次のとおりです。

(1) メモリ職業とデフォルトパラメータのパーティションテーブルの設定を考慮して、BMPロゴ画像が大きすぎる使用は推奨されません。そのため、MAX_IMAGE_BYTESは8 MBに制限されています。このサイズよりも大きい画像の場合、BI_RLE4/BI_RLE8形式のBMP画像をお勧めします。

(2) 一般的な4K BI_RGB 24bpp BMP画像のサイズは、24 MBについてです。各プラットフォームのデフォルト malloc ヒープサイズは通常 32 MB であり、BMP のデコード関連機能はメモリに適用できない可能性があります。

(3) U-Bootロゴからカーネルロゴ表示へのスムーズな移行を確保するために、2つのロゴ画像は通常、同じ解像度とフォーマットを持っています。このようにして、ロゴ表示機能(CONFIG_DRM_MEM_RESERVED_SIZE_MBYTESによって決定される)のために予約されたメモリ領域サイズは、32 MBはデフォルトでは使用できません)十分ではありません。

9 円 異なる画面の表示の異なるコンテンツを作成する方法

次の方法を参照して、新しい画像をresource.img にパックし、対応する dts ファイルを変更します。

```text
--- a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
@@ -854,7 +854,7 @@ &display_subsystem {
     route {
         route_dp1: route-dp1 {
              status = "disabled";
-             logo,uboot = "logo.bmp";
+             logo,uboot = "logo_new.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
--- a/scripts/mkimg
+++ b/scripts/mkimg
+LOGO_NEW_PATH=${srctree}/logo_new.bmp
+[ -f ${LOGO_NEW_PATH} ] && LOGO_NEW=logo_new.bmp
+
LOGO_KERNEL_PATH=${srctree}/logo_kernel.bmp
[ -f ${LOGO_KERNEL_PATH} ] && LOGO_KERNEL=logo_kernel.bmp
@@ -233,6 +236,9 @@ if [ -x ${srctree}/scripts/bmpconvert ]; then
     if [ -f ${LOGO_PATH} ]; then
         ${srctree}/scripts/bmpconvert ${LOGO_PATH};
     fi
+    if [ -f ${LOGO_NEW_PATH} ]; then
+        ${srctree}/scripts/bmpconvert ${LOGO_NEW_PATH};
+    fi
@@ -242,12 +248,15 @@ if [ "${srctree}" != "${objtree}" ]; then
     if [ -f ${LOGO_PATH} ]; then
         cp -a ${LOGO_PATH} ${objtree}/;
     fi
+    if [ -f ${LOGO_NEW_PATH} ]; then
+        cp -a ${LOGO_NEW_PATH} ${objtree}/;
+    fi
fi
-scripts/resource_tool ${DTB_PATH} ${LOGO} ${LOGO_KERNEL} >/dev/null
-echo " Image: resource.img (with ${DTB} ${LOGO} ${LOGO_KERNEL}) is ready"
+scripts/resource_tool ${DTB_PATH} ${LOGO} ${LOGO_NEW} ${LOGO_KERNEL} >/dev/null
+echo " Image: resource.img (with ${DTB} ${LOGO} ${LOGO_NEW} ${LOGO_KERNEL}) is ready"
```

#### 3.1.5 ビデオコンソールアプリケーションの説明 {#315-video-console-application-description}

この機能は、U-Boot 起動ログとコマンドライン インターフェイスを画面またはモニターに表示するために使用されます。 《U-Boot ドライバー》の章では、ロゴ表示機能が U-Boot ロゴとカーネル ロゴの 2 段階に分かれていると述べられています。ビデオ コンソール機能を有効にすると、U-Boot ロゴの表示がビデオ コンソールのテキスト表示に置き換えられますが、カーネル ロゴは通常どおり表示されます。

DTS 設定: U-Boot 表示機能を有効にするには、《ロゴ表示アプリケーションの説明》のステップ 1 の DTS 設定の説明を参照してください。

defconfig 構成:

ビデオ コンソール設定を有効にします。

```text
/* enable the video console */
CONFIG_ROCKCHIP_VIDCONSOLE=y
```

ビデオ コンソールの解像度と BPP (ピクセルあたりのビット数) を設定します。 1920x1080 16bpp を例として挙げます。

```text
/* the resolution of the video console */
CONFIG_ROCKCHIP_VIDCONSOLE_WIDTH=1920
CONFIG_ROCKCHIP_VIDCONSOLE_HEIGHT=1080

/* the bits per pixel the of video console */
CONFIG_ROCKCHIP_VIDCONSOLE_BPP32 is not set
CONFIG_ROCKCHIP_VIDCONSOLE_BPP16=y
CONFIG_ROCKCHIP_VIDCONSOLE_BPP8 is not set
```

指定しない場合、デフォルトの水平解像度は、各表示パス内の対応する画面またはモニターの水平解像度の最小値であり、垂直解像度もそれらの垂直解像度の最小値です。これは、デフォルトのフレームバッファ サイズを確実に最小化するためです。

RK3588を例にとり、VP0 HDMI0の出力解像度は1920x1080で、VP3 DSI0の出力解像度は1080x1920で、この時点でのビデオコンソールのデフォルト解像度は1080x1080です。

指定しない場合、BPP はデフォルトで 32 になります。

ビデオ コンソールのフレームバッファ サイズを設定します。計算式は次のとおりです。

`size = width × height × bpp / (8 × 1024 × 1024)`

1920x1080 32bpp の構成を例にします。

`size = 1920 × 1080 × 32 / (8 × 1024 × 1024) = 8 MB`

```text
/* the framebuffer size of video console */
CONFIG_ROCKCHIP_VIDCONSOLE_MEM_RESERVED_SIZE_MBYTES=8
```

指定しない場合、デフォルトのフレームバッファ サイズは 16M です。ビデオ コンソールに必要なフレームバッファ サイズ (例として 3840x2160 32bpp) がデフォルト値を超えると、次のようなエラー メッセージが表示され、U-Boot ロゴ表示に戻ります。

```text
......
video console fb size [33177600 Bytes] is over reserved [16777216 Bytes], then back to show uboot logo
......
```

#### 3.1.6 U-Boot ロゴから Linux カーネル ロゴへの移行中に発生する画面のちらつきまたは表示されない問題の分析 {#316-analyze-the-screen-flickering-or-no-display-problem-during-the-transition-from-u-boot-logo-to-linux-kernel-logo}

1 円 DRM ドライバーが正常にロードされているか確認

DRM ドライバーの読み込みプロセス中に、一部のリソースの準備ができていない可能性があり、その結果、DRM ドライバーのバインドが失敗します。次のようなログが表示される場合があります。

```text
[1.792387] dw-mipi-dsi2 fde20000.dsi: [drm:dw_mipi_dsi2_bind] *ERROR* Failed to find panel or bridge: -517
```

このログは、パネルまたはブリッジが現時点で準備ができていないことを示しています。通常のドライバー フレームワークは、一定の時間が経過した後に再度バインドを試行します。ただし、最終的に次のログが表示されれば、drm ドライバーが正常に読み込まれたことを示します。この場合、最初に 1 つまたは 2 つのバインド失敗のログをあまり気にする必要はありません。

```text
[2.566831] rockchip-drm display-subsystem: [drm] fb0: rockchipdrmfb frame buffer device
```

起動ログにバインド失敗ログが表示され続ける場合は、dts 構成を確認する必要がある可能性があります。製品で最も一般的な問題は、GPIO ポートが他のデバイスによって最初に登録されること、パネルの互換性が正しく構成されていないためパネルの登録が失敗すること、バックライト ドライバーの登録が失敗することなどです。

Linux カーネル ログに次のロゴ関連の障害情報が表示される場合は、コードと組み合わせて慎重に分析する必要があります。

```text
rockchip-drm display-subsystem: failed to parse resources for logo display
rockchip-drm display-subsystem: connector[HDMI-A-1] can't found any modes
rockchip-drm display-subsystem: can't not find any logo display
rockchip-drm display-subsystem: failed to show loader logo
```

. . DDR周波数変換画面のフリッカーやディスプレイのマイザ

(1) カーネル段階で DDR 周波数変換が実行されないように、dts ファイル内の DDR 周波数変換ノードを閉じてみます。修正方法は以下の通りです。

```text
&dmc {
  status = "disabled";
};
```

(2) DDR 周波数変換中の DCLK 周波数の調整を終了してみます。修正方法は以下の通りです。

```text
&dmc {
  vop-dclk-mode = <1>;
};
```

3\. . 時計ツリーの変化による混乱

一部のプラットフォームでは、U-Bootとカーネルのクランクツリー構成は独立しています。 2つのドライバーのクラック戦略が矛盾している場合、Linuxカーネルのクラックが再初期化されると画面のクリンカが発生する可能性があります。 RK3399を例にすると、次のように確認することができます。

(1) しばらく(1) を追加。rk3399_clk_init()@kernel/drivers/clk/rockchip/clk-rk3399.c 機能の入り口で、画面の明滅問題があるかどうかを確認します。

(2) 画面の明滅問題があるかどうか確認するために、rk3399_clk_init()@kernel/drivers/clk/rockchip/clk-rk3399.c関数の最後に while(1) を追加します。

(3) 手順 (1) では画面のちらつき現象が発生していないが、手順 (2) では画面のちらつき現象が発生する場合、基本的に画面のちらつきの問題は clk ツリーの変更が原因であると確認できます。該当プラットフォームcruの担当者に直接連絡するか、redmineを提出してpllの担当者に転送する旨を明記してください。

4 円 時計の操業停止によって使用される

プロセスまたはソフトウェアのバグに問題があり、ドライバーの登録時に必要なクロックの一部が有効にならない可能性があります。その結果、カーネルの実行後にこれらのクロックがフレームワークによって自動的にオフになり、表示に異常が発生します。テストのためにデフォルトでクロックをオンにしておくために、次の変更を試すことができます。

dtsファイルでは、選択したノードを見つけて、bootargsの最後にclk_ignore_unusedを追加します。例えば、bootargs = "xxxx clk_ignore_unused";

![ソース図: 3.1.6U-BootロゴからLinuxカーネルロゴへの移行中に画面のフリッカーやディスプレイの問題を分析します。 PDF p. 18](/docs/rockchip-drm-display-driver/assets/en-p18-X212.webp)

5 円 Uブートロゴとカーネルロゴの異なるサイズ

Rockchipプラットフォームは、U-Bootロゴとカーネルロゴの画像が同じ解像度サイズを持っていることが必要です。 U-ブートロゴが正常に表示されている場合は、カーネルステージに異常な表示があります。カーネルディレクトリ内のロゴの解像度とlogo_kernel.bmpが一貫性のあるかどうかを確認することができます。

![ソース図: 3.1.6U-BootロゴからLinuxカーネルロゴへの移行中に画面のフリッカーやディスプレイの問題を分析します。 PDF p. 18](/docs/rockchip-drm-display-driver/assets/en-p18-X213.webp)

6 円 カーネル初期化中にGPIOが再初期化されるパワー

この問題には多くの理由が考えられます。一般に、新しいプロジェクトの移植プロセス中に、ディスプレイに関連する GPIO 電力が他のモジュールと競合していないかをタイムリーに確認する必要があります。

DTS が正しいことが確認された場合は、カーネル コードのシリアル ポートでキーワードを検索できます。二分探索法を用いて各モジュールの読み込み位置にブレークポイントを設定し、画面のちらつきが発生する箇所を徐々に確認していきます。

. . VOP優先構成問題

VOP 優先順位が最高に設定されていない場合、カーネルのロード段階でバスが他の IP によってプリエンプトされ、画面がちらつく可能性があります。この問題は通常、SDK がリリースされる前に修正されます。

8 円 関連する電力と信号をテストする

上記の方法で画面のちらつきの問題が見つからない場合は、オシロスコープを使用して CLK、DATA、電源、および U-Boot からカーネル ステージへのその他の関連信号の波形をキャプチャし、redmine を送信してください。

### 3.2 カーネルドライバー {#32-kernel-driver}

#### 3.2.1 ドライバーディレクトリ {#321-driver-directory}

```text
drivers/gpu/drm/rockchip/
drivers/gpu/drm/bridge/analogix/
drivers/gpu/drm/bridge/synopsys/
drivers/phy/rockchip/
```

#### 3.2.2 ドライバーファイル {#322-driver-files}

| ドライバー | ファイル | ドクター |
| --- | --- | --- |
| コアコア | rockchip_drm_drv.c rockchip_drm_fb.c rockchip_drm_fbdev.c rockchip_drm_gem.c rockchip_drm_logo.c rockchip_drm_direct_show.c panel-simple.c | rockchip-drm.txtかロックチップdrm.yaml |
| VOP | rockchip_drm_vop.c rockchip_vop_reg.c rockchip_drm_vop2.c rockchip_vop2_reg.c | rockchip-vop.txtかロックチップ-vop.yaml |
| RGB | rocckhip_rgb.c phy-rockchip-inno-video-combo-phy.c | rockchip-rgb.txt |
| LVDS | rockchip_lvds.c phy-rockchip-inno-video-combo-phy.c | rockchip-lvds.txt |
| MIPI-DSI | dw-mipi-dsi.c phy-rockchip-inno-dsidphy.c phy-rockchip-inno-video-combo-phy.c dw-mipi-dsi2-rockchip.c phy-rockchip-samsung-dcphy.c | dw_mipi_dsi_rockchip.txt phy-rockchip-inno-mipi-dphy.txt |
| eDP | analogix_dp_core.c analogix_dp-rockchip.c analogix_dp_reg.c phy-rockchip-dp.c | analogix_dp-rockchip.txt analogix_dp.txt rockchip-dp-phy.txt |
| DP | cdn-dp-core.c cdn-dp-reg.c dw-dp.c phy-rockchip-usbdp.c phy-rockchip-samsung-hdptx-hdmi.c | cdn-dp-rockchip.txt |
| HDMI | inno_hdmi.c dw-hdmi.c dw_hdmi-rockchip.c phy-rockchip-inno-hdmi-phy.c dw-hdmi-qp.c phy-rockchip-samsung-hdptx-hdmi.c | inno_hdmi-rockchip.txt dw_hdmi-rockchip.txt phy-rockchip-inno-hdmi-phy.txt |
| TVE/CVBS | rockchip_drm_tve.c | rockchip_drm_tve.txt |

上記のドライバー ファイルは、カーネル バージョンが異なると若干調整される場合がありますが、ほとんどのドライバー ファイルとフレームワーク部分は基本的に変更されていません。参照時に実際の状況に応じて調整できます。

#### 3.2.3 ドライバーのロードプロセス {#323-driver-loading-process}

![出典図: 3.2.3 ドライバーの読み込みプロセス; PDF p. 日 時 分](/docs/rockchip-drm-display-driver/assets/en-p20-X221.webp)

DRM ドライバーは、一連のディスプレイ関連モジュールのドライバーを組み合わせたものであることに注意してください。これには、バックライト、パネル、rgb、lvds、dsi、edp、lvds、hdmi、vop などのディスプレイ パス上の依存モジュールが含まれます。これらの相互に依存するモジュールがすべてロードされた場合にのみ、drm システム全体が正常に開始されます。

これらの複雑な依存関係のため, DRMシステムの初期化中に, 特定のリソースは一時的に準備ができなくなることがあります, スムーズにロードできない特定のモジュールで結果. この問題を解決するために, DRMドライバは、Linuxドライバの欠陥プローブ機構を利用します. それが、依存リソースが準備されていないことが判明した場合, ドライバーはリターン - EPROBE_DEFER(-517) そして、その後、終了. Linuxカーネルは、このドライバは、再び、依存したリソースがドライバが正常にロードされるまで、このドライバをロードしようとします.

```text
[1.747190] rockchip-drm display-subsystem: bound fdd90000.vop (ops vop2_component_ops)
[1.747877] dwhdmi-rockchip fde80000.hdmi: registered ddc I2C bus driver
[1.748022] rockchip-drm display-subsystem: bound fde80000.hdmi (ops dw_hdmi_rockchip_ops)
[1.748676] dwhdmi-rockchip fdea0000.hdmi: registered ddc I2C bus driver
[1.748807] rockchip-drm display-subsystem: bound fdea0000.hdmi (ops dw_hdmi_rockchip_ops)
[1.748840] dw-mipi-dsi2 : [drm:dw_mipi_dsi2_bind] *ERROR* Failed to find panel or bridge: -517
[1.755174] panel-simple-dsi fde20000.dsi.0: failed to get power regulator: -517
[1.759296] brd: module loaded
[1.764374] loop: module loaded
[1.764528] zram: Added device: zram0
[1.764698] system_heap: orders[0] = 6
[2.248871] imx415 5-001a: supply dovdd not found, using dummy regulator
[2.416673] rockchip-drm display-subsystem: bound fdd90000.vop (ops vop2_component_ops)
[2.418711] dwhdmi-rockchip fde80000.hdmi: registered ddc I2C bus driver
[2.420336] rockchip-drm display-subsystem: bound fde80000.hdmi (ops dw_hdmi_rockchip_ops)
[2.421725] dwhdmi-rockchip fdea0000.hdmi: registered ddc I2C bus driver
[2.422291] rockchip-drm display-subsystem: bound fdea0000.hdmi (ops dw_hdmi_rockchip_ops)
[2.422318] dw-mipi-dsi2 : [drm:dw_mipi_dsi2_bind] *ERROR* Failed to find panel or bridge: -517
[2.433888] input: adc-keys as /devices/platform/adc-keys/input/input3
[2.466237] rockchip-drm display-subsystem: bound fdd90000.vop (ops vop2_component_ops)
[2.468705] dwhdmi-rockchip fde80000.hdmi: registered ddc I2C bus driver
[2.469751] rockchip-drm display-subsystem: bound fde80000.hnd fde20000.dsi (ops dw_mipi_dsi2_ops)
[2.472282] rockchip-drm display-subsystem: bound fde50000.dp (ops dw_dp_component_ops)
[2.472319] rockchip-drm display-subsystem: bound fde60000.dp (ops dw_dp_component_ops)
[2.531892] rockchip-drm display-subsystem: [drm] fb0: rockchipdrmfb frame buffer device
[2.532850] [drm] Initialized rockchip 3.0.0 20140818 for display-subsystem on minor 0
```

上記のログから、6番目と18番目線で、mipi dsiドライバーが -EPROBE_DEFER を返し、パネルや橋、依存リソースが見つからないので、出口を出てきます。 23行目まで、dsi ドライバーは、依存リソースを取得した後に正常にバインドし、最終的に、すべてのDRM ドライバーがロードされるという標準的なログが表示されます。

```text
[2.532850] [drm] Initialized rockchip 3.0.0 20140818 for display-subsystem on minor 0
```

#### 3.2.4 DTS 構成 {#324-dts-configuration}

##### 3.2.4.1 基本構成 {#3241-basic-configuration}

SOCでは、複数のVOP、HDMI、eDP、DP、MIPI、およびパネルモジュールがあります。 特定の製品定義によると、製品は、ディスプレイパスを形成するために、これらのモジュールの一部を使用する必要があるかもしれません。 どのモジュールが具体的に使用され、これらのモジュールが接続されているかは、dtsを介して設定されます。

DRM表示機能をサポートする各SoCのコアdtsiでは、次のdisplay_subsystemノードがあります。

```text
display_subsystem: display-subsystem {
    compatible = "rockchip,display-subsystem";
    memory-region = <&drm_logo>, <&drm_cubic_lut>;
    memory-region-names = "drm-logo", "drm-cubic-lut";
    ports = <&vop_out>;
    devfreq = <&dmc>;

    route {
         route_dsi0: route-dsi0 {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp0_out_dsi0>;
         };
         route_dsi1: route-dsi1 {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp0_out_dsi1>;
         };
         route_edp: route-edp {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp0_out_edp>;
         };
         route_hdmi: route-hdmi {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp1_out_hdmi>;
         };
         route_lvds: route-lvds {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp1_out_lvds>;
         };
         route_rgb: route-rgb {
              status = "disabled";
              logo,uboot = "logo.bmp";
              logo,kernel = "logo_kernel.bmp";
              logo,mode = "center";
              charge_logo,mode = "center";
              connect = <&vp2_out_rgb>;
         };
    };
};
```

このノードは、rockchip_drm_drv.c ドライバーのロードを制御します。

メモリ領域は、ロゴ表示バッファの割り当てと転送を制御します。この属性は、システム起動時に U-Boot で動的に変更され、カーネルに渡されます。

route_xxxノードは、各インターフェイスの起動ロゴ機能が有効になっているかどうかを制御します。デフォルトでは、無効な状態にあります。

たとえば、route_rgb をとり、関連する属性の関数は以下のように説明します。

```text
route_rgb: route-rgb {
  status = "disabled";
     logo,uboot = "logo.bmp";
     logo,kernel = "logo_kernel.bmp";
     logo,mode = "center";
     charge_logo,mode = "center";
     connect = <&vp2_out_rgb>;
};
```

logo,uboot と logo,kernel は、U-Boot ステージとカーネル ステージのロゴ ピクチャの名前を記述します。これらは実際のピクチャ リソースと一致する必要があります。

ロゴ、モードおよびcharege_logoのモードは2つのモードが付いているロゴの映像の表示モードを、制御します:中心およびフルスクリーン。

VOP(VOP2.0アーキテクチャ)またはVOP(VOP1.0アーキテクチャ)の動画ポートが接続されているかを、このディスプレイインターフェイスが接続しているかを接続します。 一般的に実際の使用状況に応じて設定されています。

display_subsystem ノードの属性の大部分は変更する必要はありません。一般的に、対応するロゴノードのみが実際の製品要件に応じて有効または無効化する必要があります。

VOP ノード:

```text
vop: vop@fe040000 {
  compatible = "rockchip,rk3568-vop";
  reg = <0x0 0xfe040000 0x0 0x3000>, <0x0 0xfe044000 0x0 0x1000>;
  reg-names = "regs", "gamma_lut";
  rockchip,grf = <&grf>;
  interrupts = <GIC_SPI 148 IRQ_TYPE_LEVEL_HIGH>;
  clocks = <&cru ACLK_VOP>, <&cru HCLK_VOP>, <&cru DCLK_VOP0>, <&cru DCLK_VOP1>, <&cru DCLK_VOP2>;
  clock-names = "aclk_vop", "hclk_vop", "dclk_vp0", "dclk_vp1", "dclk_vp2";
  iommus = <&vop_mmu>;
  power-domains = <&power RK3568_PD_VO>;
  status = "disabled";
  vop_out: ports {
     ......
     vp0: port@0 {
       ......
       vp0_out_dsi0: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dsi0_in_vp0>;
       };
       vp0_out_dsi1: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&dsi1_in_vp0>;
       };

       vp0_out_edp: endpoint@2 {
         reg = <2>;
         remote-endpoint = <&edp_in_vp0>;
       };
       vp0_out_hdmi: endpoint@3 {
         reg = <3>;
         remote-endpoint = <&hdmi_in_vp0>;
       };
     };
     vp1: port@1 {
       ......
       vp1_out_dsi0: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dsi0_in_vp1>;
       };

       vp1_out_dsi1: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&dsi1_in_vp1>;
       };

       vp1_out_edp: endpoint@2 {
         reg = <2>;
         remote-endpoint = <&edp_in_vp1>;
       };
       vp1_out_hdmi: endpoint@3 {
         reg = <3>;
         remote-endpoint = <&hdmi_in_vp1>;
       };

       vp1_out_lvds: endpoint@4 {
         reg = <4>;
         remote-endpoint = <&lvds_in_vp1>;
       };
     };
     vp2: port@2 {
       ......
       vp2_out_lvds: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&lvds_in_vp2>;
       };
       vp2_out_rgb: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&rgb_in_vp2>;
       };
     };
  };
};
```

このノードは、VOP ハードウェア リソースを記述し、VOP ドライバー rockchip_drm_vop.c/rockchip_drm_vop2.c のロードを制御します。以下の表示パスの接続関係について説明します。

![ソース図:3.2.4.1 基本構成; PDF p. 日 時](/docs/rockchip-drm-display-driver/assets/en-p25-X236.webp)

vop_out: ポートノードは、VOPの出力チャンネルを記述します。 VOPの3つの独立した出力パスに対応するvp0/1/2。

vp0/1/2 のエンドポイントノード : ポートは、VP と display インターフェイス間の接続関係を記述します。 上記のdts の説明を例にすると、vp0 ノードには 4 つのノードがあります。vp0_out_dsi0、vp0_out_dsi1、vp0_out_edp、および vp0_out_hdmi は、4 つのディスプレイインタフェースに接続できることを示しています。: dsi0、dsi1、hdmi、および mi および mi dsi1 と mi と .

各エンドポイントは、remote-endpoint 属性を通じて、対応するディスプレイ インターフェイスとの接続パスを形成します。たとえば、HDMI ディスプレイ インターフェイスとの接続は次のようになります。

```text
hdmi: hdmi@fe0a0000 {
  compatible = "rockchip,rk3568-dw-hdmi";
  ......
  status = "disabled";

  ports {
     ......
     port@0 {
       reg = <0>;
       ......
       hdmi_in_vp0: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&vp0_out_hdmi>;
         status = "disabled";
       };
       hdmi_in_vp1: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&vp1_out_hdmi>;
         status = "disabled";
       };
     };
  };
};
```

上記の dts の説明と組み合わせると、rk3568 では、hdmi を vop の vp0 と vp1 に接続できることがわかります。

ディスプレイ インターフェイスは同時に 1 つの vp にのみ接続できることに注意してください。したがって、特定のボードレベルの構成では、使用されるパスを dts で有効にし、未使用のパスを無効な状態に設定する必要があります。

たとえば、特定の製品で HDMI を vp0 に接続する場合、dts で次の設定を行う必要があります。

```text
&hdmi {
     status = "okay";
};

&hdmi_in_vp0 {
     status = "okay";
};
&hdmi_in_vp1 {
     status = "disabled";
};

&route_hdmi {
     status = "okay";
     connect = <&vp0_out_hdmi>;
};
```

##### 3.2.4.2 層割り当て戦略の指定 {#3242-specify-layer-allocation-strategy}

VOP2は統一された表示アーキテクチャを採用しています。独立したビデオポートはVOP内のすべてのレイヤーリソースを共有し、これらのレイヤーは排他的に使用する必要があります。つまり、特定のレイヤーは同時に1つのビデオポートによって占有することができます。

すべてのレイヤー リソースを完全かつ合理的に使用するために、現在の製品 dts で構成されているインターフェイスのタイプと数量に従って、デフォルトのレイヤー割り当て戦略が U-Boot で生成されます。一部の製品で U-Boot ロゴの表示が有効になっていない場合、またはレイヤーの使用に特別な要件がある場合は、次の記述方法を参照して、ニーズに応じて dts でレイヤー割り当て戦略を指定できます。

Rockchip,plane-mask : この VP に割り当てられるレイヤー ID マスク セットを指定します。レイヤ ID は dt- bindings/display/rockchip_vop.h で定義されます。

rockchip,primary-plane : プライマリ層を指定します。現在の VP のプライマリ層は、rockchip、plane-mask のいずれかである必要があります。通常、Smart または Esmart レイヤーを選択します。

レイヤ割り当ての基本原則は、すべてのレイヤ (rk3568 には 6 つのレイヤ、rk3588 には 8 つのレイヤ) を使用する各 VP に均等に配分することです。未使用の VP には通常、レイヤが割り当てられません。 VOP 内の異なるタイプのレイヤー (クラスター、E スマート、スマート) には異なるパフォーマンスと制限があるため、通常はさまざまなタイプのレイヤーを均等に割り当てることをお勧めします。

以下は、RK3568の典型的なレイヤー割り当てリファレンスです。 RK3568 VOPには6つのレイヤー(クラスタ+ 2 Esmart + 2 Smart)が合計あります。 この構成は3画面の異なる表示をサポートしています。 一般的に、ほとんどの使用シナリオ(メイン画面)で画面に対応するVPに3層以上を割り当てるよう努めています(このアプリケーションの場合、VP1)、およびその他のインタフェースは2層未満ではありません。

```text
#include <dt-bindings/display/rockchip_vop.h> // Layer ID definition header file

&vp0 {
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER1 | 1 << ROCKCHIP_VOP2_SMART1)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART1>;
};

&vp1 {
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER0 | 1 << ROCKCHIP_VOP2_ESMART0 | 1 <<
ROCKCHIP_VOP2_SMART0)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART0>;
};
&vp2 {
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_ESMART1)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_ESMART1>;
};
```

設定が有効になると、システム起動時の U-Boot および Linux カーネルの起動ログから、対応するプレーン マスク解析情報を確認できます。

```text
Rockchip UBOOT DRM driver version: v1.0.1
VOP have 3 active VP
vp0 have layer nr:2[1 5 ], primary plane: 5
vp1 have layer nr:3[0 2 4 ], primary plane: 4
vp2 have layer nr:1[3 ], primary plane: 3
Using display timing dts
dsi@fe060000: detailed mode clock 132000 kHz, flags[8000000a]
  H: 1080 1095 1097 1127
  V: 1920 1935 1937 1952
bus_format: 100e
VOP update mode to: 1080x1920p0, type: MIPI0 for VP1
VOP VP1 enable Smart0[654x270->654x270@213x825] fmt[2] addr[0x7df04000]
final DSI-Link bandwidth: 876 Mbps x 4
disp info 0, type:11, id:0
xfer: num: 2, addr: 0x50
xfer: num: 2, addr: 0x50
```

```text
[2.314574] panel-simple-dsi fe060000.dsi.0: Specify missing connector_type
[2.315764] rockchip-vop2 : [drm:vop2_bind] vp0 assign plane mask: 0x22, primary plane phy id: 5
[2.315807] rockchip-vop2 : [drm:vop2_bind] vp1 assign plane mask: 0x15, primary plane phy id: 4
[2.315828] rockchip-vop2 : [drm:vop2_bind] vp2 assign plane mask: 0x8, primary plane phy id: 3
[2.316713] rockchip-drm display-subsystem: bound fe040000.vop (ops vop2_component_ops)
[2.317966] rockchip-drm display-subsystem: bound fe0c0000.edp (ops rockchip_dp_component_ops)
[2.318378] dwhdmi-rockchip : Detected HDMI TX controller v2.11a with HDCP (DWC HDMI 2.0 TX PHY)
[2.319625] dwhdmi-rockchip : registered DesignWare HDMI I2C bus driver
[2.321857] rockchip-drm display-subsystem: bound fe0a0000.hdmi (ops dw_hdmi_rockchip_ops)
[2.322069] rockchip-drm display-subsystem: bound fe060000.dsi (ops dw_mipi_dsi_rockchip_ops)
```

###### 3.2.4.2.1 RK3566の層の配分の作戦 {#32421-rk3566-layer-allocation-strategy}

RK3566 の実装では主レイヤーとミラーレイヤーを区別します。ミラーレイヤー Cluster1 は、主レイヤー Cluster0 に対応するアドレスからのみデータを取得できます。同様に Esmart1／Smart1 は Esmart0／Smart0 に対応するアドレスからのみ取得できます。そのため、主レイヤーを先に使用する必要があります。通常の製品の U-Boot 表示ドライバーでは、表示インターフェースの種類に応じて plane-mask 属性が設定されます。U-Boot ロゴ表示を有効にしない製品では、以下の規則に従って dts を設定できます。

1\。単一画面表示の場合、次の構成を使用できます。

```text
#include <dt-bindings/display/rockchip_vop.h> // Layer ID definition header file

&vpx { // x depends on the used vp id, such as vp0
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER0 | 1 << ROCKCHIP_VOP2_ESMART0 | 1 <<
ROCKCHIP_VOP2_SMART0 | 1 << ROCKCHIP_VOP2_CLUSTER1 | 1 << ROCKCHIP_VOP2_ESMART1 | 1 << ROCKCHIP_VOP2_SMART1)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART0>;
};
```

2\. 2画面表示の場合 [RK3566は現在、Android製品サポートのデュアルスクリーンディスプレイ、および2つの画面のリフレッシュレートは同じである必要があります]、ホットプラグ(つまり、常に接続されている表示パス)をサポートしていないデバイスがメインレイヤーを使用し、他のパスはミラーレイヤーを使用します。

```text
#include <dt-bindings/display/rockchip_vop.h> // Layer ID definition header file

&vpx { // x depends on the used vp id, such as vp0
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER0 | 1 << ROCKCHIP_VOP2_ESMART0 | 1 <<
ROCKCHIP_VOP2_SMART0)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART0>;
}; // Single-screen or non-hot-plugging main display device in dual-screen display uses the main layer
&vpx { // x depends on the used vp id, such as vp1
  rockchip,plane-mask = <(1 << ROCKCHIP_VOP2_CLUSTER1 | 1 << ROCKCHIP_VOP2_ESMART1 | 1 <<
ROCKCHIP_VOP2_SMART1)>;
  rockchip,primary-plane = <ROCKCHIP_VOP2_SMART1>;
};
```

##### 3.2.4.3 特定のレイヤーをマウスレイヤーとして設定する {#3243-set-a-certain-layer-as-the-mouse-layer}

アプリケーションが Atomic 表示インターフェイスを使用する場合、レイヤーのタイプ (プライマリ、オーバーレイ、カーソル) を区別する必要はありません。レイヤーでサポートされている形式に従って、さまざまなタイプの表示に使用可能なレイヤーを使用するだけで済みます。

ただし、Linux システム (Android 以外) では、レガシー API を使用するアプリケーションがまだいくつかあります。これらの API はレイヤー タイプを考慮します。たとえば、プライマリ レイヤはデスクトップの背景の表示に使用され、オーバーレイ レイヤはビデオの再生に使用され、カーソル レイヤはマウスの表示に使用されます。

Rockchip drm ドライバーは、デフォルトではプライマリ レイヤとオーバーレイ レイヤのみを登録し、カーソル レイヤは登録しません。一部の特殊な Linux システムでカーソル層を使用したい場合は、dts 内の対応する vp ノードの下にcursor-win-id 属性を設定して、この VP に対応する crtc にカーソル層を割り当てることができます。

```text
&vp0 {
  cursor-win-id = <ROCKCHIP_VOP2_CLUSTER0>;
};
```

RK3566/RK3568 のクラスター層は AFBC 形式のみをサポートするため (非 AFBC 圧縮 RGB/YUV 形式はサポートしません。どのようなシナリオでも、非 AFBC 形式の表示データをクラスター層に送信することは違法です)、クラスター層が Linux システム (buildroot、Debian など、非 Android システム) でマウス層として指定されている場合は、libdrm-cursor ライブラリと組み合わせて使用する必要があります。 Linux SDK によって提供されます。このライブラリは、特定のレイヤーの特性に応じて、対応するデータ形式の変換を実行できます。具体的な内容については《Rockchip_Developer_Guide_Debian_CN.pdf》をご参照ください。

###### 3.2.4.3.1 レイヤとVPの接続関係 {#32431-connection-relationship-between-layers-and-vps}

RK356X/RK3588/RK3562 では、各レイヤーはどの VP に接続され、特別な構成要件はありません。RK3528 と RK3576 では、すべてのレイヤーがどの VP に接続できるわけではありません。そのため、VP のカーソル層を構成すると、現在の VP に接続できるレイヤーが選択される必要があります。次のことは、異なるレイヤーと異なるプラットフォームの VP 間の関係です。

1\. RK3528

| VP | レイヤー |
| --- | --- |
| VP0 | クラスター0、Eスマート0、Eスマート1、Eスマート2 |
| VP1 | Eスマート2、Eスマート3 |

2\. RK3576

| VP | レイヤー |
| --- | --- |
| VP0 | クラスター0、クラスター1、Eスマート0、Eスマート2 |
| VP1 | クラスター0、クラスター1、Eスマート1、Eスマート3 |
| VP2 | Eスマート0、Eスマート1、Eスマート2、Eスマート3 |

##### 3.2.4.4 eSmart レイヤーのセグメンテーション {#3244-esmart-layer-segmentation}

RK3528およびRK3576では、複数のesmart層はlinebufferを共有し、それはプロダクト形態に従って層および性能の異なった数を支えるために分けることができます:

###### 3.2.4.4.1 RK3528のesmart層の区分 {#32441-rk3528-esmart-layer-segmentation}

RK3528プラットフォームで、esmart0/1/2/3はlinebufferを共有します。 デフォルト設定は、VOP3_ESMART_4K_2K_2K_MODE です。これは、固定クラスターレイヤー、esmart0[4k]、esmart2[2k]、esmart3[2k] に加えて、登録されます。 また、製品要件に応じてdtsで変更することができます。 例えば、4k 対応レイヤーに変更するには、次の設定を使用できます。

```text
&vop {
  esmart_lb_mode = /bits/ 8 <1>;
};
```

構成の説明:

| esmart_lb_mode | ヴァル | レイヤーの数とパフォーマンス |
| --- | --- | --- |
| VOP3_ESMART_4K_4K_MODE | 1 | クラスター[4k]、esmart0[4k]、esmart2[4k]を登録します |
| VOP3_ESMART_4K_2K_2K_MODE | 2 | クラスター[4k]、esmart0[4k]、esmart2[2k]、esmart3[2k]を登録します |
| VOP3_ESMART_2K_2K_2K_2K_MODE | 3 | クラスター[4k]、esmart0[2k]、esmart1[2k]、esmart2[2k]、esmart3[2k]を登録します |

###### 3.2.4.4.2 RK3576のesmart層の区分 {#32442-rk3576-esmart-layer-segmentation}

RK3576プラットフォームでは、C Cluster0/1[4k]とesmart0/1[4k]の固定構成に加えて、esmart2[2k]とesmart3[2k]もlinebufferデザインを共有しています。 デフォルトの設定は2kレイヤーです。 1つの4kサポート層に変更するには、次の設定を使用できます。

```text
&vop {
  esmart_lb_mode = /bits/ 8 <4>;
};
```

構成の説明:

| esmart_lb_mode | ヴァル | レイヤーの数とパフォーマンス |
| --- | --- | --- |
| VOP3_ESMART_4K_4K_4K_MODE | 4 | クラスター0[4k]、クラスター1[4k]、esmart0[4k]、esmart1[4k]、esmart2[4k]を登録します |
| VOP3_ESMART_4K_4K_2K_2K_MODE | 5 | smart0[4k], cluster1[4k], esmart0[4k], esmart1[4k], esmart2[2k], esmart3[2k]を登録します。 |

##### 3.2.4.5 レイヤの移行の禁止 {#3245-prohibit-layer-migration}

RK3568 と RK3588 は、実行時に VP/CRTC 間でレイヤーの自由なマイグレーションをサポートしていません。そのため、ほとんどの Linux (非 Android) システムでは、レイヤーは、固定された CRTC によってのみ占有され、CRTC 間で動的に移行することができないように構成されるべきです。つまり、dts の vop ノードの下に、無効なウィン・ムーブ・属性が追加されることを確認する必要があります。

```text
&vop {
     disable-win-move;
}
```

システムの起動後、層の可能な crtcs 属性を modetest を通じて表示できます。各レイヤーの可能な crtcs 属性値には 1 ビットのみが設定されている必要があります。そうでない場合は、期待を満たしません。

#### 3.2.5 色域関連の設定の説明 {#325-color-gamut-related-configuration-description}

Linux 6.1 カーネルの DRM ドライバー フレームワークには、色域の標準定義が追加されました。オリジナルの DRM ドライバーは V4L2 の色域定義を借用していますが、これはあまり形式的ではなく、V4L2 の定義を理解するのは簡単ではありません。そのため、Linux 6.1 カーネルでは、レイヤー Plane の色域定義が DRM 標準定義に切り替えられました。以下は、DRM ドライバー フレームワークに基づく RK プラットフォームのいくつかのカーネル バージョンの色域構成の説明です。

##### 3.2.5.1 平面色域構成の説明 {#3251-plane-color-gamut-configuration-description}

1 円 Linux 6.1 以前のカーネルバージョン

RK のプライベート属性を使用する: COLOR_SPACE

| 設定値 | 色域 | 説明 |
| --- | --- | --- |
| V4L2_COLORSPACE_SMPTE170M / V4L2_COLORSPACE_470_SYSTEM_M / V4L2_COLORSPACE_470_SYSTEM_BG | BT.601L | V4L2の定義 |
| V4L2_COLORSPACE_REC709 / V4L2_COLORSPACE_SMPTE240M / V4L2_COLORSPACE_DEFAULT | BT.709L | V4L2の定義 |
| V4L2_COLORSPACE_JPEG | BT.601F | V4L2の定義 |
| V4L2_COLORSPACE_BT2020 | BT.2020L | V4L2の定義 |
| V4L2_COLORSPACE_BT709F | BT.709F | RKのプライベート定義 |
| V4L2_COLORSPACE_BT2020F | BT.2020F | RKのプライベート定義 |

. . Linux 6.1以降カーネルバージョン

DRMフレームワークで定義された2つの属性を使用します。 COLOR_ENCODINGとCOLOR_RANGE

COLOR_ENCODING

| 設定値 | 色域 | 説明 |
| --- | --- | --- |
| DRM_COLOR_YCBCR_BT601 | BT.601 | DRM の定義 |
| DRM_COLOR_YCBCR_BT709 | BT.709 | DRM の定義 |
| DRM_COLOR_YCBCR_BT2020 | BT.2020 | DRM の定義 |

COLOR_RANGE

| 設定値 | 範囲 | 説明 |
| --- | --- | --- |
| DRM_COLOR_YCBCR_FULL_RANGE | フル | DRM の定義 |
| DRM_COLOR_YCBCR_LIMITED_RANGE | 限界 | DRM の定義 |

##### 3.2.5.2 コネクタの色域構成の説明 {#3252-connector-color-gamut-configuration-description}

1 円 Linux 5.10 以前のカーネルバージョン

カラーガントはRKのプライベート属性を使用します:hdmi_output_colorimetry

| 属性値 | 色域 | 説明 |
| --- | --- | --- |
| HDMI_COLORIMETRY_NONE | デフォルト | RKのプライベート定義 |
| RK_HDMI_COLORIMETRY_BT2020 | BT.2020 | RKのプライベート定義 |

範囲はRKの私的定義を使用します:hdmi_quant_range

| 設定値 | 範囲 | 説明 |
| --- | --- | --- |
| HDMI_QUANTIZATION_RANGE_DEFAULT | デフォルト | RKのプライベート定義 |
| HDMI_QUANTIZATION_RANGE_LIMITED | 限界 | RKのプライベート定義 |
| HDMI_QUANTIZATION_RANGE_FULL | フル | RKのプライベート定義 |

. . Linux 5.10 カーネルバージョン

色域は、DRM によって定義された標準属性を使用します: カラースペース

| 設定値 | 色域 | 説明 |
| --- | --- | --- |
| デフォルト = 0 | デフォルト | DRM の定義 |
| DRM_MODE_COLORIMETRY_SMPTE_170M_YCC | SMPTE_170M_YCC | DRM の定義 |
| DRM_MODE_COLORIMETRY_BT709_YCC | BT709_YCC | DRM の定義 |
| DRM_MODE_COLORIMETRY_XVYCC_601 | XVYCC_601 | DRM の定義 |
| DRM_MODE_COLORIMETRY_XVYCC_709 | XVYCC_709 | DRM の定義 |
| DRM_MODE_COLORIMETRY_SYCC_601 | SYCC_601 | DRM の定義 |
| DRM_MODE_COLORIMETRY_OPYCC_601 | opYCC_601 | DRM の定義 |
| DRM_MODE_COLORIMETRY_OPRGB | opRGB | DRM の定義 |
| DRM_MODE_COLORIMETRY_BT2020_CYCC | BT2020_CYCC | DRM の定義 |
| DRM_MODE_COLORIMETRY_BT2020_RGB | BT2020_RGB | DRM の定義 |
| DRM_MODE_COLORIMETRY_BT2020_YCC | BT2020_YCC | DRM の定義 |
| DRM_MODE_COLORIMETRY_DCI_P3_RGB_D65 | P3_RGB_D65 | DRM の定義 |
| DRM_MODE_COLORIMETRY_DCI_P3_RGB_THEATER | P3_RGB_Theater | DRM の定義 |

現在、DRM HDMI ドライバーは BT2020 の複数の色域のみを区別します。 アプリケーションが BT2020 色域を指定しない場合、ドライバは異なる解像度に応じて HDMI 出力の色域を指定します。

範囲はRKの私的定義を使用します:hdmi_quant_range

| 設定値 | 範囲 | 説明 |
| --- | --- | --- |
| HDMI_QUANTIZATION_RANGE_DEFAULT | デフォルト | RKのプライベート定義 |
| HDMI_QUANTIZATION_RANGE_LIMITED | 限界 | RKのプライベート定義 |
| HDMI_QUANTIZATION_RANGE_FULL | フル | RKのプライベート定義 |

3 円 Linux 6.1 カーネルバージョン

色域は Linux 5.10 カーネル バージョンと同じで、DRM によって定義された標準属性である Colorspace を使用します。

範囲は RK のプライベート属性を使用し、属性名は「hdmi_quant_range」から「quant_range」に変わります。

| 設定値 | 範囲 | 説明 |
| --- | --- | --- |
| HDMI_QUANTIZATION_RANGE_DEFAULT | デフォルト | RKのプライベート定義 |
| HDMI_QUANTIZATION_RANGE_LIMITED | 限界 | RKのプライベート定義 |
| HDMI_QUANTIZATION_RANGE_FULL | フル | RKのプライベート定義 |

##### 3.2.5.3 その他の指示 {#3253-other-instructions}

1\。 DP の構成は基本的に HDMI と同じですが、一部の機能がまだ不足している可能性があり、将来的には改善される予定です。

2\. 異なるカーネルバージョンは、Libdrm標準インタフェース: drmGetVersion() を使用して判断できます。

| カーネルのバージョン | バージョン番号 |
| --- | --- |
| Linux 4.4 | 1.0 |
| Linux 4.19 | 2.0 |
| Linux 5.10 | 3.0 |
| Linux 6.1 | 4.0 |

3\。現在、DRM フレームワークによって定義されている Plane 属性は YUV 形式のデータのみを考慮しており、RGB 形式の色域は定義されていません。したがって、RGB 形式の場合は、YUV の色域定義を一時的に使用します。

通常のUI(SRGB +フルレンジ)設定属性:COLOR_ENCODING = DRM_COLOR_YCBCR_BT709、COLOR_RANGE = DRM_COLOR_YCBCR_FULL_RANGE;

## 4. . ディスプレイ機能 {#4-display-feature}

### 4.1 各プラットフォームの基本的なVOP機能 {#41-basic-vop-features-of-each-platform}

| SOC | VOPバージョン | 8K | 4K | MMU | iモード | A/IFBDC | MULTIAREA | BCSH | ガンマ | 3D-LUT | POST-SCALE | Xミラー |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3066/PX2 | V1.0 | × | × | × | × | × | × | × | √ | × | × | × |
| RK3188/PX3 | V1.0 | × | × | × | × | × | × | × | √ | × | × | × |
| RK3126/RK3126C | V1.0 | × | × | √ | × | × | × | √ | √ | × | × | × |
| RK3128/PX3SE | V1.0 | × | × | √ | √ | × | × | √ | √ | × | × | × |
| RK3036 | V1.0 | × | × | √ | √ | × | × | √ | √ | × | × | × |
| RK322X/RK312XH | V1.0 | × | √ | √ | √ | × | × | √ | × | × | √ | × |
| RK322XH/RK332X | V1.0 | × | √ | √ | √ | × | × | √ | × | × | √ | × |
| ソフィア 3GR | V1.0 | × | × | √ | × | × | × | √ | √ | × | × | × |
| RV1108 | V1.0 | × | × | × | √ | × | × | √ | √ | × | × | × |
| RK3288 | V1.0 | × | √ | √ | × | × | √ | √ | √ | × | √ | × |
| RK3368/PX5 | V1.0 | × | √ | √ | × | √ | √ | √ | √ | × | √ | × |
| RK3399 | V1.0 | × | √ | √ | √ | √ | √ | √ | √ | × | √ | × |
| RK3326/PX30 | V1.0 | × | × | √ | √ | √ | √ | √ | √ | × | × | × |
| RK3308 | V1.0 | × | × | × | × | × | × | √ | √ | × | × | × |
| RK1808 | V1.0 | × | × | √ | × | × | × | √ | √ | × | × | × |
| RV1109/RV1126 | V1.0 | × | × | √ | × | × | × | √ | √ | × | × | × |
| RV1103/RV1106 | V1.0 | × | × | × | √ | × | × | √ | √ | × | × | × |
| RK356X | V2.0 | × | √ | √ | √ | √ | √ | √ | √ | √ | √ | √ |
| RK3588 | V2.0 | √ | √ | √ | √ | √ | √ | √ | √ | √ | × | √ |
| RK3528 | V3.0 | × | √ | √ | √ | √ | √ | √ | √ | √ | √ | √ |
| RK3562 | V3.0 | × | × | √ | √ | × | √ | √ | √ | √ | √ | √ |
| RK3576 | V3.0 | × | √ | √ | √ | √ | √ | √ | √ | √ | √ | √ |
| RK3506 | V1.0 | × | × | × | √ | × | × | √ | √ | × | × | × |
| RV1126B | V1.0 | × | × | √ | √ | × | × | √ | √ | × | × | × |

### 4.2 各プラットフォームの最大出力解像度と表示インターフェースのプロトコル規格 {#42-maximum-output-resolution-and-protocol-standards-of-display-interfaces-for-each-platform}

| プラットフォーム | ディスプレイインターフェイス | 最高の出力決断 | プロトコル規格 |
| --- | --- | --- | --- |
| RK3036 | HDMI | 1920x1080@60hz | HDMI 1.4aプロトコル規格をサポート |
| RK3036 | CVBS | 720x480i@60hz/720x576i@50hz | NTSC/PAL標準出力をサポート |
| RK312X/PX3SE | RGB | 1280x800@60hz | RGB666/sRGB888 をサポート |
| RK312X/PX3SE | LVDS | 1280x800@60hz | VESA および JEIDA LVDS データ形式をサポート |
| RK312X/PX3SE | MIPI | 1920x1080@60hz | DSI v1.0、DCS v1.0、DPHY v1.0 プロトコル規格をサポート |
| RK312X/PX3SE | HDMI | 1920x1080@60hz | HDMI 1.4aプロトコル規格をサポート |
| RK312X/PX3SE | CVBS | 720x480i@60hz/720x576i@50hz | NTSC/PAL標準出力をサポート |
| RK322X/RK312XH | HDMI | 4096x2160@60hz | HDMI 1.4aプロトコル規格をサポート |
| RK322X/RK312XH | CVBS | 720x480i@60hz/720x576i@50hz | NTSC/PAL標準出力をサポート |
| RK3288 | RGB | 1920x1080@60hz | GB888/RGB666/sRGB888 をサポート |
| RK3288 | LVDS | 単一チャネル1280x800@60hzの二重チャネル:1920x1080@60hz | VESA および JEIDA LVDS データ形式をサポート |
| RK3288 | eDP | 2560x1600@60hz | DP1.2aおよびeDP1.3の議定書の標準を支えて下さい |
| RK3288 | MIPI | 単一チャネル1920x1080@60hzの二重チャネル:2560x1600@60hz | DSI v1.1、DCS v1.1、DPHY v1.1プロトコル標準をサポート |
| RK3288 | HDMI | VOPの大きい: 3840x2160@60hz VOP LIT: 1920x1080@60hz | HDMI 1.4a および 2.0 プロトコル規格をサポート |
| RK3308 | RGB | 1280x800@60hz | RGB888/RGB666/sRGB888/MCU をサポート |
| RK1808 | RGB | 1280x800@60hz | RGB888/RGB666/sRGB888/MCU をサポート |
| RK1808 | MIPI | 1280X800@60hzの | DSI v1.0、DCS v1.0、DPHY v1.0 プロトコル規格をサポート |
| RK322XH/RK332X | HDMI | 3840x2160@60hz | HDMI 1.4a および 2.0 プロトコル規格をサポート |
| RK322XH/RK332X | CVBS | 720x480i@60hz/720x576i@50hz | NTSC/PAL標準出力をサポート |
| RK3326/px30の特長 | RGB | 1280x800@60hz | RGB888/RGB666/sRGB888/MCU をサポート |
| RK3326/px30の特長 | LVDS | 1280x800@60hz | VESA および JEIDA LVDS データ形式をサポート |
| RK3326/px30の特長 | MIPI | 1920x1080@60hz | DSI v1.0、DCS v1.0、DPHY v1.0 プロトコル規格をサポート |
| RK3368/PX5 | RGB | 1280x800@60hz | RGB888/RGB666/sRGB888/MCU をサポート |
| RK3368/PX5 | LVDS | 1280x800@60hz | VESA および JEIDA LVDS データ形式をサポート |
| RK3368/PX5 | MIPI | 1920x1080@60hz | DSI v1.0、DCS v1.0、DPHY v1.0 プロトコル規格をサポート |
| RK3368/PX5 | eDP | 2560x1600@60hz | DP1.2aおよびeDP1.3の議定書の標準を支えて下さい |
| RK3368/PX5 | HDMI | 4096x2160@60hz | HDMI 1.4a および 2.0 プロトコル規格をサポート |
| RK3399 | MIPI | 単一チャネル:1280x800@60hz 二重チャネル:2560x1600@60hz | DSI v1.1、DCS v1.1、DPHY v1.1プロトコル標準をサポート |
| RK3399 | eDP | 2560x1600@60hz | DP1.2aおよびeDP1.3の議定書の標準を支えて下さい |
| RK3399 | HDMI | VOPの重力: 4096x2160@60hz VOP LIT: 2560x1600@60hz | HDMI 1.4a および 2.0a プロトコル規格をサポート |
| RK3399 | DP | VOPのBIG: 3840x2160@60hz VOP LIT: 2560x1600@60hz | DP 1.2プロトコル規格をサポート |
| RV1109/RV1126 | RGB | 1920x1080@60hz | RGB888/RGB666/sRGB888/MCU/BT.1120を支えて下さい |
| RV1109/RV1126 | MIPI | 1920x1080@60hz | DSI v1.1、DCS v1.1、DPHY v1.2プロトコル標準をサポート |
| RK356X | RGB | 1920x1080@60hz | RGB888/RGB666/BT.656/BT.1120を支えて下さい |
| RK356X | MIPI | 単一チャネル:1920x1080@60hz 二重チャネル:2560x1600@60hz | DSI v1.1、DCS v1.1、DPHY v1.1プロトコル標準をサポート |
| RK356X | eDP | 2560x1600@60hz | DP 1.2aおよびeDP 1.3プロトコル規格をサポート |
| RK356X | HDMI | 4096x2160@60hz | HDMI 1.4a および 2.0a プロトコル規格をサポート |
| RK3588 | RGB | 1920x1080@60hz | BT.656/BT.1120をサポート |
| RK3588 | MIPI | 3840x2160@60hz | デュアル MIPI, DSI v1.1, DCS v1.1, DPHY v2.0, CPHY V1.1 プロトコル規格をサポート |
| RK3588 | eDP0 | 3840x2160@60hz | eDPは、DP1.2aおよびeDP1.3プロトコル規格をサポートしています |
| RK3588 | HDMI | 7680x4320@60hz | デュアル HDMI、HDMI 2.1 プロトコル規格をサポート |
| RK3588 | DP | 7680x4320@30hz | デュアルDPは、DP1.4プロトコル規格をサポート |
| RV1103/RV1106 | RGB | 電圧: 1280x720@60hz | RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120を支えて下さい |
| RK3528 | HDMI | 4096x2160@60hz | HDMI 2.0プロトコル規格をサポート |
| RK3528 | CVBS | 720x480i@60hz/720x576i@50hz | NTSC/PAL標準出力をサポート |
| RK3562 | RGB | 1920x1080@60hz | RGB888/RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120を支えて下さい |
| RK3562 | MIPI | 電圧: 2048x1080@60hz | DSI v1.1、DCS v1.1、DPHY v1.2プロトコル標準をサポート |
| RK3562 | LVDS | 1280x800@60hz | VESA および JEIDA LVDS データ形式をサポート |
| RK3576 | HDMI | 4096x2160@120hz | HDMI 2.1プロトコル規格をサポート |
| RK3576 | DP | 4096x2160@120hz | DP1.4プロトコル規格をサポート |
| RK3576 | MIPI | 2560x1600@60hz | DSI v1.1、DCS v1.4、DPHY v2.0プロトコル標準をサポート |
| RK3576 | eDP | 4096x2160@60hz | DP1.2およびeDP1.3の議定書の標準を支えて下さい |
| RK3576 | RGB | 1920x1080@60hz | RGB888/RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120を支えて下さい |
| RK3506 | RGB | 電圧: 1280x720@60hz | RGB888/RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120を支えて下さい |
| RK3506 | MIPI | 電圧: 1280x720@60hz | DSI v1.1、DCS v1.1、DPHY v1.2プロトコル標準をサポート |
| RV1126B | RGB | 1920x1080@60hz | RGB888/RGB666/RGB565/sRGB888/MCU/BT.656/BT.1120を支えて下さい |
| RV1126B | MIPI | 1920x1080@60hz | DSI v1.1、DCS v1.1、DPHY v1.2プロトコル標準をサポート |

注:

1. RK3576/RK3588では、eDPとHDMIのPHYはコンボです。つまり、HDMI0が使用されている場合、eDP0は使用できません。また、HDMI1とeDP1に同じ適用されます。

### 4.3 VOP2プラットフォーム上の表示パス {#43-display-paths-on-vop2-platforms}

#### 4.3.1 RK3528 VPと各ディスプレイインタフェース間の接続関係 {#431-connection-relationship-between-rk3528-vp-and-each-display-interface}

![ソース図: RK3528 VPと各ディスプレイインタフェース間の4.3.1接続関係; PDF p。 日 時 間 時 分](/docs/rockchip-drm-display-driver/assets/en-p36-X280.webp)

それらの中, VP0の4K解像度は4096x2304であり、VP1の576i解像度は720x576です。 より詳細なコンテンツについては、ディスプレイインターフェイスとビデオ出力プロセッサの章を参照してください。 《RockchipRK3528データシート]

#### 4.3.2 RK3562 VPと各ディスプレイインタフェース間の接続関係 {#432-connection-relationship-between-rk3562-vp-and-each-display-interface}

![ソース図: RK3562 VPと各ディスプレイインタフェース間の4.3.2接続関係; PDF p。 日 時 時 分](/docs/rockchip-drm-display-driver/assets/en-p37-X285.webp)

それらの中、VP0の2K解像度は2048x1080です。 より詳細なコンテンツについては、<Rockchip RK3562データシートの表示インターフェイスとビデオ出力プロセッサの章を参照してください。

#### 4.3.3 RK3568 VPと各ディスプレイインタフェース間の接続関係 {#433-connection-relationship-between-rk3568-vp-and-each-display-interface}

![ソース図: RK3568 VPと各ディスプレイインタフェース間の4.3.3接続関係; PDF p。 日 時 時 分](/docs/rockchip-drm-display-driver/assets/en-p37-X236.webp)

詳細は、<Rockchip RK3568データシート>の Display Interface および Video output の章を参照してください。

#### 4.3.4 RK3576 VPと各ディスプレイインタフェース間の接続関係 {#434-connection-relationship-between-rk3576-vp-and-each-display-interface}

![ソース図: RK3576 VPと各ディスプレイインタフェース間の4.3.4接続関係; PDF p。 385円](/docs/rockchip-drm-display-driver/assets/en-p38-X290.webp)

上記図のVP1に対応した2K解像度は2560x1600であることに注意してください。 詳細コンテンツについては、<Rockchip RK3576データシートの表示インターフェースとビデオ出力プロセッサの章を参照してください。

#### 4.3.5 RK3588 VPと各ディスプレイインタフェース間の接続関係 {#435-connection-relationship-between-rk3588-vp-and-each-display-interface}

![ソース図: RK3588 VPと各ディスプレイインタフェース間の4.3.5接続関係; PDF p。 385円](/docs/rockchip-drm-display-driver/assets/en-p38-X291.webp)

出力RK3588サポート8KのHDMIとDPが出力されることに注意してください。ただし、8K出力モードでは、VP0とVP1の両方を同時に占有する必要があります。したがって、製品に8Kディスプレイの出力が必要な場合は、他のディスプレイインターフェイスをVP1に接続しない注意を払う必要があります。詳細なコンテンツについては、《RockchipRK3588データシートの表示インタフェースおよびビデオ出力プロセッサの章を参照してください。

インターフェイスおよびビデオ出力プロセッサの表示の「RockchipRK3588データシート」を参照してください。

### 4.4 拡張チップの表示仕様 {#44-display-specifications-of-extended-chips}

#### 4.4.1 RK3566 {#441-rk3566}

RK3568と比較して、RK3566はデュアルスクリーンの同じ表示だけをサポートし、画面の要件は次のとおりです。

2 つの画面のリフレッシュ レートは同じである必要があります。

2 つの画面の表示方向は同じである必要があります。つまり、両方とも横長モードまたは縦長モードである必要があります。

RK3566デュアルスクリーンディスプレイの使用については、RK3566レイヤー配分戦略セクションを参照してください。

#### 4.4.2 RK3576s {#442-rk3576s}

RK3576と比べ、RK3576sはビデオポート0のみを保持し、RGB/BT.1120/BT.656/MCUディスプレイインターフェイスは使用できません。

#### 4.4.3 RK3588s {#443-rk3588s}

RK3588、RK3588sと比べると、HDMI1、DP1、eDP1ディスプレイインターフェースは使用できません。

### 4.5 VOP プラットフォームの DCLK クロック割り当て戦略 {#45-vop-platform-dclk-clock-allocation-strategies}

#### 4.5.1 RK3399 VOP DCLKの配分の作戦 {#451-rk3399-vop-dclk-allocation-strategy}

RK3399 は VOP、VOPB[VOP0] および VOPL[VOP1] の 2 つの VOP を持っています。 2つのVOPで使用できるPLLはVPLL/CPLLです。 VPLLはPLLで表示する。 具体的には、HDMIパスでは、VOPのDCLKはVPLLから分割され、DTSで正しく指定する必要があります。 DTS の設定が間違っている場合は、ドライバは HDMI パスを VPLL に切り替えて、解像度の切り替えプロセスを実行します。 つまり、オフを回すプロセスのように、ディスプレイをオンにします。 DTS 参照構成は次の通りです:

```text
&hdmi_in_vopl {
  status = "disabled";
};

&hdmi_in_vopb {
  status = "okay";
};
&route_hdmi {
  connect = <&vopb_out_hdmi>;
};

&vopb {
  status = "okay";
  assigned-clocks = <&cru DCLK_VOP0_DIV>;
  /* The dclk parent for VOP->HDMI must from VPLL */
  assigned-clock-parents = <&cru PLL_VPLL>;
};
&vopl {
  status = "okay";
  assigned-clocks = <&cru DCLK_VOP1_DIV>;
  assigned-clock-parents = <&cru PLL_CPLL>;
};
```

#### 4.5.2 RK3528 VOP DCLKの配分の作戦 {#452-rk3528-vop-dclk-allocation-strategy}

##### 4.5.2.1 RK3528 DCLK 概要 {#4521-rk3528-dclk-overview}

RK3528は2つのビデオポートを持っています。 ビデオポートのdclkツリーは、次の図に示されています。

![出典図:4.5.2.1 RK3528 DCLKの概要; PDF p. 日 時 分](/docs/rockchip-drm-display-driver/assets/en-p40-X305.webp)

ビデオポート0のdclkでは、hdmi_phy_pll または dclk_vp0_src のいずれかが親時計として指定できます。dclk_vp0_src の場合、CPLL または GPLL は親時計として指定できます。

ビデオ ポート 1 の dclk の場合、CPLL または GPLL のいずれかを親クロックとして指定できます。

hdmi_phy_pllの特徴は次のとおりです。

任意の周波数分割をサポート

CPLL と GPLL には次の特徴があります。

PLL を他の IP モジュールと共有する

任意の周波数分割はサポートされておらず、出力周波数は PLL 周波数の整数倍です

デフォルトでは、HDMIは、さまざまな周波数要件を満たすことができるdclkの親時計としてhdmi_phy_pllを使用します。 CVBSにはいくつかの固定出力解像度しかなく、いくつかの固定dclk周波数ポイントのみが必要です。 親時計としてCPLLまたはGPLLを使用すると、これらの出力解像度の周波数要件を満たすことができます。

#### 4.5.3 RK3562 VOP DCLKの配分の作戦 {#453-rk3562-vop-dclk-allocation-strategy}

##### 4.5.3.1 RK3562 DCLK 概要 {#4531-rk3562-dclk-overview}

RK3562は1つのビデオポートしかありません。 ビデオポートのdclkツリーは、次の図に示されています。

![出典図:4.5.3.1 RK3562 DCLKの概要; PDF p. 61 の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の](/docs/rockchip-drm-display-driver/assets/en-p41-X310.webp)

dclk は、VPLL、GPLL、APLL のいずれかを親クロックとして指定できます。 HPLL は現在オーディオ専用に割り当てられており、VOP では使用できません。

VPLL には次の特徴があります。

専用VOPに割り当て可能

あらゆる周波数の出力をサポート

VPLLはVP0のデフォルトの親時計です

GPLL と APLL には次の特徴があります。

PLL を他の IP モジュールと共有する

任意の周波数分割はサポートされておらず、出力周波数は PLL 周波数の整数倍です

デフォルトでは、VPLL を使用して VP0 の親時計としてさまざまな周波数要件を満たすことができます。

#### 4.5.4 RK3568 VOP DCLKの配分の作戦 {#454-rk3568-vop-dclk-allocation-strategy}

##### 4.5.4.1 RK3568 DCLK 概要 {#4541-rk3568-dclk-overview}

RK3568は3つのビデオポートを持っています。 各ビデオポートのdclkツリーは、次の図に示されています。

![出典図:4.5.4.1 RK3568 DCLKの概要; PDF p. 61 の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の](/docs/rockchip-drm-display-driver/assets/en-p41-X311.webp)

すべてのビデオ ポートの dclk では、VPLL、GPLL、CPLL、および HPLL のいずれかを親クロックとして指定できます。

VPLL と HPLL には次の特徴があります。

専用VOPに割り当て可能

あらゆる周波数の出力をサポート

HPLLは、DTS のデフォルトで VP0 に割り当てられ、VPLL は DTS のデフォルトでは VP1 に割り当てられます。

```text
assigned-clocks = <&cru DCLK_VOP0>, <&cru DCLK_VOP1>, <&cru DCLK_VOP2>;
assigned-clock-parents = <&pmucru PLL_HPLL>, <&cru PLL_VPLL>, <&cru PLL_GPLL>;
```

GPLL と CPLL には次の特徴があります。

PLL を他の IP モジュールと共有する

任意の周波数分割はサポートされておらず、出力周波数は PLL 周波数の整数倍です

#### 4.5.5 RK3576 VOP DCLKの配分の作戦 {#455-rk3576-vop-dclk-allocation-strategy}

##### 4.5.5.1 RK3576 DCLK 概要 {#4551-rk3576-dclk-overview}

RK3576は3つのビデオポートを持っています。 各ビデオポートのdclkツリーは、次の図に示されています。

![出典図:4.5.5.1 RK3576 DCLKの概要; PDF p. スコア: 42](/docs/rockchip-drm-display-driver/assets/en-p42-X318.webp)

すべてのビデオポートのdclkについては、hdmi_phy_pllまたはdclk_vpx_src0 / 1/2のいずれかが親時計として指定することができます。 dclk_vpx_src0 / 1/2の場合、VPLL、CPLL、GPLL、BPLL、およびLPLLは、その親時計として指定することができます。

それらの中、VPLL、CPLL、GPLL、BPLL、LPLLは、システムCRUのPLLであり、hdmi_phy_pllはHDMI PHYのPLLです。

VPLL には次の特徴があります。

この PLL は VOP に専用に割り当てることができます。

あらゆる周波数の出力をサポートします。

DTS のデフォルトでは VP2 に割り当てられます。

```text
&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_VPLL>;
};
```

CPLL、GPLL、BPLL、および LPLL には次の特性があります。

PLL を他の IP モジュールと共有する

任意の周波数分割はサポートされておらず、出力周波数は PLL 周波数の整数倍です

dclk_vp0/1/はGPLLにデフォルトで縛られます

このうち、BPLL と LPLL はあまり使用されていません。 BPLL はデフォルトで CPU によって使用されます。 VOP がこれを使用する必要がある場合は、CPU の PLL を PVTPLL に切り替える必要があります。さらに、BPLL の周波数分周は 2、3、4、6、または 8 の倍数のみです。

各ビデオ ポートのデフォルトの親クロックのバインド関係は次のとおりです。

![出典図:4.5.5.1 RK3576 DCLKの概要; PDF p. スコア: 43](/docs/rockchip-drm-display-driver/assets/en-p43-X323.webp)

hdmi_phy_pllの特徴は次のとおりです。

1. 任意の周波数分割をサポート

2. HDMI が動作していない場合、VOP は PLL を排他的に使用します。 HDMI が動作しているときは、PLL を HDMI PHY と共有します。

3. HDMI と EDP は PHY を共有します。 EDP​​ が動作している場合、VOP は PHY 上の PLL を使用できません。

hdmi_phy_pllの2番目の3番目の特性は、使用中のいくつかの制限をもたらします。 たとえば:

1 円 HDMIが動作し、ビデオポート0がHDMIに縛られるとき、各ビデオポートがhdmi_phy_pll(ビデオポート1/2に縛られた場合の類似)を使用できるシナリオ

| HDMI PHY PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy_pll | DCLK &lt;= 600MHz、利用可能。 DCLK &gt; 600MHz、使用不可 | 利用不可 | 利用不可 |

. . EDP が動作し、ビデオポート0 が EDP にバインドされると、各ビデオポートが hdmi_phy_pll を使うことができるシナリオ(ビデオポート1/2 にバインドしたときに類似)

| HDMI PHY PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy_pll | 利用不可 | 利用不可 | 利用不可 |

CPLL、GPLL、BPLL、LPLLは、ビデオポートdclkソースとして使用したときに任意の周波数分を取得することはできません。 正確な周波数分割が必要で、使用制限が満たされた場合、hdmi_phy_pllはビデオポートdclkの親時計として使用できます。 現在、hdmi_phy_pllの3つの利用戦略があります。

1. 静的割り当て戦略。つまり、hdmi_phy_pllはビデオポートにバインドされ、ビデオポートは固定的にhdmi_phy_pllをdclkソースとして使用しています。

2. HDMIインターフェースに縛られたダイナミックな割り当て戦略。つまり、hdmi_phy_pllはHDMIインターフェイスにバインドされています。 hdmi_phy_pllはHDMIインタフェースを使用するビデオポートにのみ割り当てられ、このビデオポートは、DclkソースとしてCRU PLLまたはhdmi_phy_pllを使用するかどうかを動的に選択できます。

3. ダイナミックな割り当て戦略。 hdmi_phy_pllは、利用可能なすべてのVPとインタフェースにオープンしています。 この動的配分戦略は最も複雑であり、アプリケーションは、インターフェイスとビデオポートの有効化がhdmi_phy_pllの使用で競合につながるかどうかを考慮する必要があります。 現在、NVR製品のみが提供されます。

一般的な製品で使用されている dclk ソースの割り当て方式は、最初の 2 つで要件を満たすことができます。

##### 4.5.5.2 RK3576 VOP DCLK静的配分戦略 {#4552-rk3576-vop-dclk-static-allocation-strategy}

静的割り当て戦略には次の制限があります。

1\. 通常のケースでは、hdmi_phy_pllは1つのビデオポート(VP0、VP1、VP2を含む)にのみ割り当てることができます。

. . HDMI インターフェイスが動作する際、対応する hdmi_phy_pll は、対応するビデオポートにのみ割り当てられます。

この HDMI インターフェイスに接続しないと、dclk ソースとして使用されません。

3\。 HDMIインターフェイスが動作し、対応するhdmi_phy_pllがこのHDMIインターフェイスに対応するビデオポートに割り当てられている場合、出力解像度のピクセルクロックは600MHzを上回ることはできません。

4\. EDP インターフェイス(HDMI インターフェイスで phy を紐付ける)が動作する場合、対応する hdmi_phy_pll は、ビデオポートの dclk ソースとして使用できません。

静的割り当てとは、ビデオ ポート dclk 親を dtsi にバインドすることを意味します。バインディング関係は、dtsi で構成された後は変更されません。

```text
&hdptxphy_hdmi {
  status = "okay";
};

&vp0 {
  assigned-clocks = <&cru DCLK_VP0>;
  assigned-clock-parents = <&hdptxphy_hdmi>;
};
```

上記では、dclk_vp0の親時計はhdmi_phy_pllにバインドされています。

構成の有効性は、次のようにクロック ツリーを通じて確認できます。

```text
rk3588_s:/ # cat /sys/kernel/debug/clk/clk_summary | grep "hdmiphy" -A 4
    clk_hdmiphy_pixel0 1   2    0     132000000 0   0  50000  ?
 27da0000.hdmi      link_clk

 display-subsystem  hdmi0_phy_pll

 hdmi@27da0000      no_connection_id
 deviceless         no_connection_id
      dclk_vp0        1    3    0     132000000 0   0  50000  Y
   27d00000.vop       dclk_vp0
```

上記と同様に、親時計の結合は効果をとり、dclk_vp0 の現在のクロックレートは 132MHz です。ここでクロックレートは、ログプリントから得られるクロックレートと同じです。

次のログでは、最後の行はdclk_vp0を132000000に設定し、132000000は132MHzを設定し、実際の出力も、クラックツリーから得られると同じである132MHzです。

```text
[  5.598827][ T331] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 1080x1920p60, type: 16(if:MIPI0, flag:0x0) for vp0 dclk: 132000000
[  5.599012][ T331] rockchip-hdptx-phy-hdmi 2b000000.hdmiphy: hdptx_ropll_cmn_config bus_width:0 rate:742500
[  5.599185][ T331] rockchip-hdptx-phy-hdmi 2b000000.hdmiphy: hdptx phy pll locked!
[  5.599237][ T331] rockchip-hdptx-phy-hdmi 2b000000.hdmiphy: hdptx_ropll_cmn_config bus_width:0 rate:1320000
[  5.599415][ T331] rockchip-hdptx-phy-hdmi 2b000000.hdmiphy: hdptx phy pll locked!
[  5.599423][ T331] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vp0 to 132000000, get 132000000
```

##### 4.5.5.3 RK3576 VOP DCLKのHDMIインターフェイスへの動的配分の作戦の境界 {#4553-rk3576-vop-dclk-dynamic-allocation-strategy-bound-to-hdmi-interface}

hdmi_phy_pllはHDMIインターフェイスを使用するビデオポートにのみ割り当てることができます。 このビデオポートは、CRU PLLとHDMIインターフェースの動作モードに応じてhdmi_phy_pllの間で動的にdclkソースを切り替えることができます。 対応する構成は次のとおりです。

```text
&hdptxphy_hdmi {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi>;
  clock-names = "hdmi0_phy_pll";
};
```

上記の設定では、HDMI0 が VP0 にバインドされている場合、対応する dclk ソースは、次のテーブルに示すように、解像度のピクセルクロックに従って切り替えられます。

|  | ピクセルクロック &gt; 600MHz | ピクセルクロック &lt; 600MHz |
| --- | --- | --- |
| VP0--&gt;HDMI0 | CRU PLL | hdmi0 phy pll |

##### 4.5.5.4 RK3576 VOP DCLKダイナミックアロケーション戦略 {#4554-rk3576-vop-dclk-dynamic-allocation-strategy}

動的バインディング戦略を使用するには、dtsi で次の構成が必要です。

```text
&hdptxphy_hdmi {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi>;
  clock-names = "hdmi0_phy_pll";
};
&vop {
  rockchip,extend-phy-pll-shared-mode;
};
```

dts 設定から、2 番目の戦略と比較すると、動的割り当てテストには、vop ノードの下に設定された追加の Rockchip,extend-phy-pll-shared-mode プロパティのみがあることがわかります。

任意の周波数分割を実行できる PLL ソースは限られており、HDMI PHY での PLL の使用には一定の制限があるため、動的割り当て戦略は比較的複雑です。同時に、動的割り当て戦略にはビジネス シナリオに対して一定の制限があります。

ビデオ ポートが有効になるたびに、次の戦略に従ってビデオ ポート dclk の動的バインディングが実行されます。

1\. HDMI(同じビデオポートの下にぶら下げするDPまたはMIPIを含むpossally)は、以下の1つのビデオポート(0 / 2 / 2 / 2)に接続され、VP_Aと呼ばれ、dclkは600MHz以下です。

hdmi_phy_pllが他のビデオポートによって構成され、使用されていない場合、VP_Aはhdmi_phy0_pllを使用します;

他のビデオポートでhdmi_phy_pllを設定して使用している場合、エラーが報告されます。

. . 1つのビデオポート(0/1/2)に接続されるときだけDP:

ビデオ ポートがビデオ ポート 2 の場合は、デフォルトで設定された dclk 親クロック、つまり VPLL を使用します。

他のビデオポートではhdmi_phy_pllが使用されていない場合、hdmi_phy_pllの使用を優先します。それ以外の場合は、デフォルトの設定されたdclk親時計を使用します。

必要な dclk が 4k@60Hz を超える場合は、デフォルトの PLL を使用します。

動的設定戦略によると、hdmi_phy0_pllのほとんどを作るために、以下の提案は実際の使用のために与えられます:

HDMI に対応する VP は、親クロックを VPLL に設定しないようにする必要があります。

RK3576のいくつかのアプリケーションシナリオでは、ビデオポートとディスプレイインターフェイスの次の構成提案が提供されます。

HDMI インターフェース出力が 1 つ、DP インターフェース出力が 1 つある場合:

| ビデオポート | インターフェース構成 1 | インターフェース構成 2 |
| --- | --- | --- |
| ビデオポート0 | HDMI | その他のディスプレイインターフェイス |
| ビデオポート1 | その他のディスプレイインターフェイス | HDMI |
| ビデオポート2 | DP | DP |

この設定では、DP は VP2 で VPLL を使用し、HDMI は VP0 で hdmi_phy_pll を使用します。そのため、両方のインターフェイスは正確な周波数を得ることができます。

DPの親時計がVPLLでなければ、hdmi_phy_pllを入手しようとします。この時点でhdmi_phy_pllがHDMIによって占有されている場合、次のプロンプトが表示されます。

```text
[ 71.673928][ T397] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 2560x1440p60, type: 1lag:0x0) for vp1 dclk: 241500000
[ 71.674040][ T397] [drm] No free hdmi phy pll for DP, use default parent
[ 71.674088][ T397] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vp1 to 241500000, get 23760
```

この場合、DP は現在のデフォルトのクロック親を使用するため、正確なクロック周波数を取得できない可能性があります。

##### 4.5.5.5 RK3576 VOP DCLKの配分の戦略の選択 {#4555-selection-of-rk3576-vop-dclk-allocation-strategies}

上記の 3 つの戦略は主に、HDMI および DP インターフェイスの任意の周波数分割の要件を満たすように設計されています。ほとんどのアプリケーション シナリオでは、HDMI インターフェイスの動的割り当て戦略で要件を満たすことができます。以下に、いくつかのシナリオにおける DCLK 割り当て戦略を示します。

(1) 3 つのポート出力、任意の周波数分割を満たすには DP および HDMI が必要

| ビデオポート | インターフェース |
| --- | --- |
| VP0 | HDMI |
| VP1 | DP |
| VP2 | DSI |

HDMIインターフェイスにバインドされたダイナミックなスイッチング戦略を使用します。 HDMIインターフェースのピクセルクロックが600MHzを上回らないとき、対応するVP0のdclkソースは、任意の周波数分を満たすhdmi phy pllを選択します。 ピクセルクロックが600MHzよりも大きい場合、整数部のCRU PLLを使用し、一部の非支持解像度をフィルタアウトします。 DPインターフェイスに対応するVP1のdclkソースは、任意の周波数分裂の要件を満たすVPLLを使用します。

DTS の構成は次のとおりです。

```text
&hdptxphy_hdmi {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi>;
  clock-names = "hdmi0_phy_pll";
};
&vp1 {
  assigned-clocks = <&cru DCLK_VP1_SRC>;
  assigned-clock-parents = <&cru PLL_VPLL>;
};
```

(2)デュアル4K構成シナリオ、DPインターフェイスとメイン画面として。このシナリオは、VP0出力をDP + HDMI、またはVP0出力をDPおよびVP1出力にHDMIをサポートしています。そして、VP0とVP1出力の両方のピクセルクロックは600MHz下にあります。これらの2つのシナリオは切り替えることができ、両方の周波数をサポートする必要があります。

| ビデオポート | インターフェース |
| --- | --- |
| VP0 | DP + HDMI |

または

| ビデオポート | インターフェース |
| --- | --- |
| VP0 | DP |
| VP1 | HDMI |

このシナリオでは、HDMI インターフェイスは VP を切り替える可能性があるため、静的割り当て戦略を使用します。 VP0 の dclk ソースは VPLL を使用するように固定され、 VP1 の dclk ソースは hdm phy pll を使用するように固定されます。 DTS の設定は次のとおりです。

```text
&hdptxphy_hdmi {
  status = "okay";
};

&vp0 {
  assigned-clocks = <&cru DCLK_VP0_SRC>;
  assigned-clock-parents = <&cru PLL_VPLL>;
};
&vp1 {
  assigned-clocks = <&cru DCLK_VP1>;
  assigned-clock-parents = <&hdptxphy_hdmi>;
};
```

(3)インターフェイスがVPを任意に転換し、別のインターフェイスの任意頻度分部の条件を満たすことができるScenarios。 つまり、異なるインタフェースは、使用のために異なるVP間で切り替えることができます。 これは比較的複雑な使用シナリオです(現在NVRのシナリオでのみ使用されます)。 例えば、HDMI/DP/DSI は、このシナリオで VP0/1/2 を使用するすべてのスイッチを使用できます。

| ビデオポート | インターフェース |
| --- | --- |
| VP0, VP1, VP2 | HDMI |
| VP0, VP1, VP2 | DP |
| VP0, VP1, VP2 | DSI |

このシナリオでは、次の動的割り当て戦略を使用します。 DTS の構成は次のとおりです。

```text
&hdptxphy_hdmi {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi>;
  clock-names = "hdmi0_phy_pll";
};
&vop {
  rockchip,extend-phy-pll-shared-mode;
};

&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_VPLL>;
};
```

上記の設定では、まず、DP は VP2 と HDMI のみが VP0 を使用するものと仮定します。dclk のソース結合関係は次のようになります。

| ルート | dclkソース |
| --- | --- |
| 大画像 : VP0-&gt;HDMI | HDMI PLL |
| VP2-&gt;DP | VPLL |

その後、HDMIがプラグを外すと、DPはVP1に接続され、DSIはVP2に接続され、DPはHDMI phy pllを使用し、DSIはVPLLを使用します。

| ルート | dclkソース |
| --- | --- |
| VP1-&gt;DP | HDMI PLL |
| VP2-&gt;DSI | VPLL |

このシナリオの動的割り当て戦略では、HDMI インターフェイスが VP を使用する場合、対応する hdmi phy pll が選択され、hdmi phy pll が他のインターフェイスによって使用されないようにする必要があります。非 HDMI インターフェイスが VP を使用する場合、対応する VP ソースが VPLL ではなく、hdmi phy pll が他のインターフェイスによって占有されていない場合、hdmi phy pll を dclk ソースとして使用できます。動的割り当て戦略を使用する場合、アプリケーションは、HDMI インターフェイスを有効にする前に、対応する hdmi phy PLL が他のインターフェイスによって占有されていないことを確認する必要があります。

#### 4.5.6 RK3588 VOP DCLKの配分の作戦 {#456-rk3588-vop-dclk-allocation-strategy}

##### 4.5.6.1 RK3588 DCLK の概要 {#4561-rk3588-dclk-overview}

RK3588は4つのビデオポートを持っています。 各ビデオポートのdclkツリーは、次の図に示されています。

![出典図:4.5.6.1 RK3588 DCLKの概要; PDF p. 人件数: 48](/docs/rockchip-drm-display-driver/assets/en-p48-X338.webp)

dclk_vp0/1/2 では、hdmi_phy0_pll、hdmi_phy1_pll、dclk_vpx_src0/1/2 は親時計として指定できます。dclk_vpx_src0/1/2、V0PLL、CPLL、GPLL、AUPLL は親時計として指定できます。

dclk_vp3、V0PLL、CPLL、GPLL、AUPLLは親時計として指定できます。

V0PLL、CPLL、GPLL、AUPLLはシステムCRUのPLLであり、hdmi_phy0_pllおよびhdmi_phy1_pllはHDMI PHYのPLLです。

V0PLL の特性は次のとおりです。

1. この PLL は通常、VOP に専用に割り当てられます。

2. あらゆる周波数をサポートします。

3. デフォルトでは dts で dclk_vp2 にバインドされ、コードは次のようになります。

```text
vp2: port@2 {
  assigned-clocks = <&cru DCLK_VOP2_SRC>;
  assigned-clock-parents = <&cru PLL_V0PLL>;
}
```

CPLL、GPLL、AUPLL の特徴は次のとおりです。

1. PLL を他の IP モジュールと共有します。

2. 任意の周波数分割はサポートされておらず、出力周波数は PLL 周波数の整数倍です。

3. dclk_vp0/1/3 は GPLL にデフォルトで縛られます。

各ビデオ ポートのデフォルトの親クロックのバインド関係は次のとおりです。

![出典図:4.5.6.1 RK3588 DCLKの概要; PDF p. 日 時 時 分](/docs/rockchip-drm-display-driver/assets/en-p49-X343.webp)

hdmi_phy0_pll と hdmi_phy1_pll の特徴は次のとおりです。

1. 任意の周波数分割をサポートします。

2. HDMI が動作していない場合、VOP は PLL を独占的に占有します。 HDMI が動作している場合、VOP は PLL を HDMI PHY と共有します。

3. HDMI と EDP は PHY を共有します。 EDP​​ が動作している場合、VOP は PHY 上の PLL を使用できません。

hdmi_phy0_pllとhdmi_phy1_pllの2番目の3番目の特性は、使用中の制限を導きます。 たとえば:

1 円 HDMI0が動作しているとビデオポート0はHDMI0にバインドされ、各ビデオポートがhdmi_phy0_pllとhdmi_phy1_pll(ビデオポート1/2にバインドしたときに類似)

| HDMI PHY PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | DCLK &lt;= 600MHz、利用可能。 DCLK &gt; 600MHz、使用不可 | 利用不可 | 利用不可 |
| hdmi_phy1_pll | 利用可能 | 利用可能 | 利用可能 |

. . HDMI1が動作しているとビデオポート0はHDMI1にバインドされ、各ビデオポートがhdmi_phy0_pllとhdmi_phy1_pll(ビデオポート1/2にバインドしたときに類似)

| HDMI PHY PLL | VP0 DCLKの特長 | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | 利用可能 | 利用可能 | 利用可能 |
| hdmi_phy1_pll | DCLK &lt;= 600MHz、使用可能 DCLK &gt; 600MHz、使用不可 | 利用不可 | 利用不可 |

3\. . HDMI0とHDMI1が同時に機能し、両方ともビデオポート0にバインドされるとき、ビデオポートがhdmi_phy0_pllとhdmi_phy1_pll(ビデオポート1/2にバインドしたときに類似)を使用できるシナリオ

| HDMI PHY PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | DCLK &lt;= 600MHz、利用可能。 DCLK &gt; 600MHz、使用不可 | 利用不可 | 利用不可 |
| hdmi_phy1_pll | DCLK &lt;= 600MHz、利用可能。 DCLK &gt; 600MHz、使用不可 | 利用不可 | 利用不可 |

4 円 EDP0が動作しているとビデオポート0はEDP0にバインドされ、各ビデオポートがhdmi_phy0_pllとhdmi_phy1_pll(ビデオポート1/2にバインドしたときに類似)

| HDMI PHY PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | 利用不可 | 利用不可 | 利用不可 |
| hdmi_phy1_pll | 利用可能 | 利用可能 | 利用可能 |

5 円 EDP1が動作しているとビデオポート0はEDP1にバインドされ、各ビデオポートがhdmi_phy0_pllとhdmi_phy1_pll(ビデオポート1/2にバインドしたときに類似)

| HDMI PHY PLL | VP0 DCLKの特長 | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | 利用可能 | 利用可能 | 利用可能 |
| hdmi_phy1_pll | 利用不可 | 利用不可 | 利用不可 |

6 円 EDP0とEDP1が同時に機能し、両方ともビデオポート0にバインドされるとき、ビデオポートがhdmi_phy0_pllとhdmi_phy1_pll(ビデオポート1/2にバインドしたときに類似)を使用できるシナリオ

| HDMI PHY PLL | VP0_DCLK | VP1_DCLK | VP2_DCLK |
| --- | --- | --- | --- |
| hdmi_phy0_pll | 利用不可 | 利用不可 | 利用不可 |
| hdmi_phy1_pll | 利用不可 | 利用不可 | 利用不可 |

CPLL、GPLL、AUPLLは、ビデオポートのdclkソースとして使用したときに任意の周波数分を達成することはできません。 正確な周波数分割が必要で、使用制限が満たされた場合、hdmi_phy0_pll または hdmi_phy1_pll は、ビデオポートの親時計として使用できます。 現在、hdmi_phy_pll の3つの利用戦略があります。

1. 静的割り当て戦略。つまり、hdmi_phy_pllはビデオポートにバインドされ、ビデオポートは固定的にhdmi_phy_pllをdclkソースとして使用しています。

2. HDMIインターフェイスに境界する動的割り当て戦略。つまり、hdmi_phy_pllはHDMIインタフェースにバインドされます。 hdmi_phy_pllはHDMIインターフェースを使用するビデオポートにのみ割り当てられ、このビデオポートは、DclkソースとしてCRU PLLまたはhdmi_phy_pllを使用するかどうかを動的に選択できます。

3. ダイナミックな割り当て戦略。 hdmi_phy_pllは、利用可能なすべてのVPとインタフェースにオープンしています。 この動的配分戦略は最も複雑であり、アプリケーションはインターフェイスとビデオポートの有効化がhdmi_phy_pllの使用で競合につながるかどうかを考慮する必要があります。 現在、NVR製品のみが提供されています。

一般的な製品で使用されている dclk ソースの割り当て方式は、最初の 2 つで要件を満たすことができます。

##### 4.5.6.2 RK3588 VOP DCLK静的配分戦略 {#4562-rk3588-vop-dclk-static-allocation-strategy}

静的割り当て戦略には次の制限があります。

1. 通常のケースでは、hdmi_phy_pll は 1 つのビデオポート (VP0、VP1、VP2) にのみ割り当てられます。

2. HDMI インターフェイスが動作する場合、対応する hdmi_phy_pll は、この HDMI インターフェイスに対応する Video Port にのみ割り当てられるか、dclk ソースとして使用することはできません。

3. HDMIインターフェースが動作し、対応するhdmi_phy_pllがこのHDMIインターフェイスに対応したビデオポートに割り当てられている場合、出力解像度のピクセルクロックは600MHzを上回ることはできません。

4. EDP インターフェイス(HDMI インターフェイスで phy を紐付ける)が動作するとき、対応する hdmi_phy_pll は、ビデオポートの dclk ソースとして使用できません。

静的割り当てとは、ビデオ ポート dclk 親を dtsi にバインドすることを意味します。バインディング関係は、dtsi で構成された後は変更されません。

カーネル 5.10 のリファレンス構成は次のとおりです。

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&hdptxphy_hdmi_clk0 {
  status = "okay";
};

&hdptxphy_hdmi_clk1 {
  status = "okay";
};

&vp0 {
  assigned-clocks = <&cru DCLK_VOP0>;
  assigned-clock-parents = <&hdptxphy_hdmi_clk0>;
};
&vp1 {
  assigned-clocks = <&cru DCLK_VOP1>;
  assigned-clock-parents = <&hdptxphy_hdmi_clk1>;
};
```

カーネル バージョン 6.1 以降のリファレンス構成は次のとおりです。

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&vp0 {
  assigned-clocks = <&cru DCLK_VOP0>;
  assigned-clock-parents = <&hdptxphy_hdmi0>;
};

&vp1 {
  assigned-clocks = <&cru DCLK_VOP1>;
  assigned-clock-parents = <&hdptxphy_hdmi1>;
};
```

上記では、dclk_vp0の親時計はhdmi_phy0_pllにバインドされ、dclk_vp1の親時計はhdmi_phy1_pllにバインドされています。

構成の有効性は、次のようにクロック ツリーを通じて確認できます。

```text
rk3588_s:/ # cat /sys/kernel/debug/clk/clk_summary | grep "hdmiphy" -A 1
    clk_hdmiphy_pixel1 0    1     0      0     0   0 50000
      dclk_vop1        0    3     0      0     0   0 50000
    clk_hdmiphy_pixel0 1    1     0 148500000  0   0 50000
      dclk_vop0        2    5     0 148500000  0   0 50000
```

上記と同様に、親時計の結合は効果をとり、dclk_vp0 の現在のクロックレートは 148.5MHz です。ここでクロックレートは、ログプリントから得られるクロックレートと同じです。

次のログでは、最後の行 set dclk_vop0 to 148500000, get 148500000 は 148.5MHz を設定することを意味し、実際の出力も 148.5MHz であり、clk ツリーから取得したものと同じです。

```text
[ 270.974623][ T381] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 1920x1080p60, type: 11(if:800) for vp0 dclk: 148500000
[ 270.974837][ T381] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out0 div: 0 dclk_core0 div: 2
[ 270.974891][ T381] rockchip-hdptx-phy-hdmi fed60000.hdmiphy: hdptx_ropll_cmn_config bus_width:16a8c8 rate:1485000
[ 270.975264][ T381] rockchip-hdptx-phy-hdmi fed60000.hdmiphy: hdptx phy pll locked!
[ 270.975304][ T381] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vop0 to 148500000, get 148500000
```

##### 4.5.6.3 RK3588 VOP DCLKとHDMIインターフェイスを結合するための動的配分戦略 {#4563-dynamic-allocation-strategy-for-binding-rk3588-vop-dclk-and-hdmi-interface}

hdmi_phy_pllは、HDMIインタフェースを使用するビデオポートにのみ割り当てることができます。 このビデオポートは、CRU PLLとHDMIインターフェースの動作モードに応じてHDMI phy pllの間で動的にdclkソースを切り替えることができます。 対応するカーネル 5.10構成は次のとおりです。

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&hdptxphy_hdmi_clk0 {
  status = "okay";
};

&hdptxphy_hdmi_clk1 {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi_clk0>, <&hdptxphy_hdmi_clk1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};
```

カーネル バージョン 6.1 以降のリファレンス構成は次のとおりです。

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>, <&hdptxphy_hdmi1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};
```

上記の構成の場合、HDMI0 が VP0 にバインドされ、HDMI1 が VP1 にバインドされている場合、次の表に示すように、対応する dclk ソースは解像度のピクセル クロックに従って切り替わります。

|  | ピクセルクロック &gt; 600MHz | ピクセルクロック &lt; 600MHz |
| --- | --- | --- |
| VP0--&gt;HDMI0 | CRU PLL | hdmi0 phy pll |
| VP1--&gt;HDMI1 | CRU PLL | HDMI1 PLL |

##### 4.5.6.4 RK3588 VOP DCLK 動的配分の作戦 {#4564-rk3588-vop-dclk-dynamic-allocation-strategy}

動的割り当てに対応するカーネル 5.10 構成は次のとおりです。

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&hdptxphy_hdmi_clk0 {
  status = "okay";
};

&hdptxphy_hdmi_clk1 {
  status = "okay";
};

&display_subsystem {
  clocks = <&hdptxphy_hdmi_clk0>, <&hdptxphy_hdmi_clk1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};
&vop {
  rockchip,extend-phy-pll-shared-mode;
};
```

カーネル バージョン 6.1 以降のリファレンス構成は次のとおりです。

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>, <&hdptxphy_hdmi1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};

&vop {
  rockchip,extend-phy-pll-shared-mode;
};
```

dts 設定から、2 番目の戦略と比較すると、動的割り当てテストには、vop ノードの下に設定された追加の Rockchip,extend-phy-pll-shared-mode プロパティのみがあることがわかります。

任意の周波数分割を実行できる PLL ソースは限られており、HDMI PHY での PLL の使用には一定の制限があるため、動的割り当て戦略は比較的複雑です。同時に、動的割り当て戦略にはビジネス シナリオに対して一定の制限があります。

ビデオ ポートが有効になるたびに、次の戦略に従ってビデオ ポート dclk の動的バインディングが実行されます。

1\. HDMI0とHDMI1(同じビデオポートの下にぶら下げするDPまたはMIPIを含む)は同じビデオポート(0 / 2 / 2)に接続され、dclkは600MHzの下にある:

1.1 hdmi_phy0_pllとhdmi_phy1_pllが他のビデオポートによって使用されていない場合、現在のビデオポートdclkの親時計としてhdmi_phy0_pllを使用し、hdmi_phy0_pllおよびhdmi_phy1_pllは他のビデオポートでは使用できません。

1.2 他のビデオポートでhdmi_phy0_pllかhdmi_phy1_pllが使用されている場合、エラーが報告されます。

2\. HDMI0(同じビデオポートの下にぶら下げするDPまたはMIPIを含むpossally)は、以下の1つのビデオポート(0 / 1/2)に接続され、VP_Aと呼ばれ、dclkは600MHz以下です。

2.1 hdmi_phy0_pllとhdmi_phy1_pllの両方が存在し、hdmi_phy0_pllは他のビデオポートでは使用されていない場合、VP_Aはhdmi_phy0_pllを使用し、hdmi_phy0_pllは他のビデオポートで使用できません。

2.2 hdmi_phy0_pllとhdmi_phy1_pllの両方が存在し、hdmi_phy0_pllは別のビデオポート(VP_B)、およびhdmi_phy1_pllがアイドルであるとき、VP_Bはhdmi_phy0_pllをあきらめ、hdmi_phy1_pllを使用し、VP_Aはhdmi_phy0_pllを使用します。

2.3 hdmi_phy0_pllとhdmi_phy1_pllの両方が存在し、他のビデオポートによって使用される場合、エラーが報告されます。

2.4 他のビデオポートでhdmi_phy0_pllだけを設定し、使用されていない場合、VP_Aはhdmi_phy0_pllを使用します。

2.5 他のビデオポートでhdmi_phy0_pllのみの設定と使用している場合、エラーが報告されます。

3\. HDMI1 (同じビデオポートの下でぶら下げるDPまたはMIPIを含むpossally)は1つのビデオポート(0 / 2 / 2)に接続され、dclkは600MHzの下のものです、戦略は2に似ており、詳細に記載されていない。

4 円 1つのビデオポート(0/1/2)に接続されるときだけDP:

4.1 ビデオ ポートがビデオ ポート 2 の場合、デフォルトで設定された dclk 親クロックを使用します。

4.2 hdmi_phy0_pll または hdmi_phy1_pll のいずれかが他のビデオポートによって使用されていない場合、hdmi_phy0_pll または hdmi phy1_pll を使用する優先順位を付与します。それ以外の場合は、デフォルトの設定された dclk 親時計を使用します。

必要な dclk が 4k@60Hz を超える場合は、デフォルトの PLL を使用します。

動的設定戦略によると、hdmi_phy0_pllとhdmi_phy1_pllのほとんどを作るために、以下の提案は実際の使用のために与えられています。

1. HDMI0とHDMI1は、ビデオポート2で空にしないでください。

2. HDMI0とHDMI1は同じビデオポートに掛けないようにしてください。

一部のアプリケーション シナリオでは、ビデオ ポートとディスプレイ インターフェイスに関する次の構成提案が提供されます。

HDMI インターフェイスが 2 つと DP インターフェイス出力が 1 つある場合:

| ビデオポート | インターフェース構成 1 | インターフェース構成 2 |
| --- | --- | --- |
| ビデオポート0 | HDMI0 | HDMI1 |
| ビデオポート1 | HDMI1 | HDMI0 |
| ビデオポート2 | DP0/DP1 | DP0/DP1 |

2 つの DP インターフェイスと 1 つの HDMI インターフェイス出力がある場合:

| ビデオポート | インターフェース構成 1 | インターフェース構成 2 | インターフェイス構成 3 | インターフェイス構成 4 |
| --- | --- | --- | --- | --- |
| ビデオポート0 | HDMI0/1 | HDMI0/1 | DP0 | DP1 |
| ビデオポート1 | DP0 | DP1 | HDMI0/1 | HDMI0/1 |
| ビデオポート2 | DP1 | DP0 | DP1 | DP0 |

より多くのアプリケーション シナリオについては、動的割り当て戦略を参照して合理的な構成を行う必要があります。

動的割り当て戦略により、両方の HDMI PHY PLL が占有される状況が発生する可能性があります。このとき、HDMI PHY PLL の占有情報がログに出力されます。

```text
[ 220.692900][ T383] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 1920x1080p60, type: 11(if:1000) for vp1 dclk: 148500000
[ 220.693048][ T383] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out1 div: 0 dclk_core1 div: 2
[ 220.693094][ T383] [drm:vop2_clk_set_parent_extend.isra.61] *ERROR* hdmi1 phy pll is used by vp0:vp2
```

上記では、hdmi_phy0_pllはビデオポート0で占めていることを意味し、hdmi_phy1_pllはビデオポート2によって占有されています。

たとえば、HDMI PHY PLL が 1 つだけ設定されている場合は、次のようになります。

```text
&display_subsystem {
     clocks = <&hdptxphy_hdmi_clk0>;
     clock-names = "hdmi0_phy_pll";
};
```

次のログが表示された場合、hdmi_phy0_pll が Video Port2 で占有されていることを示します。

```text
[ 35.059306][ T386] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to 1920x1080p60, type: 11(if:800) for vp0 dclk: 148500000
[ 35.059416][ T386] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out0 div: 0 dclk_core0 div: 2
[ 35.059447][ T386] [drm:vop2_clk_set_parent_extend.isra.61] *ERROR* hdmi0: phy pll is used by vp2
```

##### 4.5.6.5 RK3588 VOP DCLKの配分の作戦の選択 {#4565-selection-of-rk3588-vop-dclk-allocation-strategy}

上記 3 つの戦略は主に、HDMI および DP インターフェイスを任意の周波数で分割できるという要件を満たすように設計されています。 HDMI インターフェイスの動的割り当て戦略は、ほとんどのアプリケーション シナリオの要件を満たすことができます。以下に、いくつかのシナリオにおける DCLK 割り当て戦略を示します。

(1) 4 つのビデオ ポートが出力され、周波数分割をサポートするには DP と HDMI の両方が必要です。

| ビデオポート | インターフェース |
| --- | --- |
| VP0 | HDMI0 |
| VP1 | HDMI1 |
| VP2 | DP0 |
| VP3 | DSI0 |

HDMIインターフェイスの動的切換戦略を使用してください。 HDMIインタフェースのピクセルクロックが600MHzに下がり、任意の周波数分裂をサポートできるdclkソースとしてhdmi phy pllを選択します。ピクセルクロックが600MHzよりも大きい場合、または等しい場合は、CRU PLLを使用して、いくつかの非サポートされている解像度をフィルタアウトします。DP0インタフェースに対応するVP2については、任意の要件を満たすようにしてください。

カーネル バージョン 6.1 以降の DTS 構成は次のとおりです。

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>, <&hdptxphy_hdmi1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};
&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

(2) 4 つのビデオ ポートが出力され、周波数分割をサポートするには DP と HDMI の両方が必要です。

| ビデオポート | インターフェース |
| --- | --- |
| VP0 | HDMI0 |
| VP1 | DP0 |
| VP2 | DP1 |
| VP3 | DSI0 |

HDMI インターフェースの動的スイッチング戦略を使用します。 HDMI0 インターフェイスのピクセル クロックが 600MHz を超えない場合は、任意の周波数分割をサポートできる VP0 の dclk ソースとして HDMI phy PLL を選択します。ピクセル クロックが 600MHz 以上の場合、整数分周に CRU PLL を使用して、サポートされていない解像度の一部を除外します。 DP0 インターフェイスの場合は、VP1 の dclk ソースとして hdmi phy1 pll を使用し、DP1 インターフェイスの場合は、VP2 の dclk ソースとして V0PLL を使用します。これにより、あらゆる周波数分割の要件を満たすことができます。

カーネル バージョン 6.1 以降の DTS 構成は次のとおりです。

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>;
  clock-names = "hdmi0_phy_pll";
};

&vp1 {
  assigned-clocks = <&cru DCLK_VP1>;
  assigned-clock-parents = <&hdptxphy_hdmi1>;
};
&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

(3)インターフェイスがVPsを任意に転換し、別のインターフェイスのためのあらゆる頻度分の条件を満たすことができるScenarios。 つまり、異なるインタフェースは異なるVPを切り替えて使用することがあります。 これは比較的複雑なシナリオです(現在NVRのシナリオでのみ使用されます)。 例えば、HDMI/DP/DSI は、このシナリオで VP0/1/2 を切り替えて使用できます。

| ビデオポート | インターフェース |
| --- | --- |
| VP0, VP1, VP2 | HDMI0 |
| VP0, VP1, VP2 | HDMI1 |
| VP0, VP1, VP2 | DP0 |
| VP0, VP1, VP2 | DP1 |

このシナリオでは、次の動的割り当て戦略を使用します。カーネル バージョン 6.1 以降の DTS 構成は次のとおりです。

```text
&hdptxphy_hdmi0 {
  status = "okay";
};

&hdptxphy_hdmi1 {
  status = "okay";
};
&display_subsystem {
  clocks = <&hdptxphy_hdmi0>, <&hdptxphy_hdmi1>;
  clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};

&vop {
  rockchip,extend-phy-pll-shared-mode;
};

&vp2 {
  assigned-clocks = <&cru DCLK_VP2_SRC>;
  assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

上記設定では、HDMI0 が VP0 を使用したこと、HDMI1 は VP1 を使用し、DP0 は VP1 を利用しています。

| ルート | dclkソース |
| --- | --- |
| VP0-&gt;HDMI0 | HDMI phy0 PLL |
| VP1-&gt;HDMI1 | HDMI phy1 PLL |
| VP2-&gt;DP0 | V0PLL |

その後、HDMI0とHDMI1の両方が非プラグで、HDMI1は再接続され、VP0に最初に接続され、その後、DP1はVP1に接続されています。 dclkソースの割り当ては次のとおりです。

| ルート | dclkソース |
| --- | --- |
| VP0-&gt;HDMI1 | HDMI phy1 PLL |
| VP1-&gt;DP1 | HDMI phy0 PLL |
| VP2-&gt;DP0 | V0PLL |

上記の動的割り当て戦略のこのシナリオでは、HDMI インターフェイスが VP を使用する場合、対応する hdmi phy pll を選択し、hdmi phy pll が他のインターフェイスによって使用されないようにします。非 HDMI インターフェイスが VP を使用する場合、対応する VP ソースが V0PLL でなく、hdmi phy pll が他のインターフェイスによって占有されていない場合、hdmi phy pll を dclk ソースとして使用できます。動的割り当て戦略を使用する場合、アプリケーションは、HDMI インターフェイスを有効にする前に、対応する hdmi phy PLL が他のインターフェイスによって占有されていないことを確認する必要があります。

## 5. .. VOP 2.0 アーキテクチャに基づくマルチスクリーン表示 {#5-multi-screen-display-under-vop-20-architecture}

以前導入したように、マルチスクリーンの異なるディスプレイが達成されると、チップはVOP 1.0アーキテクチャを採用しているため、複数のVOPが一般的に必要です。したがって、VOP 1.0アーキテクチャプラットフォームでは、RK3288、RK3399、PX30サポートデュアルスクリーンの異なるディスプレイなどのデュアルVOPのみのチップのみが使用されます。

VOP 2.0 アーキテクチャを備えたチップの場合、統合ディスプレイ アーキテクチャの採用により、IP リソースをより効率的に使用できます。最も基本的な条件下では、達成できる独立したディスプレイ出力の数は、VOP 内のビデオ ポートの数と同じです。 VOP2 プラットフォーム ディスプレイ パスの章の内容によると、RK3568 プラットフォームには 3 つの独立したビデオ ポートがあり、RK3588 プラットフォームには 4 つの独立したビデオ ポートがあります。したがって、最も基本的な条件下では、RK3568 と RK3588 はそれぞれ 3 ウェイと 4 ウェイの独立したディスプレイ出力を実現できます。

### 5.1 コネクタミラー {#51-connector-mirror}

VOP2のコネクタミラー技術は、複数のディスプレイインターフェイスを同時に駆動し、同じ表示タイミングを出力し、同じコンテンツを表示することができます。

![ソースコード:5.1コネクタミラー、PDF p 83,00円](/docs/rockchip-drm-display-driver/assets/en-p58-X366.webp)

図のように、RK3588では、コネクタミラー技術を介して、2つのHDMI / eDPsは、VP0に接続され、2つのDPはVP1に接続され、2つのMIPI DSIはVP2に接続されています。 VP3は、BT656とBT1120を介して同時に7チャンネルを出力することができ、各ビデオディスプレイのタイミングで同じです。

このアプリケーション モードでは、ディスプレイ パスの各グループの最大解像度は、対応するビデオ ポートとディスプレイ インターフェイスの最大解像度によって制限されます。

この表示機能は、dts 設定を通じて有効にすることができます。 dts では、2 つのディスプレイ インターフェイスを同じ VP に接続するだけです。

```text
&hdmi0 {
     status = "okay";
};

&hdmi1 {
     status = "okay";
};

&hdmi0_in_vp0 {
     status = "okay";
};
&hdmi1_in_vp0 {
     status = "okay";
};

&hdmi0_in_vp1 {
     status = "disabled";
};
&hdmi0_in_vp2 {
     status = "disabled";
};

&hdmi1_in_vp1 {
     status = "disabled";
};

&hdmi1_in_vp2 {
     status = "disabled";
};
```

この構成はHDMI0およびHDMI1をVP0に接続し、コネクターミラー機能を可能にします。

現在、NVR SDK はこの機能をサポートしており、この機能をサポートするには Android を 1.4.15 以降の hwc バージョンに更新する必要があります。

### 5.2 コネクタの分割 {#52-connector-split}

VOP2が提供するコネクタスプリット機能は、mipiデュアルチャネルモードと同様の技術です。 1つのビデオポートの出力を2つのパスに水平に分割し、2つのディスプレイインターフェイスを同時に運転して同じ表示タイミングが独立したコンテンツを表示することができます。

![ソース図: 5.2 コネクタ分割; PDF p. 日 時 分](/docs/rockchip-drm-display-driver/assets/en-p60-X374.webp)

上の図に示すように、VP0 で分割モードが有効になっている場合、VP0 の出力は 2 つのディスプレイ インターフェイス (HDMI0/1、eDP0/1、または VP0 に接続できるその他のディスプレイ インターフェイス) を同時に駆動できます。 2 つの表示インターフェイスに表示される内容は、VP0 の出力内容を左右に分割したものです。たとえば、VP0 が 3840x1080 の解像度で出力する場合、2 つのディスプレイ インターフェイスはそれぞれ 1920x1080 で表示されます。

この技術により、7方向の独立表示出力をRK3588で展開できます。

各 VP の分割出力に参加する 2 つのディスプレイ インターフェイスでは、出力タイミングとフレーム レートが同じである必要があることに注意してください。

コネクタスプリット技術により、マルチスクリーンの異なる表示機能が拡張できます。現在、RK3588/RK3576のみがこの機能をサポートします。 コネクタスプリットは、インターフェイスタイプに応じて次の2つのモードに分けられます。

1 円 同じ表示インターフェイスのための割れたモード:ロックチップ、splitモード

(1) 1つのVPは2つのインターフェイス/スクリーンに正確に同じタイミングと接続されます; (2) 2つのスクリーンは左右半スクリーンのイメージをそれぞれ表示します; (3) DTS構成/EDIDは単一スクリーンのタイミングを読み、ドライバーはインターフェイスを呼ぶことによって2からVOPに乗る水平なタイミングを渡します:drm_mode_convert_to_split_mode(); (4)ソフトウェアは1つのコネクターを登録し、適用層は1つの表示装置を見ます;

このモードでは、dts 設定ファイルで、分割に参加している 2 つのディスプレイ インターフェイスが同じ VP に接続され、左側のディスプレイ インターフェイスの Rockchip,split-mode 属性がオンになります。

例えば、以下の設定に従って、VP0 の hdmi0 と hdmi1 の分割機能を有効にします。

```text
&hdmi0 {
     status = "okay";
};

&hdmi1 {
     status = "okay";
     rockchip,split-mode;
};
&hdmi0_in_vp0 {
     status = "okay";
};

&hdmi1_in_vp0 {
     status = "okay";
};
&hdmi0_in_vp1 {
     status = "disabled";
};

&hdmi0_in_vp2 {
     status = "disabled";
};
&hdmi1_in_vp1 {
     status = "disabled";
};

&hdmi1_in_vp2 {
     status = "disabled";
};
```

ドライバー実装では、上位層アプリケーションの適応を容易にし、MIPI デュアル チャネル テクノロジに可能な限り近づけると同時に、基礎となる実装の違いを保護するために、分割を実行する各ビデオ ポート上の 2 つのディスプレイ インターフェイスの DRM システムに 1 つのエンコーダーとコネクタのみが登録されます。したがって、ユーザー空間では、各 CRTC (ビデオ ポート) に対して 1 つのコネクタ デバイスのみが表示されます。この情報は、modetest の出力を通じて確認できます。

各画面が独立したディスプレイ デバイスに対応することを期待する Android アプリケーションの場合、Rockchip プラットフォーム上の Android hwc はそれに応じて最適化されています。具体的な内容については、ドキュメント《DrmHwc2 マルチ画面スティッチングと別表示機能解説》を参照してください。

. . 別の表示インターフェイスのための割れたモード:ロックチップ、デュアル・コレクターsplit

(1) 1つのVPは、異なるインタフェースとまったく同じタイミングで2つのインターフェイスに接続されています。 (2) 2つの画面は、それぞれ左右の画面イメージを表示します。 (3) DTS構成/EDIDは、単一の画面のタイミングを読み、ドライバは、インターフェイスを呼び出すことによって、2からVOPに乗った水平なタイミングを渡します: drm_mode_convert_to_split_mode() ; (4)ソフトウェアは2つのコネクタを登録し、アプリケーションレイヤーは2つのディスプレイデバイスを見ます。

Rockchip の分割モードとの主な違いは、2 つの異なるディスプレイ インターフェイスを使用していることです。 DRM フレームワークは 2 つのディスプレイ インターフェイスのドライバーを個別に管理する必要があるため、2 つのコネクタが登録され、アプリケーション層は 2 つのディスプレイ デバイスを認識します。このモードでは、対応するインターフェイス ノードの下で属性 Rockchip,dual-connector-split を設定することで機能をオンにすることができ、同時に属性 Rockchip,left-display を使用して左側の画面をマークすることができます。

たとえば、次の設定に従って VP0 の HDMI0 と DP0 のスプリット機能をオンにすると、HDMI0 は左半分の画面の画像を表示します。

```text
&hdmi0 {
     status = "okay";
     rockchip,dual-connector-split;
     rockchip,left-display;
};

&dp0 {
     status = "okay";
     rockchip,dual-connector-split;
};
&hdmi0_in_vp0 {
     status = "okay";
};

&dp0_in_vp0 {
     status = "okay";
};
&hdmi0_in_vp1 {
     status = "disabled";
};

&hdmi0_in_vp2 {
     status = "disabled";
};

&dp0_in_vp1 {
     status = "disabled";
};
&dp0_in_vp2 {
     status = "disabled";
};
```

## 6. .. ハードウェア関連 {#6-hardware-related}

### 6.1 RGB出力/TTLモードのハードウェア接続 {#61-hardware-connection-of-rgb-outputttl-mode}

#### 6.1.1 VOP 1.0 RGB インターフェースのハードウェア接続方法 {#611-hardware-connection-method-of-vop-10-rgb-interface}

1\。 VOP 1.0 デザインか VOP 2.0 デザインかを判断するには、第 3.1 章で VOP バージョンからクエリを実行できます。

. . SOC 24対応 RGB 出力のハードウェア接続方法

![ソース図: VOP 1.0 RGB インターフェイスの 6.1.1 ハードウェア接続方法; PDF p. 61 人](/docs/rockchip-drm-display-driver/assets/en-p62-X379.webp)

3\. . 18ビットRGB出力に対応したSOCのハードウェア接続方法

![ソース図: VOP 1.0 RGB インターフェイスの 6.1.1 ハードウェア接続方法; PDF p. 61 円](/docs/rockchip-drm-display-driver/assets/en-p63-X385.webp)

4\。 VOP1.0のMCUインターフェースでは、DATAラインの接続方法はRGBパラレル接続と同じです。なお、RGB パラレル接続の 4 つのクロック信号は、MCU インターフェースの制御信号に多重化されています。具体的な対応は以下の通りです。

![ソース図: VOP 1.0 RGB インターフェイスの 6.1.1 ハードウェア接続方法; PDF p. 61 円](/docs/rockchip-drm-display-driver/assets/en-p63-X386.webp)

#### 6.1.2 VOP 2.0以降のRGBインターフェースのハードウェア接続方法 {#612-hardware-connection-method-of-rgb-interface-in-vop-20-and-later-versions}

![ソースコード: 6.1.2 VOP 2.0 および後バージョンの RGB インターフェイスのハードウェア接続方法; PDF p. のりょう の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の](/docs/rockchip-drm-display-driver/assets/en-p64-X389.webp)

#### 6.1.3 表示モードインデックスの違いに対応したソフトウェア構成 {#613-software-configuration-corresponding-to-different-display-mode-index}

![ソース図: 6.1.3 ソフトウェア構成 異なる表示モードのインデックスに対応します。 PDF p. 64](/docs/rockchip-drm-display-driver/assets/en-p64-X390.webp)

#### 6.1.4 BT.656、BT.1120のハードウェア接続方法 {#614-hardware-connection-method-of-bt656-and-bt1120}

![出典図:BT.656とBT.1120の6.1.4ハードウェア接続方法;PDF p。 のりょう の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の](/docs/rockchip-drm-display-driver/assets/en-p64-X391.webp)

受信端のY / U / Vの異なる処理命令によると、表示色が間違っている場合は、適応のためのDTSで異なるbus_formatsを調整することができます。 BT.656とBT.1120には、それぞれ次の4つの構成があります。

BT.656:

```text
#define MEDIA_BUS_FMT_UYVY8_2X8 0x2006
#define MEDIA_BUS_FMT_VYUY8_2X8 0x2007
#define MEDIA_BUS_FMT_YUYV8_2X8 0x2008
#define MEDIA_BUS_FMT_YVYU8_2X8 0x2009
```

BT.1120:

```text
#define MEDIA_BUS_FMT_UYVY8_1X16 0x200f
#define MEDIA_BUS_FMT_VYUY8_1X16 0x2010
#define MEDIA_BUS_FMT_YUYV8_1X16 0x2011
#define MEDIA_BUS_FMT_YVYU8_1X16 0x2012
```

MEDIA_BUS_FMTの定義は、以下を参照することができます。

```text
./include/uapi/linux/media-bus-format.h
```

### 6.2 LVDS データマッピング {#62-lvds-data-mapping}

![出典図: 6.2 LVDSデータマッピング、PDF p かまさきの](/docs/rockchip-drm-display-driver/assets/en-p65-X397.webp)

## 7. . スキャンタイミング指示 {#7-scan-timing-instructions}

### 7.1 共通スキャンのタイミング図 {#71-common-scan-timing-diagram}

![ソース図: 7.1 共通スキャンタイミング図; PDF p. スコア: 6](/docs/rockchip-drm-display-driver/assets/en-p66-X403.webp)

### 7.2 DRM のスキャンタイミングの定義 {#72-drms-definition-of-scan-timing}

![ソース図: 7.2 DRMのスキャンタイミングの定義; PDF p. スコア: 6](/docs/rockchip-drm-display-driver/assets/en-p66-X405.webp)

### 7.3 ソフトウェア構成の対応関係と変換 {#73-corresponding-relationship-and-conversion-of-software-configuration}

![ソース図: 7.3 ソフトウェア構成の対応と変換; PDF p. 61 の](/docs/rockchip-drm-display-driver/assets/en-p67-X409.webp)

![ソース図: 7.3 ソフトウェア構成の対応と変換; PDF p. 61 の](/docs/rockchip-drm-display-driver/assets/en-p67-X411.webp)

### 7.4 現在設定されているタイミングの表示 {#74-viewing-the-currently-configured-timing}

![ソース図: 7.4 構成されているタイミングを閲覧する; PDF p. 61 の](/docs/rockchip-drm-display-driver/assets/en-p67-X412.webp)

## 8. . 帯域幅計算方法 {#8-bandwidth-calculation-method}

### 8.1 画像の帯域幅 {#81-bandwidth-of-the-image}

1080P ARGB 形式の画像データを例にします。

![出典図:画像の8.1帯域幅;PDF p. 83 人](/docs/rockchip-drm-display-driver/assets/en-p68-X418.webp)

ARGB形式の1ピクセルが占めるメモリサイズ：4Byte

1080P ARGB 形式のデータが占有するメモリ: 1920 x 1080 x 4Byte/ピクセル = 8,100 Kbyte

60fps でリフレッシュされた場合、占有帯域幅は次のようになります: 8,100 x 60fps = 474.6 Mbyte/s

データの形式が YUV420SP(NV12) に変更されている場合:

![出典図:画像の8.1帯域幅;PDF p. 83 人](/docs/rockchip-drm-display-driver/assets/en-p68-X419.webp)

NV12 形式の 1 つのピクセルで占めるメモリサイズ: 1.5 バイト

メモリは1080P NV12フォーマットデータで占めています。 1920 x 1080 x 1.5Byte/pixel = 3,037.5 Kバイト

60fps でリフレッシュされた場合、占有帯域幅は次のようになります: 3,037.5 x 60fps = 178 Mbyte/s

### 8.2 ディスプレイインターフェイスの帯域幅 {#82-bandwidth-of-the-display-interface}

![出典図: 8.2 ディスプレイインタフェースの帯域幅; PDF p. 83 人](/docs/rockchip-drm-display-driver/assets/en-p68-X420.webp)

上図で設定されたタイミングを例にとると、現在のタイミングで 60 フレームのリフレッシュに必要な dclk は 131994240 Hz で、丸め後の dts は実際には 132000000 Hz に設定されます。

```text
htotal = hfp + hsync + hbp + hactive = 15 + 2 + 30 + 1080 = 1,127
vtotal = vfp + vsync + vbp + vactive = 15 + 2 + 15 + 1920 = 1,952
dclk = htotal x vtotal x fps = 1127 x 1952 x 60fps = 131,994,240
```

MIPI インターフェイスで送信される周波数は次のとおりです。

```text
132M x 3(RGB) x 8(bpc) / 4(lane) / 0.9 = 880 Mbps
```

その中には:

x3(RGB) : 各ピクセルに RGB の 3 つのコンポーネントがあることを意味します。

x8(bpc) : 各コンポーネントのビット深度が 8 ビットであることを意味します。

/4(lane) : 合計データ量が 4 つのレーンで送信されるため、レーンごとのデータ量を計算します。

/0.9 : mipi タイミングの伝送効率を考慮します。

## 9. . 一般的なデバッグ方法 {#9-common-debugging-methods}

### 9.1 現在の表示状態をダンプする {#91-dump-the-current-display-state}

#### 9.1.1 コマンドの使用方法 {#911-using-the-command}

```text
cat /sys/kernel/debug/dri/0/summary
```

![出典図: 9.1.1 コマンドを使用して; PDF p. 日 時 分](/docs/rockchip-drm-display-driver/assets/en-p70-X431.webp)

このコマンドは、カーネルの debugfs 関数に依存していることに注意すべきです。 カーネルが debugfs 関数を有効化しないか、 デバッグ ノードをマウントしていない場合は、カーネルが CONFIG_DEBUG_FS オプションを有効にし、次のコマンドで手動でマウントできるようにする必要があります。

```text
mount -t debugfs none /sys/kernel/debug
```

#### 9.1.2 パラメータの説明 {#912-parameter-explanation}

1\。 2 つの赤いボックスは、2 つの表示デバイスで使用される VOP がそれぞれ ff900000.vop と ff8f0000.vop であることを示します。

2\。 グリーン部分はコネクタ情報を表します。 2つのディスプレイデバイスはそれぞれeDPスクリーンとMIPI画面です。

3\。 ピンク部分は、特定のタイミング、DCLK、およびフレームレートが知られていることができる表示モードです。 上記の図では、それぞれ1280x720p29の解像度で1536x2048p60とMIPI画面の解像度を持つ2つのデバイスはeDP画面です。

4\。青い部分はVOP層の情報です。最初のディスプレイ デバイスは、サイズ 1536x2048、形式 XRGB の win0 レイヤーをオンにします。 2 番目のディスプレイ デバイスは、サイズ 1280x720、形式 XRGB の win0 レイヤーをオンにします。 src と dst は、ソース データと表示のサイズと位置を表します。 src と dst のサイズが一致しない場合、VOP は次の図に示すようにスケーリング処理を実行します。

![出典図: 9.1.2 パラメーターの説明、PDF p。 71 の](/docs/rockchip-drm-display-driver/assets/en-p71-X437.webp)

5\。オレンジ色の部分はVOP HDRとCSCのステータス情報です。 SDR は、アプリケーションによって送信されるデータが SDR 形式であることを示します。 HDR形式のデータの場合はHDRというキーワードが表示されます。

6\. VOP2プラットフォームの要約情報は、以前のプラットフォームと同じです。ただし、以前のVOPがビデオポートに変更され、レイヤー名は元のwinxからC Cluster-winxまたはEsmart-winxに変更されます。

![出典図: 9.1.2 パラメーターの説明、PDF p。 71 の](/docs/rockchip-drm-display-driver/assets/en-p71-X438.webp)

7\. 各レイヤーは、以下のフォーマット属性を持っています。 これは、AB24、XR24、NV12などの標準的な4cc値であり、このレイヤーによって表示されるフレームバッファ内のデータの形式を示すなどです。 特定の意味は、[drm 4cc](https://elixir.bootlin.com/linux/latest/source/include/uapi/drm/drm_fourcc.h)に参照することができます。

#### 9.1.3 VOP の現在の構成情報をダンプする {#913-dump-vops-current-configuration-information}

VOP2の複雑なアーキテクチャと多数の登録関連構成により、VOPの現在の設定情報をダンプするために、次の2つの方法を提供します。

1 円 DRM デバイスノードをネッティングすることで設定情報を取得します。 たとえば:

(1) VOP内の動作モジュールのレジスタ構成を取得する

```text
cat /sys/kernel/debug/dri/0/active_regs
```

(2) VOPの全サブモジュールのレジスタ構成を取得する

```text
cat /sys/kernel/debug/dri/0/regs
```

上記の 2 つのコマンドは、VOP の関連するレジスタ設定をダンプできます。前章の cat /sys/kernel/debug/dri/0/summary と組み合わせると、VOP の現在の表示ステータス情報を基本的にダンプできます。

Linux-6.1 以降カーネルでデフォルトでこの関数がサポートされていることを注意すべきです。 Linux-5.10 と Linux- で

4.19 カーネルをサポートするには、比較的新しいバージョンに更新する必要があります。これら 2 つのバージョンのカーネルを使用していて、更新するのが不便な場合は、以下の方法 2 を使用できます。

. . [vop2_dump](https://gitee.com/andyshrk/drm/blob/master/res/vop2_dump.sh).shスクリプトを使用する

このスクリプトは、vop に関連する表示ステータス情報をより便利にダンプすることができます。ほとんどの SDK はデフォルトでこのスクリプトに付属します。そうでない場合は、次のアドレスから取得できます。[vop2_dump](https://gitee.com/andyshrk/drm/blob/master/res/vop2_dump.sh)

このスクリプトは、デバッグに依存し、カーネルが io コマンドを使用してレジスタ設定を読み取りやすくするために、CONFIG_DEVMEM オプションを有効にする必要があることを注意すべきです。

### 9.2 現在表示されているバッファをダンプする {#92-dump-the-currently-displayed-buffer}

場合によっては、画面に表示される内容が異常であることがわかります。この異常は、VOP-&gt; 表示インターフェース-&gt; 画面/モニターのリンクに問題があるか、上記アプリケーションが描画する表示データが異常である可能性があります。このとき、VOP 層で表示されているバッファのデータをダンプし、7yuv などのソフトウェアを使用してデータが正常かどうかを確認できます。これらのデータ自体が異常であれば、ユーザー空間から送信されるデータに問題があることを意味します。それ以外の場合は、VOP から画面までの表示パスを確認する必要があります。

#### 9.2.1 使用方法 {#921-usage-instructions}

まず、Linuxカーネルがメニュー設定を行なうようにするには、CONFIG_ROCKCHIP_DRM_DEBUGオプションを有効にする必要があります。

![出典図: 9.2.1 使用説明書、PDF p. 74 人](/docs/rockchip-drm-display-driver/assets/en-p72-X443.webp)

1 円 表示されるバッファの1フレームをダンプ

```text
echo dump > /sys/kernel/debug/dri/0/**ff900000.vop**/vop_dump/dump
```

. . 連続して表示バッファのnフレームをダンプ

```text
echo dumpn > /sys/kernel/debug/dri/0/**ff900000.vop**/vop_dump/dump
```

3\. ダンプされたファイルは /data/vop_buf/ に保存され、7yuvソフトウェアを使用して閲覧できます。

4 円 上記パスの太字部分[ff900000.vop]は異なるプラットフォームで異なります。 特定のパスは、猫/sys/kernel/debug/dri/0/summary ノードの VOP/Video ポートに対応できます。 例えば、RK3588 では、パスは /sys/kernel/debug/dri/0/**video_port0**/dump になります。

### 9.3 VP セルフテスト モードを使用してカラー バーを表示する {#93-use-the-vp-self-test-mode-to-display-color-bars}

VOP2アーキテクチャを使用したプラットフォームでは、各VPはセルフテストモードでカラーバーを表示するのに役立ちます。たとえば、VP0を呼び出して、コマンドは以下の通りです。

```text
Enable horizontal color bar:
  echo 1 > /sys/kernel/debug/dri/0/video_port0/color_bar
Enable vertical color bar:
  echo 2 > /sys/kernel/debug/dri/0/video_port0/color_bar
Disable color bar:
  echo 0 > /sys/kernel/debug/dri/0/video_port0/color_bar
```

1 円 color_barが1に設定されるときの表示効果

![出典図:9.3 VPのセルフテストモードを使用してカラーバーを表示; PDF p. 73 の](/docs/rockchip-drm-display-driver/assets/en-p73-X451.webp)

. . color_barが2に設定されるときの表示効果

![出典図:9.3 VPのセルフテストモードを使用してカラーバーを表示; PDF p. 73 の](/docs/rockchip-drm-display-driver/assets/en-p73-X452.webp)

製品で画面が表示できない、または表示に異常がある場合、次のプロセスに従って VP セルフテスト モードを使用してデバッグできます。

1. VP セルフテストモードでカラーバーが正常に表示できれば、表示インターフェースや画面端に異常がある可能性を排除できます。 VOP とユーザー空間に異常があるかどうかに焦点を当てる必要があります。

2. VP セルフテスト モードでカラー バーが正常に表示できない場合は、VOP および VOP 後のモジュールに考えられる異常に焦点を当てる必要があります。

### 9.4 ログをキャプチャするための DRM 印刷ログ レベルの調整 {#94-adjust-the-drm-print-log-level-to-capture-logs}

DRM では、さまざまなインターフェイスに応じて次の印刷レベルが設定されます。どのインターフェイスの出力をオンまたはオフにするかは、DRM デバッグ ノードを通じて決定できます。たとえば、ATOMIC の出力を表示したい場合は、次のコマンドを入力します。

```text
echo 0x10 > /sys/module/drm/parameters/debug
```

すべてのデバッグ情報を表示したい場合は、次のコマンドを入力します。

```text
echo 0xff > /sys/module/drm/parameters/debug
```

このうち、0x20のビット5がvsync関連の情報に相当します。印刷内容は非常に多くなります。デバッグ中にこの情報が考慮されない場合、通常、このビットは設定されません。

さらに多くの印刷レベルについては、次の定義を表示できます。

```text
Enable debug output, where each bit enables a debug category.
Bit 0 (0x01) will enable CORE messages (drm core code)
Bit 1 (0x02) will enable DRIVER messages (drm controller code)
Bit 2 (0x04) will enable KMS messages (modesetting code)
Bit 3 (0x08) will enable PRIME messages (prime code)
Bit 4 (0x10) will enable ATOMIC messages (atomic code)
Bit 5 (0x20) will enable VBL messages (vblank code)
Bit 7 (0x80) will enable LEASE messages (leasing code)
Bit 8 (0x100) will enable DP messages (displayport code)
```

ここでは大量の印刷が行われますが、デフォルトではシリアル ポートには印刷されません。したがって、対応するデバッグ スイッチをオンにした後は、デバッグ情報の一部のみがデフォルトでシリアル ポート端末に表示されます。完全なログ情報を取得するには、dmesg コマンドを使用して表示する必要があります。

### 9.5 現在の表示時計を表示する {#95-view-the-current-display-clock}

クロックは、ディスプレイ モジュールに影響を与える重要な要素の 1 つです。したがって、多くの場合、現在のシステム提供のクロックを取得する必要があります。これは、次のコマンドを通じて取得できます。

1 円 時計ツリー全体を取得する

```text
cat /sys/kernel/debug/clk/clk_summary
```

. . VOPクロックにのみ焦点を合わせた場合

```text
cat /sys/kernel/debug/clk/clk_summary | grep vop
```

HDMI/DP/VGA/CVBS などのディスプレイインターフェースでは、各解像度に対応した DCLK には厳しい標準要件があります。 DCLK クロックが誤りした場合は、互換性の問題を表示したり表示したりすることができない問題があります。 eDP/LVDS/MIPI/RGB などの表示インタフェースでは、一般的な特定のマージンがあります。

VOP2ドライバが対応するディスプレイインタフェースを有効にすると、次のプリントがあり、ディスプレイインターフェイスで必要なクロック周波数とシステムから得られるクロック周波数が表示されます。 2が一致しない場合は、特別な注意が必要です。

```text
rockchip-vop2: [vop2_crtc_atomic_enable] Update mode to 3840x2160p60, type: 10(if:200) for vp2 dclk: 533280000
fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out2 div: 2 dclk_core2 div: 2
fdd90000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vop2 to 533280000, get 533279987
```

このログは、VP2でDPインターフェイス(タイプによって判断される)が有効になっていることを示しています。4K解像度を表示する。 必要なdclkは533280000 HZですが、システム割り当てられた値は533279987 HZです。 DPはdclkの精度に対する非常に高い要件を持っているので、この場合、画面は最も軽いことはありません。

### 9.6 表示デバイスの強制オン/オフ {#96-force-turn-onoff-the-display-device}

LVDS を例に挙げると、次のようになります。

LVDS をオフにします: echo off &gt; /sys/class/drm/card0-LVDS-1/status

LVDS をオンにします: echo on &gt; /sys/class/drm/card0-LVDS-1/status

### 9.7 DRM バッファの使用状況を表示する {#97-view-the-usage-of-drm-buffer}

DRM GEM を通じて適用されるバッファの使用状況は、次のコマンドで確認できます。

```text
cat /sys/kernel/debug/dri/0/mm_dump
```

![出典図: 9.7 DRMバッファの使用状況を見る; PDF p. トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン](/docs/rockchip-drm-display-driver/assets/en-p75-X460.webp)

### 9.8 GPIO 状態の表示 {#98-view-the-gpio-state}

プロジェクトの初期立ち上げおよび画面照明の段階では、多くの場合、GPIO の状態を制御することによって画面またはバックライトの電力を制御する必要があります。次のコマンドを使用して、ソフトウェアによって構成された GPIO 状態が正しいかどうかを確認できます。

```text
cat /sys/kernel/debug/gpio
```

![ソース図: 9.8 GPIOの状態を見る; PDF p. トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン トン](/docs/rockchip-drm-display-driver/assets/en-p75-X461.webp)

### 9.9 モードテストの使用法 {#99-usage-of-modetest}

modetest は、drm システムをテストするために libdrm に統合されたコマンドライン ツールです。次の機能を提供できます。

1\。 DRM システムの基本状態をダンプします。

```text
[root@RK356X:/]# modetest -M rockchip
Encoders:
id   crtc type possible crtcs possible clones
151  0   Virtual 0x00000007 0x00000000
153  0   TMDS 0x00000002 0x00000000
155  71  TMDS 0x00000001 0x00000000
166  0   DPI  0x00000004 0x00000000
Connectors:
id   encoder status name     size (mm) modes encoders
154  0    disconnected eDP-1 0x0       0    153
 props:
     1 EDID:
          flags: immutable blob
          blobs:
          value:
     2 DPMS:
          flags: enum
          enums: On=0 Standby=1 Suspend=2 Off=3
          value: 0
156  155  connected HDMI-A-1 530x300   31   155
 modes:
     name refresh (Hz) hdisp hss hse htot vdisp vss vse vtot)
 1920x1080 60 1920 2008 2052 2200 1080 1084 1089 1125 148500 flags: phsync, pvsync; type: preferred, driver
 1920x1080 60 1920 2008 2052 2200 1080 1084 1089 1125 148352 flags: phsync, pvsync; type: driver
 1920x1080 50 1920 2448 2492 2640 1080 1084 1089 1125 148500 flags: phsync, pvsync; type: driver
 1280x720 60 1280 1390 1430 1650 720 725 730 750 74250 flags: phsync, pvsync; type: driver
 720x576 50 720 732 796 864 576 581 586 625 27000 flags: nhsync, nvsync; type: driver
 720x480 60 720 736 798 858 480 489 495 525 27027 flags: nhsync, nvsync; type: driver
 props:
167  0    disconnected HDMI-A-2 0x0    0    166
 props:
CRTCs:
id   fb   pos  size
71   0    (0,0) (1920x1080)
  60 1920 2008 2052 2200 1080 1084 1089 1125 148500 flags: phsync, pvsync; type: userdef
 props:
     72 PLANE_MASK:
          flags: immutable bitmask
          values: Cluster0=0x1 Cluster1=0x2 Esmart0=0x4 Esmart1=0x8 Smart0=0x10 Smart1=0x20 Cluster2=0x40 Cluster3=0x80 Esmart2=0x100 Esmart3=0x200
          value: 21
     26 GAMMA_LUT:
          flags: blob
          blobs:
          value:
     27 GAMMA_LUT_SIZE:
          flags: immutable range
          values: 0 4294967295
          value: 1024
87   0    (0,0) (0x0)
  0 0 0 0 0 0 0 0 0 0 flags: ; type:
 props:
     88 PLANE_MASK:
          flags: immutable bitmask
          values: Cluster0=0x1 Cluster1=0x2 Esmart0=0x4 Esmart1=0x8 Smart0=0x10 Smart1=0x20 Cluster2=0x40 Cluster3=0x80 Esmart2=0x100 Esmart3=0x200
          value: 34
     26 GAMMA_LUT:
          flags: blob
          blobs:
          value:
     27 GAMMA_LUT_SIZE:
          flags: immutable range
          values: 0 4294967295
          value: 1024
103  0    (0,0) (0x0)
  0 0 0 0 0 0 0 0 0 0 flags: ; type:
 props:
     104 PLANE_MASK:
          flags: immutable bitmask
          values: Cluster0=0x1 Cluster1=0x2 Esmart0=0x4 Esmart1=0x8 Smart0=0x10 Smart1=0x20 Cluster2=0x40 Cluster3=0x80 Esmart2=0x100 Esmart3=0x200
          value: 8
     26 GAMMA_LUT:
          flags: blob
          blobs:
          value:
     27 GAMMA_LUT_SIZE:
          flags: immutable range
          values: 0 4294967295
          value: 1024
Planes:
id   crtc fb   CRTC x,y x,y  gamma size possible crtcs
57   0    0    0,0      0,0  0         0x00000007
 formats: XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16
 props:
     8 type:
          flags: immutable enum
          enums: Overlay=0 Primary=1 Cursor=2
          value: 1
     60 alpha:
          flags: range
          values: 0 65535
          value: 65535
     61 pixel blend mode:
          flags: enum
          enums: None=2 Pre-multiplied=0 Coverage=1
          value: 0
     62 zpos:
          flags: range
          values: 0 7
          value: 0
     63 NAME:
          flags: immutable bitmask
          values: Smart0-win0=0x1
          value: 1
     70 colorkey:
          flags: range
          values: 0 2164260863
          value: 0
73   0    0    0,0      0,0  0         0x00000007
 formats: XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16
 props:
     8 type:
          flags: immutable enum
          enums: Overlay=0 Primary=1 Cursor=2
          value: 1
     76 alpha:
          flags: range
          values: 0 65535
          value: 65535
     77 pixel blend mode:
          flags: enum
          enums: None=2 Pre-multiplied=0 Coverage=1
          value: 0
     78 zpos:
          flags: range
          values: 0 7
          value: 1
     79 NAME:
          flags: immutable bitmask
          values: Smart1-win0=0x2
         value: 2
     86 colorkey:
         flags: range
         values: 0 2164260863
         value: 0
89   0   0    0,0       0,0  0        0x00000007
 formats: XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16 NV12 NV16 NV24 NA12 NA16 NA24 YVYU VYUY
 props:
     8 type:
         flags: immutable enum
         enums: Overlay=0 Primary=1 Cursor=2
         value: 1
     92 alpha:
         flags: range
         values: 0 65535
         value: 65535
     93 pixel blend mode:
         flags: enum
         enums: None=2 Pre-multiplied=0 Coverage=1
         value: 0
     94 zpos:
         flags: range
         values: 0 7
         value: 2
     95 NAME:
         flags: immutable bitmask
         values: Esmart1-win0=0x4
         value: 4
105  0   0    0,0       0,0  0        0x00000007
 formats: XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16 NV12 NV16 NV24 NA12 NA16 NA24 YVYU VYUY
 props:
     8 type:
         flags: immutable enum
         enums: Overlay=0 Primary=1 Cursor=2
         value: 0
     108 alpha:
         flags: range
         values: 0 65535
         value: 65535
     109 pixel blend mode:
         flags: enum
         enums: None=2 Pre-multiplied=0 Coverage=1
         value: 0
     110 zpos:
         flags: range
         values: 0 7
         value: 3
     111 NAME:
         flags: immutable bitmask
         values: Esmart0-win0=0x8
         value: 8
```

エンコーダー出力の最初の部分は、コネクターの 2 番目の部分に対応します。ダンプ出力から次のことがわかります。 Connectore eDP-1 の ID は 154、それに対応するエンコーダー ID は 153 で、`disconnected` 状態にあります。これは、基礎となるドライバーがこの eDP デバイスの接続を検出していないことを示しています。エンコーダ 153 の `possible crtcs` 値は 2、つまり BIT(1) であり、これはビット単位の AND マスクであり、この eDP が VP1 にのみ接続できることを示します。

コネクタ HDMI-A-1 の ID は 156、対応するエンコーダ ID は 155 で、状態は `connected` で、表示デバイスがこの HDMI インターフェイスに接続されていることを基礎となるドライバーが検出したことを示しています。 `modes` は、ドライバーによって報告された、対応するディスプレイ デバイスでサポートされている解像度です。 CRTC は、VOP 2.0 のビデオ ポートまたは VOP 1.0 の vop に対応します。プレーンはレイヤーに対応します。リストされた情報には、レイヤーがどの VP (`possible crtcs`) とサポートされている形式 (`formats`) の間で切り替えることができるかが含まれます。 2. 対応する表示インターフェイスにさまざまな色のカラーバーを出力します。この機能は、DRM ドライバーを簡単に検証するために使用できます。 

```sh
modetest -M rockchip -s 156@71:1920x1080
```

上記コマンドで、HDMI-A-1と71のIDがVP0のIDであるHDMI-A-1に類似したスプートカラーバーをHDMI-A-1に表示できます。

![出典図: 9.9 モデテストの使用法; PDF p. 91,00円](/docs/rockchip-drm-display-driver/assets/en-p79-X475.webp)

3\. . 手動でいくつかのdrm属性の値を変更します。

その他の使用方法については、次の使用説明を参照してください。

![出典図: 9.9 モデテストの使用法; PDF p. 日 時 分](/docs/rockchip-drm-display-driver/assets/en-p80-X478.webp)

modetest は、plane、crtc、connector などの Drm リソースを ID で指定することに注意してください。これらの ID は、modetest または次のコマンドを通じてクエリできます。

```text
cat /sys/kernel/debug/dri/0/state
```

### 9.10 xrandrの使用法 {#910-usage-of-xrandr}

xrandr は、Xserver を使用したグラフィックス システム上のディスプレイ設定ツールです。これを使用して、システムのディスプレイ情報をダンプしたり、システムのディスプレイ出力を構成したりすることもできます。

```text
root@linaro-alip:/# xrandr
Screen 0: minimum 320 x 200, current 1920 x 2048, maximum 8192 x 8192
eDP-1 connected primary 1536x2048+0+0 (normal left inverted right x axis y axis) 0mm x 0mm
  1536x2048 59.99*+
HDMI-1 connected 1920x1080+0+0 (normal left inverted right x axis y axis) 708mm x 398mm
  1920x1080 60.00*+ 50.00 59.94 30.00 24.00 29.97 23.98
  1920x1080i 60.00 50.00 59.94
  1280x1024 60.02
  1440x900 59.90
  1360x768 60.02
  1280x720 60.00 50.00 59.94
  1024x768 60.00
  800x600 60.32
  720x576 50.00
  720x576i 50.00
  720x480 60.00 59.94
  720x480i 60.00 59.94
  640x480 60.00 59.94
DP-1 disconnected (normal left inverted right x axis y axis)
```

このツールはエックスサーバー環境の汎用ツールです。詳しい使い方紹介は[Xrandr](https://wiki.archlinux.org/title/Xrandr)をご覧ください。

### 9.11 表示プロセスの一時停止と開始 {#911-pause-and-start-the-display-process}

デバッグの便宜上、アプリケーションが固定されたシーンで停止することを望む場合があります。次のコマンドを使用して、表示プロセスを一時停止および再開できます。

Android Surfaceflinger プロセスの場合:

1 円 プロセスをパユース

```text
kill -STOP `pgrep surfaceflinger`
```

. . プロセスを再開

```text
kill -CONT `pgrep surfaceflinger`
```

Linux Weston プロセスの場合:

1 円 プロセスをパユース

```text
Kill -STOP `pgrep weston`
```

. . プロセスを再開

```text
kill -CONT `pgrep weston`
```

Linux Xserver プロセスの場合:

1 円 プロセスをパユース

```text
Kill -STOP `pgrep Xorg`
```

. . プロセスを再開

```text
kill -CONT `pgrep Xorg`
```

日々の開発プロセスにおいて、特定の表示効果を確認するために io コマンドを使用して VOP の一部のレジスタ構成を一時的に変更したい場合は、同様のコマンドを使用してユーザー空間内の対応する表示メイン プロセスを事前に停止することに特別な注意を払う必要があります。そうしないと、表示プロセスの更新によりローカル レジスタの変更がいつでも上書きされます。

### 9.12 EDID情報の取得 {#912-obtain-edid-information}

HDMI を例に挙げると、次のようになります。

```text
cat /sys/class/drm/card0-HDMI-A-1/edid > /data/edid.bin
```

### 9.13 HDMI ステータスの表示 {#913-view-hdmi-status}

```text
cat /sys/kernel/debug/dw-hdmi/status
```

![出典: 9.13 HDMIステータスの表示、PDF p 所在地:東京都](/docs/rockchip-drm-display-driver/assets/en-p81-X484.webp)

## 日 時 よくある質問 {#10-faq}

### 10.1 VOP POST_BUF_EMPTY {#101-vop-post_buf_empty}

次のようなログが表示される場合があります。

![出典: 10.1 VOP POST_BUF_EMPTY; PDF p. 83 人](/docs/rockchip-drm-display-driver/assets/en-p82-X490.webp)

考えられる理由は次のとおりです。

1 円 十分な帯域幅

システム帯域幅が不十分な場合、VOP はデータをタイムリーに取得できず、post buf empty エラーが発生します。次のような試みが可能です。

(1) ddr を最高周波数に固定してみます。 (2) 画面のブランキング期間を長くして、1 ラインあたりのデータ取得時間を増やします。

2\。イオムエラー

次の図に示すように、iommu pagefault エラーが発生しているかどうかを確認します。その場合は、まずテスト用に最新のコードに更新してみてください。最新のコードに問題がまだ存在する場合は、remine システムを送信し、関連するログを添付してください。

![出典: 10.1 VOP POST_BUF_EMPTY; PDF p. 83 人](/docs/rockchip-drm-display-driver/assets/en-p82-X492.webp)

3\. . 論理電圧が低い

ロジック電圧が低すぎるとVOP異常の原因となります。テストのために 100mv ずつ増やしてみてください。

4 円 AFBDC/IFBDC の直線の条件

PX30/RK3326、RK3368、RK3399、RK356X、およびRK3588などのプラットフォームの場合、画面解像度が16ピクセルでない場合は、afbdc/ifbdc関数をオフにしようとすることができます。 変更方法は、ドキュメントの1.3.1に言及します。

### 10.2 表示効果の調整 {#102-display-effect-adjustment}

VOP 内の BCSH モジュールは、明るさ、コントラスト、彩度、彩度の調整をサポートします。これは、modetest を通じてコネクタの下に対応する属性を設定することで調整できます。 Android システムの場合、Android システムに基づいた属性設定の実装があります。デフォルト値は 50 で、N は毎回 1 ずつ増加します。

Android 9.0 より前では、次のコマンドを使用します。

```text
setprop persist.sys.brightness.main val
setprop persist.sys.contrast.main val
setprop persist.sys.saturation.main val
setprop persist.sys.hue.main val
setprop sys.display.timeline N+1
```

Android 9.0 以降では、次のコマンドを使用します。

```text
setprop persist.vendor.brightness.main val
setprop persist.vendor.contrast.main val
setprop persist.vendor.saturation.main val
setprop persist.vendor.hue.main val
setprop vendor.display.timeline N+1
```

Android 11 以降、SDK には表示効果調整ツールとドキュメントの完全なセットが統合されています。 Android SDK の次のドキュメントの説明を参照できます。

RKDocs/common/display/Rockchip_Introduction_Display_Adjust_APK_CN.pdf

### 10.3 休止状態からの復帰後に画面が点灯しない / 異常な表示が発生する / 表示されない問題 {#103-screen-fails-to-light-up--abnormal-display-after-hibernation-wake-up--no--display-problem}

次の点についてさらに確認を行ってください。

1. バックライトがあるかどうかを確認します。

2. 電源供給と画面のリセット制御が正常かどうかを確認します。

3. 電源オンと電源オフのタイミングが画面の仕様要件を満たしているかどうかを確認します。

### 10.4 RK3308/RV1106/RV1103 のための表示機能を有効にする方法 {#104-how-to-enable-display-function-for-rk3308rv1106rv1103}

RK3308/RV1106/RV1103の軽量設計思想のため、それらは比較的小さい記憶を支えます、従って表示機能はデフォルトでは支えられません。 表示が有効化する必要がある場合は、次の設定が必要です。

1 円 Uボット修正

RK3308 UブートRGB/MCUインターフェイス表示参照構成rk3308-display.config:

```text
make rk3308_defconfig rk3308-display.config &&./make.sh
```

RV1106/RV1103 UブートRGB/MCUインターフェイス表示参照構成rv1106-display.config:

```text
make rv1106_defconfig rv1106-display.config &&./make.sh
```

. . カーネルの修正

RK3308 VOPはIOMMUをサポートしていないため、メモリ割り当ては予約済みcmaバッファから必要です。 デフォルトでは、CMA_SIZEは16Mです。 メモリ割り当てが失敗した場合は、CMA_SIZEを変更するための次の方法を参照してください。

```text
@@ -784,7 +786,12 @@ CONFIG_ARCH_SUPPORTS_MEMORY_FAILURE=y
# CONFIG_MEMORY_FAILURE is not set
# CONFIG_TRANSPARENT_HUGEPAGE is not set
# CONFIG_CLEANCACHE is not set
-# CONFIG_CMA is not set
+CONFIG_CMA=y
+# CONFIG_CMA_INACTIVE is not set
+# CONFIG_CMA_DEBUG is not set
+# CONFIG_CMA_DEBUGFS is not set
+# CONFIG_CMA_SYSFS is not set
+CONFIG_CMA_AREAS=7
# CONFIG_ZPOOL is not set
# CONFIG_ZBUD is not set
# CONFIG_ZSMALLOC is not set
@@ -4917,6 +4925,18 @@ CONFIG_DMA_NONCOHERENT_MMAP=y
CONFIG_DMA_COHERENT_POOL=y
CONFIG_DMA_REMAP=y
CONFIG_DMA_DIRECT_REMAP=y
+CONFIG_DMA_CMA=y
+# CONFIG_DMA_PERNUMA_CMA is not set
+
+#
+# Default contiguous memory area size:
+#
+CONFIG_CMA_SIZE_MBYTES=32
+CONFIG_CMA_SIZE_SEL_MBYTES=y
+# CONFIG_CMA_SIZE_SEL_PERCENTAGE is not set
+# CONFIG_CMA_SIZE_SEL_MIN is not set
+# CONFIG_CMA_SIZE_SEL_MAX is not set
+CONFIG_CMA_ALIGNMENT=8
# CONFIG_DMA_API_DEBUG is not set
CONFIG_SGL_ALLOC=y
CONFIG_CPU_RMAP=y
```

RK3308カーネルRGBをMIPIディスプレイ(ブリッジチップRK618)参照構成rk3308bs_mipi_display.config:

```text
make ARCH=arm64 rk3308_linux_defconfig rk3308bs_mipi_display.config
```

RV1106/RV1103カーネルRGB / MCUインターフェイス表示参照構成rv1106-evb.config:

```text
make ARCH=arm rv1106_defconfig rv1106-evb.config
```

### 10.5 iommu をオフにする方法 {#105-method-to-turn-off-iommu}

VOP IOMMU をオフにすると、DRM を通じて適用されたメモリが CMA メモリから割り当てられます。システムのデフォルトの CMA メモリ サイズは 16M です。シーンの要件に応じて、対応するサイズに調整する必要があります。そうしないと、メモリ割り当てが失敗する可能性があります。

![出典図:iommuを消すための10.5方法;PDF p。 83 人](/docs/rockchip-drm-display-driver/assets/en-p84-X502.webp)

### 10.6 各種インターフェースのアプリケーションリファレンスドキュメント {#106-application-reference-documents-for-various-interfaces}

| モジュール | 文書 |
| --- | --- |
| RGB/MCU | Rockchip_Developer_Guide_RGB_MCU_CN.pdf |
| BT656/BT1120 | Rockchip_Developer_Guide_BT656_TX_AND_BT1120_TX_CN.pdf |
| LVDS | Rockchip_Developer_Guide_LVDS_CN.pdf |
| MIPI DSI | Rockchip_Developer_Guide_MIPI_DSI2_CN.pdf |
| eDP | Rockchip_Developer_Guide_eDP_CN.pdf |
| DP | Rockchip_Developer_Guide_DisplayPort_CN.pdf |
| HDMI | Rockchip_Developer_Guide_HDMI_CN.pdf |

### 10.7 RGB/MCU画面のフレームレート計算問題 {#107-rgbmcu-screen-frame-rate-calculation-problem}

与えられる:

```text
htotal = hactive + hback-porch + hfront-porch + hsync-len
vtotal = vactive + vback-porch + vfront-porch + vsync-len
```

N は 1 つのピクセルを送信するのに必要なサイクル数です。

| bus_format | 1 つのピクセルを送信するには N サイクルが必要 |
| --- | --- |
| MEDIA_BUS_FMT_RGB888_1X24 MEDIA_BUS_FMT_RGB666_1X18 MEDIA_BUS_FMT_RGB565_1X16 | 1 |
| MEDIA_BUS_FMT_RGB888_3X8 | 3 |
| MEDIA_BUS_FMT_RGB888_DUMMY_4X8 | 4 |

上記の情報に基づいて、フレーム レートは次のように計算できます。

| インターフェースの種類 | フレームレートの計算 |
| --- | --- |
| RGB | fps = dclk / (htotal x vtotal x N) |
| MCU | fps = dclk / (htotal x vtotal x (mcu-pix-total + 1) x N) |

### 10.8 サードパーティ変換チップ用のドライバを作成する方法 {#108-how-to-write-a-driver-for-a-third-party-conversion-chip}

ソフトウェアドライバを必要とするサードパーティの変換チップについては、DRMフレームワークブリッジインターフェイスを使用して、コネクタをフレームワークに登録する必要があります。 RGB2HDMI SII902Xを例に、今回は、rockchip_rgb.cはエンコーダとして機能し、sii902x.cはコネクタとして機能します。 具体的には、SII902Xドライバの実装を参照してください。

```text
drivers/gpu/drm/bridge/sii902x.c
```

### 10.9 RK3588 DSCサポートと最大サポートされているスライス幅は何ですか? {#109-how-many-slices-does-rk3588-dsc-support-and-what-is-the-maximum-supported-slice-width}

RK3588は2 DSCを持っています。 HDMI0とDSI0は、スライスの数をサポートできるDSC0(DSC_8K)を使用しています:1、2、4。 対応するスライス幅は、xres / 1, xres / 2, xres / 4 xres / 8です。 DSC_8Kがサポートできる最大幅は7680なので、slice_widthも7680です。 HDMI1とDSI1はDSC1(DSC_4K)を使用し、スライスの数をサポートできます。 1、2。 対応するスライス幅はxres / 1, xres / 2.です。 DSC_4Kがサポートできる最大幅は4096なので、slice_widthも4096です。

### 10.10 4kP60 を超える解像度の aclk の要件 {#1010-requirements-for-aclk-for-resolutions-higher-than-4kp60}

4KP60(4KP120、8KP30、8KP60など)よりも解像度をサポートするRK3588などのプラットフォームでは、デフォルトの500Mのアークはこれらの解像度の要件を満たすことができません。 そのため、DTSで800Mに設定する必要があります。 それ以外の場合は、水平方向のストリップは、不十分なVOP性能のためにディスプレイに表示されます。 変更方法は、次の通りです。

```text
&vop {
  assigned-clocks = <&cru ACLK_VOP>;
  assigned-clock-rates = <800000000>;
};
```

### 10.11 ディスプレイミラー機能をデフォルトで有効にする方法 {#1011-how-to-enable-the-display-mirror-function-by-default}

プロジェクトによっては、モールドや画面の方向が一貫していないため、ソフトウェアのデフォルトで表示コンテンツをミラーリングすることが必要な場合があります。

デフォルトの Y 方向ミラー表示はサポートされていません。デフォルトの X 方向ミラー表示は、VOP V2.0 以降のバージョンでのみサポートされています (詳細については、《各プラットフォームの基本的な VOP 機能》の章を参照してください)。設定方法の例としては以下のようなものがあります。

```text
&vp1 {
  xmirror-enable;
};
```

### 10.12 小さい解像度画面の問題 RV1106/RV1103 点灯/異常表示に失敗 {#1012-problem-of-small-resolution-screens-on-rv1106rv1103-failing-to-light-up--abnormal-display}

RV1106およびRV1103プラットフォームでは、dclk_vopのクロックソースはGPLLまたはCPLLです。 デフォルト周波数はそれぞれ1188000のKHzおよび1000000のKHzです。 CRUモジュールは、dclk_vop対応の周波数ディビジョン係数が32であるように設計されています。

![出典図:RV1106/RV1103の小型解像度画面の問題点/PDF p. 83 の](/docs/rockchip-drm-display-driver/assets/en-p86-X513.webp)

したがって、2 つの PLL における dclk_vop の最小周波数は、デフォルトで 37125 KHz と 31250 KHz になります。画面が対応している解像度のピクセルクロックが上記周波数未満の場合、点灯しない、表示が異常になるなどの不具合が発生する可能性があります。より低い解像度のディスプレイ デバイス (たとえば、ピクセル クロック 27000 KHz で解像度 720x480p60/720x576p60) をサポートする必要がある場合、クロック ソース GPLL または CPLL の周波数を変更することによってのみ、dclk_vop でサポートされる最小周波数を下げることができます。

```text
&vop {
  assigned-clocks = <&cru PLL_GPLL>;
  assigned-clock-rates = <594000000>;
};
```

以下の点に注意してください。

RGB/MCU 画面は通常、特定の範囲のクロック周波数 (MIN/TYP/MAX クロック レートに対応) をサポートできます。

データシートで指定)。 デフォルトのGPLL / CPLLのdclk_vopの最小周波数がMAXクロックレートの要件を満たすことができる場合は、可能な限りクロックソースGPLL / CPLLの周波数を変更しないことが推奨されます。 GPLLとCPLLは、通常、複数のモジュールのクロックソースとして使用されます。 クロックソース周波数の変更が特定のアプリケーションシナリオに応じてVOP以外のモジュールに影響を及ぼすかどうかを確認する必要があります。

## 11.11.11 より効率的な問題の検索方法 {#11-how-to-more-efficiently-locate-problems}

日々の開発においてバグや問題が見つかった場合、科学的な分析とコミュニケーションにより、より迅速に問題を解決し、収束させることができます。表示関連の問題については、開発者が問題を発見した後、次の確認を行うことをお勧めします。

1. カーネル ログまたはアプリケーション層ログをチェックして、明らかな異常なプロンプトがあるかどうかを確認します。

2. カーネル内で異常なログプロンプトが見つかった場合は、ログをもとにカーネルドライバーを検索し、該当するコードを見つけて、どのような判断ロジックで異常なログが出力されているかを確認してください。

3. 問題が確率的であるか、再現可能であるかを確認します。

4. HDMIやDPなど複数の解像度をサポートしている機器の場合、特定の解像度のみで異常が発生するのか、すべての解像度で異常が発生するのか、特定のディスプレイのみで異常が発生するのか、すべてのディスプレイで異常が発生するのかを確認してください。

5. HDMI または DP の互換性に関連する問題の場合は、変数を制御することを前提として、比較対象のサードパーティ製デバイスを見つけて、同じ条件下でサードパーティ製デバイスがどのように動作するかを確認します。

6. 動画再生シナリオで異常が発生する場合は、特定の動画やアプリのみで問題が発生するのか、それとも他の動画やアプリでも発生するのかを確認してください。

7. 方向性が見つからない場合は、この異常が以前から存在していたのか、それとも特定のコードまたはバージョンを更新した後にのみ発生したのかを確認してください。後者の場合は、二分探索法と制御変数法を使用して、異常が発生する前にどのバージョンまたはモジュールが更新されていたかを調べます。

## 日 時 参照文書 {#12-reference-documents}

1. Rockchip_drm_integration_helper-zh.pdf

2. Rockchip_DRM_Panel_Porting_Guide.pdf

3. Rockchip_Developer_Guide_HDMI_CN.pdf

4. RK3588_MIPI_DSI2_Developer_Guide_CN.pdf

5. Rockchip_BT656_TX_AND_BT1120_TX_Developer_Guide_CN.pdf

6. RockchipRK3568 Datasheet.pdf

7. Rockchip rk FB 開発 guide.pdf

8. Direct_Rendering_Manager の Wikipedia

9. Linux DRM 開発者ガイド

{% endraw %}
