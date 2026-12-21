---
title: Radxa 风扇能转却压不住温度，怎样核对 PWM 控制和转速反馈？
description: 风扇通电旋转只说明电机得到电源。
excerpt: 风扇通电旋转只说明电机得到电源。控速还取决于风扇类型、接口定义、驱动策略和气流方向。购买 ROCK 5B 或 Sige7 风扇时，应按准确板型核对电压、插座针序及风扇是否支持测速或调速。
translation_key: radxa-fan-pwm-tach-verification
slug: radxa-fan-pwm-tach-verification
lang: zh
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

控速还取决于风扇类型、接口定义、驱动策略和气流方向。购买 ROCK 5B 或 Sige7 风扇时，应按准确板型核对电压、插座针序及风扇是否支持测速或调速。

## 把控制与反馈分成两列

确认板上可输出什么控制信号、风扇能接受什么输入，以及是否有转速反馈。两线、三线和四线风扇的可能功能不同，不能仅凭导线颜色判断。没有转速反馈时，要用其他方式观察转速或温度响应。

## 验证温控曲线的两个区间

冷启动留意风扇的低速行为，再运行固定负载观察升温后是否改变转速。若转速增加但温度仍高，检查散热器接触和进出风路径。若控制值变化而转速始终不动，回查针脚、风扇规格及驱动。

## 让停转也能被发现

在受控测试中检查系统如何报告风扇失效，关注处理器限频和告警是否按设计发生。整机测试表应写明环境温度、装壳状态、负载以及控制和反馈各自的证据。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 系列硬件接口](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Linux 内核温控接口](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## 相关问题

- [Rockchip 板编译越久越慢，如何区分温控、缺内存和磁盘等待？](/zh/articles/rockchip-build-slowdown-thermal-io/)
- [友善之臂无风扇网关装配电柜，如何制定柜内热测试？](/zh/articles/nanopi-fanless-cabinet-derating/)
