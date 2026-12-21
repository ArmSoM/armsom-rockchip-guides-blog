---
title: 'Porting a custom orangepi-build image: separate application changes from board support'
description: Many mass-produced images are modified item by item on the development board.
excerpt: Many mass-produced images are modified item by item on the development board. When preparing to move from Orange Pi to ArmSoM, first find where the modifications occurred. Users, services, business packages and default configurations can often be reused, while boot chains, device trees and kernel patches need to be processed separately according to the target board.
translation_key: orange-pi-build-board-file-diff
slug: orange-pi-build-board-file-diff
lang: en
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

When preparing to move from Orange Pi to ArmSoM, first find where the modifications occurred. Users, services, business packages and default configurations can often be reused, while boot chains, device trees and kernel patches need to be processed separately according to the target board.

## Combing outward from the board level configuration

First read the board-level configuration of this model in the original build warehouse, and record the bound kernel branch and device tree. Then list the software packages, service files, rules and business resources you added. By comparing the differences between the upstream original version and the customized version, you can find changes that were missed in the verbal handover.

## Reinstall with a clean system

Only business layer changes are deployed on the target board official image. If the service can be started but the peripheral cannot be opened, you should fall back to the device path, permissions, or kernel support. It is easier to see which modification is really a prerequisite for application than to transplant the complete system disk directly.

## Archive materials that can be reconstructed

Save the upstream submission number, software package version, image verification value and your own installation steps. Let another empty card generate a usable environment from these materials, and then classify the board-level changes that are really needed into their respective product branches.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Orange Pi official system build warehouse](https://github.com/orangepi-xunlong/orangepi-build)
- [Orange Pi 5 official board level configuration](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Related questions

- [Reproducing Radxa rsetup hardware settings on ArmSoM](/articles/radxa-rsetup-overlay-equivalent/)
- [Tracking Radxa and ArmSoM system images by source, checksum and board revision](/articles/radxa-download-image-provenance/)
