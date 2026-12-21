---
title: 同样录 10 秒 24 位音频，为什么两个 PCM 文件差 960 KB？
description: 在 RK3308 音频板上分别计算采样值、内存中的样本容器和 I²S 线上时隙，定位录音文件大小差异。
excerpt: 在 RK3308 音频板上分别计算采样值、内存中的样本容器和 I²S 线上时隙，定位录音文件大小差异。
translation_key: alsa-s24-3le-recording-size-i2s-slots
slug: alsa-s24-3le-recording-size-i2s-slots
lang: zh
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- RK3308
- ALSA
- I2S
image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image_alt: 48 kHz 双声道十秒录音的文件大小由样本存储宽度决定。
---

## 先明确文件里装的是什么

取 48 kHz 双声道、连续 10 秒且没有文件头的交织 PCM。每个声道有 480,000 个样本。ALSA 的 S24_3LE 用三个字节紧密存放一个样本；S24_LE 将 24 个有效位放进四字节容器。两种表示都可以携带同样精度的声音。

## 把字节与时钟分开计算

前一种得到 2,880,000 字节，后一种得到 3,840,000 字节，相差 960,000 字节。若硬件每帧使用两个 32 位时隙，48 kHz 的 LRCLK 对应 3.072 MHz 的 BCLK。只改变应用侧文件打包方式，无法据此推断引脚时钟已经改变。

![48 kHz 双声道十秒录音的文件大小由样本存储宽度决定。](/assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp)

*48 kHz 双声道十秒录音的文件大小由样本存储宽度决定。*

```text
48000 × 2 × 10 = 960000 samples
S24_3LE     960000 × 3 B = 2880000 B
S24_LE      960000 × 4 B = 3840000 B
BCLK        48000 × 2 slots × 32 bits = 3072000 Hz
```

## 在 P2 Pro 录音时核验

记录真实使用的 PCM 设备、协商后的格式、声道和采样率。插件可能在应用与硬件之间转换格式。比较文件时用原始字节数，WAV 文件需先扣除容器开销。若录音长度也不对，再查实际帧数和丢帧，避免误用三字节步长去读取四字节样本。

已打开硬件采集流时，可读取相应的 `/proc/asound/card*/pcm*c/sub*/hw_params`，和应用请求的格式对照。先按卡号与子设备定位活动流；关闭的流不会给出这次录音的有效配置。

**怎样用一个 1 秒短样本先验证录音脚本？**

设为 48 kHz、双声道，保存整整 48,000 帧裸 PCM。每样本 3 字节时应得到 288,000 字节，4 字节容器时应得到 384,000 字节。比较文件前先确认保存的是裸数据；WAV 容器应比较 data 区段的长度。

## 技术依据与延伸阅读

- [ALSA · PCM formats](https://www.alsa-project.org/alsa-doc/alsa-lib/group___p_c_m.html)
- [ASoC · Digital audio interfaces](https://docs.kernel.org/sound/soc/dai.html)
- [ArmSoM · P2 Pro](https://docs.armsom.org/armsom-p2pro)
- [Linux · ALSA proc files](https://docs.kernel.org/sound/designs/procfile.html)
- [RK730 时钟与音频路径：PLL、I2S、侧音和 I2C 地址](/zh/articles/rk730-clocks-audio-i2c/)
