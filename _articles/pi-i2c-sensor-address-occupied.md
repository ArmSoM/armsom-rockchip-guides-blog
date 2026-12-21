---
title: A Raspberry Pi I²C sensor appears on Sige5 but returns no temperature
description: There is a response on the bus, the driver has been bound, and the correct temperature can be read, which are three independent conclusions.
excerpt: There is a response on the bus, the driver has been bound, and the correct temperature can be read, which are three independent conclusions. When migrating a Raspberry Pi probe, bringing the exact sensor model, address jumpers, and driver name to the new board can reduce the time spent guessing faults based on just a hexadecimal address.
translation_key: pi-i2c-sensor-address-occupied
slug: pi-i2c-sensor-address-occupied
lang: en
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

When migrating a Raspberry Pi probe, bringing the exact sensor model, address jumpers, and driver name to the new board can reduce the time spent guessing faults based on just a hexadecimal address.

## First identify who is using the device

Use i2cdetect -l to check the adapter disclosed by the system, and check the actual wiring with the board manual. The address may have been occupied by the kernel driver. In this case, check the hwmon or IIO interface provided by the driver first. For status-sensitive or sensitive devices, the registers specified in the data sheet should be read to avoid random scanning.

## From a reading to the unit

For example, if the upper-layer application displays 25000 as 25000°C, the problem may lie in the conversion of millidegrees Celsius. First check the unit of the corresponding attribute, and then save the original value, conversion result and reference temperature side by side. Correct address cannot replace device identity and range verification.

## Determine whether the repair is effective

Sampling in two states of ambient temperature and temperature and temperature, check the numerical change direction and update cycle. Read it again after a power outage and restart to ensure that the device tree declaration, address settings and application permissions can all be restored with the system.

## View adapters and registered devices

~~~sh
i2cdetect -l
ls /sys/bus/i2c/devices/
~~~

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Raspberry Pi hardware and system configuration](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Linux kernel I²C user space interface](https://docs.kernel.org/i2c/dev-interface.html)

## Related questions

- [Why a Raspberry Pi SPI display can stay blank on Rockchip despite spidev](/articles/pi-spi-lcd-driver-binding/)
- [Reproducing Radxa rsetup hardware settings on ArmSoM](/articles/radxa-rsetup-overlay-equivalent/)
