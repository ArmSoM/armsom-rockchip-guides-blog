---
title: 四块 SATA 硬盘都认到了，为什么并发读取没有快四倍？
description: 在 RK3568 的原生 SATA 端口后接倍增器，四块盘可能共用一条上行链路。先画清布线，再决定是否需要调整 FBS。
excerpt: 在 RK3568 的原生 SATA 端口后接倍增器，四块盘可能共用一条上行链路。先画清布线，再决定是否需要调整 FBS。
translation_key: rk3568-sata-multiplier-fbs-throughput
slug: rk3568-sata-multiplier-fbs-throughput
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige3
tags:
- RK3568
- SATA
- FBS
image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image_alt: 四路同时读取按同一时间窗口求和，单盘峰值之和只作参照。
---

## 确认硬盘如何接到主控

从原理图找到 SATA 控制器、端口倍增器和各盘。再用下面的命令核对传输类型与协商速率。若看到 USB 桥或独立 PCIe 控制器，就换用对应拓扑分析。Sige3 的 M.2 插槽不支持 SATA SSD。

## 区分单盘速度和阵列总量

先分盘读取相同大小的测试文件，再让四路同时读同样长的时间。使用相同块大小和直接读取方式，保留各盘吞吐、延迟和复位日志。假设各盘单跑都是 200 MB/s，并发时各为 125 MB/s，总量就是 500 MB/s。

```bash
lsblk -d -o NAME,TRAN,MODEL
dmesg | grep -Ei 'ahci|pmp|fbs|sata link|reset'
```

![四路同时读取按同一时间窗口求和，单盘峰值之和只作参照。](/assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp)

*四路同时读取按同一时间窗口求和，单盘峰值之和只作参照。*

## 从日志决定下一步

总量稳定且各盘接近时，检查共享链路及基于 FIS 的切换功能。RK356X 参考方案在 4.19、5.10 侧重内核驱动和设备树，6.1 还要检查 U-Boot。如果某一盘总是落后，交换盘位，观察问题跟盘走还是跟端口走。

判读时不要只看总数。四盘分别为 200、150、140、10 MB/s 时合计也有 500 MB/s，却需要优先找出第四路异常的原因。

**FBS 能把一条链路变成四条吗？**

不能。它能改善多盘命令调度。若有链路反复复位，先排查供电、线缆和倍增器复位信号。

## 技术资料与延伸阅读

- Rockchip Linux SATA 开发指南 V2.4.0 · RK-KF-YF-148 · 第 3–5、9–10 页
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 硬件文档](https://docs.armsom.org/armsom-sige3)
- [Rockchip Linux SATA 完整开发指南：DTS、U-Boot、速率限制与 FBS](/zh/articles/104-rockchip-sata/)
- [Linux · libATA](https://docs.kernel.org/driver-api/libata.html)
