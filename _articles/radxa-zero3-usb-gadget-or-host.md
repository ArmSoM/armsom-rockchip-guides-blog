---
title: 'Radxa ZERO 3 gets power but no USB data: checking host and device roles'
description: If no new device appears on the computer, there is no need to first suspect that the board is damaged.
excerpt: If no new device appears on the computer, there is no need to first suspect that the board is damaged. USB peripheral mode requires a combination of the correct board port, data cable, controller role, and configured device functionality. The different interface uses of ZERO 3 should be checked according to the specific board diagram.
translation_key: radxa-zero3-usb-gadget-or-host
slug: radxa-zero3-usb-gadget-or-host
lang: en
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

USB peripheral mode requires a combination of the correct board port, data cable, controller role, and configured device functionality. The different interface uses of ZERO 3 should be checked according to the specific board diagram.

## Start with the physical connection

Use known data-transmitting cables and computer ports to identify the specified device mode or OTG interface on the board. The power light on only proves that the power has arrived. If it is connected to a fixed host port and both ends are used as hosts, the computer will naturally not enumerate a USB peripheral.

## Confirm what the system exports

Check whether the required gadget function is enabled on the current system, such as a serial port or network device. Only loading the device controller driver does not necessarily automatically generate functions that can be recognized by the computer. Verify on the test image according to the board-level documentation and confirm the actual type using the computer's device list.

## Clarify the acceptance results of both ends

If the target is a USB network, check the network interfaces and addresses at both ends respectively, and then send a service request. Hearing the computer's plug-in prompt does not mean that the data service is completed. Include line model, port photo, board mode and host system on the delivery note.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Radxa ZERO 3 Series Hardware Interface](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux Kernel USB Documentation](https://docs.kernel.org/driver-api/usb/index.html)

## Related questions

- [Will the USB devices from an Orange Pi 5B project work together on Sige7S?](/articles/orange-pi-5b-to-sige7s-usb-layout/)
- [No signal on a Radxa USB-C monitor: check video, power and touch separately](/articles/radxa-usbc-monitor-no-signal/)
