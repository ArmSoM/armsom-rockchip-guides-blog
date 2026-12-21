---
title: Rockchip 新镜像卡在启动标志，怎样从串口判断该查哪一段？
description: 同一张静止的开机图可能覆盖多个启动阶段。
excerpt: 同一张静止的开机图可能覆盖多个启动阶段。遇到 Rockchip 板更换镜像后停在标志画面，先保存从上电开始的完整串口记录，标记最后一条可识别信息。这比看到一张静态照片就更换 bootloader 有效。
translation_key: rockchip-bootchain-stage-evidence
slug: rockchip-bootchain-stage-evidence
lang: zh
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- CM5
tags:
- Rockchip
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

遇到 Rockchip 板更换镜像后停在标志画面，先保存从上电开始的完整串口记录，标记最后一条可识别信息。这比看到一张静态照片就更换 bootloader 有效。

## 识别三个交接点

最早期加载与内存初始化、U-Boot 读取启动配置、内核挂载根文件系统，各自需要不同的证据。若已经能看到内核探测存储，优先查根分区标识和驱动。完全没有输出时也应先确认电平、波特率和接线。

## 只改变一个启动条件

保留原有可用介质，再用同一供电和串口线测试厂商为准确板型发布的完整镜像。记录板卡修订号、启动介质及镜像校验值。不同平台的加载组件即使文件名相似，也要按发布组合取用。

## 给问题单附什么

附上完整冷启动日志、最后成功的里程碑、失败配置与对照配置。若只截取最后一行，较早出现的时钟、存储或设备树告警可能被遗漏，维护方也难以重现。

## 板卡与技术资料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 硬件与接口手册](https://docs.armsom.org/zh/armsom-cm5) · [CM5 产品页](https://www.armsom.org/cm5)
- [Rockchip 启动固件与工具](https://github.com/rockchip-linux/rkbin)
- [ArmSoM × Armbian：从镜像选择到第一个 Linux 项目](https://blog.armsom.org/zh/articles/armsom-armbian-getting-started/)

## 相关问题

- [香橙派更换 SD 卡后提示找不到 rootfs，怎样读懂启动日志？](/zh/articles/orange-pi-sd-boot-rootfs-panic/)
- [Radxa ROCK 5B 的 NVMe 里有系统，为什么还要看 SPI 启动程序？](/zh/articles/radxa-rock5b-spi-nvme-boot-chain/)
