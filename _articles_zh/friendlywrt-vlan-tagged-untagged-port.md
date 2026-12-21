---
title: FriendlyWrt 的 Tagged、Untagged 和 PVID，接交换机时怎样填？
description: 部署 NanoPi 访客网时，先问一根线连接的设备是否会发送 VLAN 标签。
excerpt: 部署 NanoPi 访客网时，先问一根线连接的设备是否会发送 VLAN 标签。普通终端通常接入一个默认网络。网关与可管理交换机之间的一根线则可能承载多个 VLAN。实际菜单取决于目标 FriendlyWrt 版本和硬件。
translation_key: friendlywrt-vlan-tagged-untagged-port
slug: friendlywrt-vlan-tagged-untagged-port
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

普通终端通常接入一个默认网络。网关与可管理交换机之间的一根线则可能承载多个 VLAN。实际菜单取决于目标 FriendlyWrt 版本和硬件。

## 用两个 VLAN 画例子

假设办公网用 10、访客网用 20。只接普通访客电脑的端口，可设计为出端不带标签、入端无标签流量归入 20。连接上级交换机的链路若约定带标签传递 10 和 20，两端都要按同一约定配置。

## 分别验证二层与三层

从测试口接入客户端，先观察是否拿到预期的 DHCP 网段，然后再检查可达的网关和允许的业务。成功获址只证明广播路径部分通畅，两个网络之间的访问策略仍需在防火墙上验证。

## 保护管理入口

在备用设备或有独立控制台时先试，保留一个已知可用的维护路径。记下每个物理端口的入站 PVID、出站标签和上级端口配置，便于换交换机时完整重建。

## 上联与接入口配置示例

| 端口角色 | 入站 | 出站 |
| --- | --- | --- |
| 访客终端接入口 | 无标签帧归 VLAN 20 | 向终端发送无标签帧 |
| 管理交换机上联 | 双方约定允许 10 和 20 | 两端都传相同的带标签 VLAN |
| 维护通道 | 按独立设计 | 先验证再改其他口 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [OpenWrt DSA 与 VLAN 配置](https://openwrt.org/docs/guide-user/network/dsa/dsa-mini-tutorial)
- [FriendlyELEC 的 FriendlyWrt 构建与发布](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [Linux 内核 DSA 配置示例](https://docs.kernel.org/networking/dsa/configuration.html)

## 相关问题

- [友善之臂软路由接入办公室前，怎样避免测试 DHCP 干扰现网？](/zh/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [NanoPi 多网口设备能收到管理请求，为何回复从另一接口出去了？](/zh/articles/nanopi-policy-route-management-return/)
