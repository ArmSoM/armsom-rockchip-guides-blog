---
title: Rockchip の GStreamer で NV12 はどこで RGB に変わるか
description: 1 枚のテスト画像で、各パッドが実際に合意した caps を追跡する。
excerpt: 1 枚のテスト画像で、各パッドが実際に合意した caps を追跡する。
translation_key: gstreamer-rockchip-negotiated-caps
slug: gstreamer-rockchip-negotiated-caps
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- GStreamer
- NV12
- MPP
image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp
social_image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps-share.webp
social_image_alt: 変換器の入力で NV12、出力で RGB が選ばれる様子
---

プラグインの説明には複数の対応形式が並びます。色の異常を調べるときは、実行時に隣接するパッド間で選ばれた形式を確認します。

## テスト画像で比較用のパイプラインを作る

次のコマンドはカメラや Rockchip プラグインを使わずに 1 枚の画像を生成します。先頭のフィルターで NV12、後段で RGB を要求し、videoconvert が変換します。identity にはログで検索しやすい名前を付けます。

```bash
gst-inspect-1.0 videoconvert
gst-launch-1.0 -v videotestsrc num-buffers=1 \
  ! 'video/x-raw,format=NV12' ! identity name=probe \
  ! videoconvert ! 'video/x-raw,format=RGB' ! fakesink
```

![変換器の入力で NV12、出力で RGB が選ばれる様子](/assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp)

## 変換器の前後を読み比べる

詳細出力から probe の src、変換器の sink と src を探します。入力は NV12、出力は RGB です。変換器を外すと二つの要求が両立せず、接続または形式交渉に失敗します。capsfilter の役割は許容形式を絞ることです。

最後に交渉が成功した箇所を特定します。probe が NV12 で次の要素が拒否する場合は、両方の caps を保存してから下流の形式とメモリー要件を調べます。

## 実機の MPP に適用する

導入済みのデコーダー名と各接続点の形式、寸法、フレームレート、メモリー特性を記録します。両側が NV12 でもメモリー要件が合わないことがあります。画素形式の一致だけでゼロコピーとは判断できません。

## 技術資料と関連記事

- [GStreamer · Capsfilter](https://gstreamer.freedesktop.org/documentation/coreelements/capsfilter.html)
- [GStreamer · Pads and capabilities](https://gstreamer.freedesktop.org/documentation/application-development/basics/pads.html)
- [RockchipLinux GStreamerユーザーガイド](/ja/articles/195-rockchip-linux-gstreamer/)
