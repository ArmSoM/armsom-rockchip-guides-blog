---
title: Radxa ROCK 5B 的 NVMe 里有系统，为什么还要看 SPI 启动程序？
description: 在 Radxa 官方描述的 ROCK 5B 独立 NVMe 启动方案中，SPI NOR 保存引导程序，SSD 保存系统。
excerpt: 在 Radxa 官方描述的 ROCK 5B 独立 NVMe 启动方案中，SPI NOR 保存引导程序，SSD 保存系统。给 SSD 写好镜像只完成其中一部分。判断“不能从 NVMe 启动”时，应先找启动链在哪里停下。
translation_key: radxa-rock5b-spi-nvme-boot-chain
slug: radxa-rock5b-spi-nvme-boot-chain
lang: zh
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

给 SSD 写好镜像只完成其中一部分。判断“不能从 NVMe 启动”时，应先找启动链在哪里停下。

## 让串口回答两个问题

冷启动查看早期引导是否出现，以及能否发现 NVMe 设备。若借助 SD 卡进入 Linux 后能看到 SSD，说明这一运行环境可以访问它。不能据此证明 SPI 中的引导程序也能从该盘启动。

## 标注每一段来自哪

记录启动程序版本、内核来源、根分区位置和确切盘型号。若插卡能启动、去卡不能启动，先查是借用了卡上引导程序，还是根分区也来自卡。更换启动程序前应保留厂家说明和可用恢复介质。

## 怎样迁移这一经验

在其他 RK3588 板上也可以画同一张启动链图，但 SPI 配置、工具和镜像应取自对应厂商。Sige7 使用哪种方案，要按自身板型的启动说明验证。

## 插卡与去卡分别记录

| 测试状态 | 最有用的事实 |
| --- | --- |
| 插卡冷启动 | 谁提供引导以及根分区来自哪 |
| 只装 NVMe 冷启动 | 早期引导能否找到盘 |
| Linux 已运行 | 当前系统能枚举哪块 NVMe |
| 断电恢复 | 是否仍从预定组合启动 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 官方常见问题](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Rockchip 启动固件与工具](https://github.com/rockchip-linux/rkbin)

## 相关问题

- [香橙派从 SD 克隆到 SSD，怎样确认系统真的从新盘运行？](/zh/articles/orange-pi-cloned-ssd-root-uuid/)
- [Radxa ROCK 5B 无法从卡启动，怎样区分 Maskrom 和 Loader？](/zh/articles/radxa-maskrom-loader-enumeration/)
