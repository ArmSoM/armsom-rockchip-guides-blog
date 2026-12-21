---
title: 同一颗 I²C 芯片为何出现在不同总线上？从 sysfs 还原载板多路复用器
description: 从 Linux 的 channel 和 mux_device 链接确认外设接在哪条物理支路。
excerpt: 从 Linux 的 channel 和 mux_device 链接确认外设接在哪条物理支路。
translation_key: som-i2c-mux-logical-bus-map
slug: som-i2c-mux-logical-bus-map
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- sysfs
- SoM
image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp
social_image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map-share.webp
social_image_alt: 父 I²C 总线、0x71 复用器与逻辑子适配器的对应关系
---

核心板载板上的两只传感器可以使用同一个地址。若它们位于多路复用器的不同隔离支路，Linux 会为各支路建立逻辑适配器。换镜像后，记录中的总线号可能变了，排线却没有动。

## 先读父总线及通道

在示例中，7-0071 表示父适配器 7 上地址 0x71 的器件。查看其 channel-1 链接，目标末端若是 i2c-73，就表示当前镜像把通道 1 分配为适配器 73。这些编号用于演示，应换成自己板上的值。

```bash
cd /sys/bus/i2c/devices
readlink -f 7-0071/channel-1
readlink -f i2c-73/mux_device
ls -d 73-0048
```

![父 I²C 总线、0x71 复用器与逻辑子适配器的对应关系](/assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp)

## 从子适配器反向确认

子适配器的 mux_device 应指回同一个多路复用器。再查看被内核枚举的子器件，如 73-0048。目录缺失可能是设备尚未被描述或绑定；仅凭目录缺失无法确认总线上没有硬件。

换版时可写成“连接器 Jx → 复用器 0x71 的通道 1 → 器件 0x48”。下一版即使从 i2c-73 变成 i2c-82，仍可沿同一条物理路径找到它；Jx 应换成原理图上的实际标号。

## 把记录写成可复查的路径

记录板号、父控制器、复用器地址、通道编号、连接器和外设地址。两只 0x48 若在同一电气段仍会冲突。已有驱动管理通道时，优先读内核拓扑，避免手动切通道或无差别扫描干扰在用器件。

## 技术资料与延伸阅读

- [Linux kernel · I²C Sysfs](https://docs.kernel.org/i2c/i2c-sysfs.html)
- [Rockchip I2C 完整指南：控制器流程、时序、DTS 与 NACK/超时排障](/zh/articles/071-rockchip-i2c/)
