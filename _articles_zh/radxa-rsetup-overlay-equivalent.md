---
title: 从 Radxa rsetup 转到 ArmSoM，怎样复现已启用的硬件配置？
description: rsetup 提供了 Radxa OS 的配置入口。
excerpt: rsetup 提供了 Radxa OS 的配置入口。一份写着“把第三项勾上”的交接单，在换系统或换板后很难使用。应记录选项实际启用的控制器、引脚、设备和驱动，再映射到目标板支持的配置方式。
translation_key: radxa-rsetup-overlay-equivalent
slug: radxa-rsetup-overlay-equivalent
lang: zh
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

一份写着“把第三项勾上”的交接单，在换系统或换板后很难使用。应记录选项实际启用的控制器、引脚、设备和驱动，再映射到目标板支持的配置方式。

## 先保存改动前后状态

记下操作系统版本、板型、启用的覆盖层及重启后出现的设备。以 SPI 外设为例，记录总线、片选、供电、逻辑电平和中断。把实际功能与菜单文案分开，升级菜单之后仍能理解配置目的。

## 在目标板复现一次业务动作

查询 Sige5 对应引脚复用和镜像启动配置，只启用需要的设备。先证明驱动绑定和设备节点出现，再测试原外设的一个明确功能，例如读取只读型号寄存器。能看到节点不等于外设已经响应。

## 核对掉电后仍然生效

正常关机，断电后启动，重新检查设备与业务动作。保存当前配置和撤销方法。这样后续只要复测实际功能，无需让所有平台提供相同的配置菜单。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Radxa OS 的 rsetup 手册](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [RK3576 与 RK3588 上 GPIO、I2C 和 SPI 的设备树 Overlay](https://blog.armsom.org/zh/articles/004-device-tree-overlays-gpio-i2c-spi/)

## 相关问题

- [树莓派 config.txt 里的 dtoverlay，怎样迁移到 Rockchip Linux？](/zh/articles/pi-config-txt-to-rockchip-overlays/)
- [Radxa 40 针排针上 SPI 和 UART 单独都能用，为什么不能同时开？](/zh/articles/radxa-header-pinmux-spi-uart-conflict/)
