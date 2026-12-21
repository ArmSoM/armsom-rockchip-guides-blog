---
title: Can RK3572 record 8K video just because it decodes 8K?
description: For an ArmSoM Zero5 design, separate input and output. Rockchip lists 7680×4320 at 30 fps for H.265, VP9, AVS2 and AV1 decoding. H.264 and H.265 video encoding is listed at 4096×2304 at 30 fps.
excerpt: For an ArmSoM Zero5 design, separate input and output. Rockchip lists 7680×4320 at 30 fps for H.265, VP9, AVS2 and AV1 decoding. H.264 and H.265 video encoding is listed at 4096×2304 at 30 fps.
translation_key: rk3572-8k-decode-recording-budget
slug: rk3572-8k-decode-recording-budget
lang: en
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
social_image_alt: The RK3572 limits depend on the direction and format of the stream.
---

## Draw the path first

Playback needs a decoder. Compressing raw sensor frames needs an encoder. An incoming H.265 stream can sometimes be saved by remuxing without changing pixels. In that case, budget network and storage throughput first.

## Inspect the sample

Use `ffprobe` on the host to read codec, profile, pixel format and average frame rate. An 8K H.264 sample cannot inherit the H.265 figure. The H.264 decoder entry lists 3840×2160 at 60 fps with a separate condition for simple streams.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate \
  -of default=noprint_wrappers=1 sample.mp4
```

![The RK3572 limits depend on the direction and format of the stream.](/assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp)

*The RK3572 limits depend on the direction and format of the stream.*

## Size the recording

An 80 Mbit/s video stream consumes about 36 GB per hour before audio, container overhead and margin. For burned-in timestamps or scaling, measure decoding, processing and encoding separately. Then run them together and monitor dropped frames and temperature.

If a timestamp only needs to appear in your player, overlay it during playback and preserve the original stream. If the text must appear in every exported frame in any player, budget for rendering and encoding. The two specifications look almost identical on a live monitor.

**Does the JPEG entry establish 8K recording?**

JPEG uses a separate benchmark. Validate Zero5 connectors, drivers and sustained throughput against a specific board and image.

## References and further reading

- RK3572 Multimedia Codec Benchmark V1.0.0 · RK-FB-SF-053 · pp. 3–4
- [RK3572: 8nm, eight cores and 4 TOPS AI — ArmSoM plans a Zero-form-factor board](/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM · RK3572 Linux](https://www.armsom.org/post/rk3572-linux-support-status)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
