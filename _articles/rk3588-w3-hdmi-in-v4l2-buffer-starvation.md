---
title: HDMI IN freezes after a few frames on ArmSoM W3. Trace the V4L2 buffers
description: If preview stops when inference starts, run capture alone with the same source. Then track which buffer indices the application takes and returns.
excerpt: If preview stops when inference starts, run capture alone with the same source. Then track which buffer indices the application takes and returns.
translation_key: rk3588-w3-hdmi-in-v4l2-buffer-starvation
slug: rk3588-w3-hdmi-in-v4l2-buffer-starvation
lang: en
date: '2026-12-15'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK3588
- HDMI RX
- V4L2
image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image_alt: The application holds indices 0 through 3. Reuse requires completed consumption and a successful requeue.
---

## Separate input changes from backlog

W3 uses native RK3588 HDMI RX. Use a stable unprotected test source, stop other capture clients and identify the receiver by name. Replace `videoX` below. Query input timings and capture 120 frames to a null sink without display or inference.

## Account for every buffer

Note how many buffers the driver actually allocated. Log index, sequence and monotonic time after each successful `DQBUF`. After the last consumer finishes, `QBUF` that index and log success or failure. If four buffers were allocated and all four are held, no fresh buffer is available.

```bash
v4l2-ctl --list-devices
dev=/dev/videoX
v4l2-ctl -d "$dev" -D
v4l2-ctl -d "$dev" --query-dv-timings
v4l2-ctl -d "$dev" --get-fmt-video
v4l2-ctl -d "$dev" --stream-mmap=4 --stream-poll \
  --stream-count=120 --stream-to=/dev/null
```

![The application holds indices 0 through 3. Reuse requires completed consumption and a successful requeue.](/assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp)

*The application holds indices 0 through 3. Reuse requires completed consumption and a successful requeue.*

## Isolate asynchronous consumers

Copy a frame to application memory and return the original immediately after copying. If this resolves the freeze, audit asynchronous inference, error exits and dropped frames for leaked references. With zero copy, wait for consumers to finish. Early reuse can overwrite data still being read.

When querying supported input timings, ENOLINK means no signal was detected, ENOLCK means the receiver failed to lock and ERANGE indicates unsupported timings.

**What if capture alone stalls?**

Compare timings before and after. Look for source changes and resolution events. Save the last successful operation and error code. A single nonblocking `EAGAIN` does not establish signal loss.

## References and further reading

- Rockchip · HDMI RX V1.1.7 · RK-KF-YF-321 · pp. 12–13, 23
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 Hardware documentation](https://docs.armsom.org/armsom-w3)
- [Rockchip HDMI RX Guide: RK3588 Capture, TIF/Camera, HDCP and Troubleshooting](/articles/070-rockchip-hdmi-rx/)
- [V4L2 · QBUF / DQBUF](https://docs.kernel.org/userspace-api/media/v4l/vidioc-qbuf.html)
- [V4L2 · QUERY_DV_TIMINGS](https://docs.kernel.org/userspace-api/media/v4l/vidioc-query-dv-timings.html)
