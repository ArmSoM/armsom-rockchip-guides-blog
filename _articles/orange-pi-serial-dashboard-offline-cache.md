---
title: Keeping an Orange Pi serial dashboard from duplicating samples after a network outage
description: When an Orange Pi collector is moved to ArmSoM Forge1, the serial port protocol is often easier to retain.
excerpt: When an Orange Pi collector is moved to ArmSoM Forge1, the serial port protocol is often easier to retain. The difficult thing is how to restore the historical curve after the network is disconnected. Determine the unique identifier of each sampling record first, and then design the local queue and server-side confirmation to avoid duplicate points or missing segments.
translation_key: orange-pi-serial-dashboard-offline-cache
slug: orange-pi-serial-dashboard-offline-cache
lang: en
date: '2026-12-03'
author: ArmSoM
category: industrial
products:
- Forge1
tags:
- Orange Pi
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

The difficult thing is how to restore the historical curve after the network is disconnected. Determine the unique identifier of each sampling record first, and then design the local queue and server-side confirmation to avoid duplicate points or missing segments.

## Make sample identity independent of wall time

Record the equipment number, sampling sequence number and collection time. If the time has not been calibrated when the device is first powered on, the timestamp may jump. Simply relying on "the same time means duplication" will lose valid data. It should also be clear how the serial number is continued across restarts, and can be distinguished by combining the session ID.

## Simulate the most repeatable moments

The server has written a batch of records, but deliberately does not send the confirmation back to the collector. The collector will retry the same batch after recovery. The server should identify duplicates based on unique identifiers, and the local queue should recycle the corresponding records only after receiving clear confirmation.

## Calculate the storage limit

The capacity is estimated based on the actual disk size, sampling frequency and longest disconnection time of each record, and index overhead is reserved. During acceptance, compare the number of records on the sending end and the server, and randomly check the first and last serial numbers before and after the network is disconnected, so that there is evidence of the continuity of the curve.

## Board documentation and references

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · hardware and interface manual](https://docs.armsom.org/armsom-forge1) · [Forge1 · product page](https://www.armsom.org/product-page/forge1)
- [Orange Pi official system build warehouse](https://github.com/orangepi-xunlong/orangepi-build)
- [SQLite transaction semantics](https://www.sqlite.org/lang_transaction.html)

## Related questions

- [Estimating daily eMMC log writes on a Rockchip terminal](/articles/rockchip-emmc-log-write-budget/)
- [Testing DHCP on a FriendlyELEC gateway without disrupting the office network](/articles/friendlywrt-dhcp-second-router-isolated-test/)
