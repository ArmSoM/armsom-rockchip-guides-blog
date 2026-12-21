---
title: 'Rockchip stuck at the boot logo: locating the failing stage from the serial log'
description: The same static boot image may cover multiple boot stages.
excerpt: The same static boot image may cover multiple boot stages. When the Rockchip board stops at the logo screen after changing the image, first save the complete serial port record from power on and mark the last identifiable information. This is more effective than changing the bootloader when you see a static photo.
translation_key: rockchip-bootchain-stage-evidence
slug: rockchip-bootchain-stage-evidence
lang: en
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- CM5
tags:
- Rockchip
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

When the Rockchip board stops at the logo screen after changing the image, first save the complete serial port record from power on and mark the last identifiable information. This is more effective than changing the bootloader when you see a static photo.

## Identify three junctions

The earliest loading and memory initialization, U-Boot reading startup configuration, and kernel mounting root file system each require different evidence. If you can already see the kernel detection storage, check the root partition identification and driver first. Even if there is no output at all, you should first confirm the level, baud rate and wiring.

## Only change one starting condition

Keep the original available media, and then use the same power supply and serial port line to test the complete image released by the manufacturer for the accurate board type. Record the board revision number, boot media and image verification value. Even if the file names of loading components on different platforms are similar, they must be accessed according to the release combination.

## What to attach to the question sheet

Attached is the complete cold start log, the final successful milestone, the failed configuration and the control configuration. If only the last line is intercepted, clock, storage, or device tree alarms that occurred earlier may be missed, making it difficult for maintainers to reproduce them.

## Board documentation and references

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · hardware and interface manual](https://docs.armsom.org/armsom-cm5) · [CM5 · product page](https://www.armsom.org/cm5)
- [Rockchip boot firmware and tools](https://github.com/rockchip-linux/rkbin)
- [ArmSoM × Armbian: from image selection to your first Linux project](https://blog.armsom.org/articles/armsom-armbian-getting-started/)

## Related questions

- [Orange Pi cannot find rootfs after an SD card change: reading the boot log](/articles/orange-pi-sd-boot-rootfs-panic/)
- [Booting Radxa ROCK 5B from NVMe: what the SPI bootloader does](/articles/radxa-rock5b-spi-nvme-boot-chain/)
