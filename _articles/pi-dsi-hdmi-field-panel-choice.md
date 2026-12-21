---
title: 'Raspberry Pi touch terminals: DSI or HDMI with USB touch?'
description: A self-service terminal with frequent panel changes and an embedded product with a fixed screen material for many years have different interface requirements.
excerpt: A self-service terminal with frequent panel changes and an embedded product with a fixed screen material for many years have different interface requirements. When designing a Raspberry Pi or ArmSoM CM5 carrier board, in addition to the unit price of the panel, you also need to calculate driver adaptation, touch backhaul, wiring harness space, and on-site replacement time.
translation_key: pi-dsi-hdmi-field-panel-choice
slug: pi-dsi-hdmi-field-panel-choice
lang: en
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

When designing a Raspberry Pi or ArmSoM CM5 carrier board, in addition to the unit price of the panel, you also need to calculate driver adaptation, touch backhaul, wiring harness space, and on-site replacement time.

## First ask how to replace the screen if it is broken

HDMI display plus USB touch usually separates image and touch into two clear links. When replacing, the timing, power supply and touch protocol of the screen must still be confirmed. DSI can reduce external connector usage, but panel commands, channels and connector pinouts must be checked. Draw both sets of plans into the casing cross-section diagram.

## Simulate a change in installation direction

Select the same test picture with four corner numbers, and check the screen and touch rotation respectively. If the screen is turned vertically and the touch screen is still reported horizontally, tapping the upper right corner with your finger may trigger the other corner. Record rotation is handled by the desktop, application, or input device configuration.

## Make decisions based on total cost

When trial production is carried out in small batches and panels are frequently replaced, debugging hours should be included in the comparison. For projects with fixed batches and compact space, cable bending, backlight life and material preparation must be included in the evaluation. Finally, the combination of screen model and carrier board version that passed the test is retained.

## Board documentation and references

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · hardware and interface manual](https://docs.armsom.org/armsom-cm5) · [CM5 · product page](https://www.armsom.org/cm5)
- [Raspberry Pi computing module and carrier board documentation](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [DRM KMS Multi Display Bring Up on Rockchip RK3588 and RK3576](https://blog.armsom.org/articles/007-drm-kms-multi-display/)
- [Raspberry Pi official CM display interface description](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## Related questions

- [Will a Raspberry Pi CM4 carrier’s DSI panel work with ArmSoM CM5?](/articles/pi-cm4-carrier-dsi-audit/)
- [Keeping two Radxa signage displays in the right roles after reboot](/articles/radxa-dual-display-connector-identity/)
