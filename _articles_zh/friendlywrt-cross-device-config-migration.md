---
title: FriendlyWrt 配置从 NanoPi 搬到新网关，哪些内容适合逐项迁？
description: 将旧 FriendlyWrt 备份恢复到不同网关，容易连同旧端口名和板级参数一起带过去。
excerpt: 将旧 FriendlyWrt 备份恢复到不同网关，容易连同旧端口名和板级参数一起带过去。迁移前先保留原设备可用的恢复点，再把配置区分为业务策略、接口绑定与设备身份，逐项落到新系统。
translation_key: friendlywrt-cross-device-config-migration
slug: friendlywrt-cross-device-config-migration
lang: zh
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- 友善之臂
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

迁移前先保留原设备可用的恢复点，再把配置区分为业务策略、接口绑定与设备身份，逐项落到新系统。

## 把策略翻译成网络关系

例如“访客网可上网、不可访问办公网”是一条可以迁移的意图。某个 eth 编号属于哪个物理口，则需在新板确认。先画清网络区域与流向，再把地址池、DNS 和防火墙区域对应到新接口。

## 在隔离网络演练

将备用电脑与新设备单独连接，先配本地管理，再验证一个 LAN 客户端拿到地址和访问所需服务。原配置涉及 VPN 私钥或管理凭据时，从受控备份恢复并限制访问，不把它们混入公开交接文件。

## 保留可以撤回的切换点

正式切换前标记原网关线缆，记录网段、地址租约和服务入口。迁移后从每个业务区域测试允许与禁止的访问，并验证管理人员仍有现场恢复通道。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [FriendlyELEC 的 FriendlyWrt 构建与发布](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt 备份与恢复](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [OpenWrt sysupgrade 与备份实现](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## 相关问题

- [友善之臂软路由接入办公室前，怎样避免测试 DHCP 干扰现网？](/zh/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [FriendlyWrt 网关坏了换备用机，怎样验证备份里有恢复所需的一切？](/zh/articles/nanopi-friendlywrt-restore-cold-spare/)
