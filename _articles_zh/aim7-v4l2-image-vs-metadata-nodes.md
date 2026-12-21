---
title: ArmSoM AIM7 多路相机调试，哪个 /dev/video 节点能拿到图像？
description: 一颗传感器经过 RK3588 的采集与图像处理链路，可以出现多个 V4L2 节点。先看每个节点能输出什么，再把它对应到镜头。
excerpt: 一颗传感器经过 RK3588 的采集与图像处理链路，可以出现多个 V4L2 节点。先看每个节点能输出什么，再把它对应到镜头。
translation_key: aim7-v4l2-image-vs-metadata-nodes
slug: aim7-v4l2-image-vs-metadata-nodes
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- AIM7
- RK3588
- V4L2
image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image_alt: 示例中的两个节点分别输出像素和元数据，编号随系统而变。
---

## 先画出一条实际通路

在装有 `v4l-utils` 的 AIM7 系统上，按设备列出节点。示例使用 `/dev/media0`，请替换成相机对应的媒体设备。从传感器沿启用的链路追到接收器和 ISP，记下候选端点。跨媒体设备时还要对照各自的拓扑。

## 看节点自身的能力

在 `VIDIOC_QUERYCAP` 结果中，若 Capabilities 含 Device Capabilities 标志，读 Device Caps。Video Capture 和 Video Capture Multiplanar 都可能提供图像。只有 Metadata Capture 的端点提供统计等数据。Video Output 则由应用向设备送数据。

![示例中的两个节点分别输出像素和元数据，编号随系统而变。](/assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp)

*示例中的两个节点分别输出像素和元数据，编号随系统而变。*

## 用场景确认端口

把示例里的 `video2` 换成候选节点，确认能列出 NV12 等图像格式。用支持该格式的预览程序逐路打开，在单个镜头前移动一张编号卡，记录发生变化的画面。保存传感器名、实体名、节点和格式。

```bash
v4l2-ctl --list-devices
media-ctl -d /dev/media0 -p
v4l2-ctl -d /dev/video2 -D
v4l2-ctl -d /dev/video2 --list-formats-ext
```

若多个节点都列出 NV12，再对比支持的分辨率和预览内容。同一个 ISP 可能同时提供全尺寸与缩放后的画面。把两个输出当成两台相机会让后续的带宽和帧率评估失去依据。

**重启后编号变了怎么办？**

优先按媒体实体和连接关系重新匹配。两个节点若同时看到同一张卡，先查是否是同一传感器的主、辅输出。

## 技术资料与延伸阅读

- [ArmSoM AIM7 · 产品页](https://www.armsom.org/aim7) · [硬件文档](https://docs.armsom.org/armsom-aim7)
- [AIM7 四路摄像头同时预览：用 RK3588 搭建多视角视觉原型](/zh/articles/armsom-aim7-four-camera-preview/)
- [V4L2 · VIDIOC_QUERYCAP](https://docs.kernel.org/userspace-api/media/v4l/vidioc-querycap.html)
- [V4L2 · Metadata](https://docs.kernel.org/userspace-api/media/v4l/dev-meta.html)
