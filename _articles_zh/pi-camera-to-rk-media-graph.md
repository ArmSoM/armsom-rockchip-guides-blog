---
title: 树莓派相机在新板上没画面，怎样沿 Sige7 的媒体链路定位？
description: 摄像头排线是跨平台移植中最容易误买的配件。
excerpt: 摄像头排线是跨平台移植中最容易误买的配件。先确认传感器型号、排线针脚、方向、通道和电压，再研究树莓派的拍照命令如何替换。相同针数的接口可能把电源和信号接到不同位置。
translation_key: pi-camera-to-rk-media-graph
slug: pi-camera-to-rk-media-graph
lang: zh
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- 树莓派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

先确认传感器型号、排线针脚、方向、通道和电压，再研究树莓派的拍照命令如何替换。相同针数的接口可能把电源和信号接到不同位置。

## 依次核对三段链路

第一段是控制面，检查传感器驱动能否识别器件。第二段是传输面，用 media-ctl -p 查看传感器、CSI 接收器与后续实体的连接。第三段是图像输出，确认应用打开的节点属于预期路径并支持所选格式。

## 用保存的一帧缩小范围

先在低分辨率或传感器已公布的模式下抓一帧，记录实际尺寸、像素格式和字节数。若拿到的是 Bayer 原始数据，普通图片查看器不会直接给出正确颜色。若驱动连帧都收不到，则优先核对时钟与链路配置。

## 再打开自动曝光

固定照明拍静态图，确认亮度、颜色和翻转方向，再接回原项目里的曝光控制。把传感器识别、稳定出帧和图像质量列成三个里程碑，可以定位替换 BSP 后需要重测的范围。

## 采集前记录媒体拓扑

~~~sh
v4l2-ctl --list-devices
media-ctl -p
~~~

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Raspberry Pi 相机软件与连接说明](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
- [使用 V4L2 与 GStreamer 构建可复现的摄像头管线](https://blog.armsom.org/zh/articles/005-v4l2-gstreamer-camera-pipeline/)

## 相关问题

- [给香橙派和 ArmSoM 采购同一款 CSI 相机，询价单要写哪些条件？](/zh/articles/orange-pi-csi-sensor-purchase-list/)
- [香橙派双摄检测怎样判断两张图是否来自同一时刻？](/zh/articles/orange-pi-two-camera-time-pairing/)
