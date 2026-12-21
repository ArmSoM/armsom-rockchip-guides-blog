---
title: GStreamer 拖动进度后，为什么 12 秒的 PTS 可以在第 3 秒播放？
description: 用同一个 GstSegment 把缓冲区时间戳换算为运行时间，再判断 Rockchip 播放管线是否真的迟到。
excerpt: 用同一个 GstSegment 把缓冲区时间戳换算为运行时间，再判断 Rockchip 播放管线是否真的迟到。
translation_key: gstreamer-segment-running-time-after-seek
slug: gstreamer-segment-running-time-after-seek
lang: zh
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products: []
tags:
- GStreamer
- PTS
- GstSegment
image: /assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp
social_image: /assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp
social_image_alt: 同一帧在两条时间线上都比本段起点晚 240 毫秒。
---

## 先确认日志中的时钟

在解码器输出或下游接收端的同一个 pad 上记录 SEGMENT 事件和紧随它的缓冲区 PTS。PTS 描述该缓冲区的展示时间戳。管线时钟减去 base_time 是时钟侧的运行时间。直接把屏幕上的播放位置与这两个值相减，会把不同起点混在一起。

## 用一个正向播放片段算一次

假设时间格式为 TIME，rate=1、offset=0，新片段 start=12.000 秒、base=3.000 秒。PTS 为 12.240 秒时，片段内已前进 0.240 秒，对应运行时间 3.240 秒。拖动后第一帧的 PTS 保留媒体时间线上的数值是合理的。

![同一帧在两条时间线上都比本段起点晚 240 毫秒。](/assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp)

*同一帧在两条时间线上都比本段起点晚 240 毫秒。*

```c
GstClockTime pts = GST_BUFFER_PTS (buffer);
if (GST_CLOCK_TIME_IS_VALID (pts)) {
    GstClockTime rt = gst_segment_to_running_time (segment, GST_FORMAT_TIME, pts);
    if (GST_CLOCK_TIME_IS_VALID (rt))
        g_print ("running time: %" GST_TIME_FORMAT "\n", GST_TIME_ARGS (rt));
}
```

## 在程序里处理真实片段

对当前片段调用 gst_segment_to_running_time，并检查返回值。若缺少 PTS、位置在片段外或记录跨过下一次 seek，先标记该样本不可比较。排查画面卡顿时，再把换算值同管线时钟和接收端的延迟设置对照，同时保留 seek 前后的两组日志。

例中的 3 秒来自这次观察到的 segment.base。另一种 seek，尤其带 flush 的 seek，可能重置运行时间；不要把 3 秒硬编码成所有 seek 的偏移量。

**同一帧在 seek 前后都有 10 秒的 PTS，能直接比较吗？**

给两次 SEGMENT 事件分别编号，把每个缓冲区归到当时生效的片段，再分别换算运行时间。只保留 PTS 的日志缺少这一步所需的上下文，无法单凭这两个 10 秒判断播放停顿了多久。

## 技术依据与延伸阅读

- [GStreamer · Synchronisation](https://gstreamer.freedesktop.org/documentation/additional/design/synchronisation.html)
- [GStreamer · GstSegment](https://gstreamer.freedesktop.org/documentation/gstreamer/gstsegment.html)
- [Rockchip GStreamer 的 NV12 在哪一段变成 RGB？读懂协商后的 caps](/zh/articles/gstreamer-rockchip-negotiated-caps/)
