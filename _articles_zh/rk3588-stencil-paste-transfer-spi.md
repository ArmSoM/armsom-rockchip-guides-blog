---
title: RK3588 钢网从 0.10 加厚到 0.12 mm，锡膏会多多少？
description: 假设开口几何不变，钢网厚度增加 20%，开口的理论容积也增加 20%。在 Sige7 同类 RK3588 主板的试产评审中，还要用印刷检测确认实际转移量。
excerpt: 假设开口几何不变，钢网厚度增加 20%，开口的理论容积也增加 20%。在 Sige7 同类 RK3588 主板的试产评审中，还要用印刷检测确认实际转移量。
translation_key: rk3588-stencil-paste-transfer-spi
slug: rk3588-stencil-paste-transfer-spi
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- Sige7
tags:
- RK3588
- BGA
- SMT
image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image_alt: 圆角方孔示意，宽度、圆角和厚度分别标注。
---

## 先消除图纸歧义

推荐页写的是圆角正方形，却用“直径”描述 0.325–0.350 mm。给钢网厂的图纸应标明两对边间距 w、圆角半径 r 和局部厚度 t。以下按 w 为开口宽度试算，先请双方确认。钢网开口、铜焊盘和阻焊开窗分别标注。

## 同一开口算两次

取 w = 0.325 mm，r = 0.05 mm。四角去掉的面积是四个小正方形减去一个整圆，余下面积约 0.10348 mm²。乘以厚度，得到 0.01035 和 0.01242 mm³ 两个理论值。

```text
A = w² − (4 − π) × r²
V = A × t
V(0.12) / V(0.10) = 1.20
```

![圆角方孔示意，宽度、圆角和厚度分别标注。](/assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp)

*圆角方孔示意，宽度、圆角和厚度分别标注。*

## 把试印数据带回评审

资料建议激光切割加电抛光，可按工艺评估阶梯钢网。固定锡膏、刮刀和脱模参数，用 SPI（锡膏检测）分别看 BGA 中央和边缘的体积、偏移和离散度。实际体积除以对应开口容积，就能比较转移率。

假设两次 SPI 都测得 0.0090 mm³，薄网的转移率约为 87%，厚网约为 72%。这两个数只用于演算。试产时要保留每个焊盘的数据，避免整体平均值掩盖角落的一排少锡。

**换厚网后 SPI 体积没变说明什么？**

先核对局部厚度、堵孔和脱模。若容积增加而实际体积不变，转移率就下降了。检查同板小间距器件后再决定是否改版。

## 技术资料与延伸阅读

- RK3588 钢网制作推荐 · 第 1 页
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)
- [RK3588 焊接与存储：回流曲线、MSL3 和烘烤记录](/zh/articles/rk3588-assembly-storage-design/)
