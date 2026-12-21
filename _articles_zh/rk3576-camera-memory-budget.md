---
title: Rockchip RK3576 双路相机要多少内存？按缓冲区逐项算
description: 两路相机各输出一张 1080p 图，并不意味着只需两张图片大小的内存。
excerpt: 两路相机各输出一张 1080p 图，并不意味着只需两张图片大小的内存。驱动采集、预处理、显示和编码可能各有自己的缓冲队列。给 Sige5 边缘视觉设备选内存时，先把每个阶段实际持有的帧数列出来。
translation_key: rk3576-camera-memory-budget
slug: rk3576-camera-memory-budget
lang: zh
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

驱动采集、预处理、显示和编码可能各有自己的缓冲队列。给 Sige5 边缘视觉设备选内存时，先把每个阶段实际持有的帧数列出来。

## 先算一个可检查的下限

未计对齐时，一张 1920×1080 的 8 位 NV12 帧占 3,110,400 字节。若两路采集各自保留四帧，仅这个环节约占 23.7 MiB。模型权重、运行时工作区、桌面和内核尚未计入。

## 再处理对齐和重复拷贝

从驱动或框架取实际每行字节数、有效高度和各平面大小。若预处理转换成 RGB888，再算一组每像素三字节的缓冲。多个模块共享同一个 DMA 缓冲时按实际分配计一次，同时保留它被谁持有的记录。

## 用长时间运行校正

观察两路同时启动、断流重连和分辨率切换时的内存峰值。若内存随重连次数阶梯式增加，优先查旧队列和缓冲释放。单纯扩大内存会延长出现故障的时间。

## 未计对齐时的 1080p 缓冲预算

| 对象 | 计算 | 占用 |
| --- | --- | --- |
| 单张 NV12 | 1920 × 1080 × 1.5 | 约 2.97 MiB |
| 两路各四张 NV12 | 8 × 2.97 MiB | 约 23.7 MiB |
| 额外一张 RGB888 | 1920 × 1080 × 3 | 约 5.93 MiB |

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [使用 V4L2 与 GStreamer 构建可复现的摄像头管线](https://blog.armsom.org/zh/articles/005-v4l2-gstreamer-camera-pipeline/)
- [Rockchip librga 接口与约束](https://github.com/airockchip/librga)

## 相关问题

- [Rockchip 零拷贝管线偶尔串帧，DMA-BUF 何时可以归还？](/zh/articles/rockchip-dmabuf-buffer-lifetime/)
- [Rockchip 边录像边抓图，怎样让慢速上传不拖停编码？](/zh/articles/rockchip-snapshot-vs-recording-queue/)
