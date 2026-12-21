---
title: Rockchip Android BOX フレームワークの設定
description: DRM表示モードとベースパラメータのパーティションの設定、フレームバッファ設定、バックアップレイアウト、診断など。
excerpt: DRM表示モードとベースパラメータのパーティションの設定、フレームバッファ設定、バックアップレイアウト、診断など。
translation_key: 256-rockchip-android-box-display
slug: 256-rockchip-android-box-display
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}


ソース:RK-SM-YF-504 V1.0.1、中国語。 これにより、ユーザの解像度、スケーリング、カラー、BCSHの設定、および、フレームバッファの解像度と、ドキュメントボックスSDKのプライマリ/セカンダリ表示設定がカバーされます。 製品スコープ:RK3328/RK3368/RK3229、Linux4.4/Linux4.19、Android8.1+。 後続のSDKに対するArmSoM検証や確認は、継承されていない。ソースコマンドは実行されません。 CNオリジナル、ENソースは6つの数字がすべて付属しています。

## 1 表示設定 {#1-display-settings}

### 1.1 表示設定フロー {#11-display-settings-flow}

ドキュメント化された Android8.1+ RK プラットフォームは、DRM (ダイレクトレンダリングマネージャ) を使用します。 上部インターフェイスはDRMパラメータを設定しています。HWCはlibdrmで最終的に適用されます。 図は、TVSetting → rkdisplay → HWC → libdrm → カーネルを示しています。

![ディスプレイ設定フロー](/docs/rockchip-android-box-display/images/display-flow.webp)

ディスプレイ設定フロー - 元のソース図、PDFページ5(CN)。

### 1.2 決断のろ過 {#12-resolution-filtering}

初期リストには、不要なモードがいくつも含まれていることができます。 HWCは、device/rockchip/common/resolution_white.xmlでホットプラグ対応HDMI/DP表示モードをフィルタリングし、上方へ渡します。 各`<resolution>`ブロックは1つの許可されたモードを指定します。 タイミング項目は、以下の図を参照します。

| フィールド | 意味 |
| --- | --- |
| 時計 | 時計 |
| ディスプレイ | ソース図2で参照される項目のタイミング |
| hsync_start | ソース図2で参照される項目のタイミング |
| hsync_end | ソース図2で参照される項目のタイミング |
| h合計 | ソース図2で参照される項目のタイミング |
| スキュー | ソース図2で参照される項目のタイミング |
| vディスプレイ | ソース図2で参照される項目のタイミング |
| vsync_start | ソース図2で参照される項目のタイミング |
| vsync_end | ソース図2で参照される項目のタイミング |
| vtotal | ソース図2で参照される項目のタイミング |
| vscan | ソース図2で参照される項目のタイミング |
| 更新 | 表示フレームレート |
| フラグ | 下の同期/インターレースビット |
| ヴィック | HDMI 規格 VIC;0 定義されていない場合 |

```c
DRM_MODE_FLAG_PHSYNC (1<<0)
DRM_MODE_FLAG_NHSYNC (1<<1)
DRM_MODE_FLAG_PVSYNC (1<<2)
DRM_MODE_FLAG_NVSYNC (1<<3)
DRM_MODE_FLAG_INTERLACE (1<<4)
```

![決断のタイミングの定義](/docs/rockchip-android-box-display/images/mode-timing.webp)

解像度のタイミング定義 - 元のソース図、PDFページ6(CN)。

## 2 地下室仕切り {#2-baseparameter-partition}

### 2.1 ベースパラメータイメージ {#21-baseparameter-image}

ディスプレイの設定は、baseparameter.imgをフラッシュすることで初期化した1MBのベースパラメータパーティションに保存されます。 SDK のデフォルトは device/rockchip/common/baseparameter/baseparameter_fb1080.img です。 saveBaseParameterを使用して置換を生成し、BoardConfig.mkでTARGET_BASE_PARAMETER_IMAGEを設定し、例えば:

```make
TARGET_BASE_PARAMETER_IMAGE := device/rockchip/rk3328/baseparameter.img
```

### 2.2 saveBaseParameter {#22-savebaseparameter}

このツールは、パーティションを検査、設定、エクスポートします。 Source:device/rockchip/common/baseparameter/saveBaseParameter。 eng/userdebugビルドにはデフォルトで含まれています。デバイス上で実行します。 -hプリントヘルプ、-pプリントパーティションデータ、-t `<path>`は、ホストに引き込まれてフラッシュされる画像をエクスポートします。 オリジナルのヘルプは、これらの追加オプションをリストします。

| 選択オプション | 意味/例 |
| --- | --- |
| -d | 表示0 か 1 |
| -f | 1920x1080@60 |
| -D | HDMI-A,TV |
| -c | RGB、YCbCr444-10bit |
| -u | 2 自動解像度; 1 固定解像度 |
| -o | オーバースキャン100、100、100、100 |
| -b | BCSH50,50,50,50 |
| -R | 1 リセットユーザ設定のみ;2 バックアップを含むパーティションをリセット |

![saveBaseParameterの助け](/docs/rockchip-android-box-display/images/tool-help.webp)

saveBaseParameterヘルプ - 元のソース図; PDFページ7 (CN).

![パーティションデータ例](/docs/rockchip-android-box-display/images/partition-dump.webp)

パーティションデータ例 - 元のソース図、PDFページ8(CN)。

基本エリアはユーザ設定を受け取ります。 工場出荷時リセットは、その領域を消去し、バックアップ領域をコピーします。 どちらの領域には、プライマリ表示と補助表示データが含まれています:解像度、色、fbinfo(フレームバッファ解像度)、デバイス、bcsh(明るさ、コントラスト、彩度、Hue)、オーバースキャン(左、上、右、下)、および機能(特別なフラグ)。 上記は、CLIのオーダーが異なるため、以下の手順でご確認ください。

### 2.3 パーティションデータ構造 {#23-partition-data-structures}

#### 2.3.1 パーティションレイアウト {#231-partition-layout}

```c
struct disp_info{
struct drm_display_mode resolution;
struct overscan scan;
enum output_format format;
enum output_depth depthc;
unsigned int feature;
struct hwc_inital_info hwc_info;
struct bcsh_info bcsh;
unsigned int reserve[128];
struct lut_data mlutdata;
};
```

```c
struct disp_info main;
struct disp_info aux;
```

上記は、第8KBアドレス範囲を占める。この範囲は、オフセット8KBで始まる。 sizeof(disp_info)は8KBではないので、補助アクセスの前に、別々にレコードを読み書きする。 図は、drm_display_mode52B、overscan12B、format4B、depth4B、feature4B、hwc_inital_info140B、bcsh8B、reserve512B、lut_data6KB+4をラベル付けます。 これらは、検証済みのABI:theではないソースコードのラベルで、lut_dataには16ビットサイズと31024-entry16-bit配列があり、実際のSDKヘッダーに対するアライメント/レイアウトを確認しています。

![主要な/auxの仕切りのレイアウト](/docs/rockchip-android-box-display/images/partition-layout.webp)

主/aux の仕切りのレイアウト - 元の源図; PDF ページ 9 (CN)。

#### 2.3.2 disp_info フィールド {#232-disp_info-fields}

drm_display_modeは解像度のタイミングを蓄えています。クロックはkHzです。オーバースキャンは、スケーリング限界とエッジ値を保存します。

```c
struct drm_display_mode {
/* Proposed mode values */
int clock; /* in kHz */
int hdisplay;
int hsync_start;
int hsync_end;
int htotal;
int vdisplay;
int vsync_start;
int vsync_end;
int vtotal;
int vrefresh;
int vscan;
unsigned int flags;
int picture_aspect_ratio;
};
```

```c
struct overscan {
unsigned int maxvalue;
unsigned short leftscale;
unsigned short rightscale;
unsigned short topscale;
unsigned short bottomscale;
};
```

output_formatはカラーフォーマットを選択します。 プロパティ文字列 自動でoutput_ycbcr_high_subsamplingを選択します。 設定は YCbCr444 > YCbCr422 > YCbCr420 > RGB;低い優先順位は順序を逆転させます。 output_depthはビット深さを選びます;自動選択自動。

```c
enum output_format {
output_rgb=0,
output_ycbcr444=1,
output_ycbcr422=2,
output_ycbcr420=3,
output_ycbcr_high_subsampling=4, // (YCbCr444 > YCbCr422 > YCbCr420 > RGB)
output_ycbcr_low_subsampling=5 , // (RGB > YCbCr420 > YCbCr422 > YCbCr444)
invalid_output=6,
};
```

```c
enum output_depth{
Automatic=0,
depth_24bit=8,
depth_30bit=10,
};
```

機能制御自動決断/色、HDCP1.xおよび決断のホワイトリストのろ過。 hwc_inital_infoはフレームバッファ幅/高さ、fps を設定し、プライマリ/補助デバイスを取り付けます。デバイス例:HDMI-A、TV;fps はフレームレートを制限できます。

```c
#define RESOLUTION_AUTO (1<<0)
#define COLOR_AUTO (1<<1)
#define HDCP1X_EN (1<<2)
#define RESOLUTION_WHITE_EN (1<<3)
```

```c
struct hwc_inital_info{
char device[128];
unsigned int framebuffer_width;
unsigned int framebuffer_height;
float fps;
};
```

bcsh_info は、range0～100 の全てのデフォルト値です。reserve[128] は、将来の使用のために予約されます。 lut_dataはRGBの検索テーブルを貯えます;サイズは各テーブル、maximum1024の値の数です。

```c
struct bcsh_info {
unsigned short brightness;
unsigned short contrast;
unsigned short saturation;
unsigned short hue;
};
```

```c
unsigned int reserve[128];
```

```c
struct lut_data{
uint16_t size;
uint16_t lred[1024];
uint16_t lgreen[1024];
uint16_t lblue[1024];
};
```

#### 2.3.3 バックアップエリア {#233-backup-area}

工場出荷時の設定は、初期設定をそのまま保存し、初期設定を解除します。 図は、同じ8KBの分離で、その半分の最初の16KBにmain_backupとAUX_backupを配置します。

![バックアップレイアウト](/docs/rockchip-android-box-display/images/backup-layout.webp)

バックアップレイアウト - 元のソース図、PDFページ11(CN)。

### 2.4 デバッグ情報 {#24-debug-information}

| 読み取り専用プロパティ | 意味 |
| --- | --- |
| ベンダー.hwc.device.main | 現在の第一次出力インターフェイス |
| ベンダー.hwc.device.aux | 現在の補助出力インターフェイス |

利用条件 <code>logcat &#124; grep BP</code> ブート時に正しくBaseparameterを読み込むかどうかを確認する

```sh
logcat | grep BP
```

### 2.5 よくある質問:1280×720フレームバッファ {#25-faq1280720-framebuffer}

ソース手順:a)get root;b)reset パーティション;c)write 設定;d)print を確認し、;e)export イメージをエクスポートし、ホストに引きます。 警告:-R2は、バックアップを含むパーティションをリセットします。この例を適用する前に、既存のデータをバックアップします。 以下は、ここでは実行されていないドキュメンタリーです。

```sh
su
saveBaseParameter -R 2
saveBaseParameter -d 0 -f 1280x720@60 -D "HDMI-A,TV" -c Auto -u 2 -o "100,100,100,100" -b "50,50,50,50"
saveBaseParameter -p
saveBaseParameter -t /sdcard/baseparameter.img
adb pull /sdcard/baseparameter.img
```

f) 生成された baseparameter.img、再起動および点検を点滅して下さい <code>logcat &#124; grep BP</code> HWC の値を確認します。g)SDK にイメージを置き、たとえば device/rockchip/rk3328/baseparameter.img では、次の BoardConfig の変更と再構築を行います。 ソースは、2つのプリントライン上に追加された割り当てをラップしました。 1つは、割り当てを作るために下で結合されます。

```diff
diff --git a/rk3328_box/BoardConfig.mk b/rk3328_box/BoardConfig.mk
index 3831ce8..f151fe7 100755
--- a/rk3328_box/BoardConfig.mk
+++ b/rk3328_box/BoardConfig.mk
@@ -16,6 +16,8 @@
TARGET_BOARD_PLATFORM_PRODUCT := box
+TARGET_BASE_PARAMETER_IMAGE := device/rockchip/rk3328/baseparameter.img
+
# Use the non-open-source parts, if they're present
-include vendor/rockchip/rk3328/BoardConfigVendor.mk
-include device/rockchip/common/BoardConfig.mk
```

{% endraw %}
