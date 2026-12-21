---
title: FriendlyWrt 内网访问 NAS 域名绕到公网，怎样查本地 DNS？
description: 办公室访问 NAS 时，希望内部客户端得到内网地址，外地客户端仍走公开入口。
excerpt: 办公室访问 NAS 时，希望内部客户端得到内网地址，外地客户端仍走公开入口。排查 NanoPi 或 ArmSoM 网关时，先确认客户端把查询发给谁，再验证该解析器给出的记录。浏览器缓存或加密 DNS 都可能改变实际路径。
translation_key: friendlywrt-local-dns-split-horizon
slug: friendlywrt-local-dns-split-horizon
lang: zh
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- 友善之臂
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

排查 NanoPi 或 ArmSoM 网关时，先确认客户端把查询发给谁，再验证该解析器给出的记录。浏览器缓存或加密 DNS 都可能改变实际路径。

## 分别问两个解析器

使用同一个完整域名，在测试客户端显式查询内网 DNS 和预期的外部解析器，记录 A、AAAA 与 TTL。若 A 已指向内网但浏览器仍走外部，检查 AAAA、浏览器 DNS 设置及缓存。只有在地址选定后，才讨论路由路径。

## 检查证书和服务名

即使服务运行在内网地址，客户端仍按访问的域名验证 TLS。保留统一主机名并配置相应证书，避免通过关闭验证掩盖部署问题。若用的是私有域，记录内部信任配置和发布范围。

## 给远程与现场各留一项测试

分别从内网和外部受控连接访问同一服务，记录解析结果、连接目的地址及服务响应。DNS 正确但连接失败时，再查防火墙、监听地址和存储服务状态。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [OpenWrt DHCP 与 DNS 配置](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [Samba 配置手册](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [OpenWrt 默认 DHCP 配置](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## 相关问题

- [友善之臂软路由接入办公室前，怎样避免测试 DHCP 干扰现网？](/zh/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [NanoPi 多网口设备能收到管理请求，为何回复从另一接口出去了？](/zh/articles/nanopi-policy-route-management-return/)
