---
title: "RK3568 RGMII negotiates gigabit but drops packets: which CRC counter matters?"
description: "Compare error-counter changes on both link partners before adjusting MAC or PHY timing on an RK3568 board."
excerpt: "Compare error-counter changes on both link partners before adjusting MAC or PHY timing on an RK3568 board."
translation_key: "rgmii-gigabit-crc-counters"
slug: "rgmii-gigabit-crc-counters"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: []
tags: ["RK3568", "RGMII", "Ethernet", "PHY"]
image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image_alt: "TXC/TXD timing waveform from the Rockchip RGMII guide"
---

An RK3568 Ethernet port can report 1000 Mb/s full duplex while large transfers keep stalling. Negotiation tells you the PHY and its link partner agreed on a mode. To investigate integrity under load, capture how many errors each receiver adds during the same transfer.

## Measure deltas across one test interval

Use a fixed peer on your test network. Find the actual interface with `ip -br link` and replace `eth0` below. Save the output before and after sending a known file or running your existing throughput test. Record traffic direction, elapsed time, negotiated speed and peer-port counters.

```bash
ethtool eth0
ip -s link show dev eth0
ethtool -S eth0 | grep -Ei 'crc|fcs|align|drop|miss|fifo'
```

Statistic names and availability depend on the driver. A missing `rx_crc_errors` entry means the field was not exposed under that name. Save the complete output and check the driver definition. A reboot or driver reset may also reset counters, invalidating a subtraction. [Linux network statistics](https://docs.kernel.org/networking/statistics.html)

## Use direction to choose the next experiment

| What increases? | Next experiment |
| --- | --- |
| Board RX CRC errors | Substitute a known-good short cable and peer port, preserving the direction of transfer. |
| Peer RX FCS errors while the board transmits | Save the peer-port evidence and compare a second board on that same port. |
| Software drops or queue overruns with stable CRC counts | Investigate CPU, queues, buffer sizes and load. |
| Errors only at gigabit or after warm-up | Repeat with fixed supply and cable, then examine timing and signal integrity. |

## Decide who supplies the RGMII delay

![TXC/TXD timing waveform from the Rockchip RGMII guide](/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp)

Map the MAC, PHY and PCB clock paths in each direction. Check PHY straps and registers, the Linux `phy-mode` and any Rockchip MAC delay settings. Modes such as `rgmii-id`, `rgmii-rxid` and `rgmii-txid` describe different PHY-side delay responsibilities. Check what the installed driver implements. Save the original configuration and use the board-specific delay-window procedure before retesting the same traffic and temperature conditions. [Linux PHY documentation](https://docs.kernel.org/networking/phy.html) · [Rockchip RGMII delay-window example](/articles/066-rockchip-rgmii-delayline/)
