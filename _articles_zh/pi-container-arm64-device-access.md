---
title: 树莓派 Docker 镜像可以搬到 Sige7 吗？用三项检查拆开看
description: 一个 Web 服务能在两块 ARM64 板上启动，不代表同一镜像里的相机采集也能工作。
excerpt: 一个 Web 服务能在两块 ARM64 板上启动，不代表同一镜像里的相机采集也能工作。检查 Raspberry Pi 容器迁移时，分别核对镜像架构、宿主设备和业务数据卷，可以把问题定位到明确的边界。
translation_key: pi-container-arm64-device-access
slug: pi-container-arm64-device-access
lang: zh
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- 树莓派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

检查 Raspberry Pi 容器迁移时，分别核对镜像架构、宿主设备和业务数据卷，可以把问题定位到明确的边界。

## 确定拉到的是哪一份镜像

使用 docker buildx imagetools inspect 查看镜像标签包含的平台，再查板上实际运行的镜像架构。标签可能指向多个清单，不同时间也可能更新。部署记录应保存具体摘要以及宿主系统版本。

## 只映射应用确实需要的设备

先在宿主上用一个最小示例验证相机或加速器，然后检查容器所需设备节点、共享库和用户组。应用只需要一个视频节点时就从这一项开始。逐项增加权限后能分清缺设备、缺驱动接口还是缺用户空间库。

## 用业务结果做验收

让服务处理一份固定输入，将输出与旧部署对照，并在容器重建后验证持久化数据仍在。能返回 HTTP 200 只能说明进程在监听，不能代替硬件路径和数据保存的检查。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Docker 多平台镜像说明](https://docs.docker.com/build/building/multi-platform/)
- [Raspberry Pi OS 软件文档](https://www.raspberrypi.com/documentation/computers/os.html)

## 相关问题

- [树莓派 Python 程序迁移到 ArmSoM，哪些依赖必须重新安装？](/zh/articles/pi-python-venv-native-extensions/)
- [从香橙派 orangepi-build 迁移定制镜像，哪些改动属于应用层？](/zh/articles/orange-pi-build-board-file-diff/)
