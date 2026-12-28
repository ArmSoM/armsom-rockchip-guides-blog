---
title: Why does lsusb show 480M for a USB Wi-Fi 7 adapter on Sige7?
description: Trace a Linux wireless interface to its USB device on ArmSoM Sige7, check the negotiated speed and compare it with the Wi-Fi transmit rate and TCP throughput.
excerpt: Trace a Linux wireless interface to its USB device on ArmSoM Sige7, check the negotiated speed and compare it with the Wi-Fi transmit rate and TCP throughput.
translation_key: sige7-usb-wifi-7-480m-link-speed
slug: sige7-usb-wifi-7-480m-link-speed
lang: en
date: '2026-12-28'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Linux
- Wi-Fi 7
- USB 3.0
- lsusb
- iperf3
image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image_alt: The example traces wlan1 through USB interface 1-2:1.0 to device 1-2, where speed can read 480M or 5000M.
---

**Find the device row that reports `480M`.** If it belongs to the external Wi-Fi adapter, that connection is running at USB High-Speed, with a raw rate of 480 Mbit/s. Even with a Wi-Fi 7 radio link, a one-way TCP stream crossing that USB connection cannot reach 1 Gbit/s. If the number belongs to a separate Bluetooth device, the Wi-Fi adapter’s speed is still unknown.

This procedure uses [ArmSoM Sige7](https://www.armsom.org/sige7) with RK3588 and Linux 6.1 as the example platform. The adapter needs a driver and firmware compatible with your kernel. Rates below are specifications and calculations. We checked the script against simulated device directories and have no Sige7 benchmark for either module.

## Identify the host bus first

The [Sige7 hardware documentation](https://docs.armsom.org/armsom-sige7) lists the onboard AP6275P with Wi-Fi 6. Plugging in a USB radio can leave two wireless interfaces on the system. The names `wlan0` and `wlan1` alone do not identify the external one.

Rockchip lists two Wi-Fi 7 modules with different host interfaces. Check the bus and the scope of support before comparing headline rates.

| Module | Bus | State |
|---|---|---|
| AP6684P | PCIe | SS |
| MWH701S | USB 3.0 | DS |

Page 1 lists SYN4384 / AP6684P at up to 1200 Mbit/s. SS denotes SDK support. Page 2 lists MT7925AUN / MWH701S at up to 1785 Mbit/s. DS denotes datasheet support only. These are radio rates from the list. A DS entry gives no assurance that a particular Linux image ships a working driver. Neither entry certifies a replacement module for Sige7.

## Trace a wireless interface to the USB device

Install `usbutils`, `iw`, `iproute2`, Python 3 and `iperf3`. Compare the inventory before and after insertion. If you administer the board over Wi-Fi, move the session to a serial console or separate management link first.

```bash
uname -r
iw dev
ip -br link
lsusb
lsusb -t
```

In the [lsusb tree](https://man7.org/linux/man-pages/man8/lsusb.8.html), `root_hub` names a root hub. A `5000M` label there tells you little about the row you need. If a USB device appears without a new wireless interface, check its ID, driver binding and firmware messages using the [Linux Wi-Fi and Bluetooth guide](/articles/208-rockchip-linux-wifi-bt/). Testing the onboard radio at this point would give a result for the wrong device.

Save this as `usb_link.py`. It follows the network interface’s `device` link and stops at the nearest USB device, before reaching an upstream hub. The [Linux 6.1 USB sysfs ABI](https://github.com/torvalds/linux/blob/v6.1/Documentation/ABI/stable/sysfs-bus-usb) defines `speed` in Mbit/s.

```python
import sys
from pathlib import Path

if len(sys.argv) != 2 or "/" in sys.argv[1]:
    sys.exit("Usage: python3 usb_link.py wlan1")
link = Path("/sys/class/net") / sys.argv[1] / "device"
try:
    start = link.resolve(strict=True)
    for node in (start, *start.parents):
        if not (node / "idVendor").is_file():
            continue
        if "DEVTYPE=usb_device" not in (node / "uevent").read_text().splitlines():
            continue
        def get(key):
            return (node / key).read_text().strip()
        print("netdev", sys.argv[1], "path", start)
        print("USB", node.name, "bus", get("busnum"), "dev", get("devnum"))
        print("ID", get("idVendor") + ":" + get("idProduct"))
        print("speed", get("speed"), "Mbit/s")
        break
    else:
        sys.exit("No USB device found in this interface path")
except OSError as exc:
    sys.exit(str(exc))
```

Substitute the actual interface for `wlan1`. Match the bus number, device number and vendor/product ID against `lsusb`. Recheck after each insertion because the device number can change.

```bash
nic=wlan1
python3 usb_link.py "$nic"
iw dev "$nic" link
ip -4 -br addr show dev "$nic"
```

![The example traces wlan1 through USB interface 1-2:1.0 to device 1-2, where speed can read 480M or 5000M.](/assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp)

*The names are illustrative. Read the first USB device above the wireless interface. The two rates show possible results from separate connections.*

If the script finds no USB device, check whether you selected an onboard or virtual interface. You can still read the USB speed when `iw` reports a disconnected station. Associate with an access point before measuring throughput.

## Repeat the test with a direct connection

Sige7 provides one USB 3.0 and one USB 2.0 host port. Check the [RK3588 USB routing guide](/articles/169-rockchip-rk3588-usb/). Keep the adapter fixed for the first two runs and identify it again after each move.

1. Record `speed` and the hubs in the original path. At `480M`, the raw decimal byte rate is `480 / 8 = 60 MB/s` before protocol overhead.
2. Remove the dock, adapters and extension cable. Plug the radio directly into the USB 3.0 host port. If it reaches `5000M`, the equivalent raw rate is `625 MB/s`. Add the components back one by one until the speed drops.
3. If a direct connection still gives `480M`, try a known 5 Gbit/s device on that port, then try the radio on another host. Check whether the finished adapter wires the SuperSpeed pairs and whether a driver or device mode limits its speed.

## Check which interface carries the traffic

The [iw documentation](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html) describes `tx bitrate` as the most recent transmit rate. Signal strength, channel width and modulation can change it. For a local throughput test, run `iperf3 -s` on a wired LAN host. Replace the two example addresses with the external radio’s IPv4 address and the server address, respectively.

```bash
src=192.0.2.20
peer=192.0.2.10
ip -4 route get "$peer" from "$src"
# Check the route and interface before running the next lines.
iperf3 -c "$peer" -B "$src" -t 20
iperf3 -c "$peer" -B "$src" -t 20 -R
```

Run the route lookup separately first. Its `dev` must match the wireless interface you traced. Resolve any route through Ethernet, the built-in radio or a VPN before testing. The [iperf3 options](https://software.es.net/iperf/invoking.html) let you bind the source address with `-B`. The default direction is from Sige7 to the server. Use `-R` for the return path. Compare the receiver averages in both runs.

## Decide where to look next

**USB reaches 5000M but TCP is slow.** Keep the location and access point fixed. Check signal, radio rate, the wired server link and CPU load. A gigabit port between the access point and server will also limit a test targeting more than 1 Gbit/s. See the [USB performance guide](/articles/159-rockchip-usb-performance/) for further checks.

**USB stays at 480M but the result exceeds 480 Mbit/s.** Recheck the device number, route and units. One-way TCP payload crossing that same USB 2.0 link cannot exceed its raw signaling rate.

Record the interface, device ID, USB speed, access point and both TCP results on one line. This makes it easier to identify what changed after an image update or a hub swap.

The module data comes from *Rockchip Wi-Fi BT Situation*, Ver2.2 (2026-07-09), pp. 1–2. Page 1 defines the status codes and lists AP6684P. Page 2 lists MWH701S.
