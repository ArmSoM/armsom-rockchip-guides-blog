---
title: 树莓派 USB 麦克风阵列换到 ArmSoM，怎样确认左右声道没接反？
description: 音频程序成功录下一个 WAV，只能说明有数据进入。
excerpt: 音频程序成功录下一个 WAV，只能说明有数据进入。对会议终端和声源定位，通道顺序、采样率和增益会影响后续算法。移植树莓派项目时，应先保留原始多通道样本，再启用降噪或自动增益。
translation_key: pi-usb-audio-alsa-channel-map
slug: pi-usb-audio-alsa-channel-map
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- 树莓派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

对会议终端和声源定位，通道顺序、采样率和增益会影响后续算法。移植树莓派项目时，应先保留原始多通道样本，再启用降噪或自动增益。

## 固定采样条件

用 arecord -l 找到采集设备，按声卡实际支持的格式、通道数和采样率录制短样本。优先采用明确的设备名，并记录硬件支持的参数。自动格式转换可能使表面配置与硬件端实际格式不同。

## 逐个麦克风标定

按印刷位置给麦克风编号，在同等距离依次轻声读出编号，中间留短暂停顿。把多通道波形并排查看，记录每个时间段哪一路幅度最大。阵列有串音是正常现象，关键在于主响应的位置是否一致。

## 把映射交给算法

将物理位置、ALSA 通道索引、增益及板卡版本写入配置。同一套方向估计算法换板后出现镜像结果时，先用这段标定音频检查声道映射，再重新训练或调整算法。

## 列出录音硬件与可用 PCM 名称

~~~sh
arecord -l
arecord -L
~~~

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [ALSA 项目命令行音频工具](https://github.com/alsa-project/alsa-utils)
- [Raspberry Pi 硬件与系统配置](https://www.raspberrypi.com/documentation/computers/configuration.html)

## 相关问题

- [香橙派蓝牙耳机播放清楚，打开麦克风后音质为什么变了？](/zh/articles/orange-pi-bluetooth-audio-profile-switch/)
- [FriendlyELEC NanoPC-T6 与 ArmSoM Sige7 做会议终端，先验哪几路信号？](/zh/articles/friendlyelec-nanopc-t6-meeting-terminal/)
