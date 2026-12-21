---
title: Rockchip RK3588 接了 SSD 还能接 SATA 吗？从原理图判断接口能否并用
description: 采购表列出 PCIe、SATA、USB 三种能力时，要进一步问它们在这块板的哪一路引出。
excerpt: 采购表列出 PCIe、SATA、USB 三种能力时，要进一步问它们在这块板的哪一路引出。Rockchip SoC 的高速物理通道可能复用，板上的走线、跳线与设备树共同决定最后能启用什么。芯片框图只能回答第一层。
translation_key: rk3588-combo-phy-concurrency
slug: rk3588-combo-phy-concurrency
lang: zh
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Rockchip SoC 的高速物理通道可能复用，板上的走线、跳线与设备树共同决定最后能启用什么。芯片框图只能回答第一层。

## 把连接器反查到物理通道

从目标存储口开始标出连接器编号、原理图网络名、控制器、PHY 编号和选通方式。再对第二个接口做同样的事。若两项落在同一组高速信号上，检查是否通过开关选择，及选择是在生产还是运行时完成。

## 用两份独立证据验证

在已知镜像上查看 PCIe 枚举和存储设备拓扑，再分别做单接口、两接口同时工作的文件读写。枚举到两个控制器并不能证明两只盘都能稳定传输。验收时保存协商速率和内核是否出现重训信息。

## 如何写进整机规格

对外给出经过验证的连接器组合，例如“本配置使用 M.2 作系统盘，数据盘从 USB 盒接入”。记录所用板卡修订版和镜像，避免客户把可选通道数量相加成同时可用的总接口数。

## 并发接口记录示例

| 要验证的组合 | 先查图纸 | 再查运行状态 |
| --- | --- | --- |
| NVMe 与第二块盘 | 同一 PHY 是否复用 | 两个盘同时读写是否稳定 |
| USB 相机与 USB 硬盘 | 是否共用上行链路 | 录像时拷贝文件是否掉帧 |
| 网口与存储 | 接线及供电 | 持续传输时是否重连 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [RK3576 与 RK3588 怎么选：ArmSoM 边缘 Linux 板卡选型指南](https://blog.armsom.org/zh/articles/002-rk3576-vs-rk3588-edge-linux/)
- [用户案例：ArmSoMNAS，用 Sige7 打造模块化便携 NAS](https://blog.armsom.org/zh/articles/armsomnas-sige7-portable-nas/)

## 相关问题

- [树莓派 5 与 ArmSoM Sige7 做双盘 NAS，先画哪三条线？](/zh/articles/pi5-sige7-nas-wiring/)
- [友善 NanoPi R5S 加 M.2 SSD，接口、盘长和协议怎样核对？](/zh/articles/friendlyelec-r5s-nvme-length-bus/)
