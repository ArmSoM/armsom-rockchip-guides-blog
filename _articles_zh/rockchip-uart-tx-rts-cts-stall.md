---
title: UART 能接收却发不出去，检查 RTS、CTS 和 Linux 流控
description: Sige3 接入串口模块后，应用把数据写入队列，TX 却一直空闲。先确认对端是否给了发送许可，再决定要不要改驱动。
excerpt: Sige3 接入串口模块后，应用把数据写入队列，TX 却一直空闲。先确认对端是否给了发送许可，再决定要不要改驱动。
translation_key: rockchip-uart-tx-rts-cts-stall
slug: rockchip-uart-tx-rts-cts-stall
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- UART
- RTS
- CTS
image: /assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp
social_image_alt: 双向通信要交叉连接请求与许可线。
---

## 从模块的接口表开始

把双方的信号方向标在接线图上。本端 TX 接对端 RX，本端 CTS 接对端 RTS，反向也要接好。核对逻辑电平和共地。只有 TX、RX 的模块无法提供 CTS 反馈，需要按两端协议配置。不要用短接电源的办法模拟握手。

## 引脚复用与软件开关分别检查

设备树选中了 RTS 和 CTS，引脚才有对应功能。应用还要通过 termios 配置 `CRTSCTS`。将示例中的 `/dev/ttyS4` 换成实际业务口，确认没有被控制台占用。在应用完成初始化后查看 `stty` 输出，`crtscts` 表示开启，前面有减号表示关闭。

```bash
dev=/dev/ttyS4
stty -F "$dev" -a
cat /proc/cmdline
cat /proc/tty/driver/serial
```

![双向通信要交叉连接请求与许可线。](/assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp)

*双向通信要交叉连接请求与许可线。*

## 观察许可恢复后的第一段数据

用支持硬件流控的对端暂停再恢复接收，记录 CTS、TX 波形。指南示例以低电平表示允许发送。已有字节可能发完再停。许可恢复后仍无新数据，检查发送队列、实际引脚组以及电平转换器方向。

有些串口设备在打开端口时会改变控制线状态。若模块会随控制线动作复位，优先让现有应用读取自身配置，避免用第二个程序再次打开端口。

**重启应用后设置为什么又变了？**

程序每次打开端口都可能重写参数。在配置调用后读回 termios，并对照程序退出时的端口状态。指南示例来自 Linux 4.4 和 4.19，当前设备树名称可能不同。

## 技术资料与延伸阅读

- Rockchip UART 开发指南 V1.3.0 · RK-KF-YF-088 · 第 4、7、12–13 页
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 硬件文档](https://docs.armsom.org/armsom-sige3)
- [Rockchip Linux UART 开发指南：普通串口、控制台、DMA 与流控](/zh/articles/155-rockchip-linux-uart/)
- [Linux · CRTSCTS](https://man7.org/linux/man-pages/man3/termios.3.html)
