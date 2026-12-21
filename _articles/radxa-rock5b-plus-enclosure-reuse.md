---
title: Can Radxa ROCK 5B and 5B+ share an enclosure? Check the port positions
description: The board name only differs by a plus sign, but the chassis opening may determine whether the entire design can be reused.
excerpt: The board name only differs by a plus sign, but the chassis opening may determine whether the entire design can be reused. When reviewing ROCK 5B, 5B+ or converting the same industrial case into an ArmSoM terminal, first determine the PCB revision, obtain the corresponding mechanical diagram and interface layout, and then decide whether to use the mold.
translation_key: radxa-rock5b-plus-enclosure-reuse
slug: radxa-rock5b-plus-enclosure-reuse
lang: en
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

When reviewing ROCK 5B, 5B+ or converting the same industrial case into an ArmSoM terminal, first determine the PCB revision, obtain the corresponding mechanical diagram and interface layout, and then decide whether to use the mold.

## Determine the coordinate datum of hole position

Taking the center of a clear mounting hole as the origin, measure the center of the network port, USB, display port and edge of the PCB. The angles of view of different drawings may be mirror images of each other. When comparing the drawings, the first pin and the component surface are marked at the same time. Whether the holes are aligned depends on whether the plug can be fully inserted.

## Check the volume after installing accessories

Incorporate bend radii for SSDs, heat sinks, fans, antenna tails, and power and HDMI cables. When the cable needs to be folded back from the side of the casing, draw the actual path. The assembly process is equally important, and it must be verified whether the last screw can be tightened.

## Make a reviewable judgment

Use an equal-proportion hole template or the first version of the casing to test-install, and record the results of plugging, unplugging, locking and disassembly of each interface. Only part of the bracket can be reused if the fixing holes are consistent. Whether the entire shell can be reused still depends on all external interfaces and heat dissipation conditions.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Radxa ROCK 5B Series Description](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)
- [Radxa ROCK 5B series hardware interface](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)

## Related questions

- [Will a Raspberry Pi 40-pin HAT fit on ArmSoM? Four measurements to take](/articles/pi-hat-standoff-pin-clearance/)
- [Why an Orange Pi heatsink can still collide with the SSD inside a case](/articles/orange-pi-heatsink-case-clearance/)
