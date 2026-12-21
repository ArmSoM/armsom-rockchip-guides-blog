---
title: Rockchip 边录像边抓图，怎样让慢速上传不拖停编码？
description: 抓到一张图后，在相机回调里同步写文件并上传，网络变慢时会让整条采集链路停下来。
excerpt: 抓到一张图后，在相机回调里同步写文件并上传，网络变慢时会让整条采集链路停下来。录像需要持续、上传允许延后，两者应采用不同的缓冲和故障策略。设计时先写清每一类数据允许等多久。
translation_key: rockchip-snapshot-vs-recording-queue
slug: rockchip-snapshot-vs-recording-queue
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

录像需要持续、上传允许延后，两者应采用不同的缓冲和故障策略。设计时先写清每一类数据允许等多久。

## 计算积压的代价

假设每次抓图平均 300 KB、每秒抓两张，十分钟断网会累积约 360 MB 数据，尚未计算目录和重试开销。缓存放内存还是磁盘、满了丢哪一类，都应在上线前决定。

## 隔开缓冲区生命周期

录像线程交给编码器的帧在处理完成前仍可能被引用。抓图分支若长时间占住同一池缓冲，会反向堵塞采集。可以在明确位置复制低频抓图，或引入有上限的独立缓冲池，再比较实际开销。

## 复测恢复过程

在测试环境暂停上传接收端，观察录像时间戳是否连续、磁盘是否增长到设定上限。恢复网络后限制补传速率，并核对录像和抓图数量。能在网络恢复时继续实时录像，才算处理了整个故障过程。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Rockchip MPP 及编解码示例](https://github.com/rockchip-linux/mpp)
- [使用 V4L2 与 GStreamer 构建可复现的摄像头管线](https://blog.armsom.org/zh/articles/005-v4l2-gstreamer-camera-pipeline/)

## 相关问题

- [Rockchip 零拷贝管线偶尔串帧，DMA-BUF 何时可以归还？](/zh/articles/rockchip-dmabuf-buffer-lifetime/)
- [香橙派串口数据看板断网后补传，怎样避免曲线重复？](/zh/articles/orange-pi-serial-dashboard-offline-cache/)
