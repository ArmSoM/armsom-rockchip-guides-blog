---
title: "ArmSoM AIM7 四路相机同时预览，怎样判断画面是否同步？"
description: "用同一可见事件、V4L2 时间戳和帧序号评估 AIM7 + AIM-IO 的跨相机时间差，区分预览、软件配对和硬件触发。"
excerpt: "用同一可见事件、V4L2 时间戳和帧序号评估 AIM7 + AIM-IO 的跨相机时间差，区分预览、软件配对和硬件触发。"
translation_key: "aim7-camera-frame-timestamps"
slug: "aim7-camera-frame-timestamps"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: ["AIM7"]
tags: ["AIM7", "RK3588", "V4L2", "相机同步"]
image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image_alt: "AIM7 与 AIM-IO 四路相机现场预览"
---

在 ArmSoM AIM7 + AIM-IO 的演示里，两颗 IMX219 和两颗 OV13850 可以同时显示四个视角。对巡检人员，四个窗口能分别看清工位可能就够了。对运动测量，同一个零件在左图与右图中必须对应接近的曝光时刻。这是两种不同的验收。[AIM7 板卡文档](https://docs.armsom.org/armsom-aim7)

![AIM7 与 AIM-IO 四路相机现场预览](/assets/armsom-aim7-four-camera-preview/demo-still.webp)

## 做一个四路都看得见的时间标记

将四个镜头朝向同一闪烁光源或清晰移动的目标。固定各路分辨率、曝光设置与采集帧率，同时保存四路原始帧和采集元数据。桌面拼图还经过显示刷新和应用排队，适合观察漏接或画面朝向，做时间测量要回到各路采集缓冲区。

每路记录帧序号、V4L2 时间戳、时间戳使用的时钟及来源标志。驱动可能在帧的不同时刻打标。只有确认各路时钟可比，才能直接相减；如果无法确认，先用共同可见事件找出对应帧，并把结果写成帧数范围。[Linux V4L2 缓冲区时间戳定义](https://docs.kernel.org/userspace-api/media/v4l/buffer.html)

## 算一遍项目能接受的误差

以传送带为例，物体每秒移动 0.5 米，两路曝光相差 20 毫秒时，物体已移动约 10 毫米。这是速度乘以时间的计算示例。把项目自己的速度与可接受的位置误差代进去，就能给测试定出上限。若一组传感器运行在 15 fps，相邻帧约隔 67 毫秒，只靠选取最近帧，很难据此证明毫秒级同步。

## 决定下一步是改采集还是改硬件

| 观测结果 | 优先检查 |
| --- | --- |
| 某一路帧序号经常跳跃 | 该路缓冲区、采集线程和存储吞吐 |
| 固定场景下时间差持续漂移 | 各路时钟、标记位置和传感器帧周期 |
| 时间戳接近，运动边缘仍有偏差 | 曝光时间、滚动快门和镜头标定 |

产品若要求硬件同步，再向传感器与载板资料核实触发引脚、同步输入及驱动支持。四路预览演示提供了接线与软件起点，最终验收应写明采集模式、运动条件、时间差分布和最大可接受值。[ArmSoM 四路预览实录](/zh/articles/armsom-aim7-four-camera-preview/)
