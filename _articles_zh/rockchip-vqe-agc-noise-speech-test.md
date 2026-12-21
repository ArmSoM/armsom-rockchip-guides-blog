---
title: 语音停顿时底噪变大，怎样单独验证 Rockchip VQE 的 AGC？
description: 在 P2 Pro 语音原型上，近讲清楚，停顿时却听到风扇声逐渐升高。保存一份原始录音，就可以把自动增益的影响单独拿出来比较。
excerpt: 在 P2 Pro 语音原型上，近讲清楚，停顿时却听到风扇声逐渐升高。保存一份原始录音，就可以把自动增益的影响单独拿出来比较。
translation_key: rockchip-vqe-agc-noise-speech-test
slug: rockchip-vqe-agc-noise-speech-test
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- VQE
- AGC
- Audio
image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image_alt: 三段固定时间窗用于比较停顿噪声、近讲峰值和轻声清晰度。
---

## 让三次处理听到同一段声音

固定麦克风、风扇和模拟增益，录下 0 到 2 秒近讲、2 到 4 秒停顿、4 到 6 秒轻声的一段素材。先确认原始信号没有削顶。若当前 SDK 提供 VQE，在同一软件版本离线重放，保持降噪和回声消除参数相同。

## 只改一次最大增益

保留原始 raw.wav，导出当前设置的 agc-a.wav，再将 `max_gain` 降低 3 dB 导出 agc-b.wav。这个步长仅用于对照。先校正算法引入的时间偏移，保持文件电平，避免导出时自动归一化。下方命令读取停顿区间的 RMS 和峰值，再把区间换成轻声段。

```bash
for f in raw.wav agc-a.wav agc-b.wav; do
    printf '%s\n' "$f"
    ffmpeg -hide_banner -nostats -i "$f" \
      -af 'atrim=start=2:end=4,astats=reset=0' \
      -f null -
done
```

![三段固定时间窗用于比较停顿噪声、近讲峰值和轻声清晰度。](/assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp)

*三段固定时间窗用于比较停顿噪声、近讲峰值和轻声清晰度。*

## 把噪声和可懂度放在一起看

如果停顿底噪降低，但轻声首字也听不见，先恢复最大增益，单独检查噪声门 `fRth0` 和扩展区边界 `fRth1`。若只有句尾出现起伏，保持阈值不动，分别比较不同时间参数对包络的影响。

例如，停顿段 RMS 从 −48 降到 −51 dBFS，轻声段也从 −32 降到 −35 dBFS，两段电平差仍是 16 dB。此时只是整段变轻，单凭底噪数值还不能说人声更突出。

**配置了 `max_peak` 还会过载吗？**

该字段提供软限制，短促冲击可能越过设定值。检查原始波形和平顶样本，给模数转换和后续处理留余量。

## 技术资料与延伸阅读

- Rockchip 语音质量增强（VQE）算法介绍 V2.0.1 · RK-KF-SF-958 · 第 6、31–33 页
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro 硬件文档](https://docs.armsom.org/armsom-p2pro)
- [Rockchip VQE语音质量增强：模块、接口与完整参数](/zh/articles/178-rockchip-audio-vqe/)
- [FFmpeg · astats](https://ffmpeg.org/ffmpeg-filters.html#astats)
