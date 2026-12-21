---
title: 香橙派 NAS 大文件很快、照片目录很慢，换 Sige7 前该测什么？
description: 复制一部电影测的是持续传输，打开几千张照片还涉及目录遍历、缩略图、权限查询和客户端缓存。
excerpt: 复制一部电影测的是持续传输，打开几千张照片还涉及目录遍历、缩略图、权限查询和客户端缓存。Orange Pi NAS 若只在浏览照片时慢，先找到等待发生在哪里，再决定升级网络、磁盘还是换主板。
translation_key: orange-pi-smb-fast-big-slow-small
slug: orange-pi-smb-fast-big-slow-small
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

Orange Pi NAS 若只在浏览照片时慢，先找到等待发生在哪里，再决定升级网络、磁盘还是换主板。

## 准备三种输入

在同一共享目录分别测试单个大文件、同总容量的小文件集合，以及只浏览目录不打开文件。记录完成时间和客户端类型。关闭或开启缩略图各试一次，可以观察生成预览对体验的影响。

## 隔离服务器与客户端

在服务器本地读取同一目录，比较文件枚举时间，再更换一台客户端访问。若本地也慢，应关注盘、元数据与并发任务。若只在某个客户端慢，检查索引、杀毒扫描和预览缓存。

## 做与用户动作相同的验收

记录打开相册首页、翻到下一屏、复制整组照片各需多久，同时检查后台备份是否抢占磁盘。把这些时间带到 Sige7 候选配置上复测，比比较两块板的单次网口峰值更能解释体验。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Samba 配置手册](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [用户案例：ArmSoMNAS，用 Sige7 打造模块化便携 NAS](https://blog.armsom.org/zh/articles/armsomnas-sige7-portable-nas/)

## 相关问题

- [FriendlyELEC NAS 给 Windows 和 Linux 共用，源码目录选 SMB 还是 NFS？](/zh/articles/nanopi-smb-nfs-linux-build-share/)
- [树莓派 5 与 ArmSoM Sige7 做双盘 NAS，先画哪三条线？](/zh/articles/pi5-sige7-nas-wiring/)
