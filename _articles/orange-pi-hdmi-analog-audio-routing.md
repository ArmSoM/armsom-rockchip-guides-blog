---
title: 'Orange Pi plays audio over HDMI but not headphones: tracing Linux audio routing'
description: HDMI audio is often a different sound card or port than the onboard analog output.
excerpt: HDMI audio is often a different sound card or port than the onboard analog output. Just because the player can produce sound does not mean that the sound is being sent to the headphone jack. When troubleshooting the on-site terminal of Orange Pi or ArmSoM, you should first confirm that the target board has a corresponding analog output, and then record the default playback path.
translation_key: orange-pi-hdmi-analog-audio-routing
slug: orange-pi-hdmi-analog-audio-routing
lang: en
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Just because the player can produce sound does not mean that the sound is being sent to the headphone jack. When troubleshooting the on-site terminal of Orange Pi or ArmSoM, you should first confirm that the target board has a corresponding analog output, and then record the default playback path.

## Locate the port actually used by the application

Use aplay -l to inventory hardware PCM. If the system uses PipeWire, then check the default device and application flow direction in wpctl status. Direct access to ALSA hardware and playback via the desktop audio service may produce different results, so be sure to determine which path is taken for testing.

## Test hardware and strategies separately

Specify the HDMI and analog outputs separately using a known test tone at a low volume and check the mix switch, jack detection and volume. If the specified port has sound but the default playback is silent, the default routing or application configuration should be adjusted. When both hardware paths fail, check back to the driver and image.

## Hot swap before delivery

Plug in HDMI when booting, unplug HDMI after running, plug in headphones and unplug again. Document the desired output priority, especially for unattended advertising screens, to avoid sudden silence on the speakers when on-site personnel plug in the monitor.

## View sound card and desktop audio routing

~~~sh
aplay -l
wpctl status
~~~

wpctl is suitable for systems using PipeWire and WirePlumber.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [ALSA Project Command Line Audio Tool](https://github.com/alsa-project/alsa-utils)
- [Orange Pi 5 official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Related questions

- [Why Orange Pi Bluetooth audio changes when the microphone turns on](/articles/orange-pi-bluetooth-audio-profile-switch/)
- [NanoPC-T6 or ArmSoM Sige7 for conferencing: verifying audio and video paths](/articles/friendlyelec-nanopc-t6-meeting-terminal/)
