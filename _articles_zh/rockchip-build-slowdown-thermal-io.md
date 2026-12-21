---
title: Rockchip 板编译越久越慢，如何区分温控、缺内存和磁盘等待？
description: 第一次编译快，半小时后变慢，不足以直接认定散热器太小。
excerpt: 第一次编译快，半小时后变慢，不足以直接认定散热器太小。内存压力、交换和存储队列也会拉长同一项任务。应记录随时间变化的指标，让速度变化与温度、频率或等待时间对应上。
translation_key: rockchip-build-slowdown-thermal-io
slug: rockchip-build-slowdown-thermal-io
lang: zh
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

内存压力、交换和存储队列也会拉长同一项任务。应记录随时间变化的指标，让速度变化与温度、频率或等待时间对应上。

## 在相同工作区复跑

固定代码版本、工具链、并发度和构建目标，区分全量与增量构建。沿时间轴采集 thermal zone 类型与温度、CPU 频率、可用内存和 I/O 等待。用 vmstat 1 观察趋势，同时留意是否发生交换。

## 按现象改变一个变量

温度上升和频率下降若同步出现，可以改善风道后复跑。若频率平稳而交换明显，先降低并发度。若 CPU 经常空闲、盘队列偏长，则复查存储。单独改变一项，才能解释差异来自哪里。

## 把短跑和长跑分开发布

分别报告冷启动第一轮和热稳定后的多轮时间，注明环境温度、机壳、供电和并行任务数。用于全天运行的编译节点，采购更关心稳定状态下每小时完成多少次构建。

## 负载期间查看 CPU、等待及热区类型

~~~sh
vmstat 1 5
cat /sys/class/thermal/thermal_zone*/type
cat /sys/class/thermal/thermal_zone*/temp
~~~

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Linux 内核温控接口](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)
- [Linux 内核 I/O 统计字段](https://docs.kernel.org/admin-guide/iostats.html)

## 相关问题

- [Radxa ROCK 5 做本地数据库，SSD 降速和 SoC 限频怎么分开测？](/zh/articles/radxa-rock5-nvme-thermal-placement/)
- [友善之臂无风扇网关装配电柜，如何制定柜内热测试？](/zh/articles/nanopi-fanless-cabinet-derating/)
