---
title: Linux SPI 读芯片 ID 总是 0xFF，片选在第几个时钟释放？
description: 在 Sige7 上接入 SPI 传感器，发出的命令正确，读回却全是 1。用一次固定寄存器读取，把片选时序和采样问题分开检查。
excerpt: 在 Sige7 上接入 SPI 传感器，发出的命令正确，读回却全是 1。用一次固定寄存器读取，把片选时序和采样问题分开检查。
translation_key: linux-spidev-register-read-cs-gap
slug: linux-spidev-register-read-cs-gap
lang: zh
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
- CM5
tags:
- SPI
- spidev
- CS
image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image_alt: 命令与响应跨过第八个时钟时，片选应持续有效。
---

## 先按器件手册画出读操作时序

假设手册规定低电平选中，先发一字节读命令，再接收一字节 ID，中间无需空时钟。把逻辑分析仪接到 CS、SCLK、MOSI、MISO，触发设为 CS 下降沿。正常情况下，16 个时钟都落在同一段低电平内。具体读指令、模式和空周期以器件手册为准。

## 让两段传输共用一次片选

Linux spidev 分别调用 `write()` 和 `read()` 时，两次操作之间会释放片选。有些芯片会把这当成指令结束。下面的函数假定文件描述符已设置正确的模式、速率和 8 位字长。把两个传输放进 `SPI_IOC_MESSAGE(2)`，并让 `cs_change` 保持为零。

```c
#include <linux/spi/spidev.h>
#include <stdint.h>
#include <sys/ioctl.h>

int read_id(int fd, uint8_t cmd, uint8_t *id)
{
    struct spi_ioc_transfer x[2] = {0};
    x[0].tx_buf = (uintptr_t)&cmd;
    x[0].len = 1;
    x[1].rx_buf = (uintptr_t)id;
    x[1].len = 1;
    int n = ioctl(fd, SPI_IOC_MESSAGE(2), x);
    return n == 2 ? 0 : -1;
}
```

![命令与响应跨过第八个时钟时，片选应持续有效。](/assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp)

*命令与响应跨过第八个时钟时，片选应持续有效。*

## 对照第 8 和第 9 个时钟

在同一频率下比较两次波形。若 CS 的短高脉冲消失且 ID 恢复，保留波形供回归测试。若 CS 连续而 MISO 始终为高，核对供电、选中的器件和读位定义。只有降速才恢复时，再看采样沿到数据稳定之间的余量。

如果器件还要求 8 个空时钟，就在两段之间增加一个发送填充值的传输，并改用 `SPI_IOC_MESSAGE(3)`。填充值由器件协议决定。此时整个片选区间应有 24 个时钟，成功返回值也要改为 3。

**调用返回 2 就表示读对了吗？**

它只说明传输了两个字节。让上层把读值与手册中固定的 ID 位比较，并按掩码忽略允许变化的版本位。

## 技术资料与延伸阅读

- Rockchip Linux SPI V3.8.0 · RK-KF-YF-020 · 第 6、9–10、18 页
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 硬件文档](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 硬件文档](https://docs.armsom.org/armsom-cm5)
- [Rockchip Linux SPI 开发指南：主从模式、设备驱动与性能调试](/zh/articles/144-rockchip-linux-spi/)
- [Linux · SPI userspace API](https://docs.kernel.org/spi/spidev.html)
