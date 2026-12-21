---
title: 'Moving an Orange Pi Zero 3 vision application to RKNN: what can you reuse?'
description: Orange Pi Zero 3 uses Allwinner H618.
excerpt: Orange Pi Zero 3 uses Allwinner H618. Already running camera reading, message reporting and web page display can be used as migration assets, and the RKNN link for Rockchip NPU must be placed on hardware that supports the tool chain. Let’s first look at which step of the existing procedure is the most time-consuming.
translation_key: orange-pi-zero3-h618-rknn-decision
slug: orange-pi-zero3-h618-rknn-decision
lang: en
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Already running camera reading, message reporting and web page display can be used as migration assets, and the RKNN link for Rockchip NPU must be placed on hardware that supports the tool chain. Let’s first look at which step of the existing procedure is the most time-consuming.

## Make reasoning into an independent function

Save an input image, model expected size, category table, and the meaning of the output fields. Use the same interface to first call the original CPU implementation, and then connect to the converted model on Sige5. The business layer only reads the results and can independently verify the notification or recording logic.

## Let two implementations see the same input

Take frames from the recording file and fix the color, cropping and scaling methods. First compare the target location, category ranking and confidence changes, and then introduce the real-time camera. If the difference in results only occurs with real-time input, the focus should shift to camera and preprocessing timing.

## Evaluate the power consumption and delay of the whole machine

Select the actual running time, frame rate and power supply conditions, and measure the average power consumption and response delay under the same task. Lightly scheduled snapshots may be sufficient, but continuous multi-channel inference may be more worth changing the hardware. Judgment should return to on-site task frequency.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Orange Pi Zero 3 official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepizero3.conf)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## Related questions

- [When does a Raspberry Pi Zero 2 W camera project need an NPU?](/articles/pi-zero-camera-event-budget/)
- [Moving an RKNN model from RK3588 to RK3576: what to reconvert and verify](/articles/rockchip-npu-model-cross-target/)
