---
title: 'Radxa ZERO 3E or 3W for a data logger: wired or wireless?'
description: Radxa ZERO 3E and ZERO 3W place the connection methods in different places.
excerpt: Radxa ZERO 3E and ZERO 3W place the connection methods in different places. When choosing a small board to be fixed in the cabinet, or preparing to make an ArmSoM industrial terminal, first draw the cables and maintenance channels that are allowed to be laid on site, and then consider how small the board is.
translation_key: radxa-zero-3e-3w-field-network
slug: radxa-zero-3e-3w-field-network
lang: en
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

When choosing a small board to be fixed in the cabinet, or preparing to make an ArmSoM industrial terminal, first draw the cables and maintenance channels that are allowed to be laid on site, and then consider how small the board is.

## Reverse the network from on-site faults

Metal barriers in the cabinet, replacement of access points and a single external network outlet will affect wireless deployment. For wired deployments, switch location, ports, and cable lengths need to be considered. If the installation location is fixed for a long time, the wiring cost can be assessed at once. If the equipment is frequently moved, reconnection and supplementary transmission are the main costs.

## Design a network disconnection

Let the device collect according to the real frequency, disconnect the uplink connection and restore it ten minutes later, check the first packet recovery time, cache growth and historical data sequence. Separately record whether local collection is interrupted and whether there are missing segments in the cloud. Just doing ping will not detect duplicate records and application reconnection.

## Clarify product boundaries

If the requirements also include in-cabinet fieldbus, the electrical interface, isolation and terminal blocks should be evaluated separately. Writing the network, collection interface and maintenance method into three columns can explain why the same small terminal uses different board types.

## Board documentation and references

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · hardware and interface manual](https://docs.armsom.org/armsom-forge1) · [Forge1 · product page](https://www.armsom.org/product-page/forge1)
- [Radxa ZERO 3 Series Hardware Interface](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux Wireless iw usage documentation](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## Related questions

- [Measuring Wi-Fi roaming interruptions on a mobile Radxa ZERO 3W logger](/articles/radxa-zero3w-wifi-roam-loss-window/)
- [NanoPi gateway or ArmSoM SBC? Choosing hardware for a field data logger](/articles/nanopi-router-or-sbc-acceptance/)
