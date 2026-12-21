---
title: BT.656 の動きが周期的に戻るとき、V4L2 でフィールド順を確かめる
description: 走査線の位置、撮影時刻、バッファー内の格納順を区別する。
excerpt: 走査線の位置、撮影時刻、バッファー内の格納順を区別する。
translation_key: bt656-interlaced-field-order-capture
slug: bt656-interlaced-field-order-capture
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- BT.656
- V4L2
- interlaced
image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp
social_image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture-share.webp
social_image_alt: 正しい時間順とペアごとに逆転した場合の目印の水平位置
---

静止したチャートはどちらのフィールド順でも自然に見えることがあります。一定速度で動く目印を使うと、時間の順番が逆になっている箇所が見つかります。

## バッファーの中身を調べる

キャプチャー形式と field 値を読みます。ALTERNATE は 1 バッファーに 1 フィールドなので、取り出す度にフィールド属性を記録します。INTERLACED は通常、両フィールドの走査線を交互に格納します。TB、BT 付きの型には時間順が明示されます。

```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --get-fmt-video
```

![正しい時間順とペアごとに逆転した場合の目印の水平位置](/assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp)

## 移動方向で時間順を検証する

入力方式とカメラを固定し、目印を一定速度で右へ動かします。連番と時刻を保存し、形式に従って分離した各フィールドで水平位置を記録します。前進と後退を繰り返すなら二つの並べ方を比べます。

6 フィールドの位置が 0、1、2、3、4、5 の場合、各ペアを逆にすると 1、0、3、2、5、4 になります。図の B はこの変化を示します。数値は説明用の相対座標です。

## 他の要因を切り分ける

上・下フィールドは走査線上の位置を示します。どちらが先かは方式と型で判断します。くし状の縞は二つの時刻を合成しただけでも現れます。設定変更の前に欠落、重複、再生側のインターレース解除も確認します。

## 技術資料と関連記事

- [Linux V4L2 · Field Order](https://docs.kernel.org/userspace-api/media/v4l/field-order.html)
- [Rockchip BT.656 / BT.1120 TX: タイミング、ピン マッピング、および Linux ディスプレイ構成](/ja/articles/039-rockchip-bt656-bt1120/)
