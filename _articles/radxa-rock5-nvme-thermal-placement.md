---
title: 'Slow local database on Radxa ROCK 5: separating SSD and SoC throttling'
description: The database response slows down after the chassis heats up.
excerpt: The database response slows down after the chassis heats up. The heat source may be the SoC or the NVMe SSD close to the PCB. Storage testing of ROCK 5 or Sige7 should observe temperature and throughput changes of the disk controller and SoC respectively. Just replacing the CPU cooler won't necessarily solve the persistent writing problem.
translation_key: radxa-rock5-nvme-thermal-placement
slug: radxa-rock5-nvme-thermal-placement
lang: en
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

The heat source may be the SoC or the NVMe SSD close to the PCB. Storage testing of ROCK 5 or Sige7 should observe temperature and throughput changes of the disk controller and SoC respectively. Just replacing the CPU cooler won't necessarily solve the persistent writing problem.

## Counting on the same timeline

If the SSD and driver support it, use nvme smart-log to read the temperature and related health information, and record the SoC temperature, CPU frequency, storage wait and database submission time at the same time. Sensor types and thresholds vary with devices, and it is not appropriate to directly use the temperature values ​​of different devices to rank.

## Separating cache exhaustion and thermal effects

Compare short write, continuous write and retest after cooling on clean test data. Exhaustion of the disk's internal fast cache can also cause a step-wise drop in speed. Keep the same writing volume and remaining disk space, and compare after replacing the air duct. The evidence will be clearer than the first copy.

## Record the amount that the user really waited for

Taking the high quantile time consumption of transaction submission and the response during background cleanup as indicators, the disk model, firmware and installation location are also recorded. With both temperatures listed in the report, the maintenance team knows whether to replace the air ducts or reselect the storage configuration.

## Use two sets of time series to split bottlenecks

| Observation combination | Follow-up priority check |
| --- | --- |
| SoC frequency limited and stable disk temperature | CPU side load and overall machine heat dissipation |
| Disk writing continues to slow down and disk temperature rises | Disk heat dissipation and temperature control |
| The disk temperature is stable but the writing speed slows down after reaching a certain threshold. | Cache and disk remaining space |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Radxa ROCK 5B official FAQ](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Linux NVMe command line tools and documentation](https://github.com/linux-nvme/nvme-cli)

## Related questions

- [Rockchip builds slow down over time: temperature, memory or storage?](/articles/rockchip-build-slowdown-thermal-io/)
- [Orange Pi NAS copies large files quickly but opens photos slowly: what to test before switching to Sige7](/articles/orange-pi-smb-fast-big-slow-small/)
