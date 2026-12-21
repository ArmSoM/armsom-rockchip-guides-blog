---
title: 友善之臂软路由接入办公室前，怎样避免测试 DHCP 干扰现网？
description: 一台预配置的测试网关可能在开机后主动发放地址。
excerpt: 一台预配置的测试网关可能在开机后主动发放地址。为 NanoPi 或 ArmSoM 验证 FriendlyWrt/OpenWrt 的 DHCP，先用独立交换机或直连测试笔记本搭建隔离网段，让实验不影响办公室的正常网关与打印设备。
translation_key: friendlywrt-dhcp-second-router-isolated-test
slug: friendlywrt-dhcp-second-router-isolated-test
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

为 NanoPi 或 ArmSoM 验证 FriendlyWrt/OpenWrt 的 DHCP，先用独立交换机或直连测试笔记本搭建隔离网段，让实验不影响办公室的正常网关与打印设备。

## 从一台客户端观察租约

记录客户端获得的地址、掩码、默认网关、DNS 和租期，并在网关端查对应租约。能打开管理页面只说明本地可达，不能证明默认出口或 DNS 配置正确。测试 DHCP 时关闭客户端其他上网连接，避免路径混淆。

## 确认上行和下行边界

把上行接到指定端口前，复查接口所属区域和 DHCP 服务绑定。双网口设备如果插反，测试端可能得不到预期地址，现网也可能看到多余广播。使用物理端口图和单根测试线先核对身份。

## 切换后做一份租约抽查

在受控上线窗口选一台普通终端重新获取地址，核对颁发者和预期服务。保留原配置快照与退回步骤，配置变更时才知道需要恢复哪一侧。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [OpenWrt DHCP 与 DNS 配置](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [FriendlyELEC 的 FriendlyWrt 构建与发布](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt 默认 DHCP 配置](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## 相关问题

- [FriendlyWrt 配置从 NanoPi 搬到新网关，哪些内容适合逐项迁？](/zh/articles/friendlywrt-cross-device-config-migration/)
- [FriendlyWrt 内网访问 NAS 域名绕到公网，怎样查本地 DNS？](/zh/articles/friendlywrt-local-dns-split-horizon/)
