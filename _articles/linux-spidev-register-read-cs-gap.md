---
title: Linux SPI reads 0xFF instead of the chip ID. When does CS rise?
description: A sensor on a Sige7 can see the right command and still return all ones. Read a fixed ID to separate a broken transaction from a sampling problem.
excerpt: A sensor on a Sige7 can see the right command and still return all ones. Read a fixed ID to separate a broken transaction from a sampling problem.
translation_key: linux-spidev-register-read-cs-gap
slug: linux-spidev-register-read-cs-gap
lang: en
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
social_image_alt: CS stays active across the boundary between the command and the reply.
---

## Sketch the transaction first

Assume the sensor needs an active-low select, one command byte and one reply byte with no dummy clocks. Capture CS, SCLK, MOSI and MISO, triggering on falling CS. Expect all 16 clocks inside one low interval. Check the actual opcode, mode and dummy cycles in the sensor datasheet.

## Keep both transfers under one select

Linux spidev releases CS between separate `write()` and `read()` calls. Some sensors then discard the command. This function assumes an open descriptor configured for the correct speed, mode and eight-bit words. It groups two transfers in `SPI_IOC_MESSAGE(2)` with `cs_change` left at zero.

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

![CS stays active across the boundary between the command and the reply.](/assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp)

*CS stays active across the boundary between the command and the reply.*

## Look between clocks eight and nine

Compare traces at the same speed. If the high pulse disappears and the ID matches, save the trace as a regression reference. If MISO stays high, check power, chip selection and the read bit. If slowing down helps, measure data stability around the sample edge.

If the part needs eight dummy clocks, insert a transfer that sends the specified filler byte and use `SPI_IOC_MESSAGE(3)`. Expect 24 clocks under CS and update the success check to three bytes.

**Does a return value of two confirm the ID?**

It counts bytes transferred. Compare the fixed ID bits against the datasheet and mask any revision bits allowed to vary.

## References and further reading

- Rockchip · Linux SPI V3.8.0 · RK-KF-YF-020 · pp. 6, 9–10, 18
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardware documentation](https://docs.armsom.org/armsom-cm5)
- [Rockchip Linux SPI Developer Guide: Master/Slave, Drivers and Performance](/articles/144-rockchip-linux-spi/)
- [Linux · SPI userspace API](https://docs.kernel.org/spi/spidev.html)
