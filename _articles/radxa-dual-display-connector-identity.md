---
title: Keeping two Radxa signage displays in the right roles after reboot
description: Even if the customer screen and operation screen of the ticketing terminal are of the same model, the business roles cannot be exchanged.
excerpt: Even if the customer screen and operation screen of the ticketing terminal are of the same model, the business roles cannot be exchanged. When building a dual-screen signage with ROCK 5B or Sige7, you should first decide whether the role is determined by the physical port or follows a certain monitor, and then let the application use the same rule.
translation_key: radxa-dual-display-connector-identity
slug: radxa-dual-display-connector-identity
lang: en
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

When building a dual-screen signage with ROCK 5B or Sige7, you should first decide whether the role is determined by the physical port or follows a certain monitor, and then let the application use the same rule.

## First collect information that can be used for identification

Read the connector name, connection status and available EDID disclosed by the system, and record the physical wiring. Screens of the same model may not have distinguishable serial numbers, and the displayed server number may also change with hot plugging. Test out the assumptions that "are true every time you turn on the computer" one by one.

## Test three kinds of sequences respectively

Turn on dual screens at the same time, open screen A first, open screen B first, and check the login interface, application window and touch device binding. If necessary, display prominent character names on the test screen. If the windows are correct but the touch controls are swapped, the input mapping needs to be handled separately.

## Leave a confirmation action on the scene

The power-on self-test displays "customer screen" and "operation screen", which are checked by the installer according to their physical location. If a screen is missing, the application waits, degrades or alerts according to pre-defined policies to avoid displaying the internal operation interface to customers.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Radxa ROCK 5B series hardware interface](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [DRM KMS Multi Display Bring Up on Rockchip RK3588 and RK3576](https://blog.armsom.org/articles/007-drm-kms-multi-display/)

## Related questions

- [Blurry text on Orange Pi signage after a TV swap: check EDID and display mode](/articles/orange-pi-signage-edid-fallback/)
- [A Raspberry Pi Chromium kiosk starts black on Sige5: where to look first](/articles/pi-kiosk-wayland-startup/)
