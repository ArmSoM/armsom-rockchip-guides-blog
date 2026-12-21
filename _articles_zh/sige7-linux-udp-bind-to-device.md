---
title: Sige7 双网口如何让 UDP 只走指定网口？
description: 在 ArmSoM Sige7 上保留 SSH 管理链路，用 SO_BINDTODEVICE 约束一个 Linux UDP 套接字，再用双口抓包和接收端记录验证出口。
excerpt: 在 ArmSoM Sige7 上保留 SSH 管理链路，用 SO_BINDTODEVICE 约束一个 Linux UDP 套接字，再用双口抓包和接收端记录验证出口。
translation_key: sige7-linux-udp-bind-to-device
slug: sige7-linux-udp-bind-to-device
lang: zh
date: '2026-12-21'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Ethernet
- Linux
- UDP
- SO_BINDTODEVICE
image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image_alt: Sige7 的两条以太网链路，eth0 保留 SSH 管理连接，绑定 eth1 的 UDP 报文从 192.0.2.10 发往 192.0.2.20 的 5005 端口。
---

在 Linux 上给发送套接字设置 **`SO_BINDTODEVICE`**，再绑定采集口的本机 IPv4 地址。如果任一步失败，立即停止发送。这样可以把采集程序限制在指定接口上，同时保留管理口的默认路由和 SSH 连接。

## 先把两个网口对上实物

以 [ArmSoM Sige7](https://www.armsom.org/sige7)（RK3588）的两个 2.5GbE 网口为例。一根线接管理网，另一根线直连采集电脑。偶尔会遇到这样的现象：SSH 正常，发送程序也打印了字节数，采集电脑却没有收到报文。要定位问题，需要分别查路由、实际出口和对端收到的内容。

![Sige7 的两条以太网链路，eth0 保留 SSH 管理连接，绑定 eth1 的 UDP 报文从 192.0.2.10 发往 192.0.2.20 的 5005 端口。](/assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp)

*示例拓扑。网口名是示意值，不能根据插座左右位置推断。两端地址仅用于隔离的实验网络。*

以下命令适用于 Linux、iproute2、tcpdump 和带有该套接字选项的 Python 3.8+。假设管理口为 `eth0`，采集口 `eth1` 已配置 `192.0.2.10/24`，接收电脑为 `192.0.2.20/24`。先在板上确认网口名称、链路状态和地址。远程调试时别拔管理网线。

```bash
ip -br link
ip -br -4 addr
ip route get 192.0.2.20
ip route get 192.0.2.20 from 192.0.2.10 oif eth1
```

第一条路由查询显示内核对该目的地址的通常选择。第二条加入源地址并限定输出接口，检查这组条件能否找到路由。预计能看到 `dev eth1`。如果失败，先检查地址、前缀长度和路由规则。指定接口不会自动创建路由。即使两条查询输出相同，接下来的绑定仍有意义，后续路由变化时，程序也不能随意改走管理网。

## 先开接收端，再观察两个出口

在接收电脑上运行下面的程序。它只等一个数据报，30 秒超时。先准备好板上终端，超时后重新运行。

```bash
python3 - <<'PY'
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as rx:
    rx.bind(("192.0.2.20", 5005))
    rx.settimeout(30)
    data, peer = rx.recvfrom(2048)
    print(peer, data)
PY
```

在 Sige7 的两个终端分别运行下面两条命令。只监听发往实验地址和端口的 UDP 报文，测试结束后按 `Ctrl+C` 停止。

```bash
sudo tcpdump -nni eth0 'udp and dst host 192.0.2.20 and dst port 5005'
sudo tcpdump -nni eth1 'udp and dst host 192.0.2.20 and dst port 5005'
```

## 让发送失败时有明确的信号

把下面的脚本保存为板上的 `send.py`。设备选项接收以空字节结尾的接口名，`bind()` 选择本机地址，端口填 0 让内核分配临时源端口。单独绑定源地址不足以限定物理出口。

```python
import socket
import sys

if len(sys.argv) != 2:
    sys.exit("Usage: python3 send.py INTERFACE")

iface = sys.argv[1]
if not (1 <= len(iface) <= 15) or "\0" in iface:
    sys.exit("Invalid interface name")
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as tx:
    tx.setsockopt(socket.SOL_SOCKET, socket.SO_BINDTODEVICE,
                  iface.encode("ascii") + b"\0")
    tx.bind(("192.0.2.10", 0))
    sent = tx.sendto(b"sige7:001", ("192.0.2.20", 5005))
    print(iface, tx.getsockname(), sent)
```

运行 `python3 send.py eth1`。先看发送端打印的源端口，再与接收端打印的地址和端口比对。固定消息 `sige7:001` 是 9 个字节。发送端返回 9 仅说明本机接受了这份数据报。接收端还要读到相同内容，源地址应为 `192.0.2.10`。

## 怎么判断结果

| 观察结果 | 下一步 |
| --- | --- |
| 采集口有匹配报文，管理口没有，接收端内容和源端口一致 | 本次单向发送符合预期。需要双向通信时，另测回包。 |
| 报错 `ENODEV` 或 `EADDRNOTAVAIL` | 核对程序所在网络命名空间能否看到该接口和本机地址。 |
| 报错 `EPERM` 或 `EACCES` | 查看失败的系统调用及服务权限。不要捕获异常后继续走默认路由。 |
| 采集口有报文，对端超时 | 在接收电脑抓同一个端口，核对网线、VLAN、防火墙和监听地址。 |

再做一次反向验证。先确认 `noif999` 这个接口不存在，保持两路抓包，运行 `python3 send.py noif999`。脚本应在发送前报错，两口均不应出现本次测试报文。这个检查能发现“绑定失败后仍然发包”的代码缺陷。

如果应用运行在容器里，路由查询和发送脚本要在同一个网络命名空间执行。容器里的 `eth1` 可能只是一端虚拟接口，仍需在宿主机核对实际网口。

## 技术资料与延伸阅读

- Rockchip Ethernet FAQ · 20240108 · 第 2 页，第 1 节 · SO_BINDTODEVICE
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)
- [用 iperf3 区分双网口的收发方向](/zh/articles/rockchip-gmac-iperf3-tx-rx-signal-quality/)
- Linux · [socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) · [ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html) · [send(2)](https://man7.org/linux/man-pages/man2/send.2.html)
- [Python 3 · socket](https://docs.python.org/3/library/socket.html)
