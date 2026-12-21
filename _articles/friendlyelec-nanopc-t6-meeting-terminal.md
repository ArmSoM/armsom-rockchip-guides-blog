---
title: 'NanoPC-T6 or ArmSoM Sige7 for conferencing: verifying audio and video paths'
description: Conference terminals often need to collect computer images, output them to the monitor, and align the microphone sound with the images.
excerpt: Conference terminals often need to collect computer images, output them to the monitor, and align the microphone sound with the images. When evaluating NanoPC-T6 and Sige7, divide input, display, audio and network into four paths, and then check the connectors and system support according to the respective board manuals.
translation_key: friendlyelec-nanopc-t6-meeting-terminal
slug: friendlyelec-nanopc-t6-meeting-terminal
lang: en
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

When evaluating NanoPC-T6 and Sige7, divide input, display, audio and network into four paths, and then check the connectors and system support according to the respective board manuals.

## First draw a wiring diagram with clear directions

Display output and video input may be similar in appearance, and the TX, RX and driver used need to be marked. USB cameras are also marked with the capture resolution, USB bus location, and microphone source. If video comes from HDMI and audio comes from USB, two clock domains will be formed.

## Check synchronization with clap or slate

Hit the sound-producing object in the screen and compare the waveform peak value and the screen contact moment. Record opening deviations first and repeat at the end of longer sessions. Fixed skew can be handled by buffering, increasing skew is more like clock drift.

## Set standards for final configuration

Write the time from accessing the computer to the first screen, audio and video deviation, unplugging and reconnecting and network recovery into the same acceptance form. Only when both boards run the same set of conference actions can a more appropriate solution be selected based on the connector layout and software stack.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPC-T6 Manual](https://wiki.friendlyelec.com/wiki/index.php/NanoPC-T6)
- [Rockchip HDMI IN with CameraHAL3: RK628D Bridging, Configuration and Debugging](https://blog.armsom.org/articles/069-rockchip-hdmi-in-camerahal3/)

## Related questions

- [Connecting a video source to the Orange Pi 5 Plus HDMI input](/articles/orange-pi-5-plus-hdmi-rx-capture/)
- [Checking microphone channel order after moving from Raspberry Pi to ArmSoM](/articles/pi-usb-audio-alsa-channel-map/)
