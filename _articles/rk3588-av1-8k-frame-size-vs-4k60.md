---
title: Can RK3588 decode 8K AV1? Reading the frame size and 4K60 entries
description: For a Sige7 or AIM7 player, keep the AV1 dimensions separate from its frame-rate entry. Rockchip’s V1.5.0 table lists 3840×2160 at 60 fps for AV1.
excerpt: For a Sige7 or AIM7 player, keep the AV1 dimensions separate from its frame-rate entry. Rockchip’s V1.5.0 table lists 3840×2160 at 60 fps for AV1.
translation_key: rk3588-av1-8k-frame-size-vs-4k60
slug: rk3588-av1-8k-frame-size-vs-4k60
lang: en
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
social_image_alt: AV1 dimensions and the frame rates for AV1 and HEVC describe different limits.
---

## Specify the codec and direction

The AV1 size range extends to 7680×4320. The H.265 decoder has a separate 7680×4320 at 60 fps entry. The H.265 encoder lists 30 fps at that size. An 8K frame has four times as many pixels as 4K, but dividing by four cannot predict AV1 throughput.

## Inspect the file first

Use `ffprobe` to identify the first video stream, profile, dimensions, pixel format and average frame rate. A value of 60/1 for `avg_frame_rate` describes the file. Count decoded frames separately. Treat unavailable bitrate as unknown.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate,bit_rate \
  -of default=noprint_wrappers=1 sample.mkv
```

![AV1 dimensions and the frame rates for AV1 and HEVC describe different limits.](/assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp)

*AV1 dimensions and the frame rates for AV1 and HEVC describe different limits.*

## Run the clip twice

Confirm hardware decoding in player logs. Count output frames for 60 seconds after warm-up using a local clip. Repeat with scaling, composition and display enabled. Log dropped frames and display mode. If only presentation falls behind, check copies, rendering time and refresh rate.

At constant 60 fps, one minute of real-time playback calls for about 3,600 frames. If 3,600 are decoded and 3,420 distinct frames presented, the gap is 5%. This example assumes matching windows and no intentional frame skipping.

**Would remuxing to MP4 fix this?**

Remuxing preserves the codec. Rule out demux and timestamp issues first. For an 8K60 requirement, qualify the complete pipeline with the intended codec and footage.

## References and further reading

- Rockchip · RK3588 Multimedia Codec Benchmark V1.5.0 · RK-FB-SF-015 · pp. 8–9, 11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Hardware documentation](https://docs.armsom.org/armsom-aim7)
- [Hardware Video Encode and Decode Pipelines for Rockchip Linux](/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
