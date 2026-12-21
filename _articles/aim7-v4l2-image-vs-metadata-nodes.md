---
title: ArmSoM AIM7 camera setup. Which /dev/video node carries pixels?
description: One camera can create several V4L2 endpoints along the RK3588 capture and processing pipeline. Identify the payload on each node before assigning it to a lens.
excerpt: One camera can create several V4L2 endpoints along the RK3588 capture and processing pipeline. Identify the payload on each node before assigning it to a lens.
translation_key: aim7-v4l2-image-vs-metadata-nodes
slug: aim7-v4l2-image-vs-metadata-nodes
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- AIM7
- RK3588
- V4L2
image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image_alt: Two illustrative nodes deliver different payloads. Device numbers depend on enumeration.
---

## Trace one active route

With `v4l-utils` installed on AIM7, list nodes by device. Replace `/dev/media0` with the camera’s media device. Follow enabled links from the sensor through the receiver and ISP to candidate endpoints. If the route spans media devices, inspect both graphs.

## Read the node’s own capabilities

If Capabilities in `VIDIOC_QUERYCAP` includes the Device Capabilities flag, use Device Caps. Video Capture and Video Capture Multiplanar can both carry images. A metadata-only endpoint supplies data such as statistics. Video Output takes data from the application.

![Two illustrative nodes deliver different payloads. Device numbers depend on enumeration.](/assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp)

*Two illustrative nodes deliver different payloads. Device numbers depend on enumeration.*

## Confirm the physical connector

Replace `video2` with a candidate and look for pixel formats such as NV12. Open each stream with a compatible viewer and move a numbered card in front of just one lens. Record the sensor, entity, node and format for the view that changes.

```bash
v4l2-ctl --list-devices
media-ctl -d /dev/media0 -p
v4l2-ctl -d /dev/video2 -D
v4l2-ctl -d /dev/video2 --list-formats-ext
```

If several nodes advertise NV12, compare their sizes and previews. A single ISP may supply both full-size and downscaled views. Counting these as independent cameras distorts later bandwidth and frame-rate estimates.

**What if the number changes after reboot?**

Match the media entity and links again. If two nodes see the same card, check for main and secondary outputs from one sensor.

## References and further reading

- [ArmSoM AIM7 · Product page](https://www.armsom.org/aim7) · [Hardware documentation](https://docs.armsom.org/armsom-aim7)
- [Four-camera preview on ArmSoM AIM7: an RK3588 vision prototype](/articles/armsom-aim7-four-camera-preview/)
- [V4L2 · VIDIOC_QUERYCAP](https://docs.kernel.org/userspace-api/media/v4l/vidioc-querycap.html)
- [V4L2 · Metadata](https://docs.kernel.org/userspace-api/media/v4l/dev-meta.html)
