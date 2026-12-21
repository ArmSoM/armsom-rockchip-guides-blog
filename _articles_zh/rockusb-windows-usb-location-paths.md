---
title: 两块 Rockchip 板在 Windows 上同名，怎样确认哪块接在哪个 USB 口？
description: 给每个工位建立 USB 位置路径记录，连接第二块板时仍能认出第一块。
excerpt: 给每个工位建立 USB 位置路径记录，连接第二块板时仍能认出第一块。
translation_key: rockusb-windows-usb-location-paths
slug: rockusb-windows-usb-location-paths
lang: zh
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
social_image_alt: 同一主机连接树下的两个 USB 工位，示意路径分别以 USB(1) 和 USB(2) 结束。
---

## 先用单板给端口命名

在 ArmSoM 开发台上，两块处于同一下载模式的板可能使用同一个驱动，设备管理器也会显示同名。先只接工位 A，在设备属性的“详细信息”中分别记录“设备实例路径”和“位置路径”。前者用来查这次枚举，后者反映设备在主机连接树上的位置。

## 交换板子，看什么跟着走

在未进行写入时，把同一块板从已标记的 A 口移到 B 口，重新读取两项属性。图中 USB(1) 和 USB(2) 仅示意路径末端；实际记录要保存完整路径列表。再把第二块板接回 A，检查当前的两个设备实例能否分别对应两个工位。

![同一主机连接树下的两个 USB 工位，示意路径分别以 USB(1) 和 USB(2) 结束。](/assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp)

*同一主机连接树下的两个 USB 工位，示意路径分别以 USB(1) 和 USB(2) 结束。*

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like 'USB*' } |
    Select-Object FriendlyName, InstanceId
$id = Read-Host 'InstanceId'
(Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_LocationPaths').Data
```

## 怎样使用这张工位表

表中保留主机、集线器、插口、当前实例和实物编号。更换扩展坞或换主机后重建映射。进入另一下载模式时也可能重新枚举；若软件只显示序号，重新用单板确认后再选目标。连接树本身不能读取板卡序列号。

一次实用的交叉检查是让第二个人只看工位表指出 A 板，然后断开 A 并观察哪条记录消失。若消失记录与预期不符，先检查是否选到了同一 USB 设备的另一个功能节点。

**两块板换位后，工位表还能用吗？**

先停下下载，把标签为 A 的板与 B 互换。如果完整位置路径始终跟着插口，而板上标签跟着实物移动，就可以用路径选工位，用标签记序列号。换了集线器后重新做这次对照。

## 技术依据与延伸阅读

- [Microsoft · DEVPKEY_Device_LocationPaths](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/devpkey-device-locationpaths)
- [Microsoft · Get-PnpDeviceProperty](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdeviceproperty?view=windowsserver2025-ps)
- [Rockchip Driver Assistant 装好了，RKDevTool 为什么还找不到板？](/zh/articles/rockusb-windows-setupapi-log/)
