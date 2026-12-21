---
title: Two Rockchip boards have the same Windows device name. Which USB port is which?
description: Build a port map on a single-board bench before connecting a second RockUSB target.
excerpt: Build a port map on a single-board bench before connecting a second RockUSB target.
translation_key: rockusb-windows-usb-location-paths
slug: rockusb-windows-usb-location-paths
lang: en
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- USB
image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image_alt: Two fixture ports on one host tree, with illustrative paths ending in USB(1) and USB(2).
---

## Label one physical port first

Two boards in the same download mode can bind to the same driver and appear with identical names. Connect only station A. Under Device Manager → Properties → Details, record both Device instance path and Location paths. The first identifies an enumeration instance. The second describes where Windows sees it in the host's device tree.

## Move the board once

With all writes stopped, move that board from port A to port B and collect the properties again. The USB(1) and USB(2) endings in the diagram are illustrative. Save the full paths on your host. Now put the second board on A and match the two present instances to the mapped ports.

![Two fixture ports on one host tree, with illustrative paths ending in USB(1) and USB(2).](/assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp)

*Two fixture ports on one host tree, with illustrative paths ending in USB(1) and USB(2).*

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like 'USB*' } |
    Select-Object FriendlyName, InstanceId
$id = Read-Host 'InstanceId'
(Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_LocationPaths').Data
```

## Keep a fixture record

Pair each port with its host, hub, current instance and board label. Repeat the mapping after replacing a dock or moving the fixture. A mode transition can trigger another enumeration. If a tool only shows target numbers, confirm its selection with one board before relying on those numbers.

Hand the map to someone who did not wire the fixture. Have them identify A, disconnect it while idle and check which entry disappears. If the entry is unexpected, check whether the earlier capture selected a different function of the same USB device.

**What should follow the board when two units trade places?**

Stop all downloads and swap the boards marked A and B. If the full location path stays with the socket while the physical label moves, select the station by path and record the unit by its label. Repeat the test after replacing a hub.

## Sources and related reading

- [Microsoft · DEVPKEY_Device_LocationPaths](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/devpkey-device-locationpaths)
- [Microsoft · Get-PnpDeviceProperty](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdeviceproperty?view=windowsserver2025-ps)
- [Rockchip Driver Assistant is installed. Why is RKDevTool still empty?](/articles/rockusb-windows-setupapi-log/)
