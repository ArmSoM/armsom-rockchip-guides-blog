---
title: NanoPi 的 USB 硬盘掉线后，NAS 为什么把系统盘写满了？
description: 共享服务写的是一个目录路径。
excerpt: 共享服务写的是一个目录路径。若原本挂在该路径上的 USB 盘掉线，应用可能失败，也可能在重新启动时向同名的普通目录写入系统盘。对 NanoPi 或 ArmSoM 小型 NAS，检查目录存在远远不够。
translation_key: nanopi-usb-nas-missing-mount
slug: nanopi-usb-nas-missing-mount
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

若原本挂在该路径上的 USB 盘掉线，应用可能失败，也可能在重新启动时向同名的普通目录写入系统盘。对 NanoPi 或 ArmSoM 小型 NAS，检查目录存在远远不够。

## 验证真实挂载对象

用 findmnt -T 检查共享目录当前属于哪个挂载，记录源设备与文件系统标识。在正式服务启动前核对预期数据卷。若不匹配，暂停写入并告警。系统盘上空的同名目录正是最容易被误认成数据盘的对象。

## 演练一次缺盘启动

在有备份的测试环境中正常关机、移除数据盘，再启动系统。检查共享服务是否按设计拒绝写入，以及系统盘空间是否稳定。这个过程比直接拔正在写入的盘更容易安全重现。

## 恢复后别急着合并

若底层目录已有误写数据，应在有备份的前提下分别核查目录内容和数据盘内容，再按业务规则恢复。将缺盘保护、告警和恢复步骤一起验收，避免挂载恢复后底层文件被遮住而长期占空间。

## 检查共享目录实际上属于哪个文件系统

~~~sh
findmnt -T /srv/share -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h /srv/share
~~~

将 /srv/share 换成实际共享目录。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [systemd 单元依赖与启动顺序](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Samba 配置手册](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)

## 相关问题

- [香橙派 eMMC 备份做完了，怎样证明这份备份能恢复？](/zh/articles/orange-pi-emmc-backup-restorability/)
- [NanoPi 小型服务器配 UPS，要留多久才能安全关机？](/zh/articles/nanopi-ups-safe-shutdown-budget/)
