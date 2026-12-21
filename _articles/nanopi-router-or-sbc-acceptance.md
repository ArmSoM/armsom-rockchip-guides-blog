---
title: NanoPi gateway or ArmSoM SBC? Choosing hardware for a field data logger
description: The factory needs a "small computer with a network", which may be to forward two network segments, or to connect field instruments, cache data and upload it.
excerpt: The factory needs a "small computer with a network", which may be to forward two network segments, or to connect field instruments, cache data and upload it. The former focuses on link count and forwarding, while the latter also checks physical buses, wiring, safe shutdown and recovery. Start by writing the delivery tasks into demonstrable actions.
translation_key: nanopi-router-or-sbc-acceptance
slug: nanopi-router-or-sbc-acceptance
lang: en
date: '2026-12-03'
author: ArmSoM
category: industrial
products:
- Forge1
tags:
- FriendlyELEC
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

The former focuses on link count and forwarding, while the latter also checks physical buses, wiring, safe shutdown and recovery. Start by writing the delivery tasks into demonstrable actions.

## Use a real data to run through the selection

Assume that the meter needs to be polled via RS-485. List the transceivers, terminations, wiring distances and software protocols, and then see if the candidate board directly provides the required interfaces, or requires an external adapter. NanoPi, which is good at network forwarding, and Forge1, which is for on-site control, can be compared with the same task list.

## Set pass conditions for three faults

When disconnecting the meter, retry and report the address at a limited rate. Continue local caching when the network is disconnected. When resuming, make up the transmission in order and avoid duplication. Set realistic acceptable time and data loss limits for the three scenarios, and test them one by one instead of just doing a normal data demonstration.

## Let the purchaser see the cost of the whole machine

List boards, power supplies, chassis, terminals, expansion modules, assembly and maintenance hours. If the project requires isolation or a specific environmental rating, identify which part and which evidence meets it. Finally, make a model selection based on the passed tasks and cost, and the model name will have a specific meaning.

## Implementing a procurement problem as evidence

| Procurement issues | Acceptance materials |
| --- | --- |
| Is the port enough? | Complete wiring diagram for upstream, management and instrumentation |
| Will records be lost if you go offline? | Reconciliation of the duration of the disconnection and the sequence number after the supplementary transmission |
| Can it be repaired on site? | Standby machine recovery duration and list |
| Whether it is suitable for cabinet installation | Wiring, electrical requirements and thermal test records |

## Board documentation and references

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · hardware and interface manual](https://docs.armsom.org/armsom-forge1) · [Forge1 · product page](https://www.armsom.org/product-page/forge1)
- [FriendlyELEC NanoPi R6S manual](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [ArmSoM Forge1 vs Raspberry Pi and Jetson Nano: Choose Industrial Interfaces First](https://blog.armsom.org/articles/020-forge1-industrial-boundary/)

## Related questions

- [NanoPi R6S or ArmSoM Sige7 as a gateway: what does a third Ethernet port buy you?](/articles/friendlyelec-r6s-sige7-network-roles/)
- [Keeping an Orange Pi serial dashboard from duplicating samples after a network outage](/articles/orange-pi-serial-dashboard-offline-cache/)
