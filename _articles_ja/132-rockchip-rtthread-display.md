---
title: RockchipRTスレッド表示ガイド:VOP、パネル、部分的リフレッシュとカラーキー
description: 'Rockchip RT スレッド表示ガイド: VOP、パネル、部分的リフレッシュとカラーキー — V1.4.0'
excerpt: RockchipRTスレッド表示ガイド:VOP、パネル、部分的リフレッシュとカラーキー
translation_key: 132-rockchip-rtthread-display
slug: 132-rockchip-rtthread-display
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- ArmSoM
- Rockchip
- RTスレッド
- VOP
- MIPI
- LCD
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRTスレッド表示ガイド:VOP、パネル、部分的リフレッシュとカラーキー

中国のRK-KF-YF-105 V1.4.0からの完全な技術的な内容。 ソースプラットフォームのバージョンは以下に記載されています。 これは、RTスレッドドライバガイドではなく、Linux DRM構成です。 ArmSoM使用前に、正確なSoC、RTスレッドBSP / HAL、VOP、インターフェイス、パネルモデル、タイミング、電源を確認します。 特定のボードの組み合わせが確認されていません:プラットフォーム参照、ユニバーサルボードサポートではありません。 英語PDFはありません。 すべての4つの言語は、中国語の16ソースを使用して、スクリーンショットを編集することはできません。 ソース/テキストは、追加のテキストを編集することはできません。

| SoC | RTスレッド |
| --- | --- |
| RK2108 | lts-v3.1.xの特長 |
| RK3308 | ルーツv4.1.x |
| RV1109/RV1126 | lts-v3.1.xの特長 |
| RV1103/RV1106 | ルーツv4.1.x |
| RK2118 | ルーツv4.1.x |
| RK3506 | ルーツv4.1.x |

> ソースの問題は保持されます: VOPファイルテーブルは、`dsp/rockchip-common/...`を書き込みます, 他のパスは、bspを使用します. 色-matrix画像の乗算順序といくつかの固定ポイント値 (0.0691〜0x05に, 0.0880から0x08) 0x80で指定された乗算と一致しません; 値は変更されません。セクション6.4は、 "パルス"と言う間、hsync/vsync “porch”を呼び出します; MIPIクロックユニットはMbpsのまま. セクション4構造は、セクション7で使用されているすべてのフィールドをリストしません。 画像の初期化配列は、期限切れです。 行方不明やコマンドが発明されていません。 元のYUVY422のスペルが保持されます。 実際のHALに対して検証し、初期化値を使用する前にパネル仕様を登録します。

[ArmSoM Docs](https://docs.armsom.org/)・[RT-Thread](https://github.com/RT-Thread/rt-thread)

## 1. . プロフィール {#1-overview}

Rockchip RT-Thread ディスプレイドライバは、RT-Thread IO デバイス駆動モデルを使用して OS で LCD ドライバーを登録し、LittlevGL などのGUI アプリケーションをサポートしています。表示ハードウェアを利用するには、拡張インターフェイスは多層構成、色影響調整、ポストスケーリング、MIPI スイッチのサポートを追加します。

### 1.1 基本コンセプト {#11-basic-concepts}

CRTC: SoC VOPモジュール(一部文書のLCDCとも呼ばれる)の表示制御回路抽象化。

平面:VOP/LCDCの内部の勝利層の抽象化。

エンコーダ/コネクタ:RGB、LVDS、DSI、eDP、HDMIなどのディスプレイ出力のソフトウェア抽象化。

パネル:LCD、HDMIおよび他の表示装置の抽象化。

### 1.2 表示パイプライン {#12-display-pipeline}

RK2108

![RK2108の表示パイプライン](/docs/rockchip-rtthread-display/assets/cn-p004-figure-01.webp)

*RK2108の表示パイプライン*

他のプラットフォームでは、Rockchip_Developer_Guide_DRM_Display_Driver_CN で表示パイプラインの説明を参照してください。

## 2. . ソフトウェアアーキテクチャ {#2-software-architecture}

![ソフトウェアアーキテクチャの表示](/docs/rockchip-rtthread-display/assets/cn-p005-figure-01.webp)

*ディスプレイソフトウェアアーキテクチャ*

### 2.1 ドライバレイヤーファイル {#21-driver-layer-files}

| ドライバー | ファイル | 説明 |
| --- | --- | --- |
| コアコア | bsp/rockchip-common/drivers/drv_display.c | RT-Thread ディスプレイフレームワーク: 表示ドライバを登録し、表示モジュールをロードし、アプリケーションとドライバーを接続し、すべての表示モジュールを管理します。 |
| VOP | bsp/rockchip-common/drivers/drv_vop.c dsp/rockchip-common/drivers/drv_vop.h | VOP ディスプレイモジュールドライバ |
| DSI | bsp/rockchip-common/drivers/drv_dsi.c bsp/rockchip-common/drivers/drv_dsi.h | DSI/DPHY ディスプレイモジュールドライバ |
| PANEL | bsp/rockchip-common/drivers/drv_panel.c bsp/rockchip-common/drivers/drv_panel_cfg.h | パネルドライバーは、初期化コマンド、タイミング、パワーマネジメントなどのパネル操作を抽象化します。 |

### 2.2 HAL層ファイル {#22-hal-layer-files}

| ドライバー | ファイル | 説明 |
| --- | --- | --- |
| コアコア | bsp/rockchip-common/hal/lib/hal/inc/hal_display.h | 基本的な表示データ構造の定義 |
| VOP | bsp/rockchip-common/hal/lib/hal/src/hal_vop.c bsp/rockchip-common/hal/lib/hal/inc/hal_vop.h | VOPハードウェア機能 |
| DSI | bsp/rockchip-common/hal/lib/hal/src/hal_dsi.c bsp/rockchip-common/hal/lib/hal/inc/hal_dsi.h | DSI/DPHY ハードウェア機能 |

## 3. . 共通のインターフェイス {#3-common-interfaces}

RT-Thread GUI アプリケーションは、Linux IOCTL と同様に、制御操作でドライバーと相互作用します。拡張制御には、以下が含まれます。

| パラメータ | 説明 |
| --- | --- |
| RK_DISPLAY_CTRL_ENABLE | ディスプレイデバイスを有効にします |
| RK_DISPLAY_CTRL_DISABLE | ディスプレイデバイスを無効化 |
| RK_DISPLAY_CTRL_SET_PLANE | 指定したレイヤーを設定する |
| RK_DISPLAY_CTRL_SET_SCALE | ポストスケーリングの設定 |
| RK_DISPLAY_CTRL_LOAD_LUT | bpp の検索テーブルの設定 |
| RK_DISPLAY_CTRL_SET_COLOR_MATRIX | カラーコンバージョン行列の設定 |
| RK_DISPLAY_CTRL_SET_GAMMA_COE | ガンマ係数を設定する |
| RK_DISPLAY_CTRL_SET_BCSH | BCSH 係数を明るさ、コントラスト、彩度、色相に設定します。 |
| RK_DISPLAY_CTRL_SET_POST_CLIP | クリップ係数の設定 |
| RK_DISPLAY_CTRL_MIPI_SWITCH | MIPIスイッチパスを切り替える |

| パラメータ | 説明 |
| --- | --- |
| RK_DISPLAY_CTRL_COMMIT | 更新表示設定 |

## 4. . 主要データ構造 {#4-key-data-structures}

### 4.1 struct display_state {#41-struct-display_state}

中央ディスプレイ・ドライバ構造にはRTTデバイスとgraphic_info構造とRockchipハードウェアの抽象が含まれます。

| パラメータ | 説明 |
| --- | --- |
| struct rt_device_graphic_info graphic_info | RTT表示装置情報構造 |
| struct rt_device 液晶 | LCD 装置の構造 |
| uint32_t *rtt_framebuffer | RTTフレームバッファアドレス |
| struct crtc_state crtc_state | RockchipVOPディスプレイコントローラ |
| struct connector_state conn_state | RockchipMIPI DSIディスプレイ変換モジュール |
| struct panel_state panel_state | パネルの初期化コマンド、電源および関連情報 |
| DISPLAY_MODE_INFOモードを指示して下さい | スキャンタイミングやパネル情報 |

### 4.2 struct crtc_state {#42-struct-crtc_state}

次のメインフィールドで、RockchipプロセッサVOPモジュールを記述します。

| パラメータ | 説明 |
| --- | --- |
| struct VOP_REG *hw_base | VOP の登録基地アドレス |
| 制約はrockchip_crtc_funcs *funcsを指示します | 基本的なVOP操作を実行している関数ポインター |
| struct CRTC_WIN_STATE win_state | WIN層構造 |
| struct VOP_POST_SCALE_INFO post_scale | 投稿のスケーリング情報 |
| uint8_t irqnoの特長 | VOP割込み回数 |
| uint8_t power_state | 電力状態 |

### 4.3 struct CRTC_WIN_STATE {#43-struct-crtc_win_state}

Rockchip VOP モジュールのWINレイヤーを記述します。

| パラメータ | 説明 |
| --- | --- |
| ボル winEn | 層は有効にします: 0 オフ、1 オン |
| uint8_t winId | 層の選択: 0,1,2 平均 win0,win1,win2 |
| uint8_t zposの特長 | 層 Z の発注: 底から上への 0,1,2 |
| uint8_tフォーマット | フォーマット; rt-thread/include/rtdef.hで利用可能な値 |
| uint32_t yrgbAddr | YUVのRGBXアドレスまたはYコンポーネントアドレス |
| uint32_t cbcrAddr | YUV UV コンポーネントアドレス |
| uint16_t xVir | バーチャル幅;4Byteの直線は要求しました |
| uint16_t srcX | パネルの層Xの表示位置 |
| uint16_t srcY | パネルの層Yの表示位置 |
| uint16_t srcW | 層の表示幅 |
| uint16_t srcH | 層の表示高さ |
| uint8_t hwFormat | 変換されたハードウェア設定。アプリケーション構成は必要ありません |
| uint16_t hwCrtcX | 変換されたハードウェア設定。アプリケーション構成は必要ありません |
| uint16_t hwCrtcY | 変換されたハードウェア設定。アプリケーション構成は必要ありません |
| uint16_t xLoopOffset | Xループ構成 |
| uint16_t yLoopOffset | Yループ構成 |
| ボル alphaEn | アルファが有効 |
| uint8_t alphaMode | グローバル アルファ: VOP_ALPHA_MODE_USER_DEFINED; ピクセルごとのアルファ: VOP_ALPHA_MODE_PER_PIXEL |
| uint8_t alphaPreMul | プレマルチプリペアアルファ: はい VOP_PREMULT_ALPHA; VOP_NON_PREMULT_ALPHA無し |
| uint8_t alphaSatMode | アルファを変更: 1 は alpha = アルファ + alpha[7] を意味します。 0 は変更されません。推奨 0. |
| uint8_t globalAlphaValue | グローバル アルファ値: 0~0xff |
| uint32_t * ソリューション | bpp の検索テーブル; display_test.c を見て下さいまたは習慣のテーブルを提供して下さい |

### 4.4 struct VOP_POST_SCALE_INFO {#44-struct-vop_post_scale_info}

Rockchip VOP モジュールのポストスケーリングを記述します。

| パラメータ | 説明 |
| --- | --- |
| uint16_t srcW | ソースX解像度 |
| uint16_t srcH | ソースY解像度 |
| uint16_t dstX | スケールX表示位置 |
| uint16_t dstY | スケールY表示位置 |
| uint16_t dstW | スケール表示幅 |
| uint16_t dstH | スケール表示高さ |
| ボル postScaleEn | ハードウェアのスケーリングが可能; ドライバーは、アプリケーションが設定しない |
| eVOP_PostSclMode postSclHmode | ドライバーが計算するハードウェアスケール要因;アプリケーション設定なし |
| eVOP_PostSclMode postSclVmode | ドライバーが計算するハードウェアスケール要因;アプリケーション設定なし |

### 4.5 struct VOP_BCSH_INFO {#45-struct-vop_bcsh_info}

VOP ポスト BBCSH ステージを記述:

| パラメータ | 説明 |
| --- | --- |
| uint8_tの明るさ | 明るさ:0~100のデフォルト50 |
| uint8_tの対照 | コントラスト: 0~100、デフォルト50 |
| uint8_t satCon | 飽和:0~100のデフォルト50 |
| uint8_tのhue | 船長:0~100、デフォルト50 |

### 4.6 struct VOP_COLOR_MATRIX_INFO {#46-struct-vop_color_matrix_info}

VOP ポストのカラーマトリックスステージを記述します。

| パラメータ | 説明 |
| --- | --- |
| ボル colorMatrixEn | スイッチを有効にする |
| uint8_t *colorMatrixCoe | 変換行列係数 |
| uint8_t *colorMatrixOffset | 変換行列オフセット |

![元の色の転換のマトリックス](/docs/rockchip-rtthread-display/assets/cn-p010-figure-01.webp)

*オリジナルカラーコンバージョンマトリックス*

```text
[csc_out0]   [csc_in0]   [coe00 coe01 coe02]   [offset0]
[csc_out1] = [csc_in1] X [coe10 coe11 coe12] + [offset1]
[csc_out2]   [csc_in2]   [coe20 coe21 coe22]   [offset2]
```

例:bt709tobt2020変換行列:

```text
{0.6274, 0.3293, 0.0433},
{0.0691, 0.9195, 0.0114},
{0.0164, 0.0880, 0.8956}
```

0x80(bit7はサインビット)を使用して固定ポイント変換後:

```text
coe00 = 0.6274 * 0x80  = 0x50
coe01 = 0.3293 * 0x80  = 0x2a
coe02 = 0.0433 * 0x80  = 0x05
```

同様に、ソースは以下を与えます:

```text
colorMatrixCoe[3][3] = {
    {0x50, 0x2a, 0x05},
    {0x05, 0x75, 0x02},
    {0x02, 0x08, 0x72}
};
```

### 4.7 struct VOP_POST_CLIP_INFO {#47-struct-vop_post_clip_info}

VOP のポストクリップ段階を記述します:

| パラメータ | 説明 |
| --- | --- |
| ボル postClipEn | スイッチを有効にする |
| uint8_t postYThres | クリップの価値 |

## 5. .. 条件の調整 {#5-alignment-requirements}

### 5.1 データアライメント {#51-data-alignment}

RK2108

![RK2108のデータ整列](/docs/rockchip-rtthread-display/assets/cn-p011-figure-01.webp)

*RK2108のデータアライメント*

| フォーマット | crtc W (ピクセルアライメント) | crtc H (ラインアライメント) | xLoopOffset (ピクセル) | yLoopOffset (ライン) | xVir (バイト) | act_xoff (ピクセル) | act_yoff (ライン) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| rgb ARGB8888 | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| rgb RGB888 | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| rgb RGB565 | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| rgb RGB444 | 1 | 1 | 2 | 1 | 4 | 2 | 1 |
| YUV YUV420 4ビット | 4 | 2 | 4 | 2 | 4 | 4 | 2 |
| YUV YUV420 8ビット | 2 | 2 | 2 | 2 | 4 | 2 | 2 |
| YUV YUV422 4ビット | 4 | 1 | 4 | 1 | 4 | 4 | 1 |
| YUV YUV422 8ビット | 2 | 1 | 2 | 1 | 4 | 2 | 1 |
| YUV YUV444 4ビット | 4 | 1 | 4 | 1 | 4 | 4 | 1 |
| YUV YUV444 8ビット | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| YUV YUVY422 4ビット | 2 | 1 | 2 | 1 | 4 | 2 | 1 |
| YUV YUVY422 8ビット | 2 | 1 | 2 | 1 | 4 | 2 | 1 |
| 8BPPの | 1 | 1 | 1 | 1 | 4 | 1 | 1 |
| 4BPPの | 1 | 1 | 2 | 1 | 4 | 2 | 1 |
| 2BPPの | 1 | 1 | 4 | 1 | 4 | 4 | 1 |
| 1BPPの | 1 | 1 | 8 | 1 | 4 | 8 | 1 |

### 5.2 パネルの直線 {#52-panel-alignment}

一部のパネルは、アライメントの要件を課します。 S6E3HC2 1440x3120では、DSCスライスは720x65です。 部分的なリフレッシュ位置は、720x65と表示調整サイズを720x195に揃えなければなりません。 720x1560では、スライスは360x52です:位置は360x52と地域サイズを360x390に合わせる必要があります。

## 6. .. パネル構成 {#6-panel-configuration}

### 6.1 対応パネルを選択 {#61-select-a-supported-panel}

このメニューからパネル設定を選択します。

```text
cd bsp/rockchip-pisces
    scons --menuconfig
        RT-Thread rockchip common drivers  --->
            Panel Type (R17 SS mipi panel, resolution is 1080x2340)  --->
```

### 6.2 新しいパネルを追加する {#62-add-a-new-panel}

1. 設定ディレクトリに、`cd bsp/rockchip-common/drivers/panel_cfg` を入力します。

2. 既存の .h ファイルを new_panel.h にコピーし、セクション 6.4 およびパネル仕様を使用してパラメーターを変更します。

3. `cd ../` で bsp/rockchip-common/drivers/ に戻ります。

4. Kconfig を開き、既存の config RT_USING_PANEL エントリの後に「パネルタイプ」を見つけて RT_USING_PANEL_NEW_PANEL を定義します。

![Kconfig 新規パネル例](/docs/rockchip-rtthread-display/assets/cn-p012-figure-01.webp)

*Kconfig 新規パネル例*

```text
--- a/bsp/rockchip-common/drivers/Kconfig
+++ b/bsp/rockchip-common/drivers/Kconfig
@@ -58,6 +58,9 @@ choice

     config RT_USING_PANEL_S6E3HC2_X4
        bool "S6E3HC2_X4 mipi panel, resolution is 720x1560"
+
+    config RT_USING_PANEL_NEW_PANEL
+       bool "It's a new panel demo, resolution is wxh"
 endchoice
```

### 6.3典型的なスキャンのタイミング {#63-typical-scan-timing}

![スキャンタイミングの表示](/docs/rockchip-rtthread-display/assets/cn-p012-figure-02.webp)

*表示スキャンのタイミング*

### 6.4 パネル構成変数 {#64-panel-configuration-parameters}

| パラメータ | 説明 |
| --- | --- |
| RT_HW_LCD_XRES | 水平解像度;セクションでhactive 6.3 |
| RT_HW_LCD_YRES | 垂直解像度;セクションでvactive 6.3 |
| RT_HW_LCD_PIXEL_CLOCK | ピクセルクロック、khz |
| RT_HW_LCD_LANE_MBPS | MIPI DPHY CLK の車線の時計、Mbps |
| RT_HW_LCD_LEFT_MARGIN | 左ブランク;セクションのhback-porch 6.3 |
| RT_HW_LCD_RIGHT_MARGIN | 右ブランク;セクション6.3のhfront-porch |
| RT_HW_LCD_UPPER_MARGIN | 上部のブランク;セクションのvback-porch 6.3 |
| RT_HW_LCD_LOWER_MARGIN | 低い空白;セクションのvfront-porch 6.3 |
| RT_HW_LCD_HSYNC_LEN | 水平同期期間; ソースは、セクションでhsync-porchを呼び出します 6.3 |
| RT_HW_LCD_VSYNC_LEN | 縦同期時間; ソースは、セクション6.3でvsync-porchを呼び出す |
| RT_HW_LCD_CONN_TYPE | パネルの種類、例えば RK_DISPLAY_CONNECTOR_DSI |
| RT_HW_LCD_BUS_FORMAT | パネルバスフォーマット、例えばMEDIA_BUS_FMT_RGB888_1X24 |
| RT_HW_LCD_VMODE_FLAG | 極性、DSCサポートおよび関連フラグ |
| RT_HW_LCD_INIT_CMD_TYPE | コマンドタイプ: CMD_TYPE_DEFAULT デフォルトで MIPI CMD |
| RT_HW_LCD_DISPLAY_MODE | CMD またはビデオモードを選択 |
| RT_HW_LCD_AREA_DISPLAY | 部分的なリフレッシュ サポート |
| RT_HW_LCD_XACT_ALIGN | ピクセル表示領域幅アライメント |
| RT_HW_LCD_YACT_ALIGN | ピクセルのディスプレイレギオン高さアライメント |

| パラメータ | 説明 |
| --- | --- |
| RT_HW_LCD_XPOS_ALIGN | ピクセルのディスプレイレギュレーションX位置アライメント |
| RT_HW_LCD_YPOS_ALIGN | ピクセル表示領域Y位置アライメント |
| RT_HW_LCD_PREPARE_DELAY_MS | 画面が画像データを受信する準備ができるまで、ms |
| RT_HW_LCD_UNPREPARE_DELAY_MS | パネルが十分にオフになるまで時間、ms |
| RT_HW_LCD_ENABLE_DELAY_MS | 準備ができたから正常なイメージの表示、ms |
| RT_HW_LCD_DISABLE_DELAY_MS | 通常の画像表示状態、ms を残す時間 |
| RT_HW_LCD_INIT_DELAY_MS | 初期化コマンドが送信されるまでリセットから時刻をミリ秒単位で指定します。 |
| RT_HW_LCD_RESET_DELAY_MS | 完全なパネルのリセットに必要な時間、ms |
| rockchip_cmd cmd_on[] を指示して下さい | パネルの初期化コマンド |
| rockchip_cmd cmd_off[] を指示して下さい | パネルのdeinitializationのコマンド |
| rockchip_cmd cmd_aod_on[] を指示して下さい | AOD を入力するコマンド |
| rockchip_cmd cmd_aod_off[] を指示して下さい | AOD を終了させるコマンド |

### 6.5 パネルの初期化コマンド {#65-panel-initialization-commands}

1. MIPI DSI CMD の事例:

![初期化コマンドスクリーンショット excerpt](/docs/rockchip-rtthread-display/assets/cn-p014-figure-01.webp)

*初期化コマンドスクリーンショット excerpt*

```text
struct rockchip_cmd cmd_on[] =
{
    /* sleep out */
    {0x05, 0x05, 0x01, {0x11}},
    /* FD Setting */
    {0x29, 0x00, 0x03, {0xf0, 0x5a, 0x5a}},
    {0x23, 0x00, 0x02, {0xb0, 0x01}},
    {0x23, 0x00, 0x02, {0xcd, 0x01}},
    {0x29, 0x14, 0x03, {0xf0, 0xa5, 0xa5}},
    /* 4. Common Setting */
    /* 4.1 TE(Vync) ON/OFF */
    {0x29, 0x00, 0x03, {0x9f, 0xa5, 0xa5}},
    {0x15, 0x00, 0x02, {0x35, 0x00}},
    {0x29, 0x00, 0x03, {0x9f, 0x5a, 0x5a}},
```

最初の3つの16進数バイトはデータタイプ、遅延およびペイロード長さです。 4バイトから実際のペイロードにはペイロード長さバイトが含まれています。

2. ファーストコマンドデコード:

![初期化コマンド](/docs/rockchip-rtthread-display/assets/cn-p014-figure-02.webp)

*初期化コマンドの先頭*

```text
/* sleep out */
{0x05, 0x05, 0x01, {0x11}},
```

データ型: 0x05 (DCS の短書)

遅延: 0x05 (5 ms)

ペイロード長さ: 0x01 (1バイト)

ペイロード: 0x11

3. 第二コマンドデコード:

![第二初期化コマンド](/docs/rockchip-rtthread-display/assets/cn-p015-figure-01.webp)

*2次初期化コマンド*

```text
/* FD Setting */
{0x29, 0x00, 0x03, {0xf0, 0x5a, 0x5a}},
```

データタイプ: 0x29 (一般的な長い書き込み)

遅延: 0x00 (0 ms)

ペイロード長さ: 0x03 (3バイト)

ペイロード: 0xf0 0x5a 0x5a

4. データ型定義

![プロセッサーソースのパケットタイプ](/docs/rockchip-rtthread-display/assets/cn-p015-figure-02.webp)

*プロセッサーソースのパケットタイプ*

| データ型(六角) | データ型(バイナリ) | 説明 | パケットサイズ |
| --- | --- | --- | --- |
| 0x01 | 00 0001 | V Sync スタート | ショート |
| 0x11 | 01 0001 | V 同期終了 | ショート |
| 0x21 | 10 0001 | H Sync スタート | ショート |
| 0x31 | 11 0001 | H 同期終了 | ショート |
| 0x08 | 00 1000 | 送信終了パケット (EoTp) | ショート |
| 0x02 | 00 0010 | カラーモード(CM)オフコマンド | ショート |
| 0x12 | 01 0010 | カラーモード（CM）オンコマンド | ショート |
| 0x22 | 10 0010 | ペリフェラルコマンドのシャットダウン | ショート |
| 0x32 | 11 0010 | 周辺機器コマンドをオンにする | ショート |
| 0x03 | 00 0011 | 汎用の短い WRITE、パラメータなし | ショート |
| 0x13 | 01 0011 | Generic Short WRITE、1 パラメータ | ショート |
| 0x23 | 10 0011 | Generic Short WRITE、2 パラメータ | ショート |
| 0x04 | 00 0100 | 汎用 READ、パラメータなし | ショート |
| 0x14 | 01 0100 | 汎用 READ、1 パラメータ | ショート |
| 0x24 | 10 0100 | 汎用 READ、2 パラメータ | ショート |
| 0x05 | 00 0101 | DCS ショート WRITE、パラメータなし | ショート |
| 0x15 | 01 0101 | DCSショートWRITE、1パラメータ | ショート |
| 0x06 | 00 0110 | DCS 読み取り、パラメータなし | ショート |
| 0x37 | 11 0111 | 最大返信パケット サイズの設定 | ショート |
| 0x09 | 00 1001 | ヌルパケット、データなし | ロング |
| 0x19 | 01 1001 | ブランキングパケット、データなし | ロング |
| 0x29 | 10 1001 | 汎用ロングライト | ロング |
| 0x39 | 11 1001 | DCS の長い書き込み/ write_LUT コマンドパケット | ロング |
| 0x0C | 00 1100 | 緩やかにパックされたピクセル ストリーム、20 ビット YCbCr、4:2:2 フォーマット | ロング |
| 0x1C | 01 1100 | パックされたピクセル ストリーム、24ビットYCbCr、4:2:2のフォーマット | ロング |
| 0x2C | 10 1100 | パックされたピクセル ストリーム、16ビットYCbCr、4:2:2のフォーマット | ロング |
| 0x0D | 00 1101 | パックされたピクセル ストリーム、30ビットRGB、10-10のフォーマット | ロング |
| 0x1D | 01 1101 | パックされたピクセル ストリーム、36ビットRGB、12-12-12のフォーマット | ロング |

![パケットの種類 続行](/docs/rockchip-rtthread-display/assets/cn-p016-figure-01.webp)

※パケットタイプは続行*

| データ型(六角) | データ型(バイナリ) | 説明 | パケットサイズ |
| --- | --- | --- | --- |
| 0x3D | 11 1101 | パックされたピクセル ストリーム、12ビットYCbCr、4:2:0のフォーマット | ロング |
| 0x0E | 00 1110 | パックされたピクセル ストリーム、16ビットRGB、5-6-5のフォーマット | ロング |
| 0x1E | 01 1110 | パックされたピクセル ストリーム、18ビットRGB、6-6-6のフォーマット | ロング |
| 0x2E | 10 1110 | 緩く詰められたピクセル ストリーム、18ビットRGB、6-6-6のフォーマットを詰めて下さい | ロング |
| 0x3E | 11 1110 | パックされたピクセル ストリーム、24ビットRGB、8-8のフォーマット | ロング |
| 0xX0/0xXF/未指定 | XX 0000/XXX 1111の特長 | 利用しない。未指定のコードは予約済みです。 |  |

5. DCS 書き込み

![DCS はタイプを書きます](/docs/rockchip-rtthread-display/assets/cn-p016-figure-02.webp)

*DCS 書式*

| データ型(六角) | データ型(バイナリ) | 説明 | パケットサイズ |
| --- | --- | --- | --- |
| 0x05 | 00 0101 | DCS ショート WRITE、パラメータなし | ショート |
| 0x15 | 01 0101 | DCSショートWRITE、1パラメータ | ショート |
| 0x39 | 11 1001 | DCS の長い書き込み/ write_LUT コマンドパケット | ロング |

DCS パケットには 1 つの DCS コマンドバイトと n パラメータバイトが含まれている。 n < 2 の場合、ショート パケット: n=0 はデータ タイプ 0x05 でのみコマンドを送信し、n=1 はデータ型 0x15 で 1 つのパラメーターを 1 つ送信する。 n >=2 では、コマンドと n パラメータを含む長いパケットを使用し、データ型 0x39 を入力する。

6. ジェネリック・ライティング

![汎用書式](/docs/rockchip-rtthread-display/assets/cn-p016-figure-03.webp)

*一般的な書き込みタイプ*

| データ型(六角) | データ型(バイナリ) | 説明 | パケットサイズ |
| --- | --- | --- | --- |
| 0x03 | 00 0011 | 汎用の短い WRITE、パラメータなし | ショート |
| 0x13 | 01 0011 | Generic Short WRITE、1 パラメータ | ショート |
| 0x23 | 10 0011 | Generic Short WRITE、2 パラメータ | ショート |
| 0x29 | 10 1001 | 汎用ロングライト | ロング |

一般的なパケットにはnパラメータバイトが含まれています。n < 3の場合、ショートパケット:n = 0はパラメーター、データタイプ0x03はありません。n = 1には1つのパラメータ、0x13があります。n = 2には2つのパラメータ、0x23があります。n > = 3の場合は、nパラメータ、データ型0x29で長いパケットを使用します。

7. 遅延は、現在のパケットを送った後、次のコマンドの前にmsの待機を指定します。

8. ペイロード長さはパケットペイロードの長さです。

9. ペイロードは、ペイロードの長さのパケットの実際のデータです。

10. 例

![設定とコマンドの調光](/docs/rockchip-rtthread-display/assets/cn-p017-figure-01.webp)

*設定とコマンドの分割*

| コマンド | R/W | バリュー | 説明 |
| --- | --- | --- | --- |
| 普通 3xF0 | W | { 0x5A, 0x5A } | Level2 キーアクセスを有効にします |
| 普通 0xB0 | W | { 0x07 } |  |
| 普通 3xB7 | W | . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . | 速度の設定を薄暗くすること |
| 普通 3xF0 | W | 日 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 分 分 時 分 時 分 時 分 分 時 分 分 時 分 分 時 時 分 分 分 時 分 時 時 分 時 時 時 時 時 時 分 時 時 時 時 時 時 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 分 分 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 時 分 分 分 時 時 分 分 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 時 | Level2 キーアクセスを無効にします |
| 0x53 | W | { 0x28 } | WRCTRLD |
| 0x51 | W | 明るさは*/*を制御することができます | WRDISBV |

```text
/* 5.1 Dimming Setting */
{0x29, 0x00, 0x03, {0xf0, 0x5a, 0x5a}},
{0x23, 0x00, 0x02, {0xb0, 0x07}},
{0x23, 0x00, 0x02, {0xb7, 0x01}},
{0x29, 0x00, 0x03, {0xf0, 0xa5, 0xa5}},
{0x15, 0x00, 0x02, {0x53, 0x28}},
{0x39, 0x00, 0x03, {0x51, 0x03, 0xff}},
```

## 7. display_test用具 {#7-display_test-tool}

display_testはRK2108だけに適用します。他のプラットホームは下記のように、テスト表示機能に適度テストを、使用しなければなりません。

### 7.1 対応テストケース {#71-supported-test-cases}

コマンド:

```text
display_test cmd
dsc; winloop; winmove; winalpha; scale; coe;  bcsh; gamma; clip; mipi_switch;
ebook; color_bar
```

| パラメータ | 説明 |
| --- | --- |
| ウィンループ | レイヤーループをテストする |
| ウィンモーヴ | レイヤーの動きをテストする |
| dsc の | 2kパネルDSCアライメントで部分的にリフレッシュをテスト |
| ウィンアルファ | 試験層アルファ |
| スケール | ポストスケールテスト |
| キュート | 色の変換をテストして下さい;デモは709to2020を使用します |
| ビーシーシュ | BCSHによる明るさ、コントラスト、彩度、色相を試験 |
| ガンマ | ガンマカーブによる表示効果の変更 |
| クリップ | クリップをテストして下さい |
| mipi_switch | MIPIスイッチをテストして下さい |
| 電子ブック | 1bppイメージを表示しているE-bookデモ |
| color_bar | ループ色のバーを表示するデモ |

### 7.2 デモウォークスルー {#72-demo-walkthrough}

1. 液晶装置を見つけて下さい。

```text
g_display_dev = rt_device_find("lcd");
RT_ASSERT(g_display_dev != RT_NULL);
```

2. 液晶装置を開きます。

```text
ret = rt_device_open(g_display_dev, RT_DEVICE_FLAG_RDWR);
RT_ASSERT(ret == RT_EOK);
```

3. 液晶デバイスを有効にします。

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_ENABLE, NULL);
RT_ASSERT(ret == RT_EOK);
```

4. パネル情報の取得

```text
ret = rt_device_control(g_display_dev, RTGRAPHIC_CTRL_GET_INFO, (void *)graphic_info);
RT_ASSERT(ret == RT_EOK);
```

5. win_config と post_scale を初期化します。以下の通り win_config を初期化します。

```text
static void display_win_init(struct CRTC_WIN_STATE *win_config)
{
    win_config->winEn = true;
    win_config->winId = 0;
    win_config->zpos  = 0;
    win_config->format   = SRC_DATA_FMT;
    win_config->yrgbAddr = (uint32_t)rtt_framebuffer_test;
    win_config->cbcrAddr = (uint32_t)rtt_framebuffer_uv;
    win_config->yrgbLength = 0;
    win_config->cbcrLength = 0;
    win_config->xVir = SRC_DATA_W;
    win_config->srcX = 0;
    win_config->srcY = 0;
    win_config->srcW = SRC_DATA_W;
    win_config->srcH = SRC_DATA_H;
    win_config->crtcX = 0;
    win_config->crtcY = 0;
    win_config->crtcW = SRC_DATA_W;
    win_config->crtcH = SRC_DATA_H;
    win_config->xLoopOffset = 0;
    win_config->yLoopOffset = 0;
}
```

スケールなしでフルスクリーンの表示のためのpost_scaleを初期化して下さい:

```text
static void display_post_init(struct CRTC_WIN_STATE *win_config,
                              struct VOP_POST_SCALE_INFO *post_scale,
                              struct rt_device_graphic_info *graphic_info)
{
    post_scale->srcW = graphic_info->width;
    post_scale->srcH = graphic_info->height;
    post_scale->dstX = 0;
    post_scale->dstY = 0;
    post_scale->dstW = graphic_info->width;
    post_scale->dstH = graphic_info->height;
}
```

部分的なリフレッシュのためのpost_scaleを2x水平および縦のスケールで初期化して下さい:

```text
static void display_post_init(struct CRTC_WIN_STATE *win_config,
                              struct VOP_POST_SCALE_INFO *post_scale,
                              struct rt_device_graphic_info *graphic_info)
{
    post_scale->srcW = graphic_info->width / 2;
    post_scale->srcH = win_config->srcH;
    post_scale->dstX = 0;
    post_scale->dstY = 0;
    post_scale->dstW = graphic_info->width;
    post_scale->dstH = win_config->srcH * 2;
}
```

6. 別のフォーマットのLUTパレットをbppイメージにロードします。このステップを省略してください。

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_LOAD_LUT, &lut_state);
RT_ASSERT(ret == RT_EOK);
```

7. 後にスケーリングと表示された寸法の前にデータ寸法でpost_scaleを設定。

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_SCALE, post_scale);
RT_ASSERT(ret == RT_EOK);
```

8. win_configレイヤー情報の設定

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_PLANE, win_config);
RT_ASSERT(ret == RT_EOK);
```

9. ディスプレイをコミットします。

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_COMMIT, NULL);
RT_ASSERT(ret == RT_EOK);
```

1フレームを1～9段で表示します。複数のフレームの場合は、win_configとpost_scaleを変更し、手順7、8、9を繰り返します。

### 7.3 部分リフレッシュ座標 {#73-partial-refresh-coordinates}

1. XとYの部分的なリフレッシュをサポートするパネルのデモ。

![XY 部分リフレッシュ座標](/docs/rockchip-rtthread-display/assets/cn-p021-figure-01.webp)

*XY 部分リフレッシュ座標*

赤い領域は、(X0、Y0)、サイズ(W0、H0)でwin0です。 設定:

```text
win_config->winId = 0;
win_config->winEn = 1;
……
win_config->srcX = X0;
win_config->srcY = Y0;
win_config->srcW = W0;
win_config->srcH = H0;
```

緑色の領域は、(X1、Y1)、サイズ(W1、H1)でwin1です。 設定:

```text
win_config->winId = 1;
win_config->winEn = 1;
……
win_config->srcX = X1;
win_config->srcY = Y1;
win_config->srcW = W1;
win_config->srcH = H1;
```

ポストスケーリング構成:

```text
post_scale->srcW = W1;
post_scale->srcH = H2;
post_scale->dstX = X1;
post_scale->dstY = Y0;
post_scale->dstW = W1;
post_scale->dstH = H2;
```

実際の表示コードでは、ポストスケーリングを最初に設定します。

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_SCALE, post_scale);
RT_ASSERT(ret == RT_EOK);
```

次に、WIN0とWIN1を設定:

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_PLANE, win_config);
RT_ASSERT(ret == RT_EOK);
```

最後に、表示をコミットします。

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_COMMIT, NULL);
RT_ASSERT(ret == RT_EOK);
```

2. X 対応なしで Y のみ部分リフレッシュのデモ。

![Y-only 部分リフレッシュ座標](/docs/rockchip-rtthread-display/assets/cn-p023-figure-01.webp)

*Y-only 部分リフレッシュ座標*

赤い領域は、(X0、Y0)、サイズ(W0、H0)でwin0です。 設定:

```text
win_config->winId = 0;
win_config->winEn = 1;
……
win_config->srcX = X0;
win_config->srcY = Y0;
win_config->srcW = W0;
win_config->srcH = H0;
```

緑色の領域は、(X1、Y1)、サイズ(W1、H1)でwin1です。 設定:

```text
win_config->winId = 1;
win_config->winEn = 1;
……
win_config->srcX = X1;
win_config->srcY = Y1;
win_config->srcW = W1;
win_config->srcH = H1;
```

ポストスケーリング構成:

```text
post_scale->srcW = Xres;
post_scale->srcH = H2;
post_scale->dstX = 0;
post_scale->dstY = Y0;
post_scale->dstW = Xres;
post_scale->dstH = H2;
```

X 部分的にリフレッシュすることなく、ケース 1 とは異なり、ポストスケールのソース幅と dstW は実際のパネル幅の Xres であり、 dstX は 0 です。 その他の手順はマッチケース 1. ポストスケーリングを最初に構成します。

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_SCALE, post_scale);
RT_ASSERT(ret == RT_EOK);
```

次に、WIN0とWIN1を設定:

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_SET_PLANE, win_config);
RT_ASSERT(ret == RT_EOK);
```

最後に、表示をコミットします。

```text
ret = rt_device_control(g_display_dev, RK_DISPLAY_CTRL_COMMIT, NULL);
RT_ASSERT(ret == RT_EOK);
```

## 8. モードテストツール {#8-modetest-tool}

### 8.1 支えられたテスト場合 {#81-supported-test-cases}

```text
modetest [-afgp]

        -p <plane_id>:<w>x<h>:<crtc_w>x<crtc_h>[+<x>+<y>][#<zpos>][@<format>]  set plane
        -f <pattern>    specify fill pattern
        -a      test alpha
        -g      test gamma
```

コマンド例:

```text
modetest -p 0:720x1280:720x1280@AR24 -a -g
```

## 9. . 色キー {#9-color-key}

VOPは、次のレイヤーや背景を露出し、レイヤーのフル透明で選択した色を作ることができます。 ドライバーはwin_config.colorKeyを使用します:ビット[23,0]にはRGBキーコンポーネントが含まれており、ビット24は機能を有効に/無効にします。 下のRGB888とRGB565の例では、R_VAL、G_VAL、およびB_VALは、コンポーネントの値は透明にするために使用します。

```text
#define COLOR_KEY_EN    BIT(24)
```

### 9.1 RGB888色のキー構成 {#91-rgb888-color-key-configuration}

1. 完全に赤く透明にして下さい:

```text
win_config->colorKey = 0xFF0000 | COLOR_KEY_EN;
```

2. 緑を十分に透明にして下さい:

```text
win_config->colorKey = 0x00FF00 | COLOR_KEY_EN;
```

3. 青を完全に透明にして下さい:

```text
win_config->colorKey = 0x0000FF | COLOR_KEY_EN;
```

つまり:

```text
win_config->colorKey = (R_VAL << 16) | (G_VAL << 8) | (B_VAL) | COLOR_KEY_EN;
```

### 9.2 RGB565色のキー構成 {#92-rgb565-color-key-configuration}

1. 完全に赤く透明にして下さい:

```text
win_config->colorKey = 0xF80000 | COLOR_KEY_EN;
```

2. 緑を十分に透明にして下さい:

```text
win_config->colorKey = 0x00FC00 | COLOR_KEY_EN;
```

3. 青を完全に透明にして下さい:

```text
win_config->colorKey = 0x0000F8 | COLOR_KEY_EN;
```

つまり:

```text
R_VAL_CONFIG = R_VAL << 3;  //R[4,0] -> R[7,0]

G_VAL_CONFIG = G_VAL << 2;  //G[5,0] -> G[7,0]

B_VAL_CONFIG = B_VAL << 3;  //B[4,0] -> B[7,0]

win_config->colorKey = (R_VAL_CONFIG  << 16) | (G_VAL_CONFIG << 8) | B_VAL_CONFIG | COLOR_KEY_EN;
```

### 9.3 消耗色のキー {#93-disable-color-key}

```text
win_config->colorKey = 0;
```

## 日 時 LUTのアップデート {#10-updating-the-lut}

レイヤーLUTを使用して、lut_enが必要です。 有効にすると、LUTが保護され、そのレジスタは読み書きできません。 lut_enの変更はフレーム境界に影響します。 シナリオを切り替えるときにLUTを更新するには、次の手順に従ってください。

1. LUTを無効にします。 (1) 除外する非bpp層形式を設定します。

```text
RTGRAPHIC_PIXEL_FORMAT_GRAY1
RTGRAPHIC_PIXEL_FORMAT_GRAY4,
RTGRAPHIC_PIXEL_FORMAT_GRAY16,
RTGRAPHIC_PIXEL_FORMAT_GRAY256,
RTGRAPHIC_PIXEL_FORMAT_RGB332,
```

(2) コンテンツが表示されない32x32画像をすべて無効化し、更新します。32x32は必須ではありません。目的は、現在の画面コンテンツに影響を与えずにlut_enを無効にする非有効なフレームです。

2. LUT配列を更新し、RK_DISPLAY_CTRL_LOAD_LUT を呼び出します。

3. 新規フレームの設定: 該当するbpp形式にウィンフォーマットを設定し、1フレームをリフレッシュします。 新しいLUTは効果をもたらします。

## 11.11.11 リファレンス {#11-references}

1. RockchipDRMディスプレイドライバ開発ガイド

2. Rockchip_DRM_Panel_Porting_Guide.pdf

{% endraw %}
