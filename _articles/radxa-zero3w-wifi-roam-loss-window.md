---
title: Measuring Wi-Fi roaming interruptions on a mobile Radxa ZERO 3W logger
description: Using the same network name for two access points does not ensure that the mobile device switches between the two rooms without any sense.
excerpt: Using the same network name for two access points does not ensure that the mobile device switches between the two rooms without any sense. For ZERO 3W or ArmSoM collectors equipped with wireless modules, the application layer is concerned about how long there is no available data and whether it will be uploaded again after recovery.
translation_key: radxa-zero3w-wifi-roam-loss-window
slug: radxa-zero3w-wifi-roam-loss-window
lang: en
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

For ZERO 3W or ArmSoM collectors equipped with wireless modules, the application layer is concerned about how long there is no available data and whether it will be uploaded again after recovery.

## First locate where the switching occurs

Move along a fixed route and record the access point identification, signal change, acquisition address and application reconnection time of the client connection. If the wireless link has been restored and the service is still waiting for a long time, continue to check application backoff, DNS and session recovery instead of increasing the access point power immediately.

## Design comparable samples

Using the same terminal posture, walking speed, access point configuration and data frequency, walk several times in each direction. Compare longest outages, typical outages, and data gaps. Merely looking at the ping success rate will average out the short-term concentrated packet loss and cannot represent an actual service interruption.

## Change the result to cache size

For example, if 10 records are collected per second, a 15-second interruption must be covered, and at least 150 records must be reserved, plus a retry and retry margin. This is a capacity example. The final configuration should be determined based on the longest current interruption and tolerance range measured on site.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Radxa ZERO 3 Series Hardware Interface](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux Wireless iw usage documentation](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## Related questions

- [Orange Pi 5B Wi-Fi drops inside a metal case: testing antenna placement](/articles/orange-pi-5b-wifi-cabinet-antenna/)
- [Radxa ZERO 3E or 3W for a data logger: wired or wireless?](/articles/radxa-zero-3e-3w-field-network/)
