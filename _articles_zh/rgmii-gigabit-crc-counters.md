---
title: "RK3568 的 RGMII 千兆能连上却丢包，先看哪一端的 CRC？"
description: "从两端计数器增量、速率与方向定位千兆链路错误，再检查网线、PHY 和 MAC 的时钟延迟分工。"
excerpt: "从两端计数器增量、速率与方向定位千兆链路错误，再检查网线、PHY 和 MAC 的时钟延迟分工。"
translation_key: "rgmii-gigabit-crc-counters"
slug: "rgmii-gigabit-crc-counters"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: []
tags: ["RK3568", "RGMII", "Ethernet", "PHY"]
image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image_alt: "Rockchip RGMII 时序资料中的 TXC/TXD 波形示例"
---

RK3568 网口显示 1000 Mb/s 全双工，大文件传输却忽快忽慢。协商速率说明 PHY 与对端建立了链路，持续传输质量要看另一组证据。先比较同一时间段内板端与交换机端新增的错误帧，能避免一开始就调整设备树延迟。

## 把两端计数器对到同一轮流量

在自己的测试网络选一个固定对端。先用 `ip -br link` 找到实际接口名，下面以 `eth0` 为例。先保存一次输出，在两端之间传输一份已知文件或运行既有吞吐测试，再保存一次。记录这段时间的方向、时长和两端协商速率。

```bash
ethtool eth0
ip -s link show dev eth0
ethtool -S eth0 | grep -Ei 'crc|fcs|align|drop|miss|fifo'
```

这些计数项由驱动提供，名称和统计边界会变。没有 `rx_crc_errors` 这一行时，保留完整输出，并查对应 MAC 或 PHY 驱动的定义；不能把缺少条目记成零。断链、重启或重置驱动还可能让计数归零。[Linux 网络统计文档](https://docs.kernel.org/networking/statistics.html)

## 用方向决定下一次更换什么

| 同一轮测试的变化 | 下一步 |
| --- | --- |
| 板端接收 CRC 上升 | 检查对端发送至板端接收的整段路径，换已知良好的短网线及交换机端口重试 |
| 板端发送时，对端接收 FCS 上升 | 保留交换机端口证据；在同一端口换板对比，观察问题跟着板还是跟着线 |
| CRC 稳定，软件丢包或队列溢出上升 | 检查 CPU、接收队列、缓冲区及负载，不急于改时序 |
| 低速稳定、千兆随温度反复出错 | 在固定供电与线缆条件下重复，再核对板级时序和信号质量 |

## 核对 RGMII 延迟由谁提供

![Rockchip RGMII 时序资料中的 TXC/TXD 波形示例](/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp)

把原理图中的 MAC、PHY 和 PCB 时钟走线放在同一张图上。逐向核对 PHY 的 strap/寄存器、Linux `phy-mode` 及 Rockchip MAC 的延迟配置。`rgmii-id`、`rgmii-rxid` 和 `rgmii-txid` 表达 PHY 侧承担的不同延迟，具体实现看驱动。重复加延迟或某一向完全缺失，都值得排查。保留原始值，按当前板型指南做窗口验证，最后再用相同的双向负载和温度条件复测。[Linux PHY 文档](https://docs.kernel.org/networking/phy.html) · [Rockchip RGMII 延迟窗口示例](/zh/articles/066-rockchip-rgmii-delayline/)
