---
title: RK3576 的 Vendor Storage 写完能读，为什么断电又恢复了？
description: 在采用 UFS 的 RK3576 定制板上，内核读到的新值可能只在 RAM 里。用一次跨冷启动的对照实验，可以区分当前可见和真正持久化。
excerpt: 在采用 UFS 的 RK3576 定制板上，内核读到的新值可能只在 RAM 里。用一次跨冷启动的对照实验，可以区分当前可见和真正持久化。
translation_key: rk3576-ufs-vendor-storage-cold-boot
slug: rk3576-ufs-vendor-storage-cold-boot
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM5
- Sige5
tags:
- RK3576
- UFS
- Vendor Storage
image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image_alt: 示例中标记 B 仅在本次运行可见，冷启动后的首次读数仍为 A。
---

## 先确认数据走哪条路径

这篇针对 Rockchip Linux 6.1 指南中的 `ram-vendor-storage` 方案。U-Boot 将 UFS 里的记录复制到保留内存，驱动随后从内存读取。核对设备树和驱动版本后再测试。CM5、Sige5 可作平台参考，标准配置是否采用 UFS 须另查物料表。

## 用两个标记做一次验收

选一块测试板和项目专用的空闲字段，保存原值 A。用待验证的路径写入标记 B，记录返回码和立即读回值。正常关机后断电重启，在应用同步配置之前读取同一字段。以下是一次假设结果。

```text
Boot 1   UFS → RAM     read = A
         RAM ← B       read = B
Boot 2   UFS → RAM     read = A
```

![示例中标记 B 仅在本次运行可见，冷启动后的首次读数仍为 A。](/assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp)

*示例中标记 B 仅在本次运行可见，冷启动后的首次读数仍为 A。*

## 读到 A 时检查写入端

该版本内核接口仅更新内存。若前两次读数分别是 A、B，冷启动后又变成 A，确认是否调用了 BSP 提供的用户态持久化接口。用这条路径重测，并排除启动脚本回填默认值。验收结束后恢复原值。

还有一种相反的现象。冷启动第一次读到 B，业务进程启动后变回 A。此时先看应用配置同步记录，存储层很可能已经完成写入。

**能根据 sdd 直接写数据吗？**

不要按盘符猜位置。参考配置中有四个逻辑单元，编号和用途可以定制。测试只使用项目授权的字段，避开序列号、地址和密钥。

## 技术资料与延伸阅读

- Rockchip Developer UFS 开发指南 V1.3.0 · RK-KF-YF-C15 · 第 5–6 页
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 硬件文档](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 硬件文档](https://docs.armsom.org/armsom-sige5)
- [Rockchip RK3576 UFS 完整开发指南：DTS、LUN、Vendor Storage 与调试](/zh/articles/106-rockchip-ufs/)
