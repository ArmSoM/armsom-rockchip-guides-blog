---
title: 树莓派采集服务换板后首次启动失败，USB 设备晚出现怎么办？
description: 开机自动启动失败、手工重启服务就成功，往往值得先查设备枚举时间。
excerpt: 开机自动启动失败、手工重启服务就成功，往往值得先查设备枚举时间。在树莓派和 Sige5 上各留一份启动时间线，看采集服务打开串口或摄像头时，系统是否已经创建了对应设备。
translation_key: pi-systemd-usb-arrival
slug: pi-systemd-usb-arrival
lang: zh
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige5
tags:
- 树莓派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

在树莓派和 Sige5 上各留一份启动时间线，看采集服务打开串口或摄像头时，系统是否已经创建了对应设备。

## 用同一时钟排事件顺序

查看 journalctl -b -o short-monotonic，把驱动识别、设备出现、应用初始化和失败重试排在一起。若服务在设备出现前就结束，增加永久固定延时会把故障隐藏在下一次慢启动中。

## 绑定稳定的设备身份

USB 串口可先检查 /dev/serial/by-id 中是否有稳定标识。接入两只相同设备时验证标识是否真的唯一。根据应用需要使用设备就绪事件或带退避的重新打开逻辑，避免将 ttyUSB0 当作固定业务角色。

## 拔插一次再交付

启动后拔出设备再插回，验证采集程序能否识别断开、重新打开并续写数据。测试日志应同时标明中断时长和丢失样本数，这两项比“进程一直在”更接近采集系统的使用要求。

## 查看本次启动时内核与服务的先后顺序

~~~sh
journalctl -b -k -o short-monotonic
journalctl -b -u your-collector.service -o short-monotonic
~~~

将 your-collector.service 换成实际服务名。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [systemd 单元依赖与启动顺序](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Raspberry Pi OS 软件文档](https://www.raspberrypi.com/documentation/computers/os.html)

## 相关问题

- [Radxa PCIe 网卡在 lspci 中出现，却没有网口，下一步看什么？](/zh/articles/radxa-pcie-enumerates-no-interface/)
- [NanoPi 的 USB 硬盘掉线后，NAS 为什么把系统盘写满了？](/zh/articles/nanopi-usb-nas-missing-mount/)
