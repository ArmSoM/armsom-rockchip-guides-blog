---
title: Sige7 NAS 备份镜像后，校验值相同，为什么磁盘多用了 6 GiB？
description: 在 ArmSoM Sige7 上保存系统镜像时，两个文件读出的字节完全一致，实际占用却可能不同。用 GNU du 同时检查文件长度与分配空间。
excerpt: 在 ArmSoM Sige7 上保存系统镜像时，两个文件读出的字节完全一致，实际占用却可能不同。用 GNU du 同时检查文件长度与分配空间。
translation_key: sige7-nas-sparse-image-copy-space
slug: sige7-nas-sparse-image-copy-space
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- Sige7
- NAS
- Linux
image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image_alt: 两份示例镜像长度都是 8 GiB，目标分配了额外的 6 GiB。
---

## 给备份选一个稳定的时点

先暂停写入，或使用一致的快照。下例比较本机可见的 `disk.img` 和 `/mnt/backup/disk.img`。使用网络共享时，客户端拿到的块数可能经过换算，请尽量在 NAS 所在主机的文件系统上复核。

## 读懂 8 GiB 与 2 GiB

稀疏镜像里的空洞读出来是零，文件系统通常无需为它们分配数据块。假设源文件逻辑长度为 8 GiB，实际只占 2 GiB。复制时若把空洞写成普通零数据，目标可能占满 8 GiB。两份文件的 SHA-256 仍可相同。

![两份示例镜像长度都是 8 GiB，目标分配了额外的 6 GiB。](/assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp)

*两份示例镜像长度都是 8 GiB，目标分配了额外的 6 GiB。*

```bash
du -B1 --apparent-size -- disk.img /mnt/backup/disk.img
du -B1 -- disk.img /mnt/backup/disk.img
sha256sum -- disk.img /mnt/backup/disk.img
```

## 先拿一份镜像试迁移

目标文件系统支持稀疏文件时，可用 GNU `cp --sparse=always` 复制到全新的文件名，随后重复容量和摘要检查。批量执行前，先在隔离环境还原一个样本，核对分区表和关键文件。

规划容量时先给一次完整展开留出空间。若目标卷只剩 5 GiB，而源文件长度为 8 GiB，即使源盘只用了 2 GiB，这次复制仍有可能在中途因空间不足而失败。

**能把 du 的差值全部算成空洞吗？**

压缩、共享块、分配粒度也会改变报告值。不要用单个文件的 du 结果预测删除快照后能释放多少空间。

## 技术资料与延伸阅读

- [ArmSoM Sige7 · 产品页](https://www.armsom.org/sige7) · [硬件文档](https://docs.armsom.org/armsom-sige7)
- [用户案例：ArmSoMNAS，用 Sige7 打造模块化便携 NAS](/zh/articles/armsomnas-sige7-portable-nas/)
- [GNU coreutils · du](https://manpages.debian.org/trixie/coreutils/du.1.en.html)
- [GNU coreutils · cp](https://manpages.debian.org/trixie/coreutils/cp.1.en.html)
