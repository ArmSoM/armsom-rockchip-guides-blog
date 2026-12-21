---
title: Why an Orange Pi heatsink can still collide with the SSD inside a case
description: The development board, radiator and SSD each have dimensional drawings.
excerpt: The development board, radiator and SSD each have dimensional drawings. When installing the three into the same case, you also need to check the height stacking, fasteners and air ducts. When designing a case for an Orange Pi or Sige7S, select the exact board number and component version, then check the highest points with a cutaway view.
translation_key: orange-pi-heatsink-case-clearance
slug: orange-pi-heatsink-case-clearance
lang: en
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7S
tags:
- Orange Pi
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

When installing the three into the same case, you also need to check the height stacking, fasteners and air ducts. When designing a case for an Orange Pi or Sige7S, select the exact board number and component version, then check the highest points with a cutaway view.

## Measure the height from the same datum

Based on the upper surface of the PCB, record the thickness of the chip, thermal pad after compression, the height of the heat sink, M.2 device and fixed column. The back components, cable bends, and antenna connectors of the double-sided SSD should also be included in the picture. Make sure there is still clearance everywhere after tightening the screws.

## Check actual contact

After assembling according to the accessories instructions, observe whether the contact condition of the thermal pad and the board surface are abnormally bent. Just pressing hard with a thicker thermal pad may stress the board. Chassis with fans should also check whether there are air inlet and exhaust paths. Just because the fan can rotate does not mean that the hot air can be discharged.

## Retest as final assembly

Close the cover, plug in the final cables and run the real load until the temperature stabilizes, recording the ambient temperature and frequency changes. Bind passed heatsink, SSD, and chassis combinations to the same material version.

## Board documentation and references

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S · hardware and interface manual](https://docs.armsom.org/armsom-sige7s) · [Sige7S · product page](https://www.armsom.org/sige7s)
- [Orange Pi 5 official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Linux kernel temperature control interface](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## Related questions

- [Will a Raspberry Pi 40-pin HAT fit on ArmSoM? Four measurements to take](/articles/pi-hat-standoff-pin-clearance/)
- [Slow local database on Radxa ROCK 5: separating SSD and SoC throttling](/articles/radxa-rock5-nvme-thermal-placement/)
