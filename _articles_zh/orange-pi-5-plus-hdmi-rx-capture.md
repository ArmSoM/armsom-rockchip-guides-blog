---
title: 香橙派 5 Plus 的 HDMI 输入怎样接采集源？先分清 RX 和 TX
description: 把笔记本接到开发板的 HDMI 输出，两端都在发送，自然不会生成采集图像。
excerpt: 把笔记本接到开发板的 HDMI 输出，两端都在发送，自然不会生成采集图像。使用 Orange Pi 5 Plus 做会议采集，第一步是从板图识别 HDMI 输入。换用其他 Rockchip 板时，也必须核对该型号是否实际引出了接收端。
translation_key: orange-pi-5-plus-hdmi-rx-capture
slug: orange-pi-5-plus-hdmi-rx-capture
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- 香橙派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

使用 Orange Pi 5 Plus 做会议采集，第一步是从板图识别 HDMI 输入。换用其他 Rockchip 板时，也必须核对该型号是否实际引出了接收端。

## 从可控信号源开始

选择能输出固定时序的自有测试源，先用普通显示器确认线缆和信号。再接开发板的 RX 口，检查目标镜像是否枚举采集设备，以及驱动报告的输入时序。采集节点编号可能随系统改变。

## 从接收端锁定到应用出帧

先验证接收端锁定输入，再选择驱动支持的采集格式保存少量帧。源输出 4K、应用要求 1080p 时，需要弄清缩放在哪个环节发生。对于受内容保护的商业信号，使用合规的授权播放设备，工程测试用自有测试图。

## 现场应记录什么

保留来源设备、输出模式、线长、驱动检测结果和应用采集格式。若会议室更换笔记本后出现黑屏，就能区分源端切换模式、接收端失锁和应用配置变化。

## HDMI 采集先确认三个状态

| 阶段 | 证据 | 下一步 |
| --- | --- | --- |
| 信号源输出 | 参考显示器显示测试图 | 接收端选对 RX 口 |
| 接收端锁定 | 驱动识别输入时序 | 选择受支持的采集格式 |
| 应用获取帧 | 测试图可以保存 | 再加入缩放或编码 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Orange Pi 5 Plus 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Rockchip HDMI IN CameraHAL3 完整指南：RK628D 桥接、配置与调试](https://blog.armsom.org/zh/articles/069-rockchip-hdmi-in-camerahal3/)
- [Orange Pi 5 Plus 的板级设备树](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## 相关问题

- [FriendlyELEC NanoPC-T6 与 ArmSoM Sige7 做会议终端，先验哪几路信号？](/zh/articles/friendlyelec-nanopc-t6-meeting-terminal/)
- [Rockchip Android 播放器有声音没画面，怎样验证 MediaCodec 输出？](/zh/articles/rockchip-android-mediacodec-output-surface/)
