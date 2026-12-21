---
title: Choosing a Rockchip system image after Raspberry Pi Imager
description: The card writing program shows success, which only proves that the specified bytes have been written to the medium.
excerpt: The card writing program shows success, which only proves that the specified bytes have been written to the medium. When switching from Raspberry Pi to Sige5, the first thing to confirm is which board the file is for, which boot media is prepared, and what writing method is specified in the release notes. This check can avoid mistaking the failure to start as a damaged SD card.
translation_key: pi-imager-to-rockchip-image-identification
slug: pi-imager-to-rockchip-image-identification
lang: en
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

When switching from Raspberry Pi to Sige5, the first thing to confirm is which board the file is for, which boot media is prepared, and what writing method is specified in the release notes. This check can avoid mistaking the failure to start as a damaged SD card.

## Distinguish two kinds of deliverables

The disk image for the entire card usually has the partition layout described, and the manufacturer's upgrade package may require special tools to parse. The same extension is not enough to distinguish the two. Open the release notes to check the file name, board model, and media. Make a note of the source file check value before decompressing or writing.

## Leave a reference for the first startup

Keep the original Raspberry Pi card, and use empty cards to make a target board system. When powering on for the first time, only connect necessary peripherals and record the first valid message that appears on the serial port or screen. If there is already a kernel log, the next step should be to check the root file system and services instead of rewriting the image from scratch.

## Archive a recovery card

After success, write the image source, check value, boot medium and board version that can be logged in together. Application configurations are selectively migrated from legacy systems. In this way, when the next batch of devices use different storage capacities, they can still be checked from a known bootable baseline.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Raspberry Pi System Installation Guide](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- [ArmSoM × Armbian: from image selection to your first Linux project](https://blog.armsom.org/articles/armsom-armbian-getting-started/)
- [Raspberry Pi official installation document source file](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/getting-started/install.adoc)

## Related questions

- [Rockchip stuck at the boot logo: locating the failing stage from the serial log](/articles/rockchip-bootchain-stage-evidence/)
- [How to prove an Orange Pi eMMC backup can be restored](/articles/orange-pi-emmc-backup-restorability/)
