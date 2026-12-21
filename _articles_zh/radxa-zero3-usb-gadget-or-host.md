---
title: Radxa ZERO 3 接电脑只供电，如何区分 USB Host、Device 和数据线？
description: 电脑没有出现新设备，不必首先怀疑板卡损坏。
excerpt: 电脑没有出现新设备，不必首先怀疑板卡损坏。USB 外设模式要同时具备正确的板端端口、数据线、控制器角色和已配置的设备功能。ZERO 3 不同接口用途应按具体板型图核对。
translation_key: radxa-zero3-usb-gadget-or-host
slug: radxa-zero3-usb-gadget-or-host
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

USB 外设模式要同时具备正确的板端端口、数据线、控制器角色和已配置的设备功能。ZERO 3 不同接口用途应按具体板型图核对。

## 先从物理连接开始

用已知可传数据的线和电脑端口，辨认板上指定的设备模式或 OTG 接口。电源灯亮只能证明电到达。若接的是固定主机端口，两端均作主机，电脑自然不会枚举出一个 USB 外设。

## 确认系统导出了什么

检查当前系统是否启用了所需 gadget 功能，例如串口或网络设备。仅加载设备控制器驱动，不一定自动生成可供电脑识别的功能。按板级文档在测试镜像上验证，用电脑的设备列表确认实际类型。

## 明确两端的验收结果

若目标是 USB 网络，分别检查两端网络接口和地址，再发送一条业务请求。能听到电脑的插入提示并不等于数据服务完成。将线型号、端口照片、板端模式和主机系统写入交付单。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Radxa ZERO 3 系列硬件接口](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux 内核 USB 文档](https://docs.kernel.org/driver-api/usb/index.html)

## 相关问题

- [香橙派 5B 项目换 Sige7S，怎样核对 USB 外设能否同时工作？](/zh/articles/orange-pi-5b-to-sige7s-usb-layout/)
- [Radxa 接 USB-C 显示器没信号，怎么核对视频、供电和触控？](/zh/articles/radxa-usbc-monitor-no-signal/)
