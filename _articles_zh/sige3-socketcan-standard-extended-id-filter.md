---
title: Sige3 上用 candump 筛选 123，为什么还会收到扩展帧？
description: 用四帧经典 CAN 报文复现 SocketCAN 过滤误判。比较三种掩码，排除日志丢失帧格式后，再核对 RK3568 控制器的发送记录。
excerpt: 用四帧经典 CAN 报文复现 SocketCAN 过滤误判。比较三种掩码，排除日志丢失帧格式后，再核对 RK3568 控制器的发送记录。
translation_key: sige3-socketcan-standard-extended-id-filter
slug: sige3-socketcan-standard-extended-id-filter
lang: zh
date: '2026-12-26'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- SocketCAN
- can-utils
- CAN
image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image_alt: 四条报文都通过低 11 位过滤，严格的标准帧和扩展帧过滤器各只接收一条数据帧。
---

`candump can0,123:7FF` 能收到 `00000923#C3`，因为掩码 `7FF` 只比较 ID 的低 11 位。若只想看 ID 为 `0x123` 的标准数据帧，用 `123:C00007FF`。同一数值的扩展数据帧要用 `00000123:DFFFFFFF`。先把这两种帧分开记录，才能判断发送格式有没有变化。

以 [ArmSoM Sige3](https://www.armsom.org/sige3)（RK3568B2）为例。下面的实验适用于带 SocketCAN 和 `vcan` 的 Linux 6.1 环境，需安装 iproute2 和 can-utils。只用经典 CAN，在本机即可完成。无需收发器，也不假定镜像已启用物理 CAN 接口。

## 1. 为什么不同的 ID 都能匹配

设网关把标准帧 `123#A1` 当作温度，把扩展帧 `00000123#B2` 当作状态。导出时若把 ID 统一转成十进制再按数值分组，两条记录都会进到 291 这一组。即使总线上的帧完全正确，曲线也会夹杂状态值。日志至少应分别保存接口、数值 ID、标准或扩展格式、RTR 标志和数据。

SocketCAN 的普通正向过滤规则是 `(收到的 can_id & mask) == (过滤值 & mask)`。第三条报文把问题放大了一步。`0x923 = 0x800 + 0x123`，而 `0x923 & 0x7FF = 0x123`。即使原始 ID 数值不同，低 11 位相同也会通过。这一步只决定哪些帧交给监听程序，不会改写帧。

![四条报文都通过低 11 位过滤，严格的标准帧和扩展帧过滤器各只接收一条数据帧。](/assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp)

*按列读图。最左侧是发送内容，底部是各列的过滤 ID。A1 和 B2 的 ID 数值相同，帧格式不同。*

## 2. 用四个终端做一次对照

先在终端 4 新建测试接口。确认 `vcan26` 未被占用，只有下面的命令全部成功、类型确认为 `vcan` 且标志含 `UP` 时才继续。若类型未知，检查内核的 `CONFIG_CAN_VCAN` 和 `CONFIG_CAN_RAW`。可加载的模块可用 `sudo modprobe vcan` 和 `sudo modprobe can_raw` 加载。不要改用现场总线重试。

```bash
uname -r
sudo ip link add dev vcan26 type vcan &&
  sudo ip link set dev vcan26 up &&
  ip -details link show dev vcan26
```

**终端 1、2、3 各运行下面的一行**，保持三个监听器同时运行。`-L` 将日志格式输出到终端，便于保留 ID 的前导零。把三行一起贴到同一个前台终端，第一行就会一直等待。

```bash
candump -L vcan26,123:7FF
candump -L vcan26,123:C00007FF
candump -L vcan26,00000123:DFFFFFFF
```

回到终端 4，顺序发送一轮。三个数据字节用于识别报文，最后的 `R1` 表示请求一个字节的远程帧，不携带数据字节。

```bash
cansend vcan26 '123#A1'
cansend vcan26 '00000123#B2'
cansend vcan26 '00000923#C3'
cansend vcan26 '123#R1'
```

## 3. 预期计数为什么是 4、1、1

| 发送内容 | 收到的终端编号 |
|---|---|
| `123#A1` | 1, 2 |
| `00000123#B2` | 1, 3 |
| `00000923#C3` | 1 |
| `123#R1` | 1 |

这是按掩码计算的预期结果。`CAN_EFF_FLAG` 占 `0x80000000`，区分 29 位扩展格式与 11 位标准格式。`CAN_RTR_FLAG` 占 `0x40000000`，区分远程帧与数据帧。两位合起来是 `0xC0000000`，再按位或上 `0x7FF` 或 `0x1FFFFFFF`，就得到终端 2 和 3 的严格掩码。掩码决定比较哪些位，过滤 ID 决定这些位应取什么值。can-utils 用 3 位和 8 位十六进制字符指定两种格式，去掉前导零会改变含义。

若终端 2 也收到远程帧，先查 RTR 是否参与比较。若终端 3 收到 C3，查是否比较了完整的 29 位 ID。若第一列不足四条，先确认三个监听器已启动且在同一网络命名空间，换一轮新数据复查。用 Ctrl+C 停止监听，只删除本次新建的接口 `sudo ip link del dev vcan26`。

## 4. 何时需要查 RK3568 的发送端

虚拟接口能验证解析与过滤，数据不经过板上的 CAN 控制器。若问题只在实物上出现，先按 [Sige3 硬件文档](https://docs.armsom.org/armsom-sige3) 和实际电路确定控制器、引脚复用及收发器。USB 转 CAN 适配器使用自己的控制器，不能凭主板型号套用片上 CAN 的勘误。

在隔离测试台上，对一次已有的发送操作记录三个证据。发送应用在提交前保存原始 `can_id` 和唯一序号。独立接收端用无 ID 过滤的 `candump -L can0` 保留原始日志。再对比业务程序导出的同一序号。这里的 `can0` 要换成各自已确认的接口。发送板上的本地回显不能代替对端记录。

```bash
ip -details -statistics link show dev can0
ethtool -i can0
ethtool -S can0
```

在发送端对比测试前后的输出。上游 `rockchip_canfd` 驱动可提供 `tx_extended_as_standard_errors`。若计数从 7 到 9，期间没有重启或重置，说明驱动新增了两次相关记录，不能据此推断接收应用丢了两帧。部分 BSP 不提供这个统计项，缺项时要记为未知。

若接收端原始记录是扩展帧，导出后却只剩 `123`，先修日志格式。若发送请求明确为扩展帧，独立接收端却将同一序号记录为标准帧，再核对芯片修订、实际驱动以及第 6 项勘误的适用性。保留两端原始记录，检查中间网关有无重新封装。仅凭 Sige3 型号或一条宽松过滤器的输出无法确认硬件问题。

## 5. 参考资料与下一步

- Rockchip, *RK3568 CAN Errata Notice*, IC-EN-001, V2.0 (2023-08-26)，第 1–2、4、11 页，第 6 节。封面标有 Ver1.0，版本日期按第 2 页修订表。另见[上游公开讨论](https://lists.infradead.org/pipermail/linux-rockchip/2024-September/050807.html)和[驱动统计项](https://github.com/torvalds/linux/blob/master/drivers/net/can/rockchip/rockchip_canfd-ethtool.c)。
- [Linux SocketCAN 过滤规则](https://docs.kernel.org/networking/can.html)和 [can-utils 命令](https://github.com/linux-can/can-utils)。
- [配置 Rockchip CAN](/zh/articles/031-rockchip-can/) · [区分本地回显与对端接收](/zh/articles/socketcan-local-echo-peer-reception/) · [RK3568 控制接口设计](/zh/articles/rk3568-audio-control-interfaces-hardware/)
