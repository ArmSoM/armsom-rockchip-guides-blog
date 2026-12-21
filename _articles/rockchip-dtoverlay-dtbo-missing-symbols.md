---
title: Rockchip DTBO merge failed. Which device tree label is missing?
description: When moving a dtoverlay setup to a Sige5, copy the actual boot DTB and the overlay to a scratch directory. Check the references before testing the merge.
excerpt: When moving a dtoverlay setup to a Sige5, copy the actual boot DTB and the overlay to a scratch directory. Check the references before testing the merge.
translation_key: rockchip-dtoverlay-dtbo-missing-symbols
slug: rockchip-dtoverlay-dtbo-missing-symbols
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
tags:
- dtoverlay
- DTBO
- Rockchip
image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image_alt: The i2c3 reference needs an export from the base or an earlier overlay.
---

## Read the overlay’s requirements

Suppose the peripheral refers to `&i2c3`. The compiled overlay normally lists external references under `/__fixups__`. Use `fdtget` to list property names. An overlay using `target-path` without other external references may have no such node.

## Read the base exports

Look up `i2c3` in `/__symbols__`. If only `i2c2` appears, check the schematic, pins and board revision before considering another controller. For label-based targeting, also check that the base build emitted symbols with `dtc -@`.

![The i2c3 reference needs an export from the base or an earlier overlay.](/assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp)

*The i2c3 reference needs an export from the base or an earlier overlay.*

## Replay the boot order on copies

Run the commands below on a host with the dtc tools. Substitute your copied filenames. Pass multiple overlays to `fdtoverlay` in boot order because an earlier overlay can supply a later reference. Inspect the resulting node path, status and pin settings.

```bash
fdtget -p add.dtbo /__fixups__
fdtget -p base.dtb /__symbols__
fdtget -t s base.dtb /__symbols__ i2c3
out=$(mktemp -d) &&
  fdtoverlay -i base.dtb -o "$out/merged.dtb" add.dtbo &&
  dtc -I dtb -O dts "$out/merged.dtb" > "$out/merged.dts" &&
  printf '%s\n' "$out/merged.dts"
```

Suppose the second overlay fails on its own but succeeds after the first. Treat the output of the first merge as a new base and list its exports again. The difference between the two symbol lists identifies labels supplied by that earlier overlay.

**The merge passed. Why is the peripheral missing?**

Compare the running tree with the merged copy. If the nodes agree, continue with driver matching and probe logs. A file merge only verifies the relationship between the input files.

## References and further reading

- [ArmSoM Sige5 · Product page](https://www.armsom.org/sige5) · [Hardware documentation](https://docs.armsom.org/armsom-sige5)
- [Porting Raspberry Pi config.txt overlays to Rockchip Linux](/articles/pi-config-txt-to-rockchip-overlays/)
- [Linux · Overlay notes](https://docs.kernel.org/devicetree/overlay-notes.html)
- [Linux · Dynamic resolver](https://docs.kernel.org/devicetree/dynamic-resolution-notes.html)
- [dtc · fdtoverlay](https://github.com/dgibson/dtc/blob/main/fdtoverlay.c)
