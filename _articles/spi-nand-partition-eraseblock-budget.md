---
title: Will a 15.5 MiB image fit a 16 MiB SPI NAND partition?
description: With 128 KiB eraseblocks and five blocks reserved, the Rockchip example leaves a 15.375 MiB budget. A 15.5 MiB image exceeds it by one block.
excerpt: With 128 KiB eraseblocks and five blocks reserved, the Rockchip example leaves a 15.375 MiB budget. A 15.5 MiB image exceeds it by one block.
translation_key: spi-nand-partition-eraseblock-budget
slug: spi-nand-partition-eraseblock-budget
lang: en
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
social_image_alt: Five spares leave 123 of 128 blocks. The image needs 124.
---

## Read the erase size

On raw SLC NAND or SPI NAND using MTD, locate the partition in `/proc/mtd`. Substitute its number for `mtd0` below. The sysfs `erasesize` is in bytes. This calculation is specific to the documented NAND layout and does not apply directly to eMMC or SPI NOR.

## Count whole blocks

The guide starts with three to four spare blocks per partition. Above 10 MB it suggests four plus one percent of the block count. We use its example of five spares for 128 blocks. The image needs 124 blocks. With spares that makes 129, before filesystem overhead.

```bash
cat /proc/mtd
cat /sys/class/mtd/mtd0/erasesize
```

![Five spares leave 123 of 128 blocks. The image needs 124.](/assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp)

*Five spares leave 123 of 128 blocks. The image needs 124.*

## Check the end of the chip

This implementation reserves the last four physical blocks of the device for the global bad-block table. End the final user partition before them. Align partition starts to eraseblocks and allow for image growth. With UBI, recalculate against actual usable logical blocks.

On a custom CM1 project, confirm the target is raw NAND first. A change from 128 to 256 KiB eraseblocks leaves only 64 blocks in the same partition and requires a new budget.

**One board accepted the image. Is production ready?**

Test different bad-block distributions and the largest expected upgrade and recovery images. One successful write only covers that sample.

## References and further reading

- Rockchip · Linux Flash Open Source Solution V3.22.0 · RK-KF-YF-314 · pp. 17
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 Hardware documentation](https://docs.armsom.org/armsom-cm1)
- [SPI NAND corrected_bits is increasing. Does the flash need replacing?](/articles/spi-nand-mtd-ecc-counter-deltas/)
- [Linux · UBI](https://docs.kernel.org/filesystems/ubifs.html)
