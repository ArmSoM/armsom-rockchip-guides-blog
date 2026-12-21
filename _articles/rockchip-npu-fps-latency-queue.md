---
title: Why a Rockchip NPU can report 30 FPS and still show stale frames
description: Throughput describes how many frames are processed per second, and end-to-end latency describes how old a frame is.
excerpt: Throughput describes how many frames are processed per second, and end-to-end latency describes how old a frame is. The Rockchip visual program, which continuously outputs 30 FPS, is entirely possible to display the scene hundreds of milliseconds ago. Alarms or human-computer interaction items should be counted from the time of collection to the time the results are displayed or the message is sent.
translation_key: rockchip-npu-fps-latency-queue
slug: rockchip-npu-fps-latency-queue
lang: en
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

The Rockchip visual program, which continuously outputs 30 FPS, is entirely possible to display the scene hundreds of milliseconds ago. Alarms or human-computer interaction items should be counted from the time of collection to the time the results are displayed or the message is sent.

## Post a timestamp to the same frame

Record collection, enqueuing, inference start, inference end and output time. Use the same monotonic clock and pass the frame number. When the camera has its own clock, the clock domain needs to be specified, otherwise the timestamps of the two devices cannot be directly subtracted.

## Estimating backlog using queue depth

Taking a uniform input of 30 frames per second as an example, a backlog of 9 frames corresponds to an input time span of approximately 300 milliseconds. If the model execution only takes more than ten milliseconds but the result is still half a beat slower, first check the queue length and frame loss strategy of decoding, display or network transmission.

## Choose according to task definition

Real-time preview can take the latest frame first. Tasks that require frame-by-frame storage should design capacity, disk placement, and backpressure. Only by recording the high-percent delay, number of frames processed, and number of discarded frames can we judge whether "faster picture" sacrifices the integrity required by the business.

## The delay that can be separated from the four timestamps

| time period | Description |
| --- | --- |
| Collect to join the team | Driver delivery and preprocessing |
| Join the team to start inference | Scheduling waiting or backlog |
| Reasoning from start to completion | Model operation |
| Complete to output | Post-processing and display or transmission |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Building a Reproducible Camera Pipeline with V4L2 and GStreamer](https://blog.armsom.org/articles/005-v4l2-gstreamer-camera-pipeline/)

## Related questions

- [Finding starvation in a two-stream RKNN application on RK3588](/articles/rockchip-rk3588-npu-two-stream-fairness/)
- [Keeping slow snapshot uploads from blocking video recording on Rockchip](/articles/rockchip-snapshot-vs-recording-queue/)
