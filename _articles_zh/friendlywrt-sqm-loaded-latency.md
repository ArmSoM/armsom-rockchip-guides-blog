---
title: FriendlyWrt 开 SQM 后测速降低，语音为什么反而更稳？
description: 当上传队列堆满，持续吞吐很高也可能让语音包等待太久。
excerpt: 当上传队列堆满，持续吞吐很高也可能让语音包等待太久。SQM 的目标之一是控制负载下的排队延时。评估 NanoPi 网关是否值得启用它，需要同时测空载和满载延时，以及整机 CPU 是否还能承担整形工作。
translation_key: friendlywrt-sqm-loaded-latency
slug: friendlywrt-sqm-loaded-latency
lang: zh
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- 友善之臂
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

SQM 的目标之一是控制负载下的排队延时。评估 NanoPi 网关是否值得启用它，需要同时测空载和满载延时，以及整机 CPU 是否还能承担整形工作。

## 固定测量路径

选自己可控的测试端点，记录无背景传输时的往返延时，再分别制造上传与下载负载。以相同端点和速率重复，比较延时分布、抖动与语音体验。只看一次外部测速排名，很难排除远端拥塞。

## 从实测速率设起点

按所用 SQM 文档和线路类型设置整形速率，留意协议开销，逐步调整。若上传瓶颈位于运营商侧，整形位置和速率会影响能否把队列移到本地可控位置。CPU 饱和时也会形成新的瓶颈。

## 用用户需求定配置

视频会议的项目可能愿意牺牲少量峰值带宽换低延时。夜间备份则更重视完成时间。保留两种状态的基线数据和具体队列设置，之后更换 NanoPi 或 ArmSoM 硬件仍能公平复测。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [OpenWrt 智能队列管理](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm)
- [FriendlyELEC NanoPi R6S 手册](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [SQM Scripts 官方项目](https://github.com/tohojo/sqm-scripts)

## 相关问题

- [友善 NanoPi 双 WAN 切换，拔网线通过了还要测什么？](/zh/articles/nanopi-dual-wan-upstream-health/)
- [友善 NanoPi R4S 跑软路由再加监控，怎样判断内存够不够？](/zh/articles/friendlyelec-r4s-service-memory-sizing/)
