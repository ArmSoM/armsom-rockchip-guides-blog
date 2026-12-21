---
title: Why an MCU panel loses its 60 Hz timing budget with RGB888_3X8
description: The resolution stays constant but each pixel now takes three transfers. Check the panel write cycle before editing an 8080 display timing.
excerpt: The resolution stays constant but each pixel now takes three transfers. Check the panel write cycle before editing an 8080 display timing.
translation_key: rockchip-mcu-rgb888-3x8-write-cycle
slug: rockchip-mcu-rgb888-3x8-write-cycle
lang: en
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM1
tags:
- MCU
- RGB888
- '8080'
image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image_alt: The same panel model needs different clocks for two bus formats. The dashed line marks the example ceiling.
---

## Include blanking and bus format

The example has 345 positions per line including blanking, 505 lines per frame and nine clocks per transfer. One transfer per pixel at 60 Hz needs 94.0815 MHz. `MEDIA_BUS_FMT_RGB888_3X8` sends three bytes separately, raising demand to 282.2445 MHz.

## Turn minimum cycle time into a ceiling

Assume each transfer must last at least 66 ns. Nine clocks must span that interval, so the maximum clock here is about 136.36 MHz. Tripling the clock would leave too little time for the panel.

```text
60 × 345 × 505 × 9 × 1 =  94 081 500 Hz
60 × 345 × 505 × 9 × 3 = 282 244 500 Hz
9 / (66 × 10⁻⁹ s)       ≈ 136.36 MHz
24 × 345 × 505 × 9 × 3 = 112 897 800 Hz
```

![The same panel model needs different clocks for two bus formats. The dashed line marks the example ceiling.](/assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp)

*The same panel model needs different clocks for two bus formats. The dashed line marks the example ceiling.*

## Find a feasible test point

At 24 Hz with three transfers, demand falls to 112.90 MHz and each transfer lasts about 79.7 ns. If the panel accepts this rate, verify controller limits, actual clock division, write pulse width and data setup and hold. Display alternating bars and measure WR.

For a custom CM1 carrier review, record transfers per pixel, minimum write cycle and measured WR timing together. These example figures are not module defaults.

**Is 24 Hz a product setting?**

Only one timing constraint has passed. Check pin routing, refresh range, initialization and motion quality. If 60 Hz is mandatory, reconsider bus width or panel choice.

## References and further reading

- Rockchip · RGB and MCU Interfaces V1.1.0 · RK-YH-YF-483 · pp. 17–19
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 Hardware documentation](https://docs.armsom.org/armsom-cm1)
- [Rockchip RGB/MCU Developer Guide: Pin Mapping, Panels, SPI and Timing](/articles/052-rockchip-rgb-mcu/)
