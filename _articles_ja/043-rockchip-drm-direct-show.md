---
title: 'Rockchip DRM ダイレクト ショー: カーネル表示 API とカーネル ロゴ'
description: カーネル ディスプレイ API、バッファ フィールド、自動テスト、カーネル ロゴ設定をカバーする完全な Rockchip DRM Direct Show リファレンス。
translation_key: 043-rockchip-drm-direct-show
slug: 043-rockchip-drm-direct-show
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- DRM
- ダイレクトショー
- カーネルのロゴ
- RK356X
- RK3588
keywords: ArmSoM Rockchip DRM 直接表示カーネルロゴ RK356X RK3588
excerpt: カーネル ディスプレイ API、バッファ フィールド、自動テスト、カーネル ロゴ設定をカバーする完全な Rockchip DRM Direct Show リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip DRM ダイレクト ショー: カーネル表示 API とカーネル ロゴ

## ArmSoM の適用性 {#armsom-applicability}

これは、ArmSoMハードウェアテストレポートではなく、ベンダープラットフォームリファレンスです。 ソースは、RK356X / RK3588をカバーし、対応するRockchip BSPはLinuxカーネル 5.10以降を使用して。 対象ボードのSoC、SDKブランチ、DRM Direct Show APIを確認し、出力と平面名を表示します。 十分に最近のカーネルだけでは、任意のメインラインカーネルやすべてのArmSoMボードで非日常的にサポートしません。 ハードウェア検証は行われません。

出典: 中国語の *Rockchip DRM Direct Show 開発者ガイド*、V1.0.0、8 ページ。英語の PDF は提供されませんでした。完全な技術本体は中国語から英語とロシア語に翻訳されました。 3 つのバージョンはすべて、中国語の PDF の元の図を使用しています。技術的以外の表紙資料、対象読者および改訂履歴は削除されました。 [編集後記](/docs/rockchip-drm-direct-show/EDITORIAL-NOTES.md)。 [ArmSoM の公式ドキュメント](https://docs.armsom.org/) に対してボードの適合性を確認してください。

## まえがきと製品バージョン {#preface-and-product-version}

このガイドでは、Rockchip DRM ディスプレイ ドライバー フレームワークによって提供されるカーネル空間のディスプレイ送信インターフェイスについて説明します。一般的な用途には、高速画像表示、カーネル ロゴ表示、自動テストなどがあります。

| チップ | カーネルのバージョン |
| --- | --- |
| RK356X/RK3588 | Linuxカーネル5.10以降 |

## 1. . API および使用を直接表示して下さい {#1-direct-show-apis-and-usage}

### 1.1 APIの説明 {#11-api-descriptions}

#### 1.1.1 DRM デバイスを取得する {#111-obtain-the-drm-device}

```c
struct drm_device *rockchip_drm_get_dev(void);
```

DRM デバイスを取得します。後続のバッファの割り当てと解放、crtc とプレーンの取得、および表示の送信にはすべてこのデバイスが必要です。

#### 1.1.2 メモリの割り当て {#112-allocate-memory}

```c
int rockchip_drm_direct_show_alloc_buffer(struct drm_device *drm,
                                         struct rockchip_drm_direct_show_buffer *buffer)
```

バッファ入力:

| 変数 | 説明 |
| --- | --- |
| 幅 | バッファ幅 (ピクセル単位) |
| 高さ | バッファーの高さ (ピクセル単位) |
| pixel_format | バッファフォーマット。 `include/uapi/drm/drm_fourcc.h` の定義を参照 |
| 旗 | バッファタイプを指定します。デフォルト値 0 では、分散した非連続メモリが選択されます。 `ROCKCHIP_BO_CONTIG` は連続したメモリを選択します |

バッファ出力:

| 変数 | 説明 |
| --- | --- |
| bpp | `buffer->pixel_format` から導出されるピクセルあたりのビット数 |
| ピッチ[3] | `buffer->width`、`buffer->pixel_format`、および配置規則から導出されるバッファの仮想幅 |
| vir_addr[3] | 割り当てられたバッファのカーネル空間仮想アドレス |
| phy_addr[3] | 割り当てられたバッファの物理アドレス |
| rk_gem_obj | Rockchip DRM gem ドライバーがこのバッファーを管理するために使用する抽象化 |
| FB | DRM プレーン表示用のこのバッファの抽象化 |
| dmabuf_fd | この緩衝から出力されるdmabuf_fdは他のモジュールによって潜在的に使用しました |

`buffer->pitch[3]`、`buffer->vir_addr[3]`、`buffer->phy_addr[3]`の場合、`buffer->pitch[3]`をデフォルトで使用:RGBは`buffer->pitch[0]`を使用しています。 NV12には2つの平面があり、`buffer->pitch[0]`と`buffer->pitch[1]`を使用します。 3つの平面のフォーマットは`buffer->pitch[0]`、`buffer->pitch[1]`および`buffer->pitch[2]`を使用します。

#### 1.1.3 crtc を取得する {#113-obtain-the-crtc}

```c
struct drm_crtc *rockchip_drm_direct_show_get_crtc(struct drm_device *drm)
```

現在使用されている crtc を取得します。

#### 1.1.4 平面の取得 {#114-obtain-the-plane}

```c
struct drm_plane *rockchip_drm_direct_show_get_plane(struct drm_device *drm,
                                                  char *name)
```

表示用の名前に対応するプレーンを取得します。たとえば、Esmart0-win0 を取得します。

```c
plane = rockchip_drm_direct_show_get_plane(drm_dev, "Esmart0-win0")
```

#### 1.1.5 表示用に送信する {#115-submit-for-display}

```c
int rockchip_drm_direct_show_commit(struct drm_device *drm,
                                    struct rockchip_drm_direct_show_commit_info *commit_info)
```

| commit_info変数 | 説明 |
| --- | --- |
| crtc | 送信先の crtc を指定します |
| 飛行機 | 送信する平面を指定します |
| バッファ | 表示のために送信されたバッファ |
| top_zpos | false: デフォルト構成を使用します。 true: 一番上に配置します |
| src_x/src_y/src_w/src_h | 表示に使用されるバッファ領域のオフセットとサイズ。下の図を参照してください |
| dst_x/dst_y/dst_w/dst_h | 画面上の現在のプレーンの位置とサイズ。下の図を参照してください |

![元の中国語-PDF図: ソースフレームバッファ領域と目的地の画面オフセットと寸法](/docs/rockchip-drm-direct-show/assets/cn-p6-X55.webp)

#### 1.1.6 飛行機を無効にする {#116-disable-the-plane}

```c
int rockchip_drm_direct_show_disable_plane(struct drm_device *drm,
                                         struct drm_plane *plane)
```

現在の平面を表示する必要がなくなった場合、このインターフェイスはその表示を無効にします。

#### 1.1.7 メモリの解放 {#117-release-memory}

```c
void rockchip_drm_direct_show_free_buffer(struct drm_device *drm,
                                        struct rockchip_drm_direct_show_buffer *buffer)
```

プレーンを無効にした後、バッファが不要になった場合は、このインターフェイスを使用してバッファ メモリを解放し、再利用します。

### 1.2 使用順序 {#12-usage-sequence}

Rockchip DRM ダイレクト ショーはデフォルトでは無効になっています。必要に応じて、`rockchip_defconfig` で有効にします。

```diff
diff --git a/arch/arm64/configs/rockchip_defconfig b/arch/arm64/configs/rockchip_defconfig
index b1c92060c6f9..2e3091f8631f 100644
--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -588,6 +588,8 @@ CONFIG_DRM_IGNORE_IOTCL_PERMIT=y
 CONFIG_DRM_DP_AUX_CHARDEV=y
 CONFIG_DRM_LOAD_EDID_FIRMWARE=y
 CONFIG_DRM_ROCKCHIP=y
+CONFIG_ROCKCHIP_DRM_DIRECT_SHOW=y
```

基本的な使用手順は次の 7 つのステップで構成されます。

1. drmデバイスを取得します。
2. 必要な形式とサイズのバッファを割り当てます。
3. 必要な画像を割り当てられたバッファに描画します。
4. CRTC とプレーンを取得します。
5. 表示用に送信します。
6. 表示が不要になった場合は、プレーンを無効にします。
7. メモリを解放して再利用します。

## 2. . 自動テストケース {#2-automated-test-case}

Rockchip DRM 自動テスト プログラムは、Rockchip DRM Direct Show を使用して実装されます。開発者は、これをリファレンスとして、または Rockchip DRM ドライバーの自動テスト プログラムとして使用できます。この機能はデフォルトでは無効になっています。 `rockchip_defconfig` で有効にします:

```diff
diff --git a/arch/arm64/configs/rockchip_defconfig b/arch/arm64/configs/rockchip_defconfig
index b1c92060c6f9..2e3091f8631f 100644
--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -588,6 +588,8 @@ CONFIG_DRM_IGNORE_IOTCL_PERMIT=y
 CONFIG_DRM_DP_AUX_CHARDEV=y
 CONFIG_DRM_LOAD_EDID_FIRMWARE=y
 CONFIG_DRM_ROCKCHIP=y
 CONFIG_ROCKCHIP_DRM_DIRECT_SHOW=y
+CONFIG_ROCKCHIP_DRM_SELF_TEST=y
```

## 3. . カーネルロゴ表示 {#3-kernel-logo-display}

一部の製品は、Rockchip の公式 U-Boot を使用していないか、または別の理由で U-Boot ロゴの表示を有効にできませんが、それでもカーネル ロゴが必要です。これを実装するには、Direct Show 自動テスト プログラムを変更します。

```diff
diff --git a/drivers/gpu/drm/rockchip/rockchip_drm_self_test.c b/drivers/gpu/drm/rockchip/rockchip_drm_self_test.c
index 74c395441e96..355632125914 100644
--- a/drivers/gpu/drm/rockchip/rockchip_drm_self_test.c
+++ b/drivers/gpu/drm/rockchip/rockchip_drm_self_test.c
@@ -20,7 +20,7 @@
 #include "kernel_logo_img.h"
 
-#define USE_BUFFER_NUM 2
+#define USE_BUFFER_NUM 1
 #define BUFFER_WIDTH 652
 #define BUFFER_HEIGHT 268
 #define BUFFER_FORMAT DRM_FORMAT_RGB565 /* DRM_FORMAT_RGB565/DRM_FORMAT_XRGB8888/DRM_FORMAT_NV12 */
@@ -159,7 +159,7 @@ static void rockchip_drm_self_test_commit(struct work_struct *work)
             goto free_buffer;
        }
 
-#if 1 /* for self test pattern */
+#if 0 /* for self test pattern */
        /* commit to display */
        do {
             u32 i = 0;
```

ここで、`kernel_logo_img.h`には、BMP ファイルを bmp2hex などで変換して生成されたデータが格納されます。実際の画像に合わせて、`BUFFER_WIDTH`、`BUFFER_HEIGHT`、`BUFFER_FORMAT` マクロを調整します。

適切な bmp2hex ツールが利用できない場合は、[ソースによって指定された Rockchip Redmine ドキュメント エントリ](https://redmine.rock-chips.com/documents/97) で bmp2hex を検索してください。アカウントへのアクセスが必要な場合があります。

> 編集者注: diff ブロックはソースからの抜粋です。元のハンク数とコンテキストは保持されます。完全なパッチとして適用されることは保証されていません。 API の例では、ソースのセミコロンの有無が保持されます。一致する BSP を確認してください。編集メモを参照してください。

{% endraw %}
