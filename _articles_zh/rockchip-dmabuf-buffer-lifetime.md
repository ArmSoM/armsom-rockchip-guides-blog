---
title: Rockchip 零拷贝管线偶尔串帧，DMA-BUF 何时可以归还？
description: 文件描述符能在模块之间传递同一缓冲的引用，但它不表示所有使用者都已完成读写。
excerpt: 文件描述符能在模块之间传递同一缓冲的引用，但它不表示所有使用者都已完成读写。相机、RGA 和显示并行工作时，提前把缓冲归还采集队列，下一帧就可能覆盖仍在显示的数据。
translation_key: rockchip-dmabuf-buffer-lifetime
slug: rockchip-dmabuf-buffer-lifetime
lang: zh
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

相机、RGA 和显示并行工作时，提前把缓冲归还采集队列，下一帧就可能覆盖仍在显示的数据。

## 给每个缓冲画生命周期

记录采集交付、导入加速器、提交、完成、下游释放、重新入队。异步提交返回只证明任务已进入处理流程。核对当前 API 的完成通知、同步栅栏与所有权约定，CPU 读写还需遵循相应同步要求。

## 用序号找出复用时机

在测试帧中加入能识别的图案，日志按缓冲索引和业务帧号记录。若同一缓冲的下一次入队发生在上一帧下游完成之前，优先修正释放条件。增加缓冲数量可能降低出现频率，却不能消除竞态。

## 决定哪里值得复制

若某个慢消费者只偶尔保存截图，单独复制其数据可能比长期占用主采集池更划算。用峰值内存、主路掉帧数和尾部延时评估改动，让零拷贝服务于稳定输出。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Linux 内核 DMA-BUF 同步与共享](https://docs.kernel.org/driver-api/dma-buf.html)
- [Rockchip librga 接口与约束](https://github.com/airockchip/librga)

## 相关问题

- [Rockchip RK3576 双路相机要多少内存？按缓冲区逐项算](/zh/articles/rk3576-camera-memory-budget/)
- [Rockchip 边录像边抓图，怎样让慢速上传不拖停编码？](/zh/articles/rockchip-snapshot-vs-recording-queue/)
