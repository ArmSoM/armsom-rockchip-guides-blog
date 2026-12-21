---
title: SGMII 和 1000BASE-X 配错，为什么还能偶尔 ping 通？
description: 从 MAC、PCS 和外部 PHY 两端核对带内状态，找出数据能通过而链路状态解释错误的情况。
excerpt: 从 MAC、PCS 和外部 PHY 两端核对带内状态，找出数据能通过而链路状态解释错误的情况。
translation_key: sgmii-1000base-x-inband-status
slug: sgmii-1000base-x-inband-status
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SGMII
- 1000BASE-X
- PCS
image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image_alt: SGMII 与 1000BASE-X 可共享串行速率，但带内控制字含义不同
---

## 先把哪一段链路画清楚

开发板的网口可能由 SoC MAC、串行 PCS、外部 PHY 和网线组成。先从原理图标出被排查的串行段。两种千兆模式都可能采用 1.25 GBd 和 8b/10b 编码；外侧铜口显示 1 Gb/s，不能单独确定内侧配置。

## 对照两端如何读控制字

SGMII 会利用带内控制字从 PHY 向 MAC 报告链路、速率和双工等状态。1000BASE-X 的协商字段有不同含义，包括双工和暂停能力。两端解释不同时，部分流量仍可能通过，但状态和流控可能不一致。一次 ping 只验证了那次小包交换。

```bash
ip -br link
ethtool eth0
ip -s link show dev eth0
```

![SGMII 与 1000BASE-X 可共享串行速率，但带内控制字含义不同](/assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp)

## 如何留下能复核的结果

记录两端硬件型号、接口模式、是否使用带内状态，以及对端协商结果。在已支持的测试条件下比对链路切换前后的 MAC/PHY 状态与收发计数。如果只有网口的 ethtool 输出，应明确它展示的是哪个端口，将内部 PCS 配置留待检查。

若驱动支持 `ethtool -S eth0`，可在一次已知的链路切换前后各保存一份计数，再比较增量。计数器命名因驱动而异；查明它统计的是 MAC、PCS 还是 PHY，再解释错误发生的位置。

## 技术依据与延伸阅读

- [Linux · PHY Abstraction Layer](https://docs.kernel.org/networking/phy.html)
- [Linux · phylink](https://docs.kernel.org/networking/sfp-phylink.html)
- [Rockchip GMAC 模式配置大全：RGMII、RMII、SGMII 与 QSGMII](/zh/articles/065-rockchip-gmac-mode-configuration/)
