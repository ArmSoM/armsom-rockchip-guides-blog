---
title: 'NanoPi PPPoE uploads stall while browsing works: testing the MTU hypothesis'
description: A few sites or large file uploads fail, sometimes related to path MTU, fragmentation, or failure to return necessary control messages, but the cause cannot be determined based on symptoms alone.
excerpt: A few sites or large file uploads fail, sometimes related to path MTU, fragmentation, or failure to return necessary control messages, but the cause cannot be determined based on symptoms alone. First, compare the results of small requests, large requests and the same file uploaded from another network on the link you manage.
translation_key: friendlywrt-pppoe-mtu-large-upload
slug: friendlywrt-pppoe-mtu-large-upload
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

First, compare the results of small requests, large requests and the same file uploaded from another network on the link you manage.

## Calculate where the common 1492 comes from

In a common 1500-byte Ethernet payload, the PPPoE header and PPP protocol fields combined often occupy 8 bytes, leaving a common MTU of 1492 for IP. Whether a larger load can be used depends on whether the entire link can support it. Don't assume a single number is a suitable fix for any line.

## From configuration to business

Check the actual MTU, WAN connection mode and operator requirements of the PPP interface. Use path MTU diagnostics appropriate for the current protocol on your own test endpoints to record performance on data of varying sizes. When the target does not respond to ICMP, a single probe failure does not directly prove that there is a problem with the MTU.

## Two-way retest after modification

Save the original value and only modify one item at a time. Test upload, download, IPv4 and actually enabled IPv6 separately, and then review other sites and services. If the failure is only related to one service, other explanations such as application timeout, proxy or server limitations should be reserved.

## The length of two items that are easily confused

| object | Typical values | Premise |
| --- | --- | --- |
| Common Ethernet IP payload | 1500 bytes | Links along the way are configured according to this MTU |
| Common IP MTU of PPPoE | 1492 bytes | Bottom load upper limit 1500 and using typical packaging |

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [IETF PPPoE protocol description RFC 2516](https://datatracker.ietf.org/doc/html/rfc2516)
- [OpenWrt WAN protocol and interface options](https://openwrt.org/docs/guide-user/network/wan/wan_interface_protocols)
- [PPP protocol script of OpenWrt](https://github.com/openwrt/openwrt/blob/main/package/network/services/ppp/files/ppp.sh)

## Related questions

- [Why enabling SQM on FriendlyWrt can improve calls while reducing peak throughput](/articles/friendlywrt-sqm-loaded-latency/)
- [NanoPi dual-WAN failover: what to test after the cable-pull test](/articles/nanopi-dual-wan-upstream-health/)
