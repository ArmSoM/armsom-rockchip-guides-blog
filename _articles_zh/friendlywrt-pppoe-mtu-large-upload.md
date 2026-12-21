---
title: NanoPi PPPoE 能打开网页却上传卡住，怎样验证 MTU 假设？
description: 少数站点或大文件上传失败，有时与路径 MTU、分片或必要控制报文无法返回有关，但不能只凭症状定因。
excerpt: 少数站点或大文件上传失败，有时与路径 MTU、分片或必要控制报文无法返回有关，但不能只凭症状定因。先在自己管理的链路上比较小请求、大请求和同文件从另一网络上传的结果。
translation_key: friendlywrt-pppoe-mtu-large-upload
slug: friendlywrt-pppoe-mtu-large-upload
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

先在自己管理的链路上比较小请求、大请求和同文件从另一网络上传的结果。

## 算清常见的 1492 从何而来

在常见 1500 字节以太网负载中，PPPoE 头和 PPP 协议字段合计常占 8 字节，留给 IP 的常见 MTU 为 1492。能否使用更大的负载须看整条链路是否支持。不要把单一数值当成任何线路都合适的修复。

## 从配置追到业务

查看 PPP 接口实际 MTU、WAN 连接方式和运营商要求。在自有测试端点使用适合当前协议的路径 MTU 诊断，记录不同大小数据的表现。目标不响应 ICMP 时，单次探测失败不能直接证明 MTU 有问题。

## 改动后双向复测

保存原值，每次只修改一项。分别测试上传、下载、IPv4 与实际启用的 IPv6，再复核其他站点和业务。若故障只跟一个服务走，应保留应用超时、代理或服务端限制等其他解释。

## 两项易混的长度

| 对象 | 典型数值 | 前提 |
| --- | --- | --- |
| 普通以太网 IP 负载 | 1500 字节 | 沿途链路按这一 MTU 配置 |
| 常见 PPPoE 的 IP MTU | 1492 字节 | 底层负载上限 1500 且使用典型封装 |

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [IETF 的 PPPoE 协议说明 RFC 2516](https://datatracker.ietf.org/doc/html/rfc2516)
- [OpenWrt WAN 协议与接口选项](https://openwrt.org/docs/guide-user/network/wan/wan_interface_protocols)
- [OpenWrt 的 PPP 协议脚本](https://github.com/openwrt/openwrt/blob/main/package/network/services/ppp/files/ppp.sh)

## 相关问题

- [FriendlyWrt 开 SQM 后测速降低，语音为什么反而更稳？](/zh/articles/friendlywrt-sqm-loaded-latency/)
- [友善 NanoPi 双 WAN 切换，拔网线通过了还要测什么？](/zh/articles/nanopi-dual-wan-upstream-health/)
