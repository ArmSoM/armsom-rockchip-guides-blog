---
title: A GPIO reads one while the peripheral stays in reset. Is that correct?
description: Map a Linux GPIO descriptor value to the RESET_N test point on a SoM carrier.
excerpt: Map a Linux GPIO descriptor value to the RESET_N test point on a SoM carrier.
translation_key: som-gpio-active-low-reset-polarity
slug: som-gpio-active-low-reset-polarity
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- GPIO
- SoM
- RESET_N
image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image_alt: Pin levels corresponding to asserted and released active-low reset
---

## Find the source of the reading

The descriptor API interprets one as asserted. When reset is declared active-low, a driver requesting reset produces a low level at the GPIO. A scope voltage, raw GPIO sample and logical read describe different layers. Label the observation before interpreting it.

## Trace the signal across the carrier

Mark the SoC pad, any inverter or level shifter, and the peripheral reset pin. Check the polarity in the device tree for this board revision. If the levels differ at the two ends, inspect the intervening circuitry. A released open-drain line also depends on its pull-up and supply.

```bash
gpioinfo --version
gpioinfo --help
gpioinfo
```

![Pin levels corresponding to asserted and released active-low reset](/assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp)

## Watch an ordinary start

Use gpioinfo to identify the line and current consumer. Measure reset assertion and release at the peripheral during normal startup. If release is late, check the pull-up and power sequence. Leave a driver-owned line under its existing control while probing the circuit.

Consider an open-drain reset pulled up to the peripheral's 1.8 V rail. After the GPIO releases the line, the test point may stay near zero until that rail rises. Capture power and reset together to see this sequence.

## Sources and related reading

- [Linux · GPIO Descriptor Consumer Interface](https://docs.kernel.org/driver-api/gpio/consumer.html)
- [libgpiod · gpioinfo](https://libgpiod.readthedocs.io/en/v2.3.1/gpioinfo.html)
- [Rockchip GPIO Developer Guide: Kernel, U-Boot, Debugging, Suspend and Interrupts](/articles/068-rockchip-gpio/)
