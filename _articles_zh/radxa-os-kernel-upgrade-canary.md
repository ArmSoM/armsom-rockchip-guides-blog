---
title: Radxa OS 或 ArmSoM 镜像升级内核，怎样避免相机升级后消失？
description: 升级后能登录 SSH，未必代表专用外设还能工作。
excerpt: 升级后能登录 SSH，未必代表专用外设还能工作。带摄像头的终端依赖内核驱动、设备树、固件和用户空间工具。给 ROCK 5B 或 ArmSoM 设备升级时，先用一台相同硬件的小样运行完整业务回归。
translation_key: radxa-os-kernel-upgrade-canary
slug: radxa-os-kernel-upgrade-canary
lang: zh
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

带摄像头的终端依赖内核驱动、设备树、固件和用户空间工具。给 ROCK 5B 或 ArmSoM 设备升级时，先用一台相同硬件的小样运行完整业务回归。

## 为升级前留下基准

记录内核版本、启动配置、媒体拓扑、相机实际模式和一张原图。保留能恢复到原配置的介质或镜像，并验证其可读性。同名设备节点可能在升级后改编号，回归脚本应按设备身份寻找。

## 按顺序验证变化

依次检查传感器识别、媒体链路、抓取单帧、连续采集及应用重启后的恢复。若前两步通过而单帧失败，保存协商格式。若抓图通过但应用为空，查看应用是否仍固定使用旧节点号。

## 决定要不要扩大部署

让试点设备经历断电启动、长时采集和相机重连，再根据记录扩到下一批。升级清单同时标明可恢复版本和业务验收样本，便于在不同厂商板卡上重复执行。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa OS 的 rsetup 手册](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [使用 V4L2 与 GStreamer 构建可复现的摄像头管线](https://blog.armsom.org/zh/articles/005-v4l2-gstreamer-camera-pipeline/)

## 相关问题

- [树莓派相机在新板上没画面，怎样沿 Sige7 的媒体链路定位？](/zh/articles/pi-camera-to-rk-media-graph/)
- [FriendlyWrt 网关坏了换备用机，怎样验证备份里有恢复所需的一切？](/zh/articles/nanopi-friendlywrt-restore-cold-spare/)
