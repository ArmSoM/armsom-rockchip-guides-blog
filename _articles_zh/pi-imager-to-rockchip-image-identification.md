---
title: 习惯用 Raspberry Pi Imager，换 Rockchip 板怎样选对镜像？
description: 写卡程序显示成功，只证明指定字节已写入介质。
excerpt: 写卡程序显示成功，只证明指定字节已写入介质。由树莓派切换到 Sige5 时，最先要确认的是文件为哪块板、哪种启动介质准备，以及发布说明指定了什么写入方式。这个检查能避免把无法启动误判为 SD 卡损坏。
translation_key: pi-imager-to-rockchip-image-identification
slug: pi-imager-to-rockchip-image-identification
lang: zh
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige5
tags:
- 树莓派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

由树莓派切换到 Sige5 时，最先要确认的是文件为哪块板、哪种启动介质准备，以及发布说明指定了什么写入方式。这个检查能避免把无法启动误判为 SD 卡损坏。

## 分清两种交付物

面向整张卡的磁盘镜像通常已描述分区布局，厂商升级包则可能需要专用工具解析。扩展名相同也不足以区分两者。打开发布说明核对文件名、板卡型号及介质，先记下源文件校验值，再解压或写入。

## 给首次启动留一个参照

保留树莓派原卡，另外用空卡制作目标板系统。首次接电只连接必要外设，记录串口或屏幕上出现的第一条有效信息。若已经有内核日志，接下来应查根文件系统和服务，而不是从头反复重写镜像。

## 归档一张恢复卡

成功后把镜像来源、校验值、启动介质和能登录的板卡版本写在一起。应用配置从旧系统有选择地迁移。这样当下一批设备使用不同存储容量时，仍能从一份已知可启动的基线排查。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Raspberry Pi 系统安装指南](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- [ArmSoM × Armbian：从镜像选择到第一个 Linux 项目](https://blog.armsom.org/zh/articles/armsom-armbian-getting-started/)
- [树莓派官方安装文档源文件](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/getting-started/install.adoc)

## 相关问题

- [Rockchip 新镜像卡在启动标志，怎样从串口判断该查哪一段？](/zh/articles/rockchip-bootchain-stage-evidence/)
- [香橙派 eMMC 备份做完了，怎样证明这份备份能恢复？](/zh/articles/orange-pi-emmc-backup-restorability/)
