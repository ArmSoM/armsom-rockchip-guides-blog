---
title: 'No signal on a Radxa USB-C monitor: check video, power and touch separately'
description: A USB-C cable may carry multiple functions at the same time, or it may support only a few of them.
excerpt: A USB-C cable may carry multiple functions at the same time, or it may support only a few of them. When choosing a portable screen for the ROCK series or ArmSoM, you must confirm whether the port on the board can output video, whether the screen can accept the corresponding mode, and how both sides are powered. You cannot draw conclusions based solely on the appearance of the joint.
translation_key: radxa-usbc-monitor-no-signal
slug: radxa-usbc-monitor-no-signal
lang: en
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

When choosing a portable screen for the ROCK series or ArmSoM, you must confirm whether the port on the board can output video, whether the screen can accept the corresponding mode, and how both sides are powered. You cannot draw conclusions based solely on the appearance of the joint.

## First make a direction table

Fill in the video source and receiving end, power supply end and power receiving end, USB host and peripherals item by item. If the screen supports HDMI as a backup input, you can verify the display function separately before trying USB-C video. Screens with touch also require an available data return path.

## Do control experiments with known cables

Check that the cable explicitly supports features and target resolutions. The backlight on the screen only means there is power. The presence of a USB touch event does not prove that the video channel has been established. Record whether the board terminal recognizes the display connector, obtains the mode list, and successfully displays the test pattern.

## Deliver the complete package

Put the used board port, screen model, cable, external power supply and verification timing in the product configuration table. Test again after increasing the load of the USB hub on the monitor to avoid changing the power supply conditions of the entire machine by purchasing a replacement accessory.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Radxa ROCK 5B series hardware interface](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Linux kernel USB Type-C interface](https://docs.kernel.org/driver-api/usb/typec.html)

## Related questions

- [Raspberry Pi touch terminals: DSI or HDMI with USB touch?](/articles/pi-dsi-hdmi-field-panel-choice/)
- [Blurry text on Orange Pi signage after a TV swap: check EDID and display mode](/articles/orange-pi-signage-edid-fallback/)
