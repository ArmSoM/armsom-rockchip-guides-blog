---
title: 'Corrupt edges or a green band in Rockchip NV12: check stride and UV offset'
description: The visible width of a picture is not necessarily equal to the distance between two adjacent lines in memory.
excerpt: The visible width of a picture is not necessarily equal to the distance between two adjacent lines in memory. Reading aligned Rockchip video buffers as one continuous tight image can result in right-side misalignment or color plane shifts. First obtain the layout from the production buffer interface, rather than just deriving it from the screen size.
translation_key: rockchip-nv12-row-stride-green-frame
slug: rockchip-nv12-row-stride-green-frame
lang: en
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Reading aligned Rockchip video buffers as one continuous tight image can result in right-side misalignment or color plane shifts. First obtain the layout from the production buffer interface, rather than just deriving it from the screen size.

## Look at the misalignment with a set of numbers

If the picture is 1920 pixels wide and each line of the 8-bit brightness plane actually occupies 2048 bytes, then the next line Y starts 2048 bytes after the previous line. Incrementing by 1920 results in an additional 128 bytes per line. The UV start point also depends on the actual assigned height, plane offset, and buffer tissue.

## Make a closely laid out comparison chart

Only for input that is confirmed to be a linear layout, copy the visible Y line by line according to the actual stride, and then copy the UV according to the descriptor. Check the two chromaticity sequences of NV12 and NV21 respectively. Compressed or modified surfaces should follow a conversion path that supports their format.

## Which picture to use to judge differences

Save the original descriptor, the converted compact map and the screen display result. The compact graph is correct but displays abnormally, and the scope is mostly in the subsequent display or import process. If the compact graph is also abnormal, fall back to producer format and buffer offset checking.

## Fields saved when linear NV12 reads images

| field | What to decide |
| --- | --- |
| Visible width and height | Output picture display range |
| Row step size of Y and UV | How many bytes are moved to the next line each time |
| Plane starting point or offset | Where to read colorimetric data |
| Memory layout identification | Can I directly use the CPU to read by row? |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Rockchip MPP and codec examples](https://github.com/rockchip-linux/mpp)
- [Rockchip librga interface and constraints](https://github.com/airockchip/librga)

## Related questions

- [Cropping NV12 with Rockchip RGA when the detection box starts on an odd pixel](/articles/rockchip-rga-crop-roi-alignment/)
- [When can a Rockchip zero-copy pipeline return a DMA-BUF?](/articles/rockchip-dmabuf-buffer-lifetime/)
