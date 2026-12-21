---
title: 'Powering Radxa ROCK 5B over Ethernet: matching the switch, PoE module and load'
description: Having an Ethernet interface does not mean that just plugging in a network cable can power the entire board.
excerpt: Having an Ethernet interface does not mean that just plugging in a network cable can power the entire board. When selecting officially supported PoE accessories, you need to check the board number, powered module, switch power supply capability, and accessory installation location. When switching to an ArmSoM solution, you must also independently verify whether an external splitter or other powered design is required.
translation_key: radxa-rock5b-poe-supply-chain
slug: radxa-rock5b-poe-supply-chain
lang: en
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

When selecting officially supported PoE accessories, you need to check the board number, powered module, switch power supply capability, and accessory installation location. When switching to an ArmSoM solution, you must also independently verify whether an external splitter or other powered design is required.

## First confirm where the electricity comes from

Mark the power supply end, network cable, power receiving end and on-board power input in the connection diagram. Check the standards, voltage outputs, power budgets and connector definitions used at both ends. The switch power supply cannot be directly connected to ordinary pin headers without confirmation from the board documentation.

## Selection based on peak value rather than desktop no-load

Superimpose SSD boot, USB peripherals, fans and processor load into the test conditions, and verify with the final network cable and final switch. When multiple terminals are started at the same time, the total power supply budget of the entire switch must be checked. Having margin for a single port does not mean that there is margin for full configuration.

## Confirm maintenance methods

Test whether the device starts on its own after the switch is restarted and the port is restored, and whether it can read the local cache and reconnect to the network. Record power supply part numbers and verified switch configurations to enable on-site personnel to independently replace parts.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Radxa ROCK 5B series hardware interface](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Radxa ROCK 5B power supply instructions](https://docs.radxa.com/en/rock5/rock5b/getting-started/power-supply)

## Related questions

- [Why a high-wattage USB-C charger can still underpower an Orange Pi](/articles/orange-pi-type-c-power-budget/)
- [Sizing UPS runtime for a clean shutdown of a NanoPi server](/articles/nanopi-ups-safe-shutdown-budget/)
