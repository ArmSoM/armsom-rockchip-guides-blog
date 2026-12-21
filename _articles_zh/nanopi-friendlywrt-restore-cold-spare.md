---
title: FriendlyWrt 网关坏了换备用机，怎样验证备份里有恢复所需的一切？
description: 一份配置压缩包可能能恢复路由规则，却未必包含原来安装的插件、私有证书或设备专属文件。
excerpt: 一份配置压缩包可能能恢复路由规则，却未必包含原来安装的插件、私有证书或设备专属文件。准备 NanoPi 备用机时，应定义恢复到哪项业务能力，再验证对应的系统版本、包和配置都能取得。
translation_key: nanopi-friendlywrt-restore-cold-spare
slug: nanopi-friendlywrt-restore-cold-spare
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

准备 NanoPi 备用机时，应定义恢复到哪项业务能力，再验证对应的系统版本、包和配置都能取得。

## 从三类材料盘点

第一类是准确板型的可启动镜像，第二类是安装包与配置，第三类是受控存放的凭据和设备身份。查明备份工具实际包含哪些文件，并确认恢复环境能否获得相应软件包。不同板型或大版本之间应单独验证。

## 在离线工位演练

使用备用机和隔离交换机完成恢复，按物理端口图接入一台测试客户端。依次验证获址、解析、路由与业务服务。私有证书不仅要存在，还应确认有效期及设备时间正确。

## 测量真正的恢复窗口

从拿到空白备用机开始计时，直到业务客户端完成第一笔成功请求。记录最耗时的步骤、所需线材和必须由谁提供的资料。恢复时间超出允许停机窗口时，可以提前预置镜像或准备已验证备机。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [OpenWrt 备份与恢复](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [FriendlyELEC 的 FriendlyWrt 构建与发布](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt sysupgrade 与备份实现](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## 相关问题

- [FriendlyWrt 配置从 NanoPi 搬到新网关，哪些内容适合逐项迁？](/zh/articles/friendlywrt-cross-device-config-migration/)
- [Radxa 镜像同名文件太多，怎样为 ArmSoM 项目建立可追溯的版本表？](/zh/articles/radxa-download-image-provenance/)
