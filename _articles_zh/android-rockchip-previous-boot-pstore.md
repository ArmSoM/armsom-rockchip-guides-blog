---
title: Rockchip Android 重启后，怎样找上一次 kernel panic 的日志？
description: 把 pstore 保留的记录与本次启动日志分开，给偶发重启留下一份可复核的现场材料。
excerpt: 把 pstore 保留的记录与本次启动日志分开，给偶发重启留下一份可复核的现场材料。
translation_key: android-rockchip-previous-boot-pstore
slug: android-rockchip-previous-boot-pstore
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- ramoops
- pstore
image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image_alt: 上一轮崩溃记录经过复位保留，和新一轮内核日志形成两条时间线
---

## 先保存，再解释时间

在授权的调试设备上，重新启动后尽早查看 /sys/fs/pstore。若设备配置了 ramoops，可能出现 dmesg-ramoops-N，也可能有 console 记录。复制可读文件，保留原名、构建标识和采集时间。N 是记录槽编号，不能直接当作第几次启动。

## 按启动轮次排线索

当前启动的 dmesg 通常从这轮内核启动开始。将保留日志中的首个异常、调用栈和末尾数行放在一起，再与本次启动原因、串口记录和复位时间对照。最后一个驱动名字可能只是最后成功打印的内容。若时间戳从开机零点起算，应按事件顺序比较。

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.boot.bootreason
adb shell ls -la /sys/fs/pstore
adb pull /sys/fs/pstore ./pstore-capture
```

![上一轮崩溃记录经过复位保留，和新一轮内核日志形成两条时间线](/assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp)

## 目录为空能说明什么？

检查镜像是否启用了 pstore 和 ramoops、预留内存是否正确、日志是否已由系统归档，以及当前账户能否读取。硬断电可能清掉 RAM，没有记录不能排除崩溃。报告中写明证据缺口，避免把本次正常启动的日志误作故障现场。

如果只有 console 记录，标出最后一条完整消息和后面缺失的部分。突然截断的串口输出也可能见于掉电或看门狗复位。保留这几种可能，比从最后一行直接指认故障驱动更有价值。

## 技术依据与延伸阅读

- [Linux · Ramoops oops/panic logger](https://docs.kernel.org/admin-guide/ramoops.html)
- [Rockchip Android日志系统：异常抓取、内核panic与日志管理](/zh/articles/258-rockchip-android-log-system/)
