---
title: Moving FriendlyWrt settings from NanoPi to a new gateway
description: Restoring an old FriendlyWrt backup to a different gateway is easy to bring along with the old port names and board parameters.
excerpt: Restoring an old FriendlyWrt backup to a different gateway is easy to bring along with the old port names and board parameters. Before migration, keep the available recovery points of the original device, then divide the configuration into business policies, interface bindings, and device identities, and transfer them to the new system one by one.
translation_key: friendlywrt-cross-device-config-migration
slug: friendlywrt-cross-device-config-migration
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

Before migration, keep the available recovery points of the original device, then divide the configuration into business policies, interface bindings, and device identities, and transfer them to the new system one by one.

## Translate policies into network relationships

For example, "the guest network can access the Internet but cannot access the office network" is an intention that can be migrated. Which physical port a certain eth number belongs to needs to be confirmed on the new board. First draw the network area and flow direction, and then map the address pool, DNS and firewall areas to the new interface.

## Exercise in isolated network

Connect the backup computer to the new device separately, first configure it for local management, and then verify that a LAN client gets the address and accesses the required services. When original configuration involves VPN private keys or administrative credentials, restore from controlled backups and restrict access without mixing them into public handover files.

## Reserve switch points that can be withdrawn

Before the official switchover, mark the original gateway cable and record the network segment, address lease and service entrance. Test allowed and blocked access from each business area after migration and verify that administrators still have on-site recovery access.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [FriendlyWrt construction and release of FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt backup and recovery](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [OpenWrt sysupgrade and backup implementation](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## Related questions

- [Testing DHCP on a FriendlyELEC gateway without disrupting the office network](/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [Restoring a FriendlyWrt gateway onto a cold spare: what the backup must contain](/articles/nanopi-friendlywrt-restore-cold-spare/)
