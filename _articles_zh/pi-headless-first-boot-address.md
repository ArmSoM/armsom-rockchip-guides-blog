---
title: 树莓派无屏部署迁到 ArmSoM，第一次上电如何找到设备？
description: 无屏设备最容易卡在“已经通电，但不知道它是否联网”。
excerpt: 无屏设备最容易卡在“已经通电，但不知道它是否联网”。把首次部署拆成启动完成、获得地址、服务监听和身份确认四件事，能避免在现场反复重装系统。不同镜像的默认用户和 SSH 启用方式应按发布说明处理。
translation_key: pi-headless-first-boot-address
slug: pi-headless-first-boot-address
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

把首次部署拆成启动完成、获得地址、服务监听和身份确认四件事，能避免在现场反复重装系统。不同镜像的默认用户和 SSH 启用方式应按发布说明处理。

## 在可控网络做第一次启动

给测试网络只接入一台新板，在路由器的 DHCP 租约中记录出现的地址和 MAC。若没有租约，先用串口观察启动，并检查网口链路。mDNS 名称是否可用还取决于设备和客户端是否支持相关服务。

## 用主机指纹确认接对设备

首次通过串口或本地终端读取主机公钥指纹，再与 SSH 提示比对。批量设备使用同一镜像时，确保系统按设备生成独立主机密钥。否则现场换板后，远程维护记录很难区分两台设备。

## 给安装员一条恢复路径

交付单写明如何查看租约、串口连接方式和首次配置账号的流程。关机、更换交换机端口后再试一次，让安装人员能在没有显示器时独立完成同一项验收。

## 在本机终端读取已有的 SSH 主机公钥指纹

~~~sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Raspberry Pi 远程访问文档](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [ArmSoM × Armbian：从镜像选择到第一个 Linux 项目](https://blog.armsom.org/zh/articles/armsom-armbian-getting-started/)
- [树莓派官方 SSH 配置说明](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## 相关问题

- [树莓派项目扩到多台 ArmSoM，母盘里哪些身份信息要单独生成？](/zh/articles/pi-golden-image-device-identity/)
- [FriendlyWrt 配置从 NanoPi 搬到新网关，哪些内容适合逐项迁？](/zh/articles/friendlywrt-cross-device-config-migration/)
