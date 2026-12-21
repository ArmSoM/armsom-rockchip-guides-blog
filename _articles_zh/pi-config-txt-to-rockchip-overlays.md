---
title: 树莓派 config.txt 里的 dtoverlay，怎样迁移到 Rockchip Linux？
description: 原项目在 config.txt 加一行就能用串口，换到 Rockchip 后最值得保存的是那行配置表达的硬件意图。
excerpt: 原项目在 config.txt 加一行就能用串口，换到 Rockchip 后最值得保存的是那行配置表达的硬件意图。先确定外设接在哪组引脚、需要哪个控制器和电气参数，再查目标镜像加载设备树的入口。
translation_key: pi-config-txt-to-rockchip-overlays
slug: pi-config-txt-to-rockchip-overlays
lang: zh
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- 树莓派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

先确定外设接在哪组引脚、需要哪个控制器和电气参数，再查目标镜像加载设备树的入口。

## 从一条串口配置拆开看

记下树莓派端使用的物理针脚、波特率及是否需要 RTS/CTS。对照 Sige5 引脚表找出目标 UART，并核对同组引脚有没有被调试控制台或其他外设占用。树莓派的覆盖层名称只在相应固件和基础设备树中有意义。

## 查运行中的结果

修改之前先保存启动配置，重启后查看内核识别的串口及启动日志。设备节点出现后，使用电平匹配的 USB 串口适配器发一小段已知文本，核对发送和接收两个方向。只有日志输出并不能证明双向通路都正常。

## 把差异限制在板级配置

应用从配置文件读取串口设备名，让两块板共享消息解析和业务逻辑。交付时保留一份端口、针脚和覆盖层的对应表，换镜像后只需核对这一层。

## 重启后查看设备树的板型

~~~sh
tr -d '\0' < /proc/device-tree/model
printf '\n'
cat /proc/cmdline
~~~

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Raspberry Pi 硬件与系统配置](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [RK3576 与 RK3588 上 GPIO、I2C 和 SPI 的设备树 Overlay](https://blog.armsom.org/zh/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Raspberry Pi 的 config.txt 参考](https://www.raspberrypi.com/documentation/computers/config_txt.html)

## 相关问题

- [从 Radxa rsetup 转到 ArmSoM，怎样复现已启用的硬件配置？](/zh/articles/radxa-rsetup-overlay-equivalent/)
- [Radxa 40 针排针上 SPI 和 UART 单独都能用，为什么不能同时开？](/zh/articles/radxa-header-pinmux-spi-uart-conflict/)
