---
title: Orange Pi 5, 5B or 5 Plus? Match the board to the right system image
description: The model suffix of the Orange Pi 5 series is related to the device tree and peripheral support.
excerpt: The model suffix of the Orange Pi 5 series is related to the device tree and peripheral support. The 5 and 5B use RK3588S, and the 5 Plus uses RK3588. When choosing an image, you should look for the official board-level configuration from the physical model. If you want to reuse applications on ArmSoM, you should also reselect the system according to your own board type.
translation_key: orange-pi-5-5b-plus-board-target
slug: orange-pi-5-5b-plus-board-target
lang: en
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

The 5 and 5B use RK3588S, and the 5 Plus uses RK3588. When choosing an image, you should look for the official board-level configuration from the physical model. If you want to reuse applications on ArmSoM, you should also reselect the system according to your own board type.

## First compare the official configuration name

The Orange Pi build warehouse provides configuration files for orangepi5, orangepi5b and orangepi5plus respectively. Align the silk screen on the board, the configuration name and the image release instructions. If the inventory packaging only says "Orange Pi 5 Series", you can take photos of the front and back, the interface location and the revision number before putting it into storage.

## How to write a migration list

Taking the camera application as an example, the source files, test pictures and business programs of the recognition model can be retained across boards. Verify CSI connections, sensor drivers, model compilation targets, and display output individually. By writing them in different columns, you can see what is left after the system starts successfully.

## Acceptance does not stop at login

First start the official image of the accurate model, verify the network port, storage and display to be used by the project, and then deploy the application. If the candidate is Sige7, just bring the same business acceptance use case and replace the board-level connection and mirroring information.

## How to compare the three official construction goals

| Physical model | application processor | Official configuration name |
| --- | --- | --- |
| Orange Pi 5 | RK3588S | orangepi5.conf |
| Orange Pi 5B | RK3588S | orangepi5b.conf |
| Orange Pi 5 Plus | RK3588 | orangepi5plus.conf |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Orange Pi 5 official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Orange Pi 5B official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Orange Pi 5 Plus official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Board-level device tree for Orange Pi 5 Plus](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## Related questions

- [Porting a custom orangepi-build image: separate application changes from board support](/articles/orange-pi-build-board-file-diff/)
- [Moving an Orange Pi Zero 3 vision application to RKNN: what can you reuse?](/articles/orange-pi-zero3-h618-rknn-decision/)
