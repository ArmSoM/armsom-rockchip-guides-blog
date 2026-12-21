---
title: 树莓派 5 与 ArmSoM Sige7 做双盘 NAS，先画哪三条线？
description: 要同时接系统盘、数据盘和有线网络，采购清单应列到转接板、电源线和固定件。
excerpt: 要同时接系统盘、数据盘和有线网络，采购清单应列到转接板、电源线和固定件。Raspberry Pi 5 的 PCIe 扩展路径和 Sige7 板上的 M.2 接口不同，两种配置的机箱空间、布线和维护方式也会随之变化。
translation_key: pi5-sige7-nas-wiring
slug: pi5-sige7-nas-wiring
lang: zh
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- 树莓派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Raspberry Pi 5 的 PCIe 扩展路径和 Sige7 板上的 M.2 接口不同，两种配置的机箱空间、布线和维护方式也会随之变化。

## 沿三条路径盘点

分别画出启动介质到 CPU、数据盘到主机、网口到交换机的路径。在图上圈出 USB 桥、PCIe 转接板和共享上行口。双盘通过同一个 USB 集线器时，即使各自都能跑满单盘测试，也要补做双盘同时工作的测试。

## 一笔容易忽略的带宽账

以千兆网络为例，1 Gbit/s 除以 8 是 125 MB/s，实际文件传输还有协议开销。若只有一个千兆客户端，先量网络和小文件访问，再决定是否为更快的盘多付钱。双客户端或本地盘间复制则是另一项实验。

## 为换盘留出空间

确定盘架能否单独拆卸、断电后能否识别原数据卷、系统盘损坏后如何恢复配置。ArmSoMNAS 的 Sige7 案例适合观察整机布局，最终吞吐要用自己的盘、电源和网络测量。

## 双盘 NAS 采购时分开核价

| 部件 | 树莓派 5 方案 | ArmSoM Sige7 方案 |
| --- | --- | --- |
| 系统与启动 | 明确启动介质并计入成本 | 确认选定镜像支持的启动介质 |
| 第一块 NVMe | 计入 PCIe 转接板及排线 | 核对板载 M.2 的盘长与固定件 |
| 第二块盘 | 检查桥接盒和电源 | 检查实际可用端口与供电 |
| 机壳 | 检查 HAT 与硬盘净高 | 检查盘背面与底板净空 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Raspberry Pi 5 产品规格](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [用户案例：ArmSoMNAS，用 Sige7 打造模块化便携 NAS](https://blog.armsom.org/zh/articles/armsomnas-sige7-portable-nas/)

## 相关问题

- [友善 NanoPi R6C 与 R6S 做小型 NAS，怎样在硬盘位和网口之间取舍？](/zh/articles/friendlyelec-r6c-r6s-storage-trade/)
- [香橙派 NAS 大文件很快、照片目录很慢，换 Sige7 前该测什么？](/zh/articles/orange-pi-smb-fast-big-slow-small/)
