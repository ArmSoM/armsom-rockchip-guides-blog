---
title: RK3576 で再生できる H.264 を MBAFF で再エンコードできない理由
description: Sige5 や CM5 で映像を保存する際、元のストリームを残す必要があるか、映像が正しく見えればよいかを先に確認します。
excerpt: Sige5 や CM5 で映像を保存する際、元のストリームを残す必要があるか、映像が正しく見えればよいかを先に確認します。
translation_key: rk3576-h264-mbaff-transcoding
slug: rk3576-h264-mbaff-transcoding
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM5
- Sige5
tags:
- RK3576
- H.264
- MBAFF
image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image_alt: デコード、元ストリームの保持、再符号化で必要な機能は異なります。
---

## デコーダーとエンコーダーを別々に見る

RK3576 の資料では H.264 のデコードは MBAFF に対応し、エンコードは対象外です。MBAFF はマクロブロック対ごとにフレーム符号化とフィールド符号化を選べます。再生できた段階で確認できるのは入力側だけです。

## シーケンスのヘッダーを読む

以下は最初の映像ストリームを調べます。`ffprobe` でフィールド順を確認し、`trace_headers` 対応の FFmpeg で SPS のフラグを調べます。`frame_mbs_only_flag` が 1 なら後者は現れません。順に 0 と 1 なら MBAFF が許可されています。実際の使用は各ピクチャーも確認します。

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,field_order,avg_frame_rate,pix_fmt \
  -of default=noprint_wrappers=1 sample.mp4

ffmpeg -hide_banner -loglevel info -i sample.mp4 -map 0:v:0 \
  -c:v copy -bsf:v trace_headers -frames:v 60 -f null - 2>&1 |
  grep -E 'frame_mbs_only_flag|mb_adaptive_frame_field_flag'
```

![デコード、元ストリームの保持、再符号化で必要な機能は異なります。](/assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp)

*デコード、元ストリームの保持、再符号化で必要な機能は異なります。*

## 納品条件から処理を選ぶ

コンテナだけの変更なら、格納できる場合にストリームコピーを試します。拡縮や字幕の合成では、仕様に応じてデインターレースしてプログレッシブ出力にします。横パン映像で櫛状の乱れ、動き、フレームレート、音ずれを比べます。

先頭部分のヘッダーだけを調べる例です。結果が空なら末尾の grep を外し、フィルターの有無と入力が H.264 であることを確認します。

**MBAFF での再符号化が必須なら？**

対応を明記したエンコーダーを選び、出力ヘッダーを確認します。ハードウェア選定前に条件を固めます。

## 技術資料と関連記事

- Rockchip · RK3576 Multimedia Codec Benchmark V1.2.0 · RK-FB-SF-016 · p. 7, 9
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 ハードウェア資料](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 ハードウェア資料](https://docs.armsom.org/armsom-sige5)
- [Rockchip Linux 用のハードウェア ビデオ エンコードおよびデコード パイプライン](/ja/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
- [FFmpeg · trace_headers](https://ffmpeg.org/ffmpeg-bitstream-filters.html#trace_005fheaders)
