---
title: ArmSoM P2 Pro audio drift. How far apart do two recordings move in a minute?
description: Two tracks start 50 ms apart and diverge by another 3 ms in a minute. Measure the distance between two shared sounds to cancel the fixed start offset.
excerpt: Two tracks start 50 ms apart and diverge by another 3 ms in a minute. Measure the distance between two shared sounds to cancel the fixed start offset.
translation_key: p2-pro-audio-clock-drift-two-markers
slug: p2-pro-audio-clock-drift-two-markers
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- P2 Pro
- RK3308
- ALSA
image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image_alt: After aligning the first markers, B counts 144 more frames by the second marker.
---

## Record the same two sounds

Call the P2 Pro capture path A and an independent USB recorder B. Set both to 48 kHz. Keep microphones and source still. Play two short sounds about a minute apart and mark their onsets consistently in each waveform. One stereo frame contains both channels.

## Subtract within each track first

In the example, A marks frames 4,800 and 2,884,800. B marks 7,200 and 2,887,344. The initial difference is 2,400 frames. Subtracting each pair leaves B with 144 more frames over the interval. At 48 kHz that is 3 ms, or +50 ppm relative to A.

![After aligning the first markers, B counts 144 more frames by the second marker.](/assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp)

*After aligning the first markers, B counts 144 more frames by the second marker.*

```python
rate = 48_000
a = 2_884_800 - 4_800
b = 2_887_344 - 7_200
delta = b - a
print(delta)                    # 144
print(delta * 1_000 / rate)     # 3.0 ms
print(delta * 1_000_000 / a)    # 50.0 ppm
```

## Test the trend halfway

Add a marker around 30 seconds. A difference near 72 frames after alignment fits a steady drift. For a sudden step, check ALSA `xrun` logs, lost frames and reconnect times. Aligning the start only fixes the constant offset.

At a steady +50 ppm, the predicted drift over ten minutes is 30 ms in addition to the starting offset. Repeat the measurement over ten minutes to see whether the short sample predicts a real session.

**Does this prove the USB oscillator is fast?**

It establishes a relative frame count. PipeWire may already resample audio. Record the capture path, conversions and time reference before drawing conclusions about hardware.

## References and further reading

- [ArmSoM P2 Pro · Product page](https://www.armsom.org/p2pro) · [Hardware documentation](https://docs.armsom.org/armsom-p2pro)
- [ArmSoM P2 Pro: microphone capture, voice interaction and network audio](/articles/p2pro-voice-audio-applications/)
- [ALSA · PCM](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)
- [PipeWire · Clock and resampling](https://docs.pipewire.org/page_man_pipewire-props_7.html)
