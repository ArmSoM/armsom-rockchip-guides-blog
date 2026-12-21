---
title: RK3576 UFS Vendor Storage loses a value after power-off
description: On a custom RK3576 board with UFS, a successful kernel readback may only confirm a change in RAM. Read the same field across a cold boot to test persistence.
excerpt: On a custom RK3576 board with UFS, a successful kernel readback may only confirm a change in RAM. Read the same field across a cold boot to test persistence.
translation_key: rk3576-ufs-vendor-storage-cold-boot
slug: rk3576-ufs-vendor-storage-cold-boot
lang: en
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM5
- Sige5
tags:
- RK3576
- UFS
- Vendor Storage
image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image_alt: B remains visible during the session. The first read after a cold boot still returns A.
---

## Identify the data path

The Rockchip Linux 6.1 example uses `ram-vendor-storage`. U-Boot copies records from UFS to reserved memory where drivers can read them. Verify the device tree and driver revision. CM5 and Sige5 are platform references. Check the actual storage option separately.

## Run a two-marker test

Use a lab board and an unused field allocated to your project. Save its initial value A. Write marker B through the path under test and record both the return code and immediate readback. Shut down cleanly, disconnect power, then read again before application synchronization. The trace below is illustrative.

```text
Boot 1   UFS → RAM     read = A
         RAM ← B       read = B
Boot 2   UFS → RAM     read = A
```

![B remains visible during the session. The first read after a cold boot still returns A.](/assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp)

*B remains visible during the session. The first read after a cold boot still returns A.*

## Investigate a return to A

The documented kernel interface updates memory only. Check whether the BSP userspace persistence service handled the request. Repeat through that service, rule out a startup script restoring defaults and restore the original value when finished.

The reverse trace is useful too. If the first cold read returns B and the application later restores A, investigate application synchronization before blaming storage.

**Can I address sdd directly?**

Avoid guessing by drive letter. The reference layout uses four configurable logical units. Use authorized test fields only and leave serial numbers, addresses and keys untouched.

## References and further reading

- Rockchip · UFS V1.3.0 · RK-KF-YF-C15 · pp. 5–6
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardware documentation](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardware documentation](https://docs.armsom.org/armsom-sige5)
- [Complete Rockchip RK3576 UFS Guide: DTS, LUNs, Vendor Storage and Debugging](/articles/106-rockchip-ufs/)
