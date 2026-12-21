---
title: 树莓派 CM4 载板换 ArmSoM CM5，怎样核对原来的 DSI 屏？
description: 一块工业触屏往往比核心板更难替换。
excerpt: 一块工业触屏往往比核心板更难替换。手头已有 Raspberry Pi CM4 载板、屏幕和排线时，先沿原理图追踪正在使用的 DSI 接口，再把这一路映射到 ArmSoM CM5 的连接器。这样可以在购买样机之前发现缺少信号的问题。
translation_key: pi-cm4-carrier-dsi-audit
slug: pi-cm4-carrier-dsi-audit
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

手头已有 Raspberry Pi CM4 载板、屏幕和排线时，先沿原理图追踪正在使用的 DSI 接口，再把这一路映射到 ArmSoM CM5 的连接器。这样可以在购买样机之前发现缺少信号的问题。

## 从屏幕反查连接器

把屏的准确料号、通道数、供电、复位和背光控制抄到一张表。逐项填入载板原理图上的网络名、连接器脚号及模块端功能。即使排线插得上，也需要核对触控使用的 I²C 总线和中断脚。

## 把点亮分成三个验收项

先用目标系统确认面板驱动绑定，再显示纯色图检查方向、颜色和边缘，最后校准触摸坐标。若背光亮但没有画面，应回到面板初始化和显示链路。电容触控有响应只能证明触控通路工作。

## 采购前要留下什么

记录已经验证的载板修订号、屏料号、排线方向和镜像版本。第三方载板即使标称适用 CM4，也要按这一组合做确认。下次更换屏供应商时，可以只重新验证发生变化的环节。

## 载板评审的四行记录

| 信号 | 载板端核对项 | 装机验收 |
| --- | --- | --- |
| DSI 时钟与数据 | 控制器和通道数 | 稳定显示彩条 |
| 面板电源与复位 | 电压与有效电平 | 冷启动后正常初始化 |
| 背光 | 使能与调光方式 | 亮度能调且无闪烁 |
| 触摸 | I²C 与中断脚 | 四角坐标正确 |

## 板卡与技术资料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 硬件与接口手册](https://docs.armsom.org/zh/armsom-cm5) · [CM5 产品页](https://www.armsom.org/cm5)
- [Raspberry Pi 计算模块与载板文档](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [ArmSoM CM5：树莓派 CM4/CM5 项目的替代选型与迁移指南](https://blog.armsom.org/zh/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [树莓派官方 CM 显示接口说明](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## 相关问题

- [树莓派触屏终端改版，选 DSI 屏还是 HDMI 加 USB 触控？](/zh/articles/pi-dsi-hdmi-field-panel-choice/)
- [Radxa DSI 排线触点朝哪边？跨开发板选 FPC 的核对方法](/zh/articles/radxa-display-fpc-cable-orientation/)
