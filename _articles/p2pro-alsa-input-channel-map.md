---
title: "ArmSoM P2 Pro microphone arrays: map each physical mic to its ALSA channel"
description: "Identify the capture device and hardware format, then match one microphone at a time to a channel in a multichannel WAV recording."
excerpt: "Identify the capture device and hardware format, then match one microphone at a time to a channel in a multichannel WAV recording."
translation_key: "p2pro-alsa-input-channel-map"
slug: "p2pro-alsa-input-channel-map"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: ["P2pro"]
tags: ["P2 Pro", "RK3308B-S", "ALSA", "audio"]
image: "/assets/rk3308bs/p2pro-layout.webp"
social_image: "/assets/rk3308bs/p2pro-layout.webp"
social_image_alt: "ArmSoM P2 Pro board and connector layout"
---

Before beamforming or estimating direction of arrival, determine which microphone feeds each channel of the captured WAV. All the meters can move while the channel order is wrong. On the P2 Pro, keep the board revision, connector pinout and wiring harness with your result. The audio header offers microphone inputs; the actual array depends on what you connect. [P2 Pro audio interface documentation](https://docs.armsom.org/armsom-p2pro)

![ArmSoM P2 Pro board and connector layout](/assets/rk3308bs/p2pro-layout.webp)

## Ask the capture device what it accepts

Run `arecord -l` and identify the onboard capture interface among any USB devices. Replace the sample device `hw:0,0` below with the correct card and device. The second command prints hardware constraints; the default requested format may subsequently fail to negotiate.

```bash
arecord -l
arecord -D hw:0,0 --dump-hw-params -d 1 -t raw /dev/null
```

Record the supported channel count, sample rate and format. If four-channel 48 kHz signed 16-bit capture is supported, try `arecord -D hw:0,0 -c 4 -r 48000 -f S16_LE -d 10 take.wav`. A device that opens only at a wider channel count should be captured in that mode. Select the wired channels during analysis and retain the raw recordings. [ALSA arecord implementation and manual](https://github.com/alsa-project/alsa-utils/tree/master/aplay)

## Stimulate one microphone at a time

Label the physical positions A to D. Keep gain and sound-source level fixed. Record a quiet interval, then bring the same source close to A, B, C and D in separate logged intervals. Split the channels in a multitrack editor and compare each one's rise above its own noise floor. Room leakage will make adjacent microphones respond too.

| Result | Interpretation or next check |
| --- | --- |
| The A interval is repeatedly strongest on WAV channel 3 | Record A → 3, then reverse the A/B stimulus order and repeat. |
| Only one channel changes throughout | Verify the capture interface, mixer routing and wiring. |
| Two waveforms are almost sample-identical | Check mono duplication, plugin remixing and application channel selection. |
| One input clips or stays at its noise floor | Inspect its gain, microphone connection and supply. |

Save the accepted mapping alongside the sound-card configuration. For algorithms that depend on phase or polarity, perform a separate measurement with a common source and suitable reference. [ArmSoM P2 Pro voice projects](/articles/p2pro-voice-audio-applications/)
