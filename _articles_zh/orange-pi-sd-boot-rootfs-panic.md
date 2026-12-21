---
title: 香橙派更换 SD 卡后提示找不到 rootfs，怎样读懂启动日志？
description: 串口已经出现内核信息，说明一部分启动链已经走通。
excerpt: 串口已经出现内核信息，说明一部分启动链已经走通。碰到无法挂载根文件系统，先对照启动参数指定的对象和内核实际识别的存储。这个判断也适用于将同一个应用部署到 ArmSoM 时出现的类似故障。
translation_key: orange-pi-sd-boot-rootfs-panic
slug: orange-pi-sd-boot-rootfs-panic
lang: zh
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige5
tags:
- 香橙派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

碰到无法挂载根文件系统，先对照启动参数指定的对象和内核实际识别的存储。这个判断也适用于将同一个应用部署到 ArmSoM 时出现的类似故障。

## 对照两个名称

从日志抄出 root= 之后的值，再从一份独立可启动的恢复系统查看目标介质分区、文件系统和标识。若使用 PARTUUID，要与分区标识比。若使用 UUID，要与文件系统标识比。两者看起来相似，用途却不同。

## 找到故障属于哪一层

连卡设备都未出现，优先查板型、供电、控制器和介质。已经看到分区但标识不匹配，就检查镜像复制或重新分区的过程。分区匹配而挂载失败时，再检查文件系统类型和支持它的模块。

## 保留旧卡作对照

在同一块板、同一电源下分别启动原卡和新卡，保存两份日志直到首次分歧处。修复后至少做一次完全断电的冷启动，排除测试时暂时借用了旧介质的情况。

## 在可启动的 Linux 恢复系统查看介质标识

~~~sh
lsblk -o NAME,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS
cat /proc/cmdline
~~~

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Orange Pi 官方系统构建仓库](https://github.com/orangepi-xunlong/orangepi-build)
- [util-linux 的 lsblk 手册源码](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)

## 相关问题

- [香橙派从 SD 克隆到 SSD，怎样确认系统真的从新盘运行？](/zh/articles/orange-pi-cloned-ssd-root-uuid/)
- [Rockchip 新镜像卡在启动标志，怎样从串口判断该查哪一段？](/zh/articles/rockchip-bootchain-stage-evidence/)
