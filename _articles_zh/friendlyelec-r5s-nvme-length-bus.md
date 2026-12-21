---
title: 友善 NanoPi R5S 加 M.2 SSD，接口、盘长和协议怎样核对？
description: M.2 是外形规范的一部分，不能仅凭插槽照片判断一块盘是否可用。
excerpt: M.2 是外形规范的一部分，不能仅凭插槽照片判断一块盘是否可用。给 NanoPi R5S 增配存储时，先查本板对应修订版的插槽协议、支持尺寸和固定位置，再核对盘的物料信息。迁往 ArmSoM 同样需要复核。
translation_key: friendlyelec-r5s-nvme-length-bus
slug: friendlyelec-r5s-nvme-length-bus
lang: zh
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- 友善之臂
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

给 NanoPi R5S 增配存储时，先查本板对应修订版的插槽协议、支持尺寸和固定位置，再核对盘的物料信息。迁往 ArmSoM 同样需要复核。

## 把 M.2 与 NVMe 分开填写

兼容表分别写键位、总线协议、盘长、螺丝孔、单面或双面以及散热余量。M.2 SATA 与 PCIe NVMe 即使外观接近，控制器不同。板端 PCIe 能力也会限制协商结果，盘包装上的顺序速度只能作参考。

## 先验证识别，再装业务

从已有可用系统启动，读取 PCIe 与块设备列表，确认盘型号及链路状态。新盘没有文件系统时不会自动成为共享目录。先确认准备操作的测试盘身份，保留原业务数据独立备份。

## 复测关机和上电

在最终机壳内运行典型读写负载，记录温度与异常。正常关机、断电，再确认盘被稳定识别。若热重启可见、冷启动偶尔不可见，应进一步检查供电与时序。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R5S 手册](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R5S)
- [Linux 内核 PCI 设备接口](https://docs.kernel.org/PCI/sysfs-pci.html)

## 相关问题

- [Rockchip RK3588 接了 SSD 还能接 SATA 吗？从原理图判断接口能否并用](/zh/articles/rk3588-combo-phy-concurrency/)
- [Radxa ROCK 5B 的 NVMe 里有系统，为什么还要看 SPI 启动程序？](/zh/articles/radxa-rock5b-spi-nvme-boot-chain/)
