---
title: NanoPi 多网口设备能收到管理请求，为何回复从另一接口出去了？
description: 多 WAN 或多个管理子网并存时，请求能进来，并不保证回复沿同一路返回。
excerpt: 多 WAN 或多个管理子网并存时，请求能进来，并不保证回复沿同一路返回。FriendlyELEC 或 ArmSoM 网关上遇到“本地看服务正常、特定网段却连不上”，可以从源地址、路由表和策略规则三处恢复真实路径。
translation_key: nanopi-policy-route-management-return
slug: nanopi-policy-route-management-return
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

FriendlyELEC 或 ArmSoM 网关上遇到“本地看服务正常、特定网段却连不上”，可以从源地址、路由表和策略规则三处恢复真实路径。

## 让内核给出选路结果

先确定客户端地址、管理服务监听地址和入接口。在对应网络命名空间查看 ip rule，并用 ip route get 结合实际目的地址、源地址查询。若策略还依赖标记，普通查询未必复现全部条件，应把规则与真实流量记录对照。

## 用一个测试客户端复查

在自有的隔离网络分别从两个网段请求同一服务，记录到达接口、选中的出口和返回源地址。检查是否存在相同网段被重复用于两个端口、策略优先级覆盖或上游只接受特定源地址。

## 先保住管理通道

在改动前保留本地控制台与原路由配置，小范围验证后再扩大。验收时既测默认出口切换，也测维修网段能否始终访问管理服务，避免网关“还能转发但无法维护”。

## 在自有实验网查看返回路径

~~~sh
ip rule show
ip route show table all
ip route get 192.0.2.50 from 192.0.2.1
~~~

示例地址属于文档网段，应替换为本机真实管理地址及有权测试的客户端地址。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [iproute2 路由查询手册](https://github.com/iproute2/iproute2/blob/main/man/man8/ip-route.8.in)
- [OpenWrt 多 WAN 与策略路由](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3)
- [OpenWrt mwan3 软件包](https://github.com/openwrt/packages/tree/master/net/mwan3)

## 相关问题

- [友善 NanoPi 双 WAN 切换，拔网线通过了还要测什么？](/zh/articles/nanopi-dual-wan-upstream-health/)
- [NanoPi 网口上的 LAN1 到底是哪个接口？用链路变化制作端口图](/zh/articles/nanopi-lan-port-physical-map/)
