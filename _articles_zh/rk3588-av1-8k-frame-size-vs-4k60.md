---
title: RK3588 能解 8K AV1 吗？看懂最大画幅和 4K60 的区别
description: 给 Sige7 或 AIM7 选播放器时，不能把 AV1 一栏的最大宽高与另一行的帧率拼起来。瑞芯微 V1.5.0 表中，AV1 标出的帧率组合是 3840×2160 每秒 60 帧。
excerpt: 给 Sige7 或 AIM7 选播放器时，不能把 AV1 一栏的最大宽高与另一行的帧率拼起来。瑞芯微 V1.5.0 表中，AV1 标出的帧率组合是 3840×2160 每秒 60 帧。
translation_key: rk3588-av1-8k-frame-size-vs-4k60
slug: rk3588-av1-8k-frame-size-vs-4k60
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige7
- AIM7
tags:
- RK3588
- AV1
- HEVC
image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image_alt: AV1 的画幅上限、AV1 的标注帧率与 HEVC 解码能力需要分开读。
---

## 把编码格式也放进验收条件

表中 AV1 的画幅范围上限为 7680×4320。H.265 解码则单列 7680×4320 每秒 60 帧，H.265 编码列出同分辨率每秒 30 帧。三个指标对应不同任务。8K 每帧像素数是 4K 的四倍，也不能据此推算出 AV1 的 8K 帧率。

## 先看码流，再看播放器

用下方命令检查实际样片的首路视频，记录编码、档次、宽高、像素格式及平均帧率。`avg_frame_rate` 反映文件信息。即使它是 60/1，也需要在板端单独统计解码输出。若码率显示 N/A，记录为未知。

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate,bit_rate \
  -of default=noprint_wrappers=1 sample.mkv
```

![AV1 的画幅上限、AV1 的标注帧率与 HEVC 解码能力需要分开读。](/assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp)

*AV1 的画幅上限、AV1 的标注帧率与 HEVC 解码能力需要分开读。*

## 把测试拆成两轮

用同一份本地样片，先确认播放器实际选择了硬件解码器，并统计预热后 60 秒的解码帧数。再接入缩放、画面合成和显示，记录丢帧与输出模式。若只有第二轮掉帧，优先检查拷贝、渲染耗时和显示刷新率。

对恒定 60 fps 的实时播放，60 秒应呈现约 3600 帧。若解码器交付 3600 帧，渲染器只呈现 3420 个不同帧，两者相差 5%。这组示例假定统计窗口相同且没有主动抽帧。

**换成 MP4 可以解决 AV1 解码瓶颈吗？**

只换封装仍保留原编码。先排除解封装和时间戳问题，若项目明确要求 8K60，再用目标编码和真实片源验证整条链路。

## 技术资料与延伸阅读

- Rockchip RK3588 多媒体编解码器基准测试 V1.5.0 · RK-FB-SF-015 · 第 8–9、11 页
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 硬件文档](https://docs.armsom.org/armsom-aim7)
- [Rockchip Linux 的硬件视频编解码管线](/zh/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
