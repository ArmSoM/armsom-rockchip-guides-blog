---
title: 树莓派 SPI 小屏移植到 Rockchip，为什么有 spidev 还不显示？
description: SPI 设备节点表明用户空间有一条传输通路。
excerpt: SPI 设备节点表明用户空间有一条传输通路。一块 LCD 要显示图像，还取决于控制器初始化、复位时序、数据与命令选择脚以及背光。移植 Raspberry Pi 小屏时，先找到面板控制芯片的准确型号。
translation_key: pi-spi-lcd-driver-binding
slug: pi-spi-lcd-driver-binding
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

一块 LCD 要显示图像，还取决于控制器初始化、复位时序、数据与命令选择脚以及背光。移植 Raspberry Pi 小屏时，先找到面板控制芯片的准确型号。

## 先判定谁负责驱动屏幕

有的项目由 Python 通过 spidev 逐条发送命令，有的由内核面板驱动向图形系统提供显示设备。查看原应用到底打开哪个设备。两种方式对同一片选的所有权不同，同时启用容易让排查看起来像接线故障。

## 用能辨方向的测试图

准备红绿蓝三色块，在左上角加一个不对称标记。全白先查复位、片选和初始化。红蓝互换查颜色次序。图像整体偏移查地址窗口。这个图案比单纯点亮背光提供更多信息。

## 决定显示方案能否量产

记下稳定的总线频率、刷新时长以及 CPU 占用。若界面文字可读但动画很慢，按面板尺寸、每像素字节数和刷新率估算传输量，再决定改成只刷变化区域还是更换显示接口。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Raspberry Pi 硬件与系统配置](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Linux 内核 spidev 接口](https://docs.kernel.org/spi/spidev.html)

## 相关问题

- [树莓派 I²C 温度探头换到 Sige5，为什么看得到地址却读不到温度？](/zh/articles/pi-i2c-sensor-address-occupied/)
- [Rockchip NV12 图右边花屏、底部发绿，先查 stride 和 UV 起点](/zh/articles/rockchip-nv12-row-stride-green-frame/)
