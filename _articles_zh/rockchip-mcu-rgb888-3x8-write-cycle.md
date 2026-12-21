---
title: MCU 屏换成 RGB888_3X8，为什么原来的 60 Hz 配置不够用？
description: 面板分辨率没变，每个像素的传输次数却从一次变成三次。用一个 8080 接口算例，在改设备树之前先判断刷新目标能否满足写周期。
excerpt: 面板分辨率没变，每个像素的传输次数却从一次变成三次。用一个 8080 接口算例，在改设备树之前先判断刷新目标能否满足写周期。
translation_key: rockchip-mcu-rgb888-3x8-write-cycle
slug: rockchip-mcu-rgb888-3x8-write-cycle
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM1
tags:
- MCU
- RGB888
- '8080'
image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image_alt: 同一面板模型下，两种总线格式需要不同的时钟，虚线表示示例上限。
---

## 把消隐和总线格式一起算进去

参考时序每行含消隐 345 个位置，每帧 505 行，每次总线传输占 9 个时钟。一次传完一个像素时，60 Hz 需要 94.0815 MHz。改为 `MEDIA_BUS_FMT_RGB888_3X8` 后，三个字节分三次传输，需求增至 282.2445 MHz。

## 用最短写周期反推上限

假设面板允许的最短传输周期为 66 ns，9 个时钟必须至少占用这段时间，因此本例时钟上限约 136.36 MHz。时钟越快，留给面板的时间越短。直接填三倍频率将违反面板约束。

```text
60 × 345 × 505 × 9 × 1 =  94 081 500 Hz
60 × 345 × 505 × 9 × 3 = 282 244 500 Hz
9 / (66 × 10⁻⁹ s)       ≈ 136.36 MHz
24 × 345 × 505 × 9 × 3 = 112 897 800 Hz
```

![同一面板模型下，两种总线格式需要不同的时钟，虚线表示示例上限。](/assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp)

*同一面板模型下，两种总线格式需要不同的时钟，虚线表示示例上限。*

## 先验证一个能满足时序的点

保持三次传输不变，改算 24 Hz，需求约 112.90 MHz，每次传输约 79.7 ns。若面板允许此刷新率，再核对控制器上限、实际分频、写脉宽和数据建立保持时间。用交替色条检查错位，测量 WR 信号确认周期。

针对 CM1 定制底板评审，把每像素传输次数、最短写周期和示波器实测值放在同一张表里。上面的数字只适用于算例，不能作为模块的默认屏参。

**24 Hz 可以直接用于产品吗？**

这里只验证了一项时序条件。先核实接口引出、面板刷新范围、初始化序列及用户对运动画面的要求。若必须达到 60 Hz，应重新评估总线宽度或面板。

## 技术资料与延伸阅读

- Rockchip RGB 和 MCU 接口开发指南 V1.1.0 · RK-YH-YF-483 · 第 17–19 页
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 硬件文档](https://docs.armsom.org/armsom-cm1)
- [Rockchip RGB/MCU 完整开发指南：引脚映射、Panel、SPI 与时序调试](/zh/articles/052-rockchip-rgb-mcu/)
