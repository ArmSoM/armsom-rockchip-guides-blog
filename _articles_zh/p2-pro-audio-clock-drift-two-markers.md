---
title: ArmSoM P2 Pro 双路录音逐渐错位，怎样用两个标记算出时钟漂移？
description: 两段录音开始时就相差 50 ms，过一分钟又多差了 3 ms。这两部分要分开处理。用两个共同的声音标记量间隔，可以抵消固定的启动偏移。
excerpt: 两段录音开始时就相差 50 ms，过一分钟又多差了 3 ms。这两部分要分开处理。用两个共同的声音标记量间隔，可以抵消固定的启动偏移。
translation_key: p2-pro-audio-clock-drift-two-markers
slug: p2-pro-audio-clock-drift-two-markers
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- P2 Pro
- RK3308
- ALSA
image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image_alt: 首标记对齐后，B 在第二个标记处比 A 多 144 帧。
---

## 同一个声源，两次短音

把 P2 Pro 的采集路径记为 A，独立 USB 录音设备记为 B。两路都设为 48 kHz，麦克风与声源位置保持不变。间隔约一分钟播放两次清晰的短音，在每条波形上用同一规则标出两个起点。立体声的左右样本合计一帧。

## 先各自相减，再跨设备比较

示例中 A 的标记在第 4,800 和 2,884,800 帧，B 在第 7,200 和 2,887,344 帧。两路首标记差 2,400 帧。比较各自间隔后，B 比 A 多了 144 帧。按 48 kHz 折合 3 ms，以 A 为参考，相对偏差为 +50 ppm。

![首标记对齐后，B 在第二个标记处比 A 多 144 帧。](/assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp)

*首标记对齐后，B 在第二个标记处比 A 多 144 帧。*

```python
rate = 48_000
a = 2_884_800 - 4_800
b = 2_887_344 - 7_200
delta = b - a
print(delta)                    # 144
print(delta * 1_000 / rate)     # 3.0 ms
print(delta * 1_000_000 / a)    # 50.0 ppm
```

## 加一个中间标记做复核

在第 30 秒附近再放一次短音。若累计差接近 72 帧，和均匀漂移相符。若误差突然跳变，检查 ALSA 的 `xrun` 记录、丢帧和重连时间。对齐起点只能修正固定偏移。

按这个示例推算，如果相对偏差持续不变，10 分钟后会再累积约 30 ms 的错位。把录音延长到 10 分钟再测一次，可以检验短时估算是否适用于实际会话。

**能据此判定 USB 晶振偏快吗？**

只能说明 B 的记录帧数相对 A 更多。PipeWire 等服务可能已做重采样。要分析硬件时钟，先记录实际采集路径、转换环节和参考时基。

## 技术资料与延伸阅读

- [ArmSoM P2 Pro · 产品页](https://www.armsom.org/p2pro) · [硬件文档](https://docs.armsom.org/armsom-p2pro)
- [ArmSoM P2 Pro：从麦克风采集到语音交互与网络音频](/zh/articles/p2pro-voice-audio-applications/)
- [ALSA · PCM](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)
- [PipeWire · Clock and resampling](https://docs.pipewire.org/page_man_pipewire-props_7.html)
