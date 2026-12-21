---
title: UART receives but TX stays idle. Check RTS, CTS and Linux flow control
description: A Sige3 application queues data yet nothing leaves TX. Check whether the peer grants permission to send before changing the driver.
excerpt: A Sige3 application queues data yet nothing leaves TX. Check whether the peer grants permission to send before changing the driver.
translation_key: rockchip-uart-tx-rts-cts-stall
slug: rockchip-uart-tx-rts-cts-stall
lang: en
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
social_image_alt: Cross the handshake lines to grant each side permission to transmit.
---

## Trace the wires

Connect local TX to remote RX and local CTS to remote RTS. Check the reverse paths, common ground and logic levels. A two-wire module cannot supply CTS feedback. Match both endpoints to the actual protocol. Avoid forcing handshake pins to a supply rail.

## Check pin mux and software separately

The device tree routes RTS and CTS. The application enables hardware flow control with termios `CRTSCTS`. Replace `/dev/ttyS4` with a data port free of console traffic. Inspect `stty` after application startup. The `crtscts` flag is enabled unless prefixed with a minus sign.

```bash
dev=/dev/ttyS4
stty -F "$dev" -a
cat /proc/cmdline
cat /proc/tty/driver/serial
```

![Cross the handshake lines to grant each side permission to transmit.](/assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp)

*Cross the handshake lines to grant each side permission to transmit.*

## Watch the first bytes after release

Ask a capable peer to pause and resume reception. Capture CTS and TX. In the guide’s active-low example, a byte in flight may finish before TX pauses. If TX stays idle after permission returns, check queued bytes, pin group and level shifter direction.

Opening a serial port can change control lines. If a line resets the module, inspect settings inside the running application and avoid opening the port again from a second process.

**Why does restarting change the setting?**

An application can rewrite termios on open. Read it back after configuration. The examples cover Linux 4.4 and 4.19, so check names against your BSP.

## References and further reading

- Rockchip · UART Developer Guide V1.3.0 · RK-KF-YF-088 · pp. 4, 7, 12–13
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Hardware documentation](https://docs.armsom.org/armsom-sige3)
- [Rockchip Linux UART: Serial Ports, Console, DMA and Flow Control](/articles/155-rockchip-linux-uart/)
- [Linux · CRTSCTS](https://man7.org/linux/man-pages/man3/termios.3.html)
