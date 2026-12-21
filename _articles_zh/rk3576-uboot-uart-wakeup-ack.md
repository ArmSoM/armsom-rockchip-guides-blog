---
title: RK3576 关机后串口有应答，为什么没有开机？
description: 给 Sige5 或 CM5 项目设计串口开机功能时，先弄清是谁在接收数据。低功耗固件可以回复查询命令，同时让主 CPU 继续等待。
excerpt: 给 Sige5 或 CM5 项目设计串口开机功能时，先弄清是谁在接收数据。低功耗固件可以回复查询命令，同时让主 CPU 继续等待。
translation_key: rk3576-uboot-uart-wakeup-ack
slug: rk3576-uboot-uart-wakeup-ack
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: linux
products:
- Sige5
- CM5
tags:
- RK3576
- U-Boot
- UART
image: /assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp
social_image: /assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp
social_image_alt: 按接收、应答、唤醒三个环节读串口日志。
---

## 先识别等待状态

从冷启动开始录启动日志。区分完全断电、U-Boot 进入等待和 Linux 休眠。指南的 RK3576 方案针对 Linux 6.1 或 Android 14，涉及配套的 MCU 固件、BL31 和 U-Boot。先向 BSP 维护者核对分支与补丁，再查串口配置。

## 沿接收路径检查供电

从 UART0 或 UART1 的实际复用引脚查到连接器，核对等待状态下对应 IO 域是否保电。该参考方案默认保留 GPIO0 所在的 PMUIO，还要检查 `VDD_LOGIC_S0` 供电的 `SYS_SRAM` 和 `OSC_1V8` 对应的 24 MHz 时钟。运行时能收发，只验证了正常供电时的路径。

```bash
grep -nEi 'MCU Version|cmdsize|acksize|wakeup\?|mmc' boot-uart.log
```

```text
index:0   cmdsize:10   acksize:8    wakeup? no
index:1   cmdsize:8    acksize:10   wakeup? yes
```

![按接收、应答、唤醒三个环节读串口日志。](/assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp)

*按接收、应答、唤醒三个环节读串口日志。*

## 用两条命令对照

在同一接口、同一波特率下，先发已定义的查询帧，再发唤醒帧。按命令序号核对 `cmdsize`、`acksize` 和 `wakeup?` 标记。查询帧有应答且标为 no，说明应答和唤醒可分别配置。唤醒帧应命中标为 yes 的规则，随后查找启动日志。

以图中的两条规则为例，第二条接收 8 个字节。若串口工具发送 8 个 ASCII 字符时自动追加 CR 和 LF，线上实际出现 10 个字节。先用十六进制视图核对帧尾。启动时打印出的规则表只说明固件加载了配置，是否收到了帧还要看应答和后续日志。

**匹配成功，却卡在 eMMC 怎么查？**

保留第一个读盘错误，检查恢复阶段的存储供电和当前休眠模式的 `RKPM_SLP_FROM_UBOOT` 配置，再决定是否继续查串口。

## 技术资料与延伸阅读

- Rockchip Developer Guide U-Boot Wakeup V1.0.3 · RK-KF-YF-E07 · 第 2–5, 10–11, 16–17 页
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 硬件文档](https://docs.armsom.org/armsom-sige5)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 硬件文档](https://docs.armsom.org/armsom-cm5)
- [RK3576 系统待机配置指南：电源模式、DTS 与唤醒](/zh/articles/153-rockchip-rk3576-suspend/)
