---
title: Radxa ZERO 3E 与 3W，离线采集终端该选有线还是无线？
description: Radxa ZERO 3E 和 ZERO 3W 把连接方式放在了不同位置。
excerpt: Radxa ZERO 3E 和 ZERO 3W 把连接方式放在了不同位置。选择固定在机柜里的小板，或准备做 ArmSoM 工业终端时，先画现场允许铺设的线缆和维护通道，再考虑板子有多小。
translation_key: radxa-zero-3e-3w-field-network
slug: radxa-zero-3e-3w-field-network
lang: zh
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

选择固定在机柜里的小板，或准备做 ArmSoM 工业终端时，先画现场允许铺设的线缆和维护通道，再考虑板子有多小。

## 从现场故障反推网络

机柜内金属隔挡、接入点更换和单一外网出口会影响无线部署。有线部署则要考虑交换机位置、端口和走线长度。若安装位置长期固定，布线成本可一次评估。若设备常移动，重连与补传才是主要成本。

## 设计一次断网

让设备按真实频率采集，断开上行连接十分钟后恢复，检查首包恢复时间、缓存增长和历史数据顺序。分开记录本地采集是否中断，以及云端有没有缺段。仅做 ping 测不到记录重复和应用重连。

## 明确产品边界

如果需求还包括柜内现场总线，应单独评估电气接口、隔离和接线端子。把网络、采集接口和维护方式写成三列，能解释为何同是小型终端会选用不同板型。

## 板卡与技术资料

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 硬件与接口手册](https://docs.armsom.org/zh/armsom-forge1) · [Forge1 产品页](https://www.armsom.org/product-page/forge1)
- [Radxa ZERO 3 系列硬件接口](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux Wireless 的 iw 使用文档](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## 相关问题

- [Radxa ZERO 3W 移动采集器切换 Wi-Fi，断流时间怎样测？](/zh/articles/radxa-zero3w-wifi-roam-loss-window/)
- [NanoPi 网关还是 ArmSoM 单板机？用一个设备采集项目做选型](/zh/articles/nanopi-router-or-sbc-acceptance/)
