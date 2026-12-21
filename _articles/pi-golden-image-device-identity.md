---
title: Cloning a Raspberry Pi project onto ArmSoM boards without duplicating device identities
description: When copying from one prototype to ten terminals, the most hidden error is that all ten terminals can be started, but they are displayed as the same terminal in the equipment list or remote maintenance system.
excerpt: When copying from one prototype to ten terminals, the most hidden error is that all ten terminals can be started, but they are displayed as the same terminal in the equipment list or remote maintenance system. When creating a delivery image for a Raspberry Pi or ArmSoM, start by distinguishing between configurations shared by the operating system and the unique identity of each device.
translation_key: pi-golden-image-device-identity
slug: pi-golden-image-device-identity
lang: en
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

When creating a delivery image for a Raspberry Pi or ArmSoM, start by distinguishing between configurations shared by the operating system and the unique identity of each device.

## List three independent identifiers

System machine-id, SSH host key, and business device number each have their own purposes. A functioning mockup may have generated them. Process the first boot semantics of machine-id according to the release image production process, and confirm that SSH keys and business credentials have independent generation or issuance steps.

## Use two physical inspection master disks

Write the same image, start it simultaneously on the isolated test network, and read the system identification, host public key fingerprint and business registration results respectively. Two distinguishable records should appear on the server. After restarting one of them, it should retain its identity and should not become the third one.

## Set rules in advance during maintenance

When the system disk is replaced, only the carrier board is replaced, or the entire machine is replaced, the asset number may be treated differently. By defining which identities are rebuilt and which are restored from a controlled configuration, you can avoid aftermarket replacements triggering duplicate registrations or mistakenly taking over older equipment.

## Board documentation and references

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · hardware and interface manual](https://docs.armsom.org/armsom-cm5) · [CM5 · product page](https://www.armsom.org/cm5)
- [machine-id of systemd and mirror initialization](https://www.freedesktop.org/software/systemd/man/latest/machine-id.html)
- [Raspberry Pi Remote Access Documentation](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [Raspberry Pi official SSH configuration instructions](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## Related questions

- [Tracking Radxa and ArmSoM system images by source, checksum and board revision](/articles/radxa-download-image-provenance/)
- [Restoring a FriendlyWrt gateway onto a cold spare: what the backup must contain](/articles/nanopi-friendlywrt-restore-cold-spare/)
