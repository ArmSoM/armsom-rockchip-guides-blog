---
title: RK817 reports 1.8 V, but the peripheral measures zero. Where should you probe?
description: Separate the regulator setpoint, enable state and voltage at the load when debugging a Rockchip carrier.
excerpt: Separate the regulator setpoint, enable state and voltage at the load when debugging a Rockchip carrier.
translation_key: rk817-regulator-enable-versus-voltage
slug: rk817-regulator-enable-versus-voltage
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: power
products: []
tags:
- RK817
- PMIC
- regulator
image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image_alt: The programmed voltage, regulator output and peripheral supply are distinct observations
---

## Identify the same rail

Work back from the peripheral through its supply net, load switch and RK817 output. Match the consumer’s supply reference in the correct board device tree. A regulator.N number can change; use names and connections to identify the rail.

## Read configuration and enable state

regulator_get_voltage can return the configured voltage while the output is disabled. If exported, capture status or the debugfs regulator_summary together with the time, use count and peripheral activity. A shared rail can remain enabled after a single consumer releases it.

```bash
for rail in /sys/class/regulator/regulator.*; do
  [ -r "$rail/name" ] || continue
  printf '%s: ' "$rail"
  cat "$rail/name"
done
# debugfs
cat /sys/kernel/debug/regulator/regulator_summary
```

![The programmed voltage, regulator output and peripheral supply are distinct observations](/assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp)

## Measure on both sides of the path

At the same operating point, measure the regulator output and the device supply pin. A 1.8 V setting, 1.8 V at the output and 0 V at the load direct attention to the intermediate switch, jumper or path. For a drop during startup, trigger a scope capture; a later DC reading can miss it.

Record separate rows for suspend and resume, with the setpoint, enable request, output voltage and load voltage. If the fault occurs only during resume, align traces to the same trigger to see which stage loses power first.

## Sources and related reading

- [Linux · Regulator Consumer Driver Interface](https://docs.kernel.org/power/regulator/consumer.html)
- [Linux · Regulator API](https://docs.kernel.org/driver-api/regulator.html)
- [Complete Rockchip RK817 PMIC Guide: Pins, Power Sequencing, DTS and Debugging](/articles/123-rockchip-rk817-pmic/)
