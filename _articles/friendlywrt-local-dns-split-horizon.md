---
title: 'FriendlyWrt resolves a local NAS name to its public address: checking DNS'
description: When the office accesses the NAS, it is hoped that internal clients will obtain the intranet address, while foreign clients will still use the public entrance.
excerpt: When the office accesses the NAS, it is hoped that internal clients will obtain the intranet address, while foreign clients will still use the public entrance. When troubleshooting a NanoPi or ArmSoM gateway, first confirm who the client is sending the query to, and then verify the records given by that resolver. Browser caching or encrypted DNS may alter the actual path.
translation_key: friendlywrt-local-dns-split-horizon
slug: friendlywrt-local-dns-split-horizon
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

When troubleshooting a NanoPi or ArmSoM gateway, first confirm who the client is sending the query to, and then verify the records given by that resolver. Browser caching or encrypted DNS may alter the actual path.

## Ask two parsers respectively

Using the same complete domain name, the test client explicitly queries the internal network DNS and the expected external resolver, recording A, AAAA and TTL. If A has pointed to the internal network but the browser still goes external, check AAAA, browser DNS settings and cache. Routing paths are discussed only after the address has been selected.

## Check certificate and service name

Even if the service runs on an intranet address, the client still verifies TLS based on the domain name being accessed. Preserve unified hostnames and configure appropriate certificates to avoid masking deployment issues by turning off verification. If using a private domain, record the internal trust configuration and publishing scope.

## Leave one test each for remote and on-site

Access the same service from the internal network and external controlled connections respectively, and record the parsing results, connection destination address and service response. If the DNS is correct but the connection fails, check the firewall, listening address and storage service status.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [OpenWrt DHCP and DNS configuration](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [Samba Configuration Manual](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [OpenWrt Default DHCP Configuration](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## Related questions

- [Testing DHCP on a FriendlyELEC gateway without disrupting the office network](/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [A multiport NanoPi receives a management request but replies on the wrong interface](/articles/nanopi-policy-route-management-return/)
