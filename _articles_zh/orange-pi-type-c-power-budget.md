---
title: 香橙派开发板用了大功率 USB-C 充电器，为何仍可能供电不足？
description: 充电器标称的最高瓦数，不等于板端能取得的电压和电流。
excerpt: 充电器标称的最高瓦数，不等于板端能取得的电压和电流。为 Orange Pi 或 Sige7 配工业终端电源时，要分别确认准确型号的输入要求、线缆能力及是否存在电源协商，再把外设的启动负载算进去。
translation_key: orange-pi-type-c-power-budget
slug: orange-pi-type-c-power-budget
lang: zh
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- 香橙派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

为 Orange Pi 或 Sige7 配工业终端电源时，要分别确认准确型号的输入要求、线缆能力及是否存在电源协商，再把外设的启动负载算进去。

## 按电压档检查

先读板卡对应版本手册和电源铭牌，查看电源是否在板子所需电压档提供足够电流。标注 65 W 的电源往往将最高功率放在更高电压档。没有设计依据时，不要向固定输入施加更高电压。

## 把线材也作为实验条件

同一电源分别配短线和最终布线，在显示、存储与无线同时工作时记录板端供电表现。用符合接口要求的仪表或厂商测试点测量，避免带电探测密集连接器。只测电源空载输出意义有限。

## 把验收落到物料表

记录通过组合的电源型号、输出档、线长及外设配置。若现场允许更换充电器，把最低输入要求及指定线缆也写进安装单，减少同一硬件在不同门店出现偶发重启。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Orange Pi 5 Plus 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Linux 内核 USB Type-C 接口](https://docs.kernel.org/driver-api/usb/typec.html)

## 相关问题

- [树莓派 5 接 USB 硬盘偶发重启，怎样分清电源和硬盘盒问题？](/zh/articles/pi5-usb-ssd-power-transients/)
- [Radxa ROCK 5B 做 PoE 终端，交换机、受电模块和整机功耗如何匹配？](/zh/articles/radxa-rock5b-poe-supply-chain/)
