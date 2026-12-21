---
title: 香橙派散热器标称适配，为什么装壳仍会顶住 SSD？
description: 开发板、散热器和 SSD 各自有尺寸图，把三者装进同一机壳时，还需要核对高度叠加、紧固件和风道。
excerpt: 开发板、散热器和 SSD 各自有尺寸图，把三者装进同一机壳时，还需要核对高度叠加、紧固件和风道。为 Orange Pi 或 Sige7S 设计外壳时，先选定准确板号与配件版本，再用剖面图检查最高点。
translation_key: orange-pi-heatsink-case-clearance
slug: orange-pi-heatsink-case-clearance
lang: zh
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7S
tags:
- 香橙派
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

为 Orange Pi 或 Sige7S 设计外壳时，先选定准确板号与配件版本，再用剖面图检查最高点。

## 把高度从同一个基准面量起

以 PCB 上表面为基准，记录芯片、导热垫压缩后厚度、散热器、M.2 器件和固定柱的高度。双面 SSD 的背面器件、排线折弯和天线接头也要入图。确认用螺丝锁紧后各处仍有净空。

## 检查实际接触

按配件说明装配后观察导热垫接触情况与板面有无异常弯曲。只靠更厚导热垫硬压可能让板受力。带风扇的机箱还要检查是否有进风和排风路径，风扇能转不代表热空气能排出。

## 按最终装配重测

合盖、插上最终线缆并运行真实负载直到温度趋稳，记录环境温度和频率变化。将通过的散热器、SSD 和机壳组合绑定为同一物料版本。

## 板卡与技术资料

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7s) · [Sige7S 产品页](https://www.armsom.org/sige7s)
- [Orange Pi 5 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Linux 内核温控接口](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## 相关问题

- [树莓派 40 针 HAT 能装到 ArmSoM 吗？先量这四个位置](/zh/articles/pi-hat-standoff-pin-clearance/)
- [Radxa ROCK 5 做本地数据库，SSD 降速和 SoC 限频怎么分开测？](/zh/articles/radxa-rock5-nvme-thermal-placement/)
