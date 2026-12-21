---
title: Finding starvation in a two-stream RKNN application on RK3588
description: When two cameras share a Rockchip NPU, only looking at the total FPS will cover up the situation that one camera cannot be scheduled for a long time.
excerpt: When two cameras share a Rockchip NPU, only looking at the total FPS will cover up the situation that one camera cannot be scheduled for a long time. Baseline with two fixed videos and the same target frame rate before considering concurrency context or core allocation. The value of the core settings depends on the current runtime library and chip support range.
translation_key: rockchip-rk3588-npu-two-stream-fairness
slug: rockchip-rk3588-npu-two-stream-fairness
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

Baseline with two fixed videos and the same target frame rate before considering concurrency context or core allocation. The value of the core settings depends on the current runtime library and chip support range.

## Separate accounting

Save the number of inputs, the number of frames actually entering inference, the number of completions, queue waiting and end-to-end delay for each path. If channel A continuously achieves 25 FPS and channel B only achieves 5 FPS, the total of 30 FPS may still meet the original dashboard target, but it cannot meet the business constraints of 15 FPS for each channel.

## Exclude input deviation

Swap the input sources of the two videos, and let each channel run once. If you always follow the video, you should first look at the resolution, decoding and number of targets. If the slowness always follows the channel number, then look at the task distribution, lock granularity and result aggregation method.

## Let acceptance protect each road

Record the worst performance of one channel when two channels are started at the same time, one channel is disconnected and reconnected, and one channel suddenly encounters a complex picture. After agreeing on the minimum completion rate and upper limit of delay for each channel, the total throughput is used to compare different scheduling solutions.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Related questions

- [Why a Rockchip NPU can report 30 FPS and still show stale frames](/articles/rockchip-npu-fps-latency-queue/)
- [Are two Orange Pi camera frames from the same instant? Measuring synchronization](/articles/orange-pi-two-camera-time-pairing/)
