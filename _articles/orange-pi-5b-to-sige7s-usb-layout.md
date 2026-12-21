---
title: Will the USB devices from an Orange Pi 5B project work together on Sige7S?
description: Both boards use RK3588S, but the USB connection outside the case is determined by their respective board-level designs.
excerpt: Both boards use RK3588S, but the USB connection outside the case is determined by their respective board-level designs. The scanner, camera and USB disk can each be used independently, and it is not expected that all three will work at the same time. Before replacing the board, you should draw the actual ports and uplink topology.
translation_key: orange-pi-5b-to-sige7s-usb-layout
slug: orange-pi-5b-to-sige7s-usb-layout
lang: en
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7S
tags:
- Orange Pi
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

The scanner, camera and USB disk can each be used independently, and it is not expected that all three will work at the same time. Before replacing the board, you should draw the actual ports and uplink topology.

## Group peripherals by business

First note the power supply, peak bandwidth and delay requirements of each peripheral. Use lsusb -t on the two boards to record which controller or hub the device is connected to and what the negotiation rate is. Shell color and connector shape are not substitutes for enumeration results.

## The moment when manufacturing operations overlap

Keep the camera collecting, write the test file on the USB disk, and read the scanner continuously at the same time. Record camera frame drops, input false negatives, USB resets and file verification. If the individual tests pass, but the concurrent test is abnormal, change the port or use an independently powered peripheral for comparison.

## Delivery port allocation map

Draw a picture of the passing combination and calibrate the physical location, such as "the camera is close to the side close to the network port". After changing the hub or the front extension cable of the chassis, re-verify. You cannot just use the board name to continue the port arrangement of the previous version.

## List the USB topology and then insert the business peripherals

~~~sh
lsusb -t
journalctl -k -b
~~~

## Board documentation and references

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S · hardware and interface manual](https://docs.armsom.org/armsom-sige7s) · [Sige7S · product page](https://www.armsom.org/sige7s)
- [Orange Pi 5B official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Linux Kernel USB Documentation](https://docs.kernel.org/driver-api/usb/index.html)
- [Orange Pi 5 official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Related questions

- [Raspberry Pi 5 reboots with a USB drive: power supply or enclosure?](/articles/pi5-usb-ssd-power-transients/)
- [Orange Pi 5B Wi-Fi drops inside a metal case: testing antenna placement](/articles/orange-pi-5b-wifi-cabinet-antenna/)
