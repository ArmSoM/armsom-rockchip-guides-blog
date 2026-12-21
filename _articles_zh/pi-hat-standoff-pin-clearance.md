---
title: 树莓派 40 针 HAT 能装到 ArmSoM 吗？先量这四个位置
description: 手里已有继电器、音频或小屏 HAT，想搬到新的单板机上，先把机械和电气问题分开。
excerpt: 手里已有继电器、音频或小屏 HAT，想搬到新的单板机上，先把机械和电气问题分开。40 针接口外观接近，只说明值得继续核对。对照树莓派和目标板图纸，实际验证可以从一张按比例打印的俯视图开始。
translation_key: pi-hat-standoff-pin-clearance
slug: pi-hat-standoff-pin-clearance
lang: zh
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- 树莓派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

40 针接口外观接近，只说明值得继续核对。对照树莓派和目标板图纸，实际验证可以从一张按比例打印的俯视图开始。

## 量出安装后的空间

标出排针第一脚、固定孔、最高的 USB 或网口外壳，以及扩展板底面焊点的位置。装上隔离柱后量净空。若板与板之间有金属屏蔽壳或散热器，应留意紧固时是否会压到焊端。

## 沿用信号名核对引脚

逐项核对 5 V、3.3 V、地、I²C、SPI 和中断。对于带独立供电的 HAT，要特别确认两路电源同时接入时的设计。再确认原树莓派覆盖层所启用的器件，在目标镜像里是否有驱动。

## 写出可采购的结论

记录“可直接安装”“需延长排针或转接”“需改板”以及对应原因。机械合格后再做通电和业务测试，能够免去为一个原本装不下的 HAT 花时间移植软件。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Raspberry Pi 硬件与 GPIO 文档](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [RK3576 与 RK3588 上 GPIO、I2C 和 SPI 的设备树 Overlay](https://blog.armsom.org/zh/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [树莓派官方 GPIO 文档源文件](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## 相关问题

- [Radxa DSI 排线触点朝哪边？跨开发板选 FPC 的核对方法](/zh/articles/radxa-display-fpc-cable-orientation/)
- [香橙派散热器标称适配，为什么装壳仍会顶住 SSD？](/zh/articles/orange-pi-heatsink-case-clearance/)
