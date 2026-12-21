---
title: 'Wrong date after an offline Radxa cold start: separating RTC and NTP faults'
description: The time is correct after a few seconds after the device is connected to the Internet, but it returns to the old date after a cold start without network.
excerpt: The time is correct after a few seconds after the device is connected to the Internet, but it returns to the old date after a cold start without network. The problem may be in the power-off timing or the time reading on startup. When looking at ROCK series or ArmSoM industrial targets, hardware clocking, system clocking, and network timing should be evaluated separately.
translation_key: radxa-rtc-offline-cold-start
slug: radxa-rtc-offline-cold-start
lang: en
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

The problem may be in the power-off timing or the time reading on startup. When looking at ROCK series or ArmSoM industrial targets, hardware clocking, system clocking, and network timing should be evaluated separately.

## Make four observations

Record system time and available RTC when connected to the Internet. Perform a graceful shutdown and disconnect external power. Hold for a known period of time. Turn off the Internet and power on again and read the time before connecting to the Internet. If the hardware clock is running but the system time is wrong, the key is to synchronize it at boot. The hardware clock has also stopped. Check the power supply design again.

## Check time zone and battery design

A fixed eight-hour difference and a complete time rollback are two phenomena. Check the system time zone, whether the RTC uses UTC or local time, and the battery type, voltage, and polarity allowed by the on-board battery interface. For interfaces that may have charging circuits, accessories specified by the manufacturer must be used.

## Set indicators with business consequences

The temperature recorder cares about data sorting after disconnection, and the TLS client also cares about the certificate verification clock. The acceptance condition can be written as "After a power outage for several hours, the error of the first record before networking is less than the project limit", and indicate the source of the limit.

## Reading status on a device using systemd and providing RTC

~~~sh
timedatectl status
ls /sys/class/rtc/
cat /sys/class/rtc/rtc0/name
~~~

## Board documentation and references

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · hardware and interface manual](https://docs.armsom.org/armsom-forge1) · [Forge1 · product page](https://www.armsom.org/product-page/forge1)
- [Radxa ROCK 5B series hardware interface](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [systemd Time setting and synchronization tool](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html)

## Related questions

- [Finding a headless ArmSoM board on first boot after a Raspberry Pi migration](/articles/pi-headless-first-boot-address/)
- [Sizing UPS runtime for a clean shutdown of a NanoPi server](/articles/nanopi-ups-safe-shutdown-budget/)
