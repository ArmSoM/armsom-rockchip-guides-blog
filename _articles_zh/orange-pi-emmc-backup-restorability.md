---
title: 香橙派 eMMC 备份做完了，怎样证明这份备份能恢复？
description: 备份文件可读取，仍不能证明它包含整机恢复所需的引导、分区和业务配置。
excerpt: 备份文件可读取，仍不能证明它包含整机恢复所需的引导、分区和业务配置。给 Orange Pi 或 ArmSoM 建立恢复工艺，应先写明目标是恢复应用文件、恢复同型号整机，还是迁移到不同容量的存储。
translation_key: orange-pi-emmc-backup-restorability
slug: orange-pi-emmc-backup-restorability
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

给 Orange Pi 或 ArmSoM 建立恢复工艺，应先写明目标是恢复应用文件、恢复同型号整机，还是迁移到不同容量的存储。

## 记录备份边界

列出启动介质、引导组件所在位置、业务数据所在分区，以及哪些设备身份应保留或重建。在可一致读取的状态取得备份，运行中的数据库应采用其认可的导出或快照流程。

## 在可替换介质上演练

选一块明确可覆盖的备用介质，核对容量、型号和目标板后按对应手册恢复。确认可以冷启动，业务配置和最近一条记录能读取。对原备份做校验只能发现文件变化，不能代替这一轮实机演练。

## 记录恢复时间

分别计量准备介质、写入、首次启动和业务回归的耗时。若现场只能停机半小时，就应按实测恢复窗口决定预制备件数量，而非只统计备份大小。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Orange Pi 官方系统构建仓库](https://github.com/orangepi-xunlong/orangepi-build)
- [util-linux 的 lsblk 手册源码](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)

## 相关问题

- [FriendlyWrt 网关坏了换备用机，怎样验证备份里有恢复所需的一切？](/zh/articles/nanopi-friendlywrt-restore-cold-spare/)
- [Radxa 镜像同名文件太多，怎样为 ArmSoM 项目建立可追溯的版本表？](/zh/articles/radxa-download-image-provenance/)
