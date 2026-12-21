---
title: RK3506 的 DSMAudio 大音量失真，分压和低通该怎么算？
description: 语音提示音量一大就发毛，先对齐信号幅度的单位。以 RK3506G 参考电路为例，换一个分压电阻，功放输入幅度和低通截止频率都会变化。
excerpt: 语音提示音量一大就发毛，先对齐信号幅度的单位。以 RK3506G 参考电路为例，换一个分压电阻，功放输入幅度和低通截止频率都会变化。
translation_key: rk3506-dsmaudio-rc-divider-clipping
slug: rk3506-dsmaudio-rc-divider-clipping
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Forge1
tags:
- RK3506G
- DSMAudio
- RC
image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image_alt: 单支路等效电路中，R2 同时参与分压和时间常数计算。
---

## 先找到开始削顶的位置

确认实际设计引出了差分 DSM 输出并配置了重建滤波器。用固定频率正弦信号，从小音量开始，比较滤波后差分信号与功放输出。两端都按相同口径记录峰峰值，别把 Vrms 和 Vpp 直接相比。Forge1 使用 RK3506J，数值不可照搬。

## 分压电阻也参与滤波

按单支路简化模型，串联 R1，R2 与 C 并联到参考点，假设后级输入阻抗很高。若 R1 为 5.6 kΩ、R2 为 1 kΩ、C 为 5.6 nF，低频增益约 0.152，电容看到的等效电阻约 848 Ω。下面是估算过程。

```text
A = R2 / (R1 + R2) = 1 / 6.6
R_eq = (R1 × R2) / (R1 + R2) ≈ 848 Ω
f_c = 1 / (2π × R_eq × C) ≈ 33.5 kHz
```

![单支路等效电路中，R2 同时参与分压和时间常数计算。](/assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp)

*单支路等效电路中，R2 同时参与分压和时间常数计算。*

## 回到实际负载复测

假设同一支路等效输入 3.3 Vpp，输出约 0.50 Vpp，截止频率约 33.5 kHz。若功放输入阻抗不够高，应把负载并入模型。两条差分支路保持对称，核对功放允许的差分摆幅、共模范围和余量，再扫频复测。

例如仅把电容从 5.6 nF 改成 11.2 nF，理想截止频率就会从 33.5 kHz 降到约 16.75 kHz。这能改变高频响应，却几乎不能缓解低频过载。

**能只换大一点的电容吗？**

增大电容会降低截止频率，低频分压比基本不变。若是功放输入过载，先核算增益，避免高频已经损失而削顶依旧。

## 技术资料与延伸阅读

- Rockchip DSMAUDIO 音频接口电路设计 V1.2 · 2026-03-03 · 第 7–9 页
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 硬件文档](https://docs.armsom.org/armsom-forge1)
- [RK3506 音频设计：SAI、PDM、ASRC 与 DSM](/zh/articles/rk3506-audio-hardware-design/)
