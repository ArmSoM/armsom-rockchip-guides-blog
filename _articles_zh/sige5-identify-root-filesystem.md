---
title: "ArmSoM Sige5 装了 Armbian，怎样确认系统实际从哪块盘运行？"
description: "用 findmnt、lsblk 和内核启动参数找到当前根文件系统，并区分 microSD、eMMC、NVMe 与引导程序的位置。"
excerpt: "用 findmnt、lsblk 和内核启动参数找到当前根文件系统，并区分 microSD、eMMC、NVMe 与引导程序的位置。"
translation_key: "sige5-identify-root-filesystem"
slug: "sige5-identify-root-filesystem"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: ["Sige5"]
tags: ["Armbian", "Sige5", "eMMC", "NVMe"]
image: "/assets/rk3576/sige5.webp"
social_image: "/assets/rk3576/sige5.webp"
social_image_alt: "ArmSoM Sige5 开发板"
---

给 Sige5 插上 microSD 再启动，桌面能打开，却发现之前装的软件还在。这时最先要确认的是当前挂载为 `/` 的设备。板上能识别一块 SSD、启动日志里出现过 eMMC、桌面文件管理器能看到 SD 卡，这三件事都不能单独回答这个问题。

![ArmSoM Sige5 开发板](/assets/rk3576/sige5.webp)

## 一次启动，保存三条只读结果

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS,MODEL,UUID,PARTUUID
cat /proc/cmdline
```

先读第一行，再沿第二条命令的设备树向上找父磁盘。如果根分区是 `/dev/nvme0n1p2`，就能把这次运行的根文件系统归到 NVMe。若显示 `mmcblk0p2`，继续核实 `mmcblk0` 的身份。Linux 分配的编号会随内核、设备树和探测顺序变化。若用 LVM、加密卷或 overlay，先沿映射层追到实际磁盘；只看到 `overlay` 时也要确认自己是在板卡宿主系统上执行。

## 区分 SD 和 eMMC

```bash
for dev in /sys/block/mmcblk[0-9]*; do
  [ -r "$dev/device/type" ] || continue
  printf '%s  ' "${dev##*/}"
  cat "$dev/device/type"
done
```

常见输出里 `SD` 对应存储卡，`MMC` 提示 MMC 类设备，可以结合板上 eMMC 的实际配置、容量与接线确认。把这个设备名与上一条 `findmnt` 的结果对应起来。复制整盘镜像后，两块盘可能有相同 UUID 或 PARTUUID；若 `/proc/cmdline` 用它指定根分区，要对照本次实际挂载的设备。此时先记录现状，避免改错盘。

## 根分区的位置和启动链分别记录

若目标只是把应用数据放到 SSD，再运行 `findmnt -T /var/lib`，换成你真正使用的数据目录，查看它落在哪个文件系统。若目标是验证完全脱离 SD 卡启动，仅凭 `/` 在 SSD 上还不够。先留好可用的恢复卡，正常关机后取卡，用同一供电冷启动，保留串口启动日志，再重复上面的三条命令。这样可以分别回答“内核能否起来”和“应用写到了哪块盘”。[Sige5 板卡文档](https://docs.armsom.org/armsom-sige5) · [Armbian 入门文档](https://docs.armbian.com/User-Guide_Getting-Started/)
