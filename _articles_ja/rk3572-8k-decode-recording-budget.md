---
title: RK3572 は 8K を再生できれば 8K 録画もできるのか
description: ArmSoM Zero5 の企画では入力と出力を分けます。H.265、VP9、AVS2、AV1 のデコードは 7680×4320、30 fps、H.264 と H.265 の動画エンコードは 4096×2304、30 fps と記載されています。
excerpt: ArmSoM Zero5 の企画では入力と出力を分けます。H.265、VP9、AVS2、AV1 のデコードは 7680×4320、30 fps、H.264 と H.265 の動画エンコードは 4096×2304、30 fps と記載されています。
translation_key: rk3572-8k-decode-recording-budget
slug: rk3572-8k-decode-recording-budget
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products: []
tags:
- RK3572
- Zero5
- H.265
image: /assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp
social_image: /assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp
social_image_alt: RK3572 では処理方向と形式によって上限が変わります。
---

## データの経路を描く

再生にはデコーダー、センサーの生画像圧縮にはエンコーダーが必要です。圧縮済み H.265 を無加工で保存する場合、コンテナの変換だけで済むことがあります。その場合は回線と書き込み速度を先に測ります。

## サンプルを確認する

PC の `ffprobe` でコーデック、プロファイル、画素形式、平均フレームレートを読みます。8K H.264 に H.265 の数値を適用できません。H.264 デコードの欄は 3840×2160、60 fps で、単純なストリームには別条件があります。

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate \
  -of default=noprint_wrappers=1 sample.mp4
```

![RK3572 では処理方向と形式によって上限が変わります。](/assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp)

*RK3572 では処理方向と形式によって上限が変わります。*

## 録画容量を見積もる

80 Mbit/s の映像は 1 時間で約 36 GB です。音声、コンテナ、余裕分を加えます。日時の焼き込みや縮小を行うならデコード、処理、再エンコードを個別に測り、同時実行時のコマ落ちと温度も調べます。

時刻を自社プレーヤーにだけ出すなら再生時に重ね、元のストリームを保存できます。どのプレーヤーでも書き出した各フレームに時刻が必要なら、描画と再エンコードを見積もります。監視画面では同じに見える二つの要求です。

**JPEG の 8K は動画録画の根拠になりますか？**

JPEG は別の評価項目です。Zero5 の端子、ドライバー、持続性能は基板とイメージを特定して検証してください。

## 技術資料と関連記事

- RK3572 Multimedia Codec Benchmark V1.0.0 · RK-FB-SF-053 · p. 3–4
- [RK3572：8nm・8 コア・4 TOPS AI — ArmSoM が Zero フォームファクターのボードを計画](/ja/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM · RK3572 Linux](https://www.armsom.org/post/rk3572-linux-support-status)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
