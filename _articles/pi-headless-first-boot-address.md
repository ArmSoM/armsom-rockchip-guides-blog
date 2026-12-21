---
title: Finding a headless ArmSoM board on first boot after a Raspberry Pi migration
description: 'Screenless devices are most likely to get stuck in "It''s powered on, but I don''t know if it''s connected to the Internet." Breaking the first deployment into four tasks: startup completion, address acquisition, service monitoring and identity confirmation can avoid repeated system reinstallation on site.'
excerpt: 'Screenless devices are most likely to get stuck in "It''s powered on, but I don''t know if it''s connected to the Internet." Breaking the first deployment into four tasks: startup completion, address acquisition, service monitoring and identity confirmation can avoid repeated system reinstallation on site. Default users and SSH enablement methods for different images should be handled as per release notes.'
translation_key: pi-headless-first-boot-address
slug: pi-headless-first-boot-address
lang: en
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Default users and SSH enablement methods for different images should be handled as per release notes.

## Do the first startup in the controllable network

Connect only one new board to the test network, and record the address and MAC that appear in the router's DHCP lease. If there is no lease, first use the serial port to observe startup and check the network port link. The availability of the mDNS name also depends on whether the device and client support the related services.

## Confirm the paired device with the host fingerprint

Read the host public key fingerprint through the serial port or local terminal for the first time, and then compare it with the SSH prompt. When batch devices use the same image, ensure that the system generates independent host keys per device. Otherwise, after the board is replaced on site, it will be difficult to distinguish the two devices in the remote maintenance records.

## Give the installer a recovery path

The delivery note states how to view the lease, the serial port connection method and the process of configuring the account for the first time. Shut down, replace the switch port, and try again, allowing the installer to complete the same acceptance independently without a monitor.

## Read the existing SSH host public key fingerprint in the local terminal

~~~sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Raspberry Pi Remote Access Documentation](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [ArmSoM × Armbian: from image selection to your first Linux project](https://blog.armsom.org/articles/armsom-armbian-getting-started/)
- [Raspberry Pi official SSH configuration instructions](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## Related questions

- [Cloning a Raspberry Pi project onto ArmSoM boards without duplicating device identities](/articles/pi-golden-image-device-identity/)
- [Moving FriendlyWrt settings from NanoPi to a new gateway](/articles/friendlywrt-cross-device-config-migration/)
