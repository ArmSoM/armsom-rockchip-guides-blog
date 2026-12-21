---
title: Rockchip UART 高速接收丢字节，怎样区分短读、延迟和溢出？
description: Forge1 网关收到半帧数据时，先保留下一次读取的内容。只看单次返回长度，很容易把正常分段误判成丢包。
excerpt: Forge1 网关收到半帧数据时，先保留下一次读取的内容。只看单次返回长度，很容易把正常分段误判成丢包。
translation_key: rockchip-uart-rx-burst-loss
slug: rockchip-uart-rx-burst-loss
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Forge1
tags:
- UART
- 8N1
- FIFO
image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image_alt: 同一段连续数据分两次送达，拼接后才能判断有没有丢字节。
---

## 给测试帧加上序号

在空闲业务口发送带递增序号、长度和校验值的固定帧。同时记录发送端、板端 RX 引脚和应用解析前的原始字节流。接收程序应保留上次未拼完的尾部，按协议长度组帧。测试时关掉同一端口上的第二个读者。

## 算一算线程暂停时能来多少字节

假定 8N1 连续发送，每字节占 10 位。若写日志让读取线程停顿 20 毫秒，1.5 Mbaud 下就有约 3000 字节到达。它们分布在硬件和软件缓冲区，不能据此直接指定 FIFO 深度。下面两次读取拼起来，五个序号一个也没少。

```text
8N1         1 + 8 + 1 = 10 bit
115200      11520 B/s × 0.020 s = 230.4 B
1500000    150000 B/s × 0.020 s = 3000 B

TX          40  41  42  43  44
RX          40  41  42  43  44
read #1     40  41
read #2             42  43  44
```

![同一段连续数据分两次送达，拼接后才能判断有没有丢字节。](/assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp)

*同一段连续数据分两次送达，拼接后才能判断有没有丢字节。*

## 按第一次出现缺口的位置排查

RX 波形已缺帧，查发送端和链路。引脚数据完整、应用原始记录缺字节，比较同一轮测试前后的串口溢出计数，并检查是否有进程抢读。原始记录完整但解析失败，重放记录，故意把一帧切在不同位置。

在驱动提供统计信息的系统上，同一轮收发前后分别保存 `/proc/tty/driver/serial`。找到目标端口，比较 rx、oe、fe 的增量。若没有这些字段，保留波形和原始日志，缺少计数不能当作零错误。

**降低波特率就不丢了，能确定是缓存太小吗？**

降速也改变了信号余量。恢复原速，把同步写盘移出读线程，再用相同负载比较序号缺口和最长读取间隔。

## 技术资料与延伸阅读

- Rockchip UART FAQ 排查指南 V1.0.0 · RK-PC-YF-164 · 第 10–13 页
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 硬件文档](https://docs.armsom.org/armsom-forge1)
- [Rockchip UART FAQ：波特率、引脚、中断、DMA 与启动排查](/zh/articles/156-rockchip-uart-faq/)
- [Linux · termios(3)](https://man7.org/linux/man-pages/man3/termios.3.html)
