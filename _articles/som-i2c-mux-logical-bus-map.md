---
title: Which I²C bus is my sensor on? Trace a SoM carrier’s multiplexer in sysfs
description: Follow channel and mux_device links to identify the physical branch behind a Linux adapter.
excerpt: Follow channel and mux_device links to identify the physical branch behind a Linux adapter.
translation_key: som-i2c-mux-logical-bus-map
slug: som-i2c-mux-logical-bus-map
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- sysfs
- SoM
image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp
social_image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map-share.webp
social_image_alt: Parent adapter, mux at 0x71 and the logical child behind channel 1
---

Two sensors can share an address on separate isolated mux channels. Linux exposes the branches as logical adapters. After an image change a bus number can change while the wiring stays the same.

## Start with the parent and channel

In this example 7-0071 is a device at 0x71 on adapter 7. Read its channel-1 link. A target ending in i2c-73 means the running kernel assigned adapter 73 to channel 1. Substitute the values on your board.

```bash
cd /sys/bus/i2c/devices
readlink -f 7-0071/channel-1
readlink -f i2c-73/mux_device
ls -d 73-0048
```

![Parent adapter, mux at 0x71 and the logical child behind channel 1](/assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp)

## Verify the return path

The child adapter’s mux_device link should point to that same multiplexer. Look for enumerated clients such as 73-0048. A missing directory can mean the device has not been described or instantiated; it does not by itself prove the hardware is absent.

A durable record might read “connector Jx → mux 0x71, channel 1 → client 0x48.” If a later image assigns i2c-82 instead of i2c-73, the physical route is still usable. Replace Jx with the schematic designator.

## Document the wiring

Keep the board revision, parent controller, mux address, channel, connector and client address together. Two devices at 0x48 still conflict on the same electrical segment. Use the kernel topology before attempting scans or manually switching a mux already owned by a driver.

## Technical references and further reading

- [Linux kernel · I²C Sysfs](https://docs.kernel.org/i2c/i2c-sysfs.html)
- [Rockchip I2C: Controller Flow, Timing, DTS and NACK/Timeout Debugging](/articles/071-rockchip-i2c/)
