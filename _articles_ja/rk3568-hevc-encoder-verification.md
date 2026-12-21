---
title: "RK3568 の H.265 エンコード上限は？ 600 フレームで 1080p60 を検証する"
description: "Rockchip の HEVC エンコード仕様は 1080p60 です。ハードウェアエンコーダーに既知のフレーム数を入力し、出力ファイルから実数を確認します。"
excerpt: "Rockchip の HEVC エンコード仕様は 1080p60 です。ハードウェアエンコーダーに既知のフレーム数を入力し、出力ファイルから実数を確認します。"
translation_key: "rk3568-hevc-encoder-verification"
slug: "rk3568-hevc-encoder-verification"
lang: "ja"
date: "2026-12-08"
author: "ArmSoM"
category: "media"
products: ["Sige3"]
tags: ["RK3568", "H.265", "GStreamer", "MPP"]
image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image_alt: "映像処理ブロックを含む Rockchip RK3568 の構成図"
---

**RK3568 の H.265 ハードウェアエンコードは、Rockchip の仕様で 1920 × 1080、毎秒 60 フレームです。** 同じ製品ページの 4K60 はデコード側の値です。録画製品では入力、エンコーダー、ストレージが一緒にそのレートを維持できるかを確認します。以下は手元の環境で仕様に照らして測定する手順です。 [Rockchip RK3568 製品仕様](https://www.rock-chips.com/a/en/products/RK35_Series/2021/0113/1276.html)

![映像処理ブロックを含む Rockchip RK3568 の構成図](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

## 入力数を固定し、出力フレームを数える

Rockchip の GStreamer MPP プラグインが入った Linux で `gst-inspect-1.0 mpph265enc` を実行し、プラグインの版と入力可能な形式を記録します。要素が見つからない場合はイメージのハードウェアエンコーダー対応を確認します。ソフトウェアエンコーダーに切り替えると測定対象が変わります。 [Rockchip MPP](https://github.com/rockchip-linux/mpp)

空き容量があり書き込み可能なディレクトリを使い、出力名は毎回変えます。ライブソースが NV12 の 600 フレームを公称 60 fps で供給するので、入力時間は約 10 秒です。

```bash
time gst-launch-1.0 -e videotestsrc is-live=true num-buffers=600 \
  ! 'video/x-raw,format=NV12,width=1920,height=1080,framerate=60/1' \
  ! mpph265enc ! h265parse ! mp4mux ! filesink location=test-1080p60.mp4
ffprobe -v error -select_streams v:0 -count_frames \
  -show_entries stream=codec_name,width,height,avg_frame_rate,nb_read_frames,duration \
  -of default=noprint_wrappers=1 test-1080p60.mp4
```

`hevc`、1920×1080、実測 600 フレームを確認します。ストリームの長さと実行時間も比較します。60 fps と記録されたファイルを作るのに 10 秒を大幅に超えるなら、遅延箇所を調べます。テスト映像の生成にも CPU を使うため、使用率と GStreamer の警告を残してください。

## 製品のカメラと記録媒体で再測定する

テストソースを動作確認済みのカメラ入力に替え、実際に選択された形式とフレームレートを記録します。製品で使う媒体へ書き込み、温度が安定するまで動作させます。入出力フレーム数、経過時間、書き込みエラーを比較します。プレビューや推論は最後に加え、変更ごとに同じ測定を繰り返すとフレーム落ちの発生箇所を絞れます。 [Sige3 ハードウェアガイド](https://docs.armsom.org/armsom-sige3) · [RK3568 データシート解説](/ja/articles/rk3568-datasheet-v12/)
