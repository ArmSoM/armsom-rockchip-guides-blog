---
title: 香橙派蓝牙耳机播放清楚，打开麦克风后音质为什么变了？
description: 一副蓝牙耳机用于音乐播放和双向语音时，系统可能选择不同的音频 profile。
excerpt: 一副蓝牙耳机用于音乐播放和双向语音时，系统可能选择不同的音频 profile。看到音质变化，先检查启用麦克风前后选择的模式，再研究 Orange Pi 或 ArmSoM 端的编码和音频服务。单纯调大采样率未必改变无线链路。
translation_key: orange-pi-bluetooth-audio-profile-switch
slug: orange-pi-bluetooth-audio-profile-switch
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- 香橙派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

看到音质变化，先检查启用麦克风前后选择的模式，再研究 Orange Pi 或 ArmSoM 端的编码和音频服务。单纯调大采样率未必改变无线链路。

## 让变化发生在可控时刻

先只播放本地音乐，记下输出设备和所选 profile，再启动需要麦克风的程序。观察是否从高质量单向播放切为通话模式。若音质变化与切换同步，继续查耳机和本机音频栈共同支持的配置。

## 排除另外两条路径

用有线或 USB 音频设备做同一录放测试，核对应用是否自行降低了采样率。若只有无线端间歇爆音，再排查射频干扰、距离和播放缓冲。持续的频带变窄与断续卡顿应分开记录。

## 按用途交付

背景音乐终端可以固定使用播放路径。需要双向语音的终端，应在实际通话模式下验收人声清晰度、回声与延时。把支持的耳机型号及模式写清楚，便于售后复现。

## 在安装 PipeWire 的系统查看耳机连接状态

~~~sh
wpctl status
bluetoothctl show
~~~

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Orange Pi 5B 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [BlueZ 官方蓝牙协议栈](https://github.com/bluez/bluez)

## 相关问题

- [树莓派 USB 麦克风阵列换到 ArmSoM，怎样确认左右声道没接反？](/zh/articles/pi-usb-audio-alsa-channel-map/)
- [香橙派 HDMI 有声、耳机口无声，如何查 Linux 音频路由？](/zh/articles/orange-pi-hdmi-analog-audio-routing/)
