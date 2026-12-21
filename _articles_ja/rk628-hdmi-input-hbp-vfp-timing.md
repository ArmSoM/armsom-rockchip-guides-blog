---
title: RK628F/H の HDMI 入力で同じ 1080p でも部分的に映像が乱れる理由
description: どちらも 1920×1080 なのに片方だけ左下が乱れる場合、RK628F/H では水平バックポーチ HBP と垂直フロントポーチ VFP を比較します。
excerpt: どちらも 1920×1080 なのに片方だけ左下が乱れる場合、RK628F/H では水平バックポーチ HBP と垂直フロントポーチ VFP を比較します。
translation_key: rk628-hdmi-input-hbp-vfp-timing
slug: rk628-hdmi-input-hbp-vfp-timing
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK628F
- RK628H
- HDMI IN
- EDID
image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image_alt: 有効幅が同じ 1920 画素でも HBP は 148 画素と 560 画素に分かれます。
---

## 受信するチップを確認する

回路図でコネクタから信号を追います。ここでのレジスタ制限は RK628F/H に適用されます。W3 の RK3588 内蔵 HDMI 入力では専用の受信仕様を参照します。正常時と異常時の入力タイミング、ピクセルクロック、EDID を保存します。

## ブランキングを分解する

プログレッシブ映像では水平総画素数から有効幅、フロントポーチ、同期幅を引くと HBP が求まります。下の計算例 B は 560 画素で 9 ビットの上限 511 を超えます。A は 148 でこの条件を満たします。他の条件は別途確認します。

```text
HBP = Htotal − Hactive − HFP − Hsync
A   2200 − 1920 − 88 − 44 = 148
B   2600 − 1920 − 80 − 40 = 560
9 bit → 0 … 511

VFP = Vsync_start − Vactive
```

![有効幅が同じ 1920 画素でも HBP は 148 画素と 560 画素に分かれます。](/assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp)

*有効幅が同じ 1920 画素でも HBP は 148 画素と 560 画素に分かれます。*

## 垂直方向の余裕を見る

VFP は行単位です。資料によれば 1 行以下の一部の信号では、入出力クロックのずれによって部分的な乱れが生じます。機器とケーブルを固定し、動作実績のあるモードに切り替え、再同期後の実測値と映像を比較します。

有効 1080 行のプログレッシブ映像で垂直同期開始が 1081 なら VFP は 1 行です。VFP と HBP を別々に記録し、余裕不足とレジスタ上限超過を区別します。

**EDID を変更しても変化がないのは？**

信号発生器が独自の出力を強制する場合があります。元の設定を保存し、EDID を再読込させて受信タイミングを確認します。

## 技術資料と関連記事

- Rockchip · RK628F/H HDMI-IN V1.1.2 · RK-KF-YF-E06 · p. 21–22, 27
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 ハードウェア資料](https://docs.armsom.org/armsom-w3)
- [RockchipRK628 対オール:完全な表示、HDMIの、可聴周波およびDebuggingガイド](/ja/articles/053-rockchip-rk628-porting/)
- [Linux · V4L2 DV timings](https://docs.kernel.org/userspace-api/media/v4l/vidioc-g-dv-timings.html)
