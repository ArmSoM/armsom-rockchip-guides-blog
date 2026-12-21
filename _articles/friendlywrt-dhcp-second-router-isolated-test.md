---
title: Testing DHCP on a FriendlyELEC gateway without disrupting the office network
description: A preconfigured test gateway may actively issue addresses after booting.
excerpt: A preconfigured test gateway may actively issue addresses after booting. To verify FriendlyWrt/OpenWrt's DHCP for NanoPi or ArmSoM, first use an independent switch or a directly connected test laptop to build an isolated network segment so that the experiment does not affect the normal gateway and printing equipment in the office.
translation_key: friendlywrt-dhcp-second-router-isolated-test
slug: friendlywrt-dhcp-second-router-isolated-test
lang: en
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

To verify FriendlyWrt/OpenWrt's DHCP for NanoPi or ArmSoM, first use an independent switch or a directly connected test laptop to build an isolated network segment so that the experiment does not affect the normal gateway and printing equipment in the office.

## Observing leases from a client

Record the address, mask, default gateway, DNS and lease period obtained by the client, and check the corresponding lease on the gateway side. Being able to open the management page only indicates that it is locally reachable, but does not prove that the default exit or DNS configuration is correct. When testing DHCP, close other Internet connections on the client to avoid path confusion.

## Confirm uplink and downlink boundaries

Before connecting the uplink to the designated port, review the area to which the interface belongs and the DHCP service binding. If the dual network port device is plugged in backwards, the test end may not get the expected address, and the existing network may also see redundant broadcasts. Use the physical port diagram and a single test line to verify identity first.

## Do a spot check of the lease after switching

In the controlled online window, select an ordinary terminal to obtain the address again, and check the issuer and expected service. Keep the original configuration snapshot and rollback steps, and only know which side needs to be restored when the configuration is changed.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [OpenWrt DHCP and DNS configuration](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [FriendlyWrt construction and release of FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt Default DHCP Configuration](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## Related questions

- [Moving FriendlyWrt settings from NanoPi to a new gateway](/articles/friendlywrt-cross-device-config-migration/)
- [FriendlyWrt resolves a local NAS name to its public address: checking DNS](/articles/friendlywrt-local-dns-split-horizon/)
