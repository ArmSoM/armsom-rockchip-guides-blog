---
title: RK3588 换了 NVMe 系统盘，为什么 U-Boot 还是旧版本？
description: Sige7 上的 Linux 已经更新，串口第一屏却没变。要判断是否漏刷，先把引导程序、内核和根文件系统各自的来源列出来。
excerpt: Sige7 上的 Linux 已经更新，串口第一屏却没变。要判断是否漏刷，先把引导程序、内核和根文件系统各自的来源列出来。
translation_key: rk3588-nvme-image-uboot-version-spi-nor
slug: rk3588-nvme-image-uboot-version-spi-nor
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NVMe
- SPI NOR
- U-Boot
image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image_alt: 双存储启动中，串口横幅与 Linux 根挂载分别回答两个问题。
---

## 从上电开始录串口

以 SPI NOR 引导、NVMe 存放系统的 RK3588 方案为例，BootROM 先从 NOR 取得早期引导代码，随后 U-Boot 才初始化 PCIe 并查找 SSD。记录 SPL 和 U-Boot 的版本、选中的启动项、加载内核的位置。先确认手上的 Sige7 确实采用这种布局。

## 在 Linux 里核对根分区

以下命令只读取当前状态。把根挂载的来源和分区 UUID 对上，再对照串口中的启动参数。如果根目录是 overlay 或映射设备，继续追到下层块设备。单看内核版本无法确定 U-Boot 从哪里启动。

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,TYPE,PARTUUID,UUID,MOUNTPOINT
cat /proc/cmdline
cat /proc/mtd
```

![双存储启动中，串口横幅与 Linux 根挂载分别回答两个问题。](/assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp)

*双存储启动中，串口横幅与 Linux 根挂载分别回答两个问题。*

## 按更新目标判断结果

如果交付清单只要求替换根文件系统，系统版本已变、引导横幅未变就符合预期。若串口停在找不到 NVMe，先查该版 U-Boot 的 PCIe 支持和内嵌设备树。此时重写 Linux 根分区通常没有帮助。

例如，串口从 eMMC 加载内核，而根分区的 PARTUUID 指向 NVMe，此时更换 SSD 上的内核文件不会影响下一次启动。把这两个位置分别写进升级清单。

**没有 `/proc/mtd` 就能排除 NOR 吗？**

不能。先核对原理图、当前内核的 MTD 配置和 SPI NOR 探测日志。决定升级引导程序前，再确认恢复入口和对应板型的完整备份。

## 技术资料与延伸阅读

- Rockchip Developer Guide Dual Storage V1.4.0 · RK-KF-YF-461 · 第 3、5、10–11 页
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)
- [Rockchip 双存储开发完整指南：NOR + eMMC/NVMe、PCIe EP、打包与 OTA](/zh/articles/102-rockchip-dual-storage/)
- [Linux · findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html)
