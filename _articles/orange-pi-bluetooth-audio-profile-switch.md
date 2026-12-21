---
title: Why Orange Pi Bluetooth audio changes when the microphone turns on
description: When a pair of Bluetooth headsets are used for music playback and two-way voice, the system may select different audio profiles.
excerpt: When a pair of Bluetooth headsets are used for music playback and two-way voice, the system may select different audio profiles. To see a change in sound quality, first check the mode selected before and after enabling the microphone, and then investigate the encoding and audio services on the Orange Pi or ArmSoM side. Simply increasing the sampling rate does not necessarily change the wireless link.
translation_key: orange-pi-bluetooth-audio-profile-switch
slug: orange-pi-bluetooth-audio-profile-switch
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

To see a change in sound quality, first check the mode selected before and after enabling the microphone, and then investigate the encoding and audio services on the Orange Pi or ArmSoM side. Simply increasing the sampling rate does not necessarily change the wireless link.

## Let changes occur at a controllable moment

First play only local music, note the output device and selected profile, and then start the program that requires a microphone. Observe whether it switches from high-quality one-way playback to call mode. If the sound quality change is synchronized with the switch, continue to check the configurations supported by the headset and the local audio stack.

## Exclude the other two paths

Use a wired or USB audio device to do the same recording and playback test to check whether the application reduces the sampling rate on its own. If only the wireless end makes intermittent pops of sound, then check the radio frequency interference, distance and playback buffering. Persistent band narrowing and intermittent stuttering should be recorded separately.

## Delivered according to purpose

The background music terminal can use a fixed playback path. Terminals that require two-way voice should check the voice clarity, echo and delay in the actual call mode. Please write down the supported headphone models and modes clearly to facilitate after-sales reproduction.

## Check the headset connection status on the system where PipeWire is installed

~~~sh
wpctl status
bluetoothctl show
~~~

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Orange Pi 5B official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [BlueZ official Bluetooth protocol stack](https://github.com/bluez/bluez)

## Related questions

- [Checking microphone channel order after moving from Raspberry Pi to ArmSoM](/articles/pi-usb-audio-alsa-channel-map/)
- [Orange Pi plays audio over HDMI but not headphones: tracing Linux audio routing](/articles/orange-pi-hdmi-analog-audio-routing/)
