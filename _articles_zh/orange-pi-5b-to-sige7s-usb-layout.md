---
title: 香橙派 5B 项目换 Sige7S，怎样核对 USB 外设能否同时工作？
description: 两块板都采用 RK3588S，机壳之外的 USB 连接却由各自的板级设计决定。
excerpt: 两块板都采用 RK3588S，机壳之外的 USB 连接却由各自的板级设计决定。扫码器、相机和 USB 盘各自单独能用，并不能预测三者同时工作。换板前应该画出实际使用的端口和上行拓扑。
translation_key: orange-pi-5b-to-sige7s-usb-layout
slug: orange-pi-5b-to-sige7s-usb-layout
lang: zh
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7S
tags:
- 香橙派
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

扫码器、相机和 USB 盘各自单独能用，并不能预测三者同时工作。换板前应该画出实际使用的端口和上行拓扑。

## 把外设按业务分组

先记每个外设对供电、峰值带宽和时延的需求。在两块板上分别用 lsusb -t 记录设备挂在哪个控制器或集线器、协商速率多少。外壳颜色与连接器形状不能代替枚举结果。

## 制造业务重叠的时刻

保持相机采集，在 USB 盘写入测试文件，同时连续读取扫码器。记录相机掉帧、输入漏报、USB 复位和文件校验。若单独测试都合格、并发时异常，换端口或有独立供电的外设做对照。

## 交付端口分配图

给通过的组合画图并标定物理位置，例如“相机接靠近网口的一侧”。换了集线器或机壳前置延长线后重新验证，不能只凭板名沿用上一版端口安排。

## 列出 USB 拓扑再插入业务外设

~~~sh
lsusb -t
journalctl -k -b
~~~

## 板卡与技术资料

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7s) · [Sige7S 产品页](https://www.armsom.org/sige7s)
- [Orange Pi 5B 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Linux 内核 USB 文档](https://docs.kernel.org/driver-api/usb/index.html)
- [Orange Pi 5 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## 相关问题

- [树莓派 5 接 USB 硬盘偶发重启，怎样分清电源和硬盘盒问题？](/zh/articles/pi5-usb-ssd-power-transients/)
- [香橙派 5B 裸板 Wi-Fi 正常，装进金属机箱后掉线怎么查？](/zh/articles/orange-pi-5b-wifi-cabinet-antenna/)
