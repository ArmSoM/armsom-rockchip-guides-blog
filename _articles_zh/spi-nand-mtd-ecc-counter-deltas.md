---
title: SPI NAND 的 corrected_bits 在涨，要换闪存吗？
description: 从 W25N 系列物料评估进入板级验证时，用同一 MTD 分区的前后读数解释 ECC 事件。
excerpt: 从 W25N 系列物料评估进入板级验证时，用同一 MTD 分区的前后读数解释 ECC 事件。
translation_key: spi-nand-mtd-ecc-counter-deltas
slug: spi-nand-mtd-ecc-counter-deltas
lang: zh
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SPI NAND
- ECC
- MTD
image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image_alt: 同一 MTD 采样区间内只有纠正位数增加了 6。
---

## 先认清计数对象

从 /proc/mtd 对照分区名，再读对应 mtdX 的 name 和 type；相邻设备可能是另一分区或另一颗芯片。corrected_bits 统计已纠正的位数，ecc_failures 统计不可纠正的 ECC 事件，bad_blocks 是坏块计数。三个字段的单位不同。

## 做一次可比较的读取

在同一次启动中，记录业务实际读取的分区、数据范围、字节数和两次采样时刻。例：corrected_bits 从 17 到 23，ecc_failures 仍为 0，bad_blocks 一直是 2。可报告这段时间新增 6 个纠正位，未观察到不可纠正事件；累计的 2 个坏块不能据此判定为新增。

![同一 MTD 采样区间内只有纠正位数增加了 6。](/assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp)

*同一 MTD 采样区间内只有纠正位数增加了 6。*

```bash
cat /proc/mtd
m=/sys/class/mtd/mtd0
for key in name type corrected_bits ecc_failures bad_blocks; do
  if [ -r "$m/$key" ]; then
    printf '%s: ' "$key"
    cat "$m/$key"
  fi
done
```

## 何时升级调查

若不可纠正计数增长且业务读失败，保留错误位置、内核日志和控制器配置，按该颗粒资料核对 ECC。单靠累计纠正位数很难推断剩余寿命，后台读取也会影响观察区间。示例只读取统计文件。先在目标内核确认字段可用，设备编号请替换为实际分区。

纠正 6 个位并不等于某个 ECC 步长内出现 6 个错误。这些纠正可能分布在多个页、多个步长或多次读取。要判断距单步纠错上限多远，还需控制器提供更细的记录。

**两块 NAND 分别多纠正了 6 位，能据此选出更健康的一块吗？**

把读取量也记下来。例如 A 板读了 16 MiB，B 板读了 128 MiB，两次“+6”对应的负载不同。先统一读取范围、次数和 ECC 配置，再分别比较纠正与不可纠正计数的增量。

## 技术依据与延伸阅读

- [Linux · MTD sysfs ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-class-mtd)
- [Rockchip Flash 认可器件清单：SPI NOR、SPI NAND 与 SLC](/zh/articles/028-rockchip-flash-avl/)
