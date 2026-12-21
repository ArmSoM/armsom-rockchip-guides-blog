---
title: 香橙派 HDMI 有声、耳机口无声，如何查 Linux 音频路由？
description: HDMI 音频与板载模拟输出往往是不同的声卡或端口。
excerpt: HDMI 音频与板载模拟输出往往是不同的声卡或端口。播放器能发出声音，不代表声音正送往耳机插孔。排查 Orange Pi 或 ArmSoM 的现场终端时，应先确认目标板有对应模拟输出，再记录默认播放路径。
translation_key: orange-pi-hdmi-analog-audio-routing
slug: orange-pi-hdmi-analog-audio-routing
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

播放器能发出声音，不代表声音正送往耳机插孔。排查 Orange Pi 或 ArmSoM 的现场终端时，应先确认目标板有对应模拟输出，再记录默认播放路径。

## 定位应用实际使用的端口

用 aplay -l 盘点硬件 PCM，若系统使用 PipeWire，再查看 wpctl status 中的默认设备及应用流向。直接访问 ALSA 硬件与经桌面音频服务播放可能产生不同结果，要明确测试走的是哪条路径。

## 分开测试硬件和策略

用低音量的已知测试音分别指定 HDMI 和模拟输出，检查混音开关、插孔检测与音量。若指定端口有声而默认播放无声，应调整默认路由或应用配置。两条硬件路径都失败时，回查驱动和镜像。

## 交付前做热插拔

开机时插 HDMI、运行后拔 HDMI、插耳机再拔出各试一次。记录期望的输出优先级，特别是无人值守广告屏，避免现场人员插入显示器后扬声器突然静音。

## 查看声卡及桌面音频路由

~~~sh
aplay -l
wpctl status
~~~

wpctl 适用于使用 PipeWire 与 WirePlumber 的系统。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [ALSA 项目命令行音频工具](https://github.com/alsa-project/alsa-utils)
- [Orange Pi 5 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## 相关问题

- [香橙派蓝牙耳机播放清楚，打开麦克风后音质为什么变了？](/zh/articles/orange-pi-bluetooth-audio-profile-switch/)
- [FriendlyELEC NanoPC-T6 与 ArmSoM Sige7 做会议终端，先验哪几路信号？](/zh/articles/friendlyelec-nanopc-t6-meeting-terminal/)
