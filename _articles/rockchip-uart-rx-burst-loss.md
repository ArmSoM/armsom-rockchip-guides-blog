---
title: Rockchip UART drops bytes at high speed. Is it a short read, delay or overrun?
description: When a Forge1 gateway receives half a frame, keep the next read too. One return length rarely tells you whether anything was lost.
excerpt: When a Forge1 gateway receives half a frame, keep the next read too. One return length rarely tells you whether anything was lost.
translation_key: rockchip-uart-rx-burst-loss
slug: rockchip-uart-rx-burst-loss
lang: en
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Forge1
tags:
- UART
- 8N1
- FIFO
image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image_alt: Two short reads reconstruct one continuous sequence.
---

## Number the test frames

Use an idle data port. Send fixed frames with a sequence number, length and checksum. Compare the sender log, an RX pin capture and the raw bytes before parsing. Carry an incomplete tail into the next read and frame by protocol length. Exclude other readers on that port.

## Estimate arrivals during a stall

Continuous 8N1 costs ten bits per byte. At 1.5 Mbaud, a logging pause of 20 ms allows about 3,000 bytes to arrive. Hardware and software queues share that load. It does not specify the required FIFO depth. In the example both reads together contain all five numbers.

```text
8N1         1 + 8 + 1 = 10 bit
115200      11520 B/s × 0.020 s = 230.4 B
1500000    150000 B/s × 0.020 s = 3000 B

TX          40  41  42  43  44
RX          40  41  42  43  44
read #1     40  41
read #2             42  43  44
```

![Two short reads reconstruct one continuous sequence.](/assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp)

*Two short reads reconstruct one continuous sequence.*

## Find the first gap

If the gap exists at RX, inspect the sender and link. If only the raw log has gaps, compare driver overrun counters before and after the run and check for competing readers. If the raw log is intact, replay it with different frame splits.

If the driver exposes counters, save `/proc/tty/driver/serial` before and after a run. Compare changes in rx, oe and fe for the same port. Missing fields cannot establish zero errors. Keep the trace and raw log.

**Does success at lower speed prove a buffer problem?**

Slowing down changes electrical margins too. Restore the rate, move disk writes off the read thread and compare gaps and worst-case read intervals.

## References and further reading

- Rockchip · UART FAQ V1.0.0 · RK-PC-YF-164 · pp. 10–13
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Hardware documentation](https://docs.armsom.org/armsom-forge1)
- [Rockchip UART FAQ: Baud Rate, Pins, Interrupts, DMA and Boot Diagnostics](/articles/156-rockchip-uart-faq/)
- [Linux · termios(3)](https://man7.org/linux/man-pages/man3/termios.3.html)
