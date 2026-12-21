---
title: Noise rises between words. How to isolate AGC in Rockchip VQE
description: On a P2 Pro voice prototype, a fan becomes audible during pauses. Reuse one raw recording to isolate the effect of automatic gain.
excerpt: On a P2 Pro voice prototype, a fan becomes audible during pauses. Reuse one raw recording to isolate the effect of automatic gain.
translation_key: rockchip-vqe-agc-noise-speech-test
slug: rockchip-vqe-agc-noise-speech-test
lang: en
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- VQE
- AGC
- Audio
image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image_alt: Fixed intervals separate close speech, noise during pauses and soft speech.
---

## Give every run the same input

Fix microphone position, fan speed and analog gain. Record close speech from 0 to 2 seconds, a pause from 2 to 4 and quiet speech from 4 to 6. Check the raw waveform for clipping. If your SDK includes VQE, replay offline with identical noise reduction and echo cancellation.

## Change just the gain ceiling

Keep raw.wav. Export agc-a.wav with current settings, then reduce `max_gain` by 3 dB for agc-b.wav as a trial. Align processing delays before comparison and disable export normalization. Read RMS and peak values for the pause with the command below, then repeat for quiet speech.

```bash
for f in raw.wav agc-a.wav agc-b.wav; do
    printf '%s\n' "$f"
    ffmpeg -hide_banner -nostats -i "$f" \
      -af 'atrim=start=2:end=4,astats=reset=0' \
      -f null -
done
```

![Fixed intervals separate close speech, noise during pauses and soft speech.](/assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp)

*Fixed intervals separate close speech, noise during pauses and soft speech.*

## Listen for missing syllables

If the pause gets quieter but soft syllables disappear, restore the ceiling. Check the noise gate `fRth0` and expansion boundary `fRth1` separately. If only word endings swell, hold thresholds steady and vary one timing parameter per run.

Suppose pause RMS falls from −48 to −51 dBFS and soft speech falls from −32 to −35 dBFS. The level gap remains 16 dB. A quieter noise floor alone does not demonstrate clearer speech.

**Does `max_peak` prevent overload?**

It applies a soft limit. Transients can exceed it. Inspect the raw signal for flat peaks and preserve headroom through capture and processing.

## References and further reading

- Rockchip · Voice Quality Enhancement (VQE) V2.0.1 · RK-KF-SF-958 · pp. 6, 31–33
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro Hardware documentation](https://docs.armsom.org/armsom-p2pro)
- [Rockchip VQE: modules, interfaces and complete parameters](/articles/178-rockchip-audio-vqe/)
- [FFmpeg · astats](https://ffmpeg.org/ffmpeg-filters.html#astats)
