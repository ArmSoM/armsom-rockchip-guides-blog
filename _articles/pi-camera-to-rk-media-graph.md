---
title: Tracing a Raspberry Pi camera through the Sige7 media pipeline
description: The camera cable is the most easily purchased accessory by mistake in cross-platform transplantation.
excerpt: The camera cable is the most easily purchased accessory by mistake in cross-platform transplantation. First confirm the sensor model, cable pins, direction, channel and voltage, and then study how to replace the Raspberry Pi's camera command. Interfaces with the same number of pins may connect power and signals to different locations.
translation_key: pi-camera-to-rk-media-graph
slug: pi-camera-to-rk-media-graph
lang: en
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

First confirm the sensor model, cable pins, direction, channel and voltage, and then study how to replace the Raspberry Pi's camera command. Interfaces with the same number of pins may connect power and signals to different locations.

## Check the three links in sequence

The first section is the control surface, checking whether the sensor driver can identify the device. The second section is the transmission surface. Use media-ctl -p to view the connection between the sensor, CSI receiver and subsequent entities. The third segment is an image output confirming that the node opened by the application belongs to the expected path and supports the selected format.

## Use a saved frame to narrow the range

First capture a frame at low resolution or in the sensor's published mode, and record the actual size, pixel format and number of bytes. If you get Bayer raw data, ordinary image viewers will not directly give the correct color. If the driver cannot receive even frames, it will first check the clock and link configuration.

## Turn on automatic exposure again

Take static pictures with fixed lighting, confirm the brightness, color and flip direction, and then connect back to the exposure control in the original project. Listing sensor recognition, stable frame output and image quality as three milestones can identify the areas that need to be retested after replacing the BSP.

## Record media topology before collection

~~~sh
v4l2-ctl --list-devices
media-ctl -p
~~~

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Raspberry Pi Camera Software and Connection Instructions](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
- [Building a Reproducible Camera Pipeline with V4L2 and GStreamer](https://blog.armsom.org/articles/005-v4l2-gstreamer-camera-pipeline/)

## Related questions

- [Specifying one CSI camera module for Orange Pi and ArmSoM](/articles/orange-pi-csi-sensor-purchase-list/)
- [Are two Orange Pi camera frames from the same instant? Measuring synchronization](/articles/orange-pi-two-camera-time-pairing/)
