---
title: RockchipRK628 対オール:完全な表示、HDMIの、可聴周波およびDebuggingガイド
description: ドライバーの移植、DTS、信号調整、HDMI入力、音声、テストおよびトラブルシューティングのための完全なRK628D/F/Hのための完了して下さい。
translation_key: 053-rockchip-rk628-porting
slug: 053-rockchip-rk628-porting
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- RK628
- ディスプレイ
- HDMI
- I2C
- V4L2
keywords: ArmSoMRockchipRK628 V4L2のすべてのディスプレイHDMI用
excerpt: ドライバーの移植、DTS、信号調整、HDMI入力、音声、テストおよびトラブルシューティングのための完全なRK628D/F/Hのための完了して下さい。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK628 対オール:完全な表示、HDMIの、可聴周波およびDebuggingガイド

## ArmSoM の適用性 {#armsom-applicability}

これは Rockchip プラットフォームのリファレンスであり、ArmSoM ハードウェア テスト レポートではありません。 RK628D/F/H は外部ブリッジ チップです。特定の ArmSoM ボードでの使用は、公開された信号、電源、I2C、GPIO、割り込み、クロック、およびターゲット SDK/BSP に依存します。このソースでは、さまざまなカーネル ブランチにある RK3399、RK356x、RK3588、RK3576、および RK3562 を含む、その他、メディア、および U-Boot ドライバーを個別にカバーしています。これにより、すべてのボードでサポートが確立されるわけではありません。各シナリオのプラットフォームとカーネルの前提条件を確認してください。ハードウェア検証は実行されませんでした。

明示的に承認されているように、中国語 V2.7 (122 ページ) は 3 つの言語すべての共通のベースラインです。英語版 V2.3 (117 ページ) は、比較証拠と一致する元の数値を提供します。ドライバーの移植、信号調整/SSC、GVI レーン スワップ、メディア構成など、旧版に存在しないコンテンツまたは異なるコンテンツは中国語から完全に翻訳されています。中国語では中国の数字が使用されます。英語とロシア語では、対になった英語の原文が使用され、キャプションには出典ページが含まれます。編集可能なスクリーンショットの転写は、より新しい中国の証拠に従っています。

> 安全性とソースの矛盾: レジスタの書き込み、chmod 0666 および setenforce 0 はソースのデバッグ例であり、製品推奨ではありません。一貫性のないノード名、信号パスの説明、およびプラットフォーム スコープは、推測されるのではなく、保持および記録されます。目次の章が省略されているため、オリジナルのナンバリングは第 2 章から始まります。

[編集メモ](/docs/rockchip-rk628-porting/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/)

<!-- source: CN V2.7 p10; unit 0 -->

## 2. . プレファクチャ {#2-preface}

<!-- source: CN V2.7 p10; unit 1 -->

RK628 には、ディスプレイパスと HDMI IN パスがあります。SDK バージョンでは、V4L2 で DRM と HDMI IN に基づいています。異なるフレームワークやカーネルのバージョンには、異なる適応ドライバが搭載され、SDK バージョンはRockchipプラットフォームのみに適用されます。For-All ドライバーは他のプラットフォームをサポートし、ポートの簡素化に導入されました。現在、RK628D および RK628F/H をサポートしています。ドライバパッチバージョン管理については、SDK パッチパッケージの RK628 ドライバーバージョンの手順を参照してください。

<!-- source: CN V2.7 p10; unit 2 -->

同様に、すべてのドライバは、パスに表示とHDMIを持っています。 ディスプレイドライバは、ドライバ/misc / rk628 /、RGB / BT1120 / HDMI入力とRGB / BT1120 / LVDS / GVI / DSI / HDMI出力をサポートしている。 HDMI INドライバは、HDMI入力とCSI / BT1120出力をサポートするドライバ/media/i2c / rk628 /の下にあります。 以下では、MiscとMediaは、これらの2つの独立したドライバを参照します。それぞれをコンパイルして別々に実行することができます。

<!-- source: CN V2.7 p10; unit 3 -->

### 2.1 RK628ブロック図 {#21-rk628-block-diagram}

<!-- source: CN V2.7 p10; unit 4 -->

![元の技術的な図 — EN V2.3、p9](/docs/rockchip-rk628-porting/assets/en-p9-X182.webp)

*元の技術図: EN V2.3、p9.*

<!-- source: CN V2.7 p11; unit 5 -->

### 2.2 典型的な RK628 のハードウェア設計 {#22-typical-rk628-hardware-design}

<!-- source: CN V2.7 p11; unit 6 -->

![元の技術的な図 — EN V2.3、p9](/assets/localized/figures/en/ad5c21dd5283554c4f93.webp)

*元の技術図: EN V2.3、p9.*

<!-- source: CN V2.7 p11; unit 7 -->

### 2.3 RK628の主指定 {#23-rk628-main-specifications}

<!-- source: CN V2.7 p11; unit 8 -->

#### 2.3.1 RK628Dの主指定 {#231-rk628d-main-specifications}

<!-- source: CN V2.7 p11; unit 9 -->

| ビデオ入力インターフェース | 一般的な解像度 | 代表的なフォーマット |
| --- | --- | --- |
| HDMI入力 | 4K@30 | YUV420(4K@60) / YUV422 / YUV444 / RGB888 |
| BT1120の | 1080P@60 | YUV422 8ビット |
| RGB入力 | 1080P@60 | RGB888 |
| ビデオ出力インターフェース | 一般的な解像度 | 代表的なフォーマット |
| GVI アウト | 4K@60 | RGB888 |
| MIPI CSI | 4K@30 | YUV422 8ビット |
| MIPI DSI | 1080P@60 / 2.5K@60 | RGB888 |
| リリース | 720P@60 / 1080P@60 | RGB888 |
| BT1120 出力 | 1080P@60 | YUV422 8ビット |
| RGB出力 | 1080P@60 | RGB888 |
| HDMI出力 | 1080P@60 | RGB888/YUV444 8bitの特長 |

<!-- source: CN V2.7 p12; unit 11 -->

#### 2.3.2 RK628Fの主指定 {#232-rk628f-main-specifications}

<!-- source: CN V2.7 p12; unit 12 -->

| ビデオ入力インターフェース | 一般的な解像度 | 代表的なフォーマット |
| --- | --- | --- |
| HDMI入力 | 4K@60 | RGB888/YUV422 8bit/YUV422 10bit/YUV420 8bit (> 4k@30Hz)/YUV420 10bit (> 4k@30Hz) |
| BT1120の | 1080P@60 | YUV422 8ビット |
| RGB入力 | 1080P@60 | RGB888 |
| ビデオ出力インターフェース | 一般的な解像度 | 代表的なフォーマット |
| GVI アウト | 4K@60 | RGB888 |
| MIPI CSI | デュアル MIPI、4K@60 | YUV422 8ビット |
| MIPI DSI | 1080P@60 / 2.5K@60 | RGB888 |
| リリース | 720P@60 / 1080P@60 | RGB888 |
| BT1120 出力 | 1080P@60 | YUV422 8ビット |
| RGB出力 | 1080P@60 | RGB888 |
| HDMI出力 | 1080P@60 | RGB888/YUV444 8bit |

<!-- source: CN V2.7 p12; unit 13 -->

#### 2.3.3 RK628Hの主指定 {#233-rk628h-main-specifications}

<!-- source: CN V2.7 p12; unit 14 -->

RK628Fと比較されて、RK628HにGVIインターフェイスがありません。

<!-- source: CN V2.7 p13; unit 15 -->

| ビデオ入力インターフェース | 一般的な解像度 | 代表的なフォーマット |
| --- | --- | --- |
| HDMI入力 | 4K@60 | RGB888/YUV422 8bit/YUV422 10bit/YUV420 8bit (> 4k@30Hz)/YUV420 10bit (> 4k@30Hz) |
| BT1120の | 1080P@60 | YUV422 8ビット |
| RGB入力 | 1080P@60 | RGB888 |
| ビデオ出力インターフェース | 一般的な解像度 | 代表的なフォーマット |
| MIPI CSI | デュアル MIPI、4K@60 | YUV422 8ビット |
| MIPI DSI | 1080P@60 / 2.5K@60 | RGB888 |
| リリース | 720P@60 / 1080P@60 | RGB888 |
| BT1120 出力 | 1080P@60 | YUV422 8ビット |
| RGB出力 | 1080P@60 | RGB888 |
| HDMI出力 | 1080P@60 | RGB888/YUV444 8bit |

<!-- source: CN V2.7 p14; unit 16 -->

### 2.4 RK628Dと比較してRK628F / Hの改善と最適化 {#24-improvements-and-optimizations-in-rk628fh-compared-with-rk628d}

<!-- source: CN V2.7 p14; unit 17 -->

| 機能ブロック | RK628D | RK628F/H |
| --- | --- | --- |
| HDMIRX | 最大4K@60 YUV420;TMDS CLK 297M | 最大4K@60 RGB/YUV444;TMDS CLK 594M |
| HDMIRX | サポートされる周波数は制限されています。特定の解像度は評価する必要があり、サポートされない可能性があります | 27M ～ 594M の任意の周波数をサポートし、さまざまな入力解像度に対応 |
| HDMIRX | DVI モードはサポートされていません | DVIモードをサポート |
| HDMIRX | yuv422/yuv420 入力ビデオ形式を識別できません | コントローラーは入力ビデオフォーマットを識別します |
| HDMIRX | ソースの clk lane 振幅が低いときに RK628D rxphy はロックできません | この問題は存在しません |
| HDMIRX | HDMI RX にはビットエラー検出の問題があります | この問題は存在しません |
| MIPI CSI | シングルチャンネル, 4レーン | デュアルチャンネル、8レーン |
| MIPI CSI | 最大4k@30 yuv422 8bit | 最大4k@60 yuv422 8bit |
| GVI | 一部のパネルモデルでは点灯しない、または正しく表示されない場合があります | ソースは、複数の市販のパネルモデルのテストで異常を報告しません。出力モジュールの設定 → GVI 出力 → RK628F GVI はモデルリストをテストしました |
| GVI | 共通ソースクロックが必要 | 共通ソースクロックは不要 |
| オーディオ | 音声 mclk はありません。コーデックを使用する場合、ホストは mclk を提供する必要があります | mclkを供給可能 |
| オーディオ | HDMI ホットプラグにより I2S FIFO オーバーフローが発生し、誤ったチャンネル切り替えが発生する可能性があります | FIFO オーバーフロー後の一貫性のないチャネル順序を修正 |
| csc | 一部の入出力の組み合わせでは、色空間変換または画像形式のアップ/ダウンサンプリングが必要です。色の細部に若干の誤差が生じる場合があります | この問題は存在しません |
| HDMI TX | 共通ソースクロックが必要 | rgb2hdmi には共通のクロック ソースが必要です。 hdmi2hdmiはありません |
| マルチディスプレイ | 同じ解像度での rgb/bt1120 と hdmi tx の同時出力 | 同じ解像度での rgb/bt1120、hdmi tx、gvi/dsi/csi/lvds の同時出力 |
| MCU | 内蔵MCUなし | 内蔵MCU |

<!-- source: CN V2.7 p15; unit 18 -->

## 3. . ドライバーのポーティング指示 {#3-driver-porting-instructions}

<!-- source: CN V2.7 p15; unit 19 -->

For-All ドライバーにはディスプレイと HDMI IN パスがあります。 Display U-Boot ドライバーは drivers/video/drm/rk628/ の下にあり、カーネル ドライバーは drivers/misc/rk628/ の下にあります。 RGB / BT1120 / HDMI入力およびRGB / BT1120 / LVDS / GVI / DSI / HDMI出力をサポートします。 HDMI IN ドライバーは drivers/media/i2c/rk628/ にあり、HDMI 入力と CSI / DSI / BT1120 出力をサポートしています。

<!-- source: CN V2.7 p15; unit 20 -->

必要に応じて、次のドライバーを個別に移植します。

<!-- source: CN V2.7 p15; unit 21 -->

### 3.1 表示パス {#31-display-path}

<!-- source: CN V2.7 p15; unit 22 -->

#### 3.1.1 U-Boot (ドライバー/ビデオ/drm/rk628) {#311-u-boot-driversvideodrmrk628}

<!-- source: CN V2.7 p15; unit 23 -->

RockchipUボットプラットフォームでは、高速U-Bootブートロゴをサポートする次のRK628F / Hディスプレイパス用にドライバが開発されました。

<!-- source: CN V2.7 p15; unit 24 -->

| IC | 表示ルート | サポート |
| --- | --- | --- |
| RK628F/H | HDMI2 (デュアル) DSI | サポートされています |
| RK628F/H | HDMI2 (デュアル)LVDS | サポートされています |
| RK628F | HDMI2GVI | サポートされています |
| RK628F/H | HDMI2BT1120/RGB | サポートされています |
| RK628F/H | BT1120/RGB2 (デュアル) DSI | サポートされています |
| RK628F/H | BT1120/RGB2 (デュアル)LVDS | サポートされています |
| RK628F | BT1120/RGB2GVI | サポートされています |

<!-- source: CN V2.7 p15; unit 25 -->

注意: U-Bootブートロゴドライバは、任意の周波数で動作できないため、RK628Dをサポートしていません。

<!-- source: CN V2.7 p15; unit 26 -->

RK628 Miscドライバを初めて追加する場合、またはドライバー/ビデオ/ drm に RK628 ドライバーが存在しない場合は、U-Boot Misc RK628 ドライバーソースを直接ドライバ/ビデオ/ drm にコピーし、次のソースファイルを変更します。

<!-- source: CN V2.7 p15; unit 27 -->

```text
drivers/video/drm/rockchip_display.c
drivers/video/drm/Kconfig
drivers/video/drm/Makefile

configs/rk3568_defconfig //以rk3568平台为例
```

<!-- source: CN V2.7 p15; unit 28 -->

次のパッチを参照してください。

<!-- source: CN V2.7 p15; unit 29 -->

```text
diff --git a/drivers/video/drm/rockchip_display.c b/drivers/video/drm/rockchip_display.c

index a1cb40a000e..041b8bdd84f 100644
--- a/drivers/video/drm/rockchip_display.c
+++ b/drivers/video/drm/rockchip_display.c
@@ -918,6 +918,23 @@ static int display_enable(struct display_state *state)
      if (state->enabled_at_spl == false)
           rockchip_connector_enable(state);

+#ifdef CONFIG_DRM_ROCKCHIP_RK628

+     /*
+     * trigger .probe helper of U_BOOT_DRIVER(rk628) in ./rk628/rk628.c
+     */
+     struct udevice * dev;
+     int phandle, ret;
+
+     phandle = ofnode_read_u32_default(state->node, "bridge", -1);
+     if (phandle < 0)
+          printf("%s failed to find bridge phandle\n",
ofnode_get_name(state->node));
+
+     ret = uclass_get_device_by_phandle_id(UCLASS_I2C_GENERIC, phandle, &dev);

+     if (ret && ret != -ENOENT)
+          printf("%s:%d failed to get rk628 device ret:%d\n", __func__,
__LINE__, ret);
+
+#endif
+
      if (crtc_state->soft_te)
           crtc_funcs->apply_soft_te(state);
diff --git a/drivers/video/drm/Kconfig b/drivers/video/drm/Kconfig
index ddc65818cba..c5073b9926b 100644
--- a/drivers/video/drm/Kconfig

+++ b/drivers/video/drm/Kconfig
@@ -191,6 +191,13 @@ config DRM_ROCKCHIP_RK618
       Choose this option to enable support for Rockchip RK618 display
       bridge chips driver. say Y to enable its driver.

+config DRM_ROCKCHIP_RK628
+     bool "Rockchip RK628 display bridge driver"
+     depends on DRM_ROCKCHIP
+     help
+      Choose this option to enable support for Rockchip RK628 display
+      bridge chips driver. say Y to enable its driver.
+
diff --git a/drivers/video/drm/Makefile b/drivers/video/drm/Makefile
index ea4219d9cf6..f11a8ff4885 100644

--- a/drivers/video/drm/Makefile
+++ b/drivers/video/drm/Makefile
@@ -36,6 +36,7 @@ obj-$(CONFIG_DRM_ROCKCHIP_RGB) += rockchip_rgb.o
 obj-$(CONFIG_DRM_ROCKCHIP_PANEL) += rockchip_panel.o
 obj-$(CONFIG_DRM_ROHM_BU18XL82) += rohm-bu18tl82.o rohm-bu18rl82.o
 obj-$(CONFIG_DRM_ROCKCHIP_RK618) += rk618.o rk618_lvds.o rk618_dsi.o
+obj-$(CONFIG_DRM_ROCKCHIP_RK628) += rk628/
 obj-$(CONFIG_DRM_ROCKCHIP_RK1000) += rk1000.o rk1000_tve.o
 obj-$(CONFIG_DRM_ROCKCHIP_SAMSUNG_MIPI_DCPHY) += samsung_mipi_dcphy.o
 obj-$(CONFIG_DRM_SII902X) += sii902x.o
diff --git a/configs/rk3568_defconfig b/configs/rk3568_defconfig
index acd1fb18169..94f1050eb4f 100644
--- a/configs/rk3568_defconfig

+++ b/configs/rk3568_defconfig
@@ -224,3 +224,4 @@ CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
 CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_DRM_ROCKCHIP_RK628=y
```

<!-- source: CN V2.7 p16; unit 30 -->

<!-- source: CN V2.7 p16; unit 31 -->

<!-- source: CN V2.7 p16; unit 32 -->

<!-- source: CN V2.7 p17; unit 33 -->

<!-- source: CN V2.7 p17; unit 34 -->

最後に、U-Boot ブート ロゴを有効にするために、次の DTS 構成を追加します。

<!-- source: CN V2.7 p17; unit 35 -->

RGB 入力の場合:

<!-- source: CN V2.7 p17; unit 36 -->

```text
 &route_rgb {
      status = "okay";

+
+     bridge = <&i2c2_rk628>;
 };
```

<!-- source: CN V2.7 p17; unit 37 -->

HDMI入力の場合:

<!-- source: CN V2.7 p17; unit 38 -->

```text
&route_hdmi {
      status = "okay";
+

+     bridge = <&i2c2_rk628>;
      force-bus-format = <MEDIA_BUS_FMT_RGB888_1X24>;
      force-output;
      force_timing{
```

<!-- source: CN V2.7 p17; unit 39 -->

U-Boot ロゴからカーネル ロゴに移行するときのちらつきを回避するには、次のコミット情報を含むパッチがカーネルに含まれていることを確認してください。

<!-- source: CN V2.7 p17; unit 40 -->

```text
misc: rk628: add support uboot logo

Type: Function

Redmine ID: #496880 #491750
Associated modifications: NULL
Test: NULL

Change-Id: I311e2c9682f835b377ea9082e1d3a88688167172
Signed-off-by: Guochun Huang <hero.huang@rock-chips.com>
```

<!-- source: CN V2.7 p17; unit 41 -->

#### 3.1.2 カーネル (ドライバー/その他/rk628) {#312-kernel-driversmiscrk628}

<!-- source: CN V2.7 p17; unit 42 -->

Rockchip カーネルプラットフォームでは、RK628 Misc を初めて追加したり、ドライバー/misc が RK628 ドライバーを持たないときに、カーネルの Misc RK628 ソースをドライバ/misc に直接コピーします。ドライバ/misc/Kconfig、ドライバ/misc/Makefile と Arch/arm64/configs/rockchip_defconfig を変更して、RK628 をコンパイルします。このパッチを参照してください。

<!-- source: CN V2.7 p18; unit 43 -->

```text
diff --git a/drivers/misc/Kconfig b/drivers/misc/Kconfig
index 276c7c4fef15..8481b9613bc9 100644
--- a/drivers/misc/Kconfig

+++ b/drivers/misc/Kconfig
@@ -5,6 +5,8 @@

 menu "Misc devices"

+source "drivers/misc/rk628/Kconfig"
+
 config RK803
      tristate "RK803"
      default n
diff --git a/drivers/misc/Makefile b/drivers/misc/Makefile
index b296e760fd47..14642c54a2bc 100644

--- a/drivers/misc/Makefile
+++ b/drivers/misc/Makefile
@@ -3,6 +3,7 @@
 # Makefile for misc devices that really don't fit anywhere else.
 #

+obj-y                 += rk628/
 obj-$(CONFIG_RK803)   += rk803.o
 obj-y                 += rockchip/
 obj-$(CONFIG_LT7911D_FB_NOTIFIER) += lt7911d-fb-notifier.o
diff --git a/arch/arm64/configs/rockchip_defconfig b/arch/arm64/configs/rockchip_defconfig
index 28340b4bdfae..dbb7d9e55b62 100644

--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -294,6 +294,8 @@ CONFIG_BLK_DEV_LOOP_MIN_COUNT=16
 CONFIG_BLK_DEV_RAM=y
 CONFIG_BLK_DEV_RAM_SIZE=8192
 CONFIG_BLK_DEV_NVME=y
+CONFIG_RK628_MISC=y
+CONFIG_RK628_MISC_HDMITX=y
 CONFIG_LT7911D_FB_NOTIFIER=y
 CONFIG_SRAM=y
 CONFIG_UID_SYS_STATS=y
@@ -557,7 +559,6 @@ CONFIG_ROCKCHIP_THERMAL=y

 CONFIG_WATCHDOG=y
 CONFIG_DW_WATCHDOG=y
 CONFIG_MFD_RK618=y
-CONFIG_MFD_RK628=y
 CONFIG_MFD_RK630_I2C=y
 CONFIG_MFD_RK806_I2C=y
 CONFIG_MFD_RK806_SPI=y
@@ -640,7 +641,6 @@ CONFIG_ROCKCHIP_LVDS=y
 CONFIG_ROCKCHIP_RGB=y
 CONFIG_ROCKCHIP_DW_HDCP2=y
 CONFIG_DRM_ROCKCHIP_RK618=y
-CONFIG_DRM_ROCKCHIP_RK628=y
CONFIG_DRM_PANEL_SIMPLE=y
CONFIG_DRM_PANEL_MAXIM_MAX96752F=y
CONFIG_DRM_PANEL_MAXIM_MAX96772=y
```

<!-- source: CN V2.7 p18; unit 44 -->

<!-- source: CN V2.7 p18; unit 45 -->

<!-- source: CN V2.7 p19; unit 46 -->

<!-- source: CN V2.7 p19; unit 47 -->

重要: CONFIG_MFD_RK628 と CONFIG_DRM_ROCKCHIP_RK628 は旧 RK628 ドライバーを選定し、rockchip_defconfig から削除する必要があります。

<!-- source: CN V2.7 p19; unit 48 -->

その他のドライバーはデフォルトでコンパイルされます。 DTS はどのドライバーを実行するかを選択します。

<!-- source: CN V2.7 p19; unit 49 -->

### 3.2 HDMI IN パス (ドライバー/メディア/i2c/rk628) {#32-hdmi-in-path-driversmediai2crk628}

<!-- source: CN V2.7 p19; unit 50 -->

5.10 より前のカーネルの場合は、rk628_for-all パッチ パッケージを使用します。カーネル 5.10 の場合は、kernel_5.10_rk628_media_patch を使用します。 Media RK628 ドライバーを drivers/media/i2c/rk628/ にコピーし、drivers/media/i2c/Kconfig、drivers/media/i2c/Makefile、および Arch/arm64/configs/rockchip_defconfig を変更して RK628 をコンパイルします。以下のパッチを参照してください。

<!-- source: CN V2.7 p19; unit 51 -->

```text
diff --git a/drivers/media/i2c/Kconfig b/drivers/media/i2c/Kconfig
index f3273756c612..609bb5e3db07 100644
--- a/drivers/media/i2c/Kconfig

+++ b/drivers/media/i2c/Kconfig
@@ -414,6 +414,8 @@ config VIDEO_OTP_EEPROM
      help
       This driver supports OTP load from eeprom.

+source "drivers/media/i2c/rk628/Kconfig"
+
 config VIDEO_SAA7110
      tristate "Philips SAA7110 video decoder"
      depends on VIDEO_V4L2 && I2C
diff --git a/drivers/media/i2c/Makefile b/drivers/media/i2c/Makefile
index 26edd6f7590e..d6f4128b19a5 100644

--- a/drivers/media/i2c/Makefile
+++ b/drivers/media/i2c/Makefile
@@ -141,6 +141,7 @@ obj-$(CONFIG_VIDEO_ML86V7667) += ml86v7667.o
 obj-$(CONFIG_VIDEO_OV2659) += ov2659.o
 obj-$(CONFIG_VIDEO_TC358743) += tc358743.o
 obj-$(CONFIG_VIDEO_TC35874X) += tc35874x.o
+obj-$(CONFIG_VIDEO_RK628) += rk628/
 obj-$(CONFIG_VIDEO_AR0230) += ar0230.o
 obj-$(CONFIG_VIDEO_GC02M2) += gc02m2.o
 obj-$(CONFIG_VIDEO_GC08A3) += gc08a3.o
diff --git a/arch/arm64/configs/rockchip_defconfig b/arch/arm64/configs/rockchip_defconfig
index 95ad81b12a69..c66f67ecd0c2 100644

--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -567,6 +567,8 @@ CONFIG_VIDEO_ROCKCHIP_ISPP=y
 CONFIG_VIDEO_ROCKCHIP_HDMIRX=y
 CONFIG_VIDEO_LT6911UXC=y
 CONFIG_VIDEO_LT7911D=y
+CONFIG_VIDEO_RK628_CSI=y
+CONFIG_VIDEO_RK628_BT1120=y
 CONFIG_VIDEO_TC35874X=y
 CONFIG_VIDEO_GC0312=y
 CONFIG_VIDEO_GC2145=y
```

<!-- source: CN V2.7 p19; unit 52 -->

<!-- source: CN V2.7 p20; unit 53 -->

<!-- source: CN V2.7 p20; unit 54 -->

メディア ドライバーはデフォルトでコンパイルされます。 DTS はどのドライバーを実行するかを選択します。

<!-- source: CN V2.7 p20; unit 55 -->

## 4. . SoCとRK628間のI2C通信 {#4-i2c-communication-between-the-soc-and-rk628}

<!-- source: CN V2.7 p20; unit 56 -->

SoC は I2C 上で RK628 と通信します。典型的な 7 ビット RK628 アドレスは 0x50 です。複数の RK628 デバイスが I2C バスを共有したら、RK628 GPIO を使用して I2C アドレスを変更します。

<!-- source: CN V2.7 p20; unit 57 -->

![元の技術的な図 — EN V2.3、p13](/docs/rockchip-rk628-porting/assets/en-p13-X201.webp)

*元の技術図: EN V2.3、p13.*

図内のテキスト: I2C アドレスは 7 ビットです。上の 4 つはデバイスを識別し、4'b1010 に設定されます。下の 3 つはデバイスアドレスです。 GPIO は、さまざまなシナリオに合わせてスレーブ アドレスをプログラムできます。一般的なアドレスは 7'b1010000 です。

| アドレスビット | パッド名 | GPIO設定 |
| --- | --- | --- |
| cfg_slvadr[2] | IO_GPIO0a1 | GPIO0A_OE[1]=1’b1 |
| cfg_slvadr[1] | IO_GPIO0a0 | GPIO0A_OE[0]=1’b1 |
| cfg_slvadr[0] | IO_GPIO3b3 | GPIO3B_OE[2]=1’b1 |

<!-- source: CN V2.7 p20; unit 58 -->

たとえば、スレーブ アドレス 0x50 と 0x51 の場合は次のようになります。

<!-- source: CN V2.7 p20; unit 59 -->

![元の技術的な図 — EN V2.3、p13](/docs/rockchip-rk628-porting/assets/en-p13-X202.webp)

*元の技術図: EN V2.3、p13.*

<!-- source: CN V2.7 p20; unit 60 -->

![元の技術的な図 — EN V2.3、p13](/docs/rockchip-rk628-porting/assets/en-p13-X203.webp)

*元の技術図: EN V2.3、p13.*

| I2C セル | I2C アドレス |
| --- | --- |
| 0 | 7'b1010000 (0x50) |
| 1 | 7'b1010001 (0x51) |

<!-- source: CN V2.7 p20; unit 61 -->

GPIO0a0 と GPIO0a1 を低めに保ちます。GPIO3b3 高では、スレーブアドレスは 0x51 (7'b1010001);GPIO3b3 で、0x50 (7'b1010000) です。

<!-- source: CN V2.7 p21; unit 62 -->

## 5. .. ミス {#5-misc}

<!-- source: CN V2.7 p21; unit 63 -->

### 5.1 MISCドライバーの紹介 {#51-misc-driver-introduction}

<!-- source: CN V2.7 p21; unit 64 -->

RK628のMiscのドライバーは表示プロトコル変換のためのRK628の表示道を実行します。入力はRGB、BT1120またはHDMIです;出力はLVDS、GVI、DSI、RGB、BT1120またはHDMIです。

<!-- source: CN V2.7 p21; unit 65 -->

#### 5.1.1 ドライバーの移植 {#511-driver-porting}

<!-- source: CN V2.7 p21; unit 66 -->

「ドライバーの移植手順」→「パスの表示」を参照してください。

<!-- source: CN V2.7 p21; unit 67 -->

#### 5.1.2 U-Boot ドライバーのディレクトリ構造 {#512-u-boot-driver-directory-structure}

<!-- source: CN V2.7 p21; unit 68 -->

```text
drivers/video/drm/rk628/
├── Makefile

├── panel.c
├── panel.h
├── rk628.c
├── rk628_combtxphy.c
├── rk628_combtxphy.h
├── rk628_cru.c
├── rk628_cru.h
├── rk628_dsi.c
├── rk628_dsi.h
├── rk628_gvi.c
├── rk628_gvi.h
├── rk628.h

├── rk628_hdmirx.c
├── rk628_hdmirx.h
├── rk628_hdmitx.h
├── rk628_lvds.c
├── rk628_lvds.h
├── rk628_post_process.c
├── rk628_post_process.h
├── rk628_rgb.c
└── rk628_rgb.h
```

<!-- source: CN V2.7 p21; unit 69 -->

#### 5.1.3 カーネルドライバーのディレクトリ構造 {#513-kernel-driver-directory-structure}

<!-- source: CN V2.7 p21; unit 70 -->

```text
drivers/misc/rk628/
├── Kconfig
├── Makefile

├── panel.c
├── panel.h
├── rk628.c
├── rk628_combrxphy.c
├── rk628_combrxphy.h
├── rk628_combtxphy.c
├── rk628_combtxphy.h
├── rk628_config.c

├── rk628_config.h
├── rk628_cru.c
├── rk628_cru.h
├── rk628_csi.c
├── rk628_csi.h
├── rk628_dsi.c
├── rk628_dsi.h
├── rk628_efuse.c
├── rk628_efuse.h
├── rk628_gpio.h
├── rk628_grf.h
├── rk628_gvi.c

├── rk628_gvi.h
├── rk628.h
├── rk628_hdmirx.c
├── rk628_hdmirx.h
├── rk628_hdmitx.c
├── rk628_hdmitx.h
├── rk628_lvds.c
├── rk628_lvds.h
├── rk628_pinctrl.c
├── rk628_pinctrl.h
├── rk628_post_process.c
├── rk628_post_process.h
├── rk628_rgb.c

├── rk628_rgb.h
```

<!-- source: CN V2.7 p22; unit 71 -->

<!-- source: CN V2.7 p22; unit 72 -->

#### 5.1.4 DTS 構成の概要 {#514-dts-configuration-overview}

<!-- source: CN V2.7 p22; unit 73 -->

例: RGB → DSI。

<!-- source: CN V2.7 p22; unit 74 -->

```text
&i2c2 {
   clock-frequency = <400000>;

   status = "okay";

   i2c2_rk628: rk628@50 {
      compatible = "rockchip,rk628";
      reg = <0x50>;
      interrupt-parent = <&gpio0>;
      interrupts = <20 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio2 RK_PA2 GPIO_ACTIVE_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_reset>;
      status = "okay";
   };

};

&pinctrl {
   rk628 {
      rk628_reset: rk628-reset {
         rockchip,pins = <2 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;
      };

   };
};

&i2c2_rk628 {
   /* soc_24M optional */
   pinctrl-names = "default";
   pinctrl-0 = <&rk628_reset &refclk_pins>;
   assigned-clocks = <&pmucru CLK_WIFI>;
   assigned-clock-rates = <24000000>;
   clocks = <&pmucru CLK_WIFI>;
   clock-names = "soc_24M";


   panel-backlight = <&backlight>;
   panel-power-supply = <&vcc3v3_lcd0_n>;
   panel-enable-gpios = <&gpio2 RK_PC6 GPIO_ACTIVE_HIGH>;

   panel-reset-delay-ms = <10>;
   panel-enable-delay-ms = <10>;
   panel-prepare-delay-ms = <60>;
   panel-unprepare-delay-ms = <10>;
   panel-disable-delay-ms = <60>;
   panel-init-delay-ms = <60>;

   rk628-rgb-in;
   rk628-dsi-out {

      dsi,eotp;
      dsi,video-mode;
      dsi,format = "rgb888";
      dsi,lanes = <4>;
      status = "okay";

      rk628-panel {
         panel-init-sequence = [
            05 78 01 11
            05 78 01 29
         ];


         panel-exit-sequence = [
            05 00 01 28
            05 00 01 10
         ];
      };
   };

   display-timings {
      src-timing {
         clock-frequency = <148500000>;
         hactive = <1920>;
         vactive = <1080>;
         hfront-porch = <88>;

         hsync-len = <44>;
         hback-porch = <148>;
         vfront-porch = <4>;
         vsync-len = <5>;
         vback-porch = <36>;
         hsync-active = <1>;

         vsync-active = <1>;
         de-active = <0>;
         pixelclk-active = <0>;
      };

      dst-timing {
         clock-frequency = <148500000>;
         hactive = <1920>;
         vactive = <1080>;
         hfront-porch = <88>;
         hsync-len = <44>;
         hback-porch = <148>;

         vfront-porch = <4>;
         vsync-len = <5>;
         vback-porch = <36>;
         hsync-active = <1>;
         vsync-active = <1>;
         de-active = <0>;
         pixelclk-active = <0>;
      };
   };
};
```

<!-- source: CN V2.7 p23; unit 75 -->

<!-- source: CN V2.7 p24; unit 76 -->

<!-- source: CN V2.7 p24; unit 77 -->

### 5.2 コアドライバーの構成 {#52-core-driver-configuration}

<!-- source: CN V2.7 p24; unit 78 -->

#### 5.2.1 RK628ノード構成 {#521-rk628-node-configuration}

<!-- source: CN V2.7 p24; unit 79 -->

SoC は I2C 上で RK628 と通信します。たとえば、RK3568 を例にすると、DTS I2C ノードの RK628 ノード (i2c2_rk628: rk628@50) を追加します。

<!-- source: CN V2.7 p24; unit 80 -->

```text
&i2c2 {
   clock-frequency = <400000>;

   status = "okay";

   i2c2_rk628: rk628@50 {
      compatible = "rockchip,rk628";
      reg = <0x50>;
      enable-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio2 RK_PA2 GPIO_ACTIVE_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_reset>;
      status = "okay";
   };
};


&pinctrl {
   rk628 {
      rk628_reset: rk628-reset {
         rockchip,pins = <2 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;
      };
   };
};
```

<!-- source: CN V2.7 p25; unit 81 -->

<!-- source: CN V2.7 p25; unit 82 -->

RK628ノードプロパティ:

<!-- source: CN V2.7 p25; unit 83 -->

| プロパティ | 説明 | オプションの値 |
| --- | --- | --- |
| 互換性のある | 互換性のある | RK628のMiscを「ロックチップ、rk628」と互換性がある置って下さい |
| 登録 | RK628 I2C スレーブアドレス | 0x50/0x51、ハードウェアによる |
| GPIO を有効にする | RK628はGPIOの参照を可能にしました | ハードウェアに応じて設定する |
| リセット-GPIO | RK628はGPIOの参照をリセットします | ハードウェアに応じて設定する |
| pinctrl-names | RK628 リセットピンのマウを GPIO に設定します。 | ハードウェアに応じて設定する |
| pinctrl-0 | RK628 リセットピンのマウを GPIO に設定します。 | ハードウェアに応じて設定する |

<!-- source: CN V2.7 p25; unit 84 -->

#### 5.2.2 24 MHz 動作時計 {#522-24-mhz-working-clock}

<!-- source: CN V2.7 p25; unit 85 -->

RK628 24 MHzの働く時計は外的な24M水晶かSOC 24 MHz CLKピンから来ることができます。外的な水晶を使う場合、次の構成は省略することができます。

<!-- source: CN V2.7 p25; unit 86 -->

RK628D HDMI / GVI OUT パスと RK628F/H RGB → HDMI パスは、クロックがソースを共有するために、SoC の 24 MHz CLK 出力を RK628 動作クロックとして必要とすることに注意してください。このような場合、外部 24M クリスタルにより表示の問題が発生する可能性があります。 RK628F/H はコモンソースクロック処理を改善します。HDMI RX によって検出された TMDS CLK は CRU PLL リファレンスとして使用されます。したがって、HDMI IN パスは SoC の 24 MHz CLK をリファレンスとして必要としません。

<!-- source: CN V2.7 p25; unit 87 -->

RK3568 (他の Rockchip プラットフォームは別の SoC からの RK628 24M クリスタル クロックでカバーされています) の場合、REF_CLKOUT (clk_wifi / gpio0_a0)、CAM_CLKOUT1 (clk_cam1_out / gpio4_b0) および ETH_REFCLK_25M_M0 を含むいくつかのピンが 24 MHz を出力できます。 (clk_mac1_out / gpio3_b0)。最初のものは以下で使用されます。

<!-- source: CN V2.7 p25; unit 88 -->

1\. DTS RK628ノードでこの設定を参照します。

<!-- source: CN V2.7 p25; unit 89 -->

```text
&i2c2_rk628 {
   /* soc_24M optional */
   pinctrl-names = "default";

   pinctrl-0 = <&rk628_reset &refclk_pins>;
   assigned-clocks = <&pmucru CLK_WIFI>;
   assigned-clock-rates = <24000000>;
   clocks = <&pmucru CLK_WIFI>;
   clock-names = "soc_24M";
   ......
};
```

<!-- source: CN V2.7 p26; unit 90 -->

2\。次の構成はすでに rk3568-pinctrl.dtsi で提供されています。

<!-- source: CN V2.7 p26; unit 91 -->

```text
&pinctrl {
   ......
   refclk {

      /omit-if-no-ref/
      refclk_pins: refclk-pins {
         rockchip,pins =
           /* refclk_ou */
           <0 RK_PA0 1 &pcfg_pull_none>;
      };
   };
   ......
};
```

<!-- source: CN V2.7 p26; unit 92 -->

24 MHz CLK プロパティ:

<!-- source: CN V2.7 p26; unit 93 -->

| プロパティ | 説明 | オプションの値 |
| --- | --- | --- |
| pinctrl-names | refclk ピン マルチプレクサを設定する | ハードウェアに従って構成します。 上記RK628プロパティをオーバーライドするので、rk628_reset参照も含まれます。 |
| pinctrl-0 | refclk ピン マルチプレクサを設定する | ハードウェアに従って構成します。 上記RK628プロパティをオーバーライドするので、rk628_reset参照も含まれます。 |
| 割り当てられたクロック | RK628に割り当てられた時計の参照 | ハードウェアに応じて設定する |
| 割り当てられたクロックレート | RK628 (Hz) に割り当てられたクロック率 | <24000000> |
| 時計 | 参照されるクロック ハンドルのリスト | ハードウェアに応じて設定する |
| クロック名 | 時計に付けられた名前 | "soc_24M" |

<!-- source: CN V2.7 p26; unit 94 -->

#### 5.2.3 入出力モジュールの選択 {#523-selecting-input-and-output-modules}

<!-- source: CN V2.7 p26; unit 95 -->

DTS RK628 ノードでは、必要な入力/出力モジュールプロパティ(boolean)またはノードを設定します。各モジュールノードで対応する機能パラメータを設定します。

<!-- source: CN V2.7 p26; unit 96 -->

```text
&i2c2_rk628 {
   ......

   rk628-rgb-in;
   rk628-dsi-out {
      ......
   };
   ......
};
```

<!-- source: CN V2.7 p26; unit 97 -->

RGB → DSI では、"rk628-rgb-in;" プロパティで RGB 入力と "rk628-dsi-out" ノードを選択して DSI 出力を選択します。 現在の Misc の入力モジュールは RGB IN、BT1120 IN および HDMI IN です。 出力モジュールは LVDS、GVI、DSI および HDMI です。 入力モジュール構成と出力モジュールの詳細については、モジュール構成を参照してください。

<!-- source: CN V2.7 p27; unit 98 -->

#### 5.2.4 パネル構成 {#524-panel-configuration}

<!-- source: CN V2.7 p27; unit 99 -->

DTS RK628ノードでは、パネル仕様に応じてバックライト、供給、リセットピン、電源投入タイミング、表示タイミングを設定します。この設定はHDMITXパスには必要ありません。

<!-- source: CN V2.7 p27; unit 100 -->

```text
&i2c2_rk628 {
   ......

   panel-backlight = <&backlight>;
   panel-power-supply = <&vcc3v3_lcd0_n>;
   panel-enable-gpios = <&gpio2 RK_PC6 GPIO_ACTIVE_HIGH>;

   panel-reset-delay-ms = <10>;
   panel-enable-delay-ms = <10>;
   panel-prepare-delay-ms = <60>;
   panel-unprepare-delay-ms = <10>;
   panel-disable-delay-ms = <60>;
   panel-init-delay-ms = <60>;
   ......
   display-timings {
      src-timing {

         clock-frequency = <148500000>;
         hactive = <1920>;
         vactive = <1080>;
         hfront-porch = <88>;
         hsync-len = <44>;
         hback-porch = <148>;
         vfront-porch = <4>;
         vsync-len = <5>;
         vback-porch = <36>;
         hsync-active = <1>;
         vsync-active = <1>;
         de-active = <0>;

         pixelclk-active = <0>;
      };

      dst-timing {
         clock-frequency = <148500000>;
         hactive = <1920>;
         vactive = <1080>;
         hfront-porch = <88>;
         hsync-len = <44>;
         hback-porch = <148>;
         vfront-porch = <4>;
         vsync-len = <5>;
         vback-porch = <36>;

         hsync-active = <1>;
         vsync-active = <1>;
         de-active = <0>;
         pixelclk-active = <0>;
      };
   };
   ......
};
```

<!-- source: CN V2.7 p28; unit 101 -->

パネルのプロパティ:

<!-- source: CN V2.7 p28; unit 102 -->

| プロパティ | 説明 | オプションの値 |
| --- | --- | --- |
| パネル有効化-GPIOS | パネル有効 GPIO リファレンス [オプション] | ハードウェアに応じて設定する |
| パネルリセット-GPIOS | パネルリセット GPIO リファレンス [オプション] | ハードウェアに応じて設定する |
| パネルバックライト | パネルバックライト[オプション] | ハードウェアに応じて設定する |
| パネルリセット遅延ミリ秒 | パネル電源投入タイミング | パネル仕様を参照してください |
| パネル有効化遅延ミリ秒 | パネル電源投入タイミング | パネル仕様を参照してください |
| パネル準備遅延ミリ秒 | パネル電源投入タイミング | パネル仕様を参照してください |
| パネル準備解除遅延ミリ秒 | パネル電源投入タイミング | パネル仕様を参照してください |
| パネル無効化遅延ミリ秒 | パネル電源投入タイミング | パネル仕様を参照してください |
| パネル初期化遅延ミリ秒 | パネル電源投入タイミング | パネル仕様を参照してください |
| ソースタイミング | SoC-to-RK628表示タイミングノード | dst タイミングに対して水平方向と垂直方向に個別にスケーリングします。 |
| 夏時間のタイミング | パネル表示タイミングノード | パネル仕様を参照してください |
| クロック周波数 | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| ハアクティブ | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| アクティブな | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| hフロントポーチ | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| バックポーチ | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| hsync-len | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| vフロントポーチ | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| vバックポーチ | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| vsync-len | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| hsync-アクティブ | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| vsync-アクティブ | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| 非アクティブ | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |
| ピクセルクロックアクティブ | 表示タイミング | パネル仕様と実際のスケーラー構成を参照してください。 |

<!-- source: CN V2.7 p28; unit 103 -->

異なる入力解像度と出力解像度の間でスケーリングする場合、入力タイミングを src-timing に、出力タイミングを dst-timing に配置します。アクティブなディスプレイ部分とブランキング部分は同じスケーリング比を使用する必要があります。

<!-- source: CN V2.7 p29; unit 104 -->

```text
src: hactive / dst: hactive = src: hblanking / dst: hblanking
src: vactive / dst: vactive = src: vblanking / dst: vblanking
hblanking = hfront-porch + hback-porch + hsync-len

vblanking = vfront-porch + vback-porch + vsync-len
```

<!-- source: CN V2.7 p29; unit 105 -->

フレーム レートもスケーリングの前後で変化しない必要があります。

<!-- source: CN V2.7 p29; unit 106 -->

```text
src: clock-frequency / (htotal * vtotal) = dst: clock-frequency / (htotal *
vtotal)
htotal = hactive + hfront-porch + hback-porch + hsync-len

vtotal = vactive + vfront-porch + vback-porch + vsync-len
```

<!-- source: CN V2.7 p29; unit 107 -->

入力解像度と出力解像度が同じ場合は、src-timing と dst-timing で同じターゲット タイミングを使用します。

<!-- source: CN V2.7 p29; unit 108 -->

同じ解像度の 2 つの DSI パネル、または同じ解像度の 2 つの LVDS パネルの場合、元の単一パネル構成と比較して、src-timing と dst-timing の両方のクロック周波数、hactive、hfront-porch、hback-porch、および hsync-len を 2 倍します。

<!-- source: CN V2.7 p29; unit 109 -->

#### 5.2.5 さまざまな表示パスの組み合わせ {#525-different-display-path-combinations}

<!-- source: CN V2.7 p29; unit 110 -->

次の DTS の例を参照してください。各パスの詳細については、「現在 DTS でサポートされている組み合わせ」を参照してください。

<!-- source: CN V2.7 p29; unit 111 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2bt1120-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-dual-ddr4-v10.dts

arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2gvi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2lvds-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2lvds-dual-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2gvi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2hdmi-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2lvds-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2lvds-dual-ddr4-v10.dts
```

<!-- source: CN V2.7 p29; unit 112 -->

#### 5.2.6 出力信号の調整 {#526-output-signal-adjustment}

<!-- source: CN V2.7 p29; unit 113 -->

##### 5.2.6.1 GVI / LVDS / MIPI TX 信号の調整 {#5261-gvi--lvds--mipi-tx-signal-adjustment}

<!-- source: CN V2.7 p29; unit 114 -->

1\. comb_tx電圧とプリエンファシスレジスタは、独立して10レーンペア(tx0〜tx9のレジスタ構成)を制御します。 インターフェイスマッピングは次のとおりです。

<!-- source: CN V2.7 p30; unit 116 -->

| COMB_TX | GVI | LVDS / MIPI |
| --- | --- | --- |
| TX0 P/N | GVI_TX0 P/N | L/M0_TX0 P/N |
| TX1 P/N | GVI_TX1 P/N | L/M0_TX1 P/N |
| TX2 P/N | / | L/M0_TXCLK P/N |
| TX3 P/N | GVI_TX2 P/N | L/M0_TX2 P/N |
| TX4 P/N | GVI_TX3 P/N | L/M0_TX3 P/N |
| TX5 P/N | GVI_TX4 P/N | L/M1_TX0 P/N |
| TX6 P/N | GVI_TX5 P/N | L/M1_TX1 P/N |
| TX7 P/N | / | L/M1_TXCLK P/N |
| TX8 P/N | GVI_TX6 P/N | L/M1_TX2 P/N |
| TX9 P/N | GVI_TX7 P/N | L/M1_TX3 P/N |

<!-- source: CN V2.7 p30; unit 117 -->

2\。レジスタに直接書き込むことで信号調整をテストします。これらの設定は再起動後は存続しません。永続的な構成の場合は、以下のパッチを変更してください。

<!-- source: CN V2.7 p30; unit 118 -->

```text
# 1. 电压缩放 N=0(75%), 1/2(100%), 3(125%) (通常无需调节)
# echo 0x90004 $val > /d/rk628/2-0050/registers/combtxphy

# $val:
#   tx0[Bit1:0], tx1[Bit3:2], tx2[Bit5:4], tx3[Bit7:6], tx4[Bit9:8]
#   tx5[Bit17:16], tx6[Bit19:18], tx7[Bit21:20], tx8[Bit23:22], tx9[Bit25:24]
# 以 1(100%) 为例:
echo 0x90004 0x01550155 > /d/rk628/2-0050/registers/combtxphy

# 2. 电压调节 N=0~7
# echo 0x90008 $val > /d/rk628/2-0050/registers/combtxphy
# $val:
#   tx0[Bit2:0], tx1[Bit5:3], tx2[Bit8:6], tx3[Bit11:9], tx4[Bit14:12]
#   tx5[Bit18:16], tx6[Bit21:19], tx7[Bit24:22], tx8[Bit27:25], tx9[Bit30:28]
# 以 3 档为例:
echo 0x90008 0x36db36db > /d/rk628/2-0050/registers/combtxphy


# 3. 预加重调节 N=0~9
# echo 0x9000c $val > /d/rk628/2-0050/registers/combtxphy
# $val: tx0[Bit3:0], tx1[Bit7:4], tx2[Bit11:8], tx3[Bit15:12], tx4[Bit19:16]
# echo 0x90010 $val > /d/rk628/2-0050/registers/combtxphy
# $val: tx5[Bit3:0], tx6[Bit7:4], tx7[Bit11:8], tx8[Bit15:12], tx9[Bit19:16]
# 以 5 档为例:
echo 0x9000c 0x55555 > /d/rk628/2-0050/registers/combtxphy
echo 0x90010 0x55555 > /d/rk628/2-0050/registers/combtxphy
```

<!-- source: CN V2.7 p30; unit 119 -->

3\。 GVI TX を例とした出力信号調整パッチ。上記の設定を参照してください。

<!-- source: CN V2.7 p30; unit 120 -->

```text
diff --git a/drivers/misc/rk628/rk628_combtxphy.c b/drivers/misc/rk628/rk628_combtxphy.c

index 3387d8bd73b9..70d7a5422a35 100644
--- a/drivers/misc/rk628/rk628_combtxphy.c
+++ b/drivers/misc/rk628/rk628_combtxphy.c
@@ -139,6 +139,14 @@ static void rk628_combtxphy_gvi_power_on(struct rk628
*rk628)
      usleep_range(100, 200);

      rk628_i2c_update_bits(rk628, COMBTXPHY_CON0,
                      SW_TX_IDLE_MASK, 0);
+
+     // amplitude scale
+     rk628_i2c_write(rk628, COMBTXPHY_CON1, 0x01550155);
+     // amplitude level
+     rk628_i2c_write(rk628, COMBTXPHY_CON2, 0x36db36db);
+     // emphasis level
+     rk628_i2c_write(rk628, COMBTXPHY_CON3, 0x00055555);
+     rk628_i2c_write(rk628, COMBTXPHY_CON4, 0x00055555);
 }


 void rk628_combtxphy_power_on(struct rk628 *rk628)
```

<!-- source: CN V2.7 p31; unit 121 -->

<!-- source: CN V2.7 p31; unit 122 -->

##### 5.2.6.2 HDMI TX 信号の調整 {#5262-hdmi-tx-signal-adjustment}

<!-- source: CN V2.7 p31; unit 123 -->

1\。レジスタに直接書き込むことで信号調整をテストします。これらの設定は再起動後は存続しません。永続的な設定を行うには、以下のパッチを変更してください。

<!-- source: CN V2.7 p31; unit 124 -->

```text
# 1. 驱动强度调节
# echo 0x70388 $val > /d/rk628/2-0050/registers/hdmi

# $val: clk_driver_strength[Bit7:4], data_driver_strength[Bit3:0]
#      范围（强度从低到高）：0x0  ~ 0xF
# 以 0x8 为例:
echo 0x70388 0x88 > /d/rk628/2-0050/registers/hdmi

# 2. 预加重调节
# echo 0x7038c $val > /d/rk628/2-0050/registers/hdmi
# $val: pre_emphasis_strength[Bit6:4]
#      范围（强度从低到高）：0x0  ~ 0x7
#     clk_pre_driver_strength[Bit3:2], data_pre_driver_strength[Bit1:0]
#      范围（强度从低到高）：0x0  ~ 0x3
# 以 pre_emphasis_strength = 0x3, clk/data_pre_driver_strength = 0x3 为例:

echo 0x7038c 0x3f > /d/rk628/2-0050/registers/hdmi
```

<!-- source: CN V2.7 p31; unit 125 -->

2\。 HDMI出力信号調整パッチ。この例では、(74.25M, 165M] を (74.25M, 148.5M] と (148.5M, 165M]) に分割します。

<!-- source: CN V2.7 p31; unit 127 -->

{ 周波数帯域の上限、プリエンファシス、ドライブ強度 }: 上記の設定を参照してください。

<!-- source: CN V2.7 p32; unit 128 -->

```text
diff --git a/drivers/misc/rk628/rk628_hdmitx.c b/drivers/misc/rk628/rk628_hdmitx.c
index f28b78a6b525..2120cf504ebe 100644

--- a/drivers/misc/rk628/rk628_hdmitx.c
+++ b/drivers/misc/rk628/rk628_hdmitx.c
@@ -231,6 +231,7 @@ static void rk628_hdmi_sys_power(struct rk628_hdmi *hdmi,
bool enable)
 static struct rk628_hdmi_phy_config rk628_hdmi_phy_config[] = {
      /* pixelclk pre-emp vlev */
      { 74250000, 0x3f, 0x88 },
+     { 148500000, 0x3f, 0x88 },
      { 165000000, 0x3f, 0x88 },
      { ~0UL,  0x00, 0x00 }
 };
```

<!-- source: CN V2.7 p32; unit 129 -->

##### 5.2.6.3 SSC (スペクトル拡散) {#5263-ssc-spread-spectrum}

<!-- source: CN V2.7 p32; unit 130 -->

1\。グローバル スペクトル拡散を CPLL に適用して、GVI TX シナリオでスペクトル拡散出力を生成します。

<!-- source: CN V2.7 p32; unit 131 -->

```text
# echo 0xc000c $((val | 0xffff0000)) > /d/rk628/2-0050/registers/cru
# $val:
#   ssmod_spread[Bit12:8](Spread amplitude / 0.1%)

#   ssmod_divval[Bit7:4](Divider required to set the modulation frequency)
#   参数说明⻅下方描述
# 例 ssmod_spread = 3, ssmod_divval = 6 (推荐值):
echo 0xc000c 0xffff0360 > /d/rk628/2-0050/registers/cru
```

<!-- source: CN V2.7 p32; unit 132 -->

(1) ssmod_spread [Bit12:8]:変調深さ。 一般的には5000 ppmを超えるべきではありません。 実際の環境は複雑であるため、測定値が優先される:測定値が0.3%を超えない; 推奨設定は0.3%である。 つまり、`spread = 3`。

<!-- source: CN V2.7 p32; unit 133 -->

(2) ssmod_divval [Bit7:4]: 変調周波数、頻度の変更の速さを示す。 式は次のとおりです。

`f_mod = f_CLKSSCG / (128 × divval)`; `f_CLKSSCG = f_PFD = f_REF / refdiv`.

<!-- source: CN V2.7 p32; unit 134 -->

ここでは、f_modは、30-33 kHzであるべき変調周波数です。 f_REFは、参照(水晶)時計です。 推奨設定は、divval = 6で、f_mod = 31.25 kHzを提供します。

<!-- source: CN V2.7 p32; unit 135 -->

2\。 SSC パッチ。例として GVI TX を使用します。上記の設定を参照してください。

<!-- source: CN V2.7 p32; unit 136 -->

```text
diff --git a/drivers/misc/rk628/rk628_combtxphy.c b/drivers/misc/rk628/rk628_combtxphy.c

index 3387d8bd73b9..70d7a5422a35 100644
--- a/drivers/misc/rk628/rk628_combtxphy.c
+++ b/drivers/misc/rk628/rk628_combtxphy.c
@@ -139,6 +139,9 @@ static void rk628_combtxphy_gvi_power_on(struct rk628 *rk628)
      usleep_range(100, 200);
      rk628_i2c_update_bits(rk628, COMBTXPHY_CON0,
                      SW_TX_IDLE_MASK, 0);
+
+     // ssmod
+     rk628_i2c_write(rk628, CRU_CPLL_CON3, 0xffff0360);
 }
void rk628_combtxphy_power_on(struct rk628 *rk628)
```

<!-- source: CN V2.7 p33; unit 137 -->

<!-- source: CN V2.7 p33; unit 138 -->

### 5.3 入力モジュールの構成 {#53-input-module-configuration}

<!-- source: CN V2.7 p33; unit 139 -->

#### 5.3.1 RGB入力 {#531-rgb-input}

<!-- source: CN V2.7 p33; unit 140 -->

##### 5.3.1.1 RGB 入力構成 {#5311-rgb-input-configuration}

<!-- source: CN V2.7 p33; unit 141 -->

1\. ボーリアンプロパティ "rk628-rgb-in;" を DTS RK628 ノードに追加します。

<!-- source: CN V2.7 p33; unit 142 -->

```text
&i2c2_rk628 {
   ......

   rk628-rgb-in;
   ......
};
```

<!-- source: CN V2.7 p33; unit 143 -->

RGB IN/RGB OUT/BT1120 IN/BT1120 アウトシェアピンで、これらの4つの機能は共存できません。

<!-- source: CN V2.7 p33; unit 144 -->

2\. SoC で RGB 出力を構成します。 RK3568 では、RGB 出力は DRM と RK628 が仮想パネルとして表されます。

<!-- source: CN V2.7 p33; unit 145 -->

```text
/ {
   panel@0 {
      compatible = "simple-panel";


      disp_timings3: display-timings {
         native-mode = <&rgb2dsi_timing>;
         rgb2dsi_timing: timing0 {
           clock-frequency = <148500000>;
           hactive = <1920>;
           vactive = <1080>;
           hfront-porch = <88>;
           hsync-len = <44>;
           hback-porch = <148>;
           vfront-porch = <4>;
           vsync-len = <5>;
           vback-porch = <36>;

           hsync-active = <1>;
           vsync-active = <1>;
           de-active = <0>;
           pixelclk-active = <0>;
         };
      };

      port {
         panel_in_rgb: endpoint {
           remote-endpoint = <&rgb_out_panel>;
         };
      };

   };
};
&route_rgb {
   status = "okay";


   /* for u-boot logo display */
   bridge = <&i2c2_rk628>;
};

&rgb_in_vp2 {
   status = "okay";
};

&rgb {
   status = "okay";


   ports {
      port@1 {
         reg = <1>;

         rgb_out_panel: endpoint {
           remote-endpoint = <&panel_in_rgb>;
         };
      };
   };c
};
```

<!-- source: CN V2.7 p34; unit 146 -->

<!-- source: CN V2.7 p34; unit 147 -->

"panel@0/display-timings/timing0" のタイミングは、"&i2c2_rk628/display-timings/src-timing" と一致する必要があります。

<!-- source: CN V2.7 p34; unit 148 -->

#### 5.3.2 BT1120入力 {#532-bt1120-input}

<!-- source: CN V2.7 p34; unit 149 -->

##### 5.3.2.1 BT1120入力設定 {#5321-bt1120-input-configuration}

<!-- source: CN V2.7 p34; unit 150 -->

続いて、BOoleanプロパティ "rk628-rgb-in;" を DTS RK628ノードの "rk628-bt1120-in;" に置き換えます。

<!-- source: CN V2.7 p34; unit 151 -->

```text
&i2c2_rk628 {
   ......

   rk628-bt1120-in;
   // bt1120-dual-edge;
   // bt1120-yc-swap;
   // bt1120-uv-swap;
   ......
};
```

<!-- source: CN V2.7 p34; unit 152 -->

デュアルエッジのBT1120では、RK628ノードに「bt1120-dual-edge」というブールプロパティを追加します。

<!-- source: CN V2.7 p34; unit 153 -->

「bt1120-yc-swap」と「bt1120-uv-swap」プロパティは、RK628がケーブルでBT1120信号の注文を解釈する方法を変更します。 画像ジオメトリが正しいかどうか、色が間違っている場合は、これらのプロパティを試してください。

<!-- source: CN V2.7 p34; unit 154 -->

RGB IN/RGB OUT/BT1120 IN/BT1120 アウトシェアピンで、共存しない。

<!-- source: CN V2.7 p35; unit 155 -->

#### 5.3.3 HDMI入力 {#533-hdmi-input}

<!-- source: CN V2.7 p35; unit 156 -->

##### 5.3.3.1 HDMI 入力構成 {#5331-hdmi-input-configuration}

<!-- source: CN V2.7 p35; unit 157 -->

HDMI 入力には、SoC に直接接続するか、HDMI ケーブルを介して接続する 2 つの接続タイプがあります。

<!-- source: CN V2.7 p35; unit 158 -->

##### 5.3.3.2 SoC の直接接続 {#5332-direct-soc-connection}

<!-- source: CN V2.7 p35; unit 159 -->

DTS RK628ノードを以下のように設定します。

<!-- source: CN V2.7 p35; unit 160 -->

```text
&i2c2_rk628 {
   ......
   rk628-hdmi-in;

   // src-mode-4k-yuv420;
   ......
};
```

<!-- source: CN V2.7 p35; unit 161 -->

直接 SoC 接続では、HDMI ソースをデフォルトで出力する必要があります。 RK628 では、IO ピンがソースのホットプラグを検出する必要はありません。また、解像度スイッチはサポートされていません。このモードで HDMI 入力信号のドライバポール。

<!-- source: CN V2.7 p35; unit 162 -->

ソースが 4K YUV420 (強制バスフォーマット = MEDIA_BUS_FMT_UYYVYY8_0_5X24 と force_timing が 4K を出力した場合)、 RK628 のボリアンプロパティ "src-mode-4k-yuv420" を追加してください。HDMIRX は、ソースが YUV420 を出力するかどうかを事前に決定できないためです。

<!-- source: CN V2.7 p35; unit 163 -->

SoC HDMI ソースを特定の解像度に強制します。

<!-- source: CN V2.7 p35; unit 164 -->

RK3568 では、HDMI を強制出力として設定し、ソースのタイミングとバスフォーマットを指定します。

<!-- source: CN V2.7 p35; unit 165 -->

```text
#include <dt-bindings/display/media-bus-format.h>

&hdmi {

   status = "okay";
   force-bus-format = <MEDIA_BUS_FMT_RGB888_1X24>;
   force-output;
   force_timing{
      clock-frequency = <594000000>;
      hactive = <3840>;
      vactive = <2160>;
      hback-porch = <296>;
      hfront-porch = <176>;
      vback-porch = <72>;
      vfront-porch = <8>;
      hsync-len = <88>;
      vsync-len = <10>;

      hsync-active = <1>;
      vsync-active = <1>;
      de-active = <0>;
      pixelclk-active = <0>;
   };
};

&hdmi_in_vp0 {
   status = "okay";
};


&hdmi_in_vp1 {
   status = "disabled";
};

&route_hdmi {
   status = "okay";

   /* for u-boot logo display */
   bridge = <&i2c2_rk628>;
   force-bus-format = <MEDIA_BUS_FMT_RGB888_1X24>;
   force-output;
   force_timing{

      clock-frequency = <594000000>;
      hactive = <3840>;
      vactive = <2160>;
      hback-porch = <296>;
      hfront-porch = <176>;
      vback-porch = <72>;
      vfront-porch = <8>;
      hsync-len = <88>;
      vsync-len = <10>;
      hsync-active = <1>;
      vsync-active = <1>;
      de-active = <0>;
      pixelclk-active = <0>;

   };
};
```

<!-- source: CN V2.7 p36; unit 166 -->

<!-- source: CN V2.7 p36; unit 167 -->

HDMIRX パスは、カーネルのブートロゴを表示できるように、&route_hdmi を有効にします。その「フォースアウトプット」、「強制バスフォーマット」と「force_timing」は、「hdmi」ノードにマッチしなければなりません。

<!-- source: CN V2.7 p36; unit 168 -->

Force-bus-format を設定するときに、以下を含めます <dt-bindings/display/media-bus-format.h> DTSで。このヘッダーは表示データ形式を定義します。

<!-- source: CN V2.7 p36; unit 169 -->

SoC での強制 HDMI 出力用のパッチ

<!-- source: CN V2.7 p36; unit 170 -->

Rockchip SoC では、指定された解像度で HDMI 出力を強制するには、次の対応するパッチが必要です。パッチとソース コードを比較して、パッチがすでに適用されているかどうかを確認します。

<!-- source: CN V2.7 p37; unit 171 -->

| パッチ一覧 | コミットメッセージ | パッチの説明 |
| --- | --- | --- |
| 0190-drm-bridge-dw-hdmi-qp-Support-hdmi-force-output-kernel-5-10.patch | dw-hdmi-qp:サポートhdmiの出力 | Rockchipカーネル 5.10 HDMI TX ドライバーから欠損した場合に適用 |
| 0190-drm-bridge-synopsys-Support-hdmi-force-output-kernel-5-10.patch | drm/bridge: シンプシス: hdmi 力出力をサポート | Rockchipカーネル 5.10 HDMI TX ドライバーから欠損した場合に適用 |
| 0190-drm-bridge-synopsys-Support-hdmi-force-output-kernel-4-19.patch | drm/bridge: シンプシス: hdmi 力出力をサポート | Rockchipカーネル 4.19 HDMI TX ドライバーから欠損した場合に適用 |
| 0190-drm-bridge-synopsys-Support-hdmi-force-output.patch | drm/bridge: シンプシス: hdmi 力出力をサポート | Rockchipカーネル4.4 HDMI TXドライバから欠損した場合に適用されます |
| 0189-drm-bridge-synopsys-dw-hdmi-Support-force-logo-displ.patch | dw-hdmi: サポート力ロゴの表示 | Rockchipカーネル4.4 HDMI TXドライバから欠損した場合に適用されます |

<!-- source: CN V2.7 p37; unit 172 -->

##### 5.3.3.3 HDMI ケーブルの接続 {#5333-hdmi-cable-connection}

<!-- source: CN V2.7 p37; unit 173 -->

DTS RK628ノードを以下のように設定します。

<!-- source: CN V2.7 p37; unit 174 -->

```text
&i2c2_rk628 {
   ......
   interrupt-parent = <&gpio0>;

   interrupts = <20 IRQ_TYPE_LEVEL_HIGH>;
   plugin-det-gpios = <&gpio2 RK_PA4 GPIO_ACTIVE_LOW>;
   // hpd-output-inverted;
   rk628-hdmi-in;
   ......
};
```

<!-- source: CN V2.7 p37; unit 175 -->

HDMIケーブルでは、RK628はIOを介してソースのホットプラグを検出し、解像度/カラーフォーマットの変更をサポートしなければなりません。 「プラグインジェット-gpios」、 "interrupt-parent"、および「interrupts」を設定します。 このホットプラグピンは、HDMI側からRK628ではなく、RK628からHDMIソースを検出します。 両端は、通常、他の端を検出する必要があります。

<!-- source: CN V2.7 p37; unit 176 -->

boolean "hpd-output-inverted" は、上記のホットプラグ検出IO設定を反転します。回路が HPD 出力レベルを反転させると有効にします。 GPIO_ACTIVE_LOW / GPIO_ACTIVE_HIGH は、ソフトウェアの反転も一般的に提供できます。

<!-- source: CN V2.7 p37; unit 177 -->

ケーブル モードで HDMIRX 解像度を変更するには、パネル設定セクションの src-timing を必要な解像度に変更します。

<!-- source: CN V2.7 p38; unit 178 -->

##### 5.3.3.4 オーディオ設定 {#5334-audio-configuration}

<!-- source: CN V2.7 p38; unit 179 -->

HDMIが入力されると、RK628はI2Sをマスターとして出力します。 DTS サウンドカード構成:

<!-- source: CN V2.7 p38; unit 180 -->

```text
rk628_dc: rk628-dc {
   compatible = "rockchip,dummy-codec";
   #sound-dai-cells = <0>;

};

&i2s0 {
   rockchip,capture-only;
   status = "okay";
};

/ {
   hdmiin-sound {
      compatible = "simple-audio-card";
      simple-audio-card,format = "i2s";
      simple-audio-card,name = "rockchip,hdmiin";

      simple-audio-card,bitclock-master = <&dailink0_master>;
      simple-audio-card,frame-master = <&dailink0_master>;
      status = "okay";
      simple-audio-card,cpu {
         sound-dai = <&i2s0>;
      };
      dailink0_master: simple-audio-card,codec {
         sound-dai = <&rk628_dc>;
      };
   };
};
```

<!-- source: CN V2.7 p38; unit 181 -->

SoC I2S がスレーブとして機能すると、そのドライバーはクロックが存在しないときに待機します。過度に待機すると Android がクラッシュする可能性があります。次のパッチはタイムアウトを変更します。

<!-- source: CN V2.7 p38; unit 182 -->

```text
diff --git a/sound/soc/rockchip/rockchip_i2s.c b/sound/soc/rockchip/rockchip_i2s.c

index 9bc29fdd13c5..230c350c6765
--- a/sound/soc/rockchip/rockchip_i2s.c
+++ b/sound/soc/rockchip/rockchip_i2s.c
@@ -468,6 +468,9 @@ static int rockchip_i2s_trigger(struct snd_pcm_substream
*substream,
           ret = -EINVAL;
           break;
      }
+     if(substream->stream == SNDRV_PCM_STREAM_CAPTURE) {
+          substream->wait_time = msecs_to_jiffies(100);
+     }

      return ret;

 }
diff --git a/sound/soc/rockchip/rockchip_i2s_tdm.c b/sound/soc/rockchip/rockchip_i2s_tdm.c
index b0c4ce01e2be..0602df42c309
--- a/sound/soc/rockchip/rockchip_i2s_tdm.c
+++ b/sound/soc/rockchip/rockchip_i2s_tdm.c
@@ -1776,6 +1776,9 @@ static int rockchip_i2s_tdm_trigger(struct

snd_pcm_substream *substream,
           ret = -EINVAL;
           break;
      }
+     if(substream->stream == SNDRV_PCM_STREAM_CAPTURE) {
+          substream->wait_time = msecs_to_jiffies(100);
+     }

      return ret;
 }
```

<!-- source: CN V2.7 p39; unit 183 -->

<!-- source: CN V2.7 p39; unit 184 -->

### 5.4 出力モジュール構成 {#54-output-module-configuration}

<!-- source: CN V2.7 p39; unit 185 -->

#### 5.4.1 RGB出力 {#541-rgb-output}

<!-- source: CN V2.7 p39; unit 186 -->

##### 5.4.1.1 RGB 出力構成 {#5411-rgb-output-configuration}

<!-- source: CN V2.7 p39; unit 187 -->

DTS RK628ノードに「rk628-rgb-out;」というブールプロパティを追加します。

<!-- source: CN V2.7 p39; unit 188 -->

```text
&i2c2_rk628 {
   ......
   rk628-rgb-out;

   ......
};
```

<!-- source: CN V2.7 p39; unit 189 -->

RGB IN/RGB OUT/BT1120 IN/BT1120 出力共有ピンは、これらの機能は共存できません。

<!-- source: CN V2.7 p39; unit 190 -->

#### 5.4.2 BT1120の出力 {#542-bt1120-output}

<!-- source: CN V2.7 p39; unit 191 -->

##### 5.4.2.1 BT1120の出力構成 {#5421-bt1120-output-configuration}

<!-- source: CN V2.7 p39; unit 192 -->

DTS RK628ノードに「rk628-bt1120-out;」というブールプロパティを追加します。

<!-- source: CN V2.7 p39; unit 193 -->

```text
&i2c2_rk628 {
   ......
   rk628-bt1120-out;

   // bt1120-dual-edge;
   ......
};
```

<!-- source: CN V2.7 p39; unit 194 -->

デュアルエッジのBT1120では、「bt1120-dual-edge」を追加してください。 RGB IN / RGB OUT / BT1120 IN / BT1120 Outシェアピンと共存できません。

<!-- source: CN V2.7 p40; unit 195 -->

#### 5.4.3 DSI出力 {#543-dsi-output}

<!-- source: CN V2.7 p40; unit 196 -->

##### 5.4.3.1 DSI出力構成 {#5431-dsi-output-configuration}

<!-- source: CN V2.7 p40; unit 197 -->

DTS RK628 ノードの下の "rk628-dsi-out" ノードを追加します。

<!-- source: CN V2.7 p40; unit 198 -->

```text
&i2c2_rk628 {
   ......
   rk628-dsi-out {

      // rockchip,lane-mbps = <1100>;
      // rockchip,dual-channel;
      dsi,eotp;
      dsi,video-mode;
      // dsi,clk-non-continuous;
      dsi,format = "rgb888";
      dsi,lanes = <4>;
      status = "okay";

      rk628-panel {
         panel-init-sequence = [
           ......

           05 78 01 11
           05 78 01 29
         ];

         panel-exit-sequence = [
           05 00 01 28
           05 00 01 10
         ];
      };
   };
   ......
};
```

<!-- source: CN V2.7 p40; unit 199 -->

「rk628-dsi-out」のプロパティ:

<!-- source: CN V2.7 p41; unit 200 -->

| プロパティ | 説明 | オプションの値 |
| --- | --- | --- |
| ロックチップ、レーン-mbps | 指定された MIPI データ帯域幅 [オプション] |  |
| ロックチップ、デュアルチャンネル | シングル/デュアル MIPI [オプション] | デフォルトでは単一の MIPI。このプロパティを追加するとデュアル MIPI が選択されます |
| dsi、eotp | EOTパケット[オプション] |  |
| dsi、ビデオモード | ビデオモード/コマンドモード[オプション] | デフォルトではコマンドモード。このプロパティを追加するとビデオ モードが選択されます |
| dsi、clk-非連続 | 連続/非連続クロック[オプション] | デフォルトでは連続クロック。このプロパティを追加すると、非連続クロックが選択されます |
| dsi、フォーマット | DSIデータフォーマット | "rgb888" / "rgb666" / "rgb666-packed" / "rgb565" |
| dsi、レーン | DSIレーン | デュアル MIPI の場合は、単一 MIPI と同様にレーン数を設定します。 |
| パネル初期化シーケンス | パネル初期化シーケンス | 列 1: データ型; 列 2: の mdelays; 列 3: 各コマンドの payload_lenth; 残りの列: コマンドのペイロード |
| パネル終了シーケンス | パネル出口シーケンス | 上記の通り |

<!-- source: CN V2.7 p41; unit 201 -->

一般的なデータ型

<!-- source: CN V2.7 p41; unit 202 -->

| データ型 | 説明 | パケットサイズ |
| --- | --- | --- |
| 0x03 | 汎用の短い WRITE、パラメータなし | 短い |
| 0x13 | Generic Short WRITE、1 パラメータ | 短い |
| 0x23 | Generic Short WRITE、2 パラメータ | 短い |
| 0x29 | 一般的な長い書き込み、 | 長い |
| 0x05 | DCS ショート WRITE、パラメータなし | 短い |
| 0x15 | DCS ショート WRITE、1 パラメータ | 短い |

<!-- source: CN V2.7 p41; unit 203 -->

##### 5.4.3.2 出力信号の調整 {#5432-output-signal-adjustment}

<!-- source: CN V2.7 p41; unit 204 -->

コアドライバーの設定 → 出力信号の調整 → GVI / LVDS / MIPI TX 信号の調整を参照してください。

<!-- source: CN V2.7 p42; unit 205 -->

#### 5.4.4 LVDS出力 {#544-lvds-output}

<!-- source: CN V2.7 p42; unit 206 -->

##### 5.4.4.1 LVDS 出力構成 {#5441-lvds-output-configuration}

<!-- source: CN V2.7 p42; unit 207 -->

DTS RK628 ノードの下の "rk628-lvds-out" ノードを追加します。

<!-- source: CN V2.7 p42; unit 208 -->

```text
&i2c2_rk628 {
   ......
   rk628-lvds {

      bus-format = <MEDIA_BUS_FMT_RGB888_1X7X4_SPWG>;
      link-type = "single_link";
      status = "okay";
   };
   ......
};
```

<!-- source: CN V2.7 p42; unit 209 -->

「rk628-lvds-out」のプロパティ:

<!-- source: CN V2.7 p42; unit 210 -->

| プロパティ | 説明 | オプションの値 |
| --- | --- | --- |
| バスフォーマット | バスフォーマット | <MEDIA_BUS_FMT_RGB666_1X7X3_SPWG> / <MEDIA_BUS_FMT_RGB888_1X7X4_SPWG> / <MEDIA_BUS_FMT_RGB888_1X7X4_JEIDA> |
| リンクタイプ | リンクの種類 | 「single_link」:シングルチャンネル「dual_link_odd_even_pixels」:デュアルチャンネル;左右にオッズ/アビッドピクセル「dual_link_even_odd_pixels」を運ぶ:デュアルチャンネル;左右に偶数/oddピクセル「dual_link_left_right_pixels」を運ぶ:デュアルチャンネル;左/右パネル「dual_link_right_left_pixels」:デュアルチャンネル;右/左パネル |

<!-- source: CN V2.7 p42; unit 211 -->

##### 5.4.4.2 出力信号の調整 {#5442-output-signal-adjustment}

<!-- source: CN V2.7 p42; unit 212 -->

コアドライバーの設定 → 出力信号の調整 → GVI / LVDS / MIPI TX 信号の調整を参照してください。

<!-- source: CN V2.7 p42; unit 213 -->

#### 5.4.5 GVI出力 {#545-gvi-output}

<!-- source: CN V2.7 p42; unit 214 -->

##### 5.4.5.1 GVI 出力構成 {#5451-gvi-output-configuration}

<!-- source: CN V2.7 p42; unit 215 -->

DTS RK628 ノードの下の "rk628-gvi-out" ノードを追加します。

<!-- source: CN V2.7 p43; unit 216 -->

```text
&i2c2_rk628 {
   ......
   rk628-gvi-out {

      bus-format = "rgb888";
      gvi,lanes = <8>;
      // rockchip,division-mode;
      // rockchip, gvi-frm-rst;
      status = "okay";
   };
   ......
};
```

<!-- source: CN V2.7 p43; unit 217 -->

「rk628-gvi-out」のプロパティ:

<!-- source: CN V2.7 p43; unit 218 -->

| プロパティ | 説明 | オプションの値 |
| --- | --- | --- |
| バスフォーマット | バスフォーマット | "rgb666" / "rgb888" / "rgb10101010" / "yuyv8" / "yuyv10" |
| GVI、レーン | GVI レーン | 1、2、4、8 |
| ロックチップ、ディビジョンモード | 1セクション/ 2セクション [オプション] | デフォルトで1つのセクション; プロパティーを追加すると、2つのセクションを選択します |
| ロックチップ、gvi-frm-rst | フレーム起動時にgvi rstを有効にします [オプション] | デフォルトで無効に; プロパティセットを追加 有効 |

<!-- source: CN V2.7 p43; unit 219 -->

##### 5.4.5.2 レーン順序の入れ替え {#5452-lane-order-swapping}

<!-- source: CN V2.7 p43; unit 220 -->

隣接するピクセルが画像に定期的にスワップされている場合は、コンボックスレーンとgvi_phy_datalaneの間のマッピングを調整するために、次のレジスタを変更します。

<!-- source: CN V2.7 p43; unit 221 -->

```text
# echo 0x80004 $val > /d/rk628/2-0050/registers/combtxphy
# $val(combtx_lane_n):

#   lane0[Bit2:0], lane1[Bit6:4], lane2[Bit10:8], lane3[Bit14:12]
#   lane4[Bit18:16], lane5[Bit22:20], lane6[Bit26:24], lane7[Bit30:28]
# 显示异常时可以优先考虑如下常用   val 值：
# 0x01234567 0x76543210 0x10325476 0x67452301 0x45670123 0x32107654 0x54761023
0x23016745
# 例：
echo 0x80004 0x01234567 > /d/rk628/2-0050/registers/combtxphy
```

<!-- source: CN V2.7 p43; unit 222 -->

対応するソフトウェアの変更は次のとおりです。

<!-- source: CN V2.7 p44; unit 223 -->

```text
diff --git a/drivers/misc/rk628/rk628_gvi.c b/drivers/misc/rk628/rk628_gvi.c
index fb41c2143bb5..ef47e58ad377 100644
--- a/drivers/misc/rk628/rk628_gvi.c

+++ b/drivers/misc/rk628/rk628_gvi.c
@@ -150,6 +150,8 @@ static void rk628_gvi_pre_enable(struct rk628 *rk628, struct
rk628_gvi *gvi)

      rk628_i2c_update_bits(rk628, GVI_SYS_CTRL1, SYS_CTRL1_COLOR_DEPTH_MASK,
                      SYS_CTRL1_COLOR_DEPTH(gvi->color_depth));
+
+     rk628_i2c_write(rk628, GVI_SYS_CTRL3, 0x01234567);
 }

 static void rk628_gvi_enable_color_bar(struct rk628 *rk628,
```

<!-- source: CN V2.7 p44; unit 224 -->

##### 5.4.5.3 出力信号の調整とスペクトラム拡散 {#5453-output-signal-adjustment-and-spread-spectrum}

<!-- source: CN V2.7 p44; unit 225 -->

コアドライバーの設定 → 出力信号の調整 → GVI / LVDS / MIPI TX 信号の調整を参照してください。

<!-- source: CN V2.7 p44; unit 226 -->

SSC については、「コアドライバー設定」→「出力信号調整」→「SSC」を参照してください。

<!-- source: CN V2.7 p45; unit 227 -->

##### 5.4.5.4 RK628F GVIはモデルリストをテストしました {#5454-rk628f-gvi-tested-model-list}

<!-- source: CN V2.7 p46; unit 229 -->

| TCON | モデル | パネルメーカー | 解像度 |
| --- | --- | --- | --- |
| IN8205A | M280DGJ-L30 | イノラックス | 3840*2160 |
| IN8205A | M315DJJ | イノラックス |  |
| 当初はIN8908A;2021年末にIN8210に変更 | S500DJ2-KS5 | イノラックス |  |
| 当初はIN8908A;2021年末にIN8210に変更 | V500DJ2-KS5 | イノラックス |  |
| SW0894A | LC860EQY-FJA5 | 徐州(source: 巡视) |  |
|  | LC550EGE | LGディスプレイ |  |
| Hi3231V530 | HV550QUB-N8D | BOE |  |
| SW0894A | MZ860004-07 | ACT |  |
| SW0894A | 86S13DCX |  |  |
| TLi2461MC | ACT-MZ750004-07 |  |  |
| LP71517 |  |  |  |
| SW08006A | 848.2 |  |  |
| TLi2380EP | ist-ITV-016 | ファンテレビ |  |
| SW08008 |  |  |  |
| 10301 | L22650USWL1 | レノベ |  |
| 10302 | HV860QUB-E1D |  |  |
| CSQ12-B0S | SG8561D03-1 |  |  |
| CSTU01-A0H | H750D4-BA080AA |  |  |
| CSTU01-A0W | SL(LX)-23 |  |  |
| KV7636-VPP | ST7461D02-6 |  |  |
| KV7626 |  |  |  |
| AUO-12417 |  |  |  |
| AUO-12415 | ICB-VN65 | ハイトビジョン |  |
| NT71120MFG-001 |  |  |  |
| EK76603E | V650DK-KS5 |  |  |
| iLITEK-2326 |  |  |  |
| IN8205A |  |  |  |
| MST6M60FV | TN2A1FV4LCZZ |  |  |
|  | HS-86AW-L09PA |  |  |
|  | HV650QUB-F70 |  |  |
|  | CEJZ650L07Q1 | CSOT |  |
|  | MT5461D01-1 | CSOT |  |
|  | BOEI650WQ1 |  |  |
|  | UV650QUB-N90 |  |  |
|  | LC650EQQ-SMA5 |  |  |

<!-- source: CN V2.7 p47; unit 239 -->

#### 5.4.6 HDMI出力 {#546-hdmi-output}

<!-- source: CN V2.7 p47; unit 240 -->

解像度の切り替えをサポートするため、現在のMisc RK628はDRMブリッジとして実装されています。

<!-- source: CN V2.7 p47; unit 241 -->

![元の技術的な図 — EN V2.3、p37](/docs/rockchip-rk628-porting/assets/en-p37-X290.webp)

*元の技術図: EN V2.3、p37.*

<!-- source: CN V2.7 p47; unit 242 -->

##### 5.4.6.1 HDMI 出力構成 {#5461-hdmi-output-configuration}

<!-- source: CN V2.7 p47; unit 243 -->

DTS RK628ノードにボリアンプロパティ「rk628-hdmi-out」を追加します。 "remote-endpoint" を使用して "&rgb" と RK628 を結合します。

<!-- source: CN V2.7 p47; unit 244 -->

```text
&i2c2_rk628 {
   pinctrl-names = "default";

   pinctrl-0 = <&rk628_reset &refclk_pins>;
   assigned-clocks = <&pmucru CLK_WIFI>;
   assigned-clock-rates = <24000000>;
   clock-names = "soc_24M";
   clocks = <&pmucru CLK_WIFI>;

   rk628-rgb-in;
   rk628-hdmi-out;
   // mode-sync-pol = <0>;
   status = "okay";

   port {

      rgb_in_hdmi: endpoint {
         remote-endpoint = <&rgb_out_hdmi>;
      };
   };
};
&route_rgb {
   status = "disabled";

};

&rgb_in_vp2 {
   status = "okay";
};

&rgb {
   status = "okay";

   ports {
      port@1 {
         reg = <1>;


         rgb_out_hdmi: endpoint {
           remote-endpoint = <&rgb_in_hdmi>;
         };
      };
   };
};
```

<!-- source: CN V2.7 p48; unit 245 -->

<!-- source: CN V2.7 p48; unit 246 -->

HDMITX 解像度と極性は標準の解像度に従うので、パネルパラメータは構成されていません。RGB/BT1120 入力では、実際の hsync-active と vsync-active 値に応じてモード同期花を設定してください。1つのプロパティしかないので、hsync-active と vsync-active は等しくなければなりません。デフォルトの偏光は 1 (陽性) です。このプロパティをイメージが破損している場合はお試しください。

<!-- source: CN V2.7 p48; unit 247 -->

HDMITX パスには共通のソースを持つクロックが必要です。そうしないと、表示エラーが発生する可能性があります。コアドライバーの設定 → 24 MHz 動作クロックを参照してください。

<!-- source: CN V2.7 p48; unit 248 -->

##### 5.4.6.2 出力信号の調整 {#5462-output-signal-adjustment}

<!-- source: CN V2.7 p48; unit 249 -->

コアドライバーの設定 → 出力信号の調整 → HDMI TX 信号の調整を参照してください。

<!-- source: CN V2.7 p48; unit 250 -->

##### 5.4.6.3 オーディオ設定 {#5463-audio-configuration}

<!-- source: CN V2.7 p48; unit 251 -->

```text
&i2s0 {
   rockchip,playback-only;

   status = "oaky";
};

/ {
   rk628_sound: rk628-sound {
      compatible = "simple-audio-card";
      simple-audio-card,format = "i2s";
      simple-audio-card,mclk-fs = <128>;
      simple-audio-card,name = "rockchip,hdmi-rk628";
      status = "oaky";
      simple-audio-card,cpu {
         sound-dai = <&i2s0>;
      };
      simple-audio-card,codec {
         sound-dai = <&i2c2_rk628>;
      };

   };
}
```

<!-- source: CN V2.7 p49; unit 252 -->

<!-- source: CN V2.7 p49; unit 253 -->

### 5.5 DTS が現在サポートしている組み合わせ {#55-combinations-currently-supported-by-dts}

<!-- source: CN V2.7 p49; unit 254 -->

#### 5.5.1 RGB→DSI変換 {#551-rgb--dsi-conversion}

<!-- source: CN V2.7 p49; unit 255 -->

参照 DTS:

<!-- source: CN V2.7 p49; unit 256 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
```

<!-- source: CN V2.7 p49; unit 257 -->

これらの DTS ファイルは rk3568-evb.dtsi を RK628 RGB-to-MIPI-DSI サポートと拡張します。 入力モジュール構成と出力モジュールの設定とともにコードを比較して、違いを理解します。

<!-- source: CN V2.7 p49; unit 258 -->

特定のタイミングでの SoC RGB 出力については、「入力モジュール構成」→「RGB 入力」を参照してください。

<!-- source: CN V2.7 p49; unit 259 -->

#### 5.5.2 RGB→LVDS変換 {#552-rgb--lvds-conversion}

<!-- source: CN V2.7 p49; unit 260 -->

参照 DTS:

<!-- source: CN V2.7 p49; unit 261 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2lvds-ddr4-v10.dts
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2lvds-dual-ddr4-v10.dts
```

<!-- source: CN V2.7 p49; unit 262 -->

ソースでは、これらの DTS ファイルが rk3568-evb.dtsi に RK628 RGB-to-MIPI-DSI サポートを追加すると説明されていますが、このセクションは LVDS に関するものです。 rk3568-evb-rk628-rgb2lvds-ddr4-v10.dts はシングルチャンネル LVDS を出力します。 rk3568-evb-rk628-rgb2lvds-dual-ddr4-v10.dts はデュアルチャネル LVDS を出力します。コードを入出力モジュールの説明と比較してください。

<!-- source: CN V2.7 p49; unit 263 -->

特定のタイミングでの SoC RGB 出力については、「入力モジュール構成」→「RGB 入力」を参照してください。

<!-- source: CN V2.7 p49; unit 264 -->

#### 5.5.3 RGB→GVI変換 {#553-rgb--gvi-conversion}

<!-- source: CN V2.7 p49; unit 265 -->

参照 DTS:

<!-- source: CN V2.7 p49; unit 266 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2gvi-ddr4-v10.dts
```

<!-- source: CN V2.7 p49; unit 267 -->

これらの DTS ファイルは rk3568-evb.dtsi を RK628 RGB-to-GVI 変換で拡張します。入力/出力モジュールの説明とコードを比較します。

<!-- source: CN V2.7 p49; unit 268 -->

特定のタイミングでの SoC RGB 出力については、「入力モジュール構成」→「RGB 入力」を参照してください。

<!-- source: CN V2.7 p50; unit 269 -->

#### 5.5.4 RGB→HDMI変換 {#554-rgb--hdmi-conversion}

<!-- source: CN V2.7 p50; unit 270 -->

参照 DTS:

<!-- source: CN V2.7 p50; unit 271 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2hdmi-ddr4-v10.dts
```

<!-- source: CN V2.7 p50; unit 272 -->

これらの DTS ファイルは rk3568-evb.dtsi を RK628 RGB-to-HDMI 変換で拡張します。入出力モジュールの説明とコードを比較します。

<!-- source: CN V2.7 p50; unit 273 -->

HDMITX はパネルがサポートする解像度を検出してターゲット解像度を選択するため、SoC RGB 出力のタイミングは DTS で設定されません。

<!-- source: CN V2.7 p50; unit 274 -->

#### 5.5.5 HDMI→DSI変換 {#555-hdmi--dsi-conversion}

<!-- source: CN V2.7 p50; unit 275 -->

参照 DTS:

<!-- source: CN V2.7 p50; unit 276 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts

arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-dual-ddr4-v10.dts
```

<!-- source: CN V2.7 p50; unit 277 -->

これらの DTS ファイルは rk3568-evb.dtsi を直接 SoC モードで RK628 HDMI-to-DSI 変換で拡張します。 rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts は単一の MIPI DSI を出力します。 rk3568-evb-rk628-hdmi2dsi-dual-ddr4-v10.dts はデュアル MIPI DSI を出力します。 入力/出力モジュールの説明とコードを比較します。

<!-- source: CN V2.7 p50; unit 278 -->

指定されたタイミングでの SoC 出力の場合、ソースには RGB と記載されていますが、入力モジュール構成 → HDMI 入力を指します。この用語を確認してください。

<!-- source: CN V2.7 p50; unit 279 -->

#### 5.5.6 HDMI → LVDS 変換 {#556-hdmi--lvds-conversion}

<!-- source: CN V2.7 p50; unit 280 -->

参照 DTS:

<!-- source: CN V2.7 p50; unit 281 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2lvds-ddr4-v10.dts

arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2lvds-dual-ddr4-v10.dts
```

<!-- source: CN V2.7 p50; unit 282 -->

これらの DTS ファイルは、直接 SoC モードでの RK628 HDMI-to-LVDS 変換で rk3568-evb.dtsi を拡張します。 rk3568-evb-rk628-hdmi2lvds-ddr4-v10.dts は単一チャンネル LVDS を出力します。 rk3568-evb-rk628-hdmi2lvds-dual-ddr4-v10.dts はデュアルチャネル LVDS を出力します。 入力/出力モジュールの説明とコードを比較します。

<!-- source: CN V2.7 p50; unit 283 -->

指定されたタイミングでの SoC 出力の場合、ソースには RGB と記載されていますが、入力モジュール構成 → HDMI 入力を指します。この用語を確認してください。

<!-- source: CN V2.7 p50; unit 284 -->

#### 5.5.7 HDMI → GVI 変換 {#557-hdmi--gvi-conversion}

<!-- source: CN V2.7 p50; unit 285 -->

参照 DTS:

<!-- source: CN V2.7 p51; unit 286 -->

```text
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-ddr4-v10.dtsi
arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2gvi-ddr4-v10.dts
```

<!-- source: CN V2.7 p51; unit 287 -->

これらの DTS ファイルは、直接 SoC モードで RK628 HDMI-to-GVI 変換で rk3568-evb.dtsi を拡張します。入出力モジュールの説明とコードを比較します。

<!-- source: CN V2.7 p51; unit 288 -->

指定されたタイミングでの SoC 出力の場合、ソースには RGB と記載されていますが、入力モジュール構成 → HDMI 入力を指します。この用語を確認してください。

<!-- source: CN V2.7 p51; unit 289 -->

### 5.6 基本的なデバッグコマンド {#56-basic-debugging-commands}

<!-- source: CN V2.7 p51; unit 290 -->

#### 5.6.1 デバッグノードの登録 {#561-register-debug-nodes}

<!-- source: CN V2.7 p51; unit 291 -->

/sys/kernel/debug/regmap の下:

<!-- source: CN V2.7 p51; unit 292 -->

```text
rk3568_t:/ # ls /sys/kernel/debug/regmap/
0-001c        2-0050-dsi1 2-0050-hdmirx 4-0050-gpio0
0-0020        2-0050-efuse 4-0050-adapter 4-0050-gpio1

0-0020-rk817-codec 2-0050-gpio0 4-0050-combrxphy 4-0050-gpio2
2-0050-adapter 2-0050-gpio1 4-0050-combtxphy 4-0050-gpio3
2-0050-combrxphy 2-0050-gpio2 4-0050-cru 4-0050-grf
2-0050-combtxphy 2-0050-gpio3 4-0050-csi 4-0050-gvi
2-0050-cru    2-0050-grf 4-0050-dsi0  4-0050-hdmi
2-0050-csi    2-0050-gvi 4-0050-dsi1  4-0050-hdmirx
2-0050-dsi0   2-0050-hdmi 4-0050-efuse ......
```

<!-- source: CN V2.7 p51; unit 293 -->

または、/sys/kernel/debug/rk628/x-xxxx/registers の下に次のようにします。

<!-- source: CN V2.7 p51; unit 294 -->

```text
rk3568_t:/ # ls /sys/kernel/debug/rk628/2-0050/registers/
adapter combrxphy combtxphy cru csi dsi0 dsi1 efuse gpio0 gpio1 gpio2
gpio3 grf gvi hdmi hdmirx
```

<!-- source: CN V2.7 p51; unit 295 -->

ここでは2はI2Cバス番号と0050はRK628スレーブアドレスです。

<!-- source: CN V2.7 p51; unit 296 -->

1\。 GRF を例として使用して、レジスタを読み取ります。

<!-- source: CN V2.7 p51; unit 297 -->

/sys/kernel/debug/regmap の下:

<!-- source: CN V2.7 p51; unit 298 -->

```text
rk3568_t:/ # cat /sys/kernel/debug/regmap/2-0050-grf/registers
000: 06000088
004: ffffffff

008: 00000000
00c: 00000000
010: 00000001
014: 00000000
018: 00050000
01c: 002c0898
020: 00c00840
......

rk3568_t:/ # cat /sys/kernel/debug/regmap/2-0050-grf/registers | grep 200:
200: 20230321
```

<!-- source: CN V2.7 p52; unit 299 -->

または、/sys/kernel/debug/rk628/x-xxxx/registers の下に次のようにします。

<!-- source: CN V2.7 p52; unit 300 -->

```text
rk3568_t:/ # cat /sys/kernel/debug/rk628/2-0050/registers/grf
rk628_grf:


0x0000: 06000298 ffffffff 00000000 00000001
0x0010: 00000001 00000000 000404b6 002804ba
0x0020: 0046047e 000a079e 00140794 0046047e
0x0030: 00140794 00000004 00000000 00000000
0x0040: 04380004 80000000 00000000 00000000
0x0050: 80000000 00000000 10000000 00000000
0x0060: 000002ea 01f0ea00 00000000 01f00000
0x0070: 0000155c 00005602 00000000 00000000
0x0080: 00006000 00000000 00000000 00000000
......

rk3568_t:/ # cat /sys/kernel/debug/rk628/2-0050/registers/grf | grep 0200:

0x0200: 20230321 00000000 00000000 00000000
```

<!-- source: CN V2.7 p52; unit 301 -->

2\。 GRF を例として使用して、レジスタを書き込みます。

<!-- source: CN V2.7 p52; unit 302 -->

/sys/kernel/debug/regmap の下:

<!-- source: CN V2.7 p52; unit 303 -->

```text
rk3568_t:/ # echo 0x010 0x02000200 > /sys/kernel/debug/regmap/2-0050-
grf/registers
```

<!-- source: CN V2.7 p52; unit 304 -->

または、/sys/kernel/debug/rk628/x-xxxx/registers の下に次のようにします。

<!-- source: CN V2.7 p52; unit 305 -->

```text
rk3568_t:/ # echo 0x010 0x02000200 > /sys/kernel/debug/rk628/2-0050/registers/grf
```

<!-- source: CN V2.7 p52; unit 306 -->

#### 5.6.2 セルフテストコマンド {#562-self-test-commands}

<!-- source: CN V2.7 p52; unit 307 -->

出力が異常な場合は、以下のコマンドで、問題がRK628入力または出力側のかどうかを判断します。これはRK628F/Hのみで利用可能です。

<!-- source: CN V2.7 p52; unit 308 -->

```text
# Enable horizontal color bar
rk3568_t:/ # echo 1 > /sys/kernel/debug/rk628/2-0050/scaler_color_bar


# Enable vertical color bar
rk3568_t:/ # echo 2 > /sys/kernel/debug/rk628/2-0050/scaler_color_bar

# Disable color bar
rk3568_t:/ # echo 0 > /sys/kernel/debug/rk628/2-0050/scaler_color_bar
```

<!-- source: CN V2.7 p52; unit 309 -->

スケールャーのカラーバーが正しく表示したら、ホストの出力、RK628の入力およびRK628プロセス構成を調査して下さい。さもなければRK628の出力を最初に点検して下さい、それからコントローラー、PHYおよびパネルのパスをテストするために各インターフェイスcolorbarを下で使用して下さい。これらのモジュールのカラーバーが機能するがスケーラ色のそれでも表示しないと、RK628の入力を調査し続けます。

<!-- source: CN V2.7 p52; unit 310 -->

次のコマンドは、出力コントローラー、その PHY、およびパネル パスをテストします。

<!-- source: CN V2.7 p52; unit 311 -->

1 円 HDMITX のカラーバー

<!-- source: CN V2.7 p53; unit 312 -->

```text
# Enable normal color bar
rk3568_t:/ # echo 1 > /sys/kernel/debug/rk628/2-0050/hdmitx_color_bar


# Enable special color bar
rk3568_t:/ # echo 2 > /sys/kernel/debug/rk628/2-0050/hdmitx_color_bar

# Enable black color bar
rk3568_t:/ # echo 3 > /sys/kernel/debug/rk628/2-0050/hdmitx_color_bar

# Disable color bar
rk3568_t:/ # echo 0 > /sys/kernel/debug/rk628/2-0050/hdmitx_color_bar
```

<!-- source: CN V2.7 p53; unit 313 -->

. . DSIカラーバー

<!-- source: CN V2.7 p53; unit 314 -->

```text
# Enable dsi color bar
rk3568_t:/ # echo 1 > /sys/kernel/debug/rk628/2-0050/dsi_color_bar


# Disable dsi color bar
rk3568_t:/ # echo 0 > /sys/kernel/debug/rk628/2-0050/dsi_color_bar
```

<!-- source: CN V2.7 p53; unit 315 -->

3\. . GVIカラーバー

<!-- source: CN V2.7 p53; unit 316 -->

```text
# Enable color bar
rk3568_t:/ # echo 1 > /sys/kernel/debug/rk628/2-0050/gvi_color_bar


# Disable color bar
rk3568_t:/ # echo 0 > /sys/kernel/debug/rk628/2-0050/gvi_color_bar
```

<!-- source: CN V2.7 p53; unit 317 -->

#### デバッグの 5.6.3 RGB (RK628F/H だけ) {#563-rgb-in-debugging-rk628fh-only}

<!-- source: CN V2.7 p53; unit 318 -->

RK628F/H では、次のコマンドは RGB IN で実際に受けた解像度を報告し、RGB RX が正しく動作しているかどうかを判断するのに役立ちます。

<!-- source: CN V2.7 p53; unit 319 -->

```text
rk3568_t:/ # cat /sys/kernel/debug/rk628/2-0050/rgb_resolution
1080x1920 pclk:131967000
```

<!-- source: CN V2.7 p53; unit 320 -->

### 5.7 一般的な表示の問題 {#57-common-display-problems}

<!-- source: CN V2.7 p53; unit 321 -->

#### 5.7.1 regmap ノードがない {#571-no-regmap-node}

<!-- source: CN V2.7 p53; unit 322 -->

成功するプローブを防ぐため、次のようなログで RK628 エラーをチェックしてください。

<!-- source: CN V2.7 p53; unit 323 -->

```text
rk3568_t:/ # dmesg | grep rk628
[  0.294331] rk628 2-0050: the driver version is 0.1.0 of RK628-F/B/G

[  0.294426] rk628 2-0050: failed to request enable GPIO: -16
```

<!-- source: CN V2.7 p54; unit 324 -->

#### 5.7.2 I2C通信エラー {#572-i2c-communication-error}

<!-- source: CN V2.7 p54; unit 325 -->

これらのログは、RK628 I2C エラーがモジュールの登録を防止していることを示しています。 RK628 のパワーアップシーケンス、24 MHz リファレンスクロック(一般的な要件を参照)、および関連するピン IOMUX を確認してください。

<!-- source: CN V2.7 p54; unit 326 -->

```text
[  0.960609] rk628 1-0050: failed to access register: -6
```

<!-- source: CN V2.7 p54; unit 327 -->

#### 5.7.3 DSI/GVI にコンテンツはあるが表示が破損している {#573-dsigvi-has-content-but-corrupted-display}

<!-- source: CN V2.7 p54; unit 328 -->

DTS src-timing のブランキング極性を変更してみてください。これは DSI と GVI の両方に当てはまります。

<!-- source: CN V2.7 p54; unit 329 -->

たとえば:

<!-- source: CN V2.7 p54; unit 330 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
@@ -347,8 +347,8 @@ src-timing {

                       vfront-porch = <15>;
                       hsync-len = <2>;
                       vsync-len = <2>;
-                      hsync-active = <0>;
-                      vsync-active = <0>;
+                      hsync-active = <1>;
+                      vsync-active = <1>;
                       de-active = <0>;
                       pixelclk-active = <0>;
```

<!-- source: CN V2.7 p54; unit 331 -->

#### 5.7.4 クロック周波数を上げた後、DSI が表示されない {#574-no-dsi-display-after-increasing-clock-frequency}

<!-- source: CN V2.7 p54; unit 332 -->

リフレッシュ レートを上げるには、通常、クロック周波数を上げる必要があります。次に例を示します。

<!-- source: CN V2.7 p54; unit 333 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
@@ -338,7 +338,7 @@ rk628-panel {


           display-timings {
                 src-timing {
-                      clock-frequency = <132000000>;
+                      clock-frequency = <148500000>;
                       hactive = <1080>;
                       vactive = <1920>;
                       hback-porch = <30>;
@@ -354,7 +354,7 @@ src-timing {
                 };

                 dst-timing {

-                      clock-frequency = <132000000>;
+                      clock-frequency = <148500000>;
                       hactive = <1080>;
                       vactive = <1920>;
                       hback-porch = <30>;
```

<!-- source: CN V2.7 p55; unit 334 -->

CLK が高くなると、ちらつきや画像が表示されなくなる場合があります。この問題が発生した場合は、次のようにレーン レートを調整してみてください。

<!-- source: CN V2.7 p55; unit 335 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-rgb2dsi-ddr4-v10.dts
@@ -57,6 +57,7 @@ &i2c2_rk628 {


           rk628-rgb-in;
           rk628-dsi-out {
+                rockchip,lane-mbps = <1000>;
                 //rockchip,dual-channel;
                 dsi,eotp;
                 dsi,video-mode;
```

<!-- source: CN V2.7 p55; unit 336 -->

#### 5.7.5 表示オフセット {#575-display-offset}

<!-- source: CN V2.7 p55; unit 337 -->

たとえば、HDMI 入力がダウンストリームでオフセット画像を生成する場合、DTS のオフセット方向 (src-timing/dst-timing の hfront-porch/hback-porch/hsync-len および vfront-porch/vback-porch/vsync-len) に従ってパネル ブランキングを調整します。出力クロック周波数が HDMI 入力と等しいことを確認します (たとえば、両側で 148500000)。

<!-- source: CN V2.7 p55; unit 338 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb-rk628-hdmi2dsi-ddr4-v10.dts
@@ -314,7 +314,7 @@ src-timing {

                 hfront-porch = <60>;
                 vback-porch = <10>;
                 vfront-porch = <10>;
-                hsync-len = <20>;
+                hsync-len = <40>;
                 vsync-len = <10>;
                 hsync-active = <1>;
                 vsync-active = <1>;
```

<!-- source: CN V2.7 p55; unit 339 -->

#### 5.7.6 RK628 GPIOsの作動 {#576-operating-rk628-gpios}

<!-- source: CN V2.7 p55; unit 340 -->

rk628_pinctrl.h や rk628_gpio.h など、必要な場所で GPIO インターフェイスを呼び出します。 インターフェイスは IOMUX、方向およびレベルをカバーします。 次のセットは、I2S_D2_M0をGPIOモードに設定し、それを高機能に駆動します。

<!-- source: CN V2.7 p55; unit 341 -->

```text
#include "rk628_pinctrl.h"
#include "rk628_gpio.h"


rk628_misc_gpio_direction_output(rk628, GPIO0_A6, 1);
```

<!-- source: CN V2.7 p55; unit 342 -->

元の関数を復元するには、次を呼び出します。

<!-- source: CN V2.7 p55; unit 343 -->

```text
rk628_misc_pinctrl_set_mux(rk628, GPIO0_A6, I2SM0D2);
```

<!-- source: CN V2.7 p56; unit 344 -->

## 6. .. メディア {#6-media}

<!-- source: CN V2.7 p56; unit 345 -->

### 6.1 ドライバーの概要 {#61-driver-overview}

<!-- source: CN V2.7 p56; unit 346 -->

![元の技術的な図 — EN V2.3、p46](/docs/rockchip-rk628-porting/assets/en-p46-X330.webp)

*元の技術図: EN V2.3、p46.*

<!-- source: CN V2.7 p56; unit 347 -->

媒体は RK628 HDMI IN のパスのためのドライバーコードです。 それは上の機能を実行するためにカメラのような装置として RK628 を使用します。

<!-- source: CN V2.7 p56; unit 348 -->

#### 6.1.1 RK628F/H の改善 RK628D {#611-rk628fh-improvements-over-rk628d}

<!-- source: CN V2.7 p56; unit 349 -->

主にHDMI2CSI、HDMI2DSIまたはHDMI2BT1120をホストSoCに接続します。この領域の主なRK628D、主要なRK628F / Hの改善と比較します。

<!-- source: CN V2.7 p56; unit 350 -->

```text
主要改进点
```

<!-- source: CN V2.7 p56; unit 351 -->

モジュール

<!-- source: CN V2.7 p56; unit 352 -->

HDMI2.0 および RGB 4K60 の入力を支えて下さい。

<!-- source: CN V2.7 p56; unit 353 -->

HDMIRX は追加の周波数ポイントをサポートします。

<!-- source: CN V2.7 p56; unit 354 -->

DVI モードをサポートし、より高速で安定したロックを実現します。

<!-- source: CN V2.7 p56; unit 355 -->

```text
解决了不同图像格式输入，格式转换下采样引入的色偏问题
增加一路  MIPI-CSI，双 MIPI-CSI 支持 4K60 输出
```

<!-- source: CN V2.7 p56; unit 356 -->

MIPI-CSI

<!-- source: CN V2.7 p56; unit 357 -->

CSC は、より柔軟な画像の色空間変換のためのマトリックスを追加します。

<!-- source: CN V2.7 p56; unit 358 -->

#### 6.1.2 ドライバーのディレクトリ構造 {#612-driver-directory-structure}

<!-- source: CN V2.7 p56; unit 359 -->

RK628 のメディア ドライバー コードはカーネル バージョンと異なる。 kernel-5.10 の前に、rk628_for-all パッチ パッケージを使用します。カーネル-5.10 では、kernel_5.10_rk628_media_patch を使用します。

<!-- source: CN V2.7 p56; unit 360 -->

kernel-5.10 より前のカーネルの場合、ディレクトリ構造は次のとおりです。

<!-- source: CN V2.7 p56; unit 361 -->

```text
drivers/media/i2c/rk628
├── Makefile

├── rk628_bt1120_v4l2.c
├── rk628.c
├── rk628_combrxphy.c
├── rk628_combrxphy.h
├── rk628_combtxphy.c
├── rk628_combtxphy.h
├── rk628_cru.c
├── rk628_cru.h
├── rk628_csi.c
├── rk628_csi.h
├── rk628_csi_v4l2.c
├── rk628_dsi.c

├── rk628_dsi.h
├── rk628_gpio.h
├── rk628_grf.h
├── rk628.h
├── rk628_hdmirx.c
├── rk628_hdmirx.h
├── rk628_mipi_dphy.c
├── rk628_mipi_dphy.h
├── rk628_pinctrl.c
├── rk628_pinctrl.h
├── rk628_post_process.c
├── rk628_post_process.h

└── rk628_v4l2_controls.h
```

<!-- source: CN V2.7 p57; unit 362 -->

<!-- source: CN V2.7 p57; unit 363 -->

kernel-5.10 の場合、ドライバー ディレクトリは次のとおりです。

<!-- source: CN V2.7 p57; unit 364 -->

```text
drivers/media/i2c/rk628
├── Makefile

├── rk628_bt1120_v4l2.c
├── rk628.c
├── rk628_combrxphy.c
├── rk628_combrxphy.h
├── rk628_combtxphy.c
├── rk628_combtxphy.h
├── rk628_cru.c
├── rk628_cru.h
├── rk628_csi.c
├── rk628_csi.h
├── rk628_csi_v4l2.c
├── rk628_dsi.c
├── rk628_dsi.h

├── rk628.h
├── rk628_hdmirx.c
├── rk628_hdmirx.h
├── rk628_mipi_dphy.c
├── rk628_mipi_dphy.h
├── rk628_post_process.c
└── rk628_post_process.h
```

<!-- source: CN V2.7 p57; unit 365 -->

主なドライバー ファイルとその使用目的は次のとおりです。

<!-- source: CN V2.7 p57; unit 366 -->

rk628_csi.c:カメラ用HDMI2CSIHal1およびサードパーティSoCs。

<!-- source: CN V2.7 p57; unit 367 -->

rk628_csi_v4l2.c:HDMI2CSI/HDMI2DSIは、CameraHal3やTV入力などのV4L2ベースのプラットフォーム用です。

<!-- source: CN V2.7 p57; unit 368 -->

rk628_bt1120_v4l2.c:カメラHal3などのV4L2ベースのプラットフォーム用のHDMI2BT1120。

<!-- source: CN V2.7 p58; unit 369 -->

#### 6.1.3 ドライバーの移植 {#613-driver-porting}

<!-- source: CN V2.7 p58; unit 370 -->

「ドライバーの移植」→「HDMI IN パス (drivers/media/i2c/rk628)」を参照してください。

<!-- source: CN V2.7 p58; unit 371 -->

### 6.2 HDMI IN ビデオフレームワーク {#62-hdmi-in-video-framework}

<!-- source: CN V2.7 p58; unit 372 -->

HDMI INビデオ実装モデルRK628は、MIPI SoCカメラデバイスとして。 カメラまたはテレビフレームワークは、APKで表示するためのビデオを受け取ります。 HDMI入力用ホットプラグと自動解像度の適応がHDMI入力ユースケースに追加されます。

<!-- source: CN V2.7 p58; unit 373 -->

Android9/10/11 は cameraHAL3 を利用しています。SDK では RKDocs/common/camera/hdmi-in の Rockchip_Developer_Guide_HDMI_IN_Based_On_CameraHal3_CN.pdf を参照してください。

<!-- source: CN V2.7 p58; unit 374 -->

Android12/13 は cameraHAL3/TVinput を使用します。SDK の RKDocs/common/camera/hdmi-in の下の次の文書を参照してください。

<!-- source: CN V2.7 p58; unit 375 -->

Rockchip_Developer_Guide_Android12+_HDMI_IN_Bridge_CN

<!-- source: CN V2.7 p58; unit 376 -->

#### 6.2.1 HDMI IN APK ワークフロー {#621-hdmi-in-apk-workflow}

<!-- source: CN V2.7 p58; unit 377 -->

一般的な APK ワークフローを以下に示します。

<!-- source: CN V2.7 p59; unit 378 -->

![元の技術的な図 — EN V2.3、p49](/docs/rockchip-rk628-porting/assets/en-p49-X343.webp)

*元の技術図: EN V2.3、p49.*

<!-- source: CN V2.7 p59; unit 379 -->

カーネル-4.19 またはカーネル-4.4 (Android 9/10/11) の場合、rkCamera2 は直接プレビューを開くことができます。

<!-- source: CN V2.7 p59; unit 380 -->

カーネル-5.10 (Android 12/13) では、カメラとテレビのフレームワークを区別します。 参照:

<!-- source: CN V2.7 p59; unit 381 -->

Rockchip_Developer_Guide_Android12+_HDMI_IN_Bridge_CN

<!-- source: CN V2.7 p60; unit 382 -->

#### 6.2.2 RK628のドライバーの建築 {#622-rk628-driver-architecture}

<!-- source: CN V2.7 p60; unit 383 -->

初期化、ホットプラグ割り込み処理、解像度変更割り込み処理の 3 つのドライバー領域には特に注意が必要です。参考フローチャートは次のとおりです。

<!-- source: CN V2.7 p60; unit 384 -->

![元の技術的な図 — EN V2.3、p51](/docs/rockchip-rk628-porting/assets/en-p51-X351.webp)

*元の技術図: EN V2.3、p51.*

<!-- source: CN V2.7 p60; unit 385 -->

![元の技術的な図 — EN V2.3、p50](/docs/rockchip-rk628-porting/assets/en-p50-X348.webp)

*元の技術図: EN V2.3、p50.*

<!-- source: CN V2.7 p61; unit 386 -->

![元の技術的な図 — EN V2.3、p52](/docs/rockchip-rk628-porting/assets/en-p52-X354.webp)

*元の技術図: EN V2.3、p52.*

<!-- source: CN V2.7 p61; unit 387 -->

### 6.3 DTS 構成 {#63-dts-configuration}

<!-- source: CN V2.7 p61; unit 388 -->

#### 6.3.1 RK628ノード構成 {#631-rk628-node-configuration}

<!-- source: CN V2.7 p61; unit 389 -->

```text
&i2c5 {
   status = "okay";


   rk628_csi: rk628_csi@50 {
      reg = <0x50>;
      compatible = "rockchip,rk628-csi-v4l2";
      status = "okay";
      power-domains = <&power RK3588_PD_VI>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_pin>;
      interrupt-parent = <&gpio2>;
      interrupts = <RK_PC4 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio1 RK_PA0 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PC6 GPIO_ACTIVE_HIGH>;
      plugin-det-gpios = <&gpio1 RK_PA1 GPIO_ACTIVE_LOW>;

      continues-clk = <1>;

      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "HDMI-MIPI";
      rockchip,camera-module-lens-name = "RK628-CSI";

      multi-dev-info {
         dev-idx-l = <0>;
         dev-idx-r = <1>;
         combine-idx = <0>;
         pixel-offset = <0>;

         dev-num = <2>;
      };

      port {
         hdmiin_out0: endpoint {
           remote-endpoint = <&hdmi_mipi0_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};
```

<!-- source: CN V2.7 p62; unit 390 -->

<!-- source: CN V2.7 p62; unit 391 -->

reg: I2Cアドレス。典型的なRK628 7ビットアドレスは0x50です。複数のRK628装置によって、GPIOはアドレスを変更できます; SoC–RK628 I2C通信を参照してください。

<!-- source: CN V2.7 p62; unit 392 -->

互換性のある:

<!-- source: CN V2.7 p62; unit 393 -->

互換性 = "rockchip,rk628-csi" は rk628_csi.c を選択します。互換性 = "rockchip,rk628-csi-v4l2" は rk628_csi_v4l2.c を選択します。互換性 = "rockchip,rk628-bt1120-v4l2" は rk628_bt1120_v4l2.c を選択します。

<!-- source: CN V2.7 p62; unit 394 -->

割込み親子/インタールプト:GPIOピンはRK628割込みに接続します。

<!-- source: CN V2.7 p62; unit 395 -->

enable-gpios: RK628 パワーコントロール GPIO; パワーが常にオンになら省略。

<!-- source: CN V2.7 p62; unit 396 -->

リセット-gpios: RK628リセット制御GPIO.

<!-- source: CN V2.7 p62; unit 397 -->

hpd-output-inverted: HPD 出力を反転します。ハードウェア回路が HPD レベルを反転する場合、これを有効にします。

<!-- source: CN V2.7 p62; unit 398 -->

![元の技術的な図 — EN V2.3、p54](/docs/rockchip-rk628-porting/assets/en-p54-X361.webp)

*元の技術図: EN V2.3、p54.*

<!-- source: CN V2.7 p63; unit 399 -->

plugin-det-gpios: HDMI 挿入検出 GPIO。回路がレベルを反転するかどうかを確認し、アクティブ レベルを正しく設定します。

<!-- source: CN V2.7 p63; unit 400 -->

![元の技術的な図 — EN V2.3、p54](/docs/rockchip-rk628-porting/assets/en-p54-X362.webp)

*元の技術図: EN V2.3、p54.*

<!-- source: CN V2.7 p63; unit 401 -->

power-gpios: Rockchip ホスト MIPI RX 電源ドメインを制御する GPIO。常に電源が入っている場合は省略します。

<!-- source: CN V2.7 p63; unit 402 -->

hdcp-enable: HDCP を有効にします。

<!-- source: CN V2.7 p63; unit 403 -->

continue-clk: 連続または非連続の MIPI CSI 出力クロックを選択します。

<!-- source: CN V2.7 p63; unit 404 -->

マルチ・デ・インフォ: デュアル・MIPI 4K60 (RK628F/Hのみ) で必要です。 ソースは、RK3588/RK3562/RK3576 とカーネルバージョン 5.10 以降をリストします。

<!-- source: CN V2.7 p63; unit 405 -->

#### 6.3.2 画像受信経路 {#632-image-reception-paths}

<!-- source: CN V2.7 p63; unit 406 -->

カメラセンサーと同じように、V4L2ドライバとカメラのようなコンバータとしてRK628を開発します。 MIPI SoCセンサー用のデータパスを設定します。 3つの一般的な組み合わせは次のとおりです。

<!-- source: CN V2.7 p63; unit 407 -->

RK628 → HDMI2CSI → SoC

<!-- source: CN V2.7 p63; unit 408 -->

RK628 → HDMI2DSI → SoC

<!-- source: CN V2.7 p63; unit 409 -->

RK628 → HDMI2BT1120 → SoC

<!-- source: CN V2.7 p63; unit 410 -->

#### 6.3.3 HDMI2CSIパス {#633-hdmi2csi-path}

<!-- source: CN V2.7 p63; unit 411 -->

##### 6.3.3.1 RK628D {#6331-rk628d}

<!-- source: CN V2.7 p63; unit 412 -->

RK3288 + CSI_V4L2 例: rk628 + isp1パス構成。

<!-- source: CN V2.7 p63; unit 413 -->

```text
&rk628_csi {
   status = "okay";
   /*

   * If the hpd output level is inverted on the circuit,
   * the following configuration needs to be enabled.
   */
   /* hpd-output-inverted; */
   plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
   power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
   rockchip,camera-module-index = <0>;
   rockchip,camera-module-facing = "back";
   rockchip,camera-module-name = "RK628-CSI";

   rockchip,camera-module-lens-name = "NC";

   port {
      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&mipi_phy_rx0 {
   status = "okay";


   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&hdmiin_out0>;

            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         dphy_rx_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&isp_mipi_in>;

         };
      };
   };
};

&rkisp1 {
   status = "okay";
   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp_mipi_in: endpoint@0 {
         reg = <0>;

         remote-endpoint = <&dphy_rx_out>;
      };
   };
};

&isp_mmu {

   status = "okay";
};
```

<!-- source: CN V2.7 p64; unit 414 -->

<!-- source: CN V2.7 p65; unit 415 -->

<!-- source: CN V2.7 p65; unit 416 -->

RK3568 + CSI_V4L2 例: rk628 + isp2 パス構成:

<!-- source: CN V2.7 p65; unit 417 -->

```text
&i2c2 {
   status = "okay";

   pinctrl-names = "default";
   pinctrl-0 = <&i2c2m1_xfer>;

   rk628_csi: rk628_csi@32 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;
      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;
      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;

      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
           remote-endpoint = <&mipi_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};


&csi2_dphy_hw {
   status = "okay";
};

&csi2_dphy0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;

         #size-cells = <0>;

         mipi_in: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&rk628_out>;
           data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;

         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&isp0_in>;
         };
      };
   };
};

&rkisp {

   status = "okay";
};

&rkisp_mmu {
   status = "okay";
};

&rkisp_vir0 {
   status = "okay";

   port {
      #address-cells = <1>;
      #size-cells = <0>;


      isp0_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&csidphy0_out>;
      };
   };
};
```

<!-- source: CN V2.7 p66; unit 418 -->

<!-- source: CN V2.7 p66; unit 419 -->

RK3568 rk628 + vicapパス構成:

<!-- source: CN V2.7 p66; unit 420 -->

```text
&i2c2 {
   status = "okay";
   pinctrl-names = "default";

   pinctrl-0 = <&i2c2m1_xfer>;

   rk628_csi: rk628_csi@32 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      //clocks = <&ext_cam_clk>;
      //clock-names = "xvclk";

      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;

      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;
      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";

      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
            remote-endpoint = <&mipi_in>;
            data-lanes = <1 2 3 4>;
         };
      };
   };
};

&csi2_dphy_hw {

   status = "okay";
};

&csi2_dphy0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         mipi_in: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&rk628_out>;
            data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;


         csidphy0_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&mipi_csi2_input>;
            data-lanes = <1 2 3 4>;
         };
      };
   };
};

&mipi_csi2 {
   status = "okay";

   ports {

      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;

         #size-cells = <0>;

         mipi_csi2_input: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&csidphy0_out>;
           data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;

         #size-cells = <0>;

         mipi_csi2_output: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&cif_mipi_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};

&rkcif {
   status = "okay";

};

&rkcif_mipi_lvds {
   status = "okay";

   port {
      cif_mipi_in: endpoint {
         remote-endpoint = <&mipi_csi2_output>;
         data-lanes = <1 2 3 4>;
      };
   };
};


&rkcif_mmu {
   status = "okay";
};
```

<!-- source: CN V2.7 p67; unit 421 -->

<!-- source: CN V2.7 p68; unit 422 -->

<!-- source: CN V2.7 p68; unit 423 -->

##### 6.3.3.2 RK628F/H {#6332-rk628fh}

<!-- source: CN V2.7 p68; unit 424 -->

RK628F/H ホスト SoC DTS 構成は基本的には RK628D と同じです。その例を参照してください。

<!-- source: CN V2.7 p68; unit 425 -->

RK628F/H は、デュアル MIPI をサポートしています。この段落の状態は、RK3588/RK3562 ホストのみがサポートされています。次の RK3588 デュアルMIPI の例では、RK628F/H CSI0/CSI1 を RK3588 CSI0/CSI1 を vicap に接続します。

<!-- source: CN V2.7 p68; unit 426 -->

```text
&csi2_dphy0 {
   status = "okay";
   ports {
      #address-cells = <1>;

      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         hdmi_mipi2_in: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&hdmiin_out1>;
            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&mipi2_csi2_input>;
         };
      };
   };
};


&csi2_dphy0_hw {
   status = "okay";
};

&csi2_dphy1_hw {
   status = "okay";
};

&i2c3 {
   status = "okay";
   clock-frequency = <400000>;


   rk628_csi: rk628_csi@50 {
      reg = <0x50>;
      compatible = "rockchip,rk628-csi-v4l2";
      status = "okay";
      power-domains = <&power RK3588_PD_VI>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_pin>;
      interrupt-parent = <&gpio1>;
      interrupts = <RK_PB2 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio1 RK_PA7 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio1 RK_PB1 GPIO_ACTIVE_HIGH>;
      plugin-det-gpios = <&gpio2 RK_PB6 GPIO_ACTIVE_LOW>;
      continues-clk = <1>;


      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "HDMI-MIPI2";
      rockchip,camera-module-lens-name = "RK628-CSI";


      multi-dev-info {
         dev-idx-l = <2>;
         dev-idx-r = <4>;
         combine-idx = <2>;
         pixel-offset = <0>;
         dev-num = <2>;
      };

      port {
         hdmiin_out1: endpoint {
            remote-endpoint = <&hdmi_mipi2_in>;
            data-lanes = <1 2 3 4>;

         };
      };
   };
};

&mipi_dcphy0 {
   status = "okay";
};

&mipi_dcphy1 {
   status = "okay";
};


&mipi2_csi2 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         mipi2_csi2_input: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&csidphy0_out>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi2_csi2_output: endpoint@0 {
            reg = <0>;

            remote-endpoint = <&cif_mipi_in2>;
         };
      };
   };
};


&rkcif {
   status = "okay";
};

&rkcif_mipi_lvds2 {
   status = "okay";

   port {
      cif_mipi_in2: endpoint {
         remote-endpoint = <&mipi2_csi2_output>;
      };
   };

};

&rkcif_mmu {
   status = "okay";
};
```

<!-- source: CN V2.7 p69; unit 427 -->

<!-- source: CN V2.7 p70; unit 428 -->

<!-- source: CN V2.7 p71; unit 429 -->

<!-- source: CN V2.7 p71; unit 430 -->

#### 6.3.4 HDMI2DSI変換 {#634-hdmi2dsi-conversion}

<!-- source: CN V2.7 p71; unit 431 -->

##### 6.3.4.1 RK628D {#6341-rk628d}

<!-- source: CN V2.7 p71; unit 432 -->

RK628D HDMI-to-MIPI-CSI では、色空間変換やアップ/ダウンサンプリングは、小さな色線の偏差を出すことができます。HDMI-to-MIPI-DSI は代替手段です。ホストは RGB888 を直接受け取り、アプリケーションは rgb2yuv で変換します。注記:

<!-- source: CN V2.7 p71; unit 433 -->

最大解像度：1080P60。

<!-- source: CN V2.7 p71; unit 434 -->

MIPI DSIの受信をサポートするAPリスト:RK1109、RK1126、RK3566、RK3568、RK3588、RK3562、RK3576(保持されたソース)。

<!-- source: CN V2.7 p71; unit 435 -->

RK3288、RK3326、RK3368、RK3399などの以前のAPは、MIPI DSIの受信をサポートしていません。

<!-- source: CN V2.7 p71; unit 436 -->

CSI と DSI は互換性のあるコードを共有し、DTS 互換性によって区別されます。

<!-- source: CN V2.7 p71; unit 437 -->

CSI: 互換性 = "rockchip,rk628-csi-v4l2";

<!-- source: CN V2.7 p71; unit 438 -->

DSI: 互換性 = "rockchip,rk628-dsi-v4l2";

<!-- source: CN V2.7 p71; unit 439 -->

RK3568の例:

<!-- source: CN V2.7 p71; unit 440 -->

```text
&i2c2 {
   status = "okay";
   pinctrl-names = "default";

   pinctrl-0 = <&i2c2m1_xfer>;

   rk628_csi: rk628_csi@32 {
      compatible = "rockchip,rk628-dsi-v4l2";
      reg = <0x50>;

      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;
      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;

      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
            remote-endpoint = <&hdmi2mipi_in>;
            data-lanes = <1 2 3 4>;
         };
      };
   };

};

&mipi_csi2 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         mipi_csi2_input: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&csidphy_out>;
            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;


         mipi_csi2_output: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&cif_mipi_in>;
            data-lanes = <1 2 3 4>;
         };
      };
   };
};

&rkcif {
   status = "okay";
};


&rkcif_mipi_lvds {
   status = "okay";
   port {
      cif_mipi_in: endpoint {

         remote-endpoint = <&mipi_csi2_output>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&rkcif_mmu {
   status = "okay";
};

&csi2_dphy_hw {
   status = "okay";

};

&csi2_dphy0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         hdmi2mipi_in: endpoint@0 {
           reg = <1>;
           remote-endpoint = <&rk628_out>;
           data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy_out: endpoint@0 {

           reg = <0>;
           remote-endpoint = <&mipi_csi2_input>;
         };
      };
   };
};
```

<!-- source: CN V2.7 p72; unit 441 -->

<!-- source: CN V2.7 p73; unit 442 -->

<!-- source: CN V2.7 p73; unit 443 -->

CIF は、古いコードを持つ RK3568 ホストに対して、RGB888 を受け取るために次のコミットが必要です。

<!-- source: CN V2.7 p73; unit 444 -->

RK3588カーネル-5.10 ドライバーは、デフォルトで RGB888 をサポートしました。

<!-- source: CN V2.7 p73; unit 445 -->

```text
From e925e385a41a857e8e50020b5df9a2d41b166d83 Mon Sep 17 00:00:00 2001
From: Zefa Chen <zefa.chen@rock-chips.com>
Date: Thu, 02 Sep 2021 15:07:13 +0800

Subject: [PATCH] media: rockchip: cif fix errors in rgb24 data format
Signed-off-by: Zefa Chen <zefa.chen@rock-chips.com>
Change-Id: I0766997860f06dc25e604c2ea8425049a987fdc5

---

diff --git a/drivers/media/platform/rockchip/cif/capture.c b/drivers/media/platform/rockchip/cif/capture.c
index 6c0aa7d..36bd2c9 100644
--- a/drivers/media/platform/rockchip/cif/capture.c
+++ b/drivers/media/platform/rockchip/cif/capture.c
@@ -1785,13 +1785,11 @@
     * needs aligned with :ALIGN(bits_per_pixel * width * 2, 8), to optimize
reading and
     * writing of ddr, aliged with 256
     */

-   if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact) {
+   if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact &&
+      fmt->csi_fmt_val != CSI_WRDDR_TYPE_RGB888) {
       channel->virtual_width = ALIGN(channel->width * fmt->raw_bpp / 8, 256);
    } else {
-      if (fmt->fmt_type == CIF_FMT_TYPE_RAW && fmt->csi_fmt_val !=
CSI_WRDDR_TYPE_RAW8)
-         channel->virtual_width = ALIGN(channel->width * 2, 8);
-      else
-         channel->virtual_width = ALIGN(channel->width * fmt->bpp[0] / 8, 8);
+      channel->virtual_width = ALIGN(channel->width * fmt->bpp[0] / 8, 8);
    }


    if (channel->fmt_val == CSI_WRDDR_TYPE_RGB888)
@@ -3240,7 +3238,8 @@

       if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact &&
          (dev->active_sensor->mbus.type == V4L2_MBUS_CSI2 ||
-         dev->active_sensor->mbus.type == V4L2_MBUS_CCP2)) {
+         dev->active_sensor->mbus.type == V4L2_MBUS_CCP2) &&
+         fmt->csi_fmt_val != CSI_WRDDR_TYPE_RGB888) {
          bpl = ALIGN(width * fmt->raw_bpp / 8, 256);
       } else {
          bpp = rkcif_align_bits_per_pixel(stream, fmt, i);
@@ -4659,13 +4658,11 @@

     * needs aligned with :ALIGN(bits_per_pixel * width * 2, 8), to optimize
reading and
     * writing of ddr, aliged with 256
     */
-   if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact) {
+   if (fmt->fmt_type == CIF_FMT_TYPE_RAW && stream->is_compact &&
+      fmt->csi_fmt_val != CSI_WRDDR_TYPE_RGB888) {
       *crop_vwidth = ALIGN(raw_width * fmt->raw_bpp / 8, 256);
    } else {
-      if (fmt->fmt_type == CIF_FMT_TYPE_RAW)
-         *crop_vwidth = ALIGN(raw_width * 2, 8);
-      else
-         *crop_vwidth = ALIGN(raw_width * fmt->bpp[0] / 8, 8);

+      *crop_vwidth = ALIGN(raw_width * fmt->bpp[0] / 8, 8);
    }
if (channel->fmt_val == CSI_WRDDR_TYPE_RGB888)
```

<!-- source: CN V2.7 p74; unit 446 -->

<!-- source: CN V2.7 p75; unit 447 -->

<!-- source: CN V2.7 p75; unit 448 -->

rk628-dsi はデフォルトでコマンド モードを出力します。 CIF 受信もコマンド モードを使用する必要があります。次のように変更します。

<!-- source: CN V2.7 p75; unit 449 -->

```text
diff --git a/drivers/media/platform/rockchip/cif/capture.c b/drivers/media/platform/rockchip/cif/capture.c

index 36bd2c99c707..fc4181daed2c 100644
--- a/drivers/media/platform/rockchip/cif/capture.c
+++ b/drivers/media/platform/rockchip/cif/capture.c
@@ -1753,7 +1753,7 @@ static int rkcif_csi_channel_init(struct rkcif_stream
*stream,

      channel->fmt_val = stream->cif_fmt_out->csi_fmt_val;

-     channel->cmd_mode_en = 0; /* default use DSI Video Mode */
+     channel->cmd_mode_en = 1; /* default use DSI Video Mode */

      if (stream->crop_enable) {
           channel->crop_en = 1;
```

<!-- source: CN V2.7 p75; unit 450 -->

カメラフレームワークへの接続

<!-- source: CN V2.7 p75; unit 451 -->

RK356X ホストは、直接 RGB を送信できないカメラフレームワークのみを使用できます。 rgb2yuv ライブラリを追加します。

<!-- source: CN V2.7 p75; unit 452 -->

次のrgb2yuvライブラリをCameraHalに追加します。 Android 11-R9 SDKコードの場合、rk356x_HAL3_support_rgb2yuv_patch.rarを直接適用します。

<!-- source: CN V2.7 p75; unit 453 -->

R10 または R11 の場合は、まず hardware/rockchip/camera の下に次の変更を加えてから、上記のパッチを適用します。

<!-- source: CN V2.7 p75; unit 454 -->

```text
diff --git a/psl/rkisp2/RKISP2GraphConfig.cpp b/psl/rkisp2/RKISP2GraphConfig.cpp
index 2a5fa5a..3d2409c 100755
--- a/psl/rkisp2/RKISP2GraphConfig.cpp

+++ b/psl/rkisp2/RKISP2GraphConfig.cpp
@@ -76,6 +76,7 @@ const string MEDIACTL_POSTVIEWNAME = "postview";

 const string MEDIACTL_STATNAME = "rkisp1-statistics";
 const string MEDIACTL_VIDEONAME_CIF = "stream_cif_dvp_id0";
+const string MEDIACTL_VIDEONAME_CIF_MIPI_ID0 = "stream_cif_mipi_id0";

 RKISP2GraphConfig::RKISP2GraphConfig() :
      mManager(nullptr),
@@ -2620,6 +2621,13 @@ status_t RKISP2GraphConfig::getImguMediaCtlConfig(int32_t
cameraId,
            addLinkParams("rkisp-isp-subdev", 2, "rkisp_mainpath", 0, 1,

MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
            addLinkParams("rkisp-isp-subdev", 2, "rkisp_selfpath", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
         }
+     } else if(mipName2.find("mipi") != std::string::npos) {
+        addLinkParams(mipName, mipSrcPad, mipName2, csiSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 1, "stream_cif_mipi_id0", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 2, "stream_cif_mipi_id1", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 3, "stream_cif_mipi_id2", 0, 1,

MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 4, "stream_cif_mipi_id3", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        mSensorLinkedToCIF = true;
      } else {
         addLinkParams(mipName, mipSrcPad, csiName, csiSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
         addLinkParams(csiName, csiSrcPad, IspName, ispSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
@@ -2628,6 +2636,12 @@ status_t RKISP2GraphConfig::getImguMediaCtlConfig(int32_t
cameraId,
         addLinkParams(csiName, 5, "rkisp_rawwr3", 0, 1,

MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
      }
   }
+  if(mSensorLinkedToCIF){
+     addImguVideoNode(IMGU_NODE_VIDEO, MEDIACTL_VIDEONAME_CIF_MIPI_ID0,
mediaCtlConfig);
+     addFormatParams(MEDIACTL_VIDEONAME_CIF_MIPI_ID0, mCurSensorFormat.width,
mCurSensorFormat.height,
+           0, V4L2_PIX_FMT_NV12, 0, 0, mediaCtlConfig);
+     return OK;
+  }
   // isp input pad format and selection config
   addFormatParams(IspName, ispInWidth, ispInHeight, ispSinkPad, ispInFormat,

0, 0, mediaCtlConfig);
   addSelectionParams(IspName, ispInWidth, ispInHeight, 0, 0,
V4L2_SEL_TGT_CROP, ispSinkPad, mediaCtlConfig);
```

<!-- source: CN V2.7 p76; unit 455 -->

<!-- source: CN V2.7 p76; unit 456 -->

このパッチはRK3568+ANDROID11にのみ適用されます。

<!-- source: CN V2.7 p76; unit 457 -->

TV フレームワークへの接続

<!-- source: CN V2.7 p76; unit 458 -->

RK3588 または RK3576 では、HDMI-to-DSI は、rgb2yuv ライブラリなしで直接 RGB888 を送信する TV フレームワークを使用できます。 以下の APK の適応を参照してください。

<!-- source: CN V2.7 p76; unit 459 -->

##### 6.3.4.2 RK628F/H {#6342-rk628fh}

<!-- source: CN V2.7 p76; unit 460 -->

RK628F/Hは、異なる入力フォーマットで変換/ダウンサンプリングによって導入されたRK628D色の偏差を解決します。

<!-- source: CN V2.7 p76; unit 461 -->

要求するイメージ品質アプリケーションでは、RK628F/H は DSI 上で RGB888 を出力することができます。RK3588 などのホストは、RGB888 を受信し、色変換なしでテレビを介して直接表示することができ、ソースで説明されている画像の品質を保存します。 RK628F/H には 2 つの MIPI DSI インターフェイスがあり、また RK3588 へのデュアルMIPI 接続をサポートしています。

<!-- source: CN V2.7 p76; unit 462 -->

RK3588 + RK628F / HデュアルMIPIの例:

<!-- source: CN V2.7 p76; unit 463 -->

DSI 値に変更する必要があるのは、互換性がある場合のみです。

<!-- source: CN V2.7 p76; unit 464 -->

```text
......
&i2c3 {

   status = "okay";
   clock-frequency = <400000>;
   rk628_csi: rk628_csi@50 {
      reg = <0x50>;

      compatible = "rockchip,rk628-dsi-v4l2";
      status = "okay";
      power-domains = <&power RK3588_PD_VI>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_pin>;
      interrupt-parent = <&gpio1>;
      interrupts = <RK_PB2 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio1 RK_PA7 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio1 RK_PB1 GPIO_ACTIVE_HIGH>;
      plugin-det-gpios = <&gpio2 RK_PB6 GPIO_ACTIVE_LOW>;

      rockchip,camera-module-index = <0>;

      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "HDMI-MIPI2";
      rockchip,camera-module-lens-name = "RK628-CSI";

      multi-dev-info {
         dev-idx-l = <2>;
         dev-idx-r = <4>;
         combine-idx = <2>;
         pixel-offset = <0>;
         dev-num = <2>;
      };

      port {

         hdmiin_out1: endpoint {
           remote-endpoint = <&hdmi_mipi2_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};
......
```

<!-- source: CN V2.7 p77; unit 465 -->

<!-- source: CN V2.7 p77; unit 466 -->

#### 6.3.5 HDMI2BT1120変換 {#635-hdmi2bt1120-conversion}

<!-- source: CN V2.7 p77; unit 467 -->

HDMI2BT1120 パス構成は基本的には RK628D と RK628F/H と同じなので、繰り返しません。

<!-- source: CN V2.7 p77; unit 468 -->

RK3568 + BT1120_V4L2 例:

<!-- source: CN V2.7 p77; unit 469 -->

```text
&i2c4 {
   pinctrl-names = "default";
   pinctrl-0 = <&i2c4m1_xfer>;

   clock-frequency = <400000>;
   status = "okay";

   rk628_bt1120: rk628_bt1120@50 {
      compatible = "rockchip,rk628-bt1120-v4l2";
      reg = <0x50>;
      status = "disabled";
      pinctrl-names = "default";
      pinctrl-0 = <&cif_dvp_clk &cif_dvp_bus16 &cif_dvp_bus8>;
      interrupt-parent = <&gpio2>;
      interrupts = <15 IRQ_TYPE_LEVEL_HIGH>;

      enable-gpios = <&gpio2 RK_PC0 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio2 RK_PB0 GPIO_ACTIVE_LOW>;
      plugin-det-gpios = <&gpio1 RK_PA2 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-BT1120";
      rockchip,camera-module-lens-name = "NC";
      dual-edge = <1>;

      port {
         lt8619c_out: endpoint {
           remote-endpoint = <&cif_para_in>;

           bus-width = <16>;
           pclk-sample = <1>;
         };
      };
   };
};

&rkcif_dvp {
   status = "okay";

   port {
      /* Parallel bus endpoint */
      cif_para_in: endpoint {

         remote-endpoint = <&lt8619c_out>;
      };
   };
};

&rkcif {
   status = "okay";
};

&rkcif_mmu {
   status = "okay";
};
```

<!-- source: CN V2.7 p78; unit 470 -->

<!-- source: CN V2.7 p78; unit 471 -->

### 6.4 HDCP を有効にする {#64-enabling-hdcp}

<!-- source: CN V2.7 p78; unit 472 -->

RK628 HDMIRXはHDCP1.4をサポートしています。 HDCPはデフォルトで無効になっています。必要に応じて有効にします。

<!-- source: CN V2.7 p78; unit 473 -->

1\. RK628 DTSノードでHDCPを有効にします。

<!-- source: CN V2.7 p78; unit 474 -->

```text
           reset-gpios = <&gpio7 RK_PB4 GPIO_ACTIVE_LOW>;
           plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;

           power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
+          hdcp-enable = <1>;
```

<!-- source: CN V2.7 p79; unit 475 -->

2\。 HDCP RX キーをプログラムします。

<!-- source: CN V2.7 p79; unit 476 -->

HDCP キーは HDCP アソシエーションから購入する必要があります。 Rockchip はそれらを供給しません。オリジナルでは、キーはTXと「RK Key」を区別し、「RK Key」が必要であると述べています。このスペルは RX の見出しと矛盾しているため、情報源の問題として保持され、黙って修正されることはありません。

<!-- source: CN V2.7 p79; unit 477 -->

キー ソース ファイルを受信したら、KeyConverter を使用してキーを分割し、.skf プログラミング ファイルに変換します。ツールの指示に従ってください。

<!-- source: CN V2.7 p79; unit 478 -->

RKDevInfoWriteTool を使用して .skf ファイルをプログラムし、キーを暗号化します。ツールの説明を参照してください。

<!-- source: CN V2.7 p79; unit 479 -->

### 6.5 スケーラーの有効化 {#65-enabling-the-scaler}

<!-- source: CN V2.7 p79; unit 480 -->

一部のホストは、RK628 HDMI INが4K入力を受け入れているにもかかわらず、MIPI 4Kを受け取ることができません。 入力解像度に関係なく1080PでCSIを出力するには、このDTS構成を追加します。

<!-- source: CN V2.7 p79; unit 481 -->

```text
           reset-gpios = <&gpio7 RK_PB4 GPIO_ACTIVE_LOW>;
           plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
           power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;

+          scaler-en = <1>;
```

<!-- source: CN V2.7 p79; unit 482 -->

### 6.6 2 レーン CSI {#66-two-lane-csi}

<!-- source: CN V2.7 p79; unit 483 -->

CSI のデフォルトは 4 レーンです。

<!-- source: CN V2.7 p79; unit 484 -->

```text
csi->csi_lanes_in_use = USE_4_LANES;
```

<!-- source: CN V2.7 p79; unit 485 -->

2レーンの場合、csi->csi_lanes_in_useを2にセットします。

<!-- source: CN V2.7 p79; unit 486 -->

### 6.7 連続MIPIと非連続MIPI {#67-continuous-and-non-continuous-mipi}

<!-- source: CN V2.7 p79; unit 487 -->

連続 MIPI モードを有効にするには、DTS を構成します。

<!-- source: CN V2.7 p79; unit 488 -->

```text
continues-clk = <1>;
```

<!-- source: CN V2.7 p79; unit 489 -->

### 6.8 デュアルMIPI構成(RK628F/Hのみ) {#68-dual-mipi-configuration-rk628fh-only}

<!-- source: CN V2.7 p79; unit 490 -->

MIPI DPHY レートは、RK628F/H を 1 つの MIPI インターフェイスに 4K30 に制限します。 RK628F/H は 2 つの MIPI-CSI インターフェイスを備えています。 RK3588/RK3562 などのホストでは、複数の CSI 入力を持つ 4K60 ビデオを左と右側の半分に分割し、それらに 4 レーン MIPI-CSI リンクを転送し、ホスト 4K60 にそれらを組み合わせます。

<!-- source: CN V2.7 p79; unit 491 -->

RK3588などのホストが、追加のレイテンシや負荷なしでVIドライバで画像を直接結合するソースの状態。 これは、ArmSoM測定ではなく、ソースの要求です。

<!-- source: CN V2.7 p80; unit 492 -->

#### 6.8.1 デュアル MIPI 分割モード {#681-dual-mipi-split-mode}

<!-- source: CN V2.7 p80; unit 493 -->

RK628F/Hは内部的にHDMIRXイメージを左右の半分に分割し、1つのCSIインターフェイスを通してそれぞれを送ってもいいです:

<!-- source: CN V2.7 p80; unit 494 -->

![元の技術的な図 — EN V2.3、p72](/docs/rockchip-rk628-porting/assets/en-p72-X413.webp)

*元の技術図: EN V2.3、p72.*

<!-- source: CN V2.7 p80; unit 495 -->

これにより、RK3588などの複数のMIPIインターフェースでホストを受け取り、デュアルMIPIを介して4K60を受信することができます。 機能フローは以下に表示されます。

<!-- source: CN V2.7 p80; unit 496 -->

![元の技術的な図 — EN V2.3、p72](/docs/rockchip-rk628-porting/assets/en-p72-X414.webp)

*元の技術図: EN V2.3、p72.*

<!-- source: CN V2.7 p80; unit 497 -->

#### 6.8.2 デュアル MIPI 構成 {#682-dual-mipi-configuration}

<!-- source: CN V2.7 p80; unit 498 -->

以下は、4K60 HDMI-IN 用の RK3588 と RK628F/H デュアル MIPI を構成します。

<!-- source: CN V2.7 p80; unit 499 -->

Rockchip SoCs でデュアルMIPI デバッグを行うには、SDK の RKDocs/common/camera/HAL3 の Rockchip_RK3588_HDMI_To_CSI_Dual_Mipi_Developer_Guide を参照してください。

<!-- source: CN V2.7 p80; unit 500 -->

##### 6.8.2.1 RK628F/H の設定 {#6821-rk628fh-configuration}

<!-- source: CN V2.7 p80; unit 501 -->

RK628F/H ドライバーは、デュアル MIPI をサポートし、4K60 HDMI-IN 用の 2 つの CSI インターフェイスにデフォルトで動作します。 DTS のマルチ dev-info フィールドは次のとおりです。

<!-- source: CN V2.7 p80; unit 502 -->

dev-idx-l: 左側の画像半分の MIPI インターフェイス インデックス。

<!-- source: CN V2.7 p80; unit 503 -->

dev-idx-r: 画像の右半分の MIPI インターフェイス インデックス。

<!-- source: CN V2.7 p80; unit 504 -->

combine-idx: 画像の両方の半分が結合されるインデックス。このインデックスを DTS パスに使用します。

<!-- source: CN V2.7 p81; unit 505 -->

ピクセルオフセット: ピクセルオフセット、デフォルトは 0。

<!-- source: CN V2.7 p81; unit 506 -->

dev-num: 結合する MIPI デバイスの数。

<!-- source: CN V2.7 p81; unit 507 -->

例:RK628F/H CSI0/1 は、RK3588 CSI0/1 RX に接続しました。

<!-- source: CN V2.7 p81; unit 508 -->

```text
&i2c3 {
   status = "okay";

   clock-frequency = <400000>;

   rk628_csi: rk628_csi@50 {
      reg = <0x50>;
      compatible = "rockchip,rk628-csi-v4l2";
      status = "okay";
      power-domains = <&power RK3588_PD_VI>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_pin>;
      interrupt-parent = <&gpio1>;
      interrupts = <RK_PB2 IRQ_TYPE_LEVEL_HIGH>;
      enable-gpios = <&gpio1 RK_PA7 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio1 RK_PB1 GPIO_ACTIVE_HIGH>;

      plugin-det-gpios = <&gpio2 RK_PB6 GPIO_ACTIVE_LOW>;
      continues-clk = <1>;

      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "HDMI-MIPI2";
      rockchip,camera-module-lens-name = "RK628-CSI";

      multi-dev-info {
         dev-idx-l = <2>;
         dev-idx-r = <4>;
         combine-idx = <2>;

         pixel-offset = <0>;
         dev-num = <2>;
      };

      port {
         hdmiin_out1: endpoint {
           remote-endpoint = <&hdmi_mipi2_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};
```

<!-- source: CN V2.7 p81; unit 509 -->

##### 6.8.2.2 ホスト SoC ドライバーの要件 {#6822-host-soc-driver-requirements}

<!-- source: CN V2.7 p81; unit 510 -->

ソースには、デュアル MIPI をサポートする Rockchip ホストとして RK3588/RK3562/RK3576 がリストされており、カーネル 5.10 世代以降のコードが必要です。ホスト コードは十分に新しいものである必要があります。ソースの推奨に従って Android 12/13 SDK を更新します。カーネルのみを更新する -

<!-- source: CN V2.7 p81; unit 511 -->

デュアルMIPIをサポートするためにSDKの残りが古い場合、RK628ドライバはコンパイル障害を引き起こす可能性があります。 SDKを更新するか、Redmineを通じてRockchipエンジニアに連絡してください。

<!-- source: CN V2.7 p82; unit 512 -->

### 6.9 チップ別の受信能力 {#69-reception-capabilities-by-chip}

<!-- source: CN V2.7 p82; unit 513 -->

最大受信能力は各プラットフォームの ISP/VICAP パフォーマンスによって異なります。表を参照してください。

<!-- source: CN V2.7 p82; unit 514 -->

| SoC プラットフォーム | 受信機コントローラー | サポートされる最大解像度 |
| --- | --- | --- |
| RK3288/RK3326/RK3368 | ISP | 1920x1080P60 |
| RK3399 | ISP | 3840x2160P30 (ISP オーバークロックが必要) |
| RK3566/RK3568 | vicap/isp | 3840x2160P30 (ISP 接続時最大 1080P60) |
| RK3588/RK3562/RK3576 | ヴィキャップ | 3840x2160P60 (デュアル MIPI) |

<!-- source: CN V2.7 p82; unit 515 -->

#### 6.9.1 ISP オーバークロック構成 {#691-isp-overclock-configuration}

<!-- source: CN V2.7 p82; unit 516 -->

RK3399 PLL_NPLLを650Mに構成します:

<!-- source: CN V2.7 p82; unit 517 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3399-vop-clk-set.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399-vop-clk-set.dtsi
@@ -148,7 +148,7 @@

                  <50000000>, <100000000>,
                  <75000000>, <75000000>,
                  <816000000>, <816000000>,
-                 <600000000>, <200000000>,
+                 <650000000>, <200000000>,
                  <800000000>, <150000000>,
                  <75000000>, <37500000>,
                  <300000000>, <100000000>,
```

<!-- source: CN V2.7 p82; unit 518 -->

RK3399の最大のサポートISP周波数を650Mに変更:

<!-- source: CN V2.7 p82; unit 519 -->

```text
--- a/drivers/media/platform/rockchip/isp1/dev.c
+++ b/drivers/media/platform/rockchip/isp1/dev.c
@@ -757,7 +757,7 @@ static const unsigned int rk3368_isp_clk_rate[] = {


 /* isp clock adjustment table (MHz) */
 static const unsigned int rk3399_isp_clk_rate[] = {
-     300, 400, 600
+     300, 400, 650
 };

 static struct isp_irqs_data rk1808_isp_irqs[] = {
```

<!-- source: CN V2.7 p82; unit 520 -->

断続的なRK3288 ISPのエラーについては、より高いISPの周波数も試すことができます。 通常は最高の周波数だけを維持する必要があります。 この変更は診断のみです。

<!-- source: CN V2.7 p83; unit 521 -->

```text
--- a/drivers/media/platform/rockchip/isp1/dev.c
+++ b/drivers/media/platform/rockchip/isp1/dev.c
@@ -849,7 +849,7 @@ static const unsigned int rk1808_isp_clk_rate[] = {


 /* isp clock adjustment table (MHz) */
static const unsigned int rk3288_isp_clk_rate[] = {
-     150, 384, 500, 594
+     594
 };
```

<!-- source: CN V2.7 p83; unit 522 -->

コンバータードライバーで ISP 周波数を構成します。

<!-- source: CN V2.7 p83; unit 523 -->

```text
#define RK628_CSI_PIXEL_RATE_HIGH 600000000
...


static int rk628_csi_set_fmt(struct v4l2_subdev *sd,
           struct v4l2_subdev_pad_config *cfg,
           struct v4l2_subdev_format *format)
{
...
      if ((mode->width == 3840) && (mode->height == 2160)) {
           v4l2_dbg(1, debug, sd,
                 "%s res wxh:%dx%d, link freq:%llu, pixrate:%u\n",
                 __func__, mode->width, mode->height,
                 link_freq_menu_items[1], RK628_CSI_PIXEL_RATE_HIGH);
           __v4l2_ctrl_s_ctrl(csi->link_freq, 1);
           __v4l2_ctrl_s_ctrl_int64(csi->pixel_rate,

                 RK628_CSI_PIXEL_RATE_HIGH);
      }
...
}
```

<!-- source: CN V2.7 p83; unit 524 -->

ISP ドライバーは、設定された周波数に 25% のマージンを追加しているため、ドライバーに適切な RK628_CSI_PIXEL_RATE_HIGH を設定してください。

<!-- source: CN V2.7 p83; unit 525 -->

```text
drivers/media/platform/rockchip/isp1/dev.c

static int __isp_pipeline_s_isp_clk(struct rkisp1_pipeline *p)

{
...
      ctrl = v4l2_ctrl_find(sd->ctrl_handler, V4L2_CID_PIXEL_RATE);
      if (!ctrl) {
           v4l2_warn(sd, "No pixel rate control in subdev\n");
           return -EPIPE;
      }

      /* calculate data rate */
      data_rate = v4l2_ctrl_g_ctrl_int64(ctrl) *
              dev->isp_sdev.in_fmt.bus_width;
      data_rate >>= 3;
      do_div(data_rate, 1000 * 1000);


      /* increase 25% margin */
      data_rate += data_rate >> 2;
...
}
```

<!-- source: CN V2.7 p84; unit 526 -->

<!-- source: CN V2.7 p84; unit 527 -->

#### 6.9.2 CMA メモリを使用するための ISP の設定 {#692-configuring-isp-to-use-cma-memory}

<!-- source: CN V2.7 p84; unit 528 -->

一部のプラットフォームでは、HDMI IN 受信時にシステム負荷が不十分な帯域幅を引き起こす可能性があり、フレームや MIPI エラーが低下します。 エラーログの例:

<!-- source: CN V2.7 p84; unit 529 -->

```text
[ 228.999567] rkisp1: MIPI mis error: 0x00800000
[ 228.999925] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 228.999976] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:

CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000081] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000187] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000294] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
```

<!-- source: CN V2.7 p84; unit 530 -->

DDR周波数を上げます。それでも問題が解決しない場合は、ISP 用に CMA メモリを予約して状況を改善します。

<!-- source: CN V2.7 p84; unit 531 -->

rockchip_defconfigのCMAの128MBを準備して下さい。

<!-- source: CN V2.7 p84; unit 532 -->

```text
CONFIG_CMA=y
CONFIG_CMA_SIZE_MBYTES=128
```

<!-- source: CN V2.7 p84; unit 533 -->

DTS で ISP IOMMU を無効にし、CMA メモリを使用します。

<!-- source: CN V2.7 p84; unit 534 -->

```text
&isp_mmu {
      status = "disabled";

};
```

<!-- source: CN V2.7 p84; unit 535 -->

### 6.10 EDID設定 {#610-edid-configuration}

<!-- source: CN V2.7 p84; unit 536 -->

RK628はEDIDの設定を支えます。 現在のソース ドライバーは、次のような一般的な解像度を広告します。

<!-- source: CN V2.7 p84; unit 537 -->

3840x2160P60、3840x2160P30、1920x1080P60、1920x1080P30、1280x720P60、720x576P50、720x480P60。サポートされている解像度を変更するには、ドライバーで EDID を直接編集します。

<!-- source: CN V2.7 p84; unit 538 -->

```text
static u8 rk628f_edid_init_data[] = {
   0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00,
   0x24, 0xD0, 0x8F, 0x62, 0x01, 0x00, 0x00, 0x00,

   0x2D, 0x21, 0x01, 0x03, 0x80, 0x78, 0x44, 0x78,
   0x0A, 0xCF, 0x74, 0xA3, 0x57, 0x4C, 0xB0, 0x23,
   0x09, 0x48, 0x4C, 0x21, 0x08, 0x00, 0x61, 0x40,
   0x01, 0x01, 0x81, 0x00, 0x95, 0x00, 0xA9, 0xC0,
   0x01, 0x01, 0x01, 0x01, 0x01, 0x01, 0x08, 0xE8,
   0x00, 0x30, 0xF2, 0x70, 0x5A, 0x80, 0xB0, 0x58,
   0x8A, 0x00, 0xC4, 0x8E, 0x21, 0x00, 0x00, 0x1E,
   0x02, 0x3A, 0x80, 0x18, 0x71, 0x38, 0x2D, 0x40,
   0x58, 0x2C, 0x45, 0x00, 0xB9, 0xA8, 0x42, 0x00,
   0x00, 0x1E, 0x00, 0x00, 0x00, 0xFC, 0x00, 0x49,
   0x46, 0x50, 0x20, 0x44, 0x69, 0x73, 0x70, 0x6C,

   0x61, 0x79, 0x0A, 0x20, 0x00, 0x00, 0x00, 0xFD,
   0x00, 0x3B, 0x46, 0x1F, 0x8C, 0x3C, 0x00, 0x0A,
   0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x01, 0xA8,

   0x02, 0x03, 0x39, 0xF2, 0x4D, 0x01, 0x03, 0x12,
   0x13, 0x84, 0x22, 0x1F, 0x90, 0x5D, 0x5E, 0x5F,
   0x60, 0x61, 0x23, 0x09, 0x07, 0x07, 0x83, 0x01,
   0x00, 0x00, 0x6D, 0x03, 0x0C, 0x00, 0x10, 0x00,
   0x00, 0x44, 0x20, 0x00, 0x60, 0x03, 0x02, 0x01,
   0x67, 0xD8, 0x5D, 0xC4, 0x01, 0x78, 0xC0, 0x00,
   0xE3, 0x05, 0x03, 0x01, 0xE4, 0x0F, 0x00, 0x18,
   0x00, 0x02, 0x3A, 0x80, 0x18, 0x71, 0x38, 0x2D,

   0x40, 0x58, 0x2C, 0x45, 0x00, 0xB9, 0xA8, 0x42,
   0x00, 0x00, 0x1E, 0x08, 0xE8, 0x00, 0x30, 0xF2,
   0x70, 0x5A, 0x80, 0xB0, 0x58, 0x8A, 0x00, 0xC4,
   0x8E, 0x21, 0x00, 0x00, 0x1E, 0x00, 0x00, 0x00,
   0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
   0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
   0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
   0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x93,
};
```

<!-- source: CN V2.7 p85; unit 539 -->

<!-- source: CN V2.7 p85; unit 540 -->

ソースはこの EDID エディターを推奨しています (過去のソース リンク、検証済みの現在のダウンロードではありません): http://www.quantumdata.com/support/downloads/980/release_5_05/R_980mgr_5.05_Win32.msi

<!-- source: CN V2.7 p85; unit 541 -->

### 6.11 camera3_profiles.xmlの設定 {#611-camera3_profilesxml-configuration}

<!-- source: CN V2.7 p85; unit 542 -->

カメラフレームワークプレビューでは、camera3_profiles.xml の適応が必要です。

<!-- source: CN V2.7 p85; unit 543 -->

camera3_profiles.xmlは、対応するチップのSDKディレクトリの下にあります。

<!-- source: CN V2.7 p85; unit 544 -->

```text
hardware/rockchip/camera/etc/camera/camera3_profiles_rk3xxx.xml
```

<!-- source: CN V2.7 p85; unit 545 -->

主要な構成ポイントは次のとおりです。詳細については、「SoC センサーの構成」を参照してください。

<!-- source: CN V2.7 p85; unit 546 -->

name: 大文字と小文字を含めてドライバー名と一致する必要があります。

<!-- source: CN V2.7 p85; unit 547 -->

moduleId: ドライバーのDTSでインデックスにマッチしなければなりません。

<!-- source: CN V2.7 p85; unit 548 -->

![元の技術的な図 — EN V2.3、p78](/docs/rockchip-rk628-porting/assets/en-p78-X436.webp)

*元の技術図: EN V2.3、p78.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
</Profiles>
<Profiles cameraId="0" name="rk628-csi" moduleId="m00">
    <Supported_hardware>
        <hwType value="SUPPORTED_HW_RKISP1"/>
```

<!-- source: CN V2.7 p86; unit 549 -->

![元の技術的な図 — EN V2.3、p78](/docs/rockchip-rk628-porting/assets/en-p78-X437.webp)

*元の技術図: EN V2.3、p78.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
&rk628_csi {
    status = "okay";
    /*
     * If the hpd output level is inverted on the circuit,
     * the following configuration needs to be enabled.
     */
    /* hpd-output-inverted; */
    plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
    power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
    rockchip,camera-module-index = <0>;
    rockchip,camera-module-facing = "back";
    rockchip,camera-module-name = "RK628-CSI";
    rockchip,camera-module-lens-name = "NC";
```

<!-- source: CN V2.7 p86; unit 550 -->

scaler.availableStreamConfigurations/scaler.availableMinFrameDurations/scaler.availableStallDurations: 正しくサポートされた解像度と最小フレーム間隔を指定します。ドライバーが解像度を追加すると、対応するエントリを追加します。

<!-- source: CN V2.7 p86; unit 551 -->

![元の技術的な図 — EN V2.3、p79](/docs/rockchip-rk628-porting/assets/en-p79-X441.webp)

*元の技術図: EN V2.3、p79.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
<scaler.availableStreamConfigurations value="BLOB,3840x2160,OUTPUT,
    BLOB,1920x1080,OUTPUT,
    BLOB,1280x720,OUTPUT,
    BLOB,720x576,OUTPUT,
    BLOB,720x480,OUTPUT,
    YCbCr_420_888,3840x2160,OUTPUT,
    YCbCr_420_888,1920x1080,OUTPUT,
    YCbCr_420_888,1280x720,OUTPUT,
    YCbCr_420_888,720x576,OUTPUT,
    YCbCr_420_888,720x480,OUTPUT,
    IMPLEMENTATION_DEFINED,3840x2160,OUTPUT,
    IMPLEMENTATION_DEFINED,1920x1080,OUTPUT,
    IMPLEMENTATION_DEFINED,1280x720,OUTPUT,
    IMPLEMENTATION_DEFINED,720x576,OUTPUT,
    IMPLEMENTATION_DEFINED,720x480,OUTPUT" />
<scaler.availableMinFrameDurations value="BLOB,3840x2160,33333333,
    BLOB,1920x1080,16666667,
    BLOB,1280x720,16666667,
    BLOB,720x576,20000000,
    BLOB,720x480,16666667,
    YCbCr_420_888,3840x2160,33333333,
    YCbCr_420_888,1920x1080,16666667,
    YCbCr_420_888,1280x720,16666667,
    YCbCr_420_888,720x576,20000000,
    YCbCr_420_888,720x480,16666667,
    IMPLEMENTATION_DEFINED,3840x2160,33333333,
    IMPLEMENTATION_DEFINED,1920x1080,16666667,
    IMPLEMENTATION_DEFINED,1280x720,16666667,
    IMPLEMENTATION_DEFINED,720x576,20000000,
    IMPLEMENTATION_DEFINED,720x480,16666667"/>
<scaler.availableStallDurations value="BLOB,3840x2160,33333333,
    BLOB,1920x1080,16666667,
    BLOB,1280x720,16666667,
    BLOB,720x576,20000000,
    BLOB,720x480,16666667"/>
```

<!-- source: CN V2.7 p87; unit 552 -->

センサーの方向: 画像の回転; 0、90、180、270 をサポートします。

<!-- source: CN V2.7 p87; unit 553 -->

![元の技術的な図 — EN V2.3、p79](/docs/rockchip-rk628-porting/assets/en-p79-X442.webp)

*元の技術図: EN V2.3、p79.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
<sensor.maxAnalogSensitivity value="2400"/>
<sensor.orientation value="0"/>
<sensor.profileHueSatMapDimensions value="0,0,0"/>
```

<!-- source: CN V2.7 p87; unit 554 -->

### 6.12 HDMI IN APK の適応 {#612-hdmi-in-apk-adaptation}

<!-- source: CN V2.7 p87; unit 555 -->

#### 6.12.1 アンドロイド 9/10/11 {#6121-android-91011}

<!-- source: CN V2.7 p87; unit 556 -->

Android 9/10/11 は、カーネル-4.4/kernel-4.19 と、すべてのパッチパッケージを使用します。 cameraHAL3 のみが利用可能です。

<!-- source: CN V2.7 p87; unit 557 -->

##### 6.12.1.1 APK ソースの取得と構築 {#61211-obtaining-and-building-apk-sources}

<!-- source: CN V2.7 p87; unit 558 -->

APK ソースはこの SDK ディレクトリで提供されます。

<!-- source: CN V2.7 p87; unit 559 -->

```text
RKDocs/common/hdmi-in/apk/rkCamera2_based_on_CameraHal3_V1.3.tar.gz
```

<!-- source: CN V2.7 p87; unit 560 -->

ソースをコピーして次の場所に抽出します。

<!-- source: CN V2.7 p87; unit 561 -->

```text
packages/apps/
```

<!-- source: CN V2.7 p87; unit 562 -->

RK3288 では、rkCamera2 をビルドするために、以下のように、デバイス/ロックチップ/rk3288/ を変更します。

<!-- source: CN V2.7 p87; unit 563 -->

```text
diff --git a/device.mk b/device.mk
index 6667b5c..96f08f1 100644

--- a/device.mk
+++ b/device.mk
@@ -17,7 +17,8 @@
 PRODUCT_PACKAGES += \
   memtrack.$(TARGET_BOARD_PLATFORM) \
   WallpaperPicker \
-  Launcher3
+  Launcher3 \
+  rkCamera2

 #$_rbox_$_modify_$_zhengyang: add displayd
 PRODUCT_PACKAGES += \
```

<!-- source: CN V2.7 p87; unit 564 -->

##### 6.12.1.2 APK ソースの適応 {#61212-adapting-apk-sources}

<!-- source: CN V2.7 p87; unit 565 -->

APK は、接続の状態と解像度を得るために ioctl を介して RK628 デバイスノードにアクセスします。 ノードは isp1/isp2/vicap パス間で異なることができます。 実際のノードに APK ソースを適応させます。 それを調べるためのデバッグコマンド例を参照してください。

<!-- source: CN V2.7 p87; unit 566 -->

```text
rkCamera2/jni/native.cpp
```

<!-- source: CN V2.7 p88; unit 567 -->

![元の技術的な図 — EN V2.3、p81](/docs/rockchip-rk628-porting/assets/en-p81-X452.webp)

*元の技術図: EN V2.3、p81.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
static void openDevice(JNIEnv *env, jobject thiz)
{
    (void)*env;
    (void)thiz;

    char video_name[64];
    memset(video_name, 0, sizeof(video_name));
    strcat(video_name, "/dev/v4l-subdev2");

    camFd = open(video_name, O_RDWR);
    if (camFd < 0) {
        LOGE("open %s failed,erro=%s",video_name,strerror(errno));
    } else {
        LOGD("open %s success,fd=%d",video_name,camFd);
    }
}
```

<!-- source: CN V2.7 p88; unit 568 -->

接続ステータスと解決策を取得するコード:

<!-- source: CN V2.7 p88; unit 569 -->

![元の技術的な図 — EN V2.3、p81](/docs/rockchip-rk628-porting/assets/en-p81-X453.webp)

*元の技術図: EN V2.3、p81.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
static void getDeviceFormat(int *format)
{
    struct v4l2_control control;
    memset(&control, 0, sizeof(struct v4l2_control));
    control.id = V4L2_CID_DV_RX_POWER_PRESENT;
    int err = ioctl(camFd, VIDIOC_G_CTRL, &control);
    if (err < 0) {
        LOGV("Set POWER_PRESENT failed ,%d(%s)", errno, strerror(errno));
    }

    unsigned int noSignalAndSync = 0;
    ioctl(camFd, VIDIOC_G_INPUT, &noSignalAndSync);
    LOGV("noSignalAndSync ? %s",noSignalAndSync?"YES":"NO");

    struct v4l2_dv_timings dv_timings;
    memset(&dv_timings, 0 ,sizeof(struct v4l2_dv_timings));
    err = ioctl(camFd, VIDIOC_SUBDEV_QUERY_DV_TIMINGS, &dv_timings);
    if (err < 0) {
        LOGV("Set VIDIOC_SUBDEV_QUERY_DV_TIMINGS failed ,%d(%s)", errno, strerror(errno));
    }

    format[0] = dv_timings.bt.width;
    format[1] = dv_timings.bt.height;
    format[2] = control.value && !noSignalAndSync;
}
```

<!-- source: CN V2.7 p88; unit 570 -->

APK はデバイス ノードにアクセスするため、ソースは getenforce を使用して SELinux が無効になっているかどうかを確認するように要求します。これは、運用セキュリティの推奨事項ではなく、ソースのデバッグ手順として扱ってください。

<!-- source: CN V2.7 p88; unit 571 -->

![元の技術的な図 — EN V2.3、p81](/docs/rockchip-rk628-porting/assets/en-p81-X454.webp)

*元の技術図: EN V2.3、p81.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
rk3288:/ # getenforce
Enforcing
rk3288:/ # setenforce 0
rk3288:/ #
rk3288:/ # getenforce
Permissive
```

<!-- source: CN V2.7 p89; unit 572 -->

##### 6.12.1.3 APK デバッグの準備 {#61213-preparing-for-apk-debugging}

<!-- source: CN V2.7 p89; unit 573 -->

ドライバーのデバッグを初めて完了(Debugging を参照)。その後、下記のコマンドでCameraHal のカメラ登録を確認します。登録が間違っている場合は、設定セクションで説明する camera3_profiles.xml を確認してください。

<!-- source: CN V2.7 p89; unit 574 -->

![元の技術的な図 — EN V2.3、p82](/docs/rockchip-rk628-porting/assets/en-p82-X457.webp)

*元の技術図: EN V2.3、p82.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
rk3288:/ #
rk3288:/ # dumpsys media.camera

== Service global info: ==

Number of camera devices: 1
Number of normal camera devices: 1
    Device 0 maps to "0"
Active Camera Clients:
[]
Allowed user IDs: 0

== Camera service events log (most recent at top): ==
  04-08 11:08:31 : USER_SWITCH previous allowed user IDs: <None>, current allowed user IDs: 0
  01-18 08:50:15 : ADD device 0, reason: (Device status changed from 0 to 1)
  01-18 08:50:15 : ADD device 0, reason: (Device added)
```

<!-- source: CN V2.7 p89; unit 575 -->

#### 6.12.2 Android 12以降 {#6122-android-12}

<!-- source: CN V2.7 p89; unit 576 -->

Android 12/13 は、カーネル-5.10 とマッチングドライバーのパッチパッケージを使用します。アプリケーションは、カメラまたはテレビ (TIF と呼ばれる) のいずれかを使用します。デバッグについては、Rockchip_Android12+_HDMI_TO_MIPI_Developer_Guide を参照してください。

<!-- source: CN V2.7 p89; unit 577 -->

Android14 はカーネル 6.1 を使用し、ドライバーは SDK に含まれています。情報筋はTVフレームワークを推奨している。

<!-- source: CN V2.7 p89; unit 578 -->

##### 6.12.2.1 APK ソース {#61221-apk-sources}

<!-- source: CN V2.7 p89; unit 579 -->

パッケージ/アプリ/テレビ/ partner_support /サンプル: TVソースデータサービス、HALとプレビューAPKでフレームワークを介して相互作用します。 これは、隠されたブートタイムサービスとして実行されるので、そのAPKアイコンはランチャーに隠されています。

<!-- source: CN V2.7 p89; unit 580 -->

ハードウェア/ロックチップ/tv_input:TVHALコード、ストリームオン/オフ、ホットプラグ、解像度の変更イベントのドライバとコマンドを交換します。

<!-- source: CN V2.7 p89; unit 581 -->

ハードウェア/ロックチップ/カメラ:cameraHALコードは、カメラのストリーミング、静キャプチャ、および関連機能を実行します。

<!-- source: CN V2.7 p89; unit 582 -->

ベンダー/Rockchip/ハードウェア/インターフェイス/HDMI: カメラによって使用されます。解像度の変更とホットプラグをリッスンし、ドライバーと APK と通信します。

<!-- source: CN V2.7 p89; unit 583 -->

パッケージ/アプリ/rkCamera2: 2つの画面でAPKをプレビューします。 デフォルトメインアクティビティプレビュー TIFを介してテレビソースサービスとフレームワークを介して相互作用します。 Rockchipカメラを介してプレビュー、標準カメラAPIを使用してMIPIノードのカメラIDを開きます。 そのランチャーアイコンは、HdmiInという名前です。 ユーザーは、一般的に、独自のプレビューAPKでそれを置き換えます。

<!-- source: CN V2.7 p89; unit 584 -->

HDMI IN はデフォルトの SDK では無効になっています。次のプロパティを設定して有効にし、上記の APK を含む関連モジュールをビルドします。

<!-- source: CN V2.7 p89; unit 585 -->

```text
vim device/rockchip/rk3588/BoardConfig.mk
BOARD_HDMI_IN_SUPPORT := true
```

<!-- source: CN V2.7 p89; unit 586 -->

カメラ フレームワークの場合、次を有効にします。

<!-- source: CN V2.7 p90; unit 587 -->

```text
vim device/rockchip/rk3588/BoardConfig.mk
CAMERA_SUPPORT_HDMI := true
```

<!-- source: CN V2.7 p90; unit 588 -->

CAMERA_SUPPORT_HDMI だけが構成されている場合は、BOARD_HDMI_IN_SUPPORT なしで、ビルドに rkCamera2 を追加し、persist.sys.hdmiinmode を 2 に設定して、rkCamera2 でカメラをプレビューします。詳細については、次のを参照してください。

<!-- source: CN V2.7 p90; unit 589 -->

Rockchip_Developer_Guide_HDMI_RX_CN

<!-- source: CN V2.7 p90; unit 590 -->

```text
PRODUCT_PACKAGES += \
   rkCamera2
```

<!-- source: CN V2.7 p90; unit 591 -->

##### 6.12.2.2 APK プレビュー {#61222-apk-preview}

<!-- source: CN V2.7 p90; unit 592 -->

APK は、RK3588 HDMI RX パスまたはHDMI-to-MIPI-CSI パスのいずれかをプレビューします。適切な 1 つを選択します。

<!-- source: CN V2.7 p90; unit 593 -->

TIF プレビューでは、MIPI-CSI2 パスを選択します。

<!-- source: CN V2.7 p90; unit 594 -->

```text
setprop vendor.tvinput.hdmiin.type 1
```

<!-- source: CN V2.7 p90; unit 595 -->

カメラプレビュー、Rockchipカメラ2を開き、CAMERA_SUPPORT_HDMIが有効になっていることを確認します。

<!-- source: CN V2.7 p90; unit 596 -->

```text
setprop persist.sys.hdmiinmode 2
```

<!-- source: CN V2.7 p90; unit 597 -->

##### 6.12.2.3 TIF とカメラ プレビューの比較 {#61223-tif-versus-camera-preview}

<!-- source: CN V2.7 p90; unit 598 -->

|  | TIF | カメラ |
| --- | --- | --- |
| 利点 | 低遅延 | アプリケーションは後処理用のプレビュー データを取得できます |
| 短所 | 画面の回転、分割画面、ピクチャインピクチャはありません。アプリケーションはプレビュー バッファ データを取得できません。 screencap スクリーンショット コマンドはサポートされていません | TIFよりも遅延が長い |

<!-- source: CN V2.7 p90; unit 599 -->

### 6.13 一般的なドライバーのデバッグ方法 {#613-common-driver-debugging-methods}

<!-- source: CN V2.7 p90; unit 600 -->

SoC センサーの場合と同様にドライバーをデバッグします。追加情報については、Redmine ドキュメントを参照してください。

<!-- source: CN V2.7 p90; unit 601 -->

https://redmine.rock-chips.com/documents/53

<!-- source: CN V2.7 p90; unit 602 -->

#### 6.13.1 デバッグツールの入手 {#6131-obtaining-debugging-tools}

<!-- source: CN V2.7 p90; unit 603 -->

media-ctl と v4l2-ctl が必要です。ソース SDK はビルド中にそれらをファームウェアに自動的にコピーします。 SDK ディレクトリは次のとおりです。

<!-- source: CN V2.7 p90; unit 604 -->

```text
hardware/rockchip/camera/etc/tools/
```

<!-- source: CN V2.7 p90; unit 605 -->

古い SDK バージョンの場合は、Redmine から入手します。

<!-- source: CN V2.7 p91; unit 606 -->

https://redmine.rock-chips.com/documents/104

<!-- source: CN V2.7 p91; unit 607 -->

adb Push を使用して、media-ctl と v4l2-ctl をデバイスの /vendor/bin/ にコピーします。

<!-- source: CN V2.7 p91; unit 608 -->

#### 6.13.2 デバッグコマンド例 {#6132-debugging-command-examples}

<!-- source: CN V2.7 p91; unit 609 -->

この例では、1920x1080P を受信する RK3288 + RK628 を使用します。実際のシステムに適応します。次のコマンドを順番に入力し、以前の設定をスキップすると動作を防ぐことができます。

<!-- source: CN V2.7 p91; unit 610 -->

リンク トポロジを検査します。

<!-- source: CN V2.7 p91; unit 611 -->

コマンドを実行して、メディア ノード トポロジを検査します。プラットフォームと接続に応じて、ノードは /dev/media0 または /dev/media1 になります。

<!-- source: CN V2.7 p91; unit 612 -->

```text
media-ctl -d /dev/media0 –p
```

<!-- source: CN V2.7 p91; unit 613 -->

RK628 の抜粋では、装置は /dev/v4l-subdev2 であり、検出された HDMI の決断は 1920x1080 です。

<!-- source: CN V2.7 p91; unit 614 -->

```text
...
- entity 8: m00_b_rk628-csi rk628-csi (1 pad, 1 link)
         type V4L2 subdev subtype Sensor

         device node name /dev/v4l-subdev2
      pad0: Source
           [fmt:UYVY2X8/1920x1080]
           -> "rockchip-mipi-dphy-rx":0 [ENABLED]
...
```

<!-- source: CN V2.7 p91; unit 615 -->

リンクを設定します。

<!-- source: CN V2.7 p91; unit 616 -->

リンクはリセット/起動後にデフォルトで接続されます。 HDMI IN APKを開いたり閉じたりすると、接続が切断されます。トポロジに [ENABLED] がない場合にのみ再接続します。

<!-- source: CN V2.7 p91; unit 617 -->

```text
media-ctl -d /dev/media0 -l \
'"m00_b_rk628-csi rk628-csi":0->"rockchip-mipi-dphy-rx":0 [1]'

media-ctl -d /dev/media0 -l \
'"rockchip-mipi-dphy-rx":1->"rkisp1-isp-subdev":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-input-params":0->"rkisp1-isp-subdev":1 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":2->"rkisp1_mainpath":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":2->"rkisp1_selfpath":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":3->"rkisp1-statistics":0 [1]'
```

<!-- source: CN V2.7 p91; unit 618 -->

解像度を構成します。

<!-- source: CN V2.7 p91; unit 619 -->

```text
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":0[fmt:UYVY2X8/1920x1080]'
media-ctl -d /dev/media0 \

--set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/1920x1080]'
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":2[fmt:UYVY2X8/1920x1080]'
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/1920x1080]'
```

<!-- source: CN V2.7 p92; unit 620 -->

画像ストリームをキャプチャします。

<!-- source: CN V2.7 p92; unit 621 -->

構成結果を検査します。

<!-- source: CN V2.7 p92; unit 622 -->

```text
media-ctl -d /dev/media0 –p
```

<!-- source: CN V2.7 p92; unit 623 -->

画像ストリームをキャプチャします。

<!-- source: CN V2.7 p92; unit 624 -->

```text
v4l2-ctl --verbose -d /dev/video0 --set-fmt-
video=width=1920,height=1080,pixelformat='NV12' --stream-mmap=4
```

<!-- source: CN V2.7 p92; unit 625 -->

YUV イメージ ファイルをキャプチャし、adb pull で取得し、7yuv などのツールで検査します。

<!-- source: CN V2.7 p92; unit 626 -->

```text
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat='NV12'
--stream-mmap=3 --stream-skip=4 --stream-to=/data/1920x1080p60_nv12.yuv --stream-
count=5 --stream-poll
```

<!-- source: CN V2.7 p92; unit 627 -->

通常の画像データが受け取れた場合は、フレームレートをプリントします。 ソースログの例:

<!-- source: CN V2.7 p92; unit 628 -->

```text
VIDIOC_QUERYCAP: ok
VIDIOC_G_FMT: ok
VIDIOC_S_FMT: ok

Format Video Capture Multiplanar:
      Width/Height : 1920/1080
      Pixel Format : 'NV12'
      Field        : None
      Number of planes : 1
      Flags        :
      Colorspace   : Default
      Transfer Function : Default
      YCbCr Encoding : Default
      Quantization : Full Range
      Plane 0      :
        Bytes per Line : 1920
        Size Image : 3110400

VIDIOC_G_SELECTION: ok
VIDIOC_S_SELECTION: ok
VIDIOC_REQBUFS: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok

VIDIOC_STREAMON: ok
idx: 0 seq: 0 bytesused: 3110400 ts: 131.560377
idx: 1 seq: 1 bytesused: 3110400 ts: 131.577023 delta: 16.646 ms
idx: 2 seq: 2 bytesused: 3110400 ts: 131.593697 delta: 16.674 ms
idx: 3 seq: 3 bytesused: 3110400 ts: 131.610363 delta: 16.666 ms
idx: 0 seq: 4 bytesused: 3110400 ts: 131.627033 delta: 16.670 ms fps: 60.01
idx: 1 seq: 5 bytesused: 3110400 ts: 131.643721 delta: 16.688 ms fps: 59.99
idx: 2 seq: 6 bytesused: 3110400 ts: 131.660390 delta: 16.669 ms fps: 59.99
idx: 3 seq: 7 bytesused: 3110400 ts: 131.677058 delta: 16.668 ms fps: 59.99
```

<!-- source: CN V2.7 p93; unit 629 -->

<!-- source: CN V2.7 p93; unit 630 -->

#### 6.13.3 ログの有効化 {#6133-enabling-logs}

<!-- source: CN V2.7 p93; unit 631 -->

RK628 のログを次のコマンドで有効化し、カーネルログを収集します。 ソースは、検索コマンドのデムをスペルし、実際の dmesg コマンドをターゲットに確認します。

<!-- source: CN V2.7 p93; unit 632 -->

```text
echo 1 > /sys/kernel/debug/rk628/x-0050/debug //x为挂载的i2c总线，50为对应的i2c地址
echo 2 > /sys/module/rk628_csi/parameters/debug
echo 2 > /sys/module/rk628_csi_v4l2/parameters/debug //内核为linux4.4或者4.19

dmesg -n 8
```

<!-- source: CN V2.7 p93; unit 633 -->

電源投入/起動ログをキャプチャするには、コードを直接変更し、カーネル コンポーネントを再構築/再フラッシュします。

<!-- source: CN V2.7 p93; unit 634 -->

```text
diff --git a/drivers/media/i2c/rk628_csi.c b/drivers/media/i2c/rk628_csi.c
index c763a9558169..bd7f3effb45a 100644
--- a/drivers/media/i2c/rk628_csi_v4l2.c

+++ b/drivers/media/i2c/rk628_csi_v4l2.c
@@ -34,7 +34,7 @@
 #include <video/videomode.h>
 #include "rk628_csi.h"

-static int debug;
+static int debug = 1;
 module_param(debug, int, 0644);
 MODULE_PARM_DESC(debug, "debug level (0-3)");

diff --git a/include/media/v4l2-common.h b/include/media/v4l2-common.h
index 1cc0c5ba16b3..e74f3a85f0b8 100644
--- a/include/media/v4l2-common.h

+++ b/include/media/v4l2-common.h
@@ -75,7 +75,7 @@
 #define v4l2_dbg(level, debug, dev, fmt, arg...)   \
      do {                                          \
           if (debug >= (level))                    \
-                v4l2_printk(KERN_DEBUG, dev, fmt , ## arg); \
+                v4l2_printk(KERN_INFO, dev, fmt , ## arg); \
      } while (0)
```

<!-- source: CN V2.7 p93; unit 635 -->

#### 6.13.4 レジスタの読み取りと書き込み {#6134-register-reads-and-writes}

<!-- source: CN V2.7 p93; unit 636 -->

RK628 は、デバッグノードをフォローします。この例では、RK628 は I2C3 に 0x50 アドレスで登録します。

<!-- source: CN V2.7 p93; unit 637 -->

```text
console:/ # ls /sys/kernel/debug/rk628/3-0050/registers/
adapter combtxphy csi dsi0 gpio0 gpio2 grf hdmirxphy

combrxphy cru   csi1 dsi1 gpio1 gpio3 hdmirx
```

<!-- source: CN V2.7 p93; unit 638 -->

レジスタ ノードは読み取りと書き込みをサポートします。

<!-- source: CN V2.7 p93; unit 639 -->

レジスタの読み取り:

<!-- source: CN V2.7 p94; unit 640 -->

```text
console:/ # cat /sys/kernel/debug/rk628/3-0050/registers/cru
rk628_cru:


0xc0000: 00001031 00000441 00800000 00000007
0xc0010: 00007f00
0xc0020: 00001028 00000441 00f5c28f 00000007
0xc0030: 00007f00
0xc0040: 00005019 00000541 0099735e 00000007
0xc0050: 00007f00
0xc0060: 00000015
0xc0080: 00008989 00000003 00000007 00004b80
0xc0090: 03355460 000080d7 00008004 0000003b
0xc00a0: 00002c00 00000000 00000000 00000000
0xc00b0: 00285f58 00010008 00010008 00000103
0xc00c0: 00000300 00000703 0000000b 00000008

0xc00d0: 0001000a 00000b07
0xc0180: 00000000 00000000 00000000 00000000
0xc0190: 00000000 00000000
0xc0200: 00000000 00000000 00000000 00000000
0xc0210: 00000000
```

<!-- source: CN V2.7 p94; unit 641 -->

レジスタの書き込み:

<!-- source: CN V2.7 p94; unit 642 -->

```text
rk3288:/ # echo 0x000 0xffffffff > /sys/kernel/debug/rk628/3-0050/registers/grf
```

<!-- source: CN V2.7 p94; unit 643 -->

#### 6.13.5 HDMI-RXステータスの読み取り {#6135-reading-hdmi-rx-status}

<!-- source: CN V2.7 p94; unit 644 -->

次のコマンドを使用して、解像度、ロック状態、プラグ/アンプラグ状態、カラー フォーマットなどの HDMI-RX 情報を読み取ります。

<!-- source: CN V2.7 p94; unit 645 -->

```text
console:/ # cat /sys/kernel/debug/rk628/3-0050/hdmirx/status
status: plugin

Clk-Ch:Lock Ch0:Lock   Ch1:Lock    Ch2:Lock
Color Format: RGB
Timing: 1920x1080p60 (2200x1125)   hfp:88 hs:45 hbp:147 vfp:4
vs:5 vbp:36
Pixel Clk: 148500000
Mode: HDMI
Color Depth: 8 bit
Color Range: Limited
Color Space: RGB
```

<!-- source: CN V2.7 p94; unit 646 -->

#### 6.13.6 パターン出力 {#6136-pattern-output}

<!-- source: CN V2.7 p94; unit 647 -->

RK628はスケーラカラーバー出力をサポートしています。 コマンド:

<!-- source: CN V2.7 p94; unit 648 -->

```text
echo 1 > /sys/kernel/debug/rk628/3-0050/scaler_color_bar

//pattern 模式选择

echo 2 > /sys/kernel/debug/rk628/3-0050/scaler_color_bar
```

<!-- source: CN V2.7 p95; unit 649 -->

### 6.14 オーディオモジュール {#614-audio-module}

<!-- source: CN V2.7 p95; unit 650 -->

HDMIRX や HDMITX が使用されるかに応じて、音声は出力または入力として設定できます。HDMIRX では、受信した HDMI オーディオは I2S を介してパッケージ化および出力されます。HDMITX では、RK628D I2S は、HDMITX を介してパケット化および送信されるオーディオ入力を受け取ります。両方の構成は次のとおりです。

<!-- source: CN V2.7 p95; unit 651 -->

#### 6.14.1 HDMIRX {#6141-hdmirx}

<!-- source: CN V2.7 p95; unit 652 -->

HDMIRXは、ドライバがロードしたときに、通常、追加の構成を必要としないオーディオを初期化します。 HDMIトランスミッタがオーディオを再生すると、RK628はI2Sを介して出力し、マスターでなければなりません。 RK628 I2Sは、I2S対応DACまたはSoCに直接接続することができます。 I2Sフォーマット:

<!-- source: CN V2.7 p95; unit 653 -->

![元の技術的な図 — EN V2.3、p86](/docs/rockchip-rk628-porting/assets/en-p86-X477.webp)

*元の技術図: EN V2.3、p86.*

<!-- source: CN V2.7 p95; unit 654 -->

SoCに接続すると、RK628 I2Sは追加の構成を必要としません。 dummy_codecを使用して、システム用のサウンドカードを作成します。

<!-- source: CN V2.7 p95; unit 655 -->

```text
rk628_dc: rk628-dc {
      compatible = "rockchip,dummy-codec";
      #sound-dai-cells = <0>;

};

hdmiin-sound {
      compatible = "simple-audio-card";
      simple-audio-card,format = "i2s";
      simple-audio-card,name = "rockchip,hdmiin";
      simple-audio-card,bitclock-master = <&dailink0_master>;
      simple-audio-card,frame-master = <&dailink0_master>;
      status = "okay";
      simple-audio-card,cpu {
                 sound-dai = <&i2s0>;
      };

      dailink0_master: simple-audio-card,codec {
                 sound-dai = <&rk628_dc>;
      };
};
```

<!-- source: CN V2.7 p95; unit 656 -->

DACでは、上記のサウンドカード構成は不要です。DACはアナログ出力を直接生成します。ほとんどのDACは、RK628が予約しなかったMCLKを必要とします。 ソースの回避策はGPIO1_A0(H7)を128FSクロックを出力するためにTEST_CLKOを使用します。 ソースレポートは、CS4344とES7144で多くのDACとテストと互換性を報告しています。 これらはArmSoMテストではありません。 初期GPIO1_A0でMCLKを有効にするには、プロジェクトを正しく選択するドライバーに電話してください:

<!-- source: CN V2.7 p95; unit 657 -->

```text
--- a/drivers/media/i2c/rk628/rk628_hdmirx.h
+++ b/drivers/media/i2c/rk628/rk628_hdmirx.h
@@ -392,5 +392,5 @@ bool rk628_audio_ctsnints_enabled(HAUDINFO info);
 void rk628_csi_isr_ctsn(HAUDINFO info, u32 pdec_ints);

 void rk628_csi_isr_fifoints(HAUDINFO info, u32 fifo_ints);
 int rk628_is_avi_ready(struct rk628 *rk628, bool avi_rcv_rdy);
+void rk628_hdmirx_audio_set_mclk_output(HAUDINFO info);

--- a/drivers/media/i2c/rk628/rk628_csi.c
+++ b/drivers/media/i2c/rk628/rk628_csi.c
@@ -957,6 +957,9 @@ static void rk628_csi_initial_setup(struct rk628_csi *csi)
 {
      struct v4l2_subdev_edid def_edid;

+     //enable rk628 mclk
+     rk628_hdmirx_audio_set_mclk_output(csi->audio_info);


--- a/drivers/media/i2c/rk628/rk628_csi_v4l2.c
+++ b/drivers/media/i2c/rk628/rk628_csi_v4l2.c
@@ -1096,6 +1096,9 @@ static void rk628_csi_initial_setup(struct v4l2_subdev *sd)
      struct rk628_csi *csi = to_csi(sd);
      struct v4l2_subdev_edid def_edid;

+     //enable rk628 mclk
+     rk628_hdmirx_audio_set_mclk_output(csi->audio_info);
```

<!-- source: CN V2.7 p96; unit 658 -->

<!-- source: CN V2.7 p96; unit 659 -->

RK3288 EVB では、RK3288 I2S が RT5651 I2S2 と RK628 I2S に接続しているソースの状態も RT5651 I2S2 に接続します。 RT5651 内部のルートを切り替えると、異なる録画/再生パスを選択します。 DTS の設定:

<!-- source: CN V2.7 p96; unit 660 -->

```text
hdmiin-sound {
      compatible = "rockchip,rockchip-rt5651-rk628-sound";
      rockchip,cpu = <&i2s>;

      rockchip,codec = <&rt5651>;
      status = "okay";
};
```

<!-- source: CN V2.7 p96; unit 661 -->

デフォルトでは、I2S 出力はプレビュー中にのみ行われます。連続出力の場合は、DTS に i2s-enable-default を追加します。

<!-- source: CN V2.7 p96; unit 662 -->

```text
&i2c4 {
      clock-frequency = <400000>;
      status = "okay";

      rk628_csi_v4l2: rk628_csi_v4l2@50 {
           reg = <0x50>;
           compatible = "rockchip,rk628-csi-v4l2";
           ....
           i2s-enable-default;
           ....
      };
};
```

<!-- source: CN V2.7 p97; unit 663 -->

#### 6.14.2 HDMITX {#6142-hdmitx}

<!-- source: CN V2.7 p97; unit 664 -->

HDMITXはHDMIサウンドカード構成のみが必要です。 ここでは、RK628 I2SはSoC I2S0に接続します。

<!-- source: CN V2.7 p97; unit 665 -->

```text
hdmi_sound: hdmi-sound {
      compatible = "simple-audio-card";
      simple-audio-card,format = "i2s";

      simple-audio-card,name = "hdmi-sound";
      status = "okay";
      simple-audio-card,cpu {
           sound-dai = <&i2s0>;
      };
      simple-audio-card,codec {
           sound-dai = <&rk628_hdmi>;
      };
};
```

<!-- source: CN V2.7 p97; unit 666 -->

#### 6.14.3 オーディオのトラブルシューティング {#6143-audio-troubleshooting}

<!-- source: CN V2.7 p97; unit 667 -->

##### 6.14.3.1 I2S 出力がない {#61431-no-i2s-output}

<!-- source: CN V2.7 p97; unit 668 -->

```text
echo 0x000 0x6000220 > /sys/kernel/debug/regmap/0-0050-grf/registers //i2s 的
IOMUX

echo 0x70 0xfffff55c > /sys/kernel/debug/regmap/0-0050-grf/registers
echo 0x70 0x155c155c > /sys/kernel/debug/regmap/0-0050-grf/registers // 设置输出
```

<!-- source: CN V2.7 p97; unit 669 -->

##### 6.14.3.2 v4l2_dbgの出力を有効活用 {#61432-enabling-v4l2_dbg-output}

<!-- source: CN V2.7 p97; unit 670 -->

```text
diff --git a/drivers/media/i2c/rk628_csi.c b/drivers/media/i2c/rk628_csi.c
index 5e8e3710a82f..638ac2acc472 100644

--- a/drivers/media/i2c/rk628_csi.c
+++ b/drivers/media/i2c/rk628_csi.c
@@ -34,7 +34,7 @@
 #include <video/videomode.h>
 #include "rk628_csi.h"

-static int debug;
+static int debug = 3;
 module_param(debug, int, 0644);
 MODULE_PARM_DESC(debug, "debug level (0-3)");

diff --git a/include/media/v4l2-common.h b/include/media/v4l2-common.h
index cdc87ec61e54..f159118d4a6b 100644

--- a/include/media/v4l2-common.h
+++ b/include/media/v4l2-common.h
@@ -82,7 +82,7 @@
 #define v4l2_dbg(level, debug, dev, fmt, arg...)   \
      do {                                          \
           if (debug >= (level))                    \
-                v4l2_printk(KERN_DEBUG, dev, fmt , ## arg); \
+                v4l2_printk(KERN_INFO, dev, fmt , ## arg); \
      } while (0)


 /**
```

<!-- source: CN V2.7 p98; unit 671 -->

<!-- source: CN V2.7 p98; unit 672 -->

##### 6.14.3.3 アプリケーション録画のノイズ {#61433-noise-in-application-recordings}

<!-- source: CN V2.7 p98; unit 673 -->

これは、HDMI 送信機のサンプル レートと HAL 録画サンプル レートの不一致が原因である可能性があります。

<!-- source: CN V2.7 p98; unit 674 -->

(1) HDMITX サンプル レートを検査します。

<!-- source: CN V2.7 p98; unit 675 -->

カーネルのロギングを有効にする: echo 3 > /sys/module/rk628_csi/parameters/debug

<!-- source: CN V2.7 p98; unit 676 -->

(2) ログを有効にした後、次の出力から TX サンプル レートを決定します。

<!-- source: CN V2.7 p98; unit 677 -->

```text
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000

m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfe, single offset:0, total offset:-2
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfc, single offset:-2, total offset:-4
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:

HDMI_RX_AUD_FIFO_FILLSTS1:0xfc, single offset:0, total offset:-4
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfc, single offset:0, total offset:-4
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:

HDMI_RX_AUD_FIFO_FILLSTS1:0xfa, single offset:-2, total offset:-6
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfc, single offset:2, total offset:-4
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_ISTS:0x4
m00_b_rk628-csi rk628-csi: rk628_hdmirx_audio_fs: clkrate:1500 tmdsclk:74250000,
n_decoded:6144, cts_decoded:74250, fs_audio:48000
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:
HDMI_RX_AUD_FIFO_FILLSTS1:0xfa, single offset:-2, total offset:-6
m00_b_rk628-csi rk628-csi: rk628_csi_delayed_work_audio:

HDMI_RX_AUD_FIFO_ISTS:0x4
```

<!-- source: CN V2.7 p99; unit 678 -->

<!-- source: CN V2.7 p99; unit 679 -->

(3) HAL 録音サンプルレート:

<!-- source: CN V2.7 p99; unit 680 -->

```text
getprop vendor.hdmiin.audiorate
```

<!-- source: CN V2.7 p99; unit 681 -->

##### 6.14.3.4 IOMUX を直接設定する {#61434-setting-iomux-directly}

<!-- source: CN V2.7 p99; unit 682 -->

```text
 static void rk628_hdmirx_initial_setup(struct rk628_hdmirx *hdmirx)
 {
      struct v4l2_subdev_edid def_edid;

@@ -783,6 +937,8 @@ static void rk628_hdmirx_initial_setup(struct rk628_hdmirx
*hdmirx)

      // ddc and hpd pinctrl
      regmap_write(hdmirx->grf, GRF_GPIO1AB_SEL_CON, 0x07000700);
+     //i2s pinctrl
+     regmap_write(hdmirx->grf, GRF_GPIO0AB_SEL_CON, 0x155c155c);

      rk628_hdmirx_controller_reset(hdmirx);
```

<!-- source: CN V2.7 p99; unit 683 -->

##### 6.14.3.5 不正な tmdsclk 計算 {#61435-incorrect-tmdsclk-calculation}

<!-- source: CN V2.7 p99; unit 684 -->

1\。ビットマスクをクロックに合わせます。

<!-- source: CN V2.7 p99; unit 685 -->

```text
git sholsh@rk-intel-1:~/rk-sdk/android11-rk3399/kernel$ git show
007131063748ea69facbf4bbe7aaee71c34fd921

commit 007131063748ea69facbf4bbe7aaee71c34fd921
Author: Shunhua Lan <lsh@rock-chips.com>
Date: Fri Apr 23 18:43:59 2021 +0800

   media: i2c: rk628csi: fix mask for clkrate and fs audio align to 100

   Signed-off-by: Shunhua Lan <lsh@rock-chips.com>
   Change-Id: I15b290319463f1b41e6908e54caa99ef9c6db4f4

diff --git a/drivers/media/i2c/rk628_csi.c b/drivers/media/i2c/rk628_csi.c
index 89c4a926a985..a970bc621e0e 100644
--- a/drivers/media/i2c/rk628_csi.c
+++ b/drivers/media/i2c/rk628_csi.c

@@ -1064,7 +1064,7 @@ static void rk628_csi_delayed_work_audio(struct work_struct
*work)

      /* fout=128*fs=ftmds*N/CTS */
      regmap_read(csi->hdmirx_regmap, HDMI_RX_HDMI_CKM_RESULT, &clkrate);
-     clkrate = clkrate & 0xfff;
+     clkrate = clkrate & 0xffff;
      /* tmdsclk = (clkrate/1000) * 49500000 */
      tmdsclk = clkrate * (49500000 / 1000);
      regmap_read(csi->hdmirx_regmap, HDMI_RX_PDEC_ACR_CTS, &cts_decoded);
@@ -1073,6 +1073,8 @@ static void rk628_csi_delayed_work_audio(struct work_struct

*work)
      if (cts_decoded != 0) {
           fs_audio = div_u64((tmdsclk * n_decoded), cts_decoded);
           fs_audio = div_u64(fs_audio, 128);
+          fs_audio = div_u64(fs_audio + 50, 100);
+          fs_audio *= 100;
      }
      v4l2_dbg(2, debug, sd,
           "%s: clkrate:%d tmdsclk:%llu, n_decoded:%d, cts_decoded:%d,
fs_audio:%llu\n",
```

<!-- source: CN V2.7 p100; unit 686 -->

<!-- source: CN V2.7 p100; unit 687 -->

失敗ログ:

<!-- source: CN V2.7 p100; unit 688 -->

```text
[67.440094] m00_b_rk628-csi rk628-csi:rk628_csi_delayed_work_audio:clkrate:1904
tmdsclk:94248000,n_decoded:6144,cts_decoded:297000,fs_audio:15232
```

<!-- source: CN V2.7 p100; unit 689 -->

この例の 4K ディスプレイの場合、計算された tmdsclk は 297M になるはずです。

<!-- source: CN V2.7 p100; unit 690 -->

tmdsclk = clkrate * (49500000 / 1000);

<!-- source: CN V2.7 p100; unit 691 -->

1904 ---> 0x770

<!-- source: CN V2.7 p100; unit 692 -->

6000 ---> 0x1770

<!-- source: CN V2.7 p100; unit 693 -->

tmdsclk 6*49500000 = 297000000

<!-- source: CN V2.7 p100; unit 694 -->

##### 6.14.3.6 GPIO テストクロック出力 {#61436-gpio-test-clock-output}

<!-- source: CN V2.7 p100; unit 695 -->

クイック構成:

<!-- source: CN V2.7 p100; unit 696 -->

```text
grf: gpio0 相关 iomux 切换，配置为 IO 口:
echo 0x70 0x0fff0000 > registers


gpio0 配置为输出口, 1-0051-rk628-pinctrl:
echo 0xd0008 0x00EC00EC > registers

grf，选择在哪一级拉出信号:
HDMI_RX:
echo 0x300 0x11 > registers
ASYNC_IN:
echo 0x300 0x14 > registers
ASYNC_OUT:
echo 0x300 0x15 > registers
SCALER：
echo 0x300 0x16 > registers
```

<!-- source: CN V2.7 p101; unit 697 -->

##### 6.14.3.7 RK356X の特別な IOMUX の処理 {#61437-special-iomux-handling-on-rk356x}

<!-- source: CN V2.7 p101; unit 698 -->

各 RK356X I2S インターフェイスは、追加の GRF_IOFUNC_SEL4 構成を必要とする複数のピン グループをマルチプレックスできます。

<!-- source: CN V2.7 p101; unit 699 -->

| ビット | 属性 | リセット値 | 説明 |
| --- | --- | --- | --- |
| 14 | RW | 0x0 | i2s3_iomux_sel I2S3 IOのmuxの選択1'b0:M0のmuxの解決1'b1:M1 muxの解決 |
| 12 | RW | 0x0 | i2s2_iomux_sel I2S2 IOのmuxの選択1'b0:M0のmuxの解決1'b1:M1 muxの解決 |
| 11:10 | RW | 0x0 | i2s1_iomux_sel I2S1 IO muxの選択2'b00:M0 muxの解決2'b01:M1 muxの解決2'b10:M2 muxの解決2'b11: |

<!-- source: CN V2.7 p101; unit 700 -->

pinctrl ドライバーは、選択した mclk に従って、対応する GRF ビットを設定します。 コード:

<!-- source: CN V2.7 p101; unit 701 -->

```text
static struct rockchip_mux_route_data rk3568_mux_route_data[] = {
   ....
   RK_MUXROUTE_GRF(1, RK_PA2, 1, 0x0310, WRITE_MASK_VAL(11, 10, 0)), /* I2S1 IO

mux M0 */
   RK_MUXROUTE_GRF(3, RK_PC6, 4, 0x0310, WRITE_MASK_VAL(11, 10, 1)), /* I2S1 IO
mux M1 */
   RK_MUXROUTE_GRF(2, RK_PD0, 5, 0x0310, WRITE_MASK_VAL(11, 10, 2)), /* I2S1 IO
mux M2 */
   RK_MUXROUTE_GRF(2, RK_PC1, 1, 0x0310, WRITE_MASK_VAL(12, 12, 0)), /* I2S2 IO
mux M0 */
   RK_MUXROUTE_GRF(4, RK_PB6, 5, 0x0310, WRITE_MASK_VAL(12, 12, 1)), /* I2S2 IO
mux M1 */
   RK_MUXROUTE_GRF(3, RK_PA4, 4, 0x0310, WRITE_MASK_VAL(14, 14, 0)), /* I2S3 IO
mux M0 */
   RK_MUXROUTE_GRF(4, RK_PC4, 5, 0x0310, WRITE_MASK_VAL(14, 14, 1)), /* I2S3 IO
mux M1 */

   ....
}
```

<!-- source: CN V2.7 p101; unit 702 -->

未設定のmclkが残らないRK628などのアプリケーションは、これらのビットは設定されていないため、手動で処理を追加してください。 I2Sは通常、スクラムを使用しており、ここでスカルクを追加します。 ソースは、後でRK356X SDKには、このパッチが含まれます。実際のSDKを確認してください。

<!-- source: CN V2.7 p101; unit 703 -->

```text
diff --git a/drivers/pinctrl/pinctrl-rockchip.c b/drivers/pinctrl/pinctrl-
rockchip.c

index 871c49ef0c2a..3d10e6c2ed27 100644
--- a/drivers/pinctrl/pinctrl-rockchip.c
+++ b/drivers/pinctrl/pinctrl-rockchip.c
@@ -1046,13 +1046,26 @@ static struct rockchip_mux_route_data
rk3568_mux_route_data[] = {
      RK_MUXROUTE_GRF(2, RK_PB0, 3, 0x0310, WRITE_MASK_VAL(9, 8, 0)), /* UART9
IO mux M0 */
      RK_MUXROUTE_GRF(4, RK_PC5, 4, 0x0310, WRITE_MASK_VAL(9, 8, 1)), /* UART9
IO mux M1 */
      RK_MUXROUTE_GRF(4, RK_PA4, 4, 0x0310, WRITE_MASK_VAL(9, 8, 2)), /* UART9

IO mux M2 */
+
      RK_MUXROUTE_GRF(1, RK_PA2, 1, 0x0310, WRITE_MASK_VAL(11, 10, 0)), /* I2S1
IO mux M0 */
      RK_MUXROUTE_GRF(3, RK_PC6, 4, 0x0310, WRITE_MASK_VAL(11, 10, 1)), /* I2S1
IO mux M1 */
      RK_MUXROUTE_GRF(2, RK_PD0, 5, 0x0310, WRITE_MASK_VAL(11, 10, 2)), /* I2S1
IO mux M2 */
+     RK_MUXROUTE_GRF(1, RK_PA3, 1, 0x0310, WRITE_MASK_VAL(11, 10, 0)), /* I2S1
IO mux sclk tx M0 */
+     RK_MUXROUTE_GRF(1, RK_PA4, 1, 0x0310, WRITE_MASK_VAL(11, 10, 0)), /* I2S1
IO mux sclk rx M0 */

+     RK_MUXROUTE_GRF(3, RK_PC7, 4, 0x0310, WRITE_MASK_VAL(11, 10, 1)), /* I2S1
IO mux sclk tx M1 */
+     RK_MUXROUTE_GRF(4, RK_PA6, 5, 0x0310, WRITE_MASK_VAL(11, 10, 1)), /* I2S1
IO mux sclk rx M1 */
+     RK_MUXROUTE_GRF(2, RK_PD1, 5, 0x0310, WRITE_MASK_VAL(11, 10, 2)), /* I2S1
IO mux sclk tx M2 */
+     RK_MUXROUTE_GRF(3, RK_PC3, 5, 0x0310, WRITE_MASK_VAL(11, 10, 2)), /* I2S1
IO mux sclk rx M2 */
      RK_MUXROUTE_GRF(2, RK_PC1, 1, 0x0310, WRITE_MASK_VAL(12, 12, 0)), /* I2S2
IO mux M0 */
      RK_MUXROUTE_GRF(4, RK_PB6, 5, 0x0310, WRITE_MASK_VAL(12, 12, 1)), /* I2S2
IO mux M1 */
+     RK_MUXROUTE_GRF(2, RK_PC2, 1, 0x0310, WRITE_MASK_VAL(12, 12, 0)), /* I2S2

IO mux sclk tx M0 */
+     RK_MUXROUTE_GRF(2, RK_PB7, 1, 0x0310, WRITE_MASK_VAL(12, 12, 0)), /* I2S2
IO mux sclk rx M0 */
+     RK_MUXROUTE_GRF(4, RK_PB7, 4, 0x0310, WRITE_MASK_VAL(12, 12, 1)), /* I2S1
IO mux sclk tx M1 */
+     RK_MUXROUTE_GRF(4, RK_PC1, 5, 0x0310, WRITE_MASK_VAL(12, 12, 1)), /* I2S1
IO mux sclk rx M1 */
      RK_MUXROUTE_GRF(3, RK_PA2, 4, 0x0310, WRITE_MASK_VAL(14, 14, 0)), /* I2S3
IO mux M0 */
      RK_MUXROUTE_GRF(4, RK_PC2, 5, 0x0310, WRITE_MASK_VAL(14, 14, 1)), /* I2S3
IO mux M1 */
+     RK_MUXROUTE_GRF(3, RK_PA3, 4, 0x0310, WRITE_MASK_VAL(14, 14, 0)), /* I2S3

IO mux sclk M0 */
+     RK_MUXROUTE_GRF(4, RK_PC3, 5, 0x0310, WRITE_MASK_VAL(14, 14, 1)), /* I2S3
IO mux sclk M1 */
      RK_MUXROUTE_GRF(1, RK_PA4, 3, 0x0314, WRITE_MASK_VAL(1, 0, 0)), /* PDM IO
mux M0 */
      RK_MUXROUTE_GRF(1, RK_PA6, 3, 0x0314, WRITE_MASK_VAL(1, 0, 0)), /* PDM IO
mux M0 */
      RK_MUXROUTE_GRF(3, RK_PD6, 5, 0x0314, WRITE_MASK_VAL(1, 0, 1)), /* PDM IO
mux M1 */
```

<!-- source: CN V2.7 p102; unit 704 -->

<!-- source: CN V2.7 p103; unit 705 -->

##### 6.14.3.8 RK3399の特別なLRCKの処理 {#61438-special-lrck-handling-on-rk3399}

<!-- source: CN V2.7 p103; unit 706 -->

方向の設定が間違っていると、サウンド カードを開いた後にすべてのデータを受信できなくなる可能性があります。典型的なログは次のとおりです。ノードパスをデバイスに適応させます。

<!-- source: CN V2.7 p103; unit 707 -->

```text
console:/ # cat /proc/asound/cards
 0 [rockchiphdmi ]: rockchip_hdmi - rockchip,hdmi
                rockchip,hdmi

 1 [rockchiphdmiin ]: rockchip_hdmiin - rockchip,hdmiin
                rockchip,hdmiin

console:/ # cat /proc/asound/card1/pcm0c/sub0/status
state: RUNNING
owner_pid : 1415
trigger_time: 1632716135.151992694
tstamp   : 0.000000000
delay    : 0
avail    : 0
avail_max : 0
-----

hw_ptr   : 0
appl_ptr : 0
```

<!-- source: CN V2.7 p103; unit 708 -->

通常の出力は次のようになります。

<!-- source: CN V2.7 p103; unit 709 -->

```text
console:/ # cat /proc/asound/card1/pcm0c/sub0/status
state: RUNNING
owner_pid : 1421

trigger_time: 1632892868.412331044
tstamp   : 1632892881.181113577
delay    : 232
avail    : 232
avail_max : 264
-----
hw_ptr   : 543736
appl_ptr : 543504
```

<!-- source: CN V2.7 p103; unit 710 -->

RK628はマスターであり、RK3399はスレーブなので、構成は配線に依存します。 LRCK_TXがRK628に接続したら、次のようにロックチップ、clk-trcmを設定してください。

<!-- source: CN V2.7 p103; unit 711 -->

```text
+&i2s0 {
+     rockchip,clk-trcm = <1>;

+     status = "okay";
+};

console:/ # io -4 0xff880008
ff880008: 18071f1f
```

<!-- source: CN V2.7 p103; unit 712 -->

LRCK_RX が RK628 に接続したら、次のようにロックチップ、clk-trcm を設定してください。

<!-- source: CN V2.7 p104; unit 713 -->

```text
+&i2s0 {
+     rockchip,clk-trcm = <2>;
+     status = "okay";

+};
正常寄存器如下：
console:/ # io -4 0xff880008
ff880008: 28071f1f
```

<!-- source: CN V2.7 p104; unit 714 -->

I2S_CKRビット29:28は、次のように定義されます。

<!-- source: CN V2.7 p104; unit 715 -->

```text
Tx and Rx Common Use
2'b00/2'b11:tx_lrck/rx_lrck are used as synchronous signal for TX
/RX respectively.

2'b01:only tx_lrck is used as synchronous signal for TX and RX.
2'b10:only rx_lrck is used as synchronous signal for TX and RX.
```

<!-- source: CN V2.7 p104; unit 716 -->

RK628コードをv15-210926以降に更新し、arch/arm64/boot/dts/rockchip/rk3399-evb-ind-lpddr4-rk628-hdmi2csi-v4l2-avb.dtsのオーディオ構成を参照してください。

<!-- source: CN V2.7 p104; unit 717 -->

##### 6.14.3.9 間違った HDMI-IN サウンドカードの選択 {#61439-wrong-hdmi-in-sound-card-selection}

<!-- source: CN V2.7 p104; unit 718 -->

APKは、開いたときに名前でサウンドカードにマッチします。 初期のコードは、HDMI-INのサウンドカードが開口部から防止する間違った名前に一致させる場合があります。 エラー例:

<!-- source: CN V2.7 p104; unit 719 -->

```text
09-28 07:03:13.341 261 1386 D AudioHardwareTiny: card0 id:rockchiphdmi
09-28 07:03:13.341 261 1386 D AudioHardwareTiny: SPEAKER card, got
card=0,device=0

09-28 07:03:13.341 261 1386 D AudioHardwareTiny: HDMI card, got
card=0,device=0
09-28 07:03:13.341 261 1386 D AudioHardwareTiny: SPDIF card, got
card=0,device=0
09-28 07:03:13.341 261 1386 D AudioHardwareTiny: BT card, got card=0,device=0
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: card1 id:rockchiphdmiin
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: SPEAKER card, got
card=1,device=0
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: HDMI card, got
card=1,device=0
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: SPDIF card, got
card=1,device=0

09-28 07:03:13.342 261 1386 D AudioHardwareTiny: BT card, got card=1,device=0
09-28 07:03:13.342 261 1386 D AudioHardwareTiny: No exist
proc/asound/card2/id, break and finish parsing
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dump out device info
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dev_info SPEAKER card=1,
device:0
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dev_info HDMI card=1,
device:0
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dev_info SPDIF card=1,
device:0
09-28 07:03:13.343 261 1386 D AudioHardwareTiny: dev_info BT card=1, device:0
```

<!-- source: CN V2.7 p104; unit 720 -->

HDMI カード、取得したカード = 1、デバイス = 0 が実際のデバイスと一致しないため、サウンド カードを開くことができません。

<!-- source: CN V2.7 p105; unit 721 -->

下記のパッチを適用するか、RK628コードをV15-210926以降に更新してください。

<!-- source: CN V2.7 p105; unit 722 -->

```text
hardware/rockchip/audio
commit 1b51a62fc62e9d63850e4e5a39f1e3cff0aa9b88 (HEAD)
Author: Shunhua Lan <lsh@rock-chips.com>

Date: Tue Sep 28 17:25:44 2021 +0800

   [audio hal] use levenshtein distance for sound card matching

   Signed-off-by: Shunhua Lan <lsh@rock-chips.com>
   Change-Id: I16f1692715d710a0693ae74875b0272669a04ba2
```

<!-- source: CN V2.7 p105; unit 723 -->

#### 6.14.4 追加の音声ドキュメント {#6144-additional-audio-documents}

<!-- source: CN V2.7 p105; unit 724 -->

直接接続するRK628は、RK628-DIRECT-TO-SOC.pdfを参照してください。

<!-- source: CN V2.7 p105; unit 725 -->

RK628 は、音声コーデックを介して SoC に接続されているため、RK628-RT5640-AUDIO-CONFIG.pdf を参照してください。

<!-- source: CN V2.7 p105; unit 726 -->

HDMI-IN APK オーディオの問題については、RK628-HDMIIN-APP-AUDIO.pdf を参照してください。

<!-- source: CN V2.7 p105; unit 727 -->

別の文書がこのソース ガイドと異なるか矛盾する場合は、このガイドが優先されます。

<!-- source: CN V2.7 p105; unit 728 -->

### 6.15 一般的なトラブルシューティング方法 {#615-common-troubleshooting-methods}

<!-- source: CN V2.7 p105; unit 729 -->

#### 6.15.1 clk det の失敗 {#6151-clk-det-failures}

<!-- source: CN V2.7 p105; unit 730 -->

##### 6.15.1.1 RK628D {#61511-rk628d}

<!-- source: CN V2.7 p105; unit 731 -->

COMBRXPHY が信号を検出しない場合、HDMI のプラグ検出極性または HPD 極性が間違っている可能性があり、ソースが正常に送信することを防ぎます。 プラグインジェットと gpios をチェックし、rk628_csi の下で反転された hpd-output を調べ、HPD をマルチメーターで測定します。

<!-- source: CN V2.7 p105; unit 732 -->

失敗すると、再試行 2 までの再試行がトリガーされます。再試行が成功すると、ソースは信号を通常のものとして扱います。

<!-- source: CN V2.7 p105; unit 733 -->

```text
rk628-csi-v4l2 1-0051: clk det over cnt:10, reg_0x6654:0x403f0000
rk628-csi-v4l2 1-0051: |d2_p| level detection anomaly
rk628-csi-v4l2 1-0051: clock detected failed, cfg resistance manual!

rk628-csi-v4l2 1-0051: err, clk not stable, reg_0x6630:0x87000d,
reg_0x6608:0x110100
m00_b_rk628-csi 1-0051: hdmi rxphy power on failed
```

<!-- source: CN V2.7 p105; unit 734 -->

上記のログは、異常なdata2_p電圧検出、信号や不十分な振幅を示すものではありません。

<!-- source: CN V2.7 p105; unit 735 -->

```text
rk628-csi-v4l2 1-0051: clk det over cnt:10, reg_0x6654:0x403f0000
rk628-csi-v4l2 1-0051: Clock detection anomaly
rk628-csi-v4l2 1-0051: clock detected failed, cfg resistance manual!

rk628-csi-v4l2 1-0051: err, clk not stable, reg_0x6630:0x87000d,
reg_0x6608:0x110100
m00_b_rk628-csi 1-0051: hdmi rxphy power on failed
```

<!-- source: CN V2.7 p106; unit 736 -->

上記は、RK628D範囲外で異常な周波数検出を示します。 ソースHDMIRXは、これらの周波数をサポートしています:

<!-- source: CN V2.7 p106; unit 737 -->

```text
25175, 27000, 33750, 40000, 59400, 65000, 68250, 74250,
75000, 83500, 85500, 88750, 928125, 101000, 102250, 108000,
118800, 119000, 135000, 148500, 150000, 162000, 165000, 297000
```

<!-- source: CN V2.7 p106; unit 738 -->

#### 6.15.2 通常の HDMI RX 動作の確認 {#6152-verifying-normal-hdmi-rx-operation}

<!-- source: CN V2.7 p106; unit 739 -->

COMBRXPHY がロックした後、HDMI RX コントローラーはタイミングを通常どおり解析する必要があります。計算されたタイミングには小さな誤差が含まれる場合があり、多くの場合は 1 の差です。詳細なタイミングについては、CEA 規格を参照してください。

<!-- source: CN V2.7 p106; unit 740 -->

![元の技術的な図 — EN V2.3、p100](/docs/rockchip-rk628-porting/assets/en-p100-X525.webp)

*元の技術図: EN V2.3、p100.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
m00_b_rk628-csi rk628-csi: cnt_num:1000, tmds_cnt:3000, hs_cnt:15, vs_cnt:3667, hofs:192
m00_b_rk628-csi rk628-csi: SCDC_REGS1:0xffff0f00, act:1920x1080, total:2200x1125, fps:60,
m00_b_rk628-csi rk628-csi: hfp:88, hs:45, hbp:147, vfp:4, vs:5, vbp:36, interlace:0
m00_b_rk628-csi rk628-csi: rk628_csi_s_dv_timings: 1920x1080p60.0 (2200x1125)
m00_b_rk628-csi rk628-csi: enable_stream: disable
```

<!-- source: CN V2.7 p106; unit 741 -->

#### 6.15.3 サブ開発を開く際の権限の失敗 {#6153-permission-failure-opening-subdev}

<!-- source: CN V2.7 p106; unit 742 -->

![元の技術的な図 — EN V2.3、p100](/docs/rockchip-rk628-porting/assets/en-p100-X526.webp)

*元の技術図: EN V2.3、p100.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
D JNI     : JNI CAMERA CALL init
I HdmiInput-native: JNI OnLoad
I HdmiInput-native: Apk Version: V1.2
E HdmiInput-native: openDevice(91): open /dev/v4l-subdev2 failed,erro=Permission denied
D RockchipCamera2: remove fake pic button
D RockchipCamera2: recreateTextureview
D RockchipCamera2: textureView remove
D RockchipCamera2: onResume
```

<!-- source: CN V2.7 p106; unit 743 -->

/dev/v4l-subdev* がソース例で要求されるモード 666 を持っているかどうかを確認してください。 デバイスシェルから問い合わせる:

<!-- source: CN V2.7 p106; unit 744 -->

```text
rk3288:/ # cat /vendor/ueventd.rc | grep subdev
/dev/v4l-subdev*   0666 media   camera
```

<!-- source: CN V2.7 p106; unit 745 -->

ソース SDK にはすでにこのコミットが含まれています。存在しない場合は、device/rockchip/common/ で次の変更を適用します。

<!-- source: CN V2.7 p106; unit 746 -->

![元の技術的な図 — EN V2.3、p100](/docs/rockchip-rk628-porting/assets/en-p100-X527.webp)

*元の技術図: EN V2.3、p100.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
wendingxian@ubuntu:~/rk3288_9.0_int/device/rockchip/common$ git show
commit 17112e1430b0f10a88b57c73ad19203e58f0eeff (HEAD -> mid_9.0, rk/rk/rk33/mid/9.0/develop)
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Tue Apr 27 21:26:48 2021 +0800

    ueventd.rockchip.rc: modify the /dev/v4l-subdev* permission to 666

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: Id4848209fd983f7e525761f19c7f0420b9fee747

diff --git a/ueventd.rockchip.rc b/ueventd.rockchip.rc
index 1914490b..52935d49 100755
--- a/ueventd.rockchip.rc
+++ b/ueventd.rockchip.rc
@@ -178,7 +178,7 @@
 /dev/ovr0                0664   system     system
 
 #for rk_isp1
-/dev/v4l-subdev*         0660   media      camera
+/dev/v4l-subdev*         0666   media      camera

 /dev/video0             0660   media      camera
 /dev/video1             0660   media      camera
```

<!-- source: CN V2.7 p107; unit 747 -->

#### 6.15.4 信号が検出されない {#6154-signal-not-detected}

<!-- source: CN V2.7 p107; unit 748 -->

ステップ1。 HDMIプラグ/プラグがRK628シリアルコンソールログを生成しない場合、デットピンGPIO構成が間違っています。

<!-- source: CN V2.7 p107; unit 749 -->

ステップ2。 不完全な生成ログが生成されるが、プラグインがない場合、プラグイン - det-gpiosの極性が反転します。 インバーターで、GPIO_ACTIVE_LOWを使用します。 イベントを確認するには、静的なintデバッグを変更します。 静的intデバッグ = 3;rk628_csi_v4l2.cで。 正しいログはtx_5v_power_present:1のインサートとtx_5v_power_present:除去に0です。

<!-- source: CN V2.7 p107; unit 750 -->

ステップ 3. 挿入後に有効な信号が検出されない場合は、次のケースを調査してください。

<!-- source: CN V2.7 p107; unit 751 -->

ケース1:HPDを反転。HDMI入力コネクタは、出力するソースのHPDレベルが高いを受信する必要があります。インバータでは、RK628は、コネクターで高出力を生成するために低速駆動しなければなりません。 馬力出力反転を追加してください。 DTSで。

<!-- source: CN V2.7 p107; unit 752 -->

ケース 2: PHY がロックできない。 clk det のトラブルシューティングを参照してください。

<!-- source: CN V2.7 p107; unit 753 -->

ケース 3: 解像度がロックされない。 HDMIRX が許容範囲外のビットレートを検出する場合があります。

<!-- source: CN V2.7 p107; unit 754 -->

ケース4:解像度ロックが解除されるが、AVIは準備が整えません。 avi_rcv_rdyは信号ロック後に1になるはずです。 認識された解像度にもかかわらず、avi_rcv_rdy:0を繰り返して、構成されていない中断ピンを示すことができます。 中断設定を最初にチェックしてください。

<!-- source: CN V2.7 p107; unit 755 -->

```text
rk628d 1-0050: rk628_is_avi_ready PDEC_AVI_PB:0x10000840, avi_rcv_rdy:0
rk628d 1-0050: SCDC_REGS1:0x80000f00, act:1920x1080, total:2200x1125, fps:60,

pixclk:148500000
```

<!-- source: CN V2.7 p107; unit 756 -->

この条件でRK3288にキャプチャする際に、ソースレポートが断続的に分割された画像は、ArmSoMテストではありません。

<!-- source: CN V2.7 p107; unit 757 -->

#### 6.15.5 表示異常 {#6155-abnormal-display}

<!-- source: CN V2.7 p107; unit 758 -->

(1) 入力ソースが DVI モードを使用しているかどうかを確認します。 RK628D は DVI をサポートしていません。このログを調べます:

<!-- source: CN V2.7 p107; unit 759 -->

```text
rk628-csi-v4l2 1-0051: DVI mode detected
```

<!-- source: CN V2.7 p107; unit 760 -->

(2) ソースがHDCP暗号化を使用しているかどうかを確認します。もしそうなら、RK628 HDMIRX HDCPを有効にしてください。

<!-- source: CN V2.7 p107; unit 761 -->

#### 6.15.6 画像の半分しか表示されない {#6156-only-half-the-image-is-displayed}

<!-- source: CN V2.7 p107; unit 762 -->

原因は、RK3399、RK3568、RK3288などの古いシングルMIPIホストに接続された4K60 HDMIソースです。 RK628F / Hは4K60を左右半分に分割しますので、ホストは半分だけを受け取ります。 このシナリオでは、RK628D EDIDを使用して4K30にEDIDを制限します:

<!-- source: CN V2.7 p108; unit 763 -->

```text
diff --git a/drivers/media/i2c/rk628/rk628_csi_v4l2.c b/drivers/media/i2c/rk628/rk628_csi_v4l2.c
index 32182d4433605..36568f5a081e0 100644

--- a/drivers/media/i2c/rk628/rk628_csi_v4l2.c
+++ b/drivers/media/i2c/rk628/rk628_csi_v4l2.c
@@ -1347,7 +1347,7 @@ static void rk628_csi_initial_setup(struct v4l2_subdev *sd)
      def_edid.start_block = 0;
      def_edid.blocks = 2;
      if (csi->rk628->version >= RK628F_VERSION)
-          def_edid.edid = rk628f_edid_init_data;
+          def_edid.edid = edid_init_data;
      else
           def_edid.edid = edid_init_data;
      rk628_csi_s_edid(sd, &def_edid);
```

<!-- source: CN V2.7 p108; unit 764 -->

#### 6.15.7 キャプチャの失敗 {#6157-capture-failures}

<!-- source: CN V2.7 p108; unit 765 -->

(1) Android 9.0以降、Linux

<!-- source: CN V2.7 p108; unit 766 -->

Rockchip Android 9.0 以降または Linux でのキャプチャには v4l2-ctl を使用します。まず、media-ctl -d /dev/mediaX -p を実行します。ノードの番号付けはプラットフォームによって異なります。 CIF コントローラを無効にすると、メディア 0 が残ることがよくあります。 PHY1 に接続された RK3399 は media1 を使用する可能性があります。雲台カメラの構成を理解します。 RK628 ノードがトポロジに表示されない場合は、DTS を調べてください。トポロジ解像度が入力と異なる場合は、media-ctl を使用して一貫性を保って設定します。

<!-- source: CN V2.7 p108; unit 767 -->

次に、次を実行します。

<!-- source: CN V2.7 p108; unit 768 -->

```text
v4l2-ctl -d /dev/video0 --set-fmt-
video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=3`
```

<!-- source: CN V2.7 p108; unit 769 -->

連続した <<<<<<<<<< 出力は、通常、ドライバーの動作を意味する通常のキャプチャを示します。 永続的または断続的なエラーの場合:

<!-- source: CN V2.7 p108; unit 770 -->

```text
rkisp1: MIPI mis error:
```

<!-- source: CN V2.7 p108; unit 771 -->

原因はハードウェアであるかもしれません。HDMIの跡の枝およびインピーダンスの不一致のために点検して下さい。ある板は参照の回路図から、不在なシリーズ抵抗器を加えます;源は要求されなければ0オームを使用します。非ゼロの価値は断続的な間違いを引き起こします。実際のハードウェアおよび信号をRK628およびホスト間分析して下さい。

<!-- source: CN V2.7 p108; unit 772 -->

考えられる別のログは次のとおりです。

<!-- source: CN V2.7 p108; unit 773 -->

```text
rkisp-vir0: MIPI error: overflow: 0x00000001
```

<!-- source: CN V2.7 p108; unit 774 -->

このログは、ISPが4Kを受信したときにRK356X/RV11XXで発生することができます。 ソースは、RK628 + VICAPパスを推奨します。 このガイドのVICAP構成を参照してください。

<!-- source: CN V2.7 p108; unit 775 -->

SIZE_ERRORは、1080pとしてキャプチャされた720p入力などの不一致の解像度を示すかもしれません。 すべてのトポロジーの解像度とv4l2-ctlのキャプチャの解像度を確認してください。 ソースは、1080pでテストを開始することを推奨しています。

<!-- source: CN V2.7 p108; unit 776 -->

```text
rkisp1 ff910000.rkisp1: CIF_ISP_PIC_SIZE_ERROR
```

<!-- source: CN V2.7 p109; unit 777 -->

システムは通常、解決のために /dev/v4l-subdev2 をクエリしますが、media-ctl -p では代わりに /dev/v4l-subdev3 が表示される場合があります。

<!-- source: CN V2.7 p109; unit 778 -->

```text
 - entity 70: m00_b_rk628-csi rk628-csi (1 pad, 1 link)
       type V4L2 subdev subtype Sensor
       device node name /dev/v4l-subdev3

pad0: Source
   [fmt:UYVY2X8/1280x720]
   -> "rockchip-csi2-dphy0":0 []
```

<!-- source: CN V2.7 p109; unit 779 -->

すると、アプリケーションは解像度を検出できず、CIF_ISP_PIC_SIZE_ERRORを印刷することができません。 Androidアプリケーションのjni/native.cppを以下のように変更します。

<!-- source: CN V2.7 p109; unit 780 -->

```text
strcat(video_name, "/dev/v4l-subdev2");
```

<!-- source: CN V2.7 p109; unit 781 -->

次のように変更します。

<!-- source: CN V2.7 p109; unit 782 -->

```text
strcat(video_name, "/dev/v4l-subdev3");
```

<!-- source: CN V2.7 p109; unit 783 -->

(2) 4K でフレームなし

<!-- source: CN V2.7 p109; unit 784 -->

4Kはより高い周波数を使用していますので、信号の質の悪いことは責任があります。 RK3399 ISPはまたより高い時計を必要とします; 参照して下さい RK3399 ISP のオーバークロック設定方法。

<!-- source: CN V2.7 p109; unit 785 -->

#### 6.15.8 APK を開けない {#6158-apk-fails-to-open}

<!-- source: CN V2.7 p109; unit 786 -->

リリースされたパッチには、rkCamera2ソースが含まれています。たとえば、システムツリー内でビルドします。例えば、ルートに置き、APKディレクトリでmmmを実行します。クラッシュは、これらの原因を持つかもしれません:

<!-- source: CN V2.7 p109; unit 787 -->

(1) 依存関係ライブラリ

<!-- source: CN V2.7 p109; unit 788 -->

APK のみをインストールすると、以下が生成されます。

<!-- source: CN V2.7 p109; unit 789 -->

```text
AndroidRuntime: java.lang.UnsatisfiedLinkError: dlopen failed: library
"/system/lib64/libhdmiinput_jni.so" needed or dlopened by

"/apex/com.android.runtime/lib64/libnativeloader.so" is not accessible for
the namespace "classloader-namespace"
```

<!-- source: CN V2.7 p109; unit 790 -->

依存関係ライブラリがイメージに含まれるように、SDK でビルドしてパッケージ化します。

<!-- source: CN V2.7 p109; unit 791 -->

(2) ファイルのパーミッション

<!-- source: CN V2.7 p109; unit 792 -->

APK は、ioctl を介して RK628 ノードにアクセスします。

<!-- source: CN V2.7 p109; unit 793 -->

```text
HdmiInput-navtive: openDevice(113): open /dev/v4l-subdev2
failed,erro=Permission denied
```

<!-- source: CN V2.7 p109; unit 794 -->

まずファイルのアクセス許可を確認します。ソース パッチはモード 666 を設定します。APK はデバイス ノードにアクセスするため、ソースは SELinux が無効になっているかどうかも尋ねます。 getenforce を使用してその状態を検査します。これはソース デバッグ環境について説明したものであり、運用環境のセキュリティを弱めることを推奨するものではありません。

<!-- source: CN V2.7 p109; unit 795 -->

(3) 上位層の構成

<!-- source: CN V2.7 p109; unit 796 -->

以前のバージョンのAndroid 9.0以降、またはcam_board.xml用のcamera3_profiles.xmlを設定。 dupsys media.cameraを調べる; 未入力は、不在な構成を示す場合があります。

<!-- source: CN V2.7 p110; unit 797 -->

```text
$ dumpsys media.camera

== Service global info: ==


Number of camera devices: 1
Number of normal camera devices: 1
```

<!-- source: CN V2.7 p110; unit 798 -->

(4) カメラライブラリのクラッシュ

<!-- source: CN V2.7 p110; unit 799 -->

次のエラーは、間違ったカメラ名から生じる可能性があります。 getDataFromXmlFile は、ドライバーに一致しない名前を返します。

<!-- source: CN V2.7 p110; unit 800 -->

```text
09-29 04:43:30.673 405 405 W ServiceManagement: Waited one second for
android.hardware.camera.provider@2.4::ICameraProvider/legacy/0. Waiting

another...
09-29 04:43:31.673 405 405 W ServiceManagement: Waited one second for
android.hardware.camera.provider@2.4::ICameraProvider/legacy/0. Waiting
another...
...
09-29 04:43:31.904 1404 1404 F DEBUG : backtrace:
09-29 04:43:31.904 1404 1404 F DEBUG : #00 pc 0007214e
/vendor/lib/hw/camera.rk30board.so
(android::camera2::ChromeCameraProfiles::handleAndroidStaticMetadata(char const*,
char const**)+546)
09-29 04:43:31.904 1404 1404 F DEBUG : #01 pc 00007895 /system/lib/vndk-
28/libexpat.so (doContent+432)
09-29 04:43:31.905 1404 1404 F DEBUG : #02 pc 0000637b /system/lib/vndk-

28/libexpat.so (contentProcessor+40)
09-29 04:43:31.905 1404 1404 F DEBUG : #03 pc 00003825 /system/lib/vndk-
28/libexpat.so (XML_ParseBuffer+84)
09-29 04:43:31.905 1404 1404 F DEBUG : #04 pc 000711ad
/vendor/lib/hw/camera.rk30board.so
(android::camera2::CameraProfiles::getDataFromXmlFile()+148)
09-29 04:43:31.905 1404 1404 F DEBUG : #05 pc 00071e97
/vendor/lib/hw/camera.rk30board.so
(android::camera2::ChromeCameraProfiles::init()+86)
09-29 04:43:31.905 1404 1404 F DEBUG : #06 pc 000734c7
/vendor/lib/hw/camera.rk30board.so (android::camera2::PlatformData::init()+198)
09-29 04:43:31.905 1404 1404 F DEBUG : #07 pc 000cecb3

/vendor/lib/hw/camera.rk30board.so (initCameraHAL()+46)
...
```

<!-- source: CN V2.7 p110; unit 801 -->

V4L2 が必須 (Android 9.0 以降) の場合、camera3_profiles_rk3399.xml の name="rk628-csi" に名前を変更します。

<!-- source: CN V2.7 p110; unit 802 -->

```text
hardware/rockchip/camera
--- a/etc/camera/camera3_profiles_rk3399.xml
+++ b/etc/camera/camera3_profiles_rk3399.xml

@@ -769,7 +769,7 @@

 <!-- ******************PSL specific section end
**************************************************************-->
   </Profiles>
-  <Profiles cameraId="0" name="rk628-csi" moduleId="m00">
+  <Profiles cameraId="0" name="rk628-csi-v4l2" moduleId="m00">
```

<!-- source: CN V2.7 p111; unit 803 -->

(5) 権限が原因で APK がクラッシュする

<!-- source: CN V2.7 p111; unit 804 -->

この問題のログは通常、次のようになります。

<!-- source: CN V2.7 p111; unit 805 -->

V4L2 が必要な場合 (Android 9.0 以降)、rk628-csi の名前を rk628-csi-v4l2 に変更します。

<!-- source: CN V2.7 p111; unit 806 -->

```text
09-24 10:21:20.154 1552 1570 E AndroidRuntime: FATAL EXCEPTION: Thread-2
09-24 10:21:20.154 1552 1570 E AndroidRuntime: Process:

com.android.rockchip.camera2, PID: 1552
09-24 10:21:20.154 1552 1570 E AndroidRuntime: java.lang.IllegalStateException:
startRecording() called on an uninitialized AudioRecord.
09-24 10:21:20.154 1552 1570 E AndroidRuntime: at
android.media.AudioRecord.startRecording(AudioRecord.java:983)
09-24 10:21:20.154 1552 1570 E AndroidRuntime: at
com.android.rockchip.camera2.AudioStream$recordSound.run(AudioStream.java:199)
09-24 10:21:20.154 1552 1570 E AndroidRuntime: at
java.lang.Thread.run(Thread.java:764)
09-24 10:21:20.164 464 820 W ActivityManager: Force finishing activity
com.android.rockchip.camera2/.RockchipCamera2
09-24 10:21:20.183 1552 1552 D RockchipCamera2: onPause
```

<!-- source: CN V2.7 p111; unit 807 -->

この問題を解決するには、次のパッチを使用できます。

<!-- source: CN V2.7 p111; unit 808 -->

```text
packages/apps/rkCamera2
--- a/AndroidManifest.xml

+++ b/AndroidManifest.xml
@@ -4,7 +4,8 @@
   package="com.android.rockchip.camera2">

      <uses-permission android:name="android.permission.CAMERA" />
-     <uses-permission
android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
+     <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
/>
+     <uses-permission android:name="android.permission.RECORD_AUDIO" />
   <application
      android:allowBackup="true"
      android:icon="@mipmap/ic_launcher"

diff --git a/src/com/android/rockchip/camera2/RockchipCamera2.java b/src/com/android/rockchip/camera2/RockchipCamera2.java
index 9dc29b8..02ee104 100755
--- a/src/com/android/rockchip/camera2/RockchipCamera2.java
+++ b/src/com/android/rockchip/camera2/RockchipCamera2.java
@@ -100,9 +100,11 @@ public class RockchipCamera2 extends Activity {
      if (ActivityCompat.checkSelfPermission(this,
         Manifest.permission.CAMERA) != PackageManager.PERMISSION_GRANTED
         && ActivityCompat.checkSelfPermission(this,
-             Manifest.permission.WRITE_EXTERNAL_STORAGE) !=
PackageManager.PERMISSION_GRANTED) {
+             Manifest.permission.WRITE_EXTERNAL_STORAGE) !=

PackageManager.PERMISSION_GRANTED
+        && ActivityCompat.checkSelfPermission(this,
+             Manifest.permission.RECORD_AUDIO) !=
PackageManager.PERMISSION_GRANTED) {
         ActivityCompat.requestPermissions(RockchipCamera2.this,
-          new String[] { Manifest.permission.CAMERA,
Manifest.permission.WRITE_EXTERNAL_STORAGE },
+          new String[] { Manifest.permission.CAMERA,

Manifest.permission.WRITE_EXTERNAL_STORAGE, Manifest.permission.RECORD_AUDIO},
           REQUEST_CAMERA_PERMISSION);
         return;
      }
```

<!-- source: CN V2.7 p112; unit 809 -->

<!-- source: CN V2.7 p112; unit 810 -->

#### 6.15.9 DTS が rkcif に接続しますが、APK プレビューが失敗します {#6159-dts-connects-to-rkcif-but-apk-preview-fails}

<!-- source: CN V2.7 p112; unit 811 -->

RK356X では、Android 11 コードリリース R10/R11 で、DTS が RK628 を rkcif に接続し、フレームキャプチャーが機能しますが、APK プレビューは失敗します。R10 と R11 の cameraHAL コードはこのパイプラインをサポートしていないかもしれません。R9 には、この問題はソースによるとありません。以下の通り、それを診断して解決します。

<!-- source: CN V2.7 p112; unit 812 -->

(1) cameraHAL デバッグを有効にして下さい:

<!-- source: CN V2.7 p112; unit 813 -->

```text
setprop persist.vendor.camera.hal.debug 5
```

<!-- source: CN V2.7 p112; unit 814 -->

(2) APK を開くのに失敗したときに logcat をキャプチャします。関連するログ エントリは次のとおりです。

<!-- source: CN V2.7 p112; unit 815 -->

![元の技術的な図 — EN V2.3、p107](/docs/rockchip-rk628-porting/assets/en-p107-X551.webp)

*元の技術図: EN V2.3、p107.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:rockchip-csi2-dphy0, srcPad:1, sinkName:none, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:1, sinkName:none, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:2, sinkName:rkisp_rawwr0, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:4, sinkName:rkisp_rawwr2, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:5, sinkName:rkisp_rawwr3, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addFormatParams, entityName:none, width:1920, height:1080, pad:0, format:0x2006:V4L2_MBUS_FMT_UYVY8_2X8, field:0
I RkCamera: <HAL> RKISP2GraphConfig: @addSelectionParams, width:1920, height:1080, left:0, top:0, target:0, pad:0, entityName:none
I RkCamera: <HAL> RKISP2GraphConfig: @addSelectionParams, width:1920, height:1080, left:0, top:0, target:0, pad:2, entityName:none
I RkCamera: <HAL> RKISP2GraphConfig: @addFormatParams, entityName:none, width:1920, height:1080, pad:2, format:0x2008:V4L2_MBUS_FMT_YUYV8_2X8, field:0
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:3, sinkName:none, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:0, sinkName:none, sinkPad:1, enable:1, flags:1
D RkCamera: <HAL> RKISP2GraphConfig: @ isNeedPathCrop : stream ratios: 1.777778
D RkCamera: <HAL> RKISP2GraphConfig: @ isNeedPathCrop : mp_need_crop 1, sp_need_crop 0, sp_enabled 0
D RkCamera: <HAL> RKISP2GraphConfig: @ calc_crop : src_ratio:1.777778, dst_ratio:1.777778, src(1920x1080), dst(1920x1080)
I RkCamera: <HAL> RKISP2GraphConfig: @addSelectionVideoParams, width:1920, height:1080, left:0, top:0, target:0, type:1, flags:0 entityName:none
I RkCamera: <HAL> RKISP2GraphConfig: @addFormatParams, entityName:none, width:1920, height:1080, pad:0, format:0x3231564e:V4L2_PIX_FMT_NV12, field:0
I RkCamera: <HAL> RKISP2GraphConfig: @addLinkParams, srcName:none, srcPad:2, sinkName:none, sinkPad:0, enable:1, flags:1
I RkCamera: <HAL> RKISP2GraphConfig: @getImguMediaCtlConfig : No need for selfPath
```

<!-- source: CN V2.7 p112; unit 816 -->

上記のログが表示された場合、cameraHALはデフォルトでrkispに対応するパイプラインを設定しましたが、DTSはrkcifに設定します。 ソースは、ameraHALとしてcameraHALをここにスペルします。

<!-- source: CN V2.7 p112; unit 817 -->

(3) 解決策

<!-- source: CN V2.7 p112; unit 818 -->

ハードウェア/ロックチップ/カメラに次の変更を追加します。

<!-- source: CN V2.7 p112; unit 819 -->

```text
diff --git a/psl/rkisp2/RKISP2GraphConfig.cpp b/psl/rkisp2/RKISP2GraphConfig.cpp
index 2a5fa5a..3d2409c 100755
--- a/psl/rkisp2/RKISP2GraphConfig.cpp

+++ b/psl/rkisp2/RKISP2GraphConfig.cpp
@@ -76,6 +76,7 @@ const string MEDIACTL_POSTVIEWNAME = "postview";

 const string MEDIACTL_STATNAME = "rkisp1-statistics";
 const string MEDIACTL_VIDEONAME_CIF = "stream_cif_dvp_id0";
+const string MEDIACTL_VIDEONAME_CIF_MIPI_ID0 = "stream_cif_mipi_id0";

 RKISP2GraphConfig::RKISP2GraphConfig() :
      mManager(nullptr),
@@ -2620,6 +2621,13 @@ status_t RKISP2GraphConfig::getImguMediaCtlConfig(int32_t
cameraId,
            addLinkParams("rkisp-isp-subdev", 2, "rkisp_mainpath", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);

            addLinkParams("rkisp-isp-subdev", 2, "rkisp_selfpath", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
         }
+     } else if(mipName2.find("mipi") != std::string::npos) {
+        addLinkParams(mipName, mipSrcPad, mipName2, csiSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);

+        addLinkParams(mipName2, 1, "stream_cif_mipi_id0", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 2, "stream_cif_mipi_id1", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 3, "stream_cif_mipi_id2", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        addLinkParams(mipName2, 4, "stream_cif_mipi_id3", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
+        mSensorLinkedToCIF = true;
      } else {
         addLinkParams(mipName, mipSrcPad, csiName, csiSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);

         addLinkParams(csiName, csiSrcPad, IspName, ispSinkPad, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
@@ -2628,6 +2636,12 @@ status_t RKISP2GraphConfig::getImguMediaCtlConfig(int32_t
cameraId,
         addLinkParams(csiName, 5, "rkisp_rawwr3", 0, 1,
MEDIA_LNK_FL_ENABLED, mediaCtlConfig);
      }
   }
+  if(mSensorLinkedToCIF){
+     addImguVideoNode(IMGU_NODE_VIDEO, MEDIACTL_VIDEONAME_CIF_MIPI_ID0,
mediaCtlConfig);
+     addFormatParams(MEDIACTL_VIDEONAME_CIF_MIPI_ID0, mCurSensorFormat.width,
mCurSensorFormat.height,

+           0, V4L2_PIX_FMT_NV12, 0, 0, mediaCtlConfig);
+     return OK;
+  }
   // isp input pad format and selection config
   addFormatParams(IspName, ispInWidth, ispInHeight, ispSinkPad, ispInFormat,
0, 0, mediaCtlConfig);
   addSelectionParams(IspName, ispInWidth, ispInHeight, 0, 0,
V4L2_SEL_TGT_CROP, ispSinkPad, mediaCtlConfig);
```

<!-- source: CN V2.7 p113; unit 820 -->

<!-- source: CN V2.7 p113; unit 821 -->

#### 6.15.10 作動RK628 GPIOs {#61510-operating-rk628-gpios}

<!-- source: CN V2.7 p113; unit 822 -->

GPIO 制御が必要な点で GPIO インターフェイスを直接呼び出します。このインターフェースには、IOMUX 選択、GPIO 方向、出力レベルの構成が含まれます。例えば、次の操作では、I2C_SDA_HDMI と I2C_SCL_HDMI を GPIO として設定します。

<!-- source: CN V2.7 p113; unit 823 -->

```text
rk628_gpio_direction_output(rk628, GPIO1_B1, GPIO_REG_HIGH);
rk628_gpio_direction_output(rk628, GPIO1_B2, GPIO_REG_HIGH)；
```

<!-- source: CN V2.7 p113; unit 824 -->

元の関数を復元するには、次のインターフェイスを呼び出します。

<!-- source: CN V2.7 p113; unit 825 -->

```text
rk628_pinctrl_set_mux(rk628, GPIO1_B1, DDCM0SDARX);
rk628_pinctrl_set_mux(rk628, GPIO1_B2, DDCM0SCLRX)；
```

<!-- source: CN V2.7 p114; unit 826 -->

#### 6.15.11 サウンドカードの登録失敗 {#61511-sound-card-registration-failure}

<!-- source: CN V2.7 p114; unit 827 -->

次の例では、システム起動後に hdmiin サウンド カードが見つかりません。

<!-- source: CN V2.7 p114; unit 828 -->

```text
# cat /proc/asound/cards
 1 [rockchiphdmiin ]: rockchip_hdmiin - rockchip,hdmiin
                rockchip,hdmiin
```

<!-- source: CN V2.7 p114; unit 829 -->

まず、サウンド カードが依存する soc dai デバイスと codec dai デバイスが正常にロードされているかどうかを確認します。

<!-- source: CN V2.7 p114; unit 830 -->

```text
rk3399:/ # cat /sys/kernel/debug/asoc/components
...
dummy-codec

ff8a0000.i2s
ff8a0000.i2s
ff880000.i2s
ff880000.i2s
...
rk3399:/ # cat /sys/kernel/debug/asoc/dais
...
ff8a0000.i2s
ff880000.i2s
dummy-codec
....
```

<!-- source: CN V2.7 p114; unit 831 -->

これらのノードのロードに失敗した場合は、defconfig と DTS を確認してください。

<!-- source: CN V2.7 p114; unit 832 -->

soc dai と codec dai の両方の登録が成功しても、サウンドカードが登録されない場合は、DMA リソースが不足している可能性があります。原資料では、特に RK3399 でこの事象が多いと説明されています。カーネル 4.19 以降では、対処として i2s ノードに次のプロパティを追加します。

<!-- source: CN V2.7 p114; unit 833 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3399.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399.dtsi

@@ -1788,6 +1788,7 @@
           clocks = <&cru SCLK_I2S2_8CH>, <&cru HCLK_I2S2_8CH>;
           resets = <&cru SRST_I2S2_8CH>, <&cru SRST_H_I2S2_8CH>;
           reset-names = "reset-m", "reset-h";
+          rockchip,capture-only;
           power-domains = <&power RK3399_PD_SDIOAUDIO>;
           status = "disabled";
```

<!-- source: CN V2.7 p114; unit 834 -->

## 7. . 共通の条件 {#7-common-requirements}

<!-- source: CN V2.7 p114; unit 835 -->

### 7.1 別の SoC によって供給される RK628 24M の時計の構成 {#71-configuring-an-rk628-24m-clock-supplied-by-another-soc}

<!-- source: CN V2.7 p114; unit 836 -->

次の例では、いくつかの Rockchip ホスト SoC の構成について説明します。これらの DTS 例で構成されているすべてのクロックは、コード内で有効になっていると想定されています。これらが有効になっていない場合、起動後に 24M クロックがオフになり、I2C 通信障害が発生します。

<!-- source: CN V2.7 p115; unit 837 -->

#### 7.1.1 RK3399 に 24M サポートを追加する {#711-adding-24m-support-on-rk3399}

<!-- source: CN V2.7 p115; unit 838 -->

(1) rk628 DTS の次の設定を参照します。

<!-- source: CN V2.7 p115; unit 839 -->

```text
pinctrl-names = "default";
pinctrl-0 = <&rk628_rst>, <&clk_testout2>;
assigned-clocks = <&cru SCLK_TESTCLKOUT2>;

assigned-clock-rates = <24000000>;
clocks = <&cru SCLK_TESTCLKOUT2>;
clock-names = "soc_24M";
```

<!-- source: CN V2.7 p115; unit 840 -->

(2) 実際のハードウェア接続に従って、I/O ピンの PINCTRL 構成を追加します。

<!-- source: CN V2.7 p115; unit 841 -->

```text
&pinctrl {
      test {
           clk_testout2: clk_testout2 {

           rockchip,pins = <0 8 RK_FUNC_3 &pcfg_pull_none>;
      };
};
```

<!-- source: CN V2.7 p115; unit 842 -->

#### 7.1.2 RK3288 に 24M サポートを追加する {#712-adding-24m-support-on-rk3288}

<!-- source: CN V2.7 p115; unit 843 -->

(1) rk628 DTS の次の設定を参照します。

<!-- source: CN V2.7 p115; unit 844 -->

```text
pinctrl-names = "default";
pinctrl-0 = <&test_clkout>;
assigned-clocks = <&cru SCLK_TESTOUT_SRC>;

assigned-clock-parents = <&xin24m>;
clocks = <&cru SCLK_TESTOUT>;
clock-names = "soc_24M";
```

<!-- source: CN V2.7 p115; unit 845 -->

(2) 実際のハードウェア接続に従って、I/O ピンの PINCTRL 構成を追加します。

<!-- source: CN V2.7 p115; unit 846 -->

```text
&pinctrl {
      test {
           test_clkout: test-clkout {

                 rockchip,pins = <0 17 RK_FUNC_1 &pcfg_pull_none>;
           };
      };
};
```

<!-- source: CN V2.7 p115; unit 847 -->

#### 7.1.3 RK356X に 24M サポートを追加する {#713-adding-24m-support-on-rk356x}

<!-- source: CN V2.7 p115; unit 848 -->

RK356X には、REF_CLKOUT (clk_wifi/gpio0_a0)、CAM_CLKOUT1 (clk_cam1_out/gpio4_b0)、ETH_REFCLK_25M_M0 (clk_mac1_out/gpio3_b0) など、24 MHz を出力できるピンがいくつかあります。次の例では clk_wifi を使用します。

<!-- source: CN V2.7 p115; unit 849 -->

(1) rk628 DTS の次の設定を参照します。

<!-- source: CN V2.7 p115; unit 850 -->

```text

&i2c2_rk628 {
   pinctrl-names = "default";
   pinctrl-0 = <&rk628_reset &refclk_pins>;

   assigned-clocks = <&pmucru CLK_WIFI>;
   assigned-clock-rates = <24000000>;
   clocks = <&pmucru CLK_WIFI>;
   clock-names = "soc_24M";
};

&pinctrl {
   rk628 {
      rk628_reset: rk628-reset {
         rockchip,pins = <2 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;
      };
   };

};
```

<!-- source: CN V2.7 p116; unit 851 -->

<!-- source: CN V2.7 p116; unit 852 -->

(2) 以下の構成は、rk3568-pinctrl.dtsi ですでに提供されています。

<!-- source: CN V2.7 p116; unit 853 -->

```text
&pinctrl {
   ......

   refclk {
      /omit-if-no-ref/
      refclk_pins: refclk-pins {
         rockchip,pins =
           /* refclk_ou */
           <0 RK_PA0 1 &pcfg_pull_none>;
      };
   };
   ......
};
```

<!-- source: CN V2.7 p116; unit 854 -->

ここにリストされていない Rockchip チップの 24M クロック構成については、Rockchip_Develop_Guide_Gpio_Output_Clocks_CN.pdf を参照してください。

<!-- source: CN V2.7 p116; unit 855 -->

### 7.2 デュアル RK628 サポート {#72-dual-rk628-support}

<!-- source: CN V2.7 p116; unit 856 -->

#### .2.1 HDMI2CSI + HDMI2CSIサポート {#721-hdmi2csi--hdmi2csi-support}

<!-- source: CN V2.7 p116; unit 857 -->

##### 7.2.1.1 重要な考慮事項 {#7211-important-considerations}

<!-- source: CN V2.7 p116; unit 858 -->

(1) 2つのRK628装置は二重カメラの組み立てに同様に作動します。同時に作動するRK628装置のために、ホストは2つの入力を同時処理する2つのISPのコントローラーを、RK3399で支えなければなりません。

<!-- source: CN V2.7 p116; unit 859 -->

<!-- source: CN V2.7 p116; unit 860 -->

(2) ハードウェア設計では、2つのRK628装置を異なるI2Cバスに接続するか、異なるI2Cアドレスで同じI2Cバスに接続します。

<!-- source: CN V2.7 p116; unit 861 -->

<!-- source: CN V2.7 p116; unit 862 -->

(3) DTS の設定は、ハードウェア設計に一致しなければなりません。特に RK628 が mipi_phy_rx0 や mipi_phy_tx1rx1 に接続されているかどうかは、DTS 設定にも反映されなければなりません。

<!-- source: CN V2.7 p116; unit 863 -->

<!-- source: CN V2.7 p116; unit 864 -->

(4) HDMI2CSI 用の 2 つの RK628 デバイスを使用する場合、その RESET および INT 制御 I/O は共有されてはならない。それ以外の動作は異常である。

<!-- source: CN V2.7 p116; unit 865 -->

<!-- source: CN V2.7 p117; unit 866 -->

##### 7.2.1.2 カーネル DTS 構成 {#7212-kernel-dts-configuration}

<!-- source: CN V2.7 p117; unit 867 -->

次の例では、RK3399 上で 2 つの RK628 デバイスを構成します。

<!-- source: CN V2.7 p117; unit 868 -->

(1) rk628 → mipi_dphy_rx0 -> rkisp1_0: 最初のパスはインデックス0で、バックにセットを直面している。

<!-- source: CN V2.7 p117; unit 869 -->

```text
&i2c1 {
   status = "okay";


   rk628_csi_v4l2: rk628_csi_v4l2@50 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      //clocks = <&ext_cam_clk>;
      //clock-names = "xvclk";

      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;
      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;

      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
           remote-endpoint = <&hdmi2mipi_in>;
           data-lanes = <1 2 3 4>;
         };
      };
   };

};

&mipi_dphy_rx0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;


         hdmi2mipi_in: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&rk628_out>;
           data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;


         dphy_rx0_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&isp0_mipi_in>;
         };
      };
   };
};

&rkisp1_0 {
   status = "okay";


   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp0_mipi_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dphy_rx0_out>;
      };
   };
};
```

<!-- source: CN V2.7 p118; unit 870 -->

<!-- source: CN V2.7 p118; unit 871 -->

(2) rk628 → mipi_dphy_tx1rx1 → rkisp1_1: 2番目のパスはインデックス1で、フロントにセットされた直面している。

<!-- source: CN V2.7 p118; unit 872 -->

```text
&i2c4 {
   status = "okay";


   rk628_csi_v4l2_1: rk628_csi_v4l2_1@50 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      //clocks = <&ext_cam_clk>;
      //clock-names = "xvclk";

      interrupt-parent = <&gpio3>;
      interrupts = <12 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq1>;
      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;
      reset-gpios = <&gpio4 RK_PD3 GPIO_ACTIVE_LOW>;

      plugin-det-gpios = <&gpio0 RK_PD7 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <1>;
      rockchip,camera-module-facing = "front";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out1: endpoint {
           remote-endpoint = <&hdmi2mipi_in1>;
           data-lanes = <1 2 3 4>;
         };
      };
   };
};

&mipi_dphy_tx1rx1 {

   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         hdmi2mipi_in1: endpoint@1 {

           reg = <1>;
           remote-endpoint = <&rk628_out1>;
           data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         dphy_tx1rx1_out: endpoint@0 {
           reg = <0>;

           remote-endpoint = <&isp1_mipi_in>;
         };
      };
   };
};

&rkisp1_1 {
   status = "okay";

   port {
      #address-cells = <1>;
      #size-cells = <0>;


      isp1_mipi_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dphy_tx1rx1_out>;
      };
   };
};
```

<!-- source: CN V2.7 p119; unit 873 -->

<!-- source: CN V2.7 p119; unit 874 -->

##### 7.2.1.3 Android の設定 {#7213-android-configuration}

<!-- source: CN V2.7 p119; unit 875 -->

(1) camera3_profiles.xmlの設定のノート:

<!-- source: CN V2.7 p119; unit 876 -->

moduleIdはDTSのインデックスに一致しなければなりません。

<!-- source: CN V2.7 p119; unit 877 -->

最初RK628:

<!-- source: CN V2.7 p120; unit 878 -->

![元の技術的な図 — EN V2.3、p115](/docs/rockchip-rk628-porting/assets/en-p115-X581.webp)

*元の技術図: EN V2.3、p115.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
</Profiles>
<Profiles cameraId="0" name="rk628-csi" moduleId="m00">
    <Supported_hardware>
        <hwType value="SUPPORTED_HW_RKISP1"/>
    </Supported_hardware>
```

<!-- source: CN V2.7 p120; unit 879 -->

第2 RK628:

<!-- source: CN V2.7 p120; unit 880 -->

![元の技術的な図 — EN V2.3、p115](/docs/rockchip-rk628-porting/assets/en-p115-X582.webp)

*元の技術図: EN V2.3、p115.*

完全に表示されるスクリーンショット テキストの編集可能な転写。トリミングされたエッジ文字は再構築されません。フラグメントは必ずしもスタンドアロンの実行可能サンプルであるとは限りません。

```text
</Profiles>
<Profiles cameraId="1" name="rk628-csi" moduleId="m01">
    <Supported_hardware>
        <hwType value="SUPPORTED_HW_RKISP1"/>
    </Supported_hardware>
```

<!-- source: CN V2.7 p120; unit 881 -->

(2) RK628 デバイスを同時に使用するため、SDK/hardware/rockchip/camera で次の変更を加えることによって cameraHAL サポートを追加します。

<!-- source: CN V2.7 p120; unit 882 -->

<!-- source: CN V2.7 p120; unit 883 -->

```text
diff --git a/common/platformdata/PlatformData.cpp b/common/platformdata/PlatformData.cpp

index 36d2ac9..d3fcb4b 100755
--- a/common/platformdata/PlatformData.cpp
+++ b/common/platformdata/PlatformData.cpp
@@ -1047,7 +1047,7 @@ CameraHWInfo::CameraHWInfo() :
   mProductName = "<not_set>";
   mManufacturerName = "<not set>";
   mCameraDeviceAPIVersion = CAMERA_DEVICE_API_VERSION_3_3;
-  mSupportDualVideo = false;
+  mSupportDualVideo = true;
   mSupportExtendedMakernote = false;
   mSupportFullColorRange = true;
   mSupportIPUAcceleration = false;
```

<!-- source: CN V2.7 p120; unit 884 -->

#### 7.2.2 HDMI2CSI + HDMI2DSIサポート {#722-hdmi2csi--hdmi2dsi-support}

<!-- source: CN V2.7 p120; unit 885 -->

##### 7.2.2.1 カーネル DTS 構成 {#7221-kernel-dts-configuration}

<!-- source: CN V2.7 p120; unit 886 -->

HDMI2CSI + HDMI2DSIの組み合わせでは、RK628はカメラフレームワークを介してホストに接続します。一方、RK628はディスプレイに接続します。 次の例では、RK3399を使用します。

<!-- source: CN V2.7 p120; unit 887 -->

(1) HDMI2CSIの設定

<!-- source: CN V2.7 p120; unit 888 -->

rk628 -> mipi_phy_rx0 -> rkisp1_0 または rk628 -> mipi_dphy_tx1rx1 -> rkisp1_1 を使用してください。 例は、rkisp1_0 に接続します。

<!-- source: CN V2.7 p120; unit 889 -->

```text
&i2c1 {
   status = "okay";


   rk628_csi_v4l2: rk628_csi_v4l2@50 {
      compatible = "rockchip,rk628-csi-v4l2";
      reg = <0x50>;
      //clocks = <&ext_cam_clk>;
      //clock-names = "xvclk";

      interrupt-parent = <&gpio4>;
      interrupts = <16 IRQ_TYPE_LEVEL_LOW>;
      pinctrl-names = "default";
      pinctrl-0 = <&rk628_irq>;
      //power-gpios = <&gpio0 RK_PD5 GPIO_ACTIVE_HIGH>;

      reset-gpios = <&gpio4 RK_PD2 GPIO_ACTIVE_LOW>;
      plugin-det-gpios = <&gpio0 RK_PD6 GPIO_ACTIVE_LOW>;
      rockchip,camera-module-index = <0>;
      rockchip,camera-module-facing = "back";
      rockchip,camera-module-name = "RK628-CSI";
      rockchip,camera-module-lens-name = "NC";
      port {
         rk628_out: endpoint {
            remote-endpoint = <&hdmi2mipi_in>;
            data-lanes = <1 2 3 4>;
         };
      };

   };
};

&mipi_dphy_rx0 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;

         #size-cells = <0>;

         hdmi2mipi_in: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&rk628_out>;
            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;
         #address-cells = <1>;

         #size-cells = <0>;

         dphy_rx0_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&isp0_mipi_in>;
         };
      };
   };
};

&rkisp1_0 {
   status = "okay";


   port {
      #address-cells = <1>;
      #size-cells = <0>;
      isp0_mipi_in: endpoint@0 {
         reg = <0>;

         remote-endpoint = <&dphy_rx0_out>;
      };
   };
};
```

<!-- source: CN V2.7 p121; unit 890 -->

<!-- source: CN V2.7 p122; unit 891 -->

<!-- source: CN V2.7 p122; unit 892 -->

(2) HDMI2DSI の設定

<!-- source: CN V2.7 p122; unit 893 -->

セクション 2.4.5 の HDMI2DSI 変換構成に直接参照してください。

<!-- source: CN V2.7 p122; unit 894 -->

##### 7.2.2.2 Android の設定 {#7222-android-configuration}

<!-- source: CN V2.7 p122; unit 895 -->

(1) HDMI2CSI:単一のRK628 HDMI2CSIパスの構成に続いて、camera3_profiles.xmlを正しく構成して下さい。

<!-- source: CN V2.7 p122; unit 896 -->

(2) HDMI2DSI:Android側の設定は必要ありません。

{% endraw %}

