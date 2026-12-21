---
title: Rockchip RKNN 白天识别正常、夜间漏检，怎样重做校准集？
description: 先让浮点模型和量化模型处理同一批夜间图像。
excerpt: 先让浮点模型和量化模型处理同一批夜间图像。如果两者都漏检，训练数据、曝光或光学条件更值得优先检查。若误差主要在量化后出现，再着手校准集。这样能避免反复调整阈值掩盖问题。
translation_key: rockchip-rknn-night-calibration
slug: rockchip-rknn-night-calibration
lang: zh
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

如果两者都漏检，训练数据、曝光或光学条件更值得优先检查。若误差主要在量化后出现，再着手校准集。这样能避免反复调整阈值掩盖问题。

## 按现场分布抽取样本

把白天、逆光、灯下、红外补光和运动模糊分组，记录每组来源与预处理。连续录像中相邻一百帧可能几乎相同，应增加不同时间、距离和背景的样本。校准与最终评估保留独立集合。

## 逐组记录损失

固定检测阈值和标注规则，给每组列出真阳性、误报及漏检，并人工看几张变化最大的图。若总平均相近、夜间一组却明显变差，就应围绕该组校准或检查量化敏感算子。

## 做一次有界的改动

先只更换校准样本，保持模型、输入尺寸及板端应用相同。随后用保留的夜间录像复测，再检查白天误报有没有增加。交付时把采样条件写入模型说明，便于换传感器后重新评估。

## 填写夜间测试记录

| 条件 | 先保存的证据 | 重点观察 |
| --- | --- | --- |
| 路灯下 | 相同原始帧与标注 | 背光行人漏检 |
| 红外补光 | 补光开关状态 | 近距离过曝目标 |
| 车灯掠过 | 连续帧与曝光时间 | 误报是否集中于高亮区域 |

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## 相关问题

- [Rockchip NPU 分类结果总是偏向同一类？用一张色块图检查输入](/zh/articles/rockchip-rknn-rgb-bgr-probe/)
- [RK3588 模型能直接放到 RK3576 吗？Rockchip 跨芯片交付的验证方法](/zh/articles/rockchip-npu-model-cross-target/)
