---
title: RK3568 reports 24 MHz but the pin is quiet. Where did the clock go?
description: On an RK3568 design such as Sige3, a reported rate, a pin assignment and a waveform at the load answer three different questions.
excerpt: On an RK3568 design such as Sige3, a reported rate, a pin assignment and a waveform at the load answer three different questions.
translation_key: rk3568-reference-clock-pinmux-24mhz
slug: rk3568-reference-clock-pinmux-24mhz
lang: en
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568
- CLK_WIFI
- Pinmux
image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image_alt: Trace the clock from its provider through the pin mux to the peripheral input.
---

## Trace the reference input

Follow the peripheral clock input back through the schematic to the SoC ball, mux function and intermediate components. Rockchip’s RK3568 example uses `CLK_WIFI` from PMUCRU. Confirm that your board routes the signal and that it has no conflicting owner. Only certain pins can output clocks.

## Compare idle and active states

On a debug system with authorized `debugfs` access, capture both states. Read the parent, rate and enable count in `clk_summary`. Find the pin owner in `pinmux-pins`. If a search returns nothing, inspect the full listings using your BSP’s names and pin numbers.

```bash
cd /sys/kernel/debug || exit 1
grep -iE 'wifi|clkout|cifout' clk/clk_summary
grep -iE 'wifi|clkout|cifout' pinctrl/*/pinmux-pins
```

![Trace the clock from its provider through the pin mux to the peripheral input.](/assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp)

*Trace the clock from its provider through the pin mux to the peripheral input.*

## Measure the period

At 24 MHz, expect about 41.67 ns per cycle. Use a low-loading probe and short ground connection at an accessible test point, then at the receiver. If only the source toggles, inspect series resistors, buffer enable and solder joints. If it stops only at idle, check runtime power management.

For failures only at power-up, trigger on reset deassertion and locate the first stable cycles. Compare the order and interval with the peripheral’s startup specification. A late snapshot can miss this fault.

**Does `assigned-clock-rates` keep the output running?**

It requests a rate. Identify the consumer that enables the clock, the pin configuration and the stages requiring continuous operation.

## References and further reading

- Rockchip · GPIO Output Clocks V1.1.0 · RK-KF-YF-174 · pp. 17–18
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Hardware documentation](https://docs.armsom.org/armsom-sige3)
- [Rockchip GPIO Output Clocks: Pin Mapping, DTS and Test Procedures](/articles/034-rockchip-gpio-output-clocks/)
- [Linux · Common Clock Framework](https://docs.kernel.org/driver-api/clk.html)
- [Linux · pinctrl](https://www.kernel.org/doc/html/latest/driver-api/pin-control.html)
