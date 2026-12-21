---
title: RK3576 的 UFS 容量为什么算大了 8 倍？从 YMUS9B2TE3A2C1 看扇区单位
description: 在定制 RK3576 板上核验 UFS 时，先用 blockdev --getsize64 读取目标逻辑单元的字节数。把 --getsz 的结果乘以 4096，可能会把容量放大八倍。
excerpt: 在定制 RK3576 板上核验 UFS 时，先用 blockdev --getsize64 读取目标逻辑单元的字节数。把 --getsz 的结果乘以 4096，可能会把容量放大八倍。
translation_key: rk3576-ufs-512-sector-count-4k-blocks
slug: rk3576-ufs-512-sector-count-4k-blocks
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products: []
tags:
- RK3576
- UFS
- YMUS9B2TE3A2C1
image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image_alt: 两组数量采用不同单位，换算出的字节数相同。
---

## 把采购料号和 Linux 节点对上

Rockchip 的器件清单将 YMUS9B2TE3A2C1 列为 256 GB。验收时先按 BOM 核对实物，再用启动日志和 SCSI 地址确认用户逻辑单元。示例针对定制板，不能据此推断任一 RK3576 成品板的实装存储。

## 同一个单元有两种计数

假设 `--getsz` 返回 500,000,000，`--getss` 返回 4096。前者固定按 512 字节计数，后者报告逻辑扇区大小。正确结果是 256,000,000,000 字节，约 238.42 GiB。折成 4 KiB 逻辑块，数量应为 62,500,000。

![两组数量采用不同单位，换算出的字节数相同。](/assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp)

*两组数量采用不同单位，换算出的字节数相同。*

## 验收表保留字节数

下方输入已确认的整个逻辑单元路径。用 `--getsz` 乘 512 与 `--getsize64` 交叉核对。再单列分区、文件系统和剩余空间，便于定位容量差异。

```bash
lsblk -b -o NAME,TYPE,HCTL,SIZE,LOG-SEC,MODEL
read -r -p 'LUN path: ' dev
sudo blockdev --getsz "$dev"
sudo blockdev --getss "$dev"
sudo blockdev --getsize64 "$dev"
```

建议在验收表里增加一个自动检查项。把字节数除以逻辑扇区大小，还原逻辑块数量。再乘回去应得到同一字节数。若采购表恰好多出八倍，优先查计算公式里是否混用了两种单位。

**标称 256 GB 就必须读到图中的字节数吗？**

图中采用整数字节数演算。实际用户单元由设备配置决定，其他逻辑单元和保留空间要根据该批次配置核验。

## 技术资料与延伸阅读

- [YMUS9B2TE3A2C1 与 YMUS9B4TF2D1C1 都是 256 GB，RK3576 能直接换料吗？](/zh/articles/rk3576-ymtc-ufs-power-rails/)
- [Rockchip UFS 认可器件清单：RK3576 选型参考](/zh/articles/030-rockchip-ufs-avl/)
- [util-linux · blockdev](https://manpages.debian.org/trixie/util-linux/blockdev.8.en.html)
- [util-linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
