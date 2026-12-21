---
title: "Do four camera previews on ArmSoM AIM7 mean the frames are synchronized?"
description: "Measure cross-camera timing on AIM7 and AIM-IO with a shared visible event, V4L2 frame metadata and a tolerance derived from object motion."
excerpt: "Measure cross-camera timing on AIM7 and AIM-IO with a shared visible event, V4L2 frame metadata and a tolerance derived from object motion."
translation_key: "aim7-camera-frame-timestamps"
slug: "aim7-camera-frame-timestamps"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: ["AIM7"]
tags: ["AIM7", "RK3588", "V4L2", "camera synchronization"]
image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image_alt: "Four-camera preview on AIM7 and AIM-IO"
---

ArmSoM's AIM7 and AIM-IO demonstration displays two IMX219 and two OV13850 cameras at once. For an operator checking four workstations, seeing each view may satisfy the requirement. For a measurement system watching a moving part, the views must represent closely matched exposure times. Each application needs a different acceptance test. [AIM7 documentation](https://docs.armsom.org/armsom-aim7)

![Four-camera preview on AIM7 and AIM-IO](/assets/armsom-aim7-four-camera-preview/demo-still.webp)

## Put one event in every field of view

Point all four cameras at the same flashing light or moving target. Fix the resolution, requested frame rate and exposure settings. Record individual frames and their capture metadata. A desktop mosaic is useful for checking routing and orientation, but its display refresh and application queues add timing effects of their own.

Save the frame sequence, V4L2 timestamp, clock type and timestamp-source flags for each stream. Drivers can stamp frames at different points. Subtract timestamps only after checking they share a comparable basis. Otherwise, match frames by the visible event and report uncertainty in frames. [Linux V4L2 buffer documentation](https://docs.kernel.org/userspace-api/media/v4l/buffer.html)

## Derive a tolerance from motion

At 0.5 metres per second, a part travels 10 millimetres in 20 milliseconds. Substitute your maximum speed and allowed position error to derive an initial timing budget. A 15 fps stream samples about once every 67 milliseconds. Matching the nearest images alone cannot demonstrate millisecond-level synchronization.

## Follow the pattern in the results

Frequent sequence gaps on one stream warrant checking its buffer queue, capture thread and storage throughput. A steadily increasing offset calls for checking clock domains, timestamp locations and frame periods. If timestamps align but moving edges do not, investigate exposure timing, rolling shutter and calibration. Hardware synchronization requires documented trigger signals on both sensors and carrier, plus driver support. Preserve capture mode, motion conditions, observed offset distribution and acceptance limit with the result. [ArmSoM four-camera demonstration](/articles/armsom-aim7-four-camera-preview/)
