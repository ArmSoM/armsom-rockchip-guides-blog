---
title: RK628F/H HDMI artifacts. Why do two 1080p sources behave differently?
description: Two sources report 1920×1080, yet only one corrupts the lower-left corner. On an RK628F/H bridge, compare horizontal back porch (HBP) and vertical front porch (VFP).
excerpt: Two sources report 1920×1080, yet only one corrupts the lower-left corner. On an RK628F/H bridge, compare horizontal back porch (HBP) and vertical front porch (VFP).
translation_key: rk628-hdmi-input-hbp-vfp-timing
slug: rk628-hdmi-input-hbp-vfp-timing
lang: en
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK628F
- RK628H
- HDMI IN
- EDID
image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image_alt: Two timings with 1920 active pixels have horizontal back porches of 148 and 560 pixels.
---

## Identify the receiver

Follow the connector on the schematic. The register limit here applies to RK628F/H. For comparison, a native RK3588 HDMI input on a W3 uses its own receiver specifications. Save the actual input timings, pixel clock and EDID for both sources.

## Account for blanking

For progressive video, subtract active width, front porch and sync width from the horizontal total. HBP is in pixels. In these constructed examples, B yields 560 and exceeds the nine-bit limit of 511. A passes this one check at 148. Check other timings separately.

```text
HBP = Htotal − Hactive − HFP − Hsync
A   2200 − 1920 − 88 − 44 = 148
B   2600 − 1920 − 80 − 40 = 560
9 bit → 0 … 511

VFP = Vsync_start − Vactive
```

![Two timings with 1920 active pixels have horizontal back porches of 148 and 560 pixels.](/assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp)

*Two timings with 1920 active pixels have horizontal back porches of 148 and 560 pixels.*

## Check short vertical porches

VFP counts lines. Rockchip notes that some modes with VFP of one line or less can show corruption when input and output clocks drift apart. Keep the source and cable fixed. Select a known compatible timing, confirm the new lock and compare pictures.

For progressive video with 1080 active lines and a vertical sync start coordinate of 1081, VFP is one line. Record VFP and HBP separately to distinguish a tight timing margin from a register overflow.

**Why did editing EDID change nothing?**

A generator can force custom timings. Keep a recovery copy, have the source reread EDID and verify the timing measured by the receiver.

## References and further reading

- Rockchip · RK628F/H HDMI-IN V1.1.2 · RK-KF-YF-E06 · pp. 21–22, 27
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 Hardware documentation](https://docs.armsom.org/armsom-w3)
- [Rockchip RK628 For-All: Complete Display, HDMI IN, Audio and Debugging Guide](/articles/053-rockchip-rk628-porting/)
- [Linux · V4L2 DV timings](https://docs.kernel.org/userspace-api/media/v4l/vidioc-g-dv-timings.html)
