---
title: RK3576 answers the UART after shutdown. Why does it stay asleep?
description: For a Sige5 or CM5 design, identify the receiver first. Low-power firmware can reply to a status request while the application CPU stays asleep.
excerpt: For a Sige5 or CM5 design, identify the receiver first. Low-power firmware can reply to a status request while the application CPU stays asleep.
translation_key: rk3576-uboot-uart-wakeup-ack
slug: rk3576-uboot-uart-wakeup-ack
lang: en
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
social_image_alt: Read reception, acknowledgement and wake action separately.
---

## Identify the waiting state

Capture a cold boot. Distinguish a complete power cut, a wait in U-Boot and Linux suspend. The RK3576 example covers Linux 6.1 or Android 14 with matching MCU firmware, BL31 and U-Boot changes. Check the BSP branch and patches before editing the serial configuration.

## Follow power to the receiver

Trace the selected UART0 or UART1 pads to the connector. Check their supply in the waiting state. The reference retains PMUIO for GPIO0 by default. Also verify `SYS_SRAM` on `VDD_LOGIC_S0` and the 24 MHz clock associated with `OSC_1V8`. A successful console session covers normal power only.

```bash
grep -nEi 'MCU Version|cmdsize|acksize|wakeup\?|mmc' boot-uart.log
```

```text
index:0   cmdsize:10   acksize:8    wakeup? no
index:1   cmdsize:8    acksize:10   wakeup? yes
```

![Read reception, acknowledgement and wake action separately.](/assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp)

*Read reception, acknowledgement and wake action separately.*

## Compare two known commands

Send a defined query and then a wake frame at the same baud rate on the same port. Match `cmdsize`, `acksize` and `wakeup?` to each command index. A reply with no for the query illustrates separate reply and wake policies. Look for yes on the wake rule and then for the boot log.

In the illustrated table the second rule expects eight bytes. A terminal sending eight ASCII characters plus CR and LF puts ten on the wire. Inspect the frame ending in hex. The boot-time rule dump confirms configuration only. Use replies and subsequent logs to check reception.

**The frame matches but eMMC stalls. What next?**

Save the first storage error. Check power to storage during resume and `RKPM_SLP_FROM_UBOOT` for the selected sleep mode before changing UART settings.

## References and further reading

- Rockchip Developer Guide U-Boot Wakeup V1.0.3 · RK-KF-YF-E07 · pp. 2–5, 10–11, 16–17
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardware documentation](https://docs.armsom.org/armsom-sige5)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardware documentation](https://docs.armsom.org/armsom-cm5)
- [RK3576 System Suspend: Power Modes, DTS and Wake-up](/articles/153-rockchip-rk3576-suspend/)
