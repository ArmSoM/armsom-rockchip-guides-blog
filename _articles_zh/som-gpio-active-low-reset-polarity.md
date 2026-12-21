---
title: 核心板复位脚读到 1，器件为什么仍在复位？
description: 用一张低有效真值表，把 Linux GPIO 逻辑值还原到载板上的 RESET_N 测点。
excerpt: 用一张低有效真值表，把 Linux GPIO 逻辑值还原到载板上的 RESET_N 测点。
translation_key: som-gpio-active-low-reset-polarity
slug: som-gpio-active-low-reset-polarity
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- GPIO
- SoM
- RESET_N
image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image_alt: 低有效复位在逻辑有效和释放两种状态下对应的引脚电平
---

## 先问这个 1 来自哪里

Linux 描述符接口把 1 定义为“信号有效”。若复位线声明为 active-low，驱动请求复位时的逻辑 1 对应 SoC 引脚低电平。示波器显示的电压、原始 GPIO 读数和驱动的逻辑读数来自不同层，排查单上应标明来源。

## 从 SoC 引脚追到器件端

在图纸上圈出 SoC 引脚、反相器或电平转换器、器件复位脚。对照所用板号的设备树极性声明。若芯片输出低而器件端为高，先查两点之间是否有反相级；开漏输出释放后还要看外部上拉和电源域。

```bash
gpioinfo --version
gpioinfo --help
gpioinfo
```

![低有效复位在逻辑有效和释放两种状态下对应的引脚电平](/assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp)

## 只观察一次正常启动

用 gpioinfo 核对线路名及占用者，在正常启动时测器件端复位电平和释放时间。若释放晚于参考设计，另查上拉和上电时序。驱动占用的复位脚应沿现有驱动和测点诊断，避免临时接管造成一次额外复位。

例如，载板把开漏复位线上拉到外设的 1.8 V 电源域。GPIO 已释放而该电源尚未升起时，测点仍可能接近 0 V。双通道同时观察电源和复位脚，比单独记录释放时刻更容易解释启动差异。

## 技术依据与延伸阅读

- [Linux · GPIO Descriptor Consumer Interface](https://docs.kernel.org/driver-api/gpio/consumer.html)
- [libgpiod · gpioinfo](https://libgpiod.readthedocs.io/en/v2.3.1/gpioinfo.html)
- [Rockchip GPIO 完整开发指南：内核、U-Boot、调试、休眠与中断](/zh/articles/068-rockchip-gpio/)
