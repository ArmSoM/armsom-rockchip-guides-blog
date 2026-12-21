---
title: 树莓派 Chromium 看板迁移到 Sige5，开机黑屏先查哪一层？
description: 浏览器在桌面双击能启动，加入开机任务却黑屏，常见原因是程序启动时还没有可用的图形会话。
excerpt: 浏览器在桌面双击能启动，加入开机任务却黑屏，常见原因是程序启动时还没有可用的图形会话。移植树莓派信息屏时，先识别目标镜像使用 Wayland 还是 X11，再确定谁负责登录、打开浏览器和恢复页面。
translation_key: pi-kiosk-wayland-startup
slug: pi-kiosk-wayland-startup
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- 树莓派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

移植树莓派信息屏时，先识别目标镜像使用 Wayland 还是 X11，再确定谁负责登录、打开浏览器和恢复页面。

## 先展示一个本地页面

准备一页带站点名称和当前时间的本地 HTML，在目标桌面会话中启动浏览器。能显示就证明浏览器和显示路径可用。换回远程页面后才失败，应检查 DNS、证书时间或网络准备时机。

## 避免依赖固定延时

若开机脚本靠设定“等十秒”，更换存储或断网就可能失败。让会话就绪后启动浏览器，并为网页加载失败准备本地提示。应用以专用普通用户运行，单独保存可清理的浏览器配置目录。

## 以现场故障作为验收场景

在开机时断开网络，再恢复网络，观察是否自动回到看板。另做一次显示器断开重接，检查窗口位置和全屏状态。开机、断网、换屏分别通过，才覆盖门店常见的三种现场情况。

## 在本地图形终端查看会话信息

~~~sh
printf '%s\n' "$XDG_SESSION_TYPE" "$WAYLAND_DISPLAY" "$DISPLAY"
~~~

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Raspberry Pi 硬件与系统配置](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Rockchip RK3588 与 RK3576 的 DRM KMS 多显示器启动](https://blog.armsom.org/zh/articles/007-drm-kms-multi-display/)

## 相关问题

- [香橙派数字标牌换电视后字体模糊，怎样查 EDID 和实际输出模式？](/zh/articles/orange-pi-signage-edid-fallback/)
- [Radxa 双屏看板重启后左右屏互换，怎样给显示器固定角色？](/zh/articles/radxa-dual-display-connector-identity/)
