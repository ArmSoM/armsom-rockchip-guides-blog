---
title: Rockchip GStreamer 的 NV12 在哪一段变成 RGB？读懂协商后的 caps
description: 用测试源、两个格式约束和详细日志，定位像素格式发生变化的连接。
excerpt: 用测试源、两个格式约束和详细日志，定位像素格式发生变化的连接。
translation_key: gstreamer-rockchip-negotiated-caps
slug: gstreamer-rockchip-negotiated-caps
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- GStreamer
- NV12
- MPP
image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp
social_image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps-share.webp
social_image_alt: 测试图像在转换器入口保持 NV12，出口协商为 RGB
---

预览颜色不对时，插件介绍里列出的格式只能说明它可能接受什么。真正要查的是这一次运行中，解码器、转换器和下游每对相邻端口达成了什么格式。

## 先建立可复现的对照

下面的命令只生成一帧测试图案，不依赖摄像头和 Rockchip 插件。第一个过滤条件限定 NV12，第二个限定 RGB，中间由 videoconvert 完成转换。identity 用于在日志中标出一个容易定位的位置。

```bash
gst-inspect-1.0 videoconvert
gst-launch-1.0 -v videotestsrc num-buffers=1 \
  ! 'video/x-raw,format=NV12' ! identity name=probe \
  ! videoconvert ! 'video/x-raw,format=RGB' ! fakesink
```

![测试图像在转换器入口保持 NV12，出口协商为 RGB](/assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp)

## 沿源端口和接收端口读日志

打开详细输出，找到 probe 的 src、转换器的 sink 和 src。转换器输入应为 NV12，输出应为 RGB。把转换器移除后，两端直接要求不同格式，连接或协商会失败。capsfilter 只限定可接受的格式，无法进行颜色转换。

排错时先找到最后一处正常协商的位置。例如 probe 已显示 NV12、下游却拒绝连接，就从该下游端口可接受的格式和内存特征查起，保留两侧 caps 后再改动管线。

## 把方法移到真实的 MPP 流水线

先记录实际解码器的插件名，再收集相邻端口的格式、宽高、帧率和内存特征。即使格式都写着 NV12，若一端要求特定内存类型，仍可能无法直连。只凭 format 一栏也无法判断是否发生了内存复制。

## 技术资料与延伸阅读

- [GStreamer · Capsfilter](https://gstreamer.freedesktop.org/documentation/coreelements/capsfilter.html)
- [GStreamer · Pads and capabilities](https://gstreamer.freedesktop.org/documentation/application-development/basics/pads.html)
- [Rockchip Linux GStreamer 用户指南](/zh/articles/195-rockchip-linux-gstreamer/)
