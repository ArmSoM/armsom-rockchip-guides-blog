---
title: Finding ball A1 on the RK3572 before releasing a PCB footprint
description: Read the marking, top, bottom and side views in datasheet V1.0 and check the footprint from the board side.
excerpt: Read the marking, top, bottom and side views in datasheet V1.0 and check the footprint from the board side.
translation_key: rk3572-ball-a1-footprint-orientation
slug: rk3572-ball-a1-footprint-orientation
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: production
products: []
tags:
- RK3572
- BGA
- PCB
image: /assets/rk3572-datasheet/marking-top.webp
social_image: /assets/rk3572-datasheet/marking-top.webp
social_image_alt: RK3572 package marking and top view from the manufacturer’s drawing
---

The first-pin mark appears at the lower left of the marking illustration, while A1 is at the upper left of the package top view. The drawings have different orientations on the page. A corner named without a viewing direction is an ambiguous assembly instruction.

## Label the viewpoint

Use Figure 2-1 for the surface marking, Figure 2-2 for the package top and Figure 2-3 for the underside with the solder balls facing the observer. In the side view, Figure 2-4, A1 labels a mechanical dimension.

![RK3572 package marking and top view from the manufacturer’s drawing](/assets/rk3572-datasheet/marking-top.webp)

## Check three points in CAD

Mark A1 on a board-top plot. Pick two named balls from the pin table that make an asymmetric triangle with A1. Match ball coordinates, footprint pad numbers and schematic nets for all three. One correct corner can conceal an accidentally mirrored footprint.

Figure numbers here refer to V1.0. If the project library targets V1.1 or later, sign off against that revision’s package drawing, ball table and revision history, using the same three-point check.

![RK3572 ball-side view and side-view dimensions](/assets/rk3572-datasheet/package-bottom-side.webp)

## Hand off the assembly orientation

Export a top assembly drawing with pin one marked and include the placement file. Show the zero-rotation convention against the board outline. Compare those views with a package photograph before approving the first assembly.

## Technical references and further reading

- [Rockchip RK3572 Datasheet V1.0 (PDF) · Figures 2-1–2-4](https://blog.armsom.org/assets/rk3572-datasheet/RK3572-Datasheet-V1.0.pdf)
- [RK3572 datasheet V1.1: specifications, interfaces and revision changes](/articles/rk3572-datasheet-v10/)
