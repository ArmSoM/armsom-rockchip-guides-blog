---
title: 'OV9281 at 120 fps: what does the 156 mW figure tell you?'
description: Separate frame timing, CSI-2 payload and sensor power before specifying the OV9281 on a Rockchip camera board.
excerpt: Separate frame timing, CSI-2 payload and sensor power before specifying the OV9281 on a Rockchip camera board.
translation_key: ov9281-frame-rate-power-conditions
slug: ov9281-frame-rate-power-conditions
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- OV9281
- CSI-2
- RAW10
image: /assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions.webp
social_image: /assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions-share.webp
social_image_alt: Active RAW10 payload for full-resolution OV9281 video split across two data lanes
---

The public brief gives both a full-resolution frame rate and active power. It does not provide a measurement for every combination of output interface, bit depth, exposure and temperature. Give timing and power separate acceptance criteria.

## Budget the receiver bandwidth

At 1280×800, 120 fps and RAW10, active pixels alone account for 1.2288 Gbit/s. Split over two CSI-2 data lanes, that is 614.4 Mbit/s per lane before protocol overhead. A parallel DVP connection requires a separate calculation using its bus width, pixel clock and blanking.

```text
1280 × 800 × 120 × 10 = 1,228,800,000 bit/s
1,228,800,000 ÷ 2 = 614,400,000 bit/s
1,000 ms ÷ 120 ≈ 8.33 ms
```

![Active RAW10 payload for full-resolution OV9281 video split across two data lanes](/assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions.webp)

## Measure frames at capture

Fix the mode, bit depth, exposure and input clock. Save the negotiated capture format. At 120 fps a frame lasts about 8.33 ms. Collect sequence numbers and timestamps across a sustained capture. A preview window can drop or repeat frames independently of the sensor.

For example, 1,200 frames in ten seconds gives a mean of 120 fps. A gap of about 16.7 ms followed by a very short interval calls for inspecting timestamps and the capture queue before accepting the timing result.

## Choose the power measurement point

OMNIVISION lists 156 mW active power and 150 µA standby current. To compare a module with the sensor, measure voltage and current on each sensor rail and sum their products. A reading at the board connector also includes regulators and other components. Publish interface, operating mode, exposure, temperature and measurement point alongside the result.

## Technical references and further reading

- [OMNIVISION · OV9281](https://www.ovt.com/products/ov9281/)
- [OV9281 Product Brief v1.4 (PDF)](https://www.ovt.com/wp-content/uploads/2024/05/OV9281-PB-v1.4-WEB.pdf)
- [Rockchip VI Driver: ISP, VICAP, Sensors and Camera Debugging](/articles/074-rockchip-vi-driver/)
