---
title: 香橙派从 SD 克隆到 SSD，怎样确认系统真的从新盘运行？
description: 插上新盘能开机，不一定代表根文件系统来自新盘。
excerpt: 插上新盘能开机，不一定代表根文件系统来自新盘。引导程序、内核和根文件系统可能分别来自不同介质，而整盘克隆还可能复制相同的分区标识。完成 Orange Pi 或 ArmSoM 存储迁移后要逐层确认。
translation_key: orange-pi-cloned-ssd-root-uuid
slug: orange-pi-cloned-ssd-root-uuid
lang: zh
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- 香橙派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

引导程序、内核和根文件系统可能分别来自不同介质，而整盘克隆还可能复制相同的分区标识。完成 Orange Pi 或 ArmSoM 存储迁移后要逐层确认。

## 找出正在挂载的对象

使用 findmnt / 查看根挂载源，再用 lsblk -o NAME,MODEL,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS 对应到物理介质。如果当前系统的 lsblk 缺少某个字段，可去掉该字段再查。并列保留原卡和新盘的标识。

## 识别“看似成功”的情况

若两份文件系统有相同 UUID，系统按标识查找时，可能命中与预期不同的介质。先备份并查清引导配置使用哪种标识，调整后同步更新相关启动与挂载配置。上电排查时避免把唯一可用的原卡改坏。

## 分别记录两个结果

在设备支持的启动拓扑下，验证根文件系统位置，以及启动所依赖的引导介质。若设计本来需要卡上引导、SSD 上运行，应将两者明确标在维护单上，避免现场误拔启动卡。

## 检查运行中的根分区及设备标识

~~~sh
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,MODEL,SIZE,UUID,PARTUUID,MOUNTPOINTS
cat /proc/cmdline
~~~

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [util-linux 的 lsblk 手册源码](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)
- [Orange Pi 官方系统构建仓库](https://github.com/orangepi-xunlong/orangepi-build)

## 相关问题

- [Radxa ROCK 5B 的 NVMe 里有系统，为什么还要看 SPI 启动程序？](/zh/articles/radxa-rock5b-spi-nvme-boot-chain/)
- [香橙派更换 SD 卡后提示找不到 rootfs，怎样读懂启动日志？](/zh/articles/orange-pi-sd-boot-rootfs-panic/)
