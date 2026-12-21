---
title: 'Radxa fan spins but the board runs hot: checking PWM and tachometer feedback'
description: When the fan is energized and rotates, it only means that the motor receives power.
excerpt: When the fan is energized and rotates, it only means that the motor receives power. Speed ​​control also depends on fan type, interface definition, drive strategy and airflow direction. When purchasing a ROCK 5B or Sige7 fan, you should check the voltage, socket pin sequence, and whether the fan supports speed measurement or speed adjustment based on the exact board type.
translation_key: radxa-fan-pwm-tach-verification
slug: radxa-fan-pwm-tach-verification
lang: en
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Speed ​​control also depends on fan type, interface definition, drive strategy and airflow direction. When purchasing a ROCK 5B or Sige7 fan, you should check the voltage, socket pin sequence, and whether the fan supports speed measurement or speed adjustment based on the exact board type.

## Divide control and feedback into two columns

Confirm what control signals the board can output, what inputs the fan can accept, and whether there is speed feedback. Two-, three-, and four-wire fans have different possible functions and cannot be judged by the color of the wires alone. When there is no speed feedback, use other methods to observe the speed or temperature response.

## Verify the two intervals of the temperature control curve

Pay attention to the low-speed behavior of the fan during cold start, and then run a fixed load to observe whether the rotation speed changes after heating up. If the rotational speed increases but the temperature is still high, check the radiator contact and the air inlet and outlet paths. If the control value changes but the speed remains unchanged, check the pins, fan specifications and drive.

## Allowing stalling to be discovered

In controlled testing, check how the system reports fan failure and pay attention to whether processor frequency limiting and alarms occur as designed. The complete machine test form should indicate the ambient temperature, casing status, load, and respective evidence of control and feedback.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Radxa ROCK 5B series hardware interface](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Linux kernel temperature control interface](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## Related questions

- [Rockchip builds slow down over time: temperature, memory or storage?](/articles/rockchip-build-slowdown-thermal-io/)
- [Thermal testing a fanless FriendlyELEC gateway inside a control cabinet](/articles/nanopi-fanless-cabinet-derating/)
