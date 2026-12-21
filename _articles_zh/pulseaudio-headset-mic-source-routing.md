---
title: 耳机有声，录音却还在用板载麦克风？从 ALSA 查到 PulseAudio
description: 耳机输出切换成功，只能说明播放路径通了。拿一副确认支持麦克风的耳麦，分别观察插孔检测、录音源和应用正在使用的流。
excerpt: 耳机输出切换成功，只能说明播放路径通了。拿一副确认支持麦克风的耳麦，分别观察插孔检测、录音源和应用正在使用的流。
translation_key: pulseaudio-headset-mic-source-routing
slug: pulseaudio-headset-mic-source-routing
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Sige7
tags:
- PulseAudio
- ALSA
- ES8388
image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image_alt: 从插孔事件追踪到应用录音流，三个观察点分别对应硬件、路由和客户端。
---

## 先做插拔对照

先确认板卡插座接出了麦克风触点，耳麦线序也匹配。用声卡列表找到模拟编解码器，把命令中的 0 换成它的卡号。拔出和插入各读一次。指南里的 ES8388 实例分别上报 Headphone Jack 和 Headset Mic Jack，其他驱动的控件名称可能不同。

## 找出正在录音的应用

保持录音运行，执行下方检查。`pactl info` 显示当前服务端，sources 列表给出可用录音源，`source-outputs` 列表第二列给出这条录音流使用的源编号。若名称以 `.monitor` 结尾，录到的可能是播放声。

```bash
cat /proc/asound/cards
amixer -c 0 contents | grep -i -A 3 jack
pactl info
pactl list short sources
pactl list short source-outputs
pactl list sources
```

![从插孔事件追踪到应用录音流，三个观察点分别对应硬件、路由和客户端。](/assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp)

*从插孔事件追踪到应用录音流，三个观察点分别对应硬件、路由和客户端。*

## 根据变化定位问题

只有耳机状态变化时，先查插座、耳麦和驱动检测能力。两项都变而没有相应输入端口时，检查声卡配置和 UCM 路由。若服务端为 PipeWire，还应核对会话管理器的选路规则。

在 Sige7 等平台上，同一声卡的两个麦克风也可能共用一个源。此时即使编号不变，pactl list sources 里的 Active Port 也可能已经切换。

**切换默认输入后为什么没用？**

已打开的录音流可能仍绑定旧源。停止再重新开始录音，核对源编号和活动端口，再分别靠近两个麦克风说话，回放验证。

## 技术资料与延伸阅读

- Rockchip PulseAudio 开发指南 V1.0.0 · RK-KF-YF-930 · 第 3–4、7、11–12 页
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)
- [Rockchip PulseAudio开发指南：UCM/UCM2与JACK检测](/zh/articles/181-rockchip-pulseaudio/)
- [PulseAudio · pactl](https://manpages.debian.org/trixie/pulseaudio-utils/pactl.1.en.html)
