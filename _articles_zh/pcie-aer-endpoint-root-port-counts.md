---
title: Rockchip PCIe 排查：根端口与端点的 AER 计数能相加吗？
description: 比较两个时间点、两个设备各自的增量，判断错误由哪一级报告。
excerpt: 比较两个时间点、两个设备各自的增量，判断错误由哪一级报告。
translation_key: pcie-aer-endpoint-root-port-counts
slug: pcie-aer-endpoint-root-port-counts
lang: zh
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- PCIe
- AER
- Linux
image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image_alt: 同一观测区间内两个位置都增加 3，二者可能包含同一份错误报告。
---

## 保存链路拓扑

用 lspci -t 找到受测端点和上游根端口，记录各自的 PCI 地址。如果端口下还有交换芯片或其他设备，也标在记录里。Linux 公开 AER 统计时，设备级 aer_dev_correctable 与根端口的 aer_rootport_total_err_cor 观察的是不同对象。

## 读懂两行计数

例如端点报告的可纠正 Receiver Error 从 2 变 5，根端口收到的可纠正错误消息从 8 变 11。各自的差值都是 3。下游报告的事件也可能计入上游接收的消息；把两个 3 相加成“6 次独立故障”缺少依据。这些数也不能直接换算成丢包率。

![同一观测区间内两个位置都增加 3，二者可能包含同一份错误报告。](/assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp)

*同一观测区间内两个位置都增加 3，二者可能包含同一份错误报告。*

```bash
lspci -t
ep=/sys/bus/pci/devices/0000:01:00.0
rp=/sys/bus/pci/devices/0000:00:01.0
cat "$ep/aer_dev_correctable"
cat "$rp/aer_rootport_total_err_cor"
```

## 如何缩小故障范围

在同次启动上用相同长度的空闲区间和业务区间采样。保存计数名称、地址、链路速率与宽度、同一时间段的内核日志。只有根端口增长时，先核对其下所有设备和报告来源。内核未暴露文件时记为未知，避免将缺失读数填为零。

复盘时保留每一种错误名称，不要把 Receiver Error 的变化与端口下全部可纠正错误的合计直接比较为“漏报数”。它们的分子和统计范围不同。

**同一根端口下面挂两块设备，只压测哪一块才容易定位？**

先保持两个端点都空闲，记录一次基线。随后只让端点 A 工作，再只让 B 工作；每一段都同时保存根端口和两个端点的起止读数。若只有 A 的区间重复出现增量，再检查 A 所在的链路与日志。

## 技术依据与延伸阅读

- [Linux · PCIe AER](https://docs.kernel.org/PCI/pcieaer-howto.html)
- [Linux · AER counter ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-bus-pci-devices-aer_stats)
- [Rockchip PCIe 性能指南：DMA、BAR、中断、NVMe 测试与总线调优](/zh/articles/111-rockchip-pcie-performance/)
