---
title: Rockchip YOLO 检测框上下偏移，怎样还原 letterbox 坐标？
description: 检测类别正确而框总是偏高或偏低，常见原因是后处理忘记减去补边。
excerpt: 检测类别正确而框总是偏高或偏低，常见原因是后处理忘记减去补边。在 Rockchip 板端调 YOLO 时，应同时记录原始图尺寸、缩放后尺寸和实际四边填充。模型输入大小本身无法还原全部变换。
translation_key: rockchip-yolo-letterbox-coordinate-map
slug: rockchip-yolo-letterbox-coordinate-map
lang: zh
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

在 Rockchip 板端调 YOLO 时，应同时记录原始图尺寸、缩放后尺寸和实际四边填充。模型输入大小本身无法还原全部变换。

## 手算一个中心点

将 1280×720 等比缩放到 640×640，缩放系数为 0.5，有效画面是 640×360。若居中补边，上下各补 140 像素。网络输入中的点 (320,320) 回到原图是 (640,360)，纵坐标要先减 140 再除 0.5。

## 处理真实图像的取整

若新尺寸为奇数，上下或左右的补边可能差一个像素。保留预处理时实际使用的左、上偏移和有效宽高，在逆变换时复用。拉伸到固定宽高的做法则要分别使用横、纵缩放比。

## 选择能看出错误的样本

用一个靠近左上角、一个靠近底边的标记做回归，同时测试横屏和竖屏。若中心的框看似正确而边缘误差增大，再查坐标单位、宽高次序以及裁剪到图像边界的时机。

## 还原示例中的两处坐标

| 模型输入坐标 | 原图坐标 | 含义 |
| --- | --- | --- |
| 320 × 320 | 640 × 360 | 画面中心 |
| 0 × 140 | 0 × 0 | 有效画面左上角 |
| 0 × 0 | 落在补边区域 | 不可直接当作目标左上角 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Rockchip librga 接口与约束](https://github.com/airockchip/librga)

## 相关问题

- [Rockchip RGA 裁剪 NV12 局部画面，奇数坐标应怎样处理？](/zh/articles/rockchip-rga-crop-roi-alignment/)
- [Rockchip NPU 分类结果总是偏向同一类？用一张色块图检查输入](/zh/articles/rockchip-rknn-rgb-bgr-probe/)
