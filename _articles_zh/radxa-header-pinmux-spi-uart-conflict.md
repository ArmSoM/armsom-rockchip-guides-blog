---
title: Radxa 40 针排针上 SPI 和 UART 单独都能用，为什么不能同时开？
description: 引脚复用允许同一焊盘承担多种功能。
excerpt: 引脚复用允许同一焊盘承担多种功能。文档列出 SPI、UART 和 PWM，并不代表每组功能都能在同一批物理脚上同时工作。评估 ROCK 5B 排针或替换为 ArmSoM 的载板时，要为整个项目做一次资源分配。
translation_key: radxa-header-pinmux-spi-uart-conflict
slug: radxa-header-pinmux-spi-uart-conflict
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

文档列出 SPI、UART 和 PWM，并不代表每组功能都能在同一批物理脚上同时工作。评估 ROCK 5B 排针或替换为 ArmSoM 的载板时，要为整个项目做一次资源分配。

## 做一张引脚占用表

每行填一个物理针脚，列出当前用途、备选功能和实际连接的外设。除了数据线还要纳入片选、硬件流控、复位、中断和调试串口。两个外设的数据脚各不相同，也可能争同一片选或中断。

## 按组合启动验证

单独启用 SPI、单独启用 UART，再同时启用并保存启动日志。若组合失败，查看 pinctrl 和两条总线的驱动绑定，确认是配置覆盖、引脚占用还是外设确有电气冲突。不要用同时输出的两根线去试探。

## 评估可行的重新分配

优先考虑手册明确引出的另一组管脚，其次考虑改变片选或使用独立扩展控制器。每项方案都要重算引脚、电压、驱动和机壳插头位置，再决定是否修改载板。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Radxa ROCK 5B 的 40 针接口验证](https://docs.radxa.com/en/rock5/rock5b/getting-started/interface-usage/pin-40-test)
- [RK3576 与 RK3588 上 GPIO、I2C 和 SPI 的设备树 Overlay](https://blog.armsom.org/zh/articles/004-device-tree-overlays-gpio-i2c-spi/)

## 相关问题

- [树莓派 BCM 编号迁移到 ArmSoM，GPIO 应该填哪个数字？](/zh/articles/pi-bcm-to-gpiochip-line/)
- [从 Radxa rsetup 转到 ArmSoM，怎样复现已启用的硬件配置？](/zh/articles/radxa-rsetup-overlay-equivalent/)
