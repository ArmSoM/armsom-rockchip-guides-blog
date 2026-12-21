---
title: "ArmSoM P2 Pro 多麦克风录音，怎样确认 ALSA 每个声道接了哪颗麦？"
description: "在 RK3308B-S 音频开发板上，用 ALSA 硬件采集、逐麦刺激和逐声道电平检查，建立阵列接线与 WAV 声道的对应表。"
excerpt: "在 RK3308B-S 音频开发板上，用 ALSA 硬件采集、逐麦刺激和逐声道电平检查，建立阵列接线与 WAV 声道的对应表。"
translation_key: "p2pro-alsa-input-channel-map"
slug: "p2pro-alsa-input-channel-map"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: ["P2pro"]
tags: ["P2 Pro", "RK3308B-S", "ALSA", "音频"]
image: "/assets/rk3308bs/p2pro-layout.webp"
social_image: "/assets/rk3308bs/p2pro-layout.webp"
social_image_alt: "ArmSoM P2 Pro 的板卡布局与接口位置"
---

P2 Pro 的音频排针给阵列开发留出了多路麦克风输入。做波束成形或方向判断前，要先知道 WAV 文件里第 1、2、3 声道分别来自哪颗麦。即使每一路都“有声音”，接线顺序或声道映射错了，后面的算法也可能把声源判到另一侧。[P2 Pro 排针与音频接口](https://docs.armsom.org/armsom-p2pro)

![ArmSoM P2 Pro 的板卡布局与接口位置](/assets/rk3308bs/p2pro-layout.webp)

## 先让 ALSA 告诉你能录什么

在目标镜像上运行 `arecord -l`，找到板载采集设备；USB 声卡可能也在那里。以下示例假设目标设备是 `hw:0,0`，实际请替换。第二条用于查看硬件约束，即使请求的格式最终没有协商成功，也要先读打印出来的参数。

```bash
arecord -l
arecord -D hw:0,0 --dump-hw-params -d 1 -t raw /dev/null
```

记下通道数、采样率和样本格式。仅当设备接受该组合时，可以用 `arecord -D hw:0,0 -c 4 -r 48000 -f S16_LE -d 10 take.wav` 录一段四通道样本。若接口要求以更多声道打开，则按硬件要求采集，分析时选取接了麦克风的那几路。每次换文件名保留原始录音。[ALSA arecord 源码与手册](https://github.com/alsa-project/alsa-utils/tree/master/aplay)

## 一次只靠近一颗麦，交付一张映射表

给物理位置标 A、B、C、D。保持增益和声源音量固定，先录静音底噪，再将同一声源依次靠近 A 至 D，分别记下时间段。用支持多轨的编辑器拆看各声道，比较每段相对各自底噪的增幅。房间有串音，邻近声道也会有波形，判定要看相对变化和多次重复。

| 测试结果 | 优先检查 |
| --- | --- |
| A 段总是 WAV 的第 3 声道最强 | 记录 A → 3，再交换 A/B 的激励顺序复测 |
| 所有段都只有同一个声道变化 | 检查硬件采集设备、混音路径及实际接线 |
| 两路波形几乎逐样本相同 | 检查单声道复制、插件重混和录音程序的声道选择 |
| 某一路持续削顶或只有底噪 | 检查该输入增益、供电和麦克风连接 |

这张表要随板卡版本、线束编号和声卡配置一起保存。逐麦确认可以验证接线顺序；阵列算法若依赖极性或通道间相位，还要用共同声源和适当参考做下一轮测量。[P2 Pro 语音项目指南](/zh/articles/p2pro-voice-audio-applications/)
