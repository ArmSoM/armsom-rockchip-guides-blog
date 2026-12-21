---
title: Porting Raspberry Pi config.txt overlays to Rockchip Linux
description: In the original project, adding one line to config.txt can use the serial port.
excerpt: In the original project, adding one line to config.txt can use the serial port. After switching to Rockchip, the most worth saving is the hardware intention expressed by that line of configuration. First determine which group of pins the peripheral is connected to, which controller and electrical parameters are required, and then check the entry of the target image loading device tree.
translation_key: pi-config-txt-to-rockchip-overlays
slug: pi-config-txt-to-rockchip-overlays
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

After switching to Rockchip, the most worth saving is the hardware intention expressed by that line of configuration. First determine which group of pins the peripheral is connected to, which controller and electrical parameters are required, and then check the entry of the target image loading device tree.

## Take apart a serial port configuration to see

Note down the physical pins used on the Raspberry Pi side, the baud rate and whether RTS/CTS is required. Check the Sige5 pin table to find the target UART and check whether the same set of pins are occupied by the debug console or other peripherals. Raspberry Pi's overlay names are only meaningful within the corresponding firmware and base device trees.

## Check the running results

Save the startup configuration before modification, and check the serial port and startup log recognized by the kernel after restarting. After the device node appears, use a USB serial port adapter with level matching to send a short piece of known text to check both the sending and receiving directions. Log output alone does not prove that both directions are normal.

## Limit differences to board-level configuration

The application reads the serial port device name from the configuration file, allowing the two boards to share message parsing and business logic. A corresponding table of ports, pins, and overlays is retained when delivered. You only need to check this layer after changing the image.

## Check the board type of the device tree after restarting

~~~sh
tr -d '\0' < /proc/device-tree/model
printf '\n'
cat /proc/cmdline
~~~

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Raspberry Pi hardware and system configuration](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Device Tree Overlays for GPIO I2C and SPI on RK3576 and RK3588](https://blog.armsom.org/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [config.txt reference for Raspberry Pi](https://www.raspberrypi.com/documentation/computers/config_txt.html)

## Related questions

- [Reproducing Radxa rsetup hardware settings on ArmSoM](/articles/radxa-rsetup-overlay-equivalent/)
- [Why SPI and UART can conflict on the Radxa 40-pin header](/articles/radxa-header-pinmux-spi-uart-conflict/)
