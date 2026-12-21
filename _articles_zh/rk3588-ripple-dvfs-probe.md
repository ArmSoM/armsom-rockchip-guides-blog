---
title: RK3588 电源纹波怎么测？先分清调压台阶和探头噪声
description: Sige7 或自研 RK3588 板上，示波器自动读出的峰峰值可能横跨两个供电电压。要判断纹波，先确认电源轨、接地回路和测量窗口。
excerpt: Sige7 或自研 RK3588 板上，示波器自动读出的峰峰值可能横跨两个供电电压。要判断纹波，先确认电源轨、接地回路和测量窗口。
translation_key: rk3588-ripple-dvfs-probe
slug: rk3588-ripple-dvfs-probe
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- Sige7
- CM7S
tags:
- RK3588
- DVFS
- VDD_LOGIC
image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image_alt: 在两个稳定段分别测纹波，跨段读数包含调压变化。
---

## 同一条电源，先换接地方式

在图纸上找到靠近芯片的去耦电容，确认低压电源和地。以原厂指南的 200 MHz 示波器、至少 1 GS/s 采样配置为起点，使用短接地弹簧跨接电容两端。保持量程和负载不变。如果换掉长地线后尖峰明显缩小，先排除测量回路拾噪。

## 单独读两个平台

假设电压从 0.80 V 切到 0.90 V。跨过切换点的读数会包含约 100 mV 的台阶。分别在稳定段取等长窗口，读出各自的 Vpp，把切换瞬间的过冲另列。按 BSP 测试方法固定目标模块在允许的最高工作点，并记录实际频率和温度。

```text
Vpp(A) = max(A) − min(A)
Vpp(B) = max(B) − min(B)
ΔV = 0.90 V − 0.80 V = 100 mV
```

![在两个稳定段分别测纹波，跨段读数包含调压变化。](/assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp)

*在两个稳定段分别测纹波，跨段读数包含调压变化。*

## 核对完整网名

指南中 RK3588 的 `VDD_LOGIC` 标为 ±5%，RK3588S 同名电源为 ±3%。仅凭 Vpp 无法判断上下限是否都满足要求。保存直流基准、最大值、最小值、探头倍率和带宽限制，复测才有可比性。

假设目标为 0.90 V，允许偏差为 ±5%，则计算边界是 0.855–0.945 V。两条波形的峰峰值都为 40 mV，一条在 0.88–0.92 V，另一条在 0.91–0.95 V。后一条越过上界 5 mV。这个算例也说明为什么要保留直流电平。

**换成 CM7S 底板还能沿用读数吗？**

先确认能接触的测点。底板输入只能说明模块入口的供电，无法代替模块内部核心电源的测量。

## 技术资料与延伸阅读

- Rockchip 电源纹波测试指南 V1.10 · 第 11, 17–18 页
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S 硬件文档](https://docs.armsom.org/armsom-cm7s)
- [RK3588 硬件测试报告怎么读：电源、DDR 与高速接口的验证路线](/zh/articles/rk3588-hardware-test-report/)
