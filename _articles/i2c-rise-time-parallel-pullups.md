---
title: 'I²C works at 100 kHz but loses ACKs at 400 kHz: size the pull-ups'
description: Bound the pull-up from both the bus capacitance and the weakest device’s sinking capability, then measure the edge.
excerpt: Bound the pull-up from both the bus capacitance and the weakest device’s sinking capability, then measure the edge.
translation_key: i2c-rise-time-parallel-pullups
slug: i2c-rise-time-parallel-pullups
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- Fast-mode
- pull-up
image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image_alt: Permitted pull-up range and the parallel 4.7 kΩ pair in the 200 pF example
---

## Calculate the design window

Assume 3.3 V Fast-mode, 200 pF and a 300 ns maximum rise time between 30% and 70% of supply. The RC calculation gives an upper limit of about 1.77 kΩ. If the weakest driver guarantees at most 0.4 V low at 3 mA, the lower bound is about 0.97 kΩ. Substitute actual device limits before choosing a resistor.

## Include the carrier and accessories

Two 4.7 kΩ resistors on the same rail combine to about 2.35 kΩ. At the assumed capacitance this predicts a 398 ns rise, above the example limit. An expansion board may add both capacitance and conductance; counting boards alone cannot predict the edge.

```text
Rmin = (3.3 V − 0.4 V) / 3 mA ≈ 0.97 kΩ
Rmax = 300 ns / (0.8473 × 200 pF) ≈ 1.77 kΩ
4.7 kΩ ∥ 4.7 kΩ = 2.35 kΩ
tr ≈ 0.8473 × 2350 Ω × 200 pF ≈ 398 ns
```

![Permitted pull-up range and the parallel 4.7 kΩ pair in the 200 pF example](/assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp)

## Check the waveform at the receiver

Measure SDA and SCL from 30% to 70% near the far receiver. Measure VOL while the weakest device pulls low. Record probe capacitance, wiring and installed modules. If timing passes but NACKs persist, continue with addressing, power and transaction order.

With the same 2.35 kΩ pull-up and only 100 pF, the estimate drops to 199 ns. If two wiring arrangements measure near 200 and 400 ns, investigate the capacitance added by the cable and module before changing resistors.

## Sources and related reading

- [Texas Instruments · I²C Bus Pullup Resistor Calculation](https://www.ti.com/lit/an/slva689a/slva689a.pdf)
- [Rockchip I2C: Controller Flow, Timing, DTS and NACK/Timeout Debugging](/articles/071-rockchip-i2c/)
