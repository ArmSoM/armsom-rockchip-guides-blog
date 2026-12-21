---
title: 'Blurry text on Orange Pi signage after a TV swap: check EDID and display mode'
description: The same set of web pages are sharp on a computer monitor, but blurry when connected to a TV.
excerpt: The same set of web pages are sharp on a computer monitor, but blurry when connected to a TV. This may be due to changes in output mode, TV zoom, or browser ratio. First compare the mode read by Orange Pi and the actual timing used by the screen, and then change the font size of the web page. This test can be used when deploying to the ArmSoM dashboard.
translation_key: orange-pi-signage-edid-fallback
slug: orange-pi-signage-edid-fallback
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

This may be due to changes in output mode, TV zoom, or browser ratio. First compare the mode read by Orange Pi and the actual timing used by the screen, and then change the font size of the web page. This test can be used when deploying to the ArmSoM dashboard.

## Save a reference screen

Prepare thin line grid, single pixel border and real font size text, and display them on two screens respectively. View DRM connector status, selectable modes, and current desktop output mode. Just because the connector is listed as 1080p does not mean the desktop is currently outputting 1080p.

## Find out who did the scaling

If one of the four borders of the screen is cut off, check the overscan or picture mode of the TV. When the border is intact but the text is blurry, compare the desktop zoom, browser zoom, and panel native resolution. When passing through the intermediate adapter, do another direct connection comparison.

## Incorporate power outage sequence into acceptance

Open the screen first and then open the board, first open the board and then open the screen once each, and record the renegotiated mode. When the mall is restored from a unified power outage, the two devices will not be ready at the same time. Testing this sequence is closer to the scene than repeatedly refreshing the web page.

## View DRM interface and mode list

~~~sh
ls /sys/class/drm/
cat /sys/class/drm/card*-*/status
~~~

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Orange Pi 5 Plus official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [DRM KMS Multi Display Bring Up on Rockchip RK3588 and RK3576](https://blog.armsom.org/articles/007-drm-kms-multi-display/)

## Related questions

- [A Raspberry Pi Chromium kiosk starts black on Sige5: where to look first](/articles/pi-kiosk-wayland-startup/)
- [Keeping two Radxa signage displays in the right roles after reboot](/articles/radxa-dual-display-connector-identity/)
