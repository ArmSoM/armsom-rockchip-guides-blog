---
title: Cropping NV12 with Rockchip RGA when the detection box starts on an odd pixel
description: The detection frame is a floating point coordinate, and the image accelerator receives a rectangle with format, step size and boundary constraints.
excerpt: The detection frame is a floating point coordinate, and the image accelerator receives a rectangle with format, step size and boundary constraints. If the model frame is passed directly to RGA, an error may be reported when the target is close to the edge. The business frame and the actual sampling frame should be kept separately to facilitate explanation of position differences after cropping.
translation_key: rockchip-rga-crop-roi-alignment
slug: rockchip-rga-crop-roi-alignment
lang: en
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

If the model frame is passed directly to RGA, an error may be reported when the target is close to the edge. The business frame and the actual sampling frame should be kept separately to facilitate explanation of position differences after cropping.

## View constraints from chroma sampling

Chroma for NV12 is shared by 2×2 luma pixels horizontally and vertically. The legality of cropping starting points and sizes also depends on the RGA generation and format. Check the current librga support table, use its inspection interface to verify the input and output descriptions, and do not generalize the alignment rules of a certain chip to all platforms.

## Processing a bounding box

Assume that the business focus area starts from x=101, and the current combination requires an even starting point, which can be expanded to the left to 100 and the right boundary is recalculated. If it has reached the edge of the screen, it needs to be cropped to a valid rectangle before and after expansion. Pass the offset of the business frame relative to the new sampling frame to post-processing.

## Use corners to do regression

Select at least the upper left, lower right and very narrow rectangles, and record the actual submission parameters and return values. Ordinary centered targets always pass, but it cannot be proven that corners and tiny targets can also be cropped correctly.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Rockchip librga interface and constraints](https://github.com/airockchip/librga)
- [Building a Reproducible Camera Pipeline with V4L2 and GStreamer](https://blog.armsom.org/articles/005-v4l2-gstreamer-camera-pipeline/)

## Related questions

- [Correcting shifted YOLO boxes on Rockchip after letterbox resizing](/articles/rockchip-yolo-letterbox-coordinate-map/)
- [Corrupt edges or a green band in Rockchip NV12: check stride and UV offset](/articles/rockchip-nv12-row-stride-green-frame/)
