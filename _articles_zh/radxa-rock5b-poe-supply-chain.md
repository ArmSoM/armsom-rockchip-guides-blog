---
title: Radxa ROCK 5B 做 PoE 终端，交换机、受电模块和整机功耗如何匹配？
description: 有以太网接口不等于插网线就能给整板供电。
excerpt: 有以太网接口不等于插网线就能给整板供电。选择官方支持的 PoE 配件时，需核对板号、受电模块、交换机供电能力和配件安装位置。换成 ArmSoM 方案也要独立核实是否需要外置分离器或其他受电设计。
translation_key: radxa-rock5b-poe-supply-chain
slug: radxa-rock5b-poe-supply-chain
lang: zh
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

选择官方支持的 PoE 配件时，需核对板号、受电模块、交换机供电能力和配件安装位置。换成 ArmSoM 方案也要独立核实是否需要外置分离器或其他受电设计。

## 先确认电从哪里进

在连接图中标出供电端、网线、受电端和板上电源输入。核对两端采用的标准、电压输出、功率预算与连接器定义。未经板卡文档确认，不能将交换机供电直接连接到普通排针。

## 按峰值而非桌面空载选型

把 SSD 启动、USB 外设、风扇和处理器负载叠加到测试工况，用最终网线和最终交换机验证。多台终端同时启动时，还要核对整台交换机的总供电预算。单端口有余量并不代表满配仍有余量。

## 确认维护手段

测试交换机重启和端口恢复后设备是否自行启动，是否能读取本地缓存并重新联网。记录供电配件料号与验证过的交换机配置，使现场人员能够独立换件。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 系列硬件接口](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Radxa ROCK 5B 供电说明](https://docs.radxa.com/en/rock5/rock5b/getting-started/power-supply)

## 相关问题

- [香橙派开发板用了大功率 USB-C 充电器，为何仍可能供电不足？](/zh/articles/orange-pi-type-c-power-budget/)
- [NanoPi 小型服务器配 UPS，要留多久才能安全关机？](/zh/articles/nanopi-ups-safe-shutdown-budget/)
