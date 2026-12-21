---
title: Rockchip NPU 分类结果总是偏向同一类？用一张色块图检查输入
description: 把 OpenCV 读入的 BGR 当成 RGB、把 NHWC 内存解释成 NCHW，都可能产生尺寸正确但意义错误的张量。
excerpt: 把 OpenCV 读入的 BGR 当成 RGB、把 NHWC 内存解释成 NCHW，都可能产生尺寸正确但意义错误的张量。模型因此能够成功运行，却反复给出奇怪的分类。先用可手算的输入验证预处理，比观察真实照片更容易找原因。
translation_key: rockchip-rknn-rgb-bgr-probe
slug: rockchip-rknn-rgb-bgr-probe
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

模型因此能够成功运行，却反复给出奇怪的分类。先用可手算的输入验证预处理，比观察真实照片更容易找原因。

## 构造一个不对称输入

制作左侧红、右侧蓝的测试图，另在一个角落加绿色小块。保存送入模型前的实际字节或统计值。若红区的通道顺序错误，先查颜色转换。若颜色沿整行重复错位，再查维度顺序和步长。

## 核对归一化只做一次

列出像素初始范围、减均值和缩放的位置，以及工具链转换时是否已配置等价处理。同一处理在应用和模型前端重复执行，会让范围异常。对比一个红色像素在每一步的具体数值，不必先跑完整数据集。

## 回到真实任务

测试图用于验证数据通道，不承担模型精度评估。修正后用带标签的小样本比较原框架与板端结果，并在应用回归中保存这张探针图，防止更换读取库时重新引入颜色错误。

## 一块红色探针的参考值

| 阶段 | 红区单像素举例 |
| --- | --- |
| 8 位 RGB | 红 255 绿 0 蓝 0 |
| 8 位 BGR | 蓝 0 绿 0 红 255 |
| 仅除以 255 的 RGB | 红 1.0 绿 0 蓝 0 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## 相关问题

- [Rockchip YOLO 检测框上下偏移，怎样还原 letterbox 坐标？](/zh/articles/rockchip-yolo-letterbox-coordinate-map/)
- [Rockchip RKNN 白天识别正常、夜间漏检，怎样重做校准集？](/zh/articles/rockchip-rknn-night-calibration/)
