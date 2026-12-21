---
title: NanoPi 网口上的 LAN1 到底是哪个接口？用链路变化制作端口图
description: FriendlyELEC 机壳丝印、Linux 的接口名和业务的 WAN/LAN 角色，是三套不同标识。
excerpt: FriendlyELEC 机壳丝印、Linux 的接口名和业务的 WAN/LAN 角色，是三套不同标识。尤其在更换固件或换板时，按经验把 eth0 当 WAN 可能把管理服务放到错误的网络。先在脱离生产网络的样机上建立对应关系。
translation_key: nanopi-lan-port-physical-map
slug: nanopi-lan-port-physical-map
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

尤其在更换固件或换板时，按经验把 eth0 当 WAN 可能把管理服务放到错误的网络。先在脱离生产网络的样机上建立对应关系。

## 一次只接一根线

接入本地控制台，运行 ip monitor link，再将测试线逐个插入物理口，观察哪个接口的载波状态变化。同步读取 MAC 与协商速率。若使用交换芯片或 DSA，记录用户端口和桥的关系，避免把桥当成一个物理插口。

## 再决定角色

在图中标出“靠电源口”“靠 USB”等可见位置，以及当前固件接口名。根据项目分配外网、内部网络和维护网络，并分别用一台测试机验证获址、路由和管理访问范围。

## 固件升级后重复一次

保存板号、机壳版本、固件版本和端口照片。升级后若命名发生变化，按链路实测结果更新配置。这个端口图也能直接用于指导没有显示器的网关换线维护。

## 在本地控制台观察插拔对应关系

~~~sh
ip -br link
ip monitor link
~~~

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R6S 手册](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [iproute2 链路管理手册](https://github.com/iproute2/iproute2/blob/main/man/man8/ip-link.8.in)

## 相关问题

- [友善之臂 NanoPi R6S 与 Sige7 做网关，第三个网口能省下什么？](/zh/articles/friendlyelec-r6s-sige7-network-roles/)
- [FriendlyWrt 的 Tagged、Untagged 和 PVID，接交换机时怎样填？](/zh/articles/friendlywrt-vlan-tagged-untagged-port/)
