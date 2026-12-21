---
title: 'One 4K video plays on Orange Pi and another stutters: compare the bitstreams'
description: '"4K" describes the pixel size and does not determine encoding type, bit depth, chroma format, frame rate, or peak bit rate.'
excerpt: '"4K" describes the pixel size and does not determine encoding type, bit depth, chroma format, frame rate, or peak bit rate. Two videos of the same size may put completely different pressures on hardware and players. To build an Orange Pi or ArmSoM playback terminal, first create a stream data card for the failed file.'
translation_key: orange-pi-4k-codec-profile-limit
slug: orange-pi-4k-codec-profile-limit
lang: en
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Two videos of the same size may put completely different pressures on hardware and players. To build an Orange Pi or ArmSoM playback terminal, first create a stream data card for the failed file.

## Read media information

Use ffprobe to view fields such as codec_name, profile, pix_fmt, frame rate, size, etc., and record containers and audio tracks. Select a playable file to compare side by side. If one is 8-bit 4:2:0 and the other is a higher bit depth or different chroma format, you should check the exact decoding capabilities and software paths.

## Distinguish between decomposition and display immobility

Use the diagnostic information of the target player to confirm whether the hard solution is actually selected, and then check the decoded frames, dropped frames and display output refresh rate respectively. When the LAN playback is stuck, use the same file to retest locally to reduce the interference of network jitter.

## Make film library test collection

Collect short samples of different encodings, frame rates, bit depths and audio tracks from actual sources, and record startup time and continuous playback performance for each combination. Outlining the specific combinations that have been approved is easier to maintain than a general statement of "supports all 4K videos."

## Read the video parameters of the two samples respectively

~~~sh
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,profile,pix_fmt,width,height,avg_frame_rate -of default=noprint_wrappers=1 sample.mp4
~~~

Replace sample.mp4 with your own test file.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [ffprobe document of FFmpeg](https://ffmpeg.org/ffprobe.html)
- [Rockchip MPP and codec examples](https://github.com/rockchip-linux/mpp)
- [Orange Pi 5 official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Related questions

- [Sound but no picture on Rockchip Android: tracing MediaCodec output](/articles/rockchip-android-mediacodec-output-surface/)
- [Measuring how GOP length affects the first frame of a Rockchip camera stream](/articles/rockchip-rtsp-first-picture-gop/)
