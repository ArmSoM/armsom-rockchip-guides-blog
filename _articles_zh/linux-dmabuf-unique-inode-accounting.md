---
title: Linux DMA-BUF 占了多少？按 inode 去重，避免重复统计共享缓冲区
description: 给摄像头、显示和推理共享的 DMA-BUF 做一次可解释的容量快照。
excerpt: 给摄像头、显示和推理共享的 DMA-BUF 做一次可解释的容量快照。
translation_key: linux-dmabuf-unique-inode-accounting
slug: linux-dmabuf-unique-inode-accounting
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Linux
- DMA-BUF
- inode
image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp
social_image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting-share.webp
social_image_alt: 两个进程引用同一个 4 MiB 缓冲区时，按 inode 去重后的总量示例
---

摄像头进程和显示进程可以同时持有同一个缓冲区。把每个文件描述符对应的 size 直接相加，会让占用看起来翻倍。要统计当前导出对象的逻辑总大小，先明确观察范围和时刻，再按对象去重。

## 先看内核提供哪种视图

启用 CONFIG_DMABUF_SYSFS_STATS 的内核可在 /sys/kernel/dmabuf/buffers 下按 inode 列出对象。读取每个对象的 size 和 exporter_name。目录不可访问时，记录内核配置和权限；没有这个接口不代表占用为零。

```bash
root=/sys/kernel/dmabuf/buffers
for obj in "$root"/*; do
  [ -r "$obj/size" ] || continue
  bytes=$(cat "$obj/size") || continue
  exporter=$(cat "$obj/exporter_name") || continue
  printf '%s\t%s\t%s\n' "${obj##*/}" "$bytes" "$exporter"
done
```

![两个进程引用同一个 4 MiB 缓冲区时，按 inode 去重后的总量示例](/assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp)

## 用两个对象核算三个引用

假设两个进程各引用 inode 410 的 4 MiB 缓冲区，另有 inode 411 的 2 MiB。逐引用相加得到 10 MiB，按这次采样中不同 inode 相加是 6 MiB。不要跨多次启动或相隔很久的日志合并 inode 编号。

导出器可用于分类，但名称不一定唯一标识消费者。在同一秒内，摄像头启动了 8 个对象而显示进程只导入了其中 3 个，两边的对象数本来就可能不同。

## 观察停止采集后的变化

分别在启动前、稳定采集时和关闭后取样，按导出器观察字节数是否回落。对象可能在读取途中释放，长时间采样并非原子快照。得到的是可见导出对象的逻辑大小；进程独占内存、物理驻留量或 CMA 剩余空间需要其他证据。

## 技术资料与延伸阅读

- [Linux kernel · DMA-BUF statistics](https://docs.kernel.org/driver-api/dma-buf.html)
- [Linux kernel · procfs](https://docs.kernel.org/filesystems/proc.html)
- [Rockchip Linux DMA-BUF：内存泄漏、IOVA 与峰值调试](/zh/articles/084-rockchip-linux-dmabuf/)
