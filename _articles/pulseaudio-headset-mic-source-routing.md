---
title: Headphones work but Linux still records the onboard microphone
description: Playback and capture can switch independently. With a known working headset, check jack detection, available inputs and the recording stream in that order.
excerpt: Playback and capture can switch independently. With a known working headset, check jack detection, available inputs and the recording stream in that order.
translation_key: pulseaudio-headset-mic-source-routing
slug: pulseaudio-headset-mic-source-routing
lang: en
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Sige7
tags:
- PulseAudio
- ALSA
- ES8388
image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image_alt: Follow a jack event through the input list to the active application stream.
---

## Compare unplugged and plugged states

Check the socket has a microphone contact and matches the headset wiring. Find the analog codec in the card list and replace 0 below with its number. Read controls twice. The ES8388 example reports Headphone Jack and Headset Mic Jack separately. Other drivers may use different names.

## Locate the live recording

Keep recording while running these commands. Read the server name from `pactl info`. Match the second column of the short `source-outputs` list to an ID in sources. A name ending in `.monitor` usually means the application is recording playback audio.

```bash
cat /proc/asound/cards
amixer -c 0 contents | grep -i -A 3 jack
pactl info
pactl list short sources
pactl list short source-outputs
pactl list sources
```

![Follow a jack event through the input list to the active application stream.](/assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp)

*Follow a jack event through the input list to the active application stream.*

## Follow the first missing change

If only headphones register, inspect wiring and driver detection. If both controls change but the input port is missing, review the card profile and UCM routing. For a PipeWire server, check session manager policy too.

On a board such as Sige7, two microphones on one card may share a source. Even if the ID stays the same, check Active Port in pactl list sources.

**Why did changing the default input do nothing?**

An existing stream can stay on its previous source. Reopen recording, verify the source ID and active port, then speak near each microphone in turn and play back the result.

## References and further reading

- Rockchip · PulseAudio V1.0.0 · RK-KF-YF-930 · pp. 3–4, 7, 11–12
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [Rockchip PulseAudio: UCM/UCM2 and JACK detection](/articles/181-rockchip-pulseaudio/)
- [PulseAudio · pactl](https://manpages.debian.org/trixie/pulseaudio-utils/pactl.1.en.html)
