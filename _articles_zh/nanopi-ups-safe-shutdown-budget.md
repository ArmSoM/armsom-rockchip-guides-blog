---
title: NanoPi 小型服务器配 UPS，要留多久才能安全关机？
description: 给 NanoPi 或 ArmSoM NAS 配 UPS，目标不只是停电时电源灯亮着。
excerpt: 给 NanoPi 或 ArmSoM NAS 配 UPS，目标不只是停电时电源灯亮着。要让系统发现市电故障、结束新写入、完成数据库和文件系统收尾，并在电池耗尽前关机。电池铭牌与真实整机负载之间还隔着转换损耗和老化。
translation_key: nanopi-ups-safe-shutdown-budget
slug: nanopi-ups-safe-shutdown-budget
lang: zh
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- 友善之臂
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

要让系统发现市电故障、结束新写入、完成数据库和文件系统收尾，并在电池耗尽前关机。电池铭牌与真实整机负载之间还隔着转换损耗和老化。

## 用事件时间线定预算

分别计量检测停电、等待确认、通知服务、刷盘和关机耗时。假设业务收尾需 45 秒、系统关机再需 30 秒，这 75 秒只是起点，还需加检测和余量。用最大预期负载实测续航。

## 验证控制信号可用

确认 UPS 与板卡的连接方式及系统服务，例如兼容设备可使用 Network UPS Tools。只看到电池供电，不代表系统收到低电量事件。用有备份的测试盘和测试用例验证关机逻辑。

## 复电后的第二次启动也重要

完全关机后恢复市电，观察设备会否按预期自动启动，存储卷、网络和共享服务是否恢复。记录电池型号与测试日期，在电池老化后复测，从而避免沿用新品时期的关机余量。

## UPS 验收的四个时刻

| 时刻 | 验证证据 |
| --- | --- |
| 市电断开 | 监控服务收到事件 |
| 开始收尾 | 业务停止接收新写入 |
| 开始关机 | 应用已完成数据提交 |
| 市电恢复 | 系统与共享服务按设计恢复 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Network UPS Tools 用户手册](https://networkupstools.org/docs/user-manual.chunked/index.html)
- [用户案例：ArmSoMNAS，用 Sige7 打造模块化便携 NAS](https://blog.armsom.org/zh/articles/armsomnas-sige7-portable-nas/)

## 相关问题

- [FriendlyWrt 网关坏了换备用机，怎样验证备份里有恢复所需的一切？](/zh/articles/nanopi-friendlywrt-restore-cold-spare/)
- [NanoPi 的 USB 硬盘掉线后，NAS 为什么把系统盘写满了？](/zh/articles/nanopi-usb-nas-missing-mount/)
