---
title: 树莓派 BCM 编号迁移到 ArmSoM，GPIO 应该填哪个数字？
description: “按钮接 GPIO17”在树莓派项目里可能指 BCM 编号，在接线图上却可能被看成排针的第 17 脚。
excerpt: “按钮接 GPIO17”在树莓派项目里可能指 BCM 编号，在接线图上却可能被看成排针的第 17 脚。跨板移植时，先把原接线写成物理针脚和信号名，再查新板的控制器与行偏移，否则软件即使能运行，也可能操作另一根线。
translation_key: pi-bcm-to-gpiochip-line
slug: pi-bcm-to-gpiochip-line
lang: zh
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- 树莓派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

跨板移植时，先把原接线写成物理针脚和信号名，再查新板的控制器与行偏移，否则软件即使能运行，也可能操作另一根线。

## 用输入信号做第一项验证

选一根文档确认可用的普通输入脚，核对逻辑电压、地线和上下拉。先用 gpioinfo 查看控制器标签、占用者与行信息，再按系统安装的 libgpiod 版本读取按钮状态。切勿用试探性输出寻找引脚。

## 用两次读数识别有效电平

分别记录按钮释放和按下时的电平。假设释放为 1、按下为 0，应在应用配置中标注低有效。若两次都是 1，先核对回路、引脚复用和电阻，再调整程序的边沿触发。

## 让维修人员也能复现

将插头方向、物理针脚、GPIO 控制器标签、行偏移和有效电平放进接线表。升级内核后按标签重新确认枚举顺序，可以避免把 gpiochip 序号写死在程序里。

## 检查 GPIO 工具版本与引脚占用

~~~sh
gpiodetect
gpioinfo --version
gpioinfo --help
~~~

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Raspberry Pi 硬件与 GPIO 文档](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [RK3576 与 RK3588 上 GPIO、I2C 和 SPI 的设备树 Overlay](https://blog.armsom.org/zh/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [树莓派官方 GPIO 文档源文件](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## 相关问题

- [树莓派 40 针 HAT 能装到 ArmSoM 吗？先量这四个位置](/zh/articles/pi-hat-standoff-pin-clearance/)
- [Radxa 40 针排针上 SPI 和 UART 单独都能用，为什么不能同时开？](/zh/articles/radxa-header-pinmux-spi-uart-conflict/)
