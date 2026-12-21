---
title: Radxa ROCK 5B 和 5B+ 能共用机壳吗？用接口基准评审
description: 板名只差一个加号，机箱开孔却可能决定整套设计能否复用。
excerpt: 板名只差一个加号，机箱开孔却可能决定整套设计能否复用。评审 ROCK 5B、5B+ 或将同一款工业外壳改装成 ArmSoM 终端时，先确定 PCB 修订版，取得对应机械图和接口布局，再决定能否沿用模具。
translation_key: radxa-rock5b-plus-enclosure-reuse
slug: radxa-rock5b-plus-enclosure-reuse
lang: zh
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

评审 ROCK 5B、5B+ 或将同一款工业外壳改装成 ArmSoM 终端时，先确定 PCB 修订版，取得对应机械图和接口布局，再决定能否沿用模具。

## 确定孔位的坐标基准

以一个明确的安装孔中心为原点，量网口、USB、显示口中心和 PCB 边缘。不同图纸的视角可能互为镜像，对照图时同时标出第一脚与元器件面。孔位能对上也要看插头能否完全插入。

## 检查装上配件后的体积

纳入 SSD、散热器、风扇、天线尾线，以及电源线和 HDMI 线的弯曲半径。排线需要从机壳侧边折返时，画出实际路径。装配过程同样重要，最后一颗螺丝能不能拧紧也要验证。

## 做可复查的判定

用等比例开孔样板或初版机壳试装，记录每个接口能插拔、锁紧及拆卸的结果。只有固定孔一致时可复用部分支架，能否复用整壳仍取决于全部外部接口和散热条件。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 系列说明](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)
- [Radxa ROCK 5B 系列硬件接口](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)

## 相关问题

- [树莓派 40 针 HAT 能装到 ArmSoM 吗？先量这四个位置](/zh/articles/pi-hat-standoff-pin-clearance/)
- [香橙派散热器标称适配，为什么装壳仍会顶住 SSD？](/zh/articles/orange-pi-heatsink-case-clearance/)
