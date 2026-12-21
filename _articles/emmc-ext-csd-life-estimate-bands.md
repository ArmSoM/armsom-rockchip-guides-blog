---
title: How much life is left in an eMMC? Read EXT_CSD estimates and PRE_EOL_INFO
description: Use the two wear bands and the spare-block warning together without turning them into a prediction in days.
excerpt: Use the two wear bands and the spare-block warning together without turning them into a prediction in days.
translation_key: emmc-ext-csd-life-estimate-bands
slug: emmc-ext-csd-life-estimate-bands
lang: en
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
social_image_alt: Two independent wear bands alongside the spare-block condition reported by eMMC
---

## Identify the embedded device

Use lsblk, then confirm the type and CID in sysfs before reading EXT_CSD from the whole MMC device. A microSD card can also appear as mmcblk0. The example reads existing fields and makes no configuration changes.

## Read bands, not exact percentages

Supporting devices report lifetime estimates for types A and B. A value of 0x01 means estimated life used is in the 0–10% band; 0x02 means 10–20%. Zero means undefined. Consult the specific part documentation to map A and B to memory types. Adding or averaging the fields does not yield remaining life.

```bash
lsblk -o NAME,TYPE,SIZE,MODEL
cat /sys/block/mmcblk0/device/type
cat /sys/block/mmcblk0/device/cid
sudo mmc extcsd read /dev/mmcblk0 | grep -Ei 'life.*time|pre.?eol'
```

![Two independent wear bands alongside the spare-block condition reported by eMMC](/assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp)

## Write a useful inspection record

For A=0x02, B=0x01 and PRE_EOL_INFO=0x01, record both bands and normal spare-block status. Pre-EOL normal, warning and urgent levels represent a separate spare-block signal. Sample the same CID over time and track workload, I/O errors and backups. A band transition alone cannot predict a replacement date.

Suppose two samples a month apart both report A=0x02. Both readings fall in the same band, but wear may have progressed inside it. Keep dates, CID, A, B, PRE_EOL and workload together so a later change has context.

## Sources and related reading

- [Linux mmc-utils · EXT_CSD](https://kernel.googlesource.com/pub/scm/utils/mmc/mmc-utils/+/c6692d5f9bf1ab6fbf5694a0b61477621cc4d016/mmc_cmds.c)
- [Estimating daily eMMC log writes on a Rockchip terminal](/articles/rockchip-emmc-log-write-budget/)
