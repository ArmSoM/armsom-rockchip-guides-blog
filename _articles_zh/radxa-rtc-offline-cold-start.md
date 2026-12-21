---
title: Radxa 离线终端重启后日期错了，何时查 RTC、何时查 NTP？
description: 设备联网几秒后时间正确，却在无网冷启动后回到旧日期，问题可能在断电计时或开机读时环节。
excerpt: 设备联网几秒后时间正确，却在无网冷启动后回到旧日期，问题可能在断电计时或开机读时环节。考察 ROCK 系列或 ArmSoM 工业终端时，应分别评估硬件时钟、系统时钟和网络校时。
translation_key: radxa-rtc-offline-cold-start
slug: radxa-rtc-offline-cold-start
lang: zh
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

考察 ROCK 系列或 ArmSoM 工业终端时，应分别评估硬件时钟、系统时钟和网络校时。

## 做四次观察

联网时记录系统时间与可用 RTC。正常关机并断开外部电源。保持一段已知时长。断网再次上电并在联网前读时间。若硬件时钟在走而系统时间不对，重点是开机同步。硬件时钟也停了，再查备电设计。

## 核对时区和电池设计

固定差八小时与时间完全回退是两种现象。检查系统时区、RTC 使用 UTC 还是本地时间，以及板上电池接口允许的电池类型、电压和极性。对可能带充电电路的接口，必须使用厂商规定的配件。

## 用业务后果设指标

温度记录器关心断网后数据排序，TLS 客户端还关心证书验证时钟。验收条件可以写成“断电若干小时后，联网前的首条记录误差小于项目限值”，并标明限值来源。

## 在采用 systemd 且提供 RTC 的设备上读取状态

~~~sh
timedatectl status
ls /sys/class/rtc/
cat /sys/class/rtc/rtc0/name
~~~

## 板卡与技术资料

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 硬件与接口手册](https://docs.armsom.org/zh/armsom-forge1) · [Forge1 产品页](https://www.armsom.org/product-page/forge1)
- [Radxa ROCK 5B 系列硬件接口](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [systemd 时间设置与同步工具](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html)

## 相关问题

- [树莓派无屏部署迁到 ArmSoM，第一次上电如何找到设备？](/zh/articles/pi-headless-first-boot-address/)
- [NanoPi 小型服务器配 UPS，要留多久才能安全关机？](/zh/articles/nanopi-ups-safe-shutdown-budget/)
