---
title: "YMUS9B2TE3A2C1 vs YMUS9B4TF2D1C1 on RK3576: check the UFS power rails"
description: "Both YMTC parts are listed at 256 GB. Rockchip's RK3576 UFS table gives them different interface revisions and different supply requirements."
excerpt: "Both YMTC parts are listed at 256 GB. Rockchip's RK3576 UFS table gives them different interface revisions and different supply requirements."
translation_key: "rk3576-ymtc-ufs-power-rails"
slug: "rk3576-ymtc-ufs-power-rails"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "storage"
products: []
tags: ["RK3576", "UFS", "YMTC", "AVL"]
image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image_alt: "VCC, VCCQ and VCCQ2 for the two YMTC UFS parts"
---

A purchasing request for “256 GB YMTC UFS” leaves out a board-level decision. Rockchip's UFS Approved Vendor List V1.04 includes both **YMUS9B2TE3A2C1** and **YMUS9B4TF2D1C1** in its RK3576 table. Compare the supply columns before approving a substitution.

| AVL field | YMUS9B2TE3A2C1 | YMUS9B4TF2D1C1 |
| --- | --- | --- |
| Capacity and organization | 256 GB, 512 Gb TLC × 4 | 256 GB, 512 Gb TLC × 4 |
| UFS revision | 2.2 | 3.1 |
| VCC | 3.3 V | 2.5 V |
| VCCQ / VCCQ2 | — / 1.8 V | 1.2 V / — |
| Temperature entry / RK3576 status | −25 to 85 °C / T/A | −25 to 85 °C / T/A |

A dash preserves the source table's empty voltage entry. Use the full device datasheet to determine ball functions and the handling of each supply. The T/A entry refers to Rockchip's platform assessment. It cannot establish that your current board routes or powers either part correctly. [Rockchip UFS table and status legend](/articles/030-rockchip-ufs-avl/)

![VCC, VCCQ and VCCQ2 for the two YMTC UFS parts](/assets/guides-20261208/ymtc-ufs-rails.webp)

## Take the candidate from the BOM to the schematic

Obtain the exact ordering code, package drawing and datasheet revision for each part. Mark each UFS supply net on the schematic and trace it to its regulator. Check voltage range, sequencing and the actual balls receiving power. Compare package pitch, signal assignments and differential lane routing. If the change requires a new PCB or a changed rail, give the hardware revision an unambiguous identity in manufacturing and service records.

## Qualify a sample on the intended build

Record the boot firmware, kernel, storage capacity and link information exposed by that build. Compare cold power-up with a warm reboot. Run read/write and recovery checks using disposable test data and capture the first failure log. A controller detecting a device once is only one entry in a qualification record. For the standard ArmSoM CM5, consult its documented eMMC configuration before treating a chip-level UFS listing as a module upgrade option. [ArmSoM CM5 documentation](https://docs.armsom.org/armsom-cm5)
