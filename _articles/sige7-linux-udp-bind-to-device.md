---
title: How to send UDP through just one Ethernet port on the ArmSoM Sige7
description: Keep SSH on the management network while a Linux UDP sender uses a dedicated port. Verify SO_BINDTODEVICE with two packet captures and a receiver.
excerpt: Keep SSH on the management network while a Linux UDP sender uses a dedicated port. Verify SO_BINDTODEVICE with two packet captures and a receiver.
translation_key: sige7-linux-udp-bind-to-device
slug: sige7-linux-udp-bind-to-device
lang: en
date: '2026-12-21'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Ethernet
- Linux
- UDP
- SO_BINDTODEVICE
image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image_alt: The Sige7 keeps SSH on eth0 while a UDP socket bound to eth1 sends from 192.0.2.10 to port 5005 on 192.0.2.20.
---

Set **`SO_BINDTODEVICE`** on the Linux UDP socket, then bind its local IPv4 address to the address of the data interface. Stop if either call fails. This confines the sender to the chosen interface while leaving the management default route and SSH session in place.

## Match each interface to a cable

Consider an [ArmSoM Sige7](https://www.armsom.org/sige7) with an RK3588 and two 2.5GbE ports. One cable runs to the management network and the other goes straight to a capture PC. SSH works and the sender prints a byte count, yet the PC shows nothing. Three observations help locate the gap. Which route did Linux select? Which port carried the packet? What did the receiving process read?

![The Sige7 keeps SSH on eth0 while a UDP socket bound to eth1 sends from 192.0.2.10 to port 5005 on 192.0.2.20.](/assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp)

*Example wiring for an isolated lab. Interface names are illustrative. Check the mapping on your board before assigning a role to either connector.*

Use Linux with iproute2, tcpdump and Python 3.8+ with the socket option available. Here `eth0` carries management traffic, `eth1` already has `192.0.2.10/24` and the PC has `192.0.2.20/24`. Substitute your own names and addresses throughout. Check link state and addresses on the board first. Leave the management cable connected when working remotely.

```bash
ip -br link
ip -br -4 addr
ip route get 192.0.2.20
ip route get 192.0.2.20 from 192.0.2.10 oif eth1
```

The first lookup shows the usual route to the destination. The second asks for a route with a particular source and output device. Expect `dev eth1`. If that lookup fails, check the address, prefix length and routing rules. Binding a socket cannot create a missing route. Even if both lookups agree today, the socket constraint keeps a later routing change from silently shifting the sender to the management link.

## Start the receiver and watch both ports

Run this on the receiving PC. It waits up to 30 seconds for a single datagram. Have the board terminals ready and restart the receiver if it times out.

```bash
python3 - <<'PY'
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as rx:
    rx.bind(("192.0.2.20", 5005))
    rx.settimeout(30)
    data, peer = rx.recvfrom(2048)
    print(peer, data)
PY
```

Start one command in each of two Sige7 terminals. The filters restrict each capture to UDP traffic for the test destination and port. Stop both with `Ctrl+C` after the test.

```bash
sudo tcpdump -nni eth0 'udp and dst host 192.0.2.20 and dst port 5005'
sudo tcpdump -nni eth1 'udp and dst host 192.0.2.20 and dst port 5005'
```

## Make a failed bind visible

Save the following as `send.py` on the board. The device option takes a null-terminated interface name. The separate `bind()` call selects the local address and lets the kernel allocate an ephemeral source port by passing zero. Binding a source address alone does not constrain the egress device.

```python
import socket
import sys

if len(sys.argv) != 2:
    sys.exit("Usage: python3 send.py INTERFACE")

iface = sys.argv[1]
if not (1 <= len(iface) <= 15) or "\0" in iface:
    sys.exit("Invalid interface name")
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as tx:
    tx.setsockopt(socket.SOL_SOCKET, socket.SO_BINDTODEVICE,
                  iface.encode("ascii") + b"\0")
    tx.bind(("192.0.2.10", 0))
    sent = tx.sendto(b"sige7:001", ("192.0.2.20", 5005))
    print(iface, tx.getsockname(), sent)
```

Run `python3 send.py eth1`. Compare the sender’s local port with the source port reported by the receiver. The payload `sige7:001` is nine bytes. A return value of 9 means the local stack accepted the datagram. Look for the same payload from `192.0.2.10` at the receiver to confirm delivery.

## Interpret the evidence

| Observation | Next check |
| --- | --- |
| Matching packet on the data port only, matching payload and source port at the PC | This one-way test passed. Test replies separately if the application needs them. |
| `ENODEV` or `EADDRNOTAVAIL` | Confirm that the interface and local address exist in the application's network namespace. |
| `EPERM` or `EACCES` | Identify the failed call and check the service permissions. Never catch the error and continue on the default route. |
| Packet on the data port, receiver timed out | Capture on the PC too. Check the cable, VLAN, firewall and listening address. |

For a negative test, verify that no interface named `noif999` exists. Keep both captures running and try `python3 send.py noif999`. The script should fail before sending, with no test packet on either port. This catches code that logs a bind error and sends anyway.

For a containerized application, run the route lookups and the sender in the same network namespace. An interface named `eth1` in the container may be virtual. Check the physical uplink on the host as well.

## References and further reading

- Rockchip Ethernet FAQ · 20240108 · p. 2, section 1 · SO_BINDTODEVICE
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 hardware documentation](https://docs.armsom.org/armsom-sige7)
- [Testing each traffic direction with iperf3](/articles/rockchip-gmac-iperf3-tx-rx-signal-quality/)
- Linux · [socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) · [ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html) · [send(2)](https://man7.org/linux/man-pages/man2/send.2.html)
- [Python 3 · socket](https://docs.python.org/3/library/socket.html)
