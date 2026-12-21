---
title: 'Radxa ROCK 5B won’t boot from SD: telling Maskrom and Loader apart'
description: Recovery mode is used for host and boot chain communication.
excerpt: Recovery mode is used for host and boot chain communication. Maskrom and Loader are in different stages, and the status in the host tool is more judgmental than "the board light is on". When dealing with your own ROCK 5B, record the current situation and the data you want to retain before choosing the official recovery process.
translation_key: radxa-maskrom-loader-enumeration
slug: radxa-maskrom-loader-enumeration
lang: en
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Maskrom and Loader are in different stages, and the status in the host tool is more judgmental than "the board light is on". When dealing with your own ROCK 5B, record the current situation and the data you want to retain before choosing the official recovery process.

## Do read-only recognition first

According to the board manual, confirm the data port, lines that can transmit data, power supply sequence and corresponding buttons. Observe the host device list and the status reported by official tools, and do not rush to write storage. If the host does not see the device at all, check the port, cable, connection sequence and host driver first.

## Use observation to distinguish the next step

The host has recognized the Loader, which generally means that there is a communicable loader. Entering Maskrom means being at an earlier stage, and you need to use loading components that match the target chip and board. Recovery media and business media to be retained should be clearly distinguished before operation.

## Leave a basis for judgment at the work station

Record the silk screen on the board, photos of the data port used, host tool version and identification status. Keep the same record sheet for other Rockchip devices, and use the official instructions of each board for entry methods and files to avoid solidifying debugging operations into a universal key sequence.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Radxa ROCK 5B Official Maskrom Recovery Instructions](https://docs.radxa.com/en/rock5/rock5b/low-level-dev/install-os/rkdevtool_maskrom)
- [Rockchip boot firmware and tools](https://github.com/rockchip-linux/rkbin)

## Related questions

- [Rockchip stuck at the boot logo: locating the failing stage from the serial log](/articles/rockchip-bootchain-stage-evidence/)
- [Garbled Radxa serial output: checking baud rate, voltage and console selection](/articles/radxa-debug-uart-garbled-text/)
