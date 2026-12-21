---
title: Radxa ZERO 3W 移动采集器切换 Wi-Fi，断流时间怎样测？
description: 两个接入点使用同一网络名，并不保证移动设备在两个房间之间无感切换。
excerpt: 两个接入点使用同一网络名，并不保证移动设备在两个房间之间无感切换。对 ZERO 3W 或配无线模块的 ArmSoM 采集器，应用层关心的是有多久没有可用数据，以及恢复后会不会重复上传。
translation_key: radxa-zero3w-wifi-roam-loss-window
slug: radxa-zero3w-wifi-roam-loss-window
lang: zh
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

对 ZERO 3W 或配无线模块的 ArmSoM 采集器，应用层关心的是有多久没有可用数据，以及恢复后会不会重复上传。

## 先定位切换发生在哪里

沿固定路线移动，记录客户端连接的接入点标识、信号变化、获取地址和应用重连的时刻。若无线链路已恢复、业务还等很久，继续检查应用退避、DNS 及会话恢复，而非马上增加接入点功率。

## 设计可比的样本

用相同终端姿态、行走速度、接入点配置与数据频率，两个方向各走数次。对比最长断流、典型断流和数据缺口。仅看 ping 成功率会把短时集中丢包平均掉，不能代表一次实际业务中断。

## 将结果变成缓存大小

例如每秒采集 10 条、需覆盖 15 秒断流，至少预留 150 条记录，再加重连与重试余量。这是容量示例。最终配置应根据现场测得的最长断流及容忍范围决定。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Radxa ZERO 3 系列硬件接口](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux Wireless 的 iw 使用文档](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## 相关问题

- [香橙派 5B 裸板 Wi-Fi 正常，装进金属机箱后掉线怎么查？](/zh/articles/orange-pi-5b-wifi-cabinet-antenna/)
- [Radxa ZERO 3E 与 3W，离线采集终端该选有线还是无线？](/zh/articles/radxa-zero-3e-3w-field-network/)
