---
title: RK3572 能解 8K，能不能同时录 8K？给 ArmSoM Zero5 项目算一笔账
description: RK3572 的 H.265、VP9、AVS2 和 AV1 解码表列出 7680×4320、30 fps。视频编码表中 H.264 和 H.265 对应的是 4096×2304、30 fps。做 Zero5 方案评估时，先按数据走向拆开需求。
excerpt: RK3572 的 H.265、VP9、AVS2 和 AV1 解码表列出 7680×4320、30 fps。视频编码表中 H.264 和 H.265 对应的是 4096×2304、30 fps。做 Zero5 方案评估时，先按数据走向拆开需求。
translation_key: rk3572-8k-decode-recording-budget
slug: rk3572-8k-decode-recording-budget
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products: []
tags:
- RK3572
- Zero5
- H.265
image: /assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp
social_image: /assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp
social_image_alt: 同一份 RK3572 资料里，不同方向的分辨率上限不同。
---

## 播放、录像和转码用的是哪一块

播放网络流要看解码器。传感器送来原始图像，压缩后存盘要看编码器。若输入是已经压好的 H.265，录像只需重新封装且不改画面，可以评估直接复制码流，另测网络和存储。

## 先读样片再估算

在电脑上用 `ffprobe` 查看编码格式、档次、像素格式和平均帧率。若片源是 8K H.264，不能套用 H.265 的一行。资料给 H.264 解码列的是 3840×2160、60 fps，另列简单码流条件。

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate \
  -of default=noprint_wrappers=1 sample.mp4
```

![同一份 RK3572 资料里，不同方向的分辨率上限不同。](/assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp)

*同一份 RK3572 资料里，不同方向的分辨率上限不同。*

## 把端到端目标写成测试单

假设摄像机输出 80 Mbit/s，连续保存一小时的纯视频约 36 GB，另计音频、封装和余量。需要叠加时间戳或缩放时，分别测解码、图像处理和重编码，再测三者并发下的丢帧与温升。

如果只需要把时间显示在播放器界面，可以先验证播放端叠加，保留原始码流。若导出的文件在任何播放器里都必须带时间字样，就要把文字写进画面，重新估算编码负载。两种需求在监控画面上看起来几乎一样。

**8K JPEG 编码可以证明能录 8K 视频吗？**

JPEG 和视频编码是不同条目。这里引用的是芯片基准，Zero5 的可用接口、驱动和持续吞吐仍要以对应硬件、镜像和实测为准。

## 技术资料与延伸阅读

- RK3572 Multimedia Codec Benchmark V1.0.0 · RK-FB-SF-053 · 第 3–4 页
- [RK3572：8nm 八核与 4 TOPS AI，ArmSoM 规划 Zero 版型新品](/zh/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM · RK3572 Linux](https://www.armsom.org/post/rk3572-linux-support-status)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
