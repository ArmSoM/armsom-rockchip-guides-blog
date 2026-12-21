---
title: RK3506 DSMAudio clips at high volume. How should the RC divider be sized?
description: Changing a divider resistor affects both amplifier drive and cutoff frequency. Use the RK3506G reference circuit to estimate both before replacing parts.
excerpt: Changing a divider resistor affects both amplifier drive and cutoff frequency. Use the RK3506G reference circuit to estimate both before replacing parts.
translation_key: rk3506-dsmaudio-rc-divider-clipping
slug: rk3506-dsmaudio-rc-divider-clipping
lang: en
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Forge1
tags:
- RK3506G
- DSMAudio
- RC
image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image_alt: In this single-leg model R2 sets both attenuation and the filter time constant.
---

## Locate the first clipped waveform

Confirm differential DSM outputs and a reconstruction filter. Start with a quiet sine tone and compare the filtered differential signal with the amplifier output as level rises. Use consistent peak-to-peak units. Never compare Vrms directly with Vpp. Forge1 uses RK3506J, so verify its circuit separately.

## Include the divider in the filter

Model one leg with series R1 and parallel R2 and C to the reference node. Assume high amplifier input impedance. With 5.6 kΩ, 1 kΩ and 5.6 nF respectively, low-frequency gain is about 0.152. The capacitor sees approximately 848 Ω.

```text
A = R2 / (R1 + R2) = 1 / 6.6
R_eq = (R1 × R2) / (R1 + R2) ≈ 848 Ω
f_c = 1 / (2π × R_eq × C) ≈ 33.5 kHz
```

![In this single-leg model R2 sets both attenuation and the filter time constant.](/assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp)

*In this single-leg model R2 sets both attenuation and the filter time constant.*

## Measure with the actual load

An equivalent 3.3 Vpp input on that leg gives about 0.50 Vpp at low frequency and a cutoff near 33.5 kHz. Include finite input impedance in the parallel load. Match both legs, check differential swing and common-mode limits, then sweep frequency again.

For example, doubling capacitance to 11.2 nF lowers the ideal cutoff from 33.5 to about 16.75 kHz. It changes treble response while barely affecting low-frequency overload.

**Will a larger capacitor fix overload?**

It lowers cutoff with little change to low-frequency gain. Check amplifier headroom first to avoid losing treble while clipping persists.

## References and further reading

- Rockchip · DSMAudio Interface Circuit Design V1.2 · 2026-03-03 · pp. 7–9
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Hardware documentation](https://docs.armsom.org/armsom-forge1)
- [RK3506 audio design: SAI, PDM, ASRC and DSM](/articles/rk3506-audio-hardware-design/)
