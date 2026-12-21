---
title: Rockchip 工业终端每天向 eMMC 写多少日志？从文件增长算起
description: 选了足够容量的 eMMC，仍要了解持续写入工作量。
excerpt: 选了足够容量的 eMMC，仍要了解持续写入工作量。日志、数据库事务、临时文件和上传缓存都可能成为主要写入来源。先在目标板按典型班次采样，再与具体存储器件的耐久信息对照。
translation_key: rockchip-emmc-log-write-budget
slug: rockchip-emmc-log-write-budget
lang: zh
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- CM5
tags:
- Rockchip
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

日志、数据库事务、临时文件和上传缓存都可能成为主要写入来源。先在目标板按典型班次采样，再与具体存储器件的耐久信息对照。

## 先求每天的业务写入量

若每秒追加 4 KB 日志，仅这一项每天约写 346 MB，按十进制单位计算。日志压缩和轮转影响留存空间，文件系统元数据和内部写放大会影响介质实际写入。业务字节数只是预算起点。

## 设计两组有意义的采样

分别观察正常联网和服务端断开时的目录增长与块设备写入计数。固定采样长度并记录设备重启时间。若服务断开会反复打印完整错误，先做限频或采样，往往比单纯缩短保留期更有效。

## 把诊断能力也保留下来

保留启动异常、关键配置变化与最近一次故障上下文。高频调试跟踪按需启用。验证日志满额和轮转时业务是否继续运行，再把每日报告用于调整分区和备件策略。

## 板卡与技术资料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 硬件与接口手册](https://docs.armsom.org/zh/armsom-cm5) · [CM5 产品页](https://www.armsom.org/cm5)
- [ArmSoM CM5 载板设计：从 Raspberry Pi 原型走向产品](https://blog.armsom.org/zh/articles/019-cm5-carrier-production/)
- [systemd 单元依赖与启动顺序](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)

## 相关问题

- [香橙派串口数据看板断网后补传，怎样避免曲线重复？](/zh/articles/orange-pi-serial-dashboard-offline-cache/)
- [NanoPi 的 USB 硬盘掉线后，NAS 为什么把系统盘写满了？](/zh/articles/nanopi-usb-nas-missing-mount/)
