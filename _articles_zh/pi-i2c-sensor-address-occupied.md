---
title: 树莓派 I²C 温度探头换到 Sige5，为什么看得到地址却读不到温度？
description: 总线上有响应、驱动已经绑定、能读到正确温度，是三个独立结论。
excerpt: 总线上有响应、驱动已经绑定、能读到正确温度，是三个独立结论。迁移树莓派探头时，把传感器准确型号、地址跳线和驱动名一起带到新板，可以减少只凭一个十六进制地址猜测故障的时间。
translation_key: pi-i2c-sensor-address-occupied
slug: pi-i2c-sensor-address-occupied
lang: zh
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- 树莓派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

迁移树莓派探头时，把传感器准确型号、地址跳线和驱动名一起带到新板，可以减少只凭一个十六进制地址猜测故障的时间。

## 先分清谁在使用设备

用 i2cdetect -l 查看系统公开的适配器，对照板卡手册确认实际接线。地址可能已被内核驱动占用，此时优先查驱动提供的 hwmon 或 IIO 接口。对带状态或敏感的器件，应按数据手册指定的寄存器读取，避免随意扫描。

## 从一笔读数追到单位

例如上层应用把 25000 显示成 25000 ℃，问题可能出在毫摄氏度换算。先查对应属性的单位，再把原始值、换算结果和参考温度并排保存。地址正确也不能代替器件身份和量程核对。

## 判断修复是否有效

在环境温度和经温和升温的两个状态采样，检查数值变化方向和更新周期。断电重启后重新读取一次，确保设备树声明、地址设置和应用权限都能随系统恢复。

## 查看适配器及已注册器件

~~~sh
i2cdetect -l
ls /sys/bus/i2c/devices/
~~~

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Raspberry Pi 硬件与系统配置](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Linux 内核 I²C 用户空间接口](https://docs.kernel.org/i2c/dev-interface.html)

## 相关问题

- [树莓派 SPI 小屏移植到 Rockchip，为什么有 spidev 还不显示？](/zh/articles/pi-spi-lcd-driver-binding/)
- [从 Radxa rsetup 转到 ArmSoM，怎样复现已启用的硬件配置？](/zh/articles/radxa-rsetup-overlay-equivalent/)
