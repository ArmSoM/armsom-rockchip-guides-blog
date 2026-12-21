---
title: SocketCAN 发端能看到自己的 CAN FD 帧，怎么证明对端也收到了？
description: 在两节点开发台上，用序号串起发端提交、本机回显和对端应用读取三份记录。
excerpt: 在两节点开发台上，用序号串起发端提交、本机回显和对端应用读取三份记录。
translation_key: socketcan-local-echo-peer-reception
slug: socketcan-local-echo-peer-reception
lang: zh
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- SocketCAN
- CAN FD
- Linux
image: /assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp
social_image: /assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp
social_image_alt: 发端记录了三帧，对端日志缺少序号 42；空格表示缺少读回证据。
---

## 两个本地程序也能看到同一帧

在一台 Linux 主机上用两个 CAN_RAW socket，一个发送，另一个监听同一接口。SocketCAN 默认启用本机环回，监听程序可能看到本机发出的帧。发送用的那个 socket 默认不接收自己的消息；这是另一项选项。保存日志时应标明主机、接口和套接字角色。

## BRS 和 ACK 各能证明什么

CAN FD 帧置 BRS 位表示请求在数据阶段切换速率，本地日志里有这个标记，不能确认特定对端收到了该帧。在正常总线模式下，链路 ACK 表明有节点确认该帧，也不能指出目标应用已读取。虚拟 can 接口和控制器内部环回都不能开展两块实板之间的交付验证。

![发端记录了三帧，对端日志缺少序号 42；空格表示缺少读回证据。](/assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp)

*发端记录了三帧，对端日志缺少序号 42；空格表示缺少读回证据。*

```bash
ip -details -statistics link show can0
candump can0
```

## 给每帧加一个测试序号

在隔离的两节点开发台、双方约定的测试 ID 上发送带序号的少量测试帧。例中本地可见 41、42、43，对端应用只记下 41、43，应先调查对端过滤器、接收队列和采集是否完整。保留双方接口状态；时钟未同步时按序号配对，再分析时间。

把监听日志和应用日志分开保存。如果对端的 candump 记录有 42，而对端应用没有 42，优先检查应用的套接字过滤和读取节奏；这两份日志已经把问题缩小到接收端内部。

**接收端说“少了 42 号帧”，第一步对哪两份日志？**

用同一次测试的序号核对接收板上的 candump 与应用日志。如果两处都没有 42，保留“接收端没有观测到”的结论，并检查两处的过滤配置和采集窗口。只有应用漏记时，优先查接收队列和应用读取流程。

## 技术依据与延伸阅读

- [Linux · SocketCAN](https://docs.kernel.org/networking/can.html)
- [linux-can · can-utils](https://github.com/linux-can/can-utils)
- [CSS Electronics · CAN frame and ACK](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial)
- [Rockchip CAN FD：DTS、SocketCAN、BRS 与 TDC 指南](/zh/articles/032-rockchip-can-fd/)
