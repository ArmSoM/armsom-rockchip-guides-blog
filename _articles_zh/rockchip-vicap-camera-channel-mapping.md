---
title: 多路摄像头重启后画面错位，怎样把 VICAP 通道对回物理接口？
description: 前门和后门的画面互换时，先给镜头贴上标签。用一张映射表查清改变的是视频节点、采集通道还是应用布局。
excerpt: 前门和后门的画面互换时，先给镜头贴上标签。用一张映射表查清改变的是视频节点、采集通道还是应用布局。
translation_key: rockchip-vicap-camera-channel-mapping
slug: rockchip-vicap-camera-channel-mapping
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- VICAP
- V4L2
- Camera
image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image_alt: 同一镜头重启后可能换了节点名，实体与实物标签可用于复核。
---

## 从一个看得见的动作开始

把 A、B、C、D 四张纸放在不同镜头前，逐个遮挡。记录接口编号、转换芯片的输出 pad、虚拟通道 VC、VICAP 实体、采集节点和应用窗口。瑞芯微指南展示的是多路转换芯片，AIM7 载板上的独立传感器要按实际拓扑记录。

## 沿着已启用的连接找节点

在有权限并安装 v4l-utils 的调试环境下列出所有媒体图。从对应传感器或桥接器开始，沿启用的连接找到采集实体。将 `/dev/video3` 换成查到的节点，核对格式和尺寸，再用预览程序确认标签。节点编号受驱动探测顺序影响。

```bash
v4l2-ctl --list-devices
for graph in /dev/media*; do
    [ -e "$graph" ] && media-ctl -d "$graph" -p
done
v4l2-ctl -d /dev/video3 --all
v4l2-ctl -d /dev/video3 --list-formats-ext
```

![同一镜头重启后可能换了节点名，实体与实物标签可用于复核。](/assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp)

*同一镜头重启后可能换了节点名，实体与实物标签可用于复核。*

## 冷启动两次再比较

若标签与通道关系稳定、节点名变了，应用启动时应按已验证的拓扑重新解析设备名。若视频节点和标签都正确，只有 Android 窗口反了，再检查 Camera ID 到窗口的映射。把两次记录和载板版本一起留存。

一个可复查的记录可以这样写。门口 A 经 VC0 到 CIF 0，第一次启动在 `/dev/video3`，第二次在 `/dev/video7`。若两个节点都拍到 A，变化发生在设备命名这一层。

**某一路根本没有帧，也靠换编号解决吗？**

先固定输入制式和线缆，检查对应链路的格式、帧率与时钟。单路可用、多路同时失败时，另查并发资源和桥接时序。

## 技术资料与延伸阅读

- Rockchip Multi Channel Camera 开发指南 V1.2.0 · RK-KF-YF-296 · 第 5、16–19、21–22 页
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 硬件文档](https://docs.armsom.org/armsom-aim7)
- [AIM7 四路摄像头同时预览：用 RK3588 搭建多视角视觉原型](/zh/articles/armsom-aim7-four-camera-preview/)
- [Linux · V4L2 device names](https://docs.kernel.org/userspace-api/media/v4l/open.html)
