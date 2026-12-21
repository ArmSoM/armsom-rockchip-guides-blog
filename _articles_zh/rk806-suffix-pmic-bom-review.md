---
title: RK806 后缀能省吗？用 RK3576 和 RK3588 审一遍电源 BOM
description: 采购单只写 RK806，评审时就少了判断依据。把 SoC 全称、电源芯片后缀、数量和同一方案的外部稳压器放到一行，能提前发现不少替料问题。
excerpt: 采购单只写 RK806，评审时就少了判断依据。把 SoC 全称、电源芯片后缀、数量和同一方案的外部稳压器放到一行，能提前发现不少替料问题。
translation_key: rk806-suffix-pmic-bom-review
slug: rk806-suffix-pmic-bom-review
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- CM5
- Sige7
tags:
- RK806
- PMIC
- RK3576
- RK3588
image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image_alt: 匹配表节选，每行独立阅读，不能据此直接代料。
---

## 先查表头和完整型号

文件封面是 V1.14，内页匹配表标为 V4.26。表中 RK3576/J/S 一行列出 RK806S-5，RK3576M 对应 RK806M-5。RK3572 也列有 RK806S-5。共用料号并不代表外围电路能整套照搬。

## 同一行横着读

RK3588 有一行写着两颗 RK806-2。另一行 RK3588/J/S 把 RK806-1 和外部 RK860 组合列出。若把两行拼在一起，只在 BOM 中把两颗改成一颗，哪些电源轨改由外部器件供应就无从追踪。

![匹配表节选，每行独立阅读，不能据此直接代料。](/assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp)

*匹配表节选，每行独立阅读，不能据此直接代料。*

## 替料单要带哪些证据

为每条电源轨列出输出通道、目标电压、峰值电流、上电顺序和软件节点。逐项复核封装、OTP 默认值与启动阶段驱动。先验证冷启动和休眠恢复，再记录高负载下的电压和温升。

例如，原理图标有 U12 和 U13，采购表却把两者汇总为一行。要求替料人分别标出两颗芯片供电的网络，再把每个网络追到替代方案的输出脚。只要有一条网络没有归属，评审就还缺一项证据。

**做 CM5 底板也要选这套 PMIC 吗？**

先划出模块边界。底板评审以模块供电输入和外设负载为准，模块内部的电源组合由对应版本的模块设计决定。

## 技术资料与延伸阅读

- Rockchip SOC & PMIC Matching Solution V1.14 · V4.26 · 第 2–3 页
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 硬件文档](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)
- [RK3576 与 RK806S-5：PMIC 选型、控制引脚和反馈设计](/zh/articles/rk3576-rk806s5-pmic-design/)
