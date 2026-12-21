---
title: Rockchip カメラで一列切ると色が変わるときの Bayer 配列の調べ方
description: ISP を調整する前に、切り出した RAW の左上に残る四画素から配列を求めます。
excerpt: ISP を調整する前に、切り出した RAW の左上に残る四画素から配列を求めます。
translation_key: rockchip-isp-bayer-phase-crop-origin
slug: rockchip-isp-bayer-phase-crop-origin
lang: ja
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: camera
products: []
tags:
- Rockchip ISP
- Bayer
- RAW
image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image_alt: RGGB の原点から右または下に一画素移すと異なる Bayer 配列になります。
---

## 切り出し位置を特定する

センサー、照明、露光を固定し、横方向の開始位置だけを一画素ずらした二枚の小さな RAW を比較します。対象はデモザイク前の切り出しです。変換済みの RGB や YUV から一列切っても、前段が使ったカラーフィルター配列は変化しません。

## 先頭の二行を書き出す

元の先頭二行が RG と GB なら、一列目を除くと先頭は GR と BG、つまり GRBG になります。一行目だけ除けば GBRG、縦横とも一画素ずらすと BGGR です。幅と高さが同じ画像でも開始位置の偶奇によって解釈が変わります。

![RGGB の原点から右または下に一画素移すと異なる Bayer 配列になります。](/assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp)

*RGGB の原点から右または下に一画素移すと異なる Bayer 配列になります。*

```bash
media-ctl -p
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-fmt pad=0
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-selection pad=0,target=crop
```

## 実機の設定と照合する

センサーの反転設定、media-bus code、実際に受理された切り出し矩形、後段の形式を記録します。ドライバーが偶数に丸めたり、形式を更新したりする場合があります。読み戻した矩形で偶奇を確認し、それでも色が合わなければホワイトバランスと色変換行列を調べます。

同じ RGGB 源で (2,2) から切り出す対照例も作ります。反転や拡縮を伴わない切り出しなら両座標が偶数なので元の配列になります。(1,0) の例と比較できます。

**保存済みの RGGB 画像 1 枚で、切り出し位置の影響を調べるには？**

同じフレームから同じ寸法の領域を四つ切り出し、原点を (0,0)、(1,0)、(0,1)、(1,1) とします。後段の処理はそろえます。x 座標を先に書くと、左上の 2×2 の配列は順に RGGB、GRBG、GBRG、BGGR です。

## 技術資料と関連記事

- [Linux V4L2 · Bayer RAW formats](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb8.html)
- [Linux V4L2 · Sub-device interface](https://docs.kernel.org/userspace-api/media/v4l/dev-subdev.html)
- [Rockchip RKIPC:製品データフロー、アプリケーション開発、完全なAPIおよびiniパラメーター](/ja/articles/173-rockchip-linux-rkipc/)
