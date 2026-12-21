---
title: Measuring RK3588 rail ripple without counting a voltage change
description: A scope on a Sige7 or custom RK3588 board may include two supply levels in one peak-to-peak reading. Identify the rail, probe return and time window first.
excerpt: A scope on a Sige7 or custom RK3588 board may include two supply levels in one peak-to-peak reading. Identify the rail, probe return and time window first.
translation_key: rk3588-ripple-dvfs-probe
slug: rk3588-ripple-dvfs-probe
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- Sige7
- CM7S
tags:
- RK3588
- DVFS
- VDD_LOGIC
image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image_alt: Separate steady windows keep the voltage transition out of the ripple reading.
---

## Change the ground connection first

Find a decoupling capacitor near the chip and identify ground and the low-voltage rail. Rockchip suggests a 200 MHz scope sampling at 1 GS/s or faster. Probe across the capacitor with a ground spring. Keep load and scale fixed. If spikes shrink with the shorter return, investigate pickup in the probe loop.

## Measure the plateaus separately

A transition from 0.80 V to 0.90 V adds a 100 mV step to the trace. Measure Vpp in equal stable windows and report transition overshoot separately. Follow the BSP test procedure to hold the relevant block at its highest supported operating point. Log actual frequency and temperature.

```text
Vpp(A) = max(A) − min(A)
Vpp(B) = max(B) − min(B)
ΔV = 0.90 V − 0.80 V = 100 mV
```

![Separate steady windows keep the voltage transition out of the ripple reading.](/assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp)

*Separate steady windows keep the voltage transition out of the ripple reading.*

## Check the full rail name

Rockchip lists ±5% for `VDD_LOGIC` on RK3588 and ±3% on RK3588S. Vpp alone cannot show whether both limits are met. Keep the DC reference, extrema, attenuation and bandwidth setting.

Assume a 0.90 V target with a ±5% window, giving 0.855–0.945 V. Both 0.88–0.92 V and 0.91–0.95 V give 40 mV peak to peak. Only the second crosses the upper bound, by 5 mV. Preserve the DC level to catch this distinction.

**Can I reuse a CM7S carrier measurement?**

The carrier input describes power reaching the module. A core rail inside the module needs its own test point.

## References and further reading

- Rockchip 电源纹波测试指南 V1.10 · pp. 11, 17–18
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Hardware documentation](https://docs.armsom.org/armsom-cm7s)
- [Reading the RK3588 hardware test report: power, DDR and interface validation](/articles/rk3588-hardware-test-report/)
