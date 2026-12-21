---
title: 香橙派 Zero 3 上的视觉脚本要用 RKNN，哪些部分能留下？
description: Orange Pi Zero 3 使用全志 H618。
excerpt: Orange Pi Zero 3 使用全志 H618。已经运行的相机读取、消息上报和网页展示可以作为迁移资产，面向 Rockchip NPU 的 RKNN 环节则要放在支持该工具链的硬件上。先看现有程序哪一步最耗时。
translation_key: orange-pi-zero3-h618-rknn-decision
slug: orange-pi-zero3-h618-rknn-decision
lang: zh
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- 香橙派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

已经运行的相机读取、消息上报和网页展示可以作为迁移资产，面向 Rockchip NPU 的 RKNN 环节则要放在支持该工具链的硬件上。先看现有程序哪一步最耗时。

## 把推理做成独立函数

保存一张输入图、模型期望尺寸、类别表，以及输出字段的含义。用同一接口先调用原 CPU 实现，再对接 Sige5 上转换后的模型。业务层只读取结果，可以独立验证通知或录像逻辑。

## 让两个实现看同一份输入

从录制文件取帧，固定颜色、裁剪和缩放方式。先比较目标位置、类别排序与置信度变化，再引入实时相机。若结果差异仅在实时输入出现，重点应转向摄像头与预处理时序。

## 评估整机功耗和时延

选择实际运行时长、帧率和电源条件，在相同任务下测平均功耗和响应时延。轻量定时抓图或许已足够，持续多路推理则可能更值得改变硬件。判断应回到现场任务频率。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Orange Pi Zero 3 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepizero3.conf)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## 相关问题

- [树莓派 Zero 2 W 相机项目要加识别，怎样算出换板门槛？](/zh/articles/pi-zero-camera-event-budget/)
- [RK3588 模型能直接放到 RK3576 吗？Rockchip 跨芯片交付的验证方法](/zh/articles/rockchip-npu-model-cross-target/)
