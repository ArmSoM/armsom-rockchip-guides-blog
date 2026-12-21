---
title: FriendlyELEC NanoPC-T6 与 ArmSoM Sige7 做会议终端，先验哪几路信号？
description: 会议终端往往既要采集电脑画面，又要输出到显示器，还要把麦克风声音与画面对齐。
excerpt: 会议终端往往既要采集电脑画面，又要输出到显示器，还要把麦克风声音与画面对齐。评估 NanoPC-T6 与 Sige7 时，把输入、显示、采音和网络分成四条路径，再按各自板卡手册核对连接器和系统支持。
translation_key: friendlyelec-nanopc-t6-meeting-terminal
slug: friendlyelec-nanopc-t6-meeting-terminal
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- 友善之臂
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

评估 NanoPC-T6 与 Sige7 时，把输入、显示、采音和网络分成四条路径，再按各自板卡手册核对连接器和系统支持。

## 先画方向明确的接线图

显示输出与视频输入在外观上可能相近，需标出 TX、RX 和使用的驱动。USB 摄像头还要标记采集分辨率、USB 总线位置与麦克风来源。若视频从 HDMI 来、音频从 USB 来，将形成两个时钟域。

## 用拍手或场记板验同步

在画面中敲击能发声的物体，比较波形峰值和画面接触时刻。先记录开场偏差，再在较长会议结束时重复。固定偏移可由缓冲处理，逐渐增大的偏差更像时钟漂移。

## 给最终配置定标准

把接入电脑到首屏的时间、音画偏差、拔线重接和网络恢复写入同一张验收表。两块板都跑同一套会议动作，才有依据选定连接器布局与软件栈更合适的方案。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPC-T6 手册](https://wiki.friendlyelec.com/wiki/index.php/NanoPC-T6)
- [Rockchip HDMI IN CameraHAL3 完整指南：RK628D 桥接、配置与调试](https://blog.armsom.org/zh/articles/069-rockchip-hdmi-in-camerahal3/)

## 相关问题

- [香橙派 5 Plus 的 HDMI 输入怎样接采集源？先分清 RX 和 TX](/zh/articles/orange-pi-5-plus-hdmi-rx-capture/)
- [树莓派 USB 麦克风阵列换到 ArmSoM，怎样确认左右声道没接反？](/zh/articles/pi-usb-audio-alsa-channel-map/)
