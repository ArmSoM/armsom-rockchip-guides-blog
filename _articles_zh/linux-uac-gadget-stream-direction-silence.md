---
title: USB 声卡能识别却没有声音，先看 UAC 的 IN 和 OUT
description: 用 Sige5 作 Linux 主机调试 USB 音频设备时，主机播放为什么触发设备端的录音路径？先把数据方向统一到 USB 主机视角。
excerpt: 用 Sige5 作 Linux 主机调试 USB 音频设备时，主机播放为什么触发设备端的录音路径？先把数据方向统一到 USB 主机视角。
translation_key: linux-uac-gadget-stream-direction-silence
slug: linux-uac-gadget-stream-direction-silence
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige5
tags:
- USB Audio
- UAC
- ALSA
image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image_alt: UAC 方向以主机为准，主机播放对应设备侧接收。
---

## 沿着音频样本走一遍

主机播放走 OUT，设备侧先从 USB 取得数据，再送到本地播放端。主机录音走 IN，设备侧采集麦克风并送入 USB。瑞芯微 RV1126/RV1109 的 Linux 4.19 示例中，前一种路径名为 `UAC_STREAM_RECORD`。其他 BSP 的日志命名可能不同。

## 分开测试两个方向

在主机列出播放和录音设备，两个列表的卡号和设备号要分别核对。用低音量的 48 kHz 双声道测试文件播放，随后单独录制五秒，使用新的输出文件名。示例假设设备支持该格式和双声道采集。若硬件只支持单声道，按实际参数调整。

```bash
aplay -l
arecord -l
aplay -D hw:1,0 probe-48k-stereo.wav
arecord -D hw:1,0 -f S16_LE -r 48000 -c 2 -d 5 -t wav uac-test.wav
```

![UAC 方向以主机为准，主机播放对应设备侧接收。](/assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp)

*UAC 方向以主机为准，主机播放对应设备侧接收。*

## 事件到了，样本到了吗？

对照设备端 `STREAM_DIRECTION` 和 `STREAM_STATE` 的开关时间，确认采样率、通道数和位宽。OUT 已开启却无声时，检查 USB 读出的样本是否非零及扬声器路由。IN 有事件却全静音时，先在 USB 之前监听本地麦克风路径。

在 48 kHz、双声道、每样本 16 位的条件下，录制 5 秒应得到 960000 字节 PCM 载荷。WAV 文件还含文件头。长度正常仍可能全是零值，需再核对电平和试听结果。

**能枚举就代表双向都支持吗？**

有的设备只提供麦克风。先确认主机两张列表各有哪些端点，再排查缺失的那一路。

## 技术资料与延伸阅读

- Rockchip Linux UAC App 开发指南 V1.1.0 · RK-KF-YF-527 · 第 4–9、17、20–21 页
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 硬件文档](https://docs.armsom.org/armsom-sige5)
- [Rockchip USB Gadget UAC：音频配置、测试与完整设备描述符](/zh/articles/163-rockchip-usb-gadget-uac/)
- [ALSA · aplay / arecord](https://manpages.debian.org/bookworm/alsa-utils/aplay.1.en.html)
