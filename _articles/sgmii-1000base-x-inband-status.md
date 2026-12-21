---
title: Why can ping work with mismatched SGMII and 1000BASE-X settings?
description: Check the MAC-to-PHY serial segment and its in-band status before treating traffic as proof of correct configuration.
excerpt: Check the MAC-to-PHY serial segment and its in-band status before treating traffic as proof of correct configuration.
translation_key: sgmii-1000base-x-inband-status
slug: sgmii-1000base-x-inband-status
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SGMII
- 1000BASE-X
- PCS
image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image_alt: The serial rate can agree while the PCS endpoints interpret the control word differently
---

## Draw the segment under test

An Ethernet path may contain a SoC MAC, a PCS, an external PHY and a cable. Mark the serial segment on the schematic. Both gigabit modes can run at 1.25 GBd with 8b/10b coding. The copper port reporting 1 Gb/s does not by itself identify the host-side mode.

## Compare the control words

SGMII uses an in-band word to convey PHY link, speed and duplex status to the MAC. In 1000BASE-X the negotiation fields carry different meanings, including duplex and pause capabilities. With different interpretations, some packets may pass while link reporting or flow control remains inconsistent.

```bash
ip -br link
ethtool eth0
ip -s link show dev eth0
```

![The serial rate can agree while the PCS endpoints interpret the control word differently](/assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp)

## Collect evidence from both ends

Record part numbers, interface modes, in-band configuration and partner negotiation. Under supported test conditions compare MAC and PHY status and counters across a link transition. An ethtool report from one port only describes that observation point. Keep the internal PCS configuration as a separate check.

If the driver supports `ethtool -S eth0`, save counters before and after a known link transition and compare the increments. Names are driver-specific. Identify whether a counter belongs to the MAC, PCS or PHY before attributing an error.

## Sources and related reading

- [Linux · PHY Abstraction Layer](https://docs.kernel.org/networking/phy.html)
- [Linux · phylink](https://docs.kernel.org/networking/sfp-phylink.html)
- [Rockchip GMAC Mode Configuration: RGMII, RMII, SGMII and QSGMII](/articles/065-rockchip-gmac-mode-configuration/)
