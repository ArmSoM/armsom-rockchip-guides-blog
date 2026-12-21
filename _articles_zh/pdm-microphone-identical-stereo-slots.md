---
title: PDM 双麦录音左右完全相同，怎样判断另一颗麦克风在工作？
description: 在 P2 Pro 外接音频前端的验证中，双通道 WAV 文件只能证明录音程序拿到了两个通道。要确认两颗麦都在工作，可以做两次近场激励，再查共享数据线。
excerpt: 在 P2 Pro 外接音频前端的验证中，双通道 WAV 文件只能证明录音程序拿到了两个通道。要确认两颗麦都在工作，可以做两次近场激励，再查共享数据线。
translation_key: pdm-microphone-identical-stereo-slots
slug: pdm-microphone-identical-stereo-slots
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- PDM
- P2 Pro
- SDI
image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image_alt: 示意两个麦克风轮流驱动数据线，Z 表示高阻。
---

## 先排除软件复制

选用支持的原始双通道采集路径，绕过混音、单声道复制和处理算法。依次把小音箱靠近 A、B，记录两段非静音音频。看左右能量差是否随位置反转，同时比较每帧样本。静音段样本相同没有判别力。

下例读取 `stereo.wav` 前 5 秒的 16 位双声道 PCM，统计去掉双零帧后左右完全相等的帧数。分母为零时请重新录制。

```python
import wave
from struct import iter_unpack

with wave.open("stereo.wav", "rb") as w:
    if (w.getnchannels(), w.getsampwidth()) != (2, 2):
        raise ValueError("16-bit PCM stereo WAV required")
    data = w.readframes(w.getframerate() * 5)
pairs = list(iter_unpack("<hh", data))
active = [(a, b) for a, b in pairs if a or b]
print("L == R", sum(a == b for a, b in active), "/", len(active))
```

## 为什么空通道也能有信号

两颗麦共用 DATA 时，按器件时序设置相反的 L/R 选择，在各自时隙驱动总线。若只装一颗或另一颗虚焊，释放后的高阻线上可能暂时保持前一个电平，接收端会在另一个时隙采到相同的位。

![示意两个麦克风轮流驱动数据线，Z 表示高阻。](/assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp)

*示意两个麦克风轮流驱动数据线，Z 表示高阻。*

## 从时隙追到器件

对照麦克风手册确认时钟边沿和数据有效区，比较良板与异常板的 CLK、DATA、选择脚和焊点。资料提到用 2.2 kΩ 放电辅助工厂测试。先核算驱动能力和时序余量，再在样板上评估该负载。

例如，两次靠近不同麦克风都显示 120000 / 120000 时，可以在进入应用前再采一份。若原始通道已经不同，先查应用路由。若原始通道也完全一致，再去确认第二颗器件是否在驱动 DATA。少量样本相等不能用来判定虚焊。

**两路有差异但左右反了怎么办？**

核对通道映射。指南中 `LR_CH_EX` 会影响所有 SDI 路径。多麦板只错一对时，先列出每个物理位置对应的采集序号。

## 技术资料与延伸阅读

- Rockchip PDM 接口硬件应用指南 V1.1 · 第 5–6 页 · 资料标注为正在修改，设计定版前请复核器件规格和最新修订。
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro 硬件文档](https://docs.armsom.org/armsom-p2pro)
- [RK3308 麦克风阵列：模拟输入、I2S、PDM 与回采](/zh/articles/rk3308-audio-array-hardware-design/)
