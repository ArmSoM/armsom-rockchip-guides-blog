---
title: Why can ptp4l show s2 and still miss by 6 µs on a Sige3 project?
description: Compare two RK3568 and PC clock traces, check hardware timestamping on ArmSoM Sige3 and use P95, peak offset and a running limit to decide when capture can start.
excerpt: Compare two RK3568 and PC clock traces, check hardware timestamping on ArmSoM Sige3 and use P95, peak offset and a running limit to decide when capture can start.
translation_key: sige3-ptp4l-s2-offset-window
slug: sige3-ptp4l-s2-offset-window
lang: en
date: '2026-12-27'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- PTP
- linuxptp
- Ethernet
- ptp4l
image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image_alt: Six RK3568 readings and four PC readings exceed 500 ns in the first 20 locked samples. Both later windows stay within the limit.
---

**Wait for a series of offsets within tolerance before triggering a camera.** In Rockchip’s RK3568 client trace, the first `s2` reading is 350 ns. Two samples later the offset reaches 6221 ns, or 6.221 µs. The clock servo has locked, but its estimate is still changing. A capture system with a 500 ns budget would start too early if it watched the state alone.

Here is how to apply that check to [ArmSoM Sige3](https://www.armsom.org/sige3) with RK3568B2 and Linux 6.1. The figures come from a fresh analysis of reference logs. We have no Sige3 accuracy measurement for this example. Set your own limit from the capture budget. We use 500 ns to make the arithmetic concrete.

## Which clock supplies the timestamp?

Imagine two stations timestamping a part on a conveyor. With hardware timestamping, `ptp4l` disciplines the client port’s PTP hardware clock (PHC). If your application calls `clock_gettime(CLOCK_REALTIME, ...)`, check the [direction and time scales in phc2sys](https://www.linuxptp.org/documentation/phc2sys/) and measure the system clock against the PHC separately. For a camera with its own oscillator, trace the trigger and exposure timestamps back to their source.

Use the [board documentation](https://docs.armsom.org/armsom-sige3) to identify the connected port. Replace `eth0` with its actual name and record the kernel and linuxptp versions.

```bash
uname -r
ptp4l -v
ip -br link
nic=eth0
ethtool -T "$nic"
```

Look for hardware transmit and receive timestamps, raw hardware clock support and a nonnegative `PTP Hardware Clock` index. If any are missing, check the [Ethernet driver](/articles/063-rockchip-linux-gmac/) and [board wiring](/articles/rk3568-ethernet-rgmii-qsgmii-hardware/). Repeat for each port. Keep software timestamp results in a separate test.

## Capture two independent client runs

In run A the PC supplies time and the RK3568 follows it. In run B reverse the roles and capture the PC client log. Match the PTP domain, transport and delay mechanism. Use the [GMAC PTP setup guide](/articles/062-rockchip-gmac-ptp1588/) to establish a stable source. Check that a single client is running and the selected master identity stays the same throughout each window.

Prefer the existing service’s per-sample log. The command below assumes an isolated lab link, default UDPv4/E2E, domain 0 and no other process steering this PHC. Startup may step the clock. Work in a new directory and stop with Ctrl+C after collecting enough data. For B, choose the interface on the new client and change the filename to `client-B.log`.

```bash
sudo ptp4l -i "$nic" -H -s -m -q 2>&1 | tee client-A.log
```

The [ptp4l manual](https://www.linuxptp.org/documentation/ptp4l/) describes `-H` for hardware timestamps, `-s` for client-only operation and `-m -q` for console output with syslog disabled. Read the signed nanoseconds after `master offset`. The separate `path delay` field estimates link delay. Use the monotonic times in brackets only for intervals on the same host. The two hosts have unrelated time origins.

## Why an 81 ns average hides six misses

The linuxptp [servo states](https://github.com/richardcochran/linuxptp/blob/master/servo.h) and [logging code](https://github.com/richardcochran/linuxptp/blob/master/clock.c) distinguish unlocked `s0`, a clock step `s1`, locked `s2` and, with stability criteria configured, stable lock `s3`. Start at the first lock in each trace and split 40 consecutive readings into samples 1–20 and 21–40. At one reading per second, the first and last of 20 points are about 19 seconds apart.

![Six RK3568 readings and four PC readings exceed 500 ns in the first 20 locked samples. Both later windows stay within the limit.](/assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp)

*Each block represents one absolute offset. Orange blocks with a white mark exceed the example limit. The two columns show adjacent windows in each run.*

The signed mean in A1 is `1621 / 20 = 81.05 ns`. Opposite signs cancel. To count misses, take absolute values first and sort each window in ascending order. The nearest-rank P95 is entry `ceil(0.95 × 20) = 19`. The peak is entry 20. Both are in ns below. The last column counts readings strictly above 500 ns.

| ID | P95 | Peak | >500 |
|---|---:|---:|---:|
| A1 | 1875 | 6221 | 6/20 |
| A2 | 142 | 150 | 0/20 |
| B1 | 1422 | 1832 | 4/20 |
| B2 | 280 | 326 | 0/20 |

Only A2 and B2 pass a rule that every reading must meet the limit. P95 leaves out the largest excursion. Those two passes give no guarantee that a fixed 20-second startup delay will work on another system.

## Recalculate both windows with Python

Save this as `windows.py`. Feed it one run from one port, with roughly 1 Hz lines in the form `ptp4l[seconds.fraction]: master offset … s2 …`. If you only have `rms` summaries, capture individual lines again. You cannot recover a percentile from the summaries. The script accepts contiguous `s2` and `s3` readings, stops on loss of lock or a gap outside 0.5–1.5 seconds and ends at 40 locked readings. Check for master changes and restarts manually.

```python
import re
import sys

row = re.compile(
    r'ptp4l\[(\d+\.\d+)\]:\s+master offset\s+'
    r'([+-]?\d+)\s+s(\d+)\b'
)
values = []
last = None
for line in sys.stdin:
    if 'master offset' not in line:
        continue
    match = row.search(line)
    if not match:
        sys.exit('Unexpected offset format')
    stamp, offset, state = match.groups()
    if state not in ('2', '3'):
        if values:
            sys.exit('Lock lost or unknown state')
        if state in ('0', '1'):
            continue
        sys.exit('Unknown state')
    t = float(stamp)
    if last is not None and not 0.5 <= t - last <= 1.5:
        sys.exit('Check sample interval')
    last = t
    values.append(abs(int(offset)))
    if len(values) == 40:
        break

if len(values) != 40:
    sys.exit('Need 40 locked samples')
print('window p95_ns max_ns over_500')
for i in (0, 20):
    x = sorted(values[i:i + 20])
    print(i // 20 + 1, x[18], x[19], sum(v > 500 for v in x))
```

```bash
python3 windows.py < client-A.log
python3 windows.py < client-B.log
```

Each row gives the window number, P95, peak and count over the limit. For other sync periods, check the actual logging rate before adjusting the interval test. Keep disconnected runs separate.

## Decide when to enable capture

Define the observation period and allowed exceptions in advance. With the example rule, enable capture only after 20 consecutive readings within tolerance. Restart the count on loss of lock, source change, missing data or an excursion. In production, check a sliding window continuously. This offline script only evaluates two windows.

If both logs look good but events still disagree, check the application clock, then look for fixed bias from unequal forward and reverse delays. Feed the same external pulse to suitable capture inputs on both ends, compensate for cable delay and compare timestamps under realistic network load. That test includes the capture path as well as the clocks.

Source material is Rockchip, *ptp1588测试.pdf*, pp. 1–4, sections 1.1–1.2. The document carries no version number. The client samples come from pages 2 and 4.
