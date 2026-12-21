---
title: 'A Raspberry Pi Chromium kiosk starts black on Sige5: where to look first'
description: The browser can be started by double-clicking on the desktop, but the screen is black when the startup task is added.
excerpt: The browser can be started by double-clicking on the desktop, but the screen is black when the startup task is added. The common reason is that there is no available graphics session when the program starts. When transplanting the Raspberry Pi information screen, first identify whether the target image uses Wayland or X11, and then determine who is responsible for logging in, opening the browser, and restoring the page.
translation_key: pi-kiosk-wayland-startup
slug: pi-kiosk-wayland-startup
lang: en
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

The common reason is that there is no available graphics session when the program starts. When transplanting the Raspberry Pi information screen, first identify whether the target image uses Wayland or X11, and then determine who is responsible for logging in, opening the browser, and restoring the page.

## First display a local page

Prepare a page of local HTML with the site name and current time, launching the browser in the target desktop session. If it can be displayed, it proves that the browser and display path are available. If it fails after switching back to the remote page, you should check the DNS, certificate time or network preparation time.

## Avoid relying on fixed delays

If the boot script is set to "wait ten seconds", it may fail to replace the storage or disconnect the network. Start the browser after letting the session be ready, and prepare a local prompt if the page fails to load. The application runs as a dedicated ordinary user and saves a separate browser configuration directory that can be cleaned.

## Taking on-site failure as acceptance scenario

Disconnect the network when booting, then restore the network, and observe whether it automatically returns to the dashboard. Disconnect and reconnect the monitor again to check the window position and full-screen status. Powering on, disconnecting from the network, and changing screens are passed separately to cover three common on-site situations in stores.

## View session information on local graphics terminal

~~~sh
printf '%s\n' "$XDG_SESSION_TYPE" "$WAYLAND_DISPLAY" "$DISPLAY"
~~~

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Raspberry Pi hardware and system configuration](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [DRM KMS Multi Display Bring Up on Rockchip RK3588 and RK3576](https://blog.armsom.org/articles/007-drm-kms-multi-display/)

## Related questions

- [Blurry text on Orange Pi signage after a TV swap: check EDID and display mode](/articles/orange-pi-signage-edid-fallback/)
- [Keeping two Radxa signage displays in the right roles after reboot](/articles/radxa-dual-display-connector-identity/)
