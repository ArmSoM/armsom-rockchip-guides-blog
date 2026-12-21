---
title: Radxa DSI 排线触点朝哪边？跨开发板选 FPC 的核对方法
description: 同样标着 DSI 的 FPC 排线，可能在节距、针数、接触面及电源排列上不同。
excerpt: 同样标着 DSI 的 FPC 排线，可能在节距、针数、接触面及电源排列上不同。ROCK 5 系列和 ArmSoM 载板各有接口定义。采购替代屏前，先从连接器与排线两端的触点方向推导一号脚如何到达面板。
translation_key: radxa-display-fpc-cable-orientation
slug: radxa-display-fpc-cable-orientation
lang: zh
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

ROCK 5 系列和 ArmSoM 载板各有接口定义。采购替代屏前，先从连接器与排线两端的触点方向推导一号脚如何到达面板。

## 从两端图纸追一根线

在主板与屏端连接器图中标出 pin 1、触点所在侧和插入方向。分别追一根地线、一根电源线及一对数据线，确认排线翻折后的实际对应关系。仅凭蓝色补强片在上还是在下来判断，容易看错。

## 核对供电与控制

把面板逻辑电压、背光电源、使能与复位脚列在数据通道旁。即使高速线对吻合，电源定义冲突仍会损坏硬件。在断电状态下核查线路，参考各自手册确认无误后再进入软件调试。

## 建立可交接的图

拍摄装配后的两端方向，写下排线型号、长度及屏料号。维修说明里标出“从连接器这一面观察”，能消除更换排线时最常见的视角误解。

## 板卡与技术资料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 硬件与接口手册](https://docs.armsom.org/zh/armsom-cm5) · [CM5 产品页](https://www.armsom.org/cm5)
- [Radxa ROCK 5B 系列硬件接口](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Rockchip RK3588 与 RK3576 的 DRM KMS 多显示器启动](https://blog.armsom.org/zh/articles/007-drm-kms-multi-display/)

## 相关问题

- [树莓派 CM4 载板换 ArmSoM CM5，怎样核对原来的 DSI 屏？](/zh/articles/pi-cm4-carrier-dsi-audit/)
- [给香橙派和 ArmSoM 采购同一款 CSI 相机，询价单要写哪些条件？](/zh/articles/orange-pi-csi-sensor-purchase-list/)
