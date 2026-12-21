---
title: 友善之臂无风扇网关装配电柜，如何制定柜内热测试？
description: 金属壳能散热，并不意味着在密闭电柜里仍有足够温差把热量带走。
excerpt: 金属壳能散热，并不意味着在密闭电柜里仍有足够温差把热量带走。选 NanoPi 或 ArmSoM 工业终端时，先掌握柜内温度、相邻热源、安装方向与连续工作时间，再设定长时负载测试。
translation_key: nanopi-fanless-cabinet-derating
slug: nanopi-fanless-cabinet-derating
lang: zh
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Forge1
tags:
- 友善之臂
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

选 NanoPi 或 ArmSoM 工业终端时，先掌握柜内温度、相邻热源、安装方向与连续工作时间，再设定长时负载测试。

## 让测试接近实际热源

用最终机壳、安装支架和线缆，保留附近电源和其他设备发热的影响。分别记录柜内环境、SoC 和必要的存储温度。芯片结温、外壳表面温度与产品标称环境温度是不同量，不能直接替代。

## 把业务负载跑到趋稳

以真实转发、记录、加密或本地应用组合运行，观察频率、错误计数和软件响应随时间变化。短时高分与长期稳定处理能力应分开记录。若环境持续升温，还应延长测试或重新布置散热。

## 根据观测决定改哪里

若柜内整体温度过高，优先改善柜体通风或热源位置。若壳体较凉而 SoC 很热，再检查导热接触。对外公布验收条件时列明实测配置和工况，不能据一次测试承诺整个工业温度范围。

## 板卡与技术资料

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 硬件与接口手册](https://docs.armsom.org/zh/armsom-forge1) · [Forge1 产品页](https://www.armsom.org/product-page/forge1)
- [FriendlyELEC NanoPi R6S 手册](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [Linux 内核温控接口](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## 相关问题

- [Rockchip 板编译越久越慢，如何区分温控、缺内存和磁盘等待？](/zh/articles/rockchip-build-slowdown-thermal-io/)
- [Radxa 风扇能转却压不住温度，怎样核对 PWM 控制和转速反馈？](/zh/articles/radxa-fan-pwm-tach-verification/)
