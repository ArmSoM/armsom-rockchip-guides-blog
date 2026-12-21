---
title: 'Orange Pi 5B Wi-Fi drops inside a metal case: testing antenna placement'
description: The metal casing will change the environment around the antenna.
excerpt: The metal casing will change the environment around the antenna. The signal is very good when placed at the workstation, and it cannot replace the acceptance of the whole machine. When designing a chassis for Orange Pi 5B or ArmSoM with wireless expansion, first confirm the antenna connection method of the specific wireless module, and then consider the antenna position as part of the overall design.
translation_key: orange-pi-5b-wifi-cabinet-antenna
slug: orange-pi-5b-wifi-cabinet-antenna
lang: en
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

The signal is very good when placed at the workstation, and it cannot replace the acceptance of the whole machine. When designing a chassis for Orange Pi 5B or ArmSoM with wireless expansion, first confirm the antenna connection method of the specific wireless module, and then consider the antenna position as part of the overall design.

## Do two sets of comparable tests

Fix the access point, frequency band, channel, distance and board attitude, and record the signal, retry and continuous transmission performance in the cover opening and closing states respectively. Avoid clients automatically switching to another access point during testing. Just looking at the number of Wi-Fi icons can easily miss a lot of retransmissions.

## Use position changes to verify the conjecture

Compare the antenna installation positions allowed by manufacturers, performance away from high-speed cables, and external antenna solutions. Turn off power before working on RF connectors and maintain the specified number of antennas and impedance. Cables that get caught when the cover is closed can also cause intermittent failures.

## Make assembly reproducible

Write the antenna fixing position, cable direction and cover photos into the assembly manual. Continuously run real services at the weakest expected usage location, and record disconnection, reconnection time, and the amount of unuploaded data.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Orange Pi 5B official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Linux Wireless iw usage documentation](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## Related questions

- [Measuring Wi-Fi roaming interruptions on a mobile Radxa ZERO 3W logger](/articles/radxa-zero3w-wifi-roam-loss-window/)
- [Radxa ZERO 3E or 3W for a data logger: wired or wireless?](/articles/radxa-zero-3e-3w-field-network/)
