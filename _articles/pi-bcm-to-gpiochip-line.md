---
title: Mapping Raspberry Pi BCM GPIO numbers to ArmSoM pins
description: '"Button connected to GPIO17" may refer to the BCM number in the Raspberry Pi project, but may be seen as pin 17 of the pin header on the wiring diagram.'
excerpt: '"Button connected to GPIO17" may refer to the BCM number in the Raspberry Pi project, but may be seen as pin 17 of the pin header on the wiring diagram. When transplanting across boards, first write the original wiring as physical pins and signal names, and then check the controller and row offset of the new board. Otherwise, even if the software can run, it may operate on another line.'
translation_key: pi-bcm-to-gpiochip-line
slug: pi-bcm-to-gpiochip-line
lang: en
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

When transplanting across boards, first write the original wiring as physical pins and signal names, and then check the controller and row offset of the new board. Otherwise, even if the software can run, it may operate on another line.

## Use the input signal to do the first verification

Select a common input pin that the document confirms is available, and check the logic voltage, ground wire, and pull-up and pull-down. First use gpioinfo to view the controller label, occupant and row information, and then read the button status according to the libgpiod version installed on the system. Never use exploratory outputs to find pins.

## Use two readings to identify the effective level

Record the levels when the button is released and pressed respectively. Assuming that released is 1 and pressed is 0, active low should be marked in the application configuration. If both times are 1, first check the circuit, pin multiplexing and resistance, and then adjust the edge trigger of the program.

## Allow maintenance personnel to reproduce

Place the plug orientation, physical pins, GPIO controller labels, row offsets, and valid levels into the wiring table. After upgrading the kernel, reconfirm the enumeration sequence according to the label to avoid writing the gpiochip serial number into the program.

## Check GPIO tool version and pin occupancy

~~~sh
gpiodetect
gpioinfo --version
gpioinfo --help
~~~

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Raspberry Pi Hardware and GPIO Documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Device Tree Overlays for GPIO I2C and SPI on RK3576 and RK3588](https://blog.armsom.org/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Raspberry Pi official GPIO document source file](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## Related questions

- [Will a Raspberry Pi 40-pin HAT fit on ArmSoM? Four measurements to take](/articles/pi-hat-standoff-pin-clearance/)
- [Why SPI and UART can conflict on the Radxa 40-pin header](/articles/radxa-header-pinmux-spi-uart-conflict/)
