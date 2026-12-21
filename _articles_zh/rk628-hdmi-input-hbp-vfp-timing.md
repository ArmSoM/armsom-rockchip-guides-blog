---
title: RK628F/H 接入 HDMI 后局部花屏，同样的 1080p 为什么表现不同？
description: 两路信号都显示 1920×1080，却只有一路在左下角花屏。对采用 RK628F/H 桥接的设计，值得先比对行后肩 HBP 和场前肩 VFP。
excerpt: 两路信号都显示 1920×1080，却只有一路在左下角花屏。对采用 RK628F/H 桥接的设计，值得先比对行后肩 HBP 和场前肩 VFP。
translation_key: rk628-hdmi-input-hbp-vfp-timing
slug: rk628-hdmi-input-hbp-vfp-timing
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK628F
- RK628H
- HDMI IN
- EDID
image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image_alt: 有效宽度同为 1920，两个时序的行后肩分别为 148 和 560 像素。
---

## 先确认信号经过哪颗芯片

从接口沿原理图确认接收端。本文的寄存器限制只适用于 RK628F/H。以 W3 的 RK3588 原生 HDMI 输入为对照时，应查对应接收器的资料。对异常和正常两路，分别保存实际输入时序、像素时钟和当前 EDID。

## 把消隐区拆开算

逐行模式下，一行总像素减去有效宽度、行前肩和同步宽度，得到以像素为单位的 HBP。下面是两组构造数据。B 的 560 超出 RK628F/H 的 9 位上限 511。A 的 148 通过这一项，其他时序还要逐项核对。

```text
HBP = Htotal − Hactive − HFP − Hsync
A   2200 − 1920 − 88 − 44 = 148
B   2600 − 1920 − 80 − 40 = 560
9 bit → 0 … 511

VFP = Vsync_start − Vactive
```

![有效宽度同为 1920，两个时序的行后肩分别为 148 和 560 像素。](/assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp)

*有效宽度同为 1920，两个时序的行后肩分别为 148 和 560 像素。*

## 关注只有一行的场前肩

VFP 按行计。指南指出，某些 VFP 不超过 1 行的信号在前后级时钟有偏差时会出现局部异常。固定线缆和输入设备，先切换到已知兼容的标准模式，确认接收端重新锁定的参数，再对照画面。

以逐行 1080 为例，若垂直同步从第 1081 行位置开始，按相同坐标基准相减，VFP 为 1。把这一项和 HBP 分别记在测试单上，便于区分寄存器越界和小余量问题。

**改了 EDID 为什么没有变化？**

EDID 声明可选模式，信号发生器仍可能强制输出自定义时序。让信号源重新读取 EDID 后，核对接收端实测值。先保留可恢复的原始配置。

## 技术资料与延伸阅读

- Rockchip RK628F/H HDMI-IN 功能开发指南 V1.1.2 · RK-KF-YF-E06 · 第 21–22、27 页
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 硬件文档](https://docs.armsom.org/armsom-w3)
- [Rockchip RK628 For-All 完整移植指南：Display、HDMI IN、音频与调试](/zh/articles/053-rockchip-rk628-porting/)
- [Linux · V4L2 DV timings](https://docs.kernel.org/userspace-api/media/v4l/vidioc-g-dv-timings.html)
