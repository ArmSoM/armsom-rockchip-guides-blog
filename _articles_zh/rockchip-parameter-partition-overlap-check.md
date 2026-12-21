---
title: Rockchip 分区扩容前，怎样从 parameter.txt 算出重叠的 2 MiB？
description: 给 CM5 定制镜像时，如果只把一个分区从 4 MiB 增至 6 MiB，紧跟着的分区会怎样？用十六进制起点和长度就能在打包前发现问题。
excerpt: 给 CM5 定制镜像时，如果只把一个分区从 4 MiB 增至 6 MiB，紧跟着的分区会怎样？用十六进制起点和长度就能在打包前发现问题。
translation_key: rockchip-parameter-partition-overlap-check
slug: rockchip-parameter-partition-overlap-check
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- GPT
- parameter.txt
- eMMC
image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image_alt: 原分区到 20 MiB 结束，扩容后侵入下一分区 2 MiB。
---

## 读清楚 @ 左右的含义

瑞芯微指南中的 0x2000@0x8000(boot) 表示长度为 0x2000 个扇区，起点是 0x8000。这个格式按每扇区 512 字节计算。换算后起点是 16 MiB，旧分区刚好占到 20 MiB 之前。以下假设下一分区从 0xA000 开始且长度足够。

## 用不包含终点的区间计算

分区扩到 0x3000 个扇区，新终点为 0xB000。实际占用的最后一个扇区是 0xAFFF。与下一分区相交的范围从 0xA000 到 0xAFFF，合计 4096 个扇区。下面的算例只检查相邻边界，不写设备。

```python
size, start, next_start = 0x3000, 0x8000, 0xA000
end = start + size
overlap = max(0, end - next_start)
print(hex(end), overlap * 512 // (1024**2))
# 0xb000 2
```

![原分区到 20 MiB 结束，扩容后侵入下一分区 2 MiB。](/assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp)

*原分区到 20 MiB 结束，扩容后侵入下一分区 2 MiB。*

## 把结果与最终镜像核对

在打包输出中核对 GPT 分区的名称、起点和大小。板上可用 `lsblk -b -o NAME,START,SIZE,PARTLABEL` 检查，先确认各列单位。若布局变化，连同下游分区、对齐、总容量和升级路径一起评审。保留现有数据的备份和恢复镜像。

再做一个边界测试。把示例中的 `next_start` 临时改为 0xB000，重叠量应为零。这条等式只证明两块区域恰好相接，实际迁移还需要核对下一分区的内容和整盘尾部空间。

**所有 Rockchip 地址都乘以 512 吗？**

只对采用此定义的字段这样换算。旧式 parameter 布局可能有额外地址偏移，其他工具也可能直接报告字节。不要把这个例子的地址用作烧写命令。

## 技术资料与延伸阅读

- Rockchip 分区介绍 V1.5.1 · RK-SM-YF-015 · 第 7–8 页
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 硬件文档](https://docs.armsom.org/armsom-cm5)
- [Rockchip 分区完整说明：Parameter、GPT、CMDLINE与烧录地址](/zh/articles/146-rockchip-partition/)
- [Linux · lsblk(8)](https://man7.org/linux/man-pages/man8/lsblk.8.html)
