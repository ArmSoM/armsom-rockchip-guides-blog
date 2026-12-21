---
title: 16 MiB 的 SPI NAND 分区，能放下 15.5 MiB 的镜像吗？
description: 擦除块为 128 KiB 时，按瑞芯微开源 NAND 方案示例预留 5 块，16 MiB 分区只剩 15.375 MiB 的预算。15.5 MiB 的镜像已经多占一块。
excerpt: 擦除块为 128 KiB 时，按瑞芯微开源 NAND 方案示例预留 5 块，16 MiB 分区只剩 15.375 MiB 的预算。15.5 MiB 的镜像已经多占一块。
translation_key: spi-nand-partition-eraseblock-budget
slug: spi-nand-partition-eraseblock-budget
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM1
tags:
- SPI NAND
- MTD
- UBI
image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image_alt: 128 个物理块中预留 5 块，镜像需要的 124 块比预算多一块。
---

## 先看擦除块大小

在使用原生 MTD 的 SLC NAND 或 SPI NAND 板上，先从 `/proc/mtd` 找到目标分区，再把命令里的 `mtd0` 换为对应编号。sysfs 的 `erasesize` 以字节为单位。此算法不适用于 eMMC 逻辑分区，也不能直接套到 SPI NOR。

## 把字节换成整块

指南建议每个分区先留 3 至 4 块，超过 10 MB 时参考 4 加总块数的 1%。这里沿用指南对 128 块分区取 5 块的示例。15.5 MiB 需要 124 块，和 5 块余量合计需要 129 块。下面尚未计入文件系统开销。

```bash
cat /proc/mtd
cat /sys/class/mtd/mtd0/erasesize
```

![128 个物理块中预留 5 块，镜像需要的 124 块比预算多一块。](/assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp)

*128 个物理块中预留 5 块，镜像需要的 124 块比预算多一块。*

## 再看整颗芯片的尾部

该方案还用芯片最后 4 个物理块保存全局坏块表。最后一个用户分区应在这段区域之前结束。检查分区起点是否按擦除块对齐，并给升级镜像留增长空间。使用 UBI 时另按实际可用逻辑块核算。

做 CM1 定制项目时，先确认目标介质确实是原生 NAND。若擦除粒度从 128 KiB 换到 256 KiB，同一分区只剩 64 块，旧的容量表必须重算。

**一块样板能写进去就可以量产吗？**

一次成功只能说明那块样板当时能装下。量产前要检查不同坏块分布、最大版本镜像以及升级和恢复是否都保有余量。

## 技术资料与延伸阅读

- Rockchip Flash Open Source Solution 开发指南 V3.22.0 · RK-KF-YF-314 · 第 17 页
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 硬件文档](https://docs.armsom.org/armsom-cm1)
- [SPI NAND 的 corrected_bits 在涨，要换闪存吗？](/zh/articles/spi-nand-mtd-ecc-counter-deltas/)
- [Linux · UBI](https://docs.kernel.org/filesystems/ubifs.html)
