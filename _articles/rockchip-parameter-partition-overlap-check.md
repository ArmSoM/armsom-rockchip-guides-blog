---
title: Rockchip partition resizing. Find a 2 MiB overlap in parameter.txt
description: A CM5 image needs a boot partition of 6 MiB instead of 4 MiB. Calculate where the extra space goes before packaging the image.
excerpt: A CM5 image needs a boot partition of 6 MiB instead of 4 MiB. Calculate where the extra space goes before packaging the image.
translation_key: rockchip-parameter-partition-overlap-check
slug: rockchip-parameter-partition-overlap-check
lang: en
date: '2026-12-18'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- GPT
- parameter.txt
- eMMC
image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image_alt: The old partition ends at 20 MiB. Growth consumes 2 MiB of its neighbor.
---

## Read both sides of the @ sign

In Rockchip’s example 0x2000@0x8000(boot), the length comes first and the start is 0x8000. Each sector in this notation holds 512 bytes. The old partition starts at 16 MiB and ends just before 20 MiB. Assume the next partition begins at 0xA000 and extends beyond the proposed end.

## Use an exclusive end

Growing the length to 0x3000 sectors moves the exclusive end to 0xB000. The last occupied sector is 0xAFFF. The interval from 0xA000 through 0xAFFF now overlaps by 4,096 sectors. This calculation checks a boundary without writing to storage.

```python
size, start, next_start = 0x3000, 0x8000, 0xA000
end = start + size
overlap = max(0, end - next_start)
print(hex(end), overlap * 512 // (1024**2))
# 0xb000 2
```

![The old partition ends at 20 MiB. Growth consumes 2 MiB of its neighbor.](/assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp)

*The old partition ends at 20 MiB. Growth consumes 2 MiB of its neighbor.*

## Verify the packaged layout

Compare partition names, starts and sizes in the final GPT. On Linux, inspect `lsblk -b -o NAME,START,SIZE,PARTLABEL` and confirm the units of each column. Review downstream offsets, alignment, capacity and the upgrade path. Keep backups and a recovery image.

As a boundary test, set `next_start` in the calculation to 0xB000. The overlap should be zero. Adjacent boundaries still leave the data migration and available space at the end of the disk to verify.

**Should every Rockchip address be multiplied by 512?**

Only fields with that sector definition. Legacy layouts can add offsets and other tools report bytes. Never use this example as a flash address.

## References and further reading

- Rockchip · Partition Layout V1.5.1 · RK-SM-YF-015 · pp. 7–8
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardware documentation](https://docs.armsom.org/armsom-cm5)
- [Rockchip Partitions: Complete Parameter, GPT, CMDLINE and Flash-Address Guide](/articles/146-rockchip-partition/)
- [Linux · lsblk(8)](https://man7.org/linux/man-pages/man8/lsblk.8.html)
