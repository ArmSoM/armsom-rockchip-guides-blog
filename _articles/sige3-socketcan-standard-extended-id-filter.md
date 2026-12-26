---
title: Why does candump match extended frames when I filter for 123 on Sige3?
description: Use four Classical CAN frames to check three SocketCAN masks. Find out where a frame format disappears before investigating the RK3568 transmitter.
excerpt: Use four Classical CAN frames to check three SocketCAN masks. Find out where a frame format disappears before investigating the RK3568 transmitter.
translation_key: sige3-socketcan-standard-extended-id-filter
slug: sige3-socketcan-standard-extended-id-filter
lang: en
date: '2026-12-26'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- SocketCAN
- can-utils
- CAN
image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image_alt: All four frames match the low 11 bits. Each exact filter accepts just one data frame, standard or extended.
---

`candump can0,123:7FF` accepts `00000923#C3` because `7FF` checks only the lowest 11 ID bits. To select standard data frames with ID `0x123`, use `123:C00007FF`. For extended data frames with that same numeric ID, use `00000123:DFFFFFFF`. Capture the two formats separately before deciding that something changed in transit.

This exercise uses [ArmSoM Sige3](https://www.armsom.org/sige3) (RK3568B2) as an example. It targets Linux 6.1 with SocketCAN, `vcan`, iproute2 and can-utils. All four inputs are Classical CAN frames. The virtual test runs locally without a transceiver or an enabled physical CAN port.

## 1. How two identifiers end up in one channel

Suppose a gateway maps the standard frame `123#A1` to temperature and the extended frame `00000123#B2` to device status. If a CSV exporter groups messages by decimal ID alone, both land in channel 291. A status byte now looks like a temperature spike even when every frame on the bus was correct. Keep the interface, numeric ID, format, RTR flag and payload in separate fields.

A positive SocketCAN filter matches when `(received_can_id & mask) == (filter_id & mask)`. The third input goes one step further. Its value is `0x923 = 0x800 + 0x123`, so `0x923 & 0x7FF = 0x123`. Even a different numeric ID gets through. The filter decides what the listener receives. It leaves the frame intact.

![All four frames match the low 11 bits. Each exact filter accepts just one data frame, standard or extended.](/assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp)

*Read down each column. The input is on the left and the filter ID is at the bottom. A1 and B2 have the same numeric ID but different formats.*

## 2. Set up four terminals

Start in terminal 4. Choose an unused `vcan26` and continue only if creation succeeds and the output confirms type `vcan` with the `UP` flag. If the type is unknown, check `CONFIG_CAN_VCAN` and `CONFIG_CAN_RAW`. For modular builds try `sudo modprobe vcan` and `sudo modprobe can_raw`. Keep the test off live equipment.

```bash
uname -r
sudo ip link add dev vcan26 type vcan &&
  sudo ip link set dev vcan26 up &&
  ip -details link show dev vcan26
```

**Run one line each in terminals 1, 2 and 3.** Leave all three listeners running. The `-L` option prints the log format to the terminal and preserves leading zeros. Pasting all three commands into one foreground shell would block at the first listener.

```bash
candump -L vcan26,123:7FF
candump -L vcan26,123:C00007FF
candump -L vcan26,00000123:DFFFFFFF
```

Back in terminal 4, send one sequence. Each data frame has its own marker byte. `R1` requests one byte in a remote frame and carries no data byte.

```bash
cansend vcan26 '123#A1'
cansend vcan26 '00000123#B2'
cansend vcan26 '00000923#C3'
cansend vcan26 '123#R1'
```

## 3. Why the expected counts are 4, 1 and 1

| Input | Receiving terminals |
|---|---|
| `123#A1` | 1, 2 |
| `00000123#B2` | 1, 3 |
| `00000923#C3` | 1 |
| `123#R1` | 1 |

These are calculated matches. `CAN_EFF_FLAG` at `0x80000000` distinguishes 29-bit extended frames from 11-bit standard frames. `CAN_RTR_FLAG` at `0x40000000` distinguishes remote requests from data frames. Together the flags give `0xC0000000`. OR that with `0x7FF` or `0x1FFFFFFF` to obtain the two exact masks. The mask selects the bits to compare. The filter ID supplies their expected values. In can-utils, three hexadecimal digits select standard format and eight select extended format. Dropping the leading zeros changes the request.

If the standard data filter passes a remote request, check the RTR mask bit. If the extended data filter sees C3, check all 29 ID bits. If the first listener sees fewer than four frames, start all listeners in the same network namespace before sending a fresh sequence. Press Ctrl+C to stop them. Remove only the device you created with `sudo ip link del dev vcan26`.

## 4. When to investigate the RK3568 transmitter

A virtual device exercises the software without using the board's CAN controller. For a hardware-only symptom, check the [Sige3 hardware documentation](https://docs.armsom.org/armsom-sige3) and your actual circuit for the controller, pin multiplexing and transceiver. A USB CAN adapter uses its own controller. The host SoC alone cannot establish whether an on-chip erratum applies.

On an isolated bench, collect three records for one existing transmission. Log the raw `can_id` and a unique sequence number before the sending application submits the frame. On an independent receiver, capture the original with `candump -L can0` and no ID filter. Compare the same sequence in the application export. Replace `can0` with the verified interface on each host. A sender's local echo cannot establish what crossed the bus.

```bash
ip -details -statistics link show dev can0
ethtool -i can0
ethtool -S can0
```

Compare these read-only queries on the sender before and after the test. The upstream `rockchip_canfd` driver can expose `tx_extended_as_standard_errors`. A change from 7 to 9 without a reset means two new driver detections. It tells you nothing conclusive about how many frames the application lost. If your BSP omits the counter, record it as unavailable.

If the receiver captured an extended frame but the export shows just `123`, fix the export first. If the sender requested an extended frame and an independent receiver saw a standard frame carrying the same sequence, check the silicon revision, active driver and applicability of erratum 6. Retain both raw logs and check for a gateway that repackages messages. Neither a board name nor one broad filter establishes a hardware fault.

## 5. References and next checks

- Rockchip, *RK3568 CAN Errata Notice*, IC-EN-001, V2.0 (2023-08-26), pp. 1–2, 4 and 11, section 6. The cover reads Ver1.0. The revision and date follow the history on page 2. See the [public Linux discussion](https://lists.infradead.org/pipermail/linux-rockchip/2024-September/050807.html) and [driver statistics](https://github.com/torvalds/linux/blob/master/drivers/net/can/rockchip/rockchip_canfd-ethtool.c).
- [SocketCAN filter semantics](https://docs.kernel.org/networking/can.html) and [can-utils commands](https://github.com/linux-can/can-utils).
- [Rockchip CAN setup](/articles/031-rockchip-can/) · [Local echo and peer reception](/articles/socketcan-local-echo-peer-reception/) · [RK3568 control interfaces](/articles/rk3568-audio-control-interfaces-hardware/)
