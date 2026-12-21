---
title: SPI NAND corrected_bits is increasing. Does the flash need replacing?
description: When evaluating a W25N-series part on Linux, compare three ECC and bad-block readings for one MTD partition.
excerpt: When evaluating a W25N-series part on Linux, compare three ECC and bad-block readings for one MTD partition.
translation_key: spi-nand-mtd-ecc-counter-deltas
slug: spi-nand-mtd-ecc-counter-deltas
lang: en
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
social_image_alt: Only the corrected-bit counter increases in this MTD sampling window, by six.
---

## Identify the counter's scope

Match the partition name in /proc/mtd with the name and type under mtdX. A neighbouring entry may cover another partition or device. corrected_bits counts bits corrected, ecc_failures counts uncorrectable ECC events, and bad_blocks counts bad blocks. They measure different things.

## Capture a comparable read window

Within one boot, note the partition, bytes and range read by the workload, and both sample times. Suppose corrected_bits goes from 17 to 23, ecc_failures stays zero and bad_blocks stays at two. Report six newly corrected bits and no observed uncorrectable event during the interval. The two existing bad blocks did not appear during this read.

![Only the corrected-bit counter increases in this MTD sampling window, by six.](/assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp)

*Only the corrected-bit counter increases in this MTD sampling window, by six.*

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

## Decide what warrants investigation

If uncorrectable errors rise alongside application read failures, save offsets, kernel logs and controller configuration. Check ECC requirements for the exact part. Background traffic can affect the interval, and a lifetime estimate cannot be obtained from the correction total alone. The example only reads statistics. Select your actual partition first.

Six corrected bits need not have occurred in one ECC step. They may span different pages, steps or reads. Assessing margin against a per-step correction limit requires finer information from the controller.

**Two NAND devices each gained six corrected bits. Which is healthier?**

Record the amount read. If board A read 16 MiB and board B read 128 MiB, the two increases came from different workloads. Match the read range, repetition count and ECC configuration before comparing deltas for corrected and uncorrectable errors separately.

## Sources and related reading

- [Linux · MTD sysfs ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-class-mtd)
- [Rockchip Flash Approved Vendor List: SPI NOR, SPI NAND and SLC](/articles/028-rockchip-flash-avl/)
