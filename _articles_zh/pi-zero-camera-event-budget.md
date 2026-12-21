---
title: 树莓派 Zero 2 W 相机项目要加识别，怎样算出换板门槛？
description: 门口相机每十秒拍一张照片，和每秒判断十帧是否有人，是两个不同的项目。
excerpt: 门口相机每十秒拍一张照片，和每秒判断十帧是否有人，是两个不同的项目。评估 Raspberry Pi Zero 2 W 上的程序要不要迁到带 NPU 的 ArmSoM 时，先写清事件最迟多久必须被看见，以及允许漏掉多短的动作。
translation_key: pi-zero-camera-event-budget
slug: pi-zero-camera-event-budget
lang: zh
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- 树莓派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

评估 Raspberry Pi Zero 2 W 上的程序要不要迁到带 NPU 的 ArmSoM 时，先写清事件最迟多久必须被看见，以及允许漏掉多短的动作。

## 先量事件到通知的时间

在采集、缩放、推理和消息发送处记录同一时钟的时间戳。保留白天、弱光和网络暂时中断三段录像。假如推理只占总延时的一小部分，优先处理网络重试或帧队列，换 NPU 带来的改善会有限。

## 用同一段录像试算

假设摄像头输出 25 帧/秒，而应用只分析每第五帧，两次观察相隔约 200 毫秒。即使推理瞬间完成，也可能漏掉只出现 100 毫秒的动作。调高采样频率和缩短处理时间分别解决不同的问题。

## 决定是否移植

在 Sige5 候选方案上沿用相同输入尺寸和取帧策略，再记录漏检次数以及事件延时的高分位数。相机驱动、模型转换和供电也计入迁移成本，采购判断就能对应到实际门口场景。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Raspberry Pi 相机软件与连接说明](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Raspberry Pi Zero 2 W 产品规格](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)

## 相关问题

- [Rockchip NPU 显示 30 FPS，为什么画面里的人已经走过去了？](/zh/articles/rockchip-npu-fps-latency-queue/)
- [香橙派 Zero 3 上的视觉脚本要用 RKNN，哪些部分能留下？](/zh/articles/orange-pi-zero3-h618-rknn-decision/)
