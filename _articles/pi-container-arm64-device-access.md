---
title: 'Moving a Raspberry Pi Docker image to Sige7: three compatibility checks'
description: A Web service can be started on two ARM64 boards, but it does not mean that camera acquisition in the same image can also work.
excerpt: A Web service can be started on two ARM64 boards, but it does not mean that camera acquisition in the same image can also work. When checking Raspberry Pi container migration, check the image architecture, host device and business data volume separately to locate the problem to a clear boundary.
translation_key: pi-container-arm64-device-access
slug: pi-container-arm64-device-access
lang: en
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

When checking Raspberry Pi container migration, check the image architecture, host device and business data volume separately to locate the problem to a clear boundary.

## Determine which image is pulled

Use docker buildx imagetools inspect to view the platform included in the image tag, and then check the image architecture actually running on the board. Tags may point to multiple listings and may be updated at different times. Deployment records should keep a summary of the details as well as the host system version.

## Only map devices that the application really needs

First verify the camera or accelerator with a minimal example on the host, and then check the device nodes, shared libraries and user groups required by the container. Start with this one when your application only needs one video node. After adding permissions one by one, you can distinguish between missing equipment, missing driver interfaces, and missing user space libraries.

## Use business results for acceptance

Let the service process a fixed input, compare the output to the old deployment, and verify that the persistent data is still there after the container is rebuilt. Being able to return HTTP 200 only indicates that the process is listening, and cannot replace the check of hardware paths and data storage.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Docker multi-platform image description](https://docs.docker.com/build/building/multi-platform/)
- [Raspberry Pi OS Software Documentation](https://www.raspberrypi.com/documentation/computers/os.html)

## Related questions

- [Which Python dependencies must be rebuilt when moving from Raspberry Pi to ArmSoM?](/articles/pi-python-venv-native-extensions/)
- [Porting a custom orangepi-build image: separate application changes from board support](/articles/orange-pi-build-board-file-diff/)
