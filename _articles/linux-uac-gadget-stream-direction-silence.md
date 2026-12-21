---
title: USB audio enumerates but stays silent. Follow UAC IN and OUT
description: Why does playback on a Sige5 Linux host activate a recording path on a USB gadget? Read both directions from the host’s perspective.
excerpt: Why does playback on a Sige5 Linux host activate a recording path on a USB gadget? Read both directions from the host’s perspective.
translation_key: linux-uac-gadget-stream-direction-silence
slug: linux-uac-gadget-stream-direction-silence
lang: en
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige5
tags:
- USB Audio
- UAC
- ALSA
image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image_alt: UAC directions refer to the host. Host playback delivers samples to the gadget.
---

## Follow the samples

Host playback uses OUT. The gadget reads USB data and feeds its local playback path. Host recording uses IN. The gadget captures a microphone and feeds USB. Rockchip’s RV1126/RV1109 Linux 4.19 example calls the first path `UAC_STREAM_RECORD`. Other BSPs may log different names.

## Test one direction at a time

List host playback and capture devices separately. Substitute the right card and device numbers for each. Play a quiet 48 kHz stereo test file, then record five seconds to a new filename. The example assumes stereo capture support. Match channel count and format to the actual hardware.

```bash
aplay -l
arecord -l
aplay -D hw:1,0 probe-48k-stereo.wav
arecord -D hw:1,0 -f S16_LE -r 48000 -c 2 -d 5 -t wav uac-test.wav
```

![UAC directions refer to the host. Host playback delivers samples to the gadget.](/assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp)

*UAC directions refer to the host. Host playback delivers samples to the gadget.*

## Check events and samples

Correlate `STREAM_DIRECTION` and `STREAM_STATE` events with the sample rate, channel count and width. For silent OUT, check for nonzero samples at the USB reader and inspect the speaker route. For silent IN, monitor the local microphone upstream of USB.

Five seconds at 48 kHz, stereo, 16 bits per sample gives 960,000 PCM bytes plus the WAV header. A perfectly sized recording can still contain only zeros, so inspect levels and listen.

**Does enumeration imply duplex support?**

A microphone-only gadget may offer no playback endpoint. Check both lists before debugging a missing path.

## References and further reading

- Rockchip · Linux UAC App V1.1.0 · RK-KF-YF-527 · pp. 4–9, 17, 20–21
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardware documentation](https://docs.armsom.org/armsom-sige5)
- [Rockchip USB Gadget UAC: Audio Configuration, Tests and Device Descriptors](/articles/163-rockchip-usb-gadget-uac/)
- [ALSA · aplay / arecord](https://manpages.debian.org/bookworm/alsa-utils/aplay.1.en.html)
