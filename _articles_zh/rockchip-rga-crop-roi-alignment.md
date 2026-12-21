---
title: Rockchip RGA 裁剪 NV12 局部画面，奇数坐标应怎样处理？
description: 检测框是浮点坐标，图像加速器接收的是带格式、步长和边界约束的矩形。
excerpt: 检测框是浮点坐标，图像加速器接收的是带格式、步长和边界约束的矩形。把模型框直接传给 RGA，可能在目标靠近边缘时才报错。应分别保留业务框与实际采样框，方便解释裁剪后的位置差异。
translation_key: rockchip-rga-crop-roi-alignment
slug: rockchip-rga-crop-roi-alignment
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

把模型框直接传给 RGA，可能在目标靠近边缘时才报错。应分别保留业务框与实际采样框，方便解释裁剪后的位置差异。

## 从色度采样看约束

NV12 的色度在水平和垂直方向按 2×2 亮度像素共享。裁剪起点和尺寸的合法性还取决于 RGA 代际及格式。查当前 librga 支持表，使用其检查接口验证输入输出描述，别把某颗芯片的对齐规则推广到全部平台。

## 处理一个边界框

假设业务关注区从 x=101 开始，而当前组合要求偶数起点，可向左扩至 100 并重算右边界。若已经到画面边缘，扩展前后都需要裁到有效矩形。把业务框相对于新采样框的偏移传给后处理。

## 用边角做回归

至少选择左上、右下和很窄的矩形，记录实际提交参数与返回值。普通居中目标总能通过，不能证明角落和微小目标也能正确裁剪。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Rockchip librga 接口与约束](https://github.com/airockchip/librga)
- [使用 V4L2 与 GStreamer 构建可复现的摄像头管线](https://blog.armsom.org/zh/articles/005-v4l2-gstreamer-camera-pipeline/)

## 相关问题

- [Rockchip YOLO 检测框上下偏移，怎样还原 letterbox 坐标？](/zh/articles/rockchip-yolo-letterbox-coordinate-map/)
- [Rockchip NV12 图右边花屏、底部发绿，先查 stride 和 UV 起点](/zh/articles/rockchip-nv12-row-stride-green-frame/)
