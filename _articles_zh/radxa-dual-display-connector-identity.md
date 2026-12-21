---
title: Radxa 双屏看板重启后左右屏互换，怎样给显示器固定角色？
description: 售票终端的顾客屏和操作屏即使型号相同，业务角色也不能交换。
excerpt: 售票终端的顾客屏和操作屏即使型号相同，业务角色也不能交换。ROCK 5B 或 Sige7 构建双屏看板，应先决定角色由物理端口决定，还是跟随某一台显示器，然后让应用使用同一规则。
translation_key: radxa-dual-display-connector-identity
slug: radxa-dual-display-connector-identity
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

ROCK 5B 或 Sige7 构建双屏看板，应先决定角色由物理端口决定，还是跟随某一台显示器，然后让应用使用同一规则。

## 先采集可用于识别的信息

读取系统公开的连接器名称、连接状态和可用 EDID，记录物理接线。相同型号的屏可能没有可区分的序列号，显示服务器编号也可能随热插拔改变。将“每次开机都成立”的假设逐项试出来。

## 分别测试三种顺序

双屏同时开机、先开屏 A、先开屏 B，各检查登录界面、应用窗口和触摸设备绑定。必要时在测试画面分别显示醒目的角色名。若窗口正确但触控互换，输入映射还需单独处理。

## 给现场留一个确认动作

开机自检显示“顾客屏”和“操作屏”，由安装员按物理位置核对。若一台屏缺失，应用按事先定义的策略等待、降级或告警，避免把内部操作界面显示给顾客。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 系列硬件接口](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Rockchip RK3588 与 RK3576 的 DRM KMS 多显示器启动](https://blog.armsom.org/zh/articles/007-drm-kms-multi-display/)

## 相关问题

- [香橙派数字标牌换电视后字体模糊，怎样查 EDID 和实际输出模式？](/zh/articles/orange-pi-signage-edid-fallback/)
- [树莓派 Chromium 看板迁移到 Sige5，开机黑屏先查哪一层？](/zh/articles/pi-kiosk-wayland-startup/)
