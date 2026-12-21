---
title: Why a 256 GB UFS part can look eight times too large on RK3576
description: For a custom board using YMUS9B2TE3A2C1, read the target logical unit with blockdev --getsize64. Multiplying --getsz by a 4096-byte logical sector is a common source of an eightfold error.
excerpt: For a custom board using YMUS9B2TE3A2C1, read the target logical unit with blockdev --getsize64. Multiplying --getsz by a 4096-byte logical sector is a common source of an eightfold error.
translation_key: rk3576-ufs-512-sector-count-4k-blocks
slug: rk3576-ufs-512-sector-count-4k-blocks
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products: []
tags:
- RK3576
- UFS
- YMUS9B2TE3A2C1
image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image_alt: Two different counts describe the same number of bytes.
---

## Match the part to the Linux device

Rockchip’s list gives 256 GB for this part. Check the populated BOM, then identify the user logical unit from the boot log and SCSI address. The example applies to a custom design. Check the actual storage fitted to each production board.

## Count one unit two ways

Suppose `--getsz` gives 500,000,000 and `--getss` gives 4096. The first counts fixed 512-byte units. The second reports the logical sector size. That gives 256,000,000,000 bytes, about 238.42 GiB, or 62,500,000 logical blocks of 4 KiB.

![Two different counts describe the same number of bytes.](/assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp)

*Two different counts describe the same number of bytes.*

## Keep bytes in the acceptance record

Enter the verified whole logical unit path below. Compare `--getsz` times 512 with `--getsize64`. Record partition size, filesystem size and free space separately to locate any remaining gap.

```bash
lsblk -b -o NAME,TYPE,HCTL,SIZE,LOG-SEC,MODEL
read -r -p 'LUN path: ' dev
sudo blockdev --getsz "$dev"
sudo blockdev --getss "$dev"
sudo blockdev --getsize64 "$dev"
```

Add a cross-check to the acceptance sheet. Divide the byte count by the logical sector size to recover the logical block count. Multiplying back should reproduce the bytes. An exact factor of eight is a reason to review the units in the formula first.

**Must every 256 GB part match that byte count?**

The diagram uses round numbers for arithmetic. Check the actual user allocation, other logical units and reserved space against the configuration for the lot.

## References and further reading

- [YMUS9B2TE3A2C1 vs YMUS9B4TF2D1C1 on RK3576: check the UFS power rails](/articles/rk3576-ymtc-ufs-power-rails/)
- [Rockchip UFS Approved Vendor List: RK3576 Device Selection Reference](/articles/030-rockchip-ufs-avl/)
- [util-linux · blockdev](https://manpages.debian.org/trixie/util-linux/blockdev.8.en.html)
- [util-linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
