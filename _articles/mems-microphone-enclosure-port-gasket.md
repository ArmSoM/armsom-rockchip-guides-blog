---
title: Muffled audio after fitting the lid? Check the MEMS sound path
description: An external microphone on a P2 Pro project can sound clear on the bench and dull inside the enclosure. Keep the recording chain fixed and isolate one mechanical change at a time.
excerpt: An external microphone on a P2 Pro project can sound clear on the bench and dull inside the enclosure. Keep the recording chain fixed and isolate one mechanical change at a time.
translation_key: mems-microphone-enclosure-port-gasket
slug: mems-microphone-enclosure-port-gasket
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- MEMS
- P2 Pro
- PCB
image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image_alt: Check alignment and sealing along the bottom-port path.
---

## Make three comparable recordings

Clamp the source and microphone in place. Fix gain, distance and angle. Bypass automatic gain, noise reduction and beamforming where possible. Record a sweep on the bare board, with the lid fitted as designed, then after reseating the seal at the same screw torque. Compare levels in identical frequency bands.

## Draw a cross section

Trace the panel opening, silicone seal and PCB hole to the bottom port. A narrow neck feeding a large cavity can resonate. A shifted gasket may obstruct the port. An open via inside the seal can admit sound from the enclosure. If peaks move between assemblies, check leakage and compression.

![Check alignment and sealing along the bottom-port path.](/assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp)

*Check alignment and sealing along the bottom-port path.*

## Estimate the board opening

For a bottom-port MEMS part, the guide estimates PCB diameter D from solder ring inner diameter S and acoustic port diameter M. With S at 1.10 mm and M at 0.35 mm, D is 0.80 mm. Check the microphone footprint, alignment tolerance and burrs before releasing a drill file.

```text
D = (S − M) × 0.6 + M
  = (1.10 − 0.35) × 0.6 + 0.35
  = 0.80 mm
```

The 0.80 mm and 0.35 mm circles leave (0.80 − 0.35) ÷ 2 = 0.225 mm radial clearance when centred. Subtract the combined placement and drilling offset along the worst direction to check the narrow side. Gasket movement is a separate tolerance.

**Pressing the lid helps. Use a thicker seal?**

Pressure changes both leakage and cavity volume. Inspect the contact imprint, then repeat with a fresh seal of the same size before changing compression.

## References and further reading

- Rockchip 麦克风结构设计建议 V1.0 · pp. 5–8 · Marked as under revision. Check component specifications and the latest revision before release.
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro Hardware documentation](https://docs.armsom.org/armsom-p2pro)
- [ArmSoM microphone array testing: loudspeakers, recording consistency and voice functions](/articles/rockchip-microphone-array-test/)
