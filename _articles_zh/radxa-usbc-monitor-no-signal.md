---
title: Radxa 接 USB-C 显示器没信号，怎么核对视频、供电和触控？
description: 一根 USB-C 线可能同时承载多项功能，也可能只支持其中几项。
excerpt: 一根 USB-C 线可能同时承载多项功能，也可能只支持其中几项。给 ROCK 系列或 ArmSoM 选便携屏，要分别确认板端这个口是否能输出视频、屏是否能接收对应模式、双方如何供电。不能只按接头外形下结论。
translation_key: radxa-usbc-monitor-no-signal
slug: radxa-usbc-monitor-no-signal
lang: zh
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

给 ROCK 系列或 ArmSoM 选便携屏，要分别确认板端这个口是否能输出视频、屏是否能接收对应模式、双方如何供电。不能只按接头外形下结论。

## 先做一张方向表

逐项填写视频源与接收端、供电端与受电端、USB 主机与外设。若屏支持 HDMI 作为备用输入，可先单独验证显示功能，再试 USB-C 视频。带触控的屏还需要可用的数据回传路径。

## 用已知线缆做控制实验

检查线缆明确支持的功能及目标分辨率。屏亮起背光只说明有电。USB 触摸事件出现也不能证明视频通道已建立。记录板端是否识别显示连接器、取得模式列表和成功显示测试图。

## 交付完整组合

把所用板端端口、屏型号、线缆、外部供电和验证时序放在产品配置表里。显示器增加 USB 集线器负载后再测一次，避免采购替换一个配件就改变整机供电条件。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 系列硬件接口](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Linux 内核 USB Type-C 接口](https://docs.kernel.org/driver-api/usb/typec.html)

## 相关问题

- [树莓派触屏终端改版，选 DSI 屏还是 HDMI 加 USB 触控？](/zh/articles/pi-dsi-hdmi-field-panel-choice/)
- [香橙派数字标牌换电视后字体模糊，怎样查 EDID 和实际输出模式？](/zh/articles/orange-pi-signage-edid-fallback/)
