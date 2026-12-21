---
title: Rockchip 摄像头预览连上后黑几秒，首帧为什么和 GOP 有关？
description: 网络连接成功、收到压缩数据、解出第一帧和画面显示是四个时间点。
excerpt: 网络连接成功、收到压缩数据、解出第一帧和画面显示是四个时间点。若预览在视频流中途接入，解码器可能需要等待可独立开始解码的图像和相关参数。先量各阶段间隔，再决定调编码器还是播放器。
translation_key: rockchip-rtsp-first-picture-gop
slug: rockchip-rtsp-first-picture-gop
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

若预览在视频流中途接入，解码器可能需要等待可独立开始解码的图像和相关参数。先量各阶段间隔，再决定调编码器还是播放器。

## 设计一次中途接入实验

保持码率、帧率和客户端相同，从不同时刻反复进入同一路码流，记录收到首包到显示首帧的时间分布。对照码流中的随机访问点和参数集位置。若启动时长随接入时刻周期性变化，GOP 值得优先检查。

## 算清一个预期量级

例如帧率为 25、每 50 帧设置一次合适的独立访问点，间隔约两秒。它不是对实际首屏时间的保证，播放器缓存、网络重传和参数集可用性还会改变结果。缩短间隔也可能增加码率开销。

## 下结论前保留画质条件

固定同一段运动场景，在改变间隔后比较首屏延时、实际码率和压缩伪影。交付直播预览与长时存档时，两种用途可以采用不同编码策略。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Rockchip MPP 及编解码示例](https://github.com/rockchip-linux/mpp)
- [FFmpeg 的 ffprobe 文档](https://ffmpeg.org/ffprobe.html)

## 相关问题

- [Rockchip NPU 显示 30 FPS，为什么画面里的人已经走过去了？](/zh/articles/rockchip-npu-fps-latency-queue/)
- [香橙派能播一部 4K，却播不顺另一部，怎样读懂视频规格？](/zh/articles/orange-pi-4k-codec-profile-limit/)
