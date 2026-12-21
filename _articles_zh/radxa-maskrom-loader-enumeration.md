---
title: Radxa ROCK 5B 无法从卡启动，怎样区分 Maskrom 和 Loader？
description: 恢复模式用于主机与启动链通信。
excerpt: 恢复模式用于主机与启动链通信。Maskrom 与 Loader 是不同阶段，主机工具中的状态比“板上灯亮了”更有判断力。处理自有 ROCK 5B 时，先记录现状和要保留的数据，再选择官方恢复流程。
translation_key: radxa-maskrom-loader-enumeration
slug: radxa-maskrom-loader-enumeration
lang: zh
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Maskrom 与 Loader 是不同阶段，主机工具中的状态比“板上灯亮了”更有判断力。处理自有 ROCK 5B 时，先记录现状和要保留的数据，再选择官方恢复流程。

## 先做只读识别

按该板手册确认数据口、可传数据的线、供电顺序和对应按钮。观察主机设备列表与官方工具报告的状态，不急于写存储。若主机完全没看到设备，优先排查端口、线缆、连接顺序和主机驱动。

## 用观察区分下一步

主机已经识别 Loader，一般说明已有一段可通信的加载程序。进入 Maskrom 则意味着处于更早阶段，需要使用与目标芯片、板卡匹配的加载组件。恢复介质和要保留的业务介质应在操作前明确区分。

## 给工位留下判断依据

记录板上丝印、使用的数据口照片、主机工具版本和识别状态。针对其他 Rockchip 设备保留同一张记录表，进入方式和文件则使用各板官方说明，避免把调试操作固化成通用按键顺序。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 官方 Maskrom 恢复说明](https://docs.radxa.com/en/rock5/rock5b/low-level-dev/install-os/rkdevtool_maskrom)
- [Rockchip 启动固件与工具](https://github.com/rockchip-linux/rkbin)

## 相关问题

- [Rockchip 新镜像卡在启动标志，怎样从串口判断该查哪一段？](/zh/articles/rockchip-bootchain-stage-evidence/)
- [Radxa 串口日志全是乱码，怎样分清波特率、电平和控制台？](/zh/articles/radxa-debug-uart-garbled-text/)
