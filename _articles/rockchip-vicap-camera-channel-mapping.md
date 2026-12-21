---
title: Camera views swap after reboot. How do VICAP channels map to connectors?
description: When the front and rear views trade places, label the lenses. Trace each picture through capture and display to find where the assignment changed.
excerpt: When the front and rear views trade places, label the lenses. Trace each picture through capture and display to find where the assignment changed.
translation_key: rockchip-vicap-camera-channel-mapping
slug: rockchip-vicap-camera-channel-mapping
lang: en
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- VICAP
- V4L2
- Camera
image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image_alt: One camera can acquire a new node after reboot. A physical marker identifies the stream.
---

## Start with a visible marker

Place cards A through D in view and cover one lens at a time. Record connector, bridge output pad, virtual channel (VC), VICAP entity, video node and application tile. The Rockchip example uses a multichannel bridge. Follow the actual graph for discrete sensors on an AIM7 carrier.

## Follow enabled links

On an authorized test image with v4l-utils, list every media graph. Trace enabled links from the sensor or bridge to the capture entity. Substitute its node for `/dev/video3`. Check format and dimensions, then confirm the letter in preview. Probe order can change device numbering.

```bash
v4l2-ctl --list-devices
for graph in /dev/media*; do
    [ -e "$graph" ] && media-ctl -d "$graph" -p
done
v4l2-ctl -d /dev/video3 --all
v4l2-ctl -d /dev/video3 --list-formats-ext
```

![One camera can acquire a new node after reboot. A physical marker identifies the stream.](/assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp)

*One camera can acquire a new node after reboot. A physical marker identifies the stream.*

## Compare two cold boots

If the marker stays on one channel while the node changes, resolve the node from the verified topology at startup. If the raw captures are correct but Android tiles are swapped, check camera ID assignment in the app. Save both maps with the carrier revision.

For example, door A feeds VC0 and CIF 0. It appears on `/dev/video3` at first boot and `/dev/video7` at the next. If each recording shows A, the change is in device naming.

**What if a channel has no frames?**

Hold the source format and cable constant. Check link format, frame rate and clocks. Failure only under concurrent capture calls for a bandwidth and bridge timing check.

## References and further reading

- Rockchip · Multi Channel Camera V1.2.0 · RK-KF-YF-296 · pp. 5, 16–19, 21–22
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Hardware documentation](https://docs.armsom.org/armsom-aim7)
- [Four-camera preview on ArmSoM AIM7: an RK3588 vision prototype](/articles/armsom-aim7-four-camera-preview/)
- [Linux · V4L2 device names](https://docs.kernel.org/userspace-api/media/v4l/open.html)
