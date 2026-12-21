---
title: Why SPI and UART can conflict on the Radxa 40-pin header
description: Pin multiplexing allows the same pad to serve multiple functions.
excerpt: Pin multiplexing allows the same pad to serve multiple functions. Documentation listing SPI, UART, and PWM does not mean that each set of functions will work simultaneously on the same set of physical pins. When evaluating the ROCK 5B pin header or replacing the carrier board with an ArmSoM, do a resource allocation for the entire project.
translation_key: radxa-header-pinmux-spi-uart-conflict
slug: radxa-header-pinmux-spi-uart-conflict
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

Documentation listing SPI, UART, and PWM does not mean that each set of functions will work simultaneously on the same set of physical pins. When evaluating the ROCK 5B pin header or replacing the carrier board with an ArmSoM, do a resource allocation for the entire project.

## Make a pin occupancy table

Fill in one physical pin per line, listing current usage, alternative functions, and actual connected peripherals. In addition to data lines, chip select, hardware flow control, reset, interrupt and debugging serial ports must also be included. The data pins of the two peripherals are different and may also compete for the same chip select or interrupt.

## Start verification by combination

Enable SPI alone, enable UART alone, and then enable them at the same time and save the startup log. If the combination fails, check the driver bindings between pinctrl and the two buses to confirm whether there is configuration overwriting, pin occupation, or electrical conflicts among peripherals. Do not test with two output lines at the same time.

## Evaluate feasible reallocations

Prioritize another set of pins that are clearly mentioned in the manual, and secondly consider changing the chip select or using an independent expansion controller. Each plan requires recalculation of pins, voltages, drivers, and chassis plug locations before deciding whether to modify the carrier board.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [40-pin connector verification for Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/getting-started/interface-usage/pin-40-test)
- [Device Tree Overlays for GPIO I2C and SPI on RK3576 and RK3588](https://blog.armsom.org/articles/004-device-tree-overlays-gpio-i2c-spi/)

## Related questions

- [Mapping Raspberry Pi BCM GPIO numbers to ArmSoM pins](/articles/pi-bcm-to-gpiochip-line/)
- [Reproducing Radxa rsetup hardware settings on ArmSoM](/articles/radxa-rsetup-overlay-equivalent/)
