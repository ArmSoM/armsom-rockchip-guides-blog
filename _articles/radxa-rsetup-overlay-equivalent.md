---
title: Reproducing Radxa rsetup hardware settings on ArmSoM
description: rsetup provides the configuration entry for Radxa OS.
excerpt: rsetup provides the configuration entry for Radxa OS. A handover sheet that says "check the third item" is difficult to use after changing systems or boards. The controllers, pins, devices and drivers actually enabled by the options should be recorded and mapped to the configuration methods supported by the target board.
translation_key: radxa-rsetup-overlay-equivalent
slug: radxa-rsetup-overlay-equivalent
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

A handover sheet that says "check the third item" is difficult to use after changing systems or boards. The controllers, pins, devices and drivers actually enabled by the options should be recorded and mapped to the configuration methods supported by the target board.

## First save the status before and after the change

Note the operating system version, board type, enabled overlays, and devices that appear after reboot. Taking the SPI peripheral as an example, the bus, chip select, power supply, logic levels and interrupts are recorded. Separate the actual functions from the menu copy so that the configuration purpose can still be understood after upgrading the menu.

## Reproduce a business action on the target board

Query the Sige5 corresponding pin multiplexing and mirror startup configuration, and only enable the required devices. First prove driver binding and device node presence, and then test an explicit function of the original peripheral, such as reading a read-only model register. Being able to see the node does not mean that the peripheral has responded.

## Check that it still takes effect after power failure

Shut down normally, start after power failure, and recheck equipment and business operations. Save current configuration and undo method. In this way, you only need to retest the actual functions in the future, and there is no need for all platforms to provide the same configuration menu.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [rsetup Manual for Radxa OS](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [Device Tree Overlays for GPIO I2C and SPI on RK3576 and RK3588](https://blog.armsom.org/articles/004-device-tree-overlays-gpio-i2c-spi/)

## Related questions

- [Porting Raspberry Pi config.txt overlays to Rockchip Linux](/articles/pi-config-txt-to-rockchip-overlays/)
- [Why SPI and UART can conflict on the Radxa 40-pin header](/articles/radxa-header-pinmux-spi-uart-conflict/)
