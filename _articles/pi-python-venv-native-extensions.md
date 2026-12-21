---
title: Which Python dependencies must be rebuilt when moving from Raspberry Pi to ArmSoM?
description: requirements.txt records the package and version, but cannot directly turn the binary extension on the old board into a file that can be loaded by the new system.
excerpt: requirements.txt records the package and version, but cannot directly turn the binary extension on the old board into a file that can be loaded by the new system. First record the Python minor version, system bits and dependency sources on the source board, and then create a new virtual environment in the target image. Source code and test input can be migrated with the project.
translation_key: pi-python-venv-native-extensions
slug: pi-python-venv-native-extensions
lang: en
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

First record the Python minor version, system bits and dependency sources on the source board, and then create a new virtual environment in the target image. Source code and test input can be migrated with the project.

## Understand a wheel file name

For example, cp311 and cp310 respectively face different CPython interfaces, and aarch64 and x86_64 represent different architectures. Even if the processors are 64-bit capable, the actual running userspace will still affect the available packages. Use python -m pip debug --verbose to view the tags accepted by the target environment.

## Separate installation failures and operational failures

When the installer prompts that a matching version cannot be found, first check whether the package provides the wheel for this combination. The package has been installed but the shared library is missing when importing, then check the system dependencies and loading path. To interface with GPIO, camera or NPU extensions, you also need to make an actual device call on the target board.

## Deliver a rebuildable environment

Save the Python version, dependency lock file, and input samples and expected output. Before deploying the ARM host offline, you can prepare the wheel collection on the same system and architecture, and then test-install it in a clean environment to avoid temporary compilation of large dependencies during production.

## Execute separately on the source board and target board

~~~sh
uname -m
getconf LONG_BIT
python3 -VV
python3 -m pip debug --verbose
~~~

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Raspberry Pi OS Software Documentation](https://www.raspberrypi.com/documentation/computers/os.html)
- [Python Packaging Platform Compatibility Tag](https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/)
- [Raspberry Pi OS official Python environment description](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/os/using-python.adoc)

## Related questions

- [Why an ARM64 Linux .so for Rockchip cannot simply be packaged in an Android APK](/articles/rockchip-android-linux-aarch64-so/)
- [Moving a Raspberry Pi Docker image to Sige7: three compatibility checks](/articles/pi-container-arm64-device-access/)
