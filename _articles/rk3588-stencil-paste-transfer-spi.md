---
title: RK3588 stencil thickness from 0.10 to 0.12 mm. How much more paste?
description: At fixed geometry, a 20% thicker stencil has 20% more aperture volume. For an RK3588 board such as the Sige7, verify actual deposits on a trial print.
excerpt: At fixed geometry, a 20% thicker stencil has 20% more aperture volume. For an RK3588 board such as the Sige7, verify actual deposits on a trial print.
translation_key: rk3588-stencil-paste-transfer-spi
slug: rk3588-stencil-paste-transfer-spi
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- Sige7
tags:
- RK3588
- BGA
- SMT
image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image_alt: Dimension width, corner radius and thickness separately.
---

## Resolve the drawing first

The recommendation describes a rounded square but uses the word diameter for 0.325–0.350 mm. Specify width across opposite sides w, corner radius r and local thickness t. Our calculation treats w as aperture width. Confirm that convention with fabrication and dimension copper pads and mask openings separately.

## Calculate both volumes

Take w = 0.325 mm and r = 0.05 mm. Four small squares minus one circle give the area removed at the corners. The remaining area is about 0.10348 mm². Multiplying by each thickness gives 0.01035 and 0.01242 mm³.

```text
A = w² − (4 − π) × r²
V = A × t
V(0.12) / V(0.10) = 1.20
```

![Dimension width, corner radius and thickness separately.](/assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp)

*Dimension width, corner radius and thickness separately.*

## Review actual deposits

The guide suggests laser cutting and electropolishing. Consider a step stencil if needed. Hold paste, squeegee and separation settings constant. Compare volume, offset and spread at the BGA centre and edges with solder paste inspection (SPI). Divide deposit volume by aperture volume for transfer efficiency.

If both SPI readings are 0.0090 mm³, the calculated transfer efficiency is about 87% for the thin stencil and 72% for the thick one. These are examples. Retain individual pad measurements so the overall average cannot hide a low row in a corner.

**What if SPI volume stays flat?**

Check local thickness, clogging and release. Unchanged deposits with larger apertures by volume imply lower transfer efficiency. Check nearby fine-pitch parts before revising tooling.

## References and further reading

- RK3588 钢网制作推荐 · p. 1
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [RK3588 assembly and storage: reflow, MSL3 and bake records](/articles/rk3588-assembly-storage-design/)
