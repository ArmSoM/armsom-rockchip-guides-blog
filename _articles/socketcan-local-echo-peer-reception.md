---
title: SocketCAN shows my transmitted CAN FD frame. How can I confirm the peer received it?
description: On a two-node bench, correlate sender submission, local echo and peer-application reads with a sequence number.
excerpt: On a two-node bench, correlate sender submission, local echo and peer-application reads with a sequence number.
translation_key: socketcan-local-echo-peer-reception
slug: socketcan-local-echo-peer-reception
lang: en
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
social_image_alt: Three frames appear locally. The peer log has no entry for sequence 42.
---

## Two local sockets can see the same traffic

On one Linux host, one CAN_RAW socket sends while another listens on the interface. Local loopback is normally enabled, so the listener can see locally transmitted frames. Delivery to the sending socket itself is a separate option, off by default. Label each log with its host, interface and socket role.

## Read BRS and ACK at the right layer

BRS requests a data-phase bitrate switch in CAN FD. Seeing that flag locally does not establish reception by a specific peer. In normal bus operation an ACK indicates that a node acknowledged the frame. It does not identify an application that read it. A virtual CAN interface or internal controller loopback cannot validate a physical two-board path.

![Three frames appear locally. The peer log has no entry for sequence 42.](/assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp)

*Three frames appear locally. The peer log has no entry for sequence 42.*

```bash
ip -details -statistics link show can0
candump can0
```

## Match numbered samples

Use an isolated development bench and an agreed test identifier. If the sender sees 41, 42 and 43 while the peer application logs only 41 and 43, inspect its acceptance filters, receive queue and capture completeness. Preserve interface status at both ends. Correlate by sequence first when clocks are not synchronised.

Keep the peer's socket listener and its application log separate. If the listener saw 42 but the application missed it, start with the application's socket filters and read cadence. That observation narrows the gap to the receiving host.

**The receiver reports frame 42 missing. Which logs come first?**

Match the receiver’s candump trace to its application log using sequence numbers from the same run. If both lack 42, record that the receiver did not observe it and check both capture windows and filters. If only the app missed it, start with its queue and read loop.

## Sources and related reading

- [Linux · SocketCAN](https://docs.kernel.org/networking/can.html)
- [linux-can · can-utils](https://github.com/linux-can/can-utils)
- [CSS Electronics · CAN frame and ACK](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial)
- [Rockchip CAN FD: DTS, SocketCAN, BRS and TDC Guide](/articles/032-rockchip-can-fd/)
