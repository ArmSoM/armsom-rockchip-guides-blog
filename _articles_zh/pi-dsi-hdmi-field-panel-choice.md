---
title: 树莓派触屏终端改版，选 DSI 屏还是 HDMI 加 USB 触控？
description: 面板换型号频繁的自助终端，和一款多年固定屏料的嵌入式产品，对接口的要求不同。
excerpt: 面板换型号频繁的自助终端，和一款多年固定屏料的嵌入式产品，对接口的要求不同。设计 Raspberry Pi 或 ArmSoM CM5 载板时，除了面板单价，还要计算驱动适配、触控回传、线束空间和现场换件时间。
translation_key: pi-dsi-hdmi-field-panel-choice
slug: pi-dsi-hdmi-field-panel-choice
lang: zh
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- 树莓派
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

设计 Raspberry Pi 或 ArmSoM CM5 载板时，除了面板单价，还要计算驱动适配、触控回传、线束空间和现场换件时间。

## 先问屏幕坏了怎么更换

HDMI 显示加 USB 触控通常把图像和触摸分成两条清晰链路，替换时仍须确认屏的时序、供电和触控协议。DSI 能减少外部连接器占用，但要核对面板命令、通道和连接器脚位。把两套方案都画入机壳截面图。

## 模拟一次安装方向变化

选择同一张带四角编号的测试图，分别核对画面和触摸旋转。若屏幕转为竖屏而触控仍按横屏上报，手指点右上角可能触发另一角。记录旋转由桌面、应用还是输入设备配置承担。

## 按总成本作决定

小批试产且经常更换面板时，应把调试工时计入比较。固定批量、空间紧凑的项目，要把排线弯折、背光寿命和备料纳入评审。最后保留通过测试的屏型号与载板版本组合。

## 板卡与技术资料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 硬件与接口手册](https://docs.armsom.org/zh/armsom-cm5) · [CM5 产品页](https://www.armsom.org/cm5)
- [Raspberry Pi 计算模块与载板文档](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [Rockchip RK3588 与 RK3576 的 DRM KMS 多显示器启动](https://blog.armsom.org/zh/articles/007-drm-kms-multi-display/)
- [树莓派官方 CM 显示接口说明](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## 相关问题

- [树莓派 CM4 载板换 ArmSoM CM5，怎样核对原来的 DSI 屏？](/zh/articles/pi-cm4-carrier-dsi-audit/)
- [Radxa 双屏看板重启后左右屏互换，怎样给显示器固定角色？](/zh/articles/radxa-dual-display-connector-identity/)
