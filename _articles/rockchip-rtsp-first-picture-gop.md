---
title: Measuring how GOP length affects the first frame of a Rockchip camera stream
description: Successful network connection, receiving compressed data, decoding the first frame and displaying the picture are four points in time.
excerpt: Successful network connection, receiving compressed data, decoding the first frame and displaying the picture are four points in time. If the preview is accessed midway through the video stream, the decoder may need to wait for the image and related parameters to start decoding independently. First measure the interval between each stage, and then decide to adjust the encoder or player.
translation_key: rockchip-rtsp-first-picture-gop
slug: rockchip-rtsp-first-picture-gop
lang: en
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

If the preview is accessed midway through the video stream, the decoder may need to wait for the image and related parameters to start decoding independently. First measure the interval between each stage, and then decide to adjust the encoder or player.

## Design a midway access experiment

Keep the code rate and frame rate the same as the client, repeatedly enter the same code stream from different times, and record the time distribution from receiving the first packet to displaying the first frame. Compare random access points and parameter set locations in the code stream. If the startup duration changes periodically with the access moment, the GOP deserves priority inspection.

## Calculate an expected magnitude

For example, if the frame rate is 25, a suitable independent access point is set every 50 frames, with an interval of about two seconds. It is not a guarantee of actual first-screen time, and player caching, network retransmissions, and parameter set availability can alter results. Shortening the interval may also increase bit rate overhead.

## Retain image quality conditions before drawing conclusions

Fixed the same motion scene, and compared the first screen delay, actual bit rate and compression artifacts after changing the interval. When delivering live previews versus long-term archives, different encoding strategies can be used for the two uses.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Rockchip MPP and codec examples](https://github.com/rockchip-linux/mpp)
- [ffprobe document of FFmpeg](https://ffmpeg.org/ffprobe.html)

## Related questions

- [Why a Rockchip NPU can report 30 FPS and still show stale frames](/articles/rockchip-npu-fps-latency-queue/)
- [One 4K video plays on Orange Pi and another stutters: compare the bitstreams](/articles/orange-pi-4k-codec-profile-limit/)
