---
title: 'NanoPi R6S or ArmSoM Sige7 as a gateway: what does a third Ethernet port buy you?'
description: FriendlyELEC NanoPi R6S provides two 2.5GbE network ports and one Gigabit network port.
excerpt: FriendlyELEC NanoPi R6S provides two 2.5GbE network ports and one Gigabit network port. Sige7's dual 2.5GbE can afford another layout. When selecting a model, first assign roles according to WAN, business LAN, and maintenance network, and then determine whether the third physical port is valuable.
translation_key: friendlyelec-r6s-sige7-network-roles
slug: friendlyelec-r6s-sige7-network-roles
lang: en
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Sige7's dual 2.5GbE can afford another layout. When selecting a model, first assign roles according to WAN, business LAN, and maintenance network, and then determine whether the third physical port is valuable.

## Draw topology from maintenance scenario

If it is necessary to connect a maintenance notebook without affecting the business network, the independent management port can reduce on-site wiring changes. If there is a manageable switch in the cabinet, you can also consider dividing management and business into different VLANs, but the configuration on both ends of the switch and gateway needs to be consistent, and the local recovery method must be retained.

## Two devices run the same business respectively

Let the terminal upload logs and process local storage while forwarding business traffic, and record the actual negotiation rate, errors and delays of each port. Line speed nominals do not deduce actual throughput through firewalls, queues, or shared storage.

## The purchase order is written to the system boundary

List the arrangement of boards, switches, cables, management ports, and maintenance actions when the network is disconnected. If the most difficult problem at the remote site is access after personnel arrive, the value brought by the third physical port can be explained by reducing the operating steps.

## Comparison of two candidates by project resources

| Project | FriendlyELEC NanoPi R6S | ArmSoM Sige7 |
| --- | --- | --- |
| wired port | Two 2.5GbE plus one Gigabit | Two 2.5GbE |
| Independent management paths | A third physical port can be planned | Ability to evaluate switch VLAN or local console |
| Key points for acceptance | Three-port role and chassis labeling | Dual port load and management recovery |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R6S manual](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [User story: ArmSoMNAS, a modular portable NAS built on Sige7](https://blog.armsom.org/articles/armsomnas-sige7-portable-nas/)

## Related questions

- [NanoPi R6C or R6S for a compact NAS: choosing between storage and Ethernet ports](/articles/friendlyelec-r6c-r6s-storage-trade/)
- [Which NanoPi interface is LAN1? Mapping physical ports from link events](/articles/nanopi-lan-port-physical-map/)
