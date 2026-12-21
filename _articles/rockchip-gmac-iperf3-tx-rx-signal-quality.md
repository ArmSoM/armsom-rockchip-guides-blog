---
title: Which Ethernet port is sending? Testing Rockchip GMAC with iperf3
description: On a dual-port Sige5 or Sige7, confirm the actual path before comparing rates. Keep the board as the iperf3 client and change only the reverse flag between two runs.
excerpt: On a dual-port Sige5 or Sige7, confirm the actual path before comparing rates. Keep the board as the iperf3 client and change only the reverse flag between two runs.
translation_key: rockchip-gmac-iperf3-tx-rx-signal-quality
slug: rockchip-gmac-iperf3-tx-rx-signal-quality
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
- Sige7
tags:
- GMAC
- iperf3
- RGMII
image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image_alt: Arrows indicate payload direction. Signal quality needs separate measurements.
---

## Trace the cable to the controller

Connect one test port at a time. Keep peer, cable and switch path fixed. Check the route, interface, negotiated speed and driver. Replace the example address and `eth0`. Use the schematic to distinguish a GMAC with external RGMII PHY from a separate network controller. Their probe points differ.

```bash
ip route get 192.0.2.10
ethtool -i eth0
ethtool eth0
ip -s link show dev eth0
```

## Identify the sender

Start the server on the PC. In normal mode the board sends the payload. With `-R` the board receives it. Record packet, error and drop counter deltas on both ends around each run. TCP acknowledgements still travel the other way, so both byte counters move.

**PC**

```bash
iperf3 -s
```

**ArmSoM**

```bash
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30 -R
ip -s link show dev eth0
```

![Arrows indicate payload direction. Signal quality needs separate measurements.](/assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp)

*Arrows indicate payload direction. Signal quality needs separate measurements.*

## Plan the next measurement

If board transmit alone is slow, substitute a known good cable and check sender CPU, peer receive counters and queues. On a confirmed RGMII link, TXC/TXD run towards the PHY and RXC/RXD back. Reproduce the problem before scheduling PHY-specific electrical tests.

If both runs use eth1 but you log `eth0`, a flat throughput trace and zero drops on `eth0` tell you little about the test port. Check dev in the route output for the interface and src for the local address.

**Does good throughput prove signal quality?**

It describes performance under that load. Electrical qualification needs the appropriate speed, PHY test mode, fixture and instrument records.

## References and further reading

- Rockchip Developer Guide GMAC Ethernet SQ Test V1.0.0 · RK-KF-YF-130 · pp. 4–5, 9–12
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardware documentation](https://docs.armsom.org/armsom-sige5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [Rockchip Linux GMAC: Complete PHY, MAC Address, PTP and TX/RX Debugging Guide](/articles/063-rockchip-linux-gmac/)
- [ESnet · iperf3](https://software.es.net/iperf/invoking.html)
