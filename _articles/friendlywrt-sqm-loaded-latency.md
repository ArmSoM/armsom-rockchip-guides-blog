---
title: Why enabling SQM on FriendlyWrt can improve calls while reducing peak throughput
description: When the upload queue is full, sustained high throughput may also cause voice packets to wait too long.
excerpt: When the upload queue is full, sustained high throughput may also cause voice packets to wait too long. One of the goals of SQM is to control queuing delays under load. To evaluate whether it is worth enabling the NanoPi gateway, you need to measure both no-load and full-load delays, and whether the entire CPU can still handle shaping work.
translation_key: friendlywrt-sqm-loaded-latency
slug: friendlywrt-sqm-loaded-latency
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

One of the goals of SQM is to control queuing delays under load. To evaluate whether it is worth enabling the NanoPi gateway, you need to measure both no-load and full-load delays, and whether the entire CPU can still handle shaping work.

## Fixed measurement path

Select a controllable test endpoint, record the round-trip delay when there is no background transmission, and then create upload and download loads respectively. Repeat with the same endpoints and rates to compare latency distribution, jitter and voice experience. It is difficult to rule out remote congestion by only looking at the external speed test ranking once.

## Set a starting point from the measured rate

Set the shaping rate according to the SQM document and line type used, pay attention to the protocol overhead, and adjust gradually. If the upload bottleneck is located on the operator side, the shaping location and rate will affect whether the queue can be moved to a locally controllable location. New bottlenecks can also form when the CPU becomes saturated.

## Determine the configuration with user needs

Video conferencing projects may be willing to sacrifice a small amount of peak bandwidth for low latency. Nightly backups place more emphasis on completion time. The baseline data and specific queue settings of the two states are retained, and the NanoPi or ArmSoM hardware can be replaced later to still be retested fairly.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [OpenWrt intelligent queue management](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm)
- [FriendlyELEC NanoPi R6S manual](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [SQM Scripts official project](https://github.com/tohojo/sqm-scripts)

## Related questions

- [NanoPi dual-WAN failover: what to test after the cable-pull test](/articles/nanopi-dual-wan-upstream-health/)
- [Does NanoPi R4S have enough memory for routing and monitoring?](/articles/friendlyelec-r4s-service-memory-sizing/)
