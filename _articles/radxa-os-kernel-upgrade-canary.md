---
title: Testing camera support before a Radxa OS or ArmSoM kernel rollout
description: Being able to log in to SSH after upgrading does not necessarily mean that the dedicated peripherals can still work.
excerpt: Being able to log in to SSH after upgrading does not necessarily mean that the dedicated peripherals can still work. Terminals with cameras rely on kernel drivers, device trees, firmware, and user space tools. When upgrading ROCK 5B or ArmSoM devices, first run a complete business regression on a prototype of the same hardware.
translation_key: radxa-os-kernel-upgrade-canary
slug: radxa-os-kernel-upgrade-canary
lang: en
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Terminals with cameras rely on kernel drivers, device trees, firmware, and user space tools. When upgrading ROCK 5B or ArmSoM devices, first run a complete business regression on a prototype of the same hardware.

## Leave a baseline before upgrading

Record the kernel version, boot configuration, media topology, camera actual mode and an original image. Retain media or images that can be restored to the original configuration and verify their readability. Device nodes with the same name may have their numbers changed after the upgrade, and the regression script should search for them by device identity.

## Verify changes in order

Check sensor identification, media link, capture single frame, continuous collection and recovery after application restart in sequence. If the first two steps pass but the single frame fails, the negotiation format is saved. If the screenshot passes but the application is empty, check whether the application still uses the old node number.

## Decide whether to expand deployment

Let the pilot equipment experience power-off startup, long-term acquisition and camera reconnection, and then expand to the next batch based on the records. The upgrade list also indicates the recoverable version and business acceptance samples to facilitate repeated execution on boards from different manufacturers.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [rsetup Manual for Radxa OS](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [Building a Reproducible Camera Pipeline with V4L2 and GStreamer](https://blog.armsom.org/articles/005-v4l2-gstreamer-camera-pipeline/)

## Related questions

- [Tracing a Raspberry Pi camera through the Sige7 media pipeline](/articles/pi-camera-to-rk-media-graph/)
- [Restoring a FriendlyWrt gateway onto a cold spare: what the backup must contain](/articles/nanopi-friendlywrt-restore-cold-spare/)
