---
title: 香橙派 5B 裸板 Wi-Fi 正常，装进金属机箱后掉线怎么查？
description: 金属外壳会改变天线周围环境，摆在工位上信号很好，不能代替整机验收。
excerpt: 金属外壳会改变天线周围环境，摆在工位上信号很好，不能代替整机验收。为 Orange Pi 5B 或带无线扩展的 ArmSoM 设计机箱时，先确认具体无线模组的天线接法，再把天线位置作为整机设计的一部分。
translation_key: orange-pi-5b-wifi-cabinet-antenna
slug: orange-pi-5b-wifi-cabinet-antenna
lang: zh
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- 香橙派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

为 Orange Pi 5B 或带无线扩展的 ArmSoM 设计机箱时，先确认具体无线模组的天线接法，再把天线位置作为整机设计的一部分。

## 做两组可比较的测试

固定接入点、频段、信道、距离和板卡姿态，在开盖与合盖状态分别记录信号、重试和持续传输表现。避免测试期间客户端自动换到另一个接入点。仅看 Wi-Fi 图标的格数容易漏掉大量重传。

## 用位置变化验证猜想

比较厂家允许的天线安装位置、远离高速线缆后的表现，以及外置天线方案。操作射频连接器前先断电，保持规定的天线数量和阻抗。线缆在合盖时被夹住也会造成间歇性故障。

## 让装配具备可复现性

将天线固定位置、线缆走向和合盖照片写入装配手册。在预期最弱的使用位置连续运行真实业务，记录断线、重连耗时和未上传数据量。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Orange Pi 5B 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Linux Wireless 的 iw 使用文档](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## 相关问题

- [Radxa ZERO 3W 移动采集器切换 Wi-Fi，断流时间怎样测？](/zh/articles/radxa-zero3w-wifi-roam-loss-window/)
- [Radxa ZERO 3E 与 3W，离线采集终端该选有线还是无线？](/zh/articles/radxa-zero-3e-3w-field-network/)
