---
title: BT.656 运动画面一进一退？用 V4L2 采集核对场序
description: 区分奇偶行的空间位置、先后曝光的时间顺序和采集缓冲区的排列。
excerpt: 区分奇偶行的空间位置、先后曝光的时间顺序和采集缓冲区的排列。
translation_key: bt656-interlaced-field-order-capture
slug: bt656-interlaced-field-order-capture
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- BT.656
- V4L2
- interlaced
image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp
social_image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture-share.webp
social_image_alt: 用连续水平位置比较按时间排列和反向配对后的运动轨迹
---

静止字卡两种场序看起来都可能清晰，一旦小车匀速移动，播放却出现周期性回跳。用有稳定方向的运动物体和接收端的场格式一起判断，比盯着静帧的梳齿更可靠。

## 先确认每个缓冲区装了什么

读取实际采集节点的格式和 field 值。ALTERNATE 表示一个缓冲区含一个场，需读取每次出队的场标记；INTERLACED 通常在同一缓冲区交错存放两场的扫描行。另有明确标注先后关系的 TB、BT 类型。

```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --get-fmt-video
```

![用连续水平位置比较按时间排列和反向配对后的运动轨迹](/assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp)

## 用运动目标验证时间顺序

固定输入制式和相机，拍一个匀速向右移动的标记。保存连续缓冲区的序号和时间戳；按当前配置拆场，为每个场画下标记的水平位置。若位置呈前进、回退、再前进，调换候选场序对照，看哪种重建可连续向右。

例如六个场里的位置应为 0、1、2、3、4、5。把每一对的先后颠倒后得到 1、0、3、2、5、4。这正是图中 B 轨迹的来源，数值是演示用的相对坐标。

## 区分三个容易混淆的问题

上场和下场描述占用哪组扫描行，时间上谁先要看制式与驱动报告。运动边缘梳齿也可能只是两个时刻被拼成一帧。先排除掉场、重复帧和播放器去隔行设置，再修改采集配置。

## 技术资料与延伸阅读

- [Linux V4L2 · Field Order](https://docs.kernel.org/userspace-api/media/v4l/field-order.html)
- [Rockchip BT.656 / BT.1120 TX：时序、引脚映射与 Linux 显示配置](/zh/articles/039-rockchip-bt656-bt1120/)
