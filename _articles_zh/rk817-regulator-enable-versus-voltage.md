---
title: RK817 的稳压器显示 1.8 V，为什么测点仍是 0 V？
description: 把 Linux 的输出电压设定、使能状态和电路板实测分开，定位外设上电问题。
excerpt: 把 Linux 的输出电压设定、使能状态和电路板实测分开，定位外设上电问题。
translation_key: rk817-regulator-enable-versus-voltage
slug: rk817-regulator-enable-versus-voltage
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: power
products: []
tags:
- RK817
- PMIC
- regulator
image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image_alt: 电压设定、稳压器输出和负载端三个读数对应不同的判断
---

## 找到同一条电源轨

从不工作的器件反向查原理图，记录它使用的电源网名、RK817 输出和中间的负载开关。到对应板卡修订的设备树中找到消费者的 supply 引用。Linux 的 regulator.N 序号可能改变，应按名称及关联关系匹配。

## 读取配置与使能信息

regulator_get_voltage 可以在输出关闭时仍返回已设定电压。若内核导出了状态或 debugfs 的 regulator_summary，记录读取时刻、使用计数和使能信息，并记下外设是否正在运行。共享电源可能有多个消费者，某一个驱动释放请求后仍可能保持开启。

```bash
for rail in /sys/class/regulator/regulator.*; do
  [ -r "$rail/name" ] || continue
  printf '%s: ' "$rail"
  cat "$rail/name"
done
# debugfs
cat /sys/kernel/debug/regulator/regulator_summary
```

![电压设定、稳压器输出和负载端三个读数对应不同的判断](/assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp)

## 用两个测点缩小范围

在同一个工作状态下先量稳压器输出，再量负载端。示例中，配置为 1.8 V、输出端确有 1.8 V 而负载端为 0 V，应优先查中间开关、跳线和供电路径。若瞬态掉压只在启动时出现，静态读数不足，可用示波器触发捕捉。

可以把休眠和唤醒各记一行，依次填入设定值、驱动的使能请求、输出端与负载端电压。如果问题只发生在唤醒期间，按同一触发点对齐波形，才能看出哪一级先失去供电。

## 技术依据与延伸阅读

- [Linux · Regulator Consumer Driver Interface](https://docs.kernel.org/power/regulator/consumer.html)
- [Linux · Regulator API](https://docs.kernel.org/driver-api/regulator.html)
- [Rockchip RK817 PMIC 完整开发指南：引脚、电源时序、DTS与调试](/zh/articles/123-rockchip-rk817-pmic/)
