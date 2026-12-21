---
title: RK3588 这次从哪个 UEFI 条目启动？用 BootCurrent 找到 EFI 分区
description: 在已通过 UEFI 启动的 Linux 上，核对启动记录、GPT 分区标识和加载器路径。
excerpt: 在已通过 UEFI 启动的 Linux 上，核对启动记录、GPT 分区标识和加载器路径。
translation_key: rk3588-uefi-bootcurrent-entry
slug: rk3588-uefi-bootcurrent-entry
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- RK3588
- UEFI
- GPT
image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp
social_image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry-share.webp
social_image_alt: BootCurrent 指向本次启动条目，再按 GPT GUID 找到 EFI 分区
---

机器同时插着 eMMC 和 NVMe，系统仍然能启动。要弄清本次选中的 EFI 条目，应读固件记录，再对照磁盘分区。Linux 根文件系统的位置是另一个问题。

## 查看本次选择

确认存在 /sys/firmware/efi，再运行 efibootmgr -v。BootCurrent 是本次选中的条目号，BootOrder 是通常尝试的顺序，BootNext 用于一次性选择，启动后可能已经清除。以下命令均为读取操作。

```bash
test -d /sys/firmware/efi && efibootmgr -v
lsblk -o NAME,PARTUUID,FSTYPE,MOUNTPOINTS
```

![BootCurrent 指向本次启动条目，再按 GPT GUID 找到 EFI 分区](/assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp)

## 把条目对到磁盘

假设 BootCurrent 是 0004 而 BootOrder 是 0001,0004，先读 Boot0004 的设备路径。若其中有 HD(...,GPT,...)/File(...)，用 lsblk 查对应 PARTUUID，并记下 EFI 文件路径。文件系统 UUID 和 GPT 分区 GUID 是两个字段。

如果两个盘来自同一份整盘克隆，它们可能有相同的 PARTUUID。此时再核对控制器设备路径、物理槽位和磁盘序列号，并在报告里标明存在重复标识。

## 留下可以复核的结论

记录启动时间、BootCurrent、匹配分区及加载器文件。若条目只给出厂商设备路径，注明尚未定位到磁盘。即便匹配到 EFI 分区，也不能由此单独确定早期固件存在哪里，或加载器后来选择了哪个根文件系统。

## 技术资料与延伸阅读

- [efibootmgr · UEFI Boot Manager](https://github.com/rhboot/efibootmgr)
- [Rockchip UEFI 开发指南](/zh/articles/207-rockchip-uefi/)
