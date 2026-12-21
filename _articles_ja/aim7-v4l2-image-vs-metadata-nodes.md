---
title: ArmSoM AIM7 の複数カメラで画像を取得できる /dev/video の見分け方
description: RK3588 の取り込みと画像処理の経路では、センサーが一つでも複数の V4L2 ノードが現れます。各ノードのデータを調べてからレンズと対応付けます。
excerpt: RK3588 の取り込みと画像処理の経路では、センサーが一つでも複数の V4L2 ノードが現れます。各ノードのデータを調べてからレンズと対応付けます。
translation_key: aim7-v4l2-image-vs-metadata-nodes
slug: aim7-v4l2-image-vs-metadata-nodes
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- AIM7
- RK3588
- V4L2
image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image_alt: 画像と統計を出すノードの例です。番号は環境で変わります。
---

## 有効な経路をたどる

AIM7 に `v4l-utils` を用意し、機器別に一覧を出します。`/dev/media0` は対象カメラのメディアデバイスに置き換えます。センサーから受信部、ISP を経て出力まで有効なリンクをたどります。複数のデバイスにまたがる場合は両方のグラフを確認します。

## ノード固有の機能を読む

`VIDIOC_QUERYCAP` の Capabilities に Device Capabilities フラグがあれば Device Caps を参照します。Video Capture と Video Capture Multiplanar は画像の候補です。Metadata Capture 専用なら統計などを返します。Video Output にはアプリからデータを送ります。

![画像と統計を出すノードの例です。番号は環境で変わります。](/assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp)

*画像と統計を出すノードの例です。番号は環境で変わります。*

## コネクターと映像を照合する

`video2` を候補に置き換え、NV12 などの画素形式を確認します。対応するビューアーで映像を開き、一つのレンズの前で番号札を動かします。映像が変化したセンサー名、エンティティ名、ノード、形式を記録します。

```bash
v4l2-ctl --list-devices
media-ctl -d /dev/media0 -p
v4l2-ctl -d /dev/video2 -D
v4l2-ctl -d /dev/video2 --list-formats-ext
```

複数のノードが NV12 に対応する場合、解像度とプレビューを比較します。一つの ISP から原寸と縮小画像が出る場合があります。別カメラとして数えると帯域やフレームレートの見積もりが狂います。

**再起動で番号が変わったら？**

エンティティと接続で対応を取り直します。二つの映像に同じ札が映る場合は、同じセンサーの主出力と副出力かを調べます。

## 技術資料と関連記事

- [ArmSoM AIM7 · 製品情報](https://www.armsom.org/aim7) · [ハードウェア資料](https://docs.armsom.org/armsom-aim7)
- [ArmSoMAIM7の4カメラプレビュー:RK3588ビジョンプロトタイプ](/ja/articles/armsom-aim7-four-camera-preview/)
- [V4L2 · VIDIOC_QUERYCAP](https://docs.kernel.org/userspace-api/media/v4l/vidioc-querycap.html)
- [V4L2 · Metadata](https://docs.kernel.org/userspace-api/media/v4l/dev-meta.html)
