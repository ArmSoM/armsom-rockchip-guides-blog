---
title: 香橙派双摄检测怎样判断两张图是否来自同一时刻？
description: 两路相机每秒都输出 30 帧，不能推出它们的第 100 帧同时曝光。
excerpt: 两路相机每秒都输出 30 帧，不能推出它们的第 100 帧同时曝光。对计数、测距和双视角检测，帧配对误差可能比推理耗时更影响结果。先确定项目需要同一物体的两个视角，还是必须精确到同一次曝光。
translation_key: orange-pi-two-camera-time-pairing
slug: orange-pi-two-camera-time-pairing
lang: zh
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- 香橙派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

对计数、测距和双视角检测，帧配对误差可能比推理耗时更影响结果。先确定项目需要同一物体的两个视角，还是必须精确到同一次曝光。

## 确认时间戳代表什么

从驱动或应用取出每帧时间戳，并记录时间戳来源和时钟域。应用收到缓冲的时间会叠加传输和调度延迟。不能直接比较两台独立设备上没有同步的本地时钟。

## 做一次看得见的测试

让两路相机同时拍摄受控闪灯或带有明显运动边缘的图案，标出事件首次出现的帧。统计多次事件的配对误差并观察是否随时间漂移。若按到达顺序配对不稳定，可试以同一时钟的时间戳寻找最接近帧，并拒绝超窗配对。

## 按误差决定硬件方案

低速计数可以给出软件配对容差。高速运动测量若仍达不到误差预算，应核对传感器、载板与驱动是否支持硬件同步。把测得的分布和拒绝配对数量写入验收。

## 应分别记录的同步量

| 数据 | 含义 |
| --- | --- |
| 采集时间戳与时钟域 | 时间值能否相减 |
| 两路配对时间差 | 一对图相差多久 |
| 超窗拒绝数量 | 软件放弃了多少次配对 |
| 误差随运行时间变化 | 是否存在持续漂移 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [使用 V4L2 与 GStreamer 构建可复现的摄像头管线](https://blog.armsom.org/zh/articles/005-v4l2-gstreamer-camera-pipeline/)
- [Linux 内核 V4L2 缓冲区文档](https://docs.kernel.org/userspace-api/media/v4l/buffer.html)

## 相关问题

- [Rockchip NPU 显示 30 FPS，为什么画面里的人已经走过去了？](/zh/articles/rockchip-npu-fps-latency-queue/)
- [树莓派相机在新板上没画面，怎样沿 Sige7 的媒体链路定位？](/zh/articles/pi-camera-to-rk-media-graph/)
