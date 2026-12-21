---
title: 双网口测速怎么区分收发？用 iperf3 排查 Rockchip GMAC
description: 在 Sige5 或 Sige7 上测两个网口，先确认流量实际走哪条路。让板卡始终作为 iperf3 客户端，只切换反向参数，记录两次独立的单向负载。
excerpt: 在 Sige5 或 Sige7 上测两个网口，先确认流量实际走哪条路。让板卡始终作为 iperf3 客户端，只切换反向参数，记录两次独立的单向负载。
translation_key: rockchip-gmac-iperf3-tx-rx-signal-quality
slug: rockchip-gmac-iperf3-tx-rx-signal-quality
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
- Sige7
tags:
- GMAC
- iperf3
- RGMII
image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image_alt: 箭头表示主要数据方向，信号质量另行测量。
---

## 从网线查回控制器

一次只接一个待测口，固定对端、线材和交换机路径。查到对端的路由、设备名、协商速率和驱动，替换示例地址与 `eth0`。按原理图区分 SoC GMAC 外接 RGMII PHY 和独立网卡，后者不能直接沿用前者的信号测点。

```bash
ip route get 192.0.2.10
ethtool -i eth0
ethtool eth0
ip -s link show dev eth0
```

## 哪个方向在发数据

先在电脑启动服务端。板卡普通模式发送主要负载，加 `-R` 后板卡接收。每轮前后记录板端和对端的包数、错误与丢弃增量。TCP 确认包仍会反向流动，两个方向的字节计数都会变化。

**PC**

```bash
iperf3 -s
```

**ArmSoM**

```bash
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30 -R
ip -s link show dev eth0
```

![箭头表示主要数据方向，信号质量另行测量。](/assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp)

*箭头表示主要数据方向，信号质量另行测量。*

## 从性能差异定位到下一次测量

如果只有板端发送慢，换一根已知良好的线，再检查发送端 CPU、对端接收计数和队列。确认是 RGMII 后，板端向 PHY 方向关注 TXC/TXD，反方向看 RXC/RXD。先把异常稳定复现，再安排对应 PHY 的电气测试。

例如，普通模式和反向模式都走 eth1，而你记录的是 `eth0` 的计数器。此时即使吞吐曲线很平，零丢包记录也说明不了目标端口的情况。用路由输出中的 dev 字段核对端口，再用 src 字段核对本机地址。

**吞吐达标能否判定信号质量合格？**

吞吐只能反映该负载和网络条件下的表现。信号质量验收还需要对应速率、PHY 测试模式、夹具和仪器记录。

## 技术资料与延伸阅读

- Rockchip Developer Guide GMAC Ethernet SQ Test V1.0.0 · RK-KF-YF-130 · 第 4–5, 9–12 页
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 硬件文档](https://docs.armsom.org/armsom-sige5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)
- [Rockchip Linux GMAC 完整调试指南：PHY、MAC 地址、PTP 与收发故障](/zh/articles/063-rockchip-linux-gmac/)
- [ESnet · iperf3](https://software.es.net/iperf/invoking.html)
