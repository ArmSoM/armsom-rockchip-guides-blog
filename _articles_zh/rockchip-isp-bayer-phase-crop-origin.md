---
title: Rockchip 相机裁掉一列后偏色，如何核对 Bayer 相位？
description: 从 RAW 图像左上角实际留下的像素开始，重建 ISP 去马赛克时应使用的颜色排列。
excerpt: 从 RAW 图像左上角实际留下的像素开始，重建 ISP 去马赛克时应使用的颜色排列。
translation_key: rockchip-isp-bayer-phase-crop-origin
slug: rockchip-isp-bayer-phase-crop-origin
lang: zh
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: camera
products: []
tags:
- Rockchip ISP
- Bayer
- RAW
image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image_alt: 从 RGGB 原点向右或向下移动一格，得到两种不同的 Bayer 排列。
---

## 先定位哪一级在裁

用同一模组、曝光和光源，保存两张小面积 RAW，一张从原点开始，另一张只把左边界右移一个像素。先确认这是传感器或 ISP 去马赛克之前的裁剪。已经输出为 RGB 或 YUV 的图像再裁一列，不会改变前面 Bayer 解码器的输入。

## 手推左上角的四格

假设原始阵列首两行是 RG、GB。从左边删去一列，新的首两行变成 GR、BG，即 GRBG。只删第一行得到 GBRG；行和列各删一格得到 BGGR。尺寸相同的两张图仍可有不同相位，关键是原点的横纵奇偶。

![从 RGGB 原点向右或向下移动一格，得到两种不同的 Bayer 排列。](/assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp)

*从 RGGB 原点向右或向下移动一格，得到两种不同的 Bayer 排列。*

```bash
media-ctl -p
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-fmt pad=0
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-selection pad=0,target=crop
```

## 把推导与设备对上

记录传感器的镜像和翻转、裁剪前的 media-bus code、硬件实际接受的裁剪矩形以及下游格式。有些驱动将起点对齐到偶数或自动更新格式。用实际读回值决定下一步。若相位一致但仍偏色，再独立检查白平衡和颜色矩阵。

若从同一原始 RGGB 图的 (2,2) 开始，在不反转、不缩放且只做裁剪的条件下，左上角奇偶性恢复为原相位。这可以作为对照样本，和 (1,0) 的案例配对。

**要在手头的一帧 RGGB 图上验证裁剪，最小对照是什么？**

从同一帧截出四个同尺寸窗口，左上角依次设为 (0,0)、(1,0)、(0,1)、(1,1)，保持其余处理相同。按横坐标在前计算，窗口首个 2×2 色块的排列应依次为 RGGB、GRBG、GBRG、BGGR。

## 技术依据与延伸阅读

- [Linux V4L2 · Bayer RAW formats](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb8.html)
- [Linux V4L2 · Sub-device interface](https://docs.kernel.org/userspace-api/media/v4l/dev-subdev.html)
- [Rockchip RKIPC：产品数据流、应用开发、完整API和ini参数](/zh/articles/173-rockchip-linux-rkipc/)
