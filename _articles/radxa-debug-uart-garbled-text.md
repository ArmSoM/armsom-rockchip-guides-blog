---
title: 'Garbled Radxa serial output: checking baud rate, voltage and console selection'
description: If you can see continuous characters, it means that the host has received some signals, but it cannot prove that the UART is connected correctly.
excerpt: If you can see continuous characters, it means that the host has received some signals, but it cannot prove that the UART is connected correctly. Before using the ROCK 5B or ArmSoM debug port, confirm the pins, logic levels and recommended baud rate from the corresponding version documentation. Common serial port defaults may not be applicable to the current board and startup phase.
translation_key: radxa-debug-uart-garbled-text
slug: radxa-debug-uart-garbled-text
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

Before using the ROCK 5B or ArmSoM debug port, confirm the pins, logic levels and recommended baud rate from the corresponding version documentation. Common serial port defaults may not be applicable to the current board and startup phase.

## Establish minimum connection

Use a USB to TTL adapter with appropriate logic levels to connect the ground wire and the receiving path. First observe the output of the board and check the directions of TX and RX according to the documentation. When the board end is powered independently, the adapter power supply pins should not be connected in parallel at will. Traditional RS-232 levels cannot be directly connected to the TTL debug port.

## Compare the stage where garbled characters occur

Start recording from power on. If the early boot is readable but the Linux phase is garbled or silent, check the kernel console configuration and current terminal parameters respectively. If the whole process is garbled, change a short line and compare it with a known available adapter to confirm that the adapter supports the target speed.

## Establish reliable maintenance records

Save the readable identification, terminal parameters, wiring photos and board revision number that appear for the first time. When a real startup failure occurs later, maintenance personnel can first reproduce the communication link and then determine the software problem.

## Shunt table of serial port phenomenon

| Observe | Next check |
| --- | --- |
| There are no characters in the whole process | Pin direction, grounding, level and power supply |
| Continuous garbled characters after power-on | Port, level and rate |
| Readable early, silent later | Kernel console and takeover phase |
| Can view the log but cannot send it. | Host TX and board end RX loop |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Radxa ROCK 5B series hardware interface](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Radxa ROCK 5B Series Description](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)

## Related questions

- [Rockchip stuck at the boot logo: locating the failing stage from the serial log](/articles/rockchip-bootchain-stage-evidence/)
- [Radxa ROCK 5B won’t boot from SD: telling Maskrom and Loader apart](/articles/radxa-maskrom-loader-enumeration/)
