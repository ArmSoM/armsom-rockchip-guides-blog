---
title: "Rockchip Driver Assistant is installed. Why is RKDevTool still empty?"
description: "Use the Windows device tree, hardware ID and SetupAPI installation log to separate USB enumeration, driver binding and Rockchip boot-mode problems."
excerpt: "Use the Windows device tree, hardware ID and SetupAPI installation log to separate USB enumeration, driver binding and Rockchip boot-mode problems."
translation_key: "rockusb-windows-setupapi-log"
slug: "rockusb-windows-setupapi-log"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["Rockusb", "Windows", "RKDevTool", "SetupAPI"]
image: "/assets/guides-20261208/rockusb-en.webp"
social_image: "/assets/guides-20261208/rockusb-en.webp"
social_image_alt: "Installing the Rockchip driver and identifying the board"
---

A blank RKDevTool window gives you three places to investigate. Did Windows see a new USB device? Which driver did it bind? Was the board in the download mode the tool expects? Start with one board and write down the time you plugged it in. You can answer all three questions before attempting a flash.

![Installing the Rockchip driver and identifying the board](/assets/guides-20261208/rockusb-en.webp)

## Watch one connection in Device Manager

Switch Device Manager to **View → Devices by connection**. Connect the board's documented download port directly to the PC with a known data cable. Open the new device's Properties, record its status, and copy the hardware ID from Details. Display names vary between driver packages and Windows languages.

| What changes on connection? | What to check next |
| --- | --- |
| Nothing in the device tree | Verify board power, the designated port and the cable with another known device. |
| An unknown device or a warning icon appears | Record the status code. Look up that insertion in the installation log. |
| An Android ADB interface appears | Android is exposing its running USB configuration. Follow the board guide to enter Loader mode and watch enumeration again. |
| RKDevTool shows Loader or Maskrom | The identification step is complete. Investigate any later error at the image or storage stage. |

## Find the installation decision

Run this in PowerShell and search for the hardware ID you recorded. Read the section nearest your insertion time.

```powershell
notepad "$env:windir\inf\setupapi.dev.log"
```

Save the device instance, selected INF and final installation status. Windows may reuse a previously installed driver without creating a new installation section. In that case, use the device's Driver tab for the provider and version. A missing match is grounds to check the package architecture and signature. Once binding is correct, repeat the connection on a direct USB port before reinstalling anything. [Microsoft's SetupAPI log documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/setupapi-device-installation-log-entries)

For a support report, include the board revision, physical port, method used to enter Loader, Windows device status and RKDevTool status from the same attempt. That evidence lets another engineer reproduce the point of failure without writing to storage. [ArmSoM driver package directory](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/driver-assistant) · [Driver Assistant installation guide](/articles/rockchip-tool-driver-assistant/)
