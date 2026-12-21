---
title: 'BT.656 motion jumps backward: verify field order at V4L2 capture'
description: Distinguish line parity, capture time and the layout of an interlaced buffer.
excerpt: Distinguish line parity, capture time and the layout of an interlaced buffer.
translation_key: bt656-interlaced-field-order-capture
slug: bt656-interlaced-field-order-capture
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- BT.656
- V4L2
- interlaced
image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp
social_image: /assets/engineering-notes-20261208/bt656-interlaced-field-order-capture-share.webp
social_image_alt: Marker positions in chronological order and after reversing each field pair
---

A static chart can look right under either field order. A marker moving steadily across the scene reveals a wrong temporal pairing that a still image hides.

## Identify what each buffer holds

Read the active capture format and field value. ALTERNATE means one field per buffer; inspect the field flag on each dequeued buffer. INTERLACED normally interleaves lines of both fields within a buffer. More specific TB and BT variants declare temporal order.

```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --get-fmt-video
```

![Marker positions in chronological order and after reversing each field pair](/assets/engineering-notes-20261208/bt656-interlaced-field-order-capture.webp)

## Test the timing with motion

Keep the input standard and camera fixed. Move a marker steadily to the right. Save sequence numbers and timestamps, separate the fields as declared, and record the horizontal position in each. If positions repeatedly move forward then backward, compare the two possible temporal reconstructions.

For six equally spaced fields, suppose the marker positions are 0, 1, 2, 3, 4, 5. Reversing each pair gives 1, 0, 3, 2, 5, 4. That is trace B in the figure; the numbers are illustrative relative coordinates.

## Separate the likely causes

Top and bottom describe the lines occupied. Which field is older depends on the standard and field type. Combing can simply result from weaving two instants together. Check for dropped fields, duplicated frames and player deinterlacing before changing capture settings.

## Technical references and further reading

- [Linux V4L2 · Field Order](https://docs.kernel.org/userspace-api/media/v4l/field-order.html)
- [Rockchip BT.656 / BT.1120 TX: Timing, Pin Mapping and Linux Display Configuration](/articles/039-rockchip-bt656-bt1120/)
