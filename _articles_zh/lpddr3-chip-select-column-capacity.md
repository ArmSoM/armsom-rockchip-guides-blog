---
title: LPDDR3 标称 3 GiB，启动只识别 2 GiB？先查两个片选的列地址
description: 同样是 32 位数据总线，两个片选下的颗粒组织也可能不同。本文用一个 LPDDR3 替代料算例，解释为什么少掉的是 1 GiB。
excerpt: 同样是 32 位数据总线，两个片选下的颗粒组织也可能不同。本文用一个 LPDDR3 替代料算例，解释为什么少掉的是 1 GiB。
translation_key: lpddr3-chip-select-column-capacity
slug: lpddr3-chip-select-column-capacity
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: production
products:
- CM5
tags:
- LPDDR3
- DDR
- AVL
image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image_alt: 两片选统一列地址范围后，只有 CS0 丢失最高列地址位对应的容量。
---

## 先定位容量从哪一层变少

对比 DDR 初始化日志、引导程序报告的容量和 Linux 可用内存。若前两处仍是 3 GiB，先查设备树的内存范围及保留区域。只有在早期初始化时已经变小，才优先核对封装内部的组织和训练配置。

## 把片选拆开计算

例子里 CS0 由两颗 8 Gib、位宽 x16 的裸片组成，合计 2 GiB。CS1 是一颗 8 Gib、位宽 x32 的裸片，合计 1 GiB。两个片选都能提供 32 位数据，但资料中前者需要 C0 到 C10，后者只用 C0 到 C9。

```text
CS0   2 × 8 Gib / 8 = 2 GiB
CS1   1 × 8 Gib / 8 = 1 GiB

CS0   2 GiB × 2¹⁰ / 2¹¹ = 1 GiB
CS1   1 GiB × 2¹⁰ / 2¹⁰ = 1 GiB
```

![两片选统一列地址范围后，只有 CS0 丢失最高列地址位对应的容量。](/assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp)

*两片选统一列地址范围后，只有 CS0 丢失最高列地址位对应的容量。*

## 为什么只有 CS0 的容量减半

若当前配置只能共用 C0 到 C9，CS0 少一位列地址，可寻址的列数减半。CS1 本来就只有十位，容量不变。结果是 1 GiB 加 1 GiB。这个例子解释一种降容方式，不能用来断定所有少容量故障。

评审 CM5 一类核心板方案时，直接查模块的内存规格及订货型号。上面的 LPDDR3 算例用于分析独立内存设计，并不描述 CM5 的装配方式。

**替代料能按 2 GiB 直接放行吗？**

先提交完整料号、组织表、平台和 DDR 初始化版本给芯片支持团队确认，再验证全地址范围、温度、冷启动和变频稳定性。使用成品核心板时按模块型号确认装配容量，载板无需自行改 DDR 参数。

## 技术资料与延伸阅读

- Rockchip DDR 特殊颗粒的支持 V1.2.0 · RK-SM-YF-C59 · 第 4、7–8、17 页
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 硬件文档](https://docs.armsom.org/armsom-cm5)
- [Rockchip DDR 认可器件清单：完整兼容性矩阵](/zh/articles/025-rockchip-ddr-avl/)
