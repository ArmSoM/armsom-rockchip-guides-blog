---
title: Radxa ROCK 5 做本地数据库，SSD 降速和 SoC 限频怎么分开测？
description: 机壳升温后数据库响应变慢，热源可能是 SoC，也可能是紧贴 PCB 的 NVMe SSD。
excerpt: 机壳升温后数据库响应变慢，热源可能是 SoC，也可能是紧贴 PCB 的 NVMe SSD。ROCK 5 或 Sige7 的存储测试应分别观察盘控制器与 SoC 的温度和吞吐变化。只给 CPU 换散热器未必解决持续写入问题。
translation_key: radxa-rock5-nvme-thermal-placement
slug: radxa-rock5-nvme-thermal-placement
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

ROCK 5 或 Sige7 的存储测试应分别观察盘控制器与 SoC 的温度和吞吐变化。只给 CPU 换散热器未必解决持续写入问题。

## 在同一时间线上记数

若 SSD 和驱动支持，用 nvme smart-log 读取温度和相关健康信息，同时记录 SoC 温度、CPU 频率、存储等待及数据库提交耗时。传感器类型与阈值随器件变化，不宜直接用不同设备的温度值排名。

## 分离缓存耗尽和热影响

在干净测试数据上比较短写入、持续写入及降温后复测。盘内部快速缓存耗尽也会导致速率台阶式下降。保持相同写入量和盘剩余空间，更换风道后再比较，证据会比一次拷贝清晰。

## 记录用户真正等待的量

以事务提交的高分位耗时和后台清理期间的响应为指标，同时记录盘型号、固件与安装位置。报告中同时列明两处温度，维护团队就知道应更换风道还是重新选择存储配置。

## 用两套时间序列拆分瓶颈

| 观测组合 | 后续优先查 |
| --- | --- |
| SoC 限频且盘温平稳 | CPU 侧负载与整机散热 |
| 盘写入持续降速且盘温升高 | 盘散热及温控 |
| 盘温平稳但写入量到某门槛后降速 | 缓存与盘剩余空间 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 官方常见问题](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Linux NVMe 命令行工具与文档](https://github.com/linux-nvme/nvme-cli)

## 相关问题

- [Rockchip 板编译越久越慢，如何区分温控、缺内存和磁盘等待？](/zh/articles/rockchip-build-slowdown-thermal-io/)
- [香橙派 NAS 大文件很快、照片目录很慢，换 Sige7 前该测什么？](/zh/articles/orange-pi-smb-fast-big-slow-small/)
