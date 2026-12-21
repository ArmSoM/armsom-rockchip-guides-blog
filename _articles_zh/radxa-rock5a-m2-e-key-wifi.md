---
title: Radxa ROCK 5A 的 M.2 E Key 买哪种无线模块？先看总线
description: 连接器能插入，只解决了外形和键位问题。
excerpt: 连接器能插入，只解决了外形和键位问题。选 ROCK 5A 无线扩展时，还应检查插槽实际布出的总线、模块驱动、天线和机壳固定点。为 ArmSoM 选择扩展件也适用同一采购方法，但插槽能力需独立核对。
translation_key: radxa-rock5a-m2-e-key-wifi
slug: radxa-rock5a-m2-e-key-wifi
lang: zh
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

选 ROCK 5A 无线扩展时，还应检查插槽实际布出的总线、模块驱动、天线和机壳固定点。为 ArmSoM 选择扩展件也适用同一采购方法，但插槽能力需独立核对。

## 拆开 Wi-Fi 与蓝牙

一张组合卡的两种功能可能走不同总线。对照主板接口说明与模组数据表，分别写下 Wi-Fi 和蓝牙所需的连接。若无线网络可用、蓝牙不出现，先查蓝牙对应的总线与固件，而不是把问题归为整卡损坏。

## 用枚举信息验货

上电后分别检查 PCIe 和 USB 设备清单，记录设备标识、绑定驱动和内核请求的固件名。能枚举但不能联网时，再确认射频设置、天线和网络配置。把总线枚举和联网测试分开保存。

## 按最终使用环境采购

若设备需要扫描条码的蓝牙外设，就实际完成配对并持续传输一次，同时让 Wi-Fi 工作。只通过无线吞吐测试的组合，不能证明两项功能在整机中都能用。

## 分别盘点 PCIe 与 USB 子功能

~~~sh
lspci -nnk
lsusb -t
rfkill list
~~~

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Radxa ROCK 5A 的 PCIe E Key 接口](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Linux 内核 USB 文档](https://docs.kernel.org/driver-api/usb/index.html)

## 相关问题

- [Radxa PCIe 网卡在 lspci 中出现，却没有网口，下一步看什么？](/zh/articles/radxa-pcie-enumerates-no-interface/)
- [香橙派 5B 裸板 Wi-Fi 正常，装进金属机箱后掉线怎么查？](/zh/articles/orange-pi-5b-wifi-cabinet-antenna/)
