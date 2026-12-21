---
title: RK3576 plays H.264 but cannot re-encode it with MBAFF
description: For archive work on Sige5 or CM5, ask whether delivery requires the original coded stream or just correct pictures. The answer determines the processing path.
excerpt: For archive work on Sige5 or CM5, ask whether delivery requires the original coded stream or just correct pictures. The answer determines the processing path.
translation_key: rk3576-h264-mbaff-transcoding
slug: rk3576-h264-mbaff-transcoding
lang: en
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
social_image_alt: Decoding, retaining the original stream and encoding again have different requirements.
---

## Read decoder and encoder capabilities separately

The RK3576 benchmark lists MBAFF for H.264 decoding and explicitly excludes it for encoding. MBAFF lets macroblock pairs use frame or field coding. Successful playback only establishes input support.

## Inspect sequence headers

The commands inspect the first video stream. `ffprobe` reports clues such as field order. In FFmpeg builds with `trace_headers`, the second command exposes two H.264 SPS flags. When `frame_mbs_only_flag` is 1, the second flag is absent. Values 0 and 1 respectively permit MBAFF. Check picture-level information to determine actual use.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,field_order,avg_frame_rate,pix_fmt \
  -of default=noprint_wrappers=1 sample.mp4

ffmpeg -hide_banner -loglevel info -i sample.mp4 -map 0:v:0 \
  -c:v copy -bsf:v trace_headers -frames:v 60 -f null - 2>&1 |
  grep -E 'frame_mbs_only_flag|mb_adaptive_frame_field_flag'
```

![Decoding, retaining the original stream and encoding again have different requirements.](/assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp)

*Decoding, retaining the original stream and encoding again have different requirements.*

## Match the delivery requirement

For a container change, try video stream copy if the destination accepts the stream. For scaling or overlays, consider deinterlacing to a progressive output as specified. Compare a horizontal pan for combing, motion cadence, frame rate and audio sync.

The command samples headers near the beginning of the stream. If the filter produces no lines, remove the final grep and verify filter availability and H.264 input.

**What if a new MBAFF encode is mandatory?**

Use an encoder that explicitly supports it and verify the output headers. Resolve this constraint before specifying a hardware-only pipeline.

## References and further reading

- Rockchip · RK3576 Multimedia Codec Benchmark V1.2.0 · RK-FB-SF-016 · pp. 7, 9
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardware documentation](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardware documentation](https://docs.armsom.org/armsom-sige5)
- [Hardware Video Encode and Decode Pipelines for Rockchip Linux](/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
- [FFmpeg · trace_headers](https://ffmpeg.org/ffmpeg-bitstream-filters.html#trace_005fheaders)
