---
title: Identical PDM channels. Is the second microphone actually working?
description: A stereo WAV from an external P2 Pro audio front end proves that two channels were recorded. To verify both microphones, alternate the source position and examine the shared data line.
excerpt: A stereo WAV from an external P2 Pro audio front end proves that two channels were recorded. To verify both microphones, alternate the source position and examine the shared data line.
translation_key: pdm-microphone-identical-stereo-slots
slug: pdm-microphone-identical-stereo-slots
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- PDM
- P2 Pro
- SDI
image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image_alt: The microphones take turns driving DATA. Z denotes high impedance.
---

## Exclude a software copy

Capture two raw channels without downmixing, mono duplication or signal processing. Move a small speaker close to A, then B, recording both active passages. Check whether the louder channel changes with position. Compare paired samples as well. Identical silence tells you little.

This checks the first five seconds of 16-bit stereo PCM in `stereo.wav`. It counts equal pairs excluding double zeros. Record again if the denominator is zero.

```python
import wave
from struct import iter_unpack

with wave.open("stereo.wav", "rb") as w:
    if (w.getnchannels(), w.getsampwidth()) != (2, 2):
        raise ValueError("16-bit PCM stereo WAV required")
    data = w.readframes(w.getframerate() * 5)
pairs = list(iter_unpack("<hh", data))
active = [(a, b) for a, b in pairs if a or b]
print("L == R", sum(a == b for a, b in active), "/", len(active))
```

## Why an empty slot can carry data

Two microphones sharing DATA use opposite L/R selections and drive alternate slots according to their timing diagrams. With one part missing or poorly soldered, the released high-impedance line can retain the last level. The receiver may sample the same bit again.

![The microphones take turns driving DATA. Z denotes high impedance.](/assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp)

*The microphones take turns driving DATA. Z denotes high impedance.*

## Trace the slot back to the part

Confirm clock edges and valid data windows from the microphone datasheet. Compare CLK, DATA, select pins and joints with a known good board. The guide suggests a 2.2 kΩ discharge load for factory diagnostics. Check drive strength and timing margin before evaluating it on a prototype.

If both positions return 120000 / 120000, capture upstream of the app. Distinct raw channels point to app routing. If the raw pairs are identical too, check whether the second device drives DATA. A few equal samples cannot diagnose a bad joint.

**The channels differ but are reversed. What now?**

Map each microphone to its capture index. `LR_CH_EX` in the guide affects every SDI path, which matters if only one pair is reversed.

## References and further reading

- Rockchip PDM 接口硬件应用指南 V1.1 · pp. 5–6 · Marked as under revision. Check component specifications and the latest revision before release.
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro Hardware documentation](https://docs.armsom.org/armsom-p2pro)
- [RK3308 microphone arrays: analog, I2S, PDM and loopback](/articles/rk3308-audio-array-hardware-design/)
