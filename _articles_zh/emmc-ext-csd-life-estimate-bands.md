---
title: eMMC 还能用多久？读懂 EXT_CSD 寿命区间与 PRE_EOL_INFO
description: 把两项寿命估计和备用块预警放在同一份巡检记录中，避免换算出虚假的剩余天数。
excerpt: 把两项寿命估计和备用块预警放在同一份巡检记录中，避免换算出虚假的剩余天数。
translation_key: emmc-ext-csd-life-estimate-bands
slug: emmc-ext-csd-life-estimate-bands
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- eMMC
- EXT_CSD
- PRE_EOL_INFO
image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image_alt: eMMC 的 A、B 寿命区间与备用块预警并列显示，三个值独立解释
---

## 先识别板上真正的 eMMC

在 Linux 上先用 lsblk 找到目标设备，核对 sysfs 的 type 和 CID，再读取整颗 MMC 设备的 EXT_CSD。板上的 microSD 也可能叫 mmcblk0，编号不是识别依据。本文示例只读取已有字段，无需改动设备配置。

## 读区间，不猜精确百分比

支持这些字段的器件分别报告寿命类型 A 和 B。0x01 表示估计已用寿命处于 0–10% 区间，0x02 是 10–20%，依此类推；0x00 表示未定义。A、B 所对应的存储区域应查该料号资料，不要把两数相加或平均成设备剩余寿命。

```bash
lsblk -o NAME,TYPE,SIZE,MODEL
cat /sys/block/mmcblk0/device/type
cat /sys/block/mmcblk0/device/cid
sudo mmc extcsd read /dev/mmcblk0 | grep -Ei 'life.*time|pre.?eol'
```

![eMMC 的 A、B 寿命区间与备用块预警并列显示，三个值独立解释](/assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp)

## 怎样写一份巡检结论？

例如 A=0x02、B=0x01、PRE_EOL_INFO=0x01，分别记录两个区间及备用块状态正常。PRE_EOL_INFO 的正常、警告和紧急分级反映备用块情况，与寿命估计是不同信号。对同一 CID 定期采样，同时核对工作负载、读写错误和备份；没有这些信息很难解释区间跳变。

假设两次巡检相隔一个月，A 都报 0x02，也只能判定两次都落在同一档。可将采样日期、CID、A、B、PRE_EOL 和期间工作负载合并保存，等有跨档变化时再分析趋势。

## 技术依据与延伸阅读

- [Linux mmc-utils · EXT_CSD](https://kernel.googlesource.com/pub/scm/utils/mmc/mmc-utils/+/c6692d5f9bf1ab6fbf5694a0b61477621cc4d016/mmc_cmds.c)
- [Rockchip 工业终端每天向 eMMC 写多少日志？从文件增长算起](/zh/articles/rockchip-emmc-log-write-budget/)
