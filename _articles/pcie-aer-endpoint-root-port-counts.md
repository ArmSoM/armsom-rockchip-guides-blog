---
title: Can you add PCIe AER counts from a Rockchip root port and its endpoint?
description: Take two snapshots at each location and identify the scope of each counter before interpreting a link problem.
excerpt: Take two snapshots at each location and identify the scope of each counter before interpreting a link problem.
translation_key: pcie-aer-endpoint-root-port-counts
slug: pcie-aer-endpoint-root-port-counts
lang: en
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- PCIe
- AER
- Linux
image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image_alt: Both locations increase by three; a single report can contribute at both points.
---

## Draw the link

Use lspci -t to identify the endpoint under test and its upstream root port. Record both PCI addresses and any other devices below the port. Where Linux exposes AER statistics, device-level aer_dev_correctable and root-port aer_rootport_total_err_cor observe different things.

## Read a pair of deltas

Suppose the endpoint's correctable Receiver Error count rises from 2 to 5. The root port's received correctable-error messages rise from 8 to 11. Each delta is three. A downstream report can also reach the upstream counter. Adding the deltas does not establish six distinct faults, and neither count is a packet-loss ratio.

![Both locations increase by three; a single report can contribute at both points.](/assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp)

*Both locations increase by three; a single report can contribute at both points.*

```bash
lspci -t
ep=/sys/bus/pci/devices/0000:01:00.0
rp=/sys/bus/pci/devices/0000:00:01.0
cat "$ep/aer_dev_correctable"
cat "$rp/aer_rootport_total_err_cor"
```

## Narrow the investigation

Sample equal idle and active windows within one boot. Save counter names, addresses, link speed and width, and contemporaneous kernel messages. If only the root-port count grows, inspect the entire downstream hierarchy and the reporting source. An absent statistics file is an unknown reading.

Preserve the individual error names. The endpoint's Receiver Error delta and the root port's total for all correctable messages cover different event sets. Their difference is not a count of missing reports.

**How do you investigate two endpoints behind one root port?**

Capture an idle baseline for both. Run the workload on A alone, then on B alone. At each boundary, snapshot the root port and both endpoints. If the increment repeats only in A’s windows, inspect that branch and its logs next.

## Sources and related reading

- [Linux · PCIe AER](https://docs.kernel.org/PCI/pcieaer-howto.html)
- [Linux · AER counter ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-bus-pci-devices-aer_stats)
- [Rockchip PCIe Performance: DMA, BAR, Interrupts, NVMe Tests and Bus Tuning](/articles/111-rockchip-pcie-performance/)
