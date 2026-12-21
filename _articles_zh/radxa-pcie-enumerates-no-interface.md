---
title: Radxa PCIe 网卡在 lspci 中出现，却没有网口，下一步看什么？
description: PCIe 总线能读到设备标识，只证明链路完成了部分枚举。
excerpt: PCIe 总线能读到设备标识，只证明链路完成了部分枚举。Linux 要生成网络接口，还需要支持该设备的驱动成功绑定并完成初始化。ROCK 或 ArmSoM 扩展网卡不出现时，先保留设备与驱动两组证据。
translation_key: radxa-pcie-enumerates-no-interface
slug: radxa-pcie-enumerates-no-interface
lang: zh
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Linux 要生成网络接口，还需要支持该设备的驱动成功绑定并完成初始化。ROCK 或 ArmSoM 扩展网卡不出现时，先保留设备与驱动两组证据。

## 查绑定关系

用 lspci -nnk 记录设备与厂商 ID、候选内核模块，以及实际使用的驱动。再用 ip -br link 查看是否生成了不同名称的接口。若驱动缺失，按当前镜像内核配置和模块版本排查。若已绑定，再查初始化日志和固件请求。

## 排除只是接口被移走

在运行容器或虚拟网络的设备上，接口可能已分配到其他网络命名空间。先在干净系统识别新网卡，再恢复业务配置。还要区分“没有接口”和“接口存在但未插网线”。

## 确认速率及长期稳定

插入已知正常的线缆和交换机，读取协商速率、错误计数与长时间传输结果。交付时记录板型、网卡芯片 ID、驱动和内核版本，后续更换同名零售网卡才有依据。

## 核对 PCIe 网卡与驱动

~~~sh
lspci -nnk
ip -br link
journalctl -k -b
~~~

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Radxa ROCK 5A 的 PCIe E Key 接口](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Linux 内核 PCI 设备接口](https://docs.kernel.org/PCI/sysfs-pci.html)

## 相关问题

- [Radxa ROCK 5A 的 M.2 E Key 买哪种无线模块？先看总线](/zh/articles/radxa-rock5a-m2-e-key-wifi/)
- [友善 NanoPi R5S 加 M.2 SSD，接口、盘长和协议怎样核对？](/zh/articles/friendlyelec-r5s-nvme-length-bus/)
