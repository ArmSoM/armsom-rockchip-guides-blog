---
title: Will a Raspberry Pi 40-pin HAT fit on ArmSoM? Four measurements to take
description: If you already have a relay, audio or small-screen HAT, and want to move it to a new single-board computer, you must first separate the mechanical and electrical issues.
excerpt: If you already have a relay, audio or small-screen HAT, and want to move it to a new single-board computer, you must first separate the mechanical and electrical issues. The 40-pin connector looks similar, which just means it's worth checking. Comparing the Raspberry Pi and target board drawings, actual verification can start with a top view printed to scale.
translation_key: pi-hat-standoff-pin-clearance
slug: pi-hat-standoff-pin-clearance
lang: en
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

The 40-pin connector looks similar, which just means it's worth checking. Comparing the Raspberry Pi and target board drawings, actual verification can start with a top view printed to scale.

## Measure the space after installation

Mark the first pin of the pin header, the fixing hole, the highest USB or network port shell, and the location of the solder joints on the bottom of the expansion board. Measure the clearance after installing the isolation column. If there is a metal shield or radiator between the boards, pay attention to whether the welding ends will be pressed when tightening.

## Use the signal name to check the pin

Item-check 5 V, 3.3 V, Ground, I²C, SPI, and Interrupts. For HATs with independent power supplies, special confirmation must be made of the design when two power supplies are connected at the same time. Then confirm whether the device enabled by the original Raspberry Pi overlay has a driver in the target image.

## Write a conclusion that can be purchased

Record "can be installed directly", "needs to extend the pin header or transfer", "needs to modify the board" and the corresponding reasons. After the machine is qualified, power-on and business testing can be performed, which can save time and time spent on transplanting software for a HAT that cannot be installed originally.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Raspberry Pi Hardware and GPIO Documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Device Tree Overlays for GPIO I2C and SPI on RK3576 and RK3588](https://blog.armsom.org/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Raspberry Pi official GPIO document source file](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## Related questions

- [Which way do Radxa DSI cable contacts face? Checking an FPC at both ends](/articles/radxa-display-fpc-cable-orientation/)
- [Why an Orange Pi heatsink can still collide with the SSD inside a case](/articles/orange-pi-heatsink-case-clearance/)
