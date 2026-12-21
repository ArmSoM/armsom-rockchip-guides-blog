---
title: 树莓派项目扩到多台 ArmSoM，母盘里哪些身份信息要单独生成？
description: 从一台样机复制到十台终端时，最隐蔽的错误是十台都能启动，却在设备清单或远程维护系统里显示为同一台。
excerpt: 从一台样机复制到十台终端时，最隐蔽的错误是十台都能启动，却在设备清单或远程维护系统里显示为同一台。制作 Raspberry Pi 或 ArmSoM 的交付镜像时，先区分操作系统共用的配置与每台设备独有的身份。
translation_key: pi-golden-image-device-identity
slug: pi-golden-image-device-identity
lang: zh
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- 树莓派
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

制作 Raspberry Pi 或 ArmSoM 的交付镜像时，先区分操作系统共用的配置与每台设备独有的身份。

## 列出三个独立标识

系统 machine-id、SSH 主机密钥、业务设备编号各有用途。运行正常的样机可能已经生成它们。按发行版映像制作流程处理 machine-id 的首次启动语义，并确认 SSH 密钥和业务凭据各有独立的生成或发放步骤。

## 用两台实物检验母盘

写入同一镜像，在隔离测试网络同时启动，分别读取系统标识、主机公钥指纹和业务注册结果。服务端应出现两条可区分的记录。重启其中一台后，它应保留自己的身份，不应变成第三台。

## 维修时提前定规则

更换系统盘、只更换载板、整台机器换新，对资产编号的处理可能不同。定义哪些标识重建、哪些从受控配置恢复，便能避免售后换件触发重复注册或错误地接管旧设备。

## 板卡与技术资料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 硬件与接口手册](https://docs.armsom.org/zh/armsom-cm5) · [CM5 产品页](https://www.armsom.org/cm5)
- [systemd 的 machine-id 与镜像初始化](https://www.freedesktop.org/software/systemd/man/latest/machine-id.html)
- [Raspberry Pi 远程访问文档](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [树莓派官方 SSH 配置说明](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## 相关问题

- [Radxa 镜像同名文件太多，怎样为 ArmSoM 项目建立可追溯的版本表？](/zh/articles/radxa-download-image-provenance/)
- [FriendlyWrt 网关坏了换备用机，怎样验证备份里有恢复所需的一切？](/zh/articles/nanopi-friendlywrt-restore-cold-spare/)
