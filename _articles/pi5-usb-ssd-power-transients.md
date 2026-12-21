---
title: 'Raspberry Pi 5 reboots with a USB drive: power supply or enclosure?'
description: A device that is stable under no load may drop when the mechanical hard disk starts or the SSD starts writing continuously.
excerpt: A device that is stable under no load may drop when the mechanical hard disk starts or the SSD starts writing continuously. The power supply requirements of Raspberry Pi 5 and Sige7 must be checked in the manuals respectively, and the same set of control experiments can be used during debugging. First, distinguish between machine restart, USB bus reset and file system error.
translation_key: pi5-usb-ssd-power-transients
slug: pi5-usb-ssd-power-transients
lang: en
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

The power supply requirements of Raspberry Pi 5 and Sige7 must be checked in the manuals respectively, and the same set of control experiments can be used during debugging. First, distinguish between machine restart, USB bus reset and file system error.

## Put the failure time on the same line

Record the power-on time, hard disk appearance time and first round of writing time, and use journalctl -k -b to find disconnection or re-enumeration. If the system is really restarted, check the previous startup log to confirm whether the log is persisted. Just by the disappearance of desktop icons, it is impossible to determine which layer is interrupted.

## Only change one condition at a time

Keep the original disk and bridge box, first replace the power supply or short wire that meets the requirements of the board, and then use a regular independent power supply hard disk box for cross-testing. Test files are written in a temporary directory with backup. If only a specific hard drive box reappears, check the bridge chip, cable and actual negotiated speed.

## How to pass

Use the original workload to run from cold start to hot stabilization, and continuously observe whether reset and data verification differences occur. Archive the approved power supply, cable length, hard drive enclosure model, and disk model so that the combination can be reproduced in the next purchase.

## Distinguish three kinds of evidence first when dropping the disk

| Phenomenon | Check first | Control experiment |
| --- | --- | --- |
| Machine startup time reset | Power supply and restart log | Keep the bridge box and only replace the power supply and wires |
| USB device only re-enumeration | Bus and hard disk box | Change port or power supply mode |
| The device is always online but fails to read and write | Media and file system | Check data and disk health after backup |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Raspberry Pi 5 Product Specifications](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Raspberry Pi Hardware and GPIO Documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Raspberry Pi official power supply document source file](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/power-supplies.adoc)

## Related questions

- [Why a high-wattage USB-C charger can still underpower an Orange Pi](/articles/orange-pi-type-c-power-budget/)
- [Why a NanoPi NAS can fill its system disk when a USB drive is missing](/articles/nanopi-usb-nas-missing-mount/)
