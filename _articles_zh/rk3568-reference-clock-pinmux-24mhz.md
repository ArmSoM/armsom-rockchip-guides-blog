---
title: RK3568 时钟树显示 24 MHz，引脚上为什么没有波形？
description: 调试外设参考时钟时，Linux 列出的频率、引脚复用状态和负载端波形是三份不同的证据。以 Sige3 对应的 RK3568 系列为例，逐段核对这条路径。
excerpt: 调试外设参考时钟时，Linux 列出的频率、引脚复用状态和负载端波形是三份不同的证据。以 Sige3 对应的 RK3568 系列为例，逐段核对这条路径。
translation_key: rk3568-reference-clock-pinmux-24mhz
slug: rk3568-reference-clock-pinmux-24mhz
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568
- CLK_WIFI
- Pinmux
image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image_alt: 从时钟提供者到外设，逐段核对频率、引脚归属和实际周期。
---

## 先确定哪根线应该有时钟

从外设的时钟输入脚沿原理图回查 SoC 焊球、复用功能和中间器件。指南的 RK3568 示例使用 PMUCRU 的 `CLK_WIFI`。请先确认你的板型实际引出了对应信号且没有其他功能占用。普通 GPIO 未必支持时钟输出。

## 在外设工作时读两处状态

在已有 `debugfs` 读取权限的调试系统上，分别在外设空闲和运行时采集下列信息。查看 `clk_summary` 中的父时钟、频率和使能计数，再到 `pinmux-pins` 查对应引脚归属。搜不到字符串时，按当前 BSP 的时钟名和引脚号查完整列表。

```bash
cd /sys/kernel/debug || exit 1
grep -iE 'wifi|clkout|cifout' clk/clk_summary
grep -iE 'wifi|clkout|cifout' pinctrl/*/pinmux-pins
```

![从时钟提供者到外设，逐段核对频率、引脚归属和实际周期。](/assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp)

*从时钟提供者到外设，逐段核对频率、引脚归属和实际周期。*

## 用周期验证探头下的信号

24 MHz 对应约 41.67 ns。用合适的低负载探头和短接地测量可用测试点，再比较外设端。若源端有时钟而负载端没有，沿途查串联电阻、缓冲器使能和焊接。若只在空闲时消失，先看驱动的电源管理策略。

若故障只出现在上电后，改用外设复位释放沿触发，记录时钟第一次稳定的时刻。将两者的先后关系与外设手册的启动要求对照，能发现系统启动完成后才测量时漏掉的问题。

**写了 `assigned-clock-rates` 还需要驱动吗？**

该属性设置目标频率。还要核对谁在申请和使能时钟、谁配置引脚，以及外设在哪个阶段需要连续时钟。

## 技术资料与延伸阅读

- Rockchip GPIO Output Clocks V1.1.0 · RK-KF-YF-174 · 第 17–18 页
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 硬件文档](https://docs.armsom.org/armsom-sige3)
- [Rockchip GPIO 输出时钟：引脚映射、DTS 与测试](/zh/articles/034-rockchip-gpio-output-clocks/)
- [Linux · Common Clock Framework](https://docs.kernel.org/driver-api/clk.html)
- [Linux · pinctrl](https://www.kernel.org/doc/html/latest/driver-api/pin-control.html)
