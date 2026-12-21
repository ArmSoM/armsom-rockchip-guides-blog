---
title: RK3576 能播的 H.264，为什么转码时不能保留 MBAFF？
description: Sige5 或 CM5 上做旧视频归档，先问交付方需要保留原码流，还是只要求画面正确。两个目标对应的硬件路径不同。
excerpt: Sige5 或 CM5 上做旧视频归档，先问交付方需要保留原码流，还是只要求画面正确。两个目标对应的硬件路径不同。
translation_key: rk3576-h264-mbaff-transcoding
slug: rk3576-h264-mbaff-transcoding
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM5
- Sige5
tags:
- RK3576
- H.264
- MBAFF
image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image_alt: 输入解码、保留原流、重新编码是三种不同操作。
---

## 分别查解码器和编码器

RK3576 基准资料把 MBAFF 列在 H.264 解码能力中，编码器一栏明确排除了这种模式。MBAFF 允许按宏块对选择帧或场编码。能打开素材只验证了输入侧，无法说明硬件编码器能重建相同结构。

## 从容器信息查到序列参数集

用下方命令读取第一路视频。`ffprobe` 给出场序等线索。第二条命令在支持 `trace_headers` 的 FFmpeg 中打印 H.264 头，查看 SPS 中的两个标志。`frame_mbs_only_flag` 为 1 时，后一个标志不会出现。若两者分别为 0 和 1，序列允许 MBAFF，实际画面还要结合逐帧信息判断。

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,field_order,avg_frame_rate,pix_fmt \
  -of default=noprint_wrappers=1 sample.mp4

ffmpeg -hide_banner -loglevel info -i sample.mp4 -map 0:v:0 \
  -c:v copy -bsf:v trace_headers -frames:v 60 -f null - 2>&1 |
  grep -E 'frame_mbs_only_flag|mb_adaptive_frame_field_flag'
```

![输入解码、保留原流、重新编码是三种不同操作。](/assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp)

*输入解码、保留原流、重新编码是三种不同操作。*

## 按交付要求选择处理方法

若只改容器且目标容器支持原流，优先试视频流复制，避免重编码。需要缩放或叠字时，可按目标要求去隔行，编码为逐行视频。选一段横向摇镜，对比边缘梳齿、运动连贯性、帧率和音画同步。

命令只检查视频开头一段的头信息。若没有输出，先去掉末尾过滤命令，检查工具是否支持该过滤器，以及输入是否确为 H.264。

**交付规范硬性要求重新编码 MBAFF 呢？**

选用明确支持该模式的编码器并验证输出码流。若硬件链路是强制条件，应在选型阶段确认此限制。

## 技术资料与延伸阅读

- Rockchip RK3576 多媒体编解码器基准测试 V1.2.0 · RK-FB-SF-016 · 第 7、9 页
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 硬件文档](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 硬件文档](https://docs.armsom.org/armsom-sige5)
- [Rockchip Linux 的硬件视频编解码管线](/zh/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
- [FFmpeg · trace_headers](https://ffmpeg.org/ffmpeg-bitstream-filters.html#trace_005fheaders)
