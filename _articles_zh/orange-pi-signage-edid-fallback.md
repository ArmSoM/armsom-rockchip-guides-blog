---
title: 香橙派数字标牌换电视后字体模糊，怎样查 EDID 和实际输出模式？
description: 同一套网页在电脑显示器上很锐利，接到电视却模糊，可能是输出模式、电视缩放或浏览器比例改变。
excerpt: 同一套网页在电脑显示器上很锐利，接到电视却模糊，可能是输出模式、电视缩放或浏览器比例改变。先对照 Orange Pi 读取到的模式和屏幕实际使用的时序，再改网页字号。部署到 ArmSoM 看板时可沿用这个测试。
translation_key: orange-pi-signage-edid-fallback
slug: orange-pi-signage-edid-fallback
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- 香橙派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

先对照 Orange Pi 读取到的模式和屏幕实际使用的时序，再改网页字号。部署到 ArmSoM 看板时可沿用这个测试。

## 保存一个基准画面

准备细线格、单像素边框和真实字号文字，分别在两块屏显示。查看 DRM 连接器状态、可选模式以及当前桌面输出模式。连接器列出了 1080p，不代表桌面当前就输出 1080p。

## 找出是谁做了缩放

若屏幕四条边框有一边被裁去，检查电视的过扫描或画面模式。边框完整但文字发虚时，比较桌面缩放、浏览器缩放和面板原生分辨率。通过中间转接器时，再做一次直连对照。

## 把断电顺序纳入验收

先开屏再开板、先开板再开屏各做一次，记录重新协商后的模式。商场统一断电恢复时，两台设备不会同时就绪。测试这个次序，比反复刷新网页更贴近现场。

## 查看 DRM 接口及模式列表

~~~sh
ls /sys/class/drm/
cat /sys/class/drm/card*-*/status
~~~

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Orange Pi 5 Plus 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Rockchip RK3588 与 RK3576 的 DRM KMS 多显示器启动](https://blog.armsom.org/zh/articles/007-drm-kms-multi-display/)

## 相关问题

- [树莓派 Chromium 看板迁移到 Sige5，开机黑屏先查哪一层？](/zh/articles/pi-kiosk-wayland-startup/)
- [Radxa 双屏看板重启后左右屏互换，怎样给显示器固定角色？](/zh/articles/radxa-dual-display-connector-identity/)
