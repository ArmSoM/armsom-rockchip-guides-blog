---
title: Why a high-wattage USB-C charger can still underpower an Orange Pi
description: The nominal maximum wattage of the charger is not equal to the voltage and current that the board terminal can obtain.
excerpt: The nominal maximum wattage of the charger is not equal to the voltage and current that the board terminal can obtain. When configuring an industrial terminal power supply for Orange Pi or Sige7, you must confirm the input requirements of the exact model, cable capabilities, and whether there is power negotiation, and then take into account the startup load of the peripherals.
translation_key: orange-pi-type-c-power-budget
slug: orange-pi-type-c-power-budget
lang: en
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

When configuring an industrial terminal power supply for Orange Pi or Sige7, you must confirm the input requirements of the exact model, cable capabilities, and whether there is power negotiation, and then take into account the startup load of the peripherals.

## Check according to voltage level

First read the corresponding version manual and power supply nameplate of the board to check whether the power supply provides sufficient current at the voltage range required by the board. Power supplies labeled 65 W tend to put their highest power in the higher voltage range. Do not apply higher voltages to fixed inputs without design justification.

## Wires are also used as experimental conditions

The same power supply is equipped with short wires and final wiring respectively, and the power supply performance of the board end is recorded when display, storage and wireless are working simultaneously. Use an instrument or manufacturer’s test point that meets the interface requirements to measure, and avoid probing dense connectors with electricity. Measuring only the no-load output of the power supply has limited meaning.

## Put the acceptance into the material list

Record the power supply model, output gear, line length and peripheral configuration of the combination. If the charger is allowed to be replaced on site, the minimum input requirements and designated cables should also be included in the installation sheet to reduce the chance of accidental restarts of the same hardware in different stores.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Orange Pi 5 Plus official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Linux kernel USB Type-C interface](https://docs.kernel.org/driver-api/usb/typec.html)

## Related questions

- [Raspberry Pi 5 reboots with a USB drive: power supply or enclosure?](/articles/pi5-usb-ssd-power-transients/)
- [Powering Radxa ROCK 5B over Ethernet: matching the switch, PoE module and load](/articles/radxa-rock5b-poe-supply-chain/)
