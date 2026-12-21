---
title: Why can two ten-second 24-bit PCM recordings differ by 960,000 bytes?
description: On an RK3308 audio board, separate sample precision, ALSA storage width and the slots on the I²S wire.
excerpt: On an RK3308 audio board, separate sample precision, ALSA storage width and the slots on the I²S wire.
translation_key: alsa-s24-3le-recording-size-i2s-slots
slug: alsa-s24-3le-recording-size-i2s-slots
lang: en
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- RK3308
- ALSA
- I2S
image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image_alt: Storage width determines file size for ten seconds of 48 kHz stereo PCM.
---

## Define the file first

Use headerless interleaved stereo at 48 kHz for exactly ten seconds. Each channel contains 480,000 samples. ALSA S24_3LE packs a sample into three bytes. S24_LE carries 24 meaningful bits in a four-byte container. Both can preserve the same sample precision.

## Count bytes and clocks separately

The packed file contains 2,880,000 bytes. The four-byte form uses 3,840,000 bytes, a difference of 960,000 bytes. With two 32-bit physical slots per frame, a 48 kHz LRCLK corresponds to a 3.072 MHz BCLK. A change to application-side packing alone tells you nothing conclusive about the pin clock.

![Storage width determines file size for ten seconds of 48 kHz stereo PCM.](/assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp)

*Storage width determines file size for ten seconds of 48 kHz stereo PCM.*

```text
48000 × 2 × 10 = 960000 samples
S24_3LE     960000 × 3 B = 2880000 B
S24_LE      960000 × 4 B = 3840000 B
BCLK        48000 × 2 slots × 32 bits = 3072000 Hz
```

## Check a P2 Pro capture

Record the PCM device, negotiated format, channels and rate actually used. An ALSA plug-in can convert between the hardware and application formats. Compare raw byte counts, or allow for container overhead in WAV files. If duration is also wrong, check frame counts and overruns before choosing a three- or four-byte stride in the reader.

While hardware capture is open, inspect the corresponding `/proc/asound/card*/pcm*c/sub*/hw_params` and compare it with the application request. Identify the active card and substream first. A closed stream cannot supply the negotiated settings for that recording.

**How can a one-second sample check the recording script?**

Capture exactly 48,000 stereo frames at 48 kHz as raw PCM. Three bytes per channel sample give 288,000 bytes. A four-byte container gives 384,000. For a WAV file, compare the size of its data chunk instead of the size of the entire file.

## Sources and related reading

- [ALSA · PCM formats](https://www.alsa-project.org/alsa-doc/alsa-lib/group___p_c_m.html)
- [ASoC · Digital audio interfaces](https://docs.kernel.org/sound/soc/dai.html)
- [ArmSoM · P2 Pro](https://docs.armsom.org/armsom-p2pro)
- [Linux · ALSA proc files](https://docs.kernel.org/sound/designs/procfile.html)
- [RK730 clocks and audio paths: PLL, I2S, sidetone and I2C](/articles/rk730-clocks-audio-i2c/)
