---
title: 'Rockchip RGA IM2D API: ハードウェア機能、インターフェイス、例'
description: 'Rockchip RGA IM2D API: ハードウェア機能、インターフェース、例 — V2.2.7.'
translation_key: 129-rockchip-rga-im2d-api
slug: 129-rockchip-rga-im2d-api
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
- IM2D
- ライブラリー
excerpt: 'Rockchip RGA IM2D API: ハードウェア機能、インターフェース、例 — V2.2.7.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Rockchip RGA IM2D API V2.2.7(82中国語と79英語ページ)の技術的な章を完了します。このArmSoMプラットフォームリファレンスは、ボードSOC RGAバージョン、SDK/BSP、マッチングリブガ/カーネルドライバとメモリ/フォーマット制約をチェックする必要があります。ArmSoMボード上のユニバーサルサポートは不可欠ではありません。単一のカーネルバージョンが指定されていません。第2章では、ドライバーの互換性を提供します。 いいえArmSoMハードウェア検証が行われました。 パフォーマンス値は、ArmSoMのログとログは参照されません。

> ソースの問題は保持: impyramind/impyramid と imfilp/imflip のスペルの違い; imcvtcolorTask の prose は翻訳を言います; §5.3.12 はデフォルト IM_ALPHA_BLEND_DST を SRC_OVER に §3.15 デフォルトで述べています。OSD のテーブルは内部/外部のガイダンスを EXTERNAL/INTERNAL にマップします。 元の bule、RK_FORMA_A8、RK1103B および RK1108 の綴りは SDK の検証を要求します。ハードウェアテーブルは右でクリップされます: 目に見える RGA3 テキスト 3 (pa によって... suffix を推測することなく保持されます。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipリブガ](https://github.com/airockchip/librga)

## 1. . プロフィール {#1-overview}

RGA(Raster Graphic Acceleration Unit)は、ポイント/ラインの描画、画像のスケーリング、回転、bitBlt、アルファブレンドなどの一般的な操作のための独立した2Dハードウェアアクセラレータです。

### 1.1 設計仕様 {#11-design-specifications}

| バージョン | 郵便番号 | チップ | ソース分 | ソース最大 | 目的地の分 | 宛先の最大 | 機能 | ピクセル/サイクル |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RGA1 | パガニ | RK3066 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 回転 X/Y ミラーの作物の 1/2~8 スケールのアルファ ブレンド色のキー色は ROP IOMMU (32bit)を満たします | 1 |
| RGA1 | Jaguar Plus と の | RK3188 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 回転 X/Y ミラーの作物の 1/2~8 スケールのアルファ ブレンド色のキー色は ROP IOMMU (32bit)を満たします | 1 |
| RGA1 | ビートルズ | RK2926/2928 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 回転 X/Y ミラーの作物の 1/2~8 スケールのアルファ ブレンド色のキー色は ROP IOMMU (32bit)を満たします | 1 |
| RGA1 | ビートルズプラス | RK3026/3028 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 回転 X/Y ミラーの作物の 1/2~8 スケールのアルファ ブレンド色のキー色は ROP IOMMU (32bit)を満たします | 1 |
| RGA1_plus | アウディ | RK3128 | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 回転 X/Y ミラーの作物の 1/2~8 スケール アルファ ブレンド色のキー色の盛り土色パレット IOMMU (32bit) | 1 |
| RGA1_plus | グラフィニチャー | ソフィア3gr | 2x2 | 8192x8192 | 2x2 | 2048x2048 | 90/180/270 回転 X/Y ミラーの作物の 1/2~8 スケール アルファ ブレンド色のキー色の盛り土色パレット IOMMU (32bit) | 1 |
| RGA2 | リンカーン | RK3288/3288w | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 盛り土 色 パレット ROP IOMMU(32bit) | 2 |
| RGA2 | カリコーン | RK3190 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 盛り土 色 パレット ROP IOMMU(32bit) | 2 |
| RGA2-Lite0の特長 | メイバッハ | RK3368 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/8~8 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 盛り土 色 パレット ROP IOMMU(32bit) | 2 |
| RGA2-Lite0の特長 | BMW | RK3366 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/8~8 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 盛り土 色 パレット ROP IOMMU(32bit) | 2 |

| バージョン | 郵便番号 | チップ | ソース分 | ソース最大 | 目的地の分 | 宛先の最大 | 機能 | ピクセル/サイクル |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RGA2-Lite1の特長 | ベンツ | RK3228 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/8~8 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 盛り土 色 パレット IOMMU(32bit) | 2 |
| RGA2-Lite1の特長 | 無限の | RK3228H | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/8~8 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 盛り土 色 パレット IOMMU(32bit) | 2 |
| RGA2-Lite1の特長 | ガミニ | RK3326 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/8~8 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 盛り土 色 パレット IOMMU(32bit) | 2 |
| RGA2-Lite1の特長 | ライオン | RK1808 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/8~8 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 盛り土 色 パレット IOMMU(32bit) | 2 |
| RGA2-Lite2の特長 | リブラ | RK3506 | 2x2 | 1280x8192 | 2x2 | 1280x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 盛り土 色 パレット ガッションの毛布 alpha-8bit | 2 |
| RGA2-Lite3の特長 | パスター | RK1103B | 2x2 | 2880x8192 | 2x2 | 2880x8192 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear)スケールダウン(bi-linear/average) 色の盛り土 | 2 |
| RGA2- 強化 | モークレン | RK3399 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 色の盛り土 色のパレット ROP (RV1108/RV1109/RK3566 のためのNA) NN の量子は(RK3399/RV1108) osd (だけ) RV1106/RV1103/RK3562/RK3528)モザイク(RV1106/RV1103/RK3562/RK3528だけ) IOMMU(32bit、 RK3528/RK3562is 40bit、RV1106/1103)のためのNA | 2 |
| RGA2- 強化 | メルキュリー | RK1108 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 色の盛り土 色のパレット ROP (RV1108/RV1109/RK3566 のためのNA) NN の量子は(RK3399/RV1108) osd (だけ) RV1106/RV1103/RK3562/RK3528)モザイク(RV1106/RV1103/RK3562/RK3528だけ) IOMMU(32bit、 RK3528/RK3562is 40bit、RV1106/1103)のためのNA | 2 |
| RGA2- 強化 | プマウ | RV1126/RV1109 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 色の盛り土 色のパレット ROP (RV1108/RV1109/RK3566 のためのNA) NN の量子は(RK3399/RV1108) osd (だけ) RV1106/RV1103/RK3562/RK3528)モザイク(RV1106/RV1103/RK3562/RK3528だけ) IOMMU(32bit、 RK3528/RK3562is 40bit、RV1106/1103)のためのNA | 2 |
| RGA2- 強化 | skylarkV2 | RK3566/RK3568 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 色の盛り土 色のパレット ROP (RV1108/RV1109/RK3566 のためのNA) NN の量子は(RK3399/RV1108) osd (だけ) RV1106/RV1103/RK3562/RK3528)モザイク(RV1106/RV1103/RK3562/RK3528だけ) IOMMU(32bit、 RK3528/RK3562is 40bit、RV1106/1103)のためのNA | 2 |
| RGA2- 強化 | オリオン | RK3588 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 色の盛り土 色のパレット ROP (RV1108/RV1109/RK3566 のためのNA) NN の量子は(RK3399/RV1108) osd (だけ) RV1106/RV1103/RK3562/RK3528)モザイク(RV1106/RV1103/RK3562/RK3528だけ) IOMMU(32bit、 RK3528/RK3562is 40bit、RV1106/1103)のためのNA | 2 |
| RGA2- 強化 | ツイート | RV1106/1103 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 色の盛り土 色のパレット ROP (RV1108/RV1109/RK3566 のためのNA) NN の量子は(RK3399/RV1108) osd (だけ) RV1106/RV1103/RK3562/RK3528)モザイク(RV1106/RV1103/RK3562/RK3528だけ) IOMMU(32bit、 RK3528/RK3562is 40bit、RV1106/1103)のためのNA | 2 |
| RGA2- 強化 | ブルガリア | RK3528 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 色の盛り土 色のパレット ROP (RV1108/RV1109/RK3566 のためのNA) NN の量子は(RK3399/RV1108) osd (だけ) RV1106/RV1103/RK3562/RK3528)モザイク(RV1106/RV1103/RK3562/RK3528だけ) IOMMU(32bit、 RK3528/RK3562is 40bit、RV1106/1103)のためのNA | 2 |
| RGA2- 強化 | シュナイプ | RK3562 | 2x2 | 8192x8192 | 2x2 | 4096x4096 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(平均) アルファブレンド色のキー 色 色の盛り土 色のパレット ROP (RV1108/RV1109/RK3566 のためのNA) NN の量子は(RK3399/RV1108) osd (だけ) RV1106/RV1103/RK3562/RK3528)モザイク(RV1106/RV1103/RK3562/RK3528だけ) IOMMU(32bit、 RK3528/RK3562is 40bit、RV1106/1103)のためのNA | 2 |

| バージョン | 郵便番号 | チップ | ソース分 | ソース最大 | 目的地の分 | 宛先の最大 | 機能 | ピクセル/サイクル |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RGA2-Pro - カスタマイズ | ハーロン | RK3576 | 2x2 | 8192x8192 | 2x2 | 8192x8192 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(bi-linear/average) アルファブレンド色のキー 色 色の盛り土 ROP の押されたモザイク(RK3576だけ) ARGB5551 アルファ ビット マップ rkfbc64x4 入力(RK3576だけ) afbc32x8 入力(splitt) モード、RK3576だけ) tile4x4 (RV1126Bだけ入力) IOMMU (40bit) | 2 |
| RGA2-Pro - カスタマイズ | サインイン | RV1126B | 2x2 | 8192x8192 | 2x2 | 8192x8192 | 90/180/270 回転 X/Y ミラーの作物 1/16~16 スケールのスケールアップ(bi-linear/bi-cubic)スケールダウン(bi-linear/average) アルファブレンド色のキー 色 色の盛り土 ROP の押されたモザイク(RK3576だけ) ARGB5551 アルファ ビット マップ rkfbc64x4 入力(RK3576だけ) afbc32x8 入力(splitt) モード、RK3576だけ) tile4x4 (RV1126Bだけ入力) IOMMU (40bit) | 2 |
| RGA3 | オリオン | RK3588 | 68x2 | 8176x8176 | 68x2 | 8128x8128 | 90/180/270 回転 X/Y ミラーの作物 1/8~8 スケールのスケールアップ(bi-cubic)スケールダウン(平均)アルファは色のキー afbc16x16 IOMMU (40bit)を混合します | 3 (別紙...;2(スケール) |

注:

1) クロックサイクルあたりのピクセル処理は理論的値です。実際のパフォーマンスは、帯域幅、ハードウェア周波数、その他の要因によって異なります。テーブルは参照のみです。

2) 最小入力解像度の制限に加えて、各チャネル上の実際の動作矩形の幅と高さは、すべて少なくとも2でなければなりません。

3) RGA アドレスのアドレスは、IOMMU アドレス幅に関連しています。例えば、32ビット IOMMU を持つ RGA は 0–4G 範囲でのみ物理メモリをアドレス化できます。

### 1.2 対応する画像形式 {#12-supported-image-formats}

ピクセル形式変換:BT.601/BT.709/BT.2020 (BT.2020 RGA3のみ)。 ダイザー操作。

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA1 | パガニ | RK3066 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_BPP1 RK_FORMAT_BPP2 RK_FORMAT_BPP4 RK_FORMAT_BPP8 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP (Blur/sharpnessのみ) RK_FORMAT_YCrCb_420_SP (Blur/sharpnessのみ) RK_FORMAT_YCbCr_422_SP (Blur/sharpnessのみ) RK_FORMAT_YCrCb_422_SP (Blur/sharpnessのみ) RK_FORMAT_YCbCr_420_P (Blur/sharpnessのみ) RK_FORMAT_YCrCb_420_P (Blur/sharpnessのみ) RK_FORMAT_YCbCr_422_P (Blur/sharpnessのみ) RK_FORMAT_YCrCb_422_P (Blur/sharpnessのみ) |
|  | Jaguar Plus と の | RK3188 |  |  |
|  | ビートルズ | RK2926/2928 |  |  |
|  | ビートルズプラス | RK3026/3028 |  |  |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA1_plus | アウディ | RK3128 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_BPP1 RK_FORMAT_BPP2 RK_FORMAT_BPP4 RK_FORMAT_BPP8 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP (アルファなしの通常のビットブレットのみ) RK_FORMAT_YCrCb_420_SP (アルファなしの通常のビットブレットのみ) RK_FORMAT_YCbCr_422_SP (アルファなしの通常のビットブレットのみ) RK_FORMAT_YCrCb_422_SP (アルファなしの通常のビットブレットのみ) RK_FORMAT_YCbCr_420_P (アルファなしの通常のビットブレットのみ) RK_FORMAT_YCrCb_420_P (アルファなしの通常のビットブレットのみ) RK_FORMAT_YCbCr_422_P (アルファなしの通常のビットブレットのみ) RK_FORMAT_YCrCb_422_P (アルファなしの通常のビットブレットのみ) |
|  | グラフィニチャー | ソフィア3gr |  |  |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA2 | リンカーン | RK3288/3288w | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_BPP1 (カラーパレットのみ) RK_FORMAT_BPP2 (カラーパレットのみ) RK_FORMAT_BPP4 (カラーパレットのみ) RK_FORMAT_BPP8 (カラーパレットのみ) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P |
|  | カリコーン | RK3190 |  |  |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA2-Lite0の特長 | メイバッハ | RK3368 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_BPP1 (カラーパレットのみ) RK_FORMAT_BPP2 (カラーパレットのみ) RK_FORMAT_BPP4 (カラーパレットのみ) RK_FORMAT_BPP8 (カラーパレットのみ) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P |
|  | BMW | RK3366 |  |  |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA2ライト1 | ベンツ | RK3228 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_RGBA_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMAT_BPP1 (カラーパレットのみ) RK_FORMAT_BPP2 (カラーパレットのみ) RK_FORMAT_BPP4 (カラーパレットのみ) RK_FORMAT_BPP8 (カラーパレットのみ) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P |
|  | 無限の | RK3228H |  |  |
|  | ガミニ | RK3326 |  |  |
|  | ライオン | RK1808 |  |  |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA2ライト2 | リブラ | RK3506 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMAT_A8 RK_FORMAT_BPP1 (カラーパレットのみ) RK_FORMAT_BPP2 (カラーパレットのみ) RK_FORMAT_BPP4 (カラーパレットのみ) RK_FORMAT_BPP8 (カラーパレットのみ) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_Y4 |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA2ライト2 | パスター | RV1103B | RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 | RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA2- 強化 | モークレン | RK3399 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMAT_BPP1 (カラーパレットのみ) RK_FORMAT_BPP2 (カラーパレットのみ) RK_FORMAT_BPP4 (カラーパレットのみ) RK_FORMAT_BPP8 (カラーパレットのみ) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 |
|  | メルキュリー | RK1108 |  |  |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
|  | プマウ | RV1126/ RV1109 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMAT_BPP1 (カラーパレットのみ) RK_FORMAT_BPP2 (カラーパレットのみ) RK_FORMAT_BPP4 (カラーパレットのみ) RK_FORMAT_BPP8 (カラーパレットのみ) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_Y4 |
|  | skylarkV2 | RK3566/RK3568 |  |  |
|  | オリオン | RK3588 |  |  |
|  |  |  |  |  |
|  | ツイート | RV1106/1103 |  |  |
|  | ブルガリア | RK3528 |  |  |
|  | シュナイプ | RK3562 |  |  |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA2-Pro - カスタマイズ | ハーロン | RK3576 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_444_SP RK_FORMAT_YCrCb_444_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B RK_FORMA_A8 (アルファブレンド用srcのみ) RK_FORMAT_BPP1 (カラーパレットのみ) RK_FORMAT_BPP2 (カラーパレットのみ) RK_FORMAT_BPP4 (カラーパレットのみ) RK_FORMAT_BPP8 (カラーパレットのみ) | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_444_SP RK_FORMAT_YCrCb_444_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_400 RK_FORMAT_Y4 (のみ) RK3576) RK_FORMAT_Y8 (のみ) RK3576) |
|  | サインイン | RV1126B |  |  |

| バージョン | 郵便番号 | チップ | 入力データ形式 | 出力データ形式 |
| --- | --- | --- | --- | --- |
| RGA3 | オリオン | RK3588 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B |

注:

1) RK_FORMAT_YCbCr_400はYUVのYチャンネルのみを使用し、一般的に256(2^8)グレーレベルです。 YUV形式なので、RGB / YUV変換中に色空間設定を確認してください。 完全な256レベルのグレースケールイメージのために、変換中にフルレンジを設定します。

2) RK_FORMAT_Y4はYUVのYチャンネルのみを使用し、一般的に16(2^4)グレーレベルのために4ビットにダイザーします。 RK_FORMAT_YCbCr_400と同じ色のスペースの注意事項が適用されます。 RK_FORMAT_Y8はRK_FORMAT_Y4と似ています。同様に4ビット以上が有効なデータが4ビット以上あります。ただし、4ビット未満の方が無効です。

### 1.3 画像フォーマットアライメント {#13-image-format-alignment}

| バージョン | Byte_stride | フォーマット | アレンジ |
| --- | --- | --- | --- |
| RGA1 RGA1プラス | 4 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 | 縦横方向の支柱のための直線の条件無し。 |
|  |  | RK_FORMAT_RGBA_4444 RK_FORMAT_BGRA_4444 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_RGBA_5551 RK_FORMAT_BGRA_5551 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 | 縦横の stride は 2 に整列されなければなりません。 |
|  |  | RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 | 縦横の stride は 4 に整列されなければなりません。 |
|  |  | RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P | 幅のstrideは4に合わせなければなりません;x_offset、y_offset、幅、高さ、高さのstrideは2に合わせなければなりません。 |

| RGA2 RGA2-Lite0 RGA2-Lite1 RGA2-Lite2 RGA2-Lite3 RGA2-高めるRGA2-Pro | 4 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 | 縦横方向の支柱のための直線の条件無し。 |
| --- | --- | --- | --- |
|  |  | RK_FORMAT_RGBA_4444 RK_FORMAT_BGRA_4444 RK_FORMAT_ARGB_4444 RK_FORMAT_ABGR_4444 RK_FORMAT_RGBA_5551 RK_FORMAT_BGRA_5551 RK_FORMAT_ARGB_5551 RK_FORMAT_ABGR_5551 RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 | 縦横の stride は 2 に整列されなければなりません。 |
|  |  | RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 RK_FORMAT_YUYV_420 RK_FORMAT_YVYU_420 RK_FORMAT_UYVY_420 RK_FORMAT_VYUY_420 | 幅のstrideは2に合わせなければなりません;x_offset、y_offset、幅、高さ、高さのstrideは2に合わせなければなりません。 |
|  |  | RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 RK_FORMAT_A8 | 縦横の stride は 4 に整列されなければなりません。 |
|  |  | RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP RK_FORMAT_YCbCr_444_SP RK_FORMAT_YCrCb_444_SP RK_FORMAT_YCbCr_420_P RK_FORMAT_YCrCb_420_P RK_FORMAT_YCbCr_422_P RK_FORMAT_YCrCb_422_P RK_FORMAT_YCbCr_400 RK_FORMAT_Y4 RK_FORMAT_Y8 | 幅のstrideは4に合わせなければなりません;x_offset、y_offset、幅、高さ、高さのstrideは2に合わせなければなりません。 |
|  |  | RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B | 幅の stride は 16 に整列しなければなりません; x_offset、y_offset は 64 に一直線に並べられなければなりません; 幅、高さ、高さの stride は 2. に合わせなければなりません。 |

| RGA3 | 16 | RK_FORMAT_RGBA_8888 RK_FORMAT_BGRA_8888 RK_FORMAT_ARGB_8888 RK_FORMAT_ABGR_8888 RK_FORMAT_RGBX_8888 RK_FORMAT_BGRX_8888 RK_FORMAT_XRGB_8888 RK_FORMAT_XBGR_8888 | 縦横の stride は 4 に整列されなければなりません。 |
| --- | --- | --- | --- |
|  |  | RK_FORMAT_RGB_565 RK_FORMAT_BGR_565 | 縦横の stride は 8 に整列されなければなりません。 |
|  |  | RK_FORMAT_YUYV_422 RK_FORMAT_YVYU_422 RK_FORMAT_UYVY_422 RK_FORMAT_VYUY_422 | 幅のstrideは8に合わせなければなりません;x_offset、y_offset、幅、高さ、高さのstrideは2に合わせなければなりません。 |
|  |  | RK_FORMAT_RGB_888 RK_FORMAT_BGR_888 | 縦横のストライドは16に整列しなければなりません。 |
|  |  | RK_FORMAT_YCbCr_420_SP RK_FORMAT_YCrCb_420_SP RK_FORMAT_YCbCr_422_SP RK_FORMAT_YCrCb_422_SP | 幅のstrideは16に整列されなければなりません;x_offset、y_offset、幅、高さ、高さのstrideは2に合わせなければなりません。 |
|  |  | RK_FORMAT_YCbCr_420_SP_10B RK_FORMAT_YCrCb_420_SP_10B RK_FORMAT_YCbCr_422_SP_10B RK_FORMAT_YCrCb_422_SP_10B | 幅のstrideは64に合わせなければなりません;x_offset、y_offsetは4に整列されなければなりません;幅、高さ、高さのstrideは2に合わせなければなりません。 |
|  |  | FBCモード | 上記のフォーマットアライメントに加えて、幅のstride、高さのstrideは16に整列する必要があります。 |
|  |  | TILE8*8モード | 上記のフォーマットアライメントに加えて、幅、高さは8に整列する必要があります。 入力チャンネル幅のストライド、高さのストライドは16に整列する必要があります。 |

注:

1) 直線式: lcm (bpp、byte_stride * 8)/ pixel_stride。

2) プラットフォームには複数のハードウェアバージョンが含まれている場合、librgaはハードウェアの活用を確実にするために厳しいアライメント要件を強制します。

## 2. . コンテンツ {#2-versions}

RGAサポートライブラリlibrga.soは、新しい機能、互換性の変更、修正を区別するルールに従ってバージョンを更新します。 いくつかのバージョンクエリメソッドは、開発者が現在のライブラリが環境に適しているかどうかを判断するのに役立ちます。 詳細な変更と違いは、ソースツリールートでCHANGLOG.mdにあります。

### 2.1 ライブラリAPIバージョン {#21-librga-api-version}

#### 2.1.1 バージョン形式と増分ルール {#211-version-format-and-increment-rules}

##### 2.1.1.1 バージョン形式 {#2111-version-format}

```text
major.minor.revision_[build]
```

例:

1.0.0_[0]

##### 2.1.1.2 投資規則 {#2112-increment-rules}

| 名前 | ルール |
| --- | --- |
| 主要分野 | メジャーバージョン:後方互換性のないリリース。 |
| マイナー | マイナーバージョン: 後方互換性のある機能 API の追加。 |
| 更新履歴 | 修正:後方互換の機能追加または重要なバグ修正。 |
| ビルド | ビルドバージョン: バックワード互換バグ修正。 |

#### 2.1.2 バージョンの問い合わせ {#212-querying-the-version}

##### 2.1.2.1 文字列を使用してクエリ {#2121-query-using-strings}

64ビットのAndroid Rの場合の例:

```text
:/# strings vendor/lib64/librga.so |grep rga_api |grep version
rga_api version 1.0.0_[0]
```

##### 2.1.2.2 ログ出力 {#2122-log-output}

それぞれのプロセスが RGA API を呼び出すときにバージョンが記録されます。

```text
rockchiprga: rga_api version 1.0.0_[0]
```

##### 2.1.2.3 API クエリ {#2123-api-query}

以下の API は、コードバージョン、ビルドバージョン、RGA ハードウェアバージョンを問い合わせます。 利用の詳細については、アプリケーションインターフェイスセクションを参照してください。

```text
querystring(RGA_VERSION);
```

文字列形式:

```text
RGA_api version : v1.0.0_[0]
RGA version : RGA_2_Enhance
```

##### 2.1.2.4 プロパティクエリ {#2124-property-query}

プロパティのクエリは、Android でのみサポートされ、プロセスが RGA と呼ばれる後だけ有効にし、プロパティを設定します。

```text
:/# getprop |grep rga
[vendor.rga_api.version]: [1.0.0_[0]]
```

### 2.2 ドライバーバージョン {#22-driver-version}

ドライバを介してRGAハードウェアにアクセスする librga。 ドライババージョンが使用中のlibgaバージョンでサポートされていることを確認してください。

#### 2.2.1 バージョン形式と増分ルール {#221-version-format-and-increment-rules}

##### 2.2.1.1 バージョン形式 {#2211-version-format}

```text
<driver_name>: v major.minor.revision
```

事例:

```text
RGA2 Device Driver: v2.1.0
RGA multicore Device Driver: v1.2.23
```

##### 2.2.1.2 投資ルール {#2212-increment-rules}

| 名前 | ルール |
| --- | --- |
| 主要分野 | メジャーバージョン:後方互換性のないリリース。 |
| マイナー | マイナーバージョン: 後方互換性のある機能 API の追加。 |
| 更新履歴 | 修正:後方互換の機能追加または重要なバグ修正。 |

#### 2.2.2 バージョンの問い合わせ {#222-querying-the-version}

##### 2.2.2.1 ブートログクエリ {#2221-boot-log-query}

起動後、RGAドライバの初期化ログに以下のコマンドを問い合わせます。一部の初期ドライバはバージョンを印刷しないため、このメソッドは一部のドライババージョンでのみ動作します。

```text
dmesg |grep rga
```

例:

```text
[ 2.382393] rga3_core0 fdb60000.rga: Adding to iommu group 2
[ 2.382651] rga: rga3_core0, irq = 33, match scheduler
[ 2.383058] rga: rga3_core0 hardware loaded successfully, hw_version:3.0.76831.
[ 2.383121] rga: rga3_core0 probe successfully
[ 2.383687] rga3_core1 fdb70000.rga: Adding to iommu group 3
[ 2.383917] rga: rga3_core1, irq = 34, match scheduler
[ 2.384313] rga: rga3_core1 hardware loaded successfully, hw_version:3.0.76831.
[ 2.384412] rga: rga3_core1 probe successfully
[ 2.384893] rga: rga2, irq = 35, match scheduler
[ 2.385238] rga: rga2 hardware loaded successfully, hw_version:3.2.63318.
[ 2.385257] rga: rga2 probe successfully
[ 2.385455] rga_iommu: IOMMU binding successfully, default mapping core[0x1]
[ 2.385586] rga: Module initialized. v1.2.23
```

ここでは、v1.2.23 ドライババージョンです。

##### 2.2.2.2 Debug-node クエリ {#2222-debug-node-query}

ドライバーデバッグノードでバージョンをクエリできます。 下記のノードが非公開の場合、実行中のドライバーはこのクエリをサポートしていません。 通常有効なCONFIG_ROCKCHIP_RGA_DEBUG_FSオプションで構築されたカーネルの場合:

```text
cat /sys/kernel/debug/rkrga/driver_version
```

ROCKCHIP_RGA_PROC_FS でカーネルが有効になっている場合:

```text
cat /proc/rkrga/driver_version
```

```text
cat /sys/kernel/debug/rkrga/driver_version
RGA multicore Device Driver: v1.2.23
```

RGA のマルチコア デバイス ドライバーは、ドライバ名を識別し、v1.2.23 はバージョン 1.2.23 を識別します。: 現在実行中の RGA マルチコア デバイス ドライバー (通常 multi_rga ドライバーと呼ばれます)。

```text
cat /sys/kernel/debug/rkrga/driver_version
RGA2 Device Driver: v2.1.0
```

RGA2 デバイスドライバは、ドライバー名を識別し、v2.1.0 はバージョン 2.1.0 を識別します。現在 RGA2 デバイス ドライバーを実行している (通常は rga2 ドライバーと呼ばれます)。

### 2.3 バージョン関係 {#23-version-relationships}

RGA を使用する前に、ランタイム環境が互換性があることを検証します。以下の表は、一般的な librga/driver バージョンの関係をリストします。

| ライブラリバージョン | 対応ドライバー | ハードウェアサポート |
| --- | --- | --- |
| バージョン番号なし | 対応するSDKのドライバ | RGA1、RGA2 |
| 1.0.0 ~ 1.3.2 | RGA デバイスドライバ(カーネル - 4.4 以降) RGA2 デバイスドライバ(バージョン未または v2.1.0) | RGA1、RGA2 |
| &gt; 1.4.0 | RGA のマルチコア装置ドライバー(v1.2.0 かそれ以上) | RGA2、RGA3 |
| &gt; 1.9.0 | RGA デバイスドライバ(kernel-4.4以降) RGA2 デバイスドライバ(unversioned and v2.1.0) RGA マルチコア デバイスドライバ(v1.2.0以降) | RGA1、RGA2、RGA3 |

## 3. . アプリケーションインターフェイス {#3-application-interfaces}

RGAサポートライブラリはlibrga.soです。2D操作を実行するには、画像バッファ構造のstruct rga_infoを設定します。一般的な操作は、フレンドリAPIでラップされます。 特徴:インターフェイス定義は、学習の努力を減らすために、一般的なOpenCV / MATLAB 2D API をフォローします。 RGAクエリレポートハードウェアバージョン、最大入力/出力解像度、互換性の差に対処するためのサポートフォーマット。 処理の前に、wrapbuffer_T は、解像度やフォーマットなどの入力/出力バッファ情報で rga_buffer_t を埋めます。 improcess は、あらかじめ定義された使用フラグによって選択した化合物操作を実行します。 1 つのパスで完了できない操作は、グループ化することができます RGAイメージジョブと、シーケンシャルドライバーの実行のために一緒に提出しました。

### 3.1 概要 {#31-overview}

このライブラリは、次の API を提供します。 Asynchronous モードは C++ の実装のみでサポートされています。

- `querystring`: クエリハードウェアバージョンとサポートされている機能の現在の SoC RGA で、文字列を返します。
- `imcheckHeader`: 現在のヘッダーと空白のバージョンの違いを確認してください。
- `importbuffer_T`: 物理的な輪郭を描くか、または非連続記憶への速いハードウェアアクセスのためのRGAのドライバーに外的な記憶(dma_fd、バーチャルまたは物理的なアドレス)を輸入して下さい。
- `releasebuffer_handle`: 外部バッファのドライバ参照とマッピングを削除します。
- `wrapbuffer_handle`:rga_buffer_t のイメージ・バッファを素早くラップします。
- `imbeginJob`: RGAイメージ処理ジョブを作成します。
- `imendJob`: RGAジョブの送信と実行。
- `imcancelJob`: RGAジョブのキャンセルと削除。
- `imcopy`:高速画像コピー用のRGAを呼び出します。
- `imcopyTask`: RGAイメージジョブに高速画像コピーを追加。
- `imresize`:高速画像スケーリング用のRGAを呼び出します。
- `imresizeTask`: RGAイメージジョブに高速画像スケーリングを追加。
- `impyramind`:高速画像ピラミッド処理(ソースのスペル)のRGAを呼び出します。
- `imcrop`:高速画像クロッピング用のRGAを呼び出します。
- `imcropTask`: RGAイメージジョブに高速画像クロッピングを追加。
- `imtranslate`:高速画像翻訳用のRGAを呼び出しました。
- `imtranslateTask`: RGAイメージジョブに高速画像翻訳を追加。
- `imcvtcolor`:高速画像フォーマット変換用のRGAを呼び出します。
- `imcvtcolorTask`:RGAイメージジョブに高速画像フォーマット変換を追加します。
- `imrotate`:高速画像回転用のRGAを呼び出します。
- `imrotateTask`:RGAイメージジョブに高速画像回転を追加。
- `imflip`:高速画像ミラーリング用のRGAを呼び出します。
- `imflipTask`:RGAイメージジョブに高速な画像ミラーリングを追加します。
- `imblend`:高速2チャンネル構成用のRGAを呼び出します。
- `imblendTask`: RGA イメージジョブに高速2チャンネル構成を追加します。
- `imcomposite`:高速3チャンネル構成用のRGAを呼び出します。
- `imcompositeTask`: RGAイメージジョブに高速3チャンネル構成を追加します。

- `imcolorkey`:高速カラーキー処理用のRGAを呼び出します。
- `imcolorkeyTask`:RGAイメージの仕事に速い色のキーの処理を加えて下さい。
- `imosd`:高速OSDテキストオーバーレイのためのRGAを呼び出しました。
- `imosdTask`: RGAイメージジョブに高速なOSDテキストオーバーレイを追加します。
- `imquantize`:高速NNプリプロセッシング(定量化)のRGAを呼び出しました。
- `imquantizeTask`: RGAイメージジョブに高速NNプリプロセッシング(定量化)を追加。
- `imrop`:高速ラスター操作のためのRGAを呼び出しました。
- `imropTask`: RGAイメージジョブに高速ラスター操作を追加します。
- `imfill`:速いイメージの詰物のためのInvoke RGA。
- `imfillTask`:RGAイメージの仕事に速いイメージの詰物を加えて下さい。
- `imfillArray`:高速な複数の画像が埋め込まれるRGAを呼び出します。
- `imfillTaskArray`: RGAイメージジョブに高速な複数の画像が埋め込まれます。
- `imrectangle`:速い均一長方形のボーダーのためのInvoke RGA。
- `imrectangleTask`:RGAイメージの仕事に速い均一長方形のボーダーを加えて下さい。
- `imrectangleArray`: 速い多数の均一長方形のボーダーのためのInvoke RGA。
- `imrectangleTaskArray`: RGAイメージの仕事に速い多数の均一長方形のボーダーを加えて下さい。
- `immakeBorder`:速い長方形のボーダーのためのInvoke RGA。
- `immosaic`:速いモザイク・マスクのためのInvoke RGA。
- `immosaicTask`: RGAイメージジョブに高速モザイクマスクを追加。
- `immosaicArray`:速いモザイク・マスクのためのInvoke RGA。
- `immosaicTaskArray`: RGAイメージジョブに高速モザイクマスクを追加。
- `improcess`:高速な組み合わせ画像処理のための呼び出しRGA。
- `improcessTask`:RGAイメージジョブに高速な組み合わせ画像処理を追加。
- `imcheck`: パラメータの有効性とハードウェアのサポートをチェックします。
- `imsync`:非同期モードでの補完を同期します。
- `imconfig`: 現在のスレッドコンテキストにデフォルト設定を追加します。

異なる環境での API サポートは以下のとおりです。

| アイテム | API | 対応言語 | 対応システム | ライブラリー | RGA2のドライバー | Multi_RGAのドライバー |
| --- | --- | --- | --- | --- | --- | --- |
| 共通 API | クエリ文字列 | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | / | / |
|  | imcheckHeader | C++ | アンドロイド/Linux/QNX/RT-スレッド | ≥1.9.0 | / | / |
|  | チェック | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | imStrError | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | / | / |
|  | シンセックス | C++/C | アンドロイド / Linux | ≥1.6.0 | × | √ |
|  | 設定する | C++/C | アンドロイド / Linux | ≥1.6.0 | × | √ |
| バッファ API | importbuffer_virtualaddr | C++/C | アンドロイド / Linux | ≥1.7.2 | × | √ |
|  | importbuffer_physicaladdr | C++/C | アンドロイド / Linux | ≥1.7.2 | × | √ |
|  | importbuffer_fd | C++/C | アンドロイド / Linux | ≥1.7.2 | × | √ |
|  | releasebuffer_handle | C++/C | アンドロイド / Linux | ≥1.7.2 | × | √ |
|  | wrapbuffer_handle | C++/C | アンドロイド / Linux | ≥1.7.2 | / | / |
|  | wrapbuffer_virtualaddr | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | / | / |
|  | wrapbuffer_physicaladdr | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | / | / |
|  | wrapbuffer_fd | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | / | / |

| アイテム | API | 対応言語 | 対応システム | ライブラリー | RGA2のドライバー | Multi_RGAのドライバー |
| --- | --- | --- | --- | --- | --- | --- |
|  | コピー | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | 不透明度 | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | フィニラミド | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | 不作物 | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | 翻訳 | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | ヴィンテージ | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | ふりがな | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | フリップ | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | シンブルン | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | フィコポジテ | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | ノコロールキー | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | ヒマラヤ | C++/C | アンドロイド/Linux/QNX/RT-スレッド | ≥1.8.0 | × | √ |
|  | 不定量化 | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | 不適切な | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | フィニッシュ | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
|  | imfillArray | C++/C | アンドロイド / Linux | ≥1.9.0 | × | √ |
|  | イルケクタム | C++/C | アンドロイド / Linux | ≥1.9.0 | × | √ |

| アイテム | API | 対応言語 | 対応システム | ライブラリー | RGA2のドライバー | Multi_RGAのドライバー |
| --- | --- | --- | --- | --- | --- | --- |
|  | imrectangleArray | C++/C | アンドロイド / Linux | ≥1.9.0 | × | √ |
|  | immakeBorder | C++/C | アンドロイド / Linux | ≥1.9.0 | × | √ |
|  | シンモサイック | C++/C | アンドロイド/Linux/QNX/RT-スレッド | ≥1.8.0 | × | √ |
|  | immosaicArray | C++/C | アンドロイド / Linux | ≥1.9.0 | × | √ |
|  | プロセス | C++/C | アンドロイド/Linux/QNX/RT-スレッド | √ | √ | √ |
| タスク処理 API | imbeginJob | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imendJob | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcancelJob | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcopyTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imresizeTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcropTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imtranslateTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcvtcolorTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imrotateTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imflipTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imblendTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcompositeTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imcolorkeyTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imosdTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imquantizeTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imropTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imfillTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imfillTaskArray | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imrectangleTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | imrectangleTaskArray | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | immosaicTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | immosaicTaskArray | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | immosaicTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |
|  | improcessTask | C++ | アンドロイド / Linux | ≥1.9.0 | × | ≥1.2.25 |

| アイテム | API | 対応言語 | 対応システム | ライブラリー | RGA2のドライバー | Multi_RGAのドライバー |
| --- | --- | --- | --- | --- | --- | --- |
| API の拡張 | importbuffer_GraphicBuffer | C++ | アンドロイド | √ | / | / |
|  | importbuffer_GraphicBuffer_handle | C++ | アンドロイド | √ | / | / |
|  | importbuffer_AHardwareBuffer | C++ | アンドロイド | √ | / | / |
|  | wrapbuffer_GraphicBuffer | C++ | アンドロイド | √ | / | / |
|  | wrapbuffer_handle(グラフィックバッファハンドル) | C++ | アンドロイド | √ | / | / |
|  | wrapbuffer_AHardwareBuffer | C++ | アンドロイド | √ | / | / |

出典: √ 対応; × 未サポート; / 該当なし。

### 3.2 RGAバージョンのクエリとサポート {#32-query-rga-version-and-support}

#### 3.2.1 クエリ文字列 {#321-querystring}

```text
const char* querystring(int name);
```

基本的なRGA情報や解像度やフォーマットのサポートを問い合わせる

| パラメータ | 説明 |
| --- | --- |
| 名前 | RGA_VENDOR - ベンダー情報 RGA_VERSION - バージョン情報 RGA_MAX_INPUT - 最大サポート入力解像度 RGA_MAX_OUTPUT - 最大サポート出力解像度 RGA_BYTE_STRIDE - サポート strideアライメント RGA_SCALE_LIMIT - サポートされているスケーリング因子 RGA_INPUT_FORMAT - サポート入力フォーマット RGA_OUTPUT_FORMAT - サポートされている出力フォーマット RGA_EXPECTED - 期待される性能 RGA_ALL - すべての情報出力 |

RGA プロパティを記述する文字列を返します。

### 3.3 Headerバージョン検証 {#33-header-version-validation}

#### 3.3.1 imcheckHeader {#331-imcheckheader}

```text
IM_API IM_STATUS imcheckHeader(im_api_version_t header_version = RGA_CURRENT_API_HEADER_VERSION);
```

ヘッダーバージョンとリブガバージョンの違いを確認してください。

| パラメータ | 説明 |
| --- | --- |
| header_version | ヘッダーバージョン。通常はRGA_CURRENT_API_HEADER_VERSIONを使用します。 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.4 イメージバッファ前処理 {#34-image-buffer-preprocessing}

#### 3.4.1 importbuffer_T {#341-importbuffer_t}

RGA による外部メモリでは、importbuffer_T は、バッファの物理アドレス情報を RGA ドライバーにマップし、対応するアドレス情報を取得することで、安定した高速な後続の RGA 呼び出しを実現します。

| パラメーター(T) | データ型 | 説明 |
| --- | --- | --- |
| 仮想アドレス | 無効 * | バーチャルイメージバッファアドレス |
| 物理的なアドレス | uint64_t | 目立たない物理的イメージバッファアドレス |
| fd | 整数 | DMAイメージバッファファイルディスクリプタ |
| GraphicBuffer ハンドル | buffer_handle_t | アドレス、ファイル記述子、解像度、フォーマットを含む画像バッファハンドル |
| グラフィックバッファ | グラフィックバッファ | アンドロイドのグラフィック・バッファ |
| ハードウェアバッファ | ハードウェアバッファ | システム内のさまざまなハードウェアコンポーネントからアクセスできるメモリのチャンク。 https://developer.android.com/ndk/reference/group/a-hardware-buffer |

RGA のパフォーマンスは、バッファタイプによって異なります。物理的なアドレス &gt; fd &gt; の仮想アドレス。fd の使用は一般的に推奨されます。

```text
IM_API rga_buffer_handle_t importbuffer_fd(int fd, int size);
IM_API rga_buffer_handle_t importbuffer_virtualaddr(void *va, int size);
IM_API rga_buffer_handle_t importbuffer_physicaladdr(uint64_t pa, int size);
```

| パラメータ | 説明 |
| --- | --- |
| d/va/pa の | [必須] 外部バッファ |
| サイズ | [必須] メモリサイズ |

```text
IM_API rga_buffer_handle_t importbuffer_fd(int fd, int width, int height, int format);
IM_API rga_buffer_handle_t importbuffer_virtualaddr(void *va, int width, int height, int format);
IM_API rga_buffer_handle_t importbuffer_physicaladdr(uint64_t pa, int width, int height, int format);
```

| パラメータ | 説明 |
| --- | --- |
| d/va/pa の | [必須] 外部バッファ |
| 幅 | [必須] ピクセル幅はイメージバッファのストライド |
| 高さ | [必須] ピクセルの高さはイメージバッファのストライド |
| フォーマット | [必須] ピクセル形式イメージバッファ |

```text
IM_API rga_buffer_handle_t importbuffer_fd(int fd, im_handle_param_t *param);
IM_API rga_buffer_handle_t importbuffer_virtualaddr(void *va, im_handle_param_t *param);
IM_API rga_buffer_handle_t importbuffer_physicaladdr(uint64_t pa, im_handle_param_t *param);
```

| パラメータ | 説明 |
| --- | --- |
| d/va/pa の | [必須] 外部バッファ |
| パラム | [必須] バッファパラメータの設定 |

```text
IM_API rga_buffer_handle_t importbuffer_GraphicBuffer_handle(buffer_handle_t hnd);
IM_API rga_buffer_handle_t importbuffer_GraphicBuffer(sp<GraphicBuffer> buf);
IM_API rga_buffer_handle_t importbuffer_AHardwareBuffer(AHardwareBuffer *buf);
```

| パラメータ | 説明 |
| --- | --- |
| ヒド/ブフ | [必須] 外部バッファ |

rga_buffer_handle_tメモリハンドルを返します。

#### 3.4.2 releasebuffer_handle {#342-releasebuffer_handle}

RGA が外部メモリを使用して終了した後、releasebuffer_handle をハンドルで呼び出して、バッファと RGA ドライバー間のマッピング/バインドを削除し、対応するドライバリソースを解放します。

```text
IM_API IM_STATUS releasebuffer_handle(rga_buffer_handle_t handle);
```

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.4.3 wrapbuffer_handle {#343-wrapbuffer_handle}

IM2D入力ソースと出力宛先画像パラメータは、いくつかのタイプをサポートし、メモリ、フォーマット、幅、高さを記述します。 画像操作の前に、wrapbuffer_handle を使用して、これらのパラメータを一般的なrga_buffer_t構造に変換して、ユーザー APIに渡します。

```text
rga_buffer_t wrapbuffer_handle(rga_buffer_handle_t handle,
                               int width,
                               int height,
                               int format,
                               int wstride = width,
                               int hstride = height);
```

| パラメータ | 説明 |
| --- | --- |
| ハンドル | [必須] RGA バッファハンドル |
| 幅 | [必須] 処理が必要な画像のピクセル幅 |
| 高さ | [必須] 処理が必要な画像のピクセル高さ |
| フォーマット | [必須] ピクセル形式 |
| ウィットライド | [オプション] 画素幅のストライド |
| ヒストライド | [オプション] 画素幅のストライド |

画像を記述するrga_buffer_tを返します。

### 3.5 画像ジョブを作成する {#35-create-an-image-job}

#### 3.5.1 imbeginJob {#351-imbeginjob}

```text
IM_API im_job_handle_t imbeginJob(uint64_t flags = 0);
```

RGA画像処理ジョブを作成し、ハンドルを返します。 job_handleはRGAイメージの操作を追加/削除し、ジョブを提出/実行できます。

| パラメータ | 説明 |
| --- | --- |
| フラグ | [オプション] ジョブフラグ |

im_job_handle_t のジョブハンドルを返します。

### 3.6 画像ジョブの送信 {#36-submit-an-image-job}

#### 3.6.1 imendJob {#361-imendjob}

```text
IM_API IM_STATUS imendJob(im_job_handle_t job_handle,
                          int sync_mode = IM_SYNC,
                          int acquire_fence_fd = 0,
                          int *release_fence_fd = NULL);
```

作成したRGA画像処理ジョブを提出して実行します。完了したジョブのリソースは自動的に削除されます。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| sync_mode | [オプション] 動作が完了するまで待ちます |
| acquire_fence_fd | [オプション] 同期モードで使用し、foracquire_fence信号を待ちた後にジョブを実行します |
| release_fence_fd | [オプション] 非同期モードで使用、imsync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.7 画像ジョブのキャンセル {#37-cancel-an-image-job}

#### 3.7.1 imcancelJob {#371-imcanceljob}

```text
IM_API IM_STATUS imcancelJob(im_job_handle_t job_handle);
```

作成したRGA画像処理ジョブのキャンセルと削除。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.8 画像コピー {#38-image-copying}

#### 3.8.1 コピー {#381-imcopy}

```text
IM_STATUS imcopy(const rga_buffer_t src,
                 rga_buffer_t dst,
                 int sync = 1,
                 int *release_fence_fd = NULL);
```

src-channelバッファからdst-channelバッファへ、単一の高速画像コピーを実行します。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.8.2 imcopyTask {#382-imcopytask}

```text
IM_API IM_STATUS imcopyTask(im_job_handle_t job_handle,
                            const rga_buffer_t src,
                            rga_buffer_t dst);
```

指定したジョブにコピーする画像の動作を追加するには、job_handle を使用します。 使用法は、コピーと同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.9 スケーリングとイメージピラミッド {#39-scaling-and-image-pyramids}

#### 3.9.1 のサイズ {#391-imresize}

```text
IM_STATUS imresize(const rga_buffer_t src,
                   rga_buffer_t dst,
                   double fx = 0,
                   double fy = 0,
                   int interpolation = INTER_LINEAR,
                   int sync = 1,
                   int *release_fence_fd = NULL);
```

対象の画像寸法を記述するdstを選択し、または目的比のスケーリング因子fx/fyを設定します。 dstとfx/fyの両方が構成されている場合は、fx/fyから計算された寸法は優先されます。

RGA1/RGA1 だけ、補間の設定をサポートする; 他のハードウェアは、スケーリングアルゴリズムの対応する TRM に相談します。 fx/fy を使用する場合は、YUV などの寸法調整制約のあるフォーマットは、意図したスケーリング結果を変更する可能性がある、必要に応じてアライメントに強制的にラウンドされます。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ; サイズdsize(ゼロでない時)、src.size()、fx、fyから計算されるサイズがあります。dstの型はsrcと同じです。 |
| フリガナ | [オプション] 水平軸に沿ってスケール係数; 0 を等しいとき、次のように計算されます: fx = (ダブル) dst.width / src.width |
| フィ | [オプション] 縦軸に沿ってスケール係数; 0 を等しいとき、次のように計算されます: fy = (ダブル) dst.height / src.height |
| インターポレーション | [オプション] 補間方法: INTER_NEAREST - 近距離インターポレーション INTER_LINEAR - バイリニアインターポレーション(デフォルトで使用されます) INTER_CUBIC - 4x4ピクセル以上のバイキュービックインターポレーション |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.9.2 暗黙 {#392-impyramid}

```text
IM_STATUS impyramid (const rga_buffer_t src,
                     rga_buffer_t dst，
                     IM_SCALE direction)
```

ピラミッドのスケーリング:方向に従って、1/2か2による幅そして高さを大きさで分類して下さい。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ; |
| 方向方向: | [必須] スケールモード IM_UP_SCALE -- スケール IM_DOWN_SCALE -- ダウンスケール |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.9.3 imresizeTask {#393-imresizetask}

```text
IM_API IM_STATUS imresizeTask(im_job_handle_t job_handle,
                              const rga_buffer_t src,
                              rga_buffer_t dst,
                              double fx = 0,
                              double fy = 0,
                              int interpolation = 0);
```

指定したジョブにイメージスケーリング用の操作を追加するには、job_handleを使用します。 使用方法は、サイズと同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ; サイズdsize(ゼロでない時)、src.size()、fx、fyから計算されるサイズがあります。dstの型はsrcと同じです。 |
| フリガナ | [オプション] 水平軸に沿ってスケール係数; 0 を等しいとき、次のように計算されます: fx = (ダブル) dst.width / src.width |
| フィ | [オプション] 縦軸に沿ってスケール係数; 0 を等しいとき、次のように計算されます: fy = (ダブル) dst.height / src.height |
| インターポレーション | [オプション] 補間方法: INTER_NEAREST - 近距離インターポレーション INTER_LINEAR - バイリニアインターポレーション(デフォルトで使用されます) INTER_CUBIC - 4x4ピクセル以上のバイキュービックインターポレーション |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.10 イメージのクロップ {#310-image-cropping}

#### 3.10.1 不作物 {#3101-imcrop}

```text
IM_STATUS imcrop(const rga_buffer_t src,
                 rga_buffer_t dst,
                 im_rect rect,
                 int sync = 1,
                 int *release_fence_fd = NULL);
```

指定したRect領域とサイズに画像をクロップします。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| 長方形 | [必須] 作物領域 x - 左上 x 座標y - 左上 y 座標幅 - 領域幅の高さ - 地域高さ |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.10.2 imcropTask {#3102-imcroptask}

```text
IM_API IM_STATUS imcropTask(im_job_handle_t job_handle,
                            const rga_buffer_t src,
                            rga_buffer_t dst,
                            im_rect rect);
```

指定したジョブに画像のクロッピングを行うための動作を追加するには、job_handleを使用します。 使用方法は、不作物と同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| 長方形 | [必須] 作物領域 x - 左上 x 座標y - 左上 y 座標幅 - 領域幅の高さ - 地域高さ |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.11 画像翻訳 {#311-image-translation}

#### 3.11.1 翻訳 {#3111-imtranslate}

```text
IM_STATUS imtranslate(const rga_buffer_t src,
                      rga_buffer_t dst,
                      int x,
                      int y,
                      int sync = 1,
                      int *release_fence_fd = NULL);
```

画像を変換して座標(x,y)を調整します。 srcとdstは同じ幅と高さでなければなりません。 境界の外側の部分がクリップされます。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須]入力画像 |
| ドスト | [必須] 出力イメージ |
| x | [必須] 水平方向の翻訳 |
| y | [必須] 縦型翻訳 |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.11.2 imtranslateTask {#3112-imtranslatetask}

```text
IM_API IM_STATUS imtranslateTask(im_job_handle_t job_handle,
                                 const rga_buffer_t src,
                                 rga_buffer_t dst,
                                 int x,
                                 int y);
```

指定したジョブに画像翻訳の操作を追加するには、job_handle を使用します。 使用法は、imtranslate と同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須]入力画像 |
| ドスト | [必須] 出力イメージ |
| x | [必須] 水平方向の翻訳 |
| y | [必須] 縦型翻訳 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.12 画像フォーマット変換 {#312-image-format-conversion}

#### 3.12.1 イムコフトカラー {#3121-imcvtcolor}

```text
IM_STATUS imcvtcolor(rga_buffer_t src,
                     rga_buffer_t dst,
                     int sfmt,
                     int dfmt,
                     int mode = IM_COLOR_SPACE_DEFAULT,
                     int sync = 1,
                     int *release_fence_fd = NULL);
```

変換イメージ形式。サポートされているフォーマットは SoC によって異なります。フォーマットサポートセクションを参照してください。 rga_buffer_t を通じてフォーマットを設定したり、sfmt/dfmt と別々にソース/宛先を設定したりします。 YUV/RGB 色空間変換のために、モードは色空間を選択します。デフォルトは BT.601 の範囲です。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| sfmt の | [オプション] ソースイメージ形式 |
| dfmt の | [オプション] 宛先イメージ形式 |
| モード | [オプション] カラースペースモード: IM_YUV_TO_RGB_BT601_LIMIT IM_YUV_TO_RGB_BT601_FULL IM_YUV_TO_RGB_BT709_LIMIT IM_RGB_TO_YUV_BT601_LIMIT IM_RGB_TO_YUV_BT601_FULL IM_RGB_TO_YUV_BT709_LIMIT |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.12.2 imcvtcolorTask {#3122-imcvtcolortask}

```text
IM_API IM_STATUS imcvtcolorTask(im_job_handle_t job_handle,
                                rga_buffer_t src,
                                rga_buffer_t dst,
                                int sfmt,
                                int dfmt,
                                int mode = IM_COLOR_SPACE_DEFAULT);
```

指定したジョブに画像翻訳(ソースワーキング)の操作を追加するには、job_handleを使用します。 使用方法は、イムコフトカラーと同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| sfmt の | [オプション] ソースイメージ形式 |
| dfmt の | [オプション] 宛先イメージ形式 |
| モード | [オプション] カラースペースモード: IM_YUV_TO_RGB_BT601_LIMIT IM_YUV_TO_RGB_BT601_FULL IM_YUV_TO_RGB_BT709_LIMIT IM_RGB_TO_YUV_BT601_LIMIT IM_RGB_TO_YUV_BT601_FULL IM_RGB_TO_YUV_BT709_LIMIT |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.13 イメージの回転 {#313-image-rotation}

#### 3.13.13.1 絶滅 {#3131-imrotate}

```text
IM_STATUS imrotate(const rga_buffer_t src,
                   rga_buffer_t dst,
                   int rotation,
                   int sync = 1,
                   int *release_fence_fd = NULL);
```

90、180、270度で画像を回転させます。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| 回転速度 | [必須] 回転角度: IM_HAL_TRANSFORM_ROT_90 IM_HAL_TRANSFORM_ROT_180 IM_HAL_TRANSFORM_ROT_270 |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.13.2 imrotateTask {#3132-imrotatetask}

```text
IM_API IM_STATUS imrotateTask(im_job_handle_t job_handle,
                              const rga_buffer_t src,
                              rga_buffer_t dst,
                              int rotation);
```

指定したジョブに画像の回転を操作するために、job_handle を使用します。 使用は、イムロットと同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| 回転速度 | [必須] 回転角度: IM_HAL_TRANSFORM_ROT_90 IM_HAL_TRANSFORM_ROT_180 IM_HAL_TRANSFORM_ROT_270 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.14 イメージの映る {#314-image-mirroring}

#### 3.14.1 の imfilp {#3141-imfilp}

```text
IM_STATUS imflip (const rga_buffer_t src,
                  rga_buffer_t dst,
                  int mode,
                  int sync = 1,
                  int *release_fence_fd = NULL);
```

水平または縦にミラーのイメージ。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| モード | [必須] フリップモード: IM_HAL_TRANSFORM_FLIP_H_V IM_HAL_TRANSFORM_FLIP_H IM_HAL_TRANSFORM_FLIP_V |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.14.2 imflipTask {#3142-imfliptask}

```text
IM_API IM_STATUS imflipTask(im_job_handle_t job_handle,
                            const rga_buffer_t src,
                            rga_buffer_t dst,
                            int mode);
```

指定されたジョブにミラーリングする画像の動作を追加するには、job_handleを使用します。 使用法は、imflipと同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| モード | [必須] フリップモード: IM_HAL_TRANSFORM_FLIP_H_V IM_HAL_TRANSFORM_FLIP_H IM_HAL_TRANSFORM_FLIP_V |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.15 イメージの構成 {#315-image-composition}

#### 3.15.1 シンブルン/インコンポジ {#3151-imblendimcomposite}

```text
IM_STATUS imblend(const rga_buffer_t fg_image,
                  rga_buffer_t bg_image,
                  int mode = IM_ALPHA_BLEND_SRC_OVER,
                  int sync = 1,
                  int *release_fence_fd = NULL);
```

RGA 2 チャンネル構成は A+B -&gt; B を使用します。 フォアグラウンド (srcA) と背景 (dst) を構成されたアルファ ブレンド モデルで組み合わせて、結果を dst に書きます。 デフォルトモデルはモデルが構成されていないとき src-over です。

```text
IM_STATUS imcomposite(const rga_buffer_t fg_image,
                      const rga_buffer_t bg_image,
                      rga_buffer_t output_image,
                      int mode = IM_ALPHA_BLEND_SRC_OVER,
                      int sync = 1,
                      int *release_fence_fd = NULL);
```

RGA 3チャンネル構成は、A+B -&gt; C を使用します。 アルファブルンフォアグラウンドsrcA 背景 srcB 構成モデルに応じて、結果をdstに書きます。 デフォルトモデルは src-over です。 両方のコンポジションモードでは、Porter-Duffモデルを選択します。 定義:

- S: ソース/フォアグラウンドイメージ。
- D: 宛先/背景画像。
- R: 結果。
- c: RGBAのRGBカラーコンポーネント。 ポーターダフカラーはプリマルチプリマルチされます。 アルファが多彩にされた元の色。 既にプレマルチされていない場合は、Xc = Xc * Xaを実行します。
- a: RGBAのアルファ/透明の部品。
- f:色またはアルファに適用される要因。

コア式は、結果色をソースカラー×ソースファクター+宛先カラー×宛先ファクターとして計算し、その結果アルファをアナログに計算します。 RGAは、以下のモデルをサポートしています。

```text
Rc = Sc * Sf + Dc * Df;
Ra = Sa * Sf + Da * Df;

SRC:
Sf = 1, Df = 0;
[Rc,Ra] = [Sc,Sa];
DST:
Sf = 0, Df = 1;
[Rc,Ra] = [Dc,Da];
SRC_OVER:
Sf = 1, Df = (1 - Sa);
[Rc,Ra] = [ Sc + (1 - Sa) * Dc, Sa + (1 - Sa) * Da ];
DST_OVER:
Sf = (1 - Da), Df = 1;
```

```text
[Rc,Ra] = [ Sc * (1 - Da) + Dc, Sa * (1 - Da) + Da ] ;
```

YUV画像のコンポジションはサポートされていません。imblendとsrcBイメージのdstイメージはYUVを使用することはできません。

| パラメータ | 説明 |
| --- | --- |
| fg_image | [必須] フォアグラウンドイメージ |
| bg_image | [必須] 背景画像、A+B-&gt;B が出力先画像であるとき。 |
| output_image | [必須] 出力先画像。 |
| モード | [オプション] 混合モード: IM_ALPHA_BLEND_SRC -- SRC モード IM_ALPHA_BLEND_DST -- DST モード IM_ALPHA_BLEND_SRC_OVER -- SRC モードのオーバー IM_ALPHA_BLEND_DST_OVER -- DST モード IM_ALPHA_BLEND_PRE_MUL -- プリコンを有効にする: またはモードを割り当てる前に他のモード フラグを持つこのフラグ。 |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.15.2 imblendTask/imcompositeTask {#3152-imblendtaskimcompositetask}

```text
IM_API IM_STATUS imblendTask(im_job_handle_t job_handle,
                             const rga_buffer_t fg_image,
                             rga_buffer_t bg_image,
                             int mode = IM_ALPHA_BLEND_SRC_OVER);
```

job_handle を使用して、A + B - &gt; B 組成物を指定されたジョブに追加します。 使用方法は、imblend と同じです。 デフォルトのブレンドモードは src-over です。

```text
IM_API IM_STATUS imcompositeTask(im_job_handle_t job_handle,
                                 const rga_buffer_t fg_image,
                                 const rga_buffer_t bg_image,
                                 rga_buffer_t output_image,
                                 int mode = IM_ALPHA_BLEND_SRC_OVER);
```

指定されたジョブに A+B -&gt; C 組成物を追加するために job_handle を使用します。 使用法は imcomposite と同じです。 デフォルトブレンドモードは src-over です。 注意: YUV イメージ間の構成はサポートされていません。 imblend の dst イメージと、 imcomposite の srcB イメージは YUV を使用することはできません。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| fg_image | [必須] フォアグラウンドイメージ |
| bg_image | [必須] 背景画像、A+B-&gt;B が出力先画像であるとき。 |
| output_image | [必須] 出力先画像。 |
| モード | [オプション] 混合モード: IM_ALPHA_BLEND_SRC -- SRC モード IM_ALPHA_BLEND_DST -- DST モード IM_ALPHA_BLEND_SRC_OVER -- SRC モードのオーバー IM_ALPHA_BLEND_DST_OVER -- DST モード IM_ALPHA_BLEND_PRE_MUL -- プリコンを有効にする: またはモードを割り当てる前に他のモード フラグを持つこのフラグ。 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.16色のキー {#316-color-key}

#### 3.16.1 イモロールキー {#3161-imcolorkey}

```text
IM_STATUS imcolorkey(const rga_buffer_t src,
                     rga_buffer_t dst,
                     im_colorkey_range range,
                     int mode = IM_ALPHA_COLORKEY_NORMAL,
                     int sync = 1,
                     int *release_fence_fd = NULL);
```

カラーキーは、色キー条件を満たすピクセルのアルファコンポーネントをクリアすることで、ソースイメージをプリプロセッシングし、非透明カラー値を指定すると、アルファブルドは、先物で前処理されたソースを処理します。カラーキーフィルタリングは、srcの構成された色範囲のみに適用され、結果はdstにオーバーレイされます。 IM_ALPHA_COLORKEY_NORMALは、範囲内のピクセル用のアルファをクリアします。 IM_ALPHA_COLORKEY_INVERTEDは逆にします。 デフォルトはIM_ALPHA_COLORKEY_NORMALです。

| パラメータ | 範囲 | 説明 |
| --- | --- | --- |
| 最大 | 日 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 分 分 時 分 時 分 時 分 分 時 分 分 分 時 分 時 時 分 分 分 時 分 時 時 分 分 時 時 時 時 時 分 時 時 時 時 時 時 分 時 時 時 時 時 時 時 時 時 時 分 時 時 時 分 時 分 分 分 時 時 時 時 時 時 時 時 時 時 分 分 分 分 時 時 分 分 時 時 時 分 分 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 時 | ABGRオーダーで、除去/キーの最大色値 |
| 分 | 日 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 分 分 時 分 時 分 時 分 分 時 分 分 分 時 分 時 時 分 分 分 時 分 時 時 分 分 時 時 時 時 時 分 時 時 時 時 時 時 分 時 時 時 時 時 時 時 時 時 時 分 時 時 時 分 時 分 分 分 時 時 時 時 時 時 時 時 時 時 分 分 分 分 時 時 分 分 時 時 時 分 分 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 時 | ABGR オーダーで削除/キーを最小色値に |

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| 範囲 | ターゲットカラー範囲タイプは、im_colorkey_range {int max;int min; t min; im_colorkey_value; |
| モード | [必須] カラーキーモード:IM_ALPHA_COLORKEY_NORMAL IM_ALPHA_COLORKEY_INVERTED |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.16.2 imcolorkeyTask {#3162-imcolorkeytask}

```text
IM_API IM_STATUS imcolorkeyTask(im_job_handle_t job_handle,
                                const rga_buffer_t fg_image,
                                rga_buffer_t bg_image,
                                im_colorkey_range range,
                                int mode = IM_ALPHA_COLORKEY_NORMAL);
```

ジョブにカラーキー処理を追加するには、job_handleを使用します。 使用法は、イモロールキーと一致します。 デフォルトモードはIM_ALPHA_COLORKEY_NORMALです。

| パラメータ | 範囲 | 説明 |
| --- | --- | --- |
| 最大 | 日 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 分 分 時 分 時 分 時 分 分 時 分 分 分 時 分 時 時 分 分 分 時 分 時 時 分 分 時 時 時 時 時 分 時 時 時 時 時 時 分 時 時 時 時 時 時 時 時 時 時 分 時 時 時 分 時 分 分 分 時 時 時 時 時 時 時 時 時 時 分 分 分 分 時 時 分 分 時 時 時 分 分 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 時 | ABGRオーダーで、除去/キーの最大色値 |
| 分 | 日 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 分 分 時 分 時 分 時 分 分 時 分 分 分 時 分 時 時 分 分 分 時 分 時 時 分 分 時 時 時 時 時 分 時 時 時 時 時 時 分 時 時 時 時 時 時 時 時 時 時 分 時 時 時 分 時 分 分 分 時 時 時 時 時 時 時 時 時 時 分 分 分 分 時 時 分 分 時 時 時 分 分 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 時 | ABGR オーダーで削除/キーを最小色値に |

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| 範囲 | ターゲットカラー範囲タイプは、im_colorkey_range {int max;int min; t min; im_colorkey_value; |
| モード | [必須] カラーキーモード:IM_ALPHA_COLORKEY_NORMAL IM_ALPHA_COLORKEY_INVERTED |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.17 OSD テキストオーバーレイ {#317-osd-text-overlay}

#### 3.17.1 いもん {#3171-imosd}

```text
IM_API IM_STATUS imosd(const rga_buffer_t osd,
                       const rga_buffer_t bg_image,
                       const im_rect osd_rect,
                       im_osd_t *osd_config,
                       int sync = 1,
                       int *release_fence_fd = NULL);
```

OSD(画面上の表示)は、ビデオ画像にテキストをオーバーレイし、テキストの発光統計と自動色の反転をサポートしています。

| パラメータ | 説明 |
| --- | --- |
| OSD | [必須] osd ブロックイメージ |
| bg_image | [必須] 出力イメージ |
| osd_rect | [必須] OSD への画像領域 |
| osd_config | [必須] OSD機能の設定 |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.17.2 imosdTask {#3172-imosdtask}

```text
IM_API IM_STATUS imosdTask(im_job_handle_t job_handle,
                           const rga_buffer_t osd,
                           const rga_buffer_t bg_image,
                           const im_rect osd_rect,
                           im_osd_t *osd_config);
```

指定したジョブにOSD処理を追加するには、job_handleを使用します。 利用方法は、IMOsdと同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| OSD | [必須] osd ブロックイメージ |
| ドスト | [必須] 出力イメージ |
| osd_rect | [必須] OSD への画像領域 |
| osd_config | [必須] OSD機能の設定 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.18 NN の事前処理(量化) {#318-nn-preprocessing-quantization}

#### 3.18.1 不定量化 {#3181-imquantize}

```text
IM_STATUS imquantize(const rga_buffer_t src,
                     rga_buffer_t dst,
                     rga_nn_t nn_info,
                     int sync = 1,
                     int *release_fence_fd = NULL);
```

現在、RV1126 / RV1109のみ対応しています。 NN のプリプロセッシングは、オフセットとスケールを 3 つの RGB チャネルごとに独立して設定することができます。 方式:

```text
dst = 【(src + offset) * scale 】
```

変数範囲:

| パラメータ | 範囲 | 説明 |
| --- | --- | --- |
| スケール | 0 ~ 3.99 | 10ビット:高い2ビットは整数部です。低8ビットは僅かです。 |
| オフセット | -255 ~ 255 | 9ビット:ハイビットは記号です。低ビットは0〜255のオフセットをエンコードします。 |

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| nn_info | [必須] rga_nn_t 各RGBチャネルタイプデフ struct に対して、オフセットとスケールを別々に構成します。 rga_nn サインイン nn_flag ; インサート scale_r ; インサート scale_g ; インサート scale_b ; インサート offset_r ; インサート offset_g ; インサート offset_b; } rga_nn_t; |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.18.2 imquantizeTask {#3182-imquantizetask}

```text
IM_API IM_STATUS imquantizeTask(im_job_handle_t job_handle,
                                const rga_buffer_t src,
                                rga_buffer_t dst,
                                im_nn_t nn_info);
```

指定したジョブに画像量子化を加えるために、job_handle を使用します。 使用方法は、不定量化と同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| nn_info | [必須] rga_nn_t 各RGBチャネルタイプデフ struct に対して、オフセットとスケールを別々に構成します。 rga_nn サインイン nn_flag ; インサート scale_r ; インサート scale_g ; インサート scale_b ; インサート offset_r ; インサート offset_g ; インサート offset_b; } rga_nn_t; |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.19 イメージの起重機操作(ROP) {#319-image-raster-operations-rop}

#### 3.19.1 不適切 {#3191-imrop}

```text
IM_STATUS imrop(const rga_buffer_t src,
                rga_buffer_t dst,
                int rop_code,
                int sync = 1,
                int *release_fence_fd = NULL);
```

2つの画像でROP操作を実行します。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| rop_code | [必須] rop コードモード IM_ROP_AND : dst = dst と src; IM_ROP_OR : dst = dst または src IM_ROP_NOT_DST : dst = dst ではなく IM_ROP_NOT_SRC : dst = src ではない IM_ROP_XOR : dst = dst XOR src IM_ROP_NOT_XOR : dst = なし (dst XOR src) |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.19.2 imropTask {#3192-imroptask}

```text
IM_API IM_STATUS imropTask(im_job_handle_t job_handle,
                           const rga_buffer_t src,
                           rga_buffer_t dst,
                           int rop_code);
```

指定したジョブに画像のROP処理を追加するには、job_handleを使用します。 使用方法は、不適切なものと同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力イメージ |
| ドスト | [必須] 出力イメージ |
| rop_code | [必須] rop コードモード IM_ROP_AND : dst = dst と src; IM_ROP_OR : dst = dst または src IM_ROP_NOT_DST : dst = dst ではなく IM_ROP_NOT_SRC : dst = src ではない IM_ROP_XOR : dst = dst XOR src IM_ROP_NOT_XOR : dst = なし (dst XOR src) |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.20色の詰物およびボーダーのデッサン {#320-color-filling-and-border-drawing}

#### 3.20.1 充填 {#3201-imfill}

```text
IM_STATUS imfill(rga_buffer_t dst,
                 im_rect rect,
                 int color,
                 int sync = 1,
                 int *release_fence_fd = NULL);
```

指定された矩形領域を色で塗ります。色パラメータは、A、B、G、R を高ビットから低ビットに指定します。例えば、赤色= 0x000000ff。 整形幅と高さはそれぞれ少なくとも2でなければなりません。

| パラメータ | 説明 |
| --- | --- |
| ドスト | [必須] 対象イメージ |
| 長方形 | [必須] 指定された色幅と矩形の高さを埋めるために画像領域は、より大きいか2に等しい必要があります |
| 彩色彩色 | [必須] 塗りつぶし |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.20.2 imfillArray {#3202-imfillarray}

```text
IM_API IM_STATUS imfillArray(rga_buffer_t dst,
                             im_rect *rect_array,
                             int array_size,
                             uint32_t color,
                             int sync = 1,
                             int *release_fence_fd = NULL);
```

複数の画像領域を1つずつ色で塗ります。カラーパラメータは、A、B、G、Rを高ビットから低ビットに指定します。例えば、赤色=0x000ff。リベット幅と高さはそれぞれ少なくとも2でなければなりません。

| パラメータ | 説明 |
| --- | --- |
| ドスト | [必須] 対象イメージ |
| rect_array | [必須] 指定された色幅と矩形の高さを埋めるために、画像領域array_ptrは2つ以上でなければなりません |
| array_size | [必須] 領域配列のサイズ。 |
| 彩色彩色 | [必須] 塗りつぶし |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.20.3 imfillTask {#3203-imfilltask}

```text
IM_API IM_STATUS imfillTask(im_job_handle_t job_handle,
                            rga_buffer_t dst,
                            im_rect rect,
                            uint32_t color);
```

job_handleを使用して、ジョブに画像の充填を追加します。 使用法は、埋め合っています。 矩形の幅と高さはそれぞれ少なくとも2でなければなりません。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| ドスト | [必須] 対象イメージ |
| 長方形 | [必須] 指定された色幅と矩形の高さを埋めるために画像領域は、より大きいか2に等しい必要があります |
| 彩色彩色 | [必須] 塗りつぶし |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.20.4 imfillTaskArray {#3204-imfilltaskarray}

```text
IM_API IM_STATUS imfillTaskArray(im_job_handle_t job_handle,
                                 rga_buffer_t dst,
                                 im_rect *rect_array,
                                 int array_size,
                                 uint32_t color);
```

job_handleを使用して、複数の領域の色の充填をジョブに追加します。 使用法は、imfillArrayにマッチします。 矩形の幅と高さはそれぞれ少なくとも2でなければなりません。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| ドスト | [必須] 対象イメージ |
| rect_array | [必須] 指定された色幅と矩形の高さを埋めるために、画像領域array_ptrは2つ以上でなければなりません |
| array_size | [必須] 領域配列のサイズ。 |
| 彩色彩色 | [必須] 塗りつぶし |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.20.5 長方形 {#3205-imrectangle}

```text
IM_API IM_STATUS imrectangle(rga_buffer_t dst,
                             im_rect rect,
                             uint32_t color,
                             int thickness,
                             int sync = 1,
                             int *release_fence_fd = NULL);
```

色の境界線を、色を使用して、外側の境界線を 指定する矩形の厚さの境界線を描きます。負の厚さは固体長方形を満たします。カラーパラメータは、A、B、G、Rと高〜低ビットでRGBAを指定します。例えば、赤:色=0x000000ff。矩形の幅と高さはそれぞれ少なくとも2でなければなりません。

| パラメータ | 説明 |
| --- | --- |
| ドスト | [必須] 対象イメージ |
| 長方形 | [必須] 指定された色幅と矩形の高さを埋めるために画像領域は、より大きいか2に等しい必要があります |
| 彩色彩色 | [必須] 塗りつぶし |
| 厚み: | [必須] 長方形を構成する線の厚さ。 マイナス値は-1のように、関数が満たされた長方形を描画しなければならないことを意味します。 |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.20.6 imrectangleArray {#3206-imrectanglearray}

```text
IM_API IM_STATUS imrectangleArray(rga_buffer_t dst,
                                  im_rect *rect_array,
                                  int array_size,
                                  uint32_t color,
                                  int thickness,
                                  int sync = 1,
                                  int *release_fence_fd = NULL);
```

複数の矩形領域の周りの厚さの境界線を描画します。, 色を使用して, 1 つずつ. 負の厚さは固体長方形を満たします. カラーパラメータは、RGBAを指定します, Aと, B, G, R から高〜低ビット; 例えば, 赤: 色 = 0x000000ff. 矩形の幅と高さはそれぞれです 2.

| パラメータ | 説明 |
| --- | --- |
| ドスト | [必須] 対象イメージ |
| rect_array | [必須] 指定された色幅と矩形の高さを埋めるために、画像領域array_ptrは2つ以上でなければなりません |
| array_size | [必須] 領域配列のサイズ。 |
| 彩色彩色 | [必須] 塗りつぶし |
| 厚み: | [必須] 長方形を構成する線の厚さ。 マイナス値は-1のように、関数が満たされた長方形を描画しなければならないことを意味します。 |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.20.7 imrectangleTask {#3207-imrectangletask}

```text
IM_API IM_STATUS imrectangleTask(im_job_handle_t job_handle,
                                 rga_buffer_t dst,
                                 im_rect rect,
                                 uint32_t color,
                                 int thickness);
```

job_handleを使用して、ジョブに長方形の画像境界を追加します。 使用法は、不規則な角度にマッチします。 矩形の幅と高さはそれぞれ少なくとも2でなければなりません。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| ドスト | [必須] 対象イメージ |
| 長方形 | [必須] 指定された色幅と矩形の高さを埋めるために画像領域は、より大きいか2に等しい必要があります |
| 彩色彩色 | [必須] 塗りつぶし |
| 厚み: | [必須] 長方形を構成する線の厚さ。 マイナス値は-1のように、関数が満たされた長方形を描画しなければならないことを意味します。 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.20.8 imrectangleTaskArray {#3208-imrectangletaskarray}

```text
IM_API IM_STATUS imrectangleTaskArray(im_job_handle_t job_handle,
                                      rga_buffer_t dst,
                                      im_rect *rect_array,
                                      int array_size,
                                      uint32_t color,
                                      int thickness);
```

job_handleを使用して、複数の長方形の画像境界線をジョブに追加します。 使用法はimrectangleArrayにマッチします。 矩形の幅と高さはそれぞれ少なくとも2でなければなりません。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| ドスト | [必須] 対象イメージ |
| rect_array | [必須] 指定された色幅と矩形の高さを埋めるために、画像領域array_ptrは2つ以上でなければなりません |
| array_size | [必須] 領域配列のサイズ。 |
| 彩色彩色 | [必須] 塗りつぶし |
| 厚み: | [必須] 長方形を構成する線の厚さ。 マイナス値は-1のように、関数が満たされた長方形を描画しなければならないことを意味します。 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.20.9 immakeBorder {#3209-immakeborder}

```text
IM_API IM_STATUS immakeBorder(rga_buffer_t src,
                              rga_buffer_t dst,
                              int top,
                              int bottom,
                              int left,
                              int right,
                              int border_type,
                              int value = 0,
                              int sync = 1,
                              int acquir_fence_fd = -1,
                              int *release_fence_fd = NULL);
```

入出力イメージに上/下/左/右ピクセルの境界線を追加し、結果を宛先バッファに書きます。上/下/右の各部分は少なくとも2でなければなりません。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] ソースイメージ入力 |
| ドスト | [必須] 出力対象イメージ |
| トップ | [必須] 上位ピクセル数 |
| ボトム | [必須] 下部ピクセル数 |
| 左 | [必須] 左ピクセル数 |
| そうだよ | [必須] 右側のピクセル数 |
| border_type | [必須] ボーダータイプ IM_BORDER_CONSTANT // iiiiii abcdefgh iiiiiii 特定の値 'i' IM_BORDER_REFLECT //fedcba abcdefgh hgfedcb IM_BORDER_WRAP //cdefgh abcdefgh abcdefg |
| 値 | [オプション] 境界が埋め込まれるピクセル値 |
| 同期する | [オプション] 動作が完了するまで待ちます |
| acquire_fence_fd | [必須] を非同期モードで使用し、foracquire_fence 信号を待ちた後にジョブを実行します |
| release_fence_fd | [必須] は、非同期モードで使用し、imsync() のパラメーターとして使用されます。 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.21 イメージモザイク {#321-image-mosaic}

#### 3.21.1 イモサチ {#3211-immosaic}

```text
IM_API IM_STATUS immosaic(const rga_buffer_t image,
                          im_rect rect,
                          int mosaic_mode,
                          int sync = 1,
                          int *release_fence_fd = NULL);
```

指定した画像領域にモザイクマスクを適用します。

| パラメータ | 説明 |
| --- | --- |
| 映像 | [必須] 対象イメージ |
| 長方形 | [必須] モザイクに画像領域 |
| mosaic_mode | [必須] モザイクモードを設定する IM_MOSAIC_8 IM_MOSAIC_16 IM_MOSAIC_32 IM_MOSAIC_64 IM_MOSAIC_128 |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.21.2 immosaicArray {#3212-immosaicarray}

```text
IM_API IM_STATUS immosaicArray(const rga_buffer_t image,
                               im_rect *rect_array,
                               int array_size,
                               int mosaic_mode,
                               int sync = 1,
                               int *release_fence_fd = NULL);
```

複数の画像領域に1つずつモザイクマスクを適用します。

| パラメータ | 説明 |
| --- | --- |
| 映像 | [必須] 対象イメージ |
| rect_array | [必須] モザイクに画像領域array_ptr |
| array_size | [必須] 領域配列のサイズ。 |
| mosaic_mode | [必須] モザイクモードを設定する IM_MOSAIC_8 IM_MOSAIC_16 IM_MOSAIC_32 IM_MOSAIC_64 IM_MOSAIC_128 |
| 同期する | [オプション] 動作が完了するまで待ちます |
| release_fence_fd | [オプション]非同期モードで使用、insync() のパラメーターとして |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.21.3 immosaicTask {#3213-immosaictask}

```text
IM_API IM_STATUS immosaicTask(im_job_handle_t job_handle,
                              const rga_buffer_t image,
                              im_rect rect,
                              int mosaic_mode);
```

指定したジョブにモザイクマスクを追加するには、job_handle を使用します。 使用方法は、イモサックと同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| 映像 | [必須] 対象イメージ |
| 長方形 | [必須] モザイクに画像領域 |
| mosaic_mode | [必須] モザイクモードを設定する IM_MOSAIC_8 IM_MOSAIC_16 IM_MOSAIC_32 IM_MOSAIC_64 IM_MOSAIC_128 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.21.4 immosaicTaskArray {#3214-immosaictaskarray}

```text
IM_API IM_STATUS immosaicTaskArray(im_job_handle_t job_handle,
                                   const rga_buffer_t image,
                                   im_rect *rect_array,
                                   int array_size,
                                   int mosaic_mode);
```

指定したジョブに複数の画像領域のモザイクマスクを追加するには、job_handle を使用します。 使用法は immosaicArray と同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| 映像 | [必須] 対象イメージ |
| rect_array | [必須] モザイクに画像領域array_ptr |
| array_size | [必須] 領域配列のサイズ。 |
| mosaic_mode | [必須] モザイクモードを設定する IM_MOSAIC_8 IM_MOSAIC_16 IM_MOSAIC_32 IM_MOSAIC_64 IM_MOSAIC_128 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.22 画像処理 {#322-image-processing}

#### 3.22.1 のインフルエンザ {#3221-improcess}

```text
IM_STATUS improcess(rga_buffer_t src,
                    rga_buffer_t dst,
                    rga_buffer_t pat,
                    im_rect srect,
                    im_rect drect,
                    im_rect prect,
                    int acquire_fence_fd,
                    int *release_fence_fd,
                    im_opt_t *opt,
                    int usage);
```

RGA は画像操作機能を統合しました。他の API は、この API の上部に実装されています。improcess は、より複雑な組み合わせをサポートしています。以下のとおり定義された使用法による画像操作の設定を行います。

```text
typedef enum {
    /* Rotation */
    IM_HAL_TRANSFORM_ROT_90     = 1 << 0,
    IM_HAL_TRANSFORM_ROT_180    = 1 << 1,
    IM_HAL_TRANSFORM_ROT_270    = 1 << 2,
    IM_HAL_TRANSFORM_FLIP_H     = 1 << 3,
    IM_HAL_TRANSFORM_FLIP_V     = 1 << 4,
    IM_HAL_TRANSFORM_FLIP_H_V   = 1 << 5,
    IM_HAL_TRANSFORM_MASK       = 0x3f,
    /*
     * Blend
     * Additional blend usage, can be used with both source and target configs.
     * If none of the below is set, the default "SRC over DST" is applied.
     */
    IM_ALPHA_BLEND_SRC_OVER     = 1 << 6,     /* Default, Porter-Duff "SRC over DST" */
    IM_ALPHA_BLEND_SRC          = 1 << 7,     /* Porter-Duff "SRC" */
    IM_ALPHA_BLEND_DST          = 1 << 8,     /* Porter-Duff "DST" */
    IM_ALPHA_BLEND_SRC_IN       = 1 << 9,     /* Porter-Duff "SRC in DST" */
    IM_ALPHA_BLEND_DST_IN       = 1 << 10,    /* Porter-Duff "DST in SRC" */
    IM_ALPHA_BLEND_SRC_OUT      = 1 << 11,    /* Porter-Duff "SRC out DST" */
    IM_ALPHA_BLEND_DST_OUT      = 1 << 12,    /* Porter-Duff "DST out SRC" */
    IM_ALPHA_BLEND_DST_OVER     = 1 << 13,    /* Porter-Duff "DST over SRC" */
    IM_ALPHA_BLEND_SRC_ATOP     = 1 << 14,    /* Porter-Duff "SRC ATOP" */
    IM_ALPHA_BLEND_DST_ATOP     = 1 << 15,    /* Porter-Duff "DST ATOP" */
    IM_ALPHA_BLEND_XOR          = 1 << 16,    /* Xor */
    IM_ALPHA_BLEND_MASK         = 0x1ffc0,

    IM_ALPHA_COLORKEY_NORMAL    = 1 << 17,
    IM_ALPHA_COLORKEY_INVERTED  = 1 << 18,
    IM_ALPHA_COLORKEY_MASK      = 0x60000,

    IM_SYNC                     = 1 << 19,
    IM_ASYNC                    = 1 << 26,
    IM_CROP                     = 1 << 20,    /* Unused */
    IM_COLOR_FILL               = 1 << 21,
    IM_COLOR_PALETTE            = 1 << 22,
    IM_NN_QUANTIZE              = 1 << 23,
    IM_ROP                      = 1 << 24,
    IM_ALPHA_BLEND_PRE_MUL      = 1 << 25,
} IM_USAGE;
```

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力 imageA |
| ドスト | [必須] 出力イメージ |
| タブレット | [必須] 入出力 imageB |
| シュレック | [必須] src 農作地域 |
| ドレッチェ | [必須] dst 作物領域 |
| プレクト | [必須] 農作物地域 |
| acquire_fence_fd | [必須] 同期モードで使用し、foracquire_fence信号を待ちた後にジョブを実行します |
| release_fence_fd | [必須] 非同期モードで使用し、imsync() のパラメーターとして |
| おすすめ | [必須] 操作オプション typedef struct im_opt { int 色; im_colorkey_range colorkey_range; im_nn_t ; int rop_code; 優先順位; int コア; im_opt_t; |
| 利用方法 | [必須]画像操作の使用状況 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

#### 3.22.2 improcessTask {#3222-improcesstask}

```text
IM_API IM_STATUS improcessTask(im_job_handle_t job_handle,
                               rga_buffer_t src,
                               rga_buffer_t dst,
                               rga_buffer_t pat,
                               im_rect srect,
                               im_rect drect,
                               im_rect prect,
                               im_opt_t *opt_ptr,
                               int usage);
```

指定したジョブに結合した画像処理を追加するには、job_handle を使用します。 使用方法は、improcess と同じです。

| パラメータ | 説明 |
| --- | --- |
| job_handle | [必須] ジョブハンドル |
| エスケープ | [必須] 入出力 imageA |
| ドスト | [必須] 出力イメージ |
| タブレット | [必須] 入出力 imageB |
| シュレック | [必須] src 農作地域 |
| ドレッチェ | [必須] dst 作物領域 |
| プレクト | [必須] 農作物地域 |
| acquire_fence_fd | [必須] 同期モードで使用し、foracquire_fence信号を待ちた後にジョブを実行します |
| release_fence_fd | [必須] 非同期モードで使用し、imsync() のパラメーターとして |
| おすすめ | [必須] 操作オプション typedef struct im_opt { int 色; im_colorkey_range colorkey_range; im_nn_t ; int rop_code; 優先順位; int コア; im_opt_t; |
| 利用方法 | [必須]画像操作の使用状況 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.23 変数の検証 {#323-parameter-validation}

#### 3.23.1 チェック {#3231-imcheck}

```text
IM_API IM_STATUS imcheck(const rga_buffer_t src, const rga_buffer_t dst,
                         const im_rect src_rect, const im_rect dst_rect,
                         const int mode_usage);
IM_API IM_STATUS imcheck_composite(const rga_buffer_t src, const rga_buffer_t dst, const rga_buffer_t pat,
                                   const im_rect src_rect, const im_rect dst_rect, const im_rect pat_rect,
                                   const int mode_usage);
```

RGAジョブパラメータの設定後、このインターフェイスを使用して、パラメータの有効性と現在のハードウェアのサポートを確認します。

開発中やデバッグ時にのみ、パフォーマンスの損失を繰り返すチェックを回避します。

| パラメータ | 説明 |
| --- | --- |
| エスケープ | [必須] 入出力 imageA |
| ドスト | [必須] 出力イメージ |
| タブレット | [オプション] 入出力 imageB |
| シュレック | [必須] src 農作地域 |
| ドレッチェ | [必須] dst 作物領域 |
| プレクト | [オプション] フードの農作物地域 |
| 利用方法 | [オプション]画像操作の使用 |

成功にIM_STATUS_NOERRORを返す、そうでなければ負のエラーコード。

### 3.24 同期 {#324-synchronization}

#### 3.24.1 非同期 {#3241-imsync}

```text
IM_STATUS imsync(int fence_fd);
```

非同期モードでは、このインターフェイスを返したrelease_fence_fdに呼び出して、完了を待ちます。他のAPIで0に同期すると、非同期コール、OpenGL glFlushにアナログできます。その後の呼び出しは、glFinishの効果を提供します。

| パラメータ | 説明 |
| --- | --- |
| fence_fd | [必須] fence_fd 待機 |

成功にIM_STATUS_SUCCESSを返す、そうでなければ負のエラーコード。

### 3.25 スレッドコンテキスト構成 {#325-thread-context-configuration}

#### 3.25.1 設定 {#3251-imconfig}

```text
IM_STATUS  imconfig(IM_CONFIG_NAME name, uint64_t value);
```

異なる設定名を使用して現在のスレッドコンテキストを設定します。このコンテキストはデフォルトを供給し、インターフェイス引数よりも優先順位が低いです。呼び出しがパラメーターを設定しない場合、そのコンテキストのデフォルトが使用されます。そうしないと、インタフェース引数はコールの優先度を取ります。

| パラメータ | 説明 |
| --- | --- |
| 名前 | [必須] コンテキストコンフィグ名: IM_CONFIG_SCHEDULER_CORE -- タスク処理コアのIM_CONFIG_PRIORITY -- タスク優先 IM_CHECK_CONFIG -- 検証を有効にします |
| 値 | [必須] 設定値 IM_CONFIG_SCHEDULER_CORE : IM_SCHEDULER_RGA3_CORE0 IM_SCHEDULER_RGA3_CORE1 IM_SCHEDULER_RGA2_CORE0 IM_SCHEDULER_RGA3_DEFAULT IM_SCHEDULER_RGA2_DEFAULT IM_CONFIG_PRIORITY: 0 _ 6 IM_CHECK_CONFIG: TRUE FALSE |

優先してコアは、非常に特権設定です。誤った使用はシステムがクラッシュしたり、デッドロックしたりできます。開発/デバッグのためにのみ使用してください。生産でそれらを構成することは強くお勧めします。成功にIM_STATUS_SUCCESSを返す、または負のエラーコード。

## 4. . データ構造 {#4-data-structures}

この章では、アプリケーションインターフェイスで使用されるデータ構造を詳細に説明します。

### 4.1 概要 {#41-overview}

| データ構造 | 説明 |
| --- | --- |
| rga_buffer_t | 画像バッファ情報 |
| im_rect | 実際の画像操作領域 |
| im_opt_t | 画像操作オプション |
| im_job_handle_t | RGA ジョブハンドル |
| rga_buffer_handle_t | RGA-driverイメージバッファハンドル |
| im_handle_param_t | インポートする画像バッファのプロパティ |
| im_context_t | 現在のスレッドのデフォルトコンテキスト |
| im_nn_t | NN のプリプロセッシングパラメータ |
| im_colorkey_range | カラーキー範囲 |

### 4.2 詳細な説明 {#42-detailed-descriptions}

#### 4.2.1 rga_buffer_t {#421-rga_buffer_t}

1つのチャネルのための画像バッファ情報。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct {
    void* vir_addr;                     /* virtual address */
    void* phy_addr;                     /* physical address */
    int fd;                             /* shared fd */
    rga_buffer_handle_t handle;         /* buffer handle */

    int width;                          /* width */
    int height;                         /* height */
    int wstride;                        /* wstride */
    int hstride;                        /* hstride */
    int format;                         /* format */

    int color_space_mode;               /* color_space_mode */
    int global_alpha;                   /* global_alpha */
    int rd_mode;
} rga_buffer_t;
```

| 会員パラメータ | 説明 |
| --- | --- |
| vir_addr | バーチャルイメージバッファアドレス。 |
| phy_addr | 目立たない物理的イメージバッファアドレス。 |
| fd | DMAイメージバッファファイルディスクリプタ。 |
| ハンドル | RGAにインポートされた画像バッファのメモリハンドル。 |
| 幅 | 演算範囲の幅、ピクセル単位 |
| 高さ | 演算レギオンの高さ、ピクセル単位。 |
| ウィストライド | ピクセルの画像幅のstride。 |
| ヒストライド | ピクセルの画像高さのstride。 |
| フォーマット | 映像形式。 |
| color_space_mode | 映像カラースペース。 |
| global_alpha | グローバルアルファ |
| rd_mode | 現在のチャネルはモードを読みました。 |

注意: vir_addr、phy_addr、fd、またはイメージバッファを記述するハンドルのいずれかを選択します。 いくつかの割り当てられた場合は、デフォルト優先順位で1つだけ選択されます。 &gt; phy_addr &gt; fd &gt; vir_addrの処理。

#### 4.2.2 im_rect {#422-im_rect}

1つのチャネルのための実際の操作領域。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct {
    int x;        /* upper-left x */
    int y;        /* upper-left y */
    int width;    /* width */
    int height;   /* height */
} im_rect;
```

| 会員パラメータ | 説明 |
| --- | --- |
| x | 演算式はピクセル単位でx座標を、開始します。 |
| y | 演算調整はピクセル単位でy座標を始動させます。 |
| 幅 | 演算範囲の幅、ピクセル単位 |
| 高さ | 演算レギオンの高さ、ピクセル単位。 |

動作領域は、画像サイズ(x +幅)&lt; = wstrideと(y + height)&lt;= hstrideを超えてはならない。

#### 4.2.3 im_opt_t {#423-im_opt_t}

現在のタスクのイメージ操作オプション。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct im_opt {
    im_api_version_t version DEFAULT_INITIALIZER(RGA_CURRENT_API_HEADER_VERSION);
    int color;                          /* color, used by color fill */
    im_colorkey_range colorkey_range;   /* range value of color key */
    im_nn_t nn;
    int rop_code;
    int priority;
    int core;
    int mosaic_mode;
    im_osd_t osd_config;
    im_intr_config_t intr_config;
    char reserve[128];
} im_opt_t;
```

| 会員パラメータ | 説明 |
| --- | --- |
| バージョン | 現在のヘッダーバージョン |
| 彩色彩色 | 映像は色を満たします。 |
| colorkey_range | カラーキー範囲の設定。 |
| トン | NNプリプロセッシング(定量化) |
| rop_code | ROP のオペーションの設定。 |
| 優先順位 | 現在のタスク優先順位。 |
| コアコア | 現在のタスクのハードウェアコア。 |
| mosaic_mode | モザイクモード。 |
| osd_config | OSD テキストオーバーレイの反転/統計設定。 |
| intr_config | 初期入力モード。 |
| インフォメーション | スタッフ紹介 |

優先してコアは、非常に特権設定です。誤った使用はシステムがクラッシュしたり、デッドロックしたりできます。開発/デバッグのためにのみ使用してください。生産でそれらを構成することは強くお勧めします。

#### 4.2.4 im_job_handle_t {#424-im_job_handle_t}

現在設定したジョブを識別する RGA ジョブ処理。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef uint32_t im_job_handle_t;
```

設定が失敗した場合は、現在のジョブハンドルを imcancelJob で解放し、メモリリークを回避します。

#### 4.2.5 rga_buffer_handle_t {#425-rga_buffer_handle_t}

RGA-driverイメージバッファハンドル。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef int rga_buffer_handle_t;
```

メモリーを使わずに、releasebuffer_handleでリリースしてメモリリークを回避します。

#### 4.2.6 im_handle_param_t {#426-im_handle_param_t}

インポートする画像バッファの記述パラメータ。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct im_handle_param {
    uint32_t width;
    uint32_t height;
    uint32_t format;
} im_handle_param_t;
```

| 会員パラメータ | 説明 |
| --- | --- |
| width_stride | インポートされたバッファの横のストライド、ピクセル。 |
| height_stride | インポートされたバッファの垂直ストライド、ピクセル。 |
| フォーマット | インポートするイメージバッファのフォーマット。 |

この構造は、割り当てられたバッファサイズを表しています。 実際の割り当てが設定されたサイズよりも小さい場合は、importbuffer_T は失敗します。

#### 4.2.7 im_nn_t {#427-im_nn_t}

NN の事前処理(量化)の変数。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct im_nn {
    int scale_r;                /* scaling factor on R channal */
    int scale_g;                /* scaling factor on G channal */
    int scale_b;                /* scaling factor on B channal */
    int offset_r;               /* offset on R channal */
    int offset_g;               /* offset on G channal */
    int offset_b;               /* offset on B channal */
} im_nn_t;
```

| 会員パラメータ | 説明 |
| --- | --- |
| scale_r | 赤チャネルスケール要因。 |
| scale_g | 緑のチャネルのスケールの要因。 |
| scale_b | 青いチャネルのスケールの要因。 |
| offset_r | 赤チャネルオフセット。 |
| offset_g | 緑のチャネルのオフセット。 |
| offset_b | 青いチャネルのオフセット。 |

注意: なし。

#### 4.2.8 im_colorkey_range {#428-im_colorkey_range}

カラーキーの範囲。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct {
    int max;                    /* The Maximum value of the color key */
    int min;                    /* The minimum value of the color key */
} im_colorkey_range;
```

| 会員パラメータ | 説明 |
| --- | --- |
| 最大 | 最大カラーキー値。 |
| 分 | 最小色キー値。 |

注意: なし。

#### 4.2.9 im_osd_block_t {#429-im_osd_block_t}

OSD テキストブロックの説明設定。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct im_osd_block {
    int width_mode;                 // normal or different
                                    //   IM_OSD_BLOCK_MODE_NORMAL
                                    //   IM_OSD_BLOCK_MODE_DIFFERENT
    union {
        int width;                  // normal_mode block width
        int width_index;            // different_mode block width index in RAM
    };

    int block_count;                // block count

    int background_config;          // background config is bright or dark
                                    //   IM_OSD_BACKGROUND_DEFAULT_BRIGHT
                                    //   IM_OSD_BACKGROUND_DEFAULT_DARK

    int direction;                  // osd block direction
                                    //   IM_OSD_MODE_HORIZONTAL
                                    //   IM_OSD_MODE_VERTICAL

    int color_mode;                 // using src1 color or config color
                                    //   IM_OSD_COLOR_PIXEL
                                    //   IM_OSD_COLOR_EXTERNAL
    im_color_t normal_color;        // config color: normal
    im_color_t invert_color;        // config color: invert
} im_osd_block_t;
```

| 会員パラメータ | 説明 |
| --- | --- |
| width_mode | ブロック幅モード: 等幅: IM_OSD_BLOCK_MODE_NORMAL. 比類のない幅: IM_OSD_BLOCK_MODE_DIFFERENT. |
| 幅/width_index | 幅: 等しい幅のブロック モードで使用される; 現在の仕事 OSD のブロックの幅を与えます。 width_index: 比例しないブロックモードで使用; 内部RAMで現在使用されている幅設定テーブルをインデックス化します。 |
| block_count | テキストブロック数 |
| background_config | テキスト背景の明るさ:白の黒いテキスト:IM_OSD_BACKGROUND_DEFAULT_BRIGHT。 黒いの白いテキスト:IM_OSD_BACKGROUND_DEFAULT_DARK。 |
| 方向方向: | OSDの方向:縦:IM_OSD_MODE_VERTICAL。 横: IM_OSD_MODE_HORIZONTAL。 |
| color_mode | OSDブロックカラーモード:ピクセルカラー:IM_OSD_COLOR_PIXEL。 外部色: IM_OSD_COLOR_EXTERNAL。 |
| normal_color | 外部に指定されたテキストブロックの色を通常の(非変換)状態で指定します。 |
| invert_color | 外部に指定されたテキストブロックの色を反転するとき。 |

注意: なし。

#### 4.2.10 im_osd_invert_factor_t {#4210-im_osd_invert_factor_t}

OSDカラーバージョンのフォーミュラ設定。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct im_osd_invert_factor {
    uint8_t alpha_max;
    uint8_t alpha_min;
    uint8_t yg_max;
    uint8_t yg_min;
    uint8_t crb_max;
    uint8_t crb_min;
} im_osd_invert_factor_t;
```

方式: `MAX(channel_min_factor, channel_max_factor - channel_value)`。 ノート:なし。

#### 4.2.11 im_osd_invert_t {#4211-im_osd_invert_t}

OSDカラーバージョン設定

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct im_osd_invert {
    int invert_channel;         // invert channel config:
                                //   IM_OSD_INVERT_CHANNEL_NONE
                                //   IM_OSD_INVERT_CHANNEL_Y_G
                                //   IM_OSD_INVERT_CHANNEL_C_RB
                                //   IM_OSD_INVERT_CHANNEL_ALPHA
                                //   IM_OSD_INVERT_CHANNEL_COLOR
                                //   IM_OSD_INVERT_CHANNEL_BOTH
    int flags_mode;             // use external or inertnal RAM invert flags
                                //   IM_OSD_FLAGS_EXTERNAL
                                //   IM_OSD_FLAGS_INTERNAL
    int flags_index;            // flags index when using internal RAM invert flags

    uint64_t invert_flags;      // external invert flags
    uint64_t current_flags;     // current flags

    int invert_mode;            // invert use swap or factor
                                //   IM_OSD_INVERT_USE_FACTOR
                                //   IM_OSD_INVERT_USE_SWAP
    im_osd_invert_factor_t factor;

    int threash;
} im_osd_invert_t;
```

| 会員パラメータ | 説明 |
| --- | --- |
| invert_channel | 変換されたチャンネル: デフォルトでは、なし: IM_OSD_INVERT_CHANNEL_NONE. Y/G: IM_OSD_INVERT_CHANNEL_Y_G。 C(UV)/RB:IM_OSD_INVERT_CHANNEL_C_RB. アルファ: IM_OSD_INVERT_CHANNEL_ALPHA。 色: IM_OSD_INVERT_CHANNEL_COLOR、すなわち(IM_OSD_INVERT_CHANNEL_Y_G &#124; IM_OSD_INVERT_CHANNEL_C_RB)。 全て: IM_OSD_INVERT_CHANNEL_BOTH、すなわち(IM_OSD_INVERT_CHANNEL_COLOR &#124; IM_OSD_INVERT_CHANNEL_ALPHA)。 |
| flags_mode | 反転ガイダンスモード(ソース代入):内部のガイダンス:IM_OSD_FLAGS_EXTERNAL、内部RAMで収集されたインバージョンフラグを使用して。 外部の指導:外部に提供した指導を使用してIM_OSD_FLAGS_INTERNAL。 |
| flags_index | 社内RAMで現在使用している inversion-guidance フラグテーブルのインデックス。 |
| invert_flags | 64ビット外部に、バージョン設定テーブルを入力。 |
| current_flags | 現在のタスクによって収集された64ビット反転設定テーブル。タスク完了後に読みます。 |
| invert_mode | 反転モード: カスタム式: IM_OSD_INVERT_USE_FACTOR. デフォルト式: IM_OSD_INVERT_USE_SWAP; YUV の U と V を交換するか、R と RGB の B を交換します。 |
| 仕様 | 色の反転式。 |
| トレア | 反転しきい値。 |

注意: なし。

#### 4.2.12 im_osd_bpp2_t {#4212-im_osd_bpp2_t}

OSD BPP2-to-RGB フォーマットマッピング構成。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct im_osd_bpp2 {
    uint8_t  ac_swap;       // ac swap flag
                            // 0: CA
                            // 1: AC
    uint8_t  endian_swap;   // rgba2bpp endian swap
                            // 0: Big endian
                            // 1: Little endian
    im_color_t color0;
    im_color_t color1;
} im_osd_bpp2_t;
```

| 会員パラメータ | 説明 |
| --- | --- |
| ac_swap | AC レイアウトモード。 |
| endian_swap | エンドアンス構成。 |
| 色0 | 色をマップした色= 0 |
| 色1 | 色をマッピングした = 1. |

注意: なし。

#### 4.2.13 im_osd_t {#4213-im_osd_t}

OSD機能構成。

パス: `im2d_api/im2d_type.h`。 定義:

```text
typedef struct im_osd {

  int osd_mode;                 // osd mode: statistics or auto_invert
  im_osd_block_t block_parm;    // osd block info config
  im_osd_invert_t invert_config;
  im_osd_bpp2_t bpp2_info;
} im_osd_t;
```

| 会員パラメータ | 説明 |
| --- | --- |
| osd_mode | OSDモード:統計:IM_OSD_MODE_STATISTICS。 変換: IM_OSD_MODE_AUTO_INVERT. |
| block_parm | OSD ブロックのパラメーター。 |
| invert_config | 色のバージョン設定。 |
| bpp2_info | bpp2-rgb フォーマットの設定。 |

注意: なし。

## 5. .. 試験ケースとデバッグ {#5-test-cases-and-debugging}

デモを実行し、ソースコードを調べるのは、開発者が上記のインターフェイスを素早く理解して使用するのに役立ちます。

### 5.1 ファイルをテストする {#51-test-files}

事前にテスト入力/出力バイナリファイルを用意します。 /sample/sample_file のデフォルト RGBA8888 のソース イメージは直接使用できます。 ソース画像を/data/ で保存します。 Androidデバイスまたは /usr/data の Linux デバイスで。 ファイル命名規則:

```text
in%dw%d-h%d-%s.bin
out%dw%d-h%d-%s.bin

⽰例：
1280×720 RGBA8888的输⼊图像： in0w1280-h720-rgba8888.bin
1280×720 RGBA8888的输出图像： out0w1280-h720-rgba8888.bin
```

パラメータの意味:入力ファイルでは、ファイルと出力ファイルが使用アウトします。 最初の%dは、ファイルインデックス、通常0、同一の形式と寸法のファイルを区別します。 2番目の%は幅、通常は仮想幅です。 3番目の値は高さ、通常は仮想高さです。 4番目の%はフォーマット名です。 一般的な定義済みのテストフォーマットは次のとおりです。 他の形式の文字列はrgaUtils.cppにリストされています。

| フォーマット(Android) | フォーマット(Linux) | 名前 |
| --- | --- | --- |
| HAL_PIXEL_FORMAT_RGB_565 | RK_FORMAT_RGB_565 | rgb565(rgb565) の使い方 |
| HAL_PIXEL_FORMAT_RGB_888 | RK_FORMAT_RGB_888 | rgb888(rgb888)の特長 |
| HAL_PIXEL_FORMAT_RGBA_8888 | RK_FORMAT_RGBA_8888 | rgba8888の特長 |
| HAL_PIXEL_FORMAT_RGBX_8888 | RK_FORMAT_RGBX_8888 | rgbx8888の特長 |
| HAL_PIXEL_FORMAT_BGRA_8888 | RK_FORMAT_BGRA_8888 | "bgra8888" の |
| HAL_PIXEL_FORMAT_YCrCb_420_SP | RK_FORMAT_YCrCb_420_SP | crcb420spの |
| HAL_PIXEL_FORMAT_YCrCb_NV12 | RK_FORMAT_YCbCr_420_SP | "nv12" の |
| HAL_PIXEL_FORMAT_YCrCb_NV12_VIDEO | / | "nv12" の |
| HAL_PIXEL_FORMAT_YCrCb_NV12_10 | RK_FORMAT_YCbCr_420_SP_10B | "nv12_10" |

デフォルト入力は1280x720 RGBA8888です。 /dataまたは/usr/dataでin0w1280-h720-rgba8888.binを用意します。 構成は同じディレクトリにin1w1280-h720-rgba8888.binを付加的に要求します。

### 5.2 デバッギング {#52-debugging}

デモは、次のログ(画像コピー例)を表示します。 アンドロイドのログ:

```text
# rgaImDemo --copy

librga:RGA_GET_VERSION:3.02,3.020000                    //RGA版本
ctx=0x7ba35c1520,ctx->rgaFd=3                           //RGA上下⽂
Start selecting mode
im2d copy ..                                            //RGA运⾏模式
GraphicBuffer check ok
GraphicBuffer check ok
lock buffer ok
open file ok                                            //src⽂件的状态，如果/data/⽬录下没有对应⽂件这⾥会报错
unlock buffer ok
lock buffer ok
unlock buffer ok
copying .... successfully                               //标志运⾏成功
open /data/out0w1280-h720-rgba8888.bin and write ok     //输出⽂件名以及⽬录
```

Linux のログ:

```text
# rgaImDemo --copy

librga:RGA_GET_VERSION:3.02,3.020000                    //RGA版本
ctx=0x2b070,ctx->rgaFd=3                                //RGA上下⽂
Rga built version:version:1.00
Start selecting mode
im2d copy ..                                            //RGA运⾏模式
open file                                               //src⽂件的状态，如果/usr/data/⽬录下没有对应⽂件这⾥会报错
copying .... Run successfully                           //标志运⾏成功
open /usr/data/out0w1280-h720-rgba8888.bin and write ok //输出⽂件名以及⽬录
```

Android 上で RGA ログの詳細を知りたい場合は、vendor.rga.log (sys.rga.log ) を使用して RGA 設定ログを有効にします。

```text
setprop vendor.rga.log 1        打开RGA log打印
logcat -s librga                开启并过滤log打印
setprop vendor.rga.log 0        关闭RGA log打印
```

Linux では、_DEBUG を core/NormalRgaContext.h に 1 つに設定し、再構築します。

```text
#ifdef LINUX

-#define __DEBUG 0
+#define __DEBUG 1
```

典型的なログは続きます。 関連するRKエンジニアによる分析のためにRedMineにアップロードすることができます。 アンドロイドのログ:

```text
D librga  : <<<<-------- print rgaLog -------->>>>
D librga  : src->hnd = 0x0 , dst->hnd = 0x0
D librga  : srcFd = 11 , phyAddr = 0x0 , virAddr = 0x0
D librga  : dstFd = 15 , phyAddr = 0x0 , virAddr = 0x0
D librga  : srcBuf = 0x0 , dstBuf = 0x0
D librga  : blend = 0 , perpixelAlpha = 1
D librga  : scaleMode = 0 , stretch = 0;
D librga  : rgaVersion = 3.020000  , ditherEn =0
D librga  : srcMmuFlag = 1 , dstMmuFlag = 1 , rotateMode = 0
D librga  : <<<<-------- rgaReg -------->>>>
D librga  : render_mode=0 rotate_mode=0
D librga  : src:[b,0,e1000],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0
D librga  : dst:[f,0,e1000],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0
D librga  : pat:[0,0,0],x-y[0,0],w-h[0,0],vw-vh[0,0],f=0
D librga  : ROP:[0,0,0],LUT[0]
D librga  : color:[0,0,0,0,0]
D librga  : MMU:[1,0,80000521]
D librga  : mode[0,0,0,0]
```

Linux のログ:

```text
render_mode=0 rotate_mode=0
src:[0,a681a008,a68fb008],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0
dst:[0,a6495008,a6576008],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0
pat:[0,0,0],x-y[0,0],w-h[0,0],vw-vh[0,0],f=0
ROP:[0,0,0],LUT[0]
color:[0,0,0,0,0]
MMU:[1,0,80000521]
mode[0,0,0,0,0]
gr_color_x [0, 0, 0]
gr_color_x [0, 0, 0]
```

### 5.3 テストケース {#53-test-cases}

試験は、libga ソースツリーのsample/im2d_api_demo の下にあります。開発者は、必要に応じてデモ構成を変更できます。最初の実行時にデフォルトを使用します。ビルド手順はプラットフォームによって異なります。Android は mm コマンドをサポートしていますが、Linux は、librga.so を CMake で構築するときに同じディレクトリでテスト実行可能を生成します。コンパイルされた実行をデバイスに転送し、許可を付与し、それを実行してログを検査します。出力ファイルの期待値を確認してください。

#### 5.3.1 画像バッファの割り当て {#531-allocate-image-buffers}

デモは、USE_AHARDWAREBUFFERマクロで選択したRGA構成用のGグラフィックバッファとAHardwareBufferバッファを提供します。

```text
⽬录：librga/samples/im2d_api_demo/Android.mk
（line +15）

ifeq (1,$(strip $(shell expr $(PLATFORM_SDK_VERSION) \> 25)))
/*USE_AHARDWAREBUFFER为1则使⽤AHardwareBuffer，为0使⽤Graphicbuffer*/
LOCAL_CFLAGS += -DUSE_AHARDWAREBUFFER=1
endif
```

##### 5.3.1.1 グラフィックバッファ {#5311-graphicbuffer}

主にグラフィックバッファを初期化し、それを埋める/クリアし、rga_buffer_tをポップス化する3つの機能。

```text
/*传⼊src/dst的宽、⾼、图像格式，初始化Graphicbuffer*/
src_buf = GraphicBuffer_Init(SRC_WIDTH, SRC_HEIGHT, SRC_FORMAT);
dst_buf = GraphicBuffer_Init(DST_WIDTH, DST_HEIGHT, DST_FORMAT);

/*通过枚举值FILL_BUFF/EMPTY_BUFF，执⾏填充/清空Graphicbuffer*/
GraphicBuffer_Fill(src_buf, FILL_BUFF, 0);
if(MODE == MODE_BLEND)
    GraphicBuffer_Fill(dst_buf, FILL_BUFF, 1);
else
    GraphicBuffer_Fill(dst_buf, EMPTY_BUFF, 1);

/*填充rga_buffer_t结构体:src、dst*/
src = wrapbuffer_GraphicBuffer(src_buf);
dst = wrapbuffer_GraphicBuffer(dst_buf);
```

##### 5.3.1.2 AHardwareBuffer(アハードウェアバッファ) {#5312-ahardwarebuffer}

AHardwareBufferを初期化し、それを埋める/クリアし、rga_buffer_tをポジュレーションする3つの機能。

```text
/*传⼊src/dst的宽、⾼、图像格式，初始化AHardwareBuffer*/
AHardwareBuffer_Init(SRC_WIDTH, SRC_HEIGHT, SRC_FORMAT, &src_buf);
AHardwareBuffer_Init(DST_WIDTH, DST_HEIGHT, DST_FORMAT, &dst_buf);

/*通过枚举值FILL_BUFF/EMPTY_BUFF，执⾏填充/清空AHardwareBuffer*/
AHardwareBuffer_Fill(&src_buf, FILL_BUFF, 0);
if(MODE == MODE_BLEND)
    AHardwareBuffer_Fill(&dst_buf, FILL_BUFF, 1);
else
    AHardwareBuffer_Fill(&dst_buf, EMPTY_BUFF, 1);

/*填充rga_buffer_t结构体:src、dst*/
src = wrapbuffer_AHardwareBuffer(src_buf);
dst = wrapbuffer_AHardwareBuffer(dst_buf);
```

#### 5.3.2 ディスプレイヘルプ {#532-display-help}

テストヘルプを取得するには、次のコマンドを使用します。

```text
rgaImDemo -h
rgaImDemo --help
rgaImDemo
```

実行が成功したら、表示されるヘルプに従ってデモを使用してください。

```text
rk3399_Android10:/ # rgaImDemo
librga:RGA_GET_VERSION:3.02,3.020000
ctx=0x7864d7c520,ctx->rgaFd=3

=============================================================================================
   usage: rgaImDemo [--help/-h] [--while/-w=(time)] [--querystring/--querystring=<options>]
                    [--copy] [--resize=<up/down>] [--crop] [--rotate=90/180/270]
                    [--flip=H/V] [--translate] [--blend] [--cvtcolor]
                    [--fill=blue/green/red]
         --help/-h     Call help
         --while/w     Set the loop mode. Users can set the number of cycles by themselves.
         --querystring You can print the version or support information corresponding to the current version
of RGA according to the options.
                       If there is no input options, all versions and support information of the current
version of RGA will be printed.
                       <options>:
                       vendor           Print vendor information.
                       version          Print RGA version, and librga/im2d_api version.
                       maxinput         Print max input resolution.
                       maxoutput        Print max output resolution.
                       scalelimit       Print scale limit.
                       inputformat      Print supported input formats.
                       outputformat     Print supported output formats.
                       expected         Print expected performance.
                       all              Print all information.
         --copy        Copy the image by RGA.The default is 720p to 720p.
         --resize      resize the image by RGA.You can choose to up(720p->1080p) or down(720p->480p).
         --crop        Crop the image by RGA.By default, a picture of 300*300 size is cropped from (100,100).
         --rotate      Rotate the image by RGA.You can choose to rotate 90/180/270 degrees.

         --flip        Flip the image by RGA.You can choice of horizontal flip or vertical flip.
         --translate   Translate the image by RGA.Default translation (300,300).
         --blend       Blend the image by RGA.Default, Porter-Duff 'SRC over DST'.
         --cvtcolor    Modify the image format and color space by RGA.The default is RGBA8888 to NV12.
         --fill        Fill the image by RGA to blue, green, red, when you set the option to the corresponding
color.
=============================================================================================
```

引数の解析は /librga/demo/im2d_api_demo/args.cpp です。

#### 5.3.3 デモを繰り返し実行する {#533-run-the-demo-repeatedly}

繰り返しデモを実行するには、次のコマンドを使用します。ループコマンドは全ての引数をあらかじめ解釈しなければなりません。反復カウントはintです。デフォルト間隔は200msです。

```text
rgaImDemo -w6 --copy
rgaImDemo --while=6 --copy
```

#### 5.3.4 RGAバージョンのクエリとサポート {#534-query-rga-version-and-support}

クエリバージョンとサポート情報に次のコマンドを使用します。

```text
rgaImDemo --querystring
rgaImDemo --querystring=<options>
```

このコマンドはオプションを受け付けます。省略デフォルトは =all です。利用可能なオプション:

```text
options：
    =vendor             打印⼚商信息
    =version            打印版本信息
    =maxinput           打印⽀持的最⼤输⼊分辨率
    =maxoutput          打印⽀持的最⼤输出分辨率
    =scalelimit         打印⽀持的缩放倍数
    =inputformat        打印⽀持的输⼊格式
    =outputformat       打印⽀持的输出格式
    =expected           打印预期性能
    =all                打印所有信息
```

##### 5.3.4.1 コード解析 {#5341-code-analysis}

main() に渡された引数は、印刷された情報を選択します。

```text
/*将main()传参转化为QUERYSTRING_INFO枚举值*/
IM_INFO = (QUERYSTRING_INFO)parm_data[MODE_QUERYSTRING];
/*打印querystring()返回的字符串，即所需要的信息*/
printf("\n%s\n", querystring(IM_INFO));
```

#### 5.3.5 イメージのスケール {#535-image-scaling}

下記のコマンドで画像のスケーリングをテストします。

```text
rgaImDemo --resize=up
rgaImDemo --resize=down
```

この関数はオプションが必要です。 利用できる選択:

```text
options：
    =up                 图像分辨率放⼤⾄1920x1080
    =down               图像分辨率缩⼩⾄720x480
```

##### 5.3.5.1 コード解析 {#5351-code-analysis}

main() の up/down 引数は、拡大または縮小を選択します。選択したケースのバッファをリニアル化してクリアし、rga_buffer_t をポジュレーションし、最終的な src と dst イメージ記述子を imresize() に渡します。

```text
switch(parm_data[MODE_RESIZE])
{
    /*放⼤图像*/
    case IM_UP_SCALE :
        /*重新初始化Graphicbuffer为分辨率1920x1080对应⼤⼩*/
        dst_buf = GraphicBuffer_Init(1920, 1080, DST_FORMAT);
        /*清空buffer*/
        GraphicBuffer_Fill(dst_buf, EMPTY_BUFF, 1);
        /*重新填充存储dst数据的rga_buffer_t结构体*/
        dst = wrapbuffer_GraphicBuffer(dst_buf);
        break;

    case IM_DOWN_SCALE :
        /*重新初始化Graphicbuffer为分辨率1920x1080对应⼤⼩*/
        dst_buf = GraphicBuffer_Init(720, 480, DST_FORMAT);
        /*清空buffer*/
        GraphicBuffer_Fill(dst_buf, EMPTY_BUFF, 1);
        /*重新填充存储dst数据的rga_buffer_t结构体*/
        dst = wrapbuffer_GraphicBuffer(dst_buf);
        break;
}
/*将rga_buffer_t格式的结构体src、dst传⼊imresize()*/
STATUS = imresize(src, dst);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("resizing .... %s\n", imStrError(STATUS));
```

#### 5.3.6 イメージのクロップ {#536-image-cropping}

下記のコマンドで画像のクロップをテストします。

```text
rgaImDemo --crop
```

オプションは使用できません。デフォルトでは、地域LT(100,100)、RT(400,100)、LB(100,400)、RB(400,400)をクロップします。

##### 5.3.6.1 コード解析 {#5361-code-analysis}

src 長方形を記述する im_rect の作物の次元を割り当て、そして imcrop() に src および dst を握る rga_buffer_t の構造を渡して下さい。

```text
/*这⾥通过x、y确定裁剪顶点的坐标，width、height确定裁剪区域⼤⼩*/
src_rect.x      = 100;
src_rect.y      = 100;
src_rect.width  = 300;
src_rect.height = 300;

/*将im_rect格式的结构体src_rect与rga_buffer_t格式的结构体src、dst传⼊imcrop()*/
STATUS = imcrop(src, dst, src_rect);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("cropping .... %s\n", imStrError(STATUS));
```

#### 5.3.7 イメージの回転 {#537-image-rotation}

下記のコマンドで画像の回転をテストします。

```text
rgaImDemo --rotate=90
rgaImDemo --rotate=180
rgaImDemo --rotate=270
```

この関数はオプションが必要です。 利用できる選択:

```text
options：
    =90                 图像旋转90° ，输出图像分辨率宽⾼交换
    =180                图像旋转180°，输出图像分辨率不变
    =270                图像旋转270°，输出图像分辨率宽⾼交换
```

##### 5.3.7.1 コード解析 {#5371-code-analysis}

main() 引数 90/180/270 は回転角度を選択します。それを IM_USAGE 列挙値に変換し、src と dst rga_buffer_t 構造体を imrotate() に渡します。

```text
/*将main()传参转化为IM_USAGE枚举值*/
ROTATE = (IM_USAGE)parm_data[MODE_ROTATE];

/*将标识旋转⻆度的IM_USAGE枚举值与rga_buffer_t格式的结构体src、dst⼀同传⼊imrotate()*/
STATUS = imrotate(src, dst, ROTATE);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("rotating .... %s\n", imStrError(STATUS));
```

#### 5.3.8 イメージの映る {#538-image-mirroring}

下記のコマンドでイメージミラーリングをテストします。

```text
rgaImDemo --flip=H
rgaImDemo --flip=V
```

この関数はオプションが必要です。 利用できる選択:

```text
options：
    =H                  图像⽔平镜像翻转
    =V                  图像垂直镜像翻转
```

##### 5.3.8.1 コード解析 {#5381-code-analysis}

main() 引数 H/V は、ミラーの方向を選択します。それを IM_USAGE 列挙値に変換し、src と dst rga_buffer_t 構造体を imflip() に渡します。

```text
/*将main()传参转化为IM_USAGE枚举值*/
FLIP = (IM_USAGE)parm_data[MODE_FLIP];

/*将标识镜像反转⽅向的IM_USAGE枚举值与rga_buffer_t格式的结构体src、dst⼀同传⼊imflip()*/
STATUS = imflip(src, dst, FLIP);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("flipping .... %s\n", imStrError(STATUS));
```

#### 5.3.9色の詰物 {#539-color-filling}

下記のコマンドでカラーフィリングをテストしてください。

```text
rgaImDemo --fill=blue
rgaImDemo --fill=green
rgaImDemo --fill=red
```

オプションが必要です。 デフォルトの満たされた領域は、LT(100,100)、RT(400,100)、LB(100,400)、RB(400,400)です。 利用できる選択:

```text
options：
    =blue               图像颜⾊填充为蓝⾊
    =green              图像颜⾊填充为绿⾊
    =red                图像颜⾊填充为红⾊
```

##### 5.3.9.1 コード解析 {#5391-code-analysis}

main() 引数 (bule/green/red, source スペル) は、塗りつぶしの色を選択します。 dst を記述する im_rect の塗りつぶし寸法を設定し、引数を hexadecimal 色値に変換し、dst rga_buffer_t 構造で imfill() に渡します。

```text
/*将main()传参转化为对应颜⾊的16进制数*/
COLOR = parm_data[MODE_FILL];

/*这⾥通过x、y确定裁剪顶点的坐标，width、height确定填充颜⾊区域⼤⼩*/
dst_rect.x      = 100;
dst_rect.y      = 100;
dst_rect.width  = 300;
dst_rect.height = 300;

/*将im_rect格式的结构体dst_rect、对应颜⾊的16进制数与rga_buffer_t格式的结构体src、dst⼀同传⼊imfill()*/
STATUS = imfill(dst, dst_rect, COLOR);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("filling .... %s\n", imStrError(STATUS));
```

#### 5.3.10 画像翻訳 {#5310-image-translation}

下記のコマンドで画像の翻訳をテストします。

```text
rgaImDemo --translate
```

オプションは使用できません。 デフォルトトップ左頂点は(300,300):300ピクセル右と300ピクセル下に変換されます。

##### 5.3.10.1 コード解析 {#53101-code-analysis}

src の矩形を記述し、src と dst rga_buffer_t 構造物を渡る im_rect の翻訳オフセットを imtranslate() に置きます。

```text
/*这⾥通过x、y确定平移后图像的顶点的坐标*/
src_rect.x = 300;
src_rect.y = 300;

/*将im_rect格式的结构体src_rect与rga_buffer_t格式的结构体src、dst⼀同传⼊imtranslate()*/
STATUS = imtranslate(src, dst, src_rect.x, src_rect.y);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("translating .... %s\n", imStrError(STATUS));
```

#### 5.3.11 画像コピー {#5311-image-copying}

下のコマンドで画像のコピーをテストします。

```text
rgaImDemo --copy
```

オプションは使用できません。デフォルトでは1280x720 RGBA8888イメージをコピーします。

##### 5.3.11.1 コード解析 {#53111-code-analysis}

src と dst イメージデータを imcopy() に保持する rga_buffer_t 構造を継承します。

```text
/*rga_buffer_t格式的结构体src、dst传⼊imcopy()*/
STATUS = imcopy(src, dst);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("copying .... %s\n", imStrError(STATUS));
```

#### 5.3.12 イメージの構成 {#5312-image-composition}

下記のコマンドで画像の構成をテストします。

```text
rgaImDemo --blend
```

オプションは使用できません。 デフォルトコンポジションモードがIM_ALPHA_BLEND_DSTであるソースの状態です。

##### 5.3.12.1 コード解析 {#53121-code-analysis}

src と dst イメージデータを imblend() に保持する rga_buffer_t 構造体を渡します。

```text
/*rga_buffer_t格式的结构体src、dst传⼊imblend()*/
STATUS = imblend(src, dst);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("blending .... %s\n", imStrError(STATUS));
```

#### 5.3.13 画像フォーマット変換 {#5313-image-format-conversion}

下記のコマンドで画像形式変換をテストします。

```text
rgaImDemo --cvtcolor
```

オプションは使用できません。デフォルトでは、RGBA8888からNV12に1280x720画像を変換します。

##### 5.3.13.1 法規分析 {#53131-code-analysis}

rga_buffer_tのフォーマットメンバーで必要な形式を設定し、srcとdstイメージ構造をimcvtcolor()に渡します。

```text
/*将转换前后的格式赋值给对应的rga_buffer_t结构体的成员变量format*/
src.format = HAL_PIXEL_FORMAT_RGBA_8888;
dst.format = HAL_PIXEL_FORMAT_YCrCb_NV12;

/*将需要转换的格式与rga_buffer_t格式的结构体src、dst⼀同传⼊imcvtcolor()*/
STATUS = imcvtcolor(src, dst, src.format, dst.format);
/*根据返回的IM_STATUS枚举值打印运⾏状态*/
printf("cvtcolor .... %s\n", imStrError(STATUS));
```

## ソース比較: 英語の原物もV2.2.7をラベル付け {#source-comparison-english-original-also-labeled-v227}

次の英語ソースの定義は中国語のソースと異なるため、以前のコードと混合するためのものではありません。実際のSDKヘッダー、リブガ、ドライバのバージョンから検証します。英語のソースは、中国語の§4.2.9–4.2.13で5つのOSD構造を省略し、im_opt_tフィールドを拡張します。これらは上記に含まれています。

§3.20.1 不満: 英語は buf、デフォルト色 0x00000000 および release_fence_fd を使用しません。中国語は dst を使用しており、色を要求し、 release_fence_fd を加えます。

```text
IM_STATUS imfill(rga_buffer_t buf,
                 im_rect rect,
                 int color = 0x00000000,
                 int sync = 1);
```

§4.2.3 im_opt_t: より短い英語構造のオムツ中国語フィールドバージョン、mosaic_mode、osd_config、intr_config、および予約。

```text
typedef struct im_opt {
    int color;                          /* color, used by color fill */
    im_colorkey_range colorkey_range;   /* range value of color key */
    im_nn_t nn;
    int rop_code;

    int priority;
    int core;
} im_opt_t;
```

§4.2.6 im_handle_param_t:英語はrga_memory_parmおよびwidth_stride/height_strideを使用します。中国語はim_handle_paramおよび幅/高さを使用します。英語パラメータの説明は同様にwidth_stride/height_strideを使用します。ABIの等価を仮定しません。

```text
typedef struct rga_memory_parm im_handle_param_t;

struct rga_memory_parm {
    uint32_t width_stride;
    uint32_t height_stride;
    uint32_t format;
};
```

§3.8.1 コピー: 英語の原物は、同期 = 1. 元の後に追加のクローズ括弧を持っています。 元の部分は問題として保持されます。 以前のテキストは、中国署名を使用します。

```text
IM_STATUS imcopy(const rga_buffer_t src,
                 rga_buffer_t dst,
                 int sync = 1),
                 int *release_fence_fd = NULL);
```

§3.15.1 英訳:英語srcA/dstは中国語fg_image/bg_imageに対応しており、パラメータ名は異なります。

```text
IM_STATUS imblend(const rga_buffer_t srcA,
                  rga_buffer_t dst,
                  int mode = IM_ALPHA_BLEND_SRC_OVER,
                  int sync = 1,
                  int *release_fence_fd = NULL);
```

§3.15.1 imcomposite:英語srcA/srcB/dstは中国fg_image/bg_image/output_imageに相当します。

```text
IM_STATUS imcomposite(const rga_buffer_t srcA,
                      const rga_buffer_t srcB,
                      rga_buffer_t dst,
                      int mode = IM_ALPHA_BLEND_SRC_OVER,
                      int sync = 1,
                      int *release_fence_fd = NULL);
```

{% endraw %}
