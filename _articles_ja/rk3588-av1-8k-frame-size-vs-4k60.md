---
title: RK3588 は 8K AV1 に対応する？ 最大画像サイズと 4K60 の読み分け
description: Sige7 や AIM7 でプレーヤーを設計する際は、AV1 の最大寸法とフレームレートを分けて確認します。Rockchip V1.5.0 の AV1 の記載は 3840×2160、60 fps です。
excerpt: Sige7 や AIM7 でプレーヤーを設計する際は、AV1 の最大寸法とフレームレートを分けて確認します。Rockchip V1.5.0 の AV1 の記載は 3840×2160、60 fps です。
translation_key: rk3588-av1-8k-frame-size-vs-4k60
slug: rk3588-av1-8k-frame-size-vs-4k60
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige7
- AIM7
tags:
- RK3588
- AV1
- HEVC
image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image_alt: AV1 の最大寸法と AV1、HEVC のデコード速度は別の項目です。
---

## コーデックと処理方向を指定する

AV1 のサイズ上限は 7680×4320 です。H.265 は同じ 7680×4320 でデコードが 60 fps、エンコードが 30 fps です。8K の画素数は 4K の 4 倍ですが、単純な割り算で AV1 の性能は求められません。

## ファイルを調べる

`ffprobe` で最初の映像のコーデック、プロファイル、寸法、画素形式、平均フレームレートを記録します。`avg_frame_rate` が 60/1 でも、実機の出力は別に計測します。ビットレートが N/A なら不明と記録します。

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate,bit_rate \
  -of default=noprint_wrappers=1 sample.mkv
```

![AV1 の最大寸法と AV1、HEVC のデコード速度は別の項目です。](/assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp)

*AV1 の最大寸法と AV1、HEVC のデコード速度は別の項目です。*

## 同じ動画を 2 回測る

ログでハードウェアデコーダーを確認し、ローカル動画を使ってウォームアップ後の 60 秒間の出力を数えます。次に拡縮、合成、表示を加えて欠落と表示モードを記録します。後者だけで遅れる場合はコピー、描画時間、リフレッシュレートを調べます。

固定 60 fps の実時間再生なら 1 分間で約 3600 フレームです。復号が 3600 枚、異なる表示フレームが 3420 枚なら差は 5% です。同じ計測区間で意図的な間引きがない場合の例です。

**MP4 に詰め替えると改善しますか？**

コーデックは変わりません。分離処理と時刻情報を確認し、8K60 が必要なら想定素材で経路全体を試験します。

## 技術資料と関連記事

- Rockchip · RK3588 Multimedia Codec Benchmark V1.5.0 · RK-FB-SF-015 · p. 8–9, 11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 ハードウェア資料](https://docs.armsom.org/armsom-aim7)
- [Rockchip Linux 用のハードウェア ビデオ エンコードおよびデコード パイプライン](/ja/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
