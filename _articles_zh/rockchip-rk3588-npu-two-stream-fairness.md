---
title: RK3588 跑两路 RKNN，怎样发现其中一路被饿死？
description: 两路摄像头共享一块 Rockchip NPU 时，只看总 FPS 会遮住一路长期得不到调度的情况。
excerpt: 两路摄像头共享一块 Rockchip NPU 时，只看总 FPS 会遮住一路长期得不到调度的情况。先用两份固定视频和相同目标帧率测基线，再考虑并发上下文或核心分配。核心设置的取值要查当前运行库和芯片支持范围。
translation_key: rockchip-rk3588-npu-two-stream-fairness
slug: rockchip-rk3588-npu-two-stream-fairness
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

先用两份固定视频和相同目标帧率测基线，再考虑并发上下文或核心分配。核心设置的取值要查当前运行库和芯片支持范围。

## 分别记账

为每路保存输入数、真正进入推理的帧数、完成数、队列等待和端到端延时。若 A 路持续 25 FPS、B 路只有 5 FPS，总计 30 FPS 可能仍符合原仪表盘目标，却无法满足两路各 15 FPS 的业务约束。

## 排除输入端偏差

把两份视频对调输入源，并让单路分别运行一次。如果慢总跟着视频走，应先看分辨率、解码与目标数量。若慢总跟着通道编号走，再看任务分发、锁粒度以及结果汇合方式。

## 让验收保护每一路

在两路同时启动、一路断开重连、一路突发复杂画面的情况下分别记录最差一路的表现。约定每路最低完成率与延时上限后，再用总吞吐比较不同调度方案。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## 相关问题

- [Rockchip NPU 显示 30 FPS，为什么画面里的人已经走过去了？](/zh/articles/rockchip-npu-fps-latency-queue/)
- [香橙派双摄检测怎样判断两张图是否来自同一时刻？](/zh/articles/orange-pi-two-camera-time-pairing/)
