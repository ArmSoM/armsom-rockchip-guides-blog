---
title: Connecting a video source to the Orange Pi 5 Plus HDMI input
description: Connect the notebook to the HDMI output of the development board, and both ends are sending, so naturally the captured image will not be generated.
excerpt: Connect the notebook to the HDMI output of the development board, and both ends are sending, so naturally the captured image will not be generated. When using Orange Pi 5 Plus for conference capture, the first step is to identify the HDMI input from the board diagram. When switching to another Rockchip board, you must also check to see if that model actually leads to the receiver.
translation_key: orange-pi-5-plus-hdmi-rx-capture
slug: orange-pi-5-plus-hdmi-rx-capture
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

When using Orange Pi 5 Plus for conference capture, the first step is to identify the HDMI input from the board diagram. When switching to another Rockchip board, you must also check to see if that model actually leads to the receiver.

## Starting from a controllable signal source

Choose your own test source that can output a fixed timing sequence, and first use an ordinary monitor to confirm the cables and signals. Then connect the RX port of the development board and check whether the target image enumerates the acquisition device and the input timing reported by the driver. The collection node number may change with the system.

## From receiving end lock to application frame out

First verify the receiving end lock input, and then select the acquisition format supported by the driver to save a small number of frames. When your source outputs 4K and your application requires 1080p, you need to understand where scaling occurs. For content-protected commercial signals, use compliant authorized playback equipment and use your own test charts for engineering testing.

## What should be recorded at the scene

Keep the source device, output mode, line length, driver detection results and application acquisition format. If a black screen appears after replacing a laptop in the conference room, you can distinguish between source switching mode, receiver loss of lock, and application configuration changes.

## HDMI acquisition first confirms three states

| stage | Evidence | Next step |
| --- | --- | --- |
| Signal source output | Reference display test chart | The receiving end selects the right RX port |
| Receiver lock | Driver identification input timing | Select a supported collection format |
| Application acquisition frame | The test chart can be saved | Add scaling or encoding |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Orange Pi 5 Plus official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Rockchip HDMI IN with CameraHAL3: RK628D Bridging, Configuration and Debugging](https://blog.armsom.org/articles/069-rockchip-hdmi-in-camerahal3/)
- [Board-level device tree for Orange Pi 5 Plus](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## Related questions

- [NanoPC-T6 or ArmSoM Sige7 for conferencing: verifying audio and video paths](/articles/friendlyelec-nanopc-t6-meeting-terminal/)
- [Sound but no picture on Rockchip Android: tracing MediaCodec output](/articles/rockchip-android-mediacodec-output-surface/)
