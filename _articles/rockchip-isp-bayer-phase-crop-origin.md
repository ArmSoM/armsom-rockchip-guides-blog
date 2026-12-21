---
title: Rockchip camera colours change after cropping one column. Did the Bayer phase move?
description: Rebuild the colour pattern from the first retained RAW pixel before tuning the ISP.
excerpt: Rebuild the colour pattern from the first retained RAW pixel before tuning the ISP.
translation_key: rockchip-isp-bayer-phase-crop-origin
slug: rockchip-isp-bayer-phase-crop-origin
lang: en
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: camera
products: []
tags:
- Rockchip ISP
- Bayer
- RAW
image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image_alt: Moving one pixel right or down from RGGB produces two different Bayer patterns.
---

## Find the cropping stage

Fix the sensor, exposure and light source. Compare small RAW frames at two crop origins differing by one column. Establish that the crop happens before demosaicing. Cropping RGB or YUV output cannot move the colour-filter array seen earlier by the demosaicer.

## Work out the first four pixels

Assume the original two rows begin RG and GB. Removing the first column makes the new rows begin GR and BG, giving GRBG. Removing only the first row gives GBRG. Moving both axes by one gives BGGR. Two images with identical dimensions can therefore require different interpretations.

![Moving one pixel right or down from RGGB produces two different Bayer patterns.](/assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp)

*Moving one pixel right or down from RGGB produces two different Bayer patterns.*

```bash
media-ctl -p
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-fmt pad=0
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-selection pad=0,target=crop
```

## Check what the driver actually applied

Record mirror and flip settings, media-bus code, accepted crop rectangle and downstream format. Drivers may round origins to even coordinates or update the reported format themselves. Use the read-back rectangle for the parity check. If it agrees and colour is still wrong, evaluate white balance and the colour matrix separately.

As a control, take a crop at (2,2) from the same RGGB source. With no flip, scaling or other operation, both offsets are even and the original phase returns. Pair it with the (1,0) case.

**What is the smallest useful crop test on a saved RGGB frame?**

Cut four equal windows from the same capture with origins (0,0), (1,0), (0,1) and (1,1). Keep the rest of the pipeline identical. With x listed first, the first 2×2 tile in each window should read RGGB, GRBG, GBRG and BGGR respectively.

## Sources and related reading

- [Linux V4L2 · Bayer RAW formats](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb8.html)
- [Linux V4L2 · Sub-device interface](https://docs.kernel.org/userspace-api/media/v4l/dev-subdev.html)
- [Rockchip RKIPC: Product Dataflows, Application Development, Complete APIs and ini Parameters](/articles/173-rockchip-linux-rkipc/)
