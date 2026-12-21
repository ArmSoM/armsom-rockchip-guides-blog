---
title: Radxa 串口日志全是乱码，怎样分清波特率、电平和控制台？
description: 看得到连续字符，说明主机收到了一些信号，却不能证明接对了 UART。
excerpt: 看得到连续字符，说明主机收到了一些信号，却不能证明接对了 UART。使用 ROCK 5B 或 ArmSoM 调试口前，先从对应版本文档确认针脚、逻辑电平和推荐波特率。常见串口默认值未必适用于当前板和启动阶段。
translation_key: radxa-debug-uart-garbled-text
slug: radxa-debug-uart-garbled-text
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

使用 ROCK 5B 或 ArmSoM 调试口前，先从对应版本文档确认针脚、逻辑电平和推荐波特率。常见串口默认值未必适用于当前板和启动阶段。

## 建立最小连接

以合适逻辑电平的 USB 转 TTL 适配器连接地线和接收路径，先观察板端输出，按文档核对 TX 与 RX 的方向。板端独立供电时，不应随意并接适配器供电脚。传统 RS-232 电平也不能直接连接 TTL 调试口。

## 比较乱码发生的阶段

从上电开始记录。如果早期引导可读而 Linux 阶段乱码或静默，分别核对内核控制台配置与当前终端参数。若全程都乱码，换一条短线及已知可用的适配器做对照，确认适配器支持目标速率。

## 建立可靠的维修记录

保存第一次出现的可读标识、终端参数、接线照片及板卡修订号。之后出现真正的启动故障时，维修人员就能先复现通信链路，再判断软件问题。

## 串口现象的分流表

| 观察 | 下一项核对 |
| --- | --- |
| 全程没有字符 | 针脚方向、接地、电平与供电 |
| 上电即持续乱码 | 端口、电平与速率 |
| 早期可读后来静默 | 内核 console 和接管阶段 |
| 能看日志但发不进去 | 主机 TX 与板端 RX 回路 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 系列硬件接口](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Radxa ROCK 5B 系列说明](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)

## 相关问题

- [Rockchip 新镜像卡在启动标志，怎样从串口判断该查哪一段？](/zh/articles/rockchip-bootchain-stage-evidence/)
- [Radxa ROCK 5B 无法从卡启动，怎样区分 Maskrom 和 Loader？](/zh/articles/radxa-maskrom-loader-enumeration/)
