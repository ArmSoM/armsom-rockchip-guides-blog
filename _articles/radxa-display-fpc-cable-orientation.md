---
title: Which way do Radxa DSI cable contacts face? Checking an FPC at both ends
description: FPC cables also marked DSI may differ in pitch, number of pins, contact surface and power supply arrangement.
excerpt: FPC cables also marked DSI may differ in pitch, number of pins, contact surface and power supply arrangement. ROCK 5 series and ArmSoM carrier boards each have interface definitions. Before purchasing a replacement screen, first deduce how pin 1 reaches the panel from the contact directions at both ends of the connector and cable.
translation_key: radxa-display-fpc-cable-orientation
slug: radxa-display-fpc-cable-orientation
lang: en
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

ROCK 5 series and ArmSoM carrier boards each have interface definitions. Before purchasing a replacement screen, first deduce how pin 1 reaches the panel from the contact directions at both ends of the connector and cable.

## Chase a line from both ends of the drawing

Mark pin 1, the side of the contact and the insertion direction in the motherboard and screen connector diagram. Trace a ground wire, a power wire and a pair of data wires respectively to confirm the actual corresponding relationship after the cables are folded. It is easy to make a mistake just by judging whether the blue reinforcement piece is up or down.

## Check power supply and control

List the panel logic voltage, backlight power supply, enable and reset pins next to the data channel. Even if high-speed pairs match, power definition conflicts can damage hardware. Check the circuit when the power is off, and refer to the respective manuals to confirm that they are correct before entering software debugging.

## Create a handover graph

Photograph the direction of both ends after assembly, and write down the cable model, length and screen material number. The maintenance instructions indicate "viewing from the connector side", which can eliminate the most common perspective misunderstanding when replacing cables.

## Board documentation and references

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · hardware and interface manual](https://docs.armsom.org/armsom-cm5) · [CM5 · product page](https://www.armsom.org/cm5)
- [Radxa ROCK 5B series hardware interface](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [DRM KMS Multi Display Bring Up on Rockchip RK3588 and RK3576](https://blog.armsom.org/articles/007-drm-kms-multi-display/)

## Related questions

- [Will a Raspberry Pi CM4 carrier’s DSI panel work with ArmSoM CM5?](/articles/pi-cm4-carrier-dsi-audit/)
- [Specifying one CSI camera module for Orange Pi and ArmSoM](/articles/orange-pi-csi-sensor-purchase-list/)
