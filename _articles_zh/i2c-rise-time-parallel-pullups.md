---
title: I²C 在 100 kHz 能用，升到 400 kHz 就丢应答？先算上拉窗口
description: 用器件灌电流限制和总线电容约束两端阻值，再用示波器验证 SDA、SCL 的边沿。
excerpt: 用器件灌电流限制和总线电容约束两端阻值，再用示波器验证 SDA、SCL 的边沿。
translation_key: i2c-rise-time-parallel-pullups
slug: i2c-rise-time-parallel-pullups
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- Fast-mode
- pull-up
image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image_alt: 3.3 V 和 200 pF 算例的允许上拉范围与两只 4.7 kΩ 的并联结果
---

## 先算阻值能落在哪个区间

假设 3.3 V 的 Fast-mode 总线，接收阈值区间为电源的 30% 到 70%，上升时间上限 300 ns，总电容估为 200 pF。用 RC 模型算得上拉最大约 1.77 kΩ。若最弱器件在 3 mA 下只保证低电平不高于 0.4 V，下限约为 0.97 kΩ。这些是假设条件，设计时要替换为实际规格。

## 扩展板可能改变两个边界

核心板和扩展板各带 4.7 kΩ，上拉到同一电压时并联约 2.35 kΩ。在上述电容下预测上升时间约 398 ns，已经超出示例上限。加一块板既会增加电容也可能增加上拉，不能仅凭板子数量判断边沿更快或更慢。

```text
Rmin = (3.3 V − 0.4 V) / 3 mA ≈ 0.97 kΩ
Rmax = 300 ns / (0.8473 × 200 pF) ≈ 1.77 kΩ
4.7 kΩ ∥ 4.7 kΩ = 2.35 kΩ
tr ≈ 0.8473 × 2350 Ω × 200 pF ≈ 398 ns
```

![3.3 V 和 200 pF 算例的允许上拉范围与两只 4.7 kΩ 的并联结果](/assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp)

## 把计算变成测量

在远端接收器附近分别测 SDA 与 SCL 的 30%–70% 上升时间，并测最弱器件拉低时的 VOL。记录探头电容、线长和装载的模块。若时序已合格而 NACK 仍存在，再按地址、供电和事务顺序继续排查。

同一组 2.35 kΩ 上拉在 100 pF 下算得约 199 ns。若两种接线的实测边沿接近 200 ns 和 400 ns，可先查线缆与扩展板增加的电容，再判断是否需要改阻值。

## 技术依据与延伸阅读

- [Texas Instruments · I²C Bus Pullup Resistor Calculation](https://www.ti.com/lit/an/slva689a/slva689a.pdf)
- [Rockchip I2C 完整指南：控制器流程、时序、DTS 与 NACK/超时排障](/zh/articles/071-rockchip-i2c/)
