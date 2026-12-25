---
title: Why does one Sige5 CSI-2 row take 12 µs to send while a frame takes 33 ms?
description: Calculate RAW10 transfer time on an RK3576 camera link, then use V4L2 and a scope to distinguish payload duration, line cadence and frame rate on the ArmSoM Sige5.
excerpt: Calculate RAW10 transfer time on an RK3576 camera link, then use V4L2 and a scope to distinguish payload duration, line cadence and frame rate on the ArmSoM Sige5.
translation_key: sige5-csi2-raw10-line-timing
slug: sige5-csi2-raw10-line-timing
lang: en
date: '2026-12-25'
author: ArmSoM Editorial
category: camera
products:
- Sige5
tags:
- RK3576
- Linux
- V4L2
- CSI-2
- D-PHY
- RAW10
image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image_alt: Two D-PHY lanes carry a RAW10 line in 12 or 30 microseconds in two examples. The next line starts at 29.63 microseconds.
---

**The 12 µs figure measures how long it takes to send one row of active pixels. The 33.33 ms interval runs from one frame start to the next.** Multiplying the short burst on a scope by 1080 misses the gaps between transfers. Place the cursors on corresponding points of adjacent lines first, then zoom out to measure consecutive frame starts.

Consider an [ArmSoM Sige5](https://www.armsom.org/sige5) with the RK3576 and a Linux 6.1 BSP. The [board documentation](https://docs.armsom.org/armsom-sige5) lists two four-lane MIPI CSI inputs. Our example uses one input with two active data lanes. Assume linear RAW10, one virtual channel, one long packet per active row and a transmitter that sends rows at fixed intervals. Check the module mode table before applying these numbers.

## Identify the mode on the wire

With `v4l-utils` installed, follow enabled links from the sensor through the D-PHY and CSI-2 receiver to the CIF capture node. On a multi-camera setup, first [map each VICAP channel to its connector](/articles/rockchip-vicap-camera-channel-mapping/).

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

Replace the example paths with the sensor subdevice and the matching video node. Keep the same shell open for the capture test.

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls-menus
v4l2-ctl -d "$C" --get-fmt-video
```

Read the bit depth from the media bus format at the sensor source pad. A capture buffer may store each pixel in a 16-bit word or contain converted NV12. Its stride will give the wrong answer for wire traffic. Check the lane count against the [hardware routing](/articles/rk3576-camera-hardware-design/), device tree endpoints and active sensor mode.

If `link_frequency` appears as a V4L2 integer menu, look up the current index in the menu to get the value in Hz. Use the sensor mode table if the driver omits the control. With [D-PHY double data rate signaling](https://docs.kernel.org/driver-api/media/tx-rx.html), a link frequency of 400 MHz gives 800 Mb/s per lane. Keep the sensor reference clock, pixel array rate and link frequency separate.

## Can each row finish on time?

Take 1920 × 1080 at 30 fps with 1125 total lines including vertical blanking. RAW10 packs four pixels into five bytes. Each row carries `1920 ÷ 4 × 5 = 2400` bytes. With two lanes delivering 1600 Mb/s in total, the 19200 payload bits take 12 µs to send.

Each frame lasts `1 ÷ 30` seconds. Dividing by 1125 gives a line interval of about 29.63 µs. The mode supplies that total line count. Using the output height alone omits blanking. For cropped or binned modes, check line length, blanking and pixel rate against the [sensor timing model](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html).

![Two D-PHY lanes carry a RAW10 line in 12 or 30 microseconds in two examples. The next line starts at 29.63 microseconds.](/assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp)

*Both rates face the same line deadline. The top case leaves 17.63 µs. The bottom case runs 0.37 µs over, even before packet overhead.*

Now try a hypothetical 160 MHz link. Its 640 Mb/s aggregate capacity exceeds the active image average of 622.08 Mb/s. Yet each row takes 30 µs, so the following row is already due. With this fixed schedule the payload alone requires `19200 × 1125 × 30 = 648 Mb/s`. Packet headers, checksums and high-speed transitions take additional time.

Run this Python 3 calculation on a host. A negative `margin` rules out that combination. A positive figure is the time left for overhead and any idle gap.

```python
w, h, fps, vtotal = 1920, 1080, 30, 1125
lanes, bpp = 2, 10
assert w % 4 == 0 and vtotal >= h
line_bits = w * bpp
line_us = 1e6 / (fps * vtotal)
print("bytes/line", line_bits // 8)
print("payload Mb/s", line_bits * h * fps / 1e6)
print("line us", round(line_us, 3))
print("frame ms", round(1000 / fps, 3))

for link_mhz in (400, 160):
    total_mbps = 2 * link_mhz * lanes
    payload_us = line_bits / total_mbps
    print(f"{total_mbps} Mb/s  {payload_us:.2f} us  "
          f"margin {line_us - payload_us:+.3f} us")
```

## Make three scope measurements

1. Observe a data lane. Start at 5 µs per division and locate one high-speed burst. The envelope usually includes overhead and lasts longer than the payload. A continuously running clock lane alone does not mark row boundaries.
2. Within the active part of a frame, measure from the first to the eleventh comparable packet start and divide by 10. This averages ten line intervals. Keep vertical blanking outside the measurement.
3. At 10 ms per division, measure between frame starts on the same virtual channel. When the boundary is unclear, use a protocol decoder to locate frame-start packets. Burst width alone cannot identify the data type.

With the pipeline configured and the capture node idle, save the kernel log as a baseline. Capture 300 frames and compare new messages. Expect about 10 seconds at 30 fps, allowing for startup and scheduling.

```bash
v4l2-ctl -d "$C" --stream-mmap=4 --stream-poll \
  --stream-count=300 --stream-to=/dev/null
dmesg | grep -Ei 'rkcif|csi.?2|dphy|sot|ecc|crc' | tail -n 40
```

## Choose the next check

| Observation | Check first |
| --- | --- |
| Long burst | Bit depth and active lanes |
| Slow line cadence | Line length and pixel rate |
| Steady rows, slower frames | Vertical blanking and auto exposure |
| Good timing, bad frames | Receiver setup and signal integrity |

If new SoT, ECC or CRC errors appear despite plausible timing, compare the actual transmitter rate with the receiver configuration and inspect the cable connection. For a lower-rate trial, select a complete mode supported by the sensor and match both ends. Changing only a receiver setting leaves the transmitted rate unchanged.

Record the mode, lanes, line and frame intervals, completed frames and error deltas. Repeat the run. Look for intervals within the module tolerance, 300 frames each time and no new link errors. If only the application drops frames, check its [buffer and memory budget](/articles/rk3576-camera-memory-budget/).

## Scope and references

Rockchip, *MIPI CSI2 Waveform Analysis (FAE)*, v1.0 (2022-09-04), draft, pp. 1, 4–9 and 11–14. The calculations are illustrative. No board measurements are claimed. C-PHY, multi-exposure HDR, interleaved virtual channels and buffered bridges require a timing model that reflects their actual packet schedule.
