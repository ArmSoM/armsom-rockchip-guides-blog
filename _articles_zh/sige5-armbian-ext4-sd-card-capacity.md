---
title: Sige5 换了大容量 microSD，Armbian 的根文件系统为什么还是 8 GiB？
description: 把镜像写入更大的卡后，依次看整卡、根分区和 ext4 的大小。第一次出现明显容量落差的位置，决定下一步查哪里。
excerpt: 把镜像写入更大的卡后，依次看整卡、根分区和 ext4 的大小。第一次出现明显容量落差的位置，决定下一步查哪里。
translation_key: sige5-armbian-ext4-sd-card-capacity
slug: sige5-armbian-ext4-sd-card-capacity
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige5
tags:
- Sige5
- Armbian
- ext4
image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image_alt: 示例中的大幅落差发生在整卡与分区之间，数值为近似值。
---

## 先确认测的是这张卡

在 Sige5 上用 `findmnt` 读取根挂载点。若来源指向 NVMe，这次 df 与新卡无关。以下以根目录直接挂在普通 ext4 分区为例。若有 LVM 或加密映射，把中间层也列出来。

## 把三个数放在一起

示例中整卡约 59.5 GiB，根分区 8 GiB，文件系统约 7.8 GiB。大部分空间还在这个分区之外。查看后续分区和空闲区是否相邻。若分区已有 58 GiB 而文件系统仍只有 7.8 GiB，才转去检查 ext4 扩容步骤。

还要统一单位。标称 64 GB 按十进制计量，换成二进制约为 59.6 GiB。这个差异解释不了 8 GiB 的根分区。下面两份容量清单都按字节打印，比较时取 `lsblk` 的 SIZE 和 df 的总容量列。

![示例中的大幅落差发生在整卡与分区之间，数值为近似值。](/assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp)

*示例中的大幅落差发生在整卡与分区之间，数值为近似值。*

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -b -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
df -B1 -T /
```

## 动手前保存边界

记录分区起始扇区、末端和挂载来源，先备份数据。`resize2fs` 只能调整文件系统。若后面紧接着恢复分区，直接把根分区延长到卡尾会破坏布局。用镜像提供的扩容办法处理，再重跑同一组只读检查。

**df 的 Avail 为什么比 Size 小这么多？**

先看 Used，再检查文件系统预留块。判断是否扩容要比总容量，空闲空间还受日志、应用文件和预留策略影响。

## 技术资料与延伸阅读

- [ArmSoM Sige5 · 产品页](https://www.armsom.org/sige5) · [硬件文档](https://docs.armsom.org/armsom-sige5)
- [ArmSoM Sige5 装了 Armbian，怎样确认系统实际从哪块盘运行？](/zh/articles/sige5-identify-root-filesystem/)
- [Linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
- [e2fsprogs · resize2fs](https://manpages.debian.org/trixie/e2fsprogs/resize2fs.8.en.html)
