---
title: Sige7 外接 Wi-Fi 7 网卡，为什么 lsusb 只显示 480M？
description: 从无线接口反查 USB 网卡的实际协商速率。用 Sige7 的两种 Host 口做对照，区分 lsusb 的 480M、iw 的无线速率和 iperf3 的 TCP 吞吐量。
excerpt: 从无线接口反查 USB 网卡的实际协商速率。用 Sige7 的两种 Host 口做对照，区分 lsusb 的 480M、iw 的无线速率和 iperf3 的 TCP 吞吐量。
translation_key: sige7-usb-wifi-7-480m-link-speed
slug: sige7-usb-wifi-7-480m-link-speed
lang: zh
date: '2026-12-28'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Linux
- Wi-Fi 7
- USB 3.0
- lsusb
- iperf3
image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image_alt: 从 wlan1 沿设备路径找到 USB 接口 1-2:1.0 和设备 1-2，在设备节点区分 480M 与 5000M。
---

**先核对 `480M` 属于哪一行。** 如果它出现在外接无线网卡对应的 USB 设备上，说明这次连接工作在 USB High-Speed，原始速率为 480 Mbit/s。哪怕无线侧已经连上 Wi-Fi 7，经过这条 USB 链路的单向 TCP 数据也不可能达到 1 Gbit/s。若这个数字属于旁边的蓝牙设备，就还不能判断网卡的速率。

以下以 [ArmSoM Sige7](https://www.armsom.org/sige7)（RK3588）和 Linux 6.1 为排查环境。命令假设外接网卡有适配当前内核的驱动和固件。文中的速率来自规格和换算，脚本在模拟设备目录中验证过，未在 Sige7 上实测特定网卡。

## 先看模组走哪条总线

[Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)列出的板载无线模组是 AP6275P，支持 Wi-Fi 6。接入 USB 无线网卡后，系统可能同时出现两个无线接口。`wlan0` 和 `wlan1` 的编号取决于系统，不能据此确认哪一个是外接网卡。

Rockchip 的清单把两种 Wi-Fi 7 模组放在不同的主机接口下。先看接口和验证范围，再看最高速率。

| 模组 | 总线 | 状态 |
|---|---|---|
| AP6684P | PCIe | SS |
| MWH701S | USB 3.0 | DS |

第 1 页列出 SYN4384 / AP6684P，最高 1200 Mbit/s，SS 表示 SDK 支持。第 2 页列出 MT7925AUN / MWH701S，最高 1785 Mbit/s，DS 仅表示规格书层面的支持。两个数字都是清单中的无线速率。DS 不能证明某个 Linux 镜像已经包含可用驱动。这两行也没有给出 Sige7 的模组替换认证。

## 从无线接口反查 USB 设备

准备好 `usbutils`、`iw`、`iproute2`、Python 3 和 `iperf3`。先记录插入前后的设备差异。若正在通过无线网络远程操作，请先换用串口或独立管理链路。

```bash
uname -r
iw dev
ip -br link
lsusb
lsusb -t
```

[lsusb 的树形输出](https://man7.org/linux/man-pages/man8/lsusb.8.html)里，`root_hub` 表示根集线器。即使看到 `5000M`，也要继续找目标设备所在的行。如果新增了 USB 设备却没有新增无线接口，先查设备 ID、绑定的驱动和固件加载日志，可对照 [Linux Wi-Fi/BT 移植指南](/zh/articles/208-rockchip-linux-wifi-bt/)。此时不要拿板载无线接口代测。

把下面的脚本保存为 `usb_link.py`。它从网卡的 `device` 链接向上查找，遇到第一个 USB 设备就停止。这样可以避开上级集线器的读数。[Linux 6.1 的 USB sysfs 定义](https://github.com/torvalds/linux/blob/v6.1/Documentation/ABI/stable/sysfs-bus-usb)规定 `speed` 的单位是 Mbit/s。

```python
import sys
from pathlib import Path

if len(sys.argv) != 2 or "/" in sys.argv[1]:
    sys.exit("Usage: python3 usb_link.py wlan1")
link = Path("/sys/class/net") / sys.argv[1] / "device"
try:
    start = link.resolve(strict=True)
    for node in (start, *start.parents):
        if not (node / "idVendor").is_file():
            continue
        if "DEVTYPE=usb_device" not in (node / "uevent").read_text().splitlines():
            continue
        def get(key):
            return (node / key).read_text().strip()
        print("netdev", sys.argv[1], "path", start)
        print("USB", node.name, "bus", get("busnum"), "dev", get("devnum"))
        print("ID", get("idVendor") + ":" + get("idProduct"))
        print("speed", get("speed"), "Mbit/s")
        break
    else:
        sys.exit("No USB device found in this interface path")
except OSError as exc:
    sys.exit(str(exc))
```

把 `wlan1` 换成实际接口。用脚本输出的总线号、设备号和厂商/产品 ID 与 `lsusb` 核对。重新插拔后设备号可能会变。

```bash
nic=wlan1
python3 usb_link.py "$nic"
iw dev "$nic" link
ip -4 -br addr show dev "$nic"
```

![从 wlan1 沿设备路径找到 USB 接口 1-2:1.0 和设备 1-2，在设备节点区分 480M 与 5000M。](/assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp)

*路径和接口名均为示例。沿无线接口向上找到的第一个 USB 设备才是读数位置，下面两种速率代表两次可能的协商结果。*

如果脚本提示找不到 USB 设备，检查是否选中了板载无线接口或虚拟接口。`iw` 显示未连接时，仍然可以判断 USB 速率，暂时无法进行无线吞吐测试。

## 用直连对照定位 480M

Sige7 的 Host 接口中有一个 USB 3.0 和一个 USB 2.0。按[板级 USB 说明](/zh/articles/169-rockchip-rk3588-usb/)核对连接路径。用同一张网卡做两轮检查，每次都重新确认接口名和设备 ID。

1. 保留原接法，记录 `speed` 和中间经过的集线器。`480M` 相当于 `480 / 8 = 60 MB/s`，按十进制计算，尚未扣除协议开销。
2. 移除扩展坞、转接头和延长线，把网卡直插 USB 3.0 Host。若变为 `5000M`，原始速率相当于 `625 MB/s`。依次接回中间部件，找出哪一步使速率回落。
3. 直插仍为 `480M` 时，用一只已知能以 5 Gbit/s 工作的设备检查同一端口，再用另一台主机检查网卡。核对网卡成品是否引出了 SuperSpeed 信号，有些驱动或设备模式也会限制连接速率。

## 确认测速流量真的走了外接网卡

[iw 文档](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)中的 `tx bitrate` 表示最近一次发送使用的无线速率。它随信号、信道宽度和调制方式变化。测应用吞吐量时，让局域网内的有线主机运行 `iperf3 -s`。把下面两个示例地址分别换成外接网卡的 IPv4 地址和服务端地址。

```bash
src=192.0.2.20
peer=192.0.2.10
ip -4 route get "$peer" from "$src"
# Check the route and interface before running the next lines.
iperf3 -c "$peer" -B "$src" -t 20
iperf3 -c "$peer" -B "$src" -t 20 -R
```

先单独执行路由查询。返回的 `dev` 必须是刚才核对的无线接口。如果走了有线口、板载 Wi-Fi 或 VPN，先解决路由问题。按 [iperf3 参数说明](https://software.es.net/iperf/invoking.html)，`-B` 绑定源地址，默认从 Sige7 发往服务端，`-R` 反向传输。两次都看接收端的平均速率。

## 怎样判定下一步该查哪里

**USB 已到 5000M，TCP 仍然慢。** 记录相同位置和接入点下的信号、无线速率、服务端有线链路和 CPU 负载。若目标是超过 1 Gbit/s，服务端和接入点之间的千兆口也会成为上限。可继续参照 [USB 性能排查](/zh/articles/159-rockchip-usb-performance/)。

**USB 仍为 480M，测速却超过 480 Mbit/s。** 重新核对 USB 设备号、路由和测速单位。若是同一条 USB 2.0 链路上的单向 TCP 有效数据，结果不应超过总线原始速率。

验收时把接口名、设备 ID、USB 速率、接入点和双向 TCP 结果放在同一行。这样换过集线器或升级镜像后，就能直接对照是哪一层发生变化。

参考资料为 *Rockchip Wi-Fi BT Situation*, Ver2.2 (2026-07-09)，第 1–2 页。第 1 页包含状态说明和 AP6684P 条目，第 2 页包含 MWH701S 条目。
