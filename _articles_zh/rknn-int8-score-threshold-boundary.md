---
title: RKNN 检测框在阈值附近消失？手算一次 INT8 输出分数
description: 用一个候选框的原始量化值、零点和缩放因子，验证后处理究竟在哪一步丢弃它。
excerpt: 用一个候选框的原始量化值、零点和缩放因子，验证后处理究竟在哪一步丢弃它。
translation_key: rknn-int8-score-threshold-boundary
slug: rknn-int8-score-threshold-boundary
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: ai
products: []
tags:
- RKNN
- INT8
- post-processing
image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image_alt: 同一量化张量的三个整数映射到阈值两侧的三个分数
---

## 先定位分数张量

保留同一张输入图、同一个模型和同一候选位置。读取运行时报告的输出索引、类型、量化方式、scale 和 zp。分类分数、边框回归和分数汇总分支可以各有参数。若运行时已返回浮点输出，应直接读浮点值，再次反量化会破坏结果。

## 手算阈值两侧

对采用逐张量仿射量化、已经表示分数的输出，实数分数等于 (q − zp) × scale。假设 scale 为 0.02、zp 为 −5，原始值 19、20、21 分别还原为 0.48、0.50、0.52。阈值为 0.50 时，等于阈值的候选是否保留，取决于代码写的是严格大于还是大于等于。

```text
scale = 0.02     zp = -5
q = 19     (19 + 5) × 0.02 = 0.48
q = 20     (20 + 5) × 0.02 = 0.50
q = 21     (21 + 5) × 0.02 = 0.52
```

![同一量化张量的三个整数映射到阈值两侧的三个分数](/assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp)

## 从一个候选开始追

先输出该位置的原始整数和还原值，再查看预筛、类别选择、NMS 之后各保留几个框。若分数本身是 logit，按模型规定做激活后再比概率阈值。把舍入方式、有无符号和比较符一并记录，避免用调整全局阈值掩盖读错张量的问题。

把这三个值做成后处理的回归样例。在做 NMS 之前统计保留数：按还原后的分数比较，严格大于阈值时应留下一个，包含等号时应留下两个。若计数已在这里出现偏差，先查预筛逻辑。

## 技术依据与延伸阅读

- [Rockchip · RKNN Model Zoo / YOLOv8 postprocess.cc](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/cpp/postprocess.cc)
- [RKNN2 SDK V2.5.0 · 量化、混合量化与 QAT](/zh/articles/rknn-v250-sdk-guide-quantization/)
