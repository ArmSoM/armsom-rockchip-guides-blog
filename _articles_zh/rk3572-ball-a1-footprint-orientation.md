---
title: RK3572 的 A1 在哪一角？从封装底视图核对 PCB 封装方向
description: 对照 V1.0 手册的标记、顶视、底视与侧视图，在送板前排查 BGA 镜像错误。
excerpt: 对照 V1.0 手册的标记、顶视、底视与侧视图，在送板前排查 BGA 镜像错误。
translation_key: rk3572-ball-a1-footprint-orientation
slug: rk3572-ball-a1-footprint-orientation
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: production
products: []
tags:
- RK3572
- BGA
- PCB
image: /assets/rk3572-datasheet/marking-top.webp
social_image: /assets/rk3572-datasheet/marking-top.webp
social_image_alt: RK3572 手册中的芯片表面标记和封装顶视图
---

在 RK3572 的标记示意图里，第一脚出现在左下角；翻到封装顶视图，A1 又在左上角。两张图的排版方向不同。把“左上”直接写进贴片说明，会让工程师在转过角度的图纸上找错点。

## 先给每张图标出观察方向

图 2-1 用于识别芯片表面标记，图 2-2 给出封装顶视方向，图 2-3 则从焊球一侧观察。把三个图号和观察方向写在校对记录里。图 2-4 侧视图中的 A1 是尺寸代号，此处没有给出球位坐标。

![RK3572 手册中的芯片表面标记和封装顶视图](/assets/rk3572-datasheet/marking-top.webp)

## 用三个点核对 CAD

在板顶视图标出 A1，再从本版引脚表中挑两个与 A1 不共线、位置不对称的有名信号。把三点的球位、焊盘号和原理图网络逐一对上。若一个点吻合而其余两个分居预期位置的另一侧，优先复查视角和封装库的镜像约定。

本文图号对应 V1.0。若项目封装库依据 V1.1 或更新版本建库，把目标版本的封装图、引脚表以及变更记录作为签核依据，保留这套三点核对方法。

![RK3572 焊球底视图与侧视机械尺寸图](/assets/rk3572-datasheet/package-bottom-side.webp)

## 给贴片厂什么资料？

导出带一脚标志的顶层装配图和坐标文件，在同一板框内标注旋转零位。让封装库、装配视图与实物标记的照片都能对应上，再签核首件。仅凭丝印文字方向无法完成这项检查。

## 技术资料与延伸阅读

- [Rockchip RK3572 Datasheet V1.0 (PDF) · Figures 2-1–2-4](https://blog.armsom.org/assets/rk3572-datasheet/RK3572-Datasheet-V1.0.pdf)
- [RK3572 数据手册 V1.1：规格、接口与版本变化](/zh/articles/rk3572-datasheet-v10/)
