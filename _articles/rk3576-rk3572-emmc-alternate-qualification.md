---
title: Can a 64 GB eMMC qualified on RK3576 carry its approval over to RK3572?
description: Two 64 GB eMMC 5.1 parts in 11.5 × 13 mm packages have opposite qualification results across two SoCs. Check the exact parts, identify a Linux sample and test whether a raw image fits.
excerpt: Two 64 GB eMMC 5.1 parts in 11.5 × 13 mm packages have opposite qualification results across two SoCs. Check the exact parts, identify a Linux sample and test whether a raw image fits.
translation_key: rk3576-rk3572-emmc-alternate-qualification
slug: rk3576-rk3572-emmc-alternate-qualification
lang: en
date: '2026-12-30'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- RK3576
- RK3572
- eMMC
- AVL
- Linux
- BOM
image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image_alt: HIKSEMI is T/A on RK3576 and S/A on RK3572. The GRSILICAN part has the reverse pattern.
---

**No. Check the exact orderable part in the RK3572 column before carrying it over from an RK3576 design.** A move from T/A to S/A leaves a platform compatibility test outstanding before production. One successful boot cannot close that item.

The [ArmSoM CM5](https://www.armsom.org/cm5) provides a useful starting point. The [CM5 hardware documentation](https://docs.armsom.org/armsom-cm5) lists an RK3576 configuration with 64 GB of onboard eMMC. If you buy assembled modules, confirm component changes with the supplier by module SKU, board revision and lot. This example follows a team reviewing the bill of materials (BOM) for a custom RK3572 board using records from an RK3576 project. Neither example identifies a chip fitted to CM5. No module rework is required.

## Why review two parts with the same specifications separately?

Two adjacent entries on page 19 of Rockchip’s approved vendor list (AVL) specify 64 GB, 3D TLC, eMMC 5.1 and an 11.5 × 13 mm package. Copy the complete ordering code, including any suffixes, from the quotation into the review record.

- **A** is HIKSEMI `HSEMSDY9S2B64G`.
- **B** is GRSILICAN `SCEMMC064GYW96`.

| Part | RK3576 | RK3572 |
|---|---|---|
| A | T/A | S/A |
| B | S/A | T/A |

![HIKSEMI is T/A on RK3576 and S/A on RK3572. The GRSILICAN part has the reverse pattern.](/assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp)

*Locate the exact part number, then read the target SoC column. Both examples share the same nominal capacity, interface revision and package dimensions.*

Page 2 defines **T/A** as fully tested on the platform and ready for production. **S/A** means samples passed reliability testing and platform compatibility still needs verification before production. The list reserves **√** for parts in mass production. An S/A entry by itself says nothing about a failed test.

To retain A, assign someone to obtain the RK3572 compatibility report and record which board revision and boot firmware it covers. If time is tight, trial B on the target board first. Both candidates still need a ball map, supply and timing review. Compare the [RK3576 power and routing checks](/articles/rk3576-emmc-hardware-design/) with the [RK3572 storage and boot design](/articles/rk3572-storage-boot-design/) and document each change.

## Which device are you reading on a running sample?

These read-only checks assume Linux 6.1 with sysfs, Bash, util-linux and GNU coreutils. Use [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) to list block devices and [findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html) to identify the current root filesystem source.

```bash
uname -r
lsblk -b -o NAME,TYPE,SIZE,MOUNTPOINT
findmnt -n -o SOURCE --target /
```

Record any SD, NVMe or mapped device that supplies the root filesystem. The device mounted at `/` identifies the current root. To establish where the bootloader came from, also inspect the serial boot log. Avoid assuming `mmcblk0` is the onboard eMMC.

```bash
for dev in /sys/block/mmcblk*; do
    id=${dev##*/mmcblk}
    case "$id" in ''|*[!0-9]*) continue ;; esac
    card="$dev/device"
    [ "$(cat "$card/type" 2>/dev/null)" = MMC ] || continue
    printf '%s\n' "${dev##*/}"
    for key in name manfid oemid; do
        value=$(cat "$card/$key" 2>/dev/null) || value='?'
        printf '  %s=%s\n' "$key" "$value"
    done
done
```

The loop keeps only base devices named `mmcblk` followed by digits and filters out SD, partitions, `boot0`, `boot1` and `rpmb`. The [Linux MMC attribute reference](https://docs.kernel.org/6.1/driver-api/mmc/mmc-dev-attrs.html) describes `name`, `manfid` and `oemid` as product name, manufacturer ID and OEM ID. Log them alongside the board revision, lot and boot trace. Match the incoming label to the placement record for the full part number. The short product name alone cannot distinguish A from B reliably.

If the loop prints nothing, check for MMC devices in `lsblk` and verify read access to `device/type`. A question mark means an attribute could not be read. Resolve missing evidence before judging the substitute.

## How can a 64 GB image overrun a 64 GB device?

Consider a hypothetical example independent of A and B. Start with an **uncompressed, byte-for-byte whole-disk image built for the target board**. On the host, get its length with `stat -c %s board.img`. On the board, read SIZE for the main eMMC device from `lsblk -b`. Partition sizes, filesystem free space and compressed file sizes answer different questions.

Pass the image length first and the device size second, both in bytes. This Python 3 calculation performs no disk I/O.

```bash
python3 - 62914560000 62537072640 <<'PY'
import sys
image, target = map(int, sys.argv[1:])
if min(image, target) <= 0:
    raise SystemExit("Check both sizes")
gap = target - image
print(f"{gap:+d} bytes ({gap / 2**20:+.2f} MiB)")
print("TOO LARGE" if gap < 0 else "SIZE ONLY: OK")
PY
```

```text
-377487360 bytes (-360.00 MiB)
TOO LARGE
```

The user area is **360 MiB** too small. Even if the source filesystem contains unused blocks, a raw copy extends beyond the target. Rebuild the partition layout and image for the smallest target, then check the last partition boundary and backup GPT location. Never truncate the image to force a fit. A nonnegative margin only confirms the length fits. Boot compatibility needs a separate test. For sparse images and update packages, check the expanded write ranges for each partition.

## What evidence should release a pilot lot?

1. **Set up a control.** On the same target board revision, hold boot firmware, kernel, device tree and image constant. Keep an approved device as the control. Log full ordering codes, lots, user-area sizes and negotiated bus modes.
2. **Locate the first failure.** For intermittent cold-boot detection, check power sequencing, reset and bootloader enumeration. For timeouts or CRC errors that appear only in Linux, compare bus modes and loads, then investigate supply and signal quality. [EXT_CSD lifetime estimates](/articles/emmc-ext-csd-life-estimate-bands/) address wear. They cannot establish platform compatibility.
3. **Agree on acceptance criteria.** Define sample count, temperature range, cold boots, warm resets, workload and data verification before the trial. Require every scheduled boot to succeed, all data checks to match and no unexplained timeouts or CRC errors. For S/A, attach the target compatibility report. Record who approved the change and which lots it covers.

## Which revision supports the decision?

Source — *Rockchip EMMC Approved Vendor List*, Ver 1.98 (2026-08-28). Page 1 gives the revision and date. Page 2 defines the symbols. Page 7 records the addition of RK3572 in 1.95. Page 19 lists both parts by platform. A missing column in an older list calls for a newer reference and does not establish incompatibility. We did not test either part on hardware for this example. Check the current list and project reports before ordering.
