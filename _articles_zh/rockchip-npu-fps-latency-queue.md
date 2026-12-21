---
title: Rockchip NPU 显示 30 FPS，为什么画面里的人已经走过去了？
description: 吞吐量描述每秒处理多少帧，端到端延时描述一帧有多旧。
excerpt: 吞吐量描述每秒处理多少帧，端到端延时描述一帧有多旧。持续输出 30 FPS 的 Rockchip 视觉程序，完全可能在展示几百毫秒之前的画面。告警或人机交互项目应从采集时刻算到结果显示或消息发出。
translation_key: rockchip-npu-fps-latency-queue
slug: rockchip-npu-fps-latency-queue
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

持续输出 30 FPS 的 Rockchip 视觉程序，完全可能在展示几百毫秒之前的画面。告警或人机交互项目应从采集时刻算到结果显示或消息发出。

## 给同一帧贴时间戳

记录采集、入队、推理开始、推理结束和输出时间。使用同一单调时钟，并传递帧序号。摄像头自带时钟时，需要明确时钟域，否则两个设备的时间戳不能直接相减。

## 用队列深度估算积压

以每秒 30 帧匀速输入为例，积压 9 帧对应约 300 毫秒的输入时间跨度。若模型执行只需十余毫秒而结果仍慢半拍，先检查解码、显示或网络发送的队列长度和丢帧策略。

## 按任务定义取舍

实时预览可以优先取最新帧。需要逐帧存证的任务应设计容量、落盘和反压。分别记录高分位延时、处理帧数与丢弃帧数，才能判断“画面更快”是否牺牲了业务所需的完整性。

## 四个时间戳能分出的延时

| 时间段 | 说明 |
| --- | --- |
| 采集至入队 | 驱动交付与预处理 |
| 入队至推理开始 | 调度等待或积压 |
| 推理开始至完成 | 模型运行 |
| 完成至输出 | 后处理与显示或发送 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [使用 V4L2 与 GStreamer 构建可复现的摄像头管线](https://blog.armsom.org/zh/articles/005-v4l2-gstreamer-camera-pipeline/)

## 相关问题

- [RK3588 跑两路 RKNN，怎样发现其中一路被饿死？](/zh/articles/rockchip-rk3588-npu-two-stream-fairness/)
- [Rockchip 边录像边抓图，怎样让慢速上传不拖停编码？](/zh/articles/rockchip-snapshot-vs-recording-queue/)
