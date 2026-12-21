---
title: "YMUS9B2TE3A2C1 与 YMUS9B4TF2D1C1 都是 256 GB，RK3576 能直接换料吗？"
description: "对照 Rockchip UFS AVL V1.04 的两行 YMTC 器件记录，核对 UFS 版本、供电轨与 RK3576 适配状态。"
excerpt: "对照 Rockchip UFS AVL V1.04 的两行 YMTC 器件记录，核对 UFS 版本、供电轨与 RK3576 适配状态。"
translation_key: "rk3576-ymtc-ufs-power-rails"
slug: "rk3576-ymtc-ufs-power-rails"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "storage"
products: []
tags: ["RK3576", "UFS", "YMTC", "AVL"]
image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image_alt: "两款 YMTC UFS 的 VCC、VCCQ、VCCQ2 对照"
---

只看到采购单上的“长江存储 256 GB”还不能批准替换。Rockchip 的 RK3576 UFS 清单同时列出了 **YMUS9B2TE3A2C1** 和 **YMUS9B4TF2D1C1**。两行的容量相同，供电栏却给出了两套不同的值。评审时把这几列放在一起，比从商品标题判断兼容性可靠得多。

| Rockchip AVL V1.04 栏目 | YMUS9B2TE3A2C1 | YMUS9B4TF2D1C1 |
| --- | --- | --- |
| 容量与组织 | 256 GB，512 Gb TLC × 4 | 256 GB，512 Gb TLC × 4 |
| UFS 版本 | 2.2 | 3.1 |
| VCC | 3.3 V | 2.5 V |
| VCCQ / VCCQ2 | — / 1.8 V | 1.2 V / — |
| 温度栏 / RK3576 栏 | −25 至 85 °C / T/A | −25 至 85 °C / T/A |

横线沿用参考表，表示该栏未列电压。给原理图签字前，仍要查该完整料号的数据手册和引脚定义。尤其要核对主电源与 I/O 电源分别连到哪一组球脚；两个料号都出现在同一 SoC 列，不足以证明能焊到同一版本 PCB 上。[Rockchip UFS 表及状态图例](/zh/articles/030-rockchip-ufs-avl/)

![两款 YMTC UFS 的 VCC、VCCQ、VCCQ2 对照](/assets/guides-20261208/ymtc-ufs-rails.webp)

## 把“支持 RK3576”落到具体板号

第一步，让采购提供原厂完整订货号、封装图及数据手册版本。第二步，在原理图上标出存储器每一路电源、对应稳压器、可输出电压和上电顺序。第三步，比对封装尺寸、焊球间距、关键电源脚与高速差分信号走向。若需要改电源或 PCB，把它列为新硬件版本评估；混用同一 BOM 会让生产和返修很难区分。

## 样品验收要覆盖断电后的首次识别

保存引导固件和内核版本，记录冷启动、热重启、系统识别容量以及实际协商的链路信息。用非生产数据覆盖读写和断电恢复场景，保留失败时的日志。采购替换、原理图审核与软件识别是三个独立的结果，可以分别签收。标准 ArmSoM CM5 的存储配置请查模块文档，以上两行适合评估自研 RK3576 底层硬件，不能据此给现有 CM5 下 UFS 升级订单。[ArmSoM CM5 存储配置](https://docs.armsom.org/armsom-cm5)
