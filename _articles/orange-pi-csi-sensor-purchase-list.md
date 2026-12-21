---
title: Specifying one CSI camera module for Orange Pi and ArmSoM
description: A supplier saying "MIPI is supported" is not enough to open a purchase order.
excerpt: A supplier saying "MIPI is supported" is not enough to open a purchase order. Camera module availability spans sensors, lenses, cables, board interfaces and drivers. If you want a module to cover Orange Pi and ArmSoM, you must list independent combinations for each platform and set observable results for shipping samples.
translation_key: orange-pi-csi-sensor-purchase-list
slug: orange-pi-csi-sensor-purchase-list
lang: en
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Camera module availability spans sensors, lenses, cables, board interfaces and drivers. If you want a module to cover Orange Pi and ArmSoM, you must list independent combinations for each platform and set observable results for shipping samples.

## Let the supplier provide a verifiable material number

Ask for sensor and module material numbers, connector pin diagrams, same or different sides of the cables, required clock and channel configurations. If imaging requires autofocus or infrared switching, confirm the corresponding actuator and driver. Two modules with the same sensor may use different power supplies and lenses.

## Split "can be used" into specific actions

It is required to identify the device on the selected system version, stably output the specified resolution and frame rate, and retain an indoor and a low-light original image. For the document scanning use case, focus on edge sharpness. For moving targets, pay attention to exposure time and smear.

## Lock combination after prototype passes

Save the sample label, driver version, lens focal length and cable model. Use the same calibration chart for random inspection before batch delivery. If the supplier changes the lens or board-end connector, the corresponding items should be rechecked.

## What fields should be included in the sample order?

| Project | Content to be filled in |
| --- | --- |
| Optics | Module and lens material numbers and field of view requirements |
| Electrical | Pin diagram and contact direction at both ends |
| Software | Board number, image and driver |
| Acceptance | Resolution, exposure environment and example images |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Orange Pi 5 official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Building a Reproducible Camera Pipeline with V4L2 and GStreamer](https://blog.armsom.org/articles/005-v4l2-gstreamer-camera-pipeline/)

## Related questions

- [Tracing a Raspberry Pi camera through the Sige7 media pipeline](/articles/pi-camera-to-rk-media-graph/)
- [Which way do Radxa DSI cable contacts face? Checking an FPC at both ends](/articles/radxa-display-fpc-cable-orientation/)
