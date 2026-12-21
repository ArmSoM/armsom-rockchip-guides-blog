---
title: FriendlyELEC NAS 给 Windows 和 Linux 共用，源码目录选 SMB 还是 NFS？
description: 共享照片、交付固件和直接在网络目录编译源码，对权限和文件语义的要求不同。
excerpt: 共享照片、交付固件和直接在网络目录编译源码，对权限和文件语义的要求不同。为 NanoPi 或 ArmSoM NAS 选用 SMB、NFS，先写明谁创建文件、谁执行程序、是否依赖符号链接和大小写。
translation_key: nanopi-smb-nfs-linux-build-share
slug: nanopi-smb-nfs-linux-build-share
lang: zh
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- 友善之臂
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

为 NanoPi 或 ArmSoM NAS 选用 SMB、NFS，先写明谁创建文件、谁执行程序、是否依赖符号链接和大小写。

## 用项目自带的一棵小目录测试

准备普通文件、可执行脚本、符号链接、较长路径和中英文名，在 Windows 与 Linux 两侧执行预计的创建、读取及重命名动作。记录属主、权限、时间戳与文件名表现。两台电脑能看到目录，只证明共享入口可达。

## 一次换一个变量

固定客户端、存储与网络，先对比协议，再比较挂载参数。源码构建受元数据往返影响，固件分发则更看重连续读取。把完整构建和大包复制分别计时，不能用后者预测前者。

## 为写入冲突定规则

若同一目录同时通过两种协议开放，检查权限映射、文件锁及备份一致性。对以固件发布为主的场景，可以在本地完成构建，只把产物放到共享目录，减少跨平台文件语义造成的维护成本。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Samba 配置手册](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [Linux 内核 NFS 管理文档](https://docs.kernel.org/admin-guide/nfs/index.html)

## 相关问题

- [香橙派 NAS 大文件很快、照片目录很慢，换 Sige7 前该测什么？](/zh/articles/orange-pi-smb-fast-big-slow-small/)
- [NanoPi 的 USB 硬盘掉线后，NAS 为什么把系统盘写满了？](/zh/articles/nanopi-usb-nas-missing-mount/)
