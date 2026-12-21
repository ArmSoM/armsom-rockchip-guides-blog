---
title: Why a 3 GiB LPDDR3 part can appear as 2 GiB at boot
description: Two chip selects can both present a 32-bit bus while using different internal organizations. This LPDDR3 substitution example accounts for the missing GiB.
excerpt: Two chip selects can both present a 32-bit bus while using different internal organizations. This LPDDR3 substitution example accounts for the missing GiB.
translation_key: lpddr3-chip-select-column-capacity
slug: lpddr3-chip-select-column-capacity
lang: en
date: '2026-12-15'
author: ArmSoM Editorial
category: production
products:
- CM5
tags:
- LPDDR3
- DDR
- AVL
image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image_alt: Using the common column range removes capacity from CS0 alone.
---

## Find the earliest discrepancy

Compare DDR initialization logs, bootloader capacity and Linux usable memory. If both early reports still show 3 GiB, check memory ranges and reservations in the device tree. If the first stage already reports less, inspect package organization and training settings.

## Calculate each chip select

CS0 combines two 8 Gib x16 dies for 2 GiB. CS1 contains one 8 Gib x32 die for 1 GiB. Both provide 32 data bits. In the example, CS0 requires columns C0 through C10 while CS1 needs only C0 through C9.

```text
CS0   2 × 8 Gib / 8 = 2 GiB
CS1   1 × 8 Gib / 8 = 1 GiB

CS0   2 GiB × 2¹⁰ / 2¹¹ = 1 GiB
CS1   1 GiB × 2¹⁰ / 2¹⁰ = 1 GiB
```

![Using the common column range removes capacity from CS0 alone.](/assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp)

*Using the common column range removes capacity from CS0 alone.*

## Explain the asymmetric loss

If the configuration can only use C0 through C9 on both selects, CS0 loses one column bit and half its addressable columns. CS1 already uses ten bits and stays intact. The result is 1 GiB plus 1 GiB. This explains one deliberate capacity reduction, not every shortage.

For a compute module such as CM5, use its memory specification and order code. The LPDDR3 geometry above describes a discrete memory design and does not describe the CM5 assembly.

**Can a substitute ship at 2 GiB?**

Confirm part number, geometry, platform and initialization version with silicon support. Validate address coverage, temperature, cold boots and frequency changes. For a finished module, verify the module SKU before considering DDR settings.

## References and further reading

- Rockchip · Special DDR Components V1.2.0 · RK-SM-YF-C59 · pp. 4, 7–8, 17
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardware documentation](https://docs.armsom.org/armsom-cm5)
- [Rockchip DDR Approved Vendor List: Complete Compatibility Matrix](/articles/025-rockchip-ddr-avl/)
