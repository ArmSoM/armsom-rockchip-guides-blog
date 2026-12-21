---
title: 友善 NanoPi 双 WAN 切换，拔网线通过了还要测什么？
description: 拔掉主 WAN 的网线只能验证本地链路失效。
excerpt: 拔掉主 WAN 的网线只能验证本地链路失效。现场更常见的是光猫和网口都亮着，上游却无法到达业务服务。验收 NanoPi 多 WAN 网关时，要分别验证链路故障、上游故障和恢复主线后的状态。
translation_key: nanopi-dual-wan-upstream-health
slug: nanopi-dual-wan-upstream-health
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

现场更常见的是光猫和网口都亮着，上游却无法到达业务服务。验收 NanoPi 多 WAN 网关时，要分别验证链路故障、上游故障和恢复主线后的状态。

## 定义“外网正常”的含义

根据业务选择多个合适的健康检查目标，控制探测频率与失败次数，避免单个公共服务波动就切线。区分线路可达、DNS 可用和应用服务可用。若两线共用同一上级设备，也要标明共同故障点。

## 测两种会话

在测试环境建立一个持续连接，并周期性发起新的短请求。切换公网出口后，旧连接可能因地址变化需要重建。新请求恢复的时间和旧任务恢复的时间应该分别记录。核对应用是否安全重试未完成操作。

## 复测来回抖动

恢复主线路后观察是否立即切回、会不会在边界状态频繁往返。记录两条 WAN 的实际角色、健康阈值、切换窗口和需要人工处理的任务，让现场对“自动切换”有明确预期。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [OpenWrt 多 WAN 与策略路由](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3)
- [FriendlyELEC NanoPi R6S 手册](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [OpenWrt mwan3 软件包](https://github.com/openwrt/packages/tree/master/net/mwan3)

## 相关问题

- [NanoPi 多网口设备能收到管理请求，为何回复从另一接口出去了？](/zh/articles/nanopi-policy-route-management-return/)
- [FriendlyWrt 开 SQM 后测速降低，语音为什么反而更稳？](/zh/articles/friendlywrt-sqm-loaded-latency/)
