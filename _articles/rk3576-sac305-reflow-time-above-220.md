---
title: RK3576 reflow checks. Two boards peak at 245 °C but only one meets the time window
description: Read the actual temperature trace for RK3576 chip assembly with SAC305 paste. Two joints can reach the same peak yet spend very different times above 220 °C.
excerpt: Read the actual temperature trace for RK3576 chip assembly with SAC305 paste. Two joints can reach the same peak yet spend very different times above 220 °C.
translation_key: rk3576-sac305-reflow-time-above-220
slug: rk3576-sac305-reflow-time-above-220
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- SAC305
- SMT
image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image_alt: The sketch separates soak, time above 220 °C and peak temperature.
---

## Map the thermocouples

Mark a point near a large copper area and a faster heating location on a trial board. Record probe placement, board thickness, loading and conveyor speed. The reference gives a 1–2 °C/s rise and 60–90 seconds at 150–180 °C. Oven setpoints alone cannot establish these values.

## Subtract the two crossings

In this example A crosses 220 °C at 176 seconds and cools back through it at 243 seconds. Its 67 seconds fit the 60–80 second reference. B spends only 54 seconds above the line. Both peak at 245 °C, yet B needs review.

```text
A    243 s − 176 s = 67 s    ✓  60–80 s
B    246 s − 192 s = 54 s    <  60 s
```

![The sketch separates soak, time above 220 °C and peak temperature.](/assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp)

*The sketch separates soak, time above 220 °C and peak temperature.*

## Record peak duration separately

The sheet lists 245 ± 5 °C, a peak time of 15–30 seconds and a recommended cooling rate magnitude up to 2 °C/s. Agree on the peak interval definition with the assembler. Check paste and component limits and remeasure every point after adjustments.

Run a matched test board rotated 180° at the same belt speed with probes in equivalent positions. If the cold spot follows the copper, examine local thermal mass. If it stays on one side of the oven, check rail position, airflow and loading.

**Can I use this for CM5 carrier connectors?**

The profile covers the RK3576 chip. Check the carrier drawing and connector limits separately. For CM001 jobs, review both files below and prefer nitrogen reflow for the underside 100-pin BTB socket to reduce oxidation.

- CM001 贴片工艺说明.docx
- CM001-1V2_PCBA加工工艺说明-V1.0.docx

## References and further reading

- RK3576 Reflow 工艺参考 · p. 1
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardware documentation](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardware documentation](https://docs.armsom.org/armsom-sige5)
- [RK3576 hardware bring-up: minimum system and first-power checks](/articles/rk3576-hardware-bringup/)
