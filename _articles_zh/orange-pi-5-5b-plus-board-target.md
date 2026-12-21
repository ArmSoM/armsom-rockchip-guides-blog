---
title: 香橙派 5、5B、5 Plus 怎么区分？从板号找到正确镜像
description: Orange Pi 5 系列的型号后缀关系到设备树和外设支持。
excerpt: Orange Pi 5 系列的型号后缀关系到设备树和外设支持。5 与 5B 采用 RK3588S，5 Plus 采用 RK3588。选镜像时应从实物型号找官方板级配置。想在 ArmSoM 上复用应用，也应按自己的板型重新选择系统。
translation_key: orange-pi-5-5b-plus-board-target
slug: orange-pi-5-5b-plus-board-target
lang: zh
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- 香橙派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

5 与 5B 采用 RK3588S，5 Plus 采用 RK3588。选镜像时应从实物型号找官方板级配置。想在 ArmSoM 上复用应用，也应按自己的板型重新选择系统。

## 先对照官方配置名

Orange Pi 构建仓库为 orangepi5、orangepi5b 和 orangepi5plus 分别提供配置文件。把板上丝印、配置名与镜像发布说明三者对齐。若库存包装只写“Orange Pi 5 系列”，可以拍下正反面、接口位置及修订号再入库。

## 一份迁移清单怎样写

以相机应用为例，可跨板保留识别模型的源文件、测试图片和业务程序。分别核验 CSI 连接、传感器驱动、模型编译目标和显示输出。把它们写在不同列，就能看出系统启动成功以后还剩什么。

## 验收不要止于登录

先启动准确型号的官方镜像，验证项目要用的网口、存储和显示，再部署应用。若候选是 Sige7，将同一份业务验收用例带过去，替换其中的板级连接和镜像信息即可。

## 三个官方构建目标怎样对照

| 实物型号 | 应用处理器 | 官方配置名 |
| --- | --- | --- |
| Orange Pi 5 | RK3588S | orangepi5.conf |
| Orange Pi 5B | RK3588S | orangepi5b.conf |
| Orange Pi 5 Plus | RK3588 | orangepi5plus.conf |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Orange Pi 5 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Orange Pi 5B 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Orange Pi 5 Plus 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Orange Pi 5 Plus 的板级设备树](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## 相关问题

- [从香橙派 orangepi-build 迁移定制镜像，哪些改动属于应用层？](/zh/articles/orange-pi-build-board-file-diff/)
- [香橙派 Zero 3 上的视觉脚本要用 RKNN，哪些部分能留下？](/zh/articles/orange-pi-zero3-h618-rknn-decision/)
